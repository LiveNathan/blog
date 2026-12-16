# How to Get Answers to Your Business Questions From Flex Rental Solutions (Without Building an MCP Server)

Lots of Flex users are thinking to themselves, "I should use AI to build an MCP server,"" but is it really worth your time? Is there a faster more direct route?

Many people are using LLM chatbots to help with their work. The primary way that a chatbot can interface with your business apps is through a protocol called MCP (model context protocal). You make a few click and now ChatGPT can help you edit your Google Sheets and Claude can order you a pizza.

But is an MCP something that anyone could build in a single chat session and is it event the right tool for the job? To build a mcp server you'll need to consider security, which of the hundreds of Flex public and private API endpoints to call, and where to host it so that other people in your team can use it.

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

![img.png](img.png)

2. Are we oversold on anything in the next 90 days?

You could try Resolve Shortages, but it won't do 90 days.

![shortages.png](../../../../Downloads/shortages.png)

But with the Shortage Report by Group, you can do this. Success! That's one question down and one less question we need to worry about building an MCP server to resolve.

![short.png](../../../../Downloads/short.png)

3. Which rental inventory hasn't moved in a year and should be sold?

With the ROI dashboard I can see the top grossing item, but not a list of the lowest grossing.

![CleanShot 2026-12-15 at 11.46.14.png](../../../../Downloads/CleanShot%202026-12-15%20at%2011.46.14.png)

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

I used Google Gemini Carbon at medium to give it a good chance of success in a single shot scenario. My guess is that it will fail because there are hundreds of tables and thousands of column relationships in Flex, but maybe the two examples I gave it will be enough for it to figure something out.

And now I have to eat my words. Not only did it compile and run without issue, but result looks pretty good. Unfortunately the report is misleading only because in this Flex instance all of the rental POs have a line item cost of $0.

![CleanShot 2026-12-16 at 09.59.18.png](../../../../Downloads/CleanShot%202026-12-16%20at%2009.59.18.png)

So I had a few more back and forth turns with the LLM and I asked it to just use its best judgement to come up with a fallback analysis for my special case. Then Gemini did something pretty clever. It created an spike custum report as a bridge to document the Flex database schema exported to CSV so that it could better understand my Flex data and decide what to do next. So it looks like I was initially correct. As a single shot solution, no, i likely won't work, but if you give it a few attempts, it might work. And of course if you gave it browser control it could just keep grinding until it figured it out, but I doubt and Flex users out there are confident enough in their LLM to let that happen.

Ultimately I might not be able to answer this specific business question just because  my rental POs are not set up to facilitate it.

After about 4 attempts and 90 minutes of work we finally got to a useful report. So it did answer my question and this feels like an accessible way that anyone could use to kind of brute force their own answers with custom reports, and if I needed to answer this question regularly like once a month the a custome report would be a good solution, but for the goal of having a flexible way to answer questions quickly, I'm going to say it doesn't quite fit the bill. 

I had it stop after 4 attempts, but I worked on it all day, it might have improved. 

![buy.png](../../../../Downloads/buy.png)



3. Which rental inventory hasn't moved in a year and should be sold?
4. Which clients quoted more than $50k last year and stopped booking with us in the last 6 months?
5. What's our actual job-level margin after subrentals, labor, and discounts on every show we ran this quarter?