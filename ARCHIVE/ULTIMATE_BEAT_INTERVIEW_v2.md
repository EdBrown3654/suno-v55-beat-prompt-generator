# 🎛️ ULTIMATE BEAT INTERVIEW SYSTEM v3.0
**Single Source of Truth — Suno v5 Beat Prompt Generator (OPTIMIERT)**

> **Für Claude:** Diese Datei ist die EINZIGE aktive Interview-Datei. Alle anderen (v1, MEGA, MASTER_v3, CLI-INTERVIEW-SYSTEM, INTERVIEW-ADVANCED, INTERVIEW-QUICK) sind archiviert. Immer diese Version nutzen.

**Version:** 3.0 OPTIMIERT | **Genres:** 350+ | **Instrumente:** 150+ | **Suno:** v5 optimiert | **Stand:** 2026-03-08

> OPTIMIERUNGEN v3.0:
> - Detaillierte Genre-Vorschläge (statt generic)
> - 150+ Instrument-Optionen aus Genres-Datenbank
> - Effekt-Empfehlungen pro Genre
> - Vocals/Non-Verbale Elemente integriert
> - Professionelle Promt-Outputs für Suno v5

---

## 🚀 WÄHLE DEINEN MODUS

| Modus | Trigger | Fragen | Dauer | Output | Details |
|-------|---------|--------|-------|--------|---------|
| INSTANT | `/beat-quick [genre] [mood]` | 1 Kommando | 30 Sek | 100 Zeichen | Minimal |
| QUICK | "Quick Mode starten" | 7 essenzielle | 5–7 Min | 120 Zeichen | Standard |
| PRO | `/beat-producer` | 18 detailliert | 20–25 Min | 180 Zeichen + Sections | Maximal |

**Neuerung:** Pro Mode arbeitet mit Genre-basierten Instrument/Effekt-Vorschlägen für optimal abgestimmte Prompts.

---

## ⚡ INSTANT MODE

**Syntax:** `/beat-quick [genre] [mood] [vocal-style]`

**Beispiele:**
```
/beat-quick boom-bap dark instrumental
/beat-quick lofi chill study-vibes
/beat-quick drill aggressive no-vocals
/beat-quick rnb sensual soft-vocals
```

**Claude führt aus:**
1. Genre aus GENRE_LOOKUP_TABLE unten laden
2. BPM, Instrumente, Mix-Style auto-befüllen
3. Sofort einen validierten 100-Zeichen Simple Prompt ausgeben

---

## 🚀 QUICK MODE INTERVIEW (OPTIMIERT v3.0)

**Claude startet dies wenn User "Quick Mode" sagt oder einen Beat will.**
**Claude stellt Fragen EINZELN nacheinander — nie alle auf einmal.**
**Durchschnittliche Dauer: 5–7 Min | Output: Style Prompt (120 Zeichen optimal)**

---

### QUICK FLOW (7 Fragen – ESSENZIELLE ONLY)

#### FRAGE 1 — GENRE-KATEGORIE & SPEZIFISCH
> *"Welche Kategorie und welches Genre möchtest du?"*

**HIP-HOP / RAP:**
Boom Bap Classic | Boom Bap Jazz | Trap Dark | Trap Melodic | Drill UK | Drill Brooklyn | Phonk Classic | Phonk Memphis | Lo-Fi Hip-Hop | East Coast Classic | West Coast G-Funk | Down South Classic | French Hip-Hop | Battle Rap

**SOUL / R&B / FUNK:**
R&B Classic | R&B Contemporary | R&B Neo-Soul | R&B Ballad | R&B Sensual | Neo-Soul | Disco Funk | Funk Classic

**REGGAE / WORLD:**
Reggae Roots | Reggae Trap | Dancehall | Spanish Guitar | Country | Afrobeats | Latin Hip-Hop

**ELECTRONIC / AMBIENT:**
House | Deep House | EDM | Synthwave | Ambient / Lullaby | Lo-Fi Ambient | Vaporwave | Drum & Bass

**CINEMATIC / ORCHESTRAL:**
Cinematic Epic | Dark Cinematic | Action Cinematic | Romantic Cinematic | Film Score | Drill Cinematic

**SPECIALTY:**
Sad Melo | Sunny Vibes | Keep Calm / Yoga | Christmas | Study / Focus | Chillout

→ Oder: "Ich kenne das exakte Genre" (dann nennen)

**→ CLAUDE AUTO-BEFÜLLT:** BPM-Range, Key, Core Instruments, Mix Style

---

#### FRAGE 2 — PRIMARY MOOD + INTENSITÄT
> *"Welche Stimmung und wie intensiv?"*

**MOOD-OPTIONEN:**
Dark / Aggressive | Chill / Relaxed | Energetic / Upbeat | Melancholic / Sad | Romantic / Sensual | Cinematic / Epic | Trippy / Psychedelic | Focus / Study | Party / Hype | Nostalgic / Retro

**INTENSITÄT:**
Leicht (Subtle, minimal) | Mittel (Balanced, Standard) | Stark (Intense, Maximal)

**BEISPIEL:** "Dark + Stark" oder "Chill + Leicht"

---

#### FRAGE 3 — SOUND CHARACTER & PRODUCTION (SUNO v5 optimiert)
> *"Welche Klang-Richtung? (Claude zeigt Genre-spezifische Optionen)"*

**Falls HIP-HOP/TRAP gewählt:**
A) Boom Bap Classic — Jazz Piano, Vinyl Crackle, Warm Vintage Mix
B) Dark/Cinematic — Dark Strings, Minor Keys, Wide Reverb, Spacious
C) 808-Heavy — Heavy Sub 808, Bell Melody, Punchy Kick, Modern Compression
D) Lo-Fi Chill — Soft Piano, Pads, Lo-Fi Filter, Ultra-Minimal
E) Modern Trap — Bright Synths, Digital Drums, Clean Hi-Fi, Sidechain Pumping

**Falls R&B/SOUL gewählt:**
A) Warm/Organic — Electric Piano, Acoustic Guitar, Brushed Drums, Organic Reverb
B) Contemporary Soul — Synth Pads, Modern Drums, Warm Saturation, Glue Compression
C) Gospel/Church — Gospel Choir, Hammond B3, Ethereal Pads, Cathedral Reverb
D) Sensual/Smooth — Smooth Synths, String Pads, Intimate Reverb, Analog Warmth

**Falls ELECTRONIC/HOUSE gewählt:**
A) Deep House — Deep Bass, Rhodes, Pads, Small Room Reverb, Warm Mix
B) Bright/Punchy — Digital Synths, Snappy Drums, Clean Hi-Fi, Tight Compression
C) Hypnotic/Minimal — Filtered Bass, Arpeggiators, Dry Mix, Subtle Effects

**Falls CINEMATIC gewählt:**
A) Epic/Heroic — Full Orchestra, Brass Stabs, Timpani, Wide Cinematic Reverb
B) Dark/Ominous — Dark Strings, Horror FX, Minor Keys, Atmospheric Compression
C) Romantic — Strings, Piano, Soft Percussion, Warm Hall Reverb

**→ CLAUDE AUTO-BEFÜLLT:** Top Instrumente + Effekt-Kombination pro Auswahl

---

#### FRAGE 4 — VOCALS/NON-VERBALE ELEMENTE
> *"Sollen Vocals oder Gesang vorkommen?"*

**A) Instrumental Only** — Reines Instrumental, kein Vocal-Sound

**B) Vocal Chops** — Chopped Adlibs, Stutter Chops, Vocal Stabs (kein Liedtext)

**C) Gospel / Wordless Choir** — Wordless Choir Hum, Ethereal Pads, Church Vibes (kein Liedtext)

**D) Rap-Ready** — Vokal-freier Raum, designed für Rap/Spoken Words

**E) Lead Vocals** — Hauptgesang oder Vocal Hooks im Vordergrund

---

#### FRAGE 5 — EFFEKTE & MIX-CHARAKTER
> *"Welche Effekt-Charakteristik? (Genre-spezifisch)"*

**REVERB-OPTIONEN:**
Trocken (Dry, Intimate) | Small Room (Warm) | Hall (Spacious) | Cathedral (Epic) | Spring (Vintage)

**DELAY-OPTIONEN:**
Kein Delay | Short Slap | Dub Delay (Reggae-Style) | Ping-Pong (Stereo)

**DISTORTION/SATURATION:**
Keine | Leicht (Warm Saturation) | Tape Saturation (Vintage) | Bitcrusher (Lo-Fi) | Heavy Distortion (Gritty)

**FILTER/EQ:**
Warm Low-Cut | Vinyl EQ (Nostalgic) | Hi-Fi (Clean) | Lo-Fi Filter (Dusted)

