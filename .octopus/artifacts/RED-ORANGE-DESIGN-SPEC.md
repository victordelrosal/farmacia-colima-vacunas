# RED-ORANGE AGENT - Design Specification
## Vaccination Appointment Booking Service - UX/UI Design

**Designer:** Red-Orange Agent
**Based on:** Yellow's research brief + market analysis
**Status:** Design complete, ready for development

---

## Design Principles

1. **Clarity over beauty** - Users need to know: what vaccine, when, how much
2. **Mobile-first** - Colima is 74% mobile traffic
3. **Local trust** - Pharmacy branding, official documentation feel
4. **Speed** - Book in <2 minutes, from discovery to confirmation
5. **WhatsApp integration** - One-click confirmation link via WhatsApp

---

## Information Architecture

```
Homepage (Landing Page)
├── Hero Section
├── How It Works (3 steps)
├── Booking Form
│   ├── Patient Info (name, age, email, phone)
│   ├── Vaccine Selection (dropdown with descriptions)
│   ├── Time Selection (calendar + available slots)
│   ├── Contact Preference (Email / WhatsApp / Both)
│   └── Submit Button
├── FAQ Section
│   ├── "What vaccine do I need?"
│   ├── Pricing table
│   ├── "Do you have it in stock?"
│   └── "How do I get proof of vaccination?"
└── Contact Footer (WhatsApp, phone, address)
```

---

## Wireframes (ASCII)

### Wireframe 1: Homepage

```
┌─────────────────────────────────────────────┐
│                    HEADER                   │
│  Farmacia Colima    [WhatsApp icon] Contact │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│            HERO SECTION                     │
│                                             │
│   Tu Vacuna, Tu Tiempo                      │
│   (Your vaccine, your time)                 │
│                                             │
│   Book your vaccination in 30 seconds       │
│   → [BOOK NOW] button                       │
│                                             │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│         HOW IT WORKS (3 Steps)              │
│                                             │
│  1. Select Vaccine  2. Choose Time  3. Done │
│     (Icon)            (Icon)         (Icon)  │
│                                             │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│         BOOKING FORM                        │
│                                             │
│  Name:  [________________]                  │
│  Age:   [__]                                │
│  Email: [________________]                  │
│  Phone: [________________]                  │
│                                             │
│  Vaccine Type: [Dropdown ▼]                 │
│  - Hepatitis A                              │
│  - Influenza                                │
│  - COVID-19                                 │
│  - Routine (Pentavalent)                    │
│  - Other...                                 │
│                                             │
│  Preferred Date: [Calendar picker]          │
│  Available Times:                           │
│  ☐ 10:00 AM  ☐ 2:00 PM  ☐ 5:00 PM         │
│  ☐ 10:30 AM ☐ 2:30 PM  ☐ 5:30 PM          │
│                                             │
│  How should we confirm? ○ Email ○ WhatsApp │
│                                             │
│              [BOOK APPOINTMENT]             │
│                                             │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│          FAQ & PRICING                      │
│                                             │
│  Q: What vaccine do I need?                 │
│  A: [Collapsible answer] + travel wizard    │
│                                             │
│  Q: Are vaccines in stock?                  │
│  A: Yes, all our vaccines are updated daily │
│                                             │
│  Pricing:                                   │
│  Hepatitis A:  $15 USD                      │
│  Influenza:    FREE (government covered)    │
│  ...                                        │
│                                             │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│              FOOTER                         │
│  📍 Address | 📞 Phone | 💬 WhatsApp       │
│         © 2026 Farmacia Colima              │
└─────────────────────────────────────────────┘
```

### Wireframe 2: Confirmation Page

```
┌─────────────────────────────────────────────┐
│              CONFIRMATION                   │
│                                             │
│  ✓ Appointment Booked!                      │
│                                             │
│  Appointment Details:                       │
│  ├─ Date: March 15, 2026                    │
│  ├─ Time: 2:00 PM                           │
│  ├─ Vaccine: Hepatitis A                    │
│  ├─ Price: $15 USD                          │
│  └─ Booking Reference: #FC20260315-001      │
│                                             │
│  We'll send a reminder to:                  │
│  📧 [email@example.com]                     │
│  💬 [WhatsApp confirmation link]            │
│                                             │
│  [DOWNLOAD PROOF] [SHARE VIA WHATSAPP]     │
│                                             │
│  Questions? Contact us:                     │
│  WhatsApp: +52-314-XXXX-XXXX                │
│                                             │
└─────────────────────────────────────────────┘
```

---

## Color Palette & Typography

