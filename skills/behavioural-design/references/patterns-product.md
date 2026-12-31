# Product patterns

Behaviour by lifecycle stage. For each stage: the behavioural goal, the principles that do the work (with status), the patterns, and the ethical risk. Usability, states, feedback and layout are `interaction-design`'s job; this file assumes the user can already operate the screen.

| Stage | Behavioural goal | Principles (status) | Ethical risk |
|---|---|---|---|
| Acquisition | Understand the promise and trust it | salience (robust), fluency (robust), mere exposure (robust), authority (robust), social proof (robust) | fabricated social proof |
| Activation | Reach the aha moment fast | cheat strategy, minimum viable action, endowed progress (robust), commitment (robust), default (robust) | fake endowed progress |
| Engagement | Come back without being forced | SDT competence (robust), curiosity gap (moderate), variable reward (inference), goal-gradient (robust) | variable reward without value; badges without challenge |
| Habit | An internal cue forms | context stability (robust), implementation intentions (robust), investment (Hook), fresh start (robust) | over-notification → habituation → reactance |
| Retention | Stay | investment, endowment (robust), IKEA effect (moderate), loss framing as a variant (contested) | sunk cost prison |
| Monetisation | Choose a tier and pay | anchoring (robust), decoy/compromise (contextual), default (robust), mental accounting, present bias (robust) | fake decoy, forced continuity, provider-serving defaults |
| Re-engagement | Return after lapse | fresh start (robust), messenger (robust), norms (robust) | guilt-trip copy |
| Notifications | Act at the right time | EAST Timely, cue association | learned ignoring, uninstall |
| Forms and input | Finish without error | default, chunking, Postel, error recovery | pre-checked boxes |
| Trust | Feel safe | aesthetic-usability, authority, consistency, peak-end | polish hiding real problems |

## Activation

- **Cheat first.** If the product can perform the action after one consent (import contacts, generate the first invoice from a template, auto-detect settings), do that instead of teaching the user. Wendel's first strategy for a reason.
- **Minimum viable action.** The shortest version of the target action that still tests the hypothesis. "Send one invoice" not "set up your billing".
- **Endowed progress.** Nunes and Drèze (2006): 34% vs 19% completion when two of ten stamps were pre-filled. Legitimate when the progress is real (profile actually 40% filled because of imported data). A lie when invented.
- **Commitment device.** Ask for one small, voluntary, active choice at the start (a goal, a reason). Cialdini's conditions: voluntary, active, public where appropriate, in writing.
- **Value before the account.** Let people run the core action once before sign-up, then ask at the moment there is something to save ("Save this report"). Small yes, then a consistent larger one (commitment, robust); value first (reciprocity, robust). Login walls up front test badly (NN/g, practitioner). Keep the guest's work through sign-up, and say before they start if the result will not be saved. Exceptions: banking, email, anything private by nature.
- **Show the work on high-stakes results.** Real steps and counts while an audit, search or AI answer runs (labor illusion, contextual). Never add delay to a result that is ready.
- **Defaults at every decision point.** Name what happens if the user skips. Helpful default for the user, not for the provider.

## Engagement

- **Competence before points.** Clear, consistent feedback on progress; challenges that are real. Van Roy and Zaman (2017): badges and leaderboards raise competence only when tied to meaningful task performance.
- **Relatedness.** Avatars, shared stories, teammates; cooperative rather than only competitive mechanics.
- **Autonomy cannot be gamified in.** It comes from meaningful choices and control (over goals, notifications, pacing), not from more menu items.
- **Curiosity, honestly.** Open a question the product will close. "See what changed since Tuesday" works when something did.

## Habit

- **One behaviour, one context, repeated** (Lally 2010; Gardner 2012). Varying the context breaks automaticity. Simple behaviours become automatic faster than complex ones. Missing one day does not derail; design the "missed a day" state as a normal state.
- **Let the user pick the cue.** A time, a place, or an existing routine ("after lunch"). Notifications fire at the cue the user chose, not at the provider's convenience.
- **Implementation intentions in the UI.** "When X, I will Y" as an explicit setup step.
- **Expect 66 days, not 21.** Median plateau at 66 days (range 18–254). Scaffolding, reminders and progress feedback should be designed for months, not weeks.
- **You cannot form a habit of not doing something.** Replacement behaviours, not abstinence prompts.

