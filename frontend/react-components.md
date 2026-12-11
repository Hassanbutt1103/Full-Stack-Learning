# React Components – Complete Guide

## 1. React Components Kya Hain?

React Components reusable JavaScript functions ya classes hoti hain jo UI (User Interface) ke different parts create karti hain.

React application ko chhote chhote independent parts mein divide kiya jata hai. Har part ko Component kehte hain.

Example:

Agar hum ek E-commerce website banate hain, to us mein multiple components ho sakte hain:

- Header
- Navbar
- Sidebar
- ProductCard
- ProductList
- Cart
- Footer

Har component apna specific kaam perform karta hai.

### Simple Example

```jsx
function Welcome() {
  return <h1>Welcome to React!</h1>;
}

export default Welcome;
```

Yahan `Welcome` ek React Component hai.

Is component ko kisi doosre component mein use kar sakte hain:

```jsx
function App() {
  return (
    <div>
      <Welcome />
      <Welcome />
      <Welcome />
    </div>
  );
}

export default App;
```

**Output:** Welcome to React! teen baar display hoga.

Is se component reusability achieve hoti hai.

---

# 2. React Components Kyun Use Karte Hain?

React Components use karne ke multiple benefits hain:

### 1. Reusability

Ek component ko multiple places par reuse kar sakte hain.

Example:

```jsx
function Button() {
  return <button>Click Me</button>;
}

function App() {
  return (
    <>
      <Button />
      <Button />
      <Button />
    </>
  );
}
```

### 2. Code Organization

Bari application ko chhote components mein divide kar sakte hain.

### 3. Maintainability

Agar kisi component mein issue ho, to us component ka code separately update kar sakte hain.

### 4. Scalability

Application bari hone ke bawajood code ko manageable rakh sakte hain.

### 5. Separation of Concerns

Har component ka apna specific responsibility hota hai.

Example:

- Header component navigation handle karega.
- ProductCard component product information show karega.
- Footer component footer content display karega.

---

# 3. Types of React Components

React mein traditionally do main types ke components use hote hain:

1. Functional Components
2. Class Components

Modern React development mein Functional Components aur Hooks commonly use hote hain.

---

## A. Functional Components

Functional Components simple JavaScript functions hoti hain jo JSX return karti hain.

Example:

```jsx
function Header() {
  return <h1>My Website</h1>;
}

export default Header;
```

Arrow Function ke through bhi component bana sakte hain:

```jsx
const Header = () => {
  return <h1>My Website</h1>;
};

export default Header;
```

### Functional Component Ki Important Properties

- JavaScript function hota hai.
- JSX return karta hai.
- Props receive kar sakta hai.
- Hooks use kar sakta hai.
- State manage kar sakta hai.
- Reusable hota hai.

### Functional Component With Props

```jsx
function User({ name }) {
  return <h1>Hello {name}</h1>;
}

function App() {
  return (
    <>
      <User name="Hassan" />
      <User name="Ali" />
    </>
  );
}
```

Output:

```text
Hello Hassan
Hello Ali
```

### Functional Component With State

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

export default Counter;
```

Yahan `useState()` Hook component ke andar state manage kar raha hai.

---

## B. Class Components

Class Components ES6 JavaScript classes hoti hain jo React ke `Component` class ko extend karti hain.

Example:

```jsx
import React, { Component } from "react";

class Welcome extends Component {
  render() {
    return <h1>Welcome to React!</h1>;
  }
}

export default Welcome;
```

### Class Component Ki Properties

- JavaScript class hoti hai.
- `React.Component` ko extend karti hai.
- JSX return karne ke liye `render()` method use karti hai.
- State manage karne ke liye `this.state` use hota hai.
- State update karne ke liye `this.setState()` use hota hai.
- Lifecycle methods available hote hain.

### Class Component With State

```jsx
import React, { Component } from "react";

