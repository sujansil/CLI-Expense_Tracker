# CLI Expense Tracker

I made this small C program to practise structs, file I/O and a menu loop. It appends each expense as a category and an integer amount to `expenses.txt` in the current directory. The menu can list the saved entries and add up the amounts.

Compile and run it with a C compiler:

```sh
gcc -Wall -Wextra -o expense-tracker main.c
./expense-tracker
```

The file is created when you add your first expense. This is a learning project, so the storage format and input handling are basic: categories with spaces are not read back reliably, invalid numeric input is not handled, and there is no currency or date field. Keep a copy of `expenses.txt` if you want to keep your data.
