---
name: "job-apply"
description: "Tailor a resume (and a short cover letter when one is needed) for a job posting URL the user gives, or for jobs picked from a job-prospecting shortlist or the Job Search Tracker, and record the tailoring in the tracker."
---

# Job Apply

## FIRST: name the session (before any reply text)

Users keep many of these sessions and have to tell them apart in their chat history, so the job belongs in the session title, not just "Job apply". The title is drawn from the first words of the first reply, so those words must be the title line.

- **Read before you write.** Open and read the posting before writing any reply text at all. Your first action is a tool call, not a sentence. Don't open with a sentence like "I'll tailor your resume for this posting." The first words of the first reply are the title line.
- One job: start the reply with a line naming the company and title, such as `**Job apply: Acme - Senior Full-Stack Engineer**`. Name the company and title again in the first sentence.
- Several jobs at once: name the companies, such as `**Job apply: Acme, Globex, Initech**`.
- If the user replaces the link mid-run, start the next message with the corrected title line.
- If a tool for renaming the session or task is available, use it with the same text. If none is available and the first reply didn't open with the title line, say so in the final summary and give the suggested title so the user can rename it by hand.

## Entry points

Two entry points. Pick from the request:

- **Single posting**: the user gives a job posting URL, with or without a comment. Tailor for that one job.
- **Shortlist picks**: the user picks numbers from a shortlist in `Shortlists/` (usually one written by the job-prospecting skill), marks jobs **To tailor** in the Job Search Tracker, or job-prospecting hands the picks over. Look up each picked job in the tracker for its URL, notes, and suggested base resume, then tailor those jobs.

Finding and filtering jobs is the job-prospecting skill's work, not this one's.

## Job Search Tracker

The tracker is the user's own private page (its link is in `Career Detail.md` under Settings > Tracker link), backed by the database collection `jobs` (one document per job), read and written with the artifact database tools (`ArtifactData`, or the `db_*` tools; find them with ToolSearch if needed). The job-prospecting skill defines the fields, statuses, document ids, and the priority score; follow its "Job Search Tracker" section. Every status change follows its "Changing a status" rule: set `statusDate` to today and append `{status, date}` to the job's `history`, never removing or redating existing entries. This skill writes two things:

