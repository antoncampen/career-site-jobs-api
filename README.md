# Career Site Jobs API: Workday, Greenhouse, Lever, Ashby & more

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-1f6feb)](https://apify.com/antoncampen/career-site-jobs-api)
[![MCP](https://img.shields.io/badge/MCP-ready-6f42c1)](https://mcp.apify.com?tools=antoncampen/career-site-jobs-api)

> **Where the tool runs:** this is the documentation of a hosted [Apify Actor](https://apify.com/antoncampen/career-site-jobs-api). You run it on Apify
> (pay per result, Apify's free plan includes monthly credit), from your code via the Apify API, from no-code tools
> (Make, Zapier, n8n) or from AI agents through Apify's MCP server. The source code is not part of this repository.
> Disclosure: I built this Actor.

## Quick start

**In the browser:** open [Career Site Jobs API on Apify](https://apify.com/antoncampen/career-site-jobs-api), fill in the input form and click *Start*.

**Python** (`pip install apify-client`):

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("antoncampen/career-site-jobs-api").call(run_input={"companies": ["stripe", "notion.so"], "titleKeywords": ["engineer"], "postedWithinDays": 7})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["title"], item["companyName"], item["location"])
```

**JavaScript** (`npm install apify-client`):

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: "<YOUR_APIFY_TOKEN>" });
const run = await client.actor("antoncampen/career-site-jobs-api").call({"companies": ["stripe", "notion.so"], "titleKeywords": ["engineer"], "postedWithinDays": 7});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**AI agents (Claude, Cursor, VS Code, any MCP client):** add this remote MCP server and sign in with your Apify account
(or send `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=antoncampen/career-site-jobs-api
```

**Tutorial:** [step-by-step article on dev.to](https://dev.to/anton_campen/how-to-monitor-new-job-postings-from-workday-greenhouse-and-lever-career-sites-without-scraping-2m1b)

---
**Get every open job straight from company career sites, in one clean format, and get alerted to new jobs only.** Give it company names, domains or career-page URLs. It finds the applicant tracking system (ATS) by itself, loads all jobs from the ATS's official public job-board API, and returns one normalized row per job with location, remote status, employment type and **parsed salary**.

Turn on **monitor mode** and schedule it: each run returns only the jobs that are **new since the last run** (and, if you want, the ones that were **removed**). You pay for those jobs plus a small fee per company checked, not for the whole board again.

## Why this Actor

- **Workday included.** Workday runs the career sites of most large enterprises (NVIDIA, Salesforce, Adobe, Workday and thousands more). Paste the career-site URL and get every job, even on boards with more than 2,000 openings.
- **Monitor mode built in.** Most job scrapers return the full list every time, so a daily schedule makes you pay for the same jobs again and again. Here the Actor remembers what it has seen and returns only changes. Ideal for job alerts, hiring signals and lead generation.
- **Auto-detection.** Type `stripe`, `notion.so`, `https://www.acme.com/careers` or a board URL. The Actor detects the ATS and the board name, and caches the result for the next runs.
- **German Mittelstand included.** Teamtailor, softgarden and JOIN, the applicant tracking systems of thousands of small and mid-sized employers in Germany, Austria and Switzerland, also on career sites under the company's own domain (e.g. `karriere.firma.de`).
- **One schema for 11 ATSes.** Same fields everywhere: title, department, team, location, country code, remote/hybrid/on-site, employment type, salary min/max/currency/period, posted date, apply link, description as text or HTML.
- **Real salary data.** Structured pay ranges where the ATS has them (Ashby, Lever, Workable, Recruitee, softgarden, JOIN, Teamtailor, Greenhouse pay transparency), otherwise a careful parser that reads ranges like `$120k–$150k`, `€55.000 - 65.000 brutto p.a.`, `187,500 USD – 364,000 USD` or `£40,000 to £50,000 per annum` and ignores things like "$20M in revenue" or "a $10,000 relocation bonus".
- **Privacy-friendly.** No personal data: recruiter and hiring-manager fields of the ATSes are never returned, and e-mail addresses and phone numbers inside job descriptions are redacted by default.
- **US and DACH coverage.** Workday, Greenhouse, Lever, Ashby, Workable and SmartRecruiters plus Recruitee, Personio, Teamtailor, softgarden and JOIN, which many German, Austrian, Swiss, Dutch and Nordic companies use.
- **Cheap and reliable.** Official public JSON/XML/RSS endpoints and public career pages, no browser, no proxy, no login. Polite request pacing, automatic retries with backoff, and a run that is moved to another server (migration) continues where it stopped without returning or charging anything twice.

## Supported ATS

| ATS | What you can enter | Salary | Notes |
| --- | --- | --- | --- |
| Workday | `https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite` (also with `/en-US/` or a job link), `workday:nvidia/wd5/NVIDIAExternalCareerSite`, `wd3.myworkdaysite.com/recruiting/acme/Careers`, or a career page that links to Workday | From the description (many US postings publish ranges) | Needs the URL: Workday boards cannot be found from a company name. One extra request per returned job for description, exact date and all locations |
| Greenhouse | `stripe`, `boards.greenhouse.io/stripe`, `job-boards.greenhouse.io/stripe`, embedded boards | Pay-transparency ranges, otherwise from the description | Company name included |
| Lever | `lever:palantir`, `jobs.lever.co/palantir`, `jobs.eu.lever.co/...` | Structured `salaryRange` | US and EU hosts are tried automatically |
| Ashby | `notion`, `jobs.ashbyhq.com/notion` | Structured compensation | Unlisted jobs are skipped |
| Workable | `apply.workable.com/blueground` | Structured (per-job details) | |
| SmartRecruiters | `careers.smartrecruiters.com/BoschGroup`, `sr:BoschGroup` | From the description | Large boards are paginated |
| Recruitee | `bunq.recruitee.com` | Structured | Translations via the language setting |
| Personio | `personio`, `acme.jobs.personio.de` (or `.com`) | From the description | XML feed, English then German |
| Teamtailor | `tibber`, `tibber.teamtailor.com`, `teamtailor:tibber`, a career site on the company's own domain such as `https://jobs.tibber.com`, or `teamtailor:jobs.tibber.com` | Structured (job page), otherwise from the description | Public RSS feed, 200 jobs per request. One extra request per returned job for employment type and salary (only with descriptions on) |
| softgarden | `acme.career.softgarden.de`, `softgarden:acme`, `acme.softgarden.io`, a career site on the company's own domain (e.g. `https://karriere.acme.de`), or `softgarden:karriere.acme.de` | Structured `baseSalary`, otherwise from the description | The career site's machine-readable job feed (`jobs.feed.json`): all jobs incl. description in one request |
| JOIN | `join.com/companies/acmede`, `join:acmede`, a career page that links to JOIN | Structured (job page) | Needs the URL or `join:slug` (the slug is the last part of `join.com/companies/...`, often the domain without the dot). 5 jobs per page; one request per returned job for description, posting date and salary |

**Where do I find a company's Workday URL?** Open the company's careers page, click "Search jobs" / "View all jobs" and copy the address when it shows `myworkdayjobs.com` or `myworkdaysite.com`. You can also just enter the careers page (e.g. `https://www.company.com/careers`): if it links to Workday, the Actor follows the link.

## How to use it

1. Add your **companies**, one per line: names, domains, career-page URLs, board URLs, or `ats:slug` (e.g. `lever:palantir`, `workday:nvidia/wd5/NVIDIAExternalCareerSite`).
2. Optionally filter by **title keywords**, **locations**, **departments**, **remote only** or **posted within N days**.
3. Click **Start**. Jobs appear in the **Dataset** tab. The `OVERVIEW` record in the key-value store shows, per company, which ATS was found, how many jobs are on the board, how many matched and how many were returned.

### Input example

```json
{
    "companies": ["stripe", "https://jobs.ashbyhq.com/notion", "personio", "lever:palantir", "bunq.recruitee.com"],
    "titleKeywords": ["engineer", "developer"],
    "excludeTitleKeywords": ["\"intern\"", "internship"],
    "locations": ["Germany", "Remote", "US"],
    "includeDescription": true,
    "descriptionFormat": "text",
    "maxJobsPerCompany": 200
}
```

### Workday example

```json
{
    "companies": [
        "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite",
        "https://salesforce.wd12.myworkdayjobs.com/External_Career_Site",
        "workday:adobe/wd5/external_experienced"
    ],
    "titleKeywords": ["engineer"],
    "locations": ["US"],
    "maxJobsPerCompany": 100
}
```

### German Mittelstand example (Teamtailor, softgarden, JOIN)

```json
{
    "companies": [
        "https://jobs.tibber.com",
        "teamtailor:career",
        "https://softgarden.career.softgarden.de",
        "https://join.com/companies/cobisiconsultde",
        "join:join"
    ],
    "locations": ["DE", "AT", "CH"],
    "monitorMode": true,
    "monitorId": "dach-weekly",
    "reportRemovedJobs": true
}
```

### Output example

```json
{
    "type": "job",
    "id": "workday:nvidia/wd5/nvidiaexternalcareersite:JR2018162",
    "ats": "workday",
    "company": "nvidia/wd5/NVIDIAExternalCareerSite",
    "companyName": "NVIDIA USA",
    "jobId": "JR2018162",
    "title": "Senior Software Engineer, Agentic Engineering",
    "department": null,
    "team": null,
    "location": "US, CA, Santa Clara",
    "locations": ["US, CA, Santa Clara", "US, CA, Remote"],
    "country": "US",
    "remote": false,
    "workplaceType": "hybrid",
    "employmentType": "Full-time",
    "salaryMin": 187500,
    "salaryMax": 364000,
    "salaryCurrency": "USD",
    "salaryPeriod": "year",
    "salaryText": "187,500 USD – 364,000 USD",
    "postedAt": "2026-12-08T00:00:00.000Z",
    "postedAtText": "Posted 19 Days Ago",
    "updatedAt": null,
    "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Agentic-Engineering_JR2018162",
    "applyUrl": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Agentic-Engineering_JR2018162/apply",
    "descriptionText": "Join the new Agentic Engineering team, within the Deep Learning Framework Group, at NVIDIA ...",
    "descriptionHtml": null,
    "changeType": null,
    "firstSeenAt": null,
    "removedAt": null,
    "scrapedAt": "2026-12-28T02:09:40.779Z"
}
```

Field notes:

- `id` is stable across runs: `ats:board:jobId`. Use it to deduplicate. For Workday, `jobId` is the requisition id from the job link (e.g. `JR2018162`, or `JR2028417-1` for a second posting of the same requisition).
- `country` is an ISO 3166 two-letter code, taken from the ATS or derived from the location text.
- `remote` is `true` for fully remote jobs, `false` for on-site or hybrid, `null` if unknown. `workplaceType` is `remote`, `hybrid`, `onsite` or `null` (from the ATS, the location, or tags like `#LI-Hybrid` in the description).
- `salaryPeriod` is `hour`, `day`, `week`, `month` or `year`. Salary fields are `null` when the employer does not publish pay.
- `postedAt` is an ISO date. Workday's job list only says "Posted 3 Days Ago"; with descriptions on, the exact posting date is loaded, otherwise the date is approximated to the day ("30+ Days Ago" counts as 31 days). `postedAtText` keeps Workday's original text (`null` for other ATSes).
- Companies that could not be found produce one free row with `"type": "error"` and the reason. The run continues with the other companies.
- The same board entered twice (e.g. `stripe` and `boards.greenhouse.io/stripe`) is loaded and charged only once; the second entry is marked as skipped in `OVERVIEW`.

### Filters

- **Title keywords** match anywhere in the title, ignoring case and accents: `engineer` also matches "Engineering", `entwickler` matches "Softwareentwickler". Type a keyword **in double quotes** (`"intern"`) to match whole words only, so "International Sales" or "Internal Tools" are not caught by `"intern"`.
- **Locations** match city, location text or country name. Two- and three-letter codes (`US`, `DE`, `UK`) match the country of any of the job's locations.
- **Departments** match department or team. Workday, Personio and softgarden boards often have no department, so their jobs do not pass this filter. For JOIN the department is the job category JOIN shows (e.g. "Logistics").
- **Posted within (days)** works with day precision: `3` keeps jobs posted today and on each of the last 3 days.

## Monitor mode: get only new jobs

1. Enter your companies and filters and turn on **Monitor mode**.
2. Run it once. This is the **baseline**: all current jobs are returned with `"changeType": "baseline"` (turn off *Return all jobs on the first run* if you only want truly new jobs from the next run on; then the first run costs only the company checks).
3. Click **Schedule** (or go to *Schedules* in Apify Console) and run it e.g. every day at 7:00 with the same input.
4. Every following run returns only jobs that appeared since the previous run, marked `"changeType": "new"`. With **Report removed jobs** you also get a row `"changeType": "removed"` (with `removedAt`) for every job that was taken down, which is a good signal that a role was filled or cancelled.

Good to know:

- The memory is stored in your account in the named key-value store `career-jobs-monitor`, separately for each **Monitor ID** and company. The Actor creates this store itself, so it also works with Apify's *limited permissions*. Use different Monitor IDs for independent schedules, or a new ID to start over.
- The memory covers the whole board, not just your filters. If you change filters later, older jobs that now match are not reported as new; use a new Monitor ID for that.
- If a run stops early because of your cost limit or `maxJobs`, the new jobs it could not return are returned as new in the next run, and a baseline that was cut off continues in the next run, so nothing is lost. Baseline jobs beyond `maxJobsPerCompany` are recorded silently.
- If a run is aborted or moved to another server, everything that was already returned is remembered (saved every minute and on abort/migration), so nothing is returned or charged twice.
- If a board's job list could not be loaded completely (a page failed, or the list changed while paging), no job is reported as removed in that run, so you never get false "removed" rows.
- Large boards are fine: the memory is split into several records when needed (tested with 30,000 jobs).
- Workday in monitor mode loads the whole board (20 jobs per request, at most about 3 requests per second per board), e.g. about 1.5 minutes for NVIDIA (2,650 jobs) plus Salesforce (1,150 jobs). The limit is 10,000 jobs per Workday board.
- Combine it with an Apify integration (Slack, email, Zapier, Make, webhooks) to get a message for every new job.

## Pricing

Pay per result: **$2 per 1,000 jobs** (pay-per-event, event `job`). You only pay for jobs returned to your dataset, including `removed` rows in monitor mode. Detection probes, retries, failed companies, duplicate entries and error rows are free.

**Monitor mode: + $0.002 per company checked per run** (event `company-check`), so watching 50 companies daily costs about $3/month plus the new jobs. It is charged once per company whose job board was loaded in that run, also when nothing changed. Very large boards count one check per started 1,000 open jobs (e.g. a Workday board with 2,600 jobs = 3 checks = $0.006), because they need hundreds of requests to scan completely; companies that could not be found or loaded and duplicate entries are free. A daily run over 50 companies that finds 5 new jobs costs 50 checks + 5 jobs = $0.11, not the whole boards. Outside monitor mode there is no per-company fee.

The run stops cleanly when your maximum cost per run is reached: no company is loaded without budget for its check, and nothing is charged twice if the run is restarted.

## Tips

- If auto-detection picks the wrong board (two companies with the same name), enter the board URL or `ats:slug` instead, e.g. `greenhouse:acme`.
- Use **ATS** to skip detection when all your plain company names use the same ATS.
- SmartRecruiters, Workable, Workday, Teamtailor and JOIN need one extra request per returned job for the description (and Workable's salary, Workday's exact date and locations, Teamtailor's employment type and salary, JOIN's date and salary). Turn off **Include job description** for the fastest runs. JOIN jobs then have no posting date and salary; a **Posted within** filter still loads the job pages it needs.
- JOIN pages are loaded slowly on purpose (about 1.5 requests per second), because join.com blocks fast automated traffic. A JOIN board with 50 jobs takes about 40 seconds with descriptions.
- `maxJobsPerCompany` returns the newest jobs first. For Workday it also limits how many pages are loaded outside monitor mode, and title keywords are sent to Workday's own search first, so a search on a board with 5,000 jobs needs only a few requests.

## Limitations

- **Workday:** boards are only found from a career-site URL (or a careers page linking to it), not from a bare company name. Workday returns at most 2,000 results per search; bigger boards are split automatically by job category or location, up to 10,000 jobs per board. Workday has no department field. Workday's search matches whole words, so with title keywords outside monitor mode a keyword that only appears inside a longer word (e.g. `entwickler` in "Softwareentwickler") can be missed on Workday boards; use whole words there.
- SmartRecruiters boards are read up to 20,000 jobs, Teamtailor boards up to 10,000, JOIN boards up to 2,000 (400 pages of 5).
- **JOIN** boards are not guessed from a company name (JOIN slugs are rarely the plain name). Enter the `join.com/companies/...` URL, `join:slug`, or a career page that links to it, or pick **JOIN** as ATS to try plain names. If join.com blocks requests for a while (HTTP 403), you get a free error row; run it again later.
- **softgarden** is read from the feed of the current softgarden career sites (`*.career.softgarden.de` or the company's own domain). An old `*.softgarden.io` link is mapped to the same customer's current site; a company that only has an old softgarden.io site is not supported.
- **Teamtailor** and **softgarden** career sites on the company's own domain are recognized when you enter that site's URL (e.g. `https://jobs.tibber.com`). A plain company website that only links to such a site is not followed further.
- Salaries are only as good as what employers publish; the parser prefers no value over a wrong one.

## FAQ

**Do I need a proxy or an account at these ATSes?** No. All data comes from the public job-board APIs, job feeds and career pages that the ATS vendors provide for job seekers. Nothing needs a login.

**How fresh is the data?** Live. Every run reads the boards at that moment.

**What if a company is not found?** You get a free error row and an entry in `OVERVIEW` with the reason. Try the company's board URL or career page URL, or `ats:slug`. For Workday, use the career-site URL.

**Does it support Workday?** Yes, every public Workday career site (`*.myworkdayjobs.com` and `*.myworkdaysite.com`), including boards with more than 2,000 jobs.

**Does it support Teamtailor, softgarden and JOIN?** Yes. Teamtailor through the public RSS feed of the career site, softgarden through the machine-readable job feed of the career site, JOIN through the public company page. All three work with their own subdomains and, for Teamtailor and softgarden, with career sites on the company's own domain. Many German, Austrian and Swiss small and mid-sized companies use them, so this is a good way to watch hiring in the Mittelstand.

**How do I find a company's JOIN page?** Open the company's job ad on join.com: the address looks like `join.com/companies/{slug}/{number}-{title}`. Enter `join.com/companies/{slug}` or `join:{slug}`.

**Why is the salary empty for some jobs?** The employer did not publish one, or wrote it in a way that cannot be read reliably.

**Is personal data included?** No. Recruiter and hiring-manager fields (e.g. the contact person of a JOIN ad) are never returned, and e-mail addresses and phone numbers in descriptions are replaced with `[email removed]` / `[phone removed]`. If you have a lawful basis to process them (e.g. under GDPR), turn on **Keep contact details in descriptions**.

**Can I get jobs from LinkedIn or Indeed?** No, this Actor reads company career sites (ATS job boards) only. That is often better: jobs appear there first, without duplicates or reposts.

**Can I use it from my own code or an AI agent?** Yes, via the Apify API, the API clients for JavaScript and Python, or the Apify MCP server.

## Legal

This Actor only reads job postings that employers publish through their applicant tracking systems' official public job-board APIs, public job feeds (RSS, JSON) and public career pages. It does not log in, does not bypass any access control or bot protection (if a site blocks requests, the company gets an error row), and loads pages slowly. It does not return personal data: ATS fields about recruiters or hiring managers are dropped, and contact details inside descriptions are redacted unless you turn that off. You are responsible for using the data in line with applicable laws and the terms of the respective services.

## Feedback

Missing an ATS or a field? Open an issue on the Issues tab. Requests are usually handled within a few days.


---

Topics: jobs, job-scraper, workday, greenhouse, lever, ashby, ats, recruiting, apify, mcp-server
