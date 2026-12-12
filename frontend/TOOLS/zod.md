# Zod — Complete Guide

## 1. Zod Kya Hai?

**Zod** TypeScript-first schema validation library hai. Iska use JavaScript aur TypeScript applications mein data validate karne ke liye hota hai.

Jab hum frontend se backend ko data send karte hain, ya backend se API response receive karte hain, to humein verify karna hota hai ke data ka structure aur types correct hain.

Zod isi kaam ko easy banata hai.

Iski madad se hum:

- String validate kar sakte hain.
- Number validate kar sakte hain.
- Email validate kar sakte hain.
- Password validation kar sakte hain.
- Objects aur arrays validate kar sakte hain.
- Nested objects validate kar sakte hain.
- API request body validate kar sakte hain.
- API response validate kar sakte hain.
- TypeScript types automatically generate kar sakte hain.
- Custom validation rules create kar sakte hain.
- React forms validate kar sakte hain.

### Simple Example

```tsx
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number(),
});

const user = {
  name: "Hassan",
  email: "hassan@example.com",
  age: 24,
};

const result = userSchema.parse(user);

console.log(result);
```

Agar data schema ke mutabiq valid hai to Zod validated data return karega.

Agar data invalid hai to `ZodError` throw karega.

---

## 2. Zod Kyun Use Karte Hain?

Suppose frontend se backend ko ye data send hota hai:

```json
{
  "name": "Hassan",
  "email": "hassan@example.com",
  "age": "24"
}
```

Lekin backend expect kar raha hai:

```json
{
  "name": "string",
  "email": "valid email",
  "age": "number"
}
```

Yahan age string hai jabke backend number expect kar raha hai.

Zod automatically is tarah ke issues identify kar sakta hai.

### Benefits

| Feature | Description |
|---|---|
| Type Validation | Data types check karta hai |
| Schema Validation | Object structure validate karta hai |
| Type Inference | TypeScript types generate karta hai |
| Error Handling | Detailed validation errors provide karta hai |
| Custom Validation | Apne rules define kar sakte hain |
| Form Validation | React forms ke saath use hota hai |
| API Validation | Backend request body validate kar sakte hain |
| Data Transformation | Data convert aur normalize kar sakte hain |
| JSON Schema | JSON Schema generate kar sakte hain |

---

## 3. Installation

### React + TypeScript

```bash
npm install zod
```

### React + JavaScript

```bash
npm install zod
```

### Next.js

```bash
npm install zod
```

### Node.js / Express

```bash
npm install zod
```

### React Native / Expo

```bash
npm install zod
```

Import:

```tsx
import { z } from "zod";
```

**Note:** Ye guide Zod 4 syntax use karti hai. Zod 3 aur Zod 4 mein kuch APIs different hain.

---

# 4. Schema Kya Hota Hai?

Schema ek structure ya blueprint hota hai jo define karta hai ke data kaisa hona chahiye.

Example:

```tsx
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number(),
});
```

Is schema ke mutabiq:

- name string hona chahiye.
- email valid email hona chahiye.
- age number hona chahiye.

Valid data:

```tsx
{
  name: "Hassan",
  email: "hassan@example.com",
  age: 24
}
```

Invalid data:

```tsx
{
  name: 123,
  email: "invalid-email",
  age: "24"
}
```

Zod invalid fields ke errors return karega.

---

# 5. Primitive Data Types

Zod mein different data types validate karne ke liye built-in methods available hain.

### String

```tsx
const nameSchema = z.string();

nameSchema.parse("Hassan");
```

### Number

```tsx
const ageSchema = z.number();

ageSchema.parse(24);
```

### Boolean

```tsx
const statusSchema = z.boolean();

statusSchema.parse(true);
```

### Date

```tsx
const dateSchema = z.date();

dateSchema.parse(new Date());
```

### Null

```tsx
const nullSchema = z.null();

nullSchema.parse(null);
```

