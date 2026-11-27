<p align="right"><img src="https://img.shields.io/badge/English-2F81F7?style=for-the-badge" alt="English (active)"> <a href="https://github.com/AiltonGonzales/AiltonGonzales/blob/main/README.pt-BR.md"><img src="https://img.shields.io/badge/Portugu%C3%AAs-30363D?style=for-the-badge" alt="Português"></a></p>

## Ailton Gonzales Jr.

**Senior Backend Engineer** · distributed systems · event-driven architecture · Brazil (UTC-3), remote

I build backend systems that have to stay correct under pressure: concurrency, idempotency, failure handling and observability. For the last five years that meant a high-volume multi-seller marketplace in Node.js and TypeScript at Mkplace, where I led the migration of asynchronous messaging from AWS SQS/SNS/EventBridge to Kafka and Kubernetes. Before that: ERP implementation, .NET development and independent consulting since 2012.

Most of my work lives in private company repositories, so here is how I approach the problems instead.

### Selected problems

- **The race for the last item.** Inventory holds without overselling: an atomic reservation where the first request wins, a hold that follows the shopper from session to account at login, and asynchronous expiry that checks for a closed purchase before returning stock.
- **The message that must not be lost.** A messaging migration planned from production metrics before any code (it surfaced consumers nobody had mapped), then cut over flow by flow behind characterization tests and a producer-side dual-write gate.
- **The partner that never answers.** Integrations that time out or deliver twice: message IDs for deduplication, retries for transient failures, dead-letter queues for structural ones, idempotency from the database up.

### Stack

<sub>Ordered by how often each one shows up across the 70+ repositories I've worked on.</sub>

- **Languages:** TypeScript · JavaScript · Python · C# · Kotlin · SQL · Shell · PowerShell · HCL · Go · Java · Rust
- **Telemetry:** structured logging (Winston, Pino) · OpenTelemetry · Prometheus · BetterStack · Datadog · AWS CloudWatch · AWS X-Ray · Sentry · Grafana
- **Security:** JWT · schema validation (Zod, Joi, AJV) · secrets management (AWS SSM, Secrets Manager, Infisical, External Secrets) · OAuth 2.0 client credentials · Keycloak · AES encryption · HMAC signing · bcrypt · rate limiting · cert-manager · AWS KMS
- **Infrastructure:** GitHub Actions · Docker · Kubernetes (AWS EKS, Oracle OKE) · AWS Lambda with Serverless Framework · AWS API Gateway · AWS ECR · NGINX Ingress · AWS S3 · Kustomize · KEDA · Cloudflare · Argo CD · Terraform · Helm
- **Synchronous communication:** REST with Fastify, Express and ASP.NET · OpenAPI · HTTP integrations with external partners · webhooks · WebSocket · gRPC · MCP servers
- **Asynchronous communication:** Kafka · AWS SQS · AWS SNS · AWS EventBridge · transactional outbox and CDC · MongoDB change streams · Kubernetes CronJobs · RabbitMQ (Amazon MQ) · BullMQ
- **Data & access:** MongoDB · PostgreSQL · Typesense · Elasticsearch · SQLite · MySQL · Firebird · versioned migrations · Mongoose and the MongoDB driver · Prisma · node-postgres · Drizzle · Entity Framework · pgx
- **Caching:** Redis · HTTP and CDN caching · in-memory LRU
- **AI:** Anthropic Claude API · embeddings and RAG · Claude Agent SDK · OpenAI · Ollama · Whisper
- **Mobile & desktop:** Android (Kotlin, Jetpack Compose) · Bluetooth thermal printing (ESC/POS) · Tauri

### Now · November 2026

- Going deeper into applied AI: LLM APIs and tool use, RAG with pgvector, evals, MCP servers.
- Postgraduate program in Big Data and LLMs (Alura).
- Open to remote backend and AI engineering roles.

<a href="https://www.linkedin.com/in/gonzales-ailton/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkxMyAxLjYzNy0xLjg3IDMuMzctMS44NyAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4zMDZ6TTUuMzM3IDcuNDMzYTIuMDY0IDIuMDY0IDAgMSAxIDAtNC4xMjggMi4wNjQgMi4wNjQgMCAwIDEgMCA0LjEyOHptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B" alt="LinkedIn"></a>
