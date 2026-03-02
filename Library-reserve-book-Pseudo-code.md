```
FUNCTION reserveBook(title, username)
  FOR each book in books
    IF book.title == title AND book.status == "Borrowed" AND book.reservedBy == "" THEN
       book.status = "Reserved"
       book.reservedBy = username
       RETURN true
    ENDIF
  ENDFOR
  RETURN false
END FUNCTION
```