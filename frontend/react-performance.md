# React Performance – Complete Guide

React Performance ka matlab hai React application ko fast, responsive aur efficient banana. Jab application mein components, states, props aur data zyada ho jata hai, to performance issues aa sakte hain.

React Performance Optimization ka main goal hai:

- Unnecessary re-renders ko prevent karna.
- Components ko efficiently render karna.
- Large lists ko optimize karna.
- JavaScript execution ko improve karna.
- Bundle size ko reduce karna.
- Images aur assets ko optimize karna.
- Application ki loading speed improve karna.
- User experience ko better banana.

---

# 1. What is React Performance?

React Performance se murad application ki overall speed aur efficiency hai.

Example:

Agar aapki application mein 100 components hain aur aap sirf ek component ka state update karte hain, to ideally sirf required components hi update hone chahiye.

Agar unnecessary components bhi repeatedly render ho rahe hain, to application slow ho sakti hai.

### Performance ke important factors

1. Rendering Performance
2. Re-rendering Optimization
3. Memoization
4. Code Splitting
5. Lazy Loading
6. Virtualization
7. Bundle Optimization
8. Image Optimization
9. State Management Optimization
10. Network Optimization

---

# 2. What is Re-rendering?

Re-rendering ka matlab hai React ka kisi component ko dobara execute karna taake updated UI calculate ki ja sake.

React component dobara render ho sakta hai jab:

- Component ka state update ho.
- Parent component re-render ho.
- Component ke props change hon.
- Context ki value change ho.
- External store ka subscribed data update ho.

### Example

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  console.log("Component Rendered");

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

Jab button click hoga, `count` update hoga aur Counter component dobara render hoga.

### Important

Re-render hona hamesha problem nahi hota.

React rendering ko efficiently handle karta hai. Humein sirf un renders ko optimize karna chahiye jo actual performance issue create kar rahe hon.

---

# 3. What Causes Unnecessary Re-renders?

Unnecessary re-render ka matlab hai kisi component ka dobara render hona jab uski UI mein koi meaningful change required na ho.

Common reasons:

- Parent component ka repeatedly render hona.
- Har render mein naye object references create hona.
- Har render mein naye function references create hona.
- Context value ka frequently change hona.
- State ko unnecessary high-level component mein rakhna.

### Example

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>{count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <Child />
    </div>
  );
}

function Child() {
  console.log("Child Rendered");

  return <h2>Hello Child</h2>;
}
```

Jab Parent ka state update hoga, Child bhi re-render hoga.

Agar Child expensive component hai, to performance issue ho sakta hai.

Is situation mein `React.memo` helpful ho sakta hai.

---

# 4. React.memo()

`React.memo()` ek higher-order component hai jo functional component ko memoize karta hai.

Ye component ko unnecessary re-renders se bachane mein help karta hai jab uske props previous render ke props ke barabar hon.

### Syntax

```jsx
const MemoizedComponent = React.memo(Component);
```

### Example

```jsx
import React, { useState } from "react";

const Child = React.memo(function Child() {
  console.log("Child Rendered");

  return <h2>Hello Child</h2>;
});

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>{count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <Child />
    </div>
  );
}

export default Parent;
```

Ab Parent re-render hone par Child ka render normally skip ho jayega, kyun ke uske props change nahi ho rahe.

### React.memo with Props

```jsx
import React from "react";

const User = React.memo(function User({ name }) {
  console.log("User Rendered");

  return <h2>{name}</h2>;
});

export default User;
```

```jsx
<User name="Hassan" />
```

Agar `name` ki value same rahe, to React.memo component ka re-render skip kar sakta hai.

### Custom Comparison Function

```jsx
const User = React.memo(
  function User({ user }) {
    return <h2>{user.name}</h2>;
  },
  (previousProps, nextProps) => {
    return previousProps.user.id === nextProps.user.id;
  }
);
```

Custom comparison function `true` return kare to React previous render reuse kar sakta hai.

### Important

React.memo default tor par props ko shallowly compare karta hai.

Objects, arrays aur functions ke references change hone par component re-render ho sakta hai.

Har component par React.memo use karna zaroori nahi.

---

# 5. useMemo()

`useMemo()` React ka Hook hai jo kisi expensive calculation ke result ko memoize karta hai.

Iska purpose har render par expensive calculation ko dobara execute hone se bachana hai.

### Syntax

```jsx
const memoizedValue = useMemo(() => {
  return expensiveCalculation();
}, [dependencies]);
```

### Example Without useMemo

```jsx
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);
  const [number, setNumber] = useState(10);

  const expensiveCalculation = () => {
    console.log("Calculating...");

    let result = 0;

    for (let i = 0; i < 100000000; i++) {
      result += i;
    }

    return result + number;
  };

  const result = expensiveCalculation();

  return (
    <div>
      <h2>{result}</h2>

      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <button onClick={() => setNumber(number + 1)}>
        Change Number
      </button>
    </div>
  );
}
```

Is example mein count update hone par bhi expensive calculation dobara execute hoti hai.

### Example With useMemo

```jsx
import { useMemo, useState } from "react";

