# React Lifecycle

## 1. React Lifecycle Kya Hai?

React Lifecycle se murad kisi React Component ki woh different stages hain jin se component apni life ke dauran guzarta hai.

Jab React mein koi component create hota hai, screen par show hota hai, update hota hai aur remove hota hai, to in tamam stages ko **Component Lifecycle** kaha jata hai.

React Component ki 3 main lifecycle phases hoti hain:

1. Mounting
2. Updating
3. Unmounting

### Simple Example

Sochiye aap ne React mein ek `UserProfile` component banaya:

```jsx
function UserProfile() {
  return <h1>Hello User!</h1>;
}
```

Jab component pehli baar screen par show hota hai, ye **Mounting** hai.

Jab component ka data ya props change hoti hain aur component dobara render hota hai, ye **Updating** hai.

Jab component screen se remove hota hai, ye **Unmounting** hai.

---

# 2. React Lifecycle Ki 3 Main Phases

## A. Mounting Phase

Mounting ka matlab hai component ka pehli baar DOM mein create hona aur screen par display hona.

Jab React kisi component ko render karta hai, to mounting phase start hoti hai.

Class Component mein mounting ke important lifecycle methods:

1. constructor()
2. render()
3. componentDidMount()

### 1. constructor()

Constructor component create hone par call hota hai.

Iska use:
- Initial state define karne ke liye.
- Class methods ko bind karne ke liye.
- Initial setup ke liye.

Example:

```jsx
import React, { Component } from "react";

class User extends Component {
  constructor(props) {
    super(props);

    this.state = {
      name: "Hassan"
    };
  }

  render() {
    return <h1>{this.state.name}</h1>;
  }
}

export default User;
```

**Important:**

- `super(props)` parent class ke constructor ko call karta hai.
- Constructor mein `this.state` se initial state define kar sakte hain.
- Constructor ke andar API calls nahi karni chahiye.

### 2. render()

`render()` method component ka UI return karta hai.

React isi method se decide karta hai ke screen par kya display karna hai.

```jsx
render() {
  return (
    <div>
      <h1>Hello React</h1>
    </div>
  );
}
```

**Important:**

- Render method pure hona chahiye.
- Is mein direct state update nahi karni chahiye.
- API calls ya side effects perform nahi karne chahiye.

### 3. componentDidMount()

Ye method component ke DOM mein successfully mount hone ke baad call hota hai.

Iska use:
- API calls.
- Event listeners add karna.
- Timers start karna.
- External libraries initialize karna.

Example:

```jsx
import React, { Component } from "react";

class Users extends Component {
  componentDidMount() {
    console.log("Component Mounted");

    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => res.json())
      .then(data => console.log(data));
  }

  render() {
    return <h1>Users List</h1>;
  }
}

export default Users;
```

**Important:**

`componentDidMount()` normally sirf ek baar call hota hai jab component mount hota hai.

---

## B. Updating Phase

Updating ka matlab hai component ki state ya props change hone ke baad component ka dobara render hona.

Example:

```jsx
this.setState({
  name: "Ali"
});
```

State update hone par React component ko dobara render karta hai.

Class Component mein updating ke important lifecycle methods:

1. shouldComponentUpdate()
2. render()
3. getSnapshotBeforeUpdate()
4. componentDidUpdate()

### 1. shouldComponentUpdate()

Ye method decide karta hai ke component ko dobara render hona chahiye ya nahi.

Example:

```jsx
shouldComponentUpdate(nextProps, nextState) {
  if (nextState.name !== this.state.name) {
    return true;
  }

  return false;
}
```

Agar method `true` return kare to component update hota hai.

Agar `false` return kare to React us update ke liye component ka re-render skip kar deta hai.

**Use:** Performance optimization.

### 2. render()

Updating phase mein bhi `render()` call hota hai.

Jab state ya props change hoti hain, React updated UI calculate karta hai.

