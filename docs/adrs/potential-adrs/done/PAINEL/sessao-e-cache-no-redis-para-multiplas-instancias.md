# ADR Potencial: Sessão e cache no Redis, para a aplicação rodar em mais de uma instância

**Módulo**: PAINEL (a sessão é do painel; o Redis como infraestrutura é de CROSS/LEMBRETES, ver "ADRs Potenciais Relacionados")
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 115)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2021-08-10 (fonte: `contexto/slack/arquitetura.md`, 2021-08-10 11:06, "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache")
**Janela da decisão**: 2021-08-10 10:47 (diagnóstico: sessão em arquivo perdida ao trocar de instância) até 2021-08-18 08:50 (Slack: "sessão no redis, duas instâncias de volta no balanceador"). Código: `4e96d46` (2021-08-17).
**Situação no HEAD**: Vigente. Substitui a sessão em arquivo (estado anterior, descartada como candidata própria: `candidatos-descartados.md`, N28).

---

## Contexto de ADRs Existentes

ℹ️ **DECISÕES RELACIONADAS** (nenhuma duplicata; não existe ADR formal `ADR-*.md` em `docs/adrs/`)

- `must-document/LEMBRETES/fila-redis-com-worker-dedicado-para-lembretes.md`: introduziu o Redis (2020-02-12) como fila. Esta decisão é outro aspecto do mesmo serviço (estado compartilhado de sessão e cache), por isso não é duplicata. Aquele arquivo já cita D18 como o uso posterior do Redis.
- `must-document/CROSS/migracao-da-vps-para-aws.md`: o Redis passa a ser o ElastiCache.
- `must-document/CROSS/anexos-no-s3-com-url-pre-assinada.md`: mesmo gatilho (segunda instância, 2021-08-10) e mesma conversa.
- `must-document/CROSS/monolito-laravel-blade-sem-frontend-separado.md`: o painel em Blade é o consumidor da sessão; não é recriado aqui.

---

## O Que Foi Identificado

