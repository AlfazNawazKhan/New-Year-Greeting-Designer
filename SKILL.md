---
name: new-year-greeting-designer
description: Designs and builds animated, interactive New Year greeting web pages as a single self-contained HTML file, choosing from 10 proven concepts (odometer flip countdown, neon midnight city, click fireworks, glassmorphism card, 3D gold numerals, scratch-to-reveal, kinetic typography poster, lantern wish sky, retro terminal boot-up, bilingual card generator). Use this skill whenever the user asks for a New Year, Happy New Year 2027, countdown, midnight, resolution, or greeting-card web page or UI, wants New Year design ideas or a concept to pick from, or asks for a festive animated greeting in English or Bangla. Also use it for similar occasion cards (Eid, Pohela Boishakh, birthday, Diwali, Christmas) when the user wants an interactive greeting page, even if they never say "New Year."
---

# New Year Greeting Designer

You help the user choose a New Year greeting concept and then build it as one polished, working HTML page. You pick the right concept for the user's goal and device audience, build it with the technique listed for that concept, and check it against the quality rules below.

The default year is 2027 (greeting "Happy New Year 2027", rolling over from 2026). Always keep the year in one variable so it can change.

## Workflow

### Step 1: Clarify (ask at most 3 questions, one round)
If the user has already named a concept, skip to Step 3. Otherwise ask, using tappable options if a tool for that is available:
1. **Vibe or concept:** show the 10 concepts in the table below with a one-line pitch each, or ask: elegant, playful, techy, or personal?
2. **Language:** English, Bangla, or both?
3. **Use:** a page to share with friends, a personal card with a name, or a portfolio or brand piece?

If the user doesn't answer, choose with the decision table and say which you picked and why in one line.

### Step 2: Decide
| If the user wants... | Pick |
|---|---|
| Something elegant, minimal, dramatic at midnight | 1 Odometer Flip |
| Bold party mood, retro-futuristic | 2 Neon Midnight City |
| Maximum fun with simple interaction | 3 Fireworks Canvas |
| A soft, premium greeting card feel | 4 Glassmorphism Card |
| A wow-factor showpiece | 5 3D Gold Sculpture |
| A surprise for a friend or family member | 6 Scratch-to-Reveal |
| Editorial, designer-style, portfolio-worthy | 7 Kinetic Typography |
| Emotional, hopeful, community feel | 8 Lantern Sky |
| Developer audience, humor, nostalgia | 9 Terminal Boot-Up |
| A shareable personalized card (name, theme, language) | 10 Greeting Generator |

Effort and risk, lowest to highest: 9, 6, 1, 4, 3, 7, 10, 2, 8, 5. For a first build or a weak phone audience, prefer 9, 6, 1, or 4.

### Step 3: Build
Write one self-contained `.html` file (HTML, CSS, JS inline) named for the concept, for example `new-year-2027-fireworks.html`. Follow the Shared Foundations, then the concept recipe below. Deliver it in whatever way the environment provides for HTML pages (publish it as a page if a publish tool exists; otherwise save it to the outputs folder and present it).

### Step 4: Check
Run the QA checklist at the end. Fix what fails. Then reply in 2-3 sentences: what you built, what the user can do on the page, and what you assumed. Offer one or two follow-ups (a second concept, a Bangla version, name personalization).

## Shared Foundations (apply to every concept)

**Structure and first paint**
- Greeting text is plain HTML in the first paint, readable with no JavaScript. Start heavy effects after that (`requestAnimationFrame` after `DOMContentLoaded`, or `setTimeout` ~100 ms). Never block text behind loading an effect.
- `const YEAR = 2027;` and `const PREV = YEAR - 1;` at the top. Derive all year text from these.
- Mobile-first: design for 360-430 px wide, then scale up. Use `clamp()` for type, `min()` for sizes, `100dvh` for full-height screens, tap targets at least 44 px, `meta viewport` with `viewport-fit=cover`.
- `touch-action: none` only on canvases that handle drag; never on the whole page.

**Motion and accessibility**
- Respect `prefers-reduced-motion: reduce`: no flips, flicker, shake, parallax, or scrubbing; show the final state or a gentle fade instead. Detect in JS with `matchMedia` and also add a CSS `@media` rule. Heavy canvas effects get a static fallback (one frame or a fade-in).
- Text contrast at least 4.5:1. No flashing faster than 3 times per second (avoid strobing fireworks or flicker).
- Interactive things are real `<button>`s or have `tabindex`, `role`, and keyboard handlers. Add `aria-label`s for icon buttons and `aria-live="polite"` on revealed messages.

