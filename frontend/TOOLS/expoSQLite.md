# Expo SQLite – Complete Guide

## 1. Expo SQLite Kya Hai?

Expo SQLite aik local database solution hai jo React Native aur Expo applications mein data permanently store karne ke liye use hota hai.

SQLite aik lightweight, relational aur file-based database hai. Is mein data application ke device par aik database file (`.db`) ki form mein save hota hai.

Iska sab se bara faida ye hai ke application ko data store aur retrieve karne ke liye internet connection ya external database server ki zaroorat nahi hoti.

Expo SQLite, SQLite database ko React Native aur Expo applications ke andar use karne ke liye APIs provide karta hai.

### Example

Suppose hum aik Todo application bana rahe hain.

User:
- New task create karta hai.
- Existing task update karta hai.
- Task delete karta hai.
- Apne tamam tasks dekhta hai.

Agar hum SQLite use kar rahe hain to ye tamam tasks mobile device ke andar locally save ho sakte hain.

Application close hone ya mobile restart hone ke baad bhi data available rehta hai.

### Expo SQLite Ke Important Features

1. Local Database Storage
2. Offline Data Management
3. SQL Queries
4. CRUD Operations
5. Database Transactions
6. Prepared Statements
7. Database Migrations
8. Multiple Tables
9. Table Relationships
10. Indexing
11. TypeScript Support
12. React Hooks Integration

---

## 2. SQLite Kahan Use Hota Hai?

Expo SQLite un applications ke liye useful hai jinhein local data storage ki zaroorat hoti hai.

### Common Use Cases

| Application | SQLite Usage |
|---|---|
| Todo App | Tasks save karna |
| POS System | Products aur sales records |
| Inventory App | Stock management |
| Expense Tracker | Daily expenses |
| Notes App | Notes save karna |
| Chat Application | Local messages cache karna |
| E-commerce App | Local cart aur offline data |
| Fitness App | Daily activity records |
| CRM Application | Local customer records |

### SQLite vs Server Database

SQLite aur PostgreSQL/MongoDB mein basic difference ye hai:

| Feature | SQLite | PostgreSQL | MongoDB |
|---|---|---|---|
| Storage | Local File | Database Server | Database Server |
| SQL | Yes | Yes | No |
| Internet | Not Required | Usually Required | Usually Required |
| Offline Support | Yes | Requires Local Setup | Requires Local Setup |
| Relationships | Yes | Yes | Supported Differently |
| Best For | Local Storage | Relational Backend | Document-Based Backend |

**Important:** SQLite local database hai. Agar multiple users ka data different devices par synchronize karna ho to backend API aur server database ki zaroorat hoti hai.

---

## 3. Expo SQLite Installation

Expo application mein SQLite install karne ke liye:

```bash
npx expo install expo-sqlite
```

Expo ka installation command automatically SDK-compatible package version install karta hai.

### Verify Installation

```bash
npm list expo-sqlite
```

### Import SQLite

```tsx
import * as SQLite from 'expo-sqlite';
```

---

## 4. SQLite Database Kya Hota Hai?

SQLite mein database aik file hoti hai jo application ke local storage mein maintain hoti hai.

Example:

```text
my-database.db
```

Is database ke andar multiple tables ho sakti hain.

Example:

```text
my-database.db
│
├── users
├── products
├── categories
├── orders
└── transactions
```

Har table mein records aur columns hote hain.

### Database Table Example

Users Table:

| id | name | email |
|---|---|---|
| 1 | Hassan | hassan@gmail.com |
| 2 | Ali | ali@gmail.com |
| 3 | Ahmed | ahmed@gmail.com |

Is example mein:

- `id` unique identifier hai.
- `name` user ka naam hai.
- `email` user ka email hai.

---

## 5. Database Create Aur Open Karna

SQLite database open karne ke liye `openDatabaseAsync()` use hota hai.

```tsx
import * as SQLite from 'expo-sqlite';

const db = await SQLite.openDatabaseAsync('my-database.db');
```

Agar database pehle se exist karta hai to existing database open ho jata hai.

Agar database exist nahi karta to SQLite automatically naya database create kar deta hai.

### Database Close Karna

```tsx
await db.closeAsync();
```

Database close karne ke liye `closeAsync()` use hota hai.

**Note:** Shared application database ko har component ke andar open aur close nahi karna chahiye. Iske liye centralized database provider use karna behtar hai.

---

