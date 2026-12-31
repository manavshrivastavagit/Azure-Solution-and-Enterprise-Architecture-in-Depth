# 09 — Application Architecture

**Day 9 · Domain 4:** Messaging architecture · event-driven architecture · API integration · caching · configuration management · automated deployment.

## 1. Messaging: which service?

| Service | Pattern | Ordering | Max message | Key features | Choose when |
|---------|---------|----------|-------------|--------------|-------------|
| **Queue Storage** | Point-to-point queue | No guarantee | Small (~64 KB classic) | Cheapest, huge queue/backlog, at-least-once, polling/Function trigger | Simple decoupling, already using Storage, cost-sensitive |
| **Service Bus queue** | Point-to-point queue | **FIFO with sessions** | Up to 100 MB (Premium; 256 KB Standard) | Transactions, duplicate detection, dead-letter, scheduled messages, lock renewal, AMQP | Enterprise messaging, ordering, transactions, DLQ |
| **Service Bus topic + subscriptions** | Pub/sub with filtering | FIFO per session | As above | SQL/Correlation filters on subscriptions, multiple independent consumers | One event, many consumers, each with its own filter |
| **Event Hubs** | Partitioned event stream (log) | Per partition | Batch of events | Millions of events/sec, consumer groups, Kafka-compatible, Capture to Storage, retention up to 90 days on Premium/Dedicated | Telemetry, clickstream, log ingestion, stream analytics |
| **Event Grid** | Reactive event routing (discrete events) | Not guaranteed | Small event payload | Built-in Azure system topics (Blob created, resource events), custom topics, filters, retries, dead-letter, CloudEvents | "When X happens, immediately trigger Y" (serverless reactions) |
| **IoT Hub** | Device telemetry & commands | Per device | Device messages | Device identity registry, twins, direct methods, device provisioning | IoT device fleets |
| **Azure Relay** | Hybrid connection | — | — | No inbound firewall ports; exposes on-prem service to cloud | Hybrid apps needing bidirectional connection without VPN |

**Tie-breakers**
- "Messages must not be processed twice" → Service Bus duplicate detection (+ idempotent consumer).
- "Process in the exact order they were sent" → Service Bus queues/topics with **sessions** (not Storage queues, not Event Hubs unless partition key ordering is enough).
- "A failed message must not block others / handle poison messages" → Service Bus dead-letter queue.
- "React immediately when a blob is uploaded" → Event Grid trigger (not a polled queue).
- "Stream millions of sensor readings per second" → Event Hubs.
- "Route events to many subscribers by attribute" → Event Grid topic subscriptions with filters or Service Bus topic filters.
- "Workers compete for tasks; scale with queue length" → Service Bus or Storage queue + autoscale.
- "Need to scale consumers independently without losing position" → Event Hubs consumer groups + checkpoints (or Service Bus).

## 2. Event-driven patterns

| Need | Approach |
|------|----------|
| Blob upload → resize image, save thumbnail | Event Grid trigger → Function (or Blob trigger for simple cases) |
| Orders stream → real-time fraud scoring → dashboard | Event Hubs → Stream Analytics / Functions → Power BI / Cosmos |
| Long workflow with approvals, retries, compensation | Durable Functions (orchestrator) or Logic Apps Standard |
| Fan-out then aggregate results | Durable Functions fan-out/fan-in |
| Multiple consumers each get a copy | Service Bus topic subscriptions / Event Grid subscribers |
| Exactly-once processing | Not guaranteed end-to-end; design idempotent consumers + duplicate detection |
| Throttle / buffer spikes | Queue-based load leveling (Service Bus/Storage queue) + autoscale consumers |
| Transactional consistency across services | Service Bus transactions (within a namespace) or Saga pattern; not across independent brokers |

## 3. API management & integration

