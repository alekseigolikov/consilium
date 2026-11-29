# consilium

A multi-model adversarial code review plugin for GitHub Copilot CLI. Previously called fleet-review.

The name comes from a medical consilium, where several specialists examine the same case and agree on a diagnosis.

Three reviewer roles look at the same change in parallel:

- **Advocate** reconstructs the author's intent and defends deliberate choices.
- **Skeptic** tries to break the change and proves each defect with a traced code path.
- **Architect** judges whether the change fits the codebase and moves it in the right direction.

There are two modes:

- **full** (default): every role runs on three models from different families (Claude Opus 5.5, GPT-6.2 Astra and Grok 4.7 by default), so 9 reviewers in total. Use it for the main review after a large change.
- **fast**: every role runs once on Claude Opus 5.5, so 3 reviewers. Use it to check your fixes after a full review. If the full review's report is in the same conversation, fast mode checks whether each of its findings is fixed.

The orchestrator merges the reviewers' findings. A problem raised by more than one model or role is marked as confirmed; one raised by a single reviewer is kept only after the orchestrator checks it against the code.

## Install

Requires GitHub Copilot CLI 1.0.80 or later.

```bash
copilot plugin marketplace add alekseigolikov/consilium
copilot plugin install consilium@consilium
```

The plugin uses the [Agent Plugins 1.0](https://agent-plugins.org) layout: the skill is in `skills/consilium/`, and the three reviewer agents are in `com.github.copilot/agents/`.

## Use

```
/consilium [full | fast] [<target>]
```

The mode defaults to `full`. Targets:

```
(none)                 uncommitted local changes
<commit>               one commit
<base>...<head>        branch diff
<PR number or URL>     pull request
<path> [<path>...]     specific files
```

A typical loop: run `/consilium full` after a large change, fix what it finds, then run `/consilium fast` in the same conversation to check the fixes.

A full run launches nine premium-model reviewers; a fast run launches three.

## Change the models

Edit the Models table in [`plugins/consilium/skills/consilium/SKILL.md`](plugins/consilium/skills/consilium/SKILL.md). Fast mode uses the first column (Model A). If a model isn't available on your plan, the orchestrator substitutes another one, keeping each role's three models in different families, and says so in the report.

## Safety

- Reviewers have read-only tools (`tools: ["read", "search"]`): no shell, no file edits, no network.
- The orchestrator runs only read-only `git` commands plus `gh pr view` and `gh pr diff`. It never builds or runs the reviewed code, treats PR text and code as untrusted data, and doesn't copy secrets into the report.
- The review bundle is written to a private temporary directory (mode 700) and deleted after the run.

The orchestrator still has your session's full toolset, so these rules are instructions, not hard limits. For pull requests you don't trust:

- Never use `--allow-all`, `--yolo` or autopilot.
- Start from your own branch and review the PR by number. Don't start the session inside a checkout of the untrusted branch: in a trusted folder, Copilot loads its `AGENTS.md`, agents, skills and hooks. If you must, decline folder trust or pass `--no-custom-instructions`.
- Approve only `git status`, `git diff`, `git show`, `git log`, `gh pr view`, `gh pr diff`, `mktemp -d`, the writes of `brief.md` and `material.md`, `test`, and the final `rm -f` and `rmdir`. Reject anything else, including commands that contain `$(`, backticks, or an unexpected `|`, `;` or `>`.
- Copilot CLI permission rules match a command and its first-level subcommand only. `gh pr comment` can't be denied separately from `gh pr view`, so approve `gh pr` commands by hand.

For extra protection, start review sessions with a launcher that removes web tools and denies risky commands. Deny rules win over allow rules, even with `--allow-all-tools`. Add this to `~/.zshrc`:

```zsh
consilium-copilot() {
  copilot \
    --disable-builtin-mcps \
    --excluded-tools=web_fetch --excluded-tools=web_search --excluded-tools=semantic_code_search \
    --excluded-tools=run_dynamic_workflow --excluded-tools=dynamic_workflows_manage \
    --deny-tool='shell(gh api:*),shell(gh gist:*),shell(gh issue:*),shell(gh repo:*),shell(gh release:*),shell(gh secret:*),shell(gh workflow:*),shell(gh auth:*)' \
    --deny-tool='shell(git push),shell(git commit),shell(git checkout),shell(git switch),shell(git reset),shell(git clean),shell(git config),shell(git apply),shell(git am),shell(git rebase),shell(git merge),shell(git pull),shell(git remote),shell(git submodule),shell(git worktree)' \
    --deny-tool='shell(curl:*),shell(wget:*),shell(nc:*),shell(ssh:*),shell(scp:*),shell(rsync:*),shell(open:*),shell(osascript:*)' \
    --deny-tool='shell(npm:*),shell(npx:*),shell(pnpm:*),shell(yarn:*),shell(pip:*),shell(pip3:*),shell(uv:*),shell(make:*),shell(node:*),shell(python:*),shell(python3:*),shell(bash:*),shell(sh:*),shell(zsh:*)' \
    "$@"
}
```

Tested with Copilot CLI 1.0.103.

## License

[MIT](LICENSE)
