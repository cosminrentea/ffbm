---
name: firefox-bookmarks
description: Query Firefox bookmarks read-only from places.sqlite. Full-text search across titles/URLs/folders/tags, keyword extraction, folder navigation, tag filtering, URL regex, date filters, field selection. Use when looking up bookmarks, finding saved links by topic, or discovering what the user has bookmarked.
---

# Firefox Bookmarks (ffbm) - Read-Only Query Tool

## Safety Rules

- **READ-ONLY**: NEVER issue INSERT, UPDATE, DELETE, DROP, ALTER, CREATE, or any mutating SQL.
- All access is via a temporary copy of places.sqlite opened in read-only mode.
- The original database is never opened directly.

## CLI Location

```
~/github/cosminrentea/ffbm/scripts/ffbm
```

## Agent Workflow

1. Start with `ffbm keywords` to discover the vocabulary of bookmarked content
2. Use `ffbm folders` to understand the organizational structure
3. Use `ffbm find` for full-text search across all fields
4. Narrow with `--folder`, `--since`, `--fields` as needed

## Commands

### find - Full-text search (primary command)

Searches across title, URL, folder path, and tags simultaneously.

```bash
ffbm find "grafana"                        # single term
ffbm find "adobe,aep,edge"                # AND: all terms must match
ffbm find "adobe,aep" --any               # OR: any term matches
ffbm find "confluence.*commerce" --regex   # full Ruby regex
ffbm find "splunk" --folder "toolbar/AEP"  # scoped to folder
ffbm find "jira" --since 2025-01-01 --fields url,title
```

### keywords - Discover bookmark vocabulary

Extracts most-used words from bookmark titles. Use this first to understand what topics are bookmarked.

```bash
ffbm keywords                              # top 30, min 5 occurrences
ffbm keywords --min-count 10               # only frequent terms
ffbm keywords --folder "toolbar/AEP"       # scoped to folder subtree
ffbm keywords --limit 50                   # more results
```

### folders - Folder tree with counts

```bash
ffbm folders                               # all folders
ffbm folders --filter "AAM"               # filter by regex
```

### search - Filter by explicit tags

```bash
ffbm search --tags "aam,jira"             # AND: both must match
ffbm search --tags "aam,jira" --any       # OR: either matches
ffbm search --title "dashboard"           # filter by title regex
```

Tags match case-insensitively as substrings (e.g. "aam" matches "artifactory AAM").

### url - Reverse search by URL regex

```bash
ffbm url --regex "github\.com/OneAdobe"
ffbm url --regex "confluence.*adobe" --group-by folder
```

### tags - List explicit Firefox tags

```bash
ffbm tags                                  # all tags with counts
ffbm tags --filter "art"                  # filter by regex
```

### schema - Database structure

```bash
ffbm schema
```

## Common Options (find, search, url)

| Flag | Description |
|------|-------------|
| `--order ORDER` | Sort by: created, modified, visited (default: created) |
| `--asc` | Sort ascending |
| `--desc` | Sort descending (default) |
| `--limit N` | Max results (omit for all). Wraps output: `{"total": N, "results": [...]}` |
| `--count` | Output only `{"count": N}` |
| `--group-by X` | Group by: tag, domain, folder |
| `--folder PREFIX` | Filter by folder path prefix (e.g. "toolbar/AAM") |
| `--since DATE` | Only after date (YYYY-MM-DD) |
| `--before DATE` | Only before date (YYYY-MM-DD) |
| `--fields F1,F2` | Output only specified fields (e.g. url,title,tags) |
| `--pretty` | Pretty-print JSON |
| `--folder-format X` | Folder format: array (default), flat |

## Output Format

Compact JSON by default. All bookmark objects have:
```
url, title, tags (array), date_added, last_modified, last_visited, visit_count, folder (array)
```

Without `--limit`: bare JSON array.
With `--limit N`: `{"total": <total_matches>, "results": [...]}`

## Database Notes

- 1550+ bookmarks, 25 explicit tags (only 29 bookmarks tagged)
- Folder paths are the primary taxonomy (e.g. toolbar/AAM/AAM-EDGE, toolbar/AEP)
- Title keywords are the richest search surface (343 words appear 5+ times)
