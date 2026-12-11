# React Components

## Component kya hota hai?

Component React ka sab se bunyadi hissa hai. Ye ek **chhota, alag aur dobara istemal hone wala** UI ka tukra hota hai. Socho Lego blocks ki tarah: chhote chhote blocks jod kar bara ghar banta hai.

Ek website mein aam taur par ye components hote hain:

- `Navbar`
- `Footer`
- `ProductCard`
- `LoginForm`

## JSX kya hai?

JSX ka matlab **JavaScript XML**. Ye HTML jaisa dikhta hai lekin JavaScript ke andar likha jata hai.

```jsx
const element = <h1>Salam, React!</h1>;
```

### JSX ke rules

1. Hamesha **ek parent element** return karein (ya Fragment `<> </>` use karein).
2. `class` ki jagah **`className`** likhein.
3. JavaScript expression `{ }` ke andar likhein.
4. Har tag band hona chahiye, jaise `<img />`, `<input />`.
5. Attributes camelCase mein hote hain: `onClick`, `tabIndex`.

```jsx
function Salam() {
  const naam = "Ali";
  return (
    <div className="box">
      <h1>Salam, {naam}!</h1>
      <p>2 + 2 = {2 + 2}</p>
    </div>
  );
}
```

## Components ki qismein

### 1. Functional Component (aaj ka standard)

Ye ek simple JavaScript function hota hai jo JSX return karta hai.

```jsx
function Welcome() {
  return <h1>Khush Amdeed!</h1>;
}

// Arrow function ke saath
const Welcome2 = () => <h1>Khush Amdeed!</h1>;
```

### 2. Class Component (purana tareeqa)

```jsx
import React, { Component } from "react";

class Welcome extends Component {
  render() {
    return <h1>Khush Amdeed!</h1>;
  }
}
```

> Naye projects mein **functional components + hooks** use hotay hain. Class components zyada tar purane code mein milte hain.

## Component ko use kaise karein?

```jsx
function App() {
  return (
    <div>
      <Navbar />
      <Welcome />
      <Footer />
    </div>
  );
}
```

Component ka naam **hamesha capital letter** se shuru hona chahiye (`Navbar`, na ke `navbar`).

## Conditional Rendering

Shart ke mutabiq UI dikhana.

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Wapas khush amdeed!</h1>;
  }
  return <h1>Pehle login karein.</h1>;
}

// Ternary operator
<p>{isLoggedIn ? "Logout" : "Login"}</p>

// && operator
{isAdmin && <button>Delete</button>}
```

## Lists render karna

```jsx
const fruits = ["Aam", "Seb", "Kela"];

function FruitList() {
  return (
    <ul>
      {fruits.map((fruit, index) => (
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  );
}
```

### `key` kyun zaroori hai?

`key` React ko batati hai ke list ka kaunsa item change hua, add hua ya hata. Hamesha **unique id** use karein. Index sirf tab use karein jab list kabhi reorder ya delete na hoti ho.

## Component Composition

Chhote components ko jod kar bara component banana.

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>Title</h2>
  <p>Ye card ke andar ka content hai.</p>
</Card>
```

## Best Practices

- Ek component ka **ek hi kaam** ho.
- File ka naam component ke naam jaisa rakhein: `ProductCard.jsx`.
- Component chhote rakhein, bare ho jayen to tor dein.
- Logic aur UI ko alag rakhne ki koshish karein.

## Khulasa

| Cheez | Matlab |
|-------|--------|
| Component | UI ka reusable tukra |
| JSX | JavaScript ke andar HTML jaisa syntax |
| Functional | Function jo JSX return kare (recommended) |
| Class | `extends Component` wala purana tareeqa |
| `key` | List items ki unique pehchan |