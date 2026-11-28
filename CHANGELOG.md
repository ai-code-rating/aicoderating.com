# Changelog

## 2026-11-27: DomainMOD Rating Update

- DomainMOD's Rated Projects card now shows its new rating, `B2b`. Its description and the FAQ now say it's written mostly by hand, and the description now mentions hosting.

## 2026-11-11: A Page for Every Rating

- Every valid rating now has its own page explaining each position, such as [/A2b/](https://aicoderating.com/A2b/). The rating form links to the page for the rating you pick, and mis-cased addresses such as `/a2b/` redirect to the right one. `/ACR/` redirects to the home page. Ratings on the examples page and the validator's result link to their pages too, and `/llms.txt` mentions them. New `ACR.md` files from the rating form link the rating to its page, and so does this site's own `ACR.md`.
- Every page links the maintainer's Mastodon profile with `rel="me"`, so the profile can show the site as verified.

## 2026-11-11: Rated Projects Ratings

- The Rated Projects cards for HomelabAPI and Email Health Check now show the ratings in their `ACR.md` files, `B1b` and `B4b`.

## 2026-11-07: Review Trailer

- `ACR.md` now mentions the `Reviewed-By: Claude Code` commit trailer, used when Claude Code reviewed a change without writing code in it, including its own documentation edits. The rating is unchanged.

## 2026-11-06: DomainMOD Rating Update

- DomainMOD's Rated Projects card now shows its new rating, `B1b`. Its description and the FAQ no longer say it's written entirely by hand.

## 2026-11-02: Eleventy 3.1.7, js-yaml 5.5.0, and the minimatch Fix

- `package.json` and `package-lock.json` move Eleventy from 3.1.6 to 3.1.7 and js-yaml from 5.4.3 to 5.5.0. These are the two updates in Dependabot's monthly pull request. Eleventy 3.1.7 drops several packages it no longer needs, so the lockfile shrinks.
- `package-lock.json` also moves `@11ty/recursive-copy`, which Eleventy uses to copy files into the built site, from 4.0.4 to 4.0.6. Version 4.0.6 no longer depends on the minimatch package. It carries its own copy of minimatch 3.1.5's matching code instead, to keep the same matching behaviour. So the minimatch package, and the advisory npm and Dependabot reported against it (GHSA-g3hv-75wg-m249, moderate), are gone from the lockfile, and `npm audit` now finds no vulnerabilities. That copied code only matches the site's own file patterns at build time, never anything a visitor sends. 4.0.6 is within the range Eleventy 3.1.7 allows.
- The built pages are the same as before, apart from the generator tag, which names the new Eleventy version. The validator test script gives the same results as before, and every file under `src/assets/` is copied into the site unchanged.
- js-yaml 5.5.0 is stricter in one case: an unquoted front matter key or value that starts with `,`, `]`, or `}` (such as `rating: ]B4b`) used to load as text and is now a YAML error on the validator page.
- The GitHub Action's bundled js-yaml was re-synced to 5.5.0 with `scripts/sync-action.mjs`. The Action's tests pass.

## 2026-11-02: markdown-it Security Update

- `package-lock.json` moves markdown-it, which Eleventy uses to render Markdown, from 14.3.2 to 14.3.3. This fixes two advisories: GHSA-gfr2-rv44-r23c (high) and GHSA-vfgh-jcmw-g37q (low). The update stays within the version range Eleventy 3.1.6 allows, so `package.json` is unchanged. The site still builds, and the validator test script gives the expected results. One moderate advisory is left: minimatch (GHSA-g3hv-75wg-m249), which comes in through Eleventy itself and needs an Eleventy release to fix.

## 2026-10-25: Rating Steps in the Home Page Intro

- The home page's intro (`src/content/index.njk`) now sets out the whole process just under the headline, with "form" linked to `#rate`: "To rate a project, generate your `ACR.md` file using the form below and save it in the root of your repo." The README badge isn't mentioned as a step, since the spec makes it optional. It replaces a sentence that covered only the file: "Put the rating in an `ACR.md` file at the root of your repo." Until now, a visitor only found out what came after the form's questions once they reached its output, far down the page. The sentence after it now reads "Readers decide what a rating means, and it doesn't judge whether using AI is good or bad." It said "what it means for them", but "it" would have pointed at the repo, and "for them" was dropped to keep the intro short.
- The rating form's intro drops its last sentence: "No sign-up: the form runs in your browser."
- The page's `date_updated` is now 2026-10-25, so the sitemap shows the change.

## 2026-10-17: Live Site Link and Licence Contact

- `README.md` links to the live site, https://aicoderating.com, just under the title. It described the site and spec but never linked to it.
- The copyright lines in `LICENSE` and `LICENSE-SPEC` now include a contact address: `Copyright (c) 2026 Greg Chetcuti <greg@chetcuti.com>`.

## 2026-10-15: HomelabAPI Repo Link Updated

- HomelabAPI's repository moved from `homelabapi/homelabapi` to `gregdotca/homelabapi` on GitHub. Its Rated Projects card (`src/_data/ratings.json`) now links its name to https://github.com/gregdotca/homelabapi and its rating to that repo's `ACR.md`. The old URLs still redirect, and the rating is unchanged (`B0a`).

## 2026-10-13: Stylesheet Moved Out of the Page

- The site's CSS is now a file, `/assets/css/site.css`, instead of a `<style>` block inlined into every page, so the Content Security Policy's `style-src` no longer needs `'unsafe-inline'`. A security scan flagged `'unsafe-inline'` as a low-risk finding: it lets injected inline styles run, which can be used to restyle or hide parts of a page. Scripts were already locked down.
  - New `src/content/css.njk` joins `fonts.css` and `site.css` into the file, and `base.njk` links to it in place of the `<style>` block.
  - A new `cssVersion` shortcode (`eleventy.config.cjs`) hashes the two CSS files, and the link adds the hash (`site.css?v=...`), so browsers fetch the new file as soon as the CSS changes. It's a shortcode rather than a `_data` file because Eleventy keeps data between rebuilds under `npm run serve`, so a data file's hash stayed the same after a CSS edit.
  - `.htaccess` (`src/content/htaccess.njk`) caches `.css` for a year, like the fonts, since the URL changes whenever the file does.
- The home page's six `style="display:grid;gap:..."` attributes (`src/content/index.njk`) are now the classes `.stack` and `.stack-lg` in `site.css`, since a strict CSP blocks style attributes too. The spacing is unchanged.
- `src/assets/img/favicon.svg` keeps its `<style>` block for its dark-mode colours. Browsers don't apply the page's CSP to an SVG loaded as an image (checked in Firefox and a Chromium browser), so the favicon is unaffected. Opened directly, though, the SVG is treated as a page, the CSP blocks the `<style>`, and the bars turned black, so each bar now also has a `fill` attribute with its light-mode colour.
- Checked by building the site and loading every page in a headless browser under a CSP with no `'unsafe-inline'`: no style was blocked and the pages look the same.
- `CLAUDE.md` describes the stylesheet file and its version hash, the one-year cache for `.css`, and the rule to never inline CSS (no `<style>` blocks or `style` attributes).

## 2026-10-12: Source Maps Served as JSON

- `.htaccess` (`src/content/htaccess.njk`) serves `.map` files as `application/json`. Apache didn't know the extension, so js-yaml's source map (`/assets/js/vendor/js-yaml.umd.min.js.map`) was served as `text/javascript`. Devtools loaded it anyway, so nothing was broken; this just labels it correctly.
- `CLAUDE.md` says `.htaccess` serves `.map` source maps as `application/json`.

## 2026-10-12: js-yaml 5

- js-yaml goes from 4.3.2 to 5.4.3 (`package.json`, `package-lock.json`), from Dependabot's pull request, built and tested locally instead of merged on GitHub. Version 5 moved its files and dropped its default export, so three paths changed with it:
  - `eleventy.config.cjs` copies the browser build from `dist/browser/js-yaml.umd.min.js` (the old `dist/js-yaml.min.js` is gone). It's still published as `/assets/js/vendor/js-yaml.min.js` and still sets `window.jsyaml`, so the validator page doesn't change.
  - `eleventy.config.cjs` also publishes the browser build's source map as `/assets/js/vendor/js-yaml.umd.min.js.map`, the name the script's `sourceMappingURL` comment asks for. Without it, opening devtools on the validator page gave a 404 for the map. Browsers only load it when devtools are open, so visitors don't download it.
  - `src/_data/own_rating.js` imports js-yaml with `import * as yaml`, since there's no default export any more. Without this, the build fails.
  - `scripts/sync-action.mjs` copies the CommonJS build from `dist/js-yaml.cjs.js` (the old `dist/js-yaml.js` is gone) into the GitHub Action.
- `scripts/test-validator.cjs` gives the same results as on 4.3.2, apart from one message: unclosed YAML brackets are now reported on the line with the bracket instead of the line after it. `CORE_SCHEMA` still keeps `updated` as written, so the date checks are unchanged. A side-by-side test of 15 unusual front matters (duplicate keys, `yes`, octal and float numbers, aliases, merge keys, `~`, `.nan`, tabs, a BOM, several documents, and very long values) gave the same results on both versions except one: a complex key such as `? [a]`, which 4.3.2 quietly turned into the string `a`, is now reported as invalid YAML. The Action's tests also pass after syncing js-yaml 5.4.3 into a copy of the Action. The Action itself still has 4.3.2 until it's re-synced with `scripts/sync-action.mjs` and released.
- `CLAUDE.md` says js-yaml's browser build now comes from `dist/browser/js-yaml.umd.min.js`, and that ESM code imports js-yaml 5 with `import * as yaml`, since it has no default export.

## 2026-10-12: llms.txt for AI Agents

- New `/llms.txt` (`src/content/llms.njk`, following llmstxt.org), a plain-text summary for AI agents that are asked to add an `ACR.md` file. It tells them to ask the person for Maintainer Expertise and Oversight instead of deciding them, to suggest an AI Share only from evidence the person confirms, that AI review never raises Oversight, and to check the file with the validator or the GitHub Action. It also gives the three positions (with the team rule for position 1, a pointer to the spec for setups such as two required approvals, and the rule that Oversight can be no better than `d` if AI tools can merge without a person approving), the combinations to question, the file format with an example (labelled as one, so agents replace its rating, names, date, and text), the badge, and links to the spec, rating form, validator, examples, FAQ, and Action. The levels and settings come from `levels.json` and `meta.js`, so it stays in step with the site.
- `.htaccess` serves `llms.txt` as UTF-8 text, like `ACR.md`, so its "·" and "–" show correctly, and sends `Cache-Control: no-cache` for `.txt` files (`llms.txt` and `robots.txt`), like pages, so agents don't keep old guidance.
- `CLAUDE.md` lists `llms.njk` with the pages, and notes that `.htaccess` serves `/llms.txt` as UTF-8 text and sends `no-cache` for `.txt` files.

## 2026-10-12: Dependabot for npm

- Added `.github/dependabot.yml` so Dependabot checks the npm packages in `package.json` (Eleventy and js-yaml) once a month. Minor and patch updates come together in one pull request, and each major update comes as its own, since a major can break the build (Eleventy 3.0.0 renders `_data/*.js` empty on Node 26). New releases wait 7 days before they're proposed. Security fixes come as their own pull requests and don't wait. Each update is built and checked locally before it's committed, not merged on GitHub.
- `CLAUDE.md` says a js-yaml update also needs a re-sync to the GitHub Action and a release there, since the Action ships its own copy of js-yaml that Dependabot can't see.

## 2026-10-12: This Site Is Now Rated B4b

- This site's own rating changes from `B4c` to `B4b`: Oversight goes from Spot-Checked to Reviewed, since every change the AI makes is read before it's committed. `ACR.md` has the new rating, `updated` 2026-10-12, and a "How AI Was Used" section that says so (it also no longer says who came up with AI Code Rating). The footer badge, the home page's Rated Projects card, and the FAQ's "Who Runs AI Code Rating?" answer read the rating from `ACR.md`, so they follow it.
- `CLAUDE.md` says the site is rated `B4b` in its Commits section and its note on this project's own rating.
- The home page ("Rate Accurately, Even When the Result Looks Worse") and the FAQ (`date_updated` 2026-10-12) used `B4b` as their example of an inflated rating, next to an honest `D4c`. Now that `B4b` is this site's own rating, the example is `A4b`.

## 2026-10-09: List Punctuation and a Scope Question

- Punctuation in lists: a comma before the final "and" or "or" ("read, debug, and change"). Wording only, with no change in meaning, ratings, or checks.
  - `levels.json`: Maintainer `C`, AI Share `1`, and Oversight `a` (both `desc` and `short`), and the unused `A3a` example. This updates the home page tables, the Spec 0.1 tables, the rating form, and the generated `/assets/js/levels.js`.
  - Spec 0.1 (still a draft, edited in place), FAQ (including two headings), Examples, and Related Work, each with `date_updated` 2026-10-09. The home page, `ACR.md` (`updated` 2026-10-09), `ratings.json`, the 0.1 summary in `spec_versions.json`, `README.md`, `CONTRIBUTING.md`, the site problem issue form, and a comment in `acr-check.js`.
  - The Action's `lib/` is re-synced; its tests and `scripts/test-validator.cjs` give the same results as before.
- Spec 0.1's open question about rating parts of a repository separately now names a `scope` field in the front matter as one way to do it. Whether to add it is still undecided.

## 2026-10-08: Maintainer Expertise Starts From the Solo Case

Readers took position 1 to mean the developer's experience, since most projects with an `ACR.md` are solo projects where the developer and the maintainer are the same person. The explanations now start with the person responsible for the code ("in a solo project, that's you") and then give the team rule. The name stays the same, and so does the meaning in every case the old rules clearly covered (the last bullet below settles the cases they left open): position 1 still rates the author in a solo project and an approver on a team, because that's the last person who could spot a problem. Which approver is set by a single test, described in the last bullet.

- Home page: position 1's text in Reading a Rating starts with the solo case. The rating form's first question is now "How experienced is the person responsible for the code?", with a hint covering solo projects and teams (new `.q-hint` style), linked to the question with `aria-describedby` so screen readers announce it. The rule "Rate the People Who Merge" is now "Rate the People Responsible for the Code".
- Spec 0.1 (still a draft, edited in place, `date_updated` 2026-10-08): Position 1 opens with the person responsible for the code and the solo case, then the approver rule.
- FAQ (`date_updated` 2026-10-08): "What Is AI Code Rating?", the "not a rating of every contributor" point and the self-assessment questions in "Why Rate the Maintainers at All?", and "Our Maintainers Have Different Levels of Experience" use the same framing. The team summary points to the rule for approvers with different levels, so it can't be read as "rate every approver".
- The rule for changes that need more than one approval first changed "approval" to "approver", since a person has experience and an approval doesn't, then became part of the single team test in the next bullet. The Examples page's `date_updated` is 2026-10-08.
- Position 1's team rules are now one test. Spec 0.1: think of every combination of approvals that could get a change merged, take the most experienced person in each, and use the least experienced of those people, counting different people only (the author only if authors can approve their own changes) and going by the rules people actually follow: anyone who can merge counts, even if they rarely do, and a required approval that people skip in practice doesn't. The old wording ("the most experienced approval/approver each change is guaranteed to get") read oddly, and a Codex review found setups it didn't answer: any two approvals from a mixed group, code owners that differ by directory, admins who can bypass review, and rules that differ between parts of the project. The new test agrees with the old rules in the cases they clearly covered (one approval is enough: the least experienced approver; a senior must approve: the least experienced senior), and Spec 0.1, the FAQ, the home page (card and form hint) and the Examples page spell out the cases. Because it settles cases the old wording left open, it's a clarification of the draft, not just rewording.
- The test in plain words, which the home page card and form hint, the FAQ and the Examples page now use, and which Spec 0.1 states before its precise version: "the least experienced person who can approve a change without someone more experienced also approving it". It gives the same answer as the combination test, and is much shorter than the step-by-step wording those pages used before. The home card's self-assessment question is back to "could they have written this without AI", since "they" now clearly means that person.

## 2026-10-07: FAQ, Related Work and Spec Updates

- FAQ "Who Runs AI Code Rating?" now says Greg was building software for decades before AI coding tools, mentions DomainMOD (maintained by hand since 2010), and says up front that this site is rated `B4c`, with Claude Code writing nearly all of its code and drafting most of its text. The rating is read from `ACR.md`, so it stays in step.
- New FAQ "Does the Rating Say Anything About Copyright or Licensing?": no, it describes how the code was made and isn't legal advice.
- FAQ "Why Should I Publish a Rating?" now answers the worry that a high AI Share is a reason to stay quiet.
- DomainMOD is described without naming its language, in the FAQ and in Rated Projects.
- Related Work names Zig (bans AI contributions) and Ghostty (requires disclosure) as examples of AI contribution policies, with links.
- The rating form's intro says there's no sign-up and the form runs in the browser.
- The validator's "Checking..." message uses three dots instead of the single ellipsis character.
- The repo's history now starts from a single Initial Commit with `Co-Authored-By: Claude Code` and `Reviewed-By: Codex` trailers, so the history shows what `ACR.md` says. Every commit from now on carries the co-author trailer, and the review trailer when Codex reviewed it.
- `ACR.md` now says Codex reviews the code for bugs, and how commits are marked. Its "How AI Was Used" section is in the present tense, describing how the project works now, and so are the FAQ's "Who Runs AI Code Rating?" and this site's Rated Projects card. Its `updated` date is 2026-10-07.
- `CLAUDE.md` notes the commit trailers and the three-dots rule for ellipses.
- Spec 0.1 has one rating for the whole repository. Rating parts of a repository separately, such as AI-written docs or one package in a monorepo, is listed under Open Questions. The home page, FAQ, Examples and Related Work say to describe parts that were built differently in the text of `ACR.md`, and one of the home page's rules is now "Rate the Whole Project".
- The validator lists `rating`, `spec` and `updated` as the spec's fields; anything else gets a note that tools will ignore it.
- `package.json` links to the repository.
- The site, the Action and the organization profile each start from a single Initial Commit, and the Action from a fresh v1.0.0 release.

## 2026-10-06: Code Review Fixes

- The validator and the Action now accept only a real calendar date for `updated`, written as YYYY-MM-DD. Impossible dates such as `2026-02-31` used to roll over into March and pass; they now get their own error ("isn't a real date"). Timestamps are errors too, as the spec asks for a plain date. YAML is now read without its timestamp type, so dates are checked exactly as written.
- A date one day ahead no longer warns as "in the future", since the maintainer's local date can be ahead of UTC. The validator page and the rating form now use the visitor's local date instead of UTC's.
- Every page has a `<main>` landmark and a "Skip to content" link that appears on keyboard focus.
- Home page copy now agrees with the spec: position 1 explains the rule for changes that need more than one approval, and position 2 says single-line autocomplete doesn't count either.
- A rating with spaces around it, such as `" A2b"`, is now an error instead of being trimmed and passed, since the spec says the field holds just the three characters.
- The body check ignores HTML comments, and warns when the body has only headings or when a "How AI Was Used" section is empty. Before, a file from the rating form with the usage box left blank (which leaves a placeholder comment there) passed without a warning.
- `scripts/test-validator.cjs` has eight new samples (dates, spaces, heading-only body, placeholder, comment-only body). The Action got its own fixes and tests (see its changelog), synced with `scripts/sync-action.mjs`.

## 2026-10-06: Add My Project Issue Form

- New "Add my project" issue form for getting listed in Rated Projects. It asks for the project's name, repository, `ACR.md` link, rating and a one-sentence description, and has the maintainer confirm the file passes the validator.
- The "Your Project" card on the home page now links straight to the form, and the FAQ, `CONTRIBUTING.md` and the GitHub organization profile (a fifth Rate Your Project step) mention it.
- Published: the `rated project` label now exists on GitHub so the form's issues arrive labelled, and the site is deployed with the form links live.

## 2026-10-06: Rated Projects Order

- Email Health Check now comes before HomelabAPI in Rated Projects.

## 2026-10-06: Rated Projects Replace Made-Up Examples

- Removed the home page's "What Ratings Look Like" section of made-up projects. Real rated projects do the same job better, and `/examples/` already covers the full range of ratings with the reasoning behind each one.
- Rated Projects moved up into that place, between Reading a Rating and Get Your Rating, so visitors see real ratings right after learning to read one, and the rating form still leads straight into the `ACR.md` section. Its intro now links to `/examples/`.
- The `examples` entries in `levels.json` are no longer shown but are kept, so the Action's synced data doesn't change.
- `/examples/` has more space between examples (3.4em above each example heading instead of 2.2em).

## 2026-10-06: Rated Projects

- The home page has a new Rated Projects section, above the roadmap, listing projects that publish a rating. It starts with this site (`B4c`), DomainMOD (`B0a`), HomelabAPI (`B0a`) and Email Health Check (`B4c`). Each card shows the rating, linked to the project's `ACR.md` on GitHub, and the project's name, linked to its repo. A last "Your Project" card, with a dashed top border and `???` in place of a rating, links to the rating form and the issue form picker.
- The list comes from `src/_data/ratings.json`. This site's own entry reads its rating from `ACR.md`, so it never goes out of step with the footer badge.

## 2026-10-06: Centred Header Menu

- The header menu's cells are now centred, with their small field names (Scale, Rating, File and so on) in the monospace font, to match the strip above. Chosen from ten trial layouts.
- The brand cell has 50% more space on each side of the logo and title.

## 2026-10-06: Badge Formats and No Badge Service

- The rating form's README badge now comes in three formats: Markdown, HTML and reStructuredText, for projects whose README isn't Markdown. Each one links the badge to `ACR.md`, and the form remembers the format you picked.
- Dropped the planned badge service. Badges stay on shields.io, so nothing about a project's badge depends on this site. Instead, the GitHub Action warns when a README's badge shows a different rating from `ACR.md`. The FAQ mentions the new check.
- The home page roadmap now describes Tooling as the Action and the badge formats, and marks stage 3, Adoption, as the current stage.

## 2026-10-06: GitHub Action

- New GitHub Action ([ai-code-rating/action](https://github.com/ai-code-rating/action)) that checks `ACR.md` on every push and pull request. Errors fail the check, and warnings (such as a rating last checked over a year ago) show as notes on the file, with an option to fail on them too.
- The validator's checks moved into a shared file, `acr-check.js`, used by both the validator page and the Action, so they always agree. `scripts/sync-action.mjs` copies it, the levels and js-yaml into the Action's repo.
- The home page, FAQ and validator page link to the Action, and the rating form now says what to do with the file: save it in the repo root, check it with the validator, and add the Action.
- The home page roadmap now marks stage 2, Tooling, as the current stage.
- `CONTRIBUTING.md` says where to report problems with the Action.
- The GitHub organization profile lists the Action's repository and adds it as a fourth Rate Your Project step.

## 2026-10-06: Present-Tense Intro Sentence

- The intro sentence now says how much of a project's code "is written by AI" instead of "was written by AI". Changed on the home page, in the site description (meta and link preview tags), in the README and in the GitHub organization profile.

## 2026-10-05: Speed Fixes From a Lighthouse Audit

- Browsers now cache the site's files: fonts for a year, scripts and images for a day, while pages always check for a newer version. Repeat visits no longer download the fonts again.
- The badge images (footer and rating form) now have a fixed size, so the page doesn't shift when they load.

## 2026-10-05: Initial Release

- AI Code Rating spec 0.1 (draft): a three-character rating covering Maintainer Expertise (`A`–`E`), AI Share (`0`–`4`) and Oversight (`a`–`e`), published in an `ACR.md` file.
- Home page with the levels, a rating form that generates an `ACR.md` and a README badge, examples and usage rules.
- Versioned spec pages (`/spec/`, `/spec/0.1/`, `/spec/changelog/`), FAQ, Related Work and an in-browser `ACR.md` validator.
- The built site isn't committed; deployment-specific head tags (analytics) live in a gitignored include, not the source.
- This project's own rating: `ACR B4c`, published at `/ACR.md`.
- Spec licensed under CC BY 4.0; site code under MIT.
- Rating examples page (`/examples/`): thirteen common setups and the rating each gets, with the reasoning for every position. Linked from the home page and the FAQ.
- Feedback goes through GitHub Issues: linked from the footer, the FAQ, the Related Work page and the spec's open questions. Added CONTRIBUTING.md, a code of conduct (Contributor Covenant 3.0) and issue forms for spec suggestions, site problems and Related Work corrections.
- Validator: a valid rating now shows "Rating: B2b" in bold, with Maintainer, AI Share and Oversight each on their own indented, muted line below it instead of one dot-separated sentence, so the result is easier to scan.
- New header: a spec-sheet "data plate". A small strip at the top shows the spec version and links to the Changelog, Related Work and GitHub; below it, the site name and each section link sit in bordered cells, each link with a small label (Scale, Rating, File, Tool, Standard, Help). The current page is highlighted, and the frame is softer in dark mode.
- The site's example rating is now `A2b` (Expert, 26–50%, Reviewed) instead of `B2b`, which reads like the business term "B2B". Updated everywhere it appears, including the home page, spec example, validator sample, rating form defaults and link preview image. `B2b` stays only where the spec and FAQ use it to show why ratings need the `ACR` prefix.
- New home page headline: "Who Wrote the Code?" instead of "How Was the Code Made?". The link preview image is redrawn with it and also uploaded as the GitHub repo's social preview.
- `LICENSE` is now the plain MIT licence text. The extra note at the end (pointing to `LICENSE-SPEC`) stopped GitHub recognising it as MIT, so the repo showed "Other". The README's Licences section already says the spec is CC BY 4.0.
- The position numbers (1, 2, 3) on the home page level cards and rating form questions now sit in small filled circles.
- Dark mode is now the default for everyone. The footer toggle cycles Dark, Light and System, and a visitor's choice is still remembered. Visitors who already picked a setting keep it.
