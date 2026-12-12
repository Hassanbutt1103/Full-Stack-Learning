# Prisma ORM — Complete Learning Guide

## 1. Prisma ORM Kya Hai?

Prisma ek modern ORM (Object-Relational Mapping) hai jo Node.js aur TypeScript applications ko databases ke saath communicate karne mein help karta hai.

ORM ka purpose application code aur database ke darmiyan ek abstraction layer provide karna hai.

Normally SQL query likh kar database se data fetch karte hain:

```sql
SELECT * FROM users WHERE id = 1;
```

Prisma ke through same operation TypeScript mein kar sakte hain:

```ts
const user = await prisma.user.findUnique({
  where: {
    id: 1,
  },
});
```

Prisma automatically SQL queries generate karta hai aur database se data retrieve karta hai.

### Prisma Ke Main Components

Prisma ORM ke 3 important components hain:

**1. Prisma Client**

- Database queries execute karta hai.
- Type-safe queries provide karta hai.
- CRUD operations handle karta hai.
- Relations manage karta hai.

**2. Prisma Migrate**

- Database schema changes manage karta hai.
- Migration files generate karta hai.
- Database structure update karta hai.
- Development aur production migrations support karta hai.

**3. Prisma Studio**

- Database ka visual interface provide karta hai.
- Records view kar sakte hain.
- Data create, edit aur delete kar sakte hain.

---

## 2. Prisma ORM Kaise Work Karta Hai?

Prisma application aur database ke darmiyan communication layer provide karta hai.

```text
React / React Native / Next.js
              |
              |
              v
        Backend API
       (Node.js/Hono)
              |
              |
              v
          Prisma ORM
              |
       +------+------+
       |             |
       v             v
 Prisma Client   Prisma Schema
       |             |
       |             v
       |        Prisma Migrate
       |             |
       v             v
     Database <--- Migration
       |
       |
       v
   Query Results
       |
       v
   Prisma Client
       |
       v
   Backend API
       |
       v
    Frontend
```

Example:

1. Frontend `/api/users` par request send karta hai.
2. Backend request receive karta hai.
3. Controller Prisma Client ko call karta hai.
4. Prisma database query execute karta hai.
5. Database results return karta hai.
6. Backend JSON response frontend ko send karta hai.

---

## 3. Supported Databases

Prisma multiple databases support karta hai.

| Database | Provider |
|---|---|
| PostgreSQL | `postgresql` |
| MySQL | `mysql` |
| SQLite | `sqlite` |
| MongoDB | `mongodb` |
| SQL Server | `sqlserver` |
| CockroachDB | `cockroachdb` |

Database provider ke according adapter aur configuration select karni hoti hai.

Official documentation:

https://www.prisma.io/docs/orm

---

## 4. Prisma ORM Installation

Example ke liye hum PostgreSQL ke saath Prisma 7 use karenge.

### Step 1: Node.js Project Create Karein

```bash
mkdir prisma-learning
cd prisma-learning

npm init -y
```

TypeScript install karein:

```bash
npm install -D typescript tsx @types/node
```

TypeScript configuration:

```bash
npx tsc --init
```

### Step 2: Prisma Install Karein

```bash
npm install prisma@7 @prisma/client@7
```

PostgreSQL driver aur adapter:

```bash
npm install @prisma/adapter-pg pg
npm install -D @types/pg
```

Environment variables ke liye:

```bash
npm install dotenv
```

### Step 3: Prisma Initialize Karein

```bash
npx prisma init --datasource-provider postgresql
```

Is command se Prisma configuration aur schema files create hongi.

Typical structure:

```text
prisma-learning/
│
├── prisma/
│   └── schema.prisma
│
├── prisma.config.ts
├── .env
├── package.json
└── tsconfig.json
```

---

## 5. Database Connection

PostgreSQL database create karein.

Example:

```sql
CREATE DATABASE prisma_learning;
```

`.env` file:

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/prisma_learning?schema=public"
```

Connection string structure:

```text
postgresql://USERNAME:PASSWORD@HOST:PORT/DATABASE
```

Example:

```text
postgresql://postgres:password@localhost:5432/prisma_learning
```

**Important:** Real database credentials GitHub par commit nahi karne chahiye.

`.gitignore` mein `.env` add karein.

### prisma.config.ts

Prisma 7 mein database connection URL Prisma configuration file mein define hota hai.

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",

  migrations: {
    path: "prisma/migrations",
  },

  datasource: {
    url: env("DATABASE_URL"),
  },
});
```