### Undefined

```tsx
const undefinedSchema = z.undefined();

undefinedSchema.parse(undefined);
```

### BigInt

```tsx
const bigIntSchema = z.bigint();

bigIntSchema.parse(100n);
```

### Literal

Specific value validate karne ke liye:

```tsx
const roleSchema = z.literal("admin");

roleSchema.parse("admin");
```

Ye sirf `"admin"` accept karega.

---

# 6. String Validation

String validation Zod ka important concept hai.

### Basic String

```tsx
const nameSchema = z.string();
```

### Minimum Length

```tsx
const nameSchema = z.string().min(3);
```

Minimum 3 characters required.

### Maximum Length

```tsx
const nameSchema = z.string().max(20);
```

Maximum 20 characters allowed.

### Email Validation

```tsx
const emailSchema = z.email();
```

### URL Validation

```tsx
const websiteSchema = z.url();
```

### UUID Validation

```tsx
const idSchema = z.uuid();
```

### Regex Validation

```tsx
const usernameSchema = z.string().regex(
  /^[a-zA-Z0-9_]+$/
);
```

### Complete String Schema

```tsx
const usernameSchema = z
  .string()
  .min(3, "Username must contain at least 3 characters")
  .max(20, "Username cannot exceed 20 characters")
  .regex(
    /^[a-zA-Z0-9_]+$/,
    "Only letters, numbers and underscores are allowed"
  );
```

---

# 7. Number Validation

Numbers ke liye bhi different validation methods available hain.

### Positive Number

```tsx
const priceSchema = z.number().positive();
```

### Negative Number

```tsx
const numberSchema = z.number().negative();
```

### Integer

```tsx
const ageSchema = z.number().int();
```

### Minimum

```tsx
const ageSchema = z.number().min(18);
```

### Maximum

```tsx
const ageSchema = z.number().max(100);
```

### Non-negative

```tsx
const priceSchema = z.number().nonnegative();
```

### Complete Number Schema

```tsx
const ageSchema = z
  .number()
  .int()
  .min(18, "Minimum age is 18")
  .max(100, "Maximum age is 100");
```

---

# 8. Boolean Validation

Boolean values ke liye:

```tsx
const statusSchema = z.boolean();

statusSchema.parse(true);

statusSchema.parse(false);
```

Example:

```tsx
const userSchema = z.object({
  name: z.string(),
  isActive: z.boolean(),
});
```

Valid:

```tsx
{
  name: "Hassan",
  isActive: true
}
```

---

# 9. Object Validation

Real-world applications mein objects validate karna bohat common hai.

Example:

```tsx
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number(),
  isActive: z.boolean(),
});
```

Usage:

```tsx
const user = {
  name: "Hassan",
  email: "hassan@example.com",
  age: 24,
  isActive: true,
};

const result = userSchema.parse(user);
```

### Nested Object

```tsx
const userSchema = z.object({
  name: z.string(),

  address: z.object({
    city: z.string(),
    country: z.string(),
    postalCode: z.string(),
  }),
});
```

Data:

```tsx
const user = {
  name: "Hassan",

  address: {
    city: "Lahore",
    country: "Pakistan",
    postalCode: "54000",
  },
};

userSchema.parse(user);
```

---

# 10. Array Validation

Array validate karne ke liye `z.array()` use hota hai.

### String Array

```tsx
const skillsSchema = z.array(z.string());

skillsSchema.parse([
  "React",
  "Node.js",
  "TypeScript",
]);
```

### Number Array

```tsx
const numbersSchema = z.array(z.number());
```

### Object Array

```tsx
const usersSchema = z.array(
  z.object({
    id: z.number(),
    name: z.string(),
    email: z.email(),
  })
);
```

Data:

```tsx
const users = [
  {
    id: 1,
    name: "Hassan",
    email: "hassan@example.com",
  },
  {
    id: 2,
    name: "Ali",
    email: "ali@example.com",
  },
];

usersSchema.parse(users);
```