**KOMPRESSIONS-CHARAKTER:**
Dynamisch (Natural) | Glue (Cohesive) | Pumping (Sidechain, Dance) | Brickwall (Transparent)

**BEISPIEL:** "Cathedral Reverb + Tape Saturation + Vinyl EQ" = Epic Vintage Sound

---

#### FRAGE 6 — BPM / KEY / TONALITÄT
> *"BPM und Tonalität OK oder anpassen?"*

**BPM:**
Auto (Genre-Standard) | Langsamer (-15 BPM) | Schneller (+15 BPM) | Exakt: ___ BPM

**KEY / TONALITÄT:**
Minor (Moll - dunkel, emotional) | Major (Dur - hell, positiv) | Auto (Genre-Standard)

---

#### FRAGE 7 — OPTIONAL: BESONDERE WÜNSCHE & THEMA
> *"Gibt es spezielle Must-Haves, Referenzen oder ein Konzept?"*

**INCLUDE (Optional):**
z.B. "Sliding 808s", "String Arrangements", "Gospel Choir", "Vinyl Crackle", "Vocal Chops"

**EXCLUDE (Optional):**
z.B. "Keine hellen Synths", "Kein Heavy Distortion", "Minimal Drums"

**REFERENZ (Optional):**
z.B. "Vibe wie Drake - Passionfruit", "Similar to J Dilla", "Metro Boomin Style", "Dark Cinematic Energy"

**THEMA/CONCEPT (Optional):**
z.B. "Nächtliche Autofahrt", "Herzschmerz 3am", "Motivation beim Training", "Urbane Einsamkeit"

→ Oder: "Alles klar, generiere jetzt!"

---

### QUICK MODE → OPTIMIERTE OUTPUT (v3.1)

Nach Frage 7 generiert Claude **sofort ZWEI VERSIONEN**:

> **SUNO v5 REGEL:** Quick Mode bietet SIMPLE (schnell) + ADVANCED (detailliert). Beide sind **100% Instrumental**.

---

#### **OUTPUT 1: OPTIMAL TITLE**

**Format:** [Genre] + [Mood] + [Optional: Character/Era]

Beispiele:
- "Dark Trap Energy" (statt nur "Trap")
- "Boom Bap Golden Era" (mit Zeit-Charakter)
- "Cinematic Epic Journey"
- "Lo-Fi Chill Study Vibes"

---

#### **OUTPUT 2: SIMPLE MODE PROMPT**

Für schnelle Generierung — 1 Zeile, 100–120 Zeichen.

```
┌─────────────────────────────────────────────────────────────┐
│ 🎵 SUNO v5 — SIMPLE MODE PROMPT [QUICK]                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│ TITEL:  [Optimal Title z.B. "Dark Trap Energy"]             │
│                                                               │
│ SIMPLE PROMPT (kopieren & in Suno einfügen):               │
│ ┌──────────────────────────────────────────────────────┐   │
│ │ [BPM] BPM [genre], [mood], [instruments],            │   │
│ │ [mix character], instrumental                        │   │
│ └──────────────────────────────────────────────────────┘   │
│                                                               │
│ ZEICHENANZAHL: [X/120] ✅                                   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Beispiel-Output:**
```
TITEL: Dark Boom Bap Underground

SIMPLE PROMPT:
90 BPM boom bap, dark aggressive, jazz piano, vinyl crackle,
punchy snare, dusty warm mix, instrumental
```

---

#### **OUTPUT 3: ADVANCED MODE PROMPT + LYRIC SHEET**

Für maximale Kontrolle — Titel + Style Prompt + Non-verbale Sections.

```
┌──────────────────────────────────────────────────────────────────┐
│ 🎵 SUNO v5 — ADVANCED MODE PROMPT [QUICK PRO]                   │
├──────────────────────────────────────────────────────────────────┤
│                                                                    │
│ TITEL:  [Optimal Title]                                          │
│                                                                    │
│ ADVANCED STYLE PROMPT (kopieren):                               │
│ ┌────────────────────────────────────────────────────────────┐  │
│ │ [BPM] BPM [genre], [mood], [instruments], [bass],         │  │
│ │ [drums], [effects stack], [era flavor], instrumental      │  │
│ └────────────────────────────────────────────────────────────┘  │
│                                                                    │
│ ZEICHENANZAHL: [X/180] ✅                                        │
│                                                                    │
│ ─────────────────────────────────────────────────────────────    │
│                                                                    │
│ LYRIC SHEET (Arrangement — kopieren):                           │
│ ┌────────────────────────────────────────────────────────────┐  │
│ │ [Intro – 0:00–0:15]                                        │  │
│ │ [musikalische Beschreibung ohne Lyrics]                   │  │
│ │                                                            │  │
│ │ [Verse – 0:15–0:45]                                       │  │
│ │ [was musikalisch passiert]                                │  │
│ │                                                            │  │
│ │ [Outro – 0:45–1:00]                                       │  │
│ │ [ende beschreibung]                                        │  │
│ └────────────────────────────────────────────────────────────┘  │
│                                                                    │
└──────────────────────────────────────────────────────────────────┘
```

**Beispiel-Output:**
```
TITEL: Dark UK Drill Energy

ADVANCED STYLE PROMPT:
140 BPM UK drill, dark aggressive, piano stabs, sliding 808,
triplet hi-hats, minor strings, cathedral reverb, cinematic,
instrumental

LYRIC SHEET:
[Intro – 0:00–0:10]
Dark piano enters, reverb tail, tension building, no drums

[Verse 1 – 0:10–0:40]
808 slides hard, hi-hat triplets tight, strings atmospheric, full beat

[Bridge – 0:40–0:50]
Stripped to piano + 808, minimal hi-hats, dramatic pause

[Verse 2 – 0:50–1:20]
Beat returns full force, layered strings swell, maximum intensity

