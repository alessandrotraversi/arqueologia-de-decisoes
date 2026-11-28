# ADR-014: Criptografia por campo de CPF e notas clínicas, com hash com chave para busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), por orientação de Paula Mendes (DPO, consultoria externa)
- **Relações:** nenhuma declarada nesta ADR (a [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) depende desta)

## Contexto e problema

Depois do incidente de 2022-04-12, a equipe avaliava deixar de separar cada clínica num schema próprio ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) e passar a guardar os dados de todas juntas. Consultada, a DPO respondeu por escrito em 2022-05-03 que isso não é proibido pela LGPD, mas "muda o nível de proteção que hoje vem 'de graça' pela separação". CPF e notas clínicas (dado de saúde, sensível) ficariam em texto claro numa base compartilhada, e a recepção busca paciente por CPF o tempo todo.

## Opções consideradas

1. **Confiar na criptografia em repouso do banco gerenciado** (já ativa no RDS). Insuficiente segundo a DPO: protege contra levarem o disco ou um backup, não contra acesso pela aplicação ou consulta mal escrita que traga registros de outra clínica.
2. **Unificar primeiro e criptografar depois.** Rejeitada pela DPO: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'".
3. **Criptografia em nível de campo feita pela aplicação**, com um hash com chave do CPF guardado ao lado para permitir a busca, antes de qualquer unificação.

## Decisão

Opção 3, aceita pelo Rafael em 2022-05-04 ("Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu"):

- `cpf` (pacientes) e `notas_clinicas` (agendamentos) com o cast `encrypted` do Laravel;
- coluna `cpf_hash` com HMAC-SHA256 dos dígitos do CPF, usando uma chave própria (`CPF_HASH_KEY`) separada do banco;
- comando `pacientes:criptografar` para converter os dados existentes;
- conversão concluída como condição para iniciar a unificação ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).

## Consequências

### Positivas

- Quem lê a tabela diretamente vê só texto cifrado; só a aplicação, com a chave, lê o conteúdo.
- A busca por CPF continua funcionando por igualdade de hash (`PacienteController@busca`), e o cadastro usa o hash para impedir CPF duplicado.
- Testes automatizados da criptografia e da busca (`0b019de`).

### Negativas

- Não há busca parcial nem ordenação por CPF ou notas clínicas; relatórios em SQL não leem esses campos.
- Dependência das chaves: perder ou trocar a `APP_KEY` sem recriptografar torna `cpf` e `notas_clinicas` ilegíveis; trocar a `CPF_HASH_KEY` exige recalcular todos os `cpf_hash`.
- A coluna `cpf` teve de virar `text` para caber o valor cifrado (`1be1d22`).

## Evidências

- Commits: `1be1d22` (criptografia de cpf e notas clínicas), `98ff77d` (busca de paciente por cpf com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `app/Http/Controllers/PacienteController.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO de 2022-05-03 e resposta do Rafael de 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
