# Elaxis: Low-Cost Electrical Stimulation for DVT Prevention

**BMEG 357 Biomedical Engineering Design II, UBC (5-person team, January–April 2026).** A design-history-file project, from needs assessment to verified prototype, for a client brief on preventing deep vein thrombosis (DVT) in low-resource environments.

## The problem

DVT is a blood clot in a deep vein, usually in the leg. If it travels to the lungs (pulmonary embolism) it can be fatal. Venous thromboembolism causes around 10 million cases and nearly half a million deaths a year worldwide. Bedridden patients, such as those with femur fractures, are at high risk because immobility lets blood pool in the calf.

In hospitals in countries such as Uganda, standard prevention is often out of reach. Anticoagulants and intermittent pneumatic compression pumps are expensive, need reliable power and maintenance, and add to nursing workload in hot, humid wards.

**Target users:** immobilised adult patients (for example after femur fracture), with nurses and caregivers as secondary users.

## Process

1. **Needs assessment:** problem characterisation, existing solutions, stakeholders and a system concept map linking the design to UN Sustainable Development Goals 3, 9 and 12.
2. **Specifications:** user needs translated into 16 measurable requirements, for example power ≤ 5 W, temperature resistance to 51.3 °C, and repairable with basic hand tools. Four weighted evaluation criteria were set: efficacy 40%, affordability 35%, comfort 15%, energy use 10%.
3. **Concept generation and selection:** 10 concepts were screened for plausibility and feasibility and combined into 3. They were then scored in a weighted decision matrix:

| Concept | Efficacy | Affordability | Comfort | Energy | **Total** |
|---|---|---|---|---|---|
| **1.1 Calf electrical stimulation** | 8.4 | 3.8 | 7.6 | 8.0 | **6.63** |
| 3.1 Motorised fabric compression | 7.2 | 5.8 | 5.8 | 5.4 | 6.32 |
| 2.1 Alternating air compression | 5.0 | 1.8 | 8.8 | 4.2 | 4.37 |

The chosen concept is a nylon calf wrap with four anode–cathode electrode systems. A battery-powered controller sends periodic pulses to make the calf muscles contract, pumping blood back toward the heart.

## Critical-function prototypes and verification

The two functions with the most uncertainty, and the most risk to the project if they failed, were prototyped first.

**1. Periodic electrical output.** A 555-timer pulse circuit, switched by a TIP122 Darlington transistor with a potentiometer to adjust frequency, was simulated in Tinkercad and then built on a breadboard.

<img src="../figures/elaxis_tinkercad.jpg" width="360" alt="Tinkercad simulation of the stimulation circuit">

| | Peak voltage | Current (470 Ω load) | Waveform |
|---|---|---|---|
| Simulation | 9.0 V | 19.15 mA | Square wave |
| Breadboard | 9.20 V | 18.72 mA | Square wave, 140 ms period |
| Difference | 2.2% | 2.3% | |

- **Passed:** the physical circuit matched theory, used 0.17 W (requirement ≤ 5 W), and could be built and repaired with basic tools.
- **Failed:** 9 V is far below the ~50 V used by standard TENS devices to reliably contract muscle, so the efficacy requirement was **not met**. Adding an audio transformer to step the voltage up was attempted. The circuit overheated and the timer voltage collapsed because the battery couldn't supply the extra current. That fix needs a stronger power source and is the main next step.

**2. Attachment to the calf.** The client questioned the choice of disposable electrodes, so the team tested both types. Six electrodes were tied to a central weight (0.5 kg after 10 minutes) on a calf, under room conditions and in a simulated hot, humid environment. Each test lasted 20 minutes, with periodic tugging.

| Electrodes | Condition | Result | Discomfort (VAS 0–10) |
|---|---|---|---|
| Disposable | 22 °C, dry | 1 of 6 detached at 18:47 | 0.45 |
| Disposable | ~44 °C, humid | **All detached at 14:37** | 0 |
| Reusable TENS | 22 °C, dry | All held, 0 cm movement | 0.27 |
| Reusable TENS | ~43 °C, humid | All held, 0 cm movement | 0 |

The data reversed the original design decision: **reusable electrodes** were adopted. They held better in heat and humidity, were slightly more comfortable and produce less waste.

<img src="../figures/elaxis_mvp.jpg" width="640" alt="Minimum viable product: breadboard circuit and reusable electrode array">

## Risk and sustainability

- **FMEA:** failure modes were rated for severity, occurrence and detection, with remedial actions that lower the risk priority number. They included:
  - incorrect output voltage (fixed with current limiting and software voltage limits);
  - output frequency drift (fixed with "child-proof" protected dials);
  - electrode detachment;
  - skin reaction;
  - battery failure (fixed with a universal low-battery symbol);
  - incorrect setup (fixed with a fixed electrode layout and visual, language-free instructions).
- **Life-cycle analysis** (cradle to grave, per 30 days of prophylaxis): transport dominated the footprint, especially inland trucking from Mombasa to Kampala, ahead of manufacturing. Use and disposal were small. The recommendations are regional manufacturing and longer-lasting reusable electrodes.

## Next steps

Amplify the output to ~50 V with an adequate power source, move the circuit to a PCB, and integrate four electrode systems into the nylon wrap.

<img src="../figures/elaxis_final_design_schematic.jpg" width="560" alt="Schematic of the intended final design with four cathode-anode systems on a PCB">

## My contributions

- System concept map and sources for the needs assessment.
- User needs 9–10 and requirements 13–16 (including repairability and power).
- Concepts 3–4 (generation and screening), the combined air-compression concept 2.1, and concept scoring.
- Identification of the critical functions, circuit verification testing, and the FMEA risk table.

The team designed and assembled the circuit, ran the electrode and life-cycle analyses, and edited the video together.

**Team (Group B-1):** Simon Chan, Adeola Desalu, Henri Kim Godbout, Charlene Leung and Andrew Li.
