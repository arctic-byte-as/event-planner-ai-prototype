# Mandat — product notes

A proof of concept for populating medico-legal expert witness reports from an ambient
clinical scribe (Heidi Health or Tandem Health).

Prototype: [`index.html`](index.html) — one self-contained file, no build step, no
dependencies. Open it in a browser.

---

## The problem, stated precisely

A medico-legal expert witness is a consultant who examines a claimant and writes a report
for the court. The examination takes 30–45 minutes. The report takes another three to four
hours, and almost none of that time is clinical judgement:

- reading several hundred pages of disclosed GP and hospital records
- building a chronology from them
- dictating or typing the narrative sections
- reconciling what the claimant said today against what the records say
- formatting it into the structure the instructing solicitor and the court require

The expert is paid per report, so the hours are the constraint on their income and on the
practice's throughput. Turnaround is also the thing instructing solicitors complain about.

**An ambient scribe alone does not fix this.** Heidi and Tandem write an excellent clinical
consultation note. A medico-legal report is a different object: it answers a solicitor's
numbered questions, separates fact from opinion, must comply with Practice Direction 35,
and has to survive cross-examination. The scribe is an input. The report layer is the
product.

## Who this is for

| | |
|---|---|
| **Primary user** | The reporting expert — a consultant (orthopaedics, psychiatry, pain medicine) doing medico-legal work alongside or instead of clinical practice. |
| **Likely buyer** | Unknown, and this matters. Either the expert themselves, or the medico-legal agency that routes instructions to them. Different products, different price points. **This is R3 below.** |
| **Beneficiary** | The instructing solicitor, who gets a faster, better-sourced report. |
| **Not the user** | The claimant. They are the subject of the report, and their consent to recording is a hard requirement, not a checkbox. |

## Jobs to be done

1. *When I finish an examination, I want the narrative sections already drafted, so I am
   editing rather than dictating.*
2. *When the claimant's account differs from the records, I want to know before I sign, not
   in cross-examination.*
3. *When I sign a statement of truth, I want to be certain every sentence is mine.*
4. *When a solicitor asks me for a report in ten days, I want to say yes.*

Job 3 is the one that decides whether this business exists. Everything in the prototype's
design serves it.

---

## Riskiest assumptions

These are on the prototype's overview screen deliberately, so the founder shows the client
what we do not yet know rather than pretending we do.

**R1 — Will an expert trust a draft they did not dictate?**
The killer. Experts sign a statement of truth; their registration and reputation are on the
line. If the honest answer is "I would rewrite it all anyway", there is no product.
*Prototype's answer:* no sentence is presented as finished. Text is provisional until the
expert approves that section, and the approval is recorded.

**R2 — Is the record cross-check valuable enough to sell on its own?**
If contradiction-spotting is where the value is, the scribe is a feature and the wedge is
record review — which needs no microphone, no consent, and no vendor dependency. That is a
materially easier business to start.
*Ask the client:* would you buy the record-review pass alone, today, for reports you have
already dictated?

**R3 — Expert or agency as buyer?**
Independent experts buy tools with their own money. Agencies and medico-legal reporting
organisations buy throughput and control the instruction flow, which makes them both the
better customer and the harder sale.
*Ask the client:* who chose your current dictation service, and who pays for it?
*Deliberately not on screen.* Showing a prospective client that we have not decided whether
they are the buyer is not candour, it is drift. Ask it over coffee.

**R4 — Must AI-assisted drafting be disclosed to the court?**
Unsettled. A cautious solicitor raises it in the first meeting, and having no answer ends
the conversation.
*Prototype's answer:* an optional Appendix D stating how AI was used and confirming the
opinions are the expert's own. On by default.

---

## Design decisions worth defending

**Every sentence carries its provenance.** Highlighted passages resolve to a transcript
timecode or a bundle page; anything that is the expert's own reasoning is marked unsourced
rather than dressed up as fact. PD 35 3.2(3) requires the expert to make clear which facts
are within their own knowledge — the interface enforces the rule rather than reminding the
expert of it.

**Red flags block, amber flags warn — and every flag can be dismissed.** A contradiction
between the claimant's account and the records stops a section being approved. A missing
range of opinion is advisory. Either can be dismissed outright with a recorded reason,
because a flag can be wrong and the expert outranks the tool. Software should not overrule
an expert on a matter of judgement, but it should refuse to let a known conflict through
silently.

**Mandat never writes a sentence only the expert could know is true.** It will not state
that the expert raised a discrepancy with the claimant, that identity was checked, or what
was observed while the claimant dressed. Those are expert-entered fields, marked as such in
the draft. It does not generate a diagnosis at all: it lists the findings a diagnosis can
cite and leaves the section empty.

**The audit trail is the expert's defence, not their exposure.** Per-section dwell time and
edit counts, so the record shows deliberation. There is no bulk-approve button — "you
approved eight sections of this report in one second, Mr Verhoeven?" is a question nobody
should have to answer. Recordings are held under legal hold for the life of the claim, never
auto-deleted while a claim is live.

**The tool never signs.** The declaration and statement of truth are locked template
wording. Export is blocked until every section is approved by a named person.

