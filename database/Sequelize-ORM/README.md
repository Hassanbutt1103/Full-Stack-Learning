# Sequelize ORM — Complete Learning Guide

## 1. Sequelize ORM Kya Hai?

Sequelize ek promise-based ORM (Object-Relational Mapping) hai jo Node.js applications ko relational databases ke saath communicate karne mein help karta hai.

ORM application code aur database ke darmiyan ek abstraction layer provide karta hai.

Normally SQL query se data fetch karte hain:

```sql
SELECT * FROM Users WHERE id = 1;
```

Sequelize ke through same operation JavaScript mein kar sakte hain:

```js
const user = await User.findByPk(1);
```

Sequelize automatically SQL queries generate karta hai aur database se data retrieve karta hai.

### Sequelize Ke Main Features

- Database Models
- CRUD Operations
- Database Relationships
- Data Validation
- Transactions
- Migrations
- Hooks
- Eager Loading
- Lazy Loading
- Query Filtering
- Pagination
- Raw SQL Queries
- Connection Pooling
- Soft Deletes
- TypeScript Support

---

## 2. Sequelize Kaise Work Karta Hai?

Sequelize application aur relational database ke darmiyan communication layer provide karta hai.

```text
React / React Native / Next.js
              |
              v
         Backend API
        (Node.js/Hono)
              |
              v
          Sequelize
              |
       +------+------+
       |             |
       v             v
     Models       Database
       |             |
       v             v
   SQL Queries   PostgreSQL
       |             |
       +------+------+
              |
              v
         Query Results
              |
              v
          Backend API
              |
              v
           Frontend
```

Example workflow:

1. Frontend API request send karta hai.
2. Backend request receive karta hai.
3. Controller Sequelize model ko call karta hai.
4. Sequelize SQL query generate karta hai.
5. Database query execute karta hai.
6. Results backend ko return hote hain.
7. Backend JSON response frontend ko send karta hai.

---

## 3. Supported Databases

Sequelize multiple relational databases support karta hai.

| Database | Dialect |
|---|---|
| PostgreSQL | `postgres` |
| MySQL | `mysql` |
| MariaDB | `mariadb` |
| SQLite | `sqlite` |
| Microsoft SQL Server | `mssql` |
| IBM Db2 | `db2` |
| Snowflake | `snowflake` |
| Oracle | `oracle` |

Database ke according appropriate driver install karna hota hai.

Official documentation:

https://sequelize.org/docs/v6/

---

## 4. Sequelize Installation

Example ke liye hum PostgreSQL aur Sequelize v6 use karenge.

### Step 1: Project Create Karein

```bash
mkdir sequelize-learning
cd sequelize-learning

npm init -y
```

### Step 2: Sequelize Install Karein

```bash
npm install sequelize@6
```

PostgreSQL driver install karein:

```bash
npm install pg pg-hstore
```

TypeScript project ke liye:

```bash
npm install -D typescript tsx @types/node
```

TypeScript initialize karein:

```bash
npx tsc --init
```

Environment variables ke liye:

```bash
npm install dotenv
```

### Step 3: Sequelize CLI Install Karein

Migrations aur seeders manage karne ke liye:

```bash
npm install -D sequelize-cli
```

**Note:** Sequelize CLI v6 workflow ke saath use hoti hai. TypeScript projects mein CLI configuration aur TypeScript migration execution ke liye additional setup ki zaroorat ho sakti hai.

---

## 5. Database Connection

Sequelize ko database ke saath connect karne ke liye Sequelize instance create karna hota hai.

### PostgreSQL Database

Example database:

```sql
CREATE DATABASE sequelize_learning;
```

`.env` file:

```env
DB_NAME=sequelize_learning
DB_USER=postgres
DB_PASSWORD=password
DB_HOST=localhost
DB_PORT=5432
DB_DIALECT=postgres
```

### Sequelize Connection

File:

```text
src/config/database.ts
```

```ts
import "dotenv/config";

import { Sequelize } from "sequelize";

export const sequelize = new Sequelize(
  process.env.DB_NAME!,
  process.env.DB_USER!,
  process.env.DB_PASSWORD!,
  {
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),
    dialect: "postgres",

    logging: false,

    pool: {
      max: 10,
      min: 0,
      acquire: 30000,
      idle: 10000,
    },
  }
);
```

### Database Connection Test

