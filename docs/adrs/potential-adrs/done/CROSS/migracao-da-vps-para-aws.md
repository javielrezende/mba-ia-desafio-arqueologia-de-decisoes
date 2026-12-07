# ADR Potencial: Migração da VPS para a AWS (RDS, ElastiCache, balanceador, worker em contêiner)

**Módulo**: CROSS
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 140)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2021-06-07 (fonte: contexto/slack/arquitetura.md). É a data do único rastro que registra a migração (como concluída: "terminou na sexta"). A data em que foi tomada não está registrada.
**Janela da decisão**: 2021-05-11 (`69b2887`, primeiro commit ligado) até 2021-06-22 (`3f8c39d`); rastro em 2021-06-07.
**Situação no HEAD**: Vigente (apenas por rastros; sem infra-as-code no repositório)
**Categoria Step 0**: 1 (serviços de infraestrutura em nuvem)

---

## Contexto de ADRs Existentes

Substitui [Hospedagem em VPS única](./hospedagem-em-vps-unica-com-deploy-sh.md) (nesta mesma pasta).

## O Que Foi Identificado

Em 2021-06-07 Rafael escreveu no #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". Não há discussão anterior nem motivo no canal. No repositório restam só as consequências: `69b2887` (2021-05-11) configurou o app para rodar atrás de load balancer (`TrustProxies` com `$proxies = '*'` e `LOG_CHANNEL=stderr`); `cad4e26` (2021-06-08) removeu `scripts/deploy.sh`, `scripts/crontab` e o supervisor; `d93c79b` (2021-06-15) pôs o scheduler em contêiner próprio; `3f8c39d` (2021-06-22) criou a rota `/health`.

Os rastros posteriores descrevem a topologia: o postmortem de 2022-04-14 cita Postgres no RDS, duas instâncias da aplicação atrás de balanceador, um contêiner de worker, ElastiCache para fila e sessões e deploy "pela pipeline"; o e-mail da DPO (2022-05-03) cita o banco na AWS com criptografia de disco. A segunda instância só entrou em 2021-08-09, foi retirada em 2021-08-10 e voltou em 2021-08-18 (Slack), ou seja, depois da migração.

## Por Que Isto Pode Merecer um ADR

- **Impacto**: toda a operação (banco, Redis, hospedagem, deploy, logs) passou a depender de serviços gerenciados da AWS; habilitou S3 e sessão em Redis (decisões de 2021-08 em módulos futuros).
- **Trade-offs**: [NEEDS INPUT: custo, SLA e operação não são discutidos nas fontes.]
- **Complexidade**: alta; mudança de modelo operacional.
- **Conhecimento do Time**: todos que operam, fazem deploy ou diagnosticam produção.
- **Implicações Futuras**: Slack 2020-02-12 já previa "se um dia a gente for pra lá a gente revê".
- **Contexto Temporal**: estável há mais de 5 anos.

## Evidências no Codebase

### Arquivos-Chave
- [`app/Http/Middleware/TrustProxies.php`](../../../../../app/Http/Middleware/TrustProxies.php) - `69b2887` definiu `$proxies = '*'` para rodar atrás do load balancer; `40d1dc9` (Laravel 10) voltou o valor a `null` (ver Divergências)
- [`.env.example`](../../../../../.env.example) - `LOG_CHANNEL=stderr`, `CACHE_DRIVER=redis`, `SESSION_DRIVER=redis`, `QUEUE_CONNECTION=redis`
- [`docker-compose.yml`](../../../../../docker-compose.yml) - serviços `worker` e `scheduler` em contêineres próprios (`d93c79b`)
- [`routes/web.php`](../../../../../routes/web.php) - `Route::get('/health', ...)` (`3f8c39d`)
- [`tests/Feature/HealthTest.php`](../../../../../tests/Feature/HealthTest.php)
- `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` (removidos em `cad4e26`; caminhos como estavam)

### Evidência de Código
```php
// app/Http/Middleware/TrustProxies.php (69b2887)
-    protected $proxies;
+    protected $proxies = '*';
```

