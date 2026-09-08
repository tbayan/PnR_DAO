# Changes for the minor revision (R3)

Manuscript BCRA-D-25-00575. Editor's decision of 27 August 2026: minor revision, with
acceptance in view. Reviewer 1 raised nothing further; all four remaining points are
Reviewer 2's.

This file records what changed, where, and why it answers a given point. It is the
source the response letter is written from, and the record of what was deliberately
**not** done, which is usually what gets asked about next.

Final numbering after the edits (three tables were inserted ahead of the existing ones,
so two of them shift):

| | Label | Note |
|---|---|---|
| Table 1 | `table:notations` | unchanged |
| Table 2 | `tab:dao_governance_comparison` | unchanged |
| **Table 3** | `tab:implementation_status` | **new** |
| **Table 4** | `tab:parameters` | **new** |
| **Table 5** | `tab:security_claims` | **new** |
| Table 6 | `tab:empirical_costs` | was Table 3 |
| Table 7 | `tab:measured_gas` | was Table 4 |
| Figures 1–5 | | unchanged |
| **Figure 6** | `fig:scalability` | **new** |

Section numbering: §4.4, §5.5 and §6.4 are new, so the old §6.4 and §6.5 become §6.5
and §6.6. All cross-references use `\ref{}`, so the source is self-consistent.

---

## Point 1 — evaluation is limited in scale

> *"…provide limited evidence regarding the robustness and scalability of the framework
> under larger DAO communities, higher transaction volumes, or more complex governance
> scenarios. A more comprehensive discussion of these limitations, together with a
> clearer justification of the chosen evaluation setting…"*

**Read as:** two asks — justify why 22 mainnet transactions was the right experiment,
and bound the claim honestly. They did not ask for new experiments. We did one anyway,
because the criticism is answerable with evidence rather than hedging, and the evidence
was cheap to obtain from the contract we had already deployed.

### What changed

**New §6.4 "Scalability with DAO Size"** (`main.tex`), five paragraphs plus Figure 6.

1. *Justification of the setting.* States what a live mainnet run gives (the whole
   lifecycle, real fees, every figure re-checkable from a transaction hash) and what it
   cannot give (membership at scale); states that a synthetic run has the opposite
   properties; so both were run and are reported separately. This is the direct answer
   to "clearer justification of the chosen evaluation setting."
2. *Method and validation.* Same contracts as the verified deployment, same compiler,
   optimiser and EVM target, measured on a local EVM at 10/50/100/250/500/1000 members,
   with storage forced cold so a first slot read costs the 2,100 gas it would on-chain.
   Reproduces the eight live measurements to a mean absolute deviation of 5.6%.
   **The validation is what licenses the projections**, and it is stated as such.
3. *The result.* Seven of eight operations are constant in DAO size to the gas unit
   (vote 78,012 and onboarding 311,843 at n=10 and n=1000 alike), with the structural
   reason given: those operations touch a fixed number of slots keyed by address or id,
   and even the quorum test reads `memberList.length` rather than walking the list.
4. *The exception, disclosed.* `_removeMember` scans `memberList`, so removal costs
   104,860 + 2,556·n gas, exactly linear with zero residual. Bounded: within one Base
   block (400,000,000 gas, read live) up to ~156,000 members; $0.78 at n=10,000. Notes
   that an index would make it constant-time.
5. *Load and complexity.* Batch punishment linear in batch size — 6,351 gas/member for
   a reputation penalty, 48,951 for a restriction, so 100 in one call is 80% and 36%
   cheaper than separate transactions. Proposal and vote gas identical with 200
   proposals open as with one.
6. *What genuinely grows.* Quorum at half the roll means a decision needs ⌈n/2⌉ votes:
   ≈$0.12 at 100 members, $1.15 at 1,000, $11.40 at 10,000. Framed honestly as the real
   limit of the design as specified, and as a governance choice rather than a contract
   inefficiency, with the delegation trade-off named.

**Rewrote the load paragraph in §6.6** (limitations). It previously hedged that "our
measurements are of individual operations rather than the system under many simultaneous
participants." Part of that is now measured, so the paragraph says what is settled and
splits what remains into two named gaps: adversarial load (proposal flooding, ordering
games), and governance procedures that are *absent from the contract* rather than
untested in it (appeals, delegation, sub-committees) — which answers the reviewer's
"more complex governance scenarios" precisely.

