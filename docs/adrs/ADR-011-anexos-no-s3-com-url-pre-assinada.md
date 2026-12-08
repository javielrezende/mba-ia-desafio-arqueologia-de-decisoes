# ADR-011: Anexos no S3 com URL pré-assinada de curta duração
**Status:** Accepted
**Data:** 2021-08-10
**depends on:** [ADR-010: Migração da VPS para a AWS (RDS, ElastiCache, balanceador e worker em contêiner)](ADR-010-migracao-da-vps-para-aws.md)
**relates to:** [ADR-012: Sessão e cache no Redis para a aplicação rodar em mais de uma instância](ADR-012-sessao-e-cache-no-redis-para-multiplas-instancias.md)

## Contexto e Problema

Desde 2019 os anexos dos agendamentos eram gravados em disco local do servidor, e o download passava pelo Laravel, que lia o arquivo do disco e o devolvia. Esse desenho consta em `docs/ARQUITETURA.md`. Por que o disco local foi escolhido e se algo foi comparado: **Needs Input:** nenhum rastro nem mensagem de commit registra o motivo da escolha de 2019.

Funcionou enquanto havia um único servidor. Em 2021-08-09 entrou a segunda instância da aplicação atrás do balanceador, e o upload passou a cair numa instância e o download na outra: o anexo "sumia" (404). O problema foi relatado no Slack em 2021-08-10, e Rafael Lima decidiu às 11:05 mover os anexos para o S3, com download por URL pré-assinada de poucos minutos e arquivo nunca público. A decisão tirou o estado de arquivo da instância e foi pré-requisito para rodar mais de uma instância.

O bucket e a role de acesso (bloqueio de acesso público, criptografia, permissão apenas de gravar e ler) foram criados fora do repositório, por Thiago Fonseca. Não há infra-as-code.

## Opções Consideradas

1. Disco local de cada instância (estado anterior, rejeitado de fato, pois causou o 404 entre instâncias).
2. S3 com URL pré-assinada temporária (escolhida).

**Needs Input:** quais outras alternativas foram consideradas (por exemplo, volume compartilhado ou outra forma de compartilhar o arquivo entre instâncias)? Nenhuma fonte registra.

## Decisão

Opção escolhida: armazenar os anexos no S3 e entregar o download por URL pré-assinada de curta duração, porque o disco local não era visível entre instâncias (404 após a segunda instância). O arquivo nunca fica público: o acesso direto ao objeto é só pela URL assinada. A autorização do download continua na aplicação, que verifica o acesso e redireciona o navegador para a URL temporária, em vez de servir o arquivo.

O caminho do objeto carrega o tenant da clínica e o agendamento. A validade da URL ficou fixada em 10 minutos no código. Em desenvolvimento, um serviço emulador de S3 no compose representa o S3 de produção. Os cerca de 41 mil arquivos existentes foram copiados por um comando de migração, executado em 2021-08-18, e os arquivos locais foram apagados em 2021-08-19. O comando e o disco local foram removidos do código em 2022-08-09.

**Needs Input:** por que 10 minutos de validade? O Slack diz apenas "poucos minutos". (As alternativas ao S3 estão no Needs Input de Opções Consideradas.)

## Consequências

### Positivas

- O arquivo deixa de depender da instância que recebeu o upload, o que permite duas ou mais instâncias da aplicação.
- O arquivo nunca é público; o acesso direto é só por URL válida por poucos minutos, e a autorização continua na aplicação.

### Negativas

- Dependência de serviço da AWS em produção e de um emulador de S3 em desenvolvimento, sem o qual os anexos não funcionam localmente.
- Bucket e role existem só fora do repositório; retenção, backup, versionamento e política de exclusão: **Needs Input:** não há registro dessas políticas do bucket.
- Em dev, o emulador trocou de minio para adobe/s3mock em `23ac85a` (2025-07-08). O único motivo registrado é a mensagem do commit, "bucket criado na subida do s3 local": o s3mock cria o bucket pela variável de ambiente e o compose deixou de precisar do serviço auxiliar que criava o bucket. É ajuste do ambiente de desenvolvimento, não muda esta decisão.

## Divergências entre Fontes

- **`docs/ARQUITETURA.md` (2019)** diz que anexos ficam em disco local e que o download passa pelo Laravel. **Slack (2021-08-10) e código (`1eec607`)** mostram S3 com redirecionamento para URL assinada. Foi adotado o código com o Slack, por serem posteriores e refletirem o HEAD; o documento de 2019 está desatualizado.
- **Validade da URL:** o Slack diz "poucos minutos"; o código fixa 10 minutos desde `1eec607`. Foi adotado o código, por ser o comportamento em vigor.
- **Emulador em dev:** Slack e `72295a3` falam em minio; no HEAD o serviço é adobe/s3mock, desde `23ac85a`. Foi adotado o HEAD, pois representa o estado atual.
- **Horário do primeiro commit.** `72295a3` ("disco s3 e serviço s3 local no compose", Thiago) tem horário 2021-08-10 10:40 -0300, antes da decisão de Rafael às 11:05 e de Thiago assumir o disco s3 às 11:12 no Slack. Foi adotado o Slack para a data e a autoria da decisão, por registrar quem decidiu e o quê. **Needs Input:** por que o commit é anterior à decisão no Slack? As fontes não explicam. A data (2021-08-10) é a mesma nas duas fontes.

## Evidências

**Commits**
- `72295a3` 2021-08-10 feat: disco s3 e serviço s3 local no compose
- `1eec607` 2021-08-11 feat: anexos no s3 com url temporária
- `220dd2e` 2021-08-12 chore: comando para migrar anexos locais para o s3
- `33e9bfb` 2019-06-07 upload de anexos no agendamento (estado anterior)
- `d7a7363` 2022-08-09 chore: remove comandos de migração já executados
- `23ac85a` 2025-07-08 chore(infra): bucket criado na subida do s3 local

**Arquivos**
- `app/Anexos/ArmazenamentoAnexos.php`
- `app/Http/Controllers/AnexoController.php`
- `config/filesystems.php`
- `docker-compose.yml`

**Rastros**
- `contexto/slack/arquitetura.md` (2021-08-10 11:05 a 11:13; 2021-08-12; 2021-08-18; 2021-08-19)
- `docs/ARQUITETURA.md` (seção Anexos, estado de 2019)