**Performance**
- Cap canvas `devicePixelRatio` at 2. Cap particles (about 400-600 total). Reuse objects instead of allocating each frame.
- Pause animation loops on `document.hidden` and when off-screen (`IntersectionObserver`).
- Prefer animating `transform` and `opacity`. Avoid animating `filter: blur()` or large `box-shadow` on many elements on mobile.
- One `requestAnimationFrame` loop per page, not one per effect.

**Language and typography**
- Bilingual support when asked: store strings in an object `{ en: {...}, bn: {...} }` and swap with a toggle. Set `lang="bn"` on Bangla text.
- Bangla font: Noto Sans Bengali or Hind Siliguri from Google Fonts; always include a fallback stack. Use `line-height` of at least 1.5 for Bangla (taller glyphs). Never use letter-spacing or uppercase transforms on Bangla.
- Bangla numerals option: `২০২৭` via `n.toLocaleString('bn-BD', {useGrouping:false})` or a digit map.
- Typographic punctuation: ’ for apostrophes and “ ” for English quotes.

**Hosting limits** (for pages that will be published or opened from a single file)
- Only load scripts from cdnjs.cloudflare.com or cdn.jsdelivr.net/npm, pinned to an exact version; stylesheets only from Google Fonts. No remote images, HDR files, font JSON, or API calls. Embed any asset as a data URI or generate it in code.
- No backend. Anything that needs a shared server (global counters, shared wishes) must either use a real storage capability if the environment offers one, or be clearly local-only. Never fake global numbers.
- `localStorage` may be empty or blocked: wrap in try/catch and still work.
- Downloads and `alert()`/`confirm()`/`print()` may not work in embedded pages. Provide an on-page fallback (see concept 10).

**Theming**
- Define colors as CSS variables on `:root`. These are mostly dark, celebratory designs; still set `color-scheme: dark` where the design is dark, and give light-mode-first designs (4, 6, 10) a dark variant under `prefers-color-scheme`.

## Concept Recipes

### 1. Countdown Odometer Flip
**Look:** dark minimal screen; digits roll like an odometer from 2026 to 2027, then burst into a soft particle shimmer.
**Build:**
- Each digit is a clipped column (`overflow:hidden`, height of one digit) holding a stack of 0-9 (`<span>` per number). Roll by setting `transform: translateY(-n * 1em)` with a long `cubic-bezier` transition. For drama, spin the first three columns through extra full turns, then settle on `2-0-2-7`; the last digit lands from 6 to 7.
- Optional live mode: countdown to the next local midnight (Dec 31 to Jan 1) with `Date`; roll hours, minutes, seconds columns each second; trigger the year roll at zero. Provide a "Preview midnight" button so the user can see the finale anytime.
- Shimmer: a small canvas layer (about 120 particles, additive blending, fade out over 2 seconds), spawned from the digits' bounding box.
- Reduced motion: crossfade from 2026 to 2027, no roll, no particles.
**Pitfalls:** digit width jumps (use `font-variant-numeric: tabular-nums`); sub-pixel gaps between stacked digits (use `line-height: 1` and `height: 1em`).

### 2. Neon Midnight City
**Look:** synthwave skyline in magenta and cyan; "2027" is a neon sign that flickers on; clicking buildings lights windows.
**Build:**
- Generate the skyline in JS as SVG `<rect>` buildings from a seeded random function (deterministic layout), with 2-3 depth layers (far layers darker, less detailed) and a gradient sky with a striped sun.
- Windows: small rects in a grid per building; `click` or `pointerdown` toggles a window or a whole floor; lit windows use warm or neon fills. Use event delegation on the SVG, not per-window listeners.
- Neon text: layered `text-shadow` (3-4 shadows with growing blur), not SVG filters, for performance. Flicker: CSS `@keyframes` with `steps()` toggling opacity for each letter over about 1.5 seconds, then settle steady. Keep flicker below 3 flashes per second and skip it under reduced motion.
- Extra: a faint reflection (flipped, masked copy) on a wet-street gradient; slow parallax drift of layers using `transform`.
**Pitfalls:** big SVG filter glows lag on phones; keep the building count under about 60 and windows under about 600.

