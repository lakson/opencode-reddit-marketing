# Find customers on Reddit with OpenCode

**Let OpenCode help with your Reddit marketing — research, warmup, leads, posts, comments and reviewed DMs — using [Redylot](https://redylot.com). Pay once for Redylot.**

A practical guide and a shareable Agent Skill for OpenCode local client. Work from your AI conversation while Redylot uses your own Chrome session locally.

[Get your Redylot key](https://redylot.com/dashboard) · [Full playbook](docs/PLAYBOOK.md) · [Download the skill](https://raw.githubusercontent.com/lakson/opencode-reddit-marketing/main/downloads/redylot-reddit-opencode.zip) · [MCP tool reference](skills/redylot-reddit-opencode/references/tools.md)

## What you can do

| Task | What to ask your AI |
| --- | --- |
| Discover communities | “Find relevant subreddits and read their current rules.” |
| Find potential customers | “Find discussions where people ask for help or recommendations, and save relevant leads with evidence.” |
| Review saved leads | “Show five vertical cards per page with previews, scores, source links and the next page.” |
| Warm up | “Plan genuine participation at my pace and run one requested step.” |
| Draft posts/comments | “Write a useful contribution from the observed discussion and save it for review.” |
| Publish | “Publish this saved draft, verify its permalink and record it.” |
| Handle DMs | “Open this invited conversation, review private context and prepare one reply for approval.” |
| Follow up | “Show due contactable leads and record the replies and outcomes I confirm.” |

## Choose the correct client

Run OpenCode locally on the Chrome computer. Redylot setup preserves the existing supported MCP layout and unrelated settings. Your OpenCode model provider and billing remain separate from Redylot.

This repository provides instructions and a skill, not a hosted Redylot connector. Installing a skill does not grant browser access by itself. Your AI client must actually expose Redylot’s local MCP tools. [Client MCP documentation](https://opencode.ai/docs/mcp-servers/).

## Install in four steps

### 1. Get the prerequisites

- Install [Node.js 22.12 or later, with npm](https://nodejs.org/en/download). Confirm with `node --version` and `npm --version`.
- Use Chrome 120+ and OpenCode local client, with your normal model-provider authentication.
- Keep Chrome and the AI client on the same computer.

Install a local CLI or desktop build from [the official OpenCode instructions](https://opencode.ai/docs/) and connect your chosen model provider. Use the platform-specific installer; the current Windows instructions use a standalone binary rather than a package-manager install.

### 2. Get your Redylot API key

1. Create an account at [redylot.com](https://redylot.com) with Google or email/password.
2. Complete the one-time checkout. Current pricing is shown before payment; launch tiers increase as licenses sell.
3. Open [your dashboard](https://redylot.com/dashboard), generate your license key and copy it privately.

Use your **Redylot** license key, not an Anthropic, OpenAI, Google or other model-provider key. Redylot does not require a second model API key; the host AI does the writing. Your AI plan/usage fees are separate.

### 3. Run one setup command

Open Terminal or PowerShell and replace the placeholder with your key:

```sh
npx -y @redylot/mcp setup --client opencode --api-key YOUR_REDYLOT_API_KEY
```

Setup adds Redylot to **~/.config/opencode/opencode.jsonc (or the existing opencode.json)**, preserves unrelated supported client settings, installs a durable local agent and registers automatic Chrome pairing. Fully quit and restart your AI client afterwards. No global npm installation, JSON copy, extension ID or pairing token is normally needed. Use the unversioned package name shown above.

For a key you already stored in your terminal environment as REDYLOT_API_KEY, omit --api-key:

```sh
npx -y @redylot/mcp setup --client opencode
```

The one-line --api-key form can enter shell history. Keep keys out of chats, screenshots, issues and Git; use a private environment when appropriate. The configured local client still needs access to its stored key. Do not disable OS protections or share that configuration publicly.

### 4. Connect Chrome

Open the [official extension listing](https://chromewebstore.google.com/detail/hnnjoegjefjbjohciffdnbgjpafbfcdl), or follow the Chrome Web Store button in your dashboard. Install the extension, sign in to Reddit directly in Chrome, and open the Redylot popup. With the AI client running, it should say **Connected**.

If pairing is missing, run the setup command the extension shows, restart the AI client and select **Try again**. Do not post pairing tokens or your Reddit credentials in chat.

## Add the shareable skill

[Download redylot-reddit-opencode.zip](https://raw.githubusercontent.com/lakson/opencode-reddit-marketing/main/downloads/redylot-reddit-opencode.zip), or clone this repository:

```sh
git clone https://github.com/lakson/opencode-reddit-marketing.git
cd opencode-reddit-marketing
```

Copy the folder to ~/.config/opencode/skills, then restart OpenCode and ask it to load the named skill. You may instead place it under .opencode/skills in your working project. Redylot setup detects an existing supported OpenCode configuration rather than replacing it.

From the cloned repository on macOS or Linux:

```sh
mkdir -p ~/.config/opencode/skills
cp -R skills/redylot-reddit-opencode ~/.config/opencode/skills/
```

On Windows, copy the same folder to the corresponding skill directory in your user profile using File Explorer or PowerShell. Restart the client afterwards.

The skill source is [skills/redylot-reddit-opencode/SKILL.md](skills/redylot-reddit-opencode/SKILL.md). Its ZIP contains the same skill and its references, with no API key, executable installer or private workspace data. Read it before enabling it. [Client skill documentation](https://opencode.ai/docs/skills/).

## Your first session

Send this to OpenCode in the connected local client:

> Use the redylot-reddit-opencode skill and Redylot for https://example.com. Ask only for missing product and audience details. Resume the existing project if it exists. Find five relevant Reddit discussions, read the community rules and save the best leads with observed excerpts and source links. Show them as vertical cards with pagination. Draft one helpful reply for review. Do not publish or send messages yet.

Then choose a specific result:

> Open the selected saved lead, read the actual thread, and make the draft shorter and more useful. Mention my product only if relevant and allowed, with an honest affiliation disclosure.

After reviewing the text:

> Publish this exact saved comment, verify its own permalink, record the result and close only its matching Redylot tab. Stop if the outcome is uncertain.

For more tasks, use the [complete playbook](docs/PLAYBOOK.md). It covers community research, buying-intent evidence, cards, comments, posts, warmup, DMs, follow-ups, commercial outcomes and editable prompts.

## How actions work

```text
You → OpenCode → local Redylot MCP → Chrome extension/CDP → your Reddit session
                 ↘ local projects, leads, drafts and activity
```

The AI receives context through tools and writes the content. Public posts and comments publish when you instruct the AI; there is no additional Redylot extension approval for those public actions. Votes and private Chat reads/actions retain individual Chrome review. Your AI app may impose its own confirmations. A click is not proof that a submission succeeded: verify the new content and permalink before recording success.

Warmup is a session workflow with chosen limits, not a promise of account safety or unattended growth. DMs are individual reviewed conversations, not bulk outreach. Lead scores are judgments, and revenue is recorded only when you report it. Read and follow each community’s rules, including any ban on promotion or AI-written contributions.

## Update, restart and troubleshoot

Rerun the same setup command to update the durable installed agent, then fully restart all AI clients using the old agent. If npm serves a cached package during an update, request a fresh registry check:

```sh
npx -y --prefer-online @redylot/mcp setup --client opencode --api-key YOUR_REDYLOT_API_KEY
```

After restarting your computer, open Chrome and the local AI client again; the client starts MCP as needed. You do not need to reinstall. Warmup and follow-up dates do not create an always-on service.

For missing tools, a disconnected browser, stale controls, limits or uncertain sends, follow [the diagnosis table](docs/PLAYBOOK.md#diagnose-before-retrying). If the extension says Connected while the current AI session disagrees, check workspace_status, fully quit older clients, rerun setup and restart.

## Data, keys and computers

Workspace records remain under ~/.redylot or your chosen REDYLOT_HOME. Information shared with your AI is processed according to that provider’s policies; license checks contact Redylot’s backend. One license supports up to two computers, with multiple local AI clients on each. Separate computers/workspaces do not automatically sync their records. Manage computer activations in the dashboard.

Do not add .env files, license keys, client configurations, browser tokens, real customer datasets or private Chat content to this repository. This repository contains fictional examples only. [Privacy](https://redylot.com/privacy) · [Terms](https://redylot.com/terms).

## Other AI guides

- [Claude](https://github.com/lakson/claude-reddit-marketing)
- [ChatGPT](https://github.com/lakson/chatgpt-reddit-marketing)
- [Codex](https://github.com/lakson/codex-reddit-marketing)
- [Gemini](https://github.com/lakson/gemini-reddit-marketing)
- [Grok](https://github.com/lakson/grok-reddit-marketing)
- [Cursor](https://github.com/lakson/cursor-reddit-marketing)

## Sources and scope

The Redylot tool examples are checked against its actual workspace schemas. Client installation and skill discovery are based on [MCP documentation](https://opencode.ai/docs/mcp-servers/) and [skill documentation](https://opencode.ai/docs/skills/). Last checked **December 14, 2026**. UI labels and availability can change by version, plan and organization. When a client’s current documentation differs, verify it before changing local settings.

This is a Redylot guide, not an endorsement or official integration guide from Reddit or the named AI provider. Guide and skill files use the [MIT License](LICENSE); Redylot software and access are licensed separately. No customers, revenue, reach or account-safety results are guaranteed.
