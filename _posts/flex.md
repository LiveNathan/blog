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
6. Which upcoming shortages in the next 90 days still don't have a Rental PO or transfer attached?