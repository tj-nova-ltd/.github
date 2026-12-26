# TJ NOVA LTD

**London-based AI infrastructure, developer tooling & product design studio.**  
Registered in England & Wales · Company No. `17308318` · D-U-N-S `234953299`  
124-128 City Road, London EC1V 2NX, United Kingdom  
Website: **[tjnovaltd.com](https://tjnovaltd.com/)** · Live AI Status Radar: **[t-j.live](https://t-j.live/)** · Contact: `info@tjnovaltd.com`

---

## Open-Source Developer Tools (MIT · Zero-Dependency · Ready to Run)

Every tool below ships with automated CI tests, zero hidden telemetry, and copy-paste quick starts (CLI, PyPI, GitHub Actions, MCP Servers, or offline browser demos).

| Project | What It Solves | Quick Start | Ecosystem |
|---|---|---|---|
| [**`chroma-gate`**](https://github.com/tj-nova-ltd/chroma-gate) | Stop shipping purple-gradient AI slop — OKLab/OKLCH + APCA perceptual contrast linter, auto-fix foreground suggestions & 10 editorial palettes | `pip install git+https://github.com/tj-nova-ltd/chroma-gate.git` | CLI · **MCP Server** · GitHub Action · Agent Skill |
| [**`free-llm-router`**](https://github.com/tj-nova-ltd/free-llm-router) | Turn free-tier LLM APIs (NVIDIA NIM, Groq, OpenRouter `:free`, Gemini, Cohere, Cerebras) into one resilient OpenAI-compatible local endpoint with tiered 429 cooldown failover | `free-llm-router serve --port 8787` | OpenAI Proxy · SSE · Docker · CLI |
| [**`claude-code-house-rules`**](https://github.com/tj-nova-ltd/claude-code-house-rules) | Stdlib Python guardrails for Claude Code: block hanging Bash commands, keep `MEMORY.md` inside load limits, inject rules by topic & repair broken transcripts | `./install.sh --dry-run` | Claude Code Hooks · Python stdlib |
| [**`roughcut`**](https://github.com/tj-nova-ltd/roughcut) | Turn a folder of AI-generated video shots into a finished cut: dialogue-safe VAD trims, J/L cuts, audio crossfades, `-14 LUFS` mastering & frame QC (`ffmpeg` only) | `pip install roughcut` | **PyPI** · CLI · FFmpeg Pipeline |
| [**`web-sentinel`**](https://github.com/tj-nova-ltd/web-sentinel) | One auditable policy for AI crawlers (allow AI search, block training scrapers), injection defense, rate limits & security headers across Node, Next.js, Cloudflare Workers & Nginx | `npm i github:tj-nova-ltd/web-sentinel` | Node · Next.js · CF Workers · Nginx |
| [**`swiftui-ship-gate`**](https://github.com/tj-nova-ltd/swiftui-ship-gate) | Catch App Store rejections in 2 seconds before `xcodebuild archive`: pure-Python `ITMS-90717` alpha AppIcon check, StoreKit 2, Guideline `5.1.1(v)` Delete Account & Dynamic Island clipping | `pip install git+https://github.com/tj-nova-ltd/swiftui-ship-gate.git` | CLI · **SARIF 2.1.0** · GitHub Action · Skill |
| [**`browser-color-lut-privacy-kit`**](https://github.com/tj-nova-ltd/browser-color-lut-privacy-kit) | Zero-upload browser CIE L\*a\*b\* color transfer engine, WebGL2 3D `.cube` LUT shader pipeline, **12 MIT cinema LUTs** & live offline browser lab | [**Try Live in Browser (0 Bytes Uploaded)**](https://tj-nova-ltd.github.io/browser-color-lut-privacy-kit/) | **GitHub Pages Lab** · WebGL2 · 12 `.cube` LUTs |
| [**`geo-llms-audit-spec`**](https://github.com/tj-nova-ltd/geo-llms-audit-spec) | 0–100 GEO / AI Search visibility auditor (`robots.txt` search vs. training bots, `/llms.txt`, JSON-LD) with one-command `--fix-pack` generator | `python geo_audit_cli.py https://example.com --format table` | CLI · **MCP Server** · GitHub Action |
| [**`ship-gates`**](https://github.com/tj-nova-ltd/ship-gates) | Pre-deploy linter for static sites: detects leaked `.env`/`.git` files behind catch-all 200 routes, `robots.txt` traps, dead links & broken favicons | `pip install ship-gates` | **PyPI** · CLI · GitHub Action |
| [**`tj-stock-commercial-samples`**](https://github.com/tj-nova-ltd/tj-stock-commercial-samples) | 10 free evaluation 4K/2K stock samples (zero recognizable faces or trademarks) + Schema.org `ImageObject(Licensable)` validator | `python tools/validate_licensable_schema.py schema/imageobject-licensable-template.json` | Schema.org · JSON-LD · 4K Samples |

---

## Core Products

| Product | Category | What It Solves | Live URL |
|---|---|---|---|
| **TJ AI Live** | Real-Time AI Status & Model Radar | Live uptime, pricing & latency telemetry across 490+ global AI models and providers. | [https://t-j.live/](https://t-j.live/) |
| **TJ Stock** | Commercial 4K Stock Media | 4,250+ 4K images across 34 curated collections (EHS Safety, Medical & Lab, Architectural Textures) with **zero recognizable faces or third-party trademarks**. | [https://www.t-j.site/](https://www.t-j.site/) |
| **All-in-One Photo Studio** | Privacy-First Browser Photo Lab | 12 essential browser photo tools including client-side CIE L\*a\*b\* Tone Transfer, WebGL real-time grading, ID photo maker & background cutout with zero upload. | [https://photo.tjnova.fun/](https://photo.tjnova.fun/) |
| **Findable** | AI Search & GEO Visibility Audit | Instant 0–100 Generative Engine Optimization audit for ChatGPT, Gemini & Perplexity discoverability with Bot Radar and downloadable fix packs. | [https://www.tjnova.shop/](https://www.tjnova.shop/) |
| **Cast Studio** | Talking-Video Transcript Editor | Automatic removal of long pauses and repeated retakes, clean captions, jump-cut repair, and fast exports on Web & iOS. | [https://caststudio.tjnovaltd.com/](https://caststudio.tjnovaltd.com/) |
| **TJfly** | Passport Visa & Total Trip Cost | Entry rules for 199 passports, official fee sources, and cheapest reference fares across 81 countries in one honest trip total. | [https://tjfly.tjnova.app/](https://tjfly.tjnova.app/) |
| **SWARM 2.0** | One-Thumb Survival Shooter | 4-boss-stage survival roguelite for iPhone & iPad with 12 weapons/evolutions, friend revive by link, offline play, and zero ads. | [https://swarm.t-j.store/](https://swarm.t-j.store/) |
| **BAOZAO** | AI Vent & Stress-Relief Companion | Private, ad-free iOS & Android venting studio with expressive AI chat, smash/punch release, and no mandatory sign-up. | [https://www.baozao.cc/](https://www.baozao.cc/) |
| **SameDay** | Exact Birthday Twin Registry | Discover and message people born on your exact day, month, and year across Web, iPhone, and Android. | [https://sameday.tjnovaltd.com/](https://sameday.tjnovaltd.com/) |
| **Somebody Home** | 3D Real-Time Apartment Companions | Two companions living on a real 24-hour clock inside 3D iPhone diorama apartments who remember your life. | [https://somebodyhome.tjnovaltd.com/](https://somebodyhome.tjnovaltd.com/) |
| **Grumpy Wok** | 3D Triple-Match Wok Puzzle | Hourly worldwide night-market wok levels, 7-slot tray matching, and chef trick defense for iPhone & iPad with zero ads. | [https://zhualaoge.t-j.store/](https://zhualaoge.t-j.store/) |

---

Issues, feature requests, and pull requests are welcome across all open-source repositories. If any of these tools save your team time, leaving a ⭐ helps other developers discover them!
