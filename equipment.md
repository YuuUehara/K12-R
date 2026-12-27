# 美国 K–12 学区与校园网络分层设备表

[系统总览](README.md) · [配线间接线详图](k12-campus.png) · [上联端口表](links.csv) · [下载设备表 CSV](equipment.csv)

![中型校学区出口、校内双核心与六个配线间的设备测算](k12-overview.svg)

[宽屏矢量图](k12-overview.svg) · [高清 PNG](k12-overview.png)

第 33 页中型校测算示例按设备位置分为四个区域。校内网络按功能分为核心层和接入层。无线控制、地址分配、认证和设备管理可以服务多个区域。以下型号来自不同的公开招标、部署案例和厂商验证方案，横线表示未指定型号。 数量按[逐间模型](idf-model.csv)计算，型号只用于对照设备职责。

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

核心交换机把各区的上网流量送到学校路由器。无线控制器管理全校的 AP。

| 位置或功能 | 设备或服务 | 主要职责 | 型号或平台示例 |
|---|---|---|---|
| 校内核心层 | 核心交换机 2 台 两台堆叠运行 | 汇集各区流量，转发不同网段之间的数据，并执行访问规则。 | Cisco C9500-24Y4C-EDU 学区招标参考 |
| 无线管理 | 无线控制器（WLC） | 统一管理各区 AP，配置无线网络名称、接入权限和漫游策略。 | Cisco 9800-L 厂商验证方案 |
| 地址与解析 | 地址分配服务与域名解析服务 | 为设备分配网络地址（DHCP），将域名解析为 IP 地址（DNS）。 | — |
| 身份认证 | 认证服务器与准入系统 | 验证用户和设备的身份，按角色授予网络访问权限。 | — |
| 校内存储 | 文件服务器与录像平台 | 保存校内文件和监控录像，按权限提供文件访问和录像回放。 | AXIS Camera Station Pro 录像平台部署案例 |

学校路由器的校内一侧连接核心交换机 A 和 B。核心交换机负责转发数据。无线控制器管理 AP，地址、认证和存储服务可以由虚拟机提供。

本例服务器只接核心 A，无线控制器只接核心 B。两台核心交换机之间的连接不等于每项服务都有两条线路。

Godfrey-Lee 列出两台 C9500-24Y4C-EDU 或等效设备。该招标不证明其采用本图堆叠方式。需另核对虚拟堆叠支持、互联端口和双主检测。Norwood 的 UPS 仅作历史示例。