**Supporting artifacts, all in the repository:**

- `scalability/` — Foundry harness. `test/Scalability.t.sol` runs three experiments
  (size sweep, batch sweep, concurrency sweep); `src/PnRDAO.sol` is the deployed source;
  `foundry.toml` pins solc 0.8.19, optimizer 200, Cancun. Self-contained: no forge-std
  checkout, only OpenZeppelin 4.9.6. Runs in under a second.
- `On-Chain Data/scalability_gas.csv` — the harness output.
- `Analysis/plot_scalability.py` → `paper_bcra/figure6_scalability.png`.
- `scalability/README.md` — how to run it, and the two caveats a reader needs
  (cold-state forcing via `vm.cool`; execution gas vs the 21,000 intrinsic).

### Deliberately not done

- **The O(n) removal was disclosed, not fixed.** A three-line index mapping would make
  it constant-time, but redeploying would invalidate the verified address
  `0x7f09…d2dD`, the 22 transaction hashes, Table 7 and the Data availability section —
  reopening the deployment story that R2 established. The paper reports the deployed
  contract's real behaviour and names the improvement.

---

## Point 2 — security claims rest on theory, not formal analysis

> *"…would benefit from a more explicit discussion of the assumptions, boundaries, and
> practical limitations of the proposed security model so that the claimed guarantees
> are presented with appropriate precision."*

**Read as:** they accept argument-based security. What they will not accept is a reader
being unable to tell what is proved from what is argued from what is assumed. §5 already
contained honest limits, but in prose where they were easy to miss.

### What changed

**§5.1 Threat Model rewritten** to state four labelled assumptions — A1 ledger,
A2 cryptography, A3 verification, A4 minority collusion — as a `description` list, so
that later claims can name the ones they need. Closes by saying that A3 and A4 carry
most of the weight and that both can fail in practice, rather than presenting the set as
unconditional.

**New §5.5 "Summary of Claims and Their Boundaries"** with **Table 5**
(`tab:security_claims`): each claim against the assumptions it needs, how it is
established, and what it does **not** cover. Seven rows, including three that are
concessions rather than claims:

- **Vote confidentiality — explicitly not claimed.** Votes are recorded in the clear;
  Algorithm 1 would provide it and is not deployed.
- **Escrow correctness** is enforced by the contract but the contracts are unaudited and
  not formally verified.
- **Owner privileges** — `simulateDKYC`, `batchPunishMembers` and
  `emergencyIdentityReveal` are owner-only; the model assumes a consortium or
  multisignature owner and claims no guarantee against one who abuses the role.

The lead-in paragraph distinguishes the three kinds of support — enforced by the
contract (checkable against the verified source), cryptographic argument (holds under
A2), game-theoretic argument (what is rational, not what people do) — and states plainly
that no claim rests on a machine-checked proof. A closing paragraph draws the boundary:
the model defends entry and consequence, not the observability of behaviour on a public
ledger.

`\label{eq:deterrence}` added to the deterrence inequality in §5.4 so it can be cited
from Table 4 and Table 5.

---

## Point 3 — implemented vs conceptual should be consistent throughout

> *"…the distinction between implemented functionality and conceptual design should be
> emphasized even more consistently throughout the paper to avoid any potential
> ambiguity for readers."*

**Read as:** fixed where they looked (algorithm captions, §4.2, conclusion), but gaps
remain elsewhere. Found by grepping every mention of ZKP/MPC/FHE/Huff.

### What changed

- **Keywords.** "Zero-knowledge proofs" removed and replaced with "Soulbound tokens".
  A reader scanning keywords would otherwise conclude ZK is delivered. Soulbound tokens
  are deployed and are a better index term for the contribution.
- **§2.2, closing paragraph added.** The section previously ended "These techniques serve
  distinct purposes within our DAO model", which reads as though ZKP, MPC and FHE are in
  the system. Now states plainly that none of the three is in the deployed contract, that
  identity privacy rests on the commitment scheme of §2.1 alone, and points at Table 3.
  **This was the largest remaining ambiguity in the paper.**
- **§3.1.** "The DKYC process can be implemented using various techniques, such as ZKPs
  or secure MPC" described the model, not the deployment. Now adds that these are
  properties of the verification service rather than of the contract, that what reaches
  the chain is the outcome of the check, and that the deployment records it as an
  attested flag, with a pointer to §4.4.
