# HLD — Horalis (estado atual)

> Retrato do sistema no HEAD do repositório (último commit de código: `989d7cc`, 2025-11-18), conferido no código. O que só se sabe por rastros (por exemplo, a infraestrutura de produção, que não está versionada) está marcado como tal. Escolhas que têm ADR vigente linkam a ADR. Diagramas C4 em [`docs/c4/`](c4/).

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, o sistema precisa:

- oferecer à equipe da clínica (admin, recepção, profissional) um **painel web** para agenda, pacientes, agendamentos, anexos e lista de espera;
- oferecer ao **app do paciente** uma API estável para ver horários livres, marcar, reagendar, listar e cancelar agendamentos, sem quebrar versões antigas do app instaladas;
- enviar **lembretes automáticos** de consulta com até 24 horas de antecedência, por WhatsApp com fallback para SMS;
- manter **isolamento lógico** entre clínicas num banco compartilhado e proteger dados sensíveis (CPF e notas clínicas) exigidos pela LGPD;
- rodar com mais de uma instância da aplicação e com deploys que aplicam migrations uma única vez para todas as clínicas.

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), com a mesma base de código executada em três papéis:

| Processo | Comando | Papel |
|----------|---------|-------|
| **app** (PHP-FPM atrás do nginx) | `php-fpm` | Painel em Blade (rotas em `routes/web.php`) e API REST `/api/v1` (rotas em `routes/api.php`). |
| **worker** | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Processa os jobs de lembrete. |
| **scheduler** | `php artisan schedule:work` | Dispara `lembretes:enfileirar` a cada 10 minutos. |

Serviços de apoio: **PostgreSQL** ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)) com schema único e `tenant_id` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)); **Redis** para fila ([ADR-007](adrs/ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)), cache e sessões ([ADR-013](adrs/ADR-013-sessoes-no-redis.md)); **armazenamento S3** para anexos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

Integrações externas: **WhatsApp Cloud API** (Meta) e **Twilio** (SMS) para lembretes ([ADR-008](adrs/ADR-008-sms-via-twilio-atras-da-interface-canallembrete.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)); **Sentry** para erros.

```
Equipe da clínica ──HTTPS──> nginx ──FastCGI──> app (Laravel/PHP-FPM) ──> PostgreSQL
App do paciente ──HTTPS/JSON /api/v1──┘                │  │  └──> Redis (sessão, cache, fila)
                                                       │  └─────> S3 (anexos; download por URL pré-assinada)
scheduler ── lembretes:enfileirar ──> Redis (fila notificacoes) ──> worker ──> WhatsApp Cloud API / Twilio
app, worker, scheduler ──> Sentry (exceções)
```

**Ambientes.**

- *Desenvolvimento* (`docker-compose.yml`, no repositório): `nginx`, `app`, `worker`, `scheduler`, `postgres` (16), `redis` (7.2) e `s3` (S3Mock, bucket `horalis-anexos`). O `app` aguarda o banco e roda `migrate` e `db:seed` na subida (`docker/entrypoint.sh`). Os canais de lembrete usam o driver `log` e o e-mail usa `MAIL_MAILER=log`.
- *Produção* (não versionada; segundo os rastros): AWS ([ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-a-aws.md)), com PostgreSQL no RDS, Redis no ElastiCache, bucket S3 privado, duas instâncias da aplicação atrás de um balanceador, contêiner de worker e deploy por pipeline (`docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md`, 2021-06-07 e 2021-08-10). O último rastro sobre a infraestrutura de produção é de 2024-02-07 (manutenção do RDS).

## 3. Componentes

Todos dentro do container da aplicação (detalhe em [`docs/c4/horalis-c3.puml`](c4/horalis-c3.puml)).

