# React Props

React mein **Props (Properties)** ka use ek component se doosre component ko data pass karne ke liye hota hai.

Props ki madad se hum components ko reusable aur dynamic bana sakte hain. Parent component apne child component ko data provide karta hai aur child component us data ko receive karke UI mein display karta hai.

Is README mein hum React Props ko basic se advanced level tak examples ke sath samjhenge.

## Table of Contents

1. What are Props?
2. Why Do We Need Props?
3. How Props Work
4. Passing Props
5. Receiving Props
6. Props Destructuring
7. Different Data Types in Props
8. Passing Multiple Props
9. Props Are Read-Only
10. Default Props Values
11. Props vs State
12. Passing Functions as Props
13. Passing Arrays and Objects
14. Props with Conditional Rendering
15. The children Prop
16. Props Drilling
17. Component Reusability
18. Spread Props
19. Props in TypeScript
20. PropTypes
21. Common Mistakes
22. Best Practices
23. Interview Questions
24. Practice Tasks
25. Official Resources

---

# 1. What are Props?

**Props** ka full form Properties hai.

React mein Props ek mechanism hai jiski madad se parent component apne child component ko data pass karta hai.

Example ke taur par, agar aapke paas `User` component hai aur aap us mein different users ka name show karna chahte hain, to Props use kar sakte hain.

### Example

```jsx
function User() {
  return <h2>Hassan</h2>;
}

function App() {
  return (
    <div>
      <User />
    </div>
  );
}
```

Is example mein name directly `User` component mein likha hua hai.

Agar humein multiple users show karne hon to har user ke liye alag component banana padega ya component ke andar data change karna padega.

Props ki madad se hum ek hi component ko different data ke sath reuse kar sakte hain.

---

# 2. Why Do We Need Props?

Props ka main purpose components ke darmiyan data share karna aur components ko reusable banana hai.

### Props ke Important Benefits

1. Parent se child component ko data pass kar sakte hain.
2. Components reusable ban jate hain.
3. Code duplication kam hoti hai.
4. Components ko dynamic bana sakte hain.
5. Application ka code maintain karna easy hota hai.
6. Components ke darmiyan communication possible hoti hai.

### Real-Life Examples

- User profile mein different users ka name show karna.
- Product card mein product name aur price display karna.
- Button component mein different text aur colors pass karna.
- Navbar mein menu items pass karna.
- Blog card mein title, description aur image pass karna.

---

# 3. How Props Work

React mein data generally parent component se child component ki taraf flow karta hai.

Isay **One-Way Data Flow** kehte hain.

Example:

```text
        Parent Component
               |
               | Props
               |
               v
         Child Component
               |
               v
             UI
```

Parent component data pass karta hai aur child component us data ko receive karta hai.

### Example

```jsx
function Parent() {
  return <Child name="Hassan" />;
}

function Child(props) {
  return <h2>Hello {props.name}</h2>;
}
```

Yahan:

- `Parent` parent component hai.
- `Child` child component hai.
- `name="Hassan"` ek prop hai.
- `props.name` child component mein value access karta hai.

Output:

```text
Hello Hassan
```

---

# 4. Passing Props

Parent component se child component ko data pass karne ke liye JSX attributes use karte hain.

### Syntax

```jsx
<ChildComponent propName="value" />
```

### Example

```jsx
function App() {
  return (
    <div>
      <User name="Hassan" />
      <User name="Ali" />
      <User name="Ahmed" />
    </div>
  );
}

function User(props) {
  return <h2>{props.name}</h2>;
}
```

Output:

```text
Hassan
Ali
Ahmed
```

Yahan humne same `User` component ko three different values ke sath reuse kiya hai.

---

# 5. Receiving Props

Child component ke andar Props receive karne ke liye function component ka parameter use hota hai.

### Example

```jsx
function User(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.email}</p>
    </div>
  );
}
```

Parent component:

```jsx
function App() {
  return (
    <User
      name="Hassan"
      email="hassan@example.com"
    />
  );
}
```

Yahan `props` ek object hai jismein parent se pass ki gayi properties available hoti hain.

Conceptually object kuch is tarah hoga:

```jsx
{
  name: "Hassan",
  email: "hassan@example.com"
}
```

Is liye hum values access kar sakte hain:

