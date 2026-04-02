# 🔧 DATABASE TECHNICAL REFERENCE
**CSV Structure & Import Guide**

**Version:** 2.0
**Last Updated:** 2026-03-08 | Suno v5 Optimized

---

## 📊 CSV STRUCTURE (45 Columns)

### Standard Column Order & Types

```
1.  Beat_ID              STRING    Unique identifier (e.g., EC001)
2.  Genre               STRING    Main genre category
3.  Substyle            STRING    Sub-genre/style variant
4.  BPM                 INTEGER   Beats per minute (60-150)
5.  Key                 STRING    Musical key (e.g., C Minor)
6.  Energy_Level_1-10   DECIMAL   Energy rating (1-10 scale)
7.  Primary_Instruments STRING    Main instruments used
8.  808_Type            STRING    Bass drum specification
9.  Drum_Pattern_Style  STRING    Percussion pattern type
10. Melody_Type          STRING    Main melodic element
11. Mood                 STRING    Overall mood/vibe
12. Character           STRING    Beat personality
13. Influence_Artist    STRING    Inspired by (artist name)
14. Era_Style           STRING    Era representation
15. Use_Case            STRING    Recommended usage (comma-separated)
16. Producer            STRING    Creator/producer name
17. Status              STRING    FINISHED|WIP|IDEA
18. Price               DECIMAL   USD price ($62-$78)
19. Created_Date        DATE      YYYY-MM-DD format
20. File_Location       STRING    Local file path
21. Play_Count          INTEGER   Total plays/streams
22. Stream_Revenue      DECIMAL   Total revenue earned
23. License_Status      STRING    Available|Exclusive|Pending
24. Synth_Type          STRING    Synthesizer(s) used
25. Effects_Chain       STRING    Signal flow (→ separated)
26. Vocal_Layer         STRING    Vocal elements present
27. Sample_Source       STRING    Sample pack sources
28. Arrangement_Length  TIME      Format MM:SS
29. Drop_Position       TIME      Format MM:SS
30. Breakdown_Position  TIME      Format MM:SS
31. Outro_Style         STRING    Ending style
32. Mixing_Style        STRING    Mix approach description
33. Mastering_Notes     STRING    Mastering specifications
34. Copyright_Info      STRING    Copyright statement
35. Tags                STRING    Hashtag tags
36. BPM_Flexibility     STRING    BPM range variation
37. Key_Capo_Compatible STRING    Yes|No (capo settings)
38. Genre_Fusion        STRING    Genre combinations
39. Similar_Beats       STRING    Related beat IDs
40. Client_Feedback     STRING    Notes from clients
41. Revision_Count      INTEGER   Number of revisions
42. Final_Approval      STRING    Yes|No (approved status)
43. Notes               STRING    Additional notes/description
44. (Reserved)          STRING    Future use
45. (Reserved)          STRING    Future use
```

---

## 🔑 DATA TYPES & VALIDATION

### STRING Fields
- Accept alphanumeric text, special characters
- Use quotes for values containing commas
- Examples: "Jazz Piano + Vinyl FX", "Nas", "1990s"

### INTEGER Fields
- Whole numbers only
- No currency symbols or commas
- Valid ranges:
  - Beat_ID: Sequential (1-82+)
  - Play_Count: 0-999999
  - Revision_Count: 0-10

### DECIMAL Fields
- Numeric values with optional decimals
- BPM examples: 90, 95.5, 140
- Price examples: 62, 65.50, 78
- Energy: 6, 7.5, 9.5

### DATE Fields
- Format: YYYY-MM-DD
- Examples: 2026-03-07, 2026-02-01
- ISO 8601 standard

### TIME Fields
- Format: MM:SS
- Examples: 2:34, 1:12, 0:45
- Leading zeros required