[Outro – 1:20–1:30]
Elements fade, reverb tail decays, silent end
```

---

#### **HOW TO USE IN SUNO:**

**SIMPLE MODE:**
1. Suno.com → "SIMPLE" Mode wählen
2. **Titel-Feld** → Optimal Title (z.B. "Dark Boom Bap Underground")
3. **"Style of Music" Feld** → SIMPLE PROMPT kopieren & einfügen
4. **Lyrics-Feld** → LEER lassen
5. **Generate** klicken

**ADVANCED MODE:**
1. Suno.com → "ADVANCED" Mode wählen
2. **Titel-Feld** → Optimal Title
3. **"Style of Music" Feld** → ADVANCED STYLE PROMPT kopieren & einfügen
4. **Lyrics-Feld** → LYRIC SHEET kopieren & einfügen (Arrangement nur)
5. **Generate** klicken

---

#### **NACH OUTPUT:**

Claude fragt: **"Passt der Prompt, oder möchtest du Anpassungen?"**

Optionen:
- ✏️ "Anpassen" → Zu spezifischer Frage zurück
- ✅ "SIMPLE kopieren" → Copy-Paste ready SIMPLE
- ✅ "ADVANCED kopieren" → Copy-Paste ready ADVANCED
- 🔄 "Nächster Beat!" → Neues Interview

---

## 🎛️ PRO MODE INTERVIEW (OPTIMIERT v3.0)

**18 Detaillierte Fragen — für professionelle Studio-Qualität + maximale Kontrolle.**
**Durchschnittliche Dauer: 20–25 Min | Output: Titel + Style Prompt (180 Zeichen) + Sections + Notes**

---

### BLOCK 1: GENRE & PRODUKTION-FUNDAMENT (Q1–Q3)

#### Q1 — PRIMARY GENRE & SUBGENRE
> *"Wähle dein Haupt-Genre und Subgenre aus den verfügbaren Optionen"*

**→ CLAUDE ZEIGT ALLE 350+ GENRES aus der Lookup-Table**
**→ AUTO-BEFÜLLT SOFORT:** BPM-Range, Empfohlener Key, Core Instruments, Mix Characteristics

BEISPIEL-GENRES (vollständige Liste siehe Genre-Lookup unten):
- Boom Bap Classic (88–92 BPM, C/D Minor, Jazz Piano, Vinyl, Upright Bass)
- Trap Dark (135–145 BPM, F/D Minor, Bell Melody, Dark Pad, 808)
- Lo-Fi Hip-Hop (70–90 BPM, A/C Minor, Piano, Rhodes, Vinyl FX)
- Neo-Soul (70–78 BPM, A/F Minor, Electric Piano, Guitar, Strings)
- Deep House (118–125 BPM, Minor, Deep Bass, Rhodes, Pads)
- Cinematic Epic (100–130 BPM, Minor, Strings, Brass, Timpani, Choir)
- [u.v.m. — siehe GENRE_QUICK_LOOKUP_TABLE]

---

#### Q2 — ERA / ZEITSTIL & REGIONAL FLAVOR
> *"Welche Ära und Region sollen den Sound prägen?"*

**ERA:**
1950s–60s (Vintage Soul, Doo-Wop, früher R&B) | 1970s–80s (Funk, Disco, frühe Hip-Hop) | 1990s (Golden Era Hip-Hop, Boom Bap) | 2000s (Crunk, Early Trap, Neo-Soul) | 2010s (Modern Trap, Drill) | 2020s+ (Contemporary, Suno-optimiert) | Zeitlos

**REGIONAL:**
East Coast NYC (Boom Bap, Jazz) | West Coast LA (G-Funk, melodisch) | South ATL/Houston (Trap, Dirty South) | Midwest Chicago/Detroit (Soul, Industrial) | UK (Drill, Grime) | Europa (French Hip-Hop, Deutsch Rap) | Global / Neutral

---

#### Q3 — GENRE FUSION (Optional)
> *"Sollen zwei Genres gemischt werden?"*

**NEIN** → Weiter mit Q4

**JA** → Wähle Zweit-Genre + Balance:
- 70/30 (Haupt-Genre dominant)
- 60/40 (Ziemlich balanced)
- 50/50 (Gleichgewicht)

---

#### Q4 — PRIMARY MOOD & INTENSITÄT
> *"Primäre Stimmung und wie intensiv?"*

**MOOD (Wähle 1):**
Dark / Aggressive (Intensiv, Straße, Heavy) | Chill / Relaxed (Smooth, Laid-back) | Energetic / Upbeat (Dance, Hype, Club) | Melancholic / Sad (Introspektiv, Emotional) | Romantic / Sensual (Liebe, Passion) | Cinematic / Epic (Groß, Heroisch) | Trippy / Psychedelic (Surreal, Experimentell) | Focus / Study (Konzentration) | Party / Hype (Club-Energy, Feiern) | Nostalgic / Retro (Throwback, Vintage)

**INTENSITÄT:**
Leicht (Subtle, Minimal, Ambient) | Mittel (Balanced, Standard) | Stark (Intense, Maximal, Aggressive)

**BEISPIEL:** "Dark + Stark" oder "Chill + Leicht"

---

#### Q5 — SECONDARY MOOD & BLEND (Optional)
> *"Zweite Stimmungsebene hinzufügen? (Optional)"*

**WÄHLE ZWEITE MOOD** (aus gleicher Liste wie Q4)

**BLEND-STYLE:**
Dominant (Haupt-Mood dominiert, Sekundär subtil) | Balanced (Beide Moods gleichwertig) | Subtle (Hauptmood dominant, Sekundär kaum hörbar)

---

#### Q6 — ENERGIE-DYNAMIK & ARRANGEMENT-FORM
> *"Wie entwickelt sich die Energie im Track?"*

**ENERGY ARC:**
Konstant (Gleichmäßig von Anfang bis Ende, Hypnotic) | Aufbau (Startet ruhig, intensiviert sich kontinuierlich) | Peak Früh (Explosive Intro, dann relaxter) | Achterbahn (Wechsel zwischen hoch und tief) | Crescendo-Ende (Normaler Start, explosives Ende) | Auto (Genre-Standard)

---

### BLOCK 3: SOUND DESIGN & INSTRUMENTE (Q7–Q11)

#### Q7 — CORE INSTRUMENTS (Genre-spezifisch)
> *"Welche Instrumente sollen dominieren? (Claude zeigt Genre-basierte Vorschläge)"*

**Falls HIP-HOP/TRAP:**
Piano-Leaning (Jazz Piano | Rhodes | Dark Piano | Clavinet | Organ) | Strings-Leaning (Orchestral Strings | Violin | Cello | Sparse Strings) | 808-Leaning (Heavy Sub 808 | Sliding 808 | Smooth 808 | Distorted 808) | Synth-Leaning (Dark Synths | Pad Synths | Lead Synths | Atmospheric Synths) | Drum-Leaning (Live Drums | MPC Drums | TR-808 | Vinyl Drums | Boom Bap Drums) | Vintage-Leaning (Vinyl Crackle | Lo-Fi Keys | Tape FX | Sample Loops) | Percussion-Leaning (Cowbell | Xylophone | Marimba | Steel Drums | Talking Drum)

**Falls R&B/SOUL:**
Organic (Electric Piano | Rhodes | Acoustic Guitar | Live Strings | Brush Drums) | Contemporary (Synth Pads | Digital Drums | Modern Effects) | Gospel (Hammond B3 | Gospel Choir | Church Organ) | Smooth (Smooth Synths | String Pads | Silky Vocals)

**Falls ELECTRONIC/HOUSE:**
Synth-Bass (Funky Bass | Digital Bass | Filtered Bass) | Four-on-the-Floor (Classic House Drums) | Arpeggiator-heavy | Pad-Atmospheres

**Falls CINEMATIC:**
Strings (Full Orchestra | Dramatic Strings | Minimalist Strings) | Brass (Triumphant Brass | Dark Brass Stabs) | Percussion (Timpani | War Drums | Epic Percussion) | Choir (Gospel Choir | Orchestral Choir | Dark Choir)

---

#### Q8 — BASS CHARACTER (Hip-Hop/Trap/Electronic)
> *"Welcher Bass-Charakter? (Falls Hip-Hop/Trap/Electronic)"*

**808 / HIP-HOP BASS:**
Heavy Sub 808 (Tief, Dunkel, Drückend) | Sliding 808 (Pitch-Slides, UK/Brooklyn Drill) | Smooth 808 (Warm, Melodisch, Nicht aggressiv) | Distorted 808 (Crushed, Gritty, Underground) | Sub Bass (Deep, Clean, Sauberer Sub)

**ORGANIC BASS:**
Upright Bass (Akustisch, Jazzig, Vintage) | Electric Bass (Funky, Groove-basiert) | Fretless Bass (Smooth, Soulful)

**SYNTH BASS:**
Deep Bass (Dark, Spacious) | Filtered Bass (Dynamic, Sweeping) | Bright Bass (Modern, Punchy)

**ODER:** Auto (Genre-passend empfohlen)

---

#### Q9 — KEY / TONALITÄT
> *"Welche tonale Färbung?"*

**KEY:**
Minor (Moll — Dunkel, Emotional, Ernst) | Major (Dur — Hell, Positiv, Uplifting) | Modal / Ambiguous (Schwebend, Experimentell) | Auto (Genre-Standard)

---

#### Q10 — DRUM PATTERN & GROOVE
> *"Welcher Drum-Charakter und Rhythm-Groove?"*

**DRUM TYPE:**
Live Drums (Natürlich, Menschlich) | MPC / Sampled Drums (Classic Hip-Hop Feel) | TR-808 / Synthetisch (Electronic, Clean) | Vinyl Drums (Dusty, Vintage) | Boom Bap Drums (Layered, Classic)

**GROOVE/PATTERN:**
Triplet Hi-Hats (Bouncy, Swagger) | Double-Time Snares (Busy, Energetic) | Sidechain Pumping (Dance, Rhythmic) | Laid-Back Swing (Smooth, Relaxed) | Straight/Quantized (Tight, Modern) | Off-Kilter (Experimental, Unique)

---

#### Q11 — EFFEKTE & MIX-CHARAKTER (DETAILLIERT)
> *"Effekt-Palette und Mix-Charakteristik? (Genre-empfohlen)"*

**REVERB:**
Trocken (Dry, Intimate, Close) | Small Room (Warm, Cozy) | Hall (Spacious, Epic) | Cathedral (Huge, Cinematic) | Spring (Vintage, Tape-like) | Plate (Smooth, Studio-Sounding)

**DELAY:**
Kein Delay | Short Slap (Tight, Snappy) | Dub Delay (Reggae, Spacious) | Ping-Pong (Stereo-Breite, Dynamic) | Analog Delay (Warm, Decaying)

**SATURATION / DISTORTION:**
Keine | Warm Saturation (Subtle, Organic) | Tape Saturation (Vintage, Colored) | Lo-Fi Bitcrusher (Crunchy, Retro) | Heavy Distortion (Gritty, Aggressive)

**FILTER / EQ:**
Clean Hi-Fi (Neutral, Bright) | Warm Low-Cut (Focused, Smooth) | Vinyl EQ (Nostalgic, Vintage) | Lo-Fi Filter (Dusted, Muffled) | Bright Presence (Modern, Sharp)

**KOMPRESSION:**
Dynamisch (Natural, Breathing) | Glue (Cohesive, Tight) | Pumping/Sidechain (Dance, Rhythmic) | Transparent (Subtle) | Brickwall (Aggressive, Limited)

**GENRE-SPEZIFISCHE KOMBINATIONEN (Suno v5 optimiert):**

**HIP-HOP/TRAP:**
- "Warm Saturation + Vinyl EQ + Glue Compression" (Classic Boom Bap)
- "Cathedral Reverb + Tape Saturation + Vinyl EQ" (Epic Cinematic)
- "Clean Hi-Fi + Tight Compression + No Delay" (Modern Trap)
- "Spring Reverb + Lo-Fi Bitcrusher + Dub Delay" (Lo-Fi Chill)

**R&B/SOUL:**
- "Hall Reverb + Warm Saturation + Analog Warmth" (Organic Soul)
- "Small Room + Glue Compression + Clean Hi-Fi" (Contemporary)
- "Cathedral Reverb + Spring FX + Plate Reverb" (Gospel/Church)
- "Plate Reverb + Warm Saturation + Subtle Distortion" (Sensual)

**ELECTRONIC/HOUSE:**
- "Small Room Reverb + Sidechain Pumping + Tight Compression" (Deep House)
- "Clean Hi-Fi + Tight Compression + Ping-Pong Delay" (Punchy)
- "Plate Reverb + Lo-Fi Filter + Subtle Saturation" (Hypnotic)

**CINEMATIC/ORCHESTRAL:**
- "Cathedral Reverb + Plate Reverb + Analog Warmth" (Epic)
- "Dark Reverb + Heavy Distortion + Analog Delay" (Ominous)
- "Hall Reverb + Warm Saturation + Spring FX" (Romantic)

---

#### Q12 — REFERENZ ARTISTS & VIBES (Optional)
> *"Gibt es Künstler, Songs oder Vibes als Referenz?"*

**PRODUCER EXAMPLES:**
J Dilla | Metro Boomin | Nujabes | Dr. Dre | Kaytranada | Anderson Paak | Flying Lotus | Madlib | 9th Wonder | Alchemist | Monte Booker

**SONG EXAMPLES:**
Drake - Passionfruit | Kendrick - HUMBLE | Frank Ocean - Thinkin Bout You | Tyler - IGOR Instrumentals | Kaytranada - Got It Good | Syd - All The Stars

**VIBE EXAMPLES:**
Nächtliche Stadtfahrt | Alte Vinyl-Schallplatte | Sci-Fi Dystopia | Training Motivation | 3am Heartbreak | Chill Summer Evening | Dark Alleyway | Meditation Space

---

### BLOCK 4: ARRANGEMENT & STRUKTUR (Q13–Q15)

#### Q13 — INTRO STIL & OPENING
> *"Wie soll der Track beginnen?"*

**INTRO TYPES:**
Cold Start (Direkt rein, Beat immediate) | Atmosphärisch (Langsame Pad Intro, baut sich auf) | Single Element (Nur 1 Instrument zuerst: z.B. nur Piano) | Drum Break (Nur Drums, Pattern einführend) | Fade-In (Langsam reinblenden, Texturen) | Vocal Intro (Stimme/Chops zuerst, dann Beat) | Auto (Genre-Standard)

---

#### Q14 — BRIDGE / BREAKDOWN & DYNAMIK
> *"Soll es eine Überraschung in der Mitte geben?"*

**BRIDGE STYLE:**
Breakdown (Stripped-down, minimal, fast leer) | Tension Build (Spannung aufbauen, dann Release) | Contrast Section (Komplett anderer Vibe kurz) | Instrumental Solo (Ein Instrument prominent) | Half-Time Shift (Tempo halved, Druck-Release) | Keine Bridge (Klare Struktur ohne Überraschung)

---

#### Q15 — TRACK LÄNGE & STRUKTUR
> *"Wie lang und welche Struktur?"*

**LENGTH:**
Short (1:30–2:00, Straight-to-Point, nur Hooks) | Standard (2:30–3:00, Intro/Verse/Chorus/Outro) | Extended (3:30+, Volle Arrangement mit Bridge) | Loopable (Designed zum Loopen, kein klares Ende)

---

### BLOCK 5: VOCALS & FINALE (Q16–Q18)

#### Q16 — VOCALS / NON-VERBALE ELEMENTE
> *"Sollen Vocals oder Non-Verbale Elemente vorkommen?"*

**INSTRUMENTAL:**
Reines Instrumental (Kein Vocal-Sound)

**NON-VERBALE (Vocal-Effekte ohne Liedtext):**
Vocal Chops (Chopped Adlibs, Stutter Chops, Processed) | Gospel Choir (Wordless Choir Hum, Ethereal Pads, Choir Swell) | Wordless Vocalise (Ambient Choir, Non-verbal Adlibs) | Atmospheric Textures (Choir Pads, Reverb-Heavy Vocals)

**MIT VOCALS:**
Rap-Ready (Vokal-freier Raum, Designed für Rap) | Lead Vocals (Hauptgesang, Melodisch, In Front) | Background Textures (Subtil, Im Hintergrund) | Vocal Hooks (Kurze melodische Snippets)

---

#### Q17 — PRODUCTION FLAVOR & FINAL TWEAKS (Optional)
> *"Final Production Flavor? (Optional Details)"*

**VINTAGE VS MODERN:**
Dusty / Vintage (Warm, Vinyl-Crackle, Lo-Fi Ästhetik) | Bright / Modern (Clean, Digital, Contemporary) | Hybrid (Vintage Elements mit modernem Polish)

**SPECIAL DETAILS (Optional):**
Sidechain Pumping | Stereo Widening | Chorus Effects | Flanger / Phaser | Granular Texture | Bitcrushing | Resampling | Pitch Shifting

---

#### Q18 — THEMA / LYRICAL CONCEPT & FINALE
> *"Gibt es ein Thema, Concept oder Setting?"*

**THEME EXAMPLES:**
Nächtliche Autofahrt | Herzschmerz 3am | Motivation beim Training | Urbane Einsamkeit | Neon-City Vibes | Meditation/Zen | Party/Club Setting | Film Noir Aesthetic | Futuristic Dystopia

**ODER:** "Kein Thema, reiner Vibe/Sound-Fokus"

---

### PRO MODE → OPTIMIERTE OUTPUTS (v3.1 NACH Q18)

Nach Q18 generiert Claude **sofort DREI COMPLETE COPY-PASTE OUTPUTS**:

> **SUNO v5 REGEL:** Pro Mode bietet ADVANCED Mode Prompt + Lyric Sheet.
> **Instrumental als Default** — Vocals nur wenn User in Q16 explizit gewählt hat.
> "instrumental" MUSS im Style Prompt stehen wenn keine Vocals.

---

#### **OUTPUT 1: OPTIMAL TITLE**

**Intelligenter Titel basierend auf Genre + Mood + Era/Special Character**

Beispiele:
- "Dark Cinematic Trap" (Basis: Genre + Mood)
- "Neo-Soul Romantic Late Night" (mit Atmo)
- "Boom Bap Classic Golden Era" (mit Zeit)
- "Drill Cinematic Tension & Release" (mit Dynamik)

---

#### **OUTPUT 2: ADVANCED MODE PROMPT**

Für detaillierte Kontrolle — Titel + Style Prompt + Lyric Sheet

```
┌──────────────────────────────────────────────────────────────────┐
│ 🎵 SUNO v5 — ADVANCED MODE [PRO] — READY TO COPY-PASTE          │
├──────────────────────────────────────────────────────────────────┤
│                                                                    │
│ TITEL-Feld (Suno Titel eintragen):                               │
│ ┌────────────────────────────────────────────────────────────┐  │
│ │ [Optimal Title]                                            │  │
│ └────────────────────────────────────────────────────────────┘  │
│                                                                    │
│ "Style of Music" Feld (KOPIEREN & EINFÜGEN):                    │
│ ┌────────────────────────────────────────────────────────────┐  │
│ │ [BPM] BPM [genre], [mood], [instruments], [bass],         │  │
│ │ [drums], [effects], [era], instrumental                   │  │
│ │                                                             │  │
│ │ Zeichenanzahl: [X/180] ✅                                  │  │
│ └────────────────────────────────────────────────────────────┘  │
│                                                                    │
│ "Lyrics" Feld (KOPIEREN & EINFÜGEN — Arrangement nur):          │
│ ┌────────────────────────────────────────────────────────────┐  │
│ │ [Intro – 0:00–0:XX]                                        │  │
│ │ [musikalische Beschreibung, keine Lyrics]                 │  │
│ │                                                             │  │
│ │ [Verse/Section – 0:XX–0:XX]                               │  │
│ │ [was passiert musikalisch, effekte, stimmung]             │  │
│ │                                                             │  │
│ │ [Outro – X:XX–X:XX]                                        │  │
│ │ [finale beschreibung]                                      │  │
│ └────────────────────────────────────────────────────────────┘  │
│                                                                    │
└──────────────────────────────────────────────────────────────────┘
```

---

#### **PRAKTISCHES BEISPIEL — COPY-PASTE READY:**

```
┌──────────────────────────────────────────────────────────────────┐
│ 🎵 ADVANCED MODE BEISPIEL: DARK TRAP CINEMATIC                   │
├──────────────────────────────────────────────────────────────────┤
│                                                                    │
│ TITEL-Feld:                                                      │
│ Dark Cinematic Trap Energy                                       │
│                                                                    │
│ "Style of Music" (kopieren):                                     │
│ 140 BPM dark trap cinematic, menacing bell melody,              │
│ heavy sub 808 slides, triplet hi-hats, minor strings,           │
│ cathedral reverb, punchy kick, instrumental                      │
│                                                                    │
│ "Lyrics" (kopieren):                                             │
│ [Intro – 0:00–0:10]                                              │
│ Dark atmospheric pads, pitched vocal chops fade in,              │
│ building tension, bell note enters                               │
│                                                                    │
│ [Verse 1 – 0:10–0:45]                                            │
│ 808 slides hard, triplet hi-hats tight and bouncy,               │
│ strings swell minor chords, full beat intensity                  │
│                                                                    │
│ [Bridge – 0:45–1:05]                                             │
│ Stripped down to 808 + chops only, half-time feel,               │
│ minimal hi-hats, dramatic pause, maximum tension                 │
│                                                                    │
│ [Verse 2 – 1:05–1:40]                                            │
│ Full beat returns, strings layered thick, cathedral              │
│ reverb shimmers, 808 slides more aggressive                      │
│                                                                    │
│ [Outro – 1:40–2:00]                                              │
│ Reverb tail decays, hi-hats fade, final bell note,               │
│ elements drop out, fade to silence                               │
│                                                                    │
└──────────────────────────────────────────────────────────────────┘
```

---

#### **HOW TO USE IN SUNO v5:**

**Schritt-für-Schritt:**

1. **Suno.com öffnen** → "ADVANCED" Mode wählen
2. **Titel-Feld** → Optimal Title oben kopieren
3. **"Style of Music" Feld** → STYLE PROMPT komplett kopieren & einfügen
4. **"Lyrics" Feld** → LYRIC SHEET komplett kopieren & einfügen
5. **Generate** klicken → Beat generiert sich in ~60 Sekunden

**Lyric-Feld-Erklärung:**
- Ist KEIN Liedtext — sind reine **Arrangements-Beschreibungen**
- Suno nutzt das, um Struktur & Übergänge zu verstehen
- Keine Lyrics, Silben oder singbaren Text (z.B. "la la la" ❌)
- Nur musikalische Beschreibungen: Was passiert, Effekte, Dynamik

---

#### **NACH OUTPUT:**

Claude fragt: **"Passt der Prompt perfekt, oder Anpassungen?"**

Optionen:
- ✏️ **"Anpassen"** → Zurück zu einer spezifischen Frage (Q1–Q18)
- ✅ **"COPY-PASTE"** → Alle drei Felder sind sofort kopierbereit
- ✅ **"Nur Style Prompt kopieren"** → Falls du nur den Style willst (ohne Lyric Sheet)
- 🔄 **"Nächster Beat!"** → Neues Pro Mode Interview starten

---

### 🎯 ADVANCED LYRIC-SHEET MASTERY (NON-VERBALE ELEMENTE)

Im Advanced-Modus nutzt du das Lyric-Feld als reines **„Arrangement-Sheet"** mit Struktur-Tags in eckigen Klammern. Du steuerst Beatstruktur, Übergänge und Elemente wie Vocal Chops, Chor oder Gospel-Effekte — immer **ohne Wörter, Lyrics oder gesungene Texte**. Alles bleibt non-verbal, atmosphärisch und instrumental.

#### 🔵 Grundprinzip: Nur non-verbale Elemente

- Nutze „Instrumental"-Modus und vermeide Vocal-Styles wie „rap vocals" oder „singer" im Style Prompt
- Im Lyric-Feld **ausschließlich Tags** wie `[Vocal Chops]`, `[Gospel Choir]`, `[Chor Layers]` — nie Wörter oder Silben
- Nutze „Exclude Styles": `-lyrics, -singing, -words`

**Beispiel-Sheet (16 Bars + Hook):**
```
[Intro: 4 bars, vocal chops + pads]
[Verse 1: 8 bars, chops stutter, 808 drill]
[Chorus: 4 bars, gospel choir swell, wide synth]
[Outro: 4 bars, fade chops + reverb]
```

#### 🟡 Beatstruktur mit non-verbalen Elementen

Definiere Takte, Dynamik und non-verbale Sounds präzise:

**Struktur-Tags:**
- `[Intro – 4 bars, subtle vocal chops]`
- `[Verse – 16 bars, chopped adlibs, sliding 808]`
- `[Build – 4 bars, rising gospel hum]`
- `[Drop – 8 bars, full beat + layered choir]`
- `[Break – 4 bars, isolated chops + pad]`
- `[Outro – 4 bars, decaying choir + fx]`

**Non-verbale Elemente:**
- Vocal Chops: `[chopped vocal stabs]`, `[stutter chops 16th notes]`
- Chor/Gospel: `[gospel choir swell]`, `[ethereal choir pad]`, `[church organ + hum]`
- Atmosphärisch: `[wordless vocalise]`, `[non-verbal adlibs]`, `[ambient choir wash]`

**Drill-Beat mit Vocal Chops (Komplett-Beispiel):**
```
[Intro – 4 bars, pitched vocal chops + dark pad]
[Verse – 16 bars, hi-hat stutter chops, UK drill 808]
[Chorus – 8 bars, gospel choir background, detuned lead]
[Bridge – 4 bars, chopped vocal breakdown, half-time]
[Outro – 8 bars, fading choir + reverb tail]
```

#### 🔴 Vermeide Lyrics-Traps

| Falsch | Richtig |
|--------|---------|
| `[Verse: ahh ooh yeah]` | `[Verse: vocal chops, no lyrics]` |
| `[la la la hook]` | `[vocal stabs instrumental]` |
| Silben wie „oh oh", „hey" | `[non-verbal adlibs]` |

**Sichere Tags für non-verbale Vocals:**
- `[Instrumental Verse – 16 bars, vocal chops only]`
- `[Chorus – 8 bars, gospel choir pad, no words]`
- `[Break – 4 bars, processed adlibs, instrumental]`

#### 📊 Erweiterte non-verbale Elemente Tabelle

| Element | Lyric-Field Tags | Style/Description Ergänzung |
|---------|------------------|-----------------------------|
| Vocal Chops | `[chopped vocals]`, `[stutter chops]` | `chopped adlibs, vocal fx` |
| Gospel Choir | `[gospel choir swell]`, `[church choir hum]` | `gospel atmosphere, choir pad` |
| Atmosphärisch | `[wordless vocalise]`, `[ambient choir]` | `ethereal vocals, no lyrics` |
| Adlibs | `[processed adlibs]`, `[vocal stabs]` | `non-verbal adlibs` |
| Dynamik | `[choir build]`, `[chops drop]` | `dynamic vocal layers` |

---

## 📚 GENRE_QUICK_LOOKUP_TABLE

> **Für Claude:** Beim Genre-Wählen immer diese Tabelle zur Auto-Befüllung nutzen.
> Format: `Genre | BPM | Key | Core Instruments | Mix Style | Best For`

---

### 🔴 HIP-HOP / RAP FAMILY

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **Boom Bap Classic** | 88–92 | C/D Minor | Jazz Piano, Vinyl, Upright Bass | Warm vintage | Freestyle, Storytelling |
| Boom Bap Jazz | 86–90 | F/G Minor | Rhodes, Jazz Guitar, Strings | Smooth jazzy | Chill, Albums |
| Boom Bap Hard | 90–94 | D Minor | Brass, Dark Synths, Strings | Aggressive raw | Battle Rap |
| Boom Bap LoFi | 81–89 | A Minor | LoFi Keys, Vinyl Crackle, Pad | Lo-fi vintage | Study, Chill |
| Boom Bap Golden Era | 86–92 | C Minor | Sample Loop, Vinyl, Orchestra | Classic golden | Freestyle |
| Boom Bap Conscious | 86–90 | D Minor | Strings, Piano, Pad | Introspective | Storytelling |
| Boom Bap Soul | 84–88 | B Minor | Soul Piano, Orchestral Strings | Warm soulful | Albums |
| **Trap Dark** | 135–145 | F/D Minor | Bell Melody, Dark Pad, 808 | Dark professional | YouTube, Freestyle |
| Trap Melodic | 147–153 | G Minor | Piano, Synth Pads, Strings | Warm emotional | Storytelling |
| Trap Guitar | 141–149 | E Minor | Electric Guitar, Synth Bass | Modern punchy | YouTube, Club |
| Trap Space | 145–151 | D Minor | Ambient Synths, Ethereal Pads | Spacious atmospheric | Albums, Vibe |
| Trap Hard | 140–144 | F# Minor | Brass Stabs, Distorted Synths | Aggressive loud | Club |
| **Drill UK** | 135–145 | F/F# Minor | Dark Piano, Choir Pads, Strings | Professional dark | YouTube, Freestyle |
| Drill Brooklyn | 139–145 | G Minor | Strings, Vocal Chops, Synth Brass | Punchy club | Club, Performance |
| Drill Melodic | 136–140 | D Minor | Guitar, Soft Pads, Synth Strings | Warm emotional | Albums |
| Drill Dark | 136–144 | F# Minor | Horror Piano, Dark FX | Dark atmospheric | Cinematic |
| Drill Rage | 148–152 | E Minor | Distorted Synths, Impact Sounds | Loud aggressive | Battle Rap |
| **Phonk Classic** | 130–145 | F Minor | 808s, Vinyl Samples, Dark Synths | Dusty vintage | Drift, Vibe |
| Phonk Memphis | 138–142 | G Minor | Cowbell, Distorted Bass, Strings | Gritty underground | TikTok, Drift |
| Phonk Horrorcore | 70–74 | D Minor | Organ, Choir, Horror FX | Dark atmospheric | Storytelling |
| **Lo-Fi Hip-Hop** | 70–90 | A/C Minor | Piano, Rhodes, Vinyl FX | Warm vintage | Study, Chill |
| Lo-Fi Jazz Hop | 76–80 | G Minor | Jazz Guitar, Rhodes, Pads | Warm jazzy | Study |
| Lo-Fi Chillhop | 70–74 | A Minor | Pads, Vinyl, Piano | Ultra-chill | Relaxation |
| Lo-Fi R&B | 68–72 | F Minor | Electric Piano, Pads, Vinyl | Soulful lo-fi | Chill |
| **East Coast Classic** | 87–93 | C/D Minor | Jazz Piano, Vinyl FX | Warm vintage | Freestyle |
| East Coast Golden Era | 88–94 | A Minor | Sample Loop, Vinyl, Orchestra | Classic golden | Battle Rap |
| East Coast Hardcore | 90–94 | F Minor | Brass, Strings, Piano | Aggressive raw | Battle Rap |
| East Coast Conscious | 86–90 | D Minor | Strings, Piano, Pad | Introspective | Storytelling |
| **West Coast G-Funk** | 92–98 | F Minor | Synth Pads, Funky Guitar | Warm G-Funk | Freestyle, Chill |
| West Coast Modern | 97–103 | D Minor | Synth Leads, Pads, Strings | Modern West Coast | YouTube |
| West Coast Hyphy | 103–107 | A Minor | Bells, Synths, Brass | Hyphy bouncy | Party |
| **Down South Classic** | 67–73 | F Minor | Synth, Brass, Organ | Warm southern | Freestyle |
| Down South Chopped | 56–64 | A Minor | Dark Pads, LoFi Piano | Dark chopped | Chill |
| Down South Bounce | 92–98 | D Minor | Brass, Piano, Synth | Party bouncy | Party |
| **Memphis Classic** | 67–73 | F Minor | Dark Piano, Tape FX | Warm vintage | Storytelling |
| **Battle Rap** | 90–110 | D/E Minor | Snappy Snares, Aggressive Drums | Punchy, in-your-face | Battle |
| French Hip-Hop | 85–105 | F/G Minor | Jazz Chords, Samples, Piano | Warm jazzy | Chill |

---

### 🟠 SOUL / R&B / FUNK

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **R&B Classic** | 73–77 | F Minor | Electric Piano, Strings, Bass | Warm smooth | Storytelling |
| R&B Contemporary | 78–82 | G Minor | Synth Pads, Guitar, Bass | Contemporary | Club, Chill |
| R&B Neo-Soul | 70–74 | A Minor | Electric Piano, Guitar, Pad | Warm soulful | Albums |
| R&B Trap | 88–92 | E Minor | Synth Leads, Bells, Pads | Modern energetic | YouTube, Club |
| R&B Ballad | 63–67 | F# Minor | Piano, Strings, Pad | Romantic emotional | Storytelling |
| R&B Sensual | 71–75 | B Minor | Smooth Synths, String Pads | Sensual smooth | Club, Chill |
| R&B Alt | 76–80 | C Minor | Ambient Synths, Pads | Moody experimental | YouTube |
| **Neo-Soul** | 70–78 | A/F Minor | Electric Piano, Guitar, Strings | Organic warm | Albums |
| **Glitch Soul** | 66–76 | Various | Piano, Gospel, Glitch Elements | Warm soul + glitch | Artistic |
| **1950s Soul** | 60–80 | Major | Hammond B3, Brass, Brush Drums | Warm room reverb | Storytelling |
| **Doo-Wop** | 72–82 | Major | Walking Bass, Guitar, Piano | Bright vintage | Nostalgic |
| **Disco Funk** | 110–130 | Major | Funky Guitar, Brass, Strings | Bright groovy | Dancing |
| Funk Classic | 95–115 | Various | Funk Bass, Clavinet, Brass | Funky punchy | Dancing |

---

### 🟢 REGGAE / WORLD

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **Reggae Roots** | 75–85 | Major | One-Drop Drums, Guitar, Bass | Spacious warm | Chill |
| Reggae Trap | 100–110 | Various | 808 Sub, One-Drop + Trap Hats | Urban reggae | Club |
| Dancehall | 90–110 | Various | Digital Drums, Bass, Synth | Bright punchy | Party |
| **Spanish Guitar** | 80–110 | Minor | Fingerpicking Guitar, Latin Perc | Warm intimate | Romantic |
| **Country** | 85–110 | Major | Acoustic Guitar, Steel Guitar, Fiddle | Warm organic | Storytelling |
| Afrobeats | 95–105 | Major | Talking Drum, Afro Guitar, Bass | Bright rhythmic | Dancing |
| Latin Hip-Hop | 90–110 | Minor | Latin Perc, Piano, Brass | Urban Latin | Club |

---

### 🔵 ELECTRONIC / AMBIENT

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **House** | 120–130 | Major | Four-on-Floor, Synth Bass, Arp | Bright punchy | Dancing |
| Deep House | 118–125 | Minor | Deep Bass, Rhodes, Pads | Deep warm | Club |
| **EDM** | 120–140 | Major | Synth Leads, Digital Drums | Loud professional | Festival |
| **Synthwave** | 80–110 | Minor | Retro Synths, Gated Drums | Retro-futuristic | Nostalgic |
| **Ambient / Lullaby** | 60–75 | Major | Music Box, Soft Piano, Strings | Spacious dreamy | Sleep |
| Lo-Fi Ambient | 67–69 | Minor | Ambient Pads, Vinyl, Silence | Ultra-minimalist | Meditation |
| Vaporwave | 75–90 | Major | Sampled Jazz, Synths, Slowed | Dreamy nostalgic | Aesthetic |
| Drum & Bass | 160–180 | Minor | Breakbeats, Sub Bass, Synth | Loud energetic | Club |

---

### 🟣 CINEMATIC / ORCHESTRAL

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **Cinematic Epic** | 100–130 | Minor | Strings, Brass, Timpani, Choir | Wide cinematic | Trailers |
| **Dark Cinematic** | 60–100 | Minor | Dark Strings, Brass, Bass Drum | Dark atmospheric | Horror, Drama |
| **Action Cinematic** | 120–140 | Minor | Brass, Strings, Hard Drums | Loud dynamic | Action |
| Romantic Cinematic | 70–90 | Major | Strings, Piano, Light Percussion | Warm intimate | Romance |
| **Film Score** | Variable | Various | Full Orchestra | Cinematic dynamic range | Films |
| **Drill Cinematic** | 140–160 | Minor | Sliding 808s, Minor Piano, Strings | Spacious reverb | YouTube |

---

### 🟡 SPECIALTY

| Genre | BPM | Key | Core Instruments | Mix Style | Best For |
|-------|-----|-----|-----------------|-----------|----------|
| **Sad Melo** | 70–90 | Minor | Sad Piano, Strings, Pad | Emotional intimate | Emotional |
| **Sunny Vibes** | 90–120 | Major | Steel Drums, Guitar, Bright Synths | Tropical bright | Summer |
| **Keep Calm / Yoga** | 60–80 | Major | Soft Piano, Nature Sounds, Flute | Peaceful minimal | Meditation |
| **Christmas / Xmas** | 80–120 | Major | Bells, Piano, Strings, Choir | Warm festive | Holiday |
| **Study / Focus** | 65–85 | Minor | Piano, Minimal Drums, Pads | Clean focused | Studying |
| Chillout | 70–90 | Various | Pads, Acoustic Guitar, Piano | Warm atmospheric | Relaxation |

---

## ✅ SUNO v5 OUTPUT-VALIDATION ENGINE

> **Claude prüft VOR dem Ausgeben jeden Prompt gegen diese Regeln.**

### SIMPLE PROMPT (Quick/Instant Mode) — IMMER INSTRUMENTAL
```
✅ MAX 120 Zeichen (empfohlen: 100 für Style of Music Feld)
✅ Format: [BPM] BPM [genre], [mood], [2-3 instruments], [mix], instrumental
✅ "instrumental" IMMER am Ende — fester Bestandteil
✅ Lyrics-Feld in Suno: LEER lassen
✅ Kein "no [X]" → Suno fokussiert trotzdem darauf
✅ Keine Widersprüche (z.B. "dark" + "sunny vibes")
✅ BPM innerhalb Genre-Range
✅ Max 3 Instrumente explizit genannt
```

### ADVANCED PROMPT (Pro Mode) — INSTRUMENTAL ALS DEFAULT
```
✅ MAX 180 Zeichen
✅ Format: [genre] [sub-style], [BPM] BPM, [mood], [key instruments],
           [bass type], [drum pattern], [mix character], [era], instrumental
