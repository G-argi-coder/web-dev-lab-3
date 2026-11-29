# Web Dev I Lab Assignment 3: Responsive Personal Portfolio Website

## Author
**Gargi**  
B.Tech CSE (AIML), KR Mangalam University  

## Description
A one-page responsive personal portfolio website built using semantic HTML5 and advanced CSS3. The website showcases my profile, technical skills, projects, and a contact form while applying **Flexbox**, **CSS Grid**, **relative units** (`rem`, `%`, `vh`), **CSS keyframe animations**, and **mobile-first media queries**.

## Features Implemented
- **Structured Layout:** Organized into semantic sections including Header, Hero, About, Skills, Projects, Contact, and Footer.
- **Flexbox Alignment:** Used in the navigation header and hero section for clean spacing and alignment.
- **CSS Grid:** Used in the **My Skills** and **My Projects** sections to arrange cards neatly across rows and columns.
- **Relative CSS Units:** Uses `rem`, `%`, and `vh` for scalable typography, spacing, and dimensions.
- **Animations & Hover Effects:** Includes a smooth color-shifting keyframe animation on the "Full Stack Developer" heading, fade-in load animations, and hover elevation transitions on navigation links, cards, and buttons.

## Steps to View Responsive Behavior
1. Open `index.html` in a modern web browser (Google Chrome, Microsoft Edge, or Firefox).
2. Right-click anywhere on the page and click **Inspect** (or press `F12` / `Ctrl + Shift + I`).
3. Click the **Toggle Device Toolbar** icon (`Ctrl + Shift + M`) to open responsive viewport testing.
4. Test the layout across the following breakpoints:
   - **Mobile (`< 768px`, tested at `375px`):** Navigation links stack below the logo, the profile picture stacks above the hero introduction text, and skill cards stack into a single vertical column.
   - **Tablet (`768px – 1023px`, tested at `768px`):** Header switches to a single horizontal row, hero text and profile image align side-by-side, and skill cards arrange into a 3-column grid.
   - **Desktop (`>= 1024px`, tested at `1440px`):** Displays full-width spacing, larger hero headings (`3.8rem`), and a larger circular profile photo (`18rem`).
