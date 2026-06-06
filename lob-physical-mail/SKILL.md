---
name: lob-physical-mail
description: "Send physical mail (letters, postcards) via Lob.com API. HTML-to-print, international delivery, address verification, tracking. Test mode for free testing."
version: 1.0.0
author: tcsenpai
tags: [mail, physical, postal, lob, letters, postcards]
---

# Lob Physical Mail API

Send real physical letters and postcards via Lob.com's REST API. Supports international delivery, HTML content rendering, merge variables, and tracking.

## Setup

1. Register at https://dashboard.lob.com/register (free, no credit card for Developer plan)
2. Get API key from https://dashboard.lob.com/settings/api-keys
3. Test keys start with `test_`, live keys with `live_`
4. Store key in `~/.hermes/creds/lob.env`:
   ```
   LOB_API_KEY=test_xxxxx
   LOB_API_KEY_LIVE=live_xxxxx
   ```

**Pricing (Developer Plan — Free):**
- 500 mailings/month included
- Letters: ~$0.81/print + postage
- Postcards: ~$0.87/print + postage
- International letters: ~$1.50–2.50 (varies by destination)
- Test mode: completely free, no real mail sent

## API Reference

**Base URL:** `https://api.lob.com/v1`
**Auth:** HTTP Basic — API key as username, empty password

### Send a Letter

```bash
curl -X POST "https://api.lob.com/v1/letters" \
  -u "$LOB_API_KEY:" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "My Letter",
    "use_type": "operational",
    "to": {
      "name": "Recipient Name",
      "address_line1": "123 Main St",
      "address_city": "San Francisco",
      "address_state": "CA",
      "address_zip": "94105",
      "address_country": "US"
    },
    "from": {
      "name": "Sender Name",
      "address_line1": "456 Oak Ave",
      "address_city": "New York",
      "address_state": "NY",
      "address_zip": "10001",
      "address_country": "US"
    },
    "file": "<html><body><h1>Hello!</h1><p>This is a real letter.</p></body></html>",
    "color": false
  }'
```

### Send a Letter with Merge Variables

```bash
curl -X POST "https://api.lob.com/v1/letters" \
  -u "$LOB_API_KEY:" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Personalized Letter",
    "to": { ... },
    "from": { ... },
    "file": "<html><body><p>Dear {{name}},</p><p>{{message}}</p></body></html>",
    "merge_variables": {
      "name": "Alex",
      "message": "Congratulations!"
    },
    "color": false
  }'
```

### Send a Postcard

```bash
curl -X POST "https://api.lob.com/v1/postcards" \
  -u "$LOB_API_KEY:" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "My Postcard",
    "to": { ... },
    "from": { ... },
    "front": "<html><body><h1>Front</h1></body></html>",
    "back": "<html><body><p>Back message</p></body></html>",
    "size": "4x6"
  }'
```

### Get Letter Status

```bash
curl "https://api.lob.com/v1/letters/{letter_id}" \
  -u "$LOB_API_KEY:"
```

### List Recent Letters

```bash
curl "https://api.lob.com/v1/letters?limit=10" \
  -u "$LOB_API_KEY:"
```

### Verify an Address

```bash
# US verification
curl -X POST "https://api.lob.com/v1/us_verifications" \
  -u "$LOB_API_KEY:" \
  -H "Content-Type: application/json" \
  -d '{
    "address": {
      "recipient": "John Doe",
      "primary_line": "123 Main St",
      "city": "San Francisco",
      "state": "CA",
      "zip_code": "94105"
    }
  }'

# International verification
curl -X POST "https://api.lob.com/v1/intl_verifications" \
  -u "$LOB_API_KEY:" \
  -H "Content-Type: application/json" \
  -d '{
    "address": {
      "recipient": "Mario Rossi",
      "primary_line": "Via Roma 1",
      "city": "Rimini",
      "country": "IT"
    }
  }'
```

## Letter Sizes & Options

| Option | Values | Default |
|--------|--------|---------|
| `size` | `8.5x11`, `8.5x14`, `11x17` | `8.5x11` |
| `color` | `true` / `false` | `false` |
| `double_sided` | `true` / `false` | `true` |
| `envelope_type` | `standard`, `flat`, `window` | `standard` |

## CRITICAL: file Parameter Format

The `file` parameter MUST be a **plain JSON string** containing the HTML. NOT an array, NOT an object.

```json
// ✅ Correct — file as string
"file": "<html><body>...</body></html>"

// ❌ Wrong — file as array of objects
"file": [{"content": "<html>...", "type": "text/html"}]

// ❌ Wrong — file as object
"file": {"content": "<html>..."}
```

**Also required:** `"color": true` or `"color": false` — without it, 422 error.

## Address Placement — CRITICAL

**`address_placement` is the #1 source of garbled output.** Lob stamps the address block at the top of the first page. If your HTML content starts too high, it overlaps the address and both become unreadable.

### Available Values

| Value | Behavior | Cost |
|-------|----------|------|
| `top_first_page` (default) | Address block printed at the top of your first page. Your HTML must leave margin. | Standard |
| `insert_blank_page` | Blank address page inserted BEFORE your content. Address on page 1, content on page 2. | +1 page charge |

`bottom_first_page` and `bottom_first_page_center` are **premium/Enterprise-only**.

### Recommended: `top_first_page` with Margin

```html
<div style="margin-top: 220px; padding: 0 40px;">
  <!-- letter content here -->
</div>
```

**Rule of thumb:** `margin-top: 220px` (~2.2 inches) positions content below the address block on a single page.

### Alternative: `insert_blank_page`

