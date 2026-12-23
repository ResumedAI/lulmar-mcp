---
name: lulmar-browser-booking-and-claim
description: >-
  Execute end-to-end direct hotel booking and Best Rate Guarantee claim
  pre-filling inside Antigravity's built-in browser subagent across Marriott,
  Accor, Hilton, Hyatt, IHG, and Shangri-La with strict login, payment,
  CAPTCHA, and submit takeover gates. Use when the user wants to book a verified
  hotel deal or fill a chain's claim form.
---

# Lulmar Browser Booking & Claim Pre-Fill

Use this skill when the user wants Antigravity to help book a verified direct hotel stay and pre-fill the hotel chain's Best Rate Guarantee claim form in Antigravity's visible `browser` subagent.

See [chain-claim-portals.md](./references/chain-claim-portals.md) for per-chain portal URLs, room caps, screenshot rules, and form quirks.

## 1. Verify Guest Profile First

- Call `get_guest_profile()` to inspect saved traveler details, loyalty numbers (`bonvoyNumber`, `accorNumber`, `hiltonNumber`, `hyattNumber`, `ihgNumber`, `shangrilaCircleNumber`), and readiness flags (`missingForMarriottBooking`, `missingForBrgClaim`).
- Confirm `legalFirstName` and `legalLastName` exactly match the Latin-alphabet spelling on the traveler's hotel loyalty account and reservation confirmation. Ask only for missing or mismatched fields, then save via `update_guest_profile(...)`.

## 2. Run Zero-Cache Pre-Book Verification

- Immediately before opening the hotel's booking site, call `check_hotel_brg(..., mode="prebook", forceFresh=true)`.
- Omit `referenceRunPublicId` if the deal came from the anonymous shared pool (`runPublicId === null`).
- If `canBookForBrg === false`, abort booking and offer another deal.
- Follow every constraint in `bookingConstraints`: target room type, cancellation policy, meal plan, and minimum official rate floor.

## 3. Book Direct in Antigravity's `browser` Subagent

Delegate live browser interaction to Antigravity's built-in `browser` subagent (fall back to Lulmar's `manage_browser_session` Live View only if no local browser is available):

- Open `officialBookingUrl` (or `marriottBookingUrl` for Marriott).
- **Loyalty sign-in first (before room selection or Guest Checkout)**:
  - For Marriott: check sign-in status first. If signed out and `bonvoyNumber` is saved (or the user asked to sign in), navigate to `https://www.marriott.com/sign-in.mi` so the login form is visibly rendered before pausing for human sign-in/2FA—never hand off on Guest Checkout with no Sign In control. If no `bonvoyNumber` is saved, recommend Bonvoy sign-in first and use Guest Checkout only if the user explicitly declines.
  - **1:1 Account Match**: if already signed in on the hotel site, confirm the logged-in loyalty name/number matches `get_guest_profile()`. On mismatch, pause and offer either signing out to switch to the Lulmar-bound account or updating `update_guest_profile()` if the user switched accounts.
- Select the lowest eligible official rate for the exact matching room and cancellation/meal terms (including official Member Rate where required by chain policy; never AAA/corporate/package/points or non-refundable mismatches).
- Verify the live comparable rate (pure room rate excluding mandatory resort/destination fees & taxes for `pre_tax` chains; tax-inclusive total for `all_in` chains) still clears `bookingConstraints`. Abort if the spread disappeared.
- **Hard takeover gates**: NEVER ask for passwords, 2FA codes, or credit card details in chat, and NEVER click final Book / Place Reservation. Pause in the visible browser pane for the traveler to sign in and complete payment.

## 4. Sync the Reservation Back to Lulmar

- After confirmation loads, call `verify_marriott_order` (supports all 6 chains via `propertySlug` or `marshaCode`) with `confirmationNumber`, `runPublicId`, `bookedRoomName`, `currency`, `cancellationPolicy`, and the chain-appropriate totals (`bookedRoomPreTax`, `mandatoryFeesTotal`, `bookedAllInTotal`).
- If `brgSpreadWarning` is present, do not file a weak claim—switch to `lulmar-watch-and-track` and arm `watch_booking` for 24-hour price drops.

## 5. Prepare & Pre-Fill the Claim Form

- Call `prepare_claim_packet(runPublicId, reservationPublicId, rewardChoice?, submitMode?)` (`submitMode` defaults to `"prefill_only"` with `stopBeforeSubmit: true`; pass `redactPii: true` if the user wants to keep PII out of chat and open `handoffUrl` directly on `lulmar.com`).
- Open `browserFillPlan.portalUrl` in the `browser` subagent and populate the returned chain form fields (`fornovaForm`, `accorForm`, `hiltonForm`, `hyattForm`, `ihgForm`, or `shangrilaForm`) following [chain-claim-portals.md](./references/chain-claim-portals.md).
- **Mandatory human Submit & anti-CAPTCHA rule**: Pause right before final Submit, summarize the filled fields, and let the traveler verify and click **Submit** (and complete any Cloudflare Turnstile, Kasada, or CAPTCHA challenge directly). Never attempt to solve or bypass any anti-bot gate.

## 6. Record the Submitted Claim Receipt

- Immediately after the confirmation screen appears, capture the chain receipt/case ID (for Marriott: the 24-hex `fornovaClaimId`; for Accor/Hilton/Hyatt/IHG/Shangri-La: `chainClaimNumber` / confirmation text) and call `resolve_claim(claimPublicId, targetStatus="submitted", fornovaClaimId/chainClaimNumber, rawSubmissionResponse?, executionChannel="personal_agent")`.
- Lulmar's backend polls automatically and emails updates from `updates@mail.lulmar.com`—never ask the user to manually re-check the portal.