```jsx
props.name
props.email
```

---

# 6. Props Destructuring

JavaScript Destructuring ki madad se Props object se required properties directly extract kar sakte hain.

### Without Destructuring

```jsx
function User(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.email}</p>
      <p>{props.age}</p>
    </div>
  );
}
```

### With Destructuring

```jsx
function User({ name, email, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
      <p>{age}</p>
    </div>
  );
}
```

Parent component:

```jsx
function App() {
  return (
    <User
      name="Hassan"
      email="hassan@example.com"
      age={24}
    />
  );
}
```

Destructuring se code clean aur readable ho jata hai.

**Remember:** `props` aur `{ name, email, age }` dono props receive karne ke valid tareeqe hain.

---

# 7. Different Data Types in Props

React Props mein different JavaScript data types pass kar sakte hain.

## A. String Props

String values pass karne ke liye quotes use karte hain.

```jsx
function App() {
  return <User name="Hassan" />;
}

function User({ name }) {
  return <h2>{name}</h2>;
}
```

## B. Number Props

Number values pass karne ke liye curly braces use karte hain.

```jsx
function App() {
  return <User age={24} />;
}

function User({ age }) {
  return <h2>Age: {age}</h2>;
}
```

## C. Boolean Props

Boolean values `true` aur `false` hoti hain.

```jsx
function App() {
  return <User isActive={true} />;
}

function User({ isActive }) {
  return (
    <h2>
      {isActive ? "Active User" : "Inactive User"}
    </h2>
  );
}
```

Boolean true ke liye shorthand bhi use kar sakte hain:

```jsx
<User isActive />
```

Ye is ke equivalent hai:

```jsx
<User isActive={true} />
```

## D. Array Props

Parent component se array pass kar sakte hain.

```jsx
function App() {
  const skills = ["React", "Node.js", "MongoDB"];

  return <Skills skills={skills} />;
}

function Skills({ skills }) {
  return (
    <ul>
      {skills.map((skill, index) => (
        <li key={index}>{skill}</li>
      ))}
    </ul>
  );
}
```

Yahan `skills` array child component ko Props ke through pass hui hai.

## E. Object Props

Object bhi Props ke through pass kar sakte hain.

```jsx
function App() {
  const user = {
    name: "Hassan",
    email: "hassan@example.com",
    age: 24,
  };

  return <User user={user} />;
}

function User({ user }) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
      <p>{user.age}</p>
    </div>
  );
}
```

## F. Function Props

Parent component se child component ko function bhi pass kar sakte hain.

```jsx
function App() {
  function sayHello() {
    alert("Hello Hassan!");
  }

  return <Child onClick={sayHello} />;
}

function Child({ onClick }) {
  return <button onClick={onClick}>Click Me</button>;
}
```

Is concept ko detail mein aage explain kiya gaya hai.

---

# 8. Passing Multiple Props

Ek component ko multiple Props pass kar sakte hain.

```jsx
function App() {
  return (
    <User
      name="Hassan"
      age={24}
      email="hassan@example.com"
      isActive={true}
    />
  );
}

function User({ name, age, email, isActive }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Email: {email}</p>
      <p>Status: {isActive ? "Active" : "Inactive"}</p>
    </div>
  );
}
```

Har prop ka apna naam aur value hoti hai.

---

# 9. Props Are Read-Only

React mein Props **Read-Only** hoti hain.

Is ka matlab hai child component parent se receive ki gayi Props ko directly modify nahi kar sakta.

### Wrong Approach

```jsx
function User(props) {
  props.name = "Ali";

  return <h2>{props.name}</h2>;
}
```

Ye approach incorrect hai kyun ke Props ko directly modify nahi karna chahiye.

### Correct Approach

Agar data change karna ho to parent component mein state manage karein aur updated value Props ke through child ko pass karein.

```jsx
import { useState } from "react";

function Parent() {
  const [name, setName] = useState("Hassan");

  return (
    <div>
      <Child name={name} />

      <button onClick={() => setName("Ali")}>
        Change Name
      </button>
    </div>
  );
}

function Child({ name }) {
  return <h2>{name}</h2>;
}
```

Yahan:

