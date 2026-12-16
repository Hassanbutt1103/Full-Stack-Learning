# Object-Oriented Programming (OOP)

A complete guide to Object-Oriented Programming from beginner to advanced level using JavaScript.

---

# Table of Contents

1. Introduction to OOP
2. What is Programming Paradigm?
3. What is Object?
4. What is Class?
5. Properties and Methods
6. Constructor
7. The Four Pillars of OOP
8. Encapsulation
9. Abstraction
10. Inheritance
11. Polymorphism
12. Method Overloading
13. Method Overriding
14. Static Properties and Methods
15. Getters and Setters
16. Access Modifiers
17. Composition
18. Association, Aggregation & Composition
19. Interfaces
20. Abstract Classes
21. this Keyword
22. super Keyword
23. Prototype and Prototypal Inheritance
24. SOLID Principles
25. Design Patterns
26. OOP vs Functional Programming
27. Real-World OOP Examples
28. OOP Interview Questions
29. Complete Learning Roadmap

---

# 1. Introduction to OOP

OOP stands for Object-Oriented Programming.

OOP aik programming paradigm hai jahan hum software ko Objects aur Classes ki form mein organize karte hain.

Iska main purpose code ko:

- Reusable banana.
- Maintainable banana.
- Organized rakhna.
- Secure rakhna.
- Complex applications ko manage karna.

### Real-World Example

Suppose hum Facebook jaisi application bana rahe hain.

Application mein different entities hongi:

- User
- Post
- Comment
- Like
- Message
- Notification

Hum har entity ko aik Object ki form mein represent kar sakte hain.

Example:

```javascript
const user = {
  name: "Hassan",
  email: "hassan@example.com",
  age: 24,

  login() {
    console.log("User logged in");
  },

  logout() {
    console.log("User logged out");
  }
};
```

Yahan user aik object hai jiske paas properties aur methods hain.

---

# 2. What is Programming Paradigm?

Programming Paradigm ka matlab programming karne ka aik particular style ya approach hai.

Different programming paradigms:

### 1. Procedural Programming

Is mein program ko functions aur step-by-step instructions mein organize kiya jata hai.

```javascript
function login(username, password) {
  console.log("Checking credentials...");
}

function logout() {
  console.log("User logged out");
}

login("Hassan", "123456");
```

### 2. Object-Oriented Programming

Is mein code ko objects aur classes mein organize kiya jata hai.

```javascript
class User {
  login() {
    console.log("User logged in");
  }

  logout() {
    console.log("User logged out");
  }
}

const user = new User();

user.login();
```

### 3. Functional Programming

Is mein functions aur data transformations par focus hota hai.

```javascript
const numbers = [1, 2, 3, 4];

const doubled = numbers.map(num => num * 2);

console.log(doubled);
```

---

# 3. What is Object?

Object aik collection hota hai jisme data aur functionality store hoti hai.

Object mein generally do cheezein hoti hain:

1. Properties: Object ka data.
2. Methods: Object ke functions.

### Example

```javascript
const student = {
  name: "Hassan",
  age: 24,
  course: "Computer Science",

  study() {
    console.log("Student is studying");
  }
};

console.log(student.name);

student.study();
```

Output:

```text
Hassan
Student is studying
```

### Properties vs Methods

| Properties | Methods |
|---|---|
| Data store karti hain | Operations perform karte hain |
| name | login() |
| age | logout() |
| email | sendMessage() |
| password | changePassword() |

---

# 4. What is Class?

Class aik blueprint ya template hoti hai jiske through hum multiple objects create kar sakte hain.

### Real-World Example

Suppose aik Car company different cars manufacture karti hai.

Har car mein:

- Brand
- Model
- Color
- Speed

hoti hai.

Car class blueprint hogi aur actual cars objects hongi.

### Implementation

```javascript
class Car {
  constructor(brand, model, color) {
    this.brand = brand;
    this.model = model;
    this.color = color;
  }

  start() {
    console.log(`${this.brand} is starting`);
  }
}

const car1 = new Car("Toyota", "Corolla", "White");

const car2 = new Car("Honda", "Civic", "Black");

console.log(car1.brand);

car1.start();
```

Yahan:

- Car = Class
- car1 = Object
- car2 = Object
- brand = Property
- start() = Method

### Important

Aik class se multiple objects create ho sakte hain.

Har object ke paas apna independent instance data hota hai.

