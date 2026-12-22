# 美国 K–12 学区与校园网络分层设备表

[系统总览](README.md) · [校内接线详图](k12-campus.png) · [上联端口表](links.csv) · [下载设备表 CSV](equipment.csv)

![学区集中出口、高中双核心及三个接入区的上联与终端](k12-overview.svg)

[宽屏矢量图](k12-overview.svg) · [高清 PNG](k12-overview.png)

第 37 页全图按设备位置分为四个区域。校内网络按功能分为核心层和接入层。无线控制、地址分配、认证和设备管理可以服务多个区域。以下型号来自不同的公开招标、部署案例和厂商验证方案，横线表示未指定型号。

## 01 学区上网出口与学校路由器

各校通过学区广域网连接同一个互联网出口。学校路由器位于校内核心交换机与学区广域网之间。

| 位置或功能 | 设备或服务 | 主要职责 | 型号或平台示例 |
|---|---|---|---|
| 互联网侧 | 云端应用平台与身份服务 | 向各校提供在线应用，核验用户身份并开放获准使用的资源。 | — |
| 外网接入 | 互联网专线 运营商接入设备 | 把学区网络接入互联网，承载各校的上行和下行流量。 | — |
| 学区出口 | 下一代防火墙 内容过滤服务 | 按照学区的上网规则放行或拦截访问请求，过滤内容并记录日志。 | Palo Alto PA-3430 学区招标参考 |
| 学区广域网 | 校际线路与线路终端 | 连接各校与学区中心，传输校际数据和各校的上网流量。 | — |
| 学校出口 | 学校路由器 1 台 连接核心 A、B | 向外连接学区广域网，向内连接学校主机房的两台核心交换机。 | Cisco C8200 厂商验证方案 |

学校路由器位于学校主机房。图中学校经学区统一上网，因此学校路由器与学区防火墙分别承担校际转发和上网访问控制。运营商交付设备和路由器可以合并。

Calallen ISD 邀标文件列出两台 PA-3430 或等效设备。图中只表示防火墙功能，不限定数量或过滤授权。Cisco 表 2 中的 C8200 仅为设备角色参考。

