# React Routing – Complete Guide

## 1. React Routing Kya Hai?

React Routing ka matlab hai React application mein different URLs ke according different pages ya components display karna.

Normally website mein multiple pages hote hain:

- Home
- About
- Contact
- Services
- Products
- Login
- Register
- Dashboard

React Routing ki madad se hum ek hi React application ke andar multiple pages manage kar sakte hain.

### Example

Suppose aapki website ka domain hai:

```text
https://example.com
```

Aapke different routes:

```text
https://example.com/
https://example.com/about
https://example.com/contact
https://example.com/services
https://example.com/login
```

Har URL par different component display hoga.

| URL | Component |
|---|---|
| `/` | Home |
| `/about` | About |
| `/contact` | Contact |
| `/services` | Services |
| `/login` | Login |

---

# 2. Routing Ki Zaroorat Kyun Hoti Hai?

React applications mein routing ke multiple benefits hain.

### 1. Multiple Pages

Ek hi application mein multiple pages manage kar sakte hain.

### 2. URL Management

Har page ka apna unique URL hota hai.

### 3. Navigation

User ek page se doosre page par easily navigate kar sakta hai.

### 4. Single Page Application

React application mein page reload kiye baghair content change kar sakte hain.

### 5. Browser History

Back aur Forward buttons properly work karte hain.

### 6. Dynamic Routes

URL ke through dynamic data receive kar sakte hain.

Example:

```text
/products/101
/products/102
/products/103
```

Har URL different product display kar sakta hai.

---

# 3. SPA Kya Hai?

SPA ka full form hai:

**Single Page Application**

SPA aisi web application hoti hai jo normally ek HTML document load karti hai aur JavaScript ke through different views display karti hai.

React applications commonly SPA architecture follow karti hain.

### Traditional Website vs SPA

**Traditional Website:**

```text
Home Page
   |
   | New Request
   |
About Page
   |
   | New Request
   |
Contact Page
```

Traditional navigation mein browser aksar new HTML document request karta hai.

**React SPA:**

```text
React Application
       |
       | Client-side Navigation
       |
   React Router
       |
   ├── Home
   ├── About
   ├── Contact
   └── Dashboard
```

React Router client-side navigation manage karta hai.

**Important:** SPA mein har navigation par full page reload zaroori nahi hota. Lekin initial page load aur browser refresh par server configuration important hoti hai.

---

# 4. React Router Kya Hai?

React Router React applications ke liye routing library hai.

Is ki madad se hum:

- Routes define kar sakte hain.
- Pages navigate kar sakte hain.
- Dynamic URLs create kar sakte hain.
- Nested routes implement kar sakte hain.
- Protected routes manage kar sakte hain.
- URL parameters read kar sakte hain.
- Query parameters handle kar sakte hain.
- Not Found pages create kar sakte hain.

Official website:

https://reactrouter.com/

---

# 5. React Router Installation

React Router use karne ke liye package install karein.

```bash
npm install react-router
```

Agar aap Vite React project use kar rahe hain:

```bash
npm create vite@latest my-react-app -- --template react

cd my-react-app

npm install

npm install react-router
```

Development server start karein:

```bash
npm run dev
```

---

# 6. Basic React Router Setup

React Router mein routing setup karne ke liye `BrowserRouter`, `Routes` aur `Route` use kar sakte hain.

### Folder Structure

```text
src/
│
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   └── Contact.jsx
│
├── App.jsx
└── main.jsx
```

### Home.jsx

```jsx
function Home() {
  return <h1>Home Page</h1>;
}

export default Home;
```

### About.jsx

```jsx
function About() {
  return <h1>About Page</h1>;
}

export default About;
```

### Contact.jsx

```jsx
function Contact() {
  return <h1>Contact Page</h1>;
}

export default Contact;
```

### App.jsx

```jsx
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

import Home from "./pages/Home";
import About from "./pages/About";
import Contact from "./pages/Contact";

function App() {
  return (
    <BrowserRouter>
      <Routes>

        <Route path="/" element={<Home />} />

        <Route path="/about" element={<About />} />

        <Route path="/contact" element={<Contact />} />

      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

### Is Code Mein Kya Ho Raha Hai?

1. `BrowserRouter` application ko routing functionality provide karta hai.
2. `Routes` tamam route definitions ko group karta hai.
3. `Route` ek specific URL ko component ke saath connect karta hai.
4. `path` URL define karta hai.
5. `element` decide karta hai ke us URL par konsa component display hoga.

**Note:** `BrowserRouter` ko application ke top level par ek baar configure karna chahiye. Agar aap `main.jsx` mein configure karte hain to `App.jsx` mein dobara wrap na karein.

---

# 7. BrowserRouter Kya Hai?

`BrowserRouter` React Router ka component hai jo browser History API ke through client-side routing manage karta hai.

Example:

```jsx
import { BrowserRouter } from "react-router";

