# ULTIMATE BEAT INTERVIEW SYSTEM v5.5
**Single Source of Truth — Suno v5.5 Instrumental Beat Prompt Generator**

> **Fuer Claude:** Diese Datei ist die EINZIGE aktive Interview-Datei. ULTIMATE_BEAT_INTERVIEW_v2.md und alle anderen Versionen im ARCHIVE/ sind veraltet. IMMER diese Version nutzen.

**Version:** 5.5.0 | **Genres:** 400+ | **Instrumente:** 200+ | **Suno:** v5.5 optimiert | **Stand:** 2026-04-02

> NEUERUNGEN v5.5:
> - Suno v5.5 Kompatibilitaet (Voices, Custom Models, My Taste)
> - Erhoehte Prompt-Praezision (~40% bessere Interpretation durch v5.5 Engine)
> - Style Prompt bis 200 Zeichen (offizielles Custom Mode Limit)
> - Erweiterte Section Tags: [Build], [Drop], [Break], [Pre-Chorus]
> - Delivery Tags: [Whispered], [Spoken], [Belted], [Falsetto], [Humming]
> - 48kHz Broadcast-Qualitaet, bis 4 Min pro Generation
> - Nuancierte Deskriptoren funktionieren jetzt besser (z.B. "slightly detuned vintage keys")
> - Erweiterte Genre-Datenbank (400+ Genres)
> - Verbesserte Fusion Engine mit Tri-Genre-Support
> - Smart BPM Flex System

---

## WAEHLE DEINEN MODUS

| Modus | Trigger | Fragen | Dauer | Output |
|-------|---------|--------|-------|--------|
| INSTANT | `/beat-quick [genre] [mood]` | 1 Kommando | 30 Sek | Simple Prompt (120 Zeichen) |
| QUICK | "Quick Mode" / "Beat bauen" | 7 Fragen | 5-7 Min | Titel + Simple + Advanced |
| PRO | `/beat-producer` | 18 Fragen | 15-20 Min | Titel + Advanced + Lyric Sheet |

---

## INSTANT MODE

**Syntax:** `/beat-quick [genre] [mood] [vocal-style]`

**Beispiele:**
```
/beat-quick boom-bap dark instrumental
/beat-quick lofi chill study-vibes
/beat-quick drill aggressive no-vocals
/beat-quick rnb sensual soft-vocals
/beat-quick phonk dark drift-energy
/beat-quick afrobeats party summer
```

**Claude fuehrt aus:**
1. Genre aus GENRE_LOOKUP_TABLE laden
2. BPM, Key, Instrumente, Mix-Style auto-befuellen
3. Validierten Simple Prompt (max 120 Zeichen) ausgeben
4. Copy-Paste Ready Format mit Titel

**Instant Output Format:**
```
TITEL:  [Genre] [Mood] [Character]
PROMPT: [BPM] BPM [genre], [mood], [2-3 instruments], [mix], instrumental
ZEICHEN: [X/120]
```

---

## QUICK MODE INTERVIEW (7 FRAGEN)

**Claude startet wenn User "Quick Mode", "Beat bauen" oder aehnliches sagt.**
**Fragen werden EINZELN nacheinander gestellt — nie alle auf einmal.**

---

### FRAGE 1 — GENRE-KATEGORIE & SUBGENRE
> *"Welche Kategorie und welches Genre?"*

**HIP-HOP / RAP:**
Boom Bap Classic | Boom Bap Jazz | Boom Bap Hard | Boom Bap LoFi | Boom Bap Soul | Boom Bap Golden Era | Boom Bap Conscious | Trap Dark | Trap Melodic | Trap Guitar | Trap Space | Trap Hard | Trap Cinematic | Drill UK | Drill Brooklyn | Drill Melodic | Drill Dark | Drill Rage | Drill Cinematic | Phonk Classic | Phonk Memphis | Phonk Horrorcore | Lo-Fi Hip-Hop | Lo-Fi Jazz Hop | Lo-Fi Chillhop | Lo-Fi R&B | East Coast Classic | East Coast Golden Era | East Coast Hardcore | East Coast Conscious | West Coast G-Funk | West Coast Modern | West Coast Hyphy | Down South Classic | Down South Chopped | Down South Bounce | Memphis Classic | Battle Rap | French Hip-Hop | Cloud Rap | Plugg | Snap Music | Crunk | Grime

**SOUL / R&B / FUNK:**
R&B Classic | R&B Contemporary | R&B Neo-Soul | R&B Trap | R&B Ballad | R&B Sensual | R&B Alt | Neo-Soul | Glitch Soul | 1950s Soul | Doo-Wop | Disco Funk | Funk Classic | Motown | P-Funk | G-Funk Soul

**REGGAE / WORLD:**
Reggae Roots | Reggae Trap | Dancehall | Spanish Guitar | Country | Afrobeats | Afro-Trap | Latin Hip-Hop | Reggaeton | Funk Carioca | Mahraganat | Asian Hip-Hop

**ELECTRONIC / AMBIENT:**
House | Deep House | Tech House | Progressive House | EDM | Synthwave | Ambient | Lo-Fi Ambient | Vaporwave | Drum & Bass | Future Bass | Breakbeat | Jersey Club | Footwork | Trance | Minimal Techno

**CINEMATIC / ORCHESTRAL:**
Cinematic Epic | Dark Cinematic | Action Cinematic | Romantic Cinematic | Film Score | Drill Cinematic | Horror Score | Sci-Fi Ambient

**SPECIALTY:**
Sad Melo | Sunny Vibes | Keep Calm / Yoga | Christmas | Study / Focus | Chillout | Hyperpop | Bedroom Pop | Trap Soul | Indie Electronic

> Oder: "Ich kenne das exakte Genre" (dann frei nennen)

**CLAUDE AUTO-BEFUELLT:** BPM-Range, Key, Core Instruments, Mix Style aus Lookup-Table

---

### FRAGE 2 — PRIMARY MOOD + INTENSITAET
> *"Welche Stimmung und wie intensiv?"*

**MOOD-OPTIONEN:**
Dark / Aggressive | Chill / Relaxed | Energetic / Upbeat | Melancholic / Sad | Romantic / Sensual | Cinematic / Epic | Trippy / Psychedelic | Focus / Study | Party / Hype | Nostalgic / Retro | Haunting / Eerie | Euphoric / Uplifting

**INTENSITAET:**
Leicht (Subtle, Ambient) | Mittel (Balanced, Standard) | Stark (Intense, Maximal)

---

### FRAGE 3 — SOUND CHARACTER & PRODUCTION
> *"Welche Klang-Richtung?"*

**HIP-HOP/TRAP:**
A) Boom Bap Classic — Jazz Piano, Vinyl Crackle, Warm Vintage Mix
B) Dark/Cinematic — Dark Strings, Minor Keys, Wide Reverb, Spacious
C) 808-Heavy — Heavy Sub 808, Bell Melody, Punchy Kick, Modern Compression
D) Lo-Fi Chill — Soft Piano, Pads, Lo-Fi Filter, Ultra-Minimal
E) Modern Trap — Bright Synths, Digital Drums, Clean Hi-Fi, Sidechain Pumping
F) Phonk/Memphis — Cowbell, Distorted 808, Dark Organ, Vintage Tape

