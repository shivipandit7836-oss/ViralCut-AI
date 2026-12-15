# ViralCut Studio

A mobile-first Shorts planning workspace published with GitHub Pages.

## Current features
- Topic, niche, language, audience, duration and style inputs
- Free local template mode that works without an API key
- Optional Gemini AI generation for hooks, timestamped scripts, title ideas, descriptions, hashtags, shot lists, editing notes, thumbnail text and pinned comments
- Copy individual sections or the complete package
- Responsive layout for mobile and desktop

## Use Gemini AI mode
1. Open [Google AI Studio API keys](https://aistudio.google.com/app/apikey) and create your own Gemini API key.
2. Open the published ViralCut Studio website.
3. Paste the key into **Gemini API Key** and enter a Shorts topic.
4. Tap **Build my Shorts package**. Remove the key from the field when finished.

The key is kept only in the current browser page memory (not saved to local storage and not included in the repository). It is sent directly from the browser to Google's Gemini API. Do not use this on a shared/public device. For a public multi-user product, move AI requests behind a server-side endpoint with rate limits and abuse protection; never publish a shared secret in frontend code.

Gemini API availability, free-tier quotas, model access and pricing depend on Google's current account, region and policies. The template mode remains available without an API key.

## Not connected yet
- Live YouTube trend discovery
- Automatic video rendering/export
- User accounts or cloud-saved projects

Do not present generated scripts or unverified claims as researched facts. Check factual claims, music rights and platform policies before publishing.

## Deployment
GitHub Pages deploys the static site from the `main` branch through the workflow in `.github/workflows/deploy.yml`.
