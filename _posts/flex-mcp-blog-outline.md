# Flex Blog Post Outline (draft v1, Dec 14, 2026)

Working doc. Keyword Compass run settled Dec 14, 2026; SEO notes below are final.

## Title - my recommendation

Three candidates, ranked:

1. **"How to Get Answers to Your Business Questions From Flex (Without Building an MCP Server)"** - my pick. It contains the exact phrase people will search ("answers to your business questions", "Flex"), it names the MCP server so it catches that search too, and the parenthetical is the honest thesis. Honest AND clickable.
2. **"Stop Trying to Build a Flex MCP Server"** - the contrarian angle. Higher variance: stronger hook, but it reads as clickbait to anyone who hasn't been burned yet, and it risks alienating exactly the DIY-curious reader we want commenting. Save this energy for the intro and the video title, not the blog title.
3. **"How to Build a Flex MCP Server"** - most clicks, least honest. If we use it, the post must deliver within the first two screens: here's what building one actually involves, here's why you probably don't need to. Risk: readers feel baited, and Google notices the mismatch.

Video title can differ from the blog title - "Stop Trying to Build a Flex MCP Server" is a great *video* title.

## Audience

A project manager, sales manager, or ops person at a production AV rental company that runs Flex. They heard "MCP server" is how you connect AI to your business apps (Asana, HubSpot MCPs are famous). They want to answer questions like "which gear isn't getting used anymore?" without filing a ticket or paying $5k. They are not software developers.

## Hook

Start with three real business questions that Flex doesn't answer out of the box (unattributed, from the field):

- "What are the top 10 pieces of equipment we've sub-rented over the last 3 years - and does it make sense to buy instead?"
- "Are we oversold on anything in the next 90 days?"
- "Which rental inventory hasn't moved in a year and should be sold?"

Then the promise: every option for getting these answered, ranked by how fast you get to an answer - and where "build an MCP server" actually lands on that list (spoiler: last).

## Body - the ladder, fastest first

### 0. Check whether Flex already answers it
- Look in the app, ask on the Flex user forum, ask your Flex rep.
- Cost: an afternoon. Some questions genuinely do have a built-in answer.

Two of your three hook questions hold up well as things Flex doesn't answer out of the box, but question #2 ("Are we oversold on anything in the next 90 days?") will likely get pushback from experienced Flex users—Flex has built-in tools specifically for finding shortages, with one notable caveat around the 90-day window.

1. "What are the top 10 pieces of equipment we've sub-rented over the last 3 years — and does it make sense to buy instead?"

Verdict: Safe to keep. Flex does not answer this out of the box.

⚬ Closest built-in option — Purchased Report: Under Inventory Utility Reports, the Purchased Report lists items received via PO and can be filtered by date range and Resource Type (including Subrental).
⚬ Why it falls short:
⚬ It only captures items received through the formal PO process, excluding anything not sub-rented via a PO.
⚬ It outputs a flat line-item list (Item Name, Quantity, PO Number, Vendor, Purchase Date, Purchase Cost)—it does not aggregate totals across 3 years, rank a top 10, or compare cumulative subrental spend against purchase cost.
⚬ Flex's Inventory Utilization Dashboard only tracks equipment lists in conflict-causing statuses (like pull sheets and manifests), not Rental PO frequency.
⚬ Community confirmation: In a March 2024 Flex Community thread ("See how often an item is added to a Rental PO"), a user asked for essentially this report and was pointed to the Purchased Report filtered to Subrental, with the caveat that "likely a custom report would be a better fit".

2. "Are we oversold on anything in the next 90 days?"

Verdict: Risky as a hook question. Flex has multiple built-in ways to check shortages, so claiming it can't answer this out of the box will invite corrections.

