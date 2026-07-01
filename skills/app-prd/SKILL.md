---
name: app-prd
description: "Generate a comprehensive Product Requirements Document (PRD) for a new application. Use when starting a new project from scratch, designing an app, or when asked to create an app PRD. Triggers on: create app prd, design this app, plan this application, spec out this app, build me an app."
---

# App PRD Generator

Create comprehensive Product Requirements Documents for new applications that are clear, actionable, and suitable for implementation from scratch.

---

## The Job

1. Receive an app description from the user
2. Conduct a discovery interview (3-4 rounds of questions)
3. Generate a structured full-app PRD based on answers
4. Save to `PRD.md`

**Important:** Do NOT start implementing. Just create the PRD.

---

## Step 1: Discovery Interview

The goal is to understand the full scope of the application. Conduct 2-3 rounds of clarifying questions, organized by topic. Each round should have 4-6 questions max.

### Round 1: Core Concept & Users

Focus on understanding the big picture:

- **Problem/Value:** What problem does this app solve? Why would someone use it?
- **Target Users:** Who are the primary users? Any secondary user types?
- **Core Workflow:** What is the main thing users will do in this app?
- **Existing Solutions:** Is this replacing something? Integrating with other tools?

### Round 2: Features & Functionality

Drill into each major feature mentioned:

- **Feature Prioritization:** Which features are must-have for v1 vs nice-to-have?
- **Feature Details:** How should [specific feature] work? Walk through the user flow.
- **Data & State:** What data needs to be stored? What are the key entities?
- **Integrations:** What external services or APIs are needed?

### Round 3: Technical & UX Considerations

- **Platform:** Web app? Mobile? Desktop? All?
- **Auth & Users:** Single user? Multi-user? Authentication needed?
- **Offline/Real-time:** Any offline requirements? Real-time updates?
- **AI/LLM Usage:** How should AI be used? What should it automate vs assist with?

### Format Questions Like This:

```
**Round 1: Core Concept**

1. Who is the primary user of this app?
   A. Just me / personal use
   B. My household / family
   C. A team or small group
   D. Public users / customers

2. What's the MVP scope you're targeting?
   A. Bare minimum to be useful (1-2 core features)
   B. Functional but basic (3-4 features)
   C. Full-featured v1 (all described features)
   D. Let's discuss and prioritize together

3. For the receipt scanning feature, what level of accuracy is needed?
   A. Best effort - I'll review and correct mistakes
   B. High accuracy - should rarely need corrections
   C. Perfect - must be 100% accurate before saving

4. How should the voice/chat interface work?
   A. Text chat only (simpler)
   B. Voice input with text responses
   C. Full voice conversation (voice in, voice out)
   D. Both text and voice options
```

This lets users respond with "1B, 2B, 3A, 4D" for quick iteration.

**Adapt questions based on the specific app.** The examples above are illustrative—tailor your questions to the features and concepts the user described.

---

## Step 2: PRD Structure for Full Applications

Generate the PRD with these sections:

### 1. Executive Summary

2-3 paragraph overview of:

- What the app does and the problem it solves
- Who it's for
- Key differentiating features

### 2. Goals & Success Metrics

What does success look like?

- Primary goals (bullet list)
- Measurable success criteria
- What's explicitly NOT a goal

### 3. User Personas

For each user type:

- **Name/Role:** e.g., "Home Cook" or "Household Manager"
- **Description:** Who they are, their context
- **Primary Needs:** What they need from this app
- **Pain Points:** What frustrates them about current solutions

### 4. Feature Overview

High-level list of all major features, organized into logical groups/modules. For each feature:

- Brief description (1-2 sentences)
- Priority: **P0** (MVP), **P1** (Fast Follow), **P2** (Future)

Example:

```markdown
### Inventory Management (P0 - MVP)

- **View Inventory:** See all items organized by location (fridge/freezer/pantry)
- **Add/Edit Items:** Manually add or edit inventory items
- **Receipt Scanning:** Upload receipt photo to auto-add items

### Meal Planning (P1 - Fast Follow)

- **Weekly Calendar:** Drag-and-drop meal assignments
- **Portion Tracking:** Track cooked meal portions and assignments
```

### 5. Detailed Feature Specifications

For each P0 (MVP) feature, provide detailed specs:

#### Feature: [Feature Name]

**Overview:** What this feature does and why.

**User Stories:**

