# Marvel Fusion challenge: verified designs

Compression of a solid cryogenic DT sphere with a Be ablator, simulated with MULTI-IFE (m150304, 1D).
Score: ρR = 3M(R)/(4πR²) for the sphere holding at least 50% of the DT, maximised over R and time.

| File | Wavelength | Laser energy | ρR at jury settings (g/cm²) | ρR per MJ |
|---|---|---|---|---|
| `design_351nm_v7.input` | 351 nm | 1.0 MJ | **0.820** | 0.82 |
| `design_527nm_v1.input` | 527 nm | 1.5 MJ | **0.567** | 0.38 |
| `design_1053nm_v2.input` | 1053 nm | 2.0 MJ | **0.260** | 0.13 |

## Designs

| Wavelength | DT ball radius | Be shell | Peak power |
|---|---|---|---|
| 351 nm | 0.96 mm | 134 µm | 242 TW |
| 527 nm | 1.31 mm | 156 µm | 191 TW |
| 1053 nm | 2.35 mm | 387 µm | 162 TW |

Laser pulses (all end before 15 ns):

- 351 nm: a short 79 TW picket, a low 17–20 TW foot until about 10 ns, then a ramp to 242 TW.
- 527 nm: no picket; a flat 75–79 TW foot until about 10 ns, then a ramp to 191 TW.
- 1053 nm: a 102 TW picket, a short 75 TW foot, then a long plateau at about 160 TW from 4 ns.

## How the scores were checked

Every file was re-run with the jury's settings before submission:

- unmodified MULTI-IFE m150304, 1D
- 400 DT cells, ablator cells ≤ 0.15 µm
- 100 ns simulated
- laser energy calibrated to the value MULTI itself reports (1.0 / 1.5 / 2.0 MJ)

All designs also respect: peak power ≤ 330 TW, pulse within 0–15 ns, no CH or HDC ablator,
and I·λ² ≤ 2×10¹⁴ W·µm²/cm² (to stay clear of laser–plasma instabilities that 1D MULTI does not model).

## Which wavelength is most efficient?

351 nm, by a wide margin. More energy at a longer wavelength does not pay off: 2.0 MJ at 1053 nm
compresses less than a third as much as 1.0 MJ at 351 nm. Longer wavelengths are absorbed further
out in the plasma (critical density ∝ 1/λ²), the I·λ² limit forces lower intensity, and with a
330 TW cap and a 15 ns window extra energy only buys a longer, weaker push.
