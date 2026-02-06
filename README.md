# WaveBinder AutoDB Backend

WaveBinder AutoDB Backend is a Node.js backend that **automatically generates REST CRUD APIs** from a **configuration file**, without requiring any application code to be written.

You define databases, schemas, and tables in a JSON file, start the service, and you immediately get:

* ready-to-use REST endpoints
* input validation
* Swagger documentation
* multi-database support via Knex

It is designed for **simple projects, prototypes, internal tools, and backoffice applications**, with a strong recommendation to use **SQLite** for simplicity and zero setup.

---

## Main features

* Automatic CRUD endpoint generation
* Multi-database support via Knex
* Integrated Swagger UI
* Optional API Key protection
* Zero application code required
* Distributed as a local npm package (`.tgz`)
* CLI-based startup

---

## Supported databases

Thanks to Knex, multiple databases are supported, including:

* **SQLite** (recommended)
* PostgreSQL
* MySQL / MariaDB

For simple or embedded projects, **SQLite is the recommended choice**: no external services and minimal configuration.

---

## Requirements

* Node.js >= 18
* npm
* (optional) `cross-env` if you are working on Windows

---

## Installation

The package is **not published on npm**. It is distributed as a `.tgz` archive.

### 1. Package installation

Move to your backend project directory and install the package:

```bash
npm install ./wavebinder-autodb-back-0.0.1.tgz
```

Or, if you prefer a global installation:

```bash
npm install -g ./wavebinder-autodb-back-0.0.1.tgz
```

---

### 2. Configuration file creation

Create a configuration file, for example:

```bash
autodb.config.json
```

Or use `config.json` if you prefer the default name.

---

## Starting the service

The service is started by passing the configuration file path via the `CONFIG_PATH` environment variable.

### Recommended startup

```bash
cross-env CONFIG_PATH=autodb.config.json npx wavebinder-autodb-back
```

If `CONFIG_PATH` is not specified, the backend will look for a `./config.json` file.

On startup, you should see a log similar to:

```text
WaveBinder Back running on http://localhost:3000
```

---

## Swagger / API documentation

Once the service is running, Swagger UI is available at:

```
http://localhost:<PORT>/docs
```

From there you can:

* explore all generated endpoints
* inspect request/response schemas
* test the APIs directly from the browser

---

## Security: API Key

All APIs under `/api` can be automatically protected using an API Key.

In the configuration file:

```json
"useApiKey": "YES",
"apiKey": "changeme-replace-with-secure-key"
```

The key must be passed via the HTTP header:

```
X-API-KEY: your-api-key
```

If `useApiKey` is set to `"NO"`, the APIs will be publicly accessible.

---

## Configuration file structure

Complete example:

```json
{
  "useApiKey": "YES",
  "apiKey": "changeme-replace-with-secure-key",
  "port": 3000,
  "defaultLimit": 100,
  "databases": [
    {
      "name": "main",
      "client": "sqlite3",
      "connection": {
        "filename": "./data/main.sqlite"
      },
      "useNullAsDefault": true,
      "schemas": [
        {
          "name": "public",
          "tables": [
            {
              "name": "users",
              "primaryKey": "id",
              "expose": "*"
            },
            {
              "name": "products",
              "primaryKey": "sku",
              "expose": "*"
            }
          ]
        }
      ]
    }
  ]
}
```

---

### Global parameters

| Field          | Description                             |
| -------------- | --------------------------------------- |
| `useApiKey`    | `"YES"` or `"NO"`                       |
| `apiKey`       | API key value if `useApiKey` is enabled |
| `port`         | Port the server listens on              |
| `defaultLimit` | Default limit for listing queries       |

---

### `databases` section

Defines one or more databases to expose.

| Field        | Description                                   |
| ------------ | --------------------------------------------- |
| `name`       | Logical database name                         |
| `client`     | Knex driver (`sqlite3`, `pg`, `mysql2`, etc.) |
| `connection` | Connection parameters                         |
| `schemas`    | List of exposed schemas                       |

---

### `schemas` section

Mainly relevant for databases that support multiple schemas (e.g. PostgreSQL).
For SQLite, the name is purely logical.

---

### `tables` section

| Field        | Description                        |
| ------------ | ---------------------------------- |
| `name`       | Table name                         |
| `primaryKey` | Primary key                        |
| `expose`     | `"*"` or a list of exposed columns |

Each table automatically generates full CRUD endpoints.

---

## Generated endpoints (overview)

For each table, standard REST endpoints are generated:

* `GET /api/<table>`
* `GET /api/<table>/:id`
* `POST /api/<table>`
* `PUT /api/<table>/:id`
* `DELETE /api/<table>/:id`

With:

* pagination
* configurable limits
* input validation
* standardized error handling

Full details are always available via Swagger.

---

## Project philosophy

WaveBinder AutoDB Backend **does not aim to replace a custom backend**.
It is designed for:

* MVPs
* internal tools
* admin panels
* rapid prototypes
* simple CRUD microservices

If you need complex business logic, this is not the right tool.
If you want to **expose a database cleanly and safely in 5 minutes**, it is.

---

## License

All rights reserved.
Not intended for publication on the npm registry.