---

# 5. Properties and Methods

### Properties

Properties object ki characteristics ya information store karti hain.

```javascript
class User {
  constructor() {
    this.name = "Hassan";
    this.age = 24;
    this.email = "hassan@example.com";
  }
}
```

### Methods

Methods class ke andar define kiye jane wale functions hote hain.

```javascript
class User {
  login() {
    console.log("Login successful");
  }

  logout() {
    console.log("Logout successful");
  }
}
```

### Combined Example

```javascript
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  login() {
    console.log(`${this.name} logged in`);
  }
}

const user = new User("Hassan", "hassan@example.com");

user.login();
```

---

# 6. Constructor

Constructor aik special method hai jo object create hone par automatically execute hota hai.

Iska main purpose object ki initial properties initialize karna hai.

### Example

```javascript
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }
}

const user1 = new User("Hassan", "hassan@example.com");

const user2 = new User("Ali", "ali@example.com");

console.log(user1.name);
console.log(user2.name);
```

Output:

```text
Hassan
Ali
```

### Constructor ke Benefits

- Initial values set karna.
- Object initialize karna.
- Reusable object creation.
- Required properties assign karna.

JavaScript class mein constructor ka naam `constructor` hi hota hai aur aik class mein sirf aik constructor define hota hai.

---

# 7. The Four Pillars of OOP

OOP ke four fundamental pillars hain:

1. Encapsulation
2. Abstraction
3. Inheritance
4. Polymorphism

Ye OOP ke sab se important concepts hain.

---

# 8. Encapsulation

Encapsulation ka matlab data aur us data par kaam karne wale methods ko aik single unit (class) mein organize karna hai.

Iska aik important aspect data ko direct external access se protect karna hai.

### Real-World Example

Bank Account:

Suppose user ke bank account mein 100,000 rupees hain.

User ko directly balance change karne ki permission nahi honi chahiye.

Balance controlled methods ke through update hona chahiye.

### Implementation

```javascript
class BankAccount {
  #balance = 0;

  deposit(amount) {
    if (amount <= 0) {
      console.log("Invalid amount");
      return;
    }

    this.#balance += amount;
  }

  getBalance() {
    return this.#balance;
  }
}

const account = new BankAccount();

account.deposit(5000);

console.log(account.getBalance());
```

Output:

```text
5000
```

Agar hum direct access karne ki koshish karein:

```javascript
console.log(account.#balance);
```

JavaScript error throw karega.

### Benefits

- Data protection.
- Controlled access.
- Maintainable code.
- Better validation.
- Reduced accidental modification.

---

# 9. Abstraction

Abstraction ka matlab unnecessary internal implementation details hide karna aur user ko sirf required functionality provide karna hai.

### Real-World Example

Car drive karte waqt:

- Accelerator press karte ho.
- Brake press karte ho.
- Steering use karte ho.

Lekin engine internally fuel injection aur combustion kaise perform karta hai, ye driver ko manually manage nahi karna parta.

Ye abstraction hai.

### JavaScript Example

```javascript
class Payment {
  pay(amount) {
    this.validate(amount);
    this.processPayment(amount);
  }

  validate(amount) {
    if (amount <= 0) {
      throw new Error("Invalid amount");
    }
  }

  processPayment(amount) {
    console.log(`Processing payment: ${amount}`);
  }
}

const payment = new Payment();

payment.pay(500);
```

Yahan user ko sirf `pay()` method call karna hai.

Internal validation aur processing class handle kar rahi hai.

### Benefits

- Complexity hide hoti hai.
- Simple interface milta hai.
- Internal implementation change karna easy hota hai.
- Code manageable rehta hai.

Note: JavaScript mein Java ya C++ jaisa native `abstract` class keyword nahi hai. Abstraction conventions aur patterns ke through implement ki ja sakti hai.

---

# 10. Inheritance

Inheritance ka matlab aik class doosri class ki properties aur methods inherit kar sakti hai.

Is se code reuse hota hai.

### Real-World Example

Suppose hum application mein different types ke users create kar rahe hain:

- Admin
- Customer
- Seller

In sab mein common properties hongi:

- Name
- Email
- Login
- Logout

Hum aik Parent class bana sakte hain aur child classes usay extend kar sakti hain.

### Implementation

