# ADR-012: Anexos no S3 privado, com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - supersedes [ADR-006](ADR-006-anexos-no-disco-local-do-servidor.md)
  - depends on [ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md)
  - relates to [ADR-013](ADR-013-sessoes-no-redis.md)

## Contexto e problema

Em 2021-08-09 o Thiago colocou uma segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento reclamou que "o anexo sumiu": o exame enviado de manhã dava 404, de forma intermitente. Diagnóstico da Juliana: anexos ficavam no disco local do servidor ([ADR-006](ADR-006-anexos-no-disco-local-do-servidor.md)); o upload caía numa instância e o download na outra. A segunda instância foi retirada até a solução.

## Opções consideradas

- **Armazenamento de objetos (S3), com bucket privado e URL temporária para download** (escolhida).
- **Needs Input:** as fontes não registram alternativas avaliadas (sticky session no balanceador, sistema de arquivos compartilhado entre instâncias ou guardar no banco). A decisão aparece direto, sem comparação.

## Decisão

"anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Rafael, 2021-08-10). Bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put/get nele (Thiago). Em desenvolvimento, um serviço S3 local no compose. Um comando copiou os arquivos existentes e atualizou os caminhos no banco.

No HEAD: disco `s3` em `config/filesystems.php`; `app/Anexos/ArmazenamentoAnexos.php` grava em um caminho por clínica e agendamento e gera URL temporária de 10 minutos; o controller redireciona para essa URL.

## Consequências

### Positivas

- Upload e download funcionam em qualquer instância; com a [ADR-013](ADR-013-sessoes-no-redis.md), as duas instâncias voltaram ao balanceador em 2021-08-18, sem erro alternando instância.
- O arquivo não passa mais pelo PHP no download e nunca fica público.
- Cerca de 41 mil arquivos migrados; o disco local foi esvaziado após conferência das contagens.

### Negativas

- Quem tem a URL consegue baixar o arquivo até ela expirar, sem novo controle de login.
- Dependência de um serviço externo e de credenciais/role na AWS; o ambiente de desenvolvimento precisa de um S3 local (hoje a imagem adobe/s3mock no `docker-compose.yml`) e de um endpoint público separado para gerar URLs.
- Exigiu correções posteriores (content-type em `6ac7756`, Flysystem 3 em `d83fcc2`).

## Evidências

- Commits: `72295a3` (disco s3 e serviço s3 local no compose), `1eec607` (anexos no s3 com url temporária), `220dd2e` (comando para migrar anexos locais), `6ac7756` (content-type), `d7a7363` (remoção do comando de migração já executado).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`; no histórico: `app/Console/Commands/MigrarAnexosParaS3.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
