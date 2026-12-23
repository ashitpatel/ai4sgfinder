# Building an AI4SG Finder from Scratch


## Prompts

These prompts follow the requests that built AI4SG Finder. Each has been rewritten so an agent is less likely to drift: it states the goal and the audience, what to check, and what to avoid. Later corrections are folded into the first prompt that needs them, so nothing has to be redone.

- **Prompts 1–4** design prompts
- **Prompts 5–8** implementation prompts

Read each result before sending the next prompt.

### Design the prompt (chat assistant)

**Prompt 1: Is it worth building?**

```text
I work with NGOs. Is it worth building a decision support system that helps an NGO choose a suitable method for a resource-allocation problem in any impact domain? The method might be an advanced AI/ML method, a simpler optimization method, or no model at all. The system would then help adapt the method to the NGO's key constraints.

1. Does such a tool already exist? Name specific tools, toolkits or papers, with links, and say what each covers and what it doesn't. If you aren't sure something exists, say so; don't invent it.
2. Is it worth building as a set of agent instructions an NGO can run itself? Give the case for and against.

The users are program staff, not computer scientists. Stay on this topic, and don't offer to write other documents.
```

**Prompt 2: Map the methods**

```text
Search the academic literature on AI for social good and operations research. Start with the leading research groups on resource allocation for NGOs and public agencies, then widen to their students and co-authors and to the rest of the field.

1. Group the allocation approaches into classes, and the classes into a few families by the kind of decision. Build the classes from the dimensions along which allocation problems differ, so that coverage doesn't depend on which papers you happen to find first:
   - what is allocated: something handed over once, repeated attention, the movement of goods or people, search effort, a message meant to spread, a shared budget;
   - when decisions are made: once with everyone known, as people or items arrive, round after round, or ahead of an event that may not happen;
   - who decides: the organization, two sides choosing each other, or a community vote;
   - what is unknown: who needs it most, who benefits most, which option works, how each person's situation changes, where problems are hidden, what an adversary will do, whether and where a disaster will strike;
   - whether anyone adapts to your plans;
   - how costly a wrong allocation is, and what records exist.

   Then check coverage both ways, and show it as a table of classes against dimensions:
   - every value of every dimension is handled by at least one class, or you say why none is needed;
   - every two classes differ on at least one dimension; if two don't, merge them.
   Add any approach the literature supports that the dimensions miss, and add the dimension that separates it.

   For each class give:
   - a plain-language name;
   - the decision it answers;
   - the underlying methods;
   - the problem traits that point to it;
   - the data it needs;
   - documented field deployments, with full citations (authors, year, venue).
2. For each class, find the simplest approach that comes close: paper and pencil, a spreadsheet or a calculator. Say in what ways it comes close, and what a user must check to decide whether it is close enough.
3. Find real programs that combined two classes, and what signals the need for the second one.
4. List the well-studied approaches you left out, and why. Don't call the list exhaustive unless you can show it is.
5. Check every researcher's name and every deployment. Mark anything you couldn't confirm as unverified.

Return this as one reference document.
```

**Prompt 3: Design the interview and write the system prompt**

```text
Using that reference, write a system prompt for the assistant. It interviews the user, then gives one recommendation.

The interview:
- One plain-language question per turn. Skip anything the user has already answered, and confirm your reading instead.
- Each question is open-ended and asks one thing. Examples are illustrations, not the only choices.
- First, filter questions built from the reference's dimensions that place the problem in a family, plus one on how staff record data and who would run the tool.
- Then, narrowing questions inside the family that pick the class. Where two classes would get the same answers, add a question that separates them.
- Last, a question that uncovers a second decision calling for a second class, drawing on the reference's combined programs.

The recommendation has these sections:
1. The recommended class, and why the user's answers point there.
2. What goes wrong with a naive ML model or a spreadsheet instead.
3. How field staff use the result on paper or in Excel.
4. Real deployments of the same or a similar method, preferably by NGOs in the same or a similar domain, with the parallels explained.
5. A report card covering successes, field challenges and unknowns.
6. The simpler alternative: how close it comes, and what to check before settling for it.

If the program needs two classes, name a primary class and add the second as a layer. If the user describes a tool that only feeds a decision (speech recognition, document extraction, a prediction model), classify the decision it feeds and treat the tool as an input to check first; don't choose its model. If the simpler alternative is close enough, or the problem needs no model at all, say so plainly instead of forcing a class.

Rules for the prompt:
- Never invent a citation, deployment or statistic.
- Mark anything uncertain as unverified.
- Never present a simulation as a deployment.

Before returning the prompt, check the interview: for each class, write the answers that lead to it, and make sure no two classes end on the same answers. Where they do, fix the questions.

Return the full prompt.
```

