# Ethics

Ethics is a gate in every mode, not an appendix. Three reasons: regulators are catching up, manipulation destroys long-term retention (Black Hat burns users; Zynga's short-term metrics were excellent until the collapse), and language models can produce dark patterns at scale without being asked.

## Three tests

**1. Libertarian paternalism (Thaler and Sunstein).** A nudge is legitimate when it (a) moves people toward a choice they would judge better for themselves, by their own standard, and (b) is cheap and easy to avoid. A default that serves the provider (pre-checked consent, hidden opt-out) fails (a).

**2. The Manipulation Matrix (Eyal).** Two questions: would I use it myself? does it materially improve the user's life?
- Yes / yes: facilitator.
- Yes / no: peddler.
- No / yes: entertainer.
- No / no: manipulator.

**3. User control (Chou).** White Hat drives (meaning, accomplishment, empowerment) make people feel powerful; Black Hat drives (scarcity, unpredictability, loss avoidance) make them feel pressured. A Black Hat mechanic can ship when the user exits cleanly the moment they want out; one that traps is a slot machine. The publicity test: would you be comfortable if the mechanic were described on a front page?

## Dark pattern taxonomy (Mathur et al. 2019, CSCW)

Found on 11.1% of ~11,000 shopping sites crawled. Seven categories; use as an audit checklist.

| Category | What it looks like | Principle it abuses |
|---|---|---|
| Social proof | Fake counts, fabricated testimonials, "X people viewing" that never varies | Social proof (robust) |
| Misdirection | Visual weight steering away from the cheaper or privacy-preserving option | Salience |
| Scarcity | "Only 1 left" that never sells out | Scarcity (contextual) |
| Urgency | Countdowns that reset, "sale ends tonight" every night | Scarcity, hyperbolic discounting |
| Obstruction | Extra steps to cancel, confirmations to decline | Friction as sludge |
| Forced action | Sign up to see the price; accept marketing to proceed | Default, reciprocity |
| Trick questions | Double negatives, "tick to NOT receive", opt-out phrasing | Default, fluency |

**Sludge** (Mills 2020; Soman 2020; Sunstein 2020): friction deliberately placed to hinder a choice the provider dislikes. Dark nudges steer; sludge blocks; together they form "one click to subscribe, six steps to cancel". Auditing rule: the exit must be as easy as the entry.

## Regulation (as of late 2026)

- **EU Digital Services Act, Article 25** (applicable 2024): prohibits dark patterns on platforms, including asymmetric choices, nagging, and obtrusive structures.
- **United States**: FTC staff report "Bringing Dark Patterns to Light" (2022); the Negative Option / "click-to-cancel" rule (2024) was vacated on appeal in 2025, but enforcement continues under UDAP authority.
- **Indonesia**: Law No. 8/1999 on Consumer Protection (prohibits misleading information) and Government Regulation 80/2019 on electronic trade (PMSE); POJK for fintech. Enforcement is thin, the rules exist.
- **Platforms**: Meta and Google ad policies prohibit fake urgency and non-personal claims.

Check the current status before citing a specific rule in a finding; this list dates.

## Generative AI as a dark pattern engine

Generative AI enables personalised dark patterns: "limited time" offers timed to a user's impulsive hours; chatbots that appear to help cancel while delaying; urgency copy generated without anyone deciding to add it. For any skill-driven copy or UI generation, run the gate below on the output, not only on the brief.

## The gate (run on every GUIDE, DECIDE and AUDIT)

- Are scarcity, urgency and social proof claims backed by data that would survive an audit?
- Does every default favour the user? Name who benefits if you are unsure.
- Is opting out as easy as opting in (symmetry)?
- Any trick questions, pre-checked boxes, visual misdirection, confirmation loops to decline?
- Can the user leave a Black Hat mechanic (streak, loss-framed reminder, countdown) without friction?
- Any emotional targeting at vulnerability (grief, debt, loneliness, insecurity)?
- Does it pass the publicity test and the Manipulation Matrix?

Verdict per finding: **pass**, **caution** (state the condition that would make it fail), or **violation** (B4 regardless of metrics).

## Hard rules

- Never fabricate scarcity, urgency or social proof.
- Defaults must favour the user.
- The exit is as easy as the entry.
- Black Hat needs a clean exit and a White Hat reason to return.