**The scribe is an adapter, not the platform.** Jurisdiction decides the vendor: Heidi for
England and Wales, Tandem for Nordic instructions where EU data residency and MDR Class IIa
matter. Nothing above the adapter knows which scribe recorded the room. This keeps the
Nordic market reachable and stops either vendor becoming a single point of failure.

**The mandate questions are the spine.** The report is not organised by clinical convention
but by the solicitor's numbered questions, and a question with no coverage is a visible gap
— on the live examination screen, while the claimant is still in the room.

---

## Deliberately out of scope for the POC

Booking and diary, fee notes and aged debt, chambers letterhead and house styles, joint
statements under CPR 35.12, conference with counsel, and anything to do with quantum. None
of them change the answer to R1.

Three things are out of scope but should not be forgotten, because a working expert will
raise all of them:

- **Records arriving after the draft is written.** The common case, not the exception. Needs
  a re-run of the cross-check and a diff against what was served.
- **The claimant who does not attend.** Twenty to thirty per cent in volume PI work.
- **Third parties in the room** — interpreter, spouse, chaperone. The report must record who
  was present, and three-voice diarisation is the hardest technical claim in the product.

## What three review passes changed

The prototype was reviewed against how medico-legal reporting actually works, against the
ten-minute demo clock, and against what a sceptical expert would distrust. The material
changes:

- **The software was writing sentences the expert never said.** The inserted causation
  wording used to end "…and I raised the discrepancy with Ms Okonkwo at the examination".
  Nothing in the transcript showed he had. That is a false statement in a document verified
  by a statement of truth. It is now a decision the expert must make before the section can
  be approved.
- **An orthopaedic surgeon was being given a psychiatric diagnosis to sign.** "Situational
  travel anxiety" is outside his expertise and pre-empted the very question the instruction
  asked. Replaced with a recommendation for a psychiatric opinion.
- **Bulk approval, and an audit row showing eight sections approved in one second.** Both
  gone. The audit trail now records dwell time and edits.
- **A 30-day auto-delete of the recording** while the claim was live — destruction of
  potentially disclosable material. Replaced with legal hold.
- **Legal accuracy.** PD 35 3.2(3) corrected to 3.2(4); the MedCo fixed fee corrected from
  £180 to £420 for a consultant orthopaedic surgeon; MedCo removed as an export destination;
  Lie-kriteriene split off the yrkesskade template, since they are the whiplash causation
  framework and not a general one; "single joint expert instructed by the claimant
  solicitor" corrected to a claimant appointment under the Pre-Action Protocol; the "v"
  caption dropped, since proceedings have not been issued.
- **The ledger now shows review going *up*, 25 minutes to 55.** An expert hearing "we will
  make you write faster" hears "cut corners on something I sign". Four hours ten to one
  hour nineteen is still the argument, and it is a more honest one. "3 → 8 reports per
  clinic day" was deleted outright — that is the profile of a report factory.
- **The tool can now be told it is wrong**, via a dismissal with a recorded reason, and the
  measurements it heard must be confirmed before anything is drafted. A misheard "fifty" for
  "fifteen" in a signed report is a negligence event, not a transcription error.
- **One bundle file now fails to index properly** — 27 handwritten pages illegible. Showing
  the failure is what makes the rest credible.

---

## Ten-minute demo

The walkthrough button follows this order. Intake and "How it works" are reachable from the
nav but are off the path — they are where a demo goes to die.

| # | Screen | Beat |
|---|---|---|
| 1 | Cases (25s) | "One practice, fourteen live instructions, three due this week. Nothing on this screen is AI." |
| 2 | Examination (90s) | "Forty-two minutes in she says she has never had back trouble. Page 412 of the GP records says June 2021. He finds that out *now*, while she is still in the room." Say out loud that the conflict is staged in this prototype. |
| 3 | Report draft, §9 (3m) | **The moment.** "Every factual sentence resolves to a page or a timecode." *Click the unsourced span.* "This one resolves to nothing, because it is his opinion — and we will not write it for him." Then insert the wording and show that Mandat still refuses to say he raised it. |
| 4 | Compliance (2m) | "Export is blocked until he approves every section. The declaration is locked — he signs it, we never do. And this audit trail is his: it is what he takes into cross-examination." |
| 5 | Overview, ledger only (60s) | "Here is what that does to a clinic day. Note the one line that goes *up*." |
| 6 | Questions (3m) | R1, R2 and R4 asked out loud. R3 asked as a question about their own procurement. |

The aha has to land by minute three. On the original order it landed at minute seven, by
which time half the room has decided.

## Questions to bring back from the client

1. Talk me through your last report. Where did the hours actually go?
2. When did you last find a contradiction in the records, and how did you find it?
3. Would you record an examination? Has a claimant ever refused?
4. What would have to be true for you to sign a report you did not dictate?
5. Who pays for your dictation service today?
6. What happens when the records arrive a week before the deadline?

---

## Status

Static prototype. Nothing is connected — no audio is captured, no call is made to Heidi or
Tandem, and the contradiction shown is authored rather than found. The Heidi endpoint names
on the "How it works" screen are drawn from Heidi's published developer documentation and
must be re-verified against it before any build. The case, claimant, expert and solicitors
are invented.