function App() {
  const [count, setCount] = useState(0);
  const [number, setNumber] = useState(10);

  const result = useMemo(() => {
    console.log("Calculating...");

    let total = 0;

    for (let i = 0; i < 100000000; i++) {
      total += i;
    }

    return total + number;
  }, [number]);

  return (
    <div>
      <h2>{result}</h2>

      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <button onClick={() => setNumber(number + 1)}>
        Change Number
      </button>
    </div>
  );
}
```

Ab expensive calculation sirf us waqt dobara chalegi jab `number` change hoga.

### useMemo Kab Use Karein?

- Expensive calculations.
- Large arrays ki filtering.
- Large arrays ki sorting.
- Complex data transformation.
- Stable object values ki zaroorat ho aur unka reference important ho.

### Example: Filtering

```jsx
const filteredUsers = useMemo(() => {
  return users.filter((user) =>
    user.name.toLowerCase().includes(search.toLowerCase())
  );
}, [users, search]);
```

---

# 6. useCallback()

`useCallback()` ek React Hook hai jo function reference ko memoize karta hai.

Jab component re-render hota hai, normally uske andar defined functions dobara create hote hain.

`useCallback()` dependency change na hone ki surat mein previous function reference preserve kar sakta hai.

### Syntax

```jsx
const memoizedFunction = useCallback(() => {
  // Function logic
}, [dependencies]);
```

### Example Without useCallback

```jsx
import React, { useState } from "react";