```jsx
render() {
  return <h1>{this.state.name}</h1>;
}
```

### 3. getSnapshotBeforeUpdate()

Ye method DOM update hone se just pehle call hota hai.

Iska use DOM ki previous information capture karne ke liye hota hai.

Example:

```jsx
getSnapshotBeforeUpdate(prevProps, prevState) {
  return prevState.name;
}
```

Ye method jo value return karta hai, woh `componentDidUpdate()` ke third parameter mein receive hoti hai.

### 4. componentDidUpdate()

Ye method component update hone ke baad call hota hai.

Iska use:
- Updated props ya state ke baad additional work karna.
- API requests perform karna jab specific data change ho.
- DOM ke saath interaction karna.

Example:

```jsx
componentDidUpdate(prevProps, prevState) {
  if (prevState.name !== this.state.name) {
    console.log("Name Updated");
  }
}
```

**Important:**

`componentDidUpdate()` ke andar bina condition ke `setState()` call karne se infinite update loop create ho sakta hai.

---

## C. Unmounting Phase

Unmounting ka matlab hai component ka DOM se remove hona.

Example:

Agar user kisi page se doosre page par chala jaye aur purana component remove ho jaye, to ye unmounting hai.

Class Component ka main lifecycle method:

### componentWillUnmount()

Ye method component remove hone se just pehle call hota hai.

Iska use cleanup ke liye hota hai:

- Timers clear karna.
- Event listeners remove karna.
- Subscriptions cancel karna.
- Unnecessary resources release karna.

Example:

```jsx
import React, { Component } from "react";

class Timer extends Component {
  componentDidMount() {
    this.timer = setInterval(() => {
      console.log("Timer Running");
    }, 1000);
  }

  componentWillUnmount() {
    clearInterval(this.timer);
    console.log("Timer Stopped");
  }

  render() {
    return <h1>Timer Component</h1>;
  }
}

export default Timer;
```

Jab component remove hoga, `componentWillUnmount()` timer ko stop kar dega.

---

# 3. Complete Class Component Lifecycle Example

```jsx
import React, { Component } from "react";

class Counter extends Component {
  constructor(props) {
    super(props);

    this.state = {
      count: 0
    };

    console.log("Constructor Called");
  }

  componentDidMount() {
    console.log("Component Mounted");
  }

  shouldComponentUpdate(nextProps, nextState) {
    console.log("Should Component Update");

    return true;
  }

  getSnapshotBeforeUpdate(prevProps, prevState) {
    console.log("Before Update");

    return null;
  }

  componentDidUpdate(prevProps, prevState, snapshot) {
    console.log("Component Updated");
  }

  componentWillUnmount() {
    console.log("Component Unmounted");
  }

  render() {
    console.log("Render Called");

    return (
      <div>
        <h1>Count: {this.state.count}</h1>

        <button
          onClick={() =>
            this.setState({
              count: this.state.count + 1
            })
          }
        >
          Increment
        </button>
      </div>
    );
  }
}

export default Counter;
```

### Lifecycle Execution Order

**Mounting:**

1. constructor()
2. render()
3. componentDidMount()

**Updating:**

1. shouldComponentUpdate()
2. render()
3. getSnapshotBeforeUpdate()
4. componentDidUpdate()

**Unmounting:**

1. componentWillUnmount()

Note: Updating ke kuch methods optional hote hain. Agar `shouldComponentUpdate()` false return kare to normal update rendering aur us ke baad ke lifecycle steps skip ho jate hain.

---

# 4. Functional Components Mein Lifecycle

Modern React development mein Functional Components commonly use hote hain.

Functional Components mein Class Components ki tarah lifecycle methods available nahi hote.

In mein side effects handle karne ke liye `useEffect()` Hook use hota hai.

## useEffect() Kya Hai?

`useEffect()` React Hook hai jo component render hone ke baad side effects perform karne ke liye use hota hai.

Side effects ki examples:

