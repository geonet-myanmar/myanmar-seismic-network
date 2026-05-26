# Myanmar Seismic Network — Design Rationale

*Geographical Society of Myanmar (GSM) &middot; 2026 redesign*

This document is the scientific record behind the interactive portal in `index.html`. It defines why the national network has 32 stations distributed 4 / 12 / 6 / 4 / 6 across five tectonic corridors, why the Yangon microzonation tier uses a 6 / 12 / ~120 layout, and how every numeric claim in the UI maps back to an engineering or seismological criterion.

---

## 1. Objectives and scope

The redesigned network has three concurrent missions:

1. **Microtectonic detection along the Sagaing Fault and adjacent active zones** — target magnitude of completeness *M*<sub>c</sub> &le; 1.5 within 50 km of the Sagaing trace from Myitkyina to Mottama, and *M*<sub>c</sub> &le; 2.5 nationwide.
2. **Urban hazard characterization for Yangon** — site response (f<sub>0</sub>, A<sub>0</sub>, V<sub>s30</sub>, NEHRP class) at neighbourhood scale (~250–500 m spacing in basin areas) suitable for code-quality microzonation maps and ShakeMap site corrections.
3. **Anchor data for future Earthquake Early Warning (EEW)** — at least three "trigger-grade" stations within 80 km of every major urban centre (Mandalay, Naypyidaw, Bago, Yangon, Mawlamyine) to make a regional EEW algorithm feasible in Phase 3.

Scope alignment: faults follow the *GSM 2011 Tectonic Map of Myanmar* (`Myanmar_Tectonic_Map_2011.geojson`). Station naming follows FDSN conventions (network code `MM`, station code corridor-prefixed e.g. `CS-NPT` for the central-south Sagaing Naypyidaw site).

## 2. Detection-threshold rationale for station spacing

For a network of vertical-component sensors with typical noise floor near the Peterson NLNM at 1 Hz and a propagation attenuation appropriate for the Burma microplate, the nearest-station detection distance for a four-station location (Wiemer & Wyss 2000; Bormann 2012) is approximately:

> *M*<sub>c</sub> &asymp; *a* + *b* &middot; log<sub>10</sub>(*d*<sub>nearest</sub>)

with *a* &asymp; 0.5, *b* &asymp; 1.6 for the regional crustal model. To resolve *M*<sub>c</sub> = 1.5 along the Sagaing trace, the nearest-station distance must be &le; ~25 km, which — accounting for the requirement of four stations bracketing the source — translates to a **target inter-station spacing of 50–60 km along strike** in the central-southern Sagaing corridor.

Resulting per-corridor design spacing in the portal (`nationalStations` in `index.html`):

| Corridor | Stations | Mean spacing | Justification |
|---|---|---|---|
| N-Sagaing (Myitkyina → Sagaing) | 4 | ~110 km | Lower seismicity rate, terrain access constrained; *M*<sub>c</sub> ~2.0 acceptable. |
| C-S Sagaing (Mandalay → Mottama) | 12 | ~55 km | Highest priority corridor: dense urban exposure, Mw 7 historical recurrence; *M*<sub>c</sub> &le; 1.5 target. |
| Indo-Burma Ranges | 6 | ~80 km | Subduction-related deep events dominate; broadband emphasis for tele- and regional seismicity. |
| Mon-Kayin | 4 | ~70 km | Transition zone to Sumatra-Andaman influence; one EEW-trigger hybrid at Loikaw. |
| Shan (eastern plateau) | 6 | ~100 km | Lower seismicity but Kyaukme/Nam Ma fault systems require coverage; broadband emphasis. |

Each corridor includes **at least one off-axis station** placed 25–40 km perpendicular to the dominant fault trace. This azimuthal diversity is required to resolve source mechanisms via first-motion polarities and moment-tensor inversions — a co-linear array along strike would alias these solutions.

## 3. Sensor allocation

The data model in `index.html` records `sensor_type` per station as one of `broadband`, `strong-motion`, or `hybrid`. Allocation principle:

- **Broadband** (Trillium Compact 120s, Guralp 6TD; 100 Hz sampling) — passive imaging, regional tectonics, Sagaing creep monitoring, ambient-noise tomography. Preferred at quiet (noise class A/B) sites away from cities.
- **Strong-motion accelerographs** (Episensor ES-T, CMG-5T; 200 Hz sampling, &ge; ±2 g range) — urban shaking, building codes, ShakeMap input. Sited in cities and on engineered structures' free-field pads.
- **Hybrid co-located pairs** — both instruments share a vault and timing; used at "priority urban + fault" sites (Sagaing, Bago, Naypyidaw, Mandalay) and at the four candidate EEW trigger nodes (Wuntho, Tatkon, Loikaw, Tachileik off-axis).

Resulting mix:

| Corridor | Broadband | Strong-motion | Hybrid |
|---|---|---|---|
| N-Sagaing | 3 | 0 | 1 |
| C-S Sagaing | 6 | 3 | 3 |
| Indo-Burma | 4 | 1 | 1 |
| Mon-Kayin | 2 | 1 | 1 |
| Shan | 4 | 1 | 1 |
| **Total** | **19** | **6** | **7** |