资料来源  [publicdata.usac.org](https://publicdata.usac.org/EPC/Prd/Form470/260015732/141626/20971285-26_Calallen%20ISD%20C2%20RFP%20Firewall%20Replacement_Final.pdf#page=15) · [www.cisco.com](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/network-transform-lab-valid-so.html) · [publicdata.usac.org](https://publicdata.usac.org/SL/Prd/Form470/350360/220021723/RFP%2022.01%20WAN%20and%20Internet%20Access.pdf#page=5)

## 02 学校主机房

核心交换机把各区的上网流量送到学校路由器。无线控制器管理全校的无线接入点。

| 位置或功能 | 设备或服务 | 主要职责 | 型号或平台示例 |
|---|---|---|---|
| 校内核心层 | 核心交换机 2 台 两台堆叠运行 | 汇集各区流量，转发不同网段之间的数据，并执行访问规则。 | Cisco C9500-24Y4C-EDU 学区招标参考 |
| 无线管理 | 无线控制器（WLC） | 统一管理各区无线接入点，配置无线网络名称、接入权限和漫游策略。 | Cisco 9800-L 厂商验证方案 |
| 地址与解析 | 地址分配服务与域名解析服务 | 为设备分配网络地址（DHCP），将域名解析为 IP 地址（DNS）。 | — |
| 身份认证 | 认证服务器与准入系统 | 验证用户和设备的身份，按角色授予网络访问权限。 | — |
| 校内存储 | 文件服务器与录像平台 | 保存校内文件和监控录像，按权限提供文件访问和录像回放。 | AXIS Camera Station Pro 录像平台部署案例 |

学校路由器的校内一侧连接核心交换机 A 和 B。核心交换机负责转发数据。无线控制器管理无线接入点，地址、认证和存储服务可以由虚拟机提供。

本例服务器只接核心 A，无线控制器只接核心 B。两台核心交换机之间的连接不等于每项服务都有两条线路。

Godfrey-Lee 列出两台 C9500-24Y4C-EDU 或等效设备。该招标不证明其采用本图堆叠方式。需另核对虚拟堆叠支持、互联端口和双主检测。Norwood 的 UPS 仅作历史示例。

资料来源  [www.godfrey-lee.org](https://www.godfrey-lee.org/downloads/_news_/rfpne_godfrey_lee_fy24.pdf#page=18) · [www.cisco.com](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/network-transform-lab-valid-so.html) · [www.axis.com](https://www.axis.com/customer-story/mulvane-visitor-management-for-schools) · [arubanetworking.hpe.com](https://arubanetworking.hpe.com/techdocs/VSG/docs/010-campus-design/esp-campus-design-041-lan-design-topologies/)

## 03 各区配线间与无线接入

配线间的交换机通过光纤连到主机房，通过网线连接附近的终端和无线接入点，并为部分设备供电。

| 位置或功能 | 设备或服务 | 主要职责 | 型号或平台示例 |
|---|---|---|---|
| 有线接入层 | PoE 接入交换机 本例每区 1 台 | 连接有线终端和无线接入点，控制入网权限，并通过网线为设备供电。 | Catalyst 9300 PoE 厂商验证方案 |
| 无线接入层 | 无线接入点（AP） | 为无线设备提供 Wi-Fi 连接，把数据转发到有线网络。 | Cisco C9136（验证） Juniper AP45（部署） |
| 光纤上联 | 6 条光纤线路 12 个光模块 | 连接各区交换机和两台核心交换机。每条光纤线路两端各用一个模块。 | Cisco SFP-10G-SR 多模光纤示例 |
| 分区汇聚 | 汇聚交换机 本例无需另设 | 各区光纤无法直达主机房时，在区域机房汇集流量后送往核心交换机。 | — |
| 配线间供电 | 配电设备与 备用电源（UPS） | 为交换机配电。停电后，备用电源可暂时维持交换机和所接设备的供电。 | APC SMX1500RM2U 历史招标参考 |

三台接入交换机分别接到两台核心交换机，共用六条光纤线路和十二个光模块。采用双纤模块时共需十二芯光纤。

无线接入点通过网线连接附近的接入交换机，部署位置取决于无线覆盖和同时接入的设备数。Cisco C9136 和 Juniper AP45 来自不同的方案。

Cisco 接入交换机与无线接入点见验证方案。光模块和备用电源为公开招标示例。

资料来源  [www.cisco.com](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/network-transform-lab-valid-so.html) · [www.juniper.net](https://www.juniper.net/content/dam/www/assets/case-studies/us/en/2025/prosper-independent-school-district-case-study.pdf#page=2) · [publicdata.usac.org](https://publicdata.usac.org/SL/Prd/Form470/336977/170048246/Norwood%20-%20RFPC2%20Network%20Infrastructure%20%282%29.pdf#page=11) · [www.godfrey-lee.org](https://www.godfrey-lee.org/downloads/_news_/rfpne_godfrey_lee_fy24.pdf#page=18)

## 04 教室与公共区域

教室和公共区域的终端通过网线或 Wi-Fi 接入校园网。学区可统一管理各校的终端和网络设备。

| 位置或功能 | 设备或服务 | 主要职责 | 型号或平台示例 |
|---|---|---|---|
| 普通教室 | 教师机、交互大屏 学生 Chromebook | 教师机控制授权的大屏，学生机连接教学平台，收发课程资料。 | — |
| 办公与图书馆 | 办公电脑、检索机 网络打印机 | 办公电脑处理校务，检索机查询馆藏，打印机接收授权的打印任务。 | — |
| 走廊与入口 | 网络摄像机、门禁 控制器与读卡器 | 摄像机向录像平台发送视频，门禁控制器核验通行权限并记录进出事件。 | AXIS Secure Entry 门禁管理组件 |
| 终端管理 | 设备管理平台与证书服务 | 登记设备、发放证书、安装应用，设备停用时撤销授权。 | Meraki Systems Manager iPad 管理案例 |
| 网络管理 | 有线与无线网管 日志与告警平台 | 监测交换机、无线接入点和链路状态，汇总各校告警并定位故障。 | Juniper Mist Wired / Wireless Assurance |

教室和公共区域的设备通过有线或无线方式接入。终端管理平台维护设备配置，网络管理平台维护连接状态，两者可以集中部署。

Mulvane 的案例使用 AXIS Camera Station Pro 与 Secure Entry，未据此推断摄像机、门禁控制器型号。Reading 的案例为 iPad 管理，不能直接外推至 Chromebook。

Prosper ISD 使用 EX4400、EX4650、AP43、AP45、AP63 及 Mist 管理服务。案例未给出每个机房的逐端口连接。不同来源的设备应分别核对授权与兼容性。

资料来源  [www.axis.com](https://www.axis.com/customer-story/mulvane-visitor-management-for-schools) · [meraki.cisco.com](https://meraki.cisco.com/lib/pdf/meraki_k-12_overview_solution_guide.pdf#page=5) · [www.juniper.net](https://www.juniper.net/content/dam/www/assets/case-studies/us/en/2025/prosper-independent-school-district-case-study.pdf#page=2)


## 分层设备容量核算

第 61 页按设备所在位置列出核算单位。设备数量及计算条件见[规模与原始资料](scale.md)。部署数量、设备最大功耗和交换机供电预算分别记录。

| 设备位置 | 设备或服务 | 核算单位 | 选型与验证依据 |
| --- | --- | --- | --- |
| 教室与公共场馆 | 无线接入点 | 并发终端、可用信道、端口速率 | 按座位和实测负载布点。第 22 页同一型号在两种供电模式下支持的速率不同。 |
| 配线间 | 接入交换机 | 铜口数、单口功率、整机可用功率 | 逐端口统计接入点、摄像机和电话。第 24 页电源故障后有 60 W 缺口。 |
| 校内主机房 | 核心与汇聚交换机 | 光口数、链路速率、故障后容量 | 第 42 页的 5 处双上联需要每台核心 5 个接入侧光口。另计服务器与出口。 |
| 学校边界 | 学校路由器或网关 | 上行、下行与备用线路容量 | 第 20 页单校下行只有 100 Mb/s，无法承载 120 人考试所需的最低下行带宽。 |
| 学区出口 | 防火墙与内容过滤系统 | 启用过滤后的吞吐量、并发会话 | 多校高峰按方向合计。双中心还需测量切换后单个中心承受的负载。 |
| 学校或学区机房 | 认证、地址与解析服务 | 登录请求、地址池和服务恢复时间 | 分别测试终端首次入网、续租和重新认证，确认备用服务可以到达。 |
| 学区或云端 | 网络管理平台 | 学校数、设备数、日志保留时间 | 按实际纳管清单核对许可、配置备份、告警检索和分校授权。 |

## 单校接入设备数量

[主稿第 33–36 页的逐校测算](school-model.md)将铜口、PoE 端口、供电预算与上联光口分开。每处配线间独立核算。48 口接入交换机在本例中最多分配 40 个在用端口，另留 8 口。10 间教室与公共点位共需 590 W 规划功率，选型时需核实电源组合、单端口等级和电源失效后的可用功率。
