# Arqueologia de Decisões: Horalis

Este fork reconstrói as decisões arquiteturais da Horalis, um SaaS de agendamento para clínicas, e descreve a arquitetura de hoje. As fontes são o código, o histórico do git e os rastros de `contexto/` e `docs/`.

O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Como navegar a entrega

Ordem sugerida de leitura:

1. [docs/adrs/README.md](docs/adrs/README.md): linha do tempo, grafo de relações e candidatos descartados.
2. [ADR-003](docs/adrs/ADR-003-isolar-cada-clinica-em-um-schema-proprio.md), [ADR-012](docs/adrs/ADR-012-criptografar-cpf-e-notas-clinicas-por-campo.md) e [ADR-013](docs/adrs/ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md): a história principal, do schema por clínica ao schema único.
3. As outras ADRs, na ordem da linha do tempo.
4. [docs/HLD.md](docs/HLD.md): o sistema como ele está no HEAD, com os riscos.
5. [docs/c4](docs/c4/): os diagramas [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml) e [C3](docs/c4/horalis-c3.puml).

## Ferramentas de IA

| Ferramenta | Papel |
|---|---|
| Claude Code, no aplicativo desktop, com o modelo Claude Opus 5.6 | Leu as fontes, comparou o histórico com os rastros, escreveu as ADRs, o HLD, os diagramas e este README, e montou o script de conferência |

Não usei os plugins de ADR e de C4 do curso. O texto saiu direto no formato pedido no enunciado, com status em inglês, `Needs Input` e commits citados.

Ferramentas sem IA: `git`, para o histórico e os diffs; `plantuml.jar`, para compilar os diagramas; e um script Python, para conferir as citações.

## Como o trabalho foi organizado

1. **Clone completo.** O histórico inteiro foi listado em ordem cronológica, com autor e data.
2. **Rastros.** A leitura começou por `contexto/LEIA-ME.md`. Depois vieram as atas, o e-mail, os dois canais do Slack, o documento de 2019 e o postmortem.
3. **Código do HEAD.** Rotas, middleware, models, jobs, comandos, configuração e Docker.
4. **Diffs dos commits candidatos.** Eles mostraram o que mudou de fato, além da mensagem do commit.
5. **Mapa de decisões.** Cada candidato passou pela regra dos 3 Es. Quatorze viraram ADR, e doze foram para a lista de descartados.
6. **ADRs e índice.** O porquê só entrou com uma fonte. Sem fonte, entrou `Needs Input`.
7. **HLD e C4.** Partiram do código do HEAD. O que só existe nos rastros está marcado.
8. **Conferência.** Um script verificou hashes, caminhos, links, datas, seções, pares de relações e o grafo. Uma releitura comparou as afirmações com o código.

Regra para as fontes: o código e o git provam **o que** mudou e **quando**. Os rastros explicam **por quê**. Quando dois rastros discordam, vale o registro mais próximo da decisão, escrito por quem participou dela.

## Prompts

O trabalho rodou em uma sessão só. O primeiro prompt foi o enunciado do desafio, colado inteiro. Este é o trecho que guiou a investigação:

```text
O desafio cabe em uma frase: reconstruir, a partir do código, do histórico do git e de rastros
incompletos, as decisões arquiteturais da Horalis e o retrato da arquitetura de hoje, sem inventar nada.
[...]
Motivos, alternativas e consequências vêm das fontes. O que as fontes não respondem fica marcado
como Needs Input, dizendo o que falta saber.
```

Durante a sessão, dois prompts curtos definiram onde o trabalho aconteceria:

```text
aqui esta o fork: https://github.com/renebizelli/mba-ia-desafio-arqueologia-de-decisoes
```

```text
a pasta de trabalho deve ser E:\Projetos\EngIA\_desafios
```

Depois da primeira entrega, um prompt pediu a revisão das ADRs:

```text
avalie sem há ADR duplicadas
```

