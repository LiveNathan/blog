---
layout: post
title: "How to Get Answers to Your Business Questions From Flex Rental Solutions (Without Building an MCP Server)"
date: 2026-12-16 12:00:00 -0600
categories: [production-av, ai, flex-rental-solutions]
---

In a meeting last week, a production manager told me he was going to build his own MCP server for Flex Rental Solutions. I could tell he had no idea what he was getting into. His actual problem was simpler: he wanted answers to business questions from his Flex data.

Full disclosure: I have spent the last year doing custom report and development work for Square Wave, so I also wanted to see which of their reports might get the job done, and I am not a neutral party when I recommend them. After drafting this post, I asked for a second opinion from Zellers, who has spent over ten years building custom reports against Flex at Square Wave. His corrections made the post better and less tidy.

Everything below ran against Square Wave's development instance of Flex, with fake demo data that is weird in ways real data would also be weird.

## Six questions worth answering

These are the kinds of questions I hear from production AV companies running Flex:

1. What are the top 10 pieces of equipment we have sub-rented over the last 3 years, and does it make sense to buy instead?
2. Are we oversold on anything in the next 90 days?
3. Which rental inventory has not moved in a year and should be sold?
4. Which clients quoted more than $50k last year and stopped booking with us in the last 6 months?
5. What is our actual job-level margin after subrentals, labor, and discounts on every show we ran this quarter?
6. Which upcoming shortages in the next 90 days still do not have a Rental PO or transfer attached?

I tried the cheaper routes first, in this order: check whether Flex already answers it, try a custom report, then point an LLM at an export or the database.

## What building an MCP server would involve

MCP (Model Context Protocol) lets a chatbot call into your other apps. Building the Flex version yourself means deciding which of the hundreds of Flex API endpoints to expose, handling the rate limit, sorting out security for something that can read your whole rental business, and hosting it somewhere your team can reach. None of that is a single chat session.

Zellers added two things I had missed. Flex itself demoed an engineering preview of an MCP server at LDI last week, so the vendor version may arrive before your weekend project does. And the Flex API was built for Flex's own screens, not for answering questions. There is no single call that lists everything you own, no semantic search that knows speakers might be filed as line arrays or boxes, and no global list of scan records. An MCP server built on that API inherits all of it.

