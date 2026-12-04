
# ELEC 3 - Node.js Activities

**Name:** Ma. Jamaica LJ J. Lago  
**Section:** IV-BSIT A  
**Course:** ELEC 3 - Node.js  
**Set:** 1 and 2

## Project Overview

This repository contains my ELEC 3 Node.js activities for Set 1 and Set 2.

Set 1 covers npm package management, JavaScript modules, command-line arguments, and file system operations.

Set 2 covers HTTP servers, REST-style APIs, CRUD operations, middleware, and API testing.

## Set 1 Activities

| Activity | Description | Folder |
|---|---|---|
| N1 - Project Setup | Initialize a Node.js project, install npm packages, and run an application using npm start. | [N1](set1/n1-setup) |
| N2 - Modular Calculator | Perform five mathematical operations using custom Node.js modules. | [N2](set1/n2-calculator) |
| N3 - File Manager | Create, read, update, delete, and list text files using fs and path. | [N3](set1/n3-file-manager) |

## How to Run

### N1 - Project Setup

```bash
cd set1/n1-setup
npm install
npm start
```

### N2 - Modular Calculator

```bash
cd set1/n2-calculator
node index.js add 12 8
node index.js subtract 12 8
node index.js multiply 12 8
node index.js divide 12 8
node index.js average 12 8
```

### N3 - File Manager

```bash
cd set1/n3-file-manager
node index.js list
node index.js read notes.txt
node index.js create sample.txt "Hello Node.js"
node index.js update sample.txt "Updated content"
node index.js delete sample.txt
```

## Screenshots

### N1 - Project Setup
![N1 Output](set1/n1-setup/screenshots/npm_start_output.png)

### N2 - Modular Calculator
![N2 Output](set1/n2-calculator/screenshots/calculator_operations.png)

### N3 - File Manager
![N3 Output](set1/n3-file-manager/screenshots/set1n3-file-manager_screenshots_list.png)
## Technologies Used

- Node.js
- JavaScript
- npm
- Visual Studio Code
- Git and GitHub

## Author

Ma. Jamaica LJ J. Lago  
IV-BSIT A



## Set 2 - Node.js

### N4 - Basic HTTP Server

**Description:** A Node.js HTTP server that serves different HTML pages based on the requested URL.

**Features:**
- Runs on port 8000
- Displays a home page with my name and section
- Provides an About page with a short introduction
- Provides a Contact page
- Returns a 404 status code for unknown routes

**How to Run:**

`node set2/n4-server/server.js`

**Activity Folder:** [N4 Basic HTTP Server](set2/n4-server/)

**Available Routes:**

| Route | Page | Status |
|---|---|---|
| `/` | Home | 200 |
| `/about` | About | 200 |
| `/contact` | Contact | 200 |
| `/missing` | Page not found | 404 |


### N4 Screenshots

**Home Page**

![Home Page](set2/n4-server/screenshots/n4-home.png)

**About Page**

![About Page](set2/n4-server/screenshots/n4-about.png)

**Contact Page**

![Contact Page](set2/n4-server/screenshots/n4-contact.png)

**404 Not Found Page**

![404 Page](set2/n4-server/screenshots/n4-404.png)



### N5 - REST API for Books

**Description:** A Node.js REST API that manages book records.

**Features:**
- GET all books
- GET a book by ID
- POST a new book
- PUT to update a book
- DELETE a book
- JSON responses with HTTP status codes

**API Endpoints:**

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/books | Display all books |
| GET | /api/books/:id | Find a book by ID |
| POST | /api/books | Add a new book |
| PUT | /api/books/:id | Update a book |
| DELETE | /api/books/:id | Delete a book |

**How to Run:**

`node set2/n5-api/server.js`

**Server URL:** http://127.0.0.1:8001/api/books

**Activity Folder:** [N5 REST API](set2/n5-api/)


### N5 Screenshots

**GET All Books**

![GET All Books](set2/n5-api/screenshots/n5-get-all.png)

**GET Book by ID**

![GET Book by ID](set2/n5-api/screenshots/n5-get-id.png)

**POST - Create Book**

![POST Book](set2/n5-api/screenshots/n5-post.png)

**PUT - Update Book**

![PUT Book](set2/n5-api/screenshots/n5-put.png)

**DELETE - Remove Book**

![DELETE Book](set2/n5-api/screenshots/n5-delete.png)




### N6 - Middleware and API Testing

**Description:** A Node.js Books API that demonstrates request logging and JSON response header middleware.

**Features:**
- GET all books and GET book by ID
- POST to create a book
- PUT to update a book
- DELETE to remove a book
- Log HTTP requests with timestamps
- Set JSON response headers
- Test API endpoints using Thunder Client

**Middleware:**
1. Request Logger - Displays HTTP method, URL, and timestamp in the terminal.
2. JSON Header Middleware - Sets the response Content-Type to application/json.

**API Endpoints:**

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/books | Display all books |
| GET | /api/books/:id | Find a book |
| POST | /api/books | Add a book |
| PUT | /api/books/:id | Update a book |
| DELETE | /api/books/:id | Delete a book |

**How to Run:**

`node set2/n6-middleware/server.js`

**Server URL:** http://127.0.0.1:8002/api/books

**Activity Folder:** [N6 Middleware](set2/n6-middleware/)

**Written Answers:** [N6 Answers](set2/n6-middleware/N6_answers.docx)

### N6 Screenshots

**GET All Books**

![GET All](set2/n6-middleware/screenshots/n6-get-all.png)

**GET Book by ID**

![GET by ID](set2/n6-middleware/screenshots/n6-get-id.png)

**POST Book**

![POST](set2/n6-middleware/screenshots/n6-post.png)

**PUT Book**

![PUT](set2/n6-middleware/screenshots/n6-put.png)

**DELETE Book**

![DELETE](set2/n6-middleware/screenshots/n6-delete.png)

**Request Logger Middleware**

![Logger](set2/n6-middleware/screenshots/n6-logger.png)


**JSON Header Middleware**

![N6 JSON Header](set2/n6-middleware/screenshots/n6-json-header.png)



