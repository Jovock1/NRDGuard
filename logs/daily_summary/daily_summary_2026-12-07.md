# NRDGuard Daily Summary -- 2026-12-07

## Domains Scanned
- Total domains fetched: 469,738

## Classification Results by Model
### gemma4:31b-cloud
- Batches processed: 940 (47 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 18,599

| Category | Count |
|---|---|
| Gambling | 13,985 |
| Scams/Phishing | 2,678 |
| Malware/C2 | 875 |
| Typosquatting | 609 |
| Cryptojacking | 263 |
| Tracking/Analytics | 96 |
| Ads | 49 |
| AI Deepfake/Impersonation | 44 |

### nemotron-3-super:cloud
- Batches processed: 940 (537 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 2,531

| Category | Count |
|---|---|
| Gambling | 1,430 |
| Ads | 456 |
| Scams/Phishing | 298 |
| Tracking/Analytics | 130 |
| Typosquatting | 84 |
| Malware/C2 | 82 |
| AI Deepfake/Impersonation | 30 |
| Cryptojacking | 21 |

## Model Agreement
- Domains flagged by at least one model: 19,728
- Domains every model agreed on (domain + category): 1,330

## Top Nameservers This Run
Nameservers hosting 2+ of today's flagged domains -- often a sign of one operator's infrastructure rather than independent registrations.

| Nameserver | Flagged Domains |
|---|---|
| ns1.dyna-ns.net | 163 |
| ns2.dyna-ns.net | 163 |
| launch1.spaceship.net | 143 |
| launch2.spaceship.net | 143 |
| ns5.afternic.com | 111 |
| ns6.afternic.com | 111 |
| alec.ns.cloudflare.com | 64 |
| jillian.ns.cloudflare.com | 64 |
| dns1.registrar-servers.com | 60 |
| dns2.registrar-servers.com | 60 |

## Compromised Domains Feed
- Domains fetched: 0
- Newly added: 0

## Ad/Tracking Domains Feed
- Domains fetched: 0
- Newly added: 0

## List 1 -- blocklist.txt (union of all models + Compromised Domains + Ad/Tracking Domains)
- After classification: 10,036,020 domains
- Final: 10,036,020 domains

## List 2 -- blocklist_consensus.txt (model agreement + Compromised Domains + Ad/Tracking Domains)
- After classification: 7,151,996 domains
- Final: 7,151,996 domains

## Allowlist
- Domains suppressed: 0

## Pruning
- Dormant domains removed (classification-only, not re-flagged or confirmed by a known list in over 180 days): 0

## Note
The compromised domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

The ad/tracking domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

Dormant-domain pruning was skipped for this run because a known-list fetch failed above -- pruning needs a complete, up-to-date view of every known-list domain to safely tell a dead campaign apart from one a source still confirms.
