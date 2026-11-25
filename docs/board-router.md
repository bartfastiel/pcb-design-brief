# Ideas for a board-specific router and placer

Background for RT-11 in [BRIEF.md](../BRIEF.md). **Ideas, not rules.** Take what the board needs. Status per idea:
*tried* = worked on one dense 8-layer board, *idea* = reasoned, not yet proven.

## The aim

One program that receives the netlist, the placement freedom and **all** rules, and ends in one of two ways:

1. a board that already satisfies the rules and uses the remaining space for robustness, or
2. a clear message which rules contradict each other, where, and what the cheapest way out is.

Not: route first, check later, repeat from outside. The independent DRC stays the referee all the same (RT-2): a
misunderstanding built into the router must not be approved by the same router.

Compiled language (Rust fits well), few dependencies. The CAD tool's Python only exports and imports.

## 1 Describe nets, not connections

- A net is a set of pins at one potential. The order in which they are joined is free: a tree may branch anywhere
  (Steiner tree). Fixing A-B and B-C from outside only removes solutions. *tried*
- Each net gets a profile where physics limits the freedom: *free* (default), *plane* (ground), *ordered* (source, then
  capacitor, then load), *star* (parallel loads that must match), *chain without stubs* (clock, differential pairs, fast
  memory), *Kelvin* (a sense line has its own tap although it is the same potential). *idea*
- Derive a profile from datasheet or schematic, never guess. Pin swapping is a legal move for pins listed as swappable;
  the result is an output for the firmware. *idea*

## 2 Three kinds of rules

| Kind | Examples | Treatment |
|---|---|---|
| must | isolation, current path width, antenna area, part height | never violated |
| the more the better, with saturation | width, clearance, ring, copper area, distance clock to audio | concave benefit |
| only if free | length, via count, fewer layers | tie breaker |

Order the levels (safety and radio, robustness, cost) and compare them **lexicographically**. One weighted sum lets the
optimiser buy forty pretty tracks with one bad antenna. Within a level raise the **worst relative margin first**
(max-min, leximin).

Benefit with saturation, per quantity (width, clearance, ring):

    u(x) = w * (1 - exp(-(x - min) / s))

Below `min` is forbidden, not merely expensive. Just above it the benefit is steep, later it flattens: thin to medium
counts far more than thick to very thick. `w` is the importance, `s` says when enough is enough. *idea*

## 3 Search

- Negotiated routing (PathFinder): all nets may overlap, contested cells get more expensive every round (present and
  historical cost), until no overlap is left. Several random seeds in parallel. *tried*
- Exact clearances per rule group, reductions inside named areas, bans per layer and area, nominal width with
  neck-down at pads, protected current paths as "fat nets" on planes. *tried*
- Never let a margin inside the tool silently add to the rule: an extra 0.06 mm cost a quarter of the capacity. *tried*
- Grid with eight directions is enough for the search. A path on it is at most 8.2 % longer than the straight line
  (1/cos 22.5°); the next step removes most of that.

## 4 Pull tight, then inflate

1. **Search** on the grid.
2. **Pull tight.** The shortest path around obstacles with clearance consists of straight segments and circular arcs
   that touch tangentially (a rubber band around posts). Curves of any other kind never help, except for deliberate
   length matching.
3. **Inflate.** Tracks and clearances grow together into free space.
4. **Check** with the DRC; if the space gained allows another route, repeat.

Width may change along a track. Resistance is a series connection: `R = rho / t * sum(length / width)`. A 1 mm neck of
0.2 mm in a 20 mm track that is 1.0 mm wide elsewhere has about a quarter of the resistance of 0.2 mm throughout. Use
gentle transitions. Not for controlled-impedance lines and antennas; limited for switching nodes; for clocks distance is
worth more than width.

**Pressure balance.** At a narrow place width and clearance share the same space. Each pushes with its marginal benefit

    pressure(x) = w / s * exp(-(x - min) / s)

Move space until neighbouring pressures are equal. A tiny clearance pushes harder than a track that is already thick, so
it gets the space first. With a fixed topology this is a well-behaved concave problem. *idea*

## 5 Placement

- Positions inherit well, routes do not: use a genetic search for the **placement** (position, rotation, side of each
  movable cell), exchange regions between good boards instead of averaging, then legalise. Combine or compare it with
  large-neighbourhood search and simulated annealing; keep an archive of good and *different* boards and allow rare
  random jumps. *idea*
- Cheap score first (wire length, congestion, cuts, placement rules); run the router only for the best.
- Move functional cells as one: converter with inductor and input capacitor. Decoupling stays inside its distance.
- Declare the freedom per part: fixed (connectors, mounting, antenna), box, cell, free; whether it may change side (tall
  parts never).
- Where position is itself function, put the function into the rule, not the coordinates. Example lighting: demand the
  uniformity per colour by the light model, let each LED move a few millimetres and turn by 180°; then gaps for tracks
  appear where they help. The polarity must follow.
- Fewer layers or smaller board only as a small bonus in the last level.

## 6 Diagnosis and proof

- For a stuck window solve the exact small problem (SAT or ILP). An unsatisfiable core names the contradicting rules.
- A global claim "impossible" is valid only inside the declared frame (grid, freedom, rules). Use cut bounds for lower
  limits; everything else is "not found".
- Try the cheap ways out and print them: which rule by how many millimetres, which part, more layers, larger board.

## 7 Long runs

- Look in after 1, 5, 30 and 60 minutes, then less often. A run that nobody looks at can loop for hours.
- Checkpoints every few minutes, written atomically; the best board so far can be exported at any time and a run resumed.
- Regular pictures of board and curves, one status line, stall detection with a diagnosis, a stop file, memory and disk
  limits, deterministic with a seed.
- Self-tests on tiny boards: a solvable one, a provably unsolvable one, unit cases for every formula (arc length, series
  resistance, equal pressures).
- Check in the program, the procedure and small but expensive results, so that others can continue.

## 8 What it does not replace

Field simulation and measurement (radio, emission, return paths), part choice, thermal measurement, and the human
question whether the board is the right one. State in the report which effects are only approximated.
