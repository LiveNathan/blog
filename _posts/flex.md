# How to Get Answers to Your Business Questions From Flex Rental Solutions (Without Building an MCP Server)

Lots of Flex users are thinking to themselves, "I should use AI to build an MCP server,"" but is it really worth your time? Is there a faster more direct route?

Many people are using LLM chatbots to help with their work. The primary way that a chatbot can interface with your business apps is through a protocol called MCP (model context protocal). You make a few click and now ChatGPT can help you edit your Google Sheets and Claude can order you a pizza.

But is an MCP something that anyone could build in a single chat session and is it event the right tool for the job? To build a mcp server you'll need to consider security, which of the hundreds of Flex public and private API endpoints to call, how will you manage Flex's API rate limit, and where to host it so that other people in your team can use it.

But the question I'm really interested in is the second one: Is this the best tool for the job? Will it get me high quality answers to my business questions?

Maybe we should:
1. first check to see if we can answer any of these questions in Flex first, 
2. then consider a custom report
3. then query the database directly

## Business Questions

To make a plan we need a goal:

1. What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?
2. Are we oversold on anything in the next 90 days?
3. Which rental inventory hasn't moved in a year and should be sold?
4. Which clients quoted more than $50k last year and stopped booking with us in the last 6 months?
5. What's our actual job-level margin after subrentals, labor, and discounts on every show we ran this quarter?
6. Which upcoming shortages in the next 90 days still don't have a Rental PO or transfer attached?

### Check whether Flex already answers it

1. What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?

* Closest built-in option: Purchased Report
* Why it falls short:
  * Excludes anything not sub-rented via a PO.
  * Does not aggregate totals across 3 years, rank a top 10, or compare cumulative subrental spend against purchase cost.
  * Flex's Inventory Utilization Dashboard only tracks equipment lists in conflict-causing statuses (like pull sheets and manifests), not Rental PO frequency.

> Just download the Excel version and click PivotTable.

Flex's Excel export isn't a flat data table. It's a 75-page print layout flattened into cells.  Yes, an Excel power user can brute-force a partial answer in 20–30 minutes of manual cleanup, once. The second you want to combine it with replacement costs or ask a follow-up question, you're back at square one.

![Flex Excel export]({{ site.baseurl }}/assets/images/2026/flex-excel-export.png)

2. Are we oversold on anything in the next 90 days?

You could try Resolve Shortages, but it won't do 90 days.

![Flex Resolve Shortages]({{ site.baseurl }}/assets/images/2026/flex-resolve-shortages.png)

But with the Shortage Report by Group, you can do this. Success! That's one question down and one less question we need to worry about building an MCP server to resolve.

![Flex Shortage Report by Group]({{ site.baseurl }}/assets/images/2026/flex-shortage-report-by-group.png)

3. Which rental inventory hasn't moved in a year and should be sold?

With the ROI dashboard I can see the top grossing item, but not a list of the lowest grossing.

![Flex ROI dashboard]({{ site.baseurl }}/assets/images/2026/flex-roi-dashboard.png)

Next you could try running an Inventory Revenue Report. The Excel or CSV output is a little better and you could click PivotTable, but zero quantity items don't show up because the report runs against a quote or other financial document. You might be able to get the answer by cross referencing this report with a full inventory export, though.

4. Which clients quoted more than $50k last year and stopped booking with us in the last 6 months?

This one you could accomplish by running a quotes summary report twice, once for 12 months and once for the last 6 months the cross-reference them to see who dropped to $0, but I'm looking for a single step that I can easily run multiple times.

5. What's our actual job-level margin after subrentals, labor, and discounts on every show we ran this quarter?

The only way I can think to do this in Flex would be the look at the profit/margin on each individual quote or invoice.

6. Which upcoming shortages in the next 90 days still don't have a Rental PO or transfer attached?

Turns out this is another win for Shortage Report (By Group). I assumed I'd need a custom report for this one, so I tested it: as soon as you attach a Rental PO covering the shortage (even in Tentative status, as long as the PO dates cover the quote dates), Flex clears the conflict and drops the item off the report. That means anything still showing up on the report is an unresolved shortage with no covering PO or transfer yet.

2 down. 4 to go.

### Custom Report

My guess is that most people are not willing to write jrxml or download Jaspersoft Studio, so there are a couple of ways I can see you going this:

1. Buy one from Square Wave
2. Modify one of the Flex stock reports

Square Wave has a menu of reports you can choose from and if none of those fit then you can request a custom one. The closest one I could find is the Global P&L report for our "What's our actual job-level margin" question, but it's not a perfect fit.

