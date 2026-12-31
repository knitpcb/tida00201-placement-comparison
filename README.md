# Four-channel current sensing | PCB placement
[TI TIDA-00201 reference design and CAD source](https://www.ti.com/tool/TIDA-00201) · Courtesy of Texas Instruments

Download `current-sense-placement.zip`, extract it and open `compare.html` offline. Choose the side and reference designator. Run `python verify.py` with Python 3.9 or later to verify the checksums and measurements. The numerical case study uses the recorded experiment and the saved board. Original TI design files, libraries, templates and manufacturing data are available from the source under its own terms and are not included here. No Altium project is bundled.

- A and B are candidates from the same run. Their UI estimates are 3,476 mm and 3,649 mm. Initial placement took 56 s and 67 s. The candidate file for A was not saved. We edited B only.
- `changes.csv` lists the 260 component changes between the starting board and edited B. 166 parts changed sides. Millimetres, origin at the lower left of a 90 × 112 mm board, X right, Y up. Rotation follows the board file in degrees. Bottom is shown from the top. This is a comparison table and not a placement import for fabrication.
- `pairs.csv` compares the manual reference with edited B. Among 178 nets, 66 had exactly two pads on distinct parts. The sum of XY pad distances was 177.95 mm versus 339.40 mm. Edited B had 15 shorter and 51 longer. These measurements exclude thickness and routing. The two comparisons have different baselines.
- Measure U17 pin 4 to R94 pad 1. Compare with U18/R98, U19/R102 and U20/R106. Each pair measured 1.80 mm on the reference and 5.53 mm after editing B.

## 四路电流采集板 · 初摆复核
下载并解压 `current-sense-placement.zip`，双击 `compare.html` 即可离线切换板面与通道。用 Python 3 运行 `verify.py` 可校验文件并复算 66 组中心距。原版 AD 工程请从上方 TI 官方页面依许可获取。这里提供脱敏后的实验数据与复算工具，未打包第三方工程、库、模板或生产文件。

初摆 A 连线估算短 173 mm。实录只接手 B 版，选择一路共 15 颗作为样板，同步其余三路，三颗放大器保持原位，周围 39 颗调整。另一组的六处局部冲突经过修正，仍须复核整板。待摆到手调后共 260 颗改位，166 颗翻面。板框 90 × 112 mm，左下为原点，横向向右、纵向向上，单位毫米，底面也用顶视坐标。

人工参考和 B 版手调后的比较使用跨器件双焊盘网络的平面中心距。四路放大器四脚到对应电阻一脚都从人工参考的 1.80 mm 变成 B 手调后的 5.53 mm。请先量一路再同步。B 版未布线，不能据此判断电气性能或投产条件。