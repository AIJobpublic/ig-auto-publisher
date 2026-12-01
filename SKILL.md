---
name: ig-auto-publisher
description: Scaffold and operate an official Instagram Graph API auto-publisher — scheduled posts, comment moderation with human approval, OAuth token refresh. Use when creating, migrating, or diagnosing Instagram publishing automation for a Business or Creator account; configuring Meta App permissions for Instagram; or letting an AI agent schedule Instagram content safely. Do not use for personal (non-professional) Instagram accounts, DMs, or engagement-pod/follow-bot style automation.
---

# Instagram Auto Publisher

Build each installation as an independent service. Never place it inside
an unrelated Worker or reuse another product's deployment unless the user
explicitly requests that exact integration.

## Read first

Read [references/meta-instagram.md](references/meta-instagram.md) before
writing any code — Instagram's publishing flow is two-step (create
container, then publish it), not a single API call, and the account
requirements (professional account + linked Facebook Page) are hard
blockers that must be confirmed before starting.

## No pre-built template — scaffold from the reference doc

Unlike a skill that ships a working codebase, this one does not bundle a
pre-built Cloudflare Worker. Build the service fresh each time, following
the API shape documented in `references/meta-instagram.md`: OAuth token
storage and refresh, a scheduled-post queue, the two-step media-container
publish flow, and a comment-review queue. Do not claim a bundled template
exists or was tested end-to-end — it wasn't. Tell the user this explicitly
if they ask.

## Guide the user through web-UI steps

Meta App Dashboard, the Instagram professional-account conversion flow,
and Facebook Page linking are GUI-only. Follow the same principle as the
Threads skill this is modeled after: if a browser automation tool is
available in the current harness (an MCP browser tool, Codex's built-in
browser, or equivalent), actively drive it — navigate to the exact
dashboard page, screenshot, tell the user exactly what to click next,
confirm the result before moving on. One concrete action per message,
never a paragraph describing three steps at once. If no browser tool is
available, fall back to precise text instructions, still one field at a
time.

Before any of this: confirm the account is already a Business or Creator
account linked to a Facebook Page. If not, that conversion (in the
Instagram app itself, not the developer dashboard) has to happen first —
walk the user through it the same way, one screen at a time.

## No Cloudflare account? Run it locally instead

Cloudflare Workers is the default target — free tier, no server to
maintain. It is not required. If the user doesn't have or doesn't want a
Cloudflare account, offer to run the same logic locally instead: swap the
Workers Cron Trigger for `node-cron` or the OS scheduler, and KV storage
for a local SQLite or JSON file. Tell the user plainly what this trades
away — the machine must stay on and connected for scheduled posts to fire,
and a laptop that sleeps will silently miss runs. Pair a local deployment
with real failure notifications, not just a log file nobody reads.

## Deploy safely

Before any external write:

1. Confirm the target Cloudflare account (or, for a local deployment, the
   target machine) with the user by name before the first real deploy.
2. Check whether a Worker of the chosen name already exists; stop and pick
   a new name if it belongs to another service.
3. Obtain explicit approval naming the account/machine before deploying.

Verify the deployed service actually responds (a status endpoint returning
200) rather than assuming a deploy command succeeding means the service is
live and correctly configured.

## Connect Instagram

Complete the OAuth flow through the Meta App, confirm the dashboard shows
the expected Instagram `@username`, and confirm the account is professional
(Business/Creator) and Page-linked — the token exchange will succeed even
if these prerequisites are missing, so check them explicitly rather than
inferring from a successful auth alone.

Do not publish a test post without the user's explicit approval. A
successful OAuth connection is not proof that publishing works — the
two-step container-then-publish flow can still fail separately.

## Agent API

If exposing this to an external agent, give it only: the service's base
URL, a scoped agent token (never the Meta App Secret, the admin
credentials, or the raw Instagram access token), and enough documentation
to schedule/list/cancel posts and read the comment review queue. It must
not expose an endpoint that publishes a comment reply immediately — the
human approval gate applies to the Agent API exactly as it does to direct
use.

## Proof checks

After deployment, verify without creating public content:

- A status endpoint without a token returns 401 (or equivalent auth failure).
- The same request with a valid token returns 200 and the expected IG username.
- Comment-reply drafts can be created and listed, but never auto-sent.
- Publishing a real post or comment reply requires explicit user approval,
  verified by testing that the unapproved path is actually blocked, not
  just documented as blocked.

Report that live publishing remains unverified unless the user authorized
an actual public test post.

## Operate without silent damage

Lessons from running social publishing services in production. Build them
in from the start — each one exists because the opposite happened.

1. **"Posted" means the post is actually live.** Instagram publishing is
   multi-step (child containers for a carousel, the parent container, then
   `media_publish`). Record each step's ID as it completes. If containers
   exist but `media_publish` never succeeded, the state is **not published**;
   if a multi-post campaign got 2 of 3 out, it is **partial**. Report exactly
   what is live and what is missing instead of rolling everything up into
   `posted` or `failed`.
2. **Expired token → pause automatically, then backfill slowly.** Refresh
   long-lived tokens well before expiry. If refresh fails, or the token is
   expired or within a day of expiring, move queued posts to a paused state,
   remember each post's previous state, and notify once per account per day
   — not on every cron run. After the user re-authorizes, restore the queue
   in original order; posts whose time already passed get new slots, **one
   every 3 hours** starting about 30 minutes out, and still within the 24-hour
   publishing limit. Never fire the whole backlog at once.
3. **Reconcile stuck jobs by real progress, not by the status flag.** A job
   stuck mid-publish (the process died) must be resolved by evidence: the
   recorded container ID, the container's `status_code`, or the account's
   recent media list. If the media is already live, mark it posted and
   notify; do not create a new container and publish again — that is a
   duplicate post. Do not match on caption prefixes; captions get edited.
   Leave jobs still inside their automatic retry window alone so the
   reconciler doesn't fight the retrier.
4. **Put these judgments in small pure functions with tests.** They only run
   during incidents, so normal use never exercises them.

## Boundaries

- Only the official Instagram Graph API. No browser automation, no
  reverse-engineered private endpoints (the kind used by tools like
  `instagrapi`) — those violate Instagram's Terms of Service and carry
  real account-ban risk, which is exactly the failure mode this skill
  exists to avoid.
- Reject requests for engagement pods, follow/unfollow automation, mass
  liking, or any form of coordinated inauthentic engagement.
- Comment moderation is scoped to the user's own account and public
  comments on their own posts — not mass-DMing or replying on other
  accounts' content.