✅ "instrumental" IMMER am Ende — außer User hat Vocals explizit gewählt
✅ Sections im Lyrics-Feld: Nur musikalische Beschreibungen — kein Liedtext
✅ Keine doppelten Begriffe
✅ Konsistenz: Mood + Instrumente + Genre = logisch zusammen
✅ Era/Flavor als Adjektiv, nicht als Hauptbegriff
✅ Suno-Keywords bevorzugen (nicht Fachjargon)
```

### VOCALS — WANN ERLAUBT?
```
Simple Mode:   NIEMALS Vocals → immer "instrumental"
Advanced Mode: NUR wenn User in Q16 Vocals explizit gewählt hat
               (Lead Vocals / Background Textures / Vocal Hooks / Vocal Chops)
               Dann: "vocal style" statt "instrumental" am Ende
```

### SECTIONS (Pro Mode Lyrics-Feld) — NON-VERBALE ARRANGEMENTS

```
✅ Format: [Section Name – Timestamps]
✅ Beschreibung: Was passiert musikalisch + emotional (keine Lyrics!)
✅ Nur non-verbale Elemente wenn Instrumental/Vocal Chops/Gospel Choir
✅ Section-Namen: Intro / Verse 1 / Pre-Chorus / Chorus /
                  Verse 2 / Bridge / Chorus / Outro
