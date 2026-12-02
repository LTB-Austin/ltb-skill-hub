---
name: ltb-science-story
description: "Build the Science Story for Let There Be: three creative, campaignable concepts, each a big idea earned by the science, then tested with consumers before production. It's as much an advertising deliverable as Science Intelligence coming to life. It starts from a read of the brand, its competitors' claims and campaigns, and successful campaigns in and outside the category, to find the open lane. The claims (from LTB's Science Intelligence or the brand's own approved claims and studies) make each idea true. Use whenever someone wants a Science Story, campaign concepts, a big idea, headlines or a manifesto from claims, concepts for consumer testing, or a tested winner expanded into the Science Story playbook, even if they just say \"make the science story for [client].\" It runs as a workshop where the user picks tensions, ideas and headlines, and builds the deck in the LTB Science Story template in the same run. Do NOT use for raw research (ltb-science-intelligence) or the evidence deck (ltb-lit-review-deck)."
---

# LTB Science Story™

## What a Science Story is

A Science Story is **the campaign's big idea, earned by the science.** It's a creative concept first: a way of seeing the consumer's problem that's fresh in the category, that only this brand could run, and that could fill a year of ads, Amazon pages and videos. The science is what makes the idea true and keeps it defensible. It isn't the idea itself.

**The test of a finished Science Story:** a creative team would fight to make it, a competitor couldn't run it, and Studio could brief a 15-second ad, an Amazon carousel and a mechanism video from it without reopening the research.