class Counter extends Component {
  constructor(props) {
    super(props);

    this.state = {
      count: 0
    };
  }

  increment = () => {
    this.setState({
      count: this.state.count + 1
    });
  };

  render() {
    return (
      <div>
        <h1>Count: {this.state.count}</h1>

        <button onClick={this.increment}>
          Increment
        </button>
      </div>
    );
  }
}

export default Counter;
```

### Functional vs Class Components

| Functional Components | Class Components |
|---|---|
| JavaScript functions | JavaScript classes |
| Hooks use karte hain | Lifecycle methods use karte hain |
| `useState()` | `this.state` |
| State update ke liye setter function | `this.setState()` |
| `useEffect()` | Lifecycle methods |
| Less boilerplate | Comparatively more boilerplate |
| Modern React mein commonly used | Existing projects mein mil sakte hain |

---

# 4. Component Naming Convention

React mein component names PascalCase mein likhe jate hain.

Correct:

```jsx
function Header() {}
function UserProfile() {}
function ProductCard() {}
```

Incorrect:

```jsx
function header() {}
function userprofile() {}
function productcard() {}
```

### PascalCase Kya Hai?

Jab har word ka first letter capital hota hai, use PascalCase kehte hain.

Examples:

- UserProfile
- ProductCard
- NavigationBar
- LoginForm

React lowercase names ko generally HTML elements samajhta hai, jabke uppercase names ko custom React components ke taur par interpret karta hai.

---

# 5. Component Import and Export

React mein components ko different files mein separate rakh sakte hain.

Is ke liye `export` aur `import` use hota hai.

## A. Default Export

Header.jsx:

```jsx
function Header() {
  return <h1>Header Component</h1>;
}

export default Header;
```

App.jsx:

```jsx
import Header from "./Header";

function App() {
  return (
    <div>
      <Header />
    </div>
  );
}

export default App;
```

Default export mein import karte waqt naam technically change bhi kar sakte hain.

## B. Named Export

Button.jsx:

```jsx
export function PrimaryButton() {
  return <button>Primary</button>;
}

export function SecondaryButton() {
  return <button>Secondary</button>;
}
```

App.jsx:

```jsx
import {
  PrimaryButton,
  SecondaryButton
} from "./Button";

function App() {
  return (
    <>
      <PrimaryButton />
      <SecondaryButton />
    </>
  );
}

export default App;
```

Named exports ko curly braces ke andar import kiya jata hai.

---

# 6. Component Composition

Component Composition ka matlab hai multiple components ko combine karke ek complete UI create karna.

Example:

```jsx
function Header() {
  return <header>Website Header</header>;
}

function Sidebar() {
  return <aside>Sidebar</aside>;
}

function Content() {
  return <main>Main Content</main>;
}

function Footer() {
  return <footer>Website Footer</footer>;
}

function App() {
  return (
    <>
      <Header />

      <div>
        <Sidebar />
        <Content />
      </div>

      <Footer />
    </>
  );
}

export default App;
```

Yahan `App` component multiple components ko combine kar raha hai.

### Composition Ke Benefits

- Code reusable hota hai.
- UI manageable rehta hai.
- Components independent rehte hain.
- Complex layouts banana easy hota hai.

---

# 7. Parent and Child Components

React mein jab ek component doosre component ke andar use hota hai, to parent-child relationship create hota hai.

Example:

```jsx
function UserProfile() {
  return <h2>User Profile</h2>;
}

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <UserProfile />
    </div>
  );
}

function App() {
  return <Dashboard />;
}
```

Is example mein:

- `App` parent component hai `Dashboard` ka.
- `Dashboard` child component hai `App` ka.
- `UserProfile` child component hai `Dashboard` ka.

### Parent Component

Jo component kisi doosre component ko render karta hai, use parent component kehte hain.

### Child Component

Jo component kisi doosre component ke andar render hota hai, use child component kehte hain.

---

# 8. Props in Components

Props ka full concept React mein component communication ke liye use hota hai.

Props parent component se child component ko data pass karne ka method hain.

Example:

```jsx
function User({ name, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  );
}

