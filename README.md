# 3D-Printed Optomechanics

**[光学结构件 3D 打印平替计划 · 中文介绍](README.zh-CN.md)** · [Model library](models/) · [Request a part](https://github.com/SheldonMa2333/3d-printed-optomechanics/issues/new)

Sometimes the last thing you need to finish an optical setup is a small clip with the right clearance. Catalog parts can be expensive, take weeks to arrive, or come in sizes that do not fit the space left on your table. Ordering a custom part for a single experiment can be hard to justify.

This project shares **affordable, customizable alternatives for optical tables and breadboards**. The collection starts with magnetic cable clips and drop-in FC adapter holders. More parts will follow as new needs arise in the lab. Print an STL locally or modify a STEP model to fit your setup. The designs are available for noncommercial use under CC BY-NC-SA 4.0.

[001 Magnetic cable clips](#model-001) · [002 FC adapter holders](#model-002)

<a id="model-001"></a>

## 001 · Magnetic cable clip

Lift the clip, reroute your cables and set it back down. Two disc magnets sit on either side of an open channel, so you can move cables without unplugging connectors or using a tapped hole.

> [!IMPORTANT]
> **Use only on optical tables with a magnetic steel surface.** The magnets will not hold on aluminum tables. Test the surface with a magnet before printing.

- **Small (standard)** fits 0.9 mm diameter loose-tube optical fibers and thin cables.
- **Large** fits a range of power cords. Allow clearance in the channel to avoid pinching the cable.

**Magnets** — We recommend two neodymium (NdFeB) disc magnets per clip. Use **9406 adhesive** to bond them into the underside pockets. Choose **5 mm diameter × 3 mm thick** magnets for the small clip and **8 mm diameter × 4 mm thick** magnets for the large clip.

**Material** — We recommend **PETG**. **PLA** is also suitable for temporary use. The clips in the photos were printed in **PETG-CF**.

| Standard and large | In use | Magnet pockets and channel |
|:---:|:---:|:---:|
| ![Two clip sizes side by side](models/001-magnetic-cable-clip/docs/sizes.png) | ![Clip routing two cables](models/001-magnetic-cable-clip/docs/routing.jpg) | ![Two disc magnets underneath the clip](models/001-magnetic-cable-clip/docs/magnets.jpg) |

| Size | Channel width × depth | Print | Modify |
|---|---|---|---|
| Standard | 6.37 × 6.60 mm | [STL](models/001-magnetic-cable-clip/standard/standard.stl) | [STEP](models/001-magnetic-cable-clip/standard/standard.step) |
| Large | 10.13 × 8.52 mm | [STL](models/001-magnetic-cable-clip/large/large.stl) | [STEP](models/001-magnetic-cable-clip/large/large.step) |

[See magnet pocket dimensions, print orientation and assembly instructions →](models/001-magnetic-cable-clip/README.md)

<a id="model-002"></a>

## 002 · Drop-in FC fiber adapter holders

Bolt the holder to an optical table and lower a square-flange Seikoh Giken FC adapter into the open slot. To swap a fiber connector, lift the adapter out, change the connection and drop it back in. The base stays in place, keeping the table organized. The dual holder lets you lift either adapter independently.

> [!IMPORTANT]
> **Check the flange before printing.** FC adapter dimensions vary by manufacturer. Compare the central square flange with the Seikoh Giken reference size of **15 × 15 × 4 mm** (length × width × thickness). We recommend a stiff filament such as **PETG-CF**.

| Single holder | Dual holder | Optical table setup |
|:---:|:---:|:---:|
| ![FC adapter with a fiber connected](models/002-fc-adapter-holder/docs/single.jpg) | ![One adapter seated beside an empty slot](models/002-fc-adapter-holder/docs/dual.jpg) | ![FC holders mounted on an optical table](models/002-fc-adapter-holder/docs/routing.jpg) |

| Model | Overall size (mm) | Print | Modify |
|---|---|---|---|
| Single | 25 × 20 × 18 | [STL](models/002-fc-adapter-holder/single/fc-holder-single.stl) | [STEP](models/002-fc-adapter-holder/single/fc-holder-single.step) |
| Dual | 25 × 39.2 × 18 | [STL](models/002-fc-adapter-holder/dual/fc-holder-dual.stl) | [STEP](models/002-fc-adapter-holder/dual/fc-holder-dual.step) |

[Check flange dimensions, mounting holes and print instructions →](models/002-fc-adapter-holder/README.md)

## What should we build next?

If a standard part is too costly, takes too long to arrive or needs a different mounting pattern, [open an issue](https://github.com/SheldonMa2333/3d-printed-optomechanics/issues/new). Include the object you want to mount, its critical dimensions and the mounting surface. A sketch is welcome. If you have printed a part, tell us which material you used and how it fit.

## License

[CC BY-NC-SA 4.0](LICENSE). Credit the creator, link the project and license, and indicate changes. Share adaptations under the same terms. Commercial use requires separate permission.
