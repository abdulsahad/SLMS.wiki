```
FUNCTION returnBook(title)
  FOR each book in books
    IF book.title == title THEN
      book.status = "Available"
      book.borrower = ""
      IF book.reservedBy != "" THEN
        book.status = "Reserved"
        Notify reservedBy
      ENDIF
    ENDIF
  ENDFOR
END FUNCTION
```