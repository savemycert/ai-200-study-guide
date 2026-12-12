# AI-200 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Azure AI Cloud Developer Associate (AI-200)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AI-200 practice questions](https://www.savemycert.com/practice/azure-ai-cloud-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide) on SaveMyCert.

## Question 1

*Develop containerized solutions on Azure*

**A company runs container workloads in West Europe and East US. Both clusters must pull images from a nearby copy, and the deployment manifests must keep using one registry login server name. The images are pushed once by a single pipeline. What should the developer set up?** Choose one.

- **a.** A Standard registry with a replica in each of the two regions
- **b.** A Premium registry in one region with a private endpoint in each region
- **c.** A Premium registry with a replica in each of the two regions
- **d.** A Standard registry in each region, kept in sync with az acr import

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Standard registries don't support geo-replication; replicas can be added only to a Premium registry.
- **b** ❌ Private endpoints control network access, not data location; every pull would still cross regions to the one registry.
- **c** ✅ Geo-replication keeps one registry, one login server and one push, and serves pulls from the closest replica. It is a Premium-only feature.
- **d** ❌ Two registries would work for nearby pulls, but each has its own login server, so the manifests would need different names per region.

**The concept.** Geo-replication turns one Premium registry into a multi-region registry with a single login server.

**Why this is correct.** The two deciding requirements are a nearby copy for each region and one login server name. Geo-replication satisfies both: the pipeline pushes once, Azure replicates the content, and DNS routes each pull to the closest replica. Separate registries also give nearby copies but break the single-name requirement, and Standard registries cannot hold replicas at all.

**How to reason it out**

1. Identify the need: regional copies of the same images.
2. Note the constraint: one login server and one push.
3. Recall that geo-replication provides both and requires the Premium tier.

> **Exam tip:** One login server, many regions: Premium tier with geo-replication.

</details>

