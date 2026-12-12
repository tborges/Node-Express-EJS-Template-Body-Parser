# Minimal Express Starter Kit

A lightweight educational Node.js project for learning how a server renders HTML, handles requests, and returns JSON. Start with the homepage form, then follow each request from the route handler to its response.

## Stack and learning objectives

The project uses Node.js and npm, Express 4 for routing and middleware, EJS for server-rendered HTML, and `body-parser` for form and JSON bodies.

- Render EJS templates with values from a route parameter and a query string.
- Follow request-logging middleware and serve CSS and images from a static directory.
- Submit an HTML form and read URL-encoded fields from `req.body`.
- Send a JSON request and compare its response with the JSON returned by the REST API example.

## Installation and execution

Install a supported Node.js LTS release with npm, then run:

```sh
git clone https://github.com/tborges/Node-Express-EJS-Template-Body-Parser.git
cd Node-Express-EJS-Template-Body-Parser
npm ci
npm start
```

Open <http://localhost:3000>. Set `PORT` to use a different port, for example `PORT=3001 npm start`.

## Project structure

```text
.
├── app.js                    # Express setup, middleware, and server startup
├── controllers/
│   ├── apiController.js      # Sample JSON response and database placeholders
│   └── htmlController.js     # EJS routes and request body parsing
├── public/
│   ├── img/                  # Example screenshot
│   └── style.css
├── views/
│   ├── index.ejs             # Homepage and form
│   ├── person.ejs            # Route parameter and query string example
│   └── thankyou.ejs          # Form confirmation
├── package.json
└── package-lock.json
```

## Endpoints

| Method and path | Behavior |
| --- | --- |
| `GET /` | Renders the homepage and form. |
| `GET /person/:id?querystring=value` | Renders the path parameter and query string value. |
| `POST /person` | Reads URL-encoded `firstname` and `lastname` fields and renders a confirmation page. |
| `POST /personjson` | Reads a JSON body and returns a text acknowledgment. |
| `GET /api/person/:id` | Returns the same hard-coded sample data for any ID. |
| `POST /api/person` | Database save placeholder. The handler leaves the request pending. |
| `DELETE /api/person/:id` | Database delete placeholder. The handler leaves the request pending. |
| `GET /assets/*` | Serves files from `public/`. |

All database operations are placeholders. The app has no database connection or persistent storage.

```sh
curl http://localhost:3000/
curl 'http://localhost:3000/person/Ada?querystring=123'
curl --data-urlencode 'firstname=Ada' --data-urlencode 'lastname=Lovelace' \
  http://localhost:3000/person
curl -H 'Content-Type: application/json' \
  -d '{"firstname":"Ada","lastname":"Lovelace"}' http://localhost:3000/personjson
curl http://localhost:3000/api/person/42
curl http://localhost:3000/assets/style.css
```

## Testing

Run `npm test` to check JavaScript syntax for the entry point and both controllers. For HTTP smoke checks, start the app with `npm start` and run the examples above in a second terminal. A malformed JSON request to `/personjson` should return HTTP 400. JSON and form bodies over the default 100 KB parser limit should return HTTP 413.

## Security and maintenance

Use `npm ci` for reproducible installs. Run `npm audit` when reviewing dependency updates and verify that each resolved dependency satisfies its parent's version range. Express and body-parser may resolve different `qs` versions. Use sample data locally because the demo logs request URLs and submitted names. The homepage loads jQuery from a CDN, which is outside npm audit's coverage.

## License

Released under the [MIT License](LICENSE). Copyright © 2018 tborges.
