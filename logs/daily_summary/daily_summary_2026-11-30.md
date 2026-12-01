# NRDGuard Daily Summary -- 2026-11-30

## Domains Scanned
- Total domains fetched: 282,800

## Classification Results by Model
### gemma4:31b-cloud
- Batches processed: 566 (2 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 13,895

| Category | Count |
|---|---|
| Gambling | 11,204 |
| Scams/Phishing | 1,527 |
| Malware/C2 | 541 |
| Typosquatting | 462 |
| Ads | 54 |
| Cryptojacking | 46 |
| AI Deepfake/Impersonation | 33 |
| Tracking/Analytics | 28 |

### nemotron-3-super:cloud
- Batches processed: 566 (319 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 1,588

| Category | Count |
|---|---|
| Gambling | 1,204 |
| Scams/Phishing | 150 |
| Ads | 83 |
| Tracking/Analytics | 71 |
| Typosquatting | 36 |
| Malware/C2 | 30 |
| AI Deepfake/Impersonation | 9 |
| Cryptojacking | 5 |

## Model Agreement
- Domains flagged by at least one model: 14,251
- Domains every model agreed on (domain + category): 1,170

## Top Nameservers This Run
Nameservers hosting 2+ of today's flagged domains -- often a sign of one operator's infrastructure rather than independent registrations.

| Nameserver | Flagged Domains |
|---|---|
| launch1.spaceship.net | 125 |
| launch2.spaceship.net | 125 |
| ns1.dyna-ns.net | 110 |
| ns2.dyna-ns.net | 110 |
| dns1.registrar-servers.com | 72 |
| dns2.registrar-servers.com | 72 |
| agustin.ns.cloudflare.com | 37 |
| nelci.ns.cloudflare.com | 33 |
| skip.ns.cloudflare.com | 31 |
| vera.ns.cloudflare.com | 30 |

## Compromised Domains Feed
- Domains fetched: 0
- Newly added: 0

## Ad/Tracking Domains Feed
- Domains fetched: 3,570
- Newly added: 1

## List 1 -- blocklist.txt (union of all models + Compromised Domains + Ad/Tracking Domains)
- After classification: 9,659,509 domains
- Final: 9,659,510 domains

## List 2 -- blocklist_consensus.txt (model agreement + Compromised Domains + Ad/Tracking Domains)
- After classification: 6,910,029 domains
- Final: 6,910,030 domains

## Allowlist
- Domains suppressed: 0

## Pruning
- Dormant domains removed (classification-only, not re-flagged or confirmed by a known list in over 180 days): 0

## Note
The compromised domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

Dormant-domain pruning was skipped for this run because a known-list fetch failed above -- pruning needs a complete, up-to-date view of every known-list domain to safely tell a dead campaign apart from one a source still confirms.
