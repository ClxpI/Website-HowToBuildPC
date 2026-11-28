# Website-HowToBuildPC

**A 12-step website that walks a first-time builder through choosing parts, assembling a PC and setting it up, illustrated with photos of real builds.**

`HTML` `CSS`

Project by Ismail Aslam.

<p align="center">
  <img src="docs/hero.jpg" alt="Home page of the site with the Steps menu open, showing Step1 to Step11, above a row of photos of finished PC builds" width="100%">
</p>

## What it does

The site is a linear guide. The home page explains who it is for and points to Step 1. Each step is one short page with plain instructions and a link to the next step.

| Step | Page | Topic |
|---|---|---|
| 1 | `step1.html` | Choose your components, with a link to PCPartPicker for compatible parts |
| 2 | `step2.html` | Prepare a workspace and tools (screwdriver, cable ties, thermal paste, anti-static strap) |
| 3 | `step3.html` | Install the CPU |
| 4 | `step4.html` | Install the RAM, including dual channel |
| 5 | `step5.html` | Install the motherboard: I/O shield, standoffs, CPU cooler |
| 6 | `step6.html` | Install storage: NVMe M.2, SSD or HDD |
| 7 | `step7.html` | Install the power supply and connect the 24-pin, 8-pin EPS and SATA cables |
| 8 | `step8.html` | Install the graphics card, or skip to step 9 when using integrated graphics |
| 9 | `step9.html` | Test the PC; if it fails, check the cables or use the contact form |
| 10 | `step10.html` | Get an operating system onto a USB drive (Windows or Linux) |
| 11 | `step11.html` | Download drivers and run Windows Update |
| 12 | `step12.html` | Optimise the PC, with a warning to create a restore point first |

There is also `about.html`, `contact.html` (a help form that posts to `sent.html`) and `sent.html` (the confirmation page).

## Demo

A silent click-through of the real pages: home, the Steps menu, then steps 1, 3, 4, 8 and 12.

<p align="center">
  <img src="docs/walkthrough.gif" alt="Click-through of the site: home page, Steps menu, then steps 1, 3, 4, 8 and 12" width="480">
</p>

All screenshots below were taken at 1280 px wide in headless Chrome from the files in this repository.

| Home | Step 1: choose components |
|:-:|:-:|
| <img src="docs/home.jpg" alt="Home page" width="420"> | <img src="docs/step1-components.jpg" alt="Step 1 page with component photos" width="420"> |
| **Step 3: install the CPU** | **Step 4: install the RAM** |
| <img src="docs/step3-cpu.jpg" alt="Step 3 page with two motherboard photos" width="420"> | <img src="docs/step4-ram.jpg" alt="Step 4 page with a photo of two RAM modules" width="420"> |

<details>
<summary>More pages: step 8, step 12, about and contact</summary>

| Step 8: graphics card | Step 12: optimise |
|:-:|:-:|
| <img src="docs/step8-gpu.jpg" alt="Step 8 page with a graphics card photo" width="420"> | <img src="docs/step12-optimize.jpg" alt="Step 12 page, the last step" width="420"> |
| **About** | **Contact** |
| <img src="docs/about.jpg" alt="About page" width="420"> | <img src="docs/contact.jpg" alt="Contact form with name, email and message fields" width="420"> |

</details>

## How it works

<p align="center">
  <img src="docs/site-structure.svg" alt="Site map: the home page and twelve step pages in sequence, each linking to the next; about, contact and sent pages; one menu shared by all pages" width="100%">
</p>

- **Plain static files.** 16 HTML pages, one stylesheet (`style.css`, 118 lines) and no JavaScript. Open `index.html` in a browser and it works.
- **One menu on every page.** The same menu block is repeated in each file: Home, Steps, About and Contact. Steps opens a list of all twelve pages when you hover over it.
- **The dropdown is CSS only.** The submenu is nested inside the Steps item. It sits at `opacity: 0` and `visibility: hidden`, and a `:hover` rule fades it in while the items slide down. The menu is a centred 900 px bar with 180 px items.
- **A fixed reading order.** Every step page has the same shape: a centred title, `Step N:`, short paragraphs, a link to the next step. A reader never has to choose where to go next.
- **Photos support the text.** Steps 1 to 4, 6 and 8 and the home page show photos of real parts and builds in a `.pictures` strip. On the home page each photo scales up and tilts on hover, with a different angle for each image (`#img1` to `#img5` in the stylesheet).
- **Branches where the reader differs.** Step 8 lets people without a graphics card skip ahead. Step 9 sends people whose PC does not start to the contact form. Step 12 warns that some optimisation tips cannot be undone.
- **Outside tools instead of copies.** Part compatibility is left to PCPartPicker (step 1) and the Linux download page (step 10) rather than reproduced on the site.

## Results

This is a content site, so there are no benchmark figures. What the files and a run in headless Chrome show:

| | |
|---|---|
| Pages | 16 (home, 12 steps, about, contact, sent) |
| Photos | 13, all in `Resources/`, each shown on at least one page |
| JavaScript | none |
| Menu | works with hover on desktop width |
| Contact form | submits and lands on `sent.html`; the form sends nothing anywhere |
| Missing pieces found | see Known limits below |

## Problems solved along the way

- **A long list of pages in a small menu.** Twelve steps would not fit in the top bar, so they live in a hover dropdown under one Steps item, and each page also links forward on its own.
- **Readers with different hardware.** A graphics card is optional, so step 8 has an explicit way around it. The test step has a way out when something is wrong.
- **Photos of different shapes.** The stylesheet gives every image a fixed size so each photo strip lines up. The cost is that some photos are stretched.

## Known limits

These are in the code as written, left unchanged:

- **Not responsive.** The page has a viewport tag, but the menu is a fixed 900 px bar. In a 390 px wide phone viewport the layout width came out at 930 px, so the page is shown zoomed out and the menu does not fit.
- **A dead link.** Steps 1 to 5 have a "Show us your PC!" menu item that points to `show.html`, which does not exist.
- **Small leftovers.** The Steps menu item has an empty link, the header refers to a background image `1.jpg` that is not there, the contact form heading still says "Contest Entry Information", and the form's `<fieldset>` tag is misspelled. There are several typos in the step text.
- **The form needs no server and sends nothing.** `contact.html` posts to `sent.html`. On a static host such as GitHub Pages a POST to a page may be refused, so open the files locally.

## Repository layout

- `index.html` is the home page.
- `step1.html` to `step12.html` are the guide.
- `about.html`, `contact.html`, `sent.html` are the other pages.
- `style.css` is the only stylesheet.
- `Resources/` holds the photos used by the pages.
- `docs/` holds the screenshots, walkthrough and diagram shown above.

## Running it

No build and no install. Download or clone the repository and open `index.html` in any browser.
