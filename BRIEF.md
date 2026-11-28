# PCB Design Brief

What "done" means for a small-series PCB with a 3D-printed enclosure, hand-soldered or machine-assembled, and
how an agent (or a person) gets there with as little back-and-forth as possible.

- **MUST / SHOULD / MAY** as in RFC 2119.
- Every rule has an ID. Reports name deviations by ID and give the reason (`HS-4: 0.3 mm between
  two tracks at U1, the router cannot finish with more`).
- Project answers in the intake file override the defaults here. Record every override there.

## 1 Intake

Ask every open question **once, in one batch, at the start**. After that, work autonomously.
Anything unknown that blocks nothing becomes a named, flagged assumption, not a question.

| ID | Question | Why | Default if unanswered |
|---|---|---|---|
| IN-1 | Purpose, requirements, examples or reference designs | everything | ask |
| IN-2 | Hand soldering or machine assembly? | layout profile (§5 or §5b), part sizes, joker fields | hand |
| IN-3 | Series size (and how many are prototypes) | price breaks, spare fields, panel | ask |
| IN-4 | Budget for the series, and what it covers (parts, PCB, enclosure, shipping, VAT) | part choice | ask |
| IN-5 | Preferred suppliers for parts, PCB, assembly | sourcing | ask |
| IN-6 | Delivery country and currency | shops, VAT, shipping | ask |
| IN-7 | Fixed mechanics: board outline, connector positions, enclosure, mounting | layout | none fixed |
| IN-8 | Environment: temperature, indoor/outdoor, mains, radio, mechanical load | ratings | indoor, 0–40 °C |
| IN-9 | May tools be installed? May a browser be automated on the user's behalf for supplier data? Which API keys are available? | prerequisites, sourcing | ask |
| IN-10 | What to optimise, in order: cost per series, board size, weight, assembly effort, heat, robustness | design-to-cost loop (§6a) | cost, then robustness |

## 2 Principles, in priority order

1. **Function and safety first.** Radio, heat and ratings come before compactness or looks.
2. **Robust, not at the limit.** Generous derating, noise margins, tolerant of operator errors,
   low emissions.
3. **Cheap and small.** Keep the board as small as function, hand soldering and the enclosure allow:
   area is cost and weight. Question every size and every expensive part.
4. **Perfect labelling.** Whoever holds the board knows every part, connector pin and test point
   without a drawing (§5a). Labelling outranks spare solder fields.
5. **Nothing is lost.** No data, no work state, no board area. Area left after labelling becomes spare
   solder fields (§7). Every state is in git.
6. **Everything is traceable.** Source files, calculations, origin of every number, and a review
   PDF (§12) that explains each decision.
7. **Verified data only.** Dimensions, footprints, ratings and prices come from datasheets,
   manufacturer files, measurements or the shop page. Never guess. If a value is missing or it is
   unclear which dimension is meant, ask; until answered, keep it as a named parameter and flag
   it in the review PDF.
8. **Easy for the hands** that solder, test and rework it.

## 3 Prerequisites and tools

Check and report versions (`python -m pcbtools doctor` lists all of them). Install only with permission (IN-9).

- git
- KiCad ≥ 8 with `kicad-cli` and its bundled Python (`pcbnew`)
- a PDF viewer, and a way to rasterise PDF pages for your own visual check
- 3D: KiCad raytracer for board renders, Blender for realistic scenes, OpenSCAD or another CAD
  for the enclosure
- Python: `pymupdf`, `reportlab`, `pillow`, `numpy`, `trimesh`, `manifold3d`
- Playwright, if browser automation is allowed

Tools before tokens (details: [docs/automation.md](docs/automation.md)):

- **TL-1** Decide what needs judgement, automate the rest. The agent writes data (`design.json`,
  `bom-options.json`, `review.json`); `pcbtools` turns it into schematic, board, checks, costs, renders and the PDF.
- **TL-2** Never hand-edit generated KiCad files. A fix goes into the data or into a tool, then the step runs again.
- **TL-3** A step done by hand twice becomes a tool (or a tool option) the third time.
- **TL-4** Numbers in prose come from tool output files, never retyped.
- **TL-5** No silent tool failure. Never discard a tool's error output; a refusal or crash fails the step. Each tool
  checks its target state before changing anything (running it twice changes nothing) and verifies it after saving.
- **TL-6** CAD scripting traps, each covered by a check: load a board only together with its project and rule files
  (saved without them, net classes fall back to defaults); compare net classes parsed, never by string equality (an
  API may return a list such as "Power,Default"); objects created by script get the same properties as drawn ones
  (net, teardrops enabled, lock state), or the next fill skips them silently; after every scripted save, compare the
  footprints with the library (graphics can drift or rotate). After a CAD version upgrade, rerun every tool's
  negative tests before trusting its output.
- **TL-7** Reference states that guards compare against (scaffold, protected copper) are updated by a step of the
  chain whenever footprints change on purpose; a stale reference reports false changes and hides real ones.

## 4 Workflow and gates

