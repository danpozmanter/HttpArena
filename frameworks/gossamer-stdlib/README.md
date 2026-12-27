# gossamer-stdlib

The HTTP server in the [Gossamer](https://github.com/gossamer-lang/gossamer)
standard library, `std::http`, with no framework and no router, compiled to a
native binary with `gos build --release`.

## Stack

- **Language:** Gossamer 0.94.6
- **Server:** `std::http`
- **Build:** Multi-stage, `debian:bookworm-slim` runtime

## Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/delay/{ms}` | GET | Waits `ms` milliseconds, then returns `ms` |
| `/baseline11` | GET | Sums query parameter values |
| `/baseline11` | POST | Sums query parameters + request body |
| `/json/{count}?m=N` | GET | First `count` dataset items with `total = price * quantity * m` |
| `/echo` | POST | Returns the request body back verbatim |

## Notes

- One handler matches the path itself and answers every endpoint
- The server loads the dataset once at startup, and exits with an error if it is missing or malformed
- std serde writes the JSON of each response from the dataset's values
- One process serves HTTP on 8080 and HTTPS on 8081 across every core