Someone has already built the MCP version. [Soundcheck Live](https://docs.soundchecklive.io/features/imports/coming-from-flex) lets an AI assistant read your Flex quotes, inventory, and contacts over MCP, in early access: three read-only lookups. Find a contact, list inventory, read a quote. None of it answers "what should I stop sub-renting?" Business questions are aggregates over history, and a tool that fetches one record at a time makes the model do the aggregating, one call at a time, over an API built for screens.

## First, check whether Flex already answers it

Two of the six questions were already answered. The Shortage Report by Group covers oversold items over the next 90 days, which the Resolve Shortages screen will not do. It also answers question 6: attach a Rental PO covering a shortage, even in Tentative status, and Flex clears the conflict and drops the item off the report, as long as the PO dates cover the quote dates. Anything still listed has no covering PO or transfer yet.

![Flex Rental Solutions Shortage Report by Group showing upcoming shortages](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-shortage-report-by-group.png)

Zellers' caveat: the report tells you that you are short, not why. A quote only reserves stock in certain statuses, a pull sheet under it may be partly prepped, units may be back from an early or mistaken return scan, and a sub-rental PO, purchase PO, or transfer in between may be partly received or partly shipped. Availability is the hard part of Flex for a reason.

The other four questions get partial answers. For sub-rentals, the Purchased Report excludes anything not sub-rented through a PO, does not aggregate across 3 years, and does not compare spend against purchase cost. Its Excel export is a print layout flattened into cells, 75 pages of it. An Excel power user can brute-force a partial answer in 20 to 30 minutes, once.

![Excel export of the Flex Rental Solutions Purchased Report, showing a print layout flattened into spreadsheet cells](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-excel-export.png)

For inventory that has not moved, the ROI dashboard shows the top grossing item when I want the opposite list, and the Inventory Revenue Report misses gear that never got quoted. Zellers pointed me at the built-in Inventory Utilization Report, which shows item count and days out. It lists everything, so export it and filter for items with no days out in your window.

For clients who stopped booking, run a quotes summary report twice, for 12 months and for 6, and cross-reference who dropped to $0. The Customer Analysis report does something similar for invoices, which answers a slightly different question and will not see quotes that never became bookings.

For job-level margin, I found no way inside Flex except opening each quote or invoice and reading its margin one job at a time. Discounts make it worse: there are several ways to enter them in Flex, and they do not all mean the same thing downstream.

## Second, try a custom report

Square Wave sells [custom reports for Flex](https://squarewave.com.au/custom-reports), including ready-made ones, and they will build a custom one if nothing fits. For question 5, the closest match is their [Global P&L report](https://squarewave.com.au/profit-loss-bundle), and even that was not a perfect fit for job-level margin across a quarter.

For questions 1 and 3, Zellers pointed me at Square Wave's [Inventory Insights](https://squarewave.com.au/inventory-insights). It works in unit-days (10 units for a week is 70 unit-days) and shows owned, sub-rented, scanned-out, and billed unit-days alongside PO expense, estimated sub-rental revenue, and average purchase cost. Estimated, because an invoice does not say which of the 12 speakers on it were sub-rented. That is much closer to a buy-versus-rent answer than anything I tried, though on large instances it can struggle to run unless you limit the folder or period. Buy versus rent also needs things Flex does not know: warehouse space, insurance, maintenance, expected life, today's purchase price. Some companies own almost nothing on purpose.

I also tried building a custom report for question 1 with an LLM. I gave Google Gemini two stock .jrxml reports and asked for a top-10 sub-rentals report. I expected it to fail. The first .jrxml compiled and ran on the first upload. Then Gemini flagged its own output: implied sub-rental spend of around $2.71 per LED tile. Almost every Rental PO in this instance has its line-item costs left at $0.00, so my v1 report was ranking the handful of items that happened to have a dollar figure typed onto an old PO.

Zellers confirmed this is not just demo data. In real production instances, people send Rental POs with $0 costs because the PO only needs to clear the shortage and get the job done. Entering the real cost pays off later, but not today, so it gets skipped. Then someone runs an analysis a year later and is surprised the output is garbage.

Gemini worked around it, mapping the pricing tables through a spike report and estimating spend at 50% of each item's USD Daily Base rate where no PO cost existed. After 4 versions and about 90 minutes, we had a clean report that turned $4,105 of recorded PO costs into roughly $348k of estimated 3-year demand.

For a report you run every month, 90 minutes of iteration is a massive win. For ad-hoc questions, 90 minutes per question does not fit.

![Flex Rental Solutions custom report ranking the top sub-rented equipment with a buy versus rent recommendation](https://raw.githubusercontent.com/LiveNathan/blog/main/assets/images/2026/flex-buy-vs-rent-report.png)

## Third, point an LLM at the database

For this route you need an agent that can run shell commands, plus MySQL and a copy of your data from Flex's Backup History. I handed an agent the 284 MB dump from our development instance and told it to work only from the dump. It imported all 592 tables, figured out that Rental POs are the sub-rental orders, and interviewed me before ranking anything. Top 10 by spend or by frequency? Spend, because I want to know if we are losing money.

About seven minutes later I had a ranked top 10. Comparing it with the custom report:

* 7 of the top 10 items matched, including number 1, the UPADIII2.6 LED panels, with a peak quantity of 212 in both.
* Both found that Rental PO costs are almost all $0.00, so both had to estimate spend.
* Both landed on exactly one clear BUY, FOH Looms, a $695 item we keep sub-renting. Everything expensive got a RENT.
* The dollar totals disagreed by almost 3x: $348k from the report, roughly $121k from the database. Neither figure is provably true spend.

The database route also surfaced things a fixed report cannot: two items sub-rented at a loss, spend split across our AU, TX, and CA branches, and cheap accessories sub-rented by the hundreds even though we own thousands, which sounds like a location problem rather than a fleet problem. Caveats: this agent already knows my Flex work, so it was not a blind test, and the database answer is a one-off unless I save the queries.

Zellers' warning about this route is worth repeating. The Flex database has dead ends and mislabeled tables, and it only roughly matches what the UI shows. He has spent five years correlating the two, sometimes by making five clicks in the UI, pulling a backup, and diffing what changed.

Questions 3, 4, and 5 against the dump told the same story. The queries were easy; the data was the problem. 236 of 322 equipment models have not moved in a year, mostly because this instance has almost no 2025 activity, and my list measured last appearance on a realized quote rather than last scan. The one big client who stopped booking is demo data. This quarter has exactly one invoice, and in the last real quarter only 6% of rental lines had any cost recorded. An MCP server would have returned all of that through a nicer interface, with the same $0 Rental POs underneath.

## The scorecard

| # | Question | Route that answered it | Confidence |
|---|---|---|---|
| 1 | Top 10 sub-rentals, buy vs rent | Custom report (90 min, reusable) and database (about 7 min, one-off). Converged on items and the one BUY, diverged 3x on spend. Inventory Insights is closer still, untested here | Medium |
| 2 | Oversold in next 90 days | Flex built-in, Shortage Report by Group, for the list. The why needs more | High for the list |
| 3 | Inventory not moved in a year | Inventory Utilization Report export, Inventory Insights, or a database list. The sell decision needs context the data does not have | Medium-low |
| 4 | Big clients who stopped booking | Quotes or Customer Analysis report run twice and diffed, or a trivial query. This instance's data cannot support the question | Low |
| 5 | Job-level margin this quarter | Margin is stored per document. The underlying costs are mostly missing | Low |
| 6 | Shortages with no PO or transfer | Flex built-in | High |

The two questions Flex already answers are the two with high confidence, and even there, Flex answers the list, not the reasoning behind it. Everywhere else, the bottleneck was whether anyone entered the data in the first place.

## The conversation is the point

Talking this through with Zellers clarified what people are actually asking for. It is usually not an MCP server. It is a conversation with their data.

The old way is fixed screens, report dumps, and an Excel wizard on staff who turns the dump into an answer. The new way people want is pair programming with the data: ask a hyper-specific question, see the result, notice it is not quite what you meant, refine it, ask again.

Notice how much of this post was really about definitions. Does "moved" mean quoted, scanned out, or billed? Does "stopped booking" mean no quotes or no invoices? What is a day when your warehouses are in three time zones, and whose midnight counts? No tool answers those for you. The conversation is where you find out what you meant.

The workflow I would actually recommend:

1. Start with the closest report or export you already have, even an imperfect one. A long list you can export beats a perfect answer you cannot get.
2. Hand the export, or a database backup, to an agent and iterate. Make it show its assumptions and definitions.
3. Spot-check against a question you already know the answer to before you spend money on the result.
4. If you will ask the same question every month, turn the result into a custom report. If it gets complex, specific, or expensive to get wrong, take it to a specialist like Square Wave.

People often arrive at Square Wave with a medium-specific idea of what they want. Spend an hour refining the question with an LLM first and you will get a better report, probably a cheaper one. The barrier to entry has dropped. That does not replace the specialist. It makes you a better customer.

## What I still cannot claim

I cannot claim these answers are correct. The two methods disagreed on total spend by almost 3x while agreeing on which items mattered, and convergence between two LLMs is not verification, because they could be making the same wrong assumption. Before spending real money on an answer like this, test the method on a question you already know the answer to. That is the experiment I should run next.

Until then, my working order stands. Check Flex's built-in reports first. Use an LLM-built custom report for questions you will ask every month. Point an agent at an export or a database backup for ad-hoc questions. Build the MCP server when those routes stop being enough, which for most Flex users I suspect is later than they think.

One caution. I am not a security expert, and any time you use a cloud LLM there is a risk of your data being exposed. Think twice before uploading a full database backup anywhere.

What is the question you keep trying to answer in Flex Rental Solutions? Tell me. I am collecting them, and the best ones will make good test cases for the known-answer experiment.
