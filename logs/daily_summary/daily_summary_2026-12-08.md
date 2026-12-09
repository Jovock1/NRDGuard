# NRDGuard Daily Summary -- 2026-12-08

## Domains Scanned
- Total domains fetched: 327,286

## Classification Results by Model
### gemma4:31b-cloud
- Batches processed: 655 (7 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 15,362

| Category | Count |
|---|---|
| Gambling | 12,700 |
| Scams/Phishing | 1,425 |
| Typosquatting | 616 |
| Malware/C2 | 372 |
| AI Deepfake/Impersonation | 139 |
| Cryptojacking | 47 |
| Ads | 38 |
| Tracking/Analytics | 25 |

### nemotron-3-super:cloud
- Batches processed: 655 (382 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 2,010

| Category | Count |
|---|---|
| Gambling | 1,162 |
| Ads | 514 |
| Scams/Phishing | 173 |
| Typosquatting | 87 |
| Tracking/Analytics | 29 |
| AI Deepfake/Impersonation | 23 |
| Malware/C2 | 20 |
| Cryptojacking | 2 |

## Model Agreement
- Domains flagged by at least one model: 16,237
- Domains every model agreed on (domain + category): 1,020

## Top Nameservers This Run
Nameservers hosting 2+ of today's flagged domains -- often a sign of one operator's infrastructure rather than independent registrations.

| Nameserver | Flagged Domains |
|---|---|
| ns1.dyna-ns.net | 287 |
| ns2.dyna-ns.net | 287 |
| launch1.spaceship.net | 172 |
| launch2.spaceship.net | 172 |
| fatima.ns.cloudflare.com | 83 |
| johnny.ns.cloudflare.com | 79 |
| dns1.registrar-servers.com | 42 |
| dns2.registrar-servers.com | 42 |
| malavika.ns.cloudflare.com | 34 |
| phil.ns.cloudflare.com | 34 |

## Compromised Domains Feed
- Domains fetched: 0
- Newly added: 0

## Ad/Tracking Domains Feed
- Domains fetched: 3,579
- Newly added: 0

## List 1 -- blocklist.txt (union of all models + Compromised Domains + Ad/Tracking Domains)
- After classification: 10,052,158 domains
- Final: 10,052,158 domains

## List 2 -- blocklist_consensus.txt (model agreement + Compromised Domains + Ad/Tracking Domains)
- After classification: 7,153,012 domains
- Final: 7,153,012 domains

## Allowlist
- Domains suppressed: 0

## Pruning
- Dormant domains removed (classification-only, not re-flagged or confirmed by a known list in over 180 days): 0

## Note
The compromised domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

Dormant-domain pruning was skipped for this run because a known-list fetch failed above -- pruning needs a complete, up-to-date view of every known-list domain to safely tell a dead campaign apart from one a source still confirms.