function App() {
  return (
    <BrowserRouter>
      <h1>My Application</h1>
    </BrowserRouter>
  );
}

export default App;
```

### BrowserRouter Ke Benefits

- Browser URL manage karta hai.
- Back aur Forward navigation support karta hai.
- Client-side routing provide karta hai.
- Page reload ke baghair navigation possible banata hai.

---

# 8. Routes Kya Hain?

`Routes` component multiple route definitions ko manage karta hai.

Example:

```jsx
import {
  Routes,
  Route
} from "react-router";

function App() {
  return (
    <Routes>
      <Route path="/" element={<h1>Home</h1>} />

      <Route path="/about" element={<h1>About</h1>} />

      <Route path="/contact" element={<h1>Contact</h1>} />
    </Routes>
  );
}
```

React Router current URL ke according matching route render karta hai.

---

# 9. Route Kya Hai?

`Route` component URL aur React component ke darmiyan mapping create karta hai.

Example:

```jsx
<Route
  path="/profile"
  element={<Profile />}
/>
```

Is ka matlab:

Jab user `/profile` URL visit karega to `Profile` component render hoga.

### Important Route Properties

| Property | Purpose |
|---|---|
| `path` | URL define karta hai |
| `element` | Render hone wala React element |
| `index` | Parent route ka default child route |
| `children` | Nested routes define karne ke liye |
| `loader` | Route load hone se pehle data fetch karne ke liye |
| `action` | Route-related data mutations handle karne ke liye |
| `errorElement` | Route errors ke liye fallback UI |

---

# 10. Link Component

React Router mein `Link` component navigation ke liye use hota hai.

Example:

```jsx
import { Link } from "react-router";

function Navbar() {
  return (
    <nav>
      <Link to="/">Home</Link>

      <Link to="/about">About</Link>

      <Link to="/contact">Contact</Link>
    </nav>
  );
}

export default Navbar;
```

### Link Ka Purpose

- Page navigation.
- Browser history maintain karna.
- Full page reload avoid karna.
- SPA navigation provide karna.

### HTML Anchor vs React Router Link

HTML Anchor:

```jsx
<a href="/about">About</a>
```

React Router Link:

```jsx
<Link to="/about">About</Link>
```

Normal anchor navigation browser ko new document request karne par majboor kar sakti hai.

`Link` React Router ke through client-side navigation perform karta hai.

**Best Practice:** Internal application navigation ke liye `Link` use karein. External websites ke liye normal `<a>` tag use karein.

---

# 11. NavLink Component

`NavLink` navigation links ke liye use hota hai aur active route identify kar sakta hai.

Example:

```jsx
import { NavLink } from "react-router";

function Navbar() {
  return (
    <nav>
      <NavLink to="/">
        Home
      </NavLink>

      <NavLink to="/about">
        About
      </NavLink>

      <NavLink to="/contact">
        Contact
      </NavLink>
    </nav>
  );
}

export default Navbar;
```

### Active Class Example

```jsx
<NavLink
  to="/about"
  className={({ isActive }) =>
    isActive ? "active" : ""
  }
>
  About
</NavLink>
```

CSS:

```css
.active {
  color: blue;
  font-weight: bold;
}
```

### NavLink vs Link

| Link | NavLink |
|---|---|
| Navigation ke liye | Navigation + active state |
| Active state automatically provide nahi karta | Active state provide karta hai |
| Normal links | Navbar aur menus ke liye useful |

---

# 12. useNavigate Hook

`useNavigate()` programmatically navigation perform karne ke liye use hota hai.

Example:

```jsx
import { useNavigate } from "react-router";

