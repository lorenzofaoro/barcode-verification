# Dataset

The notebook reads the 52 `.jpg` images of the Datalogic dataset from this folder.
The images belong to Datalogic and are provided with the course
*Image Processing and Computer Vision M*: they are not included in this repository.

Expected files (one image per symbol, file names as distributed with the course):

| Group | Images | Symbology |
|---|---|---|
| `UPC01`, `UPC03` ... `UPC32` | 31 | UPC-A: master and five series that degrade one parameter at a time |
| `EAN-UPC-*` | 5 | EAN-13 and UPC-A: master, Contrast, Defects, Decodability |
| `EAN128-*` | 4 | GS1-128: master, Contrast, Defects, Low Decodability |
| `I25-*` | 4 | Interleaved 2 of 5: master, Contrast, Defects, Low Decodability |
| `C39_*` | 4 | Code 39, X = 4.4 and 7.5 mil, good (UP) and poor (LOW) print |
| `C128_*` | 4 | Code 128, X = 4.4 and 7.5 mil, good (UP) and poor (LOW) print |

To keep the images somewhere else, change `DATA_DIR` in the setup cell of the notebook.
