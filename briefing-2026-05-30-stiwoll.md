## Ballonfahrt-Briefing: Stiwoll, 30. Mai 2026, 06:00–08:00 MESZ (2 h)

*Startort Stiwoll 47,10 °N / 15,217 °E, 501 m MSL. Winde in m/s (km/h in Klammern). Höhen m AGL.*
*Erstellt nach den Regeln in [CONTEXT.md](CONTEXT.md) und [ADR 0001](docs/adr/0001-briefing-flags-but-does-not-clear.md).*

---

### ⚠️ Datenlage (Rule 1)

| Quelle | Gültig | Status |
| --- | --- | --- |
| ICON-D2 Vertikalprofil (Beilage) | Lauf 29.5. 23 UTC, ~06 lokal | **Nur 1 Profil** statt der im Auftrag genannten 3 (6/7/8). |
| Open-Meteo ICON-D2 (nachgeladen) | 6/7/8 lokal, Gitterpunkt Stiwoll 507 m | Lückenfüllung für Bodenwind/Trend. |
| Radiosonde Graz-Thalerhof | 29.5. 02 UTC | **27 h vor Start, 30 km SO, Tallage** → siehe Rule 4. |

Alle drei konsistent (NNW-Strömung, trocken, klar). Profil-Lücke 07/08 aus Open-Meteo
gefüllt; Höhenwinde aus dem beigelegten Profil-File (Quelle der Wahrheit).

---

### 1. Bodenwind Start & Landung (Rule 3 — 3-m/s-Skala)

| Zeit | Mittel 10 m | Böe | Spread | Richtung | Verdikt |
| --- | --- | --- | --- | --- | --- |
| 06:00 | 1,2 m/s (4,4) | 1,5 m/s | 23 % | 351° NNW | ✅ ideal |
| 07:00 | 1,0 m/s (3,7) | 1,6 m/s | 57 % | 349° NNW | ✅ ideal — ⚠️ Böenflag |
| 08:00 | 0,9 m/s (3,2) | 2,6 m/s (9,4) | **194 %** | 333° NW | ✅ ideal — ⚠️ **Böenflag** |

Mittelwind durchgehend **ideal** (≤2 m/s). **Böenflag (Rule 3, Spread >50 %):** ab 07:00,
massiv um 08:00 (Böe 3× Mittel). Einzelböen 2,6 m/s sind absolut harmlos, aber die
*Variabilität* zeigt: die ruhige Nachtgrenzschicht bricht gegen 08:00 auf. **Früh landen.**

---

### 2. Höhenwind & Drift (ICON-Profil)

**Betrachteter Fahrthöhenbereich (Rule, saisonal):** Sommer (Apr–Sep) → Boden bis
**2000 m AGL.** Analysebereich, keine Höhenvorgabe (ADR 0001). Profil deckt ihn ab.

| Höhe AGL | Wind | Richtung |
| --- | --- | --- |
| Boden | 0,8 m/s (3) | NNW 329° |
| ~170 m | 0,8 m/s (3) | W 269° |
| 505 m | 3,8 m/s (14) | NW 338° |
| 765 m | 6,7 m/s (24) | NNW 341° |
| 961 m | 7,8 m/s (28) | NNW 343° |
| 1175 m | 8,5 m/s (31) | NNW 343° |
| 1936 m | 9,7 m/s (35) | NNW 343° |

**Druckflächen-Profil (Open-Meteo ICON-D2, direkt; Rule):** zur Gegenprobe und
Abdeckung des ganzen Höhenbereichs. m AGL = Geopotential − 507 m.

| Level | Höhe AGL | 06:00 | 07:00 | 08:00 |
| --- | --- | --- | --- | --- |
| 950 hPa | ~108 m | 1,2 m/s NW 322° | 0,9 m/s NW 315° | 0,8 m/s N 360° |
| 925 hPa | ~336 m | 3,1 m/s NNW 333° | 2,9 m/s NNW 331° | 2,6 m/s NNW 340° |
| 900 hPa | ~570 m | 5,0 m/s NNW 336° | 4,9 m/s NNW 334° | 4,6 m/s NNW 336° |
| 850 hPa | ~1053 m | 8,9 m/s NNW 337° | 8,9 m/s NNW 336° | 8,4 m/s NNW 334° |
| 800 hPa | ~1558 m | 8,0 m/s NNW 340° | 8,1 m/s NNW 337° | 7,8 m/s NNW 335° |
| 700 hPa | ~2653 m | 6,2 m/s N 346° | 6,4 m/s N 341° | 6,6 m/s N 337° |

Beide Quellen **konsistent** (850 hPa ~8,9 m/s NNW ≈ beigelegtes Profil ~8,5 m/s bei
1175 m) → Vertrauen hoch.

**Strong-wind-Band (Rule 2):** über ~700 m AGL >6,7 m/s, über 1000 m ~8–10 m/s, Maximum
um 850 hPa (~1050 m). *Das ist ein Hinweis, keine Höhenvorgabe — die maximale Fahrhöhe
entscheidest du.*

---

### 3. ⚠️ Luftraum / Drift-Kegel (Rule 5, ADR 0001)

Drift aus NNW (343°) → **nach SSE (~163°), Richtung Graz.** Bei Reiseflug im 1000-m-Band
~7,5 m/s → **~50 km in 2 h.** Der Kegel führt in den ersten **~12–15 km direkt über
Graz-Stadt und den Flughafen Graz LOWG (46,99 N / 15,44 E).**

