# ADR-010: Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
- **Relações:**
  - relates to [ADR-009](ADR-009-api-rest-versionada-na-url.md)

## Contexto e problema

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) precisava autenticar pacientes. Requisito levantado na discussão: conseguir **revogar** o acesso, por exemplo quando o paciente perde o celular ou a clínica bloqueia o paciente.

## Opções consideradas

1. **JWT com tymon/jwt-auth**, proposta da Beatriz (usava no emprego anterior). Problema apontado pela Juliana: "jwt stateless é chato de revogar". As saídas (blacklist no cache ou token curto com refresh) foram vistas pelo Rafael como "reinventar sessão em cima de jwt".
2. **Laravel Sanctum**: token opaco guardado no banco; "revogar é apagar a linha". Pacote oficial do Laravel, "menos uma dependência de terceiro".

## Decisão

Sanctum, com um token por dispositivo. O paciente troca e-mail, senha e slug da clínica por um token Bearer (rota POST auth/token da v1).

## Consequências

### Positivas

- Revogação simples (apagar o registro em `personal_access_tokens`).
- Sem dependência de terceiros para autenticação; laravel/sanctum segue no `composer.json` do HEAD.
- Desde a unificação ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)) a clínica é identificada pelo dono do token, sem header extra (`9356b12`).

### Negativas

- Cada requisição autenticada consulta o banco para validar o token.
- Na época do schema por clínica ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) a tabela de tokens ficava no schema da clínica, o que exigiu mandar o slug no login e no header `X-Clinica` (#arquitetura, 2021-02-18); isso só foi removido em 2022.
- No HEAD `config/sanctum.php` está com `expiration` nulo: os tokens não expiram sozinhos (ver riscos no HLD).

## Evidências

- Commits: `4381c6b` (instala o Sanctum), `e75f608` (login do paciente por token), `9356b12` (tenant identificado pelo dono do token), `40d1dc9` (migration `expires_at` nos tokens no upgrade para Laravel 10).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
