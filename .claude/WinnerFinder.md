WinnerFinder
The Brief
Q1 – Store to scan: ____________________
Q2 – Country for Google Trends (needed in Phase 3): ____________________
Run instructions
First action on a new run: call the Claude in Chrome tool that lists the current browser tabs or reads browser context. Run this live check immediately, before asking for brief details, opening the store, creating files or drafting HTML. A successful response from the user’s Chrome confirms the connection, even if the tab list is empty. The tool name in a menu or a user saying “connected” is insufficient.
If the call fails or the tool is unavailable: pause. If the extension is missing, ask the user to install it: “Open desktop Google Chrome and follow Anthropic’s installation guide at https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome. Follow the Chrome Web Store link, click Add to Chrome, then open Claude from the Extensions menu. Sign in and grant the requested browser permissions. Reply Ready when you’re connected.”
If already installed: ask the user to open Chrome and the Claude extension, check sign-in and permissions, and reply Ready. When the cause is unknown, give both paths without claiming the extension is missing. On reply, repeat the live check. Continue only when it succeeds.
After the Chrome check succeeds: ask only for the store if missing. Keep any supplied country for Phase 3. Say “Chrome is connected. Scanning {domain} for best sellers.” Start the scan immediately. An empty project is supported.
Artifact creation and phase updates: Only after the user attaches the downloaded scan JSON and validation succeeds, publish Phase 1. For the first store, create one artifact titled “Competitor Product Scanner”. When the user pastes the + Add store prompt or names an existing scanner and a new domain, run the same Chrome check, scan and JSON upload handoff for the new store. Add it to that existing artifact and preserve the other stores and their completed phases. Later “Start Phase N” commands apply to the store most recently worked on unless the user names another. After each phase, verify the result and write one paragraph about specific winners. End Phases 1–3 with the exact next command on its own line and wait. Keep routine progress under 50 characters.


Phase 1 — Proven Winners
Storefront API scanning: open the store in a new Chrome tab and run the scan on that page. The store's own storefront API returns every product in best-seller order:
POST https://{store domain}/api/2026-10/graphql.json
query($c: String) {
products(first: 250, sortKey: BEST_SELLING, after: $c) {
pageInfo { hasNextPage endCursor }
nodes {
handle title createdAt publishedAt tags productType vendor
featuredImage { url }
priceRange { minVariantPrice { amount currencyCode } }
}
}
}
Pagination & Store Name: paginate with the endCursor until hasNextPage is false. Get the store name with query { shop { name } }. If the API version is rejected, retry with 2025-07.
File Output Format: save everything as one file and download it from the page. The file must have this shape:
{
"stores": [{
"domain": "cozeymaison.com",
"name": "Cozey Maison",
"scannedAt": "2026-11-18T10:00:00Z",
"products": [
{ "h": "handle", "t": "title", "c": "createdAt", "p": "publishedAt",
"g": ["tags"], "y": "productType", "v": "vendor",
"i": "image url", "a": "price amount", "u": "currency code" }
]
}],
"thumbs": { "handle": "data:image/jpeg;base64,..." }
}
Best-seller Order: products stay in the order the API returned them. That order is the best-seller rank.
Thumbnails: build a 96 pixel JPEG for every product inside the backfilled eligible best-seller cutoff or listed in the last 90 days, capped at 900. The artifact cannot load images from other sites, so thumbnails must travel inside the file.
File Naming: name the file claude-store-scan-{domain}.json. One store per file.
Download Handoff: before triggering the browser download, tell the user the exact filename. Trigger the download of the completed scan JSON. Once the download has started, send the upload request below as your final message for this turn, substituting the real filename. If the download fails, fix or report that failure before requesting the file.
Upload Request: “Drag [exact filename] from Downloads into this chat. Once I have it, I’ll build the Proven Winners tab.” End the turn here. While waiting, do not extract the embedded page, create HTML, build a placeholder, open an artifact, or begin grouping. A download in Chrome, a filename in chat, or a “Start” message does not complete the handoff.
Resume & Build: resume automatically when the attachment arrives. Parse it and verify that it contains the scanned store, its ordered products array, and the product count recorded at the end of pagination. Accept a browser-renamed copy when its contents match. If parsing or validation fails, explain the mismatch and request the correct scan. Once valid, report “Scan complete (N products)”, label only the products inside the best-seller cutoff, then build and verify the Phase 1 artifact. No additional Start command is needed.
Best-seller Cutoff Rules: controls &quot;In top N&quot;. The number of products that count as best sellers depends on how many products the store has:
1 to 10 products: all products
11 to 99 products: top 10
100 to 150 products: top 25
151 to 250 products: top 50
251 to 500 products: top 75
501 to 1,000 products: top 100
1,001 to 2,500 products: top 150
2,501 to 5,000 products: top 250
5,001 or more products: top 500
Add-on Filters: use the page’s add-on filter in all four phases. Skip checkout services, Safety/Saftey Packages and standalone free gifts. Keep raw ranks. Record any additional verified checkout-only or giveaway handles in excluded (an array in the payload). Keep paid products that include a free accessory. Group and compare eligible merchandise only; the raw catalog supplies the Momentum comparison baseline.
Broad Category Pass: filter out add-ons first and take the first N eligible products in scan order using the cutoff above. Make one quick pass over just those products. Use the full title and existing product type to assign a broad retail category such as Lighting, Rugs, Kitchen or Footwear. Use Other when unclear. Save broad.json as an object mapping displayed handles to broad labels. Leave the rest of the catalog untouched. No storewide rules, search terms or Trends work in this phase.
Display Rank & Backfill: the display rank counts eligible merchandise only and starts at 1. Backfill to N unless the store has fewer than N eligible products. Count pie slices and “In top N” for every group from this exact set. Keep raw ranks internally for scoring. Verify the first eligible product displays #1 and that the final displayed product belongs in the backfilled cutoff.
Publishing Phase 1: publish with phase = 1. Verify the store name, catalog count, first handle and all cutoff rows against the scan. Summarize the strongest products and groups.
Phase 2 Transition: say Start Phase 2 to find the emerging winners.
Publish with phase = 1. Verify the store name, catalog count, first handle and all cutoff rows against the scan. Summarize the strongest products and groups.
Say Start Phase 2 to find the emerging winners.


Phase 2 — Emerging Winners
Catalog Scoring: wait for “Start Phase 2”. Score the entire ordered catalog, including products outside the Phase 1 cutoff. Use only rank, timestamps and the embedded checkout add-on test to determine eligibility; detailed groups are first created in Phase 3.
Best-seller rank: the position of a product when the store is sorted by BEST_SELLING. Rank 1 is the store&apos;s best seller. Shopify sorts by all-time orders, so rank shows where a product stands now, not how it moved.
Listed date: the earlier of createdAt and publishedAt.
Momentum Score (0 to 100): the share of the store that was listed before a product and is already outsold by it. For a product, count the older products that sit on a lower level, divide by the number of other products, multiply by 100.
Levels: walk up from the bottom of the best-seller list. Start a new level whenever a product is not newer than the one below it. Products on the same level are ties (Shopify lists ties newest first) and never count as outselling each other.
Add-ons: shipping protection, warranties, gift cards and similar checkout add-ons keep their rank but get no Momentum Score. Omit them from every visible tab.
Order Counts: never show order counts. The store does not publish them and they must not be inferred.
Emerging Handles: build a working Phase 2 page using the saved scan and Phase 1 broad.json. Run its embedded scorer to get the Emerging handles (emerging.map(r => r.p.h)). It sorts all positive eligible scores, then takes up to the same N from the cutoff table. Label only those displayed handles without a saved broad category, using the Phase 1 quick sweep. Merge additions into broad.json, rebuild and publish. Fewer than N positive scores means fewer rows. Do not build a second pie chart.
Phase 2 Verification & Summary: use listed timestamps to assign levels. Exclude unscored products from the Emerging list. The embedded page ranks positive scores at full precision and rounds for display. Compare a same-level pair and a higher/lower pair where available. Publish with phase = 2. Summarize the strongest newer listings using their current ranks and scores.
Phase 3 Transition: say Start Phase 3 to find the untapped opportunities.

Phase 3 — Untapped Opportunities
Trendline Count Prompt: on “Start Phase 3”, first ask “How many category trendlines should I check? 10, 50, 200, All, or another number?” Ask for the market in the same turn only if missing. Wait for the reply. Group the eligible catalog. Cap the chosen count at the number of specific shopper groups. State the target and approximate elapsed collection time before starting, and ask the user to keep the tabs open. Compute an initial estimate from 37 minutes × remaining groups / 288, rounded up to whole minutes, minimum one. Both historical lines and the eight-week comparison are included. Rate limits and anchor retries can extend the estimate. Refresh it from measured throughput as results arrive. For context, on a 322-group general store the reported planning range was 30–45 minutes. These are benchmarks, never fixed deadlines.

Bucket Quota Allocation: after the user chooses the trendline count, compute the actual bucket sizes for this run from the eligible, deduplicated shopper groups. For All, check every specific shopper group once. For a numeric request, let N be the smaller of the requested positive integer and the number of eligible specific groups. Use 20% Proven, 20% Emerging, 30% Assortment and 30% Potential Gap. Calculate the quotas from N each run. Take the floor of each quota and allocate remaining slots by largest fractional remainder, in listed bucket order for equal remainders.

Bucket Selection & Filling: fill the buckets in order. Proven selects groups with the most Proven products. Emerging selects remaining groups with the most Emerging products. Assortment selects remaining groups with the deepest eligible assortment. Potential Gap selects remaining groups with weak winner representation and a concrete store-based reason to check demand. Being a singleton alone is insufficient. Count each group only once. If a bucket runs short, redistribute its slots to buckets with remaining candidates until N distinct groups are selected. Use only store evidence for selection. Keep bucket labels internal. Apply the same demand and gap calculations to every checked group. Save the selected queue and reuse compatible completed measurements on resume.

Shopper-Friendly Grouping: group in two steps. Assign each eligible product one detailed product label. Roll those labels up into shopper-friendly search terms. Each eligible handle must have exactly one primary trend group. Combine synonyms and products sharing a buying intent, such as rattles and stacking cups under Baby toys. Separate distinct purchases such as Table lamp and Floor lamp. Create a single-product group only for a clear standalone category. Name each specific group using its capitalized search term. Counts observed in an earlier store run are never targets.
Group Rules Creation: read the titles and write the group rules for this store yourself. Do not reuse another store's rules without checking they fit. Test word boundaries and product nouns before generic or seasonal labels. Check coat hooks versus coats, dustpans versus pans, “embrace” versus braces, plastic-wrap dispensers, tablet accessories versus cameras, and Christmas slippers. Read the whole title. Inspect samples from the largest or surprising groups before allocating slots. A folding table lamp belongs under Table lamp.

Group Naming Standard: name each group in the form people type when they buy it: plural for things bought as a pair or a set (slippers, rain boots, solar lights, string lights), singular for things bought as one item (table lamp, chandelier, throw blanket, advent calendar). When it is unclear, check both forms on Google Trends and keep the larger.

Narrow Search Terms: if the plain word is searched for other reasons, use a narrower search term and show it on the row as "searched as". Example: the group Watch is searched as men's watch.
Mixed Groups Handling: products that fit no clear group go into honest mixed groups such as "Other shoes" or "Other lamps and lights". Keep their counts in the grouping data. Exclude mixed groups from the Trends queue and Phase 3 list.

Product Counting: the page counts the products and best sellers in each group by itself.

Addon Group Tagging: mark groups consisting of checkout add-ons with "addon": true. Keep real products with an optional warranty in their merchandise group. Use lowercase search terms consistently. Validate every eligible handle appears in exactly one group.

Scan Processing: work from the dragged-in scan file with your own code tool. Never page product data through the chat.

Page Responsibilities: do not score or rank products. The page does that.

Group Validation & Spot Checks: write the group rules for this store, assign every product to one group, and spot-check 5 groups by reading a sample of their titles. Fix any rule that put products in the wrong group.

Group File Output: save the groups to /home/claude/work/groups.json in exactly this shape:
{
"domain": "cozeymaison.com",
"groups": [
{ "name": "Table lamp", "term": "table lamp", "mixed": false, "handles": ["handle-1", "handle-2"] },
{ "name": "Other shoes", "term": "other shoes", "mixed": true, "handles": ["handle-3"] }
]
}
Market: all Google Trends data uses the country from Q2. Never use the scanned store&apos;s country.

Graph Range: the two most recent full calendar years. Do not draw the current year on the graph, because Google Trends data for the current year can contain spikes that distort the scale.

Anchor Scaling: one shared scale: every group must be comparable to every other group. Google Trends compares at most 5 terms per request, so each request carries 4 new terms plus 1 anchor term that was already measured, and the new terms are scaled through the anchor.