| Phase | Output | Gate before the next phase |
|---|---|---|
| 1 Intake | intake file | every IN answered or defaulted |
| 2 Circuit | schematic, calculation table | ERC 0 (errors **and** warnings); every part sized by calculation (§6) |
| 3 Sourcing | BOM with suppliers | everything orderable, budget holds, otherwise back to 2 |
| 4 Layout | PCB, fab files | DRC 0 incl. warnings, schematic parity 0, unconnected 0, fab data read-back PASS (FD-1) |
| 5 Enclosure | print files | assembly check (§9) and printability check (FDM-8) pass |
| 6 Review PDF | PDF | complete (§12), every page looked at |
| 7 Handover | commit, push, summary | definition of done (§14) |

A later finding that hurts an earlier phase sends the work back there.

- **PR-1** One source of truth: a generator script, or the KiCad project if drawn by hand. Change
  the source and regenerate. Never patch generated files only; the next run erases it.
- **PR-2** Hand-edited copies of design files are never committed and never read by tools (fixed
  file names, no globs).
- **PR-3** Commit early and often, at least to a local repository; push whenever a remote exists.
- **PR-4** After every change: rerun all gates and regenerate every derived image (renders,
  layout, schematic, PDF). A stale image is a bug.
- **PR-5** Look at every render and PDF page yourself before showing it.
- **PR-6** Save the scripts that produce renders, checks and the PDF next to the design, so the
  whole package rebuilds with one command.
- **PR-7** One source for BOM, placement list, test-point map, keep-out and neck areas, and the firmware pin
  table; everything else is derived from it, and a check compares the derived lists with the netlist and the
  board. A copy maintained by hand, or an old list in another folder, is a bug.
- **PR-8** The review PDF is built by one small program from every accepted state, not assembled by hand at the
  end. It checks itself (every section present, every image newer than its source, no clipped or overlapping
  text); PR-5 still applies before a human sees it.
- **PR-9** Every accepted intermediate state is committed under a name with the board file's hash and kept, so
  work can restart from the last good state. A new attempt never overwrites it.

Requirements:

- **RQ-1** Freeze the must-haves before placement. A new wish goes to a list with: who wants it, the use case,
  the cost it is worth, inside the device or beside it, which batch. It never enters a running layout.
- **RQ-2** Change in small steps that each end in a checked, orderable state. Never double the part count,
  change the platform and change the layer count in one step.
- **RQ-3** First a valid board that passes every gate with all must-haves; only then optimisation passes (cost,
  cooling, margins), each as its own run with before/after numbers. No check is relaxed to reach the first
  valid board (VF-4).

## 4a Verification of the verification

A gate that cannot fail proves nothing.

- **VF-1** Every gate has a negative test: a deliberately broken copy must fail it. A gate without one is reported
  as "not reliable".
- **VF-2** Three results: PASS, FAIL, not checked. "Not checked" never counts as PASS. One command runs all gates
  and prints the three counts.
- **VF-3** Count every severity of a check. "0 errors" next to a hundred warnings is not "0".
- **VF-4** Never relax a limit to turn a gate green. Report the finding with its source; the owner of the rule
  decides.
- **VF-5** Check against the physical board: copper thickness per layer, zones refilled, the whole device. Rules
  that no longer apply are listed and reviewed, never silently switched off.
- **VF-6** A status names the board state, the scope of the number (which nets, which checks) and what measured it.
  "Signals: 0 open" must not read as "board finished".
- **VF-7** A check is independent of what it checks: other code, and data from another source. Reading back that
  the output equals the table that produced it checks nothing (FD-1).
- **VF-8** Before ordering, a fresh reviewer without the history of the work checks the result.

## 5 Layout for hand soldering

Applies when IN-2 is "hand".

- **HS-1** Pads larger than nominal, but a middle ground: chip pads extended outwards by about 0.5 mm so
  the tip touches copper, not the part. Much more and short parts (an 0805 ceramic is 2 mm long) float
  and skew on the solder; the KiCad `_HandSolder` 0805 pads are already at the upper end. Thermally heavy
  parts (MOSFET tab, connectors) get an extra exposed copper area to preheat.
- **HS-2** Prefer 0805/1206, SOT-23, SMA, DPAK. Smaller packages, QFN or BGA only when
  unavoidable, and justified. SOT-23 is the limit for hand soldering: give it pads extended outwards
  (≥ 0.5 mm), and check whether a larger package with the same function exists (SOT-89, SOT-223, or
  TO-92 through-hole on prototypes); the review PDF names the alternative and why it was not taken.
- **HS-2a** Room between parts, not only pad size: ≥ 1.5 mm copper gap between pads of neighbouring
  parts, so the tip fits between them. A column of 0805 parts at 2.54 mm pitch leaves 1.1 mm and
  makes correct pads feel too small.
- **HS-3** Spread parts out; room for the iron beats short tracks, even if a part no longer sits
  right at its pin.
- **HS-4** Clearance target ≥ 0.5 mm. Go down to the fab minimum only where unavoidable, and
  justify each case in the review PDF.
- **HS-5** Vias untented (no solder mask) on both sides, including those a router creates:
  probing and rework. Not under part bodies or metal cans, not in pads.
- **HS-6** Signals ≥ 0.4 mm where space allows, preferably on the bottom where they can be cut.
  Power tracks sized for ≤ 10 K temperature rise (IPC-2152).
