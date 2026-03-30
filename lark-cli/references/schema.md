# Schema Introspection

The `schema` command lets you discover API parameters, types, and required scopes at runtime — useful when you don't know the exact API shape.

## Usage

```bash
# List available methods for a resource
lark-cli schema calendar.events

# Full parameter and response schema
lark-cli schema calendar.events.get --format pretty
```

## Output Includes

- HTTP method and path (e.g., `GET /open-apis/calendar/v4/calendars/{calendar_id}/events/{event_id}`)
- All request parameters: name, type, location (path/query/body), required/optional, description, examples
- Full response structure with nested objects and enum values
- Required identity: `bot`, `user`, or both
- Required scopes
- Corresponding CLI command
- Official documentation URL

## When to Use

1. **Unknown API shape** — before calling an unfamiliar endpoint, check its schema
2. **Scope planning** — see which scopes a method requires before calling it
3. **Parameter discovery** — find optional parameters you might want to use
4. **Building prompts** — include schema output in agent context for zero-shot API calls

## Method Naming Convention

```
<service>.<resource>.<method>
```

Examples: `calendar.events.get`, `calendar.events.create`, `im.messages.list`, `base.records.search`.