### Análise de Impacto
- Introduzido: 2021-05-11 (`69b2887`); migração registrada em 2021-06-07 (Slack)
- Modificado: `cad4e26` (2021-06-08), `d93c79b` (2021-06-15), `3f8c39d` (2021-06-22); `40d1dc9` (2023-07-11) devolveu `$proxies` a `null`
- Substitui: hospedagem em VPS (removida em `cad4e26`)
- Afeta: 6 arquivos no repositório e toda a operação de produção
- Temas: "load balancer", "health check", "stderr", "scheduler"

### Alternativas (observável)
Nenhuma registrada.

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? [NEEDS INPUT: o motivo da migração não está registrado. Em 2020-02-12 Rafael disse "não vou abrir conta na aws só pra ter fila"; isso é contexto, não motivo da migração.]
- Por que a AWS e não outro provedor ou a própria VPS? [NEEDS INPUT]
- Que alternativas foram consideradas? [NEEDS INPUT]
- Quando e por quem foi decidida? [NEEDS INPUT: só se sabe que terminou em 2021-06-04, uma sexta, e foi anunciada em 2021-06-07.]
- Como é a topologia atual de produção (RDS, ElastiCache, balanceador, pipeline)? [NEEDS INPUT: não há IaC nem CI/CD no repositório.]

## ADRs Potenciais Relacionados
- supersedes: [Hospedagem em VPS única](./hospedagem-em-vps-unica-com-deploy-sh.md). Evidência: `cad4e26` (2021-06-08); Slack 2021-06-07 09:35.
- relates to: [PostgreSQL como banco relacional](./postgresql-como-banco-relacional.md) (passou para RDS).
- relates to: anexos no S3 e sessão em Redis (módulos ANEXOS e PAINEL, ainda não analisados), que dependem desta decisão. Evidência: Slack 2021-08-10 11:06 ("o Redis que a gente já tem no ElastiCache").
- relates to: fila Redis (módulo LEMBRETES, ainda não analisado). Evidência: Slack 2020-02-12 10:19 e ElastiCache no postmortem.

## Rastros
- `contexto/slack/arquitetura.md`, 2021-06-07 09:35: migração concluída, "RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".
- `contexto/slack/arquitetura.md`, 2020-02-12 10:18 e 10:19: antes da migração a equipe não estava na AWS e Rafael diz "se um dia a gente for pra lá a gente revê".
- `contexto/slack/arquitetura.md`, 2021-08-10 09:12 e 2021-08-18 08:50: segunda instância atrás do balanceador (retirada e recolocada).
- `docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura": RDS, duas instâncias atrás de balanceador, worker em contêiner, ElastiCache, Sentry, deploy pela pipeline.
- `contexto/emails/2022-05-03-dpo-criptografia.md`: "o banco na AWS já está com criptografia de disco ativada".
- `docs/ARQUITETURA.md`, "Infraestrutura": ainda descreve a VPS (desatualizada).

## Divergências entre Fontes
- Slack 2021-06-07 cita só "RDS, ElastiCache, aplicação e worker"; o balanceador e as duas instâncias aparecem no postmortem, mas a segunda instância só entrou em 2021-08-09 (Slack 2021-08-10 09:12). Os dois são consistentes se a migração foi com uma instância atrás do balanceador (já havia `69b2887`, 2021-05-11).
- O postmortem diz "o deploy é feito pela pipeline"; o repositório não tem CI/CD (sem `.github/`) nem definição das instâncias.
- `docs/ARQUITETURA.md` descreve a VPS; Slack e postmortem descrevem a AWS.
- Em `TrustProxies.php` no HEAD, `$proxies` está `null`; `69b2887` (2021-05-11) o havia definido como `'*'` e `40d1dc9` (2023-07-11, upgrade para Laravel 10) o devolveu a `null`, sem menção na mensagem. [NEEDS INPUT: se a mudança foi intencional e como a produção confia no balanceador hoje.]
- O commit `cad4e26` removeu o deploy da VPS em 2021-06-08, enquanto o Slack diz que a VPS desliga dia 30.

## Notas Adicionais
A "Data da Decisão" é a do rastro (2021-06-07), pois a decisão em si não está registrada. O primeiro commit relacionado é `69b2887` (2021-05-11), cinco semanas antes.