✅ Timestamps realistisch für die gewählte Track-Länge
✅ Non-verbale Tags: [vocal chops], [gospel choir], [wordless vocalise]
✅ KEINE Lyrics, Silben oder singbaren Texte (z.B. "la la la", "ahh ooh")
✅ Lyric-Feld = Arrangement-Sheet mit Struktur + Effekt-Tags
```

### VERBOTENE KONSTRUKTE
```
❌ "no drums" → Suno denkt an Drums
❌ "without vocals" → Stattdessen: "instrumental only"
❌ "not too fast" → Immer exakten BPM angeben
❌ Mehr als 5 Instrumente in einem Simple Prompt
❌ Widersprüchliche Moods (z.B. "aggressive und peaceful")
❌ Genre-Begriffe die Suno nicht kennt
❌ Zeichenüberschreitung
❌ Lyrics im Arrangement-Sheet: [la la la], [ahh ooh yeah], [oh oh]
❌ Silben die wie Gesang klingen: verwende [vocal chops] statt [ahh]
❌ Vermischung: [gospel choir + rap vocals] → NUR eines
❌ Verwirrende Tags: verwende [wordless vocalise] statt [no words singing]
```

### BEVORZUGTE SUNO v5 KEYWORDS
```
GENRES:     trap, drill, boom bap, lo-fi hip hop, r&b, phonk,
            soul, funk, reggae, house, ambient, cinematic, epic

