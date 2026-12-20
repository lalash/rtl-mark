# rtl-mark

‏اسکیلی برای هوش مصنوعی‌ها که اول هر خط از جواب‌های **فارسی** و **عربی** یک کاراکتر نامرئی **RLM** (U+200F، Right-to-Left Mark) می‌گذارد. با این کار، خط‌هایی که با کلمهٔ انگلیسی یا عدد شروع می‌شوند هم درست و راست‌به‌چپ نمایش داده می‌شوند.

*An AI skill that starts every line of Persian or Arabic replies with the invisible RIGHT-TO-LEFT MARK (U+200F), so mixed English/RTL text displays correctly. [English below](#english).*

## ‏سریع‌ترین راه: نصب با ایجنت

‏این جمله را به ایجنت خود (Claude Code، Codex، Cursor و...) بدهید:

```text
Install the rtl-mark skill by following https://raw.githubusercontent.com/lalash/rtl-mark/main/INSTALL.md
```

‏ایجنت خودش تشخیص می‌دهد کدام روش نصب برایش مناسب است و اسکیل را نصب می‌کند.

## ‏مشکل چیست؟

‏وقتی یک خط فارسی با کلمهٔ انگلیسی شروع شود، خیلی از برنامه‌ها کل خط را چپ‌به‌راست حساب می‌کنند. نتیجه این است که خط چپ‌چین می‌شود و نقطه، پرانتز یا علامت سؤال سر جای اشتباه می‌افتد.

| ‏بدون RLM | ‏با RLM |
|---|---|
| `Windows 11 سیستم‌عامل جدید است.` ← ممکن است چپ‌چین و به‌هم‌ریخته شود | ‏`Windows 11 سیستم‌عامل جدید است.` ← راست‌چین و مرتب |

‏کاراکتر RLM دیده نمی‌شود و جایی هم نمی‌گیرد. فقط به برنامه می‌گوید «این خط راست‌به‌چپ است».

## ‏نصب دستی

### Claude Code

‏روش ۱، به‌صورت پلاگین. این دو دستور را داخل Claude Code تایپ کنید:

```text
/plugin marketplace add lalash/rtl-mark
/plugin install rtl-mark@rtl-mark
```

‏روش ۲، کپی مستقیم فایل. در PowerShell (ویندوز):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\rtl-mark" | Out-Null
Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/lalash/rtl-mark/main/skills/rtl-mark/SKILL.md -OutFile "$env:USERPROFILE\.claude\skills\rtl-mark\SKILL.md"
```

‏در macOS یا Linux:

```bash
mkdir -p ~/.claude/skills/rtl-mark
curl -fsSL https://raw.githubusercontent.com/lalash/rtl-mark/main/skills/rtl-mark/SKILL.md -o ~/.claude/skills/rtl-mark/SKILL.md
```

‏اسکیل در **جلسه‌های جدید** فعال می‌شود. برای اجرای دستی هم می‌توانید `/rtl-mark` را تایپ کنید.

### ‏سایت و اپ Claude

‏- **به‌صورت اسکیل:** پوشهٔ `skills/rtl-mark` را zip کنید و در Settings ← Capabilities ← Skills آپلود کنید.
‏- **برای اینکه همیشه فعال باشد:** متن [`custom-instructions.txt`](custom-instructions.txt) را در Settings ← Your Claude ← Instructions بچسبانید.

### ‏ChatGPT، Gemini و بقیه

‏این سرویس‌ها اسکیل ندارند. متن [`custom-instructions.txt`](custom-instructions.txt) را در بخش دستورالعمل دائمی‌شان بچسبانید:

‏- **ChatGPT:** Settings ← Personalization ← Custom instructions
‏- **Gemini:** Settings ← Saved info
‏- **Codex CLI:** آخر فایل `~/.codex/AGENTS.md`
‏- **Gemini CLI:** آخر فایل `~/.gemini/GEMINI.md`
‏- **Cursor:** Settings ← Rules ← User Rules

## ‏چطور مطمئن شوم کار می‌کند؟

‏به فارسی سؤالی بپرسید که جوابش کلمهٔ انگلیسی داشته باشد. متن جواب را کپی کنید و در یک سایت Unicode inspector بچسبانید. باید `U+200F` را اول هر خط ببینید.

‏هوش مصنوعی‌های غیر از Claude ممکن است این کاراکتر نامرئی را گاهی جا بیندازند.

## ‏فایل‌ها

| ‏فایل | ‏کاربرد |
|---|---|
| [`skills/rtl-mark/SKILL.md`](skills/rtl-mark/SKILL.md) | ‏خود اسکیل |
| [`custom-instructions.txt`](custom-instructions.txt) | ‏متن کوتاه برای ChatGPT، Gemini و بقیه |
| [`INSTALL.md`](INSTALL.md) | ‏راهنمای نصب برای ایجنت‌ها |
| [`.claude-plugin/`](.claude-plugin) | ‏تنظیمات پلاگین Claude Code |

---

## English

**rtl-mark** makes an AI assistant put the invisible RIGHT-TO-LEFT MARK (U+200F) at the start of every line of Persian (Farsi) or Arabic replies, so lines that begin with an English word or a number still display right-to-left. It never puts the mark inside code, commands, paths or URLs.

### Install with an agent

Give your coding agent this one line:

```text
Install the rtl-mark skill by following https://raw.githubusercontent.com/lalash/rtl-mark/main/INSTALL.md
```

### Install by hand

- **Claude Code (plugin):** `/plugin marketplace add lalash/rtl-mark`, then `/plugin install rtl-mark@rtl-mark`
- **Claude Code (skill file):** download [`skills/rtl-mark/SKILL.md`](skills/rtl-mark/SKILL.md) to `~/.claude/skills/rtl-mark/SKILL.md`
- **Claude.ai:** zip `skills/rtl-mark` and upload it under Settings → Capabilities → Skills, or paste [`custom-instructions.txt`](custom-instructions.txt) into Settings → Your Claude → Instructions
- **ChatGPT, Gemini, Codex CLI, Gemini CLI, Cursor:** paste [`custom-instructions.txt`](custom-instructions.txt) into their custom instructions or global rules file

Download files rather than retyping them: the skill contains invisible U+200F characters.

## License

MIT
