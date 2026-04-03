# Billion Tools — Design System

## Color Palette

| Token         | Hex     | Usage                                                     |
|---------------|---------|-----------------------------------------------------------|
| Primary       | #512DA8 | Primary actions, active states, brand color (deep purple) |
| Primary Light | #E3DFFF | Backgrounds, hover states, subtle accents (light lavender)|
| Grey          | #606060 | Secondary text, inactive states, dividers                 |
| Dark          | #282828 | Primary text, dark backgrounds, high-contrast elements    |
| White         | #FFFFFF | Backgrounds, text on dark surfaces                        |

---

## Typography

### Font Families
- **Heading:** Lato
- **Body Text:** Inter

### Type Scale — Standard (Default)

| Style                   | Font  | Size  | Weight     | Weight Value | Use Case                         |
|-------------------------|-------|-------|------------|--------------|----------------------------------|
| H1 (Main Heading)       | Lato  | 25px  | Bold       | 700          | Page titles, primary headings    |
| H2 (Section Heading)    | Lato  | 21px  | Semi-Bold  | 600          | Section headings, card titles    |
| H3 (Subheading)         | Lato  | 17px  | Medium     | 500          | Subheadings, group labels        |
| Body Text               | Inter | 16px  | Regular    | 400          | Paragraphs, descriptions, labels |
| Body Text -2 (Small)    | Inter | 12px  | Regular    | 400          | Captions, metadata, hints        |

### Type Scale — Medium

| Style                   | Font  | Size  | Weight     | Weight Value | Use Case                      |
|-------------------------|-------|-------|------------|--------------|-------------------------------|
| H1 (Main Heading)       | Lato  | 27px  | Extra Bold | 800          | Hero titles, featured headings|
| H2 (Section Heading)    | Lato  | 23px  | Bold       | 700          | Section headings               |
| H3 (Subheading)         | Lato  | 19px  | Semi-Bold  | 600          | Subheadings                   |
| Body Text               | Inter | 18px  | Medium     | 500          | Paragraphs, descriptions      |
| Body Text -2            | Inter | 14px  | Regular    | 400          | Captions, secondary info      |

### Type Scale — Large

| Style                   | Font  | Size  | Weight     | Weight Value | Use Case                   |
|-------------------------|-------|-------|------------|--------------|----------------------------|
| H1 (Main Heading)       | Lato  | 29px  | Black      | 900          | Hero titles, large displays|
| H2 (Section Heading)    | Lato  | 25px  | Extra Bold | 800          | Section headings            |
| H3 (Subheading)         | Lato  | 21px  | Bold       | 700          | Subheadings                |
| Body Text               | Inter | 20px  | Medium     | 500          | Paragraphs, descriptions   |
| Body Text -3 (Large)    | Inter | 16px  | Regular    | 400          | Captions, secondary info   |

### Font Weight Reference

| Name       | Value |
|------------|-------|
| Black      | 900   |
| Extra Bold | 800   |
| Bold       | 700   |
| Semi-Bold  | 600   |
| Medium     | 500   |
| Regular    | 400   |

---

## Shadows

Base shadow color: `#000000` at 25% opacity

| Name                 | CSS Value                                   | Use Case                         |
|----------------------|---------------------------------------------|----------------------------------|
| Flatter (No Shadow)  | `box-shadow: none`                          | Flat UI, minimal surfaces        |
| Flat Subtle          | `box-shadow: 0px 1px 3px rgba(0,0,0,0.25)` | Borders, low-elevation elements  |
| Normal Shadow (Soft) | `box-shadow: 0px 4px 8px rgba(0,0,0,0.1)`  | Cards, modals, elevated surfaces |
| 3D Shadow (Depth)    | `box-shadow: 0px 8px 16px rgba(0,0,0,0.2)` | Dialogs, floating panels         |

---

## Borders

| Name              | Width  | Style | Use Case                                           |
|-------------------|--------|-------|----------------------------------------------------|
| Normal (Default)  | 1.5px  | solid | Primary buttons, input fields, containers          |
| Outlined (Subtle) | 1px    | solid | Secondary buttons, card outlines, non-prominent UI |
| Soft (Minimal)    | 0.5px  | solid | Dividers, subtle separators, light UI accents      |

---

## Corner Radius (Apple HIG)

| Element                 | Corner Radius |
|-------------------------|---------------|
| App Icons (iOS/macOS)   | 27% of size   |
| Buttons (Default iOS)   | 13px          |
| Alert Dialogs           | 20px          |
| Cards (Widgets, Modals) | 16px          |
| Tab Bar / Sheet         | 10px          |
| Floating Buttons (FABs) | 28px          |
| Mac Catalyst Window     | 38px          |

