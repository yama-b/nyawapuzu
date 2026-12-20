# にゃわパズ — notes for any AI working on this repo (Codex, ChatGPT, Claude, …)

This file is for AI helpers other than Claude. **All project rules live in `CLAUDE.md` — read it fully before changing anything.**
It holds the owner's decisions (in English, with the owner's Japanese quotes), and every rule there applies to you too.

## The most important rules (summary of CLAUDE.md)

- The owner is non-technical and reads Japanese only: answer in plain, friendly Japanese.
- The game is one big file, `index.html` (~1.5MB), plus `owner-avatar.js`. Edit it with small, exact replacements; never
  rewrite or reformat the whole file. Never use lazy regexes over large spans (see CLAUDE.md).
- Keep the in-game guide `<dialog id="guide">` in sync with any gameplay change (normal kanji), and add a `NEWS` line for new features.
- Never change the proportions of the owner's button/frame art.
- Do not use third-party images or sounds (no soundeffect-lab etc.). Never put the owner's email or personal details into outside services.
- `art-src/` holds the owner's original art: keep it private (this repo is private; the public site repo is separate).

## Short requests from the owner (always do this, even if she does not say it)

- Every time: read `CLAUDE.md` and `HANDOFF.md` first, answer in Japanese, and when you stop, write a `HANDOFF.md` entry and push.
- 「続きやって」 = continue the newest 「Next」 items in `HANDOFF.md`.
- 「〇〇して」 = do that one thing, following all the rules here.

## Who does what (owner 12/18)

| Tool | Role |
|---|---|
| Claude | Game systems, fixes, fitting new art into the game (sizes, positions, atlases, outfit collars), publishing (artifact + site). |
| ChatGPT | Makes images (clothes, furniture, banners, …). |
| Muse | Cleans images: transparency (background removal), touch-ups, colour changes. |
| Codex | Stand-in when Claude is out of quota: continues the same kind of work, following these rules. |

- Art flow: ChatGPT makes it → Muse cleans it → the owner hands it to Claude (or Codex) → it is fitted into the game and published.
  If Muse's transparency is not clean, the owner may send the un-cut image; Claude can cut it.
- Codex: read this file, `CLAUDE.md` and `HANDOFF.md` first; when done, write a `HANDOFF.md` entry and push.
  Never work on the game at the same time as Claude (one AI at a time).
- Only Claude can update the claude.ai artifact; Codex can publish the site (`tools/sync_site.sh`) and notes in `HANDOFF.md`
  that the artifact needs a republish.

## Publishing

- AUTO (owner 12/20): every push/merge to `main` of this repo runs `.github/workflows/publish-site.yml`, which copies the game
  to the public site repo by itself (secret `SITE_TOKEN`). So Codex only needs its work on `main`: commit + push, or
  「PRを作成」 → the owner merges. You do NOT need access to `yama-b/nyawapuzu`. Check the Actions tab if the site did not change.
- Public site: GitHub Pages repo `yama-b/nyawapuzu` (public). `tools/sync_site.sh "message"` copies the game files from this repo
  into a checkout of that repo at `../nyawapuzu` and pushes. Only game files go there — never `art-src/` or `tools/`.
- The claude.ai artifact copy can only be updated by Claude; if you are not Claude, just note in `HANDOFF.md` that it needs a republish.

## Hand-off between AIs

- Only ONE AI works at a time. Before starting: pull. When stopping (done or out of quota): commit, push, and update `HANDOFF.md`
  (what you did, what is half-done, what to check next). Add any new owner decision to `CLAUDE.md` like the existing notes.
- Test in a browser before saying something works (`python3 -m http.server` in the repo root, open `index.html`).
