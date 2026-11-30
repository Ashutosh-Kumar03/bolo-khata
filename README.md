# Bolo Khata (बोलो खाता)

A voice-only credit (udhaar) ledger for small shopkeepers in India. The shopkeeper speaks in Hindi, Hinglish or English, and the app records, confirms and reads back the entry. No login, no API keys, no backend. Data stays in the browser (localStorage) and the ledger starts empty.

## Run with one command

    docker compose up --build

Open http://localhost:8080 in **Chrome** and allow the microphone.

Without Docker: open `index.html` in Chrome, or serve the folder over HTTPS (for example on Vercel).

## How the ledger works

Every customer has one balance: how much they owe the shopkeeper.

- **Gave credit (+)**: goods given on credit. The customer's balance goes up.
- **Money received (−)**: the customer paid. The customer's balance goes down.

Before saving, the app shows the effect, for example `Due: ₹300 → ₹500`, and waits for a yes.

## What you can say

| Say | What happens |
| --- | --- |
| Tap **Gave credit**, then say: Ramesh do sau | Adds ₹200 to Ramesh's balance |
| Tap **Money received**, then say: Ramesh sau | Reduces Ramesh's balance by ₹100 |
| Ramesh ko 200 rupaye ka udhaar, aata chawal | Full sentence, adds ₹200 credit with items |
| Ramesh ne 100 diye / Mujhe Ramesh se 100 mile | Full sentence, records a payment |
| Ramesh ka kitna baaki hai? | Reads the balance aloud |
| Sabka hisaab batao | Reads everyone who owes money |
| Haan / Nahi | Confirms or cancels |
| Galat hai, hata do | Removes the last entry |

## How it handles problems

- Hindi, English and number words ("do sau", "two hundred", 200) become the same amount.
- Unclear direction: the app asks "Credit given or money received?" with two buttons.
- Name that sounds like an existing customer (Ramesh / Rakesh): the app asks which one.
- Missing name or amount: the app asks for it.
- Nothing recognised: asks again; after 2 failures a typing box appears.
- Nothing is saved without a confirmation.
- No microphone or no browser support: a clear message and a typing box.

## Tech

Plain HTML, CSS and JavaScript. Browser Web Speech API (speech recognition and speech synthesis, `hi-IN` / `en-IN`). Served by nginx in Docker.