## 4. Site selection and ambient noise

Each candidate site is assigned a `noise_class` (A through D, A quietest) by comparison of its 1-week probabilistic power spectral density against the Peterson 1993 NLNM/NHNM envelope. Acceptance thresholds:

- **Class A (best)**: median PSD within 6 dB of NLNM at 0.1–10 Hz. Borehole vaults preferred. Required for primary broadband fault-corridor stations.
- **Class B**: within 12 dB of NLNM; surface vault acceptable.
- **Class C**: free-field pad; tolerable for strong-motion accelerographs (anti-aliased noise floor irrelevant at engineering bandwidths).
- **Class D**: building free-field; only for urban strong-motion where structural response is the target.

Heuristic siting rules (encoded as generation constraints in the station list, not enforced at runtime):

- &ge; 2 km from highways and railways (cultural noise &gt; 1 Hz).
- &ge; 500 m from river channels (water-borne microseisms at 0.1–0.5 Hz, seasonally variable).
- &ge; 200 m from large rotating machinery (mills, pumps).
- Vault footings on bedrock or stiff residual soil; avoid alluvium for broadband.
- Seasonal noise survey **before** vault construction (one week wet season + one week dry season).

## 5. Power and telemetry redundancy

Stations carry `power` and `telemetry` / `telemetry_redundant` fields. N+1 redundancy targets per tier:

- **EEW-trigger and hybrid sites**: grid + UPS + solar-and-battery (72 h autonomy without grid or sun); dual telemetry path (primary FTTX or 4G-LTE, secondary VSAT or Iridium SBD).
- **Primary broadband fault-corridor sites**: grid + UPS, solar-and-battery for remote (Indo-Burma, Shan plateau); single telemetry if VSAT, dual if grid-fed.
- **Urban strong-motion**: grid + UPS only; on-station ring buffer ≥ 72 h to ride out internet outages.

The portal's "Power Resilience" stat counts any station whose `power` includes `UPS` or `solar` as resilient. The current planning roster has all 32 stations meeting this criterion (100 %); the `grid-only` filter option in the portal exists so future planning additions that lack UPS or solar can be flagged.

## 6. GNSS co-location and EEW integration roadmap

The data model reserves a `gnss_colocated` boolean. The Sagaing Fault accommodates ~18 mm/yr of right-lateral slip with a creep–lock transition north of Mandalay; co-located GNSS at Mogaung, Wuntho, Tatkon, Bago, Mogok, Kengtung, Tachileik, Dawei, and Sittwe is recommended to bracket the creep transition and the Indo-Burma subduction interface. Co-located stations also enable real-time displacement-domain magnitude estimation (Crowell et al. 2013) that mitigates near-source magnitude saturation in classical P-wave EEW.

EEW deployment is **out of scope for this design cycle** but the data model is forward-compatible: the `eew_role` field tags each station as `trigger`, `secondary`, or `none`. The current roster has **13 trigger-class stations**, comfortably above the ~9 minimum derived from JMA / ShakeAlert / EEWS-Italy literature for a country of Myanmar's footprint (one trigger per ~75 000 km² with urban clusters); the surplus reflects deliberate redundancy along the central Sagaing corridor. Expected blind-zone radii:

- Mandalay: ~12 km (three trigger stations within 35 km)
- Naypyidaw: ~10 km
- Bago: ~14 km
- Yangon: ~22 km (no in-city trigger; Bago and Naypyidaw provide first-detection)
- Mawlamyine: ~18 km

## 7. Yangon microzonation methodology

Three-tier layout:

- **6 permanent stations** (`yangonPermanent`) — broadband + co-located accelerograph + reference HVSR. One Pegu-ridge rock reference (Hmawbi); five basin stations spanning the Hlaing basin, Pazundaung, Yangon-river delta, Insein transition, and Thanlyin delta. These provide multi-year continuous records for empirical site amplification (standard spectral ratio against the rock reference, Borcherdt 1970).
- **12 mobile / temporary stations** (`yangonMobile`) — strong-motion accelerographs on building free-field pads. Quarterly rotation through 12 priority neighbourhoods; used to densify the empirical record after aftershock sequences or during noise campaigns.
- **~120 HVSR survey points** (`yangonSurvey`) — single-station microtremor measurements per the SESAME 2004 guidelines (≥ 20 min recording, ≥ 10 stable windows, criteria for f<sub>0</sub> reliability and amplitude clarity). Layout biased ~70 % to soft-soil polygons (Hlaing, Pazundaung, Yangon delta), ~20 % transition zone, ~10 % Pegu ridge.

V<sub>s30</sub> estimation:

- **Direct**: 1D microtremor array (SPAC and/or F-K) at the 6 permanent sites — yields V<sub>s</sub>(z) profiles to ~30 m depth.
- **Proxy**: Wald & Allen (2007) topographic-slope V<sub>s30</sub> at survey points lacking array data, scaled to the locally calibrated relation.
- **Cross-check**: dispersion-derived V<sub>s30</sub> against H/V resonance for thickness consistency (h ≈ V<sub>s</sub>/4f<sub>0</sub>).