1. Parent state manage karta hai.
2. Parent `name` child ko pass karta hai.
3. Button click par parent state update hoti hai.
4. Child ko updated prop milta hai.
5. UI update ho jati hai.

---

# 10. Default Props Values

Kabhi parent component kisi prop ki value pass nahi karta.

Aisi situation mein child component ke andar default value define kar sakte hain.

### Example

```jsx
function User({ name = "Guest" }) {
  return <h2>Hello {name}</h2>;
}
```

Parent:

```jsx
function App() {
  return (
    <div>
      <User name="Hassan" />
      <User />
    </div>
  );
}
```

Output:

```text
Hello Hassan
Hello Guest
```

Yahan agar `name` prop undefined ho to default value `"Guest"` use hogi.

Important: Default parameter `undefined` ke liye apply hota hai, `null` ke liye nahi.

### Multiple Default Values

```jsx
function Product({
  name = "Unknown Product",
  price = 0,
  category = "General",
}) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Price: {price}</p>
      <p>Category: {category}</p>
    </div>
  );
}
```

---

# 11. Props vs State

React mein Props aur State dono data manage karne ke important concepts hain, lekin inka purpose different hai.

| Props | State |
|---|---|
| Parent se child ko data pass hota hai. | Component ka apna data hota hai. |
| Child component Props ko directly modify nahi karta. | Setter function se State update hoti hai. |
| Parent Props provide karta hai. | Component State manage karta hai. |
| Read-only input ki tarah treat hoti hain. | Changing data store karti hai. |
| New Props milne par component re-render ho sakta hai. | State update hone par component re-render ho sakta hai. |

### Example

```jsx
import { useState } from "react";

function Parent() {
  const [name, setName] = useState("Hassan");

  return <Child name={name} />;
}

function Child({ name }) {
  return <h2>{name}</h2>;
}
```

Yahan:

- `name` parent component ki State hai.
- `name` child component ke liye Prop hai.

**Simple Difference:**

State data ko component ke andar manage karti hai, jabke Props data ko components ke darmiyan pass karti hain.

---

# 12. Passing Functions as Props

React mein parent component apna function child component ko Props ke through pass kar sakta hai.

Is technique se child component parent component mein defined function ko trigger kar sakta hai.

### Example

```jsx
function Parent() {
  function showMessage() {
    alert("Hello from Parent!");
  }

  return <Child onClick={showMessage} />;
}

function Child({ onClick }) {
  return (
    <button onClick={onClick}>
      Click Me
    </button>
  );
}
```

### Explanation

1. Parent component mein `showMessage` function define hai.
2. Parent function ko `onClick` prop ke naam se pass karta hai.
3. Child component `onClick` prop receive karta hai.
4. Button click hone par parent ka function execute hota hai.

### Another Example: Child Se Parent State Update Karna

```jsx
import { useState } from "react";

function Parent() {
  const [count, setCount] = useState(0);

  function increaseCount() {
    setCount((prev) => prev + 1);
  }

  return (
    <div>
      <h2>Count: {count}</h2>

      <Child onIncrease={increaseCount} />
    </div>
  );
}

function Child({ onIncrease }) {
  return (
    <button onClick={onIncrease}>
      Increase
    </button>
  );
}
```

Yahan child component parent ke function ko call karta hai aur parent apni state update karta hai.

Is concept ko aksar **Child-to-Parent Communication through Callback Props** kaha jata hai.

---

# 13. Passing Arrays and Objects

Real-world applications mein aksar API se data receive hota hai aur us data ko Props ke through child components mein pass kiya jata hai.

### Array Example

```jsx
function App() {
  const products = [
    { id: 1, name: "Laptop", price: 1000 },
    { id: 2, name: "Mobile", price: 500 },
    { id: 3, name: "Keyboard", price: 50 },
  ];

  return <ProductList products={products} />;
}

function ProductList({ products }) {
  return (
    <div>
      {products.map((product) => (
        <ProductCard
          key={product.id}
          name={product.name}
          price={product.price}
        />
      ))}
    </div>
  );
}

function ProductCard({ name, price }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>${price}</p>
    </div>
  );
}
```

Yahan:

- `App` products array provide karta hai.
- `ProductList` array receive karta hai.
- `ProductList` har product ke liye `ProductCard` render karta hai.
- `ProductCard` product ki information display karta hai.

---

