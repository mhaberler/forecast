## Ballonfahrt-Briefing: Stiwoll, 31. Mai 2026, 06:00–08:00 MESZ (2 h)

*Stiwoll 47,10 °N / 15,217 °E, 501 m MSL (Modell-Gitter 507 m). Winde m/s (km/h in
Klammern), Höhen m AGL. Erstellt nach [CONTEXT.md](CONTEXT.md) + ADR 0001/0002/0003.*

**Modell-Stack (ADR 0003, zwei Spines):**

- **Boden (Wind, Temp, Niederschlag, Böen) → GeoSphere AROME-Austria** (2,5 km) — primär.
- **Höhe (Druckflächen-Wind, Drift, CAPE) → ICON-D2.**
- **Météo-France AROME:** Range-Check → **deckt Stiwoll NICHT** → kein Beitrag.
- **Konfidenz:** ICON-D2-Ensemble (`icon_d2_eps`, 20 Member) + Cross-Model GeoSphere↔ICON.

---

### 1. Forecast-Konfidenz (Rule)

| Signal | Befund |
| --- | --- |
| ICON-D2-Ensemble 06:00 | Wind 0,6–2,0 (Mittel 1,4) · Böe **1,6–5,4** · CAPE 0 · Niedersch. 0–0,1 |
| Cross-Model GeoSphere↔ICON | Boden-Mittelwind einig (~1,1–1,5). Divergenz: **Böen** — GeoSphere bis 4,0, ICON bis 2,6, Ensemble-Max 5,4 |

**Konfidenz: mittel.** Ensemble bei Böen breiter gestreut (1,6–5,4 m/s), Modelle bei der
Böenamplitude uneinig → Bodenböen-Verdikt konditional, frischen Lauf gegenchecken.

---

### 2. Bodenwind Start & Landung (GeoSphere primär; Rule 3 — 3-m/s-Skala)

| Zeit | Mittel 10 m | Böe | Spread | Richtung | Verdikt |
| --- | --- | --- | --- | --- | --- |
| 06:00 | 1,1 m/s | 4,0 m/s | 264 % | 335° NW | ✅ ideal — ⚠️ **Böenflag** |
| 07:00 | 0,7 m/s | 2,4 m/s | 243 % | 349° N | ✅ ideal — ⚠️ Böenflag |
| 08:00 | 0,3 m/s | 1,3 m/s | 333 % | 357° N | ✅ ideal — ⚠️ Böenflag |

Mittelwind **ideal** (≤1,1 m/s). **Böenflag durchgehend.** GeoSphere-Böe 06:00 = 4,0 m/s
(an der No-Go-Linie); Ensemble-Oberkante sogar 5,4 m/s → **konfidenz-bedingt vorsichtig**
(s. §1). Wind N/NW.

---

### 3. Höhenwind & Drift (ICON-D2) — zentrale Gefahr

**Betrachteter Fahrthöhenbereich (saisonal):** Sommer → Boden bis **2000 m AGL** (ADR 0001).

**Fixed-Height-Levels (ICON-D2 MCP, ≤180 m):**

| Höhe AGL | 06:00 | 07:00 | 08:00 |
| --- | --- | --- | --- |
| 10 m | 1,5 m/s N 357° | 1,3 m/s N 4° | 0,7 m/s NNE 16° |
| ~80 m | 1,5 m/s NW 323° | 0,6 m/s SW 219° | 0,6 m/s NW 321° |
| ~180 m | 2,0 m/s W 288° | 1,5 m/s SW 228° | 1,7 m/s W 263° |

**Druckflächen-Profil (ICON-D2 direkt; m AGL = Geopotential − 507 m):**

| Level | Höhe AGL | 06:00 | 07:00 | 08:00 |
| --- | --- | --- | --- | --- |
| 950 hPa | ~65 m | 1,1 m/s N 349° | 0,7 m/s N 27° | 0,1 m/s W 270° |
| 925 hPa | ~294 m | 2,8 m/s NW 324° | 2,0 m/s NNW 331° | 1,5 m/s NW 315° |
| 900 hPa | ~527 m | 4,6 m/s NW 319° | 3,6 m/s NW 322° | 3,0 m/s NW 316° |
| 850 hPa | ~1012 m | **8,2 m/s** NW 315° | **7,0 m/s** NW 316° | 5,9 m/s NW 317° |
| 800 hPa | ~1518 m | **10,9 m/s** NW 325° | **10,7 m/s** NW 328° | **9,9 m/s** NW 330° |
| 700 hPa | ~2615 m | **16,7 m/s** N 335° | **18,4 m/s** N 336° | **18,2 m/s** N 338° |

> ⚠️ **Zentrale Gefahr:** Die ruhige Bodenschicht (≤180 m, ~1–2 m/s) liegt unter einer
> **kräftigen NW-Höhenströmung:** ~8 m/s bei 1000 m, ~11 m/s bei 1500 m, **16–18 m/s
> (60+ km/h) bei 2600 m.** Jeder Steigflug in den Fahrthöhenbereich verlässt die Ruhe.

**Markante Geschwindigkeitsscherung:** ~2 m/s (300 m) → 8 m/s (1000 m) → 11 m/s (1500 m).
**Drift** ab Fahrthöhe klar NW→SE (Richtung Graz), ~8 m/s → ~50+ km in 2 h.

---

### 4. Luftraum / Drift-Kegel (Rule 5, ADR 0001)

Bodennah Drift schwach/wechselhaft. **Ab Fahrthöhe ~1000 m: NW-Strom → Drift SE direkt
Richtung Graz-Stadt und LOWG CTR.** Kegel kreuzt CTR, sobald man über die Bodenschicht steigt.