- **HS-7** Silkscreen: a reference for every part where it fits, otherwise in the assembly
  drawing; values listed on the board if space allows. Silk never on pads or open vias (a DRC
  warning is a failure).
- **HS-8** Polarity and pin-1 marks stay visible after assembly.

## 5a Labelling

- **LB-1** Every part has its reference on the silkscreen, next to the part and readable after
  assembly. Only where it truly does not fit it goes into the assembly drawing, and the review PDF
  lists those parts. Unambiguous: each reference sits closer to its own part than to any other part,
  never centred between two parts of the same kind (two facing SOT-23 with stacked "Q2"/"Q3" are a
  guessing game). A script checks it: the nearest part body to each reference text is its own part.
- **LB-2** Values on the board: next to the part if space allows, otherwise a value list on the other
  side (reference → value).
- **LB-3** Every connector pin and wire pad named by function (VBUS, D+, GND …), not only numbered.
- **LB-4** Test points for every supply, every bus and every signal worth probing: exposed pad or open
  via, named by net, with the expected value where one exists ("5V", "3V3 ±5 %").
- **LB-5** Polarity, pin 1, LED colour or function, button function, switch positions: all marked.
- **LB-6** Board name, revision and date on the board; a short commissioning check (what to measure
  first) where space allows.
- **LB-7** Minimum text height 1.0 mm, stroke 0.15 mm (fab minimum permitting), never over pads,
  open vias or board edges; text reads from one or two directions only.
- **LB-8** Reference numbers follow the board, not the schematic: once placement is stable, annotate
  geographically (per side, top to bottom, left to right), so R1 is where one starts looking.
- **LB-9** Rulers and scales on the silkscreen start with 0 at a board edge.
- **LB-10** Side and rotation at a glance: on the assembly side a filled silkscreen triangle in the top-left
  corner with the side name ("TOP"), on the other side a hollow one with its name. The assembly sheet draws the
  same mark at the same corner, so board and paper are matched by turning until the triangles meet. Never rely
  on a connector or module outline for orientation.

## 5b Layout for machine assembly

Applies when IN-2 is "machine". §5 and §12a then do not apply; §5a does.

- **MA-1** The review PDF states the assembly profile and the fab and assembler it was checked against.
- **MA-2** Every layout rule (track, clearance, via, annular ring, hole-to-hole, edge, package) has one row: value,
  source, calculation, distance to the fab limit. A value without a source is an assumption and listed as such.
- **MA-3** Three tiers per rule: fab limit (never), project minimum (one step above), target. Local exceptions are
  named areas with a reason, never a lower global value. With several candidate fabs, each value is the stricter
  one.
- **MA-4** Starting points, each checked against the chosen fab: slow digital tracks 0.15 mm with 0.15 mm
  clearance, vias 0.45 mm pad with 0.20 mm drill, 0402 passives where power and voltage allow, capacitors chosen by
  effective capacitance at their DC bias.
- **MA-5** Size a conductor by what limits it: temperature rise, voltage drop, and matching between parallel loads
  (equal brightness, equal current) can each demand more copper than the current alone. Use the copper thickness
  of the actual layer.
- **MA-6** Solder symmetry: both pads of a small two-pad part see the same copper (no heat sink on one side, which
  tombstones the part); no open via in a pad unless it is filled and capped.

## 5c Placement and routing by program

Applies whenever a placer or router runs as a program, which machine-assembled multilayer boards always need.

- **OP-1** Everything that can be checked by an algorithm is checked inside the placer and router, as early as
  possible. Forbidden is a hard filter the search never enters (fab limits, isolation distances, keep-outs,
  hole-to-hole, impedance widths); allowed but unwanted is a cost; wanted is a reward with saturation. Only truly
  global quantities (heat of the whole board) go into a check afterwards, which then iterates by itself.
- **OP-2** A bad result improves the program, never the output by hand (TL-2). Record each recurring failure
  pattern: where, which rule, which net class, what was tried, what the program should do instead.
- **OP-3** Objectives are lexicographic: must-haves, then safety and radio, then robustness, then cost. Within a
  level the worst relative margin comes first (leximin); tiny advantages only break ties. No reward relaxes a hard
  rule.
- **OP-4** Every optimisation run states its runtime, its stop criterion and its distance to a lower bound, so
  "done" is a number. Guard against local minima: several seeds, restarts or tempering, large-neighbourhood moves;
  report the spread across seeds.
- **OP-5** Long searches run in a compiled language; scripting stays a thin layer to the CAD. Long runs write
  checkpoints, are first looked at after minutes, not hours, watch disk and memory and stop themselves.

Placement:

- **PL-1** The placer carries the downstream needs as filters, not only spacing: escape corridors in front of
  fine-pitch pins, a via place reserved for every decoupling and ground pad, the maximum distance of each
  decoupling or coupling capacitor to its pin, clearance zones around through-hole parts for selective soldering,
  enclosure heights, connector envelopes and their tilt (EN-8). Placement by spacing alone yields unroutable boards.
