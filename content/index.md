---
title: "Microservices Patterns — Map of Content"
author: Distributed Systems Architecture
tags:
  - architecture/microservices
  - software-design
  - distributed-systems
  - moc
reading_status: in-progress
---

# 🏗️ Microservices Patterns — Index & MOC

> *"Decompose by domain, decouple by asynchronous messaging, and design for failure."*

Welcome to the central hub for **Microservices Patterns & Distributed Systems Architecture**. This Map of Content organizes architectural patterns, data consistency mechanisms, and operational strategies into functional learning domains.

---

## 📊 Progress Tracker
- [ ] **Progress**: 0 / 42 patterns completed
- **Current Focus**: Service Decomposition & Domain Boundaries

---

## 🗂️ Map of Content by Architectural Domain

### 1. 📐 Decomposition & Service Boundaries
*Strategies for breaking monoliths into bounded contexts and modular services.*
- [ ] [[Microservices - Decompose by Business Capability]]
- [ ] [[Microservices - Decompose by Subdomain (DDD)]]
- [ ] [[Microservices - Strangler Fig Pattern (Migration Strategy)]]
- [ ] [[Microservices - Self-Contained Service Pattern]]
- [ ] [[Microservices - Service per Database Pattern]]

### 2. 🔌 Inter-Process Communication & Messaging
*Synchronous vs. asynchronous communication idioms and messaging semantics.*
- [ ] [[Microservices - Remote Procedure Call (gRPC vs REST)]]
- [ ] [[Microservices - Asynchronous Event-Driven Messaging]]
- [ ] [[Microservices - Transactional Outbox Pattern]]
- [ ] [[Microservices - Transaction Log Tailining]]
- [ ] [[Microservices - Polling Publisher Pattern]]
- [ ] [[Microservices - Idempotent Consumer Pattern]]

### 3. 🛡️ Data Management & Distributed Consistency
*Managing state, transactions, and queries across distributed databases.*
- [ ] [[Microservices - Saga Pattern (Choreography vs Orchestration)]]
- [ ] [[Microservices - Command Query Responsibility Segregation (CQRS)]]
- [ ] [[Microservices - Event Sourcing]]
- [ ] [[Microservices - API Composition Pattern]]
- [ ] [[Microservices - Two-Phase Commit (2PC) Pitfalls]]
- [ ] [[Microservices - Database per Service Isolation Rules]]

### 4. 🌐 Edge Access, Routing & API Management
*Managing external entry points, client aggregation, and traffic routing.*
- [ ] [[Microservices - API Gateway Pattern]]
- [ ] [[Microservices - Backend for Frontend (BFF) Pattern]]
- [ ] [[Microservices - Service Mesh (Data Plane & Control Plane)]]
- [ ] [[Microservices - Client-Side vs Server-Side Discovery]]
- [ ] [[Microservices - Externalized Configuration]]

### 5. ⚡ Fault Tolerance & Resilience
*Preventing cascading failures and ensuring high availability under stress.*
- [ ] [[Microservices - Circuit Breaker Pattern]]
- [ ] [[Microservices - Bulkhead Pattern]]
- [ ] [[Microservices - Rate Limiting & Throttling]]
- [ ] [[Microservices - Timeout and Retry with Exponential Backoff]]
- [ ] [[Microservices - Dead Letter Queue (DLQ) Handling]]
- [ ] [[Microservices - Graceful Degradation & Fallbacks]]

### 6. 🔍 Observability, Monitoring & Operations
*Gaining visibility into distributed transactions and service health.*
- [ ] [[Microservices - Distributed Tracing & Trace IDs]]
- [ ] [[Microservices - Log Aggregation & Centralized Logging]]
- [ ] [[Microservices - Health Check API Pattern]]
- [ ] [[Microservices - Application Metrics (Prometheus / OpenTelemetry)]]
- [ ] [[Microservices - Audit Logging Pattern]]
- [ ] [[Microservices - Distributed Lock Pattern]]

### 7. 🚀 Security, Testing & Deployment
*Securing identity across services, testing boundaries, and delivery.*
- [ ] [[Microservices - Access Token Pattern (OAuth2 / JWT Passing)]]
- [ ] [[Microservices - Consumer-Driven Contract Testing]]
- [ ] [[Microservices - Service Component Testing]]
- [ ] [[Microservices - Sidecar Pattern]]
- [ ] [[Microservices - Blue-Green & Canary Deployments]]
- [ ] [[Microservices - Service Template / Chassis Pattern]]

---

## 🧠 Master Syntheses & Architecture Tradeoffs
*Cross-pattern comparisons, decision frameworks, and anti-pattern guides.*

* [[Monolith vs Microservices Decision Matrix]]
* [[Distributed Data Consistency Patterns Cheat Sheet]]
* [[Microservices Anti-Patterns and Distributed Monolith Pitfalls]]