# Library System

A comprehensive library management system demonstrating key design patterns in Java. This project showcases real-world application of design patterns including Singleton, Factory, Template Method, and Strategy patterns.

## Overview

The Library System allows users to borrow and return different types of books (Physical Books, E-Books, and Historical Books) from a library. The system manages book availability and applies different rules based on the book type and user status.

## Features

- **Multiple Book Types**: Support for Physical Books, E-Books, and Historical Books
- **User Management**: Support for different types of users with different borrowing rules
- **Book Inventory**: Track book availability and borrowing status
- **Borrowing & Returning**: Users can borrow and return books with validation
- **Responsive Book Types**: Different book types respond differently to borrowing actions

## Design Patterns Used

### 1. **Singleton Pattern** (LibraryService)
- Ensures only one instance of the library service exists throughout the application
- Provides global access to library operations
- Prevents multiple library instances from managing the same inventory

### 2. **Factory Pattern** (BookFactory)
- Creates different types of book objects without exposing creation logic
- Encapsulates the instantiation process
- Makes it easy to add new book types in the future

### 3. **Template Method Pattern** (Book Abstract Class)
- Defines the skeleton of the borrowing algorithm in the base class
- Allows subclasses to override specific steps via `onBorrow()` method
- The `borrowBook()` method performs common logic while leaving type-specific logic to subclasses

### 4. **Strategy/Interface Pattern** (Borrowable, Returnable)
- Defines contracts for borrowing and returning behavior
- Allows different implementations of borrowing logic
- Promotes loose coupling and high cohesion

## Project Structure

```
src/
├── Main.java                 # Entry point demonstrating library operations
├── LibraryService.java       # Singleton service managing the library
├── BookFactory.java          # Factory for creating different book types
├── Book.java                 # Abstract base class for all books
├── PhysicalBook.java         # Concrete implementation for physical books
├── EBook.java                # Concrete implementation for e-books
├── HistoricalBook.java       # Concrete implementation for historical books
├── User.java                 # User model (supports different user types)
├── Borrowable.java           # Interface for borrowing behavior
└── Returnable.java           # Interface for returning behavior
```

## Classes

### Book (Abstract)
- **Role**: Base class for all book types
- **Key Methods**:
  - `borrowBook(User user)`: Template method that checks availability and calls `onBorrow()`
  - `returnBook()`: Makes the book available again
  - `onBorrow(User user)`: Abstract method for type-specific borrowing logic

### BookFactory
- **Role**: Creates book instances
- **BookType Enum**: PHYSICAL, EBOOK, HISTORICAL
- **Method**: `create(BookType type, String title)` - Returns appropriate book instance

### LibraryService (Singleton)
- **Role**: Central service for library operations
- **Key Methods**:
  - `getInstance()`: Returns the singleton instance
  - `addBook(Book book)`: Adds a book to inventory
  - `borrowBook(String title, User user)`: Borrows a book by title
  - `returnBook(String title)`: Returns a book by title
  - `findBook(String title)`: Searches for a book

### User
- **Role**: Represents a library user
- **Attributes**: Name and membership status

### Interfaces
- **Borrowable**: Defines `borrowBook(User user)` contract
- **Returnable**: Defines `returnBook()` contract

## Usage Example

```java
// Get the library instance (Singleton)
LibraryService library = LibraryService.getInstance();

// Add books using Factory Pattern
library.addBook(BookFactory.create(BookFactory.BookType.PHYSICAL, "Harry Potter"));
library.addBook(BookFactory.create(BookFactory.BookType.EBOOK, "Lord of the Rings"));

// Create users
User john = new User("John", true);

// Borrow a book
library.borrowBook("Harry Potter", john);

// Return a book
library.returnBook("Harry Potter");
```

## Running the Project

Compile and run the Main class:
```bash
javac src/*.java
java -cp src Main
```

## Learning Outcomes

This project demonstrates:
- How to implement the Singleton pattern for shared resource management
- How to use Factory pattern to simplify object creation
- How to apply Template Method pattern for behavioral variations
- How to use interfaces to define contracts
- How to write clean, maintainable code with clear separation of concerns

## Future Enhancements

- Implement multi-threading for concurrent access
- Add book ratings and reviews
- Implement a reservation system for unavailable books
- Add persistence layer (database integration)
- Create a user authentication system
- Implement fine system for overdue books

## Author

Design Pattern Lab - ITI Training Program

## License

Educational Project
