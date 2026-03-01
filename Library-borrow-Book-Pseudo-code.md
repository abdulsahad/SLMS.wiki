```
FUNCTION borrowBook(title, username)
  FOR each book in books
    IF book.title == title AND book.status == "Available" THEN
      book.status = "Borrowed"
      book.borrower = username
      RETURN true
    ENDIF
  ENDFOR
  RETURN false
END FUNCTION
```