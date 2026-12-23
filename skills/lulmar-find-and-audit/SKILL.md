---
name: lulmar-find-and-audit
description: >-
  Find direct-booking hotel savings and run live multi-chain Best Rate Guarantee
  (BRG) rate audits with Lulmar MCP tools across Marriott, Accor, Hilton, Hyatt,
  IHG, Shangri-La, Choice, BWH, Mandarin Oriental, Kempinski, and Wyndham. Use
  when the user wants hotel deals, a city scan, a live price check, a
  pre-booking recheck, or a chain BRG policy or quote comparison.
---

# Lulmar Deal Discovery & Live Rate Audit

Use this skill when the user wants to find lower hotel rates, compare direct vs public OTA prices, check multi-chain Best Rate Guarantee rules across all 11 supported hotel chains, or verify a hotel stay before booking.

## Workflow

1. **Start with zero-scrape tools first**
   - **Ready verified deals**: Call `list_verified_brg_deals` (filter by `chainCode`, `citySlug` such as `tokyo-jp`, `refundableOnly: true`, `verdictCode`, `checkInFrom`/`checkInTo`, `minSavingsPercent`). This tool also renders Lulmar's interactive **Lulmar BRG Deals** side pane / **Lulmar BRG Explorer** view.
   - **Live city scan**: Call `scan_destination_brg(citySlug, checkIn, checkOut, adults, rooms, chainCode?)` to scan a city for exact dates at zero live-scrape quota cost.
   - **User already has two prices**: Call `evaluate_brg_quote` with major-currency decimals (plus `officialMandatoryFees` / `otaMandatoryFees` and `priceBasis` when known) for a deterministic check without scraping.
   - **Policy lookup**: Call `get_brg_policy()` (omit `chain` to compare all 11 chains, or pass `MARRIOTT`, `ACCOR`, `HILTON`, `HYATT`, `IHG`, `SHANGRILA`, `CHOICE`, `BWH`, `MOHG`, `KEMPINSKI`, or `WYNDHAM` for full rules and official T&C URLs).

2. **Resolve named properties cleanly**
   - Call `search_hotels` (by `q`, `chainCode`, `citySlug`, `brandCode`, or `facilities`) and `get_hotel_detail` (`canonicalSlug` or `marshaCode`, `includePhotos: true` when helpful).
   - Confirm `brgParticipating === true` before spending live check quota on a hotel.

3. **Run live multi-channel verification**
   - Call `check_hotel_brg` with `propertySlug` (preferred across all chains) or `marshaCode`, ISO `checkIn` / `checkOut` (`YYYY-MM-DD`), `adults`, and `rooms`.
   - If the run continues asynchronously, poll `get_run_status(runPublicId)` (or pass `taskMode: true` for long-running background tracking).
   - **Immediately before booking**, always call `check_hotel_brg(..., mode="prebook", forceFresh=true)`.
     - Pass `referenceRunPublicId` ONLY when `deal.runPublicId` is non-null. Anonymous shared-pool deals have `runPublicId: null` by design—omit `referenceRunPublicId` so Lulmar mints a fresh caller-owned run.
     - If `canBookForBrg === false`, stop and pick another stay instead of recommending booking.

4. **Present the result clearly**
   - Report the explicit `priceBasis` (`pre_tax` vs `all_in`), official rate, lowest clean public OTA rate, matched room & cancellation/meal terms, estimated post-claim price (plus cash discount vs loyalty points breakeven where the chain offers both), and any caveats or `bookingConstraints`.
   - Never hardcode chain thresholds, brand multipliers, or member-rate assumptions—report the exact values returned by Lulmar's policy engine and `bookingConstraints`.