- **New Table 3** (`tab:implementation_status`) in §4.2: every mechanism in three groups
  — deployed and source-verified on Base; deployed but resting on a component outside the
  contracts (DKYC, the canonical bridge); specified in this paper and not deployed (ZK
  voting, Huff). Each row names the contract function or the algorithm.
- **Abstract** gained a clause on the scalability result; **§1.6 contributions** and the
  **§1.6 roadmap** updated to mention the scaling study and the claims summary.

---

## Point 4 — DKYC trust and parameter rationale

> *"…the reliance on DKYC as a trusted component and the rationale behind specific system
> parameters, could be further justified to improve reproducibility and practical
> applicability."*

**Read as:** an implementer's complaint. Someone rebuilding this gets stuck in exactly
two places: why a trusted verifier is acceptable in a decentralised system, and where the
numbers came from.

### What changed

**New §4.4 "Trusted Components and Parameter Choices"**, placed before the security
analysis so that §5 can rely on it.

*On DKYC*, four points:

1. Why it is off-chain at all — identity proofing runs over documents, and documents must
   not reach a public ledger, so the chain records only the outcome.
2. What it is in the deployment — an attested flag written by `simulateDKYC`.
3. **How far the trust reaches, stated as a bound.** A fooled verifier breaks Sybil
   resistance and nothing else: it cannot vote for a member (that needs their key), move
   escrowed funds (released only by the parties or dispute resolution), or open a
   commitment (gated on quorum). Every admission is a public transaction, so an inflated
   roll is visible and answerable by the ordinary removal machinery.
4. How to narrow it — m-of-n attesters, or W3C DIDs and verifiable credentials so the
   trust moves to an issuer that does not observe the DAO. Both cited as footnote URLs,
   following the convention Reviewer 1 asked for in R1 (standards in footnotes, not the
   `.bib`). **Both URLs were checked before citing**: DIDs v1.0, W3C Recommendation
   19 July 2022; VC Data Model v2.0, W3C Recommendation 15 May 2025.

*On parameters*, **new Table 4** (`tab:parameters`): all ten deployed constants with
value, the contract constant where applicable, and the reasoning. The reasoning is
compositional rather than per-row — a member absorbs five warnings or two restrictions
before losing the right to propose; four restrictions take full standing to zero; a
warning costs a provider two completed deals to undo; quorum is over the whole roll so
abstention counts against a punishment.

Closing paragraph: they are `constant`, so a deployer fixes them before deployment, and
that was deliberate — a DAO that can vote its own penalties down weakens the deterrent.
States that the values are a coherent set rather than fitted to field data we do not
have, and that Equation `eq:deterrence` is the tool for re-tuning them.

---

## Incidental fix

`fig:measured_gas` (Figure 5) had a label but was never referenced in the text — a
pre-existing issue, confirmed against the pre-revision file. A sentence in §6.3 now
refers to it.

## Checks run

- Environments balanced; labels unique; every `\ref` resolves; every `\cite` key present
  in `references.bib`.
- `AI_words_avoid_to_use.md` blacklist: **0 hits across the whole file** (memory records
  that an external merge silently reverted this cleanup once, so it was re-run over
  everything, not just the new text).
- Every gas and USD figure in the new prose re-derived from
  `On-Chain Data/scalability_gas.csv` and `On-Chain Data/base_live_cost_summary.csv`.
  All match.
- No new `.bib` entries, so no new reference-metadata risk.
- No LaTeX build here; typesetting is done in Overleaf.

## To upload to Overleaf

`paper_bcra/main.tex` and the new `paper_bcra/figure6_scalability.png`. The other five
figures and `references.bib` are unchanged.

---

## Second pass (pre-submission)

- **Figure 6** redrawn: each of the seven size-independent operations now carries its
  own marker and a step on a single blue ramp, with the marker repeated beside its
  label, so the lines are traceable individually and in greyscale.
- **Tables 3–5 formatting.** They used `p{}` columns, which justify by default and so
  stretched inter-word spacing on short cells. Added `array` and a ragged-right column
  type; all three now set tightly.
- **§5.5 tightened.** It had three prose blocks around one table, two of which restated
  the table. §5 is down from 1,679 to 1,604 words. Note for the record: §5.1–5.4 are
  *not* new, they were in the R2 submission and are what the reviewer praised.
