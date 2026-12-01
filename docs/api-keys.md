# Where the keys come from

No key value is written here. Values live in `.env` (gitignored), copied from `.env.example`.
How the feeds are ordered is in `RUNBOOK.md` under "Price feeds".

## In use

| Variable | Where to get it | Notes |
|---|---|---|
| `MIZAN_IQWEALTH_API_KEY` | An account at https://iraqsm.com/ (IQWealth) | Baghdad market and Central Bank dollar, and gold. The free key allows 100 requests a day, personal and non-commercial use only, and needs the "Data: IQWealth" credit. A public deployment needs their Business plan. |
| `MIZAN_METALS_DEV_API_KEY` | An account at https://metals.dev/ (the API is `api.metals.dev`) | Extra keyed source for metal spot prices. |
| `MIZAN_PARALLEL_RATE_IQD_MICROS` | Not a key: typed by the owner | The manual Baghdad **market** dollar, used when IQWealth gives no rate. Dinars per dollar × 1,000,000 (1,470 IQD/USD is `1470000000`). Left at `0` (off): IQWealth supplies the market rate. |

The Central Bank (official) dollar has no setting. It comes from IQWealth, then open.er-api.com.
The owner gave it as 1,518 IQD/USD on 2026-12-01; that figure must not go in
`MIZAN_PARALLEL_RATE_IQD_MICROS`, which is the market rate.

## Not used (owner's decision, 2026-12-01)

These lines were removed from the local `.env`. A blank or missing key makes the feed decline, so
nothing else changes.

| Variable | Where it would come from |
|---|---|
| `MIZAN_GOLD_API_KEY` | An account at https://www.goldapi.io/ |
| `MIZAN_OPEN_EXCHANGE_RATES_APP_ID` | An App ID from https://openexchangerates.org/ |

## Needing no key

Baghdad Bullion House, gold-api.com, open.er-api.com and Frankfurter (world currencies).

## Generated, not obtained

| Variable | How |
|---|---|
| `MIZAN_SETTINGS_KEY` | `openssl rand -base64 32` |
| `MIZAN_JWT_SECRET`, `MIZAN_HASH_PEPPER` | Any long random value; the dev defaults must be replaced in a deployment |
| `MIZAN_VAPID_PUBLIC_KEY`, `MIZAN_VAPID_PRIVATE_KEY` | See `RUNBOOK.md`, "Push notifications"; blank in dev means a new pair on each run |
