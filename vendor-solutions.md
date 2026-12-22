# 美国 K–12 学区网络方案与分层设备对照

[PowerPoint](K12-R.pptx) · [PDF](K12-R.pdf) · [设备对照 CSV](vendor-equipment.csv)

第 43–49 页按学区介绍七套部署，第 50 页归类，第 51–54 页对照各层设备。第 55 页比较转发、准入与管理方式。

## 七个学区的部署拓扑

每张图对应一家厂商公开的一个美国学区案例。实线表示业务连接，虚线表示管理或认证关系。图中省略部分物理链路，中间节点代表相应的网络功能。连线数量不代表实际端口数量。具体型号未公开时，只列厂商确认的产品系列或功能。

### 43　Cisco · West Ada

学区保留 Catalyst 核心，逐步将接入网络的日常管理迁移到 Meraki Dashboard。

![Cisco · West Ada 的逻辑拓扑](diagrams/west-ada.png)

学区在现有 Catalyst 核心下试用 Meraki 接入设备，同时保留 Catalyst 9100 接入点和 9800 无线控制器。Dashboard 也能监测 Catalyst 9500，部分学校的 Catalyst 9300 运行 ThousandEyes。

资料来源　[Cisco West Ada School District，Transitioning to cloud management 与 Gaining visibility beyond the campus WAN](https://www.cisco.com/site/us/en/about/case-studies-customer-stories/west-ada-school-district.html)

### 44　HPE Aruba · Pflugerville ISD

学区使用 ClearPass 管理有线和无线准入，学校通过 CX 交换网络访问学区数据中心。

![HPE Aruba · Pflugerville ISD 的逻辑拓扑](diagrams/pflugerville.png)

ClearPass 同时为有线和无线设备授权，Central 负责集中管理。图中无线分支省略了接入点上联的交换设备。CX 10000 用于数据中心的服务器互联与流量检查，案例未逐项披露学校核心、接入交换机和无线接入点的型号。

资料来源　[HPE Powering educational excellence，Implementing Zero Trust for wired devices、数据中心与 Solution 清单](https://www.hpe.com/psnow/downloadDoc/Powering%20educational%20excellence%20-%20Pflugerville%20ISD-a00140715enw.pdf?id=a00140715enw)

### 45　Juniper Mist · Dalton Public Schools

Dalton 公立学校把校园交换网络分成核心、汇聚和接入三层，数据中心另设机架交换机。

![Juniper Mist · Dalton Public Schools 的逻辑拓扑](diagrams/dalton.png)

十所学校使用 Juniper 无线网络。接入点包括 AP41、AP43、AP45、AP61 和 AP63。Marvis 辅助有线和无线排障。学区未公开各校的上联数量及互联网出口配置。

资料来源　[Juniper Dalton Public Schools，Overview 及第 2 页 Marvis earns extra credit](https://www.juniper.net/content/dam/www/assets/case-studies/us/en/2022/dalton-public-schools-georgia-case-study.pdf)

### 46　Extreme Networks · Green Bay Area

学区通过 Extreme Fabric 划分访问范围，网络准入系统按设备和用户身份限制资源访问。

![Extreme Networks · Green Bay Area 的逻辑拓扑](diagrams/green-bay.png)

Extreme Fabric 对业务分区，Extreme NAC 按用户和设备身份授权。图中两条分支代表有线与无线接入方式。厂商未公布各层交换机、接入点和出口防火墙的具体型号。

资料来源　[Extreme Networks Green Bay Area Public Schools，Extreme Solutions 和 Results](https://www.extremenetworks.com/resources/case-study/how-green-bay-public-schools-transformed-their-network)

### 47　RUCKUS · St. Martin Parish

学区通过城域光纤连接学校和两座数据中心。各校在校内汇聚接入流量，室内外均有无线覆盖。

![RUCKUS · St. Martin Parish 的逻辑拓扑](diagrams/st-martin.png)

案例记录了 495 台在用接入点。两座数据中心通过城域光纤网服务各校，单校线路的冗余方式和具体 ICX 型号未披露。第 55 页备注另列学区招标时的参考型号。

资料来源　[RUCKUS St. Martin Parish，网络部署与管理说明](https://www.ruckusnetworks.com/resources/case-studies/st-martin-parish/)

### 48　Ubiquiti UniFi · Lakeland

学区用两台核心交换机连接各配线间，教室无线、视频监控和门禁共用接入网络。

![Ubiquiti UniFi · Lakeland 的逻辑拓扑](diagrams/lakeland.png)

九个站点中的部分站点仍通过点对点无线链路互联，学区正逐步改用自有光纤。四台 ENVR 在本地保存录像。图中接入层代表多个配线间，案例未披露每个配线间是否双上联、两台核心的协作方式及录像设备的接入位置。

资料来源　[UniFi Lakeland School District，Core Network & Aggregation、Wi-Fi 和 Cameras & Door Access](https://casestudies.ui.com/case-study/lakeland-school-district-building-a-reliable-budget-friendly-district-network)

### 49　Fortinet · Encinitas Union

FortiGate 负责边界安全和无线管理，FortiSwitch 连接校内设备，FortiVoice 提供电话服务。

![Fortinet · Encinitas Union 的逻辑拓扑](diagrams/encinitas.png)

学区共部署 150 台 FortiSwitch 和 700 台 FortiAP。FortiGate 通过 FortiLink 管理交换机。FortiVoice 在虚拟机上运行，通过校园网连接电话终端。案例未披露逐校的交换层次和链路冗余方式。

资料来源　[Fortinet Encinitas Union School District，FortiVoice、FortiLink 与 The Significant Cost and Time Savings of FortiAPs](https://www.fortinet.com/content/dam/fortinet/assets/case-studies/cs-encinitas-union-school-district.pdf)

## 分层设备与职责

第 51–54 页按前七张图的顺序对照。补充型号来自独立的招标与资产清单，见第 55 页讲解备注。

### 51　学区出口、校际互联与数据中心

出口设备连接外网，校际线路连接各校，数据中心交换机连接服务器和存储。三者承担不同职责。

| 方案 | 公开的设备或网络 | 在学区中的职责 | 公开资料的范围 |
|---|---|---|---|
| Cisco | 学区广域网 | 连接分散的校点，监测校外服务可达性。 | 部分学校在 Catalyst 9300 上运行 ThousandEyes。 |
| HPE Aruba | CX 10000 | 连接数据中心服务器与存储，检查内部通信。 | 学区的互联网出口型号未披露。 |
| Juniper Mist | QFX5120 | 在数据中心机架内连接服务器。 | 校园核心使用 EX4600。 |
| Extreme | Extreme Fabric | 划分访问范围，隔离不同用户和业务。 | 属于逻辑分区，出口型号未披露。 |
| RUCKUS | 城域光纤与两座数据中心 | 承载学校与学区之间的通信。 | 未披露各校线路和出口切换方式。 |
| UniFi | Enterprise Fortress Gateway（EFG） | 网关连接学区网络与外网。 | 部分站点仍使用无线网桥，逐步改用光纤。 |
| Fortinet | FortiGate | 在网络边界检查流量并执行安全策略。 | 未披露防火墙型号及各校数量。 |

### 52　校内核心、汇聚与有线接入设备

核心连接各区，汇聚层集中多台接入交换机的上联，接入层连接终端和无线接入点。

| 方案 | 核心与汇聚层 | 有线接入层 | 案例中的接线与分工 |
|---|---|---|---|
| Cisco | Catalyst 9000 系列核心 | Meraki MS 系列 | 接入层逐步迁移到云管理平台，平台也能监测 Catalyst 9500。 |
| HPE Aruba | 核心型号未披露 | Aruba CX 系列 | CX 交换机配合 ClearPass，按接入身份执行分区策略。 |
| Juniper Mist | 核心 EX4600、汇聚 EX4300 | EX3400 | 接入交换机先连接汇聚层，再上联核心。 |
| Extreme | 核心与汇聚型号未披露 | Extreme Switching | 案例确认使用交换和分区方案，未逐层列出硬件型号。 |
| RUCKUS | 学校设汇聚点 | ICX 系列 | ICX 承载校内有线接入。各型号所在层级未披露。 |
| UniFi | 两台 Enterprise Campus 交换机 | Pro 或 Enterprise 系列 | 各配线间连接核心。未披露各台交换机的上联组合。 |
| Fortinet | 未单列核心与汇聚 | FortiSwitch 系列 | 学区合计 150 台，未披露每所学校的交换层数。 |

### 53　无线接入点与无线管理平台

接入点连接无线终端。控制器和管理平台承担配置、监测或策略管理，具体功能随部署方式而异。

| 方案 | 接入点型号或系列 | 控制器或管理平台 | 无线网络中的职责 |
|---|---|---|---|
| Cisco | Meraki MR 系列、Catalyst 9100 系列 | Meraki Dashboard、Catalyst 9800 控制器 | Dashboard 下发接入点模板。学区也保留控制器管理的无线网络。 |
| HPE Aruba | Aruba 接入点 | Aruba Central | 集中查看有线与无线状态，通过 ClearPass 区分师生和访客。 |
| Juniper Mist | AP41、AP43、AP45、AP61、AP63 | Mist Wi-Fi Assurance | 监测接入体验，结合 Marvis 分析连接异常。 |
| Extreme | ExtremeWireless | 未披露无线管理型号 | 为师生提供无线接入，通过 NAC 限制设备的访问范围。 |
| RUCKUS | 室内与室外接入点 | RUCKUS One | 学区集中监测 495 台在用接入点，向运维人员发送告警。 |
| UniFi | nanoHD、U6 Pro | UniFi 管理界面 | 教室提供无线覆盖，运维人员可通过移动端检查连接状态。 |
| Fortinet | FortiAP 系列 | FortiGate | 集中管理学区 700 台接入点并向接入点分发更新。 |

### 54　身份准入、安全与集中运维

管理平台负责配置与监测，准入系统决定设备的访问范围。下表只列各学区公开的功能。

| 方案 | 设备或平台 | 主要职责 | 现场使用方式 |
|---|---|---|---|
| Cisco | Catalyst Center、Meraki Dashboard | 管理交换机软件与接入点配置。 | 从接入点追溯交换机端口，定位受影响的连接。 |
| HPE Aruba | ClearPass、Aruba Central | 统一有线和无线准入，监测设备状态。 | 把学校设备和个人设备分开，限制对内部系统的访问。 |
| Juniper Mist | Mist 有线与无线保障服务、Marvis | 关联有线和无线事件，辅助排查故障。 | 从出现故障的终端追查接入环节。 |
| Extreme | Extreme NAC、Extreme Fabric | 核验接入设备，划分逻辑网络。 | 按用户和设备限制可访问的教学资源。 |
| RUCKUS | RUCKUS One | 统一监测校点设备和连接状态。 | 运维人员通过移动端接收告警。 |
| UniFi | UniFi Protect、ENVR、UniFi Door Access | 管理监控录像和门禁。 | 录像存储在本地，授权人员可调阅画面或远程开门。 |
| Fortinet | FortiGate、FortiLink、FortiVoice | 管理有线与无线网络，提供统一通信。 | FortiVoice 在虚拟机上运行，管理分机与通话。 |

### 55　厂商方案的技术对照

| 厂商路线 | 无线与骨干架构机制 | 身份准入与安全隔离 | 管理平台失联后的业务依赖 |
| --- | --- | --- | --- |
| Cisco (Catalyst + Meraki) | 核心与接入可分期建设，无线可本地转发或通过隧道集中转发。 | 结合 ISE / 802.1X 与动态 VLAN；边界安全与交换准入可联动。 | 本地转发可继续，云端配置受限。新终端接入仍需可用的认证服务。 |
| HPE Aruba (CX + Central) | 部分 CX 系列支持 VSX，无线可本地转发或经网关转发。 | ClearPass 统一有线/无线 802.1X、MAB 与基于角色的动态隔离。 | 本地转发与认证分别考虑，依赖远端认证时需配置备用服务。 |
| Juniper Mist (EX + Mist) | 按机型选择三层路由或 EVPN-VXLAN，Mist 提供集中管理。 | 基于 Mist Access Assurance 或第三方 RADIUS 执行动态 VLAN/策略。 | 本地转发可使用已有配置，云端分析和变更依赖管理链路。 |
| Extreme (Fabric + XIQ) | Fabric Connect 使用 SPB 建立多路径，按业务划分逻辑网络。 | ExtremeControl（NAC）与 Fabric 自动绑定端口及用户访问区。 | Fabric 可在本地转发，集中管理与策略更新依赖管理服务。 |
| RUCKUS (ICX + SmartZone) | ICX 承担交换与汇聚，SmartZone 管理无线接入。 | DPSK 或 802.1X 区分不同终端，结合策略限制访问。 | 本地控制器可组成高可用集群，需保留到认证服务的路径。 |
| Ubiquiti UniFi | 控制台统一管理网络与安防，交换和无线支持本地转发。 | 可用 802.1X、RADIUS 和 VLAN 区分用户与设备。 | 本地控制台可通过校内网络管理设备，远程访问依赖外网。 |
| Fortinet (Security Fabric) | FortiGate 通过 FortiLink 管理交换机，通过 CAPWAP 管理 AP。 | 防火墙处理经过它的流量，同网段隔离依赖接入侧策略。 | 本地策略可在网关执行，在线分类和远程管理依赖外部服务。 |

### 学区公开文件补充的设备型号

在用清单记录学区已有的设备。招标文件中的参考型号仅说明采购需求，实际安装型号可能不同。

| 学区 | 文件性质 | 设备型号举例 | 设备职责与范围 |
|---|---|---|---|
| [Fayette County](https://publicdata.usac.org/SL/Prd/Form470/334470/240023834/RFP%20Document_RFP%2024_025_073.pdf) | 升级招标 | Aruba 6300M、AP-635 | 交换与无线接入。仅适用于该项目的招标范围。 |
| [Deer Park](https://publicdata.usac.org/EPC/Prd/Form470/260008907/129885/20847789-USAC_FCC_FORM_470_APPLICATION_260008907_CERTIFIED.pdf) | 在用清单 | Extreme 5420F-48P、AP410c | 有线交换和无线接入，文件列出学区自有设备。 |
| [St. Martin Parish](https://resources.finalsite.net/images/v1726254732/saintmartinschoolsorg/avhs4drqbmeahesggria/StMartinCat2FinalFY20251-29.pdf) | 招标参考 | RUCKUS ICX 7550-24F、ICX 7850-48F | 采购文件要求交换机或同等产品，未逐项确认安装结果。 |
| [Twin Rivers](https://publicdata.usac.org/CBR/Prd/Form470/16048929/CBR420250498/19703628-Twin%20Rivers%20Cyber%20Pilot%20program%20RFP%2026_002%20NAC%20Revised.pdf) | 在用清单 | RUCKUS R750、R710、R650 | 学区现有无线接入点，与 St. Martin 的部署分开记录。 |
| [SAU 23](https://publicdata.usac.org/EPC/Prd/Form470/260021282/121216/21164824-USAC_FCC_FORM_470_APPLICATION_260021282_CERTIFIED.pdf) | 招标参考 | FortiGate 600F、FortiSwitch 248E-FPOE、FortiAP 231F | 分别承担边界防护、有线交换和无线接入。允许同等产品。 |

## 方案差异

第 56 页的订阅与授权说明另见[管理平台授权对照](README.md#主流方案与授权模式对照)。第 57 页的选型条件为调研分析。

### 57　七个学区方案的部署差异

同一类校园网络需求，对应的设备位置和管理方式会随学校数量、既有布线及运维分工变化。

| 方案与页码 | 美国学区 | 方案特点 | 影响选型的条件 |
|---|---|---|---|
| Cisco  43 | West Ada | 保留现有核心，分批迁移接入网络的管理。 | 现有交换机与无线控制器支持的管理方式。 |
| HPE Aruba  44 | Pflugerville | 有线与无线共用身份准入策略。 | 身份目录、终端证书和设备登记是否齐全。 |
| Juniper Mist  45 | Dalton | 核心、汇聚、接入分别部署，统一监测。 | 配线间分布、光纤路径与汇聚容量。 |
| Extreme  46 | Green Bay Area | 逻辑分区配合设备准入控制。 | 现有交换设备对分区与授权策略的支持。 |
| RUCKUS  47 | St. Martin Parish | 城域光纤连接各校与两座数据中心。 | 校点线路的独立性及故障时的剩余带宽。 |
| UniFi  48 | Lakeland | 无线、摄像机和门禁共享接入网络。 | 配线间供电、视频回传与本地存储容量。 |
| Fortinet  49 | Encinitas Union | 防火墙统一管理接入，电话系统独立运行。 | 防火墙管理规模、语音平台与供电保障。 |
