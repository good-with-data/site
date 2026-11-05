---
title: "Design System"
date: 2026-11-05
draft: false
layout: "single"
---

# Good With Data Design System

This document describes the design system for Good With Data CIC. It includes design tokens, components, and usage guidelines.

## Design Tokens

All design tokens are defined in `data/design-system/tokens.yaml` and implemented as CSS variables in `assets/css/design-system.css`.

### Color Palettes

We have 11 color palettes available:

| Palette | Name | Background | Text | Accent |
|---------|------|------------|------|--------|
| Default | Original (PrismML) | #e8e4df | #262c35 | #cebebe |
| 1 | Trustworthy Blue | #f8f9fa | #1a2332 | #3a86ff |
| 2 | Earthy Green | #f5f7f4 | #2d3728 | #4caf50 |
| 3 | Warm Professional | #fff8f0 | #3d2914 | #ff8c42 |
| 4 | Modern Purple | #fafafa | #2d1b69 | #8e2de2 |
| 5 | Monochrome Minimalist | #ffffff | #121212 | #424242 |
| 6 | Deep Ocean | #f0f8ff | #0a2463 | #3e92cc |
| 7 | Sunset Orange | #fff5e6 | #6b3e26 | #ff7f50 |
| 8 | Forest Canopy | #f8f9fa | #1e3d33 | #28a745 |
| 9 | Royal Elegance | #fafafa | #3d2b58 | #7c3aed |
| 10 | Retro Futurism | #f0f0f0 | #1a1a2e | #e94560 |

To use a palette, add the corresponding class to the `<body>` element:
```html
<body class="palette-1">
```

### Typography

| Token | Value | Usage |
|-------|-------|-------|
| --font-primary | 'Inter', sans-serif | Body text, headings |
| --font-mono | 'DM Mono', monospace | Code, technical text |
| --font-xs | 12px | Small text, captions |
| --font-sm | 14px | Secondary text, buttons |
| --font-base | 16px | Body text |
| --font-lg | 18px | Large text |
| --font-xl | 20px | Subheadings |
| --font-xxl | 24px | Headings |
| --font-xxxl | 32px | Large headings |
| --font-display | 48px | Hero headings |

### Spacing

| Token | Value | Usage |
|-------|-------|-------|
| --space-xs | 4px | Tiny spacing |
| --space-sm | 8px | Small spacing |
| --space-md | 12px | Medium spacing |
| --space-lg | 16px | Large spacing |
| --space-xl | 24px | Extra large spacing |
| --space-xxl | 32px | Section spacing |
| --space-xxxl | 48px | Large section spacing |
| --space-section | 80px | Page section spacing |

## Components

### Button

**Usage:**
```html
{{ partial "components/button.html" (dict "text" "Click me" "href" "/page") }}
```

**Parameters:**
- `text` (string): Button text (default: "Button")
- `href` (string): Link URL (default: "#")
- `variant` (string): "primary" or "secondary" (default: "primary")
- `arrow` (boolean): Show arrow icon (default: false)

**Example:**
```html
{{ partial "components/button.html" (dict "text" "What we do" "href" "/what_we_do" "arrow" true) }}
{{ partial "components/button.html" (dict "text" "Contact" "href" "/contact" "variant" "secondary") }}
```

### Chatbot

**Usage:**
```html
{{ partial "components/chatbot.html" }}
```

Displays a chatbot interface with a header, message area, and input field. The chatbot is 500px wide × 400px tall.

### Header

**Usage:**
```html
{{ partial "components/header.html" }}
```

Displays the site header with logo and navigation links.

### Footer

**Usage:**
```html
{{ partial "components/footer.html" }}
```

Displays the site footer with About us, Location, and Contact us sections.

### Hero

**Usage:**
```html
{{ partial "components/hero.html" }}
```

Displays the hero section with headline, description, buttons, and chatbot.

## CSS Framework

The CSS framework is in `assets/css/design-system.css`. It includes:

- All design tokens as CSS variables
- All color palettes
- Styles for all components
- Responsive design for mobile devices
- Utility classes

To use the CSS framework, include it in your template:
```html
{{ $css := resources.Get "css/design-system.css" | minify }}
<link rel="stylesheet" href="{{ $css.RelPermalink }}">
```

## Usage Guidelines

### Color Usage

- Use `--negative` for backgrounds
- Use `--positive` for primary text
- Use `--positive-bold` for important text
- Use `--positive-muted` for secondary text
- Use `--accent` for interactive elements (buttons, links, highlights)

### Typography

- Use `--font-primary` for all body text and headings
- Use `--font-mono` for code, technical text, or data
- Maintain the line-height ratios for readability

### Spacing

- Use the spacing tokens for consistent spacing
- Prefer `--space-md` (12px) for small gaps
- Use `--space-xl` (24px) for medium gaps
- Use `--space-section` (80px) for section padding

### Components

- Always use the component partials instead of recreating HTML
- Customize components using the parameters they accept
- For complex customizations, create new partials that extend the base components

## Implementation

To implement the design system in your site:

1. Include the CSS framework in your base template:
   ```html
   {{ $css := resources.Get "css/design-system.css" | minify }}
   <link rel="stylesheet" href="{{ $css.RelPermalink }}">
   ```

2. Use the component partials in your templates:
   ```html
   {{ partial "components/header.html" }}
   {{ partial "components/hero.html" }}
   {{ partial "components/footer.html" }}
   ```

3. To use a different color palette, add the palette class to your `<body>` element:
   ```html
   <body class="palette-2">
   ```

## Maintenance

To maintain the design system:

1. **Adding new components:**
   - Create a new partial in `layouts/partials/components/`
   - Add styles to `assets/css/design-system.css`
   - Document the component in this file

2. **Adding new palettes:**
   - Add the palette to `data/design-system/tokens.yaml`
   - Add the CSS class to `assets/css/design-system.css`
   - Update this documentation

3. **Updating tokens:**
   - Update the token in `data/design-system/tokens.yaml`
   - Update the corresponding CSS variable in `assets/css/design-system.css`
   - Test all components that use the token
