# Personal Color AI · 퍼스널컬러 진단

> Korean 12-Season Personal Color analysis with AI-style mock diagnosis. Built as a single static HTML file — deploys instantly to GitHub Pages.

🎨 **Live demo:** `https://mrfeixiang.github.io/personal-color-ai/`

---

## What this is

A self-contained Personal Color diagnosis web app inspired by Korean Personal Color salons (퍼스널컬러 진단소). Users answer a 4-step lifestyle questionnaire, upload a selfie, and receive:

- **12-season classification** (Spring/Summer/Autumn/Winter × Light/Bright/Muted/Deep)
- **Four-dimensional analysis**: Hue · Value · Chroma · Contrast
- **Drape test simulation** — colors that suit vs. avoid
- **Complete style guide**: Outfit, Hair Color, Makeup, Accessories — each with bilingual (KR/EN) recommendations

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Framework | React 18 (CDN) | No build step needed |
| Compiler | Babel Standalone | JSX runs in-browser |
| Styling | Plain CSS | Predictable, fast |
| Fonts | Cormorant Garamond + Noto Sans KR + DM Mono | Korean salon aesthetic |
| Hosting | GitHub Pages | Free, zero config |

**Total payload**: ~30 KB HTML + CDN React/Babel. No npm, no webpack, no `node_modules`.

---

## Deploy to GitHub Pages

### Step 1 · Create the repo

```bash
# On github.com:
# 1. Click "+" → "New repository"
# 2. Name it: personal-color-ai
# 3. Set to Public
# 4. Don't initialize with README (we'll add our own)
```

### Step 2 · Push the file

```bash
# In a fresh local folder:
git init
git remote add origin https://github.com/mrfeixiang/personal-color-ai.git

# Copy the index.html into this folder, then:
git add index.html README.md
git commit -m "Initial commit: Personal Color AI demo"
git branch -M main
git push -u origin main
```

### Step 3 · Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Branch: **main** · Folder: **/ (root)**
4. Click **Save**
5. Wait ~30 seconds, then visit `https://mrfeixiang.github.io/personal-color-ai/`

That's it. The site is live.

---

## File structure

```
personal-color-ai/
├── index.html      ← entire app in one file
└── README.md       ← this file
```

---

## Demo Mode vs Real AI

The current build is **demo mode**: it generates results based on questionnaire answers using a deterministic mapping (no actual computer vision). This is intentional — calling Anthropic's API directly from the browser would expose your API key to anyone who views the source.

### To enable real AI analysis, you have three options:

#### Option A · Backend proxy (recommended)
Deploy a small Cloudflare Worker / Vercel Edge Function that holds your API key server-side and forwards requests. Then update the frontend's fetch URL.

```js
// Instead of hitting api.anthropic.com directly:
fetch("https://your-proxy.workers.dev/analyze", { ... })
```

#### Option B · BYO API key
Add an input field where users paste their own Anthropic API key. Stored only in the user's browser session (`sessionStorage`), never transmitted to your server.

#### Option C · Static generator only
Keep demo mode. Run real analysis offline (e.g., Claude Desktop with Vision) and curate a database of season types per common photo profile.

---

## Customization

### Change the color palette
All season hex codes are in the `SEASONS` object inside the `<script>` tag. Each season has a `hex` array of 5 colors:

```js
"Spring Warm Light": {
  hex: ["#F9D5A7","#F4A261","#FFBE7A","#FFE5B4","#FFF1DC"],
  ...
}
```

### Add more questions
Append to the `QUESTIONS` array:

```js
{
  id: "lifestyle",
  label: "라이프스타일은?",
  sublabel: "Your lifestyle?",
  options: [ ... ]
}
```

You'll also need to bump the `TOTAL_STEPS` indicator and adjust `step` ranges.

### Switch to dark mode
Change the body background and primary text colors in the CSS:

```css
body { background: #1A1208; color: #FAF7F4; }
.card { background: #2E1E08; }
```

---

## Privacy

- **Photos never leave the browser**. Image upload uses `FileReader` to display the photo locally; nothing is sent to any server in demo mode.
- **No analytics, no cookies, no tracking** baked in.
- If you add a backend proxy later, document its data handling clearly.

---

## License

MIT — feel free to fork, customize, and share.

---

## Credits

- Color theory based on the standard Korean 12-season Personal Color system widely taught in 컬러리스트 certification programs.
- Typography: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond), [Noto Sans KR](https://fonts.google.com/noto/specimen/Noto+Sans+KR), [DM Mono](https://fonts.google.com/specimen/DM+Mono).
- Built with [Claude](https://claude.ai).

---

**Author**: [@mrfeixiang](https://github.com/mrfeixiang)