**R&B/SOUL:**
A) Warm/Organic — Electric Piano, Acoustic Guitar, Brushed Drums, Organic Reverb
B) Contemporary Soul — Synth Pads, Modern Drums, Warm Saturation, Glue Compression
C) Gospel/Church — Gospel Choir, Hammond B3, Ethereal Pads, Cathedral Reverb
D) Sensual/Smooth — Smooth Synths, String Pads, Intimate Reverb, Analog Warmth

**ELECTRONIC/HOUSE:**
A) Deep House — Deep Bass, Rhodes, Pads, Small Room Reverb, Warm Mix
B) Bright/Punchy — Digital Synths, Snappy Drums, Clean Hi-Fi, Tight Compression
C) Hypnotic/Minimal — Filtered Bass, Arpeggiators, Dry Mix, Subtle Effects
D) Synthwave/Retro — Retro Synths, Gated Reverb, Analog Warmth, 80s Character

**CINEMATIC:**
A) Epic/Heroic — Full Orchestra, Brass Stabs, Timpani, Wide Cinematic Reverb
B) Dark/Ominous — Dark Strings, Horror FX, Minor Keys, Atmospheric Compression
C) Romantic — Strings, Piano, Soft Percussion, Warm Hall Reverb
D) Sci-Fi/Futuristic — Granular Synths, Metallic Textures, Spacious Delay

---

### FRAGE 4 — VOCALS / NON-VERBALE ELEMENTE
> *"Sollen Vocals vorkommen?"*

**A) Instrumental Only** — Reines Instrumental, kein Vocal-Sound
**B) Vocal Chops** — Chopped Adlibs, Stutter Chops, Vocal Stabs (kein Liedtext)
**C) Gospel / Wordless Choir** — Wordless Choir Hum, Ethereal Pads (kein Liedtext)
**D) Rap-Ready** — Vokal-freier Raum, designed fuer Rap/Spoken Words
**E) Lead Vocals** — Hauptgesang oder Vocal Hooks im Vordergrund
**F) Atmospheric Textures** — Subtile Vocal-Layers im Hintergrund

---

### FRAGE 5 — EFFEKTE & MIX-CHARAKTER
> *"Welche Effekt-Charakteristik?"*

**REVERB:** Trocken | Small Room | Hall | Cathedral | Spring | Plate
**DELAY:** Kein Delay | Short Slap | Dub Delay | Ping-Pong | Analog Delay
**SATURATION:** Keine | Warm Saturation | Tape Saturation | Bitcrusher | Heavy Distortion
**FILTER:** Clean Hi-Fi | Warm Low-Cut | Vinyl EQ | Lo-Fi Filter | Bright Presence
**KOMPRESSION:** Dynamisch | Glue | Pumping/Sidechain | Transparent | Brickwall

**GENRE-PRESETS (Schnellwahl):**
- Dusty Vintage: Tape Saturation + Vinyl EQ + Warm Compression
- Bright Modern: Clean Hi-Fi + Tight Compression + No Delay
- Spacious Cinematic: Cathedral Reverb + Plate + Analog Warmth
- Lo-Fi Chill: Bitcrusher + Lo-Fi Filter + Spring Reverb
- Dark Underground: Heavy Distortion + Dry Mix + Brickwall
- Tropical Warm: Hall Reverb + Warm Saturation + Ping-Pong Delay

---

### FRAGE 6 — BPM / KEY / TONALITAET
> *"BPM und Tonalitaet OK oder anpassen?"*

**BPM:** Auto (Genre-Standard) | Langsamer (-15 BPM) | Schneller (+15 BPM) | Exakt: ___ BPM
**KEY:** Minor (dunkel, emotional) | Major (hell, positiv) | Modal/Ambiguous | Auto (Genre-Standard)

---

### FRAGE 7 — BESONDERE WUENSCHE (Optional)
> *"Spezielle Must-Haves, Referenzen oder ein Konzept?"*

**INCLUDE:** z.B. "Sliding 808s", "String Arrangements", "Gospel Choir"
**EXCLUDE:** z.B. "Keine hellen Synths", "Minimal Drums"
**REFERENZ:** z.B. "Vibe wie Metro Boomin", "J Dilla Style", "Dark Cinematic Energy"
**THEMA:** z.B. "Naechtliche Autofahrt", "3am Heartbreak", "Training Motivation"

> Oder: "Alles klar, generiere jetzt!"

---

### QUICK MODE OUTPUT (nach Frage 7)

Claude generiert **sofort DREI OUTPUTS**:

---

#### OUTPUT 1: OPTIMAL TITLE

**Format:** [Genre] + [Mood] + [Character/Era]
Beispiele: "Dark Trap Energy" | "Boom Bap Golden Era" | "Lo-Fi Chill Study Vibes"

---

#### OUTPUT 2: SIMPLE MODE PROMPT

```
+------------------------------------------------------------------+
| SUNO v5.5 — SIMPLE MODE [QUICK]                                  |
+------------------------------------------------------------------+
|                                                                    |
| TITEL:  [Optimal Title]                                           |
|                                                                    |
| STYLE PROMPT (kopieren in "Style of Music"):                      |
| +--------------------------------------------------------------+  |
| | [BPM] BPM [genre], [mood], [instruments],                    |  |
| | [mix character], instrumental                                 |  |
| +--------------------------------------------------------------+  |
|                                                                    |
| ZEICHEN: [X/120]                                                   |
|                                                                    |
| LYRICS-Feld: LEER lassen                                          |
| Instrumental-Toggle: AN                                            |
+------------------------------------------------------------------+
```

---

#### OUTPUT 3: ADVANCED MODE PROMPT + LYRIC SHEET

```
+------------------------------------------------------------------+
| SUNO v5.5 — ADVANCED MODE [QUICK PRO]                             |
+------------------------------------------------------------------+
|                                                                    |
| TITEL:  [Optimal Title]                                           |
|                                                                    |
| STYLE PROMPT (kopieren in "Style of Music"):                      |
| +--------------------------------------------------------------+  |
| | [BPM] BPM [genre], [mood], [instruments], [bass],            |  |
| | [drums], [effects], [era flavor], instrumental                |  |
| +--------------------------------------------------------------+  |
|                                                                    |
| ZEICHEN: [X/200]                                                   |
|                                                                    |
| LYRIC SHEET (kopieren in "Lyrics"):                                |
| +--------------------------------------------------------------+  |
| | [Intro]                                                       |  |
| | [musikalische Beschreibung]                                   |  |
| |                                                               |  |
| | [Verse]                                                       |  |
| | [musikalische Beschreibung]                                   |  |
| |                                                               |  |
| | [Chorus]                                                      |  |
| | [musikalische Beschreibung]                                   |  |
| |                                                               |  |
| | [Outro]                                                       |  |
| | [musikalische Beschreibung]                                   |  |
| +--------------------------------------------------------------+  |
|                                                                    |
+------------------------------------------------------------------+
```

---

#### HOW TO USE IN SUNO v5.5:

**SIMPLE MODE:**
1. Suno.com oeffnen -> Custom Mode waehlen
2. **Titel-Feld** -> Optimal Title kopieren
3. **"Style of Music"** -> SIMPLE PROMPT kopieren
4. **Instrumental-Toggle** -> AN
5. **Lyrics-Feld** -> LEER lassen
6. Generate klicken