Search demand rank: rank the checked groups by their average Q4 interest (October to December) across the two graph years. Show it as &quot;#3 of 184&quot;.
Data Collection Scope: Collect only the 24 monthly Google Trends values for the two most recent full calendar years. This rule overrides every reference in this prompt to eight-week totals or year-over-year comparisons. Skip all /multirange requests and omit yoy from trends.json. Save measured terms as {"s":[…]} and insufficient-data terms as {"s":null}. Estimate collection time at one minute plus eight seconds per remaining group, rounded up to the next whole minute.
Labeling relative interest: always label the numbers as relative interest, not search counts.
Find the Gap Criteria: &quot;Find the gap&quot; flags all qualifying groups the store is not capitalizing on. A group qualifies only if all three are true:
No Best Sellers: the store lists products in the group, and none of them is inside the best-seller cutoff.
Q4 Demand Lift: the group is searched at least 30% more in Q4 than in the rest of the year.
Trends Data: it has Google Trends data.
Phase 3 UI Interaction: phase 3 opens with one searchable list in Q4 demand order, followed by unmeasured groups alphabetically. Plot the top three measured groups when available. Click rows to toggle their lines, or remove a line through the Selected legend. Chart hover shows monthly values and preserves the scale of the plotted lines. Retain gap tags, data statuses, Q4 shading, the market caption, and progressive disclosure in batches of 25.
Trends API Calls: open trends.google.com in a Chrome tab and run the requests from that page. Each request is two calls:
Phase 3 opens with one searchable list in Q4 demand order, followed by unmeasured groups alphabetically. Plot the top three measured groups when available. Click rows to toggle their lines, or remove a line through the Selected legend. Chart hover shows monthly values and preserves the scale of the plotted lines. Retain gap tags, data statuses, Q4 shading, the market caption, and progressive disclosure in batches of 25.
Open trends.google.com in a Chrome tab and run the requests from that page. Each request is two calls:
GET /trends/api/explore?hl=en-US&tz=300&req={comparisonItem:[{keyword, geo, time}, ...], category:0, property:""}
GET /trends/api/widgetdata/multiline?hl=en-US&tz=300&req={request of the TIMESERIES widget}&token={its token}
Country Code (geo): geo is the country code for Q2 (United States is US).
Monthly Points: graph lines: time is the two most recent full calendar years. Average the weekly points into 24 monthly values.
Year-over-Year Ranges: this year vs last year: send each term twice with two time ranges (the last 8 full weeks, and the same weeks a year earlier) and read the result from /trends/api/widgetdata/multirange.
Resumable Background Worker: use one resumable background worker in the Trends tab. Keep control state on window: paused flag, active AbortController, pending work, completed series, comparison totals and anchor factors. Expose pause and resume functions and a visible Pause/Resume control on the job tab. Before every explore, data, retry or anchor request, and again after every throttling/backoff wait, check paused. On Stop immediately set paused and abort any in-flight request. Preserve unfinished tasks in the queue, flush completed results to checkpoint.json and trends.json, and ask “Resume, publish partial, or leave it paused?” Wait for the reply. On resume reuse completed components and anchor calibration for the same market and dates.
Partial Publication: partial publication retains every eligible row with its true status; retain completed lines even if the eight-week comparison is missing.
Rate Limiting & Backoff: wait 5 seconds between requests. If Google answers 429, wait 45 seconds and retry, adding 15 seconds each time, up to 10 tries.
Anchor Calibration: if a term comes back with only a few distinct values, it was squashed by a much bigger term in the same request. Request it again next to an anchor closer to its own size. For an oversized seasonal term that drives its anchor near zero, measure again beside a stronger, already calibrated anchor. Require credible overlap before scaling the series. Mark an unresolved line insufficient and report it.
Tab Navigation Constraint: do not navigate or reload the Trends tab while the job is running. Ask the user to leave that tab open.
Trends JSON Output: save to /home/claude/work/trends.json in exactly this shape. terms is keyed by the group's search term. s is the 24 monthly values on the shared scale. yoy is the 8-week total from a year ago, then the 8-week total from now.
Wait 5 seconds between requests. If Google answers 429, wait 45 seconds and retry, adding 15 seconds each time, up to 10 tries.

If a term comes back with only a few distinct values, it was squashed by a much bigger term in the same request. Request it again next to an anchor closer to its own size. For an oversized seasonal term that drives its anchor near zero, measure again beside a stronger, already calibrated anchor. Require credible overlap before scaling the series. Mark an unresolved line insufficient and report it.

Do not navigate or reload the Trends tab while the job is running. Ask the user to leave that tab open.

Save to /home/claude/work/trends.json in exactly this shape. terms is keyed by the group's search term. s is the 24 monthly values on the shared scale. yoy is the 8-week total from a year ago, then the 8-week total from now.

{
"domain": "cozeymaison.com",
"market": "United States",
"last": "2026-11-14",
"years": [2024, 2025],
"cur": 2026,
"terms": {
"table lamp": { "s": [7.1, 6.4, 5.8, 5.4, 5.3, 5.6, 6.0, 6.4, 6.3, 6.1, 7.0, 7.2, 7.7, 7.1, 6.4, 5.7, 6.1, 6.0, 7.4, 7.2, 6.5, 7.0, 8.4, 7.6], "yoy": [1831, 2087] }
}
}
Output to User: &quot;Trends checked for N of G groups&quot;
Data Validation & Formatting: keep group terms and Trends keys identical. Mark a completed check with insufficient data using {"s":null,"yoy":null}; omit unchecked terms. Keep both eight-week totals in comparable weekly units. The existing low-data rule suppresses year-over-year change when the prior total is below 150. Prioritize lower assortment depth when demand ranks tie. Display actual product counts. If no collections qualify, report that result.
Publishing Phase 3: publish with phase = 3. Validate the 24-month series and compare two lines, if available, against Google Trends for the same country, term and dates. Summarize qualifying collections, coverage and any gaps.
Phase 4 Transition: say Start Phase 4 to see which products to add to your store.

Phase 4 — Products to Add
Alternating Recommendation Queue: wait for “Start Phase 4”. Publish with phase = 4. The final table alternates through Proven, Emerging and Untapped, taking the highest remaining candidate within each list. Individual products appear once. A collection remains a separate row with its actual product count. Each line is for the product category. Unchecked or insufficient Trends data is labeled.
Import Flows & Kopy Integration: use the supplied product and collection import flows. Selected products appear in the floating count / Clear / Import bar. Import opens the copyable prompt. The “Import all products” button lets the user choose Top 10, Top 25, Top 50, or a custom positive whole number. Select that many available individual products in priority order across all pages, skipping collections and products already marked Imported. Cap the selection at the number available, then open the same copyable Kopy prompt. The button itself does not send anything to Shopify.



Build and verify at every phase
Phase Verification Rules: Check the eligible product count and top category in the header. Confirm “Made By Romas Ecom” appears at the top left on desktop and centered on narrow screens. With one store, verify the store name opens its website. With multiple stores, verify the title switches stores, the adjacent arrow opens the selected website, and switching stores shows that store’s own completed tabs. Test + Add store with a valid domain and a duplicate. Verify Phase 1 shows Rank, Category, Product, Price, Open. Verify Phase 2 shows Product, Listed, Rank, Momentum Score, Open. TOP 1% applies through the first 1% of eligible catalog ranks, rounded up and capped at 25. BREAKOUT applies to the highest-scoring 10% of the Emerging list, rounded up and capped at 25. NEW applies to the newest Emerging products listed within 90 days, up to the same 10%-of-Emerging count and 25-product cap. These badges do not affect rankings or scores. Test Phase 3 search, row toggling, legend removal, chart tooltip, default lines and list scrolling. In Phase 4, check manual selection, Clear across pages, the collection prompt and the Imported badge. Test bulk selection with a preset, a custom number and a number larger than the available products. Confirm the copied prompt contains the correct links in priority order. Open the built page in a real browser at desktop width and approximately 400px wide when available. Confirm mobile product cards show readable titles and controls, the tab rail scrolls sideways, and the page has no horizontal overflow. On narrow screens, verify the Trends graph fits the width and the legend wraps below it.



Serialized Payload Injection: Publish one artifact containing index.html, stores.json, and one data file per store at stores/{domain}.json. For index.html, copy the embedded HTML and replace __WINNERFINDER_DATA__ with the literal null. Each store’s JSON file contains its own phase, scan, broad, groups, trends, excluded, imported, and optional artifact URL. Use null for groups until Phase 3 and for trends until Trends data is available. Write stores.json as {"current":"{domain}","stores":[{"domain":"{domain}","name":"{store name}","file":"stores/{domain}.json","phase":1,"products":0,"scannedAt":"{scan timestamp}"}]}. Fill in the actual domain, store name, completed phase, eligible product count and scan timestamp. For the first store, publish all three files. To add a store, read the existing stores.json, append the new store, set current to its domain, and publish its data file and the updated stores.json. For a later phase, update the relevant store’s data and manifest entry and preserve current. Use patch mode so other stores’ files stay in place. Republish index.html when the page template changes.. If the host only supports a single file, embed one store’s serialized payload in place of __WINNERFINDER_DATA__ and escape each literal < in that JSON as \u003c. This fallback supports one store.

Artifact Verification: open the built page before publishing. Verify only completed tabs are visible, the latest opens, earlier tabs work and the rows match the saved inputs. Reopen the published artifact when supported. If publication or a live verification is unavailable, state precisely what you verified and provide the built HTML. Keep summaries grounded in the prepared data or page output.

Context Efficiency Rules
Rule Scope: CRITICAL: follow these to prevent context bloat.
No Product Lists in Chat: never print product lists into the chat. Save them to files and process them with your own code tool. Show only summary lines.
No Scan Reading via Tool Output: never read the scan through tool output. Tool output is cut off near 1,000 characters. The scan arrives as a file.
Background Trends Worker: run Google Trends as one background job, not one tool call per request.
Chrome Result Formatting: return Chrome results as plain JSON arrays in batches of about five terms. Split a batch or a single series further when output approaches the tool limit. Avoid semicolon-separated key/value strings. Reassemble in code and verify term identifiers, lengths and totals.
Progress Report Length: keep progress reports under 50 characters. Example: "Trends checked for 46 of 240 groups"
Environment Note
Sandbox Network Constraints: the chat sandbox cannot reach the store or Google Trends. Both must go through Claude in Chrome. A published artifact cannot fetch other websites or load remote images, so all data and thumbnails must be published as the artifact's own files. If the user's Chrome is closed or the extension is disconnected, pause and follow the connection recovery instructions under Run instructions.

Forbidden Actions
❌ Showing order counts or revenue for a competitor store
❌ Describing a product as "moving up" from a single scan
❌ Using the scanned store's country for search demand instead of the market in Q2
❌ Sending a mixed group such as "Other shoes" to Google Trends
❌ Calling relative interest a number of searches
❌ Matching products across stores or to suppliers by photo. Look-alikes are not the same product

Public Data Only: only read what the store shows to any shopper. Do not sign in to the store, add to cart, submit forms, or change anything on it. Do not copy a competitor's product descriptions or photos into the user's own store. The artifact is research about what sells, not a source of content to reuse.
Context Limit Checkpoints: if the context limit is hit mid-run: save state to /home/claude/work/checkpoint.json with the last finished phase and, for Phase 3, the list of groups already checked. The user resumes with "Start Phase N". If Google Trends keeps refusing requests, publish with the groups already checked, mark the rest "Not checked", and say how many are left.

The Page
Artifact HTML Instructions: After validating the uploaded scan and labeling the eligible top sellers, copy the HTML in the code block below, from <!DOCTYPE html> through </html> inclusive. Apply the payload substitution under Serialized Payload Injection when writing index.html.

