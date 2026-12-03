# How to get live AI startup job listings

You need current job postings from the companies actually building AI — for an AI job board, a career newsletter, talent-market research, or recruiting lead generation — and you need them as they are *now*, not as an aggregator indexed them hours or days ago. This guide shows the usual routes, where they grind, and the direct route.

## The usual ways, and their friction

- **Checking boards by hand** works for three companies, not thirty. Postings open and close daily, and every board has to be revisited to notice.
- **Indexed job APIs** serve a pre-built database: jobs are crawled, indexed, and served from a snapshot that can lag behind the real board, with values derived along the way — sometimes wrongly. You can get postings that closed yesterday and miss ones that opened this morning, because the crawler has not visited yet.
- **A single-ATS tool** covers the companies on that system and silently misses the rest. The AI cohort lives on two systems — Ashby and Greenhouse — and a tool that only knows one of them shows you half the market and calls it the whole.

## The Actor way

The [AI Startup Jobs Actor](https://apify.com/apitory/ai-startup-jobs-live) on Apify is the Career Site Jobs engine with a **curated, cross-ATS pack of 128 AI companies, verified live with 9,454 open jobs** (counted at verification, 2026-11-26). Every run calls the companies' own ATS boards directly — via the official public Greenhouse, Ashby and Workable board APIs — seconds before the data lands in your dataset. No HTML scraping, no proxies, no login. Every record carries the complete description text and a `fetchedAt` timestamp, so diffing consecutive runs shows you roles opening and closing in real time.

The pack, by system:

| ATS | Boards | Open jobs |
|---|---|---|
| Ashby | 84 | 5,681 |
| Greenhouse | 43 | 3,763 |
| Workable | 1 | 10 |

No AI-startup boards with live postings were found on Lever or SmartRecruiters at build time — the AI cohort has consolidated onto Ashby and Greenhouse. The pack is the whole AI hiring market that is live on public boards, as of the verification date, and it is re-verified at every version build.

Quickstart input (Console or Apify API, same JSON):

```json
{
  "companies": [
    { "ats": "ashby", "companyId": "openai" },
    { "ats": "greenhouse", "companyId": "anthropic" },
    { "ats": "ashby", "companyId": "harvey" }
  ],
  "maxResults": 2000
}
```

The pack is the default, not the limit: pass any boards of your own, on any of the five supported systems.

## Curation: the names that were dropped on purpose

A pack is judged by what it excludes as much as what it includes. Four famous names were dropped during curation: xAI's Greenhouse board turned out to be an annotation-staffing pool (300 near-identical temporary "AI Tutor" roles under a different entity name), not the company's core hiring; Anduril's 2,600 jobs were general defense-manufacturing hiring, not an AI startup, and would have swallowed the pack's identity; Epirus was defense hardware, not AI-first; and one Pylon board could not be verified as the support platform of the same name. A pack that keeps those four looks bigger and means less. The 128 boards that ship are the AI cohort, verified one by one against live postings.

## Sample output

One real record from a live run of this engine — the full record is in [`sample-output.json`](sample-output.json) (`descriptionText` trimmed, as in the listing):

```json
{
  "ats": "greenhouse",
  "companyId": "descript",
  "company": "Descript",
  "jobTitle": "Applied Research Scientist, AI Research",
  "url": "https://boards.greenhouse.io/descript/jobs/7967440003?gh_jid=7967440003",
  "location": "San Francisco, CA or Remote, US",
  "department": "AI Research",
  "postedAt": "2026-08-24T20:18:24-04:00",
  "fetchedAt": "2026-11-26T05:02:33.465Z"
}
```

## What people use it for

- **AI job boards and newsletters** — schedule daily runs over the pack and diff against yesterday to surface new and closed AI roles.
- **Talent intelligence / market mapping** — track which AI companies are hiring, for which functions, and where.
- **Recruiting lead generation** — AI companies hiring aggressively are AI companies buying tools; a hiring spike is a buying signal.
- **Research on the AI labour market** — live postings with full text, on a time series you can trust because the timestamps come from the employers' own systems.

## Pricing

Pay per result: **$3.00 per 1,000 jobs** ($0.003 per record), plus a minimal Actor start fee ($0.00005). The run summary is not charged — it goes to the Key-Value store, not your dataset.

## Run it

**[AI Startup Jobs — Live Pack — Apify Store](https://apify.com/apitory/ai-startup-jobs-live)**

Support: apitoryhq@gmail.com.

---

## More from Apitory

Same family, different cut:

- [Career Site Jobs — Live ATS API](https://github.com/Apitory/career-site-jobs-live) — run it on Apify: https://apify.com/apitory/career-site-jobs-live
- [Ashby Jobs — Live API](https://github.com/Apitory/ashby-jobs-live-api) — run it on Apify: https://apify.com/apitory/ashby-jobs-live-api
- [LinkedIn Jobs — Live API (No Silent Empty Results)](https://github.com/Apitory/linkedin-jobs-live-api) — run it on Apify: https://apify.com/apitory/linkedin-jobs-live-api

- [Greenhouse Jobs — Live API](https://github.com/Apitory/greenhouse-jobs-live-api) — run it on Apify: https://apify.com/apitory/greenhouse-jobs-live-api
- [Remote Tech Jobs — Live Pack](https://github.com/Apitory/remote-tech-jobs-live) — run it on Apify: https://apify.com/apitory/remote-tech-jobs-live
- [Healthcare Jobs — Live Pack](https://github.com/Apitory/healthcare-jobs-live) — run it on Apify: https://apify.com/apitory/healthcare-jobs-live

- [Fintech Jobs — Live Pack](https://github.com/Apitory/fintech-jobs-live) — run it on Apify: https://apify.com/apitory/fintech-jobs-live
- [Climate Jobs — Live Pack](https://github.com/Apitory/climate-jobs-live) — run it on Apify: https://apify.com/apitory/climate-jobs-live

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