- **PL-2** Parts that constrain each other (a connector, the IC it serves and that IC's support parts) are placed
  together in one search, not one after the other.
- **PL-3** Moving or swapping a footprint: junctions where several layers met on its old pads become vias, the nets
  whose vias lie in its new courtyard are ripped up together with their neighbours in that area and routed again,
  and every declared second path through the area is routed again (RT-12).

Routing:

- **RT-1** Compare at least two routing methods on the same frozen input before improving one: same rules, same
  referee.
- **RT-2** The only referee is the independent design-rule check with refilled zones. A router's own count, in
  either direction, is not evidence.
- **RT-3** Prefer negotiated routing (overlap allowed, congestion more expensive each round) to sequential routing
  with finished nets as walls. "Each net alone works, all together do not" is the sign of a sequential router.
- **RT-4** Before a run: a scaffold of fixed critical copper (power, isolation, pairs, antenna feed, pin breakout), a
  coverage check (every net in exactly one group) and a short preflight.
- **RT-5** After each step an automatic comparison against its input: protected copper unchanged, closed nets still
  closed, no loose ends on closed nets, no gate worse for any net. Otherwise the step is discarded.
- **RT-6** Freeze the inputs of a run: no change of generator or rules while it runs; each run on its own copy with
  its own output folder, never two runs on the same state.
- **RT-7** Two runs without progress: stop, locate the cause (where, which class, which layer), change one thing.
  Never repeat unchanged.
- **RT-8** Separate placement from routing: route blocked nets alone; only a net that fails alone points to the
  placement or a rule.
- **RT-9** Any extra safety margin inside the tool adds to the rule. Measure the resulting pitch.
- **RT-10** Vias that must exist are reserved before signals are routed: a second via on power pins, return vias at
  every layer change of a fast signal, ground vias at decoupling pads, edge and radio fence vias, stitching vias for
  every pour. Afterwards there is no room.
- **RT-11** Clean geometry from the router, not from cleanup: track ends exactly on via and pad centres, vias on the
  routing grid, no segment shorter than the fab minimum, branches at right angles, no second via of a net within
  1 mm of one that already reaches the layer. Snapping afterwards cannot guarantee clearance.
- **RT-12** Intended second paths (reinforcements, parallel feeds) are declared connections in the router input, not
  just copper. Removing dangling copper reports what it removes, trims back to the next via instead of deleting,
  and never cascades along a chain between two vias of the same net.
- **RT-13** Track width is a variable of the search, the widest allowed per segment, with neck-downs only at the
  pad. Width rules and voltage-drop or matching goals are optimised together, not patched afterwards with narrow
  extra paths.
- **RT-14** After every zone fill, check fragments: one below a minimum area without a pad of its own becomes a
  no-pour area, a larger one with fewer than two vias gets stitched. Shape the fill rather than leave islands.

## 6 Circuit

- **CI-1** Calculate voltage, current, power and temperature for every part. Record rating and
  margin in a table.
- **CI-2** Derating defaults:

  | Part | Limit at worst case |
  |---|---|
  | resistor | ≤ 50 % of rated power |
  | ceramic capacitor | ≤ 50 % of rated voltage (DC bias) |
  | electrolytic capacitor | ≤ 80 % of rated voltage, 105 °C type |
  | semiconductor | ≤ 50–70 % of absolute-maximum voltage, current, power; Tj ≤ 100 °C |
  | connector, wire | ≤ 70 % of rated current |
  | IC supply and inputs | inside the recommended operating conditions over the whole tolerance range; stress limits (current, power, temperature) as for semiconductors |

- **CI-3** Robust values: no needlessly high-impedance nodes, ADC sources ≤ about 10 kΩ or
  buffered by a capacitor, pull-ups 1–10 kΩ, no µA currents that pick up noise. Define the safe
  state without firmware.
- **CI-4** Operator errors: reverse polarity, hot plugging, ESD on exposed contacts, shorted
  outputs. Protect against them or state why not.
- **CI-5** Low emissions: soft switching of loads, short high-current loops, decoupling at the
  pin.
- **CI-6** Every value change is checked against the datasheet again and updates the table.
- **CI-7** Expensive or hard-to-get parts: reconsider the circuit (§10).
- **CI-8** Power budget as a table of scenarios (idle, typical, peak use, all maxima at once, one fault, cold start
  without firmware) against the source at the worst cable and temperature. List what only firmware prevents; each
  of those is a limit in the firmware prompt (FW-1).
- **CI-9** Current density and voltage drop of each supply path are checked on the filled copper of the routed board,
  including the holes that other nets' vias punch into the plane and gaps that split it. Reserve the vias of the
  main supply paths from the start (RT-10).
- **CI-10** Isolation distances are checked across layers and through the dielectric, not only within one layer, and
  again after routing and after every pour or teardrop change.

## 6a Design to cost, during the design

Prices and specifications are inputs to the design, not a list made at the end.

- **DC-1** From the first schematic on, query the parts through APIs ([docs/sourcing-apis.md](docs/sourcing-apis.md)):
  verify each candidate's specification against the requirement (CI-2) and get stock and price breaks for the
  series quantity.
- **DC-2** Search the alternatives systematically and keep the better ones:
  - consolidate values and packages where the circuit tolerates it (fewer distinct parts: fewer reels, line
    fees, feeder setups, mistakes). One value, one package: never the same value in 0805 and 1206 on
    one board; if one position needs the larger package, all positions of that value take it. Prefer
    reusing a value already on the board (a pull-up of 100 k instead of 33 k) where the calculation
    (CI-1) allows;
  - replace one part by two smaller ones or two by one larger where that is cheaper, smaller or easier to place;
  - prefer parts several suppliers stock; avoid single-source parts unless unavoidable.
- **DC-3** Cost model per series: parts at the series quantity with packaging units and price breaks, per-line
  minimums, board area, assembly (per placement, per distinct part, setup), shipping and import costs.
- **DC-4** Optimise in the order of IN-10; rerun the loop after every change of schematic or layout and record each
  iteration (what changed, cost, area, part count, distinct parts).
- **DC-5** The review PDF shows the final, optimised solution with its numbers and the step from the first version.

## 7 Spare solder fields ("joker fields") on prototypes

- **JF-1** Free copper on both sides is filled with unconnected, exposed solder fields, like
  perfboard, for parts or wires forgotten in the design. Labelling (§5a) is placed first; fields
  take only what is left.
- **JF-2** Grid 2.54 mm, 0.5 mm gap between fields (an 0805 or a solder blob bridges it). At the
  edges the fields take the shape of the free area. Minimum 1.2 mm wide and 2 mm².
- **JF-3** Clearance ≥ 1 mm to all functional copper and every hole, so nothing gets touched
  by accident while soldering. Silkscreen, part outlines and enclosure clamp areas stay free.
  Radio keep-out plus 3 mm.
- **JF-4** Plated through only where both sides have room (drill 0.8 mm, ring ≥ 0.45 mm), at
  least 5.08 mm apart.
- **JF-5** Computed by a script after routing, never placed by hand. A board-only footprint,
  excluded from BOM and position files.
- **JF-6** Left out for production runs unless asked for (IN-3).

## 8 Radio, mechanics, environment

- **EN-1** Radio: take the antenna keep-out from the module maker's layout data (footprint,
  reference design), not from wikis. No copper, ground pour, screws or inserts inside it. Check the
  distance to enclosure walls. When in doubt, function beats space.
