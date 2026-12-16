# skeW — Inventory Intelligence

**Pharmaceutical inventory · Batch-level risk · Decision support**

The operational problem is not simply whether stock is available. It is whether available stock can meet demand before it expires, and whether replenishment can arrive before the safety buffer is exhausted.

skeW combines these questions into a configurable risk assessment for a drug inventory. The academic prototype uses synthetic data and is developed collaboratively.

![Inventory decision logic](docs/risk-engine.svg)

## How decisions are made

| Signal | Implemented logic |
|---|---|
| Demand | Daily outbound transactions over 30 days, including zero-demand days; 7- and 30-day moving averages, population standard deviation and days of cover |
| Supply | Maximum supplier lead time among active batches; fallback of 7 days |
| Safety stock | SS = ceil(Z × σ × √max(1,L)); Z is approximated from the selected service level |
| Reorder point | ROP = ceil(MA30 × L + SS) |
| Expiry | Days remaining by batch; warning at 90 days and critical at 30 days by default |
| Dispensing | Earliest-expiry-first (FEFO) across active, unexpired batches; locked rows and stock checks protect against concurrent overselling |

The demand calculator flags a spike when MA7 exceeds 1.5 × MA30 (with positive MA30). Its expiry calculator also estimates wastage risk when batch quantity exceeds MA7 × remaining days. These are computed signals; neither should be confused with a separate alert type in the risk evaluation service.

### Risk index

Three normalised components combine into a 0–100 index:

`Risk = 100 × (0.4S + 0.4E + 0.2V)`

- **S — stock risk:** 1 at or below safety stock, 0 at or above twice the reorder point, linear between these limits.
- **E — expiry risk:** 1 − min(days remaining, 180)/180 for unexpired stock; 1 for expired stock.
- **V — variability:** min(σ/MA30, 1), or 0 if mean demand is effectively zero.

The weights and bands are configurable. Defaults: Safe ≤30, Watch >30 to 60, Critical >60. The drug-level index takes the highest batch index. Without batches, stock and variability weights are renormalised.

For example, hypothetical component values S=0.8, E=0.5 and V=0.6 yield a risk index of 64 (Critical). This is an illustrative calculation, not an observed performance result.

### Alert lifecycle

Stock movements trigger risk evaluation; scheduled scans also run every 15 minutes. The service raises low-stock, near-expiry and high-risk alerts, updates existing open alerts, escalates severity and resolves alerts when the relevant conditions clear. A daily scan at 06:00 attempts expired-stock write-offs and re-evaluates risk. Snapshots store the calculated score, safety stock and reorder point.

## Architecture

![Application architecture](docs/architecture.svg)

| Layer | Implementation |
|---|---|
| Interface | React 18, Vite, Tailwind CSS, Chart.js |
| Service | Java 17, Spring Boot 3.3.5, REST controllers |
| Persistence | MySQL 8, JPA, Flyway migrations |
| Access | Spring Security, JWT |
| Runtime | Docker Compose, Nginx frontend |

## Source map

- [Risk evaluation and alert orchestration](backend/src/main/java/com/dis/service/RiskEvaluationService.java)
- [Risk score and component calculations](backend/src/main/java/com/dis/engine/SafetyScoreCalculator.java)
- [Demand calculations](backend/src/main/java/com/dis/engine/DemandCalculator.java)
- [Safety stock and reorder point](backend/src/main/java/com/dis/engine/SafetyStockCalculator.java)
- [Expiry calculations](backend/src/main/java/com/dis/engine/ExpiryCalculator.java)
- [Stock transaction and FEFO logic](backend/src/main/java/com/dis/service/TransactionService.java)
- [Scheduled scans](backend/src/main/java/com/dis/service/ScheduledScanService.java)
- [Database schema](backend/src/main/resources/db/migration/V1__init_schema.sql)

## Local demonstration

The repository includes backend and frontend Dockerfiles, a [Compose configuration](docker-compose.yml) and an environment template. The supplied Compose file references prebuilt team images.

1. Install Docker and Docker Compose.
2. Copy `.env.example` to `.env`; configure local-only credentials and set a fresh JWT secret (for example, generate one with `openssl rand -hex 32`). Compose requires `JWT_SECRET` to be set. Never reuse the example secrets.
3. Run `docker compose up -d`.
4. Open the frontend at `http://localhost`; the backend is exposed on port 8080 by default.
5. Stop with `docker compose down`.

These instructions follow the checked-in configuration; the images and runtime have not been independently tested in this documentation review. The service is a local academic demonstration, not a production deployment.

## Boundaries

This is a rule-based inventory prototype, not a trained forecasting model. Synthetic demand and configurable thresholds do not establish real-world accuracy or clinical suitability. No production-scale, multi-organisation validation is claimed.

Academic collaborative project — Dayanand P C and Harish S S.
