# 3D-Printed Optomechanics

**[光学结构件 3D 打印平替计划 · 中文介绍](README.zh-CN.md)** · [Model library](models/) · [Request a part](https://github.com/SheldonMa2333/3d-printed-optomechanics/issues/new)

Sometimes the last thing you need to finish an optical setup is a small clip with the right clearance. Catalog parts can be expensive, take weeks to arrive, or come in sizes that do not fit the space left on your table. Ordering a custom part for a single experiment can be hard to justify.

This project shares **affordable, customizable alternatives for optical tables and breadboards**. We are starting with cable management and will add parts as new needs arise in the lab. Print an STL locally or modify a STEP model to fit your setup. The designs are available for noncommercial use under CC BY-NC-SA 4.0.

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

## What should we build next?

If a standard part is too costly, takes too long to arrive or needs a different mounting pattern, [open an issue](https://github.com/SheldonMa2333/3d-printed-optomechanics/issues/new). Include the object you want to mount, its critical dimensions and the mounting surface. A sketch is welcome. If you have printed a part, tell us which material you used and how it fit.

## License

[CC BY-NC-SA 4.0](LICENSE). Credit the creator, link the project and license, and indicate changes. Share adaptations under the same terms. Commercial use requires separate permission.