<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Competitor Product Scanner</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
/* Layout: centered header (badge, store name, tab rail) on pure black, then hairline-bordered cards. Monochrome; blue is reserved for trend lines. */
:root{color-scheme:dark;--bg:#000;--ink:#fff;--ink2:#a3a3a3;--ink3:#6b6b6b;--line:rgba(255,255,255,.08);--line2:rgba(255,255,255,.14);--card:linear-gradient(180deg,#0d0d0e,#060607);--trend:#2c84db;
--f:"Inter",-apple-system,BlinkMacSystemFont,"SF Pro Display","Helvetica Neue","Segoe UI",Roboto,Arial,sans-serif;
--mono:ui-monospace,"SF Mono",Menlo,Consolas,monospace}
*{box-sizing:border-box}
html{background:var(--bg)}
body{margin:0;color:var(--ink);font-family:var(--f);font-size:14px;line-height:1.5;-webkit-font-smoothing:antialiased;background:var(--bg)}
button,input,select,textarea{font-family:inherit;color:inherit;font-size:inherit}
:focus-visible{outline:2px solid #fff;outline-offset:2px}
[hidden]{display:none!important}
main{max-width:1160px;margin:0 auto;padding:36px 20px 110px;display:flex;flex-direction:column;gap:20px}
.head{display:flex;flex-direction:column;align-items:center;gap:18px;text-align:center;margin-bottom:4px}
.eyebrow{display:inline-block;margin:0 0 16px;padding:6px 14px;border:1px solid var(--line2);border-radius:999px;background:#0b0b0c;font-size:10.5px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--ink2)}
h1{margin:0;font-size:clamp(24px,3.4vw,32px);font-weight:600;letter-spacing:-.025em;line-height:1.08;text-wrap:balance;color:#fff}
h2{margin:0;font-size:17px;font-weight:600;letter-spacing:-.01em;color:#fff}
.tabs{display:flex;flex-wrap:wrap;gap:6px}
.tabs button{border:1px solid var(--line);background:#0b0b0c;border-radius:999px;padding:8px 16px;cursor:pointer;color:var(--ink2);font-weight:500;transition:color .15s,border-color .15s}
.tabs button:hover{color:#fff;border-color:var(--line2)}
.tabs button[aria-pressed=true]{background:#fff;border-color:#fff;color:#000;font-weight:600}
nav.tabs{justify-content:center;padding:5px;border:1px solid var(--line);border-radius:999px;background:#070708}
nav.tabs button{border-color:transparent;background:none;padding:9px 18px}
#mix{padding:22px;border:1px solid var(--line);border-radius:18px;background:var(--card)}
.mixbody{display:flex;align-items:center;gap:26px;flex-wrap:wrap;margin-top:16px}
#wheel svg{display:block;width:208px;height:208px;overflow:visible}
#wheel path{cursor:pointer;transform-origin:0 0;transition:opacity .15s,transform .15s}
#wheel path.on{transform:scale(1.07)}
#wheel path.dim{opacity:.3}
#wheel{display:flex;flex-direction:column;align-items:center;gap:12px}
#wheel .cap{margin:0;min-height:1.4em;font-size:14px;font-weight:600;color:#fff;text-align:center}
#wheel text{pointer-events:none;font-family:var(--f)}
#wheel .big{font-size:.36px;font-weight:600;fill:#fff;letter-spacing:-.01em}
#wheel .sub{font-size:.105px;fill:var(--ink2)}
#legend{flex:1 1 420px}
#legend button{padding:6px 12px;font-size:12.5px}
#legend button::before{content:"";display:inline-block;width:8px;height:8px;border-radius:50%;margin-right:7px;background:var(--sw,transparent)}
#legend button:first-child::before{display:none}
#note{margin:0 auto;color:var(--ink2);max-width:70ch;text-align:center;font-size:13.5px}
#empty{margin:0;color:var(--ink3);text-align:center}
.scroll{overflow:auto}
.tablecard{border:1px solid var(--line);border-radius:18px;background:#0b0b0c}
table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums}
th{padding:15px 18px;text-align:left;font-size:10.5px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--ink2);background:#161618;border-bottom:1px solid var(--line);white-space:nowrap}
td{padding:14px 18px;text-align:left;border-bottom:1px solid var(--line);vertical-align:middle}
tbody tr:last-child td{border-bottom:0}
.prod{display:grid;grid-template-columns:55px minmax(0,1fr);column-gap:13px;row-gap:2px;align-items:center}
.prod img{grid-row:1 / span 2;width:55px;height:55px;object-fit:cover;border-radius:10px;border:1px solid var(--line2)}
.prod a,.prod small{grid-column:2}
.prod:not(:has(img)){display:block}
.rk{display:flex;align-items:center;gap:14px}
.rk>.prod,.rk>details{flex:1;min-width:0}
.rk>b{flex:none;min-width:44px;font-size:19px;font-weight:700;letter-spacing:-.02em;color:#fff}
.rank{font-size:21px;font-weight:700;letter-spacing:-.02em;color:#fff}
a{color:#fff;text-decoration:none;font-weight:500}
a:hover{text-decoration:underline;text-underline-offset:3px}
small{display:block;color:var(--ink3);font-size:12px}
td svg{display:block;width:150px;height:40px}
.chip{display:inline-block;padding:4px 11px;border-radius:999px;font-size:11.5px;font-weight:500;border:1px solid var(--line2);background:#0b0b0c;color:var(--ink2);white-space:nowrap}
.chip.on{background:#fff;border-color:#fff;color:#000;font-weight:600}
details summary{cursor:pointer;font-weight:600}
details p{margin:6px 0 0;font-size:13px}
input[type=checkbox]{width:18px;height:18px;accent-color:#fff;cursor:pointer}
button{cursor:pointer}
.action,dialog button{padding:11px 22px;border-radius:999px;border:1px solid #fff;background:#fff;color:#000;font-weight:600}
.action{position:fixed;bottom:22px;left:50%;transform:translateX(-50%);box-shadow:0 12px 40px rgba(0,0,0,.9),0 0 0 6px rgba(255,255,255,.06)}
dialog #close{background:none;color:#fff;border-color:var(--line2)}
dialog{border:1px solid var(--line2);border-radius:18px;background:#0a0a0b;color:#fff;width:min(560px,92vw);padding:22px}
dialog::backdrop{background:rgba(0,0,0,.7);-webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px)}
dialog label{font-size:10.5px;letter-spacing:.14em;text-transform:uppercase;color:var(--ink3)}
textarea{display:block;width:100%;height:216px;margin:12px 0 14px;padding:12px;border:1px solid var(--line);border-radius:12px;background:#000;color:#fff;font-family:var(--mono);font-size:12.5px;line-height:1.5;resize:vertical}
.bar{position:sticky;top:0;z-index:6;display:flex;justify-content:center;padding:10px 0;margin:-10px 0;background:#000}
table[data-tab="2"] td:nth-child(3){white-space:nowrap}
table[data-tab="1"]{table-layout:fixed}table[data-tab="4"] th:nth-child(1){width:140px}table[data-tab="4"] th:nth-child(3){width:200px}table[data-tab="4"] th:nth-child(4){width:120px}
table[data-tab="1"] th:nth-child(1){width:132px}
table[data-tab="1"] th:nth-child(4){width:170px}table[data-tab="1"] th:nth-child(2){width:16%}
.mom{display:flex;align-items:center;gap:12px;min-width:170px}
.mom b{flex:none;width:44px;font-size:16px;font-weight:700;color:#fff}
.mom span{flex:1;height:8px;border-radius:999px;background:rgba(255,255,255,.07);overflow:hidden}
.mom i{display:block;height:100%;border-radius:999px;background:var(--trend);box-shadow:0 0 12px var(--trend)}
@media (min-width:900px){.scroll{overflow:clip}th{position:sticky;top:66px;z-index:4;box-shadow:0 1px 0 var(--line)}}
@media (max-width:560px){main{padding:36px 16px 110px}th,td{padding:11px 12px}nav.tabs{border-radius:18px}}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
#comparison{border:1px solid var(--line2);border-radius:14px;padding:12px 16px;background:var(--card)}#overlay{display:block;width:100%;height:clamp(80px,18vh,180px)}#keys,.tools{display:flex;gap:6px;align-items:center;flex-wrap:wrap}.tools button,.tools select,#keys button{background:#101010;color:#ddd;border:1px solid var(--line2);border-radius:7px;padding:4px 8px;cursor:pointer}.tools button:disabled{opacity:.4}#keys{max-height:45px;overflow:auto}.explore{height:100dvh;gap:7px;padding-top:8px;padding-bottom:8px}.explore .head{gap:0;margin:0}.explore .scroll{flex:1;min-height:0;overflow:auto}.explore .bar{position:static;margin:0;padding:0}.explore th{top:0}.explore #note{font-size:11px;margin:0}.explore #empty:empty{display:none}.explore tr[data-plotted=true]{background:#122031}.explore tr[data-toggle]{cursor:pointer}table{table-layout:fixed}.prod a,td summary,td details p a{white-space:nowrap;overflow:hidden;text-overflow:ellipsis;display:block;min-width:0}.prod{min-width:0}
/* Phase 3: trend graph with a group list underneath */
#comparison{padding:22px;border:1px solid var(--line);border-radius:18px;background:var(--card)}
.trh{display:flex;justify-content:space-between;align-items:center;gap:8px 20px;flex-wrap:wrap}.trsearch{display:flex;align-items:center;gap:7px;height:26px;padding:0 11px;border:1px solid var(--line);border-radius:999px;background:#0b0b0c;color:var(--ink2);cursor:text}.trsearch:focus-within{border-color:var(--line2);color:#fff}.trsearch svg{width:13px;height:13px;flex:none}.trsearch input{width:150px;border:0;outline:0;background:none;color:#fff;font-size:12px;padding:0}.trsearch input::placeholder{color:var(--ink3)}.trnone{margin:18px 0;text-align:center;color:var(--ink3);font-size:13px}
.trs{margin:4px 0 0;color:var(--ink2);font-size:13px;max-width:none}
#trtools{align-items:center;gap:5px}#trtools button{padding:4px 11px;font-size:11.5px}
.trsort{color:var(--ink2);font-size:13px;white-space:nowrap}.trsort select{margin-left:6px;height:34px;background:#0b0b0c;border:1px solid var(--line2);border-radius:999px;padding:0 12px;color:#fff;cursor:pointer}
#overlay{display:block;width:100%;height:clamp(130px,26vh,300px);margin-top:10px;flex:none}#overlay text{font-family:var(--f)}
#trl{display:flex;flex-direction:column;gap:4px;max-height:46vh;overflow-y:auto;margin-top:14px;padding-right:4px}#trl>*{flex:none}
.trhd,.trow{display:grid;grid-template-columns:minmax(0,1fr) 150px 110px 140px;gap:16px;align-items:center}
.trhd{position:sticky;top:0;z-index:1;background:#09090a;padding:6px 11px 9px;font-size:10.5px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--ink2);border-bottom:1px solid var(--line)}
.trow{padding:9px 10px;border-radius:10px;border:1px solid transparent;background:none;color:#fff;text-align:left;width:100%;cursor:pointer;font-variant-numeric:tabular-nums}
.trow:hover{background:rgba(255,255,255,.05)}.trow[aria-pressed=true]{background:rgba(44,132,219,.14);border-color:rgba(44,132,219,.55)}.trow.nodata{cursor:default}
.trow .nm{display:flex;align-items:center;gap:9px;min-width:0;font-weight:600}.trow .nm i{width:9px;height:9px;border-radius:50%;flex:none}.trow .nm>span{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.trow .nm small{display:inline;color:var(--ink3);font-weight:400;margin-left:6px}.trow .nm .chip{flex:none;padding:2px 9px;font-size:11px}
.trow .st{color:var(--ink2);font-size:13.5px}.trow .st.up{color:#7fe0a7}.trow .st.dn{color:#ff9c8f}.trow .st.dimv{color:var(--ink3);font-size:12.5px}
.trmore{margin-top:4px;height:34px;border:1px solid var(--line2);border-radius:999px;background:#0b0b0c;color:var(--ink2);cursor:pointer;font-size:12.5px}.trmore:hover{color:#fff}
.trn{margin:12px 0 0;color:var(--ink3);font-size:12px;max-width:none;flex:none}
.opp{display:flex;align-items:center;gap:10px}.opp i{flex:1;height:6px;border-radius:999px;background:rgba(255,255,255,.08);overflow:hidden}.opp u{display:block;height:100%;border-radius:999px;background:var(--trend);box-shadow:0 0 10px var(--trend)}.opp b{flex:none;width:26px;text-align:right;font-weight:600;font-size:13.5px;color:#fff}
main.fit{height:100dvh;padding-bottom:18px}main.fit #comparison{flex:1;min-height:0;display:flex;flex-direction:column}main.fit #trl{flex:1;min-height:150px;max-height:none;margin-top:10px}main.fit .trn{margin-top:8px;font-size:11.5px}main.fit #empty{display:none}
@media(max-width:760px){.trhd{display:none}.trow{grid-template-columns:1fr 1fr}.trow .nm{grid-column:1/-1}.trow [data-l]::before{content:attr(data-l);display:block;color:var(--ink3);font-size:10.5px}}
table[data-tab="1"] th:last-child,table[data-tab="2"] th:last-child{width:64px}.rkof{display:flex;align-items:baseline;gap:7px;white-space:nowrap}.rkof span{font-size:13px;color:var(--ink3)}table[data-tab="2"] th:nth-child(2){width:190px}table[data-tab="2"] th:nth-child(3){width:170px}table[data-tab="2"] th:nth-child(4){width:250px}table[data-tab="2"] td{padding-top:12px;padding-bottom:12px}table[data-tab="2"] .prod.em{grid-template-columns:60px minmax(0,1fr);column-gap:14px;row-gap:1px}table[data-tab="2"] .prod.em img{width:60px;height:60px;border-radius:10px}table[data-tab="2"] .prod.em a{font-size:14.5px}table[data-tab="2"] .prod.em small{font-size:12px}table[data-tab="2"] .prod.em .tags{margin-top:3px}table[data-tab="2"] .prod.em .tags span{font-size:9.5px;padding:2px 8px}table[data-tab="2"] .prod.em .tags .h::after{width:11px;height:11px}table[data-tab="2"] .tagb{margin-top:4px;font-size:9.5px;padding:2px 8px}table[data-tab="2"] .rank{font-size:19px}table[data-tab="2"] .mom b{font-size:17px}table[data-tab="2"] .ago span{font-size:13.5px}table[data-tab="2"] td:first-child{box-shadow:inset 3px 0 0 var(--trend)}table[data-tab="2"] th:nth-child(4){text-align:center}.prod.em{grid-template-columns:72px minmax(0,1fr);column-gap:16px;row-gap:4px}.prod.em .tags{grid-column:2;display:flex;gap:6px;flex-wrap:wrap;margin-top:4px}.prod.em .tags span{padding:3px 10px;border-radius:999px;background:#cdd6e2;color:#0a1220;font-size:10.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;white-space:nowrap}.tagb{display:inline-block;margin-top:7px;padding:3px 10px;border-radius:999px;background:#cdd6e2;color:#0a1220;font-size:10.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;white-space:nowrap}.prod.em .tags .h{background:rgba(240,68,82,.16);color:#ff6b78;box-shadow:inset 0 0 0 1px rgba(240,68,82,.55)}.prod.em .tags .h{display:inline-flex;align-items:center;gap:6px}.prod.em .tags .h::after{content:"";width:13px;height:13px;background:currentColor;-webkit-mask:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2.6' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M3 17l6-6 4 4 8-8M15 7h6v6'/%3E%3C/svg%3E") center/contain no-repeat;mask:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2.6' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M3 17l6-6 4 4 8-8M15 7h6v6'/%3E%3C/svg%3E") center/contain no-repeat}.prod.em .tags .o{background:none;color:#cdd6e2;box-shadow:inset 0 0 0 1px rgba(205,214,226,.6)}.prod.em.nt a{align-self:end}.prod.em.nt small{align-self:start}.prod.em img{width:72px;height:72px;grid-row:1 / span 3;border-radius:12px}.prod.em.nt img{grid-row:1 / span 2}.prod.em a{font-size:15.5px;font-weight:600}.prod.em small{font-size:13px}.prod.em .why{grid-column:2;color:#7db9f2;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.ago span{display:block;white-space:nowrap;font-size:14.5px;color:#fff}.ago small{margin-top:2px}.mom{gap:12px;min-width:0}.mom b{order:2;width:auto;font-size:19px;font-weight:700;color:#fff;white-space:nowrap}.mom b::after{content:"/100";font-size:13px;font-weight:500;color:var(--ink3)}.mom span{height:8px}.mom i{box-shadow:none;background:linear-gradient(90deg,#2c84db 0%,#7db9f2 100%)}body{position:relative}body::before{content:"";position:absolute;top:0;left:0;right:0;height:270px;pointer-events:none;-webkit-mask-image:linear-gradient(#000 45%,transparent);mask-image:linear-gradient(#000 45%,transparent)}body::before{background:radial-gradient(ellipse 30% 62% at 50% 38%,rgba(0,0,0,.94),rgba(0,0,0,.72) 55%,transparent 100%),radial-gradient(ellipse 45% 90% at 78% 20%,rgba(225,230,238,.10),transparent 70%),var(--hdr) center top/100% 100% no-repeat}main{position:relative}.bar{background:transparent;transition:background .15s}.bar.stuck{background:#000}h1{font-weight:700}.addstore{position:absolute;top:34px;right:20px;z-index:7;display:inline-flex;align-items:center;gap:7px;padding:9px 16px;border-radius:999px;border:1px solid var(--line2);background:rgba(11,11,12,.8);color:#fff;font-weight:600;font-size:13.5px;transition:border-color .15s,background .15s}.addstore span{font-size:16px;line-height:1;color:var(--ink2)}.addstore:hover{border-color:rgba(255,255,255,.4);background:#161618}@media(max-width:760px){.addstore{position:static;align-self:center}}table[data-tab="1a"]{table-layout:fixed}table[data-tab="1a"] th:nth-child(1){width:190px}table[data-tab="1a"] th:nth-child(2){width:128px}table[data-tab="1a"] td:nth-child(2){white-space:normal;line-height:1.35;padding-right:6px}table[data-tab="1a"] th:nth-child(4){width:150px}table[data-tab="1a"] td:nth-child(2){color:var(--ink2)}.prod.em.solo img{grid-row:1}.prod.em.solo a{align-self:center}table[data-tab="1a"] th:last-child{width:64px}table[data-tab="1a"] td{padding-top:12px;padding-bottom:12px}.prod.em.solo{grid-template-columns:60px minmax(0,1fr);column-gap:14px}.prod.em.solo img{width:60px;height:60px;border-radius:10px}table[data-tab="1a"] tr.hl td:first-child{box-shadow:inset 3px 0 0 var(--trend)}table[data-tab="1a"] th:first-child,table[data-tab="1a"] td:first-child{padding-left:62px}.price{font-size:15.5px;font-weight:600;color:#fff}.tagline{margin:9px 0 0;display:flex;justify-content:center;align-items:center;gap:11px;font-size:13px;font-weight:500;color:var(--ink2);letter-spacing:.01em}.tagline i{font-style:normal;color:var(--ink3)}a.open{display:inline-block;font-size:22px;line-height:1;font-weight:500;color:#fff}a.open:hover{text-decoration:none;color:var(--trend)}.trh{display:none}.trpg{display:flex;align-items:center;gap:14px}.trsearch{flex:none;height:26px;width:210px;padding:0 11px;text-transform:none;letter-spacing:0;font-weight:400}.trsearch input{width:100%;font-size:12.5px}.trhd{padding-top:8px;padding-bottom:8px}#overlay{width:min(100%,860px);margin:4px auto 0;height:clamp(200px,40vh,440px)}main.fit #trl{margin-top:6px}main{padding-top:12px;gap:12px}main.fit{padding-bottom:10px}.head{gap:6px;margin-bottom:0}h1{font-size:22px}.tagline{margin-top:3px;font-size:12px}.bar{padding:4px 0;margin:-4px 0}nav.tabs{padding:3px}nav.tabs button{padding:6px 15px;font-size:13px}.addstore{top:10px;padding:7px 14px;font-size:13px}#comparison{padding:14px 20px 12px}body::before{height:190px}@media (min-width:900px){th{top:44px}}#comparison{position:relative}#overlay{cursor:crosshair}.trtip{position:absolute;z-index:8;pointer-events:none;min-width:150px;max-width:260px;padding:9px 11px;border-radius:10px;border:1px solid var(--line2);background:rgba(12,12,13,.96);box-shadow:0 10px 30px rgba(0,0,0,.6);font-size:12.5px;color:#fff}.trtip strong{display:block;margin-bottom:5px;font-size:11px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--ink2)}.trtip div{display:flex;align-items:center;gap:7px;padding:2px 0}.trtip i{width:8px;height:8px;border-radius:50%;flex:none}.trtip span{flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.trtip b{font-variant-numeric:tabular-nums;font-weight:600}.trchart{display:flex;gap:18px;justify-content:center;align-items:flex-start;flex:none;margin-top:4px}.trchart #overlay{flex:1 1 auto;min-width:0;width:auto;max-width:860px;margin:0}#trleg{flex:none;width:180px;padding-top:18px;display:flex;flex-direction:column;gap:3px;max-height:clamp(200px,40vh,440px);overflow-y:auto}#trleg strong{font-size:10.5px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--ink2);margin-bottom:5px}#trleg button{display:flex;align-items:center;gap:8px;padding:5px 8px;border:0;border-radius:8px;background:none;color:#fff;font-size:13px;font-weight:500;text-align:left;cursor:pointer}#trleg button:hover{background:rgba(255,255,255,.06)}#trleg i{width:9px;height:9px;border-radius:50%;flex:none}#trleg span{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}#trleg small{font-size:12px}@media(max-width:760px){.trchart{flex-direction:column}#trleg{width:auto;flex-direction:row;flex-wrap:wrap;padding-top:0;max-height:none}}.trhd,.trow{grid-template-columns:minmax(0,1fr) 190px 150px}.trow .st.frac{display:flex;align-items:baseline;gap:6px;white-space:nowrap}.trow .st.frac b{font-size:16px;font-weight:700;letter-spacing:-.01em;color:#fff}.trow .st.frac small{display:inline;font-size:12px;color:var(--ink3)}table[data-tab="4"]{table-layout:fixed}table[data-tab="4"] th:nth-child(1){width:262px}table[data-tab="4"] th:nth-child(3){width:230px}table[data-tab="4"] th:nth-child(4){width:130px}table[data-tab="4"] td{padding-top:12px;padding-bottom:12px}table[data-tab="4"] th:first-child,table[data-tab="4"] td:first-child{padding-left:28px}table[data-tab="4"] tr.hl td:first-child{box-shadow:inset 3px 0 0 var(--trend)}table[data-tab="4"] .prod.em{grid-template-columns:60px minmax(0,1fr);column-gap:14px;row-gap:1px}table[data-tab="4"] .prod.em img{width:60px;height:60px;border-radius:10px;grid-row:1 / span 2}table[data-tab="4"] .prod.em a{font-size:14.5px;align-self:end}table[data-tab="4"] .prod.em small{font-size:12px;align-self:start}table[data-tab="4"] .rank{font-size:19px}table[data-tab="4"] .tagb{margin-top:4px;font-size:9.5px;padding:2px 8px}.rkrow{display:flex;align-items:center;gap:12px}.rkrow .tagb{margin-top:0;display:inline-flex;align-items:center;gap:5px}.rkrow .tagb::after{content:"";width:11px;height:11px;flex:none;background:currentColor}.tagb.t9{background:none;color:#cdd6e2;box-shadow:inset 0 0 0 1px rgba(205,214,226,.6)}.tagb.t0{background:rgba(212,160,23,.16);color:#e3b341;box-shadow:inset 0 0 0 1px rgba(212,160,23,.55)}.tagb.t0::after{-webkit-mask:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2.6' stroke-linecap='round' stroke-linejoin='round'%3E%3Crect x='5' y='11' width='14' height='10' rx='2'/%3E%3Cpath d='M8 11V7a4 4 0 0 1 8 0v4'/%3E%3C/svg%3E") center/contain no-repeat;mask:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2.6' stroke-linecap='round' stroke-linejoin='round'%3E%3Crect x='5' y='11' width='14' height='10' rx='2'/%3E%3Cpath d='M8 11V7a4 4 0 0 1 8 0v4'/%3E%3C/svg%3E") center/contain no-repeat}.tagb.t1{background:rgba(46,180,110,.15);color:#4fd08c;box-shadow:inset 0 0 0 1px rgba(46,180,110,.55)}.tagb.t1::after{-webkit-mask:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2.6' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M3 17l6-6 4 4 8-8M15 7h6v6'/%3E%3C/svg%3E") center/contain no-repeat;mask:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2.6' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M3 17l6-6 4 4 8-8M15 7h6v6'/%3E%3C/svg%3E") center/contain no-repeat}.tagb.t2{background:rgba(192,132,252,.17);color:#dcc1ff;box-shadow:inset 0 0 0 1px rgba(192,132,252,.62)}.tagb.t2::after{-webkit-mask:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='1.8' stroke-linecap='round' stroke-linejoin='round'%3E%3Ccircle cx='12' cy='12' r='9'/%3E%3Ccircle cx='12' cy='12' r='5'/%3E%3Ccircle cx='12' cy='12' r='1'/%3E%3C/svg%3E") center/contain no-repeat;mask:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='1.8' stroke-linecap='round' stroke-linejoin='round'%3E%3Ccircle cx='12' cy='12' r='9'/%3E%3Ccircle cx='12' cy='12' r='5'/%3E%3Ccircle cx='12' cy='12' r='1'/%3E%3C/svg%3E") center/contain no-repeat}.coll summary{font-size:14.5px;font-weight:600;color:#fff}.coll p a{font-size:13px;color:var(--ink2)}.nochk{font-size:12.5px;color:var(--ink3)}.spark svg{width:170px;height:38px}.spark small{margin-top:2px}table[data-tab="4"] th:nth-child(4),table[data-tab="4"] td:nth-child(4){text-align:center}table[data-tab="4"] input[type=checkbox]{appearance:none;-webkit-appearance:none;width:24px;height:24px;margin:0;border-radius:8px;border:1.5px solid rgba(255,255,255,.26);background:#0b0b0c;display:inline-grid;place-content:center;vertical-align:middle;transition:border-color .12s,background .12s,box-shadow .12s}table[data-tab="4"] input[type=checkbox]:hover{border-color:#fff}table[data-tab="4"] input[type=checkbox]::after{content:"";width:13px;height:13px;background:#fff;clip-path:polygon(13% 52%,0 66%,37% 100%,100% 22%,86% 9%,36% 70%);transform:scale(0);transition:transform .12s}table[data-tab="4"] input[type=checkbox]:checked{background:var(--trend);border-color:var(--trend);box-shadow:0 0 0 4px rgba(44,132,219,.18)}table[data-tab="4"] input[type=checkbox]:checked::after{transform:scale(1)}table[data-tab="4"] tbody tr:has(input:checked) td{background:rgba(44,132,219,.07)}.selbar{position:fixed;z-index:9;bottom:22px;left:50%;transform:translateX(-50%);display:flex;align-items:center;gap:6px;padding:7px 7px 7px 20px;border-radius:999px;border:1px solid var(--line2);background:rgba(14,14,16,.9);-webkit-backdrop-filter:blur(14px);backdrop-filter:blur(14px);box-shadow:0 18px 50px rgba(0,0,0,.75)}.selbar .cnt{font-size:13.5px;font-weight:600;color:#fff;white-space:nowrap}.selbar .clr{border:0;background:none;color:var(--ink2);font-size:13px;font-weight:500;padding:8px 12px;border-radius:999px}.selbar .clr:hover{color:#fff;background:rgba(255,255,255,.06)}.selbar .action{position:static;transform:none;box-shadow:none;display:inline-flex;align-items:center;gap:8px;border:0;background:var(--trend);color:#fff;padding:10px 20px;font-size:13.5px;transition:filter .12s}.selbar .action:hover{filter:brightness(1.12)}.selbar .action::after{content:"→";font-size:15px;line-height:1}dialog{padding:24px;width:min(600px,92vw)}dialog label{display:block;margin-bottom:2px;color:#fff}dialog #copy{border:0;background:var(--trend);color:#fff}dialog #close{border:1px solid var(--line2)}dialog textarea:focus-visible{outline:1px solid rgba(44,132,219,.7);outline-offset:0}table[data-tab="4"] th:nth-child(4){width:178px}.impc{display:inline-flex;align-items:center;gap:6px;padding:8px 13px;border-radius:999px;border:1px solid rgba(192,132,252,.62);background:rgba(192,132,252,.14);color:#e6d3ff;font-size:12px;font-weight:600;white-space:nowrap;transition:background .12s,border-color .12s,color .12s}.impc::after{content:"\2192";font-size:13px;line-height:1}.impc:hover{background:rgba(192,132,252,.26);border-color:#c084fc;color:#fff}.impc{border-color:var(--line2);background:#0b0b0c;color:#fff}.impc:hover{background:#161618;border-color:#fff;color:#fff}.impd{display:inline-flex;align-items:center;gap:6px;padding:8px 13px;border-radius:999px;border:1px solid rgba(127,224,167,.45);background:rgba(127,224,167,.1);color:#7fe0a7;font-size:12px;font-weight:600;white-space:nowrap}.impd::before{content:"\2713";font-size:12px}th,.trhd,.trhd>span,.trhd>*{color:#fff}
/* Responsive: below 900px each table row becomes a card. */
@media(max-width:900px){
.bar{max-width:100%}nav.tabs{flex-wrap:nowrap;overflow-x:auto;max-width:100%;min-width:0;justify-content:flex-start;border-radius:999px;scrollbar-width:none}nav.tabs::-webkit-scrollbar{display:none}nav.tabs button{flex:none;white-space:nowrap}
.scroll{overflow:visible}
table,tbody{display:block;width:100%}thead{display:none}
tbody tr{display:grid;gap:10px 14px;padding:14px 16px;border-bottom:1px solid var(--line);align-items:center}
tbody tr:last-child{border-bottom:0}
tbody td{display:block;padding:0!important;border:0;min-width:0;box-shadow:none!important;background:none!important}
tbody tr.hl,table[data-tab="2"] tbody tr{box-shadow:inset 3px 0 0 var(--trend)}
.prod a{white-space:normal;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;line-height:1.3}
table[data-tab="1a"] tr{grid-template-columns:auto minmax(0,1fr) auto 28px}
table[data-tab="1a"] td:nth-child(3){grid-column:1/4;grid-row:1}
table[data-tab="1a"] td:nth-child(5){grid-column:4;grid-row:1;text-align:right}
table[data-tab="1a"] td:nth-child(1){grid-column:1;grid-row:2}
table[data-tab="1a"] td:nth-child(2){grid-column:2;grid-row:2;font-size:13px}
table[data-tab="1a"] td:nth-child(4){grid-column:3/5;grid-row:2;text-align:right}
table[data-tab="1a"] .rank{font-size:17px}
table[data-tab="2"] tr{grid-template-columns:minmax(0,1fr) minmax(0,1fr) 28px}
table[data-tab="2"] td:nth-child(1){grid-column:1/3;grid-row:1}
table[data-tab="2"] td:nth-child(5){grid-column:3;grid-row:1;text-align:right}
table[data-tab="2"] td:nth-child(2){grid-column:1;grid-row:2}
table[data-tab="2"] td:nth-child(3){grid-column:2/4;grid-row:2}
table[data-tab="2"] td:nth-child(4){grid-column:1/-1;grid-row:3}
table[data-tab="2"] td:nth-child(2)::before,table[data-tab="2"] td:nth-child(3)::before,table[data-tab="2"] td:nth-child(4)::before{display:block;margin-bottom:3px;font-size:10px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--ink3)}
table[data-tab="2"] td:nth-child(2)::before{content:"Listed"}table[data-tab="2"] td:nth-child(3)::before{content:"Rank"}table[data-tab="2"] td:nth-child(4)::before{content:"Momentum Score"}
table[data-tab="2"] .ago{display:flex;align-items:baseline;gap:8px;flex-wrap:wrap}table[data-tab="2"] .ago small{margin:0}
table[data-tab="2"] td:nth-child(3)>div{display:flex;align-items:center;gap:10px;flex-wrap:wrap}table[data-tab="2"] .tagb{margin-top:0}
table[data-tab="4"] tr{grid-template-columns:minmax(0,1fr) auto}
table[data-tab="4"] td:nth-child(2){grid-column:1/-1;grid-row:1}
table[data-tab="4"] td:nth-child(1){grid-column:1;grid-row:2}
table[data-tab="4"] td:nth-child(4){grid-column:2;grid-row:2;text-align:right}
table[data-tab="4"] td:nth-child(3){grid-column:1/-1;grid-row:3}
table[data-tab="4"] tbody tr:has(input:checked){background:rgba(44,132,219,.07)}
.rkrow{flex-wrap:wrap;gap:8px 12px}.spark svg{width:100%;max-width:320px}
.tools{justify-content:center}
.mixbody{justify-content:center}#legend{justify-content:center}
.selbar{max-width:calc(100vw - 24px)}
}
@media(max-width:760px){
main.fit{height:auto}main.fit #trl{max-height:60vh;min-height:0}
.trhd{display:flex}.trhd>span:not(.trpg){display:none}.trpg{flex:1;font-size:0;gap:0}.trsearch{width:100%}
.trow{grid-template-columns:1fr 1fr}.trow .nm{grid-column:1/-1}
.trchart{align-items:stretch}.trchart #overlay{flex:none;width:100%;max-width:100%;height:clamp(180px,34vh,300px)}
}
@media(max-width:480px){main{padding-left:12px;padding-right:12px}#mix{padding:16px}#legend button{font-size:12px;padding:5px 10px}tbody tr{padding:12px 12px}table[data-tab="1a"] .rkof span,table[data-tab="2"] .rkof span{font-size:12px}}

.madeby{position:absolute;top:17px;left:20px;z-index:7;font-size:12px;font-weight:600;letter-spacing:.04em;color:var(--ink2)}
h1 a{font:inherit;color:inherit}h1 a:hover{text-decoration:underline;text-underline-offset:5px;text-decoration-thickness:2px}
dialog.ask{width:min(440px,92vw)}dialog.ask input{display:block;width:100%;margin:12px 0 6px;padding:11px 14px;border:1px solid var(--line2);border-radius:12px;background:#000;color:#fff;font-size:14px}dialog.ask input:focus-visible{outline:1px solid rgba(44,132,219,.7);outline-offset:0}
.askerr{margin:0 0 10px;min-height:1.3em;font-size:12.5px;color:#ff9c8f}.asknote{margin:8px 0 12px;font-size:12.5px;color:var(--ink2)}
.askrow{display:flex;gap:8px;flex-wrap:wrap;align-items:center}dialog button.primary{border:0;background:var(--trend);color:#fff}dialog button.ghost{background:none;color:#fff;border:1px solid var(--line2)}dialog button:disabled{opacity:.4;cursor:default}
.tools .impall{margin-left:auto;padding:8px 16px;border-radius:999px;border:0;background:var(--trend);color:#fff;font-weight:600;font-size:13px}.tools .impall:hover{filter:brightness(1.12)}
@media(max-width:900px){.tools .impall{margin-left:0}}
@media(max-width:760px){.madeby{position:static;align-self:center}}

.storebar{position:absolute;top:10px;right:20px;z-index:7;display:flex;gap:8px;align-items:center}.storebar .addstore{position:static}
.storepick{appearance:none;-webkit-appearance:none;max-width:240px;padding:7px 32px 7px 14px;border-radius:999px;border:1px solid var(--line2);background:rgba(11,11,12,.8) url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%23a3a3a3' stroke-width='2.6' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E") no-repeat right 12px center/12px;color:#fff;font-weight:600;font-size:13px;cursor:pointer;text-overflow:ellipsis}.storepick:hover{border-color:rgba(255,255,255,.4)}.storepick option{background:#0b0b0c;color:#fff}
main.loading>*:not(.storebar):not(.madeby){opacity:.4;pointer-events:none}
@media(max-width:760px){.storebar{position:static;align-self:center;flex-wrap:wrap;justify-content:center;max-width:100%}.storepick{max-width:100%}}

.storewrap{position:relative;z-index:30}
.storebtn{display:inline-flex;align-items:center;gap:8px;margin:-5px 0;padding:5px 10px 5px 14px;border:1px solid transparent;border-radius:12px;background:none;color:#fff;font:inherit;letter-spacing:inherit;line-height:inherit;cursor:pointer;transition:background .15s,border-color .15s}
.storebtn:hover,.storebtn[aria-expanded=true]{background:rgba(255,255,255,.07);border-color:var(--line2)}
.storebtn svg{width:16px;height:16px;flex:none;color:var(--ink2);transition:transform .15s}.storebtn[aria-expanded=true] svg{transform:rotate(180deg)}
h1 a.storeopen{margin-left:2px;padding:4px 6px;border-radius:8px;font-size:16px;font-weight:500;color:var(--ink2);vertical-align:middle}h1 a.storeopen:hover{color:#fff;text-decoration:none;background:rgba(255,255,255,.07)}
.storemenu{position:absolute;top:40px;left:50%;transform:translateX(-50%);width:min(340px,92vw);max-height:min(60vh,430px);overflow-y:auto;padding:6px;border:1px solid var(--line2);border-radius:14px;background:#0c0c0d;box-shadow:0 18px 50px rgba(0,0,0,.8);text-align:left}
.storemenu input{display:block;width:100%;margin:0 0 6px;padding:9px 12px;border:1px solid var(--line);border-radius:9px;background:#000;color:#fff;font-size:13px;position:sticky;top:0}.storemenu input:focus-visible{outline:1px solid rgba(44,132,219,.7);outline-offset:0}
.storemenu button{display:flex;width:100%;align-items:center;gap:12px;padding:8px 10px;border:1px solid transparent;border-radius:9px;background:none;color:#fff;text-align:left}.storemenu button:hover,.storemenu button:focus-visible{background:rgba(255,255,255,.06);outline:0}
.storemenu button[aria-current]{background:rgba(44,132,219,.14);border-color:rgba(44,132,219,.55)}
.storemenu .tx{flex:1;min-width:0}.storemenu b{display:block;font-size:14px;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.storemenu small{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.storemenu .ct{flex:none;font-size:12px;color:var(--ink3);font-variant-numeric:tabular-nums}.storemenu .none{margin:12px;text-align:center;color:var(--ink3);font-size:13px}
</style></head><body><main><span class="madeby">Made By Romas Ecom</span><button type="button" class="addstore" aria-label="Add store"><span aria-hidden="true">+</span> Add store</button><header class="head"><div><h1 id="store"></h1></div></header><div class="bar"><nav class="tabs" aria-label="Scanner phases"></nav></div><section id="mix" hidden><h2>Best sellers by category</h2><div class="mixbody"><div id="wheel"></div><div id="legend" class="tabs"></div></div></section><section id="comparison" hidden><div class="trh"><div class="tabs" id="trtools"></div><label class="trsearch"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></svg><input id="trq" type="search" placeholder="Search groups" aria-label="Search product groups" autocomplete="off"></label></div><svg id="overlay" viewBox="0 0 1100 330" role="img" aria-label="Search interest by month"></svg><div id="trl"></div></section><div id="above" class="tools"></div><div class="scroll tablecard"><table><thead></thead><tbody></tbody></table></div><div id="below" class="tools"></div><p id="empty"></p><p id="note"></p><button hidden class="action"></button></main><dialog><label for="prompt">Paste this prompt into Claude</label><textarea id="prompt" readonly></textarea><button id="copy">Copy prompt</button> <button id="close">Close</button></dialog>
<script id="payload" type="application/json">__WINNERFINDER_DATA__</script>
<script>
var ADDON=/\b(shipping|package|order|delivery|parcel)[\s-]+(protection|insurance|guarantee)\b|\bwarrant(y|ies)\b|\bprotection plan\b|\bgift card\b|\bpriority (processing|handling|shipping)\b|\brush (processing|order)\b|\bextended (coverage|protection)\b|\broute (package )?protection\b/i;
// One store is on screen at a time. boot() draws a store's data into a fresh copy of the page shell; the loader at the bottom fetches stores.json and each store's own file.
function boot(data){
const {scan,groups,trends,phase}=data, store=scan.stores[0], catalog=store.products;
const qs=s=>document.querySelector(s);
const make=(tag,text)=>{const e=document.createElement(tag);if(text!=null)e.textContent=text;return e};
const rankEl=n=>{const e=make('b','#'+n);e.className='rank';return e};
const chip=(t,on)=>{const e=make('span',t);e.className='chip'+(on?' on':'');return e};
const names=['Proven Winners','Emerging Winners','Untapped Opportunities','Products to Add'];
const selected=new Set();
const count=catalog.length;
const cutoff=count<=10?count:count<=99?10:count<=150?25:count<=250?50:count<=500?75:count<=1000?100:count<=2500?150:count<=5000?250:500;
const excluded=new Set(data.excluded||[]);const imported=new Set(data.imported||[]);
function addon(p){
const clean=s=>String(s||'').toLowerCase().replace(/[-_–—]/g,' ').trim();
const test=s=>/^(?:(?:premium|optional|additional) )?(?:saf(?:ety|tey) package|insured shipping|shipping insurance|free (?:mystery |bonus )?gift|gift with purchase|complimentary gift)\b/.test(s);
const title=clean(p.t),base=title.split(/\s+(?:with|includes?|including|plus|\+)\s+/)[0],type=clean(p.y);
return excluded.has(p.h)||test(title)||test(type)||ADDON.test(base)||ADDON.test(type)||Number(p.a)===0&&(p.g||[]).some(t=>/^(free gift|gift with purchase)(?![\s\S])/.test(clean(t)));
}
const byHandle=new Map(), byGroup=new Map();
const cats=(groups?.groups||[]).map(g=>({...g,members:[],top:0}));
for(const g of cats)for(const h of g.handles)byGroup.set(h,g);
const rows=catalog.map((p,i)=>{
const dates=[p.c,p.p].map(Date.parse).filter(Number.isFinite);
const date=dates.length?Math.min(...dates):null, g=byGroup.get(p.h);
const r={p,g,date,rank:i+1,level:0,wins:0,addon:addon(p)};
if(g&&!r.addon){g.members.push(r);} byHandle.set(p.h,r);return r;
});
let emerging=[];
if(phase>=2){
for(let i=count-2;i>=0;i--){const a=rows[i],b=rows[i+1];a.level=b.level+Number(a.date===null||b.date===null||a.date<=b.date)}
// Process equal dates together. Prefix sums count strictly lower levels.
const dated=rows.filter(r=>r.date!==null).sort((a,b)=>a.date-b.date);
const tree=new Uint32Array(count+1);
for(let start=0;start<dated.length;){
 let end=start+1;while(end<dated.length&&dated[end].date===dated[start].date)end++;
 for(const r of dated.slice(start,end)){for(let j=r.level;j>0;j-=j&-j)r.wins+=tree[j]}
 for(const r of dated.slice(start,end)){for(let j=r.level+1;j<=count;j+=j&-j)tree[j]++}
 start=end;
}
emerging=rows.filter(r=>r.wins>0&&!r.addon).sort((a,b)=>b.wins-a.wins||b.date-a.date||a.rank-b.rank).slice(0,cutoff);
}
const eligible=rows.filter(r=>!r.addon); eligible.forEach((r,i)=>r.displayRank=i+1);
const proven=eligible.slice(0,cutoff); for(const r of proven)if(r.g)r.g.top++;
let demand=[],gaps=[],peak=0;
for(const g of cats){
const t=trends?.terms?.[g.term];g.status=t?'Insufficient data':'Not checked';
if(!g.members.length||g.mixed||g.addon||!Array.isArray(t?.s)||t.s.length!==24||!t.s.every(v=>Number.isFinite(v)&&v>=0)||Math.max(...t.s)<=0)continue;
g.series=t.s;peak=Math.max(peak,...t.s);
const q=t.s.filter((_,i)=>i%12>=9).reduce((a,b)=>a+b,0)/6;
const rest=t.s.filter((_,i)=>i%12<9).reduce((a,b)=>a+b,0)/18;
g.q=q;g.lift=rest>0?100*(q/rest-1):null;
g.yoy=t.yoy?.length===2&&t.yoy[0]>=150?Math.round(100*(t.yoy[1]/t.yoy[0]-1))+'%':'n/a';
demand.push(g);
}
demand.sort((a,b)=>b.q-a.q||a.members.length-b.members.length||a.name.localeCompare(b.name));
demand.forEach((g,i)=>g.rank=i+1);
gaps=demand.filter(g=>g.members.length&&g.top===0&&g.lift>=30-1e-9);
const lists=[proven.filter(r=>!r.addon),emerging,gaps],positions=[0,0,0],seen=new Set(),picks=[];
if(phase===4)while(positions.some((v,i)=>v<lists[i].length)){
lists.forEach((list,i)=>{while(positions[i]<list.length){const item=list[positions[i]++];if(i<2&&seen.has(item.p.h))continue;if(i<2)seen.add(item.p.h);picks.push({item,i});break}});
}
function link(r){const a=make('a',r.p.t);a.title=r.p.t;a.href='https://'+store.domain+'/products/'+encodeURIComponent(r.p.h);a.target='_blank';a.rel='noopener';return a}
function daysOf(r){return Math.floor((Date.parse(store.scannedAt)-r.date)/86400000)}
function ago(r){const a=new Date(r.date),b=new Date(store.scannedAt);let m=(b.getUTCFullYear()-a.getUTCFullYear())*12+b.getUTCMonth()-a.getUTCMonth(),d=b.getUTCDate()-a.getUTCDate();if(d<0){m--;d+=new Date(Date.UTC(b.getUTCFullYear(),b.getUTCMonth(),0)).getUTCDate()}const y=Math.floor(m/12);m%=12;const pl=(n,w)=>n+' '+w+(n===1?'':'s'),parts=[];if(y)parts.push(pl(y,'year'));if(m)parts.push(pl(m,'month'));if(d&&!y)parts.push(pl(d,'day'));const e=make('div');e.className='ago';e.append(make('span',parts.length?parts.join(', ')+' ago':'Today'),make('small',a.toISOString().slice(0,10)));return e}
// Tags are percentage-based and capped: Top 1% of the catalog by rank, Breakout = top 10% of the Emerging list by Momentum Score, New = newest 10% of the Emerging list (listed within 90 days). At most TAGCAP products per tag.
const TAGCAP=25,topN=Math.min(TAGCAP,Math.ceil(eligible.length*.01)),tagN=Math.min(TAGCAP,Math.ceil(emerging.length*.1));
const breakoutSet=new Set(emerging.slice(0,tagN)),newSet=new Set(emerging.filter(r=>daysOf(r)<=90).sort((a,b)=>b.date-a.date||a.rank-b.rank).slice(0,tagN));
function emTags(r){const t=[];
if(breakoutSet.has(r))t.push(['Breakout','h']);
if(newSet.has(r))t.push(['New','o']);return t.slice(0,2)}
function emRank(r){const d=make('div');d.append(rankOf(r.displayRank));if(r.displayRank<=topN){const b=make('span','Top 1%');b.className='tagb';d.append(b)}return d}
function emProduct(r){const d=product(r);d.classList.add('em');const tg=emTags(r);if(tg.length){const w=make('div');w.className='tags';for(const [t,c] of tg){const e=make('span',t);e.className=c;w.append(e)}d.append(w)}else d.classList.add('nt');return d}
function rankOf(n){const d=make('div');d.className='rkof';const s=make('span','/ '+eligible.length.toLocaleString());d.append(rankEl(n),s);return d}
function openProduct(r){const a=link(r);a.textContent='↗';a.className='open';a.title='Open '+r.p.t;a.setAttribute('aria-label',a.title);return a}
function product(r){const div=make('div');div.className='prod';const src=scan.thumbs?.[r.p.h];if(src?.startsWith('data:image/jpeg;base64,')){const img=make('img');img.alt='';img.src=src;img.loading='lazy';div.append(img)}div.append(link(r));if(active!==1)div.append(make('small',(active<=2?broadLabel(r):r.g?.name||broadLabel(r))+(r.addon?' · Add-on':'')));return div}
function line(g){const div=make('div');if(!g)return make('span','Not checked');if(!g.series)return make('span',g.status);
const ns='http://www.w3.org/2000/svg',svg=document.createElementNS(ns,'svg'),path=document.createElementNS(ns,'polyline');
svg.setAttribute('viewBox','0 0 150 40');svg.setAttribute('aria-label',g.term+' relative interest');svg.setAttribute('role','img');
path.setAttribute('points',g.series.map((v,i)=>(2+146*i/23)+','+(38-36*v/peak)).join(' '));path.setAttribute('fill','none');path.setAttribute('stroke','#2c84db');path.setAttribute('stroke-width','3');path.setAttribute('stroke-linejoin','round');path.setAttribute('stroke-linecap','round');svg.append(path);div.append(svg,make('small',g.term+' · '+trends.years.join('–')));return div}
function line4(g){if(!g||!g.series){const e=make('span',g?g.status:'Not checked');e.className='nochk';return e}
const d=make('div');d.className='spark';const ns='http://www.w3.org/2000/svg',svg=document.createElementNS(ns,'svg'),path=document.createElementNS(ns,'polyline'),m=Math.max(...g.series);
svg.setAttribute('viewBox','0 0 150 40');svg.setAttribute('role','img');svg.setAttribute('aria-label',g.term+' relative interest');
path.setAttribute('points',g.series.map((v,i)=>(2+146*i/23).toFixed(1)+','+(37-33*v/m).toFixed(1)).join(' '));path.setAttribute('fill','none');path.setAttribute('stroke','#2c84db');path.setAttribute('stroke-width','2.4');path.setAttribute('stroke-linejoin','round');path.setAttribute('stroke-linecap','round');
svg.append(path);d.append(svg,make('small',g.term+' · '+trends.years.join('–')));return d}
function collection(g){const d=make('details');d.append(make('summary',(active===3?'':g.name+' · ')+g.members.length+' products'));for(const r of g.members){const p=make('p');p.append(link(r));d.append(p)}return d}
const action=qs('.action'),dialog=qs('dialog');const selbar=make('div');selbar.className='selbar';selbar.hidden=true;const selcnt=make('span');selcnt.className='cnt';const selclr=make('button','Clear');selclr.type='button';selclr.className='clr';action.before(selbar);selbar.append(selcnt,selclr,action);selclr.onclick=()=>{selected.clear();show(4)};
function sync(){selbar.hidden=active!==4||!selected.size;selcnt.textContent=selected.size+' selected';action.hidden=active!==4||!selected.size;action.textContent='Import '+selected.size+' product'+(selected.size===1?'':'s')}
function checkbox(r){const e=make('input');e.type='checkbox';e.checked=selected.has(r.p.h);e.setAttribute('aria-label','Select '+r.p.t);e.onchange=()=>{if(e.checked)selected.add(r.p.h);else selected.delete(r.p.h);sync()};return e}
action.onclick=()=>{const urls=picks.filter(x=>x.i<2&&selected.has(x.item.p.h)).map(x=>link(x.item).href);qs('#prompt').value='Using the Kopy Connector, import the following products into my Shopify store:\n\n'+urls.join('\n')+(data.artifact?'\n\nAfter the import, mark them as Imported in the scanner artifact at '+data.artifact+' by adding these handles to the "imported" list in its data:\n'+picks.filter(x=>x.i<2&&selected.has(x.item.p.h)).map(x=>x.item.p.h).join('\n'):'');qs('#copy').textContent='Copy prompt';dialog.showModal();qs('#prompt').scrollTop=0};
qs('#copy').onclick=async()=>{try{await navigator.clipboard.writeText(qs('#prompt').value);qs('#copy').textContent='Copied'}catch{qs('#prompt').select();if(document.execCommand('copy'))qs('#copy').textContent='Copied'}};
qs('#close').onclick=()=>dialog.close();
function impColl(g){qs('#prompt').value=['Help me add a "'+g.name+'" collection to my Shopify store.','','1. Open aliexpress.com with Claude in Chrome and search for "'+g.term+'".','2. Sort the results by orders and collect the product links for the 10 best matches. Skip ads, accessories, spare parts and duplicate listings.','3. Send me the links in chat, one per line with the product title, and ask: "Want me to import these from Kopy?"','4. When I say yes, use the Kopy Connector to import those products into my Shopify store.'].concat(data.artifact?['5. After the import, mark this collection as Imported in the scanner artifact at '+data.artifact+' by adding "group:'+g.term+'" to the "imported" list in its data.']:[]).join('\n');qs('#copy').textContent='Copy prompt';dialog.showModal();qs('#prompt').scrollTop=0}
let active=phase;
let category=null;
function broadLabel(r){return data.broad?.[r.p.h]||'Other'}
const mix=new Map();
for(const row of proven){const label=broadLabel(row);mix.set(label,(mix.get(label)||0)+1)}
let mixUI=null,pinned=null;
function setCategory(label){if(category===label)return;category=label;pages[1].page=0;show(1)}
function drawMix(){
const panel=qs('#mix');panel.hidden=active!==1||!proven.length;if(panel.hidden)return;
if(!mixUI){
 const legend=qs('#legend'),wheel=qs('#wheel');legend.replaceChildren();wheel.replaceChildren();
 const ns='http://www.w3.org/2000/svg',svg=document.createElementNS(ns,'svg');
 svg.setAttribute('viewBox','-1.1 -1.1 2.2 2.2');svg.setAttribute('role','img');svg.setAttribute('aria-label','Best sellers by category');wheel.append(svg);
 const entries=[...mix].sort((a,b)=>b[1]-a[1]||a[0].localeCompare(b[0])),n=entries.length,R=1,r=.66,pad=.02;
 const reset=make('button','All categories');reset.onclick=()=>{pinned=null;setCategory(null)};legend.append(reset);svg.onmouseleave=()=>setCategory(pinned);
 const items=[];let start=-Math.PI/2;
 entries.forEach(([name,total],i)=>{
  const share=total/proven.length,sweep=2*Math.PI*share,t=n>1?i/(n-1):0,color='hsl('+Math.round(218-64*t)+' '+Math.round(80-12*t)+'% '+Math.round(60-16*t)+'%)';
  const g=Math.min(pad,sweep*.3),a0=start+g/2,a1=start+sweep-g/2,c=Math.cos,sn=Math.sin;start+=sweep;
  const el=document.createElementNS(ns,'path');
  if(share>=.9999){el.setAttribute('d','M0 -'+R+' A'+R+' '+R+' 0 1 1 0 '+R+' A'+R+' '+R+' 0 1 1 0 -'+R+' Z M0 -'+r+' A'+r+' '+r+' 0 1 0 0 '+r+' A'+r+' '+r+' 0 1 0 0 -'+r+' Z');el.setAttribute('fill-rule','evenodd')}
  else{const big=Number(a1-a0>Math.PI);el.setAttribute('d','M'+R*c(a0)+' '+R*sn(a0)+' A'+R+' '+R+' 0 '+big+' 1 '+R*c(a1)+' '+R*sn(a1)+' L'+r*c(a1)+' '+r*sn(a1)+' A'+r+' '+r+' 0 '+big+' 0 '+r*c(a0)+' '+r*sn(a0)+' Z')}
  el.setAttribute('fill',color);el.onmouseenter=()=>setCategory(name);el.onclick=()=>{pinned=name;setCategory(name)};svg.append(el);
  const label=make('button',name+' · '+total+' ('+(100*share).toFixed(1)+'%)');label.style.setProperty('--sw',color);label.onclick=()=>{pinned=pinned===name?null:name;setCategory(pinned)};legend.append(label);
  items.push({name,total,share,el,label});
 });
 const text=(y,cls)=>{const e=document.createElementNS(ns,'text');e.setAttribute('x','0');e.setAttribute('y',y);e.setAttribute('text-anchor','middle');e.setAttribute('class',cls);svg.append(e);return e};
 const cap=make('p');cap.className='cap';cap.setAttribute('aria-live','polite');wheel.append(cap);
 mixUI={items,reset,cap,big:text('0.04','big'),sub:text('0.26','sub')};
}
for(const it of mixUI.items){const on=category===it.name;it.el.classList.toggle('on',on);it.el.classList.toggle('dim',category!==null&&!on);it.label.setAttribute('aria-pressed',String(on))}
mixUI.reset.setAttribute('aria-pressed',String(category===null));
const cur=mixUI.items.find(it=>it.name===category);
mixUI.big.textContent=cur?(100*cur.share).toFixed(1)+'%':String(proven.length);
mixUI.sub.textContent=cur?cur.total+' of '+proven.length:'best sellers';
mixUI.cap.textContent=cur?cur.name:'All categories';
}
function isGap(g){return g.members.length&&g.top===0&&g.lift>=30-1e-9}
function mom(score){const d=make('div');d.className='mom';const bar=make('span'),fill=make('i');fill.style.width=Math.max(0,Math.min(100,score))+'%';bar.append(fill);d.append(make('b',score.toFixed(1)),bar);d.setAttribute('aria-label','Momentum Score '+score.toFixed(1));return d}
const specific=cats.filter(g=>g.members.length&&!g.mixed&&!g.addon);
const categories=[...gaps,...demand.filter(g=>!isGap(g)),...specific.filter(g=>!g.series).sort((a,b)=>a.name.localeCompare(b.name))];
const plotted=new Set(demand.slice(0,3));
const pages=Array.from({length:5},()=>({page:0,size:50}));
const TRC=['hsl(218 80% 60%)', 'hsl(209 78% 58%)', 'hsl(200 77% 55%)', 'hsl(191 75% 53%)', 'hsl(181 73% 51%)', 'hsl(172 71% 49%)', 'hsl(163 70% 46%)', 'hsl(154 68% 44%)'];
let trMode='',trShown=25,trHover=null,trQuery='',trTyping=false;const TRSB=qs('.trsearch'),TRQ=qs('#trq');
TRQ.oninput=e=>{trQuery=e.target.value.trim().toLowerCase();trShown=25;qs('#trl').scrollTop=0;trTyping=true;plot();trTyping=false};
window.addEventListener('resize',()=>{if(active===3)drawChart()},{signal:bootAC.signal});
const trWrap=make('div');trWrap.className='trchart';const trLeg=make('div');trLeg.id='trleg';qs('#overlay').before(trWrap);trWrap.append(qs('#overlay'),trLeg);
function drawLegend(){trLeg.replaceChildren(make('strong','Selected'));const sel=[...plotted];
for(const g of sel){const b=make('button');b.type='button';b.title='Remove '+g.name+' from the graph';const d=make('i');d.style.background=lineColor(g);b.append(d,make('span',g.name));b.onclick=()=>toggleGroup(g);b.onmouseenter=()=>{if(trHover!==g){trHover=g;drawChart()}};trLeg.append(b)}
if(!sel.length)trLeg.append(make('small','Click a group below to add it.'))}
trLeg.onmouseleave=()=>{if(trHover){trHover=null;drawChart()}};
let chartGeo=null;const trTip=make('div');trTip.className='trtip';trTip.hidden=true;qs('#comparison').append(trTip);
const MON=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
function chartClear(){qs('#overlay').querySelectorAll('.hv').forEach(e=>e.remove());trTip.hidden=true}
qs('#overlay').addEventListener('mouseleave',chartClear);
qs('#overlay').addEventListener('mousemove',e=>{const g=chartGeo;if(!g||!g.lines.length)return;const svg=qs('#overlay'),bx=svg.getBoundingClientRect(),px=(e.clientX-bx.left)*g.W/bx.width;
const i=Math.max(0,Math.min(g.n-1,Math.round((px-g.l)/((g.W-g.l-g.r)/(g.n-1)))));svg.querySelectorAll('.hv').forEach(z=>z.remove());
const ns='http://www.w3.org/2000/svg',mk=(tag,at)=>{const z=document.createElementNS(ns,tag);for(const [k,v] of Object.entries(at))z.setAttribute(k,v);z.setAttribute('class','hv');z.style.pointerEvents='none';svg.append(z)};
mk('line',{x1:g.x(i),x2:g.x(i),y1:g.tp,y2:g.H-g.b,stroke:'rgba(255,255,255,.35)','stroke-dasharray':'3 3'});
trTip.replaceChildren();const yr=(trends?.years||[])[Math.floor(i/12)]||'';trTip.append(make('strong',MON[i%12]+' '+yr));
const rowsT=g.lines.map(s=>({s,v:s.series[i],c:lineColor(s)||'#ffffff'})).sort((a,b)=>b.v-a.v);
for(const t of rowsT){mk('circle',{cx:g.x(i),cy:g.y(t.v),r:4,fill:t.c,stroke:'#000','stroke-width':1.5});const d=make('div'),dot=make('i');dot.style.background=t.c;d.append(dot,make('span',t.s.name),make('b',String(Math.round(100*t.v/g.mx))));trTip.append(d)}
trTip.hidden=false;const pr=qs('#comparison').getBoundingClientRect(),cx=bx.left-pr.left+g.x(i)*bx.width/g.W,tw=trTip.offsetWidth;
trTip.style.left=(cx+14+tw>pr.width-8?cx-14-tw:cx+14)+'px';trTip.style.top=(bx.top-pr.top+Math.max(8,Math.min(bx.height-trTip.offsetHeight-8,e.clientY-bx.top-20)))+'px'});
const yoyNum=g=>g.yoy&&g.yoy!=='n/a'?parseInt(g.yoy,10):null;
function lineColor(g){const k=[...plotted].indexOf(g);return k<0?null:TRC[k%TRC.length]}
function trOrder(){
if(trMode==='gap')return gaps.slice();
if(trMode==='top')return demand.slice(0,10);
return [...demand,...specific.filter(g=>!g.series).sort((x,y)=>x.name.localeCompare(y.name))]}
function drawChart(){
const svg=qs('#overlay');svg.replaceChildren();drawLegend();
const shape=(tag,attrs,label)=>{const e=document.createElementNS('http://www.w3.org/2000/svg',tag);for(const [k,v] of Object.entries(attrs))e.setAttribute(k,v);if(label!==undefined)e.textContent=label;svg.append(e);return e};
const hov=trHover&&trHover.series?trHover:null,lines=[...plotted];if(hov&&!plotted.has(hov))lines.push(hov);
const W=Math.max(320,svg.clientWidth||1100),H=Math.max(140,svg.clientHeight||330),l=34,r=10,tp=16,b=26,n=24;svg.setAttribute('viewBox','0 0 '+W+' '+H);
const mx=Math.max(1e-9,...lines.flatMap(g=>g.series)),x=i=>l+i*(W-l-r)/(n-1),y=v=>tp+(H-tp-b)*(1-Math.min(v/mx,1.02)),hw=(W-l-r)/(n-1)/2;
for(const [q0,q1] of [[9,11],[21,23]]){shape('rect',{x:x(q0)-hw,y:tp,width:x(q1)-x(q0)+2*hw,height:H-tp-b,fill:'rgba(44,132,219,.10)'});shape('text',{x:(x(q0)+x(q1))/2,y:tp+14,fill:'#2c84db','font-size':12,'text-anchor':'middle'},'Q4')}
for(const f of [0,.5,1]){const yy=y(mx*f);shape('line',{x1:l,x2:W-r,y1:yy,y2:yy,stroke:'rgba(255,255,255,.08)'});shape('text',{x:l-7,y:yy+4,fill:'#6b6b6b','font-size':12,'text-anchor':'end'},Math.round(100*f))}
(trends?.years||[]).forEach((yr,k)=>{shape('text',{x:x(12*k),y:H-7,fill:'#6b6b6b','font-size':12.5},yr);shape('line',{x1:x(12*k),x2:x(12*k),y1:tp,y2:H-b,stroke:'rgba(255,255,255,.06)'})});
for(const g of lines){const em=g===hov;shape('polyline',{points:g.series.map((v,i)=>x(i).toFixed(1)+','+y(v).toFixed(1)).join(' '),fill:'none',stroke:lineColor(g)||'#ffffff','stroke-width':em?3.4:2.2,'stroke-linejoin':'round','stroke-linecap':'round',opacity:hov&&!em?.22:1})}
if(!lines.length)shape('text',{x:(l+W-r)/2,y:H/2,fill:'#a3a3a3','font-size':14,'text-anchor':'middle'},'Click a group with trend data to draw its line.');
chartGeo={W,H,l,r,tp,b,n,mx,lines,x,y,hov};shape('text',{x:l,y:11,fill:'#a3a3a3','font-size':12},(trends?.market||'').replace('United States','US')+' search interest (relative, tallest line shown = 100)');
}
function plot(){
const panel=qs('#comparison'),on=active===3;panel.hidden=!on;qs('main').classList.toggle('fit',on);qs('.scroll').hidden=on;qs('#above').hidden=on;qs('#below').hidden=on;qs('#note').hidden=on;
if(!on)return;
const Y=trends?.years||[],yvl=(trends?.cur||'')+' vs '+(Y[1]||''),tools=qs('#trtools');tools.replaceChildren();
const setMode=m=>{trMode=m;trShown=25;trHover=null;plotted.clear();for(const g of (m==='top'?demand.slice(0,5):m==='gap'?gaps.slice(0,5):demand.slice(0,3)))plotted.add(g);show(3)};
const tb=(label,on,act)=>{const b=make('button',label);b.type='button';if(on!==null)b.setAttribute('aria-pressed',String(on));b.onclick=act;tools.append(b)};
drawChart();
const list=qs('#trl'),keep=list.scrollTop,ord=trOrder().filter(g=>!trQuery||(g.name+' '+g.term).toLowerCase().includes(trQuery)),lim=trMode===''?trShown:ord.length;list.replaceChildren();
const hd=make('div');hd.className='trhd';for(const t of ['Product group','Products in store','Search demand'])hd.append(make('span',t));list.append(hd);hd.firstChild.className='trpg';hd.firstChild.append(TRSB);if(trTyping){TRQ.focus();TRQ.setSelectionRange(TRQ.value.length,TRQ.value.length)}
for(const g of ord.slice(0,lim)){
 const row=make('button');row.type='button';row.className='trow'+(g.series?'':' nodata');row.setAttribute('aria-pressed',String(plotted.has(g)));row.title=g.series?'Click to show or hide this line on the graph':g.status;
 const nm=make('span');nm.className='nm';const dot=make('i');dot.style.background=lineColor(g)||'#333';const label=make('span',g.name);
 const extra=trMode==='gap'?'searched '+Math.round(g.lift)+'% more in Q4':g.series&&g.term!==g.name.toLowerCase()?'searched as “'+g.term+'”':'';if(extra)label.append(make('small',extra));
 nm.append(dot,label);if(isGap(g)&&trMode!=='gap')nm.append(chip('Gap',true));
 const cell=(t,l,c)=>{const e=make('span',t);e.className='st'+(c?' '+c:'');e.dataset.l=l;return e};
 const frac=(a,b,l)=>{const e=make('span');e.className='st frac';e.dataset.l=l;e.append(make('b',a),make('small','/ '+b));return e};row.append(nm,frac(g.members.length.toLocaleString(),eligible.length.toLocaleString(),'Products in store'),g.rank?frac('#'+g.rank,String(demand.length),'Search demand'):cell(g.status,'Search demand','dimv'));
 if(g.series){row.onclick=()=>toggleGroup(g);row.onmouseenter=()=>{if(trHover!==g){trHover=g;drawChart()}}}
 list.append(row);
}
if(!ord.length){const e=make('p',trQuery?'No groups match that search.':'No groups to show.');e.className='trnone';list.append(e)}
list.onmouseleave=()=>{if(trHover){trHover=null;drawChart()}};
const more=(t,act)=>{const b=make('button',t);b.type='button';b.className='trmore';b.onclick=act;list.append(b)};
if(lim<ord.length)more('Show more groups ('+(ord.length-lim)+' left)',()=>{trShown+=25;show(3)});
if(trMode===''&&trShown>25)more('Show fewer',()=>{trShown=25;show(3);qs('#trl').scrollTop=0});
list.scrollTop=keep;
}
function toggleGroup(g){if(!g.series)return;if(plotted.has(g))plotted.delete(g);else plotted.add(g);show(3)}
function paginate(n,items){
const state=pages[n],total=Math.max(1,Math.ceil(items.length/state.size));state.page=Math.min(state.page,total-1);
for(const id of ['#above','#below']){const bar=qs(id);bar.replaceChildren();
 function button(label,act,disabled=false){const b=make('button',label);b.disabled=disabled;b.onclick=act;bar.append(b)}
 function move(delta){state.page+=delta;show(n);qs('.scroll').scrollTop=0;qs('#above').scrollIntoView({block:'nearest'})}
 button('Previous',()=>move(-1),state.page===0);bar.append(make('span','Page '+(state.page+1)+' of '+total));button('Next',()=>move(1),state.page+1===total);
 const l=make('label','Rows per page '),s=make('select');for(const k of [25,50,100,250]){const o=make('option',k);o.value=k;s.append(o)}s.value=String(state.size);s.onchange=()=>{state.size=Number(s.value);state.page=0;show(n);qs('.scroll').scrollTop=0};l.append(s);bar.append(l);
}
return items.slice(state.page*state.size,(state.page+1)*state.size);
}
function show(n){active=n;sync();drawMix();plot();const head=qs('thead'),body=qs('tbody');head.replaceChildren();body.replaceChildren();
const headers=[['Rank','Category','Product','Price','Open'],['Product','Listed','Rank','Momentum Score','Open'],['Collection','In top '+cutoff,'Q4 demand rank','Q4 lift','8-week change','Gap','Relative interest'],['Priority','Product','Category Trendline','Select to import']][n-1];
const h=make('tr');for(const s of headers)h.append(make('th',s));head.append(h);head.parentNode.dataset.tab=n===1?'1a':n;
const append=cells=>{const tr=make('tr');for(const val of cells){const td=make('td');td.append(val);tr.append(td)}body.append(tr);return tr};
const items=n===1?proven.filter(r=>!category||broadLabel(r)===category):[null,null,emerging,categories,picks][n],visible=paginate(n,items);if(n===4)addImportAll();
if(n===1)for(const r of visible){const tr=append([rankOf(r.displayRank),broadLabel(r),pvProduct(r),pvPrice(r),openProduct(r)]);if(r.displayRank<=5)tr.classList.add('hl')}
if(n===2)for(const r of visible)append([emProduct(r),ago(r),emRank(r),mom(100*r.wins/(count-1)),openProduct(r)]);
if(n===3)for(const g of visible){
const toggle=make('button',g.name);toggle.className='chip';toggle.title=g.name;toggle.disabled=!g.series;toggle.setAttribute('aria-pressed',String(plotted.has(g)));toggle.onclick=e=>{e.stopPropagation();toggleGroup(g)};
const box=make('div');box.append(toggle,collection(g));const tr=append([box,String(g.top),g.rank?'#'+g.rank+' of '+demand.length:g.status,g.lift==null?'n/a':Math.round(g.lift)+'%',g.yoy||'n/a',isGap(g)?chip('Gap',true):chip('—',false),line(g)]);
tr.dataset.plotted=String(plotted.has(g));if(g.series){tr.dataset.toggle='1';tr.onclick=e=>{if(!e.target.closest('details,button,a'))toggleGroup(g)}}
}
if(n===4)visible.forEach(({item,i},k)=>{const pos=pages[4].page*pages[4].size+k+1,rk=make('div'),o=rankOf(pos);o.lastChild.textContent='/ '+eligible.length.toLocaleString();rk.className='rkrow';const tg=make('span',['Proven','Emerging','Untapped'][i]);tg.className='tagb t'+i;rk.append(o,tg);let pr;if(i===2){pr=collection(item);pr.className='coll'}else{pr=product(item);pr.classList.add('em','nt')}let sel;if(i===2){sel=make('button','Import collection');sel.type='button';sel.className='impc';sel.title='Get the prompt to source '+item.name+' on AliExpress';sel.onclick=()=>impColl(item)}else sel=checkbox(item);if(imported.has(i===2?'group:'+item.term:item.p.h)){sel=make('span','Imported');sel.className='impd'}const tr=append([rk,pr,line4(i===2?item:item.g),sel]);if(pos<=5)tr.classList.add('hl')});
qs('#note').textContent=[count+' products scanned. Showing the top '+cutoff+' in store order.','Momentum Score measures the share of the other products that were listed earlier and already rank below this product on a lower level.',(trends?.market||'')+' · Relative search interest. Every eligible category. Opportunities first, ranked by Q4 demand. Gap = no best sellers and Q4 interest at least 30% above the rest of the year. Zero best sellers can mean an opening or a sign it did not work for this store.','Recommendations alternate between the best remaining Proven, Emerging and Untapped entries. Trendlines show category-level relative interest.'][n-1];
qs('#empty').textContent=body.children.length?'':['No products in this scan.','No scored products outrank older listings.','No qualifying collections among the groups with usable data.','No qualifying recommendations.'][n-1];
document.querySelectorAll('nav button').forEach(b=>b.setAttribute('aria-pressed',String(Number(b.dataset.n)===n)));{const nv=qs('nav'),ab=nv.querySelector('[aria-pressed=true]');if(ab&&nv.scrollWidth>nv.clientWidth)nv.scrollLeft=ab.offsetLeft-(nv.clientWidth-ab.offsetWidth)/2}
}
{const sa=make('a',store.name);sa.href='https://'+store.domain;sa.target='_blank';sa.rel='noopener';sa.title='Open '+store.domain;qs('#store').append(sa)}{const t=make('p');t.className='tagline';const sep=make('i','|');t.append(make('span',eligible.length.toLocaleString()+' products scanned'),sep,make('span','Top category: '+([...mix].sort((a,b)=>b[1]-a[1]||a[0].localeCompare(b[0]))[0]?.[0]||'n/a')));qs('#store').after(t)}addEventListener('scroll',()=>qs('.bar').classList.toggle('stuck',scrollY>60),{passive:true,signal:bootAC.signal});
names.slice(0,phase).forEach((name,i)=>{const b=make('button',name);b.dataset.n=i+1;b.onclick=()=>show(i+1);qs('nav').append(b)});show(phase);
function money(p){const usd=p.u==='USD';return p.a?(usd?'\x24':'')+Number(p.a).toFixed(2)+(usd?'':' '+p.u):''}
function pvProduct(r){const d=product(r);d.classList.add('em','solo');d.querySelector('small')?.remove();return d}
function pvPrice(r){const e=make('span',money(r.p));e.className='price';return e}
// Add store and Import all: small ask dialogs that end in a copyable prompt.
function showPrompt(text){qs('#prompt').value=text;qs('#copy').textContent='Copy prompt';dialog.showModal();qs('#prompt').scrollTop=0}
function askDialog(title){const d=make('dialog');d.className='ask';d.append(make('label',title));document.body.append(d);d.addEventListener('click',e=>{if(e.target===d)d.close()});return d}
const addDlg=askDialog('Which store do you want to add?');
{const inp=make('input');inp.type='text';inp.placeholder='store.com';inp.autocomplete='off';inp.setAttribute('aria-label','Store to add');
const err=make('p');err.className='askerr';const go=make('button','Get prompt');go.type='button';go.className='primary';const cl=make('button','Close');cl.type='button';cl.className='ghost';
const row=make('div');row.className='askrow';row.append(go,cl);addDlg.append(inp,err,row);
const submit=()=>{const dom=inp.value.trim().toLowerCase().replace(/^https?:\/\//,'').replace(/^www\./,'').split(/[\/?#\s]/)[0];
if(!/^[a-z0-9-]+(\.[a-z0-9-]+)+(?![\s\S])/.test(dom)){err.textContent='Enter a store domain, like store.com';return}
if(storeList().some(s=>s.domain===dom)){err.textContent='That store is already in this scanner.';return}
addDlg.close();showPrompt(['Add another store to my Competitor Product Scanner.','','Store to scan: '+dom].concat(trends?.market?['Country for Google Trends: '+trends.market]:[],['','1. Scan '+dom+' with WinnerFinder, the same way '+store.domain+' was scanned.','2. '+(data.artifact?'Update the existing scanner artifact at '+data.artifact:'Update my existing Competitor Product Scanner artifact')+' by adding '+dom+' as a new store. Do not create a new artifact.','3. Keep the '+(storeList().length===1?'store':storeList().length+' stores')+' already in the scanner'+(storeList().length<=3?' ('+storeList().map(s=>s.domain).join(', ')+')':'')+' and add '+dom+' to the store dropdown.']).join('\n'))};
go.onclick=submit;inp.onkeydown=e=>{if(e.key==='Enter'){e.preventDefault();submit()}};cl.onclick=()=>addDlg.close();
qs('.addstore').onclick=()=>{inp.value='';err.textContent='';addDlg.showModal();inp.focus()}}
const allDlg=askDialog('How many products do you want to import?');
{const note=make('p');note.className='asknote';const quick=make('div');quick.className='askrow';
const inp=make('input');inp.type='number';inp.min='1';inp.step='1';inp.inputMode='numeric';inp.placeholder='Or enter your own number';inp.setAttribute('aria-label','Number of products to import');
const err=make('p');err.className='askerr';const go=make('button','Get prompt');go.type='button';go.className='primary';const cl=make('button','Close');cl.type='button';cl.className='ghost';
const row=make('div');row.className='askrow';row.append(go,cl);allDlg.append(note,quick,inp,err,row);
const avail=()=>picks.filter(x=>x.i<2&&!imported.has(x.item.p.h));
const pick=n=>{const a=avail();if(!Number.isInteger(n)||n<1){err.textContent='Enter a whole number, 1 or higher.';return}
selected.clear();for(const x of a.slice(0,n))selected.add(x.item.p.h);allDlg.close();show(4);action.onclick()};
for(const n of [10,25,50]){const b=make('button','Top '+n);b.type='button';b.className='ghost';b.onclick=()=>pick(n);quick.append(b)}
go.onclick=()=>pick(Number(inp.value));inp.onkeydown=e=>{if(e.key==='Enter'){e.preventDefault();pick(Number(inp.value))}};cl.onclick=()=>allDlg.close();
allDlg.open_=()=>{const n=avail().length;inp.value='';err.textContent='';note.textContent='Products are taken from the top of this list, in priority order. '+n.toLocaleString()+' available.';for(const b of quick.children)b.disabled=!n;go.disabled=!n;allDlg.showModal()}}
function addImportAll(){const b=make('button','Import all products');b.type='button';b.className='impall';b.onclick=()=>allDlg.open_();qs('#above').append(b)}
// Header background: silver flowing lines, drawn once at load.
(function(){const S=Math.sin,f=(x,t)=>-14+t*250+(30*(1-t)+12)*S(x/230-2.0-t*4.6)+16*S(x/110+t*3.4);const rib=(grad,omax,w)=>{let o='';for(let i=0;i<64;i++){const t=i/63;let p=[];for(let x=-60;x<=1480;x+=20)p.push(x+','+f(x,t).toFixed(1));o+="<polyline points='"+p.join(' ')+"' fill='none' stroke='url(#"+grad+")' stroke-opacity='"+(0.08+omax*Math.pow(1-Math.abs(t-0.5)*2,1.5)).toFixed(2)+"' stroke-width='"+w+"'/>"}return o};const svg="<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1400 280' preserveAspectRatio='none'><defs><linearGradient id='e' x1='0' x2='1' y1='0' y2='0'><stop offset='0' stop-color='rgb(190,197,207)' stop-opacity='.55'/><stop offset='.35' stop-color='rgb(225,230,237)' stop-opacity='.8'/><stop offset='.72' stop-color='rgb(245,247,250)'/><stop offset='1' stop-color='rgb(200,206,215)' stop-opacity='.6'/></linearGradient><linearGradient id='o' x1='0' x2='1' y1='0' y2='0'><stop offset='0' stop-color='rgb(225,230,237)' stop-opacity='.95'/><stop offset='.26' stop-color='rgb(225,230,237)' stop-opacity='0'/><stop offset='.74' stop-color='rgb(240,243,247)' stop-opacity='0'/><stop offset='1' stop-color='rgb(245,247,250)' stop-opacity='.95'/></linearGradient></defs>"+rib('e',.30,'.75')+rib('o',.34,'1.9')+'</svg>';document.body.style.setProperty('--hdr','url("data:image/svg+xml,'+encodeURIComponent(svg)+'")')})();
}
// Loader and store switcher.
const SHELL=[...document.body.children].filter(e=>e.matches('main,dialog')).map(e=>e.outerHTML).join('');
let bootAC=null,MANIFEST=null,CURRENT=null,INLINE=null;const CACHE=new Map();
function storeList(){return MANIFEST?MANIFEST.stores:INLINE?INLINE.scan.stores:[]}
function mount(data){if(bootAC)bootAC.abort();bootAC=new AbortController();document.querySelectorAll('body>main,body>dialog').forEach(e=>e.remove());document.body.insertAdjacentHTML('afterbegin',SHELL);boot(data);storeMenu();scrollTo(0,0)}
function storeMenu(){const add=document.querySelector('.addstore'),bar=document.createElement('div');bar.className='storebar';add.before(bar);bar.append(add);
const list=storeList();if(list.length<2)return;
// With several stores the page title is the store switcher.
const mk=(tag,text,cls)=>{const e=document.createElement(tag);if(text!=null)e.textContent=text;if(cls)e.className=cls;return e};
const h=document.querySelector('#store'),wrap=h.parentNode,link=h.querySelector('a'),cur=list.find(s=>s.domain===CURRENT);wrap.classList.add('storewrap');
const btn=mk('button',null,'storebtn');btn.type='button';btn.setAttribute('aria-haspopup','true');btn.setAttribute('aria-expanded','false');btn.title='Switch store';btn.append(mk('span',cur.name));
btn.insertAdjacentHTML('beforeend','<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 9l6 6 6-6"/></svg>');
link.textContent='↗';link.className='storeopen';link.setAttribute('aria-label','Open '+cur.domain);h.replaceChildren(btn,link);
const menu=mk('div',null,'storemenu');menu.hidden=true;h.after(menu);
const sorted=[...list].sort((a,b)=>a.name.localeCompare(b.name)),items=mk('div');let q=null;
if(list.length>8){q=mk('input');q.type='search';q.placeholder='Search '+list.length+' stores';q.setAttribute('aria-label','Search stores');q.autocomplete='off';menu.append(q)}
menu.append(items);
const draw=()=>{const f=q?q.value.trim().toLowerCase():'';items.replaceChildren();const shown=sorted.filter(s=>!f||(s.name+' '+s.domain).toLowerCase().includes(f));
for(const s of shown){const b=mk('button');b.type='button';if(s.domain===CURRENT)b.setAttribute('aria-current','true');const tx=mk('span',null,'tx');tx.append(mk('b',s.name),mk('small',s.domain));b.append(tx,mk('span',Number(s.products).toLocaleString()+' products','ct'));b.onclick=()=>{close();if(s.domain!==CURRENT)loadStore(s.domain)};items.append(b)}
if(!shown.length)items.append(mk('p','No stores match that search.','none'))};
const close=()=>{menu.hidden=true;btn.setAttribute('aria-expanded','false')};
const open=()=>{if(q)q.value='';draw();menu.style.top=(h.offsetTop+h.offsetHeight+8)+'px';menu.hidden=false;btn.setAttribute('aria-expanded','true');if(q)q.focus();else (items.querySelector('[aria-current]')||items.firstChild)?.focus()};
btn.onclick=()=>menu.hidden?open():close();if(q){q.oninput=draw;q.onkeydown=e=>{if(e.key==='Enter'){e.preventDefault();items.querySelector('button')?.click()}}}
document.addEventListener('click',e=>{if(!menu.hidden&&!wrap.contains(e.target))close()},{signal:bootAC.signal});
document.addEventListener('keydown',e=>{if(e.key==='Escape'&&!menu.hidden){close();btn.focus()}},{signal:bootAC.signal})}
async function loadStore(domain){const st=MANIFEST.stores.find(s=>s.domain===domain);if(!st)return;const main=document.querySelector('main'),pick=document.querySelector('.storepick');
try{if(!CACHE.has(domain)){main.classList.add('loading');if(pick)pick.disabled=true;const r=await fetch(st.file);if(!r.ok)throw new Error(r.status);CACHE.set(domain,await r.json())}
CURRENT=domain;try{localStorage.setItem('wf-store',JSON.stringify({current:MANIFEST.current,chosen:domain}))}catch{}mount(CACHE.get(domain))}
catch(e){main.classList.remove('loading');if(pick){pick.disabled=false;pick.value=CURRENT}const n=document.querySelector('#note');n.hidden=false;n.textContent='Could not load '+st.name+'. Try again.'}}
(async()=>{INLINE=JSON.parse(document.querySelector('#payload').textContent);
if(INLINE){CURRENT=INLINE.scan.stores[0].domain;mount(INLINE);return}
document.querySelector('#store').textContent='Loading…';
try{const r=await fetch('stores.json',{cache:'no-store'});if(!r.ok)throw new Error(r.status);MANIFEST=await r.json();let pick=MANIFEST.current;
try{const sv=JSON.parse(localStorage.getItem('wf-store'));if(sv&&sv.current===MANIFEST.current&&MANIFEST.stores.some(s=>s.domain===sv.chosen))pick=sv.chosen}catch{}
if(!MANIFEST.stores.some(s=>s.domain===pick))pick=MANIFEST.stores[0].domain;CURRENT=pick;await loadStore(pick)}
catch(e){document.querySelector('#store').textContent='Could not load the scanner data.'}})();
</script></body></html>

