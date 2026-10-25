# Engineering Progress and Design Review Report

| Prepared for | Luca Fontaine                                                                    |
|--------------|----------------------------------------------------------------------------------|
| Prepared by  | Collaboration b/t Helpful Engineering, Kids Operating Room, and Public Invention |
| Date         | October 13, 2026                                                                 |
| Drive link   |   https://docs.google.com/document/d/1tXyZTkieGl01Pz5UseVG87geIYTHsekj/edit?usp=sharing&ouid=109447365533553573537&rtpof=true&sd=true                                         |


## Contents

- [Concept Objectives](#concept-objectives)
- [Glossary of Terms](#glossary-of-terms)
- [Design Status](#design-status)
  - [Viewing Window Mount](#viewing-window-mount)
    - [Design 1 - L frame](#design-1---l-frame)
    - [Design 2 - Z frame](#design-2---z-frame)
  - [Door and viewing assembly](#door-and-viewing-assembly)
  - [Ports & Medical-line routing](#ports--medical-line-routing)
    - [Option A: Direct openings in the acrylic](#option-a-direct-openings-in-the-acrylic)
    - [Option B: U-shaped PVC guides](#option-b-u-shaped-pvc-guides)
    - [Line securement](#line-securement)
- [Questions Requiring Stakeholder Input](#questions-requiring-stakeholder-input)
- [Decision and Next Steps](#decision-and-next-steps)
- [Requirements Trace Matrix](#requirements-trace-matrix)

## Concept Objectives

**CONCEPT PROTOTYPE - NOT VALIDATED FOR CLINICAL USE**

RCICS is an early-stage, open-source concept intended to convert existing facility rooms into patient suites for use during patient-surge or other overflow events, when existing patient care infrastructure is beyond capacity. The design will convert existing doorway structures with a custom assembly that will serve as a barrier interface for caring for a patient with a high-consequence infectious disease. The contact/droplet isolation concept aims to support observation and passage of medical device tubing and/or device associated lines, while reducing the need for frequent direct entry.

The core architecture is a viewing panel with integrated pass-through ports which consists of an observation window and ports for passage of lines and/or tubing which are directly integrated into a standard door architecture.

The present evidence supports a concept-design milestone, not a containment-performance claim.

The current milestone is to define materials, specify seals and closures, verify door operation and tube strain relief, and develop bench tests for leakage, cleaning, load, and misuse.

| Function             | Proposed feature                             | Intended value                                                         |
|----------------------|----------------------------------------------|------------------------------------------------------------------------|
| Patient observation  | Transparent viewing panel                    | Support visual observation across the closed door                      |
| Medical-line routing | At least three pass-through ports            | Allow selected tubing and cables to cross the interface                |
| Line securement      | Hooks with retentions traps or shaped guides | Reduced transmitted tension without kinking or impairing line function |
| Port closure         | Unused-port bung and occupied-port seals     | Provide defined closures for evaluation                                |

## Glossary of Terms

Terms are used consistently throughout this document. Where two names are in common use, the preferred term is listed first and the alternative cross-referenced.

| Term                           | Definition                                                                                                                                                                                          |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Acrylic panel                  | See- Viewing panel.                                                                                                                                                                                 |
| Airborne isolation             | Precautions (typically negative-pressure rooms) for pathogens that spread through the air. Out of scope for RCICS; do not confuse contact/droplet isolation.                                        |
| Aperture (frame aperture)      | The clear opening is left inside the mounting frame once the viewing panel is retained. Together with the door cutout, it limits the effective viewing area.                                        |
| Barrier interface              | The modified door assembly that separates the corridor (clinician) side from the patient side while allowing observation and line passage.                                                          |
| BOM                            | Bill of materials.                                                                                                                                                                                  |
| Bung                           | A removable plug sized to close an unused pass-through port (the acrylic opening in Option A, or the PVC guide bore in Option B).                                                                   |
| Clear doorway width            | The usable width through a doorway with the door open. It is smaller than the door-leaf width; the widths in this document are leaf widths, not clear widths.                                       |
| Clinician side / corridor side | The side of the door facing the corridor, where staff stand. The opposite side is the patient side.                                                                                                 |
| Contact/droplet isolation      | Precautions that limit spread of infection by direct contact and by respiratory droplets. This is the intended scope of RCICS; it is not airborne isolation.                                        |
| Door cutout                    | The rectangular opening (55 × 85 cm) cut into the door leaf to receive the viewing panel.                                                                                                           |
| Door frame                     | The fixed frame in the wall that the door leaf hangs in. Not to be confused with the mounting frame.                                                                                                |
| Door leaf                      | The movable door panel itself (the slab that swings), excluding the surrounding door frame. Nominal leaf sizes considered: 81.28 cm or 91.44 cm wide × 203.20 cm high.                              |
| Edge protection                | A liner or guard on the edge of a port opening to prevent lines from being abraded.                                                                                                                 |
| Egress                         | The ability to leave a room, including emergency evacuation, without entrapment.                                                                                                                    |
| Flange                         | The projecting leg of an L- or Z-section. In Design 2, the inward flange supports the acrylic and the outward flange attaches to the door.                                                          |
| FR                             | Functional requirement; the ID prefix used in the requirements trace matrix (Section 4).                                                                                                            |
| Frame footprint                | The outside dimensions of the assembled mounting frame (61.4 × 91.4 cm).                                                                                                                            |
| Gasket                         | A compressible seal placed between the acrylic and the door (Design 1) or the Z-section flange (Design 2).                                                                                          |
| Hook                           | A door- or frame-mounted hook, used with a retention strap, to support medical lines and provide strain relief.                                                                                     |
| L frame (Design 1)             | A mounting frame of four aluminum/steel angle (L-section) pieces that lie over the outer face of the acrylic and are screwed through to the door. Legs are 3 × 3 cm with 0.2 cm material thickness. |
| Line (medical line)            | Any tubing, cable, cord, or device-associated line that crosses the barrier through a pass-through port.                                                                                            |
| Line securement                | Holding lines in position near the port (hooks, retention straps, or shaped guides) so tension is not transmitted to the patient connection.                                                        |
| Mitered corner                 | A corner formed by two sections each cut at 45°. Section lengths in this document are measured between the longest outside tips.                                                                    |
| Mounting frame                 | The aluminum frame (L or Z) that retains the viewing panel on the door leaf.                                                                                                                        |
| MVP                            | Minimum viable product; the scope of the first build.                                                                                                                                               |
| Non-porous                     | Does not absorb fluids; required of exposed surfaces so they can be wiped down and disinfected repeatedly.                                                                                          |
| Occupied port                  | A pass-through port with a line passing through it; requires a seal around the line.                                                                                                                |
| Pass-through port              | An opening in the viewing panel through which lines cross the barrier while the door stays closed. Three are proposed (Ø9.0 cm, preliminary).                                                       |
| Passive air exchange           | Air movement without mechanical ventilation. The assembly must not be airtight (FR-10).                                                                                                             |
| Patient suite                  | An existing facility room converted for patient care during a surge or overflow event.                                                                                                              |
| Priority (P1, P2)              | P1 is a core requirement; P2 is desirable and may be provided as an option or deferred. (Interpretation based on use in Section 4; to be confirmed.)                                                |
| PVC guide (U-shaped)           | A U-shaped PVC tube fitted through an acrylic opening to give lines a defined passage (Option B). Its downward-facing geometry is intended to reduce direct splash passage.                         |
| RCICS                          | Rapid Contact Isolation Containment System.                                                                                                                                                         |
| Retention strap                | A strap used with a hook to hold a line in place and provide strain relief.                                                                                                                         |
| Strain relief                  | A feature that stops tension on the corridor side from displacing, disconnecting, or kinking a line on the patient side.                                                                            |
| Surge (overflow) event         | A period when patient demand exceeds existing care capacity.                                                                                                                                        |
| Sweep / threshold              | A bottom seal on the door (sweep) and/or a removable floor strip (threshold) that limit fluid migration under the door (FR-13).                                                                     |
| Trace matrix                   | A table linking each requirement to its rationale and design approach (Section 4).                                                                                                                  |
| Unused port                    | A pass-through port with no line installed; closed with a bung.                                                                                                                                     |
| Viewing panel                  | The transparent, rigid acrylic sheet (0.5 cm thick) set over the door cutout so staff can observe the patient through the closed door. Also called the acrylic panel.                               |
| Vinyl sheathing                | Non-porous vinyl sheet stapled to the clinician side of a porous (e.g., wooden) door so it can be disinfected.                                                                                      |
| Z frame (Design 2)             | A mounting frame of four Z-sections. The acrylic rests against the inward flange over a gasket; the outward flange attaches to the door. Flanges are 3 cm wide.                                     |

## Design Status

This section will propose two configurations to mount the viewing window and two line-routing concepts. The dimensions below are a design basis for review, not released fabrication dimensions.

Limitations that apply to both designs

- Neither design is validated for clinical use, and the current evidence supports a concept-design milestone only, not a containment-performance claim.

- Both designs must not be airtight (FR-10), so they provide contact/droplet isolation only, not airborne isolation.

- Door structure, hardware clearance, and suitability for modification need site assessment. The door-leaf widths are not clear doorway widths.

- The viewing position must be checked against staff observation tasks and patient bed placement.

### Viewing Window Mount

#### Design 1 - L frame

Design 1 holds the clear acrylic viewing panel against the door using a frame made from four L-shaped bars (angle sections). The bars can be steel or aluminium.

How it goes together:

- The door has a rectangular cutout (50 × 80 cm). The acrylic sheet (58.7 × 88.8 cm, 0.5 cm thick) is larger than the cutout, so it overlaps the door every edge.

- The acrylic sits flat against the door face. A gasket runs around its perimeter, between the acrylic and the door, to seal the joint.

- One L bar sits over each edge of the acrylic on the outer face, so four bars form a frame that clamps the panel in place.

- Fixing screws pass through all four layers: the L bar, the acrylic, the gasket and the door.

Frame dimensions (proposed aluminium angle)

- Each leg of the L is 5 × 5 cm, and the material is 0.15 cm thick.

- The frame extends 1.2 cm beyond each edge of the acrylic. This leaves each bar covering about 3.8 cm of the acrylic's face.

Fastening requirement  
Acrylic expands and contracts slightly with temperature, and it can crack if pressure is concentrated in one spot. The fixings must therefore allow a small amount of panel movement. They must also spread the clamping force evenly rather than overtightening at individual screws.

Limitations and assumptions

- The door leaf must be solid wood, so items or fluids cannot get into the door through the screw holes.

- Fixing screws pass through the frame, acrylic, gasket and door, so every screw hole is a possible leak path and needs sealing.

- Drilling the acrylic creates stress points. Fastening must allow for panel movement and avoid overtightening.

- The frame covers about 3.8 cm of the acrylic on each edge, which reduces the visible area.

- The sizes are a design basis for review, not released fabrication dimensions.

<img width="709" height="842" alt="Screenshot 2026-10-15 at 16 42 57" src="https://github.com/user-attachments/assets/a6d4a066-2243-4a08-bbf4-9802d47684d2" />

**Figure 1: Design 1**- (a) front side view, (b) rear side view, (c) cross section, and (d) mounting point example

#### Design 2 - Z frame

Design 2 holds the acrylic viewing panel in a frame made from four Z-shaped bars (Z-sections). Unlike Design 1, the frame does not clamp the panel from the outside. Instead, the panel sits inside the frame, which is fixed to the door around the cutout.

How it goes together

- Each Z-section has two parallel flanges joined by a middle section. The outward flange lies against the door and is fixed to it. The inward flange points toward the centre of the opening and supports the acrylic.

- The acrylic (48.7 × 78.8 cm, 0.5 cm thick) is the same size as the door cutout, so it does not overlap the door. It sits in the space inside the frame and rests against the inward flanges, with a gasket between them to seal the joint. The acrylic is attached to the flange with rivets

- Four Z-sections form a complete frame around the panel, one on each edge.

Frame dimensions

- Each flange is 5 cm wide. The middle flange can be of variable size to accommodate the width of the door leaf

- The assumed panel space inside the frame is 49.4 × 79.7 cm. This leaves a small clearance around the acrylic, so it is not forced tight against the frame.

- The inward flanges cover about 4 cm of the acrylic on each edge. The clear opening that remains for viewing is therefore 39.7 × 69.85 cm.

Limitations and assumptions (Z frame)

- The design is incomplete. The Z offset, material and thickness, panel-retention method, and frame-to-door seal are all undecided.

- Joints need sealing, gasket to acrylic and frame to door. The frame-to-door seal is undefined, so there is no verified leak path control yet.

- The inward flanges cover about 4 cm on each edge. The clear viewing area is therefore 39.7 × 69.85 cm, smaller than Design 1's 50 × 80 cm.

- The frame is fixed to the door face, so the door must be solid enough to hold the fixings. This needs site assessment.

- The sizes are a design basis for review, not released fabrication dimensions.

<img width="652" height="834" alt="Screenshot 2026-10-15 at 16 35 17" src="https://github.com/user-attachments/assets/1167aacd-7729-455e-b41a-bd0671f44101" />

**Figure 2: Design 2** -(a) front side view, (b) rear side view, (c) cross section of door leaf, and (d) mounting point example

### Door and viewing assembly

The viewing assembly is fitted into an existing door. The door leaf sizes considered are:

- 81.28 cm (32 in) wide × 203.20 cm (80 in) high

- 91.44 cm (36 in) wide × 203.20 cm (80 in) high

These are the width of the door itself, not the clear doorway width, which is the usable opening with the door open and is smaller.

Both frames are 59.7 × 89.85 cm, so both fit within either leaf size. On the narrower leaf, that leaves about 21 cm of spare width. Before any modification, a site assessment must check:

- the door's construction

- clearance for hardware (handle, latch, hinges)

- whether the door is suitable to be cut and modified

| **Dimensions (cm)**                               | **Design 1 (L frame) cm**            | **Design 2 (Z frame) cm**                    |
|---------------------------------------------------|--------------------------------------|----------------------------------------------|
| **Door cutout (hole cut in the door)**            | **50 × 80**                          | **50 × 80**                                  |
| **Acrylic sheet**                                 | **58.7 × 88.8 × 0.5 thick**          | **48.7 × 78.8 × 0.5 thick**                  |
| **Frame outside size (footprint)**                | **59.7 × 89.85**                     | **59.7 × 89.85**                             |
| **Frame opening (aperture), current assumptions** | **50 × 80**                          | **50 × 80**                                  |
| **Effective viewing area\***                      | **50 × 80 (limited by door cutout)** | **39.7 × 69.85 (limited by frame aperture)** |

Notes

- The effective viewing area is the smaller of the door cutout and the frame aperture. In Design 1 the cutout is slightly smaller than the frame opening, so the cutout limits the view. In Design 2 the frame's inward flanges cover part of the opening, so the frame limits the view.

- Panel position must be checked against staff observation tasks and patient bed placement.

### Ports & Medical-line routing 

The door needs a way for medical tubing, cords and other lines to pass between the patient side and the corridor side while the door stays closed. The design proposes three ports for this. Each is a circular opening of about Ø9.0 cm (9 cm across), which is a preliminary size and may change.

Two alternative ways of forming these ports are proposed. The routing concepts are design-agnostic and can be combined with Design 1 or Design 2.

#### Option A: Direct openings in the acrylic 

In this option, the ports are simply holes cut through the acrylic viewing panel.

How it works

- Three circular holes are cut directly into the acrylic. Tubing, cords and lines pass straight through them.

- When a hole is not in use, it is closed with a removable bung (a plug) sized to fit the hole.

- When a line is passing through a hole, the gap around it must be closed with a suitable seal.

- The edge of each hole needs protection, such as a liner or guard. Without it, lines can rub against the cut edge of the acrylic and wear through.

Limitations and assumptions

- The Ø9.0 cm hole size is preliminary. Minimum and maximum sizes still need to be defined (see FR-3).

- Each occupied hole needs its own seal around the line, this document does not yet specify which seal. The seal must work with different line diameters.

- Cutting holes weakens the acrylic and can create stress points, especially if the edges are rough. The hole edges and their spacing from the frame need checking.

- Bungs must fit the holes snugly, so the bung size depends on the final hole size,

<img width="325" height="301" alt="Screenshot 2026-10-15 at 16 38 11" src="https://github.com/user-attachments/assets/8281b429-0b39-4f0c-b5d5-53457e2f6c4e" />

**Figure 3: Option A**, Ports and medical line routing

#### Option B: U-shaped PVC guides

In this option, the ports are short lengths of PVC pipe bent into a U shape and fitted through the holes in the acrylic. Lines run through the pipes instead of passing directly through the acrylic.

How it works

- Three U-shaped PVC tubes are fitted through the acrylic openings. Each tube gives tubing, cords and lines a defined, enclosed passage through the panel.

- The U bends downward on at least one side. This makes it harder for a splash to travel straight through, because liquid would have to move upward and around the bend.

- When a guide is not in use, its opening is closed with a bung / cap sized to fit the diameter of the PVC.

- When a line is passing through a guide, the gap around the line must be closed with a suitable seal.

- The joint where each PVC tube meets the acrylic also needs a suitable seal.

Limitations and assumptions

- The guides use the same preliminary Ø9.0 cm openings in the acrylic as Option A. The PVC size and the minimum and maximum sizes still need to be defined (see FR-3).

- There are more joints to seal than in Option A: around each line, at the PVC-to-acrylic joint, and at each bung. The seals for these have not yet been specified.

- The downward geometry is intended to reduce direct splash passage. It has not been tested, so it is not a containment-performance claim.

- Tight bends could kink or pinch some lines, or make them harder to feed through. Line types and bend radius need checking.

- Moisture or fluid could collect in the low point of the U, so the guides must be easy to wipe down and disinfect (FR-7).

<img width="303" height="363" alt="Screenshot 2026-10-15 at 16 38 44" src="https://github.com/user-attachments/assets/e7702cd6-14ad-40cc-b07c-fa73dce0fc9e" />

**Figure 4: Option B**, Ports and medical line routing


#### Line securement

Hooks and retention straps provide support and strain relief. Door- or frame-mounted hooks provide additional line securement and reduce transmitted tension without kinking or impairing line function.

## Questions Requiring Stakeholder Input

1)  Is retrofitting an existing door or procurement of a new door feasible?

2)  Which minimum patient-care functions must cross the barrier, and which functions should remain inside the patient area?

3)  Which door types, dimensions, fire-safety requirements, emergency-egress requirements, and local fabrication capabilities must the system support?

4)  Which cleaning agents and infection-prevention procedures are mandatory in the intended setting?

5)  What level of containment performance must be demonstrated, which test methods should be used, and which authority should approve the acceptance criteria?

6)  Which medical tubing, cables, connectors, and equipment must pass through the barrier?

7)  Would a pass-through for larger materials be beneficial for patient care and wellness?

8)  What level of verification and validation would be required prior to deployment?

## Decision and Next Steps

- Confirmation that requirements are in line with stakeholder expectations

- Resolve open questions

- Upon approval, build prototypes with verification testing

**Clinical deployment or claims of infection containment should remain out of scope until the barrier, transfer process, materials, cleaning method, mechanical integrity, and door/egress compatibility have been verified against agreed acceptance criteria.**

## Requirements Trace Matrix 

| ID | Requirement | Priority | Rationale / Notes | Design Approach |
| --- | --- | --- | --- | --- |
| FR-1 | Assembly shall fit within common existing interior door openings (assumed nominal 32″ and 36″ wide × 80″ tall single-leaf openings) without requiring structural framing changes. | P1 | Assumes standard US commercial door sizing. Needs confirmation for ex-US/WHO deployment contexts — see Open Items. | Option 1) Locally-sourced, off-the-shelf door with custom framing, when applicable<br>Option 2) Rework of existing door in place |
| FR-2 | Assembly shall include a transparent viewing panel sized and positioned to allow a staff member to view the patient bed area from the corridor. | P1 | Panel placement should, at minimum, account for average eye height and typical bed placement relative to the door. | Rigid acrylic like PlexiGlass sandwiched between two Z bars<br>Design 1: 50 cm x 80 cm x 0.5 cm<br>Design 2: 39.5 cm x 69.85 cm x 0.5 cm |
| FR-3 | Assembly shall provide at least 3 pass-through ports. | P1 | Sizing is an open item and minimum/maximum dimensions must be defined. See Section 8. | 3 x 9 cm circular ports cut directly into the rigid acrylic |
| FR-4 | Each pass-through shall include a strain-relief/securement feature (e.g., grommet with clamp, cable gland, hook-and-loop retention channel) that prevents tension on the corridor side from displacing or disconnecting the line on the patient side. | P1 | N/A | Evaluate hooks with retention straps or guides. Agree pull load, permitted movement and functional checks with clinical and device stakeholders. |
| FR-5 | Pass-throughs can be seal-able when not in use (e.g., a removable plug or gasket) to preserve the non-porous barrier. | P2 | Prevents fluid/insect/odor migration through unused ports. | Medical-grade bungs with sizing contingent on medical-line routing solution selected between Option A or Option B |
| FR-6 | Assembly shall provide at least 1 pass-through opening to transfer large materials, i.e. meals. | P2 | N/A | Out of scope for MVP |
| FR-7 | All exposed surfaces of the assembly (door face, frame interface, viewing panel, pass-through fittings) shall be non-porous and rated for repeated wipe-down disinfection. | P1 | See Section 6 for disinfectant compatibility. | Dependent on construction of sourced door: aluminum or equivalent non-porous surfaces will not need additional treatment, wooden or equivalent porous surfaces will be sheathed in vinyl sheet and affixed to clinician side of door with staples |
| FR-8 | Door leaf shall retain a functioning latch/handle allowing entry and egress without entrapment risk. | P1 | Lever-style, hands-free-operable hardware preferred for infection control — open item. | Standard door hardware solutions unless otherwise indicated |
| FR-9 | Assembly shall be install-able using tools and skills reasonably available to a local general contractor/carpenter, without specialized fabrication equipment. | P1 | Directly supports “quick-turn, local fabricator” delivery model. | Low complexity design with low complexity option for pass-through ports |
| FR-10 | Assembly shall not be airtight; it shall permit sufficient passive air exchange to prevent heat, humidity, and CO₂ buildup in an occupied suite, while remaining consistent with the contact/droplet (non-airborne) scope. | P1 | Distinct from — and must not be confused with — negative-pressure/airborne isolation, which is out of scope. | Both designs provide droplet isolation and shall not create an airtight closure. For example, in the instance the existing door can be reworked to fit the viewing window frame- the existing air exchange will remain the same. |
| FR-11 | Assembly shall provide a clear opening sufficient to move a standard patient bed/gurney into and out of the suite (target clear width to be confirmed for the deployment region) | P1 | Patients must be movable for admission, transfer, and emergency evacuation. Links to FR-1 and the egress requirement. | See FR-1 |
| FR-12 | Assembly shall carry durable, clearly visible labeling stating intended use and key limitations, at minimum: "Contact/droplet isolation only — NOT for airborne isolation," plus single-use vs. reusable status once determined. | P1 | A label fixed to the unit reduces misuse risk (e.g., airborne-precaution deployment) even when documents are separated from it. Complements the limitations statement in the package. | Further guidance from project sponsor required<br>See FR-10 |
| FR-13 | Assembly shall include a bottom seal/sweep or threshold detail that limits fluid migration under the door, consistent with the contact/droplet (fluid) containment purpose, without defeating the FR-10 air-exchange requirement | P2 | Bodily-fluid/splash containment at the floor line is part of contact/droplet isolation. | Provided as an option feature: a removable threshold along with a door sweep can be added. |
