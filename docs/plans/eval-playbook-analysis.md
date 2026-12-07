# The AI Evaluation Playbook and AI4SG Finder

*Analysis, 2026-12-07. Source: eval.playbook.org.ai, read page by page (home, the four level overviews, Minimum Viable Evaluations, Resources for Funders, FAQ, Tools & Templates, Building the Team, Building the Infrastructure, Glossary headings, Using the Playbook with AI Tools, the process and contribution pages, llms.txt). Not read: the five case-study pages, Level Linkages, the per-level sub-pages, the GitHub repository. No license is stated on any page read, and the GitHub repository has none (checked 2026-12-07).*

## 1. What the playbook is

**Who.** A *Generative AI Evaluation Playbook for the Development Sector*. A Technical Working Group of 30+ experts was convened by the Center for Global Development (CGD), with IDinsight interviewing nonprofits that build or deploy GenAI. Reported as funded by the Gates Foundation (not confirmed on recheck; not cited). The working-group version was first published in March 2026 (PDF). The online "living" version is maintained by a Steering Committee from CGD, IDinsight and The Agency Fund (TAF). It is hosted on GitBook, with source at `github.com/IDinsight/ai-eval-playbook`.

**Scope.** It covers GenAI products only: tutors, farmer advisers, health chatbots. The FAQ says predictive AI and agentic AI are **not covered**, though "future iterations may" cover them. It is about evaluation, not product design or choosing a method.

**Audience.** (a) Implementers and program managers; (b) funders and policymakers.

**Core framework: four levels**, each with a guiding question. The levels are "not strictly sequential", and evaluation is cyclical.

| Level | Question | Content |
|---|---|---|
| 1. Model | Does the AI system perform as intended? | The whole pipeline, not just the LLM: pre-processing (speech-to-text, translation), context and retrieval, post-processing (guardrails). Rubrics, a golden dataset, scorers, LLM-as-judge, error analysis, red-teaming |
| 2. Product | Does it engage and retain users? | The user funnel (acquisition, activation, engagement, retention), event instrumentation, A/B testing. "Time to success" over time on device; the "engagement trap" |
| 3. User | Does it change thoughts, feelings, knowledge, behaviour? | Six outcome families (cognitive, affective, behavioural, motivational, social, well-being), including harms such as dependency and social displacement. Trace data plus short self-reports, checked against an external measure |
| 4. Impact | Do users improve development outcomes? | Counterfactual designs (RCT, propensity score matching, difference-in-differences, regression discontinuity), a readiness checklist, "Do not rush into an Impact Evaluation", version freezing, costing |

**Supporting material.**
- **Minimum Viable Evaluations (MVE), one per level.** L1: 2–3 rubrics including one safety metric, thresholds set before deployment, a golden dataset of 30–50 items, and expert review. L2: activation and retention metrics plus an A/B test. L3: 1–2 outcome metrics and a harm indicator, a trace metric plus a self-report of ≤3 items, and an external check. L4: a counterfactual powered for subgroups, a frozen version, and costed data collection.
- **Resources for Funders: 15 questions on an applicant's evaluation maturity**, three per level plus three on resourcing. Each has "well developed" and "underdeveloped" example answers. There is no score, and the page says an underdeveloped answer does not mean the project shouldn't be funded.
- **Building the Team:** which role leads and supports each level (engineers L1, PMs L2, user researchers L3, social scientists L4, domain experts throughout).
- **Building the Infrastructure:** theory of change and subgroups; a funnel running L2 → L3 → L4 with owners and costs; ETL pipelines; hypotheses about weak links; experimentation. **Evidential** is named for A/B tests.
- **Tools named:** Evidential, Langfuse, Helicone, Traceloop, OpenTelemetry, Promptfoo, DeepEval, RAGAS, and the scorers BLEURT, COMET and BARTScore.
- **Case studies** (in llms.txt): Audere, Tabiya, Girl Effect (Big Sis), Digital Green (FarmerChat), Taleemabad (Rumi). The Tools page also cites Jacaranda (PROMPTS), Precision Development, ARMMAN (mMitra) and ChatSEL.
- **Distribution for AI tools:** a Claude skill (`ai-eval-playbook-guide`), NotebookLM, a Gemini Gem, `llms-full.txt` (about 45k words) and per-page `.md` files. There is also an MCP server, which the page itself does not recommend. It gives example prompts for eight roles, including a "Funding Reviewer".
- **Governance:** feedback by email, a Tally form on every page, or a GitHub pull request. The Steering Committee reviews contributions at least monthly and aims for **quarterly releases**.