| Componente | Onde | Responsabilidade |
|------------|------|------------------|
| Autenticação do painel | `app/Http/Controllers/Auth/LoginController.php` | Login por e-mail e senha da equipe; sessão no Redis. |
| Controllers do painel | `app/Http/Controllers/*Controller.php` | Agenda do dia, novo agendamento, mudança de status, pacientes (cadastro, ficha, busca por nome e por CPF), profissionais, anexos, lista de espera. Views em `resources/views/`. |
| API v1 | `app/Http/Controllers/Api/V1/` e `app/Http/Resources/AgendamentoResource.php` | Token do paciente, horários livres, listar/criar/reagendar/cancelar agendamentos ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md), [ADR-010](adrs/ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)). |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/` | O middleware `tenant` lê o `tenant_id` do usuário autenticado (usuário do painel ou paciente dono do token) e grava a clínica no `TenantContext`; a trait `BelongsToTenant` aplica o `TenantScope` (filtro por `tenant_id`) e preenche o campo na criação ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). |
| Serviço de disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres por profissional/serviço/dia, conflito de horário, bloqueios e feriados (`config/feriados.php`). Usado pelo painel e pela API. |
| Armazenamento de anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no disco `s3` em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}.{ext}` e gera URL temporária de 10 minutos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). |
| Criptografia | casts `encrypted` em `app/Models/Paciente.php` e `app/Models/Agendamento.php`; `app/Criptografia/HashCpf.php` | CPF e notas clínicas cifrados com a `APP_KEY`; `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY`) para busca e unicidade ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). |
| Models | `app/Models/` | Eloquent: `Tenant`, `User`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Paciente`, `Agendamento`, `Anexo`, `ListaEspera`. |
| Eventos de domínio | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | `Agendamento::alterarStatus()` dispara o evento (síncrono); listeners registram a mudança no log e, em cancelamentos, marcam `avisado_em` nas entradas da lista de espera do mesmo dia. |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Comando seleciona agendamentos `agendado`/`confirmado` sem lembrete nas próximas 24h (no fuso de cada clínica), trava por agendamento no cache e despacha um job por lembrete na fila `notificacoes`; o job monta a mensagem e chama o `CanalLembrete` resolvido pela `FabricaDeCanais`: `CanalComFallback` de `WhatsAppCloud` → `SmsTwilio` (cada um envolvido por `LogCanal` quando o driver é `log`). |
| Comandos operacionais | `app/Console/Commands/RelatorioFaltas.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | `relatorios:faltas {clinica} --mes=` (taxa de faltas por profissional) e `pacientes:criptografar` (conversão de legado, idempotente). |
| Health check | `routes/web.php` | `GET /health` → `{"status":"ok"}` sem autenticação. |

## 4. Fluxo de requisição

### 4.1 Painel: criar agendamento

1. Navegador → nginx → PHP-FPM. Grupo `web`: cookies cifrados, sessão (Redis), CSRF.
2. Middleware `auth` (sessão) e `tenant` (`IdentificarTenant` grava a clínica do usuário no `TenantContext`; sem usuário → 401, sem clínica → 403).
3. `AgendamentoController@store` valida que paciente, profissional e serviço existem **na clínica** (`Rule::exists(...)->where('tenant_id', ...)`), calcula o fim pela duração do serviço, recusa dia bloqueado/feriado e conflito com outro agendamento não cancelado do profissional.
4. `Agendamento::create` grava com `tenant_id` preenchido pela trait e `notas_clinicas` cifradas; redireciona para a agenda do dia.

### 4.2 App do paciente: marcar ou reagendar

1. `POST /api/v1/auth/token` com e-mail, senha e slug da clínica → token Sanctum (um por dispositivo).
2. Demais chamadas com `Authorization: Bearer`: grupo `api` (limite de 60 req/min por usuário ou IP), `auth:sanctum` e `tenant` (clínica do paciente dono do token).
3. `GET /api/v1/horarios` → `Disponibilidade::horariosLivres` no fuso da clínica (rejeita data passada).
4. `POST /api/v1/agendamentos` abre transação, faz `lockForUpdate` no profissional, recusa conflito (409) ou horário fora da agenda (422), cria o agendamento e, se veio `reagendar_de`, cancela o anterior (disparando o evento de status).

### 4.3 Lembrete

