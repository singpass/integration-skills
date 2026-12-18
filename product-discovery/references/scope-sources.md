# Scope sources per product

Pages to look for, by title. Find each through the links in the relevant index; never construct a URL.

- Singpass Login, Myinfo, Sign with Singpass: https://docs.developer.singpass.gov.sg/docs/llms.txt
- Corppass, Myinfo Business: https://docs.corppass.gov.sg/llms.txt (required for these two; if it cannot be fetched, stop)

Append `.md` to a linked page URL for the raw page. No scope list is bundled. A scope that is not on a live page does not go in the brief. If a needed page is not linked from its index, leave out what depends on it.

## Singpass Login
- Singpass Login overview
- Scopes shown in the SDP app-creation wizard
- ID token claims per scope (Parsing the ID token)

## Myinfo
- Myinfo overview
- Myinfo Data Catalog (authoritative) and its category pages
- SDP Allowed Scopes
- Myinfo key principles (display rules: government data un-editable)

Take technical names from the catalog "ID" column and display names from its "Name" column. `openid` is always requested alongside the data scopes.

## Corppass
- Corppass Login overview
- Corppass Standard Scopes
- Corppass Authorization API (FAPI 2.0) integration guide

## Myinfo Business
- Myinfo Business overview and key principles
- Entity Scopes (technical names)
- Person Scopes

Myinfo Business apps are Corppass apps, so `openid` is requested and the Corppass standard scopes are also available.

## Sign with Singpass
No scope list this skill can verify. Point to the Sign overview, How to Onboard our API (Sign V3), the Sign V3 API documentation and the UX guidelines, as linked from the Singpass index.
