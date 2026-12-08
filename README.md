# grafana-dashboard-genai-otel-tempo
Dashboard do Grafana para acompanhamento de consumo de tokens (input, output) utilizando OpenTelemetry GenAI Semantic Conventions e métricas associadas a spans em traces do Grafana Tempo.

Referências:
- Apache APISIX - The open-source API Gateway & AI Gateway: https://apisix.apache.org/
- OpenTelemetry GenAI Semantic Conventions: https://github.com/open-telemetry/semantic-conventions-genai
- Demo que serviu de base para a implementação deste dashboard: https://github.com/renatogroffe/apisix-ai-gateway-foundry-google-otel_alloy-grafanacloud-dockercompose

Exemplo de métricas coletadas com este dashboard:

![Dashboard com métricas coletadas](img/genai-tokens-otel-tempo-01.png)
