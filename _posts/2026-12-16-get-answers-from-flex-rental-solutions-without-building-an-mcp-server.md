---
layout: post
title: "How to Get Answers to Your Business Questions From Flex Rental Solutions (Without Building an MCP Server)"
date: 2026-12-16 12:00:00 -0600
categories: [production-av, ai, flex-rental-solutions]
---

A lot of Flex Rental Solutions users are having the same thought right now: "I should use AI to build an MCP server for Flex."

Maybe. Before you spend your weekends on it, it is worth asking whether an MCP server is the fastest way to get an answer, or even a good way to get a correct one.

I started this post with a bigger plan than I finished with. I was going to test every business question I could think of against every route into the data: built-in Flex reports, a custom report, the database, the API, and an MCP server. Then I got near the end and realized I had no way to check whether the answers were accurate. To do this properly, I would need to start with questions where I already knew the answer and had some expectation of what the result should look like.

That is a future post. I will pick one question, work out the answer by hand first, and then see which route reproduces it.

This post has a smaller job. You probably do not need to build your own MCP server, and you almost certainly have no idea how long it would take if you tried. Here is what happened when I tried the cheaper routes first.

## What an MCP server would actually involve

MCP is short for Model Context Protocol. It is the protocol that lets a chatbot call into your other apps, so ChatGPT can edit your Google Sheets or Claude can order you a pizza. A few clicks and it feels like magic.

Building the Flex version yourself is a different story. You would need to decide which of the hundreds of Flex public and private API endpoints to expose, handle Flex's API rate limit, sort out security for something that can read your whole rental business, and host it somewhere your team can reach. None of that is a single chat session, and none of it guarantees a good answer at the end.

Zellers added two things I had missed. First, Flex itself demoed an engineering preview of an MCP server at LDI last week, so the vendor version may arrive before your weekend project does. Second, the Flex API was built for Flex's own screens, not for answering questions. There is no single call that lists everything you own, no semantic search that knows speakers might be filed as line arrays or boxes, and no global list of scan records. An MCP server built on that API inherits all of it. Zellers built a flat MCP-to-REST translator himself and got it to build a breakout-room quote, which is genuinely impressive. But a narrow tool for one job is a different thing from a universal answer machine.

So I worked through the options in the order I would actually try them:

1. Check whether Flex already answers the question.
2. Try a custom report.
3. Point an LLM at an export or the database directly.

Everything below ran against the development instance of Flex that we use at Square Wave. The data in the screenshots is fake demo data, which matters later, because some of it is weird in ways real data would also be weird.

Full disclosure: I have spent the last year doing custom report and development work for Square Wave, so I also wanted to see which of their reports might get the job done, and I am not a neutral party when I recommend them. After drafting this post, I asked for a second opinion from Zellers, who has spent over ten years building custom reports against Flex at Square Wave. His corrections are woven in below, and they made the post better and less tidy.

## Six questions worth answering

To make a plan, I needed a goal. These are the kinds of questions I hear from production AV companies running Flex:

1. What are the top 10 pieces of equipment we have sub-rented over the last 3 years, and does it make sense to buy instead?
2. Are we oversold on anything in the next 90 days?
3. Which rental inventory has not moved in a year and should be sold?
4. Which clients quoted more than $50k last year and stopped booking with us in the last 6 months?
5. What is our actual job-level margin after subrentals, labor, and discounts on every show we ran this quarter?
6. Which upcoming shortages in the next 90 days still do not have a Rental PO or transfer attached?

Question 1 ended up getting the full treatment, once as a custom report and once against the database. Questions 2 and 6 were settled by Flex itself. Questions 3, 4, and 5 got a quick database check. Keep that unevenness in mind when you read the scorecard at the end.

## First, check whether Flex already answers it

### 1. Top 10 sub-rentals over 3 years, buy or rent?

The closest built-in option is the Purchased Report. It falls short in a few specific ways. It excludes anything that was not sub-rented through a PO. It does not aggregate totals across 3 years, rank a top 10, or compare cumulative subrental spend against purchase cost. The Inventory Utilization Dashboard does not help either, since it only tracks equipment lists in conflict-causing statuses like pull sheets and manifests. It says nothing about Rental PO frequency.