# 14. Props with Conditional Rendering

Props ki value ke mutabiq different UI display kar sakte hain.

### Example

```jsx
function User({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? (
        <h2>Welcome Back!</h2>
      ) : (
        <h2>Please Login</h2>
      )}
    </div>
  );
}

function App() {
  return (
    <div>
      <User isLoggedIn={true} />
      <User isLoggedIn={false} />
    </div>
  );
}
```

Yahan `isLoggedIn` prop ki value ke mutabiq UI change hoti hai.

---

# 15. The children Prop

React mein `children` ek special prop hai.

Jab hum kisi component ke opening aur closing tags ke darmiyan content likhte hain, to React us content ko `children` prop ke through component ko provide karta hai.

### Example

```jsx
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

function App() {
  return (
    <Card>
      <h2>Hello Hassan</h2>
      <p>Welcome to React.</p>
    </Card>
  );
}
```

Output:

```text
Hello Hassan
Welcome to React.
```

Yahan:

- `Card` parent component ki tarah content receive karta hai.
- `<h2>` aur `<p>` uska children content hain.
- `children` prop un elements ko represent karti hai.

### Reusable Card Example

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div>{children}</div>
    </div>
  );
}

function App() {
  return (
    <>
      <Card title="Profile">
        <p>User Name: Hassan</p>
        <p>Age: 24</p>
      </Card>

      <Card title="About">
        <p>I am a Full Stack Developer.</p>
      </Card>
    </>
  );
}
```

Is tarah same component ko different content ke sath reuse kar sakte hain.

---

# 16. Props Drilling

Jab data ko parent se multiple levels ke components ke through kisi deeply nested child component tak pass karna pade, to isay **Props Drilling** kehte hain.

### Example Structure

```text
App
 |
 v
Parent
 |
 v
Child
 |
 v
GrandChild
```

Agar `App` ka data `GrandChild` ko chahiye to beech ke components ko bhi Props receive aur forward karni pad sakti hain.

### Example

```jsx
function App() {
  const user = "Hassan";

  return <Parent user={user} />;
}

function Parent({ user }) {
  return <Child user={user} />;
}

function Child({ user }) {
  return <GrandChild user={user} />;
}

function GrandChild({ user }) {
  return <h2>Hello {user}</h2>;
}
```

Yahan `Parent` aur `Child` ko khud user ki value ki zaroorat nahi, lekin unhein prop aage pass karni pad rahi hai.

Ye Props Drilling ki example hai.

### Props Drilling Ka Solution

Agar data bohat deeply nested components mein share ho raha ho to React Context API use kar sakte hain.

Context ke ilawa application ki requirements ke mutabiq Redux ya Zustand jaisi state management libraries bhi use ki ja sakti hain.

Official Context Documentation:

https://react.dev/learn/passing-data-deeply-with-context

---

# 17. Component Reusability

Props ka ek important benefit component reusability hai.

Ek component ko different data ke sath multiple times use kar sakte hain.

### Example: Reusable Button

```jsx
function Button({ text, color }) {
  return (
    <button style={{ backgroundColor: color }}>
      {text}
    </button>
  );
}

function App() {
  return (
    <div>
      <Button text="Login" color="blue" />
      <Button text="Register" color="green" />
      <Button text="Delete" color="red" />
    </div>
  );
}
```

Yahan ek hi Button component different text aur colors ke sath reuse ho raha hai.

Is se code duplication kam hoti hai aur application maintain karna easy hota hai.

---

# 18. Spread Props

JavaScript Spread Operator ki madad se object ki multiple properties ko component ko Props ke taur par pass kar sakte hain.

### Without Spread

```jsx
function App() {
  const user = {
    name: "Hassan",
    age: 24,
    email: "hassan@example.com",
  };

  return (
    <User
      name={user.name}
      age={user.age}
      email={user.email}
    />
  );
}
```

### With Spread

```jsx
function App() {
  const user = {
    name: "Hassan",
    age: 24,
    email: "hassan@example.com",
  };

  return <User {...user} />;
}

function User({ name, age, email }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age}</p>
      <p>{email}</p>
    </div>
  );
}
```

`{...user}` object ki properties ko individual Props ke taur par pass karta hai.

Is example mein ye equivalent hai:

```jsx
<User
  name="Hassan"
  age={24}
  email="hassan@example.com"