**The balance:** this is as much an advertising deliverable as it is Science Intelligence coming to life. Hold it to the standard of great campaign work (the competitors' best, and the best campaigns outside the category) and to the standard of the science. Science that doesn't earn an idea is a claims deck. An idea the science can't make true is a liability. A concept has to clear both bars.

## How this skill finishes

**Stage 1** (before testing) ends with the three-concept deck, built in the **LTB Template — Science Story & Claim Clusters** (https://claude.ai/artifact/Qm7HgGxbT7os4Lz8jD2cqY), plus the stimulus file for the testing partner.

**Stage 2** (after testing) ends with the Science Story playbook for the winning concept, built in the same template.

1. Run the workshop below, including its checkpoints, and write the content draft in your working folder (not the outputs folder).
2. As soon as the draft passes the critic and compliance checks, build the deck by following `references/template-build.md` and `references/deck-structure.md`. Don't wait for the user to ask for slides.
3. Hand over the deck link, the stimulus file (Stage 1), and the list of language calls the client needs to make.

## Where the science comes from

Every concept is earned by one **claim direction**: a hero claim plus its supporting claims. There are two sources:

- **Science Intelligence.** LTB has run Science Intelligence. The directions come from that deck: IDs, hero claims, supporting claims, tiers, risk and compliance logic.
- **Science on file.** There's no Science Intelligence pass; the brand has handed over its approved claims and studies. Build the directions from those, following `references/science-on-file.md`.

If both exist, Science Intelligence leads and the brand's approved claims fill gaps.

## Which stage are you in?

- **Stage 1: Three concepts for testing.** Always three concepts, and all three are tested.
- **Stage 2: The playbook.** Test results are in and a winner is chosen. Expand it (see `references/stage2-playbook.md`).

If it isn't clear, ask.

## What every concept contains

Nine parts, defined in `references/concept-anatomy.md`:

1. **The person:** who it's for, by situation, not demographics ("the serial switcher").
2. **The tension:** what they're thinking, in their own words.
3. **The creative idea:** the big idea in one sentence, the creative device it runs on, and the world it lives in. This is the heart of the concept.
4. **The campaign line:** the line that carries the idea, plus four alternates for testing.
5. **The science that earns it:** the direction, and the 1–2 claims that make the idea true.
6. **The one takeaway:** the single benefit they should remember, in approved language.
7. **The Science Story:** the campaign manifesto, with the science as its proof moment, footnoted.
8. **The campaign in the world:** 2–3 rough executions, plus the mechanism picture.
9. **The claims behind the story:** every factual line, with its support, type and guardrail.

The three concepts must differ in **person, tension and creative idea** (ideally on different devices), not just wording. If two would test the same idea, replace one.

## The workshop (Stage 1)

Each checkpoint shows the person running the skill a short, decision-ready set of options with a recommendation, using AskUserQuestion when it's available. They pick, edit or redirect. In an unattended run, take the recommendation at each checkpoint and list your choices in the handback. Formats are in `references/workshop-checkpoints.md`.

### Step 0: Know the brand, the market and the science
Read and build, in this order:

1. **The brand.** Brand book, voice, past and current campaigns, the website, PDP and Amazon page, and any equity worth keeping (a line, a character, a color, a sound). What does this brand have permission to say, and what has it already tried?
2. **The competitors.** 3–5 of them: what they claim, the campaigns they're running now, the idea and creative world each runs on, the mechanism they show, and their tone. Then the **category codes**: the visuals and words everyone uses. Follow `references/brand-and-competitors.md`. Reuse a Sales Preview competitor scan if one exists.
3. **Campaigns that worked.** 4–6 successful campaigns, in health and outside it, that solved a problem like this brand's. What was the idea, what device did it run on, and why did it work? These set the creative bar and feed the ideas.
4. **The open lane.** Where the message and the creative are both unclaimed. This steers every checkpoint after it.
5. **The science.** The Science Intelligence directions, or the brand's science on file built into directions (`references/science-on-file.md`).
6. **The client's input:** their feedback, seed ideas, approved claim language, audience research, label and regulatory class.
7. **The learnings log:** `science-story-learnings.md` in the Claude project, if one is attached. Apply it.

If there's neither Science Intelligence nor enough science on file to earn three ideas, stop. Say what's missing and suggest ltb-science-intelligence.

### Checkpoint 0: The landscape
Show the brand and competitor read, the campaigns that worked, the category codes and the open lane (and, for science on file, the direction list). **The user confirms or corrects it.** Everything after this builds on it.

### Checkpoint 1: Tensions
Draft **6–8 consumer tensions.** Each one gets the person, the tension in their voice, why it's real, and how competitors currently answer it (or don't). Recommend three that are clearly different and sit closest to the open lane. **The user picks three.**

### Checkpoint 2: Creative ideas
For each chosen tension, pitch **3–4 creative ideas** using `references/creative-ideas.md`. Each one gets:
- the idea in one sentence;
- the device it runs on (demonstration, reframe, enemy, ritual and so on);
- a working campaign line;
- one sample execution, in a line;
- why it's fresh: what in the landscape it breaks from, and the campaign that worked it learns from, if any;
- the science it would rest on (direction ID and the claim that earns it).

Drop any idea a competitor could run as is, or one that needs a claim the science can't support. **The user picks one idea per concept.**

### Checkpoint 3: Concept routes
Show the three routes as one table: person, tension, the idea, device, creative world, tone, the one takeaway, and the science that earns it (direction and claims). This is the at-a-glance slide in draft. **The user confirms or edits.**

### Checkpoint 4: Headline workshop
For each concept, write **15–20 headlines** across the approaches in `references/copy-principles.md`. Score them with `references/concept-critic.md`, and show the top 8 per concept. **The user stars favorites.** Riff on the starred ones, then settle on **one recommended headline plus four alternates per concept.** That makes 15 headlines for the cold headline test.

### Step 5: Write the concepts
For each concept, write:
- **The creative idea,** in full: the sentence, the device, the world (look, sound, tone, mood words) and the category codes it breaks.
- **The Science Story:** 180–260 words, written as the campaign's manifesto, in the shape tension → the idea's turn → the product → the proof moment → the benefit → the sign-off.
  - The turn is the idea: the new way of seeing the problem. It can be pure creative.
  - The proof moment is where the science lands: 1–2 claims from the direction, close to verbatim, footnoted. It should make the idea feel truer, not interrupt it.
- **The campaign in the world:** a 15-second ad idea, a social or out-of-home piece, an Amazon or PDP frame, and the mechanism picture.
- **The claims-behind-the-story table** and the **bridge row** (direction, claims used, tier or status, risk).

Follow `references/creative-ideas.md`, `references/copy-principles.md` and `references/copy-craft.md` (§9 for concept craft, §11–§12 for vocabulary and the self-edit).

### Step 6: Critic and compliance pass
Before the user sees the drafts:
- Score every concept with `references/concept-critic.md`. It scores the idea and the science equally, and a concept has to clear the bar on both. Rewrite anything below it.
- Run every line, and every execution, through `references/compliance-lens.md`. A picture or a device can make a claim too.
- Anything that needs the client's legal decision becomes a **language call**: the line, the risk, our recommendation, and the fallback.

Show the user the scores and the language calls with the drafts.

### Step 7: Test plan and stimulus file
Write the test plan from `references/message-testing.md`, then the coded stimulus file (one row per headline, story and claim).

### Step 8: Build the deck
Follow `references/deck-structure.md` and `references/template-build.md`.

## Writing rules
- **Ideas can come from anywhere; facts come only from the directions.** Creative lines are free as long as their net impression doesn't promise something the science can't support. Every fact carries a footnote and its claim ID.
- **Know the landscape before you write.** Every idea is checked against what competitors run. Echoing a competitor's idea, or leaning on a category code, costs the concept on the critic.
- **Learn from great campaigns; never copy them.** Take the principle (the reframe, the device, the tone), never the execution, line or look.
- **The science earns the idea, it doesn't replace it.** If the strongest thing about a concept is the claim, it isn't finished.
- **Positioning lines are labeled.** Creative framing states no facts, and the claims table marks it as positioning.
- **Don't re-argue compliance.** With Science Intelligence, language calls point back to the direction's compliance logic. With science on file, every Needs-approval claim used is a language call.
- **Deck copy is plain** (LTB voice). Consumer copy (lines, stories, executions) can be bold, inside compliance.
- **No "gems."** The unit is a claim.
- Headlines stay on one line on slides. Shorten them; don't shrink them.
- Use "videos," never "films," for Studio's work.

## The learnings loop
When test results come back (Stage 2), add an entry to `science-story-learnings.md` in the Claude project using the Projects tool, or give the user the entry to paste if no project is attached. Record:
- the client, category, the open lane we went after, and the reference campaigns we learned from;
- the three ideas and their devices, and the one that won;
- the headline styles that won and lost;
- the words that tested strongly liked or disliked;
- the claims that ranked highest.

Every future run reads this log at Step 0.

**Send the claim results back.** In Stage 2, add a "Tested in Science Story" note to each claim that went into the test: its rank and how it read in the stories. With Science Intelligence, write it into the evidence workbook (or hand the user a table to paste). With science on file, hand the brand the table in `references/science-on-file.md`.

## Reference files

| File | Read it when |
|---|---|
| `references/concept-anatomy.md` | First. The nine parts of a concept, with lengths and examples. |
| `references/brand-and-competitors.md` | Step 0. How to read the brand, its competitors and their campaigns, find campaigns that worked, name the category codes and find the open lane. |
| `references/science-on-file.md` | Step 0, when there's no Science Intelligence and the directions come from the brand's claims and studies. |
| `references/creative-ideas.md` | Checkpoint 2 and Step 5. What makes an idea campaignable, the devices, and how science earns an idea. |
| `references/workshop-checkpoints.md` | Before each checkpoint. What to show, and how to ask. |
| `references/copy-principles.md` | Headlines, stories and executions. Classic advertising principles, each paired with its healthcare limit. |
| `references/copy-craft.md` | Claim and story wording, vocabulary and the self-edit. Shared with the Sales Preview, Science Intelligence and Lit Review deck skills; edit all four together. |
| `references/compliance-lens.md` | Step 6, and whenever a line, picture or device feels close to the edge. |
| `references/concept-critic.md` | Checkpoint 4 and Step 6. The scorecard. |
| `references/message-testing.md` | Step 7. The test design and stimulus file. |
| `references/stage2-playbook.md` | Stage 2, after testing. |
| `references/output-template.md` | Step 5. The content draft. |
| `references/deck-structure.md` | Step 8. Slide-by-slide mapping to the template. |
| `references/template-build.md` | Step 8. How to build in the template. |
| `references/brand-system.md` | Step 8. LTB's deck style. |

## Revisions
Work from the content draft in your working folder. Change the draft first, then the slides. If the change is to an idea, re-run the critic for that concept.