> Gefahrenhinweis, **keine Freigabe.** NOTAM/AIP + Koordination LOWG. Tief bleiben hält
> Drift klein; jeder Steigflug führt nach SE in die CTR.

---

### 5. Turbulenz & Windscherung

- **Richtungsscherung nahe Boden:** 10 m N → 80–120 m W/SW (Dreher 80–140° in ersten
  ~100 m) — spürbarer Versatz direkt nach Abheben.
- **Geschwindigkeitsscherung markant** (Druckflächen): 2→8→11 m/s, Scherzone ~500–1500 m
  — Schaukeln/Beschleunigung beim Durchsteigen. (≤180-m-Daten allein zeigen das NICHT.)
- **Konvektiv:** CAPE 0 (Ensemble min=max=0) bis 08:00 → keine Thermik früh.

---

### 6. Sicht, Bewölkung & Nebel (Rule 6)

- **Sicht: ~38–39 km.** Bewölkung 06:00 **85 % mittelhoch** (über Fahrthöhe), Auflockerung
  07/08. Freezing level ~3500 m.
- **Nebel-Check:** ICON 06:00 T 15,5 / Td 10,1 → Spread **5,4 °C**; GeoSphere T 19,3 /
  Td 11,1 → Spread ~8 °C. Beide klar über Nebelgrenze → **kein Strahlungsnebel.**
- **Niederschlag im Fenster:** 0 mm (Punkt).

---

### 7. Niederschlag & Böen über Fläche (Box 30×30 km, GeoSphere; Rule)

5×5-Gitter, ±15 km um Stiwoll. Box-Maximum:

| Zeit | Box-Max Niederschlag | Box-Max Böe | Lage | Luv? |
| --- | --- | --- | --- | --- |
| 06:00 | 0,1 mm | 8,2 m/s | 13 km @ 263° | W (quer) |
| 07:00 | 0,3 mm | 8,8 m/s | 16 km @ 335° | ⚠️ NNW luvseitig |
| 08:00 | 0,0 mm | 8,6 m/s | 16 km @ 335° | NNW luvseitig |

Box ruhiger als am 30. Mai (max ~8–9 m/s); Niederschlag vernachlässigbar (≤0,3 mm). Kein
nennenswertes heranziehendes Feld.

**Niederschlag Vortag/Nacht (24-h-Rückblick):** 0 mm, trocken (auch Vortag trotz
Nachmittagsbewölkung) → keine Nebelverstärkung, keine Restinstabilität, Felder trocken.

---

### 8. Gewitterneigung (graduiert; Rule + ADR 0002)

- **Im Fenster:** CAPE 0 (Ensemble min=max=0) → **vernachlässigbar.**
- **Tagesverlauf:** CAPE 10 (09:00) → 110 (10:00) → **260 J/kg (11:00)**, keine
  Donner-Codes. LI/CIN nicht verfügbar.
- **Grad: vernachlässigbar im Fenster, moderat ab spätem Vormittag. Peak 260 < No-Go-
  Schwelle 500 → kein Gewitter-No-Go**, aber rascher CAPE-Anstieg verschärft Land-by.

---

### 9. „Be on the ground by" — Thermik-Onset (Rule 7)

CAPE 0 bis 08:00, dann Sprung ab 09:00 (260 J/kg um 11:00). **Thermik-Onset ~09:00, zügig.**
→ **Landung spätestens ~08:30.**

---

### 10. Gesamtbewertung

| Kriterium | Bewertung |
| --- | --- |
| Konfidenz | ⚠️ mittel (Böen-Streuung Ensemble 1,6–5,4; Modelle uneinig) |
| Bodenwind Mittel | ✅ ideal (≤1,1 m/s, GeoSphere) |
| Bodenböen | ⚠️ Flag; 4,0 m/s an No-Go, Ensemble bis 5,4 |
| Böenfeld Fläche | ✅ moderat (~8–9 m/s, kein heranziehendes Feld) |
| Sicht / Bewölkung | ✅ ~38 km; 06:00 85 % mittelhoch, löst auf |
| Nebel | ✅ keiner |
| Niederschlag Fenster + Vortag | ✅ ~0 mm |
| Gewitterneigung | ⚠️ moderat ab spätem Vormittag (kein No-Go) |
| Höhenwind (Druckflächen) | ⛔ **8 m/s 1000 m, 11 m/s 1500 m, 18 m/s 2600 m** |
| Geschwindigkeitsscherung 500–1500 m | ⚠️ markant |
| Drift / Luftraum | ⚠️ ab Fahrthöhe NW→SE in LOWG CTR |

### Fazit: **FAHRBAR — mit Auflagen** (Konfidenz mittel)

Ruhig **nur am Boden.** Darüber kräftige NW-Höhenströmung + markante Scherzone — Boden
täuscht. Auflagen:

1. **Höhenwind/Scherung** — über ~500 m rasch auffrischend (8 m/s 1000 m, 11 m/s 1500 m);
   Steigflug = zügiger NW-Transport + Schaukeln; Fahrhöhe bewusst wählen.
2. **Drift in LOWG CTR** ab Fahrthöhe — NOTAM/AIP + Koordination; tief bleiben.
3. **Bodenböen konfidenz-bedingt vorsichtig** — GeoSphere 4,0 m/s, Ensemble bis 5,4;
   bei Böen Richtung 4 m/s verschieben/abbrechen. Frischen Lauf prüfen.
4. **Früh landen (~08:30)** — Thermik-Onset, CAPE springt ab 09:00.
5. **Richtungsscherung nahe Boden** — Dreher N→W/SW in ersten 100 m; sanft steigen.