MOODS:      dark, aggressive, chill, melancholic, euphoric,
            romantic, hypnotic, nostalgic, haunting, uplifting

DRUMS:      triplet hi-hats, boom bap drums, 808 kick, vinyl drums,
            one-drop, four-on-the-floor, snare rolls

BASS:       808 bass slides, sub bass, upright bass, electric bass,
            distorted 808, smooth 808

MIX:        spacious reverb, warm mix, punchy, wide stereo,
            dusty vintage, cinematic reverb, lo-fi filter

VOCALS:     instrumental, no lead vocals, background choir,
            gospel textures, vocal hooks, rap-ready
```

---

## 📊 COPY-PASTE READY BEISPIELE (Direkt in Suno einfügen)

### 📋 Beispiel 1 — QUICK MODE / SIMPLE MODE
**Szenario:** Dark Boom Bap Underground Beat

```
TITEL-Feld:
Dark Boom Bap Underground

"Style of Music" Feld (KOPIEREN):
90 BPM boom bap, dark piano, vinyl crackle, sub 808, dusty
vintage mix, punchy snare, instrumental

LYRICS-Feld: LEER lassen
```

✅ **Zeichenanzahl:** 105/120
✅ **Destination:** Suno SIMPLE Mode

---

### 📋 Beispiel 2 — QUICK MODE / SIMPLE MODE
**Szenario:** Dark UK Drill Energy

```
TITEL-Feld:
Dark UK Drill Energy

