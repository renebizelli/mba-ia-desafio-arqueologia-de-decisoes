# ADR-011: Guardar as sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisor:** Rafael Lima
- **Relações:**
  - depends on [ADR-004](ADR-004-enviar-lembretes-por-fila-redis-com-worker.md)
  - relates to [ADR-010](ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

As sessões do painel ficavam em arquivo, no disco do servidor. Com a segunda instância da aplicação no ar, os usuários eram "deslogados do nada". A requisição caía em uma instância que não tinha o arquivo da sessão.

O mesmo incidente expôs o problema dos anexos, tratado no [ADR-010](ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md). São duas decisões separadas, tomadas na mesma conversa.

## Opções consideradas

1. **Sessões no Redis** (escolhida).
2. **Sessões em arquivo, com uma instância só.** Usada como paliativo até 2021-08-18.

**Outras opções:** `Needs Input`. As fontes não citam alternativas, como sessão no banco ou afinidade de sessão no balanceador. Falta saber se o time as avaliou.

## Decisão

As sessões do painel ficam no Redis (`SESSION_DRIVER=redis`). O motivo registrado é o Redis já existir no ElastiCache, com a conexão pronta.

## Consequências

### Positivas

- Qualquer instância atende qualquer usuário logado. As duas instâncias voltaram em 2021-08-18.
- A mudança foi só de configuração. Não houve serviço novo.

### Negativas

- O Redis passou a concentrar a fila, o cache e as sessões. Uma falha nele afeta os lembretes e também o login do painel. Essa consequência vem da configuração. As fontes não registram uma discussão sobre ela.

## Lacunas

- `Needs Input`: o commit `4e96d46` também trocou o cache de arquivo para Redis. A conversa só cita a sessão. Falta saber o motivo da troca do cache.

## Evidências

- Commit `4e96d46` (2021-08-17): `.env.example`, `config/session.php` e `config/cache.php`.
- Rastros: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-08-10 e 2021-08-18; [docs/ARQUITETURA.md](../ARQUITETURA.md), "Autenticação" (modelo anterior).
