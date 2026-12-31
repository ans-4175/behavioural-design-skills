# Principles

Each entry gives the principle, its **evidence status**, how to apply it to products and to marketing, the misuse to avoid, and its neighbours. Status labels: **robust** (multi-lab or large field replications agree), **contextual** (real, depends on moderators), **controversial** (strong early evidence, generalisation now disputed), **failed replication**, **practitioner** (industry benchmark, untested). Details and numbers: `evidence.md`.

The five families group principles by mechanism, not by the book they came from:

| Family | Mechanism | Members | Note |
|---|---|---|---|
| A. Cost and ease | Effort, attention and inertia are limited | default, friction, status quo, chunking, choice overload, decoy | Most robust, cheapest, lowest ethical risk |
| B. Motivation and reward | Reinforcement and psychological needs | schedules, variable reward, SDT, goal-gradient, streaks and slack, curiosity gap, fresh start, overjustification | Where retention lives; where manipulation starts |
| C. Decision and framing | Judgement depends on reference points | anchoring, framing, loss aversion, endowment, sunk cost, IKEA effect, peak-end, scarcity, mere exposure, identifiable victim, fluency | The engine of pricing and offers |
| D. Time and consistency | The future is discounted; the self wants coherence | hyperbolic discounting, commitment, implementation intentions, norms | Retention, compliance, staged campaigns |
| E. Social and identity | People are group animals | social proof, reciprocity, labor illusion, authority, liking, unity, messenger, reactance, dissonance | Ads, testimonials, community, pitches |

## Family A: cost and ease

**Default effect — robust.** The option that applies if you do nothing is chosen by most people. Organ donation: opt-in countries average ~15% effective consent, opt-out ~98% (Johnson and Goldstein 2003). 401(k) auto-enrollment lifted participation from ~50% to ~90%, most among low earners (Madrian and Shea 2001). UK auto-enrolment added ~10 million savers in eight years.
- Product: helpful defaults (double-sided printing, privacy-safe settings, recommended plan, pre-filled fields). Marketing: a named recommended tier; honest pre-selection.
- Misuse: self-serving defaults (pre-checked newsletters, hidden opt-outs, add-ons ticked for the provider). The default is "what the design believes the unmotivated person should get", which makes it the most ethically loaded decision on the page.
- Neighbours: status quo, nudge tools, `ethics.md`.

**Status quo bias and inertia — robust as a phenomenon; explanation debated.** People stay where they are. Gal (2006) shows the bias appears even without ownership, and proposes a law of psychological inertia: without a reason to move, people don't. To beat the status quo, give a push (a reason to move), not only a smaller loss.
- Product: automatic migration, one-click import, "switch small, reversible". Marketing: Four Forces, habit of the present.
- Neighbours: default, habit (Four Forces), sunk cost.

**Friction and sludge — robust.** Small effort stops action; deliberate effort to hinder a choice is sludge (Sunstein 2020; Mills 2020; Soman 2020). Nudge steers, sludge blocks; together they are the dark pattern pair "one click to subscribe, six steps to cancel".
- Product: fewer steps, autofill, SSO, liberal input parsing (Postel). Marketing: one-field forms, wallet payments.
- Misuse: cancellation mazes, re-confirmation loops, "roach motel".
- Neighbours: default, obstruction (Mathur), `ethics.md`.

**Chunking — robust.** Working memory holds about four chunks (Cowan 2001), not seven (Miller 1956, often misquoted). Structure first, count second: headings, groups of 3–5, formatted codes. Lives in `interaction-design`; reference it.

**Choice overload — contextual.** Jam study (Iyengar and Lepper 2000): 24 jams drew more stoppers (60% vs 40%) but 3% vs 30% purchase among stoppers; attention and purchase are different outcomes. Scheibehenne, Greifeneder and Todd (2010): mean effect near zero across 63 conditions. Chernev, Böckenholt and Goodman (2015): effect appears with four moderators: complex set, difficult task, uncertain preferences, effort-minimising goal. Iyengar, Huberman and Jiang (2004): ~800k employees, more funds, lower participation.
- Product and marketing: group, recommend, make comparison easy, filter, reveal progressively. Do not cut options on the jam study alone.
- Misuse: quoting "6 beats 24" as a number rule.
- Neighbours: decoy, Hick (`interaction-design`), structure complex choices.

