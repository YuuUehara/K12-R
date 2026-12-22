# K12-R · 美国 K–12 校园网络系统需求与参考架构

本调研以美国公立学校及所属学区为对象。先核对在校人数、设备清单和业务流量，再结合既有校舍布线选择接入、主干与出口方案，最后归纳各层设备能力和验证方法。单栋高中的 B + D 接线是设计示例。

[在线预览 PDF（62 页）](https://www.google.com/search?q=K12-R.pdf) · [PowerPoint 源文件（含逐页讲解备注）](https://www.google.com/search?q=K12-R.pptx) · [规模数据与原始出处](https://www.google.com/search?q=scale.md) · [数据表 CSV](https://www.google.com/search?q=scale.csv)

[单校资源模型与 25 校明细](school-model.md) · [离线计算器](https://www.google.com/search?q=school-model.html)（下载后在浏览器打开）

第 6 页按在校人数划分规模。第 33–36 页用学校公布的教室数测算接入点、配线间、交换机及 PoE 预算，并按光纤路径和停机要求选择校内拓扑。

| 章节 | 页码 | 主要内容 |
|---|---|---|
| 01 场景定义与边界把握 | 2–8 | [学校与设备规模](https://www.google.com/search?q=scale.md)、学校和学区职责、学生隐私、资助与采购边界 |
| 02 典型用户角色与对应终端 | 9–15 | [角色分层图](https://www.google.com/search?q=diagrams%2Froles.png)、人员和设备接入、网段与应用授权 |
| 03 典型业务分析 | 16–26 | 流量去向、教学与考试、[无线容量与供电](https://www.google.com/search?q=scale.md%23%E6%97%A0%E7%BA%BF%E6%8E%A5%E5%85%A5%E4%B8%8E%E4%BE%9B%E7%94%B5)、访问权限、应急通信和[校舍改造约束](https://www.google.com/search?q=topologies.md%23%E9%9C%80%E6%B1%82%E6%B1%87%E6%80%BB%E4%B8%8E%E6%A0%A1%E8%88%8D%E6%94%B9%E9%80%A0%E6%9D%A1%E4%BB%B6) |
| 04 典型拓扑分析与实例归类 | 27–43 | [六项选型条件](https://www.google.com/search?q=topologies.md%23%E6%A0%A1%E5%86%85%E6%8E%A5%E7%BA%BF%E4%B8%8E%E4%B8%8A%E7%BD%91%E5%87%BA%E5%8F%A3%E7%9A%84%E5%85%AD%E9%A1%B9%E9%80%89%E5%9E%8B%E6%9D%A1%E4%BB%B6)、A–F 代表性方案、[单校资源测算](school-model.md)、[物理总图](https://www.google.com/search?q=k12-overview.png)、[访问路径图](https://www.google.com/search?q=diagrams%2Flogical-access.png)、光口核算与案例归类 |
| 05 已知解决方案对照 | 44–57 | 第 46–52 页对照[七个学区部署](https://www.google.com/search?q=vendor-solutions.md)，第 53–57 页列出设备与职责，第 58–59 页比较授权和部署差异 |
| 06 网络系统能力需求归纳 | 58–62 | [系统能力与优先级](#系统能力与实施优先级)、[设备容量](https://www.google.com/search?q=equipment.md%23%E5%88%86%E5%B1%82%E8%AE%BE%E5%A4%87%E5%AE%B9%E9%87%8F%E6%A0%B8%E7%AE%97)、[软件与验收](https://www.google.com/search?q=acceptance.md%23%E7%BD%91%E7%BB%9C%E8%BD%AF%E4%BB%B6%E5%8A%9F%E8%83%BD%E4%B8%8E%E9%AA%8C%E8%AF%81%E6%96%B9%E6%B3%95) |

[分层设备对照 CSV](https://www.google.com/search?q=vendor-equipment.csv) 可按方案、学区、层级和资料类型筛选。

**配套材料**：[宽屏全图 SVG](https://www.google.com/search?q=k12-overview.svg) · [高清 PNG](https://www.google.com/search?q=k12-overview.png) · [分层设备与职责](https://www.google.com/search?q=equipment.md) · [设备表 CSV](https://www.google.com/search?q=equipment.csv)

[角色、业务与拓扑图索引](#角色业务与拓扑图索引) · [宽屏 PNG 目录](https://www.google.com/search?q=diagrams%2F)

**文档导航**：[系统能力总览](#系统能力总览) · [典型拓扑与案例](topologies.md) · [校内接线与故障行为](#接线与故障行为) · [交换机产品需求](#交换机产品需求) · [四类关键能力场景](#四类关键能力场景) · [典型扩展场景](#典型扩展场景) · [E-Rate 采购边界](#e-rate-资助与采购边界) · [主流方案与授权对照](#主流方案与授权模式对照) · [政策与附录参考](acceptance.md)



从左到右，图中依次是**学区上网出口、学校主机房、各区配线间、教室与公共区域**。学校路由器把校内网络接到学区。主机房的两台核心交换机分别用蓝线和橙线连接各区的接入交换机。服务器只接核心 A，无线控制器只接核心 B。详见[接线与故障行为](#接线与故障行为)。

## 系统能力总览

从学生打开 Chromebook 到考试平台收到答卷，终端、无线与有线接入、基础服务、学区出口和教学平台都可能影响交卷。下表按 12 个能力域列出学校与学区各自的职责和验收目标。

| 能力域 | 学校和学区要共同交付的结果 | 关键系统与责任边界 |
|---|---|---|
| 终端与设备管理 | 受管 Chromebook、教职工电脑和备用借用机都能顺利注册、更新、交接与注销；自带设备（BYOD）使用独立的接入策略 | 终端团队管理 MDM（移动设备管理）、证书、系统补丁和考试客户端；网络团队保障新设备首次注册时的网络通路 |
| 无线覆盖与容量 | 满班同时上课时流畅稳定，图书馆、体育馆等高密区域也能承载预定活动；师生移动中不中断课程访问 | 无线团队用真实机型勘测覆盖、干扰、信道利用率、重传率与漫游切换；校内有线网络提供 AP（无线接入点）上联带宽和 PoE 供电 |
| 有线接入与机房 | 教室、办公室、交互大屏、摄像机和门禁具备匹配的端口速率、上联回传与持续供电能力 | 学校与设施团队维护 MDF（主配线间）、IDF（区域配线间）、光纤、PoE 供电、UPS（不间断电源）和机房环境监测 |
| 身份与权限 | 学生、教师、代课教师、访客和运维人员按角色获得不同权限，且人员调动或临时授权变更能及时生效 | 目录与身份提供方负责账号管理和应用单点登录（SSO）；NAC（网络准入控制）、RADIUS 认证服务器与无线/有线设备执行入网授权 |
| 地址与基础服务 | 全校集中开机时仍能快速获取正确 IP 地址、解析校内外域名，并保持全网时间一致 | 基础设施团队管理 DHCP（动态地址分配）、DNS（域名解析）、NTP（时间同步）、IP 地址规划和证书依赖，明确本地与学区侧的服务位置 |
| 教学与考试应用 | 学习管理系统（LMS）、在线考试、音视频教学、教师投屏和网络打印都能稳定完成实际操作 | 教学技术团队维护客户端版本、应用依赖和授权清单；网络团队保障跨网段服务发现、访问控制及关键流量优先级 |
| 学区互联与互联网 | 校务系统、学区数据中心和互联网教学平台均有清晰路由；多所学校同时高峰使用时仍满足容量目标 | 学区网络团队与运营商共同核算每校 WAN（广域网）带宽、学区总出口、安全设备吞吐量、备用路径和故障升级流程 |
| 边界防护与内容策略 | 按用户身份执行访问与内容过滤策略，放行审批通过的教学资源，误拦截有可跟踪的申诉与处理流程 | 学区安全团队管理防火墙、内容过滤、远程访问、管理员多因素认证（MFA）以及临时放行例外的到期自动回收 |
| 学生隐私与数据治理 | 教学应用上线前完成隐私评估；设备和日志只采集必要数据，并严格限定查阅、导出与留存期限 | 学区数据负责人审查第三方服务商、数据用途和保留政策；公开测试材料仅使用模拟身份和汇总数据 |
| 校园安防与通信 | 监控摄像机、门禁、校园电话及广播系统按授权隔离通信，断网或断电时按校方预案降级运行 | 设施、安全及语音团队确认控制器、录像平台、语音服务与备用供电之间的依赖关系 |
| 可观测性与支持 | 服务台能从一次课堂故障快速定位到具体环节（终端、AP、端口、认证、DNS、出口或应用平台） | 校区支持与学区运维统一时间基准、资产命名、告警规则、工单流转和厂商升级路径 |
| 韧性与恢复 | 提前明确故障时哪些业务必须继续运行，并定期演练备用链路切换、配置恢复、数据恢复和业务回切 | 每项关键服务指定责任人、恢复时间目标（RTO）、恢复点目标（RPO）及演练计划 |

## 典型拓扑怎么选

**这所高中采用两层校园网，各校通过学区统一上网。** 各区配线间（IDF）的光纤都能直达学校主机房（MDF）。主机房的两台核心交换机负责汇集各区流量，并在网段之间转发数据，因此本例没有另设汇聚交换机。图中三个配线间、每处两条 10 Gb/s 线路和每间教室一台无线接入点（AP）均为示例。



选型可以拆成两个相互独立的决策：**先选校内结构**（看光纤能否集中回传、核心端口和转发容量是否足够），**再选学区出口**（看流量从哪里上网、在哪儿做内容过滤、线路中断后走哪条备用路径）。详细对比与学区公开案例见[典型拓扑与案例](topologies.md)和[矢量对照图](https://www.google.com/search?q=topology-options.svg)。

## 单栋校舍接线详图

**两层指核心层和接入层，校舍层数另计。** 西翼一楼和东翼一楼虽然在同一层，也可以各设一个配线间，方便附近的教室就近接线。配线间的位置和数量取决于线路走向、设备数量和供电条件。参见[校舍布局与配线间](https://www.google.com/search?q=topologies.md%23%E6%A0%A1%E8%88%8D%E5%B8%83%E5%B1%80%E4%B8%8E%E9%85%8D%E7%BA%BF%E9%97%B4)。



[编辑矢量图](https://www.google.com/search?q=k12-campus.svg) · [查看高清图](https://www.google.com/search?q=k12-campus.png) · [查看逐链路接线表](https://www.google.com/search?q=links.csv) · [交换机产品需求](#交换机产品需求) · [四类关键能力场景](#四类关键能力场景)

## 场景与边界

- **学区上网出口**由多所学校共用。各校路由器接入学区广域网，学区防火墙统一执行上网规则和内容过滤。若由各校自行上网，这些功能需在各自的出口提供。
- **校内区域**：图中展开了四间教室（101、102、201、202）、两处办公室与走廊、前台与校办、图书馆以及门厅与出入口。图中各教室的 AP、教师电脑和交互大屏分别布线至所属 IDF，学生 Chromebook 通过 Wi-Fi 接入。图中每间教室示意画了一台 AP，实际部署数量需以现场射频勘测和并发压测结果为准。
- **仍有部分设备和线路没有备用连接。** 学校只有一台路由器和一条学区线路。每个配线间只有一台接入交换机。校内服务器和无线控制器各自只接了一台核心交换机。

## 接线与故障行为

下表对应详图及 [links.csv](https://www.google.com/search?q=links.csv) 中的逐条光纤上联关系：

| 配线间（IDF） | 覆盖区域 | 连至核心 A | 连至核心 B | 独立聚合组 |
|---|---|---|---|---|
| 西翼一楼 | 101、102 教室、办公室与走廊 | A1 | B1 | LAG 1 |
| 西翼二楼 | 201、202 教室、办公室与走廊 | A2 | B2 | LAG 2 |
| 东翼一楼 | 前台与校办、图书馆、门厅与出入口 | A3 | B3 | LAG 3 |

表中 `A1` 至 `B3` 为示例端口编号。三台接入交换机共有 6 条光纤上联，每台核心交换机占用 3 个接入侧光口。若每条链路采用常规双纤光模块（一芯发、一芯收），两端合计需要 **12 个光模块、12 芯在用光纤**（每个 IDF 占 4 芯；核心堆叠互联、服务器区、WLC 及学校路由器的连接另计）。

设计双上联时需重点确认以下三点：

1. **先明确核心冗余方式，不要把独立核心直接绑进同一个 LACP 组**：
   - **核心堆叠（本图方案）**：两台核心组成支持跨成员聚合的逻辑设备，每台接入交换机可把连向核心 A、B 的两条上联加入同一个 LACP（链路聚合控制协议）聚合组，三个聚合组彼此独立。
   - **独立核心 + MLAG**：若两台核心未堆叠，但仍希望两条上联同时聚合转发，须启用设备支持的多机箱链路聚合（MLAG）。
   - **独立三层上联或独立二层上联**：若改为两条独立三层上联并配合等价多路径（ECMP）转发，需重新确定终端网关与 DHCP 中继位置；若仅用两条独立二层上联，则由生成树（STP）按实例阻塞冗余路径，并另行配置网关冗余（如 VRRP/HSRP）。
   - **聚合前提**：两台核心必须向接入侧呈现一致的 LACP 系统标识与聚合参数。未协同的独立核心不能直接充当同一聚合组的对端。
2. **按“单链路故障后”的剩余带宽规划容量**：每组 `2 × 10 GbE` 在多条数据流哈希分布均匀时，单方向总带宽上限为 20 Gb/s；但受按流哈希机制限制，单条数据流通常最高只能用到单条链路的 10 Gb/s。本例需确认聚合组两端在仅剩一条活动链路时仍能正常转发，并实测验证剩余的 10 Gb/s 足以承载教学与考试高峰。
3. **区分“链路故障”“设备故障”与“共因故障”**：两条上联光纤应尽量走不同物理路由；如果共用同一桥架、配线架，或两台核心共用同一路供电，仍可能因一次施工或断电同时中断。若同一 IDF 内新增独立接入交换机，需为其单独规划双上联；若接入侧采用交换机堆叠，应将两条上联分别接在不同成员交换机上。

### 一台核心停机，哪些业务还能继续？

图中各 IDF 的上联有冗余，但校内服务器区只接核心 A，WLC 只接核心 B。验收时应分别确认**网络能否继续转发**和**师生能否正常上课**。

| 单独模拟的故障 | 图中仍可用的路径 | 现场必须额外确认 |
|---|---|---|
| 核心 A 停机 | 各 IDF 可经核心 B 转发，WLC 仍有有线连接 | 校内服务器区失联。需分别用已有租约的终端和一台无旧租约的设备测试取址、DNS 解析与认证，确认是否有可用的备用服务 |
| 核心 B 停机 | 各 IDF 可经核心 A 访问校内服务器区 | WLC 失联。需按实际无线转发模式，分别验证已连网终端、新接入终端及 AP 重新上线的表现 |
| 学校 WAN 中断 | 若本地依赖齐全，校内投屏、打印等业务仍可运行 | 本例没有备用出口。需确认远端应用的中断范围、模拟答卷的本地保存状态，以及线路恢复后的补交方式 |

本例假设任一台核心交换机可以独立承担网关和转发工作。学校路由器到两台核心交换机的连线仅表示物理连接。线路有备份时，仍需分别考虑服务器、认证服务和无线控制器的可用性。例如，服务器可分别连接两台核心交换机，或由独立的备用服务器提供服务。相关测试见 [T06、T07](https://www.google.com/search?q=acceptance.md%23%E8%81%94%E5%90%88%E9%AA%8C%E6%94%B6%E6%B8%85%E5%8D%95)。

## 交换机产品需求

选型时容易把“交换机自身能力”和“无线控制器（WLC）、认证服务器或学区网关的配合能力”混为一谈。下表按 13 个业务与运维场景拆清各自职责：选型前先确认流量实际经过哪些设备，再决定策略部署在哪里。

| 业务场景 | 接入交换机职责 | 核心交换机与配套系统职责 | 验收关注点 |
|---|---|---|---|
| 高密度无线教学 | 分别核对 AP 所需的端口速率（如 2.5 GbE）和供电等级（如 PoE+ / PoE++），持续监测端口利用率与供电状态 | 无线团队通过控制平台规划射频，AP 调度空口资源。按本地桥接或集中转发模式确认用户 VLAN 的终结位置 | 满班同时上线时，核对无线重传率、AP 上联是否丢包及是否出现供电降级 |
| 在线考试 | 监测上联队列丢包，按业务优先级执行 QoS（服务质量）标记与排队 | 核心交换机与学区 WAN 在潜在拥塞点执行一致的分类和排队策略 | 多班同时登录、拉取试题并交卷时，按考试平台标准核查完成率与延迟 |
| 跨网段投屏 | 清晰记录教室、AP、交换机端口与大屏的对应台账 | 核心或 WLC 按授权范围代理 mDNS（局域网组播发现），网关 ACL（访问控制列表）限定可访问目标 | 101 教室教师可正常投屏，未授权用户即便知道大屏 IP 也无法连接或控制 |
| 网络打印 | 明确标识共享打印机端口，将其划入指定业务 VLAN | 按角色发布 AirPrint 等打印服务，网关按设备策略放行 IPP / IPPS（网络打印协议） | 分别验证“能否搜到打印机”“能否实际出纸”和“未授权账号是否被拒绝” |
| 师生与访客隔离 | 支持有线 802.1X 认证、动态 VLAN 下发或基于角色的访问策略 | WLC 与 RADIUS 处理无线身份认证，三层网关限制跨网段互访 | 在同一位置切换教师、学生、访客账号，核对分到的网段、权限与策略命中日志 |
| 集中获取地址 | 在能看到原始客户端报文的接入路径启用 DHCP Snooping（防伪造服务器），并结合突发峰值设置限速 | 当 DHCP 服务器与客户端不在同一广播域时，在实际三层网关或指定代理上启用 DHCP Relay（中继），由服务器按网段发地址 | 分别验证开机高峰、租约续租和单条上联中断，排查超时、误限速丢包和地址池余量 |
| 摄像机与门禁 | 按端口分配 PoE 功率预算与供电优先级，隔离安防终端 | 网关仅放行录像平台、门禁控制及必要基础服务（如 NTP） | 在教学高峰期间回放监控录像，同时核对门禁刷卡记录与异常供电告警 |
| 环路防护与广播风暴抑制 | 终端边缘口按需启用 BPDU Guard（收到 BPDU 时按配置保护端口），按业务基线设风暴抑制阈值；组播视频另行核对 IGMP Snooping 与查询器 | 在禁止下游抢占根桥的指定端口评估 Root Guard，在预期持续收 BPDU 的根端口/备用端口评估 Loop Guard（本例按 Cisco 的互斥要求，分别配置在不同端口） | 分别模拟“边缘口收到 BPDU”“冗余口预期 BPDU 消失”和“广播超限”，核对保护动作、告警、影响范围与恢复条件 |
| 有线端口安全与防私接 | 优先启用有线 802.1X；仅对不支持认证的哑终端按需开放 MAC 认证旁路（MAB）并收紧权限；启用动态 ARP 检测（DAI）校验 ARP 报文 | RADIUS 下发受限角色；按平台核对 DAI 的校验依据。动态地址核对 DHCP Snooping 绑定，静态地址按设备支持情况配置静态绑定或 ARP 访问控制规则 | 拔线私接未授权电脑，确认无法访问受限资源；同时复测静态 IP 打印机以及交换机重启后尚未续租终端的连通性 |
| 零接触部署与快速换机 | 支持 ZTP（零接触部署）并核验配置来源与系统镜像；LLDP 邻居信息可用于辅助核对端口用途，但**不能仅凭设备自报身份就自动放开 Trunk** | 学区平台预先登记备机序列号、站点、端口模板和版本，同时准备好管理网络、配置备份及平台离线时的手工恢复方案 | 换机后核对上联聚合、VLAN、端口准入与 PoE，再实测 AP 入网、投屏和录像；并在管理平台不可达时验证离线回退流程 |
| 应急通话与 E911 | 保持电话端口供电和语音优先策略，维护端口与房间的准确台账；设备支持时可通过 LLDP-MED 向电话下发位置线索 | 语音团队与运营商按适用法规核对多线电话系统（MLTS）的 911 直拨、内部通知和可调度位置；分机移位后同步更新位置记录 | 按 [T13](https://www.google.com/search?q=acceptance.md%23%E8%81%94%E5%90%88%E9%AA%8C%E6%94%B6%E6%B8%85%E5%8D%95) 分项验证；**不能仅凭交换机已下发 LLDP-MED 位置，就认定接警端收到的地址正确** |
| 高可用性 | 每台接入交换机独立配置一个双成员 LACP 聚合组 | 核心堆叠支持跨成员聚合（独立核心可选 MLAG 方案） | 分别演练单条上联断开和单台核心故障，核对切换收敛时间、剩余容量与恢复状态 |
| 学区集中运维 | 通过 SNMPv3、Syslog 或遥测持续上报光功率、端口错误计数、PoE 负载与链路状态 | 统一时间同步、集中告警、配置定期备份与快速恢复 | 验证能否从一条告警直接定位到学校、IDF、端口和教室，并演练配置回滚 |

## 四类关键能力场景

以下四类高频场景集中体现了校园网对交换机与配套系统的核心功能要求（其中的班额、时间窗口和功率数值仅作需求建模示例）。

### 1. 跨 VLAN 发现与实际连接

以教师无线（VLAN 30）、有线教学设备（VLAN 10）和办公设备（VLAN 20）为例：教师在 101 教室上课，需要同时使用本教室大屏和一台共享打印机。本例通过 DNS-SD（基于 DNS 的服务发现）发布服务，并借助 mDNS 在本地链路上组播查询；跨越 VLAN 时，由支持策略过滤的服务发现网关按授权范围代理转发记录。注意：**“搜到设备”和“连上设备”是两步**，发现设备后，投屏与打印仍需分别建立业务连接。

| 测试步骤 | 预期结果 | 异常时优先排查 |
|---|---|---|
| 教师端搜索大屏和打印机 | 只显示 101 大屏与获授权的共享打印机，不出现未授权的 102 大屏 | 服务注册状态、mDNS 缓存、查询来源网段及发布范围策略 |
| 发起实际投屏并打印一页测试页 | 投屏画面正常，打印机成功出纸 | 目标 IP 可达性、业务端口、网关 ACL 及大屏接收端授权 |
| 分别测试“正常关闭服务”与“意外断电离线” | 正常关闭时核对 TTL 为 0 的告别报文及缓存清理；意外断电可能不发告别报文，需核对缓存到期或主动探测清理的耗时 | 服务实例状态、剩余 TTL 与客户端本地缓存 |

### 2. 教室级授权与隔离

当全校教师共用同一个无线网段（VLAN 30）时，单靠 VLAN 划分无法区分 101 和 102 教室的权限。参考做法是将“教师身份”与“授课教室”绑定，再映射到允许控制的大屏。虽然 AP 关联位置可辅助判断教师所在房间，但邻室无线信号穿墙或终端漫游可能造成误判，因此不能单靠 AP 位置做强授权。

| 测试身份 | 101 大屏 | 102 大屏 | 教师共享打印机 |
|---|---|---|---|
| 获得 101 授课授权的教师 | 允许 | 拒绝 | 允许 |
| 获得 102 授课授权的教师 | 拒绝 | 允许 | 允许 |
| 学生或访客 | 拒绝 | 拒绝 | 拒绝 |

上表以教师无线终端为例。实施前先确认服务发现网关能否按“用户或会话”精细过滤返回清单：如果网关只能按整个 VLAN 发布服务，便无法单靠该网关给同网段的两名教师返回不同清单，此时必须调整发现策略或细分网段，并在大屏接收端单独校验访问权限。

对表中每一项“拒绝”，都必须同时测试**搜不到（服务发现受阻）**和**连不上（直接输入 IP 访问也被拦截）**。需要注意：如果两台设备位于同一个 VLAN（二层广播域）内，它们之间的直接通信不会经过三层网关，网关 ACL 也就无法拦截；此时必须在接入交换机端口、无线侧（开启客户端隔离）或大屏接收端上实施隔离。最后，用代课教师的临时权限验证授权变更与撤销，确认撤权后旧的服务发现记录和已有会话均按规定失效。

### 3. DHCP 集中上线

以四间教室各 30 台 Chromebook 在同一个 60 秒窗口内开机上网为例：共 120 台终端，平均每秒 2 台发起接入。但实际课堂中，学生往往在几秒内集中开盖，且伴随无线重传，**“每秒接入的终端数”和“每秒收到的 DHCP 报文数”是两个完全不同的指标**——一台终端首次取址就会交互多条报文，失败重试还会进一步放大报文量。因此不能用平均值估算，应在实际限速点按端口实测报文峰值（包/秒），再设定限速阈值和突发余量。

1. **先确认无线转发模式，找准检查点**：如果 AP 采用“本地桥接”，接入交换机端口能直接看到客户端的原始 DHCP 报文；如果采用“集中隧道转发”（流量封装后直达 WLC），接入端口只能看到外层隧道包。必须在解封装后能看到原始报文的位置检查防护能力——只信任合法 DHCP 服务器或中继应答进入的方向，并验证上联切换时客户端绑定表能正确保留或重建。
2. **按租约状态分组测试，并叠加单链故障**：无旧租约的新机记录从 `DHCPDISCOVER` 到 `DHCPACK` 的完整取址耗时；带旧租约重启和在线续租的设备往往直接发送 `DHCPREQUEST`，应将两类分开计时。随后在单条上联中断状态下重复上述测试，并与无线关联、身份认证、DNS 解析耗时分开统计。
3. **输出完整指标，避免归因混淆**：报告成功终端数、总尝试数、[成功样本的 P95 耗时](https://www.google.com/search?q=acceptance.md%23%E9%AA%8C%E6%94%B6%E8%AE%B0%E5%BD%95%E5%8F%A3%E5%BE%84)（只统计成功样本，失败和超时另列）、超时数、因限速被丢弃的报文数以及地址池剩余容量；逐项核对分到的 VLAN、默认网关和 DNS，避免把认证失败误算成 DHCP 超时。

### 4. PoE 功率与供电降级

PoE 预算按供电端（PSE）为各端口预留的功率逐台核算。以一个独立的高密度 IDF 为例：假设接入 8 台 AP（按 PoE+ 每口预留 30 W）和 6 台摄像机（按 IEEE 802.3af 标准每口预留 15.4 W），则端口基础总预算为 `8 × 30 + 6 × 15.4 = 332.4 W`；再预留 20% 冗余余量，目标为 `332.4 × 1.2 = 398.88 W`，向上取整后，交换机可用 PoE 预算至少需 **399 W**。

*（注：上述设备数量仅为独立演算示例，与前文精简拓扑图无关。实际预留值应以设备规格、供电等级和交换机分配模式为准，IP 电话和门禁等受电负载也需一并计入；选配 UPS 时，还应加上交换机自身功耗、电源转换损耗及其他受保护设备的实际输入功率。）*

- **正常供电**：核对单端口功率等级、整机可用预算、协商结果与实际运行峰值，确认 AP 没有因供电不足自动关闭部分射频或降速运行。
- **降级供电**：若要求双电源交换机在单个电源模块失效后继续运行，需按故障后剩余可用预算核对“必须保活的设备清单”，并在实验环境或维护窗口中验证端口供电优先级和告警上报。
- **恢复供电**：演练批量重新上电过程，核对 AP 重新注册、摄像机恢复录像的时长，并验证 UPS 在整机满载下的实际续航时间。

## 典型扩展场景

除常规上课与分班考试外，学校可结合实际情况将以下四类高频高风险场景纳入规划与验收：

### 1. 体育馆 / 礼堂 / 食堂高密集会与集中大考

以 300–800 人的集会或集中考试为例，规划前先区分**到场总人数**和**实际同时联网终端数**，再按座位分布、终端支持频段和业务负载实测。结合射频勘测确定天线选型、信道规划、发射功率与 AP 数量，重点核查同频干扰、无线广播/组播空口占用，以及学生与访客 VLAN 的 DHCP 地址池可用租约。

### 2. 1:1 Chromebook 暑期与开学批量初始化（Staging / White-glove）

暑期或开学前，技术团队常在图书馆或体育馆分批为 Chromebook 办理企业注册并拉取系统更新。第一步应先用少量新机验证**无校内证书的设备能否接入临时注册网络并领取证书**；随后按每批台数、批次间隔和旧租约回收周期核算地址池，并安排错峰更新或出口限速，防止挤占同期办公或课程带宽。批量初始化完成后，及时切回正式网络并确认临时注册通路已关闭。

### 3. 断网下的校内应急广播、铃声与一键封锁（IP Paging / Bell / Lockdown）

当学校 WAN 中断时，校内广播、打铃和门禁还能保留哪些功能，取决于控制器部署位置、云端认证依赖和备用供电。学校应与设施、安全团队逐项确认**本地控制方式、断网降级行为和人工替代流程**。所有测试均须在隔离环境使用测试扬声器、模拟门禁和测试控制器完成，严禁误触发全校广播、真实门锁或外部报警联动。

### 4. 活动板房教室（Portable Classrooms）与远端区域延伸

新增活动板房教室时，先勘测光纤路由、物理距离、机柜温湿度环境与供电条件，再决定光缆防护方式和交换机工作温度等级。若施工条件受限，可评估点对点无线网桥（PtP）的视距、干扰、天气衰减与实际可用带宽；如计划将其用作考场，应提前按 [T02、T03、T06](https://www.google.com/search?q=acceptance.md%23%E8%81%94%E5%90%88%E9%AA%8C%E6%94%B6%E6%B8%85%E5%8D%95) 实测，并按校方预案明确回传中断时的备用路径或考场。

## 业务分区示例



第 37 页说明设备的物理连接，第 38 页按列说明访问路径。图中只列出各类终端的一项操作。身份认证、取址和域名解析等依赖服务按需开放。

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

## E-Rate 资助与采购边界

学区编制设备清单（BOM）时，应按服务用途和资助年度逐项核对 E-Rate 资格。同一套拓扑可能同时涉及两类服务，也可能包含需由学区自行承担的费用。

| 采购环节 | 本架构中的典型项目 | 申报时要核对什么 |
|---|---|---|
| **Category 1（C1）** | 学区 WAN、互联网接入、租用点亮光纤或暗光纤、自建宽带网络 | C1 不占用 C2 五年预算。征求租用暗光纤报价时还要征求点亮光纤报价，自建网络也要征求第三方网络服务报价，并充分评估所有符合要求的投标 |
| **Category 2（C2）** | 用于校内宽带分配的交换机、AP、WLC、布线、UPS，以及托管内部宽带服务（MIBS）和内部连接基本维护（BMIC） | 按 FY2026、FY2027 清单，支持合格内部连接设备的软件补丁、远程技术支持和远程配置归入内部连接（IC）。现场维修、线缆维护及到场执行的维护性配置变更归入 BMIC |
| **成本分摊** | 摄像机、门禁、IP 电话、应急广播扬声器、Chromebook 及超出基础防护范围的高级安全功能 | 单列不合格成本。混合用途的设备和服务应按合理、可核验的依据分摊，保留报价明细与计算记录。符合 USAC 附带使用例外的项目按相应规则处理 |
| **竞标与申请** | FCC Form 470 公开征求报价，选定供应商后通过 Form 471 申请资金 | 先核实是否适用竞标豁免。需竞标时，Form 470 与招标文件（RFP，如有）须同时公开至少 28 天，实质性变更后重新计时。评标时，**合格产品与服务的价格**权重须高于其他任一单项 |
| **资产管理** | 受资助设备的安装与跨校调拨 | 在学区台账中登记设备和实际安装位置。移机前核对接收校点资格与[设备调拨规则](https://www.google.com/search?q=https%3A%2F%2Fwww.usac.org%2Fe-rate%2Fapplicant-process%2Fbefore-youre-done%2Ftransfer-of-equipment%2F)，留存调拨原因和位置变更记录 |

**FY2026–2030 的 C2 五年预算按折扣前金额计算。** 学区一般取以下两项中较高的金额，即全日制学生总数 × 201.57 美元，或符合条件的学校数 × 30,175 美元。有 10 所或更少学校的学区也可先逐校取两者中的较高值，再加总。预算由学区在合格校点间统筹分配，实际资助额还取决于核准费用和折扣率。

**CIPA 认证**适用于申请 C1 互联网接入或任何 C2 服务折扣的学校。仅申请不含互联网接入的电信服务时，按 USAC 规定核对不适用条件。详见[美国学校的政策与参考资料](https://www.google.com/search?q=acceptance.md%23%E7%BE%8E%E5%9B%BD%E5%AD%A6%E6%A0%A1%E7%9A%84%E6%94%BF%E7%AD%96%E4%B8%8E%E5%8F%82%E8%80%83%E8%B5%84%E6%96%99)。


## 系统能力与实施优先级

| 系统能力 | 业务要求 | 设计依据 | 验收时观察的结果 |
| --- | --- | --- | --- |
| 有线接入 | 固定设备联网与供电 | 点位清单、端口速率与供电等级 | 教室设备可同时上线。电源失效后，指定设备仍按约定运行。 |
| 无线接入 | 师生集中登录与移动 | 座位、并发人数和现场信道条件 | 普通教室与集中考场分别记录登录耗时、重试率和业务完成情况。 |
| 校内主干 | 教学与录像共用上联 | 光纤终点、核心与上联冗余 | 中断一条上联后，测量剩余路径负载和受影响的服务。 |
| 校际互联与出口 | 多校同时访问云应用 | 各校回传与过滤后的出口容量 | 分别记录学校和学区出口的上下行负载，核实流量去向。 |
| 基础服务与准入 | 终端取得地址并按身份访问 | 认证、地址分配和域名解析的位置 | 新终端可完成登录。访客无法访问内部业务或管理接口。 |
| 集中运维 | 同一学区分校执行变更 | 学校分组、管理员权限和告警记录 | 可定位异常学校与端口，单校试点失败时可停止后续下发。 |
| 设备与授权管理 | 设备更换、升级与续订 | 配置备份、版本和订阅条款 | 设备可恢复配置，已确认订阅到期后保留的功能和支持范围。 |

**基础能力**覆盖终端接入、身份和地址服务、访问控制、供电、状态监测与配置恢复。学校逐项确认日常业务能否完成。

**按条件配置的能力**取决于终端规格、物理布线和可接受的故障范围。例如，接入点的供电模式会改变可用端口速率，校内双上联还需核对两条线路的实际走向。学区采购明确要求的能力按该项目的要求验收。

**运维改进**聚焦多校分批变更、异常定位和恢复。建议同时记录变更影响的校点数、定位耗时和恢复耗时。对不支持 802.1X 的终端，登记设备与接入位置，限制能访问的服务并复核例外期限。

## 主流方案与授权模式对照

订阅到期与管理平台失联是两种独立事件。下表区分管理权限、设备转发和技术支持。具体合同与软件版本决定实际适用范围。

| 方案 | 主要功能 | 授权与部署条件 | 学区运维要求 |
|---|---|---|---|
| Cisco Catalyst / Meraki | Catalyst 支持 mDNS 服务发现控制，Meraki 提供跨校集中管理 | [Meraki Subscription](https://www.google.com/search?q=https%3A%2F%2Fdocumentation.meraki.com%2FPlatform_Management%2FProduct_Information%2FMeraki_Licensing%2FSubscription_Licensing%2FSubscription_-_License_Compliance_Cloud_Experience) 授权不合规且超过 30 天宽限期后，设备继续转发，管理受限 | Co-Term 与按设备授权的到期规则需分别核算 |
| HPE Aruba | AirGroup 控制跨网段服务发现，Central 集中管理设备 | [Central 2.5.3](https://www.google.com/search?q=https%3A%2F%2Farubanetworking.hpe.com%2Ftechdocs%2FArchived%2Fcentral%2F2.5.3%2Fcontent%2Fnms%2Fsubscriptions%2Fkey-management.htm) 的设备授权过期后，平台不再管理该设备 | 本地管理能力取决于设备系列和运行模式 |
| HPE Juniper Mist | 无线体验指标与 Marvis 辅助定位接入异常 | [Mist 订阅说明](https://www.google.com/search?q=https%3A%2F%2Fwww.juniper.net%2Fdocumentation%2Fus%2Fen%2Fsoftware%2Fmist%2Fmist-management%2Ftopics%2Fconcept%2Fsubscription-faq.html) 指出，到期后网络继续运行，已到期订阅不再获得相应支持 | 各类服务的订阅数量与期限需分别统计 |
| Extreme Networks | ExtremeCloud IQ 集中管理，Fabric Connect 支持园区逻辑分段 | [ExtremeCloud IQ 23r5](https://www.google.com/search?q=https%3A%2F%2Fdocumentation.extremenetworks.com%2FXIQ%2F23r5%2Flicensing%2Fdownloads%2FExtremeCloud%2520IQ%2520Licensing.pdf%23page%3D17) 提供订阅到期通知 | 管理平台和附加功能的授权范围分别登记 |
| RUCKUS | [BeamFlex](https://www.google.com/search?q=https%3A%2F%2Fwww.ruckusnetworks.com%2Ftechnologies%2Fwifi%2Fbeamflex%2F) 自适应天线与 RUCKUS One 集中管理 | 射频功能与管理订阅分别核算 | 礼堂和体育馆的容量还受信道复用、客户端和并发负载影响 |
| Ubiquiti UniFi | 设备集中配置与管理 | [UniFi 自托管](https://www.google.com/search?q=https%3A%2F%2Fhelp.ui.com%2Fhc%2Fen-us%2Farticles%2F34210126298775-Self-Hosting-UniFi) 支持在自有服务器上运行管理软件 | 自托管需要主机维护、备份与恢复能力 |

## 设计参考

- [HPE Aruba Networking · LAN Topologies](https://www.google.com/search?q=https%3A%2F%2Farubanetworking.hpe.com%2Ftechdocs%2FVSG%2Fdocs%2F010-campus-design%2Fesp-campus-design-041-lan-design-topologies%2F)：说明两层校园网架构、集中光纤回传及多机箱聚合（MLAG）的适用条件。
- [Newhall School District · RFP 22-01（正文第 4 页起，PDF 第 5 页）](https://www.google.com/search?q=https%3A%2F%2Fpublicdata.usac.org%2FSL%2FPrd%2FForm470%2F350360%2F220021723%2FRFP%252022.01%2520WAN%2520and%2520Internet%2520Access.pdf%23page%3D5)：记录了美国学区 IDF 至 MDF 光纤主干与学区集中互联网出口的现网环境。本项目拓扑为独立设计示例，并非复刻该学区设备清单。
- [RFC 6762 · mDNS](https://www.google.com/search?q=https%3A%2F%2Fwww.rfc-editor.org%2Frfc%2Frfc6762.html) 与 [RFC 6763 · DNS-SD](https://www.google.com/search?q=https%3A%2F%2Fwww.rfc-editor.org%2Frfc%2Frfc6763.html)：分别定义本地链路组播解析与服务发现；[RFC 2131 · DHCP](https://www.google.com/search?q=https%3A%2F%2Fwww.rfc-editor.org%2Frfc%2Frfc2131.html) 第 4.4 节说明 IPv4 客户端的取址、重启与续租流程。
- [HPE Aruba Networking · PoE 规划与实施指南](https://www.google.com/search?q=https%3A%2F%2Farubanetworking.hpe.com%2Ftechdocs%2Fhardware%2Faccessories%2FPower_Over_Ethernet_Guide-AOS-CX.pdf)：详解端口功率分配、整机预算核算与供电优先级配置。
- [Cisco · STP Loop Guard](https://www.google.com/search?q=https%3A%2F%2Fwww.cisco.com%2Fc%2Fen%2Fus%2Fsupport%2Fdocs%2Flan-switching%2Fspanning-tree-protocol-stp-8021d%2F218321-configure-stp-with-loop-guard-and-bpdu-s.html)：说明 Loop Guard 与 Root Guard 的适用端口及互斥限制。
- [RFC 7113](https://www.google.com/search?q=https%3A%2F%2Fwww.rfc-editor.org%2Frfc%2Frfc7113.html)、[RFC 7610](https://www.google.com/search?q=https%3A%2F%2Fwww.rfc-editor.org%2Frfc%2Frfc7610.html) 与 [RFC 4890](https://www.google.com/search?q=https%3A%2F%2Fwww.rfc-editor.org%2Frfc%2Frfc4890.html)：分别讨论 IPv6 的 RA Guard、DHCPv6-Shield 与 ICMPv6 过滤策略。
- [USAC · 年度合格服务清单](https://www.usac.org/e-rate/applicant-process/before-you-begin/eligible-services-list/)、[FY2027 清单第 9–11 页](https://www.google.com/search?q=https%3A%2F%2Fwww.usac.org%2Fwp-content%2Fuploads%2Fe-rate%2Fdocuments%2Fresources%2FDA-26-1220A1.pdf%23page%3D9)及 [C2 预算计算](https://www.usac.org/e-rate/applicant-process/applying-for-discounts/category-two-budget/)。申报以对应资助年度的清单为准。
- USAC 采购规则可查阅[成本分摊](https://www.google.com/search?q=https%3A%2F%2Fwww.usac.org%2Fe-rate%2Fapplicant-process%2Fbefore-you-begin%2Feligible-services-overview%2Fcost-allocations-for-services%2F)、[竞标豁免](https://www.google.com/search?q=https%3A%2F%2Fwww.usac.org%2Fe-rate%2Fapplicant-process%2Fcompetitive-bidding%2Fcompetitive-bidding-exemptions%2F)、[28 天等待期](https://www.google.com/search?q=https%3A%2F%2Fwww.usac.org%2Fe-rate%2Fapplicant-process%2Fcompetitive-bidding%2F28-day-waiting-period%2F)及[供应商评选](https://www.google.com/search?q=https%3A%2F%2Fwww.usac.org%2Fe-rate%2Fapplicant-process%2Fselecting-service-providers%2F)。
- [联合验收计划中的政策与参考资料](https://www.google.com/search?q=acceptance.md%23%E7%BE%8E%E5%9B%BD%E5%AD%A6%E6%A0%A1%E7%9A%84%E6%94%BF%E7%AD%96%E4%B8%8E%E5%8F%82%E8%80%83%E8%B5%84%E6%96%99)：汇总美国校园多线电话（E911）、学生隐私（FERPA）与内容过滤（CIPA）的核对依据。

## 角色、业务与拓扑图索引

下表按主稿页码列出配套图。七个厂商方案根据公开案例重绘，简图省略了部分链路。设备选型和冗余方式以案例披露范围为准。

| 主稿页码 | 配套图 | 图示范围 |
|---|---|---|
| 11 | [校园角色与终端分层图](https://www.google.com/search?q=diagrams%2Froles.png) | 六类人员与固定设备的接入、授权和服务示例，纵线表示对应关系 |
| 37 | [单栋高中网络总图](https://www.google.com/search?q=k12-overview.png) | 学区出口、双核心与各区接入设备 |
| 38 | [校园逻辑访问路径](https://www.google.com/search?q=diagrams%2Flogical-access.png) | 终端、网段、网关、业务与操作权限 |
| 39 | [教学区、公共场馆与远端设施的接入分图](https://www.google.com/search?q=diagrams%2Fcampus-scenes.png) | 教学区、公共场所和远端设施共用双核心与学区出口 |
| 40 | [三个配线间的双上联](https://www.google.com/search?q=k12-campus.png) | 接入交换机分别连接两台核心交换机 |
| 46 | [Cisco · West Ada](https://www.google.com/search?q=diagrams%2Fwest-ada.png) | Catalyst 核心与 Meraki 接入层，分阶段迁移管理平台 |
| 47 | [HPE Aruba · Pflugerville ISD](https://www.google.com/search?q=diagrams%2Fpflugerville.png) | CX 交换网络与 ClearPass 准入，数据中心采用 CX 10000 |
| 48 | [Juniper Mist · Dalton Public Schools](https://www.google.com/search?q=diagrams%2Fdalton.png) | EX4600、EX4300 和 EX3400 分担核心、汇聚和接入职责 |
| 49 | [Extreme Networks · Green Bay Area](https://www.google.com/search?q=diagrams%2Fgreen-bay.png) | Extreme Fabric 划分访问范围，NAC 控制设备准入 |
| 50 | [RUCKUS · St. Martin Parish](https://www.google.com/search?q=diagrams%2Fst-martin.png) | 校内汇聚、城域光纤和双数据中心，RUCKUS One 统一管理 |
| 51 | [Ubiquiti UniFi · Lakeland](https://www.google.com/search?q=diagrams%2Flakeland.png) | EFG 网关和双核心连接配线间，教学与安防共用网络 |
| 52 | [Fortinet · Encinitas Union](https://www.google.com/search?q=diagrams%2Fencinitas.png) | FortiGate 管理有线、无线设备，FortiVoice 提供语音服务 |

### 业务补充简图

[校园业务分类树](https://www.google.com/search?q=diagrams%2Fbusiness.png)和以下 14 张简图供单独查阅，按使用地点或操作列举业务细节。主稿第 18 页按网络需求归纳业务，后续按校内接线和出口位置选择拓扑。

| 简图 | 说明 |
|---|---|
| [普通教室接入与供电](https://www.google.com/search?q=diagrams%2Fclassroom.png) | 3 个接入端口与 2 个 PoE 端口，虚线为无线连接 |
| [跨教室投屏权限](https://www.google.com/search?q=diagrams%2Fcasting.png) | 发现记录与实际连接分开控制，橙色虚线为拒绝连接 |
| [图书馆共享打印](https://www.google.com/search?q=diagrams%2Fprinting.png) | 学生提交、馆员管理、访客隔离，橙色虚线为禁止访问 |
| [共享平板换班](https://www.google.com/search?q=diagrams%2Ftablets.png) | 作业保存和账号登录共用无线接入与出口 |
| [新机注册](https://www.google.com/search?q=diagrams%2Fenrollment.png) | 同一台设备在注册前后分别进入受限网络和学生网 |
| [实验室批量更新](https://www.google.com/search?q=diagrams%2Fupdates.png) | 箭头为数据方向，外网流量从 60 GB 降至约 2 GB 的模型 |
| [开放日访客](https://www.google.com/search?q=diagrams%2Fguest.png) | 同一接入点连接不同网段，访客不能连接校内打印服务 |
| [礼堂家长会](https://www.google.com/search?q=diagrams%2Fauditorium.png) | 讲台使用网线，观众席通过无线接入，两者共用上联 |
| [体育馆活动](https://www.google.com/search?q=diagrams%2Fgym.png) | 比赛日看台与考试日场地中央的接入位置 |
| [食堂收银隔离](https://www.google.com/search?q=diagrams%2Fcafeteria.png) | 收银后台与学生上网分离，橙色虚线为禁止访问 |
| [活动板房回传](https://www.google.com/search?q=diagrams%2Fportables.png) | 楼间光纤与无线网桥为两种备选方式，虚线为点对点无线链路 |
| [停车场安防](https://www.google.com/search?q=diagrams%2Foutdoor.png) | 室外机柜本地供电，光纤回传视频 |
| [电话移位](https://www.google.com/search?q=diagrams%2Fphone.png) | 分机移位前后的交换机端口和房间位置记录 |
| [校内停电](https://www.google.com/search?q=diagrams%2Fbackup-power.png) | 配线间和主机房的两处备用电源及电话外呼路径 |

### 补充图与参考资料

下列三张图单独保留，供查阅双核心接线、服务发现和其他学区的管理方式。

- [HPE Aruba VSX 双核心](https://www.google.com/search?q=diagrams%2Fvsx.png)依据 [HPE Aruba Networking 两层园区指南](https://www.google.com/search?q=https%3A%2F%2Farubanetworking.hpe.com%2Ftechdocs%2FVSG%2Fdocs%2F010-campus-design%2Fesp-campus-design-041-lan-design-topologies%2F) 和 [VSX 保活说明](https://www.google.com/search?q=https%3A%2F%2Farubanetworking.hpe.com%2Ftechdocs%2FAOS-CX%2F10.18.xxxx%2FHTML%2FVSX%2Fpreventing-traffic-loss%2Fkeepalive.html)。图中省略独立的三层保活路径。
- [Cisco 与 Aruba 服务发现](https://www.google.com/search?q=diagrams%2Fmdns.png)依据 [Cisco Catalyst 9800 mDNS Gateway](https://www.google.com/search?q=https%3A%2F%2Fwww.cisco.com%2Fc%2Fen%2Fus%2Ftd%2Fdocs%2Fwireless%2Fcontroller%2F9800%2F26-1%2Fconfiguration-guide%2Fwl-26-1-cg%2Fmdns%2Fintro-mdns-gateway.html) 和 [ArubaOS 8 AirGroup](https://www.google.com/search?q=https%3A%2F%2Farubanetworking.hpe.com%2Ftechdocs%2FArubaOS%2Foxygen%2FAOS-8%2520Consolidated%2520User%2520Guide%2Fairgroup%2Fairgroup-solution.html)。Cisco 图示采用无线服务端，位置过滤仍可能返回有线服务。投屏权限还需由网关与接收端控制。
- [Prosper ISD 有线与无线管理](https://www.google.com/search?q=diagrams%2Fprosper.png)依据 [Juniper 的 Prosper ISD 案例，第 2 页](https://www.google.com/search?q=https%3A%2F%2Fwww.juniper.net%2Fcontent%2Fdam%2Fwww%2Fassets%2Fcase-studies%2Fus%2Fen%2F2025%2Fprosper-independent-school-district-case-study.pdf%23page%3D2)。管理关联不表示业务流量经过云端。
