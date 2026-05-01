---
name: Eastern Garden Aesthetic
colors:
  surface: '#fcf9f3'
  surface-dim: '#dcdad4'
  surface-bright: '#fcf9f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3ed'
  surface-container: '#f0eee8'
  surface-container-high: '#ebe8e2'
  surface-container-highest: '#e5e2dc'
  on-surface: '#1c1c18'
  on-surface-variant: '#404943'
  inverse-surface: '#31312d'
  inverse-on-surface: '#f3f0ea'
  outline: '#717973'
  outline-variant: '#c0c9c1'
  surface-tint: '#356850'
  primary: '#002819'
  on-primary: '#ffffff'
  primary-container: '#06402b'
  on-primary-container: '#77ac90'
  inverse-primary: '#9cd2b5'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#222222'
  on-tertiary: '#ffffff'
  tertiary-container: '#373737'
  on-tertiary-container: '#a1a0a0'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b8efd0'
  primary-fixed-dim: '#9cd2b5'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#1b503a'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e4e2e1'
  tertiary-fixed-dim: '#c8c6c6'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474747'
  background: '#fcf9f3'
  on-background: '#1c1c18'
  surface-variant: '#e5e2dc'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: 0em
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.02em
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0em
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0em
  label-md:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.1em
spacing:
  unit: 8px
  container-max-width: 1280px
  gutter: 32px
  margin-mobile: 20px
  margin-desktop: 64px
  section-padding: 120px
---

## Brand & Style

The design system is rooted in the philosophy of "Eastern Garden Aesthetics," translating the tranquil and layered experience of a traditional Chinese garden into a digital interface. It targets a discerning clientele seeking high-end Cantonese and Taiwanese fusion in Chiayi. The visual language balances dignified tradition with modern luxury, evoking a sense of refined hospitality.

The design style leans heavily into **Minimalism** with a **Tactile** edge. It utilizes expansive whitespace to represent the "openness" of a garden, paired with intricate decorative elements that act as "focal points." High-quality photography of culinary artistry and serene architectural details provides the primary visual texture.

## Colors

The palette is inspired by the natural and structural elements of a scholar’s garden. 

*   **Deep Emerald Green (#06402B):** Used for primary branding, navigation backgrounds, and structural weight. It represents lush foliage and imperial stability.
*   **Rich Gold (#D4AF37):** Reserved for accents, interactive states, and refined borders. It evokes luxury and the warm glow of evening garden lanterns.
*   **Charcoal Grey (#333333):** Used for primary typography and iconography, providing high legibility and a grounding contrast against the cream backgrounds.
*   **Warm Cream/Parchment (#F9F6F0):** The foundational background color, chosen to feel like aged rice paper, offering a softer, more premium alternative to pure white.

## Typography

Typography follows a strict hierarchy to maintain an editorial, high-end feel.

*   **Headlines:** Utilize **Noto Serif** to mimic the strokes of traditional calligraphy. It is used for section titles, menu categories, and featured dish names. Increased letter spacing in smaller headlines adds a modern, airy touch.
*   **Body & Interface:** Utilize **Work Sans** for its exceptional clarity and neutral professional tone. This ensures that functional information—such as menu descriptions and booking details—is easily digestible.
*   **Labels:** Small caps or increased letter spacing should be applied to labels to create a sense of organized precision.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop to ensure a curated, gallery-like experience. On mobile, it transitions to a fluid single-column layout with generous side margins.

Key principles:
*   **The "Interval" (Ma):** Borrowing from Eastern concepts of space, large vertical gaps (section-padding) are used to separate content, allowing the user to "breathe" between visual elements.
*   **Asymmetry:** While the grid is structured, content placement should occasionally be asymmetrical—reminiscent of the winding paths of a garden—to create visual interest.
*   **Borders:** Use thin (1px) gold or emerald borders to frame key content blocks, echoing the appearance of traditional lattice windows (window-framing effect).

## Elevation & Depth

To maintain a sophisticated and flat "paper-like" aesthetic, the design system avoids heavy shadows.

*   **Tonal Layers:** Depth is created through color blocking rather than shadows. Deep Emerald containers sit atop Cream backgrounds to define distinct functional areas like the footer or navigation bar.
*   **Low-Contrast Outlines:** Use subtle, 1px gold strokes to define "interactive surfaces" like cards or inputs. 
*   **Glassmorphism (Subtle):** A very light backdrop blur (12px) with a semi-transparent cream tint may be used for floating navigation bars to maintain a sense of lightness and transparency.
*   **Decorative Patterns:** Subtle SVG lattice patterns in a very low-opacity gold can be used as background textures for "elevated" sections like private dining descriptions.

## Shapes

The shape language is predominantly **Sharp (0)**. 

Straight lines and right angles are used for buttons, input fields, and image frames to reflect the architectural precision of garden structures and traditional joinery. 

**Exceptions:** 
*   Circular frames may be used for specific "porthole" views of dishes or garden scenery, mimicking the "Moon Gate" (月亮門) found in Chinese gardens.
*   Subtle decorative motifs (like a stylized lotus or plum blossom) can be used as iconography or dividers, providing organic contrast to the sharp geometric layout.

## Components

*   **Buttons:** Rectangular with 0px radius. Primary buttons feature a Deep Emerald fill with Gold text. Secondary buttons are "Ghost" style with a 1px Gold border. Hover states should involve a subtle shift in background opacity or a slight gold glow.
*   **Cards:** Used for menu items or dining room showcases. No shadows; instead, use a 1px parchment-colored border that darkens or turns Gold on hover.
*   **Input Fields:** Bottom-border only or full-border 1px charcoal lines. Label typography should be positioned above the input in a small-cap Work Sans style.
*   **Dividers:** Use a custom "Lattice" divider—a horizontal 1px line interrupted by a small geometric garden motif in the center.
*   **Navigation:** A minimalist top bar with centered branding. Use "Noto Serif" for main links to emphasize the premium nature of the destination.
*   **Menu Lists:** Clean list layouts with generous leading. Dish names in Noto Serif (Semi-bold) and descriptions in Work Sans (Regular), with prices set in a slightly smaller, light-weight Work Sans.