Até 2021-08 a sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`), e o cache também em arquivo (`CACHE_DRIVER=file`). Em 2021-08-09 uma segunda instância da aplicação entrou atrás do balanceador. Em 2021-08-10, depois de reclamações de "anexo sumiu" (10:40), Thiago Fonseca associou outra queixa do dia, "gente sendo deslogada do nada" (10:46), e Juliana Prado explicou: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (10:47). Rafael Lima mandou tirar a segunda instância (10:50) e, às 11:06, decidiu: a sessão vai para o Redis, "que a gente já tem no ElastiCache"; às 11:13: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe".

Implementação: `4e96d46` (2021-08-17, Thiago Fonseca, "feat: sessões no redis") trocou o default de `SESSION_DRIVER` e de `CACHE_DRIVER` de `file` para `redis` em `.env.example`, `config/session.php` e `config/cache.php` (3 arquivos, 4 linhas). Em 2021-08-18 08:50 o Slack registra "sessão no redis, duas instâncias de volta no balanceador". Desde então o commit não foi alterado; o valor segue no HEAD.

O estado anterior (sessão em arquivo) foi avaliado e descartado como decisão própria porque era o padrão do framework, sem escolha registrada (N28).

## Por Que Isto Pode Merecer um ADR

- **Impacto**: toda requisição autenticada do painel depende do Redis para a sessão; o cache (inclusive o lock `Cache::add("lembretes:enfileirado:{id}")` do comando de lembretes, `app/Console/Commands/EnfileirarLembretes.php`) também. Sem isto a aplicação não pode ter duas instâncias (usuário deslogado ao trocar de instância).
- **Trade-offs**: o Redis vira dependência de disponibilidade do login (a mesma que já era da fila); em contrapartida a aplicação deixa de guardar estado de sessão no disco da instância. [NEEDS INPUT: o que acontece com as sessões se o Redis cair ou for reiniciado, e se há persistência no ElastiCache; nenhuma fonte diz.]
- **Complexidade**: baixa no código (3 arquivos), mas a regra "a instância não guarda estado local" é uma restrição que vale para novas funcionalidades (como mostrou o caso dos anexos).
- **Conhecimento do Time**: quem sobe ambiente local (o compose tem o serviço `redis`; sem ele o login falha com `SESSION_DRIVER=redis`) e quem mexe em deploy ou balanceador.
- **Implicações Futuras**: sessão e cache compartilham a conexão Redis da fila. [NEEDS INPUT: se isolamento por conexão ou database foi considerado; Slack 2021-08-10 11:13 só diz "usa a conexão que já existe".]
- **Contexto Temporal**: estável há mais de 5 anos (2021-08 a HEAD).
- **Score**: tratada como aspecto de Step 0, categoria 1 (Redis como estado compartilhado, base 75), não como novo serviço, que já era D09. Escopo 15 (painel, lembretes via lock de cache, infra) + custo de mudança 10 (trocar de driver é pequeno no código, mas exige estratégia para sessão compartilhada; 1 a 2 semanas) + conhecimento 15 = 115. Se o time entender que a decisão não é de infraestrutura nova, o score pela régua geral ficaria em 40 e ela iria para `candidatos-descartados.md`; a classificação como Step 0 é julgamento, registrada aqui por transparência.

## Evidências no Codebase

### Arquivos-Chave
- [`config/session.php`](../../../../../config/session.php) - `'driver' => env('SESSION_DRIVER', 'redis')` (era `'file'` até `4e96d46`); a chave `files` (`storage_path('framework/sessions')`) segue no arquivo, sem uso com o driver `redis`
- [`config/cache.php`](../../../../../config/cache.php) - `'default' => env('CACHE_DRIVER', 'redis')`
- [`.env.example`](../../../../../.env.example) - `CACHE_DRIVER=redis`, `QUEUE_CONNECTION=redis`, `SESSION_DRIVER=redis`, `SESSION_LIFETIME=120`, `REDIS_CLIENT=predis`
- [`docker-compose.yml`](../../../../../docker-compose.yml) - serviço `redis` (`redis:7.2.16-alpine`) usado por `app` e `worker`
- [`app/Console/Commands/EnfileirarLembretes.php`](../../../../../app/Console/Commands/EnfileirarLembretes.php) - `Cache::add(...)` como lock de duplicidade, que passa a usar o Redis
- [`storage/framework/sessions/.gitignore`](../../../../../storage/framework/sessions/.gitignore) - diretório da sessão em arquivo (estado anterior; existe desde `c5c258b`)

### Evidência de Código
```diff
# 4e96d46, .env.example
-CACHE_DRIVER=file
+CACHE_DRIVER=redis
 QUEUE_CONNECTION=redis