---

## Spacing & Layout

### Base Layout
- **Aspect Ratio:** 19:9
- **Resolution (480p):** 1013 × 480 pixels

### Balanced Layout — Activity Pages

| Token | Value | Use Case                                                  |
|-------|-------|-----------------------------------------------------------|
| xs    | 6px   | Gap between image and text                                |
| sm    | 8px   | Nav bar vertical padding, vertical gap between list items |
| md    | 16px  | Horizontal gaps, card spacing, padding inside cards       |
| lg    | 24px  | Padding for whole content area                            |

| Property                                    | Value |
|---------------------------------------------|-------|
| Vertical Gap Between Image and Text         | 6px   |
| Horizontal Gap Between Elements             | 16px  |
| Padding — Whole Content Area                | 24px  |
| Padding — Items in "Items to Match" Section | 16px  |
| Gap Between Cards (H & V)                   | 16px  |
| Padding Inside Each Card                    | 16px  |
| Spacing Between Elements in Main Card       | 16px  |
| Padding for Name Cards                      | 8px   |
| Vertical Gap Between Items (Items to Match) | 8px   |

### Airy Layout — Other Pages

| Token | Value | Use Case                                      |
|-------|-------|-----------------------------------------------|
| xs    | 8px   | Gap between icons and text                    |
| sm    | 12px  | Name card padding, vertical gap between items |
| md    | 16px  | Horizontal gaps between elements              |
| lg    | 24px  | Card gaps, card padding, item padding         |
| xl    | 30px  | Whole content area padding                    |

| Property                              | Value |
|---------------------------------------|-------|
| Gap Between Image and Text            | 8px   |
| Horizontal Gap Between Elements       | 16px  |
| Padding — Whole Content Area          | 30px  |
| Padding — Individual Items            | 24px  |
| Gap Between Cards (H & V)             | 24px  |
| Padding Inside Each Card              | 24px  |
| Spacing Between Elements in Main Card | 24px  |
| Padding for Name Cards                | 12px  |
| Vertical Gap Between Items            | 12px  |

> **Layout Rule:** Use **Balanced Layout** for Activity pages. Use **Airy Layout** for all other pages.

---

## Gradients

| Name                | Value                                                             | Usage                           |
|---------------------|-------------------------------------------------------------------|---------------------------------|
| Primary Purple      | `linear-gradient(134.8deg, #512da8 18.42%, #926af3 100%)`        | Profile card background         |
| Dark Premium        | `linear-gradient(150deg, #140830 0%, #2d1475 45%, #512da8 100%)` | Subscription card, plan cards   |
| Settings Sub Bottom | `linear-gradient(135deg, #1e0a4a 0%, #3d1a8a 50%, #512da8 100%)` | Profile + Sub card bottom zone  |
| Welcome Banner      | `linear-gradient(145.64deg, #1e0f41 15.83%, #42238b 84.17%)`     | Home welcome card               |
| Button / CTA        | `linear-gradient(135deg, #512da8, #7c4dff)`                      | Primary action buttons          |
| Progress Fill       | `linear-gradient(178.95deg, #512da8 18.42%, #926af3 100%)`       | Course progress bar             |

---

## Components

### Buttons

| Variant        | Background                                   | Border                  | Font           | Color     |
|----------------|----------------------------------------------|-------------------------|----------------|-----------|
| Primary        | `#512da8`                                    | none                    | Lato 17px/600  | `#fff`    |
| Outline        | `#fff`                                       | `1px solid #512da8`     | Lato 17px/600  | `#512da8` |
| Gradient CTA   | `linear-gradient(135deg, #512da8, #7c4dff)`  | none                    | Lato 17px/700  | `#fff`    |
| Get Premium    | `rgba(255,215,0,0.12)`                       | `1.5px solid #ffd600`   | Lato 15px/700  | `#ffd600` |
| Green          | `#4caf50`                                    | none                    | Lato 17px/600  | `#fff`    |
| Danger         | none                                         | none                    | Lato 21px/600  | `#ff3b30` |

All buttons: `border-radius: 13px` · `padding: 12px` · `width: 100%`

---

### Badges & Pills