```javascript
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  login() {
    console.log(`${this.name} logged in`);
  }

  logout() {
    console.log(`${this.name} logged out`);
  }
}

class Admin extends User {
  deleteUser() {
    console.log("User deleted");
  }
}

const admin = new Admin("Hassan", "hassan@example.com");

admin.login();

admin.deleteUser();
```

Yahan:

- User = Parent Class
- Admin = Child Class
- extends = Inheritance keyword

### Types of Inheritance

1. Single Inheritance
2. Multilevel Inheritance
3. Hierarchical Inheritance

JavaScript classes directly multiple class inheritance support nahi karti.

### Multilevel Example

```javascript
class Animal {
  eat() {
    console.log("Eating");
  }
}

class Mammal extends Animal {
  walk() {
    console.log("Walking");
  }
}

class Dog extends Mammal {
  bark() {
    console.log("Barking");
  }
}

const dog = new Dog();

dog.eat();
dog.walk();
dog.bark();
```

Dog ko Animal aur Mammal dono ke methods mil rahe hain.

---

# 11. Polymorphism

Polymorphism ka matlab one interface, multiple forms hai.

Yani same method ya interface different objects mein different behavior perform kar sakta hai.

### Real-World Example

Different animals ki sound:

- Dog → Bark
- Cat → Meow
- Cow → Moo

Method same hai: `makeSound()`

Lekin behavior different hai.

### Implementation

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

const dog = new Dog();
const cat = new Cat();

dog.makeSound();
cat.makeSound();
```

Output:

```text
Dog barks
Cat meows
```

### Benefits

- Flexible code.
- Reusability.
- Easy extension.
- Common interface.
- Reduced code duplication.

---

# 12. Method Overloading

Method Overloading ka matlab same method name ke multiple versions banana, lekin different parameters ke saath.

JavaScript traditional method overloading directly support nahi karta.

Lekin default parameters ya arguments ke through similar behavior implement kar sakte hain.

### Example

```javascript
class Calculator {
  add(a, b, c) {
    if (c !== undefined) {
      return a + b + c;
    }

    return a + b;
  }
}

const calculator = new Calculator();

console.log(calculator.add(10, 20));

console.log(calculator.add(10, 20, 30));
```

Output:

```text
30
60
```

Java aur C++ mein traditional method overloading supported hai.

---

# 13. Method Overriding

Method Overriding mein child class parent class ke existing method ko apne behavior ke according redefine karti hai.

### Example

```javascript
class User {
  role() {
    console.log("Normal User");
  }
}

class Admin extends User {
  role() {
    console.log("Administrator");
  }
}

const admin = new Admin();

admin.role();
```

Output:

```text
Administrator
```

Yahan Admin ne parent class ke `role()` method ko override kiya hai.

---

# 14. Static Properties and Methods

Static methods aur properties class se belong karti hain, individual objects se nahi.

Inhein class ke naam se access kiya jata hai.

### Example

```javascript
class MathHelper {
  static PI = 3.14159;

  static square(number) {
    return number * number;
  }
}

console.log(MathHelper.PI);

console.log(MathHelper.square(5));
```

Output:

```text
3.14159
25
```

Static method ko call karne ke liye object create karna zaroori nahi.

### Applications

- Utility functions.
- Helper methods.
- Configuration values.
- Shared class-level functionality.

---

# 15. Getters and Setters

Getters aur Setters properties ko access aur modify karne ka controlled mechanism provide karte hain.

### Getter

Property ki value retrieve karne ke liye use hota hai.

### Setter

Property ki value update karne ke liye use hota hai.

### Example

```javascript
class User {
  constructor(name) {
    this._name = name;
  }

  get name() {
    return this._name;
  }

  set name(value) {
    if (value.length < 3) {
      throw new Error("Name is too short");
    }

    this._name = value;
  }
}

const user = new User("Hassan");

console.log(user.name);

user.name = "Ahmed";

console.log(user.name);
```

Getter aur setter property ki read/write operations ko control karte hain.

---

# 16. Access Modifiers

Access Modifiers decide karte hain ke class ke data aur methods ko kahan se access kiya ja sakta hai.

Common access modifiers:

1. Public
2. Private
3. Protected

### Public

Har jagah accessible hota hai.

```javascript
class User {
  name = "Hassan";
}

const user = new User();

console.log(user.name);
```

### Private

Class ke andar accessible hota hai.

JavaScript mein `#` private fields aur methods ke liye use hota hai.

