# React Hooks — Complete Guide

## 1. What are React Hooks?

React Hooks special JavaScript functions hain jo humein React ke features functional components ke andar use karne ki facility dete hain.

Hooks ki madad se hum functional components mein:

- State manage kar sakte hain.
- API requests perform kar sakte hain.
- Side effects handle kar sakte hain.
- Components ke darmiyan data share kar sakte hain.
- DOM elements access kar sakte hain.
- Reusable logic create kar sakte hain.
- Rendering performance optimize kar sakte hain.

React Hooks React 16.8 mein introduce hue thay.

Hooks se pehle state aur lifecycle features use karne ke liye class components ki zaroorat hoti thi. Hooks ke baad functional components mein bhi ye features available ho gaye.

---

# 2. Types of React Hooks

React mein multiple built-in Hooks available hain.

| Hook | Purpose |
|---|---|
| `useState` | Component ki state manage karta hai. |
| `useEffect` | External systems ke sath synchronization handle karta hai. |
| `useContext` | Context se shared data access karta hai. |
| `useRef` | Mutable values aur DOM references store karta hai. |
| `useReducer` | Complex state manage karta hai. |
| `useMemo` | Calculation ka result cache karta hai. |
| `useCallback` | Function definition cache karta hai. |
| `useLayoutEffect` | Browser paint se pehle DOM layout read ya update karta hai. |
| `useId` | Accessibility ke liye unique IDs generate karta hai. |
| `useTransition` | Non-urgent state updates ko lower priority deta hai. |
| `useDeferredValue` | Kisi value ki update ko defer karta hai. |
| `useImperativeHandle` | Component ke through expose hone wale ref handle ko customize karta hai. |
| `useSyncExternalStore` | External store ke sath subscription manage karta hai. |
| `useInsertionEffect` | CSS-in-JS libraries ke liye insertion-related effect provide karta hai. |

Is guide mein pehle commonly used Hooks detail mein samjhenge.

---

# 3. useState() — Manage Component State

`useState` React ka sab se commonly used Hook hai.

Iska purpose functional component ke andar state create aur manage karna hai.

State kisi component ka data hota hai jo time ke sath change ho sakta hai.

Examples:

- Counter value
- User information
- Form input
- Login status
- Modal visibility
- Selected tab
- Shopping cart items

### Syntax

```jsx
const [state, setState] = useState(initialValue);
```

Is syntax mein:

- `state`: Current state value.
- `setState`: State update karne wala function.
- `initialValue`: State ki initial value.

### Example 1: Counter

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>

      <button
        onClick={() => setCount(count + 1)}
      >
        Increment
      </button>

      <button
        onClick={() => setCount(count - 1)}
      >
        Decrement
      </button>
    </div>
  );
}

export default Counter;
```

### Explanation

```jsx
const [count, setCount] = useState(0);
```

Yahan:

- `count` ki initial value `0` hai.
- `setCount` state update karega.
- Jab state update hogi, React component ko dobara render karega.

### Example 2: Boolean State

```jsx
import { useState } from "react";

function Toggle() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsOpen(!isOpen)}>
        Toggle
      </button>

      {isOpen && <h2>Content is Visible</h2>}
    </div>
  );
}

export default Toggle;
```

Yahan `isOpen` ki initial value `false` hai.

Button click karne par value `true` ya `false` hoti rahegi.

### Example 3: Input Handling

```jsx
import { useState } from "react";

function Login() {
  const [email, setEmail] = useState("");

  return (
    <div>
      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Enter Email"
      />

      <h3>{email}</h3>
    </div>
  );
}

export default Login;
```

### Example 4: Object State

```jsx
import { useState } from "react";

