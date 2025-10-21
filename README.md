# Study of Power in High-Speed Optical Networks

## Project Summary
This project provides MATLAB-based simulations for analyzing **power and rise-time budgets** in high-speed optical networks. The simulations allow engineers and investors to evaluate system components, signal attenuation, and reconstruction to achieve optimal optical communication performance.

Key features:
- Signal attenuation and reconstruction
- Run Length Encoding (RLE) for audio signals
- Emission and absorption calculations for Erbium-doped fibers
- Mode overlap calculations in optical fibers
- Visualization of received power versus distance

## Project Structure

```
Study_Power_HighSpeed_Optical_Networks/
│
├─ README.md
├─ code/
│   ├─ audioCompressionRLE.m.m
│   ├─ audioCompressionRLE_withImage.m
│   ├─ calculateFiberOverlap.m
│   ├─ getEmissionAbsorption.m
│   ├─ importCSVData.m
│   ├─ interpolatePoint.m
│   ├─ nmToGHzBandwidth.m
│   └─ optical_FiberParameters.m
│
├─ Data/
│   ├─ AB_PAPER.csv
│   ├─ Default_Dataset.csv
│   └─ EM_PAPER.csv
│
├─ Reports/
│   ├─ ARTICLE_POWER_CHEK.mlx
│   └─ ARTICLE_VOL_1.mlx
│
└─ images/
    └─ received_power_vs_distance.png
```

## How to Run
1. Open MATLAB.
2. Navigate to the `code/` folder.
3. Ensure the CSV files in `Data/` are accessible.
4. Run the MATLAB scripts as needed.

## Visualization
The `images/received_power_vs_distance.png` shows the **received power (P in dBm) versus distance (L) from the transmitter**.

## Requirements
- MATLAB R2023a or later
- Signal Processing Toolbox (if used)
