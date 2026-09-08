# Response to the Reviewer (Minor Revision)

**Manuscript:** BCRA-D-25-00575 — A Privacy-Preserving DAO Model Using NFT Authentication for the Punishment not Reward Blockchain Architecture
**Authors:** Talgar Bayan, Richard Banach

Dear Editor and Reviewer,

Thank you for the careful reading and for the generous assessment of the previous round. We are grateful that the live deployment and the replacement of estimated results with on-chain measurements were seen as strengthening the work, and we are equally grateful that you did not stop there. All four of the remaining comments were well aimed. Each pointed at a place where the paper either claimed more than it had shown, or left the reader to work out something we should have stated ourselves.

We have addressed all four, and we thank you in particular for the first comment. You were right that twenty-two transactions demonstrate deployment feasibility rather than scalability. Rather than argue the point, we went and measured it: the same contracts, at DAO sizes from ten to a thousand members. The result is reported exactly as it came out, including the one operation whose cost does grow with membership, and including a limit we had not previously recognised in our own design. That comment made the paper more honest as well as more complete.

Everything remains independently checkable:

- Contract, verified source: https://basescan.org/address/0x7f09e59FEd0d80be8A093065C60A98B5C6BFd2dD#code
- Repository, including the new scaling harness: https://github.com/tbayan/PnR_DAO

Below we answer each comment in turn. Every change is located by section, table or figure number, with page numbers in the revised manuscript given for convenience.

---

## Summary of changes

| # | Change | Location | Page | Comment |
|---|---|---|---|---|
| 1 | Keyword "Zero-knowledge proofs" replaced by "Soulbound tokens" | Keywords | 1 | 3 |
| 2 | Abstract records the gas-scaling result | Abstract | 1 | 1 |
| 3 | Contributions and section roadmap updated | §1.6 | 3 | 1, 2 |
| 4 | Paragraph stating that none of ZKP, MPC or FHE is in the deployed contract | §2.2, end | 5 | **3** |
| 5 | DKYC qualified as a property of the verification service, not of the contract | §3.1 | 7 | **3, 4** |
| 6 | Prior Layer 2 cost result cited in support of the platform choice | §4.1 | 10 | — |
| 7 | **New Table 3** — every mechanism as deployed / resting on an outside component / specified but not deployed | §4.2 | 11 | **3** |
| 8 | **New §4.4 "Trusted Components and Parameter Choices"** | §4.4 | 13 | **4** |
| 9 | **New Table 4** — all ten governance constants with the reasoning behind each | §4.4 | 14 | **4** |
| 10 | Threat model restated as four labelled assumptions A1–A4 | §5.1 | 13 | **2** |
| 11 | **New §5.5 "Summary of Claims and Their Boundaries"** | §5.5 | 15 | **2** |
| 12 | **New Table 5** — nine claims, the assumptions each needs, how each is established, and what is *not* claimed | §5.5 | 16 | **2** |
| 13 | **New paragraph naming the adversarial strategies** considered, and the two not defended against | §5.5 | 16 | **2** |
| 14 | **New §6.4 "Scalability with DAO Size"** — justification of the evaluation setting, method, validation, results | §6.4 | 20 | **1** |
| 15 | **New Figure 6** — gas against DAO size; batch punishment against separate calls | §6.4 | 21 | **1** |
| 16 | Load and limitations paragraph rewritten around what is now measured | §6.6 | 22 | **1** |
| 17 | Future directions extended: autonomous agents, a governance dataset, federated learning | §6.6 | 22 | 1 |
| 18 | Conclusion records the scalability result and the revised limitations | §7 | 23 | 1, 2 |
| 19 | Data availability names the scaling harness | Data availability | 25 | 1 |
| 20 | Figure 4 caption corrected: the stated colours did not match the plot | §6.2 | 19 | — |
| 21 | Figures 4 and 5 redrawn at the printed page width; abstract shortened to 258 words | §6.2, §6.3 | 19, 20 | — |
| 22 | Corrected the claim that Layer 2 adds protection "through Layer 2 consensus mechanisms" | §4.1 | 10 | — |

Items 6 and 20 to 22 were not requested. We found them while preparing this revision and thought it better to correct them than to leave them. Two are substantive: the Figure 4 caption named colours the plot does not use, and the platform discussion described a rollup as adding protection through a consensus of its own, which is not how an optimistic rollup works — a rollup inherits mainnet security rather than providing its own.

