<p align="center"><img src="img/logo.webp" width="96" alt="iloveui logo"></p>

<h1 align="center">iloveui</h1>

<p align="center"><b>A free Claude skill for landing pages that don't look AI-generated.</b><br>
Works in Claude Code and the Claude app. 65 hero styles, three directions, one HTML file checked on 13 screens.</p>

<p align="center">
<a href="https://sakinkumar.github.io/iloveui/"><b>See the site</b></a> ·
<a href="https://sakinkumar.github.io/iloveui/#watch">Watch the demo</a> ·
<a href="#install">Install</a> ·
<a href="SKILL.md">Read the skill</a> ·
<a href="#examples">Examples</a> ·
<a href="#about-the-maker">About</a>
</p>

<p align="center">
<a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-ff2058"></a>
<img alt="Claude skill" src="https://img.shields.io/badge/Claude-skill-1d1d1f">
<img alt="Works in Claude Code" src="https://img.shields.io/badge/Claude%20Code-ready-1d1d1f">
<img alt="65 hero styles" src="https://img.shields.io/badge/hero%20styles-65-1d1d1f">
</p>

<p align="center">
<a href="https://sakinkumar.github.io/iloveui/#watch"><img src="img/readme-video.webp" width="760" alt="Play the 44-second iloveui demo video"></a><br>
<sub><b>Watch the 44-second demo</b> · <a href="https://sakinkumar.github.io/iloveui/media/iloveui-demo.mp4">open the MP4</a> · <a href="https://www.youtube.com/@iloveui">more on YouTube</a></sub>
</p>

---

Ask an AI for a landing page and you usually get the same one: a purple gradient, a centred headline, three feature cards, emoji icons and words like "seamless". **iloveui** is a Claude skill that stops that. You describe your product in one line. It scores your brief against 65 real hero styles, offers three clearly different design directions, builds the one you pick, writes plain copy, then checks the page on 13 screen sizes before handing you a single HTML file.

![Nine of the fifteen example landing pages made with the iloveui Claude skill](img/readme-cover.webp)

## What it fixes

| The problem with AI landing pages | What iloveui does |
| --- | --- |
| Every AI landing page looks the same | Picks from 65 different hero styles, so yours looks designed |
| Colours are picked by industry, so you look like your competitors | Scores mood, story, type and imagery first. Industry counts least |
| You get one design and no choice | You get three clearly different directions and pick one |
| The copy sounds robotic ("unlock", "seamless", "revolutionize") | Blocks 24 overused words and em dashes, writes in plain language |
| The page breaks on phones | Checks 13 screen sizes, from 1920 to 320, and fixes what breaks |
| Buttons are too small to tap | Every button and link is at least 44px |
| People and products are drawn badly in code | Never draws images. Uses an image generator or free stock, labelled as stand-ins |
| Fake reviews, awards and phone numbers | Never invents content. Leaves labelled slots for you to fill |
| A redesign rewrites your words and ignores your brand | Keeps your copy word for word and maps the style to your brand colours |
| A complicated project you can't open | One HTML file with inline CSS. No framework, no build step |
| Every new page looks like the last one | Keeps a style history, so your next page won't repeat your last three |

## How it works

1. **Brief.** Describe your product in a line, or share your current site to redesign.
2. **Taste first.** iloveui scores all 65 hero styles on mood, story, type and imagery. Your industry is the weakest signal.
3. **Three directions.** You see three options that are clearly different, one from outside your category, and pick one. Or blend two.
4. **Build.** It builds the page with real UI, plain copy and your brand colours.
5. **Check.** It tests 13 screen sizes for overflow, overlaps, tap targets and text size, fixes what fails and checks again.
6. **Deliver.** You get one HTML file to open, host or hand to a developer.

### See it work

<table>
<tr>
<td width="50%"><img src="img/gif/brief.gif" alt="Typing a one-line brief for an invoicing app and getting the same purple AI landing page every time"><br><b>1. The problem.</b> Ask any AI for a landing page and you get the default: the same purple page.</td>
<td width="50%"><img src="img/gif/directions.gif" alt="One brief turned into three different directions, then hero styles counting up to 65"><br><b>2. Three directions from 65 styles.</b> One brief, three clearly different pages. You pick one.</td>
</tr>
<tr>
<td width="50%"><img src="img/gif/brand.gif" alt="iloveui keeping your exact words, replacing fake reviews with a placeholder and applying your brand colours"><br><b>3. Your words, your colours.</b> No fake reviews or awards. Your brand colours in the right roles.</td>
<td width="50%"><img src="img/gif/screens.gif" alt="The page being checked on 13 screen sizes from 1920 pixels down to 320"><br><b>4. Checked on 13 screens.</b> From a 1920 monitor down to a 320 phone, fixed until it passes.</td>
</tr>
</table>

## Install

**Claude app**

