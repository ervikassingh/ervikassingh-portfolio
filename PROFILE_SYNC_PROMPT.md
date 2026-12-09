# Profile Sync: instructions for updating my resume and every profile

How to use: start a new Claude Code session (Claude in Chrome extension connected, my career-site tabs open) and paste the prompt below. Everything after it is the playbook Claude follows. This file holds instructions and my preferences, not a log of past edits.

---

## PROMPT (copy this)

> Run my Profile Sync playbook from `PROFILE_SYNC_PROMPT.md` in the portfolio repo.
> 1. Open every site listed in the file (use my already-open tabs via Claude in Chrome) and read what each currently says.
> 2. Ask me what I want to change in my resume (new job, project, skill, title, summary, certification, anything). Do not guess content.
> 3. Update my resume, then apply the same change with the same wording to my portfolio website, GitHub, LinkedIn and every other site. Everything must match.
> 4. Follow the rules and my taste in the file. Ask before anything not covered.
> 5. When done, give me a per-site list: changed, skipped, and what I must do manually.

---

## 1. Goal

- I am applying for **AI Engineer** roles (adjust the target role here if it changes: ______).
- Every profile must tell the same story: same headline, same summary, same job titles / company names / dates, same project list, same skills order. Consistency across sites is the top priority.
- The resume is the source of truth. Update it first, then propagate. If a site disagrees with the resume, align the site to the resume (never the other way around) and tell me.

## 2. My taste (apply to all writing)

- **Headline:** role first, then 3-4 core keywords, then years of experience, then main languages/stack, separated by ` | `. Specific over buzzwordy.
- **Summary / About:** short and factual. Lead with the target role and years of experience, then focus areas, then the current job and what I build there, then recent projects, then the stack. No adjectives like "passionate" or "results-driven".
- **Bullets:** start with a strong past-tense verb, say what I built and for whom, include a number only when I have a real one. Keep to 3-5 bullets per role, most relevant (AI/agent work) first.
- **Titles and companies:** use the exact titles and full legal company names as on my resume on every site. If a site's field forces a shorter or different name, use the closest match and tell me.
- **Skills ordering:** AI first, then related things grouped together, never mixed:
  1. core language(s), then agent/LLM frameworks and protocols, then RAG / embeddings / vector stores, then local-model tooling;
  2. backend frameworks and runtime;
  3. databases;
  4. messaging / APIs;
  5. infra and cloud;
  6. version control / tooling;
  7. domain-specific (e.g. Web3).
  Most relevant to the target role goes first within each group. Add new skills next to their group, not at the end.
- **Projects:** feature the ones that best support the target role; drop or hide ones that don't (tell me which you removed). Descriptions come from the repo README / my wording, plus a link to the repo.
- **Tone on the portfolio and GitHub:** plain, direct, lowercase-tech-style cards are fine; keep the existing visual style.
- Never claim something I haven't done. Never invent skill levels, years per skill, client names, employers, metrics, or dates.

## 3. Order of work

1. **Read** every site first (screenshots or page text). List mismatches with the resume.
2. **Ask me** what changes. Confirm the exact wording of anything non-trivial before publishing.
3. **Resume:** update the source, regenerate the PDF, name it `Vikas-Singh_AI-Engineer.pdf`, ask me for the new shareable link if the portfolio links to it.
4. **Portfolio**, then **GitHub**, then **LinkedIn**, then the **job sites** (list below), one at a time, verifying each save by re-reading the page.
5. **Final report** per site.

## 4. Where things live

### Portfolio website
- Live: https://ervikassingh.com. Repo: `ervikassingh/ervikassingh-portfolio` (Next.js 15 + contentlayer), local path `/Users/ervikassingh/Desktop/Workspace/ervikassingh-portfolio`.
- Work on branch `dev`, commit with conventional messages (`feat:`, `refactor:`, `docs:`), run `npx tsc --noEmit` first, push `dev`. **Merge `dev` into `main` only when I say so.** The `gh` CLI is not installed; use git.
- Files to check on every update:
  - `content/experience/index.ts` (titles, company names, bullets)
  - `content/projects/*.mdx` (project pages; add/remove)
  - `content/tools/index.ts` (tools list, grouped in my skills order)
  - `content/languages/index.ts`
  - `content/certifications/`
  - `content/socials/index.ts`
  - `app/page.tsx` (hero text, `featuredSlugs`, resume link)
  - `app/layout.tsx` (page title and meta description)
  - `app/projects/page.tsx`, `app/skills/page.tsx` (intro text)
- Tool icons: simpleicons CDN or iconify; check new icons actually load.

### GitHub
- Profile: https://github.com/ervikassingh. Profile README repo: `ervikassingh/ervikassingh` (default branch `main`), local clone is the sibling folder `../ervikassingh`.
- The README is built from SVG cards in `assets/`. **Edit `scripts/gen_cards.py` (the source of truth), run `python3 scripts/gen_cards.py`, then update `README.md` links/alt text.** Do not hand-edit SVGs only, or the next generator run will undo it.
- Keep in sync: identity card, focus tags, stack cards, career timeline cards, selected-work cards, certifications.
- `git pull --rebase origin main` before pushing; push the profile repo directly.
- Also check: GitHub bio, pinned repos, repo descriptions of the featured projects.
- The weekly workflow `update-stats.yml` only refreshes `assets/stats.svg`; leave it.

