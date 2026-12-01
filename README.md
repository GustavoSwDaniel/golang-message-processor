# golang-message-processor

This Go project is designed to generate recommendation metrics based on products that are purchased together. This worker is triggered by a message sent by the main system to RabbitMQ, which initializes the processing and creates new metrics or updates existing ones. This project is part of my final university project.

Este projeto em Go gera métricas de recomendação com base em produtos comprados em conjunto. O worker é acionado por uma mensagem enviada pelo sistema principal ao RabbitMQ, que inicia o processamento e cria ou atualiza as métricas. Faz parte do meu projeto final de graduação.

Status: academic/study project, not production.

## Architecture

```mermaid
flowchart LR
    M[Main system] -->|"{product_id}"| Q[(RabbitMQ queue<br/>name from QUEUE env)]
    Q --> W[recomendation worker<br/>Go]
    W -->|SELECT order_items| DB[(PostgreSQL)]
    W -->|UPDATE products.recomendations| DB
```

For each message the worker:

1. Reads `product_id` from the JSON body (`{"product_id": <int>}`).
2. Queries `order_items` for all orders containing that product and computes, for every other product in those orders, the percentage of those orders in which it also appears.
3. Stores the result as a JSON map (`product_id -> percentage`) in the `recomendations` column of the `products` table for that product.

The producer of these messages is not part of this repository (it belongs to the e-nowshop system, see the `e-nowshop-*` repositories).

## Tech stack

- Go 1.21 (`streadway/amqp`, `lib/pq`)
- RabbitMQ, PostgreSQL

## Project structure

```
recomendation/
  cmd/recomendation/main.go          entry point
  internal/infrastructure/rabbitmq/  connection and consumer
  internal/infrastructure/database/  PostgreSQL connection
  internal/orderItens/               co-purchase query
  internal/products/                 updates products.recomendations
  internal/dto/                      message and metric types
  pkg/config/config.go               environment configuration
```

## How to run

There is no Dockerfile or compose file. Configuration is read from environment variables:

- `RABBITMQ_URL`: AMQP connection URL
- `DATABASE_URL`: PostgreSQL connection string
- `QUEUE`: name of the queue to consume

The entry point is `recomendation/cmd/recomendation/main.go` (build with the Go toolchain). The queue must already exist; the worker does not declare it. The database must contain the `order_items`, `orders` and `products` tables used by the queries (schemas are defined in the e-nowshop projects).

## Queues

- Consumes the queue named by `QUEUE`; message format `{"product_id": <int>}`.

## Limitations

- Messages are auto-acknowledged and a malformed message or a failed query terminates the process (`log.Fatal`); there is no retry or dead-letter handling.
- Recommendations are recomputed on each message; there is no batching or caching.
- No tests.
