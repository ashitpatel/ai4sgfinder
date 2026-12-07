---
title: "When the AI is the program: testing it with the Generative AI Evaluation Playbook"
description: "Many nonprofit AI projects allocate nothing: the AI is the program, a tutor or an adviser. A playbook from CGD, IDinsight and The Agency Fund sets out how to test one, in four levels. Here is what it says, how it fits with choosing a method, and what changed in AI4SG Finder because of it."
layout: post
series: finder
---

*Part 13 of 13 in a series on [AI4SG Finder](https://github.com/ashitpatel/ai4sgfinder).*

This series is about decisions: who gets the visit, the well, the patrol or the place. But much of the AI that nonprofits build decides nothing of the kind. A tutor on WhatsApp, a coach for health workers or a farm adviser *is* the program. Nothing is allocated, so none of the finder's twelve classes applies.

The finder has said what to ask about such a tool: does it support a worker or replace one, when does a person take over, and which outcome, not usage, will show it works ([taxonomy, Section 7](https://github.com/ashitpatel/ai4sgfinder/blob/main/prompt/knowledge/taxonomy.md#when-the-ai-is-the-intervention)). It had much less to say about *how* to find out. A guide published this year fills that gap, and the finder now points to it.

## What the playbook is

The [*Generative AI Evaluation Playbook for the Development Sector*](https://eval.playbook.org.ai/) grew out of a technical working group of more than 30 experts. The Center for Global Development (CGD) convened it, and IDinsight interviewed nonprofits building or deploying generative AI. The working group's version came out in March 2026. The online version is a living guide, maintained by a steering committee from CGD, IDinsight and The Agency Fund. It takes contributions through a form on every page, by email or on GitHub, and aims for a new version each quarter.

It is written for two readers: teams who build and run the product, and funders and policymakers who decide what to back. It covers generative AI products only. Its FAQ says predictive AI is not currently covered, though later versions may cover it.

## Four levels, in order

The playbook's core is four levels of evaluation, each with a guiding question and a *minimum viable evaluation*: the least a team should do before moving on.

1. **Model: does the AI system work as intended?** This means the whole pipeline, not only the language model: speech recognition and translation on the way in, the prompt and any documents it draws on, and the checks on the way out. The minimum is a "golden dataset" of at least 30–50 real interactions, two or three rubrics for a good answer, at least one of them on safety, and pass marks agreed before launch. Experts review the answers each time the system changes.
2. **Product: do people start and keep using it?** Instrument the product so that use is recorded automatically. Track activation (used once) and retention (used again), talk to users about the gaps, and test improvements with A/B tests.
3. **User: does it change what people know, feel or do?** Choose one or two outcomes tied to the program's theory of change, plus at least one early warning of harm, such as over-reliance or disengagement. Pair a measure from the product's own records with a self-report of three items or fewer, and check both against something outside the product, such as a focus group or offline data.
4. **Impact: do people with access to it end up better off?** That means a comparison group, a sample large enough to see the effect in key subgroups such as women and men, and a frozen version of the product while it is tested. The playbook's advice on the comparison is practical: compare with what would really happen otherwise. If delivering the same help through people would cost too much to scale, compare the AI with no help, not with people.

The levels are a progression, not a strict sequence: teams can work on the first three together, and a drop in use can send them back to the first. The playbook is also clear that an impact evaluation should wait until the earlier levels hold.

It adds pages on who should lead each level (engineers the first, product managers the second, user researchers the third, social scientists the fourth, with domain experts throughout), on the data a team needs, and five case studies, from Audere, Tabiya, Girl Effect, Digital Green and Taleemabad.

## Usage is not impact

The most useful idea in the playbook for funders and boards is what it calls the *engagement trap*. A commercial app wants time on the device. A development app wants people to reach their goal, sometimes quickly: a short exchange that gets a mother to the clinic is a success. So the playbook pairs every engagement measure with a negative one, such as over-reliance or repeated confusion.

The evidence shows why level 2 is not enough. Generative AI tutoring after school in Edo State, Nigeria, raised English scores by 0.23 standard deviations in a six-week randomized trial (De Simone et al., 2025). A two-year trial of Khanmigo in 18 US middle schools found gains about the same as Khan Academy practice without AI (Oreopoulos & Low, 2026). In Kenyan clinics, an AI copilot cut diagnostic errors in an observational study, but a randomized trial found no significant difference in treatment failure (Agweyu et al., 2026). A tool can be popular and still change little; the only way to know is to measure the outcome.

## For funders: fifteen questions

The playbook's [resources for funders](https://eval.playbook.org.ai/additional-resources/resources-for-funders) turn the four levels into fifteen questions, three per level plus three on the team. For each, it gives an example of a well-developed answer and an underdeveloped one. It is careful about what the answers mean: weak evaluation practice is not a reason to decline a grant, but it is something to fix before the product is called impactful or bought at scale.

The finder's [funder review](https://github.com/ashitpatel/ai4sgfinder/blob/main/prompt/knowledge/playbook.md#funder-review-checking-a-proposal) asks a different question: does the method fit the decision? ([Part 10]({{ site.baseurl }}/for-funders/) explains it.) The two fit together. When a proposal's AI is the program, the finder's memo now names which of the four levels the plan covers and points to the fifteen questions for the rest.

## Where it fits with the finder

[Part 5]({{ site.baseurl }}/missing-step/) laid out the path a program takes: choose a method, build it, fund it, evaluate it. The finder covers *choose*. The playbook covers *evaluate*, for one kind of tool, and helps with *fund*. Each one's scope note points at the other: the playbook leaves out predictive AI, and the finder doesn't choose or judge language models.

Many real programs need both. A farm adviser on WhatsApp is the program, but it also flags farms for a scarce officer visit, and which farms get the visit is an allocation. The new [Case 26](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/cases/26-farm-adviser-escalation-visits.md) works through it: the visits are risk-based inspection (Class 12), the adviser's photo flag is an input to check against two seasons of visit reports, and the adviser itself is tested at the playbook's four levels.

## What changed in the finder

Release 1.13.0 brings the playbook into the finder in five places:
- **When the AI is the program,** the finder names the four levels and the two most useful minimum checks, and says to test the answers before any trial of outcomes.
- **The funder review's verdicts** are sharper for these proposals. A plan *fits* when the answers are checked on the program's own users and an outcome is compared. It is *heavier than needed* when a large impact trial comes first. It is a *mismatch* when success is counted in users or messages.
- **For a tool that allocates,** pilot design now uses the same four levels: the replay on past records, whether staff follow the list, the first outcome the decision should move, and the impact. Funders who use the playbook will see the same steps.
- **For a tool built on a language or speech model** that feeds a decision, such as transcription or a chatbot's flag, the finder points to the playbook's model level for measuring its errors on the program's own data.
- **An evaluation hand-off.** After the recommendation, the finder offers a prompt filled in from your answers, to paste into an assistant that has the playbook.

## Using the playbook with an AI assistant

The playbook is long, about 45,000 words, and its authors have made it easy to use with an assistant. There is a [Claude skill, a NotebookLM setup and a Gemini Gem](https://eval.playbook.org.ai/additional-resources/using-the-playbook-with-ai-tools), and the whole text is available as [one file](https://eval.playbook.org.ai/llms-full.txt). NotebookLM is the best choice if you want answers that stay within the playbook, since it answers only from its sources and shows the passage each answer came from.

The finder's [hand-off](https://github.com/ashitpatel/ai4sgfinder/blob/main/prompt/knowledge/playbook.md#evaluation-hand-off-when-the-ai-is-the-program) adds the part those setups don't have: your program's facts and a way through them. It describes the product, the outcome and the evidence you have at each level, marking what isn't known yet. It asks the assistant to use only the playbook, cite a section for every point, take the levels in order, and end with the next minimum check to run. The finder doesn't run that guide itself or copy the playbook's text. The playbook belongs to its authors, and they update it every quarter.

## Limits

- The playbook covers generative AI products only. For a prediction model or an optimization that decides who gets help, start with the finder.
- It is a guide, not an evaluator. Level 4 still needs researchers who can design and analyse a trial, and the playbook says so.
- An assistant told to use only the playbook will mostly do so, but not always. Asking for a section behind every point makes drift easy to spot; check anything that matters against the playbook itself.

If the finder or the hand-off gets your case wrong, tell me through the [issue form](https://github.com/ashitpatel/ai4sgfinder/issues/new?template=wrong-answer.yml). For the playbook itself, its authors take feedback on every page.

{% include series.html %}
