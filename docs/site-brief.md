# Site Brief — 3D Animation Portfolio

<!-- Design + content plan. Location: docs/site-brief.md -->
<!-- Imported by CLAUDE.md. Update this file when a decision changes. -->

## 1. Summary
A small, fast, dark-themed portfolio for a character animator and rigger.
Launch with 1–3 strong projects; the design must look complete with few items and grow cleanly as more are added.

**Specialties:** Character animation, rigging / technical.
Project pages should show both performance (the animation) and the technical side (rig controls, deformation, process).

## 2. Pages

### Home — `index.html`
1. **Header / nav** (every page): name or logo on the left; links: Work, About, Contact.
   "Contact" is a `mailto:` link to my email so it is one click away from anywhere.
2. **Hero (intro + reel, side by side)**
   - Left: one short intro line (name + what I do), e.g. `[NAME] — Character Animator & Rigger`.
   - Right: reel as a Vimeo/YouTube embed with a click-to-load thumbnail. No autoplay.
   - On phones: stacks, intro on top, reel below.
3. **Projects (alternating cards)**
   - Each card: large thumbnail or short muted loop + title + one-line description + "View project" link.
   - Desktop: image left / text right, then swapped on the next card.
   - Phones: stacked, image on top, text below.
4. **Footer** (every page): email, profile links, © year.

### Project page — `projects/[project-name].html`
Built from `projects/_template.html`. Flexible: core sections always appear, optional ones are deleted if unused.

| Section | Required? | Content |
|---|---|---|
| Title + one-liner | Required | Project title, short description |
| **Final result** | Required | Vimeo/YouTube embed, or short muted MP4 loop |
| **Process** | Required | Breakdown video, rig demo, process loop or image(s) |
| Details | Optional | Role, software, year, duration |
| Stills gallery | Optional | Rig controls, turnarounds, process shots |
| Client / brief notes | Optional | For freelance work: brief, what I delivered, result |
| Next project link | Required | Link to the next project (or back to home) |

### About / Contact — `about.html`
- One-line intro at the top (placeholder, optional).
- Email as a large, obvious `mailto:` link.
- Profile links: LinkedIn, Instagram (add/remove as needed), with accessible labels.
- No contact form, no CV download, no services list (for now).

## 3. Visual design

**Tone:** Dark, cinematic, minimal. The work is the star; the interface stays quiet.

**Colors** (starting values; adjust freely — keep contrast checks passing):
```css
--color-bg:       #0B0D10;  /* near-black page background */
--color-surface:  #15181D;  /* cards, slightly lifted */
--color-text:     #E8ECF1;  /* main text */
--color-muted:    #9AA4B2;  /* secondary text, captions */
--color-accent:   #D2306B;  /* magenta pink: links, buttons, highlights */
--color-border:   #262B33;  /* subtle dividers */
```
Accent is for interactive things only (links, buttons, focus outlines), so it reliably means "clickable."

**Typography** (Google Fonts, clean geometric sans-serif):
- Headings: **Outfit** (weights 500, 700)
- Body: **Inter** (weights 400, 500)
- Fallback stack: `system-ui, -apple-system, "Segoe UI", sans-serif`
- Use `font-display: swap` so text shows immediately while fonts load.

**General feel:**
- Generous spacing, large media, short text.
- Subtle hover effects only (e.g. slight card lift, accent underline). No flashy page animations.

## 4. Media guidelines
| Type | Where it lives | Format / limits |
|---|---|---|
| Reel, full project videos | Vimeo or YouTube | Embed with click-to-load thumbnail |
| Short loops (replacing GIFs) | `assets/video/` | MP4 (H.264), muted, under ~3 MB, with poster image |
| Thumbnails, stills | `assets/images/` | WebP, max 1600px wide, ideally under 200 KB |
| Icons | `assets/icons/` | SVG |

File names: lowercase with hyphens, e.g. `robot-rig-thumb.webp`.

## 5. Content checklist (to fill in)
- [ ] Name / display name: `[NAME]`
- [ ] Intro line: `My pink portfolio ;)`
- [ ] Email: `[EMAIL]`
- [ ] Reel link (Vimeo/YouTube): `[REEL URL]`
- [ ] Profile links: `[LINKEDIN]`, `[INSTAGRAM]`
- [ ] Project 1: title, one-liner, final video, process asset, thumbnail
- [ ] Project 2: (optional at launch)
- [ ] Project 3: (optional at launch)
- [ ] Favicon / logo (optional)

## 6. Open decisions
<!-- Things not decided yet. Claude Code: ask before choosing any of these. -->
- Exact name/logo treatment in the header.
- Project order on the home page.
- Whether to add a services list or CV later.
- Custom domain (e.g. sapiranimations.com) later, vs. staying on `sapiranimations.github.io`.

## 7. Tests: is the site functional and readable everywhere?
<!-- Plain HTML/CSS/JS with no build tools means no automated test framework.
     These are repeatable manual tests: run them before every push. Mark each PASS / FAIL. -->