- API calls.
- Event listeners.
- Timers.
- Subscriptions.
- Document title update karna.

Syntax:

```jsx
useEffect(() => {
  // Side effect code

  return () => {
    // Cleanup code
  };
}, [dependencies]);
```

Is mein:

- First argument: Effect function.
- Return function: Cleanup function.
- Second argument: Dependency array.

---

# 5. useEffect() Ki Different Forms

## A. Without Dependency Array

```jsx
useEffect(() => {
  console.log("Component Rendered");
});
```

Ye effect har render ke baad run hota hai.

Matlab:
- Initial render ke baad.
- Har subsequent update ke baad.

## B. Empty Dependency Array

```jsx
useEffect(() => {
  console.log("Component Mounted");
}, []);
```

Empty dependency array ka matlab hai effect component ke initial mount ke baad run hoga.

Lekin development mode mein React Strict Mode effect setup aur cleanup ko extra baar run kar sakta hai. Is liye development console mein multiple logs aa sakte hain.

## C. With Dependency Array

```jsx
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Count Changed:", count);
  }, [count]);

  return (
    <div>
      <h1>{count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

Is example mein effect tab run hoga jab `count` ki value change hogi.

---

# 6. useEffect() Cleanup Function

Cleanup function ka use resources ko clean karne ke liye hota hai.

Example:

```jsx
import { useEffect } from "react";

function Timer() {
  useEffect(() => {
    const timer = setInterval(() => {
      console.log("Timer Running");
    }, 1000);

    return () => {
      clearInterval(timer);
      console.log("Timer Cleaned");
    };
  }, []);

  return <h1>Timer Component</h1>;
}

export default Timer;
```

Cleanup function do important situations mein run hota hai:

1. Jab effect dobara run hone wala ho, to pehle previous effect ka cleanup hota hai.
2. Jab component unmount hota hai, to cleanup run hota hai.

Development Strict Mode mein React extra setup aur cleanup cycle bhi perform kar sakta hai.

---

# 7. Class Lifecycle vs useEffect()

| Class Component | Functional Component |
|---|---|
| constructor() | useState() for initial state |
| componentDidMount() | useEffect(..., []) |
| componentDidUpdate() | useEffect(..., [dependency]) |
| componentWillUnmount() | useEffect cleanup |
| shouldComponentUpdate() | React.memo / other optimizations |

Important: Ye direct one-to-one replacement nahi hain. `useEffect` ka behavior lifecycle methods se different hai. Ye side effects ko synchronize karne ke liye use hota hai.

---

# 8. API Call Using useEffect()

Functional Component mein API call karne ki example:

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function fetchUsers() {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );

      const data = await response.json();

      setUsers(data);
    }

    fetchUsers();
  }, []);

  return (
    <div>
      <h1>Users</h1>

      {users.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default Users;
```

### Is Code Mein Kya Ho Raha Hai?

1. Component render hota hai.
2. `useEffect()` execute hota hai.
3. API request send hoti hai.
4. API se data receive hota hai.
5. `setUsers()` state update karta hai.
6. React component ko dobara render karta hai.
7. Updated users screen par show hote hain.

---

# 9. Event Listener With Cleanup

```jsx
import { useEffect } from "react";

function WindowResize() {
  useEffect(() => {
    function handleResize() {
      console.log("Window Width:", window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return <h1>Resize Window</h1>;
}
```

Yahan:
- Component mount hone par event listener add hota hai.
- Component unmount hone par event listener remove hota hai.

---

# 10. Important Lifecycle Concepts

### Mounting
Component ka pehli baar screen par appear hona.

### Updating
State ya props change hone par component ka update hona.

### Unmounting
Component ka screen se remove hona.

### Re-rendering
Component function ya render method ka dobara execute hona, taake React updated UI calculate kar sake.

### Side Effects
Aise operations jo component ke normal rendering process se bahar external systems ke saath interact karte hain.

