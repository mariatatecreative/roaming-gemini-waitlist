# Roaming Gemini pre-launch waitlist page (rough first pass)

Static site for GitHub Pages at roaminggemini.com.au. Direction only: EC's designers refine it and license the fonts.

Preview: https://claude.ai/artifact/EY2sfMH9P7XPkbBaYkenQ7

## Files
- `index.html`: the whole page (hero, High Flyers offer, Meet Roamee, FAQs, final call to action, sign-up and survey pop-up, exit-intent pop-up).
- `assets/Roamee-3D-Explainer.html`: the "How Roamee works" section, Shenea's 3D explainer (source of truth, https://claude.ai/artifact/H8Qmx87JTdUZy99wBxcv48), loaded with `?embed=1`. Only change from her version: "carry case" is now "carry bag". Edit hotspot text in its `HOTSPOTS` array.
- `assets/img/hero-shenea.jpg`: **add this**. Shenea in the pink suit, about 2400px wide. The page shows a placeholder until it exists.
- `CNAME`: tells GitHub Pages the custom domain.

## Before it goes live (settings at the top of the script in index.html)
- `KLAVIYO_PUBLIC_KEY`: the 6-character Public API key (Site ID) from **Shenea's Roaming Gemini** Klaviyo. It's meant to be public. Never paste a private key (starts with `pk_`).
- `KLAVIYO_LIST_ID`: a new list, e.g. "High Flyers Waitlist".
- `INSTAGRAM_URL`, `TIKTOK_URL`: the brand's profile links (the links are hidden until these are filled in).
Until the key and list are set, the page runs in preview mode and saves nothing.

## What Klaviyo receives
1. On "Grab your seat": email + first name, subscribed to the list (source "Waitlist page: main" or "exit pop-up"), plus `rg_referral_code` and `rg_referred_by` if they came from a friend's link.
2. On finishing the check-in: profile properties `rg_work_type`, `rg_work_spots`, `rg_laptop`, `rg_pain`, `rg_pain_other`, `rg_socials`, `rg_goal`, `rg_anything_else`, `rg_high_flyer: true`, and an event "Completed High Flyers Check-in".
Use these for segments (e.g. Mac users get the Mac-Ready Set email) and the welcome flow.

## The Priestley approach, and how it's used here
Daniel Priestley (Oversubscribed, Scorecard Marketing): build demand before launch with a waitlist, make access feel limited and earned, and ask a few questions that tell you who each person is (current situation, what they want, what's in the way, preferred solution, anything else). The answers segment the list and show who is warmest, and you sell to the warmest first at launch.
Here: email first (so we never lose the lead), then six one-tap questions that "check you in" as a High Flyer: work type, where she works, laptop, biggest one-screen pain, which socials, number 1 goal with a bigger setup, plus an optional "anything you'd love us to know".

## Referral and points leaderboard
Not built in v1. Every High Flyer gets a share link (`/?ref=code`) and Klaviyo records who referred whom, so referrals can be counted later. For a live leaderboard with points, the simplest add-on is Viral Loops (or GrowSurf), which syncs with Klaviyo. Points for following on IG/TikTok can't be checked automatically, so they'd be honour-system.

## Going live (GitHub Pages + GoDaddy)
1. Put these files in a GitHub repo (CNAME at the top level), then Settings > Pages > Deploy from branch `main` / root.
2. In GitHub, Settings > Pages > Custom domain: `roaminggemini.com.au`. Tick "Enforce HTTPS" once it's offered (can take up to an hour).
3. GoDaddy > My Products > roaminggemini.com.au > DNS:
   - Delete any existing `A` record for `@` (often "Parked"), and turn off any domain forwarding.
   - Add four `A` records, Name `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - Edit (or add) the `CNAME` record, Name `www`, Value `<github-username>.github.io`
   - Leave MX/email records alone.
4. Wait for DNS (usually under an hour, up to 24).
5. When the Shopify store launches, EC will repoint the domain to Shopify, and this page retires.
