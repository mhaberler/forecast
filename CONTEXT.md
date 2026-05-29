# Context: Ballonfahrt-Wetterbriefing

Glossary and standing rules for hot-air-balloon flight weather briefings produced
in this directory. Each briefing assesses launch/flight/landing conditions for a
specific site, date and time window from radiosonde + ICON-D2 model data.

This file is a glossary and rulebook, not a spec or scratch pad.

## Terms

### Briefing
A weather assessment for one planned flight: a named launch site, a date, a
local-time window, and a planned duration. Output covers ground wind, flight-level
wind/drift, turbulence & shear, visibility & cloud, precipitation, temperature, and
an overall go / no-go-with-conditions verdict. The 4-April-2026 README is the
canonical output template.

### Profile (Vertikalprofil)
A vertical column of forecast/observed values (height, pressure, T, dewpoint, wind
dir/speed, RH) for one location at one valid time. A briefing normally wants one
profile per hour of the planned window (e.g. 06/07/08 local).

## Standing rules

### Incomplete attached data → flag + fill from Open-Meteo
If the prompt promises data (e.g. profiles "für 6, 7 und 8 Uhr") but fewer are
actually attached, treat the gap as a safety flag:
1. Explicitly call out the mismatch in the briefing.
2. Fill missing hours from the Open-Meteo ICON-D2 hourly endpoint for the launch
   site's grid point.
3. Label every figure's provenance: attached file vs. fetched vs. radiosonde.
Never silently paper over a data gap; never refuse outright when Open-Meteo can fill it.

### Briefing reports, pilot decides the ceiling

The briefing reports the wind/height profile and flags the altitude band where wind
strengthens (e.g. "über 1000 m AGL >7 m/s"). It does NOT prescribe a maximum flight
altitude — that is the pilot's decision. State facts and flag the strong-wind band;
do not issue a "maximale Fahrhöhe X m" recommendation.

### Analyzed flight-altitude range (Fahrthöhenbereich) is seasonal

The briefing analyzes and reports conditions across a "betrachteter Fahrthöhenbereich"
from the surface up to a seasonal upper edge:

- **Sommer (Apr–Sep):** Boden bis **2000 m AGL**.
- **Winter (Okt–Mär):** Boden bis **FL180** (~5500 m, pressure altitude).

This is a DESCRIPTIVE analysis range — the heights worth examining for that season's
flight — NOT a prescribed ceiling. The pilot still owns the actual ceiling decision
(see above and ADR 0001). If the data horizon ends below the seasonal edge (e.g.
Open-Meteo levels stop at 180 m), report up to the data limit and say so.

### Ground-wind verdict scale (mean 10 m wind)

Anchor the launch/landing verdict on this band:

- ≤2 m/s — ideal
- 2–3 m/s — good
- 3–4 m/s — marginal (experienced only)
- >4 m/s — no-go for launch

Gusts are a separate flag: a gust spread >50% over the mean is called out even when
the mean is in the "good" band. (Note: this supersedes the 4-April README, which
used a looser ~4 m/s anchor. Use 3 m/s.)

### Radiosonde weight by age (and distance)

Weight the attached sounding by its age relative to launch:

- <6 h — strong corroboration; "Vertrauen hoch" allowed.
- 6–18 h — pattern-only; note the age caveat.
- >18 h — background context only; do NOT claim it "confirms" the forecast, and
  advise consulting a fresh morning sounding before rig-up.

A sonde station >25 km from the launch site (or in markedly different terrain, e.g.
valley vs. ridge) adds a caveat at any age.

### Drift cone & airspace flag

From the wind/height profile, project the drift direction and rough distance over the
planned duration (the "drift cone"). Name any controlled airspace it points toward
(e.g. Graz LOWG CTR, SE of Stiwoll) and flag it as a hazard. The briefing flags but
does NOT clear airspace: always state the pilot must check NOTAM/AIP and obtain any
required coordination. Never silently drop airspace risk. See ADR 0001.

