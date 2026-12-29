# Himanshu Jha

```text
╭─ himanshu@arch:~$ ./whoami.sh ──────────────────────────────────────────────────╮
│  Building:  Argus · runargus.pages.dev · github.com/HimanshuJha-2005/argus      │
│  Focus:     Runtime Internals · Concurrency · Local-First Security            │
│  Upstream:  OpenTelemetry · OpenSSF · Apache Pulsar · Redisson · Node.js        │
│  Contact:   07himanshuraj@gmail.com · linkedin.com/in/himanshu-jha-728834337    │
╰─────────────────────────────────────────────────────────────────────────────────╯
```

### Currently Building

#### [Argus](https://github.com/HimanshuJha-2005/argus) — In-Process Runtime Security & Living OpenAPI Contracts
Local-first runtime sensor for Spring Boot (`-javaagent` ByteBuddy) and FastAPI (ASGI) that captures real framework route templates, runtime `@ControllerAdvice` / error envelopes, Shadow Endpoints, and masked cleartext secret/PII leaks after TLS termination. Offloads telemetry over bounded lock-free ring buffers to a local collector (`127.0.0.1:4319`) so request threads never block.
- **Links:** [runargus.pages.dev](https://runargus.pages.dev) · [PyPI (`runargus`)](https://pypi.org/project/runargus/) · [Maven/JAR Release (`v0.1.1`)](https://github.com/HimanshuJha-2005/argus/releases/tag/v0.1.1)

---

### Upstream & Open Source

- **[OpenTelemetry Java](https://github.com/open-telemetry/opentelemetry-java)** — Added `setOutputStreamMapper` to `OtlpStdout` exporter builders ([#9051](https://github.com/open-telemetry/opentelemetry-java/pull/9051) · *Merged*).
- **[OpenSSF (`cve-bin-tool`)](https://github.com/ossf/cve-bin-tool)** — Stored missing CVSS scores as SQL `NULL` in `cvedb`, excluded non-numeric scores during CVSS filtering, and removed obsolete CVE 1.1 compatibility code ([#6645](https://github.com/ossf/cve-bin-tool/pull/6645), [#6596](https://github.com/ossf/cve-bin-tool/pull/6596), [#6354](https://github.com/ossf/cve-bin-tool/pull/6354) · *Merged*).
- **[Apache Pulsar](https://github.com/apache/pulsar)** — Shut down the admin TLS factory executor on resolution failure, synchronized `PulsarService.closeAsync` during `healthChecker` teardown, and adjusted `ClientCnx` `ServiceNotReady` logging ([#27509](https://github.com/apache/pulsar/pull/27509), [#27700](https://github.com/apache/pulsar/pull/27700), [#27838](https://github.com/apache/pulsar/pull/27838) · *Merged*).
- **[Redisson](https://github.com/redisson/redisson)** — Fixed `LocalCacheListener` removing the wrong entry from `cacheKeyMap` when `useObjectAsCacheKey = true` ([#7424](https://github.com/redisson/redisson/pull/7424) · *Merged*).
- **[Node.js](https://github.com/nodejs/node)** — Implemented ECMAScript Explicit Resource Management (`Symbol.dispose` / `Symbol.asyncDispose`) for synchronous, callback, promise, and virtual file system (VFS) implementations of `fs.mkstemp` ([#67419](https://github.com/nodejs/node/pull/67419) · *Open*).
- **[Palo Alto Networks / Checkov](https://github.com/bridgecrewio/checkov)** — Mitigated CVE-2024-23342 (P-256 timing attack) by migrating external check verification to `cryptography` hazmat primitives with backward-compatible DER parsing ([#7822](https://github.com/bridgecrewio/checkov/pull/7822) · *Open*).

---

### Earlier Systems

- **[VulnScan](https://github.com/HimanshuJha-2005/vulnscan)** — Multithreaded network scanner in Java 21 using virtual threads for 13-probe protocol fingerprinting without OS thread exhaustion, with SQLite checkpoint resume, an SPI plugin engine, and SARIF output.
- **[ForgeCommerce](https://github.com/HimanshuJha-2005/ForgeCommerce)** — Spring Boot and PostgreSQL transactional backend enforcing client idempotency keys, `SELECT ... FOR UPDATE` pessimistic row locking, and ACID order state transitions.
- **[Continuum](https://github.com/HimanshuJha-2005/continuum)** — FastAPI + FalkorDB graph-anchored multi-agent context engine with live Cypher execution traces and a Cytoscape graph explorer.

---

### Stack

- **Languages:** Java 21, Python, C++, JavaScript / TypeScript, SQL, Bash
- **Runtimes & Frameworks:** Spring Boot, ByteBuddy, Node.js, FastAPI, Express
- **Storage & Infrastructure:** PostgreSQL, Redis, FalkorDB, SQLite, Docker, Linux
