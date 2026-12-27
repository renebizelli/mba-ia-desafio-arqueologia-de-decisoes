# ADR-007: Expor uma API REST com a versão na URL para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima e Beatriz Nogueira, com participação de Marcos Teixeira
- **Relações:**
  - depends on [ADR-002](ADR-002-construir-um-monolito-laravel-com-blade.md)

## Contexto

O app do paciente precisava mostrar horários livres, marcar, listar e cancelar agendamentos. O sistema só tinha telas em Blade.

Um app de loja não permite forçar a atualização. Beatriz lembrou que alguns pacientes ficariam meses com a versão antiga instalada. O contrato da API não poderia quebrar.

## Opções consideradas

1. **REST com a versão na URL (`/api/v1`)** (escolhida).
2. **REST com a versão no header.** Marcos perguntou se seria mais "correto". Descartada: na URL, a versão é mais fácil de ver no log e de rotear, e o app só precisa mudar a URL base.

`docs/ARQUITETURA.md` previa, em 2019, uma API GraphQL. **Por que o GraphQL foi abandonado:** `Needs Input`. A conversa de 2021 não cita GraphQL. Falta saber se o time o avaliou de novo ou só esqueceu o plano.

## Decisão

A API é REST e mora no mesmo monólito, em `routes/api.php`. A versão fica na URL, em `/api/v1`. Uma mudança que quebre o contrato cria a `/api/v2`, e a v1 continua ativa até os pacientes atualizarem o app.

## Consequências

### Positivas

- A API entrou em produção em 2021-03-24, cerca de cinco semanas depois da decisão.
- O contrato se manteve. Em 2023-08-01, o app 3.0 ainda usava a v1.
- A API usa os mesmos models do painel, porque está no mesmo código.

### Negativas

- O time assumiu o custo de manter a v1 enquanto houver app antigo instalado. Uma v2 conviveria com ela.
- As regras de horário livre e de conflito ficaram duplicadas entre a API e o painel até 2025. O commit `e3b2252` extraiu um serviço, e o commit `8cd4f7d` passou a usá-lo na API. Um efeito visível da separação foi a API ignorar os bloqueios de agenda até 2022 (commit `0ff7246`).
- Beatriz reconheceu que a versão no header seria mais "correta". O time preferiu a praticidade.

## Evidências

- Commits `e75f608` (prefixo `v1` e login), `c1f87bc` (horários livres), `5d1b376` (agendamentos), `b267361` (cancelamento) e `4f09b9c` (testes).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-02-17, 2021-03-24 e 2023-08-01; [docs/ARQUITETURA.md](../ARQUITETURA.md), "Próximos passos".
