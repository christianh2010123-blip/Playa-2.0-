---
format: 1920x1080
duration: 36s
message: "Cada visita de campo se convierte en un punto del mapa: 53 sitios costeros bajo seguimiento sistemático."
arc: Hook (stat) → Message → Before (pain) → Bridge (map) → Proof (proposals) → Benefit (coverage) → Brand/CTA
audience: equipos de gestión costera y stakeholders de conservación
mode: collaborative
music: none
---

## Video direction

- **Palette** (from `frame.md`): paper `#F7F8F6` ground, ink `#172B2F` for headlines/body, accent `#168FC5` (ink-soft) for emphasis, data, and UI-style chrome. Frames 4–5 additionally reuse the site's own zone colors as a closed set — `#168FC5` La Paz, `#E4572E` San Miguel, `#2F8F83` La Unión — never introduced elsewhere.
- **Type**: display/headline text is `frame.md`'s Fraunces display ramp; body/labels are the Inter reading ramp; all-caps chrome (eyebrows, tags, stat labels) is JetBrains Mono mono-tag/mono-chrome.
- **Motion grammar + reveal model**: `power3` long-tail settle on every entrance; nothing bouncy/elastic. Each frame reveals only what the VO is saying at t=0, then one further piece per spoken cue, weighted into the back ~50% of the shot. Holds end every shot except the final frame's own exit.
- **Rhythm / held-frame allocation**: Frame 2 (title) and Frame 7 (brand outro) are the two deliberate held/breather beats — content resolves early and simply sits, calm. Frames 1, 3, 4, 5, 6 build sequentially across their full duration timed to the VO.
- **Aliveness during holds**: subtle jitter only (`sine-wave-loop`, low amplitude) on Frame 2's title and Frame 7's logo; no breathing, no drift, no infinite loops.
- **Negative list**: no stock photography, no purple-blue "AI" gradients, no browser chrome / cursor / UI screen-recording aesthetic (this is a data/report film, not a product screen demo), no bouncy/elastic eases, no lazy breathing, no back-half camera pan/push.

## Frame 1 — Cifras del terreno

- scene: One exploding stat count-up in silence on the cobalt grid ground — 53, then 3.
- voiceover: "Cincuenta y tres puntos. Tres departamentos. Una costa por cuidar."
- duration: 3.947s
- transition_in: cut
- status: animated
- src: compositions/frames/01-cifras.html
- type: hook
- persuasion: Statistical proof
- beat: intrigue
- blueprint: dataviz-countup (Reproduce)
- asset_candidates:
- sfx: soft riser under the count-up

Scene 1 (0.0–2.4s): solid paper ground; "53" seats dead-center as a value-scaled counter (`counting-dynamic-scale`, → `counting-dynamic-scale`) counting 0→53 on one power3 settle as the VO says "cincuenta y tres puntos"; mono label "puntos relevados" fades in beneath on its own beat once the number lands. Centered template, ~45% of frame.
Scene 2 (2.4–3.8s): as the VO names "tres departamentos", a second smaller counter drops in below-right in accent ink-soft, counting 0→3 (`counting-dynamic-scale`); the "53" settles slightly upward to make room — asymmetric hierarchy (53 at 3:1 scale over 3).
Scene 3 (3.8–5.0s): both numbers hold still; the mono line "— una costa por cuidar —" per-word staggers in beneath (`dynamic-content-sequencing`) on the VO's last phrase, then the frame holds — no further motion, at most subtle jitter on the "53".

narrativeRole: Opens on scale, not on the product name — the number of surveyed points and departments creates the stakes before anyone knows what "Bitácora de Campo" is.
keyMessage: This is a big, real, systematic survey — not a mockup.

## Frame 2 — Bitácora de Campo

- scene: The title lockup lands — "Bitácora de Campo" in Fraunces, then the message line beneath it.
- voiceover: "Bitácora de Campo: cada visita se convierte en un punto del mapa."
- duration: 3.733s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/02-titulo.html
- type: product_intro
- persuasion: Future pacing
- beat: clarity
- blueprint: titlecard-reveal (Reproduce)
- asset_candidates:

Scene 1 (0.0–1.2s): solid paper ground; the mono eyebrow "componente 2 · levantamiento de campo" per-word staggers in top-center (`dynamic-content-sequencing`) as the VO begins — nothing else on screen yet. Centered template.
Scene 2 (1.2–3.0s): as the VO says "Bitácora de Campo", the title assembles via per-word staggered reveal (`dynamic-content-sequencing`) on a power3 settle, large centered display — the clear hierarchy anchor (3:1 over the eyebrow).
Scene 3 (3.0–6.0s): as the VO delivers the message clause, the italic accent line "cada visita se convierte en un punto del mapa" fades/settles beneath the title (power3); once landed, the whole card holds still — a deliberate breather beat — with only subtle jitter (`sine-wave-loop`, low amplitude) on the title to keep it alive.