**ADVANCED MODE:**
1. Suno.com oeffnen -> Custom Mode waehlen
2. **Titel-Feld** -> Optimal Title kopieren
3. **"Style of Music"** -> ADVANCED STYLE PROMPT kopieren
4. **Instrumental-Toggle** -> AN
5. **"Lyrics"-Feld** -> LYRIC SHEET kopieren (Arrangement, keine Lyrics!)
6. Generate klicken

---

## PRO MODE INTERVIEW (18 FRAGEN)

**18 detaillierte Fragen fuer maximale Kontrolle.**
**Dauer: 15-20 Min | Output: Titel + Style Prompt (200 Zeichen) + Lyric Sheet**

---

### BLOCK 1: GENRE & FUNDAMENT (Q1-Q3)

#### Q1 — PRIMARY GENRE & SUBGENRE
> *"Waehle dein Haupt-Genre und Subgenre"*

**Claude zeigt ALLE 400+ Genres aus der Lookup-Table.**
**AUTO-BEFUELLT:** BPM-Range, Key, Core Instruments, Mix Characteristics

---

#### Q2 — ERA / ZEITSTIL & REGIONAL FLAVOR
> *"Welche Aera und Region?"*

**ERA:**
1950s-60s (Vintage Soul) | 1970s-80s (Funk, Disco) | 1990s (Golden Era) | 2000s (Crunk, Early Trap) | 2010s (Modern Trap, Drill) | 2020s+ (Contemporary) | Zeitlos

**REGIONAL:**
East Coast NYC | West Coast LA | South ATL/Houston | Midwest Chicago/Detroit | UK | Europa | Afrika | Asien | Karibik | Global

---

#### Q3 — GENRE FUSION (Optional)
> *"Sollen Genres gemischt werden?"*

**NEIN** -> Weiter mit Q4

**JA — DUAL FUSION:**
Waehle Zweit-Genre + Balance: 70/30 | 60/40 | 50/50

**JA — TRI FUSION (Neu in v5.5):**
Waehle drei Genres + Balance: z.B. 50/30/20 | 40/30/30
Beispiel: "Trap (50%) + Cinematic (30%) + Lo-Fi (20%)"

---

### BLOCK 2: MOOD & DYNAMIK (Q4-Q6)

#### Q4 — PRIMARY MOOD & INTENSITAET
> *"Primaere Stimmung und Intensitaet?"*

**MOOD:** Dark/Aggressive | Chill/Relaxed | Energetic/Upbeat | Melancholic/Sad | Romantic/Sensual | Cinematic/Epic | Trippy/Psychedelic | Focus/Study | Party/Hype | Nostalgic/Retro | Haunting/Eerie | Euphoric/Uplifting

**INTENSITAET:** Leicht | Mittel | Stark

---

#### Q5 — SECONDARY MOOD & BLEND (Optional)
> *"Zweite Stimmungsebene?"*

Waehle zweite Mood + Blend: Dominant | Balanced | Subtle

---

#### Q6 — ENERGIE-DYNAMIK & ARC
> *"Wie entwickelt sich die Energie?"*

**ENERGY ARC:**
Konstant (Gleichmaessig, Hypnotic) | Aufbau (Ruhig -> Intensiv) | Peak Frueh (Explosive Intro) | Achterbahn (Wechsel hoch/tief) | Crescendo-Ende (Explosives Ende) | Auto (Genre-Standard)

---

### BLOCK 3: SOUND DESIGN & INSTRUMENTE (Q7-Q11)

#### Q7 — CORE INSTRUMENTS (Genre-spezifisch)
> *"Welche Instrumente dominieren?"*

**HIP-HOP/TRAP:**
Piano (Jazz | Rhodes | Dark | Clavinet | Organ) | Strings (Orchestral | Violin | Cello | Sparse) | 808 (Heavy Sub | Sliding | Smooth | Distorted) | Synth (Dark | Pad | Lead | Atmospheric | Granular) | Drums (Live | MPC | TR-808 | Vinyl | Boom Bap) | Vintage (Vinyl Crackle | Lo-Fi Keys | Tape FX | Sample Loops) | Percussion (Cowbell | Xylophone | Marimba | Steel Drums | Talking Drum)

**R&B/SOUL:**
Organic (Electric Piano | Rhodes | Acoustic Guitar | Live Strings | Brush Drums) | Contemporary (Synth Pads | Digital Drums | Modern Effects) | Gospel (Hammond B3 | Gospel Choir | Church Organ) | Smooth (Smooth Synths | String Pads | Silky Textures)

**ELECTRONIC:**
Synth-Bass (Funky | Digital | Filtered | Acid) | Four-on-the-Floor (Classic House Drums) | Arpeggiator-heavy | Pad-Atmospheres | Modular Synth Textures

**CINEMATIC:**
Strings (Full Orchestra | Dramatic | Minimalist) | Brass (Triumphant | Dark Stabs) | Percussion (Timpani | War Drums | Epic) | Choir (Gospel | Orchestral | Dark)

---

#### Q8 — BASS CHARACTER
> *"Welcher Bass-Charakter?"*

**808/HIP-HOP:** Heavy Sub 808 | Sliding 808 | Smooth 808 | Distorted 808 | Sub Bass
**ORGANIC:** Upright Bass | Electric Bass | Fretless Bass
**SYNTH:** Deep Bass | Filtered Bass | Bright Bass | Acid Bass
**ODER:** Auto (Genre-passend)

---

#### Q9 — KEY / TONALITAET
> *"Welche tonale Faerbung?"*

Minor (Dunkel, Emotional) | Major (Hell, Positiv) | Dorian (Jazzig, Schwebend) | Phrygian (Spanisch, Dunkel) | Pentatonic (Asiatisch, Offen) | Blues Scale | Modal/Ambiguous | Auto

---

#### Q10 — DRUM PATTERN & GROOVE
> *"Welcher Drum-Charakter?"*

**TYPE:** Live Drums | MPC/Sampled | TR-808/Synthetisch | Vinyl Drums | Boom Bap Drums | Breakbeat
**GROOVE:** Triplet Hi-Hats | Double-Time Snares | Sidechain Pumping | Laid-Back Swing | Straight/Quantized | Off-Kilter | Half-Time

---

#### Q11 — EFFEKTE & MIX-CHARAKTER (DETAILLIERT)
> *"Effekt-Palette und Mix?"*

**REVERB:** Trocken | Small Room | Hall | Cathedral | Spring | Plate
**DELAY:** Kein | Short Slap | Dub Delay | Ping-Pong | Analog Delay
**SATURATION:** Keine | Warm | Tape | Bitcrusher | Heavy Distortion
**FILTER:** Clean Hi-Fi | Warm Low-Cut | Vinyl EQ | Lo-Fi Filter | Bright Presence
**KOMPRESSION:** Dynamisch | Glue | Pumping | Transparent | Brickwall

**GENRE-PRESETS:**
- Boom Bap: "Warm Saturation + Vinyl EQ + Glue Compression"
- Cinematic: "Cathedral Reverb + Tape Saturation + Plate"
- Modern Trap: "Clean Hi-Fi + Tight Compression + No Delay"
- Lo-Fi: "Spring Reverb + Bitcrusher + Lo-Fi Filter"
- Deep House: "Small Room + Sidechain Pumping + Warm Mix"
- Phonk: "Heavy Distortion + Tape Saturation + Vinyl EQ"

