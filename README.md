# K12-R · 美国 K–12 校园网络系统需求与参考架构

本调研面向美国公立学校与学区，按用户、业务和校舍条件归纳网络设备、软件功能、容量与拓扑选择。数字分为公开设备清单、招标需求和工程算例。无线接入点统一简称 AP。

[主稿 PDF（59 页）](K12-R.pdf) · [PowerPoint 与讲解备注](K12-R.pptx) · [产品功能与供电规格](product-requirements.md) · [逐校测算](school-model.md) · [离线计算器](school-model.html)（下载后打开）

| 章节 | 页码 | 技术调研内容 |
|---|---|---|
| 01 场景定义与边界把握 | 2–7 | [学段、单校与学区规模](scale.md)、网络管理和数据权限 |
| 02 典型用户角色与对应终端 | 8–12 | [用户角色及终端](diagrams/roles.png)、接入方式与访问权限 |
| 03 典型业务分析 | 13–22 | 并发流量、无线容量、供电等级与[既有校舍约束](topologies.md#需求汇总与校舍改造条件) |
| 04 典型拓扑分析与实例归类 | 23–39 | [学区案例与拓扑选型](topologies.md)、[单校资源测算](school-model.md)、中型校接线与故障影响 |
| 05 已知解决方案对照 | 40–54 | [七个厂商案例](vendor-solutions.md)、[分层设备与型号](vendor-equipment.csv)、转发、准入与授权 |
| 06 网络系统能力需求归纳 | 55–59 | [设备容量](equipment.md#分层设备容量核算)、[产品功能与适用条件](product-requirements.md) |

**单校测算**　Claymont 高中招标列出 16 台接入交换机，另有 1 台核心。第 29–32 页按各机房的实际或假设端口与功率需求取整。三档样本合并端口计算的下限为 7、10、26 台，示例分布下分别需 10、12、36 台。原始人数及教室清单见 [scale.csv](scale.csv)。

[宽屏全图 SVG](k12-overview.svg) · [分层设备表](equipment.md) · [设备表 CSV](equipment.csv) · [配套图索引](#角色业务与拓扑图索引)

**中型校网络总图（B + D）**　[Ventura 学区设施表，第 30 页](https://resources.finalsite.net/images/v1792012784/venturausdorg/w0ng6bhu1svbdtkbwnis/SCACFinalAmendedReport10-13-26.pdf#page=30)记录了 Foothill Technology 高中的 939 名学生和 35 间教室。下图以此为测算基础，配线间划分、设备数量和上网路径均为本次设计假设。

![中型校双核心与学区集中出口测算示例](k12-overview.png)

## 系统能力总览

| 系统能力 | 业务要求 | 设计依据 | 关键架构与边界要求 |
| --- | --- | --- | --- |
| 有线接入 | 固定设备联网与供电 | 点位清单、端口速率与供电等级 | 按机房统计接通端口、保留容量与供电预算。电源降级时优先保障电话和安防。 |
| 无线接入 | 师生集中登录与移动 | 座位、并发人数和现场信道条件 | 高密考场与普通教室按并发终端与信道条件差异布点，避免单台 AP 过载。 |
| 校内主干 | 教学与录像共用上联 | 光纤终点、核心与上联冗余 | 按教学与录像并发流量核算上联，在单链路故障时为关键业务保留带宽。 |
| 校际互联与出口 | 多校同时访问云应用 | 各校回传与过滤后的出口容量 | 兼顾单校回传与共享出口总容量，明确内容过滤执行位置与主备切换一致性。 |
| 基础服务与准入 | 终端取得地址并按身份访问 | 认证、地址分配和域名解析的位置 | 认证、地址与解析服务避免单点失效；访客与未知设备严禁触达校务和管理接口。 |
| 集中运维 | 同一学区分校执行变更 | 学校分组、管理员权限和告警记录 | 支持按学校分组下发模板、保留单校例外，并具备快速回退与故障域定位能力。 |
| 设备与授权管理 | 设备更换、升级与续订 | 配置备份、版本和订阅条款 | 明确配置备份、备机替换与云管订阅到期后的本地转发连续性边界。 |

## 校内接线与出口选择

**本例的 6 个配线间（IDF）均可直达学校主机房（MDF）。** 两台核心交换机负责汇集各区流量和网段间转发，校内无需另设汇聚层。每处用两台接入交换机组成一个堆叠，两条万兆上联分别接到核心 A 和 B。学校经学区统一上网。全校共 12 台接入交换机、47 台 AP、35 部 IP 电话和 24 台摄像机，分配 362 个铜口，逐间计算的 PoE 预算合计 2,534 W。详见[逐间测算表](idf-model.csv)。

![三种校内结构与三种学区出口模式](topology-options.png)

选型可以拆成两个相互独立的决策：**先选校内结构**（看光纤能否集中回传、核心端口和转发容量是否足够），**再选学区出口**（看流量从哪里上网、在哪儿做内容过滤、线路中断后走哪条备用路径）。详细对比与学区公开案例见[典型拓扑与案例](topologies.md)和[矢量对照图](topology-options.svg)。

## 配线间接线详图

**第 36 页展开总图中的 IDF 1。** 该配线间覆盖 01–06 号教室及附近公共区域。两台接入交换机各用 31 个铜口，各为 4 台 AP、3 部 IP 电话和 2 台摄像机供电。每台分配 171.8 W，增加 25% 余量并向上取整后需要 215 W。教室编号仅表示分组。参见[校舍布局与配线间](topologies.md#校舍布局与配线间)。

![IDF 1 两台接入交换机的端口分配与上联](k12-campus.png)

[查看矢量图](k12-campus.svg) · [查看高清图](k12-campus.png) · [查看逐链路接线表](links.csv) · [交换机产品需求](#交换机产品需求) · [设备与功能](product-requirements.md)

## 场景与边界

- **学区上网出口**由多所学校共用。各校路由器接入学区广域网，学区防火墙统一执行上网规则和内容过滤。若由各校自行上网，这些功能需在各自的出口提供。
- **校内终端按点位分配。** 每间教室按 AP、IP 电话、交互大屏、教师电脑和两个有线信息点共 6 口计算。学生电脑通过 Wi-Fi 接入。每处配线间另计 2 台公共 AP、4 台摄像机、6 个办公及打印端口。全校另设 80 个专项端口。AP 布点取决于覆盖和并发需求。
- **仍有部分设备和线路没有备用连接。** 学校只有一台路由器和一条学区线路。单接一台交换机的终端仍依赖该设备。校内服务器和无线控制器各自只接了一台核心交换机。

## 接线与故障行为

总图与[上联端口表](links.csv)使用以下编号。每个堆叠的第一台接入交换机上联核心 A，第二台上联核心 B。

| 配线间 | 教室编号 | 分配铜口 | PoE 预算 | 核心 A | 核心 B | 聚合组 |
|---|---|---|---|---|---|---|
| IDF 1 | 01–06 | 62 | 430 W | A1 | B1 | LAG 1 |
| IDF 2 | 07–12 | 62 | 430 W | A2 | B2 | LAG 2 |
| IDF 3 | 13–18 | 61 | 430 W | A3 | B3 | LAG 3 |
| IDF 4 | 19–24 | 61 | 430 W | A4 | B4 | LAG 4 |
| IDF 5 | 25–30 | 61 | 430 W | A5 | B5 | LAG 5 |
| IDF 6 | 31–35 | 55 | 384 W | A6 | B6 | LAG 6 |

端口编号均为示例。6 组双上联共 12 条光纤链路，每台核心占用 6 个接入侧光口。采用常规双纤光模块时，两端合计需要 **24 个光模块，分段合计占用 24 芯光纤**。核心互联、服务器、无线控制器和学校路由器另计。

设计双上联时需重点确认以下三点：

1. **先明确核心冗余方式，不要把独立核心直接绑进同一个 LACP 组**：
   - **核心堆叠（本图方案）**　接入堆叠与核心堆叠均支持跨成员聚合。每处两条上联通过 LACP 组成一个独立的聚合组，全校共 6 组。
   - **独立核心 + MLAG**：若两台核心未堆叠，但仍希望两条上联同时聚合转发，须启用设备支持的多机箱链路聚合（MLAG）。
   - **独立三层上联或独立二层上联**：若改为两条独立三层上联并配合等价多路径（ECMP）转发，需重新确定终端网关与 DHCP 中继位置；若仅用两条独立二层上联，则由生成树（STP）按实例阻塞冗余路径，并另行配置网关冗余（如 VRRP/HSRP）。
   - **聚合前提**：两台核心必须向接入侧呈现一致的 LACP 系统标识与聚合参数。未协同的独立核心不能直接充当同一聚合组的对端。
2. **按“单链路故障后”的剩余带宽规划容量**：每组 `2 × 10 GbE` 在多条数据流哈希分布均匀时，单方向总带宽上限为 20 Gb/s；但受按流哈希机制限制，单条数据流通常最高只能用到单条链路的 10 Gb/s。聚合组需允许一个成员独立转发，单链路容量需覆盖故障期间的关键业务高峰。
3. **区分“链路故障”“设备故障”与“共因故障”**：两条上联光纤应尽量走不同物理路由；如果共用同一桥架、配线架，或两台核心共用同一路供电，仍可能因一次施工或断电同时中断。若同一 IDF 内新增独立接入交换机，需为其单独规划双上联；若接入侧采用交换机堆叠，应将两条上联分别接在不同成员交换机上。

### 单台核心停机的业务影响

在图示 B + D 方案中，每个 IDF 通过一个跨堆叠成员的聚合组上联。核心 A 停机时，核心 B 仍可转发，但单接核心 A 的校内服务失联，新终端取址和认证依赖可用的备用服务。核心 B 停机时，单接该设备的无线控制器不可达。已有会话和新终端的影响取决于 AP 转发方式、授权缓存和控制器高可用能力。

## 交换机产品需求

| 校园业务 | 对应功能 | 执行位置 | 解决的业务问题与能力目标 |
| --- | --- | --- | --- |
| 人员与固定设备入网 | 802.1X、MAC 认证旁路（MAB） | 接入设备与认证服务 | 按角色分配接入权限。不支持 802.1X 的设备可按登记信息限制访问。 |
| 集中分配地址 | DHCP 中继与 DHCP Snooping | 网关与接入交换机 | DHCP 中继跨网段转发取址请求。DHCP Snooping 在接入侧限制非法服务器应答。 |
| 跨网段投屏与打印 | mDNS 服务发现网关 | 网关或无线系统 | 按教室和角色限制可发现的服务，跨网段访问还需网关策略和接收端授权。 |
| 组播广播 | IGMP Snooping 与查询器 | 校内交换网络 | 限制无关端口接收组播流量。查询器维护成员状态，交换机据此转发。 |
| 电话与供电 | LLDP-MED、QoS、PoE 优先级 | 电话与接入交换机 | 识别电话并区分语音流量，电源降级时按端口优先级保障关键终端。 |
| 冗余上联 | 堆叠或多机箱聚合配合 LACP | 接入与核心交换机 | 多条链路可按流分担负载。跨两台核心使用同一聚合组，要求堆叠或多机箱聚合支持。 |
| 多校监测 | SNMP、遥测与事件日志 | 网络设备与管理平台 | 实现多校设备状态、端口供电与安全事件集中可视，支撑少量学区 IT 远程定位故障。 |

[完整设备职责与 PoE 选型](product-requirements.md) · [三档学校测算](school-model.md)

## 典型扩展场景

| 业务或空间 | 设备与功能 |
|---|---|
| 礼堂和体育馆 | AP 布点考虑同一时段终端数、看台与场地覆盖、可用频段及上联容量。 |
| 批量注册 Chromebook | AP、DHCP、DNS 和出口需承载集中登录与更新，支持分批下发或缓存时可降低重复下载。 |
| 广播与门禁 | 本地控制器、组播管理和关键端口优先供电。外部通信依赖另外的可用线路。 |
| 活动教室和远端建筑 | 光纤或无线网桥、远端交换机、机柜供电以及设备环境适应能力。 |

## 业务分区示例

![师生、行政、访客、安防、语音与运维的典型访问路径](diagrams/logical-access.png)

第 33 页说明设备的物理连接，第 34 页按列说明访问路径。图中只列出各类终端的一项操作。身份认证、取址和域名解析等依赖服务按需开放。

| VLAN | 用途 | 访问控制原则 |
|---|---|---|
| 10 | 有线教学 | 仅开放教学资源与本教室获授权的交互大屏等设备 |
| 20 | 办公 | 按教职工角色开放校务系统与共享打印服务 |
| 30 | 教师无线 | 允许访问教学应用、获授权的大屏投屏及网络打印 |
| 40 | 学生无线 | 仅允许访问教学考试平台及经学区策略过滤的互联网业务 |
| 50 | 安防 | 仅按需连接录像存储、门禁控制与安防管理平台 |
| 60 | 访客 | 仅开放必要的基础服务（DHCP/DNS）和互联网访问，隔离所有校内业务 |
| 70 | 语音 | IP 电话按需访问语音平台、时间同步与配置服务，按分机权限拨号 |
| 99 | 网络管理 | 仅允许授权运维终端和集中监控平台访问设备管理接口 |

表中省略了各角色按需使用的 DHCP、DNS、NTP 等基础服务，拓扑详图底部也仅标出了前五类业务 VLAN。需要强调，**划分 VLAN 本身只隔离了二层广播域**，跨网段权限仍必须在三层网关或防火墙上通过策略落实；同一 VLAN 内部若需防终端互访，还应按需开启无线客户端隔离或交换机端口隔离。

如果学校启用了 **IPv6 双栈**，还必须逐项复测 IPv6 地址分配、默认路由、DNS 解析和访问策略——尤其是访客隔离、跨网段投屏与内容过滤，防止流量绕过 IPv4 规则。IPv4 的 DHCP Snooping 和 DAI 无法替代 IPv6 防护，需按接入方式评估启用 RA Guard（防伪造路由通告）和 DHCPv6-Shield，同时保留正常邻居发现与路径 MTU 探测所需的 ICMPv6 报文，避免误封导致网页打不开或连接卡死。

## 何时需要独立汇聚层

校舍扩建时，先核算回到 MDF 的光纤芯数、核心光口数量、转发容量和堆叠互联带宽。只有当光纤只能分区回传、一对核心容量不足，或需要分区独立维护以缩小故障影响范围时，再对比“扩容现有核心”与“新增独立汇聚层”的综合成本。新增汇聚层同样需要配套规划冗余路径、供电与维护窗口。

## 系统能力与实施优先级

基础接入、身份、地址服务与可观测性覆盖日常教学。多千兆端口、高功率 PoE、组播、主干冗余、双出口与跨校管理按业务和物理条件配置。详见[设备与软件功能](product-requirements.md)。

## 主流方案与授权模式对照

订阅到期与管理平台失联是两种独立事件。下表区分管理权限、设备转发和技术支持。具体合同与软件版本决定实际适用范围。

| 方案 | 主要功能 | 授权与部署条件 | 学区运维要求 |
|---|---|---|---|
| Cisco Catalyst / Meraki | Catalyst 支持 mDNS 服务发现控制，Meraki 提供跨校集中管理 | [Meraki Subscription](https://documentation.meraki.com/Platform_Management/Product_Information/Meraki_Licensing/Subscription_Licensing/Subscription_-_License_Compliance_Cloud_Experience) 授权不合规且超过 30 天宽限期后，设备继续转发，管理受限 | Co-Term 与按设备授权的到期规则需分别核算 |
| HPE Aruba | AirGroup 控制跨网段服务发现，Central 集中管理设备 | [Central 2.5.3](https://arubanetworking.hpe.com/techdocs/Archived/central/2.5.3/content/nms/subscriptions/key-management.htm) 的设备授权过期后，平台不再管理该设备 | 本地管理能力取决于设备系列和运行模式 |
| HPE Juniper Mist | 无线体验指标与 Marvis 辅助定位接入异常 | [Mist 订阅说明](https://www.juniper.net/documentation/us/en/software/mist/mist-management/topics/concept/subscription-faq.html) 指出，到期后网络继续运行，已到期订阅不再获得相应支持 | 各类服务的订阅数量与期限需分别统计 |
| Extreme Networks | ExtremeCloud IQ 集中管理，Fabric Connect 支持园区逻辑分段 | [ExtremeCloud IQ 23r5](https://documentation.extremenetworks.com/XIQ/23r5/licensing/downloads/ExtremeCloud%20IQ%20Licensing.pdf#page=17) 提供订阅到期通知 | 管理平台和附加功能的授权范围分别登记 |
| RUCKUS | [BeamFlex](https://www.ruckusnetworks.com/technologies/wifi/beamflex/) 自适应天线与 RUCKUS One 集中管理 | 射频功能与管理订阅分别核算 | 礼堂和体育馆的容量还受信道复用、客户端和并发负载影响 |
| Ubiquiti UniFi | 设备集中配置与管理 | [UniFi 自托管](https://help.ui.com/hc/en-us/articles/34210126298775-Self-Hosting-UniFi) 支持在自有服务器上运行管理软件 | 自托管需要主机维护、备份与恢复能力 |

## 设计参考

- [HPE Aruba Networking · LAN Topologies](https://arubanetworking.hpe.com/techdocs/VSG/docs/010-campus-design/esp-campus-design-041-lan-design-topologies/)：说明两层校园网架构、集中光纤回传及多机箱聚合（MLAG）的适用条件。
- [Newhall School District · RFP 22-01（正文第 4 页起，PDF 第 5 页）](https://publicdata.usac.org/SL/Prd/Form470/350360/220021723/RFP%2022.01%20WAN%20and%20Internet%20Access.pdf#page=5)：记录了美国学区 IDF 至 MDF 光纤主干与学区集中互联网出口的现网环境。本项目拓扑为独立设计示例，并非复刻该学区设备清单。
- [RFC 6762 · mDNS](https://www.rfc-editor.org/rfc/rfc6762.html) 与 [RFC 6763 · DNS-SD](https://www.rfc-editor.org/rfc/rfc6763.html)：分别定义本地链路组播解析与服务发现；[RFC 2131 · DHCP](https://www.rfc-editor.org/rfc/rfc2131.html) 第 4.4 节说明 IPv4 客户端的取址、重启与续租流程。
- [HPE Aruba Networking · PoE 规划与实施指南](https://arubanetworking.hpe.com/techdocs/hardware/accessories/Power_Over_Ethernet_Guide-AOS-CX.pdf)：详解端口功率分配、整机预算核算与供电优先级配置。
- [Cisco · STP Loop Guard](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol-stp-8021d/218321-configure-stp-with-loop-guard-and-bpdu-s.html)：说明 Loop Guard 与 Root Guard 的适用端口及互斥限制。
- [RFC 7113](https://www.rfc-editor.org/rfc/rfc7113.html)、[RFC 7610](https://www.rfc-editor.org/rfc/rfc7610.html) 与 [RFC 4890](https://www.rfc-editor.org/rfc/rfc4890.html)：分别讨论 IPv6 的 RA Guard、DHCPv6-Shield 与 ICMPv6 过滤策略。

## 角色、业务与拓扑图索引

下表按主稿页码列出配套图。七个厂商方案根据公开案例重绘，简图省略了部分链路。设备选型和冗余方式以案例披露范围为准。

| 主稿页码 | 配套图 | 图示范围 |
|---|---|---|
| 8 | [校园角色与终端分层图](diagrams/roles.png) | 六类人员与固定设备的接入、授权和服务示例，纵线表示对应关系 |
| 33 | [中型校网络总图](k12-overview.png) | 学区出口、校内双核心与 6 个配线间 |
| 34 | [校园逻辑访问路径](diagrams/logical-access.png) | 终端、网段、网关、业务与操作权限 |
| 35 | [各区域的接入设备](diagrams/campus-scenes.png) | 教学、办公和公共区域的端口与供电需求 |
| 36 | [一个配线间的双上联](k12-campus.png) | IDF 1 的两台接入交换机分别上联不同核心 |
| 40 | [Cisco · West Ada](diagrams/west-ada.png) | Catalyst 核心与 Meraki 接入层，分阶段迁移管理平台 |
| 41 | [HPE Aruba · Pflugerville ISD](diagrams/pflugerville.png) | CX 交换网络与 ClearPass 准入，数据中心采用 CX 10000 |
| 42 | [Juniper Mist · Dalton Public Schools](diagrams/dalton.png) | EX4600、EX4300 和 EX3400 分担核心、汇聚和接入职责 |
| 43 | [Extreme Networks · Green Bay Area](diagrams/green-bay.png) | Extreme Fabric 划分访问范围，NAC 控制设备准入 |
| 44 | [RUCKUS · St. Martin Parish](diagrams/st-martin.png) | 校内汇聚、城域光纤和双数据中心，RUCKUS One 统一管理 |
| 45 | [Ubiquiti UniFi · Lakeland](diagrams/lakeland.png) | EFG 网关和双核心连接配线间，教学与安防共用网络 |
| 46 | [Fortinet · Encinitas Union](diagrams/encinitas.png) | FortiGate 管理有线、无线设备，FortiVoice 提供语音服务 |

### 业务补充简图

[校园业务分类树](diagrams/business.png)和以下 14 张简图供单独查阅，按使用地点或操作列举业务细节。主稿第 13 页按网络需求归纳业务，后续按校内接线和出口位置选择拓扑。

| 简图 | 说明 |
|---|---|
| [普通教室接入与供电](diagrams/classroom.png) | 简图只画 3 个接入端口，其中 2 个供电。中型校测算另计教师电脑和 2 个有线信息点 |
| [跨教室投屏权限](diagrams/casting.png) | 发现记录与实际连接分开控制，橙色虚线为拒绝连接 |
| [图书馆共享打印](diagrams/printing.png) | 学生提交、馆员管理、访客隔离，橙色虚线为禁止访问 |
| [共享平板换班](diagrams/tablets.png) | 作业保存和账号登录共用无线接入与出口 |
| [新机注册](diagrams/enrollment.png) | 同一台设备在注册前后分别进入受限网络和学生网 |
| [实验室批量更新](diagrams/updates.png) | 箭头为数据方向，外网流量从 60 GB 降至约 2 GB 的模型 |
| [开放日访客](diagrams/guest.png) | 同一 AP 连接不同网段，访客不能连接校内打印服务 |
| [礼堂家长会](diagrams/auditorium.png) | 讲台使用网线，观众席通过无线接入，两者共用上联 |
| [体育馆活动](diagrams/gym.png) | 比赛日看台与考试日场地中央的接入位置 |
| [食堂收银隔离](diagrams/cafeteria.png) | 收银后台与学生上网分离，橙色虚线为禁止访问 |
| [活动板房回传](diagrams/portables.png) | 楼间光纤与无线网桥为两种备选方式，虚线为点对点无线链路 |
| [停车场安防](diagrams/outdoor.png) | 室外机柜本地供电，光纤回传视频 |
| [电话移位](diagrams/phone.png) | 分机移位前后的交换机端口和房间位置记录 |
| [校内停电](diagrams/backup-power.png) | 配线间和主机房的两处备用电源及电话外呼路径 |

### 补充图与参考资料

下列三张图单独保留，供查阅双核心接线、服务发现和其他学区的管理方式。

- [HPE Aruba VSX 双核心](diagrams/vsx.png)依据 [HPE Aruba Networking 两层园区指南](https://arubanetworking.hpe.com/techdocs/VSG/docs/010-campus-design/esp-campus-design-041-lan-design-topologies/) 和 [VSX 保活说明](https://arubanetworking.hpe.com/techdocs/AOS-CX/10.18.xxxx/HTML/VSX/preventing-traffic-loss/keepalive.html)。图中省略独立的三层保活路径。
- [Cisco 与 Aruba 服务发现](diagrams/mdns.png)依据 [Cisco Catalyst 9800 mDNS Gateway](https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/26-1/configuration-guide/wl-26-1-cg/mdns/intro-mdns-gateway.html) 和 [ArubaOS 8 AirGroup](https://arubanetworking.hpe.com/techdocs/ArubaOS/oxygen/AOS-8%20Consolidated%20User%20Guide/airgroup/airgroup-solution.html)。Cisco 图示采用无线服务端，位置过滤仍可能返回有线服务。投屏权限还需由网关与接收端控制。
- [Prosper ISD 有线与无线管理](diagrams/prosper.png)依据 [Juniper 的 Prosper ISD 案例，第 2 页](https://www.juniper.net/content/dam/www/assets/case-studies/us/en/2025/prosper-independent-school-district-case-study.pdf#page=2)。管理关联不表示业务流量经过云端。
