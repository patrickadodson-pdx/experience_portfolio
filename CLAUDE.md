# CLAUDE.md

Standing brief for Claude Code in this repo. Read it at the start of every session.

## What this repo is

Patrick's experience portfolio, the Perspective Suite. A static HTML site with no build step, published by GitHub Pages from `main` at https://patrickadodson-pdx.github.io/experience_portfolio/. Anything pushed to `main` goes live in a minute or two.

## Who edits this repo

- Only Claude Code on Patrick's Mac, working in `~/Code/experience_portfolio`, commits to or pushes this repo. Decided December 5, 2026.
- Any other session (a cloud session, claude.ai, Cowork, a scheduled routine) must not commit, push, or open pull requests here. Write the change up instead, with the page, the exact text and the reason, so Patrick can bring it to Claude Code.

## Start of every session

- Run `git pull` first, in case another session changed the repo.
- Read README.md before changing anything.

## Design system

- Follow the Perspective Suite design system described in README.md.
- Light only. No dark mode.
- Use gray, not muted, for small text.
- `assets/suite.css` is the master. Edit it there, then re-inline the shared shell into every page. Each page must render on its own when opened by itself.
- Page-specific CSS stays in the page's second `<style>` block.

## Content rules

- Never print register tiers on a page. They shape how a page is written and nothing more.
- Every claim about Patrick comes from Resume_Canon.md. Do not write claims from memory.
- The canon is not in this repo. The live copy is in Patrick's synced Google Drive, in the `My Drive (...)` folder in his home folder for his personal Gmail account, at `IDEAVERSE/EFFORTS/Projects/The Hunt/Library/Resume_Canon.md`. Read it from there, and check its version line at the top. Ignore older copies elsewhere in Drive (archives, past searches, v3.9 and earlier).
- When a rule here and the current canon disagree on wording about Patrick, the canon wins. Point out the conflict.
- Do not add numbers, clients or credentials that are not in the canon. When unsure, ask.
- Framing: Patrick designs, specifies, directs, tests and runs. Claude writes the code. Never "developer," never "multi-agent."

## Voice

- No em or en dashes.
- Straight quotes, not curly.
- No emoji.
- Short sentences.

## How we work

- Show a plan before any change that touches more than one page.
- Open changed pages in the browser so Patrick can look before anything is committed.
- Show the diff before every commit.
- Never push without Patrick's yes.
