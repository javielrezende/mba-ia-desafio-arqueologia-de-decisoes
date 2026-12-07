# ADR Potencial: Anexos no S3 com URL pré-assinada de curta duração (arquivo nunca público)

**Módulo**: CROSS (origem: análise do módulo ANEXOS; S3 é serviço de infraestrutura, Step 0 categoria 1)
**Categoria**: Arquitetura
**Prioridade**: Documentar Obrigatoriamente (Score: 110)
**Data de Identificação**: 2026-12-06
**Data da Decisão**: 2021-08-10 (fonte: `contexto/slack/arquitetura.md`, 11:05)
**Janela da decisão**: 2021-08-10 (Slack 11:05 e commit `72295a3`, mesmo dia) até 2025-07-08 (`23ac85a`, último commit de infra do S3 local). Código da aplicação: `1eec607` (2021-08-11).
**Situação no HEAD**: Vigente. Substitui o armazenamento em disco local (`33e9bfb`, 2019-06-07), que não virou ADR própria por falhar em "Evidente" (ver `candidatos-descartados.md`, N32) e está descrito em "Estado anterior" abaixo.
**Categoria Step 0**: 1 (serviço de infraestrutura em nuvem, S3). O `adobe/s3mock` do `docker-compose.yml` representa esse S3 de produção; é evidência desta decisão, não decisão própria.

---

## O Que Foi Identificado

Em 2021-08-10, depois que a segunda instância da aplicação fez o anexo "sumir" (404, disco local de cada instância), Rafael Lima decidiu: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Slack #arquitetura 11:05). Thiago Fonseca ficou com o bucket (bloqueio de acesso público, criptografia, role da aplicação só com put/get, 11:08), o disco `s3` no compose de dev e o comando de migração (11:12); Juliana Prado com o código de upload e download (11:10).

Implementação: `72295a3` (2021-08-10) adicionou `league/flysystem-aws-s3-v3`, o disco `s3` e um serviço S3 local (então `minio/minio`) ao compose; `1eec607` (2021-08-11) criou `app/Anexos/ArmazenamentoAnexos.php` (caminho `tenants/{tenant}/agendamentos/{id}/{uuid}.ext`, `temporaryUrl` com `VALIDADE_MINUTOS = 10`) e fez `AnexoController::show` redirecionar para a URL temporária em vez de servir o arquivo; `220dd2e` (2021-08-12) criou `anexos:migrar-para-s3`, usado para copiar cerca de 41 mil arquivos (Slack 2021-08-18 08:50). Os arquivos locais foram apagados em 2021-08-19. Ajustes: `6ac7756` (2021-08-24, content-type), `e1f518b` (2021-09-14, teste com storage fake), `d83fcc2` (2022-09-15, Flysystem 3), `827b1b7` (2022-06-28, passa a usar `tenant_id` do agendamento no caminho) e `23ac85a` (2025-07-08, troca do emulador e bucket criado na subida).

## Estado anterior: anexos no disco local (2019 a 2021)

- `33e9bfb` (2019-06-07, "upload de anexos no agendamento") gravava o arquivo com `$arquivo->store('agendamentos/'.$id, 'anexos')` no disco `anexos` (driver `local`, raiz `storage_path('app/anexos')`, em `config/filesystems.php`) e o download passava pelo `app/Http/Controllers/AnexoController.php` (`Storage::disk('anexos')->download(...)`). `docs/ARQUITETURA.md` (`fd9a487`, 2019-06-14) descreve o mesmo, depois do código. Por que o disco local foi escolhido e se algo foi comparado: [NEEDS INPUT: nenhum rastro nem mensagem de commit registra.]
- Funcionou enquanto havia um servidor só. Com a segunda instância atrás do balanceador (2021-08-09), o upload caía numa instância e o download na outra: "o anexo sumiu", 404 (Slack 2021-08-10 10:40 a 10:45).
- Saída: controller reescrito em `1eec607` (2021-08-11); ~41 mil arquivos copiados por `220dd2e` (`anexos:migrar-para-s3`, Slack 2021-08-18 08:50); arquivos locais apagados em 2021-08-19 (Slack); disco `anexos` removido de `config/filesystems.php` em `d7a7363` (2022-08-09).

## Por Que Isto Pode Merecer um ADR

