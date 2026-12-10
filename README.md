<div align="center">

<img src="images/iubat-logo.png" alt="IUBAT Logo" width="110">

# Industrial Visit Report
## Summit Power Limited, Kodda, Gazipur, Bangladesh

**Course:** Power Systems Analysis  
**Department of Electrical and Electronic Engineering (DEEE)**  
International University of Business Agriculture and Technology (IUBAT)

</div>

---

| | |
|---|---|
| **Prepared by** | M. Shoyab Sadik, B.Sc. in EEE, IUBAT |
| **Date of visit** | 9 December 2026 |
| **Venue** | Summit Power Limited, Kodda, Gazipur, Bangladesh |
| **Course instructor** | Engr. Md Abul Bashar |
| **Organized by** | Department of Electrical and Electronic Engineering (DEEE), IUBAT, and the IEEE IUBAT Student Branch |
| **Plant visited** | 149 MW heavy fuel oil (HFO) fired reciprocating engine power plant, 9 generating units, 11/132 kV substation |
| **Focus areas** | Reciprocating engine generation, engine cooling and starting systems, fuel handling, exhaust heat recovery, 11 kV switchgear, 132 kV substation, protection, SCADA |

> **Full report:** [Report_Summit_Power_Industrial _Visit.pdf](https://github.com/shoyabsadik/Summit-Power---Industrial_Visit-2026/blob/main/Report_Summit_Power_Industrial%20_Visit.pdf)

---

## Table of Contents

1. [Abstract](#1-abstract)
2. [Introduction](#2-introduction)
3. [Objectives](#3-objectives)
4. [About the Visited Plant](#4-about-the-visited-plant)
5. [Technical Background and Learning Topics](#5-technical-background-and-learning-topics)
6. [Site Observations](#6-site-observations)
7. [Safety Practices](#7-safety-practices)
8. [Theory vs. Practice](#8-theory-vs-practice)
9. [Key Takeaways](#9-key-takeaways)
10. [Conclusion](#10-conclusion)
11. [Acknowledgment](#11-acknowledgment)
12. [Glossary](#12-glossary)
13. [References](#13-references)
14. [Author](#author)

---
## 1. Abstract

This report documents an industrial visit to the Summit Power Limited plant at Kodda, Gazipur, undertaken on 9 December 2026 by students of the Department of Electrical and Electronic Engineering, IUBAT, and prepared for the course Power Systems Analysis. The visited plant is a 149 MW heavy fuel oil (HFO) fired power station built around nine Wärtsilä reciprocating engines. Power is generated at 11 kV and exported to the grid at 132 kV through an 11/132 kV substation.

During the visit the group studied the engine construction, the high and low temperature cooling circuits, compressed air starting at 30 bar, the HFO and light fuel oil (LFO) fuel system, the exhaust gas boiler, the 11 kV switchgear room, the control room with its SCADA system, and the switchyard equipment. Live readings from the SCADA screen were checked against three-phase power calculations, and the observations are linked to the course topics of system modelling, per-unit calculation, network calculations, voltage control and fault analysis.

---

---

## 2. Introduction

Electrical power in Bangladesh is produced by gas turbine, combined cycle, steam, hydro and reciprocating engine plants. Reciprocating engine plants are widely used for fast-track and flexible generation because engines can be installed in modules, started quickly and loaded or unloaded in steps. Summit Power Limited operates several such plants, including the site at Kodda, Gazipur.

The visit began with a briefing session by plant engineers, which included a safety presentation. The group then toured the engine hall, exhaust stacks, medium voltage switchgear room, control room and the 11/132 kV substation. Photographs taken between 11:12 and 12:48 (phone timestamps) document the visit.

<p align="center">
  <img src="images/figure-01.jpg" alt="Group photograph with the visit banner, &quot;Industrial Visit to Summit Power Limited&quot;, jointly organized by the Department of EEE and the IEEE IUBAT Student Branch" width="600"><br>
  <em>Figure 1: Group photograph with the visit banner, "Industrial Visit to Summit Power Limited", jointly organized by the Department of EEE and the IEEE IUBAT Student Branch</em>
</p>

<table align="center">
  <tr>
    <td align="center"><img src="images/figure-02.jpg" alt="Figure 2" width="300"><br><em>Figure 2: Briefing session by plant engineers, with the safety slide on the screen</em></td>
    <td align="center"><img src="images/figure-03.jpg" alt="Figure 3" width="300"><br><em>Figure 3: Students and faculty attending the briefing</em></td>
  </tr>
</table>



---

---

## 3. Objectives

1. To understand how a reciprocating engine power plant converts fuel energy into electrical energy.
2. To study the main engine systems: cylinder head, cooling, starting air and fuel.
3. To observe how waste heat from engine exhaust is recovered in an exhaust gas boiler.
4. To understand the generator, 11 kV switchgear and 11/132 kV step-up arrangement.
5. To identify switchyard equipment and its function: lightning arrester, disconnect switch, current transformer, SF6 circuit breaker and potential transformer.
6. To read and interpret real-time plant data on a SCADA screen and check it with three-phase power calculations.
7. Relate the plant to the course topics of Power Systems Analysis: system modelling and the one-line diagram, per-unit quantities, network calculations, voltage control, and symmetrical and unsymmetrical faults.

---

---

## 4. About the Visited Plant

The Kodda site hosts two plants. The visit notes record them as follows.

| Plant | Capacity | Units | Grid voltage | Visited |
|---|---|---|---|---|
| Plant I | 300 MW | 18 | 230 kV | No |
| Plant II | 149 MW | 9 | 132 kV | Yes |

The visited plant has nine generating units. According to the visit notes, five units were HFO units and four units were fitted with exhaust gas boilers. The engines are of Wärtsilä make and run on dual fuel oil: HFO and LFO.

| Engine model | Quantity | Rated output (each) | Cylinders |
|---|---|---|---|
| Wärtsilä 18V50 | 8 | 18.810 MW | 18 (two banks of 9) |
| Wärtsilä 20V32 | 1 | 9.78 MW | 20 |

**Note on figures.** The engine ratings add up to about 160.3 MW (8 × 18.81 + 9.78), while the plant is described as 149 MW. The difference is likely due to auxiliary power consumption and site conditions; this was not confirmed during the visit. Public databases list a comparable HFO plant of about 147 MW (Ace Alliance Power Ltd, Summit Gazipur I) operating since 2018, which is probably the same plant, but the official plant name should be confirmed with Summit before formal citation.

<p align="center">
  <img src="images/figure-04.jpg" alt="Walking tour of the plant premises with Summit engineers. A cooling structure and exhaust stacks are visible in the distance" width="520"><br>
  <em>Figure 4: Walking tour of the plant premises with Summit engineers. A cooling structure and exhaust stacks are visible in the distance</em>
</p>


---

---

## 5. Technical Background and Learning Topics

> **Scope note:** This section lists the topics covered during the visit and explains each one using standard power-engineering principles. Nameplate data that was not recorded during the visit is not quoted; where a typical value is given, it is marked as typical.

### 5.1 Reciprocating engine power plant

A reciprocating engine plant uses internal combustion engines, each coupled directly to a synchronous generator. In a four-stroke compression ignition engine, each cylinder repeats four strokes:

| Stroke | What happens |
|---|---|
| Intake | The inlet valve opens and the piston draws in air (charge air) |
| Compression | Both valves are closed and the piston compresses the air, raising its temperature |
| Power | Fuel is injected into the hot air, burns, and pushes the piston down |
| Exhaust | The exhaust valve opens and the piston pushes the burnt gas out |

The piston force turns the crankshaft, and the crankshaft turns the generator rotor. A plant of this type is built from many identical engine-generator sets running in parallel. Nine such sets were present in the visited plant.

```mermaid
flowchart TD
    F[HFO / LFO fuel] --> E[Reciprocating engine<br/>Wärtsilä 18V50 / 20V32]
    A[Charge air] --> E
    E --> G[Synchronous generator<br/>11 kV]
    E -- Hot exhaust gas --> B[Exhaust gas boiler]
    B -- Recovered heat --> H[Plant heating duties]
    B -- Cooled exhaust gas --> S[Exhaust stack]
    G --> M[11 kV busbar and switchgear]
    M --> T[Step-up transformer<br/>11/132 kV]
    T --> GR[(132 kV grid)]
```
<p align="center"><em>Figure A: Simplified energy flow of the reciprocating engine plant (schematic)</em></p>

### 5.2 Engine construction: cylinder head

The V-type engine has two banks of cylinders. For the 18-cylinder engine, nine cylinder heads sit on each side, giving 9 + 9 = 18. The components listed for each cylinder head were:

| Component | Function |
|---|---|
| Inlet valve | Admits charge air into the cylinder |
| Exhaust valve | Releases burnt gas from the cylinder |
| Valve spring | Closes the valve after it is pushed open |
| Rocker arm | Transfers camshaft motion (through the push rod) to open the valves |
| Yoke | Lets one rocker arm operate two valves of the same type together |
| Rotocap (valve rotator) | Turns the valve slightly on every lift so wear and deposits spread evenly |

### 5.3 Cooling system: HT and LT circuits

Engine cooling water is split into two circuits.

| Circuit | Role |
|---|---|
| HT (high temperature) | Cools the cylinder heads and liners; runs at the higher temperature |
| LT (low temperature) | Cools items that need lower temperature, such as charge air and lube oil |

A water temperature near 82 °C was noted during the visit. Heat from both circuits is removed through heat exchangers or radiators.

### 5.4 Starting air system

The engines are started with compressed air stored in starting air bottles at 30 bar. When a start is requested, air is admitted into the cylinders in firing order and turns the engine until it reaches the speed at which fuel injection can take over. Each bottle carries a safety (relief) valve at the top, visible in Figure 7.

### 5.5 Fuel system: HFO and LFO

The engines are dual fuel oil engines. HFO (heavy fuel oil) is the main fuel; LFO (light fuel oil) is the lighter alternative. HFO is thick and contains water and sludge, so it must be cleaned and heated before it is injected. The fuel path noted during the visit is shown below.


```mermaid
flowchart LR
    D[Fuel delivery] --> ST[Storage tank]
    ST --> SEP[Separator<br/>removes water and sludge]
    SEP --> FD[Feeder<br/>pressure and heat]
    FD --> T[Tank]
    T --> EN[Engine and generator]
```
<p align="center"><em>Figure B: Fuel path (schematic from the visit notes; delivery was noted as "ship", the final tank is probably the day or service tank)</em></p>

### 5.6 Exhaust gas boiler (EGB) and heat recovery

A large part of the fuel energy leaves the engine as hot exhaust. The exhaust gas boiler (EGB) recovers part of it: hot exhaust gas passes through the tubes of a fire-tube boiler, and water around the tubes is heated. The temperature of the flue gas is monitored. The notes also record an auxiliary boiler alongside the EGB (typically used when exhaust heat is not available). The SCADA menu of the plant includes a dedicated "Heat recovery" page.

Unlike a combined cycle plant, this heat is not used to drive a steam turbine. The recovered heat is mostly used for plant heating duties such as fuel heating (a typical use; the exact duty was not confirmed).

### 5.7 Generator and synchronous speed

A synchronous generator runs at a speed fixed by the grid frequency and the number of poles:


$$N_s = \frac{120 f}{P}$$

where $N_s$ is the synchronous speed (rpm), $f$ is the frequency (50 Hz in Bangladesh) and $P$ is the number of poles.

For example, a 12-pole generator on a 50 Hz grid runs at 120 × 50 / 12 = 500 rpm, and an 8-pole generator at 120 × 50 / 8 = 750 rpm. These are the usual speeds for large Wärtsilä 50 and 32 series engines, quoted here as typical values; the nameplate speeds were not recorded during the visit.

The electrical output of a three-phase generator is described by:


$$S = \sqrt{3}\, V I \quad (\text{MVA})$$

$$P = \sqrt{3}\, V I \cos\phi \quad (\text{MW})$$

$$Q = \sqrt{3}\, V I \sin\phi \quad (\text{MVAr})$$

$$\text{Power factor} = \frac{P}{S} = \cos\phi$$

### 5.8 Medium voltage room and step-up transformer

Generators in this plant produce power at 11 kV. The medium voltage room contains the busbars, 11 kV circuit breakers and protection panels. From the busbars, 11/132 kV transformers raise the voltage to 132 kV for export. For the same power, a higher voltage means a lower current, which lowers transmission losses (I²R).

### 5.9 Switchyard equipment

The sequence of equipment in the 132 kV bay, as noted in the field, is:


```mermaid
flowchart LR
    LA[1. Lightning arrester] --> DS[2. Disconnect switch]
    DS --> CT[3. Current transformer]
    CT --> CB[4. SF6 circuit breaker]
    CB --> PT[5. Potential transformer]
```
<p align="center"><em>Figure C: Order of equipment in a 132 kV bay (from the visit notes)</em></p>

| Equipment | Function |
|---|---|
| Lightning arrester | Diverts lightning and switching surges to earth and protects equipment insulation |
| Disconnect switch (DS) | Visibly isolates a section for maintenance; operated without load current |
| Current transformer (CT) | Scales line current down to a safe level for monitoring, measurement and protection |
| SF6 circuit breaker (CB) | Interrupts load and fault current; SF6 gas gives high insulation strength and quenches the arc |
| Potential transformer (PT) | Scales high voltage down to a standard low value for meters and relays |

The three roles of a CT recorded in the notes are **monitoring, measurement and protection**.

### 5.10 Protection: differential principle

The sketch recorded during the visit shows the differential protection principle. Two current transformers, CT1 and CT2, sit on the two sides of the protected equipment (for example, a generator winding or a transformer). Their secondary currents I1 and I2 are connected so that they oppose each other through a relay coil.


<p align="center">
  <img src="images/figure-D.png" alt="Differential protection principle" width="560"><br>
  <em>Figure D: Differential protection principle (schematic from the visit sketch)</em>
</p>

| Condition | Result |
|---|---|
| Normal operation or external fault | I1 − I2 = 0: no current in the relay coil, no trip |
| Internal fault | I1 ≠ I2: difference current flows in the relay coil and the relay trips |

Because the relay responds only to the difference between the two currents, it ignores faults outside the protected zone and acts quickly for faults inside it.

### 5.11 Monitoring and control: SCADA

The control room uses a Wärtsilä SCADA system. The screen pages include Overview, Electrical MV, Electrical HV, Fuel, Feeders, Start air, Water, Oily water, Heat recovery, Automation 1 and Automation 2, with individual pages for units G1 to G9, and Alarms, Trends and Reports. Quantities the operators monitor include oil tank level, circuit breaker status, generator output, oil pressure and the exhaust system.

---

---

## 6. Site Observations

### 6.1 Engine hall

The engine hall holds the engine-generator sets, with auxiliary equipment along the walls. Blue process piping, auxiliary units that look like fuel or oil separators, and equipment platforms with yellow guard rails are arranged along the walkways. Heavy generator power cables run alongside the sets, and the walkways are marked in green.


<table align="center">
  <tr>
    <td align="center"><img src="images/figure-05.jpg" alt="Figure 5" height="360"><br><em>Figure 5: Engine hall auxiliary side: blue process piping, what look like separator units on the left, and walkway platforms</em></td>
    <td align="center"><img src="images/figure-06.jpg" alt="Figure 6" height="360"><br><em>Figure 6: Engine hall corridor between sets: engine inspection covers on the left, generator cables on the right</em></td>
  </tr>
</table>


### 6.2 Starting air and exhaust stacks

Two large starting air bottles stand inside the engine hall (labelled Starting Air Bottle-01 and -02). Outside, each engine group exhausts through a tall multi-flue steel tower; one is marked "Exhaust Stack-01". Light smoke at the top confirms that engines were running during the visit. The yellow vessels near the base of the tower are part of the exhaust path (their exact function was not confirmed).


<table align="center">
  <tr>
    <td align="center"><img src="images/figure-07.jpg" alt="Figure 7" height="360"><br><em>Figure 7: Starting Air Bottle-01 with its safety valve. Engines are started with air at 30 bar</em></td>
    <td align="center"><img src="images/figure-08.jpg" alt="Figure 8" height="360"><br><em>Figure 8: Exhaust stack tower (Exhaust Stack-01) with several parallel flues. A fire-water line and hydrant run beside the road</em></td>
  </tr>
</table>


### 6.3 Medium voltage switchgear room

The 11 kV switchgear is arranged in cubicles. The photographed row includes cubicles marked VCB 1600 A and VCB 4000 A, each with a bilingual (English and Bangla) "Danger 11 kV" label. Above the breaker compartments are the relay and control sections with microprocessor-based protection relays, digital meters, indicator lamps and selector switches. A single line diagram is printed on the front of each cubicle.

<p align="center">
  <img src="images/figure-09.jpg" alt="11 kV vacuum circuit breaker (VCB) switchgear with relay panels" height="420"><br>
  <em>Figure 9: 11 kV vacuum circuit breaker (VCB) switchgear with relay panels</em>
</p>

### 6.4 Control room and SCADA

The control room is staffed by operators at SCADA workstations. A mimic panel on the wall shows the single line diagram with breaker status lamps, and meters for each feeder. The operators coordinate with field staff by radio.


<table align="center">
  <tr>
    <td align="center"><img src="images/figure-10.jpg" alt="Figure 10" height="360"><br><em>Figure 10: Control room: operator workstations, relay and metering panels and the mimic panel</em></td>
    <td align="center"><img src="images/figure-11.jpg" alt="Figure 11" height="360"><br><em>Figure 11: Operators monitoring the plant and coordinating by radio</em></td>
  </tr>
</table>


**Live SCADA reading.** At 12:05 on 9 December 2026 the "Electrical MV" screen was photographed (Figure 12). The three 11 kV busbars A, B and C each connect to a 132/11 kV transformer, with generators G1 to G3 on busbar A, G4 to G6 on busbar B and G7 to G9 on busbar C.

<p align="center">
  <img src="images/figure-12.jpg" alt="Wärtsilä SCADA &quot;Electrical MV&quot; page at 12:05. Plant output 72.4 MW and 53.5 MVAr" height="520"><br>
  <em>Figure 12: Wärtsilä SCADA "Electrical MV" page at 12:05. Plant output 72.4 MW and 53.5 MVAr</em>
</p>

| Unit | State | Active power (kW) | Reactive power (kVAr) | Power factor | Loading (% of 18.81 MW) |
|---|---|---|---|---|---|
| G1 | Stopped | 0 | 0 | - | - |
| G2 | Stopped | 0 | 0 | - | - |
| G3 | Running | 17,885 | 13,398 | 0.80 | 95.1 % |
| G4 | Running | 17,913 | 13,454 | 0.80 | 95.2 % |
| G5 | Running | 18,204 | 13,372 | 0.81 | 96.8 % |
| G6 | Stopped | 0 | 0 | - | - |
| G7 | Stopped | 0 | 0 | - | - |
| G8 | Running | 18,004 | 13,313 | 0.80 | 95.7 % |
| G9 | Stopped | 0 | 0 | - | - |
| **Sum of units** | 4 of 9 running | **72,006** | **53,537** | |  |

The plant total on screen was 72.4 MW and 53.5 MVAr. The reactive total matches the sum of the units; the small active power difference (72.0 MW from the units against 72.4 MW displayed) is within what is expected from rounding and measurement point differences.

Observations from the screen:

- Four of the nine engines were running, each at about 95 to 97 % of the 18.81 MW rating of the Wärtsilä 18V50. Since each exceeds the 9.78 MW rating of the 20V32, all four running units must be 18V50 engines.
- The generators were operating at a power factor of about 0.80, so they supplied substantial reactive power to the grid.
- System frequency was 50.03 Hz on busbar A and 50.01 Hz on busbars B and C, with busbar voltages of 11.0 kV, 10.9 kV and 11.0 kV.
- Lower voltage busbars at about 403 to 406 V (supplied by 11/0.415 kV transformers) feed the plant auxiliaries.

**Calculation check.** The transformer current displayed for each busbar can be verified with the three-phase formula, I = S / (√3 × V), where S = √(P² + Q²).

| Busbar | Running units | P (kW) | Q (kVAr) | S (kVA) | V (kV) | Calculated I (A) | Displayed I (A) |
|---|---|---|---|---|---|---|---|
| A | G3 | 17,885 | 13,398 | 22,347 | 11.0 | 1,173 | 1,176 |
| B | G4 + G5 | 36,117 | 26,826 | 44,990 | 10.9 | 2,383 | 2,373 |
| C | G8 | 18,004 | 13,313 | 22,392 | 11.0 | 1,175 | 1,164 |

The calculated and displayed currents agree to within about 1 %, which confirms that the displayed currents are the 11 kV side currents and that the readings are consistent with the three-phase power relations learned in class. The power factor check also holds: tan φ = Q / P = 13,398 / 17,885 = 0.75, which corresponds to cos φ = 0.80.


### 6.5 Substation and switchyard

The 11/132 kV substation is fenced and entered under supervision. Inside, insulator columns, SF6 circuit breaker poles, disconnect switches, current transformers and potential transformers are mounted on steel support structures standing in a stone-chip (gravel) yard. Gravel limits step and touch potential and helps drain the yard. Marshalling boxes at the base of the structures house the control wiring; one is labelled "PT BUS", for the bus potential transformer circuit. Steel gantries carry the incoming and outgoing 132 kV lines.


<table align="center">
  <tr>
    <td align="center"><img src="images/figure-13.jpg" alt="Figure 13" width="330"><br><em>Figure 13: Entrance of the 11/132 kV substation</em></td>
    <td align="center"><img src="images/figure-14.jpg" alt="Figure 14" width="330"><br><em>Figure 14: 132 kV switchyard: steel gantries, circuit breaker columns and insulators, with exhaust stacks behind</em></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center"><img src="images/figure-15.jpg" alt="Figure 15" height="360"><br><em>Figure 15: Switchyard bays with exhaust stack towers in the background</em></td>
    <td align="center"><img src="images/figure-16.jpg" alt="Figure 16" height="360"><br><em>Figure 16: A Summit engineer explaining the switchyard layout while a student takes notes</em></td>
  </tr>
</table>


<p align="center">
  <img src="images/figure-17.jpg" alt="Switchyard bay with the &quot;PT BUS&quot; marshalling box in the foreground" width="520"><br>
  <em>Figure 17: Switchyard bay with the "PT BUS" marshalling box in the foreground</em>
</p>

---

### 6.6 Course concepts applied to the plant

This subsection links the observations to the topics of the Power Systems Analysis course notes: system modelling (Chapter 6), network calculations (Chapter 7), voltage control (Chapter 15), and symmetrical and unsymmetrical faults (Chapters 17 and 18).

**One-line diagram (Chapter 6).** The SCADA page in Figure 12 and the mimic panel in Figure 10 are one-line diagrams. Figure E redraws the plant from the SCADA page. Nine generators feed three 11 kV busbars, each busbar is tied to the 132 kV switchyard through its own 11/132 kV transformer, and each busbar also supplies an 11/0.415 kV auxiliary transformer. The four units running at 12:05 are shaded.

```mermaid
flowchart LR
    G1[G1] --> BA
    G2[G2] --> BA
    G3[G3]:::run --> BA
    G4[G4]:::run --> BB
    G5[G5]:::run --> BB
    G6[G6] --> BB
    G7[G7] --> BC
    G8[G8]:::run --> BC
    G9[G9] --> BC
    BA[Busbar A<br/>11 kV] --> TA[11/132 kV<br/>transformer]
    BB[Busbar B<br/>11 kV] --> TB[11/132 kV<br/>transformer]
    BC[Busbar C<br/>11 kV] --> TC[11/132 kV<br/>transformer]
    BA --> XA[11/0.415 kV<br/>auxiliary supply]
    BB --> XB[11/0.415 kV<br/>auxiliary supply]
    BC --> XC[11/0.415 kV<br/>auxiliary supply]
    TA --> HV[132 kV switchyard]
    TB --> HV
    TC --> HV
    HV --> GR[(132 kV grid)]
    classDef run fill:#c8f0c8,stroke:#2e8b2e
```
<p align="center"><em>Figure E: One-line diagram of the plant redrawn from the SCADA page (running units shaded)</em></p>

**Per-unit calculation (Chapter 6).** With a base of S<sub>base</sub> = 100 MVA and V<sub>base</sub> = 11 kV, the base current is I<sub>base</sub> = S<sub>base</sub> / (√3 V<sub>base</sub>) = 5.249 kA and the base impedance is Z<sub>base</sub> = V<sub>base</sub>² / S<sub>base</sub> = 1.21 Ω.

| Busbar | S (MVA) | S (pu) | V (pu) | I shown (kA) | I (pu) | S (pu) / V (pu) |
|---|---|---|---|---|---|---|
| A | 22.35 | 0.223 | 1.000 | 1.176 | 0.224 | 0.223 |
| B | 44.99 | 0.450 | 0.991 | 2.373 | 0.452 | 0.454 |
| C | 22.39 | 0.224 | 1.000 | 1.164 | 0.222 | 0.224 |

In per unit the current equals the power divided by the voltage, and the last column agrees with the displayed current (for busbar B, 0.450 / 0.991 = 0.454 against 0.452 read from the screen). Equipment data given on its own rating must be converted to the common base with X<sub>new</sub> = X<sub>old</sub> × (S<sub>new</sub> / S<sub>old</sub>) × (V<sub>old</sub> / V<sub>new</sub>)². Generator and transformer reactances were not recorded during the visit, so no conversion is shown.

**Network calculations (Chapter 7).** For network analysis each busbar is a node. The generators connected to a node inject current into it, and the node equations I = Y V relate the injected currents to the node voltages. The three generator nodes are joined to the 132 kV node through the transformers, and a generator can be replaced by an equivalent source (an emf behind a reactance, or a current source in parallel with an impedance), as in Section 7.1 of the notes.

**Voltage control (Chapter 15).** The notes give a limit of ±6 % of the declared voltage at the consumer. The plant voltages are well inside it:

| Point | Nominal | Observed | Deviation |
|---|---|---|---|
| Busbar A and C (11 kV) | 11.0 kV | 11.0 kV | 0.0 % |
| Busbar B (11 kV) | 11.0 kV | 10.9 kV | about −0.9 % |
| Auxiliary busbars (0.415 kV) | 415 V | 403 to 406 V | −2.9 % to −2.2 % |

The first method of voltage control in the notes is excitation control of the alternator. The units were running at 0.80 power factor and each delivered about 13.4 MVAr, 53.5 MVAr in total, so their excitation was set to supply reactive power to the network, which supports the voltage. Tap-changing transformers, the second method, are normally part of the 11/132 kV transformers, but their tap range was not recorded.

**Symmetrical faults (Chapter 17).** A symmetrical three-phase fault is the most severe fault and sets the duty of the circuit breakers. The fault current follows from the percentage reactance on a common base, I<sub>SC</sub> = I<sub>FL</sub> / X<sub>pu</sub>, and the fault level is S<sub>SC</sub> = √3 V I<sub>SC</sub>. The 11 kV VCB cubicles in Figure 9 are marked 1600 A and 4000 A. These ratings are above the load currents calculated in Section 6.4 (about 1.2 kA for one running unit and 2.4 kA on busbar B), and the breaking capacity must in turn exceed the fault level at the busbar. Fault levels were not recorded at the plant, so none is quoted.

**Unsymmetrical faults (Chapter 18).** Most real faults are unsymmetrical: single line-to-ground, line-to-line and double line-to-ground. They are analysed with symmetrical components (positive, negative and zero sequence networks). The zero sequence path depends on transformer connections and earthing, which were not recorded in the visit. The differential protection of Section 5.10 responds to internal faults of any of these types, and the gravel layer and earthing of the switchyard (Section 6.5) limit the step and touch voltages during a ground fault.

---

## 7. Safety Practices

The visit opened with a safety briefing. The slide shown in Figure 2 carried the instruction **"Do not wear loose cloth and get close to the rotating equipment"** with a caution sign for moving and rotating equipment. Safety practices that were observed or taught:

- Wear only close-fitting clothing near engines and rotating machines; keep a safe distance from moving parts.
- Stay on the marked green walkways and use the yellow guard rails and platforms provided.
- All visitors wore identity badges; plant staff wore coveralls, with hard hats worn in the switchyard.
- 11 kV equipment carries bilingual (English and Bangla) danger labels.
- The 11/132 kV substation is enclosed by a fence and gate, and students entered it together with plant staff.
- Fire-water hydrants and pipelines are installed along the plant roads.
- Communication between the control room and field staff is by radio.

---

---

## 8. Theory vs. Practice

| Classroom concept | Where it appeared on site |
|---|---|
| Four-stroke diesel cycle | 18-cylinder V engines with cylinder heads, valves, rocker arms and yokes |
| Synchronous machine and excitation (Ch. 6), Ns = 120 f / P | Nine generators synchronized to a 50 Hz grid (50.01 to 50.03 Hz on screen); reactive output set by excitation |
| Three-phase power, P = √3 V I cos φ | Calculated busbar currents matched SCADA readings within 1 % |
| Power factor and reactive power, Q = P tan φ | 0.80 power factor with about 13.4 MVAr per 17.9 MW engine |
| Transformer model and step-up transformation (Ch. 6) | 11 kV generation, 132 kV export through 11/132 kV transformers; 11/0.415 kV auxiliary supply |
| One-line diagram (Ch. 6) | SCADA Electrical MV page and the mimic panel in the control room |
| Per-unit system (Ch. 6) | Busbars at 0.99 to 1.00 pu voltage; currents and powers converted to a 100 MVA base |
| Network calculations (Ch. 7) | Three generator busbars as nodes tied to the 132 kV node through transformers |
| Voltage control (Ch. 15) | Busbar voltages within 1 % of nominal and generator excitation supplying 53.5 MVAr |
| Symmetrical fault calculation (Ch. 17) | 11 kV VCB (1600 A, 4000 A) and 132 kV SF6 breakers selected for load and fault duty |
| Unsymmetrical faults and symmetrical components (Ch. 18) | Differential protection with CTs; earthing and gravel yard in the substation |
| Waste heat recovery | Exhaust gas boiler (fire tube) on the engine exhaust |
| Supervisory control | Wärtsilä SCADA with pages for each unit, fuel, start air, water and heat recovery |

An engine plant gets its flexibility from many small sets: in the SCADA reading above, five of nine engines were idle and available to start when needed.

---

---

## 9. Key Takeaways

- A reciprocating engine plant is a collection of independent engine-generator sets sharing one 11 kV network.
- HFO must be separated, heated and filtered before it can be injected; the fuel system is as important as the engine.
- Two cooling circuits (HT and LT) keep the engine and its oil and charge air within limits.
- Large engines cannot start by themselves; the 30 bar air start system is essential.
- An exhaust gas boiler recovers part of the waste heat, but without a steam turbine the overall efficiency is typically lower than that of a combined cycle plant.
- Stepping up from 11 kV to 132 kV lowers current and transmission loss for the same power.
- The switchyard follows a fixed order of equipment: lightning arrester, disconnect switch, CT, SF6 circuit breaker and PT.
- A CT serves monitoring, measurement and protection; differential protection compares two CT currents and trips on a difference.
- SCADA gives the operator a live view of every unit, and its numbers agree with the basic formulas of three-phase power.
- The SCADA page is a one-line diagram, and per-unit values make the busbar readings independent of the voltage level.
- Busbar voltages stayed within about 1 % of nominal, and generator excitation supplied the reactive power that holds the voltage.
- Breaker ratings must cover both the load current and the fault level, and unsymmetrical faults are analysed with symmetrical components.

---

---

## 10. Conclusion

The visit to the Summit Power plant at Kodda, Gazipur connected the engines, generators, switchgear and control systems studied in the classroom to a working 149 MW plant. Seeing four engines delivering about 72 MW at 50 Hz while the SCADA screen displayed currents that matched hand calculations showed that the theory of three-phase power, synchronous speed, power factor and transformer action applies directly in practice.

An engine plant is simple in its thermal cycle but rich in auxiliary systems such as fuel treatment, cooling circuits, starting air and exhaust heat recovery. The visit gave a clear picture of how flexible, modular generation is built in Bangladesh, and it strengthened our interest in power system analysis, protection and automation.

---

---

## 11. Acknowledgment

Sincere gratitude to **Engr. Md Abul Bashar**, instructor of Power Systems Analysis, for his guidance. We thank the **Department of Electrical and Electronic Engineering (DEEE), IUBAT**, and the **IEEE IUBAT Student Branch** for organizing this industrial visit. We are also grateful to the management and engineers of Summit Power Limited for hosting us, for the safety briefing, and for patiently answering our questions throughout the tour.

<p align="center">
  <img src="images/figure-18.jpg" alt="Group photograph at the end of the visit" width="520"><br>
  <em>Figure 18: Group photograph at the end of the visit</em>
</p>

---

## 12. Glossary

| Term | Meaning |
|---|---|
| HFO | Heavy fuel oil |
| LFO | Light fuel oil |
| HT / LT | High temperature / low temperature (engine cooling circuits) |
| EGB | Exhaust gas boiler; recovers heat from engine exhaust |
| SCADA | Supervisory control and data acquisition |
| MV | Medium voltage (11 kV in this plant) |
| VCB | Vacuum circuit breaker |
| SF6 CB | Sulphur hexafluoride gas circuit breaker |
| DS | Disconnect switch (isolator) |
| CT | Current transformer |
| PT | Potential (voltage) transformer |
| MW | Megawatt, unit of real power |
| MVAr | Megavolt-ampere reactive, unit of reactive power |
| Power factor | Ratio of real power to apparent power (cos φ) |
| Busbar | Common conductor to which generators and feeders connect |
| Rotocap | Valve rotator that turns the engine valve slightly on every lift |
| Yoke | Bridge that lets one rocker arm operate two valves |

---
| One-line diagram | Single-line representation of a three-phase system |
| pu | Per unit |
| Fault level | Short-circuit MVA at a point in the network |

---

## 13. References

1. Visit notes and photographs, Summit Power Limited, Kodda, Gazipur, 9 December 2026.
2. Wärtsilä, "Wärtsilä and Summit sign Bangladesh's biggest ever service agreement" (June 2019), for the Wärtsilä service contract covering the Summit Gazipur plants.
3. Global Energy Monitor, "Summit Gazipur I power station" and "Summit Gazipur II power station", for plant records.
4. Standard textbook relations for three-phase power, synchronous machines and protection (applied in Sections 5 and 6).

---

**Learning • Exploring • Connecting**

---

## Author

<div align="center">

**M. Shoyab Sadik**  
B.Sc. in Electrical and Electronic Engineering, IUBAT  
Founder and CEO, Pico Robotics

[LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE) · [Website](https://picorobotics.shop) · [WhatsApp](https://wa.me/YOUR-WHATSAPP-NUMBER) · [GitHub](https://github.com/shoyabsadik)

*Learning • Exploring • Connecting*

Department of Electrical and Electronic Engineering, IUBAT

</div>
