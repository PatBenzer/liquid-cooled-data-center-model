# Liquid-Cooled Data Center Model

A Revit model of a high-density GPU data hall that compares three closed-loop liquid cooling layouts using the same racks, rooms, and central plant.

**Why it matters:** the model assumes about 60 kW per rack, which is more heat than room air alone can practically remove. Coolant has to pick up the heat at the chip, and the main design question is where that heat goes next.

## The three configurations

| | Approach | How heat leaves the rack loop |
|---|---|---|
| **A** | AWS-style | In-row fan-coils move heat from the coolant to the hot-aisle air |
| **B** | Microsoft-style | Coolant distribution units (CDUs) transfer heat to facility water through a plate heat exchanger |
| **C** | Google Brazos-style | A rack-mounted sidecar moves heat from the coolant to the contained hot aisle |

The layouts are my interpretation of publicly available articles. They are not based on any company's internal designs.

```mermaid
flowchart LR
    GPU["GPU cold plates"] --> M["Rack manifolds"]
    M --> A["A: In-row fan-coil"]
    M --> B["B: CDU"]
    M --> C["C: Rack sidecar"]
    A --> H["Hot aisle"]
    C --> H
    H --> R["CRAH units"]
    R --> F["Facility water loop"]
    B --> F
    F --> CH["Air-cooled chillers"]
```

## Two separate loops

- **IT coolant loop:** cold plates, manifolds, quick disconnects, and the heat exchanger for each configuration. It is kept small and filtered because the cold plate channels clog easily.
- **Facility water loop:** chillers, plant pumps, CRAH units, and the CDUs in Configuration B. The chillers are air-cooled, so the plant does not rely on cooling tower evaporation.

## Pipe sizing check

Using Q = m · cp · ΔT with a 10 K temperature rise and a 2 m/s velocity limit:

| Pipe | Heat load | Flow | Size | Velocity |
|---|---|---|---|---|
| Single rack | 60 kW | 1.4 kg/s | DN50 | 0.67 m/s |
| Row of 8 racks | 480 kW | 11.5 kg/s | DN100 | 1.40 m/s |

## What's in the model

- Data hall with hot-aisle containment, plus mechanical, electrical, battery, and staging rooms
- N+1 chillers, plant pumps, expansion tanks, strainers, valves, and instruments
- Power path from utility transformer and standby generator through the main switchboard, UPS, and busway to the racks
- Separate 3D views and filters for each configuration

## How it was built

Built in Autodesk Revit 2026 with AI assistance, including a Python-based pyRevit extension that automates placing the equipment and piping.

## Limitations

This is a learning project, not a construction design. Equipment ratings are representative values and have not been verified with vendors.
