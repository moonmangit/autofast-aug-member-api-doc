# AutoFast Member API — Bruno Collection

Runnable [Bruno](https://www.usebruno.com/) collection converted from the public Postman
documentation **"Frontend-API-AutoFast"**
([source](https://documenter.getpostman.com/view/2383414/2sBXinJWM6)).

This is the **member-facing / frontend API** of the MCLSM ("AutoFast") online gaming
platform. It powers the player website: registration, login, wallet/balance, deposits &
withdrawals, promotions, rebates, affiliate/referral reports, and game launching. The
original documentation is written in Thai; this README adds English summaries, an endpoint
catalog, and explicit hypotheses for anything the source left unclear.

---

## 1. Quick start

1. Install Bruno (desktop app or the `@usebruno/cli`): https://www.usebruno.com/downloads
2. **Open collection** → select this repository folder. Bruno auto-detects `bruno.json`.
3. Pick the **`MCLSM Production`** environment (top-right dropdown) and fill in the base
   URLs / `merchantId` for your target agent (see [§4](#4-environment-variables)).
4. Run **`Functions / Authentication - Balance / auth/login`** with a real
   `username` / `password` / `subdomain`.
5. Copy the `token` from the response into the environment's **`token`** variable. Every
   authenticated request inherits it as a Bearer token, so you can now run the rest.

CLI equivalent:

```bash
npm install -g @usebruno/cli
bru run --env "MCLSM Production" Functions
```

> ⚠️ These endpoints point at a **live production gaming platform**. Requests such as
> `deposit`, `withdraw-all`, `rebate-withdraw`, `promotion-select` and `registers` mutate
> real accounts and money. Only run them against an environment you are authorized to use.

---

## 2. What changed vs. the Postman doc

- Converted the Postman v2.0.0 collection into native Bruno `.bru` files, preserving the
  original folder structure, request names, methods, URLs, bodies and query params.
- HTML descriptions were converted to Markdown and kept in each request's `docs` block.
- Bearer auth was centralized: the collection default is Bearer `{{token}}`, and individual
  requests `inherit` it instead of pasting the token into each request/header.
- Browser-capture noise headers (`sec-ch-ua*`, `user-agent`, `origin`, `referer`,
  `priority`, `cache-control`, etc.) were stripped so requests are clean and portable.
- Hard-coded hostnames were parameterized into environment variables (see below).

---

## 3. Authentication flow

1. `POST /api/member/auth/login` with `{ username, password, subdomain }` → returns a JWT
   `token` plus the member profile.
2. Store the token in the `token` environment variable.
3. All member endpoints send `Authorization: Bearer {{token}}`. `token` in the login/user
   docs is the same token reused across every subsequent call.
4. A handful of endpoints are **public** (no token): `banks`, `slide-images`,
   `website-settings`, `sport-matchs`, `tournament`, `game-provider?type=login`.

---

## 4. Environment variables

The Postman doc used several `{{...}}` base-URL variables but did **not** publish their
values. Only two hostnames appear literally in the source (`api.mclsm.com` and
`promotion.service.mclsm.com`); the rest are **hypotheses** (see [§7](#7-hypotheses--open-questions))
and must be confirmed with the LSM/MCLSM team.

| Variable | Value in env file | Status | Used by |
| --- | --- | --- | --- |
| `mclsmURL` | `https://api.mclsm.com` | **Confirmed** (literal in `game-provider`) | Core member API (auth, wallet, banks, launch, …) |
| `promotion_mclsmURL` | `https://promotion.service.mclsm.com` | **Confirmed** (literal in `promotion-available`) | Promotions, turnover, tournaments, minigame bonus |
| `payment_mclsmURL` | `https://payment.service.mclsm.com` | *Hypothesis* | `deposit`, `provider-list` |
| `rebate_mclsmURL` | `https://rebate.service.mclsm.com` | *Hypothesis* | Rebate overview / commission history |
| `affiliate_mclsmURL` | `https://affiliate.service.mclsm.com` | *Hypothesis* | Affiliate overview / downline reports |
| `report_mclsmURL` | `https://report.service.mclsm.com` | *Hypothesis* | Ticket / game history reports |
| `lsmsportURL` | `https://sport.mclsm.com` | *Hypothesis (unknown)* | `getmatchs` (sports fixtures) |
| `merchantId` | `107` | Example only (from `checkmerchant`) | `provider-list/{{merchantId}}` |
| `token` | *(empty)* | Fill after login | All authenticated requests |

The base domain `mclsm.com` and the microservice-per-subdomain pattern
(`<service>.service.mclsm.com`) are inferred from the two confirmed hosts. Replace them
with the real values for your deployment.

---

## 5. Endpoint catalog

Paths are relative to the base-URL variable shown in the "Host var" column.
Auth = 🔒 requires Bearer token, 🌐 public.

### Authentication / Balance
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| POST | `/api/member/auth/login` | `mclsmURL` | 🌐 | Log in with phone/password/subdomain; returns token + profile. |
| GET | `/api/member/auth/user` | `mclsmURL` | 🔒 | Fetch member profile & balances (deposit/withdraw rules, bank accounts, marketing group). |

### Registration
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| POST | `/api/member/registers` | `mclsmURL` | 🌐 | Register a new member (phone, bank, name, subdomain, password). |
| POST | `/api/member/change-password` | `mclsmURL` | 🔒 | Change the member's password. |
| POST | `/api/member/check-register` | `mclsmURL` | 🌐 | Decide whether registration needs OTP (`is_otp_register`) or can proceed directly; also validates the agent. |
| POST | `/api/member/verify-otp-reg` | `mclsmURL` | 🌐 | Verify the registration OTP and complete signup. |

### Bank information / Transaction
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/member/bankaccount_info` | `mclsmURL` | 🔒 | System (agent) bank accounts the member can deposit to. |
| GET | `/api/member/withdraw-info` | `mclsmURL` | 🔒 | Remaining turnover the member must complete before withdrawing. |
| GET | `/api/member/depositwithdraw` | `mclsmURL` | 🔒 | Member's deposit/withdraw transaction history. |
| GET | `/api/member/banks` | `mclsmURL` | 🌐 | List of banks in the system (name, short code, logo). |
| GET | `/api/member/pendingdepositwithdraw` | `mclsmURL` | 🔒 | Pending deposit/withdraw requests. |

### Promotion
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/member/promotions` | `promotion_mclsmURL` | 🔒 | All promotions available to the member's group. |
| POST | `/api/member/promotion-select` | `promotion_mclsmURL` | 🔒 | Opt into a promotion (`balance_amount`, `promotion_id`). |
| GET | `/api/member/promotion-info` | `promotion_mclsmURL` | 🔒 | Status of the member's active promotion (e.g. turnover progress). |
| GET | `/api/member/promotion-transactions` | `promotion_mclsmURL` | 🔒 | History of promotions the member has taken. |
| POST | `/api/member/promotion-cancel` | `promotion_mclsmURL` | 🔒 | Request cancellation of an active promotion (`promotion_id`). |
| GET | `/api/member/promotion-info?0=click` | `promotion_mclsmURL` | 🔒 | Check whether the active promotion is completed / expired. |
| GET | `/api/member/promotion-available` | `promotion_mclsmURL` | 🔒 | Promotions the member is currently eligible to claim. |
| POST | `/api/member/promotion-success` | `promotion_mclsmURL` | 🔒 | Claim a promotion once its mission is complete (`promotion_id`, `transaction_id`). |
| POST | `/api/game/bonus` | `promotion_mclsmURL` | 🌐* | Claim a mini-game bonus (`username`, `gameId`, `selectStep`). |

### Wallet
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/member/wallet` | `mclsmURL` | 🔒 | Sub-wallet balances & transfer conditions (rebate, referral, …). |
| GET | `/api/rebate_overview` | `rebate_mclsmURL` | 🔒 | Un-withdrawn rebate income (`report_date`, `user`). |
| POST | `/api/member/rebate-withdraw` | `mclsmURL` | 🔒 | Move rebate income into the main wallet (`amount`). |
| GET | `/api/affiliate_overview` | `affiliate_mclsmURL` | 🔒 | Un-withdrawn affiliate income (`report_date`, `user`). |
| POST | `/api/member/affiliate-withdraw` | `mclsmURL` | 🔒 | Move affiliate income into the main wallet (`amount`). |
| GET | `/api/member/balance-trancations` | `mclsmURL` | 🔒 | Wallet movement history (`page`, `per_page`, `product_type`). |

### Payment gateway
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| POST | `/api/member/deposit` | `payment_mclsmURL` | 🔒 | Deposit via payment gateway (amount, bank, provider, member). Min 100 THB. |
| GET | `/api/member/provider-list/{{merchantId}}` | `payment_mclsmURL` | 🔒 | Payment-gateway providers available for deposit/withdraw. |

### Website
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/member/website-settings` | `mclsmURL` | 🌐 | Site config (theme, layout, popups, banners) by `sub_domain`. |
| GET | `/api/member/slide-images` | `mclsmURL` | 🌐 | Carousel/slider images by `sub_domain`. |

### Affiliate
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/affiliate_overview` | `affiliate_mclsmURL` | 🔒 | Referral summary (members, clicks, first deposits, commission, turnover, win/loss). |
| GET | `/api/affiliate_info` | `affiliate_mclsmURL` | 🔒 | Betting summary of members referred under this member. |
| GET | `/api/member/report-affiliateinfo` | `mclsmURL` | 🔒 | Deposit/withdraw summary of referred members. |
| GET | `/api/member/commision-history` | `affiliate_mclsmURL` | 🔒 | Affiliate wallet transaction history (date range, paging). |
| GET | `/api/member/summary-downline-report` | `affiliate_mclsmURL` | 🔒 | Income & turnover summary of the downline network. |
| GET | `/api/member/downline-report` | `affiliate_mclsmURL` | 🔒 | Per-member downline income/turnover/deposit/withdraw. |
| GET | `/api/member/pendingaffiliate` | `mclsmURL` | 🔒 | Pending affiliate withdrawals. |

### Game & History
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/member/game-provider` | `mclsmURL` | 🔒 | Game/provider list from LSM (`type=login` for pre-login list). |
| GET | `/api/member/launch` | `mclsmURL` | 🔒 | Launch a game (`user`, `brand`, `code`, `device`, `category`, `lang`). |
| GET | `/api/member/tickets` (ticket-history) | `report_mclsmURL` | 🔒 | Member play history (paging + date range). |
| GET | `/api/member/turnover` | `promotion_mclsmURL` | 🔒 | Per-ticket turnover (memberId, date range, category, brand). |
| GET | `/api/member/turnover-by-brand` | `promotion_mclsmURL` | 🔒 | Turnover grouped by game brand. |
| GET | `/api/member/hisplaymem` | `mclsmURL` | 🔒 | Providers the member played most recently. |
| GET | `/api/member/turnover-by-category` | `promotion_mclsmURL` | 🔒 | Turnover grouped by game category. |
| GET | `/getmatchs` | `lsmsportURL` | 🌐 | Sports fixtures by `sport_type_id` (1=soccer, 2=basketball, 6=snooker, 35=cockfight, 44=muay, 10035=bullfight). |
| GET | `/api/tournament` | `promotion_mclsmURL` | 🌐 | Tournament list. |
| GET | `/api/member/game-type` | `mclsmURL` | 🔒 | Game-type reference data. |
| GET | `/api/member/game-provider-type` | `mclsmURL` | 🔒 | Providers filtered by `type` and `provider`. |
| GET | `/api/member/tickets` | `report_mclsmURL` | 🔒 | Game-history totals (paging, date range, gameType, provider). |

### Rebate
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/member/commision-history` | `rebate_mclsmURL` | 🔒 | Rebate (commission) wallet transaction history. |
| GET | `/api/member/pendingrebate` | `mclsmURL` | 🔒 | Pending rebate withdrawals. |

### Withdraw
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| POST | `/api/member/withdraw-all` | `mclsmURL` | 🔒 | Unified withdraw route (routes to bank/payment per member-group config). `multipart/form-data`. |

### Top-level utilities
| Method | Path | Host var | Auth | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/api/checkmerchant` | `mclsmURL` | 🔒 | Check that a `merchantId` exists. |
| GET | `/api/checkagent` | `mclsmURL` | 🔒 | Check that an `agentId` exists under a `merchantId`. |

\* `receive-bonus-minigame` and `game/bonus` had no auth in the source; they are likely
member-scoped in practice — see hypotheses.

---

## 6. Pusher (real-time notifications)

The source's `Pusher` folder documents client-side push, not a callable HTTP endpoint, so
it is kept as a docs-only folder (`Pusher/folder.bru`). Summary:

- Install `pusher-js` and set `PUSHER_APP_KEY` (ask the LSM team) in `.env`.
- Channel name: `lsmauto.<memberId>`.
- Events: `Deposited`, `Withdrawn`, `WithdrawAffiliateApproved`, `WithdrawRebateApproved`,
  `BonusRecevied` *(spelling as in source — likely "BonusReceived")*.
- Subscribe and handle `(data) => { ... }` per event.

---

## 7. Hypotheses / open questions

Items the source left unclear, with the assumption applied:

1. **Base-URL values.** Only `api.mclsm.com` and `promotion.service.mclsm.com` appear
   literally. The other host variables (`payment_/rebate_/affiliate_/report_mclsmURL`) are
   guessed as `https://<service>.service.mclsm.com` following that pattern.
   **`lsmsportURL` is entirely unknown** — the placeholder `https://sport.mclsm.com` is a
   pure guess. ➜ *Confirm all base URLs with the LSM/MCLSM team.*
2. **`merchantId = 107`.** Taken from the `checkmerchant` example body; it is an example,
   not a real value for your agent.
3. **Verb vs. body mismatch.** `turnover`, `turnover-by-brand`, `turnover-by-category` and
   `checkmerchant`/`checkagent` are documented as **GET** yet ship a JSON request body.
   Kept as-is (GET + `body:json`); the server may actually expect POST, or these params may
   belong in the query string. ➜ *Verify the real method/param location.*
4. **Auth on mini-game & withdraw-all.** `game/bonus` and `withdraw-all` had no/empty auth
   in the source capture. They are treated as `inherit` (Bearer) since they are member
   actions. ➜ *Confirm whether they need a token.*
5. **Two `promotion-info` requests.** `promotion-info` and `promotion-info?0=click` are
   separate items in the source; the `?0=click` variant is documented as an
   expiry/completion check. Both preserved.
6. **Duplicate `affiliate-overview` / `commision-history`.** These appear in more than one
   folder (Wallet vs Affiliate, Affiliate vs Rebate) pointing at different host variables.
   All copies were kept to match the source rather than de-duplicated.
7. **`report_date` / `user` query params.** Example values (`2024-05-06`, `user=60`) are
   placeholders; supply the real reporting date and member id.
8. **Event name typo.** Pusher event `BonusRecevied` is almost certainly `BonusReceived`.

---

## 8. Version history (from source)

| Version | Date | Description |
| --- | --- | --- |
| V1.0.0 | 2024/05/06 | First draft |
| V1.1.0 | 2024/08/06 | Affiliate info & overview; latest games played by members |
| V1.2.0 | 2024/08/12 | Updated promotion routes |
| V1.3.0 | 2024/08/13 | Updated turnover route |
| V1.4.0 | 2024/12/02 | Rebate & Affiliate report routes |
| V1.5.0 | 2025/01/23 | OTP check before registration |

---

*Converted from Postman to Bruno. Original Thai per-endpoint descriptions are preserved in
each request's `docs` block; open any request in Bruno and switch to the **Docs** tab to
read them.*