### Array Length Validation

```tsx
const skillsSchema = z
  .array(z.string())
  .min(1, "At least one skill is required")
  .max(10, "Maximum 10 skills allowed");
```

---

# 11. Optional, Nullable and Nullish

Ye teen concepts bohat important hain.

### Optional

Field provide karna zaroori nahi.

```tsx
const userSchema = z.object({
  name: z.string(),
  email: z.email().optional(),
});
```

Valid:

```tsx
{
  name: "Hassan"
}
```

Email field optional hai.

### Nullable

Field ki value `null` bhi ho sakti hai.

```tsx
const userSchema = z.object({
  name: z.string(),
  image: z.string().nullable(),
});
```

Valid:

```tsx
{
  name: "Hassan",
  image: null
}
```

### Nullish

Field optional bhi ho sakti hai aur null bhi.

```tsx
const userSchema = z.object({
  image: z.string().nullish(),
});
```

### Difference

| Method | undefined | null |
|---|---|---|
| optional() | Allowed | Not allowed |
| nullable() | Not allowed | Allowed |
| nullish() | Allowed | Allowed |

---

# 12. Default Values

Agar user koi field provide na kare to default value set kar sakte hain.

```tsx
const userSchema = z.object({
  name: z.string(),

  role: z.string().default("user"),

  isActive: z.boolean().default(true),
});
```

Input:

```tsx
{
  name: "Hassan"
}
```

Parsed output:

```tsx
{
  name: "Hassan",
  role: "user",
  isActive: true
}
```

Default values parsing ke waqt apply hoti hain.

---

# 13. Enum Validation

Jab kisi field ke liye limited values allowed hon to enum use karte hain.

Example:

```tsx
const roleSchema = z.enum([
  "admin",
  "user",
  "manager",
]);
```

Valid:

```tsx
roleSchema.parse("admin");
```

Invalid:

```tsx
roleSchema.parse("superadmin");
```

### User Schema

```tsx
const userSchema = z.object({
  name: z.string(),

  role: z.enum([
    "admin",
    "user",
    "manager",
  ]),
});
```

---

# 14. Union Validation

Union ka matlab hai ek field multiple allowed types mein se kisi ek type ki ho sakti hai.

Example:

```tsx
const idSchema = z.union([
  z.string(),
  z.number(),
]);
```

Valid:

```tsx
idSchema.parse(123);

idSchema.parse("123");
```

### Short Syntax

```tsx
const idSchema = z.string().or(z.number());
```

### Practical Example

```tsx
const responseSchema = z.object({
  status: z.union([
    z.literal("success"),
    z.literal("error"),
  ]),

  message: z.string(),
});
```

---

# 15. Discriminated Union

Discriminated Union different object structures validate karne ke liye useful hai.

Example:

```tsx
const paymentSchema = z.discriminatedUnion("method", [
  z.object({
    method: z.literal("card"),
    cardNumber: z.string(),
    expiryDate: z.string(),
  }),

  z.object({
    method: z.literal("bank"),
    accountNumber: z.string(),
    bankName: z.string(),
  }),
]);
```

Card payment:

```tsx
{
  method: "card",
  cardNumber: "123456789",
  expiryDate: "12/2028"
}
```

Bank payment:

```tsx
{
  method: "bank",
  accountNumber: "123456789",
  bankName: "Example Bank"
}
```

Zod `method` field ki value dekh kar relevant object structure validate karega.

---

# 16. parse() vs safeParse()

Zod mein data validate karne ke do common methods hain.

### parse()

```tsx
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
});

const result = userSchema.parse({
  name: "Hassan",
  email: "hassan@example.com",
});
```

Agar data invalid ho to `ZodError` throw hota hai.

Is liye `try/catch` use kar sakte hain.

