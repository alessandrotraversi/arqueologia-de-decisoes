# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma declarada nesta ADR (a [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) depende desta)

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos. A escolha aparece no código desde o primeiro commit (`DB_CONNECTION=pgsql` e serviço `postgres:11` no `docker-compose.yml` de `c5c258b`) e é registrada na ata do kickoff só como fato consumado: "Banco: Postgres (o Rafael já deixou configurado)".

## Opções consideradas

- **PostgreSQL** (escolhida).
- **Needs Input:** as fontes não registram nenhuma alternativa avaliada (MySQL/MariaDB, que é o padrão mais comum em projetos Laravel, não aparece em nenhum rastro). Falta saber se houve comparação e com quais opções.

## Decisão

Usar PostgreSQL como banco único da aplicação.

**Needs Input:** o motivo da escolha não está nas fontes. A ata diz apenas que o Rafael "já deixou configurado". Falta saber por que PostgreSQL: experiência do CTO, recurso específico (por exemplo, schemas, usados logo depois na [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) ou outro critério. Não é possível afirmar, pelas fontes, que o suporte a schemas foi o motivo; a ata do kickoff trata o banco (item 2) antes e separadamente do isolamento por clínica (item 3).

## Consequências

### Positivas

- O isolamento por schema da [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) só foi viável porque o PostgreSQL tem schemas e `search_path` por conexão.
- Recursos específicos usados no HEAD: busca de pacientes por nome com `ilike` (`app/Http/Controllers/PacienteController.php`).
- Banco gerenciado disponível na AWS (RDS), usado em produção a partir de 2021 ([ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md)); versões atualizadas ao longo do tempo até o PostgreSQL 16 no ambiente de desenvolvimento (`c83bd4a`).

### Negativas

- Consultas com `ilike` e SQL específico prendem o código ao PostgreSQL.
- O banco concentra todas as clínicas numa única instância; a ata de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`, opção b) cita o limite de conexões do RDS como preocupação.

## Evidências

- Commits: `c5c258b` (2019-04-01, `.env.example` com `DB_CONNECTION=pgsql` e `docker-compose.yml` com `postgres:11`), `c83bd4a` (PostgreSQL 16 no compose).
- Arquivos: `config/database.php`, `docker-compose.yml`, `.env.example`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Banco: Postgres (o Rafael já deixou configurado)"); `docs/ARQUITETURA.md` ("O banco é PostgreSQL").
