# Decisões arquiteturais da Horalis

Este índice é a porta de entrada das ADRs. As ADRs registram decisões de 2019 a 2023, reconstruídas do código, do histórico do git e dos rastros. A investigação não encontrou decisão arquitetural nova em 2024 e 2025. Os commits desses anos trazem funções pontuais (como o reagendamento, `09c6423`, e o relatório de faltas, `da7e7f6`), ajustes, correções, testes e refatorações.

**Como ler:** `Needs Input` marca o que as fontes não respondem. Não é uma pendência de redação. É uma pergunta para quem viveu a decisão.

## Linha do tempo

| Nº | Título | Status | Data |
|---|---|---|---|
| [ADR-001](ADR-001-usar-postgresql-como-banco-de-dados.md) | Usar PostgreSQL como banco de dados | Accepted | 2019-04-01 |
| [ADR-002](ADR-002-construir-um-monolito-laravel-com-blade.md) | Construir um monólito Laravel com telas em Blade | Accepted | 2019-04-02 |
| [ADR-003](ADR-003-isolar-cada-clinica-em-um-schema-proprio.md) | Isolar os dados de cada clínica em um schema próprio | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-enviar-lembretes-por-fila-redis-com-worker.md) | Enviar lembretes por uma fila no Redis com worker dedicado | Accepted | 2020-02-12 |
| [ADR-005](ADR-005-abstrair-canais-de-lembrete-em-uma-interface.md) | Abstrair os canais de lembrete em uma interface | Accepted | 2020-03-10 |
| [ADR-006](ADR-006-enviar-lembretes-por-sms-com-twilio.md) | Enviar os lembretes por SMS com o Twilio | Accepted | 2020-03-10 |
| [ADR-007](ADR-007-expor-api-rest-versionada-na-url.md) | Expor uma API REST com a versão na URL para o app do paciente | Accepted | 2021-02-17 |
| [ADR-008](ADR-008-autenticar-o-app-com-tokens-opacos-do-sanctum.md) | Autenticar o app do paciente com tokens opacos do Sanctum | Accepted | 2021-02-17 |
| [ADR-009](ADR-009-migrar-a-producao-da-vps-para-a-aws.md) | Migrar a produção da VPS para a AWS | Accepted | 2021-05-11 |
| [ADR-010](ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md) | Guardar os anexos no S3 e entregar por URL pré-assinada | Accepted | 2021-08-10 |
| [ADR-011](ADR-011-guardar-sessoes-no-redis.md) | Guardar as sessões do painel no Redis | Accepted | 2021-08-10 |
| [ADR-012](ADR-012-criptografar-cpf-e-notas-clinicas-por-campo.md) | Criptografar CPF e notas clínicas campo a campo | Accepted | 2022-05-04 |
| [ADR-013](ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md) | Unificar as clínicas em um schema único com `tenant_id` | Accepted | 2022-05-20 |
| [ADR-014](ADR-014-adotar-whatsapp-cloud-api-como-canal-principal.md) | Adotar o WhatsApp, pela Cloud API da Meta, como canal principal dos lembretes | Accepted | 2023-09-12 |

## Grafo de relações

Cada par tem uma seta só. A seta sai da ADR que declara `supersedes`, `amends`, `depends on` ou `relates to`.