- **Figures 4 and 5 recompacted** to the printed width (3.63 in → 2.45 in, 3.60 in →
  2.69 in), placed 1:1 rather than drawn large and scaled down.
- **Abstract** trimmed from 280 to 258 words for the Elsevier limit.
- **Two self-citations added**, each earning its place: `bayan2024blockchain`
  (arXiv:2409.19828, our earlier Layer 2 cost result) in §4.1, and `bayan2026dataset`
  (Data in Brief, round-level federated learning with Layer 2 overhead) in the §6.6
  federated-learning paragraph. Self-citation is 6 of 30, 20%.
- **Declined**, as gratuitous or confusing: `t2025image` and `bayan2025enhanced` are not
  blockchain work; `bayan2026new` is the Mendeley deposit of the same data as
  `bayan2026dataset`; `bayan2024privacy` is the arXiv preprint of this manuscript, which
  should be disclosed to the editor rather than cited as a reference.
- **Two pre-existing errors corrected**, neither introduced by this revision: the
  Figure 4 caption named grey/blue/green where the plot uses blue/gold/purple, and §4.1
  claimed Layer 2 adds protection "through Layer 2 consensus mechanisms", which
  misdescribes an optimistic rollup.
- Filler removed ("robust methods", "essential properties", "key concepts"), and one
  60-word sentence in §6.6 split into three.

---

## Third pass (final pre-submission audit)

Ran the four comments back against the manuscript as sixteen atomic sub-asks. Fifteen
were already answered. One was not, and it was the reviewer's own phrase:

- **Comment 2 named three claim families** — privacy preservation, deterrence
  effectiveness, and *resistance to sophisticated adversarial behaviours*. Table 5
  covered the first two. The third had no row and no paragraph, so a reviewer ticking
  off their own list would have found it missing. Fixed by adding two rows to Table 5
  (re-entry of a removed member, which the design does resist; proposal flooding and
  transaction ordering, which it does not) and a paragraph in §5.5 that walks the
  adversarial strategies one by one and says for each whether it is resisted, bounded
  by an assumption, or not defended against. Table 5 now has nine rows and still fits
  one page.

Other changes in this pass:

- **`align` removed as a verb** (five instances). It is on the highest-risk list in
  `AI_words_avoid_to_use.md` and had been missed in earlier passes: "aligned governance
  structures", "aligns participant behaviour", "consequences aligned with behavioural
  modification" (twice), "aligning with Anti-Money Laundering requirements". Replaced
  with plain verbs. "Fresh addresses" was kept: the list bars *fresh* in the figurative
  sense, and this is the literal one.
- **`primarily` → `mostly`** in the Polygon sentence, since the list bars it as padding.
- **Response letter rewritten** as a full document: opens with thanks, answers each
  comment against the specific things it named, and locates every change by section,
  table or figure with a page number. The summary table now runs to 22 items.

Final state: 0 build errors, 0 undefined references, 25 pages, 31 references, every
entry cited, no duplicate labels, no near-duplicate sentences, abstract 258 words,
zero AI-list words outside the verbatim reviewer quotes, harness reproduces its CSV
byte-identically.

## Figure 1 redrawn in an academic register (pre-submission)

`Analysis/architecture_figure.py` generates Figure 1; it replaced an inline TikZ
version and, before that, a raster image and a draw.io file. The layout was sound but
the visual register was not: it read as an infographic rather than a journal figure.
Changed, with the layout logic kept intact:

- **Eleven decorative icons removed** (linked rings, stacked layers, ID card, coins,
  ballot box, gauge, staircase, eye, people, shield, padlock). They carried no
  information the labels did not already carry, and metaphor-icons of that kind are a
  slide-deck convention. This was the largest single tell.
- **Fills changed from pastel tints to white**, with colour retained on the borders, so
  the contribution-versus-foundation distinction survives without the coloured wash.
  The legend swatches keep a light fill, where it still helps.
- **Typography**: middot separators replaced with commas, "&" with "and", and an
  en-dash bug fixed where `--` was printing literally in `types T1--T5`.
- **Governance box rebalanced.** Removing the icons left a void, so the voting rule
  moved up beside the heading and the three mechanisms now sit in one row.
- Note for the record: **scienceplots would not help here.** It is a style sheet for
  axes, ticks, grids and line cycles; this figure has none of those, so applying it is
  a no-op. The register came from the iconography and the fills, not the plot style.

Backup of the previous generator kept outside the repository during the edit.
