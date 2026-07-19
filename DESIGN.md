---
name: Cinematic Premium
colors:
  surface: '#fcf8ff'
  surface-dim: '#dcd8e5'
  surface-bright: '#fcf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f2ff'
  surface-container: '#f0ecf9'
  surface-container-high: '#eae6f4'
  surface-container-highest: '#e4e1ee'
  on-surface: '#1b1b24'
  on-surface-variant: '#464555'
  inverse-surface: '#302f39'
  inverse-on-surface: '#f3effc'
  outline: '#777587'
  outline-variant: '#c7c4d8'
  surface-tint: '#4d44e3'
  primary: '#3525cd'
  on-primary: '#ffffff'
  primary-container: '#4f46e5'
  on-primary-container: '#dad7ff'
  inverse-primary: '#c3c0ff'
  secondary: '#712ae2'
  on-secondary: '#ffffff'
  secondary-container: '#8a4cfc'
  on-secondary-container: '#fffbff'
  tertiary: '#004e6b'
  on-tertiary: '#ffffff'
  tertiary-container: '#00678c'
  on-tertiary-container: '#b2e1ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2dfff'
  primary-fixed-dim: '#c3c0ff'
  on-primary-fixed: '#0f0069'
  on-primary-fixed-variant: '#3323cc'
  secondary-fixed: '#eaddff'
  secondary-fixed-dim: '#d2bbff'
  on-secondary-fixed: '#25005a'
  on-secondary-fixed-variant: '#5a00c6'
  tertiary-fixed: '#c4e7ff'
  tertiary-fixed-dim: '#7bd0ff'
  on-tertiary-fixed: '#001e2c'
  on-tertiary-fixed-variant: '#004c69'
  background: '#fcf8ff'
  on-background: '#1b1b24'
  surface-variant: '#e4e1ee'
typography:
  display-xl:
    fontFamily: Inter
    fontSize: 120px
    fontWeight: '800'
    lineHeight: 110px
    letterSpacing: -0.04em
  display-lg:
    fontFamily: Inter
    fontSize: 80px
    fontWeight: '800'
    lineHeight: 88px
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0em
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  container-max: 1440px
  gutter: 32px
  margin-desktop: 80px
  margin-mobile: 24px
  section-gap: 160px
---

## Brand & Style

The design system is engineered to evoke the feeling of a high-end cinematic experience within a SaaS environment. It targets a professional audience that values aesthetic precision, fluid motion, and digital craftsmanship. The design narrative prioritizes "Digital Weightlessness"—the sensation that the UI is floating over a deep, shifting atmosphere.

The style is a hybrid of **Minimalism** and **Glassmorphism**, leveraging the "Linear" aesthetic of high-contrast typography and extreme roundedness. Every interaction should feel intentional and magnetic, using depth and motion to tell a story of technological sophistication.

## Colors

The palette is anchored in a pristine white base, layered with animated mesh gradients that provide a sense of living canvas. These gradients (Soft Blue and Soft Purple) should transition slowly (20-30s loops) to prevent distraction while maintaining visual interest.

Primary and Secondary colors are used for high-intent actions and brand moments. The Accent color (#38BDF8) is reserved for subtle data highlights or active states. All gradients should follow a 135-degree angle or radial distribution to mimic natural lighting.

## Typography

Typography in this design system uses an extreme scale to create a clear hierarchy and dramatic flair. Display styles are intentionally oversized and tightly tracked to feel like editorial headlines. 

**Inter** is utilized for its systematic perfection. For "Display" roles, use Bold or ExtraBold weights with negative letter spacing to create a compact, high-impact look. Body text maintains generous line heights to ensure readability against dynamic mesh backgrounds. Label styles use wide tracking and uppercase transformations to act as architectural anchors within the layout.

## Layout & Spacing

The layout philosophy follows a **Fluid Grid** model with extreme whitespace to emphasize the "Premium" nature of the product. 

- **Section Spacing:** Use a massive 160px gap between major narrative blocks to allow the mesh gradients to breathe.
- **Horizontal Gallery:** Project showcases should utilize a full-bleed horizontal scroll container with snap-points.
- **Sticky Behavior:** Use sticky positioning for section headers and side-navigation to keep context visible during long vertical scrolls.
- **Magnetic Interactions:** Elements like buttons and cards should have a magnetic "pull" towards the cursor within a 50px radius.

## Elevation & Depth

This design system utilizes a "Deep Glass" approach. Depth is not communicated through opacity alone, but through a combination of backdrop-filters and gradient borders.

- **Glassmorphism:** Apply `backdrop-filter: blur(20px)` and a semi-transparent white fill (`rgba(255, 255, 255, 0.7)`) to all elevated surfaces.
- **1px Gradient Borders:** Every card must have a 1px border using a linear gradient (top-left to bottom-right) from `rgba(255,255,255, 0.5)` to `rgba(255,255,255, 0.1)`.
- **Soft Shadows:** Use a three-layered shadow for high-elevation components: 
    1. A sharp 1px stroke-like shadow.
    2. A medium ambient occlusion shadow.
    3. A large, very soft, low-opacity spread shadow (e.g., `0 20px 40px rgba(0,0,0,0.04)`).
- **3D Scroll:** Implement a subtle parallax effect on background layers and a Y-axis rotation (max 2-3 degrees) on cards as they enter the viewport.

## Shapes

The shape language is defined by "The Apple Radius"—extra-large, smooth corner squircles. All primary containers and cards use a **32px (2rem)** radius. This softness contrasts with the sharp, bold typography to create a balanced, modern aesthetic. Smaller components like buttons or tags should scale proportionally but never drop below a 12px radius.

## Components

- **Buttons:** Large padding (16px 32px), primary gradient fill, and a subtle "glow" on hover using the primary color.
- **Cards:** The signature component. Must feature 32px rounded corners, 20px backdrop blur, and the 1px gradient border. Content inside cards should have generous 40px internal padding.
- **Horizontal Project Gallery:** A full-width component where items transition using a "Scale and Fade" entrance.
- **Input Fields:** Minimalist design with only a bottom border that expands into a full 1px gradient border on focus.
- **Chips/Tags:** Pill-shaped with a light tint of the primary color and 0.5px borders.
- **3D Scroll Indicators:** A custom cursor or progress bar that reacts to the scroll velocity, changing its length or tilt based on movement speed.