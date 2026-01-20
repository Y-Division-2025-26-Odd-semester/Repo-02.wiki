1. FORMULAE USED 

Embodied Energy (EE) is calculated using:

Embodied Energy (MJ)
=
∑
(
Mass of component (kg)
×
Energy intensity (MJ/kg)
)
Embodied Energy (MJ)=∑(Mass of component (kg)×Energy intensity (MJ/kg))

For electrical components (PCB-based):

EE
=
Estimated EE per unit (MJ)
EE=Estimated EE per unit (MJ)

### Bill of Materials and Embodied Energy Calculation

| Sl. No | Component                     | Quantity | Material Composition     | Approx. Mass (kg) | Energy Intensity (MJ/kg) | Embodied Energy (MJ) |
|------|-------------------------------|----------|--------------------------|-------------------|--------------------------|----------------------|
| 1    | ESP32 Development Board        | 1        | PCB + Silicon            | —                 | —                        | 15.0                 |
| 2    | Relay Module (2-Channel)       | 1        | PCB + Copper             | —                 | —                        | 5.0                  |
| 3    | Ultrasonic Sensor (HC-SR04)    | 1        | PCB + Plastic            | —                 | —                        | 3.0                  |
| 4    | DC Motor (12V)                 | 1        | Steel + Copper           | 0.45              | 70                       | 31.5                 |
| 5    | DC Motor (5V)                  | 1        | Steel + Copper           | 0.25              | 70                       | 17.5                 |
| 6    | Chain and Sprocket Mechanism   | 1        | Steel                    | 0.80              | 25                       | 20.0                 |
| 7    | Shaft and Bearings             | 2        | Steel                    | 0.40              | 25                       | 10.0                 |
| 8    | Base Frame                     | 1        | Acrylic                  | 0.60              | 90                       | 54.0                 |
| 9    | Nuts, Bolts and Fasteners      | —        | Steel                    | 0.15              | 25                       | 3.75                 |
|      | **Total Embodied Energy**      |          |                          |                   |                          | **159.75 MJ**        |

Total Embodied Energy
Total EE
=
159.75
 MJ (≈ 160 MJ)
Total EE=159.75 MJ (≈ 160 MJ)
	​
### Alternative Materials and Embodied Energy Reduction

| Component               | Existing Material | Alternative Material | Reduction in Embodied Energy |
|------------------------|------------------|----------------------|------------------------------|
| Base Frame              | Acrylic          | Bamboo / Plywood     | ~40%                         |
| Chain Drive System      | Steel            | Nylon Belt Drive     | ~30%                         |
| Fasteners               | Steel            | Aluminum             | ~20%                         |
Recalculated Embodied Energy (Approx.)
Reduced EE
≈
110
 MJ
Reduced EE≈110 MJ

4. EXCEL SHEET REFERENCE 

Embodied energy values are referenced from:

CES EduPack material database

Engineering Design – Ashby (Material & Energy Charts)

Standard academic approximations for PCB-based electronics

The proposed Agri bot has a total embodied energy of approximately 160 MJ, which can be reduced to 110 MJ by adopting alternative lightweight and eco-friendly materials, thereby improving sustainability.