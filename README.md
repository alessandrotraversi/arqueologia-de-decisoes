# Arqueologia de Decisões — Horalis

Reconstrução das decisões arquiteturais da Horalis (SaaS de agendamento para clínicas, 2019–2025) e do retrato da arquitetura atual, a partir do código, do histórico do git e dos rastros deixados pelo time. Enunciado original: [README do repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md).

Regra que guiou tudo: **o que não tem prova não entra**. Cada afirmação de motivo cita um rastro; onde nenhuma fonte responde, a ADR diz **Needs Input** e o que falta saber.

## Como navegar a entrega

Ordem sugerida de leitura:

1. **[`docs/adrs/README.md`](docs/adrs/README.md)** — índice: linha do tempo das 16 ADRs, grafo Mermaid das relações, lista de Needs Input e os 13 candidatos avaliados que **não** viraram ADR (regra dos 3 Es).
2. **As ADRs** em [`docs/adrs/`](docs/adrs/) (`ADR-001` a `ADR-016`, formato MADR em português). Para entender as histórias principais, leia nesta ordem:
   - multi-tenancy: ADR-002 → ADR-003 → ADR-014 → ADR-015 (a ADR-015 traz a divergência entre fontes sobre o motivo);
   - lembretes: ADR-005 → ADR-007 → ADR-008 → ADR-016;
   - infraestrutura: ADR-004 → ADR-011 (Needs Input) → ADR-012 e ADR-013;
   - app do paciente: ADR-001 → ADR-009 → ADR-010.
3. **[`docs/HLD.md`](docs/HLD.md)** — a Horalis como está no HEAD: objetivo técnico, arquitetura geral, componentes, fluxos, modelo de dados, interfaces, escalabilidade, segurança, observabilidade e 13 riscos.
4. **[`docs/c4/`](docs/c4/)** — `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers, com tecnologia/protocolo em cada relação) e `horalis-c3.puml` (componentes da aplicação Laravel).

Fontes originais (não alteradas): o código, o histórico do git, `docs/ARQUITETURA.md` (2019, desatualizado), `docs/postmortems/` e `contexto/`.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (modelo Claude Opus 5.5), no terminal do repositório | Ferramenta principal. Leu os rastros, rodou `git log`/`git show` sobre os 163 commits, cruzou commits com mensagens de Slack/atas, redigiu ADRs, HLD, C4 e este README, e escreveu os scripts de verificação. |
| **Script Python de verificação** (gerado com o Claude Code, fora do repositório) | Reproduz o fluxo do avaliador sobre as ADRs: nome e numeração, status, data e ordem, seções obrigatórias, `git cat-file -e` em cada hash citado, `git log main -- <caminho>` em cada caminho entre crases, links, reciprocidade de `supersedes`/`amends` e coerência entre metadados e setas do Mermaid. |
| **PlantUML oficial** (`plantuml.jar` 1.2025.4 rodando num contêiner Java) | `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`, o mesmo comando do avaliador, mais renderização em PNG para revisão visual. |

Os plugins de ADR e C4 do curso não foram usados: o gerador de ADRs traduz status e "Needs Input" e não cita commits (o enunciado avisa), e o gerador de C4 parte de um FDD que este repositório não tem. Usei o formato MADR e a biblioteca C4-PlantUML diretamente, com o código e o `docker-compose.yml` no lugar do FDD.

## Como o trabalho foi organizado

1. **Rastros primeiro.** `contexto/LEIA-ME.md` (o que se perdeu), depois `docs/ARQUITETURA.md` (o retrato de 2019), o postmortem de 2022, as duas atas, o e-mail da DPO e os dois canais do Slack. Saída: uma lista de "momentos de decisão" com data, quem e o porquê declarado.
2. **Histórico do git.** `git log --reverse --name-status` completo, com atenção a commits que criam/apagam arquivos estruturais (middlewares, comandos, migrations movidas entre pastas, `docker-compose.yml`, `config/`), e `git show` nos pontos de virada (por exemplo `7a4da6a`, `d79772d`, `850b301`, `827b1b7`, `9356b12`, `16d93d2`). Saída: para cada momento de decisão, os commits que a implementam e a janela de datas.
3. **Código no HEAD.** Rotas, middlewares, models, tenancy, jobs, canais, configs e migrations, para saber o que ainda vale.
4. **Triagem pela regra dos 3 Es.** Cada candidato foi classificado como ADR ou descartado (estrutural? evidente? estável?). Ficaram 16 ADRs e 13 descartes justificados.
5. **ADRs, em ordem cronológica**, cada uma conferida pelo script de verificação antes de seguir.
6. **Índice** com linha do tempo, grafo e descartes; o script confere que toda relação dos metadados tem seta e vice-versa.
7. **HLD**, escrito a partir do código do HEAD (não do `ARQUITETURA.md`), linkando só ADRs vigentes; o que só os rastros sustentam (infra de produção na AWS) está marcado como tal.
8. **C4** derivado do HLD e do `docker-compose.yml`; `-checkonly` rodado já no primeiro nível, com um arquivo propositalmente quebrado como controle para provar que o check falha quando deve (saiu 200).
9. **Este README.**

## Como a sessão foi conduzida

Prompt inicial (escrito por mim, com o enunciado completo colado):

```text
olha esse projeto e observa o enunciado (<enunciado completo colado>).
Tenta resolver e no final gera um relatorio no chat validando todo os
requisitos para o envio.
```

A partir daí, o Claude conduziu a investigação de forma autônoma. Para cada decisão candidata, antes de redigir qualquer ADR:

- Identificou o commit que introduz a decisão e registrou o hash.
- Cruzou o commit com as fontes textuais (atas, e-mail, Slack, postmortem) para recuperar data, autor e motivo declarado.
- Listou apenas as alternativas que aparecem nas fontes; onde nenhuma fonte responde, anotou "Needs Input" e descreveu o que falta saber.
- Quando duas fontes divergem sobre o motivo, transcreveu as duas versões, escolheu a mais próxima da data da decisão e justificou a escolha.
- Definiu a janela da decisão (primeiro registro até o último commit de implementação) e fixou a data da ADR dentro dela.
- Avaliou o candidato pela regra dos 3 Es antes de abrir o arquivo.

Depois de rascunhar todas as ADRs, o Claude gerou um script Python de verificação e o especificou assim (prompt que escreveu para si mesmo ao planejar o script):

```text
Gera um script Python que reproduza o fluxo do avaliador sobre docs/adrs/.
Para cada ADR-NNN-*.md diretamente na pasta:
  - valida nome e numeração contínua a partir de 001;
  - extrai os campos status e date dos metadados e verifica valores permitidos;
  - confirma que a numeração segue a ordem das datas;
  - verifica presença das seções obrigatórias (contexto, opções, decisão,
    consequências positivas e negativas);
  - extrai todos os hashes de commit citados e roda `git cat-file -e <hash>`;
  - extrai todos os tokens entre crases que parecem caminhos e roda
    `git log main -- <caminho>` para confirmar que existem no histórico;
  - verifica reciprocidade de cada par supersedes/amends: se A declara
    supersedes B, B tem de declarar superseded by A, e vice-versa;
  - verifica que toda relação declarada nos metadados tem seta no Mermaid
    do docs/adrs/README.md, e que nenhuma seta do Mermaid está ausente
    nos metadados.
