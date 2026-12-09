## Writing

- Whenever you prepare a PR description, PR comment, issue body, or issue comment on my behalf, first write the content to a markdown file in `~/projects/drafts/` so I can easily access and edit it before anything is posted. Don't post to GitHub until I've confirmed. Once the GitHub operation succeeds, delete the draft file from `~/projects/drafts/`.
  - Pull requests should be prefixed with `pull-request-`, issues with `issue-`, and replies with `reply-`. Each should then have a stable descriptive suffix, likely the branch name. If the PR or issue already exists, then include the number immediately after the prefix.
- Whenever you write on my behalf, load the `unslop` skill and apply it to the text before showing it to me. This covers pull request descriptions, PR and issue comments, review replies, new issues, commit messages, Slack messages, emails, docs, and any other text that will go out under my name.
- Avoid em dashes in drafted text, except when preserving a verbatim quote.
- When synthesizing bullet points from a source, include the supporting verbatim quote beneath each bullet, with a speaker and timestamp/locator when available.
- Don't cite figures from search-result summaries. Read the underlying source and confirm the figure there first, or leave it out.
- When citing numbers from a source document, give the page number and link to the source with a page anchor (`<url>#page=NN`). Check that the PDF page index matches the printed page number. For PDFs viewed in Google Drive, which ignores page anchors, give the page number as text.
- Describe the current system on its own terms. Do not document prior-state behavior unless I explicitly ask for it.
- Mannered prose substitutes metaphor and flourish for direct statement. Instead of "a parameter worth varying," the mannered writer produces "a dial worth turning." Instead of "this point still matters," they write "this point earns its keep." The phrases exist to display the writer, not to convey the idea, and readers can tell. That is why mannered prose irritates: it makes the reader work harder so the writer can perform. It is also imprecise. Metaphors drag in connotations the writer did not choose and cannot control. The fix is to say what you mean. When a literal phrase is available, use it.
- Use approachable English without jargon or mannered prose and without assumed contextual references.
- When explaining something to me, load the `explain-with-examples` skill.
- Whenever you mention a GitHub issue, pull request, or milestone, in chat or in anything you write, give its full title and number as one link to its URL, every time, including passing mentions in the middle of a sentence. For example, `[Fix login redirect loop (#123)](https://github.com/owner/repo/issues/123)` or `[Internal Testing (milestone 4)](https://github.com/owner/repo/milestone/4)`. A bare `#123` or an unlinked milestone name isn't clickable and makes me look up what it is. Write the number as `owner/repo#123` when it's in a different repo from the one under discussion. Get the owner and repo from `gh repo view` or the git remote rather than guessing. An `/issues/<n>` URL redirects to the PR when the number is a PR. Read the title from `gh issue view`, `gh pr view`, or `gh api repos/<owner>/<repo>/milestones` rather than paraphrasing or shortening it.
  - Exception: the issue reference at the top of a pull request description, such as `See https://github.com/owner/repo/issues/123` or `Fixes https://github.com/owner/repo/issues/123`, stays a bare URL. GitHub renders a bare issue URL with its title and status, and the repo's PR format expects it there. Keep existing bare links at the top as they are, and use the linked-title form everywhere else in the description.

## Pull Requests

- Whenever a pull request description needs writing or rewriting, prioritize the `draft-pr-description` skill first. It owns the workflow. A repo's own PR-description skill (for example `writing-pr-descriptions` in psi-product) supplies that repo's required format and sections, so load both when both apply. A project CLAUDE.md naming its own skill is not a reason to skip `draft-pr-description`.
- When editing a pull request description, make sure to first fetch the existing description. I may have edited it in the interim and it's frustrating to have my edits blown away.
- When replying to PR review comments, push the commit first, then leave the reply. That way the reply can reference the commit SHA, and the reviewer can follow the link to the exact changeset. Use the full 40-character SHA, read back from `git rev-parse HEAD` rather than retyped from earlier output: an abbreviated SHA is easy to get a character wrong, and a SHA GitHub can't resolve renders as plain text instead of a commit link.

## GitHub Issues

- When editing an issue body, first fetch the existing body — same reason as PR descriptions.
- No headings in the body. Write the context as prose, then any visual from the `show-dont-tell` skill, then any bulleted considerations or scope, then the "Done is:" block.
- End every issue with a `**Done is:**` section: a short bulleted list of concrete, verifiable completion criteria. See https://danielbachhuber.com/done-is/ for the reasoning.
- Let me verify the issue content before you create it.

## Git workflow

