# SearchForge: Scalable Product Discovery and Ranking Engine

> A scalable product discovery and search platform built using Java, Elasticsearch/OpenSearch, PostgreSQL, and Redis to demonstrate information retrieval, indexing, filtering, relevance ranking, and search performance optimization.

## 1. Overview:

SearchForge is a product discovery engine designed to help users find relevant products efficiently.

The system supports full-text search, filtering, sorting, relevance ranking, and product availability checking.

It explores how modern search infrastructure separates transactional data storage from search indexing and retrieval.

## 2. Problem Statement:

A traditional relational database is suitable for structured transactional data, but complex search requirements can become difficult to optimize.

For example, an e-commerce application may need to support:

- Searching products by name and description.
- Filtering by category and price.
- Sorting by price or popularity.
- Ranking results by relevance.
- Checking product availability.
- Supporting fast repeated searches.

SearchForge explores how dedicated search engines improve these capabilities.

## 3. Core Features:

### Product Management
- Create products.
- Update product details.
- Manage categories.
- Manage product availability.

### Search:
- Full-text product search.
- Keyword matching.
- Multi-field search.
- Pagination.
- Search suggestions.

### Filtering and Sorting:
- Category filtering.
- Price range filtering.
- Brand filtering.
- Availability filtering.
- Sorting by price, popularity, and relevance.

### Ranking
- Text relevance scoring.
- Popularity-based ranking.
- Availability-based ranking.
- Configurable ranking rules.

### Performance
- Search indexing.
- Redis caching.
- Query optimization.
- Search latency measurement.

## 4. Technology Stack

| Category | Technology |
|---|---|
| Language | Java |
| Backend | Spring Boot |
| Search Engine | Elasticsearch / OpenSearch |
| Primary Database | PostgreSQL |
| Cache | Redis |
| ORM | Spring Data JPA |
| API Documentation | Swagger / OpenAPI |
| Testing | JUnit / Mockito |
| Containerization | Docker |
| Build Tool | Maven |

## 5. System Architecture

```mermaid
flowchart TD
    A[Client Application] --> B[Search API]
    B --> C[Search Service]

    C --> D{Cache Lookup}
    D -->|Cache Hit| E[Return Cached Results]
    D -->|Cache Miss| F[Elasticsearch / OpenSearch]

    F --> G[Ranking Engine]
    G --> H[Availability Service]
    H --> I[(PostgreSQL)]

    J[Product Management API] --> I
    I --> K[Indexing Pipeline]
    K --> F

    C --> L[(Redis Cache)]
```

## 6. Product Indexing Workflow

```mermaid
flowchart TD
    A[Create or Update Product] --> B[PostgreSQL]
    B --> C[Indexing Pipeline]
    C --> D[Transform Product Document]
    D --> E[Search Engine Index]
    E --> F[Product Available for Search]
```

The indexing pipeline should handle updates and deletions, and document how eventual consistency between PostgreSQL and the search index is managed.

## 7. Search Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant API as Search API
    participant R as Redis
    participant S as Search Engine
    participant G as Ranking Engine

    U->>API: Search query
    API->>R: Check cache
    alt Cache hit
        R-->>API: Cached results
    else Cache miss
        API->>S: Execute search query
        S-->>G: Matching products
        G-->>API: Ranked results
        API->>R: Cache response
    end
    API-->>U: Return products
```

## 8. Project Structure

```text
searchforge/
│
├── src/
│   ├── main/
│   │   ├── java/com/searchforge/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── product/
│   │   │   ├── search/
│   │   │   ├── ranking/
│   │   │   ├── indexing/
│   │   │   ├── cache/
│   │   │   ├── repository/
│   │   │   ├── dto/
│   │   │   └── exception/
│   │   └── resources/
│   │       └── application.yml
│   │
│   └── test/
│
├── docs/
│   ├── images/
│   │   ├── architecture.png
│   │   ├── indexing-flow.png
│   │   ├── search-flow.png
│   │   └── ranking-workflow.png
│   ├── architecture.md
│   ├── ranking-strategy.md
│   └── performance.md
│
├── docker-compose.yml
├── .env.example
├── .gitignore
├── pom.xml
└── README.md
```

## 9. API Design

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/v1/products | Create product |
| PUT | /api/v1/products/{id} | Update product |
| GET | /api/v1/products/{id} | Retrieve product |
| GET | /api/v1/search?q=phone | Search products |
| GET | /api/v1/search/suggestions?q=pho | Search suggestions |
| GET | /api/v1/products/categories | List categories |

Example search request:

```http
GET /api/v1/search?q=wireless+headphones&category=electronics&minPrice=1000&maxPrice=5000&sort=popularity
```

## 10. Implementation Roadmap

### Phase 1 — Product Backend
- Initialize Spring Boot.
- Configure PostgreSQL.
- Create product APIs.
- Implement category management.

### Phase 2 — Search Engine
- Run Elasticsearch or OpenSearch.
- Create product indexes.
- Define mappings.
- Index product documents.
- Implement full-text search.

### Phase 3 — Filtering and Sorting
- Implement category filters.
- Implement price filters.
- Implement sorting.
- Add pagination.

### Phase 4 — Ranking Engine
- Understand relevance scoring.
- Implement ranking rules.
- Combine relevance and popularity.
- Experiment with ranking weights.
- Evaluate ranking quality using test queries.

### Phase 5 — Redis Caching
- Cache repeated searches.
- Define cache expiration.
- Handle product update invalidation.
- Measure cache hit ratio.

### Phase 6 — Optimization
- Analyze search queries.
- Optimize mappings and indexes.
- Measure search latency.
- Test large product catalogs.
- Compare cached and uncached queries.

## 11. Search and Ranking Concepts

### Information Retrieval
Understand how search engines retrieve relevant documents from large datasets.

### Inverted Index
Understand how terms map to documents and how search engines use this structure to retrieve matches efficiently.

### Relevance Scoring
Study how text matching and scoring influence the order of search results.

### Ranking
Explore how relevance, popularity, availability, and other signals can be combined.

### Indexing
Understand how product data is transformed into searchable documents.

## 12. Testing Strategy

- Product API testing.
- Search query testing.
- Filtering and sorting tests.
- Ranking correctness tests.
- Index synchronization tests.
- Cache invalidation tests.
- Search performance tests.

## 13. Performance Metrics

Measure:

- Search response latency.
- Queries per second.
- Indexing throughput.
- Cache hit ratio.
- Search engine resource usage.
- Search relevance quality.
- Performance with different catalog sizes.

## 14. Engineering Concepts Demonstrated

- Information retrieval.
- Full-text search.
- Inverted indexes.
- Search indexing.
- Relevance scoring.
- Ranking algorithms.
- PostgreSQL.
- Redis caching.
- Query optimization.
- Eventual consistency.
- Search performance engineering.

## 15. Future Improvements

- Add autocomplete.
- Implement typo tolerance.
- Add synonym support.
- Introduce personalized ranking.
- Implement recommendation signals.
- Add asynchronous indexing using Kafka.
- Build a search analytics dashboard.

## 16. Learning Objectives

Understand how search engines index and retrieve information, how ranking systems determine relevance, and how search infrastructure is optimized for large product catalogs.

---

**Project Status:** In Development

**Author:** Your Name