```ts
import { sequelize } from "./config/database";

async function connectDatabase() {
  try {
    await sequelize.authenticate();

    console.log("Database connected successfully");
  } catch (error) {
    console.error("Database connection failed:", error);
  }
}

connectDatabase();
```

`authenticate()` database connection verify karta hai.

---

## 6. Sequelize Models

Model database table ko represent karta hai.

Example:

```text
User Model
    |
    v
Users Table
```

Sequelize mein models define karne ke do common methods hain:

1. `sequelize.define()`
2. `Model.init()`

### Method 1: sequelize.define()

```ts
import { DataTypes } from "sequelize";
import { sequelize } from "../config/database";

export const User = sequelize.define("User", {
  name: {
    type: DataTypes.STRING,
    allowNull: false,
  },

  email: {
    type: DataTypes.STRING,
    allowNull: false,
    unique: true,
  },

  age: {
    type: DataTypes.INTEGER,
  },
});
```

### Method 2: Model.init()

TypeScript applications mein class-based models useful hote hain.

```ts
import {
  Model,
  DataTypes,
  InferAttributes,
  InferCreationAttributes,
  CreationOptional,
} from "sequelize";

import { sequelize } from "../config/database";

export class User extends Model<
  InferAttributes<User>,
  InferCreationAttributes<User>
> {
  declare id: CreationOptional<number>;

  declare name: string;

  declare email: string;

  declare createdAt: CreationOptional<Date>;

  declare updatedAt: CreationOptional<Date>;
}

User.init(
  {
    id: {
      type: DataTypes.INTEGER,
      autoIncrement: true,
      primaryKey: true,
    },

    name: {
      type: DataTypes.STRING,
      allowNull: false,
    },

    email: {
      type: DataTypes.STRING,
      allowNull: false,
      unique: true,
    },

    createdAt: DataTypes.DATE,

    updatedAt: DataTypes.DATE,
  },

  {
    sequelize,
    modelName: "User",
    tableName: "users",
    timestamps: true,
  }
);
```

---

## 7. Sequelize Data Types

Sequelize different data types provide karta hai.

| Data Type | Description |
|---|---|
| `STRING` | Short text |
| `TEXT` | Long text |
| `INTEGER` | Integer |
| `BIGINT` | Large integer |
| `FLOAT` | Floating point |
| `DOUBLE` | Double precision |
| `DECIMAL` | Precise decimal |
| `BOOLEAN` | True/False |
| `DATE` | Date and time |
| `DATEONLY` | Date only |
| `JSON` | JSON data |
| `JSONB` | PostgreSQL JSONB |
| `UUID` | UUID identifier |
| `ENUM` | Predefined values |
| `BLOB` | Binary data |

Example:

```ts
import { DataTypes } from "sequelize";

const Product = sequelize.define("Product", {
  name: {
    type: DataTypes.STRING,
    allowNull: false,
  },

  description: {
    type: DataTypes.TEXT,
  },

  price: {
    type: DataTypes.DECIMAL(10, 2),
    allowNull: false,
  },

  isActive: {
    type: DataTypes.BOOLEAN,
    defaultValue: true,
  },

  metadata: {
    type: DataTypes.JSONB,
  },
});
```

Financial values ke liye `DECIMAL` useful hai kyun ke floating-point calculations precision issues create kar sakti hain.

---

## 8. Model Attributes and Options

Sequelize model fields ke liye different properties provide karta hai.

### primaryKey

```ts
id: {
  type: DataTypes.INTEGER,
  primaryKey: true,
  autoIncrement: true,
}
```

### allowNull

```ts
name: {
  type: DataTypes.STRING,
  allowNull: false,
}
```

### unique

```ts
email: {
  type: DataTypes.STRING,
  unique: true,
}
```

### defaultValue

```ts
status: {
  type: DataTypes.STRING,
  defaultValue: "active",
}
```

### autoIncrement

```ts
id: {
  type: DataTypes.INTEGER,
  autoIncrement: true,
}
```

### Model Options

```ts
{
  sequelize,
  modelName: "User",
  tableName: "users",
  timestamps: true,
  paranoid: false,
  underscored: true,
}
```

| Option | Purpose |
|---|---|
| `modelName` | Model ka naam |
| `tableName` | Database table ka naam |
| `timestamps` | createdAt aur updatedAt |
| `paranoid` | Soft delete |
| `underscored` | snake_case columns |
| `freezeTableName` | Automatic pluralization disable |
| `indexes` | Database indexes |

