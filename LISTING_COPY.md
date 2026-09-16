# Listing copy

Paste-ready text for every directory that lists LocationLists.

Every description leads with the same sentence: an AI assistant reading the
listing learns, in its first line, that it can answer the question by opening a
link. On 2026-09-16 a browsing ChatGPT read our directory listings, wrote a
correct query, then said the connection was unavailable and gave no answer —
because nothing it read ever mentioned the link.

Copy from inside the fenced blocks. Do not reflow them, and do not turn the URL
into a markdown link — most of these fields are plain text or JSON.

---

## SHORT description (<= 500 chars)

For any field with a 500-character limit, including the x402 `resource.description`.

```
No connector needed: any AI assistant can answer a location question by opening https://locationlists.com/find?q=<the question in plain words> — counts, a preview, a price and a card checkout link. Connect the MCP for repeat use or wallet payments.

Ready-to-use lists of US business locations: 944 datasets compiled from each brand's official store locator or the public register that publishes the data. Filter by city, state, zip, a radius around any place, or any column.
```

**Exact length: 475 characters** (including the blank line between the two
paragraphs). 25 characters of headroom under the 500 limit.

> Check the dataset count before pasting. This repo's README says 960 datasets
> as of the catalog generated 2026-09-14, and the site computes the number at
> run time. Read the current figure from https://locationlists.com/llms.txt and
> correct it here if it has moved. Each extra digit costs one character of the
> 25 spare.

---

## TAGLINE (<= 100 chars)

For a name/tagline/summary field, such as the MCP server card, which caps
description at 100 characters.

```
US business location lists, from a web link: locationlists.com/find?q=your question
```

**Exact length: 83 characters.**

---

## LONG description

For any field with no length limit: Smithery, LobeHub, OpenAPI info, and the
larger directory forms.

> **Before pasting, replace every `(N)` with the live count.** The category
> counts and the dataset total are computed at run time from the catalog, so
> they change whenever the daily pipeline promotes new datasets. Check the live
> https://locationlists.com/llms.txt before pasting and copy the numbers from
> there. Never type a remembered number.

```
No connector needed: any AI assistant can answer a location question by opening https://locationlists.com/find?q=<the question in plain words> — counts, a preview, a price and a card checkout link. Connect the MCP for repeat use or wallet payments.

Business location data for AI agents. Search, sample, count and buy ready-to-use lists of US business locations: (N) datasets compiled from each brand's official store locator or the public register that publishes the data.

- Healthcare (N): every NPPES provider, Medicare-enrolled clinicians, nurse practitioners, pharmacists
- Retail chains (N): Target, CVS, Walgreens, Aldi, Publix, Taco Bell
- Federal contractors (N): every active SAM.gov registration, grant recipients
- Industrial and equipment rental (N): Grainger, Fastenal, United Rentals, Sunbelt Rentals, Herc
- Nonprofits (N): the full IRS file, grants awarded, churches
- Bank branches (N): every FDIC-insured office
- Equipment and tool dealers (N): STIHL, Husqvarna, DeWalt, Milwaukee, Makita
- Furniture and mattresses (N): Ashley, Rooms To Go, Pottery Barn, Mattress Firm, Sleep Number
- Restaurants (N): Dunkin', Waffle House, IHOP, Cracker Barrel
- Hardware (N): Home Depot, Lowe's, Ace Hardware, Do It Best
- Grill dealers (N): Traeger, Weber, Big Green Egg

Filter by city, state, zip, a radius around any place, or any column in the file. Free tools search the catalog, show 10 real rows and count matches. Buy a full CSV by card, or let an agent pay per row or buy the whole file in USDC on Base via x402, with no account or API key. A failed or empty query costs nothing.
```

A category line with a count of zero is dropped from the live description. If
`/llms.txt` shows no datasets in a category, delete that line rather than
pasting a zero.

---

## Example links

Real, working links, for any field that takes examples. Taken verbatim from the
site's own example list — do not make up new ones.

```
100 retail stores within 25 miles of Los Angeles: https://locationlists.com/find?category=retail&near=Los+Angeles+CA&radius=25&total=100
Dental practices in Richmond, VA: https://locationlists.com/find?dataset=dental-practice-list&city=Richmond&state=VA
Virginia federal contractors with over $5M in contract obligations: https://locationlists.com/find?dataset=virginia-federal-contractors&where=contract_obligations_total:gt:5000000
STIHL dealers within 25 miles of zip 23219: https://locationlists.com/find?dataset=stihl-dealers&near=23219&radius=25
STIHL dealers within a 30-minute drive of zip 23219: https://locationlists.com/find?dataset=stihl-dealers&near=23219&drive=30
```

---

## Which sites need a manual paste

Two kinds of listing. The ones that read this repository update themselves once
the README is pushed. The ones behind a login have to be edited by hand, and
they are the ones that were serving the old description on 2026-09-16.

| Site | URL | Updates itself? | What to paste |
|---|---|---|---|
| Smithery | https://smithery.ai/servers/kylehawke/LocationLists | No — login-gated, no API | LONG description. Use SHORT if the form rejects the length. |
| LobeHub | https://lobehub.com/mcp/kylehawke-stack-locationlists-mcp | No — login-gated submission form | LONG description. `lhm.plugin.json` in this repo carries the same text; paste it into the form too. |
| Glama | https://glama.ai/mcp/connectors/io.github.kylehawke-stack/locationlists | Usually — Glama re-ingests from the README and the MCP registry, so it may pick this up on its own. Check it a day after the push and paste only if it has not. | LONG description, if a paste is needed. |
| MCP Market | https://mcpmarket.com/server/locationlists | Yes — pulls from the README | Nothing. Confirm the page shows the new first line. |
| Cursor Directory | https://cursor.directory/mcp — find the LocationLists entry | No — needs a human paste | SHORT description, or TAGLINE where the field is a one-liner. |
| PulseMCP | https://www.pulsemcp.com — find the LocationLists entry | No — needs a human paste | SHORT description. |
| mcp.so | https://mcp.so — find the LocationLists entry | No — needs a human paste | SHORT description. |

After pasting, read the published page back. The test is simple: is the link in
the first sentence a reader sees? If a listing names MCP, a connector or x402
before it names the link, it is not done.
