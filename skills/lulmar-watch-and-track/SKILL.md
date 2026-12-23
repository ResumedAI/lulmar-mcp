---
name: lulmar-watch-and-track
description: >-
  Verify already-booked hotel reservations, arm 24-hour post-booking price
  watches, trigger live re-checks, and track Best Rate Guarantee claim status
  via Lulmar MCP across all 11 supported chains. Use when the user already has a
  hotel booking, wants to watch for price drops for 24 hours, or wants to check
  or update an active claim.
---

# Lulmar Post-Booking Watch & Claim Tracking

Use this skill when the user already booked a direct hotel stay across any of Lulmar's 11 supported chains (Marriott, Accor, Hilton, Hyatt, IHG, Shangri-La, Choice, BWH, Mandarin Oriental, Kempinski, Wyndham) and wants to verify it, monitor prices for 24 hours, or check claim outcomes.

## 1. Sync & Verify an Existing Booking

- Call `verify_marriott_order` (works across all supported chains via `propertySlug` or `marshaCode`, or by passing `rawEmailBody` from a forwarded confirmation email).
- For `pre_tax` chains, pass `bookedRoomPreTax` (room subtotal before taxes and mandatory resort/destination fees) plus `mandatoryFeesTotal` and `bookedAllInTotal` if present; for `all_in` chains (such as Accor and IHG), pass `bookedAllInTotal`.
- Lulmar blocks `*@wechat.user` placeholder emails and encrypts confirmation numbers & guest PII with AES-256-GCM. Never echo plaintext confirmation numbers once masked (`****XXXX`).

## 2. Check Immediately or Arm a 24-Hour Rate Watch

- Run `check_hotel_brg(propertySlug/marshaCode, checkIn, checkOut, adults, rooms)` to check whether an eligible lower public rate is live right now.
  - If a clean claimable spread exists and there is no `brgSpreadWarning`, proceed to `lulmar-browser-booking-and-claim` (`prepare_claim_packet`).
  - If no eligible lower rate is live yet—or if `verify_marriott_order` flagged `brgSpreadWarning`—arm a server-side 24-hour watch with `watch_booking(propertySlug/marshaCode, checkIn, checkOut, adults, rooms, reservationPublicId)`.
- Lulmar enforces the chain hard-stop automatically (for Marriott dual-24h: `min(bookedAt + 23h50m, checkIn - 24h10m)`) and runs background checks even after Antigravity is closed.

## 3. Manage Active Watches

- Inspect watches with `list_watches(watchPublicId?)`.
- Trigger an immediate live check round with `tick_watch(watchPublicId, taskMode?)`.
- Stop a watch cleanly with `cancel_watch(watchPublicId)`.

## 4. Track Claims & Handle Denials

- Call `get_claim_status(claimPublicId?)` to inspect one claim or list all caller-owned claims and cumulative verified savings/points.
- Once a claim is recorded as `submitted` via `resolve_claim`, Lulmar's backend polls automatically and sends status updates from `updates@mail.lulmar.com`—never ask the user to manually poll the chain portal.
- Only mark a claim `approved` via `resolve_claim` with an authoritative `resolutionSource`.
- If a claim is denied while still inside the chain's claim window, immediately re-run `check_hotel_brg(..., forceFresh=true)` to find an alternate qualifying public OTA and prepare a fresh claim packet.
