# DESIGN-CSS-LAB
Interactive bilingual (DE/EN) Print-to-Web &amp; CSS Design-Token Inspector with color harmony lab, WCAG contrast checker, and pre-launch HTML/CSS code validation.

Design & CSS Unit Inspector + Code-Checker (DE / EN)

An interactive, bilingual (German / English) single-file web application built for graphic designers, frontend beginners, and UI/UX developers—bridging traditional print measurements (pt, mm, cm) with modern CSS units (px, rem, %, dvh, var(--...)), color theory, and pre-launch HTML/CSS quality checks.

Live Demo

Open Design & CSS Unit Inspector Live App

Key Features

• 1. Print ↔ Web Unit Converter (pt, mm, cm ↔ px, rem, %, dvh):
	• Bidirectional typography conversion (pt, px, rem, %) with customizable root font size (16px default).
	• Print-to-screen dimensions (mm & cm ↔ px) with live toggle between Web (96 DPI) and Print (300 DPI).
	• Dynamic Viewport Height calculator (dvh → px) for desktop, laptop, and mobile viewports.
• 2. CSS Design-Token & Variable Inspector (var(--...)):
	• Parses :root custom properties and resolves var(--...) references directly into exact rem and px values.
• 3. Interactive Color, Harmony & Contrast Lab (#HEX / RGB / HSL / CMYK):
	• Interactive visual color wheel with saturation/brightness sliders and curated quick palettes.
	• Calculates Complementary (180°), Analogous (±30°), and Triadic (120° / 240°) color harmonies with tonal shades, human-readable color names (DE/EN), live CMYK approximation, and WCAG contrast checks on dark and light surfaces.
• 4. Design-System & Typography Rule Guard (3×3 System):
	• Scans CSS stylesheets to enforce a maximum of 3 font sizes and 3 font weights, paired with a visual typography reference (Montserrat, Inter, Roboto).
• 5. Local Design-Token Database & Beginner Glossary:
	• Persistent localStorage knowledge base to add, edit, delete, and export/import (JSON / TXT) custom tokens and CSS snippets, plus an interactive CSS Box-Model diagram (Margin, Border, Padding) and microtypography guide.
• 6. Pre-Launch HTML & CSS Code Checker + Starter Template:
	• Validates unclosed container tags (&lt;div&gt;), reserved browser globals (window.top), typography limits, and provides a clean HTML5/CSS3 starter template.
• Bilingual (DE | EN) & 100% Client-Side Privacy: Runs locally in the browser with zero external tracking or server uploads.

Tech Stack

• Vanilla HTML5, CSS3 (strict 3-size / 3-weight typography system, Poppins UI font), and JavaScript (ES6+)
• Hosted via GitHub Pages