---

## 9. Table Synchronization

Sequelize models ko database tables ke saath synchronize kar sakta hai.

### Sync

```ts
await sequelize.sync();
```

Agar table exist nahi karti to create ho jayegi.

### Force Sync

```ts
await sequelize.sync({
  force: true,
});
```

Existing tables drop karke dobara create karta hai.

**Warning:** Is se existing data delete ho sakta hai.

### Alter Sync

```ts
await sequelize.sync({
  alter: true,
});
```

Existing table ko model definitions ke mutabiq change karne ki koshish karta hai.

Development ke liye useful ho sakta hai, lekin production mein migrations prefer karein.

---

## 10. CRUD Operations

CRUD ka matlab:

- Create
- Read
- Update
- Delete

### 10.1 Create

New user create karna:

```ts
const user = await User.create({
  name: "Hassan",
  email: "hassan@example.com",
});
```

### Build and Save

```ts
const user = User.build({
  name: "Hassan",
  email: "hassan@example.com",
});

await user.save();
```

`build()` instance create karta hai, jab ke `save()` database mein persist karta hai.

### 10.2 Read

All users:

```ts
const users = await User.findAll();
```

Single record by primary key:

```ts
const user = await User.findByPk(1);
```

First matching record:

```ts
const user = await User.findOne({
  where: {
    email: "hassan@example.com",
  },
});
```

Record count:

```ts
const total = await User.count();
```

### 10.3 Update

Single record update:

```ts
const user = await User.findByPk(1);

if (user) {
  user.name = "Hassan Butt";

  await user.save();
}
```

Direct update:

```ts
await User.update(
  {
    name: "Hassan Butt",
  },
  {
    where: {
      id: 1,
    },
  }
);
```

### 10.4 Delete

```ts
const user = await User.findByPk(1);

if (user) {
  await user.destroy();
}
```

Direct delete:

```ts
await User.destroy({
  where: {
    id: 1,
  },
});
```

### 10.5 Upsert

Record exist karta hai to update, warna create:

```ts
await User.upsert({
  name: "Hassan",
  email: "hassan@example.com",
});
```

---

## 11. Filtering Data

Sequelize filtering ke liye `where` option aur operators provide karta hai.

### Exact Match

```ts
const users = await User.findAll({
  where: {
    name: "Hassan",
  },
});
```

### Greater Than

```ts
import { Op } from "sequelize";

const products = await Product.findAll({
  where: {
    price: {
      [Op.gt]: 100,
    },
  },
});
```

### Less Than

```ts
const products = await Product.findAll({
  where: {
    price: {
      [Op.lt]: 500,
    },
  },
});
```

### Greater Than or Equal

```ts
const users = await User.findAll({
  where: {
    age: {
      [Op.gte]: 18,
    },
  },
});
```

### IN Operator

```ts
const users = await User.findAll({
  where: {
    id: {
      [Op.in]: [1, 2, 3],
    },
  },
});
```

### LIKE Search

```ts
const users = await User.findAll({
  where: {
    name: {
      [Op.like]: "%Has%",
    },
  },
});
```

### AND

```ts
const users = await User.findAll({
  where: {
    [Op.and]: [
      { age: { [Op.gte]: 18 } },
      { status: "active" },
    ],
  },
});
```

### OR

```ts
const users = await User.findAll({
  where: {
    [Op.or]: [
      { name: "Hassan" },
      { name: "Ali" },
    ],
  },
});
```

### NOT

```ts
const users = await User.findAll({
  where: {
    status: {
      [Op.not]: "inactive",
    },
  },
});
```

---

## 12. Selecting Specific Columns

Kabhi complete record fetch karne ki zaroorat nahi hoti.

`attributes` specific fields retrieve karta hai.

```ts
const users = await User.findAll({
  attributes: [
    "id",
    "name",
    "email",
  ],
});
```

Exclude fields:

```ts
const users = await User.findAll({
  attributes: {
    exclude: ["password"],
  },
});
```

Sensitive fields ko API response mein expose nahi karna chahiye.

---

## 13. Sorting and Pagination

### Sorting

Ascending:

```ts
const users = await User.findAll({
  order: [
    ["createdAt", "ASC"],
  ],
});
```

Descending:

```ts
const users = await User.findAll({
  order: [
    ["createdAt", "DESC"],
  ],
});
```

### Limit