## 6. Database Connection Architecture

Expo SQLite mein database connection manage karne ke liye `SQLiteProvider` aur `useSQLiteContext()` available hain.

### SQLiteProvider Kya Hai?

`SQLiteProvider` React Context ki tarah kaam karta hai.

Ye application ke components ko aik shared database connection provide karta hai.

### DatabaseProvider.tsx

```tsx
import {
  SQLiteProvider,
  type SQLiteDatabase,
} from 'expo-sqlite';

import type { PropsWithChildren } from 'react';

export function DatabaseProvider({
  children,
}: PropsWithChildren) {
  return (
    <SQLiteProvider
      databaseName="app.db"
      onInit={initializeDatabase}
    >
      {children}
    </SQLiteProvider>
  );
}

async function initializeDatabase(db: SQLiteDatabase) {
  await db.execAsync(`
    PRAGMA journal_mode = WAL;

    CREATE TABLE IF NOT EXISTS users (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      name TEXT NOT NULL,
      email TEXT NOT NULL UNIQUE
    );
  `);
}
```

### App Layout Mein Provider Use Karna

Agar Expo Router use kar rahe hain:

`app/_layout.tsx`

```tsx
import { Stack } from 'expo-router';
import { DatabaseProvider } from '../database/DatabaseProvider';

export default function RootLayout() {
  return (
    <DatabaseProvider>
      <Stack />
    </DatabaseProvider>
  );
}
```

Ab application ke tamam child components database access kar sakte hain.

---

## 7. useSQLiteContext() Hook

`useSQLiteContext()` Expo SQLite ka React Hook hai.

Iska kaam `SQLiteProvider` se database connection access karna hai.

### Example

```tsx
import { useSQLiteContext } from 'expo-sqlite';

export default function HomeScreen() {
  const db = useSQLiteContext();

  return null;
}
```

Ab `db` ke through SQL queries execute kar sakte hain.

**Important:** `useSQLiteContext()` sirf us component mein use karein jo `SQLiteProvider` ke andar render ho raha ho.

---

## 8. SQL Data Types

SQLite mein different data types available hain.

| Data Type | Description | Example |
|---|---|---|
| INTEGER | Whole Numbers | 10, 25, 100 |
| TEXT | String Values | Hassan |
| REAL | Decimal Numbers | 99.50 |
| BLOB | Binary Data | Binary Content |
| NULL | Empty Value | NULL |

### Example

```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    price REAL NOT NULL,
    quantity INTEGER DEFAULT 0,
    description TEXT
);
```

---

# 9. CRUD Operations

CRUD ka matlab hai:

- Create
- Read
- Update
- Delete

Ye database ki four basic operations hain.

## 9.1 CREATE – Data Insert Karna

SQLite mein new record insert karne ke liye `runAsync()` use hota hai.

```tsx
const db = await SQLite.openDatabaseAsync('app.db');

await db.runAsync(
  'INSERT INTO users (name, email) VALUES (?, ?)',
  'Hassan',
  'hassan@gmail.com'
);
```

Yahan `?` placeholders parameters ko represent karte hain.

### Insert Result

```tsx
const result = await db.runAsync(
  'INSERT INTO users (name, email) VALUES (?, ?)',
  'Ali',
  'ali@gmail.com'
);

console.log(result.lastInsertRowId);
console.log(result.changes);
```

- `lastInsertRowId`: Last inserted record ki ID.
- `changes`: Kitne records affect hue.

## 9.2 READ – Data Retrieve Karna

Database se tamam records retrieve karne ke liye `getAllAsync()` use hota hai.

```tsx
const users = await db.getAllAsync(
  'SELECT * FROM users'
);

console.log(users);
```

### Single Record Retrieve Karna

`getFirstAsync()` first matching record return karta hai.

```tsx
const user = await db.getFirstAsync(
  'SELECT * FROM users WHERE id = ?',
  1
);

console.log(user);
```

Agar matching record nahi milta to `null` return hota hai.

### Specific Columns Retrieve Karna

```tsx
const users = await db.getAllAsync(
  'SELECT name, email FROM users'
);
```

### WHERE Condition

```tsx
const users = await db.getAllAsync(
  'SELECT * FROM users WHERE name = ?',
  'Hassan'
);
```

### ORDER BY

```tsx
const users = await db.getAllAsync(
  'SELECT * FROM users ORDER BY id DESC'
);
```

### LIMIT

