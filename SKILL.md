---
name: firefox-bookmarks
description: Query Firefox bookmarks read-only from places.sqlite. Search by tags, filter by URL regex, list tags, aggregate results. Use when working with Firefox bookmarks, finding bookmarks by tag or URL pattern, analyzing bookmark usage, or exploring bookmark metadata.
---

# Firefox Bookmarks (ffbm) - Read-Only Query Tool

## Safety Rules

- **READ-ONLY**: NEVER issue INSERT, UPDATE, DELETE, DROP, ALTER, CREATE, or any mutating SQL.
- All access is via a temporary copy of places.sqlite opened in read-only mode.
- The original database is never opened directly.
- No script in this project writes to any SQLite file.

## CLI Location

```
~/github/cosminrentea/ffbm/scripts/ffbm
```

## Commands

### search - Find bookmarks by tags and/or title

```bash
ruby ~/github/cosminrentea/ffbm/scripts/ffbm search --tags "term1,term2" [--any] [--title REGEX] [--order created|modified] [--asc] [--limit N] [--count] [--group-by tag|domain|folder]
```

- Tags are matched case-insensitively as substrings (e.g. "aam" matches "artifactory AAM", "jira aam edge")
- Default logic: AND (bookmark must match ALL tag terms)
- `--any` switches to OR (match ANY term)
- `--title` filters by Ruby regex on bookmark title

### url - Reverse search by URL regex

```bash
ruby ~/github/cosminrentea/ffbm/scripts/ffbm url --regex "PATTERN" [--order created|modified] [--asc] [--limit N] [--count] [--group-by tag|domain|folder]
```

- Uses full Ruby regex (PCRE-style) against bookmark URLs
- Example: `--regex "github\.com/(rentea|cosminrentea)"`

### tags - List available tags

```bash
ruby ~/github/cosminrentea/ffbm/scripts/ffbm tags [--filter REGEX]
```

- Lists all tags with bookmark counts
- `--filter` narrows by regex on tag name

### schema - Database structure

```bash
ruby ~/github/cosminrentea/ffbm/scripts/ffbm schema
```

## Output

All output is JSON (array of objects or aggregation result). Pipe to `jq` for further processing.

Bookmark object fields:
- `url`, `title`, `tags` (array), `date_added`, `last_modified`, `last_visited`, `visit_count`, `folder`

## Common Workflows

### Find bookmarks by tag keywords
```bash
ffbm search --tags "jira,aam"           # AND: must match both
ffbm search --tags "jira,aam" --any     # OR: match either
```

### Find bookmarks by URL pattern
```bash
ffbm url --regex "confluence.*adobe"
ffbm url --regex "github\.com/rentea"
```

### Get counts and groupings
```bash
ffbm search --tags "migration" --count
ffbm search --tags "migration" --group-by domain
ffbm url --regex "adobe" --group-by folder
```

### Order by time
```bash
ffbm search --tags "open-source" --order modified --asc
ffbm url --regex "github" --order created --limit 10
```

## Database Structure

Firefox `places.sqlite` key tables:

- **moz_bookmarks**: entries (type=1), folders (type=2). Tags are folders under parent=4.
- **moz_places**: URLs, visit counts, timestamps.
- Timestamps are microseconds since Unix epoch.