```ts
const users = await User.findAll({
  limit: 10,
});
```

### Offset

```ts
const users = await User.findAll({
  offset: 10,
  limit: 10,
});
```

### Complete Pagination Example

```ts
const page = 1;
const limit = 10;

const { rows, count } = await User.findAndCountAll({
  offset: (page - 1) * limit,
  limit,

  order: [
    ["createdAt", "DESC"],
  ],
});

return {
  data: rows,

  pagination: {
    page,
    limit,
    total: count,
    totalPages: Math.ceil(count / limit),
  },
};
```

Large datasets ke liye cursor-based pagination bhi consider kar sakte hain.

---

## 14. Sequelize Associations

Associations models ke darmiyan relationships define karti hain.

Sequelize 4 main association methods provide karta hai:

1. `hasOne`
2. `belongsTo`
3. `hasMany`
4. `belongsToMany`

### 14.1 One-to-One

Example:

Ek user ka ek profile ho sakta hai.

```ts
User.hasOne(Profile, {
  foreignKey: "userId",
});

Profile.belongsTo(User, {
  foreignKey: "userId",
});
```

Profile model:

```ts
const Profile = sequelize.define("Profile", {
  bio: {
    type: DataTypes.TEXT,
  },

  userId: {
    type: DataTypes.INTEGER,
    unique: true,
  },
});
```

### 14.2 One-to-Many

Example:

Ek user ke multiple posts ho sakte hain.

```ts
User.hasMany(Post, {
  foreignKey: "userId",
});

Post.belongsTo(User, {
  foreignKey: "userId",
});
```

### 14.3 Many-to-Many

Example:

Ek student multiple courses join kar sakta hai.

```ts
Student.belongsToMany(Course, {
  through: "StudentCourses",
});

Course.belongsToMany(Student, {
  through: "StudentCourses",
});
```

Sequelize automatically junction table manage karta hai.

### Explicit Junction Model

Agar junction table mein additional fields chahiye hon:

```ts
const Enrollment = sequelize.define("Enrollment", {
  enrolledAt: {
    type: DataTypes.DATE,
    defaultValue: DataTypes.NOW,
  },
});

Student.belongsToMany(Course, {
  through: Enrollment,
});

Course.belongsToMany(Student, {
  through: Enrollment,
});
```

---

## 15. Eager Loading

Eager Loading ka matlab related records ko main query ke saath fetch karna hai.

Example:

```ts
const users = await User.findAll({
  include: Post,
});
```

Specific fields:

```ts
const users = await User.findAll({
  attributes: ["id", "name"],

  include: [
    {
      model: Post,
      attributes: ["id", "title"],
    },
  ],
});
```

Alias use karna:

```ts
User.hasMany(Post, {
  as: "posts",
  foreignKey: "userId",
});

const users = await User.findAll({
  include: [
    {
      model: Post,
      as: "posts",
    },
  ],
});
```

Eager loading unnecessary repeated database queries se bachne mein help kar sakti hai.

---

## 16. Lazy Loading

Lazy loading mein related records tab fetch hote hain jab unki zaroorat ho.

Example:

```ts
const user = await User.findByPk(1);

if (user) {
  const posts = await user.getPosts();
}
```

Agar association define ki gayi ho to Sequelize instance par association methods generate karta hai.

Eager aur lazy loading dono ke apne use cases hain.

---

## 17. Validations and Constraints

Sequelize validation aur database constraints support karta hai.

### allowNull

```ts
name: {
  type: DataTypes.STRING,
  allowNull: false,
}
```

### Unique

```ts
email: {
  type: DataTypes.STRING,
  unique: true,
}
```

### Length Validation

```ts
name: {
  type: DataTypes.STRING,

  validate: {
    len: [3, 50],
  },
}
```

### Email Validation

```ts
email: {
  type: DataTypes.STRING,

  validate: {
    isEmail: true,
  },
}
```

### Minimum and Maximum

```ts
age: {
  type: DataTypes.INTEGER,

  validate: {
    min: 18,
    max: 100,
  },
}
```

**Important difference:**

- Validation application level par data check karti hai.
- Constraint database level par integrity enforce karta hai.

API input validation ke liye Zod ya Joi bhi use kar sakte hain.

---

## 18. Transactions

Transaction multiple database operations ko ek logical unit mein execute karti hai.

Agar koi operation fail ho jaye to transaction rollback ho sakti hai.

