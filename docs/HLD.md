# HLD da Horalis: estado atual

Este documento descreve a Horalis como ela está no HEAD do repositório base (commit `683762f`). As afirmações foram conferidas no código.

O repositório não descreve a infraestrutura de produção. O que vem só dos rastros está marcado com **(rastro)** e pode ter mudado. O histórico das escolhas está nas [ADRs](adrs/README.md). Os diagramas C4 estão em [docs/c4](c4/).

> `docs/ARQUITETURA.md` é de julho de 2019 e não vale mais como retrato do sistema. Ele ainda descreve schema por clínica, anexos em disco, sessão em arquivo, lembrete por e-mail e VPS.

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. O sistema precisa:

- dar à equipe da clínica um painel web com agenda, pacientes, profissionais, anexos e lista de espera;
- dar ao app do paciente uma API estável para ver horários, marcar, reagendar e cancelar;
- enviar lembretes automáticos nas 24 horas antes da consulta;
- manter os dados de cada clínica isolados e proteger os dados sensíveis dos pacientes.

Em fevereiro de 2025, a empresa tinha 900 clínicas ativas **(rastro)**.

## 2. Arquitetura geral

A Horalis é um monólito em PHP 8.2 com Laravel 10 ([ADR-002](adrs/ADR-002-construir-um-monolito-laravel-com-blade.md)). O mesmo código e a mesma imagem Docker rodam em três processos: a aplicação web, o worker da fila e o scheduler.

```mermaid
flowchart LR
    equipe["Equipe da clínica<br/>(navegador)"] -->|HTTP| nginx
    app_pac["App do paciente"] -->|HTTP + JSON| nginx
    nginx -->|FastCGI| app["app<br/>PHP-FPM"]
    app -->|SQL| pg[("PostgreSQL")]
    app -->|sessões e cache| redis[("Redis")]
    app -->|upload| s3[("S3")]
    equipe -->|URL pré-assinada| s3
    sched["scheduler"] -->|SQL| pg
    sched -->|enfileira| redis
    worker["worker"] -->|consome a fila| redis
    worker -->|SQL| pg
    worker -->|HTTPS| wa["WhatsApp Cloud API"]
    worker -->|HTTPS| tw["Twilio (SMS)"]
    app & worker & sched -.->|erros| sentry["Sentry"]
```

Escolhas que definem essa forma:

| Escolha | ADR |
|---|---|
| Banco relacional PostgreSQL | [ADR-001](adrs/ADR-001-usar-postgresql-como-banco-de-dados.md) |
| Monólito Laravel com telas em Blade | [ADR-002](adrs/ADR-002-construir-um-monolito-laravel-com-blade.md) |
| Lembretes por fila no Redis, com worker | [ADR-004](adrs/ADR-004-enviar-lembretes-por-fila-redis-com-worker.md) |
| Canais de lembrete atrás de uma interface | [ADR-005](adrs/ADR-005-abstrair-canais-de-lembrete-em-uma-interface.md) |
| SMS pelo Twilio, hoje como fallback | [ADR-006](adrs/ADR-006-enviar-lembretes-por-sms-com-twilio.md) |
| API REST em `/api/v1` | [ADR-007](adrs/ADR-007-expor-api-rest-versionada-na-url.md) |
| Tokens do Sanctum para o app | [ADR-008](adrs/ADR-008-autenticar-o-app-com-tokens-opacos-do-sanctum.md) |
| Produção na AWS | [ADR-009](adrs/ADR-009-migrar-a-producao-da-vps-para-a-aws.md) |
| Anexos no S3 com URL pré-assinada | [ADR-010](adrs/ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md) |
| Sessões no Redis | [ADR-011](adrs/ADR-011-guardar-sessoes-no-redis.md) |
| CPF e notas clínicas criptografados | [ADR-012](adrs/ADR-012-criptografar-cpf-e-notas-clinicas-por-campo.md) |
| Schema único com `tenant_id` | [ADR-013](adrs/ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md) |
| WhatsApp como canal principal | [ADR-014](adrs/ADR-014-adotar-whatsapp-cloud-api-como-canal-principal.md) |

## 3. Componentes

### 3.1 Containers

Fonte: `docker-compose.yml`.