Examples:
- API requests.
- Timers.
- Event listeners.
- Browser document title update karna.

### Cleanup
Side effects se related resources ko release ya remove karna.

---

# 11. Common Mistakes

1. `useEffect()` ke andar dependency array ignore karna, jab dependencies required hon.
2. Effect ke andar infinite state update loop create karna.
3. Event listeners remove na karna.
4. Timers clear na karna.
5. API requests ke liye loading aur error states handle na karna.
6. Class component ke `render()` method mein API calls karna.
7. `componentDidUpdate()` mein bina condition ke `setState()` call karna.
8. `useEffect()` ke callback ko directly `async` banana.

Incorrect:

```jsx
useEffect(async () => {
  const response = await fetch("/api/users");
}, []);
```

Correct:

```jsx
useEffect(() => {
  async function fetchUsers() {
    const response = await fetch("/api/users");
    const data = await response.json();

    console.log(data);
  }

  fetchUsers();
}, []);
```

---

# 12. React Lifecycle Interview Questions

### Q1. React Lifecycle Kya Hai?

Component ki different stages ko React Lifecycle kehte hain: Mounting, Updating aur Unmounting.

### Q2. React Lifecycle Ki Kitni Main Phases Hain?

Teen:
- Mounting
- Updating
- Unmounting

### Q3. componentDidMount() Kab Call Hota Hai?

Jab component DOM mein successfully mount ho jata hai.

### Q4. componentDidUpdate() Kab Call Hota Hai?

Jab component update ho chuka hota hai.

### Q5. componentWillUnmount() Ka Kya Use Hai?

Component remove hone se pehle cleanup perform karne ke liye.

### Q6. useEffect() Kya Hai?

Functional Components mein side effects manage karne ke liye React Hook.

### Q7. Empty Dependency Array Ka Kya Matlab Hai?

Effect initial mount ke baad run hota hai. Development Strict Mode mein extra setup/cleanup cycle ho sakti hai.

### Q8. Cleanup Function Kya Hai?

Effect ke resources ko clean karne ke liye return kiya gaya function.

### Q9. Kya Functional Components Mein Lifecycle Methods Hote Hain?

Nahi. Functional Components mein Hooks use hote hain, jaise `useEffect()`.

### Q10. shouldComponentUpdate() Ka Kya Use Hai?

Ye decide karta hai ke component ko update ke liye re-render karna chahiye ya nahi.

---

# 13. Practice Tasks

1. Ek Class Component banao aur constructor() use karo.
2. `componentDidMount()` mein API call karo.
3. Counter banao aur `componentDidUpdate()` use karo.
4. Timer banao aur `componentWillUnmount()` mein timer clear karo.
5. Functional Component mein `useEffect()` use karo.
6. Empty dependency array aur dependency array ke behavior ko test karo.
7. Window resize event listener add karo aur cleanup karo.
8. API data fetch karke screen par display karo.

---

# 14. Quick Revision

| Concept | Meaning |
|---|---|
| Lifecycle | Component ki different stages |
| Mounting | Component ka screen par appear hona |
| Updating | Component ka update hona |
| Unmounting | Component ka remove hona |
| constructor() | Initial setup |
| render() | UI return karna |
| componentDidMount() | Mount hone ke baad |
| shouldComponentUpdate() | Update decide karna |
| getSnapshotBeforeUpdate() | DOM update se pehle information lena |
| componentDidUpdate() | Update hone ke baad |
| componentWillUnmount() | Remove hone se pehle cleanup |
| useEffect() | Functional Components mein side effects |
| Cleanup | Resources clean karna |

---

# 15. Official React Documentation

React Lifecycle aur Hooks ko mazeed samajhne ke liye official documentation:

- [React Component Lifecycle](https://react.dev/reference/react/Component)
- [React useEffect Hook](https://react.dev/reference/react/useEffect)
- [Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React Hooks](https://react.dev/reference/react/hooks)