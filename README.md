# RetailTrack — Fintech & Telemetry Dashboard

A full-stack fintech and fleet-telemetry workspace that combines live crypto
markets, maritime AIS tracking, a double-entry general ledger, and multimodal
capture tools (voice and receipt OCR) in one dashboard.

## Features

- **Live Markets** — Binance candlestick chart powered by TradingView
  Lightweight Charts with real-time WebSocket updates.
- **Fleet & AIS Map** — MapLibre GL map streaming live vessel positions from
  [AISStream](https://aisstream.io/) and snapshotting track points to the
  database.
- **General Ledger** — double-entry ledger backed by TiDB/MySQL through Prisma,
  with positive-amount validation and a SHA-256 tamper-evidence hash per entry.
- **Receipt OCR** — client-side text extraction from receipt photos with
  Tesseract.js.
- **Voice Inbox** — in-browser speech-to-text using a Transformers.js worker.
- **Ingestion pipeline** — Kafka adapters normalise AIS, ADS-B, Traccar and
  CCXT market feeds and persist them to PostgreSQL/TimescaleDB.

## Architecture

```
Next.js dashboard (frontend/)
   ├── /api/ledger      → Prisma → TiDB / MySQL
   ├── /api/telemetry   → Prisma → TiDB / MySQL
   ├── Binance REST + WebSocket (market chart)
   └── AISStream WebSocket (live map)

Ingestion (infra/docker-compose.yml)
   traccar-normalizer ─┐
   ais-normalizer     ─┼─→ Kafka ─→ timescale-sink ─→ TimescaleDB
   ccxt-adapter       ─┤
   adsb-adapter       ─┘
```

## Stack

- **Frontend:** Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS
- **Visualisation:** TradingView Lightweight Charts, MapLibre GL
- **Data:** Prisma ORM, TiDB / MySQL, PostgreSQL + TimescaleDB
- **Streaming:** Apache Kafka, WebSockets, AISStream
- **Client ML:** Tesseract.js (OCR), Transformers.js (speech-to-text)
- **Adapters:** Node.js, Python, CCXT, Pydantic, confluent-kafka
- **Infrastructure:** Docker Compose

## Repository layout

```
frontend/            Next.js dashboard, API routes and Prisma schema
adapters/            Kafka ingestion adapters
  adsb-dump1090/     ADS-B receiver adapter + simulator (Python)
  ais-normalizer/    AISStream → Kafka normalizer
  ccxt-market-adapter/ CCXT exchange tickers → Kafka
  traccar-normalizer/ Traccar HTTP forwarder → Kafka
  timescale-sink-adapter/ Kafka → TimescaleDB sink
infra/               Docker Compose stack (Kafka, TimescaleDB, MinIO, Traccar, dump1090)
.github/workflows/   CI for the Python ADS-B adapter
```

## Getting started

### Dashboard

```bash
cd frontend
npm install
cp .env.example .env.local
npx prisma generate
npm run dev
```

Set the following in `frontend/.env.local`:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | TiDB / MySQL connection string used by Prisma |
| `NEXT_PUBLIC_AIS_API_KEY` | AISStream API key for the live vessel map |

Run `npx prisma db push` once to create the `Asset`, `TrackPoint`, `Trip`,
`LedgerEntry` and `Receipt` tables.

### Ingestion stack

```bash
docker compose -f infra/docker-compose.yml up --build
```

The Compose file starts Kafka, Zookeeper, TimescaleDB, MinIO, Traccar,
dump1090 and the custom adapters. The AIS and ADS-B adapters default to
simulator mode so the stack can run without hardware.

> The Compose file uses demo credentials (`password123`) and public ports for
> local development only. Replace them before deploying anywhere shared.

## API endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/ledger` | Return the 10 most recent ledger entries |
| `POST` | `/api/ledger` | Create a balanced ledger entry with a tamper-evidence hash |
| `POST` | `/api/telemetry` | Upsert an asset and store one or more track points |

`POST /api/ledger` body:

```json
{
  "debitAccount": "cash",
  "creditAccount": "sales",
  "amount": 1500,
  "currency": "KES",
  "sourceRef": "invoice-1042"
}
```

## Notes

- The market chart and map require outbound network access to Binance and
  AISStream respectively.
- Receipt OCR runs entirely in the browser; the extracted text is not uploaded
  until you connect it to the ledger API.