---

## 6. Prisma Schema Kya Hai?

Prisma schema application ke database models aur relations define karne ke liye use hota hai.

File:

```text
prisma/schema.prisma
```

Basic example:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
}
```

### Generator

Generator Prisma Client generate karta hai.

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}
```

### Datasource

Datasource database provider define karta hai.

```prisma
datasource db {
  provider = "postgresql"
}
```

Prisma 7 mein connection URL `prisma.config.ts` mein configure hota hai.

---

## 7. Prisma Models

Model database table ko represent karta hai.

Example:

```prisma
model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
}
```

Yeh model database mein `User` table create karega.

Conceptually SQL:

```sql
CREATE TABLE "User" (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  "createdAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Model Fields

```prisma
model Product {
  id          Int      @id @default(autoincrement())
  name        String
  description String?
  price       Float
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
}
```

| Field | Meaning |
|---|---|
| `id` | Primary key |
| `name` | Product name |
| `description` | Optional description |
| `price` | Product price |
| `isActive` | Active/inactive status |
| `createdAt` | Creation timestamp |

---

## 8. Prisma Field Types

Prisma different data types support karta hai.

| Prisma Type | Description |
|---|---|
| `String` | Text |
| `Int` | Integer |
| `BigInt` | Large integer |
| `Float` | Floating point |
| `Decimal` | Precise decimal |
| `Boolean` | True/False |
| `DateTime` | Date and time |
| `Json` | JSON data |
| `Bytes` | Binary data |
| `Unsupported` | Database-specific unsupported type |

Example:

```prisma
model Employee {
  id          Int      @id @default(autoincrement())
  name        String
  salary      Decimal
  age         Int
  isActive    Boolean
  joiningDate DateTime
  metadata    Json?
}
```

Financial values ke liye `Float` ke bajaye `Decimal` use karna behtar hai.

---

## 9. Prisma Attributes

Attributes model aur fields ki additional properties define karte hain.

### @id

Primary key define karta hai.

```prisma
id Int @id
```

### @default

Default value define karta hai.

```prisma
status String @default("active")
```

### @unique

Unique constraint define karta hai.

```prisma
email String @unique
```

### @updatedAt

Record update hone par timestamp automatically update karta hai.

```prisma
updatedAt DateTime @updatedAt
```

### @relation

Models ke darmiyan relation define karta hai.

```prisma
posts Post[]
```

### @@id

Composite primary key define karta hai.

```prisma
model Enrollment {
  studentId Int
  courseId  Int

  @@id([studentId, courseId])
}
```

### @@unique

Multiple fields par combined unique constraint define karta hai.

```prisma
model User {
  id        Int    @id @default(autoincrement())
  firstName String
  lastName  String

  @@unique([firstName, lastName])
}
```

### @@index

Database index create karta hai.

```prisma
model Product {
  id       Int    @id @default(autoincrement())
  name     String
  category String

  @@index([category])
}
```

---

## 10. Prisma Relations

Relational databases mein tables ke darmiyan relationships hoti hain.

Prisma 3 main relationship types support karta hai.

### 10.1 One-to-One Relationship

Example:

Ek user ka ek profile ho sakta hai.

```prisma
model User {
  id      Int      @id @default(autoincrement())
  name    String
  profile Profile?
}

model Profile {
  id     Int    @id @default(autoincrement())
  bio    String?
  userId Int    @unique
  user   User   @relation(fields: [userId], references: [id])
}
```

Yahan:

- User ke paas optional Profile hai.
- Profile ek User ke saath connected hai.
- `userId @unique` one-to-one relationship enforce karta hai.

### 10.2 One-to-Many Relationship

Example:

Ek user ke multiple posts ho sakte hain.

```prisma
model User {
  id    Int    @id @default(autoincrement())
  name  String
  posts Post[]
}

