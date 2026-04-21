# Strategos: Hybrid & Distributed API Gateway

**Strategos** is a high-performance, hybrid API Gateway designed for modern distributed architectures. It bridges the gap between low-level network efficiency and complex application logic by orchestrating **Traefik Proxy** (Go-based) and **Spring Boot 4.x** (Java-based), optimized with **GraalVM Native Images**.

---

## 🏛 Architecture Overview

Strategos leverages a two-tier architecture to decouple traffic management from security and business logic, ensuring maximum throughput and minimal resource footprint.

### Core Components
- **Traefik Proxy (Edge Layer):** Acts as the primary entry point. It handles SSL termination, automated certificate management, and high-speed routing.
- **Spring Auth Service (Logic Layer):** A reactive microservice built on **Spring WebFlux**. It executes complex validations (JWT, Rate Limiting, Caching) without blocking I/O threads.
- **Redis (State Store):** Provides a high-speed, distributed persistence layer for global rate limiting counters and response caching.

---

## 🛠 Technology Stack

| Technology | Role | Key Benefit |
| :--- | :--- | :--- |
| **Traefik Proxy** | Edge Gateway | Native Go performance and seamless SSL handling. |
| **Java 25 / Spring Boot 4** | Business Logic | Robust ecosystem with a non-blocking reactive model. |
| **GraalVM (Native)** | Optimization | Microsecond startup times and drastically reduced RAM usage. |
| **Redis** | Persistence | Distributed state for consistent rate limiting across clusters. |
| **YAML** | Configuration | Declarative and version-controlled infrastructure as code. |

---

## 🔄 Request Lifecycle

The system utilizes the **Forward Auth** pattern to optimize performance and prevent unnecessary resource consumption.

1.  **Ingress & Filtering:** Traefik receives the request and applies initial *Header Filtering* to immediately discard malformed or unauthorized anonymous calls.
2.  **Forward Auth Mechanism:** Traefik forwards only the **Request Headers** (minimal payload) to the Spring Auth Service.
3.  **Security & Policy Enforcement:**
    * **JWT Validation:** Spring validates the token authenticity and claims.
    * **Distributed Rate Limiting:** Checks global limits stored in Redis (IP-based or User-based).
    * **Response Caching:** If a valid response exists in Redis, Spring triggers a "Short-Circuit" response.
4.  **Short-Circuit Execution:** If validation fails (401, 403, 429), the chain is terminated at the gateway level. The backend services are never touched, and Traefik closes the connection instantly.
5.  **Upstream Dispatch:** Upon successful validation, Traefik completes the routing by forwarding the full request to the target microservice.

---

## 🚀 Key Advantages

* **Hybrid Efficiency:** Combines the raw networking speed of Go with the sophisticated security logic of the Spring ecosystem.
* **Microsecond Latency:** By utilizing **GraalVM Native Images**, the Spring logic layer responds in microseconds, ensuring that the auth check does not become a bottleneck.
* **Global Scalability:** Unlike local in-memory solutions, Strategos uses Redis to synchronize rate limits and cache states across multiple gateway instances.
* **Resource Protection:** The "Header-Only" validation approach ensures that heavy request payloads are never buffered or processed until the user is fully authenticated.

---

## ⚙️ Configuration
Strategos is entirely configurable via **YAML** files, making it ideal for GitOps workflows, Kubernetes deployments, and CI/CD automation.
