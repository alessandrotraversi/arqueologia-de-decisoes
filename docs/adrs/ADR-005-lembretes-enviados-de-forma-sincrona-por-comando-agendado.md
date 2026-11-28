# ADR-005: Lembretes enviados de forma síncrona por um comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Juliana Prado, Rafael Lima
- **Relações:**
  - superseded by [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía "lembrete do atendimento para o paciente por e-mail". A ata do kickoff já indicava o mecanismo em linhas gerais ("Lembretes: comando agendado no cron (detalhes com a Juliana)"). Era preciso decidir como o envio seria executado, com três clínicas em produção.

## Opções consideradas

- **Comando agendado que seleciona e envia na mesma execução, de forma síncrona** (escolhida).
- **Needs Input:** as fontes não registram outra alternativa avaliada em 2019 (por exemplo, fila). A fila só aparece como opção na discussão de 2020 que substituiu esta decisão.

## Decisão

Comando `lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos (o cron do servidor chama `schedule:run` a cada minuto). O comando percorre todas as clínicas, busca agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora pelo SMTP e grava `lembrete_enviado_em`.

Motivo registrado: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, #arquitetura, 2019-06-03). A Juliana confirmou depois que "quando eu escrevi isso eram 3 clínicas e rodava em 20 segundos".

## Consequências

### Positivas

- Implementação simples, sem infraestrutura adicional.
- Coluna `lembrete_enviado_em` como marcador de envio, que continua existindo no HEAD.

### Negativas

- O tempo do comando cresce com o número de clínicas e com a lentidão do SMTP (uma conexão por e-mail). Em 2020-02-10 a execução levou 14 minutos; como o agendamento é a cada 10, duas execuções se sobrepuseram e pacientes receberam o mesmo lembrete duas ou três vezes.
- Esse problema levou à substituição pela [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md) (`d79772d`: `lembretes:enviar` vira `lembretes:enfileirar`).

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail), `4115d91` (não mandar lembrete para agendamento cancelado), `d79772d` (substituição pelo enfileiramento).
- Arquivos (no histórico): `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php`; no HEAD: `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Lembretes"); `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11); `docs/ARQUITETURA.md` (seção "Lembretes").
