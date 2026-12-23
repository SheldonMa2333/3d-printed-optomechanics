# 002 · Drop-in FC fiber adapter holders

[Project home](../../README.md) · [简体中文](README.zh-CN.md) · [License](../../LICENSE)

Bolt the holder to an optical table and lower a square-flange Seikoh Giken FC adapter into the open slot. To swap a fiber connector, lift the adapter out, change the connection and drop it back in. The base stays in place, keeping the table organized. The dual holder lets you lift either adapter independently.

> [!IMPORTANT]
> **Check the flange before printing.** FC adapter dimensions vary by manufacturer. Compare the central square flange with the Seikoh Giken reference size of **15 × 15 × 4 mm** (length × width × thickness). We recommend a stiff filament such as **PETG-CF**.

| Single holder | Dual holder | Optical table setup |
|:---:|:---:|:---:|
| ![FC adapter with a fiber connected](docs/single.jpg) | ![One adapter seated beside an empty slot](docs/dual.jpg) | ![FC holders mounted on an optical table](docs/routing.jpg) |

| Model | Overall size (mm) | Print | Modify |
|---|---|---|---|
| Single | 25 × 20 × 18 | [STL](single/fc-holder-single.stl) | [STEP](single/fc-holder-single.step) |
| Dual | 25 × 39.2 × 18 | [STL](dual/fc-holder-dual.stl) | [STEP](dual/fc-holder-dual.step) |

## Check the fit

Measure both edges of the central square plate and its thickness along the optical axis. Exclude the threaded barrels and dust caps. Figure 2 in both Seikoh Giken drawings shows a 15 mm square flange with a reference thickness of 4 mm.

Manufacturer drawings (PDF page 9, Figure 2) · [SAA-4 (FC/PC)](https://www.seikoh-giken.co.jp/en/products/pdf/adapter/fc/S04-H018-04E%28SAA-4%29.pdf#page=9) · [SNA-1 (FC/APC)](https://www.seikoh-giken.co.jp/en/products/pdf/adapter/fc/S04-H019-01E%28SNA-1%29.pdf#page=9)

Each slot is **15.2 mm wide**, **4.2 mm across the flange thickness** and **7.6 mm deep**. This leaves 0.2 mm total nominal clearance in each of the first two directions. Print tolerances affect the fit. Check barrel and connector clearance on other adapter models as well.

## Print and install

1. Import the STL in millimetres at 100% scale. The base faces down and the slots open upward. Test the single holder first.
2. Lower the flange into the slot and check that it lifts out freely. If the fit is tight, adjust the slot in the STEP file while keeping the mounting hole unchanged.
3. Secure the base with a screw matching your table thread. Both models have one Ø6.6 mm through hole with a Ø11 mm counterbore 5 mm deep. The dual slots are 19.2 mm apart on centre.
4. Allow enough slack to lift the adapter. Hold the adapter body when changing connections to avoid pulling on the fiber.

The models, photos and text are shared under [CC BY-NC-SA 4.0](../../LICENSE). The linked manufacturer drawings belong to their respective rights holders.
