# ADR-009: API REST versionada na URL dentro do monólito, para o app do paciente
**Status:** Accepted
**Data:** 2021-02-17
**depends on:** [ADR-003: Monólito Laravel com telas renderizadas em Blade, sem front-end separado](ADR-003-monolito-laravel-blade-sem-frontend-separado.md)
**relates to:** [ADR-008: Autenticação da API com Laravel Sanctum (token opaco por dispositivo) em vez de JWT](ADR-008-api-autenticacao-com-sanctum-token-opaco-por-dispositivo.md)

## Contexto e Problema

O app do paciente (primeira versão: consultar horários livres, marcar, listar e cancelar agendamentos) precisava de uma interface para falar com o sistema. Até então, `docs/ARQUITETURA.md` dizia que os pacientes não acessavam o sistema e previa, como próximo passo, um app em React Native consumindo uma API GraphQL.

O cliente é um app de loja, que o time não controla e não força a atualização: segundo o Slack de 2021-02-17, "tem paciente que vai ficar meses com a versão velha instalada". O contrato da API, portanto, não pode quebrar para quem está com versão antiga. Ao descartar Node com SPA em React, a ata de 2019 registrou que "pode fazer sentido rever no futuro se houver app ou front mais rico". Em 2021 a API foi colocada no mesmo monólito Laravel ("a api mora no mesmo monolito, em routes/api.php", Rafael, Slack 2021-02-17 10:03), sem registro de que essa revisão tenha sido feita.

## Opções Consideradas

1. **API REST com a versão na URL (/api/v1), hospedada no monólito** (escolhida).
2. **API REST com a versão em header**: sugerida por Marcos Teixeira no Slack de 2021-02-17 e preterida.
3. **API GraphQL**: prevista em `docs/ARQUITETURA.md`, mas não discutida no Slack nem implementada.

**Needs Input:** o time chegou a avaliar a API em um serviço separado do monólito em 2021? Nenhum rastro responde.

## Decisão

Opção escolhida: API REST com a versão na URL, dentro do monólito. Em 2021-02-17 Rafael Lima decidiu "vai de URL. simples", e o registro fechou "REST, /api/v1, Sanctum com um token por dispositivo".

O motivo registrado para a versão na URL é que ela é mais fácil de enxergar no log e de rotear, e que no app é só a base url. Quando o contrato mudar muito, a regra combinada é criar /api/v2 e manter a `v1` viva, por causa dos apps antigos.

## Consequências

### Positivas

- Até 2023 não foi preciso criar `v2`: o app 3.0 continua em /api/v1 (Slack 2023-08-01), e no upgrade para o Laravel 10, à pergunta de Beatriz "a api não mudou nada pra fora, né?", Rafael respondeu "nada, só dependência" (Slack 2023-07-05).
- A versão aparece nos logs e na rota, sem depender de cabeçalhos.

### Negativas

- Quebrar a `v1` afeta pacientes com app antigo, então toda mudança nela precisa ser compatível.
- **Needs Input:** qual é a política de depreciação da `v1`? O Slack diz "se mudar muito, vira /api/v2", mas não define "muito" nem prazo para desligar a `v1`.
- **Needs Input:** houve avaliação do custo de manter a API no monólito e de manter a `v1` viva? Não há rastro.

## Divergências entre Fontes

- **Estilo da API**: `docs/ARQUITETURA.md` (2019) previa GraphQL para o app; o código e o Slack de 2021-02-17 têm REST. Adotado o Slack e o código, porque são posteriores e correspondem ao que está em produção; GraphQL não aparece no código nem em commit de código, só na seção "Próximos passos" de `docs/ARQUITETURA.md` (`fd9a487`), e o documento de 2019 não foi atualizado depois de `dd800dc`.
- **Quem acessa o sistema**: `docs/ARQUITETURA.md` diz que os pacientes não acessam o sistema; desde o login do paciente por token (`e75f608`, 2021-03-04) e a entrada da /api/v1 em produção (Slack 2021-03-24 10:05) acessam pela API. Adotado o código, por ser o estado real.

## Evidências

Commits:
- `4381c6b` 2021-03-02 feat(api): instala sanctum
- `e75f608` 2021-03-04 feat(api): login do paciente por token (cria o grupo `v1`)
- `4f09b9c` 2021-03-23 test(api): endpoints da v1
- `7be0a67` 2021-04-06 fix(api): retorna 409 quando o horário já foi ocupado

Arquivos:
- `routes/api.php`
- `app/Http/Controllers/Api/V1/AgendamentoController.php`
- `tests/Feature/Api/AgendamentosTest.php`

Rastros:
- `contexto/slack/arquitetura.md` (2021-02-17 10:00 a 10:30, 2021-03-24 10:05, 2023-08-01 14:30)
- `contexto/atas/2019-04-02-kickoff-tecnico.md`
- `docs/ARQUITETURA.md`