**Decoy and compromise — contextual.** An asymmetric option shifts choice toward the target; people lean to the middle. Replicates in labs; weaker in the field and when comparison is hard.
- Product and marketing: a middle tier designed as the compromise; the high tier as the anchor.
- Misuse: a fake tier never meant to sell.
- Neighbours: anchoring, choice overload.

**Salience — robust.** Attention goes to what is novel, simple and personally relevant. Among the cheapest levers to test: move the one required action to where it will be seen (EAST "Attractive"; MINDSPACE "S").
- Neighbours: von Restorff (`interaction-design`), direct call-out, messenger.

## Family B: motivation and reward

**Reinforcement schedules and variable ratio — robust in lab and animal work; product application is inference.** Variable ratio produces high response rates and resists extinction (Skinner, Ferster). Eyal's "variable reward" transfers this to feeds and loot boxes; direct controlled product evidence is thin.
- Product: feeds, daily rewards, varied content. Marketing: varied creative within one concept.
- Misuse: variable reward without user value is a slot machine.
- Neighbours: Hook Model, habituation, `ethics.md` Black Hat.

**Self-Determination Theory: autonomy, competence, relatedness — robust.** Deci and Ryan (2000). In games, need satisfaction predicts intrinsic motivation and persistence (Ryan, Rigby and Przybylski 2006, PENS). RCT (van Roy and Zaman 2017): badges, leaderboards and performance graphs raise competence and task meaningfulness; avatars, stories and teammates raise relatedness; decision freedom (autonomy) could not be raised as intended. "Gamification is not effective per se."
- Product: meaningful choices, clear feedback, cooperation; give control over notifications and goals. Marketing: community, progress the user can see.
- Misuse: points and badges without a challenge (Chou: "a badge without a challenge is meaningless").
- Neighbours: Octalysis White Hat, overjustification, goal-gradient (`interaction-design`).

**Overjustification — contextual.** Extrinsic rewards can lower intrinsic motivation for tasks already interesting (Deci, Koestner and Ryan 1999; disputed by Cameron and Pierce). Do not reward what users already love; reward the boring steps.

**Goal-gradient — robust.** Effort rises near the goal (Hull 1932; Kivetz, Urminsky and Zheng 2006). Endowed progress (Nunes and Drèze 2006): a 10-stamp card with 2 free stamps completed 34% vs 19%. Lives in `interaction-design`; apply with honesty (fake "70% complete" is a lie, not a nudge).

**Logged streaks and slack — contextual.** Silverman and Barasch (2023), seven studies: a visible intact streak raises the next repetition, a visible broken one lowers it, whatever the person actually did. In study 7, 93% continued with an intact streak, 69% with a broken one, 85% when it could be repaired. Sharif and Shu (2017): goals with an explicit emergency reserve ("slack with a cost") are preferred and raise persistence, because people avoid spending the reserve.
- Product: a small stated reserve, a repair path, lifetime progress that a miss cannot erase. Marketing: challenges with built-in skip days.
- Misuse: selling the repair at the moment of panic; streaks on behaviour the user does not value.
- Neighbours: habit formation (one missed day is harmless), loss aversion, sunk cost, `ethics.md` Black Hat.

**Zeigarnik — moderate, mixed replication.** Open loops stay in mind; requires autosave and real resumability. `interaction-design`.

**Curiosity gap — contextual, curvilinear.** Loewenstein (1994): curiosity arises when a felt gap in knowledge becomes salient. The mechanism behind hooks and open loops, but not a rule: Aubin Le Quéré and Matias (2025), a registered-report meta-analysis of 8,977 headline experiments (Upworthy archive), found that concreteness raises click-through only when the baseline is too vague, and lowers it once headlines are already too concrete; curiosity peaks at middling confidence about the answer (Kang et al. 2009). Nine earlier experiments disagreed because they treated the gap as binary. Too vague also draws platform penalties and persuasion knowledge.
- Marketing: a headline that opens a question the body resolves, calibrated to what the audience already knows. Product: "see what changed" patterns.
- Misuse: clickbait without resolution; open loops used in every ad (the pattern is recognised and skipped). Users learn.
- Neighbours: pattern interrupt, variable reward, persuasion knowledge (below), `formats-social.md` hook typology.