```markdown
### {NNN}-{XX}: [Title]

**Description:** As a [user], I want [feature] so that [benefit].

**Acceptance Criteria:**

- [ ] Specific verifiable criterion
- [ ] Another criterion
- [ ] Typecheck/lint passes
- [ ] **[UI stories only]** Verify in browser using agent-browser skill

**Note:** Story IDs use `{NNN}-{XX}` format where NNN is the sprint number (e.g., `010-01`, `020-03`).
```

**Functional Requirements:**

- FR-X.1: The system must...
- FR-X.2: When user does X, the system must...

**UI/UX Notes:** (if applicable)

- Key screens or components
- Important interactions
- Reference to similar patterns

---

### 6. Data Model

Describe the core entities and their relationships:

```markdown
### Entities

**InventoryItem**

- id: string (uuid)
- name: string
- location: 'fridge' | 'freezer' | 'pantry'
- quantity: number
- unit: string
- purchaseDate: date
- expiryDate: date (optional)
- category: string

**Recipe**

- id: string (uuid)
- name: string
- ingredients: IngredientRequirement[]
- ...
```

Include a simple relationship diagram if helpful (can be text-based).

### 7. Technical Architecture

High-level technical decisions:

- **Frontend:** Framework, key libraries
- **Backend:** API approach, database
- **AI/LLM Integration:** How AI is used, which operations
- **External Integrations:** Third-party APIs, services
- **Authentication:** Auth approach (if any)

Keep this high-level—enough to guide implementation, not a full technical design doc.

### 8. User Flows

For critical user journeys, describe the step-by-step flow:

```markdown
### Flow: Scan Receipt and Update Inventory

1. User opens app and taps "Scan Receipt"
2. User takes photo or uploads image
3. System processes image with AI, extracts items
4. User sees preview: list of detected items with quantities and estimated expiry
5. User can edit/remove items or adjust expiry dates
6. User taps "Add to Inventory"
7. System updates inventory, shows confirmation
8. User returns to inventory view with new items highlighted
```

### 9. MVP Scope & Phasing

Clearly define what's in v1 and what comes later:

**Phase 1: MVP**

- Feature A
- Feature B
- Feature C (basic version)

**Phase 2: Fast Follow**

- Feature C (full version)
- Feature D

**Phase 3: Future**

- Feature E
- Feature F

### 10. Non-Goals & Out of Scope

What this app will NOT do, at least for now. Critical for managing scope creep.

### 11. Open Questions & Assumptions

- Questions that still need answers
- Assumptions made in this PRD
- Areas needing user feedback or testing

---

## Writing Guidelines

The PRD reader may be a junior developer or AI agent. Therefore:

- Be explicit and unambiguous
- Avoid jargon or explain it
- Provide enough detail to understand purpose and core logic
- Number requirements for easy reference (FR-1.1, FR-2.3, etc.)
- Use concrete examples where helpful
- For AI-powered features, be specific about what the AI should do vs. what's rule-based

---

## Output

- **Format:** Markdown (`PRD.md`)

---

## Example PRD

