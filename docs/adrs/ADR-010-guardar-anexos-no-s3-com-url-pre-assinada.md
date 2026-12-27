# ADR-010: Guardar os anexos no S3 e entregar por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, com Thiago Fonseca e Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-migrar-a-producao-da-vps-para-a-aws.md)
  - relates to [ADR-011](ADR-011-guardar-sessoes-no-redis.md)

## Contexto

Os anexos (exames e documentos) ficavam no disco local do servidor. Em 2021-08-09, Thiago subiu a segunda instância da aplicação atrás do balanceador.

No dia seguinte, uma clínica disse que "o anexo sumiu". O upload caía em uma instância, e o download caía na outra. O time tirou a segunda instância até resolver.

## Opções consideradas

1. **Amazon S3, com download por URL pré-assinada** (escolhida).
2. **Voltar a uma instância só.** Usada como paliativo de 2021-08-10 a 2021-08-18, não como solução.

**Outras opções:** `Needs Input`. A conversa vai direto para o S3. Falta saber se o time avaliou, por exemplo, um disco compartilhado entre as instâncias.

## Decisão

Os anexos ficam em um bucket S3 com acesso público bloqueado e criptografia. A aplicação usa uma role só com permissão de leitura e escrita nesse bucket. O download usa uma URL pré-assinada, que expira em poucos minutos. O arquivo nunca fica público.

No código, a validade é de 10 minutos (`VALIDADE_MINUTOS` em `app/Anexos/ArmazenamentoAnexos.php`).

## Consequências

### Positivas

- Qualquer instância lê e grava os mesmos anexos. As duas instâncias voltaram em 2021-08-18.
- O arquivo não fica público, e o link expira.

### Negativas

- O time precisou copiar cerca de 41 mil arquivos com um comando próprio (commit `220dd2e`) e atualizar o caminho de cada um no banco.
- O ambiente local ganhou mais um serviço, para simular o S3.
- Quem tiver a URL consegue baixar o arquivo enquanto ela valer. Essa é uma propriedade da URL pré-assinada. As fontes tratam o risco só com a validade curta.

## Observação sobre as fontes

O Slack cita o MinIO no ambiente de desenvolvimento. Ele valeu de 2021 a 2025. O commit `23ac85a` trocou o MinIO pelo S3Mock da Adobe. A troca só afeta o ambiente local.

## Evidências

- Commits `72295a3` (disco `s3`), `1eec607` (upload e URL temporária), `220dd2e` (cópia dos anexos antigos), `6ac7756` (content-type) e `23ac85a` (S3 local).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`.
- Rastros: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-08-10 a 2021-08-19; [docs/ARQUITETURA.md](../ARQUITETURA.md), "Anexos" (modelo anterior).
