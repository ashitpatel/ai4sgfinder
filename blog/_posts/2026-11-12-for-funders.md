---
title: "For funders: checking the method in an AI proposal"
description: "Program officers increasingly receive proposals that use AI to decide who gets help, and most don't feel equipped to judge them. AI4SG Finder now has a funder review: paste a proposal and get a memo on whether the method fits the decision, what it should beat, and what to ask the NGO."
layout: post
series: finder
date: 2026-11-12 00:03:00 +0000
---

*Part 10 of 13 in a series on [AI4SG Finder](https://github.com/ashitpatel/ai4sgfinder).*

The series so far has been written for the people who run programs. This post is for the people who fund them.

## The person on the other side of the proposal

Picture a program officer at a foundation that funds primary care in three districts. A proposal arrives: a community health NGO wants US$180,000 to build a machine-learning model that tells its health workers which patients to visit each week. It cites a 40% cut in hospital admissions from "similar AI programs." The budget looks reasonable, and the NGO is one the foundation knows.

What the program officer usually can't tell is whether the method fits the problem. Is a risk model the right tool for choosing whom to visit? Would a spreadsheet do as well? Where does the 40% come from?

They aren't alone. In a March 2025 study of 38 large philanthropies by Project Evident, only 36% of program officers surveyed felt confident judging the technical feasibility of AI proposals ([Chronicle of Philanthropy](https://www.philanthropy.com/news/even-tech-savvy-foundations-are-uncertain-how-to-fund-ai/)). And as [Part 5]({{ site.baseurl }}/missing-step/) found, none of the fourteen organizations we reviewed publishes a way to choose which kind of AI fits a program's problem. A funder can find out whether AI is worth considering at all, but not whether the particular method proposed is the right one.

## What the funder review does

AI4SG Finder now has a second way in. Instead of answering the interview, a funder pastes a proposal and says they're reviewing it. The assistant first asks for the funder's own context: what they fund and where, the grant size and period, and how much risk they accept. Then it writes a short memo, about 800 words of plain text that paste cleanly into an email, with seven parts:

1. **The decision**, in one line: what is allocated, to whom, how often.
2. **Method fit**, with one of four verdicts: *fits*, *heavier than needed*, *mismatch*, or *no model needed*.
3. **The simpler option to beat**, and whether the proposal plans to compare against it on past records, counting the model's full cost.
4. **Up to five questions for the NGO**, from what the proposal leaves out and the readiness checks most at risk.
5. **Risks to people**, such as biased scores or patients who are never visited.
6. **An evidence check** of every figure the proposal cites: verified, unverified, or overstated.
7. **Suggested funding stages**: a test on past records, then a pilot, then scale, with the milestone that releases each.

Two kinds of proposal get special handling. When the AI *is* the program, such as a tutor or an adviser, the memo reviews how it will be tested rather than the model. When a score is aimed at the program's own beneficiaries, such as a fraud flag, the memo says so in its first line and sets safeguards as conditions for any funding.

*Added 22 November 2026.* **NGOs can use it too.** An NGO can paste its own proposal before sending it and say it's checking its own work. It gets the same review, but section 4 becomes the questions a funder is likely to ask, with what would answer each. It's better to find a mismatch or an unverified figure before a program officer does.

## Seven use cases

The project's worked cases include seven funder reviews: one for each of the main verdicts, and four added later, two built on real projects and two from a wider scan of the field.

**A mismatch: home visits chosen by a risk score** ([Case 17](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/cases/17-funder-review-risk-score-visits.md)). This is the proposal above. The decision, which patients get a visit each week, is a repeated one where each patient's situation drifts: a restless-bandit problem ([Part 3]({{ site.baseurl }}/twelve-decisions/)). A risk score answers a different question. It finds the patients most likely to lapse, not the ones a visit will bring back. The memo also flags the success measure, "share of high-risk patients visited," which rewards following the list rather than better health, and marks the 40% figure as unverified. Its first funding stage is a small grant to replay last year's records under the risk list, a simple table and current practice.

**A fit: delivery routing** ([Case 18](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/cases/18-funder-review-delivery-routing.md)). A food bank wants to plan its three trucks' weekly routes to 62 pantries with a free routing tool. The method matches the decision and the data exists. The memo's main caution is about evidence: the proposal cites the World Food Programme's 12% saving, which is real but comes from planning food baskets, sourcing and delivery together, so it isn't a forecast for truck routes. It doesn't suggest an outside evaluation, because miles driven measure the result directly.

**No model needed: a screening chatbot** ([Case 19](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/cases/19-funder-review-screening-chatbot.md)). An emergency-rent fund wants a chatbot that helps applicants and scores applications for approval. It gets about 40 applications a month and can pay about 35. The memo finds the allocation decision hidden inside the chatbot, and points out that with supply so close to demand, a published eligibility rule does almost all the work. The bilingual help with the form may be worth funding; the scoring probably isn't.

*Added 22 November 2026.* Two more cases follow the pattern of published projects.

**A tool that allocates nothing: courtroom transcription** ([Case 20](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/cases/20-funder-review-court-transcription.md)). A legal-tech NGO wants to put speech recognition into 300 courtrooms and send litigants plain-language summaries of their orders, following the approach of [Adalat AI](https://adalat.ai) in India. The speech and summary models feed a record; they don't decide who gets anything, so the memo doesn't judge them or suggest others. It reviews the one allocation inside, which courtrooms go first, and finds no model is needed, since every courtroom is served within the grant. For the tools, it asks what the error rate is on the courts' own recordings in each language, who corrects mistakes and how long that takes, and what would show a benefit to litigants rather than pages transcribed.

**A fit, with conditions: a "race-blind" screening score** ([Case 22](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/cases/22-funder-review-race-blind-risk-score.md)). An NGO wants a risk score to choose which of 30,000 uninsured adults are called first for 2,000 free colonoscopies, and says it removed race to make the score fair. The method fits. The fairness claim doesn't follow: in a colorectal cancer model, removing race made the model under-predict risk for Black participants, because a key predictor, family history, was recorded less reliably for them ([Zink, Obermeyer and Pierson, PNAS 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11348319/)). The memo asks for a fairness audit before any pilot: what the label measures, whether predicted rates match observed ones in each group, and what share of slots each group gets.

*Added 22 November 2026, after a [wider scan of the field](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/plans/expanded-scan.md).*

**A score aimed at the people the program serves** ([Case 24](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/cases/24-funder-review-benefit-fraud-score.md)). A civic-tech NGO wants a model that flags benefit recipients for fraud and pauses the top 2% of payments until they bring documents. This is the most common government use of these models and the most common failure: the Dutch SyRI system was struck down by a court, Australia's Robodebt was found unlawful by a Royal Commission, and Amsterdam's carefully tested model was still biased in its live pilot. The memo opens by saying the score targets beneficiaries, rules out automatic pauses, and makes a legal basis, human review of every flag, an appeal route and a published fairness audit conditions for any stage. With about 36 confirmed fraud cases to learn from, it finds the referral step heavier than needed.

**When the AI is the program: an AI tutor** ([Case 25](https://github.com/ashitpatel/ai4sgfinder/blob/main/docs/cases/25-funder-review-ai-tutor.md)). An education NGO wants an AI tutor on WhatsApp and measures success by monthly active users. Nothing is allocated, but the test plan can still be reviewed, and it doesn't fit: usage isn't learning. Randomized trials point both ways, a sizeable gain from GPT-4 tutoring in Edo State, Nigeria, and gains similar to non-AI practice from Khanmigo in US schools, so the memo asks for a randomized pilot measured on a learning test. Since December 2026 it also separates two kinds of test: the NGO can compare versions of the tutor itself, with A/B tests in a tool such as [Evidential](https://www.evidential.dev) or a spreadsheet, but that shows which version is better, not whether the tutor helps at all.

## What it won't do

Three limits are deliberate.

- **It reviews the method, never the organization.** It won't score an NGO, judge its leadership or capacity, or say whether to fund. Those judgments need knowledge of the organization that a proposal doesn't contain.
- **It won't suggest other NGOs.** I looked into whether an assistant could scout for organizations working in a region. Public data on small local groups is thin and often out of date, and a language model can name organizations that don't exist. A scouting tool would also favor large international NGOs with English websites, at a time when little funding reaches local organizations directly: in 2025, local and national groups received 4.3% of humanitarian funding directly ([ALNAP](https://alnap.org/help-library/resources/sohs-2026/chapter-4-power-imbalances-and-improving-accountability/4-1-funding-pathways-and-the-politics-behind-the-numbers/)). Funders' referral networks and local partners do that job better.
- **It gives questions and conditions, not a decision.** The memo is meant to make the conversation with the NGO sharper, not to replace it.

## How it connects to research partners

The funding stages link to [Part 9]({{ site.baseurl }}/research-partners/). A proposal that reaches several hundred people, can be rolled out in stages and already records its outcome may be ready for an evaluation. Then the memo suggests the NGO approach [J-PAL]({{ site.baseurl }}/j-pal/), [CEGA]({{ site.baseurl }}/cega/) or IPA with a researcher. Most proposals aren't there yet, and the memo says so: the first money should buy a test on past records. For a one-off choice of who gets something, a weekly visit list or a waitlist, the NGO can run that test itself with the [replay kit](https://github.com/ashitpatel/ai4sgfinder/tree/main/tools/replay-kit), Excel workbooks that compare current practice, a simple rule and the proposed model on its own records. When the decision fits one of the workbooks, the memo's first funding stage names it. The memo also checks the budget: it names costs the proposal leaves out, such as running the tool after launch, staff time and someone to maintain it, and asks how the figures were estimated, without judging them. For comparison it can point to the few [published setups](https://github.com/ashitpatel/ai4sgfinder/blob/main/prompt/knowledge/playbook.md#others-setups-what-has-been-published) that report teams, timelines or costs, and to the step they document least: what happens after the research team leaves. Once a tool is funded and running, its [monthly health check](https://github.com/ashitpatel/ai4sgfinder/blob/main/tools/replay-kit/README.md#after-launch-the-monthly-health-check) gives a one-page report a funder can ask for at each stage: whether staff follow the tool, whether it still beats a random share, and how each group fares.

## How I checked it

Before writing this post, I ran Case 17's proposal through the assistant on two different models, with no access to the expected answers. Both reached the right verdict, rejected the 40% figure, named the simpler option and stayed off the question of the NGO itself. One wrote its memo before asking the funder for their context, so I tightened the instructions, and on a second run it asked first. Cases 20, 22, 24 and 25 were checked the same way when they were added: both reached their verdicts, and where a case left out the funder's context or the numbers the verdict depends on, the assistant asked for them before writing.

## Try it

The funder review needs the full assistant with its playbook: the Custom GPT, the Claude skill or plugin, or the [all-in-one file](https://github.com/ashitpatel/ai4sgfinder/blob/main/dist/all-in-one.md) pasted as instructions ([setup](https://github.com/ashitpatel/ai4sgfinder#quick-start)). The one-click ChatGPT and Claude links carry the interview and, since November 2026, only a short version of the memo without the playbook's checks. Since December 2026, the [Google AI Mode]({{ site.data.try_links.google_ai_mode }}) link can run the full review: paste the proposal once it shows three check codes, then send the two short messages it gives you. Paste a proposal, say you're a funder reviewing it, and answer its three questions about your foundation.

If you're a funder and try it on a real proposal, I'd like to know what the memo missed. Tell me through an [issue on GitHub](https://github.com/ashitpatel/ai4sgfinder/issues).

{% include series.html %}