```markdown
# PRD: FreshTrack - Kitchen Inventory Manager

## Overview

FreshTrack is a household kitchen inventory app that tracks food in the fridge, freezer, and pantry. It helps reduce food waste by surfacing items about to expire, integrates with recipes to auto-deduct ingredients, and supports quick entry via receipt photos or voice.

**Target Users:** Home cooks managing a household kitchen.

**Core Problem:** Food gets forgotten, expires, and is wasted. Users don't know what they have or what's going bad.

## Goals

- Track all kitchen inventory with expiry awareness
- Reduce food waste by surfacing items to use first
- Make inventory updates fast (receipt scan, voice, quick-add)
- Connect inventory to meal planning and recipes

## Feature Areas

---

## Feature Area: Inventory Management

### Overview

Core CRUD for tracking items across fridge, freezer, and pantry locations.

### User Stories

#### 010-01: View inventory by location

**Description:** As a user, I want to see what's in each location so I know what I have.

**Acceptance Criteria:**

- [ ] Tab navigation: Fridge | Freezer | Pantry
- [ ] Each item shows: name, quantity, days until expiry (or "X days ago" for purchase date)
- [ ] Items sorted by expiry (soonest first)
- [ ] Verify in browser

#### 010-02: Add item manually

**Description:** As a user, I want to quickly add an item so I can keep inventory current.

**Acceptance Criteria:**

- [ ] Quick-add form: name (autocomplete), quantity, location, expiry (optional)
- [ ] Smart defaults: suggest expiry based on item type
- [ ] Verify in browser

#### 010-03: Edit/delete item

**Description:** As a user, I want to correct mistakes or remove items I've used.

**Acceptance Criteria:**

- [ ] Tap item to edit inline
- [ ] Swipe or button to delete with confirmation
- [ ] Verify in browser

---

## Feature Area: Receipt Scanning

### Overview

Upload receipt photos to bulk-add purchased items.

### User Stories

#### 020-01: Scan receipt and preview items

**Description:** As a user, I want to photograph a receipt and have items auto-detected so I don't type everything.

**Acceptance Criteria:**

- [ ] Upload photo → show "Processing..." state
- [ ] Display extracted items with editable fields: name, qty, suggested expiry
- [ ] User can add/remove/edit items before confirming
- [ ] Confirm button adds all items to inventory
- [ ] Verify in browser

---

## Feature Area: Voice/Chat Interface

### Overview

Natural language interface for quick updates and queries.

### User Stories

#### 030-01: Update inventory via voice/chat

**Description:** As a user, I want to say "moved the chicken to the freezer" and have it update automatically.

**Acceptance Criteria:**

- [ ] Text input + microphone button
- [ ] Parses intent: add, remove, move, update quantity
- [ ] Shows confirmation of action taken
- [ ] Handles ambiguity: "Which chicken? You have 2 items matching."

#### 030-02: Query inventory via voice/chat

**Description:** As a user, I want to ask "how much milk do I have?" and get an answer.

**Acceptance Criteria:**

- [ ] Returns quantity and location
- [ ] Handles "do I have X?" → yes/no + details

---

## Functional Requirements

### Inventory

- FR-1: Store items with: name, quantity, unit, location (fridge/freezer/pantry), expiryDate, purchaseDate
- FR-2: Auto-suggest expiry based on item category (configurable defaults)
- FR-3: Support search/filter by name, location, expiry status

### Receipt Processing

- FR-4: Accept image upload (jpg, png, heic)
- FR-5: Extract line items via LLM vision
- FR-6: Match items to known categories for expiry suggestions

### Voice/Chat

- FR-7: Parse natural language commands for inventory CRUD
- FR-8: Parse natural language queries for inventory lookups
- FR-9: Maintain conversation context within session

## Non-Goals (MVP)

- Recipe integration (Phase 2)
- Meal planning and portion tracking (Phase 2)
- Grocery list with deal-finding (Phase 2)
- Multi-user/household sharing (Phase 2)
- Barcode scanning (Phase 2)

## Data Model

Item {
id, name, quantity, unit,
location: 'fridge' | 'freezer' | 'pantry',
expiryDate?, purchaseDate,
category?
}

Category {
id, name, defaultExpiryDays
}

## UI/UX Requirements

- **Primary navigation:** Bottom tabs (Inventory, Scan, Chat)
- **Inventory view:** Segmented control for location, list view with swipe actions
- **Expiry indicators:** Green (>7 days), Yellow (3-7 days), Red (<3 days), Gray (no expiry)
- **Mobile-first:** Designed for phone use in kitchen

## Technical Considerations

- **Platform:** Web app (PWA for mobile install)
- **Auth:** Simple email/password or magic link
- **LLM Integration:** Vision model for receipts, language model for chat
- **Stack:** [Defer to implementation]

## Success Metrics

- User can add 10 items via receipt in under 60 seconds
- Voice command success rate > 80%
- User opens app at least 2x/week

## Open Questions

- Should we support multiple units per item (e.g., "2 lbs" vs "1 package")?
- How to handle items with no clear expiry (condiments, spices)?
- Should location changes preserve or reset expiry estimates?

## Future Considerations (Post-MVP)

- Recipe integration with auto-deduct
- Meal planning calendar with portion tracking
- Grocery list with deal-finding agent
- Household sharing with multiple users
- Cooked meal tracking (leftovers)
```

---

## Checklist

Before saving the PRD:

- [ ] Conducted 2-3 rounds of clarifying questions with lettered options
- [ ] Incorporated all user answers into the PRD
- [ ] Feature overview shows clear P0/P1/P2 prioritization
- [ ] MVP scope is explicitly defined and reasonable
- [ ] P0 features have detailed user stories and functional requirements
- [ ] Data model covers core entities and relationships
- [ ] Key user flows are documented step-by-step
- [ ] Non-goals section defines clear boundaries
- [ ] Open questions capture unresolved decisions
- [ ] Saved to `PRD.md`