---

## Comment 1 — the evaluation is limited in scale

> Although the proposed system has been validated on a live blockchain, the evaluation remains relatively limited in scale. The experiments mainly demonstrate functional correctness and deployment feasibility, but provide limited evidence regarding the robustness and scalability of the framework under larger DAO communities, higher transaction volumes, or more complex governance scenarios. A more comprehensive discussion of these limitations, together with a clearer justification of the chosen evaluation setting, would strengthen the empirical contribution.

**Response.** We agree, and this comment produced the largest addition of the revision. You named five things; we take them in turn.

**The justification of the evaluation setting** (§6.4, p. 20). The mainnet run was designed to do one job well: cover the whole governance lifecycle — all eight operations, from identity verification through onboarding, deals, disputes and punishment — against the live contracts, at the fee the network actually charged, so that every figure can be re-checked from its transaction hash. What such a run cannot do is grow a DAO to thousands of members. A synthetic run has the opposite properties: it reaches any membership but produces no real fees. Rather than defend one against the other, we now run both and report them separately, and we say plainly in the opening paragraph of §6.4 that the mainnet run on its own shows deployment feasibility rather than scalability. That is your sentence, and we think you were right to write it.

**Method and its validation** (§6.4, p. 20). We compiled the same contracts that are verified on Base — same compiler version, optimiser setting and EVM target — and measured every operation on DAOs of 10, 50, 100, 250, 500 and 1,000 members. Each measurement begins from cold storage, so that a first read of a storage slot is charged the 2,100 gas an on-chain transaction would pay rather than the warm rate a single long-running test would otherwise apply. The harness reproduces the eight costs measured on Base to a mean absolute deviation of 5.6%; identity verification, for instance, comes out at 46,323 gas against 46,212 on-chain. We state explicitly that this agreement is what supports reading its projections, and that it remains a local measurement rather than a second live one.

**Larger DAO communities** (§6.4 and Figure 6a, pp. 20–21). Seven of the eight operations cost the same in a 1,000-member DAO as in a 10-member one, to the gas unit: a vote is 78,012 gas either way, onboarding 311,843. We give the structural reason rather than leaving it as an observation — these operations read and write a fixed number of storage slots keyed by an address or an identifier, and none iterates over the membership; even the quorum test reads `memberList.length` rather than walking the list.

One operation does grow, and we report it rather than omit it. When a removal proposal passes, `_removeMember` scans the member list, at one cold storage read per member examined. Measured across two orders of magnitude the cost is exactly linear, 104,860 + 2,556·n gas, with no residual. We bound it: the block gas limit on Base was 400,000,000 when we read it, so even the worst case — a member sitting at the end of the list — stays within a single block up to about 156,000 members, and costs \$0.78 at 10,000. We note that holding an index alongside the list would make removal constant-time, and we explain why we report the deployed contract's behaviour rather than a revised one: the paper cites a verified address, and we would rather the paper match it.

**Higher transaction volumes** (§6.4 and Figure 6b, pp. 20–21). Batch punishment is linear in the size of the batch, at 6,351 gas per member for a reputation penalty and 48,951 for an interaction restriction, so moderating 100 members in one call is 80% and 36% cheaper respectively than sending the same punishments separately.

**More complex governance scenarios** (§6.4, p. 21, and §6.6, p. 22). Proposal creation and voting cost the same with 200 proposals open at once as with one, because each proposal keeps its own storage and the operations never contend. Beyond that, we distinguish in §6.6 between procedures that are untested and procedures that are *absent*: appeals against a punishment, delegated voting and sub-committees are not in the contract at all, which makes them a design question rather than a measurement gap. We would rather say that than imply we had tested them.

**The limitation we did not previously see.** Measuring at scale showed us something we should report against our own interest. What grows with membership is not the price of an operation but the number of votes a decision requires, since quorum is set at half the roll. At the fees we measured, a complete decision costs about \$0.12 at 100 members, \$1.15 at 1,000 and \$11.40 at 10,000. We now state this as the real limit on the design as specified, and as a governance choice rather than a contract inefficiency: delegation, or a quorum defined over those who participate rather than over the whole roll, would reduce it, at the cost of the property that abstention currently counts against a punishment. We have implemented neither.