```tsx
const users = await db.getAllAsync(
  'SELECT * FROM users LIMIT 10'
);
```

## 9.3 UPDATE – Existing Data Update Karna

Existing record update karne ke liye `UPDATE` query use hoti hai.

```tsx
await db.runAsync(
  'UPDATE users SET name = ? WHERE id = ?',
  'Hassan Butt',
  1
);
```

### Multiple Columns Update

```tsx
await db.runAsync(
  `UPDATE users
   SET name = ?, email = ?
   WHERE id = ?`,
  'Hassan',
  'newemail@gmail.com',
  1
);
```

## 9.4 DELETE – Data Remove Karna

Database se record delete karne ke liye:

```tsx
await db.runAsync(
  'DELETE FROM users WHERE id = ?',
  1
);
```

### All Records Delete Karna

```tsx
await db.runAsync('DELETE FROM users');
```

**Warning:** Is query se table ke tamam records delete ho jayenge.

Table structure delete nahi hoga.

---

# 10. SQL Queries

Expo SQLite mein normal SQL queries execute kar sakte hain.

### SELECT

```sql
SELECT * FROM users;
```

### WHERE

```sql
SELECT * FROM users
WHERE id = 1;
```

### AND

```sql
SELECT * FROM users
WHERE name = 'Hassan'
AND id = 1;
```

### OR

```sql
SELECT * FROM users
WHERE id = 1 OR id = 2;
```

### LIKE

```sql
SELECT * FROM users
WHERE name LIKE '%Has%';
```

### COUNT

```sql
SELECT COUNT(*) AS total
FROM users;
```

### SUM

```sql
SELECT SUM(price)
FROM products;
```

### AVG

```sql
SELECT AVG(price)
FROM products;
```

### GROUP BY

```sql
SELECT category, COUNT(*) AS total
FROM products
GROUP BY category;
```

### JOIN

```sql
SELECT
    orders.id,
    users.name,
    orders.total
FROM orders
INNER JOIN users
ON orders.user_id = users.id;
```

---

# 11. Database Tables Relationships

SQLite relational database hai.

Is mein multiple tables ke darmiyan relationships create ki ja sakti hain.

### One-to-One Relationship

Aik user ka aik profile record.

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);

CREATE TABLE profiles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER UNIQUE,
    address TEXT,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### One-to-Many Relationship

Aik user ke multiple orders ho sakte hain.

```sql
CREATE TABLE orders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    total REAL NOT NULL,

    FOREIGN KEY (user_id)
    REFERENCES users(id)
);
```

### Many-to-Many Relationship

Aik student multiple courses mein enroll ho sakta hai aur aik course mein multiple students ho sakte hain.

Iske liye junction table use hoti hai.

```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);

CREATE TABLE courses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL
);

CREATE TABLE student_courses (
    student_id INTEGER,
    course_id INTEGER,

    PRIMARY KEY (student_id, course_id),

    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id) REFERENCES courses(id)
);
```

### Foreign Keys Enable Karna

SQLite mein foreign key enforcement connection level par enable karni chahiye.

```tsx
await db.execAsync(`
  PRAGMA foreign_keys = ON;
`);
```

Is setting ko database initialization ke waqt configure karein.

---

# 12. Prepared Statements

Prepared Statements SQL queries ko securely execute karne ka aik tareeqa hain.

Inka faida ye hai ke user input automatically bind aur escape hota hai.

Ye SQL Injection attacks se protection mein help karte hain.

### Example

```tsx
const statement = await db.prepareAsync(
  'INSERT INTO users (name, email) VALUES ($name, $email)'
);

try {
  const result = await statement.executeAsync({
    $name: 'Hassan',
    $email: 'hassan@gmail.com',
  });

  console.log(result.lastInsertRowId);
} finally {
  await statement.finalizeAsync();
}
```

### Prepared Statements Kyun Use Karte Hain?

1. SQL Injection se protection.
2. Repeated queries ke liye useful.
3. Parameters ko safely bind karna.
4. SQL query aur user input separate rakhna.

**Important:** User input ko directly SQL string mein concatenate na karein.

---

# 13. Database Transactions

Transaction multiple database operations ko aik logical operation mein execute karne ke liye use hoti hai.

Agar transaction ki tamam operations successfully complete ho jayein to changes commit ho jati hain.

Agar error aa jaye to changes rollback ho jati hain.

### Example

Suppose banking application mein aik account se doosre account mein money transfer karni hai.

