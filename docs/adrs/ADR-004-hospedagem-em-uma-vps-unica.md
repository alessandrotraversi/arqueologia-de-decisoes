# ADR-004: Hospedagem de produção em uma única VPS

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - superseded by [ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md)

## Contexto e problema

O MVP precisava de um ambiente de produção para três clínicas a partir de julho de 2019, com um time de duas pessoas e sem ninguém dedicado a infraestrutura.

## Opções consideradas

- **Uma VPS contratada pelo Rafael**, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor (escolhida).
- **Needs Input:** as fontes não registram nenhuma alternativa avaliada (nuvem pública, PaaS, hospedagem gerenciada). Falta saber se houve comparação.

## Decisão

Produção numa única VPS, com o Rafael cuidando do servidor e dos backups; deploy por `scripts/deploy.sh` via SSH e o `schedule:run` chamado pelo cron do servidor (`scripts/crontab`).

**Needs Input:** a ata do kickoff registra a decisão ("Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups"), mas não o motivo. Custo, simplicidade e familiaridade do CTO são hipóteses plausíveis que **não** aparecem nas fontes.

## Consequências

### Positivas

- Ambiente simples, um único servidor, deploy com um script de 20 linhas.

### Negativas

- Recursos compartilhados: o #arquitetura registra o SMTP da VPS lento à tarde e o PostgreSQL "apertado na VPS de tarde" (2020-02-11/12), o que pesou na escolha da fila ([ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Operação manual: disco em 85% por dumps antigos em 2020-05-06.
- Ponto único de falha; o deploy (`php artisan down` → `git pull` → migrations) deixava o sistema fora do ar durante a atualização.
- O estado local da VPS (anexos em disco e sessões em arquivo) impediu, mais tarde, rodar mais de uma instância ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](ADR-013-sessoes-no-redis.md)).

A VPS foi desligada após a migração para a AWS em junho de 2021 ([ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md)); o script de deploy foi removido em `cad4e26`.

## Evidências

- Commits: `48fa4b5` (script de deploy na VPS e crontab), `cad4e26` (remove o script de deploy da VPS).
- Arquivos (no histórico): `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`; `docs/ARQUITETURA.md` (seção "Infraestrutura").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Hospedagem"); `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12, 2020-05-06, 2021-06-07).
