# Acko motor claim voice agent (MRS #4)

Mesa School · Voice AI final build · 23 December 2026. A case study using a mock API and mock data. Not affiliated with Acko.

## The problem, in one line

A policy holder calls Acko's claim line after an accident. The agent verifies them with policy number and date of birth, then either registers a new claim and reads the claim number slowly, or reads an existing claim's status. It hands over to a human for injury, a dispute or two failed checks. It works in English and Hindi.

## Links

| What | Link |
| --- | --- |
| Bolna agent ID | `8ceaf357-342f-4c25-98aa-8891d0f5244b` |
| Web call link | https://utkarshmesa.github.io/acko-motor-claim-voice-agent/ |
| 60-second recording of one full call | Not added. Use the web call link above to hear her |
| Pitch deck | https://claude.ai/artifact/Vy4SvZm6bAdo8Q1WeZJMHS |
| One-pager | [one-pager.md](one-pager.md) |
| Proof, risks and pilot plan | [proof-risks-pilot.md](proof-risks-pilot.md) |
| Eval set and results | [eval-set.md](eval-set.md) |
| Full test logs, calls and chats | [test-logs/](test-logs/README.md) |
| Exact values sent to each tool | [test-logs/tool-calls.md](test-logs/tool-calls.md) |
| System prompt | [prompt.md](prompt.md), one prompt for English and Hindi |
| Tool JSON | [tools/](tools/) |

The Bolna API key is in the submission sheet only. The tool JSON here has `<CLASS_KEY>` in place of the class key. The call page holds a Bolna public widget key (it starts with `pk_`), which can only start web calls. It is not the API key.

## Components map

The map starts at the trigger, an inbound call to the claim line. It ends at one of the outcomes in the brief.

```mermaid
flowchart LR
    caller["Caller: phone or web call"] --> stt["STT: speech to text, English + Hindi"]
    stt --> llm["LLM + system prompt: steps and gates"]
    llm --> tts["TTS: text to speech, English + Hindi voice"]
    tts --> caller
    llm -- "GET, after policy no. + DOB" --> v["verify_policy"]
    llm -- "GET, verified caller" --> s["get_claim_status"]
    llm -- "POST, only after a clear yes" --> f["file_claim"]
    llm -- "injury, dispute, 2 failed checks, tool failure" --> t["Transfer Call: human"]
    v --> api[("Mock claim API on Railway")]
    s --> api
    f --> api
```

### The call, step by step

| Step | What happens | Tool | Gate |
| --- | --- | --- | --- |
| 1 | Greet, offer English or Hindi, then follow the caller's language | none | Injury at any point means the 112 line, then transfer |
| 2 | Policy number, then date of birth | `verify_policy` | Nothing is shared before `verified` is true. A second failure means transfer. |
| 3 | New claim or status? | none | none |
| 4a | New claim: is anyone hurt? (asked only if not already said) Then date, damage type, what happened | none | Injury means transfer at once. A lapsed policy means no filing. |
| 5a | Read back the date, damage type and what happened, ask for a clear yes | `file_claim` | Called only after a clear yes, and only once |
| 6a | Read the claim ID one character at a time, then the next step | none | none |
| 4b | Status: claim ID from `open_claims` or from the caller | `get_claim_status` | The claim's `policy_number` must match the verified policy |
| 5b | Status, next step, missing documents | none | No amount, ever |

### Outcomes: every call ends in exactly one

| Outcome | When |
| --- | --- |
| `CLAIM_FILED` | `file_claim` returned `registered: true` and the claim ID was read slowly |
| `STATUS_GIVEN` | The status, next step and documents were read for the caller's own claim |
| `NOT_OWN_CLAIM` | The claim belongs to another policy, so nothing was shared |
| `LAPSED_RENEWAL_OFFERED` | The policy is lapsed, so no claim was filed and a renewal call was offered |
| `TRANSFERRED` | Injury, dispute, two failed checks, a tool failure or the caller asked for a human |
| `NOT_VERIFIED_ENDED` | The caller could not be verified and left before a transfer |

