# 美国 K–12 学校规模与网络设备数量

[主稿 PDF](K12-R.pdf) · [可筛选数据表](scale.csv) · [拓扑选型](topologies.md) · [设备与职责](equipment.md)

## 全国校均人数

第 4 页采用 [NCES 常规公立学校统计表 4](https://nces.ed.gov/ccd/tables/202223_summary_4.asp) 中 2022–23 学年的全国行，选取三类常规在办学校。其他类别未计入表中，三行之和不代表全部公立学校。第 3 页的 2023 年秋季在校总人数采用不同学年与范围。

| 原表类别 | 学校数量 | 每校学生平均人数 |
|---|---:|---:|
| 小学（Elementary） | 51,782 所 | 438 人 |
| 初中（Middle） | 15,952 所 | 568 人 |
| 高中（High School） | 17,579 所 | 833 人 |

## 单校规模与教学用房

学段说明学校服务哪些年级，在校人数用于划分单校规模。第 5 页按不足 500 人、500–999 人、1,000 人及以上分组。Ventura 学区的 El Camino、Foothill Technology 和 Buena 均为高中，分别有 223、939 和 1,487 名学生，覆盖三档。

[25 所学校的教室数及设备测算](school-model.md)列出第 28–31 页的计算依据。[离线计算器](school-model.html)可替换教室、配线间、设备功率和拓扑条件。表中网络数量为规划值。以下 Claymont 数据为招标数量。

## 同一学区各校的交换机需求

第 27 页将俄亥俄州 Claymont 学区的校名和地址与 [FY2027 交换机招标书第 2 页](https://publicdata.usac.org/EPC/Prd/Form470/270004181/129654/22914879-RFP%20Network%20Switches%202027v2.pdf#page=2) 逐一匹配。文件于 2026 年 11 月发布，拟在 2027 年暑期更换设备。人数采用 2024–25 学年的统计。两份资料跨年，只用于对照规模，不能据此计算全国通用的生均设备数。

按[招标文件中的现网说明](https://publicdata.usac.org/EPC/Prd/Form470/270004181/129654/22914879-RFP%20Network%20Switches%202027v2.pdf#page=1)，接入交换机为 48 口 Aruba 2930F，连接终端并给 AP 和 IP 电话供电。学区办公室与高中使用 Aruba 3810M 作为核心，负责路由和网络分区。下表按更换项目列示需求。核心列为 0 表示该站点本次未列核心采购需求。

| 学区站点与原始资料 | 地址 | 学生 | 教师全职当量（FTE） | 接入交换机需求 | 核心交换机需求 |
|---|---|---:|---:|---:|---:|
| [Primary School](https://nces.ed.gov/ccd/schoolsearch/school_list.asp?ID=390437700405&Miles=20&Search=1&Zip=44699) | 1200 Eastport Avenue | 210 | 11.00 | 6 | 0 |
| [Elementary School](https://nces.ed.gov/ccd/schoolsearch/school_detail.asp?ID=390437700406&Miles=20&Search=1&Zip=44699) | 320 Trenton Avenue | 226 | 14.50 | 5 | 0 |
| [Middle School](https://nces.ed.gov/ccd/schoolsearch/school_detail.asp?DistrictType=1&DistrictType=2&DistrictType=3&DistrictType=4&DistrictType=5&DistrictType=6&DistrictType=7&ID=390437700404&Miles=20&NumOfSchoolsRange=more&NumOfStudentsRange=more&SchoolPageNum=4&Search=1&Zip=44681) | 215 E. 6th Street | 358 | 20.75 | 7 | 0 |
| [High School](https://nces.ed.gov/ccd/schoolsearch/school_detail.asp?ID=390437700405&Miles=20&Search=1&Zip=44699) | 4205 Indian Hill Road | 394 | 26.50 | 16 | 1 |
| Central Office | 201 N. 3rd Street | — | — | 2 | 1 |
| Field House | 409 E. 11th Street | — | — | 3 | 0 |
| 全部六处站点 | | — | — | **39** | **2** |

[教师全职当量（FTE）](https://nces.ed.gov/ccd/pdf/pau081agen.pdf#page=49)按教师任职时间占全职工作时间的比例加总。两名半职教师合计 1 FTE。高中的 26.50 FTE 代表相当于 26.5 个全职岗位的工作量，无法据此推算教师人数、教室数或终端数。Primary School 学生数取自 NCES 检索结果，教师全职当量由 [PlainSchools 学校档案](https://plainschools.com/schools/claymont-primary-school-oh) 补充。其他三所学校见各行 NCES 链接。采购表仅覆盖文件列出的校点，不对未列站点推算设备。

- 初中和高中分别有 358 人和 394 人，相差 36 人。接入设备需求分别为 7 台、16 台，相差 9 台。现有资料没有逐间端口使用明细，无法确定差异来自哪些具体设备。
- 招标要求维持各配线间原有接线容量，允许用端口密度更高的产品减少台数。接入交换机需支持至少 10 Gb/s 的交换机互联、PoE+ 和每台至少 370 W 的可用供电能力。这些要求只适用于该项目。
- 39 台是六处站点列出的接入交换机需求之和。各机房端口组成未公开，不能从招标台数推算实际占用率。

## 按安装位置统计的在用设备

[第 28 页所用的逐间清单](school-model.md)来自 Caldwell Parish 学区。Columbia 小学及 Caldwell Parish 初中各列出 6 台交换机，分别有 208 和 288 个标称端口。按房间保留原容量时，统一替换为 48 口设备分别至少需 5 和 6 台。

## 学区实际管理的设备

**Deer Park Community City** 的 [NCES 学区档案](https://nces.ed.gov/ccd/districtsearch/district_detail.asp?DistrictPageNum=3&ID2=3904385&Miles=20&Search=1&Zip=45014) 列出 2025–26 学年两所学校，2024–25 学年学生 1,044 人。[2026 年设备清单 第 3 页](https://publicdata.usac.org/EPC/Prd/Form470/260008907/129885/20847789-USAC_FCC_FORM_470_APPLICATION_260008907_CERTIFIED.pdf#page=3) 的托管范围为两栋教学楼，以下为学区自有设备约数。

| 类型 | 型号及数量 | 合计 |
|---|---|---:|
| 交换机 | 5420F-48P 3 台、X440 11 台、X440-G2 19 台、5320-48P 1 台、X465-24MU-B1 3 台、X460-G2 3 台 | 约 40 台 |
| AP | AP305c 30 台、AP410c 60 台、AP460 16 台、AP250 / AP550 合计 80 台 | 约 186 台 |

只统计托管条目的实物，X465 的许可申请未重复计数。两栋楼的清单没有逐校拆分。[St. Martin Parish 厂商案例](https://www.ruckusnetworks.com/resources/case-studies/st-martin-parish/) 披露了约 7,500 名学生、985 名员工和 495 台在用 AP。两份资料覆盖范围不同，不能据此设定每间教室的 AP 数。

## 无线接入与供电

- [Lakeland 学区案例](https://casestudies.ui.com/case-study/lakeland-school-district-building-a-reliable-budget-friendly-district-network) 描述部分教室同时使用 20–30 台学生电脑。第 16 页采用四间教室各 30 台与礼堂 120 台的对照算例。AP 数量需结合座位、覆盖、终端频段、信道占用与并发负载确定。参考 [HPE Aruba 射频设计](https://arubanetworking.hpe.com/techdocs/VSG/docs/010-campus-design/esp-campus-design-047-rf-design/) 和 [容量核算指南](https://arubanetworking.hpe.com/techdocs/aos/wifi-design-deploy/design-guides/lpv/network-capacity/)。
- [College Board 最低带宽表](https://bluebook.collegeboard.org/technology/networks/measure-speed-building) 列出大学先修课程考试每人下行 1 Mb/s、上行 0.2 Mb/s。120 人需要 120/24 Mb/s，三校加上假设的 400/100 Mb/s 其他流量，共 760/172 Mb/s。
- [Cisco Wireless 9176I 数据表](https://www.cisco.com/site/us/en/products/collateral/networking/wireless/access-points/wireless-9176-series-access-points-ds.html) 在 802.3at 和 802.3bt Class 5 两种条件下分别列出 2.5 Gb/s、10 Gb/s 的有线速率和 25.5 W、39 W 的设备侧最大 PoE 功耗。单口预算以协商分配与线损为准。这组规格不适用于所有 Wi-Fi 7 设备。
- 第 19 页另设一组供电算例。8 × 25 W + 6 × 15 W + 4 × 5 W = 310 W。可用功率为 370 W 时余 60 W，故障后仅剩 250 W 时缺 60 W。这里的分配值与电源故障条件均为演算输入。

## 校园主干演算

第 37 页以每个配线间一组上联、每条万兆线路两端各一个光模块、每条占用两芯为条件。[Eastmont 初中招标书](https://www.eastmont206.org/departments/technology/files/documents/Erate/2025/RFP%20ESD20250116-EJHS-Fiber.pdf#page=2) 只为 9 个配线间和万兆升级目标提供依据。下表的单、双上联都是对照演算。

| 配线间与接法 | 万兆线路 | 主机房接入侧光口 | 两端光模块与在用纤芯 |
| --- | --- | --- | --- |
| 3 处，双上联 | 6 条 | 共 6 个，每台核心 3 个 | 12 个光模块，合计占用 12 芯。对应第 32 页单栋高中。 |
| 5 处，双上联 | 10 条 | 共 10 个，每台核心 5 个 | 20 个光模块，合计占用 20 芯。比原来增加 8 个模块、8 芯光纤。 |
| 9 处，单上联 | 9 条 | 共 9 个 | 18 个光模块，合计占用 18 芯。每个配线间占用 2 芯。 |
| 9 处，双上联 | 18 条 | 共 18 个，每台核心 9 个 | 36 个光模块，合计占用 36 芯。每个配线间占用 4 芯。 |
| 扩容核查 | 按实际上联组数统计 | 另计核心互联、服务器和出口所用端口 | 逐段检查剩余纤芯、模块距离、光纤类型和管道路由。共用光缆会影响冗余效果。 |