Example: Bank transfer.

```text
Account A: -100
Account B: +100
```

Dono operations successful hone chahiye.

### Managed Transaction

```ts
await sequelize.transaction(async (transaction) => {
  await Account.decrement("balance", {
    by: 100,

    where: {
      id: 1,
    },

    transaction,
  });

  await Account.increment("balance", {
    by: 100,

    where: {
      id: 2,
    },

    transaction,
  });
});
```

Sequelize callback successfully complete hone par commit aur error throw hone par rollback automatically karta hai.

### Unmanaged Transaction

```ts
const transaction = await sequelize.transaction();

try {
  await User.create(
    {
      name: "Hassan",
      email: "hassan@example.com",
    },
    {
      transaction,
    }
  );

  await transaction.commit();

} catch (error) {
  await transaction.rollback();

  throw error;
}
```

Production applications mein related database operations ke liye transactions important hain.

---

## 19. Hooks

Hooks model lifecycle events ke waqt execute hote hain.

Example:

- Before Create
- After Create
- Before Update
- After Update
- Before Destroy
- After Destroy

### Before Create

```ts
User.beforeCreate(async (user) => {
  console.log("Creating user:", user.name);
});
```

### After Create

```ts
User.afterCreate(async (user) => {
  console.log("User created:", user.id);
});
```

### Before Update

```ts
User.beforeUpdate(async (user) => {
  console.log("Updating user:", user.id);
});
```

### Model-Level Hooks

```ts
User.init(
  {
    name: DataTypes.STRING,
    email: DataTypes.STRING,
  },
  {
    sequelize,

    hooks: {
      beforeCreate: async (user) => {
        console.log("Before user creation");
      },
    },
  }
);
```

Hooks ke use cases:

- Password hashing
- Audit logging
- Data normalization
- Notifications
- Lifecycle automation

Password hashing ke liye hooks use karte waqt ensure karein ke password update ke har relevant path par hashing execute ho.

---

## 20. Soft Delete

Soft delete ka matlab record permanently delete karne ke bajaye deleted mark karna hai.

Sequelize `paranoid` option provide karta hai.

Model:

```ts
const User = sequelize.define(
  "User",
  {
    name: DataTypes.STRING,
    email: DataTypes.STRING,
  },
  {
    paranoid: true,
    timestamps: true,
  }
);
```

Delete:

```ts
await User.destroy({
  where: {
    id: 1,
  },
});
```

Sequelize `deletedAt` timestamp set karta hai.

Default query deleted records return nahi karti:

```ts
const users = await User.findAll();
```

Deleted records bhi fetch karna:

```ts
const users = await User.findAll({
  paranoid: false,
});
```

Restore:

```ts
await User.restore({
  where: {
    id: 1,
  },
});
```

---

## 21. Database Migrations

Migrations database schema changes ko version control ki tarah manage karti hain.

Example:

```text
Initial Database
       |
       v
Create Users Table
       |
       v
Add Email Column
       |
       v
Add Phone Column
```

### Sequelize CLI Initialize

```bash
npx sequelize-cli init
```

Folders:

```text
project/
│
├── config/
├── models/
├── migrations/
└── seeders/
```

### Generate Model and Migration

```bash
npx sequelize-cli model:generate \
  --name User \
  --attributes name:string,email:string
```

### Run Migrations

```bash
npx sequelize-cli db:migrate
```

### Undo Last Migration

```bash
npx sequelize-cli db:migrate:undo
```

### Undo All Migrations

```bash
npx sequelize-cli db:migrate:undo:all
```

Production database par migration undo karne se pehle backup aur rollback impact evaluate karein.

### Migration File Example

```js
"use strict";

module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.createTable("Users", {
      id: {
        type: Sequelize.INTEGER,
        autoIncrement: true,
        primaryKey: true,
        allowNull: false,
      },

      name: {
        type: Sequelize.STRING,
        allowNull: false,
      },

      email: {
        type: Sequelize.STRING,
        allowNull: false,
        unique: true,
      },

      createdAt: {
        type: Sequelize.DATE,
        allowNull: false,
      },

      updatedAt: {
        type: Sequelize.DATE,
        allowNull: false,
      },
    });
  },

  async down(queryInterface) {
    await queryInterface.dropTable("Users");
  },
};
```

`up()` database ko new state mein le jata hai.

`down()` migration ko reverse karta hai.

---

## 22. Seeders