- **Impacto**: tirou o estado de arquivo da instância e foi pré-requisito para duas instâncias da aplicação; define como documentos médicos são armazenados e entregues (autorização do download continua no Laravel, que gera a URL; o acesso direto ao objeto é só pela URL assinada).
- **Trade-offs**: dependência de serviço AWS e de emulador em dev, contra independência de servidor. Segurança: URL válida por 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`) e bucket sem acesso público.
- **Complexidade**: média (disco `s3`, `endpoint_publico` para a URL assinada alcançável pelo navegador em dev, migração em massa).
- **Conhecimento do Time**: quem mexe em upload, download, LGPD ou ambiente de dev. Em dev é preciso o `s3` do compose para anexos funcionarem.
- **Implicações Futuras**: o caminho já carrega o tenant (`tenants/{id}/...`), útil para política por clínica; não há rastro sobre retenção, versionamento ou ciclo de vida do bucket `[NEEDS INPUT]`.
- **Contexto Temporal**: estável há mais de 5 anos (2021-08 a HEAD).
- **Score**: Step 0 base 75 + escopo 10 (anexos, TENANT no caminho, PAINEL na tela, infra) + custo de mudança 15 (migração de ~41 mil arquivos, leva semanas) + conhecimento 10 = 110.

## Evidências no Codebase

### Arquivos-Chave
- [`app/Anexos/ArmazenamentoAnexos.php`](../../../../../app/Anexos/ArmazenamentoAnexos.php) - `DISCO = 's3'`, `VALIDADE_MINUTOS = 10`, `guardar()` com caminho `tenants/%d/agendamentos/%d/%s.%s`, `urlTemporaria()` com `temporaryUrl`, `discoParaUrls()` com `endpoint_publico`
- [`app/Http/Controllers/AnexoController.php`](../../../../../app/Http/Controllers/AnexoController.php) - `show()` devolve `redirect()->away($armazenamento->urlTemporaria($anexo))`
- [`config/filesystems.php`](../../../../../config/filesystems.php) - disco `s3` com `endpoint`, `use_path_style_endpoint`, `endpoint_publico`
- [`docker-compose.yml`](../../../../../docker-compose.yml) - serviço `s3` (`adobe/s3mock:4.7.0`, bucket inicial `horalis-anexos`, porta 9090); `app` depende de `s3`
- [`.env.example`](../../../../../.env.example) - `AWS_BUCKET=horalis-anexos`, `AWS_ENDPOINT=http://s3:9090`, `AWS_PUBLIC_ENDPOINT`
- [`composer.json`](../../../../../composer.json) - `league/flysystem-aws-s3-v3`
- [`tests/Feature/Painel/AnexoTest.php`](../../../../../tests/Feature/Painel/AnexoTest.php) - `Storage::fake('s3')` e redirecionamento para URL temporária
- `app/Console/Commands/MigrarAnexosParaS3.php` - `anexos:migrar-para-s3` (existiu em `220dd2e`, removido em `d7a7363`)

### Evidência de Código
```php
// app/Anexos/ArmazenamentoAnexos.php
public const DISCO = 's3';
public const VALIDADE_MINUTOS = 10;
...
return $this->discoParaUrls()->temporaryUrl($anexo->caminho, now()->addMinutes(self::VALIDADE_MINUTOS));
```

### Análise de Impacto
- Introduzido: `72295a3` (2021-08-10, disco s3 e serviço local no compose) e `1eec607` (2021-08-11, `ArmazenamentoAnexos` e URL temporária)
- Modificado: `220dd2e` (2021-08-12, comando de migração), `6ac7756` (2021-08-24, content-type), `e1f518b` (2021-09-14, teste), `827b1b7` (2022-06-28, tenant_id), `d83fcc2` (2022-09-15, Flysystem 3), `97ab0bf` (2023-01-10, Pint), `9e96e89` (2023-07-13, tipos de retorno), `23ac85a` (2025-07-08, emulador e bucket)
- Removido: comando de migração em `d7a7363` (2022-08-09)
- Substituiu: disco local, em `1eec607` (2021-08-11)
- Afeta: ~7 arquivos de código e infra, 3 módulos
- Temas: "s3", "url temporária", "migrar anexos", "bucket"

### Alternativas (observável)
Só a rejeitada de fato: o disco local (D15). `[NEEDS INPUT: outras opções (volume compartilhado, EFS, anexos no banco) não aparecem em nenhuma fonte.]`

## Perguntas a Responder no ADR (se criado)

