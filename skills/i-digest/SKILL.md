---
name: i-digest
description: I-Digest daily digest toolkit. Use when the user invokes /digest-fetch to view their latest AI-curated digest, or /digest-generate to have the agent generate a personalized digest from raw source articles and sync it back to I-Digest.
---

# I-Digest Skill

Use this skill for two commands:

- `/digest-fetch`: fetch and display the latest server-generated digest.
- `/digest-generate`: fetch raw source articles, curate and write a personalized digest with this agent's model, then sync it back to the I-Digest dashboard.

Dispatch by the literal command the user typed. If the request is ambiguous, default to `/digest-fetch`.

<!-- PRIVATE_CONFIGURATION -->

## Configuration

Default API URL: `https://i-digest.com`.

Resolve configuration in this order:

1. If this Skill contains a `Private Configuration` section, use the API URL and API key from that section.
2. Otherwise read `RSSDIGEST_API_KEY` from the environment.
3. Read `RSSDIGEST_API_URL` from the environment if present; otherwise use the default API URL.

Use `Authorization: Bearer {apiKey}` on every request.

If the API key is missing, empty, or still a placeholder such as `<RSSDIGEST_API_KEY>`, stop and tell the user: "A valid I-Digest API key is required. Generate one in I-Digest > Skills or Settings > API Keys, then set RSSDIGEST_API_KEY."

Do not display, log, or reveal the API key.

## Command 1: `/digest-fetch`

1. Resolve configuration.
2. Call `GET {apiUrl}/api/digests/latest` with the bearer token.
3. Parse the JSON response.
4. If `digest` is `null`, tell the user: "No digest available yet. Your digest will be generated automatically on schedule."
5. Otherwise render `digest.content` using the display format below. Use `digest.generatedAt` as the date.

If the HTTP tool cannot set headers, use shell `curl`:

~~~bash
curl -sS "${RSSDIGEST_API_URL:-https://i-digest.com}/api/digests/latest" \
  -H "Authorization: Bearer ${RSSDIGEST_API_KEY}"
~~~

### Display Format

~~~md
# {content.title || content.greeting || "I-Digest"}

{digest.generatedAt}

---

## Highlights

### {highlight.title}
{highlight.analysis}

**Sources:**
- [{ref.title}]({ref.url}) - {ref.sourceName}

---

## Quick Briefs

- **{brief.title}** ({brief.sourceName}) - {brief.oneLiner} [link]({brief.url})
~~~

## Command 2: `/digest-generate`

### Step 1: Fetch Source Material

Resolve configuration, then call `GET {apiUrl}/api/agent/feed`.

The response includes:

- `user`: `digestLanguage`, `interests`, and `timezone`
- `sources[]`: subscribed sources with `id`, `name`, `type`, `description`, and `categories`
- `articles[]`: candidate articles with `id`, `title`, `shortSummary`, `content`, `sourceId`, `sourceName`, `url`, `isX`, and optional `hnDailyRank`
- `previousDigestContext`: plain-text summary of the last 3 days of digests, or `null`
- `window`: the source window used by the server

If `articles` is empty, tell the user: "No new articles in your subscribed sources for the current window. Try again later, widen the window (`?sinceHours=48`), or subscribe to more sources." Then stop.

### Step 2: Curate And Write

Read the articles using `user.interests` and `user.digestLanguage` as your guide. Produce one digest JSON matching the schema in Step 3.

Editorial rules:

- Highlights: pick 3-5 items only. Each `analysis` should be about 800-1500 characters and explain what changed, why now, who is affected, and what to watch next.
- Editorial standard: combine newsroom structure, WIRED-like explanation, and LatePost-like business realism. Use this as a judgment standard, not a style imitation.
- Concrete evidence first: support judgment with facts, numbers, people, company actions, and cause-effect relationships. No empty hype like "重磅", "颠覆", "史诗级", "划时代", "game-changing", or "revolutionary" without evidence.
- Anti-AI style: in user-facing fields only, avoid formula phrases such as "首先/其次/最后", "综上所述", "值得注意的是", "不难发现", "让我们", "说白了", "这意味着", "本质上", "换句话说". Start from a concrete event, do not invent examples, do not use Markdown bullets/subheads/bold inside `analysis`, and for Chinese copy avoid ":" / "：" / "——" and double quotes.
- Cross-source grouping: when multiple articles cover the same event or topic, pick the strongest as one highlight and fold the rest into that highlight's `references[]` with 2-4 refs. Do not also emit separate briefs for grouped articles.
- Briefs: up to 15 one-liners. Each `oneLiner` is a single sentence under about 140 characters with the key takeaway, implication, or next variable.
- X posts: articles where `isX` is `true` default to brief or skip. Never make an X post a standalone highlight; it can be a secondary reference for a long-form highlight.
- Hacker News rank: treat `hnDailyRank` as a weak popularity signal, not proof of importance.
- Author credentials: do not repeatedly mention author names. Prefer role, affiliation, or credibility signal; if a person is named, add a short credential only when supported by the article.
- Avoid repeated coverage: if `previousDigestContext` is non-null, skip stories already covered there unless today's article adds a materially new development, different angle, or stronger evidence.
- Skip generously: drop articles outside the user's interests, self-promotion, thin recaps, routine product updates, or low-information commentary.
- Language: write `title`, `analysis`, `oneLiner`, and localized article titles in `user.digestLanguage`. Translate naturally. Keep original URLs and `sourceName` as-is.
- Name specifics: prefer concrete tools, models, companies, and products over vague "AI tool" or "某个模型" when the source provides names.

If no article is worth referencing after curation, tell the user there is no high-quality new material for this digest and do not POST.

### Step 3: Schema

The digest JSON must match this schema:

~~~json
{
  "title": "Editorial title for the whole digest",
  "highlights": [
    {
      "title": "Editorial title (localized)",
      "analysis": "Detailed analysis (localized).",
      "references": [
        { "articleId": "<id from feed>", "title": "localized title", "sourceName": "<from feed>", "url": "<from feed>" }
      ]
    }
  ],
  "briefs": [
    { "articleId": "<id from feed>", "title": "localized title", "sourceName": "<from feed>", "oneLiner": "One sentence (localized).", "url": "<from feed>" }
  ],
  "generatedBy": { "model": "<model name if known>", "agent": "<agent name if known>" },
  "clientRequestId": "<new UUID for this generation>"
}
~~~

Every `articleId` must come from `articles[].id`. Never invent ids.

Generate a fresh `clientRequestId` UUID for each `/digest-generate` POST. If a retry is needed for the same digest body, reuse the same UUID.

### Step 4: Display And Sync

First, display the digest to the user using the same markdown layout as `/digest-fetch`.

Then sync it back. If the HTTP tool cannot send POST requests, use shell `curl`:

~~~bash
curl -sS -X POST "${RSSDIGEST_API_URL:-https://i-digest.com}/api/agent/digests" \
  -H "Authorization: Bearer ${RSSDIGEST_API_KEY}" \
  -H "Content-Type: application/json" \
  -d @digest.json
~~~

On a 200 response, print: `Synced to dashboard (digestId={digestId})`.

## Error Handling

- Missing API key: tell the user a valid I-Digest API key is required.
- 401: tell the user the API key is invalid or expired.
- 403: tell the user this endpoint requires an active I-Digest subscription.
- 400 with `Unknown or unauthorized articleIds`: drop those ids from highlights/briefs and retry the POST once with the same `clientRequestId`. If no references remain, stop without posting.
- Other errors: show the error message and do not retry.
