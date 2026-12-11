# React State

React mein State ek bohat important concept hai. State ki madad se hum components ke andar changing data manage karte hain aur data change hone par UI ko automatically update karwate hain.

Is README mein hum React State ko basic se advanced level tak examples ke sath samjhenge.

## Table of Contents

1. What is State?
2. Why Do We Need State?
3. What is useState?
4. useState Syntax
5. Different Data Types in State
6. How State Updates Work
7. Previous State and Functional Updates
8. State Batching
9. Updating Object State
10. Updating Array State
11. State in Forms
12. Controlled Components
13. Lazy Initialization
14. State vs Props
15. Lifting State Up
16. Derived State
17. Resetting State
18. Common Mistakes
19. Rules of useState
20. Interview Questions
21. Practice Tasks
22. Official Resources

---

# 1. What is State?

React mein **State** component ka aisa data hota hai jo time ke sath change ho sakta hai.

Jab state change hoti hai, React component ko dobara render karta hai taa-ke UI updated data ke mutabiq display ho.

State ko aap component ki memory bhi samajh sakte hain. Component apna data state mein store karta hai aur zaroorat par us data ko update karta hai.

### Real-life Examples

- Counter app mein current number.
- Login form mein email aur password.
- Shopping cart mein selected products.
- Todo application mein tasks.
- Modal ka open ya close hona.
- User profile mein name aur email.
- Search bar mein entered text.

### Example

```jsx
function Counter() {
  let count = 0;

  function increase() {
    count = count + 1;
    console.log(count);
  }

  return (
    <div>
      <h2>{count}</h2>
      <button onClick={increase}>Increase</button>
    </div>
  );
}
```

Is example mein `count` ek normal JavaScript variable hai.

Button click karne par variable ki value change hoti hai, lekin React ko pata nahi chalta ke UI update karni hai.

Is liye screen par number update nahi hota.

React mein changing data manage karne ke liye State use karte hain.

---

# 2. Why Do We Need State?

State ke baghair React component apne changing data ko properly manage nahi kar sakta.

Example ke taur par, agar aap counter application bana rahe hain to aapko current number store karna hoga.

Agar user Increase button click kare, to number increase hona chahiye aur UI par updated number show hona chahiye.

State ye kaam karti hai.

### State ke Important Benefits

1. Component ke andar data store kar sakte hain.
2. Data change hone par UI update hoti hai.
3. Forms ke input values manage kar sakte hain.
4. API se milne wala data store kar sakte hain.
5. Conditional rendering implement kar sakte hain.
6. Interactive applications bana sakte hain.

---

# 3. What is useState?

`useState` React ka built-in Hook hai jo functional components ke andar state create aur manage karne ke liye use hota hai.

React Hooks se pehle functional components mein state manage karna directly possible nahi tha. Class components mein state manage karne ka apna mechanism tha.

Hooks introduce hone ke baad functional components mein bhi state manage karna possible ho gaya.

### Example

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default Counter;
```

### Code Explanation

```jsx
const [count, setCount] = useState(0);
```

Is line mein:

- `useState(0)` initial state create karta hai.
- `count` current state value hai.
- `setCount` state update karne wala function hai.
- `0` initial value hai.

Jab button click hota hai:

```jsx
setCount(count + 1);
```

To React next render ke liye state update karta hai.

Next render mein updated value UI par display hoti hai.

Official Documentation:

https://react.dev/reference/react/useState

---

# 4. useState Syntax

```jsx
const [state, setState] = useState(initialValue);
```

Is syntax ke 3 important parts hain.

### 1. state

Ye current state value hoti hai.

```jsx
const [count, setCount] = useState(0);

console.log(count);
```

### 2. setState

Ye function state update karne ke liye use hota hai.

```jsx
setCount(10);
```

### 3. initialValue

Ye state ki starting value hoti hai.

```jsx
const [count, setCount] = useState(0);
```

Yahan initial value `0` hai.

`useState` ek array return karta hai jismein:

1. Pehli value current state hoti hai.
2. Doosri value state update karne wala function hota hai.

Hum JavaScript Array Destructuring ki madad se in values ko alag variables mein store karte hain.

---

# 5. Different Data Types in State

React State mein different JavaScript data types store kar sakte hain.

## A. Number State

Number state counter, age, quantity aur score jaisi values ke liye use hoti hai.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <button onClick={() => setCount(count - 1)}>
        Decrease
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </div>
  );
}
```

