# Observability Stack • laboratório local

Um exercício para acompanhar uma interrupção do Grafana diretamente no Prometheus. Use Docker Compose v2. As portas publicadas ficam restritas ao computador local.

```mermaid
flowchart TD
    A[Grafana Explore] -->|PromQL| B[Prometheus]
    B -->|Coleta a cada 5 segundos| C[Grafana /metrics]
```

Em Bash, na pasta do projeto, execute

```bash
export GRAFANA_PASSWORD="$(openssl rand -hex 20)"
docker compose config --quiet && docker compose up -d

```

Acesse http://localhost:3000 com o usuário admin e o valor local de GRAFANA_PASSWORD. Mantenha a senha fora de logs e capturas de tela. Em Explore, consulte a expressão abaixo. O resultado esperado é 1.

```promql
up{job="grafana"}
```

Abra http://localhost:9090 e repita a consulta no Prometheus. Execute `docker compose stop grafana`, aguarde 15 segundos e repita no Prometheus. O valor esperado é 0. Execute `docker compose start grafana` e confira o retorno para 1 após a inicialização. Isso testa a coleta do endpoint de métricas. Uma coleta bem-sucedida não comprova a saúde de todas as funções do serviço.

Finalize com `docker compose down` e `unset GRAFANA_PASSWORD`. O laboratório é temporário. Próximas etapas incluem dashboards, Loki, Alloy e alertas.


## Teste de integração

O [workflow de recuperação](.github/workflows/recovery.yml) sobe a pilha em um runner temporário, consulta a API do Prometheus a cada dois segundos e só avança quando há exatamente uma série com o valor esperado. Se a coleta desaparecer por completo, o teste falha ao esgotar as tentativas. Isso evita confundir ausência de dados com zero.

| Etapa | Condição para avançar |
| --- | --- |
| Iniciar os serviços | up = 1 |
| Parar apenas o Grafana | up = 0 |
| Iniciar o Grafana | up = 1 e resposta de /api/health com banco em estado ok |

A [execução de 29/12/2026](https://github.com/YanSP1/observability-stack/actions/runs/52523236987) registrou os três valores esperados. A limpeza remove os volumes apenas no runner descartável. Em ambiente local use um projeto Compose dedicado.

[Leia a análise das medições](https://yansp1.github.io/#grafana) · [English overview](#english)

## English

Run the Compose commands above in a dedicated lab. Use the Prometheus expression to observe a successful scrape, stop Grafana, then restart it. The integration test checks the 1 → 0 → 1 sequence and the Grafana health endpoint. A successful scrape does not verify sign-in or dashboard rendering.
