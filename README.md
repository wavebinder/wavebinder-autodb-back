# WaveBinder AutoDB Backend

WaveBinder AutoDB Backend è un backend Node.js che **genera automaticamente API REST CRUD** a partire da un **file di configurazione**, senza richiedere la scrittura di codice applicativo.

Definisci database, schemi e tabelle in un file JSON, avvii il servizio, e ottieni:

* endpoint REST pronti all’uso
* validazione degli input
* documentazione Swagger
* supporto a più database tramite Knex

È pensato per **progetti semplici, prototipi, strumenti interni e backoffice**, con una forte raccomandazione all’uso di **SQLite** per semplicità e zero-setup.

---

## Caratteristiche principali

* Generazione automatica di endpoint CRUD
* Supporto multi-database tramite Knex
* Swagger UI integrato
* API Key opzionale
* Zero codice applicativo da scrivere
* Distribuzione tramite pacchetto npm locale (`.tgz`)
* Avvio via CLI

---

## Database supportati

Grazie a Knex sono supportati più database, tra cui:

* **SQLite** (consigliato)
* PostgreSQL
* MySQL / MariaDB

Per progetti semplici o embedded, **SQLite è la scelta raccomandata**: nessun servizio esterno, nessuna configurazione complessa.

---

## Requisiti

* Node.js >= 18
* npm
* (opzionale) `cross-env` se lavori su Windows

---

## Installazione

Il pacchetto **non è pubblicato su npm**. Viene distribuito come archivio `.tgz`.

### 1. Installazione del pacchetto

Posizionati nella directory del tuo progetto backend e installa il pacchetto:

```bash
npm install ./wavebinder-autodb-back-0.0.1.tgz
```

Oppure, se preferisci installarlo globalmente:

```bash
npm install -g ./wavebinder-autodb-back-0.0.1.tgz
```

---

### 2. Creazione del file di configurazione

Crea un file di configurazione, ad esempio:

```bash
autodb.config.json
```

Oppure usa `config.json` se preferisci il default.

---

## Avvio del servizio

Il servizio viene lanciato passando il percorso del file di configurazione tramite variabile d’ambiente `CONFIG_PATH`.

### Avvio consigliato

```bash
cross-env CONFIG_PATH=autodb.config.json npx wavebinder-autodb-back
```

Se `CONFIG_PATH` non è specificato, il backend cercherà un file `./config.json`.

All’avvio vedrai un log simile a:

```text
WaveBinder Back running on http://localhost:3000
```

---

## Swagger / API Documentation

Una volta avviato, Swagger UI è disponibile su:

```
http://localhost:<PORT>/docs
```

Da lì puoi:

* esplorare tutti gli endpoint generati
* vedere schema delle request/response
* testare le API direttamente dal browser

---

## Sicurezza: API Key

È possibile proteggere automaticamente tutte le API sotto `/api` tramite API Key.

Nel file di configurazione:

```json
"useApiKey": "YES",
"apiKey": "changeme-replace-with-secure-key"
```

La chiave deve essere passata tramite header:

```
X-API-KEY: your-api-key
```

Se `useApiKey` è impostato a `"NO"`, le API saranno pubbliche.

---

## Struttura del file di configurazione

Esempio completo:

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

### Parametri globali

| Campo          | Descrizione                            |
| -------------- | -------------------------------------- |
| `useApiKey`    | `"YES"` o `"NO"`                       |
| `apiKey`       | Chiave API se `useApiKey` è attivo     |
| `port`         | Porta su cui esporre il server         |
| `defaultLimit` | Limite di default per query di listing |

---

### Sezione `databases`

Definisce uno o più database da esporre.

| Campo        | Descrizione                                   |
| ------------ | --------------------------------------------- |
| `name`       | Nome logico del database                      |
| `client`     | Driver Knex (`sqlite3`, `pg`, `mysql2`, ecc.) |
| `connection` | Parametri di connessione                      |
| `schemas`    | Lista degli schemi esposti                    |

---

### Sezione `schemas`

Serve principalmente per database che supportano più schemi (es. PostgreSQL).
Per SQLite il nome è puramente logico.

---

### Sezione `tables`

| Campo        | Descrizione                      |
| ------------ | -------------------------------- |
| `name`       | Nome della tabella               |
| `primaryKey` | Chiave primaria                  |
| `expose`     | `"*"` o lista di colonne esposte |

Ogni tabella genera automaticamente endpoint CRUD.

---

## Endpoint generati (overview)

Per ogni tabella vengono generati endpoint REST standard:

* `GET /api/<table>`
* `GET /api/<table>/:id`
* `POST /api/<table>`
* `PUT /api/<table>/:id`
* `DELETE /api/<table>/:id`

Con:

* paginazione
* limit configurabile
* validazione input
* gestione errori standardizzata

I dettagli completi sono sempre consultabili via Swagger.

---

## Filosofia del progetto

WaveBinder AutoDB Backend **non vuole sostituire un backend custom**.
È pensato per:

* MVP
* strumenti interni
* admin panel
* prototipi rapidi
* microservizi CRUD senza logica complessa

Se hai bisogno di business logic avanzata, questo non è lo strumento giusto.
Se invece vuoi **esporre un database in modo pulito e controllato in 5 minuti**, sì.

---

## License

Tutti i diritti riservati.
Non destinato alla pubblicazione su npm registry.
