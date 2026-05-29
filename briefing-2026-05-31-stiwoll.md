## Ballonfahrt-Briefing: Stiwoll, 31. Mai 2026, 06:00–08:00 MESZ (2 h)

*Stiwoll 47,10 °N / 15,217 °E, 501 m MSL. Winde m/s (km/h in Klammern), Höhen m AGL.*
*Erstellt nach den Regeln in [CONTEXT.md](CONTEXT.md) und [ADR 0001](docs/adr/0001-briefing-flags-but-does-not-clear.md).*

---

### ⚠️ Datenlage (Rule 1)

- **Keine Beilagen** (keine Radiosonde, kein Profil-File) → komplett aus **Open-Meteo
  ICON-D2**, Gitterpunkt Stiwoll (507 m). Provenienz: alle Werte Modell, keine Messung
  zur Bestätigung.
- **Rand des Modelllaufs:** dieser ICON-D2-Lauf reicht nur bis ~31.5. 09:00 lokal. Das
  Fenster 06–08 ist gerade noch drin, aber **knapp am Vorhersagehorizont** → vor dem
  Start mit einem **frischen Lauf neu prüfen** (Rule-4-Geist: keine Messung, also gilt
  Modell-Unsicherheit umso mehr).

---

### 1. Bodenwind Start & Landung (Rule 3 — 3-m/s-Skala)

| Zeit | Mittel 10 m | Böe | Spread | Richtung | Verdikt |
| --- | --- | --- | --- | --- | --- |
| 06:00 | 1,5 m/s (5,4) | 3,7 m/s (13,3) | **146 %** | 357° N | ✅ ideal — ⚠️ **Böenflag** |
| 07:00 | 1,3 m/s (4,7) | 2,8 m/s (10,1) | **115 %** | 4° N | ✅ ideal — ⚠️ **Böenflag** |
| 08:00 | 0,7 m/s (2,6) | 1,7 m/s (6,1) | **135 %** | 16° NNE | ✅ ideal — ⚠️ Böenflag |

Mittelwind **ideal** (≤1,5 m/s). **Aber: Böenflag durchgehend, schon ab 06:00 (Rule 3).**
Anders als am 30. Mai sind die Böen hier von Anfang an böig — Böe 3,7 m/s gegen Mittel
1,5 m/s. 3,7 m/s ist beim Aufrüsten/Start die kritischere Zahl: **knapp unter der
4-m/s-No-Go-Linie.** Einzelne stärkere Böen beim Füllen/Start nicht ausschließen. Wind
aus **Nord** (gegen 30. Mai: NNW).

---

### 2. Höhenwind & Drift

**Betrachteter Fahrthöhenbereich (Rule, saisonal):** Sommer (Apr–Sep) → Boden bis
**2000 m AGL.** Analysebereich, keine Höhenvorgabe (ADR 0001).

**Fixed-Height-Levels (Open-Meteo MCP, ≤180 m):**

| Höhe AGL | 06:00 | 07:00 | 08:00 |
| --- | --- | --- | --- |
| 10 m | 1,5 m/s N 357° | 1,3 m/s N 4° | 0,7 m/s NNE 16° |
| ~80 m | 1,5 m/s NW 323° | 0,6 m/s SW 219° | 0,6 m/s NW 321° |
| ~120 m | 1,5 m/s WNW 302° | 1,1 m/s SW 214° | 0,8 m/s W 277° |
| ~180 m | 2,0 m/s W 288° | 1,5 m/s SW 228° | 1,7 m/s W 263° |

**Druckflächen-Profil (Open-Meteo ICON-D2, direkt; Rule):** m AGL = Geopotential − 507 m.

| Level | Höhe AGL | 06:00 | 07:00 | 08:00 |
| --- | --- | --- | --- | --- |
| 950 hPa | ~65 m | 1,1 m/s N 349° | 0,7 m/s N 27° | 0,1 m/s W 270° |
| 925 hPa | ~294 m | 2,8 m/s NW 324° | 2,0 m/s NNW 331° | 1,5 m/s NW 315° |
| 900 hPa | ~527 m | 4,6 m/s NW 319° | 3,6 m/s NW 322° | 3,0 m/s NW 316° |
| 850 hPa | ~1012 m | **8,2 m/s** NW 315° | **7,0 m/s** NW 316° | 5,9 m/s NW 317° |
| 800 hPa | ~1518 m | **10,9 m/s** NW 325° | **10,7 m/s** NW 328° | **9,9 m/s** NW 330° |
| 700 hPa | ~2615 m | **16,7 m/s** N 335° | **18,4 m/s** N 336° | **18,2 m/s** N 338° |

