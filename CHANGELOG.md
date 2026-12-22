# Changelog

## 3.3.3

- Prevent currency dollar amounts in prose (such as `"paid $45 and $12"`) from triggering on-demand KaTeX downloads or being parsed as inline LaTeX math, while preserving `$$...$$`, `\[...\]`, `\(...\)`, and Pandoc-style `$...$` math rendering.
- Gate `data-toc-js`, `data-prism-*`, and `data-katex` under `{{#is "post, page"}}` in `default.hbs` so Ghost Pages assigned `custom-post-with-TOC` or `custom-full-width` templates load `toc.js`, syntax highlighting, and math on demand.
- Account for post-midnight high-latitude summer sunsets in `getSunWindow()` (`default.hbs`) so minutes between `00:00` and a past-midnight sunset stay in light mode and schedule the exact sunset transition.
- Surface Ghost Admin API HTTP error response bodies during theme activation (`PUT`) in `.github/workflows/deploy-theme.yml`.

## 3.3.2

- Rebalance showcase vertical proportions and title hierarchy: increase lead carousel title scale (`clamp(1.34rem, 1.75vw, 1.56rem)`), optically center 1-line and 2-line lead headlines between the image and bottom metadata bar while keeping metadata aligned with the carousel controls, convert the Featured side rail to equal-height `1fr` rows (`118x84px` thumbnails, `0.98rem` titles, flush midpoint divider), and preserve compact visible tag pills on coarse pointers via `background-clip: padding-box`.

## 3.3.1

- Replace the cramped `Auto` theme icon with a clean diagonally split half-light / half-dark circle (`partials/icons/sun-moon.hbs`).

## 3.3.0

- Upgrade `Auto` color mode to adapt offline to each reader's local sunrise and sunset (using NOAA solar declination and equation-of-time calculations from IANA timezone coordinates, UTC-offset regional estimation for unlisted zones, polar day/night handling, live sunrise/sunset boundary timers, and a `7:00 AM` to `4:00 PM` fallback with zero location prompts or third-party API requests).
- Replace the theme picker's clock icon with a split half-sun / half-moon icon (`partials/icons/sun-moon.hbs`).
- Fix broken `"No posts →"` count in the post-footer related-posts card (`partials/post/post_aside.hbs`), trim related-posts and featured-archive `{{#get}}` payloads (`fields="id,title,url"`), and guard empty intro markup on `custom-featured-posts-archive.hbs`.
- Remove the `85.8 KB` generic upstream stock wallpaper (`assets/images/dark-cover.jpg`, reducing `assets/images/` by 99%) and restyle `.aside-tag-list` with Warm Paper / Warm Coal card tokens and WCAG AA dark-mode hover contrast.
- Load `toc.js` dynamically on demand only when a post has `h2` or `h3` headings, removing `partials/post/post_toc.hbs`.
- Remove the dead self-referencing `#post-count` anchor on `tag.hbs`, suppress single-page `1 / 1` pagination noise (`partials/pagination.hbs`), expand coarse-pointer pagination buttons to `44x44px`, reveal Previous/Next post labels and Prism code toolbars on keyboard/touch devices, and add a universal high-contrast `:focus-visible` base rule.

## 3.2.0

- Set default color mode based on the viewer's local time (`7:00 AM` to `4:00 PM` light mode, dark mode outside those hours) and automatically transition open tabs at the `7:00 AM` / `4:00 PM` boundaries.
- Replace the system-theme option and monitor icon with a time-based `Auto` mode using the Lucide clock icon (`partials/icons/clock.hbs`), cycling `Auto` / `Light` / `Dark`.

## 3.1.12

