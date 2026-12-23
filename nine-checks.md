# Nine Checks: is the Acko claim agent a must-have?

Nine Checks is a list of questions from the course for deciding if an AI product is worth building. Here it is applied to Asha, a voice agent for car insurance claim calls at Acko, an Indian insurer. Start at [README.md](README.md) for the overview.

**Words used here:** the *pack* is the assignment's guide to Acko and its mock claim system. *FNOL* (first notice of loss) is reporting a new claim. A *surveyor* inspects the damage and decides the amount. The *RC copy* is the car's registration certificate. *Containment* is the share of calls finished with no person.

Evidence comes only from the pack, the API tests in [eval-set.md](eval-set.md) and the class decks (course slides). **Unknown** means the pack is silent; the open questions at the end say what would settle it. The pack leaves the business numbers for us to research, so no number here is invented.

## Update after research (23 Dec)

**This is a strong pilot, not a proven must-have.** Evidence is in [evidence.md](evidence.md).

- **For:** about 467 motor claims a day, Acko's own page warns of 5-10 minutes on calls, and competitors already use voice bots.
- **Against:** Acko already takes claims in its app, lists Hindi on its helpline, and reports few complaints.
- **Changed view:** the sections below call filing the must-have. The evidence doesn't prove that, because the app already does it and a call can't collect photos. Pitch both jobs together as "a claim call answered at once", and let the pilot show which matters more.

## Three versions we could build

- **A. Full claim line, as built:** verify, then file a new claim (FNOL) or give a claim's status, with a transfer to a human, in English and Hindi.
- **B. FNOL only:** verify, file the claim, transfer.
- **C. Status only:** verify, read the status, transfer.

## The nine checks, applied to each version

| Group of checks | Check | A. Full claim line | B. FNOL only | C. Status only |
| --- | --- | --- | --- | --- |
| **Kill switch** | 01 Problem real? | **Partial.** The pack calls the claim call long and costly, with "a mistake here costs trust at the worst moment". The size of the pain is Unknown. | **Yes.** The caller has just had an accident, "often stressed, sometimes at the roadside". They need a claim number before a surveyor can be sent. | **Partial.** "Where is my claim?" calls are real, but they are a **symptom** of slow or invisible claim progress. Answering them doesn't speed any claim up. |
| | 02 Workflow repeated? | **Yes.** Every claim starts with a call or contact. The shape is fixed: verify, collect the details, read back, file. | **Yes.** Same fixed shape on every claim. | **Yes.** Same shape: verify, give the ID, read the status. |
| | 03 Input available? | **Yes for the build** (the mock API has policy, claim and FNOL endpoints). **Partial in production:** it needs live access to the policy and claims systems. | Same as A | Same as A |
| **Sizing** | 04 Output valuable? | **Yes.** A filed claim triggers action: "A surveyor will call within 24 hours." A status tells the caller what is missing, such as "RC copy". | **Yes.** The claim number starts the surveyor process. Someone acts on it within 24 hours. | **Partial.** The caller learns what to send, but no decision inside Acko changes. |
| | 05 Impact measurable? | **Partial.** Outcome metrics exist (claims registered correctly on the first call, claims needing a call back to fix details), but the **baseline is Unknown**. | **Partial.** Same as A | **Partial.** Repeat status calls can be counted, but the baseline is Unknown. |
| | 08 ROI worth it? | **Unknown.** Bolna lists $0.04 to $0.06 a minute. Human cost per call and call volume are Unknown (the pack leaves them for research). | **Unknown.** Same as A | **Unknown.** Probably small: a status read is short and could be a text message. |
| **Boundary** | 06 Failure risk OK? | **Partial.** A wrong date or damage type can be fixed when the surveyor calls. **Not recoverable:** reading another person's claim (a privacy breach), or promising an amount, which could become binding as in the Air Canada case. | **Partial.** Wrong facts are recoverable at the surveyor stage. Promising an amount is the risk. | **Partial.** Leaking another person's claim is the main risk, and the API returns any claim to anyone. |
| | 07 Judgment protected? | **Yes.** The agent only collects facts and reads statuses. The surveyor decides the amount, and disputes go to a human. Watch for automation bias: the surveyor may trust the AI's description without checking. | **Yes.** Same as A | **Yes.** Reads only |
| | 09 Owner clear? | **Partial.** The pack names the buyer as the head of customer support. Unknown: who answers transfers after hours, and who acts on "our renewal team will call you". | **Partial.** Same as A | **Partial.** Same as A |

## Verdicts

