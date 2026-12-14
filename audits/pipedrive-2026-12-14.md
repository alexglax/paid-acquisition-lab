# Tracking audit: pipedrive.com

- **Date:** 2026-12-14
- **Scope:** public marketing site, homepage → `/en/register` (free trial). Forms were not submitted.
- **Visitor:** EU (Spain), Chrome, fresh browser profile per pass.
- **Test URL:** `https://www.pipedrive.com/en?utm_source=audit&utm_medium=cpc&utm_campaign=test&gclid=TEST123`

## Summary

Consent is handled cleanly: no ad or analytics tags load before a choice, and "Reject All" is respected.
After "Accept All", gclid and UTMs are captured and survive to the signup page. The problems are in
what fires once consent is given: a Google Ads conversion on every page view, a duplicated GA4
`page_view` on the landing page, and no cookieless Google pings for visitors who reject.

### Top 3 fixes

1. Check that the Google Ads conversion `MrCYCK-1mY8cEIjpvKU_`, which fires on every page view, is a
   **secondary** action and not used for bidding (finding 1).
2. Fire the GA4 `page_view` once on the landing page when consent is accepted (finding 2).
3. Decide on Consent Mode v2 **advanced** mode so Google can model conversions from visitors who
   reject (finding 3).

## Findings

| # | Severity | Finding | Evidence | Fix |
|---|---|---|---|---|
| 1 | High if primary, Low if secondary | Google Ads conversion fires on every page view, typed as purchase | `googleadservices.com/pagead/conversion/16990024840/` with `en=conversion`, `label=MrCYCK-1mY8cEIjpvKU_`, `bttype=purchase`, `value=0` on the homepage load and again on `/en/register` load | In Google Ads → Goals, confirm this action is secondary (observation only). If it is primary, Smart Bidding optimises for page views |
| 2 | Medium | Two GA4 `page_view` events on the landing page, ~330 ms apart, after "Accept All" | Two `region1.analytics.google.com/g/collect` hits, `tid=G-23LL2TCRVT`, `en=page_view`, same `dl`, `epn.timestamp` …8557 and …8885, different `ep.sessionId`. The next page (`/en/register`) sends one `page_view` | In GTM `GTM-NG4SMXM`, fire the GA4 page_view from one trigger only (page load gated by consent, or the consent-update event, not both). Inflated views on the most important page for paid traffic distort landing-page reports |
| 3 | Medium | Consent Mode v2 runs in **basic** mode: no Google requests at all before consent or after "Reject All" | Pass 1 (no choice) and pass 2 (Reject All): zero requests to Google domains. After Accept: `gcs=G111`, `gcd=13r3r3r2r5l1` | Consider advanced mode (cookieless pings with `gcs=G100`) so Google Ads and GA4 can model conversions from EU visitors who reject. Legal sign-off needed; basic mode may be a deliberate choice |
| 4 | Low | Segment `page` payload has a doubled locale in the URL | `dataLayer` "Loaded a Page": `"path":"/en/register"` but `"url":"https://www.pipedrive.com/en/en/register"` | Fix the URL builder for the Segment `page()` call. Downstream tools (Amplitude via Segment) receive a URL that doesn't exist |
| 5 | Low | `signup` event (checkout step 1) pushed twice per `/en/register` view, using the legacy Universal Analytics ecommerce schema | Two `dataLayer` entries `event: "signup"`, `action: "checkout1"`, `ecommerce.checkout.actionField.step: 1`; first with `bot_score: null`, second with `bot_score: 99` | Push once, after the bot score is known. Any tag triggered on `signup` without dedupe counts twice. Move to the GA4 ecommerce schema (`begin_checkout`) |
| 6 | Low (compliance risk) | PartnerStack affiliate script loads before consent and after "Reject All" | `aff.trypipedrive.com/pr/js`, then `partnerlinks.io/pr/grc/…` and `grsm.io/pr/grc/…` (sent with credentials) on every page in passes 1 and 2. Its `__ps_*` cookies are set only after Accept | Load the script only after consent, or document it in the cookie notice as strictly necessary if that is the legal position. Credentialed cross-site requests carry existing affiliate cookies even after Reject |
| 7 | Low | Content Security Policy blocks the Quantcast rules script, so Quantcast loads but its rules don't run | Console after Accept: `Loading the script 'https://rules.quantcount.com/rules-p-7rqmAz5kNu32_.js' violates the following Content Security Policy directive: "script-src …"`, then `QuantJS Error fetching rules.js`. The `script-src` list includes `secure.quantserve.com` but not `rules.quantcount.com` | Add `rules.quantcount.com` to `script-src`, or remove Quantcast if it is no longer used. The CSP and the tag list have drifted apart |