- Fix `:root` stylesheet cascade order in `default.hbs` so Ghost Admin's live `--site-accent` and `--site-accent-contrast` settings override `custom.css` defaults.
- Raise dark-mode WCAG AA contrast across `--accent-readable`, `--link-color-hover`, `--text-muted` (`#94979f`), `.post-list-card-tag`, `.header-control:hover`, and Sodo Search (`search.css`).
- Fix invalid `<hr>`, `<h2>`, and `<h4>` children inside `ul.post-archive` by grouping archive entries into valid per-month lists with an `H1 -> H2 -> H3` heading hierarchy and screen-reader featured badges.
- Expand coarse-pointer touch targets (`@media (hover: none), (pointer: coarse)`) to `44x44px` for `.carousel-nav-button`, `.carousel-pip`, and `.post-list-card-tag`, fix undefined `--bg-page` on `.carousel-nav-button`, and add `ArrowLeft`/`ArrowRight` plus directional carousel animations.
- Add a visible `"Menu"` label to the mobile navbar burger, add outside-click menu dismissal, remove content-masking/invalid ARIA attributes on tag cards and footer license markup, and remove duplicate Tab stops on story cards.
- Add universal base `cursor: pointer` / disabled `cursor: not-allowed` rules in `base.css` and universal `prefers-reduced-motion: reduce` coverage in `custom.css`.
- Merge `fonts.css` into `base.css`, preload `atkinson-400.woff2`, add intrinsic `width`/`height` across template images, optimize tag directory mosaic queries (`fields="id,feature_image"`, `size="small"` responsive `srcset`), load KaTeX on demand only when math delimiters are present, and vendor official Creative Commons SVGs in `assets/icons/`.
- Add empty-collection and single-slide guards on showcase and archive templates, replace legacy `transition: all` rules and off-system `.is-danger.is-rounded` error buttons, fix 404 copy across all 10 locales, prune dead legacy CSS rules, and exclude repo docs from the Ghost Admin API `v6.0` deploy archive.

## 3.0.3

- Set static `<meta name="theme-color">` to `{{@site.accent_color}}` so social link embeds (Discord, Slack, iMessage) display the brand green accent stripe while browsers still switch dynamically to Warm Paper / Warm Coal on load.

## 3.0.2

- Polish the Table of Contents (`#toc` / `#toc-img`) with compact `0.85rem` sizing, `240px` max-width, vertical row padding, scroll containment, and direct-child active highlighting.

## 3.0.1

- Restore `.buttons .button` horizontal gap and `.title` / `.box` bottom margins in `assets/css/base.css`.
- Remove nested `<main>` landmarks across 7 templates and add an accessible `<h1>` to `home.hbs` and `index.hbs`.

## 3.0.0

- Remove the external Bulma `0.9.4` CDN dependency (`~200 KB` from `cdnjs.cloudflare.com`) and replace it with a self-hosted, token-native `assets/css/base.css` (~10 KB) covering only the layout, grid, navbar, content, and utility primitives used by the theme.
- Achieve zero render-blocking third-party network requests for core site rendering.

## 2.9.0

- Self-host Latin-subsetted WOFF2 files for Atkinson Hyperlegible Next, IBM Plex Sans, and Intel One Mono, removing all Google Fonts network requests.
- Add a keyboard-accessible skip-to-content link and `<main id="main-content">` landmark in `default.hbs`.

## 2.8.0

- Upgrade the header theme toggle to a 3-state `System` / `Light` / `Dark` cycle (using Lucide monitor, sun, and moon icons) so readers can return to OS-synced polarity.
- Add an RSS feed link and Lucide RSS icon to the footer socials.
- Add a `@media print` stylesheet for clean PDF/print output.

## 2.7.2

- Remove footer Imgur badges and their unused CSS rules.
- Load Prism (`prism.css` + `prism.js`) and `fslightbox.js` on demand only when code blocks or lightbox images are present.
- Preload `Charis-Regular.woff2` on posts/pages, refine inline `code` padding, and add explicit dimensions + `decoding="async"` to footer CC icons and author avatars.

## 2.7.1

- Sync Sodo Search iframe styles (`search.css`) and pill hover tokens to Warm Paper and Warm Coal.
- Subset bundled Charis `.woff2` fonts to Latin ranges, reducing total font payload by 87% (1.30 MB to 172 KB).
- Defer post scripts, make KaTeX CSS non-render-blocking, and harden the GitHub Actions Ghost deploy workflow for Cloudflare Access Service Tokens.

## 2.7.0

- Adopt evidence-based **Warm Paper** (light) and **Warm Coal** (dark) color tokens with WCAG AA contrast verification across all surfaces, text roles, and dual-polarity Prism syntax highlighting.
- Switch technical/code typography to **Intel One Mono** with upright comments.

## 2.6.2

- Increase the lead carousel title from 24px to a responsive 22–28px and strengthen the restrained text shadow behind carousel and featured-card titles.

## 2.6.1

