# HeroPatch: Steadier, Less Painful Growth-Hormone Self-Injection

**BMEG 257 Biomedical Engineering Design I, UBC (team "HGH Helpers", January–April 2025).** A design-history-file project, from needs finding to a verified prototype, for teenagers who inject human growth hormone (HGH) at home.

<img src="../figures/heropatch_cad.jpg" width="720" alt="SOLIDWORKS models of the HeroPatch: exploded view of injector pen, connector, Arduino, silicone patch and insulated pouch, and the pen seated in the connector on the patch">

## The problem

Children and teenagers with growth hormone deficiency inject growth hormone daily, often for several years. Adolescents (13–19) are the group that most often misses doses. We interviewed a former patient who had completed five years of self-injection and reviewed the literature. Both pointed to the same main barrier: **injection pain**. The patient said the worst part was the needle moving under the skin during the injection.

**Statement of need:** provide a minimally painful injection experience for adolescents injecting human growth hormone.

We designed around the Norditropin FlexPro pen, the most widely used growth-hormone pen.

## Requirements

We turned 12 user needs into measurable requirements, each justified from the literature. Key ones:

| Requirement | Target | Why |
|---|---|---|
| Needle stabilisation | Needle moves < 1 mm sideways while inserted | Needle movement of ≤ 1 mm in tissue is linked to significantly less pain |
| Orientation | Needle at 90° ± 7.13° to the skin | ± 7.13° is the angle that gives 1 mm of travel for an 8 mm needle |
| Lifespan | > 90% of devices undamaged after 1,351 uses | One injection a day for 3.7 years, the upper end of median treatment length |
| Storage temperature | 2–8 °C | Storage range for growth-hormone pens |
| Size | < 26.4 × 7.4 × 13 cm | Fits standard carrying cases; smaller devices cause less embarrassment |
| Reminder | Daily reminder at a set time | Electronic reminders improve adherence |
| Battery | At least 1 month of daily use | Less recharging means less burden on top of treatment |

## Concept selection

We generated 12 concepts by C-sketching, screened them against the requirements, and scored the three finalists with a weighted decision matrix. Needle stabilisation carried the most weight (40%), since it addresses the main need.

| Criterion (weight) | BandAid patch | Suction cup | Sleeve |
|---|---|---|---|
| Needle stabilisation (40%) | 81.6% | 23% | 23% |
| Size (20%) | 25% | 21.6% | 20.3% |
| Lifespan (15%) | 35% | 100% | 100% |
| Battery life (10%) | 49.3% | 49.3% | 49.3% |
| Material friction (10%) | 0% | 0% | 100% |
| Visual aids (5%) | 100% | 100% | 100% |
| **Total** | **52.8%** (49.9–57.9) | 38.4% (35.5–43.5) | 48.2% (45.3–53.3) |

The uncertainty bands come from battery-life estimates. They overlap between the patch and the sleeve. Because that uncertainty is identical for every concept, it doesn't change the ranking.

## The design

| Part | Material | What it does |
|---|---|---|
| Patch (160 × 103 × 3 mm, sized like an adult AED pad) | Reusable silicone gel | Sticks to the skin around the injection site |
| Connector (78.5 mm long, 25 mm base) | ABS (PLA for the prototype) | Holds the pen perpendicular to the skin. A 2.5 mm slot clamps the 3 mm patch so it can't slip. Hides the needle from view. |
| Pouch (170 × 113 × 35 mm) | Insul-Bright insulated lining, cotton outer layer | Carries the pen and parts. Has a temperature sensor, red and blue LEDs (too hot / too cold), a speaker for recorded instructions, a daily reminder and a low-battery beep. |

**Temperature sensing:**
- An NTC thermistor (47 kΩ at 25 °C, B = 4080 K) in a quarter Wheatstone bridge, read by an Arduino Uno.
- Powered by 3 × 3.7 V lithium-ion cells (11.1 V).
- The bridge resistors were sized for the coldest and hottest temperatures expected in Canada (Toronto 2024, −16 to 33 °C).

<img src="../figures/heropatch_prototype.jpg" width="720" alt="3D-printed connector on the silicone patch, and the Arduino breadboard circuit with thermistor, LEDs, SD card module and push button">

## Verification

| Requirement | Method | Result |
|---|---|---|
| Needle stabilisation | SOLIDWORKS motion study, 1 N sideways force on the pen | **Pass**: 0 mm needle translation |
| Lifespan: patch | SOLIDWORKS FEA and fatigue study, 14 N (silicone–skin peel force), 1,351 cycles | **Pass**: peak stress 2.29 MPa, maximum damage 1.4% |
| Lifespan: connector | Same, ABS | **Pass**: peak stress 2.65 MPa, damage 0.014% |
| Size | Measured prototype pouch: 16.5 × 3 × 11.8 cm | **Pass** |
| Removable pen (training use) | Insert and remove a mock pen | **Pass** |
| Daily reminder, low-battery alert | Tinkercad Arduino simulation | **Pass** |
| Storage temperature (2–8 °C) | Breadboard circuit | **Fail**: readings were off by up to 3 °C, and the SD-card logger and speaker did not work |
| Educational labelling | Pamphlet review | **Fail**: the pamphlet covers the main steps, not every treatment step |
| Ergonomics, one-handed injection, pain < 3/10, user confidence | Need real patients and a real pen | **Not tested**: the team tried it informally and could all orient and operate the device one-handed |

We also completed a failure-mode analysis and a likelihood × severity risk matrix.

## What I'd change

- **Temperature monitoring:** use a single calibrated sensor, or a digital temperature sensor, instead of a second thermistor. A ±3 °C error is too large when the safe storage window is only 6 °C wide.
- **Pain:** none of the pain-related requirements could be tested without patients. The next step would be a user study with current growth-hormone patients, with ethics approval.
- **Connector:** the printed connector sagged under the overhang of the slot. Dissolvable supports, or printing it in ABS, would fix that.

## My contributions

- **Needs finding:** researched two of the user needs and wrote the methods section.
- **Requirements:** wrote the requirements for two needs and justified one evaluation criterion.
- **Concepts:** C-sketching, the concept-generation write-up, and scoring two concepts.
- **Detailed design:** the CAD component descriptions, dimensions and material choices; I also helped build the software function structure.
- **Risk:** the likelihood and severity scales, the colour-coded risk matrix, and the harm descriptions in the failure-mode table.

**Team:** Maximilien Filion, Henri Kim Godbout, Arden Maloney, Kath McLaren and Josh Njongwe.

The interviewee is not named, and no patient information is included.