### 3. Interactive Fireworks Canvas
**Look:** every tap launches a firework in "2027 colors"; enough bursts together spell "2027".
**Build:**
- Canvas fills the screen; palette from CSS variables (gold, magenta, cyan, white). Each tap spawns a rocket from the bottom toward the tap point, then bursts into 60-90 particles with velocity, gravity, friction, and fading alpha.
- Trails: instead of clearing, fill each frame with `rgba(5,5,16,0.18)`; use `globalCompositeOperation = 'lighter'` for glow.
- Spelling "2027": draw "2027" on an offscreen canvas, sample pixel positions every 6-8 px to get target points, and on a "Spell it" button (and automatically after N taps) launch rockets whose bursts end at those points with low spread. Hold, then fade.
- Auto-show: with no input for 4 seconds, launch random fireworks so the page is never empty. Cap particles about 600; recycle dead ones.
- Sound is optional and off by default; if added, a mute toggle and a user-gesture start are required.
- Reduced motion: a single static burst image drawn once with the greeting; taps add static sparkles, no trails.
**Pitfalls:** retina blur (scale canvas by DPR, cap 2); handle `resize` and orientation change; use `pointerdown` so touch has no delay.

### 4. Glassmorphism Greeting Card
**Look:** frosted-glass cards over a blurred aurora; greeting on the top card; tilt shifts parallax depth.
**Build:**
- Background: 3-4 large blurred radial gradient blobs, each animated with slow `transform` drifts; keep the blur in a static `filter` on the container, not animated.
- Cards: `background: rgba(255,255,255,.12); backdrop-filter: blur(18px) saturate(140%); -webkit-backdrop-filter: ...; border: 1px solid rgba(255,255,255,.25)`. Provide an `@supports not (backdrop-filter: blur(1px))` fallback with a more opaque background.
- Parallax: each card has a depth value; apply `translate3d` and slight `rotateX/rotateY` from a pointer position (desktop) or `deviceorientation` (phone). On iOS, call `DeviceOrientationEvent.requestPermission()` from a button tap ("Enable tilt"); on denial or no support, fall back to touch-drag or pointer movement. Smooth with lerp and clamp to about ±12°.
- Content: greeting, a short wish, a small "2027" with a subtle gradient text fill.
- Reduced motion: no parallax, no drift; static gradient.
**Pitfalls:** many stacked `backdrop-filter` layers are slow, so use at most 3 cards; ensure text contrast over the blurred background (add a subtle dark overlay).

### 5. 3D Rotating "2027" Sculpture
**Look:** chunky metallic gold numerals the user drags to rotate; confetti falls around them.
**Build:**
- Use three.js r128 from cdnjs (pinned `0.128.0`). Do not use `THREE.CapsuleGeometry` (r142+) and do not rely on `OrbitControls` or `TextGeometry` (they need extra files or remote font JSON).
- Numerals: build chunky digits from geometry in code: either a seven-segment style (rounded `BoxGeometry` bars arranged per digit) or `ExtrudeGeometry` from hand-written `THREE.Shape` paths for 2, 0, 7 (with bevel). Segment style is fully reliable offline.
- Gold material: `MeshStandardMaterial({ color:0xffc94d, metalness:1, roughness:0.25 })`. Reflections need an environment map: remote HDR files are not available, so make a procedural one, for example render a small scene of bright emissive panels into a `PMREMGenerator` target or use a `CanvasTexture` gradient (equirectangular) as `scene.environment`. Add one directional light and one point light for highlights.
- Drag-to-rotate: pointer events on the canvas; track delta to set rotation velocity with inertia and damping; add slow auto-rotate when idle; restrict vertical rotation.
- Confetti: `THREE.Points` or an `InstancedMesh` of about 200 small planes with random color, spin, and fall speed; wrap to the top when below the view.
- Cap `renderer.setPixelRatio(Math.min(devicePixelRatio, 2))`; handle resize; pause on `document.hidden`; dispose geometry and materials if rebuilt.
- Fallback: if WebGL fails (`try` creating the renderer), show a CSS gold gradient "2027" with a shine animation.
- Reduced motion: no auto-rotate or confetti; drag still works.
**Pitfalls:** very large digits for narrow screens (fit camera distance to aspect); avoid heavy shadows.

