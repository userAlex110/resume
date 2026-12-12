> Current workflow: follow AGENTS.md and README.md. The generic resume uses index.html and campus.css on main. Keep company variants on separate apply/<company>/<role> branches. Verify A4 output after edits. The layout and folder instructions below describe the legacy version only.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static HTML/CSS resume website for Wang Zichen (王梓晨), a Robotics Engineering student at Chengdu University (class of 2027). No JavaScript, no build step, no dependencies to install.

The document serves two targets from one source:

- **Web** — a responsive page that collapses to a single column below 768px.
- **Print** — an **A4 PDF** when printed from the browser. One page is the design target, but the content currently runs to two; see "Print pipeline" below before changing any content.

Career focus is embedded systems, ROS, and RTOS, which is why the STM32MP1 project leads the experience list.

## Project Structure

```
.
├── index.html        # Canonical generic resume (semantic HTML only, no inline styles)
├── style.css         # Screen styles, responsive rules, and the @media print block
├── favicon.png       # Website icon
├── codeswing.json    # CodeSwing extension configuration (empty)
├── .nojekyll         # Tells GitHub Pages to serve files verbatim, no Jekyll
├── build/            # Gitignored scratch dir for local PDF renders
├── <company>/        # Self-contained tailored versions — see "Multi-version Resumes"
└── README.md         # Project description and usage
```

## Development

### Viewing the Resume

Open `index.html` directly in a browser, or use the CodeSwing VS Code extension with `codeswing.json`.

### Printing to PDF

Open `index.html` in a browser, then Ctrl+P (Cmd+P on Mac) → "Save as PDF" → enable "Background graphics".

### Verifying the PDF from the command line

The page count is the fastest way to catch a layout regression. Chrome's headless mode renders the same print stylesheet the browser uses:

```bash
mkdir -p build
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=build/resume.pdf \
  "file://$PWD/index.html"
pdfinfo build/resume.pdf | grep -E "^(Pages|Page size)"   # expect: 1 page, 594.96 x 841.92 pts (A4)
```

Note: headless Chrome on macOS currently fails to fetch the Font Awesome CDN (TLS handshake error), so icons render blank in command-line PDF output. They render normally in a real browser. This makes the page-count check reliable but the visual check incomplete — verify icons in a browser.

## Architecture Notes

### Layout

- Screen: two-column grid, sidebar 32fr + main 68fr, page capped at 900px wide.
- Mobile: collapses to one column below 768px.
- Print: **26fr / 74fr**, forced with `!important` so the mobile breakpoint cannot collapse it. Print needs a wider main column than screen because the main column is what determines whether the resume fits on one page.

Three details worth knowing:

- Use `fr`, not `%`. With `grid-template-columns: 32% 68%` the tracks sum to 100% of the container *before* the gap is added, so the row overflows by the gap width (~19px at desktop size, which produced a horizontal scrollbar at narrow widths). `fr` resolves against the space left after gaps.
- The `!important` is load-bearing: without it the 768px mobile breakpoint can win in print depending on page width.
- The screen and print ratios intentionally differ. Do not "unify" them without re-measuring the page count.

### Print pipeline

All print rules live in a **single** `@media print` block at the end of `style.css`. This is deliberate — print behaviour used to be split between that block and an inline `<style media="print">` in `index.html`, and the two drifted apart.

Invariants to preserve:

- `@page { size: A4 }` — without it, Chrome defaults to US Letter (612×792pt), which is 50pt shorter and silently pushes content onto a second page.
- `body` has **no padding** in print. Page margins come only from `@page { margin: 0.75cm 0.7cm }`. Adding padding back stacks on top of the `@page` margin and eats the space budget.
- Print `font-size` is 10.25px (~7.7pt) — near the floor for readability. It is the result of a measured sweep, not a guess. Do not shrink it further to win back a page; see below.
- `h2`/`h3` carry `break-after: avoid` and `.experience-item` carries `break-inside: avoid`, which prevent orphaned headings and split entries.
- `.experience-item.highlight` (on the lead entry) adds a tinted panel with `padding-left`, which narrows that entry's text and makes it slightly taller. It is a live class, not dead code — the HTML uses it.

**Page count is currently 2, not 1.** The resume has outgrown a single A4 page: six project entries no longer fit at a readable font size. Measured at a 26fr sidebar:

| Print font | Pages | In points |
|---|---|---|
| 10.25px (current) | 2 | 7.7pt |
| 10.0px | 2 | 7.5pt |
| 9.5px | 1 | 7.1pt |

Forcing one page therefore requires dropping to **9.5px ≈ 7.1pt** — smaller than the 10px this project used before the print work, and below the 9–10pt range that printed body text normally sits in. The current build deliberately keeps the readable size and accepts two pages.

**To get back to one page, cut content, not font size.** Roughly 125px of height (about nine lines of body text) must be removed. Candidates in ascending order of information value: the "Linux 文件整理工具" entry, condensing the 学校信息网络中心 entry to two bullets, and the per-entry 技术栈 lines (already duplicated by the skills sidebar).

### CSS Variables

Defined in `:root` at `style.css:1-7`:

- `--primary-color`: #2c3e50 (headings)
- `--accent-color`: #1a6ea4 (links, section rules, role/label text)
- `--text-color`: #333 (body text)
- `--light-gray`: #f8f9fa (skill tags background)
- `--border-color`: #e9ecef (borders)

`--accent-color` must stay at or below roughly `#1a6ea4` in lightness. The previous value `#3498db` had only a 3.15:1 contrast ratio against white, failing WCAG AA (4.5:1 required) for the small text it is used on. `#1a6ea4` measures 5.5:1. Do not lighten it for aesthetic reasons without rechecking contrast.

### Key Sections (index.html)

Line numbers drift as content is edited — treat these as a starting point, not a contract.

- **Header** (lines 20-25): Name, pinyin, title, subtitle
- **Contact** (lines 28-42): Email, GitHub, Bilibili links with Font Awesome icons
- **Education** (lines 43-51): University, degree, dates
- **Skills** (lines 52-99): Four categorized skill-tag groups
- **Certificates** (lines 100-108): Awards
- **Languages** (lines 109-114): CET-4 / CET-6
- **About** (lines 118-127): Summary paragraph, first block of the main column
- **Experience** (lines 128-207): Six project/work entries. The first carries `.experience-item.highlight` (tinted panel + accent left border) to pull the eye to the strongest embedded project — keep the class on whichever entry is the lead for the current target role.

### External Dependencies

- Font Awesome 6.4.0 from cdnjs (`index.html:16`). The only external request the page makes; inlining the icons as SVG would remove it and make PDF export network-independent.
- System font stack, `-apple-system` first, falling back through PingFang SC / Microsoft YaHei for Chinese.

## Content Guidelines

When editing the resume:

- Use semantic HTML elements (`<section>`, `<article>`, `<aside>`).
- Do not put styles in `index.html`; all styling belongs in `style.css`.
- Use `.skill-tag` spans for skills, `.experience-item` divs for work/projects, and `.skills-used` for the tech-stack line closing each entry.
- Order projects by relevance to the target direction first (strongest/most relevant project at top); dates shown must remain truthful. Sidebars (certificates, education) keep natural order. A strict newest-first sort is not the goal.
- After any content change, re-run the page-count check above. The single-page constraint is the most fragile property of this project.

## Multi-version Resumes

The repository also hosts company-specific tailored versions alongside the canonical generic resume.

- Root `index.html` is the **canonical generic resume** — never replace or overwrite it with a company-specific version.
- Company-specific versions live in top-level folders named after the company (e.g. `byd/index.html`), served at `https://useralex110.github.io/resume/<company>/`.
- Each version folder is **self-contained**: copy `index.html`, `style.css`, and `favicon.png` from root into the folder, then edit the copy. Do not reference root assets via `../` relative paths.
- Every version page MUST include `<meta name="robots" content="noindex">` in `<head>` so search engines do not index tailored versions. The root generic version does NOT get this tag.
- Never cross-link between version pages, and never link from the root page to any version folder — each version is shared only with its target company.
- Keep all facts and metrics identical across versions — tailor emphasis, ordering, and wording only. Never invent numbers.
- When `style.css` changes globally, manually sync the updated copy into every version folder. The print/layout fixes below must be re-measured per version — each version has its own content length, so the page count can differ.

### Creating a new version

1. Create a top-level folder named after the company (lowercase, no spaces).
2. Copy `index.html`, `style.css`, `favicon.png` from root into it.
3. Edit the copy for the target JD (summary, skill order, project bullet emphasis) and add the `noindex` meta tag.
4. Commit and push to `main` — GitHub Pages publishes the new path automatically within about a minute.
