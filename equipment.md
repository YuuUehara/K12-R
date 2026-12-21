# 美国 K–12 学区与校园网络分层设备表

[系统总览](README.md) · [校内接线详图](k12-campus.png) · [上联端口表](links.csv) · [下载设备表 CSV](equipment.csv)

![学区集中出口、高中双核心及三个接入区的上联与终端](k12-overview.svg)

[宽屏矢量图](k12-overview.svg) · [高清 PNG](k12-overview.png)

图中高中经学区 WAN 集中上网。校内光纤直回主配线间（MDF），两台核心共同承担汇聚与三层网关功能。每个区域配线间（IDF）各示意一台接入交换机，教室与办公区按房间归组。

下表列出 20 项设备与服务。型号分别取自公开招标、厂商验证方案和学校部署案例。横线表示型号待定，采购前应按校点规模、软件版本、授权和兼容性分别确认。

## 学区出口与学校边界

多校同时开考时，分别核算单校回传、学区总出口和启用安全策略后的吞吐量。

| 层级或位置 | 所需设备或服务 | 主要职责与选型依据 | 常见型号或平台示例 |
|---|---|---|---|
| 云端应用 | 教学、考试平台<br>与身份服务 | 提供登录、课程与交卷服务。核对域名、证书和提交回执。 | — |
| 互联网接入 | 互联网专线<br>运营商交付设备 | 承载多校同时上网的流量。核算双向峰值和备用线路容量。 | — |
| 学区出口 | 下一代防火墙<br>内容过滤服务 | 按身份执行访问策略，记录拦截原因。按实际启用的策略测吞吐量。 | Palo Alto PA-3430<br>学区招标参考 |
| 校际互联 | 学区 WAN<br>各校线路终端 | 连接高中、初中和小学。逐校核对承诺带宽、时延和物理路由。 | — |
| 高中边界 | 边界路由器 1 台<br>连接核心 A、B | 负责校内与学区之间的路由。两条校内连接仍共用一台路由器和一条 WAN。 | Cisco C8200<br>厂商验证方案 |

本图采用学区集中上网。WAN 可由运营商托管，交付设备可能与本地网关合并，不能按表格行数直接采购。

Calallen ISD 邀标文件列出两台 PA-3430 或等效设备。图中只表示防火墙功能，不限定数量或过滤授权。Cisco 表 2 中的 C8200 仅为设备角色参考。