function Login() {
  const navigate = useNavigate();

  function handleLogin() {
    // Login logic

    navigate("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Login
    </button>
  );
}

export default Login;
```

Jab user login button click karega, application dashboard par navigate karegi.

### Back Navigation

```jsx
navigate(-1);
```

Previous page par navigate karega.

### Forward Navigation

```jsx
navigate(1);
```

Next history entry par navigate karega, agar available ho.

### Replace Navigation

```jsx
navigate("/dashboard", {
  replace: true
});
```

Current history entry ko replace kar deta hai.

### useNavigate Kahan Use Hota Hai?

- Login ke baad redirect.
- Form submit ke baad navigation.
- Logout ke baad login page.
- Checkout complete hone ke baad success page.
- Conditional navigation.

---

# 13. useParams Hook

`useParams()` dynamic URL parameters read karne ke liye use hota hai.

Example Route:

```jsx
<Route
  path="/users/:id"
  element={<UserProfile />}
/>
```

User URLs:

```text
/users/101
/users/102
/users/103
```

Component:

```jsx
import { useParams } from "react-router";

function UserProfile() {
  const { id } = useParams();

  return (
    <h1>User ID: {id}</h1>
  );
}

export default UserProfile;
```

Agar URL hai:

```text
/users/101
```

Output:

```text
User ID: 101
```

### Multiple Parameters

Route:

```jsx
<Route
  path="/users/:userId/posts/:postId"
  element={<Post />}
/>
```

Component:

```jsx
import { useParams } from "react-router";

function Post() {
  const { userId, postId } = useParams();

  return (
    <div>
      <h2>User ID: {userId}</h2>
      <h2>Post ID: {postId}</h2>
    </div>
  );
}
```

---

# 14. Dynamic Routing

Dynamic Routing ka matlab hai URL ke andar dynamic values use karna.

Example:

```text
/products/1
/products/2
/products/3
```

Route:

```jsx
<Route
  path="/products/:productId"
  element={<ProductDetails />}
/>
```

Component:

```jsx
import { useParams } from "react-router";

function ProductDetails() {
  const { productId } = useParams();

  return (
    <h1>Product ID: {productId}</h1>
  );
}
```

### Real-World Usage

- Product Details.
- User Profile.
- Blog Details.
- Order Details.
- Job Details.
- Course Details.

---

# 15. useSearchParams Hook

`useSearchParams()` URL query parameters read aur update karne ke liye use hota hai.

Example URL:

```text
/products?category=mobile&page=2
```

Component:

```jsx
import { useSearchParams } from "react-router";

function Products() {
  const [searchParams, setSearchParams] = useSearchParams();

  const category = searchParams.get("category");
  const page = searchParams.get("page");

  return (
    <div>
      <h2>Category: {category}</h2>
      <h2>Page: {page}</h2>

      <button
        onClick={() => {
          setSearchParams({
            category: "laptop",
            page: "1"
          });
        }}
      >
        Change Filters
      </button>
    </div>
  );
}
```

### Query Parameters Kahan Use Hote Hain?

- Search filters.
- Pagination.
- Sorting.
- Category filters.
- Search queries.
- Date filters.

### URL Parameters vs Query Parameters

| URL Parameters | Query Parameters |
|---|---|
| `/products/101` | `/products?category=mobile` |
| `useParams()` | `useSearchParams()` |
| Resource identify karte hain | Filtering aur optional settings ke liye useful |
| Usually route path ka part | `?` ke baad aate hain |

---

# 16. Nested Routing

Nested Routing ka matlab hai ek route ke andar doosre routes define karna.

Example:

```text
/dashboard
/dashboard/profile
/dashboard/settings
/dashboard/orders
```

### Folder Structure

```text
pages/
├── Dashboard/
│   ├── Dashboard.jsx
│   ├── Profile.jsx
│   ├── Settings.jsx
│   └── Orders.jsx
```

### App.jsx

```jsx
import {
  Routes,
  Route
} from "react-router";

import Dashboard from "./pages/Dashboard/Dashboard";
import Profile from "./pages/Dashboard/Profile";
import Settings from "./pages/Dashboard/Settings";
import Orders from "./pages/Dashboard/Orders";

function App() {
  return (
    <Routes>
      <Route path="/dashboard" element={<Dashboard />}>
        <Route path="profile" element={<Profile />} />

        <Route path="settings" element={<Settings />} />

        <Route path="orders" element={<Orders />} />
      </Route>
    </Routes>
  );
}

export default App;
```

### Dashboard.jsx

Nested child routes render karne ke liye `Outlet` use hota hai.

```jsx
import { Outlet, Link } from "react-router";

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>

      <nav>
        <Link to="profile">Profile</Link>

        <Link to="settings">Settings</Link>

        <Link to="orders">Orders</Link>
      </nav>

      <Outlet />
    </div>
  );
}

export default Dashboard;
```

### Outlet Kya Hai?

`Outlet` ek placeholder hai jahan matching nested child route render hota hai.

Example:

```text
/dashboard/profile
```

Is URL par:

- Dashboard component render hoga.
- Profile component `Outlet` ke andar render hoga.

---

# 17. Index Routes

Index Route parent route ka default child route hota hai.

Example:

```jsx
<Route path="/dashboard" element={<Dashboard />}>
  <Route index element={<DashboardHome />} />

  <Route path="profile" element={<Profile />} />

  <Route path="settings" element={<Settings />} />