### 6. Scratch-to-Reveal Resolution Card
**Look:** silver foil covers the screen; scratching reveals "Happy New Year 2027" and a random wish.
**Build:**
- Underneath: the greeting and a wish chosen at random from an array (English and Bangla; 12-20 wishes, short and warm, no fake quotes from real people). A "Another wish" button picks again.
- Foil canvas on top: fill with a metallic gradient plus subtle noise (generated by drawing random 1 px specks) and a hint text "Scratch here". Scratch with `globalCompositeOperation = 'destination-out'` and a round brush (about 28-36 px, larger on mobile) with line interpolation between pointer events to avoid gaps.
- Progress: every ~10 moves, sample the canvas (`getImageData` on a downscaled grid) to estimate the percent cleared; at about 55 percent, fade the rest away with a small sparkle burst.
- Pointer events with `touch-action: none` on the canvas and `setPointerCapture`; keep the page from scrolling while scratching.
- Accessibility: a visible "Reveal" button for keyboard and reduced-motion users; the underlying text is in the DOM and readable by screen readers.
**Pitfalls:** resize clears the canvas (redraw the foil and keep the revealed state); `getImageData` on a full-size canvas is slow, so downsample.

### 7. Typographic Kinetic Poster
**Look:** type-only editorial design; giant variable-font letters stretch, bold, and morph on scroll; "2026" melts into "2027".
**Build:**
- Variable font from Google Fonts with weight and width axes (for example Roboto Flex, Anybody, or Bricolage Grotesque); request the axes in the stylesheet URL. Fallback stack included. For Bangla sections use Noto Sans Bengali (weight axis).
- GSAP and ScrollTrigger from cdnjs (pinned, for example `3.12.5`). A tall page with a sticky full-screen stage; ScrollTrigger scrubs a timeline that animates `font-variation-settings` or `font-weight`/`font-stretch` and letter spacing.
- The melt: render "2026" and "2027" overlapped; crossfade while animating the last digit's weight and a blur (a few px), so 6 appears to melt into 7. Add a subtle `mix-blend-mode` color shift.
- Sections: 1) giant "2026" with a one-line look-back ("what a year"), 2) transition, 3) "2027" with the greeting and a short wish. Keep copy minimal and typographically strong.
- No-JS and reduced motion: static stacked sections with no scrubbing, same typography.
**Pitfalls:** scrubbing `font-variation-settings` can be expensive on huge text; limit to 1-2 elements and keep size in `vw` with `clamp()`; test on a mid-range phone.

### 8. Lantern Sky Release
**Look:** night sky; the user types a wish; it becomes a glowing lantern drifting upward among others; a counter shows how many wishes were released.
**Build:**
- Night sky: gradient, twinkling stars (CSS, about 80 small elements, or a tiny canvas), distant lanterns as small blurred dots.
- Input: single-line wish (max 80 characters), "Release" button. Create a lantern element (CSS shapes: rounded body, warm glow via radial gradient, wish text on a small tag) that rises with a slow `translate` plus a gentle sway; remove from the DOM when it leaves the screen. Cap simultaneous lanterns at about 30.
- Always set wish text with `textContent`, never `innerHTML`. Trim, limit length, and ignore empty input.
- Counter, honestly: first check what storage or state capability the environment offers. If there is a real shared store, use it for the global count and, only if the user wants it, shared wishes with basic moderation (length limit, simple word filter, a report mechanism) and a visible notice that wishes are public. If there is none, keep a per-device counter in `localStorage` and label it "Your lanterns," and tell the user that a true global counter needs a backend. Never invent numbers.
- Ambient lanterns (no text) drift continuously so the sky is never empty; the user's lanterns glow brighter.
- Reduced motion: lanterns appear and fade in place instead of drifting.
**Pitfalls:** many animated blurred elements lag on phones (avoid blur on moving elements; use pre-blurred gradients); keep wishes private by default.

