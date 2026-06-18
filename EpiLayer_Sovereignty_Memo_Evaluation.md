# Evaluation — "EpiLayer Sovereignty Structuring Memo" (v3, 9 June 2026)

> Reviewer note: independent evaluation of the memo `EpiLayer_Sovereignty_Memo re USA_v3_9June2026.docx`.
> Written 2026-06-17 at the request of Petter Graff, who disputes the factual premise on which
> the memo's headline finding about him rests. This is an assessment of the memo's reasoning — it is
> not legal advice, and it does not adjudicate facts I cannot independently verify.

---

## 1. TL;DR

The memo is **well-structured and internally coherent**, and its underlying sovereignty logic is mostly
sound. But its single most important move — escalating from the original "presumed/advisory" risk to a
**🔴 Critical, revoke-now emergency** — rests *entirely* on one input: the **system access matrix**.

That matrix asserts two things about you that you are now disputing:
1. that you hold **physical data-center access**, and
2. (by implication of bastion + vault) that you can reach **the deployment / production systems**.

If those assertions are wrong, the memo's "Critical Finding" framing about you **collapses back to the
advisory level** it started at, and the emergency revocation actions (B0b, B0c, B0d) are aimed at access
you don't have. **The accuracy of the access matrix is therefore the hinge of the entire Part B argument.**
That is the right thing to be confused about, and it should be reconciled before anyone acts on the memo.

A subtler point you should not dismiss, though: **a small part of the concern about you is genuinely
independent of your access** — it lives at *Level 4 (GNF / Norwegian classified)* and is about *clearance
eligibility and officer title*, not about what you can currently touch. That part is real but narrow, and
the memo does not cleanly separate it from the access-based part. Section 4 below untangles the two.

---

## 2. What the memo is

A confidential internal structuring memo arguing how **EpiLayer AS** can reach **Norwegian Sovereignty
Level 3 (EU Sovereign)** and **Level 4 (Norway Sovereign / GNF)** under the Capgemini/NSM framework, the
EU Cloud Sovereignty Framework ("SEAL", v1.2.1), and the newly-proposed **CADA** (3 June 2026).

It identifies two "US-nexus" risks:
- **Part A — Ownership:** Peder Nærbø (100% UBO, Norwegian citizen, US-resident) — physical DC + Bitwarden vault.
- **Part B — Operations:** **you** (CTO, dual US/Norwegian, US-resident) — claimed 7 of 9 access categories.

The v3 update's whole reason for existing is the access matrix, which it says "materially changes" the
prior assessment and justifies immediate, concrete access revocations rather than mere role re-scoping.

---

## 3. The factual discrepancy — and why it is decision-critical

Here is what the memo claims about your access versus what you assert:

| Access category | Memo's matrix | Your statement | Sovereignty weight if memo is right | Status |
|---|---|---|---|---|
| Physical DC access | **✓ has** | **"no access to physical DC"** | High (Level 4 disqualifier) | **DISPUTED — reconcile** |
| Kubernetes hosts (the deployment) | – none | "no access to deployment" | — | **Agrees** (memo concedes you lack it) |
| Zitadel / ID mgmt | – none | (implied: no) | — | **Agrees** |
| Bastion host / VPN | ✓ has | (you imply no real reach to deployment) | High (bypasses other controls) | **Likely disputed — reconcile** |
| Bitwarden superuser vault | ✓ has | *(not addressed by you)* | High (master key) | **Unaddressed — verify** |
| Remote hands tickets | ✓ has | *(not addressed)* | Medium | Verify |
| User management tool | ✓ has | *(not addressed)* | Medium | Verify |
| Source code | ✓ has | *(not addressed)* | Low (read-only is fine) | Likely benign |
| Billing export (no cust. names) | ✓ has | *(not addressed)* | Low (memo: "retain") | Benign |

**Why this is the hinge:** the memo itself says (§4, Risk Summary) that the *combination of bastion +
vault* is what makes the situation "more acute" than the original memo and turns it from a presumed risk
into a "confirmed" one. Remove physical DC and bastion from your column and the dramatic part of the
finding is gone. The memo's own §4.0 table even rates your source code as read-only-OK and your billing
export as "retain — low priority." Strip away the disputed high-weight rows and **most of what remains is
access the memo already classifies as benign.**

> **Action:** Before any of B0a–B0f are executed, EpiLayer should pull the *authoritative* access lists
> from the actual systems (Bulk's badge/access log, the bastion's configured users, Bitwarden's vault
> membership, IAM/user-mgmt roles, repo permissions) and reconcile them against the matrix. A memo that
> escalates to "🔴 NOW" on the strength of a matrix should be held to proving that matrix from primary
> sources. If the matrix was inferred or assumed rather than exported from the systems, that is a defect.

---

## 4. Untangling your actual question: "why does my citizenship warrant a warning?"

