<p align="center">
  <img src="assets/banner.svg" alt="rtl-mark" width="100%">
</p>

<p align="center">
  <a href="https://github.com/lalash/rtl-mark/blob/main/LICENSE"><img src="https://img.shields.io/github/license/lalash/rtl-mark?style=for-the-badge&color=6366f1" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Claude_Code-Skill_%2B_Plugin-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code skill and plugin">
  <img src="https://img.shields.io/badge/Unicode-U%2B200F-0891b2?style=for-the-badge" alt="Unicode U+200F">
  <a href="https://github.com/lalash/rtl-mark/stargazers"><img src="https://img.shields.io/github/stars/lalash/rtl-mark?style=for-the-badge&color=f59e0b" alt="GitHub stars"></a>
</p>

<p align="center">
  <b>فارسی</b> &nbsp;·&nbsp; <a href="#english">English</a>
</p>

<h3 align="center" dir="rtl">‏متن فارسی و عربی را در جواب هر هوش مصنوعی، مرتب و راست‌به‌چپ ببینید</h3>

---

## ‏✨ این اسکیل چه کار می‌کند؟

‏وقتی یک خط فارسی با **کلمهٔ انگلیسی یا عدد** شروع شود، خیلی از برنامه‌ها کل خط را چپ‌به‌راست حساب می‌کنند. نتیجه؟ خط چپ‌چین می‌شود و نقطه، پرانتز و علامت سؤال سر جای اشتباه می‌افتند.

‏**rtl-mark** به هوش مصنوعی یاد می‌دهد که اول هر خط از جواب‌های فارسی و عربی یک کاراکتر نامرئی به اسم **RLM** (`U+200F`) بگذارد. این کاراکتر دیده نمی‌شود و جایی نمی‌گیرد. فقط به برنامه می‌گوید: «این خط راست‌به‌چپ است».

<p align="center">
  <img src="assets/demo.svg" alt="مقایسهٔ متن بدون RLM و با RLM" width="100%">
</p>

<table align="center" dir="rtl">
  <tr>
    <td align="center" width="50%">‏🫥 <b>نامرئی</b><br>‏هیچ تغییری در ظاهر متن نمی‌بینید</td>
    <td align="center" width="50%">‏🛡️ <b>امن برای کد</b><br>‏داخل کد، دستور، آدرس و لینک هرگز گذاشته نمی‌شود</td>
  </tr>
  <tr>
    <td align="center">‏🌍 <b>همه‌جا</b><br>‏Claude، ChatGPT، Gemini، Cursor، Codex و...</td>
    <td align="center">‏⚡ <b>نصب یک‌خطی</b><br>‏فقط یک لینک به ایجنت‌تان بدهید</td>
  </tr>
</table>

## ‏🚀 نصب در یک خط

‏این جمله را به ایجنت خود (Claude Code، Codex، Cursor و...) بدهید. خودش بقیهٔ کار را انجام می‌دهد:

```text
Install the rtl-mark skill by following https://raw.githubusercontent.com/lalash/rtl-mark/main/INSTALL.md
```

<a id="chat"></a>

## ‏💬 بدون نصب: فقط در یک چت

‏اگر با یک **چت‌بات معمولی** حرف می‌زنید (مثل ChatGPT، Gemini، DeepSeek یا سایت Claude) و ایجنت ندارید، لازم نیست چیزی نصب کنید:

<ol dir="rtl">
  <li>‏یک چت جدید باز کنید.</li>
  <li>‏متن زیر را کپی کنید (دکمهٔ کپی گوشهٔ کادر) و <b>به‌عنوان اولین پیام</b> بفرستید.</li>
  <li>‏بعد از اینکه جواب «باشه» داد، چت را عادی و به فارسی ادامه دهید.</li>
</ol>

```text
For the rest of this chat: when you reply in Persian (Farsi) or Arabic,
start every paragraph, line and list item with the invisible
RIGHT-TO-LEFT MARK character (Unicode U+200F, RLM), so lines that begin
with an English word or a number still display right-to-left.
In list items and headings, put it right after the Markdown marker
(for example "- " then U+200F), never before the marker.
Never put it inside code blocks, inline code, commands, file paths,
URLs or email addresses. Do not use it in replies written only in English.
If you understand, reply with a short OK in Persian.
```

‏از آن به بعد، ادامهٔ چت این‌طوری می‌شود:

<p align="center">
  <img src="assets/chat.svg" alt="نمونهٔ گفتگو: اول متن دستورالعمل، بعد ادامهٔ چت با جواب‌های راست‌به‌چپ" width="100%">
</p>

> [!TIP]
> ‏این روش فقط برای **همان چت** کار می‌کند. در هر چت جدید باید دوباره متن را بفرستید. در چت‌های خیلی طولانی هم اگر دیدید دیگر رعایت نمی‌کند، متن را یک بار دیگر بفرستید.
> ‏برای اینکه **همیشه** فعال باشد، همین متن را در تنظیمات دائمی چت‌بات بگذارید (بخش بعد).

