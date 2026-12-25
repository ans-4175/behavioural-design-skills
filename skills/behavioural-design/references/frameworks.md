# Frameworks

A framework is a tool for one job. Use the one that matches the question, and say which you are using. None of them is a theory of everything; the tensions between them are informative (see the end).

## The six-layer working order

Work from the top down. Most practitioner confusion comes from skipping layers: "add social proof" (layer 1) when the real gap is "nobody can find the button" (layer 2) or "the count is fake" (layer 6).

| Layer | Question | Tools | Output |
|---|---|---|---|
| 1 Target | What behaviour, by whom, when, in which context? | Behaviour statement | Target + metric |
| 2 Diagnose | Why doesn't it happen? | COM-B, CREATE, Four Forces, B=MAP | Ranked barriers |
| 3 Strategy | Cheat, habit, or conscious action? | Wendel | One strategy |
| 4 Intervention | Which levers? | EAST, MINDSPACE, nudge tools, Octalysis | 2–5 levers |
| 5 Pattern | What does it look like? | `patterns-product.md`, `patterns-marketing.md` | Screen, copy, sequence |
| 6 Test and ethics | Does it work, and is it legitimate? | Adequate test, analytics, ethics gate | Evidence + verdict |

Two cross-layer rules: **ability before motivation** (Fogg; Chou), **architectural before campaign** (defaults and integrations persist; messages fade).

## Which framework when

| Question | Use |
|---|---|
| Why doesn't this one action happen, quickly? | Fogg B=MAP |
| Exactly where in this one conversion do people leak? | CREATE Action Funnel |
| Why doesn't this behaviour happen, full sweep (knowledge, environment, emotion, habit)? | COM-B |
| Why did they buy, or why won't they switch? | Four Forces of Progress |
| How do we design a loop that brings them back? | Hook Model |
| What levers should we consider for a campaign or page? | MINDSPACE (brainstorm) → EAST (checklist) → nudge tools (structure) |
| What kind of motivation are we triggering, and is it healthy? | SDT / PENS, Octalysis White Hat vs Black Hat |
| Who adopts next and what proof do they need? | Rogers attributes and adopter groups |
| How should we work start to finish? | Wendel's Understand → Discover → Design → Refine |
| What biases might be at play in this decision? | Cognitive Bias Codex (search aid, not a diagnostic) |

## Fogg Behavior Model (B=MAP) — one action at one moment

BJ Fogg (2009; behaviormodel.org; 1,900+ citations). Behaviour happens when **Motivation**, **Ability** and a **Prompt** converge at the same moment; when it does not happen, at least one is missing. Motivation and ability trade off along an "action line": very high motivation can carry low ability, rarely the reverse.
- Apply: name the behaviour as a tiny concrete action; ask which of M, A, P is missing; raise ability first (smaller action, fewer steps, autofill) because motivation fluctuates and is expensive to move; then place a prompt the user already encounters.
- Limits: a snapshot of one moment; says nothing about cycles, reward or society.
- Use with: Hook (for the loop), CREATE (for finer drop-off), Tiny Habits ("after I X, I will Y").

## Hook Model — a repeat cycle

Nir Eyal (Hooked, 2014). Users pass through **Trigger → Action → Variable Reward → Investment**, and with repetition the trigger moves from external (notification, ad, icon) to internal (an emotion: boredom, loneliness, uncertainty). "First-to-mind wins."
- Trigger: external first, attached to daily routines and emotions.
- Action: as simple as possible (use B=MAP).
- Variable reward: rewards of the tribe (belonging), the hunt (information, goods), the self (completion, mastery). Variability is what separates a hook from a plain feedback loop (the fridge light never made anyone open the door repeatedly).
- Investment: data, time, content, social capital or money that makes the next pass better and loads the next trigger.
- Ethics: Eyal's Manipulation Matrix (facilitator / peddler / entertainer / manipulator) in `ethics.md`.
- Limits: product evidence is mostly observational; the variable-reward step is the easiest to abuse.

## CREATE Action Funnel — one conversion, six leaks