**The discussion of limitations** (§6.6, p. 22) was rewritten around what is now measured. It previously hedged that our measurements were of individual operations rather than of the system under many participants. Part of that is now settled, so the paragraph says what is settled and names the two gaps that remain: behaviour under *adversarial* load, and the absent governance procedures above.

The harness is in the repository under `scalability/` and reproduces every number above with a single command.

---

## Comment 2 — security claims rest on theoretical argument

> The security and privacy analysis has been considerably expanded; however, several important claims, particularly those related to privacy preservation, deterrence effectiveness, and resistance to sophisticated adversarial behaviors, are still supported primarily through theoretical arguments rather than empirical evidence or formal security analysis. The manuscript would benefit from a more explicit discussion of the assumptions, boundaries, and practical limitations of the proposed security model so that the claimed guarantees are presented with appropriate precision.

**Response.** Thank you — this is a fair characterisation, and we have restructured the section around exactly the precision you ask for. We read your comment as accepting argument-based security, provided a reader can tell which claims are enforced by code, which rest on a cryptographic assumption, and which are arguments about what is rational. The previous version did contain honest limits, but in prose where they were easy to miss.

**Assumptions** (§5.1, p. 13). The threat model now states four labelled assumptions — A1 the ledger, A2 cryptography, A3 verification, A4 minority collusion — so that every later claim can name the ones it needs. The section closes by saying that A3 and A4 carry most of the weight and that both can fail in practice: a verifier can be careless or captured, and in a small DAO a determined group can grow past the quorum. We prefer that to presenting the set as unconditional.

**Boundaries and precision** (§5.5 and Table 5, pp. 15–16). A new subsection sets out every claim against the assumptions it needs, how it is established, and what it does not cover. We distinguish three kinds of support, because the difference is the whole point of your comment: a property *enforced by the contract* holds because the code rejects the alternative and can be checked against the verified source; a *cryptographic argument* holds under A2 and the standard properties of the primitive; a *game-theoretic argument* establishes what is rational under the model, which is not the same as what people do. We state plainly that no claim rests on a machine-checked proof and that the contracts are neither formally verified nor independently audited.

**On privacy preservation.** Table 5 records that we claim computational confidentiality of the committed identity under the hiding property, and explicitly *not* unlinkability of activity: timing, counterparties and volume stay visible on a public ledger. We also record that confidentiality of votes is **not claimed at all** — votes are recorded in the clear, and the zero-knowledge voting of Algorithm 1 would provide it but is not deployed.

**On deterrence effectiveness.** Table 5 records that the claim is established by a game-theoretic argument with the deployed parameters, and that what is *not* claimed is that participants behave as the model predicts. No field data supports that, and §6.6 says a multi-year study with real communities is what would settle it.

**On resistance to sophisticated adversarial behaviour.** This is where your comment changed the paper most, because we had not named these strategies at all. §5.5 (p. 16) now works through them explicitly. An adversary registering many addresses is answered by the DKYC gate and the soulbound token. One who is removed and tries to return is answered by the same mechanism: the token is burned and rejoining requires a further identity clearing DKYC, so re-entry costs what the first registration cost rather than the price of a new key pair — this is now its own row in Table 5. A group that grows past the quorum is not defended against, and A4 is where we say so. And two behaviours we do not defend against at all are now stated plainly, with a row of their own: the contract has no proposal deposit and no rate limit, so a member willing to pay gas can open proposals to bury a legitimate one; and it does nothing about transaction ordering. Both have known remedies in deposits, rate limits and commit-reveal schemes, and neither is implemented here.

**Practical limitations.** Three rows of Table 5 are concessions rather than claims: vote confidentiality, escrow correctness under formal verification, and the scope of owner privileges. On the last, `simulateDKYC`, `batchPunishMembers` and `emergencyIdentityReveal` are owner-only; the model assumes that role is held by a consortium or a multisignature wallet, and we claim no guarantee against an owner who abuses it. We would rather a reader learn that from us than discover it in the source.

---

## Comment 3 — implemented against conceptual, consistently throughout

> While the revised manuscript clearly states that zero-knowledge voting and Huff-based optimizations are future extensions, the distinction between implemented functionality and conceptual design should be emphasized even more consistently throughout the paper to avoid any potential ambiguity for readers.

**Response.** Agreed, and thank you for pressing on it. We went through the whole manuscript looking for places a reader could be misled, rather than only the places already corrected.

