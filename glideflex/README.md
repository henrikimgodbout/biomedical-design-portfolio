# GlideFlex: Assistive Self-Feeding System for Children with Cerebral Palsy

**BMEG 350, UBC (5-person team, January–April 2026).** A two-part assistive device that helps children with cerebral palsy (CP) bring food from plate to mouth on their own.

<img src="../figures/glideflex_concept_prototype_cad.jpg" width="760" alt="GlideFlex concept sketch, 3D-printed prototype and CAD model of the sliding forearm track">

## The problem

Children with CP often have impaired selective motor control, spasticity, unstable grasp and fatigue. The fine hand and wrist control needed to keep a spoon level from plate to mouth is especially hard, leading to spills, slow meals, dependence on caregivers and lost confidence.

**Target users:** children aged 4–12 with CP who eat by mouth but struggle with the plate-to-mouth movement. It is not intended for children whose main issue is swallowing safety. Caregivers and clinicians are secondary users.

**The gap:**
- Medication lowers muscle tone but doesn't guarantee better mealtimes.
- Low-tech adaptive utensils are cheap but address only part of the task.
- Motorised stabilising spoons are designed for tremor, not for CP, and add cost, charging and maintenance.

## Design

The key idea comes from anatomy. **Gross plate-to-mouth movement comes from large proximal muscles** (deltoid, biceps, brachialis), which children with CP usually control reasonably well. **Fine distal control** (grip force, wrist angle, spoon orientation) is the hard part. GlideFlex therefore supports the distal work and leaves the child's own arm movement in place.

- **WristFlex utensil:** a hand-secured holder with an elastic strap, in angled (90°) and straight versions. It removes the need for precise finger control, wrist extension and forearm rotation. The first version had a 3D-printed fork, which was too fragile, so the second takes a standard disposable fork.
- **ReachEase forearm track:** a padded arm rest on a sliding segment, clamped to the table. It guides the forearm along a consistent path and limits sideways and rotational wobble, while the child still moves the arm actively.
- **Build:** modular parts modelled in Onshape, 3D printed in PLA and assembled with M3 screws, a C-clamp and a foam pillow insert.

## Verification

**1. EMG protocol (distal muscle demand).** The test compares normal and device-assisted eating over three standardised bites. It measures the **first dorsal interosseous** (hand: pinch and grip stability) and the **extensor carpi radialis brevis** (forearm: wrist stabilisation). The processing pipeline:
- DC-offset removal;
- 20–450 Hz band-pass filter;
- full-wave rectification;
- 4 Hz low-pass filter to get the linear envelope;
- normalisation to %MVC, then mean and peak activation.

Within the course, the pipeline was demonstrated on **simulated EMG signals**, so the numbers below show the expected effect, not a measurement:

<img src="../figures/glideflex_emg_simulated.png" width="700" alt="Simulated processed EMG envelopes for FDI and ECRB with and without the device">

| Muscle | Peak activation (without → with) | Mean activation |
|---|---|---|
| First dorsal interosseous | ~42% → ~15% MVC | ~6.5% → ~4.2% MVC |
| Extensor carpi radialis brevis | ~35% → ~18% MVC | ~9.5% → ~6.3% MVC |

**2. Functional test (healthy team members, 60 s plate-to-mouth task).**

| Participant | Bites without device | Bites with device | Spills |
|---|---|---|---|
| A | 11 | 8 | 0 / 0 |
| B | 12 | 9 | 0 / 0 |

The device stayed stable and caused no spills, but slowed eating by about 25%. It trades speed for control, which suits an assistive device.

**3. Risk assessment.** An FMEA covered loss of utensil orientation, attachment instability, ineffective guidance and unsafe motion near the face. Fixes included better attachment, anti-rotation features, a refined track and motion limits. These lowered the likelihood of failure and made failures easier to detect.

## Limitations and next steps

The EMG results are simulated, and the functional test used adults without CP. The next steps are recording real EMG and testing with the intended users, under clinical supervision. That would show whether reduced distal demand translates into more independent bites and less spillage for children with spasticity and co-contraction.

## My contributions

- Anatomy and physiology section, user needs, requirements and evaluation criteria.
- Concept sketches and the weighted decision matrix.
- Verification testing design (EMG and functional tests); functional-test participant.
- Risk assessment table, appendix, editing.

Teammates led the CAD, 3D printing and assembly, the EMG signal processing and the final concept drawing.

**Team:** Henri Kim Godbout, Sophia Liau, Josh Njongwe, Jack Walton and Ella Zhang.