- Render article quotations with the bundled Charis Italic face.

## 2.6.0

- Use self-hosted Charis 7 for article prose, captions, and quotations while retaining Atkinson Hyperlegible Next for supporting text.
- Bundle the four official Charis webfont faces and their SIL Open Font License, and load them only on posts and pages.
- Remove Special Elite so quotations share the article type family and the site makes one fewer external font request.
- Add theme-level highlight-to-translate support for manually translated Tagalog passages.
- Show one viewport-contained translation tooltip for desktop selection, touch taps, or keyboard activation.
- Keep translations as plain text, preserve native selection and copying, and close on outside interaction, selection clearing, Escape, resize, or substantial scrolling.
- Match the existing editorial type, surfaces, accent, border radius, dark mode, and reduced-motion behavior.
- Document whole-paragraph, inline-phrase, apostrophe, and quotation-mark authoring in Ghost HTML cards.

## 2.5.0

- Replace the looping featured carousel with manual edge controls and no more than five low-opacity position pips.
- Add keyboard dismissal, focus restoration, reduced-motion behavior, stronger text contrast, and resilient narrow-screen controls.
- Refine the editorial visual system with flatter cards, quieter image-free states, purposeful shadows, and documented design direction.
- Use recent post-image mosaics in the tag directory and simplify its image-free fallback.
- Clean up theme comments and remove obsolete decorative treatments without changing Ghost functionality.

## 2.4.5

- Add more space between tag-page titles and their post-count badges.
- Darken shared tag pills slightly across articles, post cards, and showcase cards.
- Add the fading accent rule beneath list-card titles and move excerpts down without changing card dimensions.

## 2.4.4

- Explicitly identify image-card and gallery lightbox sources as images so R2-hosted media opens reliably through FsLightbox.
- Preserve tag-directory, tag-pill, and card-hover refinements shipped since 2.4.3.

## 2.4.3

- Use the Ghost Design & branding accent color across featured badges, links, heading rules, focus states, card highlights, pills, table feedback, controls, and native search.
- Derive light and dark hover surfaces, readable link shades, rings, and subtle backgrounds from the selected accent color.
- Use Ghost's contrast helper for readable featured-badge text on arbitrary accent colors.
- Preserve neutral page, card, media, code, and dark-mode surfaces where color is structural rather than an accent.
- Standardize category tags across the featured showcase, carousel, post cards, and articles: lowercase labels, a brand-accent background, white text, and a coal hover state in both themes.
- Redesign the tag archive as a responsive topic directory with image and accent-derived placeholder cards.
- Enlarge the article tag icon and link it to the complete tag archive.

## 2.4.2

- Add a left-aligned green H2 underline that fades to transparent halfway across the article heading.

- Remove the legacy ToC hover padding reset so row text and indentation stay stationary.

- Tighten card hover highlights to a 2px accent ring at 25% opacity while preserving the soft base shadow.
- Keep featured badges on a green background with white text and filled stars, no glow, and no card-hover color change.
- Highlight the full width of hovered or keyboard-focused ToC rows in green, preserving nested text indentation.
- Use 150ms card feedback and explicit keyboard focus outlines.

## 2.4.1

- Match both table-of-contents panels to the soft image shadow and rounded corners, without the old left border.

- Add a soft, stationary shadow and rounded corners to content images and gallery photos, with dark-mode framing.

- Use a filled star for featured markers throughout the theme.

- Replace hover lift/scale effects with a subtle accent highlight matching search and theme controls.
- Apply the stationary highlight to cards, category pills, and legacy hover utilities in light and dark themes.
- Use a wider 6px highlight for article and featured showcase cards; keep footer social links stationary with color-only hover feedback.
- Preserve carousel slide animation and keyboard focus outlines.

## 2.4.0

- Replaced deprecated social URL helpers with Ghost’s `social_url` helper.
- Enabled Ghost card assets explicitly and added Ghost font settings with theme font fallbacks.
- Added support for the page title and feature-image visibility setting.

