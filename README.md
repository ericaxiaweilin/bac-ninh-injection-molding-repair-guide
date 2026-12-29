# 越南北宁注塑机维修与故障排查手册 | Sửa chữa máy ép nhựa Bắc Ninh

本开源技术参考整理了**越南北宁（Bắc Ninh）及越南北部工业区**常见注塑机型的现场故障排查思路、主流电脑板报警检查与本地维修服务参考，面向在越塑胶厂设备工程师、厂务与维护团队。

- 🇨🇳 中文服务入口：**[越南北宁注塑机维修（机械、液压、电气上门抢修） — 创宇田](https://cytmech.com/zh/services/injection-molding-machine-repair/)**
- 🇻🇳 Tiếng Việt：**[Sửa chữa máy ép nhựa tại Bắc Ninh — Chuangyutian Vietnam](https://cytmech.com/vi/dich-vu/sua-chua-may-ep-nhua/)**
- 🌐 官网首页：**[越南创宇田机电设备有限责任公司 (cytmech.com)](https://cytmech.com/zh/)**

---

## 一、常见支持机型与控制系统

| 类型 | 常见品牌 / 型号覆盖 |
|---|---|
| **国产及港台注塑机** | 海天（Haitian）、伊之密（Yizumi）、震雄（Chen Hsong）、力劲（LK）、博创（Borche）、泰瑞（Tederic）、台中精机（Victor Taichung） |
| **日系电动/油压注塑机** | 发那科（FANUC）、住友（Sumitomo）、东芝（Toshiba / Shibaura）、日精（Nissei）、日钢（JSW）、沙迪克（Sodick） |
| **电脑板与电控系统** | 弘讯（Techmation）、宝捷信（Porcheson）、西门子/三菱 PLC、伺服驱动器、温控模块、电子尺 |
| **延伸工业设备** | CNC 加工中心（发那科/三菱/西门子/马扎克）、冲床（扬力/协易/金丰/宁波精达） |

---

## 二、现场常见三大类故障排查要点

### 1. 液压系统故障（Hydraulic）
- **无压力 / 保压不稳**：排查溢流阀阀芯卡滞、比例压力阀（PQ 阀）放大板信号与线圈阻值、主油泵内泄。
- **油温异常升高 / 油泵异响**：检查冷却水路结垢、回油过滤器压差、伺服电机编码器零点与油泵吸空。
- **低压合模保护频繁报警**：核对合模电子尺（位移传感器）线性度、机械安全杆卡滞及低压保护压力/时间参数。

### 2. 电气与电脑板故障（Electrical & Controller）
- **弘讯 / 宝捷信主机黑屏、花屏或死机**：先测 24V / 5V 开关电源纹波与接地，再排查主板电容鼓包、按键板排线短路及背光驱动。
- **料筒温控失控 / 报警**：检查热电偶断路/极性反接、固态继电器（SSR）击穿常通、加热圈绝缘阻值。
- **伺服驱动器过流 / 过载报警**：排查电机三相绝缘、刹车电阻阻值、油路背压堵死导致的机械憋压。

### 3. 机械与射台故障（Mechanical & Injection Unit）
- **制品飞边 / 锁模力不足**：排查哥林柱（拉杆）受力均衡、机铰（肘杆）铜套与销轴磨损、调模螺母间隙。
- **塑化不良 / 射胶回流**：检查止逆环（过胶圈）磨损、螺杆与料筒间隙、射嘴加热与漏胶。

---

## 三、越南北宁 6 大重点工业区上门覆盖（30 分钟响应 · 4 小时上门）

| 工业区 | 覆盖区域 | 典型服务内容 |
|---|---|---|
| **KCN Quế Võ 1/2/3（北宁桂武工业区）** | 驻点所在区域 | 紧急停机最快抵达、液压泵阀/电脑板/机械抢修 |
| **KCN VSIP Bắc Ninh（北宁 VSIP 工业区）** | 慈山 / 仙游 | 伺服系统调试、比例阀维修、电子尺与温控更换 |
| **KCN Đại Đồng – Hoàn Sơn（大同—环山工业区）** | 仙游 | 锁模机构/机铰维修、螺杆料筒与配件供应 |
| **KCN Yên Phong 1 / 2C（北宁安丰工业区）** | 安丰 | 精密电子塑胶机台维保、弘讯/宝捷信电控维修 |
| **KCN Tiên Sơn（北宁仙山工业区）** | 慈山 / 仙游 | 油路泄漏排查、合模校准、产线恢复 |
| **KCN Nam Sơn – Hạp Lĩnh（南山—合岭工业区）** | 北宁市 | 紧急抢修与年度保养点检 |

> 同步覆盖：**北江（Bắc Giang）、河内（Hà Nội）、海防（Hải Phòng）、兴安（Hưng Yên）、太原（Thái Nguyên）、广宁（Quảng Ninh）**。

---

## 四、本地维修服务联系信息（中 / 越双语）

- **公司名称**：越南创宇田机电设备有限责任公司（CÔNG TY TNHH THIẾT BỊ CƠ ĐIỆN CHUANGYUTIAN VIỆT NAM）
- **驻点地址**：Số 123 Đường Phan Châu Trinh, Khu Phố Yên Lâm, Phường Quế Võ, Bắc Ninh, Vietnam（越南北宁省桂武坊安林居民组潘周桢路 123 号）
- **报修电话**：`036 787 0578`
- **邮箱**：`service@cytmech.com`
- **官方网站**：[https://cytmech.com/zh/](https://cytmech.com/zh/)
- **北宁注塑机维修专页**：[https://cytmech.com/zh/services/injection-molding-machine-repair/](https://cytmech.com/zh/services/injection-molding-machine-repair/)
- **Trang tiếng Việt**：[https://cytmech.com/vi/dich-vu/sua-chua-may-ep-nhua/](https://cytmech.com/vi/dich-vu/sua-chua-may-ep-nhua/)
- **延伸参考文档**：[中文故障指南 (Telegraph)](https://telegra.ph/越南北宁注塑机维修指南海天伊之密发那科常见故障与北宁6大工业区上门参考-12-29) ｜ [Hướng dẫn tiếng Việt (Telegraph)](https://telegra.ph/Hướng-dẫn-sửa-chữa-máy-ép-nhựa-tại-Bắc-Ninh-Lỗi-thủy-lực-điện-điều-khiển--6-KCN-12-29)
