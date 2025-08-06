# Orders API

A simple RESTful API for managing orders, built with Go, Chi, and Redis.

## Features

- Create, retrieve, update, and delete orders.
- Paginated listing of orders.
- Graceful shutdown.

## Getting Started

### Prerequisites

- [Go](https://golang.org/doc/install) (version 1.22.2 or higher)
- [Redis](https://redis.io/topics/quickstart)

### Installation & Running

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Weab69/ordersApi.git
    cd ordersApi
    ```

2.  **Install dependencies:**
    ```bash
    go mod tidy
    ```

3.  **Run the application:**
    ```bash
    go run main.go
    ```
    The server will start on port 3000 by default.

## Configuration

The application can be configured using the following environment variables:

- `REDIS_ADDR`: The address of the Redis server (default: `localhost:6379`).
- `SERVER_PORT`: The port for the HTTP server (default: `3000`).

## API Endpoints

### Order

| Method   | Endpoint          | Description          |
| :------- | :---------------- | :------------------- |
| `POST`   | `/orders`         | Creates a new order  |
| `GET`    | `/orders`         | Lists all orders     |
| `GET`    | `/orders/{id}`    | Gets an order by ID  |
| `PUT`    | `/orders/{id}`    | Updates an order     |
| `DELETE` | `/orders/{id}`    | Deletes an order     |

#### Create Order

- **`POST /orders`**

  **Request Body:**
  ```json
  {
    "customer_id": "a8b8c8d8-e8f8-g8h8-i8j8-k8l8m8n8o8p8",
    "line_items": [
      {
        "item_id": "a1b2c3d4-e5f6-g7h8-i9j0-k1l2m3n4o5p6",
        "quantity": 1,
        "price": 100
      }
    ]
  }
  ```

#### Update Order Status

- **`PUT /orders/{id}`**

  **Request Body:**
  ```json
  {
    "status": "shipped"
  }
  ```
  or
  ```json
  {
    "status": "completed"
  }
  ```

## Project Structure

```
.
├── application/    # Application setup, configuration, and routing
├── handler/        # HTTP handlers for API endpoints
├── model/          # Data structures for the application
├── repository/     # Data access layer (Redis implementation)
├── .gitignore      # Git ignore file
├── go.mod          # Go module definition
├── go.sum          # Go module checksums
└── main.go         # Application entry point
```