⚬ Resolve Shortages page (Inventory > Resolve Shortages): You enter a From and To date range, and Flex lists all items with shortages on any Quote or Pullsheet within that window, letting you double-click straight into the Conflicts and Availability window.
⚬ Shortage Report (By Group): Built into Inventory Utility Reports, showing Conflicting Element, Inventory Group, Item Name, Start Date, Business Location, and Qty Short.
⚬ The 90-day catch: Flex's own documentation explicitly warns: "It is highly recommended that the period selected be no more than 30 days. For larger customers, the period should be shorter and limited by Business Location".
⚬ Inventory Requirements / Inventory Requirements Matrix Reports: Also show upcoming requirements and shortages, though Flex staff have noted in the community that they are legacy reports meant for Pull Sheets and ignore Warehouse Mute when run against Quotes (which can produce false positives if you haven't built Pull Sheets 90 days out).

How to handle it in the post:

⚬ Option A (Move it to Step 0): Use "Are we oversold in the next 30 days?" as your concrete example in Step 0 ("Check whether Flex already answers it"), pointing to Inventory > Resolve Shortages and the Shortage Report. That immediately earns credibility with Flex admins.
⚬ Option B (Sharpen the question): Keep a shortage question in the hook, but make it cross-functional in a way Flex's stock tools can't handle—for example, "Which shortages in the next 90 days are on confirmed, high-margin jobs that don't have a subrental PO linked yet?"

3. "Which rental inventory hasn't moved in a year and should be sold?"

Verdict: Safe to keep (with a minor footnote for serialized gear). There is no single built-in "zero-movement / dead stock" report across your full rental catalog.

⚬ Inventory Utilization Dashboard & Revenue Dashboard: Built into Flex, but they are accessed inside an individual Inventory Model one item at a time—useless for scanning an entire warehouse to discover which items sat idle.
⚬ Inventory Revenue Report (and Summary): Can be enabled as a Definition Level Report on Invoices or Quotes and shows quantity owned, quantity rented, purchase cost, revenue, and ROI. However, because it pulls from Invoice/Quote line items, items with zero activity don't naturally surface—you'd have to export your full catalog via the Inventory Export CSV and diff the two lists in a spreadsheet.
⚬ Unscanned Units Report: Flex's own blog once highlighted an Unscanned Units Report as a way to decide what inventory to sell or decommission, which is worth knowing about in case a reader mentions it—though it only covers serialized units tracked via scanning, missing non-serialized/bulk inventory and anything not scanned on manifests.

Suggested tweak to your outline

If you swap #2 out of the hook (or move it into Step 0 as the "yes, Flex actually does this—at least for 30 days" example), your hook stays 100% bulletproof against "well actually" comments from Flex consultants and ops managers. Good replacement candidates for the third hook slot—things Square Wave and Flex consultants routinely build custom reports for—include:

⚬ "Which clients quoted more than $50k last year and stopped booking with us in the last 6 months?"
⚬ "What's our actual job-level margin after subrentals, labor, and discounts on every show we ran this quarter?"
⚬ "Which upcoming shortages in the next 90 days still don't have a Rental PO or transfer attached?"







### 1. A custom report (Jaspersoft / JRXML)
- What it is: a hand-built SQL query wrapped in a report template, loaded into Flex, runnable on demand - great for polished output like proposals and quotes.
- Correction worth making: people assume custom reports are only automated-scheduled things; mostly they're run on demand.
- The real limitation is access: someone has to *build* it. That's the ~$5k custom-report route (link SquareWave's global reports page as the "buy this" option).
- And it answers *one* question. When the next question comes, you're back in the queue. No instant satisfaction.

Before diving into the four questions, there is one architectural catch in Flex Rental Solutions that makes or breaks this experiment: Flex's stock reports use two completely different data engines.

⚬ SQL-backed reports (mostly Global / Inventory Utility Reports) have a standard MySQL <queryString> embedded directly in the .jrxml. An LLM can read, modify, and add joins to these queries easily.
⚬ XML Data Producer reports (virtually all Definition-Level and Instance-Level financial reports) contain no SQL. Instead, they pass a Java bean parameter (XML_PRODUCER_BEAN_ID) to Flex's backend and query a pre-baked XML payload using XPath. An LLM cannot join new tables or pull missing database fields into an XML Data Producer .jrxml—to answer those questions, it has to strip out the XML producer and rewrite the report as a SQL-backed Global Report.

How to Download & Re-Upload .jrxml Files in Flex5

1. Download: Go to Main Menu > Reports, set the Show Only footer filter to Embedded Reports, click the Options Menu (three dots) on the target report, and select Download Source Code. (Requires the Download Source Code permission; Flex5 v1.1.0+ supports downloading definition-level embedded reports here as well.)
2. Re-upload & wire parameters: Go to Main Menu > Reports > Add New Custom Report, upload your edited .jrxml, and then click Options Menu > Configure Parameters—Flex does not auto-detect <parameter> tags from the XML, so date pickers and dropdowns must be bound manually. Ensure the file targets JasperReports 6.21.2 for Flex5's current report engine.

