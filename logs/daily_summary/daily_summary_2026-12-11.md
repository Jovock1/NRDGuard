# NRDGuard Daily Summary -- 2026-12-11

## Domains Scanned
- Total domains fetched: 515,493

## Classification Results by Model
### gemma4:31b-cloud
- Batches processed: 1,031 (149 returned zero flagged domains, 123 failed and were skipped)
- Total flagged: 16,156

| Category | Count |
|---|---|
| Gambling | 12,416 |
| Scams/Phishing | 2,434 |
| Typosquatting | 664 |
| Malware/C2 | 364 |
| AI Deepfake/Impersonation | 104 |
| Cryptojacking | 83 |
| Ads | 56 |
| Tracking/Analytics | 35 |

### nemotron-3-super:cloud
- Batches processed: 1,031 (1,031 returned zero flagged domains, 1,031 failed and were skipped)
- Total flagged: 0

| Category | Count |
|---|---|

## Model Agreement
- Domains flagged by at least one model: 16,153
- Domains every model agreed on (domain + category): 0

## Compromised Domains Feed
- Domains fetched: 0
- Newly added: 0

## Ad/Tracking Domains Feed
- Domains fetched: 0
- Newly added: 0

## List 1 -- blocklist.txt (union of all models + Compromised Domains + Ad/Tracking Domains)
- After classification: 10,125,814 domains
- Final: 10,125,814 domains

## List 2 -- blocklist_consensus.txt (model agreement + Compromised Domains + Ad/Tracking Domains)
- After classification: 7,192,919 domains
- Final: 7,192,919 domains

## Allowlist
- Domains suppressed: 0

## Pruning
- Dormant domains removed (classification-only, not re-flagged or confirmed by a known list in over 180 days): 0

## Note
The compromised domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

The ad/tracking domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

Dormant-domain pruning was skipped for this run because a known-list fetch failed above -- pruning needs a complete, up-to-date view of every known-list domain to safely tell a dead campaign apart from one a source still confirms.
