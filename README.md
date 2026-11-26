# Domainchecker

> **Status: parked idea — intent documented, no code yet.** Apache 2.0 licensed.

## The idea

A bulk domain availability checker built for the way the ohgeeceee network spawns projects: every new idea (beemuu, manners, emberproof, jailmap…) starts with "is the name free?" — and checking one domain at a time on a registrar site is slow.

**Domainchecker** will take a list of names and check them across the TLDs that matter (.com, .io, .dev, .app, .help, .pro), returning a clean available/taken/ premium report.

## Sketch

- **Input:** a plain text or CSV list of candidate names (or a single name + TLD matrix).
- **Checks:** RDAP/WHOIS lookups with polite rate limiting; DNS fallback for edge cases.
- **Output:** terminal table + JSON report (`available`, `taken`, `unknown`), so it can feed other tooling.
- **Later:** watch list — re-check saved names on a schedule and flag when something drops.

## Non-goals

- Not a registrar — no purchasing, no affiliates, no upsells.
- Not a trademark/law tool — availability ≠ legal clearance.

## First milestone (when picked up)

1. CLI: `domainchecker names.txt --tlds com,io,dev` → table + `report.json`.
2. A small static results page so reports can live next to the network hub.

If this file is still the only real content a few months from now, delete the repo.

## License

Apache 2.0 — see [LICENSE](LICENSE).
