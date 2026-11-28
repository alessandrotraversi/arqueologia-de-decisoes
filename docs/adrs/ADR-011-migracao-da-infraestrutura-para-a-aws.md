# ADR-011: Migração da infraestrutura de produção da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** **Needs Input** (o anúncio é do Rafael Lima; não há registro de quem participou da decisão)
- **Relações:**
  - supersedes [ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md)

## Contexto e problema

Até 2021 a produção rodava numa única VPS ([ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md)). A decisão de sair dela aparece nas fontes **só depois de executada**: em 2021-06-07 o Rafael registra no #arquitetura que "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

O único rastro anterior que cita a AWS é de 2020-02-12, quando o Rafael descartou o SQS por não estar na AWS: "se um dia a gente for pra lá a gente revê". Ele não explica uma decisão de migrar.

## Opções consideradas

- **AWS com serviços gerenciados** (RDS para PostgreSQL, ElastiCache para Redis, aplicação e worker em containers atrás de um balanceador) — a opção executada.
- **Needs Input:** nenhuma alternativa (permanecer na VPS, VPS maior, outro provedor de nuvem) está registrada.

## Decisão

Produção na AWS: PostgreSQL no RDS, Redis no ElastiCache, aplicação e worker rodando lá, atrás de um balanceador, com deploy por pipeline. A preparação aparece no código antes do anúncio (`69b2887`, 2021-05-11: proxies confiáveis para rodar atrás do load balancer e log em `stderr`) e a limpeza da VPS logo depois (`cad4e26`, remoção do script de deploy, crontab e supervisor; `d93c79b`, scheduler em contêiner próprio no lugar do cron do servidor).

**Needs Input:** o **motivo** da migração não está em nenhuma fonte. Hipóteses como escalar para mais instâncias, reduzir operação manual (disco cheio, backups) ou contratar alguém de infra são plausíveis pelo contexto, mas nenhuma é afirmada por quem decidiu. Também falta a **data exata da decisão**: a data desta ADR é a do registro no Slack (2021-06-07), não a da decisão, que foi anterior a 2021-05-11.

## Consequências

### Positivas

- Banco e Redis gerenciados; o postmortem de 2022 descreve RDS, ElastiCache, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker e deploy pela pipeline.
- Tornou possível rodar mais de uma instância da aplicação, o que expôs o estado local e levou às [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessoes-no-redis.md).
- Logs em `stderr`, adequados a containers.
- O agendador passou a ser um processo próprio (`schedule:work`), sem depender do cron de um servidor.

### Negativas

- Custo e operação de vários serviços gerenciados; a ata de 2022-05-20 já cita o limite de conexões do RDS como preocupação.
- A infraestrutura de produção não está descrita no repositório (não há código de infraestrutura); o que se sabe dela vem dos rastros.

## Evidências

- Commits: `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `.env.example`; no histórico: `scripts/deploy.sh`, `scripts/crontab`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07, 2021-08-10); `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").