- Refactored theme-owned presentation styles around shared component tokens instead of accumulated one-off overrides.
- Unified search and light/dark buttons under one circular `header-control` component and removed the old wrapper-specific hover selectors.
- Standardized category/tag pills with explicit surface, overlay, and icon variants; aligned compact featured markers to the same sizing system.
- Centralized the 300px desktop card/showcase height, 38% feature-image split, showcase stack gap, card shadows, and card radii.
- Replaced the top-right showcase height calculation with a two-row grid and removed duplicate list-card width rules.
- Replaced legacy `can-scale`/`has-shadow-lift` dependencies on theme-owned homepage cards with a shared `interactive-card` motion rule, keeping carousel transforms reserved for slide animation.
- Kept card, hero, and showcase feature images explicitly center-cropped.
- Removed stale helper classes and corrected the outdated carousel-direction comment to match the current right-to-left animation.
- Fixed an old undefined CSS variable reference in the base stylesheet.
- Synchronized native hash `scroll-margin-top` with the same computed navbar/line offset used by TOC click navigation.
- Preserved all established 2.3.x behavior: neutral dark mode, 5-second carousel timing, Ghost search treatment, caption `\n` handling, and responsive TOC highlighting.

## 2.3.11

- Replaced the TOC IntersectionObserver highlight logic with a requestAnimationFrame scroll spy keyed to the actual heading position beneath the fixed navbar.
- TOC clicks now highlight the destination immediately and keep it selected during smooth scrolling, eliminating the visible lag where the previous section could remain bold.
- Added a short click-target lock with scroll-end/timer release so rapid back-and-forth TOC navigation stays synchronized while normal manual scrolling updates continuously.

## 2.3.10

- Adjusted table-of-contents navigation so clicking a section scrolls to the heading with the fixed navbar plus roughly one line of breathing room above it.
- Added a matching CSS scroll margin so direct hash navigation also keeps section headings visible instead of hiding them beneath the fixed header.

## 2.3.9

- Reduced desktop homepage/index article cards to a consistent 300px height so short Ghost excerpts no longer leave a large empty area beneath the text.
- Made the feature-image column fill the compact card height while retaining centered `object-fit: cover` cropping.
- Kept mobile cards content-driven so smaller screens are not forced into a fixed-height layout.

## 2.3.8

- Standardized category/tag pill height, horizontal padding, corner radius, font size, and weight across post cards, article tags, and homepage showcase cards.
- Kept pill widths content-driven so longer category names remain readable while all pills share the same visual height and spacing.
- Explicitly centered feature-image crops with `object-position: 50% 50%` for post cards, article heroes, and showcase images.

## 2.3.7

- Added an explicit `\n` caption-break marker for Ghost image and gallery captions.
- On the published frontend, literal `\n` sequences inside captions are converted to real `<br>` elements while preserving inline emphasis, links, and other caption markup.
- Kept the existing caption whitespace rule as a fallback for any native newline characters Ghost may preserve.

## 2.3.6

- Preserve intentional line breaks in Ghost image and gallery captions on the frontend.
- Use `white-space: pre-line` so caption newlines survive while ordinary whitespace still wraps naturally.

## 2.3.5

- Reworked dark mode around neutral blacks and charcoals so film stills, photography, screenshots, and typewriter images sit against color-neutral surfaces.
- Removed the green cast from dark page, card, elevated, subtle, input, inline-code, table, border, and native search surfaces.
- Neutralized dark-mode text grays, card shadows, featured-label overlays, carousel tag overlays, and search hover colors.
- Kept Fizzy MDR green for intentional accents such as links, active states, focus treatment, and highlighted controls.
- Updated the browser theme color to match the new neutral dark page background.

## 2.3.4

- Standardized reusable interface SVG partials around Lucide and moved the header sun/moon icons out of inline template markup.
- Moved footer social marks into reusable brand-icon partials.
- Standardized GitHub, Facebook, Twitch, Ko-fi, and X on Simple Icons, with LinkedIn sourced from Bootstrap Icons.
- Replaced the old Twitter-style partial with the X brand mark while preserving Ghost's existing `twitter` profile field support.
- Added shared `brand-icon` styling and documented vendored icon sources/licenses.
- Kept all icon SVGs local to the theme: no icon framework, CDN, or runtime JavaScript dependency was added.

## 2.3.3

- Reversed the homepage carousel transition direction.
- The current post now exits to the left while the next post enters from the right, producing a right-to-left slide.
- Preserved the existing 5-second autoplay and stable Web Animations API implementation.

## 2.3.2

