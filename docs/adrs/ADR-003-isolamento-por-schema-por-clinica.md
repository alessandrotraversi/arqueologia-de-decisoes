# ADR-003: Isolamento dos dados de cada clínica em um schema próprio do PostgreSQL

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO), com orientação do advogado da empresa
- **Relações:**
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O Horalis guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra". O sistema nascia multi-clínica (três parceiras no MVP).

## Opções consideradas

1. **Um schema por clínica** no mesmo banco PostgreSQL (`clinica_<slug>`), com as mesmas tabelas em cada schema.
2. **Banco único com coluna `clinica_id`** em cada tabela, filtrando nas consultas.

## Decisão

Opção 1. Cada clínica ganha um schema `clinica_<slug>` com as tabelas do dia a dia; o schema `public` guarda só `tenants` e `users`. Um middleware identifica a clínica do usuário logado e troca o `search_path` da conexão. As migrations da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `tenants:migrate`; clínicas novas são criadas com `tenants:criar`.

A opção 2 foi descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica".

As duas fontes sobre o motivo (ata do kickoff e `docs/ARQUITETURA.md`) concordam: LGPD e orientação do advogado.

## Consequências

### Positivas

- Uma consulta sem filtro não enxerga outra clínica: o isolamento vinha "de graça" pela separação física (palavras da DPO em 2022).
- Funcionou sem incidentes de vazamento registrados nas fontes enquanto vigorou.

### Negativas

- Toda migration de tabela da clínica precisava rodar uma vez por schema. Com 380 clínicas, o deploy de 2022-04-12 levou cerca de 5h30 no `tenants:migrate`, com erro 500 nas clínicas ainda não migradas (postmortem). O tempo cresce linearmente com o número de clínicas.
- Estado misto durante o deploy: parte das clínicas no schema novo, parte no antigo.
- Armadilha operacional documentada no próprio `docs/ARQUITETURA.md`: migration de tabela de clínica colocada na pasta errada quebra a tela.
- Na API (2021), o token do Sanctum ficava no schema da clínica, o que obrigou o app a mandar o slug da clínica no login e no header `X-Clinica` (#arquitetura, 2021-02-18).
- Mais conexões e metadados no banco (citado na ata de 2022-05-20).

Essas consequências levaram à substituição pela [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md). O commit `827b1b7` (2022-06-28) remove o middleware `DefinirSchemaTenant`, o `GerenciadorSchemas` e os comandos `tenants:migrate`/`tenants:criar`.

## Evidências

- Commits: `3b304c1` (wip tenancy, tabela `tenants` com coluna `schema`), `7a4da6a` (migrations da clínica separadas e `search_path` no middleware), `797ec44` (comando `tenants:migrate`), `47031f4` (comando `tenants:criar`), `d2bbdab` (log do tempo por schema após o incidente), `827b1b7` (remoção do schema por clínica).
- Arquivos (no histórico): `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/tenant`; no HEAD: `database/migrations/2019_05_06_140000_create_tenants_table.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 3, "Dados das clínicas e LGPD"); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"); `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md` (2019-05-14 e 2021-02-18).