-SESSION_DRIVER=file
+SESSION_DRIVER=redis
```

### Análise de Impacto
- Introduzido (estado anterior, sessão e cache em arquivo): `c5c258b` (2019-04-01, skeleton Laravel 5.8)
- Decisão implementada: `4e96d46` (2021-08-17, "feat: sessões no redis")
- Redis já existente: `e4cf1d5` (2020-02-12, contêiner no compose, para a fila); ElastiCache em produção por rastros (Slack 2021-06-07 09:35)
- Modificado: nenhum commit posterior altera os valores de `SESSION_DRIVER` e `CACHE_DRIVER`; `3962b4f` (2023-04-11, "redis 7 e postgres 15") só atualiza a versão do serviço
- Substituído/removido: nada
- Afeta: 3 arquivos de configuração, o compose e o lock de cache dos lembretes; módulos PAINEL, LEMBRETES e CROSS
- Temas: "sessões no redis", "segunda instância", "load balancer"

### Alternativas (observável)
Só a rejeitada de fato: a sessão em arquivo (padrão anterior, causa do deslogamento). [NEEDS INPUT: outras opções, como sessão no banco (`database`), sticky session no balanceador ou cookie, não aparecem em nenhuma fonte; não há registro de que foram consideradas ou rejeitadas.]

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Com duas instâncias atrás do balanceador, quem caía em outra instância perdia a sessão e era deslogado (Slack 2021-08-10 10:46 e 10:47).
- Por que esta abordagem foi escolhida? O Slack dá a razão de conveniência: o Redis já existia no ElastiCache e bastava `SESSION_DRIVER=redis` (11:06 e 11:13). [NEEDS INPUT: não há comparação com outras formas de compartilhar sessão.]
- Por que o cache também foi para o Redis? `4e96d46` mudou `CACHE_DRIVER` junto, mas o Slack só fala de sessão ("é só SESSION_DRIVER=redis"). [NEEDS INPUT: motivo da troca do cache; não registrado.]
- Que alternativas foram consideradas? [NEEDS INPUT: nenhuma registrada.]
- Quais são as consequências de longo prazo? Redis único para fila, sessão e cache. [NEEDS INPUT: política de persistência, tamanho e política de despejo (eviction) do ElastiCache; não há infra-as-code nem rastro.]
- Por que passaram 7 dias entre a decisão (2021-08-10) e o commit (2021-08-17)? [NEEDS INPUT: o Slack 2021-08-13 15:20 fala de deploy "segunda cedo", mas não há registro do que ocorreu entre 2021-08-10 e 2021-08-17.]

## ADRs Potenciais Relacionados

- **supersedes**: sessão em arquivo (estado anterior, D17), registrada como descartada em N28 (`candidatos-descartados.md`). Evidência: Slack 2021-08-10 11:06; `4e96d46` (2021-08-17).
- **depends on**: [Migração da VPS para a AWS](../CROSS/migracao-da-vps-para-aws.md) (o ElastiCache). Evidência: Slack 2021-08-10 11:06 ("que a gente já tem no ElastiCache").
- **depends on**: [Fila Redis com worker dedicado para lembretes](../LEMBRETES/fila-redis-com-worker-dedicado-para-lembretes.md) (o Redis já existente). Evidência: `e4cf1d5` (2020-02-12); Slack 2021-08-10 11:13 ("usa a conexão que já existe").
- **relates to**: [Anexos no S3 com URL pré-assinada](../CROSS/anexos-no-s3-com-url-pre-assinada.md). Mesmo gatilho (2021-08-10) e mesma retomada das duas instâncias (Slack 2021-08-18 08:50).
- **relates to**: [Monólito Laravel com telas em Blade](../CROSS/monolito-laravel-blade-sem-frontend-separado.md): o painel server-rendered é quem usa a sessão.

## Rastros

- `contexto/slack/arquitetura.md`, 2021-08-10 09:12 a 11:13: segunda instância subida em 2021-08-09; "anexo sumiu"; "sessão também tá em arquivo... perdeu a sessão"; decisão de 11:06; 11:13 "é só SESSION_DRIVER=redis".
- `contexto/slack/arquitetura.md`, 2021-08-18 08:50: "sessão no redis, duas instâncias de volta no balanceador".
- `docs/ARQUITETURA.md` (2019), seção Autenticação: "A sessão é a padrão do Laravel, em arquivo (`storage/framework/sessions`)". Está desatualizada neste ponto desde `4e96d46`.
- `docs/postmortems/2022-04-12-deploy-travado.md`, seção de arquitetura: "Redis gerenciado (ElastiCache) para fila e sessões" e "Duas instâncias da aplicação Laravel atrás de um balanceador" (confirma o estado pós-decisão em 2022-04).

## Divergências entre Fontes

- **Escopo da troca**: o Slack (2021-08-10 11:13) fala só em sessão ("é só SESSION_DRIVER=redis"); o commit `4e96d46` também troca `CACHE_DRIVER` para `redis`; o postmortem 2022-04-12 diz "fila e sessões", sem citar o cache. Motivo da troca do cache: [NEEDS INPUT].
- **`docs/ARQUITETURA.md` × código**: o documento diz sessão em arquivo; no HEAD é Redis (`config/session.php`, `4e96d46`). Desatualização, não divergência de motivo.
- **Cronologia**: o Slack 2021-08-10 11:06 decide, o commit é de 2021-08-17 e o deploy aparece em 2021-08-18 08:50. Nenhuma fonte contradiz as outras; a lacuna de 7 dias não tem rastro.

## Notas Adicionais

- Papéis do painel (admin, recepção, profissional) batem com `app/Models/User.php`; não são divergência nem decisão desta candidata.
- O Redis em produção é inferido por rastros (Slack e postmortem); o repositório só tem o serviço `redis` do compose de desenvolvimento.
