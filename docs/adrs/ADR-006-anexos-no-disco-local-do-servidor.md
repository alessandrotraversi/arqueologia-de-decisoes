# ADR-006: Anexos guardados no disco local do servidor

- **Status:** Superseded
- **Data:** 2019-06-07
- **Decisores:** Juliana Prado (autora do commit); demais decisores **Needs Input**
- **Relações:**
  - superseded by [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A recepção precisava anexar exames e documentos aos agendamentos. Esses arquivos contêm dados de saúde e só podem ser vistos pela equipe da clínica logada.

## Opções consideradas

- **Disco local do servidor**, num disco Laravel próprio chamado `anexos` (escolhida).
- **Needs Input:** nenhuma alternativa (armazenamento de objetos, banco) aparece nas fontes de 2019.

## Decisão

Arquivos gravados no disco local `anexos` (driver `local`, numa subpasta "anexos" do diretório de storage da aplicação), separados por agendamento. O download passa pelo Laravel (rota GET de anexos por id), que confere o login antes de entregar o arquivo (`docs/ARQUITETURA.md`).

**Needs Input:** o motivo não está registrado. A decisão só aparece no commit `33e9bfb` e na descrição do `docs/ARQUITETURA.md`, sem discussão. Falta saber se foi escolha deliberada (por exemplo, pela VPS única da [ADR-004](ADR-004-hospedagem-em-uma-vps-unica.md)) ou apenas o caminho padrão do framework.

## Consequências

### Positivas

- Simples na VPS única; controle de acesso feito pela própria aplicação.

### Negativas

- O arquivo existe só no servidor que recebeu o upload. Quando a segunda instância entrou no balanceador (2021-08-09), anexos passaram a dar 404 "uma vez sim, uma vez não" e a instância extra teve de ser retirada (#arquitetura, 2021-08-10).
- Ocupação do disco da VPS e backup dos arquivos por conta do servidor.

Substituída pela [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md); os cerca de 41 mil arquivos foram copiados para o S3 e apagados do disco local em agosto de 2021.

## Evidências

- Commits: `33e9bfb` (2019-06-07, upload de anexos no agendamento, disco `anexos` em `config/filesystems.php`), `1eec607` (anexos passam para o S3), `220dd2e` (comando de migração dos anexos locais).
- Arquivos: `config/filesystems.php` (versão de `33e9bfb`), `app/Http/Controllers/AnexoController.php`, `database/migrations/2019_06_07_110000_create_anexos_table.php`.
- Rastros: `docs/ARQUITETURA.md` (seção "Anexos"); `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
