# World Time API

[![Tests](https://github.com/OliverNyx/worldtime-api.git/actions/workflows/test.yml/badge.svg)](https://github.com/OliverNyx/worldtime-api.git/actions/workflows/test.yml)

A fast, reliable, open‑source alternative to [worldtimeapi.org](http://worldtimeapi.org).
You can query current local time details for a timezone or IP address; results
are returned in JSON or plain text and are **backwards‑compatible** with the
original API.

---

## 🚀 Highlights

* **Frequently updated** using the IANA timezone database and MaxMind GeoIP
  data.
* **High reliability** – designed to avoid the outages that have plagued
  worldtimeapi.org.
* **Performance‑optimized** on [Cloudflare Workers](https://workers.cloudflare.com/).
* **Geo‑IP support** out of the box, including coordinates and country info.
* **Open‑source** under the BSL 1.1 (automatically converts to GPL 3 after three
  years).
* **Commercial‑friendly** – usable in production without licensing fees.

---

## 📦 Feature Comparison

| Feature                                           | this project     | worldtimeapi.org | ipgeolocation.io |
| ------------------------------------------------- | ---------------- | ---------------- | ---------------- |
| Frequently updated                                | ✅               | ❌               | ❓               |
| Reliable                                           | ✅               | ❌*             | ✅               |
| Performance                                        | 🚀 Fast          | 🐢 Slow          | ⚡ Average        |
| Timezone support                                   | ✅               | ✅               | ✅               |
| Geo IP support                                     | ✅               | ✅               | ✅               |
| Open source                                        | ✅               | ❌               | ❌               |
| Commercial use                                     | ✅               | ❌               | ✅               |
| Backwards compatible with worldtimeapi.org API     | ✅               | n/a              | ❌               |
| Response formats                                   | JSON, plain text | JSON, plain text | JSON             |

_*the public instance frequently experiences downtime and network errors_*

![Feature Comparison](assets/feature-comparison.png)

_Visual representation of the same comparison table._

---

## 🔍 API Endpoints

The service implements the World Time API specification. Examples below use
`<host>` to denote your deployment.

### Timezone

```
GET  /api/timezone                      # list all zones (JSON)
GET  /api/timezone.txt                  # same, plain text
GET  /api/timezone/{area}/{location}/{region?}   # current time
```

### IP lookup

```
GET  /api/ip                  # time for client IP
GET  /api/ip/{ip}[.txt]       # time for given address
```

### Geolocation

```
GET  /api/geo                 # geo data for client IP
GET  /api/geo/{ip}[.txt]      # geo for specific address
```

Append `.txt` to any route to receive plain‑text output instead of JSON.

> Full examples (responses) are included in the repository’s original README.

---

## 🛠 Development

### Quick start

```bash
cp .env.example .env      # configure any secrets or options
npm install
npm run dev               # run on local worker via wrangler
```

### Importing GeoIP data

The project stores MaxMind’s GeoLite2 data in a Cloudflare D1 database.
To initialise/import locally:

```bash
npx wrangler d1 execute geolite2 --local --file=./schema.sql
npm run download:geo -- --chunk-size 500 --max-rows 10000 --dump-only \
    --add-transaction --optimize-writes
npx wrangler d1 import geolite2 --local --file=./.tmp/<dump-file>.sql
```

For production, use `--remote` and adjust the chunk size (e.g. 250 000 rows).

---

## ☁️ Production

Hosted entirely on Cloudflare using Workers and D1. Updates are driven via
NPM scripts (`download:geo`) and `wrangler` commands as shown above.

---

## 📌 License

This software is released under the **BSL 1.1** license. Three years from the
release date the terms automatically convert to **GNU GPL v3**. See
[LICENSE](./LICENSE) for full details.