资料来源包括[Calallen ISD 招标文件](https://publicdata.usac.org/EPC/Prd/Form470/260015732/141626/20971285-26_Calallen%20ISD%20C2%20RFP%20Firewall%20Replacement_Final.pdf#page=15)、[Cisco 园区验证方案](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/network-transform-lab-valid-so.html)、[Newhall 学区 WAN 招标文件](https://publicdata.usac.org/SL/Prd/Form470/350360/220021723/RFP%2022.01%20WAN%20and%20Internet%20Access.pdf#page=5)。

## 校内核心、接入与供电

六条光纤链路分属三个聚合组。任一上联中断后，受影响的接入交换机保留一条 10 GbE 链路。

| 层级或位置 | 所需设备或服务 | 主要职责与选型依据 | 常见型号或平台示例 |
|---|---|---|---|
| 折叠核心 | 三层核心交换机<br>2 台，堆叠互联 | 汇聚各区流量，承担网关、地址中继和访问控制。核对单机接管容量。 | Cisco C9500-24Y4C-EDU<br>学区招标参考 |
| 区域接入 | PoE 交换机 3 台<br>每区示例 1 台 | 连接 AP 和有线终端，执行端口准入与供电策略。每台分别直连两台核心。 | Catalyst 9300 PoE<br>厂商验证方案 |
| 光纤上联 | 6 条双纤链路<br>12 个光模块 | 每端使用一个模块。核对光纤类型、距离、两端速率和光功率预算。 | Cisco SFP-10G-SR<br>多模光纤示例 |
| 独立汇聚 | 本例无需另设<br>扩建时按需增加 | 光纤只能回到分区机房，或核心端口不足时，再评估分区汇聚。 | — |
| 机房供电 | 机柜、配电单元<br>与 UPS | 按交换机本机功耗和 PoE 负载计算续航，优先保障关键终端。 | APC SMX1500RM2U<br>历史招标参考 |

从 SW-W1、SW-W2、SW-E1 的 U1、U2 分别接至核心 A 和 B 的同序号端口。每个 IDF 对应一个 LAG，每台核心占用三个接入侧端口。

每条链路采用双纤、两端均使用可插拔光模块时，合计 12 芯、12 个光模块。堆叠、路由器、服务器区与 WLC 另计。两条链路不能保证单流达到 20 Gb/s。

Godfrey-Lee 列出两台 C9500-24Y4C-EDU 或等效设备。该招标不证明其采用本图堆叠方式。需另核对虚拟堆叠支持、互联端口和双主检测。Norwood 的 UPS 仅作历史示例。

资料来源包括[Godfrey-Lee 学区招标文件](https://www.godfrey-lee.org/downloads/_news_/rfpne_godfrey_lee_fy24.pdf#page=18)、[Cisco 园区验证方案](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/network-transform-lab-valid-so.html)、[Norwood 机房招标文件](https://publicdata.usac.org/SL/Prd/Form470/336977/170048246/Norwood%20-%20RFPC2%20Network%20Infrastructure%20%282%29.pdf#page=11)、[HPE 园区设计指南](https://arubanetworking.hpe.com/techdocs/VSG/docs/010-campus-design/esp-campus-design-041-lan-design-topologies/)。

## 无线与校内服务

服务器区只接核心 A，无线控制器只接核心 B。上联仍可转发时，新终端也可能无法入网。

| 层级或位置 | 所需设备或服务 | 主要职责与选型依据 | 常见型号或平台示例 |
|---|---|---|---|
| 无线接入 | 室内无线 AP<br>按覆盖和并发定量 | 承载师生终端。按信道利用率、终端能力和并发量核对上联与供电。 | Cisco C9136（验证）<br>Juniper AP45（部署） |
| 无线控制 | 本例 1 台 WLC<br>只接核心 B | 管理 AP、无线网络和漫游策略。失联时分别检查新接入和已有连接。 | Cisco 9800-L<br>厂商验证方案 |
| 地址与解析 | DHCP、DNS<br>校内服务器区 | 分配地址并解析业务域名。核心 A 停机时，检查新终端能否取址和解析。 | — |
| 身份与准入 | 认证服务、RADIUS<br>与网络准入系统 | 核验设备和用户身份，按角色授权。区分入网认证与应用单点登录。 | — |
| 校内存储 | 教学资源服务器<br>录像与存储平台 | 向授权人员提供资源和回放。按并发码流、留存周期核算容量。 | AXIS Camera Station Pro<br>录像平台部署案例 |

本地 WLC 与云管理是不同的控制架构。Cisco 的 9800-L 与 C9136 同见其验证方案表 2。Prosper ISD 部署 AP45 及 Mist，不能将 AP45 当作该 WLC 的下挂 AP。

地址、认证与存储可以分别由虚拟机承载。单线失效的直接结果是到相关服务的本地路径中断。已有租约、备用认证路径和 AP 转发模式都会影响实际业务。

Mulvane 学区案例只说明录像平台选型，不代表其采用本图的单归连接。

资料来源包括[Cisco 园区验证方案](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/network-transform-lab-valid-so.html)、[Prosper ISD 部署案例](https://www.juniper.net/content/dam/www/assets/case-studies/us/en/2025/prosper-independent-school-district-case-study.pdf#page=2)、[Mulvane 学区安防案例](https://www.axis.com/customer-story/mulvane-visitor-management-for-schools)。

## 终端与多校运维

按房间登记终端、端口和供电需求，按岗位确定访问权限，再由学区统一管理设备和告警。

| 层级或位置 | 所需设备或服务 | 主要职责与选型依据 | 常见型号或平台示例 |
|---|---|---|---|
| 普通教室 | 教师机、交互大屏<br>学生 Chromebook | 按授课关系控制投屏。验证学生能否登录课程、完成考试并收到回执。 | — |
| 办公与图书馆 | 办公电脑、检索机<br>网络打印机 | 限制打印队列和文档访问范围。公共检索机与校务网分区。 | — |
| 走廊与入口 | 网络摄像机、门禁<br>控制器与读卡器 | 摄像机仅向授权平台传输视频。验证门禁离线授权和事件补传。 | AXIS Secure Entry<br>门禁管理组件 |
| 终端管理 | 设备管理平台<br>与证书服务 | 批量注册、下发应用和撤销授权。按终端操作系统选择管理平台。 | Meraki Systems Manager<br>iPad 管理案例 |
| 多校运维 | 有线与无线网管<br>日志与告警平台 | 按校点监测入网耗时和链路故障，关联交换机端口、AP 与用户体验。 | Juniper Mist Wired /<br>Wireless Assurance |

教室编号和配线区沿用接线详图，实际数量由场地与布线确定。打印机、摄像机和门禁各自接入，分组线不表示设备串接。

Mulvane 的案例使用 AXIS Camera Station Pro 与 Secure Entry，未据此推断摄像机、门禁控制器型号。Reading 的案例为 iPad 管理，不能直接外推至 Chromebook。

Prosper ISD 使用 EX4400、EX4650、AP43、AP45、AP63 及 Mist 管理服务。案例未给出每个机房的逐端口连接。不同来源的设备应分别核对授权与兼容性。

资料来源包括[Mulvane 学区安防案例](https://www.axis.com/customer-story/mulvane-visitor-management-for-schools)、[Reading 学区设备管理案例](https://meraki.cisco.com/lib/pdf/meraki_k-12_overview_solution_guide.pdf#page=5)、[Prosper ISD 部署案例](https://www.juniper.net/content/dam/www/assets/case-studies/us/en/2025/prosper-independent-school-district-case-study.pdf#page=2)。
