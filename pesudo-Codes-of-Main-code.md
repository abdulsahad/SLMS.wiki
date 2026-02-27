```
START
  Initialize Library with 10 books
  Initialize Users:
    1 Admin
    1 Librarian
    3 Members

  DO
    Display Main Menu:
      1. Login
      0. Exit

    Read choice
    IF choice = 1 THEN
      Prompt username and password
      FOR each user in users
        IF login(username, password) is successful
          Call user.menu(library)  
          BREAK
        ENDIF
      ENDFOR
      IF no match THEN
        Print "Invalid credentials"
      ENDIF
    ENDIF

  WHILE choice != 0
END
```