Stephen Wendel (Designing for Behavior Change, 2013; 2nd ed. 2020). Immediately before an action, six mental events occur, each a drop-off point: **Cue** (something makes them think of it), **Reaction** (automatic emotional response: trust, relevance), **Evaluation** (conscious "is it worth it vs alternatives"), **Ability** (can I act now without obstacles), **Timing** (must it be now), **Experience** (what happened last time with something like this).
- Apply: map each stage onto the real page or sequence; find the single steepest leak; fix that stage, not the whole page.
- Wendel's process: Understand → Discover (target outcome, actor, action; **minimum viable action**) → Design (structure the action, design the environment, prepare the user by narrate / associate / educate) → Refine (impact assessment, find obstacles, learn).
- Wendel's three strategies, in order: **cheat** (the product performs the action after consent), **make or change habits**, **support conscious action**.

## COM-B and the Behaviour Change Wheel — a full sweep

Susan Michie, Maartje van Stralen, Robert West (2011). Behaviour needs **Capability** (physical, psychological), **Opportunity** (physical, social) and **Motivation** (reflective, automatic), interacting. Around it: nine intervention functions (education, persuasion, incentivisation, coercion, training, restriction, environmental restructuring, modelling, enablement) and seven policy categories.
- Origin: a 1991 US consensus on volitional behaviour (skills, intention, no constraints) meets the criminal-law triad (means, opportunity, motive).
- Apply: for each of the six sub-components ask "is this missing?" before choosing an intervention function; map the function back to the deficit.
- Limits: health-origin, heavier than a product team needs; use when the problem is not visible on the page.
- Michie's critique of MINDSPACE: it mixes delivery modes, stimulus attributes, recipient traits, strategies, mechanisms and constructs; it is not coherent and not linked to a model of behaviour.

## Four Forces of Progress — a switch

Bob Moesta and Chris Spiek (Re-Wired Group), built to make the JTBD switch interview actionable. A customer switches only when **Push + Pull > Anxiety + Habit**.
- Push of the situation: the problem with the status quo; no push, no search.
- Pull of the new solution: the progress the customer can picture (not your feature list).
- Anxiety of the new solution: "what if it doesn't work, what if I look foolish, what about my data?" Reduced by guarantees, proof, onboarding, reversibility. The most under-estimated force in business.
- Habit of the present: inertia; why good products lose to mediocre incumbents; reduced by small, reversible switches.
- Apply: two objectives, not one. Raise push and pull, lower anxiety and habit. Most GTM raises only pull.

## EAST and MINDSPACE — checklists from the UK Behavioural Insights Team

**MINDSPACE** (Dolan, Hallsworth, Halpern, King, Vlaev 2010, Cabinet Office): nine levers that work through the automatic system: **M**essenger, **I**ncentives, **N**orms, **D**efaults, **S**alience, **P**riming, **A**ffect, **C**ommitments, **E**go. Strongest field record for defaults, norms and incentives; priming is the weakest (failed replications). Use for brainstorming; it is a checklist, not a theory.

**EAST** (BIT 2014, revised 2024; ~350 citations): make it **Easy** (one action, one click, default), **Attractive** (salience, reward, personal, loss framing as a tested variant), **Social** (descriptive norms pointing the right way plus injunctive, networks, messengers), **Timely** (the moment of push, temporal landmarks, immediately after a related action). Compressed from MINDSPACE because nine levers in a Whitehall meeting became zero levers pulled.

Field examples: HMRC letters ("nine out of ten people in your area pay on time") brought forward ~£210m in one financial year; Chief Medical Officer letters cut antibiotic prescribing 3.3% over six months; GE paid smokers up to $750 to quit and long-term quit rates roughly tripled (Volpp et al. 2009).

## Nudge and choice architecture — the six tools