Your instinct is half-right. There are **two completely different reasons** a US-person triggers a
sovereignty flag, and the memo blends them. Separating them resolves the confusion:

### 4a. The access/compulsion reason — *depends entirely on what you can touch*
The logic: under the US CLOUD Act / FISA 702 / subpoena / NSL, a US-person can be **compelled** to hand
over data, disclose credentials, or use access they hold. **This risk is proportional to your actual
access.** No access → almost nothing to compel. This is the reason the memo leans so hard on the access
matrix — and it is exactly the reason your dispute matters. **If you genuinely have no physical DC and no
deployment access, the compulsion risk attributable to you is largely theoretical, and the memo overstates
it.** On this axis, your confusion is justified.

### 4b. The clearance / "decisive authority" reason — *largely independent of access (Level 4 only)*
The Norwegian Level 4 / GNF regime (and CADA's "ability to prevent third-country interference" criterion)
asks a different question: *can every person with decisive authority over the service be security-cleared
by NSM, and is the chain of control free of third-country reach?* A dual US citizen residing in the US is
generally **not NSM-clearable** at the level GNF workloads demand — **regardless of current access**,
because the concern is the *capacity to be compelled or influenced*, plus the *officer title* (a "CTO" is
presumed to have or be able to obtain control). This is why the memo can flag you even while admitting you
lack Kubernetes/Zitadel access.

**The key nuance:** 4b is a **Level 4 / GNF-only** problem, and it bites only if EpiLayer actually pursues
classified Norwegian government workloads. For **Level 3 (EU Sovereign)** — the realistic near-term target —
the memo's *own* text (§3.1, §4.1) concedes that the ownership layer "is not itself directly disqualifying"
and that the requirement is simply that **operational activity** be performed by cleared EU nationals. A
CTO acting as architect/advisor **with no production access** is already substantially Level-3-compatible.
So at Level 3, your citizenship is **not** a disqualifier; it's a documentation item.

**Bottom line on your question:** your dual citizenship by itself does *not* warrant a "Critical" warning.
What the memo is really reacting to is the *access matrix* (axis 4a) — which you dispute — plus a *Level 4
clearance* concern (axis 4b) that is real but narrow and only relevant if/when EpiLayer chases GNF clients.
The memo's error is presenting these as one fused, urgent, person-level red alert rather than two separate,
differently-weighted, differently-timed issues.

---

## 5. Where the memo is genuinely right / strong

- **The framework choice and structure are sound.** Splitting ownership-nexus (Part A) from operational-
  nexus (Part B), and mapping each to SOV dimensions and to Level 3 vs Level 4, is the correct shape.
- **The governance-firewall toolkit (A1–A3) is legitimate and standard** — articles-of-association carve-
  outs, delegation of authority to a Norway-resident officer, and a foreign-request protocol are exactly
  the mechanisms used in e.g. French "Cloud de Confiance" structures. Good, real, proportionate advice.
- **The Bitwarden superuser vault finding is the one strong, access-independent point.** *If* you (or
  Peder) actually hold the superuser vault, that genuinely is a master-key single-point-of-failure, and
  revoking + rotating is sensible hygiene **irrespective of the sovereignty framing**. Note this is the
  one item in your column you did *not* dispute — see §7.
- **The "positive finding" is fair and important:** production (K8s + Zitadel) being restricted to
  non-US persons (Riederer, Kichukov, John) is correctly highlighted as existing partial compliance.
- **Separating "operate" from "design/advise"** (B1 role re-scoping) is the right conceptual move and is
  to your advantage — it's the path that lets you remain CTO/architect without being a sovereignty problem.

---

## 6. Where the memo is weak, overstated, or should be challenged

1. **Severity is entirely matrix-dependent and the matrix is unverified.** The whole v3 escalation rests
   on access facts that — per your account — are at least partly wrong. A memo that drives "🔴 NOW" actions
   should cite the *source* of each access assertion (system export vs. assumption). It doesn't.
2. **It conflates "US citizen" and "US resident," and conflates axis 4a with 4b.** These have different
   mechanisms and different remedies; fusing them inflates the apparent severity.
3. **It does not distinguish Level 3 urgency from Level 4 urgency for you.** Almost everything that makes
   you a "Critical" problem is a *Level 4 / GNF* concern. If EpiLayer's near-term market is Level 3
   commercial/public-sector (not GNF classified), most of Part B is **not** "🔴 NOW."
4. **Internal inconsistency** in the SEAL/Level mapping (e.g., the SOV-5 row reads "SEAL-2 / Level 3"
   while every sibling row reads "Level 2") — minor, but it's the kind of slip that undermines confidence
   in a document whose authority depends on precision.
5. **Forward-dated / emerging frameworks stated as near-settled.** CADA is explicitly *not law* (the memo
   says so), and the "SEAL v1.2.1" and "Capgemini Levels 1–5" references should be checked against primary
   sources before they're quoted to investors or assessors. The memo's commercial framing ("reference
   implementation of CADA Level 3") is salesmanship, not assessment — fine, but label it as such.
6. **Tone is more alarmist than the underlying facts (as you describe them) support.** "Single highest-
   priority remediation item," "renders all other controls moot," "renunciation of US citizenship" — these
   are strong claims to hang on an unverified matrix. The B6 "renounce your citizenship" item in particular
   is disproportionate as a written recommendation about a named individual in an internal doc.

---

## 7. The one thing you did *not* dispute — and should address head-on

You told me you lack **physical DC access** and **deployment access**. You did **not** address the
**Bitwarden superuser vault**, which the matrix says you hold. This matters because:

- The vault is the memo's strongest *access-independent* argument. "I can't reach the deployment" and
  "I hold the superuser vault" are in **tension** if that vault contains production credentials — because
  then the vault *is* an indirect path to the deployment, which is precisely the memo's point.
- So when you reconcile the matrix, the vault is the row to nail down first. Two clean outcomes:
  - **You don't actually hold it** → another factual error in the memo, and Part B weakens further.
  - **You do hold it** → revoking/rotating is reasonable hygiene regardless of sovereignty, and you can
    concede that one item gracefully while still rejecting the physical-DC / deployment claims.

Get specific about what the vault actually contains, too: a vault scoped to billing/SaaS logins is a very
different sovereignty object from one holding root/kubeconfig/PKI material.

---

## 8. Recommended response (if you're rebutting or correcting the memo)

1. **Demand the provenance of the access matrix.** Ask the author to show, per cell in your row, the
   system-of-record export it was derived from. Reconcile against reality. This is the whole ballgame.
2. **Correct the record in writing**, cell by cell: which categories you hold, which you don't, scoped to
   exactly what. Especially: physical DC (you say no), Kubernetes (memo agrees no), bastion, and the vault.
3. **Insist the memo separate Level 3 from Level 4.** Ask: *is EpiLayer's near-term target market GNF/Level 4
   classified, or Level 3 commercial/public-sector?* If the latter, most of Part B's urgency evaporates and
   the right action for you is the (uncontroversial) B1 architect/advisor scoping, not emergency revocation.
4. **Accept the genuinely sensible items** so your rebuttal reads as principled, not defensive: vault
   revoke/rotate (if you hold it), source-code-to-read-only, routing future privileged access through an
   audited Norway-resident bastion. These cost you little and are good practice.
5. **Push back on B6 (citizenship renunciation)** as inappropriate to memorialize about a named individual;
   relocation/role-scoping achieves the Level-4 segregation goal without it.
6. **Note the framing conflict of interest** if relevant: the memo doubles as an investor/commercial
   narrative ("reference implementation of CADA Level 3"). A document that is simultaneously a risk
   assessment and a sales pitch has an incentive to maximize the drama of the problem it then solves.

---

## 9. Net assessment

| Dimension | Verdict |
|---|---|
| Framework & structure | **Strong** — correct shape, right legal instruments |
| Governance recommendations (A1–A3, B1–B3) | **Sound and proportionate** |
| Factual foundation (the access matrix) | **Unverified and partly disputed — the central weakness** |
| Treatment of *you* specifically | **Overstated** — fuses an (disputed) access claim with a (narrow, Level-4-only) clearance claim into one red alert |
| Separation of Level 3 vs Level 4 urgency | **Missing** — and this is what makes it feel disproportionate to you |
| Tone / proportionality | **More alarmist than the (disputed) facts support** |

**Your confusion is warranted.** A dual citizen with *no* physical-DC and *no* deployment access is, on the
*compulsion* axis, a minor and largely documentary sovereignty item at Level 3 — not a "Critical Finding."
The memo reaches "Critical" only by way of an access matrix you say is wrong on its key rows. Reconcile the
matrix from primary sources, force the Level-3-vs-Level-4 distinction, settle the Bitwarden-vault question
honestly, and most of the alarm attached to your name should resolve. The legitimate residue — Level-4 / GNF
clearance ineligibility — is real but conditional on EpiLayer actually pursuing classified Norwegian workloads.

---

## 10. Caveats

- I have **not** verified any access facts; I cannot see EpiLayer's systems. §3's "disputed" labels reflect
  *your* assertion vs. the *memo's* — both need confirmation from systems-of-record.
- This is **not legal advice.** NSM clearance rules, CLOUD Act reach over dual citizens, and articles-of-
  association mechanics need qualified Norwegian counsel — the memo's own disclaimer says the same.
- Some frameworks cited (SEAL v1.2.1, Capgemini Levels, CADA) should be checked against primary sources
  before being relied on externally; treat the memo's characterizations as claims, not established fact.