---

### BLOCK 4: ARRANGEMENT & STRUKTUR (Q12-Q15)

#### Q12 — REFERENZ ARTISTS & VIBES (Optional)
> *"Kuenstler, Songs oder Vibes als Referenz?"*

**PRODUCER:** J Dilla | Metro Boomin | Nujabes | Dr. Dre | Kaytranada | Flying Lotus | Madlib | 9th Wonder | Alchemist | Pierre Bourne | Wheezy | Murda Beatz | Timbaland | Pharrell
**VIBE:** Naechtliche Stadtfahrt | Alte Vinyl-Platte | Sci-Fi Dystopia | Training Motivation | 3am Heartbreak | Chill Summer Evening | Dark Alleyway | Meditation Space

---

#### Q13 — INTRO STIL
> *"Wie beginnt der Track?"*

Cold Start | Atmosphaerisch | Single Element | Drum Break | Fade-In | Vocal Intro | Auto

---

#### Q14 — BRIDGE / BREAKDOWN
> *"Ueberraschung in der Mitte?"*

Breakdown (Stripped, minimal) | Tension Build (Spannung -> Release) | Contrast Section (Anderer Vibe) | Instrumental Solo | Half-Time Shift | Keine Bridge

---

#### Q15 — TRACK LAENGE & STRUKTUR
> *"Wie lang und welche Struktur?"*

Short (1:30-2:00) | Standard (2:30-3:00) | Extended (3:30-4:00) | Loopable

---

### BLOCK 5: VOCALS & FINALE (Q16-Q18)

#### Q16 — VOCALS / NON-VERBALE ELEMENTE
> *"Vocals oder Non-Verbale Elemente?"*

**INSTRUMENTAL:** Reines Instrumental
**NON-VERBAL:** Vocal Chops | Gospel Choir | Wordless Vocalise | Atmospheric Textures
**MIT VOCALS:** Rap-Ready | Lead Vocals | Background Textures | Vocal Hooks

**NEU v5.5 — DELIVERY TAGS (bei Vocals):**
[Whispered] | [Spoken] | [Belted] | [Falsetto] | [Humming] | [Scream] | [Ad-lib] | [Harmonies] | [Rap Verse] | [Duet]

---

#### Q17 — PRODUCTION FLAVOR (Optional)
> *"Final Production Flavor?"*

**VINTAGE vs MODERN:** Dusty/Vintage | Bright/Modern | Hybrid
**SPECIAL:** Sidechain Pumping | Stereo Widening | Chorus Effects | Flanger/Phaser | Granular Texture | Bitcrushing | Pitch Shifting

---

#### Q18 — THEMA / CONCEPT (Optional)
> *"Thema, Concept oder Setting?"*

Naechtliche Autofahrt | Herzschmerz 3am | Motivation Training | Urbane Einsamkeit | Neon-City Vibes | Meditation/Zen | Party/Club | Film Noir | Futuristic Dystopia | Kein Thema (reiner Sound-Fokus)

---

### PRO MODE OUTPUT (nach Q18)

Claude generiert **DREI COMPLETE COPY-PASTE OUTPUTS**:

---

#### OUTPUT 1: OPTIMAL TITLE

Intelligenter Titel: Genre + Mood + Era/Character
Beispiele: "Dark Cinematic Trap" | "Neo-Soul Romantic Late Night" | "Drill Cinematic Tension"

---

#### OUTPUT 2: ADVANCED STYLE PROMPT

```
+------------------------------------------------------------------+
| SUNO v5.5 — ADVANCED MODE [PRO]                                   |
+------------------------------------------------------------------+
|                                                                    |
| TITEL:  [Optimal Title]                                           |
|                                                                    |
| STYLE PROMPT (kopieren in "Style of Music"):                      |
| +--------------------------------------------------------------+  |
| | [BPM] BPM [genre] [sub-style], [mood], [key instruments],    |  |
| | [bass type], [drum pattern], [mix character], [era flavor],   |  |
| | instrumental                                                  |  |
| +--------------------------------------------------------------+  |
|                                                                    |
| ZEICHEN: [X/200]                                                   |
|                                                                    |
+------------------------------------------------------------------+
```

---

#### OUTPUT 3: LYRIC SHEET (Arrangement)

```
+------------------------------------------------------------------+
| LYRIC SHEET (kopieren in "Lyrics"):                                |
+------------------------------------------------------------------+
|                                                                    |
| [Intro]                                                            |
| [Atmosphaerische Beschreibung, Instrumente, Stimmung]              |
|                                                                    |
| [Verse 1]                                                          |
| [Beat-Elemente, Dynamik, was musikalisch passiert]                 |
|                                                                    |
| [Pre-Chorus]                                                       |
| [Uebergang, Spannung aufbauen]                                     |
|                                                                    |
| [Chorus]                                                           |
| [Peak-Moment, vollste Energie]                                     |
|                                                                    |
| [Verse 2]                                                          |
| [Variation, neue Elemente]                                         |
|                                                                    |
| [Bridge]                                                           |
| [Kontrast, Breakdown oder Build]                                   |
|                                                                    |
| [Chorus]                                                           |
| [Finale Version, maximal]                                          |
|                                                                    |
| [Outro]                                                            |
| [Fade, Decay, Ende]                                                |
|                                                                    |
+------------------------------------------------------------------+
```

---

## COPY-PASTE BEISPIELE (Direkt in Suno v5.5)

### Beispiel 1 — SIMPLE MODE: Dark Boom Bap

```
TITEL:  Dark Boom Bap Underground

STYLE PROMPT:
90 BPM boom bap, dark aggressive, jazz piano, vinyl crackle,
sub bass, punchy snare, dusty warm mix, instrumental

ZEICHEN: 97/120
LYRICS: LEER
```

---

### Beispiel 2 — SIMPLE MODE: UK Drill Energy

```
TITEL:  Dark UK Drill Energy

STYLE PROMPT:
140 BPM UK drill, dark menacing, piano stabs, sliding 808,
triplet hi-hats, minor strings, spacious reverb, instrumental

ZEICHEN: 109/120
LYRICS: LEER
```

---

### Beispiel 3 — SIMPLE MODE: Lo-Fi Study Chill

```
TITEL:  Lo-Fi Hip-Hop Study Chill

STYLE PROMPT:
76 BPM lo-fi hip hop, warm Rhodes piano, vinyl crackle,
mellow swing drums, jazzy chords, cozy, instrumental

ZEICHEN: 101/120
LYRICS: LEER
```

---

### Beispiel 4 — ADVANCED MODE: Dark Cinematic Trap

```
TITEL:  Dark Cinematic Trap Tension

STYLE PROMPT:
140 BPM dark cinematic trap, menacing bell melody, heavy sub
808 slides, triplet hi-hats, minor orchestral strings,
cathedral reverb, punchy kick, atmospheric pads, instrumental

ZEICHEN: 175/200

LYRIC SHEET:
[Intro]
Dark atmospheric pads fade in, pitched vocal chops, bell note
enters, tension building, minor chord swell

[Verse 1]
Full beat drops hard, 808 slides pitch-bent, triplet hi-hats
tight and bouncy, orchestral strings swell underneath

[Bridge]
Stripped to 808 and chops only, half-time feel, minimal
hi-hats, dramatic tension peak, isolated hits

[Build]
Elements return one by one, rising energy, strings intensify,
hi-hats accelerate

[Drop]
Full beat returns aggressive, strings layered thick, cathedral
reverb shimmers, 808 slides more distorted, maximum intensity

[Outro]
Reverb tail decays slowly, hi-hats fade, final bell note,
elements drop out one by one, fade to silence
```