1. `scheduler` roda `lembretes:enfileirar` a cada 10 minutos (`withoutOverlapping`).
2. Para cada clínica: janela `[agora, agora+24h]` calculada em PHP no fuso da clínica (`Tenant::agora()`); seleciona os ids; `Cache::add("lembretes:enfileirado:{id}", 1h)` evita despacho duplicado; `EnviarLembreteAgendamento::dispatch` na fila `notificacoes` (Redis).
3. `worker` executa o job (`$tries = 3`, `$timeout = 30`, backoff 30/120/300 s): recarrega o agendamento, ignora se cancelado/realizado ou já lembrado, envia pela cadeia WhatsApp → SMS e grava `lembrete_enviado_em`. Falha em todos os canais lança `FalhaNoEnvioDoLembrete`; esgotadas as tentativas, o job vai para `failed_jobs`.

### 4.4 Anexo

Upload: `POST /agendamentos/{id}/anexos` (até 10 MB; pdf, jpg, jpeg, png, txt) → `ArmazenamentoAnexos::guardar` grava no S3 e cria o registro. Download: `GET /anexos/{id}` confere login e clínica e redireciona para uma URL pré-assinada válida por 10 minutos; o arquivo não passa pelo PHP.

## 5. Modelo de dados

Banco PostgreSQL único, schema `public` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Todas as tabelas da clínica têm `tenant_id` (FK para `tenants`); o isolamento é aplicado pela aplicação.

| Tabela | Principais colunas | Observações |
|--------|--------------------|-------------|
| `tenants` | `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`) | A clínica. A coluna `schema` foi removida em 2022. |
| `users` | `tenant_id`, `name`, `email` (único global), `password`, `papel` (`admin`, `recepcao`, `profissional`) | Equipe da clínica. |
| `profissionais` | `nome`, `especialidade`, `registro`, `email`, `ativo` | |
| `servicos` | `nome`, `duracao_minutos` | A duração define o fim do agendamento. |
| `disponibilidades` | `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | Faixas semanais. |
| `bloqueios` | `profissional_id` (nulo = clínica inteira), `data`, `data_fim`, `motivo` | Férias, folgas; feriados vêm de `config/feriados.php`. |
| `pacientes` | `nome`, `cpf` (cifrado, `text`), `cpf_hash` (HMAC, indexado), `telefone`, `email` (único por clínica), `data_nascimento`, `senha` (hash, para o app), `aceita_whatsapp` | `Paciente` também é o usuário autenticável da API. |
| `agendamentos` | `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (cifrado), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | `inicio`/`fim` são `timestamp` sem fuso, gravados no horário local da clínica. |
| `anexos` | `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | |
| `lista_espera` | `paciente_id`, `profissional_id` (opcional), `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | `tokenable` (morph → `Paciente`), `token` (hash), `last_used_at`, `expires_at` | Sanctum. |
| `failed_jobs`, `password_resets` | — | Infraestrutura do framework. |

Fora do banco: arquivos de anexos no bucket S3; fila, cache (incluindo as travas de lembrete) e sessões no Redis.

## 6. Interfaces públicas

**Painel web** (HTML, sessão + CSRF), em `routes/web.php`:

| Método | Rota | Uso |
|--------|------|-----|
| GET/POST | `/login`, POST `/logout` | Autenticação da equipe. |
| GET | `/agenda` (e `/` redireciona) | Agenda do dia com navegação e filtro por profissional. |
| GET/POST | `/agendamentos/novo`, `/agendamentos` | Novo agendamento. |
| PATCH | `/agendamentos/{id}/status` | Mudança de status. |
| POST / GET | `/agendamentos/{id}/anexos`, `/anexos/{id}` | Upload e download de anexo. |
| GET/POST | `/pacientes`, `/pacientes/{id}`, `/pacientes/busca` | Lista, ficha, cadastro e busca por CPF. |
| GET | `/profissionais`, `/lista-espera` | Consultas. |
| GET | `/health` | Health check (sem autenticação). |

**API do app do paciente** (JSON, `/api/v1`, Bearer token Sanctum), em `routes/api.php` — contrato não pode quebrar ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)):

