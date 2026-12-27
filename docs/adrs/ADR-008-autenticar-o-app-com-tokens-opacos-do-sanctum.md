# ADR-008: Autenticar o app do paciente com tokens opacos do Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira e Juliana Prado
- **Relações:**
  - depends on [ADR-007](ADR-007-expor-api-rest-versionada-na-url.md)
  - amended by [ADR-013](ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md)

> Emenda: a unificação dos schemas mudou o lugar da tabela de tokens e a forma de descobrir a clínica. O uso do Sanctum e do token opaco continua igual.

## Contexto

A API do app precisava autenticar o paciente. Juliana levantou o requisito principal: derrubar um token quando o paciente perde o celular ou a clínica bloqueia o paciente.

## Opções consideradas

1. **Laravel Sanctum, com token opaco guardado no banco** (escolhida).
2. **JWT com tymon/jwt-auth.** Beatriz já tinha usado em outro emprego. Descartada: um JWT sem estado é difícil de revogar. A saída seria uma blacklist no cache ou um token curto com refresh. Rafael resumiu: "aí a gente reinventa sessão em cima de jwt".

## Decisão

A API usa o Sanctum, com um token opaco por dispositivo. Para revogar um token, basta apagar a linha no banco.

Em 2021-02-18, o time completou o desenho para o modelo de schemas. A tabela de tokens ficava no schema da clínica. O app mandava o slug da clínica no login e no header `X-Clinica`.

## Consequências

### Positivas

- A revogação é direta, sem blacklist nem refresh.
- O pacote é oficial do Laravel. O projeto evita uma dependência de terceiro.

### Negativas

- Cada requisição da API consulta o token no banco. Essa é uma consequência direta do token opaco guardado no banco.
- No modelo de schemas, o app precisava informar a clínica em toda requisição, antes da autenticação.
- Outras desvantagens percebidas na época: `Needs Input`. A conversa não registra nenhuma.

## Lacunas

- `Needs Input`: os tokens não expiram (`expiration` é `null` em `config/sanctum.php`). Nenhuma fonte diz se isso foi uma escolha ou o valor padrão do pacote.

- A decisão fala em "um token por dispositivo". O código cria um token novo a cada login e usa o dispositivo só como nome. Ele não apaga o token anterior. `Needs Input`: falta saber se isso foi intencional.

## Evidências

- Commits `4381c6b` (instala o Sanctum), `e75f608` (login por token) e `9356b12` (clínica identificada pelo dono do token).
- Arquivos: `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `config/sanctum.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastro: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-02-17 e 2021-02-18.
