# Authentication

## Initial Setup

```bash
# 1. Configure app credentials (interactive)
lark-cli config init

# 2. OAuth login with recommended scopes
lark-cli auth login --recommend
```

`--recommend` grants a curated scope set covering calendar, IM, docs, drive, tasks, contacts, and more. For minimal scopes, use `--domain`:

```bash
lark-cli auth login --domain calendar,task,im
```

## Auth Commands

| Command | Purpose |
|---|---|
| `auth status` | Current token state, user, scopes, expiry |
| `auth check --scope "x"` | Verify a specific scope is granted |
| `auth scopes` | List all granted scopes |
| `auth login --scope "x"` | Add a missing scope |
| `auth logout` | Revoke credentials |
| `auth list` | List all stored credentials |

## Identity Switching

```bash
# Act as user (default for most shortcuts)
lark-cli calendar +agenda --as user

# Act as bot (required for sending messages)
lark-cli im +messages-send --as bot --chat-id "oc_xxx" --markdown "Hi"

# Auto (default) — CLI picks the best identity
lark-cli calendar +agenda --as auto
```

Some commands require a specific identity. The error message will tell you: `"this shortcut requires bot identity"`.

## Token Lifecycle

- Access token expires in ~2 hours (`expiresAt` field)
- Refresh token expires in ~7 days (`refreshExpiresAt` field)
- Credentials stored in OS keychain
- CLI auto-refreshes when possible; re-login if refresh token expires

## Agent Mode

For non-interactive environments (CI, agent orchestration):

```bash
# Returns auth URL without blocking the terminal
lark-cli auth login --no-wait
# Resume after user completes browser auth
lark-cli auth login --resume --device-code "xxx"
```
