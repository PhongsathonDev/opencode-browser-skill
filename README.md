# opencode-browser-skill

Agent skill (`SKILL.md`) for **OpenCode Browser (`browse`)** — automating the user's real Chrome-family browser via a local relay (`127.0.0.1:19988`), a Chrome extension, MCP tools, or the `browse` CLI.

Compatible with **OpenCode**, **Antigravity**, **Gemini CLI**, and other coding agents that load skills from `~/.agents/skills/`.

## What This Skill Covers

- **State-first routing:** Checks whether `browse` MCP tools or the `browse` binary are already installed and paired before running setup.
- **Non-blocking installation & registration:** Installs the `browse` binary and registers MCP configs for `opencode`, `antigravity`, and `gemini`.
- **Safe Chrome pairing:** Runs `browse pair --wait-seconds 300` in the background so the `XXXX-XXXX` pairing code is surfaced immediately without blocking the shell.
- **Browser automation loop:** Enforces `inspect -> act -> verify -> close` via MCP (`execute`, `navigate`, `snapshot`, `click`, `fill`, `tabs`, `status`) or CLI.
- **Human handoff rules:** Hands off login, 2FA, and CAPTCHA gates to the user instead of retrying or bypassing.

## Install the Skill

### Windows (PowerShell)

```powershell
git clone https://github.com/PhongsathonDev/opencode-browser-skill.git "$env:USERPROFILE\.agents\skills\opencode-browser"
```

### macOS / Linux

```bash
git clone https://github.com/PhongsathonDev/opencode-browser-skill.git ~/.agents/skills/opencode-browser
```

Or copy [`SKILL.md`](SKILL.md) directly into:

- Windows: `%USERPROFILE%\.agents\skills\opencode-browser\SKILL.md`
- macOS / Linux: `~/.agents/skills/opencode-browser/SKILL.md`

## Install `browse` CLI & Chrome Extension

If `browse` is not yet installed on the target machine:

1. **Install the binary**
   - Windows (PowerShell):
     ```powershell
     irm https://opencode.ai/browse/install.ps1 | iex
     ```
   - macOS / Linux:
     ```bash
     curl -fsSL https://opencode.ai/browse/install | bash
     ```
2. **Register agents (non-interactive)**
   ```powershell
   & "$env:USERPROFILE\.local\bin\browse.exe" install -y --no-wait
   ```
   Or target specific agents:
   ```powershell
   & "$env:USERPROFILE\.local\bin\browse.exe" install -a opencode antigravity gemini --no-wait
   ```
3. **Install & pair the Chrome extension**
   - Chrome Web Store: [browse extension](https://chromewebstore.google.com/detail/mfnicocicmmlkpjnaffgihfjhdgjkdjg)
   - Run `browse pair --wait-seconds 300`, then enter the `XXXX-XXXX` code in **Extensions → browse → Options → Pair with a code → Connect**.

## Repository Structure

```text
.
├── README.md   # Setup and reference documentation
└── SKILL.md    # Agent skill definition (name: opencode-browser)
```

## Related

- [`SKILL.md`](SKILL.md) — Full decision table, MCP/CLI command examples, and guardrails read by the agent.