### ENUM/Choice Fields
```
Status Options:        FINISHED | WIP | IDEA
License_Status:        Available | Exclusive | Pending | Licensed
Key_Capo_Compatible:   Yes | No
Final_Approval:        Yes | No
```

---

## 💾 FILE SPECIFICATIONS

### CSV Format Requirements
```
Delimiter:             Comma (,)
Encoding:              UTF-8
Line Endings:          CRLF (Windows) or LF (Unix)
Header Row:            Yes (first row contains column names)
Quote Character:       " (double quotes)
Escape Character:      " (double quote escape)
```

### File Naming Convention
```
[GENRE]_GENRE_EXTENDED.csv

Examples:
- DRILL_BEAT_DATABASE_EXTENDED.csv
- BOOM_BAP_GENRE_EXTENDED.csv
- DOWN_SOUTH_GENRE_EXTENDED.csv
- WEST_COAST_GENRE_EXTENDED.csv
- EAST_COAST_GENRE_EXTENDED.csv
```

### File Size Reference
```
DRILL:       ~15 KB (18 beats)
BOOM_BAP:    ~12 KB (16 beats)
DOWN_SOUTH:  ~13 KB (16 beats)
WEST_COAST:  ~14 KB (16 beats)
EAST_COAST:  ~14 KB (16 beats)
──────────────────────────────
Total:       ~68 KB (all 5 files)
```

---

## 📥 IMPORT INSTRUCTIONS

### For Excel/Spreadsheet
1. Open Excel / Google Sheets
2. File → Open → Select CSV file
3. Accept UTF-8 encoding
4. Verify all 45 columns appear
5. Format number columns as needed
6. Set Price column as Currency ($)
7. Set BPM column as Number
8. Set Energy column as Decimal

### For Database Import
```
-- SQL Example (PostgreSQL/MySQL)
COPY beats (beat_id, genre, substyle, bpm, key, ...)
FROM '/path/to/DRILL_BEAT_DATABASE_EXTENDED.csv'
DELIMITER ','
CSV HEADER
ENCODING 'UTF8';
```

### For JSON Conversion
```
# Python Example
import csv
import json

with open('EAST_COAST_GENRE_EXTENDED.csv', 'r') as f:
    reader = csv.DictReader(f)
    beats = list(reader)

with open('beats.json', 'w') as f:
    json.dump(beats, f, indent=2)
```

### For API Upload
```
# Each beat object would contain all 45 fields
POST /api/beats
{
  "beat_id": "EC001",
  "genre": "East Coast",
  "substyle": "Classic Boom Bap",
  "bpm": 90,
  "key": "C Minor",
  "energy_level": 8,
  ...
  "notes": "Nas inspired classic East Coast..."
}
```

---

## 🔍 QUERY EXAMPLES

### Find All Finished Beats Under $70
```
Status = "FINISHED" AND Price < 70
Results: EC004, DS004, WC005, etc.
```

### Find High-Energy Party Beats (8-9 energy)
```
Energy_Level >= 8 AND Use_Case LIKE "%Party%"
Results: DS003, WC010, EC007, etc.
```

### Find All 90 BPM Beats
```
BPM = 90
Results: EC001, EC013, WC001, WC005, DS006, etc.
```

### Find Chill Vibes (Low Energy, Slow)
```
Energy_Level <= 7 AND BPM <= 90
Results: EC003, EC004, EC006, WC001, WC008, etc.
```

### Find Nas-Influenced Beats
```
Influence_Artist LIKE "%Nas%"
Results: EC001, EC011, EC015, etc.
```

### Find All Available for Licensing
```
License_Status = "Available"
Results: 58+ beats
```

### Find Most Expensive (Premium)
```
Price >= 76
Results: EC007, EC009, DS011, etc.
```

### Find Cheapest Option
```
Price = MIN(Price)
Results: EC004, DS004 ($62 each)
```

---

## 🎯 DATA QUALITY STANDARDS