function App() {
  return (
    <User
      name="Hassan"
      age={24}
    />
  );
}
```

Yahan:

- `App` parent component hai.
- `User` child component hai.
- `name` aur `age` props hain.

### Props Ki Important Properties

- Parent se child ko data pass hota hai.
- Props read-only hoti hain.
- Different data types pass kar sakte hain.
- Components reusable bante hain.

Detailed guide: [React Props Documentation](https://react.dev/learn/passing-props-to-a-component)

---

# 9. State in Components

State component ka internal data hota hai jo time ke saath change ho sakta hai.

Functional Component mein state manage karne ke liye `useState()` use hota hai.

Example:

```jsx
import { useState } from "react";

function Toggle() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <h2>{isOpen ? "Open" : "Closed"}</h2>

      <button onClick={() => setIsOpen(!isOpen)}>
        Toggle
      </button>
    </div>
  );
}
```

State update hone par React component ko re-render karta hai.

### State vs Props

| State | Props |
|---|---|
| Component ka internal data | Parent se receive hone wala data |
| Component setter ke through update karta hai | Child directly update nahi karta |
| Change hone par re-render trigger hota hai | New props milne par re-render ho sakta hai |
| `useState()` use hota hai | Component parameters ke through receive hoti hain |

---

# 10. children Prop

React mein `children` ek special prop hai.

Iska use parent component ke opening aur closing tags ke darmiyan content pass karne ke liye hota hai.

Example:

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
      <h2>Product Title</h2>
      <p>Product Description</p>
      <button>Buy Now</button>
    </Card>
  );
}
```

Yahan `Card` component ke andar jo content pass kiya gaya hai, woh `children` prop ke through receive hota hai.

### children Prop Ke Benefits

- Reusable layouts.
- Reusable cards.
- Modal components.
- Wrapper components.
- Flexible UI design.

---

# 11. Conditional Rendering in Components

Conditional Rendering ka matlab hai condition ke according different UI display karna.

Example:

```jsx
function User({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome Back!</h1>;
  }

  return <h1>Please Login</h1>;
}

function App() {
  return (
    <>
      <User isLoggedIn={true} />
      <User isLoggedIn={false} />
    </>
  );
}
```

### Ternary Operator

```jsx
function Status({ isActive }) {
  return (
    <h2>
      {isActive ? "Active" : "Inactive"}
    </h2>
  );
}
```

### Logical AND Operator

```jsx
function Notification({ hasMessage }) {
  return (
    <div>
      {hasMessage && <p>You have a new message!</p>}
    </div>
  );
}
```

Conditional Rendering authentication, permissions, loading states aur dynamic UI mein commonly use hoti hai.

---

# 12. Reusable Components

Reusable Component woh component hota hai jise multiple places par different data ke saath use kiya ja sakta hai.

Example:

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
    <>
      <Button text="Save" color="green" />
      <Button text="Delete" color="red" />
      <Button text="Cancel" color="gray" />
    </>
  );
}
```

Ek hi Button component different values ke saath reuse ho raha hai.

### Real-World Reusable Components

- Buttons
- Input fields
- Cards
- Modals
- Tables
- Dropdowns
- Navigation bars
- Pagination
- Alerts

---

# 13. Component Re-rendering

Re-rendering ka matlab hai React component ko dobara execute karke updated UI calculate karna.

Functional Component mein re-rendering ke common reasons:

1. Component ki state update hona.
2. Parent component ka re-render hona.
3. Component ko new props receive hona.
4. Context value change hona.

Example:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  console.log("Counter Rendered");

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

Jab button click hoga, state update hogi aur component dobara render hoga.

**Important:** Har re-render ka matlab ye nahi ke browser DOM ka har element dobara create karega. React changes calculate karta hai aur zaroorat ke mutabiq DOM update karta hai.

---

# 14. Component Lifecycle

Har React component apni lifecycle stages se guzarta hai.

Main phases:

1. Mounting
2. Updating
3. Unmounting

### Mounting

Jab component pehli baar screen par show hota hai.

### Updating

Jab state ya props change hoti hain.

### Unmounting

Jab component screen se remove hota hai.

Functional Components mein side effects manage karne ke liye `useEffect()` use hota hai.

Example:

```jsx
import { useEffect } from "react";