function UserProfile() {
  const [user, setUser] = useState({
    name: "Hassan",
    age: 24,
    city: "Lahore",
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
      <h2>{user.age}</h2>
      <h2>{user.city}</h2>

      <button onClick={updateName}>
        Update Name
      </button>
    </div>
  );
}

export default UserProfile;
```

**Important:** React state ko directly mutate nahi karna chahiye. Objects aur arrays update karte waqt naya object ya array create karein.

### Functional State Update

Jab new state previous state par depend karti ho, to functional updater use karna behtar hota hai.

```jsx
setCount((previousCount) => previousCount + 1);
```

Ye approach multiple queued state updates mein bhi reliable hoti hai.

---

# 4. useEffect() — Handle Side Effects

`useEffect` React ka Hook hai jo component ko external systems ke sath synchronize karne ke liye use hota hai.

Side effects se murad aise operations hain jo component ki normal rendering calculation se bahar hote hain.

Examples:

- API requests
- Event listeners
- Timers
- Browser subscriptions
- WebSocket connections
- External libraries ke sath synchronization

### Syntax

```jsx
useEffect(() => {
  // Side effect logic

  return () => {
    // Cleanup logic
  };
}, [dependencies]);
```

Is mein:

- Effect function: Side effect execute karta hai.
- Cleanup function: Resources ko clean karta hai.
- Dependency array: Decide karti hai ke effect kab dobara run hoga.

### Example 1: Component Mount Hone Par

```jsx
import { useEffect } from "react";

function App() {
  useEffect(() => {
    console.log("Component Mounted");
  }, []);

  return <h1>Hello React</h1>;
}

export default App;
```

Empty dependency array ka matlab hai effect initial mount ke baad run hoga.

Development Strict Mode mein React extra setup aur cleanup cycle perform kar sakta hai.

### Example 2: State Change Hone Par

```jsx
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Count Updated:", count);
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

export default Counter;
```

Jab `count` change hoga, effect dobara execute hoga.

### Example 3: API Fetching

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
          {
            signal: controller.signal,
          }
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          setError(error.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchUsers();

    return () => {
      controller.abort();
    };
  }, []);

  if (loading) return <p>Loading...</p>;

  if (error) return <p>{error}</p>;

  return (
    <div>
      {users.map((user) => (
        <h3 key={user.id}>{user.name}</h3>
      ))}
    </div>
  );
}

export default Users;
```

### Example 4: Dependency Array

`useEffect` ki dependency array effect ki execution control karti hai.

**Without dependency array:**

```jsx
useEffect(() => {
  console.log("After Every Render");
});
```

Effect har committed render ke baad execute hoga.

**With empty dependency array:**

```jsx
useEffect(() => {
  console.log("Initial Mount");
}, []);
```

Effect initial mount ke baad execute hoga.

**With dependencies:**

```jsx
useEffect(() => {
  console.log("Count Changed");
}, [count]);
```

Effect tab dobara execute hoga jab `count` change hoga.

### Cleanup Function

Cleanup function resources ko release karne ke liye use hota hai.

```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Running...");
  }, 1000);

  return () => {
    clearInterval(timer);
  };
}, []);
```

React effect dobara run karne se pehle aur component remove hone par cleanup execute karta hai.

### Important Notes

- Har calculation ke liye useEffect use na karein.
- Jo value rendering ke dauran calculate ho sakti ho, uske liye effect ki zaroorat nahi.
- API requests ke liye framework ya data-fetching libraries ko prefer kiya ja sakta hai.
- Dependencies ko unnecessarily omit na karein.

---

# 5. useContext() — Share Data Between Components

`useContext` React ka Hook hai jo Context se data access karne ke liye use hota hai.

Jab multiple components ko same data ki zaroorat ho, to Context API useful hoti hai.

Is se har component ko manually props pass karne ki zaroorat kam ho jati hai.

Is problem ko Prop Drilling kehte hain.

### Common Uses

- Authentication user
- Theme
- Language settings
- Application configuration
- Shared application data

### Step 1: Create Context

```jsx
import { createContext } from "react";

export const UserContext = createContext(null);
```

### Step 2: Create Provider

```jsx
import { UserContext } from "./UserContext";

function App() {
  return (
    <UserContext.Provider value="Hassan">
      <Profile />
    </UserContext.Provider>
  );
}

export default App;
```

### Step 3: Consume Context

```jsx
import { useContext } from "react";
import { UserContext } from "./UserContext";

function Profile() {
  const user = useContext(UserContext);

  return <h1>Hello, {user}</h1>;
}

export default Profile;
```

### Context Kaise Work Karta Hai?

1. `createContext()` Context create karta hai.
2. Provider shared value provide karta hai.
3. `useContext()` nearest matching Provider ki value read karta hai.
4. Context value change hone par consumers update ho sakte hain.

### Context with State

```jsx
import { createContext, useState } from "react";

export const ThemeContext = createContext(null);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  const toggleTheme = () => {
    setTheme((previousTheme) =>
      previousTheme === "light" ? "dark" : "light"
    );
  };

  return (
    <ThemeContext.Provider
      value={{ theme, toggleTheme }}
    >
      {children}
    </ThemeContext.Provider>
  );
}

export default ThemeProvider;
```

Context ko consume karne wala component:

```jsx
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext";

function Header() {
  const { theme, toggleTheme } = useContext(ThemeContext);

  return (
    <header>
      <h1>Current Theme: {theme}</h1>

      <button onClick={toggleTheme}>
        Change Theme
      </button>
    </header>
  );
}
```

---

# 6. useRef() — Keep a Reference

`useRef` React ka Hook hai jo aisi value store karta hai jo renders ke darmiyan preserve rehti hai.

Iska `.current` property update karne se component re-render nahi hota.

`useRef` commonly DOM elements access karne ke liye bhi use hota hai.

### Syntax

```jsx
const reference = useRef(initialValue);
```

### Example 1: Input Focus

```jsx
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} />

      <button onClick={focusInput}>
        Focus Input
      </button>
    </div>
  );
}

export default App;
```

### Explanation

```jsx
const inputRef = useRef(null);
```

Ye ek reference object create karta hai.

```jsx
<input ref={inputRef} />
```

React input element ko `inputRef.current` mein set karta hai.

```jsx
inputRef.current?.focus();
```

Is se input automatically focus ho jata hai.

### Example 2: Store Previous Value

```jsx
import { useEffect, useRef, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  const previousCount = useRef();

  useEffect(() => {
    previousCount.current = count;
  }, [count]);

  return (
    <div>
      <h2>Current: {count}</h2>

      <h2>Previous: {previousCount.current}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

export default Counter;
```

### Example 3: Store Timer ID

```jsx
import { useRef } from "react";

function Timer() {
  const timerRef = useRef(null);

  function startTimer() {
    timerRef.current = setInterval(() => {
      console.log("Timer Running");
    }, 1000);
  }

  function stopTimer() {
    clearInterval(timerRef.current);
  }

  return (
    <div>
      <button onClick={startTimer}>Start</button>
      <button onClick={stopTimer}>Stop</button>
    </div>
  );
}
```

### useRef Kab Use Karein?

- Input focus karna.
- DOM elements access karna.
- Timer IDs store karna.
- Previous values maintain karna.
- Mutable values store karna.

### useState vs useRef

| useState | useRef |
|---|---|
| State store karta hai. | Mutable reference store karta hai. |
| Update par render schedule hota hai. | `.current` update par render nahi hota. |
| UI update karne ke liye useful hai. | DOM aur non-rendering data ke liye useful hai. |

**Important:** Agar kisi value ki change hone par UI update karni ho, to useState use karein. useRef ko rendering ke dauran mutate karne se avoid karein.

---

# 7. useReducer() — Manage Complex State

`useReducer` React ka Hook hai jo complex state management ke liye use hota hai.

Ye state ko update karne ke liye reducer function aur actions ka concept use karta hai.

Jab multiple state updates related hon, to useReducer useful hota hai.

### Syntax

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

Is mein:

- `state`: Current state.
- `dispatch`: Action dispatch karne wala function.
- `reducer`: State update logic.
- `initialState`: Initial state.

### Example: Counter

```jsx
import { useReducer } from "react";

const initialState = {
  count: 0,
};

function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return {
        count: state.count + 1,
      };

    case "decrement":
      return {
        count: state.count - 1,
      };

    case "reset":
      return {
        count: 0,
      };

    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(
    reducer,
    initialState
  );

  return (
    <div>
      <h1>{state.count}</h1>

      <button
        onClick={() => dispatch({ type: "increment" })}
      >
        Increment
      </button>

      <button
        onClick={() => dispatch({ type: "decrement" })}
      >
        Decrement
      </button>

      <button
        onClick={() => dispatch({ type: "reset" })}
      >
        Reset
      </button>
    </div>
  );
}

export default Counter;
```

### useReducer Kaise Work Karta Hai?

1. Initial state define hoti hai.
2. User koi action perform karta hai.
3. `dispatch()` action reducer ko send karta hai.
4. Reducer current state aur action receive karta hai.
5. Reducer new state return karta hai.
6. React updated state ke sath component render karta hai.

### Example: Form State

```jsx
import { useReducer } from "react";

const initialState = {
  name: "",
  email: "",
};

function reducer(state, action) {
  switch (action.type) {
    case "update":
      return {
        ...state,
        [action.field]: action.value,
      };

    case "reset":
      return initialState;

    default:
      return state;
  }
}

function Form() {
  const [state, dispatch] = useReducer(
    reducer,
    initialState
  );

  return (
    <div>
      <input
        value={state.name}
        placeholder="Name"
        onChange={(event) =>
          dispatch({
            type: "update",
            field: "name",
            value: event.target.value,
          })
        }
      />

      <input
        value={state.email}
        placeholder="Email"
        onChange={(event) =>
          dispatch({
            type: "update",
            field: "email",
            value: event.target.value,
          })
        }
      />

      <button onClick={() => dispatch({ type: "reset" })}>
        Reset
      </button>

      <pre>{JSON.stringify(state, null, 2)}</pre>
    </div>
  );
}

export default Form;
```

### useState vs useReducer

| useState | useReducer |
|---|---|
| Simple state ke liye. | Complex state ke liye. |
| Direct setter use hota hai. | Dispatch aur reducer use hote hain. |
| Simple update logic. | Centralized update logic. |
| Small components mein useful. | Multiple related state transitions mein useful. |

---

# 8. useMemo() — Cache a Calculation

`useMemo` React ka Hook hai jo calculation ke result ko cache karta hai.

Agar component dobara render ho aur dependencies same hon, to React previous calculated result reuse kar sakta hai.

Iska main purpose expensive calculations ko unnecessary repeat hone se bachana hai.

### Syntax

```jsx
const memoizedValue = useMemo(() => {
  return calculation;
}, [dependencies]);
```

### Example

```jsx
import { useMemo, useState } from "react";

function App() {
  const [number, setNumber] = useState(1);
  const [count, setCount] = useState(0);

  const calculation = useMemo(() => {
    console.log("Calculating...");

    return number * 100;
  }, [number]);

  return (
    <div>
      <h2>Result: {calculation}</h2>

      <button
        onClick={() => setNumber((value) => value + 1)}
      >
        Change Number
      </button>

      <button
        onClick={() => setCount((value) => value + 1)}
      >
        Change Count
      </button>

      <p>Count: {count}</p>
    </div>
  );
}

export default App;
```

### Explanation

`calculation` ki value `number * 100` se calculate hoti hai.

Agar sirf `count` update ho, to calculation dobara execute nahi hogi kyun ke `number` change nahi hua.

### Example: Filter Users

```jsx
import { useMemo, useState } from "react";

function Users() {
  const [search, setSearch] = useState("");

  const users = [
    { id: 1, name: "Hassan" },
    { id: 2, name: "Ali" },
    { id: 3, name: "Ahmed" },
  ];

  const filteredUsers = useMemo(() => {
    return users.filter((user) =>
      user.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [search]);

  return (
    <div>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
        placeholder="Search user..."
      />

      {filteredUsers.map((user) => (
        <h3 key={user.id}>{user.name}</h3>
      ))}
    </div>
  );
}

export default Users;
```

### useMemo Kab Use Karein?

- Expensive calculations.
- Large arrays filtering.
- Large arrays sorting.
- Complex data transformation.
- Stable object values ki zaroorat.

**Important:** useMemo har jagah use karna zaroori nahi. Ye performance optimization hai, code correctness ke liye requirement nahi.

---

# 9. useCallback() — Cache a Function

`useCallback` React ka Hook hai jo function definition ko cache karta hai.

Normally component render hone par uske andar defined functions dobara create ho sakte hain.

useCallback dependency change na hone ki surat mein previous function reference preserve kar sakta hai.

### Syntax

```jsx
const memoizedFunction = useCallback(() => {
  // Function logic
}, [dependencies]);
```

### Example

```jsx
import { useCallback, useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Button Clicked");
  }, []);

  return (
    <div>
      <h1>{count}</h1>

      <button
        onClick={() => setCount((value) => value + 1)}
      >
        Increment
      </button>

      <button onClick={handleClick}>
        Log Message
      </button>
    </div>
  );
}

export default App;
```

### useCallback with React.memo

```jsx
import { memo, useCallback, useState } from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child Rendered");

  return (
    <button onClick={onClick}>
      Click Child
    </button>
  );
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child Button Clicked");
  }, []);

  return (
    <div>
      <h1>{count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}

export default Parent;
```

Yahan:

- `React.memo` Child component ko memoize karta hai.
- `useCallback` function reference ko stable rakhta hai.
- Parent re-render hone par Child ka unnecessary render skip ho sakta hai.

### useMemo vs useCallback

| useMemo | useCallback |
|---|---|
| Calculation ka result cache karta hai. | Function definition cache karta hai. |
| Memoized value return karta hai. | Memoized function return karta hai. |
| Expensive calculations mein useful. | Stable function reference mein useful. |

**Simple Rule:**

- Value cache karni ho: `useMemo`
- Function cache karna ho: `useCallback`

---

# 10. useLayoutEffect() — Measure Layout Before Paint

`useLayoutEffect` React ka Hook hai jo DOM update hone ke baad aur browser paint karne se pehle execute hota hai.

Iska use tab hota hai jab humein screen display hone se pehle DOM ki dimensions measure ya adjust karni hon.

### Syntax

```jsx
useLayoutEffect(() => {
  // Layout measurement or adjustment
}, [dependencies]);
```

### Example: Element Height Measure Karna

```jsx
import {
  useLayoutEffect,
  useRef,
  useState,
} from "react";

function App() {
  const boxRef = useRef(null);

  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    if (boxRef.current) {
      const elementHeight =
        boxRef.current.getBoundingClientRect().height;

      setHeight(elementHeight);
    }
  }, []);

  return (
    <div>
      <div ref={boxRef}>
        Measure This Element
      </div>

      <p>Height: {height}px</p>
    </div>
  );
}

export default App;
```

### useEffect vs useLayoutEffect

| useEffect | useLayoutEffect |
|---|---|
| External systems ke sath synchronization. | Layout measurement aur adjustment. |
| Generally browser paint ke baad. | Browser paint se pehle. |
| Painting ko normally block nahi karta. | Painting ko block kar sakta hai. |
| Most effects ke liye preferred. | Specific layout requirements ke liye. |

**Important:** Most situations mein `useEffect` prefer karein. `useLayoutEffect` sirf tab use karein jab browser paint se pehle DOM measurement ya adjustment required ho.

---

# 11. Custom Hooks — Reuse Logic

Custom Hook ek JavaScript function hota hai jiska naam `use` se start hota hai aur jo doosre React Hooks use kar sakta hai.

Custom Hooks ka purpose reusable stateful logic create karna hai.

Agar same logic multiple components mein use ho rahi ho, to usay Custom Hook mein convert kiya ja sakta hai.

### Example: useWindowWidth

```jsx
import { useEffect, useState } from "react";

function useWindowWidth() {
  const [width, setWidth] = useState(() => window.innerWidth);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return width;
}

export default useWindowWidth;
```

### Custom Hook Use Karna

```jsx
import useWindowWidth from "./useWindowWidth";

function App() {
  const width = useWindowWidth();

  return (
    <h1>
      Window Width: {width}px
    </h1>
  );
}

export default App;
```

### Custom Hooks Ke Benefits

- Logic reuse hoti hai.
- Components clean rehte hain.
- Code duplication kam hoti hai.
- Application maintain karna easy hota hai.
- Stateful logic separate ho jati hai.

### Custom Hook Examples

Aap apni applications mein ye Custom Hooks bana sakte hain:

```text
hooks/
├── useAuth.js
├── useFetch.js
├── useDebounce.js
├── useLocalStorage.js
├── useWindowWidth.js
├── useToggle.js
├── useOutsideClick.js
└── useMediaQuery.js
```

**Important:** Server-rendered applications mein `window` jaisi browser APIs ko safely access karein. Server par `window` available nahi hota.

---

# 12. Other Important React Hooks

React mein kuch aur built-in Hooks bhi available hain jo advanced applications mein use hote hain.

## 12.1 useId()

`useId` accessibility attributes ke liye unique IDs generate karta hai.

### Example

```jsx
import { useId } from "react";

function PasswordInput() {
  const id = useId();

  return (
    <div>
      <label htmlFor={id}>
        Password
      </label>

      <input
        id={id}
        type="password"
      />
    </div>
  );
}

export default PasswordInput;
```

Is se label aur input ke darmiyan proper relationship create hota hai.

**Use Case:**

- Labels aur inputs connect karna.
- Accessibility relationships.
- ARIA attributes.

Note: `useId` list items ke keys generate karne ke liye use nahi karna chahiye.

## 12.2 useTransition()

`useTransition` non-urgent state updates ko lower priority dene ke liye use hota hai.

### Example

```jsx
import { useState, useTransition } from "react";

function SearchApp() {
  const [search, setSearch] = useState("");
  const [filter, setFilter] = useState("");

  const [isPending, startTransition] = useTransition();

  function handleChange(event) {
    const value = event.target.value;

    setSearch(value);

    startTransition(() => {
      setFilter(value);
    });
  }

  return (
    <div>
      <input
        value={search}
        onChange={handleChange}
      />

      {isPending && <p>Updating...</p>}

      <ExpensiveList filter={filter} />
    </div>
  );
}
```

### Explanation

- Input update urgent hai.
- Expensive list update non-urgent hai.
- `startTransition` React ko non-urgent update identify karne mein help karta hai.
- `isPending` batata hai ke transition pending hai ya nahi.

## 12.3 useDeferredValue()

`useDeferredValue` kisi value ki updated copy ko defer karne ke liye use hota hai.

### Example

```jsx
import {
  useDeferredValue,
  useState,
} from "react";

function SearchApp() {
  const [search, setSearch] = useState("");

  const deferredSearch = useDeferredValue(search);

  return (
    <div>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
      />

      <ExpensiveList search={deferredSearch} />
    </div>
  );
}
```

Is se input ki value immediately update hoti hai, jabke expensive list ka update defer ho sakta hai.

## 12.4 useImperativeHandle()

`useImperativeHandle` component ke through expose hone wale ref handle ko customize karta hai.

Ye tab useful hota hai jab parent component ko child component ki limited imperative functionality provide karni ho.

### Example

```jsx
import {
  useImperativeHandle,
  useRef,
  forwardRef,
} from "react";

const CustomInput = forwardRef(function CustomInput(props, ref) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current?.focus();
    },

    clear() {
      if (inputRef.current) {
        inputRef.current.value = "";
      }
    },
  }));

  return <input ref={inputRef} />;
});

function App() {
  const inputRef = useRef(null);

  return (
    <div>
      <CustomInput ref={inputRef} />

      <button onClick={() => inputRef.current.focus()}>
        Focus
      </button>

      <button onClick={() => inputRef.current.clear()}>
        Clear
      </button>
    </div>
  );
}

export default App;
```

## 12.5 useSyncExternalStore()

`useSyncExternalStore` external store ke sath subscribe karne aur uski current value read karne ke liye use hota hai.

Ye external state libraries aur browser APIs ke integrations mein useful hai.

### Syntax

```jsx
const snapshot = useSyncExternalStore(
  subscribe,
  getSnapshot
);
```

Is mein:

- `subscribe`: Store updates ki subscription manage karta hai.
- `getSnapshot`: Current store value return karta hai.

## 12.6 useInsertionEffect()

`useInsertionEffect` mainly CSS-in-JS libraries ke liye designed hai.

Ye DOM mutations se pehle style-related insertions ke liye use hota hai.

Normal application development mein is Hook ki zaroorat bohat kam hoti hai.

---

# 13. Rules of Hooks

React Hooks use karte waqt kuch important rules follow karna zaroori hai.

### Rule 1: Hooks Always Top Level Par Call Karein

Hooks ko loops, conditions ya nested functions ke andar call nahi karna chahiye.

Incorrect:

```jsx
function App() {
  if (true) {
    const [count, setCount] = useState(0);
  }

  return <h1>Hello</h1>;
}
```

Correct:

```jsx
function App() {
  const [count, setCount] = useState(0);

  if (count > 0) {
    console.log("Count is greater than zero");
  }

  return <h1>{count}</h1>;
}
```

### Rule 2: Hooks Sirf React Functions Mein Call Karein

Hooks ko:

- Functional components mein.
- Custom Hooks mein.

Call karna chahiye.

Ordinary JavaScript functions mein Hooks call nahi karne chahiye.

### Rule 3: Class Components Mein Hooks Use Nahi Hote

Hooks functional components ke liye hain.

Class components mein state aur lifecycle ke liye class-based APIs use hoti hain.

### Rule 4: Hooks Ka Order Same Rakhein

Har render mein Hooks ka call order same rehna chahiye.

Is liye conditional Hook calls avoid karein.

---

# 14. React Hooks Folder Structure

Professional React application mein custom Hooks ko separate folder mein organize karna useful hota hai.

```text
src/
│
├── components/
│   ├── Header.jsx
│   ├── Footer.jsx
│   └── Button.jsx
│
├── hooks/
│   ├── useAuth.js
│   ├── useFetch.js
│   ├── useDebounce.js
│   ├── useLocalStorage.js
│   ├── useToggle.js
│   └── useWindowWidth.js
│
├── context/
│   ├── AuthContext.jsx
│   └── ThemeContext.jsx
│
├── pages/
│   ├── Home.jsx
│   └── Dashboard.jsx
│
├── App.jsx
└── main.jsx
```

Har project mein ye exact structure follow karna zaroori nahi. Structure application ki requirements ke mutabiq change ho sakta hai.

---

# 15. Which React Hook Should You Use?

| Requirement | Hook |
|---|---|
| Component state manage karni ho | useState |
| External system synchronize karna ho | useEffect |
| Shared Context data read karna ho | useContext |
| DOM element access karna ho | useRef |
| Complex state transitions manage karni hon | useReducer |
| Expensive calculation cache karni ho | useMemo |
| Function reference cache karna ho | useCallback |
| DOM layout measure karna ho | useLayoutEffect |
| Reusable stateful logic create karni ho | Custom Hook |
| Accessibility IDs generate karni hon | useId |
| Non-urgent updates manage karni hon | useTransition |
| Value update defer karni ho | useDeferredValue |
| Custom ref handle expose karna ho | useImperativeHandle |
| External store subscribe karna ho | useSyncExternalStore |
| CSS-in-JS style insertion handle karni ho | useInsertionEffect |

---

# 16. React Hooks Interview Questions

### Q1. What are React Hooks?

React Hooks special functions hain jo functional components mein React features use karne ki facility dete hain.

### Q2. What is useState?

useState functional components mein state create aur update karne ke liye use hota hai.

### Q3. What is useEffect?

useEffect component ko external systems ke sath synchronize karne ke liye use hota hai.

### Q4. What is the dependency array in useEffect?

Dependency array decide karti hai ke effect ko kin values ke change hone par dobara execute hona chahiye.

### Q5. What is useContext?

useContext Context se shared data read karne ke liye use hota hai.

### Q6. What is useRef?

useRef mutable reference store karta hai aur DOM elements access karne ke liye use hota hai.

### Q7. Does updating useRef cause re-render?

Nahi. `.current` update karne se React component re-render nahi hota.

### Q8. What is useReducer?

useReducer reducer function aur actions ki madad se state manage karta hai.

### Q9. What is useMemo?

useMemo calculation ka result cache karta hai.

### Q10. What is useCallback?

useCallback function definition ko cache karta hai.

### Q11. Difference between useMemo and useCallback?

useMemo calculated value return karta hai, jabke useCallback function reference return karta hai.

### Q12. What is useLayoutEffect?

useLayoutEffect DOM update ke baad aur browser paint se pehle execute hota hai.

### Q13. What is a Custom Hook?

Custom Hook reusable JavaScript function hota hai jo React Hooks use karta hai aur jiska naam `use` se start hota hai.

### Q14. Can Hooks be used inside conditions?

Nahi. Hooks ko component ya custom Hook ke top level par call karna chahiye.

### Q15. What is Prop Drilling?

Jab data ko multiple intermediate components ke through pass karna pade, to isay Prop Drilling kehte hain.

### Q16. How can Context API help?

Context API shared data ko multiple components tak provide kar sakti hai bina har intermediate component se props pass kiye.

### Q17. What is useTransition?

useTransition non-urgent state updates ko lower priority par process karne mein help karta hai.

### Q18. What is useDeferredValue?

useDeferredValue kisi value ki updated copy ko defer karne mein help karta hai.

### Q19. What is the purpose of cleanup in useEffect?

Cleanup timers, event listeners aur subscriptions jaise resources ko release karne ke liye use hota hai.

### Q20. Can Hooks be used in class components?

Nahi. React Hooks functional components aur custom Hooks ke liye hain.

---

# 17. Practical Projects to Learn React Hooks

React Hooks ko properly samajhne ke liye ye projects banayein.

### Project 1: Counter Application

Hooks:
- useState

Features:
- Increment
- Decrement
- Reset
- Current count display

### Project 2: API Users Application

Hooks:
- useState
- useEffect

Features:
- API se users fetch karna.
- Loading state.
- Error handling.
- Users display karna.

### Project 3: Theme Switcher

Hooks:
- useState
- useContext

Features:
- Light theme.
- Dark theme.
- Shared theme state.
- Multiple components mein theme apply karna.

### Project 4: Stopwatch

Hooks:
- useState
- useRef
- useEffect

Features:
- Start timer.
- Stop timer.
- Reset timer.
- Timer ID reference mein store karna.

### Project 5: Shopping Cart

Hooks:
- useReducer
- useContext

Features:
- Add product.
- Remove product.
- Update quantity.
- Calculate total.
- Shared cart state.

### Project 6: Search Application

Hooks:
- useState
- useEffect
- useMemo

Features:
- Search users.
- Filter results.
- API integration.
- Loading state.

### Project 7: Custom Hooks Library

Hooks:
- Custom Hooks
- useState
- useEffect
- useRef

Features:
- useFetch
- useDebounce
- useToggle
- useLocalStorage
- useWindowWidth

---

# 18. Final Learning Checklist

React Hooks seekhte waqt ye checklist follow karein:

- [ ] useState
- [ ] useEffect
- [ ] useContext
- [ ] useRef
- [ ] useReducer
- [ ] useMemo
- [ ] useCallback
- [ ] useLayoutEffect
- [ ] Custom Hooks
- [ ] useId
- [ ] useTransition
- [ ] useDeferredValue
- [ ] useImperativeHandle
- [ ] useSyncExternalStore
- [ ] useInsertionEffect
- [ ] Rules of Hooks
- [ ] Dependency arrays
- [ ] Effect cleanup
- [ ] Practical projects
- [ ] Hooks interview questions

---

# 19. Official Documentation

React Hooks ki official documentation:

1. **Built-in Hooks:**  
   https://react.dev/reference/react/hooks

2. **useState:**  
   https://react.dev/reference/react/useState

3. **useEffect:**  
   https://react.dev/reference/react/useEffect

4. **useContext:**  
   https://react.dev/reference/react/useContext

5. **useRef:**  
   https://react.dev/reference/react/useRef

6. **useReducer:**  
   https://react.dev/reference/react/useReducer

7. **useMemo:**  
   https://react.dev/reference/react/useMemo

8. **useCallback:**  
   https://react.dev/reference/react/useCallback

9. **useLayoutEffect:**  
   https://react.dev/reference/react/useLayoutEffect

10. **Rules of Hooks:**  
    https://react.dev/reference/rules/rules-of-hooks

11. **Custom Hooks:**  
    https://react.dev/learn/reusing-logic-with-custom-hooks

---

# Conclusion

React Hooks functional components ko powerful banate hain. Inki madad se hum state management, side effects, shared data, DOM references aur reusable logic handle kar sakte hain.

Ek professional React Developer ke liye `useState`, `useEffect`, `useContext`, `useRef`, `useReducer`, `useMemo` aur `useCallback` ko practically samajhna bohat zaroori hai.

**Learning Tip:** Pehle basic Hooks par small projects banayein. Uske baad advanced Hooks aur Custom Hooks seekhein. Sirf syntax yaad karne ke bajaye ye samajhne ki koshish karein ke har Hook kis problem ko solve karta hai.