So if we don't hire Square Wave to build a custom report then there's a chance that we can do it with a sturdy LLM and a copy of our database. 

1. What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?

Here's the prompt I tried:

> Help me answer this business question from my data in Flex Rental Solutions: "What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?". I have downloaded a similar report (purchased-report.jrxml and ReplacementCost.jrxml attached) to you give you a starting point. Generate the new jrxml report for me and I'll upload it and test it in my Flex instance. Interview me about anything that is unclear.

I used Google Gemini Carbon at medium thinking to give it a fair shot at a single-prompt solution. Going in, I fully expected it to fail. Flex has hundreds of database tables and thousands of foreign-key relationships, so I assumed two stock .jrxml files wouldn't be nearly enough context for an LLM to write valid SQL that actually compiled.

Then I had to eat my words. Not only did the first .jrxml compile and run on the very first upload with zero parameter setup because Gemini baked a rolling 3-year default date window straight into the XML—the output actually looked plausible at first glance.

There was just one problem: when I sent the CSV output back to Gemini to verify the math, it flagged that the implied sub-rental spend per unit was impossibly low (like $2.71 per LED tile). A quick spot-check in Flex confirmed why: in this Flex instance, Rental POs are used operationally to clear shortages, and almost every Rental PO has its line-item costs left at $0.00. My v1 report wasn't ranking our true top 10 sub-rentals—it was just surfacing the handful of items that happened to have a dollar figure typed onto an old PO.

![First version of the custom sub-rental report]({{ site.baseurl }}/assets/images/2026/flex-custom-report-v1.png)

At that point, I wasn't sure the question could even be answered from our data, so I asked Gemini to use its best judgment on a fallback methodology. That's when it did something genuinely clever: instead of guessing table names, it generated a tiny "spike" custom report (flex_schema_peek.jrxml) that queried Flex's INFORMATION_SCHEMA and exported the relevant table and column names to a CSV. Without installing Jaspersoft Studio or spinning up a local copy of our MySQL database, it mapped out Flex's multi-currency pricing tables on its own.

From there, we iterated through a fallback model that used actual PO cost when available and otherwise estimated wholesale sub-rental spend at 50% of each item's USD Daily Base rental rate (while stripping out Australian Dollar rates, road cases, and free accessories like safety cables and C-clamps).

So my initial instinct was half-right:

⚬ As a single-shot solution? No—real-world data quirks (like $0 Rental POs, muted package components, and multi-currency pricing tiers) will trip up a one-shot report almost every time.
⚬ With a few rounds of iteration? Yes, it actually works. You could theoretically hand an AI agent browser control and let it grind through the upload-export-debug loop autonomously, though I doubt many Flex users are brave enough to turn an LLM loose inside their live production instance.

After 4 versions (plus that schema-peek report) and about 90 minutes of back-and-forth, we landed on a clean, flat CSV report that genuinely answered the question—turning $4,105 of recorded PO costs into roughly $348k of estimated 3-year sub-rental demand. Had I kept tweaking it all afternoon, we probably could have dialed it in even further.

For a recurring monthly report, spending 90 minutes iterating with an LLM is a massive win—it makes custom .jrxml reporting accessible to normal humans without hiring a consultant or touching Jaspersoft Studio. Still, if the goal is a fast, flexible way to answer ad-hoc business questions on the fly, 90 minutes per question doesn't quite fit the bill.

![Top 10 sub-rented equipment buy vs rent report]({{ site.baseurl }}/assets/images/2026/flex-buy-vs-rent-report.png)

### 2. Skip the API entirely: point an LLM at the database

1. What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?

It will be difficult to do an entirely realistic test here because I have a development environment set up to do this exact kind of work, so at minimum you would need to download MySQL. Then head over to Backup History in Flex and download yesterday's backup. This will download a tarball which will unzip into a .mysql file, which you could immediately load into a SQL explorer.

For this you'll need something like Claude Code, Muse, Muse, DeepSeek Harness, Google Antigravity or similar — an agent that can run shell commands, not just a chatbot.

> Help me answer this business question from my data in Flex Rental Solutions: "What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?". I downloaded a backup of my Flex database at /Users/nathanlively/Downloads/esb/backup-work/swdev/swdev.mysql. MySQL is installed. Explore it and see if you can discover the answer to my question. Interview me about anything that is unclear. Avoid using any other Flex reference material on my machine. I want to see if you can do this with limited resources.