| Método | Rota | Corpo/parâmetros | Respostas relevantes |
|--------|------|------------------|----------------------|
| POST | `/api/v1/auth/token` | `email`, `senha`, `clinica` (slug), `dispositivo?` | 201 com `token`; 422 credenciais inválidas |
| GET | `/api/v1/horarios` | `profissional_id`, `servico_id`, `data` (AAAA-MM-DD, não passada) | 200 com lista `HH:MM` |
| GET | `/api/v1/agendamentos` | — | 200 paginado (20) com profissional e serviço |
| POST | `/api/v1/agendamentos` | `profissional_id`, `servico_id`, `inicio` ("AAAA-MM-DD HH:MM"), `convenio?`, `reagendar_de?` | 201; 409 horário ocupado; 422 fora da agenda |
| DELETE | `/api/v1/agendamentos/{id}` | — | 204; 404 se não for do paciente |

**Interfaces de saída:** WhatsApp Cloud API (Graph API `v18.0` por padrão, mensagem de template `lembrete_consulta` em `pt_BR`), Twilio Messages API (SMS), S3 (put/get e URL pré-assinada), Sentry (SDK).

**CLI (operação):** `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar`.

## 7. Escalabilidade

- **Aplicação sem estado local**: sessões no Redis e anexos no S3 permitem várias instâncias atrás do balanceador ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)); produção roda com duas, segundo os rastros.
- **Trabalho assíncrono isolado**: o envio de lembretes roda no worker, fora do ciclo HTTP; o comando de enfileiramento só seleciona ids ([ADR-007](adrs/ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)). Para mais vazão, sobem mais workers na fila `notificacoes`.
- **Migrations independentes do número de clínicas**: uma única execução de `php artisan migrate` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)); em 2025 eram 900 clínicas ativas (#geral, 2025-02-03).
- **Limites conhecidos**: um único PostgreSQL concentra todas as clínicas (índices em `tenant_id` em todas as tabelas da clínica); o `lembretes:enfileirar` percorre todas as clínicas em sequência a cada 10 minutos; o scheduler é um processo único; a busca por nome usa `ilike '%termo%'` (a busca com Meilisearch foi testada e revertida em 2023).

## 8. Segurança

- **Autenticação**: equipe por sessão (cookie cifrado, CSRF, sessão regenerada no login); paciente por token opaco Sanctum guardado com hash, revogável apagando o registro ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)).
- **Isolamento entre clínicas**: escopo global por `tenant_id` em todos os models da clínica, validações `exists` filtradas por clínica, testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis**: `cpf` e `notas_clinicas` cifrados pela aplicação; busca e unicidade de CPF pelo `cpf_hash` com chave separada; `cpf`, `cpf_hash` e `senha` ocultos na serialização do paciente ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)).
- **Anexos**: bucket privado, upload validado (tipo e tamanho), download só por URL pré-assinada de 10 minutos depois de conferir login e clínica.
- **API**: limite de 60 requisições por minuto; o paciente só enxerga e cancela os próprios agendamentos (404 para os de outro).
- **Rede/proxy**: `TrustProxies` confia em qualquer proxy (`*`), necessário atrás do balanceador; nginx nega arquivos ocultos.

## 9. Observabilidade

- **Erros**: Sentry (`sentry/sentry-laravel` 4), com captura de exceções não tratadas no `app/Exceptions/Handler.php`; DSN e taxa de traces por `.env` (`SENTRY_TRACES_SAMPLE_RATE=0` no exemplo).
- **Logs**: canal `stderr` (`LOG_CHANNEL=stderr`), coletados do contêiner. Eventos de negócio registrados: mudança de status do agendamento (id, clínica, de/para, usuário), aviso à lista de espera, falha de canal no fallback de lembrete; com driver `log`, o envio de lembrete é apenas registrado.
- **Saúde**: `GET /health` para o balanceador; healthcheck do contêiner `app` no compose.
- **Filas**: jobs falhos em `failed_jobs` (reprocessáveis com `queue:retry`).
- **Não há** métricas de aplicação, tracing ativo nem painel de fila versionados no repositório.

## 10. Riscos

Riscos e problemas observados no código e nos rastros. Nenhum foi corrigido aqui (fora do escopo).