```tsx
try {
  const result = userSchema.parse({
    name: "Hassan",
    email: "invalid-email",
  });

  console.log(result);
} catch (error) {
  console.log(error);
}
```

### safeParse()

```tsx
const result = userSchema.safeParse({
  name: "Hassan",
  email: "invalid-email",
});

if (result.success) {
  console.log(result.data);
} else {
  console.log(result.error);
}
```

### Difference

| parse() | safeParse() |
|---|---|
| Valid data return karta hai | Result object return karta hai |
| Invalid data par error throw karta hai | Invalid data par error object deta hai |
| try/catch useful hai | Success check useful hai |
| Synchronous validation | Synchronous validation |

**Recommendation:** Forms aur normal request validation mein `safeParse()` bohat convenient hai.

---

# 17. Custom Validation with refine()

Kabhi built-in validation sufficient nahi hoti.

Aisi situation mein `.refine()` use karte hain.

Example: Password minimum 8 characters ka hona chahiye.

```tsx
const passwordSchema = z
  .string()
  .refine(
    (value) => value.length >= 8,
    {
      message: "Password must contain at least 8 characters",
    }
  );
```

### Password Validation

```tsx
const passwordSchema = z
  .string()
  .min(8, "Password must be at least 8 characters")
  .refine(
    (value) => /[A-Z]/.test(value),
    "Password must contain an uppercase letter"
  )
  .refine(
    (value) => /[0-9]/.test(value),
    "Password must contain a number"
  );
```

### Multiple Conditions

```tsx
const ageSchema = z
  .number()
  .refine(
    (age) => age >= 18,
    "You must be at least 18 years old"
  );
```

---

# 18. Password Confirmation Validation

Registration form mein password aur confirm password match karwana hota hai.

```tsx
const registerSchema = z
  .object({
    name: z.string().min(3),

    email: z.email(),

    password: z.string().min(8),

    confirmPassword: z.string(),
  })
  .refine(
    (data) => data.password === data.confirmPassword,
    {
      message: "Passwords do not match",
      path: ["confirmPassword"],
    }
  );
```

Input:

```tsx
{
  name: "Hassan",
  email: "hassan@example.com",
  password: "Password123",
  confirmPassword: "Password123"
}
```

Agar passwords match nahi karte to `confirmPassword` field par error show hoga.

---

# 19. transform()

Zod validation ke saath data transform bhi kar sakta hai.

Example:

```tsx
const nameSchema = z
  .string()
  .transform((value) => value.trim());

const result = nameSchema.parse(" Hassan ");

console.log(result);

// Hassan
```

### Lowercase Transformation

```tsx
const emailSchema = z
  .string()
  .transform((value) => value.toLowerCase());
```

### String to Number

```tsx
const ageSchema = z
  .string()
  .transform((value) => Number(value))
  .pipe(z.number().int().min(18));
```

Input:

```tsx
"24"
```

Output:

```tsx
24
```

### Important

Transform ke baad input aur output types different ho sakte hain.

```tsx
type AgeInput = z.input<typeof ageSchema>;

type AgeOutput = z.output<typeof ageSchema>;
```

---

# 20. Coercion

Kabhi API ya HTML form se values string form mein receive hoti hain.

Example:

```tsx
const age = "24";
```

Lekin humein number chahiye.

Iske liye `z.coerce` use kar sakte hain.

```tsx
const ageSchema = z.coerce.number();

const result = ageSchema.parse("24");

console.log(result);

// 24
```

### Other Coercion Methods

```tsx
z.coerce.string();

z.coerce.number();

z.coerce.boolean();

z.coerce.bigint();
```

**Important:** JavaScript conversion rules apply hotay hain. For example, `z.coerce.boolean()` mein `"false"` bhi truthy string hone ki wajah se `true` ban sakta hai. String form inputs ke liye explicit preprocessing ya custom transformation consider karein.

---

# 21. Object Methods

