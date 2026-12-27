# ADR-012: Criptografar CPF e notas clínicas campo a campo

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisor:** Rafael Lima, a partir da orientação da DPO Paula Mendes
- **Relações:** nenhuma substituição ou emenda. O [ADR-013](ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md) depende desta decisão.

## Contexto

Depois do incidente de 2022-04-12, a empresa avaliava juntar os dados de todas as clínicas. Rafael e Helena consultaram a DPO.

Em 2022-05-03, ela respondeu que a unificação não é proibida pela LGPD, mas retira a proteção que vinha da separação. Ela pediu a criptografia dos campos sensíveis antes de qualquer unificação.

A recepção busca paciente por CPF o tempo todo. Um CPF criptografado não pode ser pesquisado diretamente.

## Opções consideradas

1. **Criptografia por campo na aplicação, com um hash com chave para a busca por CPF** (escolhida).
2. **Só a criptografia em repouso do banco gerenciado.** Descartada: protege contra o roubo do disco ou do backup. Não protege contra quem tem acesso ao banco nem contra uma consulta errada.
3. **Unificar primeiro e criptografar depois, ou fazer as duas coisas juntas.** A DPO não recomendou.

## Decisão

A aplicação grava `cpf` e `notas_clinicas` já criptografados, com o cast `encrypted` do Laravel. A coluna `cpf_hash` guarda um HMAC-SHA256 do CPF, calculado com uma chave própria. A busca por CPF compara os hashes.

Em 2022-05-04, Rafael confirmou por e-mail que isso viria antes de qualquer unificação.

## Consequências

### Positivas

- Quem lê a tabela diretamente não vê o CPF nem as notas em texto claro.
- A busca por CPF completo continua funcionando.
- A condição da DPO para a unificação ficou implementável ([ADR-013](ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md)).

### Negativas

- O CPF só pode ser pesquisado pelo número completo. O hash não permite busca parcial.
- O sistema passou a depender de duas chaves, a da aplicação e a do hash. A DPO pediu que elas ficassem fora do banco.
- Os dados antigos precisaram de conversão, com um comando próprio (commit `1896d92`).

## Lacunas

- `Needs Input`: em 2022-05-20, ainda faltava confirmar que a conversão rodou em todos os schemas (ata de tenancy, prazo 2022-05-27). Nenhuma fonte registra essa confirmação.

## Evidências

- Commits `1be1d22` (criptografia), `98ff77d` (busca com hash), `1896d92` (conversão dos dados) e `0b019de` (testes).
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `tests/Feature/CriptografiaTest.php`.
- Rastros: [e-mail da DPO, 2022-05-03 e 2022-05-04](../../contexto/emails/2022-05-03-dpo-criptografia.md); [ata de multi-tenancy, 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), "Condição para a migração".
