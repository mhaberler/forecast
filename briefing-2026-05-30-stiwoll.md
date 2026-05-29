## Ballonfahrt-Briefing: Stiwoll, 30. Mai 2026, 06:00–08:00 MESZ (2 h)

*Stiwoll 47,10 °N / 15,217 °E, 501 m MSL (Modell-Gitter 507 m). Winde m/s (km/h in
Klammern), Höhen m AGL. Erstellt nach [CONTEXT.md](CONTEXT.md) + ADR 0001/0002/0003.*

**Modell-Stack (ADR 0003, zwei Spines):**

- **Boden (Wind, Temp, Niederschlag, Böen) → GeoSphere AROME-Austria** (2,5 km) — primär.
- **Höhe (Druckflächen-Wind, Drift, CAPE) → ICON-D2.**
- **Météo-France AROME:** Range-Check → **deckt Stiwoll NICHT** (E-Österreich außerhalb
  Domäne) → kein AROME-Beitrag.
- **Konfidenz:** ICON-D2-Ensemble (`icon_d2_eps`, 20 Member) + Cross-Model GeoSphere↔ICON.

---

### 1. Forecast-Konfidenz (Rule)

| Signal | Befund |
| --- | --- |
| ICON-D2-Ensemble 06:00 | Wind 1,0–2,0 (Mittel 1,4) · Böe 1,2–3,4 · CAPE 0 · Niedersch. 0 — **eng geclustert** |
| Cross-Model GeoSphere↔ICON | Wind/Böe Boden eng beieinander (beide ~1,2–1,6 m/s). Abweichung: GeoSphere viel **trockener** (Td ~1 °C vs ICON ~5,6 °C) |

**Konfidenz: hoch** für Wind/Konvektion (Ensemble eng, Modelle einig). Einzige Divergenz:
Bodenfeuchte/Taupunkt (Nebelrelevanz, s. §5) — dort mittel.

---

### 2. Bodenwind Start & Landung (GeoSphere primär; Rule 3 — 3-m/s-Skala)

| Zeit | Mittel 10 m | Böe | Spread | Richtung | Verdikt |
| --- | --- | --- | --- | --- | --- |
| 06:00 | 1,6 m/s | 4,0 m/s | 150 % | 333° NW | ✅ ideal — ⚠️ Böenflag |
| 07:00 | 1,5 m/s | 3,6 m/s | 140 % | 319° NW | ✅ ideal — ⚠️ Böenflag |
| 08:00 | 1,1 m/s | 3,8 m/s | 245 % | 299° W | ✅ ideal — ⚠️ Böenflag |

Mittelwind **ideal** (≤1,6 m/s). **Böenflag durchgehend** (Spread >50 %, Rule 3) —
GeoSphere zeigt Böen bis 4 m/s, knapp unter der 4-m/s-No-Go-Linie. ICON-D2 zur Gegenprobe
ähnlich (1,2/0,9/0,9 m/s Mittel). Wind NW, dreht gegen 08:00 auf W.

---

### 3. Höhenwind & Drift (ICON-D2)

**Betrachteter Fahrthöhenbereich (saisonal):** Sommer (Apr–Sep) → Boden bis **2000 m AGL.**
Analysebereich, keine Höhenvorgabe (ADR 0001).

**Fixed-Height-Levels (ICON-D2 MCP, ≤180 m):**

| Höhe AGL | 06:00 | 07:00 | 08:00 |
| --- | --- | --- | --- |
| 10 m | 1,2 m/s NNW 351° | 1,0 m/s NNW 349° | 0,9 m/s NW 333° |
| ~80 m | 1,3 m/s NW 323° | — | — |
| ~180 m | 1,4 m/s W 288° | — | — |

**Druckflächen-Profil (ICON-D2 direkt; m AGL = Geopotential − 507 m):**

| Level | Höhe AGL | 06:00 | 07:00 | 08:00 |
| --- | --- | --- | --- | --- |
| 950 hPa | ~108 m | 1,2 m/s NW 322° | 0,9 m/s NW 315° | 0,8 m/s N 360° |
| 925 hPa | ~336 m | 3,1 m/s NNW 333° | 2,9 m/s NNW 331° | 2,6 m/s NNW 340° |
| 900 hPa | ~570 m | 5,0 m/s NNW 336° | 4,9 m/s NNW 334° | 4,6 m/s NNW 336° |
| 850 hPa | ~1053 m | **8,9 m/s** NNW 337° | **8,9 m/s** NNW 336° | **8,4 m/s** NNW 334° |
| 800 hPa | ~1558 m | 8,0 m/s NNW 340° | 8,1 m/s NNW 337° | 7,8 m/s NNW 335° |
| 700 hPa | ~2653 m | 6,2 m/s N 346° | 6,4 m/s N 341° | 6,6 m/s N 337° |

Druckflächen ≈ beigelegtes Radiosonden-/ICON-Profil dieses Tages (850 hPa ~8,9 ≈ Profil
~8,5 m/s bei 1175 m) → konsistent.

**Strong-wind-Band:** über ~700 m >6,7 m/s, Maximum ~9 m/s um 850 hPa (~1050 m). **Drift**
NNW → SSE (Richtung Graz), bei Reiseflug ~1000 m ~8 m/s → ~50 km in 2 h.

---

### 4. Luftraum / Drift-Kegel (Rule 5, ADR 0001)

