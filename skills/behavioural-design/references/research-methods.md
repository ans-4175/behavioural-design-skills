# Research methods

Behavioural design is only as good as the evidence under it. This file covers how to get evidence about people, how to cut a market by behaviour, and how not to fool yourself with a test.

## Switch interview (after Moesta and Spiek)

Goal: reconstruct the timeline of one real decision and hear the four forces in the buyer's own words.

**Recruit.** Recent buyers (last 90 days, memory still warm) and a few who considered and did not buy. One decision per interview. Thirty to sixty minutes.

**Script skeleton.**
1. "Walk me back to the first moment you thought about changing something. What was happening that day?" (push)
2. "What did you try before looking for a new product? What was annoying about the old way?" (push, habit)
3. "Tell me about the moment you decided to actually look. What changed?" (the trigger event)
4. "What did you picture when you imagined it working?" (pull)
5. "What nearly stopped you? What were you worried would go wrong?" (anxiety)
6. "Who else was involved? What did they say?" (norms, messenger)
7. "What did you have to give up or move?" (habit, switching cost)
8. "What was the first thing you did after paying?" (activation, first experience)

**Rules.** Ask for moments and events, never "why" (the answer is a rationalisation). When a word is vague ("it was easier"), ask for the last concrete time it happened. Do not explain your product. Let silence work.

**Output.** A force profile per interview: strength of push, the pull as pictured, the anxieties named, the depth of habit, plus awareness level and adopter group. Aggregate across 5–8 interviews into the segment's force profile. This feeds `patterns-marketing.md` (GTM, pitches, demand) and `patterns-product.md` (activation, habit).

## Biases that ruin research

| Bias | How it shows up | Counter |
|---|---|---|
| Social desirability | The polite answer, the "yes I'd use that" | Ask about past behaviour, not intention |
| Hindsight | "I knew from the start it was right" | Rebuild the timeline; ask for doubts at each step |
| Curse of knowledge (interviewer) | You explain, they agree | Neutral prompts; a colleague plays user |
| Confirmation | You hear the four forces you expected | Write the expected profile first; look for disconfirming forces |
| Availability | The last customer looms largest | Spread interviews across segments and churn |
| Survivorship | Only customers, never the churned | Recruit non-buyers and churned users |
| False consensus | "Everyone wants this" | Ask for base rates in the data |
| Experimenter expectancy | Doyen 2012: the effect appeared only in experimenters who expected it | Blind the hypothesis where possible; record and transcribe |

## Self-report versus behavioural data

Roughly 43% of daily behaviour is habitual in a stable context (Wood, Quinn and Kashy 2002), and people cannot report the cue that triggered them. Rule of thumb:

- **Habit, frequency, path, drop-off, return**: behavioural data (analytics events, session recordings, support tickets).
- **Push, anxiety, imagined pull, who else was involved**: interviews.
- **Intentions and satisfaction**: surveys, treated as weak signals, never as proof of behaviour.

## Behavioural segmentation

Cut by what predicts behaviour. Seven dimensions (see `patterns-marketing.md`):

1. Trigger moment (the event that starts the search)
2. Force profile (push vs habit strength; what the anxiety is about)
3. Awareness level (Schwartz: unaware → problem → solution → product → most aware)
4. Adopter group (Rogers: innovator → laggard), which sets the proof needed
5. Frequency and context of use (daily/desk vs weekly/field decides habit design)
6. Job type (functional, emotional, social)
7. Dominant core drive (Octalysis)

Worked example: a field-sales tool. Segment A: push = lost orders on Friday; anxiety = "will the crew actually use it"; habit = WhatsApp groups; adopter = early majority (needs a reference from a similar distributor). Segment B: push = a new regional manager; anxiety = data migration; habit = spreadsheets; adopter = innovator (wants access and a say). Same product, different messenger, proof, after-state and switch path.

## Tests and their power

- **Cheapest adequate test first.** Five switch interviews beat a survey; a five-user walk-through beats a low-traffic A/B; a holdout beats before/after.
- **A/B needs events, not visitors.** To detect a relative lift of 10% on a 5% baseline at standard power you need tens of thousands of visitors per arm; most B2B pages never get there. With low traffic: improve obvious problems, document, use interviews and a holdout, and avoid declaring winners from noise.
- **Define the behaviour as the outcome.** "Sent the first invoice", not "clicked". Beware proxies that can rise while the behaviour falls (sign-ups up, activation down).
- **Measure persistence.** Return at 4 and 8 weeks; voluntary (non-notified) use; completion after a missed day. Architectural levers hold; campaign levers fade.
- **Pre-register the comparison.** Decide the primary outcome and the stopping rule before the test; decide what would count as harm (unsuitable selections, cancellations, support tickets).

## Reading a study (short form)

Full detail in `evidence.md`. Check: sample size (dozens = hypothesis, not fact), direct or conceptual replication, pre-registration, whether the sample is WEIRD, whether the effect is a lab nudge or a field behaviour, and whether it appears in the replication tables. A single dramatic finding is a hypothesis, not a fact.