A IA releu as 14 ADRs e comparou os pares próximos com uma pergunta: uma decisão pode mudar sem a outra? O resultado foi nenhuma duplicada, e nenhuma ADR mudou. O par mais discutível é o [ADR-010](docs/adrs/ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md) com o [ADR-011](docs/adrs/ADR-011-guardar-sessoes-no-redis.md), porque os dois nasceram do mesmo incidente. Eles continuam separados: um trata dos anexos, e o outro trata das sessões.

O prompt seguinte pediu a avaliação contrária, se alguma ADR junta mais de uma decisão:

```text
Avalei se alguma ADR pode ser reorganizada em mais de uma
```

A IA procurou ADRs com duas escolhas, cada uma com alternativas e motivos próprios nas fontes. Só o [ADR-014](docs/adrs/ADR-014-adotar-whatsapp-cloud-api-como-canal-principal.md) atende a esse critério: ele traz o WhatsApp como canal principal e a Cloud API no lugar de um BSP. A IA recomendou manter a ADR inteira, porque as duas escolhas estão no mesmo anúncio e as alternativas descartadas já estão registradas. Aceitei a recomendação, e as 14 ADRs continuam como estavam.

## Erros da IA e correções

Os erros abaixo estavam no rascunho gerado pela IA. A releitura contra o código, na mesma sessão, os encontrou. O rascunho está nos commits `87472ec` e `817f489`, e a correção está no commit seguinte. O diff mostra cada mudança.

### 1. A API "reaproveitava as regras do painel"

- **O que a IA escreveu:** no [ADR-007](docs/adrs/ADR-007-expor-api-rest-versionada-na-url.md), uma consequência positiva dizia que a API reaproveita "os models e as regras do painel, porque está no mesmo código". Parece natural em um monólito.
- **Evidência contrária:** os commits `e3b2252` e `8cd4f7d`, de 2025, extraem um serviço comum e apagam a cópia das regras na API. O commit `0ff7246`, de 2022, corrige a API, que ignorava os bloqueios de agenda.
- **Correção:** a duplicação virou uma consequência negativa, com os três commits.

### 2. "Um token por dispositivo"

- **O que a IA escreveu:** o [HLD](docs/HLD.md) dizia que o app usa um token do Sanctum por dispositivo. A frase veio do Slack de 2021-02-17.
- **Evidência contrária:** `app/Http/Controllers/Api/V1/AuthController.php` cria um token novo a cada login e não apaga o anterior. O dispositivo é só o nome do token.
- **Correção:** o HLD descreve o código. O [ADR-008](docs/adrs/ADR-008-autenticar-o-app-com-tokens-opacos-do-sanctum.md) registra a diferença entre a conversa e o código, com `Needs Input`.

### 3. "Em 2024 e 2025 só houve ajustes"

- **O que a IA escreveu:** o índice resumia os commits de 2024 e 2025 como "ajustes, correções, testes e refatorações".
- **Evidência contrária:** os commits `09c6423` (reagendamento pelo app) e `da7e7f6` (relatório de faltas) são funções novas de 2024.
- **Correção:** o índice cita as duas funções. A conclusão de que não houve decisão arquitetural nesses anos continua.

## O que as fontes não respondem

As principais perguntas para o time da Horalis:

- Por que o PostgreSQL? ([ADR-001](docs/adrs/ADR-001-usar-postgresql-como-banco-de-dados.md))
- Por que sair da VPS, e por que a AWS? ([ADR-009](docs/adrs/ADR-009-migrar-a-producao-da-vps-para-a-aws.md))
- A conversão dos dados criptografados terminou em todos os schemas? ([ADR-012](docs/adrs/ADR-012-criptografar-cpf-e-notas-clinicas-por-campo.md))
- Por que o tenant saiu do payload dos jobs? ([ADR-013](docs/adrs/ADR-013-unificar-clinicas-em-schema-unico-com-tenant-id.md))
- Como o piloto do WhatsApp rodou antes do primeiro commit do canal? ([ADR-014](docs/adrs/ADR-014-adotar-whatsapp-cloud-api-como-canal-principal.md))

## Como conferir

```
git merge-base --is-ancestor 683762f main
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

O primeiro e o terceiro comandos terminam com código 0. O segundo não lista nenhum arquivo.