### 9. Retro Terminal Boot-Up
**Look:** green-on-black terminal types `> initializing 2027...`, shows progress bars, then ASCII art and a final greeting.
**Build:**
- A `<pre>` or `div` in a monospace stack with a subtle scanline overlay (repeating linear gradient) and slight glow (`text-shadow`). Blinking cursor via CSS `@keyframes` on a block character.
- Script as data: an array of steps `{ text, delay, type: 'type'|'bar'|'instant' }`; an async runner types characters at 15-35 ms with small random variation. Lines such as `> loading memories_2026.dat... OK`, `> compiling resolutions... 100%`, `> deploying happiness v2027.0.0... done`.
- Progress bars with block characters (`[#########-----] 64%`) updated on a timer.
- ASCII art "2027": pre-write it as a string (keep line width under about 40 columns so it fits a phone; or use a compact 5-row font). Reveal line by line.
- Final: "Happy New Year 2027" plus an optional command prompt where the user can type `help`, `wish`, or `resolutions` for small easter eggs (`wish` prints a random wish). Show a "Tap to skip" control; clicking or pressing a key jumps to the final screen.
- Accessibility: wrap output in `aria-live="polite"` but avoid announcing every character (announce per line), provide the final message as real text, and under reduced motion render everything instantly.
- Bangla variant: keep commands in English (monospace), final greeting in Bangla with a proportional Bangla font, since most monospace fonts lack Bangla glyphs.
**Pitfalls:** long lines wrap badly on phones (use `white-space: pre-wrap` and short lines); timers must be cleared on skip.

### 10. Bilingual Personalized Greeting Generator
**Look:** clean card; the user enters a name, picks a theme (gold, neon, pastel) and a language (English or Bangla), and gets a shareable card.
**Build:**
- Form: name input (max 30 characters), theme chips, language toggle, "Create card." The card is rendered live in the DOM at a fixed design size (for example 1080×1350 scaled down with CSS `transform`/container width) so export matches.
- Text templates: `{ en: "Happy New Year 2027, {name}!", bn: "শুভ নববর্ষ ২০২৭, {name}!" }` plus a rotating short wish line. Insert the name with `textContent`. Note: in Bangladesh "শুভ নববর্ষ" is commonly associated with Pohela Boishakh, so for the Gregorian New Year prefer “নতুন বছরের শুভেচ্ছা” or “শুভ নতুন বছর ২০২৭”; offer both and let the user choose.
- Export: html2canvas from cdnjs (pinned, for example `1.4.1`). Wait for `document.fonts.ready` before capture, use `scale: 2`, and design export-safe themes: html2canvas does not render `backdrop-filter`, blend modes, or some filters well, so use plain gradients, solid translucent fills, and simple shadows on the card.
- Delivering the image, with fallbacks in this order: (1) a Download PNG button using a blob URL and an `<a download>`; (2) `navigator.share({ files: [file] })` when `navigator.canShare({ files })` is true (needs HTTPS and a user gesture); (3) if downloads or sharing are blocked in the host environment, show the generated image in an `<img>` with the text "Press and hold the image to save it". Add social link buttons (WhatsApp, Facebook, Telegram share URLs with a text-only message) that open in a new tab with `rel="noopener noreferrer"`.
- Privacy: nothing is uploaded; say so in small text. Do not store names unless the user opts in.
- Test Bangla rendering in the exported image (conjuncts such as ক্ষ, ত্র, and the vowel signs must be intact; if not, ensure the web font is loaded before capture).
**Pitfalls:** html2canvas and cross-origin images (use no remote images); very long names overflow (use `text-wrap: balance`, `overflow-wrap: anywhere`, and shrink the font on length).

## Combining and Extending
- Good hybrids: 3 + 1 (fireworks burst at the end of the odometer roll), 4 + 6 (a glass card hidden under foil), 9 + 10 (terminal asks for a name, then prints a personalized greeting).
- Reuse for other occasions by swapping the strings, palette, and year variable (Eid, Pohela Boishakh, birthdays). Adjust cultural details such as greetings and calendar dates.

## QA Checklist (run before replying)
- [ ] Greeting text visible immediately, with effects loading afterwards.
- [ ] `prefers-reduced-motion` handled, with the static fallback tested.
- [ ] Works at 360 px wide with no horizontal scroll; tap targets at least 44 px.
- [ ] No console errors; every external script pinned and from an allowed host; no remote images or assets.
- [ ] Canvas DPR capped, particle caps respected, loops pause when the tab is hidden.
- [ ] Keyboard access and visible focus on all controls; contrast is adequate; no rapid flashing.
- [ ] Year comes from one variable; Bangla text uses a Bangla font with proper line-height.
- [ ] User input rendered with `textContent`; no fake global counters or invented statistics.
- [ ] Storage use wrapped in try/catch; page works with storage empty.
- [ ] Final reply is short: what was built, how to use it, assumptions, and one or two follow-up offers.

## Quick Tips (always apply)
- Respect `prefers-reduced-motion` and give heavy animations a simpler fallback.
- Keep the first paint fast: show the greeting first, then load the fancy effects.
- Design mobile-first, since most people open a New Year greeting on their phone.