> ⚠️ **Wichtige Korrektur durch die Druckflächen:** Die Fixed-Height-Daten (≤180 m)
> suggerieren „fast windstill" — das ist **irreführend.** Schon ab ~300 m frischt der
> Wind stark auf: **~8 m/s (NW) bei 1000 m, ~11 m/s bei 1500 m, 16–18 m/s (60+ km/h)
> bei 2600 m.** Der ruhige Boden liegt unter einer **kräftigen NW-Höhenströmung.**

**Markante Geschwindigkeitsscherung** (Rule): ~2 m/s bei 300 m → 8 m/s bei 1000 m →
11 m/s bei 1500 m. Wer über ~500 m steigt, verlässt die ruhige Bodenschicht und gerät
in zügigen NW-Transport. **Drift:** bodennah gering/wechselhaft, aber ab Fahrthöhe
~1000 m klar **NW → SE (Richtung Graz)**, ~8 m/s → in 2 h ~50+ km.

> **Konsequenz:** Tief (<300 m) fast stationär und ruhig — aber **jeder Steigflug in den
> Fahrthöhenbereich bedeutet kräftigen NW-Wind und eine ausgeprägte Scherzone.** Das ist
> die zentrale Änderung gegenüber dem ersten Eindruck.

---

### 3. Luftraum / Drift-Kegel (Rule 5, ADR 0001)

Bodennah (<300 m) Drift schwach/wechselhaft, Versatz klein. **Aber ab Fahrthöhe
~1000 m: kräftiger NW-Strom (~8 m/s, 315°) → Drift klar nach SE, direkt Richtung
Graz-Stadt und LOWG CTR**, in 2 h ~50+ km. Der Drift-Kegel kreuzt die CTR, sobald man
über die Bodenschicht steigt.

> Gefahrenhinweis, **keine Freigabe.** NOTAM/AIP prüfen, ggf. Koordination LOWG. Tief
> bleiben hält die Drift klein; jeder Steigflug führt nach SE in die CTR.

---

### 4. Turbulenz & Windscherung

- **Richtungsscherung markant nahe Boden:** 10 m N (357°) → 80–120 m W/SW (302°→219° um
  07:00). Dreht 80–140° auf den ersten ~100 m. Bei schwachem Wind harmlos für die
  Struktur, aber **spürbarer Richtungswechsel direkt nach dem Abheben** — Korb kann sich
  drehen/seitlich versetzen.
- **Geschwindigkeitsscherung: markant** (Druckflächen): ~2 m/s bei 300 m → 8 m/s bei
  1000 m → 11 m/s bei 1500 m. Ausgeprägte Scherzone ~500–1500 m AGL — beim Durchsteigen
  Schaukeln/Beschleunigung erwartbar. (Die ≤180-m-Daten allein zeigten das **nicht**.)
- **Konvektive Turbulenz:** CAPE = 0 bis 08:00 → früh keine Thermik.
- **Mechanisch:** schwacher Wind + wahrscheinlich stabile Nachtschicht → ruhig. Terrain
  Stiwoll (Hügel/Hänge): bei dem N-Wind lokale Hangeffekte möglich, vom 2,2-km-Gitter
  nicht aufgelöst.

---

### 5. Sicht, Bewölkung & Nebel (Rule 6)

- **Sicht: ~38–39 km.** Gut.
- **Bewölkung:** 06:00 **85 % mittelhoch** (Ac/As, deutlich über Fahrthöhe), dann
  Auflockerung 07:00 (8 %) / 08:00 (15 %). Keine tiefe Bewölkung. Freezing level ~3500 m.
- **Nebel-Check (Rule 6):** 06:00 T 15,5 / Td 10,1 → **Spread 5,4 °C**, RH 71 %, Wind
  1,5 m/s → **kein Strahlungsnebel.** (07:00 Spread 5,5; 08:00 6,0 — durchgehend trocken
  genug.)
- **Niederschlag:** 0 mm im Fenster.

---

### 6. Niederschlag Vortag/Nacht (24-h-Rückblick, Rule)

24 h vor Start (30.5. 06:00 – 31.5. 06:00): **0 mm, durchgehend trocken.** Auch der
Vortag (30.5.) blieb trocken trotz Nachmittagsbewölkung.

- **Nebel-Verstärkung:** keine — trockener Boden. Nebel-Verdikt (Abschnitt 5) bleibt
  „kein Nebel".
