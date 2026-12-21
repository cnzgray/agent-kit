# agent-kit

[Standalone Git skills](skills/git/) and [extensions for Matt Pocock's skills](skills/mattpocock-ext/) for AI coding assistants. Once authorized, each skill works toward a verifiable result, corrects safe execution errors and reports any remaining blocker. This is a workflow default, not a client runtime setting.

[review-gate](skills/mattpocock-ext/review-gate/) manages review rounds and prioritizes findings. It requires Matt Pocock's `code-review` skill, available separately from [mattpocock/skills](https://github.com/mattpocock/skills).

## Installation

### Magpie (recommended for multiple agents)

Use [Magpie](https://usemagpie.ai/docs/library#skills) to manage skills in one place. In **Library → Skills**, add `https://github.com/cnzgray/agent-kit` as a GitHub source. Choose which agents receive each skill, then restart those agents.

### Command line

Install from GitHub with the [Skills CLI](https://www.skills.sh/docs/cli):

```sh
npx skills add cnzgray/agent-kit
```

To install just one skill, append `--skill git-commit`, `--skill git-sync-branch`, `--skill git-finish-branch`, or `--skill review-gate`.

### Manual installation

Copy the directory containing `SKILL.md`, not its category, into `~/.agents/skills/`. For example, copy `skills/mattpocock-ext/review-gate/` to `~/.agents/skills/review-gate/`. Check the source of any existing skill before replacing it.
