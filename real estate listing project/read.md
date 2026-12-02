# DreamNest — Real Estate Listing Platform

## Project theme
Real Estate Listing Platform (Web Dev I Lab Assignment 5 / Capstone).

## Description
DreamNest is a responsive, static real-estate website created using **HTML5 and CSS3 only**. It presents a real-estate brand, a hero banner, a property search interface, property cards, an about section, agent profiles, an enquiry form and a footer.

> Academic demo: property listings, prices, agents and statistics are fictional. The search/filter controls are visual only; no JavaScript or backend is included.

## Files and folders
```text
dreamnest-real-estate-capstone/
├── index.html
├── style.css
├── README.md

```

## Features
- Semantic HTML5: `header`, `nav`, `main`, `section`, `article`, `aside`, `form`, `footer`
- CSS Flexbox for navigation, alignment and footer
- CSS Grid for property cards, agent cards and form layouts
- Responsive media queries for tablet and mobile
- CSS variables, hover transitions and a keyframe hero animation
- Accessible skip link, descriptive image alt text and labelled form fields
- Property search form and enquiry form

## Breakpoints
- Desktop: default layout (above 900px)
- Tablet: `max-width: 900px`
- Mobile: `max-width: 600px`

## How to run locally
1. Download and extract the ZIP.
2. Open the extracted `dreamnest-real-estate-capstone` folder.
3. Double-click `index.html`, or open the folder in VS Code.
4. For VS Code, install/use the Live Server extension and click **Go Live**.

## Publish with GitHub Pages
1. Sign in to GitHub and create a **public** repository named `capstone-yourname-lab5` (replace `yourname`).
2. Upload `index.html`, `style.css`, `README.md`, and the `images` folder. Keep `index.html` in the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for the Pages deployment to finish. Refresh the Pages settings page and open the website URL shown there.
7. Test the live URL on both a phone and a computer.

## Image notes
Property and hero photos are loaded from Unsplash image URLs in `index.html` and `style.css`, so an internet connection is needed for those photos. The `images/` folder is included for any locally downloaded/approved replacement images. If replacing a photo, update the relevant image URL or CSS background URL and keep meaningful `alt` text.

## Important limitations
- This is a front-end UI project, not a real property marketplace.
- Search dropdowns do not filter listings because the assignment permits visual-only filters and requires HTML/CSS only.
- The enquiry form uses a `mailto:` action and opens the visitor's email app; it does not save data to a server.
- Replace sample content and verify image usage/licensing before any commercial use.