/>
```

Spread Props use karte waqt sirf required properties pass karna aur unnecessary props avoid karna behtar hai.

---

# 19. Props in TypeScript

React TypeScript projects mein Props ke liye interface ya type define kar sakte hain.

Is se TypeScript check kar sakta hai ke component ko kis type ka data milna chahiye.

### Example Using Interface

```tsx
interface UserProps {
  name: string;
  age: number;
  email: string;
}

function User({ name, age, email }: UserProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age}</p>
      <p>{email}</p>
    </div>
  );
}

export default User;
```

Parent component:

```tsx
function App() {
  return (
    <User
      name="Hassan"
      age={24}
      email="hassan@example.com"
    />
  );
}
```

### Optional Props

Agar koi prop optional ho to us ke sath `?` use karte hain.

```tsx
interface UserProps {
  name: string;
  age?: number;
}

function User({ name, age = 18 }: UserProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age}</p>
    </div>
  );
}
```

Yahan `age` optional hai. Agar parent age pass nahi karta to default value `18` use hogi.

### Function Props in TypeScript

```tsx
interface ButtonProps {
  text: string;
  onClick: () => void;
}

function Button({ text, onClick }: ButtonProps) {
  return <button onClick={onClick}>{text}</button>;
}
```

Yahan `onClick` ek function prop hai jo koi argument receive nahi karta aur kuch return nahi karta.

---

# 20. PropTypes

PropTypes React components ke Props ki runtime type checking ke liye use hota tha aur ab bhi kuch JavaScript projects mein use hota hai.

Lekin React 19 mein React package se `propTypes` checks remove kar diye gaye hain. Modern projects mein TypeScript ya kisi external validation solution ko prefer kiya ja sakta hai.

Older React projects mein PropTypes ki example:

```jsx
import PropTypes from "prop-types";

function User({ name, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age}</p>
    </div>
  );
}

