# ADR-008: SMS via Twilio como canal de lembrete, atrás da interface `CanalLembrete`

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)
  - depends on [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

Em março de 2020 a Helena ouviu de seis clínicas que "paciente não lê e-mail"; a Odonto Vila Mariana mediu faltas de 22% em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp. O lembrete era só por e-mail, enviado pelo job da [ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md).

## Opções consideradas

1. **Continuar só no e-mail**, melhorando texto e horário (por exemplo, 24h e 2h antes), proposta do Marcos. Descartada: "o paciente não abre o e-mail, não é questão de horário" (Helena), com o Rafael concordando.
2. **WhatsApp oficial.** Adiada: "bem burocrático" naquele momento (Juliana).
3. **SMS por um provedor externo.** "Provedor externo, não vou inventar nada" (Rafael).

**Needs Input:** sobre o provedor, a fonte só diz que o Rafael "olhou o Twilio, API simples e tem número brasileiro". Não há registro de comparação com outros provedores de SMS.

## Decisão

SMS via Twilio. Para não acoplar o job ao provedor e já preparar o WhatsApp que a Helena pediu ("um dia vai ter WhatsApp, deixa preparado"), o job deixa de chamar o envio direto: é criada a interface `CanalLembrete` com `enviar($paciente, $mensagem)`; o e-mail vira uma implementação e o SMS outra. Por enquanto, um canal único para todas as clínicas, escolhido no `.env` (`LEMBRETES_CANAL`, padrão `sms` desde `ecca671`).

## Consequências

### Positivas

- Trocar ou somar canal virou "mais uma implementação". Em 2023 o WhatsApp entrou assim, "quase não mexemos no job"; nas palavras da Juliana, "a interface de 2020 se pagou" ([ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).
- Permitiu um canal `log` para desenvolvimento (`8e6ba6a`) e testes dos canais sem chamar provedores.

### Negativas

- Custo por mensagem ("uns centavos" por SMS) e dependência de um provedor externo; instabilidade do Twilio em 2024-03-11 deixou jobs presos e lembretes repetidos (#arquitetura, 2024-03-12).
- Necessidade de normalizar telefones (`13eb367`, telefone sem DDD; `app/Lembretes/Telefone.php`).
- Canal único global: a clínica não escolhe o canal.

## Evidências

- Commits: `850b301` (interface de canal para os lembretes), `8aad430` (canal de SMS Twilio), `ecca671` (config dos lembretes no env), `8e6ba6a` (canal log em dev), `13eb367` (telefone sem DDD).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/LogCanal.php`, `config/lembretes.php`; no histórico: `app/Lembretes/Canais/EmailCanal.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16, 2024-03-12); `contexto/slack/geral.md` (2023-09-12).