| Container | Tecnologia | Papel |
|---|---|---|
| `nginx` | nginx 1.27 | Recebe o HTTP, serve os arquivos estáticos e repassa o PHP por FastCGI |
| `app` | PHP-FPM 8.2, Laravel 10 | Painel em Blade e API do app do paciente |
| `worker` | mesma imagem, `queue:work redis` | Processa as filas `notificacoes` e `default` |
| `scheduler` | mesma imagem, `schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | PostgreSQL 16 | Dados de todas as clínicas |
| `redis` | Redis 7.2 | Fila, cache e sessões |
| `s3` | S3Mock da Adobe no ambiente local; Amazon S3 em produção **(rastro)** | Arquivos dos anexos |

Em produção, o PostgreSQL é o RDS, o Redis é o ElastiCache, e duas instâncias da aplicação ficam atrás de um balanceador **(rastro, 2021 e 2022)**.

### 3.2 Módulos do código

| Módulo | Onde | Papel |
|---|---|---|
| Painel | `app/Http/Controllers`, `resources/views` | Login, agenda, agendamentos, pacientes, anexos, profissionais e lista de espera |
| API v1 | `app/Http/Controllers/Api/V1`, `app/Http/Resources` | Token, horários livres e agendamentos do paciente |
| Tenancy | `app/Tenancy`, `app/Http/Middleware/IdentificarTenant.php` | Define a clínica da requisição e filtra os models |
| Agenda | `app/Agenda/Disponibilidade.php` | Calcula horários livres, conflitos, bloqueios e feriados |
| Lembretes | `app/Lembretes`, `app/Jobs/EnviarLembreteAgendamento.php` | Seleciona o canal e envia a mensagem |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária |
| Criptografia | `app/Criptografia/HashCpf.php` e casts dos models | Hash do CPF e campos criptografados |
| Eventos | `app/Events`, `app/Listeners` | Reage à mudança de status do agendamento |
| Comandos | `app/Console/Commands` | `lembretes:enfileirar`, `relatorios:faltas` e `pacientes:criptografar` |

O evento `AgendamentoStatusAlterado` é síncrono e tem dois listeners. `RegistrarMudancaDeStatus` grava um log. `AvisarListaEspera` age nos cancelamentos: marca `avisado_em` nas entradas da lista e grava um log. Ele não envia mensagem ao paciente.

## 4. Fluxo de requisição

### 4.1 Painel

1. O navegador chama o `nginx`, que repassa ao `app` por FastCGI.
2. O grupo de middleware `web` abre a sessão no Redis e valida o CSRF.
3. O middleware `auth` exige um usuário logado.
4. O middleware `tenant` (`IdentificarTenant`) lê o `tenant_id` do usuário e define o `TenantContext`.
5. O controller consulta os models. O `TenantScope` acrescenta o filtro de `tenant_id`.
6. O servidor devolve o HTML renderizado em Blade.

### 4.2 API do app

1. O app envia `POST /api/v1/auth/token` com e-mail, senha e o slug da clínica. A resposta traz o token.
2. Nas outras rotas, o app envia `Authorization: Bearer <token>`.
3. O middleware `auth:sanctum` identifica o paciente. O middleware `tenant` define a clínica pelo dono do token.
4. Na marcação, uma transação trava o profissional (`lockForUpdate`), verifica o conflito e cria o agendamento. Um horário já ocupado devolve 409. Um horário fora da agenda devolve 422.
5. No reagendamento, o app envia `reagendar_de`. A mesma transação cria o agendamento novo e cancela o anterior.

### 4.3 Lembrete

```mermaid
sequenceDiagram
    participant S as scheduler
    participant P as PostgreSQL
    participant R as Redis
    participant W as worker
    participant M as WhatsApp Cloud API
    participant T as Twilio
    S->>P: agendamentos das próximas 24 h, clínica a clínica
    S->>R: trava por agendamento (1 h) e job na fila notificacoes
    W->>R: pega o job
    W->>P: lê o agendamento e o paciente
    alt paciente aceita WhatsApp
        W->>M: envia o template
    end
    opt sem aceite ou falha no WhatsApp
        W->>T: envia o SMS
    end
    W->>P: grava lembrete_enviado_em
```

O comando calcula o "agora" no fuso de cada clínica. O job tem 3 tentativas e limite de 30 segundos.

### 4.4 Anexo

1. A recepção envia o arquivo pelo painel. O limite é de 10 MB, em PDF, JPG, PNG ou TXT.
2. O `app` grava o objeto em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}` no S3.
3. No download, o `app` confere o login e a clínica. Depois, redireciona o navegador para uma URL pré-assinada, válida por 10 minutos.

## 5. Modelo de dados