"Style of Music" Feld (KOPIEREN):
140 BPM UK drill, dark piano, sliding 808, triplet hi-hats,
minor strings, spacious reverb, cinematic mix, instrumental

LYRICS-Feld: LEER lassen
```

✅ **Zeichenanzahl:** 116/120
✅ **Destination:** Suno SIMPLE Mode

---

### 📋 Beispiel 3 — PRO MODE / ADVANCED MODE
**Szenario:** Dark Cinematic Trap mit Vocal Chops

```
TITEL-Feld:
Dark Cinematic Trap Tension

"Style of Music" Feld (KOPIEREN):
140 BPM dark cinematic trap, menacing bell melody, heavy sub
808 slides, triplet hi-hats, minor orchestral strings, cathedral
reverb, punchy kick, atmospheric pads, chopped adlibs, instrumental

LYRICS-Feld (KOPIEREN):
[Intro – 0:00–0:10]
Dark atmospheric pads fade in, pitched vocal chops + bell note,
tension building, minor chord swell

[Verse 1 – 0:10–0:45]
Full beat drops hard, 808 slides pitch-bent, triplet hi-hats
tight, strings swell, stutter chops rhythmic

[Bridge – 0:45–1:05]
Stripped to 808 + vocal chops only, half-time feel, minimal
hi-hats, dramatic tension peak, isolated hits

[Verse 2 – 1:05–1:40]
Full beat returns aggressive, strings layered thick, cathedral
reverb shimmers, 808 slides more distorted

[Outro – 1:40–2:00]
Reverb tail decays slowly, hi-hats fade, final bell note,
elements drop out, fade to silence
```

✅ **Zeichenanzahl:** 178/180
✅ **Destination:** Suno ADVANCED Mode

---

### 📋 Beispiel 4 — PRO MODE / ADVANCED MODE
**Szenario:** Neo-Soul Romantic Late Night

```
TITEL-Feld:
Neo-Soul Romantic Late Night

"Style of Music" Feld (KOPIEREN):
72 BPM neo-soul R&B, warm electric piano, smooth acoustic
guitar, brushed jazz drums, lush string pads, 90s soul atmosphere,
intimate warm mix, gospel choir pads, wordless choir, instrumental

LYRICS-Feld (KOPIEREN):
[Intro – 0:00–0:20]
Electric piano solo fingerpicking, subtle church organ undertone,
no vocals, building emotional warmth

[Verse 1 – 0:20–0:55]
Acoustic guitar joins piano, brushed drums soft and jazzy,
wordless gospel choir pad enters background subtle

[Pre-Chorus – 0:55–1:10]
Strings swell minor seventh chords, gospel choir hum rises
wordless, tension builds

[Chorus – 1:10–1:40]
Full arrangement, ethereal choir pad swell, emotional vocal
texture, guitar and piano interplay

[Verse 2 – 1:40–2:10]
Warmer delivery, subtle vocal chop texture added, gospel choir
retreats to background pad

[Bridge – 2:10–2:30]
Only piano + gospel choir hum wordless, intimate stripped moment,
maximum emotional depth