const Child = React.memo(function Child({ onClick }) {
  console.log("Child Rendered");

  return <button onClick={onClick}>Click Me</button>;
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    console.log("Button Clicked");
  };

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

Yahan Parent ke har render par `handleClick` ka naya reference create hota hai.

Is wajah se React.memo ke bawajood Child re-render ho sakta hai.

### Example With useCallback

```jsx
import React, { useCallback, useState } from "react";

const Child = React.memo(function Child({ onClick }) {
  console.log("Child Rendered");

  return <button onClick={onClick}>Click Me</button>;
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Button Clicked");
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

Ab `handleClick` ka reference stable rahega jab tak uski dependencies change nahi hotin.

### useCallback Kab Use Karein?

- Function ko memoized child component mein pass karna ho.
- Function ko kisi Hook ki dependency ke tor par use karna ho.
- Function reference ki stability important ho.

---

# 7. Difference Between useMemo and useCallback

Dono Hooks memoization ke liye use hote hain, lekin inka purpose different hai.

| Feature | useMemo | useCallback |
|---|---|---|
| Purpose | Value memoize karta hai | Function memoize karta hai |
| Return | Calculated value | Function reference |
| Use Case | Expensive calculations | Stable callbacks |
| Dependencies | Yes | Yes |

### Example

```jsx
const value = useMemo(() => {
  return a + b;
}, [a, b]);
```

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

### Simple Rule

- Value ko memoize karna ho: `useMemo`
- Function ko memoize karna ho: `useCallback`

---

# 8. React Compiler

React Compiler React applications ko automatically optimize karne ke liye banaya gaya hai.

Ye code analyze karke components, values aur functions ke liye appropriate memoization optimizations generate kar sakta hai.

Iska purpose manual memoization ki zaroorat ko kam karna hai.

### Traditional Approach

```jsx
const value = useMemo(() => {
  return calculateTotal(items);
}, [items]);
```

### React Compiler

React Compiler supported configuration mein suitable code ko automatically optimize kar sakta hai.

### Important

React Compiler ko configure aur enable karna hota hai. Sirf React install karne se compiler automatically active nahi hota.

React Compiler use karne ke bawajood performance measure karna zaroori hai.

---

# 9. Code Splitting

Code Splitting ka matlab application ke JavaScript code ko multiple smaller chunks mein divide karna hai.

Agar application mein 20 pages hain, to zaroori nahi ke user ko initial loading par tamam pages ka JavaScript download karna pade.

Code splitting se required code zaroorat ke waqt load ho sakta hai.

### Benefits

- Initial bundle size kam hota hai.
- Application jaldi load ho sakti hai.
- Unused pages ka code initially download nahi hota.
- Large applications ki performance improve hoti hai.

### React.lazy()

`React.lazy()` kisi component ko dynamically import karne ke liye use hota hai.

### Example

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

Yahan Dashboard component tab load hoga jab React ko uski zaroorat hogi.

### React.lazy with Multiple Pages

```jsx
import { lazy, Suspense } from "react";

const Home = lazy(() => import("./pages/Home"));
const About = lazy(() => import("./pages/About"));
const Dashboard = lazy(() => import("./pages/Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading page...</p>}>
      <Home />
      <About />
      <Dashboard />
    </Suspense>
  );
}
```

Note: Is example mein teeno components render honge. Real routing application mein selected route ke component ko render karna chahiye.

---

# 10. Suspense

`Suspense` React ka component hai jo kisi child component ke load hone ka wait karte waqt fallback UI show karta hai.

Ye commonly lazy loading ke sath use hota hai.

### Syntax

```jsx
<Suspense fallback={<Loading />}>
  <Component />
</Suspense>
```

### Example

```jsx
import { lazy, Suspense } from "react";

const Profile = lazy(() => import("./Profile"));

function App() {
  return (
    <Suspense fallback={<div>Loading Profile...</div>}>
      <Profile />
    </Suspense>
  );
}
```

Jab tak Profile component load nahi hota, user ko Loading Profile show hoga.

### Suspense Ke Uses

- Lazy loaded components.
- Lazy loaded routes.
- Supported data fetching integrations.
- Suspense-enabled libraries.

---

# 11. Lazy Loading

Lazy Loading ka matlab kisi resource ko tab load karna jab uski actual zaroorat ho.

Example:

Agar user website ka Home page open karta hai, to Dashboard ka code initially load karna zaroori nahi.

### Component Lazy Loading

```jsx
import { lazy } from "react";

const Dashboard = lazy(() => import("./Dashboard"));
```

### Image Lazy Loading

```jsx
<img
  src="/images/product.jpg"
  alt="Product"
  loading="lazy"
/>
```

Browser image ko tab load karne ki koshish karega jab wo viewport ke qareeb aaye.

### Benefits

- Initial page loading improve hoti hai.
- Bandwidth save hoti hai.
- Unnecessary resources download nahi hote.

### Important

Above-the-fold ya hero images ko lazy load karna hamesha sahi nahi hota. In images ko jaldi load karna behtar ho sakta hai.

---

# 12. List Rendering Optimization

Jab React mein large arrays render hoti hain, to performance issue aa sakta hai.

### Example

```jsx
function Users() {
  const users = Array.from({ length: 1000 }, (_, index) => ({
    id: index + 1,
    name: `User ${index + 1}`,
  }));

  return (
    <div>
      {users.map((user) => (
        <div key={user.id}>
          {user.name}
        </div>
      ))}
    </div>
  );
}
```

Agar 10,000 ya 50,000 records hon, to sab ko ek sath DOM mein render karna expensive ho sakta hai.

Is problem ke liye Virtualization use hoti hai.

---

# 13. Virtualization / Windowing

Virtualization ek technique hai jismein large list ke tamam items ko DOM mein render nahi kiya jata.

Sirf visible items aur unke qareeb required items render hote hain.

Example:

Aapke paas 10,000 users hain.

Without virtualization:
- 10,000 items render ho sakte hain.

With virtualization:
- Sirf visible items aur overscan items render hote hain.

### Popular Libraries

- TanStack Virtual
- React Virtuoso
- react-window

### TanStack Virtual Example

Installation:

```bash
npm install @tanstack/react-virtual
```

Example:

```jsx
import { useRef } from "react";
import { useVirtualizer } from "@tanstack/react-virtual";

function UserList() {
  const parentRef = useRef(null);

  const users = Array.from({ length: 10000 }, (_, index) => ({
    id: index + 1,
    name: `User ${index + 1}`,
  }));

  const virtualizer = useVirtualizer({
    count: users.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 40,
    overscan: 5,
  });

  return (
    <div
      ref={parentRef}
      style={{
        height: "400px",
        overflow: "auto",
      }}
    >
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          position: "relative",
        }}
      >
        {virtualizer.getVirtualItems().map((virtualRow) => {
          const user = users[virtualRow.index];

          return (
            <div
              key={user.id}
              style={{
                position: "absolute",
                top: 0,
                left: 0,
                width: "100%",
                height: `${virtualRow.size}px`,
                transform: `translateY(${virtualRow.start}px)`,
              }}
            >
              {user.name}
            </div>
          );
        })}
      </div>
    </div>
  );
}

export default UserList;
```

### Virtualization Kab Use Karein?

- Large tables.
- Chat messages.
- Product listings.
- Admin dashboards.
- Large user directories.
- Infinite scrolling interfaces.

---

# 14. Debouncing

Debouncing ek technique hai jo kisi function ko tab execute karti hai jab events kuch waqt tak ruk jayein.

Example:

Search input mein user continuously type kar raha hai.

Agar har key press par API request bheji jaye, to unnecessary requests generate hongi.

Debouncing is problem ko reduce karta hai.

### Custom Debounce Hook

```jsx
import { useEffect, useState } from "react";