Zod objects ke saath multiple useful methods provide karta hai.

### pick()

Existing schema se selected fields extract karna.

```tsx
const userSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.email(),
  password: z.string(),
});

const publicUserSchema = userSchema.pick({
  name: true,
  email: true,
});
```

### omit()

Specific fields remove karna.

```tsx
const createUserSchema = userSchema.omit({
  id: true,
});
```

### partial()

Saari fields optional karna.

```tsx
const updateUserSchema = userSchema.partial();
```

### extend()

Existing schema mein additional fields add karna.

```tsx
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
});

const adminSchema = userSchema.extend({
  role: z.literal("admin"),
});
```

### merge / Shape Composition

Do object schemas ko combine karne ke liye shapes spread karna bhi useful hai:

```tsx
const profileSchema = z.object({
  name: z.string(),
});

const addressSchema = z.object({
  city: z.string(),
  country: z.string(),
});

const completeSchema = z.object({
  ...profileSchema.shape,
  ...addressSchema.shape,
});
```

---

# 22. React Hook Form with Zod

Zod ka popular integration React Hook Form ke saath hai.

Is combination se forms ki validation easy ho jati hai.

### Installation

```bash
npm install react-hook-form zod @hookform/resolvers
```

### Step 1: Schema

`schemas/registerSchema.ts`

```tsx
import { z } from "zod";

export const registerSchema = z
  .object({
    name: z.string().min(3, "Name is required"),

    email: z.email("Invalid email address"),

    password: z
      .string()
      .min(8, "Password must be at least 8 characters"),

    confirmPassword: z.string(),
  })
  .refine(
    (data) => data.password === data.confirmPassword,
    {
      message: "Passwords do not match",
      path: ["confirmPassword"],
    }
  );

export type RegisterFormData = z.infer<
  typeof registerSchema
>;
```

### Step 2: Form Component

`Register.tsx`

```tsx
import { useForm } from "react-hook-form";

import { zodResolver } from "@hookform/resolvers/zod";

import {
  registerSchema,
  type RegisterFormData,
} from "./schemas/registerSchema";

function Register() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<RegisterFormData>({
    resolver: zodResolver(registerSchema),
  });

  const onSubmit = (data: RegisterFormData) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input
          placeholder="Name"
          {...register("name")}
        />

        <p>{errors.name?.message}</p>
      </div>

      <div>
        <input
          placeholder="Email"
          {...register("email")}
        />

        <p>{errors.email?.message}</p>
      </div>

      <div>
        <input
          type="password"
          placeholder="Password"
          {...register("password")}
        />

        <p>{errors.password?.message}</p>
      </div>

      <div>
        <input
          type="password"
          placeholder="Confirm Password"
          {...register("confirmPassword")}
        />

        <p>{errors.confirmPassword?.message}</p>
      </div>

      <button type="submit">
        Register
      </button>
    </form>
  );
}

export default Register;
```

### Working Flow

```text
User Form
    |
    v
React Hook Form
    |
    v
Zod Resolver
    |
    v
Schema Validation
    |
    ├── Invalid
    |      |
    |      v
    |   Show Errors
    |
    └── Valid
           |
           v
       Submit Data
           |
           v
        Backend
```

---

# 23. TypeScript Type Inference

Zod ki sabse powerful features mein se ek automatic TypeScript type inference hai.

Without Zod:

```tsx
interface User {
  name: string;
  email: string;
  age: number;
}

const user: User = {
  name: "Hassan",
  email: "hassan@example.com",
  age: 24,
};
```

With Zod:

```tsx
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number(),
});

type User = z.infer<typeof userSchema>;
```

Ab schema se TypeScript type automatically generate ho jayega.

### Input Type

```tsx
type UserInput = z.input<typeof userSchema>;
```

### Output Type

```tsx
type UserOutput = z.output<typeof userSchema>;
```

Agar schema mein transform use ho raha ho to input aur output types different ho sakte hain.