**Fresh start effect — robust in the field.** Dai, Milkman and Riis (2014): searches for "diet", gym visits and stickK commitments rise after temporal landmarks (week, month, year, semester, birthday, holiday). Mechanism (proposed, not directly tested): new mental accounting period, separation from past failures, big-picture view.
- Product: re-engagement on Mondays or the 1st; start trials at month start. Marketing: campaign timing around fiscal years, Mondays, post-incident.
- Neighbours: hyperbolic discounting, trigger moments.

**Habit formation — robust.** Lally et al. (2010): automaticity follows an asymptotic curve; median 66 days to plateau, range 18–254; simpler behaviours faster; missing one day does not derail. Gardner, Lally and Wardle (2012): one behaviour, one context, repeated; varying the context breaks automaticity; you cannot form a habit of not doing something; the 21-day figure is a myth.
- Product: one daily ritual on one cue the user chooses; not many features.
- Neighbours: Hook Model, implementation intentions, notifications.

## Family C: decision and framing

**Anchoring — robust.** Replicated across 36 samples (Many Labs 2, Klein et al. 2014). The first number seen moves judgement.
- Product and marketing: order of tiers, struck-through price (only if real), "normally X", per-day price.
- Misuse: fabricated reference prices (regulated).
- Neighbours: decoy, compromise.

**Framing gain versus loss — robust.** Many Labs 2 replicated the Asian-disease framing. "Save Rp300k" and "don't waste Rp300k" are not equivalent. Neighbours: loss aversion (below), reactance.
- **Percentages are processed badly — contextual.** Chen et al. (2012): people neglect the base of a percentage; in a retail field experiment "50% more" sold 73% more than an economically similar 35% discount. Results reverse by category and price (Yao 2024 tabulates mixed findings), so "2 months free" against "save 16.7%" is a variant to test, not a law.
- Misuse: a frame that hides the total or the billing term.

**Loss aversion as a general law — controversial.** Kahneman and Tversky (1979) proposed λ > 1. Gal and Rucker (2018): current evidence does not support losses being generally more impactful than gains; status quo, endowment and the risky bet premium have other explanations. Mukherjee (2019): losses loom larger only at large magnitudes; Harinck et al. (2007) found reversal for small amounts. Kermer et al. (2006): people predict losses to hurt more than they actually do (an affective-forecasting asymmetry).
- Use: loss framing is a variant to test, not a default that is assumed stronger. "Cost of inaction" copy is a hypothesis.
- Neighbours: framing, endowment, status quo.

**Endowment effect — robust in the lab; mechanism debated.** Kahneman, Knetsch and Thaler (1990); Morewedge and Giblin (2015) attribute part of it to attachment and attribution, not loss aversion.
- Product: trials that hold user data, "your profile is 70% complete", money-back windows. Misuse: data held hostage on exit.
- Neighbours: IKEA effect, investment (Hook).

**Sunk cost — robust.** Arkes and Blumer (1985); Many Labs 2. Product: progress and history ("you're on day 12"). Misuse: Chou's "sunk cost prison": users trapped without enjoyment leave as soon as they can.

**IKEA effect — moderate.** Effort raises the value of the finished result (Norton, Mochon and Ariely 2012); not when the effort fails. Product: customisation, onboarding where the user builds something.

**Peak-end and duration neglect — robust.** Kahneman et al. (1993); Redelmeier and Kahneman (1996). `interaction-design`. Marketing: the end of onboarding, the confirmation email, the unboxing.

**Scarcity — contextual to robust.** Worchel, Lee and Adewole (1975): two cookies rated more desirable than ten identical ones; a supply that shrank was valued more than one always scarce. Concorde sales jumped after retirement was announced.
- Product and marketing: real batches, cohorts, capacity. Misuse: fake "only 1 left" (Mathur category; regulated).
- Neighbours: urgency, `ethics.md`.

**Mere exposure — robust.** Zajonc (1968); Bornstein (1989): stronger for complex stimuli, decays after many exposures. Two sides of one curve: exposure builds liking, over-exposure builds habituation (creative fatigue is a practitioner claim at frequency 4–5).