narrativeRole: Lands the brief's `message` by beat 2, per story-spine — everything after this is evidence for this claim.
keyMessage: The product's promise, stated once, plainly.

## Frame 3 — Antes: datos sueltos

- scene: Loose GPS coordinate strings, photo thumbnails, and the three field-day dates (16, 23, 28 julio) scatter untidily across the frame, each landing solo.
- voiceover: "Antes: coordenadas sueltas. Fotos sin ordenar. Tres jornadas de campo, sin cruzar entre sí."
- duration: 5.269s
- transition_in: crossfade
- status: animated
- src: compositions/frames/03-antes.html
- type: pain_point
- persuasion: Negative contrast
- beat: overwhelm
- blueprint: kinetic-type-beats (Adapt)
- asset_candidates:
- sfx: soft paper-shuffle texture under Scene 1

Adapt: keep the "3–5 short pain statements each landing solo" signature; instead of a bare canvas, each statement lands paired with a scattered wireframe prop (a coordinate string or a photo placeholder) so the disorder is shown, not just said.
Scene 1 (0.0–1.5s): mono eyebrow "ANTES" flashes in top-left on a hard-cut word-swap (`discrete-text-sequence`) as the VO opens; "coordenadas sueltas" hard-cuts in top-right, opposite corner — nothing else yet. Rule-of-thirds, sparse.
Scene 2 (1.5–3.5s): as the VO says "fotos sin ordenar", two photo-placeholder cards scatter in at uneven angles/positions lower-left via cluster→outward expansion (`center-outward-expansion`); three loose coordinate strings hard-cut in one by one on the right, unaligned — deliberately un-gridded, ≥3 depth layers.
Scene 3 (3.5–6.0s): as the VO lands "tres jornadas de campo, sin cruzar entre sí", the italic line "16 · 23 · 28 julio — sin cruzar entre sí" hard-cuts in bottom-center (`discrete-text-sequence`); frame holds on the clutter — the mess itself is the held read, priming the relief of Frame 4.

narrativeRole: Names the old, fragmented way of working so Frame 4's map lands as relief, not just a feature.
keyMessage: Field data used to live in disconnected pieces.

## Frame 4 — El mapa georreferenciado

- scene: A custom coastal-outline map builds in over La Paz / San Miguel / La Unión; colored pins drop in zone by zone as the camera pans/pushes across the coastline.
- voiceover: "Ahora, cada coordenada tomada en campo aparece en un mapa — el color marca la zona de playa."
- duration: 5.376s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/04-mapa.html
- type: feature_showcase
- persuasion: Show-don't-tell proof
- beat: relief + clarity
- blueprint: camera-journey (Adapt)
- asset_candidates:
- sfx: gentle whoosh into the map reveal

Adapt: keep the "flying camera explores the generated artifact while the VO makes one calm claim" signature; the artifact is a custom SVG coastline map (no real Leaflet/basemap available) with zone-colored pins, not a product screen.
Scene 1 (0.0–1.5s): mono eyebrow "MAPA GEORREFERENCIADO" and headline "Cada coordenada, en su lugar" per-word stagger in top-left (`dynamic-content-sequencing`) as the VO opens; map area still empty. Asymmetric 70/30, headline over map.
Scene 2 (1.5–5.0s): as the VO says "cada coordenada tomada en campo aparece en un mapa", the coastline map outline self-draws (`svg-path-draw`) and pins drop in one by one, ordered La Paz → San Miguel → La Unión, each on its zone color, while a slow single push (`multi-phase-camera`) moves the camera across the map — matches "el color marca la zona de playa".
Scene 3 (5.0–8.0s): as the last pins land, the three zone-legend labels per-word stagger in along the bottom (`dynamic-content-sequencing`); camera settles to a dead stop — no back-half pan — and the map holds, fully populated, as the held proof of the claim.

narrativeRole: The bridge beat — turns the Frame-3 mess into the one living map, the visual proof of the "field to map" promise.
keyMessage: Every field point is now geolocated and zone-coded.

## Frame 5 — Evidencia por sitio

- scene: A grid of proposal cards self-assembles — each pairing a site photo silhouette with a small location-pin glyph and a zone tag — building up toward "53 sitios."
- voiceover: "Fotografía del sitio. Mapa de ubicación. Zona de influencia. Cincuenta y tres propuestas, con evidencia real de campo."
- duration: 7.211s
- transition_in: push-slide LEFT
- status: animated
- src: compositions/frames/05-evidencia.html
- type: feature_showcase
- persuasion: Show-don't-tell proof
- beat: confidence
- blueprint: grid-card-assemble (Reproduce)
- asset_candidates:

Scene 1 (0.0–1.5s): mono eyebrow "EVIDENCIA POR SITIO" and headline "Foto + mapa, por propuesta" per-word stagger in top-left; grid area empty. Rule-of-thirds, headline over grid.
Scene 2 (1.5–6.0s): as the VO says "fotografía del sitio, mapa de ubicación, zona de influencia", proposal cards self-assemble into a 4×2 grid one by one via cluster→outward expansion (`center-outward-expansion`), each card revealing its photo-silhouette + small map-pin glyph + zone-color tag in sequence — one card per spoken phrase, not all at once. Grid template, ≥3 depth layers (grid, card, glyph).
Scene 3 (6.0–8.0s): as the VO lands "cincuenta y tres propuestas, con evidencia real de campo", the last card becomes a "+46 más…" counter card via value-scaled counter (`counting-dynamic-scale`) and the top-right "53 sitios" tag lands in accent coral; grid holds fully assembled, still.

narrativeRole: Proves the survey's rigor with the site's own criteria (photo + map per site) instead of a generic feature list.
keyMessage: Every proposed site carries real, traceable field evidence.

## Frame 6 — Cobertura verificada

- scene: A pinned claim ("Cobertura verificada en el terreno") holds center while "10 playas", "3 departamentos", "52 de 53 puntos relevados" cycle beneath it.
- voiceover: "Diez playas. Tres departamentos. Cincuenta y dos de cincuenta y tres puntos ya relevados."
- duration: 5.44s
- transition_in: crossfade
- status: animated
- src: compositions/frames/06-cobertura.html
- type: benefit_highlight
- persuasion: Rule of three
- beat: trust
- blueprint: fixed-anchor-cycle (Adapt)
- asset_candidates:

Adapt: keep the "one pinned claim, the list beneath it cycles" signature; instead of cycling through a single slot, the three stats reveal in sequence left-to-right (matches three distinct spoken numbers rather than one swapping token).
Scene 1 (0.0–1.5s): the pinned claim "Cobertura verificada en el terreno" per-word staggers in top-center on power3 settle as the VO opens — nothing beneath it yet. Centered template.
Scene 2 (1.5–5.5s): as the VO says "diez playas", "tres departamentos", "cincuenta y dos de cincuenta y tres puntos", each stat counts up in its slot left-to-right via value-scaled counter (`counting-dynamic-scale`), one per spoken number — never all three at once.
Scene 3 (5.5–6.0s): all three stats hold, settled and still; at most subtle jitter on the "52/53" (the least-complete, most newsworthy number).

narrativeRole: Converts the raw coverage numbers into a trust signal — the survey is nearly complete and independently verifiable.
keyMessage: Coverage is broad and almost done.

## Frame 7 — ASA · Bitácora de Campo

- scene: The real ASA (Autoridad Salvadoreña del Agua) logo assembles/draws in and holds, with "Bitácora de Campo — Componente 2: Estaciones de reciclaje" beneath it.
- voiceover: "Autoridad Salvadoreña del Agua. Bitácora de Campo, componente de estaciones de reciclaje."
- duration: 5.376s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/07-marca.html
- type: branding
- persuasion: Authority by association
- beat: inevitability
- blueprint: logo-assemble-lockup (Reproduce)
- focal: assets/asa-logo.png
- roles: asa-logo.png = cutout (foreground subject, centered, nothing overlapping it)
- asset_candidates: assets/asa-logo.png — real ASA wordmark, gray "ASA" with cyan swash "S"

Scene 1 (0.0–2.0s): solid paper ground; the real ASA logo draws/fades in dead-center via a power3 settle (no assembling pieces to fake-build — it's a real raster lockup, so a clean fade+scale-in stands in for "assemble") as the VO opens on "Autoridad Salvadoreña del Agua". Centered template, ~35% of frame.
Scene 2 (2.0–4.0s): as the VO says "Bitácora de Campo", the title per-word staggers in beneath the logo (`dynamic-content-sequencing`), power3 settle.
Scene 3 (4.0–6.0s): as the VO closes "componente de estaciones de reciclaje", the mono subtitle line staggers in last beneath the title; the full lockup holds still — the video's final held read — with only subtle jitter (`sine-wave-loop`, low amplitude) on the logo.

narrativeRole: Closes on the real institutional brand, giving the whole survey its source and authority.
keyMessage: This is an official, accountable coastal-management program.