function User() {
  useEffect(() => {
    console.log("Component Mounted");

    return () => {
      console.log("Component Unmounted");
    };
  }, []);

  return <h1>User Component</h1>;
}
```

Detailed guide: [React useEffect Documentation](https://react.dev/reference/react/useEffect)

---

# 15. Fragments

React component ko normally ek parent element return karna hota hai.

Agar multiple elements return karne hon aur extra HTML element add nahi karna chahte, to Fragment use kar sakte hain.

Example:

```jsx
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>Welcome to React</p>
      <button>Click</button>
    </>
  );
}
```

Fragment ka long syntax:

```jsx
import { Fragment } from "react";

function App() {
  return (
    <Fragment>
      <h1>Hello</h1>
      <p>Welcome to React</p>
    </Fragment>
  );
}
```

### Fragment Ke Benefits

- Extra DOM elements create nahi hote.
- Clean HTML structure rehti hai.
- Layout aur CSS manage karna easy hota hai.

---

# 16. Higher-Order Components (HOC)

Higher-Order Component ek advanced React pattern hai.

HOC ek function hota hai jo component receive karta hai aur enhanced component return karta hai.

Example:

```jsx
function withLogger(WrappedComponent) {
  return function EnhancedComponent(props) {
    console.log("Component Rendered");

    return <WrappedComponent {...props} />;
  };
}

function User() {
  return <h1>User Profile</h1>;
}

const EnhancedUser = withLogger(User);

export default EnhancedUser;
```

Yahan:

- `withLogger` Higher-Order Component hai.
- `User` original component hai.
- `EnhancedUser` enhanced component hai.

### HOC Kahan Use Hota Hai?

- Shared logic.
- Authentication-related wrappers.
- Logging.
- Permission checks.
- Existing legacy React applications.

Modern React mein reusable logic ke liye Custom Hooks bhi commonly use hote hain.

---

# 17. Pure Components

Pure Component aisa component hota hai jo same props aur state ke liye same output produce karta hai.

Class Components mein `React.PureComponent` available hai.

Example:

```jsx
import React, { PureComponent } from "react";

class User extends PureComponent {
  render() {
    return <h1>{this.props.name}</h1>;
  }
}
```

`PureComponent` props aur state ka shallow comparison perform karta hai.

Functional Components mein similar optimization ke liye `React.memo()` use kar sakte hain.

```jsx
import React from "react";

const User = React.memo(function User({ name }) {
  console.log("User Rendered");

  return <h1>{name}</h1>;
});

export default User;
```

**Important:** `React.memo()` performance optimization hai. Is ka use har component par karna zaroori nahi.

---

# 18. Controlled Components

Controlled Component mein form input ki value React state control karti hai.

Example:

```jsx
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");

  return (
    <div>
      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Enter Email"
      />

      <p>Email: {email}</p>
    </div>
  );
}
```

Yahan:
- Input ki value React state se aa rahi hai.
- User typing karta hai to `onChange` trigger hota hai.
- State update hoti hai.
- React updated value show karta hai.

---

# 19. Uncontrolled Components

Uncontrolled Component mein form input ki value DOM khud manage karta hai.

React mein value access karne ke liye `useRef()` use kar sakte hain.

Example:

```jsx
import { useRef } from "react";