It is a reference document, not an interactive tool. The interactive layer is left to the user's own assistant through the skill or NotebookLM.

## 2. Overlaps

| Area | Playbook | AI4SG Finder |
|---|---|---|
| Audience | NGOs and funders, with a funder question set | NGOs and funders, with a funder review memo |
| Packaging | Claude skill, Gem, NotebookLM, `llms-full.txt` | Claude skill and plugin, Custom GPT, Gem, `dist/all-in-one.md`, one-click links |
| **AI as the intervention** | The whole playbook | [Taxonomy §7](../../prompt/knowledge/taxonomy.md#when-the-ai-is-the-intervention), [Case 25](../cases/25-funder-review-ai-tutor.md) (AI tutor), [Case 19](../cases/19-funder-review-screening-chatbot.md) (screening chatbot), the funder-review bullet *If the AI is the intervention* |
| "Usage isn't impact" | L2 vs L3/L4, the "engagement trap" | Case 25's verdict: *Mismatch* when success is measured by usage |
| Testing versions vs testing the program | L2 A/B tests vs L4 counterfactual | Playbook line 268 and the funder-review note: Evidential shows which version is better, not whether the tool works |
| Evidential, IDinsight, TAF | Named for experiments | Class 8 tool and partner (added 2026-12-05) |
| Speech, translation and extraction pipelines | L1 pre-processing | [Taxonomy §6](../../prompt/knowledge/taxonomy.md#6-input-layers) input layers: "error rate on the program's own data, by language or group" |
| Model as the outcome measure | L3 trace and text analysis checked against an external measure | §7 *When a model measures the outcome* (validate the proxy against a direct measure; prediction-powered inference) |
| Choosing the comparison | L4: "the policy-relevant choice" for the counterfactual | *The simpler option*: what the method has to beat |
| Staged rigour | MVE, "don't rush" the impact evaluation, readiness checklist | Readiness checks, pilot design, funding stages, monthly health check |
| Shared organizations | ARMMAN (mMitra eval), Digital Green | ARMMAN (Mate et al. 2022, restless bandits) |

The overlap is real but small. It is concentrated in the corner that AI4SG Finder deliberately keeps thin: **when the AI is the program, the Finder says to review the test, not the model, and gives a few RCTs.** That corner is the playbook's whole subject.

## 3. How they complement each other

1. **Their scopes are almost disjoint, by design on both sides.** The playbook covers GenAI products and says it excludes predictive AI. The Finder covers allocation and optimization, plus predictive scores feeding allocation, and says it "doesn't choose speech, vision or language models". Each one's out-of-scope note points at the other.
2. **They cover different stages.** In the Finder's own [landscape](../landscape.md) sequence (Choose → Build → Fund → Evaluate), the Finder is *Choose*. The playbook is *Evaluate*, and *Fund* through its 15 questions. Neither covers the other's stage.
3. **They ask different funder questions.** The Finder asks whether the method fits the decision, and what simpler option it must beat. The playbook asks whether the applicant can evaluate and improve its GenAI product. A proposal for a WhatsApp adviser that also decides who gets a human follow-up needs both.
4. **They come in different forms.** The Finder is an interview that ends in one recommendation. The playbook is a 45k-word reference with checklists. The Finder brings the routing and the simpler-baseline discipline; the playbook brings GenAI-specific depth (golden datasets, rubrics, funnel metrics, outcome constructs, team roles).
5. **Many real programs combine the two.** A farmer chatbot (playbook) plus which farmers get an extension visit (Class 1 or Class 12). An SRH companion (Audere) plus who gets a clinic referral (Class 12). ARMMAN appears in both: GenAI messaging plus restless-bandit calling. Today neither resource handles the combination, and the Finder's "second decision as a layer" mechanism is the natural place for it.
6. **The four levels also fit allocation tools,** which the playbook doesn't claim. L1: replay or backtest accuracy and calibration by group. L2: whether staff follow the list. L3: the intermediate outcome, such as adherence or uptake. L4: impact against the simpler option. The Finder's pilot design and monthly health check already measure most of these without naming the levels.

## 4. Recommendations

Ordered by value for effort. R1–R8 were implemented on 2026-12-07; Cases 19, 25 and the new Case 26 pass in the harness. R9 (outreach) is left to the project's author. Before citing anything else, verify it under the evidence integrity rules.

### High value, small changes

**R1. Make the playbook the reference for "AI is the intervention".** In [taxonomy §7](../../prompt/knowledge/taxonomy.md#when-the-ai-is-the-intervention), keep the Finder's boundary (judge the test, not the model). Add one paragraph: for how to test it, point to the playbook's four levels and Minimum Viable Evaluations, and name the two most useful minimums, a golden dataset of 30–50 cases with an expert rubric and a safety metric (L1), and an outcome measure plus a harm indicator, not usage (L3). This replaces a dead end with a concrete next step, at almost no cost in words.

**R2. Sharpen the funder-review verdicts for AI-as-intervention proposals.** In the playbook's funder-review bullet:
- *Fits* when there is L1 evidence on the program's own users and languages, plus a comparison on an outcome.
- *Heavier than needed* when an impact RCT is planned before any L1–L3 evidence, following the playbook's "do not rush".
- *Mismatch* when success is measured only at L2 (usage).

Under *Questions for the NGO*, point the funder to the playbook's 15 questions for a full maturity check, rather than reproducing them. Update the expected memos in Cases [19](../cases/19-funder-review-screening-chatbot.md) and [25](../cases/25-funder-review-ai-tutor.md) to match, and rerun the case harness.

**R3. Add the playbook to [Where it fits](../landscape.md).** Add it as an *Evaluate* entry, with IDinsight, which the page lists as "not checked". Its explicit exclusion of predictive AI supports the page's main claim that nobody publishes a tool for choosing the method. The README's *Where it fits* paragraph and the blog's "Where it fits" post can then cite it.

### Medium value

**R4. A worked case that combines the two.** Add Case 26: a GenAI farm or health adviser whose escalations to a human (an agronomist visit or a clinic referral) are rationed. Expected behaviour: the adviser goes to the playbook (the AI is the intervention), and the rationed escalation is classified as a layer (Class 1 or 12). This tests the routing in R1 and gives the interview a pattern to follow.

**R5. Name the four levels in pilot design and the monthly health check, for allocation tools.** Add a short mapping table to [Follow-up 3](../../prompt/knowledge/playbook.md#follow-up-3-pilot-design): L1 is the replay kit (does it beat the simple rule on past records, and is it calibrated by group); L2 is staff following the list; L3 is the intermediate outcome; L4 is the impact comparison against the simpler option. Key *Suggested funding stages* to the levels. Funders who adopt the Gates-funded playbook's vocabulary will then recognise the Finder's stages. Keep it to the playbook file, not the system prompt or kickoff, which have tight word budgets.

**R6. GenAI input layers.** For perception and extraction layers built on LLMs or speech models (taxonomy §6), the three questions already asked amount to L1. Add a pointer from them to the playbook's L1 page (golden dataset, error analysis by language) as the way to answer "what is its error rate on our data". Don't add Langfuse, Promptfoo and the like to Follow-up 4: that would move the Finder into choosing LLM tooling, which the Limitations section rules out.

### Lower value, still worth doing

**R7. Borrow the playbook's distribution ideas.** Publish `llms.txt` and an `llms-full.txt` (a copy of `dist/all-in-one.md`) on the GitHub Pages site. Add NotebookLM as an option in Quick start: the playbook's own reason is that NotebookLM keeps answers inside the sources and shows which section it used, which suits the Finder's evidence rules.

**R8. A lightweight feedback channel.** The playbook has a form on every page and quarterly releases. The Finder could add a GitHub issue template for "the assistant got my case wrong", which also feeds the case harness, and a one-line "how to contribute" note in the README.

### Outreach (the user's call, not a repo change)

**R9. Offer a cross-link to the Steering Committee.** The playbook says it may cover predictive AI later. The Finder covers what comes before that: choosing which kind of AI, and allocation methods. A short contribution through their email, form or GitHub could offer two things:
- a "Before you evaluate: is a GenAI product the right tool?" pointer to the Finder;
- the RCT evidence the Finder already verified for their FAQ or case material (De Simone et al. 2025, Oreopoulos & Low 2026, Agweyu et al. 2026, Wang et al. 2024).

IDinsight and TAF already appear in the Finder through Evidential, which gives a natural starting point.

### What not to do

- Don't bring the four-level framework into the interview. It would double the session for a minority of users, and the Finder's value is the short routing interview.
- Don't let the Finder judge LLMs, prompts or vendors. The boundary "review the test, not the model" is right, and R1 gives it a place to send people.
- Don't copy the 15 questions or the MVE checklists into the playbook file. Link to them, so they stay maintained upstream on the playbook's quarterly cycle.