model Post {
  id       Int    @id @default(autoincrement())
  title    String
  authorId Int
  author   User   @relation(fields: [authorId], references: [id])
}
```

### 10.3 Many-to-Many Relationship

Example:

Ek student multiple courses join kar sakta hai aur ek course mein multiple students ho sakte hain.

```prisma
model Student {
  id      Int      @id @default(autoincrement())
  name    String
  courses Course[]
}

model Course {
  id       Int       @id @default(autoincrement())
  title    String
  students Student[]
}
```

Prisma implicit many-to-many relation ke liye junction table manage karta hai.

Agar junction table mein additional fields chahiye hon, to explicit relation model create karein.

Example:

```prisma
model Student {
  id          Int          @id @default(autoincrement())
  name        String
  enrollments Enrollment[]
}

model Course {
  id          Int          @id @default(autoincrement())
  title       String
  enrollments Enrollment[]
}

model Enrollment {
  studentId Int
  courseId  Int
  enrolledAt DateTime @default(now())

  student Student @relation(fields: [studentId], references: [id])
  course  Course  @relation(fields: [courseId], references: [id])

  @@id([studentId, courseId])
}
```

---

## 11. Prisma Migrations

Migration database structure mein changes manage karne ka system hai.

Jab Prisma schema mein new model ya field add karte hain to migration create karni hoti hai.

### Migration Create Karna

```bash
npx prisma migrate dev --name init
```

Is command se:

1. Schema changes detect hongi.
2. Migration SQL generate hogi.
3. Migration database par apply hogi.
4. Prisma Client generate hoga.

Folder structure:

```text
prisma/
│
├── schema.prisma
│
└── migrations/
    ├── 20261212090000_init/
    │   └── migration.sql
    │
    └── migration_lock.toml
```

### New Migration

Agar schema mein new field add ki:

```prisma
model User {
  id       Int     @id @default(autoincrement())
  name     String
  email    String  @unique
  phone    String?
}
```

Migration:

```bash
npx prisma migrate dev --name add_user_phone
```

### Production Migration

Production environment mein:

```bash
npx prisma migrate deploy
```

`migrate deploy` pending migrations apply karta hai.

Production mein `migrate dev` use nahi karna chahiye.

### Development vs Production

| Command | Purpose |
|---|---|
| `migrate dev` | Development migrations |
| `migrate deploy` | Production migrations |
| `migrate status` | Migration status |
| `migrate reset` | Development database reset |
| `migrate diff` | Schema differences |
| `db pull` | Existing database introspection |
| `db push` | Schema changes without migration history |

**Warning:** `migrate reset` database ka data delete kar sakta hai. Production mein is command ko use na karein.

MongoDB ke liye Prisma Migrate available nahi hai; MongoDB schema changes ke liye `db push` workflow use hota hai.

---

## 12. Prisma Client Generate Karna

Prisma Client schema ke according TypeScript query API generate karta hai.

Command:

```bash
npx prisma generate
```

Generated client ko application mein import kar sakte hain.

Example:

```ts
import { PrismaClient } from "../generated/prisma/client";
```

Schema change karne ke baad client regenerate karein.

---

## 13. Prisma Client Connection

Prisma 7 mein PostgreSQL driver adapter ke saath PrismaClient initialize karte hain.

File:

```text
src/lib/prisma.ts
```

```ts
import { PrismaClient } from "../generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const connectionString = process.env.DATABASE_URL;

if (!connectionString) {
  throw new Error("DATABASE_URL is not defined");
}

const adapter = new PrismaPg({
  connectionString,
});

export const prisma = new PrismaClient({
  adapter,
});
```

Development mein hot reload ki wajah se multiple Prisma Client instances create hone se bachne ke liye global singleton pattern use kar sakte hain.

```ts
import { PrismaClient } from "../generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

const connectionString = process.env.DATABASE_URL;

if (!connectionString) {
  throw new Error("DATABASE_URL is missing");
}

const adapter = new PrismaPg({
  connectionString,
});

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({ adapter });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

Is file ko application mein reuse karein.

---

## 14. CRUD Operations

CRUD ka full form:

- Create
- Read
- Update
- Delete

Prisma Client CRUD operations provide karta hai.

### 14.1 Create

New user create karna:

