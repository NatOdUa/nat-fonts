# NAT Fonts — Open-Source Typefaces by NAT.od.ua

Free, self-hostable web & brand typeface families crafted by **[NAT.od.ua Web Engineering Studio](https://nat.od.ua/)** (Odesa, Ukraine).

- **Live Tester & Downloads:** https://nat.od.ua/en/nat-fonts/
- **Українська версія:** https://nat.od.ua/uk/shryfty-nat/
- **Русская версия:** https://nat.od.ua/shrifty-nat/
- **NAT Sans Specimen:** https://nat.od.ua/demo/nat-sans/

---

## Included Families

| Family | Role | Format | Size | Cyrillic & Pan-EU Latin | License |
| --- | --- | --- | --- | --- | --- |
| **NAT Sans v1.003** | Body & UI neo-grotesque | Variable WOFF2/TTF | **47–50 KB** Site WOFF2 / 72–76 KB full | RU/UK/BY + **DE/PL/CS/RO/ES/FR** (`515` glyphs) + **22 GPOS stress anchors** | SIL OFL 1.1 (derived from Roboto Flex) |
| **NAT Gel Vector** | Rounded display headlines & logos | WOFF2 (23–42 KB) + TTF | 23–42 KB WOFF2 (`278` glyphs) | RU/UK + **DE/PL/CS/RO/ES/FR** | Free for web & branding (attribution: NAT.od.ua) |
| **NAT Liquid Vector** | Expressive promo & poster display | Light / Regular / Bold WOFF2/TTF | 25–43 KB WOFF2 (`278` glyphs) | RU/UK + **DE/PL/CS/RO/ES/FR** | Free for web & branding (attribution: NAT.od.ua) |

## Pan-EU Latin Extended Support (v9)
All three families (`NAT Sans` Site WOFF2, `NAT Gel Vector`, `NAT Liquid Vector`) include native vector glyphs for:
- **German (DACH):** `Ä Ö Ü ä ö ü ß ẞ §`
- **Polish:** `Ą Ć Ę Ł Ń Ó Ś Ź Ż ą ć ę ł ń ó ś ź ż`
- **Czech / Romanian / Spanish / French:** `¡ ¿ Č Ď Ě Ň Ř Š Ť Ů Ý Ž č ď ě ň ř š ť ů ý ž Ă Â Î Ș Ț ă â î ș ț À È Ì Ò Ù â ê î ô û ç Ñ ñ`

## Highlights of NAT Sans v1.003
- Harmonized Cyrillic-Latin parametric DNA (`wdth=115`, `XTRA=482`, `YTLC=530`, `YTUC=724`, `YOPQ=86`, `XOPQ=98`).
- Native **Upright + Italic** Variable Web WOFF2s (0% faux-oblique on `<em>`/`<i>`).
- **22 custom `GPOS MarkBasePos` anchors** so Cyrillic stress marks (`а́ о́ у́ е́ и́`) and NFD Ukrainian (`Київ`, `Україна`) render dead-center.
- **10 custom geometric UI & Crypto glyphs** (`₿ ✓ ✔ ✕ ✗ ★ ☆ ↔ ↗ ↘`) + `₴ $ € £ ¥ ₽`.
- Zero clipping (`OS/2 usWinAscent=2717 / usWinDescent=679`, `USE_TYPO_METRICS`).

## Quick CSS Setup

```css
@font-face {
  font-family: 'NAT Sans';
  src: url('nat-sans/NATSans-Upright-Site.woff2') format('woff2-variations'),
       url('nat-sans/NATSans-Upright-Site.woff2') format('woff2');
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}
@font-face {
  font-family: 'NAT Sans';
  src: url('nat-sans/NATSans-Italic-Site.woff2') format('woff2-variations'),
       url('nat-sans/NATSans-Italic-Site.woff2') format('woff2');
  font-weight: 100 900;
  font-style: italic;
  font-display: swap;
}

body {
  font-family: 'NAT Sans', -apple-system, BlinkMacSystemFont, sans-serif;
}
```

## License & Credits
- **NAT Sans v1.002:** [SIL Open Font License 1.1](LICENSE) — Copyright 2026 [NAT.od.ua](https://nat.od.ua/). Derived from Roboto Flex (The Roboto Project Authors).
- **NAT Gel Vector & NAT Liquid Vector:** Free for personal and commercial websites, apps, logos and print with attribution linking back to **[https://nat.od.ua/](https://nat.od.ua/)**.

---
Built with pride in Odesa by **[NAT.od.ua](https://nat.od.ua/)** — Custom OpenCart / WooCommerce stores, Odoo 18 / ERPNext, n8n automation, Chrome Extensions & [NAT Brand Studio](https://nat.od.ua/studio/).