## B. String State

String state name, email, password aur search text ke liye use hoti hai.

```jsx
function UserName() {
  const [name, setName] = useState("Hassan");

  return (
    <div>
      <h2>Hello, {name}</h2>

      <button onClick={() => setName("Ali")}>
        Change Name
      </button>
    </div>
  );
}
```

## C. Boolean State

Boolean ki sirf do values hoti hain:

- `true`
- `false`

Boolean state aksar toggle, modal, dropdown aur password visibility ke liye use hoti hai.

```jsx
function Toggle() {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <div>
      <button onClick={() => setIsVisible(!isVisible)}>
        Toggle
      </button>

      {isVisible && <p>Hello React!</p>}
    </div>
  );
}
```

Yahan:

- Initially `isVisible` false hai.
- Button click hone par value true ho jati hai.
- Text screen par show ho jata hai.
- Dobara click karne par text hide ho jata hai.

## D. Array State

Array state multiple items store karne ke liye use hoti hai.

Example:

```jsx
function TodoList() {
  const [todos, setTodos] = useState([
    "Learn React",
    "Practice JavaScript",
  ]);

  function addTodo() {
    setTodos([...todos, "Build a project"]);
  }

  return (
    <div>
      <ul>
        {todos.map((todo, index) => (
          <li key={index}>{todo}</li>
        ))}
      </ul>

      <button onClick={addTodo}>
        Add Todo
      </button>
    </div>
  );
}
```

Yahan `...todos` spread operator purane array ke elements copy karta hai.

Us ke baad new item add hota hai.

## E. Object State

Object state related information ek sath store karne ke liye use hoti hai.

```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: "Hassan",
    email: "hassan@example.com",
    age: 24,
  });

  function updateName() {
    setUser({
      ...user,
      name: "Ali",
    });
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
      <p>{user.age}</p>

      <button onClick={updateName}>
        Update Name
      </button>
    </div>
  );
}
```

Yahan `...user` existing object ki properties copy karta hai.

Us ke baad `name` ki value update hoti hai.

---

# 6. How State Updates Work

Jab hum state setter function call karte hain to React new state value schedule karta hai.

Example:

```jsx
const [count, setCount] = useState(0);

function increase() {
  setCount(count + 1);
}
```

Is process mein:

1. User button click karta hai.
2. `increase()` function execute hota hai.
3. `setCount()` call hota hai.
4. React new state value schedule karta hai.
5. React component ko dobara render karta hai.
6. Updated UI display hoti hai.

Is process ko **Re-rendering** kehte hain.

Important: State setter call karne se current function ke andar state variable foran change nahi hota. Current render apni state value use karta rehta hai.

---

# 7. Previous State and Functional Updates

Kabhi kabhi new state previous state ki value par depend karti hai.

Aisi situation mein functional updater use karna behtar hota hai.

### Normal Update

```jsx
setCount(count + 1);
```

### Functional Update

```jsx
setCount((previousCount) => previousCount + 1);
```

Yahan `previousCount` previous state ki value represent karta hai.

