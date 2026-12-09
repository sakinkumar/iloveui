---
name: "iloveui"
description: "Use when building or redesigning a landing page or hero section: matches the brief to 65 curated hero styles by taste rather than industry cliché, suggests 3 options, asks about copy and motion, then builds the chosen one as single-file HTML with a team of agents split by model for speed and token use."
---

# iloveui · Landing Hero Style Library

A library of 65 hero styles taken from reference shots. For each style it records the layout, colour, type, imagery, focal point, lighting and the one move that makes it work. Use it to suggest 3 style options for a brief, then build the chosen one as a self-contained HTML landing page.

## Agent team & token plan
Build fast by splitting the work across dedicated agents, each on the cheapest model that does its job well. The main session is the **lead** and stays in charge of taste.

| Role | Model | Owns | Returns |
|---|---|---|---|
| Lead (main session) | Opus or Fable | brief, style matching, the 3 options, blend decisions, hero layout and build, merging, final review | the page |
| Copy agent | Sonnet | new copy for all sections under the Copy rules; or, in keep-copy mode, a verbatim extraction of the source site's text into `content.json` (no edits) | `content.json` |
| Image agent | Sonnet | image generator or stock search, download, cutout, crop, WebP export, credits | file paths + credit lines |
| Sections agent | Sonnet | below-the-hero sections from the card's Extend notes, using the lead's CSS tokens and `content.json` | one HTML/CSS fragment |
| Motion agent (only with Subtle or Expressive) | Sonnet | GSAP layer from the Signature motion row and Motion rules | one script block |
| QA agent | Haiku (Sonnet if it must judge screenshots) | viewport sweep, overlap checks, copy-lint, link click test, perf check | a short pass/fail list with selectors and sizes |

How to run it:
- Spawn with the Agent tool and its `model` parameter. Start the copy and image agents in parallel as soon as the style is chosen; start sections and motion once the lead has written the hero and the CSS tokens; run QA last.
- Give every agent a self-contained brief: the style card text, CSS tokens, the copy mode, file paths and the exact output format. Agents never re-read this whole skill and never re-ask the user.
- Agents return compact results (JSON, fragments, paths, hit lists), not essays or full-page rewrites. The lead keeps the single page file and merges.
- Follow-ups go to the same agent with SendMessage so it keeps its context; don't spawn a new one for a fix.
- Keep tiny jobs inline (fewer than about 5 tool calls); spawning costs more than it saves. If the Agent tool isn't available, run the same steps inline in the same order.
- The lead never delegates taste: style choice, palette, type, composition and the final look stay on Opus or Fable.

## Workflow

### 1. Brief
Collect these with AskUserQuestion, and only ask for what the user hasn't already said:
- Product or brand name, and what it does (one line)
- Industry and audience
- Mood words (e.g. calm, bold, clinical, playful, premium)
- Assets on hand: real photos, 3D renders, product UI screenshots, or none
- Scope: hero only, or a full landing page (default: full page)
- Brand colours or fonts that must be kept
- **Redesigning an existing website?** If the user shares their own site (URL, HTML, screenshots or pasted text), read all of its content first, then ask one question in the same AskUserQuestion call as the style options: **Copy**: "Use my existing copy exactly" / "Suggest new copy". Never assume new copy.

### 2. Match: always 3 options
**Style history.** Before matching, check for `iloveui-history.md` in the project or output folder (and any past builds the user mentions). Don't recommend a style used in the last 3 builds for the same brand unless the user asks for it. After delivering, append one line: date, brand, style number, blend (if any).
Score every style on taste first: the mood and attitude the brand wants, the story the hero has to tell, the typographic voice, and whether the imagery it needs is realistic for this brand. Industry is the weakest signal; the "Best for" column is a hint, never a filter. Choose 3 that are clearly different from each other (never 3 of the same archetype), and make at least one of them an unexpected pick from outside the obvious category. Present them with AskUserQuestion. Each option gets:
- Label: `#NN Name`, and `(Recommended)` on the best fit, listed first
- Description: why it fits this brief, the palette in 3–4 hex values, the type pairing, and one trade-off
- Preview: an ASCII wireframe of the hero layout adapted to the user's copy

Ask these two questions in the same AskUserQuestion call as the style question, so the user answers everything in one go:
- **Scope**: Full landing page (Recommended) / Hero only.
- **Motion**: "Do you want motion on the page?"
  - Subtle (Recommended): one orchestrated load sequence (text reveal, visual reveal, floating UI) plus hover micro-interactions.
  - Expressive: Subtle, plus scroll-driven reveals, counters, parallax, the style's signature motion, and pinned sections on full pages.
  - Static: no animation. CSS hover states only.
  Each option's preview gives a 3–4 step timeline of what will move for the chosen style (from the Signature motion table).

### 3. Build
- One `.html` file with inline CSS (and JS only where needed). Google Fonts are allowed. No frameworks.
- Follow the style card exactly: layout, palette relationships, type scale and voice, components, and the **Signature** move. If the user has brand colours, change the hue but keep each colour's value and saturation role (bg, ink, accent, surface).
- **If the user picks an option other than the recommended one,** don't just build their pick. Work out what drew them to it, keep that as the base, and blend in the strengths of the recommended option into one combined template. Say in one line what came from each.
- **Never let the category choose the palette.** Keep the style card's own palette as the starting point. Do not retint toward the category's stock colours (tech/AI → blue or purple, finance → navy, food/restaurant → red or orange, health → green or teal, eco → green, kids → primaries, luxury → black and gold). Brand colours, when given, go in as the accent role only, at the share the style card gives its accent, not as a full repaint.
- For a full page, continue the system below the hero using the card's **Extend** notes. Sections: features → proof/stats → how it works → testimonial → pricing or CTA band → footer.
- Keep each style's native mode (dark stays dark). The user's light-only rule applies to product UI and prototypes, not to these marketing styles.
- Write copy for the user's product. Never reuse the reference's copy or brand names.
- **"Use my existing copy exactly"**: use only the content the user's site provides, word for word: headings, body text, labels, buttons, nav items, prices, numbers, names, punctuation, symbols, emoji and capitalisation. Do not generate, shorten, reword, correct, translate, drop or add any text. Only layout, styling, imagery and motion change, following the chosen template. If the template has a slot the site has no content for, remove the slot instead of writing filler; if the site has content the template has no slot for, add a section in the same style. Before delivering, compare the page's visible text with the source and fix every difference.
- **"Suggest new copy"**: keep the facts (product, prices, numbers, names, claims), focus on the design, and write fresh copy under the Copy rules below.
- If the user chose Subtle or Expressive, apply the **Motion layer** below at that level. Use the style's row in the Signature motion table, and add interactions wherever an element invites one (CTAs, cards, stats, charts, decorative layers).

### 4. Imagery: generated or real stock, never drawn
Never draw people, hands, products, 3D objects, landscapes or clouds in CSS or SVG. Code draws only UI, type, icons, lines, grids and abstract gradients. Every slot where the reference shows a photo or render gets a real image with the same aesthetic, either AI-generated (preferred when a tool exists) or free-licence stock.

**Step 0: check for an image generator first.**
- Look for an image-generation tool in this session with ToolSearch (`generate image`). Known options: Figma `generate_image` (writes into a Figma file; costs Figma AI credits; download the result via its `image.url`), and any connected Higgsfield, OpenAI/ChatGPT image, Ideogram, Replicate, Krea or similar MCP.
- If none is connected, run `SearchMcpRegistry` with ["image generation", "higgsfield", "openai image", "ideogram"] and, if a fit exists, offer it once with `SuggestConnectors` alongside the other questions. If the user skips it or nothing exists, use the stock flow below.
- Paid tools: tell the user it uses credits and ask once before the first generation in a session.
- **Prompt from the style card.** One prompt per slot, built from the card's Imagery & light plus the brand palette: subject, pose and crop, camera (lens, angle), lighting (direction, quality, colour temperature), background (plain/cut-out-ready or full scene), palette hexes as colour words, mood, and composition notes (empty space where the headline sits, focal point position). Add: "no text, no logos, no watermarks". For cutout subjects ask for a plain seamless backdrop. Generic, non-identifiable people only; never a real person, celebrity, brand or known character.
- Generate 2–4 variations, look at each, pick on the same aesthetic rules as below, then apply the Fit/Embed steps. Label generated images in the footer comment as "AI-generated (tool, model)" and list each prompt in the reply so the user can regenerate.

**Stock flow (when no generator is used):**

1. **Brief first.** For each slot, write subject, crop, camera angle, lighting, background, colour mood and focal point, taken from the style card's Imagery & light.
2. **Get inspiration on Cosmos and Pinterest first.** Always open https://www.cosmos.so/explore, and Pinterest search (`pinterest.com/search/pins/?q=<terms>`; it may need the user's signed-in Chrome), in a browser (Claude in Chrome or the built-in browser). The page is rendered by JavaScript, so a plain WebFetch returns an empty shell. Use its search box with the slot's mood (e.g. "hand reaching minimal", "soft window light portrait") and take screenshots of the best boards. Note the aesthetic as concrete words: light direction and quality, colour temperature, background, crop, texture, mood. These words become the search terms for the free sites. Never download, edit or embed images from Cosmos or Pinterest. Pins are other people's copyrighted work with no licence attached, and editing them doesn't change that. Only use them to find the look; then source a free-licence photo that matches and apply the style edits to that (cutout, crop, duotone, tint, grain).
3. **Search free-licence sources, in this order:**
   - **Unsplash:** fetch `https://unsplash.com/napi/search/photos?query=<terms>&per_page=20` (WebFetch, or curl where the network allows) and read `alt_description`, `user.name` and `urls.raw`. Skip `plus.unsplash.com` and Getty Images results, which are paid.
   - **Pexels** (`pexels.com/search/<terms>/`) and **Freepik free photos** as fallbacks. Freepik's free licence requires attribution; never use its Premium assets.
   - Search with the aesthetic words from Cosmos, not just the subject: "hand reaching down white studio background", "woman laptop soft window light minimal", "modern house dusk purple light".
4. **Look before using.** Download the 3–5 best candidates at `?w=1600&q=80&fm=jpg`, view each one, and pick on aesthetic fit: light direction, colour temperature, empty space where the type goes, and a plain background for subjects that need cutting out. Reject anything with visible logos, brand marks or text.
5. **Fit the composition.**
   - Crop with `object-fit:cover` and an `object-position` on the focal point.
   - Tint to the palette with a gradient overlay or `mix-blend-mode`. For duotone cards, use grayscale plus a brand-colour overlay with `multiply` or `screen`.
   - For subjects that overlap type, cut the subject out: use `rembg` when it installs; otherwise key out a plain-background photo with PIL, or blend it with a `mask-image` gradient.
   - Export WebP at about 1600px wide (cards about 800px).
6. **Embed.** Published artifacts cannot load external images, so embed each one as a data URI or upload it to the artifact asset store. Keep the page under about 6MB.
7. **Label them as stand-ins.**
   - Add an "Image credits" line in the footer (photo, photographer, source, licence) and an HTML comment at the top of the file.
   - In the reply, tell the user: "These are third-party stock photos used as stand-ins. They are copyrighted by their photographers, so check the licence and replace them with your own or licensed images before launch."
   - List each image with its slot, source link, and the brief its replacement should match.
   - **Download route when the workspace network blocks image hosts:** open the image URL (e.g. `images.unsplash.com/photo-…?w=1400&q=85&fm=jpg`) in Claude in Chrome. Read the image's bounds with `document.images[0].getBoundingClientRect()`, move the mouse off the image, then use the `zoom` action on that region with `save_to_disk:true`. The saved PNG lands in the workspace (the path is returned) at about 2× resolution, ready for `rembg` and WebP export. Unsplash search also works in that browser (`unsplash.com/s/photos/<terms>?license=free`), so candidates can be judged visually from screenshots.
8. **If the images can't be downloaded at all** (the network blocks the image host): tell the user which photos were picked and why, and offer these options:
   - (a) connect a folder on their computer, so the images can be downloaded there;
   - (b) attach the photos to the chat;
   - (c) a local HTML file that hotlinks the Unsplash URLs, which works when opened in a browser but not in a published artifact.
   Gradient placeholder blocks with `data-brief` are a last resort only, and the reply must say they were used.

**Device mockups (phones, laptops, tablets, screens)**
The product UI inside a device is always live HTML, never a screenshot. Pick the frame in this order:
1. **Free high-quality mockup** that matches the style's light and angle. Sources: Unsplash and Pexels mockup photos ("iphone mockup", "hand holding phone mockup", "laptop mockup desk"), Freepik free mockups (attribution required, never Premium), Anthony Boyd Graphics and ls.graphics free mockups, Mockuuups Studio free tier, and Meta's free device images (design.facebook.com Devices). Check the licence on the download page each time (commercial use, attribution) and put the credit in the footer like any photo. Never use mockups taken from Pinterest, Behance or Dribbble shots.
2. **Clean device frame drawn in code** (rounded body, bezel, dynamic island, side buttons, all sized from one `--pw` variable). This is the default when no mockup fits cleanly; it is sharp at every size and never covers the screen.
3. **Hand-held cutout photo** only when the cutout is clean (no halo, no jagged hair or fingers) and no finger, thumb or shadow covers the content on the screen. If the thumb would cover the focal content, rearrange the screen or switch to option 1 or 2.
Fit rules for any frame:
- Punch the screen area out of the image (alpha mask) and place the live screen HTML behind it, aligned with measured percentages of the image (left, top, width, height, corner radius).
- Size the device from the space available (the same rule as section 4b) so the whole screen, or at least all of its key content, stays inside the hero.
- Match the background to the device: same light direction, a soft contact shadow, and the style's colour field running behind it, so it doesn't look pasted on.
- Annotation dots are placed by script on the real target element inside the screen (measured with getBoundingClientRect after layout and after the entrance animation), never by guessed percentages.

### 4b. Responsive layout rules (build-time)
Heroes with a cutout subject between text columns break on real laptop screens when the subject is sized by width alone. Build them this way:
- **Size the subject from the space available, not just the width.** Subject width = the smallest of: a vw cap (~36vw), a px cap, and (hero height − nav bottom − bottom card height − margin) ÷ the image's aspect ratio. Do it in a small layout script on load, after `document.fonts.ready` and on resize, and write it to CSS variables (`--pw`, `--pb`). Use `min()`/`clamp()` with `vh` as the CSS fallback.
- **Keep text columns clear of the subject.** Side columns (headline, stat) get `width: min(<design width>, var(--colw))`, where `--colw = (wrap width − subject width) / 2 − gutter − ~28px`. Headline font: `clamp(min, min(Xvw, Yvh), max)` so short screens shrink it too.
- **Anchor overlay UI to the subject.** Badges, ring CTAs and chips placed on the subject use `%`/`cqw` of the subject's container (`container-type:inline-size`), with a size cap of ~30cqw, so they can't extend past the subject into the text.
- **Keep the focal detail clear of bottom cards.** When a card overlaps the subject's lower half, set the subject's bottom offset so the focal detail (phone screen, product, face) ends above the card's top: `bottom = cardHeight + 14 − subjectHeight × (1 − focalBottomFraction)`.
- **Reserve the nav.** Subject top must never rise above the nav bottom; cap the subject height to the available space instead.
- **Stack below ~820px.** Switch to a single column: headline → stat → subject → card; hide ghost words that would only show as stray letters; overlay CTAs shrink with `cqw`.

