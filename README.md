# Square microstrip patch antenna for 5G

An editable **Ansys HFSS** design from our B.Tech project at Raghu Institute of Technology. We compared rectangular, circular and square patches for a 3.5 GHz design target. This repository contains the square Duroid design shown in Figure 7.16 of our May 2023 project report.

![Original HFSS geometry and radiation overlay for sqr Duroid, Figure 7.16](hfss-duroid.jpg)

## What the simulation shows

The target was **3.5 GHz**. The saved response shows a stronger match near **3.04 GHz**. The two rows below come from different stages of the same HFSS setup.

| Frequency | S11 | VSWR | Source |
|---|---:|---:|---|
| 3.0408 GHz | −16.45 dB | 1.35 | Lowest point on the 50-point interpolated grid |
| 3.5000 GHz | −0.95 dB | 18.35 | Final adaptive pass and sweep basis sample |

![S11 and VSWR from 1 to 6 GHz](port-response.png)

HFSS met the adaptive convergence target on pass 5 (maximum ΔS of 0.01972 against 0.02). The high VSWR at 3.5 GHz still indicates poor input matching. The grid minimum is approximate because HFSS interpolated the sweep from 11 basis samples.

## Radiation pattern at 3.5 GHz

The archived angular grid gives a peak sampled total gain of **6.79 dBi** near the positive z-axis. HFSS GainTotal uses accepted power, so this value excludes the input mismatch loss. The polar cuts show the two principal planes.

![Two principal-plane cuts and 3D total gain at 3.5 GHz](radiation-pattern.png)

## Model and data

Download [SQUARE_.aedt](SQUARE_.aedt) and open it in Ansys Electronics Desktop. Select `sqr Duroid` → `Setup1` to inspect the Driven Modal analysis. The 29 × 29 mm patch sits on a 58 × 58 × 4.3 mm Duroid substrate with a 3 mm feed and a 50 Ω port.

- [Port response CSV](port-response.csv) includes complex S11, S11 in dB and VSWR. The source column distinguishes the report grid, basis samples and final adaptive solution.
- [Gain CSV](gain-3p5GHz.csv) contains the archived 181 × 181 angular grid at 2° spacing. Signed theta and phi preserve the HFSS sampling convention.
- [Solver records](solver-records.zip) include five adaptive passes, the final adaptive solution, the sweep and convergence data. These are selected original records, not a complete HFSS results directory.

### Archive notes

The plots were regenerated from the original HFSS report cache for design 1, solution version 836. The two angular data layouts agreed after transposition. The cached VSWR agreed with the values calculated from complex S11. The screenshot is from the project report. No new solve or physical measurement was performed.

The extracted model and design instance match the original project data byte for byte. The single-design project passed structural checks and has yet to be reopened in HFSS. The report also discusses a 49 × 49 mm FR4 board and plots labelled `sqr`. Those results are excluded here.

## Related publication

[Miniaturized Microstrip Patch Antennae for 5G Applications](https://jespublication.com/upload/2023-V14I5040.pdf), *Journal of Engineering Sciences*, May 2023.

M. S. S. S. Srinivas, CH Hemanth Kumar, CH Latha, CH Sai Suresh, B Brahmaiah and B Lakshmi Ganesh.