### Example

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increase() {
    setCount((previousCount) => previousCount + 1);
  }

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={increase}>
        Increase
      </button>
    </div>
  );
}
```

### Multiple State Updates

```jsx
function increaseThreeTimes() {
  setCount((prev) => prev + 1);
  setCount((prev) => prev + 1);
  setCount((prev) => prev + 1);
}
```

Is example mein count 3 se increase hoga.

Lekin:

```jsx
function increaseThreeTimes() {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
}
```

Is example mein teeno calls current render ki same `count` value use kar sakti hain. Is liye aam tor par count sirf 1 se increase hoga.

**Remember:** Previous state par depend karne wali updates ke liye functional updater use karein.

---

# 8. State Batching

Batching ka matlab hai React multiple state updates ko group kar sakta hai taa-ke unnecessary rendering kam ho.

Example:

```jsx
function handleClick() {
  setName("Hassan");
  setAge(24);
  setIsLoggedIn(true);
}
```

React in updates ko aksar ek render mein process karta hai.

Is se application ki performance improve karne mein madad milti hai.

Modern React mein automatic batching multiple asynchronous contexts mein bhi support hoti hai.

---

# 9. Updating Object State

React object state ko automatically merge nahi karta.

Agar aap object ki ek property update karna chahte hain to existing properties preserve karne ke liye spread operator use karein.

### Wrong Approach

```jsx
const [user, setUser] = useState({
  name: "Hassan",
  email: "hassan@example.com",
});

setUser({
  name: "Ali",
});
```

Is update mein purani `email` property new object mein nahi hogi.

### Correct Approach

```jsx
setUser({
  ...user,
  name: "Ali",
});
```

Ab existing properties preserve rahengi aur sirf name update hoga.

### Complete Example

```jsx
import { useState } from "react";

function Profile() {
  const [user, setUser] = useState({
    name: "Hassan",
    email: "hassan@example.com",
  });

  function updateName() {
    setUser((previousUser) => ({
      ...previousUser,
      name: "Ali",
    }));
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>

      <button onClick={updateName}>
        Update
      </button>
    </div>
  );
}
```

---

# 10. Updating Array State

React mein array state ko directly mutate nahi karna chahiye.

New array create karke setter function mein pass karein.

## Add Item

```jsx
setItems((previousItems) => [
  ...previousItems,
  newItem,
]);
```

## Remove Item

```jsx
setItems((previousItems) =>
  previousItems.filter((item) => item.id !== idToRemove)
);
```

## Update Item

```jsx
setItems((previousItems) =>
  previousItems.map((item) =>
    item.id === idToUpdate
      ? { ...item, completed: true }
      : item
  )
);
```

### Important Array Methods

| Method | Use |
|---|---|
| `map()` | Array ke items transform ya update karna |
| `filter()` | Condition ke mutabiq items remove ya select karna |
| `find()` | Kisi specific item ko find karna |
| `slice()` | Array ka selected portion copy karna |
| Spread `...` | Existing array ke elements copy karna |

---

# 11. State in Forms

React mein forms ke input values ko state mein store kar sakte hain.

Example:

```jsx
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    console.log({
      email,
      password,
    });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Enter Email"
      />

      <input
        type="password"
        value={password}
        onChange={(event) => setPassword(event.target.value)}
        placeholder="Enter Password"
      />

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

### Important Properties

- `value`: Input ki current value set karti hai.
- `onChange`: Input change hone par function execute hota hai.
- `event.target.value`: Input ki current value return karta hai.
- `event.preventDefault()`: Form submit hone par browser ki default page reload behavior rokta hai.

---

# 12. Controlled Components

Controlled Component aisa form input hota hai jiski value React State control karti hai.

Example:

```jsx
function NameInput() {
  const [name, setName] = useState("");

  return (
    <div>
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
      />

      <h2>{name}</h2>
    </div>
  );
}
```

Is example mein:

1. User input mein type karta hai.
2. `onChange` execute hota hai.
3. `setName()` state update karta hai.
4. Component re-render hota hai.
5. Updated value input aur heading mein show hoti hai.

### Checkbox Example

```jsx
function Subscribe() {
  const [isSubscribed, setIsSubscribed] = useState(false);

  return (
    <div>
      <input
        type="checkbox"
        checked={isSubscribed}
        onChange={(event) =>
          setIsSubscribed(event.target.checked)
        }
      />

      <p>
        {isSubscribed ? "Subscribed" : "Not Subscribed"}
      </p>
    </div>
  );
}
```

Checkbox ke liye `checked` aur `event.target.checked` use hota hai.

---

# 13. Lazy Initialization

Agar initial state calculate karna expensive ho to `useState` ko initializer function pass kar sakte hain.

