# SEVEN SEALS — MANUAL NOTION BUILD
## Step-by-Step for Human Execution

---

## STEP 1: Create Seals Database (5 min)

On "The Seven Seals" page:
1. Type `/database` → select "Database - Inline"
2. Name it: **Seals**
3. Add properties:
   - Name (title) — already exists
   - Number (number)
   - Theme (text)
   - Location (text)
   - Color (text)
   - Status (select: Not Started, In Progress, Complete)

4. Add 7 records:

| Name | Number | Theme | Location | Color |
|------|--------|-------|----------|-------|
| The Grimoire | 1 | Infrastructure | The Threshold | #F5A623 |
| The Laboratory | 2 | PM Methodology | The Workshop | #4A4A4A |
| The Forge | 3 | Etsy Optimization | The Marketplace | #50E3C2 |
| The Herald | 4 | Social Media | The Plaza | #FF6B6B |
| The Campaign | 5 | Paid Advertising | The Warroom | #D0021B |
| The Oracle | 6 | Analytics | The Observatory | #4A90E2 |
| The Citadel | 7 | Website & Mastery | The Citadel | #F8E71C |

5. Change view to **Gallery**
6. Upload cover images from `04_Icons/Notion/Covers/cover-seal-*.svg`

---

## STEP 2: Create Gates Database (10 min)

1. Below Seals, type `/database` → "Database - Inline"
2. Name it: **Gates**
3. Add properties:
   - Name (title)
   - Gate ID (text) — e.g., "I.1"
   - Seal (relation → Seals)
   - Status (select: Locked, Available, In Progress, Complete)
   - Time Est (text)
   - Time Actual (number)

4. Add 49 records (7 per Seal):

**Seal I Gates:**
| Name | Gate ID | Time Est |
|------|---------|----------|
| The Threshold | I.1 | 4-5 hrs |
| The Desk | I.2 | 4-5 hrs |
| The Shelf | I.3 | 4-5 hrs |
| The Ledger | I.4 | 5-6 hrs |
| The Calendar | I.5 | 4-5 hrs |
| The Archive | I.6 | 5-6 hrs |
| The Integration | I.7 | 5-6 hrs |

**Seal II Gates:**
| Name | Gate ID | Time Est |
|------|---------|----------|
| The Intake | II.1 | 4-5 hrs |
| The Blueprint | II.2 | 5-6 hrs |
| The Board | II.3 | 4-5 hrs |
| The Sprint | II.4 | 5-6 hrs |
| The Standup | II.5 | 4-5 hrs |
| The Retro | II.6 | 4-5 hrs |
| The Handoff | II.7 | 4-5 hrs |

**Seal III Gates:**
| Name | Gate ID | Time Est |
|------|---------|----------|
| The Storefront | III.1 | 5-6 hrs |
| The Listing | III.2 | 5-6 hrs |
| The Lens | III.3 | 6-7 hrs |
| The Tag | III.4 | 5-6 hrs |
| The Price | III.5 | 5-6 hrs |
| The Review | III.6 | 4-5 hrs |
| The Polish | III.7 | 5-6 hrs |

**Seal IV Gates:**
| Name | Gate ID | Time Est |
|------|---------|----------|
| The Platform | IV.1 | 4-5 hrs |
| The Voice | IV.2 | 4-5 hrs |
| The Calendar | IV.3 | 5-6 hrs |
| The Post | IV.4 | 5-6 hrs |
| The Engage | IV.5 | 5-6 hrs |
| The Funnel | IV.6 | 5-6 hrs |
| The Measure | IV.7 | 5-6 hrs |

**Seal V Gates:**
| Name | Gate ID | Time Est |
|------|---------|----------|
| The Brief | V.1 | 4-5 hrs |
| The Audience | V.2 | 5-6 hrs |
| The Creative | V.3 | 5-6 hrs |
| The Budget | V.4 | 4-5 hrs |
| The Launch | V.5 | 5-6 hrs |
| The Monitor | V.6 | 5-6 hrs |
| The Optimize | V.7 | 5-6 hrs |

**Seal VI Gates:**
| Name | Gate ID | Time Est |
|------|---------|----------|
| The Dashboard | VI.1 | 5-6 hrs |
| The Metric | VI.2 | 4-5 hrs |
| The Funnel | VI.3 | 5-6 hrs |
| The Attribution | VI.4 | 5-6 hrs |
| The Insight | VI.5 | 4-5 hrs |
| The Hypothesis | VI.6 | 5-6 hrs |
| The Report | VI.7 | 5-6 hrs |

**Seal VII Gates:**
| Name | Gate ID | Time Est |
|------|---------|----------|
| The Strategy | VII.1 | 5-6 hrs |
| The Commission | VII.2 | 4-5 hrs |
| The Build | VII.3 | 6-8 hrs |
| The Landing | VII.4 | 6-8 hrs |
| The Test | VII.5 | 5-6 hrs |
| The Launch | VII.6 | 5-6 hrs |
| The Mastery | VII.7 | 6-8 hrs |

5. Link each gate to its Seal via relation
6. Change view to **Gallery**

---

## STEP 3: Create Ranks Database (3 min)

1. Type `/database` → "Database - Inline"
2. Name it: **Ranks**
3. Properties: Name, Order (number), Unlocked After (text)

| Name | Order | Unlocked After |
|------|-------|----------------|
| Spark | 0 | Start |
| Scribe | 1 | Seal I |
| Apprentice | 2 | Seal II |
| Artisan | 3 | Seal III |
| Herald | 4 | Seal IV |
| Strategist | 5 | Seal V |
| Oracle | 6 | Seal VI |
| Guildmaster | 7 | Seal VII |

4. Gallery view, upload `card-rank-*.svg` as covers

---

## STEP 4: Create Badges Database (3 min)

1. Type `/database` → "Database - Inline"
2. Name it: **Badges**
3. Properties: Name, Seal (relation), Description

| Name | Seal | Description |
|------|------|-------------|
| Foundation | The Grimoire | Infrastructure certified |
| Methodology | The Laboratory | PM process certified |
| Commerce | The Forge | Etsy optimization certified |
| Amplification | The Herald | Social media certified |
| Acquisition | The Campaign | Paid advertising certified |
| Insight | The Oracle | Analytics certified |
| Sovereignty | The Citadel | Full mastery certified |

4. Gallery view, upload `card-badge-*.svg` as covers

---

## STEP 5: Add Page Cover (1 min)

1. Hover at top of "The Seven Seals" page
2. Click "Add cover"
3. Upload `cover-quest.svg`

---

## DONE

Total time: ~20-25 min manual work
