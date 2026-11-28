# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

No mesmo dia do problema dos anexos ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)), com a segunda instância atrás do balanceador, usuários do painel começaram a ser "deslogados do nada". A sessão era a padrão do Laravel, em arquivo no servidor (`docs/ARQUITETURA.md`): "trocou de instância, perdeu a sessão" (Juliana, 2021-08-10).

## Opções consideradas

- **Sessão no Redis que já existia** (ElastiCache, já usado pela fila da [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)) — escolhida.
- **Needs Input:** as fontes não registram alternativas avaliadas (sessão no banco, cookie, sticky session no balanceador).

## Decisão

"no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael, 2021-08-10).

## Consequências

### Positivas

- Sessão compartilhada entre instâncias; mudança de configuração, sem código novo.
- No HEAD, `config/session.php` tem `redis` como padrão e o `.env.example` usa `SESSION_DRIVER=redis`.

### Negativas

- O Redis passa a ser dependência do login no painel: se ele cair, cai a fila, o cache e as sessões ao mesmo tempo.
- Sessões ficam sujeitas à política de memória/expiração do Redis.

## Evidências

- Commits: `4e96d46` (sessões no Redis).
- Arquivos: `config/session.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-18); `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões"); `docs/ARQUITETURA.md` (seção "Autenticação", estado anterior).