📖 Learn this topic: [AI-200 Container Hosting: Azure Container Registry, ACR Tasks and App Service Containers](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-container-registry-app-service-containers/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 2

*Develop containerized solutions on Azure*

**A Standard-tier Azure container registry is reachable from the internet. Security now requires that the registry accept traffic only from workloads in a virtual network named vnet-apps, and that pulls from that network use private IP addresses. What should the developer do? (Select TWO.)** Choose 2.

- **a.** Disable the admin user and assign AcrPull to the workload identities
- **b.** Add IP access rules for the private address range of vnet-apps on the registry
- **c.** Change the registry's pricing tier to Premium
- **d.** Add a private endpoint in vnet-apps and disable public network access
- **e.** Add a virtual network rule for vnet-apps on the Standard registry

<details>
<summary>Show answer and explanation</summary>

**Answer: c, d**

- **a** ❌ This tightens authentication but leaves the public endpoint open, so it doesn't meet the network requirement.
- **b** ❌ IP access rules are also Premium-only, and they filter public traffic rather than providing a private address.
- **c** ✅ Private endpoints and network rules are Premium features, so the tier must change first. Changing tier causes no downtime.
- **d** ✅ A private endpoint gives the registry a private IP in vnet-apps; disabling public access then blocks every other source.
- **e** ❌ Virtual network rules aren't available on Standard, and service endpoints don't give the registry a private IP address.

**The concept.** Network isolation of a registry (private endpoints, IP rules, VNet rules) is a Premium-tier capability.

**Why this is correct.** Private connectivity requires a private endpoint, and private endpoints exist only on Premium registries. So the developer upgrades the tier, then adds the private endpoint (with private DNS for privatelink.azurecr.io) and turns off public network access. Rules added to a Standard registry fail because the tier doesn't offer them, and authentication changes don't restrict the network path.

**How to reason it out**

1. Separate the network requirement from the identity requirement.
2. Recall which ACR features are Premium-only: private endpoints, IP and VNet rules, geo-replication.
3. Upgrade the tier, then add the private endpoint and disable public access.

> **Exam tip:** Private IP pulls from a VNet: Premium tier plus a private endpoint, with public access disabled.

</details>

📖 Learn this topic: [AI-200 Container Hosting: Azure Container Registry, ACR Tasks and App Service Containers](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-container-registry-app-service-containers/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 3

*Develop containerized solutions on Azure*

**A team deploys its API by referencing myapp:latest. After a scale-out, new instances started running a build that was pushed an hour earlier and never tested, while older instances kept the tested build. The team wants every instance to run exactly the build that passed testing and keep releasing several times a day. What should the team change?** Choose one.

- **a.** Tag every build with a unique tag, such as the build ID, and deploy that tag
- **b.** Keep deploying latest and lock it with write-enabled set to false after each build
- **c.** Add a geo-replica so that every instance pulls each build from the same replica
- **d.** Deploy a stable version tag, such as myapp:1.4, that each minor build updates

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A unique tag is written once and never reassigned, so any instance that pulls it later gets the same tested image.
- **b** ❌ Locking latest would stop the next release from being pushed under that tag, and unlocking it reopens the drift.
- **c** ❌ Replication changes where the image is pulled from, not which build a moving tag points to.
- **d** ❌ Stable tags are meant to move with patches, so instances that pull at different times can still get different builds.

**The concept.** Stable tags move to new builds; unique tags identify one build forever.

**Why this is correct.** The symptom comes from a stable tag: latest was reassigned to a newer push, so instances that pulled after the push got the untested build. Deploying a unique tag per build (build ID, commit SHA or date stamp) makes every pull deterministic while new releases simply get new tags. Locking latest blocks releases, and a version tag such as 1.4 is still a stable tag that is expected to be reassigned.

**How to reason it out**

1. Recognise the drift: instances pulling the same tag at different times got different images.
2. Ask whether the tag can be reassigned; latest and 1.4 both can.
3. Deploy a tag that is written once per build.

> **Exam tip:** Deploy unique tags; keep stable tags for base images and humans.

</details>

📖 Learn this topic: [AI-200 Container Hosting: Azure Container Registry, ACR Tasks and App Service Containers](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-container-registry-app-service-containers/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 4

*Develop containerized solutions on Azure*

**A team runs its test and production container apps in one Azure Container Apps environment. A security review requires that test apps can no longer call production apps through Dapr service invocation and that production logs go to a Log Analytics workspace the test team cannot query. What should you do?** Choose one.

- **a.** Run the test apps on a separate Dedicated workload profile
- **b.** Move the test apps into a separate resource group in the environment
- **c.** Move the test apps into a second Container Apps environment
- **d.** Put the test apps in multiple revision mode with their own labels

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A workload profile separates compute only; apps on it still share the environment's Dapr configuration and log destination.
- **b** ❌ The environment, not the resource group, decides shared networking, Dapr and logging, so the apps stay connected.
- **c** ✅ Dapr service invocation and the log destination are both environment-level, so a separate environment separates both.
- **d** ❌ Revision mode and labels control traffic between revisions of one app; they don't isolate apps or logs.

**The concept.** A Container Apps environment is the boundary for networking, Dapr and logging.

**Why this is correct.** Apps in one environment share the same virtual network, the same Dapr configuration and the same log destination (appLogsConfiguration is set on the environment). Microsoft recommends separate environments when apps must not communicate through Dapr service invocation or must be isolated by team or stage, such as test vs production. A Dedicated workload profile only changes which compute the app runs on, and revision settings or resource groups don't touch the shared environment settings.

**How to reason it out**

1. List what must be separated: Dapr calls and the log workspace.
2. Recall which resource owns those settings: the environment.
3. Rule out options that only change compute, revisions or grouping.
4. Choose a second environment for the test apps.

> **Exam tip:** Separate environments when apps must not share Dapr, logs or the network; workload profiles only split compute.

</details>

📖 Learn this topic: [AI-200 Container Apps and AKS: Revisions, KEDA Scaling, Manifests and Troubleshooting](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-container-apps-aks-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 5

*Develop containerized solutions on Azure*

**An auditor requires that a production release can be redeployed months later and run exactly the same image bytes that were approved. The pipeline pushes to an Azure container registry, and other teams can push new images to the same repository. Which image references meet the requirement? (Select TWO.)** Choose 2.

- **a.** A stable version tag, such as orders:2.1, kept in a geo-replicated registry
- **b.** A stable version tag protected with delete-enabled set to false
- **c.** A manifest digest reference, such as orders@sha256:<digest>
- **d.** A unique per-build tag that is locked with write-enabled set to false
- **e.** The latest tag with the registry admin user disabled

<details>
<summary>Show answer and explanation</summary>

**Answer: c, d**

- **a** ❌ Replication doesn't stop the 2.1 tag from being moved to a newer push by any team with write access.
- **b** ❌ Delete protection still allows the tag to be overwritten with a new image, so the reference can drift.
- **c** ✅ A digest is computed from the image content, so it can only ever resolve to those exact bytes.
- **d** ✅ The tag is never reused by the pipeline, and the lock stops anyone overwriting or deleting it, so it keeps pointing at the approved image.
- **e** ❌ Disabling the admin user changes how clients authenticate; anyone with push rights can still move latest.

**The concept.** Reproducible deployments need a reference that can't move: a digest, or a unique tag that is locked.

**Why this is correct.** A digest is content-addressed and can't point at anything else. A unique tag is only safe when nobody can rewrite it, which is what write-enabled false guarantees. The tempting near-twin is delete-enabled false: it blocks deletion but still lets a push overwrite the tag. Replication and authentication settings don't affect what a tag points to.

**How to reason it out**

1. Ask what could make the reference resolve to different bytes later.
2. Digests can't change; tags can unless writes are locked.
3. Distinguish write-enabled false (no overwrite or delete) from delete-enabled false (no delete only).

> **Exam tip:** Immutable reference = digest, or a unique tag with write-enabled false.

</details>

📖 Learn this topic: [AI-200 Container Hosting: Azure Container Registry, ACR Tasks and App Service Containers](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-container-registry-app-service-containers/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 6

*Develop containerized solutions on Azure*

**A Container Apps environment was created with default networking. Its apps must now reach an Azure Database for PostgreSQL flexible server through a private endpoint in VNet-Prod, and the apps must accept requests only from inside VNet-Prod. You must use supported configuration. What should you do?** Choose one.

- **a.** Set each app's ingress to internal in the existing environment
- **b.** Update the existing environment to use a delegated subnet in VNet-Prod
- **c.** Create an internal environment on a delegated subnet in VNet-Prod and redeploy
- **d.** Create an external environment on a delegated subnet in VNet-Prod and redeploy

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Internal ingress limits callers to the environment, but the default-network environment still can't reach the private endpoint in VNet-Prod.
- **b** ❌ The virtual network is fixed when the environment is created; you can't attach an existing environment to a new subnet.
- **c** ✅ A custom VNet must be chosen at creation, and the internal accessibility level keeps ingress inside the network.
- **d** ❌ This reaches the private endpoint, but an external environment exposes ingress publicly, which breaks the inbound requirement.

**The concept.** Container Apps virtual network integration and accessibility level are set when the environment is created.

**Why this is correct.** Reaching resources behind private endpoints needs the environment to run in your own virtual network on a dedicated (for workload profile environments, delegated) subnet, and that subnet is defined as the environment is created. The accessibility level decides inbound exposure: an internal environment has only an internal load balancer, so requests must come from inside the network. The external environment meets the database requirement but not the inbound one, and internal app ingress in the old environment meets neither networking need.

**How to reason it out**

1. Identify two needs: outbound to a private endpoint and inbound only from the VNet.
2. Recall that the custom VNet is chosen at environment creation.
3. Recall that internal vs external is the environment's accessibility level.
4. Pick a new internal environment in VNet-Prod and redeploy the apps.

> **Exam tip:** Private-network access means a new environment on your own subnet; 'internal' decides that ingress stays in the VNet.

</details>

📖 Learn this topic: [AI-200 Container Apps and AKS: Revisions, KEDA Scaling, Manifests and Troubleshooting](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-container-apps-aks-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 7

*Develop AI solutions by using Azure data management services*

**A Python API that runs in Azure Container Apps with a user-assigned managed identity must read and write items in an Azure Cosmos DB for NoSQL container. Security policy forbids account keys and connection strings in the app or its configuration. Which two actions should the developer take? (Select TWO.)** Choose 2.

- **a.** Assign DocumentDB Account Contributor to the identity with an Azure RBAC role assignment
- **b.** Store the account primary key in Azure Key Vault and read it with the managed identity
- **c.** Create the CosmosClient with the endpoint URL and a DefaultAzureCredential object
- **d.** Assign Cosmos DB Built-in Data Reader to the identity with a Cosmos DB SQL role assignment
- **e.** Assign Cosmos DB Built-in Data Contributor to the identity with a Cosmos DB SQL role assignment

<details>
<summary>Show answer and explanation</summary>

**Answer: c, e**

- **a** ❌ This Azure RBAC role manages the account resource (control plane). It does not authorise item reads and writes made with an Entra token.
- **b** ❌ Fetching the key from Key Vault still authenticates with an account key, which the policy forbids.
- **c** ✅ DefaultAzureCredential picks up the managed identity in Azure and requests a Microsoft Entra token, so no key is stored anywhere.
- **d** ❌ The data reader role allows reads and queries only. The API also writes items, so its writes would be rejected.
- **e** ✅ Item reads and writes are data-plane operations. The built-in data contributor role, assigned through the Cosmos DB data-plane role assignment, grants them.

**The concept.** Keyless access to Cosmos DB for NoSQL needs two things: a token credential in the SDK and a data-plane role for the identity.

**Why this is correct.** The SDK authenticates with Microsoft Entra ID when you pass a token credential such as DefaultAzureCredential to CosmosClient. Cosmos DB then authorises each data operation against its own data-plane role assignments, so the identity needs Cosmos DB Built-in Data Contributor to read and write. Azure RBAC roles such as DocumentDB Account Contributor cover management operations only. The Data Reader role would block writes, and reading the key from Key Vault is still key-based authentication.

**How to reason it out**

1. Split the requirement into authentication (how the app gets a token) and authorisation (what the identity may do).
2. Authentication: pass a token credential to CosmosClient instead of a key.
3. Authorisation: item operations are data plane, so use a Cosmos DB data-plane role assignment with write rights.

> **Exam tip:** Entra ID for Cosmos DB data = token credential in the client + a Cosmos DB data-plane role (not an Azure RBAC control-plane role).

</details>

📖 Learn this topic: [AI-200 Azure Cosmos DB for NoSQL: SDK Queries, RUs, Vector Search and Change Feed](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-cosmos-db-nosql-vector-search-change-feed/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 8

*Develop AI solutions by using Azure data management services*

**A developer's Python service connects to Azure Cosmos DB for NoSQL with CosmosClient(url, credential=DefaultAzureCredential()). It works on the developer's laptop. Deployed to Azure Functions with a system-assigned managed identity that holds Contributor on the resource group, every upsert_item call returns 403 Forbidden with a message about missing RBAC permissions. Keys must not be used. What should the developer do?** Choose one.

- **a.** Replace DefaultAzureCredential with ManagedIdentityCredential and pass the client ID
- **b.** Assign the identity the Owner role on the Cosmos DB account through Azure RBAC
- **c.** Re-enable local authentication on the account and pass the primary key from app settings
- **d.** Create a Cosmos DB SQL role assignment that grants the identity Built-in Data Contributor

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Authentication already succeeds, which is why the error is an authorisation 403 rather than a credential failure. Changing the credential class does not add permissions.
- **b** ❌ Owner is a control-plane role. Like Contributor, it does not satisfy the data-plane permission check for item writes made with an Entra token.
- **c** ❌ Key-based access would work, but the requirement rules out keys.
- **d** ✅ The 403 comes from the data-plane authorisation check. A Cosmos DB SQL role assignment of Built-in Data Contributor grants the item write permission.

**The concept.** Contributor or Owner on the resource group or account grants control-plane rights only; Cosmos DB data operations with Entra tokens need a data-plane role assignment.

**Why this is correct.** The developer's own account worked because the developer's own identity holds a Cosmos DB data-plane role assignment, while the function's identity only has Contributor, a control-plane role. Cosmos DB evaluates Entra-authenticated item operations against its own role assignments, created with az cosmosdb sql role assignment create or the equivalent ARM resource. Granting Built-in Data Contributor fixes the 403. A higher Azure RBAC role does not help, the credential class is not the problem, and keys are excluded by the requirement.

**How to reason it out**

1. Read the status code: 403 means the caller authenticated but lacks permission.
2. Note that the only role held is Contributor, an Azure RBAC control-plane role.
3. Add a Cosmos DB data-plane role assignment with write rights for the identity.

> **Exam tip:** 403 on item operations with an Entra token: add a Cosmos DB SQL (data-plane) role assignment, not a bigger Azure RBAC role.

</details>

📖 Learn this topic: [AI-200 Azure Cosmos DB for NoSQL: SDK Queries, RUs, Vector Search and Change Feed](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-cosmos-db-nosql-vector-search-change-feed/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 9

*Develop AI solutions by using Azure data management services*

**A Python API in Azure App Service uses its system-assigned managed identity to connect to an Azure Database for PostgreSQL flexible server that has Microsoft Entra authentication enabled. The access token is passed as the password.
```python
cred = DefaultAzureCredential()
token = cred.get_token(
    # missing argument
).token
```
Which argument completes the call?** Choose one.

- **a.** "https://database.windows.net/.default"
- **b.** "https://ossrdbms-aad.database.windows.net/.default"
- **c.** "https://myserver.postgres.database.azure.com/.default"
- **d.** "https://cognitiveservices.azure.com/.default"

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ This scope is for Azure SQL Database. PostgreSQL rejects a token issued for that audience.
- **b** ✅ This is the resource scope Microsoft Entra ID issues tokens for when the audience is Azure Database for PostgreSQL (and MySQL) flexible server.
- **c** ❌ The token audience is the shared PostgreSQL resource, not the server's own host name, so a token for this scope is not issued or accepted.
- **d** ❌ This scope is for Azure AI services such as Azure OpenAI, not for the PostgreSQL server.

**The concept.** Microsoft Entra sign-in to Azure Database for PostgreSQL uses a token for the oss-rdbms audience, supplied as the password.

**Why this is correct.** PostgreSQL clients such as psycopg only know user name and password, so the app requests an Entra access token and passes it as the password. The token's audience must be the open-source relational database resource, so the scope is https://ossrdbms-aad.database.windows.net/.default. A token for Azure SQL, Azure Resource Manager or Azure AI services has the wrong audience and authentication fails.

**How to reason it out**

1. Identify the target: the PostgreSQL data plane, not Azure management.
2. Recall that PostgreSQL and MySQL flexible server share the ossrdbms-aad resource.
3. Append /.default to request the scope with azure-identity.

> **Exam tip:** Entra token for PostgreSQL: scope https://ossrdbms-aad.database.windows.net/.default, used as the password.

</details>

📖 Learn this topic: [AI-200 Azure Database for PostgreSQL: Entra Connections, Schema Design, Data Types and Connection Pooling](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-postgresql-connections-schema-data-types/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 10

*Develop AI solutions by using Azure data management services*

**A support-search app stores 2 million 1,536-dimension embeddings in Azure Database for PostgreSQL flexible server with the pgvector extension. Every similarity query currently reads the whole table. The team wants the best balance of query speed and recall and accepts an index build that takes longer and uses more memory. Which index should the developer create on the embedding column?** Choose one.

- **a.** A B-tree index on the embedding column with its default options
- **b.** An HNSW index that uses the vector_cosine_ops operator class
- **c.** An IVFFlat index that uses the vector_cosine_ops operator class
- **d.** No index, with max_parallel_workers_per_gather raised instead

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A B-tree on a vector column supports equality and sorting of vectors, not nearest-neighbour ordering by distance, so similarity queries still scan the table.
- **b** ✅ HNSW has the better speed-recall trade-off of the two pgvector index types; its cost is a slower, more memory-hungry build, which the team accepts.
- **c** ❌ IVFFlat builds faster and uses less memory, but its speed-recall trade-off is worse than HNSW, which is what the team is optimising for.
- **d** ❌ More parallel workers can speed up an exact scan, but every query still reads all 2 million vectors; it is not an approximate index.

**The concept.** pgvector offers two approximate index types: IVFFlat (fast, light builds) and HNSW (slower, heavier builds with a better speed-recall trade-off).

**Why this is correct.** Without an index pgvector runs an exact search over every row. HNSW builds a multilayer graph and gives the best query speed for a given recall, at the price of longer build time and more memory. IVFFlat is the choice when build time or memory matters more than query performance. A B-tree cannot serve distance ordering, and parallel workers only make the exact scan faster.

**How to reason it out**

1. Note what the team optimises for: query speed at good recall.
2. Note what it accepts: a slower build with more memory.
3. Match that trade-off to the index type: HNSW.

> **Exam tip:** Best query speed-recall and a heavier build is acceptable: HNSW. Fast, light build matters more: IVFFlat.

</details>

📖 Learn this topic: [AI-200 Azure Database for PostgreSQL pgvector: HNSW, IVFFlat and DiskANN Indexes, Compute Sizing and RAG Vector Search](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-postgresql-pgvector-indexing-vector-search/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 11

*Develop AI solutions by using Azure data management services*

**A Python API builds prompts from product descriptions stored in Azure Database for PostgreSQL. Reads far outnumber writes, and descriptions change a few times a day. The team adds Azure Managed Redis to cut database load, but the separate admin tool that edits descriptions must not change. How should the API read a description?** Choose one.

- **a.** Read from Redis first; on a miss, query PostgreSQL and then store the result in Redis with a TTL
- **b.** Read from Redis alone, and reload the descriptions into Redis from a scheduled job once a night
- **c.** Read from Redis first, and have the admin tool write each saved description to Redis and PostgreSQL
- **d.** Query PostgreSQL first for each request, and then store the result in Redis with a TTL for later

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is cache-aside: the reader fills the cache only when it misses, and the TTL bounds how long an entry can lag behind the database. The admin tool is untouched.
- **b** ❌ Descriptions change several times a day, so a nightly reload serves stale text for hours, and a key missing from the reload is never found.
- **c** ❌ Write-through would keep the cache current, but it changes the admin tool, which the requirement rules out.
- **d** ❌ Every request still hits PostgreSQL, so the database load the team wanted to remove stays exactly the same.

**The concept.** Cache-aside (lazy loading): the application checks the cache, loads from the source of truth on a miss, and writes the value back with an expiry.

**Why this is correct.** In cache-aside the reading code owns the cache. A hit is served from Redis; a miss falls through to PostgreSQL and the result is written to Redis with a TTL so later reads hit. Nothing changes for writers, and the TTL caps staleness. Querying the database first defeats the purpose, a nightly preload is too stale for data that changes during the day, and write-through needs the writer to change.

**How to reason it out**

1. Note the constraints: read-heavy data, changes during the day, and the writer can't change.
2. Cache-aside puts all cache logic in the reader: get, on a miss load and set with a TTL.
3. Reject options that still hit the database every time, serve day-old data, or modify the writer.

> **Exam tip:** Cache-aside = get from Redis, on a miss load from the database and SET with a TTL; writers don't need to know the cache exists.

</details>

📖 Learn this topic: [AI-200 Azure Managed Redis: Caching, Expiration, Invalidation and Vector Search](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-managed-redis-caching-vector-search/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 12

*Connect to and consume Azure services*

**A document-intelligence app accepts uploads in a web API and hands each OCR-and-summarise job to a pool of back-end workers. Each job must be processed by exactly one worker, and jobs must wait safely when the workers are stopped for up to two days of maintenance. What should the API send each job to?** Choose one.

- **a.** An Azure Event Hubs event hub that the worker pool reads from
- **b.** An Azure Event Grid system topic on the API's storage account
- **c.** An Azure Event Grid custom topic that pushes to the workers
- **d.** An Azure Service Bus queue that the worker pool reads from

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Event Hubs is a partitioned telemetry stream; it has no per-message settlement, so it does not hand each job to exactly one worker the way a queue does.
- **b** ❌ A system topic publishes events raised by an Azure service; the API cannot publish its own jobs to it, and push retries still stop after 24 hours.
- **c** ❌ Event Grid retries delivery for at most 24 hours (event TTL up to 1,440 minutes), so jobs would be dropped or dead-lettered during a two-day outage.
- **d** ✅ A queue holds each job durably until a worker takes it, and only one competing consumer receives each message, so two days offline is fine.

**The concept.** Service Bus queues are the durable work-queue choice: messages wait until a consumer pulls them, and each one goes to a single receiver.

**Why this is correct.** The two requirements are single-consumer processing and storage while consumers are offline for days. A Service Bus queue gives competing consumers (each message to one receiver under peek-lock) and keeps messages until their time-to-live expires. Event Grid is a push router whose retry window ends after 24 hours, so a two-day outage loses events, and a system topic only carries events raised by Azure services. Event Hubs streams telemetry to readers that track offsets rather than settling individual jobs.

**How to reason it out**

1. Identify the payload: a job (a command to do work), not a notification that something happened.
2. Check retention: consumers may be offline for two days, which exceeds Event Grid's 24-hour retry window.
3. Check delivery: one worker per job means competing consumers on a queue.

> **Exam tip:** Jobs that must wait for a consumer and go to exactly one worker belong in a Service Bus queue; Event Grid stops retrying after 24 hours.

</details>

📖 Learn this topic: [AI-200 Service Bus and Event Grid: Messaging and Event-Driven AI Solutions](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-service-bus-event-grid-messaging/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 13

*Connect to and consume Azure services*

**When a PDF is uploaded to a Blob Storage container, three independent services (an embedding indexer, a thumbnail generator and an audit logger) must each be notified within seconds. Files arrive through the upload API and through Azure Storage Explorer. The team wants no polling code and the least development effort. What should the team configure?** Choose one.

- **a.** A Service Bus topic with three subscriptions, fed by a function that lists new blobs
- **b.** An Event Grid custom topic that the upload API publishes to, with three subscriptions
- **c.** An Event Grid system topic for the storage account with three event subscriptions
- **d.** A Service Bus queue that the three services read from as competing consumers

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Listing blobs on a schedule is the polling code the team wants to avoid, and it adds latency and development effort.
- **b** ❌ Fan-out works, but files added through Storage Explorer never pass through the API, so those uploads would raise no event, and the API needs new publishing code.
- **c** ✅ Storage raises BlobCreated for every upload path, and each event subscription pushes its own copy to one service with no publishing code.
- **d** ❌ Competing consumers share messages, so each upload would reach only one of the three services instead of all three.

**The concept.** Event Grid system topics publish events raised by Azure services, such as Blob Storage, and each event subscription gets its own copy.

**Why this is correct.** The storage account itself raises Microsoft.Storage.BlobCreated whatever tool wrote the blob, so subscribing to its system topic catches every upload with no code in the publisher. Three event subscriptions fan the event out to three handlers. A custom topic needs the API to publish and misses Storage Explorer uploads; a blob-listing function is polling; a single queue delivers each message to only one consumer.

**How to reason it out**

1. Notice the source is an Azure service (Blob Storage), which already emits events.
2. Notice uploads also bypass the API, so publisher-side code cannot see all of them.
3. Fan-out to three handlers means one subscription per handler, not one shared queue.

> **Exam tip:** React to Azure resource changes with an Event Grid system topic; one event subscription per handler gives fan-out without polling.

</details>

📖 Learn this topic: [AI-200 Service Bus and Event Grid: Messaging and Event-Driven AI Solutions](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-service-bus-event-grid-messaging/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 14

*Connect to and consume Azure services*

**A developer maintains a Python function app that uses the v2 programming model. All 30 HTTP and queue functions now live in function_app.py, which is hard to review. The team wants related functions in separate modules but must keep one function app, one deployment and one set of app settings. What should the developer do?** Choose one.

- **a.** Declare each module's functions on a func.Blueprint, then register each one in function_app.py with app.register_functions()
- **b.** Create a separate func.FunctionApp object in each module, and import each of those modules from the main function_app.py file
- **c.** Move each module's functions into its own folder with a function.json file that names the module file as its scriptFile entry point
- **d.** Deploy each module as its own function app, and place the new function apps together on one shared Elastic Premium plan

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Blueprints are the v2 model's way to split functions across files. Each module decorates functions on its own func.Blueprint, and function_app.py registers them, so everything still runs as one app with one deployment.
- **b** ❌ The host indexes one FunctionApp object, the one in function_app.py. Extra FunctionApp objects in imported modules aren't registered, so their functions never appear.
- **c** ❌ function.json folders are the v1 programming model. The app is built on the v2 decorator model, and one app can't mix the two models.
- **d** ❌ This would split one app into many, each with its own deployment and app settings, which is exactly what the requirement rules out.

**The concept.** Python v2 programming model: functions are decorated in function_app.py, and blueprints (func.Blueprint) let you spread them across modules that are registered with the main FunctionApp.

**Why this is correct.** In the v2 model every function belongs to the single func.FunctionApp in function_app.py. To organise a large app, you declare functions on a func.Blueprint in another file and call app.register_functions(bp) in function_app.py; the result is still one function app. A second FunctionApp object isn't indexed, function.json folders belong to the v1 model, and separate apps break the one-deployment requirement.

**How to reason it out**

1. Note the constraint: one function app, one deployment, one set of settings.
2. Recall how the v2 model splits code: func.Blueprint in a module, registered in function_app.py.
3. Reject options that switch to the v1 model or split the app into several apps.

> **Exam tip:** Python v2: one FunctionApp in function_app.py; split code with func.Blueprint plus app.register_functions().

</details>

📖 Learn this topic: [AI-200 Azure Functions: Triggers, Bindings, Configuration and Deployment](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-functions-triggers-bindings-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 15

*Connect to and consume Azure services*

**An order service publishes each order once to Azure Service Bus. A fraud-scoring model service and a recommendation service must each receive every order, and either one can be offline for an hour without losing orders. When a third consumer is added later, the order service must not change. What should the developer create?** Choose one.

- **a.** A Service Bus queue that both consuming services receive messages from
- **b.** Two Service Bus queues, with the order service sending each order to both
- **c.** A Service Bus queue with sessions enabled and one session for each service
- **d.** A Service Bus topic with one subscription for each consuming service

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Two receivers on one queue are competing consumers: each order would reach only one of the two services.
- **b** ❌ This delivers to both today, but a third consumer would need the order service to send to a third queue, which breaks the stated requirement.
- **c** ❌ Sessions group related messages for ordered processing by one receiver; they do not copy a message to several consumers.
- **d** ✅ Each subscription receives its own copy of every message and stores it independently, and adding a consumer means adding a subscription only.

**The concept.** Topics and subscriptions are Service Bus publish/subscribe: every subscription gets a copy of each message.

**Why this is correct.** A queue gives each message to one receiver. A topic forwards every message to each of its subscriptions, which behave like independent queues, so each service keeps its own backlog while offline. New consumers only need a new subscription, so the publisher is unchanged. Sending to several queues works only until a new consumer arrives, and sessions are about ordering, not fan-out.

**How to reason it out**

1. Every consumer needs every message, so this is publish/subscribe.
2. Each consumer must buffer while offline, which a subscription does.
3. Adding consumers without touching the sender rules out sender-side fan-out.

> **Exam tip:** One receiver per message: queue. Every consumer gets a copy: topic plus one subscription per consumer.

</details>

📖 Learn this topic: [AI-200 Service Bus and Event Grid: Messaging and Event-Driven AI Solutions](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-service-bus-event-grid-messaging/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 16

*Connect to and consume Azure services*

**A Python v2 HTTP function must answer GET requests such as /api/products/42, where the last segment is an integer product ID. Requests with a non-numeric ID must not reach the function. The code reads the ID and looks it up.

```python
@app.route(route=ROUTE, methods=["GET"])
def get_product(req: func.HttpRequest) -> func.HttpResponse:
    product_id = LOOKUP
```

Which values complete ROUTE and LOOKUP?** Choose one.

- **a.** ROUTE is "products/{id:int}" and LOOKUP is req.params.get("id")
- **b.** ROUTE is "products/{id:int}" and LOOKUP is req.route_params.get("id")
- **c.** ROUTE is "products/{id}" and LOOKUP is req.route_params.get("id")
- **d.** ROUTE is "api/products/{id:int}" and LOOKUP is req.route_params.get("id")

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ req.params holds query-string values. The ID is in the path, so this returns None for /api/products/42.
- **b** ✅ The int constraint makes the route match only numeric IDs, and in the v2 model route values are read from req.route_params.
- **c** ❌ Without the :int constraint the route also matches /api/products/abc, so non-numeric IDs reach the function.
- **d** ❌ The host already adds the api prefix, so this route would be served at /api/api/products/42.

**The concept.** HTTP trigger route templates: parameters in braces, optional route constraints such as :int, the default api prefix, and req.route_params for path values in Python.

**Why this is correct.** The route template is relative to the routePrefix (api by default), so it starts at products. A route constraint such as {id:int} makes the host match only integers, so other values get a 404 before your code runs. In the Python v2 model, path values come from req.route_params; req.params is the query string, and you shouldn't add route values as extra function arguments.

**How to reason it out**

1. Strip the api prefix: the route template starts after it.
2. Add a route constraint when a path segment must have a type.
3. Read path values from req.route_params and query values from req.params.

> **Exam tip:** Route = path after /api; {name:int} constrains it; Python reads it from req.route_params.

</details>

📖 Learn this topic: [AI-200 Azure Functions: Triggers, Bindings, Configuration and Deployment](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-functions-triggers-bindings-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 17

*Secure, monitor, and troubleshoot Azure solutions*

**A Python service on Azure Container Apps uses a managed identity that holds Key Vault Secrets User on the vault kv-orders. At startup it must read the current value of the secret openai-api-key, and the code must keep working unchanged after security adds new versions of that secret. Which call should the service make?** Choose one.

- **a.** Call get_secret("openai-api-key") and read the value of the returned secret
- **b.** Call get_secret("openai-api-key", version=v1) with the version ID saved at deployment
- **c.** Call list_properties_of_secrets() and read the value from the entry that matches
- **d.** Call list_properties_of_secret_versions("openai-api-key") and read the newest value

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Without a version argument, get_secret returns the latest enabled version, so new versions are picked up with no code change.
- **b** ❌ A pinned version keeps returning that one value forever, so the service never sees the versions security adds later.
- **c** ❌ Listing returns secret properties only. Values are never included, so there is nothing to read.
- **d** ❌ Version listing also returns properties without values, so the service would still need a get_secret call.

**The concept.** SecretClient.get_secret(name) returns the latest version of a secret; pass a version only to pin one.

**Why this is correct.** Key Vault keeps every version of a secret. Calling get_secret with just the name returns the current (latest) version, which is what an app that must follow rotation wants. Pinning a version freezes the value, and both list operations return SecretProperties objects that carry metadata but never the secret value.

**How to reason it out**

1. The requirement is the current value, even after new versions are added.
2. get_secret(name) with no version always resolves to the latest version.
3. List calls return properties only, so they can't supply a value.

> **Exam tip:** To follow rotation, read secrets by name without a version; list calls never return values.

</details>

📖 Learn this topic: [AI-200 Azure Key Vault and App Configuration: Secret Retrieval, Rotation and Dynamic Settings](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-key-vault-app-configuration-secrets/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 18

*Secure, monitor, and troubleshoot Azure solutions*

**A developer writes a script that copies every enabled secret in a vault into a local test harness. The script's identity holds Key Vault Secrets User.
```python
client = SecretClient(vault_url=url, credential=DefaultAzureCredential())
for props in client.list_properties_of_secrets():
    if props.enabled:
        export(props.name, ???)
```
What should replace ??? so that each secret's current value is exported?** Choose one.

- **a.** client.get_secret(props.name).properties.version
- **b.** client.get_secret(props.name).value
- **c.** client.list_properties_of_secret_versions(props.name)
- **d.** props.value

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ This reads the version identifier of the latest secret, so the harness would receive IDs instead of values.
- **b** ✅ The list returns properties only, so a get_secret call per name is needed to fetch the latest value.
- **c** ❌ This returns another pager of properties for each version, still without any secret values.
- **d** ❌ SecretProperties carries metadata such as name, enabled and tags, but it has no value attribute.

**The concept.** Listing secrets returns SecretProperties without values; values come only from get_secret.

**Why this is correct.** list_properties_of_secrets is a metadata listing: it returns each secret's name, attributes and tags but never its value. To export values the script must call get_secret for each name, which returns a KeyVaultSecret whose value is the latest version. Reading properties.version exports an ID, and listing versions returns more properties.

**How to reason it out**

1. Recognise that props is a SecretProperties object from a listing.
2. Recall that listings never include secret values.
3. Fetch each value with get_secret(name) and read .value.

> **Exam tip:** List for names and metadata, then get_secret(name).value for each value you need.

</details>

📖 Learn this topic: [AI-200 Azure Key Vault and App Configuration: Secret Retrieval, Rotation and Dynamic Settings](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-key-vault-app-configuration-secrets/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 19

*Secure, monitor, and troubleshoot Azure solutions*

**A team ships one container image of a Python FastAPI service to dev and prod Azure Container Apps environments. Each environment has its own Application Insights resource. The service must send traces, logs and metrics to the right resource without any environment-specific values in the code. Which configuration should the team use?** Choose one.

- **a.** Pass azure_monitor_connection_string="<prod string>" in code and call use_microsoft_opentelemetry(enable_azure_monitor=True)
- **b.** Set APPLICATIONINSIGHTS_CONNECTION_STRING per environment and call use_microsoft_opentelemetry(enable_azure_monitor=True)
- **c.** Set APPINSIGHTS_INSTRUMENTATIONKEY per environment and call use_microsoft_opentelemetry(enable_azure_monitor=True)
- **d.** Set OTEL_SERVICE_NAME per environment and call use_microsoft_opentelemetry(enable_azure_monitor=True) with no other setting

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Hard-coding the connection string in code ties the image to one resource, which breaks the no environment-specific values requirement.
- **b** ✅ The distro reads the connection string from this environment variable, so the same code and image work everywhere and each environment supplies its own value.
- **c** ❌ OpenTelemetry-based Azure Monitor export is configured with a connection string; instrumentation-key-only setup is a legacy pattern the distro does not use.
- **d** ❌ OTEL_SERVICE_NAME sets the cloud role name shown in Application Map. It doesn't tell the exporter which Application Insights resource to send to.

**The concept.** The Microsoft OpenTelemetry Distro for Python sends to the Application Insights resource named by its connection string, read from APPLICATIONINSIGHTS_CONNECTION_STRING or passed in code.

**Why this is correct.** use_microsoft_opentelemetry(enable_azure_monitor=True) turns on Azure Monitor export, and the destination comes from the connection string. Supplying it through the APPLICATIONINSIGHTS_CONNECTION_STRING environment variable keeps the image identical across environments. Passing it in code works but bakes one resource into the build, an instrumentation key alone isn't how the OpenTelemetry exporter is configured, and the service name only labels telemetry.

**How to reason it out**

1. The requirement is the same image in every environment, so the destination must come from configuration.
2. The distro reads APPLICATIONINSIGHTS_CONNECTION_STRING when no string is passed in code.
3. Service name and instrumentation key don't choose the destination resource.

> **Exam tip:** Point OpenTelemetry at Application Insights with APPLICATIONINSIGHTS_CONNECTION_STRING, not code or an instrumentation key.

</details>

📖 Learn this topic: [AI-200 OpenTelemetry Tracing and KQL: Monitor and Troubleshoot Azure Solutions](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-opentelemetry-tracing-kql-monitoring/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

## Question 20

*Secure, monitor, and troubleshoot Azure solutions*

**A web API on Azure App Service reads three secrets from a key vault that uses the Azure RBAC permission model. The API's managed identity must be able to read those secret values and do nothing else in the vault. Which role should be assigned to the identity at the vault scope?** Choose one.

- **a.** Key Vault Secrets User
- **b.** Key Vault Contributor
- **c.** Key Vault Reader
- **d.** Key Vault Secrets Officer

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This data-plane role reads secret contents and nothing more, which matches a read-only consumer.
- **b** ❌ This is a control-plane role for managing the vault resource; it grants no access to secret values.
- **c** ❌ This role reads metadata of the vault and its objects but can't read secret contents.
- **d** ❌ This role can also create, update and delete secrets, which is more than a reader needs.

**The concept.** Key Vault data-plane roles: Secrets User reads values, Secrets Officer manages secrets, Reader sees metadata only.

**Why this is correct.** With the RBAC permission model, access to secret values is granted by data-plane roles. Key Vault Secrets User is the least-privileged role that can read secret contents. Secrets Officer adds write and delete, Key Vault Reader stops at metadata, and Key Vault Contributor manages the vault resource without any data access.

**How to reason it out**

1. Separate the data plane (secret values) from the control plane (the vault resource).
2. Pick the data-plane role that only reads secret contents.
3. Reject roles that add write access or stop at metadata.

> **Exam tip:** Read-only app on an RBAC vault = Key Vault Secrets User.

</details>

📖 Learn this topic: [AI-200 Azure Key Vault and App Configuration: Secret Retrieval, Rotation and Dynamic Settings](https://www.savemycert.com/revision/azure-ai-cloud-developer-associate/ai-200-azure-key-vault-app-configuration-secrets/?utm_source=github&utm_medium=readme&utm_campaign=ai-200-study-guide)

---

[← Back to the AI-200 study guide](README.md)