```ts
const user = await prisma.user.create({
  data: {
    name: "Hassan",
    email: "hassan@example.com",
  },
});
```

### Create Many

```ts
const users = await prisma.user.createMany({
  data: [
    {
      name: "Hassan",
      email: "hassan@example.com",
    },
    {
      name: "Ali",
      email: "ali@example.com",
    },
  ],
});
```

### 14.2 Read

All users:

```ts
const users = await prisma.user.findMany();
```

Single user:

```ts
const user = await prisma.user.findUnique({
  where: {
    id: 1,
  },
});
```

First matching record:

```ts
const user = await prisma.user.findFirst({
  where: {
    name: "Hassan",
  },
});
```

### 14.3 Update

```ts
const user = await prisma.user.update({
  where: {
    id: 1,
  },

  data: {
    name: "Hassan Butt",
  },
});
```

### Update Many

```ts
const result = await prisma.user.updateMany({
  where: {
    isActive: false,
  },

  data: {
    isActive: true,
  },
});
```

### 14.4 Delete

```ts
const user = await prisma.user.delete({
  where: {
    id: 1,
  },
});
```

### Delete Many

```ts
const result = await prisma.user.deleteMany({
  where: {
    isActive: false,
  },
});
```

### 14.5 Upsert

Upsert ka matlab hai:

- Record exist karta hai to update.
- Record exist nahi karta to create.

```ts
const user = await prisma.user.upsert({
  where: {
    email: "hassan@example.com",
  },

  update: {
    name: "Hassan Updated",
  },

  create: {
    name: "Hassan",
    email: "hassan@example.com",
  },
});
```

---

## 15. Filtering Data

Prisma filtering ke liye `where` property provide karta hai.

### Exact Match

```ts
const users = await prisma.user.findMany({
  where: {
    name: "Hassan",
  },
});
```

### Contains

```ts
const users = await prisma.user.findMany({
  where: {
    name: {
      contains: "Has",
    },
  },
});
```

### Starts With

```ts
const users = await prisma.user.findMany({
  where: {
    name: {
      startsWith: "Ha",
    },
  },
});
```

### Greater Than

```ts
const products = await prisma.product.findMany({
  where: {
    price: {
      gt: 100,
    },
  },
});
```

### Less Than

```ts
const products = await prisma.product.findMany({
  where: {
    price: {
      lt: 500,
    },
  },
});
```

### AND

```ts
const users = await prisma.user.findMany({
  where: {
    AND: [
      { isActive: true },
      { age: { gte: 18 } },
    ],
  },
});
```

### OR

```ts
const users = await prisma.user.findMany({
  where: {
    OR: [
      { name: "Hassan" },
      { name: "Ali" },
    ],
  },
});
```

### NOT

```ts
const users = await prisma.user.findMany({
  where: {
    NOT: {
      isActive: false,
    },
  },
});
```

---

## 16. Sorting and Pagination

### Sorting

Ascending:

```ts
const users = await prisma.user.findMany({
  orderBy: {
    createdAt: "asc",
  },
});
```

Descending:

```ts
const users = await prisma.user.findMany({
  orderBy: {
    createdAt: "desc",
  },
});
```

### Pagination

```ts
const users = await prisma.user.findMany({
  skip: 0,
  take: 10,
});
```

Dynamic pagination:

```ts
const page = 2;
const limit = 10;

const users = await prisma.user.findMany({
  skip: (page - 1) * limit,
  take: limit,
});
```

Total records:

```ts
const total = await prisma.user.count();
```

Complete pagination example:

```ts
const page = 1;
const limit = 10;

const [users, total] = await Promise.all([
  prisma.user.findMany({
    skip: (page - 1) * limit,
    take: limit,
    orderBy: {
      createdAt: "desc",
    },
  }),

  prisma.user.count(),
]);

return {
  data: users,
  pagination: {
    page,
    limit,
    total,
    totalPages: Math.ceil(total / limit),
  },
};
```

Large datasets ke liye cursor-based pagination consider karein.

---

## 17. Selecting Specific Fields

Kabhi kabhi complete record ki zaroorat nahi hoti.

`select` specific fields retrieve karta hai.

```ts
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true,
    email: true,
  },
});
```

Benefits:

