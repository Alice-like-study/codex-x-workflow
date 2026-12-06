---
name: codex-x-workflow
description: Use Codex to read public X posts and prepare, verify, or explicitly publish ordinary X posts and native X Articles through an authenticated account. Use when one workflow spans X research and writing; ordinary reading alone does not authorize posting.
---

# Codex × X

This skill connects three tasks: read public X posts, prepare ordinary posts, and prepare native Articles. The default output for writing is a reviewable **draft**. Publishing a specific post or Article requires the user's explicit instruction for that item.

## Connect and read

Use an available, authenticated X browser session. [OpenCLI](https://github.com/jackwener/OpenCLI) with its Browser Bridge is one supported route, not a bundled dependency. Check current installation instructions and `opencli twitter --help`; confirm the active account with `opencli twitter whoami` before writes. Never export cookies or tokens into a draft or repository.

For a public status URL, `opencli twitter thread <status-url> -f json` returns the original post and conversation, including available replies. A returned post may contain `quoted_tweet`, which is the post it quotes; this does not enumerate every quote of the original post. Identify the requested post by ID. For a native Article, use `opencli twitter article <article-url-or-id> -f json` and verify its title and body. Use `opencli twitter search <query> -f json` to find candidates. Open and read the full candidate before borrowing its structure. Compare an ordinary post with posts and a native Article with Articles. Report visible engagement with its observation date, not as an all-time ranking.

## Choose the format and prepare

- **Ordinary post:** Write one concise post unless the user requests a thread. Keep links, claims, and media aligned with the actual product. Preview the exact text and images locally, then save an X draft through an available authenticated browser control route if requested. Verify the draft by reopening it. `opencli twitter post` **publishes**; never use it to test a draft. Its publishing path has not been independently accepted by this repository's maintainer as a publicly read-back success.
- **Native Article:** Confirm the account can access X Articles. Prepare a title, cover, body, links, and images at their intended positions. Upload in the native composer and reopen the same draft URL to verify status, title, cover, full text, links, image count, and order. See [X Article help](https://help.x.com/en/using-x/articles). Browser control is supplied by the user's environment; this Skill does not install it or provide credentials.

Before either write, check the intended account and existing drafts or published content for the same item. Continue the existing item if present. An ambiguous save or publish result is `unknown`: inspect the same post or Article ID, never submit a duplicate to find out what happened.

## Publish only when asked

After an explicit request to publish the specific item, recheck the account, final text, media, links, and whether it is already public. Submit once. A missing receipt stays `unknown` until the original item is read back. Completion means opening its public URL independently and confirming the expected text and media. Do not call a local preview, browser draft, or automation attempt a published result.

For a draft, report its edit URL or local path and what was verified. For a published item, report its public URL and readback. State capabilities that were not tested. Do not expose private paths, account session data, or unpublished user material in public examples.
