# ADR-003: Isolar os dados de cada clínica em um schema próprio

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO) e Juliana Prado
- **Relações:**
  - superseded by [ADR-013](ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md)
  - depends on [ADR-001](ADR-001-usar-postgresql-como-banco-de-dados.md)

## Contexto

O sistema guarda dados de saúde, que a LGPD trata como sensíveis. O advogado da empresa recomendou isolar os dados de cada clínica "da forma mais forte que for viável". O objetivo era evitar que um erro de programação mostrasse pacientes de uma clínica a outra.

## Opções consideradas

1. **Um schema por clínica no mesmo banco** (escolhida). Cada clínica tem um schema `clinica_<slug>` com as mesmas tabelas.
2. **Banco único com uma coluna `clinica_id` em cada tabela.** Descartada pelo risco de vazamento: basta uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Cada clínica tem o seu schema no PostgreSQL. A aplicação identifica a clínica pelo usuário logado e troca o `search_path` da conexão em cada requisição. O schema `public` guarda só `tenants` e `users`.

## Consequências

### Positivas

- Uma consulta sem filtro não enxerga os dados de outra clínica.
- A separação dava uma proteção "de graça" do ponto de vista da LGPD, nas palavras da DPO em 2022.

### Negativas

- As migrations da clínica precisavam rodar em cada schema, com um comando próprio (`tenants:migrate`). Rafael já previu essa necessidade no kickoff.
- O tempo de migration crescia com o número de clínicas. Em 2022-04-12, o comando levou cerca de 5h30 para passar por 380 schemas, e as clínicas ainda não migradas receberam erro 500.
- Outras decisões ficaram mais complexas. O time precisou definir em qual schema ficariam a tabela de jobs (2020-02-12) e a tabela de tokens (2021-02-18).

Esses custos levaram ao [ADR-013](ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md).

## Divergência entre fontes

As fontes divergem sobre a origem da escolha do schema:

- `docs/ARQUITETURA.md` atribui o isolamento por schema à orientação do advogado ("Essa foi a orientação do advogado da empresa").
- A ata do kickoff diz que o advogado pediu o isolamento mais forte que fosse viável. O grupo escolheu o schema e comparou essa opção com a coluna `clinica_id`.

**Fonte adotada:** a ata. Juliana a escreveu no dia da reunião, e ela registra a alternativa e o motivo do descarte. O documento de arquitetura é um resumo escrito mais de dois meses depois. O motivo de fundo, a LGPD, é o mesmo nas duas fontes.

## Evidências

- Commits `3b304c1` e `7a4da6a` (schema por clínica e `search_path`), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`) e `827b1b7` (remoção do modelo, 2022-06-28).
- Arquivos da época, já removidos do HEAD: `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`.
- Rastros: [ata do kickoff técnico, 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 3; [docs/ARQUITETURA.md](../ARQUITETURA.md), "Banco de dados e clínicas"; [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md); [e-mail da DPO, 2022-05-03](../../contexto/emails/2022-05-03-dpo-criptografia.md); [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2019-05-14, 2020-02-12 e 2021-02-18.