User.propTypes = {
  name: PropTypes.string,
  age: PropTypes.number,
};
```

Ye example un React versions ke liye relevant hai jahan React PropTypes checking support karta tha.

PropTypes package:

https://www.npmjs.com/package/prop-types

---

# 21. Common Mistakes

## Mistake 1: Props Ko Directly Modify Karna

Wrong:

```jsx
function User(props) {
  props.name = "Ali";

  return <h2>{props.name}</h2>;
}
```

Props read-only hoti hain. Unhein directly modify nahi karna chahiye.

## Mistake 2: Number Ko String Ki Tarah Pass Karna

```jsx
<User age="24" />
```

Yahan age string hai.

Correct:

```jsx
<User age={24} />
```

## Mistake 3: Boolean Value Incorrect Pass Karna

```jsx
<User isActive="true" />
```

Yahan `"true"` string hai, boolean nahi.

Correct:

```jsx
<User isActive={true} />
```

Ya:

```jsx
<User isActive />
```

## Mistake 4: Function Ko Call Karke Pass Karna

Wrong:

```jsx
<Button onClick={handleClick()} />
```

Is example mein `handleClick()` render ke waqt execute ho sakta hai.

Correct:

```jsx
<Button onClick={handleClick} />
```

Agar arguments pass karne hon:

```jsx
<Button onClick={() => handleClick(10)} />
```

## Mistake 5: Props Ko Receive Na Karna

Parent:

```jsx
<User name="Hassan" />
```

Child:

```jsx
function User() {
  return <h2>{name}</h2>;
}
```

Yahan `name` component ke scope mein defined nahi hai.

Correct:

```jsx
function User({ name }) {
  return <h2>{name}</h2>;
}
```

---

# 22. Best Practices

1. Props ke meaningful names rakhein.
2. Components ko reusable banane ke liye Props use karein.
3. Props ko directly modify na karein.
4. TypeScript use kar rahe hon to Props ke types define karein.
5. Unnecessary Props pass karne se bachein.
6. Complex data ke liye suitable object ya array structure use karein.
7. Function Props ke liye meaningful names use karein, jaise `onClick`, `onSubmit` aur `onChange`.
8. Deep Props Drilling se bachne ke liye zaroorat par Context API use karein.
9. Default values ko clearly define karein.
10. Components ko chhota aur focused rakhein.

---

# 23. Interview Questions

### Q1. What are Props in React?

Props ka full form Properties hai. Ye parent component se child component ko data pass karne ka mechanism hain.

### Q2. Why Do We Use Props?

Props components ke darmiyan data share karne aur reusable components banane ke liye use hoti hain.

### Q3. Are Props Mutable?

Nahi. Props ko child component mein read-only treat karna chahiye.

### Q4. What is One-Way Data Flow?

React mein data generally parent component se child component ki taraf flow karta hai. Isay One-Way Data Flow kehte hain.

### Q5. What is Props Destructuring?

Props object se required properties ko directly variables mein extract karna Props Destructuring kehlata hai.

```jsx
function User({ name, age }) {
  return <h2>{name} - {age}</h2>;
}
```

### Q6. What is the Difference Between Props and State?

Props parent se child ko data pass karti hain, jabke State component ka internal changing data manage karti hai.

### Q7. Can We Pass Functions as Props?

Haan. Parent component apna function child component ko pass kar sakta hai.

### Q8. What is the children Prop?

`children` ek special prop hai jo component ke opening aur closing tags ke darmiyan likhe gaye content ko represent karti hai.

### Q9. What is Props Drilling?

Jab data ko multiple intermediate components ke through deeply nested child component tak pass karna pade to isay Props Drilling kehte hain.

### Q10. How Can We Avoid Props Drilling?

React Context API ya suitable state management libraries use kar sakte hain.

### Q11. What are Default Props?

Default values wo values hoti hain jo prop undefined hone par use ki jati hain.

```jsx
function User({ name = "Guest" }) {
  return <h2>{name}</h2>;
}
```

### Q12. Can We Pass Arrays and Objects as Props?

Haan. Arrays aur objects dono Props ke through pass kar sakte hain.

### Q13. What is Spread Props?

Spread operator ki madad se object ki multiple properties ko component ko Props ke taur par pass kar sakte hain.

### Q14. Can a Child Component Update Parent State?

Child parent ki state ko directly update nahi karta. Lekin parent apna setter ya callback function child ko prop ke taur par pass kar sakta hai. Child us function ko call karke parent state update karwa sakta hai.

### Q15. What is Component Reusability?

Ek component ko different data aur Props ke sath multiple places par use karna Component Reusability kehlata hai.

---

# 24. Practice Tasks

In tasks ko khud implement karne ki koshish karein:

1. User Profile Component banayein jo name, age aur email Props se receive kare.
2. Reusable Button Component banayein jo text aur background color Props se receive kare.
3. Product Card banayein jo product name, price aur image display kare.
4. Student Card banayein jo student ka name, roll number aur class display kare.
5. Parent se child component ko array pass karein aur list render karein.
6. Parent se child component ko object pass karein.
7. Function Props use karke child component se parent ka function call karein.
8. `children` prop use karke reusable Card component banayein.
9. Props ki madad se Login aur Logout buttons display karein.
10. TypeScript mein Props ke sath reusable Input component banayein.

---

# 25. Quick Revision

| Concept | Explanation |
|---|---|
| Props | Parent se child ko data pass karna |
| Properties | Props ka full form |
| Parent Component | Wo component jo data pass karta hai |
| Child Component | Wo component jo Props receive karta hai |
| One-Way Data Flow | Parent se child ki taraf data flow |
| Destructuring | Props object se values extract karna |
| Read-Only | Props ko directly modify nahi karna |
| Default Values | Undefined Props ke liye fallback values |
| Function Props | Function ko Props ke through pass karna |
| children | Component ke tags ke darmiyan content |
| Props Drilling | Multiple levels ke through Props pass karna |
| Spread Props | Object properties ko Props ke taur par pass karna |

---

# 26. Official React Resources

React Props ko mazeed samajhne ke liye official documentation:

- [Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [Passing JSX as Children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
- [Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React Components and Props](https://react.dev/learn/your-first-component)

---

## Learning Tip

Props ko achi tarah samajhne ke liye ek chhota project banayein jismein Parent component se User, Product aur Button components ko different data pass karein.

Jab aap Props, State aur Component Reusability ko samajh lein ge to React applications ka structure aur component communication samajhna kaafi easy ho jayega.