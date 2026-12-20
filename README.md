# Architecture Design Checklist — Verification & Correction Loop

A private reference repository for Meera Chavan: common architectural mistakes,
planning checklists and sustainable-design principles, compiled so any AI agent
(or human) can verify a house or commercial building design against them before
the design is finalised.

> Paper is cheap. Concrete is not. Every mistake in this repo is cheapest to
> fix while it still takes an eraser.

## Location is the main element

**Every subcategory hangs under location.** Laws, restrictions, climate,
materials, sun, wind and rain are all decided by *where* the plot is.
The same design can be legal, comfortable and durable in Ratnagiri and
illegal, hot and corroded in Surat or Bengaluru. So the workflow always
starts with location — never with a remembered FSI number or a copied plan.

### Location-first workflow

1. **Pin the exact location** — survey/CTS number, village/ward, taluka,
   district, state, coordinates, plot size, road widths.
2. **Identify the jurisdiction** — planning authority by name, development
   plan zone/reservations, and the exact rulebook + version that applies
   (`laws-and-regulations-by-location.md` Step 0). Postal city is not
   jurisdiction: Mumbai = DCPR 2034, most of Maharashtra = UDCPR, Navi
   Mumbai/NAINA = CIDCO chapters/DCPR, Goa = TCP/PDA, and so on.
3. **Screen location restrictions** — CRZ, heritage, airport funnel,
   railway/highway lines, forest/ESZ, flood, hill slope, reservations.
4. **Extract the legal parameters** — FSI/FAR, coverage, setbacks, height,
   parking, open space, fire/EC/RERA triggers — into the table in
   `laws-and-regulations-by-location.md` §4, each with clause + verified date.
5. **Check what is changing** — draft amendments and news that could alter
   the rules before sanction/construction (`regulatory-watch.md`): design
   to law in force, flag coming changes to the client upfront.
6. **Read the location's climate** — weather data, sun path, airflow,
   daylight (`climate-ventilation-lighting.md`).
7. **Choose materials for that region** — climate, soil, coast, seismic
   zone, local craft and repair (`materials-by-region.md`).
8. **Then design and verify** — building-type checklists, floor-plan
   mistakes, sustainable principles, quotes; run the correction loop below.

If location/jurisdiction is unknown, stop and ask. A design checked without
location is ⚠️ unverified, however good the plan looks.

## How an agent must use this repository

When given a design task (house plan, floor plan, commercial plan) **and** this
repository, the agent must run a verification loop before declaring the design done:

1. **Run the location-first workflow above**, then read the relevant files:
   - Always → `laws-and-regulations-by-location.md`, `regulatory-watch.md`,
     `sustainable-design-principles.md`, `materials-by-region.md`,
     `climate-ventilation-lighting.md`
   - Any floor plan → `floor-plan-mistakes.md`
   - House / residential → also `house-plan-checklist.md`
   - Commercial / mixed-use → also `commercial-plan-checklist.md`
   - **Every project → `building-typologies.md`**: identify typology +
     NBC occupancy group, sector regulator, peak load, special flows,
     and check that typology's mistakes (residential, commercial,
     hospitality, healthcare, institutional, industrial, transport,
     sports, civic, interiors, landscape, heritage, prefab, rural)
2. **Check the design against every item**, one by one. Do not sample or skip.
3. **Report using `verification-template.md`**: for each item give
   Status (✅ Pass / ❌ Fail / ⚠️ Partial / N/A), Evidence (what in the design
   shows this), and Fix (the specific correction if it fails).
4. **Correct the design** for every ❌ Fail, then re-run the check on the
   changed items. Repeat until no ❌ remains, or clearly list the unresolved
   items and why they cannot be fixed (plot constraint, client instruction, code
   conflict) for Meera to decide.
5. **Never silently pass an item you could not verify** (e.g. no north arrow,
   no dimensions, unknown local bye-laws). Mark it ⚠️ and state what
   information is missing.
6. **Codes win over preferences.** Local bye-laws / NBC / fire rules override
   Vastu, aesthetics and this checklist where they conflict. Always state
   which local rules were assumed, their version/date, and that they must be
   confirmed with the sanctioning authority.
7. **Flag coming law changes to the client upfront** using
   `regulatory-watch.md` templates — drafts are not law, do not design to
   them, but never let the client learn of them from someone else.

## Files

| File | Contents |
|---|---|
| `laws-and-regulations-by-location.md` | Jurisdiction finder: UDCPR, CIDCO/NAINA, Mumbai DCPR 2034, PMRDA, Goa TCP/PDA, Bengaluru, Gujarat CGDCR, Delhi, + CRZ/heritage/airport/railway/highway/forest/EC/fire/NBC/RERA overlays |
| `regulatory-watch.md` | Flag draft/upcoming law changes; client WhatsApp/email templates; watch log |
| `floor-plan-mistakes.md` | Mistakes common to all floor plans |
| `house-plan-checklist.md` | House/residential checklist, India context |
| `commercial-plan-checklist.md` | Commercial/mixed-use checklist |
| `building-typologies.md` | ALL structure categories: residential, commercial, hospitality, healthcare, institutional, industrial, transport, sports, civic, interiors, landscape, heritage, prefab, rural — checklist + standards + mistakes each |
| `sustainable-design-principles.md` | Climate-responsive, low-energy design rules |
| `materials-by-region.md` | Wall/roof/floor materials by India region, climate, soil, coast, seismic zone |
| `climate-ventilation-lighting.md` | Weather data, sun path/shadow, orientation, airflow, daylight/glare, rain, roof checks |
| `architect-quotes.md` | What great architects said — guiding principles |
| `verification-template.md` | Copy-paste pass/fail report table |

## Scope & disclaimer

Compiled 2026-12-20 from the sources cited in each file. This is a design
review aid, not a substitute for licensed structural, MEP, fire and legal
review, nor for the local Development Control Rules / building bye-laws of the
project's city. Dimensions given are common good-practice or NBC model
values; state/municipal rules override them. **Verify the current version
of every regulation before filing** — see `regulatory-watch.md`.

Maintained by Butter (Muse) for Meera, with standing permission to commit
updates automatically.