- **EN-2** Fixed constraints (IN-7) change only after the user agrees.
- **EN-3** Heat: dissipation per part and in total, temperature rise inside the enclosure,
  resulting maximum ambient temperature. Thin margins: iterate (vents, lower losses, other
  parts).
- **EN-4** Enclosure: prints without supports, no wall thinner than two perimeters in any
  layer, screws into heat-set inserts. Boards are clamped by the enclosure. Plugging forces go
  into the enclosure, never into solder joints.
- **EN-5** Wires inside the enclosure: a planned route that the lid or a screw boss cannot pinch, a few
  millimetres of slack per wire, and strain relief (glue dot, clamp rib or tie point) close to every solder
  joint, so closing the case never pulls on a pad. A single torn data wire leaves a device with power and no
  data, which looks like a firmware fault.
- **EN-6** Connectors held against push-back in both directions, not only against pulling. Plugs whose power
  contacts mate before the data contacts (USB-A, most card edges) power the device when half seated or when the
  socket yields backwards in the case; the enclosure must make "fully seated" the only stable position.
- **EN-7** Antenna, isolation and no-copper areas apply to every copper layer unless the source says otherwise;
  library footprints often restrict them to some layers.
- **EN-8** Check mechanical models against the maker's 3D model and drawing with tolerances, and state the
  worst-case margin, not the nominal one. Include cables, bend radius and the tilt of a part while it is inserted.
- **EN-9** Heat per part against the strictest limit that applies (a project limit below the datasheet limit wins),
  with the real copper around each part, not a flat thermal resistance. Parts with the smallest margin become
  measuring points on the first samples (RV-1).

## 9 Enclosure assembly check

- **AC-1** Assemble everything virtually: enclosure parts, boards, modules, screws, inserts,
  wires.
- **AC-2** Intersection volume between any two bodies is 0. Only a screw thread inside its
  insert or printed hole may overlap.
- **AC-3** Assembly is possible: every part can be moved into place along a straight path
  without collision. Document the order.
- **AC-4** Closure views: every part gets its own contrasting outside colour, and every surface
  that faces inwards (a ray along its normal hits another part) is signal red. Six orthographic
  views. Red may show only at planned openings.
- **AC-5** Outer faces flush, boards held within tolerance, walls ≥ the minimum of EN-4.

## 9a 3D printing (FDM)

Printability is decided by geometry, not by hope. Design every printed part for one print orientation, check it
with numbers, and show the result as a picture.

- **FDM-1** Choose the print orientation before modelling. It is part of the source; the STL is exported in it
  (z up, bed face at the bottom).
- **FDM-2** Overhang ≤ 45° from vertical without support. Downward-facing edges get 45° chamfers, not fillets or
  horizontal ledges; holes in vertical walls get a teardrop or flat top.
- **FDM-3** Bridges ≤ 10 mm and only between two supported ends. Counterbores that end in a head seat print the
  first bridging layer as a slot, the next as a square, then the hole.