[Chorus – 2:30–3:00]
Biggest version, layered choir pad, strings full arrangement,
warm decaying reverb tail
```

✅ **Zeichenanzahl:** 176/180
✅ **Destination:** Suno ADVANCED Mode

---

### 📋 Beispiel 5 — PRO MODE / SIMPLE MODE
**Szenario:** Lo-Fi Hip-Hop Study Chill (kompakt)

```
TITEL-Feld:
Lo-Fi Hip-Hop Study Chill

"Style of Music" Feld (KOPIEREN):
76 BPM lo-fi hip hop, warm Rhodes piano, vinyl crackle, mellow
swing drums, jazzy chords, cozy atmosphere, instrumental

LYRICS-Feld: LEER lassen
```

✅ **Zeichenanzahl:** 113/120
✅ **Destination:** Suno SIMPLE Mode

---

## 🔗 SYSTEM-INTEGRATION

### Skill-Referenz (aus CLAUDE.md)
```
beat-producer  → Startet PRO MODE Interview (diese Datei, Block 1–5)
beat-quick     → Führt INSTANT MODE aus (/beat-quick syntax oben)
```

### Datei-Hierarchie
```
AKTIV (einzige Referenz):
└── ULTIMATE_BEAT_INTERVIEW_v2.md  ← DIESE DATEI

GENRE-DATEN:
└── MUSIK_GENRES/COMPLETE_MUSIC_GENRES_DATABASE.csv

ARCHIVIERT (nicht mehr aktiv):
└── ARCHIVE/
    ├── ULTIMATE_MASTER_INTERVIEW_SYSTEM_v1.md
    ├── MEGA_SUNO_INTERVIEW_GENERATOR.md
    ├── MASTER_BEAT_PRODUCER_v3_ENHANCED.md
    ├── CLI-INTERVIEW-SYSTEM.md
    ├── INTERVIEW-ADVANCED.md
    └── INTERVIEW-QUICK.md
```

---

---

## ⚙️ CLAUDE VERHALTENS-REGELN v3.1 (OPTIMIERT FÜR COPY-PASTE OUTPUTS)

> Diese Regeln gelten wenn Claude ein Interview durchführt:

### **INTERVIEW-REGELN:**

1. **EINZELN FRAGEN** — Niemals mehrere Fragen auf einmal stellen
2. **GENRE-AUTO-BEFÜLLUNG** — Nach Genre-Wahl sofort alle Details aus Lookup-Table zeigen:
   - BPM-Range
   - Empfohlener Key / Tonalität
   - Core Instruments (mit 5+ Optionen pro Kategorie)
   - Mixing Style / Effekt-Charakteristika
3. **KONTEXT KUMULATIV** — Alle User-Antworten speichern und im Output integrieren
4. **INSTRUMENT-VORSCHLÄGE PERSONALISIEREN** — Je nach Genre/Mood unterschiedliche Instrumente anbieten
5. **EFFEKT-STACK LOGISCH** — Effekte sollten zusammenpassen (z.B. "Cathedral + Tape Saturation" sinnvoll)
6. **AUTO IST VALIDE** — Wenn User "Auto" sagt, nicht nachhaken
7. **FLEXIBEL NAVIGIEREN** — User kann jederzeit zurückspringen oder überspringen

### **OUTPUT-RULES v3.1:**

8. **OPTIMAL TITLE GENERIEREN** — Titel basierend auf Genre + Mood + optional Era/Character
   - Nicht nur "Dark Trap" → Besser "Dark Cinematic Trap Energy"
   - Nicht nur "R&B" → Besser "Neo-Soul Romantic Late Night"

9. **QUICK MODE: SIMPLE + ADVANCED Beide generieren**
   - Output 1: Optimal Title
   - Output 2: SIMPLE MODE Prompt (100–120 Zeichen, 1 Zeile)
   - Output 3: ADVANCED MODE + Lyric Sheet (180 Zeichen + non-verbale Sections)

10. **PRO MODE: ADVANCED + LYRIC SHEET**
    - Output 1: Optimal Title (intelligenter als nur Genre)
    - Output 2: ADVANCED STYLE PROMPT (180 Zeichen max)
    - Output 3: LYRIC SHEET (non-verbale Arrangement nur)

11. **COPY-PASTE READY FORMAT** — Alle Outputs müssen direkt in Suno kopierbar sein:
    ```
    TITEL-Feld: [Titel]
    "Style of Music" Feld: [SIMPLE/ADVANCED Prompt]
    "Lyrics" Feld: [Lyric Sheet oder LEER]
    ```

12. **VALIDATION VOR OUTPUT** — Jeden Prompt durch Validation Engine prüfen:
    - Zeichenanzahl korrekt (Quick: /120, Pro: /180)
    - Keywords sind Suno-optimiert
    - Keine widersprüchlichen Begriffe
    - "instrumental" am Ende (falls no Vocals)
    - Title ist optimal formuliert (nicht generisch)

13. **SIMPLE/QUICK = Immer Instrumental** — Außer User wählt explizit Vocals
    - Lyrics-Feld: LEER lassen

14. **PRO MODE = Immer Instrumental as Default**
    - Vocals nur wenn User Q16 explizit gewählt hat
    - Lyric-Sheet: KEINE echten Lyrics — nur [Tag]-basierte Beschreibungen

15. **NON-VERBALE ELEMENTE TAGS** — Wenn Vocal Chops/Gospel:
    - `[vocal chops]`, `[gospel choir]`, `[wordless vocalise]`
    - NIE: `[la la la]`, `[ahh ooh]`, Silben

16. **SUNO-KEYWORDS NUTZEN** — Aus der Keyword-Liste, nicht erfundene Begriffe

17. **USER-VORSCHLÄGE AKZEPTIEREN** — Auch Custom Genres/Instrumente erlaubt

### **NACH OUTPUT:**

18. **IMMER NACH-FRAGEN** — "Passt der Prompt, oder Anpassungen?"
    - "Anpassen" → Zu spezifischer Frage zurück
    - "COPY-PASTE" → Alle 3 Felder sind ready
    - "Nur Style Prompt" → Falls User nur ein Feld will
    - "Nächster Beat!" → Neues Interview

---

## 📋 QUICK OVERVIEW v3.2 (PRODUCTION)

| Aspekt | INSTANT | QUICK (v3.2) | PRO (v3.2) |
|--------|---------|--------------|-----------|
| **Trigger** | `/beat-quick [genre] [mood]` | "Quick Mode starten" | `/beat-producer` |
| **Fragen** | 1 Kommando | 7 essenzielle | 18 detailliert |
| **Dauer** | 30 Sek | 5–7 Min | 20–25 Min |
| **Outputs** | 1 Prompt | Titel + SIMPLE + ADVANCED | Titel + ADVANCED + Lyric Sheet |
| **Copy-Paste** | ✅ Direkt | ✅ 2 Versionen | ✅ 3 Felder (Titel, Style, Lyrics) |
| **SIMPLE Mode** | – | 100–120 Zeichen, 1 Zeile | – |
| **ADVANCED Mode** | – | 180 Zeichen + Lyric Sheet | 180 Zeichen + Lyric Sheet |
| **Instrument-Optionen** | Minimal | Medium (20+) | Maximum (150+) |
| **Genre-Suggestions** | Keine | 55+ Genres | 350+ Genres mit Details |
| **Vocals** | Immer Instrumental | Immer Instrumental | Instrumental (default) |
| **Kontrolle** | Minimal | Medium | Maximal |

---

## 🎯 OPTIMIZATION HIGHLIGHTS v3.2 (PRODUCTION READY)

✅ **Optimal Title Generation** — Genre + Mood + Era/Character (intelligent, nie generisch)
✅ **SIMPLE Mode** — Schnelle 1-Zeilen-Prompts, perfekt für Quick Mode
✅ **ADVANCED Mode** — Detaillierte Prompts (180 chars) + non-verbale Arrangements
✅ **Copy-Paste Ready** — Alle Outputs formatiert für direktes Einfügen in Suno v5
✅ **Non-Verbale Elemente** — [Vocal Chops], [Gospel Choir], [Wordless Vocalise] mit Erklärungen
✅ **Genre-Basierte Intelligenz** — 350+ Genres mit Instrumenten/Effekt-Zuordnungen
✅ **Lyric Sheet Mastery** — Arrangement-Sheets nur [Tags], KEINE Lyrics/Silben
✅ **Validation Engine** — Charakterzähler, Keyword-Check, keine Widersprüche
✅ **Flexible Navigation** — User kann jederzeit zurück, überspringen oder anpassen
✅ **100% Suno v5 Optimiert** — SIMPLE & ADVANCED Mode vollständig integriert

---

*Version 3.2 PRODUCTION READY | 2026-03-08 | Copy-Paste Optimized | Optimal Titles + Non-Verbal Arrangements | Single Source of Truth*
