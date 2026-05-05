---
colors:
  primary: "#EF4444"         # Emergency red (urgency, action)
  secondary: "#3B82F6"       # Trust blue (medical, AI)
  success: "#10B981"
  background: "#0B1220"
  surface: "#111827"
  text_primary: "#F9FAFB"
  text_secondary: "#9CA3AF"
  border: "#1F2937"

typography:
  fontFamily: "Inter, sans-serif"
  headingWeight: 700
  bodyWeight: 400
  scale:
    h1: 44
    h2: 32
    h3: 22
    body: 16
    small: 14

spacing:
  xs: 4
  sm: 8
  md: 16
  lg: 24
  xl: 40
  xxl: 64

radius:
  sm: 6
  md: 10
  lg: 16

shadows:
  soft: "0 10px 30px rgba(0,0,0,0.25)"
  glow: "0 0 30px rgba(239,68,68,0.4)"
---

# NeuRoute Landing Page Design System

## Core Principle
This is a **life-critical product**.

Design must communicate:
- urgency
- trust
- clarity

Every element should reduce hesitation and speed up action.

---

## Messaging Hierarchy

1. Problem → People die due to delay
2. Solution → AI matches instantly
3. Outcome → Faster response = saved lives

---

## Hero Section

### Goal
Immediate emotional + logical impact

### Rules
- Strong emotional headline
- Clear supporting line (max 2 lines)
- One dominant CTA

### Style
- Highlight urgency words in primary (red)
- Keep background dark for contrast

### CTA
- “Request Emergency Help” must be:
  - above the fold
  - visually dominant
  - always visible on mobile

---

## Buttons

### Primary CTA
- Background: primary (red)
- Text: white
- Radius: md
- Shadow: glow
- Size: large

### Rules
- Only ONE primary action per screen
- No competing CTAs

---

## Sections

### 1. Hero
- Headline + subtext + CTA

### 2. How It Works

#### Structure
3-step horizontal (desktop) / vertical (mobile)

#### Step Component
- Number (01, 02, 03)
- Title
- Short description

#### Rules
- Keep each step under 2 lines
- Use icons if possible

---

### 3. Trust / Context (India Section)

Purpose:
- Build credibility
- Show urgency with real-world context

### Rules
- Use statistics sparingly
- Highlight key number visually
- Keep text short and impactful

---

## Components

### Card
- Background: surface
- Padding: lg
- Radius: lg
- Shadow: soft

### Step Card
- Minimal UI
- Focus on readability
- Optional icon

---

## Color Usage

- Red → emergency actions ONLY
- Blue → AI, trust, system
- Dark background → seriousness

### Rules
- Never overuse red
- Maintain strong contrast
- Avoid bright playful colors

---

## Typography

- Headings: bold, impactful
- Body: concise, readable
- Avoid paragraphs > 2 lines

---

## Layout

- Section padding: xl / xxl
- Centered content
- Max width: 1100px
- Use whitespace generously

---

## UX Rules (Critical)

- No friction before CTA
- No forms before intent
- No distractions

---

## Mobile Behavior

- CTA sticky at bottom
- Stack all sections vertically
- Reduce text length

---

## Conversion Optimization

- Show CTA every 2 sections
- Reinforce urgency repeatedly
- Use action verbs

---

## Do / Don’t

### Do
- Keep messaging sharp and emotional
- Guide user step-by-step
- Make CTA obvious

### Don’t
- Add unnecessary features
- Overload with information
- Use multiple CTAs

---

## AI Instructions

When generating UI:
- Prioritize CTA visibility above all
- Use red only for critical actions
- Keep layout simple and fast-scannable
- Do not introduce new colors or styles

Add DESIGN.md design system
