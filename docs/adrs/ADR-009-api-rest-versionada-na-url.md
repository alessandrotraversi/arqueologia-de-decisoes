# ADR-009: API REST para o app do paciente, versionada na URL e dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Marcos Teixeira
- **Relações:**
  - depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)
  - relates to [ADR-010](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)

## Contexto e problema

Em fevereiro de 2021 foi fechado o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo é Blade"; o app precisava de uma API. App de loja não permite forçar atualização: "tem paciente que vai ficar meses com a versão velha instalada", então a API não pode quebrar contrato.

## Opções consideradas

1. **REST com a versão na URL** (/api/v1/...), proposta da Beatriz: fácil de enxergar no log e de rotear; no app é só a base URL.
2. **Versão no header.** Levantada pelo Marcos como "mais correta"; descartada pela simplicidade da opção 1.
3. **GraphQL.** O `docs/ARQUITETURA.md` de 2019 listava como próximo passo "App do paciente em React Native, consumindo uma API GraphQL". **Needs Input:** nenhuma fonte registra por que o GraphQL foi abandonado; na discussão de 2021 ele não é mencionado.

## Decisão

API REST com a versão na URL, /api/v1, morando no mesmo monólito, em `routes/api.php` ("a api mora no mesmo monolito"). Se o contrato mudar muito, nasce uma /api/v2 e a v1 continua viva até os pacientes atualizarem.

## Consequências

### Positivas

- O app 3.0 (2023) continuou na /api/v1, sem precisar de v2 (#arquitetura, 2023-08-01); o upgrade para Laravel 10 "não mudou nada pra fora".
- Mudanças posteriores entraram de forma compatível: paginação (`1cd87ff`), dados do profissional e do serviço (`5da94bb`), reagendamento por um campo opcional `reagendar_de` no mesmo `POST` (`09c6423`).
- A API reaproveita models, escopo de tenant e o serviço de disponibilidade do painel (`8cd4f7d`).

### Negativas

- Todo campo novo precisa ser opcional para não quebrar versões antigas do app; o contrato é mantido por disciplina e testes, sem especificação versionada no repositório (o rascunho ficou num workspace do Postman, cujo link chegou a quebrar em 2022-01-19).
- Painel e API compartilham processo e banco: carga do app afeta o painel.

## Evidências

- Commits: `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `09c6423` (reagendamento pelo app).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2022-01-19, 2023-07-05, 2023-08-01); `docs/ARQUITETURA.md` (seção "Próximos passos").