Site classification follows NEHRP (Building Seismic Safety Council 2020) with Eurocode-8 cross-reference for any structures-focused report:

| NEHRP | V<sub>s30</sub> (m/s) | Eurocode-8 |
|---|---|---|
| B (rock) | ≥ 760 | A |
| C (very dense soil / soft rock) | 360–760 | B |
| D (stiff soil) | 180–360 | C |
| E (soft soil) | &lt; 180 | D / S1 |

## 8. ShakeMap and site-amplification workflow

The portal's ShakeMap module (`tabShakeMap`) implements the minimum-viable pipeline:

1. **GMPE** — Boore-Atkinson 2008-style attenuation parameterised by *M*<sub>w</sub>, hypocentral distance *R*, and station V<sub>s30</sub>. Coded as `computePGA(M, R, vs30)` in `index.html`. PGA → MMI conversion uses Worden et al. 2012 bi-linear (`pga2mmi`).
2. **Site correction** — each station's V<sub>s30</sub> (derived from `noise_class` proxy when no direct value present) modulates the GMPE log-amplitude term. For permanent Yangon stations the empirical SSR (computed offline from observed records, not in the portal) should override the proxy.
3. **Spatial interpolation** — inverse distance weighting (IDW) over a rectangular grid (national bbox for *M* ≥ 6.0 events; Yangon-local bbox for local events). Implemented as `idwSurface(samples, bbox, cell, p, rockBias)`. The `rockBias` switch up-weights rock-reference stations by 2× so basin amplifications do not bleed onto ridges.
4. **Rendering** — colour-ramped Float32 grid is rasterised to a 2D canvas and projected as a Leaflet `imageOverlay`. Palette is the USGS ShakeMap green→yellow→orange→red→purple sequence for MMI II–IX+.

**Kriging is deliberately deferred** to keep the portal dependency-free (no JS geostatistics library). For production hazard reports the ShakeMap-style workflow should be re-run in `OpenQuake`, `ShakeMap v4` (USGS), or `pyGMM` with ordinary kriging, sub-event finite-fault models, and topographic site amplification.

A separate **static Yangon amplification overlay** (`drawAmplificationHeatmap`) interpolates the survey-point A<sub>0</sub> field directly, producing a continuous microzonation surface independent of any simulated event.

## 9. International references

- **Network design**: FDSN Recommended Practices for Station Naming and Metadata (2019); IRIS MUSTANG data-quality metrics catalogue.
- **Hazard models**: GEM OpenQuake-engine v3.x; Pagani et al. 2014 (GEM hazard methodology).
- **GMPE family**: Boore & Atkinson 2008; Atkinson & Boore 2006 (Bormann recommendations for Asian crustal models).
- **PGA→MMI**: Worden, Gerstenberger, Rhoades & Wald 2012.
- **ShakeMap workflow**: Worden & Wald 2016, *USGS ShakeMap Manual v4* (USGS Open-File Report 2016-1083).
- **Site characterization**: Borcherdt 1994 (Vs30 site classes); Wald & Allen 2007 (topographic-slope proxy); BSSC 2020 NEHRP Recommended Provisions; CEN EN 1998-1 (Eurocode-8).
- **HVSR**: Nakamura 1989; SESAME European Project 2004 guidelines for ambient-noise H/V analysis.
- **EEW**: Allen & Melgar 2019 (review); Kuyuk & Allen 2013 (ShakeAlert blind-zone analysis); JMA 2008 EEW technical reports; INGV EEWS-Italy design notes.

## 10. Phased deployment roadmap

| Phase | Year | Stations installed | Cumulative | Notes |
|---|---|---|---|---|
| 1 | 2026 | N-Sagaing × 4 + Mandalay/Sagaing hybrids × 3 + Yangon permanents × 6 | 13 | Establish backbone + Yangon microzonation reference. |
| 2 | 2027 | Complete C-S Sagaing corridor (9 remaining) + Indo-Burma (6) | 28 | Achieve *M*<sub>c</sub> = 1.5 along central Sagaing; deploy Yangon mobile fleet (12) and run the HVSR survey campaign (~120 points). |
| 3 | 2028 | Shan (6) + Mon-Kayin (4) + first GNSS co-locations | 38 (10 GNSS) | Round out national coverage; begin EEW pilot for Mandalay/Naypyidaw corridor. |

Beyond Phase 3 — extensions to consider, listed here so the data model can carry the fields when ready:

- **Building structural arrays** (10–20 instrumented buildings in Yangon and Mandalay) for engineering response studies.
- **Ocean-bottom seismometers** on the Andaman shelf for Indo-Burma subduction interface monitoring.
- **InSAR co-processing** with Sentinel-1 ascending/descending tracks for interseismic strain accumulation maps along the Sagaing fault.

---

*Document version: 1.0 &middot; 2026-05-26 &middot; companion to `index.html`.*
