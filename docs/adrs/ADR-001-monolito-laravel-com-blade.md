# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:** nenhuma declarada nesta ADR (a [ADR-009](ADR-009-api-rest-versionada-na-url.md) depende desta)

## Contexto e problema

Em abril de 2019 a Horalis precisava entregar um MVP de agendamento para três clínicas parceiras em **três meses**, com as parceiras usando em produção no começo de julho, porque a primeira mensalidade começava a contar nessa data. O time técnico era de duas pessoas (Rafael e Juliana). As telas do MVP eram formulários e listagens: agenda, cadastro de pacientes, marcação e cancelamento.

A pergunta era como construir o sistema: um único projeto com telas no servidor ou um back-end separado de um front-end rico.

## Opções consideradas

1. **Monólito PHP/Laravel com views Blade renderizadas no servidor**, sem front-end separado.
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1: um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade e sem build de JavaScript.

Motivos registrados na ata do kickoff:

- o time domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo não há espaço para aprender stack nova nem para manter dois projetos (API + front);
- as telas do MVP não precisam de interface muito dinâmica.

A opção 2 foi descartada porque ninguém do time tinha experiência real com Node + React e o prazo não comportava a curva de aprendizado. O Rafael registrou que poderia fazer sentido rever "se houver app ou front mais rico".

**Sobre a data:** a ata formaliza a decisão em 2019-04-02, mas o projeto já tinha sido criado em Laravel e o scaffolding de front-end removido no dia anterior (`92b00f0`, "vamos de blade puro"). Adotei a data do commit, porque é a evidência mais antiga de que a decisão já estava tomada; a ata é a fonte do porquê.

## Consequências

### Positivas

- Um único projeto, um único deploy e um único time, compatível com o prazo do MVP (MVP no ar em 2019-07-01, segundo o #arquitetura).
- Quando surgiu o app do paciente, a API foi construída **dentro do mesmo monólito**, em `routes/api.php`, reaproveitando models e regras ([ADR-009](ADR-009-api-rest-versionada-na-url.md)).
- No HEAD o sistema continua sendo um monólito Laravel 10 / PHP 8.2 com painel em Blade (`resources/views/`) e CSS simples em `public/css/painel.css`.

### Negativas

- Toda a carga (painel, API, comandos agendados e jobs) roda sobre a mesma base de código; o isolamento de execução só veio depois, com containers separados para worker e scheduler a partir da mesma imagem ([ADR-007](ADR-007-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md)).
- O plano de "separar a agenda num microsserviço em 2020", registrado em `docs/ARQUITETURA.md`, nunca foi executado; o documento de 2019 ficou desatualizado nesse ponto.
- Sem front-end rico, a interface do painel depende de recarregar páginas.

## Evidências

- Commits: `c5c258b` (projeto inicial em Laravel 5.8), `92b00f0` (2019-04-01, remove o front-end do skeleton: "vamos de blade puro"), `5a498bb` (layout base do painel em Blade).
- Arquivos: `routes/web.php`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `composer.json`, `docs/ARQUITETURA.md` (seção "Visão geral").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Stack e forma de construir o sistema"); `contexto/slack/arquitetura.md` (2021-02-17: "a api mora no mesmo monolito").
