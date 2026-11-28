# ADR-007: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-005](ADR-005-lembretes-enviados-de-forma-sincrona-por-comando-agendado.md)

## Contexto e problema

Em fevereiro de 2020 a Clínica Movimento reclamou de pacientes recebendo o mesmo lembrete duas ou três vezes. O `lembretes:enviar` ([ADR-005](ADR-005-lembretes-enviados-de-forma-sincrona-por-comando-agendado.md)) levou 14 minutos numa execução; como roda a cada 10, a execução seguinte começava antes da anterior acabar e as duas pegavam os mesmos agendamentos. O envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde.

## Opções consideradas

1. **Só `withoutOverlapping` no schedule** (paliativo). Resolve a duplicação, mas a execução seguinte só pula e os lembretes atrasam: "resolve a duplicação, não o tempo" (Juliana).
2. **Fila com driver `database`.** Mais fácil, sem serviço novo. Descartada pelo Rafael: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no PostgreSQL "que já fica apertado na VPS de tarde", e havia a dúvida de em qual schema a tabela ficaria (ver [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)).
3. **Amazon SQS.** Descartada porque a empresa não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".
4. **Redis com worker em container separado.** Leve, sobe ao lado da aplicação.

## Decisão

Opção 4, com o `withoutOverlapping` junto. O comando passa a se chamar `lembretes:enfileirar`: só seleciona o que tem de sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` (separada da `default` "pq vai ter outras coisas lá"). Uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes. Worker dedicado com supervisor.

## Consequências

### Positivas

- O enfileiramento passou a rodar em cerca de 3 segundos, e não houve mais reclamação de duplicado (#arquitetura, 2020-02-17/18).
- O envio ficou isolado do comando, com novas tentativas e tabela de jobs falhos (`6252025`); isso permitiu reprocessar lembretes com `queue:retry` no incidente de 2022-04-12 (postmortem, "O que funcionou").
- O job virou o ponto de extensão para os canais da [ADR-008](ADR-008-sms-via-twilio-atras-da-interface-canallembrete.md).
- No HEAD: `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping`, trava `Cache::add` por agendamento, job na fila `notificacoes`, worker `queue:work redis --queue=notificacoes,default`.

### Negativas

- Mais um serviço para operar (Redis) e mais um processo (worker).
- Parâmetros de timeout e tentativas precisam ser coerentes entre job, worker e `retry_after`; em 2024-03-11 um desalinhamento fez o worker matar jobs que já tinham enviado o SMS, gerando repetidos (`83763e2`).
- O Redis passou a concentrar fila, cache e, depois, sessões ([ADR-013](ADR-013-sessoes-no-redis.md)).

## Evidências

- Commits: `e4cf1d5` (2020-02-12, Redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18; decisão em 2020-02-12); `docs/postmortems/2022-04-12-deploy-travado.md`.