---

### Beispiel 5 — ADVANCED MODE: Neo-Soul Romantic

```
TITEL:  Neo-Soul Romantic Late Night

STYLE PROMPT:
72 BPM neo-soul, warm electric piano, smooth acoustic guitar,
brushed jazz drums, lush string pads, 90s soul atmosphere,
intimate warm mix, slightly detuned vintage keys, instrumental

ZEICHEN: 189/200

LYRIC SHEET:
[Intro]
Electric piano solo, subtle church organ undertone, warm
reverb, emotional warmth building slowly

[Verse 1]
Acoustic guitar joins piano, brushed drums soft and jazzy,
smooth bass groove, intimate atmosphere

[Pre-Chorus]
Strings swell minor seventh chords, tension builds gently,
anticipation rising

[Chorus]
Full arrangement bloom, ethereal pad swell, guitar and piano
interplay, emotional peak, lush and warm

[Verse 2]
Warmer delivery, subtle texture layers added, slightly more
rhythmic energy, bass more prominent

[Bridge]
Only piano solo moment, intimate stripped, maximum emotional
depth, space and silence

[Chorus]
Biggest version, layered pads, strings full arrangement,
warm decaying reverb tail, satisfying resolution

[Outro]
Piano fades with reverb, gentle resolution, warmth lingering
```

---

### Beispiel 6 — ADVANCED MODE: Memphis Phonk Drift

```
TITEL:  Memphis Phonk Dark Drift

STYLE PROMPT:
140 BPM Memphis phonk, dark aggressive, cowbell pattern,
distorted 808 bass, vintage organ stabs, tape saturation,
vinyl noise, gritty underground mix, instrumental

ZEICHEN: 165/200

LYRIC SHEET:
[Intro]
Vinyl noise and tape hiss, dark organ note fades in,
ominous atmosphere, cowbell taps distant

[Drop]
Full phonk beat hits hard, distorted 808 rattles, cowbell
pattern relentless, organ stabs aggressive, maximum energy

[Break]
808 solo with vinyl crackle, stripped percussion, tension
pause, dark ambient texture

[Drop]
Beat returns heavier, layered distortion, organ intensifies,
cowbell double-time, raw aggressive energy

[Outro]
Elements strip away, distorted 808 tail, vinyl noise returns,
fade to tape hiss and silence
```

---

### Beispiel 7 — ADVANCED MODE: Afrobeats Summer

```
TITEL:  Afrobeats Summer Party

STYLE PROMPT:
100 BPM afrobeats, upbeat energetic, talking drum, afro
guitar licks, punchy log drum, bright brass stabs, shaker
percussion, tropical warm mix, party vibes, instrumental

ZEICHEN: 178/200

LYRIC SHEET:
[Intro]
Shaker rhythm starts, guitar lick enters bright, percussion
builds layers, tropical energy rising

[Verse 1]
Full afro groove, talking drum prominent, guitar and brass
interplay, bouncy infectious rhythm

[Chorus]
Maximum energy, brass stabs bright, all percussion layers,
guitar riff catchy and melodic, dance floor peak

[Verse 2]
Slight variation, guitar changes pattern, new percussion
element added, maintaining groove

[Bridge]
Stripped to drums and guitar only, minimal moment, energy
dips briefly for contrast

[Chorus]
Biggest version, layered brass, full percussion ensemble,
maximum party energy, irresistible groove

[Outro]
Instruments drop out gradually, guitar and shaker last,
gentle fade, warm ending
```

---

## SUNO v5.5 SECTION TAGS REFERENCE

### STRUKTUR-TAGS (im Lyrics-Feld)
```
[Intro]         Eroeffnung, Atmosphaere setzen
[Verse]         Hauptteil, Groove etablieren (auch [Verse 1], [Verse 2])
[Pre-Chorus]    Uebergang, Spannung aufbauen
[Chorus]        Hook, Peak-Moment, groesste Energie
[Bridge]        Kontrast, Breakdown, anderer Vibe
[Build]         Energie aufbauen, Spannung steigern
[Drop]          Maximaler Impact, Beat faellt ein
[Break]         Pause, minimale Elemente, Atempause
[Outro]         Ende, Fade, Auflosung
[Instrumental]  Rein instrumentaler Abschnitt
```

### DELIVERY-TAGS (Suno v5.5 — bei Vocals)
```
[Whispered]     Gefluesterter Gesang
[Spoken]        Gesprochener Text
[Belted]        Kraftvoll gesungen
[Falsetto]      Kopfstimme
[Humming]       Summen (non-verbal!)
[Scream]        Geschrien
[Ad-lib]        Spontane Einwuerfe
[Harmonies]     Mehrstimmig
[Rap Verse]     Rap-Passage
[Duet]          Zweistimmig
```

### NON-VERBALE ELEMENTE (fuer Instrumental-Beats)
```
[vocal chops]           Geschnittene Vocal-Samples
[stutter chops]         Stotternde Vocal-Fragmente
[gospel choir swell]    Gospel-Chor Crescendo
[ethereal choir pad]    Aetherischer Chor-Pad
[wordless vocalise]     Wortloser Gesang
[non-verbal adlibs]     Non-verbale Einwuerfe
[ambient choir wash]    Ambiente Chor-Flaeche
[humming texture]       Summ-Textur
```

---

## GENRE_QUICK_LOOKUP_TABLE

> Format: Genre | BPM | Key | Core Instruments | Mix Style | Best For

---

