# AI Planet Hunter - Design Guidelines

## Design Approach
**Hybrid Approach:** Combining scientific data visualization best practices with an immersive space exploration aesthetic. Drawing inspiration from NASA's visual language, observatory interfaces, and modern data platforms like Observable and Plotly for chart design.

## Core Design Principles
- **Cosmic Minimalism:** Clean interfaces with strategic use of space imagery and astronomical elements
- **Data Clarity:** Information hierarchy that makes complex exoplanet data accessible
- **Interactive Discovery:** Engaging animations and visualizations that educate while they analyze
- **Scientific Credibility:** Professional aesthetic befitting NASA-grade data analysis

## Color Palette

### Dark Mode (Primary)
- **Background Deep Space:** 12 12% 8% (primary background)
- **Surface Nebula:** 220 15% 12% (cards, containers)
- **Border Constellation:** 220 15% 20% (borders, dividers)
- **Text Stellar:** 220 10% 90% (primary text)
- **Text Orbit:** 220 8% 65% (secondary text)

### Accent Colors
- **Primary Cosmic Blue:** 200 100% 50% (primary actions, confirmed planets)
- **Alert Red Dwarf:** 0 84% 60% (false positives, errors)
- **Success Green Nebula:** 142 76% 45% (success states)
- **Warning Supernova:** 45 93% 58% (warnings, candidates)
- **Info Celestial:** 200 90% 65% (informational elements)

### Data Visualization Palette
- **Chart Primary:** 200 100% 50%
- **Chart Secondary:** 280 70% 60%
- **Chart Tertiary:** 160 60% 50%
- **Chart Gradient Start:** 200 100% 50%
- **Chart Gradient End:** 280 70% 60%

## Typography
- **Primary Font:** 'Inter' for UI elements and body text
- **Display Font:** 'Space Grotesk' for headlines and data visualization labels
- **Monospace Font:** 'JetBrains Mono' for numerical data and parameters

### Type Scale
- Hero Display: 4xl to 6xl, bold
- Section Headers: 2xl to 3xl, semibold
- Card Titles: xl, semibold
- Body Text: base, regular
- Captions/Labels: sm, medium
- Data Values: lg to xl, mono, medium

## Layout System
**Spacing Units:** Consistent use of Tailwind spacing with 4, 6, 8, 12, 16, 20, 24, 32 units for rhythmic layouts

### Grid Structure
- **Container Max Width:** max-w-7xl for main content
- **Dashboard Grid:** 12-column responsive grid
- **Card Layouts:** 2-3 columns on desktop, single column mobile
- **Chart Areas:** Full-width sections with internal padding

## Component Library

### Navigation
- **Top Navigation Bar:** Sticky header with logo, main nav links, and user actions
- **Logo:** "AI Planet Hunter" with small planet icon
- **Navigation Links:** Dashboard, Predict, History, Dataset Explorer, About
- **Dark background with subtle border-bottom**

### Hero Section (Landing Page)
- **Layout:** Split hero - left side content, right side animated star field or telescope imagery
- **Headline:** Large, bold "Discover Exoplanets with AI"
- **Subheadline:** Brief description of the application's purpose
- **CTA Buttons:** "Start Prediction" (primary) and "Explore Dataset" (outline)
- **Animated Background:** Subtle particle system or star field using canvas/WebGL
- **Height:** 85vh with content vertically centered

### Prediction Interface
- **Two-Column Layout:** Input form (left), results/animation (right)
- **Input Cards:** Individual cards for each parameter with labels, inputs, and help text
- **Parameter Inputs:** Number inputs with step controls, validation indicators
- **Predict Button:** Full-width, prominent with loading state
- **Results Display:** Large prediction result with color-coded status (blue for CONFIRMED, red for FALSE POSITIVE)
- **Orbital Animation:** Enhanced version of existing animation - larger, with glow effects and orbital trail

### Dashboard/Statistics Section
- **Grid Layout:** 4 stat cards across (2 on tablet, 1 on mobile)
- **Stat Cards:** Total predictions, confirmed planets, false positives, accuracy rate
- **Chart Section:** Full-width area with tabbed chart views
- **Chart Types:** 
  - Distribution histograms for each feature
  - Scatter plots showing feature correlations
  - Pie chart for disposition breakdown
  - Time-series if applicable

### History Component
- **Table Layout:** Responsive table showing past predictions
- **Columns:** Timestamp, Parameters (collapsed), Prediction, Confidence
- **Row Actions:** View details, export data
- **Pagination:** Bottom-aligned with page numbers
- **Filters:** Top bar with search and filter dropdowns

### Dataset Explorer
- **Interactive Table:** Sortable, filterable table of NASA Kepler data
- **Search Bar:** Prominent search with real-time filtering
- **Column Toggles:** Show/hide columns for customization
- **Export Option:** Download filtered dataset as CSV

### Cards
- **Base Card:** Dark surface with subtle border, rounded-lg corners
- **Hover State:** Slight border glow and subtle lift (translate-y)
- **Chart Cards:** Extra padding, title header with optional action menu
- **Stat Cards:** Large numerical value, label, and optional trend indicator

### Buttons
- **Primary:** Cosmic blue background, white text, subtle shadow
- **Outline:** Transparent with blue border, blue text
- **Ghost:** Minimal, text only with hover background
- **Sizes:** sm, base, lg with appropriate padding

### Forms
- **Input Fields:** Dark background with light border, focus ring in cosmic blue
- **Labels:** Small, medium weight, positioned above inputs
- **Help Text:** Tiny, muted text below inputs
- **Error States:** Red border with error message
- **Number Inputs:** Include step controls and validation

## Animations & Interactions
- **Page Transitions:** Subtle fade-in on route changes
- **Orbital Animation:** Smooth rotation with glow effects for confirmed planets
- **Chart Animations:** Staggered entrance animations for bars/lines
- **Loading States:** Cosmic-themed spinner or pulsing planet
- **Hover Effects:** Minimal - subtle brightness/scale changes
- **Prediction Processing:** Progress indicator with "Analyzing stellar data..." message

## Data Visualization Guidelines
- **Chart Colors:** Use the data visualization palette with good contrast
- **Grid Lines:** Subtle, low opacity (10-15%)
- **Axis Labels:** Clear, readable with adequate spacing
- **Tooltips:** Dark cards with white text, showing detailed data on hover
- **Legends:** Positioned top-right or bottom, clear color indicators
- **Responsive:** Charts scale appropriately on all devices

## Images & Iconography
- **Icons:** Use Lucide React icons throughout - telescope, planet, star, chart-bar, history, etc.
- **Hero Background:** Abstract space imagery or star field (optional overlay)
- **No large hero image needed** - focus on the prediction interface and animation
- **Decorative Elements:** Subtle constellation patterns as SVG overlays in empty spaces

## Responsive Behavior
- **Mobile:** Single column layouts, collapsible navigation, simplified charts
- **Tablet:** 2-column grids, full chart visibility
- **Desktop:** Full multi-column layouts, side-by-side comparisons

## Accessibility
- **Consistent dark mode** throughout (no light mode toggle needed)
- **Form inputs:** High contrast labels and error states
- **Focus indicators:** Clear blue rings on interactive elements
- **Color contrast:** Minimum 4.5:1 for text
- **ARIA labels:** Proper labeling for charts and interactive elements

This design creates a professional, engaging exoplanet detection platform that balances scientific credibility with an accessible, visually appealing interface worthy of NASA-grade astronomical data.