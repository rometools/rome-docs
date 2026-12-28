---
icon: lucide/file-check
---

# Feed formats

ROME checks the constraints of a format when writing an RSS feed. If a required element is
missing or a value is too short or too long, it throws a `FeedException`. These checks
don't apply when reading feeds.

!!! tip "Which format should I use?"

    For new feeds, use Atom 1.0 (a well-defined IETF standard) or RSS 2.0 (the most widely used
    format). The other formats are mainly relevant for reading older feeds.

## Overview

| Format                  | Feed type                | Length limits | Entries |
| ----------------------- | ------------------------ | ------------- | ------- |
| [RSS 0.90](rss-0-90.md) | `rss_0.9`                | Yes           | 1–15    |
| [RSS 0.91](rss-0-91.md) | `rss_0.91N`, `rss_0.91U` | Yes           | 1–15    |
| [RSS 0.92](rss-0-92.md) | `rss_0.92`               | No            | Any     |
| [RSS 0.93](rss-0-93.md) | `rss_0.93`               | No            | Any     |
| [RSS 0.94](rss-0-94.md) | `rss_0.94`               | No            | Any     |
| [RSS 1.0](rss-1-0.md)   | `rss_1.0`                | No            | Any     |
| [RSS 2.0](rss-2-0.md)   | `rss_2.0`                | No            | Any     |
| [Atom 0.3](atom-0-3.md) | `atom_0.3`               | No            | Any     |
| [Atom 1.0](atom-1-0.md) | `atom_1.0`               | No            | Any     |

Elements that a format doesn't support are omitted without an error.
