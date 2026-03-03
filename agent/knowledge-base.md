# AFM Design Agent — Knowledge Base

## Analitične formule za Axial Flux PMSM

### Osnovna razmerja

```
# Navor
T = p * ψ_PM * Iq + p * (Ld - Lq) * Id * Iq

# MTPA (površinski PMSM, Ld ≈ Lq):
Id = 0, Iq = T / (p * ψ_PM)

# Back-EMF konstanta
Ke = p * ψ_PM  [V·s/rad, fazna]

# Kogging torque perioda
T_cogging = 360° / LCM(Ns, Np)  [mehanski]

# Optimalni zasuk dual-statorja
θ_opt = T_cogging / 2
```

### Split ratio optimizacija
```
# Optimalni ratio inner/outer diameter za max power density
λ_opt = 1/√3 ≈ 0.577

# Izhodna moč
P = η * π²/120 * Bav * Ac * (1-λ²)(1+λ)/2 * D³_out * n
kjer:
  Bav = povprečna magnetna gostota v air gap [T]
  Ac  = electric loading [A/m]
  λ   = Di/Do (split ratio)
  n   = RPM
```

### Field Weakening
```
# Napetostna omejitev
Vs_max = Vdc / √3  [SVPWM]

# Bazna hitrost (kjer nastopi FW)
ω_base = Vs_max / √((ψ_PM + Ld*Id)² + (Lq*Iq)²)

# Id pri FW
iterativno: zmanjšuj Id dokler Vs(Id,Iq) ≤ Vs_max
```

## Tipični parametri AFM motorjev

### Magnetne gostote
| Del | Tipično [T] |
|-----|-------------|
| Air gap | 0.7 – 1.0 |
| Stator zob | 1.5 – 1.8 |
| Stator yoke | 1.2 – 1.5 |
| Rotor yoke | 1.2 – 1.5 |

### Materiali

#### Magneti (NdFeB)
| Grade | Br [T] | Hc [kA/m] | Max temp |
|-------|--------|-----------|---------|
| N35 | 1.17 | 875 | 80°C |
| N42 | 1.32 | 980 | 80°C |
| N45 | 1.37 | 1000 | 80°C |
| N42SH | 1.32 | 1000 | 150°C |
| N42UH | 1.32 | 1100 | 180°C |

#### Električno jeklo
| Material | Izgube W/kg @ 1T,50Hz | Bs [T] |
|----------|----------------------|--------|
| M270-35A | 2.7 | 1.9 |
| M235-35A | 2.35 | 1.9 |
| NO20 | 1.5 | 1.85 |

### Slot/Pole kombinacije za AFM
| Poli | Utori | LCM | Cogging T° | Opt. zasuk |
|------|-------|-----|------------|------------|
| 8 | 9 | 72 | 5.0° | 2.5° |
| 10 | 12 | 60 | 6.0° | **3.0°** ← Matris |
| 12 | 9 | 36 | 10.0° | 5.0° |
| 16 | 18 | 144 | 2.5° | 1.25° |

## Matris 11kW — referenčni motor
```python
MATRIS_11KW = {
    "p": 5,           # pole pairs
    "Ns": 12,         # število utorov
    "psi_PM": 0.28405,# Wb
    "Ld": 2.74545e-3, # H
    "Lq": 2.72425e-3, # H
    "I_nom": 20.0,    # A RMS
    "I_max": 25.46,   # A RMS
    "T_nom": 36.16,   # Nm
    "RPM_max": 3000,
    "Vdc": 650,       # V
    "eta": 98.4,      # %
    "stator_displacement": 3.0,  # °
    "magnet_segments": 7,
    "torque_ripple": 1.93,  # % @ 3°
}
```
