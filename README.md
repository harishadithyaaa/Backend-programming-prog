# Library Resource Management Desk Application

A simple academic Web Technology / Backend Programming practical project demonstrating HTML, CSS, JavaScript validation, JSON file handling, Node.js + Express.js, and React.js across Experiments 1 to 4.

## Project Structure

```
library_resource_management/
├── README.md
├── package.json
├── exp1/
│   ├── index.html
│   └── style.css
├── exp2/
│   ├── index.html
│   ├── script.js
│   └── user.json
├── exp3/
│   ├── server.js
│   └── alter.json
└── exp4/
    ├── index.html
    ├── vite.config.js
    ├── server.js
    ├── count.json
    └── src/
        ├── main.jsx
        ├── app.jsx
        └── style.css
```

## Installation

1. Open a terminal inside the `library_resource_management` folder.
2. Install dependencies:
   ```bash
   npm install
   ```

## Running Each Experiment

### Experiment 1: HTML and CSS
- Open `exp1/index.html` directly in a web browser, OR start the Express server (`npm start`) and visit:
  `http://localhost:5000/exp1`

### Experiment 2: JavaScript Validation and JSON Storage (`user.json`)
1. Start the Express server:
   ```bash
   npm start
   ```
2. Open `http://localhost:5000/exp2` in your browser.
3. Test form validation (empty fields, name > 40 characters, invalid email, duplicate email) and submit valid records to save them into `exp2/user.json`.

### Experiment 3: Express.js and JSON Operations (`user.json` and `alter.json`)
1. Start the Express server:
   ```bash
   npm run exp3
   ```
2. Available REST API endpoints on `http://localhost:5000`:
   - `GET /api/users` — Read all records from `exp2/user.json`
   - `POST /api/users` — Validate and add a new user to `exp2/user.json`
   - `PUT /api/users/:id` — **Update**: Update an existing user record in `exp2/user.json`
   - `GET /api/alter` — Read all altered records from `exp3/alter.json`
   - `POST /api/alter/:id` — **Alter**: Save altered resource info in `exp3/alter.json` without modifying `exp2/user.json`
   - `DELETE /api/users/:id` — **Delete**: Remove the user record from both `exp2/user.json` and `exp3/alter.json`

### Experiment 4: React.js Update Counter (`count.json`)
1. In Terminal 1, start the Express server:
   ```bash
   npm run exp4:server
   ```
   *(Or keep `npm start` running — `exp3/server.js` also supports all Experiment 4 routes.)*
2. In Terminal 2, start the React Vite client:
   ```bash
   npm run exp4:client
   ```
3. Open `http://localhost:5173` in your browser.
4. Click **Update** next to any user, save the changes, and observe:
   - Updated data in `exp2/user.json`
   - Incremented per-user count in `exp4/count.json`
   - Thank-you message with the user's total update count.
# Backend-programming-prog