- Unnecessary data transfer kam hota hai.
- Response size reduce hota hai.
- Sensitive fields expose hone se bach sakte hain.
- Query efficient ho sakti hai.

Passwords aur sensitive fields ko response mein include na karein.

---

## 18. Relations Query Karna

Agar User aur Post ke darmiyan relation hai to related records `include` se fetch kar sakte hain.

```ts
const users = await prisma.user.findMany({
  include: {
    posts: true,
  },
});
```

Specific relation fields:

```ts
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true,

    posts: {
      select: {
        id: true,
        title: true,
      },
    },
  },
});
```

### Nested Create

User ke saath post create karna:

```ts
const user = await prisma.user.create({
  data: {
    name: "Hassan",
    email: "hassan@example.com",

    posts: {
      create: {
        title: "Learning Prisma",
      },
    },
  },

  include: {
    posts: true,
  },
});
```

### Connect Existing Record

Existing user ko post ke saath connect karna:

```ts
const post = await prisma.post.create({
  data: {
    title: "Prisma Relations",

    author: {
      connect: {
        id: 1,
      },
    },
  },
});
```

### Disconnect

Optional relation ko disconnect karna:

```ts
await prisma.post.update({
  where: {
    id: 1,
  },

  data: {
    author: {
      disconnect: true,
    },
  },
});
```

---

## 19. Transactions

Transaction multiple database operations ko ek logical unit mein execute karti hai.

Agar transaction fail ho jaye to operations rollback ho sakte hain.

Example:

Bank transfer:

```text
Account A: -100
Account B: +100
```

Dono operations successfully complete hone chahiye.

### Sequential Transaction

```ts
const [user, profile] = await prisma.$transaction([
  prisma.user.create({
    data: {
      name: "Hassan",
      email: "hassan@example.com",
    },
  }),

  prisma.profile.create({
    data: {
      bio: "Developer",
      userId: 1,
    },
  }),
]);
```

Is example mein `userId: 1` hardcoded hai, is liye dependent operations ke liye yeh ideal implementation nahi hai.

### Interactive Transaction

```ts
const result = await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({
    data: {
      name: "Hassan",
      email: "hassan@example.com",
    },
  });

  const profile = await tx.profile.create({
    data: {
      bio: "Full Stack Developer",
      userId: user.id,
    },
  });

  return {
    user,
    profile,
  };
});
```

Interactive transaction mein previous query ka result next query mein use kar sakte hain.

---

## 20. Raw SQL Queries

Prisma Client common database operations provide karta hai.

Lekin kabhi complex SQL queries ki zaroorat hoti hai.

Prisma raw SQL support karta hai.

### $queryRaw

```ts
const users = await prisma.$queryRaw`
  SELECT * FROM "User"
  WHERE "isActive" = ${true}
`;
```

### $executeRaw

```ts
const result = await prisma.$executeRaw`
  UPDATE "User"
  SET "isActive" = ${false}
  WHERE id = ${1}
`;
```

**Security:** Tagged template queries mein user values ko parameterized rakhein. Untrusted input ko SQL string ke andar directly concatenate na karein.

---

## 21. Prisma Seeding

Seeding ka purpose database mein initial ya sample data insert karna hai.

Example:

```text
prisma/
│
├── schema.prisma
└── seed.ts
```

`prisma/seed.ts`:

```ts
import "dotenv/config";

import { PrismaClient } from "../src/generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL!,
});

const prisma = new PrismaClient({
  adapter,
});

async function main() {
  await prisma.user.createMany({
    data: [
      {
        name: "Hassan",
        email: "hassan@example.com",
      },
      {
        name: "Ali",
        email: "ali@example.com",
      },
    ],
    skipDuplicates: true,
  });
}

main()
  .catch((error) => {
    console.error(error);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

`prisma.config.ts` mein seed command configure karein:

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",

  migrations: {
    path: "prisma/migrations",

    seed: "tsx prisma/seed.ts",
  },

  datasource: {
    url: env("DATABASE_URL"),
  },
});
```

Seed command:

```bash
npx prisma db seed
```

---

## 22. Prisma Studio

Prisma Studio database ka graphical interface hai.

Is se:

