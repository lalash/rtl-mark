# Install rtl-mark (instructions for AI agents)

You are an AI agent and the user asked you to install the **rtl-mark** skill.
It makes the assistant start every line of Persian (Farsi) or Arabic replies with the invisible RIGHT-TO-LEFT MARK (U+200F).

Repository: https://github.com/lalash/rtl-mark
Skill file (raw): https://raw.githubusercontent.com/lalash/rtl-mark/main/skills/rtl-mark/SKILL.md

Pick the section that matches the agent you are. Download files byte-for-byte (do not retype them): the skill contains invisible U+200F characters that retyping would lose.

## Claude Code

Install it as a personal skill.

macOS / Linux / Git Bash:

```bash
mkdir -p ~/.claude/skills/rtl-mark
curl -fsSL https://raw.githubusercontent.com/lalash/rtl-mark/main/skills/rtl-mark/SKILL.md -o ~/.claude/skills/rtl-mark/SKILL.md
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\rtl-mark" | Out-Null
Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/lalash/rtl-mark/main/skills/rtl-mark/SKILL.md -OutFile "$env:USERPROFILE\.claude\skills\rtl-mark\SKILL.md"
```

If `~/.claude/skills/rtl-mark` already exists, tell the user and ask before overwriting it.

Alternative (as a plugin), the user types these in Claude Code:

```text
/plugin marketplace add lalash/rtl-mark
/plugin install rtl-mark@rtl-mark
```

## Other agents that support Agent Skills (SKILL.md)

Download the same `SKILL.md` into `<your skills folder>/rtl-mark/SKILL.md`, using the agent's own personal skills folder.

## Agents without skills (Codex CLI, Gemini CLI, Cursor, and others)

Append the text of
https://raw.githubusercontent.com/lalash/rtl-mark/main/custom-instructions.txt
to the agent's global instructions file, for example:

- Codex CLI: `~/.codex/AGENTS.md`
- Gemini CLI: `~/.gemini/GEMINI.md`
- Cursor: Settings → Rules → User Rules

Do not replace what is already in that file; add the text at the end.

## Chat apps (ChatGPT, Gemini, Claude.ai)

You cannot install this yourself. Tell the user to paste the text of `custom-instructions.txt` into:

- Claude.ai: Settings → Your Claude → Instructions (or upload the skill as a zip under Settings → Capabilities → Skills)
- ChatGPT: Settings → Personalization → Custom instructions
- Gemini: Settings → Saved info

## Verify

1. Check that the installed `SKILL.md` contains the character U+200F at least once (if it does not, it was retyped instead of downloaded: download it again).
2. Tell the user the skill loads in **new** sessions, and that they can test it by asking a question in Persian and copying the reply into a Unicode inspector.
