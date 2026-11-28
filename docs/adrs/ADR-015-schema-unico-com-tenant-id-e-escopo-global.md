# ADR-015: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)

## Contexto e problema

Em 2022-04-12 o deploy da release 2.14 travou no `tenants:migrate`: 380 schemas, cerca de 50 segundos cada, 5h30 no total, com erro 500 nas clínicas cujos schemas ainda não tinham a coluna nova. O postmortem abriu a ação "Avaliar o modelo de multi-tenancy". Na reunião de 2022-05-20 o Rafael resumiu os dois problemas que qualquer opção precisava resolver:

1. o tempo de migration cresce com o número de clínicas (380, com previsão de passar de 600 até o fim de 2023);
2. durante o deploy existe um estado misto, parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

1. **(a) Manter schema por clínica, migrando em paralelo.** Protótipo da Juliana: 8 processos reduziriam 5h30 para perto de 50 minutos. Descartada: só reduz o tempo, que continua crescendo com as clínicas; o estado misto continua; o paralelismo é limitado pela carga do banco, e índices em paralelo em tabelas grandes podem derrubar o desempenho para todos.
2. **(b) Um banco por clínica.** Descartada: piora a migração (380 bancos) e a gestão de conexões, com o limite de conexões do RDS já preocupando.
3. **(c) Schema único com Row Level Security do PostgreSQL.** Descartada: conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão da anterior e ver outra clínica, o mesmo para os jobs) e ninguém do time domina RLS. Registrado que a ideia pode ser revisitada se o time ganhar experiência.
4. **(d) Schema único com `tenant_id` e escopo global na aplicação.** Proposta do Rafael e do Marcos.

## Decisão

Opção (d): todas as tabelas da clínica ganham `tenant_id`; a trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do dono do token, na API) e guarda o tenant da requisição; `tenants:migrate` deixa de existir e volta o `php artisan migrate` normal. Motivo: a migration roda uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto.

Condição: a unificação só começaria depois da criptografia por campo em produção e dos dados convertidos ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). Mitigações acordadas: testes de isolamento entre clínicas e revisão obrigatória de qualquer `withoutGlobalScopes` ou `DB::table`.

A migração em produção foi feita numa janela de sábado; em 2022-06-27 o Thiago registrou "contagens batendo em todas as tabelas".

## Divergência entre as fontes sobre o motivo

- **Ata de 2022-05-20** (`contexto/atas/2022-05-20-reuniao-tenancy.md`): o motivo é o **deploy** (tempo de migration e estado misto). A redução de custo do RDS é citada como "efeito colateral bem-vindo" e a ata registra explicitamente: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **#geral, 2023-10-17** (`contexto/slack/geral.md`): a Helena, montando a apresentação para o conselho, afirma que "a unificação do banco foi pra economizar no RDS", e o Thiago responde "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Ela foi escrita no dia da decisão, por um participante (Marcos), registra as opções avaliadas e traz a negação explícita do motivo econômico pelo decisor. A mensagem de 2023 é de mais de um ano depois, de quem não participou da reunião técnica, num contexto de apresentação comercial; a resposta do Thiago confirma a **queda de custo** (consistente com o "efeito colateral" previsto na ata), não que ela tenha sido o **motivo**.

## Consequências

### Positivas

- Migrations rodam uma vez para todas as clínicas; o comando `tenants:migrate` e o diretório `database/migrations/tenant` sumiram (`827b1b7`).
- Clínica nova deixa de exigir criar schema.
- A API identifica a clínica pelo dono do token, sem o header `X-Clinica` (`9356b12`).
- Menos conexões e metadados no banco (efeito colateral previsto).

### Negativas

- O isolamento passa a depender da aplicação: uma consulta fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. No HEAD, comandos como `pacientes:criptografar` e `lembretes:enfileirar` rodam sem tenant no contexto e filtram (ou não) explicitamente.
- O peso dos dados sensíveis em texto claro aumentou, mitigado pela [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md); a DPO precisava atualizar o RIPD.
- A reescrita do `lembretes:enfileirar` na unificação introduziu um bug de fuso (comparação com o `now()` do PostgreSQL em UTC contra horários gravados no horário de Brasília), e lembretes saíram 3 horas adiantados até o hotfix de 2022-11-08 (`81c9949`).
- **Divergência entre plano e código:** a ata previa que "os jobs carregam o `tenant_id` no payload"; no HEAD o job de lembrete carrega só o id do agendamento e o carrega sem tenant no contexto.

## Evidências

- Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware IdentificarTenant), `08fab1a` (tabelas da clínica no schema public com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento), `827b1b7` (remove schema por clínica), `9356b12` (tenant pelo dono do token).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`; no histórico: `app/Console/Commands/UnificarSchemas.php`.
- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-06-27); `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