- Tables view kar sakte hain.
- Records inspect kar sakte hain.
- New records create kar sakte hain.
- Existing records edit kar sakte hain.
- Records delete kar sakte hain.

Command:

```bash
npx prisma studio
```

Default interface usually browser mein open hota hai.

Prisma Studio development aur debugging ke liye useful hai.

Production database par access carefully control karein.

---

## 23. Prisma Middleware and Extensions

Prisma Client Extensions custom functionality add karne ke liye use hoti hain.

Example:

```ts
const extendedPrisma = prisma.$extends({
  query: {
    user: {
      async findMany({ args, query }) {
        console.log("Fetching users");

        return query(args);
      },
    },
  },
});
```

Extensions ke possible use cases:

- Query logging
- Custom query behavior
- Reusable business rules
- Soft-delete patterns
- Custom model methods

Note: Prisma ke older `$use` middleware approach ko newer versions mein replace/deprecate kiya gaya hai. Current projects mein Client Extensions prefer karein.

---

## 24. Soft Delete

Soft delete ka matlab record ko permanently delete karne ke bajaye inactive ya deleted mark karna hai.

Schema:

```prisma
model User {
  id        Int       @id @default(autoincrement())
  name      String
  email     String    @unique
  deletedAt DateTime?
}
```

Soft delete:

```ts
await prisma.user.update({
  where: {
    id: 1,
  },

  data: {
    deletedAt: new Date(),
  },
});
```

Active users:

```ts
const users = await prisma.user.findMany({
  where: {
    deletedAt: null,
  },
});
```

Soft delete useful hai jab deleted records future mein recover karne hon.

---

## 25. Database Indexing

Index database queries ko efficient banane mein help karta hai.

Example:

```prisma
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique

  @@index([name])
}
```

Composite index:

```prisma
model Product {
  id       Int    @id @default(autoincrement())
  category String
  price    Float

  @@index([category, price])
}
```

Indexing ke benefits:

- Search performance improve ho sakti hai.
- Filtering faster ho sakti hai.
- Sorting operations optimize ho sakte hain.

Har field par index create nahi karna chahiye. Indexes extra storage use karte hain aur writes ko slow kar sakte hain.

---

## 26. Prisma Error Handling

Prisma different database errors throw kar sakta hai.

Example:

```ts
import { Prisma } from "../generated/prisma/client";

try {
  const user = await prisma.user.create({
    data: {
      name: "Hassan",
      email: "hassan@example.com",
    },
  });
} catch (error) {
  if (
    error instanceof Prisma.PrismaClientKnownRequestError
  ) {
    if (error.code === "P2002") {
      console.log("Unique constraint failed");
    }
  }

  throw error;
}
```

### Important Error Codes

| Error Code | Meaning |
|---|---|
| P2000 | Value too long |
| P2002 | Unique constraint violation |
| P2003 | Foreign key constraint failed |
| P2025 | Required record not found |
| P1001 | Database server unreachable |
| P1002 | Database server timeout |

Error handling centralized rakhna better hota hai.

---

## 27. Prisma with Hono.js

Prisma ko Hono backend ke saath use kar sakte hain.

Project structure:

```text
src/
│
├── config/
│   └── database.ts
│
├── modules/
│   └── users/
│       ├── user.routes.ts
│       ├── user.controller.ts
│       ├── user.service.ts
│       └── user.schema.ts
│
├── generated/
│   └── prisma/
│
├── lib/
│   └── prisma.ts
│
├── app.ts
└── index.ts
│
prisma/
└── schema.prisma
```

### Database Connection

`src/lib/prisma.ts`:

```ts
import { PrismaClient } from "../generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL!,
});

export const prisma = new PrismaClient({
  adapter,
});
```

### User Service

`user.service.ts`:

```ts
import { prisma } from "../../lib/prisma";

export const getAllUsers = async () => {
  return prisma.user.findMany();
};

export const createUser = async (
  name: string,
  email: string
) => {
  return prisma.user.create({
    data: {
      name,
      email,
    },
  });
};
```

### User Routes

`user.routes.ts`:

