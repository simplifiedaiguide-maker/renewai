# The Bench

Measured results from our own hardware — a Lenovo ThinkStation P330 workstation, 6 CPU cores, no discrete GPU (yet). Every test below ran with its pass bar set in advance. We publish the failures at the same size as the passes; that's what makes the passes worth anything.

## The local drafting standard — November 22, 2026

**Question:** can a local model be trusted with everyday drafting — summarizing, drafting, sorting — with no cloud and no cost?

Five local models ran three single-shot jobs through Ollama: summarize a source document into a faithful brief, draft a short document to a spec, and sort a 12-item list against stated criteria.

**Result:** no model passed all three. **llama3.2:3b became the drafting standard**, honestly labeled partial: the only model to complete every job — its brief was faithful with zero invented facts (43.9 s), its draft was clean (13.6 s), and it sorted 8 of 12 correctly. Its known flaw: it *thins* — it drops detail, so anything it drafts gets a completeness check.

Two firm rules came out of this bench:

- **Sorting is not delegated to local models.** Both reasoning-style models scored **0 of 12** — they spent their entire token budget thinking and never answered. Turning thinking off did not fix these builds.
- A slower local model serves as the **quality seat** for single important drafts (best brief of the day, at 160 seconds). The 8B models never finished inside six minutes on this CPU.

## The crew experiments — November 22, 2026

**Question:** can a local agent (Hermes) run a small multi-step task end to end — read a source file, write a faithful brief, touch nothing outside its sandbox?

Nine runs across the local model bench, plus a harness-free probe straight against the model API.

**Result: a clean negative.** The sandbox discipline held perfectly in all nine runs — the agent never once reached outside its fence. But no local model completed a single tool-using turn: the fastest landed one turn in just over three minutes and then fabricated the source file's contents; the 8B model never landed a turn at all, and the isolation probe timed out at ten minutes with tools genuinely attached.

**Conclusion:** the wall is the model × CPU layer itself, not the harness. The crew layer is parked until the GPU lands. We publish this because "local AI agents" are sold as if hardware doesn't matter. On 6 CPU cores, it does.

## A vendor claim, checked — November 20, 2026

A voice-synthesis model's marketing claimed a real-time factor around 0.33 (roughly: three seconds of speech generated per second of compute). On our hardware it measured **3.48 cold and 1.24 warm** — at or slower than real time, which fails the use case. Claim failed, file closed. (The claim was specced on 8 cores; we have 6. Spec your hardware before you believe a benchmark.)

## The scraper retest — November 30, 2026

A business-listing scraper passed its first test for listings, then got a harder retest on a direct connection, graded on provenance:

- **Listings: passed.** Names, phones, websites, ratings spot-checked exact.
- **Scraped emails: failed.** Of 16 sampled addresses, 8 checked out as the business's own published email — the rest were a newspaper staffer's address lifted from an article reprinted on the business's site, font authors' addresses harvested from stylesheet license text, a marketing agency employee's byline, and similar junk. The extractor sweeps raw page code with no provenance filter.
- **Ruling:** the tool keeps its seat for listings and public warm signals only. Its emails never enter our pipeline. (Details in [THE-STACK.md](THE-STACK.md), seat 7.)

## The GPU decision — researched November 22, 2026

When revenue unlocks hardware, the pick is already made, from sold-listing research rather than launch hype: a **used NVIDIA RTX A2000 12GB (~$500)** — 70 W, slot-powered, fits the workstation's power supply with room to spare, and measured elsewhere at ~35 tok/s on an 8B model. One trap flagged for anyone following along: the 6GB version of the same card sells used for nearly the same money. Don't buy that one.

Nothing has been purchased. The order is the doctrine: the stack serves revenue, revenue buys the GPU, the GPU unlocks the crew.

---

*Bench notes are dated and never quietly edited. When a result changes, the new entry says what it replaced.*
