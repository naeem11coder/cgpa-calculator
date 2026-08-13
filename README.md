# CGPA Calculator — CUET

A single-file, offline-friendly CGPA calculator built around CUET's official
CGPA formula:

```
CGPA = Σ(Cᵢ · Gᵢ) / Σ(Cᵢ)
```

where `Gᵢ` is the GPA earned in semester *i* and `Cᵢ` is the total credit
hours completed that semester, summed across all 8 semesters.

## Usage

Just open `index.html` in any browser (desktop or mobile) — no install, no
server, no dependencies. Enter each semester's GPA and credit hours, and the
CGPA updates live, along with a gauge showing where it sits on the 0–4 scale.

All data is stored only in the browser's local storage on that device —
nothing is uploaded anywhere.

> **Note:** If you're opening this from a chat app's built-in file preview
> (e.g. WhatsApp's in-app viewer), it may not run JavaScript. Use the share
> icon and choose **"Open in Safari"** / **"Open in Chrome"** (or your
> browser of choice) for it to work correctly.

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under "Build and deployment", set **Source** to `Deploy from a branch`,
   pick the `main` branch and `/ (root)` folder, then save.
4. GitHub will publish it at `https://<your-username>.github.io/<repo-name>/`.

## License

© Muhaiminul Islam, PME 20, CUET
