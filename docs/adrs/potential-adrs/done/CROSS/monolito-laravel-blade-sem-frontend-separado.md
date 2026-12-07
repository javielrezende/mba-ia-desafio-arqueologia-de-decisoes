# ADR Potencial: Monólito Laravel com telas renderizadas em Blade, sem front-end separado

**Módulo**: CROSS
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 150)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2019-04-02 (fonte: contexto/atas/2019-04-02-kickoff-tecnico.md)
**Janela da decisão**: 2019-04-01 (`c5c258b`, primeiro commit) até 2023-07-11 (`40d1dc9`, último upgrade da mesma decisão). A data fica um dia depois do primeiro commit porque a ata do kickoff é o rastro em que a decisão foi tomada.
**Situação no HEAD**: Vigente (Laravel 10, PHP 8.2)
**Categoria Step 0**: 2 (framework/plataforma principal)

---

## O Que Foi Identificado

O Horalis é um monólito PHP/Laravel cujas telas do painel são views Blade renderizadas no servidor, sem front-end separado e sem build de JavaScript. O projeto nasceu em 2019-04-01 com o skeleton do Laravel 5.8 (`c5c258b`) e, no mesmo dia, o skeleton de front-end (Vue, webpack, sass) foi removido com a mensagem "remove frontend do skeleton, vamos de blade puro" (`92b00f0`). O layout Blade do painel entrou em `5a498bb` (2019-04-04). Na ata do kickoff técnico (2019-04-02), a decisão aparece como "Decidido: um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade. Sem front-end separado".