</Route>
```

Jab user visit kare:

```text
/dashboard
```

To `DashboardHome` component `Outlet` mein render hoga.

Index Route mein separate `path` define nahi hota.

---

# 18. Layout Routes

Layout Route ka use common layout share karne ke liye hota hai.

Example:

Aapki application mein:

- Header
- Sidebar
- Footer

Ye har dashboard page par same hain.

To common layout create kar sakte hain.

### DashboardLayout.jsx

```jsx
import { Outlet } from "react-router";

function DashboardLayout() {
  return (
    <div>
      <header>
        <h1>Dashboard Header</h1>
      </header>

      <div className="dashboard-layout">
        <aside>
          Sidebar
        </aside>

        <main>
          <Outlet />
        </main>
      </div>

      <footer>
        Dashboard Footer
      </footer>
    </div>
  );
}

export default DashboardLayout;
```

### App.jsx

```jsx
<Route element={<DashboardLayout />}>
  <Route
    path="/dashboard"
    element={<Dashboard />}
  />

  <Route
    path="/dashboard/profile"
    element={<Profile />}
  />

  <Route
    path="/dashboard/settings"
    element={<Settings />}
  />
</Route>
```

Yahan sab routes same layout use kar rahe hain.

---

# 19. Protected Routes

Protected Routes un pages ke liye use hote hain jinhein access karne ke liye authentication required hoti hai.

Example:

- Dashboard
- Profile
- Admin Panel
- Orders
- Account Settings

### ProtectedRoute.jsx

```jsx
import { Navigate, Outlet } from "react-router";

function ProtectedRoute() {
  const isAuthenticated = Boolean(
    localStorage.getItem("token")
  );

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
}

export default ProtectedRoute;
```

### App.jsx

```jsx
<Route element={<ProtectedRoute />}>
  <Route
    path="/dashboard"
    element={<Dashboard />}
  />

  <Route
    path="/profile"
    element={<Profile />}
  />
</Route>
```

Ab unauthenticated user protected pages access karne ki koshish karega to login page par redirect hoga.

**Security Note:** Frontend protected routes sirf UI-level access control hain. Real security ke liye backend API par bhi authentication aur authorization verify karna zaroori hai. LocalStorage mein token ki presence alone authentication prove nahi karti.

---

# 20. Role-Based Routing

Role-Based Routing mein user ke role ke according pages ka access control hota hai.

Example roles:

- Admin
- Manager
- Customer
- Employee

### RoleProtectedRoute.jsx

```jsx
import { Navigate, Outlet } from "react-router";

