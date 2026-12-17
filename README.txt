J.A.R.V.I.S. CORE v0.2 — FIRST WORKING MILESTONE

What this package does:
- Cloudflare Worker serves the responsive JARVIS dashboard.
- OpenAI-powered chat endpoint with short conversation context.
- Browser speech input (browser support/permission required).
- ElevenLabs voice output when configured; browser speech fallback otherwise.
- Health endpoint reports whether provider secrets are configured.

What is NOT implemented yet:
- Android native companion / background wake-word service.
- "Hey JARVIS" while screen is locked.
- Windows companion agent.
- Device control, long-term memory database, proactive automation.
Do not present these as working until implemented and tested.

DEPLOY
1. Upload/extract this folder into a GitHub repository (keep wrangler.toml, src/, and public/ at repository root).
2. Deploy it as a Cloudflare Worker with Static Assets, not as a plain Pages static-site upload.
3. Add Worker secrets in Cloudflare:
   OPENAI_API_KEY = a newly rotated OpenAI key
   ELEVENLABS_API_KEY = a newly rotated ElevenLabs key (optional)
   ELEVENLABS_VOICE_ID = your chosen voice ID (optional)
   OPENAI_MODEL = gpt-4o-mini (optional variable)
4. Deploy. Open /api/health; aiConfigured should be true.
5. Never put API keys in public/app.js, index.html, GitHub source, or chat messages.

SECURITY
- Use new API keys because keys previously pasted into chat must be considered exposed.
- This prototype has no user login yet. Do not publish a public production endpoint with an active paid API key until authentication and abuse controls are added.
- Device actions are intentionally not exposed by this version.

NEXT BUILD
Phase 2: Android companion app architecture, explicit permissions, foreground service, local wake-word detection and lock-screen behavior subject to Android/OEM restrictions.
