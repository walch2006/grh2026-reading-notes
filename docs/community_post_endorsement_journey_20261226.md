# Auditing a claimed GRH formalization — and getting one step stuck at arXiv's endorsement gate

*A journey note from the reading-notes & gap-locator project for the 2026 generalized Riemann hypothesis formalization (Alpöge–Claude). Level: checking / recomputation / restatement — **not a new proof**, and **not reviewed by the Clay Mathematics Institute**.*

## 1. What we did

We read the claimed 2026 GRH formalization end to end and turned it into something auditable:

- **A 113-unit crosswalk** — unit tag → Lean `file:line` → declaration → one-line reading ([theorems_table.md](../theorems_table.md)), covering all 113 numbered units of the proof tree.
- **An open-question inventory** — every translated unit card carries one true question; 60 recorded, **13 highlighted** across source/interpretation/structure strata under four pre-registered criteria ([gap-list.md](../gap-list.md)).
- **Deep checks** on the 13: one candidate source-level gap, one already-closed by a prior finding, the rest judged worth research — verdicts, evidence and their scopes are recorded, not smoothed.
- **A fully auditable trail**: this repository's first commit (**T0** = `495626ca`, 2026-12-26 13:32 +08) precedes everything; sha256 manifests, errata and even our own misjudgments are kept in an append-only ledger — *failures are not overwritten, they are the record*.

We claim no original mathematics. Machine-kernel acceptance of a proof is not acceptance by the mathematical community — that sentence travels with every piece we publish.

## 2. Where we're stuck

The companion preprint is ready (TeX source, checked, referenced). Submitting it to arXiv requires an **endorsement** for the math.HO category, and:

- we have no prior arXiv publications, so the institutional-email path (dual conditions, per the January 2026 policy update) does not apply;
- arXiv staff **cannot waive** endorsement requirements (stated in their own policy);
- the only remaining path is **personal endorsement** from an established arXiv author in the math domain, via a six-character code. Ours is on file (masked here: `TQBK××O`).

So: **one step slow, not rejected.** The paper isn't blocked on quality or content — it's blocked on a single human's signature.

## 3. How to unblock it — or just look around

- **If you are an established arXiv author in the math domain** and are willing to endorse a checking-level reading note (category check only, no review of content expected — you may also decline gracefully, that's a valid answer): **send me a private message** and I'll forward the code with full context. The code is deliberately not posted publicly — no group-shots, no pressure.
- **If you'd rather just look**: everything is here. Audit it against T0: [github.com/walch2006/grh2026-reading-notes](https://github.com/walch2006/grh2026-reading-notes). If you find an error in our reading, that's what the errata trail is for — corrections land as append-only records.

Either way: the work speaks through its ledger, not through this post.
