# Xyron

Xyron is an AI organization founded by developer **Y8R1** with Claude, focused on next-gen artificial intelligence.

- **Nova** — our chatbot model. **NOVA 1** is its first version (a small, early model — not the full Nova). It runs in your browser: conversation, knowledge, math, quiz games, writing, and Wikipedia lookups.
- **Vision** — an image generation model (in development).

Website: https://y8r1.github.io/Xyron/ · Chat with NOVA 1: https://y8r1.github.io/Xyron/nova/

Contact Y8R1 on TikTok: https://www.tiktok.com/@y8r1.am

## Project layout

```
index.html        landing page
nova/index.html   the NOVA 1 chatbot (single file: UI + brain)
assets/logo.jpg   logo
```

NOVA 1 has no server and no external AI model — its "brain" is JavaScript inside `nova/index.html`. When it doesn't know something it can search Wikipedia (the question is sent to Wikipedia; this can be turned off in the Training panel).