Seeders database mein initial ya sample data insert karne ke liye use hote hain.

### Generate Seeder

```bash
npx sequelize-cli seed:generate --name demo-users
```

Seeder example:

```js
"use strict";

module.exports = {
  async up(queryInterface) {
    await queryInterface.bulkInsert("Users", [
      {
        name: "Hassan",
        email: "hassan@example.com",
        createdAt: new Date(),
        updatedAt: new Date(),
      },
      {
        name: "Ali",
        email: "ali@example.com",
        createdAt: new Date(),
        updatedAt: new Date(),
      },
    ]);
  },

  async down(queryInterface) {
    await queryInterface.bulkDelete("Users", null, {});
  },
};
```

Run:

```bash
npx sequelize-cli db:seed:all
```

Undo:

```bash
npx sequelize-cli db:seed:undo:all
```

---

## 23. Raw SQL Queries

Sequelize ORM methods ke saath raw SQL queries bhi support karta hai.

### SELECT Query

```ts
import { QueryTypes } from "sequelize";

const users = await sequelize.query(
  "SELECT * FROM users WHERE id = :id",
  {
    replacements: {
      id: 1,
    },

    type: QueryTypes.SELECT,
  }
);
```

### INSERT / UPDATE Query

```ts
await sequelize.query(
  "UPDATE users SET name = :name WHERE id = :id",
  {
    replacements: {
      name: "Hassan Butt",
      id: 1,
    },
  }
);
```

Untrusted input ko SQL string ke andar concatenate na karein. Bind parameters ya replacements use karein.

---

## 24. Database Indexing

Indexes database queries ko optimize karne mein help karte hain.

Example:

```ts
const User = sequelize.define(
  "User",
  {
    name: DataTypes.STRING,
    email: DataTypes.STRING,
  },
  {
    indexes: [
      {
        unique: true,
        fields: ["email"],
      },
      {
        fields: ["name"],
      },
    ],
  }
);
```

Composite index:

```ts
indexes: [
  {
    fields: ["status", "createdAt"],
  },
]
```

Benefits:

- Filtering performance improve ho sakti hai.
- Search faster ho sakti hai.
- Sorting optimize ho sakti hai.

Har column par index create nahi karna chahiye. Indexes storage use karte hain aur write operations ko slow kar sakte hain.

---

## 25. Connection Pooling

Connection pooling database connections ko reuse karta hai.

Example:

```ts
const sequelize = new Sequelize(
  process.env.DB_NAME!,
  process.env.DB_USER!,
  process.env.DB_PASSWORD!,
  {
    host: process.env.DB_HOST,
    dialect: "postgres",

    pool: {
      max: 10,
      min: 0,
      acquire: 30000,
      idle: 10000,
    },
  }
);
```

| Option | Purpose |
|---|---|
| `max` | Maximum connections |
| `min` | Minimum connections |
| `acquire` | Connection lene ka maximum wait |
| `idle` | Idle connection release time |

Production mein database ki connection limit aur application instances ki total connections consider karein.

---

## 26. Error Handling

Sequelize different database aur validation errors provide karta hai.

Example:

```ts
import {
  UniqueConstraintError,
  ValidationError,
  ForeignKeyConstraintError,
} from "sequelize";

try {
  await User.create({
    name: "Hassan",
    email: "hassan@example.com",
  });

} catch (error) {
  if (error instanceof UniqueConstraintError) {
    console.log("Email already exists");

  } else if (error instanceof ValidationError) {
    console.log("Validation failed");

  } else if (error instanceof ForeignKeyConstraintError) {
    console.log("Foreign key constraint failed");

  } else {
    console.error("Unexpected error:", error);
  }
}
```

Common errors:

| Error | Meaning |
|---|---|
| `ValidationError` | Model validation failed |
| `UniqueConstraintError` | Unique value already exists |
| `ForeignKeyConstraintError` | Foreign key constraint failed |
| `DatabaseError` | Database query error |
| `ConnectionError` | Connection issue |
| `TimeoutError` | Query timeout |

Production mein raw database errors directly frontend ko return nahi karne chahiye.

---

## 27. Sequelize with Hono.js

Sequelize ko Hono backend ke saath use kar sakte hain.

### Recommended Project Structure

