---
name: "job-prospecting"
description: "Find and screen web and software job postings, record them in a Job Search Tracker, walk the user through each one, hand their picks to job-apply, and present the tailored results in priority order. Also sets up the job search folder, profile, and tracker on first use."
---

# Job Prospecting

Finds and screens job postings, records each one in the Job Search Tracker, writes a dated shortlist file, walks the user through each one so they can decide, hands the jobs they choose to job-apply, and presents the finished results in priority order. Tailoring resumes and cover letters is the job-apply skill's work, not this one's.

The goal of each search run is completeness: find every new posting that is a good match for the user's skills, not a sample of the best few. The count tells them how many suitable jobs are out there, so they can keep pace with applying. There is no cap on the number of shortlisted jobs.

Entry points:

- **Setup**: the job search folder, `Career Detail.md`, or the tracker doesn't exist yet, or the user asks to set up their job search. See First-time setup.
- **Search**: "run my job search", "find me jobs", or a scheduled run. Search, filter, write the shortlist, then start the walk-through (interactive runs only).
- **Walk-through**: the user says "walk me through the shortlist" (or returns to a scheduled run's shortlist). Go through each entry one at a time (see Walk-through).
- **Picks**: the user names numbers directly (for example, "tailor 2 and 5"), or says "tailor my picks" after marking jobs **To tailor** in the tracker. Skip the walk-through for those and hand them to job-apply (see Handing off).
- **Results**: the user asks for the results or "what should I apply to first". Present the tailored jobs in priority order (see Presenting final results).

## Naming the session

Users keep many of these sessions and have to tell them apart in their chat history. The title is drawn from the first words of the first reply, so open with the title line.

- Search runs: `**Job prospecting: shortlist for YYYY-MM-DD**`, using today's date. The date is known up front, so this line can open the first reply right away.
- If a tool for renaming the session or task is available, use it with the same text. If none is available and the first reply didn't open with the title line, say so in the final summary and give the suggested title so the user can rename it by hand.

## First-time setup

Do this only when something is missing. Interactive runs only; a scheduled run reports what's missing and stops.

1. **Folder.** Ask where the job search folder should live (suggest `Job Search` in their Documents folder), have them create it if needed, and request access to it. Create `Source Files/`, `Shortlists/`, and `Tailored/` inside it.
2. **Profile.** Copy this skill's `assets/career-detail-template.md` to `Source Files/Career Detail.md`. Never overwrite an existing one. Offer to fill it in together: read the user's resumes, draft the per-job sections from them, then ask about Search preferences, the Do not claim list, and Settings. Write only what the resumes say or the user confirms. Leave `[FILL]` on anything still open.
3. **Base resumes.** Ask the user to put one to three DOCX resumes in `Source Files/`, and list them under Settings > Base resumes.
4. **Tracker.** Publish this skill's `assets/tracker.html` as a new private artifact titled "Job Search Tracker", with the `db` capability declared as `{"db": {}}`. Don't change the page's code, except the `JOB_FOLDER` line when their folder isn't `~/Documents/Job Search/`. Put the page's link under Settings > Tracker link. Remind them to keep it private, since it will hold their job search history.
5. Say what's still marked `[FILL]`, then offer a first search. Don't search until Search preferences has at least target titles or roles, a location rule, and a home area (or "remote only").

## Files (on the user's computer)

The job search folder is the connected folder that contains `Source Files/Career Detail.md`. If none is connected, ask the user where it is and request access to that exact folder. In device_bash, connected folders are mounted under `$HOME/mnt/`.

- `Source Files/`: the user's source files: `Career Detail.md` and the base resumes. Every mention of `Career Detail.md` or a base resume in this skill means the copy in `Source Files/`.
- `Source Files/Career Detail.md`: the source of truth for Settings, Search preferences (pay floor, excluded roles, target role types, location rules), the Do not claim list, and the resume bases. Read it at the start of every run. Its rules override this skill if they conflict. If a preference is blank or still marked `[FILL]`, don't filter on it, and mention it in the summary. Lines that start with `Example:` are samples from the template, not facts about the user; ignore them.
- `Shortlists/YYYY-MM-DD.md`: the shortlist for each run. If a file for today already exists from an earlier session, add a suffix (`YYYY-MM-DD-2.md`) rather than overwriting it.
- `Shortlists/seen.txt`: one posting URL per line. Skip any URL already listed. Add every URL that goes on a shortlist, and job-apply adds any URL it tailors for. When checking, compare against both the company URL and any aggregator URL the job was found under.
- Base resumes, for suggesting a fit (don't open or edit them here): Settings > Base resumes lists each one and the kind of role it suits.

Work on the user's computer with device_bash. Deleting files in a connected folder is usually blocked, so write finished files only; do any scratch work outside `mnt/`, such as `$HOME/w`.

## Job Search Tracker

The tracker is the user's own private page; its link is in `Career Detail.md` under Settings > Tracker link. It shows every job in a list with basic filters (search, status, workplace, role section, sort) and a detail pane for the selected job. The user changes a job's status and notes there. The page reads everything from its database collection `jobs`, one document per job, which this skill and job-apply read and write with the artifact database tools. Depending on the app, that's one `ArtifactData` tool (with `list`, `batch`, and `update` actions) or a set of `db_*` tools (`db_list`, `db_write`, and others). Find them with ToolSearch if they aren't loaded, and follow the tool's own parameter names where they differ from the ones here.

The tracker is the live record of every job's status and decisions. The `Shortlists/YYYY-MM-DD.md` files stay as the dated record of each run, but statuses and decisions are read from the tracker.

**At the start of every run:**

- List the `jobs` collection (limit 1000; save the result to a file when there are many) to get each job's current status, notes, and `version`. The user may have changed statuses in the page since the last run.
- If a document with id `example` exists, delete it (it's a sample entry, not a real job).
- **One-time backfill:** if the collection has no real jobs yet, read the earlier `Shortlists/*.md` files and add every entry not marked `skip` or closed, with its decision as the status (`later`, `tailor`, or `new` if undecided). Fill what the shortlist has; leave the rest out. Do this once, then never again.

**Document id:** a lowercase slug of company and title plus the date found, letters, digits, and hyphens only, under 100 characters: `acme-full-stack-engineer-20260115`.

**Fields** (leave out any field with nothing to say; the page handles missing fields):

| Field | Content |
|---|---|
| `company`, `title` | As posted |
| `url` | The company posting URL (trimmed) |
| `source` | `{name, url}`: where it was found, with the aggregator page when there is one |
| `foundOn`, `posted` | `YYYY-MM-DD`; `posted` is the posting date, omitted if unknown |
| `shortlist` | The shortlist file name, such as `2026-01-15.md` |
| `section` | `web` (full-stack, web developer, front-end, integration, customer-facing engineering, cloud) or `wordpress` |
| `workplace` | `Remote`, `Hybrid`, or `On-site` |
| `location` | Location terms and restrictions, such as "US only, Eastern hours" |
| `employment` | `Permanent` or `Contract` (add the length or rate type for contracts) |
| `level`, `pay` | As posted, or "not stated" / "not listed" |
| `coverLetter` | `true` if a cover letter is needed under Settings > Cover letters, `false` if not |
| `baseResume` | The suggested base resume |
| `flags` | Short labels: "staffing agency", "company page not found", "details read from JobRight's copy", "end client: X", "Easy Apply only" |
| `companyInfo` | What the company does, size or stage, anything notable |
| `role` | Two or three sentences on the day-to-day work |
| `required`, `preferred` | Lists of `{skill, have, note}`: `have` is `true`, `false`, or `"partial"`; `note` names the resume or Career Detail fact that covers it, or why it's a gap (say so when it's on the Do not claim list). An either/or ask (see the fit rubric) is one entry, not one per option: name the options in `skill`, set `have` from the best option the user has, and name that option in `note` |
| `fit` | `{score, call, risks}`: score 1 to 5 (rubric below), a frank one- or two-line call, and a list of risks or possible dealbreakers |
| `pros`, `cons` | Short lists, a few words each |
| `status` | `new` when added; see Statuses |
| `statusDate` | `YYYY-MM-DD` of the last status change |
| `history` | Status log, oldest first: a list of `{status, date}`, one entry per status change (see Changing a status) |
| `appliedOn` | `YYYY-MM-DD` the user applied. Set only when they say they applied (see Changing a status) |
| `notes` | The user's notes. Never overwrite them; add to them only when they ask |
| `starred` | `true` when the user has starred the job in the page, meaning they plan to give it extra attention (such as finding a contact at the company). Theirs to set: leave it out of new jobs, and change it only when they ask. It stays on through status changes, and doesn't affect the priority score, `history`, or `statusDate` |
| `tailored` | Written by job-apply: `{date, folder, coverLetter, added, removed, gaps}` |

**Fit score rubric:**

- 5: strong. Every required skill matched, pay and terms fine, no real risks.
- 4: good. One minor gap or risk.
- 3: fair. One required skill missing, or a notable risk (pay unclear, big company, location fine print).
- 2: stretch. Several required gaps or a serious risk.
- 1: long shot. Kept only because it's borderline on purpose.

Level counts toward the score. When Search preferences name a target level, a role at that level (or with no level stated) scores one point higher than an otherwise equal role above it. When required years sit on a tool listed under Settings > Newer skills, count it as a required gap even if the skill is on their resume.

**Either/or asks:** when a posting accepts any one of several skills ("JavaScript or TypeScript", "frameworks such as React or Next.js", "AWS, Azure, or GCP"), the ask is met if the user has any one of them. Score it on the option they have, and don't count the options they lack as a gap or a risk, even when one is on the Do not claim list. Only a skill the posting requires on its own counts against the score. If the ask names required years, the newer-skills rule above applies to the option they have; an option they have used for a long time meets the ask outright.

**Statuses:** `new`, `tailor` (shown as "To tailor"), `later`, `tailored`, `applied`, `screening`, `interviewing`, `skip`, `rejected`, `closed`. "Active" in the page means anything but `skip`, `rejected`, and `closed`.

**Changing a status:** every status write, from this skill or job-apply, does three things in the same `update`: sets `status`, sets `statusDate` to today, and appends `{status, date}` to `history`. The page logs the user's own changes the same way.

- Read the document first and append to its current `history`. Never remove, reorder, or redate existing entries.
- If `history` is missing (jobs added before the log existed), start it from the dates on record, the same way the page does: `new` on `foundOn`, `tailored` on `tailored.date`, `applied` on `appliedOn`, then the current status on `statusDate`, sorted by date. Then append the new entry.
- Set `appliedOn` only when the user says they applied, using the date they give (today if they don't give one), and add an `applied` entry to `history` with that date. Never set it on a guess.
- Leave `appliedOn` alone when a job moves on to `screening`, `interviewing`, `rejected`, or `closed`, so "how long ago I applied" stays accurate.

**Priority score** (the page computes this; use the same formula when ordering in chat): `fit score × 4 + age points`, where age is days since `posted` (or `foundOn` when the posting date is unknown):

| Age | 0-3 days | 4-7 | 8-14 | 15-21 | 22-30 | over 30 or unknown date |
|---|---|---|---|---|---|---|
| Points | 0 | 1 | 3 | 4 | 2 | 0 (unknown: 1) |

Fit counts most, and among similar fits, postings in their second and third week come first because they are closer to closing. Very old postings get fewer points because many are already filled. If the user asks to change the weighting, change the table here and the `agePoints` function in the page together.

**Writing:** create new jobs with `set`, up to 50 per call, with no version for new documents. Change existing jobs with `update` and the version from the latest read; if a write reports a newer version, re-read that document and redo the write so the user's own changes aren't lost.

**If the tracker can't be reached** (the tool is missing or errors), finish the run with the shortlist file as usual, say plainly that the tracker wasn't updated, and add the run's jobs to it at the start of the next run.

## Search criteria

Read Search preferences in `Career Detail.md` first. They decide:

- **Role priority.** The order of role types on the shortlist and where search effort starts. Priority is not a reason to leave out good matches in a lower-ranked type.
- **Target level.** Which levels are the core of the shortlist, which to keep only under a condition (for example, senior roles only when the required skills sit on the user's Strong skills), and which to drop. Mark any role kept from outside the target level in the fit line, with the reason. When the user has a long career and a junior role passes, note in the fit line that employers rarely hire experienced candidates into these, so odds are lower. Don't add level words to search queries. Judge level from the title, the required years, the pay, and the requirements.
- **Stacks to avoid.** Drop jobs whose main stack is on this list. Jobs that accept any major stack, or list the avoided one only as a nice-to-have, are fine unless the preferences say otherwise.
- **Employment type**, such as permanent or contract.
- **Location.** Remote, on-site, or hybrid, and how near the home area an on-site or hybrid job must be.
- **Company preferences**, such as size. These are a ranking factor, not a filter.
- **Pay floor and excluded roles.**

## Search thoroughly

Every run should cover every working source and every relevant title, so the shortlist reflects the real number of new matches.

- **Title queries.** Run each of these against each source that supports search, one term at a time: Full Stack Developer, Full Stack Engineer, Web Developer, Web Engineer, Software Engineer (keep only web-focused results), Front End Developer, Front End Engineer, React Developer, Python Developer (web-focused), WordPress Developer, Integration Engineer, Solutions/Integration Developer, Web Application Engineer, Product Engineer, Solutions Engineer, Implementation Engineer, and Forward Deployed Engineer (keep only the web or SaaS ones with real hands-on building; skip pre-sales-only roles). If Search preferences has its own list of titles, use that list instead. Never search a title listed there under titles to skip.
- **Page through results.** Keep going past the first page of each query until a page yields no new, in-window matches.
- **Don't stop early.** Only stop searching when every source and title query has been covered or skipped for a stated reason. If a run must stop short (time, blocks, sign-ins), say exactly which sources and queries weren't covered so the count isn't mistaken for complete.
- **"New" means not in `seen.txt`.** Count and report jobs already seen separately, so the user can tell the difference between "few new jobs" and "few jobs".

## Keep approval prompts to a minimum

Every new site opened in the built-in browser asks the user to click "allow", and WebFetch also asks for approval on a URL that didn't come from a search result or from the user. Both defeat the point of an efficient search. So, during the search phase:

- **Search first, then fetch.** WebSearch needs no approval, and WebFetch on a URL that appeared in a search result usually doesn't either. To read a company posting, search for the company name plus the job title so the posting URL shows up in results, then fetch it. Don't WebFetch a URL copied out of a web page.
- Greenhouse boards have a public JSON list (`https://boards-api.greenhouse.io/v1/boards/<company>/jobs`), Lever has `https://api.lever.co/v0/postings/<company>/<id>` (shows createdAt), and Ashby has `https://api.ashbyhq.com/posting-api/job-board/<company>` (shows publishedAt). Use these to confirm a job is still open and how old it is.
- **JobRight job pages** (`jobright.ai/jobs/info/<id>`) carry the full job description, the posting date (`publishTime`), and the company's own posting link (`originalUrl`). While on jobright.ai, read them with a same-origin fetch in the page (javascript_tool) instead of opening each company site. Mark these entries "details read from JobRight's copy".
- **Sites already allowed** in the browser don't prompt again. Prefer sites the user has already allowed; the usual ones are google.com, dice.com, jobright.ai, weworkremotely.com, job-boards.greenhouse.io, apply.workable.com, and jobs.lever.co.
- If a new site truly needs the browser, request access with scope "site" (not "once") so it's asked only once ever.

The walk-through is different: the user is there and wants to see each posting, so opening the company page in the browser is expected. Request access with scope "site" when needed.

## Pace requests on every site

Job boards and hiring systems throttle or flag accounts that send many requests quickly. A few dozen result pages in a few minutes can be enough to get an account restricted. Protecting the user's standing on these sites matters more than search speed.

- One request at a time per site. Never send parallel requests to the same host, including through WebFetch. Different sites can run side by side.
- Pause between requests: at least 15 seconds between page loads or API calls on the same site, 30 seconds or more on JobRight, Dice, Adzuna, and LinkedIn, and 45 seconds or more on ZipRecruiter (including opening individual job pages there).
- Cap pages per search: at most 5 result pages per title query per site per run (3 on ZipRecruiter). Prefer each site’s own “newest first” sort so the first pages hold the in-window jobs.
- Prefer feeds that need no searching: JobRight Recommended, the Greenhouse dashboard, ZipRecruiter's jobseeker home (suggested jobs), job-alert emails (when an email connector is available), and a company’s own board once it’s known.
- Stop at the first sign of throttling: “Account Restricted,” HTTP 429, a CAPTCHA, or a sudden run of errors. Stop all requests to that site for the rest of the run, save what’s already collected, and report it under “Sources skipped.”
- Reuse what’s already loaded. When a site’s results are already in the browser, re-read them from there instead of requesting again.
- Signed-in sources: if a source needs the user's account, open its sign-in page and ask them to sign in. Don’t skip it silently. A scheduled run skips it and reports it.

## Sources

- **JobRight** (jobright.ai, in the browser; needs the user's sign-in). Check Recommended (scroll to the end), and also search each title query: `https://jobright.ai/jobs/search?value=Full%20Stack%20Developer`, `?value=Web%20Developer`, and so on.
- **Greenhouse dashboard** (`https://my.greenhouse.io/dashboard`, in the browser; needs the user's sign-in). The dashboard has a section of suggested jobs in a carousel, matched to the resume the user keeps on their Greenhouse profile. Click through the whole carousel (it shows only a few cards at a time) and record every card, then screen each one like any other lead. Suggested jobs link to the company's own Greenhouse board, so that link counts as the company posting; confirm it's still open and check its age with the Greenhouse JSON list above.
- **Google job search** (Google's jobs panel, in the browser: `https://www.google.com/search?q=<query>&udm=8`). Run each title query with "remote" and, if on-site or hybrid work is allowed, with the home area. Skip results that only point to JobLeads, Learn4Good, and similar repost sites unless the company posting can be found.
- **Web search for hiring-system postings**, for example: `"full stack engineer" remote US site:jobs.lever.co OR site:job-boards.greenhouse.io OR site:jobs.ashbyhq.com` (use extended mode). Repeat for the main title queries. Check the posting age with the APIs above.
- **ZipRecruiter** (ziprecruiter.com, in the built-in browser; needs the user's sign-in). It has aggressive bot detection, so treat it as the most fragile source: follow the ZipRecruiter limits in Pace requests, and never use WebFetch or same-origin fetch loops against it.
  - Request site access with scope "site" the first time.
  - Start at `https://www.ziprecruiter.com/jobseeker/home`. If it shows a sign-in page instead, ask the user to sign in (see Sign-ins and blocks) and keep working other sources meanwhile.
  - First read the suggested jobs on the home page (scroll slowly to the end; one scroll every few seconds, not rapid-fire). This feed costs no searches, so take everything from it before searching.
  - Then search the main title queries only, in role-priority order (Full Stack Developer, Full Stack Engineer, Web Developer, Front End Developer, React Developer, WordPress Developer), using the site's search box with the Remote filter and the shortest "posted within" filter that still covers the window (7 days, or 30 when the last run was long ago). After the first search, note the resulting URL pattern and reuse it by editing only the search term, rather than clicking through filters again.
  - Read listings from the results page and the job detail panel already loaded in the browser; open a separate job page only when the panel lacks what screening needs.
  - ZipRecruiter is an aggregator: follow each listing to the company posting (see Company URLs), finding it through web search rather than more ZipRecruiter page loads.
  - Stop ZipRecruiter for the run at the first CAPTCHA, "unusual activity" or "verify you are human" page, sign-out, or error run, and report it under "Sources skipped".
- **Dice** (dice.com, in the browser). Use `filters.workplaceTypes=Remote` and `filters.postedDate=SEVEN` (or THIRTY). Search one term at a time; OR queries return poor results. Page through all results.
- **Tech Jobs for Good** (techjobsforgood.com).
- **We Work Remotely**, **Himalayas** (WebFetch works well, e.g. `https://himalayas.app/jobs/full-stack-developer`), **Remotive**, **Remote OK**, **Working Nomads**, and the latest Hacker News "Who is hiring?" thread.
- **jobs.wordpress.net** for WordPress and freelance-project leads.
- **Postkilo** (postkilo.com, WebFetch; no sign-in). A remote-jobs aggregator that copies listings from company career pages, Remotive, and Arbeitnow every few hours, newest first. Read the category pages `https://postkilo.com/fullstack/` and `https://postkilo.com/frontend/` (and `https://postkilo.com/software/`, keeping only web-focused results). It has no search, so the title queries don't apply here; screen the listed jobs directly.
  - The page loads only its first batch of rows as HTML and pulls the rest with JavaScript from `/data/` or `/api/`, which robots.txt disallows. Read only what the page itself returns; never fetch `/data/` or `/api/` paths, and don't try to page past the first batch. Since the list is newest first, that batch should cover the recent window; note in Coverage how far back it reached.
  - Its Region and "I'm based in" filters work only in the browser, so check location in screening: drop rows marked for countries other than the user's, and confirm "Remote (unspecified)" ones on the company posting.
  - Each job page (`postkilo.com/jobs/<slug>/`) has the full description, the posting date, and an "Apply on <company>'s site" link to the company posting. Use that link as `url` (trimmed of `gh_jid`-style tracking only when the page still opens without it; Greenhouse `gh_jid` identifies the job, so keep it) and record the Postkilo page under `source`. Rows marked with an arrow already link off-site.
  - Its terms allow normal browsing but ask visitors not to send a flood of automated requests. Fetch one page at a time with at least 15 seconds between requests, open job pages only for rows that pass a first screen on title, level, and location, and cap it at about 40 requests per run.
  - Because it pulls from Remotive, expect duplicates; match against `seen.txt` and this run's results by company URL.
- **Adzuna** (adzuna.com, in the built-in browser; it blocks WebFetch). Request site access with scope "site" the first time. Adzuna matches the exact words typed, and close variants return different results, so run all of these every time, paging through each: "Web Developer remote", "Full Stack Engineer remote", and "Fullstack Engineer remote". Run the first one from the site's search box with the location set to the user's country, note the resulting URL (`https://www.adzuna.com/search?loc=<id>&q=Web+Developer+remote`), and reuse it by editing only `q`. Separate search words with `+`. Adzuna is an aggregator: follow each listing through to the company posting (see Company URLs).
- **Insight Global** for mostly contract positions; they don't seem to allow linking directly to jobs, but there is a Job ID that can be copied from the job details; use `https://insightglobal.com/jobs/search/all/full-stack-ai-engineer?workTypes=remote&distance=5&page=1` (or `web-developer` variation -- keywords in URL are dash-delimited).
- **micro1** (remote contract roles; only when contract work is wanted). Start at `https://www.micro1.ai/experts/opportunities`, or at the user's own referral link if one is listed under Settings > Referral links, so the referral counts. The job list may be built with JavaScript, so read it in the built-in browser if a plain fetch comes back empty, requesting site access with scope "site" the first time. Individual postings live at `jobs.micro1.ai/post/<id>` and can be read with WebFetch when they turn up in search results.
  - Keep only real development contracts: building or maintaining software for micro1's client as part of their team (full-stack, front-end, web, integration, and the other target roles). Screen these like any other posting.
  - Skip AI training and evaluation work, which makes up most of micro1's software listings, unless Search preferences ask for it. Signs include "AI Trainer" or "domain expert" in the title, pay per task, or a description about creating, reviewing, or grading tasks to train or evaluate AI models. Count these as their own drop reason ("AI training: N").
  - Set `employment` to `Contract` with the length and rate type, add a `cons` item when the posting mentions time tracking or screen monitoring, and judge an hourly rate against the floor's hourly equivalent (annual floor divided by 2,080).
  - micro1 is the contracting company, so the `jobs.micro1.ai` post counts as the company posting; use it as `url`. When the user has a referral link, record it under `source` (name "micro1 (referral)") and add the flag "apply through referral link", so the application goes through it. Do the same when a micro1 listing turns up on another board (Dice, Himalayas, Arc, and others repost them widely), and dedupe by the post id.
  - Pace it like other sites: one request at a time, at least 15 seconds apart.
- LinkedIn and Indeed block automated searching, so use them only through job-alert emails if an email connector is available.

Skip postings older than about 30 days, and skip any URL in `seen.txt`. Prefer postings from the last two weeks; older ones are more likely to have closed by the time the user acts.

### Sign-ins and blocks

- Never enter the user's password or create an account.
- **Interactive run, source signed out** (JobRight, the Greenhouse dashboard, ZipRecruiter, or any other source that needs the user's account): open the source's sign-in page in the built-in browser, call tabs_context to see whether the browser pane is showing, and ask the user with SendUserMessage to sign in. If the pane is hidden, tell them to click the globe icon, or press Cmd+Shift+B on a Mac (they may need to close what's in the side panel) first. Keep searching other sources while they sign in, then come back to that source once they say they're done (or check whether it's signed in before writing the shortlist).
- **Scheduled run:** never stop for a sign-in. Skip the source and report it, so the user can sign in before the next run.
- CAPTCHA or bot check: skip that source for this run and keep going.
- In the results, list each skipped source and why (for example, "JobRight: signed out" or "Google: CAPTCHA").

## Reading postings

- Read company postings with WebFetch first during the search (see the approval rules above). Fall back to the built-in browser (preview_start, then get_page_text) when the fetch is empty, blocked, or says the job is filled. Plain fetches sometimes get a bot version of the page; some career sites return "this job has been filled" to a fetch while the live page is open.
- Trim tracking parameters (`utm_*`, `ccuid`, `_ccid`, `gh_src`, `ref`, `iis`, `oga`, and similar) from every URL before opening it, and record the trimmed URL.
- A page that looks empty or bot-blocked is not proof the job is closed; check it in the browser first. A redirect to a search page with "notFound", or a board that says the job is no longer active, does mean it's closed.

## Company URLs, not aggregators

Every shortlisted job should link to the posting on the company's own site, not to the place it was found.

- **Counts as the company's own posting:** the company's careers page, or its hiring system pages (Greenhouse, Lever, Ashby, Workable, BambooHR, Workday, SmartRecruiters, Recruitee, Rippling, iCIMS, Paylocity, JazzHR/applytojob, and similar) under that company's account.
- **Aggregators to look past:** Google job search, JobRight, Adzuna, LinkedIn, Indeed, ZipRecruiter, Appcast, Dice, Glassdoor, Built In, JobLeads, Learn4Good, and the remote job boards above when they link onward.
- **How to find it:** use JobRight's `originalUrl` when there is one; otherwise search the web for the company name plus the exact job title and "careers".
- **"Easy Apply" postings.** LinkedIn Easy Apply, Dice Easy Apply, Indeed Apply, ZipRecruiter 1-Click Apply, and similar one-click buttons send the application through the board, not the company. For every one of these, look for the same opening on the hiring company's own site (or the staffing agency's own site, when an agency posted it): search the company name plus the exact title and "careers" or "jobs", and check the company's careers page or hiring-system board. Match on title, location, and the key details (rate, contract length, end client, job or requisition ID when given). When it turns up, use that URL as `url`, record the board listing under `source`, and apply there. Keep the Easy Apply link only when no company or agency posting can be found, and flag the entry "Easy Apply only".
- **Confirm the details from the company page** when it can be read without a new approval prompt; otherwise confirm them during the walk-through. If the company page says the job is closed, or the company's board no longer lists it, drop it, even if the aggregator still lists it.
- **Exceptions where the board link is fine:** postings that exist only on the board (Hacker News threads, jobs.wordpress.net, some Tech Jobs for Good and We Work Remotely listings that are posted directly there).
- **If no company page turns up** (or the only onward link is LinkedIn), keep that link and mark the entry "company page not found".
- **Staffing agencies:** many Dice and some JobRight postings come from recruiters or staffing firms. Say so in the entry and name the end client if it's given. The agency's own careers site counts as the company page here: find the posting there, as for Easy Apply, and use that link. Keep the board link only when the agency's site doesn't list it.

## Filtering

Confirm the details of each posting before it goes on the shortlist. Include every job that passes; don't trim the list to a top few. Drop a job only when:

- Its main stack is one to avoid (see Search criteria).
- It turns out to be on-site or hybrid outside the home area, or remote with a location restriction the user can't meet (for example, another country, a list of eligible states or regions that leaves out theirs, a required metro area out of reach, or a security clearance or citizenship requirement they haven't said they meet).
- The posted pay is clearly below the pay floor. If pay isn't listed, keep it and note that.
- It's filled, closed, or expired, or posted more than about 30 days ago.
- It requires a niche platform the user doesn't have as a core skill (for example, Adobe Edge Delivery Services or ColdFusion as the main stack).
- It's an excluded role type, or clearly outside the target role types.
- Its level is one Search preferences say to drop, or fails the condition set for keeping it.
- It's a duplicate of another posting for the same job. Keep one entry, using the company URL.

When counting drops, report level drops as their own reason (for example, "level: 6") so the user can see how many were set aside for level alone.

Keep borderline jobs and say what's borderline in the fit line, rather than dropping them silently. Call out any required skill on the "Do not claim" list in `Career Detail.md` as the gap, unless it's one option in an either/or ask that the user meets with another option.

Keep a tally as you go: postings reviewed, already in `seen.txt`, dropped (by reason), and shortlisted.

## Writing the shortlist

Start `Shortlists/YYYY-MM-DD.md` with a **Counts** block:

- New matches shortlisted: total, and per section
- Postings reviewed, already seen (skipped), and dropped, with a count per drop reason (for example, "location: 9, stack: 4, pay below floor: 3, closed: 5")
- New matches per source
- Backlog, from the tracker: jobs from earlier runs with status `new` or `later`, and any with status `tailor` that job-apply hasn't handled
- Coverage: "all sources and title queries covered", or which ones weren't

Then the jobs, in two sections, "Full-stack and web developer roles" and "WordPress-focused roles", in the order Search preferences rank them (leave out an empty section). Number entries continuously across both sections, highest priority score first within each (see Job Search Tracker). For each job:

- Company and job title as a clickable Markdown link to the posting (company URL per the rules above), for example `1. **[Acme: Full Stack Engineer](https://jobs.lever.co/...)**`. Never leave a bare URL on its own line.
- Where it was found (with the aggregator page as a link, when there is one) and the posting date, plus "company page not found", "staffing agency", "Easy Apply only", or "details read from JobRight's copy" when that applies
- Permanent or contract
- Level (as posted, or "not stated")
- Pay (salary or rate, exactly as posted, or "not listed")
- Location terms, including restrictions like "must live near X", US-only, or time zones
- Whether the posting asks for a cover letter
- Which base resume fits best
- Fit score and priority score, one line on fit, plus the biggest gap

Every URL anywhere in the file is a Markdown link (`[text](url)`, or `<url>` when there's no good link text), so the user can click straight through.

End the file with a short "Sources skipped" line if any were skipped, and why, and a "Dropped after checking" line for notable jobs that were dropped.

Add each shortlisted URL to `seen.txt`, both the company URL and the aggregator URL it was found under. Postings dropped during filtering are not added, so they can be reconsidered if the criteria change.

If nothing passes the filters, still write the file with the Counts block and a one-line note saying so.

**Add every shortlisted job to the tracker** with status `new`, `statusDate` today, and `history` set to `[{status: "new", date: <today>}]`, filling all the fields in the Job Search Tracker table, including the full detail the walk-through brief uses (company, role, skills match, fit call with risks, pros, and cons). Researching these now means the tracker is complete even if the user decides in the page instead of the walk-through, and the walk-through only has to confirm them.

## Presenting the shortlist

- **Interactive run:** lead with the counts (new matches, per section, backlog, and coverage), then a compact overview (one line per job: number, company, title, pay, fit score, and a few words on fit), grouped like the file, with any skipped sources in one line. Mention that the jobs are in the tracker, where they can also decide on them. Then start the walk-through right away, from #1.
- **Scheduled run:** save the file and update the tracker, send a short summary with SendUserMessage (count of new matches and backlog, the top two or three by priority with company and title, any skipped sources, and the file name, and that they're in the tracker), and stop. Postings close quickly, so the summary should suggest the user walk through the list soon. When they come back, start the walk-through.

## Walk-through

Go through the jobs with tracker status `new` (this run's shortlist first, then any left from earlier runs), one at a time in priority order, so the user can see each posting and decide. Skip any job they have already decided in the tracker. For each job:

1. **Open the posting in the built-in browser** at the company URL (preview_start, or navigate in the same tab). If the entry is still flagged "Easy Apply only", first try once more to find the company or agency posting, and update `url` and the flag if it turns up. Request site access with scope "site" if needed. Then call tabs_context. If the pane is hidden, ask the user to click the globe icon, or press Cmd+Shift+B on a Mac (they may need to close what's in the side panel) before continuing; do this once, not for every job.
2. **Re-check it's live.** Read the page with get_page_text. If it's closed, filled, or not found, say so in one line, mark it closed in the shortlist file, set its tracker status to `closed` (logged as in Changing a status), and move to the next job without asking. If the live page differs from the tracker entry (pay, terms, requirements), update the entry.
3. **Brief the user** in a SendUserMessage, detailed enough to decide on, from the tracker entry, in this order:
   - **Header:** `#N of M: Company, Title`, with the title linked to the posting.
   - **The company:** what it does, rough size or stage, and anything notable (mission, agency vs. product, Glassdoor rating if seen).
   - **The role:** two or three sentences on what the job actually is day to day, and who it reports to or works with if stated.
   - **Terms:** permanent or contract, level, pay as posted, location rules, posting date, and whether a cover letter or application questions are required.
   - **Requirements match:** the required skills, each marked as a match (with the resume or Career Detail fact that covers it) or a gap; then the preferred skills the same way. Mark an either/or ask as a match on the option the user has. Flag anything on the Do not claim list that the posting requires on its own.
   - **Fit call:** the fit score, a frank one- or two-line take on how strong a candidate the user is and why, plus anything that might be a dealbreaker for them (low pay, company size, a stack they avoid, travel, weak reviews).
   - **Pros and cons**, a few words each.
   - **Suggested base resume.**
4. **Ask for a decision** with AskUserQuestion: "Tailor", "Skip", or "Decide later". The user can also type a note, such as a question about the job; answer it, then ask again.
5. **Record the decision** in the tracker (status `tailor`, `skip`, or `later`, with today's `statusDate` and a `history` entry, as in Changing a status; add a note they gave to `notes`, after any notes already there) and in the shortlist file next to the entry (`Decision: tailor`, `skip`, or `later`, with the note), then move to the next job.

When all jobs are done, list the ones marked "tailor" and hand them to job-apply in one batch (see Handing off), unless the user asked to tailor each one right after deciding. Jobs marked "later" stay in the tracker and count toward the backlog.

If the user stops partway through, nothing more is needed: the jobs still at `new` in the tracker are where the next walk-through starts.

## Handing off

When there are jobs to tailor (from the walk-through, numbers the user named directly, or jobs they marked **To tailor** in the tracker):

1. Read the matching tracker documents (for numbers, find them through the most recent shortlist, or the one they name) to get each URL, notes, and suggested base resume.
2. Invoke the job-apply skill and pass it the picked jobs: tracker document id, URL, company, title, suggested base resume, and the shortlist file name. Mention whether each posting was confirmed live during the walk-through, with the date.
3. job-apply handles the posting check, tailoring, cover letters, and the tracker's `tailored` field from there.
4. job-apply presents its results in priority order (see its Presenting results). Don't repeat them afterward.

## Presenting final results

When the user asks for results (or "what should I apply to first") outside a tailoring run, present every job with tracker status `tailored` that they haven't yet marked `applied`, in priority order, highest first, so they apply first to the jobs they have the best chance at before they expire. Re-read the tracker first so the order reflects today's ages and any status they changed.

Open with one line on the order: "Ordered by fit and posting age; postings in their second and third week come first among similar fits, since they close soonest." Then, for each job:

- **`#N: Company, Title`**, linked to the posting, with the priority score, fit score, and age (for example, "priority 19: fit 4, posted 12 days ago"). Add "★ starred" when `starred` is `true`; it doesn't change the order.
- **Terms:** workplace and location terms, permanent or contract, pay as posted.
- **Fit call:** the call and its main risks, in one or two lines.
- **Tailored:** the folder name, what was added or reworked and what was removed (a few words each), and the gaps that remain.
- **Cover letter:** written or not needed.
- **Act by:** a plain nudge based on age, such as "apply today; posted 19 days ago" or "fresh; this week is fine".

End with a one-line reminder that they can mark each job **Applied** in the tracker as they go.