Someone always says: just download the Excel version and click PivotTable.

I tried. The Excel export from Flex Rental Solutions is a print layout flattened into cells, 75 pages of it. An Excel power user can brute-force a partial answer with 20 to 30 minutes of manual cleanup, once. When you want to combine it with replacement costs or ask a follow-up question, you start over.

![Excel export of the Flex Rental Solutions Purchased Report, showing a print layout flattened into spreadsheet cells](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-excel-export.png)

### 2. Are we oversold on anything in the next 90 days?

Resolve Shortages looks like the right tool until you ask it for 90 days. It will not do that window.

![Flex Rental Solutions Resolve Shortages screen](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-resolve-shortages.png)

The Shortage Report by Group does. That answers question 2 with no building required, which is my favorite kind of answer.

With a caveat Zellers insisted on: the report tells you that you are short, not why, or what moves in and out between now and the show. Availability is the hard part of Flex for a reason. A quote only reserves stock in certain statuses, a pull sheet under it may be partly prepped, some units may already be back from an early or mistaken return scan, and a sub-rental PO, purchase PO, or transfer in between may be approved, partly received, or partly shipped. Square Wave has been building reports that show that day-by-day movement across warehouses, which is the view you need to decide whether to transfer, sub-rent, or say no. An MCP server does not make that calculation simpler. It just gives you a chat window in front of it.

![Flex Rental Solutions Shortage Report by Group showing upcoming shortages](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-shortage-report-by-group.png)

### 3. Which inventory has not moved in a year?

The ROI dashboard shows me the top grossing item. I want the opposite list, the lowest grossing items, and it does not give me that.

![Flex Rental Solutions ROI dashboard](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-roi-dashboard.png)

The Inventory Revenue Report gets closer. Its Excel and CSV output is cleaner, and PivotTable is at least possible. The catch is that items with zero quantity never show up, because the report runs against a quote or another financial document. Gear that never got quoted is invisible. You could cross-reference the report against a full inventory export and find the missing items that way. I would call that a workaround, not an answer.

Zellers also pointed me at the built-in Inventory Utilization Report, which I had missed. It shows item count and days out across your inventory. It is not a tidy answer either, because it lists everything, so the useful move is to export it and sort or filter for the items with no days out in your window. That is still a better starting point than scrolling. And Square Wave's Inventory Insights report, which I get to below, answers this more directly.

### 4. Which big clients stopped booking?

You can run a quotes summary report twice, once for the last 12 months and once for the last 6 months, then cross-reference the two to see who dropped to $0. That works. I was looking for a single step I could rerun easily, and this is not it.

There is also a built-in Customer Analysis report for invoices. Run it for both periods, diff the lists, and you get somewhere similar. Note that it answers a slightly different question: invoiced, not quoted. Past invoices are solid, identifiable facts, which is why this question is easier than availability, which is a prediction about the future. But if you care about quotes that never turned into bookings, the invoice report will not see them.

### 5. Actual job-level margin this quarter?

The only way I can see to do this inside Flex is to open each quote or invoice and look at its profit and margin one job at a time. For a quarter of shows, that is an afternoon of clicking.

Margin also depends on what you do with discounts, and discounts in Flex are a minefield. There are several ways to enter them, and they do not all mean the same thing downstream. Decide what margin means in your business before you ask any tool to compute it.

### 6. Shortages with no Rental PO or transfer attached?

Another win for the Shortage Report by Group. I assumed I would need a custom report for this one, so I tested it. As soon as you attach a Rental PO covering the shortage, even in Tentative status, Flex clears the conflict and drops the item off the report, as long as the PO dates cover the quote dates. Anything still on the report is an unresolved shortage with no covering PO or transfer yet.

Two questions answered by Flex itself. Four to go.

## Second, try a custom report

Most people are not going to write jrxml by hand or download Jaspersoft Studio. That leaves two realistic options: buy a report from someone who already built it, or modify one of the Flex stock reports with an LLM's help.

