# 🍃 MongoDB Learning & Revision Guide

> A practical learning repository and technical reference for MongoDB, data modeling, CRUD, Mongoose, and backend integration with Node.js and Express.

<p align="center">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white" alt="Mongoose" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

---

## About This Repository

This is my MongoDB learning lab and evolving reference: hands-on exercises, application examples and concise notes. The focus is on both the syntax and the design decisions behind a document database.

```text
Learn → Understand → Implement → Experiment → Debug → Document → Reuse
```

## Learning Roadmap

```text
Fundamentals → CRUD → Querying → Data Modeling → Mongoose
                                                    ↓
Production ← Indexes ← Aggregation ← Express Integration
```

| Stage | Topic                              |    Status    |
| :---: | ---------------------------------- | :----------: |
|  01   | Fundamentals, documents and BSON   | 🟢 Learning  |
|  02   | CRUD, queries and update operators | ✅ Practised |
|  03   | Node.js and Mongoose               | ✅ Practised |
|  04   | Express integration                | 🟡 Expanding |
|  05   | Aggregation and indexing           |   🔵 Next    |
|  06   | Advanced modeling and production   |   🔵 Next    |

## Contents

[Core concepts](#1-core-concepts) · [CRUD](#2-crud) · [Querying](#3-querying) · [Data modeling](#4-data-modeling) · [Mongoose](#5-mongoose) · [Express](#6-express-integration) · [Aggregation](#7-aggregation) · [Indexes](#8-indexes-and-performance) · [Production](#9-security-and-production) · [Revision](#10-five-minute-revision) · [Labs](#practical-learning-labs)

---

## 1. Core concepts

MongoDB is a **document database**. It stores JSON-like documents (as BSON, a binary format) inside collections.

```text
Database → Collection → Document → Field
```

| SQL         | MongoDB                      |
| ----------- | ---------------------------- |
| Database    | Database                     |
| Table       | Collection                   |
| Row         | Document                     |
| Column      | Field                        |
| Primary key | `_id`                        |
| JOIN        | `$lookup`, or embed the data |

```javascript
{
  _id: ObjectId("..."),            // unique, indexed automatically
  name: "John",
  skills: ["js", "node"],          // array
  address: { city: "Pune" }        // embedded document
}
```

- A **flexible schema** means documents in one collection can differ. Your application should still enforce a shape.
- One document can be at most **16 MB**.

## 2. CRUD

```text
Which collection → Which documents → What operation → What changes or returns
```

| Task   | One           | Many           |
| ------ | ------------- | -------------- |
| Create | `insertOne()` | `insertMany()` |
| Read   | `findOne()`   | `find()`       |
| Update | `updateOne()` | `updateMany()` |
| Delete | `deleteOne()` | `deleteMany()` |

```javascript
use myDatabase
db.createCollection("users")   // optional: first insert also creates it

db.users.insertOne({ name: "John", age: 20 })
db.users.find({ age: 20 })
db.users.updateOne({ name: "John" }, { $set: { age: 21 } })
db.users.deleteOne({ name: "John" })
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
{ name: "John", address: { city: "Pune", pin: "411001" } }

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

```text
Driver:    Node.js → MongoDB Driver → MongoDB              (direct access)
Mongoose:  Node.js → Mongoose → MongoDB Driver → MongoDB   (structured modeling)
```

```text
Schema (shape and rules) → Model (query interface) → Document (one record)
```

```javascript
const mongoose = require("mongoose");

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
});
```

To render a page instead of JSON, use `res.render("todos", { todos })` with EJS.

## 7. Aggregation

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

---

## Practical Learning Labs

| Lab                     | Focus                             | Practice                                            |
| ----------------------- | --------------------------------- | --------------------------------------------------- |
| `CRUD Operations/`      | Shell operations                  | `createCollection`, inserts, `find`, update, delete |
| `Mongoose Intallation/` | Node.js with Mongoose             | Connect → Schema → Model → `save()`                 |
| `Exercise-1/`           | Node.js file system (not MongoDB) | Organising files by extension                       |
| `Exercise-2/`           | Application structure             | Employee model and views                            |

## Repository Structure

```text
MongoDB-Learning/
├── CRUD Operations/
│   └── crud.mongodb.js
├── Exercise-1/
│   ├── index.js
│   └── gif/  pdf/  xlsx/
├── Exercise-2/
│   ├── index.js
│   ├── models/employee.js
│   └── views/
├── Mongoose Intallation/
│   ├── index.js
│   ├── models/Todo.js
│   └── package.json
├── public/
├── views/
├── main.js
└── MongoDB Handbook.pdf
```

> `Mongoose Intallation` is the directory name currently used in the repository.

## Running the Examples

```bash
# Root application
npm install
node main.js

# Mongoose example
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

# 📝 Personal Learning Notes

For every new MongoDB concept, document it using:

```text
Concept:
────────────────────────────

What is it?

Why does it exist?

When should I use it?

How does it work?

Basic syntax:

Small example:

Common mistakes:

Performance considerations:

Where did I use it?
```

This turns the repository into a **personal knowledge base** rather than a collection of copied tutorials.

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

# 📊 Repository Philosophy

This repository is intentionally **evolving**.

New concepts will be added as I learn them, and existing examples may be refactored as my understanding improves.

```text
Beginner
   ↓
Understand
   ↓
Implement
   ↓
Experiment
   ↓
Build
   ↓
Optimize
   ↓
Production Thinking
```

> **The code is the experiment.
> The README is the memory.
> The concepts are the real asset.**

---

# 👨‍💻 Author

**Deepak Yadav**

Computer Engineering Student
Software Engineering • Backend • Full-Stack • AI/ML

---

<p align="center">

### 🌱 Learning MongoDB one concept at a time.

**Learn. Build. Debug. Understand. Repeat.**

</p>

---

## License

This repository is primarily maintained for **personal learning and technical reference**.