```javascript
class User {
  #password = "123456";

  checkPassword() {
    return this.#password;
  }
}
```

### Protected

Protected members parent aur child classes mein accessible hote hain.

JavaScript mein native `protected` access modifier nahi hai.

TypeScript mein `protected` keyword available hai.

```typescript
class User {
  protected name = "Hassan";
}

class Admin extends User {
  showName() {
    console.log(this.name);
  }
}
```

---

# 17. Composition

Composition ka matlab aik object ke andar doosre objects ko combine karke complex functionality create karna hai.

Ye "has-a" relationship represent karta hai.

### Real-World Example

Car ke paas:

- Engine
- Wheels
- Music System

Car in components ko use karti hai.

### Implementation

```javascript
class Engine {
  start() {
    console.log("Engine started");
  }
}

class Wheels {
  rotate() {
    console.log("Wheels rotating");
  }
}

class Car {
  constructor() {
    this.engine = new Engine();
    this.wheels = new Wheels();
  }

  drive() {
    this.engine.start();
    this.wheels.rotate();

    console.log("Car is moving");
  }
}

const car = new Car();

car.drive();
```

### Composition vs Inheritance

Inheritance = Is-a relationship.

Composition = Has-a relationship.

Example:

- Dog is an Animal.
- Car has an Engine.

Modern software engineering mein unnecessary inheritance ke bajaye composition ko prefer kiya jata hai.

---

# 18. Association, Aggregation & Composition

Ye object relationships ke concepts hain.

### Association

Do independent objects aik doosre ke saath interact karte hain.

Example:

Teacher teaches Student.

Dono independently exist kar sakte hain.

### Aggregation

Weak whole-part relationship hoti hai.

Example:

Department has Teachers.

Department remove ho jaye to teachers independently exist kar sakte hain.

### Composition

Strong whole-part relationship hoti hai.

Example:

House has Rooms.

Conceptually, room ka lifecycle house ke saath closely connected hota hai.

### Difference

| Association | Aggregation | Composition |
|---|---|---|
| General relationship | Weak ownership | Strong ownership |
| Independent objects | Independent parts | Dependent lifecycle |
| Uses/knows | Has-a | Part-of |

---

# 19. Interfaces

Interface aik contract define karta hai ke kisi object ya class mein kaun se methods aur properties honi chahiye.

JavaScript mein native `interface` keyword nahi hota.

TypeScript interfaces provide karta hai.

### Example

```typescript
interface PaymentMethod {
  pay(amount: number): void;
}

class PayPal implements PaymentMethod {
  pay(amount: number): void {
    console.log(`Paid ${amount} using PayPal`);
  }
}

class Paystack implements PaymentMethod {
  pay(amount: number): void {
    console.log(`Paid ${amount} using Paystack`);
  }
}

const payment1 = new PayPal();

const payment2 = new Paystack();

payment1.pay(500);
payment2.pay(1000);
```

Dono classes same interface implement kar rahi hain lekin payment processing ka behavior different hai.

### Benefits

- Standard structure.
- Type safety.
- Loose coupling.
- Better maintainability.
- Easier testing.

---

# 20. Abstract Classes

Abstract Class aik base class hoti hai jo directly instantiate nahi hoti.

Iska purpose child classes ko common structure provide karna hai.

JavaScript mein native abstract class syntax nahi hai, lekin TypeScript support karta hai.

### TypeScript Example

```typescript
abstract class Animal {
  abstract makeSound(): void;

  sleep() {
    console.log("Sleeping");
  }
}

class Dog extends Animal {
  makeSound() {
    console.log("Barking");
  }
}

const dog = new Dog();

dog.makeSound();

dog.sleep();
```

Abstract methods child classes mein implement karna zaroori hota hai.

---

# 21. this Keyword

`this` current execution context ke object ko refer karta hai.

Class ke methods mein generally `this` current instance ko represent karta hai.

### Example

```javascript
class User {
  constructor(name) {
    this.name = name;
  }

  showName() {
    console.log(this.name);
  }
}

const user = new User("Hassan");

user.showName();
```

Yahan `this.name` current user object ki name property ko access kar raha hai.

### Important

JavaScript mein `this` ka behavior depend karta hai ke function kis tarah call hua hai.

Arrow functions apna `this` create nahi kartin; ye surrounding lexical context se `this` leti hain.

---

# 22. super Keyword

`super` keyword parent class ke constructor aur methods ko access karne ke liye use hota hai.

