---
name: configure
description: Set up the Feishu channel — save the app credentials (App ID + App Secret) and review access policy. Use when the user pastes Feishu/Lark app credentials, asks to configure Feishu, asks "how do I set this up" or "who can reach me", or wants to check channel status.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Bash(ls *)
  - Bash(mkdir *)
  - Bash(echo *)
  - Bash(chmod *)
---

# /feishu:configure — Feishu Channel Setup

Writes the app credentials to `<state-dir>/.env` and orients the user on
access policy. The server reads both files at boot.

**Resolve the state directory first:**

```bash
echo "${FEISHU_STATE_DIR:-${CLAUDE_CONFIG_DIR:-$HOME/.claude}/channels/feishu}"
```

Use the printed path everywhere below in place of `<state-dir>`. The default
is `~/.claude/channels/feishu`.

Arguments passed: `$ARGUMENTS`

---

## Dispatch on arguments

### `<app_id> <app_secret> [feishu|lark]` — save credentials

1. Split `$ARGUMENTS` on whitespace. The App ID starts with `cli_`; the App
   Secret is the other long token. Accept either order. An optional third
   word `feishu` or `lark` sets the domain (default `feishu`; Lark = the
   international larksuite.com version).
2. If only one token was given: if it starts with `cli_`, save it as the App
   ID and ask for the secret; otherwise ask which one it is.
3. `mkdir -p <state-dir>`.
4. Read the existing `.env` if present; update/add `FEISHU_APP_ID=`,
   `FEISHU_APP_SECRET=`, `FEISHU_DOMAIN=` lines, preserve other keys. Write
   back, no quotes around values.
5. `chmod 600 <state-dir>/.env` — the secret is a credential.
6. Confirm (show the App ID, never echo the secret back — show `set`), then
   show the no-args status below.
7. Remind: the server reads `.env` at boot — restart the session (or
   `/reload-plugins`) for the new credentials to take effect.

### `domain <feishu|lark>`

Update only `FEISHU_DOMAIN` in `.env`, chmod 600, remind to restart.

### `clear`

Remove the `FEISHU_APP_ID` / `FEISHU_APP_SECRET` lines (or the file if
nothing else is in it).

### No args — status and guidance

1. **Credentials** — read `<state-dir>/.env`. Show `FEISHU_APP_ID` (not
   secret), `FEISHU_APP_SECRET` only as set / not set, and `FEISHU_DOMAIN`
   (default `feishu`).
2. **Access** — read `<state-dir>/access.json` (missing = defaults:
   `dmPolicy: "pairing"`, empty allowlist). Show DM policy, allowlisted
   users, pending pairings, enabled groups.
3. **What next**:
   - No credentials → *"Run `/feishu:configure <App ID> <App Secret>` with the
     values from the Feishu developer console (凭证与基础信息)."*
   - Credentials set, nobody allowed → *"DM the bot in Feishu; it replies
     with a code; approve with `/feishu:access pair <code>`."*
   - Someone allowed, no groups → *"Add the bot to a group and @ it; it
     replies with the exact `/feishu:access group add oc_...` command."*

**Push toward lockdown.** `pairing` is a temporary way to capture open_ids.
Once everyone who should reach the bot by DM is in, offer
`/feishu:access policy allowlist`. Don't skip the offer.

---

## Implementation notes

- The channels dir may not exist before the first run. Missing file = not
  configured, not an error.
- access.json is re-read on every inbound message — policy changes apply
  immediately; credential changes need a restart.
- Never print the App Secret in any output.