- Restored the known-good 5-second left-to-right homepage carousel animation after the 2.3 cleanup pass suppressed it on systems reporting reduced motion.
- Kept the Web Animations API slide transition used by the stable 2.2.13 implementation.

## 2.3.1

- Removed the square navbar hover surface behind the desktop search and light/dark controls.
- Preserved the existing circular hover, border, and focus treatment on both controls.

## 2.3.0

### Changed
- Standardized theme CSS around shared color, typography, radius, and header-control tokens.
- Removed unused legacy Fizzy utilities/styles, obsolete browser prefixes, and unused icon partials.
- Consolidated repeated post-list and article-body markup into reusable partials.
- Standardized header, footer, showcase, archive, author, tag, post, and pagination templates.
- Replaced static inline presentation rules with reusable theme classes where practical.
- Refactored the main theme JavaScript and generated TOC code for clearer state/lifecycle handling.
- Simplified the native Ghost search iframe stylesheet using light/dark design variables.
- Reduced search MutationObserver scope after the Sodo Search root is available.
- Added an actual reduced-motion fallback to the carousel transition.
- Corrected a Portuguese locale key mismatch and minor legacy CSS issues.
- Preserved the stable 5-second left-to-right carousel and frosted theme-aware Ghost search behavior from 2.2.x.

### Fixed
- Corrected a legacy `width` typo and consolidated duplicate bookmark/tag-hover declarations.
- Improved icon-only author-profile link labels and pagination semantics.

> 2.3.0 is a cleanup/refactor release with no intentional visual redesign.

## 2.2.14

- Restyled native Ghost search as a frosted modal that keeps the publication visible underneath.
- Added a 10px backdrop blur with theme-aware light and dark dimming.
- Added light/dark search panel, input, result, border, hover, and highlight colors that follow Fizzy MDR's palette.
- Added live theme synchronization for Ghost's Sodo Search iframe.

## 2.2.13

- Reverted the experimental page-turn/page-peel carousel transitions to the proven transform-based slide animation.
- Carousel posts now advance left-to-right: the current post exits to the right while the next post enters from the left.
- Retained the 5-second autoplay, focus/visibility pause behavior, and reduced-motion fallback.

## 2.2.12

- Replaced the unreliable clip-path page-peel with a transform-only right-to-left page-turn effect.
- The outgoing carousel card now folds toward its left edge using scale/skew, shadow, brightness, and opacity while the next post is revealed underneath.
- Avoided animated `clip-path` and `preserve-3d` so the transition remains reliable in Firefox as well as Chromium.

## 2.2.11

- Replaced the unreliable 3D carousel flip with a Firefox-safe right-to-left page-peel animation.
- Added an angled clipping edge and moving fold shadow so the next carousel post is revealed like a turning page.
- Preserved the 5-second autoplay and reduced-motion behavior.

## 2.2.10

- Replaced the diagonal carousel transition with a 3D right-to-left page-turn animation.
- The current featured post now pivots from its left edge to reveal the next post underneath, with a moving fold shadow for depth.
- Added a reduced-motion fallback that switches posts without the 3D animation.

## 2.2.9

- Changed carousel advance motion to a diagonal right-to-left transition, with the incoming post sliding in from the upper-right while the outgoing post subtly recedes underneath.
- Added fluid homepage excerpt sizing that remains 16px at typical desktop widths and scales gradually up to 18px on large displays such as 2560×1440.

## 2.2.8

- Rebuilt the carousel slide transition with the Web Animations API so theme CSS and hover transforms cannot suppress the motion.
- Carousel advances now visibly swipe from left to right over 600ms while retaining the 5-second autoplay interval.
- Replaced interval-based autoplay with a self-rescheduling timeout to avoid transition overlap and stale timers.

## 2.2.7

- Fixed the homepage carousel swipe animation by keeping all transitioning slides in the same absolute-positioned layer.
- Removed the carousel hover translation that could interfere with the horizontal slide transform.
- Preserved the left-to-right 520ms transition, 5-second autoplay, and reduced-motion fallback.

## 2.2.6

- Added a smooth horizontal left-to-right swipe animation when the homepage carousel advances.
- Kept the 5-second autoplay timing and existing carousel accessibility behavior.
- Disabled the swipe animation for visitors who prefer reduced motion.

## 2.2.5

