# 📚 Rust Library Management System

A simple library management system built with Rust, demonstrating ownership, borrowing, `Option`, `Result`, and error handling.

## Features

- Add a book to the library
- Borrow a book
- Prevent borrowing an already borrowed book
- Return a borrowed book
- Handle errors using custom error types

## Concepts Used

- Rust
- Structs
- Enums
- `impl` blocks
- Ownership
- Borrowing
- Mutable References
- `Option<T>`
- `Result<T, E>`
- Pattern Matching (`match`)
- `if let`
- Custom Error Handling

## Project Structure

```
.
├── src
│   └── main.rs
├── Cargo.toml
└── README.md
```

## Getting Started

### Clone the repository

```bash
git clone https://github.com/ShashankCargoRun/Library-Management-System-in-Rust.git
```

### Navigate to the project

```bash
cd Library-Management-System-in-Rust
```

### Run the project

```bash
cargo run
```

## Example Output

```text
Book added
Borrowed book: Book { title: "The Rust Book", author: "Steve Klabnik", is_available: false }
Borrowed book: AlreadyBorrowed
Book Returned Successfully!
Borrowed book: Book { title: "The Rust Book", author: "Steve Klabnik", is_available: false }
```

## Future Improvements

- Support multiple books using `Vec<Book>`
- Search books by title or author
- Remove books from the library
- Add a command-line interface (CLI)
- Store library data in a file or database


## License

This project is for learning and educational purposes.