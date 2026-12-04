# NRDGuard Daily Summary -- 2026-12-03

## Domains Scanned
- Total domains fetched: 512,248

## Classification Results by Model
### gemma4:31b-cloud
- Batches processed: 1,025 (12 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 23,522

| Category | Count |
|---|---|
| Gambling | 19,754 |
| Scams/Phishing | 2,077 |
| Typosquatting | 905 |
| Malware/C2 | 379 |
| Ads | 157 |
| Cryptojacking | 113 |
| AI Deepfake/Impersonation | 109 |
| Tracking/Analytics | 28 |

### nemotron-3-super:cloud
- Batches processed: 1,025 (588 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 2,785

| Category | Count |
|---|---|
| Gambling | 2,090 |
| Ads | 233 |
| Scams/Phishing | 156 |
| Malware/C2 | 132 |
| Typosquatting | 95 |
| Tracking/Analytics | 49 |
| AI Deepfake/Impersonation | 23 |
| Cryptojacking | 7 |

## Model Agreement
- Domains flagged by at least one model: 24,433
- Domains every model agreed on (domain + category): 1,841

## Top Nameservers This Run
Nameservers hosting 2+ of today's flagged domains -- often a sign of one operator's infrastructure rather than independent registrations.

| Nameserver | Flagged Domains |
|---|---|
| ns1.dyna-ns.net | 108 |
| ns2.dyna-ns.net | 108 |
| mike.ns.cloudflare.com | 51 |
| treasure.ns.cloudflare.com | 51 |
| launch1.spaceship.net | 38 |
| launch2.spaceship.net | 38 |
| ns1.sedoparking.com | 37 |
| ns2.sedoparking.com | 37 |
| dns1.registrar-servers.com | 33 |
| dns2.registrar-servers.com | 33 |

## Compromised Domains Feed
- Domains fetched: 0
- Newly added: 0

## Ad/Tracking Domains Feed
- Domains fetched: 0
- Newly added: 0

## List 1 -- blocklist.txt (union of all models + Compromised Domains + Ad/Tracking Domains)
- After classification: 9,831,238 domains
- Final: 9,831,238 domains

## List 2 -- blocklist_consensus.txt (model agreement + Compromised Domains + Ad/Tracking Domains)
- After classification: 7,036,349 domains
- Final: 7,036,349 domains

## Allowlist
- Domains suppressed: 0

## Pruning
- Dormant domains removed (classification-only, not re-flagged or confirmed by a known list in over 180 days): 0

## Note
The compromised domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

The ad/tracking domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

Dormant-domain pruning was skipped for this run because a known-list fetch failed above -- pruning needs a complete, up-to-date view of every known-list domain to safely tell a dead campaign apart from one a source still confirms.
