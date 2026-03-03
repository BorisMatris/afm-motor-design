# MotorXP-AFM Vhodni Parametri — Matris 11kW

> Ta dokument beleži vse parametre ki jih definiramo v MotorXP pred simulacijo.
> Screenshoti bodo dodani sproti.

## Geometry Editor

### Splošno
| Parameter | Vrednost |
|-----------|----------|
| Machine type | Stator \| Rotor \| Stator |
| Pole pairs | 5 |
| Število utorov | 12 |

### Stator
| Parameter | Vrednost | Enota |
|-----------|----------|-------|
| Outer diameter | TBD | mm |
| Inner diameter | TBD | mm |
| Stator height | TBD | mm |
| Slot type | TBD | — |
| Stator angular displacement | 3° | ° |

### Rotor
| Parameter | Vrednost | Enota |
|-----------|----------|-------|
| Rotor height | TBD | mm |
| Magnet type | TBD | — |
| Magnet segmentacija | 7× radialno | — |
| Pole arc ratio | TBD | — |

## Winding Editor
| Parameter | Vrednost |
|-----------|----------|
| Winding type | TBD |
| Število navojev | TBD |
| Žica | TBD |

## Materiali
| Del | Material |
|-----|---------|
| Stator železo | TBD |
| Magnet | TBD (NdFeB grade?) |
| Navitje | Baker |

## Simulacijske nastavitve

### Magnetostatic FEA
| Parameter | Vrednost |
|-----------|----------|
| Points per cogging | 8 (high accuracy) |
| Max triangle side | 6 mm |
| Air gap layers | 5 |
| Mesh quality | Fine |
| Cylindrical slices | 5 |

### Dynamic D-Q
| Parameter | Vrednost |
|-----------|----------|
| Max RMS current | 20 A |
| Speed | 3000 RPM |
| Time step | 2e-06 s |

---
*Screenshoti in vrednosti bodo dopolnjeni po pregledu MotorXP projekta.*
