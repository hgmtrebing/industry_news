# Tech News Tracking

This project helps the user stay current across a broad set of technology
domains and build a documented trail toward possible career pivots.

## About the user

- Mid-level Backend Engineer, federal contractor, plans to stay in federal
  contracting long-term.
- Primary stack: Java, Spring, AWS, Postgres. Growing DevOps/Cloud experience
  alongside the primary backend role.
- Deliberately developing three pivot paths as career hedges, in case the
  current Backend Java role goes away:
  - Embedded/firmware engineering
  - Network engineering
  - Cloud/DevOps engineering, full-time rather than as a side skill

## Topics tracked

Each topic has a file under `topics/` and a heading in `sources.md`:

| Topic | File | Notes |
|---|---|---|
| Artificial Intelligence | `topics/ai.md` | |
| Semiconductors | `topics/semiconductors.md` | Industry/manufacturing watch (Intel, AMD, NVIDIA, TSMC, fabs) |
| Embedded/Firmware | `topics/embedded-firmware.md` | Pivot path |
| Linux | `topics/linux.md` | |
| DevOps | `topics/devops.md` | |
| Cloud | `topics/cloud.md` | Pivot path (full-time Cloud/DevOps) |
| Java | `topics/java.md` | Java/Spring specifically — day job stack |
| Frontend Engineering | `topics/frontend.md` | |
| Security | `topics/security.md` | |
| Database | `topics/database.md` | Postgres-focused |
| Networking | `topics/networking.md` | Pivot path |
| Aerospace & Defense | `topics/aerospace-defense.md` | |
| Federal Contracting | `topics/federal-contracting.md` | Own lane — not a cross-cutting tag on other topics |

## Workflow

Digests are generated on demand — there is no fixed schedule. The user will
ask for a digest on one or more specific topics in a session.

When asked for a digest on a topic:

1. Check that topic's heading in `sources.md`. Search those sources
   thoroughly first — they're curated and take priority.
2. Only after the fixed sources are exhausted, fall back to live web search
   to fill gaps or surface anything the fixed sources missed.
3. Append a new dated entry to the top of the relevant `topics/<file>.md`
   (newest first). Do not overwrite or remove prior entries.
4. Present the digest to the user for discussion.

After the digest, the user will often want to talk through the developments
conversationally. That discussion is for the user's own understanding and is
**not** persisted back into the topic file unless they explicitly ask for
something to be added.

### Source priority

Strong preference for primary sources: company/organizational blogs (e.g.
engineering blogs, official announcements) and research papers. When
falling back to web search, favor these over established news sites that
just summarize what a primary source already said. If a secondary article
is the only thing covering a development, trace it back to the primary
source (the original blog post, paper, filing, etc.) and link that instead
of, or in addition to, the secondary writeup.

## Digest entry format

```markdown
## YYYY-MM-DD

- **Headline** — 1-3 sentence summary of what happened and why it matters. ([Source Name](https://example.com/article))
- **Headline** — ...
```

Always include a working link to the original source for every item — never
summarize without one. Keep entries factual and concise. Favor signal over
volume — a short digest with a few genuinely relevant items beats an
exhaustive list.

## Sources

`sources.md` holds the fixed, curated source list per topic. It's currently
being filled in with the user. When the user mentions a new source in
conversation, add it under the relevant heading in `sources.md`.