function useDebounce(value, delay = 500) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(timer);
    };
  }, [value, delay]);

  return debouncedValue;
}

export default useDebounce;
```

### Usage

```jsx
import { useEffect, useState } from "react";
import useDebounce from "./useDebounce";

function Search() {
  const [search, setSearch] = useState("");

  const debouncedSearch = useDebounce(search, 500);

  useEffect(() => {
    if (!debouncedSearch.trim()) return;

    console.log("API Request:", debouncedSearch);
  }, [debouncedSearch]);

  return (
    <input
      value={search}
      onChange={(event) => setSearch(event.target.value)}
      placeholder="Search users..."
    />
  );
}

export default Search;
```

Ab API request tab execute hogi jab user 500 milliseconds tak typing stop karega.

### Debouncing Uses

- Search fields.
- API requests.
- Form validation.
- Auto-save functionality.
- Window resize handlers.

---

# 15. Throttling

Throttling ek technique hai jo kisi function ki execution ko specific time interval tak limit karti hai.

Example:

Agar user continuously scroll kar raha hai, to scroll event bohat frequently trigger hota hai.

Throttling ensure karta hai ke function limited interval par execute ho.

### Example

```jsx
function throttle(callback, delay) {
  let lastCall = 0;

  return (...args) => {
    const now = Date.now();

    if (now - lastCall >= delay) {
      lastCall = now;
      callback(...args);
    }
  };
}
```

### Usage

```jsx
import { useEffect } from "react";

function ScrollComponent() {
  useEffect(() => {
    const handleScroll = throttle(() => {
      console.log("Scroll Event");
    }, 500);

    window.addEventListener("scroll", handleScroll);

    return () => {
      window.removeEventListener("scroll", handleScroll);
    };
  }, []);

  return <div style={{ height: "2000px" }}>Scroll Page</div>;
}
```

### Debouncing vs Throttling

| Feature | Debouncing | Throttling |
|---|---|---|
| Execution | Events rukne ke baad | Fixed interval par |
| Main Purpose | Repeated calls ko delay karna | Calls ki frequency limit karna |
| Example | Search input | Scroll event |
| Behavior | Last event ke baad execute | Interval ke mutabiq execute |

---

# 16. State Colocation

State Colocation ka matlab hai state ko us component ke qareeb rakhna jahan uski actual zaroorat ho.

Agar kisi state ki zaroorat sirf ek chote component ko hai, to us state ko unnecessarily parent ya global level par nahi rakhna chahiye.

### Bad Example

```jsx
function App() {
  const [isModalOpen, setIsModalOpen] = useState(false);

  return (
    <div>
      <Header />
      <MainContent />
      <Footer />
      <Modal isOpen={isModalOpen} />
    </div>
  );
}
```

Agar modal state sirf ek specific section ke liye required hai, to us state ko us section ke andar move kiya ja sakta hai.

### Better Example

```jsx
function ProductSection() {
  const [isModalOpen, setIsModalOpen] = useState(false);

  return (
    <section>
      <button onClick={() => setIsModalOpen(true)}>
        Open Modal
      </button>

      {isModalOpen && <Modal />}
    </section>
  );
}
```

### Benefits

- Unnecessary re-renders kam ho sakte hain.
- Component architecture clean hoti hai.
- State management easy hota hai.
- Components ki responsibility clear hoti hai.

---

# 17. Context API Optimization

React Context API global ya shared data ko components ke darmiyan share karne ke liye use hoti hai.

Lekin Context value change hone par us Context ko consume karne wale components re-render ho sakte hain.

### Example

```jsx
import { createContext, useState } from "react";

export const AppContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState("light");

  return (
    <AppContext.Provider
      value={{
        user,
        setUser,
        theme,
        setTheme,
      }}
    >
      {children}
    </AppContext.Provider>
  );
}
```

Agar `user` update hota hai, to Context consume karne wale components ko new Context value milti hai.

### Optimization Techniques

1. Different responsibilities ke liye separate contexts banayein.
2. Unnecessary global state avoid karein.
3. State ko local rakhein jab possible ho.
4. Context value ki identity stable rakhne ki zaroorat ho to useMemo use karein.
5. Large applications mein suitable state management solution use karein.

### Example with useMemo

```jsx
import { createContext, useMemo, useState } from "react";

export const ThemeContext = createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  const value = useMemo(() => {
    return {
      theme,
      setTheme,
    };
  }, [theme]);

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

Note: `useMemo` Context ke consumers ko automatically isolate nahi karta. Context value change hone par consumers ko update mil sakta hai.

---

# 18. useTransition()

`useTransition()` React ka Hook hai jo non-urgent state updates ko background mein process karne mein help karta hai.

