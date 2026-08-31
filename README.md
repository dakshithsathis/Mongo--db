# MongoDB Practical

Understanding the basics of MongoDB commands through a Student Database, and applying them in a real-world Library Management System use case.

---

## 1. Database & Collection Setup

```
C:\Users\daksh>mongosh

test> use studentDB
studentDB> db.createCollection("students")
```

**Output:**
```
switched to db studentDB
{ ok: 1 }
```

---

## 2. Insert Operations

### Insert One Document

```javascript
db.students.insertOne({
  name: "Aditi Sharma",
  age: 21,
  course: "MERN Stack",
  status: "ongoing"
})
```

**Output:**
```
{
  acknowledged: true,
  insertedId: ObjectId('6a953b751ac4c93e4a31a614')
}
```

### Insert Multiple Documents

```javascript
db.students.insertMany([
  { name: "Rahul Verma", age: 22, course: "MERN Stack", status: "ongoing" },
  { name: "Sneha Iyer", age: 20, course: "Data Science", status: "completed" },
  { name: "Karthik Raj", age: 23, course: "MERN Stack", status: "completed" },
  { name: "Priya Nair", age: 24, course: "UI/UX Design", status: "ongoing" }
])
```

**Output:**
```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6a953b911ac4c93e4a31a615'),
    '1': ObjectId('6a953b911ac4c93e4a31a616'),
    '2': ObjectId('6a953b911ac4c93e4a31a617'),
    '3': ObjectId('6a953b911ac4c93e4a31a618')
  }
}
```

---

## 3. Read Operations

### Fetch All Documents

```javascript
db.students.find().pretty()
```

**Output:**
```
[
  { name: 'Aditi Sharma', age: 21, course: 'MERN Stack', status: 'ongoing' },
  { name: 'Rahul Verma', age: 22, course: 'MERN Stack', status: 'ongoing' },
  { name: 'Sneha Iyer', age: 20, course: 'Data Science', status: 'completed' },
  { name: 'Karthik Raj', age: 23, course: 'MERN Stack', status: 'completed' },
  { name: 'Priya Nair', age: 24, course: 'UI/UX Design', status: 'ongoing' }
]
```

### Fetch With a Filter

```javascript
db.students.find({ course: "MERN Stack" })
```

**Output:**
```
[
  { name: 'Aditi Sharma', age: 21, course: 'MERN Stack', status: 'ongoing' },
  { name: 'Rahul Verma', age: 22, course: 'MERN Stack', status: 'ongoing' },
  { name: 'Karthik Raj', age: 23, course: 'MERN Stack', status: 'completed' }
]
```

---

## 4. Update Operations

### Update a Single Document

```javascript
db.students.updateOne(
  { name: "Aditi Sharma" },
  { $set: { status: "completed" } }
)
```

**Output:**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

### Update Multiple Documents

```javascript
db.students.updateMany(
  { course: "MERN Stack" },
  { $set: { status: "completed" } }
)
```

**Output:**
```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 3,
  modifiedCount: 1,
  upsertedCount: 0
}
```

---

## 5. Delete Operations

### Delete One Document

```javascript
db.students.deleteOne({ name: "Karthik Raj" })
```

**Output:**
```
{ acknowledged: true, deletedCount: 1 }
```

### Delete All Documents (practice only)

```javascript
db.students.deleteMany({})
```

**Output:**
```
{ acknowledged: true, deletedCount: 4 }
```

---

## 6. Query Operators

### `$gt` — Greater Than

```javascript
db.students.find({ age: { $gt: 21 } })
```

### `$lt` — Less Than

```javascript
db.students.find({ age: { $lt: 22 } })
```

### `$in` — Matches Any Value in a List

```javascript
db.students.find({ course: { $in: ["MERN Stack", "Data Science"] } })
```

### `$and` — All Conditions Must Match

```javascript
db.students.find({
  $and: [{ course: "MERN Stack" }, { status: "completed" }]
})
```

### `$or` — Any Condition Can Match

```javascript
db.students.find({
  $or: [{ age: { $lt: 21 } }, { status: "completed" }]
})
```

### `$exists` — Checks If a Field Exists

```javascript
db.students.find({ scholarship: { $exists: true } })
```

**Output:** `[]` (no documents have a `scholarship` field)

---

## 7. Use Case: Library Management System

**Database:** `libraryDB`  |  **Collection:** `books`

### Setup & Insert Records

```javascript
use libraryDB

db.books.insertMany([
  {
    title: "Clean Code",
    author: "Robert C. Martin",
    genre: "Programming",
    copiesAvailable: 3,
    borrowedBy: null,
    status: "available"
  },
  {
    title: "Atomic Habits",
    author: "James Clear",
    genre: "Self-help",
    copiesAvailable: 0,
    borrowedBy: "Rahul Verma",
    status: "borrowed"
  },
  {
    title: "The Pragmatic Programmer",
    author: "Andrew Hunt",
    genre: "Programming",
    copiesAvailable: 2,
    borrowedBy: null,
    status: "available"
  }
])
```

### Search Operations

```javascript
db.books.find({ genre: "Programming" })
db.books.find({ status: "borrowed" })
db.books.find({ copiesAvailable: { $gt: 1 } })
```

### Update — Borrowing a Book

```javascript
db.books.updateOne(
  { title: "Clean Code" },
  {
    $set: { status: "borrowed", borrowedBy: "Priya Nair" },
    $inc: { copiesAvailable: -1 }
  }
)
```

### Update — Returning a Book

```javascript
db.books.updateOne(
  { title: "Atomic Habits" },
  {
    $set: { status: "available", borrowedBy: null },
    $inc: { copiesAvailable: 1 }
  }
)
```

### Combined Query — Available Programming Books

```javascript
db.books.find({
  $and: [
    { genre: "Programming" },
    { status: "available" }
  ]
})
```

---

## 8. Key Takeaways

- MongoDB stores data as flexible **documents** inside **collections**, avoiding rigid table schemas.
- CRUD operations (`insertOne`/`insertMany`, `find`/`findOne`, `updateOne`/`updateMany`, `deleteOne`/`deleteMany`) cover the core interactions with data.
- **Query operators** (`$gt`, `$lt`, `$in`, `$and`, `$or`, `$exists`) allow precise filtering beyond simple equality matches.
- Real-world systems, like a library or e-commerce catalog, map naturally onto MongoDB's document model.

## Tools Used

- MongoDB Community Server 8.3.8
- MongoDB Shell (`mongosh`) 2.10.0
- Windows Command Prompt

## Author

Dakshith