- **Reststabilität:** keine nächtliche Restkonvektion.
- **Boden & Logistik:** Felder trocken; Bergung unproblematisch.

---

### 7. Gewitterneigung (graduiert, Rule + ADR 0002)

- **Im Fenster (06–08):** CAPE = 0 → **vernachlässigbar.**
- **Tagesverlauf:** CAPE steigt zügig **10 (09:00) → 110 (10:00) → 260 J/kg (11:00)**,
  weather_code 1–2, **keine Donner-Codes.** Lifted Index / CIN nicht verfügbar (null).
- **Grad: vernachlässigbar im Fenster, moderat ab spätem Vormittag.** Peak 260 J/kg
  liegt unter der No-Go-Schwelle (~500). **Kein Gewitter-No-Go** — aber der rasche
  CAPE-Anstieg verschärft den Land-by-Trigger (siehe unten).

---

### 8. „Be on the ground by" — Thermik-Onset (Rule 7)

CAPE: **0 bis 08:00**, dann **schneller Anstieg: 10 (09:00) → 110 (10:00) → 260 J/kg
(11:00).** Deutlich rascher und höher als am 30. Mai. Böen tagsüber bis **>60 km/h**
(Nachmittag, außerhalb Fenster). **Thermik-Onset ~09:00, dann zügig.**

> **Landung bis spätestens ~08:30**, abgeleitet aus Thermik-Onset (CAPE springt ab
> 09:00). Nicht verlängern — der Tag wird konvektiv aktiv.

---

### 9. Gesamtbewertung

| Kriterium | Bewertung |
| --- | --- |
| Bodenwind Mittel | ✅ ideal (≤1,5 m/s) |
| **Bodenböen** | ⚠️ **Flag durchgehend ab 06:00; Böe 3,7 m/s nahe No-Go** |
| Sicht | ✅ ~38 km |
| Bewölkung | ⚠️ 06:00 85 % mittelhoch (über Fahrthöhe), löst auf |
| Nebel | ✅ keiner (Spread 5,4 °C) |
| Niederschlag Vortag/Nacht | ✅ 0 mm, trocken |
| Gewitterneigung | ⚠️ moderat ab spätem Vormittag (kein No-Go); verschärft Land-by |
| Konvektion früh | ✅ CAPE 0 bis 08:00 |
| Bodennahe Richtungsscherung | ⚠️ 80–140° Dreher in ersten ~100 m |
| Höhenwind (Druckflächen) | ⛔ **kräftig: ~8 m/s 1000 m, ~11 m/s 1500 m, 18 m/s 2600 m** |
| Geschwindigkeitsscherung 500–1500 m | ⚠️ **markant** (2→11 m/s) |
| Drift ab Fahrthöhe | ⚠️ NW→SE Richtung Graz/LOWG, ~50+ km in 2 h |
| Datenbasis | ⚠️ nur Modell, am Laufrand — frisch nachprüfen |

### Fazit: **FAHRBAR — mit Auflagen**

Ruhig **nur am Boden** (<300 m). Korrektur durch die Druckflächen: darüber liegt eine
**kräftige NW-Höhenströmung mit markanter Scherzone** — entgegen dem ersten Eindruck aus
den ≤180-m-Daten. Damit ähnelt der 31. Mai dem 30. Mai (starker NW-Wind aloft), ist aber
am Boden böiger und konvektiv aktiver. Auflagen:

1. **Höhenwind/Scherung beachten** — über ~500 m frischt es rasch auf (8 m/s bei 1000 m,
   11 m/s bei 1500 m). Steigflug = zügiger NW-Transport + Schaukeln in der Scherzone;
   Fahrhöhe bewusst wählen.
2. **Drift in die LOWG CTR** — ab Fahrthöhe NW→SE Richtung Graz/Flughafen. NOTAM/AIP +
   Koordination klären; tief bleiben hält Drift klein.
3. **Böen am Start beobachten** — 3,7-m/s-Böen schon um 06:00. Bei Böen Richtung 4 m/s
   Start verschieben/abbrechen.
4. **Früh landen (~08:30)** — CAPE springt ab 09:00 (260 J/kg um 11:00).
5. **Richtungsscherung nahe Boden** — Dreher N→W/SW in ersten 100 m; sanft steigen.
6. **Daten frisch prüfen** — keine Messung, Lauf endet ~09:00; vor Rig-up neuen Lauf +
   lokale Beobachtung.