Do operations perform hongi:

1. First account se amount subtract karna.
2. Second account mein amount add karna.

Agar pehli operation successful ho aur doosri fail ho jaye to transaction data inconsistency se bachati hai.

### withTransactionAsync()

```tsx
await db.withTransactionAsync(async () => {
  await db.runAsync(
    'UPDATE accounts SET balance = balance - ? WHERE id = ?',
    100,
    1
  );

  await db.runAsync(
    'UPDATE accounts SET balance = balance + ? WHERE id = ?',
    100,
    2
  );
});
```

Agar transaction callback successful ho to automatically commit hoti hai.

Agar error throw ho to rollback hoti hai.

### Exclusive Transactions

```tsx
await db.withExclusiveTransactionAsync(
  async (txn) => {
    await txn.runAsync(
      'UPDATE accounts SET balance = balance - ? WHERE id = ?',
      100,
      1
    );
  }
);
```

`withExclusiveTransactionAsync()` tab useful hai jab transaction ke andar queries ki execution ko doosri asynchronous queries se isolate karna ho.

---

# 14. Database Migrations

Database migrations ka matlab database structure ko different versions mein update karna hai.

Suppose application ka first version launch hua aur usmein users table thi.

Baad mein application mein phone number add karna hai.

Agar existing database delete kar dein to user ka purana data bhi delete ho sakta hai.

Is problem ko migrations solve karti hain.

### Migration Example

```tsx
import type { SQLiteDatabase } from 'expo-sqlite';

export async function migrateDbIfNeeded(
  db: SQLiteDatabase
) {
  const DATABASE_VERSION = 2;

  const result = await db.getFirstAsync<{
    user_version: number;
  }>('PRAGMA user_version');

  const currentVersion = result?.user_version ?? 0;

  if (currentVersion >= DATABASE_VERSION) {
    return;
  }

  if (currentVersion === 0) {
    await db.execAsync(`
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT NOT NULL UNIQUE
      );
    `);
  }

  if (currentVersion <= 1) {
    await db.execAsync(`
      ALTER TABLE users
      ADD COLUMN phone TEXT;
    `);
  }

  await db.execAsync(
    `PRAGMA user_version = ${DATABASE_VERSION}`
  );
}
```

### PRAGMA user_version

SQLite database ka current version store karne ke liye `PRAGMA user_version` use hota hai.

Example:

```sql
PRAGMA user_version = 1;
```

Database version check karne ke liye:

```sql
PRAGMA user_version;
```

### Migration Ke Benefits

- Existing data preserve hota hai.
- Database structure update hota hai.
- Multiple application versions manage hote hain.
- Database changes organized rehte hain.

**Note:** Production migrations mein har version ki migration carefully design karein. Migrations ko transactions ke andar execute karna behtar hai, taa-ke partial schema changes se bacha ja sake.

---

# 15. SQLite with React Native Components

Ab SQLite ko React Native UI ke saath integrate karte hain.

### Example: Todo Application

Is example mein hum:

- Todo create karenge.
- Todos retrieve karenge.
- Todo delete karenge.
- Screen par data display karenge.

### TodoScreen.tsx

```tsx
import { useEffect, useState } from 'react';

import {
  View,
  Text,
  TextInput,
  Button,
  FlatList,
} from 'react-native';

import { useSQLiteContext } from 'expo-sqlite';

interface Todo {
  id: number;
  title: string;
}

export default function TodoScreen() {
  const db = useSQLiteContext();

  const [title, setTitle] = useState('');
  const [todos, setTodos] = useState<Todo[]>([]);

  async function loadTodos() {
    const result = await db.getAllAsync<Todo>(
      'SELECT * FROM todos ORDER BY id DESC'
    );

    setTodos(result);
  }

  async function addTodo() {
    if (!title.trim()) return;

    await db.runAsync(
      'INSERT INTO todos (title) VALUES (?)',
      title.trim()
    );

    setTitle('');

    await loadTodos();
  }

  async function deleteTodo(id: number) {
    await db.runAsync(
      'DELETE FROM todos WHERE id = ?',
      id
    );

    await loadTodos();
  }

  useEffect(() => {
    loadTodos();
  }, []);

  return (
    <View style={{ padding: 20 }}>
      <TextInput
        placeholder="Enter todo"
        value={title}
        onChangeText={setTitle}
      />

      <Button
        title="Add Todo"
        onPress={addTodo}
      />

      <FlatList
        data={todos}
        keyExtractor={(item) => item.id.toString()}
        renderItem={({ item }) => (
          <View>
            <Text>{item.title}</Text>

            <Button
              title="Delete"
              onPress={() => deleteTodo(item.id)}
            />
          </View>
        )}
      />
    </View>
  );
}
```

