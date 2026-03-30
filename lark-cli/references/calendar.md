# Calendar Management

Detailed command examples and real output samples for calendar operations.

## View Agenda

```bash
$ lark-cli calendar +agenda --format pretty
```
```
end                        event_id        free_busy_status  self_rsvp_status  start                      summary
─────────────────────────  ──────────────  ────────────────  ────────────────  ─────────────────────────  ──────────────────────────
2026-03-30T15:30:00+08:00  aa0d722d-...    busy              accept            2026-03-30T15:00:00+08:00  问题修复进度对齐
2026-03-30T16:30:00+08:00  634c36b4-...    busy              accept            2026-03-30T16:00:00+08:00  服务方向周会
2026-03-30T18:00:00+08:00  5a022e7f-...    busy              needs_action      2026-03-30T16:30:00+08:00  智能审核周会

3 event(s) total
```

JSON output includes `app_link` (client deep link) and `vchat.meeting_url` (join meeting).

## Specific Date Range

```bash
lark-cli calendar +agenda --start "2026-04-01" --end "2026-04-02"
```

## Create an Event

```bash
lark-cli calendar +create --summary "Meeting" \
  --start "2026-04-01T14:00" --end "2026-04-01T15:00" \
  --attendees "user@company.com"
```

## Check Free/Busy

```bash
lark-cli calendar +freebusy --user-ids "ou_xxx,ou_yyy"
```

## Suggest Meeting Times

```bash
lark-cli calendar +suggestion --help
```
