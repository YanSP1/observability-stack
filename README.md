# Observability Stack • laboratório local

Primeira etapa para investigar a indisponibilidade de um serviço com métricas. Use Docker Compose v2. As portas publicadas ficam restritas ao computador local.

```mermaid
flowchart TD
    A[Grafana Explore] -->|PromQL| B[Prometheus]
    B -->|Coleta a cada 5 segundos| C[Grafana /metrics]
```

Em Bash, na pasta do projeto, execute

```bash
export GRAFANA_PASSWORD="$(openssl rand -hex 20)"
docker compose config --quiet && docker compose up -d
printf '%s\n' "$GRAFANA_PASSWORD"
```

Acesse http://localhost:3000 com usuário admin e a senha local exibida. Em Explore, consulte a expressão abaixo. O resultado esperado é 1.

```promql
up{job="grafana"}
```

Abra http://localhost:9090 e repita a consulta no Prometheus. Execute `docker compose stop grafana`, aguarde 15 segundos e repita no Prometheus. O valor esperado é 0. Execute `docker compose start grafana` e confira o retorno para 1 após a inicialização. Isso testa a coleta do endpoint de métricas. Uma coleta bem-sucedida não comprova a saúde de todas as funções do serviço.

Finalize com `docker compose down` e `unset GRAFANA_PASSWORD`. O laboratório é temporário. Próximas etapas incluem dashboards, Loki, Alloy e alertas.
