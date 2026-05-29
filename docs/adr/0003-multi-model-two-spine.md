# Two-spine, location-dependent model selection

Briefings no longer draw from a single model. **Surface fields** (ground wind,
temperature, precipitation, gusts — including the area-box scan and 24 h prior-precip
look-back) come from **GeoSphere AROME-Austria** (2.5 km) where it covers the site;
**aloft** (pressure-level winds, drift, CAPE, freezing level) comes from **ICON-D2**.
Where Météo-France **AROME** (1.3 km) covers the site it is primary instead. Outside
both high-res domains, ICON-D2 is the fallback for everything. The model "spine" is thus
both split by altitude and dependent on location.

We chose this over a single canonical model (rejected: ICON-D2's 2.2 km grid smooths
Alpine terrain exactly where surface wind/gust accuracy matters most, and Austria has a
purpose-built 2.5 km AROME) and over making one high-res model primary everywhere
(rejected: AROME-France doesn't reach eastern Austria, GeoSphere doesn't reach far
abroad — no single high-res model covers every site). Confidence is no longer one model's
ensemble alone: it combines ICON-D2 ensemble spread (`icon_d2_eps`) with cross-model
agreement between the independent high-res models. Recording this because a future reader
will see different sections sourced from different models, and the primary model change
by location, and reasonably ask why — the answer is terrain-resolution accuracy traded
against the impossibility of one model covering all sites.