**Identifiable victim — moderate to robust.** Small, Loewenstein and Slovic (2007): one named victim moves more than statistics; declines when the victim is in a group. Product and marketing: one person's testimonial, one company's case. Misuse: emotional targeting at vulnerability.

**Processing fluency — robust.** What is easy to process is judged truer and more attractive. Legible type, clean layout, short names. Ties to aesthetic-usability (`interaction-design`).

## Family D: time and consistency

**Hyperbolic discounting and present bias — robust.** Ainslie (1975); Thaler (1981): $15 now = median $20 in a month, $50 in a year, $100 in ten years (345%, 120%, 19% implied annual rates); steeper for small amounts and gains. Kirby and Herrnstein (1995): 34 of 36 reversed preference as rewards neared. Laibson (1997): illiquid assets as commitment devices.
- Product: make long-term benefits automatic; break far goals into near milestones with small immediate rewards; waiting periods for impulses. Marketing: small paid trials over free; "start today" with instant setup.
- Neighbours: fresh start, default, commitment.

**Commitment and consistency — robust.** Freedman and Fraser (1966): a small card in the window quadrupled willingness to host a large billboard. Moriarty (1975): 19 of 20 who agreed to "watch my things" stopped a theft vs 4 of 20. No-shows fell 18% when patients wrote their own appointment cards. Cialdini's conditions: voluntary, active, public, written.
- Product: onboarding asks for a goal; public checklists; "I will…". Marketing: micro-conversion ladders, written plans.
- Neighbours: implementation intentions, foot-in-the-door, reactance (if the ask feels forced).

**Implementation intentions — robust.** Gollwitzer (1999); Gollwitzer and Sheeran (2006) meta, d ≈ 0.6. "When X, then Y" beats "I will Y". Product: prompt the user to pick time and place; habit stacking ("after I X, I will Y"). Marketing: "when you get paid, move RpX".

**Descriptive versus injunctive norms — robust, with boomerang.** Schultz et al. (2007): neighbour comparisons cut high users' consumption but raised low users'; an injunctive smiley removed the boomerang. HMRC: "9 out of 10 people in your area pay on time" accelerated ~£210m in one year.
- Marketing: descriptive norms must point the right way; pair with injunctive. Product: "most teams your size enable X".
- Misuse: "many people don't show up" lowers attendance.
- Neighbours: social proof, EAST Social.

## Family E: social and identity

**Social proof — robust.** Milgram, Bickman and Berkowitz (1968): one person looking up, 4% of passers-by stop; fifteen, 40%. Goldstein, Cialdini and Griskevicius (2008): environmental message 35% compliance; "75% of guests reuse" +26%; "75% of guests who stayed in this room" +33%. Moderators: uncertainty and similarity.
- Product: "1,200 teams like yours", live activity, real counts. Marketing: testimonials from the reader's own segment.
- Misuse: fabricated counts and testimonials (Mathur category; the most commonly faked because it is cheapest).
- Neighbours: liking, unity, norms.

**Reciprocity — robust.** Regan (1971): a Coke doubled raffle-ticket purchases, returning several times its price. Strohmetz et al. (2002): one mint +3% tips, two mints +14%, one mint then a personalised second +23%. First, personal, unexpected.
- Product and marketing: genuinely useful free content, an audit, an insight before the pitch. Misuse: samples followed by guilt-trips invite reactance.
- Neighbours: liking, commitment.

**Labor illusion (operational transparency) — contextual.** Buell and Norton (2011), five simulated-service experiments (travel, dating): people can prefer a slower site that shows its work to an instant one with identical results. The path is perceived effort, then reciprocity. Buell, Kim and Tsay (2017) found support in food service, field and lab, though seeing the process alone did not raise perceived value in the first field experiment.
- Product: for high-stakes or hard-to-verify results (search, audits, AI output), name the real steps and counts while they run, and keep "what we checked" beside the result. Marketing: show how the thing is made.
- Misuse: invented steps, padded delays, "checking 42 sources" when nothing is checked. That is deception, a B4.
- Neighbours: reciprocity, Doherty and the loading ladder (`interaction-design`).

