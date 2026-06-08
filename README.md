# OrderFlow QA

Backend-focused SDET portfolio project for API test automation.

OrderFlow QA is a staged Python/FastAPI project for testing a simple order management API with `pytest`.

The project starts with a small REST API and an in-memory repository, then gradually adds persistence, authentication, CI, E2E testing, performance testing, BDD-style scenarios, and event-driven testing.

## Purpose

This project is designed to demonstrate practical SDET skills, including:

* REST API test automation
* Backend workflow validation
* Negative and edge-case testing
* pytest fixture design
* Testable backend architecture
* Clear separation between implemented and planned features

The initial domain is a simple order workflow involving products, inventory, orders, order cancellation, and order event history.

## Tech Stack

| Area                             | Technology           |
| -------------------------------- |----------------------|
| Language                         | Python               |
| API framework                    | FastAPI              |
| API testing                      | pytest, httpx        |
| Storage                          | In-memory repository |
| Package / environment management | uv                   |

## Current Scope

The first phase focuses on API behaviour and pytest-based test design.

Planned initial endpoints:

```text
GET  /health
GET  /products
POST /products
POST /orders
GET  /orders/{order_id}
POST /orders/{order_id}/cancel
GET  /orders/{order_id}/events
```

Initial test focus:

* Product creation
* Order creation
* Inventory validation
* Order cancellation
* Order event history
* Negative API scenarios

## Running the Application

Instructions will be updated as the implementation progresses.

Planned command:

```bash
uvicorn app.main:app --reload
```

## Running Tests

Planned command:

```bash
pytest
```

## Roadmap

| Phase | Goal                                              | Status      |
| ----- | ------------------------------------------------- | ----------- |
| 1     | FastAPI + in-memory repository + pytest API tests | In progress |
| 2     | SQLite persistence                                | Planned     |
| 3     | Authentication and authorization                  | Planned     |
| 4     | PostgreSQL with Docker Compose                    | Planned     |
| 5     | GitHub Actions CI                                 | Planned     |
| 6     | Minimal UI + Playwright E2E tests                 | Planned     |
| 7     | k6 performance tests                              | Planned     |
| 8     | BDD-style Gherkin scenarios                       | Planned     |
| 9     | Kafka-based event testing                         | Future idea |
