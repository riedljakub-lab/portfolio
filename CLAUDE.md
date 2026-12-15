# CV_github – project rules

## Project
Static CV and portfolio site (plain HTML/CSS, no build step), published with GitHub Pages from `riedljakub-lab/cv`. Portfolio lives in `portfolio/`. The repository is **public**: everything pushed is visible to everyone.

## No SEO tooling
- Do not use any `claude-seo:*` skill, any `seo-*` agent, or the SEO plugin.
- Do not suggest or run SEO audits, and do not add SEO work (schema markup, keyword/meta tuning, sitemaps, llms.txt) unless the user explicitly asks for it in that message.

## Privacy and git safety
- Never write any of the following into a file, commit message, PR text or issue: phone number, personal email, home address, date of birth, ID/passport numbers, bank or card details, passwords, API keys, tokens, `.env` contents or other credentials.
- The only contact details allowed are those already published in `index.html`. Do not copy them into other files (README, portfolio, commit messages) and do not change them unless asked.
- Before every commit run `git status` and `git diff --staged`. Stage files by name; never use `git add -A` or `git add .`.
- If anything sensitive shows up in a diff, stop and tell the user instead of committing.
- Never commit or push unless the user explicitly asks. Never force-push.
- Never commit `.env*`, `*.pem`, `*.key`, `.DS_Store`, `.claude/settings.local.json`, shell history or config files.
- Before any git write, confirm `git rev-parse --show-toplevel` ends in `CV_github`. The home folder `/Users/Kuba_1` is itself a stray git repo and must never be committed to or pushed.

## Style
- Keep edits minimal and match the existing HTML/CSS.
- Czech content stays in Czech.