Question	Best Starting .jrxml	Report Scope & Engine	LLM Difficulty	Verdict
1. Top 10 Subrentals & Buy-vs-Rent	Purchased Report	Global / SQL	Medium	Helpful head start (SQL query is already right there)
2. Stale Inventory (0 Movement in 1 Yr)	Replacement Cost Report	Global / SQL	Medium–High	Helpful head start (do not use Inventory Revenue Report)
3. Lapsed >$50k Clients	Quotes Summary (or SQL rewrite)	Definition / XML Producer	High	Trap (XML producer can't run two date windows)
4. Multi-Show Actual Job Margin	Inventory Revenue Report (or Budget Summary)	Definition / XML Producer	High	Trap (lacks labor/subrental costs and multi-job rollup)

Question 1: Top 10 Subrentals Over 3 Years & Buy-vs-Rent Math

⚬ Best Stock Report Starting Point: Purchased Report (Global / Inventory Utility Report).
  ⚬ Runner-up: Replacement Cost Report (Global / Inventory Utility Report), which already pulls inventory models alongside Purchase Cost / Replacement Cost.
⚬ Where to Find & Download in Flex5: Main Menu > Reports → filter Show Only: Embedded Reports → locate Purchased Report → Options Menu > Download Source Code.
  ⚬ Datasource & subreport flags: Uses a direct MySQL query with no complex subreports—safe for an LLM to edit.
⚬ What the LLM Will Have to Change (Helpful Head Start):
  ⚬ What's already there: Date range parameters (Start Date, End Date), Resource Type filtering, and joins from Purchase Order line items to inventory models, vendors, quantities, and unit costs.
  ⚬ What the LLM must rewrite:
    1. Change the query from a flat transaction list into an aggregated GROUP BY on the inventory model with SUM(quantity) and SUM(extended_cost), ordered descending with LIMIT 10.
    2. Expand the WHERE clause beyond received POs (PO - Received) to also capture subrental-flagged line items on Quotes/Pull Sheets (for shows where ops added a subrental resource type without cutting a formal PO).
    3. Join the inventory model's purchase_cost / replacement_cost column and add a calculated field for Payback Ratio (Total 3-Yr Subrental Spend / Replacement Cost) to flag items where subrental spend exceeds purchase price.

Question 2: Rental Inventory With Zero Movement in 12 Months

⚬ Best Stock Report Starting Point: Replacement Cost Report (Global / Inventory Utility Report).
  ⚬ Runner-up: Threshold Qty Report - Greater Than (Global / Inventory Utility Report), which already queries active inventory models, on-hand counts, inventory groups, and purchase costs.
⚬ Where to Find & Download in Flex5: Main Menu > Reports → filter Show Only: Embedded Reports → locate Replacement Cost Report → Options Menu > Download Source Code.
  ⚬ Datasource & subreport flags: Uses a direct MySQL query. Do not download Inventory Revenue Report as your starting file—it runs on an XML Data Producer and structurally excludes items with zero quote/invoice activity.
⚬ What the LLM Will Have to Change (Helpful Head Start):
  ⚬ What's already there: The base query enumerating active rental inventory models, Inventory Group, Total Count (on-hand/allocated quantity), and Purchase Cost / Replacement Cost.
  ⚬ What the LLM must rewrite:
    1. Add a LEFT JOIN from the inventory model table to financial document line items (Quotes/Invoices) and/or warehouse scan logs filtered to the last 365 days (excluding canceled/archived statuses and non-revenue internal transfers).
    2. Filter with WHERE line_item.id IS NULL (or MAX(element.start_date) < DATE_SUB(CURDATE(), INTERVAL 1 YEAR)) so only dormant gear survives.
    3. Add a MAX(element.start_date) subquery for "Last Used Date" so ops can distinguish gear that sat idle for 13 months from gear untouched for 4 years.

Question 3: Clients Who Quoted >$50k Last Year and Stopped Booking in the Last 6 Months

⚬ Best Stock Report Starting Point: Quotes Summary (Definition-Level Report, typically enabled on Quotes).
  ⚬ Runner-up: Quotes Commission Report (Definition-Level Report), which already groups financial documents by Client and Account Manager/Sales Rep.
⚬ Where to Find & Download in Flex5: Main Menu > Reports → filter Show Only: Embedded Reports → locate Quotes Summary → Options Menu > Download Source Code.
  ⚬ Datasource & subreport flags: Major trap. Quotes Summary is a Definition-Level report backed by Flex's Financial Elements XML Data Producer, not SQL. Its parameters are bound to a single element definition (e.g., Quotes or Invoices) and a single date window at runtime.
⚬ What the LLM Will Have to Change (Trap — Requires Full SQL Rewrite):
  ⚬ Why starting from this .jrxml backfires: Because the stock .jrxml uses XPath against an XML stream filtered by Flex before the report renders, an LLM cannot compare "Last Year's Quotes" against "Last 6 Months' Confirmed Jobs/Invoices" inside that data source. It can only keep the .jrxml page header/styling, delete XML_PRODUCER_BEAN_ID, and write a brand-new SQL query from scratch.
  ⚬ What the new SQL must do: Query the element / financial document headers grouped by client_id using two conditional aggregations (CASE WHEN):
    1. SUM(CASE WHEN definition = 'Quote' AND YEAR(start_date) = YEAR(CURDATE()) - 1 THEN total_price ELSE 0 END) > 50000
    2. SUM(CASE WHEN status IN ('Confirmed', 'Invoiced', 'Closed') AND start_date >= DATE_SUB(CURDATE(), INTERVAL 6 MONTH) THEN 1 ELSE 0 END) = 0

Question 4: Actual Job-Level Margin (After Subrentals, Labor & Discounts) Across Every Show This Quarter

⚬ Best Stock Report Starting Point: Inventory Revenue Report (Definition-Level Report) or Budget Summary / Agreement Look A (Instance-Level Report).
  ⚬ Runner-up: Invoice List (Definition-Level Report), which summarizes top-level invoice totals across a date range.
⚬ Where to Find & Download in Flex5: Main Menu > Reports → filter Show Only: Embedded Reports → locate Inventory Revenue Report → Options Menu > Download Source Code.
  ⚬ Datasource & subreport flags: Trap. Both Inventory Revenue Report and Budget Summary / Agreement rely on Flex's Java XML Data Producers (financials budget summary / Financial Elements Data Producer). Furthermore, Inventory Revenue Report is built around inventory model purchase cost (ROI on owned gear), while Budget Summary is an Instance-Level report designed to run on one job at a time.
⚬ What the LLM Will Have to Change (Trap — Requires Full SQL Rewrite):
  ⚬ Why starting from this .jrxml backfires: Neither stock report joins a show's client Invoice to its child Rental POs (actual subrental vendor costs) or Crew/Timecard actuals (actual labor costs) across multiple projects in a single run. Also, Flex's built-in Profit/Margin view relies on default Cost fields populated on inventory/service models, which often differ from actual PO and payroll spend.
  ⚬ What the LLM must build instead: Discard the XML Data Producer and write a SQL-backed Global Report joining:
    1. Top-level Invoices (or confirmed Quotes) for the quarter to get Net Client Revenue (after line-item and block discounts).
    2. Child Purchase Orders (parent_element_id / project tree links) to sum actual Subrental & Buyout Costs.
    3. Child Labor / Crew Call / Timecard elements to sum actual Labor Costs, calculating (Net Revenue - Subrental Cost - Labor Cost) / Net Revenue per show.

Key Takeaway for Your Blog Post's Narrative Arc

Questions 1 and 2 prove that downloading a stock .jrxml and letting an LLM edit it works well when the stock report is a SQL-backed Global Report (Purchased Report, Replacement Cost Report). Questions 3 and 4 expose the hidden wall every Flex power user hits: as soon as a question spans multiple date windows, multiple document types (Quotes + Invoices + POs + Labor), or XML Data Producer reports, editing a stock .jrxml is just a disguised way of writing raw MySQL from scratch—which sets up Step 2 (pointing an LLM directly at your Flex MySQL backup) as the natural next step.











### 2. Skip the API entirely: point an LLM at the database
- The underrated direct route: dump or connect the MySQL database and let an LLM write the SQL. An agent that can *run* queries directly can even generate the report for you.
- Reality check: Flex's schema is messy and complex - 592 tables in the dev instance. The first thing the LLM does is a pile of exploratory queries just to find the data. That's real token cost, but it's still the fastest path from question to answer with zero software development.
- This is the route most people skip because the MCP-shaped tool wasn't involved.

### 3. The public API
- Brand new, thin: 8 endpoints. Fine for narrow jobs, not for open-ended questions.
- The rate limit is the trap: it's one bucket for the whole organization (Enterprise/GTS: 100,000 monthly / 10,000 daily / 2,000 hourly; Lite: no API at all). An agent that retries, explores, or loops can burn the daily quota in a morning - and then nobody at your company can use Flex's API, because it's shared.

### 4. The private API
- Request access and you get hundreds of endpoints. Also, by their own docs, essentially no hand-holding: the recommended discovery method is opening your browser dev tools and watching the network traffic.
- War story (credibility spine): three years ago, green developer, Postman open with a wall of tabs, chaining endpoint to endpoint to feed one call's output into the next, still not sure the answer was efficient. This was before LLM agents. It was hard.
- Chaining endpoints to answer one business question is the actual difficulty, and it doesn't disappear - it just moves.

### 5. The MCP server - and what it actually is
- What an MCP server is, in one paragraph, for a non-developer: a translator plug-in that lets your chatbot call a tool. The famous ones (Asana, HubSpot) work because someone already did the hard part of modeling that app's API.
- For Flex, the hard part IS the product: mapping hundreds of undocumented-in-practice endpoints, handling the shared rate limit (caching, batching, budgeting), and security (this thing can read your whole rental business; it needs real auth, scoped access, and audit).
- And an MCP server does not fix the last mile: the LLM still makes mistakes, and it still needs to know the schema to write good calls. If you wouldn't trust a junior employee with unsupervised database access, don't hand an MCP server to a chatbot without the same guardrails.
- When it IS worth it: you have several stable, repeated questions, someone technical to own it, and the custom-report queue can't keep up. Otherwise, option 2 gets you answers today.

### Close
- Re-rank the ladder in one table: time-to-first-answer, who can do it, recurring cost.
- The decision rule: name the question first. One question you'll ask weekly -> custom report. A stream of new questions -> LLM-on-the-database, graduate to MCP only if it earns it.
- CTA: "What's the question you keep trying to answer in Flex? Tell me - I'm collecting them." (Comment solicitation; that's what drove engagement before.)

## What goes in later (not v1)
- Screenshots / short demo walkthrough of option 2 - that's the follow-up YouTube video, where the video title can be the contrarian one.
- A minimal working Flex MCP repo as a lead magnet - only if comments and emails show people actually want it. Explicitly NOT building this now.

## SEO notes - Keyword Compass results (run settled Dec 14, 2026)

Full 1,113-row export: `/mnt/notes/research/flex-mcp-keyword-results-2026-12-14.csv`. Collection: "Flex MCP blog - US - 2026-12-14".

What the data says:

- **"Flex MCP server" has zero search demand.** The seed never returned a row. Confirms the whitespace is whitespace because nobody is searching for it yet - the phrase is unclaimed, but the post cannot rely on search traffic for that phrase.
- **The Flex anchor is "flex rental solutions" - 590/mo, difficulty 20.** "flex rental" is 1,300/mo but difficulty 62 and uncertain fit (car rentals pollute it). "flex rental software" 20/mo, difficulty 10. Use "Flex Rental Solutions" spelled out in title/H1 and throughout; that's the ranking fight worth having.
- **The real volume is the MCP definitional cluster, and it's informational:** "what is mcp in ai" 6,600/mo (diff 51), "mcp meaning ai" 1,300, "what is mcp server in ai" 1,000, "mcp server for ai" 170. "mcp server" itself is 60,500/mo but difficulty 66 and dominated by dev-tool sites - not our fight.
- **"text to sql" - 590/mo, difficulty 22.** Demand exists for the concept, though results skew data-science.
- **"rental inventory reports" - 10/mo.** Negligible.

Verdict: this post is authority and listening-post content, not SEO arbitrage. Optimize for "flex rental solutions" as the anchor phrase, and include one H2 phrased "What is an MCP server?" - it costs nothing and parks the post in the path of the big informational cluster. Keep the honest title (option 1). Publish for the audience we can reach directly (LinkedIn, Indie Hackers, YouTube), not for Google.

## Publishing plan
1. Blog post on nathanlively.com (or the new domain, when chosen) - v1 text only.
2. LinkedIn + Indie Hackers with direct-comment solicitation on publish day.
3. YouTube walkthrough video later - contrarian title, demos option 2 against a real question.
