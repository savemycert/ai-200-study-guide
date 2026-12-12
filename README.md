# AI-200 Study Guide: Microsoft Certified: Azure AI Cloud Developer Associate

A free, open study guide for the **Microsoft Certified: Azure AI Cloud Developer Associate (AI-200)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full free lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide), where you can read every lesson free, [practice with explained questions](https://www.savemycert.com/practice/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide) and [take timed mock exams](https://www.savemycert.com/mocks/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Develop containerized solutions on Azure](#domain-1-develop-containerized-solutions-on-azure)
  - [Domain 2: Develop AI solutions by using Azure data management services](#domain-2-develop-ai-solutions-by-using-azure-data-management-services)
  - [Domain 3: Connect to and consume Azure services](#domain-3-connect-to-and-consume-azure-services)
  - [Domain 4: Secure, monitor, and troubleshoot Azure solutions](#domain-4-secure-monitor-and-troubleshoot-azure-solutions)
- [How to study for AI-200](#how-to-study-for-ai-200)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | AI-200 |
| Level | Associate |
| Questions | 40–60 |
| Time limit | 120 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $165 (US; varies by country) |
| Valid for | 1 year (free renewal) |

Exam details change. Always confirm them in the official [Microsoft AI-200 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200) from Microsoft Learn.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Develop containerized solutions on Azure](#domain-1-develop-containerized-solutions-on-azure) | 24% | 2 |
| 2 | [Develop AI solutions by using Azure data management services](#domain-2-develop-ai-solutions-by-using-azure-data-management-services) | 28% | 4 |
| 3 | [Connect to and consume Azure services](#domain-3-connect-to-and-consume-azure-services) | 24% | 2 |
| 4 | [Secure, monitor, and troubleshoot Azure solutions](#domain-4-secure-monitor-and-troubleshoot-azure-solutions) | 24% | 2 |

That is 4 domains and 10 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the complete, free lesson.

### Domain 1: Develop containerized solutions on Azure

**Weight: 24%.** Building and storing images with Azure Container Registry and ACR Tasks, hosting containers on App Service, and running orchestrated workloads on Azure Container Apps (revisions, KEDA scaling) and AKS (manifests, logs, connectivity). Official weighting 20–25%.

- [ ] **Implement container application hosting**
  <br>Build, store, version, and manage container images by using Azure Container Registry; Build and run images by using Azure Container Registry Tasks; Deploy containers to Azure App Service, including configuring App Service to supply environment variables and secrets.
  - 📖 Lesson: [AI-200 Container Hosting: Azure Container Registry, ACR Tasks and App Service Containers](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-container-registry-app-service-containers/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: Geo-replication, private endpoints, IP/VNet rules, the retention policy and dedicated data endpoints are Premium-only; tokens work in every tier, and artifact cache rules in Standard and Premium.
  - Must know: Deploy unique tags or digests; stable tags move with every push. write-enabled false makes a tag immutable and undeletable, delete-enabled false only blocks deletion, and az lock never protects images.
- [ ] **Implement container-orchestrated solutions**
  <br>Deploy applications to Azure Container Apps, including environment configuration and revision management; Implement event-driven scaling by using Kubernetes Event-driven Autoscaling (KEDA) in Container Apps; Deploy and manage applications to Azure Kubernetes Service (AKS) by using manifest files; Monitor and troubleshoot solutions on AKS and Container Apps by inspecting logs, events, and end-to-end connectivity.
  - 📖 Lesson: [AI-200 Container Apps and AKS: Revisions, KEDA Scaling, Manifests and Troubleshooting](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-container-apps-aks-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: Apps in one Container Apps environment share the VNet, the log destination and Dapr; isolate test and production in separate environments. A custom VNet and internal accessibility are set only when the environment is created.
  - Must know: Internal ingress means callable only from the same environment; in an internal environment, external ingress means callable from the VNet and peered networks but never the internet. Disable ingress for queue workers.

### Domain 2: Develop AI solutions by using Azure data management services

**Weight: 28%.** The data layer of AI apps: Azure Cosmos DB for NoSQL (SDK queries, RUs, indexing, consistency, vector search, change feed), Azure Database for PostgreSQL (schemas, pgvector indexing, compute sizing, RAG with metadata filters, connections) and Azure Managed Redis (caching and vector indexing). Official weighting 25–30%.

- [ ] **Develop AI solutions by using Azure Cosmos DB for NoSQL**
  <br>Connect to Azure Cosmos DB for NoSQL by using the SDK and run queries; Optimize query performance and Request Units (RUs) consumption by using indexing policies and consistency levels; Store and retrieve embeddings and execute vector similarity search for semantic retrieval; Implement a change feed processor to detect and handle new or updated items.
  - 📖 Lesson: [AI-200 Azure Cosmos DB for NoSQL: SDK Queries, RUs, Vector Search and Change Feed](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-cosmos-db-nosql-vector-search-change-feed/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: Keyless access = DefaultAzureCredential + a Cosmos DB data-plane role (Built-in Data Reader or Data Contributor); Azure RBAC roles like Contributor manage the account but don't authorise item reads or writes.
  - Must know: A point read with id and partition key is the cheapest lookup (about 1 RU per 1 KB); queries should be parameterized and scoped with partition_key.
- [ ] **PostgreSQL connections, schemas and data types**
  <br>Skills outline section (AI-200, study guide dated April 15, 2026), Develop AI solutions by using Azure Database for PostgreSQL (first part). Connect and query Azure Database for PostgreSQL by using SDKs; Model schemas and implement indexing strategies, including designing tables and choosing appropriate data types; Implement connection optimization to improve throughput and minimize latency.
  - 📖 Lesson: [AI-200 Azure Database for PostgreSQL: Entra Connections, Schema Design, Data Types and Connection Pooling](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-postgresql-connections-schema-data-types/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: Entra sign-in: token for https://ossrdbms-aad.database.windows.net/.default as the password, user name = the identity's name, role created with pgaadauth_create_principal in the postgres database.
  - Must know: Tokens are checked only at sign-in, so pools must fetch a fresh token for every new connection (callable kwargs in psycopg_pool 3.3+).
- [ ] **PostgreSQL pgvector indexing, compute and vector search**
  <br>Skills outline section (AI-200, study guide dated April 15, 2026), Develop AI solutions by using Azure Database for PostgreSQL (second part). Implement indexing strategies, including optimizing query latency and reducing pgvector compute overhead; Configure compute, memory, and storage resources to support vector workloads; Run vector similarity search, including storing embeddings, semantic retrieval, and implementing retrieval-augmented generation (RAG) patterns by using metadata filter.
  - 📖 Lesson: [AI-200 Azure Database for PostgreSQL pgvector: HNSW, IVFFlat and DiskANN Indexes, Compute Sizing and RAG Vector Search](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-postgresql-pgvector-indexing-vector-search/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: HNSW: best speed-recall, slower and heavier build, no training (fine on an empty table). IVFFlat: fast, light build, trained on existing rows; DiskANN (pg_diskann) for billion-scale search on flexible server.
  - Must know: IVFFlat lists = rows/1000 up to 1M rows, sqrt(rows) beyond; rebuild after large growth. ANALYZE does not retrain centroids.
- [ ] **Integrate Azure Managed Redis in AI solutions**
  <br>Implement Azure Managed Redis data operations, including caching, expiration, and invalidation; Implement vector indexing to enable similarity search.
  - 📖 Lesson: [AI-200 Azure Managed Redis: Caching, Expiration, Invalidation and Vector Search](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-managed-redis-caching-vector-search/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: With Redis 7.4 (the default), modules, including RediSearch for vector search, are chosen only when an instance is created; RediSearch needs the Enterprise or Non-clustered policy and isn't available on Flash Optimized.
  - Must know: Cache-aside: read Redis, on a miss load from the database and SET with a TTL in the same call. Writers stay unchanged; write-through needs every writer to change.

### Domain 3: Connect to and consume Azure services

**Weight: 24%.** Messaging and serverless: Azure Service Bus queues, topics, subscriptions and dead-lettering, Azure Event Grid filters, custom events and retries, and Azure Functions triggers, bindings, configuration and deployment. Official weighting 20–25%.

- [ ] **Develop event- and message-based AI solutions**
  <br>Queue and process back-end operations by using Azure Service Bus, including dead-letter queue handling, messages, topics, and subscriptions; Implement event-driven workflows by using Azure Event Grid, including filters, custom events, and retries.
  - 📖 Lesson: [AI-200 Service Bus and Event Grid: Messaging and Event-Driven AI Solutions](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-service-bus-event-grid-messaging/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: Service Bus stores work until a consumer settles it (days if needed); Event Grid pushes notifications and stops retrying after at most 24 hours. A Service Bus queue can be an Event Grid handler to get both.
  - Must know: A queue gives each message to one receiver; a topic gives every subscription its own copy. Instances of one service share a queue or subscription; different services get their own subscriptions.
- [ ] **Develop and implement Azure Functions**
  <br>Build serverless APIs, including implementing triggers and bindings; Configure and deploy function apps.
  - 📖 Lesson: [AI-200 Azure Functions: Triggers, Bindings, Configuration and Deployment](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-functions-triggers-bindings-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: Python v2 apps have one func.FunctionApp in function_app.py; split code with func.Blueprint and app.register_functions. A failed top-level import leaves the app with no functions.
  - Must know: Routes are relative to routePrefix (api by default, set in host.json); read path values from req.route_params; with an empty prefix, routes whose first segment is admin or runtime collide with the host's reserved paths.

### Domain 4: Secure, monitor, and troubleshoot Azure solutions

**Weight: 24%.** Securing secrets with Azure Key Vault (rotation, retrieval) and configuration with Azure App Configuration, tracing distributed systems with OpenTelemetry SDKs, and analysing logs and metrics with KQL. Official weighting 20–25%.

- [ ] **Implement secure Azure solutions**
  <br>Secure secrets by using Azure Key Vault, including rotation and retrieval; Store and retrieve app configuration information by using Azure App Configuration.
  - 📖 Lesson: [AI-200 Azure Key Vault and App Configuration: Secret Retrieval, Rotation and Dynamic Settings](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-key-vault-app-configuration-secrets/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: get_secret(name) returns the latest version; pass version= only to pin. Property listings never include values.
  - Must know: On an RBAC vault, Secrets User reads, Secrets Officer writes and rotates, Crypto Officer manages keys; Key Vault Contributor has no data access and access policies are ignored.
- [ ] **Monitor and troubleshoot Azure solutions**
  <br>Trace distributed systems by using OpenTelemetry SDKs; Write KQL queries to analyze logs and metrics.
  - 📖 Lesson: [AI-200 OpenTelemetry Tracing and KQL: Monitor and Troubleshoot Azure Solutions](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-opentelemetry-tracing-kql-monitoring/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
  - Must know: use_microsoft_opentelemetry(enable_azure_monitor=True) plus the APPLICATIONINSIGHTS_CONNECTION_STRING environment variable is the production setup; never initialize two distros or re-instrument a bundled library.
  - Must know: With local authentication disabled, telemetry needs azure_monitor_exporter_credential and the Monitoring Metrics Publisher role on the Application Insights resource itself.

## How to study for AI-200

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. Every lesson is free on the [AI-200 revision notes](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide).
2. **Practice straight after reading.** Answer [AI-200 practice questions](https://www.savemycert.com/practice/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [AI-200 mock exam](https://www.savemycert.com/mocks/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)** under the real time limit. Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [AI-200 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked AI-200 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Microsoft AI-200 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200): the official source (Microsoft Learn)
- [AI-200 certification overview](https://www.savemycert.com/certifications/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)
- [AI-200 revision notes](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide): every lesson, free to read
- [AI-200 practice questions](https://www.savemycert.com/practice/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide): with an explanation on every option
- [AI-200 mock exams](https://www.savemycert.com/mocks/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide): full-length and timed
- [AI-200 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft Learn. Microsoft Certified: Azure AI Cloud Developer Associate and AI-200 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