**Authority — robust.** Bickman (1974): same instruction, civilian obeyed by about a third, milkman by over half, guard by 9 of 10. Real estate: receptionists naming colleagues' credentials, +20% appointments, +15% contracts.
- Product: expertise badges, "recommended by", credentials on profiles. Marketing: have a third party state your credibility before you speak.
- Neighbours: messenger, unity.

**Liking — moderate.** Burger et al.: incidental similarities (birthday, first name) raise agreement. MBA negotiations: "get straight to business" 55% agreement; "exchange personal information and find a similarity first" 90%, worth 18% more.
- Product and marketing: a specific shared trait, not a generic one; a true compliment before the ask.

**Unity — moderate.** Levine et al. (2005): Manchester United fans helped a fallen jogger far more in their own team's shirt. Shared identity ("we teachers", "we founders") produces sacrifice that rapport does not.
- Neighbours: social proof as identity, messenger.

**Messenger effect — robust in the field.** Antibiotic-prescription letters signed by the Chief Medical Officer cut prescribing 3.3% over six months. Who says it changes whether it lands; credibility in this audience's eyes is a research question before a design one.

**Reactance — robust.** Brehm (1966): threatened freedom invites resistance. The backfire principle: audit every hard nudge for it (repeat pop-ups, fake urgency, "don't close this page"). Neighbours: commitment (voluntary or it backfires), dark patterns.

**Cognitive dissonance — moderate.** Festinger (1957). Product: showing a computed truth (real age) makes lying harder. Neighbours: commitment, consistency.

## Messages, stories and creators

Three principles that decide whether a message is resisted or let in. They matter most in social feeds, where the viewer did not ask for the message.

**Persuasion knowledge — robust as a model.** Friestad and Wright (1994): consumers learn marketers' tactics and cope with them. Eisend and Tarrahi (2022), meta-analysis of 173 samples: persuasion knowledge consistently attenuates advertising effectiveness, with contextual moderators. Van Reijmersdal et al. (2016): three resistance routes to disclosure, counterarguing, irritation and lower purchase intent, fully mediating the effect on brand attitude. In UGC feeds, over-polished creative reads as an ad and is skipped (practitioner, consistent with the model).
- Use: remove unnecessary ad tells (logo before value, stock footage, hard sell in second one, a cliffhanger shape in every ad); keep disclosure, which is required. Native style is not disguise.
- Neighbours: reactance, narrative transportation, `formats-social.md`, `ethics.md`.

**Narrative transportation — robust, meta-analytic.** Green and Brock (2000): being transported into a story lowers counterarguing. Van Laer et al. (2014), meta-analysis of two decades: medium effects on beliefs, attitudes and intentions. Ratcliff and Sun (2020): narratives elicit less counterarguing. Customer and creator stories beat brand stories (42% versus 17% completion, practitioner data).
- Misuse: stories carry weak facts further (Krause and Rucker 2020); that is an ethics problem, not a technique.
- Neighbours: persuasion knowledge, reactance, liking.

**Parasocial relationship — robust in the influencer literature.** Horton and Wohl (1956): one-sided bonds with media personas predict credibility and purchase intent (Lou and Kim 2019). Congruence between creator and brand matters; self-disclosure strengthens the bond and buffers incongruence but backfires when it reads as manipulative (Buvár et al. 2026).
- Use: congruent creators, told their way; boost organic posts that already resonated.
- Neighbours: unity, liking, authority.

## Platform signals (platform, first-party, not psychology)

What platforms say they count: Instagram, watch time, likes and sends (sends matter more for non-followers; Reels: watched to the end; Feed: dwell); TikTok, watched in full versus skipped; X (published code, 2026), copy-link 20, reply 5, like 0.7, with heavy penalties for "not interested"; YouTube, watch time weighted by satisfaction; LinkedIn, dwell. Likes are the cheapest signal everywhere; sends are reciprocity and identity; saves are future utility; watching to the end is open loops without dead seconds; dwell is carousel depth. Misleading hooks win a click and lose the viewer. For paid ads these shape delivery quality and cost rather than organic rank.

**Principle: fit the behaviour the platform counts.** Decide which counted behaviour the creative is for (finish, send, save, reply, dwell) before writing it, then measure that behaviour. Details and numbers: `formats-social.md`.
