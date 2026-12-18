# Linear barcode verification (ISO/IEC 15416)

Print-quality verification of linear barcodes from images, implemented with classical
image processing (no deep learning). Given an image containing a barcode, the system
finds the symbol, rectifies it, measures its geometry, samples 10 scan reflectance
profiles and grades them according to **ISO/IEC 15416**.

Project for the course *Image Processing and Computer Vision M*.
Dataset and reference measurements by Datalogic.

All the work is in one executed Jupyter notebook,
[`notebooks/barcode_verification.ipynb`](notebooks/barcode_verification.ipynb)
(text and comments in Italian). It explains every step and every interpretation choice,
with references to the lecture slides and to the AIM *Layman's Guide to Bar Code Print
Quality Documents* (guide-barcode).

> The figures that show the Datalogic images have been removed from the notebook,
> because the dataset is not redistributed. Run the notebook with the dataset to see them.

## What it computes

For every image of the dataset (UPC-A, EAN-13, GS1-128, Code 39, Code 128,
Interleaved 2 of 5) the notebook implements the nine steps of the project specification:

| Step | Output | Notebook section |
|---|---|---|
| 1 | Localisation of the symbol, first and last bar | 1, 3 |
| 2 | Orientation; image rotated so that the bars are vertical | 2 |
| 3 | X dimension (thinnest bar, px, sub-pixel) | 5 |
| 4 | Bounding box with quiet zone: vertices and centre in the original image | 7 |
| 5 | Barcode height = minimum bar height | 6 |
| 6 | 10 evenly spaced scan lines in the box without digits | 8 |
| 7 | Per scan line: number of edges, **Rmin, Symbol Contrast, ECmin, Modulation, Defects** and their A-F grades | 11, 12 |
| 8 | Overall symbol grade | 13 |
| 9 | Excel output file, including the bar/space sequence in X units | 16 |
| opt. | Behaviour of the parameters under Gaussian noise | Part 4 |

Decode and Decodability are not computed, as the specification requires (grade A).

## Pipeline

```
image -> Gaussian smoothing + Sobel -> structure tensor (Harris M) -> bar score
      -> Otsu -> morphological opening -> labelling -> blob + minimum enclosing rectangle
      -> orientation from the summed tensor -> rotation (bilinear, backward mapping)
      -> column profile (75th percentile) -> first/last bar
      -> sub-pixel bar edges -> X dimension -> height -> bounding box -> 10 scan lines
      -> per scan line: R = 100 I/255, GT = Rmin + SC/2, edges, EC, MOD, ERN -> grades
      -> mean of the 10 scan-line grades -> overall grade
```

Main design choices (all discussed in the notebook):

- **X dimension**: median width of the narrow bars instead of the literal minimum, which
  a single defect or a deliberately thinned bar can halve (`I25-DEFECTS`, `C39_*LOW`).
  The literal minimum is also reported.
- **Quiet-zone notches**: in five master images the reference notches of the test chart
  fall inside the 10X quiet zone. For the parameters the quiet zone stops one X before
  them; the output file reports the quiet zone actually used.
- **Element non-uniformity (ERN)**: highest internal local peak minus lowest valley of the
  element, so that the edge transitions are not counted as defects.
- **Measuring aperture**: simulated as a disc filter and compared with the TestChart;
  raw pixels (aperture 0) give the best agreement and are used.

## Results

Overall grades on the 52 images: **24 A, 8 B, 7 C, 10 D, 3 F**. Localisation succeeds
on all 52 images (residual tilt after rotation: mean 0.02 deg, max 0.11 deg), and the
number of edges per scan line matches the bars found on all 52.

### Validation against the Datalogic TestChart

One value per symbol (mean of the 10 scan lines) compared with the verifier values:

| Parameter | Images | Same grade as reference | Mean error | Mean abs. error |
|---|---|---|---|---|
| Symbol Contrast | 52 | **52 / 52** | +1.7 | 3.3 |
| Modulation | 52 | **44 / 52** | -10.6 | 10.8 |
| Defects | 49 | **42 / 49** | +3.1 | 4.6 |

![Validation against the TestChart](results/figures/validation_testchart.jpg)

Modulation is about 10 points lower than the reference on every image: ECmin falls on
the narrow spaces (5-6 px wide), which do not reach full white because of optical blur
and ink spread. Since Modulation is a ratio of reflectance differences, no grey-level
calibration can fix it. Where the TestChart gives Defects = 0 the system still measures
4-8 points of acquisition noise.

![Scan reflectance profiles with the measured parameters](results/figures/scan_profiles_parameters.jpg)
*Scan reflectance profiles of UPC06, UPC17 and the UPC-A master: threshold GT, minimum
edge contrast (orange) and least uniform element (red). Grey: quiet-zone notches excluded.*

### Sensitivity to noise (optional part)

![Noise study](results/figures/noise_study_UPC01.jpg)

Zero-mean Gaussian noise added to UPC01 (*Master Perfect*), 5 repetitions per sigma,
on raw pixels and with a 0.5X aperture:

- **Symbol Contrast increases**: Rmax and Rmin are extreme values and move outward.
- **Defects grows** almost linearly with sigma and **Modulation drops**; both leave
  grade A at sigma = 10 and the overall grade falls by about one point every 5 grey levels.
- From sigma = 30 spurious edges appear inside the narrow elements.
- Geometry (orientation, X dimension) is stable up to sigma = 50.
- A 0.5X aperture averages the noise: the grade stays at B up to sigma = 20, against
  sigma ~ 10 on raw pixels.

## Output file

[`results/risultati_verifica.xlsx`](results/risultati_verifica.xlsx), produced by the
notebook on the whole dataset:

| Sheet | One row per | Content |
|---|---|---|
| `Riepilogo` | image | overall grade and mean; X dimension (also the literal minimum); height; orientation; the 4 vertices and the centre of the bounding box; edges per scan line; quiet zone used; bar/space sequence in X units |
| `Scanline` | image and scan line | row, number of edges, values and grades of all parameters, scan-line grade |
| `Sequenze` | image and scan line | bar/space sequence of the single scan line |

## Repository layout

```
notebooks/
    barcode_verification.ipynb   the whole project, executed (Italian)
    dataset/README.md            where to put the Datalogic images (not included)
results/
    risultati_verifica.xlsx      output file (step 9) on the 52 images
    figures/                     plots taken from the notebook
requirements.txt
LICENSE
```

## Usage

```bash
git clone https://github.com/lorenzofaoro/barcode-verification.git
cd barcode-verification
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# copy the 52 dataset images into notebooks/dataset/ (see notebooks/dataset/README.md)
jupyter notebook notebooks/barcode_verification.ipynb
```

Run all cells: the notebook processes the whole dataset and writes
`risultati_verifica.xlsx` next to itself. The algorithm parameters (`SIGMA`, `WIN`,
`GAP_K`, `ALTEZZA_MIN`, `APERTURA`) are at the top of the notebook and in the sections
that use them.

## Requirements

Python >= 3.9, NumPy, OpenCV, pandas, Matplotlib, openpyxl, Jupyter
(see `requirements.txt`).

## License

Code released under the MIT License. The dataset images and the TestChart belong to
Datalogic and are not covered by this license; they are not included in this repository.
