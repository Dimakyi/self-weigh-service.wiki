# Self Weigh Service

**Weigh. Pay. Drop.**

A multi-airline backend prototype for an airport self-service luggage weighing and payment kiosk.

The platform supports airline-specific baggage rules, excess-weight pricing, transaction records, settlement accounting, tamper-evident audit records, airline statements and asynchronous business-event delivery.

> **Prototype notice:** The scale, payment processing and passenger verification are simulated. This project is not connected to a real airport, airline, payment gateway or passenger verification system.

## Welcome

Self Weigh Service explores how passengers could weigh their luggage and settle excess baggage fees before reaching an airline check-in counter.

The backend is designed around multiple airlines, each with its own baggage rules and collection arrangements. It records weighing transactions, tracks financial activity and provides a settlement history.

The system also uses a transactional outbox to reliably record business events alongside the database transactions that create them. A separate worker processes those events and delivers them to a Kafka-compatible broker.

## Start here

### Project overview

- **The problem** — The problem the service aims to address and the stakeholders involved.
- **How a bag flows** — The weighing, pricing, payment and bag-drop workflow.

### Core features

- **Pricing** — Airline-specific baggage allowances, weight limits and excess rates.
- [**Settlement ledger**](Settlement-ledger) — Collections, service fees, payouts and airline balances.
- **Audit log and waivers** — Audit records and authorised fee-waiver operations.
- **Statements and cash** — Airline statements and cash-reconciliation functionality.

### Platform and operations

- **Event outbox** — Event creation, claiming, retries and background processing.
- **Passenger verification (simulated)** — Demonstration passenger and flight-detail verification.
- **Keys and access** — Kiosk and administrator access controls.
- **Operations dashboard** — Planned operational visibility and monitoring.

### Project information

- **Roadmap** — Completed development phases and future improvements.
- **Decision log** — Important technical and product decisions.

*Documentation pages that are not yet available will be added as the Wiki develops.*

## Development roadmap

| Phase | Scope | Status |
|---|---|---|
| 0–1 | Weighing, pricing, payment and multi-airline rules | Built |
| 2 | Settlement ledger and collector settings | Built |
| 3–4 | Audit log, waivers, statements and reconciliation | Built |
| 5A | Transactional outbox and publisher foundation | Built |
| 5B | Business events, worker service, retries and dead-letter handling | Built |
| 5C | Kafka-compatible broker integration and event delivery | Built |
| 5D | Dead-letter visibility and requeue operations | Built |
| 5E | Operations dashboard | Planned |

## Current implementation

- The API and background worker run as separate services.
- Business events are written to the outbox in the same database transaction as the business action that creates them.
- The worker claims pending events using leases.
- Failed deliveries use configurable retry limits and exponential backoff.
- Events that exhaust their retry attempts are marked as dead-lettered.
- The worker publishes events to a Kafka-compatible Redpanda broker.
- Kafka messages contain an event ID, event type and payload. The event ID is used as the message key.
- Delivery uses an acknowledgement check. The design supports at-least-once delivery, so consumers should deduplicate events using their event IDs.
- PostgreSQL supports production-oriented database behaviour, while SQLite supports local development and testing.

## Project direction

The long-term goal is to explore a reliable airport baggage service that supports airline-specific baggage policies, transparent payments, accurate financial settlements and improved passenger processing.

Future research may explore **Smart Baggage Intelligence**, subject to appropriate screening equipment, aviation approvals, security procedures and human oversight.

---

*Self Weigh Service — prototype and development project.*