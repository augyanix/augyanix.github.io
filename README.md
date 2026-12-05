# augyanix.github.io

Personal site of **Maadhava Rao** (Augyanix): profile, projects, and free hands-on AI resources from **AI with Augyanix** (Instagram & YouTube). Hosted on GitHub Pages; custom domain `augyanix.in`.

| Page | Path | Notes |
|---|---|---|
| Home | `/` | Profile, work, career "traceroute", teaching, top resources |
| Free resources | `/resources/` | The hub for every reel / DM resource |
| AI Tools | `/ai-tools/` | Hub for the interactive tools (Token Lab, Meaning Meter, Mango Brain). Add each new tool here and in the "Interactive AI tools" group on `/resources/` |
| Token Lab | `/ai-tools/tokenizer/` | Interactive BPE tokenizer. The only page with JavaScript: its CSP allows `script-src 'self'` and its CSS/JS live in the same folder. Mango Brain and Meaning Meter are separate repos served at `/mango-brain/` and `/meaning-meter/` |
| Day 5 · Complete AI Model Playbook | `/playbook/ai-model/` | Self-contained page |
| Day 7 · Ready-Made AI Prompts | `/playbook/prompts/` | Self-contained page |
| Day 14 · Which AI Agent for Which Job | `/playbook/agents/` | Self-contained page; DM page for the Day 14 keyword AGENT. Facts checked on vendor pages Nov 2026: re-check when a vendor renames a product |
| Day 16 · RAG Complete Guide | `/playbook/rag/` | Self-contained page; DM page for the Day 16 keyword RAG. Built from IBM, AWS, Google Cloud, Microsoft, NVIDIA, Anthropic and the 2020 RAG paper (checked 24 Nov 2026; references at the bottom of the page) |
| Day 20 · Which Local AI Model Fits Your Laptop? | `/playbook/local-ai/` | Self-contained page; DM page for the Day 20 keyword LOCAL. Model sizes = Ollama default (Q4_K_M) from ollama.com/library tags pages, cross-checked on Hugging Face (checked 2 Dec 2026): re-check sizes when models update |
| Day 23 · AI Beginner Roadmap: 5 Skills, Python + SQL | `/playbook/python-roadmap/` | Self-contained page; DM page for the Day 23 keyword PYTHON. Matches the creator's final script (five skills countdown, expense tracker, test checklist). TIOBE Nov 2026 numbers and all links checked 5 Dec 2026 |
| AI Topics Summary (Day 1 to Day 12) | `/resources/ten-ai-topics/` | Every series topic in day order + "last 3 reels" summary (`#last-3`); DM page for the podcast special and the Day 12 comment DM. Add each new day here |
| Not found | `404.html` | GitHub Pages serves it for unknown paths |

## How it is built

- Plain static HTML + one stylesheet, `assets/site.css`. No build step, no JavaScript, no trackers.
- Fonts are self-hosted (`assets/fonts/`, Geist and Geist Mono, SIL Open Font License, see `OFL.txt`), so visitors' browsers make no third-party requests.
- Each page sets a strict Content-Security-Policy (`default-src 'none'`, only same-origin styles, fonts and images). Keep styles in `site.css`: inline `style=""` attributes are blocked by design.
- Images: `assets/img/` (card screenshots, avatar, `og.png` share image 1200×630, `favicon.svg`, `apple-touch-icon.png`).
- Search: `sitemap.xml` and `robots.txt`. Add every new page to `sitemap.xml`.

### Adding a resource
1. Put the page at `/playbook/<name>/index.html` (or `/resources/<name>/`).
2. Add a row to `resources/index.html` under the right group, and to the home page's "Free resources" list if it is a top one.
3. Add the URL to `sitemap.xml`.
4. Point the auto-DM reply at the `augyanix.in` URL, never at Notion or another host.

The playbooks are generated in the reel workspace (e.g. `videos/day5-how-an-ai-model-is-built/playbook/build_html.py`); copy the new `site/index.html` into `playbook/<name>/index.html` and push.

## Custom domain: augyanix.in
Hosting stays on GitHub Pages; the domain just points here. Old `augyanix.github.io` links redirect automatically once the domain is set.

Status (12 Nov 2026): the Hostinger verification hold is cleared; nameservers are Hostinger's default (`artemis` / `hermes.dns-parking.com`).

1. **GitHub first:** account Settings → Pages → **Add a verified domain** `augyanix.in`, and add the TXT record it shows in Hostinger DNS. This stops anyone else claiming the domain on GitHub (domain takeover).
2. Hostinger DNS: delete the parking `A @` record, then add `A @ → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153` and `CNAME www → augyanix.github.io`.
3. Check: `dig +short augyanix.in` shows only the 185.199.x.153 addresses.
4. Only then: `echo augyanix.in > CNAME`, commit, push. Repo Settings → Pages → custom domain `augyanix.in` → tick **Enforce HTTPS** once the certificate is issued.