Square Wave sells [custom reports for Flex](https://squarewave.com.au/custom-reports), including a menu of ready-made ones, and they will build a custom one if nothing fits. The closest match I found for question 5 was their [Global P&L report](https://squarewave.com.au/profit-loss-bundle), and even that was not a perfect fit for job-level margin across a quarter.

For questions 1 and 3, Zellers pointed me at Square Wave's [Inventory Insights](https://squarewave.com.au/inventory-insights), which I had not found. It works in unit-days (one unit for one day, so 10 units for a week is 70 unit-days) and shows owned, sub-rented, scanned-out, and billed unit-days alongside PO expense, estimated sub-rental revenue, and average purchase cost. Estimated, because an invoice does not say which of the 12 speakers on it were the sub-rented ones. That is much closer to a buy-versus-rent answer than anything I tried. It is not push-button: on large instances it can struggle to run unless you limit it to one inventory folder or a shorter period. And even with perfect numbers, buy versus rent needs things Flex does not know: warehouse space, insurance, maintenance, expected life, today's purchase price rather than the price from five years ago, and how much you value switching when the next model comes out. Some companies own almost nothing on purpose.

For question 1, I tried the LLM route. Here is the prompt:

> Help me answer this business question from my data in Flex Rental Solutions: "What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?" I have downloaded a similar report (purchased-report.jrxml and ReplacementCost.jrxml attached) to give you a starting point. Generate the new jrxml report for me and I'll upload it and test it in my Flex instance. Interview me about anything that is unclear.

I used Google Gemini Carbon at medium thinking, to give it a fair shot at a single-prompt solution. Going in, I fully expected it to fail. Flex has hundreds of database tables and thousands of foreign-key relationships. Two stock .jrxml files did not feel like nearly enough context for an LLM to write valid SQL that actually compiled.

Then I had to eat my words. The first .jrxml compiled and ran on the very first upload, with zero parameter setup, because Gemini baked a rolling 3-year default date window straight into the XML. The output even looked plausible at first glance.

There was one problem. When I sent the CSV output back to Gemini to verify the math, it flagged that the implied sub-rental spend per unit was impossibly low, around $2.71 per LED tile. A quick spot-check in Flex explained why. In this instance, Rental POs are used operationally to clear shortages, and almost every Rental PO has its line-item costs left at $0.00. My v1 report was ranking the handful of items that happened to have a dollar figure typed onto an old PO.

Zellers confirmed this is not just demo data. In real production instances, people send Rental POs with $0 costs because the PO only needs to clear the shortage and get the job done. Entering the real cost pays off later, but not today, so it gets skipped. Then someone runs an analysis a year later and is surprised the output is garbage. Garbage in, garbage out, and no interface on top fixes it.

![First version of an LLM-generated Flex Rental Solutions custom report, ranking sub-rentals with near-zero costs](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-custom-report-v1.png)

At that point I was not sure the question could be answered from this data at all, so I asked Gemini to use its best judgment on a fallback methodology. It did something genuinely clever. Instead of guessing table names, it generated a tiny spike report, flex_schema_peek.jrxml, that queried Flex's INFORMATION_SCHEMA and exported the relevant table and column names to a CSV. Without installing Jaspersoft Studio or spinning up a local copy of the MySQL database, it mapped out Flex's multi-currency pricing tables on its own.

From there we iterated toward a fallback model. It used actual PO cost when a cost existed. Otherwise it estimated wholesale sub-rental spend at 50% of each item's USD Daily Base rental rate, while stripping out Australian Dollar rates, road cases, and free accessories like safety cables and C-clamps.

My initial instinct turned out to be half right. As a single-shot solution, no. Real-world data quirks like $0 Rental POs, muted package components, and multi-currency pricing tiers will trip up a one-shot report almost every time. With a few rounds of iteration, yes, it works. You could theoretically hand an AI agent browser control and let it grind through the upload, export, and debug loop on its own, though I doubt many Flex users are brave enough to turn an LLM loose inside their live production instance.

After 4 versions, plus the schema-peek report, and about 90 minutes of back and forth, we landed on a clean, flat CSV report. It turned $4,105 of recorded PO costs into roughly $348k of estimated 3-year sub-rental demand. Another afternoon of tweaking would probably have dialed it in further.

For a report you run every month, 90 minutes of iteration is a massive win. Custom .jrxml reporting becomes accessible to normal humans, with no consultant and no Jaspersoft Studio. For ad-hoc questions you want answered on the fly, 90 minutes per question does not fit.

![Flex Rental Solutions custom report ranking the top sub-rented equipment with a buy versus rent recommendation](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-buy-vs-rent-report.png)

## Third, point an LLM at the database

For this route you need an agent that can run shell commands, not just a chatbot. Claude Code, Muse, Muse, DeepSeek Harness, and Google Antigravity all qualify. You will also need MySQL installed, and a copy of your data. In Flex, head to Backup History and download yesterday's backup. You get a tarball that unzips into a .mysql file, which loads into a SQL explorer.

My test was not perfectly realistic, because I already had a development environment set up for this kind of work. Here is the prompt I used, with the local file path trimmed:

> Help me answer this business question from my data in Flex Rental Solutions: "What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?" I downloaded a backup of my Flex database. MySQL is installed. Explore it and see if you can discover the answer to my question. Interview me about anything that is unclear. Avoid using any other Flex reference material on my machine. I want to see if you can do this with limited resources.

This route is more hands off, since the agent can work toward the goal on its own. In my test, the agent installed MySQL on its own VM. I handed it the 284 MB dump through Google Drive, it imported all 592 tables, and it started exploring the schema. It figured out that Rental POs are the sub-rental orders, that quote line items carry qty_subrented alongside cost and price, and that inventory items carry purchase and replacement costs. Nobody told it any of that.

It interviewed me first. Top 10 by spend or by frequency? Spend, because I want to know if we are losing money. Then it came back with findings I had not asked for and needed anyway. The last 3 years in this instance is really one year. Almost everything sits in 2024, with nothing in 2025. Recorded sub-rental cost is mostly missing, so any spend ranking is partly an estimate. It asked five more questions about how to annualize and estimate. I did not answer, so it proceeded with stated defaults.

About seven minutes after I asked the question, I had a ranked top 10. Comparing it with the custom report is where it gets interesting:

* 7 of the top 10 items matched, including number 1, the UPADIII2.6 LED panels, with a peak quantity of 212 in both.
* Both approaches independently discovered that Rental PO costs are almost all $0.00. Both had to estimate spend instead of reading it.
* Both landed on exactly one clear BUY, FOH Looms, a $695 item we keep sub-renting. Everything expensive got a RENT.
* The dollar totals disagreed by almost 3x. The report estimated $348k. The database analysis put the same top 10 at roughly $121k. The report counts Rental PO quantities times a daily rate times billable days. The database analysis counted sub-rented quantities on realized quotes at the quoted price. The handful of vendor costs actually recorded in the data look more like the flatter database number. Neither figure is provably true spend.
* The database route surfaced things a fixed report cannot. Two items were sub-rented at a loss. Spend split across our AU, TX, and CA branches. Cheap accessories like snap pins, clamps, and cables get sub-rented by the hundreds even though we own thousands, which sounds like a location problem rather than a fleet problem.

Two fairness caveats. This agent already knows my Flex work from previous sessions, so it was not a perfectly blind test, even though I told it to work only from the dump. And the custom report took 90 minutes partly because it is a reusable artifact with parameters I can rerun next month. The database answer is a one-off analysis unless I save the queries.

Zellers' warning about this route is worth repeating. The Flex database has dead ends and mislabeled tables, and it only roughly matches what the UI shows. He has spent five years correlating the two, sometimes by making five clicks in the UI, pulling a backup, and diffing what changed. An agent can do that too, but it will burn a lot of tokens getting there. A universal Flex MCP, if anyone builds one, probably ends up based on database backups for exactly this reason, which means it inherits the same traps.

I also had the agent run the three questions that were still open, inventory that has not moved in a year, big clients who stopped booking, and job-level margin this quarter, against the same database dump. The pattern held. The queries were easy and the data underneath them was the problem. 236 of 322 equipment models have not moved in a year, mostly because this instance has almost no 2025 activity. And my "not moved" list measured last appearance on a realized quote, not last scan, and those are different questions. Scan records are the truer measure of movement, and joining inventory models to scan records is a short query in the database, even though the API makes you iterate model by model to get them. The one client who quoted over $50k last year and stopped booking turns out to be demo data. This quarter contains exactly one invoice, and in the last real quarter only 6% of rental lines had any cost recorded, so the stored margin is flattered by missing costs. An MCP server would have returned all of that through a nicer interface, with the same $0 Rental POs underneath.

## The scorecard

| # | Question | Route that answered it | Confidence |
|---|---|---|---|
| 1 | Top 10 sub-rentals, buy vs rent | Custom report (90 min, reusable) and database (about 7 min, one-off). They converged on the items and the one BUY, and diverged 3x on spend. Inventory Insights is closer still, untested here | Medium |
| 2 | Oversold in next 90 days | Flex built-in, Shortage Report by Group, for the list. The why, and the day-by-day movement behind it, needs more | High for the list |
| 3 | Inventory not moved in a year | Inventory Utilization Report export, Inventory Insights, or a database list in minutes. The sell decision needs context the data does not have | Medium-low |
| 4 | Big clients who stopped booking | Quotes or Customer Analysis report run twice and diffed, or a trivial query. This instance's data cannot support the question | Low |
| 5 | Job-level margin this quarter | Margin is stored per document. The underlying costs are mostly missing | Low |
| 6 | Shortages with no PO or transfer | Flex built-in | High |

The two questions Flex already answers are the two with high confidence, and even there, Flex answers the list, not the reasoning behind it. Everywhere else, the bottleneck was access to the data far less often than it was whether anyone entered the data in the first place.

## The conversation is the point

Talking this through with Zellers clarified what people are actually asking for. It is usually not an MCP server. It is a conversation with their data.

The old way is fixed screens, custom reports that dump data out, and an Excel wizard on staff who turns the dump into an answer. Every production company I know has that person. The new way people want is pair programming with the data: ask a hyper-specific question, see the result, notice it is not quite what you meant, refine it, and ask again.

Notice how much of this post was really about definitions. Does "moved" mean quoted, scanned out, or billed? Does "stopped booking" mean no quotes or no invoices? What is a day when your warehouses are in three time zones, and whose midnight counts? Does buy-versus-rent include storage, insurance, and maintenance? No tool answers those for you. The conversation is where you find out what you meant.

So here is the workflow I would actually recommend:

1. Start with the closest report or export you already have, even an imperfect one like the Inventory Utilization Report. A long list you can export beats a perfect answer you cannot get.
2. Hand the export, or a database backup, to an agent and iterate. Ask follow-ups. Make it show its assumptions and definitions.
3. Spot-check against a question you already know the answer to before you spend money on the result.
4. If you will ask the same question every month, turn the result into a custom report. If it gets complex, specific, or expensive to get wrong, take it to a specialist like Square Wave, who knows where the bodies are buried.

That last step gets better if you do the first three. People often arrive at Square Wave with a medium-specific idea of what they want. If you have already spent an hour refining the question with an LLM, arguing about definitions and looking at rough answers, you will get a better report and probably a cheaper one. The barrier to entry has dropped. That does not replace the specialist. It makes you a better customer.

## What I still cannot claim

I cannot claim these answers are correct. I do not know this instance's data well enough to spot a wrong answer by intuition, and the two methods disagreed on total spend by almost 3x while agreeing on which items mattered. Convergence between two LLMs is reassuring. It is not verification, because they could be making the same wrong assumption.

If you are going to spend real money based on an answer like this, test the method first on a question you already know the answer to, ideally one an existing report already answers, and see whether the agent reproduces it without being shown it. That is the experiment I should run next, and if there is interest, I will write it up.

Until then, my working order stands. Check Flex's built-in reports first, because two of my six questions were already answered. Use an LLM-built custom report for questions you will ask every month. Point an agent at an export or a database backup for ad-hoc questions, where you want it to explore, interview you, and show its assumptions. Build the MCP server when those routes stop being enough, which for most Flex users I suspect is later than they think.

One caution before you try any of this. I am not a security expert, and any time you use a cloud LLM there is a risk of your data being exposed to bad actors. The maximum-security version I know of is local LLM models on a machine disconnected from any network. Either way, be careful with sensitive data, and think twice before uploading a full database backup anywhere.

What is the question you keep trying to answer in Flex Rental Solutions? Tell me. I am collecting them, and the best ones will make good test cases for the known-answer experiment.