**One place to settle the question for any feature** (Table 3, §4.2, p. 11). A new table lists every mechanism of the model in three groups: deployed and source-verified on Base; deployed but resting on a component outside the contracts, namely DKYC and the canonical bridge; and specified in this paper but not deployed, namely zero-knowledge voting and the Huff reputation loop. Each row names the contract function or the algorithm. We refer back to it wherever a mechanism is discussed.

**Three specific ambiguities we found and removed:**

- **The keyword list advertised "Zero-knowledge proofs"** (p. 1). A reader scanning keywords would reasonably conclude that zero-knowledge voting is delivered. Replaced with "Soulbound tokens", which is deployed and is in any case the better index term for the contribution.
- **§2.2 ended with "These techniques serve distinct purposes within our DAO model"** (p. 5), which reads as though zero-knowledge proofs, MPC and homomorphic encryption are part of the system. It now states that none of the three is in the deployed contract, that identity privacy rests on the commitment scheme of §2.1 alone, and that the section exists to frame the design space the extensions are drawn from.
- **§3.1 said the DKYC process "can be implemented using ZKPs or secure MPC"** (p. 7) without saying that this describes the model rather than the deployment. It now adds that these are properties of the verification service and not of the contract, that what reaches the chain is the outcome of the check, and that our deployment records that outcome as an attested flag.

The abstract, the contributions list and the section roadmap were updated to match.

---

## Comment 4 — DKYC as a trusted component, and the parameter rationale

> In addition, several implementation choices, such as the reliance on DKYC as a trusted component and the rationale behind specific system parameters, could be further justified to improve reproducibility and practical applicability.

**Response.** Thank you — these are the two places where an implementer would get stuck, and neither was justified. The new §4.4 (p. 13) covers both, placed before the security analysis so that Section 5 can rely on it.

**On DKYC as a trusted component.** We explain first why the check is off-chain at all: identity proofing is conducted over documents, and documents must not reach a public ledger, so the chain records only the outcome, which in our deployment is an attested flag written by `simulateDKYC`.

We then bound the trust rather than merely admitting it, which we think is the more useful answer. A verifier that can be fooled will admit identities that do not correspond to distinct people, and Sybil resistance fails at that point. It reaches no further. The verifier cannot vote on a member's behalf, because a vote requires the member's own key and the contract counts one vote per authentication token. It cannot move escrowed funds, which are released only by the parties to a deal or by dispute resolution. It cannot open an identity commitment, because disclosure is gated on a proposal reaching quorum. And every admission is itself a public transaction, so a membership roll inflated by a careless or captured verifier is visible on-chain and can be answered by the ordinary removal machinery. The trust governs who enters, not what happens afterwards.

We close by describing how the trust can be narrowed rather than removed: m-of-n independent attesters turn a single point of failure into a threshold assumption, and verifiable credentials issued under the W3C decentralised identifier and verifiable credential recommendations would move the trust to an issuer that does not observe the DAO.

**On the system parameters** (Table 4, §4.4, p. 14). All ten constants of the deployed contract are now listed with their values and the reasoning behind them. The reasoning is compositional rather than arbitrary, and we make that visible: a member absorbs five warnings, or two restrictions, before losing the right to propose; four restrictions take full standing to zero, which is the path to removal for repeated misconduct; a warning costs a provider two completed deals to undo, so recovery through honest work is possible but slower than damage; and quorum is taken over the whole membership rather than over those who turn out, so abstention counts against a punishment rather than for it.

We also say what we cannot claim. The parameters are declared `constant`, so a deployer fixes them before deployment — deliberately, since a DAO able to vote its own penalties down weakens the deterrent the model depends on. And they are a coherent starting set rather than values fitted to field data, which we do not have. The deterrence inequality of §5.4 is the tool for re-tuning them, and we explain how: a deployment in which members place little value on continued participation, or in which misconduct is rarely detected, needs heavier penalties or a lower proposal threshold to keep cooperation rational.

---

We are grateful for a review that was specific enough to act on. Three of the four comments improved how the paper states what it has done; the fourth sent us to measure something we had not measured, and turned up a limit in our own design that we would otherwise have missed. The paper is more accurate for all four, and we hope the revisions are satisfactory.

With kind regards,

Talgar Bayan and Richard Banach
