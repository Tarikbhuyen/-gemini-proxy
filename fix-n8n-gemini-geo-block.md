# Fixing "User location is not supported" for Google Gemini API in n8n

## The Problem

The n8n Google Gemini(PaLM) Chat Model node fails to connect, showing:

```
Couldn't connect with these settings
Bad Request
```

And the Model dropdown shows "No data" / "Error fetching options."

## Diagnosis Steps

**1. Confirm the API key itself works**, tested from a machine outside the server (e.g., your local PC):

```bash
curl "https://generativelanguage.googleapis.com/v1beta/models?key=YOUR_KEY"
```

If this returns `200 OK` with a model list, the key is valid.

**2. Run the same curl command directly from the n8n server** (SSH into the VPS/container running n8n):

```bash
curl -v "https://generativelanguage.googleapis.com/v1beta/models?key=YOUR_KEY"
```

If this fails with:

```json
{
  "error": {
    "code": 400,
    "message": "User location is not supported for the API use.",
    "status": "FAILED_PRECONDITION"
  }
}
```

then the key is fine — Google is blocking the request based on the **server's IP location**, not the account or key.

**3. Confirm the server's actual location** (don't assume — check it):

```bash
curl https://ipinfo.io/YOUR_SERVER_IP
```

or simply:

```bash
curl ipinfo.io
```

This returns JSON with `country`, `region`, `city`, and `org` — this tells you exactly where Google sees the request coming from.

> In this case, the server turned out to be an Azure VM (`AS8075 Microsoft Corporation`) physically located in **Hong Kong**, which is on Google's list of unsupported regions for the Gemini API.

## Why a Simple Reverse Proxy Attempt (Cloudflare Workers) Didn't Work

The first fix attempted was a Cloudflare Worker acting as a reverse proxy to `generativelanguage.googleapis.com`. This **failed with the same error**, because:

- Cloudflare's free Workers run on whichever **edge location is geographically nearest** to the request that triggers them.
- Since the n8n server was in Hong Kong, Cloudflare routed the Worker execution to its **Hong Kong edge node** — so Google saw the exact same blocked region, just relayed through an extra hop.
- Confirmed via the response header `cf-ray: ...-HKG`.

**Lesson:** an edge/serverless platform that auto-routes to the nearest location does *not* fix a geo-block — you need a platform that lets you **pin a specific, fixed region**.

## The Working Fix: Region-Pinned Reverse Proxy (Render.com)

Unlike Cloudflare Workers, [Render.com](https://render.com) lets you choose a **fixed deployment region** (e.g., Oregon/US West or Frankfurt/EU) rather than routing to the nearest edge. Deploying a small proxy there puts the *actual outbound request to Google* on a US/EU IP, regardless of where the n8n server itself is.

```
n8n server (blocked region) → Render proxy (US/EU) → Google Gemini API
```

Google only ever sees the Render proxy's IP, which is in a supported region.

### Step-by-step

1. **Create a free Render account** at [render.com](https://render.com) — no credit card required for the free tier.

2. **Create a small GitHub repo** (e.g., `gemini-proxy`) with two files:

**`package.json`**
```json
{
  "name": "gemini-proxy",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.19.2",
    "node-fetch": "^2.7.0"
  }
}
```

**`index.js`**
```javascript
const express = require("express");
const fetch = require("node-fetch");

const app = express();
app.use(express.raw({ type: "*/*", limit: "10mb" }));

app.all("*", async (req, res) => {
  try {
    const targetUrl = "https://generativelanguage.googleapis.com" + req.originalUrl;

    const headers = { ...req.headers };
    delete headers.host;
    delete headers["content-length"];

    const response = await fetch(targetUrl, {
      method: req.method,
      headers,
      body: ["GET", "HEAD"].includes(req.method) ? undefined : req.body,
    });

    const body = await response.buffer();
    res.status(response.status);
    response.headers.forEach((value, key) => {
      if (key.toLowerCase() !== "content-encoding") res.setHeader(key, value);
    });
    res.send(body);
  } catch (err) {
    res.status(502).json({ error: "Proxy error", details: err.message });
  }
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Proxy listening on port ${PORT}`));
```

> The proxy doesn't need your API key hardcoded — it just forwards whatever path/query string it receives (including `?key=...`), so the key stays only in n8n's credential settings.

3. **In Render:** click **New → Web Service**, connect the GitHub repo. Render auto-detects it's a Node app.

4. **Set the Region explicitly** to **Oregon (US West)** or **Frankfurt (EU Central)** — do NOT leave it on any "auto/nearest" option. This is the step that actually fixes the geo-block.

5. **Build Command:** `npm install`
   **Start Command:** `node index.js`
   **Instance Type:** Free

6. **Environment Variables:** none required. `PORT` is auto-injected by Render; the API key stays in n8n, not on the proxy.

7. **Deploy.** Render gives you a URL like:
   ```
   https://gemini-proxy-XXXX.onrender.com
   ```

8. **Test from the n8n server:**
   ```bash
   curl "https://gemini-proxy-XXXX.onrender.com/v1beta/models?key=YOUR_KEY"
   ```
   Should return `200 OK` with the full model list.

9. **Update the n8n credential:**
   - Open the **Google Gemini(PaLM) Api account** credential in n8n
   - Change **Host** from `https://generativelanguage.googleapis.com` to `https://gemini-proxy-XXXX.onrender.com`
   - Keep **API Key** unchanged
   - Save

10. **Retry the connection** on the Google Gemini Chat Model node. The Model dropdown should now populate with real options (`models/gemini-2.5-flash`, `models/gemini-2.5-pro`, etc.).

## Known Trade-off: Free Tier Cold Starts

Render's free web services **spin down after ~15 minutes of inactivity**. The first request after idling takes **30–50 seconds** to wake back up before responding.

- Fine for occasional/manual workflow runs.
- Could cause a timeout if your n8n workflow has a short request timeout, or if Gemini calls happen back-to-back with long idle gaps.
- **Mitigation options if this becomes a problem:**
  - Upgrade to a paid Render plan (no sleep).
  - Use a free external cron/uptime service (e.g., cron-job.org) to ping the proxy URL every 10 minutes and keep it warm.

## Security Note

This proxy is an **open relay** — anyone who discovers the URL can send requests through it to Google's Gemini API. However, they would still need your actual API key (sent as `?key=...` in the request) to get a real response, so the practical risk is low. If tighter control is wanted later, a custom header check can be added to the proxy to only accept requests from your n8n server.

## Quick Reference: Why Each Prior Attempt Failed

| Attempt | Result | Why |
|---|---|---|
| Retry / different Google account | Failed | Block is IP-based, not account-based |
| Different API key | Failed | Same reason — key validity isn't the issue |
| Cloudflare Worker proxy | Failed | Free Workers run on nearest edge (still Hong Kong) |
| Render.com proxy, region pinned to US/EU | **Worked** | Real fixed-region server, not edge-routed |

## Root Cause Summary

- n8n server was an Azure VM physically located in **Hong Kong**.
- Google's Gemini API (Generative Language API / AI Studio) blocks requests from a number of countries/regions based on the **calling IP's location**, not the account, billing region, or API key origin.
- The fix requires the *actual outbound request to Google* to originate from a supported region — achieved here via a small proxy server deployed on Render.com with its region explicitly pinned to Oregon (US) or Frankfurt (EU).
