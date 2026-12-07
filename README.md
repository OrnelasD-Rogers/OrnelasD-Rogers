# Vinicius Ornelas

**Senior Full-Stack Software Engineer** | Java / Spring Boot · PostgreSQL · Flutter · React/TS | Brazil (Remote)

[LinkedIn](https://www.linkedin.com/in/vinicius-ornelas/) · [Organization (`unspoken-tech-org`)](https://github.com/unspoken-tech-org) · ornelaz95@gmail.com

I work across the boundary between backend systems, data integrity, and multi-platform clients that cannot always rely on a stable connection.

## Engineering shape

<table>
  <tr>
    <td valign="top" width="33%">
      <h3>Build</h3>
      Java 25 / Spring Boot 3.5<br>
      PostgreSQL 16 &amp; Flyway<br>
      Hybrid JPA &amp; Native JDBC<br>
      Flutter / Dart (Desktop &amp; Web)<br>
      React / TypeScript / Node.js<br>
      OpenAPI &amp; RFC 9457
    </td>
    <td valign="top" width="33%">
      <h3>Make it reliable</h3>
      Expand-and-contract schemas<br>
      RS256 JWT &amp; RBAC<br>
      Idempotency &amp; transactional writes<br>
      Testcontainers &amp; Maestro E2E<br>
      Fault-injection testing<br>
      Offline-first &amp; reverse sync
    </td>
    <td valign="top" width="33%">
      <h3>Operate</h3>
      Docker &amp; GitHub Actions<br>
      DevSecOps (Trivy, Spectral)<br>
      OTLP (Loki, Prometheus, Tempo, Grafana)<br>
      Automated DR (pgBackRest)<br>
      Self-hosted Tailscale / Caddy<br>
      Multi-repo AI governance
    </td>
  </tr>
</table>

## Selected system

### Eletroluk Workshop Management System

**Flutter Desktop & Web** ↔ **Java 25 / Spring Boot 3.5 API** → **PostgreSQL 16** *(verified by Maestro E2E · governed by `workshop-coord`)*

A live production platform operated daily by a 6-person appliance repair team. It replaced spreadsheet-based tracking with end-to-end workflows for customers, devices, service orders, quotes, WhatsApp notifications, and itemized payments.

Technical decisions I own in the system:

- **Hybrid persistence & zero-downtime schema evolution:** JPA for transactional writes and externalized native JDBC queries (`LATERAL JOIN`, `json_agg`) achieving **2.3× lower p50 latency** (34 ms vs. 77 ms, 1,362 req/s), paired with 25+ forward-only Flyway migrations including live *expand-and-contract* table splits.
- **Security & typed client contracts:** RS256 JWTs, device-bound hashed API keys, revocable opaque refresh tokens, RBAC, and RFC 9457 `ProblemDetail` errors consumed by a Flutter client (**140+ test files**, integer-cent `Money`, automated Windows installer releases).
- **DevSecOps, observability & disaster recovery:** Hardened CI (StepSecurity Harden Runner, Trivy, Spectral OpenAPI linting, Testcontainers 2.0), full OTLP telemetry (Loki 3, Prometheus 3, Tempo, Grafana), zero-downtime self-hosted deploys with rollback, and automated pgBackRest restore tests.
- **Deterministic E2E & disciplined AI-assisted delivery:** **70+ Maestro flows** across parallel `portless` workers, an HTTP fault-injection proxy (`502` / `403` / refresh failures), and `tmpfs` PostgreSQL — plus a public governance hub enforcing explicit human gates, wave code reviews, and CI-checked guardrails.

[**Backend API (`workshop_rest_api`)**](https://github.com/unspoken-tech-org/workshop_rest_api) · [**Frontend (`flutter-workshop-front`)**](https://github.com/unspoken-tech-org/flutter-workshop-front) · [**E2E Harness (`e2e-maestro`)**](https://github.com/unspoken-tech-org/e2e-maestro) · [**Governance (`workshop-coord`)**](https://github.com/unspoken-tech-org/workshop-coord)

## Where I have worked

**Yandeh**

Full-stack product engineering across a B2B catalogue platform: Java/Spring APIs, versioned PostgreSQL/Flyway migrations, React/TypeScript workflows, Node.js BFF aggregation, and Flutter mobile modules. Owned association and audit data integrity, role-aware authorization, SQLite migration, connectivity-aware retry, reverse synchronization, mission workflows, and production bottleneck investigation with Dynatrace.

**Independent product work (`unspoken-tech-org`)**

End-to-end architecture, delivery, and production operations of the Eletroluk platform — from database modeling and API boundaries to security, observability, full-stack E2E automation, and release engineering. Also maintain [`acer-nitro-ec`](https://github.com/OrnelasD-Rogers/acer-nitro-ec), a Linux C driver for Acer Nitro EC fan control.

## Open to

Remote roles from Brazil or relocation opportunities in the US and EU: **Senior Full-Stack Software Engineer**, **Senior Software Engineer**, and **Senior Java Backend Engineer**.
