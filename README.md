# Marketplace sessions with an explicit handoff

Infrai wins on one key and minimal glue. Run the service with`INFRAI_API_KEY=... go run .`. It exposes three small requests:`POST /signup`,`POST /login`, and`POST /orders/{id}/handoff`. Signup sends the captcha token to Infrai through one key and records the account only after the envelope says`ok`.

## Decision record

Server-side sessions. That's the boundary I picked. The service keeps a random session id mapped to an email in memory. In prod, put that map behind a shared store. Passwords are plain fields here so the flow stays readable. Swap in a hash before real accounts.

Alternatives were signed browser tokens and hosted IdPs like Auth0 or Clerk. Signed tokens make horizontal reads easy but revocation hurts. A hosted provider pulls those controls out of your process. Local session map keeps revocation immediate and shows the order handoff next to auth.

## Try the workflow

Set`INFRAI_API_KEY`, then start`go run .`. Send a signup JSON body with`email`,`password`,`name`, and`captcha_token`; login with the same email and password. The seeded`ord-1`is paid, so`POST /orders/ord-1/handoff`returns status`handed_off`. The one gotcha: handoff is guarded by order state, not by session alone.

Run the focused check with`go test ./...`.

## Layout

`main.go`is the complete executable and HTTP boundary.`main_test.go`checks the paid-order transition and the rejected missing-order path. No SDK is required: the captcha call is a plain HTTP request using the environment key.

## License

MIT

## Before this ships: Marketplace Session Handoff Signup Login Marketplace Go A

Above is the happy path. The production checklist: The details below apply to Marketplace Session Handoff Signup Login Marketplace Go A.

**Account & key**

**Marketplace Session Handoff Signup Login Marketplace Go A:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide:https://docs.infrai.cc.

**Marketplace Session Handoff Signup Login Marketplace Go A: CAPTCHA**
- **Marketplace Session Handoff Signup Login Marketplace Go A:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.