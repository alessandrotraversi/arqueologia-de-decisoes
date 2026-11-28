# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relações:**
  - amends [ADR-008](ADR-008-sms-via-twilio-atras-da-interface-canallembrete.md)

## Contexto e problema

Desde 2020 as clínicas pediam lembretes por WhatsApp ("eu peço isso desde 2020", Helena), adiado na [ADR-008](ADR-008-sms-via-twilio-atras-da-interface-canallembrete.md) porque o WhatsApp oficial era burocrático. O SMS era caro por mensagem e lido bem menos. Um piloto com 40 clínicas em julho e agosto de 2023 mediu as faltas caindo de 18% (SMS) para 11% (WhatsApp).

## Opções consideradas

1. **Continuar só no SMS.** Descartada: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
2. **WhatsApp por um BSP (intermediário).** Dois BSPs foram avaliados; descartados porque "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).
3. **WhatsApp direto pela Cloud API da Meta.** "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

## Decisão

Opção 3, como canal principal em todas as clínicas a partir de 2023-09-12, **emendando** a [ADR-008](ADR-008-sms-via-twilio-atras-da-interface-canallembrete.md): o canal deixa de ser único e passa a ser uma cadeia ordenada. O WhatsApp só é usado para paciente com opt-in (`aceita_whatsapp`); sem aceite, ou se a mensagem falhar, sai SMS como antes. Implementado como mais uma implementação de `CanalLembrete` (`WhatsAppCloud`) e um `CanalComFallback` montado pela `FabricaDeCanais` a partir de `config('lembretes.canais')`, hoje `['whatsapp', 'sms']`.

## Consequências

### Positivas

- Faltas menores nas clínicas do piloto (18% → 11%).
- Quase sem mudança no job: a interface de 2020 absorveu o novo canal.
- O SMS continua cobrindo pacientes sem opt-in e falhas do WhatsApp.

### Negativas

- Dependência de mais um provedor externo (Meta), de template aprovado e de um número configurado (`WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_TEMPLATE`).
- Necessidade de coletar e manter o opt-in do paciente (no painel; no app, prometido "na próxima versão").
- Se o WhatsApp falhar depois de a mensagem ter saído, o fallback pode gerar envio duplicado por SMS.
- O canal de e-mail ficou sem uso na cadeia e foi removido do código em `5b4aca3`.

## Evidências

- Commits: `174d1ba` (canal de whatsapp pela cloud api), `e1dc55f` (opt-in de whatsapp no cadastro), `16d93d2` (whatsapp como canal principal com fallback para sms), `0e38e8f` (testes do fallback), `5b4aca3` (remoção do canal de e-mail).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10).
