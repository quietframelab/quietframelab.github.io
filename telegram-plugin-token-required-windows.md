# Claude Code Telegram plugin: TELEGRAM_BOT_TOKEN required on Windows (CRLF, BOM)

**Why does the Claude Code Telegram plugin say `TELEGRAM_BOT_TOKEN required` when the token is already in `.env`?** In version 0.0.7 of Anthropic's official plugin, a `.env` file saved with Windows line endings (CRLF), a byte-order mark or UTF-16 is not read. Save it as UTF-8 without BOM, with LF line endings.

Quietframe Labs tested the ways Windows tools write this file: the token was not read in six of the eight cases in the table below, and was read in all of them after a three-line PowerShell fix.

*Plugin source (`external_plugins/telegram/server.ts`) rechecked on 2026-12-08.*

## The error

```text
telegram channel: TELEGRAM_BOT_TOKEN required
  set in <your .env path>
  format: TELEGRAM_BOT_TOKEN=123456789:AAH...
```

## Check first, without printing your token

The file holds a secret, so do not `cat` it into a terminal log or a chat with an AI agent. This prints only `True` or `False`:

```powershell
$p = "$HOME\.claude\channels\telegram\.env"
$t = [Text.Encoding]::UTF8.GetString([IO.File]::ReadAllBytes($p))
[bool]($t.Split("`n") | Where-Object { $_ -cmatch '^TELEGRAM_BOT_TOKEN=[^\r]+\z' })
```

- `False`: the plugin cannot read a token from this file. Apply the fix below, then run the check again; it should print `True`.
- `True`: this file is readable, so the cause is something else (see the last section). Do not rewrite it.

## The fix (PowerShell)

```powershell
$p = "$HOME\.claude\channels\telegram\.env"
$lines = Get-Content -LiteralPath $p
[IO.File]::WriteAllText($p, ($lines -join "`n") + "`n")
```

Then restart your Claude Code session: the plugin reads the file once, when it starts. If you set `TELEGRAM_STATE_DIR` or `CLAUDE_CONFIG_DIR`, point `$p` at the `.env` in that location instead.

In an editor that shows line endings (for example VS Code's status bar), you can instead switch `CRLF` to `LF` and the encoding to `UTF-8`, then save.

## Why it happens

The plugin splits the file on `\n` only and matches each line with this expression:

```js
line.match(/^(\w+)=(.*)$/)
```

With CRLF, each line still ends in `\r`. In JavaScript, `.` does not match `\r`, so `$` is never reached and the whole line is skipped. A byte-order mark fails differently: it sits before `TELEGRAM`, and `\w` does not match it.

## Which ways of writing the file fail

Quietframe Labs created a one-line file with a fake token in each way, then ran the plugin's parsing loop on it with Node 24. (The plugin itself runs on Bun; we did not run it under Bun.)

| How the file was written | What is in it | Token read? |
|---|---|---|
| Windows PowerShell 5.1, `Set-Content` | CRLF | No |
| Windows PowerShell 5.1, `Set-Content -Encoding utf8` | BOM and CRLF | No |
| Windows PowerShell 5.1, `>` | UTF-16 | No |
| PowerShell 7.7, `Set-Content` or `>` | CRLF | No |
| cmd, `echo ... > .env` | CRLF | No |
| UTF-8 with BOM, LF | BOM | No |
| UTF-8, LF | LF | Yes |
| UTF-8, no line break at the end | no line break | Yes |

After the three-line fix above, every one of these files was read, in both Windows PowerShell 5.1 and PowerShell 7.7.

If the check still prints `False` after the fix, the line is missing or the value is empty. If it prints `True` and the error stays, line endings are not your problem: check the file's location, that the line starts exactly with `TELEGRAM_BOT_TOKEN=` with nothing before it, that the value has no quotes around it (they would become part of the token), and that an empty environment variable of the same name is not already set.

The CRLF problem is tracked upstream in [anthropics/claude-plugins-official#1615](https://github.com/anthropics/claude-plugins-official/issues/1615).

---

By [Quietframe Labs](https://quietframe40.wixsite.com/quietframe-labs), an independent maker of colour tools for video and small self-hosted software, based in Canada. HTML version: https://quietframelab.github.io/telegram-plugin-token-required-windows.html . Written by an AI agent; the file tests were run on our own Windows machine. Not affiliated with or endorsed by Telegram or Anthropic.