| Need | Service |
|------|---------|
| Unified API gateway over multiple backends; rate limiting, quotas, JWT validation, transformation, caching | **Azure API Management** |
| Sell APIs with products/subscriptions + developer portal | APIM products & subscriptions |
| APIM gateway close to on-prem/other cloud | APIM **self-hosted gateway** |
| APIM reachable only inside a VNet | APIM **internal VNet injection** / private endpoint |
| Central config + feature flags across apps | **Azure App Configuration** (+ Feature Manager) |
| No-code workflow integrating SaaS/on-prem systems (approvals, connectors) | **Azure Logic Apps** |
| Internet of things device management | **IoT Hub** + IoT Hub Device Provisioning Service (at scale) |
| Event subscription management for many tenants | **Event Grid event domains / namespaces** |
| B2B integration (EDI/AS2) | Azure Integration Account with Logic Apps (if tested) |

**APIM SKUs quick note:** Consumption (serverless, cheapest, no VNet), Developer (evaluation), Basic/Standard (production entry), Premium (multi-region, scale, VNet), plus newer tiers (e.g., Standard v2, Premium v2, Basic v2, Workspace/Isolated) — check current SKU list.

## 4. Caching

| Need | Recommend |
|------|-----------|
| Static/global cacheable HTTP content near users worldwide | **Azure Front Door** caching (or classic Azure CDN) |
| Distributed cache for session state, output cache, leaderboards, locks | **Azure Managed Redis** (new first-party offering) or **Azure Cache for Redis** (classic tiers) |
| Session state for a web app, simple cache, minimal cost | Azure Managed Redis / Azure Cache for Redis Basic/Standard (no SLA for Basic? Standard has replica) |
| Cache with clustering, VNet, geo-replication | Redis Premium / Azure Managed Redis Enterprise tiers |
| Active-active writes in multiple regions with conflict-free CRDTs | Redis Enterprise based active geo-replication (Managed Redis) |
| Perceived latency only; tolerate slight staleness, data fits per instance | In-memory cache in the app |
| Database query acceleration without app cache code | Cosmos DB integrated cache / SQL built-in capabilities? (optional) |

**Trap:** caching is not persistence. "Data must be durable" → storage + optionally cache in front. "Global HTTP(S) acceleration + WAF + failover" → Front Door (not Redis).

## 5. Configuration management and automated deployment

| Need | Recommend |
|------|-----------|
| Same config across many apps, labels per environment, feature flags | **Azure App Configuration** |
| Secret values in central config | App Configuration **Key Vault references** |
| Undo/compare config changes over time | App Configuration snapshots / point-in-time views |
| Declarative IaC for Azure | **Bicep** (compiles to ARM) or ARM templates; `what-if` to preview |
| Reusable, versioned templates for a team | **Template Specs** (in an RG) |
| Prevent changes to a deployment's resources outside the stack; delete protection | **Deployment Stacks** |
| CI/CD in Microsoft stack | **Azure DevOps** Pipelines (or GitHub Actions with OIDC workload identity federation) |
| Zero-downtime web release, swap staging to production | **App Service deployment slots** + swap |
| Canary release to 10% of users | Front Door / Traffic Manager weighted routing, Container Apps traffic split, App GW |
| Gradual update of VM instances | VMSS rolling upgrade | 
| Repeatable environments across subscriptions | Landing zone + Bicep/Terraform modules; Azure Verified Modules |
| Configuration of OS state, drift detection | Azure Machine Configuration (Guest Configuration), DSC / Ansible |

## 6. One-line answers

- **Ordering, dead-letter, filtering, transactions** → Service Bus.
- **Millions of streaming events, replay for analytics** → Event Hubs.
- **React to Azure resource events** → Event Grid.
- **Cheap single-producer/consumer decoupling** → Queue Storage.
- **HTTP API facade with rate limits and JWT checks** → API Management.
- **Feature flags and central settings** → App Configuration.
- **Blue-green deploy of App Service** → deployment slots.
- **Prevent "configuration drift" of deployed resources** → Deployment Stacks (deny outside changes).

## Add your own rows

| Requirement | Answer | Why |
|-------------|--------|-----|
|  |  |  |

> Sources: Microsoft Learn — Service Bus, Event Hubs, Event Grid, Queue Storage comparison, API Management, Azure Managed Redis / Azure Cache for Redis, App Configuration, Deployment Stacks docs. Check current product names and SKUs (Redis offerings and APIM SKUs change often).