Is example mein database se data retrieve karke React Native ke `FlatList` component mein display kiya gaya hai.

---

# 16. Recommended Folder Structure

Large React Native applications mein database code ko components se separate rakhna chahiye.

Recommended structure:

```text
src/
│
├── database/
│   │
│   ├── index.ts
│   ├── DatabaseProvider.tsx
│   │
│   ├── migrations/
│   │   ├── index.ts
│   │   ├── migration_001.ts
│   │   └── migration_002.ts
│   │
│   ├── schemas/
│   │   ├── user.schema.ts
│   │   └── todo.schema.ts
│   │
│   └── repositories/
│       ├── user.repository.ts
│       └── todo.repository.ts
│
├── features/
│   │
│   ├── users/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── screens/
│   │
│   └── todos/
│       ├── components/
│       ├── hooks/
│       └── screens/
│
└── app/
    ├── _layout.tsx
    └── index.tsx
```

### Folder Responsibilities

| Folder | Responsibility |
|---|---|
| database/ | Database configuration |
| migrations/ | Database version updates |
| schemas/ | Table structures aur types |
| repositories/ | SQL queries aur CRUD logic |
| features/ | Application features |
| components/ | Reusable UI components |
| hooks/ | Custom React Hooks |
| screens/ | Application screens |

### Repository Pattern

Repository Pattern ka purpose database queries ko UI components se separate karna hai.

Example:

`todo.repository.ts`

```tsx
import type { SQLiteDatabase } from 'expo-sqlite';

export interface Todo {
  id: number;
  title: string;
}

export async function getTodos(
  db: SQLiteDatabase
): Promise<Todo[]> {
  return db.getAllAsync<Todo>(
    'SELECT * FROM todos ORDER BY id DESC'
  );
}

export async function createTodo(
  db: SQLiteDatabase,
  title: string
) {
  return db.runAsync(
    'INSERT INTO todos (title) VALUES (?)',
    title
  );
}

export async function deleteTodo(
  db: SQLiteDatabase,
  id: number
) {
  return db.runAsync(
    'DELETE FROM todos WHERE id = ?',
    id
  );
}
```

Ab components mein directly SQL queries likhne ki zaroorat nahi hogi.

---

# 17. Database Indexing

Indexing database queries ki performance improve karne ke liye use hoti hai.

Suppose products table mein 50,000 records hain.

Agar hum frequently kisi product ko category ke through search karte hain to category column par index create kar sakte hain.

### Index Create Karna

```sql
CREATE INDEX idx_products_category
ON products(category);
```

### Unique Index

```sql
CREATE UNIQUE INDEX idx_users_email
ON users(email);
```

### Index Delete Karna

```sql
DROP INDEX idx_products_category;
```

### Indexing Ke Benefits

- Searching fast hoti hai.
- Filtering performance improve hoti hai.
- Frequently executed queries optimize hoti hain.

**Note:** Har column par index create nahi karna chahiye. Zyada indexes insert, update aur delete operations ko slow kar sakte hain.

---

# 18. WAL Mode

WAL ka full form Write-Ahead Logging hai.

SQLite mein WAL mode database read/write performance aur concurrency improve karne mein help karta hai.

Enable karne ke liye:

```sql
PRAGMA journal_mode = WAL;
```

Database initialization mein:

```tsx
await db.execAsync(`
  PRAGMA journal_mode = WAL;
`);
```

### WAL Ke Benefits

1. Readers aur writers ke darmiyan better concurrency.
2. Multiple read operations efficiently handle hoti hain.
3. Write operations ke liye logging mechanism.
4. Database performance improve ho sakti hai.

---

# 19. SQLite Security

SQLite use karte waqt database security ka khayal rakhna zaroori hai.

### 1. Parameterized Queries

Hamesha user input ke liye parameterized queries use karein.

Correct:

```tsx
await db.runAsync(
  'SELECT * FROM users WHERE email = ?',
  userEmail
);
```

Avoid:

```tsx
await db.execAsync(
  `SELECT * FROM users WHERE email = '${userEmail}'`
);
```

### 2. Sensitive Information

