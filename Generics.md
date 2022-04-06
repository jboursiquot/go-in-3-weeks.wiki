Starting with version 1.18, Go supports the concept of generic programming through type parameterization. Let's see how this feature enables us to write generic functions that can work with multiple types.

## Before Generics

We have need of a function that can accept a list of numbers and return their sum. Our requirements include the need to support both integer and floating point numbers.

To take advantage of the compiler's type checks, we implement two functions, one for each kind of number.

```go
func sumInts(numbers []int) int {
	var s int
	for _, n := range numbers {
		s += n
	}
	return s
}

func sumFloats(numbers []float32) float32 {
	var s float32
	for _, n := range numbers {
		s += n
	}
	return s
}
```

While these functions solve our problem for the most part, we can observe a great deal of duplication between them. We can try to refactor these functions into a single one by using the `interface{}`.

```go
func sum(numbers []interface{}) interface{} {
	var s float32
	for _, n := range numbers {
		switch n.(type) {
		case int:
			s += float32(n.(int))
		case float32:
			s += n.(float32)
		default:
			fmt.Printf("unsupported type: %T\n", n)
			continue
		}
	}
	return s
}
```

The version with the `interface{}` suffers from a couple of problems. The first is the lack of type safety that `interface{}` brings with it since the compiler can no longer check the types of values with which we're invoking the function. The second problem is that supporting additional types (e.g. float64) now means adding another case to our type switch. We must also take care of ignoring the types we don't support. Overall, we spend a lot of time doing type-handling within the body of the function ourselves. Surely there's a better way. Enter Generics.

## Type Parameters

We can refactor our `sum` function to be generic using "type parameters", a feature introduced in Go version 1.18. Type parameters allow you to omit explicit concrete types declarations and still have compile time checks, something you couldn't do with `inteface{}`. Let's see what the syntax looks like.

```go
func sum[T int | float32](numbers []T) T {
	var s T
	for _, n := range numbers {
		s += n
	}
	return s
}
```

The list of types specified in the square brakets following the function identifier are the type parameters that the function supports, mainly `int` and `float32`. `T` is the conventional name used to indicate the type that the compiler will ultimately be checking when you invoke the function. `T` is used as part of the function's signature, mainly to indicate that we'll pass in a list of numbers of type `T`.

```go
	result := sum[int]([]int{1, 2, 3})
	fmt.Printf("sum(%v) = %v\n", ints, sumg) //sum([1 2 3]) = 6
```

Since Go can infer the type you are invoking the function with, you can omit the type list when calling the function.

```go
	result := sum([]int{1, 2, 3})
	fmt.Printf("sum(%v) = %v\n", ints, sumg) //sum([1 2 3]) = 6
```

## Type Constraints
Let's take another look at our generic `sum` function:

```go
func sum[T int | float32](numbers []T) T {
	var s T
	for _, n := range numbers {
		s += n
	}
	return s
}
```

We can think of the parameter list `[T int | float32]` as a set of constraints we place on the possible types we're allowed to send in when we invoke the function. Go lets us declare these constraints more readably by taking advantage of interfaces.

```go
type numeric interface{
	int | float32
}

func sum[T numeric](numbers []T) T {
	var s T
	for _, n := range numbers {
		s += n
	}
	return s
}
```

Type `numeric` is an interface with a type list built into it and usable by our `sum` function. This makes extending the list of supported types simple as well. If one day we needed to support `float64`, we'd simply add it to the type list.

```go
type numeric interface{
	int | float32 | float64
}
```

## Using Predeclared Identifiers

As the use of generics starts to spread, best practices and patterns will also emerge. There are common sets of interfaces that the Go standard library makes available today for use, including the predeclared `comparable` constraint.

```go
TODO
```

As more use cases come up, Go will standardize certain constraints like we see early signs of in the form of the `golang.org/x/exp/constraints` package.

We can refactor our type constraint to use the `constraints` package. 

```go
import "golang.org/x/exp/constraints"

type numeric interface{
	constraints.Integer | constrainst.Float
}
```

Looking at the standard library's definition of `constraints.Integer` we see that it uses two other interfaces, `Signed` and `Unsigned`:

```go
type Integer interface {
	Signed | Unsigned
}

type Signed interface {
	~int | ~int8 | ~int16 | ~int32 | ~int64
}

type Unsigned interface {
	~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr
}
```

Using `constraints.Integer` in our own type constraint lets us take advantage of a standard definition across package boundaries.

There's one more thing to call out here as well. Did you notice the tilde (`~`) in front of some of the concrete types used in the parameter lists? It's a new symbol used to inform the compiler that we're okay with our concrete types being used as underlying types and is refered to as an "approximation element." Here's what that translates to:

```go
type numeric interface{
	~int | ~float32
}

type customNumber int

func sum[T numeric](numbers []T) T {
	var s T
	for _, n := range numbers {
		s += n
	}
	return s
}

func main() {
		numbers := []customNumber{1, 2, 3}
		fmt.Printf("sum(%v) = %v\n", numbers, sum(numbers)) //sum([1 2 3]) = 6 
}
```

In the above program we modify our `numeric` type constraint to include approximations for the `int` and `float32` types, thereby allowing any custom type that uses these builtin types as their underlying type to satisfy the type constraint. 

Our `customNumber` custom type, using `int` as its underlying type, is allowed to be used as a valid type for calling on `sum`.

## Interface alias

Go 1.18 also introduces an alias for `interface{}` called `any` and just like `interface{}`, it carries no type information.

In other words, we could refactor our original `sum` function that uses `interface{}` like so:

```go
func sum(numbers []any) any {
	var s float32
	for _, n := range numbers {
		switch n.(type) {
		case int:
			s += float32(n.(int))
		case float32:
			s += n.(float32)
		default:
			fmt.Printf("unsupported type: %T\n", n)
			continue
		}
	}
	return s
}
```

The `any` type is likely to be used beyond just writing polymorphic functions, obviously. It's arguably more readable than seeing `interface{}` as you go through code so it's a small but welcomed addition to the language.

## Exercise 1

Now that you understand the basics of writing generic functions in Go, it's time to try it for yourself.

Your task is to write a program that 

## Summary

In this section you learned about writing generic functions, how to constrain the types they support, and some of the nuances you need to be aware of when declaring and accepting types.