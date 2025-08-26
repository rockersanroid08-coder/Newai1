
# Blogger ↔️ OpenAI Proxy (Vercel) — Debug Build

This build includes a `/api/ping` endpoint to verify routing. Visiting it in a browser should return JSON `{"ok":true}`.

## Quick test checklist
1. Deploy to Vercel.
2. Open `https://<your-app>.vercel.app/api/ping` in the browser.
   - If you see **JSON**: routing OK.
   - If you see **404**: function not found → check repo structure and Project Root.
3. For `/api/chat`, do a POST with JSON and header `X-Auth-Token`.
