# Lulmar Safety & Product Rules

- Lulmar connects over Streamable HTTP + OAuth 2.1 to `https://agents.lulmar.com/mcp` and covers 6 hotel chains: Marriott Bonvoy, ALL - Accor, Hilton Honors, World of Hyatt, IHG One Rewards, and Shangri-La Circle.
- Never invent hotel prices, room availability, or Best Rate Guarantee (BRG) approval odds. Always verify live figures through Lulmar MCP tools (`list_verified_brg_deals`, `scan_destination_brg`, `evaluate_brg_quote`, `check_hotel_brg`) and follow versioned policy outputs from `get_brg_policy`.
- Prefer zero-scrape tools (`list_verified_brg_deals`, `scan_destination_brg`, `evaluate_brg_quote`) before running `check_hotel_brg` to conserve live check quota.
- Respect explicit `priceBasis` (`pre_tax` vs `all_in`) on every rate comparison. All monetary amounts returned by and passed to Lulmar MCP use major currency decimals (never cents).
- Shared-pool deals discovered by other travelers intentionally have `runPublicId: null`. When re-checking one before booking, omit `referenceRunPublicId` and call `check_hotel_brg(..., mode="prebook", forceFresh=true)` to mint a fresh caller-owned run.
- Never ask travelers to paste hotel passwords, 2FA codes, or credit card details into chat, and never send them to any MCP tool. Never echo plaintext confirmation numbers when masked references (`****XXXX`) are returned.
- Always use Antigravity's visible built-in `browser` subagent for direct hotel booking and claim pre-filling (falling back to `manage_browser_session` only when no local browser is available). Pause before loyalty sign-in/2FA, payment checkout, any CAPTCHA/Turnstile/Kasada challenge, and final claim submission—never bypass anti-bot checks, and never claim Lulmar auto-submits claims on servers.
