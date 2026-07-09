# Avora - Adaptive Productivity Web App Specification

## Concept & Vision

Avora is a mindful productivity companion that adapts to how users feel rather than forcing a one-size-fits-all approach. The experience feels like a gentle guide—warm, encouraging, and understanding—rather than a demanding taskmaster. The visual language evokes calm focus with soft pastels, dreamy illustrations, and smooth transitions that never feel rushed or anxiety-inducing.

## Design Language

### Aesthetic Direction
A serene, cloud-inspired aesthetic with soft gradients, rounded shapes, and floating elements. Think "digital sanctuary meets productivity tool"—calming enough for stressed students, professional enough for knowledge workers.

### Color Palette
```css
--bg-primary: #F8F6FF;        /* Soft lavender white */
--bg-secondary: #EDE9FE;       /* Light purple wash */
--surface: #FFFFFF;           /* Pure white cards */
--text-primary: #1E1B4B;      /* Deep indigo */
--text-secondary: #6B7280;     /* Muted gray */
--accent-purple: #A78BFA;     /* Soft purple */
--accent-violet: #8B5CF6;     /* Primary violet */
--accent-pink: #F472B6;       /* Soft pink accent */

/* Mode-specific colors - Vibrant & Distinct */
--survival: #FF6B6B;          /* Coral red - urgent but caring */
--survival-bg: #FFF0F0;
--survival-dark: #E84545;
--recovery: #4ECDC4;           /* Teal - calm and refreshing */
--recovery-bg: #E8FAF8;
--recovery-dark: #2DB5A8;
--focus: #A78BFA;             /* Soft purple - clarity */
--focus-bg: #F3EEFF;
--focus-dark: #8B5CF6;
--momentum: #FFE66D;          /* Bright yellow - energy and optimism */
--momentum-bg: #FFFCEB;
--momentum-dark: #F5C800;

/* Gradients */
--gradient-hero: linear-gradient(135deg, #F8F6FF 0%, #EDE9FE 50%, #FDF2F8 100%);
--gradient-card: linear-gradient(180deg, #FFFFFF 0%, #F8F6FF 100%);
```

### Typography
- **Headings**: Nunito (soft, rounded, very friendly)
- **Body**: Nunito (clean, highly readable)
- **UI Elements**: Nunito (consistent soft look throughout)

### Spatial System
- Base unit: 8px
- Card padding: 32px (4 units)
- Section gaps: 48px (6 units)
- Border radius: 32px for cards, 20px for buttons, 16px for inputs, fully rounded for pills

### Motion Philosophy
- **Entrance**: Fade up with subtle scale (opacity 0→1, translateY 20px→0, 500ms ease-out)
- **Transitions**: Page transitions use 400ms crossfade
- **Processing animation**: Pulsing circles that feel like breathing (2s infinite ease-in-out)
- **Timer**: Smooth countdown with subtle pulse on each second
- **Success states**: Gentle bounce with confetti particles

### Visual Assets
- **Icons**: Phosphor Icons (light weight, rounded style)
- **Illustrations**: Custom SVG clouds with soft gradients, floating decorative elements
- **Decorative**: Subtle dot patterns, soft blob shapes as background accents

## Layout & Structure

### Page Flow
```
Landing → Assessment (8 screens) → Processing → Results → Session → Completion
```

### Landing Page
- Full viewport hero with centered content
- Floating cloud illustrations with subtle parallax
- Four pillars displayed horizontally with icons
- Single prominent CTA at top, secondary at bottom
- Footer with minimal branding

### Assessment Screens
- Centered card layout (max-width: 600px)
- Progress indicator at top (dots or fraction)
- Question prominently displayed
- Four radio-style answer options with hover states
- Back/Next navigation at bottom
- Subtle background animation

### Processing Screen
- Centered pulsing animation
- Checkmark checklist that fills progressively
- No user interaction required
- 2-3 second display time

### Results Screen
- Mode badge with appropriate color
- Mode name and description
- Duration cards showing focus/break/max cycles
- Three personalized tips
- Start Session CTA

### Session Screen
- Fixed header with mode badge, skip cycle button, and end session button
- Task display prominently centered
- Large circular timer as focal point
- Cycle counter
- Pause/Resume control
- Subtle progress ring around timer
- Mode-specific colors throughout

