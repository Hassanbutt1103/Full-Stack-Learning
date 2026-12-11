# React Learning Guide

Ye folder React seekhne ke liye bana hai. Har file mein ek topic ko asaan Roman Urdu mein samjhaya gaya hai, examples ke saath.

## React kya hai?

React ek **JavaScript library** hai jo **User Interface (UI)** banane ke liye use hoti hai. Isay Facebook (Meta) ne banaya tha. React ki sab se badi khoobi ye hai ke aap apni website ko chhote chhote **reusable components** mein tod sakte hain.

## Folder Structure

```
React-Learning/
│
├── README.md              -> Ye file (overview aur index)
├── React-Hooks.md         -> useState, useEffect, useRef, custom hooks
├── React-State.md         -> State kya hai aur kaise manage karte hain
├── React-Props.md         -> Components ke darmiyan data bhejna
├── React-Lifecycle.md     -> Component ki zindagi (mount, update, unmount)
├── React-Components.md    -> Functional/Class components, JSX
├── React-Virtual-DOM.md   -> React tez kaise chalta hai
├── React-Routing.md       -> Multiple pages (React Router)
└── React-Performance.md   -> App ko fast banane ke tareeqe
```

## Files ka kaam (short summary)

| File | Kya sikhein ge |
|------|----------------|
| `React-Components.md` | UI ke building blocks, JSX, functional aur class components |
| `React-Props.md` | Parent se child ko data dena |
| `React-State.md` | Component ke andar data jo change hota rehta hai |
| `React-Hooks.md` | Functional components mein state aur lifecycle use karna |
| `React-Lifecycle.md` | Component kab ban-ta, update hota aur khatam hota hai |
| `React-Virtual-DOM.md` | React screen ko efficiently kaise update karta hai |
| `React-Routing.md` | Single Page App mein alag alag pages banana |
| `React-Performance.md` | Slow app ko tez karna (memo, useMemo, lazy loading) |

## Seekhne ka sahi order

1. **React-Components.md** - pehle basics
2. **React-Props.md** - data pass karna
3. **React-State.md** - data manage karna
4. **React-Hooks.md** - modern React ka dil
5. **React-Lifecycle.md** - component ka flow
6. **React-Virtual-DOM.md** - andar se React kaise kaam karta hai
7. **React-Routing.md** - real apps ke liye pages
8. **React-Performance.md** - optimization

## Project shuru kaise karein?

```bash
# Vite ke saath (recommended)
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

## Zaroori cheezein jo pehle aani chahiyen

- HTML aur CSS ki basic samajh
- JavaScript (ES6): `let/const`, arrow functions, destructuring, `map()`, `filter()`, modules (`import/export`)
- Node.js aur npm install hona chahiye

## Mashwara

Sirf parhne se kaam nahi chalta. Har topic ke baad **khud code likh kar** dekhein. Chhoti projects banayen jaise Todo App, Counter, Weather App.