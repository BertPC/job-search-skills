# Job search skills for Claude

Two [Claude skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) that work together to find jobs and tailor your application to each one. They're built for web and software roles.

- **job-prospecting** searches job boards, screens each posting against your preferences, scores the fit, and walks you through the results one at a time. You pick the ones you want.
- **job-apply** tailors a copy of your resume to each job you picked, and writes a short cover letter when one is needed. It only uses facts you've approved, and it tells you what it changed and where the gaps are.

A **Job Search Tracker** page ties them together. It lists every job with its status, fit score, skills match, and your notes.

![The tracker page, with made-up jobs](docs/tracker.png)

Neither skill submits applications. You review the files and apply yourself.

## What you need

These skills use the open Agent Skills format, so other AI tools may be able to load them. However, the tracker, browser steps, and file access are written for Claude, and I haven't tested them anywhere else. Pull requests that add support for other tools are welcome.

- A Claude account with skills and code execution turned on.
- The Claude desktop app, open on your computer. The skills read and write a folder on your computer and open job postings in the app's built-in browser.
- Artifacts with database storage, for the tracker page. Without it, the skills still write shortlist files, but there's no tracker.
- At least one resume as a DOCX file. A simple layout works best: normal paragraphs, no text boxes or multi-column tables.

I built and use these on a Mac. The steps should carry over to Windows, but I haven't tested that. I also haven't tested them in the Claude Code terminal.

## Install

1. Download or clone this repo.
2. Make a ZIP of each skill folder. On a Mac, right-click the folder and choose Compress, or run:

   ```bash
   cd skills
   zip -r job-prospecting.zip job-prospecting
   zip -r job-apply.zip job-apply
   ```

   Each ZIP should contain the skill's folder, not loose files.
3. In Claude, open **Plugins** in the sidebar, click **Add**, choose **Upload plugin**, and upload each ZIP. If your sidebar shows **Customize** instead, go to Customize > Skills and choose **Upload a skill**.

Install both. Each skill relies on the other.

## Set up

Start a chat in the desktop app and say:

> Set up my job search.

Claude will:

1. Ask where your job search folder should live, and create the subfolders.
2. Copy the blank profile into it as `Career Detail.md`, and offer to help you fill it in from your resumes.
3. Ask for one to three base resumes.
4. Publish your own private copy of the tracker page.

You'll end up with this:

```
Job Search/
├── Source Files/
│   ├── Career Detail.md      your settings, preferences, and approved facts
│   ├── your base resumes     DOCX, never edited by the skills
│   └── signature.png         optional, for cover letters
├── Shortlists/               one dated file per search, plus seen.txt
└── Tailored/                 one folder per job, with DOCX and PDF files
```

To set it up by hand, copy [`career-detail-template.md`](skills/job-prospecting/assets/career-detail-template.md) to `Source Files/Career Detail.md` and fill it in. Then ask Claude to publish [`tracker.html`](skills/job-prospecting/assets/tracker.html) as a private artifact with the `db` capability, and put its link in your settings.

## Customize

Almost everything you'd want to change is in `Career Detail.md`, so you can update the skills later without losing your settings.

| Section | What it controls |
|---|---|
| Settings | Your name, tracker link, home area, strong and newer skills, and base resumes |
| Cover letters | When to write one: when asked, always, or never |
| Style | Fonts, resume and summary length, and cover letter opening and sign-off |
| Search preferences | Roles, titles, level, stacks to avoid, location, pay floor, and what you want in a role |
| Do not claim | Skills you don't have, which never go on a resume even if a posting asks for them |
| Work history, Q&A, Proof bank | The facts Claude can draw on when tailoring |

The more you put in the last group, the better the tailoring gets. Real numbers help most.

To change how the skills themselves work, edit the `SKILL.md` files and upload them again. The likely ones:

- **Job boards:** "Sources" in job-prospecting. Remove boards you don't use, and add your own.
- **Fit scoring:** "Fit score rubric" in job-prospecting.
- **Priority order:** the age points table in job-prospecting. The tracker page does the same math in its `agePoints` function, so change both.

If your folder isn't `~/Documents/Job Search/`, change the `JOB_FOLDER` line in the tracker page too. Setup does this for you.

## Use

| Say this | What happens |
|---|---|
| "Run my job search" | Searches, screens, writes a shortlist, and starts the walk-through |
| "Walk me through the shortlist" | Shows each undecided job, and asks you to tailor, skip, or decide later |
| "Tailor 2 and 5" | Tailors those jobs from the latest shortlist |
| "Tailor my picks" | Tailors every job you marked **To tailor** in the tracker |
| "Tailor my resume for [link]" | Tailors for one posting you found yourself |
| "What should I apply to first?" | Lists your tailored jobs in priority order |

Mark a job **Applied** in the tracker once you've sent it.

You can also ask Claude to run the search on a schedule. A scheduled run writes the shortlist and updates the tracker, then waits for you. It skips any site you're signed out of and tells you which ones.

## Good to know

- **Check every resume and letter before you send it.** Claude flags wording that stretches a fact and asks you to confirm it, but the final check is yours.
- **Job boards have their own rules.** Some limit or ban automated access, and accounts can be restricted. The skills go slowly, stop at the first sign of a block, and never enter your password, but read each site's terms and decide which ones you're comfortable using.
- **Searches take a while.** The pauses between requests are there on purpose.
- **Sites change.** Search links and page details in "Sources" were right in December 2026 and may need updating.
- **Keep your own files private.** Don't commit your `Career Detail.md`, resumes, shortlists, or tracker link to a public fork. The `.gitignore` here blocks the usual names, but check before you push.

## Contributing

Fork this and make it your own. Pull requests are welcome too, especially fixes for job boards that have changed, new job boards, and notes on running it on Windows.

Before you open a pull request, check that it doesn't include your own details, such as your resume, `Career Detail.md`, tracker link, or referral links.

I maintain this in my spare time, so replies may take a while.

## License

[MIT](LICENSE)
