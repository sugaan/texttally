# TextTally — free word counter & password generator

Two client-side tools, no backend, no dependencies:

- `index.html` — word counter: words, characters (±spaces), sentences,
  paragraphs, reading/speaking time, keyword density (stop-word filtered),
  localStorage autosave.
- `password.html` — password generator: `crypto.getRandomValues`, length 8–64,
  character-set options with at-least-one-per-set guarantee, entropy meter.

## Deploy free (GitHub Pages)

```bash
cd ~/texttally
gh repo create texttally --public --source=. --push
gh api repos/{owner}/texttally/pages -X POST -f 'source[branch]=main' -f 'source[path]=/'
```

Base URL in meta tags assumes `ksugaan.github.io/texttally` — sed-replace if different.

## How it makes money

- **AdSense**: "word counter" and "password generator" are among the highest-volume
  utility searches; word counter users (students, writers) dwell for minutes.
- **Affiliates**: password page → password managers (1Password, NordPass, Dashlane
  all run affiliate programs, $10–$50/signup); word counter page → writing tools
  (Grammarly's program pays per install).

## SEO

Both pages ship canonical URLs, OG tags, JSON-LD (WebApplication + FAQPage),
visible FAQs, h1s, plus sitemap.xml and robots.txt. Submit the sitemap in
Google Search Console after deploy.