```ts
import { Hono } from "hono";
import {
  getAllUsers,
  createUser,
} from "./user.service";

const userRoutes = new Hono();

userRoutes.get("/", async (c) => {
  const users = await getAllUsers();

  return c.json({
    success: true,
    data: users,
  });
});

userRoutes.post("/", async (c) => {
  const body = await c.req.json();

  const user = await createUser(
    body.name,
    body.email
  );

  return c.json({
    success: true,
    message: "User created successfully",
    data: user,
  }, 201);
});

export default userRoutes;
```

### Main App

`app.ts`:

```ts
import { Hono } from "hono";
import userRoutes from "./modules/users/user.routes";

const app = new Hono();

app.route("/api/users", userRoutes);

export default app;
```

Yeh basic demonstration hai. Production implementation mein Zod validation, authentication, centralized error handling aur proper dependency management add karein.

**Note:** Prisma 7 ka standard PostgreSQL driver adapter Node.js applications ke liye hai. Cloudflare Workers jaise Edge environments mein runtime-compatible database adapter ya supported connection solution select karna zaroori hai.

---

## 28. Prisma with PostgreSQL vs Raw SQL

| Feature | Prisma ORM | Raw SQL |
|---|---|---|
| Query writing | TypeScript API | SQL |
| Type Safety | Generated types | Manually managed |
| Autocomplete | Yes | Editor/tool dependent |
| Migrations | Prisma Migrate | Manual/tool based |
| Complex queries | Sometimes raw SQL required | Full SQL control |
| Development speed | Usually faster | Depends on complexity |
| Database abstraction | Higher | Lower |

Prisma productivity aur type safety improve karta hai, lekin SQL knowledge phir bhi important hai.

---

## 29. Prisma Performance Optimization

Production application mein database performance important hoti hai.

Recommended practices:

### 1. Select Required Fields

```ts
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true,
  },
});
```

### 2. Use Pagination

```ts
const users = await prisma.user.findMany({
  skip: 0,
  take: 20,
});
```

### 3. Add Appropriate Indexes

Frequently queried fields par indexes consider karein.

### 4. Avoid N+1 Queries

Har user ke liye separate posts query execute karne ke bajaye relation query ya optimized batching use karein.

### 5. Reuse Prisma Client

Har request par new PrismaClient create na karein.

### 6. Use Transactions

Related database operations ko transaction mein execute karein.

### 7. Monitor Query Performance

Slow queries identify karne ke liye query logging aur database monitoring use karein.

### 8. Connection Pooling

Production mein database connection limits ko consider karein. Serverless applications mein connection pooling ya suitable database proxy use karein.

---

## 30. Prisma CLI Commands

| Command | Purpose |
|---|---|
| `npx prisma init` | Prisma initialize |
| `npx prisma generate` | Prisma Client generate |
| `npx prisma migrate dev` | Development migration |
| `npx prisma migrate deploy` | Production migration |
| `npx prisma migrate status` | Migration status |
| `npx prisma migrate reset` | Development database reset |
| `npx prisma db push` | Schema changes apply without migrations |
| `npx prisma db pull` | Database schema introspection |
| `npx prisma db seed` | Seed database |
| `npx prisma studio` | Visual database interface |
| `npx prisma validate` | Schema validation |
| `npx prisma format` | Schema formatting |
| `npx prisma version` | Prisma version |

---

## 31. Recommended Production Project Structure

```text
backend/
│
├── prisma/
│   ├── schema.prisma
│   ├── seed.ts
│   └── migrations/
│
├── src/
│   │
│   ├── config/
│   │   ├── env.ts
│   │   └── database.ts
│   │
│   ├── lib/
│   │   └── prisma.ts
│   │
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.routes.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   └── auth.schema.ts
│   │   │
│   │   ├── users/
│   │   │   ├── user.routes.ts
│   │   │   ├── user.controller.ts
│   │   │   ├── user.service.ts
│   │   │   ├── user.repository.ts
│   │   │   └── user.schema.ts
│   │   │
│   │   └── products/
│   │       ├── product.routes.ts
│   │       ├── product.controller.ts
│   │       ├── product.service.ts
│   │       ├── product.repository.ts
│   │       └── product.schema.ts
│   │
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   └── error.middleware.ts
│   │
│   ├── utils/
│   │   ├── response.ts
│   │   └── pagination.ts
│   │
│   ├── generated/
│   │   └── prisma/
│   │
│   ├── app.ts
│   └── index.ts
│
├── prisma.config.ts
├── .env
├── .gitignore
├── package.json
└── tsconfig.json
```

