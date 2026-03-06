
### Introduction
The testing strategy for the Smart Library Management System (SLMS) is designed to ensure that all the system's requirements and functionalities are working correctly. The testing process is centered on validating the essential system features such as book management, searching, borrowing, returning books, and interaction between different user roles in the system (Members, Librarians, Administrators).

## Testing Approach

### 1. Unit Testing
Unit testing focusing on testing every individual classes and functions independently, like:

- `Book` class
- `Library` class
- `User` classes (Member, Librarian, Admin)

Each function is tested to ensure that it performs the operation correctly.

### 2. Functional Testing
Functional testing verifies that the system features working according to the requirements, such as:

- Searching books
- Borrowing books
- Returning books
- Managing book records
- Managing user accounts

### 3. Boundary and Edge Case Testing
Edge cases are tested to ensure the system behaves correctly when unexpected inputs or situations occur.

Examples include:

- Borrowing a book that is already borrowed
- Searching for a book that does not exist
- Returning a book that was never borrowed
- Adding duplicate books

---

## Functional Test Cases

| Test Case ID | Module | Test Scenario | Input | Expected Output | Status |
|--------------|--------|--------------|-------|----------------|--------|
| TC01 | Book | Create a new book object | Title="C++ Programming", Author="Bjarne" | Book object created successfully | Pass |
| TC02 | Book | Retrieve book title | getTitle() | Correct title returned | Pass |
| TC03 | Book | Retrieve book author | getAuthor() | Correct author returned | Pass |
| TC04 | Book | Check default book status | New book created | Status = Available | Pass |
| TC05 | Library | Add a book | addBook(book1) | Book stored in library collection | Pass |
| TC06 | Library | Add multiple books | addBook(book1, book2) | Multiple books stored correctly | Pass |
| TC07 | Library | Search book by title | searchBook("C++ Programming") | Book details displayed | Pass |
| TC08 | Library | Search non-existing book | searchBook("Python") | "Book not found" message | Pass |
| TC09 | Library | Borrow available book | borrowBook("C++ Programming") | Book status changes to Borrowed | Pass |
| TC10 | Library | Borrow already borrowed book | borrowBook("C++ Programming") twice | System prevents second borrow | Pass |
| TC11 | Library | Return borrowed book | returnBook("C++ Programming") | Book status changes to Available | Pass |
| TC12 | Library | Return non-borrowed book | returnBook("Java Programming") | Error message displayed | Pass |
| TC13 | Library | Remove existing book | removeBook("C++ Programming") | Book removed successfully | Pass |
| TC14 | Library | Remove non-existing book | removeBook("Python") | Error message displayed | Pass |
| TC15 | User | Simulated user login | username + password | Access granted | Pass |
| TC16 | Member | Borrow limit validation | Borrow more than 5 books | Borrow request denied | Pass |
| TC17 | Member | View borrowed books | viewBorrowedBooks() | Borrowed books displayed | Pass |
| TC18 | System | Menu navigation | Select menu option | Correct function executed | Pass |
| TC19 | System | Invalid menu input | Input = 99 | Error message shown | Pass |
| TC20 | System | Exit application | Select Exit | Program terminates correctly | Pass |

---

## Edge Case Test Cases

| Test Case ID | Scenario | Input | Expected Result |
|---------------|---------|-------|----------------|
| EC01 | Empty book title | "" | System rejects invalid book |
| EC02 | Borrow from empty library | borrowBook() | Error message displayed |
| EC03 | Return book not in system | returnBook("Unknown") | Error message shown |
| EC04 | Duplicate book entry | Add same book twice | System prevents duplication |

---

## Test Coverage

The testing strategy covers the following major components:

### Book Class
- Book creation
- Attribute retrieval
- Status management

### Library Class
- Add book
- Remove book
- Search book
- Borrow book
- Return book

### User Interaction
- Menu operations
- Input validation
- Error handling

---

## Summary

A total of **20 functional test cases** and **4 edge test cases** were designed to validate the functionality of the Smart Library Management System. These tests ensure that the system performs reliably, handles incorrect inputs appropriately, and maintains correct book status updates throughout the library operations.