# Library Management System

A full-stack web application for managing library member and book records, built with Node.js, Express, EJS, and MongoDB.

## Features

- Add member records with book and author information.
- View stored records and creation timestamps.
- Edit the author field of an existing record.
- Delete records from the database.
- Render server-side pages using EJS templates.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Node.js, Express |
| Frontend | EJS, HTML, CSS |
| Database | MongoDB, Mongoose |
| Configuration | dotenv |
| HTTP form actions | method-override |

## Architecture

```mermaid
flowchart LR
    A[Browser] --> B[Express routes]
    B --> C[EJS views]
    B --> D[Mongoose model]
    D --> E[(MongoDB)]
    C --> A
```

## Getting started

**Prerequisites:** Node.js, npm, and access to a MongoDB database.

1. Clone the repository and install dependencies.

   ```bash
   git clone https://github.com/yash-raghu/Library-Management-System.git
   cd Library-Management-System
   npm ci
   ```

2. Create a local `.env` file in the repository root.

   ```dotenv
   ATLAS_URL=mongodb://127.0.0.1:27017/chat
   ```

   Start a local MongoDB instance for the example above, or use your own MongoDB connection string. Never commit credentials.

3. Start the server.

   ```bash
   node index.js
   ```

4. Open [http://localhost:8080/chats](http://localhost:8080/chats) to manage records.

## Routes

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Home page |
| GET | `/chats` | List records |
| GET | `/chats/new` | New record form |
| POST | `/chats` | Create a record |
| GET | `/chats/:id/edit` | Edit form |
| PUT | `/chats/:id` | Update the author field |
| DELETE | `/chats/:id` | Delete a record |

## Project structure

```text
Library-Management-System/
├── models/chat.js       # Mongoose schema
├── public/style.css    # Styles
├── views/              # EJS page templates
├── index.js            # Express application
├── init.js             # Example local database seed
└── package.json        # Dependencies
```

## Project status

This is a learning project demonstrating server-side rendering, database persistence, and CRUD operations. Authentication, book lending workflows, search backend, and automated tests are not implemented. Use the records page directly rather than relying on the unfinished homepage navigation.
