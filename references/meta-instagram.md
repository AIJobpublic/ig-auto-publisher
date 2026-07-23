# Meta Instagram Graph API integration reference

Check the current official documentation before implementation — Meta
changes API versions and permission names periodically:

- Instagram Platform docs: <https://developers.facebook.com/docs/instagram-platform>
- Content Publishing: <https://developers.facebook.com/docs/instagram-platform/content-publishing>
- Comment Moderation: <https://developers.facebook.com/docs/instagram-platform/comment-moderation>

## Account requirements (real prerequisite, not optional)

Unlike Threads, Instagram's Graph API requires:

1. An **Instagram professional account** (Business or Creator) — a personal
   account cannot use this API at all.
2. The Instagram account must be **linked to a Facebook Page**.
3. A **Meta App** in developer mode, with the Instagram product added.

Confirm all three with the user before writing any code — a personal
Instagram account is the single most common blocker, and there is no
workaround for it.

## API host and permissions

Use `https://graph.facebook.com/{version}` (current stable version at time
of writing: check the docs link above — do not hardcode an old version).

Required permissions:

```text
instagram_basic, instagram_content_publish, instagram_manage_comments, pages_show_list, pages_read_engagement
```

App Review is required before these scopes work for accounts other than
the app's own testers. While in development mode, only accounts added as
testers in the Meta App Dashboard can authorize.

## Content publishing flow (two-step, not one call)

Publishing is **not** a single POST. It is:

1. **Create a media container**: `POST /{ig-user-id}/media` with `image_url`
   (or `video_url` for Reels) and `caption`. Returns a container ID. The
   media file must already be hosted at a publicly reachable URL — you
   cannot upload raw bytes directly.
2. **Publish the container**: `POST /{ig-user-id}/media_publish` with the
   `creation_id` from step 1.

Container creation can take time to process (especially video) — poll the
container's `status_code` field before publishing rather than publishing
immediately after creation.

## Comment moderation

Reading and replying to comments uses `/{ig-comment-id}/replies` and
`/{ig-media-id}/comments`. Same principle as the Threads skill: a reply
draft is not a reply — a human must approve before anything is posted
publicly.

## Rate limits

Instagram enforces a rolling 24-hour publishing limit per account
(historically 25 posts/24h — verify the current number in the docs link
above, Meta has changed this before). Track your own publish count and
warn the user before they hit the platform limit, rather than letting the
API call fail with an opaque error.
