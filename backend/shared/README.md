# shared

Library lintas service. Hindari dependensi ke service lain dari sini (hanya util/infra).

- config/ — loader env/yaml, validasi config
- logger/ — structured logger (slog/zap)
- middleware/ — interceptor auth, request-id, recovery, rate limit
- grpc/ — helper server/client, dial dengan retry/keepalive
- messaging/ — publisher & consumer RabbitMQ, event envelope
- errors/ — domain error -> gRPC status code
- observability/ — OpenTelemetry tracing, metrics, health check