资料来源  [www.godfrey-lee.org](https://www.godfrey-lee.org/downloads/_news_/rfpne_godfrey_lee_fy24.pdf#page=18) · [www.cisco.com](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/network-transform-lab-valid-so.html) · [www.axis.com](https://www.axis.com/customer-story/mulvane-visitor-management-for-schools) · [arubanetworking.hpe.com](https://arubanetworking.hpe.com/techdocs/VSG/docs/010-campus-design/esp-campus-design-041-lan-design-topologies/)

## 03 各区配线间与无线接入

配线间的交换机通过光纤连到主机房，通过网线连接附近的终端和 AP，并为部分设备供电。

| 位置或功能 | 设备或服务 | 主要职责 | 型号或平台示例 |
|---|---|---|---|
| 有线接入层 | PoE 接入交换机 每个配线间 2 台，共 12 台 | 连接有线终端和 AP，控制入网权限，并通过网线为设备供电。 | Catalyst 9300 PoE 厂商验证方案 |
| 无线接入层 | AP 共 47 台 | 为无线设备提供 Wi-Fi 连接，把数据转发到有线网络。 | Cisco C9136（验证） Juniper AP45（部署） |
| 光纤上联 | 12 条万兆光纤链路，24 个光模块 | 连接各区交换机和两台核心交换机。每条光纤线路两端各用一个模块。 | Cisco SFP-10G-SR 多模光纤示例 |
| 分区汇聚 | 汇聚交换机 本例无需另设 | 各区光纤无法直达主机房时，在区域机房汇集流量后送往核心交换机。 | — |
| 配线间供电 | 配电设备与 备用电源（UPS） | 为交换机配电。停电后，备用电源可暂时维持交换机和所接设备的供电。 | APC SMX1500RM2U 历史招标参考 |

每个配线间的两台接入交换机组成一个堆叠，分别上联两台核心。6 个堆叠共 12 条万兆链路，每台核心占用 6 个接入侧光口。使用双纤模块时，每处占 4 芯，分段合计 24 芯。核心互联、学校路由器和校内服务另计。

AP 通过网线连接附近的接入交换机，部署位置取决于无线覆盖和同时接入的设备数。Cisco C9136 和 Juniper AP45 来自不同的方案。

Cisco 接入交换机与 AP 见验证方案。光模块和备用电源为公开招标示例。

资料来源  [www.cisco.com](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/network-transform-lab-valid-so.html) · [www.juniper.net](https://www.juniper.net/content/dam/www/assets/case-studies/us/en/2025/prosper-independent-school-district-case-study.pdf#page=2) · [publicdata.usac.org](https://publicdata.usac.org/SL/Prd/Form470/336977/170048246/Norwood%20-%20RFPC2%20Network%20Infrastructure%20%282%29.pdf#page=11) · [www.godfrey-lee.org](https://www.godfrey-lee.org/downloads/_news_/rfpne_godfrey_lee_fy24.pdf#page=18)

## 04 教室与公共区域

教室和公共区域的终端通过网线或 Wi-Fi 接入校园网。学区可统一管理各校的终端和网络设备。

| 位置或功能 | 设备或服务 | 主要职责 | 型号或平台示例 |
|---|---|---|---|
| 普通教室 | 教师机、交互大屏 学生 Chromebook | 教师机控制授权的大屏，学生机连接教学平台，收发课程资料。 | — |
| 办公与图书馆 | 办公电脑、检索机 网络打印机 | 办公电脑处理校务，检索机查询馆藏，打印机接收授权的打印任务。 | — |
| 走廊与入口 | 网络摄像机、门禁 控制器与读卡器 | 摄像机向录像平台发送视频，门禁控制器核验通行权限并记录进出事件。 | AXIS Secure Entry 门禁管理组件 |
| 终端管理 | 设备管理平台与证书服务 | 登记设备、发放证书、安装应用，设备停用时撤销授权。 | Meraki Systems Manager iPad 管理案例 |
| 网络管理 | 有线与无线网管 日志与告警平台 | 监测交换机、AP 和链路状态，汇总各校告警并定位故障。 | Juniper Mist Wired / Wireless Assurance |

教室和公共区域的设备通过有线或无线方式接入。终端管理平台维护设备配置，网络管理平台维护连接状态，两者可以集中部署。

Mulvane 的案例使用 AXIS Camera Station Pro 与 Secure Entry，未据此推断摄像机、门禁控制器型号。Reading 的案例为 iPad 管理，不能直接外推至 Chromebook。

Prosper ISD 使用 EX4400、EX4650、AP43、AP45、AP63 及 Mist 管理服务。案例未给出每个机房的逐端口连接。不同来源的设备应分别核对授权与兼容性。

资料来源  [www.axis.com](https://www.axis.com/customer-story/mulvane-visitor-management-for-schools) · [meraki.cisco.com](https://meraki.cisco.com/lib/pdf/meraki_k-12_overview_solution_guide.pdf#page=5) · [www.juniper.net](https://www.juniper.net/content/dam/www/assets/case-studies/us/en/2025/prosper-independent-school-district-case-study.pdf#page=2)


## 分层设备容量核算

第 56 页按设备位置归纳容量与功能。第 33 页总图采用第 30 页的中型校测算结果，第 36 页展开其中一个配线间。

| 设备位置 | 设备或服务 | 核算单位 | 选型关键依据 |
| --- | --- | --- | --- |
| 教室与公共场馆 | AP | 并发终端、可用信道、端口速率 | 按教室与场馆并发密度布点，关注不同 PoE 供电等级对端口速率的影响。 |
| 配线间 | 接入交换机 | 铜口数、单口功率、整机可用功率 | 逐间统计在用及预留端口，分别核算单口供电等级、整机功率和故障后可用功率。 |
| 校内主机房 | 核心与汇聚交换机 | 光口数、链路速率、故障后容量 | 按接入组数与每组链路数核算光口，另计核心互联、服务器与出口端口。 |
| 学校边界 | 学校路由器或网关 | 上行、下行与备用线路容量 | 单校回传下行需覆盖并发考试峰值，防止学区总出口有余量但单校线路拥塞。 |
| 学区出口 | 防火墙与内容过滤系统 | 启用过滤后的吞吐量、并发会话 | 按开启内容过滤与威胁防护后的有效吞吐量选型，双中心须能承接切换负载。 |
| 学校或学区机房 | 认证、地址与解析服务 | 登录请求、地址池和服务恢复时间 | 明确本地与学区侧服务的位置，区分新终端登录、地址续租和已有会话的依赖。 |
| 学区或云端 | 网络管理平台 | 学校数、设备数、日志保留时间 | 按纳管学校数、设备规模、日志留存周期及订阅到期行为评估平台长期成本。 |

[逐间核算交换机、端口和功率](school-model.md) · [单口供电等级和终端侧功耗](product-requirements.md)