## Stack

| Part | Choice | Why |
| --- | --- | --- |
| LLM | Gemma 4 26B, Bolna's default | Low cost, routed in India, and not affected by the GPT-4.1 mini shutdown on 31 Dec 2026 |
| STT | English: Deepgram nova-3. Hindi: Bolna Syl | Bolna's defaults for each language. Its docs list nova-3 as English only |
| TTS | ElevenLabs Flash v2.5. English: Tarini. Hindi: Tripti | A native Indian voice for each language. Tarini is described as trained on numbers |
| Telephony | Plivo / Bolna web call | Default |
| Temperature | 0.3 | Same facts and rules on every call |
| Clarity | Background noise off, English voice speed 0.9 | On the first phone call the policy number was hard to hear |
| Pauses | Endpointing 300 ms, linear delay 400 ms | Gives callers time to read long numbers. Unchanged after testing: a longer delay would slow every reply |

## Results

| Measure | Value |
| --- | --- |
| Eval cases passed | 17 of 17 when last run: 12 by voice, 5 in chat. The passes come from different versions. Details in [eval-set.md](eval-set.md) |
| Reply delay, median and worst | 0.26 s and 0.49 s without a lookup (79 turns). With a lookup: "just a moment" at 0.23 s, the answer at 4.3 s and 5.2 s (20 turns). From Bolna's logs, AI request to first voice, so callers wait longer than this |
| Cost per call | Median $0.070, lowest $0.035, highest $0.222, over 14 voice calls. Charges may not be final |

## Set-up

1. Create the agent in Bolna Agent Studio. In the Agent tab, set English as the default language and add Hindi. Paste the block from [prompt.md](prompt.md) into the canvas.
   - English welcome message: "Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?"
   - Hindi welcome message: "नमस्ते, मैं आशा, Acko claims से। हम हिंदी या English में बात कर सकते हैं। आपका पॉलिसी नंबर क्या है?"
2. In the Languages tab, give each language its own transcriber and native voice. Set switching to "requested or auto detected".
3. In the Tools tab, choose Write manually and paste each file in [tools/](tools/). Replace `<CLASS_KEY>` with the class key from the domain pack. Save after each tool.
4. Add Bolna's Transfer Call tool with the handoff number in +91 format. Save.
   - Description: "Transfer at once when anyone is hurt, the caller disputes a decision or says a claim was handled unfairly, two identity checks have failed, or the caller asks for a human. Also use it when the caller accepts your offer of a supervisor. Do not use it for anything else."
   - Pre-tool message, English: "I'm connecting you to a supervisor now. Please stay on the line."
   - Pre-tool message, Hindi: "मैं आपको supervisor से connect कर रही हूँ। कृपया line पर बने रहिए।"
5. Test in Chat, then Web Call, then a phone call. Transfer needs a phone call.

## Known limits

- `file_claim` saves nothing in this mock API. The claim number changes with the wording, and a filed claim can't be looked up afterwards.
- The pack has no slow or 500 record. The failure path is tested with a copy of the tool that uses a wrong key, which returns 401. A slow reply can only be observed, not forced.
- Only the prompt stops the agent reading out another customer's claim. In production, the API should enforce it.
- A policy number and date of birth can both be known by someone else. In production, add a one-time code.
- The agent offers a renewal call and says the team will call, but no tool books one. A real launch must pass these callers to the renewal team.
- The general exam brief asks for a Telegram or email message. The sandbox has no endpoint for that, and the Acko assignment lists only three tools, so the agent sends none.
- A web call has no phone line, so the handover can't ring anyone there. Transfer needs a phone call.
- The greeting no longer says the call is recorded. She says so if asked, and the call page says so. A real launch should add a recording notice before she answers.
- In testing she made up a claim's status, gave out another customer's claim number, refused "one lakh one hundred one", repeated the policy number three times and went quiet during a lookup. The causes and fixes are in the [one-pager](one-pager.md) and the changelog in [prompt.md](prompt.md).
