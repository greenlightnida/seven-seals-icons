# PROMPT FOR BROWSER CLAUDE — NOTION BUILD

Copy everything below this line and paste it to your browser Claude:

---

## TASK: Build Seven Seals Workspace in Notion

You are on "The Seven Seals" page in Goblin Market teamspace. Build the following structure:

### DATABASE 1: Seals (Gallery)

Create inline database named "Seals" with these properties:
- Name (title)
- Number (number)
- Theme (text)
- Location (text)
- Color (text)
- Status (select: Not Started, In Progress, Complete)

Add these 7 records:

```
Name: The Grimoire | Number: 1 | Theme: Infrastructure | Location: The Threshold | Color: #F5A623
Name: The Laboratory | Number: 2 | Theme: PM Methodology | Location: The Workshop | Color: #4A4A4A
Name: The Forge | Number: 3 | Theme: Etsy Optimization | Location: The Marketplace | Color: #50E3C2
Name: The Herald | Number: 4 | Theme: Social Media | Location: The Plaza | Color: #FF6B6B
Name: The Campaign | Number: 5 | Theme: Paid Advertising | Location: The Warroom | Color: #D0021B
Name: The Oracle | Number: 6 | Theme: Analytics | Location: The Observatory | Color: #4A90E2
Name: The Citadel | Number: 7 | Theme: Website & Mastery | Location: The Citadel | Color: #F8E71C
```

Set view to Gallery.

---

### DATABASE 2: Gates (Gallery)

Create inline database named "Gates" with properties:
- Name (title)
- Gate ID (text)
- Seal (relation → Seals database)
- Status (select: Locked, Available, In Progress, Complete)
- Time Est (text)

Add these 49 records, linking each to its Seal:

**SEAL I (The Grimoire):**
```
The Threshold | I.1 | 4-5 hrs
The Desk | I.2 | 4-5 hrs
The Shelf | I.3 | 4-5 hrs
The Ledger | I.4 | 5-6 hrs
The Calendar | I.5 | 4-5 hrs
The Archive | I.6 | 5-6 hrs
The Integration | I.7 | 5-6 hrs
```

**SEAL II (The Laboratory):**
```
The Intake | II.1 | 4-5 hrs
The Blueprint | II.2 | 5-6 hrs
The Board | II.3 | 4-5 hrs
The Sprint | II.4 | 5-6 hrs
The Standup | II.5 | 4-5 hrs
The Retro | II.6 | 4-5 hrs
The Handoff | II.7 | 4-5 hrs
```

**SEAL III (The Forge):**
```
The Storefront | III.1 | 5-6 hrs
The Listing | III.2 | 5-6 hrs
The Lens | III.3 | 6-7 hrs
The Tag | III.4 | 5-6 hrs
The Price | III.5 | 5-6 hrs
The Review | III.6 | 4-5 hrs
The Polish | III.7 | 5-6 hrs
```

**SEAL IV (The Herald):**
```
The Platform | IV.1 | 4-5 hrs
The Voice | IV.2 | 4-5 hrs
The Calendar | IV.3 | 5-6 hrs
The Post | IV.4 | 5-6 hrs
The Engage | IV.5 | 5-6 hrs
The Funnel | IV.6 | 5-6 hrs
The Measure | IV.7 | 5-6 hrs
```

**SEAL V (The Campaign):**
```
The Brief | V.1 | 4-5 hrs
The Audience | V.2 | 5-6 hrs
The Creative | V.3 | 5-6 hrs
The Budget | V.4 | 4-5 hrs
The Launch | V.5 | 5-6 hrs
The Monitor | V.6 | 5-6 hrs
The Optimize | V.7 | 5-6 hrs
```

**SEAL VI (The Oracle):**
```
The Dashboard | VI.1 | 5-6 hrs
The Metric | VI.2 | 4-5 hrs
The Funnel | VI.3 | 5-6 hrs
The Attribution | VI.4 | 5-6 hrs
The Insight | VI.5 | 4-5 hrs
The Hypothesis | VI.6 | 5-6 hrs
The Report | VI.7 | 5-6 hrs
```

**SEAL VII (The Citadel):**
```
The Strategy | VII.1 | 5-6 hrs
The Commission | VII.2 | 4-5 hrs
The Build | VII.3 | 6-8 hrs
The Landing | VII.4 | 6-8 hrs
The Test | VII.5 | 5-6 hrs
The Launch | VII.6 | 5-6 hrs
The Mastery | VII.7 | 6-8 hrs
```

Set view to Gallery.

---

### DATABASE 3: Ranks (Gallery)

Create inline database "Ranks" with:
- Name (title)
- Order (number)
- Unlocked After (text)

Add 8 records:
```
Spark | 0 | Start
Scribe | 1 | Seal I
Apprentice | 2 | Seal II
Artisan | 3 | Seal III
Herald | 4 | Seal IV
Strategist | 5 | Seal V
Oracle | 6 | Seal VI
Guildmaster | 7 | Seal VII
```

Set view to Gallery.

---

### DATABASE 4: Badges (Gallery)

Create inline database "Badges" with:
- Name (title)
- Seal (relation → Seals)
- Description (text)

Add 7 records:
```
Foundation | link to The Grimoire | Infrastructure certified
Methodology | link to The Laboratory | PM process certified
Commerce | link to The Forge | Etsy optimization certified
Amplification | link to The Herald | Social media certified
Acquisition | link to The Campaign | Paid advertising certified
Insight | link to The Oracle | Analytics certified
Sovereignty | link to The Citadel | Full mastery certified
```

Set view to Gallery.

---

### EXECUTION ORDER

1. Create Seals database first (other DBs reference it)
2. Create Gates database with relation to Seals
3. Create Ranks database
4. Create Badges database with relation to Seals
5. Set all views to Gallery

Work through each database completely before moving to the next. Confirm when done.
