MissionGrid Cloudflare deployment — session controls update

This package includes the MissionGrid HTML with:
- Supabase authentication sessions stored in sessionStorage, so they normally do not persist after the browser tab/session closes.
- Automatic sign-out after 30 minutes without user activity.
- A timestamp check on page startup/return so a session restored by browser session-restore features is signed out if its last activity is at least 30 minutes old.
- MissionGrid favicon assets.

Before deploying:
1. Confirm public/index.html points at the Supabase project containing the existing MissionGrid data:
   https://vzadfbkaocmaocegghlc.supabase.co
2. This package targets the Cloudflare Worker named "mission-grid" and therefore the URL:
   https://mission-grid.lukarthik67.workers.dev/
3. This uses a static-assets Worker deployment. Do not deploy if your current Worker has other backend code or bindings that need to be preserved.

Deploy on Windows:
1. Extract this ZIP.
2. Open PowerShell in the extracted folder (the folder containing wrangler.jsonc and public/).
3. Run: npx wrangler login (if not already authorized to the correct Cloudflare account).
4. Run: npx wrangler deploy
5. Open the site and hard-refresh (Ctrl+Shift+R). Test in a new private window too.

Notes:
- Session storage is scoped to a browser tab. Closing the tab normally removes the authenticated session; opening another tab generally requires sign-in again.
- Some browsers restore tabs and sessionStorage after restart. The 30-minute inactivity check is designed to sign out such a restored session if its recorded last activity is older than 30 minutes.
- The inactivity timer is client-side behavior, not a replacement for Supabase database Row Level Security (RLS).