| Candidate | Verdict |
| --- | --- |
| **A. Full claim line** | **Build, with a human at five points:** injury, dispute, two failed checks, a lapsed policy that wants renewal, and the surveyor before any money moves. This is the scope the exam grades. |
| **B. FNOL only** | **Build. Strongest case on first principles, but not proven by evidence.** It is the step where speed, language and correct facts matter most, and where a human acts on the output within 24 hours. |
| **C. Status only** | **Build smaller (good to have).** It answers a symptom. The simplest fix is a proactive SMS or app update whenever a claim's status changes, with no LLM needed. Keep it inside A only because the API already supports it and the build costs little. |

## Recommendation

Build A, because the exam grades it, but **pitch it as B plus a status add-on**. The must-have claim is: an accident victim gets a valid claim number on the first call, at any hour, in Hindi or English, and the surveyor gets complete facts. Status lookup is a convenience. Say plainly that proactive updates would cut those calls more cheaply. Three rules carry the risk: verify first, the ownership check and never promise an amount. All three are tested as Critical cases. In production, the ownership check should move from the prompt into the API.

## Five decisions before building (for A, led by FNOL)

1. **Outcome:** *"After this system runs, a policy holder who calls after an accident will get a valid claim number on that first call, at any hour, in English or Hindi, without waiting for a human. The surveyor will receive complete FNOL facts, so no claim needs a call back to fix its date or damage type."*
2. **Baseline:** Unknown, and it must be researched for slide 2 of the pitch deck: claim calls a month, the FNOL share of those calls, average wait and handle time, after-hours cover, abandoned calls, cost of one human call, and the share of claims re-contacted to fix FNOL details. Each number goes on the slide with its source or marked "estimate".
3. **Workflow change:**
   - Surveyors treat the AI's FNOL as a draft and confirm the facts on their first call. This avoids the McDonald's trap of errors going straight through.
   - Transfers reach a human who knows the reason, so the caller doesn't repeat themselves.
   - Renewal requests go to the renewal team and disputes to the grievance desk.
   - Human agents move to injury, dispute and complex calls.
4. **Measurement plan, in the world rather than in logs:**
   - **Primary:** the share of accident calls that end with a registered claim, no human, and no surveyor correction to the date or damage type. Instrument: claims system records plus a correction field for surveyors.
   - **Secondary:** customer satisfaction against the human baseline (post-call survey), and repeat "where is my claim" calls within 7 days.
   - **Guardrails:** zero disclosures of another customer's claim and zero amount promises, checked on a weekly transcript sample.
5. **Kill criterion, for the 4-week pilot the pack asks for.** Stop and redesign if any of these happen:
   - any disclosure of another customer's claim
   - any amount or approval promise found in the audited sample
   - the surveyor correction rate is worse than the human baseline
   - containment falls below the target set before the pilot. The class sample rule was containment of 60% or more, with satisfaction no lower than today. Published figures for claim reporting by voice agents vary widely, from 45-55% to 68% (both vendor claims), so 60% is ambitious. For the pilot we chose 50%: it is above our 35% break-even estimate and inside the vendor range.

## System type

Use an **AI agent, held inside a fixed workflow**. The LLM handles speech, the switch to Hindi and turning words like "just a dent" into a damage type. The steps are fixed gates. Rules that can be deterministic should live in code, not the prompt. The API already enforces two: lapsed policies return 409 and bad fields return 422 (both are refusals). Ownership is the gap: today only the prompt stops one mock customer, Kavita, from hearing another's, Suresh's, claim.

## Known ways AI products fail

The names in brackets are examples of past AI failures.

| Trap | Where it could bite here | Guard |
| --- | --- | --- |
| Activity metrics (Klarna) | Reporting "calls handled" or "% automated" | Measure claims registered correctly on the first call |
| Errors go straight through (McDonald's) | A wrong date or damage type reaches the surveyor | Read back the date, damage type and what happened, with a clear yes, and the surveyor confirms |
| Behavioural spec becomes binding (Air Canada) | "How much will I get?" | Never-rule, test cases 12 and 20 (both ask for an amount), and the surveyor decides |
| Nobody tests the outcome (the ATS filter) | The agent passes chat tests but files wrong facts | A 37-case eval set, and surveyor corrections audited in the pilot |
| Solving a symptom | Status calls | Pitch status as an add-on, with proactive updates as the real fix |

## Open questions

1. How many claim calls a month, and how are they split between new claims and status? This decides whether status is worth building.
2. What share of claims are already filed in the app or on the web, and who still calls (language, age, at the roadside)? This decides how much of a must-have the voice line is. (Assumption: callers are the ones the app doesn't serve.)
3. What does one human call cost, and what are the wait times and after-hours cover today?
4. **Who answers an injury transfer at 2 AM?** If nobody does, the caller is stranded. Version 2 of the prompt gives the 112 line before every injury transfer.
5. Who owns the renewal callback the agent offers?
