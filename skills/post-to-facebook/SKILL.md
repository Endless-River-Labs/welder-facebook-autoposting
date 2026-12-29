---
name: post-to-facebook
description: Publish an approved text, link, photo, video or Reel to a Facebook Page through Welder.
---

Start with `get_context` and find the Facebook account with `list_accounts`. Welder does not generate media; you or the host do. Get media IDs through the workflow in the get-started skill: a local path, chat attachment or remote URL is not a media ID.

Welder posts to a Facebook Page, not to a personal profile or a group.

- Text: up to 5,000 characters, no media needed. For a link preview set `link` in the Facebook options.
- Photos: up to 10 in one post, JPEG, PNG or WebP. Photos and video cannot be mixed.
- Video: MP4 or MOV, up to 20 minutes and 500 MB.
- Reel: one vertical video of 3 to 90 seconds with `options.facebook.kind` set to `reel`. Without it the video goes to the Page feed.

Write for the Page's own customers: what happened, what they get, what to do next. Add facts such as prices, dates and addresses only when the person gave them. Offer alt text for photos (`alt_texts`, in file order).

When several Pages are connected, name the Page in the preview.

Show the post before it goes live: caption, account, options and time. An explicit request to post those exact details authorizes it; ask only about missing or conflicting details. Call `validate_post` with the exact payload and resolve blocking issues before `create_post`; warnings do not block. If `validate_post` returns `outcome: "save_only"`, say the post can be saved but not posted yet, and ask whether to save it. If `create_post` returns `state: "saved_not_posted"`, say it is saved in Welder and not posted.

Keep one stable, non-secret `idempotency_key` for the same post and reuse it after a timeout. If the payload changes, validate again and use a new key. Never create a new post to retry an unclear result: ask the person to check the account first.

Use `create_post`, then `get_post`, and report the actual status with the link when there is one. Queued, processing, scheduled and saved are not published. If no public link is returned, say so; never build one from an ID.

To send the same post to other networks as well, add their accounts as targets and adapt the text with `options.<network>.caption` when `create_post` accepts it.