1. Download [`iloveui.zip`](https://sakinkumar.github.io/iloveui/iloveui.zip).
2. In Claude, open Settings, then Skills, and upload the zip.
3. Ask: *Use iloveui to build a landing page for my product: a habit tracker for night-shift nurses.*

**Claude Code**

```bash
mkdir -p ~/.claude/skills/iloveui && curl -fsSL https://sakinkumar.github.io/iloveui/SKILL.md -o ~/.claude/skills/iloveui/SKILL.md
```

Then ask Claude Code for a landing page. The skill loads on its own when the task needs it.

## Examples

Fifteen landing pages made with iloveui, each in a different style. Open them on the [site](https://sakinkumar.github.io/iloveui/#made).

| Page | What it is | Style |
| --- | --- | --- |
| Ledgerline | Invoices for designers | #55 Editorial Ribbed Glass Grid |
| Kolam | A type foundry in Chennai | #65 Grain Spotlight Mixed Type |
| Field Notes | The monsoon for teachers | #26 Scientific Journal Grid |
| Nightfield | CI log search | #49 Pixel Arrow Glow |
| Turnline | Fleet routing | #47 Light Streak Velocity |
| Stillwater | Sleep ring app | #21 Pastel Glass Dashboard |
| Kiln | Shop profit analytics | #52 Ember Dashboard Flare |
| Northside | Design studio | #12 Split Agency Showcase |
| Switchyard | Support ticket routing | #50 Neural Orb Hub |
| Pairwise | Font pairing tool | #64 Floating Tile Constellation |
| Parcelpost | Shipping label API | #51 Blue Bloom Terminal |
| Twofold | Spend and invest | #53 Dual Glow Pixel Dashboard |
| Ledgerline, Swiss | The recommended option | #02 Swiss Library Dashboard |
| Ledgerline, noir | The unexpected option | #63 Numbered Noir Accordion |
| Ledgerline, wordmark | A big-type option | #58 Wordmark Media Window |

All brands on the example pages are made up for the demos.

## FAQ

**Who made iloveui?**
Sakin Kumar, a product designer with more than 13 years across product, motion and graphic design. He studied 200+ layouts from client work and fine-tuned them into the 65 hero styles the skill uses.

**Do I need design skills to use it?**
No. If you have a little design sense, or none at all, 5 to 10 minutes is enough to see how it works. The skill makes the design calls and explains each one in plain words.

**What is a Claude skill?**
A set of instructions Claude loads when a task needs it. Once iloveui is added, Claude uses it whenever you ask for a landing page or a hero section.

**Do I need to know how to code?**
No. You describe your product, answer one round of questions and get a finished HTML file.

**Can it redesign my existing website?**
Yes. Share the link, the HTML or screenshots. It reads your content first, then asks whether to keep your copy word for word.

**Can I use it with React, Next.js, Framer or Webflow?**
It hands you one HTML file with inline CSS, which is easy to port. Ask Claude to convert it to your stack as a next step.

**Is it free?**
Yes, under the MIT licence.

## What's in this repo

| Path | What it is |
| --- | --- |
| `SKILL.md` | The skill itself. This is the file to edit. |
| `index.html` | The landing page at sakinkumar.github.io/iloveui |
| `examples/` | The 15 example pages shown in the gallery |
| `img/` | Screenshots and thumbnails used by the page |
| `.github/workflows/pages.yml` | Publishes the site and builds `iloveui.zip` on every push |

## Updating

Edit `SKILL.md` or `index.html` and push to `main`. In about a minute the site is live again and `iloveui.zip` is rebuilt from the new `SKILL.md`, so the download is always the latest version.

## About the maker

<img src="img/logo.webp" width="56" align="left" alt="iloveui logo">

**Sakin Kumar** · Product designer, motion and graphic design<br>
[YouTube](https://www.youtube.com/@iloveui) · [LinkedIn](https://www.linkedin.com/in/sakinkumar/) · [sakinkumar.com](https://sakinkumar.com/) · [Dribbble](https://dribbble.com/sakinkumar) · [Behance](https://www.behance.net/sakinkumar)

<br clear="left">

I'm a product designer with more than 13 years across product, motion and graphic design, working with many different clients. Over and over I saw the same thing: the pages that worked were never the loudest ones.

A good landing page isn't about making everything animate. It comes from a layout that fits the product, and from seeing the page the way a visitor does. So I studied more than 200 layouts and compositions from my own work, kept the ones that held up, and fine-tuned them into 65 hero styles.

Then I wrote it all down as a Claude skill. If you have a little design sense, or none at all, spend 5 to 10 minutes with it and you'll know how it works. After that you can make landing pages and templates that look designed, because they were.

### How the skill was built

| Step | Number | What it means |
|---|---|---|
| Studied | **200+** | Layouts and compositions from 13 years of client work |
| Kept and fine-tuned | **65** | Hero styles, each with layout, palette, type, light and one signature move |
| Shown per brief | **3** | Directions picked on taste, one from outside your category |
| Shipped | **1** | HTML file, checked on 13 screen sizes |

**What guided it**

- **Curated, not decorated.** Motion only where it helps. Every layout earned its place on real work.
- **Seen from the visitor's side.** Each style starts with what people see first, read next and tap last.
- **Made for non-designers too.** 5 to 10 minutes to learn. No design words needed.

If iloveui helped you, a star on this repo helps other people find it. New videos go up on [YouTube](https://www.youtube.com/@iloveui).

## Licence

Free to use under the [MIT licence](LICENSE). Use it, change it, share it. Keep the copyright line.
