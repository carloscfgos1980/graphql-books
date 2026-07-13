# GraphQL Books API (Go + gqlgen)

A small GraphQL API built with Go and `gqlgen` for managing books and authors. It includes:

- Queries for listing books/authors and fetching a book by ID
- Mutation for creating a book
- Subscription for receiving `bookAdded` events
- In-memory seed data (no database required)

## Tech Stack

- Go `1.26.4`
- `github.com/99designs/gqlgen` `v0.17.73`

## Project Structure

- `server.go`: HTTP server and GraphQL handler setup
- `graph/schema.graphqls`: GraphQL schema
- `graph/resolver.go`: in-memory data store and seed data
- `graph/schema.resolvers.go`: resolver implementations

## Run Locally

1. Install dependencies:

```bash
go mod tidy
```

2. Start the server:

```bash
go run .
```

3. Open GraphQL Playground:

- `http://localhost:8080/`

4. GraphQL endpoint:

- `http://localhost:8080/graphql`

## Seed Data

The app starts with:

- Authors:
  - `author-1` Alan Donovan
  - `author-2` Katherine Cox-Buday
- Books:
  - `book-1` The Go Programming Language (2015)
  - `book-2` The Practice of Programming (1999)
  - `book-3` Introducing Go (2016)

## Example Operations

### Query all books

```graphql
query {
  books {
    id
    title
    year
    author {
      id
      name
    }
  }
}
```

### Query one book by ID

```graphql
query {
  book(id: "book-1") {
    id
    title
    year
    author {
      name
      books {
        title
        year
      }
    }
  }
}
```

### Query all authors

```graphql
query {
  authors {
    id
    name
    books {
      id
      title
    }
  }
}
```

### Create a book

```graphql
mutation {
  createBook(
    input: {
      title: "Concurrency in Go"
      year: 2017
      authorId: "author-2"
    }
  ) {
    id
    title
    year
    author {
      id
      name
    }
  }
}
```

### Subscribe to new books

```graphql
subscription {
  bookAdded {
    id
    title
    year
    author {
      id
      name
    }
  }
}
```

## Regenerate GraphQL Code

If you update `graph/schema.graphqls`, regenerate gqlgen files:

```bash
go run github.com/99designs/gqlgen generate
```