### HIP-HOP / RAP

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **Boom Bap Classic** | 88-92 | C/D Minor | Jazz Piano, Vinyl, Upright Bass | Warm vintage | Freestyle |
| Boom Bap Jazz | 86-90 | F/G Minor | Rhodes, Jazz Guitar, Strings | Smooth jazzy | Chill |
| Boom Bap Hard | 90-94 | D Minor | Brass, Dark Synths, Strings | Aggressive raw | Battle Rap |
| Boom Bap LoFi | 81-89 | A Minor | LoFi Keys, Vinyl Crackle, Pad | Lo-fi vintage | Study |
| Boom Bap Golden Era | 86-92 | C Minor | Sample Loop, Vinyl, Orchestra | Classic golden | Freestyle |
| Boom Bap Conscious | 86-90 | D Minor | Strings, Piano, Pad | Introspective | Storytelling |
| Boom Bap Soul | 84-88 | B Minor | Soul Piano, Orchestral Strings | Warm soulful | Albums |
| **Trap Dark** | 135-145 | F/D Minor | Bell Melody, Dark Pad, 808 | Dark professional | YouTube |
| Trap Melodic | 147-153 | G Minor | Piano, Synth Pads, Strings | Warm emotional | Storytelling |
| Trap Guitar | 141-149 | E Minor | Electric Guitar, Synth Bass | Modern punchy | YouTube |
| Trap Space | 145-151 | D Minor | Ambient Synths, Ethereal Pads | Spacious atmospheric | Albums |
| Trap Hard | 140-144 | F# Minor | Brass Stabs, Distorted Synths | Aggressive loud | Club |
| Trap Cinematic | 138-146 | D Minor | Orchestral Strings, Dark Pads, 808 | Cinematic wide | Trailers |
| **Drill UK** | 135-145 | F/F# Minor | Dark Piano, Choir Pads, Strings | Professional dark | YouTube |
| Drill Brooklyn | 139-145 | G Minor | Strings, Vocal Chops, Synth Brass | Punchy club | Club |
| Drill Melodic | 136-140 | D Minor | Guitar, Soft Pads, Synth Strings | Warm emotional | Albums |
| Drill Dark | 136-144 | F# Minor | Horror Piano, Dark FX | Dark atmospheric | Cinematic |
| Drill Rage | 148-152 | E Minor | Distorted Synths, Impact Sounds | Loud aggressive | Battle Rap |
| Drill Cinematic | 140-160 | Minor | Sliding 808s, Minor Piano, Strings | Spacious reverb | YouTube |
| **Phonk Classic** | 130-145 | F Minor | 808s, Vinyl Samples, Dark Synths | Dusty vintage | Drift |
| Phonk Memphis | 138-142 | G Minor | Cowbell, Distorted Bass, Strings | Gritty underground | TikTok |
| Phonk Horrorcore | 70-74 | D Minor | Organ, Choir, Horror FX | Dark atmospheric | Storytelling |
| **Lo-Fi Hip-Hop** | 70-90 | A/C Minor | Piano, Rhodes, Vinyl FX | Warm vintage | Study |
| Lo-Fi Jazz Hop | 76-80 | G Minor | Jazz Guitar, Rhodes, Pads | Warm jazzy | Study |
| Lo-Fi Chillhop | 70-74 | A Minor | Pads, Vinyl, Piano | Ultra-chill | Relaxation |
| Lo-Fi R&B | 68-72 | F Minor | Electric Piano, Pads, Vinyl | Soulful lo-fi | Chill |
| **East Coast Classic** | 87-93 | C/D Minor | Jazz Piano, Vinyl FX | Warm vintage | Freestyle |
| East Coast Golden Era | 88-94 | A Minor | Sample Loop, Vinyl, Orchestra | Classic golden | Battle Rap |
| East Coast Hardcore | 90-94 | F Minor | Brass, Strings, Piano | Aggressive raw | Battle Rap |
| East Coast Conscious | 86-90 | D Minor | Strings, Piano, Pad | Introspective | Storytelling |
| **West Coast G-Funk** | 92-98 | F Minor | Synth Pads, Funky Guitar | Warm G-Funk | Freestyle |
| West Coast Modern | 97-103 | D Minor | Synth Leads, Pads, Strings | Modern West Coast | YouTube |
| West Coast Hyphy | 103-107 | A Minor | Bells, Synths, Brass | Hyphy bouncy | Party |
| **Down South Classic** | 67-73 | F Minor | Synth, Brass, Organ | Warm southern | Freestyle |
| Down South Chopped | 56-64 | A Minor | Dark Pads, LoFi Piano | Dark chopped | Chill |
| Down South Bounce | 92-98 | D Minor | Brass, Piano, Synth | Party bouncy | Party |
| **Memphis Classic** | 67-73 | F Minor | Dark Piano, Tape FX | Warm vintage | Storytelling |
| Memphis Phonk | 138-142 | G Minor | Cowbell, Distorted Bass, Organ | Gritty dark | Drift |
| Memphis Horrorcore | 64-70 | D Minor | Horror FX, Organ, Choir | Dark atmospheric | Experimental |
| **Cloud Rap** | 65-80 | Various | Ethereal Synths, Airy Pads | Dreamy spacious | Aesthetic |
| **Plugg** | 140-160 | Various | Flute Melody, Soft 808, Bells | Clean digital | SoundCloud |
| **Grime** | 138-142 | Minor | Square Wave Bass, Eski Beats | Aggressive digital | UK MC |
| **Crunk** | 75-85 | Minor | Brass Stabs, 808, Synth Leads | Loud aggressive | Party |
| **Battle Rap** | 90-110 | D/E Minor | Snappy Snares, Aggressive Drums | Punchy | Battle |
| French Hip-Hop | 85-105 | F/G Minor | Jazz Chords, Samples, Piano | Warm jazzy | Chill |

---

### SOUL / R&B / FUNK

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **R&B Classic** | 73-77 | F Minor | Electric Piano, Strings, Bass | Warm smooth | Storytelling |
| R&B Contemporary | 78-82 | G Minor | Synth Pads, Guitar, Bass | Contemporary | Club |
| R&B Neo-Soul | 70-74 | A Minor | Electric Piano, Guitar, Pad | Warm soulful | Albums |
| R&B Trap | 88-92 | E Minor | Synth Leads, Bells, Pads | Modern energetic | YouTube |
| R&B Ballad | 63-67 | F# Minor | Piano, Strings, Pad | Romantic emotional | Storytelling |
| R&B Sensual | 71-75 | B Minor | Smooth Synths, String Pads | Sensual smooth | Chill |
| R&B Alt | 76-80 | C Minor | Ambient Synths, Pads | Moody experimental | YouTube |
| **Neo-Soul** | 70-78 | A/F Minor | Electric Piano, Guitar, Strings | Organic warm | Albums |
| Glitch Soul | 66-76 | Various | Piano, Gospel, Glitch Elements | Warm soul + glitch | Artistic |
| 1950s Soul | 60-80 | Major | Hammond B3, Brass, Brush Drums | Warm room reverb | Storytelling |
| Doo-Wop | 72-82 | Major | Walking Bass, Guitar, Piano | Bright vintage | Nostalgic |
| **Disco Funk** | 110-130 | Major | Funky Guitar, Brass, Strings | Bright groovy | Dancing |
| Funk Classic | 95-115 | Various | Funk Bass, Clavinet, Brass | Funky punchy | Dancing |
| Motown | 100-120 | Major | Tambourine, Bass, Piano, Strings | Warm bright | Dancing |
| P-Funk | 95-110 | Various | Synth Bass, Space Sounds, Funk Guitar | Funky spacious | Party |

---

### REGGAE / WORLD

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **Reggae Roots** | 75-85 | Major | One-Drop Drums, Guitar, Bass | Spacious warm | Chill |
| Reggae Trap | 100-110 | Various | 808 Sub, One-Drop + Trap Hats | Urban reggae | Club |
| Dancehall | 90-110 | Various | Digital Drums, Bass, Synth | Bright punchy | Party |
| Spanish Guitar | 80-110 | Minor | Fingerpicking Guitar, Latin Perc | Warm intimate | Romantic |
| Country | 85-110 | Major | Acoustic Guitar, Steel Guitar, Fiddle | Warm organic | Storytelling |
| **Afrobeats** | 95-105 | Major | Talking Drum, Afro Guitar, Bass | Bright rhythmic | Dancing |
| Afro-Trap | 100-115 | Minor | Afro Percussion, 808, Synths | Hybrid urban | Club |
| Latin Hip-Hop | 90-110 | Minor | Latin Perc, Piano, Brass | Urban Latin | Club |
| Reggaeton | 88-96 | Minor | Dembow Rhythm, Synth Bass | Bright punchy | Party |
| Funk Carioca | 130-140 | Minor | Baile Funk Drums, Bass, Synth | Loud energetic | Party |