This is more hands off since the LLM can now work independently towards its goal. In my test the agent installed MySQL on its own VM, I handed it the 284 MB dump through Google Drive, and it imported all 592 tables and started exploring the schema on its own. It figured out that Rental POs are the sub-rental orders, that quote line items carry qty_subrented alongside cost and price, and that inventory items carry purchase and replacement costs — nobody told it any of that.

It did interview me first: top 10 by spend or by frequency? (Spend — I want to know if we're losing money.) Then it came back with findings I didn't ask for but needed: the "last 3 years" in this instance is really one year (almost everything is in 2024, nothing in 2025), and recorded sub-rental cost is mostly missing, so any spend ranking is partly an estimate. It asked five more questions about how to annualize and estimate; I didn't answer, so it proceeded with stated defaults.

About seven minutes after I asked the question, I had a ranked top 10. Comparing it with the custom report from the previous section is the interesting part:

* 7 of the top 10 items matched, including #1 (UPADIII2.6 LED panels, peak quantity 212 in both).
* Both approaches independently discovered that Rental PO costs are almost all $0.00, and both had to estimate spend instead of reading it.
* Both landed on exactly one clear BUY — FOH Looms, a $695 item we keep sub-renting — and RENT on everything expensive.
* The dollar totals disagreed by almost 3x ($348k estimated in the report vs ~$121k for the same top 10 from the database), because the report counts Rental PO quantities times a daily rate times billable days, while the database analysis counted sub-rented quantities on realized quotes at the quoted price. The handful of vendor costs actually recorded in the data look more like the flatter database number, but neither is provably "true spend."
* The database route surfaced things a fixed report can't: two items sub-rented at a loss, spend split across our AU/TX/CA branches, and cheap accessories (snap pins, clamps, cables) that we sub-rent by the hundreds despite owning thousands — probably a location problem, not a fleet problem.

Two fairness caveats. This agent already knows my Flex work from previous sessions, so it wasn't a perfectly blind test, even though I told it to work only from the dump. And the custom report took 90 minutes partly because it's a reusable artifact with parameters I can rerun next month; the database answer is a one-off analysis unless I save the queries.

So, do you need to build an MCP server to answer business questions from Flex? Based on this test: check Flex's built-in reports first (two of my six questions were already answered), use an LLM-built custom report for questions you'll ask every month, and point an agent at a database backup for ad-hoc questions where you want it to explore, interview you, and show its assumptions. The MCP server is the last resort, not the first step.

I also had the agent run the three questions that were still unanswered — inventory that hasn't moved in a year, big clients who stopped booking, and job-level margin this quarter — against the same database dump. The pattern was consistent: the queries were easy, the data underneath them was the problem. 236 of 322 equipment models "haven't moved in a year," mostly because this instance has almost no 2025 activity; the one client who quoted over $50k last year and stopped booking turns out to be demo data; and this quarter contains exactly one invoice, while in the last real quarter only 6% of rental lines had any cost recorded, so the stored margin is flattered by missing costs. An MCP server would have returned all of that through a nicer interface, with the same $0 Rental POs underneath.

Here's the scorecard for all six questions:

| # | Question | Route that answered it | Confidence |
|---|---|---|---|
| 1 | Top 10 sub-rentals, buy vs rent | Custom report (90 min, reusable) and database (~7 min, one-off); converged on items and the one BUY, diverged 3x on spend | Medium |
| 2 | Oversold in next 90 days | Flex built-in (Shortage Report by Group) | High |
| 3 | Inventory not moved in a year | Database list in minutes; sell decision needs context the data doesn't have | Medium-low |
| 4 | Big clients who stopped booking | Query is trivial; this instance's data can't support the question | Low |
| 5 | Job-level margin this quarter | Margin is stored per document; underlying costs mostly missing | Low |
| 6 | Shortages with no PO/transfer | Flex built-in | High |

The two questions Flex already answers are the two with high confidence. Everywhere else, the bottleneck was never access — API, report, or database — it was whether the data was entered in the first place.

One thing I can't claim: that these answers are *correct*. I don't know this instance's data well enough to spot a wrong answer by intuition, and the two methods disagreed on total spend by almost 3x while agreeing on which items mattered. Convergence between two LLMs is reassuring, but it's not verification — they could be making the same wrong assumption. If you're going to spend real money based on an answer like this, test the method first on a question you already know the answer to, ideally one an existing report already answers, and see if the agent reproduces it without being shown it. That's the experiment I should run next, and if there's interest, I'll write it up.

I'm not a security expert, but I should still point out that any time you use a cloud LLM then there is a risk of your data being exposed to bad actors. The maximum security way I know of to do this is to use local LLM models on a machine disconnected from any network. Either way, be cautious with your sensitive data.

