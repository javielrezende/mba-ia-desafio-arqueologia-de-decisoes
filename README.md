# Arqueologia de Decisões: Horalis

Reconstrução, a partir do código, do histórico do git e dos rastros exportados, das decisões
arquiteturais da Horalis (2019 a 2025) e do retrato da arquitetura de hoje. Este README conta
como a IA foi conduzida nesse trabalho e como navegar a entrega.

O enunciado original do desafio está em
[`README.md` no commit `683762f`](https://github.com/javielrezende/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md)
(último commit do repositório base).

## Como navegar a entrega

| Ordem | Arquivo | O que é |
|---|---|---|
| 1 | [`docs/adrs/README.md`](docs/adrs/README.md) | Porta de entrada das decisões: linha do tempo das 15 ADRs, grafo Mermaid das relações e candidatos descartados pela regra dos 3 Es |
| 2 | [`docs/adrs/ADR-001` a `ADR-015`](docs/adrs/) | As ADRs, em ordem cronológica. Sugestão: ler na ordem da linha do tempo, seguindo os pares `supersedes`/`superseded by` |
| 3 | [`docs/HLD.md`](docs/HLD.md) | A Horalis no HEAD: 10 seções, cada escolha linkada à ADR vigente, riscos R1 a R14 |
| 4 | [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml), [`c2`](docs/c4/horalis-c2.puml), [`c3`](docs/c4/horalis-c3.puml) | C4 níveis 1 (contexto), 2 (containers) e 3 (componentes do container `app`), só com o que existe hoje |
| 5 | [`docs/c4/rastreabilidade.md`](docs/c4/rastreabilidade.md) | De onde saiu cada elemento dos diagramas (arquivo do código, ADR) |

Material de apoio, não avaliado como ADR, mas mantido para mostrar o caminho:

- [`docs/adrs/candidatos-descartados.md`](docs/adrs/candidatos-descartados.md): os itens avaliados e descartados, com evidência e o E que falhou (resumidos no índice);
- [`docs/adrs/mapping.md`](docs/adrs/mapping.md): o mapa do codebase e a linha do tempo de decisões candidatas (Fase 1 do analisador);
- [`docs/adrs/potential-adrs-index.md`](docs/adrs/potential-adrs-index.md) e [`docs/adrs/potential-adrs/`](docs/adrs/potential-adrs/): os rascunhos por módulo que viraram as ADRs (Fase 2).

Esses rascunhos foram escritos pela mesma IA que escreveu as ADRs e **não são fonte**: na
auditoria final, nenhuma ADR pode citá-los como prova.

## Ferramentas de IA e o papel de cada uma

Tudo foi feito no **Claude Code** (modelo Claude Opus), com ferramental só no `.claude/` do
projeto. Esse diretório não está no fork: a restrição do desafio proíbe arquivos fora de
`docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`.

| Ferramenta | Origem | Papel |
|---|---|---|
| Agent `adr-analyzer` + command `/adr-analyze` | Plugin de ADRs do curso ([claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)), adaptado | Fase 1: mapear o codebase e os rastros em módulos e montar a linha do tempo de decisões candidatas (`mapping.md`). Fase 2: um módulo por vez, gerar os potential ADRs e a lista de descartados |
| Agent `adr-generator` + command `/adr-generate` | Plugin do curso; command reescrito para o formato do desafio | Fase 3: uma ADR por potential ADR, 16 instâncias em 2 lotes de 8 em paralelo. O command força status em inglês, data AAAA-MM-DD, hash e caminho citados e numeração cronológica |
| Agent `adr-linker` | Plugin do curso | Relações bidirecionais com link (`supersedes`, `amends`, `depends on`, `relates to`) |
| Command `/adr-index` + script `adr_tools.py` | Escritos para o desafio | `check` (formato, status, seções, recíprocas, hashes e caminhos), `renumber` (numeração por data) e geração da linha do tempo e do Mermaid **a partir dos metadados**, para o diagrama nunca divergir deles |
| Skill `generate-high-level-design` | Do curso, modo codebase | `docs/HLD.md`: reconhecimento do código com evidência `arquivo:linha`, rascunho em 3 blocos revisado comigo |
| Agent `c4-diagram-generator` + command `/generate-c4-from-codebase` | Agent do curso; command novo | O gerador do curso parte de um FDD, que o repositório não tem. O command novo entrega ao agent o código, o HLD, o mapping e as ADRs no lugar do FDD |
| Subagents `general-purpose` (contexto limpo) | Claude Code | Auditoria adversarial das ADRs, 4 em paralelo, proibidos de usar como fonte o que a própria IA escreveu |
| Docker | — | Nada rodou na máquina: a app (`docker compose`), o `adr_tools.py` (imagem `python:3.12`) e o PlantUML `-checkonly` (imagem `plantuml/plantuml`) rodaram em contêiner |

## Como o trabalho foi organizado

O estado ficou num plano local (fora do repositório), com fases, checkpoints e um diário de
prompts e erros da IA, o que permitiu retomar entre sessões. Cada entrega saiu de uma branch
nova a partir da `main` e entrou por PR, com merge manual.

1. **Preparação.** Subir a app em Docker para conferir rotas e containers (7 containers, 22
   rotas). Conferir que `683762f` é ancestral da `main`.
2. **Leitura dos rastros, nesta ordem:** `contexto/LEIA-ME.md` (o que entrou e o que se perdeu)
   → `docs/ARQUITETURA.md` (e as versões antigas em `fd9a487` e `dd800dc`) → postmortem de
   2022 → atas → e-mail do DPO → Slack `#arquitetura` e `#geral`. Em paralelo, `git log` inteiro
   para levantar hipóteses de decisão por commit.
3. **Mapping (`/adr-analyze`).** 7 módulos, 19 decisões candidatas e 16 não-ADR. Revisão à mão:
   todo par `hash (data)` conferido contra `git log`.
4. **Potential ADRs por módulo**, um módulo por vez, e a lista de descartados. **Checkpoint**:
   corte de 18 para 16 decidido pela regra dos 3 Es, não pelo score do agente (e-mail como canal
   virou estado anterior da ADR-007; anexos em disco local foram descartados por falhar em
   "Evidente").
5. **ADRs formais (`/adr-generate`) + `adr-linker`.** Normalização da marcação para
   **Needs Input** (o gerador usa outra grafia). Para cada "porquê", a pergunta "de onde saiu?":
   sem fonte, virou Needs Input.
6. **Índice (`/adr-index`).** Linha do tempo e Mermaid gerados por script. → **PR 1**.
7. **HLD** a partir do HEAD (`docker-compose.yml`, `routes/`, `config/`, `app/`, migrations),
   com links para as 12 ADRs vigentes. Os riscos que enxerguei (e que não cabem em ADR) foram
   para a seção de riscos.
8. **C4.** `-checkonly` logo após o C1, depois a cada nível. Coerência C4 ↔ HLD. → **PR 2**.
9. **Auditoria com contexto limpo.** 4 subagents auditores, cerca de 60 apontamentos, cada um
   conferido à mão na fonte antes de aplicar. Scripts determinísticos: 113 hashes, 92 caminhos,
   numeração, ordem de data, recíprocas, Mermaid = metadados, links do HLD, critérios de
   restrição. → **PR 3** (este README + correções da auditoria).
10. **Ajuste pedido na devolutiva.** A antiga ADR-015 (busca de pacientes com Scout e
    Meilisearch, Rejected) registrava um teste de duas semanas revertido em 2023-06-06, que
    nunca chegou ao estado atual do sistema. Experimento descartado não é matéria de ADR. A ADR
    foi removida, a do WhatsApp passou de ADR-016 para ADR-015 (links do índice, do HLD e da
    ADR-007 ajustados) e o Meilisearch ficou só na lista de candidatos descartados, com os
    commits e a justificativa pelos 3 Es (falha em Estável). Índice regenerado pelo
    `adr_tools.py` e `check` sem erros. → **PR 4**.

## Prompts escritos ou adaptados

**Auditor adversarial (Fase 7).** Um por lote de 4 ADRs, em subagents sem o contexto da
conversa. O ponto central é a última frase do bloco "Fontes": o auditor não pode confiar no que
a própria IA escreveu antes.

```text
Você é um auditor adversarial de ADRs reconstruídas. Repositório: <repo> (branch docs/readme).
NÃO edite nenhum arquivo, NÃO rode python/php/node na máquina; use apenas leitura de arquivos e
comandos git (git log, git show, git cat-file -e, git log -S, git log main --oneline -- <caminho>).

Critérios do desafio (leia também README.md seções "1. ADRs reconstruídas", "Restrições" e
"Critérios de aceite"):
- Motivos, alternativas e consequências precisam vir das fontes; o que as fontes não respondem
  deve estar marcado "Needs Input".
- A data da ADR deve coincidir com a data de um commit ou rastro citado na própria ADR e cair na
  janela da decisão (primeiro registro nas fontes, discussão ou commit, até o último commit que
  a implementa).
- Quando as fontes divergem sobre o motivo, a ADR registra a divergência e diz qual fonte adotou
  e por quê.
- Todo hash citado existe; todo caminho citado existe no HEAD ou em algum commit da main.
- ADR registra o que foi decidido e por quê, sem opinião do autor sobre a decisão nem decisões
  novas.
- Relações supersedes/superseded by/amends/amended by nas duas pontas.

Fontes: contexto/LEIA-ME.md, contexto/atas/*, contexto/emails/*, contexto/slack/*.md,
docs/ARQUITETURA.md (e versões antigas via git show), docs/postmortems/*, o código e o git log da
main. Ignore docs/adrs/mapping.md, docs/adrs/potential-adrs* e docs/HLD.md como fonte (foram
gerados pela mesma IA que você audita).

Audite estas ADRs: docs/adrs/ADR-001-*.md, ADR-002-*.md, ADR-003-*.md, ADR-004-*.md.

Para cada afirmação factual relevante (motivo, alternativa, consequência, data, quem decidiu,
números, nomes de arquivo, o que um commit fez), procure a fonte. Abra os commits citados com
git show --stat e confira se fazem o que a ADR diz. Seja cético: procure especialmente
(a) porquê/consequência sem fonte que deveria ser Needs Input; (b) citação atribuída à fonte
errada ou com conteúdo distorcido; (c) data fora da janela ou que não corresponde a nenhum
commit/rastro citado; (d) divergência entre fontes não registrada; (e) hash ou caminho suspeito;
(f) opinião do autor; (g) Needs Input desnecessário (a fonte responde e a ADR não viu); (h) mais
de uma decisão na mesma ADR.

Relatório final (em português, conciso): para cada ADR, lista de apontamentos no formato
- [ADR-NNN] [gravidade: alta|média|baixa] trecho citado da ADR (curto) → problema → evidência
  (arquivo:linha ou hash) → correção sugerida.
Inclua apenas apontamentos que você verificou; se uma ADR estiver limpa, diga "sem apontamentos".
Não liste elogios.
```

**Observações acrescentadas ao prompt do `adr-analyzer` (Fase 1).** O prompt padrão do agent
foi mantido; estas linhas foram acrescentadas para travar datas inventadas e forçar o registro
das divergências que a leitura dos rastros já tinha mostrado:

```text
- Todo hash citado deve ser conferido com `git cat-file -e` e ter data/mensagem tirada do próprio
  `git log`; não estime datas.
- Inclua na linha do tempo, quando houver evidência, também: correção de fuso horário nos
  lembretes (Slack #geral 2022-11-08), ajuste de timeout/tries/backoff do job de lembrete
  (#arquitetura 2024-03-12), e a extração do serviço de disponibilidade, marcando se parecem
  matéria de ADR ou não.
- Registre divergências entre rastros explicitamente, por exemplo: motivo da unificação do banco
  (ata 2022-05-20 diz que economia de RDS NÃO foi motivo; Helena em #geral 2023-10-17 diz que foi
  para economizar), `docs/ARQUITETURA.md` desatualizado desde 2019 (e-mail, VPS, GraphQL,
  microsserviço de agenda), e qualquer divergência entre rastro e código que você encontrar.
```

Resultado: nenhum hash inexistente e nenhuma data de commit errada no mapping (conferido por
script em todos os pares `hash (data)`). A divergência sobre o motivo da unificação do banco
está registrada na [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md).

**Chamadas dos commands adaptados**, na ordem em que rodaram:

```text
/adr-analyze
/adr-analyze CROSS        # depois TENANT, LEMBRETES, API, ANEXOS, PAINEL, AGENDA, um por vez
/adr-generate
/adr-index
/generate-c4-from-codebase docs/c4 --name=horalis --no-images
```

## Erros da IA que foram pegos

Cada um foi encontrado conferindo a afirmação contra a fonte. O padrão mais comum não foi hash
inventado (nenhum apareceu), e sim **porquê ou consequência plausível escrito como fato**.

| # | O que a IA afirmou | Evidência que denunciou | Correção |
|---|---|---|---|
| 1 | ADR-015: "quase não mexemos no job" foi dito por Rafael | `contexto/slack/geral.md`, 2023-09-12 10:05: o autor é Marcos Teixeira | Atribuição corrigida na ADR-015 e na ADR-007 |
| 2 | ADR-015/007: paciente sem opt-in e sem telefone fica sem lembrete por causa da remoção do e-mail em `5b4aca3`; Needs Input sobre "o intervalo de três meses" | Desde `16d93d2` a fábrica de canais só reconhece `whatsapp` e `sms`; `5b4aca3` só apagou uma classe sem uso | Causa movida para `16d93d2`; Needs Input inventado removido |
| 3 | ADR-012: "sessão, cache e fila compartilham a mesma conexão Redis" | `config/database.php` define a conexão `cache` com `REDIS_CACHE_DB` (padrão 1) | "Mesmo servidor, conexões e bancos lógicos diferentes" |
| 4 | ADR-015 e ADR-002 justificavam fatos e datas com "o potential ADR" (rascunho da própria IA); os 22% de faltas apareciam como dado geral de 2020 | Os 22% são de uma clínica: `contexto/slack/arquitetura.md`, 2020-03-10 10:03 (Odonto Vila Mariana) | Fontes primárias citadas; nenhuma ADR menciona mais os rascunhos |
| 5 | ADR-008: "nenhum commit usa `tymon`" | `git log main -S tymon` → `c6caa5f` (o export do Slack) | "Nenhum commit de código usa tymon: o nome só aparece no Slack exportado" |
| 6 | ADR-006: o comando de lembrete "passou de cerca de 20 s para 3 s" | 20 s era a duração de 2019, com 3 clínicas; o problema real foram 14 minutos (Slack `#arquitetura`, 2020-02-11) | "De 14 minutos para 3 segundos" |
| 7 | C3: o componente de eventos de status "avisa a lista de espera" | `app/Listeners/AvisarListaEspera.php` só grava `avisado_em` e um log, sem enviar mensagem | "Marca a lista de espera como avisada (sem enviar mensagem)"; virou o risco R8 do HLD |
| 8 | HLD: títulos de ADR resumidos pela IA na lista de ADRs associados | `head -1 docs/adrs/ADR-*.md`: títulos diferentes | Títulos sincronizados por script com a primeira linha de cada ADR |
| 9 | Consequências sem fonte escritas como fato: "trocar de framework exige reescrever todas as telas" (003), "deploy reproduzível" (001), "abstração antecipada" (007), "revogação imediata" de tokens (008) | Nenhum rastro diz isso; no caso do 008, `routes/api.php` só tem `POST /auth/token` e nenhum commit de código revoga token | Removidas ou trocadas por **Needs Input** dizendo o que falta saber |

Também houve erro de quem conduz: ao corrigir a ADR-009, voltei a pôr `/api/v1` entre crases
(o `check` tratou como caminho inexistente), e uma substituição com `$14` no `perl` apagou um
item das divergências da ADR-014. Os dois foram pegos pelo `check` e pelo diff e corrigidos.

## Checagem final

```bash
git merge-base --is-ancestor 683762f main; echo $?    # 0
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'   # vazio
ls docs/adrs/ADR-*.md | wc -l                         # 15
java -jar plantuml.jar -checkonly "docs/c4/*.puml"; echo $?   # 0 (rodado em contêiner)
```
