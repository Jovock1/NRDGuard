# NRDGuard Daily Summary -- 2026-11-27

## Domains Scanned
- Total domains fetched: 353,273

## Classification Results by Model
### gemma4:31b-cloud
- Batches processed: 707 (5 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 19,014

| Category | Count |
|---|---|
| Gambling | 15,919 |
| Scams/Phishing | 1,721 |
| Typosquatting | 778 |
| Malware/C2 | 389 |
| AI Deepfake/Impersonation | 75 |
| Ads | 61 |
| Tracking/Analytics | 42 |
| Cryptojacking | 29 |

### nemotron-3-super:cloud
- Batches processed: 707 (380 returned zero flagged domains, 0 failed and were skipped)
- Total flagged: 2,455

| Category | Count |
|---|---|
| Gambling | 1,904 |
| Ads | 161 |
| Scams/Phishing | 152 |
| Malware/C2 | 129 |
| Typosquatting | 52 |
| Tracking/Analytics | 35 |
| AI Deepfake/Impersonation | 14 |
| Cryptojacking | 8 |

## Model Agreement
- Domains flagged by at least one model: 19,649
- Domains every model agreed on (domain + category): 1,751

## Top Nameservers This Run
Nameservers hosting 2+ of today's flagged domains -- often a sign of one operator's infrastructure rather than independent registrations.

| Nameserver | Flagged Domains |
|---|---|
| ns1.dyna-ns.net | 302 |
| ns2.dyna-ns.net | 302 |
| ram.ns.cloudflare.com | 76 |
| launch1.spaceship.net | 70 |
| launch2.spaceship.net | 70 |
| miki.ns.cloudflare.com | 50 |
| mary.ns.cloudflare.com | 48 |
| fred.ns.cloudflare.com | 45 |
| darwin.ns.cloudflare.com | 37 |
| lina.ns.cloudflare.com | 36 |

## Compromised Domains Feed
- Domains fetched: 0
- Newly added: 0

## Ad/Tracking Domains Feed
- Domains fetched: 0
- Newly added: 0

## List 1 -- blocklist.txt (union of all models + Compromised Domains + Ad/Tracking Domains)
- After classification: 9,645,943 domains
- Final: 9,645,943 domains

## List 2 -- blocklist_consensus.txt (model agreement + Compromised Domains + Ad/Tracking Domains)
- After classification: 6,908,933 domains
- Final: 6,908,933 domains

## Allowlist
- Domains suppressed: 0

## Pruning
- Dormant domains removed (classification-only, not re-flagged or confirmed by a known list in over 180 days): 0

## Note
The compromised domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

The ad/tracking domains fetch failed for this run (see the run's log) and was skipped rather than aborting the whole pipeline -- nothing was merged in from that source this time. Re-run that step for this date once the feed is reachable again.

Dormant-domain pruning was skipped for this run because a known-list fetch failed above -- pruning needs a complete, up-to-date view of every known-list domain to safely tell a dead campaign apart from one a source still confirms.
