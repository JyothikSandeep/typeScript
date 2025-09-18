# TypeScript Notes

## 🟢 Step 1: Basics

### What is TypeScript?

* Superset of JavaScript (all JS code is valid TS).
* Adds **static typing** → catches errors before runtime.
* Compiles into plain JavaScript.

### Basic Types

```ts
let age: number = 25;
let username: string = "Sandeep";
let isActive: boolean = true;

let scores: number[] = [95, 80, 70];
let fruits: Array<string> = ["apple", "banana"];

let person: [string, number] = ["Alice", 30];

let anything: any = "hello";
anything = 123;  // not safe

let unknownValue: unknown = "world";
if (typeof unknownValue === "string") {
  console.log(unknownValue.toUpperCase()); // safe
}

function logMessage(): void {
  console.log("This function returns nothing");
}

function throwError(): never {
  throw new Error("Something went wrong!");
}

let id: number | string;
id = 101;
id = "abc";
```

---

## 🟡 Step 2: Functions & Objects

### Function Types

```ts
function add(a: number, b: number): number {
  return a + b;
}

function greet(name: string, age?: number): string {
  return age ? `Hello ${name}, you are ${age}` : `Hello ${name}`;
}

function multiply(a: number, b: number = 2): number {
  return a * b;
}
```

### Objects & Type Aliases

```ts
type User = { name: string; age: number; isAdmin?: boolean };

let u1: User = { name: "Alice", age: 22 };
let u2: User = { name: "Bob", age: 30, isAdmin: true };
```

### Interfaces

```ts
interface Product {
  id: number;
  name: string;
  price: number;
  inStock?: boolean;
}

let p1: Product = { id: 1, name: "Laptop", price: 50000, inStock: true };
```

---

## 🟠 Step 3: Advanced Types

### Literal Types

```ts
let status: "success" | "error" | "loading";
status = "success";
```

### Readonly

```ts
type Car = { readonly brand: string; model: string };
let car: Car = { brand: "Toyota", model: "Corolla" };
car.model = "Camry"; // ok
// car.brand = "Honda"; // error
```

### Index Signatures

```ts
type ScoreBoard = { [player: string]: number };
let scores: ScoreBoard = { Alice: 10, Bob: 20 };
```

### Utility Types

```ts
type User = { name: string; age: number; email: string };
let u1: Partial<User> = { name: "Alice" };
let u2: Required<User> = { name: "Bob", age: 30, email: "bob@mail.com" };
let u3: Pick<User, "name" | "email"> = { name: "Charlie", email: "c@mail.com" };
let u4: Omit<User, "email"> = { name: "David", age: 40 };
let u5: Readonly<User> = { name: "Eve", age: 25, email: "eve@mail.com" };
```

### Type Narrowing

```ts
function printId(id: number | string) {
  if (typeof id === "string") {
    console.log(id.toUpperCase());
  } else {
    console.log(id.toFixed(2));
  }
}
```

### Discriminated Unions

```ts
type Circle = { kind: "circle"; radius: number };
type Square = { kind: "square"; side: number };

type Shape = Circle | Square;

function area(shape: Shape): number {
  if (shape.kind === "circle") {
    return Math.PI * shape.radius * shape.radius;
  } else {
    return shape.side * shape.side;
  }
}
```

---

## 🔵 Step 4: Classes & OOP

### Basic Class

```ts
class Person {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  greet(): void {
    console.log(`Hello, my name is ${this.name} and I am ${this.age}`);
  }
}
```

### Access Modifiers

```ts
class BankAccount {
  public owner: string;
  private balance: number;
  protected accountNumber: number;

  constructor(owner: string, balance: number, accountNumber: number) {
    this.owner = owner;
    this.balance = balance;
    this.accountNumber = accountNumber;
  }

  deposit(amount: number) {
    this.balance += amount;
    console.log(`Deposited ${amount}, new balance = ${this.balance}`);
  }
}
```

### Getters & Setters

```ts
class Employee {
  private _salary: number;

  constructor(salary: number) {
    this._salary = salary;
  }

  get salary(): number {
    return this._salary;
  }

  set salary(amount: number) {
    if (amount > 0) this._salary = amount;
  }
}
```

### Inheritance

```ts
class Animal { move() { console.log("Moving..."); } }
class Dog extends Animal { bark() { console.log("Woof!"); } }
```

### Abstract Classes

```ts
abstract class Shape {
  abstract area(): number;
}

class Circle extends Shape {
  constructor(public radius: number) { super(); }
  area(): number { return Math.PI * this.radius * this.radius; }
}
```

### Interfaces with Classes

```ts
interface Printable { print(): void; }
class Invoice implements Printable {
  constructor(public id: number, public total: number) {}
  print(): void { console.log(`Invoice #${this.id}, Total = ${this.total}`); }
}
```

---

## ⚖️ Interface vs Abstract Class

| Feature              | Interface                      | Abstract Class                               |
| -------------------- | ------------------------------ | -------------------------------------------- |
| Purpose              | Defines a **contract/shape**   | Provides a **base class** with logic + rules |
| Implementation       | Only signatures, no logic      | Can have implemented + abstract methods      |
| Multiple Inheritance | A class can implement multiple | A class can only extend one                  |
| Access Modifiers     | Not allowed                    | Allowed (public, private, protected)         |
| Fields               | Cannot have actual fields      | Can have fields with values                  |

### Example: Interface

```ts
interface Printable {
  print(): void;
}

class Report implements Printable {
  print(): void {
    console.log("Report printed.");
  }
}
```

### Example: Abstract Class

```ts
abstract class Shape {
  abstract area(): number;
  describe() { console.log("I am a shape."); }
}

class Circle extends Shape {
  constructor(public radius: number) { super(); }
  area(): number { return Math.PI * this.radius * this
```
