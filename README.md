# agent-kit

Standalone skills for AI coding assistants. Once authorized, each skill works toward a verifiable result, corrects safe execution errors and reports any remaining blocker. This is a workflow default, not a client runtime setting.

## Installation

### Magpie (recommended for multiple agents)

Use [Magpie](https://usemagpie.ai/docs/library#skills) to manage skills in one place. In **Library → Skills**, add `https://github.com/cnzgray/agent-kit` as a GitHub source. Choose which agents receive each skill, then restart those agents.

### Command line

Install from GitHub with the [Skills CLI](https://www.skills.sh/docs/cli):

```sh
npx skills add cnzgray/agent-kit
```

To install just one skill, append `--skill git-commit`, `--skill git-sync-branch`, or `--skill git-finish-branch`.

### Manual installation

Copy the directories you need from [skills/](skills/) into `~/.agents/skills/`. Check the source of any existing skill before replacing it. Each directory contains a `SKILL.md` with usage instructions.