Drift aus NNW (337–343°) → **SSE Richtung Graz**, Kegel kreuzt in den ersten ~12–15 km
**Graz-Stadt und Flughafen LOWG (46,99 N / 15,44 E).**

> Gefahrenhinweis, **keine Freigabe.** NOTAM/AIP prüfen, Koordination LOWG. Tief bleiben
> verkürzt die Drift, nicht die Richtung.

---

### 5. Turbulenz & Windscherung

- **Richtungsscherung:** bodennah NNW→W→NNW in ersten ~500 m — milde Scherzone, steuerbar.
- **Geschwindigkeitsscherung:** 500→1000 m: 5→9 m/s (~0,8 m/s/100 m) — moderat, stetig.
- **Konvektiv:** CAPE 0 (Ensemble: min=max=0) bis 08:00 → keine Thermik früh.
- **Mechanisch:** stabile Bodeninversion → laminar. Terrain (Hänge >1000 m): NW-Lee-/
  Düseneffekte am 2,2-km-Gitter nicht aufgelöst — vgl. Böenfeld §7.

---

### 6. Sicht, Bewölkung & Nebel (Rule 6)

- **Sicht (ICON-D2): >40 km.** Bewölkung 06–08 **0 %**, wolkenlos. Freezing level ~3300 m.
- **Nebel-Check:** ICON 06:00 T 10,9 / Td 5,6 → Spread **5,3 °C**; GeoSphere noch trockener
  (Td ~1 °C). Beide RH <75 %, Wind ~1,5 m/s → **kein Strahlungsnebel.** (Modelle uneinig
  bei Td, aber beide klar über der Nebelgrenze — Schluss robust.)
- **Niederschlag im Fenster:** 0 mm.

---

### 7. Niederschlag & Böen über Fläche (Box 30×30 km, GeoSphere; Rule)

5×5-Gitter, ±15 km um Stiwoll. Box-Maximum:

| Zeit | Box-Max Niederschlag | Box-Max Böe | Lage | Luv? |
| --- | --- | --- | --- | --- |
| 06:00 | 0,0 mm | **15,3 m/s** | 16 km @ 335° | ⚠️ **NNW = luvseitig** |
| 07:00 | 0,0 mm | **15,5 m/s** | 16 km @ 335° | ⚠️ luvseitig |
| 08:00 | 0,0 mm | **16,4 m/s** | 16 km @ 335° | ⚠️ luvseitig |

> ⚠️ **Wichtig:** Während die Startstelle ~1,5 m/s ruhig ist, zeigt GeoSphere am NNW-Rand
> der Box (höheres Gelände, ~16 km) ein **Böenfeld 15–16 m/s** — und das liegt **luvseitig**
> der NW-Strömung (Steuerung Boden 333° + Höhe 337°). Punktvorhersage allein würde das
> verbergen. Vor/während der Fahrt Wetterentwicklung aus NNW beobachten; das Feld könnte
> bei Verlagerung die Region erreichen.

**Niederschlag Vortag/Nacht (24-h-Rückblick):** 0 mm, durchgehend trocken → keine
Nebelverstärkung, keine Restinstabilität, Felder trocken.

---

### 8. Gewitterneigung (graduiert; Rule + ADR 0002)

- **Im Fenster:** CAPE 0 (Ensemble min=max=0) → **vernachlässigbar.**
- **Tagesverlauf:** Peak ~170 J/kg nachmittags, keine Donner-Codes. LI/CIN nicht verfügbar.
- **Grad: vernachlässigbar im Fenster. Kein Gewitter-No-Go.**

---

### 9. „Be on the ground by" — Thermik-Onset (Rule 7)

CAPE 0 bis 08:00, dann 10–170 J/kg nachmittags; Böen-Spread ab 07:00. **Thermik-Onset
kurz nach 08:00.** → **Landung bis ~08:30.**

---

### 10. Gesamtbewertung

| Kriterium | Bewertung |
| --- | --- |
| Konfidenz | ✅ hoch (Ensemble eng, Modelle einig; Td-Divergenz unkritisch) |
| Bodenwind Mittel | ✅ ideal (≤1,6 m/s, GeoSphere) |
| Bodenböen Punkt | ⚠️ Flag durchgehend (bis 4,0 m/s, nahe No-Go) |
| Böenfeld Fläche | ⚠️ **15–16 m/s 16 km NNW (luvseitig)** |
| Sicht / Bewölkung | ✅ >40 km, wolkenlos |
| Nebel | ✅ keiner |
| Niederschlag Fenster + Vortag | ✅ 0 mm |
| Gewitterneigung | ✅ vernachlässigbar (kein No-Go) |
| Höhenwind / Scherung | ⚠️ >8 m/s ab ~1000 m, moderate Scherung |
| Drift / Luftraum | ⛔ Drift-Kegel kreuzt LOWG CTR |

### Fazit: **FAHRBAR — mit Auflagen** (Konfidenz hoch)

1. **Böenfeld NNW beobachten** — 15–16 m/s 16 km luvseitig; bei Heranziehen Start
   verschieben/abbrechen. Punktböen am Start bis 4 m/s — Grenzbereich.
2. **LOWG CTR im Drift-Kegel** — NOTAM/AIP + Koordination vor Start.
3. **Früh landen (~08:30)** — Thermik-Onset.
4. **Frischen Morgenlauf prüfen** vor Rig-up.