> **Der Drift-Kegel kreuzt die Kontrollzone (CTR) Graz LOWG.** Dies ist ein
> Gefahrenhinweis, **keine Luftraumfreigabe.** Vor dem Start NOTAM/AIP prüfen und ggf.
> Koordination mit der Flugverkehrskontrolle einholen. Tief bleiben verkürzt die Drift,
> ändert aber die Richtung nicht.

---

### 4. Turbulenz & Windscherung

- **Richtungsscherung:** bodennah Dreher NNW→W→NNW in den ersten ~500 m
  (343°→269°→338°) — nutzbar zur Steuerung, milde Scherzone.
- **Geschwindigkeitsscherung:** 500→1000 m: 3,8→7,8 m/s (~0,8 m/s/100 m) = moderat,
  gleichmäßig, kein Sprung.
- **Konvektive Turbulenz:** CAPE = 0 bis einschließlich 08:00 → keine Thermik früh.
- **Mechanisch:** stabile Bodeninversion (Radiosonde: +5 °C in den ersten 350 m) →
  laminar, ruhig. Terrain Stiwoll (Hügellage, Höhen ringsum >1000 m): bei NW-Wind lokale
  Lee-/Düseneffekte an Hangkanten möglich, die das 2,2-km-ICON-Gitter nicht auflöst — am
  Startplatz auf Hangabwinde achten.

---

### 5. Sicht, Bewölkung & Nebel (Rule 6)

- **Sicht (Modell): >40 km** durchgehend.
- **Bewölkung 06–08: 0 %.** Wolkenlos. Freezing level ~3300 m (kein Vereisungsthema).
- **Radiation-Nebel-Check (eigene Rechnung, Rule 6):** 06:00 T 10,9 °C / Td 5,6 °C →
  **Spread 5,3 °C**, RH 70 %, Wind 1,2 m/s. Spread weit über der 2–3 °C-Schwelle,
  RH < 95 %. **→ Kein Strahlungsnebel zu erwarten.** (Trotz klarer, ruhiger Nacht hält der
  trockene Taupunkt den Talboden nebelfrei.)
- **Niederschlag:** 0 mm.

---

### 6. Niederschlag Vortag/Nacht (24-h-Rückblick, Rule)

24 h vor Start (29.5. 06:00 – 30.5. 06:00): **0 mm, durchgehend trocken.** Kein Regen am
Vortag oder über Nacht.

- **Nebel-Verstärkung:** keine — trockener Boden, kein Feuchteeintrag. Nebel-Verdikt
  (Abschnitt 5) bleibt unverändert „kein Nebel".
- **Reststabilität:** keine post-frontale/post-konvektive Restaktivität in der Nacht.
- **Boden & Logistik:** Start-/Landefeld trocken; Bergung unproblematisch.

---

### 7. Gewitterneigung (graduiert, Rule + ADR 0002)

- **Im Fenster (06–08):** CAPE = 0 → **vernachlässigbar.**
- **Tagesverlauf:** Peak ~170 J/kg nachmittags, weather_code 3 (bedeckt), **keine
  Donner-Codes (95/96/99).** Lifted Index / CIN in ICON-D2 hier nicht verfügbar (null) —
  Bewertung auf CAPE + weather_code.
- **Grad: vernachlässigbar im Fenster, niedrig-moderat nachmittags.** Weit unter der
  No-Go-Schwelle (CAPE >~500 / Donner <3 h). **Kein Gewitter-No-Go.**

---

### 8. „Be on the ground by" — Thermik-Onset (Rule 7)

CAPE-Verlauf: **0 J/kg bis 08:00**, dann ansteigend (10–20 J/kg ab 13:00, 170 J/kg
nachmittags). Böen-Trend: Spread bricht ab 07:00 auf. **Thermik-Onset ~ kurz nach 08:00.**

> **Empfohlene Landung bis ~08:30**, abgeleitet aus dem Thermik-Onset (letzte ruhige
> Stunde vor CAPE-Anstieg + Böenaufbau) — **nicht** verlängern.

---

### 9. Gesamtbewertung

| Kriterium | Bewertung |
| --- | --- |
| Bodenwind Mittel | ✅ ideal (≤1,2 m/s) |
| Bodenböen-Variabilität | ⚠️ Flag ab 07:00, stark um 08:00 |
| Sicht / Bewölkung | ✅ >40 km, wolkenlos |
| Nebel | ✅ keiner (Spread 5,3 °C) |
| Niederschlag Vortag/Nacht | ✅ 0 mm, trocken |
| Gewitterneigung | ✅ vernachlässigbar im Fenster (kein No-Go) |
| Konvektion früh | ✅ CAPE 0 bis 08:00 |
| Scherung 500–1000 m | ⚠️ moderat, gleichmäßig |
| Wind >700 m AGL | ⚠️ >6,7 m/s (Strong-Band-Flag) |
| **Luftraum** | ⛔ **Drift-Kegel kreuzt LOWG CTR** |
| Radiosonde | Hintergrund (27 h alt, 30 km) — frischen Morgenlauf prüfen |

### Fazit: **FAHRBAR — mit Auflagen**

Sehr gute, ruhige, klare Morgenfahrt. Drei harte Punkte:

1. **LOWG CTR im Drift-Kegel** — NOTAM/AIP prüfen, Koordination klären, **bevor** du
   startest. Wichtigste Auflage.
2. **Früh landen (~08:30)** — Thermik-Onset + Böenaufbau danach.
3. **Frischer Morgenlauf** — Radiosonde ist 27 h alt; lokale Beobachtung am Startplatz
   vor dem Aufrüsten.
