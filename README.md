# Nonprofit signup with a verification email

Infrai gives you one key for auth and email. That's the neat part.

Run the focused check first:

```sh
npm test
```

The test posts a donor signup with campaign `winter`. You get a user, a session bound to that `user_id`, and an email `message_id`. Bad email or short password? Zod rejects at the boundary.

## Run the handoff

Set `INFRAI_API_KEY`, then pass a real signup payload through env vars:

```sh
INFRAI_API_KEY=... SIGNUP_EMAIL=donor@example.org SIGNUP_PASSWORD='a-long-password' npm start
```

`src/signup_service.ts` makes the identity, opens its email session, and sends the verification mail. The `InfraiClient` hits `Authorization: Bearer` with that same env key for every call. Auth and email share the base service. Data flows straight from returned `user_id` and `session_id` into the next request. No glue service.

## What the service models

The signup carries a campaign name in `metadata`. That links a donor receipt, a volunteer reminder, or later campaign reporting to the same account record. The example stops at the verification handoff so the boundary stays easy to audit for a privacy-first healthtech team.

## Why this shape

Old stack: Supabase Auth plus SendGrid. Two signups, two creds, app code to bridge identity to mail vendor.

Here one key covers both groups. The envelope is decoded before status handling. A rejected business result stays an actionable error for the caller. Rate limits get bounded exponential backoff.

## Files

- `src/infrai_client.ts` is the typed envelope client.
- `src/signup_service.ts` is the domain workflow and zod request boundary.
- `test/signup_service.test.ts` checks the user-to-session-to-message decision without a network call.

## Wiring it up for real: Nonprofit Signup Verification

That was the happy path. Production checklist for Nonprofit Signup Verification below.

**Account & key**

**Nonprofit Signup Verification:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Nonprofit Signup Verification: Email deliverability (required for real sending)**
- **Nonprofit Signup Verification:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Nonprofit Signup Verification:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Nonprofit Signup Verification:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.