### 5. QA
- Run a viewport sweep, not just three widths: 1920×1080, 1536×864, 1440×900, 1366×768, 1280×720, 1180×820, 1024×768, 900×700, 821×900, 820×1180, 768×1024, 390×844. Short laptop heights (720–868px) are where overlaps appear.
- At each size, check bounding boxes in script, not only by eye: subject body × headline, subject × stat column, overlay CTA × headline, bottom card × focal detail (phone screen, product), subject top × nav bottom, and `scrollWidth > innerWidth`. Fix every hit, then rerun the sweep until all sizes report clean. Look at a screenshot grid of the main sizes as a final check.
- Giant type must scale with `clamp()` and never overflow horizontally. Overlapping layers collapse into a clean stack on mobile.
- Body text meets WCAG AA contrast. Display type over photos gets a scrim or text-shadow if needed.
- No real brand names, logos or award marks. Partner and award rows use neutral placeholder wordmarks.
- With motion: take the screenshots about 2.5s after load, so they show the settled state. Render once more with `reducedMotion:'reduce'` to confirm everything is visible and static. Confirm there are no console errors (CDN loads, SplitText).

- Also check 320×640: no horizontal overflow (`scrollWidth <= innerWidth`) and every tap target at least 44px.
- **Performance**: page weight under about 6MB, images WebP and lazy-loaded below the fold, at most 2 live WebGL/canvas effects, no long tasks over 200ms after load, no layout shift when fonts or images arrive (set width/height or aspect-ratio).
- **Finish gate**: run copy-lint, the viewport sweep, the 320px check, the nav/CTA click test and the perf check together. Fix every hit and rerun, up to 3 rounds. Deliver only when all pass; if something still fails after round 3, deliver and list exactly what is left.

### 6. Deliver
Publish through the Artifact tool when the session has it. Otherwise deliver the file. Then append the build to `iloveui-history.md`.

## Copy rules (no AI slop)
Copy is part of the design. It should sound natural, like a thoughtful person wrote it for this customer, and match the mood of the chosen style.
- **User-centric**: write about what the customer gets, sees or feels, in plain, specific words. Concrete over abstract ("Launch a campaign in one chat", not "Transform your marketing workflow").
- **No buzzwords**: never use unlock, elevate, empower, supercharge, unleash, revolutionize, transform, leverage, streamline, harness, reimagine, redefine, skyrocket, seamless(ly), effortless(ly), cutting-edge, game-changing, next-level, "in today's fast-paced world", "look no further".
- **No AI punctuation tells**: no em dashes, no double dashes (--), no dashes used as pauses; use a full stop, comma or colon. No "Not just X, it's Y" lines, no stacked rule-of-three adjectives, no emoji in headings.
- **Short and honest**: headlines 2 to 8 words; subcopy one or two short sentences; buttons name the action ("Start a campaign"). No invented testimonials, ratings or awards presented as real; label placeholders clearly.
- **Aligned**: headline, subcopy, CTA, card labels, alt text and motion tell one story; tone follows the style card.
- These rules apply to copy Claude writes. With "Use my existing copy exactly", the user's text is used as given, even if it breaks them.
- **No fake real-looking details**: never invent realistic phone numbers, street addresses, postcodes, emails or company registration numbers. Use obvious placeholders (`hello@yourbrand.com`, `+00 000 000 0000`, `Your street, City`) and list them in the reply as items to replace.
- **Copy-lint (automated)**: before delivering, run this on the page and rewrite every hit. In keep-copy mode, report hits to the user but never change their text.
```js
// node lint.js page.html  (needs playwright)
const {chromium}=require('playwright'),path=require('path');(async()=>{
const b=await chromium.launch(),p=await b.newPage();
await p.goto('file://'+path.resolve(process.argv[2]));
const t=await p.evaluate(()=>[document.body.innerText,...[...document.images].map(i=>i.alt),...[...document.querySelectorAll('[aria-label],[title]')].map(e=>e.getAttribute('aria-label')||e.title)].join(' '));
const words=[...new Set((t.match(/\b(unlock\w*|elevat\w*|empower\w*|supercharg\w*|unleash\w*|revolutioni[sz]\w*|transform\w*|leverag\w*|streamlin\w*|harness\w*|reimagin\w*|redefin\w*|skyrocket\w*|seamless\w*|effortless\w*|cutting-edge|game-chang\w*|next-level|fast-paced|look no further|delve\w*|robust|holistic|synerg\w*)\b/gi)||[]).map(w=>w.toLowerCase()))];
const dashes=(t.match(/—|–|--/g)||[]).length;
const notJust=t.match(/not just [^.]{1,40}[,;] (it|we|this)/gi)||[];
console.log(JSON.stringify({words,dashes,notJust}));
process.exitCode=(words.length||dashes||notJust.length)?1:0;await b.close();})();
```
Number ranges use "to" ("2 to 8"), so the dash check stays clean.

## Design rules (no AI slop)
The same applies to visuals. Remove AI-slop patterns even when a reference style contains them:
- Default purple-to-blue gradients, gradient text on every heading, random glowing blobs and orbs with no meaning.
- Sparkle icons, robot or brain imagery, emoji used as icons, generic "AI" badges.
- Glass cards on everything, heavy drop shadows, identical three-card icon rows, everything centred by default.
- Fake logo walls, filler stats and decoration that says nothing about the product.
Keep only elements that carry the brand's idea. The result should feel natural, aesthetic and made for this customer, not generated.

## Navigation & UX basics
Every page must work like a real site, not a static picture. Apply these where they are needed, not everywhere:
- **Nav links to sections**: every nav item points to a real section (`<a href="#features">` with a matching `id`). Scroll is smooth (`html{scroll-behavior:smooth}`, or GSAP ScrollTo when GSAP is loaded) and lands below a sticky nav (`scroll-margin-top` equal to the nav height plus 16px). Turn off smooth scrolling under reduced motion. Highlight the current section in the nav as the user scrolls (IntersectionObserver), using the style card's active state (pill, dot or underline).
- **No dead links**: a nav item with no matching section is either given a section or removed. Footer links, logo (back to top) and CTAs all go somewhere; external links get `target="_blank" rel="noopener"`.
- **Hover and focus states**: buttons, links, cards that are clickable and icon buttons get a clear hover state in the style's own language (colour shift, arrow nudge, underline grow, slight lift) and a visible `:focus-visible` ring. Text links inside paragraphs are underlined or otherwise clearly distinct. Use `cursor:pointer` only on things that are clickable; non-clickable cards get no hover lift.
- **Tooltips only when needed**: icon-only buttons, truncated labels, abbreviations or chart points get a short tooltip (and an `aria-label`). Do not add tooltips to elements that already have visible text.
- **Mobile menu**: below the nav breakpoint, links move into a menu button that opens a full-width panel, closes on link tap, Escape and outside tap, and locks body scroll while open.
- **Forms and inputs** (email pills, search): visible label or placeholder plus `aria-label`, a focus state, and a simple success or error message on submit; never submit to a real endpoint unless asked.
- **Touch and accessibility**: tap targets at least 44px, semantic landmarks (`header`, `nav`, `main`, `section`, `footer`), alt text on images, and hover-only information also reachable by tap or focus.
- Add these to the QA pass: click every nav link and CTA at desktop and mobile widths and confirm it scrolls to the right section without the heading hiding under the nav.

## Global rules
- **Designer's taste, not category templates.** Design every page the way a senior art director would for this specific brief: one clear idea, a deliberate palette, a typographic voice with character, and one memorable move. Before building, check the plan against the obvious category look (e.g. a gradient-blue AI hero, a red-and-wood restaurant, a teal health page, a navy bank). If the plan resembles it, change the palette, type or composition until it doesn't, unless the user explicitly asked for that look.
- The same goes for imagery and icons: avoid category clichés (robots, circuit boards and glowing brains for AI; handshakes for B2B; stethoscopes for health; steaming plates for restaurants). Show the human outcome, the material, or a real product moment instead.
- References contain real brands (sportswear, fashion, GPU, insurer, retail, outdoor, design award). Never reproduce them. Use the user's brand or generic marks.
- Font substitutes (Google Fonts): neo-grotesk → Inter / Inter Tight; geometric → Manrope, DM Sans, Raleway; tech grotesk → Space Grotesk; extended or condensed grotesk → Archivo (wdth 62–125); compressed display → Anton, Oswald, Bebas Neue, Barlow Condensed; editorial serif → Instrument Serif, Fraunces; Didone → Bodoni Moda, Playfair Display; thin luxury serif → Cormorant Garamond; script → Pinyon Script; mono → JetBrains Mono, Space Mono; pixel → Silkscreen.
- Display headlines: `letter-spacing:-0.04em; line-height:0.9`. Uppercase compressed: `line-height:0.85`.
- The hero frame is 100vh, or the content height when it runs taller. Nav sits about 40px from the top edge. Side gutters are 3.5–4% of the width.

