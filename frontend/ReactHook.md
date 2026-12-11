# React Hooks -- Complete Guide

React Hooks are special JavaScript functions that let you use React
features---such as state and lifecycle-related behavior---inside
function components.

They help you: - Manage component state. - Run side effects such as API
requests and event subscriptions. - Share data between components. -
Access DOM elements. - Reuse stateful logic. - Optimize rendering when
needed.

## Table of Contents

1.  [Common React Hooks](#common-react-hooks)
2.  [useState](#1-usestate--manage-state)
3.  [useEffect](#2-useeffect--handle-side-effects)
4.  [useContext](#3-usecontext--share-data)
5.  [useRef](#4-useref--keep-a-reference)
6.  [useReducer](#5-usereducer--manage-complex-state)
7.  [useMemo](#6-usememo--cache-a-calculation)
8.  [useCallback](#7-usecallback--cache-a-function)
9.  [useLayoutEffect](#8-uselayouteffect--measure-layout-before-paint)
10. [Custom Hooks](#9-custom-hooks--reuse-logic)
11. [Rules of Hooks](#rules-of-hooks)
12. [Interview Quick Review](#interview-quick-review)
13. [Official Documentation](#official-documentation)

## Common React Hooks

  -----------------------------------------------------------------------
  Hook                                Purpose
  ----------------------------------- -----------------------------------
  `useState`                          Stores and updates component state.

  `useEffect`                         Synchronizes a component with
                                      external systems.

  `useContext`                        Reads values from React context.

  `useRef`                            Stores a mutable value or
                                      references a DOM element.

  `useReducer`                        Manages state with a reducer
                                      function.

  `useMemo`                           Caches the result of a calculation.

  `useCallback`                       Caches a function definition.

  `useLayoutEffect`                   Runs an effect after DOM updates
                                      but before the browser paints.

  `useId`                             Generates IDs suitable for
                                      accessibility relationships.

  `useTransition`                     Marks updates as non-urgent.

  `useDeferredValue`                  Defers updating part of the UI.

  `useImperativeHandle`               Customizes the ref handle exposed
                                      by a component.

  `useSyncExternalStore`              Subscribes to an external store.

  `useInsertionEffect`                Intended mainly for CSS-in-JS
                                      library integrations.
  -----------------------------------------------------------------------

## 1. useState -- Manage State

`useState` lets a component remember information between renders. When
its setter is called, React schedules a re-render with the updated
state.

``` jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>{count}</h1>
      <button onClick={() => setCount((current) => current + 1)}>
        Increase
      </button>
    </div>
  );
}

export default Counter;
```

### Understanding the syntax

``` jsx
const [count, setCount] = useState(0);
```

-   `count`: the current state value.
-   `setCount`: the function used to request a state update.
-   `0`: the initial state value.

Use the functional updater form, such as
`setCount(current => current + 1)`, when the next value depends on the
previous value.

**Common uses:** counters, form inputs, dropdown visibility, selected
tabs, and shopping-cart data.

## 2. useEffect -- Handle Side Effects

`useEffect` synchronizes a component with an external system. Common
examples include fetching data, subscribing to events, setting timers,
and managing connections.

``` jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    let ignore = false;

    async function loadUsers() {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );
      const data = await response.json();

      if (!ignore) {
        setUsers(data);
      }
    }

    loadUsers();

    return () => {
      ignore = true;
    };
  }, []);

  return (
    <div>
      {users.map((user) => (
        <h3 key={user.id}>{user.name}</h3>
      ))}
    </div>
  );
}
```

### Dependency array

``` jsx
// Runs after every committed render.
useEffect(() => {
  console.log("Rendered");
});

// Runs after the initial mount (and may run an extra time in development Strict Mode).
useEffect(() => {
  console.log("Mounted");
}, []);

// Runs after a render where count changed.
useEffect(() => {
  console.log("Count changed:", count);
}, [count]);
```

An effect can return a cleanup function. React runs cleanup before
re-running the effect and when the component is removed. In development
Strict Mode, React may run an extra setup-and-cleanup cycle to help
reveal bugs.

**Note:** In modern React, prefer framework or library data-fetching
solutions when appropriate. Avoid using effects for values that can be
calculated during rendering.

## 3. useContext -- Share Data

`useContext` reads a value from the nearest matching context provider.
It can help avoid passing the same props through many intermediate
components.

``` jsx
import { createContext, useContext } from "react";

const UserContext = createContext(null);

function App() {
  return (
    <UserContext.Provider value="Hassan">
      <Profile />
    </UserContext.Provider>
  );
}

function Profile() {
  const user = useContext(UserContext);

  return <h1>Hello, {user}</h1>;
}

export default App;
```

**Common uses:** theme settings, authenticated-user information, locale,
and app-wide configuration.

## 4. useRef -- Keep a Reference

`useRef` returns an object whose `.current` property can hold a value
between renders. Updating `.current` does not trigger a re-render. It is
also commonly used to access DOM elements.

``` jsx
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus input</button>
    </div>
  );
}

export default App;
```

**Common uses:** focusing an input, storing timer IDs, keeping previous
values, and accessing DOM nodes.

Use state instead of a ref when changing a value should update the UI.

## 5. useReducer -- Manage Complex State

`useReducer` manages state through a reducer function. It is useful when
state transitions are related or when update logic is more complex than
a simple setter.

``` jsx
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };

    case "decrement":
      return { count: state.count - 1 };

    case "reset":
      return { count: 0 };

    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <div>
      <h1>{state.count}</h1>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "decrement" })}>-</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </div>
  );
}

export default Counter;
```

-   `reducer`: a function that receives the current state and an action,
    then returns the next state.
-   `state`: the current state.
-   `dispatch`: sends an action to the reducer.
-   `action`: describes what happened.

## 6. useMemo -- Cache a Calculation

`useMemo` caches the result of a calculation between renders. React
recalculates it when one of its dependencies changes.

``` jsx
import { useMemo, useState } from "react";

function App() {
  const [number, setNumber] = useState(1);
  const [count, setCount] = useState(0);

  const calculation = useMemo(() => {
    return number * 100;
  }, [number]);

  return (
    <div>
      <h2>{calculation}</h2>

      <button onClick={() => setNumber((value) => value + 1)}>
        Change number
      </button>

      <button onClick={() => setCount((value) => value + 1)}>
        Change count
      </button>

      <p>{count}</p>
    </div>
  );
}
```

Use `useMemo` when a calculation is meaningfully expensive or when a
stable value helps avoid unnecessary work. It is a performance
optimization, not a requirement for correct code.

## 7. useCallback -- Cache a Function

`useCallback` caches a function definition between renders until its
dependencies change. It is often useful when passing callbacks to
memoized child components or when a stable function reference is needed.

``` jsx
import { useCallback, useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Button clicked");
  }, []);

  return (
    <div>
      <h1>{count}</h1>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase
      </button>

      <button onClick={handleClick}>
        Log message
      </button>
    </div>
  );
}

export default App;
```

### useMemo vs useCallback

  -----------------------------------------------------------------------
  `useMemo`                           `useCallback`
  ----------------------------------- -----------------------------------
  Caches a calculated value.          Caches a function definition.

  Returns the memoized result.        Returns the memoized function.

  Useful for expensive calculations.  Useful when function identity
                                      matters.
  -----------------------------------------------------------------------

## 8. useLayoutEffect -- Measure Layout Before Paint

`useLayoutEffect` runs after React has updated the DOM but before the
browser repaints the screen. It is useful for layout measurements or
adjustments that must happen before the user sees the result.

``` jsx
import { useLayoutEffect, useRef, useState } from "react";

function App() {
  const boxRef = useRef(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    if (boxRef.current) {
      setHeight(boxRef.current.getBoundingClientRect().height);
    }
  }, []);

  return (
    <div>
      <div ref={boxRef}>Measure this element</div>
      <p>Height: {height}px</p>
    </div>
  );
}
```

Prefer `useEffect` for most effects. `useLayoutEffect` can block
painting, so use it only when necessary.

## 9. Custom Hooks -- Reuse Logic

A custom Hook is a JavaScript function whose name starts with `use` and
that can call other Hooks. It lets you reuse stateful logic across
components.

Example: a Hook that tracks the browser window width.

``` jsx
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

Use it inside a component:

``` jsx
import useWindowWidth from "./useWindowWidth";

function App() {
  const width = useWindowWidth();

  return <h1>Window width: {width}px</h1>;
}
```

For server-rendered applications, initialize browser-only values safely
because `window` is not available during server rendering.

## Rules of Hooks

Follow these rules:

1.  **Call Hooks at the top level.** Do not call Hooks inside loops,
    conditions, or nested functions.
2.  **Call Hooks only from React function components or custom Hooks.**
    Do not call them from ordinary JavaScript functions.
3.  **Do not call Hooks from class components.**
4.  **Keep Hook calls in the same order on every render.**

Incorrect:

``` jsx
if (isLoggedIn) {
  const [user, setUser] = useState(null);
}
```

Correct:

``` jsx
const [user, setUser] = useState(null);

if (isLoggedIn) {
  // Use the state here.
}
```

## Interview Quick Review

  -----------------------------------------------------------------------
  Interview question                  Short answer
  ----------------------------------- -----------------------------------
  What are React Hooks?               Functions that let function
                                      components use React features.

  What does `useState` do?            Adds state to a component.

  What does `useEffect` do?           Synchronizes a component with
                                      external systems.

  What does `useContext` do?          Reads a value from React context.

  What does `useRef` do?              Holds a mutable value or DOM
                                      reference without triggering a
                                      render when changed.

  What does `useReducer` do?          Manages state with a reducer and
                                      dispatched actions.

  What does `useMemo` do?             Caches a calculation result.

  What does `useCallback` do?         Caches a function definition.

  What is a custom Hook?              A reusable function that uses React
                                      Hooks and starts with `use`.

  `useEffect` vs `useLayoutEffect`?   `useEffect` is generally run after
                                      paint; `useLayoutEffect` runs
                                      before paint and can block it.
  -----------------------------------------------------------------------

## Official Documentation

-   [React -- Built-in Hooks](https://react.dev/reference/react/hooks)
-   [React -- Rules of
    Hooks](https://react.dev/reference/rules/rules-of-hooks)
-   [React -- Reusing Logic with Custom
    Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)

------------------------------------------------------------------------

**Learning tip:** Start by practicing `useState`, `useEffect`,
`useContext`, `useRef`, and `useReducer`. Then learn `useMemo`,
`useCallback`, and custom Hooks through small projects.