Passwords aur sensitive information ko plain text mein store nahi karna chahiye.

Authentication tokens aur credentials ke liye Expo SecureStore consider karein.

### 3. Database Encryption

Normal SQLite database automatically encrypted nahi hota.

Sensitive local data ke liye encryption requirements evaluate karein.

Expo SQLite ke supported SQLCipher options bhi available hain.

### 4. Input Validation

Database mein data insert karne se pehle Zod ya doosre validation tools use kar sakte hain.

### 5. Database Backups

Important application data ke liye appropriate backup aur recovery strategy maintain karein.

---

# 20. Expo SQLite vs AsyncStorage

Dono local storage solutions hain lekin inka purpose different hai.

| Feature | Expo SQLite | AsyncStorage |
|---|---|---|
| Storage Type | Relational Database | Key-Value Storage |
| SQL Queries | Yes | No |
| Multiple Tables | Yes | No |
| Relationships | Yes | No |
| Filtering | SQL WHERE | Manual |
| Sorting | SQL ORDER BY | Manual |
| Large Structured Data | Better Suitable | Less Suitable |
| Offline Storage | Yes | Yes |

### AsyncStorage Example

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

await AsyncStorage.setItem(
  'username',
  'Hassan'
);

const username = await AsyncStorage.getItem('username');
```

### SQLite Example

```tsx
await db.runAsync(
  'INSERT INTO users (name) VALUES (?)',
  'Hassan'
);
```

### Kab Kya Use Karein?

**AsyncStorage:**
- Simple preferences.
- Theme settings.
- Small key-value data.
- Simple application flags.

**Expo SQLite:**
- Products.
- Orders.
- Inventory.
- Transactions.
- Multiple related tables.
- Structured offline data.

**Expo SecureStore:**
- Authentication tokens.
- Small sensitive values.
- Secure credentials.

---

# 21. Async vs Sync APIs

Expo SQLite asynchronous aur synchronous dono APIs provide karta hai.

### Asynchronous API

```tsx
const users = await db.getAllAsync(
  'SELECT * FROM users'
);
```

### Synchronous API

```tsx
const users = db.getAllSync(
  'SELECT * FROM users'
);
```

### Difference

| Async API | Sync API |
|---|---|
| Promise return karti hai | Direct result return karti hai |
| await use hota hai | await nahi hota |
| UI responsiveness ke liye better | Heavy queries mein UI block ho sakti hai |
| Recommended for most operations | Specific use cases |

Normal React Native applications mein asynchronous APIs prefer karni chahiye.

---

# 22. Pagination

Jab database mein bohat zyada records hon to tamam records aik saath load karna efficient nahi hota.

Pagination se limited records retrieve kiye ja sakte hain.

### LIMIT and OFFSET

```tsx
const page = 1;
const pageSize = 20;

const offset = (page - 1) * pageSize;

const products = await db.getAllAsync(
  `SELECT * FROM products
   ORDER BY id DESC
   LIMIT ? OFFSET ?`,
  pageSize,
  offset
);
```

Is example mein aik request mein maximum 20 products retrieve honge.

---

# 23. Database Backup and Restore

Expo SQLite database backup aur serialization ke liye APIs provide karta hai.

### Serialize Database

```tsx
const serializedData = await db.serializeAsync();
```

Is se database ka binary representation milta hai.

### Deserialize Database

```tsx
const restoredDb =
  await SQLite.deserializeDatabaseAsync(serializedData);
```

### Database Backup

Expo SQLite mein `backupDatabaseAsync()` bhi available hai.

```tsx
await SQLite.backupDatabaseAsync({
  sourceDatabase: db,
  sourceDatabaseName: 'main',
  destDatabase: backupDb,
  destDatabaseName: 'main',
});
```

Backup ke liye destination database connection pehle open karna zaroori hai.

---

# 24. Database Change Listener

Expo SQLite database changes listen karne ki facility bhi provide karta hai.

Iske liye database open karte waqt `enableChangeListener` enable karein.

```tsx
<SQLiteProvider
  databaseName="app.db"
  options={{
    enableChangeListener: true,
  }}
>
  <App />
</SQLiteProvider>
```

### Listener Example

```tsx
import * as SQLite from 'expo-sqlite';
import { useEffect } from 'react';

