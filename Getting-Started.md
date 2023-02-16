Our journey begins with setting up a project that we can use to review some basics, including constants vs variables, executable entry point (i.e. func main()), declarations and assignments, scope, imports, packages (library vs executable), standard library vs external dependencies, and more.

On this page:

* [Dive In!](#dive-in)
* [Development Environment Setup](#getting-started)
* [Looking Up Documentation](#looking-up-documentation)
* [Libraries vs Executables](#libraries-vs-executables)
* [Language Basics](#language-basics)

## Dive In!

We'll dive right in to experience working with Go through a simple program. We'll use the [Go Playground](https://play.golang.org) for this exercise to avoid getting bogged down by any local development setup issues (which we'll tackle next).

Copy the following code and paste it in a brand new Go Playground session (overwrite/clear out the default program):

```go
package main

import (
	"fmt"
	"github.com/jboursiquot/go-proverbs"
)

const location = "Remote"

var name string

func main() {

	name = "<your name>"
	from := `<where you're from>`
	var n int

	var proverb = "Undefined"
	if p, err := proverbs.Nth(4); err == nil {
		proverb = p.Saying
	}
	
	fmt.Printf("Hello, fellow %s Gophers!\n", location)
	fmt.Printf("My name is %s and I'm from %s.\n", name, from)
	fmt.Printf("By the time %d o'clock EST comes around, we'll know how to code in Go!\\n", n)
	fmt.Printf("Here's a Go proverb: %s\n", proverb)
	fmt.Println("Let's get started!")
}
```

### Instructor-led discussions:

- Constants vs variables
- Executable entry point (i.e. func main())
- Declarations and assignments
- Scope
- Packages (library vs executable)
- Imports (dependencies; how the playground treats dependencies)
- Using imports (e.g. `fmt`)
- Standard library vs external dependencies

## Development Environment Setup

Remember, you have lots of options to choose from for a development environment for this training. Web-based, full-featured editor options include:

- [O'Reilly interactive sandbox](https://learning.oreilly.com/interactive/?classification=sandbox-scenario)
- [GitHub Codespaces](https://github.com/codespaces)

The instructor uses [GitHub Codespaces](https://github.com/codespaces) which you can use free for a set number of hours every month (plenty to get through this training).

> The Free and Pro plans for personal accounts include free use of GitHub Codespaces up to a fixed amount of usage every month. See [pricing](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/about-billing-for-github-codespaces) details.

Follow the instructor's steps (live) to get your Go development environment setup:

1. Create a new repository (public or private) in you GitHub account (select the option to add a README and a .gitignore for Go)
2. Install the Go extension
3. Test your setup with the following program (a `main.go` at the root of your repo is fine) by opening up the built-in Terminal window and issuing a `go run main.go` command to see the output.

```go
package main

func main(){
  println("Hello Gophers!")
}
```

### Exercise 1: Hello Gopher

#### Action Steps

:one: In your workspace (as set up above), create a `cmd/hellogopher` folder.

:two: Add a `main.go` file to your `cmd/hellogopher` folder and type the following code listing into it.

> If you're still new to Go, resist the urge to copy-paste this code. It's best to type in the code to get used to writing Go code.

```go
package main

import (
	"fmt"
	"github.com/jboursiquot/go-proverbs"
)

const location = "Remote"

var name string

func main() {

	name = "<your name>"
	from := `<where you're from>`
	var n int

	var proverb = "Undefined"
	if p, err := proverbs.Nth(4); err == nil {
		proverb = p.Saying
	}
	
	fmt.Printf("Hello, fellow %s Gophers!\n", location)
	fmt.Printf("My name is %s and I'm from %s.\n", name, from)
	fmt.Printf("By the time %d o'clock EST comes around, we'll know how to code in Go!\\n", n)
	fmt.Printf("Here's a Go proverb: %s\n", proverb)
	fmt.Println("Let's get started!")
}

```

:three: Try to run the program.

```
$ go run cmd/hellogopher/main.go

```

> `go build` produces an executable that you can run locally. Want to learn about cross-platform builds? Go [here](https://github.com/golang/go/wiki/WindowsCrossCompiling).

Observe the error returned:

```
cmd/hellogopher/main.go:6:2: no required module provides package github.com/jboursiquot/go-proverbs; to add it:
        go get github.com/jboursiquot/go-proverbs
```

This tells us we do not have the imported `go-proverbs` project available locally. To retrieve it, we must first make our project module-aware. We'll have a whole section on Modules later on but for now, follow the following steps:

3️⃣ In your project's folder, issue the following command: `go mod init`. This creates a `go.mod` file that will now track your project's third-party dependencies. If you run into a "cannot determine module path for source directory..." error, use `go mod init hellogopher` where the `hellogopher` represents your project's module name.

4️⃣ Before we can run our project, we must retrieve its dependencies. Issue the following command: `go mod tidy`.

5️⃣ You are now ready to run your project: `go run cmd/hellogopher/main.go`

> `go run` builds, executes, then discards of the build artifact after execution.

6️⃣ After typing in this code and running it as is, take the following steps:

1. Set <your name> to your name.
2. Set <where you're from> to some city/state.
3. Noticed how the output of the program said 0 o'clock? Fix that by setting the variable n to an integer (e.g. 4 or 5).
4. Noticed the "\n" right before "Let's get started!"? Fix that escaped newline character.
5. Attempt to assign a new value to `location`. What happens and why do you think that is?
6. Run the program again and let's discuss the various concepts in Go introduced here.

### Instructor-led discussions:

- Packages (library vs executable)
- Imports (dependencies and your dev environment)
- Using imports (e.g. `fmt`)
- Standard library vs external dependencies in your dev environment

## Looking up documentation

Looking up package documentation is something you'll be doing often. [pkg.go.dev](https://pkg.go.dev/) has become the official place to discover packages and their documentation. You'll find both standard library and community packages indexed.

Other documentation sites you may come across:

- [golang.org/doc](https://golang.org/doc/) (Good general starting point)
- [golang.org/pkg](https://golang.org/pkg/) (Standard Library)

## Libraries vs Executables

There are two kinds of Go projects you create:

1. those meant to be built and executed as we saw in the exercise above
2. those meant to be imported and used within your executables as we saw with the `fmt` package being imported into our program

You will undoubtedly find yourself creating a lot of packages for use across projects. Let's get some practice creating them.

### Exercise 2: Create a Library

In this exercise, we'll create a package that is meant to be used as a library rather than an executable.

#### Action Steps

:one: Create a Go package named `stringutils` that exposes two behaviors: `Upper` and `Lower`. You may keep the package simple by leveraging an existing standard library package to do the heavy lifting.

:two: Make use of your new package `stringutils` in the `hellogopher` program from Exercise 1.

#### Success Criteria

1. Successfully import your `stringutils` (e.g. `github.com/username/stringutils`) package into your `hellogopher` project.
2. Successfully call on your package's behavior to perform an uppercase or lowercase of some string (e.g. `stringutils.Upper("some string")`).

Example output:

```
$ go run main.go
...
My name is JOHNNY and I'm from Haiti.
...
```

Feel free to use your own name and location here :wink:.

## Summary

In this section, we covered the following:

- Setting up our development environment of choice
- The Go toolchain's run and build commands
- How to look up Go package documentation
- The difference between library code and executable code
- Reviewed some of the building blocks of Go programming

Let's now turn our attention to some language basics we'll need to build on.