A decisão atravessou sete anos com quatro upgrades de versão do framework: Laravel 6 e PHP 7.4 (`5f57d55`, 2019-12-10), Laravel 8 e PHP 8.0 (`2069974`, 2021-01-12), Laravel 9 e PHP 8.1 (`9cae2ef`, 2022-09-13) e Laravel 10 e PHP 8.2 (`40d1dc9`, 2023-07-11). Os upgrades são manutenção da mesma decisão e ficaram registrados em `candidatos-descartados.md` (N07), não como decisões novas. Quando o app do paciente surgiu (2021), a API foi colocada dentro do mesmo monólito (Slack #arquitetura, 2021-02-17 10:03: "a api mora no mesmo monolito, em routes/api.php").

## Por Que Isto Pode Merecer um ADR

- **Impacto**: define a forma de todo o sistema (painel, API do app, workers, comandos agendados) como uma única aplicação Laravel.
- **Trade-offs**: a ata registra o ganho (time domina PHP/Laravel, prazo de três meses, telas de formulário e listagem) e o custo assumido (interface pouco dinâmica; a ata diz que "pode fazer sentido rever no futuro se houver app ou front mais rico").
- **Complexidade**: baixa no dia a dia; alta para mudar (trocar de framework ou separar o front reescreve todas as telas).
- **Conhecimento do Time**: todos precisam saber, pois toda feature passa por controllers, Blade e Eloquent.
- **Implicações Futuras**: o app do paciente (2021) não exigiu reabrir a decisão; a API foi absorvida pelo monólito.
- **Contexto Temporal**: estável há mais de 7 anos.

## Evidências no Codebase

### Arquivos-Chave
- [`composer.json`](../../../../../composer.json) - `php ^8.2`, `laravel/framework ^10.10`, sem dependência de front
  - estado atual da decisão
- [`resources/views/layouts/painel.blade.php`](../../../../../resources/views/layouts/painel.blade.php) - layout Blade do painel (introduzido em `5a498bb`)
- [`routes/web.php`](../../../../../routes/web.php) - rotas do painel renderizadas no servidor
- [`docs/ARQUITETURA.md`](../../../../../docs/ARQUITETURA.md) - seção "Visão geral" (`fd9a487`, 2019-06-14)
- `package.json` e `webpack.mix.js` (removidos em `92b00f0`; caminhos como estavam em `c5c258b`) - prova de que o build de JS deixou de existir no primeiro dia

### Evidência de Código
```
# git show 92b00f0 --stat
 package.json | 25 ----, webpack.mix.js | 15 ----, resources/js/app.js | 32 ----, resources/sass/app.scss | 8 ----
```

### Análise de Impacto
- Introduzido: 2019-04-01 (`c5c258b`), sem front em `92b00f0` (2019-04-01), Blade em `5a498bb` (2019-04-04)
- Modificado: upgrades `5f57d55` (2019-12-10), `2069974` (2021-01-12), `9cae2ef` (2022-09-13), `40d1dc9` (2023-07-11)
- Última mudança de framework: 2023-07-11 (`40d1dc9`); `composer.json` segue em Laravel 10 no HEAD
- Substituído ou removido: não
- Afeta: todos os módulos
- Temas: "upgrade", "blade puro"

### Alternativas (observável)
- Back-end Node com SPA em React: descartada na ata de 2019-04-02 porque "ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado".

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Prazo de três meses e time com PHP/Laravel (ata 2019-04-02, seção 2).
- Por que esta abordagem foi escolhida? Motivos da ata (domínio do time, prazo, telas simples).
- Que alternativas foram consideradas? Node + React (descartada). [NEEDS INPUT: a ata não registra outras alternativas, como outros frameworks PHP ou Laravel com Livewire/Inertia; não foi possível saber se foram consideradas.]
- [NEEDS INPUT: quando o app do paciente foi planejado (2021-02), a ata de 2019 previa "rever" a stack; não há registro de que a revisão tenha sido feita nem do porquê de manter o monólito além da frase "tudo blade, a api mora no mesmo monolito" (Slack 2021-02-17).]
- Quais são as consequências de longo prazo? [NEEDS INPUT: custos ou limites percebidos do Blade sem JS ao longo dos anos não estão registrados.]

## ADRs Potenciais Relacionados
- relates to: API REST versionada em `/api/v1` (módulo API, ainda não analisado). Evidência: Slack #arquitetura 2021-02-17 10:03 ("a api mora no mesmo monolito").
- relates to: [PostgreSQL como banco relacional](./postgresql-como-banco-relacional.md) (mesma ata, mesma seção "Stack").

## Rastros
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2: "**Decidido:** um monólito em **PHP com Laravel**, com as telas renderizadas no servidor em **Blade**. Sem front-end separado." Motivos: time domina PHP/Laravel; três meses de prazo; telas de formulário e listagem. Alternativa Node + React descartada.
- `docs/ARQUITETURA.md`, "Visão geral": "monólito Laravel (5.8) com as telas renderizadas no servidor em Blade. Não existe front-end separado nem build de JavaScript".
- `contexto/slack/arquitetura.md`, 2021-02-17 10:02 a 10:03: "tudo blade. a api mora no mesmo monolito, em routes/api.php".

## Divergências entre Fontes
- `docs/ARQUITETURA.md` (2019) diz "Laravel (5.8)" e "Os pacientes não acessam o sistema: só recebem os lembretes por e-mail"; no HEAD é Laravel 10 e existe API `/api/v1` para o app do paciente (desde 2021-03, ver `c1f87bc`).
- `docs/ARQUITETURA.md`, "Próximos passos", fala em "App do paciente em React Native, consumindo uma API GraphQL" e em microsserviço de agenda em 2020. Nenhum dos dois existe no código (a API é REST, a agenda segue no monólito). Fonte: Slack 2021-02-17 10:10 a 10:30 (REST).
- O commit `c5c258b` (2019-04-01) e `92b00f0` (2019-04-01) são anteriores à ata que "decide" o monólito (2019-04-02). A data da decisão segue o rastro (ata).

## Notas Adicionais
Os motivos citados vêm da ata escrita por Juliana Prado no dia da reunião. Material exportado do Google Docs sem os comentários laterais (cabeçalho da ata).
