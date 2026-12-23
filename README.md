# New Year Greeting Designer (Claude Skill)

A Claude skill that turns 10 "Happy New Year 2027" UI concepts into a complete design-and-build workflow. Claude helps you pick a concept, then builds it as a single working HTML page with the right technique, accessibility, and performance rules.

## The 10 concepts
1. **Countdown Odometer Flip:** dark minimal odometer rolls 2026 to 2027, then a particle shimmer (CSS 3D transforms + small canvas)
2. **Neon Midnight City:** synthwave skyline, flickering neon "2027", clickable windows (SVG, CSS glow, JS)
3. **Interactive Fireworks Canvas:** tap to launch fireworks; bursts spell "2027" (canvas particles)
4. **Glassmorphism Greeting Card:** frosted cards over an aurora, tilt parallax (backdrop-filter, device orientation)
5. **3D Rotating "2027" Sculpture:** draggable gold numerals with confetti (three.js, procedural reflections)
6. **Scratch-to-Reveal Resolution Card:** foil to scratch away, random wish (canvas masking)
7. **Typographic Kinetic Poster:** variable-font type that morphs on scroll (GSAP ScrollTrigger)
8. **Lantern Sky Release:** type a wish, release a lantern (CSS animation, honest counter)
9. **Retro Terminal Boot-Up:** typed boot sequence, ASCII art, easter-egg commands (vanilla JS)
10. **Bilingual Personalized Greeting Generator:** name, theme, English or Bangla, exportable card (html2canvas, Web Share API)

## What the skill does
- Asks at most 3 quick questions (vibe, language, use), or picks a concept from a decision table
- Builds one self-contained HTML file for the chosen concept
- Applies shared rules: fast first paint, reduced-motion fallbacks, mobile-first layout, accessibility, performance caps, Bangla typography
- Runs a QA checklist before replying
- Suggests hybrids (for example fireworks after the odometer roll) and reuse for other occasions

## Installation
1. Put `SKILL.md` in a folder named `new-year-greeting-designer/`.
2. Zip the folder or upload `SKILL.md` where you manage skills in Claude (Settings, then Skills).
3. Enable the skill.

## Example prompts
- "Make a Happy New Year 2027 page. Surprise me."
- "Build the scratch-to-reveal card in Bangla for my sister."
- "I want the 3D gold 2027 with confetti."
- "Combine the fireworks and the odometer countdown."
- "Make a greeting generator where friends enter their name and download a card."

## Design decisions worth knowing
- **Offline-safe by design:** concept 5 builds numerals and reflections in code, since remote HDR maps and font files may be blocked in hosted pages.
- **Honest counters:** concept 8 never fakes a global wish count. It uses a real shared store if one exists, otherwise a clearly labeled per-device count.
- **Export-safe themes:** concept 10 avoids effects html2canvas can't render, and provides save fallbacks for pages where downloads are blocked.
- **Bangla care:** proper fonts, line-height, numerals option, and a note that "শুভ নববর্ষ" is commonly associated with Pohela Boishakh, so the skill offers alternatives for the Gregorian New Year.
- **Year variable:** everything keys off one `YEAR` constant, so the same skill works for 2028 and beyond.

## Customizing
- Add your brand colors, logo, or DiplomaByte styling to the Shared Foundations.
- Add more wishes, in English and Bangla, to the scratch card and terminal easter eggs.
- Add a `references/` folder with starter code for each concept, if you want faster builds.
