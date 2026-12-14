<p align="center">
  <img src="./shree-sakhi-icon.svg" width="84" alt="">
</p>

<h1 align="center">Shree Sakhi</h1>

<p align="center">A place to learn about periods, pregnancy and everyday wellbeing, and to prepare questions for a healthcare visit.</p>

<p align="center">
  <strong><a href="https://shreesakhiiiii.vercel.app/">Visit Shree Sakhi</a></strong> ·
  <a href="https://shreesakhiiiii.vercel.app/tools.html">Explore tools</a> ·
  <a href="https://shreesakhiiiii.vercel.app/#ai-voice">Ask Sakhi</a> ·
  <a href="https://shreesakhiiiii.vercel.app/privacy.html">Privacy</a>
</p>

## Explore the site

| I want to… | Start here |
| --- | --- |
| Read about menstrual health or pregnancy | [Periods](https://shreesakhiiiii.vercel.app/periods.html) · [Pregnancy](https://shreesakhiiiii.vercel.app/pregnancy.html) |
| Find answers to everyday questions | [FAQs](https://shreesakhiiiii.vercel.app/faqs.html) · [Wellbeing](https://shreesakhiiiii.vercel.app/wellbeing.html) · [Care](https://shreesakhiiiii.vercel.app/care.html) |
| Organize questions before an appointment | [Visit summary](https://shreesakhiiiii.vercel.app/tools.html#visit-summary) |
| Ask a question by text or voice | [Ask Sakhi](https://shreesakhiiiii.vercel.app/#ai-voice) offers English, हिन्दी and ગુજરાતી options. Voice support varies by browser and device. Some site content is available only in English. |

> **Health and privacy**  
> Shree Sakhi provides educational information. AI replies and translations can be wrong. For personal medical decisions, consult a qualified healthcare professional.  
> The website has question saving disabled. Text and audio still leave your device for processing when you use AI features. Avoid including identifying details. Read the [privacy policy](https://shreesakhiiiii.vercel.app/privacy.html) and [terms](https://shreesakhiiiii.vercel.app/terms.html).

## Run locally

The pages use HTML, CSS and JavaScript. You can preview them with Python 3 without installing a frontend framework.

```bash
git clone https://github.com/meetbhatt2113/Shree_Sakhi.git
cd Shree_Sakhi
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local homepage](http://127.0.0.1:8000/index.html). On Windows, use `py -3` in place of `python3`.

**If chat returns a 404 locally**, the static server is working as expected. It serves the pages but does not run Vercel rewrites. To test AI locally, configure a development proxy for the routes below and allow the development origin in a separate Worker configuration.

## How the site works

Vercel serves the pages. [site.js](site.js) sends requests to the site's own API paths. [vercel.json](vercel.json) forwards them to the [Cloudflare Worker](sakhi-ai-worker.mjs), which handles predefined replies and calls Groq when needed.

| Browser route | Worker path | Purpose |
| --- | --- | --- |
| `/api/sakhi-ai` | `/` | Answer a text question |
| `/api/sakhi-transcribe` | `/transcribe` | Convert recorded speech to text |
| `/api/sakhi-voice` | `/speech` | Read a response aloud |

The text endpoint accepts `{system, message}` and returns `{reply}` on success. The Worker ignores browser-supplied system instructions.

## Deploy and verify

1. **Configure the Worker.** Deploy [sakhi-ai-worker.mjs](sakhi-ai-worker.mjs) to Cloudflare Workers. Store `GROQ_API_KEY` as a Worker secret. Keep it out of browser code and Git. Set `GROQ_MODEL` only if you need a supported alternative.
2. **Connect the routes.** For a separate deployment, update all three destinations in [vercel.json](vercel.json) and the Worker's allowed origin. Configure rate limiting and provider spending limits before increasing traffic.
3. **Deploy the full site.** Keep the HTML pages, stylesheets, scripts and [service worker](service-worker.js) together. Review the cache version when changing cached assets.
4. **Test the deployed build.** Check mobile navigation, trackers, the visit summary and returning visits. Try text, transcription and playback with fictional examples. Confirm that typing still works when microphone permission is denied. Check browser network requests and error messages without logging sensitive prompts.

<details>
<summary><strong>Before enabling question storage, human support or paid services</strong></summary>

- The current website does not require D1. Before enabling storage, implement explicit consent, retention cleanup and deletion controls together. Review how hosting, AI and analytics providers process data, especially for minors.
- Before promising human replies, provide a staffed inbox, an escalation process and abuse protection. Keep planned features clearly labeled.
- Have qualified reviewers check health content, fixed replies, translations, sources and escalation wording. Verify helpline numbers and hours with the providers. Repeat the 20 representative question checks after deployment. Mock responses cannot establish clinical accuracy.
- Before accepting payments, review pricing, refunds, invoicing, support contacts, privacy and terms. Keep core educational and emergency information accessible without payment.

</details>

## Contribute

[Open an issue](https://github.com/meetbhatt2113/Shree_Sakhi/issues) with the page, language, browser, steps to reproduce and expected result. Use fictional data and redact screenshots. For a content correction, include a source and the wording you suggest.
