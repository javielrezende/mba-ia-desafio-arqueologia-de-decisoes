# ADR-010: Migração da VPS para a AWS (RDS, ElastiCache, balanceador e worker em contêiner)
**Status:** Accepted
**Data:** 2021-06-07
**supersedes:** [ADR-001: Hospedagem em uma VPS única, com deploy por script](ADR-001-hospedagem-em-vps-unica-com-deploy-sh.md)

## Contexto e Problema

Até 2021 a produção rodava em uma única VPS, com deploy por script e worker supervisionado na própria máquina. Em 2020-02-12 a equipe ainda não tinha conta na AWS: a fila ficou em Redis na VPS e Rafael disse que não abriria conta na AWS só para ter fila, acrescentando que, se um dia fossem para lá, a decisão seria revista. Essa fala é contexto, não o motivo da migração.

Em 2021-06-07 Rafael anunciou no canal de arquitetura que a migração da VPS para a AWS tinha terminado na sexta anterior, com banco (RDS), Redis (ElastiCache), aplicação e worker rodando lá, e que a VPS seria desligada dia 30. Não há discussão prévia nem justificativa nas fontes.

No repositório restam as consequências: a aplicação passou a rodar atrás de balanceador de carga e a registrar logs em stderr, o script de deploy, o crontab e o supervisor da VPS foram removidos, o agendador ganhou contêiner próprio e foi criada uma rota de health check. Os rastros posteriores (postmortem de 2022-04 e e-mail da DPO de 2022-05) descrevem a topologia: Postgres no RDS, duas instâncias da aplicação atrás do balanceador, um contêiner de worker, ElastiCache para fila e sessões, deploy pela pipeline e disco do banco criptografado.

**Needs Input:** que problema a migração resolvia? O motivo não está registrado nas fontes.

## Opções Consideradas

**Needs Input:** quais alternativas foram consideradas (outro provedor, manter a VPS)? As fontes não registram alternativas.

## Decisão

Migrar a produção da VPS única para a AWS, com banco no RDS, Redis no ElastiCache, a aplicação preparada para rodar atrás de balanceador de carga (`69b2887`) e o worker rodando lá ("RDS, ElastiCache, aplicação e worker rodando lá", Slack 2021-06-07; o postmortem de 2022-04 descreve "um contêiner de worker"). A VPS foi aposentada e seu deploy por script removido (`cad4e26`).

O agendador em contêiner próprio (`d93c79b`, 2021-06-15) e a rota de health check (`3f8c39d`, 2021-06-22) vieram depois da migração concluída, por Thiago, sem discussão registrada; ficam aqui como ajustes decorrentes, não como parte do que foi decidido.

O primeiro rastro é `69b2887` (2021-05-11, Rafael Lima, "configuração para rodar atrás do load balancer"): em maio a migração já estava decidida e em preparo. Ela terminou em 2021-06-04 (sexta) e foi anunciada em 2021-06-07, data adotada por ser o primeiro registro escrito da decisão nas fontes. **Needs Input:** quem decidiu migrar e quando, antes de 2021-05-11? Não há registro.

## Consequências

### Positivas

- O deploy passou a ser feito pela pipeline (postmortem de 2022-04: "atualiza o código nas duas instâncias, roda `php artisan tenants:migrate` e reinicia o worker").
- Habilitou decisões posteriores que usam a mesma infraestrutura, como a segunda instância atrás do balanceador (2021-08) e o aproveitamento do Redis do ElastiCache.

### Negativas

- **Needs Input:** que custos ou dependências o time aceitou ao ir para a AWS? As fontes não registram.
- A infraestrutura não está versionada no repositório (sem definição das instâncias nem CI/CD), então a topologia só é conhecida por rastros.

## Divergências entre Fontes

- **Topologia.** O Slack de 2021-06-07 cita só banco, Redis, aplicação e worker; o balanceador e as duas instâncias aparecem no postmortem de 2022-04. A segunda instância só entrou em 2021-08-09 (Slack). Foi adotada a versão consistente com ambos: a migração foi feita com uma instância atrás do balanceador (já preparada em `69b2887`), e a segunda veio depois.
- **Infraestrutura em `docs/ARQUITETURA.md`.** O documento ainda descreve a VPS; Slack e postmortem descrevem a AWS. Foram adotados Slack e postmortem, por serem posteriores e coerentes com o código (remoção do deploy da VPS em `cad4e26`).
- **Desligamento da VPS.** `cad4e26` removeu o deploy da VPS em 2021-06-08, enquanto o Slack diz que a VPS desligaria dia 30. Adotado o Slack para o desligamento da máquina; o commit prova só a remoção do deploy.
- **Confiança no balanceador.** `69b2887` definiu os proxies confiáveis como qualquer origem; `40d1dc9` (Laravel 10) devolveu o valor ao padrão, sem menção na mensagem. Adotado o estado do HEAD como fato; **Needs Input:** a mudança foi intencional e como a produção confia no balanceador hoje?

## Evidências

Commits:
- `69b2887` 2021-05-11 chore: configuração para rodar atrás do load balancer
- `cad4e26` 2021-06-08 chore: remove script de deploy da vps
- `d93c79b` 2021-06-15 feat(infra): scheduler em contêiner próprio
- `3f8c39d` 2021-06-22 feat: rota de health check
- `40d1dc9` 2023-07-11 chore: upgrade para laravel 10 e php 8.2

Arquivos:
- `app/Http/Middleware/TrustProxies.php`
- `docker-compose.yml`
- `routes/web.php`
- `scripts/deploy.sh` (removido em `cad4e26`)

Rastros:
- `contexto/slack/arquitetura.md` (2020-02-12; 2021-06-07; 2021-08-10; 2021-08-18)
- `docs/postmortems/2022-04-12-deploy-travado.md`
- `contexto/emails/2022-05-03-dpo-criptografia.md`
- `docs/ARQUITETURA.md`