- Fixed the native homepage carousel so `#carousel` posts advance reliably again.
- Restored automatic rotation at a 5-second interval.
- Removed pointer-hover pausing, which could make the carousel appear stuck while being viewed.
- Kept rotation paused while keyboard focus is inside the carousel and while the page is hidden.

## 2.2.4

- Fixed homepage showcase cards so clicking anywhere on the featured image opens the post.
- Kept title and category-pill links independently clickable while allowing non-interactive overlays and the featured badge to pass clicks through to the full-card link.

## 2.2.3

- Made native Ghost YouTube embeds responsive to the article body width.
- Preserved a 16:9 aspect ratio while scaling down cleanly on tablets and mobile.
- Added a 10px corner radius to match the theme's card styling.

## 2.2.2

- Removed the square hover/focus background from the header search and theme toggle wrappers.
- Kept the circular hover treatment on the search button and theme toggle themselves.

## 2.2.1

- Updated the header search control so it uses the same 40px circular button shell as the light/dark theme toggle.
- Increased the search icon sizing and centered it within the circle for better visual balance.

## 2.2.0

- Updated theme compatibility target to Ghost 6.
- Replaced custom Content API search with native Ghost search.
- Replaced Slick carousel, jQuery, jQuery UI, and Tocify with vanilla JavaScript.
- Added Ghost Admin custom settings for the homepage showcase, TOC, and code line numbers.
- Converted primary homepage/article feature images to responsive semantic `<img>` markup with `srcset`, lazy loading, and fetch priority where appropriate.
- Added `body_class` and `post_class` support and improved heading, date, list, button, and navigation semantics.
- Optimized the tag archive to use `count.posts` instead of one API request per tag.
- Replaced Ghost 6-incompatible `limit="all"` queries with explicit 100-item limits.
- Updated KaTeX from 0.10.2 to 0.18.1.
- Updated PrismJS from 1.16.0 to 1.30.0.
- Removed the externally hosted Alibaba icon font and replaced theme icons with inline SVG partials.
- Consolidated showcase CSS so light/dark mode uses identical geometry without bright border artifacts.
- Updated GitHub Actions to `actions/checkout@v7` and `TryGhost/action-deploy-theme@v2`, with GScan validation before deployment.

All notable changes to this customized theme fork are documented in this file.

This project is based on the original **Fizzy** theme by **Yuzhang Huang**.
Legacy upstream history is not reproduced in full here; this changelog tracks the maintained customized fork.

## [2.1.13] - 2026-09-10

### Fixed
- Removed the bright dark-mode showcase edge reintroduced by the transparent geometry-preserving border.
- Kept light/dark showcase geometry identical by using a 1px border painted with the dark page surface and clipping background images to the padding box.

## [2.1.12] - 2026-09-10

### Fixed
- Kept showcase card geometry identical between light and dark modes by replacing the removed dark-mode border with a fully transparent 1px border.
- Locked showcase category-pill dimensions, padding, font metrics, and alignment so switching color schemes no longer causes visible width or text-position shifts.

## [2.1.11] - 2026-09-10

### Changed
- Normalized homepage showcase category-pill geometry across light and dark modes.
- Standardized pill padding to `4px 6px`, `line-height: 1`, `border-radius: 4px`, and borderless box sizing so both color schemes use identical dimensions.

## [2.1.10] - 2026-09-08

### Fixed
- Fixed the desktop light/dark toggle disappearing when all Ghost navigation links are removed.
- Moved persistent header controls (search and desktop theme toggle) out of the Ghost `navigation` partial so they render independently of navigation configuration.

## [2.1.9] - 2026-09-08

### Fixed
- Kept the desktop light/dark toggle and search control visible when all Ghost navigation links are removed.
- The navigation partial now renders unconditionally because it owns persistent header controls in addition to user-configured links.

## [2.1.8] - 2026-09-08

### Fixed
- Fixed the mobile hamburger icon remaining in its light-mode color after switching to dark mode.
- Added a higher-specificity override for Bulma's `.navbar.is-white .navbar-burger` rule so all three burger bars follow the active theme.

## [2.1.7] - 2026-09-04

### Fixed
- Removed the remaining bright colored edge along dark-mode showcase cards by removing the translucent showcase border entirely in dark mode.
- Kept card separation through the existing dark shadow instead of a light border.

