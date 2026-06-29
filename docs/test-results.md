# Data Processing Pipeline — Test Results

## Test 1: Validni zapisi (3/4 prolaze)

```bash
curl -X POST http://localhost:5678/webhook/process-data \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {"id": 1, "name": "Laptop", "value": 1500},
      {"id": 2, "name": "Mouse", "value": 85},
      {"id": 3, "name": "Invalid Product", "value": -50},
      {"id": 4, "name": "Monitor", "value": 3200}
    ]
  }'
```

**Očekivani response:**

```json
{
  "status": "ok",
  "batch_id": "1719...",
  "records_processed": 3,
  "rejected": 1
}
```

**Pipeline logika:**
| Record | Status | Razlog |
|--------|--------|--------|
| id=1 (1500 KM) | ✅ Processed | Kategorija: high, PDV: 255.00 |
| id=2 (85 KM) | ✅ Processed | Kategorija: medium, PDV: 14.45 |
| id=3 (-50 KM) | ❌ Rejected | Negativna vrijednost |
| id=4 (3200 KM) | ✅ Processed | Kategorija: high, PDV: 544.00 |

## Test 2: Svi nevalidni

```bash
curl -X POST http://localhost:5678/webhook/process-data \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {"name": "Missing ID", "value": 100},
      {"id": 2, "name": "No value"},
      {"id": 3, "name": "Negative", "value": -1}
    ]
  }'
```

**Očekivani response:**

```json
{
  "status": "ok",
  "batch_id": "1719...",
  "records_processed": 0,
  "rejected": 3
}
```

## Test 3: Email Report (log excerpt)

Nakon uspješnog batch-a, email čvor generiše:

```
Subject: Data Processing Report — 1719667800000-abc123

Status: completed
Processed 3 records (1 rejected). Total value: 4785 KM. Avg: 1595 KM.
Distribution: High: 2, Medium: 1, Low: 0
```

## Transform Rules

| Pravilo | Opis |
|---------|------|
| Validacija | `value > 0` AND `id` AND `value` su obavezni |
| Kategorizacija | high (>1000), medium (100-1000), low (<100) |
| PDV (17%) | `value * 0.17` za BiH tržište |
| Total sa PDV | `value * 1.17` |
| Batch ID | `timestamp-random` za audit trail |
