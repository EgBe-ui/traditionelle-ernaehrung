# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a recipe presentation project extracted from the German cookbook PDF "Frühlingsspezial 2023" (Traditional Nutrition). It contains 60 recipes with images displayed in an interactive HTML slideshow.

## Project Structure

- `rezepte-praesentation.html` - Single-file HTML presentation (no build step required, open directly in browser)
- `rezepte_images/` - PNG images extracted from PDF pages (numbered by recipe)
- `recipes_categorized.json` - Recipe data with categories, descriptions, and image paths
- `Frühlingsspezial_2023_EBOOK.pdf` - Source PDF (~25MB)

## Data Structure

Recipes are organized into 7 categories based on PDF page ranges:
- Brote & Brötchen (pages 55-74)
- Milchprodukte (pages 75-98)
- Alltagsfrühstück (pages 99-123)
- Sonntagsfrühstück (pages 124-140)
- Brotzeit (pages 141-165)
- Brotdosen To Go (pages 166-178)
- Frühjahrsputz & Entgiften (pages 179-220)

## Regenerating the Presentation

The HTML presentation was generated using PyMuPDF (fitz) to extract PDF pages as images. To regenerate:

```bash
pip3 install PyMuPDF
```

Then use Python to extract pages and build the HTML with embedded recipe JSON data.

## Design Notes

The presentation uses Apple-style dark design with:
- CSS variables for theming (--bg-primary, --accent, etc.)
- Keyboard navigation (arrow keys, Escape for TOC)
- Responsive layout (split view on desktop, stacked on mobile)
