# Go

- [About](#about)
- [Use](#use)
- [Example](#example)
- [Variables](#variables)
- [Zero values](#zero-values)
- [Printing values](#printing-values)
- [Store printed values](#store-printed-values)
- [Multiple lines](#multiple-lines)
- [Retrieve user input](#retrieve-user-input)
  - [Scan](#scan)
  - [bufio](#bufio)
- [Functions](#functions)
  - [Functions as parameters](#functions-as-parameters)
  - [Functions as return values](#functions-as-return-values)
- [If statement](#if-statement)
- [Switch statement](#switch-statement)
- [For loop](#for-loop)
  - [break](#break)
  - [continue](#continue)
  - [Loops on arrays and maps](#loops-on-arrays-and-maps)
- [Interact with files](#interact-with-files)
  - [Write to files](#write-to-files)
  - [Write to files in JSON format](#write-to-files-in-json-format)
  - [Read from files](#read-from-files)
- [Packages](#packages)
- [Pointers](#pointers)
- [Structs](#structs)
  - [Add a method to a struct](#add-a-method-to-a-struct)
- [Interface](#interface)
  - [Any type](#any-type)
  - [Type switches](#type-switches)
- [Type checking](#type-checking)
- [Generics](#generics)
- [Arrays](#arrays)
  - [Slices](#slices)
  - [Dynamic arrays](#dynamic-arrays)
  - [Unpacking values](#unpacking-values)
- [Map](#map)
- [Make function](#make-function)
- [Goroutines](#goroutines)

## About

Go is a statically typed, compiled programming language designed for simplicity and efficiency. It was created at Google in 2007 and has since gained popularity for its performance, ease of use, and strong support for concurrent programming.

## Use

Go is commonly used for building web servers, network tools, and other applications that require high performance and scalability. It is also popular for command-line tools thanks to its simplicity and its single-binary builds.

## Example

A simple Go program that prints "Hello, World!" to the console:

```go
package main

import "fmt"

func main() {
  fmt.Println("Hello, World!")
}
```

To run this program, save it to a file called `hello.go`, then run:

```bash
go run hello.go
```

This compiles and executes the program, and prints "Hello, World!" in the terminal.

## Variables

- **var** => the value can be updated
- **const** => the value **cannot** be changed

Using **var**:

```go
var age int = 54
// or the shorter version (only inside functions)
age := 54 // here the type is inferred and cannot be written manually

age = 78 // age is updated
```

Using **const**:

```go
const age int = 54

age = 43 // => COMPILE ERROR: cannot assign to age
```

Several variables can be declared on the same line:

```go
var age, size, weight float64 = 12, 2, 34
// or shorter (but here the type is inferred as int, not float64)
age, size, weight := 12, 2, 34
```

## Zero values

If no value is explicitly set, **Go** assigns a **zero value**:

- int => 0
- float64 => 0
- string => ""
- bool => false
- pointers, slices, maps, functions, interfaces => nil

```go
var age int // age will be 0 by default
```

## Printing values

To print values in the terminal, import the **fmt** package first:

```go
import "fmt"
```

- `Print()` => prints the operands (adds spaces only between operands that are not strings)
- `Printf()` => prints a formatted string, using verbs like `%v` (any value), `%d` (integer), `%s` (string), `%.2f` (float with 2 decimals)
- `Println()` => always adds spaces between operands and appends a new line

```go
package main

import "fmt"

func main() {
  const name, age = "Kim", 24

  fmt.Print(name, " is ", age, " years old\n") // => Kim is 24 years old
  fmt.Printf("%v is %v years old\n", name, age) // => Kim is 24 years old
  fmt.Println(name, "is", age, "years old")     // => Kim is 24 years old
}
```

Add a line break with `\n`.

## Store printed values

Use the **Sprint()**, **Sprintf()**, **Sprintln()** functions to store the formatted text in a variable instead of printing it:

```go
package main

import "fmt"

func main() {
  const name, age, nationality = "Kim", 24, "Elf"

  formattedValue := fmt.Sprint(name, " is ", age, " years old")      // => Kim is 24 years old
  secondFormattedValue := fmt.Sprintf(" and is an %v\n", nationality) // => " and is an Elf\n"

  fmt.Print(formattedValue, secondFormattedValue) // => Kim is 24 years old and is an Elf
}
```

## Multiple lines

Use backticks (raw string literal) to output multiple lines. The text is printed exactly as written, including line breaks and indentation:

```go
package main

import "fmt"

func main() {
  fmt.Print(`
This is a rather
long line...
bla bla bla bla....
`)
}
```

## Retrieve user input

- [Scan](#scan)
- [bufio](#bufio)

### Scan

Use the **Scan** function from the **fmt** package to get the user input. It needs a **pointer** (`&`) to the variable it fills:

```go
package main

import "fmt"

func main() {
  fmt.Println("What is your name?")
  var userName string
  fmt.Scan(&userName)

  fmt.Print(userName) // will output the name entered by the user
}
```

### bufio

**Scan** stops at the first space, so it can't read a full sentence.  
To read a whole line, use the **bufio** package:

```go
import (
  "bufio"
  "fmt"
  "os"
  "strings"
)

func getUserContent() string {
  fmt.Print("Tell me about you: ")
  reader := bufio.NewReader(os.Stdin)
  text, err := reader.ReadString('\n') // reads until the user presses Enter

  if err != nil {
    return ""
  }

  text = strings.TrimSpace(text) // removes the "\n" (and "\r" on Windows)

  return text
}
```

## Functions

A function is declared with the **func** keyword:

```go
func printSomething() {
  fmt.Print("Something")
}
```

Function parameters **must be typed**:

```go
func printAnything(text string) { // here the parameter is of type string
  fmt.Print(text)
}
```

A function can **return** a value. **The return value must also be typed**:

```go
func add(num1, num2 int) int { // both parameters and the return value are of type int
  return num1 + num2
}
```

Named return value:

```go
func add(num1, num2 int) (result int) { // the return value is named "result"
  result = num1 + num2

  return // no need to write the variable: Go returns the named return value
}
```

A function can return **multiple values** (often a value and an error):

```go
func divide(a, b float64) (float64, error) {
  if b == 0 {
    return 0, errors.New("cannot divide by zero")
  }
  return a / b, nil
}

result, err := divide(10, 2)
```

### Functions as parameters

```go
func main() {
  numbers := []int{1, 2, 3, 4}
  doubled := transformNumbers(&numbers, double)
  tripled := transformNumbers(&numbers, triple)

  fmt.Println(doubled) // [2 4 6 8]
  fmt.Println(tripled) // [3 6 9 12]
}

// a custom type for functions that take an int and return an int
type transformFn func(int) int

func transformNumbers(numbers *[]int, transform transformFn) []int {
  dNumbers := []int{}
  for _, number := range *numbers {
    dNumbers = append(dNumbers, transform(number))
  }

  return dNumbers
}

func double(number int) int {
  return number * 2
}

func triple(number int) int {
  return number * 3
}
```

### Functions as return values

```go
type transformFn func(int) int

func double(number int) int {
  return number * 2
}

func triple(number int) int {
  return number * 3
}

func getFunction(numbers *[]int) transformFn {
  if (*numbers)[0] == 1 { // dereference the pointer before accessing an index
    return double
  }
  return triple
}

func main() {
  numbers := []int{1, 2, 3, 4}
  moreNumbers := []int{4, 5, 6}

  transformFn1 := getFunction(&numbers)     // will return the double function
  transformFn2 := getFunction(&moreNumbers) // will return the triple function

  fmt.Println(transformFn1(10)) // 20
  fmt.Println(transformFn2(10)) // 30
}
```

## If statement

Use the **if** keyword to implement a condition (no parentheses needed around the condition):

```go
someCondition := true
someOtherCondition := false

if someCondition {
  // Do something
} else if someOtherCondition {
  // Do something else
} else {
  // This is the default action
}
```

## Switch statement

**switch** is an alternative to long **if/else** chains. Unlike JavaScript, there is no need for `break`: only the matching case runs.

```go
fmt.Print("Enter your age: ")
var userAge int
fmt.Scan(&userAge)

// switch on a value
switch userAge {
case 18:
  fmt.Println("You just became an adult!")
case 30, 40, 50: // several values in one case
  fmt.Println("Happy round birthday!")
default:
  fmt.Println("Nothing special this year.")
}

// switch with conditions (like if/else)
switch {
case userAge < 18:
  fmt.Println("Minor")
case userAge >= 65:
  fmt.Println("Senior")
default:
  fmt.Println("Adult")
}
```

## For loop

The keyword **for** is the only loop available in Go:

```go
for {
  // this is an infinite loop as no condition is declared
}

for i := 0; i < 2; i++ {
  // this loop will run twice
}

count := 0
for count < 3 { // a "while" loop
  count++
}
```

### break

Use the **break** keyword to end the loop:

```go
someCondition := true

for i := 0; i < 2; i++ {
  if someCondition {
    fmt.Print("End of the loop")
    break // here the loop will end
  }
}
```

### continue

Use the **continue** keyword to go to the next iteration of the loop:

```go
someCondition := true

for i := 0; i < 2; i++ {
  if someCondition {
    fmt.Print("Skipping this iteration")
    continue // the loop goes to the next iteration without running the rest of the code
  }

  // The following code will not run
  fmt.Print("something to print")
}
```

### Loops on arrays and maps

Use **range** to loop over an array, a slice or a map:

```go
userNames := []string{"Peter", "Steve", "Natasha"}

for index, value := range userNames {
  fmt.Println(index) // 0, 1, 2
  fmt.Println(value) // "Peter", "Steve", "Natasha"
}

websites := map[string]string{"Google": "google.com", "AWS": "aws.com"}

for key, value := range websites {
  fmt.Println(key, value) // the order of a map is not guaranteed
}

// use "_" to ignore the index or the key
for _, value := range userNames {
  fmt.Println(value)
}
```

## Interact with files

Use the **os** package to access files.

- [Write to files](#write-to-files)
- [Write to files in JSON format](#write-to-files-in-json-format)
- [Read from files](#read-from-files)

### Write to files

```go
import "os"

func writeToFile(text string) error {
  // os.WriteFile(fileName, data as bytes, permission)
  return os.WriteFile("file-name.txt", []byte(text), 0644)
}
```

### Write to files in JSON format

```go
import (
  "encoding/json"
  "os"
)

func writeToFileInJson(value any) error {
  data, err := json.Marshal(value) // converts the value to JSON (as bytes)

  if err != nil {
    return err
  }

  return os.WriteFile("name-of-file.json", data, 0644)
}
```

> Only the **exported** (capitalized) fields of a struct are converted to JSON. Use tags to rename them: `` Name string `json:"name"` ``.

### Read from files

```go
import "os"

func readFromFile() (string, error) {
  data, err := os.ReadFile("file-name.txt") // returns the content as bytes

  if err != nil {
    return "", err // e.g. the file doesn't exist
  }

  return string(data), nil
}
```

## Packages

**Code** can be **split** across multiple files and folders using **packages**.

Files located in the same folder must use the same package:

```go
// main.go
package main

import "fmt"

func main() {
  greeting := getGreeting() // this function is located in the greeting.go file next to main.go
  fmt.Print(greeting)       // will output "What's up bro?"
}
```

```go
// greeting.go (same folder)
package main

func getGreeting() string {
  return "What's up bro?"
}
```

> Run all the files of the folder with `go run .` (`go run main.go` would not see greeting.go).

To create a separate package, create a folder with the name of the package, e.g. `greet`, and make sure the project is a module:

```bash
go mod init example.com/hello
```

Then import the package with the module path followed by the folder name:

```go
// main.go
package main

import (
  "example.com/hello/greet"
  "fmt"
)

func main() {
  const name = "Peter"
  greeting := greet.GetGreeting(name) // prefix the function with the package name
  fmt.Print(greeting)                 // will output "What's up Peter?"
}
```

```go
// greet/greeting.go
package greet // the package name matches the folder name

func GetGreeting(name string) string { // the function must be Capitalized to be exported
  return "What's up " + name + "?"
}
```

## Pointers

A pointer holds the **address** of a value in memory, e.g. the address of a variable's value.

```go
package main

import "fmt"

func main() {
  age := 32 // Go stores the value 32 in memory, at a specific address

  // Use the & symbol to get the address:
  agePointer := &age     // here Go does not copy the value
  fmt.Println(agePointer) // will output something like 0xc000012345

  // Use the * symbol to dereference the pointer (read the value)
  fmt.Println(*agePointer) // will output 32
}
```

Pointers allow a function to **modify** the original variable instead of a copy:

```go
func makeOlder(age *int) {
  *age = *age + 1 // updates the value stored at that address
}

age := 32
makeOlder(&age)
fmt.Println(age) // 33
```

## Structs

A struct gathers data into a single entity:

```go
package main

import (
  "errors"
  "fmt"
)

// Declaring a struct
type user struct {
  name       string
  age        int
  profession string
  skill      string
}

// Creating a user (a "constructor" function, named newX by convention)
func newUser(name string, age int, profession string, skill string) (user, error) {
  if name == "" || age <= 0 || profession == "" || skill == "" {
    return user{}, errors.New("invalid input")
  }

  return user{
    name:       name,
    age:        age,
    profession: profession,
    skill:      skill,
  }, nil
}

func main() {
  peter, err := newUser("Peter", 21, "journalist", "sticks to walls")

  if err != nil {
    fmt.Println(err)
    return
  }

  fmt.Println(peter.name) // Peter
}
```

### Add a method to a struct

Declare a function and add the struct (the **receiver**) between the `func` keyword and the function name:

```go
func (u user) outputUserDetails() {
  fmt.Println(u.name, u.age, u.profession, u.skill)
}

// Then call the method on a struct value
peter.outputUserDetails()
```

Use a **pointer receiver** when the method needs to modify the struct (otherwise it works on a copy):

```go
func (u *user) birthday() {
  u.age++
}

peter.birthday() // peter.age is now 22
```

## Interface

An **interface** defines a set of methods. Any type that has those methods automatically satisfies the interface (there is no `implements` keyword). It allows a function to accept different structs that share the same behavior.

```go
type user struct {
  name string
  age  int
}

func (u user) Save() error {
  fmt.Println("Saving user", u.name) // save the user in the database
  return nil
}

type profession struct {
  title      string
  experience int
}

func (p profession) Save() error {
  fmt.Println("Saving profession", p.title) // save the profession in the database
  return nil
}

type saver interface {
  Save() error // any type with a Save() error method is a "saver"
}

func save(data saver) error {
  return data.Save()
}

func main() {
  peter := user{name: "Peter", age: 23}
  journalist := profession{title: "journalist", experience: 3}

  save(peter)      // Saving user Peter
  save(journalist) // Saving profession journalist
}
```

### Any type

Use the type `interface{}` or its alias `any` when the type can be anything:

```go
func printAnything(value interface{}) {
  fmt.Print(value)
}

// using the keyword "any" (same thing)
func printAnything(value any) {
  fmt.Print(value)
}
```

### Type switches

Run different code depending on the actual type of a value of type `any`:

```go
func printAnything(value any) {
  switch value.(type) {
  case int:
    fmt.Println("The value is of type integer:", value)
  case float64:
    fmt.Println("The value is of type float64:", value)
  case string:
    fmt.Println("The value is of type string:", value)
  default:
    fmt.Println("Unknown type")
  }
}
```

## Type checking

A **type assertion** checks whether a value of type `any` is of a specific type:

```go
func printSomething(value any) {
  intVal, ok := value.(int)
  // intVal is the value converted to int (or 0 if it is not an int)
  // ok is a boolean: true if the value is an integer, false otherwise

  if ok {
    fmt.Println("Integer:", intVal+1)
  }
}
```

> Without `ok` (`intVal := value.(int)`), the program **panics** if the value is not an int.

## Generics

Use a generic function when the function must work with several types:

```go
func main() {
  fmt.Println(add(1, 2))       // 3: T is int
  fmt.Println(add(1.5, 2.5))   // 4: T is float64
  fmt.Println(add("Go", "!"))  // Go!: T is string
}

func add[T int | float64 | string](a, b T) T { // T can be an integer, a float or a string
  return a + b
}
```

The type is set when calling the function, depending on the arguments passed. Both arguments must be of the same type.

## Arrays

An array has a **fixed length**, which is part of its type.

Declaring an empty array of 3 integers:

```go
var emptyArray [3]int // [0 0 0]
```

```go
prices := [4]float64{12.3, 23.56, 34.98, 45.32}
fmt.Println(prices) // will output [12.3 23.56 34.98 45.32]
```

Setting a value at a specific index:

```go
var ages [3]int
ages[2] = 45
fmt.Println(ages) // will output [0 0 45]
```

Accessing a specific index:

```go
ages := [3]int{34, 45, 21}
fmt.Println(ages[2]) // will output 21
```

### Slices

A slice is a **view** on part of an array: `[start:end]` (the end index is excluded). Modifying a slice modifies the original array.

```go
names := [6]string{"Peter", "Bruce", "Steve", "Matt", "Natasha", "Clint"}
featuredNames := names[1:3] // [Bruce Steve]
firstNames := names[:3]     // [Peter Bruce Steve]
lastNames := names[2:]      // [Steve Matt Natasha Clint]

fmt.Println(len(featuredNames), cap(featuredNames)) // 2 5: the capacity goes to the end of the original array
```

### Dynamic arrays

A slice declared without a length can grow with **append**:

```go
prices := []int{45, 6456, 5656, 2332} // no length between the brackets
prices = append(prices, 87, 99898)
fmt.Println(prices) // will output [45 6456 5656 2332 87 99898]
```

### Unpacking values

To add all the values of a slice to another slice, use the `...` operator:

```go
times := []int{3, 4, 2, 5, 6, 6666, 3333}
extraTimes := []int{87, 34, 65, 6}

times = append(times, extraTimes...)

fmt.Println(times) // will output [3 4 2 5 6 6666 3333 87 34 65 6]
```

## Map

A map stores **key/value** pairs:

```go
websites := map[string]string{
  "Google": "google.com",
  "AWS":    "aws.com",
}
fmt.Println(websites) // map[AWS:aws.com Google:google.com]

websites["LinkedIn"] = "linkedin.com" // add or update a value
fmt.Println(websites["LinkedIn"])     // linkedin.com

delete(websites, "Google") // remove a key
fmt.Println(websites)      // map[AWS:aws.com LinkedIn:linkedin.com]

url, exists := websites["Google"] // check if a key exists
fmt.Println(url, exists)          // "" false
```

## Make function

The `make` function creates a slice (or a map) with memory allocated in advance. It is useful when we know roughly how many items there will be: Go doesn't have to reallocate memory on every `append`.

```go
userNames := make([]string, 3, 6) // make(type, length, capacity)

userNames[0] = "julie" // the first 3 items exist (as empty strings) and can be set by index

userNames = append(userNames, "max")    // append adds AFTER the existing 3 items
userNames = append(userNames, "manuel")

fmt.Println(userNames) // will output [julie   max manuel]

ratings := make(map[string]float64, 3) // a map with room for 3 items
ratings["go"] = 4.7
```

## Goroutines

**Goroutines** allow tasks to run concurrently. Add the **go** keyword in front of a function call to run it in a goroutine.

```go
package main

import (
  "fmt"
  "time"
)

func greet(phrase string, done chan bool) {
  fmt.Println(phrase)
  done <- true // send a value to the channel to signal the task is done
}

func slowGreet(phrase string, done chan bool) {
  time.Sleep(2 * time.Second) // simulate a slow task
  fmt.Println(phrase)
  done <- true
}

func main() {
  done := make(chan bool)

  go greet("Hello", done)
  go slowGreet("How are you?", done)
  go greet("What's up?", done)

  // wait for the 3 goroutines: each "<-done" blocks until a value is received
  for i := 0; i < 3; i++ {
    <-done
  }
}
```

> Without waiting (here with the **channel**), `main` would end immediately and the goroutines would not have time to print anything. The output order is not guaranteed, but "How are you?" will be last because of the delay.
