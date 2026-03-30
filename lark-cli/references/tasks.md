# Task Management

Detailed command examples and real output samples for task operations.

## List My Tasks

```bash
$ lark-cli task +get-my-tasks --format pretty
```
```
[1] Review PR #42
    ID: 1cd20929-51aa-4797-a98b-3f0bb742975f
    URL: https://applink.larkoffice.com/client/todo/detail?guid=1cd20929-...
    Created: 2026-03-20

[2] Deploy staging fix
    ID: b7c2df51-17ee-4ffa-bc53-5c12c449498a
    URL: https://applink.larkoffice.com/client/todo/detail?guid=b7c2df51-...
    Due: 2026-03-25 08:00
    Created: 2026-03-18
```

**Warning:** Returns all tasks at once (115 in testing). Use `--page-size 10` to limit for Agent context.

## Create a Task

```bash
lark-cli task +create --summary "Review PR" --due "2026-04-01T18:00"
```

## Complete a Task

```bash
lark-cli task +complete --task-id "1cd20929-..."
```

## Reopen a Task

```bash
lark-cli task +reopen --task-id "1cd20929-..."
```

## Assign / Update

```bash
lark-cli task +assign --task-id "xxx" --help
lark-cli task +update --task-id "xxx" --help
```

## Add a Comment

```bash
lark-cli task +comment --task-id "xxx" --content "Looks good, merging."
```

## Task Lists

```bash
lark-cli task +tasklist-create --name "Sprint 42"
lark-cli task +tasklist-task-add --tasklist-id "xxx" --task-ids "id1,id2"
```