**How to run the site locally:** in Terminal, from the project folder, run `python3 -m http.server 8000`, then open `http://localhost:8000`. Press Ctrl+C to stop it.

**Test matrix (check each row at least once):**

| Device / width | How to test |
|---|---|
| Phone, 375px wide | Browser dev tools → device toolbar → iPhone SE / iPhone 14; also try a real phone |
| Tablet, 768px wide | Dev tools → iPad Mini |
| Laptop / desktop, 1280px+ | Normal browser window |

| Browser | Notes |
|---|---|
| Chrome (latest) | Main reference |
| Safari (Mac and iPhone) | Check video, fonts and the pencil filter effect |
| Firefox (latest) | Check layout and the pencil filter effect |
| Edge (latest) | Same engine as Chrome, quick check |

### 7.1 Functional tests
| ID | Test | Expected result |
|---|---|---|
| F1 | Open every page (`index.html`, `about.html`, each file in `projects/`) | Loads with no 404s; browser console shows no red errors |
| F2 | Click every nav link (Work, About, Contact) and the logo/name | Work jumps to the project cards; About opens `about.html`; Contact opens an email draft; the name goes home |
| F3 | On each project page click "Back to all work" / "Next project" | Goes to the right page (relative links work from inside `projects/`) |
| F4 | Click every project card (image, title and "View project") | Opens the matching project page |
| F5 | Click play on a click-to-load video | The Vimeo player loads and plays; nothing loads before the click |
| F6 | Load the home page with the hero reel | Reel starts muted by itself, never with sound; the "Unmute" button works |
| F7 | Let a video finish | Thumbnail and play button come back |
| F8 | Reload the page with the network set to "Slow 3G" in dev tools | Text appears first; images fill in; the page stays usable |
| F9 | Search every page for leftover placeholders: `grep -rn "\[[A-Z ]*\]" --include="*.html" .` | No `[EMAIL]`, `[LINKEDIN]`, `[PROJECT TITLE]` etc. left on a live page |
| F10 | Check file sizes: `find . -type f -size +10M` | Prints nothing (no file over 10 MB; thumbnails ideally under 200 KB) |

### 7.2 Responsive layout tests
| ID | Test | Expected result |
|---|---|---|
| R1 | At 375px, scroll the whole page | No sideways scrolling; nothing cut off |
| R2 | At 375px, look at the hero | Name and title on top, reel below, button reachable |
| R3 | At 800px and wider, look at the hero | Reel on the right, its left edge fades behind the name and title |
| R4 | At 800px and wider, look at the project cards | Image and text sit side by side and alternate left/right |
| R5 | At 375px, open a project page | Videos fit the screen width; the Details list is readable |
| R6 | Rotate a phone (or resize 375 → 667px) | Layout adapts without overlap |
| R7 | Zoom the browser to 200% | Text is still readable; nothing overlaps |

### 7.3 Readability and accessibility tests
| ID | Test | Expected result |
|---|---|---|
| A1 | Check text colour against the background with a contrast checker (e.g. WebAIM) | Body text at least 4.5:1; large handwriting at least 3:1 |
| A2 | Read the home page at phone size | Smallest text (paragraphs, footer) is still comfortably readable; handwriting stays legible |
| A3 | Text over video (name and title on the reel fade) | Still readable on the brightest frame of the video |
| A4 | Use only the keyboard (Tab, Shift+Tab, Enter) | Every link and button can be reached; the focus outline is always visible; "Skip to content" appears first |
| A5 | Turn on "Reduce motion" in the operating system | Hero reel does not autoplay; looping clips pause; no decorative animation |
| A6 | Turn on a screen reader (VoiceOver: Cmd+F5) and tab through a page | Images have meaningful alt text; headings are in order; the video buttons say what they play |
| A7 | Block Google Fonts (dev tools → Network → block `fonts.googleapis.com`) | Page falls back to system fonts and stays readable |

### 7.4 Pencil-effect tests (sketchbook version)
| ID | Test | Expected result |
|---|---|---|
| P1 | Turn JavaScript off (dev tools → Settings → Disable JavaScript) and reload | Page still looks correct with plain borders (the `pencil` class is only added by `js/main.js`) |
| P2 | View in Safari, Firefox and Chrome | Pencil edges render in all three; lines and handwriting are not blurry or clipped |
| P3 | Look at text near the edges of its box (button, "Contact", card names) | No letters cut off by the filter area |
| P4 | Scroll the home page on a phone | Scrolling stays smooth (SVG filters can be slow on old phones; if it stutters, reduce the number of filtered elements) |
| P5 | Check that images and videos have no pencil effect | Thumbnails and the player are crisp |

### 7.5 Test log
Copy this table into a note each time you test before publishing.

| Date | Browser / device | Tests run | Failures and notes |
|---|---|---|---|
| | | | |