### LinkedIn, https://www.linkedin.com/in/ervikassingh/
- Sections to update: headline, About, Experience (title, company, description/highlights), Skills (add + reorder), Projects, Featured, Certifications, Education if changed, Open-to-work.
- Gotchas: Highlights/About are contenteditable boxes, so `form_input` fails; use click + type. Skills "Reorder" supports drag only (drops land 1-3 rows off; verify with screenshots). Add-project form (`/in/ervikassingh/edit/forms/project/new/`) works with `form_input`; undated projects list at the bottom. Saving an unchanged form can trigger a "verify work email" prompt: skip it.

### Job sites (open these tabs)
| Site | Link | What to update | How / gotchas |
|---|---|---|---|
| Naukri | https://www.naukri.com/mnjuser/profile | Resume file, resume headline, profile summary, key skills, employment (titles, company names, descriptions, skills used), IT skills, projects | Key skills reorder = remove chips and re-add via the suggestion list in the order I want (no drag). Company field accepts free text: type the full name and ignore the suggestion. Skill chips only accept names from Naukri's vocabulary, so never remove a skill you can't re-add. IT-skill versions and Projects need data (version, client) I haven't given: ask, don't invent. Never touch salary, offered salary, notice period or last working day. |
| Indeed | https://profile.indeed.com/ | Resume, headline, preferences | Resume replacement opens a native file picker Claude can't operate: give me the PDF path and I upload it. |
| Glassdoor | https://www.glassdoor.co.in/member/profile | Headline/title, experience, skills, resume | Re-read and align to resume each time. |
| Wellfound | https://wellfound.com/profile/edit | Primary role and roles open to, bio, work history, skills, achievements | Skills are plain tags with no ordering; add new ones, keep the list sensible. |
| Work at a Startup (YC) | https://www.workatastartup.com/application/skills | About, roles/experience, skills | Skills carry Beginner/Intermediate/Advanced ratings: don't invent or change ratings; ask me for any new skill's level. No reordering. |
| Instahyre | https://www.instahyre.com/candidate/profile/ | Headline, experience, skills, resume | Skills list is alphabetical (site-controlled). |
| Greenhouse | https://my.greenhouse.io/profile | Profile details, resume upload | Upload via the file input from a scratchpad path (`file_upload`). Dialogs can close unsaved: reopen, fill using refs, save, verify. Uploading can change Quick Apply fields: check them after. |
| SVS Recruiting | https://svsrecruiting.com/me | Tagline, About, work experience, skills | Re-uploading the CV restarts onboarding and can overwrite edits: don't do it, ask me. Skills list is read-only on the profile page. |
| GoHunt | https://gohunt.careers/profile/details | Name/contact, career stage, work history (title, company, dates, what you did, skills/tools comma-separated), years of experience | Edits rebuild the resume there; verify each role's text. |
| Jobot | https://jobot.com/settings/professional | Background and goals, work experience, skills | Dropdowns need real clicks (not `form_input`). Date inputs are month + year: click the month part, type the month number, Tab, type the year. Unchecking "I currently work here" reveals an end date. Skills tab asks for star ratings/years: never invent, ask me. Never touch compensation. |

If I have other career tabs open that aren't listed, include them and add them to this table afterwards.

## 5. Rules

- **Pre-approved by this prompt:** editing profile text, titles, skills, projects on the sites above; uploading my resume PDF where a file input is available; committing to `dev`; pushing `dev`; committing/pushing the GitHub profile repo.
- **Always ask first:** merging `dev` into `main`, anything that sends a message or application, anything with money or salary, deleting content I didn't ask to remove, changing account/privacy settings.
- Do not click cookie/consent banners. Never enter passwords or one-time codes (ask me to).
- Keep notice period and availability fields as they are unless I say otherwise.
- If a form needs data I haven't given (ratings, versions, clients, salaries), skip it and list it under "manual".
- Verify every save by reloading or re-reading the page; a click is not proof.
- If an edit is destructive (removing and re-adding tags, replacing text), check first that the item can be put back, and tell me if something can't be restored.
- Browser tips: load the Chrome tools in one ToolSearch call; use `browser_batch` for multi-step actions; `form_input` works on inputs/textareas/selects but not contenteditable; refs go stale after dialogs close, re-`find`; scroll amounts max 10; screenshots at scale 0.5-0.6; reuse my open tabs, don't open duplicates.
- Keep this file current: when a site changes its form, a new site is added, or I change my preferences, update the relevant section.

## 6. Final report format

For each site (portfolio, GitHub, LinkedIn, each job site): **Changed**, **Skipped (and why)**, **Manual (what I must do)**. End with anything on any site that still disagrees with the resume.
