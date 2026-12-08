# ADR-003: Monólito Laravel com telas renderizadas em Blade, sem front-end separado
**Status:** Accepted
**Data:** 2019-04-02

## Contexto e Problema

O Horalis precisava de uma primeira versão (MVP) em um prazo de três meses, com um time que domina PHP e Laravel. As telas previstas eram basicamente formulários e listagens. Era preciso escolher a forma geral da aplicação: um back-end com front-end separado ou uma única aplicação com telas renderizadas no servidor.

O projeto nasceu em 2019-04-01 com o skeleton do Laravel 5.8. No mesmo dia, o skeleton de front-end (Vue, webpack, sass) foi removido, e o layout Blade do painel entrou em 2019-04-04. A ata do kickoff técnico (2019-04-02) registra a decisão: um monólito em PHP com Laravel, telas em Blade, sem front-end separado.

A decisão atravessou sete anos e quatro upgrades de versão do framework (Laravel 6, 8, 9 e 10), tratados como manutenção da mesma decisão. Quando o app do paciente surgiu (2021), a API foi colocada dentro do mesmo monólito ("tudo blade. a api mora no mesmo monolito, em routes/api.php", Slack 2021-02-17).

## Opções Consideradas

1. Monólito Laravel com telas em Blade renderizadas no servidor (escolhida).
2. Back-end Node com SPA em React (descartada na ata de 2019-04-02).

**Needs Input:** a ata não registra outras alternativas, como outros frameworks PHP ou outras formas de front-end; foram consideradas?

## Decisão

Opção escolhida: monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado nem build de JavaScript. Motivos registrados na ata: o time domina PHP/Laravel, o prazo do MVP é de três meses e as telas são de formulário e listagem. A alternativa Node + React foi descartada porque, segundo a ata, ninguém do time tem experiência real com essa combinação e o prazo não comporta a curva de aprendizado.

## Consequências

### Positivas

- Aproveita o domínio que o time já tem de PHP/Laravel e cabe no prazo do MVP.
- Uma única aplicação concentra painel, API do app do paciente e demais rotinas, sem um segundo projeto de front-end para manter.

### Negativas

- A ata assume o custo de uma interface pouco dinâmica e diz que pode fazer sentido rever a decisão se houver app ou front mais rico.
- **Needs Input:** houve revisão da stack quando o app do paciente foi planejado (2021-02)? Não há registro além da frase "tudo blade, a api mora no mesmo monolito".
- **Needs Input:** custos ou limites percebidos do Blade sem JavaScript ao longo dos anos não estão registrados.

## Divergências entre Fontes

- `docs/ARQUITETURA.md` (2019) diz "Laravel (5.8)" e que os pacientes só recebem lembretes por e-mail. No HEAD, o framework é Laravel 10 e existe API para o app do paciente (desde 2021-03: `4381c6b` instala o Sanctum e `e75f608` cria o login por token). Foi adotado o código no HEAD (`composer.json`) para o estado atual, e a ata de 2019-04-02 para o motivo original.
- `docs/ARQUITETURA.md`, "Próximos passos", fala em app em React Native com API GraphQL e em microsserviço de agenda. Nenhum dos dois existe no código: a API é REST e a agenda segue no monólito. Foi adotado o código, confirmado pelo Slack de 2021-02-17.
- Os commits `c5c258b` e `92b00f0` (2019-04-01) são anteriores à ata que decide o monólito (2019-04-02). Foi adotada a data da ata, porque é o rastro em que a decisão foi tomada.

## Evidências

Commits:
- `c5c258b` 2019-04-01 projeto inicial (laravel 5.8)
- `92b00f0` 2019-04-01 remove frontend do skeleton, vamos de blade puro
- `5a498bb` 2019-04-04 layout base do painel
- `5f57d55` 2019-12-10 upgrade pro laravel 6 + php 7.4
- `2069974` 2021-01-12 chore: upgrade para laravel 8 e php 8.0
- `9cae2ef` 2022-09-13 chore: upgrade para laravel 9 e php 8.1
- `40d1dc9` 2023-07-11 chore: upgrade para laravel 10 e php 8.2

Arquivos:
- `composer.json`
- `resources/views/layouts/painel.blade.php`
- `routes/web.php`
- `docs/ARQUITETURA.md`

Rastros:
- `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2)
- `docs/ARQUITETURA.md` ("Visão geral")
- `contexto/slack/arquitetura.md` (2021-02-17)