### Colors
- **Primary (Trust/Healthcare):** Teal (#0D9488)
- **Secondary (Action):** Orange (#F97316) - local, energetic
- **Neutral (Text):** Dark Gray (#1F2937)
- **Background:** Off-white (#F9FAFB)
- **Success/Confirmation:** Green (#10B981)
- **Error/Alert:** Red (#EF4444)

### Typography
- **Headlines (H1, H2):** Poppins Bold, 32-48px (Spanish has longer words)
- **Body text:** Inter Regular, 14-16px
- **Form labels:** Inter Medium, 14px
- **Captions:** Inter Regular, 12px, gray

**Rationale:** Clean, modern fonts that load fast. Sans-serif for web readability.

---

## Form Design Decisions

### 1. Vaccine Selection
**Decision:** Dropdown (not radio buttons)
**Rationale:** Yellow's research shows 15-20 vaccine types. Dropdown saves vertical space on mobile.
**Content:** Each option includes vaccine name + description (e.g., "Hepatitis A - Recommended for travelers")

### 2. Time Selection
**Decision:** Calendar + time slot grid (not free-text input)
**Rationale:** Ensures booked times don't overlap. Shows pharmacy's real availability.
**Pharmacy control:** Admin can block times daily (manual CSV for MVP)

### 3. Contact Preference
**Decision:** Checkbox for Email AND WhatsApp (not either/or)
**Rationale:** Yellow's research: WhatsApp = 87% open rate. Email = backup + formal record.
**Flow:** Default = both. User can uncheck email if WhatsApp-only preferred.

### 4. Phone Number Input
**Decision:** Include country code selector (+52 Mexico)
**Rationale:** Tourists may book with international numbers. WhatsApp works globally.

---

## Mobile Responsiveness

### Breakpoints
- **Mobile (< 640px):** Single column, full-width form
- **Tablet (640-1024px):** Two-column form (if space permits)
- **Desktop (> 1024px):** Centered container (max-width 800px)

### Touch Targets
- All buttons: minimum 48x48px (easy thumb tap)
- Form inputs: 44px height (iOS standard)
- Dropdown options: 40px height

---

## Accessibility (a11y)

- **Color contrast:** WCAG AA minimum (4.5:1 for text)
- **Focus states:** Clear outline on form inputs (not hidden)
- **Labels:** All inputs have associated `<label>` tags (not just placeholders)
- **Form validation:** Clear error messages, not just red borders
- **Language:** Spanish primary, English fallback; `lang="es"` attribute

---

## Component Specifications

### Button Component
- **Primary button (Book):** Teal background, white text, 16px font, rounded corners
- **Secondary button (Download):** Outline style, teal border
- **Hover state:** Darker teal, slight shadow
- **Disabled state:** Gray, cursor: not-allowed

### Form Input
- **Border:** Light gray (1px), rounded corners (4px)
- **Focus state:** Teal border (2px), no outline (border provides focus indicator)
- **Error state:** Red border, error message below input
- **Placeholder text:** Light gray, 70% opacity

### Card Component (for FAQ answers)
- **Background:** Off-white
- **Border:** Subtle shadow (0 1px 3px rgba(0,0,0,0.1))
- **Padding:** 16px
- **Border-radius:** 8px

---

## User Flow - Happy Path

```
1. User lands on homepage
   ↓ (sees "Book in 30 seconds")
2. Clicks "BOOK NOW"
   ↓ (smoothly scrolls to form)
3. Fills form:
   - Name + Age
   - Email + Phone
   - Vaccine type (dropdown)
   - Preferred date (calendar)
   - Available time (slots)
   - Contact preference (Email/WhatsApp)
   ↓
4. Clicks [BOOK APPOINTMENT]
   ↓
5. Form validates (client-side)
   ↓ (if error → shows red message + focuses input)
6. Submits to backend
   ↓
7. Backend checks vaccine availability
   ↓ (if out of stock → error shown, user picks different vaccine)
8. Confirmation email + WhatsApp link sent
   ↓
9. User sees confirmation page with:
   - Booking reference
   - Appointment details
   - Download proof button
   - Share via WhatsApp option
   ↓
10. User leaves site or books another vaccine

```

---

## User Flow - Error States

### Vaccine Out of Stock
**Trigger:** User selects vaccine, system says it's not available
**Response:**
- Red alert: "Hepatitis A is currently out of stock"
- Suggest alternative: "Try Hepatitis B (same protection)"
- Show when it comes back: "Expected back March 20"

### Time Slot Unavailable
**Trigger:** Two users book simultaneously, slot fills
**Response:**
- Slot disappears from grid
- System suggests nearest available: "How about 2:30 PM?"
- User re-selects time

### Missing Required Fields
**Trigger:** User tries to submit incomplete form
**Response:**
- Field gets red border
- Label shows: "This field is required"
- Focus moves to first error

---

## Copy & Microcopy

| Element | Copy | Tone |
|---|---|---|
| Hero | "Tu Vacuna, Tu Tiempo" | Friendly, empowering |
| CTA | "BOOK APPOINTMENT" | Clear, action-oriented |
| Success | "✓ Appointment Booked!" | Celebratory, reassuring |
| Error | "Oops! We need your age to continue." | Helpful, not blaming |
| FAQ | "What vaccine do I need?" | Addressing real confusion |
| WhatsApp | "Get reminders via WhatsApp" | Optional, convenient |

---

## Loading & Performance States

### Loading State (form submission)
- Button shows spinner: "Booking..."
- Prevents duplicate submissions
- Timeout: 5 seconds (then error: "Connection timed out")

### Offline State
- If user loses internet: "Check your connection"
- Form data is saved to local storage (not lost)
- Retry button to re-submit

---

## Design Handoff to Blue (Maker)

**Blue will build:**
1. HTML semantic structure (form, sections, etc.)
2. Tailwind CSS for responsive styling
3. JavaScript for form validation + date picker + WhatsApp links
4. Supabase integration for data submission

**Figma/Mockups:** Not needed for MVP. Wireframes above + component specs are sufficient.

**Color codes to use:**
```css
Primary: #0D9488 (teal-600)
Secondary: #F97316 (orange-500)
Text: #1F2937 (gray-800)
Background: #F9FAFB (gray-50)
```

**Fonts to load:**
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@600;700&family=Inter:wght@400;500&display=swap" rel="stylesheet">
```

---

## Mobile-First Code Example (for Blue)

```html
<!-- Single column on mobile (default) -->
<form class="w-full md:w-2/3 lg:w-1/2">
  <input class="w-full p-3 md:p-4">
  <button class="w-full md:w-auto">Book Appointment</button>
</form>
```

---

**Design spec completed by:** Red-Orange Agent | Time: ~30 minutes | Ready for implementation

