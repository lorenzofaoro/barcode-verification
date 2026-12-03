# Linear barcode verification (ISO/IEC 15416)

Print-quality verification of linear barcodes from images, implemented with classical
image processing (no deep learning). Given an image containing a barcode, the system
finds the symbol, rectifies it, measures its geometry, samples 10 scan reflectance
profiles and grades them according to **ISO/IEC 15416**.

Project for the course *Image Processing and Computer Vision M*. Dataset and reference
measurements by Datalogic.

![Results on the whole dataset](results/figures/overview_all_images.jpg)
*Green: bounding box with quiet zone (X above/below, 10X left/right). Cyan: minimum-height
box without digits. Red: the 10 scan lines. Title: overall symbol grade.*

## What it computes

For every image (UPC-A, EAN-13, GS1-128, Code 39, Code 128, Interleaved 2 of 5):

| Step | Output |
|---|---|
| 1 | First and last bar of the symbol |
| 2 | Orientation of the barcode; image rotated so that bars are vertical |
| 3 | X dimension (thinnest bar, px) |
| 4 | Bounding box with quiet zone: vertices and centre |
| 5 | Barcode height = minimum bar height |
| 6 | 10 evenly spaced scan lines in the box without text |
| 7 | Per scan line: number of edges, **Rmin, Symbol Contrast, ECmin, Modulation, Defects** and their A-F grades |
| 8 | Overall symbol grade |
| 9 | Excel/CSV report, including the bar/space sequence in X units |
| opt. | Behaviour of all parameters under Gaussian noise |

## Pipeline

```
image -> structure-tensor score (Harris M, normalised gradients) -> Otsu -> opening -> labelling
      -> blob orientation -> rotation (bilinear, backward mapping)
      -> column profile -> first/last bar -> X dimension -> bounding box -> height -> 10 scan lines
      -> per scan line: GT = Rmin + SC/2, edges, EC, MOD, ERN -> grades -> overall grade
```

Each step and every interpretation choice (X dimension, quiet-zone intrusions, ERN,
measuring aperture) is explained, with references to the lecture slides, in
[`docs/method.md`](docs/method.md). The notebook
[`notebooks/barcode_verification.ipynb`](notebooks/barcode_verification.ipynb) walks
through all the steps with figures.

![Scan reflectance profile](results/figures/profile_UPC17.png)

## Results

Validation against the Datalogic TestChart (one value per symbol, compared with the mean
of the 10 scan lines):

| Parameter | Images | Same grade as reference | Mean abs. error | Correlation |
|---|---|---|---|---|
| Symbol Contrast | 52 | **52 / 52** | 3.2 | 0.96 |
| Modulation | 52 | **45 / 52** | 10.1 | 0.96 |
| Defects | 49 | **41 / 49** | 2.7 | 0.97 |

![Validation](results/figures/validation_testchart.png)

Modulation is about 10 points lower than the reference on every image: optical blur
lowers the edge contrast of the narrowest elements. The full per-image comparison is in
`results/validation.csv` and in the *Validation* sheet of the Excel file; the discussion
is in [`docs/method.md`](docs/method.md#validation-validationpy).

### Sensitivity to noise (optional part)

![Noise study](results/figures/noise_study_UPC01.png)

Adding zero-mean Gaussian noise to UPC#01 *increases* Symbol Contrast (Rmax and Rmin are
extreme values and move outward), makes Defects grow almost linearly with sigma (it is
the first parameter to lower the grade) and lowers Modulation; above sigma ~ 30 grey levels
spurious edges appear and the symbol fails.

## Repository layout

```
src/barcode_verifier/
    localization.py   steps 1-2: structure-tensor score, blob, orientation, rotation
    geometry.py       steps 1, 3-6: bars, X dimension, bounding box, height, scan lines
    iso15416.py       steps 7-8: ISO parameters, grades, overall grade
    pipeline.py       verify(image) -> VerificationResult
    report.py         step 9: Excel / CSV output
    validation.py     comparison with the TestChart
    noise.py          optional noise study
    visualize.py      figures
scripts/
    run_verification.py   process a folder of images
    noise_study.py        optional part
notebooks/barcode_verification.ipynb   step-by-step walkthrough (executed)
data/reference/testchart.csv            TestChart values, normalised and mapped to file names
results/                                Excel/CSV output, figures, annotated images
docs/method.md                          method, design choices, validation, limitations
tests/                                  unit tests and a synthetic end-to-end test
```

## Usage

```bash
git clone https://github.com/<your-user>/barcode-verification.git
cd barcode-verification
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

# put the dataset images in data/images/ (see data/README.md), then:
python scripts/run_verification.py --images data/images --out results
python scripts/noise_study.py --image data/images/UPC01.jpg --out results
pytest
```

From Python:

```python
from barcode_verifier import verify

r = verify("data/images/UPC01.jpg")
print(r.overall_letter, r.overall_numeric)          # A 4.0
print(r.geom.x_dim, r.geom.height, r.loc.angle_deg)
for s in r.scans:
    print(s.n_edges, s.sc, s.ecmin, s.mod, s.defects, s.letter)
```

Options: `--aperture` (measuring aperture diameter as a fraction of X, default 0.3; 0 = raw
pixels).

## Requirements

Python >= 3.9, NumPy, OpenCV, pandas, Matplotlib, openpyxl (see `requirements.txt`).

## License

Code released under the MIT License. The dataset images and the TestChart belong to
Datalogic and are not covered by this license.
