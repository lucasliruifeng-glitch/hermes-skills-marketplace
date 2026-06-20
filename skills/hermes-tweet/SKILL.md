---
name: hermes-tweet
description: "Use Hermes Tweet for X/Twitter search, reads, and approval-gated actions through Hermes Agent."
version: 0.1.6
author: Xquik
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [hermes-agent, xquik, twitter, x, social-media, automation]
    category: social
    homepage: https://github.com/Xquik-dev/hermes-tweet
    requires_toolsets: [hermes-tweet]
---

# Hermes Tweet

Use this skill when a Hermes Agent session needs X/Twitter data or controlled X
actions through the Hermes Tweet plugin.

Hermes Tweet is a native Hermes Agent plugin for X automation through Xquik. It
provides a read-first workflow for search, profiles, trends, monitors, draws,
media, and extraction jobs, with account-changing actions gated behind an
explicit runtime flag.

## When to Use

Use this skill for:

- Social listening and launch monitoring
- Creator, brand, and community research
- Support triage from public X context
- Giveaway and audience audits
- Controlled publishing, replies, likes, retweets, follows, DMs, monitors, and
  webhooks after explicit approval

## Workflow

1. Use `tweet_explore` to find the matching catalog endpoint.
2. Use `tweet_read` for catalog-listed read-only endpoints.
3. Use `tweet_action` only for writes, private reads, monitors, webhooks,
   extraction jobs, giveaway draws, or media operations after user approval.

## Setup

Install and enable Hermes Tweet in the Hermes runtime:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

If the plugin is installed but not active, run:

```bash
hermes plugins enable hermes-tweet
```

Set `XQUIK_API_KEY` in the Hermes runtime environment or `~/.hermes/.env`.
Never paste API keys into prompts, issue bodies, PR comments, or tool inputs.

Keep `HERMES_TWEET_ENABLE_ACTIONS=false` unless the session intentionally allows
account-changing actions.

## Decision Rules

- If the task is endpoint discovery, call `tweet_explore` with a short query.
- If the endpoint method is `GET` and the catalog does not mark it as an action,
  call `tweet_read`.
- If the endpoint writes data or touches private account state, call
  `tweet_action` only after the user approves the exact operation.
- If `tweet_action` is unavailable, explain that action tools are gated by
  `HERMES_TWEET_ENABLE_ACTIONS=true`.
- If `XQUIK_API_KEY` is missing, ask the user to configure it in the Hermes
  runtime environment without requesting the key value in chat.

## Safety

- Never ask for or reveal API keys, signing keys, passwords, cookies, or TOTP
  secrets.
- Never pass credentials in tool arguments.
- Use only catalog-listed `/api/v1/...` endpoints.
- Do not use account connection, re-authentication, API key, billing, credit
  top-up, or support-ticket endpoints.
- Summarize posting, deleting, following, DM, profile, monitor, webhook,
  extraction, media, and draw actions before calling `tweet_action`.

## Checks

After installing or upgrading Hermes Tweet:

1. Run `hermes plugins list` and confirm `hermes-tweet` is enabled.
2. Run `hermes tools list` and confirm the `hermes-tweet` toolset is enabled.
3. Confirm `tweet_explore` is available without `XQUIK_API_KEY`.
4. Confirm `tweet_read` appears only when `XQUIK_API_KEY` is configured.
5. Confirm `tweet_action` stays hidden or disabled unless
   `HERMES_TWEET_ENABLE_ACTIONS=true`.
