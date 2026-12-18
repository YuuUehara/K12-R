# 美国 K–12 校园网络的拓扑选择

[返回系统总览](README.md) · [校内接线详图](k12-campus.png) · [对照图矢量版](topology-options.svg)

**现有详图可以作为单栋校舍的两层冗余参考方案。** 学区公开材料中能看到 IDF 光纤集中回到 MDF、校内两层交换和学区集中上网等做法。双核心堆叠、每台接入双 10 GbE 和校内独立无线控制器属于本例选型。下列案例反映文件编写时的情况，不能据此估计美国学校的部署比例。

![校内三种接入结构和学区三种出口模式](topology-options.png)

## 先选校内结构

| 方案 | 选择条件 | 需要承担的风险或成本 |
|---|---|---|
| A · 单台中心交换机 | 回传集中、容量足够，学校能接受中心设备维修窗口 | 中心故障影响全校。准备备机、配置备份和恢复演练。小站点若只有一个配线间，可在 MDF 直接接入终端 |
| B · 双核心直连接入 | 各 IDF 具备回传条件，需应对一次上联或核心成员故障 | 评估故障后的单链路容量、共用线槽和供电。若用 LACP 跨核心聚合，需有支持该能力的堆叠或多机箱聚合 |
| C · 分区汇聚 | 光纤先集中到区域机房，或一对核心的端口及转发资源不足 | 每个汇聚区都要安排故障切换、容量、维护窗口和监控。多栋楼若都能集中回传，也可继续采用 B |

**布线形状与逻辑层次要分别核实。** 看到星形光纤图，只能判断线缆终点。还需核对两端设备、转发层次、LAG 成员和网关位置，才能判断是否为双上联、是否共享故障点。

## 再选学区出口

| 方案 | 适用条件 | 首先验证 |
|---|---|---|
| D · 学区集中出口 | 多校共用内容过滤、边界防护与集中服务，校际回传容量充足 | 多校同一时段开考时的 WAN、出口与安全设备吞吐量。断开学校 WAN 后，列明依赖远端身份、DNS 或云服务的业务 |
| E · 学区双中心出口 | 学区希望降低单一中心停机的影响，具备两个接入点与可用路由 | 两中心的上游与物理路径是否共用，失去一个中心后路由、策略和容量是否满足要求，已有会话是否需重建 |
| F · 学校本地出口 | 站点分散或以互联网应用为主，学校能就近接入运营商 | 每校的过滤、身份和日志是否一致。访问学区私有服务时另行规划受控路径 |

也可将指定云应用就近送往互联网，校务系统仍走学区 WAN。此时应逐项记录 DNS、身份认证、内容过滤和备用路径，避免切换后策略失效。

## 原图怎么用

- **本例采用 B + D。** 三个 IDF 分别双上联至同一 MDF，集中网关经学校边界路由器接入 District WAN。它演示了冗余接入，学校边界路由器、单条 WAN 线路、单接入交换机、单接无线控制器和部分服务器仍有单点风险。
- **若主要担心全学区出口停机**，可评估 B + E。两处中心不能解决某校唯一接入线路损坏的问题，必须分别检查学校最后一段接入和学区中心的容错能力。
- **若只想减轻云教学流量回传压力**，先核对高峰流量去向及学区策略，再比较扩容集中出口与 F 的成本。增加校内汇聚层无法缓解出口瓶颈。

## 依据与证据边界

| 公开材料 | 支持的判断 | 不能推断的结论 |
|---|---|---|
| [Eastmont School District · EJHS 光纤招标，第 2 页](https://www.eastmont206.org/departments/technology/files/documents/Erate/2023/RFP%20ESD20230213-EJHS-Fiber.pdf#page=2) | 其初中已有 9 个 IDF 呈星形回到 MDF，升级目标为每个 IDF 至少具备 10 Gb/s 主干能力 | 升级目标不能证明现网每台交换机都有两条 10 GbE |
| [Austin ISD · 20RFP055，第 7 页](https://www.austinisd.org/sites/default/files/dept/contract-procurement/docs/goods-services/20RFP055/RFP%20-%2020RFP055%20Campus%20LAN%20Switch%20Upgrades2.pdf#page=7) | 当时校内 MDF 的分布交换机连接各 IDF 接入设备。拟议方案还采用 IDF 内部环形互联 | 采用两层结构不代表每台设备都直接双归核心 |
| [HPE Aruba Networking · LAN Topologies](https://arubanetworking.hpe.com/techdocs/VSG/docs/010-campus-design/esp-campus-design-041-lan-design-topologies/) | 集中回纤适合两层架构。指南展示冗余核心配合多机箱聚合，也解释何时增加汇聚层 | 厂商设计指南不能证明某种架构在美国学校的普及率 |
| [Newhall School District · RFP 22-01，Current Environment](https://publicdata.usac.org/SL/Prd/Form470/350360/220021723/RFP%2022.01%20WAN%20and%20Internet%20Access.pdf#page=5) | 校内 IDF 光纤回 MDF，学校通过 WAN 回学区数据中心，专用互联网线路也终结在该处 | 无法据此确定每校防火墙、控制器和服务器的部署方式 |
| [Rowland Unified School District · FY2025，Exhibit A](https://www.rowlandschools.org/ourpages/users/cmartinez/Rev_%205%20WAN%20RFP%20FY2025_Final.pdf#page=10) | 学区办公室和 Nogales 高中各有数据中心和互联网连接，校际使用城域以太网 | 两个出口不保证每座校舍有独立双路由，也不能证明会话无损切换 |
| [Harmony Public Schools · 2015 年运营商公告](https://newswire.telecomramblings.com/2015/09/time-warner-cable-business-class-internet-connects-harmony-public-schools/) | 运营商公布面向得州 46 个特许学校校区的逐校专用互联网接入方案，可作为 F 的历史案例 | 公告未披露完整路由和过滤设计，也不代表当前部署 |