export function DatabaseListener() {
  useEffect(() => {
    const subscription =
      SQLite.addDatabaseChangeListener((event) => {
        console.log(event.tableName);
        console.log(event.rowId);
      });

    return () => {
      subscription.remove();
    };
  }, []);

  return null;
}
```

Is feature ki madad se database changes observe kar sakte hain.

---

# 25. SQLite Common Errors

### Error 1: No Such Table

```text
Error: no such table: users
```

**Reason:**

Users table database mein exist nahi karti.

**Solution:**

Database initialization ke andar table create karein.

```sql
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);
```

### Error 2: Unique Constraint Failed

```text
UNIQUE constraint failed: users.email
```

**Reason:**

Same email already database mein exist karti hai.

**Solution:**

Insert se pehle duplicate email check karein ya appropriate conflict-handling query use karein.

### Error 3: Database Locked

**Reason:**

Multiple database operations ke darmiyan locking issue ho sakta hai.

**Solution:**

Transactions carefully manage karein aur unnecessary concurrent writes avoid karein.

### Error 4: SQL Syntax Error

**Reason:**

SQL query mein syntax mistake hai.

**Solution:**

Query aur column names check karein.

### Error 5: Database Is Not Available

**Reason:**

`useSQLiteContext()` ko `SQLiteProvider` ke bahar use kiya gaya hai.

**Solution:**

Component ko `SQLiteProvider` ke andar render karein.

---

# 26. SQLite Best Practices

Professional React Native applications mein following practices follow karni chahiye:

1. Database connection centralized rakhein.
2. `SQLiteProvider` use karein.
3. SQL queries repository layer mein rakhein.
4. Database migrations maintain karein.
5. User input ke liye parameterized queries use karein.
6. Complex operations ke liye transactions use karein.
7. Frequently searched columns par indexes create karein.
8. Large datasets ke liye pagination implement karein.
9. Heavy synchronous queries avoid karein.
10. Sensitive information plain text mein store na karein.
11. Foreign key constraints enable karein.
12. Database errors properly handle karein.
13. Production application ke liye backup strategy maintain karein.
14. Database schema aur TypeScript interfaces synchronize rakhein.

---

# 27. Complete Learning Roadmap

Expo SQLite ko professional level par seekhne ke liye ye sequence follow karein:

| Level | Topics |
|---|---|
| Beginner | SQLite Introduction |
| Beginner | Installation |
| Beginner | Database Creation |
| Beginner | Tables and Columns |
| Beginner | Data Types |
| Beginner | INSERT Queries |
| Beginner | SELECT Queries |
| Intermediate | UPDATE and DELETE |
| Intermediate | WHERE, ORDER BY, LIMIT |
| Intermediate | SQL Relationships |
| Intermediate | Foreign Keys |
| Intermediate | Prepared Statements |
| Intermediate | Database Transactions |
| Intermediate | React Hooks Integration |
| Advanced | Database Migrations |
| Advanced | Repository Pattern |
| Advanced | Indexing and Optimization |
| Advanced | WAL Mode |
| Advanced | Pagination |
| Advanced | Database Backup |
| Advanced | Database Security |
| Advanced | Offline-First Architecture |

---

# 28. Important Documentation Links

Expo SQLite seekhne ke liye official documentation:

- [Expo SQLite Documentation](https://docs.expo.dev/versions/latest/sdk/sqlite/)
- [SQLite Official Documentation](https://www.sqlite.org/docs.html)
- [Expo SQLite GitHub Repository](https://github.com/expo/expo/tree/main/packages/expo-sqlite)
- [SQLite SQL Language Reference](https://www.sqlite.org/lang.html)

---

# 29. Final Summary

Expo SQLite React Native aur Expo applications ke andar local relational database manage karne ka powerful solution hai.

Iski madad se hum offline applications develop kar sakte hain aur mobile device par structured data permanently store kar sakte hain.

Professional applications mein SQLite ko `SQLiteProvider`, `useSQLiteContext`, Repository Pattern, Database Migrations aur Prepared Statements ke saath use karna chahiye.

**Remember:**

- SQLite = Local Database
- SQL = Database Query Language
- CRUD = Create, Read, Update, Delete
- Transaction = Multiple Operations as One Unit
- Migration = Database Structure Update
- Indexing = Query Performance Optimization
- WAL = Write-Ahead Logging
- Prepared Statements = Secure Parameterized Queries

Expo SQLite ko achi tarah samajhne ke baad aap offline POS systems, inventory management applications, expense trackers aur local-first mobile applications develop kar sakte hain.