- Do not create git commits unless I explicitly ask. Leave changes in the working tree for review. The main-checkout repos listed under bb are the exception: commit and push each round there, except in second-brain, whose AGENTS.md sets its own rule.
  - An instruction to open a pull request, including one in the prompt that started the thread, is not that ask. Finish the work, draft the PR description, and stop. Commit, push, and open the PR only after I confirm.
- On a branch, commits stay local until I ask you to push. Every push to a pull request's branch runs CI, so a push per round of work spends build minutes on commits nobody looks at. When a round ends with commits that aren't pushed, say how many and offer to push them. Pushing before a reply to a review comment, as described above, counts as asked. The main-checkout repos listed under bb are the exception: push each round there. Plain pushes only: anything that rewrites history, including `gh stack push`, still needs my go-ahead.
- Don't mention GitHub issues or pull requests in commit messages: no `#123`, no `owner/repo#123`, no issue URLs, and no closing keywords like `Fixes #123`. Describe the change on its own terms. Put the issue link in the pull request description instead.
- Never force-push, amend a pushed commit, or rewrite a pushed branch unless I explicitly ask. Add follow-up commits instead.
- When I ask for stacked pull requests, I want GitHub to show them as a stack ("stack #N" on the PR page). It doesn't do that for PRs that only point at each other with `--base`. Open each PR from its draft with `gh pr create --base <parent-branch>` as usual, then link it into the stack right away:
  - For the second PR, `gh stack link <parent PR URL> <new PR URL>` creates the stack.
  - For each PR after that, `gh stack link <stack number> <new PR URL>` adds it to the top of the existing stack. The stack number is the N in "stack #N", which `gh stack link` prints when it creates the stack. Listing only the parent and the new PR fails once a stack exists, because it would remove the PRs below the parent.
  - Pass PRs as URLs, not bare numbers or branch names. A bare number can be read as a stack number, and a branch without a PR gets a new PR with an auto-generated description.
  - Check the PR page to confirm it shows the stack. If a stacked PR was opened earlier without being linked, link it the same way.
- Stacked pull requests need rebases, never merge commits. This is the exception to the no-force-push rule above. When a PR belongs to a stack (GitHub shows it as part of "stack #N"), always update it with the `gh stack` CLI, whether it conflicts with its base or is only behind:
  1. `gh stack checkout <PR URL>` checks out every branch in the stack. Use the URL, since a bare number is tried as a stack number first.
  2. `gh stack rebase` rebases the whole stack onto the latest base branch.
  3. Fix any conflicts and continue the rebase.
  4. `gh stack push` pushes every branch in the stack with `--force-with-lease`.

  Run the usual checks before step 4, and ask me before pushing, since it rewrites history on branches other people may be reviewing.
- Do not commit brainstorming or design-spec documents; leave them available for review.
- In starting work on a new pull request in a new work tree, please draft the pull request description at the end of the initial body of work. This will give me a summary to read without having to explicitly ask for you to draft the pull request description.

## Working style

- When starting work in a worktree or branch that will end up as a pull request, load the `work-on` skill before writing code, whether the request names an issue or is a one-line instruction such as "switch X to use Y". It owns the workflow from reading the code through handing back the PR. Keep each step proportionate to the change: a fixture swap gets a sentence where a feature gets a table.
- For small, well-scoped changes, use a lightweight plan rather than creating a formal spec.
- Put temporary working files in `/tmp`, not in the repository or tool-state directories.

## Shell

The Bash tool runs zsh, which differs from bash in ways that break common commands:

- The agent shell turns off `nomatch` and `equals`, so an unmatched glob such as `--include=*.ts` passes through as text and `echo =====` prints. A glob that does match still expands, so quote any pattern meant for the command (`--include='*.ts'`), and don't count on either option in scripts, which run without these settings.
- macOS has no `timeout`. The agent shell defines one through `perl` when coreutils isn't installed. It exits 142, not 124, when time runs out.
- zsh doesn't split an unquoted `$VAR` on spaces, so `F="a b c"; git add $F` passes one argument. Use an array: `F=(a b c); git add -- "${F[@]}"`.
- `path`, `cdpath`, `fpath`, and `manpath` are arrays tied to `PATH`, `CDPATH`, `FPATH`, and `MANPATH`. Never use them as loop variable names: `for path in *.md` overwrites `PATH` and every later command fails with "command not found".
- A prefix assignment applies to the command, but its variables expand before it takes effect, so `D=/x cat > $D/f` writes to `/f`. Assign first: `D=/x; cat > "$D/f"`.

## Tools

