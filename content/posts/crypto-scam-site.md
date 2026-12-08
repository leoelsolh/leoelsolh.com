---
title: Hacked accounts spreading data-harvesting casino sites
date: 2026-12-08
draft: false
slug: weogax-scam-casino-breakdown
summary: A fake MrBeast crypto giveaway spreading through hacked Instagram accounts pointed at weogax[.]com. Here's how I took the kit apart, recon, live traffic, and static analysis, and what it actually does.
---

# **TL;DR**
Twice now, I've been sent some shady crypto site by close friends on Instagram. Both times, it was due to their account being hacked. It seems to be a fake MrBeast crypto giveaway spreading through hacked accounts which funnels people to a crypto casino at weogax[.]com (other occurrences of hacked accounts have shared the domain vuawax[.]com though this domain is not currently alive.) Money goes to the deposit wallets below and likely doesn't come back.
This is deposit-fraud funnel + victim profiling.

# **Hacked Instagram Accounts**
Over the past week or so, I've been sent the same thing by two different people. Two plain screenshots, showing a supposed *MrBeast* giveaway, and a large cash withdrawal of *$3400*. The screenshot shows MrBeast's Twitter account, with a pinned post about how to withdraw the money by going to the url and typing in the promo code *BEAST*. 

### spreads scams to everyone you know
Both occurrences shared the same two images. The newer one has been altered to show the new domain along with a different promo code. These images are then sent to every contact you've messaged previously in order to promote their casino scam even further.

### message received from a hacked account:

<div style="display:flex; gap:1rem; flex-wrap:wrap; align-items:flex-end;">
  <figure style="flex:1; min-width:280px; margin:0;">
    <img src="/images/weogax/lure1.jpg" alt="Fake MrBeast giveaway, promo BEAST" style="width:100%; height:auto;">
  </figure>
  <figure style="flex:1; min-width:280px; margin:0;">
    <img src="/images/weogax/lure2.jpg" alt="Second lure, different domain" style="width:100%; height:auto;">
  </figure>
</div>



# **Data-harvesting Casino Site**
The domain was registered 06/12/2026 and was about a day old as I'm writing this. The site also sits behind Cloudflare, and the origin server runs nginx, rejecting any curl attempt to their endpoints. As I started on some active recon, creating a fake account to see how the behaviour would change. And change it did... 

### what happens when you create an account
Registering at `/api/auth/register` takes email + password and gives you an account ID. This account id is then sent along with session recording information. After registering, the site started beaconing so fast that the server was DoSing itself, with an occasional `429` from sending too many requests. Examining the network tab, you could see the constant flow of POST requests to `/api/session/batch`, one every second or so, each POST sending rrweb session replay information, including mouse movement, DOM elements, etc, all tied to my account id. 

This caught my eye. It's hard to tell what exactly it was beaconing from the devtools alone, so I captured one of the requests in Burp Suite, which gave me this: 

```http
POST /api/session/batch HTTP/2
Host: weogax[.]com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjQ4MjE2NTUsImlhdCI6MTc5NjY3NDUxMiwiZXhwIjoxODI4MjEwNTEyfQ.k3Jq8sR1vD…
Cookie: browser_gate=eyJraW5kIjoicGFzcyIsImV4cGlyZXNBdCI6MTc5NjcxNzIyNn0.pQ7m2N…
Content-Type: application/msgpack
Content-Length: 36682
Accept: application/msgpack
Accept-Language: en-US,en;q=0.9
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:128.0) Gecko/20100101 Firefox/128.0
Origin: https://weogax[.]com
```

So each beacon is ~36KB of msgpack, authenticated with a JWT tied to my account. msgpack is binary, so searching for it in Burp gets you nowhere. I saved the item, stripped the headers, and decoded the body. Out came rrweb:
```json
{
  "replayId": "7c1f9a42-8e3b-4d61-9f2a-15d0c4e8b3aa",
  "seq": 1,
  "events": [
    { "type": 3, "timestamp": 1796674512345,
      "data": { "source": 0, "adds": [/* 272 DOM nodes */], "removes": [ ... ] } },
    { "type": 3, "timestamp": 1796674512760,
      "data": { "source": 1, "positions": [ { "x": 594, "y": 318, "id": 3 } ] } }
  ]
}
```
`source: 0` is a DOM mutation, `source: 1` is a mouse move. So the site is recording your whole session and shipping it back tagged to your account ID.

# **Static Analysis**
Pulling the assets loaded by viewing the site as a registered user, you'll find a main batch of about 40 chunks. Executing obfuscated code is unpredictable, and urlscan.io lets you run a website and all its scripts inside a sandbox for free, although, this didn't show much either. So, I resorted to just decoding strings and using deobfuscation tools to figure out as much as I could about what this site was running.


### The recorder captures everything you type.
rrweb is started with no `maskAllInputs` and no `maskInputOptions`. Its default masks only `<input type=password>`, so every other field is recorded as you type it: card numbers and receiver name on the withdrawal form, crypto addresses, amounts, email, chat messages, promo codes. All tied to your account ID, all while logged in. That's why my home-page batch looked harmless, no inputs on that page. On the withdrawal page it's a different story. Stripped of the obfuscation, the recorder is started roughly like this:

```js
rrweb.record({
    emit(event) { buffer.push(event); },   // flushed to /api/session/batch
    recordAfter: "DOMContentLoaded",
    slimDOMOptions: "all",
    // no maskAllInputs
    // no maskInputOptions
});
```

### Inventories your crypto wallets.
On load, the site scans for ~40 wallet extensions that you might have installed on your browser (MetaMask, Phantom, Trust, Coinbase, OKX, and so on...) using the standard `eip6963` discovery handshake, along with `window.cardano`, and Bitcoin providers. It doesn't connect or request signatures, it just records which ones you have. Basic target profiling, not directly malicious, yet still unwarranted.

### Fingerprints the device
including browser, OS, timezone, locale, languages, and that wallet list, and loads Facebook Pixel for conversion tracking.

### It's built to dodge scanners.
The gate checks for `webdriver`, headless user-agents, a GPU/UA mismatch (a worker reads the WebGL renderer off a hidden canvas so the page can compare), and a hidden `[data-browser-probe]` honeypot element. There's also a server-side kill switch (`disabled: true`) that swaps the whole site for a blank page, handy for hiding from anyone vetting the site.

### The games are rigged by design.
Coinflip, dice, mines, crash and plinko are all scored server-side (`/games/*/bet`, `/reveal`), so the operator decides every outcome. Slots are just Pragmatic Play / Hacksaw iframes.

### It's a reusable kit.
`casinoDomain`, `casinoName`, `fbPixel` and `vipStatus` all come from the server, one backend running multiple casino brands. Which lines up with the second domain some hacked accounts shared (`vuawax[.]com`, now dead).

# **IOCs**

```
Domains
    weogax[.]com            active (as of 08/12/2026 UTC+1 17:30)
    vuawax[.]com            dead 

Infrastructure
    172.67.183.207          Cloudflare
    104.21.40.93            Cloudflare
    Registrar               REG.RU, registered 06/12/2026
    TLS                     Let's Encrypt, issued 06/12/2026

Wallets
    BTC   bc1qnuj3gu3t67k0ckdc9f4acymk8d5xwk484p3msx
    SOL   73VbdEw8S3wNzMcBhcXJvhJdCoipqoyyrQrcXs61KW5U
    ETH   0x1a8cE7b7e00d223D67FE73D122EF7AA3ac4e43D6

Endpoints
    /api/auth/register
    /api/session/batch
    /games/*/bet
    /merchant/create

Promo code
    BEAST
    NEW (dead)
```