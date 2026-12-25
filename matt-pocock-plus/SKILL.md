---
name: matt-pocock-plus
description: Plan an app or feature on the Matt Pocock flow, including its frontend design and what can go wrong. Use when planning any app or feature, when the user asks how to guard against fraud, mistakes or failures in it, when the user wants to settle how the app looks, or when they upload an example image of a design they like.
---

# Matt Pocock Plus

The Matt Pocock main flow (idea → spec → tickets → build) with two branches added to its design tree:

- the **design branch**: everything a user sees.
- the **risk branch**: everything that can go wrong outside the ideal flow, and what to do about it.

All other steps belong to the original skills. Run them as written.

Talk to the user in their language, and explain any design or security term in a few plain words the first time it appears.

## 1. Look before asking

The first question goes out only after this whole step, so that the user is asked for decisions and never for facts you could have found. The one exception: when it is unclear what kind of app this is or in which country it will be used, ask just that first.

### The project

Read what already settles questions on either branch:

- `DESIGN.md` at the repo root: the record of design decisions. What it settles stays settled, so ask only about what it leaves open or what the user wants changed.
- `GLOSSARY.md`, `docs/adr/`, and the spec or issue under discussion: who the users are, the words that appear on screen, and the controls already decided.
- The existing screens and theme (CSS variables, Tailwind theme, component library). Look at them rendered if the app runs.

### The kind of app

Learn the field before asking about it. Search in the user's language as well as English, and read each source before citing it.

| Look for | Where | It feeds |
| --- | --- | --- |
| **Rules**: laws, licences, limits, tax, data protection, required reports | The regulator and the text of the law, for the user's country, still in force | What the app must do or may not do |
| **Similar apps**: features, business rules, step-by-step flows, screens, price, strengths, and what users complain about | Help centres, user manuals, tutorial videos, terms and fee pages, demos, store reviews, forums, open-source code; local and international | The comparison below |
| **Real practice**: who does what, on which paper or spreadsheet, at which busy moments, and the words they use | Manuals, procedures, sample forms and reports, training material, studies | Flows, roles, and terms for the glossary |

For a new app, call the Skill tool with "research" so the findings stay in the repo as a cited file, and wait for it to finish. For a feature in an existing app, build on that file and research only what the feature adds.

### Compare similar apps

Pick three to five apps, with at least one from the user's country when there is one, and at least one known for doing this well. For each main feature, put them side by side:

| Aspect | Record per app |
| --- | --- |
| **Features** | What it offers here, and what it leaves out |
| **Business rules** | How it calculates, limits, rounds, charges, approves, cancels and closes; defaults, and what the customer can set. Write formulas out with a small worked number |
| **Flow** | Each step in order, who does it, what the app checks, and where it branches or waits |
| **Screens** | How the step looks and is arranged, as input for the design branch |

Then mark for each aspect where the apps agree, where they differ, and which complaints trace back to it. Agreement becomes your recommended answer. Each difference that matters becomes a question in step 2, with the variants as options: what each does, which app does it, what it gains and costs, and the one you recommend for this user. A rule from another app gives way to the law and to how the user's own business works.

Record only what a source shows. Rules are often unpublished, so write "not found" for those cells. Learn from the pattern and write this app's own wording and look.

### The design

Research what remains open in trustworthy sources: standards (W3C), public design systems, usability research, device statistics for the users' country, and well-regarded apps of the same kind. Each finding feeds a recommended answer, with its link.

### The risks

Find, research and rank the incidents, following steps 1 and 2 of [RISK-BRANCH.md](RISK-BRANCH.md). The research covers weaknesses that are common or likely in this kind of app, and it continues through the interview.

### Report back

Send the user a short summary before the first round: at most ten findings that shape this app, each in a sentence or two with its link, then what you could not find or verify. Say which findings already answer a question, so the user can correct them. Attach or link the full comparison. Start the first round right after it, in the same message when that stays readable.