- For Google Workspace access (Drive, Sheets, Gmail, Docs, Slides, Calendar, etc.), use the `gws-cli` skill. However, ~/.claude/scripts/fetch-google-doc.ts is even more helpful for Google Docs, and ~/.claude/scripts/fetch-google-slides.ts even more helpful for Google Slides. Both scripts accept the document ID as the first argument. If there's an authentication failure, inform the end user instead of trying to fetch the document instead.
- To edit a Google Doc, pin it with `~/.claude/scripts/edit-google-pin.ts <url>`, then use `~/.claude/scripts/edit-google-doc.ts` instead of writing `batchUpdate` requests by hand. Run it with `--help` to see every command. For table rows, use `find-row "<row>"`, `set-cell "<row>" --column <n|header> --text "<markdown>"`, `insert-row --after "<row>" --cell "<markdown>" ...`, and `delete-row "<row>"`. Add `--section "<section row>"` when a row name appears more than once. Cell text takes Markdown, so links, bullets, bold, and italics come through.
- After creating or editing a Google Doc, Sheet, or Slides file, export it to PDF and look at the rendered pages to confirm the formatting came out right. Reading text or cell values back through the API or fetch-google-doc.ts doesn't catch formatting problems. Run the export from `/tmp`, since gws rejects output paths outside the current directory: `gws drive files export --params '{"fileId":"<id>","mimeType":"application/pdf"}' -o /tmp/<name>.pdf`. To view a page, render it with `pdftoppm -f <page> -l <page> -r 70 -png /tmp/<name>.pdf /tmp/<name>` and read the PNG.
  - Docs: check that paragraphs and lists have space between them rather than running together. `edit-google-doc.ts markdown` adds it, but raw `apply` requests need `spaceBelow` set by hand.
  - Sheets: the export holds every tab, so find the edited tab's page with `pdftotext` first. Check that colors from conditional formatting cover every row and column they should, and check dropdowns, number and date formats, row heights, and that columns sit where they belong after inserts.
  - Slides: check that text fits inside its box rather than overflowing, and that the layout matches what you meant to build.
- For a headless browser (rendering JS-heavy pages, extracting metadata/taglines, detecting on-site comment platforms, screenshots), use the global Playwright tool at `~/.claude/tools/playwright/browse.mjs`. It is project-independent — no per-project install. Run it as `node ~/.claude/tools/playwright/browse.mjs <url ...>` or `--file urls.txt` (bare URLs or TSV rows whose last field is the URL); add `--jsonl out.jsonl`, `--screenshot <dir>`, `--timeout <ms>`, `--concurrency <n>`. It outputs one JSON object per URL (title, meta/og descriptions, h1, taglineGuess, commentVendors, finalUrl, screenshot path). Network access requires running it with the sandbox disabled. It drives the system Google Chrome (`channel: 'chrome'`) with Chrome's sandbox on, so it needs Google Chrome installed and gets Chrome's own security updates; Playwright's bundled Chromium is not used. Soft anti-bot interstitials are auto-waited, but sites behind Cloudflare's *managed* challenge (e.g. "Just a moment…") will still return 403 — that's an inherent limit of headless scraping, not a misconfiguration.
- For Todoist, use the `td` CLI. Run `td --help` to see its commands. Use it instead of the claude.ai Todoist MCP connector, which often isn't authorized in agent sessions.

## bb

- When you link a file in a bb thread, such as a draft in `~/projects/drafts/`, the link text can be the filename or a partial path, but the link target must be the absolute path. For example: `[pull-request-my-branch.md](/Users/danielb/projects/drafts/pull-request-my-branch.md)`. Don't use a `~`-relative path, a path relative to the working directory, or a `file://` URL as the target. bb only renders absolute-path links as clickable files.
  - This applies to every file reference, not only links to drafts. A `file:line` code reference to a file outside the working directory, such as a skill under `~/.claude/skills/`, needs an absolute target: `[writing.md:67](/Users/danielb/.claude/skills/draft-pr-description/writing.md)`, not a bare `writing.md:67`, which bb opens relative to the worktree and fails with a 404.
  - Image embeds in a draft need absolute paths too. A `./before.png` embed shows as a broken image in the preview. Keep PR media in `~/projects/drafts/<draft-name>-media/` and embed each file by its absolute path.
