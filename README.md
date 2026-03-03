# AFM Motor Design Toolkit

Axial Flux Motor (AFM) design toolkit developed by **Matris d.o.o.**

## Vsebina / Contents

```
afm-motor-design/
│
├── motors/                    # Posamezni dizajni motorjev
│   └── matris-11kw/           # Obstoječi 11kW motor (testiranje Mahle 2026)
│       ├── specs.md           # Specifikacije in parametri
│       ├── motorxp-inputs.md  # MotorXP vhodni parametri
│       └── results/           # Simulacijski rezultati (.mat, Excel)
│
├── calculations/              # Analitični izračuni
│   ├── mtpa.py                # MTPA / Id-Iq izračun
│   ├── field_weakening.py     # Field weakening analiza
│   ├── cogging.py             # Cogging torque & zasuk optimizacija
│   └── design_tool.py         # Glavni dizajnerski kalkulator
│
├── tools/                     # Pomožna orodja
│   ├── mat_to_excel.py        # Pretvorba .mat → Aradex Excel format
│   └── efficiency_map.py      # Analiza efficiency map
│
├── docs/                      # Dokumentacija
│   └── design-guide.md        # Vodič za dizajn AFM motorja
│
└── agent/                     # AFM Design Agent
    ├── AGENT.md               # Navodila za agenta
    └── knowledge-base.md      # Baza znanja (formule, materiali, tipični parametri)
```

## Trenutni motorji

| Motor | Moč | RPM | Status |
|-------|-----|-----|--------|
| Matris 11kW | 11 kW | 3000 | ✅ Testiranje Mahle 3.3.2026 |
| Matris 55kW | 55 kW | TBD | 🔄 V razvoju |

## Hitri start

```python
from calculations.design_tool import AFMDesigner

motor = AFMDesigner(
    power_kw=11,
    rpm=3000,
    voltage_dc=650,
    pole_pairs=5
)
motor.calculate()
motor.print_summary()
```

## Kontakt

Matris d.o.o. | [matris.eu](https://matris.eu)