Done when all three rows of the kind-of-app table have findings or a note that nothing reliable was found, every main feature has its comparison with each cell filled or marked not found, every row of [DESIGN-BRANCH.md](DESIGN-BRANCH.md) is marked settled (with where), open (with a recommendation), or not applicable, step 1 of the risk branch meets its own completion rule, and the summary has been sent.

## 2. Grill, with both branches

Call the Skill tool twice, for "grilling" and "domain-modeling". They run the interview and its records, exactly as in `/grill-with-docs`. When the product side is already settled, grill only what the comparison and the two branches leave open.

### Choices from the comparison

Ask the differences found in step 1 as choices, together with the product question they belong to. Show the variants in the user's terms, with a worked example for a calculation and a short numbered list for a flow. The user may pick one, mix them, or describe their own.

### Design branch

Add the open rows of [DESIGN-BRANCH.md](DESIGN-BRANCH.md) to the design tree. They join the same rounds as the product questions and follow the same frontier rule. When the work has no screen, say so in one line and skip this branch. The risk branch still applies.

In the first round that includes design, invite the user to upload example images or name apps they like. The invitation is optional for them: keep going on your recommendations if none arrive.

**When an image arrives, at any point**, read [REFERENCE-IMAGES.md](REFERENCE-IMAGES.md) and analyse it before the next round.

### Risk branch

Bring the incidents into the rounds, following steps 3 and 4 of [RISK-BRANCH.md](RISK-BRANCH.md). An incident reaches the frontier once the ideal flow of its feature is settled. Raise it without waiting to be asked: the user often knows only the ideal flow until someone describes the bad day.

When the user names an incident themselves, answer it, then look through the same lens for its siblings in other features.

Some controls add a screen, a step or a message. Those join the design branch.

Done when every incident has an accepted outcome.

## 3. Show it

People choose looks by seeing them. For layout, colour, type, shape and effects, call the Skill tool with "prototype" and follow its UI branch, filled with realistic content in the glossary's words. Let the user pick or mix, then settle the matching rows with what they picked.

Go straight to step 4 when `DESIGN.md` already settles the look and the feature only reuses existing patterns.

Done when no row of the design branch is open, no incident lacks an outcome, and the user has confirmed the result.

## 4. Record it

Write or update `DESIGN.md` following [DESIGN-RECORD.md](DESIGN-RECORD.md). The outcomes of the risk branch are recorded in the spec, in the next step.

## 5. Rejoin the main flow

Continue at `/to-spec`, then `/to-tickets`, then `/implement` per ticket, following `/ask-matt` for which steps apply. The user starts each one. When they ask for it in words instead of typing the command, read that skill's `SKILL.md` and follow it.

### One thread per ticket

A **thread** is one conversation with its own context window. Planning, from the first question through `/to-tickets`, stays in a single thread, so the spec and tickets build on the same thinking. After that, every ticket gets a **new thread** of its own that runs `/implement`, including its review, its pull request and the fixes that follow.

- Start a ticket when the user says to go on, and only when the tickets blocking it are merged.
- Open the thread with the ticket reference, the spec reference and the instruction to use `/implement`. The ticket and spec carry the context, so anything the new thread would have to ask about belongs in them first.
- Without a tool to open threads, ask whoever has one (in a project, the coordinator). Otherwise give the user the opening message to paste into a new thread.
- When asked to build a ticket in the planning thread or in another ticket's thread, propose a new thread and open it the same way. Build in place only if the user prefers that after hearing it.

### The design travels with the work

- **Spec**: what each screen shows and does goes under Implementation Decisions, pointing at `DESIGN.md` for the look.
- **Tickets**: each ticket builds its own screens, since tickets are vertical slices. A ticket with a screen gets acceptance criteria for its layout, its states (empty, loading, error, success) and its smallest supported width.
- **Build and review**: `DESIGN.md` is a documented standard, so `/code-review` checks the diff against it.

### The risks travel with the work

Carry every accepted outcome into the spec, the tickets and the tests, following step 5 of [RISK-BRANCH.md](RISK-BRANCH.md).