### Parent Constructor

```javascript
class User {
  constructor(name) {
    this.name = name;
  }
}

class Admin extends User {
  constructor(name, role) {
    super(name);

    this.role = role;
  }
}

const admin = new Admin("Hassan", "Admin");

console.log(admin.name);
console.log(admin.role);
```

### Parent Method

```javascript
class Animal {
  makeSound() {
    console.log("Animal sound");
  }
}

class Dog extends Animal {
  makeSound() {
    super.makeSound();

    console.log("Dog barks");
  }
}
```

Derived class constructor mein `this` use karne se pehle `super()` call karna zaroori hai.

---

# 23. Prototype and Prototypal Inheritance

JavaScript prototype-based language hai.

JavaScript mein objects doosre objects se properties aur methods inherit kar sakte hain.

Is mechanism ko Prototypal Inheritance kehte hain.

### Example

```javascript
const animal = {
  eat() {
    console.log("Eating");
  }
};

const dog = Object.create(animal);

dog.bark = function () {
  console.log("Barking");
};

dog.eat();

dog.bark();
```

Yahan:

- animal = Prototype object.
- dog = Child object.
- dog animal ke `eat()` method ko inherit kar raha hai.

### Prototype Chain

Agar object ke andar koi property nahi milti, JavaScript uske prototype mein search karta hai.

Ye search prototype chain ke through continue hoti hai.

---

# 24. SOLID Principles

SOLID software design ke five important principles hain.

Ye maintainable, flexible aur scalable applications develop karne mein help karte hain.

## S — Single Responsibility Principle

Aik class ki sirf aik primary responsibility honi chahiye.

Bad Example:

```javascript
class User {
  saveUser() {}

  sendEmail() {}

  generateReport() {}
}
```

Better Approach:

```javascript
class UserRepository {
  saveUser() {}
}

class EmailService {
  sendEmail() {}
}

class ReportService {
  generateReport() {}
}
```

Har class apni separate responsibility handle kar rahi hai.

## O — Open/Closed Principle

Software entities extension ke liye open aur modification ke liye closed honi chahiye.

Yani existing code ko baar baar modify kiye baghair new functionality add kar saken.

## L — Liskov Substitution Principle

Child class ko parent class ki jagah use karne par program ka expected behavior break nahi hona chahiye.

## I — Interface Segregation Principle

Large interfaces ke bajaye small aur specific interfaces create karo.

Classes ko unnecessary methods implement karne par force nahi karna chahiye.

## D — Dependency Inversion Principle

High-level modules ko low-level modules ki concrete implementation par directly depend nahi karna chahiye.

Dono abstractions par depend karein.

---

# 25. Design Patterns

Design Patterns reusable software design solutions hain.

Ye common software engineering problems ko solve karne ke proven approaches hain.

### Creational Patterns

Objects create karne ke tareeqe define karte hain.

1. Singleton
2. Factory
3. Builder
4. Prototype

### Structural Patterns

Objects aur classes ko organize karte hain.

1. Adapter
2. Decorator
3. Facade
4. Proxy
5. Composite

### Behavioral Patterns

Objects ke darmiyan communication aur behavior define karte hain.

1. Observer
2. Strategy
3. Command
4. Iterator
5. State
6. Mediator

### Example: Singleton Pattern

Singleton ensure karta hai ke aik class ka sirf aik shared instance create ho.

```javascript
class Database {
  constructor() {
    if (Database.instance) {
      return Database.instance;
    }

    this.connection = "Database Connected";

    Database.instance = this;
  }
}

const db1 = new Database();

const db2 = new Database();

console.log(db1 === db2);
```

Output:

```text
true
```

Note: Production systems mein Singleton ko carefully use karna chahiye, especially testing aur shared mutable state ke context mein.

---

# 26. OOP vs Functional Programming

| OOP | Functional Programming |
|---|---|
| Objects aur Classes | Functions |
| Encapsulation | Data transformations |
| Inheritance | Function composition |
| Polymorphism | Higher-order functions |
| Mutable state common | Immutability preferred |
| Object-based organization | Function-based organization |

### OOP Example

```javascript
class Calculator {
  add(a, b) {
    return a + b;
  }
}

const calculator = new Calculator();

console.log(calculator.add(10, 20));
```

### Functional Example

```javascript
function add(a, b) {
  return a + b;
}

console.log(add(10, 20));
```