### Completion Screen
- Celebration animation
- Stats summary (cycles, time)
- Encouraging message
- Return to landing CTA

## Features & Interactions

### Assessment
- **8 questions** across 4 dimensions (2 per dimension)
- **Energy**: Mental alertness level
- **Pressure**: Overwhelm from responsibilities
- **Clarity**: Ability to see next steps
- **Progress**: Satisfaction with recent work
- Each answer: A(4), B(3), C(2), D(1)
- Progress saved to localStorage
- Back navigation preserves answers
- Next only enabled when selection made

### Recommendation Engine
Determines mode based on dominant patterns:
- **Survival**: Low Energy + High Pressure
- **Recovery**: Low Energy + Low Pressure
- **Focus**: High Clarity + Medium Energy
- **Momentum**: High Energy + High Clarity

Scoring thresholds:
- Low: average < 2.5
- Medium: average 2.5-3.5
- High: average > 3.5

### Session Timer
- Circular progress ring animation
- Large time display (MM:SS)
- Mode-specific durations:
  - Survival: 15min focus, 10min break, 2 cycles max
  - Recovery: 20min focus, 10min break, 3 cycles max
  - Focus: 30min focus, 5min break, 4 cycles max
  - Momentum: 45min focus, 10min break, 4 cycles max
- Pause freezes timer, shows resume option
- Break starts automatically after focus
- Audio chime on completion (optional, respects browser)
- Cycle counter updates on break start
- End session available anytime

### Break Mode
- Shorter, simpler display
- "Break Time" label
- Time remaining shown
- Auto-transitions back to focus after break
- Can skip break to end session

### Completion
- Confetti animation
- Cycles completed
- Total time worked
- Encouraging message based on mode
- "Take Assessment Tomorrow" CTA

### Local Storage
- Assessment answers preserved
- Current session state preserved
- Can resume interrupted sessions

## Component Inventory

### Button
- **Default**: Purple gradient, white text, subtle shadow
- **Hover**: Slight lift (translateY -2px), enhanced shadow
- **Active**: Press down effect
- **Disabled**: Gray, reduced opacity, no pointer
- **Secondary**: Outlined style, purple border and text

### Card
- White background with gradient
- Soft shadow (0 4px 20px rgba(139, 92, 246, 0.1))
- 16px border radius
- 32px internal padding

### Progress Indicator
- Dot style: filled circles for complete, ring for current, empty for future
- Text style: "2/8" fraction display
- Subtle purple color scheme

### Radio Option
- Custom styled (hidden native input)
- Circle outline default, filled when selected
- Purple accent on selection
- Label clickable
- Subtle background on hover
- Full-width clickable area

### Timer Circle
- SVG-based progress ring
- Stroke width: 8px
- Background track in muted purple
- Progress stroke in mode color
- Center contains time text
- Subtle glow effect

### Mode Badge
- Pill shape with mode-specific background color
- White text
- Icon prefix (mode-appropriate)
- Subtle inner shadow for depth

### Floating Cloud
- SVG with gradient fill
- Subtle float animation (translateY ±10px, 4s)
- Various sizes for depth

## Technical Approach

### Stack
- **Framework**: Vanilla HTML/CSS/JavaScript (single file for portability)
- **Styling**: CSS with custom properties
- **State Management**: JavaScript object with localStorage persistence
- **Animations**: CSS keyframes and transitions

### Architecture
```
State Management:
├── currentScreen (landing|assessment|processing|results|session|completion)
├── assessmentStep (0-7)
├── answers (object with 8 answers)
├── currentMode (object with mode details)
├── session (active session state)
└── settings (preferences)

Screens rendered via JavaScript, CSS handles transitions
```

### Key Implementation Details
- All screens in single HTML file with screen management
- CSS handles all animations (no JS animation libraries)
- localStorage for persistence between sessions
- No external dependencies except Google Fonts and Phosphor Icons CDN
- Keyboard accessible (tab navigation, enter to select)
- Responsive: max-width containers, flexible grids

### Accessibility
- Semantic HTML throughout
- ARIA labels on interactive elements
- Focus states visible
- Color contrast meets WCAG AA
- Reduced motion media query respected
