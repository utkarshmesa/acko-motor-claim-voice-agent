# Build plan: 10:45 AM to 2:00 PM

**Goal:** one working Bolna agent that verifies, files a claim, gives a status and transfers. Tested, pitched and submitted.

**Simplest set-up:** one agent, Bolna's normal models, the deck's three tools plus Transfer Call. No extra tools, servers or features.

## Steps

**1. Get ready (10:45)**
- [ ] You: close Gmail, WhatsApp and Slack. Log in to Bolna in Chrome and check your credit.
- [ ] You: ask Arvind the questions below, before 11:00.
- [ ] Claude: create the public GitHub repo and push these files.

**2. Get English working (10:50)**
- [ ] Claude: create the agent, paste the English prompt and welcome message, and add the three tools.
- [ ] You: paste the class key into each tool and save.
- [ ] Claude: run cases 1, 2 and 8 in Chat.
- **Done when:** a claim is filed only after a yes, Kavita hears her status, and Suresh's claim stays private.

**3. Add Hindi and transfer (11:05)**
- [ ] Claude: add Hindi to the same prompt, with a Hindi voice and Hindi speech recognition.
- [ ] Claude: add Transfer Call. You: enter the phone number.
- [x] Claude: draft the 10-slide deck, leaving gaps for test results. Done early.

**4. Submit the deck and eval set (11:20)**
- [ ] You: submit both. This puts you in the testing queue.

**5. Test and fix (11:25)**
- [ ] Claude: run the deck's test cases in Chat, plus 18, 23 and 26 (21 is a voice test). Log every pass and fail.
- [ ] You: web calls. Case 1 on its own, recorded for the 60-second clip. Then cases 2, 13, 15 and 21.
- [ ] Check in Call History that case 13 called the transfer tool. Try it by phone only if Arvind asks for it.
- [ ] Change one thing at a time, then rerun cases 1, 2 and 8.

**6. Finish and submit (1:00)**
- [ ] Claude: add reply delay, cost per call and test results to the deck, README and one-page note.
- [ ] You: open every link in a private window.
- [ ] No agent changes after 1:15. At 1:30 you create the Bolna key with a 30-day expiry, and submit by 1:50.

## Rules

- The Bolna API key goes in the form only. Never in this chat, GitHub or a screenshot.
- Save in Bolna after every change.
- If something isn't needed for a deck rule or a test case, leave it out.

## If we run late

- Drop our own extra cases first, then polish on the deck.
- Never drop verify, read-back and yes, filing, status, privacy, Hindi, transfer or the working link.

## Ask Arvind

1. The sandbox has no notify endpoint. Is the Telegram or email action dropped for Acko?
2. Is a web call link enough, and which number should receive transfers?
3. Which tool can we use for the deck, and how do we share Claude Code history?
