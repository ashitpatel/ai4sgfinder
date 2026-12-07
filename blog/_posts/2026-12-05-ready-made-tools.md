---
title: "Ready-made tools: what to use before and after you choose a method"
description: "Free and ready-made tools now cover some of the work around an AI-for-social-good method: testing whether it is worth it before anything is built, and running it once chosen. Here is what each one does, who runs it, what it costs, how to start, and where it falls short."
layout: post
series: finder
---

*Part 12 of 13 in a series on [AI4SG Finder](https://github.com/ashitpatel/ai4sgfinder).*

[Part 9]({{ site.baseurl }}/research-partners/) split the work with research partners into *upstream*, before a program builds anything, and *downstream*, once it has something to test. Tools split the same way. Upstream tools help you find out whether a method is worth it: how it compares with a simple rule on your own records, what it would cost, and whether a change helps. Downstream tools run the method you chose, or check that it keeps working.

None of these tools decides for you. In test runs of the finder, the assistant often called them optional or more than a program needs, and kept the spreadsheet where it was enough. Start with the decision; pick a tool only once you know what it is for.

Everything below was checked on the tools' own sites or code on 5 December 2026. Results that tool makers publish about their partners are left out: they are the makers' own claims. The same tools, with the decision each fits, are in the finder's [build options](https://github.com/ashitpatel/ai4sgfinder/blob/main/prompt/knowledge/playbook.md#software-by-class).

## Upstream: is the method worth it?

**Test a simple rule on last year's records.** The finder's [replay kit](https://github.com/ashitpatel/ai4sgfinder/blob/main/tools/replay-kit/README.md#how-to-use-it) is a set of free Excel workbooks that compare your current practice, a simple rule and, if a partner built one, a model, on your own past records. There is one for a one-off choice of who gets something (cash, filters, sites to inspect), one for a weekly visit list, and one for a waitlist.
- *Who runs it:* anyone comfortable with Excel, once the records are in one table.
- *Cost:* free; the records stay on your computer, and no names are needed.
- *How to start:* pick the workbook for your decision, set the numbers on its Settings sheet, paste your records over the sample rows, and read the Results sheet overall and by group.
- *Limit:* it can't show what would have happened to people under a rule nobody used. The one-off workbook needs the outcome known for everyone on the list, or a random sample of it.

**Add up what a model would cost.** The kit's [cost-of-ownership worksheet](https://github.com/ashitpatel/ai4sgfinder/blob/main/tools/replay-kit/README.md#before-deciding-the-cost-of-ownership) lists about twenty costs, from cleaning the data and building the model to staff time each round, maintenance and cover when a volunteer leaves, for the model and the simple rule. It gives the cost of each extra person the model reaches.
- *Who runs it:* a program or finance manager, with quotes from partners.
- *How to start:* fill in money and staff hours for each line, and leave a line blank if you don't know yet. Blanks are counted, so a total with blanks reads as a floor, not an estimate.
- *Limit:* the figures are yours to find. Few published projects report what their model cost to build.

**Work out how many people a test needs.** J-PAL's free [power calculator](https://j-pal.shinyapps.io/power-app/) runs in a web browser.
- *Who runs it:* program or M&E staff; it needs no code.
- *How to start:* have ready the outcome you will measure, how much it usually varies, and the smallest change worth detecting. J-PAL suggests the calculator for working a design through with partners.
- *Limit:* the answer is only as good as your guess at the size of the change.

**Test a change to a digital program.** Testing whether one change makes a program better (a new message, a different time of day, a shorter form) is often something a program can do itself, in weeks. Testing whether the program works at all is not: that needs a randomized trial and an evaluator.
- [**Glific**](https://glific.github.io/docs/docs/Product%20Features/Flows/Flow%20Actions/Split%20By/Random%20Chance%20for%20AB%20Tests), an open-source WhatsApp platform built for NGOs, and [**TextIt**](https://help.textit.com/en/article/ab-testing-your-flows-1eyi254/), with its open-source original RapidPro, can split people at random inside a message flow. If you already use one, you need no separate tool. Glific's guide adds a tip: put people who pass through the split into a group, so they can't enter the test twice.
- [**Evidential**](https://www.evidential.dev), a free, open-source experiment engine from IDinsight and The Agency Fund, connects to the database where a program keeps its outcomes and runs A/B tests and adaptive experiments that shift people toward what works as results come in. It handles random assignment, sample sizes and live results, and can be run on its makers' cloud or your own servers. Its team offers hands-on help, free for a first experiment when the data is ready. It launched in 2025, and its makers say it isn't for a one-off trial of whether a program works.
- *Limit:* these tools measure what the program records. If success is counted in messages opened rather than lessons learned or doses taken, the test will optimize the wrong thing.

## Downstream: running the method you chose

**Patrols against people who adapt.** [**SMART**](https://smartconservationtools.org) records patrols and incidents, and [**EarthRanger**](https://www.earthranger.com), free to use from the Allen Institute for AI (Ai2), shows ranger, sensor and collar data on a live map. In 2025 the two [began merging](https://newsroom.wcs.org/News-Releases/articleType/ArticleView/articleId/25320/).
- *Who runs it:* rangers and a data officer; neither needs a programmer.
- *Limit:* they record and display. Choosing where to patrol, with a risk map and randomized plans, is still the method's work, and patrol records mostly show where rangers already went.

**Flood triggers.** [**Google Flood Hub**](https://sites.research.google/floods/) shows free river-flood forecasts in a web browser; its [forecast service](https://developers.google.com/flood-forecasting) for software is free under an open licence but needs a waitlist and a Google Cloud project. The Red Cross 510 team publishes an open-source [trigger portal](https://github.com/rodekruis/IBF-system) built for Red Cross and Red Crescent early-action plans.
- *Who runs it:* anyone can read Flood Hub; the forecast service needs a developer; the portal is for national societies working with 510.
- *How to start:* check whether Flood Hub covers your river, then compare its past forecasts with your own gauge records before writing a trigger.
- *Limit:* a forecast decides nothing until it has been checked where you work, and a trigger needs a written plan for who acts and how.

**Community budget votes.** [**Decidim**](https://decidim.org) and [**CONSUL Democracy**](https://consuldemocracy.org) are open-source participation platforms that cities use to run participatory budgets online.
- *Who runs it:* a server administrator or a hosting provider; voters need only a phone or computer.
- *Limit:* both count votes the usual way. Counting by the method of equal shares can change what gets funded: in Aarau, Switzerland, it funded 17 projects instead of 7 with the same budget ([Part 3]({{ site.baseurl }}/twelve-decisions/)). To count that way, the votes have to be taken out and counted with the free tools at [equalshares.net](https://equalshares.net), whose guide to voting platforms explains what each allows. Paper ballots and a spreadsheet of one row per voter may be all a small vote needs.

**Delivery routes.** [**Routific**](https://www.routific.com/pricing) plans routes for several vehicles in a web browser.
- *Who runs it:* a dispatcher; no programming.
- *Cost:* free up to 100 orders a month; above that, from US$150 a month. It is a commercial product.
- *Limit:* routes are only as good as the addresses, time windows and loads you enter. Larger networks with programmers on hand can use free libraries instead.

**Housing waitlists and lotteries.** [**Bloom Housing**](https://github.com/bloom-housing/bloom) is an open-source affordable-housing portal for listings and applications, with a lottery built in. Its developers report use in the San Francisco Bay Area and Detroit.
- *Who runs it:* a city or housing agency with a developer or a vendor.
- *Limit:* the lottery is one part; deciding the priority rules applicants are ranked by remains a policy choice.

**Keeping a tool honest after launch.** The replay kit's [monthly health check](https://github.com/ashitpatel/ai4sgfinder/blob/main/tools/replay-kit/README.md#after-launch-the-monthly-health-check) turns each month's records into a one-page report: whether staff follow the tool's list, whether its picks still beat a small random share, whether its scores match what happens, and how each group fares.
- *Who runs it:* the person who already reports on the program each month, in Excel.
- *How to start:* keep a random share of slots each month, chosen from those the tool didn't pick, and record the outcome for those served.
- *Limit:* "Check" on the report means look and talk, not change the tool automatically. Overrides are information about where the tool is wrong.

## Where nothing ready-made exists

No ready-made tool turned up for four kinds of decision: matching people who choose each other, such as apprentices and employers; restless bandits, for deciding each week whom to call or visit as their situation changes; choosing who should spread a message through a network; and targeting by who benefits most. Those still need code libraries and someone who can run them, often a volunteer data scientist or a university project. The finder's [build options](https://github.com/ashitpatel/ai4sgfinder/blob/main/prompt/knowledge/playbook.md#software-by-class) list the libraries, and [Part 9]({{ site.baseurl }}/research-partners/) covers finding the people.

## How the finder uses these tools

When the class it recommends has a matching tool, AI4SG Finder names it in the follow-ups, with what it costs, who would run it and its main limit. For the most common decisions, it points to the replay kit workbook to run first. It doesn't ask for your records in the chat: the workbooks run on your own computer, and you can paste the summary figures back in to ask what they mean.

If you know a free, maintained tool that belongs on this list, especially one used outside the US and Europe, tell me through an [issue on GitHub](https://github.com/ashitpatel/ai4sgfinder/issues).

{% include series.html %}