## Technique snippets
- **Text behind subject**: headline at z1, cutout at z2, overlay UI at z3. Only part of the word should be hidden (keep at least 70% of the letters readable).
- **Text fade into image**: `background:linear-gradient(#fff 55%,transparent); -webkit-background-clip:text; color:transparent`.
- **Spotlight reveal**: two copies of the headline, one dim (#1f2433) and one bright, with the bright copy masked by `mask: radial-gradient(ellipse at 50% 0, #000 30%, transparent 60%)`.
- **Glass card**: `background:rgba(255,255,255,.08); backdrop-filter:blur(18px); border:1px solid rgba(255,255,255,.18)`.
- **Grain**: an inline SVG `feTurbulence` noise as a fixed overlay at `opacity:.12; mix-blend-mode:overlay`.
- **Hairline grid + crosshairs**: 1px lines at `rgba(255,255,255,.15)` with `+` glyphs at the intersections.
- **Gooey pill CTA**: a pill and a circle with a small connecting neck, made with an SVG path or an overlapping radial mask.
- **Annotation**: a dot plus a 1px leader line to a label. The label is mono or parenthetical: `( no leaks )`.

## Motion layer (GSAP)

### Setup
Use GSAP 3.13. Every plugin is free, including SplitText, ScrambleText, DrawSVG, MotionPath and CustomEase. Load from jsDelivr, pinned, before the inline script:
```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.13.0/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.13.0/dist/SplitText.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.13.0/dist/ScrollTrigger.min.js"></script>
<!-- only when used: DrawSVGPlugin / ScrambleTextPlugin / MotionPathPlugin / CustomEase .min.js from the same folder -->
```

### Rules for natural motion
- **Visible at rest.** Never hide content in CSS. JS sets the from-state with `gsap.from` and `autoAlpha`, so the page stays complete if the script fails.
- **One orchestrated moment.** The hero load sequence lasts 1.8s or less, then the page goes quiet except for slow ambient loops (6s or longer, `sine.inOut`, yoyo, travelling 12px or less).
- **Pause control.** Anything that keeps moving for more than 5s (ambient loops, marquees, canvas effects, auto-rotating carousels) gets a small, styled pause/play button, or stops after one cycle. Loops also pause when off-screen or when the tab is hidden.
- **Restraint.** Never hide body content behind scroll reveals that need scrolling to become readable, never parallax body text, never scroll-jack, no random blinking. Tilt and carousels are allowed only where the style card calls for them, never as default decoration.
- **Choreography order**: nav (0s) → headline (0.15s) → hero visual (0.3s, overlapping) → subcopy and CTA (0.55s) → floating UI cards, staggered (0.8s) → ambient loops start.
- **Motion follows meaning.** Text rises from a mask as if read upward. Objects settle with weight. UI cards arrive from where they connect (from the cloud, along the leader line, from the edge).
- Animate only transforms, opacity and clip-path. Use `filter: blur()` only on 1–2 hero items.
- **Easing tokens**: reveal `expo.out`; move `power3.out`; travel and scrub `power2.inOut`; pop `back.out(1.6)`, for chips, badges and circle CTAs only; loop `sine.inOut`. Never use elastic or bounce on text.
- **Duration tokens**: micro 0.2s, short 0.45s, base 0.8s, long 1.2s. Stagger lines 0.1s, words 0.05s, chars 0.025s, cards 0.12s.
- Never put a CSS `transition` on `transform` for an element GSAP animates. GSAP reads the mid-transition value as the end state and the element sticks offset. For hover lifts, use the separate `translate` or `scale` CSS properties.
- Wrap everything in `gsap.matchMedia()`. Reduced motion means no animation and the final state shown. Under 900px, drop pointer parallax, magnetic effects and pinning, and keep only the reveals.
- Run SplitText after `document.fonts.ready`, with `autoSplit:true` and the animation returned from `onSplit`, so lines re-split correctly on resize.
- **Gradient-clipped text** (`background-clip:text`) breaks when split. Move the gradient onto the split parts: `.h1-line{background:inherit;-webkit-background-clip:text;background-clip:text}`, or animate the unsplit element with clip-path instead.

### Text animation recipes
Pick by type voice. Use at most 2 recipes per page.
| Recipe | Use for | Spec |
|---|---|---|
| Line mask rise (default) | any headline or statement | `SplitText.create(el,{type:'lines',mask:'lines',autoSplit:true,onSplit:s=>gsap.from(s.lines,{yPercent:110,duration:1,ease:'expo.out',stagger:.1})})` |
| Char cascade | short compressed or extended uppercase display | `type:'chars,lines', mask:'lines'`, chars `yPercent:100`, `power4.out`, 0.9s, stagger 0.025s, `from:'start'` (or `'center'` for split headlines) |
| Word blur-in | serif, italic, soft or wellness voices | words `{autoAlpha:0, y:24, filter:'blur(10px)'}` → 0.9s `power3.out`, stagger 0.05s |
| Tracking settle | Didone and luxury serif | the whole line from `letterSpacing:'0.12em', autoAlpha:0` to final over 1.4s `expo.out` |
| Accent word last | mixed sans and italic serif | the rest of the line reveals, then the accent word enters 0.2s later with `skewX:-8 → 0` plus fade |
| Mono scramble | mono labels, annotations, tech | ScrambleText `{text:final, chars:'01#/', speed:.6}`, 0.8s |
| Type-on | AI chat bubbles, agent replies | chars `autoAlpha` stagger 0.015s, then a blinking caret for 0.6s |
| Scroll scrub fill | big About or manifesto paragraphs | words `opacity .15 → 1`, ScrollTrigger `start:'top 75%', end:'bottom 40%', scrub:true` |
| Counter roll | stats (24K+, 89%) | tween `{v:0}` → target over 1.6s `power2.out`. `onUpdate` writes `Intl.NumberFormat` output plus the suffix. Trigger on enter, once |
| Sheen sweep | gradient or metallic headlines | animate `background-position` of a 200%-wide gradient over 1.2s, once |

### Interaction recipes
- **Magnetic CTA**: on pointermove inside the button, `gsap.quickTo(btn,'x'/'y',{duration:.4,ease:'power3'})` to 0.3× the offset. Reset on leave. The arrow nudges +4px.
- **Card tilt**: 4deg or less `rotationX/Y` from the pointer, with `transformPerspective:800`, 0.5s.
- **Pointer parallax**: decorative layers move ±6–14px by depth. The subject layer never moves more than the type.
- **Floating UI**: cards bob 6–10px with offset delays (loop token).
- **Hotspots**: pulsing dot ring (scale 1→1.8, fade, 1.6s repeat), then the leader line draws (DrawSVG, or `scaleX` on a div), then the card slides in.
- **Chart draw**: line paths with DrawSVG `0%→100%` over 1.2s; bars `scaleY` from 0 with `transformOrigin:'bottom'` and stagger 0.04s.
- **Hairline draw**: grid and rule lines `scaleX`/`scaleY` from 0 before the content fades in.
- **Scroll** (Expressive): sections rise 40px and fade on enter; images go from `clipPath:'inset(12% 0 12% 0)'` to `inset(0)`; partner rows become a slow marquee; one pinned section at most per page (e.g. the how-it-works steps).
- **Ken Burns**: full-bleed photos scale 1.08→1 over 2.4s on load, then 1→1.04 scrubbed on scroll.

### Effects library (React Bits as reference only)
https://www.reactbits.dev is the reference catalogue for animated text, backgrounds and components. Its licence (MIT + Commons Clause) forbids redistributing the components, and these pages are vanilla HTML, so **never copy its code or install it**. Use it to pick an effect, then rebuild that effect from scratch with GSAP, CSS, Canvas 2D or a small WebGL fragment shader. Use an effect only where the style card calls for it: at most one background effect plus one text effect per hero, and always with a static fallback for reduced motion and when WebGL is unavailable.

| Need | Reference effect | Rebuild as | Fits styles |
|---|---|---|---|
| Soft colour field | Aurora, Soft Aurora, Grainient, Iridescence | 2–3 blurred radial gradients drifting on `sine.inOut` loops, plus grain overlay | 22, 29, 43, 46, 51 |
| Light beams / god rays | Light Rays, Side Rays, Light Pillar, Beams | conic/linear gradients with `mix-blend-mode:screen`, slow opacity flicker | 15, 45, 48, 52 |
| Speed streaks | Hyperspeed, Laser Flow, Lightfall | Canvas lines from a vanishing point with a trail fade | 47 |
| Pixel / dot field | Dot Grid, Pixel Blast, Dither, Letter Glitch, Faulty Terminal | Canvas grid of glyphs or squares, opacity driven by noise and distance from a glow point; pointer pushes values | 32, 49, 53 |
| Glowing AI orb | Orb, Crystalized Ball, Plasma | Canvas or WebGL sphere: rotating wire arcs + radial glow + dot sprinkle; pulse on data events | 05, 20, 50 |
| Connector beams | Animated beam / Electric Border | SVG paths drawn with DrawSVG, a moving gradient dot along each path | 50, 09, 30 |
| Particles / stars | Particles, Galaxy, Pixel Snow | Canvas points with depth parallax and slow twinkle | 05, 17, 46 |
| Grid motion | Ripple Grid, Grid Distortion, Shape Grid | CSS hairline grid + one ripple ring scaling out | 19, 26, 33 |
| Card hover | Spotlight Card, Glare Hover, Tilted Card, Border Glow | radial gradient following the pointer, 4deg tilt, animated conic border | any card |
| Text | Shiny Text, Blur Text, Split Text, Decrypted Text, Count Up, Rotating Text, True Focus, Gradient Text | the Text animation recipes above (sheen sweep, word blur-in, line rise, mono scramble, counter roll) | per type voice |
| Logo row | Logo Loop | CSS marquee with edge mask, pauses on hover | 46, 51 |
| Cursor | Magnet, Click Spark | magnetic CTA; tiny spark burst on click (8 lines, 0.4s) | CTAs only |

Performance: cap canvases at `devicePixelRatio` 2, pause loops when the tab is hidden or the hero leaves the viewport (IntersectionObserver), and keep each effect under ~3KB of hand-written code.

### Archetype defaults
- A (giant type): char cascade or line rise behind the subject; subject parallax.
- B (full-bleed photo): Ken Burns; floating cards stagger in from the edges.
- C (dashboard): panels stagger; charts draw; counters roll.
- D (grid/bento): hairlines draw, then tiles fade up.
- E (central object): object settles (scale 0.94→1 with y), chips pop out from the object.
- F (split): showcase column scrolls as a vertical marquee; manifesto line rise.

### Signature motion by style
| # | Signature motion |
|---|---|
| 01 | object settles with a green bloom pulse; chips pop out from the object; progress bar fills; chart draws |
| 02 | greeting line rise; panels stagger; bars grow; waffle cells fill in sequence |
| 03 | statement word blur-in; display chars rise from the centre outward; red neural lines draw; CTA circle pops |
| 04 | Ken Burns photo; wisps flow (dash offset loop); stats count up |
| 05 | starfield pointer parallax; render breathes; lens grows along its leader line; mono subtext scrambles |
| 06 | Didone tracking settle; portrait dissolve rises; bottle floats |
| 07 | serif line rise; stadium mask reveals bottom-up; circle CTA pops; pills drop into jar loop |
| 08 | concentric circles draw; pins pulse, leader draws, mono price scrambles; bubbles drift |
| 09 | HUD cards slide in from the edges with blur; metrics count; bars grow; compass sways |
| 10 | headline rise; search pill expands; chips stagger; vertical hairline draws |
| 11 | clouds drift; doodle wings flap (rotate yoyo); chars pop with `back.out` (the one allowed exception); card slides in |
| 12 | showcase column vertical marquee; manifesto line rise; input pill expands |
| 13 | scattered words fly in from their own sides; blurred figure breathes; timeline draws and dots light up in sequence |
| 14 | dashed guides draw; serif line rise; badge counts; process path dots step |
| 15 | spotlight cone sweeps in to reveal the headline; spotlight follows the pointer slightly |
| 16 | scan line sweeps the render; annotation dots pop; chart draws; AI conclusion types on |
| 17 | stars twinkle; italic words drift in from left and right with blur; jar and capsule float |
| 18 | chars rise behind the subject; product card rises from behind the hill; neon CTA ring pulses |
| 19 | grid hairlines draw; figure glow pulses; Hot/Cold arcs draw; chart draws |
| 20 | paper planes fly in along dashed paths (MotionPath); clouds parallax; card rises from clouds; orb spins |
| 21 | wreath rotates slowly; score counts up; charts draw; glass cards blur in |
| 22 | ribbon flows (gradient shift); molecule floats and rotates; phone tilts in |
| 23 | hand slides down, keycap presses (y plus squash), CTA springs; giant chars rise |
| 24 | product drops and settles; parenthetical annotations type on; headline chars rise under the product; corner dots blink |
| 25 | silhouette parallax; gradient headline sheen; tabs auto-cycle; cards fan in |
| 26 | crosshair grid draws; ghost headline scroll parallax; cells float; stat counts |
| 27 | pills pop in stagger to form the cloud; hand and phone rise; headline line rise |
| 28 | staggered words slide; inline rule draws; planet orbits; LIVE dot pulses |
| 29 | portrait unblurs out of the haze; ripple arcs pulse from the fingertip; headline rise |
| 30 | headline gradient fade animates; hotspots pulse, leaders draw, cards slide; Ken Burns |
| 31 | yellow band wipes down; giant words slide in from the sides; CTA circle text rotates |
| 32 | pixel blocks step in (`steps(4)` stagger grid); mono labels scramble; chrome floats |
| 33 | perspective grid drifts forward; scan line loops over the fingerprint; light streak sweeps |
| 34 | circles scale in staggered; italic accent word last; progress ring draws; semicircle rises |
| 35 | red script draws on (DrawSVG); arch line draws; Didone tracking settle; binary dissolve flickers |
| 36 | compressed chars slam up (`power4.out`); lime word skews in; runner parallax; stat pillars grow |
| 37 | photo resolves out of a soft blur with the prism flare sweeping in; mono chars type on; dotted orbit draws; square CTA pops |
| 38 | 3D mascot head bounces in on the gap between lines (`back.out`); giant words slide from opposite sides; topic cards fan out from a stack; floating objects bob |
| 39 | hand silhouette rises; keychain charms swing from the ring (rotation with a damped spring); giant word rises behind; product list highlights in sequence |
| 40 | diagonal light band wipes across; ghost word fades up; card tilts toward the pointer; ring CTA rotates; wave chart draws |
| 41 | headline sans line rises, then the italic serif line follows; mascot drops in and settles with a squash; small charts grow; clouds drift |
| 42 | Ken Burns mist photo; glass cards blur in, stacked; dial ticks fill to the value; contour lines draw; side tabs cycle |
| 43 | painted ring draws on (DrawSVG); handwritten stat writes on; serif headline tracking settle; yellow circle CTA pops; portrait unblurs |
| 44 | arch mask grows up from the water line; cloud head drifts; spheres float on offset loops; script word writes on after the serif lines |
| 45 | Ken Burns dusk photo; monolith glow breathes; thin headline lines rise; step rail dot advances; status waveform loops |
| 46 | planet rises a few % and brightens; star dust twinkles; badge pops; headline line rise; logo row marquee |
| 47 | light streaks shoot from the vanishing point (canvas trails); headline line rise; accent word sheen; stats count up |
| 48 | orbit ring draws on (DrawSVG); moon and spheres float; water shimmer; accent word fades in last |
| 49 | pixel-arrow field ripples from the glow; headline mixed fonts rise; serif-italic words blur in; icon tile drops and the light line draws down |
| 50 | orb assembles (arcs draw, glow pulses); connector lines draw from the orb to each card; cards slide out; chart bars grow |
| 51 | blue bloom expands from the bottom; headline line rise; terminal rises and types its lines; logo row marquee |
| 52 | amber flare sweeps across the top; headline gradient fades in; chart line draws to the flare point; flare pulses; stats count |
| 53 | pixel noise flickers in; side glows breathe; headline rise; dashboard tilts up from perspective and its bars grow |
| 54 | pyramid tiers fill top-down in steps; 3D object descends and settles with a slow yaw; side titles line rise; pixel dots blink |
| 55 | hairlines draw; tight headline line rise; ribbed-glass bars shift (scrubbed background-position); 3D tile clip reveal |
| 56 | neon lightning cut wipes in along its path (clip-path); cutout rises with a slight tilt; heavy headline char cascade; logo marquee |
| 57 | amber grade warms in from muted; headline word blur-in; mood chips pop in sequence and one gets selected; feature tiles rise |
| 58 | wordmark halves slide in from the edges; media window opens (clip-path inset); prism light drifts; scroll ticker marquee |
| 59 | colour smear breathes (scale and hue drift); hand and phone rise; italic kicker blur-in; headline ink fade sweeps across |
| 60 | cards fan out from a centre stack; testimonial glass slides up; doodles draw on (DrawSVG); stats count up |
| 61 | coverflow cards fly in and settle on the arc; arc rotates slowly, drag to spin; clouds drift |
| 62 | Ken Burns hill; prism streaks sweep diagonally; cream card rises; headline line rise |
| 63 | red glow blob pulses; lime loop draws around words (DrawSVG); numerals rise into their rows; accordion opens with a height tween |
| 64 | tiles float on offset loops with depth-based pointer parallax; headline line rise; dot grid shifts slightly with the pointer |
| 65 | grain spotlight fades up; each headline line enters with its own recipe (wide line slides, serif line tracking settle); badge text rotates |

### Boilerplate
```js
gsap.registerPlugin(SplitText, ScrollTrigger);
const mm = gsap.matchMedia();
document.fonts.ready.then(() => {
  mm.add({ motion: '(prefers-reduced-motion: no-preference)', wide: '(min-width: 900px)' }, ({ conditions: c }) => {
    if (!c.motion) return;
    const tl = gsap.timeline({ defaults: { ease: 'power3.out', duration: .8 } });
    tl.from('.nav', { y: -16, autoAlpha: 0 }, 0)
      .from('.hero-visual', { scale: .96, autoAlpha: 0, duration: 1.2 }, .3)
      .from('.cta', { y: 20, autoAlpha: 0 }, .55)
      .from('.float-card', { y: 40, autoAlpha: 0, stagger: .12 }, .8);
    SplitText.create('h1', { type: 'lines', mask: 'lines', autoSplit: true,
      onSplit: s => tl.from(s.lines, { yPercent: 110, duration: 1, ease: 'expo.out', stagger: .1 }, .15) });
    if (c.wide) { /* magnetic CTA, pointer parallax, Expressive scroll scenes */ }
  });
});
```

## Archetypes
A = Giant type + subject overlap · B = Full-bleed photo + floating UI · C = Product UI / dashboard as hero · D = Grid / bento editorial · E = Central object + orbiting chips · F = Split-column showcase

## Index
| # | Name | Mode | Arch | Mood | Best for |
|---|---|---|---|---|---|
| 01 | Organic 3D Pharmacy | light | E | fresh, friendly | pharmacy, supplements, health commerce |
| 02 | Swiss Library Dashboard | light | C/D | editorial, calm | reading, media, learning apps |
| 03 | Clinical Luxe Editorial | light warm | A | refined, scientific | biotech, aesthetics, clinics |
| 04 | Immersive Nature Photo | dark photo | B | serene, sensory | audio, wellness devices |
| 05 | Cosmic Science | dark | A/F | deep-tech, awe | lab tech, research, AI |
| 06 | Sky Serif Monumental | blue | A | trustworthy, elegant | women's health, telehealth |
| 07 | Botanical Serif Care | light green | E | warm, human | pharmacy, family care, fertility |
| 08 | Gradient Orbit Fashion-AI | vivid | A/E | trendy, playful | AI shopping, fashion, extensions |
| 09 | Glass HUD Cinematic | dark photo | B/C | live, kinetic | sports tech, IoT, live data |
| 10 | Sky Summit Search | blue photo | B | aspirational, clear | provider search, insurance, travel |
| 11 | Surreal Cloud Pop | sky gradient | A | fun, Gen-Z | neobank, consumer fintech |
| 12 | Split Agency Showcase | dark | F | confident, premium | agency, studio, portfolio |
| 13 | Neon Gradient Blur | vivid | A | visionary, bold | food tech, climate, future brands |
| 14 | Agri Serif Grid | green photo | D | grounded, data-led | agritech, sustainability, analytics |
| 15 | Spotlight Luxury | dark | A | exclusive, dramatic | lighting, luxury goods, architecture |
| 16 | Medical AI Dark | dark | C | clinical, high-tech | diagnostics, medical AI |
| 17 | Night Sky Product Stage | dark blue | E | dreamy, calm | sleep, supplements, DTC |
| 18 | Outdoor Kinetic Photo | photo | A/B | adventurous | wearables, outdoor gear |
| 19 | Grid-lined Sunset Field | warm dark | B/D | mystical, smart | AI CRM, analytics SaaS |
| 20 | Grainy Sky Messaging | blue | A | cheerful, illustrated | messaging, consumer apps |
| 21 | Pastel Glass Dashboard | pastel | C | soft, caring | health wearables, wellness apps |
| 22 | Iridescent Femtech Editorial | light | D | gentle, modern | femtech, skincare, wellness |
| 23 | Giant Condensed + Hand | light grey | A | punchy, tactile | growth agency, marketing SaaS |
| 24 | Product Noir Annotated | black | A | precise, premium | food tech, hardware, DTC |
| 25 | Blurred Silhouette Fintech | light grey | A/D | sleek, cinematic | banking, cards, payments |
| 26 | Scientific Journal Grid | slate | D | academic, curious | journals, research, biotech media |
| 27 | Pill-Cloud Fintech | dark olive | A | friendly, clear | fintech app, savings |
| 28 | Black & Amber 3D Figure | black | A | electric, futuristic | AR/VR, music, entertainment |
| 29 | Peach Haze Portrait | warm gradient | A/B | aspirational, soft-tech | AI creative tools, apps |
| 30 | Twilight Architecture | dusk photo | B | luxe, cinematic | real estate, rentals, smart home |
| 31 | Color-Block Agency Kinetic | yellow/grey | A | loud, confident | branding agency, personal brand |
| 32 | Orange Haze Tech Pixel | orange | A/D | experimental, techy | AI avatars, 3D scanning |
| 33 | Electric Blue Security | dark blue | A/B | secure, serious | cybersecurity, identity, infra |
| 34 | Organic Circles Wellness | dark green | A/E | motivating, organic | habit, fitness, mental health apps |
| 35 | Renaissance Noir Luxe | dark plum | A | cultured, romantic | museums, culture, luxury, events |
| 36 | Athletic Condensed Cutout | mid grey | A | energetic | running, fitness, sports apps |
| 37 | Prism Mono Science | light grey | A | clinical, ethereal | biotech, labs, deep-tech services |
| 38 | Playful 3D Mascot | white | A/E | friendly, bouncy | edtech, AI companions, consumer apps |
| 39 | Cobalt Silhouette Sticker | cobalt | A | bold, graphic | insurance, fintech, utilities |
| 40 | Diagonal Light Portrait | light grey | A/B | fresh, trustworthy | cards, banking, payments |
| 41 | Serif Mascot Diorama | cream | E | witty, approachable | civic, pet care, services with humour |
| 42 | Misty Glass Widget Stack | photo, cool | B/C | calm, precise | outdoor tech, IoT, sports gear |
| 43 | Hot Gradient Serif Portrait | magenta | A | joyful, confident | women's health, DTC beauty, wellness |
| 44 | Surreal Arch Daydream | light sky | A/E | dreamy, poetic | creative studios, portfolios, AI image tools |
| 45 | Monolith Dusk Cinematic | dark photo | B | epic, visionary | platforms, spatial/AI products, launches |
| 46 | Golden Planet Horizon | warm dark | B/E | aspirational, warm | SaaS launches, platforms, communities |
| 47 | Light Streak Velocity | black | A/B | fast, enterprise | AI infra, dev platforms, consulting |
| 48 | Surreal Monolith Portal | twilight photo | B/E | calm, imaginative | creative AI, studios, agencies |
| 49 | Pixel Arrow Glow | navy | C/D | technical, crisp | AI automation, dev tools, integrations |
| 50 | Neural Orb Hub | navy | C/E | smart, connected | AI assistants, agents, productivity |
| 51 | Blue Bloom Terminal | black/blue | C | developer, trustworthy | SDKs, APIs, fintech infra |
| 52 | Ember Dashboard Flare | dark amber | C | warm, data-led | e-commerce analytics, AI commerce |
| 53 | Dual Glow Pixel Dashboard | black | C | confident, precise | fintech, investing, analytics |
| 54 | Stepped Prism Pyramid | white | E | calm, futuristic | protocols, platforms, AI ecosystems |
| 55 | Editorial Ribbed Glass Grid | white | D | refined, creative | generative tools, studios, creative AI |
| 56 | Lightning Cut Fashion | putty + neon | A/B | loud, confident | commerce, checkout, fashion, retail tech |
| 57 | Amber Haze Calm Portrait | warm photo | B | calm, human | wellbeing, coaching, audio, care |
| 58 | Wordmark Media Window | off-white | D/F | bold, studio | agencies, studios, brand launches |
| 59 | Colour Smear Hand-Held | white | E | fresh, friendly | consumer apps, productivity, money apps |
| 60 | Fanned Story Cards | light grey | E | warm, hopeful | nonprofits, communities, portfolios |
| 61 | Sky Coverflow Cards | sky blue | B/C | optimistic, smart | consulting, AI services, SaaS |
| 62 | Pastoral Prism Hill | sky photo | B | airy, uplifting | fitness, outdoors, wellness, events |
| 63 | Numbered Noir Accordion | black | D | bold, editorial | agencies, service menus, studios |
| 64 | Floating Tile Constellation | off-white | E | playful, collectible | communities, app collections, creator tools |
| 65 | Grain Spotlight Mixed Type | dark | A | confident, crafted | creative agencies, studios, launches |

## Style cards

### 01 · Organic 3D Pharmacy (ref: Healium)
- **Layout**: centred 3-line uppercase headline with staggered indents; an avatar stack plus a green "+" circle sits inline on line 2, with a 2-line subcopy wedged left of it. A large 3D hero object sits at centre. Four feature chips orbit it (2 left, 2 right, staggered), each a cream pill with an orange "+" circle. The bottom is a curved light-grey base that dips around the object; it holds a stat card bottom-left, a chart card bottom-right, a translucent email pill over the object's base, a 2-line social invite and orange circle social icons.
- **Palette**: bg #FFFFFF, base #F1F1F1, headline #2F3A30 fading to a sage gradient, green #3DBE29, orange #F7A51E, chip #FBF0DA, chip text #7A5A1E.
- **Type**: geometric sans (Raleway or Nunito Sans) at 600, uppercase, about 88px; body 18px light; card titles 22px.
- **Imagery & light**: 3D render of a capsule nested in a dome of glossy sprouts; soft top-left studio key light; a green radial bloom behind the object.
- **Focal**: the object at centre, framed by the headline above and chips either side.
- **Components**: segmented nav pill with a green-dot active state, orange pill login, a gradient progress bar (lime→green), an area chart with a green delta tag.
- **Signature**: the wave-cut base panel wrapping the hero object.
- **Extend**: white sections, cream chips, rounded 24px cards, orange as the action colour only.

### 02 · Swiss Library Dashboard (ref: reading app)
- **Layout**: white panels on a #DADADA canvas with 6px gutters. A narrow left icon rail with the logo top and avatar bottom. A main panel with search and a breadcrumb, a giant 2-line greeting, a 3-column meta row (label / title + author / red-quote excerpt), then a wide illustration with two square action buttons (white, red) docked bottom-right, and a chapter progress bar. The right column stacks a "Next to read" panel (spines carousel plus a featured cover) over a weekly bar chart and a waffle-grid goal.
- **Palette**: #FFFFFF, ink #111111, red #E8352B, grey #E4E4E4, muted #8A8A8A.
- **Type**: Helvetica-style (Inter Tight). Greeting bold at 84px with -0.03em tracking; section titles uppercase bold at 30px; body 20px.
- **Imagery & light**: a flat poster illustration in blue and orange with a hard complementary split. Book spines as photographed objects, shown as invented generic titles only.
- **Focal**: greeting → illustration → red actions.
- **Components**: thin bar chart (black bars, red highlight bar), red/grey waffle grid, red progress bar, ↗ links.
- **Signature**: strict Swiss grid with red as the only accent.
- **Extend**: modular white panels; every section is a panel with an uppercase title and ↗.

### 03 · Clinical Luxe Editorial (ref: Tiger Biosciences)
- **Layout**: an inset frame with 1px hairline borders. The header has nav left, wordmark centred (wide tracking, ™), and search plus a boxed "Contact" cell flush right. A light 3-line statement sits top-left; a centred portrait (head and shoulders, eyes closed); an infinity chip and label mid-left; a big red circle CTA mid-right. A two-word extended display headline spans the full width at the chin line, split by the subject's neck. Below is a hairline grid row: product photo tile, stat, and an "About us" label in red over a large paragraph.
- **Palette**: bg #EDE9E4→#F4F1ED, ink #2A1414, red #C8282B, hairline #D9CFC4, chip #DDD5CC.
- **Type**: extended geometric display (Archivo wdth 125 or Syne) at 900, about 170px, uppercase. Statement Inter Light at 56px; body Inter at 26px.
- **Imagery & light**: beauty portrait with soft frontal diffuse light, glowing red neural lines over the face, and faint veined tissue in the background at 10% opacity.
- **Focal**: the face, with the red line drawing the eye down to the headline.
- **Signature**: the headline split by the subject's neck, plus the red circle CTA.
- **Extend**: hairline-ruled grid sections, red labels, warm neutral photography.

### 04 · Immersive Nature Photo (ref: Serein)
- **Layout**: a full-bleed photo with nav on top (logo left, centred links, dark translucent pill CTA). A left column holds 3 stacked stats (icon or number over a label). A 3-line headline sits bottom-left with a waveform glyph above it, then a wide pale-lime pill CTA and a short tagline. On the right is a tall lavender card with an x-ray-style creature illustration and a dark chip label, with a caption below.
- **Palette**: photo greens #2E3A1F and #5B6B33, text #FFFFFF, CTA #EEF6CC, card #8E8BD8, chip #1F3A23.
- **Type**: rounded grotesk (DM Sans or Manrope) at 500, headline 130px with tight leading; stats 30px.
- **Imagery & light**: person lying in moss, eyes closed, wearing an earbud and a pastel device; dappled warm sun from the top-right; translucent particle wisps flowing from the device.
- **Focal**: the face and device, with the wisps leading to the card.
- **Signature**: particle wisps connecting the product to the UI card.
- **Extend**: dark photo sections with pastel accent cards; keep a lavender and lime pairing.

### 05 · Cosmic Science (ref: Syncell)
- **Layout**: a starfield background. Top-left has a violet eyebrow, a 4-line paragraph at 40px and a gooey pill+circle CTA. A centred scientific render (brain or cell) has a circular magnifier inset with a leader line. A giant 3-line headline sits right-bottom, overlapping the render. Mono subtext sits under it, and a dark violet product card bleeds off the bottom-left.
- **Palette**: #090A12, violet #8E5CFF, glow #C9A7FF, text #F2F2F5, card #1E1830.
- **Type**: Space Grotesk at 500, headline 150px, -0.05em; subtext Space Mono at 26px.
- **Imagery & light**: microscopy-style violet volumetrics with rim glow and scattered star particles; low ambient light.
- **Signature**: the magnifier lens inset and the gooey CTA.
- **Extend**: dark sections with violet glows; data shown as luminous annotations.

### 06 · Sky Serif Monumental (ref: Allara)
- **Layout**: a rounded 28px hero card with a blue gradient and light streaks. A rating outline chip sits top-left. A portrait (eyes closed, hand on collarbone) occupies the left-centre. A sans subheadline and navy pill CTA sit right-top. A monumental 2-line uppercase Didone headline spans the bottom half, word-justified apart, and the portrait's shoulder dissolves into the letters. At the bottom is a pale card with a product bottle breaking its top edge, a lime partner card with carousel dots, and a small paragraph bottom-left.
- **Palette**: #0A3FB0→#7FA0E6→#C9D6F3, text #FFFFFF, navy #14174A, lime #EEF4A6, card #EEF2FB.
- **Type**: Bodoni Moda or Playfair Display uppercase at 400, about 190px, -0.04em; subheadline Inter at 48px.
- **Imagery & light**: high-key soft beauty light, a serene expression, subject fading to sky via a mask.
- **Signature**: the serif headline merging with the dissolving body.
- **Extend**: blue-to-white gradients, Didone section headers, lime highlight cards.

### 07 · Botanical Serif Care (ref: MetroDrugs)
- **Layout**: a pale green gradient with large blurred leaf-blob shapes. A small uppercase eyebrow plus leaf sits top-left. A huge 3-line condensed serif headline sits left. A tall stadium-masked photo (caregiver and child) is centred, with a green circle CTA overlapping its right edge. On the right, a pill-shaped capsule holds a jar with pills spilling, over a 2-line serif caption. A hairline rule is followed by 3 white rounded cards (serif title plus a portrait peeking up from the bottom).
- **Palette**: #DFF3C8→#EAF5C0, ink #1F4D2B, CTA #4CA626, white cards.
- **Type**: condensed serif (Instrument Serif or Fraunces at opsz 144, condensed) at about 150px; nav DM Sans.
- **Imagery & light**: warm natural window light with a green defocused backdrop.
- **Signature**: the stadium photo mask with a circle CTA biting its edge.
- **Extend**: serif headings, soft green fields, white rounded cards with cut-in portraits.

### 08 · Gradient Orbit Fashion-AI (ref: Synto)
- **Layout**: nav split three ways (2 links left, wordmark centre, uppercase CTA ↗ right). The background is a vertical gradient red→pink→lilac with large thin concentric circle outlines. A model portrait is centred. A 3-line white headline sits left. A mono price annotation with a dot pin points at the model's accessory. A white circle CTA sits centred at the chest. The bottom has circular bubbles: product with a rotated price tag, generic brand circles, a sneaker bubble, and a "compare prices" circle holding a line chart. An "About" statement is centred inside a big arc.
- **Palette**: #FF4757→#F27BB0→#D88CE6, bubbles #F2B6EE and #C77BD9, white.
- **Type**: Inter Tight at 400, headline 140px; annotations JetBrains Mono, uppercase.
- **Imagery & light**: hard fashion sunlight with colour-washed skin to match the gradient.
- **Signature**: concentric circles plus product-annotation pins.
- **Extend**: circle-based cards, mono price labels, gradient band shifting by section.

### 09 · Glass HUD Cinematic (ref: Auxon)
- **Layout**: a rounded app frame over a full-bleed misty sunrise photo (subject from behind, centred). The top bar has the logo, a live timer with a red dot, a segmented view toggle at centre, and icon buttons plus a dark "Stop" pill. The left stacks glass cards (weekly area chart with a tooltip, leaderboard). The right stacks a dark route-map card and a metrics stack (big number, label, delta). Floating HUD labels with dashed underlines sit around the subject. The bottom carries a race-progress bar chart (bars tinted green/yellow/red with a position marker) and a compass dial.
- **Palette**: grey haze #6B7680 to orange #E89A6B, glass rgba(255,255,255,.08), text #FFFFFF, delta green #7BE08A, red #FF6B5B.
- **Type**: Inter at 400–600; big metrics 60px.
- **Imagery & light**: backlit golden-hour fog and a rim-lit subject.
- **Signature**: glassmorphism HUD around a cinematic subject.
- **Extend**: feature sections as glass panels over darkened photography.

### 10 · Sky Summit Search (ref: PeakHealth)
- **Layout**: a sky and mountain photo, with a thin vertical hairline splitting about 70/30. A centred 3-line giant white headline in the left zone, then a white search pill with a navy circle button and 3 translucent quick-filter chips. The right zone has a stat (24K+) plus a 3-line caption, a figure on a summit ridge, and a "Supported by" partner wordmark. A light-blue bottom card holds a 3-line title, a professional's portrait cutout breaking the card top, and a play button with a caption.
- **Palette**: sky #4E86C6→#B9CCE6, navy #0F2E5C, chips rgba(255,255,255,.25), card #D9E6F7.
- **Type**: Inter Tight at 500, headline 160px, -0.05em.
- **Imagery & light**: clear morning light, atmospheric haze, green ridge.
- **Signature**: search-first hero with a hairline split column.
- **Extend**: blue-tinted sections, navy CTAs, portrait cutouts in cards.

### 11 · Surreal Cloud Pop (ref: Wingly)
- **Layout**: a sky gradient fading to lime at the bottom. A 2-line compressed uppercase headline in lime is centred, with the subject's head overlapping the second line. A person cutout sits on a photoreal cloud with hand-drawn doodle wings, small outline clouds and a doodle bird. On the right is a dark rounded card ("Spending power" with an Active chip, big number, green virtual card). On the left are 2 dark cards (feature icon row, shared-bill avatars). A lime pill CTA with a black circle ↗ sits on the cloud. A statement is centred below.
- **Palette**: #2F6FBF→#5FA3D8→#D9F27A, lime #E3F56A, cards #1E1E1E, card gradient #2E8F6E→#7FD39A.
- **Type**: Anton or Bebas Neue at 160px for the headline; DM Sans for UI.
- **Imagery & light**: bright daylight with a photo plus white-outline doodle sticker overlay.
- **Signature**: mixed media, a real photo with hand-drawn doodles.
- **Extend**: sky gradients, doodle accents, dark UI cards with lime.

### 12 · Split Agency Showcase (ref: Mink)
- **Layout**: a dark frame split 1/3 to 2/3 by a hairline. The left column stacks 3 case-study cards (ice-blue, slate, charcoal), each with a product or device image left, a 4-line statement right and a client wordmark, plus a "View all" link at top. The right has nav and an uppercase pill CTA, a centred tag pill with an icon, a 3-line bold uppercase headline centred, and a "Get in touch" input pill with a circle ↗. A senior expert portrait sits bottom-centre with a name/title tag card, an "Only best experts" label, an award badge and carousel dots.
- **Palette**: #0E1014, cards #DCEAF6 / #5D6C78 / #2A2E36, text #FFFFFF, tag #1B1F26.
- **Type**: Inter Tight at 800 uppercase, 110px, -0.04em.
- **Imagery & light**: moody low-key portrait with side light; objects in studio light.
- **Signature**: a scrolling showcase column beside a centred manifesto.
- **Extend**: dark case-study grid, hairline dividers, bold uppercase titles.

### 13 · Neon Gradient Blur (ref: Solar Foods)
- **Layout**: a white pill nav centred with a black pill CTA right. The full field is a saturated gradient with a heavily motion-blurred, colour-shifted figure at centre and a thin circle outline behind the head. The headline words are scattered across the width ("The / new era" left, "of" centre, "food / making" right) at the baseline. A small pink caption sits inside the circle. A centred uppercase paragraph is below. The bottom is a 5-step timeline: hairline, dots, labels, large numerals.
- **Palette**: #F57C1F→#F2A03B, purple #5B3BB0, pink #EE5BBE, white.
- **Type**: Inter Tight at 500, headline 150px, -0.06em; paragraph uppercase at 24px.
- **Imagery & light**: a long-exposure/blurred portrait washed in coloured light with grainy particles.
- **Signature**: scattered headline words framing a blurred subject.
- **Extend**: gradient-shifting sections and numbered process timelines.

### 14 · Agri Serif Grid (ref: Insecto)
- **Layout**: a blurred foliage background with dashed blueprint guide lines (a vertical at about 15%, a horizontal under the nav) and dots at the intersections. A white square CTA block sits flush top-right. A left column has a leaf object and a stat. A 3-line giant white serif headline, a 2-line subcopy, and a lemon-branch cutout entering from the right. A mint circle badge has a number, a serif label and a dark icon dot. The bottom has pale-green panels (label; a white tile with a hatched bar chart; a serif statement + Learn More) and a dark green panel with a dotted monitor→predict→improve path.
- **Palette**: foliage #3E6B2A→#1E3D16, white, mint #93E07A, panel #D6EDB5, dark #173A12.
- **Type**: Instrument Serif at 170px; UI Inter at 500.
- **Imagery & light**: shallow depth of field, a crisp product cutout with sunlit fruit.
- **Signature**: blueprint dashed grid over a soft photo.
- **Extend**: pale-green data panels, serif headings, dotted process diagrams.

### 15 · Spotlight Luxury (ref: Lume)
- **Layout**: a navy-black frame. Nav uses product thumbnails with labels instead of plain links, plus an outlined box CTA. A pendant light is centred at the top casting a cone. A giant full-width word sits behind the subject: dim grey everywhere except where the cone lights it white. The subject leans over a desk. A 2-line statement sits left, and an energy label plus a certification-style badge outline sit right. At the bottom are 3 cards: testimonial map with avatar, stat with interior photo, and a gold product card. Uppercase underlined links.
- **Palette**: #0E1220, dim type #1F2433, lit #F1EDE4, gold #D9B25B, card #1A1F30.
- **Type**: Inter Tight at 400, 230px headline; UI Inter.
- **Imagery & light**: a single overhead hard spotlight with deep falloff and warm tungsten light.
- **Signature**: the spotlight-mask reveal of the headline.
- **Extend**: dark product grids with a single warm accent; one gold card per section.

### 16 · Medical AI Dark (ref: Simula)
- **Layout**: a split app frame about 65/35. Left: logo | department, a 3-line light headline, a meta pair (label/value), a volumetric scan render with numbered annotation dots, a warning note, a thumbnail card "2/3 View →", a next arrow and a Download pill. Right: a date pill, bell, avatar, a gradient "AI conclusion" card with a vitals row, an exams thumbnail strip, and a line chart with a tooltip.
- **Palette**: #12111A, render blue #3E8BFF and magenta #C04BE0, card gradient #4B47A8→#2A2758, text #FFFFFF, muted #8D8AA0.
- **Type**: Manrope at 400, headline 72px.
- **Imagery & light**: x-ray or MRI-style volumetric render with neon glow.
- **Signature**: the annotated scan as hero, with AI insight cards.
- **Extend**: dark analytic cards with a violet gradient emphasis card per section.

### 17 · Night Sky Product Stage (ref: Nutrixa)
- **Layout**: a starry gradient field. The headline is an enormous thin italic serif split around the product ("Calm" left, "nights" right). The product jar sits on a driftwood branch with fruit. A white circle "Order now" overlaps the jar's corner. A huge pale planet arc rises at the bottom with a glossy capsule floating above it and a centred statement and subline inside. Large thin circle outlines hold an italic serif stat with a droplet chart, plus an avatar rating.
- **Palette**: #0B1838→#2B4F8E→#7EA3D6, white, gold #E9B92E.
- **Type**: Cormorant Garamond Italic at 300, 260px; UI Inter.
- **Imagery & light**: a moonlit product render, cool rim light and a warm product glow.
- **Signature**: the italic serif split around a staged product.
- **Extend**: night-to-dawn gradient progression down the page, with circle-outline stat badges.

### 18 · Outdoor Kinetic Photo (ref: Skip)
- **Layout**: a full-bleed photo of a subject climbing a slope against the sky. Uppercase nav centred, a cart icon and outlined pill. A small muted label sits top-left. A massive 3-line extended uppercase headline sits left, with the subject's backpack overlapping the last letters. A 2-line subline and a neon pill CTA with a double-ring outline. Top-right: "Collaboration" plus a partner mark. A white product card on the right is partially hidden behind the hill (masked). At the bottom: a statement, a lime uppercase link, a vertical divider and a stat.
- **Palette**: sky #5C7A92→#A8C2D6, ground #3B3326, white, neon #E4FF1A.
- **Type**: Archivo at wdth 112, weight 500, 150px uppercase.
- **Imagery & light**: low-angle hero shot in clear afternoon side light.
- **Signature**: the product card tucked behind the landscape.
- **Extend**: photographic bands, neon CTA, big uppercase stats.

### 19 · Grid-lined Sunset Field (ref: Senti)
- **Layout**: a sunset field photo divided by 1px hairlines into 3 columns × 2 rows. The header has links left, logo centre, an underlined CTA and hamburger right. A centred 2-line light headline. A glowing white silhouette figure stands in the field, with thin arcs to "Hot" and "Cold" labels. The left cell has an outlined chart card with a tooltip. The right cell has an AI scan card with viewfinder corners and an orange play button. An orange pill CTA sits on the grid line. The lower row has avatars plus a caption, an About statement inside a large arc, and a partner wordmark.
- **Palette**: #A85A6A→#5A2020→#2A0E0E, orange #FFA14A, text #FFFFFF, hairline rgba(255,255,255,.2).
- **Type**: Inter Tight at 300, 110px, -0.05em.
- **Imagery & light**: dusk back-light and a luminous figure.
- **Signature**: a hairline grid over a cinematic photo with an orbit arc.
- **Extend**: grid-celled sections and outlined data cards.

### 20 · Grainy Sky Messaging (ref: Fluxor)
- **Layout**: a grain-textured blue sky with painterly clouds and paper planes with dashed trails. A white outlined pill nav with a filled active tab. A 2-line condensed serif headline in pale blue-white. A yellow pill CTA with a white circle arrow. On the right, a line-art phone outline holds an illustrated avatar and call icons, with a caption. An app UI card rises from clouds at the bottom-centre. A 3-line statement sits bottom-left; bottom-right has an award-style emblem with a large serif year.
- **Palette**: #3C78D8→#9DBCEB, clouds #F4F7FC, yellow #F7C744, ink #1C1C1C.
- **Type**: Instrument Serif (condensed feel) at 170px; UI Inter.
- **Imagery & light**: soft illustrated sky with film grain and illustrated character avatars.
- **Signature**: grain plus a line-art device frame.
- **Extend**: cloud-divided sections, yellow actions, illustrated avatars.
- **Variant** (ref: Blush): navy-to-peach grainy sky with a soft fuzzy character rising from the bottom edge and a glass "Ask me anything" pill above it; below, taped paper photo cards on cream; footer in three pastel colour blocks.

### 21 · Pastel Glass Dashboard (ref: ring wellness)
- **Layout**: a rounded app frame with a lavender→pink gradient, a left icon rail and a greeting top-left. Tab links centred, bell and avatar right. A big score circle sits inside a floral wreath with ring labels on its outer arc. A 2×2 glass card grid on the right (2 thin line charts, a dot timeline, a product render with battery). An "AI Suggested" label with a 2-line statement bottom-left, a tip text, and a white pill CTA with greenery in the corner.
- **Palette**: #8E95C8→#B9A9D0→#E7B8C4, glass rgba(255,255,255,.14), text #FFFFFF, coral #F2A08F.
- **Type**: Inter at 300–400; big score 110px light.
- **Imagery & light**: macro floral wreath, a soft-box product render, pastel haze.
- **Signature**: an organic wreath framing the hero metric.
- **Extend**: pastel glass feature cards with light-weight large numbers.

### 22 · Iridescent Femtech Editorial (ref: Elara)
- **Layout**: off-white with an iridescent silk ribbon sweeping across the lower half. A huge 2-line tight grotesk headline top-left. A centred 3-line statement above a 3D glass molecule. The right column stacks a frosted tile with glass shapes and 2 chips, over a portrait tile. A black square CTA sits mid-left. A white panel spans the centre-bottom with a label, a 2-line line, a tilted phone mockup breaking out of the panel, and a violet uppercase link. Nav items are individually pill-backed.
- **Palette**: #F4F2EE, ink #1A1A1A, ribbon #F5B8E8→#C6A8F7→#FFE29A, violet #8A5FA8, tile #E3E3EA.
- **Type**: Inter Tight at 500, 140px, -0.06em.
- **Imagery & light**: glassy 3D renders, high-key portrait, iridescent light.
- **Signature**: the silk ribbon and glass molecule on quiet off-white.
- **Extend**: off-white bento tiles with ribbon fragments as section dividers.

### 23 · Giant Condensed + Hand (ref: EcoSoft)
- **Layout**: light grey, a hairline under the nav, an orange rectangle CTA. A full-width 3-word compressed black headline sits between two hairlines. A hand reaches from the top-right, occluding letters, pressing a glossy orange 3D keycap labelled with the CTA. An About dot-label with a 2-line statement left, and a video thumbnail with an orange play button right. At the bottom: an orange card with a duotone portrait and "Have a question?" plus a link, and a grey insights card with a black arch gauge.
- **Palette**: #D6D7D9, ink #0A0A0A, orange #FF5A1F, card #E5E6E8.
- **Type**: Anton or Oswald at 700, 300px, uppercase.
- **Imagery & light**: clean soft product light and a translucent keycap with inner glow.
- **Signature**: the hand interacting with a 3D CTA through giant type.
- **Extend**: grey sections, orange cards, hairline rules, a gauge visual.

### 24 · Product Noir Annotated (ref: Vacuo)
- **Layout**: pure black with nav centred (active link green) and a white circle cart. Top-left: a founder byline over a 5-line uppercase statement. A product shot floats at centre with green parenthetical annotations and tiny square markers. A green square CTA sits top-right. A full-width off-white headline sits low, with the product overlapping its top. At the bottom are hairline-framed cards with green corner dots (avatars plus a green stat; a feature title with a glowing device).
- **Palette**: #000000, off-white #F2F0E8, green #5DB12A, line #2A3A1F.
- **Type**: Inter Tight at 500, 200px headline, uppercase; statement uppercase at 28px.
- **Imagery & light**: hard top light on a black void with specular product highlights.
- **Signature**: parenthetical annotations plus corner-dot frames.
- **Extend**: black spec sheets, green data callouts.

### 25 · Blurred Silhouette Fintech (ref: Ryno)
- **Layout**: light grey with a huge out-of-focus dark silhouette in the left foreground holding a phone. A 3-line extended bold uppercase headline is right-aligned to the centre, with a grain gradient fill from charcoal to purple. A round award badge. Two tall cards: a brushed-silver stat card with a black CTA bar, and a purple gradient card with a chip and wordmark. A vertical tab list on the right with the active item dark and the others muted. A 3-line statement with a circle arrow below.
- **Palette**: #E3E2E6, ink #1E1E22, purple #8B5FC7→#C79BEB, silver #C8C8CC.
- **Type**: Archivo at wdth 112, 800, 140px uppercase; tabs 44px.
- **Imagery & light**: shallow depth of field with a blurred foreground for scale and soft studio grey.
- **Signature**: the gradient-filled grainy headline over a blurred silhouette.
- **Extend**: muted grey sections, card objects, vertical tab switcher.

### 26 · Scientific Journal Grid (ref: Synthmol)
- **Layout**: a slate-lavender field with a visible hairline grid and crosshair "+" at the intersections. Logo in the top-left cell, links, and a white "Publish" block top-right. The left column cells hold a journal object with a serif-free title and caption, and a B/W historical-style portrait with a title and underlined link. A centred 3-line white headline, a mono date line and a yellow square CTA. A ghost oversized translucent headline sits behind 3D translucent cells. The right column has an endorsement line, an avatar pair and a stat.
- **Palette**: #7C8295→#9A98B5, white, yellow #FFC56B, ghost rgba(255,255,255,.18), cells #F07AA8.
- **Type**: Inter Tight at 500, 140px, -0.05em.
- **Imagery & light**: 3D translucent biology with subsurface glow, plus archival B/W photos.
- **Signature**: crosshair grid plus a ghost headline layer.
- **Extend**: article cards in grid cells with dated paper numbers.

### 27 · Pill-Cloud Fintech (ref: Flowbank)
- **Layout**: deep olive. A giant 2-word wide cream headline across the full width. A hand holding a phone (app UI) rises from the bottom, centre, overlapping the headline. A 2-line subcopy left and a square portrait right. Clusters of large feature pills on both sides in mixed fills (cream, yellow, muted olive, outline), each with a bullet dot, text 56px. A cream rounded bottom panel holds a centred statement and a dot-matrix sphere pattern.
- **Palette**: #26301F, cream #EFE6D2, yellow #F7C42F, olive #5C6B4E.
- **Type**: Archivo at wdth 110, weight 400, 230px; pills Inter Tight at 500.
- **Imagery & light**: warm studio light on the hand and phone.
- **Signature**: oversized pill clouds as the feature list.
- **Extend**: cream panels on olive, pill tag rows, dot-matrix graphics.
- **Variant** (ref: HypeAI): black field; the giant 2-line headline uses a green-to-teal gradient and the hand + phone rises through the middle, hiding the centre letters; dark rounded section cards follow.

### 28 · Black & Amber 3D Figure (ref: Sonivr)
- **Layout**: pure black with an amber-tinted block CTA flush top-right. Top-left: a fuzzy 3D planet with an orbit and a 3-line uppercase statement. A stylised 3D figure (headset, sculpted coat) is centred. A giant amber headline is staggered across 2 lines ("VISUAL" left; "SYNC —— AR" with a long rule). A "Join our stream" label with a LIVE pill on the right. At the bottom: a stat with an icon, and a white panel with a statement, black and amber tags, an artwork tile and a play button.
- **Palette**: #000000, amber #F2B42E, orange #FF7A1A, block #3A2A0A, white panel.
- **Type**: Inter Tight at 500, 210px uppercase, -0.05em.
- **Imagery & light**: clay-like 3D render with warm key light and fuzzy textures.
- **Signature**: a staggered headline with an inline rule, around a 3D figure.
- **Extend**: black sections with white content panels and amber headings.
- **Variant** (ref: Kontour): orange-glow rim-lit portrait at top centre with a giant wide wordmark across the chest; numbered service rows below with [01] labels and circle arrows.

### 29 · Peach Haze Portrait (ref: Seto)
- **Layout**: a peach→grey-blue gradient. A profile portrait in a dark turtleneck, gesturing with a finger, with ripple arcs at the fingertip. The body dissolves into haze. A 2-line small statement top-left. A download card on the left with a hand-held phone. A 3-line bold uppercase headline right-bottom. A glass pill CTA with a black orb and sparkle. Below a hairline: a 3-line statement, a toggle card and a stat.
- **Palette**: #F6896B→#F4B08F→#B7C0CA, ink #111, white, glass rgba(255,255,255,.3).
- **Type**: Archivo at wdth 100, 700, 120px uppercase.
- **Imagery & light**: rim-lit profile in warm sunset key light with haze.
- **Signature**: a gesture with ripple arcs, the subject melting into gradient.
- **Extend**: soft gradient bands with glass controls as visuals.
- **Variant** (ref: 21DOP): light grey with a crimson haze bottom-left, a thin wide uppercase 3-line headline left, a profile portrait with a thin glowing orbit ring, a glass quarter-circle "Explore" button and a tall white stat card on the right.

### 30 · Twilight Architecture (ref: Veliqu)
- **Layout**: a dusk photo of a modern house with violet LED accents and a reflection pool. A huge 2-line condensed white headline sits right, with the second line fading into the roofline via a text gradient. A left stat with avatars and a short rule. Hotspot dots with leader lines connect to cards: a white product card left, and a dark violet bedroom card with a play button right. A boxed violet CTA with an outer frame is centred on a long hairline. A partner logo row, a 3-line statement and a globe icon.
- **Palette**: #6E6F8F→#2A2338, violet #A86BD6, card #3E3A66, white.
- **Type**: Oswald or Anton at 700, 170px uppercase.
- **Imagery & light**: blue-hour exterior with warm interior glow and violet strip lights.
- **Signature**: hotspot leader lines from the photo to cards, plus a fading headline.
- **Extend**: dusk-toned listings and hotspot-annotated feature photos.

### 31 · Color-Block Agency Kinetic (ref: ME)
- **Layout**: a yellow top band (about 40%) and a grey bottom band. A smiling portrait cutout is centred, spanning both bands. Giant words are placed around it: one top-right in charcoal on yellow, "FOR" left in white, and one bottom-right in white, separated by full-width hairlines. A 2-line uppercase label top-left. An orange circle CTA overlapping the portrait's left edge. An asterisk plus a 4-line uppercase statement, and a video avatar circle. At the bottom: an About label, an uppercase statement, a white stats card with an orange label, and an image tile.
- **Palette**: yellow #F5EF62, grey #A3A5A6, charcoal #262A30, orange #FF5410, white.
- **Type**: Archivo at wdth 125, 800, 200px uppercase.
- **Imagery & light**: bright even studio light and a cheerful expression.
- **Signature**: a colour-block split with words orbiting the portrait.
- **Extend**: alternating yellow and grey bands with uppercase manifesto copy.

### 32 · Orange Haze Tech Pixel (ref: Nitrow)
- **Layout**: an orange haze with a blurred figure in sunglasses holding liquid-chrome forms. A 2-line white headline top-left, a 2-line subline, and solid black plus outlined sharp buttons. A white block CTA flush top-right. A portrait card with bracket corners and a mono name, bleeding off the right edge. A bracketed mono stat with a 3-line mono label. At the bottom, stepped pixel blocks in white and black (like falling tiles), a white headline card, a black search square, and a black "AI-POWERED" mono tile.
- **Palette**: #E86A10→#F5A64A, black, white, chrome greys.
- **Type**: Inter Tight at 500, 140px; mono labels Silkscreen or JetBrains Mono uppercase.
- **Imagery & light**: fogged backlight with a sharp chrome specular foreground object.
- **Signature**: pixel-step blocks plus bracket mono labels.
- **Extend**: stepped-block section transitions and mono spec labels.

### 33 · Electric Blue Security (ref: Lockephant)
- **Layout**: cobalt to black with a perspective grid and arcing light streaks. A rim-lit profile portrait on the left-centre. A 3-line uppercase headline on the right and a white rectangle CTA. A 2-line statement top-left. A frosted light card with a fingerprint and scan line overlaps the portrait. A blue stat block with avatars. A gradient card with a hand holding a blue phone breaking the card top.
- **Palette**: #0B1F8A→#050A2A, blue #2F5BFF, frost #D6E0F5, white.
- **Type**: Inter at 500, 150px uppercase, -0.04em.
- **Imagery & light**: blue rim light, dark studio, a light-streak overlay.
- **Signature**: a scan-line frosted card over a rim-lit portrait.
- **Extend**: blueprint-grid dark sections and frosted info cards.
- **Variant** (ref: Run-y, designer portfolio): deep violet or navy, a thin grotesk or condensed gradient headline (white to ice blue), a rim-lit portrait or silhouette with a glowing ring and diagonal streak lines, a small product price tag and a HUD-framed name card.

### 34 · Organic Circles Wellness (ref: Habit Garden)
- **Layout**: deep green with overlapping translucent circles. Mixed-type headline: a cream sans word left, a lime italic serif word right, with the circle-cropped portrait between them. A small icon plus a 3-line caption left. A progress-ring card with an italic serif percentage and a streak chip. A lime circle ↗ CTA. A small portrait circle on the right with a growth chart circle. A huge cream semicircle at the bottom holds an About statement (with one italic serif word) and a tree illustration with a chip.
- **Palette**: #0B3D24, mid #1B6B44, cream #EDE8C8, lime #C2FF6B.
- **Type**: Inter at 500, 200px, paired with Instrument Serif Italic at 220px.
- **Imagery & light**: soft frontal portrait on a plain backdrop, plus friendly 3D or illustrated nature.
- **Signature**: sans plus italic-serif word pairing, and circle composition.
- **Extend**: circle cards and semicircle section heads.

### 35 · Renaissance Noir Luxe (ref: Meta Museum)
- **Layout**: deep plum-black with red swirling script strokes. Nav split around a centred monogram, with a red ring icon button. A 3-line thin Didone headline left. A tall arch-outline frame holds a classical portrait, dissolving into binary digits at the bottom. A red circle ↗ CTA overlapping the arch. A line-art map plus a small uppercase caption right. Giant thin serif words at the bottom corners, one with a red script word overlaid. Cream cards at the bottom: serif stat plus framed artwork, a centred serif statement with a red word, a rating plus an object photo.
- **Palette**: #221A26, cream #F1EBDD, red #E0263A, card #F4EFE6.
- **Type**: Bodoni Moda or Cormorant at 300, 120–200px; script Pinyon Script; labels small uppercase with 0.08em tracking.
- **Imagery & light**: chiaroscuro painterly portrait with Rembrandt lighting.
- **Signature**: an arch frame, red script accents, and a heritage-meets-digital dissolve.
- **Extend**: cream gallery cards on plum, serif numerals.

### 36 · Athletic Condensed Cutout (ref: Pace)
- **Layout**: a mid-grey field with a runner cutout in dark activewear, motion hair, entering from the top. The logo has a divider and 2 links; an outlined uppercase CTA. 3 lime-outlined chips above the headline. A 3-line compressed white uppercase headline with one word in lime italic. A white card with a phone in hand and a black play button, plus a caption, on the left. A rating with a lime star on the right. A white icon tile plus lime block CTA. Below a hairline: an avatar plus outline chip, stat columns (one tall black, active) and a 4-line statement.
- **Palette**: #A9ADB0, white, ink #111, lime #D4F25A.
- **Type**: Barlow Condensed at 700, 170px uppercase; UI DM Sans.
- **Imagery & light**: athletic studio shot with hard side light and a cutout on flat grey.
- **Signature**: a lime italic accent word in a compressed headline over an action cutout.
- **Extend**: grey sections, stat pillars, lime outline chips.

### 37 · Prism Mono Science (ref: CellCarta)
- **Layout**: light grey field. Logo left, nav links in white over the image at centre, solid black "Contact" block flush top-right. A large high-key photo of a scientist at a microscope fills the upper centre and right, heavily blurred and desaturated, with a prism light leak (pink/violet/orange) streaking across. A thin dotted orbit circle sits over the lens. A magenta square CTA ("Explore") sits on the headline's top edge. A giant one-line monospace uppercase headline spans the full width and bleeds off the right edge, with a 3-line small caption tucked between two words. Below: icon + 2-line service list on the left, a 5-line statement in the centre, and a dark square tile with a prismatic glass object and another dotted orbit on the right.
- **Palette**: bg #E9E8EA, ink #0B0B0C, magenta #E0306A, black block #000000, prism leak #F5A3D0 / #B9A4FF / #FFB47A.
- **Type**: monospace display (JetBrains Mono or Space Mono, light 300–400) at 200px uppercase, wide tracking; statement Inter Tight 500 at 52px; captions Inter 22px.
- **Imagery & light**: monochrome lab photo, soft-focus, overexposed white background, with a chromatic prism flare (overlay a gradient blob with `mix-blend-mode:screen` and blur). Stock search: "scientist microscope monochrome", "prism light leak".
- **Focal**: the microscope lens with the orbit ring, then down to the magenta square.
- **Signature**: the dreamy blurred photo with a prism flare above a crisp mono headline.
- **Extend**: grey sections, mono section numbers, dark square image tiles with dotted orbit rings.

### 38 · Playful 3D Mascot (ref: lomo)
- **Layout**: white field with very faint dashed concentric circles. Nav items each in their own light-grey rounded chip, centred; "Sign in ↗" right. A 3-line medium subhead sits above the headline, slightly left of centre. A giant tight 2-line headline: line 1 starts left, line 2 is indented right and ends with "!". A large glossy 3D character head sits in the gap between the two lines, overlapping both. A black blob-shaped pill CTA ("Try out ↗") leans against the head. Small floating 3D objects (a heart, a sprout) are scattered. At the bottom, a fan of tilted rounded topic cards (yellow, pink, blue) with large vertical labels; the centre card is upright with a 3D object breaking its top edge. Circle arrow buttons on both sides.
- **Palette**: #FFFFFF, ink #1E1E1E, chip #EDEDED, yellow #FFE11A, pink #F7A6E3, blue #5B8CFF.
- **Type**: heavy grotesk (Inter Tight 800 or Archivo 800) at 240px, -0.06em; subhead 56px 600; card labels 64px.
- **Imagery & light**: soft clay-style 3D renders with warm studio light. Never draw or copy a specific mascot: use a licensed 3D character pack (e.g. free 3D illustration libraries) or a free stock 3D render, and tell the user to replace it with their own mascot.
- **Focal**: the character head between the headline lines, then the CTA pill.
- **Signature**: a 3D mascot wedged between two giant headline lines.
- **Extend**: white sections, chip nav, tilted colour cards, floating 3D props.

### 39 · Cobalt Silhouette Sticker (ref: Scoop)
- **Layout**: solid cobalt field. Script/italic wordmark left, centred links, two outlined pill buttons right. A huge flat lighter-blue hand silhouette rises from the bottom through the centre, holding a keyring of sticker-style objects (key, suitcase, car, house) with white outlines and a soft shadow. A giant white compressed headline sits in the lower centre; the silhouette passes behind some letters and in front of others. A 2-line statement top-left, with a vertical text list underneath (active item white, the rest muted). A pale pink square card top-right with two small outline chips and "Submit a claim ↗". Bottom-left: a dark navy card with a numbered chip and a sticker object breaking its top. Bottom centre: a 4-line statement. Bottom-right: partner label and placeholder wordmark.
- **Palette**: cobalt #0E22D4, silhouette #4A62FF, white, pink card #FAD3DD, navy #0A1A8C.
- **Type**: compressed grotesk (Anton or Archivo wdth 62, 800) at 300px uppercase; body Inter Tight 400 at 48px with tight tracking.
- **Imagery & light**: flat vector silhouette plus die-cut sticker objects with a white keyline and drop shadow. Silhouettes can be drawn as simple shapes; sticker objects should be licensed icons/3D stickers or stock cutouts.
- **Focal**: the keyring in the palm, then down into the headline.
- **Signature**: one colour field with a tonal silhouette weaving through the headline.
- **Extend**: cobalt sections, sticker icons per feature, pink accent cards.

### 40 · Diagonal Light Portrait (ref: bigpay)
- **Layout**: light grey field with a broad diagonal gradient band (aqua to mint) cutting from top-left to bottom-right. Logo left, links centre with the active one in an outline pill, black pill CTA right. A centred cutout portrait of a smiling person holding a product card toward the camera. A huge ghost word (white, low contrast) runs across the lower half behind the subject. A 3-line headline sits top-right. Top-left: a bracket frame with an avatar pair, a big stat and a 2-line caption. A white circle CTA ("Get for free") with a black "+" badge and a thin ring overlaps the card. A white card at the bottom centre holds a 2-line title, a grey subline and a dual-wave line chart with a value tag. Thin bracket lines frame the bottom corners.
- **Palette**: bg #E8E8EA, ink #111, band #9BE8F2 → #8AF0C4, card #FFFFFF, ghost text rgba(255,255,255,.75).
- **Type**: Inter Tight 500 at 96px, -0.05em; ghost word 380px; stat 72px.
- **Imagery & light**: bright, high-key studio portrait, white clothing, soft frontal light; product held in the foreground in sharp focus. Stock search: "woman holding card smiling studio white".
- **Focal**: the face, then the held product, then the circle CTA.
- **Signature**: a diagonal colour band behind a cutout portrait, with a ghost word underneath.
- **Extend**: grey sections, white cards with wave charts, bracket corner frames.

### 41 · Serif Mascot Diorama (ref: PooPrints)
- **Layout**: warm cream field with soft photographic clouds at the upper corners. Logo left, centred links, black circle cart icon right. A centred 2-line headline: line 1 a tight sans, line 2 a large italic serif. A big centred character or object stands on a photographic park panorama (trees, buildings, lawn) that runs across the bottom edge. A green circle CTA is held in front of the subject. A 3-line statement and an icon + 2-line note on the left. A label and two overlapping tilted stat cards (white with a line chart, lime with a bar chart) on the right.
- **Palette**: cream #F3F0E8, ink #0F0F0F, green #7AB648, lime card #D9EFB0, white.
- **Type**: Inter Tight 500 at 150px, -0.06em; italic serif line (Instrument Serif Italic or Playfair Italic) at 170px; body 40px.
- **Imagery & light**: daylight park panorama cut out against the cream, plus a soft-lit 3D or photo subject. Use stock or licensed 3D for the subject, never a hand-drawn character.
- **Focal**: the subject and its circle CTA, framed by the headline above and the park below.
- **Signature**: a sans + italic serif headline over a centred subject standing in a cut-out landscape.
- **Extend**: cream sections, tilted stat cards, landscape strips as dividers.

### 42 · Misty Glass Widget Stack (ref: SyncDepth)
- **Layout**: full-bleed misty lake photo with a subject (person fishing) on the right. Logo left, links centre with the active one in a glass pill, white split pill "Pre-order | price" right. A centred vertical stack of large frosted-glass widget cards: a dial card with a dotted ring and value, a map/contour card with a chip and depth value, and a white tip card with a product cutout breaking its corner and a split pill CTA overlapping its bottom. Left: a small chip label and a 3-line headline. Bottom-left: avatar pair and stat. Right: a vertical tab list (active white, others muted) beside a thin arc with a dot. Bottom-right: a pin icon and a 2-line caption.
- **Palette**: mist #6F8193 → #2E3E4C, glass rgba(255,255,255,.14), text #FFFFFF, card #F2F3F5, ink #1C1F24.
- **Type**: geometric sans (Manrope or DM Sans 500) at 72px headline; widget labels 26px.
- **Imagery & light**: overcast, foggy, cool blue-grey landscape; subject small in frame; product cutout in soft studio light. Stock search: "fishing misty lake", "foggy lake mountains".
- **Focal**: the widget stack at centre, read top to bottom.
- **Signature**: a stack of product-UI glass widgets standing in the middle of a calm photo.
- **Extend**: photo bands with glass widgets, vertical tab switcher, split pill CTAs.
- **Variant** (ref: Everleeve): moody overcast mountain-pool photo with a person in the water; the 3 headline lines fade line by line (100%, 70%, 40% opacity); a glass video card beside the subject, avatar proof bottom-left, glass tag pills bottom-right.

### 43 · Hot Gradient Serif Portrait (ref: wisp)
- **Layout**: thin yellow promo bar at the top. Magenta-to-red gradient field. Serif wordmark left, serif nav centred, account icon and outlined oval cart right. A large cutout portrait of a joyful person (head tilted back, hair moving) fills the centre-right. A hand-drawn pink brush loop circles behind the subject and crosses the field. Left: a handwritten-style yellow stat, a 4-line serif statement and a yellow circle CTA ("Shop") overlapping it. A huge 3-line serif headline sits over the subject's torso, stepped right. A small 4-line serif line and a yellow link "Take a quiz ↗" below it. Bottom-left: a cream card with "What's new ↗" and product cutouts.
- **Palette**: gradient #B23A8A → #E3264A → #F7A6D6 (bottom), yellow #FFE62E, cream #FBF7EE, text #FFFFFF, brush pink #F59AE8.
- **Type**: soft editorial serif (Fraunces or Recoleta-style, 500) at 200px, -0.03em; script stat (Caveat or a signature script) in yellow.
- **Imagery & light**: bright, warm beauty light; candid, joyful expression with motion in the hair; subject cut out. Stock search: "woman laughing head back studio".
- **Focal**: the face, then the serif headline over the body.
- **Signature**: a hand-drawn brush loop around a joyful portrait on a hot gradient.
- **Extend**: gradient bands, cream product cards, yellow circle CTAs.

### 44 · Surreal Arch Daydream (ref: Clara)
- **Layout**: a surreal scene fills the hero: calm reflective water, a tall arch window of blue sky in the centre, a person rising from the water inside the arch with clouds where their head would be, a large pink sphere behind, rocks on both sides, small floating rocks and spheres, a pink door standing on the right rock. Tiny uppercase nav (name left, links centre, availability note right). Left column: a 2-line italic serif caption, a huge 3-line lowercase serif headline whose last word is a flowing italic script, two underlined text links with arrows and a 3-line statement. A dark bottom strip: "Latest project" with a thumbnail, an italic serif quote, "Featured in" list and a second thumbnail.
- **Palette**: sky #8FB0D6→#E9DCCF, water #C9C4C0, ink #1A1716, pink #E7A9A6, strip #1B1A1A.
- **Type**: high-contrast serif (Fraunces 300 or Playfair) at 150px, -0.03em; script word (Pinyon Script or an italic Didone) at 120px; labels 12px uppercase tracked.
- **Imagery & light**: soft overcast daylight, pastel surrealism, mirror-still water. Best generated (one composited scene); stock fallback: woman rising from water + cloud overlay + rock cutouts.
- **Focal**: the arch and the cloud head, then the script word.
- **Signature**: a sky-window arch holding a surreal subject in still water.
- **Extend**: dark bottom strips with thumbnails, italic serif pull quotes, floating sphere accents.

### 45 · Monolith Dusk Cinematic (ref: Arche)
- **Layout**: full-bleed cinematic dusk photo: a lone figure on a curved reflective platform, a towering curved monolith with a glowing orange edge on the right, clouds and mountains at sunset. Wide-tracked uppercase small nav; top-right status (dot + ONLINE + latency), a mini waveform, coordinates and a frame icon. Left: a small 2-line label with index (01 / ...), a huge 3-line ultra-light/thin uppercase headline with wide letters, a 2-line uppercase caption, an outlined rectangular ENTER button and a play + WATCH FILM link. Right: a vertical uppercase word list and a numbered step rail (01–04) with the active dot. Bottom-left: a small thumbnail with a 3-line caption; bottom-right: EXPLORE link with a rule.
- **Palette**: #0D1621→#2B3B4F, ember #FF8A2A, glow #FFC27A, text #EDEFF2, hairline rgba(255,255,255,.18).
- **Type**: geometric light sans (Manrope 200 or Inter Tight 200) at 130px uppercase, wide; labels in a mono or tracked caps at 11px.
- **Imagery & light**: golden-hour back light against blue shadows, wet reflective floor, high contrast. Generate or stock "lone figure monolith sunset".
- **Focal**: the glowing edge of the monolith and the tiny figure.
- **Signature**: HUD-like micro-labels framing a cinematic sci-fi landscape.
- **Extend**: numbered full-bleed chapters with the step rail, tracked caps labels.

### 46 · Golden Planet Horizon (ref: Aurelius)
- **Layout**: an inset rounded frame on beige. Inside: a deep amber-brown scene with a giant glowing planet arc filling the upper two thirds, gold dust specks, haze at the bottom and a tiny silhouetted figure standing on a reflective surface at the centre bottom. A glass nav pill centred at top (logo, links, dark "Try for free"). A "New" badge pill, a centred 2-line headline, a 2-line subline, a glass pill button and a text link with chevron. A "Trusted by" caption and a row of placeholder logos at the bottom.
- **Palette**: outer #E8DDCF, field #1E140C→#6B4A22, planet #E3B266→#F6D79A, text #FBF3E4.
- **Type**: Inter Tight 500 at 64px, -0.03em; body 18px.
- **Imagery & light**: warm volumetric glow from the planet, silhouette against the light. Generate the planet scene; stock fallback "planet horizon silhouette golden".
- **Focal**: the headline over the planet's brightest band, then the figure.
- **Signature**: one huge celestial body behind a centred SaaS headline.
- **Extend**: warm dark sections, glass pills, gold dust dividers.
- **Variant** (ref: Sync): a violet horizon arc glowing under a centred headline on black; a later section arranges photo tiles along an arc above a centred title.

### 47 · Light Streak Velocity (ref: Turing)
- **Layout**: pure black. Wordmark left (wide tracked caps), nav links with chevrons, a blue "Get started →" and a dark outlined Login right. Long-exposure light streaks fan out from a vanishing point at the left middle across the whole hero. A 2-line headline bottom-left with one word in a warm metallic gradient, a 2-line subline, a blue button and an outlined button. Two large stats with captions bottom-right.
- **Palette**: #000000, streaks #F2E6D6 / #9DB8D6 / #4A6A8A, CTA #1677FF, gradient word #CDBBA7→#F5EDE4.
- **Type**: Inter Tight 500 at 80px, -0.03em; stats 72px 400.
- **Imagery & light**: motion-blur light trails, cool with warm core. Best rebuilt as a canvas effect (speed streaks) rather than a photo.
- **Focal**: the vanishing point, pulling the eye to the headline.
- **Signature**: converging light streaks as the whole background.
- **Extend**: black sections, blue CTAs, big stat pairs.

### 48 · Surreal Monolith Portal (ref: EOSAI)
- **Layout**: twilight seascape: still water, a reflective causeway leading to a tall stone monolith with an arch cut through it, a large moon framed in the arch, a thin elliptical orbit ring around the monolith, small floating spheres and clouds, a lone figure on the causeway. Wordmark left (icon + tracked caps), uppercase nav with a dot under the active item and a hamburger. Left: a 2-line light headline with the last word in warm gold, a short rule, a 3-line paragraph, a circle arrow button with an uppercase link. Bottom-left: SCROLL with a thin line.
- **Palette**: sky #3B4656→#C9A98E, water #586474, text #F2EEE8, gold #E4C08F.
- **Type**: Inter or Manrope 300 at 84px; labels 12px tracked caps.
- **Imagery & light**: soft dusk back light, pastel sky, mirror reflections. Generate as one scene.
- **Focal**: the moon inside the arch, then the gold word.
- **Signature**: an orbit ring circling a monolith portal.
- **Extend**: twilight photo bands, circle arrow CTAs, gold accent words.

### 49 · Pixel Arrow Glow (ref: Lumina)
- **Layout**: navy-black top fading to a bright blue horizon glow, with a field of tiny pixel arrow glyphs that dissolve near the glow. Small logo and tracked mono nav. A mono badge ("■ NEW: ..."), a centred 2-line headline mixing a grotesk with condensed italic serif words, two small square mono buttons (white and black). Below the glow, a dark section with a centred 3-line statement, an app-icon tile (rounded square, dark glass) and a thin glowing line dropping into a hairline-grid section with a mono label.
- **Palette**: #050B1A, glow #6FA8FF→#E6F2FF, glyphs #2C5AA8, text #EAF2FF, buttons #FFFFFF / #111.
- **Type**: Inter Tight 400 at 64px + Instrument Serif Italic (condensed feel) for accent words; mono labels JetBrains Mono 12px.
- **Imagery & light**: no photography; all code-drawn (pixel field, glow, icon tile).
- **Focal**: the headline sitting on the glow line.
- **Signature**: a pixel-glyph field melting into a horizon glow.
- **Extend**: hairline grid sections, mono labels, icon tiles linked by glowing lines.

### 50 · Neural Orb Hub (ref: Boltshift)
- **Layout**: deep navy with a faint dot grid. Logo left, centred links, a glowing blue "Get started" right. A centred 2-line headline, a 2-line subline, a glowing blue button and a dark outlined button with an icon. Below: a glowing blue wire orb at the centre, with 4 dark glass cards around it (task chips, workflow steps, analytics bar chart with a delta chip, insights chips), each joined to the orb by a thin glowing line ending in a dot.
- **Palette**: #030A1C, card rgba(20,40,80,.45), line #2D7BFF, glow #5AA0FF, text #F2F6FF, delta green #5BE3A1.
- **Type**: Space Grotesk or Inter Tight 500 at 72px, -0.03em; card UI 14px.
- **Imagery & light**: no photography; the orb is a code-drawn effect (canvas/WebGL).
- **Focal**: the orb, then the four cards it feeds.
- **Signature**: an AI core wired to product cards.
- **Extend**: dark glass feature cards, connector-line diagrams, glowing primary buttons.

### 51 · Blue Bloom Terminal (ref: MagUSD)
- **Layout**: black with a large blue radial bloom rising from the bottom corners. Logo and links left, Sign in, a white "Request demo" and a dark "Try for free" right. A "New" badge pill, a centred one-line headline, a 2-line subline, a white pill and a blue pill. A dark rounded code terminal rises from the bottom centre with line numbers and coloured syntax. A row of placeholder logos fades across the bottom.
- **Palette**: #000000, bloom #2F6BFF→#7FA8FF, terminal #111216, syntax pink #E77BCB / green #7BE0A6 / amber #E8C26B, text #F5F7FF.
- **Type**: Inter Tight 400 at 88px, -0.04em; code JetBrains Mono 15px.
- **Imagery & light**: code-drawn glow; no photography.
- **Focal**: the headline, then the terminal.
- **Signature**: a product UI rising out of a coloured bloom.
- **Extend**: black sections, code cards, logo marquee.

### 52 · Ember Dashboard Flare (ref: Flake)
- **Layout**: dark brown with a warm orange light leak streaking across the top. An outlined amber badge, a large headline with a soft vertical gradient fill, a 2-line subline. A large dashboard frame bleeds off the right and bottom: sidebar with icons and sections, a header, a big ROI value, a thin line chart with a bright vertical flare at the current point and a dashed forecast, a stats row with deltas, then a table.
- **Palette**: #1A0D05→#3A1A08, ember #FF7A1A→#FFB347, text #F6E9DC, muted #A88B73, flare #FFE7B0.
- **Type**: Inter Tight 500 at 72px with gradient fill; UI 14px, numbers tabular.
- **Imagery & light**: code-drawn glow and flare; UI is the hero image.
- **Focal**: the flare on the chart.
- **Signature**: a light flare marking "now" on the product's chart.
- **Extend**: warm dark sections, dashboard crops with flare highlights.

### 53 · Dual Glow Pixel Dashboard (ref: trade app)
- **Layout**: black with a fine pixel-noise texture, an orange glow in the lower left and a green glow in the lower right. A centred logo mark, a 2-line centred headline, a light 2-line subline, a white and a grey button. A wide dashboard rises at the bottom in slight perspective, with a gradient border from orange to green, sidebar, balance cards and a bar strip.
- **Palette**: #050505, orange #FF6A1A, green #2BD67B, panel #121212, text #F4F4F4, muted #8C8C8C.
- **Type**: Poppins or Manrope 400 at 64px; UI 14px.
- **Imagery & light**: code-drawn pixel field and glows; UI is the hero image.
- **Focal**: the headline, then the glowing dashboard edge.
- **Signature**: two-colour edge glow on a rising dashboard.
- **Extend**: black sections, pixel-noise dividers, gradient-border cards.

### 54 · Stepped Prism Pyramid (ref: TARS)
- **Layout**: white page, hairline under the nav; nav links sit inside a light-grey segmented tray; dark square CTA right. A small "Grant recipient from [partner]" line top-centre. Behind it, an inverted stepped pyramid of square tiles (5 tiers, narrower going down) on a faint curved perspective grid, filled with a vertical lavender-to-violet gradient. A chrome 3D Y-shaped object floats at the pyramid's centre. Below: a 2-line title + 2-line caption left, a dark square CTA under the pyramid stem, a second title + caption + "More details →" right. Four pixel-dot pagination glyphs centred.
- **Palette**: #FFFFFF, grid #ECE9F5, gradient #F3E8FF → #C9A2FF → #6E4BFF, ink #111111, CTA #1C1C1E.
- **Type**: Manrope or Inter Tight 500, titles 40px, body 16px. Restrained, so the object stays the hero.
- **Imagery & light**: glossy chrome/iridescent 3D object with violet reflections, soft studio light. Generate or licensed 3D.
- **Focal**: the object at the pyramid centre.
- **Signature**: a stepped pixel-pyramid gradient as the stage for one 3D object.
- **Extend**: dashed-hairline bento grid, one black feature card beside lavender ones, pixel-dot glyph icons, 3D fragments cropping card edges.

### 55 · Editorial Ribbed Glass Grid (ref: Fluxlab)
- **Layout**: white with full-width hairline rows. Nav: numbered links ("01. Introduction 02. Case studies") left, centred wordmark, links right. Row 1: a 2-line very tight light headline across about 65%, a vertical hairline, then a 3-line caption + black pill CTA. Row 2: filter pills left, a centred uppercase tagline with one muted word, labelled links right. Row 3: two large tiles: a ribbed/fluted-glass photo with chromatic blur and a small overlaid title, and a black tile with a cobalt 3D form, a large light statement and "Try now ↗".
- **Palette**: #FFFFFF, ink #0B0B0C, cobalt #1E2BFF, hairline #E4E4E4, glass greys #CFD3D8.
- **Type**: Inter Tight 300–400 at 72px, -0.06em (very tight); labels 11px uppercase.
- **Imagery & light**: cobalt glossy 3D primitives and fluted-glass refraction. Stock search: "fluted glass blue", "abstract blue 3d shapes". The ribbed effect can also be rebuilt as a repeating-linear-gradient overlay over a blurred image.
- **Signature**: a very tight light headline in a hairline editorial grid with ribbed-glass imagery.
- **Extend**: numbered feature lists, sections split by long hairlines, a full-bleed grey section where ribbed glass overlays a 3D scene, a gallery with filter pills.

### 56 · Lightning Cut Fashion (ref: Bolt)
- **Layout**: a thin tab bar ("For merchants / For shoppers") on top. Warm putty field with a giant neon zig-zag cut running diagonally from bottom-left to top-right behind everything, bleeding off the top. Logo + 3 links left, text Login + dark pill CTA right. Left: neon "NEW" pill + link, a 3-line heavy headline, 3-line subcopy, dark pill CTA. Right: a low-angle fashion cutout (sole toward the camera, product in hand) breaking out of the neon shape. Below: a logo marquee band in off-white.
- **Palette**: putty #D3CCBD, neon #E6FF00, ink #121A12, off-white #F2F0EB, product green #3BD16F.
- **Type**: Archivo 800 or Inter Tight 800 at 92px, -0.04em; body 26px.
- **Imagery & light**: worm's-eye fashion shot, hard flash, one saturated product colour; cutout.
- **Focal**: the shoe sole and product, then the headline.
- **Signature**: one oversized neon geometric cut behind a dynamic cutout.
- **Extend**: putty sections, a neon word in section titles, white rounded cards with licensed spot illustrations or photos.

### 57 · Amber Haze Calm Portrait (ref: havenly)
- **Layout**: thin promo bar. A rounded hero card filled by one warm photo graded amber: a person with eyes closed, face lifted to the light, on the right; a dark amber gradient on the left carries the text. Links left, centred wordmark, cream pill CTA with a dark circle » right. Left: an outlined mono uppercase label chip, a 2-line light cream headline, a 2-line subline, a cream pill CTA with icon circle plus an outlined pill. Bottom-left: 3 translucent feature tiles (icon, title, one line). Bottom-right: a glass card "How are you feeling today?" with mood chips and a quoted line.
- **Palette**: #5A2A10 → #B5621E → #F0B060, cream #FBF3E6, glass rgba(255,240,220,.14), ink #2A1408.
- **Type**: Inter 400 at 72px, -0.03em; labels JetBrains Mono 11px.
- **Imagery & light**: golden-hour side/back sun, eyes closed, calm; the whole photo graded to one amber hue.
- **Focal**: the lifted face, then the mood card.
- **Signature**: a one-hue graded photo with an interactive mood-chip glass card.
- **Extend**: cream sections, an arc of tilted photo cards around a tick-mark semicircle, a stat row, mono chip labels.

### 58 · Wordmark Media Window (ref: Alture)
- **Layout**: off-white. A barcode-style mark and tiny label beside the logo; links right with a red count badge and a hamburger. A giant 2-word wordmark split to the two edges under the nav. Directly beneath, a rounded dark media window spans the width, with 4 tab labels on hairlines across its top. Inside: a dark abstract prism light flow. Bottom-left inside: mono eyebrow + 3-line white headline; centre: a mono "scroll to reveal" ticker; bottom-right: a contact chip with avatar and a small white button.
- **Palette**: #F6F5F2, ink #0D0D0D, window #07070C, prism #E5322B → amber → green → #3A4BFF, badge #E8462B.
- **Type**: Inter Tight 600 at 200px, -0.05em (wordmark); headline 48px 500; mono labels.
- **Imagery & light**: long-exposure prism / light-leak abstract (generate, stock "rainbow light leak dark", or rebuild in canvas/WebGL).
- **Signature**: a giant wordmark sitting directly on a dark media window.
- **Extend**: partner logos in white tiles, an offset statement section, numbered red badges.

### 59 · Colour Smear Hand-Held (ref: Enblox, Mofin)
- **Layout**: white. Centred: an italic serif kicker, a 2-line bold headline, a 2-line subline, an outlined pill CTA. Below: a hand holding a phone rises from the bottom in front of a wide horizontal blurred colour smear (orange, pink, violet) that fades to white above and below.
- **Palette**: #FFFFFF, ink #0A0A0A, smear #FF9E4A / #F04E98 / #A45CFF, mauve #9A7F96, glow #F3C6FF.
- **Type**: Inter Tight 600 at 72px, -0.04em, with Instrument Serif Italic for the kicker and accent words.
- **Imagery & light**: hand + phone cutout in soft light; the phone screen shows the product UI.
- **Signature**: a soft horizontal colour smear behind a hand-held phone on clean white.
- **Extend**: sans + italic-serif section headlines, 3-column feature rows, a full-bleed gradient band with a portrait to break the white.
- **Variant** (ref: Mofin): left-aligned headline whose ink fades from black to mauve across the words, an email-input pill with a dark button, hand + phone on the right over a pink radial glow with tiny scattered dots and x-marks.

### 60 · Fanned Story Cards (ref: Donatia)
- **Layout**: light grey. Centred: a tinted pill label, a 3-line heavy headline, a one-line subline, a dark pill CTA with a coloured circle arrow. Hand-drawn doodles (looping arrow, small heart) beside the CTA. Below: 3 tall rounded photo cards fanned (centre upright and raised, sides tilted back about 12°); the centre card holds a portrait with a glass testimonial overlay (avatar, quote, name). A lavender stat band with 3 big numbers and "+" overlaps the bottom of the fan.
- **Palette**: #F3F3F4, ink #111, lavender #D6CCF2, pink #E6A6E0, doodle #9C8BE0.
- **Type**: Archivo 700 at 80px, -0.04em; stats 72px.
- **Imagery & light**: candid warm daylight portraits and nature shots from stock.
- **Signature**: a fan of photo cards with a testimonial on the hero card.
- **Extend**: stat bands, doodle accents, story cards.
- **Variant** (ref: designer portfolio): a two-tone headline (first words grey, rest black), and one raised tablet-framed portrait centred in a flat row of website screenshots that fade out at both ends.

### 61 · Sky Coverflow Cards (ref: Aeline)
- **Layout**: a rounded hero card of blue sky and clouds. Mono tracked nav, a lime pill CTA top-right. Centred 2-line headline with the second line a lighter blue-white, a 2-line subline, a dark-blue mono pill and a lime pill with a black circle arrow. At the bottom, a curved coverflow row of product cards (chart, finance widget, portrait with income chips, dark statement card, chip cloud): middle cards face the viewer, outer ones turn in 3D and fade. Rating line and stars below.
- **Palette**: sky #1C7BEA → #7FC0F5, lime #DDF56A, ink #0E1116, card #FFFFFF, dark card #111.
- **Type**: Inter Tight 500 at 64px, -0.04em; nav JetBrains Mono 11px tracked.
- **Imagery & light**: clear blue sky with soft clouds; cards are code-drawn product UI.
- **Signature**: a 3D coverflow arc of UI cards floating in the sky.
- **Extend**: logo marquee, bento stat cards (lime, grey, photo, black), headlines with inline icon circles between words.
- **Variant** (ref: Aeline): a portrait against sky fills the right, headline left, and the card row runs flat along the bottom edge.

### 62 · Pastoral Prism Hill (ref: wellness template)
- **Layout**: full-bleed photo of a green hill under blue sky with tiny runners on the ridge; translucent rainbow prism streaks cross the scene diagonally. Centred 2-line headline (line 1 white, line 2 pale butter yellow), a small subline, a dark glossy pill CTA with an icon. A large cream rounded card overlaps the bottom edge with an icon, short title, two buttons and link columns.
- **Palette**: sky #6FB3E5 → #CBE6F7, grass #7C9A3E, butter #FFF6B0, cream #FFFDE8, ink #111.
- **Type**: Inter Tight 500 at 64px, -0.04em.
- **Imagery & light**: bright midday, wide landscape, small figures for scale; prism streaks as CSS gradient overlays with screen blend.
- **Signature**: tiny figures on a vast hill, crossed by prism streaks.
- **Extend**: cream cards on photo bands, airy light sections.

### 63 · Numbered Noir Accordion (ref: agency template)
- **Layout**: black. Thin outlined nav. A 3-line thin uppercase headline top-left with a blurred red glow blob behind one phrase and a hand-drawn lime ellipse looping around some words. A small outlined pill CTA. Below a hairline: a numbered accordion with huge thin numerals (01, 02…) cropped by the row lines, a title on the right and +/− circle toggles; the open row shows a detail column.
- **Palette**: #0B0B0B, text #FFFFFF, glow #E0352B, loop #C9F26B, hairline rgba(255,255,255,.25).
- **Type**: Poppins or Inter 300 at 80px uppercase; numerals 260px weight 200.
- **Imagery & light**: mostly type; a darkened studio photo further down.
- **Signature**: giant cropped numerals as accordion rows, plus a hand-drawn loop around words.
- **Extend**: repeat the loop around the closing contact headline; a red glow in one corner.

### 64 · Floating Tile Constellation (ref: WGMI)
- **Layout**: off-white with a fine dot grid. Centred 2-line bold headline, 2-line grey subline, dark pill CTA. Five or six rounded app-icon tiles holding 3D objects float around the headline at different sizes and depths (soft shadows, slight rotation). Dark pill CTA top-right. Below, a black section with tall collectible cards.
- **Palette**: #F2F2F2, dots #CFCFCF, ink #0A0A0A, tile accents lime #DDF53A, violet #8E6BFF, red #FF5A36.
- **Type**: Inter Tight 700 at 72px, -0.04em.
- **Imagery & light**: 3D objects or characters inside the tiles; licensed 3D or generated, never drawn.
- **Signature**: icon tiles orbiting a centred headline.
- **Extend**: black card gallery, mono footer, a character peeking over the footer.

### 65 · Grain Spotlight Mixed Type (ref: Wen Launch)
- **Layout**: dark charcoal with a soft grainy spotlight from top centre. Tiny nav, centred wordmark. A 3-line uppercase headline, staggered: line 1 wide grotesk, line 2 extended bold, line 3 a light high-contrast serif with a 4-line small caption beside it. A rotating circular "scroll to explore" text badge with an arrow centred below; a small label left and an arrow glyph right.
- **Palette**: #0E0E0F → #2A2A2C spotlight, text #F2F2F2, accent #FF4F5E.
- **Type**: Archivo wdth 125 700 mixed with Bodoni Moda or Cormorant 300, about 120px.
- **Imagery & light**: none in the hero; 3D render work cards lower down.
- **Signature**: a three-voice stacked headline under a grain spotlight, with a rotating badge.
- **Extend**: dark feature grid with red outline icons, large rounded work cards with glass caption bars.

## Adding styles
Before adding, compare each new reference with the Index and remove duplicates:
- The same image sent twice is added once.
- If it shares the layout skeleton and signature move with an existing style (same composition, only a different palette or subject), add it as a **Variant** line on that card instead of a new number.
- Only a new layout skeleton or a new signature move earns a new number.

For a new style, append a row to the Index, a row to the Signature motion table, and a card with the same fields: Layout, Palette, Type, Imagery & light, Focal (optional), Components (optional), Signature, Extend.