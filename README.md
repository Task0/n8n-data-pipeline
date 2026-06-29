# Data Processing Pipeline — ETL Automation

**n8n workflow za automatsku obradu podataka — kompletan ETL lifecycle**

Od sirovog JSON inputa do validiranih, transformisanih i perzistiranih podataka sa automatskim izvještavanjem. Ovaj workflow demonstrira enterprise-grade data processing pipeline u n8n okruženju.

## Arhitektura

```mermaid
flowchart LR
    A["Webhook\nPOST /process-data"] --> B["Validate\n& Clean"]
    B --> C["Transform\n& Enrich"]
    C --> D["PostgreSQL\nInsert"]
    D --> E["Generate\nReport"]
    E --> F["Email\nNotification"]
    F --> G["JSON\nResponse"]
```

## Pipeline faze

| Faza | Čvor | Transformacija |
|------|------|---------------|
| **Ingest** | Webhook | Prima JSON array sa `records` poljem |
| **Validate** | Code (JS) | Filtrira nevalidne zapise, provjerava obavezna polja, tipove |
| **Transform** | Code (JS) | Kategorizacija (high/medium/low), kalkulacija PDV-a (17%), summary |
| **Load** | HTTP Request | Bulk insert u PostgreSQL preko REST API-ja |
| **Report** | Code (JS) | Generiše processing report sa statistikama |
| **Notify** | Email | Šalje izvještaj na admin email |
| **Respond** | Webhook Response | Vraća status sa brojem procesiranih/odbijenih zapisa |

## Primer requesta

```bash
curl -X POST http://localhost:5678/webhook/process-data \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {"id": 1, "name": "Product A", "value": 1500},
      {"id": 2, "name": "Product B", "value": 85},
      {"id": 3, "name": "Invalid", "value": -50},
      {"id": 4, "name": "Product C", "value": 3200}
    ]
  }'
```

## Primer response-a

```json
{
  "status": "ok",
  "batch_id": "1719667800000-abc123",
  "records_processed": 3,
  "rejected": 1
}
```

## Processing Report (email)

```
Status: completed
Processed 3 records (1 rejected). Total value: 4785 KM. Avg: 1595 KM.
Distribution: High: 2, Medium: 1, Low: 0
```

## Ključne karakteristike

- **Validacija** — automatsko odbacivanje nevalidnih zapisa (nedostajuća polja, negativne vrijednosti)
- **Enrichment** — kategorizacija vrijednosti, kalkulacija PDV-a
- **Batch tracking** — svaki batch dobija unikatni `batch_id` za auditabilnost
- **Error resilience** — neuspješni zapisi se broje ali ne zaustavljaju pipeline
- **Auto reporting** — email izvještaj nakon svakog batch-a

## Konfiguracija

1. Importujte `data-processing-pipeline.json` u n8n
2. Konfigurišite **Email** čvor sa vašim SMTP podešavanjima
3. Podesite **PostgreSQL Insert** URL na vaš API endpoint
4. Aktivirajte workflow

## Zahtjevi

- n8n (self-hosted ili desktop)
- PostgreSQL sa REST API endpointom (npr. PostgREST ili Supabase)
- SMTP server za email notifikacije

## Autor

**Edin Tašić** — Big Data Engineer
- GitHub: [github.com/Task0](https://github.com/Task0)
- LinkedIn: [linkedin.com/in/edin-tasic](https://linkedin.com/in/edin-tasic-533b9112b)
