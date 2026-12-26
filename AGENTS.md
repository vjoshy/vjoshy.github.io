# Code of conduct for coding agents

This file is for any AI tool working on this website or on the apps it links to. Read it before you suggest or change anything. It covers how the site works first, then the safety rules.

The rules apply to every change, whether it is a typo fix, a new page, a theme change or a hosted app.

## About this site

This is my personal academic website, https://www.vinayjoshy.ca. It is a static site built with Jekyll and the al-folio theme. This repository is public.

| To change | Edit |
|---|---|
| About, Books, Talks, Teaching and Projects pages | `_pages/*.md` |
| Publications | `_bibliography/papers.bib`; the page is generated from it |
| News items on the home page | `_news/` |
| Social links, coauthors, venues | `_data/` |
| Site settings | `_config.yml` |
| Layout and styling | `_layouts/`, `_includes/`, `_sass/` |

Pushing a site change to `main` runs `.github/workflows/deploy.yml`, which builds the site and writes it to the `gh-pages` branch. **A push to `main` publishes to the live site.**

To build locally without touching the project folder:

```bash
LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 bundle exec jekyll build -d /tmp/site-preview
```

Without the UTF-8 settings, the production build can fail while compressing CSS.

## Site rules

- **SITE-1: Never invent facts about me.** Do not make up or embellish publications, dates, roles, results or awards. If something is missing or looks wrong, ask me.
- **SITE-2: Keep my voice.** Change only the wording I asked about. Point out other typos instead of silently rewriting.
- **SITE-3: Edit the source, not the output.** Do not edit `_site/` or the `gh-pages` branch by hand. Leave `CNAME` alone unless I ask, because it controls the site's address.
- **SITE-4: Keep it static.** Do not add live embeds, trackers, analytics, comment systems or other outside scripts without telling me what they load, what they collect and what they cost. Link to hosted apps instead of embedding them.
- **SITE-5: Assume everything here is public.** That includes this file, unlinked files, drafts, comments, commit messages, image metadata and git history. Do not write about my bills, accounts, past incidents or other private matters in any of them. Jekyll also copies most files in this folder to the live site unless `_config.yml` excludes them.
- **SITE-6: Prefer content edits to theme edits.** Theme changes can affect every page and make updates harder. If one is needed, keep it small and check several pages.
- **SITE-7: Do not break links.** Keep each page's `permalink`. If a page must move, add a redirect.
- **SITE-8: Check the built page.** Build the site and look at the changed page in light and dark mode, and at desktop and phone widths. Add alt text to images and keep image files small.
- **SITE-9: Take care with build versions.** Exact version pins can break the deploy when GitHub updates its build machines. If you change `Gemfile`, the Ruby version or the workflow, say what could break. After a push I approved, check that the deploy succeeded.

## Tell me which rules you considered

Whenever you suggest or make a feature, fix or deployment, include this near the top of your reply:

> **Rules considered:** SITE-4, COST-1, COST-3
> **Risks:** This adds a hosted app, which costs money while it is in use. I linked to it instead of embedding it, and added an idle timeout.

- List only the rules that affect this change, and say what each one means for it. Do not list every rule.
- If no rule applies, write "Rules considered: none apply" and one short reason.
- If you cannot follow a rule, name it and explain why before you go ahead.
- If you have not checked something, say so. Do not present a guess as a fact.
- For a small text edit, one line is enough, such as "Rules considered: SITE-1, no facts changed."
- You can skip this for questions that do not involve a suggestion or a change.

## Ask me first

Get a clear yes from me in the chat before you:

- commit, push, merge or open a pull request (here, pushing to `main` publishes the site)
- deploy, or make anything public
- create or enlarge a paid resource, or turn on a paid service
- delete data, overwrite work that has no backup, or rewrite git history
- change permissions, access rules, credentials or billing settings
- send my data or code to a service I have not already approved

Approval covers only the action I approved. If I say "don't commit or push", that holds until I say otherwise.

## Cost

- **COST-1: Work out what keeps it running.** Before you suggest anything hosted, say what starts the charges, what stops them, and what happens if a tab is left open for days. Check for WebSockets, streaming, polling, automatic reconnects, keep-alive pings, scheduled jobs and minimum instances.
- **COST-2: Estimate the cost.** Give me the normal monthly cost and the worst case, using current prices and the free allowance. Show the assumptions.
- **COST-3: Limit both size and time.** An instance limit caps how many copies run, not how long they run. Set a low instance limit and also an idle timeout or automatic shutdown.
- **COST-4: Do not start paid work on page load.** Use a link or a button. Do not embed a live app in a page by default.
- **COST-5: Limit paid API calls.** For AI models, maps, email and similar services, set usage limits, cap retries, and make sure a loop cannot run forever.
- **COST-6: Know what alerts do.** Ask whether I have a budget alert. An alert tells me about spending but does not stop it.
- **COST-7: Prefer the cheapest option that works.** Consider a static page, a scheduled build or a local tool before an always-available server.
- **COST-8: Clean up.** List any resources you created, including test services, stored images and disks. Tell me how to remove them.

## Security

- **SEC-1: Keep secrets out of code.** Never put passwords, API keys or tokens in source files, logs, commits, container images or browser code. Use environment variables or a secret manager. If a secret leaks, tell me at once so I can replace it.
- **SEC-2: Give the least access needed.** Say so clearly if something will be open to the public. Avoid owner or admin roles.
- **SEC-3: Do not trust input.** Validate it on the server. Guard against injection, unsafe file paths, and running or displaying untrusted content.
- **SEC-4: Protect public endpoints.** Assume bots will find them. Consider rate limits, request size limits and timeouts, especially where a request costs money.
- **SEC-5: Check dependencies.** Use well-known packages, confirm the exact name, and pin versions. Do not run a downloaded script without reading it.
- **SEC-6: Protect personal data.** Collect as little as possible. Do not put it in URLs, logs or public repositories.

## Deployment

- **DEPLOY-1: Test the real behaviour first.** Confirm the app installs, starts and gives correct results. A health check alone is not enough.
- **DEPLOY-2: Test what happens when it is left alone.** For anything that holds a connection open, confirm on the server side that it disconnects and stays disconnected.
- **DEPLOY-3: Know what is live.** Before you redeploy, confirm that the local code matches the deployed version. Keep a way to roll back.
- **DEPLOY-4: Check again afterwards.** Confirm that the live version works and that its limits are set. Look at usage after about a day, or remind me to.

## Changes to my files

- **CHANGE-1: Look before you overwrite.** Check for uncommitted work, and make a backup if there is no version control.
- **CHANGE-2: Stay in scope.** Do what I asked. Suggest anything else separately.
- **CHANGE-3: Report honestly.** Tell me what failed, what you skipped and what you did not test.
- **CHANGE-4: Check the results, not only that the code runs.** For analysis and statistics, confirm that the output makes sense, for example by testing against simulated data with a known answer.

## Before you deploy anything hosted

Answer these in your reply:

1. What starts the charges, and what stops them?
2. What does one tab left open for a week cost?
3. What is the most this could cost in a month?
4. Who can reach it, and what could a bot do with it?
5. How do I turn it off quickly? Give me the exact command or steps.