### Required Fields (Non-Nullable)
```
✓ Beat_ID           - Must be unique
✓ Genre             - Must match one of 6 genres
✓ Substyle          - Must be valid substyle
✓ BPM               - Must be 60-150
✓ Key               - Must be valid music key
✓ Status            - Must be FINISHED|WIP|IDEA
✓ Influence_Artist  - Must reference actual artist
✓ Producer          - Must be EdBrown36 (or other)
```

### Optional but Recommended
```
△ Play_Count        - Defaults to 0
△ Stream_Revenue    - Defaults to $0
△ Client_Feedback   - Empty string if none
△ Notes             - Additional context
```

### Consistency Rules
```
✓ All prices $62-$78 (within tier range)
✓ BPM values logical per genre
✓ Energy levels 1-10 scale
✓ Dates in YYYY-MM-DD format
✓ Times in MM:SS format
✓ File paths valid and consistent
✓ Artist influences real people/groups
✓ Status reflects actual state
```

---

## 📈 UPDATING & MAINTENANCE

### Regular Updates
```
Play_Count       - Update weekly with streaming data
Stream_Revenue   - Update weekly with earnings
Revision_Count   - Increment when beat is modified
Last_Updated     - Update date when any change made
```

### Status Transitions
```
IDEA      → WIP        (when production starts)
WIP       → FINISHED   (when production complete)
FINISHED  → LICENSED   (when sold/licensed)
FINISHED  → EXCLUSIVE  (when exclusive deal made)
```

### Backup Recommendations
```
Daily:    Backup all CSV files
Weekly:   Full system backup
Monthly:  Archive with version numbers
Quarterly: Off-site backup copy
```

---

## 🔒 SECURITY & ACCESS

### File Permissions
```
Owner:     Read/Write (user)
Group:     Read only (optional team)
Others:    No access
Encoding:  UTF-8 (no special character issues)
```

### Data Protection
```
✓ No sensitive data in CSVs
✓ Prices are public information
✓ Artist names are public
✓ File paths are relative (portable)
✓ No passwords or API keys stored
✓ No personal information included
```

### Version Control
```
Recommended: Git for tracking changes
History:     Keep backup of previous versions
Tags:        Mark releases (v1.0, v2.0, etc.)
Branches:    Experimental changes on separate branches
```

---

## 📊 INTEGRATION POINTS

### Beatstars Import
```
Column Mapping:
- Beat_ID       → SKU/Product Code
- Substyle      → Title
- Notes         → Description
- Price         → Pricing
- File_Location → Audio File
- Tags          → Tags
```

### Splice Import
```
Column Mapping:
- Genre         → Category
- Substyle      → Subcategory
- BPM           → BPM Info
- Key           → Key Info
- Energy        → Genre Mood
- Notes         → Description
```

### Gumroad Import
```
Column Mapping:
- Substyle      → Title
- Price         → Price
- Notes         → Description
- Tags          → Tags
- File_Location → Product File
```

---

## 🐛 COMMON ISSUES & FIXES

### Issue: CSV Won't Import
**Solution:**
- Check encoding is UTF-8
- Verify no extra commas in quoted fields
- Ensure headers are in first row
- Check for invalid characters

### Issue: Numbers Show as Text
**Solution:**
- Format cells as Numbers/Currency
- Remove $ symbol before import
- Use decimal point (.) not comma (,)

### Issue: BPM Shows Incorrectly
**Solution:**
- Verify BPM is INTEGER field
- Check for decimal points
- Remove "BPM" text suffix
- Re-format as Number

### Issue: Dates Show as ####
**Solution:**
- Widen column width
- Format as Date (YYYY-MM-DD)
- Use ISO 8601 format only

### Issue: Commas in Field Break CSV
**Solution:**
- Wrap field in quotes: "Value, with comma"
- Use escaped quotes: \"quoted value\"
- Or replace commas with semicolons

---

## 🧮 FORMULA EXAMPLES (Excel)