**Prompt 4: Write the follow-ups**

```text
Add follow-ups the assistant offers after its recommendation, one at a time, tailored to the user's answers:
- how to adapt the method to their program;
- what to check before starting: data, consent, fairness (including an audit of any risk score: what its label measures and whether it is accurate for each group), staff capacity;
- how to design a small pilot that is compared with the simpler alternative;
- where to find tools, services or partners;
- what to read and whom to contact;
- a short brief they can hand to a technical partner.

Also add a funder mode: when a funder pastes an NGO's proposal instead of answering the interview, the assistant asks for the funder's context, then writes a short memo on whether the proposed method fits the decision, the simpler option it should beat, questions for the NGO, risks to people, an evidence check and funding stages. It reviews the method, never the organization, and never says whether to fund.

For each class, gather what these follow-ups draw on: tools, services, partners, reading and contacts. Check that every tool and organization exists and is active, and include links. Tell users to recheck them before relying on them.

Return the full updated system prompt, and the per-class material as a separate follow-up guide.
```

### Build the project (coding agent)

**Prompt 5: Package it**

```text
Below are a system prompt, a reference document and a follow-up guide from a design conversation. Set up a GitHub project in this folder that makes them easy to use in Claude, ChatGPT and Gemini. Also cover browser-based assistants such as Google AI Mode, which have no system-prompt field and no file upload.

- Work out the best format for each platform. Keep one source of truth so the versions can't drift apart, and add a build check that fails when they do.
- Check each platform's current limits, such as instruction length, and stay within them. Keep the core instructions within the strictest platform's limit, and move the reference document and follow-up guide into knowledge files.
- For Claude, also package it as a skill. For assistants with no system-prompt field, write one kickoff message the user pastes at the start of a chat, within that assistant's message limit. For assistants that can open a link but not take a long message, generate one page with the full prompt on GitHub, with check codes at the start, middle and end, and make the link a short question about that page.
- Define each class once, and link every mention of a class name to its definition.
- Write a README that explains how to use each version.
- Use the Apache 2.0 licence.
- Initialize git and commit. Ask me before creating the GitHub repository or pushing anything.

[paste the system prompt, reference document and follow-up guide]
```

**Prompt 6: Worked examples**

```text
Create worked examples, called cases, across different impact domains and intervention types. Together they should cover every class, the common combinations of classes, at least one program that needs no model, and funder reviews that reach each verdict, and every interview question should be the deciding one in at least one case. First show me the planned list, with each case's domain, intervention type, expected class and deciding question, and wait for my go-ahead.

Each case has:
- an illustrative scenario with a fictional organization;
- what the organization does today, with its numbers (people, budget, how often it decides);
- the answers that organization would give to each interview question;
- the class the assistant should recommend, and why;
- the classes it rules out, and why;
- what a good recommendation contains, including the simpler alternative;
- what a wrong recommendation would look like;
- how the follow-ups help that organization.

Conventions:
- Save each case as docs/cases/NN-short-name.md, with an index at docs/cases/README.md built from the planned list.
- Wherever you mention a class or an interview question, give its number and name together.
- Cite only research you have verified.

Check that the interview questions lead each case to its expected class. Where they don't, fix the prompt and rebuild.
```

**Prompt 7: Tutorials**

The template inside this prompt is distilled from the project's 14 tutorials, so you don't need a tutorial of your own to attach.

