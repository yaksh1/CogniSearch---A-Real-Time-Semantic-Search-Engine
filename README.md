# CogniSearch: A Real-Time Semantic Search Engine

**CogniSearch** is a high-performance semantic search engine designed to understand the *meaning* behind a user's query, not just the keywords. It leverages modern NLP models to convert text into vector embeddings and uses a real-time data pipeline to make new documents searchable in seconds.

This project moves beyond traditional keyword-based search to provide a more intuitive, human-like search experience for any large text-based dataset.

-----

## Core Features ✨

  * **Semantic Understanding**: Uses state-of-the-art `sentence-transformer` models to grasp the context and intent of a query.
  * **Real-Time Indexing**: Built on an Apache Kafka pipeline, new documents are automatically indexed and made searchable almost instantly.
  * **High-Performance Queries**: Utilizes a specialized vector database for ultra-fast similarity searches, ensuring low-latency responses.
  * **Scalable Microservice Architecture**: The indexing pipeline and query API are decoupled services, allowing them to be scaled independently.
  * **Simple REST API**: Easy to integrate with any application via a clean FastAPI-based interface.

-----

## Architecture

The system is composed of two primary workflows: a real-time **Indexing Pipeline** for ingesting data and a **Query Service** for handling user searches.

```ascii
+--------------------------------------------------------------------------+
|                        INDEXING PIPELINE (Real-Time)                       |
|                                                                          |
|  [ New Document ] -> [ Kafka Topic: documents-to-index ] -> [ Consumer ] |
|                                                                  |       |
|                                                                  v       |
|                                                     +--------------------+
|                                                     | Sentence Transformer|
|                                                     |  (AI Model)        |
|                                                     +--------------------+
|                                                                  |       |
|                                          (Generates Vector      v       |
|                                           Embedding)        [ Vector DB ]|
|                                                              (Pinecone,  |
|                                                               Weaviate)  |
+--------------------------------------------------------------------------+
          ^
          | (Stores Text & Vector)
          |
+--------------------------------------------------------------------------+
|                           QUERY SERVICE (API)                            |
|                                                                          |
| [ User Query: "How to...?" ] -> [ FastAPI Endpoint ]                      |
|                                         |                                |
|                                         v                                |
|                             +--------------------+                       |
|                             | Sentence Transformer|                      |
|                             |  (AI Model)        |                       |
|                             +--------------------+                       |
|                                         |                                |
|                 (Generates Query Vector)v                                |
|                                   [ Vector DB ] -> [ Returns Similar Docs] |
|                                         |                                |
|                                         v                                |
|                                   [ FastAPI Response ]                   |
|                                                                          |
+--------------------------------------------------------------------------+
```

-----

## Tech Stack 🛠️

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend API** | Python, FastAPI | To serve the real-time search queries. |
| **AI / NLP Model** | `sentence-transformers` | To convert all text into meaningful vector embeddings. |
| **Vector Database**| **Pinecone** (or Weaviate, Milvus) | Specialized database for storing and querying vectors. |
| **Data Streaming**| Apache Kafka | Creates the real-time pipeline for indexing new documents. |
| **DevOps** | Docker, Docker Compose | To containerize and orchestrate the entire application stack. |

-----

## Setup and Installation

### Prerequisites

  * **Docker** and **Docker Compose**
  * **Python** 3.10+
  * An account with a vector database provider (e.g., a free-tier API key from **Pinecone**).

### Installation Steps

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your-username/cognisearch.git
    cd cognisearch
    ```

2.  **Configure Environment Variables:**
    Create a `.env` file from the example. This is crucial for your API keys.

    ```bash
    cp .env.example .env
    ```

    Now, edit the `.env` file and add your credentials:

    ```env
    # Your Pinecone API Key and Environment
    PINECONE_API_KEY="YOUR_API_KEY_HERE"
    PINECONE_ENVIRONMENT="us-west1-gcp"

    # Kafka Configuration
    KAFKA_BOOTSTRAP_SERVERS="kafka:9092"
    ```

3.  **Build and Run the System:**
    Use Docker Compose to launch the entire stack.

    ```bash
    docker-compose up --build -d
    ```

    This command will start the FastAPI server, the Kafka indexing consumer, Kafka, and Zookeeper.

4.  **Bootstrap the Database (First Time Only):**
    Run the initial indexing script to populate your vector database with a starting dataset.

    ```bash
    python scripts/initial_index.py --file data/your_dataset.csv
    ```

-----

## API Usage

You can interact with the search engine via a simple POST request to the `/search` endpoint.

### Example Request

Here is an example using `curl`:

```bash
curl -X POST "http://localhost:8000/search" \
     -H "Content-Type: application/json" \
     -d '{
           "query": "products that are good for the environment",
           "top_k": 5
         }'
```

**Request Body:**

  * `query` (str): The natural language query you want to search for.
  * `top_k` (int, optional): The number of top results to return. Defaults to 10.

### Example Response

The API will return a list of matching documents with their content and a similarity score.

```json
{
  "results": [
    {
      "id": "doc_4815",
      "text": "Our new line of bamboo toothbrushes is fully biodegradable and made from sustainable materials...",
      "score": 0.912
    },
    {
      "id": "doc_1623",
      "text": "We've eliminated all plastic packaging from our supply chain, reducing our carbon footprint...",
      "score": 0.897
    }
  ]
}
```
