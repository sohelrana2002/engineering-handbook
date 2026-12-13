# Object-Oriented Programming (OOP) Fundamentals

Object-Oriented Programming (OOP) is a programming paradigm that organizes software around objects, combining data and the operations that work on that data. JavaScript supports object-oriented programming through objects, prototypes, constructor functions, and ES6 classes.

## Table of Contents

1. [What Is Object-Oriented Programming?](#what-is-object-oriented-programming)
2. [Why Use OOP?](#why-use-oop)
3. [Core Concepts of OOP](#core-concepts-of-oop)
4. [Objects, State, and Behavior](#objects-state-and-behavior)
5. [Procedural Programming vs. OOP](#procedural-programming-vs-oop)
6. [How JavaScript Supports OOP](#how-javascript-supports-oop)
7. [Advantages of OOP](#advantages-of-oop)
8. [Limitations of OOP](#limitations-of-oop)
9. [When to Use OOP](#when-to-use-oop)
10. [Best Practices](#best-practices)
11. [Summary](#summary)
12. [References](#references)

---

## 1. What Is Object-Oriented Programming?

Object-Oriented Programming (OOP) is a programming paradigm based on the concept of objects.

An object represents an entity that contains:

- **Properties:** Data that describes the object.
- **Methods:** Functions that define the object's behavior.

OOP combines related data and behavior into a single unit, making software easier to organize, maintain, and extend.

### Example

Consider a user account in an application.

A user account may contain:

- Name
- Email
- Account balance
- Deposit operation
- Withdrawal operation

In OOP, these related properties and behaviors can be organized into a single object.

```javascript
const userAccount = {
  name: "Sohel Rana",
  email: "sohel@example.com",
  balance: 5000,

  deposit(amount) {
    this.balance += amount;
  },

  withdraw(amount) {
    if (amount > this.balance) {
      console.log("Insufficient balance");
      return;
    }

    this.balance -= amount;
  },
};

userAccount.deposit(1000);

console.log(userAccount.balance); // 6000
```

Here:

- `name`, `email`, and `balance` are properties.
- `deposit()` and `withdraw()` are methods.
- `this` refers to the object on which the method is called.
  - বাংলা: `this` সেই object-কে নির্দেশ করে, যে object-এর মাধ্যমে method-টি call করা হয়।

This example demonstrates how JavaScript objects can combine data and behavior.

---

## 2. Why Use OOP?

As software applications grow, managing related data and functionality becomes increasingly difficult.

Without a proper structure, application logic can become scattered(ছড়িয়ে পড়া) across multiple functions and variables.

OOP provides a way to organize related data and behavior into objects.

### Example: Without OOP

```javascript
let userName = "Sohel Rana";

let userBalance = 5000;

function deposit(amount) {
  userBalance += amount;
}

function withdraw(amount) {
  if (amount > userBalance) {
    console.log("Insufficient balance");
    return;
  }

  userBalance -= amount;
}
```

The data and operations are maintained separately.

As the application grows, managing multiple users and their individual states becomes more complicated.

### Example: With OOP

```javascript
class BankAccount {
  constructor(name, balance) {
    this.name = name;
    this.balance = balance;
  }

  deposit(amount) {
    this.balance += amount;
  }

  withdraw(amount) {
    if (amount > this.balance) {
      console.log("Insufficient balance");
      return;
    }

    this.balance -= amount;
  }
}

const account1 = new BankAccount("Sohel", 5000);
const account2 = new BankAccount("Rahim", 3000);

account1.deposit(1000);
account2.withdraw(500);

console.log(account1.balance); // 6000
console.log(account2.balance); // 2500
```

Each account has its own data while sharing the same methods through the class prototype.

This approach makes it easier to create and manage multiple independent objects.

---

## 3. Core Concepts of OOP

OOP is commonly explained through four fundamental principles, known as the Four Pillars of OOP.

### 3.1 Encapsulation

Encapsulation is the practice of bundling related data and methods together while controlling how an object's internal state can be accessed or modified.

It helps protect an object's internal state from unintended modifications.

**Example:**

```javascript
class BankAccount {
  #balance = 0;

  deposit(amount) {
    if (amount <= 0) {
      throw new Error("Amount must be positive");
    }

    this.#balance += amount;
  }

  getBalance() {
    return this.#balance;
  }
}

const account = new BankAccount();

account.deposit(5000);

console.log(account.getBalance()); // 5000
// console.log(account.#balance); // SyntaxError
```

**Another Example:**

```javascript
class BankAccount {
  #balance = 0;

  constructor(balance) {
    this.#balance = balance;
  }

  deposit(amount) {
    if (amount <= 0) {
      throw new Error("Amount must be positive");
    }

    this.#balance += amount;
  }

  withdraw(amount) {
    if (amount > this.#balance) {
      console.log("Insufficient balance");
      return;
    }

    this.#balance -= amount;
  }

  getBalance() {
    return this.#balance;
  }
}

const account = new BankAccount(5000);

account.deposit(1000);

console.log(account.getBalance()); // 6000
// console.log(account.#balance); // SyntaxError
```

The `#balance` field is private and cannot be accessed directly from outside the class.

**Key benefits:**

- Protects internal state.
- Controls data modification.
- Reduces unintended side effects.

Learn more: [Encapsulation](encapsulation.md)

### 3.2 Inheritance

Inheritance allows one class to acquire properties and methods from another class.

It promotes code reuse and establishes relationships between related classes.

**Example:**

```javascript
class Animal {
  eat() {
    console.log("Animal is eating");
  }
}

class Dog extends Animal {
  bark() {
    console.log("Dog is barking");
  }
}

const dog = new Dog();

dog.eat(); // Animal is eating
dog.bark(); // Dog is barking
```

**Another Example:**

```javascript
class BankAccount {
  #balance = 0;

  constructor(balance) {
    this.#balance = balance;
  }

  deposit(amount) {
    if (amount <= 0) {
      console.log("Amount must be positive.");
      return;
    }

    this.#balance += amount;
  }

  deduct(amount) {
    if (amount > this.#balance) {
      console.log("Insufficient balance.");
      return;
    }

    this.#balance -= amount;
  }

  getBalance() {
    return this.#balance;
  }
}

class SavingsAccount extends BankAccount {
  withdraw(amount) {
    return this.deduct(amount);
  }
}

const account = new SavingsAccount(5000);

console.log("Account current balance: ", account.getBalance()); //5000

account.deposit(1000);
console.log("Account balance after 1st deposit: ", account.getBalance()); //6000

account.withdraw(2000);
console.log("Account balance after 1st withdraw: ", account.getBalance()); //4000
```

Here,

- `Dog` inherits the `eat()` method from `Animal` using `extends`.

- `SavingsAccount` inherits the `deposit()` and `getBalance()` methods from `BankAccount` using `extends`.
- If a child class has no constructor, JavaScript automatically calls the parent constructor using `super(...args)`.

**Key benefits:**

- Reuses existing functionality.
- Reduces code duplication.
- Establishes hierarchical relationships.

Learn more: [Inheritance](inheritance.md)

### 3.3 Polymorphism

Polymorphism means "many forms."

It allows different objects to respond to the same method call in different ways.

**Example:**

```javascript
class Animal {
  makeSound() {
    console.log("Animal makes a sound");
  }
}

class Dog extends Animal {
  makeSound() {
    console.log("Dog barks");
  }
}

class Cat extends Animal {
  makeSound() {
    console.log("Cat meows");
  }
}

const animals = [new Dog(), new Cat()];

animals.forEach((animal) => animal.makeSound());

// Dog barks
// Cat meows
```

**Another Example:**

```javascript
class Payment {
  processPayment(amount) {
    console.log(`Processing payment of ${amount}`);
  }
}

class CreditCard extends Payment {
  processPayment(amount) {
    console.log(`Paid ${amount} using Credit Card.`);
  }
}

class Bkash extends Payment {
  processPayment(amount) {
    console.log(`Paid ${amount} using Bkash.`);
  }
}

const payments = [new CreditCard(), new Bkash()];
payments.forEach((payment) => payment.processPayment(1000));

// Paid 1000 using Credit Card.
// Paid 1000 using Bkash.
```

Both objects implement the same method name but provide different behavior.

**Key benefits:**

- Supports flexible implementations.
- Reduces conditional logic in many designs.
- Makes systems easier to extend.

Learn more: [Polymorphism](polymorphism.md)

### 3.4 Abstraction

Abstraction means exposing essential functionality while hiding unnecessary implementation details.

It allows developers to interact with an object through a clear interface without needing to understand its internal implementation.

**Example:**

```javascript
class PaymentService {
  pay(amount) {
    this.validatePayment(amount);
    this.processPayment(amount);

    console.log("Payment completed");
  }

  validatePayment(amount) {
    if (amount <= 0) {
      throw new Error("Invalid payment amount");
    }
  }

  processPayment(amount) {
    console.log(`Processing payment: ${amount}`);
  }
}

const payment = new PaymentService();

payment.pay(1000);
```

The user of `PaymentService` calls `pay()` without directly managing its internal validation and processing steps.

**Key benefits:**

- Hides implementation complexity.
- Provides a simpler interface.
- Separates usage from implementation.

Learn more: [Abstraction](abstraction.md)

---

## 4. Objects, State, and Behavior

Understanding objects, state, and behavior is essential to understanding OOP.

### 4.1 Object

An object is a collection of properties that represent an entity and may include methods that define its behavior.

```javascript
const car = {
  brand: "Toyota",
  model: "Corolla",
  speed: 0,

  accelerate() {
    this.speed += 10;
  },
};
```

### 4.2 State

State represents the current data or condition of an object.

In the previous example:

```javascript
brand: "Toyota",
model: "Corolla",
speed: 0
```

These properties describe the car's current state.

### 4.3 Behavior

Behavior represents the operations an object can perform.

```javascript
accelerate() {
  this.speed += 10;
}
```

The `accelerate()` method changes the car's state by increasing its speed.

### 4.4 Identity

Identity distinguishes one object from another, even when both objects contain identical properties and values.

```javascript
const user1 = {
  name: "Sohel",
};

const user2 = {
  name: "Sohel",
};

console.log(user1 === user2); // false
```

Although both objects have identical data, they are separate object references.

**Key distinction:**

| Concept  | Meaning                                     |
| -------- | ------------------------------------------- |
| Object   | An entity containing properties and methods |
| State    | The current data of an object               |
| Behavior | The operations an object can perform        |
| Identity | What distinguishes one object from another  |

---

## 5. Procedural Programming vs. OOP

Procedural Programming and Object-Oriented Programming are two different approaches to organizing application logic.

### Procedural Programming

Procedural Programming organizes code around procedures or functions that perform specific operations.

Data and functions are generally managed separately.

```javascript
let balance = 5000;

function deposit(amount) {
  balance += amount;
}

function withdraw(amount) {
  balance -= amount;
}

deposit(1000);
withdraw(500);

console.log(balance); // 5500
```

### Object-Oriented Programming

OOP organizes related data and behavior around objects.

```javascript
class BankAccount {
  constructor(balance) {
    this.balance = balance;
  }

  deposit(amount) {
    this.balance += amount;
  }

  withdraw(amount) {
    this.balance -= amount;
  }
}

const account = new BankAccount(5000);

account.deposit(1000);
account.withdraw(500);

console.log(account.balance); // 5500
```

### Key Differences

| Aspect           | Procedural Programming                        | OOP                                |
| ---------------- | --------------------------------------------- | ---------------------------------- |
| Primary focus    | Functions and procedures                      | Objects                            |
| Organization     | Procedures and data                           | Data and behavior                  |
| Data management  | Often separate from functions                 | Organized within objects           |
| Reusability      | Functions and modules                         | Objects, classes, composition      |
| State management | Managed through variables and data structures | Often managed through object state |
| Design approach  | Procedure-oriented                            | Object-oriented                    |

**Note:** JavaScript supports multiple programming paradigms. Procedural programming and OOP can be used together in the same application.

Neither approach is universally better. The appropriate choice depends on the application's requirements and complexity.

---

## 6. How JavaScript Supports OOP

JavaScript is a multi-paradigm programming language that supports object-oriented, functional, and procedural programming.

Unlike traditional class-based languages, JavaScript uses prototype-based inheritance.

Its object-oriented features are built around objects and prototypes.

### 6.1 Objects

Objects are fundamental to JavaScript's OOP model.

They can be created using object literals, constructors, classes, and other mechanisms.

```javascript
const user = {
  name: "Sohel",
  greet() {
    console.log(`Hello, ${this.name}`);
  },
};

user.greet(); // Hello, Sohel
```

### 6.2 Constructor Functions

Constructor functions provide a traditional way to create multiple objects with similar properties and behaviors.

The `new` keyword creates and initializes a new object.

```javascript
function User(name) {
  this.name = name;
  this.greet = function () {
    console.log(`Hello, ${this.name}`);
  };
}

const user1 = new User("Sohel");
const user2 = new User("Rahim");

user1.greet(); // Hello, Sohel
user2.greet(); // Hello, Rahim
```

### 6.3 Prototypes

JavaScript objects can inherit properties and methods from other objects through the prototype chain.

```javascript
function User(name) {
  this.name = name;
}

User.prototype.greet = function () {
  console.log(`Hello, ${this.name}`);
};

const user = new User("Sohel");

user.greet(); // Hello, Sohel
```

Here, `greet()` is defined on the constructor's prototype and shared by instances.

### 6.4 ES6 Classes

JavaScript introduced class syntax in ECMAScript 2015 (ES6).

Classes provide a structured syntax for creating objects and implementing inheritance using JavaScript's prototype mechanism.

```javascript
class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    console.log(`Hello, ${this.name}`);
  }
}

const user = new User("Sohel");

user.greet(); // Hello, Sohel
```

**Important:** JavaScript classes are not identical to traditional class-based systems. They use prototype-based inheritance internally but also introduce class-specific language semantics.

---

## 7. Advantages of OOP

OOP offers several advantages when designing and maintaining complex applications.

### 7.1 Code Reusability

Inheritance, composition, and shared methods allow developers to reuse existing functionality.

### 7.2 Maintainability

Organizing related data and behavior makes code easier to understand, modify, and maintain.

### 7.3 Modularity

Objects provide logical boundaries that help separate different responsibilities within an application.

### 7.4 Encapsulation

Encapsulation helps control access to internal state and reduces unintended modifications.

### 7.5 Extensibility

Well-designed object-oriented systems can be extended with new functionality without unnecessarily changing existing components.

### 7.6 Scalability

OOP can help organize complex applications into manageable components, making them easier to evolve as requirements grow.

---

## 8. Limitations of OOP

Although OOP is useful, it is not the best solution for every programming problem.

### 8.1 Increased Complexity

Poorly designed class hierarchies and unnecessary abstractions can make code difficult to understand.

### 8.2 Overengineering

Using classes and inheritance for simple problems can introduce unnecessary complexity.

### 8.3 Tight Coupling

Poorly designed inheritance relationships can create strong dependencies between classes.

### 8.4 Difficult State Management

Mutable object state can make application behavior harder to predict, especially when multiple components modify shared objects.

### 8.5 Inappropriate Inheritance

Not every relationship should be represented through inheritance. Composition may provide a more flexible alternative.

---

## 9. When to Use OOP

OOP is particularly useful when an application contains multiple entities with related data, behaviors, and independent states.

### Suitable Use Cases

- **Banking Systems:** Accounts, transactions, customers, and payment operations.
- **E-commerce Applications:** Products, orders, carts, customers, and payments.
- **ERP Systems:** Users, organizations, branches, inventory, and sales.
- **Game Development:** Players, enemies, characters, and game objects.
- **Management Systems:** Employees, departments, projects, and resources.

### When OOP May Not Be Necessary

- Small scripts with simple operations.
- One-time data transformation tasks.
- Simple utility functions.
- Applications where functional or procedural approaches provide a simpler solution.

**Best approach:** Choose the programming paradigm that makes the code easiest to understand, maintain, and extend.

---

## 10. Best Practices

Follow these practices when designing object-oriented JavaScript applications.

1. **Follow Single Responsibility:** Keep each class focused on a clearly defined responsibility.
2. **Encapsulate Internal State:** Use private fields when direct external access should be restricted.
3. **Prefer Composition When Appropriate:** Avoid unnecessary inheritance hierarchies.
4. **Avoid Overengineering:** Do not introduce classes when simple functions or objects are sufficient.
5. **Keep Methods Focused:** Each method should perform a well-defined operation.
6. **Reduce Tight Coupling:** Design components with clear boundaries and minimal unnecessary dependencies.
7. **Use Meaningful Names:** Choose descriptive names for classes, properties, and methods.
8. **Favor Explicit Behavior:** Make object state changes and dependencies easy to understand.

---

## 11. Summary

Object-Oriented Programming is a programming paradigm that organizes software around objects containing data and behavior.

The key concepts include:

- **Objects:** Represent entities with properties and methods.
- **State:** Represents an object's current data.
- **Behavior:** Represents the operations an object can perform.
- **Identity:** Distinguishes one object from another.
- **Encapsulation:** Controls access to internal state.
- **Inheritance:** Enables objects to reuse existing functionality through inheritance relationships.
- **Polymorphism:** Allows different objects to provide different implementations of common behavior.
- **Abstraction:** Hides implementation details behind a simpler interface.

JavaScript supports OOP through objects, constructor functions, prototypes, and ES6 classes.

Understanding these fundamentals provides the foundation for building maintainable and extensible object-oriented applications.

---

## 12. References

- [MDN – Object-Oriented Programming](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Advanced_JavaScript_objects)
- [MDN – Working with Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)
- [MDN – Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
- [MDN – Inheritance and the Prototype Chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain)
- [MDN – JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [ECMAScript Language Specification](https://tc39.es/ecma262/)

---

**Previous:** [OOP Overview](README.md)

**Next:** [Objects](objects.md)
