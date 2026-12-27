# ADR-002: Construir um monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO) e Juliana Prado
- **Relações:** nenhuma substituição ou emenda. O [ADR-007](ADR-007-expor-api-rest-versionada-na-url.md) depende desta decisão.

## Contexto

O MVP tinha prazo de três meses, com três clínicas parceiras em produção no começo de julho de 2019. A CEO tratou o prazo como inegociável, porque a primeira mensalidade das parceiras começava em julho.

O time técnico tinha duas pessoas, Rafael e Juliana. As telas previstas eram formulários e listagens. O app do paciente ficou fora do MVP.

## Opções consideradas

1. **Monólito em PHP com Laravel e telas em Blade, sem front-end separado** (escolhida).
2. **Back-end em Node com uma SPA em React.** Descartada: ninguém do time tinha experiência real com essa combinação, e o prazo não comportava a curva de aprendizado.

## Decisão

O Horalis é um monólito em PHP com Laravel. O servidor renderiza as telas em Blade. Não há front-end separado.

Motivos registrados na ata:

- o time dominava PHP e Laravel e já tinha entregado projetos assim;
- o prazo não deixava espaço para aprender outra stack nem para manter dois projetos (API e front-end);
- as telas do MVP não pediam interface muito dinâmica.

Rafael ressalvou que a escolha poderia ser revista se houvesse um app ou um front-end mais rico.

## Consequências

### Positivas

- O MVP entrou no ar em 2019-07-01 nas três parceiras, dentro do prazo (Slack #arquitetura, 2019-07-01).
- Não há build de JavaScript. O commit `92b00f0` removeu o `webpack.mix.js`, o `package.json` e o exemplo em Vue do projeto inicial.
- A API do app, criada em 2021, entrou no mesmo código e no mesmo deploy ([ADR-007](ADR-007-expor-api-rest-versionada-na-url.md)).

### Negativas

- O time desistiu, naquele momento, de um front-end mais dinâmico. A ata aceita esse limite.
- Em 2021 o sistema não tinha nenhuma API: "hoje tudo é Blade, né?" (Beatriz, 2021-02-17). O app do paciente exigiu criar uma.

## Observações sobre as fontes

- O commit `92b00f0` é de 2019-04-01, um dia antes da ata. Ele já diz "vamos de blade puro". A data desta ADR é a da ata, que registra a decisão do grupo, as alternativas e os motivos.
- `docs/ARQUITETURA.md` cita, em "Próximos passos", uma API GraphQL e um microsserviço de agenda em 2020. Nenhum commit implementa esses planos. O monólito continua no HEAD.

## Evidências

- Commits `c5c258b` (projeto Laravel 5.8), `92b00f0` (remove o front-end do projeto inicial) e `5a498bb` (layout do painel).
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`.
- Rastros: [ata do kickoff técnico, 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seções 1 e 2; [docs/ARQUITETURA.md](../ARQUITETURA.md), "Visão geral"; [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2019-07-01 e 2021-02-17.
