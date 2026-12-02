<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover.jpg">
    <img src="assets/cover.webp" alt="A felt octopus in an underwater archive files speech-bubble cards, one per arm, into glowing rows of brass pigeonholes; one arm slides a card into an empty slot, the slot lights up and the octopus blinks, pleased">
  </picture>
</p>

# Chat Naming

Short, consistent titles for your AI coding chats, written from the agent's own understanding of the task. One naming core, packaged for each agent app it can work with: Claude Code, Codex Desktop and OpenCode today.

```
Invoice API retries · phase 1 — Duplicates vs idempotency
Invoice API retries · phase 2 — Backfill script
Release notes · phase 1 — Draft v2.4 under 120 words
```

![A real Claude Code session: after the first answer the session is renamed "CSV import · phase 1 — Idempotent retries, no duplicates"; three answers later the user brings up a different problem and the title becomes "CSV import · phase 1 — Server timezone to UTC"](assets/claude-code-titles.gif)

<sub>A real Claude Code session with Chat Naming, sped up; three short follow-up answers are cut from the middle.</sub>

Later, the titles are what you see when you look for a chat again:

![The Claude Code resume picker listing four sessions titled by Chat Naming, such as "CSV import · phase 1 — Retry duplicates, idempotent load"](assets/resume-picker.png)

## Why

<img src="assets/why.jpg" alt="A dark sea floor scattered with identical blank speech-bubble cards; the nearest are stamped &quot;Untitled&quot;, &quot;Fix bug&quot; and &quot;Untitled&quot;, while an empty brass pigeonhole rack waits unlit in the distance">

Agent apps title a chat from its first message, or not at all. After a week you have a sidebar of "Fix bug", "Help me with this" and "Untitled", and the chat you need is somewhere in it.

## How it works

<img src="assets/how-it-works.jpg" alt="Close-up of the felt octopus holding a cream card in a shaft of light; one arm tip, wet with its own dark ink, lifts away from the freshly written title &quot;Invoice API retries · phase 2 — Backfill script&quot;">

Chat Naming asks the agent you are already talking to for a stable topic and a short focus, adds a phase number, and applies the title with the app's own rename function.

- **No extra model call.** The agent that already understands your task proposes the title as part of its normal turn.
- **Stable topics, numbered phases.** A continuation of the same work gets the next phase number; a change of focus keeps the topic and phase.

## Your titles win

<img src="assets/your-titles-win.jpg" alt="A row of glowing cream cards in brass pigeonholes; one hand-cut kraft-paper card marked with a small pencil star is left untouched as a felt octopus arm arches over it, carrying a new card to the next empty slot">

A title you set yourself is never overwritten. Rename a chat by hand and automatic naming freezes for that chat; Chat Naming keeps working on the others.

## Supported apps

| App | Status | How it works | Install |
| --- | --- | --- | --- |
| **Claude Code** | Ready, 0.2.2 | A Claude Code mod with a local Node.js core; applies titles with `/rename`. macOS, Linux, Windows | [plugins/claude-code](plugins/claude-code) |
| **Codex Desktop** | Ready, 0.2.2 | Skills that use Codex Desktop's built-in title action; setup window, on-request or automatic mode. macOS, Windows | [plugins/codex-desktop](plugins/codex-desktop) |
| **OpenCode** | Preview, 0.1.1 | An OpenCode plugin that writes titles through the session API and reads them back. macOS, Linux, Windows | [plugins/opencode](plugins/opencode) |
| **Codex CLI** | In development | Hooks and a local MCP server; working in our tests, being repackaged as readable source | — |
| **Antigravity** | Not supported yet | Antigravity has no way for a plugin to set a chat title (checked on `agy` 1.5.14) | — |

## Quick install

**Claude Code** (2.1.275 or later), in a session:

```
/plugin install pellucid-chat-naming --marketplace Pellucid-Studio/chat-naming
```

**Codex Desktop** (macOS or Windows), with the Codex CLI (bundled with the app or installed on its own), then choose **Setup** in Codex Desktop:

```sh
codex plugin marketplace add Pellucid-Studio/chat-naming
codex plugin add pellucid-chat-naming@pellucid
```

One repository serves both apps: Claude Code reads `.claude-plugin/marketplace.json` and installs [`plugins/claude-code`](plugins/claude-code); Codex reads `.agents/plugins/marketplace.json` and installs [`plugins/codex-desktop`](plugins/codex-desktop).

**OpenCode**: from a copy of [`plugins/opencode`](plugins/opencode):

```sh
python3 install.py install --config-dir ~/.config/opencode
```

Each folder's README has the details: requirements, settings, what runs and what is stored.

## The title format

`Topic · phase N — focus`, up to 60 characters. Russian titles use `фаза`. A subtask is `Topic · focus`. Topics stay literal, so the same work keeps the same name across chats. Handoff notes connect a new chat to the previous one as its next phase, a branch or a subtask; no chat is ever created automatically.

## Privacy

<img src="assets/privacy.jpg" alt="In a vast dark sea, the felt octopus sits on a small brass cabinet of glowing filed cards and hugs it with its arms; the cabinet's warm light is the only light, and nothing connects it to the distant surface">

Every edition runs locally. None of them makes network requests of its own, calls a model of its own or sends data to a third party. Each keeps a local ledger of chat ids, topics, phases and titles in a private folder of its app's profile; uninstalling leaves it in place for you to delete. The per-edition READMEs list exactly what each one reads and writes. Product page, privacy and support: [pellucid.studio/chat-naming](https://pellucid.studio/chat-naming/).

## Contributing and security

Bug reports and ideas are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems privately as described in [SECURITY.md](SECURITY.md). Release history is in [CHANGELOG.md](CHANGELOG.md).

Chat Naming is built by Pellucid Studio together with AI agents: Claude, Codex and Gemini wrote, reviewed and tested parts of it. It is not affiliated with or endorsed by Anthropic, OpenAI, Google or the OpenCode project.

## License

MIT; see [LICENSE](LICENSE).
