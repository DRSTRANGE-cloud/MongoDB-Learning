# 🍃 MongoDB Learning

> **A hands-on MongoDB learning repository focused on understanding databases, CRUD, data modeling, Mongoose, and backend integration with Node.js and Express.**

<p align="center">
  <img src="https://img.shields.io/badge/MongoDB-Learning-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Mongoose-ODM-880000?style=for-the-badge&logo=mongoose&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-Web_Framework-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-Learning-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
</p>

---

## 🧠 About This Repository

This is my **personal MongoDB learning lab and long-term reference guide**.

The purpose is not simply to collect MongoDB commands. The goal is to understand **why MongoDB works the way it does**, how data is modeled, and how a database becomes part of a real backend application.

I use this repository to:

* 📚 Learn MongoDB concepts
* 💻 Implement concepts through code
* 🧪 Experiment with database operations
* 🔗 Connect MongoDB with Node.js
* 🧩 Understand Mongoose and ODM concepts
* 🏗️ Practice backend architecture
* 📝 Keep revision notes and mental models
* 🔄 Return to old concepts when building future projects

<<<<<<< Updated upstream
> **Learn → Implement → Break → Debug → Understand → Document → Reuse**
=======
| Stage | Topic                              |  Status   |
| :---: | ---------------------------------- | :-------: |
|  01   | Fundamentals, documents and BSON   | Learning  |
|  02   | CRUD, queries and update operators | Practised |
|  03   | Node.js and Mongoose               | Practised |
|  04   | Express integration                | Expanding |
|  05   | Aggregation and indexing           |   Next    |
|  06   | Advanced modeling and production   |   Next    |

## Contents