- Que problema estava sendo resolvido? Anexo enviado numa instância não existia na outra (404) e a sessão se perdia ao trocar de instância (Slack 2021-08-10 10:40 a 10:47).
- Por que esta abordagem foi escolhida? A decisão foi de Rafael às 11:05. `[NEEDS INPUT: o motivo de escolher S3 em vez de outra forma de compartilhar o arquivo entre instâncias não está no Slack.]`
- Por que 10 minutos de validade? O Slack diz "poucos minutos"; o código fixa 10. `[NEEDS INPUT: ninguém registra o motivo do valor.]`
- Que alternativas foram consideradas? `[NEEDS INPUT: nenhuma registrada.]`
- Por que o emulador mudou de minio para `adobe/s3mock`? `[NEEDS INPUT: `23ac85a` só diz "bucket criado na subida do s3 local".]`
- Quais são as consequências de longo prazo? Retenção, backup, versionamento e política de exclusão do bucket `[NEEDS INPUT: não registrados]`. O bucket e a role (bloqueio público, criptografia, put/get) foram criados fora do repositório (Slack 2021-08-10 11:08 e 2021-08-12 10:15); não há infra-as-code.

## ADRs Potenciais Relacionados
- substitui (sem ADR própria): anexos no disco local do servidor, descartado em `candidatos-descartados.md` (N32) por falhar em "Evidente". Evidência: Slack 2021-08-10 11:05; `1eec607`.
- depends on: [Migração da VPS para a AWS](./migracao-da-vps-para-aws.md) (bucket e role na AWS; segunda instância atrás do balanceador). Evidência: Slack 2021-08-10 09:12 e 11:08; 2021-08-12 10:15.
- relates to: sessão do painel no Redis (módulo PAINEL, ainda não analisado; D18 do `mapping.md`), decidida no mesmo momento pelo mesmo gatilho. Evidência: Slack 2021-08-10 11:06; `4e96d46` (2021-08-17). Não é parte desta decisão.
- relates to: [Fila Redis com worker dedicado](../LEMBRETES/fila-redis-com-worker-dedicado-para-lembretes.md) (Redis já existente, base da sessão; só para contexto do mesmo conjunto de mudanças). Evidência: Slack 2021-08-10 11:06.
- relates to: [Schema único com `tenant_id`](../TENANT/schema-unico-com-tenant-id-e-escopo-global.md) e [schema por clínica](../TENANT/schema-postgres-por-clinica-com-search-path.md): o caminho do objeto carrega o tenant (`1eec607` usava `GerenciadorSchemas::atual()->id`; `827b1b7` passou a `$agendamento->tenant_id`).

## Rastros
- `contexto/slack/arquitetura.md`, 2021-08-10 11:05: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público".
- Mesmo arquivo, 11:08 a 11:13: bucket com bloqueio de acesso público e criptografia e role só com put/get (Thiago); código de upload/download (Juliana); "o disco s3 (minio no compose de dev) e um comando pra copiar o que já tá em storage/app/anexos" (Thiago).
- Mesmo arquivo, 2021-08-12 10:15 e 11:40 (bucket e role prontos; comando `anexos:migrar-para-s3`), 2021-08-18 08:50 e 10:02 (cerca de 41 mil arquivos copiados; teste alternando instância), 2021-08-19 11:40 (disco local apagado).
- `docs/ARQUITETURA.md`, "Anexos": ainda descreve disco local (ver Divergências).

## Divergências entre Fontes
- Emulador em dev: Slack 2021-08-10 11:12 e `72295a3` falam em minio; no HEAD o serviço é `adobe/s3mock:4.7.0` desde `23ac85a` (2025-07-08), cuja mensagem não cita a troca nem o motivo. O emulador representa o S3 de produção e é evidência desta decisão.
- `docs/ARQUITETURA.md` (2019) continua dizendo que anexos ficam em disco local e que o download passa pelo Laravel; hoje o Laravel só autoriza e redireciona para a URL assinada do S3.
- Validade: Slack diz "poucos minutos"; código fixa `VALIDADE_MINUTOS = 10` desde `1eec607`.
- Quem faz o download: o arquivo não passa mais pelo Laravel (`AnexoController::show` redireciona), ao contrário do desenho de 2019.

## Notas Adicionais
- O compose de dev é o único lugar do repositório com S3 declarado; produção (bucket, role) só existe nos rastros.
- O comando `anexos:migrar-para-s3` e o disco `anexos` foram removidos em `d7a7363` (2022-08-09) junto com `UnificarSchemas`.
