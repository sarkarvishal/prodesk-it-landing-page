# Prompts.md — AI Interaction Log

### Sprint 01 | Prodesk IT Landing Page

This file logs all AI prompts used during the development of this project,
as required by the Sprint 01 AI Policy.

> \*\*AI Tool Used:\*\* Claude (by Anthropic) — claude.ai
> \*\*Policy:\*\* AI was used to assist with CSS logic and structure.
> All output was reviewed and understood before use. No blind copy-pasting.

\---

## 📋 Prompt Log

\---

### Prompt 1

**Date:** June 2026
**What I asked:**



> "Sprint Objective: Act like a professional Software Engineer with proper codding knowledge and Build and deploy a professional Landing Page module for our digital marketing wing, Prodesk IT let me bit explain about ProDesk, ProDesk is an one of the leading It company founded in 2012 . \[Full sprint brief with Phase 1, 2, and 3 requirements]"

**What AI helped with:**

* Generated the full HTML structure for the landing page
* Set up CSS Flexbox for the navbar (logo left, links right)
* Set up CSS Grid for the 3-column services cards
* Added sticky navbar using `position: sticky`
* Added footer with social icons in a flex row

**What I learned / understood:**

* `display: flex` with `justify-content: space-between` puts items on opposite sides
* `display: grid` with `grid-template-columns: repeat(3, 1fr)` creates 3 equal columns
* `position: sticky; top: 0` makes the navbar stay at the top while scrolling

\---

### Prompt 2

**Date:** June 2026
**What I asked:**

> "Could you make the visuals more catchy and highlight the each sections kindly chose  darker and lighter colours combination "



**What AI helped with:**

* Simplified the code to be more readable for beginners
* Added detailed comments explaining every CSS property and section
* Replaced complex SVG icon libraries with simple emojis
* Simplified the JavaScript to just 10 lines
* Made the design friendlier with softer colors and rounder shapes

**What I learned / understood:**

* CSS comments `/\* like this \*/` help you and others understand your code
* `clamp(min, preferred, max)` is a great way to make font sizes responsive
* `classList.toggle('dark')` is all you need for a basic dark mode

\---

### Prompt 3

**Date:** June 2026
**What I asked:**

> "Help me with GitHub, Netlify deployment, and recording a demo video — these are all new to me"

**What AI helped with:**

* Step-by-step guide to creating a GitHub repository
* Step-by-step guide to deploying on Netlify
* Recommended Loom for free screen recording
* Explained what README.md and Prompts.md files are for

**What I learned / understood:**

* GitHub is like Google Drive for code — it stores and shares your project
* Netlify connects to GitHub and puts your site live on the internet for free
* A README.md is the front page description of your project on GitHub

\---

### Prompt 4

**Date:** June 2026
**What I asked:**

> "Write the README.md and Prompts.md files for me"

**What AI helped with:**

* Wrote a professional README.md with sections for live URL, screenshot, features, tech stack, and file structure
* Wrote this Prompts.md file logging all AI interactions

**What I learned / understood:**

* README.md uses Markdown syntax (# for headings, \*\* for bold, - for bullet points)
* Logging your AI usage honestly shows you understand the tool rather than just copying it

\---

## 📌 Key CSS Concepts I Used (with AI assistance)

|Concept|Where I used it|What it does|
|-|-|-|
|`display: flex`|Navbar, footer, hero, stats|Puts items in a row|
|`justify-content: space-between`|Navbar|Pushes logo left, links right|
|`align-items: center`|Navbar, cards|Vertically centers items|
|`display: grid`|Services section|Creates the 3-column card layout|
|`grid-template-columns: repeat(3, 1fr)`|Services section|3 equal columns|
|`position: sticky; top: 0`|Navbar|Sticks to top on scroll|
|`backdrop-filter: blur()`|Navbar|Frosted glass effect|
|`transition`|Buttons, cards|Smooth hover animations|
|`@media (max-width: 768px)`|Whole page|Mobile responsive styles|
|`classList.toggle()`|Dark mode, hamburger|Adds/removes CSS classes with JS|

\---

## ✅ AI Policy Compliance Statement

I confirm that:

* I reviewed and understood all AI-generated code before including it
* I did not blindly copy-paste without reading
* I can explain every section of my HTML, CSS, and JavaScript
* This log accurately represents my AI usage during this sprint

