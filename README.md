# Would Watch That

**Would Watch That** (`W · W · T`) is a curated cinema, TV, reality, and docuseries discovery web app featuring a 9-panel Filter Studio, Google AI search-grounded curation, an interactive Screening Room detail modal, and full screening-room theme customization — all inside a single zero-build static `index.html`.

**Live App:** [https://watchthat-d7i.pages.dev](https://watchthat-d7i.pages.dev)

---

## Features & Highlights

- **Dual Discovery Search**
  - **Ask Google AI** (Gemini + Google Search grounding) for natural-language prompts, awards queries, and curated recommendations with source citations and quick-prompt starters.
  - **Title Search** for direct TMDB multi-search across movies and TV shows.
- **9-Drop-Box Filter Studio** (with Expand/Collapse All, one-click active filter chips, and `ANY (OR)` / `ALL (AND)` match-mode toggles):
  1. **Format & Style** — Movies, TV Series, Reality Shows, Miniseries, Docuseries, and Talk & Variety, plus visual/narrative styles (Live Action, Anime, Cartoon/Animated, Stop-Motion, Documentary, Musical, Stand-Up Comedy, Black & White/Noir, Anthology).
  2. **Genre** — Dynamic TMDB genres with `ANY`/`ALL` logic.
  3. **Rating, Votes & Language** — Minimum score slider/presets, minimum vote thresholds, and original language selector with quick picks.
  4. **Cast & Stars** — Live TMDB person autocomplete and famous cast quick picks (`ANY`/`ALL` logic).
  5. **Directors & Creators** — Live director/showrunner autocomplete and quick picks (`ANY`/`ALL` logic).
  6. **Studios & Networks** — Studio and TV network autocomplete and quick picks (`ANY`/`ALL` logic).
  7. **Release Era & Year** — Decade/classic era presets and custom `From`–`To` year range.
  8. **Awards & Prestige** — Oscar, Cannes Palme d'Or, Golden Globe, BAFTA, Emmy, Venice Golden Lion, Berlin Golden Bear, Sundance, Criterion Collection, and Indian National Film Award (verified via Google AI + Search Grounding with curated fallbacks).
  9. **Runtime & Streaming** — Runtime presets/custom minutes, 9 streaming regions (`IN`, `US`, `GB`, `CA`, `AU`, `JP`, `KR`, `DE`, `FR`), and availability/provider filters (Subscription, Netflix, Prime Video, Disney+ / Hotstar, Apple TV+, Rent/Buy, Free).
- **Screening Room Detail Modal** — Embedded YouTube trailers (`strict-origin-when-cross-origin` referrer policy to prevent Error 153) with direct YouTube links, regional **Where to Watch** (Stream / Rent / Buy) badges, clickable directors and top cast to filter by talent, and a **More Like This** recommendations strip.
- **Surprise Me & Sorting** — Instant random acclaimed recommendation matching your current filters, plus sorting by Popularity, Highest Rated, Newest Releases, Most Voted, or Box Office Revenue.
- **Persistent Watchlist Drawer** — Save titles to your *Would Watch That List* in `localStorage`, filter by All / Movies / TV & Shows, copy the list to clipboard, and export/import JSON backups.
- **Screening Room Personalization** — 4 themes (*Midnight Slate*, *Pure Obsidian Black*, *Velvet Cinema*, *Matinee Ivory*), 12 accent colours, 3 page layouts (*Theater Studio Grid*, *Editorial Showcase*, *Compact Vault*), 4 font pairings, toggleable Ambient Spotlight & Film Grain effects, and optional local TMDB v3 & Gemini API key overrides.

---

## Mobile & Phone Compatibility

- **Responsive Phone Layouts**: Fine-tuned ergonomics for `360px`–`480px` viewports, `env(safe-area-inset-*)` padding for notched devices and home indicators, touch-friendly `44px+` tap targets (`touch-action: manipulation`), and disabled sticky hover overlays on coarse/touch pointers.
- **Virtual-Keyboard Viewport Stability**: Uses `interactive-widget=overlays-content`, a width-locked `--stable-vh` custom property that ignores vertical keyboard resizes, `16px` input font sizing on mobile/touch devices to prevent iOS Safari auto-zoom, and scroll-position preservation on focus/blur so the screen does not jump when the on-screen keyboard opens or closes.

---

## Tech Stack

- **Frontend**: Vanilla HTML5, CSS3 (custom design tokens), Vanilla JavaScript (ES6+), Tailwind CSS (CDN), Google Fonts
- **APIs**: TMDB v3 API (metadata, credits, videos, regional watch providers) & optional Google Gemini API with Search Grounding
- **Hosting**: Cloudflare Pages ([https://watchthat-d7i.pages.dev](https://watchthat-d7i.pages.dev))

---

## Run Locally

No build step or package installation is required:

1. Open `index.html` directly in any modern browser, **or**
2. Serve the directory with a local HTTP server:
   ```bash
   python -m http.server 8080
   # or
   npx serve .
   ```
3. Visit `http://localhost:8080` in your browser.