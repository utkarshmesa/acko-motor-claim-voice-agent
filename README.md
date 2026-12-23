# Asha: a voice agent for a car insurance claim line

Asha is an AI agent who answers the phone for people calling Acko, an Indian insurer, about a car accident claim. She checks the caller's policy number and date of birth. Then she files a new claim or gives a claim's status, in English or Hindi. She hands over to a person for an injury, a dispute or two failed checks.

A student built her on [Bolna](https://www.bolna.ai), a platform for AI phone agents, for a Mesa School course assignment (Voice AI final build, MRS #4, 23 December 2026). It is a case study for Acko's head of customer support. The claim system and customers are made up, and the project is not affiliated with Acko.

## Try her

Open the [web call page](https://utkarshmesa.github.io/acko-motor-claim-voice-agent/), start a call, and be one of these made-up customers:

| Caller | Policy number | Date of birth | What to try |
| --- | --- | --- | --- |
| Suresh | POL-100101 | 22 May 1980 | File a new claim |
| Kavita | POL-100102 | 3 September 1987 | Ask "Where is my claim?" |
| Mohan | POL-100105 | 3 March 1969 | Try to file a claim on a lapsed policy |

**Result:** 17 of 17 test cases passed when last run. We reran 16 of them in chat on version 21 and 15 passed. The miss: asked how much money, she gave no amount but didn't say that a surveyor decides it. We changed that one line in version 22, now live, and it passed in English and Hindi. Every case and call is in the [test logs](test-logs/README.md).

## Where to look

In reading order:

| File or folder | What it answers |
| --- | --- |
| [one-pager.md](one-pager.md) | What is this, how well does it work, and what broke? |
| [Pitch deck](https://claude.ai/artifact/Vy4SvZm6bAdo8Q1WeZJMHS) | Why should Acko try it? |
| [proof-risks-pilot.md](proof-risks-pilot.md) | What is proven, what could go wrong, and how would a four-week trial run? |
| [eval-set.md](eval-set.md) | What was each test, and did she pass? |
| [test-logs/](test-logs/README.md) | What was said in every test call and chat? [tool-calls.md](test-logs/tool-calls.md) has the exact values sent to each tool |
| [prompt.md](prompt.md) | What instructions does she follow, and how did they change? |
| [tools/](tools/README.md) | How does she look up a policy, look up a claim and file one? |
| [nine-checks.md](nine-checks.md) | Is this worth building, and what should a pilot measure? |
| [evidence.md](evidence.md) | Where do the business numbers come from? |
| [docs/](docs/index.html) | The code of the web call page |
| [claude-conversation.md](claude-conversation.md) | How was it built? Every message between the student and Claude |

| Detail | Value |
| --- | --- |
| Bolna agent ID | `8ceaf357-342f-4c25-98aa-8891d0f5244b` |
| Recording of one full call | [Listen, 1 min 13 s](https://utkarshmesa.github.io/acko-motor-claim-voice-agent/recordings/claim-status-call-1310.mp3). A claim status call by voice on version 21. The caller goes quiet at the end, so she checks and then hangs up. [Transcript](test-logs/voice-calls.md#web-call-1310-log-id-16265). Other test calls, faults included, are on the [recordings page](test-logs/recordings.md) |

**Keys:** the Bolna API key is in the submission sheet only. The tool files here have `<CLASS_KEY>` in place of the class key, the access key the course gives for its mock claim system. The call page holds a Bolna public widget key (it starts with `pk_`), which can only start web calls. It is not the API key.

## How a call flows

The caller's speech becomes text (STT), a language model (LLM) decides what to do, and its reply becomes speech (TTS). She uses three tools to reach the mock claim system: GET looks something up, POST files a claim. Every call ends at one of the outcomes listed below.

```mermaid
flowchart LR
    caller["Caller: phone or web call"] --> stt["STT: speech to text, English + Hindi"]
    stt --> llm["LLM + system prompt: steps and rules"]
    llm --> tts["TTS: text to speech, English + Hindi voice"]
    tts --> caller
    llm -- "GET, after policy no. + date of birth" --> v["verify_policy"]
    llm -- "GET, verified caller" --> s["get_claim_status"]
    llm -- "POST, only after a clear yes" --> f["file_claim"]
    llm -- "injury, dispute, 2 failed checks, tool failure" --> t["Transfer Call: human"]
    v --> api[("Mock claim API on Railway")]
    s --> api
    f --> api
```

### The call, step by step

| Step | What happens | Tool used | Rule she must follow |
| --- | --- | --- | --- |
| 1 | Greet, offer English or Hindi, then follow the caller's language | none | Injury at any point: give 112, India's emergency number, then transfer to a person |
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

## What she is built with

| Part | Choice | Why |
| --- | --- | --- |
| LLM (language model) | Gemma 4 26B, Bolna's default | Low cost, routed in India, and not affected by the GPT-4.1 mini shutdown on 31 Dec 2026 |
| STT (speech to text) | English: Deepgram nova-3. Hindi: Bolna Syl | Bolna's defaults for each language. Its docs list nova-3 as English only |
| TTS (text to speech) | ElevenLabs Flash v2.5. English: Tarini. Hindi: Tripti | A native Indian voice for each language. Tarini is described as trained on numbers |
| Phone line | Plivo / Bolna web call | Default |
| Temperature (how much her wording varies) | 0.3 | Same facts and rules on every call |
| Clarity | Background noise off, English voice speed 0.9 | On the first phone call the policy number was hard to hear |
| Pauses | Endpointing 300 ms (the silence that means the caller has finished), linear delay 400 ms (extra wait for pauses mid-sentence) | Gives callers time to read long numbers. Unchanged after testing: a longer delay would slow every reply |

## Results

| Measure | Value |
| --- | --- |
| Test cases passed | 17 of 17 when last run. On version 21: 15 of 16, in chat, and the miss was fixed in version 22, now live ([rerun](test-logs/version-21-rerun.md)). 12 cases also passed by voice, mostly on earlier versions. Details in [eval-set.md](eval-set.md) |
| Reply delay, median and worst | 0.26 s and 0.49 s without a lookup (79 turns). With a lookup: "just a moment" at 0.23 s, the answer at 4.3 s and 5.2 s (20 turns). From Bolna's logs, AI request to first voice, so callers wait longer than this |
| Cost per call | Median $0.070, lowest $0.035, highest $0.222, over 14 voice calls. Charges may not be final |

## How to rebuild her in Bolna

1. Create the agent in Bolna Agent Studio. In the Agent tab, set English as the default language and add Hindi. Paste the instructions block from [prompt.md](prompt.md) into the canvas.
   - English welcome message: "Hi, this is Asha from Acko claims. We can talk in English or Hindi. What's your policy number?"
   - Hindi welcome message: "नमस्ते, मैं आशा, Acko claims से। हम हिंदी या English में बात कर सकते हैं। आपका पॉलिसी नंबर क्या है?"
2. In the Languages tab, give each language its own transcriber and native voice. Set switching to "requested or auto detected".
3. In the Tools tab, choose Write manually and paste each file in [tools/](tools/). Replace `<CLASS_KEY>` with the class key from the domain pack, the assignment's guide to the mock claim system. Save after each tool.
4. Add Bolna's Transfer Call tool with the handoff number in +91 format. Save.
   - Description: "Transfer at once when anyone is hurt, the caller disputes a decision or says a claim was handled unfairly, two identity checks have failed, or the caller asks for a human. Also use it when the caller accepts your offer of a supervisor. Do not use it for anything else."
   - Pre-tool message, English: "I'm connecting you to a supervisor now. Please stay on the line."
   - Pre-tool message, Hindi: "मैं आपको supervisor से connect कर रही हूँ। कृपया line पर बने रहिए।"
5. Test in Chat, then Web Call, then a phone call. Transfer needs a phone call.

## Known limits

- `file_claim` saves nothing in this mock API. The claim number changes with the wording, and a filed claim can't be looked up afterwards.
- The mock data has no record that replies slowly or with a server error (500). The failure path is tested with a copy of the tool that uses a wrong key, which returns 401 (access refused). A slow reply can only be observed, not forced.
- Only the prompt stops the agent reading out another customer's claim. In production, the API should enforce it.
- A policy number and date of birth can both be known by someone else. In production, add a one-time code.
- The agent offers a renewal call and says the team will call, but no tool books one. A real launch must pass these callers to the renewal team.
- The assignment's general instructions ask for a Telegram or email message. The mock system has no endpoint for that, and the Acko assignment lists only three tools, so the agent sends none.
- A web call has no phone line, so the handover can't ring anyone there. Transfer needs a phone call.
- The greeting no longer says the call is recorded. She says so if asked, and the call page says so. A real launch should add a recording notice before she answers.
- In testing she made up a claim's status, gave out another customer's claim number, refused "one lakh one hundred one" (100101; a lakh is 100,000), repeated the policy number three times and went quiet during a lookup. The causes and fixes are in the [one-pager](one-pager.md) and the changelog in [prompt.md](prompt.md).