Dono approaches useful hain. Modern applications mein OOP aur Functional Programming ko combine bhi kiya jata hai.

---

# 27. Real-World OOP Example

Suppose hum e-commerce application bana rahe hain.

Application mein:

- User
- Product
- Cart
- Order
- Payment

entities hongi.

### User Class

```javascript
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  login() {
    console.log(`${this.name} logged in`);
  }
}
```

### Product Class

```javascript
class Product {
  constructor(name, price) {
    this.name = name;
    this.price = price;
  }
}
```

### Cart Class

```javascript
class Cart {
  constructor() {
    this.products = [];
  }

  addProduct(product) {
    this.products.push(product);
  }

  calculateTotal() {
    return this.products.reduce(
      (total, product) => total + product.price,
      0
    );
  }
}
```

### Payment Class

```javascript
class Payment {
  pay(amount) {
    console.log(`Payment processing: ${amount}`);
  }
}
```

### Usage

```javascript
const user = new User("Hassan", "hassan@example.com");

const product1 = new Product("Laptop", 100000);

const product2 = new Product("Mouse", 2000);

const cart = new Cart();

cart.addProduct(product1);

cart.addProduct(product2);

const total = cart.calculateTotal();

const payment = new Payment();

user.login();

payment.pay(total);
```

Output:

```text
Hassan logged in
Payment processing: 102000
```

Ye example show karta hai ke complex application ko multiple classes mein divide karke organize kiya ja sakta hai.

Production application mein authentication, validation, database persistence aur actual payment gateway integration alag responsibilities hongi.

---

# 28. OOP Interview Questions

### Beginner Questions

1. What is OOP?
2. What is a Class?
3. What is an Object?
4. What is a Constructor?
5. What are Properties and Methods?
6. What is Encapsulation?
7. What is Abstraction?
8. What is Inheritance?
9. What is Polymorphism?
10. What is the difference between Class and Object?

### Intermediate Questions

1. Difference between Encapsulation and Abstraction?
2. Difference between Inheritance and Composition?
3. What is Method Overriding?
4. What is Method Overloading?
5. What are Static Methods?
6. What is the Prototype Chain?
7. What is the difference between Public and Private?
8. What are Getters and Setters?
9. What is the difference between Association and Composition?
10. What is the difference between Interface and Abstract Class?

### Advanced Questions

1. Explain SOLID Principles.
2. What are Design Patterns?
3. Explain Dependency Injection.
4. What is Loose Coupling?
5. What is High Cohesion?
6. Explain Factory Pattern.
7. Explain Observer Pattern.
8. What is Dependency Inversion?
9. How does JavaScript Prototypal Inheritance work?
10. Composition vs Inheritance: Which one should you prefer?

---

# 29. Complete OOP Learning Roadmap

Recommended learning sequence:

## Phase 1: Fundamentals

- Programming Paradigms
- Objects
- Classes
- Properties
- Methods
- Constructors
- this Keyword

## Phase 2: Four Pillars

- Encapsulation
- Abstraction
- Inheritance
- Polymorphism

## Phase 3: Advanced OOP

- Method Overloading
- Method Overriding
- Static Methods
- Getters and Setters
- Access Modifiers
- Composition
- Interfaces
- Abstract Classes
- Prototype Chain

## Phase 4: Software Design

- SOLID Principles
- Design Patterns
- Dependency Injection
- Loose Coupling
- High Cohesion
- Composition over Inheritance

## Phase 5: Practical Projects

1. Banking Management System
2. Library Management System
3. Student Management System
4. E-commerce Cart
5. Payment Processing System
6. Employee Management System
7. Inventory Management System

---

# 30. Recommended Learning Resources

### JavaScript OOP

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_classes

### TypeScript Documentation

https://www.typescriptlang.org/docs/

### Refactoring Guru — Design Patterns

https://refactoring.guru/design-patterns

### SOLID Principles

https://www.freecodecamp.org/news/solid-principles-explained-in-plain-english/

### Roadmap.sh

https://roadmap.sh/

---

# Final Thoughts

OOP ka main purpose sirf classes aur objects create karna nahi hai.

Iska real purpose complex software ko reusable, maintainable, modular aur scalable banana hai.

**Remember:**

Learn Concept → Understand Real-World Example → Implement in JavaScript → Build Small Project → Apply SOLID Principles.

Happy Coding! 🚀