| # | Risco | Evidência | Impacto |
|---|-------|-----------|---------|
| R1 | **Isolamento depende da aplicação.** O `TenantScope` só filtra quando há tenant no `TenantContext`; comandos, jobs e qualquer `DB::table`/SQL cru rodam sem filtro. As colunas `tenant_id` das tabelas originais são `nullable`, e não há RLS. | `app/Tenancy/TenantScope.php`; `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`; ata de 2022-05-20 (RLS descartado) | Vazamento entre clínicas em código novo que fuja do escopo. |
| R2 | **Plano e código divergem nos jobs**: a ata previa `tenant_id` no payload dos jobs; o job de lembrete só leva o id do agendamento e executa sem tenant no contexto. O `TenantContext` é singleton por processo. | `app/Jobs/EnviarLembreteAgendamento.php`; `app/Providers/AppServiceProvider.php`; ata de 2022-05-20 | Novo job que confie no escopo global pode ler dados de qualquer clínica. |
| R3 | **Papéis não são aplicados.** `users.papel` existe (admin, recepção, profissional), mas nenhuma rota ou política verifica o papel; qualquer usuário da clínica acessa todo o painel. | `app/Models/User.php`; `routes/web.php` | Acesso de perfis a dados além do necessário (por exemplo, notas clínicas). |
| R4 | **Tokens da API não expiram** (`expiration => null`), apesar da coluna `expires_at`. | `config/sanctum.php` | Token de celular perdido vale até ser revogado manualmente. |
| R5 | **Login do painel sem limite de tentativas** (só a API tem rate limiter). | `app/Http/Controllers/Auth/LoginController.php`; `app/Providers/RouteServiceProvider.php` | Força bruta de senhas da equipe. |
| R6 | **Dependência das chaves**: trocar a `APP_KEY` sem recriptografar torna CPF e notas ilegíveis; trocar a `CPF_HASH_KEY` quebra a busca por CPF. O `.env.example` traz uma `CPF_HASH_KEY` fixa de desenvolvimento. | `app/Criptografia/HashCpf.php`; `.env.example` | Perda de acesso a dados sensíveis; chave de dev copiada para produção. |
| R7 | **Datas sem fuso**: `inicio`/`fim` são gravados no horário local da clínica sem informação de fuso; comparações dependem de calcular "agora" no fuso certo. Já causou lembretes 3h adiantados em 2022. | `database/migrations/2019_04_18_171000_create_agendamentos_table.php`; `81c9949`; #geral 2022-11-08 | Erros de horário em clínicas fora de `America/Sao_Paulo` e em código novo. |
| R8 | **Possível lembrete duplicado no fallback**: se o WhatsApp aceitar a mensagem e a resposta falhar, o SMS também sai; e, se o job morrer depois de enviar e antes de gravar `lembrete_enviado_em`, a nova tentativa reenvia (já ocorreu em 2024 com o Twilio). | `app/Lembretes/CanalComFallback.php`; `app/Jobs/EnviarLembreteAgendamento.php`; #arquitetura 2024-03-12 | Paciente recebe lembrete repetido; custo extra. |
| R9 | **Redis como ponto único** para fila, cache (travas de lembrete) e sessões; o scheduler é um processo único. | `config/queue.php`, `config/cache.php`, `config/session.php`; `docker-compose.yml` | Queda do Redis derruba login no painel e lembretes ao mesmo tempo. |
| R10 | **Lista de espera não avisa o paciente**: o listener só marca `avisado_em` e registra no log; não há envio de mensagem. | `app/Listeners/AvisarListaEspera.php` | A tela sugere que o paciente foi avisado quando não foi. |
| R11 | **Infraestrutura de produção não versionada** e documento de arquitetura de 2019 desatualizado (schema por clínica, VPS, e-mail, disco local). | `docs/ARQUITETURA.md`; ausência de código de infraestrutura | Pessoas e agentes de IA tratam como vigente o que já mudou; reconstrução da produção depende de memória. |
| R12 | **URLs pré-assinadas** podem ser repassadas e usadas por qualquer pessoa durante 10 minutos. | `app/Anexos/ArmazenamentoAnexos.php` | Exposição de exame se o link vazar. |
| R13 | **PII em log no driver `log`**: o `LogCanal` grava telefone e texto da mensagem (nome do paciente, clínica, horário). | `app/Lembretes/Canais/LogCanal.php` | Dados pessoais em logs se o driver `log` for usado fora de desenvolvimento. |
