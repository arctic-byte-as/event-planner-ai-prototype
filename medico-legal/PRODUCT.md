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
Independent experts buy tools with their own money. Agencies buy throughput and control the
instruction flow, which makes them both the better customer and the harder sale.
*Ask the client:* who chose your current dictation service, and who pays for it?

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

**Red flags block, amber flags warn.** A contradiction between the claimant's account and
the records stops a section being approved. A missing range of opinion is advisory: the
expert can override, and the override is recorded. Software should not overrule an expert
on a matter of judgement, but it should refuse to let a known conflict through silently.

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

Booking and diary, fee notes and invoicing, MedCo portal mechanics, chambers letterhead
and house styles, multi-expert cases, joint statements under CPR 35.12, conference with
counsel, and anything to do with quantum. None of them change the answer to R1.

---

## Ten-minute demo

| Screen | Beat |
|---|---|
| Overview | "Four hours a report. Only twenty-five minutes of it is your judgement." |
| Examination | "This is the room. Notice the checklist ticking off the solicitor's questions while she is still in front of you — and question 6 that you have not asked yet." |
| Report draft — §9 | **The moment.** "She told you she had never had back trouble. Page 412 says otherwise. We caught it before you signed." |
| Report draft — approvals | "Nothing is finished until you approve it. The red flag will not let you past." |
| Compliance | "PD 35 3.2, checked against the draft rather than a checklist you tick. And an appendix that tells the court exactly how the report was made." |
| How it works | Only if they ask. |

Cut the case list and the intake wizard unless the client is an agency — for a working
expert they are throat-clearing before the aha.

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