| Badge             | Background               | Border                           | Font           | Color     |
|-------------------|--------------------------|----------------------------------|----------------|-----------|
| PREMIUM (gold)    | `rgba(255,215,0,0.15)`   | `1.5px solid #ffd600`            | Inter 13px/800 | `#ffd600` |
| Active (green)    | `rgba(76,175,80,0.18)`   | `1px solid #4caf50`              | Inter 12px/600 | `#4caf50` |
| 2 MONTHS FREE     | `rgba(255,215,0,0.18)`   | `1px solid rgba(255,214,0,0.35)` | Inter 10px/700 | `#ffd600` |
| BEST VALUE ribbon | `#ffd600`                | —                                | 10px/800       | `#1a0050` |

---

### Cards

#### Standard White Card
- Background: `#fff`
- Border-radius: `16px`
- Box-shadow: `0 4px 8px rgba(0,0,0,0.25)`
- Padding: `16px`

#### Premium Dark Card (Subscription / Plan)
- Background: `linear-gradient(150deg, #140830 0%, #2d1475 45%, #512da8 100%)`
- Border-radius: `20px`
- Box-shadow: `0 12px 36px rgba(81,45,168,0.45)`
- Texture overlay: `repeating-linear-gradient(45deg, rgba(255,255,255,0.025)...)`

#### Profile + Subscription Card (Settings)
Two-zone card:
- **Top** — White bg · avatar 52×52px circle · name (17px/700) · email (Inter 13px) · chevron
- **Bottom** — Dark gradient bg · 👑 icon · plan name (14px/700) · dates (Inter 12px) · Active pill
- Border: `1.5px solid #e3dfff` · Border-radius: `16px`

---

### Subscription Ring Progress

SVG ring indicator showing days remaining:

| Property         | Value                                         |
|------------------|-----------------------------------------------|
| Size             | 96×96px                                       |
| SVG rotation     | `-90deg`                                      |
| Track stroke     | `rgba(255,255,255,0.12)`, width `8`           |
| Fill stroke      | `#ffd600`, width `8`, `stroke-linecap: round` |
| Stroke dasharray | `238`                                         |
| Days text        | 22px/800 `#fff`                               |
| Label text       | Inter 9px `rgba(255,255,255,0.5)` uppercase   |

---

### Settings Row
```
Display: flex, align-items: center, justify-content: space-between
Icon: 32×32px
Name: Lato 21px/600 #282828
Value: Inter 16px #606060
Chevron: 24×24px, opacity 0.45
```

### Action Row (White)
```
Background: #fff
Border: 1.5px solid #f2f2f2
Border-radius: 12px
Padding: 15px 16px
Label: 15px/500 #282828
Danger label: #e53935
```

---

## Subscription Plans

### Annual — Hero Card
- Dark gradient card with BEST VALUE ribbon (top-right)
- Price displayed as ₹833/mo equivalent (₹10,000/yr billed annually)
- 2 MONTHS FREE badge
- Savings bar showing total savings vs. monthly plan
- Selected state: gold border `#ffd600` + filled gold check circle

### Monthly — Secondary Card
- White card, clean minimal design
- Price: ₹1,000/mo, no long-term commitment
- Selected state: border `#512da8` + background `#f7f6ff` + purple check circle

---

## Screen Architecture

```
app-wrap (481px wide)
├── s-home          ← Default screen (class="screen active")
│   ├── status-bar
│   ├── home-navbar (logo + icons)
│   ├── page-content (scrollable)
│   └── bottom-nav
│
├── s-settings      ← Settings screen
│   ├── app-header (status-bar + navbar, always visible)
│   ├── p-settings  ← Default panel (active)
│   ├── p-manage    ← Manage Subscription panel
│   └── p-plans     ← Choose Your Plan panel
│
└── s-account       ← Account Details screen
```

### Navigation API

```javascript
goTo(screenId, panelId)          // Switch screen; optionally activate a panel
showPanel(panelId)               // Switch panel within Settings
selectPlan('annual' | 'monthly') // Toggle plan selection + update CTA text
```

### Key Entry Points

| Trigger                       | Destination                        |
|-------------------------------|------------------------------------|
| Gear icon (Home)              | `goTo('s-settings', 'p-settings')` |
| Get Premium button (Home)     | `goTo('s-settings', 'p-plans')`    |
| Profile + Sub card (Settings) | `goTo('s-account')`                |
| Change Plan btn (Manage)      | `showPanel('p-plans')`             |
| Back from inner panels        | `showPanel('p-settings')`          |
| Back from Account Details     | `goTo('s-settings', 'p-settings')` |

---

## Asset Sources

- **Figma assets:** `https://www.figma.com/api/mcp/asset/{uuid}` *(valid ~7 days)*
- **Fonts:** Google Fonts — Lato (400/500/600/700/800), Inter (400/500/600)