**Best Practice:** Schema ko single source of truth rakhein aur TypeScript types automatically infer karein.

---

# 24. Zod with Axios

Zod API responses ko validate karne ke liye bhi use ho sakta hai.

Example:

```tsx
import axios from "axios";
import { z } from "zod";

const userSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.email(),
});

const getUser = async () => {
  const response = await axios.get("/api/user");

  const user = userSchema.parse(response.data);

  return user;
};
```

Agar backend unexpected data return kare to Zod error dega.

### Multiple Users

```tsx
const usersSchema = z.array(userSchema);

const getUsers = async () => {
  const response = await axios.get("/api/users");

  return usersSchema.parse(response.data);
};
```

Is tarah API response runtime par validate ho jata hai.

---

# 25. Zod with TanStack Query

TanStack Query aur Zod ko saath use karna bhi bohat useful hai.

TanStack Query data fetching aur caching handle karta hai.

Zod API response validate karta hai.

### API Function

```tsx
import axios from "axios";

import { z } from "zod";

const userSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.email(),
});

const usersSchema = z.array(userSchema);

export type User = z.infer<typeof userSchema>;

export const getUsers = async (): Promise<User[]> => {
  const response = await axios.get("/api/users");

  return usersSchema.parse(response.data);
};
```

### Query Hook

```tsx
import { useQuery } from "@tanstack/react-query";

import { getUsers } from "./userApi";

export const useUsers = () => {
  return useQuery({
    queryKey: ["users"],
    queryFn: getUsers,
  });
};
```

Agar API response invalid ho to query error state mein chali jayegi.

---

# 26. Zod with Express.js

Zod sirf frontend ke liye nahi hai. Backend par request validation ke liye bhi use hota hai.

### Installation

```bash
npm install zod express
```

### User Schema

`schemas/userSchema.ts`

```tsx
import { z } from "zod";

export const createUserSchema = z.object({
  name: z.string().min(3),

  email: z.email(),

  password: z.string().min(8),

  age: z.number().int().min(18),
});
```

### Express Route

```tsx
import express from "express";

import { createUserSchema } from "./schemas/userSchema";

const app = express();

app.use(express.json());

app.post("/api/users", async (req, res) => {
  const result = createUserSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      message: "Validation failed",
      errors: result.error.issues,
    });
  }

  const userData = result.data;

  // Database operation yahan perform hogi.

  return res.status(201).json({
    message: "User created successfully",
    data: userData,
  });
});
```

### Important

Frontend validation user experience ke liye hai.

Backend validation security aur data integrity ke liye zaroori hai.

Frontend validation ko kabhi backend validation ka replacement na samjhein.

---

# 27. Reusable Validation Middleware

Har Express route mein validation repeat karne ke bajaye middleware create kar sakte hain.

### validate.ts

```tsx
import type {
  Request,
  Response,
  NextFunction,
} from "express";

import { z } from "zod";

export const validateBody = (schema: z.ZodType) => {
  return (
    req: Request,
    res: Response,
    next: NextFunction
  ) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        message: "Validation failed",
        errors: result.error.issues,
      });
    }

    req.body = result.data;

    next();
  };
};
```

### Route Usage

```tsx
app.post(
  "/api/users",
  validateBody(createUserSchema),
  (req, res) => {
    res.status(201).json({
      message: "User created",
      data: req.body,
    });
  }
);
```

Is tarah validation reusable ho jati hai.

---

# 28. Async Validation

Kabhi validation ke liye asynchronous operation perform karna hota hai.

Example: Check karna ke email database mein already registered to nahi.

Zod mein asynchronous refinements ke liye `.refine()` aur `parseAsync()` use kar sakte hain.

```tsx
import { z } from "zod";

const emailSchema = z.email().refine(
  async (email) => {
    const exists = await checkEmailExists(email);

    return !exists;
  },
  {
    message: "Email is already registered",
  }
);
```

