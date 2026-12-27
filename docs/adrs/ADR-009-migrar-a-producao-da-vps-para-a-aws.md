# ADR-009: Migrar a produção da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-05-11
- **Decisor:** `Needs Input`. Rafael Lima anunciou a conclusão, mas as fontes não dizem quem decidiu.
- **Relações:** nenhuma substituição ou emenda. O [ADR-010](ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md) depende desta decisão.

## Contexto

Desde 2019, a produção rodava em uma única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor. O Redis e o worker entraram nela em 2020.

Os rastros mostram dois sinais de aperto na VPS: o Postgres ficava "apertado" à tarde (2020-02-12), e o disco chegou a 85% (2020-05-06). **Nenhuma fonte liga esses sinais à migração.** Eles aparecem aqui só como fatos do período.

## Opções consideradas

- **AWS, com RDS, ElastiCache, aplicação e worker**: a opção adotada.
- **Outras opções:** `Needs Input`. As fontes não citam nenhuma. Falta saber se o time avaliou outro provedor, uma VPS maior ou uma segunda VPS.

## Decisão

A produção sai da VPS e vai para a AWS. O PostgreSQL passa para o RDS, e o Redis passa para o ElastiCache. A aplicação e o worker também rodam na AWS. A aplicação fica atrás de um balanceador.

**Motivo:** `Needs Input`. O único registro da migração é o aviso de conclusão, em 2021-06-07. Ele não traz motivo, alternativas nem custo. Falta saber o que levou a empresa a sair da VPS.

## Consequências

### Positivas

- O balanceador permitiu subir uma segunda instância da aplicação, em 2021-08-09.
- O banco passou a ter criptografia de disco no serviço gerenciado (e-mail da DPO, 2022-05-03).
- A empresa passou a ter conta na AWS, o que abriu o uso do S3 ([ADR-010](ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md)).

### Negativas

- Com duas instâncias, o que ficava no disco local quebrou. Anexos deram 404, e usuários perderam a sessão (2021-08-10). O [ADR-010](ADR-010-guardar-anexos-no-s3-com-url-pre-assinada.md) e o [ADR-011](ADR-011-guardar-sessoes-no-redis.md) resolveram esses problemas.
- O limite de conexões do RDS virou uma preocupação (ata de 2022-05-20).
- O script de deploy saiu do repositório (commit `cad4e26`), e a pipeline nova não está nele. O repositório não descreve mais como o sistema chega à produção.

## Sobre a data

As fontes não registram o dia da decisão. A data desta ADR é a da primeira evidência: o commit `69b2887`, que prepara a aplicação para rodar atrás do balanceador. A migração terminou em 2021-06-04, uma sexta-feira, segundo a mensagem de 2021-06-07. `Needs Input`: falta saber quando a decisão foi tomada.

## Evidências

- Commits `69b2887` (configuração para o load balancer), `cad4e26` (remove o deploy da VPS) e `d93c79b` (scheduler em contêiner próprio, no lugar do cron).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml` e, já removidos do HEAD, `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`.
- Rastros: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-02-12, 2020-05-06, 2021-06-07 e 2021-08-10; [docs/ARQUITETURA.md](../ARQUITETURA.md), "Infraestrutura"; [postmortem de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md), "Contexto da infraestrutura"; [e-mail da DPO, 2022-05-03](../../contexto/emails/2022-05-03-dpo-criptografia.md).
