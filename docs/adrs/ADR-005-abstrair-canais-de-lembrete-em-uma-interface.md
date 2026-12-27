# ADR-005: Abstrair os canais de lembrete em uma interface

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisor:** Rafael Lima, a partir de um pedido da Helena Duarte
- **Relações:** nenhuma substituição ou emenda. O [ADR-006](ADR-006-enviar-lembretes-por-sms-com-twilio.md) e o [ADR-014](ADR-014-adotar-whatsapp-cloud-api-como-canal-principal.md) dependem desta decisão.

## Contexto

O job de lembrete enviava o e-mail diretamente. Em 2020-03-10, o time decidiu incluir o SMS. Na mesma conversa, Helena avisou que um dia haveria WhatsApp e pediu: "deixa preparado".

## Opções consideradas

1. **Uma interface `CanalLembrete`, com uma implementação por canal** (escolhida).
2. **O job chamar o Twilio diretamente.** Descartada na conversa: "então o job não chama o Twilio direto".

Sobre quem escolhe o canal, Juliana perguntou se seria cada clínica. Rafael preferiu, naquele momento, um canal único para todas as clínicas, configurado no `.env`.

## Decisão

O job depende só da interface `CanalLembrete`. Cada canal é uma implementação dela. O e-mail virou a primeira implementação.

## Consequências

### Positivas

- O WhatsApp entrou em 2023 como mais uma implementação. Marcos registrou: "quase não mexemos no job". Juliana registrou: "a interface de 2020 se pagou".
- Um canal `log` permite rodar o fluxo em desenvolvimento sem enviar mensagem (commit `8e6ba6a`).

### Negativas

- A clínica não escolhe o canal. A configuração vale para todas. Rafael aceitou esse limite "por enquanto", e ele continua no HEAD (`config/lembretes.php`).
- Outras desvantagens percebidas na época: `Needs Input`. A conversa não registra nenhuma.

## Evolução

- 2023-09-12: a interface ganhou o método `aceita()`, e a classe `CanalComFallback` passou a compor canais (commit `16d93d2`). Ver o [ADR-014](ADR-014-adotar-whatsapp-cloud-api-como-canal-principal.md).
- 2023-12-05: o commit `5b4aca3` removeu a implementação de e-mail. `Needs Input`: nenhuma fonte explica a remoção. Falta saber se foi só limpeza de código sem uso ou uma decisão de produto.

## Evidências

- Commits `850b301` (interface), `8e6ba6a` (canal `log`), `16d93d2` (composição de canais) e `5b4aca3` (remoção do e-mail).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/CanalComFallback.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastros: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10; [Slack #geral](../../contexto/slack/geral.md), 2023-09-12.
