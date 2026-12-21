# PM AI Prompts: 10 free prompts for product managers

![The PM AI Workflow Kit](cover.png)

10 AI prompts for the work product managers do every week: framing problems, writing specs, prioritizing and keeping stakeholders informed. They work with ChatGPT, Claude or Gemini. Several prompts ask the AI to check with you before guessing, and each one ends with a quick check so you know whether the answer is ready to share.

These 10 prompts are a free sample of **[The PM AI Workflow Kit](https://tsephan.gumroad.com/l/argkzd)** (40 prompts, 8 workflows, 3 ready-made chains and a quality checklist).

## Contents

- [Start here: your Context Card](#start-here-your-context-card)
- [1. Problem statement sharpener](#1-problem-statement-sharpener)
- [2. Riskiest assumption mapper](#2-riskiest-assumption-mapper)
- [3. Interview notes to insights](#3-interview-notes-to-insights)
- [4. PRD first draft from rough notes](#4-prd-first-draft-from-rough-notes)
- [5. User stories and acceptance criteria](#5-user-stories-and-acceptance-criteria)
- [6. Edge case hunter](#6-edge-case-hunter)
- [7. RICE scoring helper](#7-rice-scoring-helper)
- [8. Saying no to a stakeholder](#8-saying-no-to-a-stakeholder)
- [9. A/B test plan](#9-ab-test-plan)
- [10. Weekly update](#10-weekly-update)
- [Want the full kit?](#want-the-full-kit)

> Privacy first: only paste company information into AI tools your company has approved. Remove customer names, personal data and anything confidential before you paste.

## Start here: your Context Card

Fill this in once and paste it at the top of any chat before you use a prompt. Answers get much more specific once the AI knows your product.

```
PRODUCT CONTEXT (read this before answering)
Product: [name + one-line description]
Primary users: [who they are, segment, how many]
Problem we solve: [the job users hire us for]
Business model: [how we make money]
Stage: [discovery / early traction / scaling / mature]
North-star metric: [the one metric that matters most]
This quarter's goal: [goal + target]
Team and constraints: [team size, tech stack, deadlines, regulations]
How I like answers: [concise, bullet points, plain language, no jargon]
Rules: Do not invent numbers, quotes or facts. If information is missing, ask me or mark it as [ASSUMPTION].
```

## 1. Problem statement sharpener

**Use when:** someone hands you a feature request or a vague idea.

```
Here is a raw request: "[paste the request or idea]".
Rewrite it as a problem statement using this format:
[user] struggles to [job/goal] because [root cause], which leads to [measurable impact].
Give 3 alternative versions that frame the root cause differently.
For each, list the one question I should answer with data to know if it is true.
```

**Quality check:** does at least one version describe the problem without naming a solution?

## 2. Riskiest assumption mapper

**Use when:** you are about to commit a team to an idea.

```
Idea: [describe the idea].
List every assumption this idea depends on, grouped into: Desirability (users want it), Viability (business works), Feasibility (we can build it), Usability (users can use it).
Rate each assumption for Importance (1-5) and Evidence we have today (1-5).
Return a table sorted by highest importance and lowest evidence.
For the top 3, suggest the cheapest test I could run this week.
```

**Quality check:** change any "evidence" score the AI guessed. Only you know what evidence you have.

## 3. Interview notes to insights

**Use when:** you have a pile of interview notes and need themes.

```
Below are notes from [number] user interviews. [paste notes, with each interview labeled P1, P2...]
1. List recurring themes. For each theme: a one-line insight, how many participants mentioned it (with labels), and 1-2 short supporting quotes copied exactly from the notes.
2. List surprising or contradicting findings.
3. List open questions for the next round.
Do not invent quotes. If a theme appears in only one interview, label it as a weak signal.
```

**Quality check:** spot-check three quotes against your notes.

## 4. PRD first draft from rough notes

**Use when:** you have messy notes and need a first draft today.

```
Turn my rough notes into a PRD draft. [paste notes]
Use these sections: Problem, Goals and non-goals, Target users, Success metrics (with baseline and target), User stories, Requirements (must / should / could), Out of scope, Risks and open questions, Launch plan.
Keep it under 2 pages. Where my notes do not give enough information, write [TO DECIDE: question] instead of filling it in.
```

**Quality check:** every [TO DECIDE] item gets an owner before you share the draft.

## 5. User stories and acceptance criteria

**Use when:** engineering needs tickets.

```
Feature: [describe the feature and who it is for].
Write user stories in the format "As a [user], I want [action] so that [benefit]".
For each story, write acceptance criteria in Given / When / Then format, including at least one error or empty state.
Keep each story small enough to build in under 3 days.
```

**Quality check:** ask an engineer whether each story is small and testable.

## 6. Edge case hunter

**Use when:** your spec looks done, which is exactly when edge cases hide.

```
Here is my spec: [paste spec].
List edge cases I may have missed, grouped by: empty and first-use states, errors and timeouts, permissions and roles, data limits (very long, zero, huge numbers), offline or slow network, localization and time zones, accessibility, abuse or misuse.
For each, suggest the expected behavior in one line.
```

**Quality check:** add the relevant ones to your acceptance criteria and ignore the rest.

## 7. RICE scoring helper

**Use when:** you need to rank a list of ideas with less bias.

```
Help me score these ideas with RICE (Reach, Impact, Confidence, Effort): [paste list of ideas].
What I know: [paste any data: user counts, estimates, research].
First, ask me for any Reach or Effort numbers you need. Do not invent them.
Then return a table with each score, the final RICE score, and a one-line rationale, sorted from highest to lowest.
Finally, point out any idea where the score looks wrong for strategic reasons.
```

**Quality check:** check Confidence scores. AI tends to be too optimistic.

## 8. Saying no to a stakeholder

**Use when:** a senior person wants something that does not fit.

```
[Role, e.g. Head of Sales] asked for [request]. It does not fit our current priorities because [reason].
Write a short, respectful reply that: shows I understood the need behind the request, explains the trade-off with what we are doing now, offers an alternative or a time to revisit, and invites them to share data that could change the decision.
Tone: warm, confident, not defensive. Under 150 words.
```

**Quality check:** read it as the stakeholder. Would you feel heard?

## 9. A/B test plan

**Use when:** you are about to run an experiment.

```
I want to test: [change].
Write an experiment plan: hypothesis (if we [change], then [metric] will [direction] because [reason]), primary metric, guardrail metrics, audience and split, how long to run it, what result means ship / iterate / stop.
Tell me what information you need from me to estimate sample size, then give a simple way to calculate it.
```

**Quality check:** agree on the ship / stop rule before the test starts, not after.

## 10. Weekly update

**Use when:** every Friday.

```
Turn these notes into my weekly product update: [paste rough notes].
Format: headline (one sentence on the most important thing), progress vs. plan (on track / at risk / off track), wins, risks and what I need from readers, next week's focus.
Under 200 words. Lead with what matters most to [audience].
```

**Quality check:** if something is at risk, say so clearly. Do not soften it.

## Want the full kit?

**[The PM AI Workflow Kit](https://tsephan.gumroad.com/l/argkzd)** gives you all 40 prompts across 8 workflows (Discovery, User Research, PRDs and Specs, Prioritization, Metrics and Experiments, Stakeholder Communication, Launch, and Career Growth), plus:

- 3 ready-made chains: rough idea to reviewed PRD, interview notes to roadmap input, and a 10-minute Friday update
- An AI output quality checklist
- A worked example showing the Context Card in action
- A 21-page PDF you can copy from into Notion, Google Docs or any notes app

Pay what you want, from $9.

## License

The prompts in this repository are free to use, adapt and share under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit this repository when you share them.
