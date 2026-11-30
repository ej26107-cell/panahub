# PanaHub USA 2.0 — preview build

This folder is the **2.0 preview**. Your live site (`panahub-export/`) is unchanged.

## Preview on your Mac (2 minutes)

1. Unzip this folder, e.g. to your Desktop → `panahub-export-v2`.
2. Open **Terminal** (⌘ + Space → type "Terminal" → Enter).
3. Paste these two lines and press Enter:
   ```
   cd ~/Desktop/panahub-export-v2
   python3 -m http.server 8080
   ```
   (If macOS asks to install developer tools, click Install, wait, then run the lines again.)
4. Open **http://localhost:8080** in Chrome or Safari.
5. Stop the preview with **Control + C** in Terminal.

Use the local server, not double-click: opening `index.html` directly (file://) blocks Supabase sign-in and some data.

**Test on your phone:** with the server running, find your Mac's IP (System Settings → Wi-Fi → Details → IP address, e.g. 192.168.1.20) and open `http://192.168.1.20:8080` on a phone on the same Wi-Fi.

### Google / email sign-in on localhost
Supabase only redirects back to approved URLs. To test sign-in locally, add `http://localhost:8080` in Supabase → Authentication → URL Configuration → **Redirect URLs**. Everything else (browsing, map, search, listings) works without it.

## Vercel preview (not production)
1. In your repo, create a branch `panahub-2.0` and replace the site files with this folder's contents.
2. Push the branch. Vercel builds a **Preview** URL automatically (shown on the commit / in the Vercel dashboard). Production is untouched until you merge into your main branch.
3. Add the preview URL to Supabase Redirect URLs to test sign-in there.

## What's new in 2.0
- Cinematic homepage: parade-photo slideshow, staggered headline, universal search (food, businesses, groups, events, resources) with live results, state picker.
- Interactive U.S. map (real state shapes, U.S. Census data) with live counts per state + accessible state list; DMV grouped.
- Category rail, relief strip, horizontal food carousel with 4:3 thumbnails, branded fallbacks, ♡ save, skeleton loading.
- Compact navigation with a mobile/tablet menu drawer.
- First-visit welcome: English/Español (remembered), optional state/city/interests, Google, email, or guest.
- Sign-up: required Terms + Privacy checkbox; marketing email and personalization are separate, optional, unchecked.
- Google sign-ins (and older accounts) are asked for Terms/Privacy once; never auto-subscribed to marketing.
- Dashboard "For you": preferences, picks for your state, saved places, consent switches.
- Motion: scroll reveals, card lift, page fades, menu drops — all off when the device asks for reduced motion.

## Not changed
Supabase project, tables, RLS, `approved_listings_public`, submission forms, admin approvals, jobs, Global Run, relief, parade guide.

## Known limits (need your approval to finish)
- **Saved places** are stored on the device (no `user_favorites` table yet).
- **Consents** are saved on the user's account record (auth metadata). A tamper-proof `consent_records` table + audience dashboard/export need the Part C/E migration.
- **Newsletter without an account** needs the `newsletter_subscribers` table; until then the newsletter card routes to free sign-up.
- **Google Places photos / admin photo manager** need the API key + Part A migration.
