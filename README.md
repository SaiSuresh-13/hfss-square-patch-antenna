# Square microstrip patch antenna | Ansys HFSS

Our B.Tech team at Raghu Institute of Technology studied patch antennas for a **3.5 GHz design target**. This archive contains the editable `sqr` design behind the square patch frequency plots in our May 2023 report.

[Download the HFSS model](Square.aedt) · [Frequency data](response.csv) · [Original solver records](solver-records.zip)

## Input matching

![Original HFSS S11 sweep from 1 to 6 GHz](s11.jpg)

| Frequency | S₁₁ | VSWR (ratio) | Source |
|---|---:|---:|---|
| 3.1429 GHz | −21.64 dB | 1.18 | Lowest S₁₁ on the 50-point sweep |
| 3.5000 GHz | −1.19 dB | 14.61 | Final adaptive pass and direct sweep sample |

The deepest sampled dip occurs below the target frequency. [Figure 7.15](vswr.jpg) plots VSWR in dB. The [CSV](response.csv) includes both the ratio and the dB scale, with separate rows for the interpolated sweep and its 13 basis samples.

## Gain and radiation

![Original HFSS gain sweep at theta and phi zero](gain.jpg)

The gain marker at 3.5002 GHz reads 7.0206 dBi at θ = φ = 0°. This directional gain differs from realized gain, which includes mismatch loss.

[2D radiation plot](radiation-2d.jpg) · [1 GHz angular data](radiation-cut-1GHz.csv) · [3D gain plot](radiation-3d.jpg) · [Antenna parameters at 3.55102 GHz](parameters-3.55102GHz.txt)

The 2D plot specifies 1 GHz and φ = 0°. The 3D image has no frequency label. Its displayed gain range agrees with the 1 GHz cache. The parameter export records 3.55102 GHz.

## Model and provenance

Open [Square.aedt](Square.aedt) in Ansys Electronics Desktop and select `sqr → Setup1`. The archived substrate is Duroid, 58 × 58 × 4.3 mm. The report describes 49 × 49 mm FR4 and shows another design, `sqr Duroid`, in Figure 7.16. The gain, S₁₁ and VSWR traces in Figures 7.13–7.15 agree with this model’s archived sweep.

The HFSS model and design instance are unchanged within a single-design copy of the original project. The five JPGs are original graph exports. The ZIP contains archived HFSS solution records and report caches for analysis, not a complete AEDT results directory. The CSVs were derived from those records. The extracted project passed structural checks and has not been reopened or solved again in HFSS.

## Related publication

[Miniaturized Microstrip Patch Antennae for 5G Applications](https://jespublication.com/upload/2023-V14I5040.pdf), *Journal of Engineering Sciences*, May 2023.

M. S. S. S. Srinivas, CH Hemanth Kumar, CH Latha, CH Sai Suresh, B Brahmaiah and B Lakshmi Ganesh.
