# ADR-012: Sessão e cache no Redis para a aplicação rodar em mais de uma instância
**Status:** Accepted
**Data:** 2021-08-10
**depends on:**
- [ADR-006: Fila Redis com worker dedicado e um job por lembrete](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)
- [ADR-010: Migração da VPS para a AWS (RDS, ElastiCache, balanceador e worker em contêiner)](ADR-010-migracao-da-vps-para-aws.md)
**relates to:** [ADR-011: Anexos no S3 com URL pré-assinada de curta duração](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e Problema

Até 2021-08 a sessão do painel era a padrão do Laravel, em arquivo no disco da instância, e o cache também usava arquivo. Em 2021-08-09 uma segunda instância da aplicação entrou atrás do balanceador. Em 2021-08-10, depois de reclamações de anexo que sumiu, Thiago Fonseca associou outra queixa do dia, "gente sendo deslogada do nada" (10:46), e Juliana Prado explicou: "sessão também tá em arquivo [...] trocou de instância, perdeu a sessão" (10:47). Rafael Lima mandou tirar a segunda instância (10:50).

Com o estado de sessão guardado no disco de cada instância, quem caía em outra instância perdia a sessão e era deslogado. A aplicação não podia ter duas instâncias sem compartilhar esse estado. O Redis já existia no serviço (desde 2020-02-12, como fila) e, em produção, no ElastiCache.

## Opções Consideradas

1. Sessão e cache no Redis, reaproveitando a conexão que já existia (opção adotada).
2. Manter a sessão em arquivo (estado anterior, padrão do framework): causa do deslogamento com duas instâncias.

**Needs Input:** quais outras alternativas foram consideradas? Sessão no banco, sticky session no balanceador ou cookie não aparecem em nenhuma fonte.

## Decisão

Opção escolhida: sessão e cache no Redis, porque o Redis já estava disponível no ElastiCache e, segundo o Slack de 2021-08-10 (11:06 e 11:13), bastava trocar o driver de sessão e usar a conexão existente. A troca foi implementada em `4e96d46` (2021-08-17), que mudou o padrão de sessão e de cache de arquivo para Redis nos arquivos de configuração e no exemplo de ambiente. Em 2021-08-18 o Slack registra "sessão no redis, duas instâncias de volta no balanceador".

**Needs Input:** por que o cache também foi para o Redis? O Slack só fala de sessão; o commit troca os dois.

## Consequências

### Positivas

- A aplicação deixa de guardar estado de sessão no disco da instância, e duas instâncias passam a operar atrás do balanceador sem deslogar usuários (Slack 2021-08-18).
- Nenhum novo serviço foi necessário: reaproveitou-se o Redis já existente.

### Negativas

- O Redis passa a ser dependência do login (sessão), além da fila.
- Sessão, cache e fila usam o mesmo servidor Redis (ElastiCache em produção): sessão e fila na conexão `default` e cache na conexão `cache`, que usa outro banco lógico (`REDIS_CACHE_DB`, padrão 1, em `config/database.php`; store `redis` em `config/cache.php`).

**Needs Input:** o que acontece com as sessões se o Redis cair ou reiniciar, e qual a política de persistência e de despejo do ElastiCache? Nenhuma fonte diz.

## Divergências entre Fontes

- **Escopo da troca**: o Slack (2021-08-10 11:13) fala só em sessão; o commit `4e96d46` troca também o cache; o postmortem de 2022-04-12 diz "fila e sessões", sem citar o cache. Adotado o commit `4e96d46`, por ser o que de fato está no código e no HEAD; o motivo da troca do cache segue sem fonte.
- **`docs/ARQUITETURA.md` × código**: o documento (2019) diz sessão em arquivo; no HEAD é Redis. Adotado o código: o documento ficou desatualizado desde `4e96d46`.
- **Cronologia**: a decisão é de 2021-08-10 (Slack), o commit de 2021-08-17 e a retomada das instâncias de 2021-08-18. Nenhuma fonte contradiz as outras; a data da decisão foi adotada do Slack, e o intervalo de 7 dias não tem registro.

## Evidências

- Commits:
  - `4e96d46` 2021-08-17 feat: sessões no redis
  - `c5c258b` 2019-04-01 projeto inicial (laravel 5.8), estado anterior em arquivo
  - `e4cf1d5` 2020-02-12 redis e worker no docker-compose
- Arquivos:
  - `config/session.php`
  - `config/cache.php`
  - `.env.example`
  - `docker-compose.yml`
  - `app/Console/Commands/EnfileirarLembretes.php`
- Rastros:
  - `contexto/slack/arquitetura.md` (2021-08-10 09:12 a 11:13, e 2021-08-18 08:50)
  - `docs/ARQUITETURA.md` (seção Autenticação, estado anterior)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (confirma Redis gerenciado e duas instâncias em 2022-04)
