# ADR-001: Usar PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisor:** Rafael Lima (CTO)
- **Relações:** nenhuma substituição ou emenda. O [ADR-003](ADR-003-isolar-cada-clinica-em-um-schema-proprio.md) depende desta decisão.

## Contexto

O projeto começou em 2019-04-01. O primeiro commit já traz o PostgreSQL como conexão padrão e como serviço do ambiente de desenvolvimento.

A ata do kickoff, escrita no dia seguinte, não discute a escolha. Ela só registra o fato: "Banco: Postgres (o Rafael já deixou configurado)".

## Opções consideradas

- **PostgreSQL**: a opção adotada.
- **Outras opções:** `Needs Input`. As fontes não dizem se outro banco foi avaliado. Falta saber quais bancos Rafael comparou, se comparou algum.

## Decisão

O Horalis usa o PostgreSQL como banco de dados relacional único.

**Motivo:** `Needs Input`. Nenhuma fonte explica por que o Rafael escolheu o PostgreSQL. Falta saber o critério usado (experiência anterior, suporte a schemas, licença, custo ou outro).

A ligação com o isolamento por schema é tentadora, mas não está provada. A ata registra o banco como já configurado e decide o isolamento em outro item da pauta. Nenhuma fonte diz que o banco foi escolhido por causa dos schemas.

## Consequências

### Positivas

- O recurso de schemas e o `search_path` do PostgreSQL permitiram o isolamento por clínica do [ADR-003](ADR-003-isolar-cada-clinica-em-um-schema-proprio.md) (commit `7a4da6a`).
- O banco continua o mesmo desde 2019. A infraestrutura passou da VPS para o RDS sem troca de tecnologia (`docs/postmortems/2022-04-12-deploy-travado.md`).

### Negativas

- O código passou a usar recursos específicos do PostgreSQL. Exemplos no HEAD: o operador `ilike` em `app/Http/Controllers/PacienteController.php` e o `ALTER COLUMN ... TYPE text` em `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`.
- Outras desvantagens percebidas na época: `Needs Input`. As fontes não registram nenhuma avaliação.

## Evidências

- Commit `c5c258b` (2019-04-01): `config/database.php` e `.env.example` com `pgsql`; `docker-compose.yml` com o serviço `postgres`.
- Commits `ea99585`, `3962b4f` e `c83bd4a`: só trocam a versão do PostgreSQL no ambiente local (13, 15 e 16).
- Rastro: [ata do kickoff técnico, 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 2.