### Radiation-fog reasoning is mandatory at dawn

Every dawn/calm briefing reasons about radiation fog independently of the model's
visibility field (gridded models smooth away shallow valley fog). Compute surface
T−Td spread and RH and flag fog risk when: spread <2–3 °C, RH >95%, wind <1 m/s, and
clear overnight sky. Valley/basin launch sites get extra weight. Report the spread
even when the conclusion is "no fog", so the reasoning is visible.

### Prior precipitation (24 h look-back) is a mandatory section

Fetch hourly precipitation for the 24 h ending at the launch hour (Open-Meteo
`past_days`; covers previous afternoon + overnight + dawn). Report total mm and when
it stopped — rain ending near dawn is the worst case. The section covers all three:

1. **Fog/low-stratus amplifier:** wet ground + clearing + light wind raises fog and
   low-stratus risk. Overnight/dawn rain upgrades the radiation-fog verdict even when
   the current T−Td spread looks moderate. Feeds the dawn-fog rule above.
2. **Residual instability:** post-frontal / post-convective leftover — lingering
   showers, residual CAPE, unstable airmass carried into the morning window.
3. **Ground & logistics:** wet/muddy launch & landing fields, retrieve-vehicle access,
   soaked-envelope pack-up.

Not a standalone go/no-go, but a modifier to the fog verdict and a logistics flag.

### Precip & gusts are observed over an area, not just the launch point

ICON-D2 forecasts precipitation and gusts for the whole region, and a clean point
forecast at the launch site can sit next to a shower or gust field that drifts onto the
flight. So observe both over a **box centred on the launch site**:

- **Sommer (Apr–Sep): 30×30 km.**
- **Winter (Okt–Mär): 100×100 km.**

Sample the box on a **coarse grid sized to the box** (summer ~5×5 ≈ 7 km spacing;
winter ~5×5 ≈ 25 km spacing) — convective cells and gust fields at these scales exceed
the spacing, so nothing large slips between samples. For precip and gusts report: the
**box maximum**, **where** it is (bearing + distance from launch), and whether it is
**upwind** (drifting toward the flight). The box maximum governs the flag — a clean
launch-point value alone no longer justifies "trocken/ruhig".

Judge "upwind" from **both** surface (10 m) and flight-level wind (surface vs. aloft can
differ sharply — see 31 May); for convective cells use a **mid-level steering wind
(~700 hPa)**, which governs cell movement. Note which layer applies.

### "Be on the ground by" = thermal onset

The recommended land-by time is governed by the **start of thermal activity**, not a
fixed clock time. Use CAPE rising off zero as the primary proxy for thermal onset, and
gusts exceeding the ground-wind no-go band as the secondary trigger; the land-by time
is the last hour before whichever comes first. Derive it per-flight from that day's
data (do not hardcode e.g. "08:30").

### Gewitterneigung — graded, with a no-go tier

Distinct from thermal onset (which only sets land-by time). Assess deep-convection /
thunderstorm potential from CAPE magnitude + Lifted Index + CIN + weather_code (thunder
codes) + the daily timing/trend of CAPE. Grade:

- **negligible** — CAPE <~300 J/kg all morning → note only.
- **moderate** — CAPE building to several hundred by late morning → tighten the land-by
  time and flag developing risk.
- **high → NO-GO** — CAPE >~500 J/kg in or within ~hours of the window, OR thunder in
  weather_code within ~3 h of the window, OR Lifted Index ≲ −2 with low CIN →
  recommend against launching at all.

This is the one rule that can recommend against flying outright (not just shorten the
flight), because deep convection near a balloon — gust fronts, downbursts, rapid wind
shifts — is life-threatening. See ADR 0002 for why this overrides the otherwise
"flag, don't limit" stance of ADR 0001.

### Höhenwind & Drift uses pressure levels (direct HTTP)

