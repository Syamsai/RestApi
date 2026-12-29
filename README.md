# RestApi

A minimal **Express 5** server written as an ES module. It is a starting point for building a REST API with Node.js.

## Getting started

```bash
npm install
npm start            # Server is running at port 5111
```

Then open http://localhost:5111 and you should see `I'm up!`.

## Endpoints

| Method | Route | Response |
|---|---|---|
| any (`app.all`) | `/` | `I'm up!`. The request and response objects are also logged to the console. |

## Tech stack

- Node.js with ES modules (`"type": "module"`)
- Express 5