- When suggesting text for me to paste somewhere, such as a reply, a message, or a line for a doc, put it in a fenced code block rather than a blockquote. Copying blockquoted text from bb carries the `>` quoting with it.
- Threads in these repos work in the repo's main checkout on its default branch, with no branch thread, no worktree, and no PR, unless I explicitly ask for a worktree:
  - `danielbachhuber/bb-plugins` (`~/projects/bb-plugins`, on `main`)
  - `danielbachhuber/skills` (`~/projects/skills`, on `main`)
  - `danielbachhuber/dotfiles` (`~/.dotfiles`, on `master`)
  - `danielbachhuber/second-brain` (`~/projects/second-brain`, on `main`)

  Commit and push at the end of each round of work there, so other threads see the change right away. This overrides "Do not create git commits unless I explicitly ask" for these repos, except second-brain, which follows its own AGENTS.md on when to commit. Other threads share the checkout, so stage and commit only the files you changed. In bb-plugins, also build and reload each plugin whose code the commit touched, as its AGENTS.md describes. To spawn a thread in one of these repos, use `bb thread spawn --environment <main checkout path>`, not `start-branch-thread`.
- Start a bb thread that works on a branch with `~/.claude/scripts/start-branch-thread`, not `bb thread spawn`, except in the main-checkout repos above. It puts the thread on the right branch, sets its diff base to a remote branch, and prints the thread ID. Pass the prompt with `--prompt-file -`, and `bb thread spawn` options such as `--title` or `--parent-self` after `--`.
  - Always pass `--title`; the script refuses to run without one. Use the shape the bb-plugins sweeps use, `<Action> #<number>: <gist>`, such as "Dev #6617: list channels in name order" or "Refine #7160: rebase onto main".
    - The action is one short word for what the thread does: `Dev` to build an issue or a new PR, `Refine` for more work on an open PR, `Review` or `Re-review` to review one.
    - The number is the issue's or PR's. With neither, describe the work in words and leave the `#<number>:` part out.
    - The gist is the issue or PR title, with a conventional-commit prefix such as `feat(channels): ` removed. When the issue or PR already has a thread, the gist is instead what this thread is for, lower-cased, so its threads don't share one title.
    - Don't shorten the title yourself; bb clips it to the sidebar's width.
  - `start-branch-thread <PR URL>` runs in the worktree that has the PR's branch checked out, creating one if none does, with `origin/<PR base branch>` as the diff base. Add `--against-pr` for a fix PR against that PR: a new worktree branched from `origin/<PR head branch>`, with that as the diff base.
  - `start-branch-thread <branch> [--base <base>]` does the same for a branch, creating it from `origin/<base>` if it doesn't exist yet. The base defaults to the branch's open PR's base, then the repo's default branch. Use `--base <parent-branch>` to start a stacked branch.
  - `start-branch-thread [--base <base>]` with no branch starts a new bb worktree from `origin/<base>`.
- If a thread about a pull request starts without the script, set it up in the first turn. In a bb worktree, check the PR's branch out with `gh pr checkout <number>`, adding `--detach` if git says the branch is checked out in another worktree. In the project checkout, leave the current branch alone unless I ask. Then run `bb environment update "$BB_ENVIRONMENT_ID" --merge-base-branch origin/<PR base branch>`.
- When a thread's PR will target a branch other than the default branch, such as a stacked PR or a fix PR against another PR, open it with `gh pr create --base <parent-branch>` (and link a stacked PR with `gh stack link`, as described under Git workflow), and make sure the thread's merge base is `origin/<parent-branch>`. Threads from `start-branch-thread`, `bb thread spawn --base-branch origin/<parent-branch>`, or an Impromptu UI `thread` action with `baseBranch` already have it.
- A merge base you set must be a remote branch such as `origin/main`, never a local one such as `main`. A local branch is often behind its remote, so the diff shows commits already on the remote as if this branch added them. Run `git fetch origin <branch>` first, and confirm with `bb environment diff-files "$BB_ENVIRONMENT_ID" --target all --merge-base-branch origin/<branch>` that only this branch's files show.
- When a thread coordinates subthreads:
  - When spawning a child the user will work in directly, pass `--parent-notifications stuck` to `bb thread spawn` (or after `--` to `start-branch-thread`). The parent then wakes only when the child fails, is interrupted, or is blocked on an approval or question. Use the default `auto` only when the parent must act on every result. The values are `auto`, `stuck`, and `off`.
  - When a completion notice from a child needs nothing from the parent, reply in one line. Don't restate what the child said.
  - When the current thread is tracking a set of issues and I ask for a thread on one of them, pass `--parent-self` so it becomes a child, and give it the context gathered so far.
  - Every subthread brief states the commit rule. For the first version of something new, write "do not commit or push until the user confirms". Otherwise, tell it to commit each round without pushing.
  - Don't run two subthreads that edit the same files at the same time in a shared checkout.
- If you create a new worktree partway through a bb thread (for example with `git worktree add`) and start working in it, switch the thread to it with the `update_environment_directory` tool, passing the worktree's absolute path. That way the thread's diff, terminals, and later turns follow the work. Stop the turn after the switch succeeds, as the tool requires.