- **FDM-4** No floating islands: every region of every layer rests on the layer below.
- **FDM-5** Every feature in every layer ≥ 2 × nozzle width (0.8 mm with a 0.4 mm nozzle); load-bearing walls
  ≥ 1.2 mm. Fits: 0.2 mm clearance per side; heat-set insert holes per the maker's table.
- **FDM-6** Text only where it prints well: raised (≥ 0.6 mm) or engraved on faces that are on top while printing,
  or on vertical walls; never on the bed face. Cap height ≥ 5 mm, bold sans serif, strokes ≥ 0.8 mm.
- **FDM-7** A flat bed face of ≥ 15 % of the footprint. No thin plates with free corners (they warp): close the
  walls into rings or add ribs.
- **FDM-8** Proof: an automatic check of FDM-2 … FDM-7 per part (PASS required) plus four views with every downward
  face coloured by what the printer has to do there (support needed red, bridge orange, too-long bridge violet, bed
  blue) and the layer with the thinnest features. Numbers and coordinates for the agent, the picture for the
  human. Cross-check once in the slicer: no support generated.

## 10 Sourcing

- **SO-0** APIs first ([docs/sourcing-apis.md](docs/sourcing-apis.md)). Public product pages only for single parts,
  slowly; at any captcha or bot wall stop and mark the part "check manually" with its link.
- **SO-1** Check the usual electronics shops for the delivery country (IN-6), preferred ones
  first (IN-5). Per supplier: availability for the series quantity, stock, delivery date, net
  unit price, shipping, minimum order value, free-shipping threshold.
- **SO-2** Deep links to the product page. Order numbers copied from the page, never assembled.
- **SO-3** Parts with few sources (modules): search further (maker's shop, price comparison
  sites, marketplaces) and list alternatives.
- **SO-4** Include the mechanics: screws, inserts, filament, wire, the PCB itself.
- **SO-5** No API? Ask once whether a browser may be automated on the user's behalf (IN-9):
  no logins, no purchases, polite pace. Keep the raw data with its date.
- **SO-6** Use the series quantity with packaging units and price breaks. Show cost per device
  and per series against the budget.
- **SO-7** PCB manufacture: at least three offers (fab, settings, quantity, shipping, import costs, lead time,
  landed total). Assembly: at least two offers even when hand soldering is planned, so the make-or-buy decision
  is visible.
- **SO-8** Orderable means: the demand of the series (quantity per unit × series + loss) is in stock today on the
  page of an authorised distributor, with purchase limits and packaging respected; "in stock" alone is not enough.
  "Ask the supplier" is not a source unless the user confirms an existing channel.
- **SO-9** Check the **whole** BOM before layout and again before ordering, including kit and mechanical parts. A
  list of known bottlenecks misses the others.
- **SO-10** When the assembler places only from its own stock, availability is its stock per order code against the
  demand; otherwise a planned consignment route with at least two sources.
- **SO-11** The supplier's part model equals the manufacturer part number exactly, including variant suffixes
  (force, tolerance, temperature range, bin). A near match is a different part.
- **SO-12** An order code may not fix what the design relies on (forward-voltage bin, tolerance). Design for the whole
  range or add a check at goods-in.
- **SO-13** A substitute is compared line by line with the datasheet: pins, land pattern, limits, behaviour at the
  operating point (light load, dimming, cold start), then certificates.
- **SO-14** Every BOM line links to a stored datasheet; a check confirms each file is the document it claims to be
  (hash, real PDF) and that none is missing, orphaned or duplicated.

## 11 Deliverables

- KiCad schematic and PCB, plus the generator script if one is used
- fab files as the PCB maker wants them (Gerber/drill zip; BOM and positions for assembly)
- enclosure print files (STL or 3MF) and their source (SCAD, STEP, …)
- the review PDF
- calculation table and supplier data with retrieval date
- for hand assembly, always and not on request: the assembly sheet, the bag labels and the commissioning test
  table (§12a)
- for machine assembly: the manufacturing package of §11a with its read-back report

## 11a Manufacturing data

- **FD-1** Fab files are built by one command from the board. An independent read-back (VF-7) checks them: every
  placed part's side, rotation and centre against the assembler's own footprint of the ordered part (the pads must
  coincide), never against a correction table of one's own; drill and outline against the board; BOM against the
  netlist; parts not fitted left out of BOM and positions consistently. Each check has a negative test.
- **FD-2** Parts without an assembler footprint, and polarised parts without an unambiguous body mark, are listed
  for the assembler's placement preview; that preview is checked before release.
- **FD-3** Stack-up, dielectric constant, copper weights and via filling in the order form match the values used in
  the impedance, current and isolation calculations. The order notes state them.
- **FD-4** Panel, rails and fiducials as the assembler requires them for the chosen service.
- **FD-5** Samples before series: a small batch first, the measurements of RV-1 on it, then the series release.

## 12 Review PDF

One section each, A4. Portrait unless landscape clearly reads better. All images rendered fresh
from the current sources (PR-4), with a transparent background (white if the format has no alpha), never grey.

1. **Overview.** Title, purpose (1–3 sentences), series size, cost per device and per series
   against the budget. A perspective exploded render from above in a realistic, product-photo
   style: all enclosure parts, boards, modules, screws, inserts, wires, power supply, arranged
   the way it is assembled and used. Every item is a link: to its enclosure page, to the
   layer stack, or to its row in the parts list.