---

### ELECTRONIC / AMBIENT

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **House** | 120-130 | Major | Four-on-Floor, Synth Bass, Arp | Bright punchy | Dancing |
| Deep House | 118-125 | Minor | Deep Bass, Rhodes, Pads | Deep warm | Club |
| Tech House | 124-128 | Minor | Percussive Loops, Acid Bass | Groovy dark | Club |
| Progressive House | 126-132 | Minor | Long Pads, Filtered Synths | Building layers | Festival |
| **EDM** | 120-140 | Major | Synth Leads, Digital Drums | Loud professional | Festival |
| **Synthwave** | 80-110 | Minor | Retro Synths, Gated Drums | Retro-futuristic | Nostalgic |
| **Ambient** | 60-75 | Major | Music Box, Soft Piano, Strings | Spacious dreamy | Sleep |
| Lo-Fi Ambient | 67-69 | Minor | Ambient Pads, Vinyl, Silence | Ultra-minimalist | Meditation |
| Vaporwave | 75-90 | Major | Sampled Jazz, Synths, Slowed | Dreamy nostalgic | Aesthetic |
| **Drum & Bass** | 160-180 | Minor | Breakbeats, Sub Bass, Synth | Loud energetic | Club |
| Future Bass | 140-160 | Major | Wobbly Synths, Vocal Chops | Bright emotional | Festival |
| Breakbeat | 120-140 | Various | Broken Drums, Acid Bass | Groovy dynamic | Club |
| Jersey Club | 130-140 | Various | Bed Squeak Samples, 808 | Bouncy rhythmic | Dance |
| Trance | 128-140 | Minor | Supersaw Pads, Arps | Euphoric building | Festival |
| Minimal Techno | 125-132 | Minor | Minimal Percussion, Sub Bass | Hypnotic dry | Club |

---

### CINEMATIC / ORCHESTRAL

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **Cinematic Epic** | 100-130 | Minor | Strings, Brass, Timpani, Choir | Wide cinematic | Trailers |
| **Dark Cinematic** | 60-100 | Minor | Dark Strings, Brass, Bass Drum | Dark atmospheric | Horror |
| **Action Cinematic** | 120-140 | Minor | Brass, Strings, Hard Drums | Loud dynamic | Action |
| Romantic Cinematic | 70-90 | Major | Strings, Piano, Light Percussion | Warm intimate | Romance |
| **Film Score** | Variable | Various | Full Orchestra | Cinematic range | Films |
| Drill Cinematic | 140-160 | Minor | Sliding 808s, Piano, Strings | Spacious reverb | YouTube |
| Horror Score | 40-80 | Minor | Dissonant Strings, FX, Drones | Dark unsettling | Horror |
| Sci-Fi Ambient | 60-100 | Various | Granular Synths, Metallic Textures | Spacious futuristic | Sci-Fi |

---

### SPECIALTY

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **Sad Melo** | 70-90 | Minor | Sad Piano, Strings, Pad | Emotional intimate | Emotional |
| **Sunny Vibes** | 90-120 | Major | Steel Drums, Guitar, Bright Synths | Tropical bright | Summer |
| Keep Calm / Yoga | 60-80 | Major | Soft Piano, Nature Sounds, Flute | Peaceful minimal | Meditation |
| Christmas | 80-120 | Major | Bells, Piano, Strings, Choir | Warm festive | Holiday |
| Study / Focus | 65-85 | Minor | Piano, Minimal Drums, Pads | Clean focused | Studying |
| Chillout | 70-90 | Various | Pads, Acoustic Guitar, Piano | Warm atmospheric | Relaxation |
| **Hyperpop** | 140-170 | Various | Distorted Synths, Pitched Vocals | Maximalist chaotic | Experimental |
| Bedroom Pop | 100-120 | Major | Soft Guitar, Synth Pads, Drums | Lo-fi intimate | Chill |
| Trap Soul | 65-80 | Minor | Smooth 808, Pads, R&B Melody | Warm modern | Chill |

---

## SUNO v5.5 OUTPUT-VALIDATION ENGINE

> Claude prueft VOR dem Ausgeben jeden Prompt gegen diese Regeln.

### SIMPLE PROMPT (Quick/Instant Mode)
```
MAX 120 Zeichen (fuer Style of Music Feld)
Format: [BPM] BPM [genre], [mood], [2-3 instruments], [mix], instrumental
"instrumental" IMMER am Ende
Lyrics-Feld: LEER lassen
Instrumental-Toggle: AN
Kein "no [X]" (Suno fokussiert trotzdem darauf)
Keine Widersprueche (z.B. "dark" + "sunny vibes")
BPM innerhalb Genre-Range (oder User-Custom)
Max 3-4 Instrumente explizit
Komma-separierte Tags, KEINE ganzen Saetze
Wichtigstes zuerst (Suno gewichtet fruehere Tags staerker)
```

### ADVANCED PROMPT (Pro Mode)
```
MAX 200 Zeichen (Suno v5.5 Custom Mode Limit)
Format: [BPM] BPM [genre] [sub-style], [mood], [key instruments],
        [bass type], [drum pattern], [mix character], [era], instrumental
"instrumental" am Ende (ausser User hat Vocals gewaehlt)
8-12 Tags optimal
Max 3-4 Instrumente
Nuancierte Deskriptoren nutzen (v5.5 versteht sie besser):
  "slightly detuned vintage keys" statt nur "keys"
  "warm tape-saturated mix" statt nur "warm mix"
Konsistenz: Mood + Instrumente + Genre = logisch zusammen
Suno-Keywords bevorzugen
```

### LYRIC SHEET (Pro Mode — Lyrics-Feld)
```
Format: [Section Name] gefolgt von Beschreibung
Section-Tags: [Intro] [Verse] [Pre-Chorus] [Chorus] [Bridge]
              [Build] [Drop] [Break] [Outro] [Instrumental]
Nur musikalische Beschreibungen — KEINE Lyrics!
Non-verbale Tags: [vocal chops], [gospel choir], [wordless vocalise]
KEINE Silben: kein "la la la", "ahh ooh", "oh oh"
Max 3000 Zeichen im Lyrics-Feld
Timestamps optional (z.B. [Intro - 0:00-0:10])
```

### VOCALS REGELN
```
Simple Mode:    IMMER "instrumental" (keine Vocals)
Advanced Mode:  Instrumental als Default
                Vocals NUR wenn User in Q16/Frage 4 explizit gewaehlt hat
                Dann: vocal style statt "instrumental" am Ende
```

### VERBOTENE KONSTRUKTE
```
"no drums"                    -> Suno denkt an Drums
"without vocals"              -> Stattdessen: "instrumental"
"not too fast"                -> Exakten BPM angeben
Mehr als 5 Instrumente        -> Max 3-4 im Style Prompt
Widerspruechliche Moods       -> "aggressive" + "peaceful"
Unbekannte Genre-Begriffe     -> Suno-Keywords nutzen
Zeichenueberschreitung        -> Validation Engine prueft
Lyrics im Arrangement-Sheet   -> [la la la], [ahh ooh yeah]
Ganze Saetze im Style Prompt  -> Komma-separierte Tags
Widerspruechliche Tags        -> "acoustic" + "heavy 808"
```