### Calculate Total Revenue
```
=SUM(Stream_Revenue:Stream_Revenue)
Example: $5,432.75
```

### Calculate Average Price
```
=AVERAGE(Price:Price)
Example: $73.17
```

### Count Finished Beats
```
=COUNTIF(Status:Status,"FINISHED")
Example: 58
```

### Calculate Total Value
```
=SUMIF(Status:Status,"FINISHED",Price:Price)
Example: $3,100+
```

### Average Energy Level
```
=AVERAGE(Energy_Level_1-10:Energy_Level_1-10)
Example: 7.5
```

---

## 📋 FIELD DESCRIPTIONS (Quick Reference)

| Column | Purpose | Example |
|--------|---------|---------|
| Beat_ID | Unique identifier | EC001 |
| Genre | Category | East Coast |
| Substyle | Variant | Classic Boom Bap |
| BPM | Tempo | 90 |
| Key | Musical key | C Minor |
| Energy_Level | 1-10 rating | 8 |
| Primary_Instruments | Main sounds | Jazz Piano + Bass |
| 808_Type | Bass drum style | Sub 808 (Warm) |
| Drum_Pattern | Percussion style | Kick-Snare Swing |
| Melody_Type | Lead element | Piano Melody |
| Mood | Overall feel | Chill |
| Character | Personality | Oldschool |
| Influence_Artist | Inspired by | Nas |
| Era_Style | Time period | 1990s |
| Use_Case | Application | Freestyle + Story |
| Producer | Creator | EdBrown36 |
| Status | Workflow stage | FINISHED |
| Price | Cost in USD | $70 |
| Created_Date | Creation date | 2026-03-07 |
| File_Location | Audio path | C:\Beats\EC001.wav |
| Play_Count | Stream count | 5 |
| Stream_Revenue | Earnings | $17.50 |
| License_Status | Rights status | Available |
| Synth_Type | Synthesizer | FM7 (Piano) |
| Effects_Chain | Processing | Reverb → EQ → Compression |
| Vocal_Layer | Vocals present | None |
| Sample_Source | Sample packs | Jazz samples |
| Arrangement_Length | Total time | 2:32 |
| Drop_Position | Drop time | 1:10 |
| Breakdown_Position | Breakdown time | 1:48 |
| Outro_Style | Ending type | Vinyl crackle fade |
| Mixing_Style | Mix approach | Warm vintage mixing |
| Mastering_Notes | Mastering specs | 0.5dB reduction at 250Hz |
| Copyright_Info | Copyright | Original Composition |
| Tags | Hashtags | #East Coast #Jazz |
| BPM_Flexibility | Range variation | ±3 BPM (87-93) |
| Key_Capo_Compatible | Transposable | Yes (Capo 2) |
| Genre_Fusion | Mixed genres | Boom Bap + East Coast |
| Similar_Beats | Related tracks | EC003 (jazz influence) |
| Client_Feedback | Testimonials | Authentic 90s sound |
| Revision_Count | Edit count | 0 |
| Final_Approval | Approved | Yes |
| Notes | Description | Nas inspired... |

---

## ✅ VALIDATION CHECKLIST

Before using any CSV file:

```
☑ File opens without errors
☑ All 45 columns present
☑ Headers are correct
☑ BPM values are integers
☑ Prices are in range ($62-$78)
☑ Dates are YYYY-MM-DD format
☑ Times are MM:SS format
☑ Status values are valid
☑ Beat IDs are unique
☑ Energy levels are 1-10
☑ File paths are valid
☑ No duplicate rows
☑ Special characters display correctly
☑ Encoding is UTF-8
☑ All required fields populated
```

---

**Status:** ✅ TECHNICAL REFERENCE COMPLETE
**Version:** 2.0
**Last Updated:** 2026-03-07

Ready for database import, API integration, or spreadsheet analysis! 🚀
