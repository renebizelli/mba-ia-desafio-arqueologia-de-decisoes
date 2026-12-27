# ADR-013: Unificar as clínicas em um schema único com `tenant_id`

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca e Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolar-cada-clinica-em-um-schema-proprio.md)
  - depends on [ADR-012](ADR-012-criptografar-cpf-e-notas-clinicas-por-campo.md)
  - amends [ADR-008](ADR-008-autenticar-o-app-com-tokens-opacos-do-sanctum.md)

## Contexto

Em 2022-04-12, uma release criou uma coluna em `agendamentos`. O `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas. O código novo já estava no ar, e as clínicas não migradas receberam erro 500.

O postmortem pediu a avaliação do modelo de multi-tenancy. A reunião de 2022-05-20 listou dois problemas que a solução precisava resolver:

1. o tempo de migration crescia com o número de clínicas, e a previsão era passar de 600 até o fim de 2023;
2. o deploy criava um estado misto, com clínicas migradas e não migradas ao mesmo tempo.

## Opções consideradas

1. **Schema único, com coluna `tenant_id` e escopo global na aplicação** (escolhida).
2. **Manter um schema por clínica e migrar em paralelo.** Um protótipo indicou queda de 5h30 para perto de 50 minutos. Descartada: só reduz o tempo. O crescimento e o estado misto continuam.
3. **Um banco por clínica.** Descartada: piora a migração, o custo e a gestão de conexões.
4. **Schema único com Row Level Security do PostgreSQL.** Descartada por dois motivos: conflito com o pool de conexões, com risco de uma requisição herdar a clínica da anterior, e falta de domínio do time em RLS. Rafael deixou a ideia aberta para o futuro.

## Decisão

Todas as clínicas usam as mesmas tabelas, com a coluna `tenant_id`. A trait `BelongsToTenant` aplica um escopo global nos models e preenche a coluna na criação. Um middleware define a clínica a partir do usuário logado ou do dono do token. O `tenants:migrate` deixa de existir.

A unificação só podia começar depois da criptografia do [ADR-012](ADR-012-criptografar-cpf-e-notas-clinicas-por-campo.md).

**Emenda ao [ADR-008](ADR-008-autenticar-o-app-com-tokens-opacos-do-sanctum.md):** a tabela de tokens saiu dos schemas das clínicas. O header `X-Clinica` deixou de ser necessário, e o commit `9356b12` o removeu. A clínica vem do dono do token.

## Consequências

### Positivas

- A migration roda uma vez só, qualquer que seja o número de clínicas.
- O deploy não tem mais estado misto entre clínicas.
- A conta de infraestrutura caiu. A ata trata isso como efeito colateral, não como motivo.

### Negativas

- A separação física deixou de existir. Uma consulta fora do escopo global (`DB::table`, `withoutGlobalScopes` ou SQL cru) pode trazer dados de outra clínica. O time aceitou o risco, com testes de isolamento e revisão obrigatória desses usos.
- A migração exigiu copiar os dados e trocar os identificadores (commit `f60eb60`). O comando não copiava os tokens do app, e os pacientes precisaram entrar de novo.
- A reescrita do comando de lembretes introduziu um erro de fuso. Os lembretes saíram 3 horas adiantados até 2022-11-08 (commit `81c9949`).

## Divergência entre fontes

As fontes divergem sobre o motivo da unificação:

- **Ata de 2022-05-20 e postmortem:** o motivo é o deploy, com o tempo de migration e o estado misto. A ata diz que a economia com o RDS "**não foi motivo da escolha**". Rafael até pediu para não vender a mudança como economia.
- **Helena no Slack #geral, 2023-10-17:** "a unificação do banco foi pra economizar no RDS". Thiago respondeu que a conta caiu bastante.

**Fonte adotada:** a ata. Quem decidiu a escreveu no dia da decisão. O postmortem, anterior a ela, confirma o problema. A mensagem da Helena é de 17 meses depois, e ela não está entre os participantes da reunião. A resposta do Thiago confirma o efeito, não o motivo.

## Diferença entre o plano e o código

A ata previa que os jobs carregassem o `tenant_id` no payload. O código não fez isso. O commit `827b1b7` retirou o tenant do job, que hoje recebe só o `agendamentoId`. `Needs Input`: falta saber por que o plano mudou.

## Evidências

- Commits `396964c` (escopo global), `e75b0d0` (middleware), `08fab1a` (`tenant_id` nas tabelas), `f60eb60` (cópia dos dados), `f61f605` (testes de isolamento), `827b1b7` (remove o schema por clínica) e `9356b12` (clínica pelo dono do token).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: [ata de multi-tenancy, 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md); [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md); [e-mail da DPO, 2022-05-03](../../contexto/emails/2022-05-03-dpo-criptografia.md); [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2022-06-27; [Slack #geral](../../contexto/slack/geral.md), 2022-11-08 e 2023-10-17.
