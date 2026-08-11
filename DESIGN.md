---
name: Tivora Organic Wellness
colors:
  surface: '#f8fbed'
  surface-dim: '#d8dbcf'
  surface-bright: '#f8fbed'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f5e8'
  surface-container: '#ecefe2'
  surface-container-high: '#e6eadd'
  surface-container-highest: '#e1e4d7'
  on-surface: '#191d15'
  on-surface-variant: '#54433d'
  inverse-surface: '#2e3229'
  inverse-on-surface: '#eff2e5'
  outline: '#87736c'
  outline-variant: '#dac1b9'
  surface-tint: '#94492c'
  primary: '#91472a'
  on-primary: '#ffffff'
  primary-container: '#af5f40'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb59a'
  secondary: '#55643a'
  on-secondary: '#ffffff'
  secondary-container: '#d5e6b2'
  on-secondary-container: '#59683e'
  tertiary: '#7c5400'
  on-tertiary: '#ffffff'
  tertiary-container: '#9c6b00'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbcf'
  primary-fixed-dim: '#ffb59a'
  on-primary-fixed: '#380d00'
  on-primary-fixed-variant: '#763317'
  secondary-fixed: '#d8e9b5'
  secondary-fixed-dim: '#bccd9b'
  on-secondary-fixed: '#131f01'
  on-secondary-fixed-variant: '#3d4b25'
  tertiary-fixed: '#ffdead'
  tertiary-fixed-dim: '#f9bc54'
  on-tertiary-fixed: '#281900'
  on-tertiary-fixed-variant: '#604100'
  background: '#FDFBF7'
  on-background: '#191d15'
  surface-variant: '#e1e4d7'
  card-surface: '#FFFFFF'
  border-subtle: '#E5E0D8'
typography:
  display-hero:
    fontFamily: epilogue
    fontSize: 56px
    fontWeight: '800'
    lineHeight: 62px
    letterSpacing: -0.02em
  display-hero-mobile:
    fontFamily: epilogue
    fontSize: 40px
    fontWeight: '800'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-section:
    fontFamily: epilogue
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-card:
    fontFamily: epilogue
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  body-main:
    fontFamily: plusJakartaSans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: spaceMono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 1px
  ui-nav:
    fontFamily: plusJakartaSans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  price-display:
    fontFamily: plusJakartaSans
    fontSize: 18px
    fontWeight: '700'
    lineHeight: 24px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system embodies a **Modern Organic** aesthetic, blending the nostalgia of 1970s health food branding with the precision of contemporary D2C wellness. The personality is unpretentious, transparent, and approachable—aiming to evoke a sense of "pure goodness" and "pantry warmth."

The visual language draws heavily from **Minimalism** and **Tactile** design. It rejects the sterile, high-gloss finish of modern tech in favor of a "printed matter" feel. Key characteristics include:
- **Paper-like Surfaces:** Utilizing warm off-whites instead of pure blacks or stark whites to mimic natural textures.
- **Typographic Expression:** Using high-personality serifs as the primary visual driver.
- **Structured Transparency:** Relying on fine 1px borders and distinct color blocking rather than shadows to define space, suggesting honesty and clarity in sourcing.

## Colors

The palette is rooted in earth-toned warmth, designed to feel botanical and nourishing.

- **Primary (Terracotta):** Used for the most critical actions and urgent communication (e.g., Announcement bars, Primary CTAs).
- **Secondary (Olive):** Used for botanical-led categories (Teas) and secondary success-state indicators.
- **Tertiary (Amber):** Reserved for coffee-related highlights, ratings, and warm accents that suggest sunshine and energy.
- **Neutral (Deep Charcoal):** Replaces pure black for all typography to maintain a softer, organic contrast against the cream background.
- **Backgrounds:** The global background is a warm off-white (`#FDFBF7`), while interactive cards use a crisp white (`#FFFFFF`) to provide a subtle "lift" without needing shadows.

## Typography

The system uses a tri-font strategy to balance character with utility:

1.  **Headline (Epilogue/Retro Serif Style):** Used for all major titles. It should feel chunky and expressive with soft terminals.
2.  **Labels (Space Mono):** Used for "Micro-copy"—badges, trust claims, and technical data. Always set in ALL-CAPS with generous letter-spacing to mimic a typewriter or industrial batch stamp.
3.  **Body (Plus Jakarta Sans):** Used for all long-form text and functional UI elements (inputs, navigation). It provides a clean, geometric counterpoint to the expressive headlines.

*Note: For H1 headlines on mobile, font size should scale down to 40px to ensure legibility and prevent awkward line breaks.*

## Layout & Spacing

This design system uses a **Fluid Grid** model with a maximum content constraint.

- **Desktop:** 12-column grid with 24px gutters. Content is centered within a 1440px container.
- **Mobile:** Single column with 20px side margins.
- **Spacing Rhythm:** Based on an 8px baseline. Use `stack-md` (16px) for internal card padding and `stack-lg` (32px) for vertical separation between sections.
- **Product Grids:** Typically 3 or 4 columns on desktop, reflowing to 2 columns on tablet and 1 column on mobile.

## Elevation & Depth

This system avoids traditional shadows in favor of **Tonal Layers and Bold Borders**.

- **Depth through Contrast:** Depth is created by placing white (`#FFFFFF`) cards on the warm cream (`#FDFBF7`) background.
- **Stroke-Defined Hierarchy:** 1px solid borders in `#E5E0D8` define the boundaries of interactive elements.
- **Zero-Shadow Policy:** Do not use drop shadows for cards, buttons, or navigation bars. For high-importance "floating" elements (like a sticky cart), use a slightly darker border or a 2px stroke instead of a blur.

## Shapes

The shape language is "Softly Geometric."

- **Cards & Containers:** Use a consistent 8px (`rounded-lg`) radius to maintain a modern, clean-eating aesthetic.
- **Buttons:** Use a full pill-shape (24px+ radius) for all call-to-action elements to make them appear friendly and "clickable."
- **Badges:** Use a 6px radius to distinguish them from larger layout containers.

## Components

### Buttons
- **Primary:** Pill-shaped, Terracotta (`#C06C4C`) background with white text.
- **Secondary:** Pill-shaped, 1px Olive (`#5C6B41`) border, Olive text, no background.
- **Tertiary/Ghost:** Text-only with an underline on hover, using the Deep Charcoal (`#1C2018`) color.

### Cards
- **Product Cards:** Solid white background, 8px radius, 1px `#E5E0D8` border. Product images should be placed on a slightly tinted cream inset or have a 1:1 aspect ratio with soft natural lighting.
- **Tag Badges:** Small rectangles with a 6px radius. Backgrounds should be Olive (Teas), Amber (Coffee), or Terracotta (Oils/General) with white Space Mono text.

### Inputs & Forms
- **Text Fields:** White background, 8px radius, 1px `#E5E0D8` border. On focus, the border color shifts to Terracotta (`#C06C4C`).
- **Checkboxes/Radios:** Square (rounded 4px) for checkboxes and circular for radios, using Olive (`#5C6B41`) for the active state.

### Lists & Navigation
- **Navigation Links:** Plus Jakarta Sans, 14px, Medium weight. Use a simple color shift or a small 2px Terracotta dot below the active link.
- **Announcement Bar:** 36px height, Terracotta background, white Space Mono text, centered.