Todas as clínicas usam as mesmas tabelas ([ADR-013](adrs/ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    tenants ||--o{ agendamentos : ""
    profissionais ||--o{ disponibilidades : ""
    profissionais |o--o{ bloqueios : ""
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : ""
    pacientes ||--o{ agendamentos : ""
    agendamentos ||--o{ anexos : ""
    pacientes ||--o{ lista_espera : ""
    pacientes ||--o{ personal_access_tokens : "tokens do app"
```

| Tabela | Conteúdo e pontos de atenção |
|---|---|
| `tenants` | Clínica, com `slug` único e `timezone` |
| `users` | Equipe, com `papel` (admin, recepcao ou profissional) |
| `pacientes` | `cpf` criptografado, `cpf_hash` para busca, `senha` do app e `aceita_whatsapp`. O e-mail é único por clínica |
| `profissionais`, `servicos` | Cadastro básico. O serviço define a duração da consulta |
| `disponibilidades` | Faixas de horário por dia da semana |
| `bloqueios` | Período sem atendimento, de um profissional ou da clínica inteira |
| `agendamentos` | Início, fim, status, convênio, link de teleconsulta, `notas_clinicas` criptografadas e `lembrete_enviado_em` |
| `anexos` | Metadados e caminho do objeto no S3 |
| `lista_espera` | Pedido do paciente para uma data, com `avisado_em` |
| `personal_access_tokens` | Tokens do Sanctum |
| `failed_jobs` | Jobs que esgotaram as tentativas |

O status do agendamento é `agendado`, `confirmado`, `cancelado`, `faltou` ou `realizado`. Os feriados não ficam no banco. Eles ficam em `config/feriados.php`.

## 6. Interfaces públicas

### API do app do paciente

| Método e rota | Função |
|---|---|
| `POST /api/v1/auth/token` | Troca e-mail, senha e clínica por um token |
| `GET /api/v1/horarios` | Lista os horários livres por profissional, serviço e data |
| `GET /api/v1/agendamentos` | Lista os agendamentos do paciente, com paginação |
| `POST /api/v1/agendamentos` | Marca ou reagenda |
| `DELETE /api/v1/agendamentos/{id}` | Cancela |

O contrato não pode quebrar na v1 ([ADR-007](adrs/ADR-007-expor-api-rest-versionada-na-url.md)). O limite é de 60 requisições por minuto, por usuário ou por IP.

### Painel

As rotas ficam em `routes/web.php`: `/login`, `/logout`, `/agenda`, `/agendamentos`, `/anexos/{id}`, `/pacientes`, `/profissionais` e `/lista-espera`.

### Operação

- `GET /health` responde `{"status": "ok"}`.
- Comandos: `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=` e `pacientes:criptografar`.

### Integrações de saída

- WhatsApp Cloud API da Meta (`graph.facebook.com`), com template aprovado.
- API de mensagens do Twilio.
- S3, pela API da AWS.
- Sentry, para os erros.

## 7. Escalabilidade

- A aplicação não guarda estado local. As sessões ficam no Redis ([ADR-011](adrs/ADR-011-guardar-sessoes-no-redis.md)) e os anexos no S3 ([ADR-010](adrs/ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md)). Por isso, ela aceita várias instâncias atrás do balanceador.
- O envio de lembretes é assíncrono. É possível aumentar o número de workers sem mudar o código.
- Uma migration roda uma vez só, qualquer que seja o número de clínicas ([ADR-013](adrs/ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md)).
- O PostgreSQL é o ponto comum de todas as clínicas. O repositório não configura réplica de leitura nem particionamento.
- O comando de lembretes percorre as clínicas em sequência. O tempo dele cresce com o número de clínicas.
- A busca por nome usa `ilike '%...%'`, sem índice para esse filtro. Em 2023, o time avaliou que o volume permitia isso (a maior clínica tinha cerca de 30 mil pacientes) **(rastro)**.

## 8. Segurança

- **Isolamento entre clínicas:** `TenantScope` nos models, `tenant_id` nas tabelas e testes em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` ([ADR-013](adrs/ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md)).
- **Dados sensíveis:** `cpf` e `notas_clinicas` criptografados pela aplicação. A busca usa um HMAC-SHA256 com chave própria, `CPF_HASH_KEY` ([ADR-012](adrs/ADR-012-criptografar-cpf-e-notas-clinicas-por-campo.md)).
- **Equipe:** login por e-mail e senha, sessão no Redis e proteção CSRF.
- **Paciente:** token opaco do Sanctum. Cada login cria um token novo, com o nome do dispositivo, e não apaga os anteriores ([ADR-008](adrs/ADR-008-autenticar-o-app-com-tokens-opacos-do-sanctum.md)).
- **Anexos:** o download passa pelo login e pela clínica antes da URL pré-assinada. O bucket bloqueia o acesso público **(rastro)** ([ADR-010](adrs/ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md)).
- **Senhas:** gravadas com o cast `hashed`, para a equipe e para os pacientes.

## 9. Observabilidade

- **Erros:** o `app/Exceptions/Handler.php` envia as exceções ao Sentry. No `.env.example`, a taxa de traces é zero.
- **Logs:** saem em `stderr` no contêiner (`LOG_CHANNEL=stderr`). O código registra mudança de status, falha de canal de lembrete e aviso da lista de espera.
- **Saúde:** `GET /health` prova só que o PHP responde. A rota não testa o banco, o Redis nem o S3.
- **Fila:** os jobs que falham ficam em `failed_jobs`.
- O repositório não tem métricas de negócio, painel de fila nem alertas. O postmortem de 2022 cita alertas no Sentry, mas não é possível conferir isso no código.

## 10. Riscos

Os riscos abaixo vêm da leitura do código no HEAD. Nenhum foi corrigido, porque isso está fora do escopo.

| # | Risco | Evidência | Impacto |
|---|---|---|---|
| 1 | O `TenantScope` só filtra quando há uma clínica no contexto. Sem contexto, a consulta traz todas as clínicas. | `app/Tenancy/TenantScope.php` | Um job ou comando novo pode vazar dados sem dar erro. |
| 2 | O worker roda sem `TenantContext`. O job recebe só o `agendamentoId`. A ata de 2022 previa o `tenant_id` no payload. | `app/Jobs/EnviarLembreteAgendamento.php` | O risco 1 já vale para os jobs. |
| 3 | A coluna `tenant_id` aceita nulo em sete tabelas. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | Um registro sem clínica some das telas, e o banco não acusa. |
| 4 | O upgrade para o Laravel 10 (`40d1dc9`) retirou o `'*'` de `$proxies`, que o commit `69b2887` tinha incluído. A aplicação não confia mais nos headers do balanceador. | `app/Http/Middleware/TrustProxies.php` | URLs podem sair com `http`, e o limite por IP, usado no login da API, pode contar todos os clientes como um só. É preciso conferir em produção. |
| 5 | Os papéis existem, mas nenhuma rota os verifica. O método `ehAdmin()` não tem uso. | `app/Models/User.php`, `routes/web.php` | Qualquer pessoa da equipe acessa as notas clínicas e os anexos da clínica. |
| 6 | Os tokens do app não expiram. O código não oferece rota nem tela para revogá-los. | `config/sanctum.php`, `routes/api.php` | A revogação que motivou o [ADR-008](adrs/ADR-008-autenticar-o-app-com-tokens-opacos-do-sanctum.md) depende de ação direta no banco. |
| 7 | O login do painel não tem limite de tentativas. | `routes/web.php`, `app/Http/Controllers/Auth/LoginController.php` | Fica exposto a força bruta. |
| 8 | A marcação pelo painel verifica o conflito sem transação nem trava. A API usa as duas. | `app/Http/Controllers/AgendamentoController.php` | Dois agendamentos podem ocupar o mesmo horário. |
| 9 | Os feriados móveis só vão até 2020. | `config/feriados.php` | A agenda oferece horários em feriados como Carnaval e Corpus Christi. |
| 10 | Fila, cache e sessões dependem do mesmo Redis. | `config/queue.php`, `config/session.php`, `config/cache.php` | Uma falha derruba o login e os lembretes juntos. |
| 11 | O driver padrão dos canais é `log`. Sem a variável de ambiente, o lembrete não sai, mas o sistema grava `lembrete_enviado_em`. | `config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php` | Falha silenciosa de configuração. |
| 12 | Se o envio funcionar e a gravação de `lembrete_enviado_em` falhar, a nova tentativa envia de novo. | `app/Jobs/EnviarLembreteAgendamento.php` | O paciente recebe lembrete repetido. |
| 13 | A lista de espera "avisa" só com um log. O paciente não recebe nada. | `app/Listeners/AvisarListaEspera.php` | A entrada fica marcada como avisada sem aviso real. |
| 14 | O commit `827b1b7` removeu o comando `tenants:criar`, sem substituto. | `app/Console/Commands` | O repositório não mostra como criar uma clínica nova. |
| 15 | O repositório não contém a pipeline de deploy nem a infraestrutura de produção. | `docker-compose.yml` | Este HLD não consegue confirmar a produção atual. |
| 16 | `docs/ARQUITETURA.md` está desatualizado e não avisa isso. | `docs/ARQUITETURA.md` | Pessoas e agentes de IA podem tratá-lo como vigente. |
