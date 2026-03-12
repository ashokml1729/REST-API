# 🔐 REST API - CRUD Operations

A **Node.js Express** web app that demonstrates full **CRUD operations** (Create, Read, Update, Delete) against a REST API using Axios and Bearer token authentication. The UI lets you interact with all HTTP methods directly from the browser.

## 📖 How It Works

- Visit the app in your browser
- Enter an **ID**, **Secret**, and **Score** in the form
- Click any of the colored buttons to trigger a specific HTTP method
- The API response is displayed at the top of the page in real time

## 🔁 API Routes

| Button    | Route            | HTTP Method | Operation                       |
| --------- | ---------------- | ----------- | ------------------------------- |
| 🟢 GET    | `/get-secret`    | `GET`       | Fetch a secret by ID            |
| 🔵 POST   | `/post-secret`   | `POST`      | Create a new secret             |
| 🟣 PUT    | `/put-secret`    | `PUT`       | Fully replace a secret by ID    |
| 🟡 PATCH  | `/patch-secret`  | `PATCH`     | Partially update a secret by ID |
| 🔴 DELETE | `/delete-secret` | `DELETE`    | Delete a secret by ID           |

## 🗂️ Project Structure

```
├── views/
│   └── index.ejs         # UI template with form and response area
├── index.js              # Express server & API logic
├── package.json          # Dependencies
└── package-lock.json     # Lockfile
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) installed
- [Postman](https://www.postman.com/downloads/) (recommended to generate credentials)

### Installation

```bash
# Clone the repo
git clone https://github.com/ashokml1729/REST-API.git

# Navigate into the project
cd rest-api

# Install dependencies
npm install
```

## 🔑 Setting Up Credentials

> ⚠️ The **username, password, API key, and Bearer token** in `index.js` have an **expiry date** and will stop working over time. You must regenerate them before running the project.

Follow these steps using the [Secrets API documentation](https://secrets-api.appbrewery.com/) or Postman:

**Step 1 — Register a new account:**

```
POST https://secrets-api.appbrewery.com/register
Body: { "username": "your_username", "password": "your_password" }
```

**Step 2 — Generate an API Key:**

```
GET https://secrets-api.appbrewery.com/generate-api-key
```

**Step 3 — Generate a Bearer Token:**

```
POST https://secrets-api.appbrewery.com/get-auth-token
Body: { "username": "your_username", "password": "your_password" }
```

**Step 4 — Update `index.js` with your new credentials:**

```js
const yourUsername = "your_new_username";
const yourPassword = "your_new_password";
const yourAPIKey = "your_new_api_key";
const yourBearerToken = "your_new_bearer_token";
```

> 💡 Tip: Use [Postman](https://www.postman.com/downloads/) to easily make the above requests and copy the responses into your `index.js`.

### Run the server

```bash
node index.js
```

Then open your browser and go to:

```
http://localhost:3000
```

## 🛠️ Built With

- **Node.js** — Runtime environment
- **Express.js** — Web server framework
- **Axios** — HTTP client for API requests
- **EJS** — Templating engine for rendering responses

## 📄 License

This project is open source and free to use.
