# Product Description Generator

FastAPI microservice for generating short, factual product descriptions for POS workflows. It uses an Ollama-hosted language model, search context, cached results, feedback history, and vector similarity to produce concise product descriptions suitable for inventory/product entry screens.

## Features

- Generate product descriptions with a 15-word factual style constraint.
- Expose HTTP endpoints for generation, feedback, and health checks.
- Consume and publish RabbitMQ messages for asynchronous description generation.
- Cache generated descriptions with Redis, with a local fallback path in the app.
- Enrich prompts with DuckDuckGo or Google Custom Search context.
- Store feedback, history, and similar examples to improve later generations.
- Run locally with Python or in Docker.

## Tech Stack

- Python 3.11
- FastAPI and Uvicorn
- Ollama via LangChain
- RabbitMQ
- Redis
- ChromaDB
- HuggingFace sentence embeddings

## Requirements

- Python 3.11+
- Ollama running locally or reachable over the network
- RabbitMQ
- Redis

For the default model, pull it before starting the service:

```bash
ollama pull llama3:8b-instruct-q8_0
```

## Setup

Create and activate a virtual environment:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create your local environment file:

```bash
cp .env.example .env
```

Update `.env` with your JWT secret and service URLs. If you use Google search, set `SEARCH_ENGINE=google` and provide `GOOGLE_SEARCH_API_KEY` plus `GOOGLE_SEARCH_CX`. Otherwise the default DuckDuckGo mode works without Google credentials.

Start the API:

```bash
python run.py
```

The service starts on `http://localhost:8001` with the default example config.

## API

Health check:

```bash
curl http://localhost:8001/health
```

Generate a product description:

```bash
curl -X POST http://localhost:8001/generate-description \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <jwt-token>" \
  -d '{"product":"Aarong dairy full cream milk 1L","force_refresh":false}'
```

Submit feedback:

```bash
curl -X POST http://localhost:8001/feedback \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <jwt-token>" \
  -d '{
    "product":"Aarong dairy full cream milk 1L",
    "description":"Full cream UHT milk in 1 liter carton",
    "rating":5,
    "comment":"Accurate and concise"
  }'
```

The same routes are also mounted under `/api/v1`.

## RabbitMQ Flow

On startup, the service connects to RabbitMQ and registers a `generate_description` handler. Incoming messages should include:

```json
{
  "requestId": "unique-request-id",
  "product": "Aarong dairy full cream milk 1L",
  "force_refresh": false,
  "jwt": "optional-jwt-token"
}
```

Responses are published to the `ai_tasks` exchange with the `description_responses` routing key.

## Docker

Build the image:

```bash
docker build -t product-desc-generator .
```

Create Docker environment config:

```bash
cp .env.docker.example .env.docker
```

Run the container:

```bash
docker run --env-file .env.docker -p 8001:8001 product-desc-generator
```

When running in Docker, make sure `redis`, `rabbitmq`, and `ollama` are reachable using the hostnames configured in `.env.docker`.

## Configuration

Important environment variables:

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | API port | `8001` in examples |
| `JWT_SECRET` | Secret used to validate JWT tokens | Required for real deployments |
| `RABBITMQ_URL` | RabbitMQ connection URL | `amqp://guest:guest@localhost:5672/` |
| `CACHE_REDIS_ENABLED` | Enable Redis cache | `True` |
| `REDIS_HOST` | Redis hostname | `127.0.0.1` |
| `SEARCH_ENGINE` | `duckduckgo`, `google`, or `mock` | `duckduckgo` |
| `OLLAMA_BASE_URL` | Ollama server URL | `http://localhost:11434` |
| `LLM_MODEL` | Ollama model name | `llama3:8b-instruct-q8_0` |
| `EMBEDDING_MODEL` | HuggingFace embedding model | `BAAI/bge-small-en-v1.5` |
| `CHROMA_DB_DIR` | Local ChromaDB path | `./data/chroma_db` |

## Project Structure

```text
app/
  api/v1/endpoints.py       HTTP routes
  core/                     auth, cache, RabbitMQ, feedback, history, vector store
  llm/generate.py           prompt and generation pipeline
  rabbitmq/handlers.py      async message handlers
  services/                 search provider implementations
run.py                      local development entrypoint
Dockerfile                  production container image
requirements.txt            pinned Python dependencies
minimal-requirements.txt    lighter dependency list
```

## Notes

- Do not commit `.env`, `.env.docker`, `data/`, virtual environments, or model caches.
- Generated databases and embeddings are stored under `data/` by default.
- The first startup may download embedding models and can take longer than later starts.
