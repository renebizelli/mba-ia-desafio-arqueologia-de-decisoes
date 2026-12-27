# ADR-014: Adotar o WhatsApp, pela Cloud API da Meta, como canal principal dos lembretes

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisor:** Rafael Lima (anúncio), com avaliação de Juliana Prado
- **Relações:**
  - amends [ADR-006](ADR-006-enviar-lembretes-por-sms-com-twilio.md)
  - depends on [ADR-005](ADR-005-abstrair-canais-de-lembrete-em-uma-interface.md)

## Contexto

As clínicas pediam WhatsApp desde 2020. O SMS era caro por mensagem, e o paciente o lia muito menos que o WhatsApp.

Um piloto com 40 clínicas, em julho e agosto de 2023, mostrou queda das faltas de 18% para 11%.

## Opções consideradas

1. **WhatsApp direto pela Cloud API da Meta, com SMS de fallback** (escolhida).
2. **Ficar só no SMS.** Descartada pelo custo e pela leitura menor. Rafael explicou: "o SMS é o 18% do piloto".
3. **WhatsApp por um BSP (intermediário).** O time olhou dois. Descartada: os BSPs cobram por mensagem além do valor da Meta, e seriam mais um intermediário com dados de pacientes.

## Decisão

O WhatsApp é o canal principal dos lembretes em todas as clínicas, pela Cloud API da Meta. Só recebe WhatsApp o paciente com `aceita_whatsapp` marcado. Sem o aceite, ou se o envio falhar, o lembrete sai por SMS.

**Emenda ao [ADR-006](ADR-006-enviar-lembretes-por-sms-com-twilio.md):** o SMS pelo Twilio deixa de ser o canal principal e vira fallback.

## Consequências

### Positivas

- As faltas caíram de 18% para 11% nas clínicas do piloto.
- A integração ficou simples: um template aprovado na Meta e uma chamada HTTP por lembrete.
- A interface do [ADR-005](ADR-005-abstrair-canais-de-lembrete-em-uma-interface.md) absorveu o canal novo com pouca mudança no job.

### Negativas

- O sistema depende de dois provedores externos de mensagem.
- O canal exige o aceite do paciente. O time precisou incluir esse dado no cadastro (commit `e1dc55f`).
- O texto depende de um template aprovado no gerenciador da Meta.

## Observação sobre as fontes

O piloto é de julho e agosto de 2023. O primeiro commit do canal é de 2023-09-05 (`174d1ba`). `Needs Input`: nenhuma fonte explica como o piloto rodou antes desse código. Falta saber se houve uma branch, outra ferramenta ou envio manual.

## Evidências

- Commits `174d1ba` (canal), `e1dc55f` (aceite), `16d93d2` (canal principal com fallback) e `0e38e8f` (testes).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: [Slack #geral](../../contexto/slack/geral.md), 2023-09-12; [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10.