```text
backend/
│
├── src/
│   │
│   ├── config/
│   │   └── database.ts
│   │
│   ├── models/
│   │   ├── index.ts
│   │   ├── user.model.ts
│   │   └── product.model.ts
│   │
│   ├── modules/
│   │   └── users/
│   │       ├── user.routes.ts
│   │       ├── user.controller.ts
│   │       ├── user.service.ts
│   │       └── user.schema.ts
│   │
│   ├── middleware/
│   │   └── error.middleware.ts
│   │
│   ├── app.ts
│   └── index.ts
│
├── migrations/
├── seeders/
├── .env
└── package.json
```

### Database Configuration

`src/config/database.ts`

```ts
import "dotenv/config";
import { Sequelize } from "sequelize";

export const sequelize = new Sequelize(
  process.env.DB_NAME!,
  process.env.DB_USER!,
  process.env.DB_PASSWORD!,
  {
    host: process.env.DB_HOST,
    dialect: "postgres",
    logging: false,
  }
);
```

### User Model

`src/models/user.model.ts`

```ts
import {
  Model,
  DataTypes,
} from "sequelize";

import { sequelize } from "../config/database";

export class User extends Model {}

User.init(
  {
    id: {
      type: DataTypes.INTEGER,
      primaryKey: true,
      autoIncrement: true,
    },

    name: {
      type: DataTypes.STRING,
      allowNull: false,
    },

    email: {
      type: DataTypes.STRING,
      allowNull: false,
      unique: true,
    },
  },
  {
    sequelize,
    modelName: "User",
    tableName: "users",
    timestamps: true,
  }
);
```

### User Service

`src/modules/users/user.service.ts`

```ts
import { User } from "../../models/user.model";

export const getAllUsers = async () => {
  return User.findAll();
};

export const createUser = async (
  name: string,
  email: string
) => {
  return User.create({
    name,
    email,
  });
};
```

### User Routes

`src/modules/users/user.routes.ts`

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

`src/app.ts`

```ts
import { Hono } from "hono";

import userRoutes from "./modules/users/user.routes";

const app = new Hono();

app.route("/api/users", userRoutes);

export default app;
```

### Start Application

```ts
import app from "./app";
import { sequelize } from "./config/database";

const port = Number(process.env.PORT ?? 3000);

async function startServer() {
  try {
    await sequelize.authenticate();

    console.log("Database connected");

    Bun.serve({
      port,
      fetch: app.fetch,
    });

    console.log(`Server running on port ${port}`);

  } catch (error) {
    console.error("Server startup failed:", error);
    process.exit(1);
  }
}

startServer();
```

Yeh last example Bun runtime ke liye hai. Node.js par Hono chalate waqt Node.js compatible server adapter use karein.

Production mein `sequelize.sync()` ke bajaye migrations execute karna prefer karein.

---

## 28. Sequelize vs Prisma

| Feature | Sequelize | Prisma |
|---|---|---|
| TypeScript Support | Yes | Strong generated types |
| Query Style | Model-based | Generated Client |
| Schema Definition | JavaScript/TypeScript models | Prisma Schema |
| Migrations | Sequelize CLI | Prisma Migrate |
| Relationships | Associations | Relations |
| Raw SQL | Yes | Yes |
| Hooks | Yes | Client Extensions |
| Database Support | Multiple relational databases | Relational + MongoDB |
| Query Flexibility | High | High |
| Learning Curve | Moderate | Moderate |

### Sequelize Example

```ts
const users = await User.findAll({
  where: {
    status: "active",
  },
});
```

### Prisma Example

```ts
const users = await prisma.user.findMany({
  where: {
    status: "active",
  },
});
```

Dono ORM ka purpose database operations ko easier banana hai, lekin unka schema aur query workflow different hai.

---

## 29. Performance Optimization

Production applications mein database performance important hoti hai.

Recommended practices:

1. Required columns hi fetch karein.
2. Pagination implement karein.
3. Appropriate database indexes use karein.
4. Connection pooling configure karein.
5. N+1 query problem avoid karein.
6. Eager loading carefully use karein.
7. Transactions use karein.
8. SQL query logging se slow queries identify karein.
9. Database queries monitor karein.
10. Large datasets ke liye suitable pagination strategy use karein.

### Logging Queries

```ts
const sequelize = new Sequelize(
  process.env.DB_NAME!,
  process.env.DB_USER!,
  process.env.DB_PASSWORD!,
  {
    dialect: "postgres",

    logging: console.log,
  }
);
```

Production mein sensitive query parameters aur personal information logs mein expose hone se bachayein.

