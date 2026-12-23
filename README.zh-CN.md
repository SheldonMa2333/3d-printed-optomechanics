# 光学结构件 3D 打印平替计划

[English](README.md) · [模型目录](models/) · [提出需求](https://github.com/SheldonMa2333/3d-printed-optomechanics/issues/new)

在光学平台上重新走一根线，有时只差一个合适的夹子。市售光学结构件常常价格高、交货周期长，标准型号又未必适合现有的线径、孔距或安装空间。实验室只需要一两件时，供应商也未必接受定制。

我们希望把实验台上常用的结构件做成**可以就地打印、按需修改的替代方案**。本计划从理线和收纳开始，逐步分享可定制的光学平台结构件、尺寸图和装配经验。尺寸合适就下载 STL 打印，需要调整就用 STEP 修改。项目按 CC BY-NC-SA 4.0 分享，供非商业使用。

## 001 · 磁吸光学平台收纳架

调整光路时，抬起收纳架，把线缆放进底部走线槽，再吸回台面。两颗圆片磁铁固定在槽的两侧，无需拆下线缆接头，也不用占用螺纹孔。

> [!IMPORTANT]
> **仅适用于能吸附磁铁的钢制光学平台。** 铝制台面无法吸附磁铁，不能使用本收纳架。打印前请先用磁铁测试台面。

- **小号（标准版）** 适用于直径 0.9 mm 的各类松套管光纤及细电缆。
- **大号** 适用于各类供电线。请按走线槽尺寸预留余量，避免挤压线缆。

**磁铁**　每件推荐使用两颗钕铁硼圆片磁铁，用 **9406 胶水** 粘接在底部磁铁槽内。小号用 **直径 5 mm、厚 3 mm** 的磁铁，大号用 **直径 8 mm、厚 4 mm** 的磁铁。

**打印材料**　推荐使用 **PETG**，临时使用也可选 **PLA**。实拍图中的收纳架使用 **PETG-CF** 打印。

| 小号与大号 | 平台走线 | 底部磁铁与走线槽 |
|:---:|:---:|:---:|
| ![两种尺寸并排使用](models/001-magnetic-cable-clip/docs/sizes.png) | ![两根线缆穿过收纳架](models/001-magnetic-cable-clip/docs/routing.jpg) | ![底部两颗圆片磁铁](models/001-magnetic-cable-clip/docs/magnets.jpg) |

| 型号 | 走线槽宽 × 深 | 打印文件 | 可修改模型 |
|---|---|---|---|
| 小号 | 6.37 × 6.60 mm | [STL](models/001-magnetic-cable-clip/standard/standard.stl) | [STEP](models/001-magnetic-cable-clip/standard/standard.step) |
| 大号 | 10.13 × 8.52 mm | [STL](models/001-magnetic-cable-clip/large/large.stl) | [STEP](models/001-magnetic-cable-clip/large/large.step) |

[查看磁铁槽尺寸、打印方向和装配步骤 →](models/001-magnetic-cable-clip/README.zh-CN.md)

## 下一件做什么？

后续会根据实验中的实际需求逐步补充模型。如果你也遇到买不到合适尺寸、交期太长或小批量定制成本高的问题，欢迎[提交需求](https://github.com/SheldonMa2333/3d-printed-optomechanics/issues/new)。请说明要固定的物件、关键尺寸和安装方式，附一张草图更好。也欢迎反馈打印材料、实测尺寸和试装结果。

## 使用许可

[CC BY-NC-SA 4.0 署名－非商业性使用－相同方式共享](LICENSE)。分享时请注明作者、项目和许可链接，标明修改内容。改编版本须按相同条件共享。商业用途请另行取得授权。
