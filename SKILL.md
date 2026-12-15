---
name: opencode-browser
description: Use when opening websites, automating Chrome, or checking and setting up opencode browser (browse), including when the browse CLI, MCP server, or Chrome extension pairing is missing or disconnected.
---

# OpenCode Browser (`browse`)

## Overview

`opencode browser` (`browse`) drives the user's real Chrome-family browser through a local relay (`127.0.0.1:19988`), a Chrome extension, and either MCP tools or the `browse` CLI. Check state first: use it directly when already installed and paired, or run only the missing setup steps.

## Decision Flow

| Current State | Action |
|---|---|
| `browse` MCP loaded & `status` returns `connected: true` | **Use MCP directly** (skip install/setup) |
| `browse` MCP loaded & `pairingState: "paired-offline"` | Re-check `status` once; if it flips to `unpaired`, go to **Pair Chrome**; if still `paired-offline`, tell the user `nextStep` (open the paired Chrome profile with the extension enabled) or run **Pair Chrome** for a new profile |
| `browse` MCP loaded & `pairingState: "unpaired"` | Go to **Pair Chrome** |
| No `browse` MCP tools & binary missing (`~/.local/bin/browse.exe` / `~/.local/bin/browse`) | Run **Install & Register**, then check `<bin> status --json` |
| No `browse` MCP tools & binary exists | Run `<bin> status --json`; register agents if missing, **Pair Chrome** if disconnected, else **Use CLI** |

**Full binary path (never rely on `PATH` in the current shell):**
- Windows: `& "$env:USERPROFILE\.local\bin\browse.exe"`
- macOS / Linux: `~/.local/bin/browse`

---

## 1. Install & Register (Only If Missing)

1. Run the official installer:
   - **Windows (PowerShell):** `irm https://opencode.ai/browse/install.ps1 | iex`
   - **macOS / Linux:** `curl -fsSL https://opencode.ai/browse/install | bash`
2. Register detected agents (OpenCode, Antigravity, Gemini CLI, etc.) non-interactively without blocking:
   ```powershell
   & "$env:USERPROFILE\.local\bin\browse.exe" install -y --no-wait
   ```
   *(Or target specific agents: `install -a opencode antigravity gemini --no-wait`.)*
3. Newly written MCP configs take effect in **new** sessions. In the **current** session, continue with the CLI binary path.

---

## 2. Pair Chrome (Only If Disconnected / Unpaired)

**CRITICAL:** Never run `browse pair` synchronously in a foreground shell call—it blocks waiting for Chrome and hides the pairing code.

1. Confirm the binary exists at its full path, then launch `pair` **in the background** (e.g. `WaitMsBeforeAsync: 3000`):
   ```powershell
   & "$env:USERPROFILE\.local\bin\browse.exe" pair --wait-seconds 300
   ```
   *(If `Pairing code:` has not appeared in the initial background output, check the background task log before replying.)*
2. Send the printed `Pairing code: XXXX-XXXX` to the user immediately with:
   - Extension install link (if needed): `https://chromewebstore.google.com/detail/mfnicocicmmlkpjnaffgihfjhdgjkdjg`
   - Where to enter it: **Extensions → browse → Options → Pair with a code → Connect** (or the open `Connect your agent` page).
3. Wait for the background `pair` task to exit (`✓ Paired Chrome on this computer.`), then verify `status` shows `"connected": true`.

---

## 3. Use `browse`

Follow one loop: **inspect → act → verify → close**. Leave the tab open with `keepOpen` only when the user asked to open a page for themselves.

### Via MCP (when loaded)

Read `<appDataDir>/mcp/browse/instructions.md` and tool schemas (`execute.json`, `tabs.json`, `status.json`) if lazy-loaded.

- **Open a page for the user to keep & read:** call `tabs` (`{ "action": "new", "url": "https://example.com", "keepOpen": true }`) or `browse.tabs(...)` inside `execute`. Do not close it.
- **Inspect / automate (`execute` mode, Antigravity):** omit `tab` so `page.goto()` opens a new background tab, use `waitUntil: "settle"` for dynamic SPAs (`"load"` for static pages), inspect with `snapshot()`, act with `ref()`, verify, and close in `finally`:
  ```javascript
  await page.goto("https://example.com", { waitUntil: "load" });
  try {
    const snap = await snapshot();
    const heading = await page.locator("h1").first().textContent();
    return { url: page.url(), heading: heading?.trim(), snap };
  } finally {
    await page.close();
  }
  ```
- **Plain tool mode (OpenCode default):** `navigate` → `snapshot` → `click` / `fill` → `tabs` (`action: "close"`).

### Via CLI (when MCP is not loaded in this session)

```powershell
$browse = "$env:USERPROFILE\.local\bin\browse.exe"
$res = & $browse navigate https://example.com --waitUntil settle | ConvertFrom-Json   # add --keepOpen to leave open for user
& $browse snapshot --tab $res.tab
& $browse eval "document.querySelector('h1')?.textContent?.trim()" --tab $res.tab
& $browse tabs close --tab $res.tab                                                  # omit if user asked to leave it open
```

---

## Common Mistakes & Red Flags

| Mistake / Rationalization | Required Behavior |
|---|---|
| Guessing `npm install -g opencode-browser` | Use `irm https://opencode.ai/browse/install.ps1 \| iex` (Windows) or `curl -fsSL https://opencode.ai/browse/install \| bash` (POSIX). |
| Falling back to `curl`, `Invoke-RestMethod`, or `search_web` under time pressure | Never substitute HTTP scraping/search for browser tasks covered by this skill—install/pair `browse` or report `nextStep` to the user. |
| Running `browse pair` synchronously | Always background `browse pair` so you can immediately send the `XXXX-XXXX` code to the user. |
| Retry-looping `navigate` / `execute` when disconnected | Check `status` (`nextStep`) once and guide the user through reconnecting or pairing. |
| Solving CAPTCHA / 2FA / login gates yourself | Call `handoff("...")` (MCP) or ask the user to complete it in Chrome. |
| Leaving agent tabs open after scraping/checking | Close tabs you opened (`await page.close()` or `tabs close`), unless the user asked to open the page for viewing. |
