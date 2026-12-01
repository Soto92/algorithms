# Regex Utilities

Thirty small functions that demonstrate practical JavaScript regular expressions. Each file exports a single function via `module.exports`.

## Extraction

| File | What it does | Pattern idea |
| --- | --- | --- |
| `extractEmails.js` | Pull all email addresses out of text. | Character class + `@` + domain + TLD. |
| `extractHashtags.js` | Pull `#hashtags`. | `#[\w]+` with the global flag. |
| `extractMentions.js` | Pull `@mentions`. | `@[\w]+`. |
| `extractNumbers.js` | Pull digit sequences. | `\d+`. |
| `extractURLs.js` | Pull `http(s)://` URLs. | Scheme + host + optional path/query. |

## Transformation

| File | What it does | Pattern idea |
| --- | --- | --- |
| `addThousandSeparators.js` | `1000` → `1,000`. | Lookahead `\B(?=(\d{3})+(?!\d))`. |
| `camelToKebab.js` | `camelCase` → `camel-case`. | Insert `-` before capitals. |
| `kebabToCamel.js` | `kebab-case` → `kebabCase`. | Replace `-.` with the uppercase letter. |
| `normalizeWhitespace.js` | Collapse runs of whitespace. | `\s+` → single space, then trim. |
| `slugify.js` | Build a URL-friendly slug. | Lowercase, replace spaces, strip non-word chars. |
| `stripHTML.js` | Remove tags from HTML. | `<[^>]*>?` (simple; not a full parser). |

## Validation

| File | Validates | Notable rule |
| --- | --- | --- |
| `validateBase64.js` | Base64 strings. | Groups of 4 chars, optional `=` padding. |
| `validateCreditCard.js` | 16-digit card format. | Optional spaces/hyphens; **no Luhn check**. |
| `validateDate.js` | `YYYY-MM-DD`. | Month/day ranges; does not check real calendar days. |
| `validateEmail.js` | Email addresses. | Practical, not RFC-complete. |
| `validateHexColor.js` | `#fff` / `#ffffff`. | Optional `#`, 3 or 6 hex digits. |
| `validateIPv4.js` | `a.b.c.d` with 0–255 octets. | Alternation on each octet. |
| `validateIPv6.js` | Full 8-group IPv6. | Does not cover `::` compression. |
| `validateISBN13.js` | ISBN-10/13-ish format. | **No checksum verification**. |
| `validateLatLong.js` | `lat,long` pairs. | Latitude ±90, longitude ±180. |
| `validateMACAddress.js` | `AA:BB:CC:DD:EE:FF`. | Six hex pairs with `:` or `-`. |
| `validatePassword.js` | Strong password. | ≥8 chars, at least one letter and one digit; no symbol requirement. |
| `validatePhoneNumberUS.js` | US phone numbers. | `123-456-7890`, `(123) 456-7890`, dots/spaces. |
| `validateSlug.js` | URL slugs. | Lowercase alphanumerics separated by single hyphens. |
| `validateSSN.js` | US SSN. | Rejects `000`, `666`, `9xx` areas and zero groups. |
| `validateTime24h.js` | `HH:MM` (24h). | `00:00`–`23:59`. |
| `validateURL.js` | URLs. | Optional scheme; simple host/TLD check. |
| `validateUsername.js` | Usernames. | 3–16 alphanumerics/underscores. |
| `validateUUID.js` | UUIDs. | 8-4-4-4-12 hex. |
| `validateZipCodeUS.js` | US ZIP codes. | 5 digits + optional `-1234`. |

## Regex concepts used

- **Character classes** `[a-z]`, `\d`, `\w`, `\s`.
- **Quantifiers** `+`, `*`, `?`, `{2,}`, `{4}`.
- **Anchors** `^` and `$` for whole-string validation.
- **Groups** `(...)` and non-capturing groups `(?:...)`.
- **Lookahead/lookbehind** `(?=...)`, `(?!...)` — used for password rules and thousand separators.
- **Flags** `g` (global) for extraction, `m` and `i` where relevant.

## Usage

```js
const validateEmail = require("./validateEmail");
const extractEmails = require("./extractEmails");

validateEmail("dev@example.com");            // true
extractEmails("a@b.com and c@d.org");        // ["a@b.com", "c@d.org"]
```

## Caveat

Regex is good for **format** checks, not for proving that a value is real (an email exists, a card is valid, a date exists). Combine with semantic validation: Luhn for cards, a real date parser, DNS/verification for email, and constants for time zones.