Imprime um resumo e termina com código 1 se qualquer verificação falhar.
```

O script rodou fora do repositório; saída: 16 ADRs, 13 pares de relação, 0 erros.

## Onde a IA errou e como foi percebido

1. **Data do monólito.** A primeira versão datava a ADR-001 em 2019-04-02, dia da ata do kickoff que "decide" o monólito em Blade. O `git log` mostrou `c5c258b` e `92b00f0` ("remove frontend do skeleton, vamos de blade puro") em **2019-04-01**, um dia antes da reunião. Como a janela da decisão começa no primeiro registro, a data foi corrigida para 2019-04-01 (o mesmo vale para a ADR-002, PostgreSQL, já configurado nesse commit), e a ADR explica que a ata é a fonte do porquê, não da data.
2. **Remoção do canal de e-mail tratada como decisão sem motivo.** A IA propôs uma ADR "remoção do canal de e-mail" (`5b4aca3`, 2023-12-05) marcada como Needs Input. Conferindo `config/lembretes.php` em `ecca671` e `16d93d2`, o e-mail já deixara de ser o canal padrão em 2020 e saíra da cadeia de canais em 2023; `5b4aca3` só apaga código morto. Virou candidato descartado, citado como consequência nas ADR-008 e ADR-016.
3. **PoC do Meilisearch como ADR `Rejected`.** A IA sugeriu registrar a busca com Scout/Meilisearch como ADR com status Rejected. O #geral mostra um teste com prazo ("duas semanas e a gente decide") e três reverts em 2023-06-06: não é estável e não mudou a arquitetura. Foi para a lista de descartes.
4. **Repetir a ata como se fosse o código.** O primeiro esboço do HLD ia dizer que "os jobs carregam o `tenant_id` no payload", como prevê a ata de 2022-05-20. O `app/Jobs/EnviarLembreteAgendamento.php` só recebe o id do agendamento e roda sem tenant no contexto. O HLD passou a descrever o código e registra a divergência como risco (R2); a ADR-015 também a menciona.
5. **Caminhos "inventados" sem querer.** O verificador acusou seis tokens entre crases que pareciam caminhos mas não existem no repositório (rotas como `/api/v1`, pacotes como `tymon/jwt-auth`, a imagem `adobe/s3mock`, e uma referência a `storage/app/anexos`, diretório que nunca foi versionado). Foram reescritos fora de crases para não serem lidos como evidência de arquivo.
6. **Relação C2 sem tecnologia.** A primeira versão do `horalis-c2.puml` tinha `Rel(paciente, app_mobile, "Usa")` sem protocolo; a revisão do PNG mostrou o buraco e a relação ganhou a tecnologia, como o critério exige.

## Verificações executadas

- Script de verificação das ADRs e do índice: 16 ADRs, 13 pares de relação, **0 erros**.
- `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`: código de saída **0** (controle negativo: 200).
- `git diff --stat 683762f -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'`: vazio.
