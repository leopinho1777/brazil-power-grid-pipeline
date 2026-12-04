# ONS Energy Lakehouse

The Brazilian power sector as described by ONS open data: how much electricity is
needed and how it is generated, over time and across the national grid.

## Language

### Grid

**SIN**:
The Sistema Interligado Nacional, Brazil's interconnected power system. Its totals are the sum of its four **Subsystems**.

**Subsystem**:
A division of the **SIN** used by ONS to report **Load** and **Generation**. There are exactly four: N (Norte), NE (Nordeste), S (Sul) and SE (Sudeste/Centro-Oeste), and they do not follow state borders.
_Avoid_: Region, calling the SIN a subsystem

### Energy

**Load**:
The verified electricity requirement of a **Subsystem** over an interval.
_Avoid_: Consumption, demand

**Generation**:
The verified electricity produced over an interval, by a plant or a **Subsystem**.
_Avoid_: Production, output

**Net interchange**:
**Generation** minus **Load** of a **Subsystem**; a positive value means net export.

**MWmed**:
The average power over an interval. Over one hour it equals the energy produced or required in MWh.
_Avoid_: MW

### Generation mix

**Source**:
The category of technology behind **Generation**: hydro, wind, solar, thermal or nuclear.
_Avoid_: Plant type

**Fuel**:
What a plant burns or uses, a finer breakdown than **Source**; biomass is a **Fuel** of thermal plants.

**Renewable share**:
Hydro, wind, solar and biomass **Generation** divided by total **Generation**, never by **Load**.

**MMGD**:
Micro and mini distributed generation, mostly rooftop. Its solar part counts as solar **Generation** and is always distinguishable from the rest.

### Data events

**Revision**:
A republication by ONS of previously published data.
_Avoid_: Correction, update

**Curtailment**:
Wind or solar **Generation** cut by order of ONS.
