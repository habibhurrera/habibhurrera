# PEMS Backend (Phase 1)

Prepaid energy management backend: a **ledger of truth** for credits, the **signing
authority** for card blocks, and an **MQTT ingest** point for meter events. This is
the runnable mock the firmware/Pi code (Daniel) develops against before the
production backend is deployed.

- **Stack:** Node.js + TypeScript (Express) · Prisma · **native PostgreSQL** · embedded Aedes MQTT broker.
- Money is **integer cents** everywhere. Credits = 2.5/kWh ⇒ `rate_cents_per_kwh = 250`; meter cap 1000.00 ⇒ `capacity_cents = 100000`.

See `../PEMS_Credit_Security_Review_and_Roadmap.md` (architecture) and
`../PEMS_Device_Integration_Changes.md` (the device contract this implements).

---

## 1. Prerequisites & one-time setup

Node ≥ 20 and PostgreSQL.

```bash
# PostgreSQL (native)
sudo apt update && sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql
sudo -u postgres psql -c "CREATE USER pems WITH PASSWORD 'pems' CREATEDB;"
sudo -u postgres createdb -O pems pems

# project
cd backend
cp .env.example .env          # then edit JWT_SECRET / MASTER_KEY for anything beyond dev
npm install
npx prisma migrate dev        # applies schema + idempotency indexes
npm run seed                  # org, units 17/18, card 630AC434, operator login
npm test                      # card-crypto unit tests (must pass)
```

The seed **fails loudly** if `MASTER_KEY` isn't 64 hex chars. The dev `MASTER_KEY`
in `.env.example` matches the pinned test vector in `src/crypto/__tests__/cardBlock.test.ts`.

## 2. Run

```bash
npm run dev      # Express on :3000  +  MQTT broker on :1883  (tsx watch)
```

Health: `curl -s localhost:3000/health | jq`

## 3. Test credentials (from seed)

| | |
|---|---|
| Operator | `operator@pems.local` / `pems-operator-2026` |
| Admin | `admin@pems.local` / `pems-admin-2026` |
| Card | `630AC434` (bound to unit 17) |
| Units | `17` (registered card `630AC434`), `18` |

## 4. Demos

```bash
bash demo/recharge.sh          # login → recharge → returns signed block4/block5
node demo/mqtt-event.js        # publish a consumption event -> lands in ledger
bash demo/duplicate-txid.sh    # same event twice -> second is deduped
```

Inspect the ledger:
```bash
PGPASSWORD=pems psql -h localhost -U pems -d pems -c \
  'SELECT id, ts, type, "cardUid", "deviceId", txid, seq, "amountCents" FROM "LedgerEntry" ORDER BY id DESC LIMIT 20;'
```

## 5. The contract (what devices send/receive)

### REST — base `http://localhost:3000`
| Method | Path | Body → Response |
|---|---|---|
| POST | `/auth/operator/login` | `{email,password}` → `{operator_id,role,org_id,jwt,expires_in}` |
| POST | `/cards/:uid/recharge` | `{amount_cents,unit_id,operator_id?,payment_ref?}` → `{balance_cents,txid,key_epoch,block4:[16],block5:[16]}` (auth: Bearer JWT) |
| POST | `/cards/:uid` | `{unit_id}` → bind a blank card |
| POST | `/cards/:uid/replace` | `{new_uid}` → migrate balance, old→REPLACED |
| GET | `/units/:id/config` | `{rate_cents_per_kwh,capacity_cents,key_epoch,registered_card_uid,firmware_url}` |
| POST | `/events/ingest` | canonical event or `{events:[…]}` → `{accepted,duplicates,rejected}` |
| GET | `/health` | `{status,db,mqtt,ts}` |

`block4`/`block5` are **arrays of 16 ints (0–255)** — reconstruct on the device with
`bytes(...)` / `Buffer.from(...)`; **order is preserved** (the meter HMACs `block4`).

### MQTT — broker `tcp://localhost:1883` (anonymous in dev)
- `pems/units/{unit_id}/events` — canonical event JSON (see below)
- `pems/units/{unit_id}/telemetry` — periodic balance/kWh snapshot
- Idempotency: card events dedup on `(card_uid, txid)`; consumption/relay dedup on `(device_id, seq)`.
- **Production:** replace the embedded broker with Mosquitto + TLS + per-device client certs (CN = `device_id`).

### Canonical event JSON
```json
{ "device_id":"wt32-017", "unit_id":17, "type":"consumption",
  "amount_cents":-1250, "kwh_x1000":500, "meter_balance_cents":23750,
  "relay_state":"on", "seq":1, "key_epoch":1, "ts":"2026-07-31T04:00:00Z" }
```
`type` ∈ `issuance | topup | consumption | adjustment | refund | replacement | relay | tamper | boot`.
`ts` is UTC ISO-8601.

### On-card format (signed)
Sector 1, **block 4** = record, **block 5** = MAC. See `reference-c/pems_card_crypto.h`
for the paste-in ESP32 (mbedTLS) implementation that MUST produce byte-identical output
to the backend. Layout:
```
block4[0]=version(0x01) [1]=key_epoch [2..5]=unit_id(BE32) [6..9]=txid(BE32)
        [10..13]=balance_cents(BE32) [14..15]=reserved(0)
block5[0..7]=HMAC-SHA256(card_key, block4)[:8]   [8..15]=reserved(0)
card_key = HMAC-SHA256(master_key, uid_bytes)     // uid = raw serial bytes, reader order
```

## 6. Layout
```
src/
  crypto/        cardBlock.ts + uid.ts (signing) · __tests__/ (vitest)
  config/        env.ts (zod) · logger.ts (pino, redacts secrets)
  db/            prisma.ts
  lib/           express.ts (typed wrapper) · httpError.ts · balances.ts · eventSchema.ts
  broker/        aedes.ts (embedded broker) · subscriber.ts (ingest) · status.ts
  routes/        auth · cards · units · events · health
  middleware/    auth (JWT) · error
  services/      auth · card (recharge tx + signing) · config · ingest (idempotent ledger)
  index.ts · app.ts
prisma/          schema.prisma · seed.ts · migrations/
reference-c/     pems_card_crypto.h   ← firmware hand-off
demo/            recharge.sh · mqtt-event.js · duplicate-txid.sh
```

## 7. Status / TODO (Phase 1 scope)
- Done: Ledger + idempotent ingest, signed card issuance (`/recharge`), MQTT broker + subscriber, auth, seed, crypto tests + firmware reference.
- ⏭ Later: reconciliation reports/cron, OTA file serving, mTLS + per-device certs, dashboard, key-rotation UI, device-provisioning UI.
- Note: Express route typings are provided by a small self-contained wrapper (`src/lib/express.ts`) because the installed `@types/express` stack has transitive version skew under ESM resolution. Business logic in `services/` is fully Prisma-typed.