2. **Schematic** from KiCad: no text over lines or symbols, grouped by function, aligned and
   evenly spaced. Followed by the calculation table (CI-1).
3. **Board.** Perspective render from above, assembled, as close to the real thing as possible.
4. **Layer stack.** Perspective exploded view, layers pulled apart, realistic look. From top:
   top parts, top silkscreen, top mask, top copper, core (holes clearly visible),
   bottom copper, bottom mask, bottom silkscreen, bottom parts. More layers for multilayer
   boards; empty layers are left out. The board's dimensions (length × width × thickness, area, weight)
   stand prominently on this page. Every layer keeps its true thickness relative to length and width;
   only the gaps between the layers are invented. Every layer is shown as it is stacked in the product, so
   the bottom side appears as seen from above (mirrored text). Each layer has a black dot with a
   horizontal leader line to its label: name, material, properties, thickness. Layer and label
   link to the layer detail.
5. **Layer details.** One third of a page per layer: a more detailed label, then the layer in
   the same orientation as in the stack. Bottom silkscreen additionally as a smaller, readable
   view. Colours show presence only: mask green, copper copper-coloured, core ochre, silkscreen
   dark grey, everything else white; a light grey board outline for orientation. Nothing from
   other layers.
6. **Parts list.** One table per supplier, the most attractive first. Heading: supplier, parts
   available (x of n), latest delivery date, shipping cost for this order (minimum order value,
   free-shipping threshold). Columns: Ref, part (deep link), key data and function, order
   number, series demand / supplier stock, delivery date for that quantity, net unit price.
   Below each table a red list of parts not available there. Special parts as separate entries
   with their extra sources. Include the mechanics (SO-4), the PCB and assembly offers (SO-7) and the
   design-to-cost result (DC-5).
7. **Enclosure, technical.** One sheet with all printed parts: three orthographic views plus
   one isometric view each, main dimensions, first-angle projection (ISO). The printability sheets
   of FDM-8. Screws and inserts in
   detail with load calculation and material. Material recommendation and cost. Heat
   calculation with maximum ambient temperature (EN-3). Radio check (EN-1).
8. **Assembly check.** The six views of AC-4, the intersection table (AC-2), the assembly order
   (AC-3).
9. **Firmware and flashing** (one page). A prompt that lets a coding agent write the firmware in
   Rust without asking back (FW-1), and next to it how to flash it (FW-2).
10. **Instructions.**
   - what was found impossible, and why
   - open items: none. Do them now and rebuild the PDF. Only items that need the physical world
     (a measurement on a real part, a test print) may stay, each with what is needed to close it.
   - where to order the parts: suppliers, totals
   - where to order the PCB: maker, layers, thickness, material, surface finish, mask and silk
     colour, minimum track and drill, quantity, files to upload

- **RV-1** The review PDF separates "shown by calculation" from "to be measured on the sample", each with the
  measurement, the instrument and the limit.

### Firmware page

- **FW-1** The prompt is complete and self-contained: purpose; MCU or module with exact part number
  and clock; a pin table (pin, net, direction, active level, pull-up/-down, safe state at reset);
  every interface with protocol, speed and framing; power and sleep; behaviour on power-up, on errors
  and without a host; timing and debouncing; limits the code must never exceed (currents, duty
  cycles, pins that must never be driven, every protection only firmware provides, CI-8); suggested crates and target triple; acceptance tests the
  agent runs or describes. Unknowns are named as such, never filled in.
- **FW-2** Flashing: the hardware needed (cable, adapter, programmer), the software with versions or
  install commands, how to enter the bootloader, the exact commands, how to verify, how to recover
  a bricked board.
- **FW-3** Presence diagnostics on every board-to-device data link: per line, whether it idles at its expected
  level and whether bytes or edges were seen since start ("RX idle-high, 0 bytes"). They find a torn or
  unseated wire without opening the case (EN-5, EN-6) and belong in the prompt as a requirement.

## 12a Hand assembly documents

Applies when IN-2 is "hand". Printed and used at the bench, so they are built for paper, not for the screen.
Layout details and the reasoning behind each rule: [docs/assembly-documents.md](docs/assembly-documents.md).

### Assembly sheet

- **AS-1** One A4 landscape page per board side, pure black and white, hairlines that survive a laser printer.
  The board at the largest scale that fits, the scale stated.
- **AS-2** The board's own reference designators (R5, Q1, C3 …) are the only reference, on the sheet, on the
  labels and in the test table. Never introduce a second numbering. Mark parts with hairline circles or
  outlines, black text inside; no leader lines across the board.
- **AS-3** Polarity and pin roles drawn at the part: electrolytic + side together with the outline of its plastic
  base as it looks from above (the two chamfered corners on the + side, the square end on −), diode cathode band, the transistor or
  FET pin that goes to GND (E or S), the DPAK tab and what it is (D). Parts whose reference is not on the
  silkscreen (LB-1 exceptions) are listed.
