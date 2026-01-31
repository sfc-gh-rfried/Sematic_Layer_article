# Snowflake Brand Style Guide 2026

**Version:** 1.0.0  
**Source:** Snowflake Template January 2026  
**Last Updated:** January 2026

---

## Color Palette

### Primary Colors

| Color Name | Hex Code | CSS Variable | Usage |
|------------|----------|--------------|-------|
| **Snowflake Blue** | `#29B5E8` | `--sf-blue` | Primary accent, highlights, links, icons |
| **Midnight** | `#000000` | `--sf-midnight` | Titles, headings |
| **Mid-Blue** | `#11567F` | `--sf-mid-blue` | Accent sections, dark backgrounds, subheadings |
| **Medium Gray** | `#5B5B5B` | `--sf-medium-gray` | Body copy, subheads |
| **White** | `#FFFFFF` | `--sf-white` | Primary background, text on dark |
| **Light Grey** | `#F5F7FA` | `--sf-light-grey` | Secondary backgrounds, cards |

### Alternative Colors (Use Sparingly)

| Color Name | Hex Code | Usage |
|------------|----------|-------|
| **Star Blue** | `#75CDD7` | Accent only |
| **Valencia Orange** | `#FF9F36` | Warning, attention |
| **First Light** | `#D45B90` | Accent only |
| **Purple Moon** | `#7254A3` | Accent only |

### Color Usage Rules

- **Primary backgrounds:** White (`#FFFFFF`) or Light Grey (`#F5F7FA`)
- **Dark backgrounds:** Mid-Blue (`#11567F`) for emphasis slides
- **Text on light backgrounds:** Midnight (`#000000`) for titles, Medium Gray (`#5B5B5B`) for body
- **Text on dark backgrounds:** White (`#FFFFFF`) only
- **Accent elements:** Snowflake Blue (`#29B5E8`)

---

## Typography

### Font Family

- **Primary Font:** Arial, Helvetica, sans-serif
- **Monospace Font:** 'Courier New', Courier, monospace (for code snippets)

### Font Sizes and Weights

| Element | Size | Weight | Case | Color |
|---------|------|--------|------|-------|
| **Deck/Chapter Title** | 44pt | Bold | ALL CAPS | Midnight or White |
| **Slide Title** | 32px | Bold | Normal case | Midnight or White |
| **Subtitle** | 18-20px | Normal | Normal case | Medium Gray |
| **Body Copy** | 16px | Normal | Normal case | Medium Gray |
| **Table Headers** | 14px | Bold | Normal case | Mid-Blue |
| **Table Body** | 14px | Normal | Normal case | Medium Gray |
| **Footnotes/Citations** | 11-12px | Normal/Italic | Normal case | Medium Gray |

### Text Spacing

- **Line Height:** 1.15 (custom line spacing)
- **Paragraph Spacing:** 0pt before, 10pt after
- **Letter Spacing:** Normal (default)

### Typography Rules

1. **Use ALL CAPS for deck and chapter titles only** - not for slide titles
2. **Do not underline text** except for web links
3. **Avoid excessive sub-bullets** - prefer short paragraphs
4. **Keep titles short** - use subtitles for additional detail

---

## Colorstack Titles

Snowflake uses "colorstack" styling on major titles for brand distinction.

### On Snowflake Blue Background
- Primary text: **White**
- Secondary text: **Black**
- The word "Snowflake" should be white when possible

### On Mid-Blue Background
- Primary text: **White**
- Secondary text: **Snowflake Blue**

### Rules
- Only use colorstack on deck/chapter titles
- Do not cherry-pick or split highlighted text across lines
- Do not use alternate colors for colorstack

---

## Logo Usage

### Logo Assets

| Asset | Filename | Use Case |
|-------|----------|----------|
| Blue logo with text | `Blue_Snowflake_icon_with_text.png` | Light backgrounds |
| Blue logo without text | `Blue_Snowflake_icon_without_text.png` | Light backgrounds, icon only |
| White logo with text | `White_Snowflake_icon_with_text.png` | Dark backgrounds |
| White logo without text | `White_Snowflake_icon_without_text.png` | Dark backgrounds, icon only |

### Logo Placement
- **Position:** Bottom-left of slides (in footer)
- **Clear Space:** Maintain safe zone around logo
- **Size:** Consistent across all slides (typically 60-80px height)

### Logo Rules
- Never stretch or distort the logo
- Never change logo colors outside the brand palette
- Never place on busy photographic backgrounds without overlay
- Use white logo on dark backgrounds, blue logo on light backgrounds

---

## Slide Layout

### Standard Slide Structure

