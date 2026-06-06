# hermes-lob-mail

Hermes Agent skill for sending physical mail via [Lob.com](https://lob.com) API. Letters, postcards, international delivery, address verification — all from the terminal.

## What It Does

- Send real physical letters and postcards via Lob's REST API
- HTML-to-print rendering (write HTML, Lob prints and mails it)
- International delivery (US, EU, and 200+ countries)
- Address verification (US and international)
- Merge variables for personalized mail at scale
- Test mode for free debugging (no real mail sent)

## Install

**With skills.sh (recommended):**
```bash
npx skills add tcsenpai/hermes-lob-mail
```

**Or manually with Hermes:**
```bash
git clone https://github.com/tcsenpai/hermes-lob-mail.git ~/.hermes/skills/email/lob-physical-mail
```

## Setup

1. Register at https://dashboard.lob.com/register (free, no credit card)
2. Get your API keys from https://dashboard.lob.com/settings/api-keys
3. Store them:
   ```bash
   mkdir -p ~/.hermes/creds
   cat > ~/.hermes/creds/lob.env << 'EOF'
   LOB_API_KEY=test_your_test_key_here
   LOB_API_KEY_LIVE=live_your_live_key_here
   EOF
   ```

## Quick Start

```bash
# Load keys
set -a; source ~/.hermes/creds/lob.env; set +a

# Write your letter as JSON
cat > /tmp/letter.json << 'EOF'
{
  "description": "My First Letter",
  "use_type": "operational",
  "to": {
    "name": "Jane Doe",
    "address_line1": "123 Main St",
    "address_city": "Austin",
    "address_state": "TX",
    "address_zip": "78701",
    "address_country": "US"
  },
  "from": {
    "name": "Your Name",
    "address_line1": "1600 Amphitheatre Parkway",
    "address_city": "Mountain View",
    "address_state": "CA",
    "address_zip": "94043",
    "address_country": "US"
  },
  "file": "<html><head><meta charset=\"UTF-8\"><style>@page{size:letter;margin:0}body{font-family:Georgia,serif;font-size:12pt;line-height:1.6;padding:72px;margin:0}</style></head><body><div style=\"margin-top:220px\"><p>Dear Jane,</p><p>Hello from the terminal!</p><p>Cheers,<br>Your Name</p></div></body></html>",
  "color": false,
  "address_placement": "top_first_page"
}
EOF

# Send it (test mode = free, no real mail)
curl -s -X POST "https://api.lob.com/v1/letters" \
  -u "$LOB_API_KEY:" \
  -H "Content-Type: application/json" \
  -d @/tmp/letter.json | python3 -m json.tool
```

## Key Gotchas

These will save you hours of debugging:

| Issue | Fix |
|-------|-----|
| `file` parameter 422 error | Must be a plain HTML **string**, not an array or object |
| `color` parameter missing | Always include `"color": true` or `"color": false` |
| Content overlaps address | Add `margin-top: 220px` on your content wrapper |
| `from` address rejected | Must be a US address, even for international mail |
| `use_type` missing | Required: `"operational"` or `"pricing"` |

## Address Placement

The `address_placement` parameter controls where the recipient address prints:

- **`top_first_page`** (default) — Address at top of page 1. Your HTML needs `margin-top: 220px` to avoid overlap.
- **`insert_blank_page`** — Separate page for address. Cleaner but costs +1 page.

See `SKILL.md` for full details on all 20+ pitfalls.

## Pricing

Developer plan (free):
- 500 mailings/month
- Letters: ~$0.81/print + postage
- Postcards: ~$0.87/print + postage
- International: ~$1.50–2.50

Test mode: completely free.

## File Structure

```
hermes-lob-mail/
├── README.md
└── lob-physical-mail/          # skill directory (name matches SKILL.md frontmatter)
    ├── SKILL.md                # Main skill file
    └── references/
        └── templates.md        # HTML letter templates
```

## License

MIT