The fixed-height wind levels exposed by the Open-Meteo MCP tool stop at 180 m AGL,
which leaves most of the Fahrthöhenbereich uncovered (and on 31 May hid a 7–18 m/s NW
stream above 800 m). The MCP tool does NOT expose pressure-level variables, so fetch
them by calling the Open-Meteo HTTP API directly (e.g. curl/WebFetch) with
`hourly=wind_speed_<L>hPa,wind_direction_<L>hPa,geopotential_height_<L>hPa` and
`&models=dwd_icon_d2&wind_speed_unit=ms`.

Rules:

- Report two columns **side by side, not merged**: the fixed-height levels (10/80/120/
  180 m, MCP) and the pressure levels. Showing both surfaces where they disagree
  (model artifact) instead of hiding it behind a smooth blend.
- Report pressure levels from the first one **above the surface** up to **700 hPa**
  (~2600 m, just above the summer cap, so the reader sees what's just over the band).
  In winter (FL180 band) extend upward (600/500/400/300 hPa).
- **Drop any level at or below the surface** (at Stiwoll 507 m MSL, 1000 hPa ≈ −370 m
  AGL — meaningless).
- Label every pressure level with BOTH hPa and computed **m AGL** = geopotential height
  − site elevation MSL, so it lines up with the fixed-height column.

### Forecast confidence: ICON ensemble + cross-model agreement

Every briefing carries an explicit confidence/uncertainty statement, derived from
**two independent signals** — not presented as if one deterministic run were ground
truth:

1. **ICON-D2 ensemble spread** — pull `icon_d2_eps` (Open-Meteo ensemble endpoint) and
   report the member spread (min–max / mean) for the decision-driving fields: 10 m wind
   & gusts, CAPE, precipitation. This measures the *magnitude* of uncertainty.
2. **Cross-model agreement** — does the surface spine (GeoSphere AROME-Austria) and,
   where in range, AROME agree with ICON-D2 on the key fields? Divergence between two
   independent high-res models is itself a confidence-lowering flag.

Translate to a verdict:

- **hoch** — ensemble tightly clustered AND models agree.
- **mittel** — moderate spread or one field where models diverge; name it.
- **niedrig** — wide ensemble spread OR models clearly disagree → verdict is
  conditional, advise re-checking a fresh run.

Lead time and radiosonde corroboration (existing rule) feed the same statement.

### AROME is primary where it covers the site

Météo-France AROME (1.3 km, `meteofrance_arome_france_hd`) resolves Alpine terrain
better than ICON-D2 (2.2 km). **Where AROME covers the launch site, it is the primary
model**; ICON-D2 fills everything outside AROME's domain. The model spine is therefore
location-dependent.

Always **range-check first**: AROME's domain is France + immediate borders (W Germany,
N Italy, NE Spain, far-W Austria). It does NOT cover Stiwoll / eastern Austria — there
the API returns null values or "No data available", and the briefing falls back to
ICON-D2 as primary. State which model is primary in the briefing.

ICON-D2 remains the canonical fallback and still feeds the ensemble-confidence rule
(`icon_d2_eps`); AROME has no ensemble exposed here.

### GeoSphere Austria is primary for surface fields (two-spine split)

For Austrian sites the briefing uses a **two-spine model split**:

- **Surface fields → GeoSphere AROME-Austria** (`geosphere_arome_austria` via Open-Meteo,
  2.5 km, 60 h, covers all of Austria incl. Stiwoll): ground **wind, temperature,
  precipitation, gusts**. This is the Alpine high-res model and is primary where terrain
  matters most — the surface.
- **Aloft → ICON-D2**: upper-air/pressure-level winds, drift, CAPE, freezing level.

The split **propagates to every surface-field consumer**: the area-box precip/gust scan
and the 24 h prior-precip look-back also use GeoSphere where it covers. Outside
GeoSphere's domain, ICON-D2 is the surface fallback. State the surface spine in the
briefing.

### Units

Wind: m/s primary (matches the radiosonde + ICON profile source files and HAB
launch-limit convention), km/h in parentheses. Headings: degrees + cardinal. Heights:
m AGL (note site elevation MSL once).
