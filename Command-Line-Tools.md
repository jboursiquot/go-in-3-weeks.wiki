In this section, we'll use what we've learned so far to build command line tools. We'll also introduce more advanced language constructs such as pointers, structs, and methods.

## Exercise 1: Working with arguments

Modify your program from Exercise 3 of the last section to take a file path as an argument. This should allow your program to read the contents of any text file and provide a summary of the characters found on each line.

### Objectives

1. Use an argument for the file to read (e.g. `go run main.go some-file.txt`).
2. Make use of the `os` package to work with arguments.
3. Exit the program with an error message if the file path provided is incorrect. Do not panic.
4. Exit the program if no file path is provided. Do not panic.

### What you need to know

1. [Command-Line Arguments](https://gobyexample.com/command-line-arguments)
2. [Exit](https://gobyexample.com/exit)

## Exercise 1.1: MIME Handling

User input can be unpredictable. You might get a binary file instead of the text file you're expecting, for example. 
How might you improve your program to ensure that the file you receive is indeed a text file? 

> Hint: Check the standard library for a package that might help with mime type detection.

### Objectives

1. Use a standard library package to detect the MIME type of the file you read.
2. Exit the program with an error message if you don't detect a text file.
3. Do not panic.

> Resource: [Golang MIME Type Handling](https://dev.to/sistoi/golang-mime-type-handling-3fnd)

## Exercise 2: Working with flags

Enhance your program so that it is able to work with either a command line flag (`-f`) or an environment variable of the name `FILE`. The flag should override the environment variable when present. If neither flag nor environment variable is provided, your program should exit cleanly with an error message indicating as much.

### Objectives

1. Exit the program with an error if neither file flag nor environment variable is provided.
2. In the case where both flag and environment variable are present, the flag should be used.
3. Make use of the `flag` package to work with flags.
4. Make use of the `os` package to read environment variables.

### What you need to know

1. [Command-Line Flags](https://gobyexample.com/command-line-flags)
2. [Environment Variables](https://gobyexample.com/environment-variables)

## Exercise 3: Working with Structs

In this exercise, we'll make use of structs and methods on our structs to track each proverb and its character counts.

### What you need to know

* [Structs](https://gobyexample.com/structs)
* [Methods](https://gobyexample.com/methods)

### Objectives

1. Create a `proverb` struct type that has a `line` attribute (of type string) and a `chars` attribute (of type `map[rune]int`).
2. Define a method `countChars()` on your `proverb` type whose job is to perform the same character counting you were doing previously. Your method should not return a `map[rune]int` but instead mutate the `chars` map attached to the proverb.
3. Define a (package-level) `newProverb(line string)` function (not a method on proverb) that takes in a proverb string and returns a pointer to a value of type proverb (i.e. `*proverb`). The returned proverb should be fully initialized with its characters already counted (hint: make use of the `countChars()` method when you initialize your proverb).
4. Create a new function named `loadProverbs` that accepts a valid file path parameter, loads all of the proverbs from the file specified, and returns a slice of pointer to `proverb` and an `error` (recall multi-value returns).
5. Change your program's output to iterate over each proverb in your list and output the character listing as we've done up to this point.

## Exercise 3.1: Incremental File Processing

So far, we've been reading the entire contents of our provebs text file into memory. In this exercise, you will instead
process the file one line at a time. Use the standard library's `bufio` package for this task.

### Objectives

1. Use the `bufio` package to scan the file one line at a time.
2. For each line, parse the contents into a value of `proverb` type.
3. Perform the above into a single function that returns a `[]proverb` given an argument of type `io.Reader`.

## Exercise 3.2: Strings as `io.Reader`

In the previous exercise, your function tasked with returning `[]proverb` accepted an argument of type `io.Reader`.
After opening the proverbs file, you read and sent in that value of type `*os.File` which satisfied the `io.Reader`
interface. Your function can also work with raw strings but you need to make them satisfy the same interface.

### Objectives

1. Use the `strings` package to convert raw string of proverbs (copy the contents of the proverbs file and create a
   constant to work with).
2. Call your function with your newly obtained `io.Reader`-compatible value without any changes to the function.
3. Your output should remain unchanged.

## Summary

In this section, you learned to work with command line arguments, flags, and environment variables to capture input from the environment in which your program is being executed.

You also learned about structs and methods that help you encapsulate related data together and using pointers to pass
references to them when other parts of your program need to access them.

Lastly, you learned how to leverage the `io.Reader` interface and the `bufio` package to add some flexibility into the
processing of your content.