Usage:

```tsx
const result = await emailSchema.safeParseAsync(
  "hassan@example.com"
);
```

**Important:** Async refinements ya transforms ke saath `parseAsync()` ya `safeParseAsync()` use karein.

---

# 29. Error Handling

Zod validation fail hone par detailed errors provide karta hai.

Example:

```tsx
const userSchema = z.object({
  name: z.string().min(3),

  email: z.email(),

  age: z.number().min(18),
});

const result = userSchema.safeParse({
  name: "Ha",
  email: "invalid",
  age: 15,
});

if (!result.success) {
  console.log(result.error.issues);
}
```

### Error Structure

Har issue mein commonly ye information hoti hai:

```tsx
{
  code: "invalid_type",
  path: ["name"],
  message: "Invalid input"
}
```

### Errors Access Karna

```tsx
if (!result.success) {
  result.error.issues.forEach((issue) => {
    console.log("Field:", issue.path);
    console.log("Error:", issue.message);
  });
}
```

### Field Errors

```tsx
if (!result.success) {
  const errors = result.error.flatten();

  console.log(errors.fieldErrors);
}
```

**Note:** Zod 4 mein error formatting APIs evolve hui hain. New code mein `issues` direct access karna reliable approach hai.

---

# 30. Zod with Next.js

Next.js mein Zod frontend aur backend dono par use ho sakta hai.

Example API route:

`app/api/users/route.ts`

```tsx
import { NextResponse } from "next/server";

import { z } from "zod";

const userSchema = z.object({
  name: z.string().min(3),
  email: z.email(),
});

export async function POST(request: Request) {
  const body = await request.json();

  const result = userSchema.safeParse(body);

  if (!result.success) {
    return NextResponse.json(
      {
        message: "Validation failed",
        errors: result.error.issues,
      },
      {
        status: 400,
      }
    );
  }

  const user = result.data;

  // Save user in database.

  return NextResponse.json(
    {
      message: "User created",
      data: user,
    },
    {
      status: 201,
    }
  );
}
```

---

# 31. JSON Schema Generation

Zod 4 mein built-in JSON Schema conversion available hai.

Example:

```tsx
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),

  email: z.email(),

  age: z.number(),
});

const jsonSchema = z.toJSONSchema(userSchema);

console.log(jsonSchema);
```

Iska use API documentation aur systems ke darmiyan schema sharing mein ho sakta hai.

---

# 32. Best Practices

Professional projects mein ye practices follow karein:

1. Har important form ke liye reusable schema banayein.
2. Backend par bhi validation zaroor karein.
3. TypeScript types `z.infer` se generate karein.
4. Common validation schemas separate files mein rakhein.
5. `safeParse()` ko forms aur request validation mein use karein.
6. User-friendly error messages provide karein.
7. Password aur confirm password ke liye custom validation use karein.
8. API responses ko bhi validate karein jab external data par trust nahi kar sakte.
9. Repeated schemas ko reuse karein.
10. Optional aur nullable fields ka difference samjhein.
11. Coercion carefully use karein.
12. Async validation mein `parseAsync()` use karein.
13. Frontend validation ko backend security ka replacement na samjhein.
14. Sensitive information errors aur logs mein expose na karein.

---

# 33. Common Mistakes

### Mistake 1: Number Ko String Samajhna

Incorrect:

```tsx
const ageSchema = z.string();
```

Correct:

```tsx
const ageSchema = z.number();
```

Agar HTML input se string aa rahi hai:

```tsx
const ageSchema = z.coerce.number();
```

### Mistake 2: parse() Without try/catch

Incorrect:

```tsx
const result = schema.parse(data);
```

Agar invalid data aaye to exception throw hogi.

Alternative:

```tsx
const result = schema.safeParse(data);

if (!result.success) {
  console.log(result.error.issues);
}
```

