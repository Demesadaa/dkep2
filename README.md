# Library Catalogue API Design (HATEOAS)

This repository contains the design document and OpenAPI definition for a
Library Catalogue REST API that targets Richardson Maturity Model Level 3
(HATEOAS).

## 1. Requirements

### Functional Requirements
- Catalogue Management: Users can browse books, authors, and categories.
- Search & Discovery: Filter books by author, category, or publication year.
- Member Interaction: Authorized members can view book details and availability.
- Admin Control: Administrators can add, update, or remove books and authors.

### Non-Functional Requirements
- Scalability: Pagination for all collection resources.
- Performance: Caching for static and semi-static data (e.g., categories).
- Security: JWT-based authentication for state-changing operations.
- Reliability: Standard HTTP status codes for errors.

## 2. Entity Model

### Book
- id
- title
- isbn
- published_date
- summary

### Author
- id
- first_name
- last_name
- biography

### Category
- id
- name
- description

## 3. REST API Design

### Richardson Maturity Model Level 3 (HATEOAS)
Responses include hypermedia links under `_links` to guide clients to related
resources and actions.

### Authentication & Errors
- JWT in `Authorization: Bearer <token>` header.
- Error format:

```json
{ "error": "Conflict", "message": "ISBN already exists", "status": 409 }
```

### Pagination & Filtering
All collections accept `page` and `size`:

`GET /books?authorId=123&page=1&size=10`

### Caching
- Cacheable: GET requests for books and categories use `ETag` and
  `Cache-Control: max-age=3600`.
- Non-Cacheable: POST, PUT, PATCH, and DELETE operations are not cached.

## 4. API Endpoints & Operations

| Method | Endpoint            | Description                         | Status Codes           | Caching |
|-------:|---------------------|-------------------------------------|------------------------|---------|
| GET    | /books              | List books (filtered, paginated)    | 200, 400               | Yes     |
| POST   | /books              | Create a new book                   | 201, 400, 401          | No      |
| GET    | /books/{id}         | Get book details + links            | 200, 404               | Yes     |
| PUT    | /books/{id}         | Replace book details                | 200, 400, 401, 404     | No      |
| DELETE | /books/{id}         | Remove a book                       | 204, 401, 404          | No      |
| GET    | /authors            | List all authors                    | 200                    | Yes     |
| GET    | /categories         | List all categories                 | 200                    | Yes     |

## 5. Sample Request & Response (HATEOAS)

Request: `GET /books/978-3-16`

Response:

```json
{
  "id": "978-3-16",
  "title": "Clean Architecture",
  "author": "Robert C. Martin",
  "status": "Available",
  "_links": {
    "self": { "href": "/books/978-3-16" },
    "author": { "href": "/authors/bob-martin" },
    "category": { "href": "/categories/software-engineering" },
    "reserve": { "href": "/books/978-3-16/reservations", "method": "POST" }
  }
}
```

## 6. Self-Evaluation Checklist

- Richardson Model: Level 3 applied via `_links`.
- Status Codes: Uses 201 (Created), 204 (No Content), 409 (Conflict).
- Pagination: Implemented on all collection resources.
- Authentication: JWT described with Bearer pattern.
- Caching: Defined using ETags for GET operations.

## OpenAPI Definition

The full Swagger/OpenAPI YAML is provided in `openapi.yaml`.