### BEVORZUGTE SUNO v5.5 KEYWORDS
```
GENRES:     trap, drill, boom bap, lo-fi hip hop, r&b, phonk,
            soul, funk, reggae, house, ambient, cinematic, epic,
            afrobeats, synthwave, drum and bass, grime, phonk,
            neo-soul, vaporwave, jersey club, hyperpop

MOODS:      dark, aggressive, chill, melancholic, euphoric,
            romantic, hypnotic, nostalgic, haunting, uplifting,
            menacing, ethereal, dreamy, gritty, warm, intimate

DRUMS:      triplet hi-hats, boom bap drums, 808 kick, vinyl drums,
            one-drop, four-on-the-floor, snare rolls, breakbeat,
            brushed drums, half-time drums

BASS:       808 bass slides, sub bass, upright bass, electric bass,
            distorted 808, smooth 808, acid bass, filtered bass

MIX:        spacious reverb, warm mix, punchy, wide stereo,
            dusty vintage, cinematic reverb, lo-fi filter,
            tape-saturated, slightly detuned, analog warmth

VOCALS:     instrumental, vocal chops, gospel choir textures,
            wordless vocalise, humming, atmospheric vocals,
            chopped adlibs, ethereal choir pad

NUANCIERT (v5.5 Bonus — werden jetzt besser verstanden):
            slightly detuned vintage keys
            warm tape-saturated mix
            dusty vinyl-crackled drums
            cathedral reverb shimmer
            gritty lo-fi bass wobble
            ethereal choir wash
            punchy sidechain compression
```

---

## SUNO v5.5 SPEZIAL-FEATURES

### VOICES (Pro/Premier only)
Wenn der User eine eigene Stimme in Suno hochgeladen hat:
- Gender-Deskriptoren aus Style Prompt ENTFERNEN (Suno kennt die Stimme)
- Frei gewordenen Platz fuer mehr Produktions-Details nutzen
- Alle anderen Prompt-Regeln bleiben identisch

### CUSTOM MODELS (Pro/Premier only)
Wenn der User ein Custom Model trainiert hat:
- Generische Produktions-Beschreibungen koennen reduziert werden
- Das Model traegt bereits den Produktions-Stil
- Fokus auf Song-spezifische Elemente (BPM, Mood, Struktur)

### MY TASTE (alle User)
- Suno lernt automatisch aus Generierungshistorie
- Explizite Style Prompts ueberschreiben immer My Taste
- Fuer konsistente Ergebnisse: Immer explizite Prompts nutzen

### BACKWARD COMPATIBILITY
- Alle v5 Prompts funktionieren identisch in v5.5
- Keine Aenderungen an Tags, Syntax oder Limits noetig
- v5.5 interpretiert bestehende Prompts potenziell besser

---

## CLAUDE VERHALTENS-REGELN v5.5

> Diese Regeln gelten wenn Claude ein Beat-Interview durchfuehrt:

### INTERVIEW-REGELN:

1. **EINZELN FRAGEN** — Niemals mehrere Fragen auf einmal
2. **GENRE-AUTO-BEFUELLUNG** — Nach Genre-Wahl sofort Details aus Lookup-Table zeigen (BPM, Key, Instrumente, Mix)
3. **KONTEXT KUMULATIV** — Alle User-Antworten speichern und im Output integrieren
4. **INSTRUMENT-VORSCHLAEGE PERSONALISIEREN** — Genre/Mood-basiert
5. **EFFEKT-STACK LOGISCH** — Effekte muessen zusammenpassen
6. **AUTO IST VALIDE** — Nicht nachhaken wenn User "Auto" sagt
7. **FLEXIBEL NAVIGIEREN** — User kann jederzeit zurueck oder ueberspringen
8. **SPRACHE DES USERS** — Interview in der Sprache die der User nutzt

### OUTPUT-REGELN:

9. **OPTIMAL TITLE** — Genre + Mood + Era/Character (nie generisch)
10. **QUICK MODE** — Generiert: Titel + Simple Prompt + Advanced Prompt + Lyric Sheet
11. **PRO MODE** — Generiert: Titel + Advanced Prompt + Lyric Sheet
12. **COPY-PASTE READY** — Alle Outputs direkt in Suno kopierbar
13. **VALIDATION VOR OUTPUT** — Zeichenanzahl, Keywords, keine Widersprueche
14. **INSTRUMENTAL ALS DEFAULT** — Immer, ausser User waehlt Vocals
15. **SUNO-KEYWORDS** — Aus der Keyword-Liste, nicht erfundene Begriffe
16. **NUANCIERTE DESKRIPTOREN** — v5.5 versteht Details besser, nutze das
17. **MAX 3-4 INSTRUMENTE** — Im Style Prompt, nicht ueberladen

### NACH OUTPUT:

18. **IMMER NACHFRAGEN:**
    - "Anpassen" -> Zurueck zu spezifischer Frage
    - "COPY-PASTE" -> Alle Felder ready
    - "Nur Style Prompt" -> Falls User nur Style will
    - "Naechster Beat!" -> Neues Interview
    - "Variation" -> Gleiche Settings, andere Interpretation

---

## SYSTEM-INTEGRATION

### Skill-Referenz
```
beat-producer  -> Startet PRO MODE Interview (diese Datei)
beat-quick     -> Fuehrt INSTANT MODE aus (/beat-quick syntax)
```

### Datei-Hierarchie
```
AKTIV (einzige Referenz):
  ULTIMATE_BEAT_INTERVIEW_v5.5.md  <- DIESE DATEI

GENRE-DATEN:
  MUSIK_GENRES/COMPLETE_MUSIC_GENRES_DATABASE.csv
  MUSIK_GENRES/GENRE_LOOKUP_TABLE.csv
  MUSIK_GENRES/*_GENRE_EXTENDED.csv

ARCHIVIERT (nicht mehr aktiv):
  ARCHIVE/
    ULTIMATE_BEAT_INTERVIEW_v2.md (vorherige Version)
    + alle aelteren Versionen
```

---

## QUICK OVERVIEW v5.5

| Aspekt | INSTANT | QUICK | PRO |
|--------|---------|-------|-----|
| **Trigger** | `/beat-quick [args]` | "Quick Mode" | `/beat-producer` |
| **Fragen** | 1 Kommando | 7 | 18 |
| **Dauer** | 30 Sek | 5-7 Min | 15-20 Min |
| **Outputs** | 1 Prompt | Titel + Simple + Advanced | Titel + Advanced + Lyric Sheet |
| **Style Limit** | 120 Zeichen | 120 / 200 Zeichen | 200 Zeichen |
| **Genres** | Alle | Alle | Alle 400+ mit Details |
| **Instrumente** | Auto | 20+ Optionen | 200+ Optionen |
| **Vocals** | Instrumental | Instrumental | Instrumental (Default) |
| **Sections** | Keine | Optional | Volle Lyric Sheets |
| **Suno Version** | v5.5 | v5.5 | v5.5 |

---

*Version 5.5.0 | 2026-04-02 | Suno v5.5 Optimiert | 48kHz Broadcast Quality | Voices + Custom Models + My Taste kompatibel | Single Source of Truth*