## ‏📦 نصب دستی

<details>
<summary dir="rtl">‏<b>Claude Code</b>: به‌صورت پلاگین یا فایل اسکیل</summary>
<br>

‏**روش ۱، پلاگین.** این دو دستور را داخل Claude Code تایپ کنید:

```text
/plugin marketplace add lalash/rtl-mark
/plugin install rtl-mark@rtl-mark
```

‏**روش ۲، فایل اسکیل.** در PowerShell (ویندوز):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\rtl-mark" | Out-Null
Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/lalash/rtl-mark/main/skills/rtl-mark/SKILL.md -OutFile "$env:USERPROFILE\.claude\skills\rtl-mark\SKILL.md"
```

‏در macOS یا Linux:

```bash
mkdir -p ~/.claude/skills/rtl-mark
curl -fsSL https://raw.githubusercontent.com/lalash/rtl-mark/main/skills/rtl-mark/SKILL.md -o ~/.claude/skills/rtl-mark/SKILL.md
```

‏اسکیل در **جلسه‌های جدید** فعال می‌شود. برای اجرای دستی، `/rtl-mark` را تایپ کنید.

</details>

<details>
<summary dir="rtl">‏<b>سایت و اپ Claude</b> (claude.ai)</summary>
<br>

- ‏**به‌صورت اسکیل:** پوشهٔ [`skills/rtl-mark`](skills/rtl-mark) را zip کنید و در **Settings → Capabilities → Skills** آپلود کنید.
- ‏**برای اینکه همیشه فعال باشد:** متن [`custom-instructions.txt`](custom-instructions.txt) را در **Settings → Your Claude → Instructions** بچسبانید.

</details>

<details>
<summary dir="rtl">‏<b>ChatGPT، Gemini، Codex، Cursor</b> و بقیه</summary>
<br>

‏این‌ها اسکیل ندارند. متن [`custom-instructions.txt`](custom-instructions.txt) را در بخش دستورالعمل دائمی‌شان بچسبانید:

<table dir="rtl">
  <tr><th>‏سرویس</th><th>‏کجا بچسبانم؟</th></tr>
  <tr><td>‏<b>ChatGPT</b></td><td dir="ltr">Settings → Personalization → Custom instructions</td></tr>
  <tr><td>‏<b>Gemini</b></td><td dir="ltr">Settings → Saved info</td></tr>
  <tr><td>‏<b>Codex CLI</b></td><td>‏آخر فایل <code>~/.codex/AGENTS.md</code></td></tr>
  <tr><td>‏<b>Gemini CLI</b></td><td>‏آخر فایل <code>~/.gemini/GEMINI.md</code></td></tr>
  <tr><td>‏<b>Cursor</b></td><td dir="ltr">Settings → Rules → User Rules</td></tr>
</table>

</details>

## ‏✅ از کجا بفهمم کار می‌کند؟

<ol dir="rtl">
  <li>‏به فارسی سؤالی بپرسید که جوابش کلمهٔ انگلیسی داشته باشد.</li>
  <li>‏متن جواب را کپی کنید و در یک سایت <b>Unicode inspector</b> بچسبانید.</li>
  <li>‏باید <code>U+200F</code> را اول هر خط ببینید.</li>
</ol>

> [!NOTE]
> ‏هوش مصنوعی‌های غیر از Claude ممکن است این کاراکتر نامرئی را گاهی جا بیندازند.

<a id="deepseek"></a>

## ‏🧩 DeepSeek و سایت‌هایی که باز هم چپ‌چین نشان می‌دهند

‏بعضی سایت‌ها، مثل **DeepSeek**، کل جواب را از قبل «چپ‌به‌راست» تعیین می‌کنند. در این سایت‌ها هوش مصنوعی RLM را درست می‌گذارد، ولی سایت به آن توجه نمی‌کند. نتیجه این است که خط‌ها باز هم چپ‌چین می‌مانند و نقطه سر جای اشتباه می‌افتد.

‏**چطور بفهمم مشکل از سایت است؟** متن جواب را کپی کنید و در یک Unicode inspector بچسبانید. اگر `U+200F` اول خط‌ها بود ولی صفحه هنوز چپ‌چین بود، مشکل از خود سایت است، نه از هوش مصنوعی.

‏**راه‌حل:** افزونهٔ مرورگر [**Stylus**](https://github.com/openstyles/stylus) با یک کد CSS کوچک. این کد به مرورگر می‌گوید جهت هر خط را از روی اولین حرفش تشخیص بدهد.

<details open>
<summary dir="rtl">‏<b>روش ۱، نصب سریع</b></summary>
<br>

<ol dir="rtl">
  <li>‏افزونهٔ <b>Stylus</b> را از فروشگاه افزونه‌های Chrome، Edge یا Firefox نصب کنید.</li>
  <li>‏این لینک را باز کنید: <a href="https://raw.githubusercontent.com/lalash/rtl-mark/main/userstyles/rtl-auto.user.css"><code>rtl-auto.user.css</code></a></li>
  <li>‏Stylus صفحهٔ نصب را باز می‌کند. دکمهٔ <b>Install</b> را بزنید.</li>
  <li>‏صفحهٔ DeepSeek را رفرش کنید.</li>
</ol>

</details>

<details>
<summary dir="rtl">‏<b>روش ۲، دستی</b></summary>
<br>

<ol dir="rtl">
  <li>‏افزونهٔ <b>Stylus</b> را نصب کنید.</li>
  <li>‏سایت <code>chat.deepseek.com</code> را باز کنید، روی آیکون Stylus بزنید و <b>Write style for: chat.deepseek.com</b> را انتخاب کنید.</li>
  <li>‏این کد را بچسبانید و ذخیره کنید، بعد صفحه را رفرش کنید:</li>
</ol>

```css
p, li, h1, h2, h3, h4, h5, h6, blockquote, td, th {
  unicode-bidi: plaintext;
  text-align: start;
}
```

</details>

> [!TIP]
> ‏یک مزیت دیگر هم دارد: خط‌های فارسی‌ای که با حرف فارسی شروع می‌شوند، حتی بدون RLM هم درست راست‌چین می‌شوند. خط‌های کاملاً انگلیسی هم چپ‌چین می‌مانند.
> ‏اگر سایت دیگری هم همین مشکل را داشت، در روش ۲ به‌جای DeepSeek آدرس همان سایت را انتخاب کنید.

## ‏🗂️ فایل‌های مخزن

<table dir="rtl">
  <tr><th>‏فایل</th><th>‏کاربرد</th></tr>
  <tr><td dir="ltr"><a href="skills/rtl-mark/SKILL.md"><code>skills/rtl-mark/SKILL.md</code></a></td><td>‏خود اسکیل</td></tr>
  <tr><td dir="ltr"><a href="custom-instructions.txt"><code>custom-instructions.txt</code></a></td><td>‏متن کوتاه برای ChatGPT، Gemini و بقیه</td></tr>
  <tr><td dir="ltr"><a href="INSTALL.md"><code>INSTALL.md</code></a></td><td>‏راهنمای نصب برای ایجنت‌ها</td></tr>
  <tr><td dir="ltr"><a href="userstyles/rtl-auto.user.css"><code>userstyles/rtl-auto.user.css</code></a></td><td>‏کد Stylus برای DeepSeek</td></tr>
  <tr><td dir="ltr"><a href=".claude-plugin"><code>.claude-plugin/</code></a></td><td>‏تنظیمات پلاگین Claude Code</td></tr>
</table>

---

<a id="english"></a>

## 🇬🇧 English

**rtl-mark** makes an AI assistant put the invisible RIGHT-TO-LEFT MARK (`U+200F`) at the start of every line of Persian (Farsi) or Arabic replies, so lines that begin with an English word or a number still display right-to-left, with punctuation in the right place. It never puts the mark inside code, commands, paths or URLs.

**Install with an agent.** Give your coding agent this one line:

```text
Install the rtl-mark skill by following https://raw.githubusercontent.com/lalash/rtl-mark/main/INSTALL.md
```

**Install by hand.**

| Where | How |
|---|---|
| Claude Code (plugin) | `/plugin marketplace add lalash/rtl-mark` then `/plugin install rtl-mark@rtl-mark` |
| Claude Code (skill file) | Download [`SKILL.md`](skills/rtl-mark/SKILL.md) to `~/.claude/skills/rtl-mark/SKILL.md` |
| Claude.ai | Upload a zip of `skills/rtl-mark` under Settings → Capabilities → Skills |
| ChatGPT, Gemini, Codex, Cursor… | Paste [`custom-instructions.txt`](custom-instructions.txt) into their custom instructions |

**Just chatting, no agent?** Send the instruction block from the [💬 section](#chat) as the first message of a new chat, then keep chatting as usual. It lasts for that chat only.

**Still left-aligned on DeepSeek?** Some chat sites force every reply left-to-right and ignore the mark. Install the [Stylus](https://github.com/openstyles/stylus) browser extension, then open [`rtl-auto.user.css`](https://raw.githubusercontent.com/lalash/rtl-mark/main/userstyles/rtl-auto.user.css) and click Install. It makes each paragraph take its direction from its first letter (see the [🧩 section](#deepseek)).

> [!TIP]
> Download the files instead of retyping them: the skill contains invisible `U+200F` characters.

---

<p align="center" dir="rtl">
  ‏اگر به دردتان خورد، با یک ⭐ حمایت کنید
  <br>
  <sub>MIT License · made for Persian &amp; Arabic speakers</sub>
</p>