### Mistake 3: Optional aur Nullable Ko Same Samajhna

```tsx
z.string().optional();
```

Undefined allowed hai.

```tsx
z.string().nullable();
```

Null allowed hai.

### Mistake 4: Backend Validation Ignore Karna

Frontend par Zod validation hone ke bawajood backend par validation zaroor karein.

### Mistake 5: Transform Ke Baad Input Type Use Karna

Agar transform string ko number mein convert kar raha hai to `z.infer` output type dega.

Input type ke liye:

```tsx
type Input = z.input<typeof schema>;
```

Output type ke liye:

```tsx
type Output = z.output<typeof schema>;
```

---

# 34. Recommended Project Structure

```text
src/
│
├── schemas/
│   ├── auth.schema.ts
│   ├── user.schema.ts
│   ├── product.schema.ts
│   ├── order.schema.ts
│   └── common.schema.ts
│
├── types/
│   └── index.ts
│
├── services/
│   └── api.ts
│
├── features/
│   ├── auth/
│   ├── users/
│   ├── products/
│   └── orders/
│
└── components/
    └── forms/
```

### auth.schema.ts

```tsx
import { z } from "zod";

export const loginSchema = z.object({
  email: z.email(),

  password: z.string().min(8),
});

export const registerSchema = z
  .object({
    name: z.string().min(3),

    email: z.email(),

    password: z.string().min(8),

    confirmPassword: z.string(),
  })
  .refine(
    (data) => data.password === data.confirmPassword,
    {
      message: "Passwords do not match",
      path: ["confirmPassword"],
    }
  );

export type LoginInput = z.infer<typeof loginSchema>;

export type RegisterInput = z.infer<typeof registerSchema>;
```

---

# 35. Zod Learning Roadmap

```text
01. Introduction to Zod
        |
02. Installation
        |
03. Schema Basics
        |
04. Primitive Types
        |
05. String Validation
        |
06. Number Validation
        |
07. Object Validation
        |
08. Array Validation
        |
09. Optional and Nullable
        |
10. Default Values
        |
11. Enum and Union
        |
12. Discriminated Union
        |
13. parse() and safeParse()
        |
14. Custom Validation
        |
15. Password Confirmation
        |
16. Transform
        |
17. Coercion
        |
18. Object Methods
        |
19. TypeScript Inference
        |
20. React Hook Form
        |
21. Axios Integration
        |
22. TanStack Query Integration
        |
23. Express.js Validation
        |
24. Next.js API Validation
        |
25. Async Validation
        |
26. JSON Schema
        |
27. Advanced Validation
```

---

# 36. Practice Projects

### Beginner

1. Login Form Validation.
2. Registration Form Validation.
3. Contact Form Validation.
4. Product Schema Validation.

### Intermediate

1. Complete User CRUD with Zod.
2. React Hook Form + Zod.
3. Next.js API Validation.
4. Express.js Validation Middleware.
5. Axios + Zod API Integration.

### Advanced

1. Full Authentication System.
2. E-commerce Product Validation.
3. Multi-step Registration Form.
4. Reusable Validation Library.
5. Full-Stack Application with Shared Zod Schemas.

---

# 37. Official Documentation

Zod ki latest documentation aur examples yahan available hain:

- [Zod Official Documentation](https://zod.dev/)
- [Basic Usage](https://zod.dev/basics)
- [Defining Schemas](https://zod.dev/api)
- [Zod 4 Release Notes](https://zod.dev/v4)
- [React Hook Form](https://react-hook-form.com/)
- [Zod Resolver](https://github.com/react-hook-form/resolvers)

---

## Final Goal

Zod seekhne ke baad aap React, Next.js, Express.js aur Node.js applications mein reliable runtime validation implement kar sakenge.

Sabse important concepts hain: **Schema, parse(), safeParse(), Object Validation, Custom Validation, Type Inference, React Hook Form aur Backend API Validation.**