## What works

- No marketing or analytics tags before a consent choice; "Reject All" blocks Google, Meta, LinkedIn,
  Segment and the rest.
- After Accept, gclid is stored in `_gcl_aw=GCL.…TEST123` and passed on Google requests (`gclaw=TEST123`).
- First-party cookie `pd_referrer` stores the landing URL with all UTMs and gclid, and it persists to
  `/en/register`. The signup backend can attach it to the new account.
- Segment is served through first-party subdomains (`cdn-segment.pipedrive.com`,
  `api-segment.pipedrive.com`), so ad blockers drop less data.

## Tag inventory (after "Accept All")

| Category | Tools (observed hosts / IDs) |
|---|---|
| Tag management | GTM `GTM-NG4SMXM` (loaded through a Segment destination), Segment |
| Analytics | GA4 `G-23LL2TCRVT`, Amplitude (Segment plugin), FullStory (`fs_uid` cookie), Optimizely |
| Google ads | Google Ads `AW-16990024840`, Floodlight `DC-14791796`, `DC-8970897` |
| Social ads | Meta (`connect.facebook.net`, `_fbp`), LinkedIn (`snap.licdn.com`, `px.ads.linkedin.com`), TikTok, Reddit, X (`static.ads-twitter.com`, `t.co`), Quora, Xing |
| Other ad tech | Microsoft UET (`bat.bing.com`), Outbrain, Teads, The Trade Desk (`adsrvr.org`), Yahoo, Quantcast, AppNexus (`adnxs.com`), Rubicon, AdsWizz / Podscribe (podcast attribution) |
| Affiliate | PartnerStack (`aff.trypipedrive.com`, `partnerlinks.io`, `grsm.io`) |
| Consent | OneTrust |

Around 70 distinct hosts load on the homepage after Accept.

## Not tested or not visible from outside

- Whether the signup backend reads `pd_referrer` / `_gcl_aw` and sends offline conversions to Google Ads.
- Server-side events (Meta CAPI, LinkedIn CAPI) and deduplication. Meta requests were not inspected for `eid`.
- `_fbc` capture: the test URL had no `fbclid`.
- Whether conversion `MrCYCK-1mY8cEIjpvKU_` is primary or secondary.
- Events after form submission, since no form was submitted.

## Method

Three passes in a fresh Chrome profile (Playwright MCP, `--isolated`):

1. Land with test UTMs and gclid, no consent choice. Record network requests, cookies, localStorage, `dataLayer`.
2. Click "Reject All", go to `/en/register`. Record the same.
3. New profile, land again, click "Accept All", go to `/en/register`. Record the same, plus GA4 and
   Google Ads request parameters (`gcs`, `gcd`, `gclaw`, `label`).

**Human check:** finding 1 was reproduced by hand in a Chrome incognito window with DevTools → Network
(filter `googleadservices`, Payload tab: `en=conversion`, `label=MrCYCK-1mY8cEIjpvKU_`, `bttype=purchase`).
Finding 7 came from that manual session's console. An ad blocker in the browser hides these requests,
so it must be off during the check.
