# Where AI4SG Finder Fits

Many organizations help NGOs and governments use AI for social good. They evaluate AI tools, fund nonprofits to build them, advise and train, or build solutions with partners. This page compares fourteen of them with AI4SG Finder, using what each one says on its own website.

**In short:** none of the fourteen publishes a tool for choosing which kind of AI method fits a program's problem. Their closest material does one of five things:

- asks whether AI is needed at all;
- helps choose among large language models (LLMs), or asks applicants to justify generative AI without saying how to compare it with other methods;
- catalogues kinds of AI use for inspiration, without saying which fits a given problem;
- sets out a project process, from scoping to deployment, that leaves the choice of method to the team;
- lists the risks of one kind of AI tool.

Optimization, the family of methods for allocating something scarce, is also nearly absent: a handful of projects name it, and no guidance or catalogue treats it as a category.

AI4SG Finder covers the step before building, funding or evaluating: it helps one program work out what kind of decision it faces and which family of methods fits, including when no model is needed. For funders, its [funder review](../prompt/knowledge/playbook.md#funder-review-checking-a-proposal) checks whether a proposal's method fits the decision; the closest counterparts below are Fast Forward's AI Proposal Assessment and Google.org's AI Readiness Playbook for Funders, which ask whether AI is the right intervention but don't compare method families. It complements these organizations rather than competing with them.

## How the organizations were chosen

The comparison follows the path a program takes from an idea to a tested tool:

1. **Choose** the method. This is where AI4SG Finder fits.
2. **Build** it, with a technical partner.
3. **Fund** it, through a grant or accelerator.
4. **Evaluate** it, to learn whether it works.

Around these, advisors and capacity builders help organizations get ready for AI.

We chose well-known organizations in each role that publish their projects or guidance, so their work can be checked. This is a sample, not a census. Other well-known organizations, such as Innovations for Poverty Action and Microsoft's AI for Good Lab, were not checked. IDinsight's work appears through a shared guide added in December 2026 ([below](#added-december-2026-the-generative-ai-evaluation-playbook)).

**Not compared:** providers of AI models and infrastructure, such as [AI4Bharat](https://ai4bharat.iitm.ac.in/) and [BharatGen](https://bharatgen.com/), which build open language, speech and vision models for others to build on. They supply building blocks rather than help programs choose a method, so comparing them on that would be unfair.

## How this was checked

Each claim comes from the organization's own website or a file it hosts, read in November 2026. Programs change, so check the linked pages for current details.

Counts by kind of AI follow each organization's own project descriptions. **Named** means the organization states the technique. **Inferred** means our reading of what it describes, for example a "chatbot" counted as generative AI when no model is named. Where a list was long, we counted a defined part of it, and say which.

## Evaluators

| Organization | What it does, by kind of AI | Closest thing to method-choice guidance |
|---|---|---|
| **J-PAL**, [Project AI Evidence](https://www.povertyactionlab.org/initiative/project-ai-evidence-paie) | Identifies, evaluates and scales AI applications for social good. Its [16 funded projects](https://www.povertyactionlab.org/initiative-projects/38) (2025–26): 6 predictive, 5 generative/LLM, 2 recommender or matching, 1 optimization (teacher placement in Rwanda), 1 computer vision, 1 speech. The technique is named for 9 and inferred for 7. | The [AI Evidence Playbook](https://www.povertyactionlab.org/ai-evidence-playbook) (February 2026) is organized by six outcome pathways, such as targeting and needs prediction. It asks whether AI is the right tool compared with a simple rule or more staff (printed p. 38), but does not compare kinds of AI method for a problem. |
| **CEGA**, [Targeting Aid Better](https://cega.berkeley.edu/initiative/targeting/) | In [Togo's Novissi cash transfers](https://cega.berkeley.edu/collection/ai-assisted-cash-transfers-togo/), machine learning on satellite and phone data predicted household wealth, with 42% better targeting precision than naive geographic targeting of the 100 poorest cantons. Its [AI and data science work](https://cega.berkeley.edu/data-science-for-development/) also covers evaluating AI-supported interventions, privacy, responsible-AI advice and AI4GD trainings. | None found. The nearest items are tutorials on specific methods ([Geo4Dev](https://cega.berkeley.edu/article/introducing-cegas-geo4dev-tutorials/)) and a governance brief on explainable AI in targeting. |

### Added December 2026: the Generative AI Evaluation Playbook

This is a shared guide, not one organization's projects, so it is not among the fourteen or in the counts below. Read on 2026-12-07.

| Guide | What it covers | Closest thing to method-choice guidance |
|---|---|---|
| **[Generative AI Evaluation Playbook for the Development Sector](https://eval.playbook.org.ai/)**, maintained by a Steering Committee from the Center for Global Development, IDinsight and The Agency Fund | How to evaluate a generative AI product, such as a tutor or a farm adviser, at four levels: the model (answers checked against a "golden dataset" with expert rubrics), the product (whether people start and keep using it), the user (whether it changes what they know, feel or do) and the impact (outcomes against a comparison). Each level has a minimum viable evaluation, and [15 questions for funders](https://eval.playbook.org.ai/additional-resources/resources-for-funders) assess an applicant's evaluation maturity. A working group convened by CGD first published it in March 2026; it is updated quarterly, and it is packaged for AI assistants as a Claude skill and for NotebookLM. | None, by design: it assumes the generative AI product has been chosen, and [its FAQ](https://eval.playbook.org.ai/additional-resources/frequently-asked-questions) says it doesn't currently cover predictive AI. It is the closest match to the Finder's guidance for [when the AI is the intervention](../prompt/knowledge/taxonomy.md#when-the-ai-is-the-intervention), which now points to it. |

## Funders and accelerators

| Organization | What it does, by kind of AI | Closest thing to method-choice guidance |
|---|---|---|
| **Fast Forward**, [2025 Accelerator cohort](https://www.ffwd.org/blog/meet-the-2025-accelerator-cohort) | 10 tech nonprofits, 7 of them AI-powered: 2 generative/LLM (case-plan drafting and a chatbot, both inferred), 2 computer vision (mosquito surveillance and eye screening, both inferred), 2 with the technique not stated, and 1 AI governance research project. | The [Playbook on AI-powered nonprofits](https://www.ffwd.org/blog/the-playbook-on-ai-powered-nonprofits) covers choosing among off-the-shelf LLMs and whether to fine-tune. The [AI Proposal Assessment](https://www.ffwd.org/ai-proposal-assessment) asks funders whether AI is the right intervention. Neither compares method families or covers optimization. |
| **Google.org**, [Accelerator: Generative AI](https://blog.google/company-news/outreach-and-initiatives/google-org/google-generative-ai-accelerator-nonprofits/) | The 2024 accelerator supported 21 nonprofits building generative AI applications, such as IDinsight's answers to maternal-health questions in South Africa. Google.org also runs programs that are not generative-AI specific, such as [Impact Challenge: AI for Science](https://www.google.org/impact-challenges/ai-science/). | The [accelerator application](https://impactchallenge.withgoogle.com/site/static/genaiaccelerator/downloads/application.pdf) asks applicants why generative AI beats alternative approaches, without guidance on comparing them. The [AI Readiness Playbook for Funders](https://www.google.org/ai-playbook-for-funders/) distinguishes generative from predictive AI only to set due-diligence questions. |
| **Patrick J. McGovern Foundation**, [grants](https://www.mcgovern.org/grants/) | Funds AI and data for the public good: 890 grants listed from 2017 to 2026. Of the 19 dated 2026, 9 fund data infrastructure or capacity rather than AI, 3 generative/LLM, 3 predictive, 2 recommendation or matching, 2 other; none names a specific algorithm. Across all years, a few grants name optimization or matching, such as HelpMum's AI-driven vaccine optimizer (2022). | Its [Learning Hub](https://www.mcgovern.org/learning-hub/) has a problem-definition course that asks whether AI is the right path, and an AI use-case library tagged with 12 kinds of use, such as prediction, detection and recommendation. The library is a catalogue for inspiration, not a guide to choosing, and has no optimization or allocation category. Its model-development module was not yet written. |
| **The/Nudge**, [Pragati: AI for Impact](https://thedelta.org.in/pragati/) | Run by the^delta, the social-entrepreneurship arm of AIC NCore, an incubator hosted by The/Nudge, with Meta's AI for Impact initiative. It gives Indian nonprofits grants, mentoring, workshops and cloud credits to build open-source AI from an existing prototype. [2026 cohort](https://thedelta.org.in/wp-content/uploads/2026/05/Pragati-AI-for-Impact-Cohort-Book.pdf), 8 organizations: 5 generative/LLM (3 named, 2 inferred), 1 speech recognition, 2 technique not stated. [2025 cohort](https://thedelta.org.in/wp-content/uploads/2025/12/Pragati-AI-for-Impact-Cohort-Book-with-images.pdf), 9 organizations: mostly chatbots and voice assistants, plus 2 computer vision. | The proposal format asks why AI is a need rather than a nice-to-have. It does not compare methods. |

## Advisors and capacity builders

| Organization | What it does, by kind of AI | Closest thing to method-choice guidance |
|---|---|---|
| **NetHope**, [AI Lighthouse](https://nethope.org/programs/discover-the-ai-lighthouse-your-guide-to-responsible-purpose-driven-ai-specifically-for-nonprofits/) | A network of more than 60 international nonprofits. It convenes, trains and publishes toolkits; it does not fund or build. Of the 14 AI case studies in its Lighthouse whose method can be told: 5 predictive (such as displacement forecasts), 4 generative/LLM, 2 language, 1 computer vision, 2 unclear, none optimization. | The [AI Suitability Toolkit](https://nethope.org/toolkits/the-artificial-intelligence-ai-suitability-toolkit-for-nonprofits/) (2020) asks whether AI fits a program at all and introduces what AI can do, without comparing method families. Other toolkits cover generative-AI due diligence, readiness and ethics. |
| **data.org**, [about](https://data.org/about/) | Builds the data and AI capacity of social-impact organizations, funds them through challenges, and advises. Its 29 challenge awardees: 10 predictive, 9 generative/LLM, 2 speech, 1 language, 1 matching (benefits screening), 2 unclear, 4 data analytics rather than AI, none optimization. One challenge, AI to Accelerate Inclusion, was run with Dasra among others. | None of its own. It classifies data uses in general terms ([observe, reason, act](https://data.org/news/the-three-uses-of-data/)) without saying how to choose, and its resource library links other organizations' guides on whether to use AI and a guide to choosing among generative AI tools. |
| **Dasra**, [about](https://dasra.org/about) | Advises funders and convenes India's social sector, including Dasra Philanthropy Week (16th edition in 2025). Its [2024–25 annual report](https://dasra.org/pdf/financials/1761810261.pdf) describes a growing focus on data, technology and AI for nonprofits, including the Data for Good Exchange and the Data Catalyst Program. It does not build AI tools. | None found. Its [resources](https://dasra.org/resources) list no AI-specific report. |

## Builders and technical partners

| Organization | What it does, by kind of AI | Closest thing to method-choice guidance |
|---|---|---|
| **DataKind**, [our approach](https://www.datakind.org/our-work/our-approach/) | Applies data science and AI with mission-driven organizations, partly through volunteers. Its 10 listed products: 7 data infrastructure or dashboards, 1 predictive, 1 language, 1 generative/LLM. Its [10 anniversary projects](https://www.datakind.org/2022/12/15/honoring-10-years-with-10-projects-a-decade-of-global-impact/): 3 predictive, 3 data infrastructure, 1 each optimization (sanitation routing in Haiti, named), language, computer vision and other. | Its [Playbook](https://datakind.github.io/) covers scoping and project process, and lists five broad kinds of project work, such as modeling and automating tasks, without comparing method families or mentioning optimization. A separate matrix helps choose generative AI uses by risk and impact. Its scoping example optimizes medical-sample collection routes for Riders for Health. |
| **Omdena**, [projects](https://www.omdena.com/projects) | Builds AI with NGOs, companies and governments through global teams. Its 23 newest projects: 7 generative/LLM, 5 computer vision, 5 predictive, 2 speech, 2 data infrastructure, 1 recommendation, 1 language; 2 list optimization as a secondary goal. One of 13 [case studies](https://www.omdena.com/case-studies) is vehicle routing. | Its guides for NGOs cover product thinking, readiness, build versus buy and ethics, and explain kinds of generative AI. None maps a problem to a method family. |
| **Digital Green**, [about](https://digitalgreen.org/about) | Builds AI farm advice for smallholder farmers. Its main product, [FarmerChat](https://digitalgreen.org/farmerchat), uses a fine-tuned LLM (named) with speech recognition (named) and photo questions; its other AI items are speech tools and datasets. A feed-ration tool optimizes dairy-cow nutrition, but Digital Green does not call it AI. | A [risk taxonomy](https://digitalgreen.org/insights/farmer-advisory-risk-taxonomy) for AI farm-advisory services lists risks from access to privacy. It assumes an advisory or chatbot tool and does not compare methods. |
| **Wadhwani AI**, [website](https://wadhwaniai.org/) | Works with government agencies, NGOs and academic institutions. Its 24 listed solutions in health, agriculture and education: 8 computer vision, 7 language/LLM/NLP, 4 speech or audio, 4 predictive (for example, which pregnant women may miss antenatal visits), 1 recommendation. The technique is named for 20. | None found among the pages that could be read. |
| **Project Tech4Dev**, [initiatives](https://projecttech4dev.org/initiatives/) | Gives NGOs open-source platforms and technical advice. Its AI work is mostly LLM-based: Glific chatbots, the Kaapi AI middleware, and 4 of the 6 projects in its first [AI cohort](https://projecttech4dev.org/learnings-from-the-ai-cohort-program/); one cohort project uses machine learning to flag high-risk pregnancies. | Its [AI strategy](https://projecttech4dev.org/project-tech4devs-ai-strategy/) sets criteria for picking use cases, such as productivity gains and reuse across NGOs. Later cohorts favor LLM use cases and set traditional machine learning aside. It does not compare method families. |

## What the comparison shows

- **No method-selection tool.** None of the fourteen helps a program choose between, say, a prediction model, an optimization model, a matching mechanism or a generative assistant for a given decision. The closest items ask whether to use AI at all (J-PAL, Fast Forward, Pragati, NetHope, the McGovern Foundation), help choose among generative AI tools or uses (Fast Forward, DataKind, and a guide data.org links), ask applicants to justify generative AI (Google.org), catalogue kinds of use (the McGovern Foundation, data.org) or set out a project process (DataKind, Omdena).
- **Optimization is rare, and missing from the guidance.** Among roughly 190 projects and grants we classified, three name optimization as their main method: J-PAL's teacher placement in Rwanda, DataKind's sanitation routing in Haiti and Omdena's vehicle-routing case study. Two more Omdena projects list it as a secondary goal, DataKind's Playbook uses route optimization as a scoping example, and a keyword search of all 890 McGovern Foundation grants found a few more, such as a vaccine optimizer. None of the guidance or catalogues treats optimization or allocation as a category of AI use.
- **Not mostly chatbots.** Generative AI dominates Pragati's cohorts, Google.org's generative AI accelerator and Project Tech4Dev's AI work. Elsewhere the mix is wider: prediction leads at data.org and among NetHope's case studies, computer vision leads at Wadhwani AI, and J-PAL's projects are mixed (5 of 16 generative).

## How they fit together

A program could use AI4SG Finder to choose an approach, take that brief to a technical partner such as DataKind, Omdena or Wadhwani AI, apply for build funding from a program such as Fast Forward, Pragati or the McGovern Foundation, and test the result with an evaluation like those J-PAL funds. When the AI is itself the program, such as a tutor or an adviser, the Generative AI Evaluation Playbook sets out how to test it at each stage. NetHope, data.org and Dasra build the sector's capacity around all of these steps.

## Not checked

These could not be read, so they may contain method-choice guidance or change the counts:

- Wadhwani AI's Responsible AI Playbook, a Google Drive file that does not allow downloads, and its Problem Framing guide, listed by title only.
- Google's older AI for Social Good guide, whose address now opens a general landing page.
- NetHope's directory of 170 AI-enabled humanitarian projects (a spreadsheet we did not classify), its gated guide to AI solutions for humanitarian nonprofits, and its member-only working-group pages.
- The rows of the McGovern Foundation's use-case library and parts of its problem-definition course.
- data.org's AI to Accelerate Inclusion impact report, a PDF too large to fetch.
- Omdena's projects and case studies beyond the first page shown, and DataKind's chapter projects.

Project classifications marked inferred are our judgment. Corrections are welcome as issues or pull requests.