```
┌─────────────────────────────────────────────────────────┐
│  SLIDE TITLE                                            │
│  Subtitle text                                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  • Bullet point 1                                       │
│  • Bullet point 2                                       │
│  • Bullet point 3                                       │
│                                                         │
│  [Optional: Table, Diagram, or Info Box]                │
│                                                         │
├─────────────────────────────────────────────────────────┤
│  [Logo]              © 2026 Snowflake Inc.              │
└─────────────────────────────────────────────────────────┘
```

### Content Guidelines

- **Titles:** Short, impactful (ALL CAPS for chapter titles only)
- **Bullet Points:** 3-5 maximum per slide
- **Tables:** 2-4 columns maximum
- **Visualizations:** 0-1 per slide
- **White Space:** Embrace empty space - slides should feel "airy"

### Slide Types

| Type | Background | Title Style | Use Case |
|------|------------|-------------|----------|
| **Title Slide** | Mid-Blue | White, colorstack | Opening, section breaks |
| **Content Slide** | White/Light Grey | Midnight | Main content |
| **Emphasis Slide** | Mid-Blue | White | Key takeaways, conclusions |
| **Appendix Slide** | Light Grey | Midnight with "APPENDIX:" prefix | Deep dives |

---

## Components

### Info Boxes

```css
.info-box {
    background: #E8F7FC;  /* Light blue tint */
    border-left: 4px solid #29B5E8;  /* Snowflake Blue accent */
    padding: 16px;
    border-radius: 0 8px 8px 0;
}
```

### Warning Boxes

```css
.info-box.warning {
    background: #FFF3E0;  /* Light orange tint */
    border-left-color: #FF9F36;  /* Valencia Orange */
}
```

### Tables

- **Header:** Mid-Blue background, white text
- **Body:** Alternating rows (white and light grey)
- **Borders:** Light grey (`#E2E8F0`)
- **Border Radius:** 8px on outer corners

### Cards

- **Background:** White
- **Border:** 1px solid Light Grey
- **Border Radius:** 8px
- **Shadow:** Subtle (`0 2px 8px rgba(0,0,0,0.05)`)

---

## Icons and Imagery

### Icon Style
- **Type:** Line art icons
- **Stroke:** Thin stroke, geometric
- **Colors:** Snowflake Blue or Medium Gray
- **Size:** Consistent within context (24px, 32px, 48px)

### Custom Icons Used
- **AI/Spark Icon:** 6-pointed starburst (represents AI/intelligence)
- **Database Icon:** Cloud shape with data layers and snowflake motif
- **Human Icon:** Simple person silhouette

### Photography Guidelines
- **Abstract Tech:** Blurred data visualizations, architectural lines
- **Collaborative Professional:** People in bright, modern offices
- **Avoid:** Cliché stock photos, busy backgrounds

---

## CSS Variables Reference

```css
:root {
    /* Primary Colors */
    --sf-blue: #29B5E8;
    --sf-midnight: #000000;
    --sf-mid-blue: #11567F;
    --sf-medium-gray: #5B5B5B;
    --sf-white: #FFFFFF;
    --sf-light-grey: #F5F7FA;
    
    /* Alternative Colors */
    --sf-star-blue: #75CDD7;
    --sf-valencia-orange: #FF9F36;
    --sf-first-light: #D45B90;
    --sf-purple-moon: #7254A3;
    
    /* Utility */
    --sf-border: #E2E8F0;
    --sf-error: #E74C3C;
    
    /* Typography */
    --font-primary: Arial, Helvetica, sans-serif;
    --font-mono: 'Courier New', Courier, monospace;
}
```

---

## Footer Format

### Standard Footer
```html
<div class="slide-footer">
    <img src="images/Blue_Snowflake_icon_with_text.png" alt="Snowflake" class="logo-img">
    <span class="copyright">© 2026 Snowflake Inc. All Rights Reserved</span>
</div>
```

### Dark Background Footer
```html
<div class="slide-footer" style="border-top-color: rgba(255,255,255,0.2);">
    <img src="images/White_Snowflake_icon_with_text.png" alt="Snowflake" class="logo-img">
    <span class="copyright">© 2026 Snowflake Inc. All Rights Reserved</span>
</div>
```

---

## Accessibility Considerations

### Color Contrast
- Ensure sufficient contrast between text and background
- Minimum 4.5:1 ratio for normal text
- Minimum 3:1 ratio for large text (18px+ or 14px+ bold)

### Text Alternatives
- Provide alt text for meaningful images
- Use `aria-hidden="true"` for decorative elements

### Structure
- Use semantic HTML elements
- Maintain logical heading hierarchy
- Ensure tables have proper header markup

---

## File Naming Convention

Following workspace standards:
- `snowflake_{category}_{topic}_v{M}_{m}_{p}.{ext}`
- Example: `snowflake_style_guide_2026_v1_0_0.md`

---

## References

- Snowflake Template January 2026 (internal)
- Snowflake Brand Guidelines
- [Snowflake.com](https://www.snowflake.com)
