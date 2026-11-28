# Decisões arquiteturais da Horalis (2019–2025)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Cada ADR cita os commits, arquivos e rastros em que se apoia. Onde as fontes não respondem, a ADR traz **Needs Input** em vez de um palpite.

Formato: MADR, com títulos de seção em português. Status: `Proposed`, `Accepted`, `Rejected`, `Deprecated`, `Superseded`. Relações: `supersedes`, `superseded by`, `amends`, `amended by`, `depends on`, `relates to`.

## Linha do tempo

| # | Data | Decisão | Status | Relações |
|---|------|---------|--------|----------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | 2019-04-01 | Monólito Laravel com telas em Blade | Accepted | — |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | 2019-04-01 | PostgreSQL como banco de dados | Accepted | — |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | 2019-04-02 | Isolamento por schema por clínica | Superseded | superseded by 015; depends on 002 |
| [ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md) | 2019-04-02 | Hospedagem em uma VPS única | Superseded | superseded by 011 |
| [ADR-005](ADR-005-lembretes-enviados-de-forma-sincrona-por-comando-agendado.md) | 2019-06-03 | Lembretes síncronos por comando agendado | Superseded | superseded by 007 |
| [ADR-006](ADR-006-anexos-no-disco-local-do-servidor.md) | 2019-06-07 | Anexos no disco local do servidor | Superseded | superseded by 012 |
| [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md) | 2020-02-12 | Fila no Redis com worker dedicado | Accepted | supersedes 005 |
| [ADR-008](ADR-008-sms-via-twilio-atras-da-interface-canallembrete.md) | 2020-03-10 | SMS via Twilio atrás da interface `CanalLembrete` | Accepted | amended by 016; depends on 007 |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | 2021-02-17 | API REST versionada na URL, dentro do monólito | Accepted | depends on 001; relates to 010 |
| [ADR-010](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md) | 2021-02-17 | Autenticação da API com tokens opacos do Sanctum | Accepted | relates to 009 |
| [ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md) | 2021-06-07 | Migração da infraestrutura para a AWS | Accepted | supersedes 004 |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | 2021-08-10 | Anexos no S3 com URL pré-assinada | Accepted | supersedes 006; depends on 011; relates to 013 |
| [ADR-013](ADR-013-sessoes-no-redis.md) | 2021-08-10 | Sessões do painel no Redis | Accepted | depends on 007 |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md) | 2022-05-04 | Criptografia por campo de CPF e notas clínicas | Accepted | — |
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | 2022-05-20 | Schema único com `tenant_id` e escopo global | Accepted | supersedes 003; depends on 014 |
| [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | 2023-09-12 | WhatsApp (Cloud API) principal, com fallback para SMS | Accepted | amends 008 |

Não há ADR com data em 2024 ou 2025: os commits desse período são correções, testes, refatorações e ajustes de ambiente (ver candidatos descartados abaixo). A data é a da decisão, sustentada por um commit ou rastro citado na própria ADR; quando o rastro é posterior à decisão (ADR-011), a ADR diz isso.

## Grafo de relações

Setas cheias: `supersedes` e `amends`. Setas pontilhadas: `depends on` e `relates to`. ADRs em cinza estão `Superseded`.

```mermaid
flowchart LR
    A001["ADR-001<br/>Monólito Laravel + Blade<br/>2019"]
    A002["ADR-002<br/>PostgreSQL<br/>2019"]
    A003["ADR-003<br/>Schema por clínica<br/>2019"]
    A004["ADR-004<br/>VPS única<br/>2019"]
    A005["ADR-005<br/>Lembretes síncronos<br/>2019"]
    A006["ADR-006<br/>Anexos em disco local<br/>2019"]
    A007["ADR-007<br/>Fila Redis + worker<br/>2020"]
    A008["ADR-008<br/>SMS Twilio + CanalLembrete<br/>2020"]
    A009["ADR-009<br/>API REST /api/v1<br/>2021"]
    A010["ADR-010<br/>Sanctum<br/>2021"]
    A011["ADR-011<br/>AWS<br/>2021"]
    A012["ADR-012<br/>Anexos no S3<br/>2021"]
    A013["ADR-013<br/>Sessões no Redis<br/>2021"]
    A014["ADR-014<br/>Criptografia por campo<br/>2022"]
    A015["ADR-015<br/>Schema único + tenant_id<br/>2022"]
    A016["ADR-016<br/>WhatsApp + fallback SMS<br/>2023"]

    A015 -->|supersedes| A003
    A011 -->|supersedes| A004
    A007 -->|supersedes| A005
    A012 -->|supersedes| A006
    A016 -->|amends| A008

    A003 -.->|depends on| A002
    A008 -.->|depends on| A007
    A009 -.->|depends on| A001
    A012 -.->|depends on| A011
    A013 -.->|depends on| A007
    A015 -.->|depends on| A014
    A009 -.->|relates to| A010
    A012 -.->|relates to| A013

    classDef superseded fill:#e5e5e5,stroke:#888,color:#555
    class A003,A004,A005,A006 superseded
```

## Como ler as ADRs juntas

- **Multi-tenancy:** [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) → [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) (2019, LGPD) → incidente de 2022-04-12 → [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md) (pré-condição da DPO) → [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) (2022, deploy). A ADR-015 registra a **divergência** entre a ata (motivo: deploy) e o #geral de 2023 (motivo: economia de RDS).
- **Lembretes:** [ADR-005](ADR-005-lembretes-enviados-de-forma-sincrona-por-comando-agendado.md) → [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md) (fila) → [ADR-008](ADR-008-sms-via-twilio-atras-da-interface-canallembrete.md) (interface de canais + SMS) → [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) (WhatsApp com fallback).
- **Infraestrutura e escala horizontal:** [ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md) → [ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md) → segunda instância expõe estado local → [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessoes-no-redis.md).
- **App do paciente:** [ADR-001](ADR-001-monolito-laravel-com-blade.md) → [ADR-009](ADR-009-api-rest-versionada-na-url.md) + [ADR-010](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md).

## Onde há Needs Input

| ADR | O que falta saber |
|-----|-------------------|
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | Por que PostgreSQL e quais alternativas foram avaliadas ("o Rafael já deixou configurado"). |
| [ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md) | Motivo da VPS e alternativas avaliadas. |
| [ADR-005](ADR-005-lembretes-enviados-de-forma-sincrona-por-comando-agendado.md) | Se alguma alternativa ao envio síncrono foi considerada em 2019. |
| [ADR-006](ADR-006-anexos-no-disco-local-do-servidor.md) | Motivo do disco local, alternativas e quem decidiu. |
| [ADR-008](ADR-008-sms-via-twilio-atras-da-interface-canallembrete.md) | Se outros provedores de SMS foram comparados com o Twilio. |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | Por que o GraphQL previsto em 2019 foi abandonado. |
| [ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md) | Motivo da migração, alternativas, decisores e data real da decisão. |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | Alternativas ao S3 (sticky session, disco compartilhado). |
| [ADR-013](ADR-013-sessoes-no-redis.md) | Alternativas ao Redis para sessão. |

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Para virar ADR a decisão precisa ser **estrutural** (muda a forma do sistema: componentes, integrações, dados, implantação), **evidente** (há prova nas fontes de que foi decidida e implementada) e **estável** (vigorou, não foi um teste desfeito em seguida).

| Candidato | Evidência | Por que não é ADR |
|-----------|-----------|-------------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57` e os reverts `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Não é estável:** foi uma prova de conceito com prazo de duas semanas ("é teste. duas semanas e a gente decide"), revertida por completo em 2023-06-06. A arquitetura não mudou; nem como ADR `Rejected` ela se sustenta, porque o que houve foi um experimento, não uma decisão de arquitetura. A busca por nome continua com `ilike` no banco. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não é estrutural:** ferramenta de formatação de código, sem efeito em componentes, dados ou implantação. É convenção de desenvolvimento. |
| Upgrades de Laravel e PHP (5.8 → 6 → 8 → 9 → 10; PHP 7.4 → 8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05: "nada, só dependência") | **Não é estrutural:** manutenção de versão dentro da mesma escolha de stack da ADR-001; a API "não mudou nada pra fora". Também ficam fora as atualizações de imagem do PostgreSQL e do Redis (`ea99585`, `3962b4f`, `c83bd4a`) e as tags fixas do compose (`989d7cc`). |
| Ajuste de timeout, tentativas e backoff do job de lembrete | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não é estrutural:** parametrização operacional da fila da ADR-007 (`$timeout = 30`, `$tries = 3`, backoff 30/120/300 s, worker com `--timeout=60`). Corrige um desalinhamento de configuração; não muda a arquitetura. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3`; `ecca671`; `16d93d2` | **Não é estrutural nem uma decisão nova:** o e-mail deixou de ser o canal padrão em 2020 (`ecca671`, canal padrão `sms`) e ficou fora da cadeia de canais em 2023 (`16d93d2`); `5b4aca3` só apaga código sem uso. É consequência das ADR-008 e ADR-016. |
| Evento `AgendamentoStatusAlterado` e listeners (log de status, aviso da lista de espera) | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não é estrutural:** padrão de implementação interno ao monólito (evento síncrono do Laravel), sem novo componente, integração ou mudança de dados compartilhados. **Não é evidente** como decisão: não há rastro de discussão. |
| Extração do serviço de disponibilidade | `e3b2252`, `a09664a`, `8cd4f7d` | **Não é estrutural:** refatoração de código (mover a regra de horários livres para `app/Agenda/Disponibilidade.php`), sem mudança de comportamento ou de arquitetura. |
| Identificação do tenant pelo dono do token na API | `9356b12` | **Não é uma decisão própria:** correção que completa a ADR-015 (o header `X-Clinica` deixou de ser necessário com o schema único); está registrada como consequência na ADR-015 e na ADR-010. |
| Microsserviço da agenda e app consumindo GraphQL | `docs/ARQUITETURA.md` (seção "Próximos passos"), `fd9a487` | **Não é evidente nem estável:** plano registrado em 2019 que nunca foi implementado (nenhum commit). O sistema continua monólito (ADR-001) e a API é REST (ADR-009). |
| Regras de deploy (sem deploy na sexta, janela após 20h, congelamento de fim de ano) | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15); `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/geral.md` (2024-12-13); `a3612e0` | **Não é estrutural:** processo de engenharia, não arquitetura; não deixa marca no código. |
| Entrypoint do contêiner que aguarda o banco e roda migrations e seed | `eff7ee9`; `contexto/slack/arquitetura.md` (2025-03-11) | **Não é estrutural para o produto:** conveniência do ambiente de desenvolvimento (`docker/entrypoint.sh`), sem efeito na arquitetura de produção descrita nas fontes. |
| Sentry para erros | `2bc64ae`, `4e03756` | **Não é estrutural:** ferramenta operacional plugada por SDK, trocável sem alterar componentes ou dados. Aparece no HLD como parte da observabilidade. Também **não é evidente** como decisão: não há rastro de alternativas ou motivo. |
| Correção do fuso dos lembretes ("agora" no fuso da clínica) | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não é uma decisão:** hotfix de bug introduzido na reescrita da ADR-015; registrado como consequência negativa nela. |
