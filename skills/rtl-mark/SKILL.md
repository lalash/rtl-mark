---
name: rtl-mark
description: Put the invisible RIGHT-TO-LEFT MARK (RLM, U+200F) at the start of every line of a reply written in Persian (Farsi), Arabic or another right-to-left language, so lines that begin with an English word, a number or punctuation still display right-to-left. Use for every Persian or Arabic reply, and whenever the user mentions RLM or U+200F.
---

# RTL mark (U+200F) in right-to-left replies

## What to do

When a reply is written in Persian, Arabic or another right-to-left language:

1. Begin **every paragraph, every line and every list item** with the character U+200F (RIGHT-TO-LEFT MARK). It is invisible.
2. In a list item or heading, put it right after the Markdown marker, never before it (a mark before `-` or `1.` stops the line from being a list): `- ‏متن`, `## ‏عنوان`, `1. ‏متن`.
3. If a line ends with an English word or a number followed by punctuation (`.` `!` `?` `)`), you may also put U+200F just before that final punctuation, so it stays at the end of the sentence.

## Where NOT to put it

- Inside code blocks, inline code, shell commands, file paths, URLs, email addresses, or anything the user will copy and run. An invisible character there breaks it.
- In replies written entirely in a left-to-right language (for example English only).

## Example

The character between the quotes is U+200F: "‏"

Correct (each line starts with the invisible mark):

```text
‏Windows 11 سیستم‌عامل جدید مایکروسافت است.
‏- DisplayPort و HDMI دو نوع پورت تصویر هستند.
```

(The example sits in a text block only so it can be shown here; in a real reply the lines are ordinary text.)

## Check

Before sending, make sure no line of right-to-left text starts without the mark, and that no code, command or link contains it.
