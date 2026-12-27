# ADR-006: Enviar os lembretes por SMS com o Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima e Helena Duarte
- **Relações:**
  - amended by [ADR-014](ADR-014-adotar-whatsapp-cloud-api-como-canal-principal.md)
  - depends on [ADR-005](ADR-005-abstrair-canais-de-lembrete-em-uma-interface.md)

> Emenda: desde 2023-09-12, o SMS deixou de ser o canal principal e passou a ser o fallback do WhatsApp. O Twilio continua em uso.

## Contexto

Helena conversou com 6 clínicas, e todas disseram que o paciente não lê e-mail. A Odonto Vila Mariana mediu 22% de faltas em fevereiro de 2020. As clínicas pediam SMS, e muitas pediam WhatsApp.

## Opções consideradas

1. **SMS por um provedor externo, o Twilio** (escolhida).
2. **Continuar só no e-mail, com texto e horário melhores** (por exemplo, um envio 24 horas antes e outro 2 horas antes). Descartada: o paciente não abre o e-mail, então o horário não resolve.
3. **WhatsApp.** Adiada: Juliana considerou o WhatsApp oficial "bem burocrático" naquele momento, e o SMS era rápido de fazer.

**Outros provedores de SMS:** `Needs Input`. Rafael disse que "olhou" o Twilio. Falta saber se ele comparou outros provedores.

## Decisão

Os lembretes passam a sair por SMS, pelo Twilio. Rafael citou dois motivos para o provedor: a API simples e o número brasileiro. Ele também não queria construir o envio dentro da empresa.

## Consequências

### Positivas

- O SMS entrou em produção nas 3 parceiras em 2020-03-16, seis dias depois da decisão.
- O sistema ganhou um canal que não depende de o paciente abrir o e-mail.

### Negativas

- O SMS tem custo por mensagem. Em 2023, Rafael o descreveu como "caro por mensagem" e menos lido que o WhatsApp.
- O envio depende de um serviço externo. Em 2024-03-11, a instabilidade do Twilio deixou jobs presos e gerou mensagens repetidas.

## Evidências

- Commits `8aad430` (canal de SMS), `ecca671` (configuração no `.env`) e `13eb367` (telefone sem DDD).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`.
- Rastros: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10 a 2020-03-16 e 2024-03-12; [Slack #geral](../../contexto/slack/geral.md), 2023-09-12.