- **After tailoring each job**, `update` its document (with the version from your latest read) with status `tailored`, today's `statusDate`, a `tailored` entry appended to `history`, and a `tailored` object:
  - `date`: today, `YYYY-MM-DD`
  - `folder`: the `Tailored/...` folder name
  - `coverLetter`: `true` or `false`
  - `summary`: the new summary text
  - `added`: each new, swapped-in, or reworked bullet, a short phrase each with the posting ask it targets
  - `removed`: each bullet or sub-bullet taken out, a short phrase each with why
  - `gaps`: the remaining gaps, most important first, marked required or preferred. Leave out options the user lacks in an either/or ask they meet with another option (see job-prospecting's fit rubric)
  
  If a live posting turns out to be closed and the user decides not to continue, set status `closed` instead, logged in `history` the same way.

  If the user says they have applied, set status `applied` and `appliedOn` to the date they give (today if they don't give one), with an `applied` entry in `history` on that date. Never set `appliedOn` unless they say so.
- **For a single posting the user sent directly** that isn't in the tracker yet, create its document first (id and fields as job-prospecting defines them, as far as the posting gives them, including the fit score, skills match, pros, and cons, with `history` starting as `[{status: "new", date: <today>}]`), then add the `tailored` field and status as above.

Never overwrite the user's `notes`. If the tracker can't be reached, finish the work, say so plainly, and give the tailoring details in chat so they can be added later.

## Files (on the user's computer)

The job search folder is the connected folder that contains `Source Files/Career Detail.md`. If none is connected, ask the user where it is and request access to that exact folder. If they haven't set one up, use job-prospecting's First-time setup. In device_bash, connected folders are mounted under `$HOME/mnt/`.

- `Source Files/Career Detail.md`: the source of truth. It holds the user's Settings, approved extra material per job, depth labels, the **Do not claim** list, tailoring rules, the summary openings and proof bank, and search preferences. Read it at the start of every run. Its rules override this skill if they conflict. Lines that start with `Example:` are samples from the template, not facts about the user; never use them on a resume or letter. Treat anything still marked `[FILL]` or `[CONFIRM]` as not on record.
- Base resumes: the DOCX files in `Source Files/` listed under Settings > Base resumes, each with the kind of role it suits and any notes on what must stay the way it is (for example, "older roles have no dates; never add them"). Follow those notes. Never edit a base resume.
- `Shortlists/YYYY-MM-DD.md`: shortlists written by job-prospecting. Read the picked entries from here. `Shortlists/seen.txt`: one posting URL per line; add each URL you tailor for so later prospecting runs skip it.
- `Tailored/YYYY-MM-DD Company - Job Title/`: tailored outputs. Each job folder holds:
  - `<User's Name> - <Job Title> - <Company>.docx` and `.pdf` (the resume)
  - `<User's Name> - Cover Letter - <Company>.docx` and `.pdf` (only when a cover letter is written)

`<User's Name>` is the name under Settings > Name. In folder and file names, replace characters a file system can't take, such as `/` and `:`, with a hyphen.

Work on the user's computer with device_bash. It usually has python3, python-docx, soffice, pdftotext, pdfinfo, and pdffonts; check, and install what's missing. Stage a file to the cloud only to look at a rendered PDF page.

Deleting files in a connected folder is usually blocked, so do scratch work (unzipped docx folders, temporary zips, soffice conversions) in a scratch directory outside `mnt/`, such as `$HOME/w`, and copy only finished files into the folder. Running soffice inside the folder leaves lock and `.tmp` files behind.

### Style settings

Some choices here are taste, so they live in `Career Detail.md` under Settings > Style. Read them at the start of every run. When one is blank, use the default:

| Setting | Default |
|---|---|
| Heading font | Arial |
| Body font | Leave as the base resume has it |
| Resume length limit | Two pages |
| Summary length | Two short paragraphs, about 90 to 110 words in total (one of about 60 to 75 when space is tight) |
| "Looking for a role..." sentence in the summary | Yes |
| Years of experience to state | None; leave years out |
| Cover letter length | Three short paragraphs, under about 150 words |
| Cover letter opening | "I'm excited to apply for the <Job Title> role at <Company>." |
| Cover letter sign-off | "With appreciation," |
| Punctuation | Minimize em dashes; use the Oxford comma |

### Fonts

Resumes often use a heading font that isn't installed everywhere. Where it's missing, the document falls back to another font, often a serif one, and the headings look wrong. So headings go in one common font.

- In every tailored resume and cover letter, set the name, title line, and section headings to the heading font. Look at which fonts `word/document.xml` uses for them, and replace those font names in all `w:rFonts` attributes (`w:ascii`, `w:hAnsi`, `w:cs`, `w:eastAsia`). Do this in the same python pass as the text edits in Tailor mode step 6, and also in `word/styles.xml` if the heading fonts are set there. If headings and body text share a font, change only the heading runs.
- Keep sizes, colors, bold, and caps as they are; only the font name changes.
- Verify with `pdffonts` on the converted PDF: only the heading and body fonts may appear. (The scratch soffice may substitute a metric-identical font, such as Liberation Sans for Arial or Carlito for Calibri; that's expected.)

### Header link

Settings > Base resumes can name a different header link for each base, such as a GitHub profile for engineering roles and a portfolio site for website roles. When the base resume you copied shows a different link than the one listed for it:

- Change both the visible text and the hyperlink target: find the `<w:hyperlink>` around the old link's text, look up its `r:id` in `word/_rels/document.xml.rels`, and set that relationship's `Target` to the new address (keep `TargetMode="External"`). If the text isn't hyperlinked, add a hyperlink relationship and wrap the run the same way the email link is wrapped. Keep the run's font, size, color, and underline as they are.
- If the base already shows the listed link, or no link is listed, leave the header as it is.
- The contact line must stay on one line. If the swap makes it wrap, say so rather than trimming other contact details.
- Do this in the same python pass as the text edits and font swap (Tailor mode step 6). The cover letter is built from the tailored resume's header (step 11), so it carries the same link.

### Sub-bullets in `Career Detail.md`

Some entries have indented sub-bullets under a main bullet, such as "Set up the CI/CD process for our main product", whose sub-bullets might cover the Git workflow, automated checks, nightly tests, and deployment steps.

- A main bullet and its sub-bullets are one unit. Bring the sub-bullets along with the main bullet by default.
- Drop a sub-bullet only when it has no bearing at all on the posting. When a sub-bullet is merely less central, keep it.
- Never use a main bullet by itself when its sub-bullets are what make it concrete, and never promote a sub-bullet to a standalone bullet without its parent.
- On the resume, render sub-bullets the way the base already does. If the base has none, use one `<w:t>` per line inside the same paragraph, separated by `<w:br w:type="textWrapping"/>`, each starting with the same short prefix, such as a dash.
- Sub-bullets add lines, so apply the length rules. If the group doesn't fit, trim the least relevant sub-bullet first, then the weakest bullet elsewhere in that job, and tell the user what came out.

## Position at the right level

Search preferences in `Career Detail.md` name the user's target level. A resume that reads well above it, or that oversells a newer skill, gets passed over on a quick screen. A resume that undersells does too. Position every tailored resume and cover letter at the target level.

- **Hands-on first.** In the summary and in the top bullets of each job, lead with what the user built, shipped, fixed, or ran. Keep leadership facts, but put the hands-on part of each first, unless the posting is itself a leadership role the user wants. Keep leadership out of the summary for mid-level and unleveled postings unless the posting asks for it.
- **No labels above the target level.** Don't call the user a lead, principal, architect, or senior engineer in the summary or cover letter unless that's a level they're targeting. Their past job titles stay as they are in the Experience section.
- **Be honest about depth.** Follow the depth labels in `Career Detail.md`. Present anything listed under Settings > Newer skills as current, recent work, never as a long-held skill. If a skills line lists one among long-held skills with no depth shown, move it to a separate "Current work" group (for example, "Current work: TypeScript, React") and tell the user in Other edits.
- **Make the recent work easy to see.** Keep the user's strongest recent work for this kind of role near the top. Settings > Lead with names it, when there's something in particular.

## Write for effect

The summary and bullets should show what the user's work achieved, not just what they did or which tools they used. A hiring manager should see the result first. This applies to every summary and every new, swapped-in, or reworked bullet.

- **Lead with or land on the effect.** Use "result, by doing X" ("Cut report load time in half by reworking the slowest queries") or "did X, so Y" ("Moved customizations into a child theme, so they survive theme updates"). The effect is what changed for customers, the team, or the business: time saved, cost cut, risk removed, data protected, people served, a client kept on.
- **Use the numbers on record.** Look for them in the base resumes and the Proof bank: volume handled, customers or users served, time or cost saved, uptime, team size, how long something has stayed in use. Put a number in the top two or three bullets of a job when one fits.
- **Facts only, effects included.** An effect is a claim like any other. It must come from the base resumes, `Career Detail.md` (its Q&A answers count; they're the user's own words), or the user in chat. When the "so that" part is inferred rather than stated (for example, "so clients can run their own sites" from a fact that only says "training"), flag it as stretched and ask them to confirm. Never invent a metric, round one up, or turn a qualitative result into a number.
- **No filler effects.** Avoid "drove value", "improved efficiency", "ensured success", "streamlined operations", and similar. If the only effect you can name is generic, keep the bullet factual and concrete instead.
- **Not every line needs one.** Stack sub-bullets ("React + TypeScript front end on a FastAPI / PostgreSQL back end") and skills lines can stay factual; tool names are keywords. Aim for most main bullets to state an effect, and every job's top bullets.
- **Keep it short.** Effect wording makes bullets longer. Hold each bullet to one line where possible (about 100 characters at the base layout) and cut tool lists or adjectives before cutting the effect.

## Reading postings

Read postings in the built-in browser (preview_start, then get_page_text). Plain web fetches often get a bot version of the page. Some career sites return "this job has been filled" to a fetch while the live page is open. If a page is blocked, request site access and retry.

## Before tailoring (each job)

1. Trim tracking parameters from the URL (`utm_*`, `ccuid`, `_ccid`, and similar) before opening it. Keep the trimmed URL for the record.
2. Read the posting in the browser before writing any reply text (see the naming section at the top). If the link goes to an aggregator (LinkedIn, Indeed, ZipRecruiter, Appcast, JobRight, Dice, Google job search), find the same job on the company's own careers site and use that page, since it usually has the pay and full requirements.
3. If the page says the job is filled, closed, or expired, say so and ask whether to continue before doing any work. A page that looks empty or bot-blocked is not proof it's closed; reload it in the browser first.
4. For a single posting the user sent directly, check it against their criteria (Search preferences in `Career Detail.md`: employment type, location, pay floor). If something doesn't match, say so plainly and tailor anyway. They asked for this one. Shortlist picks were already screened, so skip this check unless the live posting differs from the shortlist entry.
5. Run Tailor mode below, then add the URL to `seen.txt` if it isn't there already, and record the tailoring in the tracker (see Job Search Tracker).

## Tailor mode

For each chosen job:

1. **Read the posting** in the browser. Pull out the title, required and preferred skills, pay, perm/contract, location restrictions, and whether a cover letter is needed (see step 10 for how to decide). Rank the asks: required before preferred, and anything the application questions probe counts as top priority.
2. **Pick the base resume** whose title and focus are closest, going by the roles listed for each under Settings > Base resumes. If the shortlist entry suggests a base, start from that suggestion but confirm it against the posting.
3. **Copy it** into `Tailored/YYYY-MM-DD Company - Job Title/<User's Name> - <Job Title> - <Company>.docx`. Use `cp -n`; never overwrite or edit a base file.
4. **Rewrite the Summary for the posting.** Replace the whole Summary section every time, not just part of it. Follow the "Summary" section of `Career Detail.md` too:
   - **Shape:** the summary length in Style settings, two to three lines per paragraph. Use a single paragraph when page 1 has no room for two. The parts below can go in any order that reads well, and the sentence count isn't fixed.
   - **Opening:** start with who the user is as a builder, using an opening example from `Career Detail.md` reworded toward the posting, not with a job title or a number of years.
   - **On paper:** the posting's job title (or the closest honest version), the years of experience from Style settings if set, and the two or three stack items the posting cares most about that the user actually has. Tie the years to the work in general, never to the named stack items unless the user really has that long with each one. Name the stack items as separate experience. Pattern: "Full-stack software engineer with 10+ years building web applications and hands-on experience in TypeScript, React, and PHP." Never "10+ years of experience in React, TypeScript, ..." or any wording that puts the years on the tools.
   - **What they're looking for** (when that style setting is on): one short sentence, usually closing the first paragraph, that starts "Looking for a role..." and names the kind of team or work the user wants. Drop it first if space is tight.
     - Pick something the posting or company actually shows, and that matches what the user says they want under Search preferences > What I want in a role.
     - Keep it specific to the role, and don't list every condition they'd like.
     - If there's also a cover letter, don't repeat the same wording in its level sentence.
   - **Proof:** one or two results from the Proof bank in `Career Detail.md`, picked for the posting's top asks, stated as outcomes (see Write for effect): "led a migration that cut hosting cost by a third", not just "worked on a migration".
   - The summary must not use lead, principal, architect, or senior wording above the user's target level, even when the posting title has it; use the honest role word instead ("Full-stack software engineer", "Web developer").
   - **How they work:** one or two working traits the posting emphasizes (client-facing work, clear writing, team collaboration, mentoring), tied to what it does for the employer where a fact supports it. Mention contract or permanent only when the posting is a contract role.
   - No generic claims ("speed, craft, and outcomes," "solid, consistent results"). Same honesty rules as bullets.
   - **No superlatives about what the user likes.** Never say they are "happiest", "most at home", "at their best", or "most fulfilled" doing what the posting calls for, and never call it their favorite or the work they enjoy most, unless they've said so themselves. The superlative usually isn't true, and it reads that way. Show interest with plain forward-looking wording instead, such as "excited to" or "eager to". Example: not "Builder at heart, happiest when complex data turns into something clear and safe for the people using it," but "Builder at heart, excited to take complex data and create clear and safe interfaces for the people who access it." The same rule covers the cover letter (see step 10) and any other line that describes their preferences.
   - Use the base's summary only as a source of facts, not as a template.
   - Check time words against today's date. "This year I launched..." works only in the year it happened; after that, use the year or "Recently".
   - **Example of the shape and tone** (an invented person; never reuse its facts):

     > Software engineer who cares as much about how a feature feels to its users as how it's built. Front-end and full-stack engineer with 8+ years building web applications, with hands-on experience in React, TypeScript, and accessible, responsive UI. Looking for a role on a team where craft matters and good tools make people's days easier.
     >
     > Last year I designed and launched a booking tool that three local clinics now use every day. Before that, I rebuilt a retailer's checkout from Figma designs and cut abandoned carts by a fifth. I scope work clearly, flag risks early, and enjoy working with product and design.

5. **Rework the bullets toward the posting.** Don't settle for reordering. Go through every job, including the older roles, and aim to make the top asks visible on page 1:
   - **Remove** bullets whose skills and experience the posting doesn't touch (for example, back-end infrastructure work for a marketing web role).
   - **Swap in** material from `Career Detail.md` that fits the posting, keeping each main bullet with its sub-bullets (see the sub-bullet rules above).
   - **Fashion** new or reworked bullets that speak to the top asks, built only from facts on record: the base resumes, `Career Detail.md`, and anything the user has confirmed in chat. Example: "PHP version compatibility updates" in Career Detail plus "ongoing support" on the resume could become "Hands-on owner of live client WordPress sites: updates, patching, and PHP version upgrades" for a posting that asks for production ownership and patching.
   - Write fashioned bullets in the user's voice: short, plain, and concrete, matching the style of their existing bullets. Keep each to one line where possible, and don't repeat a phrase already used in another bullet.
   - Write every new or reworked bullet for effect (see Write for effect). When a kept bullet from the base still reads as a plain task list and the posting cares about it, rework it toward its result rather than leaving it as is.
   - If a top ask has no facts on record, don't fashion anything for it. List it as a gap and name what the user could add to `Career Detail.md` to cover it.
   - **Always change the title line to the posting's job title**, word for word and in the base's capitalization, including level words such as "Mid-level", "Senior", or "Staff" (for example, `MID-LEVEL SOFTWARE ENGINEER`). Don't shorten, generalize, or drop parts of it.
   - Also allowed: add skills the user has to the skills lines; reorder bullets within a job; fix typos.
6. **Edit precisely.** Unzip the docx in the scratch directory and edit `word/document.xml` with python (assert each text match count is 1), then re-zip by copying every part from the original and replacing only `document.xml` (and `styles.xml` if the font swap touched it). Apply the heading font swap (see Fonts above) and the header link swap (see Header link above) in the same pass; the link swap also changes `word/_rels/document.xml.rels`, so re-zip that part too. For the summary, put the first paragraph's text in the existing summary paragraph's first `<w:t>` and remove that paragraph's other runs. For a second paragraph, clone the edited summary paragraph right after it and replace the text, with a small gap between the two. If the base already has two summary paragraphs, reuse both, and remove the second when writing only one. Otherwise keep every run, font, and style as is. For a new bullet, clone an existing bullet paragraph from the same job and replace its text. New text inside an existing bullet goes as a `<w:t>` after a `<w:br w:type="textWrapping"/>`, matching the sub-bullet style.
7. **Honesty rules:**
   - Add a skill or claim only if it's on a base resume, in `Career Detail.md`, or confirmed by the user. Never add anything on the Do not claim list, even when the posting names it.
   - Never add a skill just because the posting names it. If you aren't sure, ask the user, and list it as a gap until they confirm.
   - When a fashioned bullet stretches a fact (reads more into it than the source says), say which part in chat and ask the user to confirm it.
   - Leave the user's existing bullets in their wording unless you're reworking one toward the posting, and say so when you do.
8. **Length rules:**
   - **Never more than the length limit in Style settings** (two pages by default). This is a hard limit with no exceptions.
   - Check which job or section closes page 1 in the base you copied and keep it that way. Bases change, so check every time rather than assuming.
   - **Nothing splits across the page break.** No job and no section (Education, Skills, or any other) may start on page 1 and continue on page 2. Each one sits wholly on one page, heading included.
   - If a job or section would split, the first choice is to trim or reword a bullet or two in that job or section (or elsewhere on page 1) so it fits on page 1. Move the whole job or section to page 2 only when that leaves no large empty space at the bottom of page 1 and doesn't push the resume past the limit. Never leave a heading stranded at the bottom of page 1.
   - Added lines can use the room freed by removed ones anywhere on the same page, as long as the page break still falls in the same place.
   - If skills or other important content pushes past the limit, make cuts from Settings > Approved cuts, in whatever combination the posting makes most sensible. If a cut empties a section, remove its heading too. If no cuts are listed, propose one and ask.
   - If it still doesn't fit, tighten wording or trim a skills line. Tell the user exactly what was cut and why.
9. **Verify.** Confirm the title line matches the posting's job title exactly, and that the summary matches the length and "Looking for a role..." choices in Style settings, unless something was cut for space. Convert with `soffice --headless --convert-to pdf` in the scratch directory, check `pdfinfo` for the page count, and use `pdftotext -f 1 -l 1` / `-f 2 -l 2` to confirm where the break falls, that no job or section is split across it, and that no fashioned bullet wraps awkwardly. Compare the last lines of page 1 and the first lines of page 2: they must belong to different jobs or sections. Run `pdffonts` and confirm only the heading and body fonts are used. If the header link was swapped, confirm page 1 shows the new link in the contact line, on one line, and that the rels file targets the new address. Copy the PDF next to the docx, then stage it and look at both pages before presenting.
10. **Cover letter: only when one is needed.** Settings > Cover letters decides:
   - **`when asked`** (the default): write a letter when the job posting itself requests one (for example, "include a cover letter" or "tell us why you're interested"), or when the application goes through a board listed there as always asking. Dice is on that list by default, because its apply flow asks for a letter on the page after you click Apply (sometimes marked optional). If a Dice posting sends applicants to a company's own application page instead, that page decides. An optional cover letter field on any other application form doesn't count. Otherwise skip the letter, and don't offer one unless the user asks.
   - **`always`**: write one for every job.
   - **`never`**: write one only when the user asks for it. If the posting requires one, say so.

   When writing one, save it as `<User's Name> - Cover Letter - <Company>.docx` (formatted per step 11) in the same folder, plus a plain-text copy in chat for pasting into a form. Rules:
   - Very short: the length in Style settings.
   - Plain-spoken, in the user's voice, with no corporate or literary phrasing and no filler.
   - Name one or two concrete, relevant accomplishments, drawn from the resume or `Career Detail.md`.
   - Mention an important gap honestly if it helps; never oversell.
   - **Level sentence** (only when the user's past titles sit above the posting's level): in the second or third paragraph, include one plain sentence that answers the "too senior" worry before it comes up, such as "I'm moving away from lead work toward hands-on product development, and I'm looking for a role where I can build things every day." Vary the wording to fit the posting, keep it in the user's voice, make sure it's true of what they want, and keep the letter within its length.
   - Follow the punctuation choices in Style settings. They apply to the resume too.
   - **Opening sentence:** use the opening in Style settings. Avoid a flat "I'm applying for the...", which reads as lukewarm.
   - **Second sentence:** say why this company and role in particular interest the user, so the letter shows real interest rather than a generic liking for the work. Don't open it with "I enjoy X" or pair two things they enjoy ("I enjoy X, and Y"); that reads flat and could go in any letter. Pick the angle that fits the posting best:
     - **Mission:** for a nonprofit, public-interest, education, health, accessibility, or other for-good organization, name what draws them to their mission in specific words taken from their posting or site. Example: "I'm drawn to your work making public health data easier for communities to use." A bare "I'm drawn to your mission" isn't enough; always say what the mission is.
     - **Fit:** for most commercial roles, connect a specific strength of the user's to the posting's central need. Example: "Your need for someone to own and modernize client WordPress sites lines up closely with the work I've been doing for the past several years."
     - **Product or problem:** when the company builds something the user has a real connection to (a hobby, a cause, a tool they use, a field they've worked in), say what about it interests them. Example: "I've used your trail maps for years, and I'd love to help make them easier to use offline."
     - Ground it in a concrete detail from the posting or the company's own description, so it couldn't be pasted into another company's letter unchanged.
     - Keep it to one sentence, in plain words. Avoid stock phrases like "synergy", "aligns with my values", "resonates with me", and "passionate about". Never use superlatives about their preferences ("the work I enjoy most", "my favorite", "my passion", "I'm happiest when", "where I'm most at home").
     - **Don't claim the posting's work as their favorite or best work.** Never write that the posting's specific work is "the kind of problem I do my best work on", "what I enjoy most", "exactly the work I love", or anything similar. Unless the user has done that exact work, the claim isn't true, and a hiring manager can see that from the resume. The enthusiasm comes from the opening sentence and from naming a real interest in their problem, not from claiming they have already been doing their job.
     - **New domain:** when the posting's domain (circuit boards, insurance claims, logistics, lab instruments, and so on) isn't in their record, don't imply they have worked in it. Name the part of the work they have actually done that carries over, and say plainly that the domain is new to them and they'd like to learn it. Example: "I haven't worked with circuit board data before, but turning dense technical results into pages people can act on is a big part of my current work, and I'd like to learn a new field."
     - **Working conditions they have stated** (small teams, real ownership, time to do work well, closer to the customer) can be named as what draws them to the role, since those come from the user. Word them as what they want ("A small team where everyone owns their work is the kind of place I want to be"), not as proof they're good at their specific work.
     - Claim only interests and experience on record (resume, `Career Detail.md`, or confirmed in chat). If the mission or product angle would need a claim the user hasn't made, use the fit angle instead.
     - **Check before presenting:** reread every sentence in the letter that says what the user likes, enjoys, wants, or is good at. Each must point to work, interests, or preferences on record. If a sentence would only be true had they already done the posting's job, rewrite it. The first draft should read as realistic; the user can add more enthusiasm themselves. The user reviews each letter and adjusts the wording themselves, so keep it honest and easy to edit.
   - **Describing the user's own product or project:** say what it does in plain words a non-technical reader can follow ("an online service that checks websites for accessibility and security", not "a SaaS platform"). Follow with a separate sentence on the stack, trimmed to what the posting mentions. If `Career Detail.md` has default wording for a project, start from that. Resume bullets for engineering roles may still use terms like "SaaS" as keywords.
   - **Closing:** end the last body paragraph with a forward-looking line tied to the role, such as "I'd welcome the chance to talk about how I can help <Company> with <the posting's main need>." Then use the sign-off in Style settings.
11. **Cover letter format: match the tailored resume.** Build the letter from the tailored resume docx so the two look like a set:
    - In the scratch directory, unzip the tailored resume and keep its header block unchanged: everything above the first section heading, usually the name, the title line (already set to the job title), the contact line with its links, and an empty spacer paragraph. The heading font swap is already done, so it carries over. If the header sits in a table, text box, or Word header part instead, keep that structure and leave out only the resume content.
    - Remove every paragraph after those, up to but not including `<w:sectPr>`, so margins and page size carry over.
    - Add body paragraphs (same `<w:rFonts>` and size as the resume's summary text, with `<w:spacing w:after="200" w:line="276" w:lineRule="auto"/>`), in this order. XML-escape the text.
      1. **One empty paragraph** after the spacer, so the date has some room below the header. Not two; that leaves too much space.
      2. The date (e.g., January 15, 2026).
      3. "Dear <Company> Hiring Team,"
      4. The three body paragraphs.
      5. The sign-off, with no space after.
      6. **The signature space:**
         - If `Source Files/signature.png` exists, add one paragraph holding that image inline (no space after), about 1.75 inches wide with the height scaled to keep its aspect ratio (1 inch = 914400 EMU; read the pixel size with python's PIL or `file`). To embed it: copy the PNG to `word/media/signature.png`, add an image relationship (e.g., `rIdSig1`, type `http://schemas.openxmlformats.org/officeDocument/2006/relationships/image`, target `media/signature.png`) to `word/_rels/document.xml.rels`, make sure `[Content_Types].xml` has `<Default Extension="png" ContentType="image/png"/>`, and use a standard `<w:drawing><wp:inline>` block with `a:graphic`/`pic:pic` referencing that rId (declare the `wp`, `a`, `pic`, and `r` namespaces if `document.xml` lacks them).
         - If there's no signature file, add **three empty body paragraphs** (no space after) so the user has room to place their signature image by hand.
      7. The user's name, with no space after.
    - Re-zip by copying every part from the resume docx and replacing only the parts you changed (`word/document.xml`, plus `styles.xml`, `word/_rels/document.xml.rels` (keep the resume's hyperlink relationships in it), `[Content_Types].xml`, and `word/media/signature.png` when the signature is embedded). Convert to PDF, confirm one page, the fonts with `pdffonts`, a clear gap above the date, and either the signature image or blank space between the sign-off and the name, and copy both the `.docx` and the `.pdf` into the job folder. Stage the PDF and look at it before presenting.

## Presenting results

When there are several jobs, present them in priority order, highest first (the priority score as job-prospecting defines it: fit score × 4 plus age points), so the user applies first to the jobs they have the best chance at before they expire. Re-read the tracker first so ages and statuses are current, and open with one line saying how they're ordered.

For each job, tell the user in chat:

- **The job:** `#N: Company, Title` linked to the posting, with the priority score, fit score, and posting age (for example, "priority 19: fit 4, posted 12 days ago"); then perm or contract, pay, and any location catch, such as "must live near Boston", with the rough distance from the home area.
- **Fit call:** the tracker's fit call and its main risks, in a line or two.
- **Act by:** a plain nudge based on age, such as "apply today; posted 19 days ago" or "fresh; this week is fine".
- **Base resume used**, and the saved folder and file names.
- **Summary:** the new summary text, with a note on which proof points were picked and why.
- **Removed:** each bullet or sub-bullet taken out, and why the posting doesn't need it.
- **New or reworked:** each fashioned or swapped-in bullet, the posting ask it targets, and its source, including the source of any stated effect or number. Flag anything stretched, especially inferred effects, and ask them to confirm.
- **Other edits:** one line each (title, skills lines, reordering).
- **Skills covered:** the important posting skills already on the resume.
- **Gaps:** the important skills they don't have, most important first, marked required or preferred, with what they could add to `Career Detail.md` to cover it. An either/or ask they meet with one option isn't a gap, so don't list the options they lack. Note anything that might apply if they confirm it, and ask.
- **Cover letter:** the letter text if one was written; otherwise one line saying why not.

Keep it concise. The user reviews the files themselves. End with a one-line reminder that each job's full details are in the tracker, where they can mark it **Applied** as they go.