[Core concepts](#1-core-concepts) · [CRUD](#2-crud) · [Querying](#3-querying) · [Data modeling](#4-data-modeling) · [Mongoose](#5-mongoose) · [Express](#6-express-integration) · [Aggregation](#7-aggregation) · [Indexes](#8-indexes-and-performance) · [Production](#9-security-and-production) · [Revision](#10-five-minute-revision) · [Labs](#practical-learning-labs)
>>>>>>> Stashed changes

---

# 🗺️ Learning Roadmap

```text
                    ┌─────────────────────┐
                    │  MongoDB Fundamentals │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Databases & Collections │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Documents & BSON    │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │   CRUD Operations   │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Queries & Operators │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Node.js Integration │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │      Mongoose       │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Schemas & Models    │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Express + MongoDB   │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Backend Applications│
                    └─────────────────────┘
```

<<<<<<< Updated upstream
### 📈 Learning Progression
=======
| SQL         | MongoDB                      |
| ----------- | ---------------------------- |
| Database    | Database                     |
| Table       | Collection                   |
| Row         | Document                     |
| Column      | Field                        |
| Primary key | `_id`                        |
| JOIN        | `$lookup`, or embed the data |
>>>>>>> Stashed changes

| Stage | Area                    |    Status    |
| :---: | ----------------------- | :----------: |
|   01  | MongoDB Fundamentals    |  🟢 Learning |
|   02  | Databases & Collections |  🟢 Learning |
|   03  | Documents & BSON        |  🟢 Learning |
|   04  | CRUD Operations         | 🟢 Practiced |
|   05  | Queries & Updates       | 🟢 Practiced |
|   06  | Node.js Integration     | 🟢 Practiced |
|   07  | Mongoose                | 🟢 Practiced |
|   08  | Schemas & Models        | 🟢 Practiced |
|   09  | Express + MongoDB       | 🟡 Expanding |
|   10  | Aggregation             |    🔵 Next   |
|   11  | Indexing & Performance  |    🔵 Next   |
|   12  | Advanced Data Modeling  |    🔵 Next   |

---

# 🌱 1. MongoDB Fundamentals

## What is MongoDB?

MongoDB is a **document-oriented NoSQL database**.

Instead of organizing information primarily into rows and tables like a relational database, MongoDB stores data as **documents inside collections**.

```text
MongoDB
│
├── Database
│    │
│    ├── Collection
│    │     │
│    │     ├── Document
│    │     ├── Document
│    │     └── Document
│    │
│    └── Collection
│
└── Collection
```

<<<<<<< Updated upstream
### 🧩 Core Terminology
=======
| Task   | One           | Many           |
| ------ | ------------- | -------------- |
| Create | `insertOne()` | `insertMany()` |
| Read   | `findOne()`   | `find()`       |
| Update | `updateOne()` | `updateMany()` |
| Delete | `deleteOne()` | `deleteMany()` |
>>>>>>> Stashed changes

| MongoDB    | Concept                                      |
| ---------- | -------------------------------------------- |
| Database   | Container for collections                    |
| Collection | Group of documents                           |
| Document   | Individual data record                       |
| Field      | Key/value inside a document                  |
| `_id`      | Unique document identifier                   |
| BSON       | Binary representation of JSON-like documents |

<<<<<<< Updated upstream
### 🧠 Mental Model
=======
db.users.insertOne({ name: "Asha", age: 20 })
db.users.find({ age: 20 })
db.users.updateOne({ name: "Asha" }, { $set: { age: 21 } })
db.users.deleteOne({ name: "Asha" })
```

**Common update operators**

| Operator          | Effect                         |
| ----------------- | ------------------------------ |
| `$set` / `$unset` | Set or remove a field          |
| `$inc`            | Increase or decrease a number  |
| `$push` / `$pull` | Add to or remove from an array |
| `$addToSet`       | Add to an array only if absent |

> **Watch out:** `updateMany({}, ...)` and `deleteMany({})` affect every document. Run the filter with `find()` first.

## 3. Querying

Every query answers: **which documents, which fields, what order, how many?**

```javascript
db.users
  .find(
    { age: { $gte: 18 } }, // filter
    { name: 1, age: 1, _id: 0 }, // projection
  )
  .sort({ age: -1 }) // 1 ascending, -1 descending
  .skip(10)
  .limit(10);
```

| Group      | Operators                                          |
| ---------- | -------------------------------------------------- |
| Comparison | `$eq` `$ne` `$gt` `$gte` `$lt` `$lte` `$in` `$nin` |
| Logical    | `$and` `$or` `$not` `$nor`                         |
| Element    | `$exists` `$type`                                  |
| Array      | `$all` `$size` `$elemMatch`                        |

```javascript
// Conditions in one object are AND by default
db.users.find({ age: { $gte: 18 }, "address.city": "Pune" });

db.users.find({ $or: [{ age: 18 }, { age: 21 }] });

// $elemMatch: ONE array element must satisfy all conditions
db.students.find({
  scores: { $elemMatch: { subject: "DBMS", marks: { $gt: 80 } } },
});
```

> `skip()` slows down on deep pages. For large data, filter on the last value seen: `find({ _id: { $gt: lastId } }).sort({ _id: 1 }).limit(10)`.

## 4. Data modeling

**Rule: data that is read together is usually stored together.**

| Embed when                     | Reference when                       |
| ------------------------------ | ------------------------------------ |
| The data belongs to the parent | The data is shared by many documents |
| It is read with the parent     | It is often read on its own          |
| Its size stays small           | It can grow without limit            |

```javascript
// Embed
{ name: "Asha", address: { city: "Pune", pin: "411001" } }

// Reference
{ title: "My post", authorId: ObjectId("...") }
```

| Relationship                      | Typical choice                        |
| --------------------------------- | ------------------------------------- |
| One-to-one                        | Embed                                 |
| One-to-few (user → addresses)     | Embed an array                        |
| One-to-many (product → reviews)   | Reference from the child              |
| Many-to-many (students ↔ courses) | Array of IDs, or a linking collection |

## 5. Mongoose

Mongoose is an **ODM** (Object Data Modeling library). It adds schemas, validation and middleware on top of the official driver.
>>>>>>> Stashed changes

```text
Database
   ↓
Collection
   ↓
Document
   ↓
Fields
```

Remember:

> **Database contains Collections → Collections contain Documents → Documents contain Fields.**

---

# ✍️ 2. CRUD Operations

CRUD is the foundation of database interaction.

```text
       CRUD
        │
 ┌──────┼──────┐
 ↓      ↓      ↓
CREATE  READ  UPDATE  DELETE
```

| Operation | Purpose       | MongoDB       |
| --------- | ------------- | ------------- |
| 🟢 Create | Insert data   | `insertOne()` |
| 🔵 Read   | Retrieve data | `find()`      |
| 🟡 Update | Modify data   | `updateOne()` |
| 🔴 Delete | Remove data   | `deleteOne()` |

<<<<<<< Updated upstream
### Example

```javascript
db.users.find({
  name: "Jane Smith"
});

db.users.updateOne(
  { name: "John Doe" },
  { $set: { name: "Deepak Yadav" } }
);

db.users.deleteOne({
  name: "Deepak Yadav"
=======
const todoSchema = new mongoose.Schema(
  {
    name: { type: String, required: true, trim: true },
    desc: String,
    isDone: { type: Boolean, default: false },
  },
  { timestamps: true }, // adds createdAt and updatedAt
);

const Todo = mongoose.model("Todo", todoSchema); // collection: todos

async function main() {
  await mongoose.connect(process.env.MONGO_URI);

  const todo = await Todo.create({ name: "Revise MongoDB" });
  const pending = await Todo.find({ isDone: false }).lean();

  await Todo.findByIdAndUpdate(
    todo._id,
    { isDone: true },
    { new: true, runValidators: true },
  );

  await mongoose.disconnect();
}

main().catch(console.error);
```

**Remember**

- `lean()` returns plain objects. It is faster for read-only work, but has no `save()`.
- Update methods skip validators unless you set `runValidators: true`.
- Without `new: true`, `findByIdAndUpdate` returns the document **before** the update.
- `unique: true` creates an index. It is not a validator.
- `populate()` loads referenced documents using extra queries.

## 6. Express integration

```text
Request → Route → Controller → Model → MongoDB → Response (JSON or EJS view)
```

```javascript
app.use(express.json());

app.post("/todos", async (req, res) => {
  try {
    const { name, desc } = req.body ?? {}; // accept only expected fields
    const todo = await Todo.create({ name, desc });
    res.status(201).json(todo);
  } catch (err) {
    if (err.name === "ValidationError") {
      return res.status(400).json({ error: err.message });
    }
    console.error(err);
    res.status(500).json({ error: "Something went wrong" });
  }
>>>>>>> Stashed changes
});
```

### 🔍 Query Mental Model

Whenever writing a MongoDB operation, think:

<<<<<<< Updated upstream
```text
1️⃣ Which collection?
       ↓
2️⃣ Which documents?
       ↓
3️⃣ What filter?
       ↓
4️⃣ What operation?
       ↓
5️⃣ What should change / return?
```

This mental model becomes extremely useful as queries become more complex.
=======
A **pipeline** passes documents through stages, and each stage transforms the output of the previous one.

```javascript
db.orders.aggregate([
  { $match: { status: "delivered" } }, // filter early
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } }, // summarise
  { $sort: { total: -1 } },
  { $limit: 5 },
]);
```

| Stage              | SQL idea                  |
| ------------------ | ------------------------- |
| `$match`           | `WHERE` / `HAVING`        |
| `$group`           | `GROUP BY`                |
| `$project`         | `SELECT`                  |
| `$sort` / `$limit` | `ORDER BY` / `LIMIT`      |
| `$lookup`          | `LEFT OUTER JOIN`         |
| `$unwind`          | One row per array element |

## 8. Indexes and performance

An index lets MongoDB find documents without scanning the whole collection.

```javascript
db.users.createIndex({ email: 1 }, { unique: true });
db.orders.createIndex({ customerId: 1, createdAt: -1 });

db.orders
  .find({ customerId: 42 })
  .sort({ createdAt: -1 })
  .explain("executionStats");
```

- In `explain()`, `IXSCAN` means an index was used and `COLLSCAN` means a full scan.
- Compare `totalDocsExamined` with `nReturned`. They should be close.
- Order compound indexes by **Equality, Sort, Range** as a starting rule.
- Indexes speed up reads but cost storage and slower writes. Add them for real queries.

## 9. Security and production

- Keep credentials in `.env`, add it to `.gitignore`, and commit only `.env.example`.

```env
MONGO_URI=mongodb://127.0.0.1:27017/todoApp
```

- **Prevent query injection:** never pass `req.body` straight into a filter. An input such as `{ "$ne": null }` can change what the query matches. Validate that values have the expected type.
- Give the database user only the permissions it needs, and restrict network access in Atlas.
- Hash passwords (bcrypt or Argon2). Never store them as plain text.
- Single-document writes are atomic. Use **transactions** (replica set required) when several documents must change together.
- Plan backups and test restoring them.

## 10. Five-minute revision

| Question                    | Short answer                                                               |
| --------------------------- | -------------------------------------------------------------------------- |
| Collection vs document?     | A collection is a group of documents.                                      |
| What is `_id`?              | The unique, indexed identifier of a document.                              |
| `updateOne` without `$set`? | Rejected. Use an update operator, or `replaceOne` to replace the document. |
| Embed or reference?         | Decide by how data is read, written and grows.                             |
| Schema vs model?            | A schema defines rules; a model runs queries.                              |
| Driver vs Mongoose?         | The driver talks to MongoDB; Mongoose adds modeling on top.                |
| Why index?                  | To avoid scanning every document.                                          |
| Why `$match` first?         | Later stages get less data, and it can use an index.                       |

**Debugging checklist**

1. Is MongoDB running and the connection string correct?
2. Are you in the expected database and collection?
3. Does the filter return documents with `find()`?
4. Do the types match? `"21"` is not `21`.
5. Did you `await` the query?
>>>>>>> Stashed changes

---

# 🔎 3. MongoDB Querying

<<<<<<< Updated upstream
The next step after CRUD is learning how to **select exactly the data you need**.
=======
| Lab                     | Focus                             | Practice                                            |
| ----------------------- | --------------------------------- | --------------------------------------------------- |
| `CRUD Operations/`      | Shell operations                  | `createCollection`, inserts, `find`, update, delete |
| `Mongoose Intallation/` | Node.js with Mongoose             | Connect → Schema → Model → `save()`                 |
| `Exercise-1/`           | Node.js file system (not MongoDB) | Organising files by extension                       |
| `Exercise-2/`           | Application structure             | Employee model and views                            |
>>>>>>> Stashed changes

Important areas:

### Comparison Operators

```javascript
$eq
$ne
$gt
$gte
$lt
$lte
$in
$nin
```

Example:

```javascript
db.users.find({
  age: { $gte: 18 }
});
```

### Logical Operators

```javascript
$and
$or
$not
$nor
```

Example:

```javascript
db.users.find({
  $or: [
    { age: 18 },
    { age: 21 }
  ]
});
```

### Future Query Concepts

```text
Filters
  ↓
Comparison Operators
  ↓
Logical Operators
  ↓
Projection
  ↓
Sorting
  ↓
Pagination
  ↓
Complex Queries
```

---

# 🧱 4. Data Modeling

MongoDB's flexibility does not mean that data modeling becomes unimportant.

The key question is:

> **How should my application structure its data?**

Important concepts:

* Embedded documents
* Referenced documents
* One-to-one relationships
* One-to-many relationships
* Many-to-many relationships
* Denormalization
* Data duplication
* Access-pattern-driven design

### Embedding vs Referencing

```text
Embedding
─────────

User
 ├── name
 ├── email
 └── address
      ├── city
      └── country
```

versus:

```text
Referencing
───────────

User
 ├── name
 ├── email
 └── addressId ──────→ Address
                         ├── city
                         └── country
```

The correct choice depends heavily on **how the application reads and writes the data**.

---

# 🧩 5. Mongoose

Mongoose introduces an application-level structure on top of MongoDB.

```text
┌───────────────────────┐
│     Node.js App       │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│       Mongoose        │
│                       │
│ Schema → Model → Doc  │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│       MongoDB         │
└───────────────────────┘
```

## Schema

A schema defines the structure expected by the application.

```javascript
const TodoSchema = new mongoose.Schema({
  name: String,
  desc: String,
  isDone: Boolean,
});
```

## Model

A model provides the application interface for interacting with documents.

```javascript
const Todo = mongoose.model(
  "Todo",
  TodoSchema
);
```

## Document

A document represents an actual record.

```javascript
const todo = new Todo({
  name: "My First Todo",
  desc: "Hello Todo",
  isDone: true,
});

await todo.save();
```

### 🧠 Remember

```text
Schema
  ↓
Defines structure

Model
  ↓
Provides interface

Document
  ↓
Represents actual data
```

---

# 🔌 6. Connecting MongoDB to Node.js

The application communicates with MongoDB through a database connection.

```javascript
await mongoose.connect(
  "mongodb://localhost:27017/todoApp"
);
```

### Architecture

```text
        Client
          │
          ▼
   ┌──────────────┐
   │   Express    │
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ Node.js Logic│
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │   Mongoose   │
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │   MongoDB    │
   └──────────────┘
```

This is the foundation of many Node.js backend applications.

---

# 🌐 7. Express + MongoDB + EJS

The repository also explores the relationship between Express routes and rendered views.

```text
Request
   ↓
Express Route
   ↓
Application Logic
   ↓
Database
   ↓
Data
   ↓
EJS Template
   ↓
HTML Response
```

### Example architecture

```text
Browser
   │
   │ HTTP Request
   ▼
Express
   │
   ▼
Controller / Logic
   │
   ▼
MongoDB
   │
   ▼
Data
   │
   ▼
EJS
   │
   ▼
Rendered HTML
```

This helps connect database concepts with actual web development.

---

# 🗂️ Repository Structure

```text
MongoDB-Learning/
│
├── 📁 CRUD Operations/
│   └── crud.mongodb.js
│
├── 📁 Exercise-1/
│   ├── index.js
│   ├── 📁 gif/
│   ├── 📁 pdf/
│   └── 📁 xlsx/
│
├── 📁 Exercise-2/
│   ├── index.js
│   ├── 📁 models/
│   │   └── employee.js
│   └── 📁 views/
│
├── 📁 Mongoose Intallation/
│   ├── index.js
│   ├── 📁 models/
│   │   └── Todo.js
│   ├── package.json
│   └── package-lock.json
│
├── 📁 public/
├── 📁 views/
│
├── 📄 main.js
├── 📄 package-lock.json
├── 📄 .gitignore
└── 📕 MongoDB Handbook.pdf
```

> ⚠️ `Mongoose Intallation` is the directory name currently used in the repository.

---

# 🧪 Practical Learning Labs

## `CRUD Operations/`

🎯 **Focus:** MongoDB shell/database operations

Practice includes:

```text
createCollection()
insertOne()
insertMany()
find()
updateOne()
deleteOne()
```

---

## `Mongoose Intallation/`

🎯 **Focus:** MongoDB + Node.js + Mongoose

Practice includes:

```text
mongoose.connect()
        ↓
Schema
        ↓
Model
        ↓
Document
        ↓
save()
```

This represents the transition from:

> **Database commands → Application-level database programming**

---

## `Exercise-1/`

🎯 **Focus:** Node.js file-system programming

The exercise works with files and organizes them according to file extensions.

Although it is not a MongoDB-specific exercise, it belongs to the broader Node.js/backend learning journey.

---

## `Exercise-2/`

🎯 **Focus:** Node.js + Mongoose-oriented application structure

Includes:

* Application entry point
* Models
* Views
* Package configuration

The `employee` model demonstrates separating **data structure from application logic**.

---

# 🆚 MongoDB vs SQL

A useful mental translation:

```text
SQL                         MongoDB
────────────────────────────────────────
Database              →     Database
Table                 →     Collection
Row                   →     Document
Column                →     Field
Primary Key           →     _id
JOIN                  →     Embedding / Referencing
Schema                →     Flexible document structure
```

⚠️ Do not think:

> "MongoDB is SQL with different syntax."

Instead:

> **MongoDB uses a different data model and encourages different modeling decisions.**

---

# ⚡ MongoDB Driver vs Mongoose

These concepts are related but should not be confused.

### MongoDB Driver

```text
Node.js
   ↓
MongoDB Driver
   ↓
MongoDB
```

The driver provides direct programmatic communication with MongoDB.

### Mongoose

```text
Node.js
   ↓
Mongoose
   ↓
MongoDB Driver
   ↓
MongoDB
```

Mongoose adds an ODM layer with concepts such as:

* Schemas
* Models
* Validation
* Middleware
* Application-level structure

### 🧠 Quick Rule

```text
Driver  → Direct database interaction
Mongoose → Structured application-level modeling
```

---

# 🔐 Environment Variables

Never commit database credentials.

Use:

```env
MONGO_URI=mongodb://localhost:27017/myDatabase
```

For MongoDB Atlas:

```env
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>/<database>
```

Keep:

```text
.env
```

out of Git.

Instead commit:

```text
.env.example
```

with placeholder values.

---

# 🛠️ Running the Examples

Install dependencies:

```bash
npm install
```

Run the root application:

```bash
node main.js
```

For the Mongoose example:

```bash
cd "Mongoose Intallation"
npm install
node index.js
```

Make sure MongoDB is running locally when using:

```text
mongodb://localhost:27017/
```

---

# 📖 Quick MongoDB Reference

### Select database

```javascript
use myDatabase
```

<<<<<<< Updated upstream
### Create collection

```javascript
db.createCollection("users")
```

### Insert

```javascript
db.users.insertOne({
  name: "Deepak",
  age: 20
})
```

### Read

```javascript
db.users.find()
```

### Filter

```javascript
db.users.find({
  age: 20
})
```

### Update

```javascript
db.users.updateOne(
  { name: "Deepak" },
  { $set: { age: 21 } }
)
```

### Delete

```javascript
db.users.deleteOne({
  name: "Deepak"
})
```

---

# 🧠 My MongoDB Mental Models

These are the concepts I want to remember rather than memorizing syntax.

### Model 1 — Database Structure

```text
Database
   ↓
Collection
   ↓
Document
   ↓
Field
```

### Model 2 — CRUD

```text
CREATE → READ → UPDATE → DELETE
```

### Model 3 — Mongoose

```text
Connect
  ↓
Schema
  ↓
Model
  ↓
Document
  ↓
Query / Save / Update / Delete
```

### Model 4 — Backend

```text
Client
  ↓
Express
  ↓
Application Logic
  ↓
Mongoose
  ↓
MongoDB
```

### Model 5 — Query Thinking
=======
## Future Learning Path

| Area          | Topics                                                                             |
| ------------- | ---------------------------------------------------------------------------------- |
| Querying      | Array and nested-document queries, projection, sorting, pagination                 |
| Aggregation   | `$match`, `$group`, `$project`, `$sort`, `$lookup`, `$unwind`                      |
| Data modeling | Relationships, denormalization, access-pattern-driven design                       |
| Performance   | Compound indexes, explain plans, read and write performance                        |
| Production    | Atlas, authentication, authorization, transactions, backups, connection management |
>>>>>>> Stashed changes

```text
Collection
     ↓
Filter
     ↓
Operation
     ↓
Result
```

---

# 📚 Learning Method

For every new concept, follow this loop:

```text
        ┌─────────────┐
        │  📖 Learn   │
        └──────┬──────┘
               ↓
        ┌─────────────┐
        │ 🧠 Understand│
        └──────┬──────┘
               ↓
        ┌─────────────┐
        │ 💻 Implement│
        └──────┬──────┘
               ↓
        ┌─────────────┐
        │ 🧪 Experiment│
        └──────┬──────┘
               ↓
        ┌─────────────┐
        │ 🐛 Debug    │
        └──────┬──────┘
               ↓
        ┌─────────────┐
        │ 📝 Document │
        └──────┬──────┘
               │
               └──────────────→ 🔁 Repeat
```

The objective is:

> **Don't just remember the syntax. Understand the system behind the syntax.**

---

# 🚀 Future Learning Path

The repository will gradually expand toward production-level MongoDB knowledge.

```text
                    MongoDB
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
     Queries        Modeling       Mongoose
        │              │              │
        ↓              ↓              ↓
   Operators       Relations       Validation
        │              │              │
        ↓              ↓              ↓
  Projection      Embedding      Middleware
        │          vs Reference       │
        ↓              │              ↓
    Sorting            │          Transactions
        │              │
        ↓              ↓
   Pagination      Data Design
        │
        └──────────────┬──────────────┘
                       ↓
                 Aggregation
                       ↓
                    Indexes
                       ↓
                 Performance
                       ↓
                MongoDB Atlas
                       ↓
                Production APIs
```

### 🔭 Topics to Explore

#### 🔎 Querying

* Query operators
* Comparison operators
* Logical operators
* Array queries
* Nested document queries
* Projection
* Sorting
* Pagination

#### 📊 Aggregation

* Aggregation pipeline
* `$match`
* `$group`
* `$project`
* `$sort`
* `$lookup`
* `$unwind`

#### 🧱 Data Modeling

* Embedding
* Referencing
* One-to-one
* One-to-many
* Many-to-many
* Denormalization
* Access-pattern-driven design

#### ⚡ Performance

* Indexes
* Compound indexes
* Query optimization
* Explain plans
* Read/write performance

#### 🔐 Production

* MongoDB Atlas
* Authentication
* Authorization
* Transactions
* Backups
* Security
* Connection management
* Environment configuration

---

# 📕 Reference Material

The repository includes:

**MongoDB Handbook.pdf**

Use the handbook together with the practical examples.

### Recommended workflow

```text
📕 Read
 ↓
🧠 Understand
 ↓
💻 Code
 ↓
🧪 Test
 ↓
🔍 Inspect result
 ↓
🔧 Modify
 ↓
📝 Record learning
```

---

# 🧰 Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/EJS-B4CA65?style=flat-square&logo=ejs&logoColor=black" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
</p>

---

# 👨‍💻 Author

**Deepak Yadav**

Computer Engineering Student
Software Engineering • Backend • Full-Stack • AI/ML

<<<<<<< Updated upstream
---

<p align="center">

### 🌱 Learning MongoDB one concept at a time.

**Learn. Build. Debug. Understand. Repeat.**

</p>
---

## 📜 License

This repository is primarily maintained for **personal learning and technical reference**.
=======
This repository is primarily maintained for personal learning and technical reference.
>>>>>>> Stashed changes
