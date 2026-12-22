# TokenRa video skills for ClawHub

Two agent skills that generate AI videos through the [TokenRa](https://tokenra.io) API.

| Skill | Model | Folder |
|---|---|---|
| HappyWan Video Generator | Alibaba HappyWan (`happywan`), 2–45 s with sound, 480p/720p/1080p | [`happywan-video-generator/`](happywan-video-generator/) |
| Seedance 2.6 Video Generator | ByteDance Seedance 2.6 (`doubao-seedance-2-6-261215`), 4–30 s with sound, 720p/1080p/4k | [`seedance-2-6-video-generator/`](seedance-2-6-video-generator/) |

Each folder is a self-contained skill: `SKILL.md` (instructions for the agent), `scripts/` (the CLI the agent runs) and `references/` (API, parameters, pricing, error handling).

## Install

Copy the skill folder into your agent's skills directory. For example, with Claude Code:

```bash
git clone https://github.com/laolujava/tokenra-skills.git
cp -r tokenra-skills/seedance-2-6-video-generator ~/.claude/skills/
cp -r tokenra-skills/happywan-video-generator ~/.claude/skills/
```

## Usage

Both skills call a paid API on tokenra.io. Before first use, sign up or log in at <https://tokenra.io/zh/>, top up on the **Wallet** page of the console (<https://tokenra.io/dashboard/overview>; minimum top-up is $10), create an API key on the **API Keys** page (<https://tokenra.io/keys>), and save the `sk-` key with the skill's `init` command (it is validated against tokenra.io and saved to `~/.tokenra/config.json`). `TOKENRA_API_KEY` overrides the saved key.
