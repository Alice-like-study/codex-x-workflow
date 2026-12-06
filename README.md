# Codex × X: read, post, Article

One Codex Skill for researching public X posts, preparing ordinary posts, and preparing native X Articles. It works with an authenticated X browser session and an available browser control tool. [OpenCLI](https://github.com/jackwener/OpenCLI) is a supported way to read posts and publish ordinary posts; X's native editor is used for Article drafts with covers and inline images.

## Install

```bash
npx skills add Alice-like-study/codex-x-workflow
```

Example: “Use `$codex-x-workflow` to read this public X post, write one post in a similar structure, and save a draft. Stop before publishing.”

## Scope and verification

| Task | Route | Verified by maintainer |
| --- | --- | --- |
| Read public posts, conversations, available replies and quoted posts, native Articles, and search X | OpenCLI + logged-in Browser Bridge | Yes; `quoted_tweet` is the quote attached to a returned post, not a list of all quotes of it |
| Preview ordinary post and image locally | Local preview | Yes |
| Submit an ordinary public post | OpenCLI command available | Not yet independently read back on a real post |
| Save a native Article with cover and inline images | Authenticated X editor | Yes, reloaded as a draft |
| Publish native Article and read public page | Authenticated X editor | Yes, on a real Article; user later removed it |

Reading public posts through OpenCLI still requires the local authenticated browser setup. X Article access depends on [X account eligibility](https://help.x.com/en/using-x/articles). This Skill contains instructions only: no account data, credentials, drafts, media, or automatic publishing. Every new item stays a draft unless its owner explicitly asks to publish it.

License: MIT.
