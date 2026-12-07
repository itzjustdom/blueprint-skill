# Learning from reference apps

The goal is to stand on the shoulders of products that have already worked out the UX and
the data model, while building only what this user's v1 needs.

## 1. Deconstruct each reference

For each app the user names (or the 1–3 category leaders, if they named none but one
obviously exists), write down:

| Lens | Questions |
|---|---|
| Core loop | What does a user do every session? What brings them back? |
| Feature inventory | All visible features, grouped: creation, consumption, social, discovery, account, monetization, safety/moderation |
| Key screens | The 4–6 screens that carry the product |
| Data model | Core entities and relationships (e.g. user, post, media, follow, like, comment, notification) |
| Hard parts | What's technically tricky (feeds, media processing, real-time, search, ranking, moderation) and how small products usually solve it |
| Business model | How it makes money, and which features exist only to serve that (ads, engagement hooks) |

## 2. Research sources (in order)
1. Your own knowledge of the product. It's usually enough for well-known apps.
2. Web search, when available, for: recent feature changes, the company's engineering blog
   ("how X built their feed", "X's database architecture"), and well-maintained open-source
   apps in the same category (useful as a structural reference or even a starting point).
   Cite links in the Inspiration section.
3. The user: ask what specifically they love or hate about the reference, which tells you
   what to borrow and what to avoid.

## 3. Translate to this project's scale

| What big apps do | Typical v1 equivalent |
|---|---|
| Fan-out-on-write feeds, ranking ML | Query on read: posts from followed users ordered by time, cursor-paginated |
| Custom media pipeline, CDN fleet | Direct upload to object storage + a hosted image transformation service |
| Real-time everything | Polling or a hosted realtime service, only where it matters |
| Microservices per domain | Modules in one app with the same boundaries |
| In-house search clusters | Postgres full-text search |
| Trust & safety teams | Report button + admin review queue + rate limits |

Note when each simple version stops being enough ("switch to fan-out-on-write when
feed queries pass ~200ms or followers per user pass ~10k"). That gives the next version a trigger.

## 4. Output: the Inspiration section of ARCHITECTURE.md

```markdown
## Inspiration
| From | What we borrow | What we skip and why |
|---|---|---|
| Instagram | Follow graph + chronological feed, double-tap like, profile grid | Stories, Reels, ads, algorithmic ranking: not needed to prove the core loop |

**Our twist:** <what's different from the reference and how the architecture makes it first-class>
**References:** <links to engineering posts or open-source projects consulted, if any>
```

## Boundaries
Borrow patterns, never identity: no copied names, logos, copy text or proprietary assets.
Building "an app like X" is fine. Building a replica that passes itself off as X is not.
