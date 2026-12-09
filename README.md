<p align="center"><img src="img/logo.webp" width="96" alt="iloveui"></p>

<h1 align="center">iloveui</h1>

<p align="center">A Claude skill for landing pages that don't look generated.<br>
<a href="https://sakinkumar.github.io/iloveui/">See the site</a> · <a href="SKILL.md">Read the skill</a></p>

---

You describe your product in one line. iloveui scores 65 hero styles against your brand, offers three clearly different directions, builds the one you pick, then checks it on 13 screen sizes before handing you a single HTML file.

![Nine of the fifteen example pages made with iloveui](img/readme-cover.webp)

## What it holds itself to

- **65 hero styles**, each with layout, palette, type, light and one signature move.
- **Three directions per brief**, so you choose instead of accepting the first idea.
- **Images are never drawn in code.** Photos come from an image generator or free stock, labelled as stand-ins.
- **A copy lint** that blocks 24 overused words and em dashes.
- **Every tap target at least 44px**, checked on 13 screens from 1920 down to 320.
- **One HTML file** with inline CSS. No framework, no build step.

## Install

**Claude app**

1. Download [`iloveui.zip`](https://sakinkumar.github.io/iloveui/iloveui.zip).
2. In Claude, open Settings, then Skills, and upload the zip.
3. Ask: *Use iloveui to build a landing page for my product: a habit tracker for night-shift nurses.*

**Claude Code**

```bash
mkdir -p ~/.claude/skills/iloveui && curl -fsSL https://sakinkumar.github.io/iloveui/SKILL.md -o ~/.claude/skills/iloveui/SKILL.md
```

## What's in this repo

| Path | What it is |
| --- | --- |
| `SKILL.md` | The skill itself. This is the file to edit. |
| `index.html` | The landing page. |
| `examples/` | The 15 example pages shown in the gallery. |
| `img/` | Screenshots and thumbnails used by the page. |
| `.github/workflows/pages.yml` | Publishes the site and builds `iloveui.zip` on every push. |

## Updating

Edit `SKILL.md` or `index.html` and push to `main`. In about a minute the site is live again and `iloveui.zip` is rebuilt from the new `SKILL.md`, so the download is always the latest version.

## Made by

Designed and built by [Sakin Kumar](https://sakinkumar.com/), a product designer with 12 years across product, motion and graphic design.
[LinkedIn](https://www.linkedin.com/in/sakinkumar/) · [YouTube](https://www.youtube.com/@iloveui) · [Dribbble](https://dribbble.com/sakinkumar) · [Behance](https://www.behance.net/sakinkumar)

## Licence

Free to use under the [MIT licence](LICENSE). Use it, change it, share it. Keep the copyright line.
