# The Stack

The tools that hold a permanent seat at Renew AI. Every one of them earned it the same way: a verdict, a bounded test with the pass bar set in advance, and a graded report checked against the source — never the demo.

The foundation underneath all of it: **local models via Ollama** for volume work, **self-hosted n8n** as the workflow nervous system, and an AI judgment layer (Coop, the operator's chief-of-staff assistant, plus a second AI coworker for scouting and stress tests) that plans, verifies, and asks before anything irreversible happens.

## The eight seats

### 1. Firecrawl Local — website audits and lead verification
*Granted November 20, 2026 · runs locally, cloud fallback permanently off*
When we evaluate a local business's web presence, this gathers the evidence. Internal use only.

### 2. HyperFrames — the local render lane
*Granted November 20, 2026 · framework only*
Our short-video and content renders happen on our own machine at $0 per render. Paid generation models stay behind the operator's explicit say-so, every time.

### 3. Impeccable — the pre-ship design check
*Granted November 21, 2026 · detector mode*
Before any page or demo of ours ships, this reads it for design and accessibility problems. Read-only: it reports, the humans and the judgment layer decide.

### 4. n8n-mcp — the workflow reference librarian
*Granted November 21, 2026 · documentation and validation scope only*
A read-only reference for building and validating our n8n workflows. Its write tools exist — and stay parked behind a backup-first rule that hasn't been lifted.

### 5. The Cloudflare security-audit skill — the pre-ship security check
*Granted November 22, 2026 · a discipline, not a download*
An audit methodology we run against our own properties before they ship: read-only, nothing offensive, nothing aimed at anyone else's systems. Its first run found a real item on our own site within the hour.

### 6. Uptime Kuma — the watchdog
*Granted November 22, 2026*
Watches our own services around the clock and alerts the operator's phone when one goes quiet. Its test was simple and it passed it: we killed a service, and the phone buzzed in under three and a half minutes.

### 7. Google Maps Scraper Kit — listings and warm signals
*Granted November 30, 2026 · scope limited by its own test results*
Builds prospect lists of local businesses — names, phones, websites, ratings — and spots public signals of who's already investing in their marketing. Its seat is fenced: on retest, the emails it scraped failed provenance checks (roughly half the sample was junk harvested from page footers and license files), so **emails are excluded from its scope permanently**. Outreach addresses come only from what a business itself publishes, verified separately before any use.

### 8. Kaggle — the borrowed GPU lane
*Granted December 4, 2026 · free tier, synthetic data only*
Our proving ground for GPU work we don't own the iron for yet: a free dual-T4 bench/batch backend. A 14B open model ran on it at ~25.5 tokens/second warm with GPU offload verified, on the same class of task our own CPU-only node couldn't finish. Its fence is the point: synthetic and non-private data only, 30 GPU hours a week on the free tier, sessions ephemeral — a bench, not an always-on backend. It carries Local AI Studio media experiments and the custom "Hey Ellis" wake-model training until revenue buys owned GPU iron.

## How a tool gets on this list

It doesn't get bought, starred, or hyped onto it. The full rules are in [DOCTRINE.md](DOCTRINE.md); the evidence is in [BENCH.md](BENCH.md). The queue of what's *next* is deliberately short — the stack serves revenue first, and revenue is what buys the next layer.