function RoleProtectedRoute({ allowedRoles }) {
  const user = JSON.parse(
    localStorage.getItem("user") || "null"
  );

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  if (!allowedRoles.includes(user.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <Outlet />;
}

export default RoleProtectedRoute;
```

### App.jsx

```jsx
<Route
  element={
    <RoleProtectedRoute allowedRoles={["admin"]} />
  }
>
  <Route
    path="/admin"
    element={<AdminDashboard />}
  />
</Route>
```

Yahan sirf admin role wale user ko Admin Dashboard display hoga.

Backend par bhi role permissions verify karna zaroori hai.

---

# 21. Navigate Component

`Navigate` component programmatically redirect karne ke liye use hota hai.

Example:

```jsx
import { Navigate } from "react-router";

function HomeRedirect() {
  return <Navigate to="/dashboard" replace />;
}
```

### useNavigate vs Navigate

| useNavigate | Navigate |
|---|---|
| Hook hai | React component hai |
| Functions aur event handlers mein useful | Render ke through redirect |
| `navigate("/login")` | `<Navigate to="/login" />` |

---

# 22. Not Found Page – 404

Jab user invalid URL visit kare to 404 Not Found page display karna chahiye.

Example:

### NotFound.jsx

```jsx
function NotFound() {
  return (
    <div>
      <h1>404</h1>
      <p>Page Not Found</p>
    </div>
  );
}

export default NotFound;
```

### App.jsx

```jsx
<Routes>
  <Route path="/" element={<Home />} />

  <Route path="/about" element={<About />} />

  <Route path="*" element={<NotFound />} />
</Routes>
```

`*` wildcard route hai jo unmatched URLs ke liye use hota hai.

---

# 23. Redirects

Redirect ka matlab user ko ek URL se doosre URL par bhejna.

Example:

```jsx
import { Navigate } from "react-router";

<Route
  path="/old-dashboard"
  element={<Navigate to="/dashboard" replace />}
/>
```

Ab `/old-dashboard` visit karne par user `/dashboard` par redirect hoga.

Redirects old URLs ko new URLs par forward karne ke liye useful hain.

---

# 24. useLocation Hook

`useLocation()` current URL ki information provide karta hai.

Example:

```jsx
import { useLocation } from "react-router";

function CurrentPage() {
  const location = useLocation();

  return (
    <div>
      <p>Path: {location.pathname}</p>

      <p>Search: {location.search}</p>

      <p>Hash: {location.hash}</p>
    </div>
  );
}
```

### Location Object Properties

| Property | Purpose |
|---|---|
| `pathname` | Current URL path |
| `search` | Query string |
| `hash` | URL hash |
| `state` | Navigation ke through pass ki gayi state |
| `key` | Location identify karne ke liye key |

---

# 25. Navigation State

Navigation ke saath temporary data pass karne ke liye location state use kar sakte hain.

Example:

```jsx
import { useNavigate } from "react-router";

function Products() {
  const navigate = useNavigate();

  function openProduct() {
    navigate("/product/101", {
      state: {
        from: "products"
      }
    });
  }

  return (
    <button onClick={openProduct}>
      View Product
    </button>
  );
}
```

Receive karne ke liye:

```jsx
import { useLocation } from "react-router";

function ProductDetails() {
  const location = useLocation();

  return (
    <h1>
      Came From: {location.state?.from}
    </h1>
  );
}
```

**Important:** Location state shareable URL ka replacement nahi hai. Direct URL open ya page reload par is data ki availability guaranteed nahi hoti.

---

# 26. Lazy Loading with React Router

Lazy Loading ka matlab components ko zaroorat par load karna hai.

React Router ke saath React ka `lazy()` aur `Suspense` use kar sakte hain.

Example:

```jsx
import {
  lazy,
  Suspense
} from "react";

import {
  Routes,
  Route
} from "react-router";

const Home = lazy(() => import("./pages/Home"));

const Dashboard = lazy(
  () => import("./pages/Dashboard")
);

function App() {
  return (
    <Suspense fallback={<h2>Loading...</h2>}>
      <Routes>
        <Route path="/" element={<Home />} />

        <Route
          path="/dashboard"
          element={<Dashboard />}
        />
      </Routes>
    </Suspense>
  );
}

export default App;
```

### Benefits

- Initial bundle size reduce ho sakta hai.
- Large applications mein loading improve ho sakti hai.
- Route-based code splitting possible hoti hai.

---

# 27. Loaders – Data Loading

React Router Data Mode mein `loader` route render hone se pehle data load karne ke liye use hota hai.

Example:

```jsx
import {
  createBrowserRouter,
  RouterProvider,
  useLoaderData
} from "react-router";

async function usersLoader() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  if (!response.ok) {
    throw new Response("Failed to load users", {
      status: response.status
    });
  }

  return response.json();
}

function Users() {
  const users = useLoaderData();

  return (
    <div>
      <h1>Users</h1>

      {users.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

const router = createBrowserRouter([
  {
    path: "/users",
    element: <Users />,
    loader: usersLoader
  }
]);

function App() {
  return <RouterProvider router={router} />;
}

export default App;
```

### Loader Ke Benefits

- Route-based data loading.
- Data aur route configuration ko organize karna.
- Navigation ke saath data fetch karna.
- Loading aur error handling ko manage karna.

---

# 28. Actions – Form Submission

React Router Data Mode mein `action` form submissions aur data mutations handle karne ke liye use hota hai.

Example:

```jsx
import {
  createBrowserRouter,
  RouterProvider,
  Form,
  useActionData
} from "react-router";

async function contactAction({ request }) {
  const formData = await request.formData();

  const name = formData.get("name");

  return {
    message: `${name}, your form was submitted!`
  };
}

function Contact() {
  const result = useActionData();

  return (
    <div>
      <Form method="post">
        <input
          name="name"
          placeholder="Enter your name"
        />

        <button type="submit">
          Submit
        </button>
      </Form>

      {result && <p>{result.message}</p>}
    </div>
  );
}

const router = createBrowserRouter([
  {
    path: "/contact",
    element: <Contact />,
    action: contactAction
  }
]);

function App() {
  return <RouterProvider router={router} />;
}

export default App;
```

### Action Kahan Use Hota Hai?

- Contact forms.
- Login forms.
- Registration.
- Create operations.
- Update operations.
- Delete operations.

---

# 29. Error Handling in Routing

React Router Data Mode mein `errorElement` route errors handle karne ke liye use hota hai.

Example:

```jsx
function ErrorPage() {
  return (
    <div>
      <h1>Something went wrong!</h1>
      <p>Unable to load this page.</p>
    </div>
  );
}
```

Route configuration:

```jsx
{
  path: "/users",
  element: <Users />,
  loader: usersLoader,
  errorElement: <ErrorPage />
}
```

Agar loader fail ho jaye ya route-related error aaye, to error UI display ho sakti hai.

---

# 30. HashRouter

`HashRouter` browser URL ke hash portion ke through routing manage karta hai.

Example URL:

```text
https://example.com/#/about
```

Setup:

```jsx
import {
  HashRouter,
  Routes,
  Route
} from "react-router";

function App() {
  return (
    <HashRouter>
      <Routes>
        <Route
          path="/"
          element={<h1>Home</h1>}
        />

        <Route
          path="/about"
          element={<h1>About</h1>}
        />
      </Routes>
    </HashRouter>
  );
}

export default App;
```

### HashRouter Kab Use Hota Hai?

- Static hosting jahan server rewrite configure nahi kar sakte.
- Kuch legacy applications.
- Special hosting environments.

Modern applications mein generally `BrowserRouter` preferred hota hai.

---

# 31. BrowserRouter vs HashRouter

| BrowserRouter | HashRouter |
|---|---|
| Normal URL paths | URL hash use karta hai |
| `/about` | `/#/about` |
| Clean URLs | Hash-based URLs |
| Server fallback configuration required | Server path fallback ki dependency kam |
| Modern applications mein commonly used | Special hosting cases mein useful |

---

# 32. createBrowserRouter

React Router mein `createBrowserRouter()` Data Router create karne ke liye use hota hai.

Ye route objects ke through routing configuration define karta hai.

Example:

```jsx
import {
  createBrowserRouter,
  RouterProvider
} from "react-router";

import Home from "./pages/Home";
import About from "./pages/About";
import Dashboard from "./pages/Dashboard";

const router = createBrowserRouter([
  {
    path: "/",
    element: <Home />
  },
  {
    path: "/about",
    element: <About />
  },
  {
    path: "/dashboard",
    element: <Dashboard />
  }
]);

function App() {
  return <RouterProvider router={router} />;
}

export default App;
```

### createBrowserRouter vs BrowserRouter

| BrowserRouter | createBrowserRouter |
|---|---|
| Declarative route setup | Route object configuration |
| `<Routes>` aur `<Route>` | Route objects |
| Basic routing | Data Router capabilities |
| Loaders/actions directly route objects mein nahi | Loaders/actions support |
| Simple applications | Data-driven routing applications |

Dono valid approaches hain. Project ki requirements ke mutabiq select karein.

---

# 33. Programmatic Navigation vs Declarative Navigation

### Declarative Navigation

`Link` ya `NavLink` use karte hain.

```jsx
<Link to="/about">
  About
</Link>
```

### Programmatic Navigation

`useNavigate()` use karte hain.

```jsx
const navigate = useNavigate();

navigate("/dashboard");
```

### Difference

| Declarative | Programmatic |
|---|---|
| Link-based navigation | Function-based navigation |
| User click karta hai | Code navigation trigger karta hai |
| Navigation links | Form submission, login, logout |

---

# 34. React Router Industry-Level Folder Structure

Professional applications mein routing ko separate organize karna useful hota hai.

Example:

```text
src/
│
├── app/
│   ├── router.jsx
│   └── providers.jsx
│
├── layouts/
│   ├── MainLayout.jsx
│   ├── AuthLayout.jsx
│   └── DashboardLayout.jsx
│
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Contact.jsx
│   ├── Login.jsx
│   └── NotFound.jsx
│
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── services/
│   │
│   ├── products/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── services/
│   │
│   └── dashboard/
│       ├── components/
│       └── pages/
│
├── components/
│   ├── ui/
│   ├── common/
│   └── navigation/
│
├── hooks/
├── services/
├── utils/
│
└── main.jsx
```

### Important Folders

**app/**

Application-level configuration aur router setup.

**layouts/**

Common page layouts, jaise MainLayout aur DashboardLayout.

**pages/**

Route-level page components.

**features/**

Business functionality ke according components aur logic.

**components/**

Reusable UI components.

**hooks/**

Custom React Hooks.

**services/**

API communication aur external services.

---

# 35. Complete React Router Example

Ek chhoti application banate hain jisme:

- Home
- About
- Contact
- Dashboard
- Profile
- Not Found

### Folder Structure

```text
src/
│
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Contact.jsx
│   ├── Dashboard.jsx
│   ├── Profile.jsx
│   └── NotFound.jsx
│
├── components/
│   └── Navbar.jsx
│
├── App.jsx
└── main.jsx
```

### main.jsx

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router";

import App from "./App";

ReactDOM.createRoot(
  document.getElementById("root")
).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```

### Navbar.jsx

```jsx
import { NavLink } from "react-router";

function Navbar() {
  return (
    <nav>
      <NavLink to="/">Home</NavLink>

      <NavLink to="/about">About</NavLink>

      <NavLink to="/contact">Contact</NavLink>

      <NavLink to="/dashboard">Dashboard</NavLink>
    </nav>
  );
}

export default Navbar;
```

### Dashboard.jsx

```jsx
import { Outlet, Link } from "react-router";

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>

      <Link to="profile">
        Profile
      </Link>

      <Outlet />
    </div>
  );
}

export default Dashboard;
```

### App.jsx

```jsx
import {
  Routes,
  Route
} from "react-router";

import Navbar from "./components/Navbar";

import Home from "./pages/Home";
import About from "./pages/About";
import Contact from "./pages/Contact";
import Dashboard from "./pages/Dashboard";
import Profile from "./pages/Profile";
import NotFound from "./pages/NotFound";

function App() {
  return (
    <>
      <Navbar />

      <Routes>
        <Route path="/" element={<Home />} />

        <Route path="/about" element={<About />} />

        <Route path="/contact" element={<Contact />} />

        <Route path="/dashboard" element={<Dashboard />}>
          <Route path="profile" element={<Profile />} />
        </Route>

        <Route path="*" element={<NotFound />} />
      </Routes>
    </>
  );
}

export default App;
```

---

# 36. Common React Routing Mistakes

1. `BrowserRouter` ko multiple unnecessary places par wrap karna.
2. Internal navigation ke liye normal anchor tags use karna.
3. Nested routes mein `Outlet` use na karna.
4. Dynamic URL parameters ko properly read na karna.
5. Not Found page define na karna.
6. Protected routes ko actual backend security samajhna.
7. Route paths mein inconsistent naming use karna.
8. Lazy loading aur code splitting ignore karna.
9. Browser refresh par 404 issue ko server configuration ke baghair solve karne ki koshish karna.
10. Query parameters aur URL parameters ko confuse karna.

---

# 37. Deployment Mein Routing Ka Important Issue

React SPA ko deploy karte waqt ek common issue hota hai.

Suppose user direct URL open karta hai:

```text
https://example.com/dashboard/profile
```

Agar server ko SPA fallback configuration nahi di gayi, to server `/dashboard/profile` naam ka actual file ya directory search kar sakta hai aur 404 return kar sakta hai.

### Solution

Server ko configure karein ke application ke client-side routes ke liye `index.html` serve kare.

Isay SPA fallback ya rewrite configuration kehte hain.

Ye configuration hosting provider ke according different hoti hai.

---

# 38. React Routing Interview Questions

### Q1. React Routing Kya Hai?

React application mein different URLs ke according components display karna.

### Q2. React Router Kya Hai?

React applications mein client-side navigation aur routing manage karne wali library.

### Q3. SPA Kya Hai?

Single Page Application aisi application hai jo commonly ek HTML document load karke JavaScript se different views display karti hai.

### Q4. BrowserRouter Kya Hai?

Browser History API ke through client-side routing manage karta hai.

### Q5. Routes Aur Route Mein Kya Difference Hai?

`Routes` matching route select karta hai, jabke `Route` URL aur component define karta hai.

### Q6. Link Aur NavLink Mein Kya Difference Hai?

`Link` navigation ke liye hai, jabke `NavLink` active route information bhi provide karta hai.

### Q7. useNavigate Kya Hai?

Programmatically navigation perform karne ke liye Hook.

### Q8. useParams Kya Hai?

Dynamic URL parameters read karne ke liye Hook.

### Q9. useSearchParams Kya Hai?

URL query parameters read aur update karne ke liye Hook.

### Q10. Nested Routing Kya Hai?

Ek route ke andar child routes define karna.

### Q11. Outlet Kya Hai?

Nested child route ko render karne ke liye placeholder.

### Q12. Protected Routes Kya Hain?

Aise routes jin ke liye authentication ya authorization required hoti hai.

### Q13. Lazy Loading Kya Hai?

Components ko zaroorat par dynamically load karna.

### Q14. HashRouter Kya Hai?

URL hash ke through routing manage karna.

### Q15. 404 Route Kya Hai?

Invalid ya unmatched URL ke liye Not Found page.

### Q16. Loader Kya Hai?

Data Router mein route render hone se pehle data load karne ka mechanism.

### Q17. Action Kya Hai?

Data Router mein form submissions aur data mutations handle karne ka mechanism.

### Q18. BrowserRouter Aur createBrowserRouter Mein Kya Difference Hai?

BrowserRouter declarative routing provide karta hai, jabke createBrowserRouter Data Router features ke saath route-object configuration provide karta hai.

---

# 39. Practical Projects

React Routing ki practice ke liye ye projects banayein.

## Beginner Level

1. Multi-Page Website
2. Home, About, Contact Navigation
3. Active Navbar
4. 404 Not Found Page
5. Dynamic User Profile

## Intermediate Level

1. Blog Website with Dynamic Routes
2. Product Details Application
3. Nested Dashboard
4. Login and Registration Navigation
5. Search and Filter with Query Parameters
6. Protected Dashboard

## Advanced Level

1. Role-Based Admin Dashboard
2. E-commerce Routing System
3. Multi-Tenant Dashboard
4. Lazy Loaded Application
5. Data Router with Loaders and Actions
6. Authentication and Authorization System
7. Complex Nested Routing Architecture

---

# 40. Important React Routing Topics Checklist

React Routing master karne ke liye ye topics cover karein:

## Routing Fundamentals

- [ ] What is Routing?
- [ ] Why Routing?
- [ ] SPA
- [ ] Client-Side Routing
- [ ] Server-Side Navigation
- [ ] React Router Installation
- [ ] BrowserRouter
- [ ] Routes
- [ ] Route

## Navigation

- [ ] Link
- [ ] NavLink
- [ ] useNavigate
- [ ] Navigate
- [ ] Programmatic Navigation
- [ ] Declarative Navigation
- [ ] Browser History

## Dynamic Routing

- [ ] Dynamic Routes
- [ ] URL Parameters
- [ ] useParams
- [ ] Query Parameters
- [ ] useSearchParams
- [ ] useLocation
- [ ] Navigation State

## Advanced Routing

- [ ] Nested Routes
- [ ] Outlet
- [ ] Index Routes
- [ ] Layout Routes
- [ ] Protected Routes
- [ ] Role-Based Routing
- [ ] Redirects
- [ ] 404 Routes
- [ ] Error Handling

## Performance

- [ ] Lazy Loading
- [ ] Suspense
- [ ] Code Splitting
- [ ] Route-Based Loading

## Data Router

- [ ] createBrowserRouter
- [ ] RouterProvider
- [ ] Loaders
- [ ] Actions
- [ ] useLoaderData
- [ ] useActionData
- [ ] Form
- [ ] Error Boundaries

## Deployment

- [ ] SPA Fallback
- [ ] URL Rewrites
- [ ] Browser Refresh Handling
- [ ] Route Testing

---

# 41. Official Documentation

React Routing ko properly learn karne ke liye official documentation:

1. [React Router Official Documentation](https://reactrouter.com/)
2. [React Router Installation](https://reactrouter.com/start/declarative/installation)
3. [Routing](https://reactrouter.com/start/declarative/routing)
4. [Navigation](https://reactrouter.com/start/declarative/navigating)
5. [Dynamic Segments](https://reactrouter.com/start/declarative/routing#dynamic-segments)
6. [Nested Routes](https://reactrouter.com/start/declarative/routing#nested-routes)
7. [Data Loading](https://reactrouter.com/start/data/data-loading)
8. [Actions](https://reactrouter.com/start/data/route-object#action)
9. [React Router API Reference](https://reactrouter.com/api)

---

# 42. Final Revision

| Topic | Meaning |
|---|---|
| Routing | URL ke according components display karna |
| SPA | Single Page Application |
| BrowserRouter | Browser History API based routing |
| Routes | Route definitions manage karna |
| Route | URL aur component mapping |
| Link | Navigation |
| NavLink | Active navigation |
| useNavigate | Programmatic navigation |
| useParams | URL parameters read karna |
| useSearchParams | Query parameters manage karna |
| useLocation | Current URL information |
| Outlet | Nested routes render karna |
| Navigate | Redirect karna |
| Protected Routes | Authentication-based access |
| Loader | Route data load karna |
| Action | Form submissions aur mutations |
| Lazy Loading | Components on-demand load karna |
| HashRouter | Hash-based routing |

**Learning Advice:** Sab se pehle BrowserRouter, Routes, Route, Link, NavLink aur useNavigate practically master karein. Us ke baad Dynamic Routes, Nested Routes, Protected Routes aur Data Router ki taraf jayein.