- **AS-4** Off-board wires: at each pad the signal name and the wire colour, and a thick line from the pad into
  the margin. Per connector a legend with a fixed colour convention (e.g. USB: GND black, VBUS red, D+ green,
  D− blue), wire length and order of work (solder the module or breakout end first, then the board). Legend
  lines short: the legend never overflows the page or wraps into the drawing.
- **AS-5** A soldering order (flat parts first, tall and heat-heavy parts and wires last), a box of rules for
  parts that are easy to confuse (same package, unmarked ceramics, two values in two sizes), and the test table
  (CT-1).
- **AS-6** Per part the first pin to tack, marked on the sheet (e.g. a small "1st" or a filled dot at that pad).
  The rule behind it: tin one pad, place the part with tweezers, reflow that pad to tack it, check alignment
  and polarity, solder the other pins, then reflow the first one again. The tacked pad is the one that heats
  quickly, never the one on a ground plane:
  - two-pad parts: the pad not on the plane;
  - SOT-23: the lone pin on its own side (it fixes the part, the two opposite pins then show any skew);
  - electrolytic: polarity checked first, then tack the + pad; the GND pad on the plane last, with more heat
    and dwell time, when the part can no longer move;
  - DPAK: a leg first, the tab last with the hottest tip (HA-1).

### Bag labels

- **BG-1** One label per bag or reel of loose parts, none for modules or the MCU board. A4 portrait, 3 × 5
  labels of 65 × 56 mm, printed double-sided so both faces of a folded or taped label show the same text: the
  back page mirrors the columns for long-edge duplex.
- **BG-2** Each label: board name and revision; the reference designators as the largest text on the label
  (they are what the hand searches for, more often than the value); the main value large and minor
  specs small; package and quantity; a drawing of the real package as it lies on the board with the pin roles
  (bold E or S "→ GND", cathode band, + side, tab = D); a one-line hint where it goes.
- **BG-3** A mini-map of the board on every label: all pads grey, the target pads black and boxed with their
  reference written right at the part on the map, large enough to read without searching. Labels never overlap other labels or the outline; a per-reference side override exists for crowded
  spots.
- **BG-4** Proof before printing: rasterise both pages and look (PR-5); no clipped or wrapped text, the
  front and back of each label match.

### Hand assembly

- **HA-1** Iron temperatures with Sn60Pb40, 0.7 mm: about 330 °C for chip parts, 340 °C for larger joints,
  360–370 °C for a DPAK tab and for wires. Lead-free solder about 30 K more. State them on the assembly sheet.
- **HA-2** Solder parts as delivered: an SMD electrolytic keeps its plastic base; never strip a part to make it
  fit a footprint. A footprint that does not fit the delivered part is a design bug.
- **HA-3** Wires last: cut to the stated length, tinned, module end first, then the board; strain relief
  per EN-5 before closing.

### Commissioning tests

- **CT-1** A test table for the multimeter: per step the instrument setting (mode, which sockets, which button),
  the probe points by net or test point name (LB-4), the expected reading with tolerance, and what a wrong
  reading points to. First without power (continuity, diode test, resistance), then with a current-limited
  supply.
- **CT-2** Expected readings are computed over **all** parallel paths, not only the intended one: body diodes of
  MOSFETs, ESD and clamp diodes of MCU inputs, discharge and pull resistors. A diode test expected as "OL" can
  read about 2.4 V through such a chain. Derive the value from the schematic, and confirm a surprising reading
  with a second measurement before reworking.
- **CT-3** After closing the enclosure, repeat the continuity checks of every off-board wire and the
  data-link check (FW-3). Closing the case is an assembly step that can break a wire (EN-5).

## 13 Communication

- **CO-1** Short answers. Mark uncertainty as uncertain. Name open points explicitly
  ("RSSI not measured yet").
- **CO-2** Report deviations from this brief by rule ID with the reason.
- **CO-3** Prose in the user's language; code, logs and file names in English. Units and decimal
  separator per locale.

## 13a Working with agents

- **AG-1** Give an agent a written hand-over and a narrow brief; replace it with a fresh one when its context grows
  large.
- **AG-2** Ask for results split into measured, calculated, assumed and not checked, and for deviations from the
  rules separately.
- **AG-3** Never forward an agent's claim without checking the one number that matters.
- **AG-4** Agents delete nothing without permission, and never run two jobs on the same working state (RT-6).

## 14 Definition of done

- [ ] intake complete, overrides recorded
- [ ] ERC, DRC, parity, unconnected: 0, warnings included
- [ ] every gate reported as PASS, FAIL or not checked, each with a negative test (§4a); no limit relaxed
- [ ] calculation table complete, every part within CI-2
- [ ] all parts orderable, cost within budget
- [ ] enclosure assembly check passes (AC-1 … AC-5), printability PASS for every printed part (FDM-8)
- [ ] every derived image and the PDF regenerated from the current sources and looked at
- [ ] review PDF complete per §12, no open items except physical ones
- [ ] for hand assembly: assembly sheet, bag labels and test table per §12a, printed proofs looked at
- [ ] for machine assembly: fab data read-back PASS, placement preview checked, samples before series (§11a)
- [ ] deliverables (§11) present, everything committed and pushed
- [ ] deviations from this brief listed by rule ID