React urgent updates ko priority de sakta hai, jaise input typing, jabke expensive UI updates ko lower priority mil sakti hai.

### Syntax

```jsx
const [isPending, startTransition] = useTransition();
```

### Example

```jsx
import { useState, useTransition } from "react";

function SearchApp() {
  const [search, setSearch] = useState("");
  const [filter, setFilter] = useState("");
  const [isPending, startTransition] = useTransition();

  const handleChange = (event) => {
    const value = event.target.value;

    setSearch(value);

    startTransition(() => {
      setFilter(value);
    });
  };

  return (
    <div>
      <input
        value={search}
        onChange={handleChange}
        placeholder="Search..."
      />

      {isPending && <p>Updating...</p>}

      <ExpensiveList filter={filter} />
    </div>
  );
}
```

### Benefits

- UI responsive reh sakti hai.
- Non-urgent updates lower priority par process hote hain.
- Expensive rendering ke dauran urgent interactions ko priority mil sakti hai.

### Important

`startTransition` ke andar state update non-urgent hoti hai. Controlled input ki value ko directly transition ke andar update nahi karna chahiye.

---

# 19. useDeferredValue()

`useDeferredValue()` React ka Hook hai jo kisi value ki updated copy ko defer kar sakta hai.

Ye useful hota hai jab input fast update ho raha ho lekin us input ki wajah se expensive component render hota ho.

### Syntax

```jsx
const deferredValue = useDeferredValue(value);
```

### Example