function LoginForm() {
  const emailRef = useRef(null);

  function handleSubmit(event) {
    event.preventDefault();

    console.log(emailRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        ref={emailRef}
        placeholder="Enter Email"
      />

      <button type="submit">Submit</button>
    </form>
  );
}
```

### Controlled vs Uncontrolled

| Controlled | Uncontrolled |
|---|---|
| React state value control karti hai | DOM value control karta hai |
| `useState()` | `useRef()` |
| `value` aur `onChange` | `defaultValue` aur ref |
| Form data par direct control | DOM se value read karte hain |

---

# 20. Lazy Loading Components

Lazy Loading ka matlab hai component ko zaroorat par load karna, na ke application ke initial load par tamam components ko load kar dena.

React mein `lazy()` aur `Suspense` use karte hain.

Example:

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<h2>Loading...</h2>}>
      <Dashboard />
    </Suspense>
  );
}

export default App;
```

### Lazy Loading Ke Benefits

- Initial JavaScript bundle reduce ho sakta hai.
- Application loading improve ho sakti hai.
- Large applications mein useful hai.
- Route-based code splitting implement kar sakte hain.

---

# 21. Error Boundaries

Error Boundary React component tree mein child components ke rendering errors ko catch kar sakta hai aur fallback UI display kar sakta hai.

Traditional Error Boundaries Class Components ke through implement hote hain.

Example:

```jsx
import React, { Component } from "react";

class ErrorBoundary extends Component {
  constructor(props) {
    super(props);

    this.state = {
      hasError: false
    };
  }

  static getDerivedStateFromError(error) {
    return {
      hasError: true
    };
  }

  componentDidCatch(error, info) {
    console.error("Error:", error);
    console.error("Error Info:", info);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong!</h2>;
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

Use:

```jsx
import ErrorBoundary from "./ErrorBoundary";
import Dashboard from "./Dashboard";

function App() {
  return (
    <ErrorBoundary>
      <Dashboard />
    </ErrorBoundary>
  );
}
```

### Error Boundaries Kya Catch Nahi Karte?

- Event handlers ke errors.
- Asynchronous callbacks ke errors.
- Server-side rendering ke errors.
- Error Boundary ke apne errors.

Modern React mein bhi Error Boundary ka concept important hai.

---

# 22. Context API and Components

Context API ka use components ke darmiyan data share karne ke liye hota hai, jab har level par props pass karna inconvenient ho.

Is problem ko Props Drilling kehte hain.

Example:

```jsx
import { createContext, useContext } from "react";

const UserContext = createContext(null);

function Profile() {
  const user = useContext(UserContext);

  return <h1>Hello {user.name}</h1>;
}

function App() {
  return (
    <UserContext.Provider value={{ name: "Hassan" }}>
      <Profile />
    </UserContext.Provider>
  );
}

export default App;
```

Yahan `Profile` component directly Context se user data access kar raha hai.

### Context API Kahan Use Hoti Hai?

- Authentication user.
- Theme.
- Language.
- Global settings.
- Shared application data.

---

# 23. Component Architecture

Component Architecture ka matlab hai application ko components aur un ki responsibilities ke according organize karna.

Example E-commerce application:

```text
src/
│
├── components/
│   ├── Header/
│   │   ├── Header.jsx
│   │   └── Header.css
│   │
│   ├── Footer/
│   │   ├── Footer.jsx
│   │   └── Footer.css
│   │
│   ├── Button/
│   │   └── Button.jsx
│   │
│   └── ProductCard/
│       └── ProductCard.jsx
│
├── pages/
│   ├── Home.jsx
│   ├── Products.jsx
│   └── Contact.jsx
│
├── features/
│   ├── auth/
│   ├── cart/
│   └── checkout/
│
├── hooks/
├── context/
├── services/
│
├── App.jsx
└── main.jsx
```

### components/

Reusable UI components store karne ke liye.

### pages/

Application ke different pages ke liye.

### features/

Application ke specific business features organize karne ke liye.

### hooks/

Custom Hooks store karne ke liye.

### context/

React Context providers aur related logic ke liye.

### services/

API calls aur external services ke liye.

---

# 24. Component Design Best Practices

Professional React development mein ye practices follow karni chahiye:

### 1. Small Components

Bohat bara component banane ke bajaye us ko smaller components mein divide karein.

### 2. Single Responsibility

Har component ka clear purpose hona chahiye.

### 3. Reusability

Common UI ko reusable components mein convert karein.

### 4. Meaningful Names

Component names descriptive rakhein.

Correct:

```jsx
ProductCard
UserProfile
LoginForm
```

Avoid:

```jsx
Box1
Component2
Data
```

### 5. Avoid Unnecessary Re-renders

Performance issues hon to `React.memo`, `useMemo` aur `useCallback` ko carefully use karein.

### 6. Keep Components Readable

Component ke andar unrelated logic mix na karein.

### 7. Use Composition

Components ko combine karke complex UI build karein.

### 8. Separate API Logic

API communication ko zaroorat ke mutabiq services ya custom Hooks mein separate karein.

---

# 25. Common React Component Mistakes

### Mistake 1: Lowercase Component Name

Incorrect:

```jsx
function header() {
  return <h1>Header</h1>;
}
```

Correct:

```jsx
function Header() {
  return <h1>Header</h1>;
}
```

### Mistake 2: Component Ko Render Ke Andar Define Karna

Avoid:

```jsx
function App() {
  function Header() {
    return <h1>Header</h1>;
  }

  return <Header />;
}
```

Better:

```jsx
function Header() {
  return <h1>Header</h1>;
}

function App() {
  return <Header />;
}
```

Component ko parent ke andar define karne se har render par new component type create ho sakti hai, jis se state reset aur unnecessary remounting ho sakti hai.

### Mistake 3: Props Ko Directly Change Karna

Incorrect:

```jsx
function User(props) {
  props.name = "Ali";

  return <h1>{props.name}</h1>;
}
```

Props read-only hoti hain.

### Mistake 4: List Mein Key Na Dena

Incorrect:

```jsx
users.map(user => (
  <h2>{user.name}</h2>
))
```

Correct:

```jsx
users.map(user => (
  <h2 key={user.id}>{user.name}</h2>
))
```

### Mistake 5: Har Choti UI Ke Liye Component Banana

Har element ko separate component banana zaroori nahi. Component tab banayein jab us ka clear purpose, reuse ya independent behavior ho.

---

# 26. React Components Interview Questions

### Q1. React Component Kya Hai?

React Component reusable function ya class hoti hai jo UI ka ek part represent karti hai.

### Q2. React Components Ki Types Kya Hain?

Traditional types:
- Functional Components
- Class Components

### Q3. Functional Component Kya Hai?

JavaScript function jo JSX return karta hai.

### Q4. Class Component Kya Hai?

JavaScript class jo React.Component ko extend karti hai.

### Q5. Component Reusability Kya Hai?

Ek component ko multiple locations par reuse karna.

### Q6. Props Kya Hain?

Parent se child component ko data pass karne ka method.

### Q7. State Kya Hai?

Component ka internal data jo change ho sakta hai.

### Q8. Component Composition Kya Hai?

Multiple components ko combine karke complete UI create karna.

### Q9. children Prop Kya Hai?

Parent component ke tags ke darmiyan pass kiya gaya content.

### Q10. React.memo() Kya Hai?

Functional Component ko props ke shallow comparison ki base par unnecessary re-renders se bachane ke liye optimization.

### Q11. HOC Kya Hai?

Higher-Order Component ek function hai jo component receive karke enhanced component return karta hai.

### Q12. Controlled Component Kya Hai?

Aisa form component jis ki input value React state control karti hai.

### Q13. Uncontrolled Component Kya Hai?

Aisa form component jis ki input value DOM manage karta hai.

### Q14. Lazy Loading Kya Hai?

Component ko zaroorat par dynamically load karna.

### Q15. Error Boundary Kya Hai?

Aisa component jo child component tree ke rendering errors handle karke fallback UI show karta hai.

---

# 27. Practical Projects

React Components ki practice ke liye ye projects banayein:

## Beginner Level

1. Header Component
2. Footer Component
3. Profile Card
4. Reusable Button
5. Product Card
6. Simple Navbar

## Intermediate Level

1. Login Form
2. Registration Form
3. Todo Application
4. Product Listing
5. Search Component
6. Modal Component
7. Reusable Table
8. Pagination Component

## Advanced Level

1. Admin Dashboard
2. E-commerce UI
3. Authentication Layout
4. Role-Based Dashboard
5. Reusable Component Library
6. Dynamic Form Builder
7. Theme Switching System
8. Lazy Loaded Dashboard

---

# 28. Important React Component Topics Checklist

React Components ko properly master karne ke liye ye topics cover karein:

### Fundamentals
- [ ] What are React Components?
- [ ] Why Components?
- [ ] Functional Components
- [ ] Class Components
- [ ] Component Naming Convention
- [ ] JSX in Components
- [ ] Import and Export
- [ ] Default Export
- [ ] Named Export

### Component Communication
- [ ] Parent Components
- [ ] Child Components
- [ ] Props
- [ ] State
- [ ] children Prop
- [ ] Callback Props
- [ ] Lifting State Up
- [ ] Props Drilling
- [ ] Context API

### Component Patterns
- [ ] Component Composition
- [ ] Reusable Components
- [ ] Higher-Order Components
- [ ] Render Props
- [ ] Controlled Components
- [ ] Uncontrolled Components
- [ ] Compound Components
- [ ] Container and Presentational Components

### Rendering and Performance
- [ ] Component Re-rendering
- [ ] Conditional Rendering
- [ ] List Rendering
- [ ] React Fragments
- [ ] React.memo()
- [ ] PureComponent
- [ ] Lazy Loading
- [ ] Suspense
- [ ] Error Boundaries

### Advanced Concepts
- [ ] Component Lifecycle
- [ ] Custom Hooks
- [ ] Component Architecture
- [ ] Code Splitting
- [ ] Component Testing
- [ ] Accessibility
- [ ] Performance Optimization

---

# 29. Official React Documentation

React Components ko official documentation se bhi study karein:

1. [Your First Component](https://react.dev/learn/your-first-component)
2. [Importing and Exporting Components](https://react.dev/learn/importing-and-exporting-components)
3. [Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
4. [Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
5. [Conditional Rendering](https://react.dev/learn/conditional-rendering)
6. [Rendering Lists](https://react.dev/learn/rendering-lists)
7. [Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
8. [React Component Reference](https://react.dev/reference/react/Component)
9. [React.memo](https://react.dev/reference/react/memo)
10. [React.lazy](https://react.dev/reference/react/lazy)

---

# 30. Final Revision

React Components application ke UI ko reusable aur manageable parts mein divide karte hain.

Important concepts:

- Functional Components: JavaScript functions jo JSX return karti hain.
- Class Components: JavaScript classes jo React.Component extend karti hain.
- Props: Parent se child ko data pass karna.
- State: Component ka internal changing data.
- Composition: Multiple components ko combine karna.
- Reusability: Same component ko multiple places par use karna.
- Context API: Components ke darmiyan shared data provide karna.
- React.memo: Re-render optimization.
- Lazy Loading: Components ko on-demand load karna.
- Error Boundaries: Rendering errors handle karna.

**Learning Advice:** Sab se pehle Functional Components, Props, State, Composition aur Reusability ko practically master karein. Us ke baad advanced patterns aur performance optimization ki taraf jayein.