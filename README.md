# mailrecon

Audit email authentication (SPF, DMARC, and MX records) and DNS hygiene for domains you own or are authorized to assess. mailrecon reports DNS problems that are easy to miss: DMARC report destinations on unregistered domains, duplicate DMARC records that void enforcement, overly permissive SPF, and dangling CNAMEs that can leave a subdomain open to takeover.

**Passive by default.** With no scope file, mailrecon sends zero traffic to the target. It queries public DNS resolvers and RDAP. Certificate-transparency lookups run only when you pass the optional `--takeover` flag. Active checks stay blocked unless you provide an authorized scope file.

## Install

```bash
cd ~/Git/mailrecon
bun install
```

Requires [bun](https://bun.sh). No other dependencies.

## Usage

```bash
# Single-domain client report (markdown)
bun run src/cli.ts audit example.com

# Include subdomain-takeover detection (still passive; queries crt.sh)
bun run src/cli.ts audit example.com --takeover

# Rank many domains from a list (CSV)
bun run src/cli.ts bulk scope-domains.txt --format csv --out report.csv

# Confirm takeover candidates via HTTP (light-active; requires authorized scope)
bun run src/cli.ts audit example.com --verify --scope scope.json
```

## Traffic classes and safety

Every check is one of three classes. The mode banner prints to stderr on every run so you always know what you are sending.

| Class | Touches | Default |
|---|---|---|
| **passive** | Public DNS and RDAP. With `--takeover`, also crt.sh. Never the target. | always on |
| **light-active** | One unauthenticated GET to a dangling target (takeover `--verify`) | off; needs authorized `--scope` |
| **active** | Probing the target's infra (brute enum) | off; needs `--active` + authorized `--scope` |

### Scope file

```json
{
  "engagement": "acme-2026-q2",
  "authorized": true,
  "inScope": ["*.acme.com", "acme.com"],
  "outOfScope": ["legacy.acme.com"]
}
```

- No scope file: **passive-only**. Use mailrecon on domains you own or are authorized to assess.
- `authorized: false`: active checks refuse to run (safe staging state).
- `outOfScope` hosts are dropped from output **entirely**, even passively.
- Active checks only run against hosts matching `inScope`.

These defaults keep an assessment inside the authorized scope. An out-of-scope active probe can breach a contract, so mailrecon starts with the safe behavior.

## What it finds

**CRITICAL**
- DMARC `rua`/`ruf` pointing at an **unregistered, claimable domain** (confirmed via RDAP). Anyone who registers that domain can receive the organization's DMARC reports. Flagged `provable`.
- Confirmed subdomain takeover (fingerprint match + unclaimed-error body via `--verify`).

**HIGH**
- Multiple DMARC records: RFC 7489 treats the domain as having none (full spoofability).
- DMARC `p=none`, or no DMARC on a domain with MX.
- SPF `+all` / `?all`.
- Takeover candidate with a dangling CNAME (no live A record) and a fingerprint match.

**MEDIUM / LOW / INFO**
- `p=quarantine` where reject fits, `pct<100`, SPF softfail on senders, >10 SPF lookups (permerror), unlocked non-sending domains.

Within each severity, **`provable` findings come first**. A finding is `provable` when its impact can be demonstrated, such as an RDAP-confirmed unregistered report destination.

## Architecture

```
src/
  cli.ts            entrypoint: audit + bulk commands, arg parsing, concurrency pool
  lib/
    types.ts        Finding / DomainProfile / ScopeConfig + severity ranks
    scope.ts        authorization engine (the safety gate)
    dns.ts          passive DNS (DoH) + RDAP registrability
    audit.ts        single-domain orchestrator
    report.ts       csv / json / markdown formatters + ranking
  checks/
    dmarc.ts        DMARC parse, multiple-records, registrable report destinations
    spf.ts          SPF mechanisms, +all/?all, 10-lookup limit
    mx.ts           MX profiling + non-sending lockdown
    takeover.ts     crt.sh enum + runtime fingerprints + verify
```

## Fingerprint data

Subdomain-takeover fingerprints are fetched at runtime from [can-i-take-over-xyz](https://github.com/EdOverflow/can-i-take-over-xyz), cached for 24h at `~/.cache/mailrecon/`, with a vendored fallback so a broken upstream never kills a run.

## License

MIT
