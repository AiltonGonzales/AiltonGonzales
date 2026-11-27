<p align="right"><a href="https://github.com/AiltonGonzales"><img src="https://img.shields.io/badge/English-30363D?style=for-the-badge" alt="English"></a> <img src="https://img.shields.io/badge/Portugu%C3%AAs-2F81F7?style=for-the-badge" alt="Português (ativo)"></p>

## Ailton Gonzales Jr.

**Engenheiro de Software Backend Sênior** · sistemas distribuídos · arquitetura orientada a eventos · Brasil (UTC-3), remoto

Construo sistemas backend que precisam continuar corretos sob pressão: concorrência, idempotência, tratamento de falhas e observabilidade. Nos últimos cinco anos, isso significou um marketplace multi-seller de alto volume em Node.js e TypeScript na Mkplace, onde liderei a migração da mensageria assíncrona de AWS SQS/SNS/EventBridge para Kafka e Kubernetes. Antes disso: implantação de ERP, desenvolvimento .NET e consultoria independente desde 2012.

A maior parte do meu trabalho está em repositórios privados de empresas, então mostro aqui como abordo os problemas.

### Problemas selecionados

- **A corrida pelo último item.** Reserva de estoque sem overselling: reserva atômica em que a primeira requisição leva, reserva que acompanha o cliente da sessão para a conta no login e expiração assíncrona que confere se a compra foi fechada antes de devolver o estoque.
- **A mensagem que não pode se perder.** Migração de mensageria planejada a partir de métricas de produção antes de qualquer código (revelou consumidores que ninguém tinha mapeado), com virada fluxo a fluxo protegida por testes de caracterização e um gate de escrita dupla no produtor.
- **O parceiro que nunca responde.** Integrações que estouram o tempo ou entregam em dobro: IDs de mensagem para deduplicação, retry para falhas transitórias, dead-letter queues para falhas estruturais e idempotência do banco ao consumidor.

### Stack

<sub>Em ordem de presença nos mais de 70 repositórios em que atuei.</sub>

- **Linguagens:** TypeScript · JavaScript · Python · C# · Kotlin · SQL · Shell · PowerShell · HCL · Go · Java · Rust
- **Telemetria:** logs estruturados (Winston, Pino) · OpenTelemetry · Prometheus · BetterStack · Datadog · AWS CloudWatch · AWS X-Ray · Sentry · Grafana
- **Segurança:** JWT · validação de schema (Zod, Joi, AJV) · gestão de segredos (AWS SSM, Secrets Manager, Infisical, External Secrets) · OAuth 2.0 client credentials · Keycloak · criptografia AES · assinatura HMAC · bcrypt · rate limiting · cert-manager · AWS KMS
- **Infraestrutura:** GitHub Actions · Docker · Kubernetes (AWS EKS, Oracle OKE) · AWS Lambda com Serverless Framework · AWS API Gateway · AWS ECR · NGINX Ingress · AWS S3 · Kustomize · KEDA · Cloudflare · Argo CD · Terraform · Helm
- **Comunicação síncrona:** REST com Fastify, Express e ASP.NET · OpenAPI · integrações HTTP com parceiros externos · webhooks · WebSocket · gRPC · servidores MCP
- **Comunicação assíncrona:** Kafka · AWS SQS · AWS SNS · AWS EventBridge · outbox transacional e CDC · change streams do MongoDB · CronJobs do Kubernetes · RabbitMQ (Amazon MQ) · BullMQ
- **Dados e acesso:** MongoDB · PostgreSQL · Typesense · Elasticsearch · SQLite · MySQL · Firebird · migrations versionadas · Mongoose e driver do MongoDB · Prisma · node-postgres · Drizzle · Entity Framework · pgx
- **Cache:** Redis · cache HTTP e CDN · LRU em memória
- **IA:** API do Claude (Anthropic) · embeddings e RAG · Claude Agent SDK · OpenAI · Ollama · Whisper
- **Mobile e desktop:** Android (Kotlin, Jetpack Compose) · impressão térmica via Bluetooth (ESC/POS) · Tauri

### Agora · novembro de 2026

- Aprofundando em IA aplicada: APIs de LLM e tool use, RAG com pgvector, evals, servidores MCP.
- Pós-graduação em Big Data e LLMs (Alura).
- Aberto a vagas remotas de backend e engenharia de IA.

<a href="https://www.linkedin.com/in/gonzales-ailton/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkxMyAxLjYzNy0xLjg3IDMuMzctMS44NyAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4zMDZ6TTUuMzM3IDcuNDMzYTIuMDY0IDIuMDY0IDAgMSAxIDAtNC4xMjggMi4wNjQgMi4wNjQgMCAwIDEgMCA0LjEyOHptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B" alt="LinkedIn"></a>
