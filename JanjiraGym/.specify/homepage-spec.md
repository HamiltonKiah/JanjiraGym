# Feature Specification: Homepage

**Feature Branch**: `001-homepage`
**Created**: 2026-03-27
**Status**: Draft

---

## User Scenarios & Testing

### User Story 1 — First-Time Visitor Books a Free Class (Priority: P1)

A prospective student lands on the homepage, reads about the gym, and clicks "Book a Free Class" to take the next step.

**Why this priority**: This is the primary conversion goal of the entire website. Every section exists to support this action.

**Independent Test**: Open the homepage, scroll through it, click "Book a Free Class" — the CTA must be visible without scrolling on desktop and mobile.

**Acceptance Scenarios**:

1. **Given** a visitor lands on the homepage, **When** they view the hero section, **Then** they see the primary headline "Train Like a Champion." and a gold "Book a Free Class" CTA button above the fold.
2. **Given** a visitor reads the page, **When** they reach the bottom, **Then** they encounter a second "Book a Free Class" CTA so they never have to scroll back up.
3. **Given** a visitor is on mobile, **When** they load the homepage, **Then** the hero, headline, and CTA are fully visible without horizontal scroll.

---

### User Story 2 — Visitor Learns About the Gym's Lineage (Priority: P2)

A prospective student wants to know what makes Janjira different from other gyms before committing to a class.

**Why this priority**: Lineage and credibility are the primary differentiators. If a visitor doesn't understand who Saekson Janjira and David Krapes are, the "Book a Free Class" CTA loses its power.

**Independent Test**: The about/lineage section can be read standalone and answers: who founded this, why it matters, and what arts are taught.

**Acceptance Scenarios**:

1. **Given** a visitor scrolls past the hero, **When** they reach the about section, **Then** they see mention of Saekson Janjira, David Krapes ("Trainer of Champions"), 40+ years of coaching, and the arts taught (Muay Thai, kickboxing, American boxing, Kaihewalu Lua).
2. **Given** a visitor reads the about section, **When** finished, **Then** the tagline "Forty years of champions. Your turn." or similar from the tagline library is present.

---

### User Story 3 — Visitor Sees What Classes Are Offered (Priority: P3)

A visitor wants to know if Janjira has something for them specifically — whether they're a beginner, a parent of a child, or a competitive fighter.

**Why this priority**: Removes the barrier of "is this gym for someone like me?" Inclusive messaging converts curious visitors into booked students.

**Independent Test**: The classes section can be read independently and answers what is offered and who it's for.

**Acceptance Scenarios**:

1. **Given** a visitor reaches the classes section, **When** viewing, **Then** they see at minimum: Muay Thai, Kids & Teens, and one other program (kickboxing or boxing).
2. **Given** a visitor is a parent, **When** they scan the classes section, **Then** kids and teen classes are clearly visible and welcoming.
3. **Given** a visitor is a complete beginner, **When** they read the classes section, **Then** no prior experience is required per the copy.

---

### User Story 4 — Visitor Sees Social Proof (Priority: P4)

A visitor wants reassurance from others before booking. Testimonials or credentials provide that trust signal.

**Why this priority**: Supports conversion but can be added after P1–P3 are solid.

**Independent Test**: A social proof section is present with at least a coach credential or student quote.

**Acceptance Scenarios**:

1. **Given** a visitor reaches the social proof section, **When** reading, **Then** they see at least one of: a coach credential, a champion title, or a student testimonial.

---

### Edge Cases

- What happens if the "Book a Free Class" link has no destination yet? — Use `href="#contact"` as a placeholder pointing to the contact/booking form section.
- What if images are slow to load? — Hero section must not collapse or lose layout when images are absent; use CSS background colors as fallback.
- What if the user is on a very small screen (320px)? — Typography must scale down gracefully; no overflow or clipped text.

---

## Requirements

### Functional Requirements

- **FR-001**: Page MUST include a sticky navigation bar with links to: Home, About, Classes, Contact.
- **FR-002**: Hero section MUST display the primary tagline "Train Like a Champion." in Playfair Display 900 and a gold "Book a Free Class" CTA button.
- **FR-003**: About section MUST name Saekson Janjira and David Krapes and reference the 40+ year coaching lineage.
- **FR-004**: Classes section MUST list at minimum: Muay Thai, Kids & Teens, and one additional program.
- **FR-005**: Page MUST include a second "Book a Free Class" CTA at the bottom (footer or closing section).
- **FR-006**: Navigation MUST be mobile-responsive (hamburger menu or equivalent on small screens).
- **FR-007**: All fonts MUST be loaded from Google Fonts: Playfair Display, DM Sans, DM Mono.
- **FR-008**: Page MUST use Ring Black `#0A0A08` as the dominant background (70%+).
- **FR-009**: All primary CTAs MUST use Champion Gold `#C9A84C` background with dark text.
- **FR-010**: Page MUST pass WCAG AA contrast requirements for all text.

### Key Entities

- **Hero Section**: Full-viewport section with headline, subheadline, and primary CTA.
- **About/Lineage Section**: Narrative block covering gym origin, coaches, and arts taught.
- **Classes Section**: Card grid showing programs offered with brief descriptions and who they're for.
- **Social Proof Section**: Coach credentials, champion titles, or student testimonials.
- **Contact/Booking Section**: Form or link to book a free first class.
- **Navigation**: Sticky top bar with logo and section links.
- **Footer**: Gym name, copyright, and secondary CTA.

---

## Success Criteria

- **SC-001**: "Book a Free Class" CTA is visible above the fold on desktop (1280px) and mobile (375px) without scrolling.
- **SC-002**: Page loads in under 3 seconds on a standard connection with no unoptimized images blocking render.
- **SC-003**: All brand colors and fonts match the constitution exactly — no deviation.
- **SC-004**: Page is fully readable and functional at 320px, 375px, 768px, and 1280px viewport widths.
- **SC-005**: Saekson Janjira and David Krapes are named on the page.

---

## Assumptions

- No CMS or backend — this is a static HTML/CSS/JS page.
- "Book a Free Class" links to a contact form section on the same page (no external booking system yet).
- No real photography available yet — hero will use a dark gradient/color background as placeholder.
- Google Fonts will be loaded via CDN link in `<head>`.
- The existing `index.html`, `css/style.css`, and `js/main.js` files will be fully rewritten to match this spec and the brand constitution.
