# Priya: a voice agent that rebooks cancelled flights

Priya calls a passenger whose IndiGo flight is cancelled. She checks who they are, explains the cancellation, offers up to three new flights, then rebooks one or refunds the ticket. She speaks English, Hindi and Hinglish.

Student case study for Mesa School, 23 December 2026. Mock API and mock data. Not affiliated with or endorsed by IndiGo.

## Try it

1. Open https://patilprithvi2098.github.io/voice-call/ and tap the orb.
2. Say PNR **S B 7 K 2 P**, last name **Sharma**.
3. Pick a flight and say yes, or ask for a human to hear the callback promise.

## How a call goes

1. **Verify.** PNR and last name must both match before she shares anything.
2. **Explain and offer.** She reads only flights with free seats.
3. **Confirm.** She repeats the choice and waits for a clear yes. "Maybe" is not a yes.
4. **Act once.** She rebooks or refunds, never both.
5. **Close.** She reads the result back and says goodbye.

She hands over to a human if the passenger insists or two checks fail, and says a colleague will call back within 10 minutes.

## What is here

| Path | What it is |
|---|---|
| `agent/prompt.md` | The main instructions |
| `agent/lang/` | Extra rules for English and Hindi |
| `agent/tools/` | The five tools: look up a booking, find flights, rebook, refund, transfer |
| `test-log.md` | Every test, including the ones that failed first |

Keys and the transfer number are not in this repo. The tool files hold placeholders, `${SANDBOX_KEY}` and `${TRANSFER_NUMBER}`.

## Built with

Bolna, Deepgram nova-3 (speech to text), OpenAI gpt-4.1-mini, ElevenLabs (English voice) and Sarvam bulbul:v3 (Hindi voice).

## Results and known limits

- 17 of 18 tests pass and one passes in part. Tests marked "text chat" were typed, not spoken.
- Reply delay: median 2.5 s, worst 4.0 s (15 turns, 5 calls), measured before the last prompt changes.
- A transfer has not been proven on a real phone call.
- The 10-minute callback is only spoken. Nothing books it yet; a real launch needs a callback queue.
- Seat numbers for each flight are mock data written in the prompt.
