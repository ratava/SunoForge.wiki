# Privacy & Security

---

## Data Storage

All data in SunoForge is stored **locally in your browser**. Nothing is sent to any SunoForge servers.

| Data | Where stored |
| --- | --- |
| API keys (Google AI Studio, OpenRouter) | Browser `localStorage` (unencrypted) |
| Local LLM server address and auth key | Browser `localStorage` (unencrypted) |
| Song history | Browser `localStorage` |
| UI language preference | Browser `localStorage` |
| Selected model | Browser `localStorage` |

---

## Network Connections

SunoForge only connects to the following external services — and only when you trigger a generation or model fetch:

| Service | When | Purpose |
| --- | --- | --- |
| `generativelanguage.googleapis.com` | Generation / model fetch | Google AI Studio (Gemini) API |
| `openrouter.ai` | Generation / model fetch | OpenRouter API |
| `esm.sh` | Page load | ES module CDN (GoogleGenAI SDK) |
| Your local LLM server address | Generation / model fetch | Local LLM (if configured) |

No telemetry, analytics, or usage data is collected.

---

## API Key Security

> ⚠️ **localStorage is not encrypted.** Anyone with access to your browser's developer tools on your device can read keys stored there.

**Recommendations:**

- Only use SunoForge on trusted personal devices
- Do not share backup files that include your API key
- If you need to remove a saved key, clear the input field and click **Save**
- Use browser profiles or private/incognito mode if sharing a computer

---

## No Server

SunoForge is a completely client-side application. There is no SunoForge backend, login system, or user account. Your songs and settings exist only in your browser.

---

*Previous: [Interface Language](Interface-Language) · Next: [Suno Integration](Suno-Integration)*
