# Domain Reference

lark-cli covers 11 business domains. Each has shortcuts (`+` prefix) and API commands. Run `lark-cli <domain> --help` for full details.

## Domain Overview

| Domain | Command | Key Shortcuts |
|---|---|---|
| **Calendar** | `calendar` | `+agenda`, `+create`, `+freebusy`, `+suggestion` |
| **Messages** | `im` | `+messages-send`, `+messages-search`, `+chat-search`, `+chat-create`, `+messages-reply` |
| **Documents** | `docs` | `+fetch`, `+update`, `+create`, `+search`, `+media-download`, `+media-insert` |
| **Drive** | `drive` | `+upload`, `+download`, `+add-comment` |
| **Base (Bitable)** | `base` | Tables, fields, records, views, dashboards |
| **Sheets** | `sheets` | Spreadsheet read/write/export |
| **Tasks** | `task` | `+get-my-tasks`, `+create`, `+complete`, `+update`, `+assign`, `+comment` |
| **Wiki** | `wiki` | Knowledge spaces, nodes, documents |
| **Contacts** | `contact` | `+search-user` |
| **Mail** | `mail` | `+triage`, `+send`, `+reply`, `+reply-all`, `+forward`, `+message`, `+thread`, `+watch` |
| **Meetings** | `vc` | Meeting records, minutes, recordings |
| **Minutes** | `minutes` | Minutes content and metadata |
| **Events** | `event` | Event subscription management |

## Mail Commands

Mail has the richest shortcut set:

```bash
# List recent emails
lark-cli mail +triage --max 10 --format table

# Full-text search
lark-cli mail +triage --query "budget report"

# Read a specific message
lark-cli mail +message --message-id "xxx"

# Read a thread
lark-cli mail +thread --thread-id "xxx"

# Compose and save draft
lark-cli mail +send --to "user@example.com" --subject "Hello" --body "Content"

# Compose and send immediately
lark-cli mail +send --to "user@example.com" --subject "Hello" --body "Content" --confirm-send

# Reply
lark-cli mail +reply --message-id "xxx" --body "Reply content"

# Watch for new mail (WebSocket)
lark-cli mail +watch
```

## Drive Commands

```bash
# Upload a file
lark-cli drive +upload --file ./report.pdf --folder "fldxxxxxx"

# Download a file
lark-cli drive +download --file-token "boxxxxxYYY" --output ./downloaded.pdf

# Add a comment to a document
lark-cli drive +add-comment --doc "https://..." --content "Review comment"
```

## Wiki Commands

```bash
# List wiki spaces
lark-cli wiki spaces list --format pretty

# Get wiki nodes
lark-cli wiki nodes list --params '{"space_id": "xxx"}' --format pretty
```

## Raw API for Everything Else

Any of the 2500+ Lark Open Platform endpoints:

```bash
lark-cli api GET /open-apis/calendar/v4/calendars
lark-cli api POST /open-apis/im/v1/messages \
  --params '{"receive_id_type": "chat_id"}' \
  --data '{"receive_id": "oc_xxx", "msg_type": "text", "content": "{\"text\":\"hello\"}"}'
```

Discover endpoints: `lark-cli schema <service>.<resource>.<method> --format pretty`.
