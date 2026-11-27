# TypeScript

- [About](#about)
- [Install](#install)
- [Compile](#compile)
- [Configuration](#configuration)
- [Core Types](#core-types)
- [Type Assignment](#type-assignment)
- [Type Inference](#type-inference)
- [Object Types](#object-types)
- [Array Types](#array-types)
- [Tuple](#tuple)
- [Enum](#enum)
- [Union Types](#union-types)
- [Literal Types](#literal-types)
- [Type Aliases](#type-aliases)
- [Function Return Types](#function-return-types)
- [Function as Types](#function-as-types)
- [Unknown](#unknown)
- [Never](#never)
- [Classes](#classes)
- [Interface](#interface)
- [Intersection Types](#intersection-types)
- [Type Guards](#type-guards)
- [Discriminated Unions](#discriminated-unions)
- [Type Casting](#type-casting)
- [Index Properties](#index-properties)
- [Function Overload](#function-overload)
- [Optional Chaining](#optional-chaining)
- [Nullish Coalescing](#nullish-coalescing)
- [Generic](#generic)
- [Decorator](#decorator)
- [Namespaces](#namespaces)
- [ES Modules](#es-modules)

## About

TypeScript types are checked during compilation; JavaScript types are checked at runtime.

## Install

Global install:

```bash
npm i -g typescript
```

## Compile

- [Compile one file](#compile-one-file)
- [Compile all files](#compile-all-files)
- [Watch Mode](#watch-mode)

### Compile one file

Compile a `.ts` file into a `.js` file (the `.js` file is generated in the same folder):

```bash
tsc [nameOfFileToCompile]
```

### Compile all files

Compile all the `.ts` files in the project:

```bash
tsc
```

### Watch Mode

Watch Mode tells TypeScript to _watch_ one file or all of them, so any change made to a file runs the compiler automatically:

```bash
tsc [nameOfFile] --watch
# or
tsc [nameOfFile] -w
```

Watch **all** files:

```bash
tsc --watch
# or
tsc -w
```

## Configuration

- [Init](#init)
- [Exclude/Include](#excludeinclude)
- [Source Map](#source-map)
- [rootDir](#rootdir)
- [outDir](#outdir)
- [removeComments](#removecomments)
- [noEmit](#noemit)
- [noEmitOnError](#noemitonerror)

### Init

```bash
tsc --init
```

Creates a **tsconfig.json** file that configures the settings for the project.

### Exclude/Include

In the **tsconfig.json** file:

```jsonc
{
  "compilerOptions": {
    // ...
  },
  "exclude": [
    // will not compile the files listed in the exclude array
    "someFile.ts"
  ],
  "include": [
    // will only compile the files listed in the include array
    "pathToFile",
    "*.ts", // all .ts files in the root folder
    "**/*.ts" // all .ts files in any folder
  ]
}
```

- If the _include_ property is not set, all files are compiled by default.
- By default, the **node_modules** folder is not compiled.

### Source Map

The **sourceMap** option generates source map files so the original `.ts` files can be viewed in the **Sources** tab of the developer tools. It is very convenient for debugging.

```json
{
  "compilerOptions": {
    "sourceMap": true
  }
}
```

### rootDir

When specified, only targets the `.ts` files in that folder:

```jsonc
{
  "compilerOptions": {
    "rootDir": "./src" // targets the .ts files in the "src" directory
  }
}
```

### outDir

When specified, outputs the compiled files in that folder:

```jsonc
{
  "compilerOptions": {
    "outDir": "./dist" // places the .js files in the "dist" directory
  }
}
```

### removeComments

If set to **true**, comments are not included in the `.js` files:

```json
{
  "compilerOptions": {
    "removeComments": true
  }
}
```

### noEmit

If set to **true**, checks the files and outputs errors in the console, but does not compile them:

```json
{
  "compilerOptions": {
    "noEmit": true
  }
}
```

### noEmitOnError

If set to **true**, does not compile the files if there is any error:

```json
{
  "compilerOptions": {
    "noEmitOnError": true
  }
}
```

## Core Types

| Type                          | Description                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| `string`                      | All text values                                              |
| `number`                      | All numbers, with no distinction between integers and floats |
| `boolean`                     | `true` or `false` only (no truthy or falsy values)           |
| `object`                      | Any JavaScript object                                        |
| `array`                       | Any JavaScript array                                         |
| `tuple` (**TypeScript only**) | Fixed-length array                                           |
| `enum` (**TypeScript only**)  | Automatically enumerated global constant identifiers         |
| `any` (**TypeScript only**)   | Accepts all values. **AVOID IT WHENEVER POSSIBLE**           |

## Type Assignment

A type is assigned to a variable with a colon (`:`) after the variable name:

```typescript
let id: number;
function doSomething(paramOne: number, paramTwo: string) {}
```

## Type Inference

Adding the type to an initialized variable is redundant and not considered best practice, as TypeScript infers/detects the type on its own:

```typescript
let id: number; // this is OK
const id: number = 1234; // this is useless and shouldn't be done
const id = 1234; // TypeScript knows the type is not only number but 1234
```

## Object Types

Object types are defined with **key: type** pairs:

```typescript
const person: { name: string; age: number } = {
  name: 'Peter',
  age: 23,
};
```

## Array Types

Array types are defined with the **[]** symbols:

```typescript
const hobbies: string[] = ['Surfing', 'Coding']; // TypeScript expects all values to be strings
const hobbies: string[] = ['Surfing', 78]; // compile error as one of the values is not a string
```

## Tuple

A **tuple** defines a fixed-length array:

```typescript
const hobbies: [string, number] = ['Spike', 30]; // only accepts an array of two values: a string then a number
const hobbies: [string, number] = ['Spike']; // compile error as a value is missing
const hobbies: [string, number] = ['Spike', true]; // compile error as the second value is not a number
const hobbies: [string, number] = ['Spike', 20, 'Faye']; // compile error as the length is 3 (expected 2)
```

## Enum

An **enum** assigns values to global constants. It assigns numbers by default, but can assign any values if told to:

```typescript
// default values
enum Role {
  ADMIN,
  USER,
  SUPERADMIN,
}
const employee = {
  role: Role.ADMIN, // role has a value of 0 as ADMIN is the first entry in the Role enum
};

// assigned values
enum Role {
  ADMIN = 'Admin',
  USER = 'User',
  SUPERADMIN = 'Superadmin',
}
const employee = {
  role: Role.USER, // role has a value of 'User' as USER is assigned the value 'User'
};
```

## Union Types

Allow a value to have multiple types:

```typescript
let id: string | number; // id can be of type string or number

// both assignments are correct
id = 29;
id = 'slkj398798lmkj_lmk';
id = false; // error
```

## Literal Types

Useful when the exact value of a type is known:

```typescript
let id: 'onetwothree' | 'fourfivesix'; // id must be a string, and more specifically 'onetwothree' or 'fourfivesix'
```

## Type Aliases

Custom types can be created with aliases:

```typescript
type CustomTypeName = number | string;
type CustomTextTypeName = 'some-text-value' | 'some-other-text-value';

let id: CustomTextTypeName;
```

## Function Return Types

Functions can be given a **return** type:

```typescript
function returnAString(firstName: string, lastName: string): string {
  return firstName + lastName;
}
```

If the function doesn't return anything, the **void** type can be used:

```typescript
function doSomethingWithNoReturn(firstName: string, lastName: string): void {
  alert('See you later');
}
```

## Function as Types

A function signature can be used as a type:

```typescript
function add(n1: number, n2: number): number {
  return n1 + n2;
}

// combineValues must be a function taking two numbers and returning a number
let combineValues: (a: number, b: number) => number;

combineValues = add;
console.log(combineValues(4, 5)); // 9
console.log(combineValues(4, 'sdlfjs')); // error
```

## Unknown

The **unknown** type should be used instead of **any**, but may require extra type checking:

```typescript
let userInput: unknown;
let userName: string;

// Check the type of userInput to make sure it can be assigned to userName
if (typeof userInput === 'string') {
  userName = userInput;
}
```

## Never

The **never** type is for functions that never return, because they crash the script (e.g. an error function):

```typescript
function generateError(errorMessage: string, code: number): never {
  throw { message: errorMessage, errorCode: code };
}

// The function never returns anything, not even "undefined"
console.log(generateError('An error occurred!', 500));
```

## Classes

- [Class Definition](#class-definition)
- [Private/Public](#privatepublic)
- [Extends](#extends)
- [Protected](#protected)
- [Static](#static)

### Class Definition

**Classes** were introduced with ES6. They are _blueprints_ for objects. They are syntactic sugar built on **prototypes**.

```typescript
class Avengers {
  members: string[] = ['Steve', 'Bruce'];

  constructor() {}

  getMembers() {
    return this.members;
  }
}
```

### Private/Public

By default, all properties and methods of a class are public, i.e. they can be accessed on every instance of the class.  
A **private** property or method can only be accessed inside the class.

```typescript
class Avengers {
  private members: string[] = ['Steve', 'Bruce']; // can only be accessed inside the Avengers class

  constructor() {}

  public getMembers() {
    // can be called on any instance of the class
    return this.members;
  }
}

const avengers = new Avengers();
console.log(avengers.members); // error as 'members' can't be accessed on an instance
console.log(avengers.getMembers()); // returns the array of members
```

### Extends

The **extends** keyword makes a class inherit from another class:

```typescript
class Avengers {
  private members: string[] = ['Steve', 'Bruce']; // can only be accessed inside the Avengers class

  constructor() {}

  public getMembers() {
    // can be called on any instance of the class
    return this.members;
  }
}

class NewAvengers extends Avengers {
  // NewAvengers has all the public properties and methods of the Avengers class
}

const newAvengers = new NewAvengers();
console.log(newAvengers.members); // error as 'members' can't be accessed on an instance
console.log(newAvengers.getMembers()); // returns the array of members
```

### Protected

**protected** properties and methods are like private ones (they can't be accessed on an instance), but they are also available inside the classes that extend the class:

```typescript
class Avengers {
  protected members: string[] = ['Steve', 'Bruce'];

  public getMembers() {
    return this.members;
  }
}

class NewAvengers extends Avengers {
  public addMember(name: string) {
    this.members.push(name); // OK: protected members are available in the extending class
  }
}

const newAvengers = new NewAvengers();
newAvengers.addMember('Peter');
console.log(newAvengers.getMembers()); // ['Steve', 'Bruce', 'Peter']
console.log(newAvengers.members); // error as 'members' can't be accessed on an instance
```

> If `members` were **private**, `this.members` inside `NewAvengers` would be an error.

### Static

**static** properties and methods belong to the class itself, not to its instances. They are called on the class name, without instantiating it (like `Math.PI` or `Math.random()`):

```typescript
class Avengers {
  static teamName = 'Avengers';

  static createMember(name: string) {
    return { name };
  }
}

console.log(Avengers.teamName); // 'Avengers'
const member = Avengers.createMember('Natasha'); // no "new" needed

const avengers = new Avengers();
console.log(avengers.teamName); // error as static properties don't exist on instances
```

> Inside the class, static members are accessed with the class name (`Avengers.teamName`), not with `this` (except inside other static methods).

## Interface

- [Interface Definition](#interface-definition)
- [Readonly](#readonly)

### Interface Definition

**Interfaces** describe the structure of an object with properties and methods:

```typescript
interface Villain {
  name: string;
  age: number;

  greet(phrase: string): void;
}

const loki: Villain = {
  name: 'Loki',
  age: 5000,
  greet(phrase: string) {
    console.log(phrase + ' ' + this.name);
  },
};

loki.greet('Hey there');
```

### Readonly

**readonly** is for properties that can't be reassigned:

```typescript
interface Villain {
  name: string;
  readonly age: number;
}

const loki: Villain = {
  name: 'Loki',
  age: 5000,
};

loki.age = 7000; // error as age is readonly
```

## Intersection Types

Intersection types combine multiple types (or interfaces):

```typescript
type Admin = {
  name: string;
  privileges: string[];
};

type Employee = {
  name: string;
  startDate: Date;
};

type ElevatedEmployee = Admin & Employee;

const employeeOne: ElevatedEmployee = {
  name: 'Thor',
  startDate: new Date(),
  privileges: ['God', 'Son', 'Half-brother'],
};
```

## Type Guards

Check that a property exists with the **in** keyword before doing something with it:

```typescript
interface Admin {
  name: string;
  privileges: string[];
}

interface Employee {
  name: string;
  startDate: Date;
}

type UnknownEmployee = Employee | Admin;

function printEmployeeInformation(emp: UnknownEmployee) {
  console.log('Name: ' + emp.name);
  if ('privileges' in emp) {
    console.log('Privileges: ' + emp.privileges);
  }
  if ('startDate' in emp) {
    console.log('Start Date: ' + emp.startDate);
  }
}
```

## Discriminated Unions

A discriminated union is a union of types that all share one property with a different **literal type** in each (here `type: 'bird'` and `type: 'horse'`). Checking that property tells TypeScript exactly which type of the union the value is, so inside each branch only that type's properties are available.

This is a type guard that works with interfaces too: `instanceof` can't be used on interfaces (they don't exist at runtime), and `in` checks become messy when there are many types.

```typescript
interface Bird {
  type: 'bird';
  flyingSpeed: string;
}

interface Horse {
  type: 'horse';
  runningSpeed: string;
}

type Animal = Bird | Horse;

function moveAnimal(animal: Animal) {
  switch (animal.type) {
    case 'bird':
      console.log(animal.flyingSpeed);
      break;
    case 'horse':
      console.log(animal.runningSpeed);
  }
}

moveAnimal({ type: 'bird', flyingSpeed: '2000' });
```

## Type Casting

Tell TypeScript what type an element (not a variable) will be:

```html
<p>Some paragraph</p>
```

```typescript
const paragraph = document.querySelector('p');
paragraph.innerHTML = 'Some text'; // error as TypeScript doesn't know the element exists (it may be null)

// both of the following syntaxes are correct
const paragraph = <HTMLParagraphElement>document.querySelector('p');
const paragraph = document.querySelector('p') as HTMLParagraphElement;
```

## Index Properties

When the names and number of an object's properties are not known in advance:

```typescript
interface ErrorContainer {
  [prop: string]: string;
}

const error: ErrorContainer = {
  // it can have any properties, but they must all be of type string
  email: 'Invalid email!',
  password: 'Not long enough...',
  name: true, // error as boolean is not the expected type
};
```

## Function Overload

List the possible signatures of a function:

```typescript
type Combinable = string | number;

// list the possibilities
function adding(a: number, b: number): number;
function adding(a: number, b: string): string;

// implement the function
function adding(a: Combinable, b: Combinable) {
  if (typeof a === 'string' || typeof b === 'string') {
    return a.toString() + b.toString();
  }
  return a + b;
}

const result = adding(1, 'steve');
result.split(' ');
```

## Optional Chaining

```typescript
const fetchedUser = {
  id: 1,
  name: 'Jet',
  job: { title: 'Bounty hunter', alias: 'Cowboy', coolLevel: '9' },
};

// If job doesn't exist, this throws an error at runtime
console.log(fetchedUser.job.title);

// The JavaScript way: check that the value exists first
console.log(fetchedUser.job && fetchedUser.job.title);

// The optional chaining way: add a question mark ("?") after the value that might be missing
console.log(fetchedUser.job?.title);
```

## Nullish Coalescing

Checks whether a value is **null** or **undefined** only:

```typescript
const fetchedData = '';
const result = fetchedData ?? 'Default value';
console.log(result); // prints an empty string as fetchedData is neither null nor undefined

const fetchedData = null;
const result = fetchedData ?? 'Default value';
console.log(result); // prints "Default value" as fetchedData is null
```

## Generic

- [Generic Definition](#generic-definition)
- [Generic Functions](#generic-functions)
- [Constraints](#constraints)
- [keyof Constraint](#keyof-constraint)
- [Generic Classes](#generic-classes)
- [Utility Types](#utility-types)

### Generic Definition

A **generic** is a type that is connected to another type, which is passed in between angle brackets (`<>`). It gives flexibility while keeping full type information.

Built-in examples:

```typescript
const names: Array<string> = ['Spike', 'Jet']; // same as string[]

const promise: Promise<string> = new Promise((resolve) => {
  setTimeout(() => resolve('Done!'), 2000);
});

promise.then((data) => data.split(' ')); // TypeScript knows data is a string
```

### Generic Functions

Type parameters (by convention `T`, `U`...) are declared after the function name. TypeScript infers them from the arguments:

```typescript
function merge<T, U>(objA: T, objB: U) {
  return Object.assign({}, objA, objB); // return type is T & U
}

const merged = merge({ name: 'Spike' }, { age: 27 });
console.log(merged.age); // OK: TypeScript knows merged has name and age

// Without generics (objA: object, objB: object), merged.age would be an error
```

### Constraints

The **extends** keyword restricts which types can be used for a type parameter:

```typescript
function merge<T extends object, U extends object>(objA: T, objB: U) {
  return Object.assign({}, objA, objB);
}

merge({ name: 'Spike' }, 27); // error as 27 is not an object

interface Lengthy {
  length: number;
}

// element can be anything that has a length property
function countAndDescribe<T extends Lengthy>(element: T): [T, string] {
  return [element, 'Got ' + element.length + ' elements.'];
}

countAndDescribe('Hi there!'); // OK: strings have a length
countAndDescribe(['Surfing', 'Coding']); // OK: arrays have a length
countAndDescribe(10); // error as numbers don't have a length
```

### keyof Constraint

**keyof** makes sure a key really exists on an object:

```typescript
function extractAndConvert<T extends object, U extends keyof T>(obj: T, key: U) {
  return 'Value: ' + obj[key];
}

extractAndConvert({ name: 'Faye' }, 'name'); // OK
extractAndConvert({ name: 'Faye' }, 'age'); // error as 'age' is not a key of the object
```

### Generic Classes

```typescript
class DataStorage<T extends string | number | boolean> {
  private data: T[] = [];

  addItem(item: T) {
    this.data.push(item);
  }

  removeItem(item: T) {
    this.data.splice(this.data.indexOf(item), 1);
  }

  getItems() {
    return [...this.data];
  }
}

const textStorage = new DataStorage<string>();
textStorage.addItem('Spike');
textStorage.addItem(10); // error as textStorage only accepts strings

const numberStorage = new DataStorage<number>();
numberStorage.addItem(10);
```

### Utility Types

TypeScript ships generic utility types, for example:

```typescript
interface CourseGoal {
  title: string;
  description: string;
  completeUntil: Date;
}

// Partial<T>: all properties become optional (useful to build an object step by step)
function createCourseGoal(title: string, description: string, date: Date): CourseGoal {
  const courseGoal: Partial<CourseGoal> = {};
  courseGoal.title = title;
  courseGoal.description = description;
  courseGoal.completeUntil = date;
  return courseGoal as CourseGoal;
}

// Readonly<T>: nothing can be added, removed or changed
const names: Readonly<string[]> = ['Spike', 'Jet'];
names.push('Faye'); // error
```

Others: `Required<T>`, `Pick<T, Keys>`, `Omit<T, Keys>`, `Record<Keys, Type>`, `ReturnType<T>`.

> **Generics vs union types:** `function f<T extends string | number>(items: T[])` locks one type for the whole call (all strings **or** all numbers), whereas `(items: (string | number)[])` allows mixing them.

## Decorator

- [Decorator Definition](#decorator-definition)
- [Class Decorators](#class-decorators)
- [Decorator Factories](#decorator-factories)
- [Property, Accessor, Method and Parameter Decorators](#property-accessor-method-and-parameter-decorators)
- [Example: Autobind](#example-autobind)

### Decorator Definition

A **decorator** is a function applied to a class (or a class member) with the `@` symbol. It runs **when the class is defined**, not when it is instantiated, and is mostly used for meta-programming (e.g. in Angular or NestJS).

The examples below use the **experimental** (legacy) decorators, which must be enabled in **tsconfig.json**:

```json
{
  "compilerOptions": {
    "target": "es6",
    "experimentalDecorators": true
  }
}
```

> TypeScript 5+ also supports the standard ECMAScript decorators without this option, but their signatures are different (e.g. `(value, context) => ...`).

### Class Decorators

A class decorator receives the class constructor:

```typescript
function Logger(constructor: Function) {
  console.log('Logging...');
  console.log(constructor);
}

@Logger
class Person {
  name = 'Spike';

  constructor() {
    console.log('Creating person object...');
  }
}

// "Logging..." is printed as soon as the class is defined, even without "new Person()"
```

### Decorator Factories

A **decorator factory** is a function that returns a decorator, so it can receive arguments:

```typescript
function Logger(logString: string) {
  return function (constructor: Function) {
    console.log(logString);
    console.log(constructor);
  };
}

@Logger('LOGGING - PERSON')
class Person {
  name = 'Spike';
}
```

Several decorators can be applied to the same class. The factories run top to bottom, but the decorators themselves run **bottom to top**:

```typescript
@Logger('LOGGING') // its decorator runs second
@WithTemplate('<h1>My Person</h1>', 'app') // its decorator runs first
class Person {}
```

A class decorator can also **return a new class** that replaces the original one:

```typescript
function WithTemplate(template: string, hookId: string) {
  return function <T extends { new (...args: any[]): { name: string } }>(originalConstructor: T) {
    return class extends originalConstructor {
      constructor(..._: any[]) {
        super();
        // this now runs when the class is instantiated, not when it is defined
        const hookEl = document.getElementById(hookId);
        if (hookEl) {
          hookEl.innerHTML = template;
          hookEl.querySelector('h1')!.textContent = this.name;
        }
      }
    };
  };
}
```

### Property, Accessor, Method and Parameter Decorators

```typescript
// Property: receives the prototype (or the constructor for static properties) and the property name
function Log(target: any, propertyName: string | Symbol) {
  console.log('Property decorator', target, propertyName);
}

// Accessor (get/set): also receives the property descriptor
function Log2(target: any, name: string, descriptor: PropertyDescriptor) {
  console.log('Accessor decorator', target, name, descriptor);
}

// Method: same arguments as the accessor decorator
function Log3(target: any, name: string | Symbol, descriptor: PropertyDescriptor) {
  console.log('Method decorator', target, name, descriptor);
}

// Parameter: receives the method name and the position of the parameter
function Log4(target: any, name: string | Symbol, position: number) {
  console.log('Parameter decorator', target, name, position);
}

class Product {
  @Log
  title: string;
  private _price: number;

  @Log2
  set price(val: number) {
    if (val > 0) {
      this._price = val;
    } else {
      throw new Error('Invalid price - should be positive!');
    }
  }

  constructor(t: string, p: number) {
    this.title = t;
    this._price = p;
  }

  @Log3
  getPriceWithTax(@Log4 tax: number) {
    return this._price * (1 + tax);
  }
}
```

Accessor and method decorators can return a new **PropertyDescriptor** to change how the member behaves. The return value of property and parameter decorators is ignored.

### Example: Autobind

A method decorator that always binds `this` to the instance, even when the method is passed as an event listener:

```typescript
function Autobind(_: any, _2: string, descriptor: PropertyDescriptor) {
  const originalMethod = descriptor.value;
  const adjustedDescriptor: PropertyDescriptor = {
    configurable: true,
    enumerable: false,
    get() {
      return originalMethod.bind(this); // "this" is the instance the method is accessed on
    },
  };
  return adjustedDescriptor;
}

class Printer {
  message = 'This works!';

  @Autobind
  showMessage() {
    console.log(this.message);
  }
}

const p = new Printer();
const button = document.querySelector('button')!;
button.addEventListener('click', p.showMessage); // prints "This works!" (without @Autobind, this.message would be undefined)
```

## Namespaces

Allow the app to be split into multiple files.

File to import (`user-interface.ts`):

```typescript
namespace App {
  export interface User {
    id: string;
    name: string;
    age: number;
  }
}
```

Main file:

```typescript
// Importing the interface
/// <reference path="user-interface.ts"/>

namespace App {
  // The namespace must be the same
  // The interface can then be used
  const user: User = { id: '0.79865', name: 'Spike', age: 34 };
}
```

By default, **TypeScript** compiles every file separately. They can be merged into a single file by updating **tsconfig.json**:

```jsonc
{
  "compilerOptions": {
    "module": "amd",
    "outFile": "./dist/bundle.js" // i.e. ./folderName/fileName.js
  }
}
```

Then, in **index.html**, point the script's `src` attribute to the bundle:

```html
<script src="dist/bundle.js"></script>
```

## ES Modules

Like **namespaces**, ES modules allow the app to be split into multiple files, but with a different syntax.

File to import (`project.ts`):

```typescript
export class Project {
  constructor(
    public id: string,
    public title: string,
    public description: string,
    public people: number,
    public status: ProjectStatus
  ) {}
}
```

Main file:

```typescript
import { Project } from './project.js'; // IMPORTANT: add .js, as the compiled code will need it

const newProject = new Project(
  Math.random().toString(),
  'whatever',
  'like I said',
  1000,
  'active'
);
```

Update **tsconfig.json**:

```jsonc
{
  "compilerOptions": {
    "module": "es2015"
    // "outFile": "./folderName/fileName.js" => should be commented out
  }
}
```
