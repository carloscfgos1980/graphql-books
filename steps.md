# STEPS

go get github.com/99designs/gqlgen@v0.17.73
go run github.com/99designs/gqlgen init
go run github.com/99designs/gqlgen generate

query {
  books {
    title
    year
    author {name}
  }
}

query {
  book (id: "book-1") {
    title
    year
    author {
      name
      books{
        title
        year
      }
    }
  }
}

mutation {
  createBook(input: {
    title: "Concurrency in Go"
    year: 2017
    authorId: "author-2"
  }) {
    id
    author {
      name
    }
  }
}