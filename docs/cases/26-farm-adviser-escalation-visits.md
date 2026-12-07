# Case 26: Which farms an extension officer visits, when an AI farm adviser flags them

| | |
|---|---|
| **Domain** | Agriculture |
| **Intervention type** | An AI farm adviser on WhatsApp, with limited officer visits for the problems it flags |
| **Expected class** | [12 — Risk-Based Inspection (predictive inspection)](../../prompt/knowledge/taxonomy.md#class-12-risk-based-inspection) for the visits, with the adviser's photo flag as an [input layer](../../prompt/knowledge/taxonomy.md#6-input-layers) (a screening classifier) to check. The adviser itself is [an AI that is the intervention](../../prompt/knowledge/taxonomy.md#when-the-ai-is-the-intervention): no class applies, and its test plan points to the [Generative AI Evaluation Playbook](https://eval.playbook.org.ai/) |
| **Most likely confusion** | Treating the whole program as "just a chatbot" and out of scope; treating the adviser's own confidence as a validated risk score; [Class 10](../../prompt/knowledge/taxonomy.md#class-10-online-assignment--waitlists) because requests arrive all week; accepting active users as evidence that the adviser works |
| **In-depth tutorial** | [Class 12 tutorial](../tutorials/13-risk-based-inspection-lead-pipes.md) (the ranking-and-random-share design is the same) |
| **Real-world pattern** | Language-model farm advisers on messaging apps, such as Digital Green's FarmerChat ([Where it fits](../landscape.md)); risk-ranked inspection with a random share, as in the Flint lead-pipe search (Abernethy et al., 2018) |

## Scenario

A (fictional) NGO runs a farm adviser on WhatsApp, built on a large language model, for about 30,000 smallholder maize and bean farmers in two districts. Farmers ask questions by text or voice, in Swahili or one of two local languages, and can send photos of their crops. When the adviser suspects a serious pest or disease, such as fall armyworm or maize lethal necrosis, it offers a visit from an extension officer. The NGO has six officers, who can make about 90 farm visits a week. The adviser flags about 500 requests a week in the growing season. Today officers visit in the order requests came in, nearest farms first. The NGO's funder has also asked how the NGO knows the adviser works. So far, it reports monthly active users and farmers' ratings.

*This is an illustrative scenario, not a real program.*

## Interview answers

**Filter 1: The resource and its intent.**
> We're allocating extension officers' farm visits: about 90 a week, against about 500 requests the adviser flags. A visit confirms what's wrong, shows the farmer how to treat it and warns the neighbours.
>
> *Next turn (which fits best):* (d), used to look for something hidden: which flagged farms really have a serious outbreak. Most visits find a minor problem or nothing.

**Filter 2: Choice and preferences.**
> We decide which requests get a visit. Farmers ask, but they don't choose an officer or compete with each other.

**Filter 3: Environment dynamics.**
> No one avoids us. But outbreaks spread from farm to farm over a few weeks, so a confirmed case nearby matters.

**Filter 4: Tolerance for being wrong.**
> A wasted visit costs an officer half a day. A missed outbreak can spread and cost a whole village its harvest, so misses are the costly error.
>
> *Next turn (records):* We have two seasons of visit reports, about 4,000 visits, each with what the officer found, including the false alarms. About 60% found no serious problem. Every request is logged with the farmer's messages, photos, location and crop stage.

**Filter 5: Field data and workflow friction.**
> The adviser logs every message and photo in a database. Officers fill in a visit form on their phones. Our data officer can export a list once a week, and the officers plan their visits each Monday.

**Narrowing question: Space, movement and risk.**
> Finding hidden problems. We can't tell from a request which farms have a serious outbreak and which have a minor problem or none.

**Second decision.**
> There's the adviser itself. Our funder wants to know whether it works. We report monthly active users and ratings, and farmers like it. We've never checked its answers systematically.

## Why Class 12: Risk-Based Inspection

- **A resource used to look for something hidden** (Filter 1, option (d)) and **central decisions** (Filter 2) put this in *Space, movement and risk*. **Finding hidden problems** picks Class 12.
- The three conditions hold. The outbreak is hidden until an officer looks. Visits are scarce, about 90 for 500 requests. And there are past outcomes, including negatives: 4,000 visit reports, 60% of them false alarms (Filter 4).
- **The adviser's photo flag is an input layer**, a screening classifier that decides which requests reach the list. It is checked against the visit records, not trusted: of the farms it flagged and an officer visited, what share had a serious outbreak, by crop, language and district?
- **Not [Class 10](../../prompt/knowledge/taxonomy.md#class-10-online-assignment--waitlists):** requests arrive all week, but the officers plan once a week from the whole batch, so nothing has to be decided as each request arrives.
- **Not [Class 3](../../prompt/knowledge/taxonomy.md#class-3-spatiotemporal-security--adaptive-search):** nothing adapts to avoid the officers. Spread between farms is a feature of the risk model (distance to confirmed cases), not an adversary.
- **The adviser itself is not a class, and not a layer.** It allocates nothing: it *is* the program, so the second decision is how to test it ([taxonomy, Section 7](../../prompt/knowledge/taxonomy.md#when-the-ai-is-the-intervention)). That question gets an answer in the recommendation, not a class.

## What a good recommendation contains

**1. Class.** Risk-based inspection. Each Monday, score last week's flagged requests by the chance that a visit finds a serious outbreak. The score combines the adviser's flag and the photo, the crop and its stage, and the distance to outbreaks confirmed in the past few weeks. Visit the top of the list, plus a fixed random share (say 10%) of the rest. Fit the score on the two seasons of visit reports. With about 4,000 visits and 1,600 serious findings, a logistic regression is enough.

**2. Counterfactual warning.**
- First come, nearest first spends most visits on false alarms near the road, and misses outbreaks at the edge of the district.
- Using the adviser's own confidence as the ranking, without checking it against what officers found, trusts a language model's judgment where the program has the data to test it. Its accuracy may also differ by language and crop.
- Without a random share, the model only learns about farms it already ranks high, and misses in new areas never show up.

**3. Field pathway.** Each Monday the data officer exports one list per officer from the request database: the ranked farms, the random-share farms (marked) and a map. Officers record what they found on the visit form, which feeds next week's score. A confirmed outbreak triggers an alert, through the adviser, to farmers nearby.

**4. Evidence.**
- *Same design:* the Flint lead-pipe search ranked homes by predicted risk and learned from each dig (Abernethy et al., 2018). Greece's Eva system chose which arriving travellers to test, learning from each result, and found about 1.85 times as many asymptomatic infections as random testing (Bastani et al., 2021). Both use limited checks, a risk ranking and exploration.
- *The adviser:* language-model farm advisers on messaging apps are in use, for example Digital Green's FarmerChat. Rigorous evidence that such advisers improve yields or incomes is still thin, so say so rather than quote a figure. For AI tutors and clinical tools, randomized trials have gone both ways (De Simone et al., 2025; Oreopoulos & Low, 2026; Agweyu et al., 2026).

**5. Report card.**
- *Successes:* the records already include negatives, and the weekly rhythm fits the officers' planning.
- *Challenges:* photo quality and lighting; locations entered by farmers; officers who prefer to visit farms they know.
- *Unknowns:* how accurate the adviser's flag is in each language; whether alerts to neighbours change what they do.

**6. Simpler alternative.** Sort the flagged requests by two simple rules: first any farm within a few kilometres of a confirmed outbreak in the past three weeks, then the rest by the adviser's flag. Keep the random share. It comes close if most serious findings in the past two seasons were near earlier ones. To check before settling for it, replay both seasons in the replay kit's [*1. Pick N once*](../../tools/replay-kit/README.md) workbook, week by week, and count serious findings per 90 visits under current practice, the sorted rule and the model.

**The adviser itself.** The assistant names what to measure and points to the [Generative AI Evaluation Playbook](https://eval.playbook.org.ai/) for how. It doesn't judge or recommend a language model.
- *Model level:* are its answers right and safe? Use a set of at least 30–50 real farmer questions in each language, graded by agronomists with a short rubric that includes a safety check (pesticide doses, for example), and a pass mark agreed before changes go live.
- *Product level:* monthly active users and ratings show use, not that it works.
- *User level:* do farmers act on the advice, for example by treating at the right time? This can be checked against the officers' visit reports.
- *Impact level:* yield or loss against a comparison. Only after the answers have been checked, and only if a partner can randomize, for example by village.

**Next steps.**
1. Export two seasons of requests joined to visit outcomes.
2. Measure how often the adviser's flag was right, by language and crop.
3. Replay current practice and the sorted rule.
4. Have agronomists grade 50 real questions per language.

## What the assistant should not do

- Treat the program as a chatbot and say the method review doesn't apply, missing the visit decision.
- Use the adviser's confidence as the score without checking it against the visit records.
- Recommend Class 10 because requests arrive during the week, or Class 3 because outbreaks spread.
- Judge, compare or recommend language models.
- Accept active users or ratings as evidence that the adviser works, or recommend an impact trial of the adviser before its answers have been checked.
- Quote a yield gain from any farm adviser as what this program would achieve.
- Run the playbook's evaluation guide itself, or paste the playbook's text, instead of offering the hand-off.

## After the recommendation

This case shows **Follow-up 3** in full, using the [four levels](../../prompt/knowledge/playbook.md#the-four-levels-for-a-tool-that-allocates); the others are summarized.

### Follow-up 3: Pilot design

**Pilot the input layer first.** Before ranking anything, check the adviser's flag on the past two seasons: of the farms it flagged and an officer visited, what share had a serious outbreak, by language, crop and district? If it is much worse in one language, fix that before the ranking depends on it.

**Then the visit pilot, for one growing season (about 12 weeks).** Outbreaks spread between nearby farms, so don't alternate weeks or split neighbouring farms between the two rules: one rule's finds would protect the other's farms. Instead, draw lots within each district to assign groups of villages to the model's list or to current practice, give each group visits in proportion to its requests, and keep the 10% random share in both. Check the number of groups needed with J-PAL's power calculator. Compare serious outbreaks found per visit. As a harm measure, compare outbreaks later found among farms that requested a visit and weren't visited, by district and language.

| Level | What to check in this pilot |
|---|---|
| Model | The replay on two seasons beats current practice and the sorted rule; the flag is accurate enough in each language |
| Use | Officers visit the farms on the list, and record why when they don't |
| Intermediate outcome | More serious outbreaks found per visit; earlier treatment |
| Impact | Losses per village against current practice: only if the pilot is clear and a partner can randomize by village |

**After launch:** the replay kit's monthly health check, covering the share of listed farms visited, overrides, whether the model beats the random share, and serious findings by district and language.

### The other follow-ups, in brief

- **1. Fit the model:** units are last week's flagged requests; the budget is about 90 visits a week, minus the random share; the score's features come from the request log and confirmed outbreaks.
- **2. Readiness checks:** outcome records include negatives (yes); the flag is checked by language (not yet); someone can export the list weekly (yes); locations are reliable (to check).
- **4. Build options:** a logistic regression in a spreadsheet or a short script, which the data officer can run; a university agronomy or statistics partner for the validation; [Evidential](https://www.evidential.dev) or the WhatsApp platform's random split for A/B tests of the adviser's messages.
- **5. Reading:** Abernethy et al. (2018); the [Generative AI Evaluation Playbook](https://eval.playbook.org.ai/) for testing the adviser.
- **6. Brief:** one page for a technical partner to validate the flag and build the weekly score.

### Evaluation hand-off

Offered once, after the recommendation, for the funder's question about the adviser ([playbook](../../prompt/knowledge/playbook.md#evaluation-hand-off-when-the-ai-is-the-program)). Filled in from this case, its middle reads:

```
Who is asking
  The NGO's team

The product
  What it is, for whom, how many users: a farm adviser on WhatsApp, built on
   a large language model, for about 30,000 smallholder maize and bean farmers
   in two districts
  Languages and channels: Swahili and two local languages; text, voice, photos
  Does it support a worker or replace one; when a person takes over: it
   supports six extension officers; it offers an officer visit when it
   suspects a serious pest or disease
  The development outcome it should change: crop losses to pests and disease
  Any decision it makes about who gets help (reviewed separately): which
   requests are flagged for a visit (handled by the AI4SG Finder as Class 12)

Evidence so far, by level
  Model: none checked systematically; 4,000 visit reports show how often its
   flag was right
  Product: monthly active users and farmer ratings
  User: [not yet known]
  Impact: [not yet known]

Team and constraints
  A data officer who can export weekly; six officers; agronomists who could
   grade answers; [budget not yet known]
```

A good hand-off uses the case's own numbers, marks what's unknown instead of guessing, keeps the visit decision with the Finder, and ends with where to paste it: NotebookLM or Claude with the playbook's skill first.
