# Messaging (IM)

Detailed command examples and real output samples for messaging operations.

## Typical Flow: Find Chat → Send Message

**Step 1: Find the chat**

```bash
$ lark-cli im +chat-search --query "project-x" --format pretty
```
```
chat_id                              name       chat_mode  create_time
───────────────────────────────────  ─────────  ─────────  ────────────────────
oc_a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6  project-x  DEFAULT    2022-12-28T02:54:59Z

471 chat(s) found (more available, use --page-token to fetch next page)
```

**Step 2: Send a message** (requires bot identity)

```bash
lark-cli im +messages-send --chat-id "oc_a1b2c3d4..." --markdown "Build passed."
```

## Send a Direct Message

```bash
# By user open_id
lark-cli im +messages-send --user-id "ou_xxx" --markdown "Hi there"
```

## Reply to a Message (thread support)

```bash
lark-cli im +messages-reply --message-id "om_xxx" --markdown "Reply content"
```

## Search Messages

```bash
lark-cli im +messages-search --query "keyword" --format pretty
```

User identity required (`--as user`).

## List Messages in a Chat

```bash
lark-cli im +chat-messages-list --chat-id "oc_xxx" --format pretty
```

## Find a User (for DMs)

```bash
$ lark-cli contact +search-user --query "张三" --format pretty
```
```
department  email  enterprise_email  mobile  name  open_id
──────────  ─────  ────────────────  ──────  ────  ───────────────────────────────────
                                             张三  ou_a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6

1 user(s)
```

Note: email/mobile may be empty if scope `contact:user.base:readonly` is insufficient.