---

## 32. Common Prisma Mistakes

### Mistake 1: Prisma Client Generate Na Karna

Schema change ke baad client regenerate karein:

```bash
npx prisma generate
```

### Mistake 2: Production Mein Migrate Dev Use Karna

Production mein:

```bash
npx prisma migrate deploy
```

### Mistake 3: Har Request Par New Client Create Karna

Shared Prisma Client instance reuse karein.

### Mistake 4: Database Credentials Expose Karna

`.env` ko GitHub par upload na karein.

### Mistake 5: Relations Properly Define Na Karna

Foreign keys aur relation constraints ko samajh kar define karein.

### Mistake 6: Har Field Par Index Lagana

Indexes sirf query patterns aur performance requirements ke according add karein.

### Mistake 7: Database Errors Ignore Karna

Unique constraint aur foreign key errors ko properly handle karein.

---

## 33. Prisma ORM Learning Roadmap

Prisma seekhne ke liye is sequence mein topics cover karein:

### Beginner Level

1. ORM Concepts
2. Prisma Installation
3. Prisma Initialization
4. Database Connection
5. Prisma Schema
6. Models
7. Field Types
8. Attributes
9. Prisma Client
10. CRUD Operations

### Intermediate Level

11. One-to-One Relations
12. One-to-Many Relations
13. Many-to-Many Relations
14. Filtering
15. Sorting
16. Pagination
17. Nested Queries
18. Nested Writes
19. Migrations
20. Seeding
21. Prisma Studio
22. Transactions

### Advanced Level

23. Raw SQL
24. Client Extensions
25. Error Handling
26. Indexing
27. Query Optimization
28. Connection Pooling
29. Production Migrations
30. Database Introspection
31. Soft Delete
32. Performance Monitoring
33. Prisma with Hono
34. Prisma with Next.js
35. Prisma with REST APIs

---

## 34. Practice Projects

### Beginner Projects

- Student Management System
- Todo Application
- Notes Application
- User Management API

### Intermediate Projects

- Blog Management System
- Inventory Management System
- Product Management API
- Authentication System

### Advanced Projects

- E-commerce Backend
- Food Ordering Backend
- Multi-Vendor Marketplace
- SaaS Management Platform
- Multi-Tenant Application

---

## 35. Official Documentation

Prisma seekhne ke liye official resources:

| Resource | Documentation |
|---|---|
| Prisma ORM | https://www.prisma.io/docs/orm |
| Prisma 7 Docs | https://www.prisma.io/docs/orm/v7 |
| Prisma Schema | https://www.prisma.io/docs/orm/prisma-schema |
| Prisma Client | https://www.prisma.io/docs/orm/prisma-client |
| Prisma Migrate | https://www.prisma.io/docs/orm/prisma-migrate |
| Prisma Relations | https://www.prisma.io/docs/orm/prisma-schema/data-model/relations |
| Prisma Studio | https://www.prisma.io/studio |
| Prisma GitHub | https://github.com/prisma/prisma |

---

## Conclusion

Prisma ORM modern TypeScript backend development ke liye powerful database toolkit hai.

Iski madad se aap:

- Database models define kar sakte hain.
- Type-safe queries execute kar sakte hain.
- CRUD operations perform kar sakte hain.
- Database relations manage kar sakte hain.
- Migrations create aur manage kar sakte hain.
- Transactions implement kar sakte hain.
- Production database performance optimize kar sakte hain.

### Recommended Backend Stack

```text
Backend:
Node.js / Hono.js

Language:
TypeScript

ORM:
Prisma

Database:
PostgreSQL

Validation:
Zod

Authentication:
JWT / Session

API:
REST APIs

Testing:
Vitest

API Testing:
Postman / Bruno

Deployment:
Docker / VPS / Cloud
```

**Final Recommendation:** Prisma ke saath PostgreSQL aur TypeScript par strong grip banayein. Saath SQL, database relationships, indexes aur transactions bhi seekhein, kyun ke ORM use karne ke bawajood SQL ki understanding backend development ke liye bohat important hai.