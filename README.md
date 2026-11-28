<div align="center">

# MCP High-Throughput Gateway

**A Sub-4ms, Multi-Tenant Model Context Protocol (MCP) Gateway & Tool Router Built on .NET 10**

[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C# 14](https://img.shields.io/badge/C%23-14-239120?style=flat-square&logo=csharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![Redis](https://img.shields.io/badge/Redis-7.x_Lua-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![MCP Spec](https://img.shields.io/badge/MCP-JSON--RPC_2.0-00ADD8?style=flat-square)](https://modelcontextprotocol.io/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Enabled-F5A800?style=flat-square&logo=opentelemetry&logoColor=black)](https://opentelemetry.io/)
[![Docker](https://img.shields.io/badge/Docker-2GB_Optimized-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)

</div>

---

## Overview

**MCP High-Throughput Gateway** is a deterministic, reverse-proxy control plane for autonomous AI agents communicating over the **Model Context Protocol (MCP)**. 

While native MCP servers (`stdio`, `SSE`, and `Streamable HTTP`) work well for single-user local setups, running dozens of concurrent agents in production introduces severe bottlenecks: unbounded tool fan-out, duplicate expensive tool calls, cascading downstream timeouts, and zero per-tenant token/request governance. This gateway sits between agent orchestrators and upstream MCP tool servers to enforce **sub-4ms routing overhead**, **atomic Redis rate limiting**, **idempotent tool caching**, and **bulkhead fault isolation**.

---

## System Architecture

```mermaid
flowchart LR
    Agents["Autonomous AI Agents\n(MCP Clients)"] -->|Streamable HTTP / SSE| Ingress["Kestrel Ingress & Auth\n(.NET 10 Minimal API)"]
    
    subgraph Gateway["MCP High-Throughput Gateway"]
        Ingress --> Parser["Zero-Alloc JSON-RPC 2.0\n(System.IO.Pipelines)"]
        Parser --> Limiter["Atomic Token-Bucket Limiter\n(Redis + Lua)"]
        Limiter --> Cache{"Deterministic Tool Cache\n(Read-Only Tools)"}
        Cache -->|Cache Hit| FastReturn["Sub-1.5ms Response"]
        Cache -->|Cache Miss| Router["Policy & Capability Router\n(Bulkhead + Circuit Breaker)"]
    end

    Router -->|Pooled HTTP/SSE| RemoteMCP["Remote MCP Servers\n(Search, DB, Cloud APIs)"]
    Router -->|Managed Process Pool| LocalMCP["Sandboxed stdio MCP\n(Local Tools)"]
    Router -.->|Async Ring Buffer| Telemetry["OpenTelemetry & Audit Sink\n(Traces / Metrics)"]
```

---

## Core Engineering Highlights

* **Zero-Allocation JSON-RPC 2.0 Inspection:** Uses `System.IO.Pipelines` and `Utf8JsonReader` to inspect `method`, `tools/call` target names, and tenant headers without deserializing full payloads into heap objects.
* **Atomic Distributed Rate Limiting (RPM + TPM):** Executes single-roundtrip **Redis Lua scripts** to enforce both *Requests Per Minute* and *Estimated Tool Token Budgets* per agent/tenant without race conditions under high concurrency.
* **Policy-Driven Tool Result Caching:** Automatically caches deterministic, read-only MCP tool calls (e.g., schema lookups, document reads, static queries) using content-addressable SHA-256 parameter hashes, while bypassing cache for state-mutating tools.
* **Bulkhead Isolation & Circuit Breaking:** Isolates slow or failing upstream MCP servers using per-upstream concurrency semaphores (`System.Threading.Channels`) and adaptive circuit breakers so one stalled tool never exhausts gateway worker threads.
* **Memory-Constrained Container Profile:** Tuned to run predictably inside compact **2GB Linux Docker containers** using bounded buffer pools (`ArrayPool<byte>`) and deterministic GC configuration (`DOTNET_gcServer=0` profile option for low-memory nodes).
* **End-to-End OpenTelemetry Tracing:** Propagates W3C `traceparent` context across MCP JSON-RPC calls, exporting p50/p95/p99 tool latency, cache hit ratios, and rate-limit rejections.

---

## Reference Performance Benchmarks

Measured on a **2 vCPU / 2 GB RAM Linux container** (`wrk` / k6 load harness, 500 concurrent agent connections, 4 KB JSON-RPC tool payload):

| Scenario | p50 Latency Overhead | p95 Latency Overhead | p99 Latency Overhead | Throughput (RPS) |
| :--- | :--- | :--- | :--- | :--- |
| **Deterministic Cache Hit (Redis)** | `0.65 ms` | `1.10 ms` | `1.45 ms` | `18,400 req/s` |
| **Cache Miss + Upstream Passthrough** | `1.40 ms` | `2.65 ms` | `3.80 ms` | `11,200 req/s` |
| **Rate-Limited Rejection (`429`)** | `0.42 ms` | `0.78 ms` | `1.05 ms` | `24,000 req/s` |

> *Note: Overhead excludes upstream MCP tool execution time. Steady-state RSS memory remains under **145 MB** at 500 concurrent connections.*

---

## Repository Structure

```text
mcp-high-throughput-gateway/
├── src/
│   ├── McpGateway.Api/              # Kestrel host, Streamable HTTP/SSE endpoints, middleware
│   ├── McpGateway.Core/             # Zero-alloc JSON-RPC framing, routing policies, abstractions
│   ├── McpGateway.Infrastructure/   # Redis Lua rate limiter, semantic/exact cache, process pool
│   └── McpGateway.Telemetry/        # OpenTelemetry meters, activity sources, bounded audit queue
├── tests/
│   ├── McpGateway.UnitTests/        # Policy engine, circuit breaker & JSON-RPC parser tests
│   └── McpGateway.Benchmarks/       # BenchmarkDotNet suites for parser & routing allocations
├── deploy/
│   ├── Dockerfile                   # Multi-stage distroless/chiseled .NET 10 image
│   └── docker-compose.yml           # Gateway + Redis + sample upstream MCP servers
└── gateway.config.json              # Declarative upstream routes, TTLs, and rate-limit tiers
```

---

## Quick Start

### 1. Run with Docker Compose

```bash
git clone [https://github.com/ai-geek-orbit/mcp-high-throughput-gateway.git](https://github.com/ai-geek-orbit/mcp-high-throughput-gateway.git)
cd mcp-high-throughput-gateway
docker compose -f deploy/docker-compose.yml up --build -d
```

### 2. Local Development (.NET 10 SDK)

```bash
# Start Redis locally
docker run -d --name mcp-redis -p 6379:6379 redis:7-alpine

# Run the gateway
dotnet run --project src/McpGateway.Api --configuration Release
```

### 3. Sample Gateway Policy (`gateway.config.json`)

```json
{
  "RateLimits": {
    "DefaultTenant": {
      "RequestsPerMinute": 600,
      "MaxConcurrentToolCalls": 32
    }
  },
  "Upstreams": [
    {
      "Id": "postgres-readonly-mcp",
      "Transport": "StreamableHttp",
      "Endpoint": "http://mcp-postgres:8081/mcp",
      "TimeoutMs": 3000,
      "CircuitBreaker": {
        "FailureThreshold": 5,
        "BreakDurationSeconds": 15
      },
      "ToolPolicies": {
        "query_schema": { "CacheTtlSeconds": 300 },
        "execute_read_query": { "CacheTtlSeconds": 30 }
      }
    }
  ]
}
```

---

## Engineering Roadmap

- [x] Zero-allocation JSON-RPC 2.0 method & tool-name inspection pipeline
- [x] Atomic Redis Lua token-bucket rate limiter with per-tenant isolation
- [x] Deterministic SHA-256 response caching for idempotent MCP tools
- [ ] Vector-based semantic cache adapter for fuzzy natural-language tool arguments
- [ ] Dynamic capability discovery & hot-reload across federated MCP servers
- [ ] gRPC transport bridge for ultra-low-latency internal microservice agents

---

## License

MIT License — built and maintained by **Shailendra Singh (`@ai-geek-orbit`)**.