```jsx
import { useDeferredValue, useState } from "react";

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

Yahan input ki value immediately update hogi, jabke expensive list updated search value ko defer kar sakti hai.

### useTransition vs useDeferredValue

| Feature | useTransition | useDeferredValue |
|---|---|---|
| Purpose | State update ki priority manage karna | Value update ko defer karna |
| Works With | State updates | Existing value |
| Returns | isPending, startTransition | Deferred value |
| Use Case | Expensive state updates | Expensive child rendering |

---

# 20. useRef() for Performance

`useRef()` ek mutable reference provide karta hai jo renders ke darmiyan preserve rehta hai.

Ref ki `.current` value update karne se component re-render nahi hota.

### Example

```jsx
import { useRef, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  const renderCount = useRef(0);

  renderCount.current++;

  return (
    <div>
      <h2>Count: {count}</h2>
      <p>Render Count: {renderCount.current}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

### useRef Kab Use Karein?

- DOM elements access karna.
- Timer IDs store karna.
- Previous values store karna.
- Mutable values maintain karna.
- Aisi information store karna jiski update par UI re-render nahi chahiye.

### Important

`useRef` ko rendering ke dauran update karne se bachna chahiye, siwaye initialization ke. Render count measure karne ke liye development mein dedicated profiling tools zyada suitable hain.

---

# 21. Avoid Inline Objects and Functions When Needed

Har render par inline objects aur functions ke naye references create ho sakte hain.

Ye issue tab important hota hai jab aise values memoized child components ko pass ki jati hain.

### Example

```jsx
<Child style={{ color: "red" }} />
```

Har render par naya object create hoga.

### Optimized Example

```jsx
const style = useMemo(() => ({
  color: "red",
}), []);

return <Child style={style} />;
```

Isi tarah callback function ko stable rakhne ke liye useCallback use ho sakta hai.

### Important

Har inline object aur function problem nahi hota. Optimization sirf tab karein jab reference stability ka actual benefit ho.

---

# 22. Image Optimization

Images application ke total page weight ka important hissa ho sakti hain.

Large images loading speed aur user experience ko affect kar sakti hain.

### Optimization Techniques

- WebP ya AVIF format use karein.
- Image dimensions specify karein.
- Responsive images use karein.
- Below-the-fold images lazy load karein.
- Images compress karein.
- Unnecessary large images avoid karein.
- CDN use karein.

### Example

```jsx
<img
  src="/images/product.webp"
  alt="Product"
  width="400"
  height="300"
  loading="lazy"
/>
```

### Next.js Image Optimization

Next.js mein built-in Image component available hai.

```jsx
import Image from "next/image";

function Product() {
  return (
    <Image
      src="/product.jpg"
      alt="Product"
      width={400}
      height={300}
    />
  );
}
```

Next.js Image component image optimization, responsive loading aur layout stability mein help karta hai.

---

# 23. Bundle Size Optimization

Bundle size ka matlab JavaScript, CSS aur doosre resources ke total size se hai jo application ko load karne ke liye download karne padte hain.

Large bundle initial loading ko slow kar sakta hai.

### Optimization Techniques

1. Code splitting.
2. Tree shaking.
3. Unused dependencies remove karna.
4. Lightweight libraries use karna.
5. Dynamic imports.
6. Production build generate karna.
7. Bundle analyzer use karna.

### Dynamic Import Example

```jsx
async function loadChart() {
  const chartModule = await import("./chart");

  chartModule.renderChart();
}
```

Chart ka code tab load hoga jab `loadChart()` execute hoga.

### Tree Shaking

Tree shaking build process mein unused code ko remove karne ki technique hai.

Example:

```jsx
import { debounce } from "lodash-es";
```

ES modules aur suitable bundler configuration unused exports ko eliminate karne mein help karte hain.

---

# 24. Avoid Expensive Calculations During Rendering

React component ke render function ke andar expensive calculations repeatedly execute ho sakti hain.

### Example

```jsx
function Dashboard({ orders }) {
  const total = orders.reduce((sum, order) => {
    return sum + order.price;
  }, 0);

  return <h2>Total: {total}</h2>;
}
```

Agar orders bohat zyada hain aur component frequently render hota hai, to calculation expensive ho sakti hai.

### Optimized Example

```jsx
import { useMemo } from "react";

function Dashboard({ orders }) {
  const total = useMemo(() => {
    return orders.reduce((sum, order) => {
      return sum + order.price;
    }, 0);
  }, [orders]);

  return <h2>Total: {total}</h2>;
}
```

Ab calculation `orders` change hone par dobara execute hogi.

---

# 25. Avoid Unnecessary State Updates

State update React ko re-render schedule karne ka sabab ban sakti hai.

Is liye state sirf tab update karein jab actual value change ho.

### Example

```jsx
setCount(count + 1);
```

Agar state ki value change nahi ho rahi, to unnecessary updates avoid karein.

React same state value ke liye render work ko skip kar sakta hai, lekin is behavior ko unnecessary updates ka replacement nahi samajhna chahiye.

### Functional State Update

```jsx
setCount((previousCount) => previousCount + 1);
```

Functional update previous state ki latest value use karti hai.

Ye multiple queued updates mein useful hoti hai.

---

# 26. React DevTools Profiler

React DevTools Profiler ek tool hai jo React application ki rendering performance analyze karne mein help karta hai.

Is se aap identify kar sakte hain:

- Kaunsa component render hua.
- Component kitni dafa render hua.
- Rendering mein kitna time laga.
- Kis update ki wajah se component render hua.
- Kaun se components optimization require karte hain.

### Installation

Chrome Web Store se React Developer Tools install karein.

### Profiler Use Karne Ka Tarika

1. Browser mein React application open karein.
2. Developer Tools open karein.
3. Profiler tab select karein.
4. Start Recording par click karein.
5. Application mein interactions perform karein.
6. Recording stop karein.
7. Components ki rendering information analyze karein.

### Important

Development aur production performance mein difference ho sakta hai. React Strict Mode development mein extra renders ya effect checks kar sakta hai.

---

# 27. React Strict Mode

`StrictMode` React ka development-only tool hai jo potential problems identify karne mein help karta hai.

### Example

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

Strict Mode development mein kuch functions aur lifecycle-related logic ko extra checks ke liye dobara execute kar sakta hai.

### Benefits

- Impure rendering identify karna.
- Missing Effect cleanup detect karna.
- Deprecated APIs identify karna.
- React best practices follow karne mein help.

### Important

Strict Mode production build mein extra development checks perform nahi karta.

---

# 28. Avoid Memory Leaks

Memory leak tab hota hai jab application unnecessary memory hold karti rehti hai aur required resources properly release nahi hote.

React application mein common causes:

- Event listeners remove na karna.
- Timers clear na karna.
- Subscriptions cleanup na karna.
- Unnecessary references maintain karna.
- Network requests ko properly handle na karna.

### Example

```jsx
import { useEffect } from "react";

function WindowWidth() {
  useEffect(() => {
    const handleResize = () => {
      console.log(window.innerWidth);
    };

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return <h2>Resize Window</h2>;
}
```

Cleanup function component unmount hone par event listener remove karega.

### Timer Cleanup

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

### Fetch Cleanup

```jsx
useEffect(() => {
  const controller = new AbortController();

  async function fetchUsers() {
    try {
      const response = await fetch("/api/users", {
        signal: controller.signal,
      });

      const data = await response.json();

      console.log(data);
    } catch (error) {
      if (error.name !== "AbortError") {
        console.error(error);
      }
    }
  }

  fetchUsers();

  return () => {
    controller.abort();
  };
}, []);
```

---

# 29. API Request Optimization

React application mein unnecessary API requests performance aur server load dono ko affect kar sakti hain.

### Optimization Techniques

- Debouncing.
- Request caching.
- Pagination.
- Infinite scrolling.
- Request cancellation.
- Avoid duplicate requests.
- Data fetching libraries use karna.

### Pagination Example

```jsx
function Users() {
  const [page, setPage] = useState(1);
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch(`/api/users?page=${page}&limit=10`)
      .then((response) => response.json())
      .then((data) => setUsers(data));
  }, [page]);

  return (
    <div>
      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}

      <button
        onClick={() => setPage((previous) => previous + 1)}
      >
        Next Page
      </button>
    </div>
  );
}
```

Is example mein server se ek waqt mein limited records fetch hote hain.

### Popular Data Fetching Libraries

- TanStack Query
- SWR
- RTK Query

Ye caching, background refetching aur server-state management mein help karti hain.

---

# 30. CSS Performance Optimization

CSS bhi application ki rendering performance ko affect kar sakti hai.

### Best Practices

- Unnecessary complex selectors avoid karein.
- Large CSS files ko split karein.
- Unused CSS remove karein.
- Animations ko carefully use karein.
- Layout thrashing avoid karein.
- Animations ke liye transform aur opacity prefer karein.

### Example

Better animation:

```css
.card {
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
}
```

Animations mein `transform` aur `opacity` aksar layout-changing properties ke muqable mein zyada efficient hoti hain.

---

# 31. React Performance Best Practices

Production-level React application mein ye practices follow karni chahiye:

1. Components ko small aur reusable rakhein.
2. State ko appropriate component mein rakhein.
3. Unnecessary re-renders identify karein.
4. React.memo sirf zaroorat par use karein.
5. Expensive calculations ke liye useMemo consider karein.
6. Stable callbacks ki zaroorat par useCallback use karein.
7. Large lists ko virtualize karein.
8. Routes aur heavy components ko lazy load karein.
9. Images optimize karein.
10. API requests ko cache aur paginate karein.
11. Event listeners aur timers cleanup karein.
12. Production build test karein.
13. Bundle analyzer use karein.
14. React DevTools Profiler se rendering inspect karein.
15. Performance ko measure karne ke baad optimize karein.

---

# 32. Complete Performance Optimization Example

Is example mein React.memo, useMemo aur useCallback ko combine kiya gaya hai.

```jsx
import React, {
  memo,
  useCallback,
  useMemo,
  useState,
} from "react";

const UserList = memo(function UserList({ users, onSelect }) {
  console.log("UserList Rendered");

  return (
    <div>
      {users.map((user) => (
        <button
          key={user.id}
          onClick={() => onSelect(user)}
        >
          {user.name}
        </button>
      ))}
    </div>
  );
});

function App() {
  const [count, setCount] = useState(0);
  const [search, setSearch] = useState("");

  const users = [
    { id: 1, name: "Hassan" },
    { id: 2, name: "Ali" },
    { id: 3, name: "Ahmed" },
    { id: 4, name: "Usman" },
  ];

  const filteredUsers = useMemo(() => {
    return users.filter((user) =>
      user.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [search]);

  const handleSelect = useCallback((user) => {
    console.log("Selected User:", user);
  }, []);

  return (
    <div>
      <h1>React Performance</h1>

      <h2>Count: {count}</h2>

      <button onClick={() => setCount((prev) => prev + 1)}>
        Increment
      </button>

      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
        placeholder="Search users..."
      />

      <UserList
        users={filteredUsers}
        onSelect={handleSelect}
      />
    </div>
  );
}

export default App;
```

### Is Example Mein Kya Ho Raha Hai?

- `React.memo` UserList ko unnecessary re-renders se bachane mein help karta hai.
- `useMemo` filtered users ki calculation memoize karta hai.
- `useCallback` handleSelect function ka reference stable rakhta hai.
- Functional state update count ko safely update karti hai.

### Important Optimization Note

Is example mein `users` array App ke har render par dobara create hoti hai. Real application mein users API ya stable data source se aa sakte hain. Agar array ka reference stable na ho, to `UserList` re-render ho sakta hai.

---

# 33. React Performance Interview Questions

### Q1. What is React Performance Optimization?

React application ki rendering, loading aur execution speed improve karne ki techniques ko React Performance Optimization kehte hain.

### Q2. What is React.memo?

React.memo functional component ko memoize karta hai aur props same rehne par unnecessary re-render skip kar sakta hai.

### Q3. What is useMemo?

useMemo expensive calculations ke results ko memoize karta hai.

### Q4. What is useCallback?

useCallback function reference ko memoize karta hai.

### Q5. Difference between useMemo and useCallback?

useMemo value return karta hai, jabke useCallback function reference return karta hai.

### Q6. What is Code Splitting?

Application ke JavaScript code ko smaller chunks mein divide karna Code Splitting kehlata hai.

### Q7. What is Lazy Loading?

Resources ko tab load karna jab unki zaroorat ho Lazy Loading kehlata hai.

### Q8. What is Virtualization?

Large lists mein sirf visible items render karne ki technique Virtualization kehlati hai.

### Q9. What is Debouncing?

Events rukne ke baad function execute karne ki technique Debouncing kehlati hai.

### Q10. What is Throttling?

Function ki execution ko specific time interval tak limit karna Throttling kehlata hai.

### Q11. What is useTransition?

useTransition non-urgent state updates ko lower priority par process karne mein help karta hai.

### Q12. What is useDeferredValue?

useDeferredValue kisi value ki updated copy ko defer karne mein help karta hai.

### Q13. What is React Profiler?

React Profiler components ki rendering performance measure aur analyze karne ka tool hai.

### Q14. What causes unnecessary re-renders?

State updates, parent re-renders, changed props aur Context updates component re-renders ka sabab ban sakte hain.

### Q15. How can you optimize a large list?

Pagination, infinite scrolling aur virtualization use karke large lists optimize ki ja sakti hain.

### Q16. Does every re-render affect performance?

Nahi. React rendering ko efficiently handle karta hai. Har re-render problem nahi hota.

### Q17. What is Tree Shaking?

Build process mein unused JavaScript code remove karne ki technique Tree Shaking kehlati hai.

### Q18. What is State Colocation?

State ko us component ke qareeb rakhna jahan uski zaroorat ho State Colocation kehlata hai.

### Q19. What is Bundle Size?

Application ke downloadable JavaScript aur related assets ke total size ko bundle size kaha jata hai.

### Q20. Why should we measure performance before optimization?

Taake actual bottlenecks identify hon aur unnecessary optimization se bacha ja sake.

---

# 34. Practical Projects for React Performance

Apni React Performance knowledge improve karne ke liye ye projects banayein:

### Project 1: Large User List

- 10,000 users render karein.
- Search functionality add karein.
- Debouncing implement karein.
- TanStack Virtual use karein.

### Project 2: Optimized Dashboard

- Multiple dashboard widgets banayein.
- Expensive calculations optimize karein.
- React.memo implement karein.
- useMemo aur useCallback use karein.
- React Profiler se performance analyze karein.

### Project 3: E-commerce Product Listing

- Product filtering.
- Sorting.
- Pagination.
- Lazy loaded images.
- Product details ki lazy loading.
- API caching.

### Project 4: Search Application

- Search input.
- Debouncing.
- API integration.
- Loading states.
- Request cancellation.
- Result caching.

### Project 5: Performance Comparison App

Ek application banayein jismein:

- Without memoization.
- With React.memo.
- With useMemo.
- With useCallback.

Har approach ki rendering performance compare karein.

---

# 35. Final Checklist

React application optimize karte waqt ye checklist follow karein:

- [ ] Unnecessary re-renders identify kiye.
- [ ] React.memo ko appropriate jagah use kiya.
- [ ] Expensive calculations optimize ki.
- [ ] Stable callbacks ki zaroorat par useCallback use kiya.
- [ ] Large lists virtualize ki.
- [ ] Code splitting implement ki.
- [ ] Lazy loading implement ki.
- [ ] Images optimize ki.
- [ ] API requests optimize ki.
- [ ] Debouncing aur throttling implement ki.
- [ ] State colocation follow ki.
- [ ] Context updates optimize kiye.
- [ ] Event listeners aur timers cleanup kiye.
- [ ] Bundle size analyze kiya.
- [ ] React Profiler se performance measure ki.
- [ ] Production build test ki.

---

# 36. Official Documentation & Learning Resources

React Performance seekhne ke liye official documentation:

1. React Performance:
   https://react.dev/learn/render-and-commit

2. React.memo:
   https://react.dev/reference/react/memo

3. useMemo:
   https://react.dev/reference/react/useMemo

4. useCallback:
   https://react.dev/reference/react/useCallback

5. useTransition:
   https://react.dev/reference/react/useTransition

6. useDeferredValue:
   https://react.dev/reference/react/useDeferredValue

7. React.lazy:
   https://react.dev/reference/react/lazy

8. Suspense:
   https://react.dev/reference/react/Suspense

9. React Profiler:
   https://react.dev/reference/react/Profiler

10. React Compiler:
    https://react.dev/learn/react-compiler

11. React Developer Tools:
    https://react.dev/learn/react-developer-tools

12. TanStack Virtual:
    https://tanstack.com/virtual/latest

---

# Conclusion

React Performance Optimization ka main purpose application ko fast, responsive aur efficient banana hai.

Professional React Developer ke liye sirf components banana kaafi nahi, balkay application ki rendering, state management, bundle size, API requests aur loading performance ko samajhna bhi zaroori hai.

**Golden Rule:** Har component ko blindly memoize mat karein. Pehle React DevTools Profiler se performance issue identify karein, phir uske according optimization implement karein.