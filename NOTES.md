# Notes

## CLAUDE.md

I included what Claude needs in every session: the commands, four conventions, and a short map of the project. The conventions are written as "use X, not Y" so Claude can follow them without asking. For example, it should use CommonJS rather than ES modules, and go through `db/store.js` rather than keep data in route files.

## Permission rules

- **Allow:** `npm test` and `npm run lint`. I run them often and they are safe, so confirming them each time would only slow me down.
- **Ask:** `git push`. It makes work visible to others, so I want to confirm it each time.
- **Deny:** reading `.env`, and force-pushing.


These rules reduce the risk but don't remove it: a script could still read `.env`, for example. Secrets also need to stay out of Git, so I fixed `.gitignore`, where indented lines meant `.env` was not actually ignored.

## TODO:

`/memory` : 
 Memory

  ❯ Auto-memory  on
    for every project on this computer that has no setting of its own

  ❯ Project instructions   Checked in at ./CLAUDE.md
    User instructions      Saved in ~/.claude/CLAUDE.md
    Open auto-memory folder
    Turn on cloud memory for local sessions

  Learn more: https://code.claude.com/docs/en/memory


`/permissions` : 
  Permissions  Recently blocked   Allow   Ask   Deny   Auto mode   Workspace

  Claude Code won't ask to use these tools. Rules off in auto mode are hidden.

  ⌕ type to search

  ❯ Add a new rule…
    Bash(npm run lint)
    Bash(npm test)
    mcp__computer-use__app_ax_find
    mcp__computer-use__app_batch
    mcp__computer-use__app_click
    mcp__computer-use__app_drag
    mcp__computer-use__app_focus
    mcp__computer-use__app_key

    Permissions  Recently blocked   Allow   Ask   Deny   Auto mode   Workspace

  Claude Code will always reject requests to use denied tools.

  ⌕ type to search

  ❯ Add a new rule…
    Bash(git push -f*)
    Bash(git push * -f*)
    Bash(git push *--force*)
    Read(./.env)


     Permissions  Recently blocked   Allow   Ask   Deny   Auto mode   Workspace

  Extra rules for auto mode. Rules are plain sentences; new rules are saved to your user settings.

  ⌕ type to search

  ❯ Add a new rule…
    Soft allow          ✔ Built-in rules · 16 · on
    Soft deny           ✔ Built-in rules · 72 · on
    Soft deny           Bash(git push:*) in pogorielova/levytskyy — CLAUDE.md states the user pushes herself; Claude should not
                        auto-push to this repo
    Soft deny           Bash(gh repo create:*) — CLAUDE.md states the user runs repo-creation herself
    Hard deny           ✔ Built-in rules · 1 · on
    Environment         Replaces the built-in default · from user settings · enter to edit
                        ### Org-wide
                        **Organization**: None configured
                        **Cloud provider(s)**: None configured — hosting is planned (Cloudflare Pages) but explicitly not yet set up fo…
                        **Repository visibility**: private (pogorielova/levytskyy, confirmed via gh)
                        **Internal sharing / snippet hosting**: None configured — treat public paste/gist services as outside the trust…
                        … +20 lines

Permissions  Recently blocked   Allow   Ask   Deny   Auto mode   Workspace

  Claude Code can read files in the workspace, and make edits when auto-accept edits is on.

  Started in:  /Users/nastasia/mate/claude-set-up-claude-on-a-project

  ❯ Add directory…