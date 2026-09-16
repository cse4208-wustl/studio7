# Studio 7

## Function Pointers

In this studio, you will declare, initialize, and call pointers to functions.

## Collaboration

You may complete this studio individually or in a small group.

## Reference

If you need a refresher on the environment setup steps from the previous studios, see [Studio 0](https://github.com/cse4208-wustl/studio0).

## Exercises

Record your answers in `ANSWERS.md` as you work. Include the names of everyone who worked on the studio in your first answer, and number your responses so they are easy to match to the exercises.

1. List the names of the people who worked together on this studio.

2. SSH into `shell.cec.wustl.edu` using your WUSTL Key credentials, then use `qlogin` to log into one of the Linux Lab machines and confirm that the version of `g++` there is correct, as you did in [Studio 0](https://github.com/cse4208-wustl/studio0).

   Clone your `studio7` repo and work inside that cloned directory.

   In the `main` function of studio7.cpp, declare two variables of type `const char *` initialized with two different C-style string constants such as `"Hello, "` and `"World!"`.

   At the top of studio7.cpp, include the `<cstring>` header, which declares the standard functions that C++ provides for C-style strings.

   Write statements that:

   - print those C-style strings to standard output, clearly delimited with extra characters so it is easy to see where each string begins and ends
   - use `std::strlen` to print the length of each C-style string

   Compile and run your program. In your answers, show:

   - the code you wrote for this exercise
   - the output your program produced

3. In the `main` function, declare a pointer to a function that takes a `const char *` as its only parameter and returns a `std::size_t`.

   Initialize that pointer to point to `std::strlen`, and add new length-printing statements: instead of calling `std::strlen` directly they dereference the function pointer and call the function it points to. Due to operator precedence, you will need parentheses around the dereference.

   Compile and run your program, and confirm that you see the same output as in the previous exercise. In your answers, show the code that declares, initializes, and dereferences the function pointer.

4. At the top of studio7.cpp, include the `<cmath>` header.

   In `main`, declare a variable of type `float` and initialize it to a non-zero value.

   Declare two pointers to functions that each take a single `float` parameter and return a `float`. Initialize the first pointer to point to the `float` overload of `std::cos`, and the second to point to the `float` overload of `std::sin`.

   Output the value of the `float` variable and the result of dereferencing and calling the second pointer (the one pointing to `std::sin`) on the result of dereferencing and calling the first pointer (the one pointing to `std::cos`) with that variable. Chain the calls directly instead of storing the intermediate result in a separate variable.

   Compile and run your program. In your answers, show:

   - the code you wrote for this exercise
   - the output it produced

5. In `main`, declare a third pointer to function with a parameter type of `double` and a return type of `float`. Attempt to initialize this pointer to `std::cos`.

   Compile your program. In your answers, show:

   - the code you wrote for this exercise
   - the compiler error message you received
   - your explanation for why compilation failed

   Then comment out (or otherwise disable) the mismatched declaration so that the rest of your program compiles and runs again.

6. Above `main`, define a function named `applyFunction` that takes two parameters:
   - a `const char *` 
   - a pointer to a function that takes a `const char *` and returns a `std::size_t`. 

   Your `applyFunction` should return the result of calling the given function pointer on the given C-string.

   Instead of writing out the full pointer-to-function type for the second parameter, define a type alias for it using `typedef` and `decltype`:

   ```c++
   typedef decltype(strlen) *FuncPtr;
   ```

   Use `FuncPtr` as the type of `applyFunction`'s second parameter. In `main`, call `applyFunction`, passing one of the C-style strings from Exercise 2 and the function pointer you declared in Exercise 3. Compile and run your program.

   Now rewrite the alias using the `using` syntax instead:

   ```c++
   using FuncPtr = decltype(strlen) *;
   ```

   Compile and run your program again.

   In your answers, show the code you wrote for this exercise, including both versions of the alias.

## Deliverables

Commit and push all modified and added files to the repo.
