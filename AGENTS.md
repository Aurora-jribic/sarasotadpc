# Sarasota DPC site context

Reviewed against the workspace and available session history on 2026-12-30. These notes are context, not a substitute for checking current files and live configuration.

## Sites

- `DPC`: Sarasota Direct Primary Care, https://www.sarasotadpc.com/
- `APC`: Aurora Adult Primary Care, https://www.auroraseniorhealth.com/
- `CLINIC`: Aurora Clinic hub, https://myauroraclinic.com/
- `DOT`: 1111DOT, https://1111dot.com/ and https://1111dot.com/ru/

These are separate business lines; keep their content and claims appropriate to each site. The user-provided office address is 5104 N. Lockwood Ridge Rd Ste. 106, Sarasota FL 34234-3312. Verify current approved details before changing addresses, maps, contact information, fees, hours, or medical claims.

DNS is managed in Route 53 for `1111dot.com` and `myauroraclinic.com`, and in GoDaddy for `sarasotadpc.com` and `auroraseniorhealth.com`. DNS provider does not necessarily mean website host. The user reported all four sites and their sitemaps were set up in Google Search Console on 2026-12-30; verify current indexing and deployment separately.

The shared `../SEO-AUDIT.md` is a historical audit, not a source of current deployment status. Do not put credentials, verification tokens, or patient data in these notes; files in website folders may be deployed publicly.

## Purpose and content

- Sarasota DPC is the membership-based Direct Primary Care practice for individuals, households, and employers. It is distinct from the Medicare-oriented APC practice and the Aurora Clinic hub.
- Current membership content includes founding and standard rates, an initial consultation, midlife health optimization, employer options, and savings. Prices and promotions can change; confirm them before changing or repeating them elsewhere.
- The FAQ distinguishes the provider's Medicare participation from payment for DPC membership services: the site says membership services are not billed to insurance, including Medicare, and links Medicare beneficiaries to APC. Preserve this distinction and verify clinical or insurance claims with the practice.

## Implementation and workflows

- `index.html` is the single scrolling page, with inline CSS, JavaScript, and MedicalClinic JSON-LD. `images/` holds local visual assets; `robots.txt` and `sitemap.xml` support search discovery.
- Main navigation anchors are `#home`, `#about`, `#membership`, `#employer-plans`, `#faqs`, and `#contact`. Preserve the responsive navigation, scroll behavior, and FAQ interactions.
- Appointment buttons use the existing external Elation booking link. Employer and contact sections offer phone and email options, including webmail choices; preserve their destinations and behavior unless asked to change them.
- Preserve the existing visual design and membership-card layout unless the user requests a redesign. Validate changes on desktop and phone, including related links and menus.

## Search and deployment

- Canonical and sitemap use `https://www.sarasotadpc.com/`. A sitemap/robots mismatch was corrected and published in an earlier session; verify current live responses rather than relying on that historical result.
- When changing business details, check visible content, JSON-LD, contact links, maps, and relevant pages on the other sites. Local edits are not proof that changes are published.
