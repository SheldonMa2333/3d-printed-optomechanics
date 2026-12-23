# 001 · Magnetic cable clips for optical tables

← [3D-Printed Optomechanics](../../README.md) · [简体中文](README.zh-CN.md) · [Standard](standard/standard.stl) · [Large](large/large.stl) · [CC BY-NC-SA 4.0](../../LICENSE)

Keep patch cords and signal cables clear of the working area on a magnetic optical table. Two recessed magnets hold each clip over the cable. Lift the clip to change the route without threading a connector through a closed loop or using a tapped hole.

> [!IMPORTANT]
> **Use only on optical tables with a magnetic steel surface.** The magnets will not hold on aluminum tables. Test the surface with a magnet before printing.

- **Small (standard)** fits 0.9 mm diameter loose-tube optical fibers and thin cables.
- **Large** fits a range of power cords. Allow clearance in the channel to avoid pinching the cable.

**Magnets** — We recommend two neodymium (NdFeB) disc magnets per clip. Use **9406 adhesive** to bond them into the underside pockets. Choose **5 mm diameter × 3 mm thick** magnets for the small clip and **8 mm diameter × 4 mm thick** magnets for the large clip.

**Material** — We recommend **PETG**. **PLA** is also suitable for temporary use. The clips in the photos were printed in **PETG-CF**.

| Cable routing | Underside |
|:---:|:---:|
| ![Clip over two cables on a tapped table](docs/routing.jpg) | ![Disc magnets on either side of the channel](docs/magnets.jpg) |

![Underside CAD views at the same scale. The standard clip is teal and the large clip is amber. Each has an open channel between two magnet pockets.](docs/overview.png)

## Choose a size

Dimensions in millimetres, rounded from the CAD models. The underside faces up in the illustration.

| Model | Body Ø × height | Channel width × depth | Two magnet pockets, each Ø × depth | Pocket centre spacing |
|---|---:|---:|---:|---:|
| Standard | 22.00 × 12.70 | 6.37 × 6.60 | 5.10 × 3.20 | 14.00 |
| Large | 34.98 × 16.38 | 10.13 × 8.52 | 8.11 × 4.13 | 22.26 |

| Size | Print | Exchange CAD |
|---|---|---|
| Standard | [STL](standard/standard.stl) | [STEP](standard/standard.step) |
| Large | [STL](large/large.stl) | [STEP](large/large.step) |

## Build and fit

1. Check that a magnet sticks to your work surface. Measure the cable jacket and leave clearance in both channel dimensions.
2. Import the STL in millimetres at 100%. For a first test, put the flat circular top on the print bed with the channel and pockets facing up. Inspect the sliced layers before printing.
3. Print one sample. Test-fit the two magnets specified above before gluing them in. Allow for print tolerance and adhesive. Secure both magnets flush with or slightly below the contact surface.
4. Check fit on a spare cable. The clip should sit flat without pressing on the jacket. For optical fibers, follow the cable maker’s minimum bend radius.

The table gives pocket dimensions. Use the magnet sizes listed above when ordering. Fit and holding force depend on print tolerances, magnets and the table surface.

## Share a build

In a [GitHub issue](https://github.com/SheldonMa2333/3d-printed-optomechanics/issues), include the size, material, measured pocket diameter, magnet dimensions and a photo of the fit. Please remove identifying details from lab photos.

## License

The models, illustrations and documentation are shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Credit the creator and project, link the source and license, and indicate changes. Use is limited to noncommercial purposes. Share adaptations under the same terms. For commercial use, request separate permission from the rights holder.

Suggested credit: “Magnetic cable clips for optical tables” by the 3D-Printed Optomechanics contributors, CC BY-NC-SA 4.0. Include the repository URL and describe any changes.