```mermaid
flowchart LR
    A001["ADR-001<br/>PostgreSQL"]
    A002["ADR-002<br/>Monólito Laravel"]
    A003["ADR-003<br/>Schema por clínica<br/>(Superseded)"]
    A004["ADR-004<br/>Fila no Redis"]
    A005["ADR-005<br/>Interface de canais"]
    A006["ADR-006<br/>SMS com Twilio"]
    A007["ADR-007<br/>API REST v1"]
    A008["ADR-008<br/>Sanctum"]
    A009["ADR-009<br/>Migração para a AWS"]
    A010["ADR-010<br/>Anexos no S3"]
    A011["ADR-011<br/>Sessões no Redis"]
    A012["ADR-012<br/>Criptografia por campo"]
    A013["ADR-013<br/>Schema único com tenant_id"]
    A014["ADR-014<br/>WhatsApp Cloud API"]

    A003 -->|depends on| A001
    A006 -->|depends on| A005
    A007 -->|depends on| A002
    A008 -->|depends on| A007
    A010 -->|depends on| A009
    A010 -.->|relates to| A011
    A011 -->|depends on| A004
    A013 ==>|supersedes| A003
    A013 -->|depends on| A012
    A013 -->|amends| A008
    A014 -->|amends| A006
    A014 -->|depends on| A005

    classDef superseded fill:#eeeeee,stroke:#999999,color:#666666,stroke-dasharray:4 3
    class A003 superseded
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. A decisão precisa ser **estrutural** (molda o sistema), **evidente** (as fontes mostram uma decisão) e **estável** (dura no tempo).

| Candidato | Evidência | Estrutural | Evidente | Estável | Por que ficou de fora |
|---|---|---|---|---|---|
| Busca de pacientes com Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57`; reverts `a9de541`, `307e564`, `c99efbb`; [#geral](../../contexto/slack/geral.md), 2023-05-09 a 2023-06-07 | Não | Sim | **Não** | Era um teste com prazo de duas semanas. O time reverteu tudo em três semanas, e a arquitetura voltou ao que era. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; [#geral](../../contexto/slack/geral.md), 2023-01-10 | **Não** | Sim | Sim | É ferramenta de formatação. O commit é grande, mas não muda estrutura nem comportamento. |
| Correção dos lembretes 3 horas adiantados | `81c9949`; [#geral](../../contexto/slack/geral.md), 2022-11-08 | **Não** | Sim | Sim | É a correção de um bug. O erro aparece como consequência no [ADR-013](ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md). |
| Ajuste de `timeout`, `tries` e `backoff` dos jobs | `83763e2`; [#arquitetura](../../contexto/slack/arquitetura.md), 2024-03-12 | **Não** | Sim | **Não** | São parâmetros de operação, fáceis de mudar. A decisão de usar a fila já está no [ADR-004](ADR-004-enviar-lembretes-por-fila-redis-com-worker.md). |
| Upgrades de Laravel, PHP, PostgreSQL e Redis | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `3962b4f`, `c83bd4a`; [#arquitetura](../../contexto/slack/arquitetura.md), 2023-07-05 | **Não** | Sim | **Não** | É manutenção de versão, sem troca de tecnologia. Rafael descreveu o de 2023 como "só dependência". |
| API GraphQL e microsserviço de agenda | [docs/ARQUITETURA.md](../ARQUITETURA.md), "Próximos passos" (`fd9a487`) | Sim | **Não** | **Não** | Eram intenções de 2019. Nenhum commit as implementa, e nenhuma fonte mostra uma decisão. A API nasceu REST ([ADR-007](ADR-007-expor-api-rest-versionada-na-url.md)). |
| Evento de mudança de status do agendamento | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não** | **Não** | Sim | É um padrão local, síncrono, com um evento e dois listeners. Nenhum rastro mostra uma decisão. O HLD descreve o mecanismo. |
| Serviço de disponibilidade | `e3b2252`, `8cd4f7d` | **Não** | **Não** | Sim | É uma refatoração interna que remove duplicação entre o painel e a API. |
| Sentry para erros | `2bc64ae`, `4e03756` | **Não** | **Não** | Sim | É uma integração de apoio, sem discussão nas fontes. Trocar a ferramenta não mudaria a estrutura. O HLD a descreve. |
| Remoção do canal de e-mail | `5b4aca3` | **Não** | **Não** | Sim | Só remove uma implementação da interface. Nenhuma fonte dá o motivo. O [ADR-005](ADR-005-abstrair-canais-de-lembrete-em-uma-interface.md) registra o `Needs Input`. |
| Scheduler em contêiner próprio | `d93c79b` | **Não** | **Não** | Sim | Substitui o cron da VPS. É parte da ida para a AWS ([ADR-009](ADR-009-migrar-a-producao-da-vps-para-a-aws.md)). |
| Link de teleconsulta no agendamento | `e28ebbc`, `f6926c7`, `b753a26` | **Não** | **Não** | Sim | É um campo de texto com uma URL. Não há integração com serviço de vídeo. |
