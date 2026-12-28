# Kafka MCP server for Conduktor Console

[![conduktor/kafka-mcp MCP server](https://glama.ai/mcp/servers/conduktor/kafka-mcp/badges/score.svg)](https://glama.ai/mcp/servers/conduktor/kafka-mcp)

[Conduktor Console](https://www.conduktor.io/mcp) runs a Kafka MCP server at `/api/mcp`.
Use it to inspect consumer lag, check schema compatibility or find who changed a topic.
One endpoint serves the clusters you register in Console, including self-managed Apache Kafka,
Amazon MSK, Confluent Cloud and Redpanda.

**What is open source?** This repository contains the [Apache 2.0](LICENSE) launcher
[`@conduktor/mcp`](https://www.npmjs.com/package/@conduktor/mcp) for stdio clients and a local demo.
The launcher forwards requests to Console over HTTP. Clients that support Streamable HTTP
can skip the launcher. Both paths require Console, which runs the tools and checks permissions.

![Assistants and Console agents use the same endpoint. Access depends on the token. Message tools can return records.](docs/architecture.svg)

## Try it locally

From the repository root, start [the demo](demo/) with `docker compose -f demo/docker-compose.yml up -d`.
It runs Console with a Kafka-compatible Redpanda cluster. Once the seed job finishes, connect
your assistant and ask **How many partitions does the clickstream topic have?** Check the answer
in Console against the [seed script](demo/seed.sh), which creates 12 partitions.

## Setup

For a client that supports Streamable HTTP, use your Console URL followed by `/api/mcp`
and send a bearer token. For stdio clients, use the launcher configuration below.

For local use, create a personal access token in Console. For shared or automated tasks, use
a [machine identity](https://docs.conduktor.io/guide/conduktor-in-production/automate/mcp/connect)
with the permissions the task needs.

```json
{
  "mcpServers": {
    "conduktor": {
      "command": "npx",
      "args": ["-y", "@conduktor/mcp"],
      "env": {
        "CONDUKTOR_CONSOLE_URL": "https://console.acme-corp.com",
        "CONDUKTOR_API_TOKEN": "your-personal-access-token"
      }
    }
  }
}
```

`/api/mcp` is appended for you. Pasting a URL that already ends in it works too.

## Tools

Ask which group is behind on a topic, whether a proposed schema is compatible or how much
storage each application used last month. The tools available depend on your Console version,
permissions and enabled features. The [tool reference](https://docs.conduktor.io/guide/conduktor-in-production/automate/mcp/tools)
lists the parameters and permissions. [Console agents](https://www.conduktor.io/console/agents)
can use these tools under their own machine identity.

### Clusters

| Tool | What it does |
| --- | --- |
| `list-clusters` | Every Kafka cluster this Console manages, with its Schema Registry, Connect clusters and flavor |
| `get-cluster` | One cluster's registration by slug |
| `insights-cluster` | Health score, topic and partition counts, serialization breakdown — the shape of a cluster in one call |

### Topics

| Tool | What it does |
| --- | --- |
| `list-topics` | Topic catalogue: names, labels, descriptions, partitions, replication, configs |
| `get-topic` | One topic by exact name |
| `list-topics-with-usage` | Topics with message count, size and throughput |
| `query-topics` | Filter topics across a cluster |
| `aggregate-topics` | Group topics and compute a statistic per group — count, sum, average, min, max |
| `insights-topics` | Partition skew, replication problems, and what is quietly wrong |
| `set-topic-labels` **(writes)** | Add or update topic labels immediately |
| `apply-topic` | Preview or apply a topic creation or configuration change |

### Messages

| Tool | What it does |
| --- | --- |
| `get-last-messages` | The last N messages from a topic |
| `get-record-at` | A specific record by partition and offset |

### Consumer groups

| Tool | What it does |
| --- | --- |
| `list-consumer-groups` | Groups with state, lag and member count |
| `get-consumer-group` | One group in detail |
| `list-consumer-groups-by-topic` | Groups associated with a topic and their lag |

### Schemas

| Tool | What it does |
| --- | --- |
| `list-subjects` · `get-subject` · `list-subject-names` | The subject catalogue |
| `get-schema-version` | A specific version |
| `check-schema-compatibility` | Check the proposed schema against the configured compatibility policy |
| `apply-subject` | Preview or apply a schema registration or compatibility change |

### Kafka Connect

| Tool | What it does |
| --- | --- |
| `list-connectors-detailed` · `get-connector` | Connectors and their state |
| `apply-connector` | Preview or apply a connector creation or configuration change |

### Access, identity, governance, cost

| Tool | What it does |
| --- | --- |
| `list-acl-bindings` | Who is allowed to do what |
| `list-service-accounts` · `get-service-account` | Non-human identities |
| `list-certificates` | Certificates and their expiry |
| `list-applications` | Applications registered in the catalogue |
| `get-stream-lineage` | Which principals have permission to produce or consume, based on ACLs |
| `query-audit-log` | Who did what, when |
| `get-chargeback-report` | Cost and usage by application, subject to Chargeback permissions |

## Permissions and data access

A personal token carries your Console permissions. A machine identity has the permissions
you grant it. For a read-only assistant, give that identity read permissions only.

The `apply-topic`, `apply-subject` and `apply-connector` tools preview by default.
The assistant can ask Console to apply a change. `set-topic-labels` writes immediately.

Most tools return metadata. The `get-last-messages` and `get-record-at` tools can send
record contents to the assistant and its model. Console applies the caller's masking rules.

## Documentation

- [MCP server guide](https://docs.conduktor.io/guide/conduktor-in-production/automate/mcp)
- [Product page](https://www.conduktor.io/mcp)
- [Console documentation](https://docs.conduktor.io/)
