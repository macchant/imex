# IMex — Image → Prompt Reverse Engine

Reverse-engineer any image into a high-fidelity, model-specific AI prompt. Client-side. Free. BYO API key for frontier accuracy.

> **Note:** A TypeScript rewrite lives at [`macchant/imex-next`](https://github.com/macchant/imex-next). Standalone companion to [`vectorgen`](https://github.com/macchant/vectorgen).

---

## Why this exists

Most "image-to-prompt" tools use **one** model and dump raw prose. The result: hallucinated artist names, generic captions, wrong target syntax.

IMex is built around four engineering principles:

1. **Ensemble, not single model.** Deterministic pixel analysis + frontier VLM + optional in-browser SigLIP against a curated vocabulary, fused into one schema with calibrated confidence per field.
2. **Ground truth wins.** Aspect ratio, palette, isolation, edge density, EXIF — these are computed in pure JS from pixels and *override* whatever the LLM hallucinates. The VLM is told the ground truth before it answers.
3. **Structured schema, not prose.** The VLM emits a strict JSON schema (subject, style, linework, medium, lighting, mood, composition, negatives) so downstream synthesizers can target any model precisely or export straight to JSON.
4. **Model-specific synthesis.** One schema → **10 target builders** (`Midjourney v6`, `Ideogram`, `Leonardo.ai`, `Flux / Whisk`, `Krea Flux`, `Nano Banana Pro (Gemini 3)`, `Imagen 4`, `Recraft v3`, `SDXL / Pony`, `DALL·E 3`), each formatted with the right flags or natural-language conventions.

---

## Pipeline

1. **Stage 1 — Deterministic pixel analysis (pure JS, ~50ms):**
   - Aspect ratio snapped to common values
   - Perceptual palette via k-means in CIELAB
   - Background isolation & kind detector
   - Vector-likeness score & edge density / linework signal
   - EXIF + AI-generator fingerprint scan
2. **Stage 2a — Frontier VLM (BYO key):** Groq (`Llama 4 Scout / Maverick` — free tier), OpenAI (`gpt-4o-mini` / `gpt-4o`), Anthropic (`claude-sonnet-4-5`), or Google Gemini (`2.5-flash` / `2.5-pro`).
3. **Stage 2b — Local SigLIP (`transformers.js`):** Opt-in zero-shot matching against curated `IMex` / `vectorgen` vocabularies (~80MB cached in browser).
4. **Stage 3 — Confidence-weighted fusion:** Stage 1 wins for AR/palette/isolation; VLM wins for narrative/subject; VLM + SigLIP average for style.
5. **Stage 4 — Model-specific synthesis:** Outputs tuned prompt syntax + optional `--no` vector flags, isolation, knolling, and typography constraints.

---

## Quickstart

### Run locally

Static ES modules — no build step required:

```powershell
npx serve .
# or
python -m http.server 8000
```

Then open `http://localhost:8000`.

### Use it

1. **Drop, browse, or paste** an image (`PNG` / `JPG` / `WEBP` / `GIF`, up to 20MB).
2. **Free mode** works out of the box: Stage 1 pixel analysis runs immediately, and **Extract Prompt** uses the in-browser SigLIP tagger.
3. **Frontier mode (recommended, free tier available):** Click **Settings**, choose **Groq** (free key at `console.groq.com`), OpenAI, Anthropic, or Gemini. Keys stay in `localStorage` and go directly to your chosen provider.
4. Pick your **target model**, toggle options (**Isolated**, **Knolling**, **Typography**, **Force vector**), then **Copy** the prompt or export **JSON**.

---

## Project structure

```text
imex/
├── index.html              # UI shell (Tailwind CDN + custom dark slate CSS)
├── README.md
└── js/
    ├── main.js             # UI controller, state persistence & pipeline orchestration
    ├── analyze.js          # Stage 1 — deterministic pixel & LAB k-means analysis
    ├── vocab.js            # Curated vocabularies + JSON schema
    ├── vlm.js              # Stage 2a — Groq / OpenAI / Anthropic / Gemini
    ├── tagger.js           # Stage 2b — SigLIP zero-shot via transformers.js
    ├── fusion.js           # Stage 3 — confidence-weighted merge
    └── synthesize.js       # Stage 4 — 10 model-specific prompt builders
```

---

## Privacy & security

- **No backend.** Everything runs in your browser.
- **API keys** are stored only in `localStorage` and sent only to the provider you select.
- **Images** never leave your machine in free mode; in frontier mode, a downscaled JPEG (max `1024px`) is sent only when you click Extract.

---

## License

MIT.