## Retention

- **Investment that stores value.** Data, customisation, history, connections the user would lose by leaving (Hook's investment; endowment; IKEA effect).
- **Loss framing as a tested variant.** "Your 12-day streak will reset" is a Black Hat lever (Octalysis 8); it works and it burns. Pair it with White Hat reasons to return (progress, mastery, people).
- **Streaks need a safety net.** State a small reserve up front ("2 skip days a month"), offer a one-tap repair after a miss, and keep lifetime progress visible (logged streaks and slack, contextual). The missed-day screen offers the next action, not blame. Do not charge for the repair in the moment of loss; let users turn the streak off.
- **Sunk cost prison is a retention illusion.** Users who stay only because they have invested will leave the moment they find the exit, and they will not come back. Measure enjoyment and voluntary return, not only retention.
- **Re-engagement on temporal landmarks.** Mondays, the 1st, after a holiday (fresh start effect). Messenger: who signs the email matters.

## Monetisation and paywalls

- **Anchoring.** Show the highest tier or the annual price first. Struck-through prices only when the reference price was real.
- **Decoy and compromise.** A middle tier designed as the compromise; a high tier that makes it look reasonable. A tier that is never meant to sell is a fake decoy.
- **Default plan.** The pre-selected plan is a recommendation; it must be the one most users would choose with full information.
- **Present bias.** A small paid trial converts better than a free one (paying now reduces discounting of the value); be explicit about what happens at the end. Forced continuity (silent auto-renew, hidden cancellation) is a dark pattern and regulated (FTC negative option rule history, DSA Art. 25, consumer law).
- **Reverse trial.** Start new users on the full paid version for a fixed period, then drop to the free plan. In a contest-based experiment (Koch and Benlian 2017, n = 225) premium-first converted better than free-first, more so when the two versions were similar (contextual; test it). It needs a free plan worth landing on and value that shows within the trial. State the end date on day one, remind before the drop, charge nothing without a new yes, and keep the user's work readable and exportable afterwards.
- **Concrete offers.** Test "2 months free" against "save 16.7%" (framing robust; this wording contextual). Show the total and billing term next to either, and check the arithmetic: 2 of 12 months is 16.7%.
- **Honour the limit.** When real capacity reaches zero, close the offer and switch the button to "Join the waitlist"; say what joining means and when they will hear back. Read the count from live data. A limit that never closes is fake scarcity.
- **Mental accounting.** "Rp30rb a day" against a different mental account than "Rp900rb a month"; both must be true and legible.

## Notifications

- **Timing is the lever** (EAST). Fire on the user's cue, after a related action, on a landmark. Not at fixed provider schedules that ignore the user's day.
- **Fewer, chosen, expected.** Ask permission in context; let the user choose what and when; make muting one tap.
- **Habituation then reactance.** Every notification that carries nothing trains the user to ignore the channel; the step after ignoring is uninstalling.
- **Scarcity and urgency only when true.** "Your slot expires" when it does; never as a template.

## Forms and input

- Defaults on every field the product can infer; autofill; liberal input parsing; chunk long forms into named phases; errors that suggest the fix; never a pre-checked consent.

## Trust

- Polish raises perceived ease (aesthetic-usability), which lowers anxiety at the moment of commitment (Four Forces). It also hides problems in demos; test behaviour, not impressions.
- Design the end: a clear confirmation and a next step after payment or completion (peak-end).

## Measuring behaviour

- Define the behaviour as an event that means the thing happened ("sent invoice", not "clicked billing"). Count persistence: return rate at 4 and 8 weeks, voluntary (non-notified) opens, completion after a missed day.
- A/B tests need enough events per arm to detect the effect you care about; with low traffic prefer interviews, a five-user walk-through, or a holdout over a noisy test.
