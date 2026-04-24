# My Content Creator Agent

A personal Claude Code agent built for tech and productivity content creators. It helps with research, drafting, and repeatable workflows — and it's tuned to produce clear, jargon-free output that matches a creator's voice instead of generic AI slop.

This is my first agent. I'm sharing it publicly so other creators can fork it, tweak the rules to fit their own style, and have a working starting point instead of a blank folder.

## What this agent is good at

- **Research** — digging into a topic and returning a concise, cited summary I can actually use in a video or post.
- **Drafting** — turning rough notes into blog posts, scripts, captions, or tutorials in a consistent voice.
- **Productivity workflows** — repeatable recipes for things I do often (e.g. "turn this transcript into a thread," "outline a tutorial from these bullets").

## How it's personalized

The behavior lives in `CLAUDE.md`. The agent is told to:

- Ask clarifying questions before starting anything complex, so it doesn't go off in the wrong direction.
- Show its plan before it executes, so I can course-correct early.
- Keep summaries and reports concise — bullets over paragraphs.
- Save every finished deliverable to the `output/` folder.
- Cite sources when doing research.

The tone is set for an audience that wants practical tutorials with no jargon. If you fork this, edit the "About me" section in `CLAUDE.md` to match your own audience and style — that's what changes the agent's voice.

## Folder structure

```
.
├── CLAUDE.md          # The agent's instructions and personality
├── workflows/         # Plain-English recipes the agent follows
├── resources/         # Reference docs, templates, brand notes
├── output/            # Finished deliverables (gitignored by default)
├── .env.example       # Template for your API key
└── .gitignore         # Keeps secrets and junk out of the repo
```

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

### 2. Add your Anthropic API key

```bash
cp .env.example .env
```

Open `.env` and paste in your key from [console.anthropic.com](https://console.anthropic.com/).

**Never commit `.env`.** It's already in `.gitignore`, but double-check before you push.

### 3. Install Claude Code

Follow the official guide: [docs.claude.com/claude-code](https://docs.claude.com/en/docs/claude-code/overview).

### 4. Open the folder in VS Code and start Claude Code

The agent will automatically read `CLAUDE.md` and behave according to the rules inside.

## How to make it yours

If you're forking this, the three things to change are:

1. **`CLAUDE.md` → "About me"** — describe your audience and the voice you want.
2. **`CLAUDE.md` → "Rules"** — add or remove rules to match how you like to work.
3. **`workflows/`** — drop in your own recipes. Any `.md` file here is a workflow the agent can follow.

## A note on API keys

If you accidentally push a real API key to a public repo, revoke it immediately at [console.anthropic.com](https://console.anthropic.com/) and generate a new one. Bots scan GitHub for leaked keys constantly, so don't wait.

## License

MIT — fork it, remix it, ship your own version.

## Author

Built by Abi — I create practical tutorials on AI, tech, and productivity. If this helped you, a star on the repo is appreciated.