```jsx
const [items, setItems] = useState(() => {
  return calculateInitialItems();
});
```

React initializer function ko initial state calculate karne ke liye call karta hai.

Is se expensive calculation ko har render par execute hone se bachaya ja sakta hai.

### Difference

```jsx
useState(calculateInitialItems());
```

Is expression mein JavaScript function ko component render ke waqt call karti hai.

Jabke:

```jsx
useState(() => calculateInitialItems());
```

Is mein initializer function pass hota hai jo React initial state ke liye use karta hai.

---

# 14. State vs Props

React mein State aur Props dono data manage karne ke important concepts hain.

| State | Props |
|---|---|
| Component ka apna data hota hai. | Parent component se data milta hai. |
| Setter function se update hoti hai. | Child props ko directly update nahi karta. |
| Component state manage karta hai. | Parent component props pass karta hai. |
| State update par re-render ho sakta hai. | New props milne par re-render ho sakta hai. |

### Example

```jsx
import { useState } from "react";

function Parent() {
  const [name, setName] = useState("Hassan");

  return <Child name={name} />;
}

function Child({ name }) {
  return <h2>Hello {name}</h2>;
}
```

Yahan:

- `name` parent ki State hai.
- `name` child component ke liye Prop hai.

---

# 15. Lifting State Up

Jab multiple components ko same state ki zaroorat ho to state ko unke common parent component mein move kar dete hain.

Is process ko **Lifting State Up** kehte hain.

### Example

```jsx
import { useState } from "react";

function Parent() {
  const [message, setMessage] = useState("Hello");

  return (
    <>
      <Input
        value={message}
        onChange={setMessage}
      />

      <Preview message={message} />
    </>
  );
}

function Input({ value, onChange }) {
  return (
    <input
      value={value}
      onChange={(event) => onChange(event.target.value)}
    />
  );
}

function Preview({ message }) {
  return <h2>{message}</h2>;
}
```

Yahan:

- Parent state manage karta hai.
- Input component state update karwata hai.
- Preview component updated message display karta hai.

Dono components same parent state use kar rahe hain.

---

# 16. Derived State

Derived State wo value hoti hai jo existing props ya state se calculate ki ja sakti hai.

Har calculated value ko separate state mein store karna zaroori nahi hota.

### Example

```jsx
function Product() {
  const [price, setPrice] = useState(100);
  const [quantity, setQuantity] = useState(2);

  const total = price * quantity;

  return (
    <div>
      <p>Price: {price}</p>
      <p>Quantity: {quantity}</p>
      <h2>Total: {total}</h2>
    </div>
  );
}
```

Yahan `total` existing state se calculate ho raha hai.

Is liye `total` ke liye separate `useState` ki zaroorat nahi.

---

# 17. Resetting State

State ko initial value par reset karne ke liye setter function call karein.

```jsx
const [name, setName] = useState("");

function resetForm() {
  setName("");
}
```

Agar poore component ki state reset karni ho to `key` change karna bhi useful ho sakta hai.

```jsx
<ProfileForm key={userId} userId={userId} />
```

Jab key change hoti hai to React component ko nayi identity deta hai aur uski local state reset ho jati hai.

---

# 18. Common Mistakes

## Mistake 1: Normal Variable Update Karna

```jsx
let count = 0;

count = count + 1;
```

Normal variable change hone se React UI automatically update nahi karta.

**Correct:**

```jsx
const [count, setCount] = useState(0);

setCount((prev) => prev + 1);
```

## Mistake 2: Object Directly Mutate Karna

```jsx
user.name = "Ali";
```

**Correct:**

```jsx
setUser((prev) => ({
  ...prev,
  name: "Ali",
}));
```

## Mistake 3: Array Directly Mutate Karna

```jsx
items.push(newItem);
```

**Correct:**

```jsx
setItems((prev) => [...prev, newItem]);
```

## Mistake 4: Setter Ke Baad Updated Value Expect Karna

```jsx
setCount(count + 1);

console.log(count);
```

`console.log` current render ki value show karega. Updated value next render mein milegi.

