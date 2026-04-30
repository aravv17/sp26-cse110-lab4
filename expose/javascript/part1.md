1. values added:  20
2. final result:  20
3. Declaring a variable with var makes it so that they ignore code blocks making them function-scoped or global-scoped.
4. values added:  20
5. result isn't printed because the let declaration keeps it within the scope of the if statement, so it's not defined anywhere else.
6. TypeError: Assignment to constant variable. result is declared with const on line 5 making it read only which line 7 attemps to reassign. Line 7 throws error before reaching line 9 so it never executes.
7. Line 13 also never executes because of line 7. Also, result is out of scope so it wouldn't be defined anyways.