---

## 30. Sequelize CLI Commands

| Command | Purpose |
|---|---|
| `npx sequelize-cli init` | Project initialize |
| `npx sequelize-cli model:generate` | Model and migration create |
| `npx sequelize-cli migration:generate` | Migration create |
| `npx sequelize-cli db:migrate` | Migrations run |
| `npx sequelize-cli db:migrate:undo` | Last migration undo |
| `npx sequelize-cli db:migrate:undo:all` | All migrations undo |
| `npx sequelize-cli seed:generate` | Seeder create |
| `npx sequelize-cli db:seed:all` | Seeders run |
| `npx sequelize-cli db:seed:undo:all` | Seeders undo |

---

## 31. Common Sequelize Mistakes

### Mistake 1: Production Mein Sync Force Use Karna

```ts
await sequelize.sync({
  force: true,
});
```

Yeh existing tables drop kar sakta hai.

### Mistake 2: Database Connection Reuse Na Karna

Har request par new Sequelize instance create na karein.

### Mistake 3: Associations Define Na Karna

Related models ke darmiyan correct foreign keys aur associations define karein.

### Mistake 4: Transactions Ignore Karna

Financial aur multi-step database operations mein transactions use karein.

### Mistake 5: User Input Directly SQL Mein Add Karna

Parameterized queries ya Sequelize query methods use karein.

### Mistake 6: Password Expose Karna

API responses mein password fields return na karein.

### Mistake 7: Migrations Maintain Na Karna

Database schema changes ko migration files mein maintain karein.

---

## 32. Sequelize Learning Roadmap

### Beginner Level

1. ORM Concepts
2. Sequelize Installation
3. Database Connection
4. Models
5. Data Types
6. Model Attributes
7. Table Synchronization
8. CRUD Operations
9. Filtering
10. Sorting
11. Pagination

### Intermediate Level

12. Associations
13. One-to-One
14. One-to-Many
15. Many-to-Many
16. Eager Loading
17. Lazy Loading
18. Validations
19. Constraints
20. Hooks
21. Transactions
22. Migrations
23. Seeders

### Advanced Level

24. Raw SQL
25. Soft Delete
26. Indexing
27. Connection Pooling
28. Error Handling
29. Query Optimization
30. TypeScript Models
31. Production Migrations
32. Sequelize with Hono
33. Sequelize with REST APIs
34. Database Performance Monitoring

---

## 33. Practice Projects

### Beginner Projects

- Student Management System
- Todo Application
- Notes Application
- User Management API

### Intermediate Projects

- Blog Management System
- Product Management API
- Inventory Management System
- Authentication System

### Advanced Projects

- E-commerce Backend
- Food Ordering Backend
- Multi-Vendor Marketplace
- SaaS Management Platform
- Multi-Tenant Application

---

## 34. Official Documentation

| Resource | Link |
|---|---|
| Sequelize Official Docs | https://sequelize.org/docs/v6/ |
| Getting Started | https://sequelize.org/docs/v6/getting-started/ |
| Model Basics | https://sequelize.org/docs/v6/core-concepts/model-basics/ |
| Model Querying | https://sequelize.org/docs/v6/core-concepts/model-querying-basics/ |
| Associations | https://sequelize.org/docs/v6/core-concepts/assocs/ |
| Transactions | https://sequelize.org/docs/v6/other-topics/transactions/ |
| Migrations | https://sequelize.org/docs/v6/other-topics/migrations/ |
| API Reference | https://sequelize.org/api/v6/ |

---

## Conclusion

Sequelize Node.js backend development ke liye ek powerful ORM hai jo relational databases ke saath communication ko simplify karta hai.

Iski madad se aap:

- Database models create kar sakte hain.
- CRUD operations perform kar sakte hain.
- Relationships manage kar sakte hain.
- Migrations aur seeders use kar sakte hain.
- Transactions implement kar sakte hain.
- Data validation perform kar sakte hain.
- Database queries optimize kar sakte hain.

### Recommended Backend Stack

```text
Backend:
Node.js / Hono.js

Language:
TypeScript

ORM:
Sequelize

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

**Final Recommendation:** Sequelize ke saath PostgreSQL aur TypeScript par practice karein. ORM ke saath SQL, joins, foreign keys, indexes aur transactions bhi seekhein, kyun ke production backend development mein in concepts ki strong understanding zaroori hai.