## Mistake 5: Unnecessary State Create Karna

Agar value existing state se calculate ho sakti hai to usay separate state mein store karne ki zaroorat nahi hoti.

---

# 19. Rules of useState

1. `useState` ko React component ya custom Hook ke top level par call karein.
2. `useState` ko conditions ke andar call na karein.
3. `useState` ko loops ke andar call na karein.
4. State ko directly mutate na karein.
5. State update karne ke liye setter function use karein.
6. Previous state par depend karne wali updates ke liye functional updater use karein.
7. Har calculated value ko separate state mein store na karein.

---

# 20. Interview Questions

### Q1. What is State in React?

State component ka internal data hota hai jo time ke sath change ho sakta hai. State update hone par React component ko re-render kar sakta hai.

### Q2. What is useState?

`useState` React ka built-in Hook hai jo functional components mein state create aur manage karne ke liye use hota hai.

### Q3. What Does useState Return?

`useState` do values ka array return karta hai:

1. Current state value.
2. State update karne wala setter function.

### Q4. What is the Difference Between State and Props?

State component ka apna data hota hai, jabke Props parent component se child component ko pass kiya gaya data hota hai.

### Q5. Can We Directly Modify State?

Nahi. State ko directly mutate nahi karna chahiye. Setter function ke through new value set karni chahiye.

### Q6. What is Functional State Update?

Jab setter function ko callback pass kiya jata hai aur callback ko previous state milti hai, use functional state update kehte hain.

```jsx
setCount((prev) => prev + 1);
```

### Q7. What is State Batching?

React multiple state updates ko group kar sakta hai taa-ke unnecessary renders kam hon.

### Q8. What is a Controlled Component?

Aisa input component jiski value React State control karti hai, Controlled Component kehlata hai.

### Q9. What is Lifting State Up?

Shared state ko common parent component mein move karna Lifting State Up kehlata hai.

### Q10. Does useState Automatically Merge Objects?

Nahi. `useState` object ko automatically merge nahi karta. Existing properties preserve karne ke liye spread operator use karna hota hai.

### Q11. What is Lazy Initialization?

Jab `useState` ko initializer function pass kiya jata hai taa-ke initial state calculate ho, use Lazy Initialization kehte hain.

### Q12. What is Derived State?

Aisi value jo existing props ya state se calculate ho sakti ho, Derived State kehlati hai.

---

# 21. Practice Tasks

In tasks ko khud implement karne ki koshish karein:

1. Counter App: Increase, Decrease aur Reset buttons.
2. Show/Hide Password feature.
3. Input field jo typed text live show kare.
4. Todo List: Add aur Delete functionality.
5. Login Form: Email aur Password state mein store karein.
6. Checkbox: Subscription status show karein.
7. Shopping Cart: Product quantity manage karein.
8. Product Price: Quantity aur price se total calculate karein.
9. Profile Update: Object state mein name aur email update karein.
10. Modal: Open aur Close functionality implement karein.

---

# 22. Quick Revision

| Concept | Explanation |
|---|---|
| State | Component ka changing data |
| useState | State manage karne wala React Hook |
| setState | State update karne wala function |
| Initial Value | State ki starting value |
| Re-render | Component ka dobara render hona |
| Functional Update | Previous state ki bunyaad par update |
| Batching | Multiple updates ko group karna |
| Controlled Component | React state se controlled input |
| Lifting State Up | Shared state ko common parent mein move karna |
| Derived State | Existing data se calculate hone wali value |
| Lazy Initialization | Initial state ke liye initializer function |

---

# 23. Official React Resources

React State ko mazeed samajhne ke liye official documentation:

- [React useState Hook](https://react.dev/reference/react/useState)
- [Managing State](https://react.dev/learn/managing-state)
- [Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [Updating Objects in State](https://react.dev/learn/updating-objects-in-state)
- [Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)
- [Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)

---

**Learning Tip:** Sirf documentation read na karein. Har example ko khud code karein, us mein changes karein aur browser mein output observe karein. React State achi tarah samajhne ka sab se behtar tareeqa practical projects banana hai.