Thaler, Sunstein and Balz (2010). Every product, page and form is a choice architecture; a nudge changes the context without forbidding options or changing economic incentives. The legitimacy test is **libertarian paternalism**: it moves people toward choices they would judge better for themselves, and it is cheap to avoid.
- Defaults: pad the path of least resistance; helpful or self-serving.
- Expect error: design for Humans who slip, not Econs (Thaler's door with the big pull handle that must be pushed; "dead man's switches").
- Understand mappings: make real consequences legible (units, comparisons).
- Feedback: well-timed, clear.
- Structure complex choices: filters, groups, progressive disclosure.
- Incentives: salient, framed (loss vs gain, hyperbolic discounting, mental accounting).

## Octalysis — eight core drives and the White/Black Hat split

Yu-kai Chou (2012; Actionable Gamification 2015). Everything a person does is driven by one or more of: 1 Epic Meaning and Calling, 2 Development and Accomplishment, 3 Empowerment of Creativity and Feedback, 4 Ownership and Possession, 5 Social Influence and Relatedness, 6 Scarcity and Impatience, 7 Unpredictability and Curiosity, 8 Loss and Avoidance.
- Top of the octagon (1, 2, 3) is **White Hat**: feels empowering, satisfies SDT needs, creates no urgency. Bottom (6, 7, 8) is **Black Hat**: feels pressuring, fast, burns users out (Zynga's metrics looked great until they didn't; chess has lasted 1,500 years on White Hat). 4 and 5 can go either way.
- Apply: use Black Hat to spark action, hand off to White Hat to retain; the ethical line is whether the user feels in control and can exit cleanly.
- Chou's second claim: **persistence over effect size**. A 12% lift that fades in a week is worth less than 3% that holds; architectural levers stick, campaign levers fade.
- Limits: large adoption claims without public data; treat as a design vocabulary, not measured effect sizes.

## Self-Determination Theory and PENS — the healthy core

Deci and Ryan. Intrinsic motivation needs autonomy, competence and relatedness. Ryan, Rigby and Przybylski (2006, PENS) showed need satisfaction in games predicts enjoyment and persistence; van Roy and Zaman (2017) RCT: badges, leaderboards and graphs → competence; avatars, stories and teammates → relatedness; autonomy not raised by gamification elements as intended. Peters, Calvo and Ryan (2018) extend SDT to digital experience design generally.
- Apply: audit which needs a design meets and which it thwarts (forced tutorials thwart autonomy; opaque scoring thwarts competence; toxic leaderboards thwart relatedness).

## Diffusion of Innovations — who adopts next

Everett Rogers (1962; 5th ed. 2003). Rate of adoption depends on five perceived attributes: **relative advantage, compatibility, complexity (negatively), trialability, observability**. Adopters fall into five groups by timing: innovators 2.5%, early adopters 13.5%, early majority 34%, late majority 34%, laggards 16% (slices of a normal curve, a convention, not a forecast). Bass (1969): imitation coefficient q ≈ 0.38 vs innovation coefficient p ≈ 0.03, so word of mouth is roughly 10–15× advertising; design observability.
- Each group needs different proof: innovators access and a voice; early adopters advantage and closeness; early majority references from people like them plus a **whole product**; late majority simplicity and price; laggards compatibility or forced migration.
- Geoffrey Moore's **chasm** (1991): a discontinuity between early adopters and early majority. Useful as a hypothesis with clear signals (early-adopter sign-ups slowing, prospects asking "who like us uses it", deals stalling on integrations and support) and a remedy (one beachhead, whole product, references). No confirming study exists; Rogers also flagged diffusion research's pro-innovation bias.

## Cognitive Bias Codex — a search aid

Buster Benson (2016) regrouped Wikipedia's ~175 biases into four problems the brain solves (too much information, not enough meaning, need to act fast, what to remember) and about twenty strategies. Use to name a bias you suspect; do not use to diagnose.

## How the frameworks conflict

1. **Checklist vs theory.** Michie: MINDSPACE mixes categories. BIT: nine levers became zero in practice, so EAST. Use checklists to brainstorm, theories to choose.
2. **Big effect vs lasting effect.** Chou: prefer the lever that holds.
3. **Fogg vs Hook.** A photo of one moment against a film of one cycle. Teams use Fogg for retention problems and Hook for drop-off problems; both are wrong assignments.
4. **MINDSPACE incentives vs Gal and Rucker.** MINDSPACE leans on loss aversion inside its incentives lever; the evidence now disputes loss aversion as a general law. Test loss framing as a variant.
5. **Chasm as law vs evidence.** Treat as a practitioner hypothesis with signals and a remedy, not a forecast.
6. **Octalysis vs SDT.** Black Hat drives are controlled motivation in SDT terms. Chou's answer: White Hat gives no urgency; real designs need both, with a clean exit.
