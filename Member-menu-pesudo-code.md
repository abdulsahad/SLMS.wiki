```
DO
  Display:
    1. Search Book
    2. Borrow Book
    3. Return Book
    4. Reserve Book
    0. Logout

  Read choice

  SWITCH choice
    CASE 1: 
      Prompt keyword
      Call library.searchBook(keyword)
    CASE 2:
      IF borrowedBooks.size < MAX_BORROW THEN
         Search book title
         IF library.borrowBook(title, username) SUCCESS THEN
            Add book to borrowedBooks
            Print "Borrowed successfully"
         ELSE
            Print "Book not available"
         ENDIF
      ELSE
         Print "Borrow limit reached"
      ENDIF
    CASE 3:
      Prompt book title
      Call library.returnBook(title)
      Remove book from borrowedBooks
      Print "Returned successfully"
    CASE 4:
      Prompt book title
      IF library.reserveBook(title, username) SUCCESS THEN
         Print "Reserved successfully"
      ELSE
         Print "Cannot reserve book"
      ENDIF
  END SWITCH
WHILE choice != 0
```