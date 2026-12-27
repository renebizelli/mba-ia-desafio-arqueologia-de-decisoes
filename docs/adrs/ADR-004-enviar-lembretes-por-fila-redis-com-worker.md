# ADR-004: Enviar lembretes por uma fila no Redis com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira e Juliana Prado
- **Relações:** nenhuma substituição ou emenda. O [ADR-011](ADR-011-guardar-sessoes-no-redis.md) depende desta decisão.

## Contexto

O comando `lembretes:enviar` rodava a cada 10 minutos e enviava os e-mails de forma síncrona, com uma conexão SMTP por mensagem. Ele foi escrito para 3 clínicas e levava 20 segundos.

Em 2020-02-10, uma execução levou 14 minutos. A execução seguinte começou antes do fim da anterior, e as duas pegaram os mesmos agendamentos. Pacientes receberam o lembrete duas ou três vezes.

## Opções consideradas

1. **Fila no Redis com worker em contêiner separado** (escolhida).
2. **Só `withoutOverlapping` no agendador.** Insuficiente: resolve a duplicação, mas atrasa os lembretes. O time adotou a trava junto com a fila, como complemento.
3. **Fila no banco (driver `database`).** Descartada: o worker faria polling e lock na tabela de jobs o tempo todo, e o Postgres já ficava apertado na VPS à tarde. Também havia dúvida sobre o schema em que a tabela ficaria.
4. **Amazon SQS.** Descartada: a empresa não estava na AWS, e Rafael não queria abrir uma conta só para ter fila. Ele deixou a revisão em aberto para uma eventual ida à AWS.

## Decisão

O comando vira `lembretes:enfileirar`. Ele só seleciona os agendamentos e despacha um job por lembrete. O job `EnviarLembreteAgendamento` vai para a fila `notificacoes`, no Redis. Um worker dedicado processa a fila.

Uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes.

## Consequências

### Positivas

- O comando passou a rodar em 3 segundos (Slack, 2020-02-17). No dia seguinte não havia reclamação de lembrete duplicado.
- No incidente de 2022-04-12, os jobs que falharam ficaram na fila e puderam ser reprocessados (postmortem).
- O Redis já estava disponível quando as sessões precisaram de um lugar compartilhado ([ADR-011](ADR-011-guardar-sessoes-no-redis.md)).

### Negativas

- O sistema ganhou dois processos para operar, o Redis e o worker.
- O tempo limite do job e o do worker precisam combinar. Em 2024-03, o job tinha limite de 120 segundos e o worker de 60. O worker matava o job, e alguns SMS saíram repetidos. O commit `83763e2` ajustou os valores.
- O worker precisa entrar no plano de deploy. O postmortem de 2022 registra que não havia procedimento para pausá-lo.

## Lacunas

- `Needs Input`: as fontes não dizem se o SQS foi reavaliado depois da ida para a AWS ([ADR-009](ADR-009-migrar-a-producao-da-vps-para-a-aws.md)), como Rafael sugeriu. Falta saber se houve essa conversa e qual foi a conclusão.

## Evidências

- Commits `e4cf1d5` (Redis e worker), `2fb26b9` (job), `d79772d` (comando novo) e `8142e75` (trava no cache).
- Arquivos: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-02-11 a 2020-02-18 e 2024-03-12; [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md).
