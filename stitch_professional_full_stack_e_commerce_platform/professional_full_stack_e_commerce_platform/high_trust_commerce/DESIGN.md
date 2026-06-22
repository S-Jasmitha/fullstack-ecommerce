---
name: High-Trust Commerce
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#444653'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#757684'
  outline-variant: '#c4c5d5'
  surface-tint: '#3755c3'
  primary: '#00288e'
  on-primary: '#ffffff'
  primary-container: '#1e40af'
  on-primary-container: '#a8b8ff'
  inverse-primary: '#b8c4ff'
  secondary: '#0060ac'
  on-secondary: '#ffffff'
  secondary-container: '#64a8fe'
  on-secondary-container: '#003c70'
  tertiary: '#003272'
  on-tertiary: '#ffffff'
  tertiary-container: '#00489e'
  on-tertiary-container: '#9cbbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dde1ff'
  primary-fixed-dim: '#b8c4ff'
  on-primary-fixed: '#001453'
  on-primary-fixed-variant: '#173bab'
  secondary-fixed: '#d4e3ff'
  secondary-fixed-dim: '#a4c9ff'
  on-secondary-fixed: '#001c39'
  on-secondary-fixed-variant: '#004883'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#adc6ff'
  on-tertiary-fixed: '#001a42'
  on-tertiary-fixed-variant: '#004395'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  max-width: 1440px
---

## Brand & Style

This design system is built on the pillars of **reliability, efficiency, and clarity**. The brand personality is professional and institutional, aimed at high-volume retail and enterprise-level dashboard management. The goal is to evoke a sense of security and "production-ready" stability.

The design style is **Corporate Modern**, drawing heavily from systematic functionalism. It prioritizes content hierarchy and task completion over decorative elements. It uses subtle tonal layering and crisp, low-contrast borders to define space, ensuring the interface remains unobtrusive while maintaining a sophisticated, contemporary edge.

## Colors

The palette is anchored by **Deep Blue (#1E40AF)**, a color synonymous with trust and authority in the corporate world. 

- **Primary:** Deep Blue is used for key actions, navigation headers, and primary branding.
- **Secondary:** Sky Blue provides a lighter touch for accents, secondary buttons, and informative highlights.
- **Surface & Background:** The light mode uses a soft Neutral White/Gray to reduce eye strain during long sessions. 
- **Dark Mode:** Transitions to a "Navy Night" aesthetic using Deep Slate and Navy tones to maintain the professional character while providing high legibility in low-light environments.
- **Semantic Colors:** Use standard Success (Emerald), Warning (Amber), and Error (Rose) tones, but desaturate them slightly to fit the professional palette.

## Typography

This design system utilizes **Inter** exclusively to leverage its exceptional legibility and systematic feel. 

- **Scale:** A tight typographic scale ensures that data-heavy admin screens and product listings remain organized.
- **Hierarchy:** Use `SemiBold (600)` for titles and `Medium (500)` for labels to create clear visual separation without the "loudness" of heavy weights.
- **Optimization:** For mobile, headlines scale down to prevent excessive wrapping, while body text remains at `16px` to ensure accessibility and readability across all devices.

## Layout & Spacing

The layout philosophy is a **Structured Fluid Grid**. It uses a 12-column system for desktop and a 4-column system for mobile.

- **Admin Dashboard:** Utilizes a fixed left-hand navigation rail (240px) with a fluid content area that adjusts to the viewport.
- **E-commerce Storefront:** Centered container with a max-width of 1440px to ensure product grids do not become overly sparse on ultra-wide monitors.
- **Spacing Rhythm:** Based on a 4px baseline, but predominantly using 8px increments. Use `16px (md)` for standard component internal padding and `24px (lg)` for sectional spacing.
- **Consistency:** Gutters are fixed at 24px on desktop to provide ample "breathability" between product cards.

## Elevation & Depth

To maintain a professional and "flat" modern aesthetic, this design system uses **Tonal Layers** and **Subtle Ambient Shadows** rather than high-contrast depth.

1.  **Level 0 (Background):** Neutral White or Light Gray. No shadow.
2.  **Level 1 (Cards/Sidebar):** White surface with a very soft, diffused shadow: `0px 1px 3px rgba(0,0,0,0.1), 0px 1px 2px rgba(0,0,0,0.06)`.
3.  **Level 2 (Dropdowns/Modals):** Elevated surface with a medium shadow and a 1px border in a slightly darker neutral tone to define edges.
4.  **Interactions:** Hover states on cards should involve a subtle vertical lift (2px) and a slightly deeper shadow to indicate interactivity.

## Shapes

The shape language is **Soft and Precise**. 

A base roundedness of `4px (0.25rem)` is applied to almost all interactive elements (buttons, inputs, checkboxes). This provides a professional, geometric look that feels more modern than sharp corners but more serious than highly rounded "bubbly" designs. Large containers like product cards and dashboard panels use `rounded-lg (8px)` to create a softer frame for the content.

## Components

### Buttons & Inputs
- **Primary Button:** Deep Blue background, white text, 4px corner radius. Heavy focus on a clear `focus-visible` ring in Sky Blue.
- **Search Bar:** A prominent component in the e-commerce header. Full-width on mobile, 400px+ on desktop. White background with a 1px Slate Gray border, containing a magnifying glass icon on the left and a "Search" button flush-right.

### Product Cards
- **Structure:** Vertical stack. Image (top), Brand (Label-sm), Title (Title-lg), Price (Body-lg Bold), and a secondary "Add to Cart" button.
- **Style:** Level 1 elevation, 8px rounded corners, 1px neutral border.

### Admin Dashboard
- **Sidebar:** Deep Slate background with Sky Blue active indicators. Uses `Inter` Medium for navigation items.
- **Data Tables:** Clean, no-border-on-rows style. Use subtle zebra-striping or a bottom-only border for rows. Headers are `Label-md` with a light gray background.

### Checkboxes & Radio Buttons
- Custom styled to match the Primary Deep Blue color when checked. Avoid default browser styles to maintain the high-trust professional aesthetic.

### Chips/Badges
- Used for "In Stock", "New", or "Category". Use low-saturation background tints (e.g., light emerald background with dark emerald text) with 100px (pill) roundedness.