## [2.1.6] - 2026-09-04

### Fixed
- Removed the thin bright line artifact under showcase tag pills by eliminating inline baseline gap behavior on the pill wrappers and links.
- Kept showcase tag pills visually clean in dark mode with no underline, border, or shadow artifacts.

## [2.1.5] - 2026-09-04

### Fixed
- Removed the remaining faint outline on showcase tag pills in dark mode by dropping the pill border and relying on a clean overlay background only.

## [2.1.4] - 2026-09-04

### Fixed
- Removed the remaining square hover highlight around the desktop light/dark mode toggle by neutralizing the parent navbar-item hover state.

## [2.1.3] - 2026-09-04

### Fixed
- Softened the dark-mode showcase card borders so the carousel and top-featured cards no longer show a bright outline.
- Refined dark-mode showcase tag pills so they sit more naturally on top of images without a noticeable light edge.

## [2.1.2] - 2026-09-04

### Fixed
- Refined the theme-toggle hover state so the hover treatment stays circular and matches the icon/button shape in both light and dark modes.
- Added stricter sizing and overflow rules for the light/dark toggle so Bulma navbar-item hover behavior cannot produce a pill or rectangular hover surface.

## [2.1.1] - 2026-09-04

### Fixed
- Fixed article H1–H6 heading colors so headings correctly switch in dark mode.
- Fixed TOC panel backgrounds and borders remaining light after switching to dark mode.
- Fixed Ghost file/attachment cards and download links so their surfaces, text, metadata, borders, and hover states follow the active theme.

## [2.1.0] - 2026-09-04

### Added
- Added a top-right light/dark mode toggle with inline sun and moon icons.
- Added a mobile theme toggle beside the navigation burger.
- Added automatic first-visit detection via `prefers-color-scheme`.
- Added persistent visitor preference via `localStorage`.
- Added a pre-paint theme bootstrap in `default.hbs` to minimize light/dark flashing during navigation and reloads.
- Added dark-mode styling for navigation, cards, articles, tags, tables, search, inline code, bookmarks, archives, TOC, related posts, and the footer.

### Changed
- Updated package metadata and documentation for version 2.1.0.
- Extended the existing green editorial palette into a warm charcoal dark theme rather than using pure black.

## [2.0.0] - 2026-09-03

### Added
- Added a dedicated footer social-links section using large inline SVG icons.
- Added built-in links for GitHub, LinkedIn, Twitch, and Ko-fi.
- Added updated package metadata reflecting this theme as a maintained customized fork.
- Added consolidated project documentation for the current state of the theme.

### Changed
- Renamed the packaged theme metadata to **fizzy-mdr**.
- Reset the customized theme versioning to **2.0.0**.
- Updated the README, cleanup notes, and changelog for the maintained fork.
- Reworked typography:
  - Atkinson Hyperlegible Next for body copy
  - IBM Plex Sans for headings and UI
  - Atkinson Hyperlegible Mono for code
  - Special Elite limited to blockquotes
- Widened single-post content to **960px**.
- Refined homepage styling with:
  - warmer neutral page background
  - softer cards with subtler borders and shadows
  - quieter metadata
  - improved spacing and hover states
  - clamped excerpts
  - adjusted navbar styling
- Refined showcase behavior so the homepage uses three distinct stories more reliably.
- Moved footer content out of JavaScript injection and into the theme itself.
- Reduced footer social-section padding and removed the visible “Socials” heading.
- Standardized footer asset sizing and spacing.
- Changed article list-card proportions to emphasize written content over imagery.
- Preserved a cleaner single-author homepage by removing redundant author bylines from list cards and the primary showcase card.

### Removed
- Removed built-in comment rendering from standard, full-width, and TOC post templates.
- Removed the old Fizzy credit UI.
- Removed the old JavaScript-based custom-footer mechanism.
- Removed duplicate and unused font loading.
- Removed unused assets and dead theme code carried over from prior iterations.

### Fixed
- Fixed footer icon sizing and ensured the custom footer stylesheet loads correctly.
- Fixed showcase rendering so the secondary featured area does not collapse to a single item.
- Fixed code-font consistency between inline code and Prism code blocks.
- Fixed duplicate social-header behavior by moving social prominence to the footer.

## [Unreleased]

- Future changes for the maintained fork will be documented here.