Works but wastes a whole page (address on page 1, content on page 2). Use only for debugging or when you can't control margin.

## HTML Content Tips

- Lob converts HTML → PDF → print
- Use inline CSS (no external stylesheets)
- Set page size with `@page { size: letter; margin: 0; }`
- Embed images as base64 or use absolute URLs
- Fonts: use web-safe fonts (Arial, Georgia, Courier) or embed with `@font-face`
- Max file size: 10MB
- Min image DPI: 300

## International Addresses

Lob uses US-style address fields. Map international addresses accordingly:

| Lob Field | Example (Italy) | Example (UK) | Example (Germany) |
|-----------|----------------|--------------|-------------------|
| `address_line1` | "Via Roma 15" | "10 Downing St" | "Friedrichstr. 43" |
| `address_line2` | Apt/suite (optional) | Apt/suite | Apt/suite |
| `address_city` | "Rimini" | "London" | "Berlin" |
| `address_state` | "RN" (province code) | "London" | "BE" |
| `address_zip` | "47900" | "SW1A 1AA" | "10115" |
| `address_country` | "IT" | "GB" | "DE" |

**Note:** `address_state` is required for US addresses. For international, use the local subdivision code where applicable.

## Pitfalls

### API & Auth
1. **`from` address MUST be US** — even for international letters. Lob's print network is US-based. Non-US `from` addresses return 422. Use a US return address (Google HQ `1600 Amphitheatre Parkway, Mountain View, CA 94043` works in test mode).
2. **`use_type` is required** — must be `"operational"` or `"marketing"`. Without it, 422 error.
3. **`color` is required** — must be `true` or `false`. Omitting it returns 422.
4. **`file` must be a raw HTML string** — not an array, not an object.
5. **Test mode = no real mail.** Test keys create letters in the system but they are NEVER physically printed or delivered.
6. **Rate limit:** 10 req/s on live, lower on test.

### Address Placement & Rendering
7. **Address overlap is the #1 failure mode.** Use `top_first_page` with `margin-top: 220px`. `insert_blank_page` works but wastes a page.
8. **`bottom_first_page` is Enterprise-only.**
9. **Lob's HTML renderer is WebKit-based.** Safari renders most similarly. Always preview in Lob's dashboard or send yourself a test print.
10. **Inline CSS only.** No external stylesheets, no `<link>` tags.
11. **Web-safe fonts only for HTML.** Arial, Helvetica, Georgia, Times New Roman, Courier. Custom fonts need `@font-face` with hosted TTF/WOFF.
12. **No edge-to-edge printing.** 1/16" clear space required on all sides.

### Content & Encoding
13. **HTML must be UTF-8.** Special characters work fine.
14. **Max file size: 10MB.** Min 300 dpi for images.
15. **Merge variables:** use `{{variable_name}}` in HTML, pass values in `merge_variables` object.
16. **Letters are B&W by default.** Set `color: true` for color (higher cost).

### Workflow
17. **Always preview before sending at scale.** Send yourself a physical test print — PDF preview ≠ print output.
18. **Logistics delay:** US domestic 3–7 business days, international 2–3 weeks.
19. **QR code on letters:** Lob auto-adds a data matrix barcode for sorting/tracking. This is normal.
20. **Lob auto-formats addresses** — converts to uppercase, standardizes. Don't pre-format.

## Complete Workflow

```bash
# 1. Load API key
set -a; source ~/.hermes/creds/lob.env; set +a

# 2. Write JSON payload to file
cat > /tmp/letter.json << 'EOF'
{
  "description": "My Letter",
  "use_type": "operational",
  "to": {
    "name": "Recipient Name",
    "address_line1": "123 Main St",
    "address_city": "San Francisco",
    "address_state": "CA",
    "address_zip": "94105",
    "address_country": "US"
  },
  "from": {
    "name": "Sender Name",
    "address_line1": "1600 Amphitheatre Parkway",
    "address_city": "Mountain View",
    "address_state": "CA",
    "address_zip": "94043",
    "address_country": "US"
  },
  "file": "<html><head><meta charset=\"UTF-8\"><style>@page { size: letter; margin: 0; } body { font-family: Georgia, serif; font-size: 12pt; line-height: 1.6; color: #1a1a1a; padding: 72px; margin: 0; }</style></head><body><div style=\"margin-top: 220px; padding: 0 40px;\"><p style=\"text-align: right; color: #888;\">June 6, 2026</p><p>Dear Friend,</p><p>This is a test of the Lob physical mail API.</p><p style=\"margin-top: 40px;\">Best regards,<br>Sender</p></div></body></html>",
  "color": false,
  "address_placement": "top_first_page"
}
EOF

# 3. Send
curl -s -X POST "https://api.lob.com/v1/letters" \
  -u "$LOB_API_KEY:" \
  -H "Content-Type: application/json" \
  -d @/tmp/letter.json | python3 -m json.tool
```

## Error Handling

| Code | Meaning | Fix |
|------|---------|-----|
| 401 | Invalid API key | Check key, ensure correct prefix (test_/live_) |
| 403 | Key lacks permission | Use secret key, not publishable |
| 422 | Invalid address / params | Check required fields, address format |
| 429 | Rate limited | Wait and retry, max 10 req/s |
| 500 | Lob server error | Retry after delay |

## Monitoring

```bash
# Check account usage
curl "https://api.lob.com/v1/account" -u "$LOB_API_KEY:"

# List recent letters with tracking
curl "https://api.lob.com/v1/letters?limit=5&include=tracking_events" -u "$LOB_API_KEY:"
```
