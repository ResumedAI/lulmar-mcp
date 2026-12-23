# Lulmar for Antigravity & MCP

Official Antigravity plugin and remote Model Context Protocol (MCP) integration for **[Lulmar](https://lulmar.com)** (operated by **Resumed, Inc.**).

Save money on direct hotel bookings across 11 global hotel chains (**Marriott Bonvoy**, **ALL - Accor**, **Hilton Honors**, **World of Hyatt**, **IHG One Rewards**, **Shangri-La Circle**, **Choice Privileges**, **Best Western Rewards (BWH)**, **Mandarin Oriental**, **Kempinski**, and **Wyndham Rewards**) while keeping your official loyalty perks—combining verified lower-rate discovery, live multi-channel audits, 24-hour post-booking watches, claim packets, and 5 interactive SEP-1865 MCP Apps.

- **Remote MCP Endpoint (`streamable-http`)**: `https://agents.lulmar.com/mcp`
- **Protocol Support**: MCP `2026-07-28` (stateless core + Apps, Tasks, Events, Skills) with `2025-11-25` compatibility
- **Authentication**: OAuth 2.1 + PKCE (`S256`) + RFC 9728 / RFC 8414 / RFC 7591 (DCR) / Client ID Metadata Documents (CIMD) — zero API keys
- **Links**: [lulmar.com](https://lulmar.com) · [Antigravity Setup Guide](https://lulmar.com/agents/antigravity) · [All Agent Guides](https://lulmar.com/agents) · [How BRG Works](https://lulmar.com/guarantee) · [Privacy Policy](https://lulmar.com/privacy) · [Terms of Service](https://lulmar.com/terms) · [Support](https://lulmar.com/support)

---

## Install in Google Antigravity

### Option 1: Antigravity CLI

```bash
agy plugin install https://github.com/ResumedAI/lulmar-mcp
```

### Option 2: Antigravity App (Manual Global Plugin)

```bash
git clone --depth 1 https://github.com/ResumedAI/lulmar-mcp ~/.gemini/config/plugins/lulmar
```

Antigravity discovers `~/.gemini/config/plugins/lulmar/` automatically without a restart. On your first Lulmar tool call, Antigravity opens your browser to complete OAuth 2.1 sign-in on `lulmar.com`.

### What's Bundled

- **Remote MCP Server (`lulmar_lulmar`)**: Connects to `https://agents.lulmar.com/mcp` with 5 interactive SEP-1865 MCP Apps, including Antigravity's **Lulmar BRG Deals** side pane and **Lulmar BRG Explorer** sidebar entrypoints.
- **3 Progressive Skills**:
  - `lulmar-find-and-audit` — Zero-scrape verified deal discovery, live city scans, 11-chain policy/quote evaluation, and zero-cache pre-booking verification.
  - `lulmar-browser-booking-and-claim` — Direct hotel booking and multi-chain Best Rate Guarantee claim pre-filling inside Antigravity's visible `browser` subagent with strict sign-in, payment, CAPTCHA, and submit takeover gates.
  - `lulmar-watch-and-track` — Encrypted reservation verification, 24-hour server-side price watches, and automated claim tracking.
- **Always-On Safety Rules (`rules/AGENTS.md`)**: Enforces explicit `pre_tax` vs `all_in` price basis, zero-scrape-first tool ordering, credential/PII isolation, and mandatory human takeover before login, payment, CAPTCHA, and final claim Submit.

---

## Quick Setup for Other Clients

Full step-by-step guides live at **[lulmar.com/agents](https://lulmar.com/agents)**:

- **Antigravity**: [lulmar.com/agents/antigravity](https://lulmar.com/agents/antigravity)
- **ChatGPT / ChatGPT Dots**: [lulmar.com/agents/chatgpt](https://lulmar.com/agents/chatgpt) · [lulmar.com/agents/chatgpt-dots](https://lulmar.com/agents/chatgpt-dots)
- **Claude / Claude Duet**: [lulmar.com/agents/claude](https://lulmar.com/agents/claude) · [lulmar.com/agents/claude-duet](https://lulmar.com/agents/claude-duet)
- **Google Gemini Spark**: [lulmar.com/agents/gemini-spark](https://lulmar.com/agents/gemini-spark)
- **OpenClaw / Manus / Grok / Meta Muse / Instinct / Poke**: [lulmar.com/agents](https://lulmar.com/agents)

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "lulmar": {
      "url": "https://agents.lulmar.com/mcp"
    }
  }
}
```

Optionally copy [`cursor/rules/lulmar-brg.mdc`](./cursor/rules/lulmar-brg.mdc) into `.cursor/rules/`.

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "lulmar": {
      "type": "http",
      "url": "https://agents.lulmar.com/mcp"
    }
  }
}
```

---

## Capabilities Exposed

- **19 Consumer Tools**:
  - **Discovery & Catalog ($0 scrape cost)**: `list_verified_brg_deals`, `scan_destination_brg`, `search_hotels`, `get_hotel_detail`
  - **11-Chain Policy & Quote Math**: `get_brg_policy`, `evaluate_brg_quote`
  - **Live Verification & Pre-Booking**: `check_hotel_brg` (supports `mode="prebook"`, `forceFresh=true`, `taskMode=true`), `get_run_status`
  - **Reservations & 24h Watches**: `verify_marriott_order`, `watch_booking`, `list_watches`, `tick_watch`, `cancel_watch`
  - **Profile, Claims & Optional Cloud Browser**: `get_guest_profile`, `update_guest_profile`, `prepare_claim_packet`, `get_claim_status`, `resolve_claim`, `manage_browser_session`
- **5 Interactive MCP Apps (`ui://lulmar/*.html`)**: BRG Audit Workbench, Verified BRG Explorer, Hotel Profile & Rooms, Watch & Claims Console, and Multi-Chain Policy Explorer.
- **SEP-2663 Tasks & SEP-3415 Events**: Asynchronous `taskMode`, `events/stream`, `events/poll`, and HMAC-SHA256 signed Standard Webhooks (`events/subscribe`).
- **Privacy & Safety**: Confirmation numbers and guest PII are encrypted at rest (AES-256-GCM), untrusted third-party HTML is stripped from tool outputs, and booking payment, CAPTCHA, and claim submission always require explicit human confirmation.

---

## Publisher & Support

Operated by **Resumed, Inc.** (1111B S Governors Ave STE 21647, Dover, DE 19904, USA). Support: [lulmar.com/support](https://lulmar.com/support) · `support@lulmar.com`.