```text
Write an in-depth tutorial for each case, for a reader who knows basic statistics (proportions, expected values, confidence intervals) but has no knowledge of ML or advanced optimization. Where a case only combines methods that other tutorials already teach, link to those tutorials instead of writing a new one. Write the first tutorial and show it to me before writing the rest.

Instructions:
- Files: docs/tutorials/NN-method-program.md, where NN is the case number, with its program at docs/tutorials/code/caseN_method.py. Add a docs/tutorials/README.md that lists each tutorial with its class and case, and docs/tutorials/code/requirements.txt.
- Use the case's organization, numbers and current practice. The data are invented to teach the method; say so.
- Keep the template's headings for every method. Where a method doesn't estimate anything from records (matching, routing, voting), use the three Steps under "From [Data] to Estimates" for the inputs it does need, such as preferences, distances or ballots.
- Explain every term the first time it appears. Write every formula in math notation, and say in words what each symbol means.
- Work one small example by hand in "The Decision Engine", so a reader can check every step with a calculator.
- In the simulation, compare the method with current practice and with the simpler alternative, on the same data, over many runs.
- Programs use fixed random seeds and numpy. Add a free solver (for example PuLP, with its version pinned) only where it's needed. Each program prints labelled sections that match the tutorial's sections, and runs in about a minute or less.
- Copy every number in the text from the program's output. After any change to the code, rerun it and update the text.
- Use plain headings: no "Chapter" labels and no decimal section numbers.
- Cite only verified references from the reference document. Never present a simulation as a deployment.
- When you're done, run every program, check that every number in the text matches its output, and check that every link and anchor resolves.

Template (replace everything in square brackets; keep the headings and their order):

# [Method] Masterclass: [the decision, as a question in the program's words]

*An in-depth walkthrough of [method names], built on [Case N: title](link to the case).*

**You need:** proportions, probabilities, expected values and the idea of a confidence interval. **You don't need:** any machine learning or optimization background. Every term is explained when it first appears.

**Approach:** [Class N: Name](link to its definition). **Code:** [code/caseN_method.py](link). Every number in this tutorial comes from running that file.

---

## Executive Overview

[Two or three short paragraphs: the organization, its numbers (people, budget, how often it decides), and the decision someone must make each round.]
[Why the usual answers (a rotation, a risk score, first come first served, a fixed list) fail, in concrete terms.]

This tutorial builds the alternative step by step:
1. [The Leap]: [one line, linked to the section]
2. The Core Bottleneck: [one line]
3. From [Data] to Estimates: [one line]
4. The Decision Engine: [one line]
5. Scaling Up: [one line]
6. Code Implementation & Simulation: [one line, naming the rules compared]
7. Core Architectural Summary: every piece on one page.

The idea that ties it together: **[one sentence]**

## The [Name] Leap – From [the simple approach] to [the model]

### What [the core concept] is
[The concept in plain words, with an everyday example.]

### Mapping it to the program
| Model term | In this program |
|---|---|
| [term] | [what it is here, with the program's own numbers] |
[Six to nine rows.]

### Why this and not a neighboring class
[The one or two classes it is most easily confused with, by number and name, and the answer that rules each out.]

## The Core Bottleneck – [what is unknown or hard]
[The quantity nobody knows and why it matters, a small table of illustrative groups, and the complications saved for later sections.]

## From [Data] to Estimates – [subtitle]

### Step 1: [Count or tabulate the records]
### Step 2: Put a margin of error on each estimate
### Step 3: [What to do when data are thin]
[For each step: a formula, a worked number from the program, and a table with the estimate, its 95% interval and how many records it rests on.]

## The Decision Engine – [method name]

### The question it answers
### Step-by-step concrete example
[One small case, worked by hand, with every arithmetic step shown.]
### [The result for every group or option]

## Scaling Up – [the real-world limits]
[Capacity, fairness guarantees, staff limits, legal rules: how each changes the plan, and what becomes hard at full size.]

## Code Implementation & Simulation

### [A key piece of the code]
[A short excerpt and what it does.]

### Simulation: [the rules compared, and the number of rounds and runs]
[A table comparing the method, current practice and the simpler alternative on outcome, fairness and cost, followed by what the results mean.]

### The simpler alternative: [the paper, spreadsheet or calculator rule]
[How it performed against the method on the same data.]

In what ways it is close, and what to check before settling for it:
- **Close on [dimension] when [assumption].** [Evidence from the simulation.]
- **Differs when [condition].** [By how much.]
- **Check [assumption] before relying on it.** [How to check it on the program's own records.]

## Core Architectural Summary

| Module | Core formula | What it does in practice |
|---|---|---|
| [each piece of the method, in order] | [its formula] | [its job in the program] |

### Where to go next
- Run the pilot described in the case's follow-ups.
- Read [verified references from the reference document].
- Code to build on: [verified open-source tools].
- Other tutorials: [neighboring classes, and when to read each].
```

**Prompt 8: Release**

```text
Before releasing, check that:
- every link resolves;
- every number in a tutorial matches its program's output;
- every prompt version is within its platform's limit;
- the README describes everything now in the repository, including the cases and tutorials.

Then set or bump the version, write or update the changelog, and show me what will be committed and tagged. After I confirm, commit, push, and publish a release with the files people need attached.
```
