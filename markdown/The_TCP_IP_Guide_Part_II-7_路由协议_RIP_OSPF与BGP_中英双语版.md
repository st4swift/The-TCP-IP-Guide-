# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第二卷 第七部分：TCP/IP 路由协议（RIP、OSPF 与 BGP）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section II, Part II-7: TCP/IP Routing Protocols — Chapters 37–41 (pp. 664–761)

## Table of Contents / 目录

- [Part II-7: TCP/IP Routing Protocols (Gateway Protocols) / 第 II-7 部分：TCP/IP 路由协议（网关协议）](#part-ii-7-tcpip-routing-protocols-gateway-protocols-第-ii-7-部分tcpip-路由协议网关协议)
- [Chapter 37: Overview of Key Routing Protocol Concepts / 第 37 章：关键路由协议概念概述](#chapter-37-overview-of-key-routing-protocol-concepts-第-37-章关键路由协议概念概述)
  - [Routing Protocol Architectures / 路由协议架构](#routing-protocol-architectures-路由协议架构)
    - [Core Architecture / 核心架构](#core-architecture-核心架构)
    - [Autonomous System (AS) Architecture / 自治系统（AS）架构](#autonomous-system-as-architecture-自治系统as架构)
  - [Modern Protocol Types: Interior and Exterior Routing Protocols / 现代协议类型：内部路由协议与外部路由协议](#modern-protocol-types-interior-and-exterior-routing-protocols-现代协议类型内部路由协议与外部路由协议)
  - [Routing Protocol Algorithms and Metrics / 路由协议算法与度量标准](#routing-protocol-algorithms-and-metrics-路由协议算法与度量标准)
    - [Distance-Vector (Bellman-Ford) Routing Protocol Algorithm / 距离矢量（Bellman-Ford）路由协议算法](#distance-vector-bellman-ford-routing-protocol-algorithm-距离矢量bellman-ford路由协议算法)
    - [Link-State (Shortest-Path First) Routing Protocol Algorithm / 链路状态（最短路径优先）路由协议算法](#link-state-shortest-path-first-routing-protocol-algorithm-链路状态最短路径优先路由协议算法)
    - [Hybrid Routing Protocol Algorithms / 混合路由协议算法](#hybrid-routing-protocol-algorithms-混合路由协议算法)
  - [Static and Dynamic Routing Protocols / 静态与动态路由协议](#static-and-dynamic-routing-protocols-静态与动态路由协议)
- [Chapter 38: Routing Information Protocol (RIP, RIP-2, and RIPng) / 第 38 章：路由信息协议（RIP、RIP-2 和 RIPng）](#chapter-38-routing-information-protocol-rip-rip-2-and-ripng-第-38-章路由信息协议riprip-2-和-ripng)
  - [RIP Overview / RIP 概述](#rip-overview-rip-概述)
    - [RIP Standardization / RIP 标准化](#rip-standardization-rip-标准化)
    - [RIP Operational Overview, Advantages, and Limitations / RIP 运行概述、优势与局限性](#rip-operational-overview-advantages-and-limitations-rip-运行概述优势与局限性)
    - [Development of RIP Version 2 (RIP-2) and RIPng for IPv6 / RIP 第 2 版（RIP-2）与用于 IPv6 的 RIPng 的发展](#development-of-rip-version-2-rip-2-and-ripng-for-ipv6-rip-第-2-版rip-2与用于-ipv6-的-ripng-的发展)
  - [RIP Route Determination Algorithm and Metric / RIP 路由确定算法与度量标准](#rip-route-determination-algorithm-and-metric-rip-路由确定算法与度量标准)
    - [RIP Routing Information and Route Distance Metric / RIP 路由信息与路由距离度量](#rip-routing-information-and-route-distance-metric-rip-路由信息与路由距离度量)
    - [RIP Route Determination Algorithm / RIP 路由确定算法](#rip-route-determination-algorithm-rip-路由确定算法)
    - [RIP Route Determination and Information Propagation / RIP 路由确定与信息传播](#rip-route-determination-and-information-propagation-rip-路由确定与信息传播)
    - [Default Routes / 默认路由](#default-routes-默认路由)
  - [RIP General Operation, Messaging, and Timers / RIP 总体运行机制、消息传递与定时器](#rip-general-operation-messaging-and-timers-rip-总体运行机制消息传递与定时器)
    - [RIP Messages and Basic Message Types / RIP 消息与基本消息类型](#rip-messages-and-basic-message-types-rip-消息与基本消息类型)
    - [RIP Update Messaging and the 30-Second Timer / RIP 更新消息与 30 秒定时器](#rip-update-messaging-and-the-30-second-timer-rip-更新消息与-30-秒定时器)
    - [Preventing Stale Information: The Timeout Timer / 防止信息过时：超时定时器](#preventing-stale-information-the-timeout-timer-防止信息过时超时定时器)
    - [Removing Stale Information: The Garbage-Collection Timer / 清除过时信息：垃圾回收定时器](#removing-stale-information-the-garbage-collection-timer-清除过时信息垃圾回收定时器)
    - [Triggered Updates / 触发更新](#triggered-updates-触发更新)
  - [RIP Problems and Some Resolutions / RIP 的问题与部分解决方案](#rip-problems-and-some-resolutions-rip-的问题与部分解决方案)
    - [Issues with RIP’s Algorithm / RIP 算法的问题](#issues-with-rips-algorithm-rip-算法的问题)
    - [Slow Convergence / 收敛缓慢](#slow-convergence-收敛缓慢)
    - [Routing Loops / 路由环路](#routing-loops-路由环路)
    - [Counting to Infinity / 无穷计数](#counting-to-infinity-无穷计数)
    - [Small Infinity / 无穷大取值较小](#small-infinity-无穷大取值较小)
    - [Issues with RIP’s Metric / RIP 度量标准的问题](#issues-with-rips-metric-rip-度量标准的问题)
  - [RIP Special Features for Resolving RIP Algorithm Problems / 用于解决 RIP 算法问题的特殊特性](#rip-special-features-for-resolving-rip-algorithm-problems-用于解决-rip-算法问题的特殊特性)
    - [Split Horizon / 水平分割](#split-horizon-水平分割)
    - [Split Horizon with Poisoned Reverse / 带毒性逆转的水平分割](#split-horizon-with-poisoned-reverse-带毒性逆转的水平分割)
    - [Triggered Updates / 触发更新](#triggered-updates-触发更新)
    - [Hold Down / 抑制](#hold-down-抑制)
  - [RIP Version-Specific Message Formats and Features / RIP 各版本特有的报文格式与特性](#rip-version-specific-message-formats-and-features-rip-各版本特有的报文格式与特性)
    - [RIP Version 1 (RIP-1) Message Format and Features / RIP 第 1 版（RIP-1）报文格式与特性](#rip-version-1-rip-1-message-format-and-features-rip-第-1-版rip-1报文格式与特性)
    - [RIP-1 Messaging / RIP-1 报文传输](#rip-1-messaging-rip-1-报文传输)
    - [RIP-1 Message Format / RIP-1 报文格式](#rip-1-message-format-rip-1-报文格式)
    - [RIP-1 Version-Specific Features / RIP-1 版本特有特性](#rip-1-version-specific-features-rip-1-版本特有特性)
    - [RIP Version 2 (RIP-2) Message Format and Features / RIP 第 2 版（RIP-2）报文格式与特性](#rip-version-2-rip-2-message-format-and-features-rip-第-2-版rip-2报文格式与特性)
    - [RIP-2 Version-Specific Features / RIP-2 版本特有特性](#rip-2-version-specific-features-rip-2-版本特有特性)
    - [RIP-2 Messaging / RIP-2 报文传输](#rip-2-messaging-rip-2-报文传输)
    - [RIP-2 Message Format / RIP-2 报文格式](#rip-2-message-format-rip-2-报文格式)
    - [RIPng (RIPv6) Message Format and Features / RIPng（RIPv6）报文格式与特性](#ripng-ripv6-message-format-and-features-ripngripv6报文格式与特性)
    - [RIPng Version-Specific Features / RIPng 版本特有特性](#ripng-version-specific-features-ripng-版本特有特性)
    - [RIPng Messaging / RIPng 报文传输](#ripng-messaging-ripng-报文传输)
    - [RIPng Message Format / RIPng 报文格式](#ripng-message-format-ripng-报文格式)
- [Chapter 39: Open Shortest Path First (OSPF) / 第 39 章：开放最短路径优先（OSPF）](#chapter-39-open-shortest-path-first-ospf-第-39-章开放最短路径优先ospf)
  - [OSPF Overview / OSPF 概述](#ospf-overview-ospf-概述)
    - [Development and Standardization of OSPF / OSPF 的发展与标准化](#development-and-standardization-of-ospf-ospf-的发展与标准化)
    - [Overview of OSPF Operation / OSPF 运行概述](#overview-of-ospf-operation-ospf-运行概述)
    - [OSPF Features and Drawbacks / OSPF 的特性与缺点](#ospf-features-and-drawbacks-ospf-的特性与缺点)
  - [OSPF Basic Topology and the Link-State Database (LSDB) / OSPF 基本拓扑与链路状态数据库（LSDB）](#ospf-basic-topology-and-the-link-state-database-lsdb-ospf-基本拓扑与链路状态数据库lsdb)
    - [OSPF Basic Topology / OSPF 基本拓扑](#ospf-basic-topology-ospf-基本拓扑)
    - [LSDB Information Storage and Propagation / LSDB 信息存储与传播](#lsdb-information-storage-and-propagation-lsdb-信息存储与传播)
  - [OSPF Hierarchical Topology / OSPF 分层拓扑](#ospf-hierarchical-topology-ospf-分层拓扑)
    - [OSPF Areas / OSPF 区域](#ospf-areas-ospf-区域)
    - [Router Roles in OSPF Hierarchical Topology / OSPF 分层拓扑中的路由器角色](#router-roles-in-ospf-hierarchical-topology-ospf-分层拓扑中的路由器角色)
  - [OSPF Route Determination Using SPF Trees / 使用 SPF 树进行 OSPF 路由确定](#ospf-route-determination-using-spf-trees-使用-spf-树进行-ospf-路由确定)
    - [The SPF Tree / SPF 树](#the-spf-tree-spf-树)
    - [OSPF Route Determination / OSPF 路由确定](#ospf-route-determination-ospf-路由确定)
  - [OSPF General Operation / OSPF 常规运行](#ospf-general-operation-ospf-常规运行)
    - [OSPF Message Types / OSPF 消息类型](#ospf-message-types-ospf-消息类型)
    - [OSPF Messaging / OSPF 消息传递](#ospf-messaging-ospf-消息传递)
    - [OSPF Message Authentication / OSPF 消息认证](#ospf-message-authentication-ospf-消息认证)
  - [OSPF Message Formats / OSPF 消息格式](#ospf-message-formats-ospf-消息格式)
    - [OSPF Common Header Format / OSPF 通用首部格式](#ospf-common-header-format-ospf-通用首部格式)
    - [OSPF Hello Message Format / OSPF Hello 消息格式](#ospf-hello-message-format-ospf-hello-消息格式)
    - [OSPF Database Description Message Format / OSPF 数据库描述消息格式](#ospf-database-description-message-format-ospf-数据库描述消息格式)
    - [OSPF Link State Request Message Format / OSPF 链路状态请求消息格式](#ospf-link-state-request-message-format-ospf-链路状态请求消息格式)
    - [OSPF Link State Update Message Format / OSPF 链路状态更新消息格式](#ospf-link-state-update-message-format-ospf-链路状态更新消息格式)
    - [OSPF Link State Acknowledgment Message Format / OSPF 链路状态确认消息格式](#ospf-link-state-acknowledgment-message-format-ospf-链路状态确认消息格式)
    - [OSPF Link State Advertisements and the LSA Header Format / OSPF 链路状态通告与 LSA 首部格式](#ospf-link-state-advertisements-and-the-lsa-header-format-ospf-链路状态通告与-lsa-首部格式)
- [Chapter 40: Border Gateway Protocol (BGP/BGP-4) / 第 40 章：边界网关协议（BGP/BGP-4）](#chapter-40-border-gateway-protocol-bgpbgp-4-第-40-章边界网关协议bgpbgp-4)
  - [BGP Overview / BGP 概述](#bgp-overview-bgp-概述)
    - [BGP Versions and Defining Standards / BGP 版本与定义标准](#bgp-versions-and-defining-standards-bgp-版本与定义标准)
    - [Overview of BGP Functions and Features / BGP 功能与特性概述](#overview-of-bgp-functions-and-features-bgp-功能与特性概述)
  - [BGP Topology / BGP 拓扑](#bgp-topology-bgp-拓扑)
    - [BGP Speakers, Router Roles, Neighbors, and Peers / BGP 发言者、路由器角色、邻居与对等体](#bgp-speakers-router-roles-neighbors-and-peers-bgp-发言者路由器角色邻居与对等体)
  - [BGP AS Types, Traffic Flows, and Routing Policies / BGP AS 类型、流量流向与路由策略](#bgp-as-types-traffic-flows-and-routing-policies-bgp-as-类型流量流向与路由策略)
    - [BGP Traffic Flow and Traffic Types / BGP 流量流向与流量类型](#bgp-traffic-flow-and-traffic-types-bgp-流量流向与流量类型)
    - [BGP AS Types / BGP AS 类型](#bgp-as-types-bgp-as-类型)
    - [BGP AS Routing Policies / BGP AS 路由策略](#bgp-as-routing-policies-bgp-as-路由策略)
    - [Issues with Routing Policies and Internetwork Design / 路由策略与互联网络设计问题](#issues-with-routing-policies-and-internetwork-design-路由策略与互联网络设计问题)
  - [BGP Route Storage and Advertisement / BGP 路由存储与通告](#bgp-route-storage-and-advertisement-bgp-路由存储与通告)
    - [BGP Route Information Management Functions / BGP 路由信息管理功能](#bgp-route-information-management-functions-bgp-路由信息管理功能)
    - [BGP Routing Information Bases (RIBs) / BGP 路由信息库（RIB）](#bgp-routing-information-bases-ribs-bgp-路由信息库rib)
  - [BGP Path Attributes and Algorithm Overview / BGP 路径属性与算法概述](#bgp-path-attributes-and-algorithm-overview-bgp-路径属性与算法概述)
    - [BGP Path Attribute Classes / BGP 路径属性类别](#bgp-path-attribute-classes-bgp-路径属性类别)
    - [BGP Path Attribute Characteristics / BGP 路径属性特征](#bgp-path-attribute-characteristics-bgp-路径属性特征)
  - [BGP Route Determination and the BGP Decision Process / BGP 路由确定与 BGP 决策过程](#bgp-route-determination-and-the-bgp-decision-process-bgp-路由确定与-bgp-决策过程)
    - [BGP Decision Process Phases / BGP 决策过程阶段](#bgp-decision-process-phases-bgp-决策过程阶段)
    - [Criteria for Assigning Preferences to Routes / 为路由分配优先级的标准](#criteria-for-assigning-preferences-to-routes-为路由分配优先级的标准)
    - [Limitations on BGP’s Ability to Select Efficient Routes / BGP 选择高效路由能力的局限性](#limitations-on-bgps-ability-to-select-efficient-routes-bgp-选择高效路由能力的局限性)
    - [Originating New Routes and Withdrawing Unreachable Routes / 发起新路由与撤销不可达路由](#originating-new-routes-and-withdrawing-unreachable-routes-发起新路由与撤销不可达路由)
  - [BGP General Operation and Messaging / BGP 的常规操作与消息机制](#bgp-general-operation-and-messaging-bgp-的常规操作与消息机制)
    - [Speaker Designation and Connection Establishment / 发言人指定与连接建立](#speaker-designation-and-connection-establishment-发言人指定与连接建立)
    - [Route Information Exchange / 路由信息交换](#route-information-exchange-路由信息交换)
    - [Connectivity Maintenance / 连通性维护](#connectivity-maintenance-连通性维护)
    - [Error Reporting / 差错报告](#error-reporting-差错报告)
  - [BGP Detailed Messaging, Operation, and Message Formats / BGP 详细消息机制、操作与消息格式](#bgp-detailed-messaging-operation-and-message-formats-bgp-详细消息机制操作与消息格式)
    - [BGP Message Generation and Transport / BGP 消息生成与传输](#bgp-message-generation-and-transport-bgp-消息生成与传输)
    - [BGP General Message Format / BGP 通用消息格式](#bgp-general-message-format-bgp-通用消息格式)
  - [BGP Connection Establishment: Open Messages / BGP 连接建立：Open 消息](#bgp-connection-establishment-open-messages-bgp-连接建立open-消息)
    - [BGP Open Message Functions / BGP Open 消息的功能](#bgp-open-message-functions-bgp-open-消息的功能)
    - [BGP Open Message Format / BGP Open 消息格式](#bgp-open-message-format-bgp-open-消息格式)
  - [BGP Route Information Exchange: Update Messages / BGP 路由信息交换：Update 消息](#bgp-route-information-exchange-update-messages-bgp-路由信息交换update-消息)
    - [BGP Update Message Contents / BGP Update 消息的内容](#bgp-update-message-contents-bgp-update-消息的内容)
    - [BGP Update Message Format / BGP Update 消息格式](#bgp-update-message-format-bgp-update-消息格式)
  - [BGP Connectivity Maintenance: Keepalive Messages / BGP 连通性维护：Keepalive 消息](#bgp-connectivity-maintenance-keepalive-messages-bgp-连通性维护keepalive-消息)
    - [The BGP Hold Timer and Keepalive Message Interval / BGP 保持定时器与 Keepalive 消息间隔](#the-bgp-hold-timer-and-keepalive-message-interval-bgp-保持定时器与-keepalive-消息间隔)
    - [BGP Keepalive Message Format / BGP Keepalive 消息格式](#bgp-keepalive-message-format-bgp-keepalive-消息格式)
  - [BGP Error Reporting: Notification Messages / BGP 差错报告：Notification 消息](#bgp-error-reporting-notification-messages-bgp-差错报告notification-消息)
    - [BGP Notification Message Functions / BGP Notification 消息的功能](#bgp-notification-message-functions-bgp-notification-消息的功能)
    - [BGP Notification Message Format / BGP Notification 消息格式](#bgp-notification-message-format-bgp-notification-消息格式)
- [Chapter 41: Other Routing Protocols / 第 41 章：其他路由协议](#chapter-41-other-routing-protocols-第-41-章其他路由协议)
  - [TCP/IP Gateway-to-Gateway Protocol (GGP) / TCP/IP 网关到网关协议（GGP）](#tcpip-gateway-to-gateway-protocol-ggp-tcpip-网关到网关协议ggp)
  - [The HELLO Protocol (HELLO) / HELLO 协议（HELLO）](#the-hello-protocol-hello-hello-协议hello)
  - [Interior Gateway Routing Protocol (IGRP) / 内部网关路由协议（IGRP）](#interior-gateway-routing-protocol-igrp-内部网关路由协议igrp)
  - [Enhanced Interior Gateway Routing Protocol (EIGRP) / 增强型内部网关路由协议（EIGRP）](#enhanced-interior-gateway-routing-protocol-eigrp-增强型内部网关路由协议eigrp)
  - [TCP/IP Exterior Gateway Protocol (EGP) / TCP/IP 外部网关协议（EGP）](#tcpip-exterior-gateway-protocol-egp-tcpip-外部网关协议egp)

### List of Figures / 插图目录

- Figure 37-1: TCP/IP autonomous system (AS) routing architecture. This diagram shows a simplified Internet organized into three ASes, each of which is managed independently from the others. Communication within each AS is done using an interior routing protocol chosen by that AS’s administrators (thin links). Communication between ASes must be done using a common exterior routing protocol (thick links). Internal routers are shown in lighter text, and border routers are shown in black text. / 图 37-1：TCP/IP 自治系统（AS）路由架构。该图展示了一个简化后的互联网，它被组织为三个彼此独立管理的自治系统（AS）。每个 AS 内部的通信使用由该 AS 管理员选择的内部路由协议（细连线）；AS 之间的通信则必须使用公共的外部路由协议（粗连线）。内部路由器以较浅的文字显示，边界路由器以黑色文字显示。
- Figure 38-1: Sample RIP AS — This is an example of a simple AS that contains four physical networks and four routers. / 图 38-1：RIP 示例自治系统——这是一个包含四个物理网络和四个路由器的简单自治系统示例。
- Figure 38-2: Propagation of network routing information using RIP — This composite diagram illustrates the five steps in propagating route information about Network N1 from Router RA to the rest of the AS. In step 1, the information is sent from Router RA to both of its connected networks. In step 2, it reaches Routers RB and RC, which then know they can reach Network N1 through Router RA at a cost of one additional hop. In step 3, these two routers send this information on their networks, and in step 4, it reaches Router RD. In step 5, Router RD sends out the information, but no other routers are around to receive it. / 图 38-2：使用 RIP 传播网络路由信息——这幅组合图展示了关于网络 N1 的路由信息从路由器 RA 传播到自治系统其余部分的五个步骤。在第 1 步中，信息从路由器 RA 发送到它所连接的两个网络。在第 2 步中，信息到达路由器 RB 和 RC，它们于是知道可以经由路由器 RA 以增加 1 跳的代价到达网络 N1。在第 3 步中，这两个路由器在各自的网络上发送该信息；在第 4 步中，信息到达路由器 RD。在第 5 步中，路由器 RD 发送出该信息，但周围没有其他路由器可以接收。
- Figure 38-3: The RIP counting to infinity problem — This composite diagram shows part of the AS illustrated previously in Figure 38-1. The top panel (1) shows the normal state of the network, with Router RB able to reach Network N1 through Router RA at a cost of 2. In panel 2, the link between Router RA and Network N1 is broken. Router RA changes its cost to reach Network N1 to 16 (RIP infinity). In panel 3, before Router RA can send out this update to Router RB, it receives a routine RIP message from Router RB indicating that Network N1 can be reached for a cost of 2. Router RA is then fooled into thinking that it can use Router RB as an alternate route to Network N1, even though Router RB’s information originally came from Router RA in the first place. In panel 4, Router RA then sends this bogus information out, which is received by Router RB in panel 5. Router RB then increases its cost to 4, and on its next cycle will send this to Router RA, which will increase its cost to 5, and so on. This cycle will continue, with both routers “counting to infinity” (cost of 16). / 图 38-3：RIP 的无穷计数问题——这幅组合图展示了先前图 38-1 所示自治系统的一部分。顶部的图（1）显示了网络的正常状态，路由器 RB 能够经由路由器 RA 以代价 2 到达网络 N1。在图（2）中，路由器 RA 与网络 N1 之间的链路断开。路由器 RA 将其到达网络 N1 的代价改为 16（RIP 无穷大）。在图（3）中，路由器 RA 尚未将该更新发送给路由器 RB，就先收到了路由器 RB 发来的一条常规 RIP 消息，表明可以以代价 2 到达网络 N1。路由器 RA 因此被误导，以为可以使用路由器 RB 作为到达网络 N1 的备用路由，尽管路由器 RB 的这条信息原本就是从路由器 RA 那里得来的。在图（4）中，路由器 RA 将这条虚假信息发送出去，并在图（5）中被路由器 RB 收到。路由器 RB 随后将其代价增加到 4，并在下一个周期将其发送给路由器 RA，后者又会将其代价增加到 5，依此类推。这个循环会一直持续下去，两台路由器不断“计数到无穷大”（代价 16）。
- Figure 38-4: RIP problem solving using split horizon with poisoned reverse — The top panel in this diagram (1) shows the same example as in Figure 38-3. In panel 2, as before, the link between Router RA and Network N1 is broken, just as Router RB is ready to send out its routine update. However, the split horizon with poisoned reverse feature means it sends different messages on its two links. On the network that connects it to Router RA, it sends a route advertisement with a cost of 16. In panel 3, Router RA receives this, which it will discard, ensuring no counting to infinity problem occurs. On Router RA’s next cycle, it will update Router RB to tell it that Network N1 is no longer reachable. / 图 38-4：使用带毒性逆转的水平分割解决 RIP 问题——此图上方（面板 1）展示了与图 38-3 相同的示例。在面板 2 中，与之前一样，正当路由器 RB 准备发送例行更新时，路由器 RA 与网络 N1 之间的链路断开。不过，带毒性逆转的水平分割特性使其在两条链路上发送不同的报文：在与路由器 RA 相连的网络上，它发送开销为 16 的路由通告。在面板 3 中，路由器 RA 收到该通告并将其丢弃，从而确保不会发生无穷计数问题。在路由器 RA 的下一个更新周期中，它将更新路由器 RB，告知其网络 N1 已不可达。
- Figure 38-5: RIP-1 message format — The RIP-1 message format can contain up to 25 RIP entries. Here, RIP entry 1 is shown with each of its constituent subfields. / 图 38-5：RIP-1 报文格式——RIP-1 报文格式最多可包含 25 个 RIP 条目。图中展示了第 1 个 RIP 条目及其各个子字段。
- Figure 38-6: RIP-2 message format — The RIP entries of RIP-1 are called Route Table Entries (RTEs) in RIP-2; the message format can contain up to 25. The format of RTE 1 is shown here with each of its subfields (the others are summarized to save space). / 图 38-6：RIP-2 报文格式——RIP-1 中的 RIP 条目在 RIP-2 中称为路由表条目（RTE）；该报文格式最多可包含 25 个 RTE。图中展示了 RTE 1 及其各个子字段（其余条目为节省空间而省略）。
- Figure 38-7: RIPng message format — RIPng retains the use of RTEs from RIP-2, but their format has been changed to accommodate the much larger IPv6 address size. The limit of 25 entries per message has also been eliminated. / 图 38-7：RIPng 报文格式——RIPng 沿用了 RIP-2 中的 RTE，但其格式已作更改以适应大得多的 IPv6 地址长度。此外，每条报文最多 25 个条目的限制也已被取消。
- Figure 39-1: Sample OSPF AS This is the same AS that you looked at in RIP (as shown in Figure 38-1 in Chapter 38), but with the addition of a link between the two Routers RB and RC. / 图 39-1：OSPF 示例自治系统。这与你在 RIP 中看到的自治系统（第 38 章的图 38-1）相同，但在路由器 RB 与 RC 之间增加了一条链路。
- Figure 39-2: Sample OSPF hierarchical topology AS This is the same AS you saw in Figure 39-1, but it’s arranged into OSPF hierarchical topology. The AS has been split evenly into Area 1 and Area 2. Area 0 contains Routers RB and RC, which are area border routers for both Area 1 and Area 2 in this very simple example. / 图 39-2：OSPF 分层拓扑示例自治系统。这与图 39-1 中的自治系统相同，但排列成了 OSPF 分层拓扑。该 AS 被均等地划分为 Area 1 和 Area 2。在这个非常简单的示例中，Area 0 包含路由器 RB 和 RC，它们同时担任 Area 1 和 Area 2 的区域边界路由器。
- Figure 39-3: Sample OSPF AS with Costs This is the same sample AS that is shown in Figure 39-1, but with costs assigned to each of the links between routers and networks. Costs between routers and networks are applied only in the direction from the router to the network. / 图 39-3：带开销的 OSPF 示例自治系统。这与图 39-1 所示的示例自治系统相同，但为路由器与网络之间的每条链路分配了开销。路由器与网络之间的开销仅在从路由器到网络的方向上计入。
- Figure 39-4: OSPF route determination using the SPF algorithm This diagram shows graphically how a router, in this case Router RC, determines the best path to various networks. The arrows here represent not the transfer of data, but rather the examination of various links from a router to other routers or networks. In panel 1, Router RC examines its LSDB and determines the cost for each of its directly linked devices. In panel 2, the second level of the SPF tree is constructed by adding to those numbers the costs of all routers/networks that connect to the routers/networks found in panel 1. (The black arrows represent looking back in the direction we came from in the prior step, which we don’t pursue.) In panel 3 the process continues, resulting in the determination of a cost of 5 for Router RC to reach Network N1 and 10 to reach Network N4. / 图 39-4：使用 SPF 算法进行 OSPF 路由确定。该图直观地展示了一台路由器（本例中为路由器 RC）如何确定通往各个网络的最佳路径。图中的箭头并不表示数据传输，而是表示从某台路由器出发检查通往其他路由器或网络的各条链路。在图 1 中，路由器 RC 检查其 LSDB，并确定每台直连设备的开销。在图 2 中，通过将图 1 中所找到路由器/网络相连的所有路由器/网络的开销加到这些数值上，构建出 SPF 树的第二层。（黑色箭头表示回溯到上一步来时的方向，我们不会继续追踪。）在图 3 中，这一过程继续进行，最终确定路由器 RC 到达网络 N1 的开销为 5，到达网络 N4 的开销为 10。
- Figure 39-5: OSPF calculated SPF tree This is a graphical representation of the SPF tree calculated in Figure 39-4, showing only the final results of the calculation process. / 图 39-5：OSPF 计算得出的 SPF 树。这是图 39-4 中计算所得 SPF 树的图形化表示，仅展示计算过程的最终结果。
- Figure 39-6: OSPF common header format Following this header, the body of the message includes a variable number of fields that depend on the message type. Each of the message formats is described in detail in RFC 2328. Since some are quite long, I will describe their fields only briefly here. / 图 39-6：OSPF 通用首部格式。在此首部之后，消息体包含数量可变的字段，具体取决于消息类型。每种消息格式在 RFC 2328 中都有详细说明。由于其中一些非常长，我在此仅简要介绍它们的字段。
- Figure 39-7: OSPF Hello message format / 图 39-7：OSPF Hello 消息格式
- Figure 39-8: OSPF Database Description message format / 图 39-8：OSPF 数据库描述消息格式
- Figure 39-9: OSPF Link State Request Message format / 图 39-9：OSPF 链路状态请求消息格式
- Figure 39-10: OSPF Link State Update message format / 图 39-10：OSPF 链路状态更新消息格式
- Figure 39-11: OSPF Link State Acknowledgment message format / 图 39-11：OSPF 链路状态确认消息格式
- Figure 39-12: OSPF Link State Advertisement header format / 图 39-12：OSPF 链路状态通告首部格式
- Figure 40-1: Sample BGP topology and designations / 图 40-1：BGP 拓扑与术语示例
- Figure 40-2: BGP general message format / 图 40-2：BGP 通用消息格式
- Figure 40-3: BGP Open message format / 图 40-3：BGP Open 消息格式
- Figure 40-4: BGP Update message format. This diagram shows the complete BGP Update message format, including a set of withdrawn routes, path attributes, and NLRI entries. The exploded view shows the substructure of the Attribute Type subfield of the Path Attributes, as described in Tables 40-9 and 40-10. / 图 40-4：BGP Update 消息格式。此图展示了完整的 BGP Update 消息格式，包括一组被撤销的路由、路径属性和 NLRI 条目。放大视图显示了路径属性中 Attribute Type 子字段的子结构，详见表 40-9 和表 40-10。
- Figure 40-5: BGP Keepalive message format / 图 40-5：BGP Keepalive 消息格式
- Figure 40-6: BGP Notification message format / 图 40-6：BGP Notification 消息格式

---
# Part II-7: TCP/IP Routing Protocols (Gateway Protocols) / 第 II-7 部分：TCP/IP 路由协议（网关协议）

Routing is not just one of the most important activities that take place at the network layer; it is also the function that really defines layer 3 of the OSI Reference Model. Routing is what enables small local networks to be linked together to form potentially huge internetworks that can span cities, countries, or even the entire globe. The job of routing is done by special devices called routers, which forward datagrams from network to network, allowing any device to send to any other device, even if the source has no idea where the destination is.

路由不仅是网络层发生的最重要的活动之一，也是真正定义 OSI 参考模型第 3 层的功能。正是路由使得小型局域网能够相互连接，形成可能横跨城市、国家乃至整个地球的庞大互联网络。路由工作由称为路由器的专用设备完成，它们将数据报从一个网络转发到另一个网络，使任何设备都能够向其他任何设备发送数据，即使源设备根本不知道目标设备位于何处。

Strictly speaking, an argument could be made that some routing protocols don’t belong in layer 3. For example, many of these protocols send messages using the Transmission Control Protocol (TCP) or User Datagram Protocol (UDP) at layer 4. Despite this, routing is inherently a layer 3 activity, and for this reason, it is traditional to consider routing protocols part of layer 3.

严格来说，人们可能会认为某些路由协议并不属于第 3 层。例如，其中许多协议使用第 4 层的传输控制协议（TCP）或用户数据报协议（UDP）来发送消息。尽管如此，路由本质上是一项第 3 层的活动，因此传统上仍将路由协议视为第 3 层的一部分。

Routing is a complicated subject. The short summary of the process is that routers decide how to forward a datagram based on its destination address, which is compared to information the router keeps in special routing tables. These tables contain entries for each of the networks the router knows about, telling the router which adjacent router the datagram should be sent to in order for it to reach its eventual destination.

路由是一个复杂的主题。对该过程的简短总结是：路由器根据数据报的目标地址决定如何转发它，具体做法是将该地址与路由器保存在专用路由表中的信息进行比较。这些路由表包含路由器所知晓的每个网络的条目，告诉路由器为了使数据报到达最终目的地，应将其发送给哪台相邻路由器。

As you can imagine, routing tables are critically important to the routing process. It is possible for these tables to be manually maintained by network administrators, but this is tedious and time-consuming and doesn’t allow routers to deal with changes or problems in the internetwork. Instead, most modern routers are designed with functionality that lets them share route information with other routers, so they can keep their routing tables up-to-date automatically. This information exchange is accomplished through the use of routing protocols.

可以想象，路由表对路由过程至关重要。虽然网络管理员可以手动维护这些表，但这样做既繁琐又耗时，而且无法让路由器应对互联网络中的变化或故障。相反，大多数现代路由器都具备与其他路由器共享路由信息的功能，从而能够自动保持路由表为最新状态。这种信息交换正是通过使用路由协议来实现的。

This part contains five chapters that provide a description of the most common routing (or gateway) protocols used in TCP/IP. The first chapter provides an overview of various concepts that are important to know in order to understand how routing protocols work, including an explanation of the difference between interior and exterior routing protocols. This sets the stage for the chapters that follow. In the second and third chapters, I thoroughly explain the two most commonly used interior routing protocols in TCP/IP: the Routing Information Protocol (RIP) and the Open Shortest Path First (OSPF) protocol. In the fourth chapter, I describe the Border Gateway Protocol (BGP), which is the exterior routing protocol used today on the Internet. The fifth chapter briefly discussing five historical, proprietary, or less commonly used routing protocols.

本部分包含五章，介绍 TCP/IP 中最常用的路由（或网关）协议。第一章概述了理解路由协议工作原理所需掌握的各种重要概念，包括内部路由协议与外部路由协议之间的区别，为后续章节奠定基础。在第二章和第三章中，我将深入讲解 TCP/IP 中最常用的两种内部路由协议：路由信息协议（RIP）和开放最短路径优先（OSPF）协议。在第四章中，我将介绍边界网关协议（BGP），它是当今互联网上使用的外部路由协议。第五章则简要讨论五种历史遗留的、专有的或较少使用的路由协议。

You may notice that the title of this part refers to both routing protocols and gateway protocols. These terms are interchangeable, and the word gateway appears in the name of several of the protocols. This is an artifact of the historical use of the term gateway in early TCP/IP standards to refer to the devices we now call routers. Today, the term gateway normally refers not to a router, but to a different type of network interconnection device, so this can be particularly confusing. The term routing protocol is now preferred, and it is the one I use.

你可能会注意到，本部分的标题同时提到了“路由协议”和“网关协议”。这两个术语可以互换使用，而且“网关”（gateway）一词也出现在好几种协议的名称中。这是早期 TCP/IP 标准将我们现在称为“路由器”的设备称为“网关”所留下的历史遗迹。如今，“网关”一词通常不再指路由器，而是指另一种类型的网络互连设备，因此这种用法可能会特别令人困惑。现在更倾向于使用“路由协议”这一术语，本书也将采用这一说法。

Like all topics related to routing, routing protocols are generally quite complex. I cover the major ones here in more detail than most general networking references, but even so, I am only scratching the surface, especially of the more complicated ones like OSPF. You can check out the referenced Internet standards (RFCs) for more details if you desire. Also note that there are some routing protocols in use on IP networks that I do not cover here, such as IS-IS (which is actually an OSI protocol and not formally part of TCP/IP).

与所有路由相关的主题一样，路由协议通常相当复杂。尽管本书对主要协议的介绍比大多数通用网络参考书更为详细，即便如此，我也只是触及了皮毛，尤其是对于 OSPF 这类较为复杂的协议。如果你想了解更详细的信息，可以查阅文中所引用的互联网标准（RFC）。此外还需注意，IP 网络上还有一些正在使用的路由协议本书未予涵盖，例如 IS-IS（它实际上是一个 OSI 协议，并非正式属于 TCP/IP）。

# Chapter 37: Overview of Key Routing Protocol Concepts / 第 37 章：关键路由协议概念概述

Routing protocols play an important part in the overall process of routing in an internetwork. It is therefore easiest to understand them in the scope of an overall discussion of routing. It’s difficult to describe the individual TCP/IP routing protocols without some background information on how routing protocols work. For this reason, I feel it is worth taking a brief look at key routing protocol concepts so that you will have more luck making sense of the routing protocols described in the next few chapters.

路由协议在互联网络的整个路由过程中起着重要作用。因此，在关于路由的总体讨论范围内理解它们是最容易的。如果缺少关于路由协议如何工作的背景信息，就很难描述各个具体的 TCP/IP 路由协议。出于这个原因，我认为有必要先简要了解一下关键的路由协议概念，这样你在理解接下来几章介绍的路由协议时会更加得心应手。

In this chapter, I will provide an overview of the routing protocol architectures, protocol types, algorithms, and metrics.

在本章中，我将概述路由协议的架构、协议类型、算法和度量标准。

## Routing Protocol Architectures / 路由协议架构

Let’s start with a look at routing protocol architectures. In this context, the word architecture refers to the way that an internetwork is structured. Once you have some networks and routers that you wish to connect together, there are any number of ways that you can do this. The architecture you choose is based on the way that routers are linked, and this has an impact on the way that routing is done and how routing protocols operate.

让我们先来看看路由协议架构。在此语境下，“架构”（architecture）一词指的是互联网络的组织结构方式。一旦你有了一些想要连接在一起的网络和路由器，就有无数种方式可以实现这一点。你所选择的架构取决于路由器的连接方式，而这又会影响路由的完成方式以及路由协议的运行方式。

### Core Architecture / 核心架构

TCP/IP and the Internet were developed simultaneously, so TCP/IP routing protocols evolved as the Internet itself did. Early architecture of the Internet consisted of a small number of core routers that contained comprehensive information about the internetwork. When the Internet was very small, adding more routers to this core expanded it. However, each time the core was expanded, the amount of routing information that needed to be maintained grew.

TCP/IP 与互联网是同步发展的，因此 TCP/IP 路由协议也随着互联网自身的发展而演进。互联网早期的架构由少量包含互联网络全面信息的核心路由器组成。当互联网规模很小时，通过向该核心中添加更多路由器即可实现扩展。然而，核心每扩展一次，需要维护的路由信息量也会随之增长。

Eventually, the core became too large, so a two-level hierarchy was formed to allow further expansion. Noncore routers were located on the periphery of the core and contained only partial routing information; they relied on the core routers for transmissions that went across the internetwork. A special routing protocol called the Gateway-to-Gateway Protocol (GGP) was used within the core of the internetwork, while another protocol called the Exterior Gateway Protocol (EGP) was used between noncore and core routers. The noncore routers were sometimes single, stand-alone routers that connected a single network to the core, or they could be sets of routers for an organization.

最终，核心变得过于庞大，于是形成了一种两级层次结构以支持进一步扩展。非核心路由器位于核心的外围，仅包含部分路由信息；对于跨越互联网络的传输，它们依赖于核心路由器。互联网络的核心内部使用了一种称为网关到网关协议（GGP）的专用路由协议，而在非核心路由器与核心路由器之间则使用了另一种称为外部网关协议（EGP）的协议。非核心路由器有时是将单个网络连接到核心的独立单台路由器，也可能是某个组织拥有的一组路由器。

This architecture served for a while, but it did not scale very well as the Internet grew. The problem was mainly due to the fact that there was only a single level to the architecture: Every router in the core had to communicate with every other router. Even with peripheral routers being kept outside the core, the amount of traffic in the core kept growing.

这种架构在一段时间内发挥了作用，但随着互联网的增长，它的可扩展性并不理想。问题主要在于核心架构本身只有一个层级：核心中的每台路由器都必须与其他每台核心路由器进行通信。即使将外围路由器隔离在核心之外，核心中的流量仍然在不断增长。

### Autonomous System (AS) Architecture / 自治系统（AS）架构

To resolve the scaling problem, a new architecture was created that moved away from the centralized concept of a core toward an architecture that was better suited to a larger and growing internetwork. This decentralized architecture treats the internetwork as a set of independent groups, with each group called an autonomous system (AS). An AS consists of a set of routers and networks controlled by a particular organization or administrative entity, which uses a single consistent policy for internal routing.

为了解决扩展性问题，人们创建了一种新架构，摆脱了集中式核心的概念，转而采用更适合大规模且不断增长的互联网络的架构。这种去中心化的架构将互联网络视为一组独立的群组，每个群组称为一个自治系统（AS）。一个 AS 由受特定组织或管理实体控制的一组路由器和网络组成，并采用单一且一致的内部路由策略。

The power of this system is that routing on the internetwork as a whole occurs between ASes and not individual routers. Information is shared between one and maybe a couple of routers in each AS, not every router in each AS. The details of routing within an AS are also hidden from the rest of the internetwork. This provides both flexibility for each AS to do routing as it sees fit (thus the name autonomous) and efficiency for the overall internetwork. Each AS has its own number, and the numbers are globally managed to make sure that they are unique across an internetwork (such as the Internet).

该系统的强大之处在于，整个互联网络上的路由是在 AS 之间而非单个路由器之间进行的。路由信息仅在每个 AS 中的一台或少数几台路由器之间共享，而无需在每个 AS 的每台路由器之间共享。AS 内部的路由细节也对互联网络的其他部分隐藏起来。这不仅为每个 AS 按其认为合适的方式执行路由提供了灵活性（“自治”之名即由此而来），还提高了整个互联网络的效率。每个 AS 都有自己独立的编号，这些编号由全球统一管理，以确保它们在整个互联网络（例如互联网）中是唯一的。

> **[Key Concept / 核心概念]** Large, modern TCP/IP internetworks can contain thousands of routers. To better manage routing in such an environment, routers are grouped into constructs called autonomous systems (ASes), each of which consists of a group of routers managed independently by a particular organization or entity.
>
> 大型现代 TCP/IP 互联网络可能包含数千台路由器。为了在这样的环境中更好地管理路由，路由器被划分为称为自治系统（AS）的结构，每个自治系统都由特定组织或实体独立管理的一组路由器组成。

## Modern Protocol Types: Interior and Exterior Routing Protocols / 现代协议类型：内部路由协议与外部路由协议

The different nature of routing within an AS and between ASes can be seen in the fact that the following distinct sets of TCP/IP routing protocols are used for each type:

AS 内部路由与 AS 之间路由的不同性质，体现在两者各自使用了以下两类截然不同的 TCP/IP 路由协议：

- **Interior Routing Protocols:** These protocols are used to exchange routing information between routers within an AS. Interior routing protocols are not used between ASes.

- **内部路由协议（Interior Routing Protocols）：** 这些协议用于在 AS 内部的路由器之间交换路由信息。内部路由协议不用于 AS 之间。

- **Exterior Routing Protocols:** These protocols are used to exchange routing information between ASes. They may in some cases be used between routers within an AS, but they primarily deal with exchanging information between ASes.

- **外部路由协议（Exterior Routing Protocols）：** 这些协议用于在 AS 之间交换路由信息。在某些情况下，它们也可以在 AS 内部的路由器之间使用，但主要负责在 AS 之间交换信息。

> **[Key Concept / 核心概念]** Interior routing protocols are used to share routing information within an autonomous system; each AS may use a different interior routing protocol because the system is, as the name says, autonomous. Exterior routing protocols convey routing data between ASes; each AS must use the same exterior protocol to ensure that it can communicate.
>
> 内部路由协议用于在自治系统内部共享路由信息；正如其名，由于系统是“自治”的，每个 AS 都可以使用不同的内部路由协议。外部路由协议用于在 AS 之间传递路由数据；每个 AS 必须使用相同的外部协议，以确保能够相互通信。

Since ASes are just sets of routers, you connect ASes by linking a router in one AS to a router in another AS. Architecturally, an AS consists of a set of routers with two different types of connectivity:

由于 AS 只是路由器的集合，因此可以通过将一个 AS 中的路由器连接到另一个 AS 中的路由器来连接各个 AS。从架构上讲，一个 AS 由具有两种不同连接类型的路由器组成：

- **Internal Routers:** Some routers in an AS connect only to other routers in the same AS. These run interior routing protocols.

- **内部路由器（Internal Routers）：** AS 中的部分路由器仅连接到同一 AS 内的其他路由器。这些路由器运行内部路由协议。

- **Border Routers:** Some routers in an AS connect both to routers within the AS and to routers in one or more other ASes. These devices are responsible for passing traffic between the AS and the rest of the internetwork. They run both interior and exterior routing protocols.

- **边界路由器（Border Routers）：** AS 中的部分路由器既连接到本 AS 内的路由器，又连接到一个或多个其他 AS 中的路由器。这些设备负责在 AS 与互联网络的其余部分之间传递流量。它们同时运行内部路由协议和外部路由协议。

Due to its advantages, the AS architecture, an example of which can be seen in Figure 37-1, has become the standard for TCP/IP networks, most notably the Internet. The division of routing protocols into the interior and exterior classifications has thus also become standard, and all modern TCP/IP routing protocols are first subdivided by type in this manner.

由于其诸多优势，AS 架构（如图 37-1 中的示例所示）已成为 TCP/IP 网络（尤其是互联网）的标准。因此，将路由协议划分为内部和外部两类也已成为标准，所有现代 TCP/IP 路由协议首先都是按这种方式进行分类的。

![Figure 37-1: TCP/IP autonomous system (AS) routing architecture. This diagram shows a simplified Internet organized into three ASes, each of which is managed independently from the others. Communication within each AS is done using an interior routing protocol chosen by that AS’s administrators (thin links). Communication between ASes must be done using a common exterior routing protocol (thick links). Internal routers are shown in lighter text, and border routers are shown in black text. / 图 37-1：TCP/IP 自治系统（AS）路由架构。该图展示了一个简化后的互联网，它被组织为三个彼此独立管理的自治系统（AS）。每个 AS 内部的通信使用由该 AS 管理员选择的内部路由协议（细连线）；AS 之间的通信则必须使用公共的外部路由协议（粗连线）。内部路由器以较浅的文字显示，边界路由器以黑色文字显示。](images/fig_37_1.png)

## Routing Protocol Algorithms and Metrics / 路由协议算法与度量标准

Another key differentiation of routing protocols is on the basis of the algorithms and metrics they use. An algorithm refers to a method that the protocol uses for determining the best route between any pair of networks, and for sharing routing information between routers. A metric is a measure of “cost” that is used to assess the efficiency of a particular route. Since internetworks can be quite complex, the algorithms and metrics of a protocol are very important, and they can be the determining factor in deciding that one protocol is superior to another.

区分路由协议的另一个关键依据是它们所采用的算法和度量标准。算法指的是协议用于确定任意一对网络之间的最佳路由以及在路由器之间共享路由信息的方法。度量标准则是衡量“开销”的指标，用于评估特定路由的效率。由于互联网络可能相当复杂，协议的算法和度量标准非常重要，它们往往是决定一种协议是否优于另一种协议的决定性因素。

There are two routing protocol algorithms that are most commonly encountered: distance vector and link state. There are also protocols that use a combination of these methods or other methods.

最常见的路由协议算法有两种：距离矢量算法和链路状态算法。此外，也有协议结合使用这些方法或采用其他方法。

### Distance-Vector (Bellman-Ford) Routing Protocol Algorithm / 距离矢量（Bellman-Ford）路由协议算法

A distance-vector routing algorithm, also called a Bellman-Ford algorithm after two of its inventors, is one where routes are selected based on the distance between networks. The distance metric is something simple—usually the number of hops, or routers, between them.

距离矢量路由算法（也以其两位发明者的名字命名为 Bellman-Ford 算法）是一种根据网络之间的距离来选择路由的算法。其距离度量标准很简单——通常是网络之间经过的跳数（即路由器数量）。

Routers using this type of protocol maintain information about the distance to all known networks in a table. They regularly send that table to each router they immediately connect with (their neighbors or peers). These routers then update their tables and send those tables to their neighbors. This causes distance information to propagate across the internetwork, so that eventually, each router obtains distance information about all networks on the internetwork.

使用此类协议的路由器会在一张表中维护到所有已知网络的距离信息。它们会定期将该表发送给与其直接相连的每台路由器（即它们的邻居或对等体）。这些路由器随后更新自己的表，再将这些表发送给它们的邻居。这使得距离信息在整个互联网络中传播开来，最终每台路由器都能获得互联网络上所有网络的距离信息。

Distance-vector routing protocols are somewhat limited in their ability to choose the best route. They also are subject to certain problems in their operation that must be worked around through the addition of special heuristics and features. Their chief advantages are simplicity and history (they have been used for a long time).

距离矢量路由协议在选择最佳路由方面的能力存在一定局限。它们在运行过程中还会遇到某些问题，必须通过添加特殊的启发式规则和功能加以规避。其主要优势在于简单性和悠久的历史（已被使用很长时间）。

### Link-State (Shortest-Path First) Routing Protocol Algorithm / 链路状态（最短路径优先）路由协议算法

A link-state algorithm selects routes based on a dynamic assessment of the shortest path between any two networks. For that reason, it’s also called a shortest-path first method.

链路状态算法基于对任意两个网络之间最短路径的动态评估来选择路由。因此，它也被称为最短路径优先（shortest-path first）方法。

Using this method, each router maintains a map describing the current topology of the internetwork. This map is updated regularly by testing reachability of different parts of the Internet, and by exchanging link-state information with other routers. The determination of the best route (or shortest path) can be made based on a variety of metrics that indicate the true cost of sending a datagram over a particular route.

使用这种方法时，每台路由器都会维护一张描述互联网络当前拓扑结构的地图。通过测试互联网络不同部分的可达性以及与其他路由器交换链路状态信息，这张地图会定期更新。最佳路由（或最短路径）的确定可以基于多种能够反映经由特定路由发送数据报真实开销的度量标准。

Link-state algorithms are much more powerful than distance-vector algorithms. They adapt dynamically to changing internetwork conditions, and they also allow routes to be selected based on more realistic metrics of cost than simply the number of hops between networks. However, they are more complicated to set up and use more computer processing resources than distance-vector algorithms, and they aren’t as well established.

链路状态算法比距离矢量算法强大得多。它们能够动态适应不断变化的互联网络状况，并且允许基于比单纯跳数更切合实际的开销度量标准来选择路由。然而，与距离矢量算法相比，它们的配置更为复杂，占用更多的计算机处理资源，且普及历史也没有那么悠久。

### Hybrid Routing Protocol Algorithms / 混合路由协议算法

There are also hybrid protocols that combine features from both types of algorithms, and other protocols that use completely different algorithms. For example, the Border Gateway Protocol (BGP) is a path-vector algorithm, which is somewhat similar to the distance-vector algorithm, but communicates much more detailed route information. It includes some of the attributes of distance-vector and link-state protocols, but is more than just a combination of the two.

此外还有一些结合了上述两种算法特性的混合协议，以及采用完全不同算法的其他协议。例如，边界网关协议（BGP）使用的是一种路径矢量算法，它与距离矢量算法有些相似，但会传递详细得多的路由信息。它包含距离矢量协议和链路状态协议的部分属性，但又不仅仅是两者的简单组合。

## Static and Dynamic Routing Protocols / 静态与动态路由协议

Finally, you may also occasionally see routing protocols categorized by type as static and dynamic. This terminology is somewhat misleading.

最后，你偶尔也可能会看到路由协议按类型被划分为静态和动态两种。这种术语其实有些误导性。

The term static routing simply refers to a situation where the routing tables are manually set up so that they remain static. In contrast, dynamic routing is the use of routing protocols to dynamically update routing tables. Thus, all routing protocols are dynamic. There is no such thing as a static routing protocol (unless you consider a network administrator who is editing a routing table a protocol).

“静态路由”一词仅指手动设置路由表以使其保持静态不变的情况。相比之下，“动态路由”是指使用路由协议来动态更新路由表。因此，所有路由协议都是动态的。并不存在所谓的“静态路由协议”（除非你把正在编辑路由表的网络管理员也当成一种协议）。

# Chapter 38: Routing Information Protocol (RIP, RIP-2, and RIPng) / 第 38 章：路由信息协议（RIP、RIP-2 和 RIPng）

The most popular of the TCP/IP interior routing protocols is the Routing Information Protocol (RIP). The simplicity of the name matches the simplicity of the protocol. Of all the routing protocols, RIP is one of the easiest to configure and least demanding of resources. Its popularity is due both to this simplicity and its long history. In fact, support for RIP has been built into operating systems for as long as TCP/IP itself has existed.

在 TCP/IP 内部路由协议中，最流行的是路由信息协议（Routing Information Protocol，RIP）。它简单的名称正与其简洁的协议设计相匹配。在所有路由协议中，RIP 是最易于配置、资源占用最少的协议之一。它的流行既归功于这种简洁性，也得益于其悠久的历史。事实上，自从 TCP/IP 本身诞生以来，操作系统就一直内置了对 RIP 的支持。

There are three versions of RIP: RIP versions 1 and 2 for IP version 4 (IPv4) and RIPng for IP version 6 (IPv6). The basic operation of the protocol is mostly the same for all three versions, but there are also some notable differences between them, especially in terms of the format of messages sent.

RIP 共有三个版本：用于 IP 第 4 版（IPv4）的 RIP 第 1 版和第 2 版，以及用于 IP 第 6 版（IPv6）的 RIPng。这三个版本的基本运行机制大体相同，但它们之间也存在一些显著差异，尤其是在所发送消息的格式方面。

RIP was one of the first interior routing protocols used in TCP/IP. More than 20 years later, it continues to be widely used. Even though RIP has important limitations, it continues to have an important place in TCP/IP routing to this day. Evidence that RIP has a future can be seen in the creation of an IPv6 version of the protocol: RIPng.

RIP 是最早用于 TCP/IP 的内部路由协议之一。20 多年过去了，它依然被广泛使用。尽管 RIP 存在一些重要局限性，但时至今日它在 TCP/IP 路由中仍占有重要地位。该协议 IPv6 版本——RIPng——的诞生，正是 RIP 仍具未来生命力的明证。

I will open the examination of RIP with an overall description of its characteristics and how it works in general terms. I start with an overview and history of the protocol, including a brief discussion of its different versions and the standards that define them. I describe the method that RIP uses to determine routes and the metric used to assess route cost. I describe the general operation of the protocol including message types and when they are sent. I then describe the most important limitations and issues with RIP, and the special features that have been added to the protocol to resolve several problems with the basic RIP algorithm. Finally, I take a closer look at each version, showing the message format used for each and discussing version-specific features as well.

我将从总体上介绍 RIP 的特性及其基本工作原理，以此开启对 RIP 的探讨。首先概述该协议及其历史，简要讨论它的不同版本及定义这些版本的标准。接着介绍 RIP 用于确定路由的方法，以及评估路由代价所用的度量标准。然后说明协议的总体运行机制，包括消息类型及其发送时机。随后阐述 RIP 最重要的局限性与问题，以及为解决基本 RIP 算法中的若干问题而添加到协议中的特殊特性。最后，我将深入剖析每一个版本，展示各自使用的消息格式，并讨论特定版本的功能特性。

## RIP Overview / RIP 概述

RIP has been the most popular interior routing protocol in the TCP/IP protocol suite for many years. The history of the protocol and how it came to achieve prominence is a rather interesting one. Unlike many of the other important protocols in the TCP/IP suite, RIP was not first developed formally using the RFC standardization process (see Chapter 3). Rather, it evolved as a de facto industry standard and became an Internet standard later.

多年来，RIP 一直是 TCP/IP 协议族中最受欢迎的内部路由协议。它的发展历史以及它如何脱颖而出相当有趣。与 TCP/IP 协议族中的许多其他重要协议不同，RIP 最初并不是通过 RFC 标准化流程（见第 3 章）正式开发出来的。相反，它是作为事实上的行业标准逐步演进，后来才成为互联网标准的。

The history of RIP has something in common with another networking heavyweight: Ethernet. Like that formidable local area network (LAN) technology, RIP’s roots go back to that computing pioneer, Xerox’s Palo Alto Research Center (PARC). At the same time that Ethernet was being developed for tying together LANs, PARC created a higher-layer protocol to run on Ethernet called the Xerox PARC Universal Protocol (PUP). PUP required a routing protocol, so Xerox created a protocol called the Gateway Information Protocol (GWINFO). This was later renamed the Routing Information Protocol and used as part of the Xerox Network System (XNS) protocol suite.

RIP 的历史与网络领域的另一位重量级选手——以太网（Ethernet）——有着相似之处。与这项强大的局域网（LAN）技术一样，RIP 的起源可以追溯到计算领域的先驱——施乐公司的帕洛阿尔托研究中心（PARC）。在开发用于连接局域网的以太网的同时，PARC 还创建了一种运行在以太网之上的高层协议，称为施乐 PARC 通用协议（PUP）。PUP 需要一个路由协议，因此施乐创建了名为网关信息协议（GWINFO）的协议。它后来被更名为路由信息协议，并作为施乐网络系统（XNS）协议族的一部分使用。

RIP entered the mainstream when developers at the University of California at Berkeley adapted it for use in the Berkeley Standard Distribution (BSD) of the UNIX operating system. RIP first appeared in BSD version 4.2 in 1982, where it was implemented as the UNIX program routed (pronounced “route-dee,” not “rout-ed”—the “d” stands for “daemon,” a common UNIX term for a server process).

当加州大学伯克利分校的开发人员对 RIP 进行改造，将其用于 UNIX 操作系统的伯克利标准发行版（BSD）时，RIP 开始进入主流。RIP 于 1982 年首次出现在 BSD 4.2 版本中，作为 UNIX 程序 routed 实现（读作“route-dee”，而不是“rout-ed”——其中的“d”代表“daemon”，即守护进程，这是 UNIX 中表示服务器进程的常用术语）。

BSD was (and still is) a very popular operating system, especially for machines connected to the early Internet. As a result, RIP was widely deployed and became the industry standard for internal routing protocols. It was used both for TCP/IP and other protocol suites. In fact, a number of other routing protocols, such as the RTP protocol in the AppleTalk suite, were based on this early version of RIP.

BSD 过去是（现在仍然是）一个非常流行的操作系统，尤其是对于连接到早期互联网的机器而言。因此，RIP 得到了广泛部署，并成为内部路由协议的行业标准。它既用于 TCP/IP，也用于其他协议族。事实上，许多其他路由协议，例如 AppleTalk 协议族中的 RTP 协议，都是基于这一早期版本的 RIP 开发的。

### RIP Standardization / RIP 标准化

For a while, the BSD implementation of routed was actually considered the standard for the protocol itself. However, this was not a formally defined standard, and this meant that there was no formal definition of exactly how it functioned. This led to slight differences in various implementations of the protocol over time.

有一段时间，BSD 对 routed 的实现实际上被视为该协议本身的标准。然而，这并不是一个正式定义的标准，这意味着关于它究竟如何运行并没有正式的规范。随着时间的推移，这导致该协议的各种实现之间出现了细微差异。

To resolve potential interoperability issues between implementations, the Internet Engineering Task Force (IETF) formally specified RIP in the Internet standard RFC 1058, “Routing Information Protocol,” which was published in June 1988. This RFC was based directly on the BSD routed program. This original version of RIP is now also sometimes called RIP version 1 or RIP-1 to differentiate it from later versions.

为了解决不同实现之间潜在的互操作性问题，互联网工程任务组（IETF）在 1988 年 6 月发布的互联网标准 RFC 1058《Routing Information Protocol》中正式规范了 RIP。该 RFC 直接基于 BSD 的 routed 程序。这个原始版本的 RIP 现在有时也被称为 RIP 第 1 版或 RIP-1，以区别于后来的版本。

RIP’s popularity was due in large part to its inclusion in BSD, and it was included in BSD because of the relative simplicity of the protocol.

RIP 的流行在很大程度上归因于它被纳入了 BSD，而它之所以被纳入 BSD，正是因为该协议相对简单。

### RIP Operational Overview, Advantages, and Limitations / RIP 运行概述、优势与局限性

RIP uses the distance-vector algorithm to determine routes, as described in Chapter 37. Each router maintains a routing table containing entries for various networks or hosts in the internetwork. Each entry contains two primary pieces of information: the address of the network or host and the distance to it, measured in hops, which is simply the number of routers that a datagram must pass through to get to its destination.

如第 37 章所述，RIP 使用距离矢量算法来确定路由。每个路由器都维护一张路由表，其中包含互联网络中各个网络或主机的条目。每个条目包含两项主要信息：网络或主机的地址，以及到达该目的地的距离；该距离以跳数（hops）衡量，跳数就是数据报到达目的地所必须经过的路由器数量。

On a regular basis, each router in the internetwork sends out its routing table in a special message on each of the networks to which it is connected, using the User Datagram Protocol (UDP). Other routers receive these tables and use them to update their own tables. This is done by taking each of the routes they receive and adding an extra hop. For example, if Router A receives an indication from Router B that Network N1 is four hops away, since Router A and Router B are adjacent, the distance from Router A to Network N1 is five. After a router updates its tables, it sends out this information to other routers on its local networks. Over time, routing distance information for all networks propagates over the entire internetwork.

互联网络中的每个路由器都会定期使用用户数据报协议（UDP），在它所连接的每个网络上通过一条特殊消息发送自己的路由表。其他路由器收到这些路由表后，会用它们来更新自己的路由表。具体做法是取出收到的每条路由，并将跳数加 1。例如，如果路由器 A 从路由器 B 收到指示称网络 N1 距离为 4 跳，由于路由器 A 和路由器 B 相邻，因此从路由器 A 到网络 N1 的距离就是 5 跳。路由器更新路由表后，会将这些信息发送给本地网络上的其他路由器。随着时间的推移，所有网络的路由距离信息就会传播到整个互联网络。

RIP is straightforward in operation, easy to implement, and undemanding of router processing power, which makes it especially attractive in smaller autonomous systems (ASes). There are, however, some important limitations that arise due to the simplicity of the protocol. For starters, hops are often not the best metric to use in selecting routes. There are also a number of problems that arise with the algorithm itself. These include slow convergence (delays in having all routers agree on the same routing information) and problems dealing with network link failures. RIP includes several special features to resolve some of these issues, but others are inherent limitations of the protocol. For example, RIP supports a maximum of only 15 hops between destinations, making it unsuitable for very large ASes, and this cannot be changed.

RIP 运行直观、易于实现，且对路由器处理能力要求不高，这使其在较小的自治系统（AS）中特别有吸引力。然而，协议的简洁性也带来了一些重要局限性。首先，跳数往往不是选择路由的最佳度量标准。算法本身也会引发一系列问题，包括收敛缓慢（所有路由器就相同的路由信息达成一致存在延迟）以及处理网络链路故障时的困难。RIP 包含若干特殊功能来解决其中的部分问题，但另一些则是协议固有的局限。例如，RIP 在目的地之间最多只支持 15 跳，这使其不适合超大型自治系统，而且这一点无法改变。

More than two decades after it was first created, RIP continues to be a popular interior routing protocol. Its limitations have led to many internetworking experts hoping that the protocol would eventually be replaced by newer protocols such as Open Shortest Path First (OSPF) that are superior on a strictly technical basis. Some have gone so far as to sarcastically suggest that maybe it would be best if RIP would R. I. P. Once a protocol becomes popular, however, it’s hard to resist momentum, and RIP is likely to continue to be used for many years to come.

在首次创建二十多年后，RIP 依然是一个流行的内部路由协议。它的局限性让许多互联网络专家希望它最终能被更新的协议（例如在纯技术上更为优越的开放最短路径优先协议 OSPF）所取代。有些人甚至讽刺地建议，也许让 RIP“安息”（R.I.P.）才是最好的选择。然而，一旦某个协议流行起来，惯性就很难被打破，RIP 很可能会在未来很多年里继续被使用。

> **KEY CONCEPT / 核心概念**
>
> The Routing Information Protocol (RIP) is one of the oldest and most popular interior routing protocols. With each router, it uses a distance-vector algorithm that maintains a table, which indicates how to reach various networks in the AS and the distance to it in hops. RIP is popular because it is well established and simple, but it has a number of important limitations.
>
> 路由信息协议（RIP）是最古老、最流行的内部路由协议之一。在每个路由器上，它都使用距离矢量算法来维护一张表，指明如何到达自治系统中的各个网络以及到达这些网络的跳数距离。RIP 之所以流行，是因为它历史悠久且简单易用，但它也存在若干重要局限性。

### Development of RIP Version 2 (RIP-2) and RIPng for IPv6 / RIP 第 2 版（RIP-2）与用于 IPv6 的 RIPng 的发展

Some other issues with RIP came about as a result of the protocol having been developed in the early 1980s, when TCP/IP was still in its infancy. Over time, as the use of TCP/IP protocols changed, RIP became outdated. In response, RIP version 2, or RIP-2 was created in the early 1990s.

RIP 的其他一些问题源于该协议是在 20 世纪 80 年代初开发的，当时 TCP/IP 仍处于起步阶段。随着时间的推移，TCP/IP 协议的使用方式发生了变化，RIP 逐渐显得过时。作为回应，RIP 第 2 版（RIP-2）在 20 世纪 90 年代初被创建出来。

RIP-2 defines a new message format for RIP and includes a number of new features, including support for classless addressing, authentication, and the use of multicasting instead of broadcasting, which improves network performance. It was first defined in RFC 1388, “RIP Version 2 Carrying Additional Information,” published in January 1993. This RFC was revised in RFC 1723 and finalized in RFC 2453, “RIP Version 2,” published in November 1998.

RIP-2 为 RIP 定义了一种新的消息格式，并引入了多项新功能，包括支持无类别编址、身份认证以及使用组播代替广播（从而提升网络性能）。它最初定义在 1993 年 1 月发布的 RFC 1388《RIP Version 2 Carrying Additional Information》中。该 RFC 随后在 RFC 1723 中进行了修订，并最终在 1998 年 11 月发布的 RFC 2453《RIP Version 2》中定稿。

In order to ensure that RIP can work with TCP/IP in the future, it was necessary to define a version that would work with the IPv6. In 1997, RFC 2080 was published, titled “RIPng for IPv6.” The ng stands for next generation; you’ll recall that IPv6 is also sometimes called IPng.

为了确保 RIP 未来能够继续与 TCP/IP 协同工作，有必要定义一个支持 IPv6 的版本。1997 年，标题为《RIPng for IPv6》的 RFC 2080 正式发布。其中的 ng 代表下一代（next generation）；你应该还记得，IPv6 有时也被称为 IPng。

RIPng is not just a new version of RIP, like RIP-2, but is defined as a new standalone protocol. It is, however, based closely on the original RIP and RIP-2 standards. A distinct protocol (as opposed to a revision of the original) was needed due to the changes made between IPv4 and IPv6, though RIP and RIPng work in the same basic way. RIPng is sometimes also called RIPv6.

RIPng 不像 RIP-2 那样仅仅是 RIP 的一个新版本，而是被定义为一个全新的独立协议。不过，它紧密基于原始 RIP 和 RIP-2 标准。由于 IPv4 与 IPv6 之间所做的改动，需要一个独立的协议（而非对原协议的修订），尽管 RIP 与 RIPng 的基本工作方式相同。RIPng 有时也被称为 RIPv6。

> **KEY CONCEPT / 核心概念**
>
> The original version of RIP has the fewest features and is now called RIP-1. RIP-2 was created to add support for classless addressing and other capabilities. RIPng is the version created for compatibility with IPv6.
>
> 原始版本的 RIP 功能最少，现在称为 RIP-1。创建 RIP-2 是为了增加对无类别编址及其他功能的支持。RIPng 则是为兼容 IPv6 而创建的版本。

## RIP Route Determination Algorithm and Metric / RIP 路由确定算法与度量标准

As I mentioned in the previous chapter, one of the defining characteristics of any routing protocol is the algorithm it uses for determining routes. RIP falls into the class of protocols that use a distance-vector, or Bellman-Ford, routing algorithm. To help you understand exactly how RIP determines routes, this section presents the specific implementation of the algorithm for RIP and provides an example.

正如我在上一章中提到的，任何路由协议的决定性特征之一就是它用来确定路由的算法。RIP 属于使用距离矢量（即 Bellman-Ford）路由算法的协议类别。为了帮助你确切理解 RIP 如何确定路由，本节将介绍该算法在 RIP 中的具体实现，并给出一个示例。

Note that the description presented here is the basic algorithm used by RIP. This is modified in certain ways to address some of the problems that can occur in special circumstances due to how the algorithm works. Later in this chapter, we will explore these problems and the special features RIP includes to address them.

请注意，此处描述的是 RIP 使用的基本算法。该算法会在某些方面进行修改，以解决因算法本身的工作方式而在特殊情况下可能出现的一些问题。在本章后面，我们将探讨这些问题以及 RIP 为解决它们而包含的特殊特性。

### RIP Routing Information and Route Distance Metric / RIP 路由信息与路由距离度量

The job of RIP, like any routing protocol, is to provide a mechanism for exchanging information about routes so routers can keep their routing tables up-to-date. Each router in an RIP internetwork keeps track in its routing table of all networks (and possibly individual hosts) in the internetwork. For each network or host, the device includes a variety of information, of which the following is the most important:

与任何路由协议一样，RIP 的任务是提供一种交换路由信息的机制，使路由器能够保持其路由表处于最新状态。RIP 互联网络中的每个路由器都会在路由表中跟踪互联网络中的所有网络（以及可能包括的单个主机）。对于每个网络或主机，设备都会包含各种信息，其中最重要的是以下几项：

- The address of the network or host
- 网络或主机的地址

- The distance from that router to the network or host
- 从该路由器到该网络或主机的距离

- The first hop for the route: the device to which datagrams must first be sent to eventually get to the network or host
- 该路由的第一跳：为了最终到达该网络或主机，数据报必须首先发送到的设备

In theory, the distance metric can be any assessment of cost, but in RIP, distance is measured in hops. As you probably already know, in TCP/IP vernacular, a datagram makes a hop when it passes through a router. Thus, the RIP distance between a router and a network measures the number of routers that the datagram must pass through to get to the network. If a router connects to a network directly, then the distance is 1 hop. If it goes through a single router, the distance is 2 hops, and so on. In RIP, a maximum of 15 hops are allowed for any network or host. The value 16 is defined as infinity, so an entry with 16 in it means “this network or host is not reachable.”

理论上，距离度量可以是任何形式的代价评估，但在 RIP 中，距离是以跳数（hops）来衡量的。正如你可能已经知道的，在 TCP/IP 术语中，数据报每经过一个路由器就完成一跳。因此，路由器与网络之间的 RIP 距离衡量的是数据报到达该网络必须经过的路由器数量。如果路由器直接连接到某个网络，则距离为 1 跳。如果经过一个路由器，距离为 2 跳，依此类推。在 RIP 中，到达任何网络或主机最多允许 15 跳。数值 16 被定义为无穷大，因此值为 16 的条目意味着“该网络或主机不可达”。

### RIP Route Determination Algorithm / RIP 路由确定算法

On a regular basis, each router running RIP will send out its routing table entries to provide information to other routers about the networks and hosts it knows how to reach. Any routers on the same network as the one sending out this information will be able to update their own tables based on the information they receive. Any router that receives a message from another router on the same network saying it can reach Network X at a cost of N knows it can reach Network X at a cost of N+1 by sending to the router it received the message from.

运行 RIP 的每个路由器都会定期发送其路由表条目，向其他路由器提供有关它知道如何到达的网络和主机的信息。与发送方处于同一网络上的任何路由器都能够根据收到的信息更新自己的路由表。如果一个路由器从同一网络上的另一台路由器收到消息，称其可以以 N 的代价到达网络 X，那么它就知道只要将数据发送给该消息的发送方路由器，自己就可以以 N+1 的代价到达网络 X。

### RIP Route Determination and Information Propagation / RIP 路由确定与信息传播

Let’s take a specific example to help you understand how routes are determined and how route information is propagated using RIP. Consider a relatively simple internetwork with four individual networks, connected as follows:

让我们通过一个具体的例子来帮助你理解 RIP 是如何确定路由并传播路由信息的。考虑一个相对简单的互联网络，包含四个独立的网络，连接方式如下：

- Router RA connects Network N1 to Network N2.
- 路由器 RA 连接网络 N1 和网络 N2。

- Router RB and Router RC connect Network N2 to Network N3.
- 路由器 RB 和路由器 RC 连接网络 N2 和网络 N3。

- Router RD connects Network N3 to Network N4.
- 路由器 RD 连接网络 N3 和网络 N4。

This sample AS is illustrated in Figure 38-1.

图 38-1 展示了这个示例自治系统。

![Figure 38-1: Sample RIP AS — This is an example of a simple AS that contains four physical networks and four routers. / 图 38-1：RIP 示例自治系统——这是一个包含四个物理网络和四个路由器的简单自治系统示例。](images/fig_38_1.png)

Now let’s suppose that we just turned on Router RA. It sees that it is directly connected to Network N1 and Network N2, so it will have an entry in its routing table indicating that it can reach Network N1 at a cost of 1, which we can represent as {N1,1}. Information about Network N1 will propagate from Router RA across the internetwork in the following sequence of steps (which are illustrated in Figure 38-2):

现在假设我们刚刚打开路由器 RA。它发现自己直接连接到网络 N1 和网络 N2，因此其路由表中会有一条记录，表明它能以 1 的代价到达网络 N1，我们可以将其表示为 {N1,1}。关于网络 N1 的信息将按照以下步骤序列从路由器 RA 传播到整个互联网络（如图 38-2 所示）：

1. Router RA sends out an RIP message containing the entry {N1,1} on each of the networks to which it is connected. There are no other routers on Network N1, so nothing happens there. But Routers RB and RC are on Network N2, so they receive the information.
1. 路由器 RA 在它所连接的每个网络上发送一条包含条目 {N1,1} 的 RIP 消息。网络 N1 上没有其他路由器，因此那里什么也不会发生。但路由器 RB 和 RC 位于网络 N2 上，因此它们会收到该信息。

2. Routers RB and RC will look in their routing tables to see if they already have entries for Network N1. Assuming neither does, they will each create a routing table entry {N1,2} for Router RA. This means, “I can reach Network N1 at a cost of 2 hops by sending to Router RA.”
2. 路由器 RB 和 RC 会检查各自的路由表，看是否已有关于网络 N1 的条目。假设两者都没有，它们将各自创建一条指向路由器 RA 的路由表条目 {N1,2}。这表示：“通过发送给路由器 RA，我可以以 2 跳的代价到达网络 N1。”

3. Routers RB and RC will each send their own routing tables out over the networks to which they are connected: Networks N2 and N3. This will contain the entry {N1,2}. Router RA will receive that message on Network N2 but will ignore it, since it knows it can reach Network N1 directly (cost of 1, which is less than 2). But Router RD will receive the message on Network N3.
3. 路由器 RB 和 RC 会各自通过它们所连接的网络（网络 N2 和 N3）发送自己的路由表。其中将包含条目 {N1,2}。路由器 RA 会在网络 N2 上收到该消息，但会忽略它，因为它知道自己可以直接到达网络 N1（代价为 1，小于 2）。而路由器 RD 会在网络 N3 上收到该消息。

4. Router RD will examine its routing table, and seeing no entry for Network N1, it will add the entry {N1,3} for Routers RB or RC. Either one will work, so whichever is chosen depends entirely on whether Router RD received information about Network N1 first from Router RB or Router RC.
4. 路由器 RD 会检查自己的路由表，发现没有关于网络 N1 的条目，于是添加一条指向路由器 RB 或 RC 的条目 {N1,3}。两者都可以工作，因此具体选择哪一个完全取决于路由器 RD 是先从路由器 RB 还是先从路由器 RC 收到关于网络 N1 的信息。

5. Router RD will send the entry {N1,3} on Network N4, but there are no other routers there to hear it.
5. 路由器 RD 会在网络 N4 上发送条目 {N1,3}，但那里没有其他路由器可以接收。

Note that RIP is designed so that a routing entry is replaced only if information is received about a shorter route; ties go to the incumbent, if you will. This means that once Router RD creates an entry for Network N1 with a cost of 3 going through Router RB, if it receives information that it can reach Network N1 at the same cost of 3 through Router RC, it will ignore it. Similarly, if it gets Router RC’s information first, it will ignore the information from Router RB.

请注意，RIP 的设计规定：只有当收到更短路由的信息时，才会替换现有路由条目；换句话说，平局时维持现状（先到者优先）。这意味着一旦路由器 RD 创建了一项经由路由器 RB、代价为 3 到达网络 N1 的条目，如果它随后又收到经由路由器 RC、以同样代价 3 到达网络 N1 的信息，它会将其忽略。同样地，如果它先收到来自路由器 RC 的信息，它就会忽略来自路由器 RB 的信息。

Naturally, this same propagation scheme will occur for all the other networks as well. I have shown only how information about Network N1 moves from router to router. For example, Router RA will eventually install an entry for Network N4 saying that it is reachable at a cost of 3 going through either Router RB or RC; this will be either {N4,RB,3} or {N4,RC,3}.

自然地，所有其他网络也会发生完全相同的传播过程。我这里只展示了关于网络 N1 的信息如何在路由器之间传递。例如，路由器 RA 最终会安装一条关于网络 N4 的条目，表示经由路由器 RB 或 RC 以代价 3 可达；该条目将是 {N4,RB,3} 或 {N4,RC,3}。

> **KEY CONCEPT / 核心概念**
>
> Routing information is propagated between routers in RIP using a simple algorithm. On a regular basis, each router sends out RIP messages that specify which networks it can reach and how many hops it takes to reach them. Other routers directly connected to that one know that they can then reach those networks through that router at a cost of one additional hop. So if Router A sends a message saying it can reach Network X for a cost of N hops, every other router that connects directly to Router A can reach Network X for a cost of N+1 hops. It will put that information into its routing table, unless it knows of an alternate route through another router that has a lower cost.
>
> 在 RIP 中，路由信息通过一个简单的算法在路由器之间传播。每个路由器都会定期发送 RIP 消息，指明它能够到达哪些网络以及到达这些网络需要多少跳。与该路由器直接相连的其他路由器就会知道，它们可以经由该路由器以增加 1 跳的代价到达那些网络。因此，如果路由器 A 发送消息称它能以 N 跳的代价到达网络 X，那么与路由器 A 直接相连的所有其他路由器都能以 N+1 跳的代价到达网络 X。除非它已知存在另一条经由其他路由器、代价更低的备用路由，否则它会将该信息存入自己的路由表。

![Figure 38-2: Propagation of network routing information using RIP — This composite diagram illustrates the five steps in propagating route information about Network N1 from Router RA to the rest of the AS. In step 1, the information is sent from Router RA to both of its connected networks. In step 2, it reaches Routers RB and RC, which then know they can reach Network N1 through Router RA at a cost of one additional hop. In step 3, these two routers send this information on their networks, and in step 4, it reaches Router RD. In step 5, Router RD sends out the information, but no other routers are around to receive it. / 图 38-2：使用 RIP 传播网络路由信息——这幅组合图展示了关于网络 N1 的路由信息从路由器 RA 传播到自治系统其余部分的五个步骤。在第 1 步中，信息从路由器 RA 发送到它所连接的两个网络。在第 2 步中，信息到达路由器 RB 和 RC，它们于是知道可以经由路由器 RA 以增加 1 跳的代价到达网络 N1。在第 3 步中，这两个路由器在各自的网络上发送该信息；在第 4 步中，信息到达路由器 RD。在第 5 步中，路由器 RD 发送出该信息，但周围没有其他路由器可以接收。](images/fig_38_2.png)

This propagation of network routing information occurs on a regular basis, and also when the structure of the network changes (due to intentional changes in topography or failure of links or routers). When this happens, the change information will move through the internetwork so that all routers are eventually updated. For example, suppose a connection were added from Router RC to Network N1. If Router RD previously had the entry {N1,RB,3}, it would eventually change this to {N1,RC,2}, since it could now reach Network N1 more quickly by going through Router RC.

网络路由信息的这种传播不仅会定期发生，也会在网络结构发生变化时（由于有意更改拓扑结构，或由于链路、路由器发生故障）发生。当这种情况发生时，变化信息会传遍整个互联网络，使所有路由器最终得到更新。例如，假设从路由器 RC 添加了一条到网络 N1 的连接。如果路由器 RD 之前拥有条目 {N1,RB,3}，它最终会将其更改为 {N1,RC,2}，因为现在通过路由器 RC 可以更快地到达网络 N1。

### Default Routes / 默认路由

In some cases, it is not convenient for every network or host in a large internetwork to be fully specified with its own routing entry. Then it may be advantageous to specify a default route for the network to use in reaching hosts or networks for which they have no information. The most common example of this is when an AS connects to the public Internet through a single router. Except for that router, the rest of the local network doesn’t need to know how to access the Internet.

在某些情况下，在大型互联网络中为每个网络或主机都完整指定独立的路由条目并不方便。此时，指定一条默认路由（default route）供网络在访问那些没有具体路由信息的主机或网络时使用，可能是有利的。最常见的例子是一个自治系统通过单一路由器连接到公共互联网。除了那台路由器之外，本地网络的其余部分不需要知道如何访问互联网。

In RIP, information about a default route is communicated by having routers that are intended to handle such traffic send information about a “dummy” network with the address 0.0.0.0. This is treated as if it were a regular network when information about routes is propagated on the internetwork using RIP messages, but other devices recognize this special address and understand that it means a default route.

在 RIP 中，默认路由的信息是通过让负责处理此类流量的路由器发送一个地址为 0.0.0.0 的“虚拟”网络信息来传达的。在通过 RIP 消息在互联网络上传播路由信息时，它被当作普通网络一样对待，但其他设备能够识别这个特殊地址，并理解它代表默认路由。

## RIP General Operation, Messaging, and Timers / RIP 总体运行机制、消息传递与定时器

RIP is a protocol for exchanging routing information, so its operation can best be described in terms of the messages used to exchange this information and the rules for when messages are sent. The RIP software in each router sends messages and takes other actions both in reaction to certain events and in response to triggers set off by timers. Timers are also used to determine when routing information should be discarded if it is not updated.

RIP 是一个用于交换路由信息的协议，因此它的运行机制最适合从用于交换这些信息的消息以及发送消息的规则两个方面来描述。每个路由器中的 RIP 软件既会针对某些事件发送消息并采取其他操作，也会响应定时器触发的动作。如果路由信息没有得到更新，定时器还用于确定何时应将其丢弃。

### RIP Messages and Basic Message Types / RIP 消息与基本消息类型

Communication between RIP software elements in routers on an internetwork is accomplished through the use of RIP messages. These messages are sent using the UDP, with the UDP port number 520 reserved for RIP-1 and RIP-2, and 521 for RIPng. Thus, even though RIP is considered part of layer 3 like other routing protocols, it behaves more like an application in terms of how it sends messages.

互联网络中各路由器上的 RIP 软件元素之间通过 RIP 消息进行通信。这些消息使用 UDP 发送，其中 UDP 端口号 520 保留给 RIP-1 和 RIP-2，端口号 521 保留给 RIPng。因此，尽管 RIP 与其他路由协议一样被视为第 3 层的一部分，但就发送消息的方式而言，它的行为更像是一个应用程序。

The exact format of the message is version-dependent, and all three formats (RIP, RIP-2, and RIPng) are described in detail later in this chapter. RIP messages can be either sent to a specific device or sent out for multiple devices to receive. If directed to one device, they are sent unicast; otherwise, they are either broadcast (in RIP) or multicast (RIP-2 and RIPng).

消息的确切格式取决于版本，本章后面将详细介绍所有三种格式（RIP、RIP-2 和 RIPng）。RIP 消息既可以发送给特定设备，也可以发给多个设备接收。如果定向发送给单个设备，则使用单播；否则，使用广播（在 RIP 中）或组播（在 RIP-2 和 RIPng 中）。

There are only two basic message types for all three versions of RIP:

所有三个版本的 RIP 都只有两种基本消息类型：

- **RIP Request** A message sent by a router to another router asking it to send back all or part of its routing table.
- **RIP 请求（RIP Request）**：由路由器发送给另一台路由器的消息，请求对方发回其全部或部分路由表。

- **RIP Response** A message sent by a router containing all or part of its routing table. Note that despite the name, this message is not sent just in response to an RIP Request message, as you will see.
- **RIP 响应（RIP Response）**：由路由器发送的消息，包含其全部或部分路由表。请注意，正如你即将看到的，尽管名称叫“响应”，但该消息并不仅仅是为了响应 RIP 请求消息才发送的。

> **NOTE / 注意**
>
> The original RIP also defined a few other message types: Traceon, Traceoff, and a special message type reserved for use by Sun Microsystems. These are obsolete and no longer used. They were removed from the RIP-2 and RIPng standards.
>
> 原始 RIP 还定义了其他几种消息类型：Traceon、Traceoff，以及一种保留给 Sun Microsystems 使用的特殊消息类型。这些消息类型现已过时，不再使用，并已从 RIP-2 和 RIPng 标准中移除。

### RIP Update Messaging and the 30-Second Timer / RIP 更新消息与 30 秒定时器

RIP Request messages are sent under special circumstances when a router requires that it be provided with immediate routing information. The most common example of this is when a router is first powered on. After initializing, the router will typically send an RIP Request message on its attached networks to ask for the latest information about routes from any neighboring routers. It is also possible for RIP Request messages to be used for diagnostic purposes.

RIP 请求消息在路由器需要立即获取路由信息的特殊情况下发送。最常见的例子是路由器刚开机时。完成初始化后，路由器通常会在其连接的网络上发送一条 RIP 请求消息，向所有相邻路由器询问最新的路由信息。RIP 请求消息也可用于诊断目的。

A router receiving an RIP Request message will process it and send an RIP Response message containing either all of its routing table or just the entries the Request message asked for, as appropriate. Under normal circumstances, however, routers do not usually send RIP Request messages asking specifically for routing information. Instead, each RIP router has a special timer that goes off every 30 seconds. (This timer is not given a specific name in the RIP standards; it is just the 30-second timer.)

收到 RIP 请求消息的路由器会对其进行处理，并视情况发送一条包含其全部路由表或仅包含请求消息所询问条目的 RIP 响应消息。然而，在正常情况下，路由器通常不会专门发送 RIP 请求消息来索取路由信息。相反，每个 RIP 路由器都有一个特殊的定时器，每 30 秒触发一次。（在 RIP 标准中，这个定时器没有赋予专门的名称，就称为 30 秒定时器。）

Each time the timer expires, an unsolicited (unrequested) broadcast or multicast is made of an RIP Response message containing the router’s entire routing table. The timer is then reset, and 30 seconds later, it goes off again, causing another routine RIP Response message to be sent. This process ensures that route information is regularly sent around the Internet, so routers are always kept up-to-date about routes.

每当该定时器到期时，路由器就会主动（未经请求地）广播或组播一条包含其整个路由表的 RIP 响应消息。随后定时器重置，30 秒后再次触发，发送另一条常规 RIP 响应消息。这一过程确保了路由信息在互联网中定期传递，使路由器始终掌握最新的路由信息。

> **KEY CONCEPT / 核心概念**
>
> RIP uses two basic message types: the RIP Request and RIP Response. Both are sent using the User Datagram Protocol (UDP). RIP Response messages, despite their name, are used both for routine periodic routing table updates as well as to reply to RIP Request messages. Requests are sent only in special circumstances, such as when a router first joins a network.
>
> RIP 使用两种基本消息类型：RIP 请求和 RIP 响应。两者都使用用户数据报协议（UDP）发送。尽管名为“响应”，RIP 响应消息既用于常规的周期性路由表更新，也用于回复 RIP 请求消息。请求消息仅在特殊情况下发送，例如路由器刚加入网络时。

### Preventing Stale Information: The Timeout Timer / 防止信息过时：超时定时器

When a router receives routing information and enters it into its routing table, that information cannot be considered valid indefinitely. In the example presented earlier in the “RIP Route Determination and Information Propagation” section, suppose that after Router RB installs a route to Network N1 through Router RA, the link between Router RA and Network N2 fails. Once this happens, Network N1 is no longer reachable from Router RB, but Router RB has a route indicating that it can reach Network N1.

当路由器收到路由信息并将其录入路由表后，这些信息不能被无限期地视为有效。在前面“RIP 路由确定与信息传播”一节的示例中，假设路由器 RB 安装了经由路由器 RA 到达网络 N1 的路由后，路由器 RA 与网络 N2 之间的链路发生故障。一旦出现这种情况，从路由器 RB 就再也无法到达网络 N1，但路由器 RB 的路由表中仍然保留着可以到达网络 N1 的条目。

To prevent this problem, routes are kept in the routing table for only a limited amount of time. A special Timeout timer is started whenever a route is installed in the routing table. Whenever the router receives another RIP Response message with information about that route, the route is considered refreshed, and its Timeout timer is reset. As long as the route continues to be refreshed, the timer will never expire.

为防止这一问题，路由在路由表中只会保留有限的时间。每当路由被安装到路由表中时，就会启动一个专门的超时定时器（Timeout timer）。每当路由器再次收到包含该路由信息的 RIP 响应消息时，该路由就被视为已刷新，其超时定时器也会重置。只要该路由持续得到刷新，定时器就永远不会到期。

If, however, RIP Response messages containing that route stop arriving, the timer will eventually expire. When this happens, the route is marked for deletion by setting the distance for the route to 16 (which you may recall is RIP infinity and indicates an unreachable network). The default value for the Timeout timer is usually 180 seconds. This allows several periodic updates of a route to be missed before a router will conclude that the route is no longer reachable.

然而，如果包含该路由的 RIP 响应消息停止到达，定时器最终会到期。此时，系统会通过将该路由的距离设置为 16（你可能记得这是 RIP 中的无穷大，表示网络不可达）来将其标记为待删除。超时定时器的默认值通常为 180 秒。这使得路由器在认定某条路由不再可达之前，允许错过该路由的多次周期性更新。

### Removing Stale Information: The Garbage-Collection Timer / 清除过时信息：垃圾回收定时器

When a route is marked for deletion, a new Garbage-Collection timer is also started. Garbage collection is a computer-industry phrase for a task that looks for deleted or invalid information and cleans it up. Thus, this is a timer that counts a number of seconds before the newly invalid route will be actually removed from the table. The default value for this timer is 120 seconds.

当某条路由被标记为待删除时，还会同时启动一个新的垃圾回收定时器（Garbage-Collection timer）。垃圾回收是计算机行业中的常用术语，指的是查找已删除或无效信息并将其清理的任务。因此，这是一个在将刚失效的路由真正从路由表中移除之前进行倒计时的定时器。该定时器的默认值通常为 120 秒。

The reason for using this two-stage removal method is to give the router that declared the route that’s no longer reachable a chance to propagate this information to other routers. Until the Garbage-Collection timer expires, the router will include that route, with the unreachable metric of 16 hops, in its own RIP Response messages, so that the problem with that route is conveyed to the other routers. When the timer expires, the route is deleted. If during the garbage collection period a new RIP Response message for the route is received, then the deletion process is aborted. In this case, the Garbage-Collection timer is cleared, the route is marked as valid again, and a new Timeout timer starts.

采用这种两阶段删除方法的原因，是为了让宣布某条路由不再可达的路由器有机会将这一信息传播给其他路由器。在垃圾回收定时器到期之前，路由器会在自己的 RIP 响应消息中包含该路由，并将其度量值设为表示不可达的 16 跳，从而把该路由出现问题的情况传达给其他路由器。定时器到期后，该路由会被删除。如果在垃圾回收期间收到了关于该路由的新 RIP 响应消息，则会中止删除过程。在这种情况下，垃圾回收定时器被清除，该路由重新标记为有效，并启动一个新的超时定时器。

### Triggered Updates / 触发更新

In addition to the two situations already described where an RIP Response is sent—in reply to an RIP Request message and on expiration of the 30-second timer—an RIP Response message is also sent out when a route changes.

除了前面已经介绍的发送 RIP 响应消息的两种情况——回复 RIP 请求消息以及 30 秒定时器到期——之外，当路由发生变化时，也会发送 RIP 响应消息。

This action, an enhancement to a basic RIP operation, called a triggered update, is intended to ensure that information about route changes is propagated as fast as possible across the internetwork. This will help reduce the slow convergence problem in RIP. For example, in the case of a route timing out and the Garbage-Collection timer starting, a triggered update would be sent out about the now-invalid route immediately. This is described in more detail later in the chapter, in the “RIP Special Features for Resolving RIP Algorithm Problems” section.

这种对基本 RIP 运行机制的增强措施被称为触发更新（triggered update），旨在确保有关路由变化的信息能够尽可能快地传遍整个互联网络，这有助于缓解 RIP 的收敛缓慢问题。例如，在某条路由超时并启动垃圾回收定时器时，路由器会立即针对这条现已失效的路由发送一条触发更新。这一点将在本章后面的“用于解决 RIP 算法问题的特殊特性”一节中作更详细的说明。

## RIP Problems and Some Resolutions / RIP 的问题与部分解决方案

The simplicity of RIP is often given as the main reason for its popularity. Simplicity is great most of the time, but an unfortunate price of simplicity in too many cases is that problems crop up, usually in unusual cases or special situations, and so it is with RIP. The straightforward distance-vector algorithm and operation mechanism work well most of the time, but they have some important weaknesses. We need to examine these problems to understand both the limitations of RIP and some of the complexities that have been added to the protocol to resolve them.

简洁性常被视为 RIP 受欢迎的主要原因。大多数时候简洁当然很好，但在太多情况下，简洁的不幸代价就是会出现问题——通常是在不常见或特殊的情形下，RIP 也不例外。直接的距离矢量算法和运行机制在大多数时间里都能很好地工作，但它们存在一些重要的弱点。我们需要审视这些问题，以便既理解 RIP 的局限性，也理解为了解决这些问题而添加到协议中的一些复杂机制。

### Issues with RIP’s Algorithm / RIP 算法的问题

The most important area where we find serious issues with RIP is with the basic function of the distance-vector algorithm described earlier in this section and the way that messages are used to implement it, as described in the following sections.

在 RIP 中，最容易发现严重问题的领域在于本节前面所述的距离矢量算法的基本功能，以及用于实现该算法的消息传递方式，下面各节将具体介绍。

### Slow Convergence / 收敛缓慢

The distance-vector algorithm is designed so that all routers share all their routing information regularly. Over time, all routers eventually end up with the same information about the location of networks and which are the best routes to use to reach them. This is called convergence. Unfortunately, the basic RIP algorithm is rather slow to achieve convergence. It takes a long time for all routers to get the same information, and in particular, it takes a long time for information about topology changes to propagate.

距离矢量算法的设计使所有路由器能够定期共享它们的全部路由信息。随着时间的推移，所有路由器最终都会就网络的位置以及到达它们的最佳路由达成一致。这被称为收敛（convergence）。遗憾的是，基本的 RIP 算法实现收敛相当缓慢。所有路由器花费很长时间才能获得相同的信息，尤其是关于拓扑变化的信息需要很久才能传播开来。

Consider the worst-case situation of two networks separated by 15 routers. Since routers normally send RIP Response messages only every 30 seconds, a change to one of this pair of networks might not be seen by the router nearest to the other one until many minutes have elapsed—an eternity in networking terms. The slow convergence problem is even more pronounced when it comes to the propagation of route failures. Failure of a route is detected only through the expiration of the 180-second Timeout timer, so that adds up to three minutes more delay before convergence can even begin.

考虑最坏的情况：两个网络之间相隔 15 台路由器。由于路由器通常每 30 秒才发送一次 RIP 响应消息，其中一个网络发生的变化，可能要经过很多分钟才会被距离另一个网络最近的路由器看到——在网络世界里，这简直像永恒一样漫长。在传播路由故障信息时，收敛缓慢的问题更加突出。路由故障只能通过 180 秒的超时定时器到期来检测，因此在收敛过程甚至还没开始之前，就已经又增加了最多三分钟的延迟。

### Routing Loops / 路由环路

A routing loop occurs when Router A has an entry telling it to send datagrams for Network 1 to Router B, and Router B has an entry saying that datagrams for Network 1 should be sent to Router A. Larger loops can also exist: Router A says to send to B, which says to send to Router C, which says to send to Router A. Under normal circumstances, these loops should not occur, but they can happen in special situations.

当路由器 A 的路由表条目指示将发往网络 1 的数据报发送给路由器 B，而路由器 B 的路由表条目又指示将发往网络 1 的数据报发送给路由器 A 时，就会发生路由环路（routing loop）。也可能出现更大的环路：路由器 A 指示发送给 B，B 指示发送给 C，C 又指示发送给 A。在正常情况下，这些环路不应发生，但在特殊情况下它们确实可能出现。

RIP does not include any specific mechanism to detect or prevent routing loops. The best it can do is try to avoid them.

RIP 不包含任何用于检测或防止路由环路的专门机制。它最多只能尽力避免它们。

### Counting to Infinity / 无穷计数

A special case of slow convergence can lead to a routing loop situation where one router passes bad information to another router, which sends more bad information to another router, and so on. This causes a situation where the protocol is sometimes described as unstable. The problem is called counting to infinity, for reasons you will soon see.

收敛缓慢的一个特例可能导致这样一种路由环路情况：一台路由器将错误信息传递给另一台路由器，后者又将更错误的信息发送给另一台路由器，如此循环往复。这会导致一种有时被称为协议“不稳定”的状态。这个问题称为无穷计数（counting to infinity），你很快就会明白原因。

To understand how this happens, let’s modify the example presented earlier in the “RIP Route Determination and Information Propagation” section, as shown in Figure 38-3. Suppose that the internetwork is operating properly for a while. Router RB has an entry indicating it can reach Network N1 through Router RA at a cost of 2. But let’s say the link from Network N1 to Router RA fails. After the Timeout timer for Network N1 expires on Router RA, that router will change the metric for Network N1 to 16 to indicate that it is unreachable. In the absence of any mechanism to force Router RA to immediately inform other routers of this failure, those routers will not know about the change. Router RB will continue to think it can reach Network N1 through Router RA.

为了理解这一现象是如何发生的，让我们对前面“RIP 路由确定与信息传播”一节中的示例稍作修改，如图 38-3 所示。假设该互联网络正常运行了一段时间。路由器 RB 有一条条目，表示它可以经由路由器 RA 以代价 2 到达网络 N1。现在假设从网络 N1 到路由器 RA 的链路发生了故障。当路由器 RA 上关于网络 N1 的超时定时器到期后，该路由器会将网络 N1 的度量值改为 16 以表示其不可达。在没有任何机制强制路由器 RA 立即向其他路由器通报这一故障的情况下，那些路由器并不知道发生了变化。路由器 RB 会继续认为它可以经由路由器 RA 到达网络 N1。

![Figure 38-3: The RIP counting to infinity problem — This composite diagram shows part of the AS illustrated previously in Figure 38-1. The top panel (1) shows the normal state of the network, with Router RB able to reach Network N1 through Router RA at a cost of 2. In panel 2, the link between Router RA and Network N1 is broken. Router RA changes its cost to reach Network N1 to 16 (RIP infinity). In panel 3, before Router RA can send out this update to Router RB, it receives a routine RIP message from Router RB indicating that Network N1 can be reached for a cost of 2. Router RA is then fooled into thinking that it can use Router RB as an alternate route to Network N1, even though Router RB’s information originally came from Router RA in the first place. In panel 4, Router RA then sends this bogus information out, which is received by Router RB in panel 5. Router RB then increases its cost to 4, and on its next cycle will send this to Router RA, which will increase its cost to 5, and so on. This cycle will continue, with both routers “counting to infinity” (cost of 16). / 图 38-3：RIP 的无穷计数问题——这幅组合图展示了先前图 38-1 所示自治系统的一部分。顶部的图（1）显示了网络的正常状态，路由器 RB 能够经由路由器 RA 以代价 2 到达网络 N1。在图（2）中，路由器 RA 与网络 N1 之间的链路断开。路由器 RA 将其到达网络 N1 的代价改为 16（RIP 无穷大）。在图（3）中，路由器 RA 尚未将该更新发送给路由器 RB，就先收到了路由器 RB 发来的一条常规 RIP 消息，表明可以以代价 2 到达网络 N1。路由器 RA 因此被误导，以为可以使用路由器 RB 作为到达网络 N1 的备用路由，尽管路由器 RB 的这条信息原本就是从路由器 RA 那里得来的。在图（4）中，路由器 RA 将这条虚假信息发送出去，并在图（5）中被路由器 RB 收到。路由器 RB 随后将其代价增加到 4，并在下一个周期将其发送给路由器 RA，后者又会将其代价增加到 5，依此类推。这个循环会一直持续下去，两台路由器不断“计数到无穷大”（代价 16）。](images/fig_38_3.png)

Now suppose Router RB’s regular 30-second timer goes off before Router RA’s next broadcast. Router RB will send its normal routing table, which contains a route to Network N1 at a cost of 2. Router RA will see this and say, “Hey look, Router RB has a route to Network N1 with a cost of 2! That means I can get there with a cost of 3, which sure beats my current cost of 16. Let’s use that!” So Router RA installs this route and cancels its Timeout timer. Of course, this is bogus information—Router RA doesn’t realize that Router RB’s claim of being able to reach Network N1 was based on old information from Router RA itself!

现在假设路由器 RB 的常规 30 秒定时器在路由器 RA 的下一次广播之前触发。路由器 RB 会发送它正常的路由表，其中包含一条代价为 2 的到网络 N1 的路由。路由器 RA 看到后会说：“嘿，看！路由器 RB 有一条代价为 2 到网络 N1 的路由！这意味着我可以以代价 3 到达那里，这可比我现在的代价 16 强多了。就用这条吧！”于是路由器 RA 安装了这条路由，并取消了它的超时定时器。当然，这是一条虚假信息——路由器 RA 没有意识到，路由器 RB 声称能够到达网络 N1 的依据，正是来自路由器 RA 自己之前的旧信息！

It only gets worse from there. When it is time for Router RA’s regular routing table update, it will broadcast a route to Network N1 with a cost of 3. Now Router RB will see this and say, “Well, my route to Network N1 is through Router RA. Router RA was saying before that its cost was 1; but now it says the cost is 3. That means I have to change my cost to 4.”

从那以后情况只会变得更糟。到了路由器 RA 进行常规路由表更新的时候，它会广播一条代价为 3 的到网络 N1 的路由。此时路由器 RB 看到后会说：“嗯，我到网络 N1 的路由是经过路由器 RA 的。路由器 RA 之前说它的代价是 1，但现在它说代价是 3。这意味着我得把我的代价改成 4。”

Router RB will later send back to Router RA, and back and forth they will go, each incrementing the cost two at a time. This won’t stop until the value of infinity cost of 16 is hit—thus the name counting to infinity. At this point, both routers will finally agree that Network N1 is unreachable, but as you can see, it takes a long time for it to happen.

随后路由器 RB 又会把这一消息发回给路由器 RA，它们就这样来来回回，每次各自把代价增加 2。直到触及无穷大代价值 16 之前，这个过程都不会停止——“无穷计数”由此得名。到那时，两台路由器才会最终达成一致，认为网络 N1 不可达，但正如你所看到的，这一过程需要耗费很长的时间。

### Small Infinity / 无穷大取值较小

The use of a relatively small value for the infinity cost limits the slow convergence problem. Even in a situation where we count to infinity, the total amount of time elapsed is at least manageable. (Imagine if infinity were defined as say, 1,000!) Unfortunately, the drawback of this is that it limits the size of the internetwork that can be used for RIP.

为无穷大代价使用相对较小的值，限制了收敛缓慢问题的影响。即使在发生无穷计数的情况下，总耗时至少还是可控的。（想象一下，如果无穷大被定义为比如 1,000 会怎样！）遗憾的是，这样做的缺点是限制了能够使用 RIP 的互联网络规模。

Many people balk at the limit of a span of 15 routers in RIP, but to be honest I think it is much ado about, well, if not nothing, then nothing much. The 15 value is not a limit on the total number of routers you can use, but rather a limit on the number of routers between any two networks. Consider that most internetworks are set up hierarchically. Even if you have a rather complex four-level hierarchy, you wouldn’t be close to the 15-router limit. In fact, you could create a huge AS with thousands of routers, without having more than 15 routers between any two devices. So this is a limitation for only the very largest of ASes.

许多人对 RIP 中 15 台路由器的跨度限制望而却步，但老实说，我觉得这有点小题大做。15 这个值并不是对你能使用的路由器总数的限制，而是对任意两个网络之间路由器数量的限制。请考虑到大多数互联网络都是分层设计的。即使你有一个相当复杂的四层层次结构，也远不会接近 15 台路由器的上限。事实上，你可以创建一个拥有数千台路由器的庞大自治系统，而任意两台设备之间经过的路由器都不超过 15 台。因此，这只对那些规模极其庞大的自治系统才构成限制。

On the other hand, RIP’s need to send out its entire routing table many times each hour makes it a potentially poor choice for a large internetwork regardless of the infinity=16 issue. In an internetwork with many routers, the amount of traffic RIP generates can become excessive.

另一方面，无论 infinity=16 的问题是否存在，RIP 需要每小时多次发送其整个路由表这一特点，都使其在大型互联网络中可能成为一个糟糕的选择。在路由器众多的互联网络中，RIP 产生的流量可能会过于庞大。

> **KEY CONCEPT / 核心概念**
>
> One of the most important problems with the operation of RIP is slow convergence, which describes the fact that it can take a long time for information about changes to a network to propagate between routers. One specific instance of this problem is the counting to infinity problem, in which out-of-date information causes many bogus RIP messages to be exchanged between routers about an unreachable network.
>
> RIP 运行中最重要的问题之一是收敛缓慢，它指的是网络变化信息在路由器之间传播可能需要很长时间。这一问题的一个具体实例就是无穷计数问题：过时的信息导致路由器之间围绕一个不可达网络来回交换大量虚假的 RIP 消息。

To be fair, these problems are mostly general to distance-vector routing algorithms and not RIP in particular. Some of them are corrected through the implementation of specific changes to the algorithm or the rules under which RIP messages are sent, as described in the next section. According to RFC 2453, there was actually a proposal to increase RIP’s infinity cost to a number larger than 16, but this would have caused compatibility problems with older devices (which would view any route with a metric of 16 or higher as unreachable), so it was rejected.

公平地说，这些问题大多是距离矢量路由算法的通病，而非 RIP 所独有。其中的一部分问题通过实现算法的特定修改或调整 RIP 消息发送规则得到了纠正，这将在下一节中介绍。根据 RFC 2453，实际上曾经有一项提案建议将 RIP 的无穷大代价提高到大于 16 的数值，但这会导致与旧设备之间的兼容性问题（旧设备会把任何度量值为 16 或更高的路由视为不可达），因此该提案被否决了。

### Issues with RIP’s Metric / RIP 度量标准的问题

In addition to these concerns with the algorithm itself, RIP is also often criticized because of its choice of metric. The first issue here is RIP’s use of hop count as a distance metric. Simply put, hop count is a poor metric of the cost of sending a datagram between two networks. I believe the use of hop count as the metric in RIP is partially due to the desire for simplicity (it’s easy to make the protocol work when hop count is all the routers need to consider). But the use of hop count is also partially an artifact of RIP being around for more than 20 years.

除了算法本身的这些问题之外，RIP 还经常因为其度量标准的选择而受到批评。这里的第一个问题是 RIP 使用跳数作为距离度量。简而言之，跳数并不是衡量在两个网络之间发送数据报代价的良好指标。我认为 RIP 选择跳数作为度量标准，部分是出于对简洁性的追求（当路由器只需要考虑跳数时，协议很容易运作）；但部分也是 RIP 已经存在 20 多年的历史遗留产物。

Decades ago, computers were slow, so each time a datagram passed through a router there was probably a significant delay. Hop count was not a perfect metric even then, but I think it had more correspondence with how long it took to move a datagram across an internetwork than it does today.

几十年前，计算机速度很慢，因此数据报每次经过路由器时可能都会产生显著的延迟。即便在当时，跳数也并非完美的度量标准，但我认为它与数据报穿越互联网络所需时间的对应关系，比今天要密切得多。

Modern routers are lightning fast, making hop count a flawed way of measuring network distance. The number of hops taken often has no correlation with the actual amount of time it takes to move data across a route. To take an extreme case, consider two networks that are connected by a direct dial-up telephone networking link using 56K modems. Let’s say they are also connected by a sequence of three routers using high-speed DS-3 lines. RIP would consider the 56K link a better route because it has fewer hops, even though it clearly is much slower.

现代路由器快如闪电，这使得跳数成为一种有缺陷的网络距离衡量方式。所经过的跳数往往与通过某条路由传输数据所需的实际时间毫无关联。举一个极端的例子：假设两个网络通过一条使用 56K 调制解调器的拨号电话链路直接相连，同时它们还通过由高速 DS-3 线路连接的三个路由器串联相连。RIP 会认为 56K 链路是更好的路由，因为它的跳数更少，尽管它显然慢得多。

Another issue is RIP’s lack of support for dynamic (real-time) metrics. Even if RIP were to use a more meaningful metric than hop count, the algorithm requires that the metric should be fixed for each link. There is no way to have RIP calculate the best route based on real-time data about various links the way protocols like OSPF do (see Chapter 39).

另一个问题是 RIP 不支持动态（实时）度量标准。即使 RIP 使用比跳数更有意义的度量标准，该算法也要求每条链路的度量值必须是固定的。它无法像 OSPF（见第 39 章）等协议那样，基于各条链路的实时数据来计算最佳路由。

Most of these problems are built into RIP and cannot be resolved. Interestingly, some RIP implementations apparently do let administrators “fudge” certain routes to compensate for the limitations of the hop count metric. For example, the routers on either end of the 56K link mentioned earlier could be configured so that they considered the 56K link to have a hop count of ten instead of one. This would cause any routes using the link to be more expensive than the DS-3 path. This is clever, but hardly an elegant or general solution.

这些问题大多是 RIP 固有的，无法解决。有趣的是，某些 RIP 实现显然确实允许管理员对特定路由进行“人为调整（fudge）”，以弥补跳数度量标准的局限。例如，前面提到的 56K 链路两端的路由器可以被配置为将该 56K 链路的跳数视为 10 而不是 1。这会使任何使用该链路的路由代价高于 DS-3 路径。这种做法很聪明，但绝称不上是一种优雅或通用的解决方案。

Note that in addition to the rather long list of problems that I’ve mentioned, there were also some specific issues with the first version of RIP. Some of the more important of these include lack of support for Classless Inter-Domain Routing (CIDR), lack of authentication, and a performance reduction caused by the use of broadcasts for messaging. These were mostly addressed through extensions in RIP-2.

请注意，除了我刚刚提到的这一长串问题之外，RIP 的第一个版本还存在一些特有的问题。其中较为重要的包括：不支持无类别域间路由（CIDR）、缺乏身份认证，以及由于使用广播传递消息而导致的性能下降。这些问题大多已通过 RIP-2 中的扩展得到了解决。

## RIP Special Features for Resolving RIP Algorithm Problems / 用于解决 RIP 算法问题的特殊特性

The simplicity of RIP is its most attractive quality, but as you just saw, this leads to certain problems with how it operates. Most of these limitations are related to the basic algorithm used for determining routes, and the method of message passing

简洁性是 RIP 最具吸引力的品质，但正如你刚才所看到的，这也导致了它在运行中出现某些问题。这些局限性大多与用于确定路由的基本算法以及消息传递方式有关

that’s being used to implement the algorithm. In order for RIP to be a useful protocol, some of these issues needed to be addressed, in the form of changes to the basic RIP algorithm and operational scheme we explored earlier in this section.

……所使用的实现方式。为了让 RIP 成为一种实用的协议，必须通过修改本节前面探讨的基本 RIP 算法和运行机制，来解决其中的一些问题。

The solution to problems that arise due to RIP being too simple is to add complexity in the form of features that add more intelligence to the way that RIP operates. In the following sections, we’ll take a look at four of these: split horizon, split horizon with poisoned reverse, triggered updates, and hold down.

针对 RIP 因过于简单而引发的问题，解决方法是引入一定的复杂性，即通过增加若干特性来使 RIP 的运行方式更加智能。在接下来的几节中，我们将逐一介绍其中的四个特性：水平分割（split horizon）、带毒性逆转的水平分割（split horizon with poisoned reverse）、触发更新（triggered updates）和抑制（hold down）。

Note that while I describe these as “features,” at least some of them are really necessary to ensure the proper RIP functionality. Therefore, they are generally considered standard parts of RIP, and most were described even in the earliest RIP documents. However, sometimes performance or stability issues may arise when these techniques are used, especially in combination. For this reason different RIP implementations may omit some features. For example, hold down slows down route recovery and may not be needed when other features such as split horizon are used. As always, care must be taken to ensure that all routers are using the same features, or even greater problems may arise.

请注意，虽然我将这些称为“特性”，但其中至少有一部分对于确保 RIP 正常运行而言其实是必不可少的。因此，它们通常被视为 RIP 的标准组成部分，而且大多数早在最初的 RIP 文档中就已有所描述。不过，当使用这些技术（尤其是组合使用）时，有时可能会引发性能或稳定性问题。出于这个原因，不同的 RIP 实现可能会省略某些特性。例如，抑制机制会减缓路由恢复速度，而在使用了水平分割等其他特性时，可能就不需要它了。与往常一样，必须注意确保所有路由器都启用了相同的特性，否则可能会引发更严重的问题。

Also, see the upcoming section on RIP-2’s specific features, later in this chapter, for a description of the Next Hop feature, which helps reduce convergence and routing problems when RIP is used.

此外，请参阅本章稍后关于 RIP-2 特有功能的小节，了解“下一跳”（Next Hop）特性的说明，该特性有助于减少使用 RIP 时的收敛问题和路由问题。

### Split Horizon / 水平分割

The counting to infinity problem is one of the most serious issues with the basic RIP algorithm. In the example in the previous section, the cause of the problem is immediately obvious: After Network N1 fails and Router RA notices it go down, Router RB “tricks” Router RA into thinking it has an alternate path to Network N1 by sending Router RA a route advertisement to Network N1.

无穷计数问题（counting to infinity problem）是基本 RIP 算法中最严重的问题之一。在上一节的示例中，问题的成因显而易见：在网络 N1 发生故障且路由器 RA 注意到其断开后，路由器 RB 通过向路由器 RA 发送指向网络 N1 的路由通告，“欺骗”路由器 RA 以为它还有一条通往网络 N1 的备用路径。

If you think about it, it doesn’t really make sense under any circumstances to have Router RB send an advertisement to Router RA about a network that Router RB can access only through Router RA in the first place. In the case where the route fails, it causes this problem, which is obviously a good reason not to do it. But even when the route is operational, what is the point of Router RB telling Router RA about it? Router RA already has a shorter connection to the network and will therefore never send traffic intended for Network N1 to Router RB anyway.

仔细想想，路由器 RB 本来就只能通过路由器 RA 才能访问某个网络，那么在任何情况下，让路由器 RB 向路由器 RA 发送关于该网络的通告都是毫无意义的。当路由发生故障时，这种做法会导致无穷计数问题，这显然是不应如此操作的充分理由。但是，即使在该路由正常工作时，路由器 RB 把它告诉路由器 RA 又有什么意义呢？路由器 RA 原本就拥有通往该网络的更短连接，因此无论如何都不会把发往网络 N1 的流量转发给路由器 RB。

Clearly, the best solution is simply to have Router RB not include any mention of the route to Network N1 in any RIP Response messages it sends to Router RA. We can generalize this by adding a new rule to RIP operation: When a router sends out an RIP Response message on any of the networks to which it is connected, it omits any route information that it originally learned from that network. This feature is called split horizon, because the router effectively splits its view of the internetwork, sending different information on certain links than on others.

显然，最佳解决方法就是让路由器 RB 在发送给路由器 RA 的任何 RIP 响应报文中，都不要包含任何关于通往网络 N1 的路由信息。我们可以通过向 RIP 运行机制添加一条新规则来推广这一做法：当路由器在其连接的任意一个网络上发送 RIP 响应报文时，省略所有最初从该网络学到的路由信息。这一特性被称为“水平分割”（split horizon），因为路由器实际上将自己对互联网络的视图分割开来，在某些链路上发送与另一些链路不同的信息。

With this new rule, let’s consider the behavior of Router RB. It has an interface on Network N2, which it shares with Router RA. It will therefore not include any information on routes it originally obtained from Router RA when sending on Network N2. This will prevent the counting to infinity loop you saw in the previous section. Similarly, because Router RD is on Network N3, Router RB will not send any information about routes it got from Router RD when sending on Network N3.

有了这条新规则，我们来分析路由器 RB 的行为。它在网络 N2 上有一个与路由器 RA 共享的接口，因此在网络 N2 上发送报文时，它不会包含任何最初从路由器 RA 获取的路由信息。这就能防止上一节中看到的无穷计数环路。同样地，由于路由器 RD 位于网络 N3 上，路由器 RB 在网络 N3 上发送报文时，也不会发送任何从路由器 RD 获取的路由信息。

Note, however, that split horizon may not always solve the counting to infinity problem, especially in the case where multiple routers are connected indirectly. The classic example would be three routers configured in a triangle. In this situation, problems may still result due to data that is propagated in two directions between any two routers. In this case, the hold down feature, described shortly, may be of assistance.

然而请注意，水平分割并不总能解决无穷计数问题，尤其是在多个路由器间接相连的情况下。最典型的例子是三台路由器连接成三角形拓扑。在这种情况下，由于任意两台路由器之间的数据都会向两个方向传播，仍然可能出现问题。此时，稍后介绍的抑制（hold down）特性可能会有所帮助。

### Split Horizon with Poisoned Reverse / 带毒性逆转的水平分割

Adding “poisoned reverse” provides an enhancement of the basic split horizon feature. Instead of omitting routes learned from a particular interface when sending RIP Response messages on that interface, we include those routes but set their metric to RIP infinity, or 16. So in the previous example, Router RB would include the route to Network N1 in its transmissions on Network N2, but it would say the cost to reach Network N1 was 16 instead of its real cost (which is 2).

添加“毒性逆转”（poisoned reverse）是对基本水平分割特性的增强。它不再是在某个接口上发送 RIP 响应报文时直接省略从该接口学到的路由，而是仍然包含这些路由，但将其度量值（metric）设为 RIP 的无穷大，即 16。因此，在前面的示例中，路由器 RB 在网络 N2 上发送的报文中仍会包含通往网络 N1 的路由，但会声称到达网络 N1 的开销是 16，而不是它的实际开销（即 2）。

The poisoned reverse refers to the fact that we are poisoning the routes that we want to make sure routers on that interface don’t use. Router RA will see Router RB advertise Network N1 but with a cost of 16, which serves as an explicit message to Router RA: “There is absolutely no way for you to get to Network N1 through Router RB.” This provides more insurance than the regular split horizon feature, because if the link from Router RA to Network N1 is broken, Router RA will know for certain that it can’t try to get a new route through Router RB. Figure 38-4 shows how split horizon with poisoned reverse works.

“毒性逆转”指的是我们将那些希望确保该接口上的路由器不要使用的路由“毒化”。路由器 RA 会看到路由器 RB 通告了网络 N1，但开销为 16，这相当于向路由器 RA 发送了一条明确的消息：“你绝对无法通过路由器 RB 到达网络 N1。”与普通的水平分割特性相比，这提供了更强的保障，因为如果路由器 RA 到网络 N1 的链路断开，路由器 RA 就能确切地知道它不能尝试通过路由器 RB 获取新路由。图 38-4 展示了带毒性逆转的水平分割是如何工作的。

This technique also works in normal circumstances (meaning when there is no issue such as a broken link to a network). In that case, Router RA will receive updates from Router RB with a cost of 16 on a periodic basis, but Router RA will never try to reach Network N1 through Router RB anyway, since it is directly connected to Network N1 (cost of 1).

这项技术在正常情况下（即不存在诸如网络链路断开等故障时）也同样有效。在这种情况下，路由器 RA 会定期收到路由器 RB 发来的开销为 16 的更新，但由于路由器 RA 直接连接到网络 N1（开销为 1），它无论如何都不会尝试通过路由器 RB 到达网络 N1。

### Triggered Updates / 触发更新

The routing loop problem we looked at earlier in this chapter occurred because Router RB advertised Router RA’s route back to Router RA. There’s another aspect of the problem that is also significant: After Router RA discovered that the link to Network N1 failed, it had to wait up to 30 seconds until its next scheduled transmission time to tell other routers about the failure.

我们在本章前面看到的路由环路问题之所以发生，是因为路由器 RB 把路由器 RA 的路由又通告回了路由器 RA。此外，该问题还有另一个同样重要的方面：在路由器 RA 发现通往网络 N1 的链路故障后，它不得不等待最多 30 秒，直到下一次预定发送时间，才能把这一故障通知给其他路由器。

For RIP to work well, when something significant happens, we want to tell other routers on the internetwork immediately. For this reason, a new rule should be added to the basic RIP router operation: Whenever a router changes the metric for a route it is required to (almost) immediately send out an RIP Response message to tell its immediate neighbor routers about the change. If these routers, seeing this change, update their routing information, they are in turn required to send out updates. Thus, the change of any network route information causes cascading updates to be sent throughout the internetwork, significantly reducing the slow convergence problem. Note that this includes the removal of a route due to expiration of its Timeout timer, since the first step in route removal is setting the route’s metric to 16, which triggers an update.

为了让 RIP 良好运行，当发生重大变化时，我们希望立即通知互联网络上的其他路由器。为此，应当在基本 RIP 路由器运行规则中新增一条：每当路由器更改某条路由的度量值时，都必须（几乎）立即发送一条 RIP 响应报文，向其直连的邻居路由器通告这一变化。如果这些邻居路由器在看到该变化后更新了自身的路由信息，它们又必须依次向外发送更新。这样一来，任何网络路由信息的变化都会在整个互联网络中引发级联更新，从而显著缓解收敛缓慢的问题。请注意，这也包括因超时计时器（Timeout timer）过期而删除路由的情况，因为删除路由的第一步就是将该路由的度量值设为 16，而这会触发一次更新。

![Figure 38-4: RIP problem solving using split horizon with poisoned reverse — The top panel in this diagram (1) shows the same example as in Figure 38-3. In panel 2, as before, the link between Router RA and Network N1 is broken, just as Router RB is ready to send out its routine update. However, the split horizon with poisoned reverse feature means it sends different messages on its two links. On the network that connects it to Router RA, it sends a route advertisement with a cost of 16. In panel 3, Router RA receives this, which it will discard, ensuring no counting to infinity problem occurs. On Router RA’s next cycle, it will update Router RB to tell it that Network N1 is no longer reachable. / 图 38-4：使用带毒性逆转的水平分割解决 RIP 问题——此图上方（面板 1）展示了与图 38-3 相同的示例。在面板 2 中，与之前一样，正当路由器 RB 准备发送例行更新时，路由器 RA 与网络 N1 之间的链路断开。不过，带毒性逆转的水平分割特性使其在两条链路上发送不同的报文：在与路由器 RA 相连的网络上，它发送开销为 16 的路由通告。在面板 3 中，路由器 RA 收到该通告并将其丢弃，从而确保不会发生无穷计数问题。在路由器 RA 的下一个更新周期中，它将更新路由器 RB，告知其网络 N1 已不可达。](images/fig_38_4.png)

You probably noticed that I said that triggered updates were sent “almost” immediately. In fact, before sending a triggered update a route waits a random amount of time, from 1 to 5 seconds. This is done to reduce the load on the internetwork that would result from many routers sending update messages nearly simultaneously.

你可能注意到了，我刚才说的是触发更新会“几乎”立即发送。实际上，在发送触发更新之前，路由器会随机等待 1 到 5 秒。这样做是为了避免许多路由器几乎同时发送更新报文而导致互联网络负载过重。

### Hold Down / 抑制

Split horizon tries to solve the counting to infinity problem by suppressing the transmission of invalid information about routes that fail. For extra insurance, we can implement a feature that changes how devices receiving route information process it in the case of a failed route. The hold down feature works by having each router start a timer when it first receives information about a network that is unreachable. Until the timer expires, the router will discard any subsequent route messages that indicate that the route is in fact reachable. A typical Hold Down timer runs for 60 or 120 seconds.

水平分割试图通过抑制发送关于失效路由的无效信息来解决无穷计数问题。为了提供额外的保障，我们还可以实现一个特性，改变设备在路由失效的情况下对所收到的路由信息的处理方式。抑制（hold down）特性的工作原理是：当每台路由器首次收到关于某个网络不可达的信息时，它会启动一个计时器。在该计时器过期之前，路由器将丢弃所有后续声称该路由实际上可达的路由报文。典型的抑制计时器（Hold Down timer）运行时间为 60 秒或 120 秒。

The main advantage of this technique is that a router won’t be confused by receiving spurious information about a route being accessible when it was just recently told that the route was no longer valid. It provides a period of time for out-of-date information to be flushed from the system, which is valuable especially on complex internetworks. Adding hold down to split horizon can also help in situations where split horizon alone is insufficient for preventing counting to infinity, such as when a trio of routers are linked in a triangle, as discussed earlier.

这项技术的主要优点在于，当路由器刚刚得知某条路由已不再有效时，它不会因为随后收到关于该路由可达的虚假信息而产生混淆。它提供了一段缓冲时间，让过时的信息从系统中彻底清除，这在复杂的互联网络中尤为宝贵。在水平分割的基础上增加抑制机制，还可以帮助应对仅靠水平分割不足以防止无穷计数的情况，例如前面讨论过的三台路由器连成三角形拓扑的场景。

The main disadvantage of hold down is that it forces a delay in a router responding to a route once it is fixed. Suppose that a route went down for just five seconds for some reason. After the network is up again, routers will want to again know about this. However, the Hold Down timer must expire before the router will try to use that network again. This makes internetworks using hold down relatively slow to respond to corrected routes, and it could lead to delays in accessing networks that fail intermittently.

抑制机制的主要缺点在于，一旦某条路由修复，它会强制延迟路由器对该路由的响应。假设某条路由因某种原因仅中断了 5 秒钟。在网络恢复正常后，路由器当然希望重新获知这一情况。然而，必须等到抑制计时器过期，路由器才会再次尝试使用该网络。这使得采用抑制机制的互联网络对已修复路由的响应相对较慢，并可能导致访问间歇性故障网络时出现延迟。

> **KEY CONCEPT** Four special features represent changes to RIP operation that ameliorate or eliminate the problems with the operation of the basic protocol. Split horizon and split horizon with poisoned reverse prevent a router from sending invalid route information back to the router from which it originally learned the route. Triggered updates reduce the slow convergence problem by causing the immediate propagation of changed route information. Finally, the hold down feature may be used to provide robustness when information about a failed route is received.
>
> **核心概念：** 有四个特殊特性代表了对 RIP 运行机制的改进，能够缓解或消除基本协议运行中的问题。水平分割和带毒性逆转的水平分割可防止路由器将无效的路由信息发送回它最初学到该路由的路由器。触发更新通过立即传播发生变化的路由信息，缓解了收敛缓慢的问题。最后，抑制（hold down）特性可在收到失效路由信息时增强系统的健壮性。

## RIP Version-Specific Message Formats and Features / RIP 各版本特有的报文格式与特性

As I’ve noted, RIP has been in widespread use for more than two decades. During that time, internetworks and internetworking technologies have changed. To keep up with the times, RIP has also evolved and today has three different versions. The basic operation of all three is fairly similar, and it was described in the previous sections of this chapter. As you might expect, there are also some differences between the versions. One of the more important of these is the format used for RIP messages in each version, and the meaning and use of the fields within that format.

正如我之前提到的，RIP 已经被广泛使用了二十多年。在此期间，互联网络和网际互联技术发生了巨大变化。为了与时俱进，RIP 也不断演进，如今已有三个不同的版本。这三个版本的基本运行方式相当相似，本章前面各节已经对此进行了描述。正如你所能料到的，各版本之间也存在一些差异。其中比较重要的一点是每个版本所使用的 RIP 报文格式，以及该格式中各个字段的含义和用途。

It’s now time to take a look at the message format used by each of the three versions of RIP as well as certain specific features not common to all versions. I begin with the original RIP, now also known as RIP version 1. I then describe the updated version of RIP called RIP version 2 or RIP-2. Finally, I discuss RIPng, also sometimes called RIPv6; it’s the version of RIP used for IPv6. (Note that this is not technically a new version of the original RIP but a new protocol closely based on the earlier RIP versions.)

现在，我们来了解一下这三个 RIP 版本各自使用的报文格式，以及某些并非所有版本都共有的特定功能。我先从最初的 RIP（如今也称为 RIP 第 1 版）开始介绍；接着描述更新后的版本 RIP 第 2 版（简称 RIP-2）；最后讨论 RIPng（有时也称为 RIPv6），它是用于 IPv6 的 RIP 版本。（请注意，从技术上讲，它并不是原始 RIP 的新版本，而是一个紧密基于早期 RIP 版本的新协议。）

### RIP Version 1 (RIP-1) Message Format and Features / RIP 第 1 版（RIP-1）报文格式与特性

RIP evolved as an industry standard and was popularized by its inclusion in the Berkeley Standard Distribution of UNIX (BSD UNIX). This first version of RIP (now sometimes called RIP-1 to differentiate it from later versions) was eventually standardized in RFC 1058. As part of this standard, the original RIP-1 message format was defined, which of course serves RIP-1 itself, and is also the basis for the format used in later versions.

RIP 作为行业标准逐步发展起来，并因被纳入伯克利标准发行版 UNIX（BSD UNIX）而得到普及。这第一版 RIP（如今有时称为 RIP-1 以区别于后续版本）最终在 RFC 1058 中被标准化。作为该标准的一部分，RFC 1058 定义了原始的 RIP-1 报文格式，它当然服务于 RIP-1 本身，同时也是后续版本所使用格式的基础。

### RIP-1 Messaging / RIP-1 报文传输

As explained in the general discussion on RIP operation in the previous sections, route information is exchanged in RIP through the sending of two different types of RIP messages: RIP Request and the RIP Response. These are transmitted as regular TCP/IP messages using UDP, which uses the UDP reserved port number 520. This port number is used as follows:

正如前面几节关于 RIP 运行机制的总体讨论所述，RIP 通过发送两种不同类型的 RIP 报文来交换路由信息：RIP 请求（RIP Request）和 RIP 响应（RIP Response）。这些报文作为常规 TCP/IP 报文使用 UDP 进行传输，并使用 UDP 保留端口号 520。该端口号的使用规则如下：

- RIP Request messages are sent to UDP destination port 520. They may have a source port of 520 or may use an ephemeral port number (see Chapter 43 for an explanation of ephemeral ports).

  RIP 请求报文被发送到 UDP 目的端口 520。其源端口可以是 520，也可以使用临时端口号（关于临时端口的说明请参阅第 43 章）。

- RIP Response messages sent in reply to an RIP Request are sent with a source port of 520 and a destination port equal to whatever source port the RIP Request used.

  作为对 RIP 请求的回复而发送的 RIP 响应报文，其源端口为 520，目的端口则等于该 RIP 请求所使用的源端口。

- Unsolicited RIP Response messages (sent on a routine basis and not in response to a request) are sent with both the source and destination ports, which are set to 520.

  主动发送的（unsolicited）RIP 响应报文（定期发送，而非响应某个请求）的源端口和目的端口均设为 520。

### RIP-1 Message Format / RIP-1 报文格式

The basic message format for RIP-1 is described in Table 38-1 and illustrated in Figure 38-5.

RIP-1 的基本报文格式见表 38-1，图示见图 38-5。

![Table 38-1](images/table_38_1.png)

![Table 38-2](images/table_38_2.png)

![Table 38-2 (continued)](images/table_38_2_cont.png)

![Figure 38-5: RIP-1 message format — The RIP-1 message format can contain up to 25 RIP entries. Here, RIP entry 1 is shown with each of its constituent subfields. / 图 38-5：RIP-1 报文格式——RIP-1 报文格式最多可包含 25 个 RIP 条目。图中展示了第 1 个 RIP 条目及其各个子字段。](images/fig_38_5.png)

If you’re like me, the first thing that comes to mind after looking at this message format is this: What’s with all the extra space? I mean, we have four different fields that are reserved (must be zero), and even most of the other fields are larger than they need to be (a metric of 1 to 16 needs only 4 bits, not 32). The command type and version number could also easily have been made only 4 bits each, if not less. And why bother having a 2-byte field to identify the address type when we are only going to deal with IP addresses anyway?

如果你和我一样，看到这个报文格式后脑海中冒出的第一个念头一定是：怎么有这么多多余的空间？我的意思是，我们有四个不同的保留字段（必须为零），甚至大多数其他字段也都比实际需要的大得多（1 到 16 的度量值只需要 4 位，而不是 32 位）。命令类型和版本号也完全可以各设为 4 位甚至更少。而且，既然我们反正只处理 IP 地址，又何必费事留一个 2 字节的字段来标识地址类型呢？

This seeming wastefulness is actually an artifact of the generality of the original RIP design. The protocol was intended to be able to support routing for a variety of different internetworking protocols, not just Internet Protocol (IP). Remember that it wasn’t even originally developed with IP in mind. So, the Address Family Identifier was included to specify address type, and RIP entries were made large enough to handle large addresses. IP requires only 4 bytes per address, so some of the space is not used.

这种看似浪费的设计，其实是原始 RIP 设计追求通用性的产物。该协议最初旨在支持多种不同的网际互联协议的路由，而不仅仅是网际协议（IP）。请记住，它最初甚至不是为 IP 而开发的。因此，报文中包含了“地址族标识符”（Address Family Identifier）字段用于指定地址类型，并且 RIP 条目也留出了足够大的空间来容纳较长的地址。IP 每个地址只需要 4 字节，所以其中一部分空间没有被用到。

### RIP-1 Version-Specific Features / RIP-1 版本特有特性

Since RIP-1 was the first version of the protocol, its features formed the basis for future RIP versions; it doesn’t really have any version-specific features. What RIP-1 has is a number of limitations, such as a lack of support for specifying classless addresses and no means for authentication. RIP-2 was created to address some of RIP-1 shortcomings. As you will see in the next section, RIP-2’s features put to good use those “Must Be Zero” bytes in the RIP-1 format!

由于 RIP-1 是该协议的第一个版本，它的特性构成了未来 RIP 版本的基础；它本身并没有什么版本特有的新特性。RIP-1 存在的是若干局限性，例如不支持指定无类地址，也没有提供认证机制。RIP-2 正是为了弥补 RIP-1 的一些不足而创建的。正如你将在下一节看到的，RIP-2 的各项特性很好地利用了 RIP-1 格式中那些“必须为零”（Must Be Zero）的字节！

> **KEY CONCEPT** RIP-1 was the first version of RIP and is the simplest in terms of operation and features. The bulk of an RIP-1 message consists of sets of RIP entries that specify route addresses and the distance to the route in hops.
>
> **核心概念：** RIP-1 是 RIP 的第一个版本，在运行方式和特性方面最为简单。RIP-1 报文的主体由一组组 RIP 条目组成，这些条目指定了路由地址以及到该路由的跳数距离。

### RIP Version 2 (RIP-2) Message Format and Features / RIP 第 2 版（RIP-2）报文格式与特性

The original RIP (RIP-1) has a number of problems and limitations. As the TCP/IP protocol suite evolved and changed, RIP-1’s problems were compounded by it becoming somewhat out of date. It was unable to handle newer IP features. There were some who felt that the existence of newer and better interior routing protocols meant that it would be best to just give up on RIP entirely and move over to something like OSPF.

最初的 RIP（RIP-1）存在不少问题和局限性。随着 TCP/IP 协议族的演进和变化，RIP-1 因逐渐过时而使问题雪上加霜——它无法处理较新的 IP 特性。曾有一些人认为，既然已经有了更新、更好的内部路由协议，那么最好的办法就是干脆彻底放弃 RIP，转向像 OSPF 这样的协议。

However, RIP’s appeal was never its technical superiority, but its simplicity and ubiquity in the industry. By the early 1990s, RIP was already in use in many thousands of networks. For those who liked RIP, it made more sense to migrate to a newer version that addressed some of RIP-1’s shortcomings than to go to an entirely different protocol. To this end, a new version of the protocol, RIP-2 was developed. It was initially published in RFC 1388 in 1993. It is now defined in RFC 2453, “RIP Version 2,” which was published in November 1998.

然而，RIP 的吸引力从来不在于其技术优越性，而在于它在业界中的简单性和普及程度。到 20 世纪 90 年代初，RIP 已经在成千上万个网络中得到使用。对于那些喜欢 RIP 的人来说，迁移到一个弥补了 RIP-1 部分缺陷的新版本，比改用一种截然不同的协议更有意义。为此，开发了该协议的新版本 RIP-2。它最初于 1993 年在 RFC 1388 中发布，目前定义于 1998 年 11 月发布的 RFC 2453《RIP Version 2》中。

### RIP-2 Version-Specific Features / RIP-2 版本特有特性

RIP-2 represents a very modest change to the basic RIP. RIP-2 works in the same basic way as RIP-1. In fact, the new features introduced in RIP-2 are described as extensions to the basic protocol, thereby conveying the fact that they are layered upon regular RIP-1 functionality. The five key RIP-2 extensions are as follows:

RIP-2 对基本 RIP 只做了非常适度的改动。RIP-2 的基本工作原理与 RIP-1 相同。事实上，RIP-2 引入的新特性被描述为对基本协议的扩展，这表明它们是叠加在常规 RIP-1 功能之上的。RIP-2 的五项关键扩展如下：

**Classless Addressing Support and Subnet Mask Specification** When RIP-1 was developed, the use of subnets in IP (as described in RFC 950) had not yet been formally defined. It was still possible to use RIP-1 with subnets through the use of a heuristic to determine if the destination is a network, subnet, or host. However, there was no way to clearly specify the subnet mask for an address using RIP-1 messages. RIP-2 adds explicit support for subnets by allowing a subnet mask within the route entry for each network address. It also provides support for Variable Length Subnet Masking (VLSM; see Chapter 18) and CIDR.

**支持无类寻址与子网掩码指定** 开发 RIP-1 时，IP 中的子网使用（如 RFC 950 所述）尚未正式定义。虽然当时仍然可以通过启发式算法来判断目的地是网络、子网还是主机，从而让 RIP-1 配合子网使用，但 RIP-1 报文中没有任何方法可以明确指定地址的子网掩码。RIP-2 允许在每个网络地址的路由条目中包含子网掩码，从而增加了对子网的显式支持。它还提供对可变长子网掩码（VLSM，见第 18 章）和无类别域间路由（CIDR）的支持。

**Next Hop Specification** In RIP-2, each RIP entry includes a space where an explicit IP address can be entered as the next-hop router for datagrams that are intended for the network in that entry. This feature can help improve efficiency of routing by eliminating unnecessary extra hops for datagrams sent to certain destinations. One common use of this field is when the most efficient route to a network is through a router that is not running RIP. Such a router will not exchange RIP messages and would therefore not normally be selected by RIP routers as a next hop for any network. The explicit Next Hop field allows the router to be selected as the next hop, regardless of this situation.

**下一跳指定** 在 RIP-2 中，每个 RIP 条目都预留了空间，用于填入一个显式的 IP 地址，作为发往该条目所指定网络的数据报的下一跳路由器。这一特性可以通过消除发往某些目的地的数据报不必要的额外跳数，来帮助提高路由效率。该字段的一个常见用途是：当通往某个网络的最有效路由需要经过一台未运行 RIP 的路由器时。这样的路由器不会交换 RIP 报文，因此通常不会被 RIP 路由器选为任何网络的下一跳。而显式的“下一跳”（Next Hop）字段则允许在这种情况下仍然将该路由器选为下一跳。

**Authentication** RIP-1 included no authentication mechanism, which is a problem because it could potentially allow a malicious host to attack an internetwork by sending bogus RIP messages. RIP-2 provides a basic authentication scheme that allows routers to ascertain the identity of a router before it will accept RIP messages from it.

**认证** RIP-1 不包含任何认证机制，这是个问题，因为它可能允许恶意主机通过发送伪造的 RIP 报文来攻击互联网络。RIP-2 提供了一种基本的认证方案，使路由器在接受另一台路由器发来的 RIP 报文之前，能够先确认对方的身份。

**Route Tag** Each RIP-2 entry includes a Route Tag field where additional information about a route can be stored. This information is propagated along with other data about the route as RIP entries are sent around the internetwork. A common use of this field is when a route is learned from a different AS in order to identify the AS from which the route was obtained.

**路由标记** 每个 RIP-2 条目都包含一个“路由标记”（Route Tag）字段，用于存储有关路由的附加信息。当 RIP 条目在互联网络中传播时，这些信息会与路由的其他数据一起传递。该字段的一个常见用途是：当某条路由是从另一个自治系统（AS）学到时，用于标识获取该路由的源 AS。

**Use of Multicasting** To help reduce network load, RIP-2 allows routers to be configured to use multicasts instead of broadcasts for sending out unsolicited RIP Response messages. These datagrams are sent out using the special reserved multicast address 224.0.0.9. All routers on an internetwork must use multicast if this is to work properly.

**使用多播** 为了帮助降低网络负载，RIP-2 允许将路由器配置为使用多播（multicast）而非广播（broadcast）来主动发送 RIP 响应报文。这些数据报使用专门保留的多播地址 224.0.0.9 发送。要使这一机制正常工作，互联网络上的所有路由器都必须使用多播。

As you can see, many of these extensions require more information to be included with each advertised route. This is where all that extra space in the message format of RIP-1 routing entries comes in handy, as you will see shortly.

正如你所看到的，其中许多扩展都需要在每条通告路由中包含更多的信息。正如我们马上就会看到的，这正是 RIP-1 路由条目报文格式中所有那些多余空间派上用场的地方。

> **KEY CONCEPT** RIP-2 is the most recent version of RIP used in IPv4. It includes a number of enhancements over the original RIP-1, including support for subnet masks and classless addressing, explicit next-hop specification, route tagging, authentication, and multicast. For compatibility, it uses the same basic message format as RIP-1, putting the extra information required for its new features into some of the unused fields of the RIP-1 message format.
>
> **核心概念：** RIP-2 是目前在 IPv4 中使用的最新 RIP 版本。它在原始 RIP-1 的基础上增加了多项增强功能，包括支持子网掩码与无类寻址、显式指定下一跳、路由标记、认证和多播。为了保持兼容性，它采用与 RIP-1 相同的基本报文格式，并将新特性所需的额外信息填入 RIP-1 报文格式中一些未使用的字段。

### RIP-2 Messaging / RIP-2 报文传输

RIP-2 messages are exchanged using the same basic mechanism as RIP-1 messages. Two different message types exist: RIP Request and RIP Response. They are sent using UDP, which uses the reserved port number 520. The semantics for the use of this port are the same as for RIP-1. For convenience, I’ll repeat the description here:

RIP-2 报文的交换采用与 RIP-1 报文相同的基本机制。它同样有两种不同的报文类型：RIP 请求和 RIP 响应。这些报文使用 UDP 发送，并使用保留端口号 520。该端口的使用语义与 RIP-1 相同。为了方便起见，我在这里重复说明一下：

- RIP Request messages are sent to UDP destination port 520. They may have a source port of 520 or may use an ephemeral port number.

  RIP 请求报文被发送到 UDP 目的端口 520。其源端口可以是 520，也可以使用临时端口号。

- RIP Response messages sent in reply to an RIP Request message are sent with a source port of 520 and a destination port equal to whatever source port the RIP Request message used.

  作为对 RIP 请求报文的回复而发送的 RIP 响应报文，其源端口为 520，目的端口则等于该 RIP 请求报文所使用的源端口。

- Unsolicited RIP Response messages (sent on a routine basis and not in response to a request) are sent with both the source and destination ports set to 520.

  主动发送的 RIP 响应报文（定期发送，而非响应某个请求）的源端口和目的端口均设为 520。

### RIP-2 Message Format / RIP-2 报文格式

The basic message format for RIP-2 is also pretty much the same as it was for RIP-1, with the Version field set to 2 in order to clearly identify the message as being RIP-2. Table 38-3 and Figure 38-6 illustrate the RIP-2 message format. The real differences are in the individual RIP entries, as you can see in Table 38-4.

RIP-2 的基本报文格式也与 RIP-1 大致相同，只是将 Version（版本）字段设为 2，以明确标识该报文为 RIP-2 报文。表 38-3 和图 38-6 展示了 RIP-2 报文格式。真正的差异在于各个 RIP 条目本身，如表 38-4 所示。

![Table 38-3](images/table_38_3.png)

![Table 38-4](images/table_38_4.png)

As you can see, the unused fields allow the new RIP-2 features to be implemented without changing the basic structure of the RIP entry format. This allows RIP-1 and RIP-2 messages and devices to coexist in the same network. An RIP-2 device can handle both RIP-1 and RIP-2 messages, and will look at the version number to see which version the message is. An RIP-1 device should handle both RIP-2 and RIP-1 messages the same way, simply ignoring the extra RIP-2 fields it doesn’t understand.

可以看到，这些原本未使用的字段使得 RIP-2 能够在不改变 RIP 条目基本结构的情况下实现新特性。这使得 RIP-1 和 RIP-2 的报文与设备能够在同一个网络中共存。RIP-2 设备可以同时处理 RIP-1 和 RIP-2 报文，并通过查看版本号来识别报文所属版本；而 RIP-1 设备则应当以相同的方式处理 RIP-2 和 RIP-1 报文，只需忽略它无法理解的额外 RIP-2 字段即可。

> **NOTE** If authentication is used, one of the RTEs contains authentication information, thus limiting the message to 24 “real” RTEs.
>
> **注意：** 如果启用了认证，其中一个 RTE 将用于承载认证信息，因此该报文最多只能包含 24 个“真正的”RTE。

![Figure 38-6: RIP-2 message format — The RIP entries of RIP-1 are called Route Table Entries (RTEs) in RIP-2; the message format can contain up to 25. The format of RTE 1 is shown here with each of its subfields (the others are summarized to save space). / 图 38-6：RIP-2 报文格式——RIP-1 中的 RIP 条目在 RIP-2 中称为路由表条目（RTE）；该报文格式最多可包含 25 个 RTE。图中展示了 RTE 1 及其各个子字段（其余条目为节省空间而省略）。](images/fig_38_6.png)

### RIPng (RIPv6) Message Format and Features / RIPng（RIPv6）报文格式与特性

The future of TCP/IP is IPv6, which makes some very important changes to IP, especially with regard to addressing. Since IPv6 addresses are different than IPv4 addresses, everything that works with IP addresses must change to function under IPv6. This includes routing protocols, which exchange addressing information.

TCP/IP 的未来是 IPv6，它对 IP 做出了非常重要的修改，尤其是在寻址方面。由于 IPv6 地址与 IPv4 地址不同，所有涉及 IP 地址的协议和组件都必须进行调整才能在 IPv6 下正常运行，这其中也包括负责交换地址信息的路由协议。

To ensure a future for the RIP, a new IPv6-compatible version had to be developed. This new version was published in 1997 in RFC 2080, *RIPng for IPv6*, where the *ng* stands for *next generation* (IPv6 is also sometimes called IP next generation).

为了确保 RIP 的未来发展，必须开发一个兼容 IPv6 的新版本。这一新版本于 1997 年发布在 RFC 2080《RIPng for IPv6》中，其中的 *ng* 代表“下一代”（next generation，IPv6 有时也被称为下一代 IP）。

RIPng, which is also occasionally seen as RIPv6 for obvious reasons, was designed to be as similar as possible to the current version of RIP for IPv4, which is RIP-2. In fact, RFC 2080 describes RIPng as the minimum change possible to RIP to allow it to work on IPv6. Despite this effort, it was not possible to define RIPng as just a new version of the older RIP, as RIP-2 was defined. RIPng is a new protocol, which was necessary because of the significance of the changes between IPv4 and IPv6—especially the change from 32-bit to 128-bit addresses in IPv6, which necessitated a new message format.

出于显而易见的原因，RIPng 有时也被称为 RIPv6。它的设计目标是尽可能与当前用于 IPv4 的 RIP 版本（即 RIP-2）保持相似。事实上，RFC 2080 将 RIPng 描述为使 RIP 能够在 IPv6 上运行的“最小可能改动”。尽管如此，还是无法像定义 RIP-2 那样仅将 RIPng 定义为旧版 RIP 的一个新版本。RIPng 是一个全新的协议，这是由 IPv4 和 IPv6 之间的重大差异决定的——尤其是 IPv6 将地址长度从 32 位扩展到 128 位，从而必须采用新的报文格式。

### RIPng Version-Specific Features / RIPng 版本特有特性

Even though RIPng is a new protocol, a specific effort was made to make RIPng like its predecessors. Its basic operation is almost entirely the same, and it uses the same overall algorithm and operation, as you saw earlier in this chapter. RIPng also does not introduce any specific new features compared to RIP-2, except those needed to implement RIP on IPv6.

尽管 RIPng 是一个新协议，但在设计时还是特意让它尽可能贴近其前身。它的基本运行方式几乎完全相同，使用的总体算法和操作流程也与本章前面所看到的一样。与 RIP-2 相比，RIPng 除了为在 IPv6 上实现 RIP 所必需的调整外，也没有引入任何特定的新特性。

RIPng maintains most of the enhancements introduced in RIP-2; some are implemented as they were in RIP-2, while others appear in a modified form. Here’s specifically how the five extensions in RIP-2 are implemented in RIPng:

RIPng 保留了 RIP-2 中引入的大多数增强功能；其中一些沿用了与 RIP-2 相同的实现方式，另一些则以修改后的形式出现。以下是 RIP-2 中的五项扩展在 RIPng 中的具体实现方式：

**Classless Addressing Support and Subnet Mask Specification** In IPv6, all addresses are classless and specified using an address and a prefix length, instead of a subnet mask. Thus, a field for the prefix length is provided for each entry instead of a subnet mask field.

**支持无类寻址与子网掩码指定** 在 IPv6 中，所有地址都是无类的，并且使用地址加前缀长度（prefix length）而非子网掩码来指定。因此，每个条目中都提供了前缀长度字段，以取代子网掩码字段。

**Next Hop Specification** This feature is maintained in RIPng, but implemented differently. Due to the large size of IPv6 addresses, if you include a Next Hop field in the format of RIPng, the RTEs would almost double the size of every entry. Since Next Hop is an optional feature, this would be wasteful. Instead, when a Next Hop is needed, it is specified in a separate routing entry.

**下一跳指定** RIPng 保留了这一特性，但实现方式有所不同。由于 IPv6 地址长度较大，如果在 RIPng 的条目格式中包含 Next Hop 字段，每个 RTE 的体积几乎会翻倍。鉴于 Next Hop 是一个可选特性，这样做会造成浪费。取而代之的做法是：当需要指定下一跳时，使用一个单独的路由条目来说明。

**Authentication** RIPng does not include its own authentication mechanism. It is assumed that if authentication and/or encryption are needed, they will be provided using the standard IPsec features, which are defined for IPv6 at the IP layer. This is more efficient than having individual protocols like RIPng perform authentication.

**认证** RIPng 本身不包含认证机制。设计假定，如果需要认证和/或加密，将由 IPv6 在 IP 层定义的标准 IPsec 特性来提供。这比让 RIPng 等各个独立协议各自执行认证要更加高效。

**Route Tag** This field is implemented in the same way as it is in RIP-2.

**路由标记** 该字段的实现方式与 RIP-2 中相同。

**Use of Multicasting** RIPng uses multicasts for transmissions, specifically the reserved IPv6 multicast address FF02::9.

**使用多播** RIPng 使用多播进行传输，具体使用的是保留的 IPv6 多播地址 FF02::9。

### RIPng Messaging / RIPng 报文传输

There are two basic RIPng message types, RIP Request and RIP Response, which are exchanged using the UDP as with RIP-1 and RIP-2. Since RIPng is a new protocol, it cannot use the same UDP reserved port number 520, which is used for RIP-1/RIP-2. Instead, RIPng uses well-known port number 521. The semantics for the use of this port are the same as those used for port 520 in RIP-1 and RIP-2. For convenience, here are the rules again:

RIPng 有两种基本报文类型——RIP 请求和 RIP 响应，它们与 RIP-1 和 RIP-2 一样通过 UDP 进行交换。由于 RIPng 是一个新协议，它不能使用 RIP-1/RIP-2 所占用的 UDP 保留端口号 520，而是使用熟知端口号 521。该端口的使用语义与 RIP-1 和 RIP-2 中端口 520 的语义相同。为了方便起见，此处再次列出相关规则：

- RIP Request messages are sent to UDP destination port 521. They may have a source port of 521 or may use an ephemeral port number.

  RIP 请求报文被发送到 UDP 目的端口 521。其源端口可以是 521，也可以使用临时端口号。

- RIP Response messages sent in reply to an RIP Request message are sent with a source port of 521 and a destination port equal to whatever source port the RIP Request message used.

  作为对 RIP 请求报文的回复而发送的 RIP 响应报文，其源端口为 521，目的端口则等于该 RIP 请求报文所使用的源端口。

- Unsolicited RIP Response messages (sent on a routine basis and not in response to a request) are sent with both the source and destination ports set to 521.

  主动发送的 RIP 响应报文（定期发送，而非响应某个请求）的源端口和目的端口均设为 521。

### RIPng Message Format / RIPng 报文格式

The message format for RIPng is similar to that of RIP-1 and RIP-2, except for the format of the RTEs. It is shown in Table 38-5 and illustrated in Figure 38-7.

除 RTE 的格式外，RIPng 的报文格式与 RIP-1 和 RIP-2 相似。其格式见表 38-5，图示见图 38-7。

![Table 38-5](images/table_38_5.png)

![Table 38-6](images/table_38_6.png)

![Figure 38-7: RIPng message format — RIPng retains the use of RTEs from RIP-2, but their format has been changed to accommodate the much larger IPv6 address size. The limit of 25 entries per message has also been eliminated. / 图 38-7：RIPng 报文格式——RIPng 沿用了 RIP-2 中的 RTE，但其格式已作更改以适应大得多的 IPv6 地址长度。此外，每条报文最多 25 个条目的限制也已被取消。](images/fig_38_7.png)

The maximum number of RTEs in RIPng is not restricted to 25 as it is in RIP-1 and RIP-2. It is limited only by the maximum transmission unit (MTU) of the network over which the message is being sent.

RIPng 中 RTE 的最大数量不像 RIP-1 和 RIP-2 那样限制为 25 个，而是仅受报文所经网络的最大传输单元（MTU）的限制。

> **KEY CONCEPT** RIPng is the version of RIP that was developed for use on IPv6 internetworks. It is technically a distinct protocol from RIP-1 and RIP-2, but is very similar to both. It retains the enhancements to RIP made in RIP-2, making changes to these features and to the RIP message format wherever needed for compatibility with IPv6.
>
> **核心概念：** RIPng 是为在 IPv6 互联网络上使用而开发的 RIP 版本。从技术上讲，它是一个独立于 RIP-1 和 RIP-2 的协议，但与二者非常相似。它保留了 RIP-2 对 RIP 所做的各项增强，并在需要兼容 IPv6 的地方对这些特性和 RIP 报文格式进行了相应调整。

When a Next Hop field needs to be specified, a special RTE is included, as I mentioned earlier. This RTE is included before all the RTEs to which it applies. It has the same basic structure as shown for regular RTEs in Table 38-6, with the IPv6 Prefix subfield containing the next hop address, the Route Tag and Prefix Len fields set to 0, and the Metric field set to 255 (0xFF).

正如我前面提到的，当需要指定下一跳字段时，报文中会包含一个特殊的 RTE。该 RTE 位于所有适用它的 RTE 之前。其基本结构与表 38-6 中所示的常规 RTE 相同，但 IPv6 Prefix（IPv6 前缀）子字段包含的是下一跳地址，Route Tag（路由标记）和 Prefix Len（前缀长度）字段均设为 0，Metric（度量值）字段设为 255（0xFF）。

# Chapter 39: Open Shortest Path First (OSPF) / 第 39 章：开放最短路径优先（OSPF）

Interior routing protocols using a distance-vector routing algorithm, such as the Routing Information Protocol (RIP) we explored last chapter, have a long history and work well in a small group of routers. However, they also have some serious limitations in both scalability and performance that make them poorly suited to larger autonomous systems (ASes) or those with specific performance issues. Many organizations that start out using RIP quickly find that its restrictions and issues make it less than ideal.

使用距离矢量路由算法的内部路由协议（例如我们在上一章探讨的路由信息协议 RIP）历史悠久，在规模较小的路由器组中表现良好。然而，它们在可扩展性和性能方面也存在一些严重局限，因此不太适合规模较大的自治系统（AS）或具有特定性能要求的自治系统。许多最初采用 RIP 的组织很快就会发现，它的限制与问题使其并不理想。

To solve this problem, a new routing protocol was developed in the late 1980s. This protocol, called Open Shortest Path First (OSPF), uses the more capable (and more complex) link-state or shortest-path first routing algorithm. It fixes many of the issues with RIP and allows routes to be selected dynamically based on the current state of the network, not just a static picture of how routers are connected. It also has numerous advanced features, including support for a hierarchical topology and automatic load sharing among routes. On the downside, it is a complicated protocol, which means it is often not used unless it is really needed. This makes it the complement of RIP and is the reason they both have a place in the spectrum of TCP/IP routing protocols.

为了解决这一问题，20 世纪 80 年代末开发了一种新的路由协议。该协议称为开放最短路径优先（Open Shortest Path First，简称 OSPF），它使用功能更强（也更复杂）的链路状态路由算法或最短路径优先路由算法。它修复了 RIP 的许多问题，并允许根据网络的当前状态动态选择路由，而不仅仅依据路由器连接方式的静态视图。它还具备许多高级特性，包括支持分层拓扑以及在多条路由之间自动进行负载分担。缺点在于它是一种复杂的协议，这意味着除非确实需要，否则人们通常不会使用它。这使它成为 RIP 的互补协议，也是两者在 TCP/IP 路由协议谱系中各自占有一席之地的原因。

In this chapter, I provide a condensed explanation of the concepts and operation behind OSPF. As usual, I begin with an overview of the protocol, discussing how it was developed, its versions, and the standards that define them. I describe the concepts behind OSPF, including basic topology and the link-state database. I then discuss the more complex optional hierarchical topology of routers and the roles routers play when this topology is used. I briefly explain the method used for determining routes in OSPF, and the general operation and messaging used in the protocol, including a description of the five OSPF message types. I conclude with descriptions of the formats used for OSPF messages.

在本章中，我将对 OSPF 背后的概念和运行机制进行简明扼要的阐述。与往常一样，我先对该协议作一概述，讨论它的发展历程、各个版本以及定义这些版本的标准。接着，我将介绍 OSPF 背后的概念，包括基本拓扑和链路状态数据库。然后，我将讨论更加复杂的可选路由器分层拓扑，以及使用该拓扑时各路由器所扮演的角色。我还会简要解释 OSPF 中用于确定路由的方法，以及该协议的常规运行机制和消息传递方式，其中包括对五种 OSPF 消息类型的说明。最后，我将介绍 OSPF 消息所使用的格式。

> **NOTE:** The difficult thing about networking is that so many protocols and technologies are so involved that each deserves its own book. This is certainly the case with OSPF itself, which is sufficiently complex that the RFC defining OSPF version 2 is more than 240 pages long! Thus, this chapter, despite being fairly comprehensive, is only a high-level description of OSPF.
>
> **注意：** 网络技术的难点在于，许多协议和技术都十分复杂，每一种都足以单独成书。OSPF 本身正是如此——它非常复杂，以至于定义 OSPF 第 2 版的 RFC 文档长达 240 多页！因此，尽管本章内容相当全面，但仍只是对 OSPF 的高层概述。

## OSPF Overview / OSPF 概述

In the early days of TCP/IP, RIP became the standard protocol for routing within an autonomous system (AS), almost by default. RIP had two big things going for it: It was simple and easy to use, and it was included in the popular Berkeley Standard Distribution (BSD) of UNIX starting in 1982. Most organizations using TCP/IP started out with relatively small networks and were able to use RIP with some degree of success.

在 TCP/IP 的早期阶段，RIP 几乎自然而然地成为了自治系统（AS）内部路由的标准协议。RIP 有两大优势：简单易用，并且自 1982 年起便被包含在广受欢迎的伯克利标准发行版（BSD）UNIX 中。大多数使用 TCP/IP 的组织最初的网络规模都相对较小，因此能够较成功地使用 RIP。

However, as I discussed in Chapter 38, that protocol has some serious technical issues, and they are exacerbated when RIP is used on a larger AS. Many of RIP’s problems are due to it being a distance-vector protocol, because the algorithm itself simply limits the ability of RIP to choose the best route and adapt to changing network conditions. Other problems with RIP were based on its implementation, such as the selection of a cost value of 16 for infinity, which makes it impossible to use RIP in a situation where more than 15 hops might occur between devices. Problems such as the lack of classless addressing support were addressed in version 2 of RIP, but the basic difficulties with the protocol as a whole persist.

然而，正如我在第 38 章中所讨论的，该协议存在一些严重的技术问题，而当 RIP 用于规模更大的 AS 时，这些问题会更加突出。RIP 的许多问题源于它是一种距离矢量协议，因为该算法本身就限制了 RIP 选择最佳路由以及适应不断变化的网络状况的能力。RIP 的其他问题则源于其实现方式，例如将开销值 16 选作无穷大，这使得在设备之间可能超过 15 跳的情况下无法使用 RIP。诸如缺乏无类别寻址支持等问题已在 RIP 第 2 版中得到解决，但该协议作为一个整体的基本难题依然存在。

### Development and Standardization of OSPF / OSPF 的发展与标准化

The Internet Engineering Task Force (IETF) recognized that RIP by itself simply would not meet the needs of all ASes on the Internet. It formed a working group in 1988 to develop a new routing protocol based on the more capable link-state algorithm, also called shortest path first (SPF). Research into this type of protocol had already begun as early as the 1970s, with some of it conducted on the ARPAnet, the predecessor of the Internet, upon which much of TCP/IP was developed.

互联网工程任务组（IETF）认识到，仅靠 RIP 根本无法满足互联网上所有 AS 的需求。于是，IETF 于 1988 年成立了一个工作组，基于功能更强大的链路状态算法（也称为最短路径优先算法，即 SPF）开发一种新的路由协议。对这类协议的研究早在 20 世纪 70 年代就已开始，其中部分研究是在互联网的前身 ARPAnet 上进行的，而 TCP/IP 的很大一部分内容也正是在 ARPAnet 上发展起来的。

This new protocol’s name conveys two of its most important characteristics. The first word refers to the fact that the protocol, like all TCP/IP standards, was developed using the open and public RFC process, so it is not proprietary, and no license is required to use it. The SPF portion of the name refers to the type of algorithm it uses, which is designed to allow routers to dynamically determine the shortest path between any two networks.

这个新协议的名称传达了它的两个最重要特性。第一个词表明，与所有 TCP/IP 标准一样，该协议是通过开放、公开的 RFC 流程开发的，因此它并非专有协议，使用时也无需许可证。名称中的 SPF 部分则指它所采用的算法类型，该算法旨在使路由器能够动态地确定任意两个网络之间的最短路径。

The first version of OSPF was described in RFC 1131, which was published in October 1989. This was quickly replaced by OSPF version 2 in July 1991, which is described in RFC 1247. Since then, there have been several revisions to the OSPF version 2 standard, in RFCs 1583, 2178, and 2328, with the last of these now the current standard. OSPF version 2 is the only version in use today, so it is usually what is meant when people (including myself) refer to OSPF.

OSPF 的第一个版本描述于 1989 年 10 月发布的 RFC 1131 中。它很快在 1991 年 7 月被 RFC 1247 中描述的 OSPF 第 2 版取代。此后，OSPF 第 2 版标准又经过了多次修订，先后发布为 RFC 1583、RFC 2178 和 RFC 2328，其中最后一个是目前现行的标准。OSPF 第 2 版是当今唯一在使用的版本，因此人们（包括我自己）提到 OSPF 时，通常指的就是这个版本。

### Overview of OSPF Operation / OSPF 运行概述

The fundamental concept behind OSPF is a data structure called the link-state database (LSDB). Each router in an AS maintains a copy of this database, which contains information in the form of a directed graph that describes the current state of the AS. Each link to a network or another router is represented by an entry in the database, and each has an associated cost (or metric). The metric can be made to include many different aspects of route performance, not just a simple hop count, as is used in RIP.

OSPF 背后的基本概念是一种称为链路状态数据库（link-state database，简称 LSDB）的数据结构。AS 中的每台路由器都维护一份该数据库的副本，它以有向图的形式保存描述 AS 当前状态的信息。每一条通往网络或其他路由器的链路都在数据库中用一个条目来表示，且每个条目都有一个关联的开销（cost，或度量值 metric）。该度量值可以综合考虑路由性能的许多不同方面，而不像 RIP 那样只使用简单的跳数。

Information about the AS moves around the AS in the form of link-state advertisements (LSAs), which are messages that let each router tell the others what it currently knows about the state of the AS. Over time, the information that each router has about the AS converges with that of the others, and they all have the same data. When changes occur to the internetwork, routers send updates to ensure that all the routers are kept up-to-date.

关于 AS 的信息以链路状态通告（link-state advertisement，简称 LSA）的形式在 AS 内传播；LSA 是一种消息，使每台路由器能够告知其他路由器自己目前所了解的 AS 状态。随着时间的推移，每台路由器所掌握的 AS 信息会与其他路由器趋于一致（即收敛），最终大家都拥有相同的数据。当互连网络发生变化时，路由器会发送更新消息，以确保所有路由器都能保持最新状态。

To determine actual routes, each router uses its LSDB to construct a shortest-path tree. This tree shows the links from the router to each other router and network and allows the lowest-cost route to any location to be determined. As new information about the state of the internetwork arrives, this tree can be recalculated, so the best route is dynamically adjusted based on network conditions. When more than one route with an equal cost exists, traffic can be shared among the routes.

为了确定实际的路由，每台路由器都会利用其 LSDB 构建一棵最短路径树（shortest-path tree）。这棵树展示了从该路由器到其他每台路由器和每个网络的链路，从而能够确定通往任意位置的最低开销路由。当有关互连网络状态的新信息到达时，可以重新计算这棵树，因此最佳路由会根据网络状况进行动态调整。当存在多条开销相等的路由时，流量还可以在这些路由之间分担。

### OSPF Features and Drawbacks / OSPF 的特性与缺点

In addition to the obvious benefits of the link-state algorithm, OSPF includes several other features of value, especially to larger organizations. It supports authentication for security and all three major types of IP addressing (classful, subnetted classful, and classless). For very large ASes, OSPF also allows routers to be grouped and arranged into a hierarchical topology. This allows for better organization and improved performance through reduced LSA traffic.

除了链路状态算法带来的显而易见的好处之外，OSPF 还包含若干其他极具价值的特性，对大型组织而言尤为如此。它支持用于安全保障的认证机制，以及全部三种主要的 IP 寻址类型（有类别寻址、划分子网的有类别寻址和无类别寻址）。对于非常庞大的 AS，OSPF 还允许将路由器分组并组织为分层拓扑结构。这不仅便于更清晰地组织网络，还能通过减少 LSA 流量来提升性能。

Naturally, the superior functionality and many features of OSPF do not come without a cost. In this case, the primary cost is that of complexity. Where RIP is a simple and easy-to-use protocol, OSPF requires more work and more expertise to properly configure and maintain. This means that even though OSPF is widely considered better than RIP, technically, it’s not for everyone. The obvious role for OSPF is as a routing protocol for larger or higher-performance ASes, leaving RIP to cover the smaller and simpler internetworks.

当然，OSPF 强大的功能和丰富的特性并非没有代价。在这里，主要的代价就是复杂性。RIP 是一种简单易用的协议，而 OSPF 则需要更多的工作量和更强的专业知识才能正确配置与维护。这意味着，尽管在技术上 OSPF 被广泛认为优于 RIP，但它并不适合所有人。OSPF 的明显定位是作为大型或高性能 AS 的路由协议，而规模较小、结构较简单的互连网络则仍交由 RIP 来覆盖。

> **KEY CONCEPT:** Open Shortest Path First (OSPF) was developed in the late 1980s to provide a more capable interior routing protocol for larger or more complex ASes that were not being served well by RIP. It uses the dynamic shortest path first, or link-state, routing algorithm, with each router maintaining a database containing information about the state and topology of the internetwork. As changes to the internetwork occur, routers send out updated state information, which allows each router to dynamically calculate the best route to any network at any point in time. OSPF is a complement to RIP in that RIP is simple but limited, whereas OSPF is more capable but more complicated.
>
> **核心概念：** 开放最短路径优先（OSPF）开发于 20 世纪 80 年代末，旨在为 RIP 难以胜任的大型或复杂 AS 提供一种能力更强的内部路由协议。它采用动态最短路径优先（即链路状态）路由算法，由每台路由器维护一个包含互连网络状态和拓扑信息的数据库。当互连网络发生变化时，路由器会发送更新后的状态信息，使每台路由器能够在任意时刻动态计算出通往任意网络的最佳路由。OSPF 是 RIP 的互补协议：RIP 简单但功能受限，而 OSPF 功能更强但更为复杂。

## OSPF Basic Topology and the Link-State Database (LSDB) / OSPF 基本拓扑与链路状态数据库（LSDB）

OSPF is designed to facilitate routing in both smaller and larger ASes. To this end, the protocol supports two topologies. When there is only a small number of routers, the entire AS is managed as a single entity. This doesn’t have a specific name, but I call it *OSPF basic topology* to convey the simple nature of the topology and to contrast it with the hierarchical topology you will explore in the next section.

OSPF 的设计宗旨是同时便利小型和大型 AS 中的路由。为此，该协议支持两种拓扑结构。当路由器数量较少时，整个 AS 作为一个单一实体进行管理。这种拓扑并没有特定名称，但我将其称为 *OSPF 基本拓扑（OSPF basic topology）*，以传达该拓扑的简单特性，并与下一节将要探讨的分层拓扑形成对比。

When OSPF basic topology is used, all the routers in the AS function as peers. Each router communicates routing information with each other one, and each maintains a copy of the key OSPF data structure: the LSDB, which is essentially a computerized representation of the topology of the AS. It is the method by which routers see the state of the links in the AS—thus the name *link-state database* (and for that matter, the name of the entire class of link-state algorithms of which OSPF is a part).

使用 OSPF 基本拓扑时，AS 中的所有路由器都作为对等体（peer）运行。每台路由器都与其他每台路由器交换路由信息，并各自维护一份关键 OSPF 数据结构的副本，即 LSDB。LSDB 本质上是 AS 拓扑的计算机化表示，它是路由器查看 AS 内各条链路状态的方式——*链路状态数据库*的名称由此而来（同样，OSPF 所属的整个链路状态算法类别也因此得名）。

The LSDB is a bit hard to visualize, but is best viewed as a set of data that is equivalent to a graphical picture that shows the topology of an AS. In such a diagram, we typically show routers and networks as nodes, and connections between routers and networks as lines that connect them. The OSPF LSDB takes that information and puts it into a table to allow a router to maintain a virtual picture of all the connections between routers and networks in the AS.

LSDB 有点难以直观想象，最好把它看作一组等价于 AS 拓扑图的数据。在这样的拓扑图中，我们通常将路由器和网络表示为节点，将路由器与网络之间的连接表示为连线。OSPF LSDB 将这些信息整理到一张表中，使路由器能够维护一张关于 AS 内所有路由器与网络之间连接的虚拟全景图。

The LSDB therefore indicates which routers can directly reach which other routers and which networks each router can reach. Furthermore, it stores for each of these links a cost to reach the network. This cost is an arbitrary metric that can be set up based on any criteria important to the administrator. OSPF is not restricted to the overly simple hop-count metric used in RIP.

因此，LSDB 指明了哪些路由器可以直接到达哪些其他路由器，以及每台路由器可以到达哪些网络。此外，它还为每条链路存储了到达该网络的开销。这一开销是一个可以由管理员根据任何重要标准来设置的任意度量值，OSPF 并不局限于 RIP 中使用的过于简单的跳数度量。

### OSPF Basic Topology / OSPF 基本拓扑

For example, let’s consider the same AS that you looked at in the examination of the RIP route determination algorithm in Chapter 38. This internetwork has four individual networks, connected as follows:

例如，我们来考虑与第 38 章考察 RIP 路由确定算法时相同的那个 AS。这个互连网络包含四个独立的网络，连接关系如下：

- Router RA connects Network N1 to Network N2.

  路由器 RA 连接网络 N1 与网络 N2。

- Routers RB and RC connect Network N2 to Network N3.

  路由器 RB 和 RC 连接网络 N2 与网络 N3。

- Router RD connects Network N3 to Network N4.

  路由器 RD 连接网络 N3 与网络 N4。

To make this example more interesting, I added a direct link between Routers RB and RC.

为了让这个示例更有意思，我在路由器 RB 和 RC 之间增加了一条直连链路。

The resulting AS is shown in Figure 39-1. Table 39-1 shows what the LSDB for this AS might look like.

由此得到的 AS 如图 39-1 所示。表 39-1 展示了该 AS 的 LSDB 可能呈现的样子。

![Figure 39-1: Sample OSPF AS This is the same AS that you looked at in RIP (as shown in Figure 38-1 in Chapter 38), but with the addition of a link between the two Routers RB and RC. / 图 39-1：OSPF 示例自治系统。这与你在 RIP 中看到的自治系统（第 38 章的图 38-1）相同，但在路由器 RB 与 RC 之间增加了一条链路。](images/fig_39_1.png)

![Table 39-1](images/table_39_1.png)

In practice, each of the bullets (•) in Table 39-1 would be replaced by a metric value indicating the cost to send a datagram from the particular router to another router or network. Note that the chart is symmetric, because if Router RB can reach Router RC, Router RC can reach Router RB. However, the costs do not have to be symmetric. It is possible for Router RB to have a metric that is higher for it to send to Router RC than for Router RC to send to Router RB.

在实际应用中，表 39-1 中的每一个圆点（•）都会被替换为表示开销的度量值，指明从特定路由器向另一台路由器或网络发送数据报的代价。请注意，这张表在结构上是对称的，因为如果路由器 RB 可以到达路由器 RC，那么路由器 RC 也可以到达路由器 RB。不过，开销本身并不一定需要对称：路由器 RB 向路由器 RC 发送数据的度量值，完全可以高于路由器 RC 向路由器 RB 发送数据的度量值。

Note too that there is no cost to reach a router from a network. This ensures that only one cost is applied for a router to send to another router over a network. The cost is to reach the network from the router. This makes sense, since each router is a member of the network on which it is connected.

还要注意，从网络到达路由器是没有开销的。这确保了一台路由器经由某个网络向另一台路由器发送数据时，只会计算一次开销，即从路由器到达该网络的开销。这很合理，因为每台路由器都是其所连接网络的成员。

### LSDB Information Storage and Propagation / LSDB 信息存储与传播

An important thing to remember about the LSDB is that even though each router maintains it, the database isn’t constructed from the perspective of the individual router. A router’s LSDB represents the topology of the entire AS, including links between routers that may be rather distant from it. So, for example, Router RA would keep the entire database in its storage area, including information about Router RC and Router RD, to which it does not connect directly.

关于 LSDB 需要牢记的一点是：尽管它由每台路由器各自维护，但该数据库并非从单个路由器的视角构建的。路由器的 LSDB 表示的是整个 AS 的拓扑，其中包括可能与它相距甚远的路由器之间的链路。例如，路由器 RA 会在其存储空间中保存完整的数据库，其中包含它并未直接相连的路由器 RC 和路由器 RD 的信息。

Since in the basic topology, all the routers are peers and maintain information for the entire AS, in theory, they should have the exact same LSDB contents. When a router is first turned on, it may have different LSDB information than its neighbors, but this will be corrected through the exchange of update messages containing LSAs. Eventually, all routers should converge to the same information. You will see how this works in the section about OSPF messaging later in this chapter.

因为在基本拓扑中，所有路由器都是对等体，并维护整个 AS 的信息，所以从理论上讲，它们的 LSDB 内容应当完全相同。当一台路由器刚开机时，它拥有的 LSDB 信息可能与邻居不同，但这一点会通过交换包含 LSA 的更新消息得到修正。最终，所有路由器都会收敛到相同的信息。你将在本章后面的 OSPF 消息传递一节中看到这一过程是如何运作的。

OSPF, as an interior routing protocol, is used only within the AS. In most cases, the AS will be connected to other ASes through one or more of its routers. The routers that connect the AS to other ASes are often called *boundary routers*. These devices will use OSPF to communicate within the AS, and an exterior routing protocol (typically BGP) to talk to routers outside the AS. The word *boundary* in its name refers to the fact that these devices are usually located on the periphery of the AS.

作为内部路由协议，OSPF 仅在 AS 内部使用。在大多数情况下，AS 会通过一台或多台路由器连接到其他 AS。将本 AS 连接到其他 AS 的路由器通常称为*边界路由器（boundary router）*。这些设备在 AS 内部使用 OSPF 进行通信，而在与 AS 外部的路由器通信时则使用外部路由协议（通常是 BGP）。其名称中的*边界*一词，指的是这些设备通常位于 AS 的外围边缘。

> **KEY CONCEPT:** In basic OSPF topology, each of the routers running OSPF is considered a peer of the others. Each maintains a link-state database (LSDB) that contains information about the topology of the entire AS. Each link between a router and network or between two routers is represented by an entry in the LSDB that indicates the cost to send data over the link. The LSDB is updated regularly through the exchange of OSPF link-state advertisements (LSAs).
>
> **核心概念：** 在 OSPF 基本拓扑中，运行 OSPF 的每台路由器都被视为其他路由器的对等体。每台路由器都维护一个链路状态数据库（LSDB），其中包含整个 AS 的拓扑信息。路由器与网络之间或两台路由器之间的每条链路，都在 LSDB 中由一个条目表示，指明通过该链路发送数据的开销。LSDB 通过交换 OSPF 链路状态通告（LSA）定期更新。

## OSPF Hierarchical Topology / OSPF 分层拓扑

When the number of routers in an AS is relatively small, using the previously described basic topology works well. Each router maintains a common picture of the network topology in the form of an identical LSDB. The routers communicate as peers using LSAs. While changes in the AS may cause a router to temporarily have different information than its peers, routine exchanges of data will keep all the LSDBs synchronized and up-to-date, and not that much information needs to be sent around because the AS is small.

当 AS 中的路由器数量相对较少时，使用前面介绍的基本拓扑效果很好。每台路由器都以相同 LSDB 的形式维护一份共同的网络拓扑视图。路由器作为对等体使用 LSA 进行通信。尽管 AS 中的变化可能会导致某台路由器暂时持有与对等体不同的信息，但常规的数据交换会使所有 LSDB 保持同步并处于最新状态，而且由于 AS 规模很小，需要四处发送的信息量也不大。

This simpler topology does scale reasonably well, and it can support many smaller and even moderate-sized ASes. However, as the number of routers increases, the amount of communication required to update LSDBs increases as well. In a very large internetwork with dozens or even hundreds of routers, having all the routers be OSPF peers using the basic topology can result in performance degradation. This problem occurs due to the amount of routing information that needs to be passed around and to the need for each router to maintain a large LSDB containing every router and network in the entire AS.

这种较简单的拓扑确实具有相当不错的可扩展性，能够支持许多小型乃至中型 AS。然而，随着路由器数量的增加，更新 LSDB 所需的通信量也会随之增长。在拥有数十台甚至数百台路由器的超大型互连网络中，如果让所有路由器都使用基本拓扑作为 OSPF 对等体，就会导致性能下降。这一问题既源于需要传递的路由信息量过于庞大，也源于每台路由器都必须维护一个包含整个 AS 内每一台路由器和每一个网络的大型 LSDB。

### OSPF Areas / OSPF 区域

To provide better support for these larger internetworks, OSPF supports the use of a more advanced, hierarchical topology. In this technique, the AS is no longer considered a single, flat structure of interconnected routers all of which are peers. Instead, a two-level hierarchical topology is constructed. The AS is divided into constructs called *areas*, each of which contains a number of contiguous routers and networks. These areas are numbered and managed independently by the routers within them, so each area is almost as if it were an AS unto itself. The areas are interconnected so that routing information can be shared among areas across the entire AS.

为了更好地支持这些大型互连网络，OSPF 支持使用更高级的分层拓扑。在这种技术中，AS 不再被视为所有路由器互为对等体的单一扁平结构，而是构建为两级分层拓扑。AS 被划分为若干称为*区域（area）*的逻辑单元，每个区域包含一组相连的路由器和网络。这些区域被分别编号，并由其内部的路由器独立管理，因此每个区域几乎就像是自成一体的一个小型 AS。各区域之间相互连接，以便路由信息能够在整个 AS 的不同区域之间共享。

The easiest way to understand this hierarchical topology is to consider each area like a sub-AS within the AS as a whole. The routers within any area maintain an LSDB that contains information about the routers and networks within that area. Routers within more than one area maintain LSDBs about each area that they are a part of, and they also link the areas together to share routing information between them.

理解这种分层拓扑最简单的方法，是将每个区域看作整个 AS 内部的一个子 AS。任意区域内的路由器只维护包含该区域内路由器和网络信息的 LSDB。同时属于多个区域的路由器，则会为它所在的每个区域分别维护一份 LSDB，并将这些区域连接起来以在它们之间共享路由信息。

> **KEY CONCEPT:** To allow for better control and management over larger internetworks, OSPF allows a large AS to be structured into a hierarchical form. Contiguous routers and networks are grouped into areas that connect together using a logical backbone. These areas act as the equivalent of smaller ASes within the larger AS, yielding the same benefits of localized control and traffic management that ASes provide for a large internetwork between organizations.
>
> **核心概念：** 为了对大型互连网络实现更好的控制与管理，OSPF 允许将大型 AS 组织为分层结构。相连的路由器和网络被分组为多个区域，并通过一个逻辑骨干相互连接。这些区域相当于大 AS 内部的小 AS，能够带来与组织间大型互连网络中 AS 所提供的相同的本地化控制和流量管理优势。

### Router Roles in OSPF Hierarchical Topology / OSPF 分层拓扑中的路由器角色

The topology just described is hierarchical because the routers in the AS are no longer all peers in a single group. The two-level hierarchy consists of the lower level, which contains individual areas, and the higher level that connects them together, which is called the *backbone* and is designated as *Area 0*. The routers play different roles, depending on where they are located and how they are connected.

刚才描述的拓扑之所以是分层的，是因为 AS 中的路由器不再全部作为对等体处于同一个组中。这种两级层次结构包括：包含各个独立区域的底层，以及将各区域连接在一起的高层——后者称为*骨干（backbone）*，并被指定为 *Area 0*。路由器会根据所处位置和连接方式的不同而扮演不同的角色。

There are three different labels applied to routers in this configuration:

在这种配置中，路由器会被赋予以下三种不同的标签：

- **Internal Routers:** These are routers that are connected only to other routers or networks within a single area. They maintain an LSDB for only that area and have no knowledge of the topology of other areas.

  **内部路由器（Internal Routers）：** 仅连接到单个区域内的其他路由器或网络的路由器。它们只维护该区域的 LSDB，对其他区域的拓扑一无所知。

- **Area Border Routers:** These are routers that connect to routers or networks in more than one area. They maintain an LSDB for each area of which they are a part. They also participate in the backbone.

  **区域边界路由器（Area Border Routers，简称 ABR）：** 连接到多个区域中的路由器或网络的路由器。它们为自己所属的每个区域分别维护一份 LSDB，同时也参与骨干区域的运行。

- **Backbone Routers:** These are routers that are a part of the OSPF backbone. By definition, these include all area border routers, since those routers pass routing information between areas. However, a backbone router may also be a router that connects only to other backbone (or area border) routers and is therefore not part of any area (other than Area 0).

  **骨干路由器（Backbone Routers）：** 作为 OSPF 骨干一部分的路由器。按照定义，这包括所有区域边界路由器，因为这些路由器负责在区域之间传递路由信息。不过，骨干路由器也可以是仅连接到其他骨干路由器（或区域边界路由器）、因而不属于任何其他区域（除 Area 0 外）的路由器。

To summarize, an area border router is also always a backbone router, but a backbone router is not necessarily an area border router.

总而言之，区域边界路由器始终同时也是骨干路由器，但骨干路由器并不一定是区域边界路由器。

> **NOTE:** The classifications that I just mentioned are independent of the designation of a router as being a boundary router, as described in the previous section. A boundary router is one that talks to routers or networks outside the AS. A boundary router will also often be an area border router or a backbone router, but this is not necessarily the case. A boundary router could be an internal router in one area.
>
> **注意：** 上述分类与上一节中将路由器指定为“边界路由器（boundary router）”的说法是彼此独立的。边界路由器是指与 AS 外部的路由器或网络通信的路由器。边界路由器通常也同时是区域边界路由器或骨干路由器，但这并非必然——它也可以是某个区域内的内部路由器。

The point of all this is the same as the point of using AS architecture in the first place. The topology of each area matters only to the devices in that area. This means that changes in that topology need to be propagated only within the area. It also means that internal routers within Area 1 don’t need to know about anything that goes on within Area 2 and don’t need to maintain information about any area other than their own. Only the backbone routers (which include at least one area border router within each area) need to know the details of the entire AS. These backbone routers condense information about the areas so that only a summary of each area’s topology needs to be advertised on the backbone.

这一切的意义，与当初采用 AS 架构的意义如出一辙：每个区域的拓扑只对该区域内的设备重要。这意味着，该拓扑中的变化只需要在该区域内部传播。这也意味着，Area 1 中的内部路由器不需要了解 Area 2 中发生的任何事情，也不需要维护除自身所在区域以外的任何区域的信息。只有骨干路由器（其中包括每个区域内至少一台区域边界路由器）才需要了解整个 AS 的情况。这些骨干路由器会对各区域的信息进行精简汇总，因此只需在骨干上通告每个区域拓扑的摘要信息即可。

Routing in a hierarchical topology AS is performed in one of two ways, depending on the location of the devices:

在采用分层拓扑的 AS 中，路由根据设备的位置采用以下两种方式之一进行：

- If the source and destination are in the same area, routing occurs only over networks and routers in that area.

  如果源和目的位于同一区域内，则路由仅通过该区域内的网络和路由器进行。

- If the source and destination are in different areas, the datagram is routed from the source to an area border router in the source’s area, over the backbone to an area border router in the destination’s area, and then finally delivered to the destination.

  如果源和目的位于不同区域，则数据报会从源路由到源所在区域的一台区域边界路由器，经由骨干转发到目的所在区域的一台区域边界路由器，最后投递至目的地。

Again, this is analogous to how routing works between ASes in the big-picture internetwork.

这同样与宏观互连网络中各个 AS 之间的路由工作方式相似。

Let’s take an example to help make things more concrete. We can use the AS in the preceding example. This AS is really small enough that it’s unlikely we would use hierarchical topology, but it will suffice for sake of illustration. Let’s divide this AS into two areas, as follows (see Figure 39-2):

让我们举一个例子来使这些概念更具体。我们可以沿用前面示例中的 AS。这个 AS 其实很小，不太可能真正使用分层拓扑，但用来作演示已经足够了。让我们将该 AS 划分为两个区域，如下所示（见图 39-2）：

- Area 1 contains Network N1, Router RA, Network N2, Router RB, and Router RC.

  Area 1 包含网络 N1、路由器 RA、网络 N2、路由器 RB 和路由器 RC。

- Area 2 contains Router RB, Router RC, Network N3, Router RD, and Network N4.

  Area 2 包含路由器 RB、路由器 RC、网络 N3、路由器 RD 和网络 N4。

![Figure 39-2: Sample OSPF hierarchical topology AS This is the same AS you saw in Figure 39-1, but it’s arranged into OSPF hierarchical topology. The AS has been split evenly into Area 1 and Area 2. Area 0 contains Routers RB and RC, which are area border routers for both Area 1 and Area 2 in this very simple example. / 图 39-2：OSPF 分层拓扑示例自治系统。这与图 39-1 中的自治系统相同，但排列成了 OSPF 分层拓扑。该 AS 被均等地划分为 Area 1 和 Area 2。在这个非常简单的示例中，Area 0 包含路由器 RB 和 RC，它们同时担任 Area 1 和 Area 2 的区域边界路由器。](images/fig_39_2.png)

In this example, Router RA and Router RD are internal routers. Router RB and Router RC are area border routers that make up the backbone (Area 0) of the internetwork. Routers RA, RB, and RC will maintain an LSDB describing Area 1, while Routers RB, RC, and RD will maintain an LSDB describing Area 2. Routers RB and RC maintain a separate LSDB for the backbone. There is no backbone router other than the area border routers RB and RC. However, suppose we had a Router RE that had only direct connections to Routers RB and RC. This would be a backbone router only.

在这个示例中，路由器 RA 和路由器 RD 是内部路由器；路由器 RB 和路由器 RC 是构成互连网络骨干（Area 0）的区域边界路由器。路由器 RA、RB 和 RC 将维护一份描述 Area 1 的 LSDB，而路由器 RB、RC 和 RD 将维护一份描述 Area 2 的 LSDB。路由器 RB 和 RC 还会为骨干维护一份独立的 LSDB。除了区域边界路由器 RB 和 RC 之外，没有其他骨干路由器。不过，假设还有一台路由器 RE，它仅与路由器 RB 和 RC 直接相连，那么它就只是一台纯骨干路由器。

This example has illustrated the chief drawback to hierarchical topology mentioned earlier in this chapter: complexity. For large ASes, however, it has significant advantages over making every router a peer. At the same time, the conceptual complexity is made worse by the need for very careful design, especially of the backbone. If the hierarchy is not set up properly, a single failure of a link between routers could disrupt the backbone and isolate one or more of the areas (including all the devices on all networks within the area!).

这个示例也展示了本章前面提到的分层拓扑的主要缺点：复杂性。然而，对于大型 AS 而言，与让每台路由器都互为对等体相比，分层拓扑具有显著优势。与此同时，概念上的复杂性还因需要极其谨慎的设计（尤其是骨干的设计）而进一步加剧。如果层次结构设置不当，路由器之间的单条链路故障就可能中断骨干，并将一个或多个区域（包括区域内所有网络上的全部设备！）孤立出来。

## OSPF Route Determination Using SPF Trees / 使用 SPF 树进行 OSPF 路由确定

The key data structure maintained by each router in an OSPF AS is the LSDB, which contains a representation of the topology of either the entire AS (in the basic topology) or a single area (in the hierarchical topology). As you have seen, each router in the AS or area has the same LSDB, so it represents a neutral view of the connections between routers and networks.

OSPF AS 中每台路由器维护的关键数据结构是 LSDB，它包含整个 AS（在基本拓扑中）或单个区域（在分层拓扑中）的拓扑表示。正如你所看到的，AS 或区域内的每台路由器都拥有相同的 LSDB，因此它呈现的是路由器与网络之间连接关系的中立视图。

### The SPF Tree / SPF 树

Each router needs to participate in keeping the LSDB up-to-date, but it also has its own concerns. It needs to be able to determine what routes it should use for datagrams it receives from its connected networks—this is, after all, the entire point of a routing protocol. To find the best route, it must determine the shortest path between itself and each router or network in the AS or area. For this, it needs not a neutral view of the internetwork but a view of it from its own perspective.

每台路由器都需要参与保持 LSDB 的更新，但它也有自身需要关心的事情：它必须能够确定对于从所连接网络收到的数据报应该使用哪些路由——毕竟，这正是路由协议的全部意义所在。为了找到最佳路由，它必须确定自身与 AS 或区域内每台路由器或每个网络之间的最短路径。为此，它需要的不是互连网络的中立视图，而是从自身视角出发的视图。

The router creates this perspective by taking the information in the LSDB and transforming it into an *SPF tree*. The term *tree* refers to a data structure with a root that has branches coming out that go to other nodes, which also have branches. The structure as a whole looks like an upside-down tree. In this case, the SPF tree shows the topology information of the AS or area with the router that constructs the tree at the top. Each directly connected router or network is one step down in the tree; each router or network connected to these first-level routers or networks is then connected, and so on, until the entire AS or area has been represented.

路由器通过提取 LSDB 中的信息并将其转换为一棵 *SPF 树*来创建这一视角。所谓*树*，是指一种具有根结点并向外伸出分支连接其他节点（这些节点也带有分支）的数据结构；整体结构看起来像一棵倒置的树。在这里，SPF 树以构建该树的路由器位于顶端，展示 AS 或区域的拓扑信息。每个直接相连的路由器或网络位于树中往下一层的位置；与这些第一层路由器或网络相连的每个路由器或网络再继续向下连接，依此类推，直到表示出整个 AS 或区域。

Again, the router doesn’t really make the tree; it is just an algorithmic calculation performed by the computer within the router. Once this is done, however, this logical construct can be used to calculate the cost for that router to reach any router or network in the AS (or area). In some cases, there may be more than one way to reach a router or network, so the tree is constructed to show only the shortest (lowest-cost) path to the network.

同样，路由器并不是真的画出了一棵树；这只是路由器内部计算机执行的一项算法计算。不过，一旦计算完成，就可以利用这一逻辑结构来计算该路由器到达 AS（或区域）内任何路由器或网络的开销。在某些情况下，到达某台路由器或某个网络可能存在不止一条路径，因此构建这棵树时只保留通往该网络的最短（最低开销）路径。

Each router is responsible only for sending a datagram on the next leg of its journey, and not for what happens to the journey as a whole. After the SPF tree is created, the router will create a routing table with an entry for each network, showing the cost to reach it, and also the next-hop router to use to reach it.

每台路由器只负责将数据报发送到其旅程的下一段，而不必关心整个旅程后续会发生什么。在创建 SPF 树之后，路由器会生成一张路由表，为每个网络建立一个条目，列出到达该网络的开销以及要使用的下一跳路由器。

The SPF tree is created dynamically based on the current state of the LSDB. If the LSDB ever changes, the SPF tree and the routing information are recalculated.

SPF 树是根据 LSDB 的当前状态动态创建的。只要 LSDB 发生变化，就会重新计算 SPF 树和路由信息。

> **KEY CONCEPT:** To determine what routes it should use to reach networks in its AS, a router generates a shortest-path first tree (SPF tree) from its LSDB. This tree contains the same basic information as the LSDB, but presents it from the point of view of the router doing the calculation, so that router can see the costs of various paths to different networks.
>
> **核心概念：** 为了确定到达 AS 内各网络所应使用的路由，路由器会从其 LSDB 生成一棵最短路径优先树（SPF 树）。这棵树包含与 LSDB 相同的基本信息，但以执行计算的路由器为视角进行呈现，使该路由器能够看清通往不同网络的各种路径的开销。

### OSPF Route Determination / OSPF 路由确定

I can almost see your eyes glazing over, so let’s go back to the example we have been using in this chapter. Let’s assume that we are looking at the AS as a whole in basic topology, for simplicity. Table 39-2 repeats the LSDB for this AS shown earlier in Table 39-1, but I have taken the liberty of replacing the bullets with cost metrics; these are shown in Figure 39-3 as well. Again, remember that there is no cost to reach a router from a network, so those links have a nonzero cost only going from the router to the network.

我几乎都能想象你看得眼神发直了，所以让我们回到本章一直使用的那个示例。为了简化起见，假设我们从整体上以基本拓扑来查看这个 AS。表 39-2 重复了前面表 39-1 中展示的该 AS 的 LSDB，不过我擅自将圆点替换为了开销度量值；这些度量值也显示在图 39-3 中。请再次记住，从网络到达路由器没有开销，因此这些链路只有在从路由器指向网络的方向上才具有非零开销。

![Table 39-2](images/table_39_2.png)

![Figure 39-3: Sample OSPF AS with Costs This is the same sample AS that is shown in Figure 39-1, but with costs assigned to each of the links between routers and networks. Costs between routers and networks are applied only in the direction from the router to the network. / 图 39-3：带开销的 OSPF 示例自治系统。这与图 39-1 所示的示例自治系统相同，但为路由器与网络之间的每条链路分配了开销。路由器与网络之间的开销仅在从路由器到网络的方向上计入。](images/fig_39_3.png)

Now let’s construct the SPF tree for RC. We can do this in iterations, as follows (see Figure 39-4).

现在让我们为 RC 构建 SPF 树。我们可以按以下迭代步骤完成（见图 39-4）。

![Figure 39-4: OSPF route determination using the SPF algorithm This diagram shows graphically how a router, in this case Router RC, determines the best path to various networks. The arrows here represent not the transfer of data, but rather the examination of various links from a router to other routers or networks. In panel 1, Router RC examines its LSDB and determines the cost for each of its directly linked devices. In panel 2, the second level of the SPF tree is constructed by adding to those numbers the costs of all routers/networks that connect to the routers/networks found in panel 1. (The black arrows represent looking back in the direction we came from in the prior step, which we don’t pursue.) In panel 3 the process continues, resulting in the determination of a cost of 5 for Router RC to reach Network N1 and 10 to reach Network N4. / 图 39-4：使用 SPF 算法进行 OSPF 路由确定。该图直观地展示了一台路由器（本例中为路由器 RC）如何确定通往各个网络的最佳路径。图中的箭头并不表示数据传输，而是表示从某台路由器出发检查通往其他路由器或网络的各条链路。在图 1 中，路由器 RC 检查其 LSDB，并确定每台直连设备的开销。在图 2 中，通过将图 1 中所找到路由器/网络相连的所有路由器/网络的开销加到这些数值上，构建出 SPF 树的第二层。（黑色箭头表示回溯到上一步来时的方向，我们不会继续追踪。）在图 3 中，这一过程继续进行，最终确定路由器 RC 到达网络 N1 的开销为 5，到达网络 N4 的开销为 10。](images/fig_39_4.png)

**First Level** / **第一层**

To construct the first level of the tree, we look for all devices that Router RC can reach directly. We find the following:

为了构建树的第一层，我们查找路由器 RC 可以直接到达的所有设备，结果如下：

- Router RB, with a cost of 5

  路由器 RB，开销为 5

- Network N2, with a cost of 3

  网络 N2，开销为 3

- Network N3, with a cost of 6

  网络 N3，开销为 6

**Second Level** / **第二层**

To construct the second level, we look for all devices that the devices on the first level can reach directly. We then add the cost to reach each device on the first level to the cost of each device at the second level.

为了构建第二层，我们查找第一层中的设备可以直接到达的所有设备，然后将到达第一层每个设备的开销与到达第二层每个设备的开销相加。

RB: Router RB has a cost of 5 and can reach the following:

RB：路由器 RB 的开销为 5，可以到达以下对象：

- Router RC, with a cost of 5, total cost of 10

  路由器 RC，开销为 5，总开销为 10

- Network N2, with a cost of 4, total cost of 9

  网络 N2，开销为 4，总开销为 9

- Network N3, with a cost of 5, total cost of 10

  网络 N3，开销为 5，总开销为 10

N2: Network N2 has a cost of 3 and can reach the following:

N2：网络 N2 的开销为 3，可以到达以下对象：

- Router RA, with a cost of 0, total cost of 3

  路由器 RA，开销为 0，总开销为 3

- Router RB, with a cost of 0, total cost of 3

  路由器 RB，开销为 0，总开销为 3

- Router RC, with a cost of 0, total cost of 3

  路由器 RC，开销为 0，总开销为 3

N3: Network N3 has a cost of 6 and can reach the following:

N3：网络 N3 的开销为 6，可以到达以下对象：

- Router RB, with a cost of 0, total cost of 6

  路由器 RB，开销为 0，总开销为 6

- Router RC, with a cost of 0, total cost of 6

  路由器 RC，开销为 0，总开销为 6

- Router RD, with a cost of 0, total cost of 6

  路由器 RD，开销为 0，总开销为 6

You probably can see immediately that we ended up with a number of different paths to the same devices or networks, some of which make no sense. For example, we don’t really care about any path that goes to Router RC, since we are Router RC! Similarly, we can weed out certain paths immediately because we already have a shorter path to them. Taking a path through Router RB to Network N3 with a cost of 10 makes no sense when we can go directly at the first level for a cost of 6. So, after separating out the chaff, we end up with the following wheat at the second level:

你可能立刻就会发现，我们得到了多条通往相同设备或网络的不同路径，其中有些路径毫无意义。例如，我们根本不关心任何通往路由器 RC 的路径，因为我们自己就是路由器 RC！同样，我们也可以立即剔除某些路径，因为我们已经拥有通往它们的更短路径。既然我们在第一层就能以 6 的开销直接到达网络 N3，那么绕经路由器 RB 以 10 的开销到达网络 N3 就毫无意义。因此，去粗取精之后，我们在第二层得到了以下有效结果：

- Network N2 to Router RA, with a cost of 3

  网络 N2 到路由器 RA，开销为 3

- Network N3 to Router RD, with a cost of 6

  网络 N3 到路由器 RD，开销为 6

**Third Level** / **第三层**

We continue the process by looking for devices that connect to the weeded-out devices that we found on the second level (this time I am only showing the meaningful ones):

我们继续这一过程，查找连接到第二层筛选后所得设备的其他设备（这一次我只展示有意义的结果）：

- RA: Router RA connects to Network N1, with a cost of 2, total cost of 5.

  RA：路由器 RA 连接到网络 N1，开销为 2，总开销为 5。

- RD: Router RD connects to Network N4, with a cost of 4, total cost of 10.

  RD：路由器 RD 连接到网络 N4，开销为 4，总开销为 10。

In this simple example, we only need three levels to construct the tree for Router RC. (We would need more for Router RA or RD.) The final results would be the tree shown in Figure 39-5 and the routing information for RC to the four networks that is shown in Table 39-3.

在这个简单的示例中，我们只需要三层即可为路由器 RC 构建出完整的 SPF 树（对于路由器 RA 或 RD，则需要更多层）。最终结果就是图 39-5 所示的树，以及表 39-3 所示的 RC 通往四个网络的路由信息。

![Figure 39-5: OSPF calculated SPF tree This is a graphical representation of the SPF tree calculated in Figure 39-4, showing only the final results of the calculation process. / 图 39-5：OSPF 计算得出的 SPF 树。这是图 39-4 中计算所得 SPF 树的图形化表示，仅展示计算过程的最终结果。](images/fig_39_5.png)

![Table 39-3](images/table_39_3.png)

This is what you would expect in this very simple example. Note that there are no specific entries for other routers, since they are the means to the end of reaching networks. However, if one of the other routers were a boundary router that connected the AS to the outside world, there would be entries for the networks to which the boundary router connected, so Router RC knew to send traffic for those networks to that boundary router.

这正是在如此简单的示例中你会预期到的结果。请注意，表中没有针对其他路由器的专门条目，因为路由器只是到达网络的手段。不过，如果其中某台其他路由器是连接 AS 与外部世界的边界路由器，那么表中就会包含该边界路由器所连接网络的条目，以便路由器 RC 知道将发往那些网络的流量转发给该边界路由器。

## OSPF General Operation / OSPF 常规运行

As a routing protocol, the main job of OSPF is to facilitate the exchange of routing information between routers. Each router in an OSPF AS that runs OSPF software is responsible for various tasks, such as setting timers to control certain activities that must occur on a regular basis, and the maintenance of important data structures, such as the LSDB. Most important, each OSPF router must both generate and respond to OSPF messages. It is this messaging system that allows important routing information to be shared within an AS or area, which makes it crucial to understanding how OSPF works. So it’s worth starting a discussion of OSPF operation by taking a look at the message types and how they are used.

作为一种路由协议，OSPF 的主要任务是便利路由器之间交换路由信息。OSPF AS 中每台运行 OSPF 软件的路由器都负责多项任务，例如设置定时器以控制必须定期执行的某些活动，以及维护诸如 LSDB 之类的重要数据结构。最重要的是，每台 OSPF 路由器都必须既能够生成 OSPF 消息，又能够响应 OSPF 消息。正是这一消息传递系统使得重要的路由信息能够在 AS 或区域内部共享，因此它对于理解 OSPF 的工作原理至关重要。所以，从查看消息类型及其用途开始讨论 OSPF 的运行机制是十分值得的。

### OSPF Message Types / OSPF 消息类型

Unlike RIP, OSPF does not send its information using the User Datagram Protocol (UDP). Instead, OSPF forms IP datagrams directly, packaging them using protocol number 89 for the Internet Protocol (IP) Protocol field. OSPF defines five different message types, for various types of communication:

与 RIP 不同，OSPF 并不使用用户数据报协议（UDP）来发送信息。相反，OSPF 直接封装成 IP 数据报，并将互联网协议（IP）首部中的协议（Protocol）字段设置为协议号 89。OSPF 定义了五种不同的消息类型，用于各种类型的通信：

- **Hello:** As the name suggests, these messages are used as a form of greeting to allow a router to discover other adjacent routers on its local links and networks. The messages establish relationships between neighboring devices (called *adjacencies*) and communicate key parameters about how OSPF is to be used in the AS or area.

  **Hello 消息：** 顾名思义，这类消息用作一种问候方式，使路由器能够在其本地链路和网络上发现其他相邻路由器。这些消息用于在相邻设备之间建立关系（称为*邻接关系*，adjacency），并传达有关如何在 AS 或区域内使用 OSPF 的关键参数。

- **Database Description:** These messages contain descriptions of the topology of the AS or area; that is, they convey the contents of the LSDB for the AS or area from one router to another. Communicating a large LSDB may require several messages to be sent; this is done by designating the sending device as a master device and sending messages in sequence, with the slave (recipient of the LSDB information) responding with acknowledgments.

  **Database Description（数据库描述）消息：** 这类消息包含 AS 或区域拓扑的描述信息；也就是说，它们将 AS 或区域的 LSDB 内容从一台路由器传递给另一台路由器。传递一个大型 LSDB 可能需要发送多条消息；具体做法是将发送设备指定为主设备（master），按顺序发送消息，而从设备（slave，即 LSDB 信息的接收方）则返回确认。

- **Link State Request:** These messages are used by one router to request updated information about a portion of the LSDB from another router. The message specifies the link(s) about which the requesting device wants more current information.

  **Link State Request（链路状态请求）消息：** 一台路由器使用这类消息向另一台路由器请求 LSDB 中某一部分的更新信息。该消息会指明请求设备希望获取最新信息的链路。

- **Link State Update:** These messages contain updated information about the state of certain links on the LSDB. They are sent in response to a Link State Request message, and they are also broadcast or multicast by routers on a regular basis. Their contents are used to update the information in the LSDBs of routers that receive them.

  **Link State Update（链路状态更新）消息：** 这类消息包含 LSDB 中某些链路状态的更新信息。它们不仅作为对 Link State Request 消息的响应而发送，也会由路由器定期进行广播或多播。其内容用于更新接收路由器的 LSDB 中的信息。

- **Link State Acknowledgment:** These messages provide reliability to the link-state exchange process by explicitly acknowledging receipt of a Link State Update message.

  **Link State Acknowledgment（链路状态确认）消息：** 这类消息通过显式确认已收到 Link State Update 消息，为链路状态交换过程提供可靠性。

### OSPF Messaging / OSPF 消息传递

The use of these messages is approximately as follows. When a router first starts up it will send out a Hello message to see if any neighboring routers are around running OSPF, and it will also send them out periodically to discover any new neighbors that may show up. When an adjacency is set up with a new router, Database Description messages will then be sent to initialize the router’s LSDB.

这些消息的使用过程大致如下：当一台路由器首次启动时，它会发送一条 Hello 消息，以查看周围是否有正在运行 OSPF 的相邻路由器；此外，它还会定期发送 Hello 消息，以发现可能新出现的邻居。当与新路由器建立起邻接关系后，双方就会发送 Database Description 消息来初始化该路由器的 LSDB。

Routers that have been initialized enter a steady state mode. They will each routinely flood their local networks with Link State Update messages, advertising the state of their links. They will also send out updates when they detect a change in topology that needs to be communicated. They will receive Link State Update messages sent by other devices, and respond with Link State Acknowledgments accordingly. Routers may also request updates using Link State Request messages.

完成初始化的路由器随即进入稳态模式。它们各自会定期向本地网络洪泛 Link State Update 消息，通告自身链路的状态；当检测到需要传达的拓扑变化时，它们也会发出更新。同时，它们会接收其他设备发来的 Link State Update 消息，并相应地回复 Link State Acknowledgment 消息。路由器也可以使用 Link State Request 消息主动请求更新。

When the hierarchical topology is used, internal routers maintain a single LSDB and perform messaging only within an area. Area border routers have multiple LSDBs and perform messaging in more than one area. They, along with any other OSPF backbone routers, also exchange messaging information on the backbone, including summarized link-state information for the areas they border.

在使用分层拓扑时，内部路由器只维护一份 LSDB，且仅在单个区域内进行消息通信。区域边界路由器拥有多份 LSDB，并在多个区域内执行消息通信。它们还会与任何其他 OSPF 骨干路由器一起在骨干上交换消息，其中包括它们所连接边界区域的汇总链路状态信息。

Again, all of this is highly simplified; the OSPF standard contains pages and pages of detailed rules and procedures governing the exact timing for sending and receiving messages.

再次说明，以上所有内容都是高度简化的；OSPF 标准包含长篇累牍的详细规则与流程，用以规范发送和接收消息的确切时机。

> **KEY CONCEPT:** The operation of OSPF involves five message types. Hello messages establish contact between routers. Database Description messages initialize a router’s LSDB. Routine LSDB updates are sent using Link State Update messages, which are acknowledged using Link State Acknowledgments. A device may also request a specific update using a Link State Request message.
>
> **核心概念：** OSPF 的运行涉及五种消息类型。Hello 消息用于建立路由器之间的联系；Database Description 消息用于初始化路由器的 LSDB；常规的 LSDB 更新通过 Link State Update 消息发送，并通过 Link State Acknowledgment 消息进行确认；设备也可以使用 Link State Request 消息请求特定的更新。

### OSPF Message Authentication / OSPF 消息认证

The OSPF standard specifies that all OSPF messages are authenticated for security. This is a bit misleading, however, since one of the authentication methods supported is *null authentication*, meaning no authentication is used. More security is provided by using the optional *simple password authentication* method, and the most security is available through the use of *cryptographic authentication*. These methods are described in Appendix D of RFC 2328.

OSPF 标准规定，为了安全起见，所有 OSPF 消息都要经过认证。不过，这一说法有点容易让人误解，因为其支持的认证方法之一是*空认证（null authentication）*，意即不使用任何认证。使用可选的*简单口令认证（simple password authentication）*方法可以提供更高的安全性，而*加密认证（cryptographic authentication）*则能提供最高级别的安全性。这些方法在 RFC 2328 的附录 D 中有详细说明。

> **NOTE:** The Hello messages used in OSPF are also sometimes called the *Hello Protocol*. This is especially poor terminology, because there is an actual routing protocol called the *HELLO Protocol*. The two protocols are not related. However, I suspect that the OSPF Hello messages may have been so named because they serve a similar purpose to the messages used in the independent HELLO Protocol.
>
> **注意：** OSPF 中使用的 Hello 消息有时也被称为 *Hello 协议（Hello Protocol）*。这个术语用得非常糟糕，因为实际上确实存在一种名为 *HELLO 协议（HELLO Protocol）*的路由协议。这两个协议毫无关系。不过我猜测，OSPF 的 Hello 消息之所以这样命名，可能是因为它的用途与独立的 HELLO 协议中所使用的消息类似。

## OSPF Message Formats / OSPF 消息格式

As explained in the previous section, OSPF uses five different types of messages to communicate both link-state and general information between routers within an AS or area. To help illustrate how the OSPF messages are used, it’s worth taking a look at the format of each of these messages.

如上一节所述，OSPF 使用五种不同类型的消息在 AS 或区域内的路由器之间传达链路状态信息和常规信息。为了更直观地说明 OSPF 消息的使用方式，有必要看一看每一种消息的格式。

### OSPF Common Header Format / OSPF 通用首部格式

Naturally, each type of OSPF message includes a slightly different set of information; otherwise, there wouldn’t be different message types. However, all message types share a similar message structure, beginning with a shared 24-byte header. This common header allows certain standard information to be conveyed in a consistent manner, such as the number of the version of OSPF that generated the message. It also allows a device receiving an OSPF message to quickly determine which type of message it has received, so it knows whether or not it needs to bother examining the rest of the message. Table 39-4 and Figure 39-6 show the common OSPF header format.

自然，每种类型的 OSPF 消息都包含略有不同的信息集合，否则也就不会有不同的消息类型了。不过，所有消息类型都共享相似的消息结构，都以一个公共的 24 字节首部开头。这一通用首部能够以一致的方式传达某些标准信息，例如生成该消息的 OSPF 版本号。它还使接收 OSPF 消息的设备能够迅速判断收到的是哪种类型的消息，从而知道自己是否需要继续检查消息的其余部分。表 39-4 和图 39-6 展示了 OSPF 通用首部格式。

![Table 39-4](images/table_39_4.png)

![Figure 39-6: OSPF common header format Following this header, the body of the message includes a variable number of fields that depend on the message type. Each of the message formats is described in detail in RFC 2328. Since some are quite long, I will describe their fields only briefly here. / 图 39-6：OSPF 通用首部格式。在此首部之后，消息体包含数量可变的字段，具体取决于消息类型。每种消息格式在 RFC 2328 中都有详细说明。由于其中一些非常长，我在此仅简要介绍它们的字段。](images/fig_39_6.png)

### OSPF Hello Message Format / OSPF Hello 消息格式

Hello messages have a Type value of 1 in the header, and the field structure shown in Table 39-5 and Figure 39-7 in the body of the message.

Hello 消息在首部中的 Type 值为 1，其消息体的字段结构如表 39-5 和图 39-7 所示。

![Table 39-5](images/table_39_5.png)

![Figure 39-7: OSPF Hello message format / 图 39-7：OSPF Hello 消息格式](images/fig_39_7.png)

### OSPF Database Description Message Format / OSPF 数据库描述消息格式

Database Description messages have a Type value of 2 in the header and the body structure depicted in Table 39-6 and Figure 39-8.

Database Description（数据库描述）消息在首部中的 Type 值为 2，其消息体结构如表 39-6 和图 39-8 所示。

![Table 39-6](images/table_39_6.png)

![Table 39-7](images/table_39_7.png)

![Figure 39-8: OSPF Database Description message format / 图 39-8：OSPF 数据库描述消息格式](images/fig_39_8.png)

### OSPF Link State Request Message Format / OSPF 链路状态请求消息格式

Link State Request messages have a Type value of 3 in the header. Following the header comes one or more sets of three fields, each of which identify an LSA for which the router is requesting an update, as shown in Figure 39-9. Each LSA identification has the format described in Table 39-8.

Link State Request（链路状态请求）消息在首部中的 Type 值为 3。紧随首部之后是一组或多组（每组三个）字段，每组都用来标识路由器正在请求更新的一条 LSA，如图 39-9 所示。每个 LSA 标识的格式如表 39-8 所述。

![Table 39-8](images/table_39_8.png)

![Figure 39-9: OSPF Link State Request Message format / 图 39-9：OSPF 链路状态请求消息格式](images/fig_39_9.png)

### OSPF Link State Update Message Format / OSPF 链路状态更新消息格式

Link State Update messages have a Type value of 4 in the header and the fields illustrated in Table 39-9 and Figure 39-10.

Link State Update（链路状态更新）消息在首部中的 Type 值为 4，其字段如表 39-9 和图 39-10 所示。

![Table 39-9](images/table_39_9.png)

![Figure 39-10: OSPF Link State Update message format / 图 39-10：OSPF 链路状态更新消息格式](images/fig_39_10.png)

### OSPF Link State Acknowledgment Message Format / OSPF 链路状态确认消息格式

Link State Acknowledgment messages have a Type value of 5 in the header. They then contain a list of LSA headers corresponding to the LSAs being acknowledged, as shown in Table 39-10 and Figure 39-11.

Link State Acknowledgment（链路状态确认）消息在首部中的 Type 值为 5。其后包含一个 LSA 首部列表，对应于正在被确认的各条 LSA，如表 39-10 和图 39-11 所示。

![Table 39-10](images/table_39_10.png)

![Figure 39-11: OSPF Link State Acknowledgment message format / 图 39-11：OSPF 链路状态确认消息格式](images/fig_39_11.png)

### OSPF Link State Advertisements and the LSA Header Format / OSPF 链路状态通告与 LSA 首部格式

Several of the previous message types include LSAs, which are the fields that actually carry topological information about the LSDB. There are several types of LSAs, which are used to convey information about different types of links. Like the OSPF messages themselves, each LSA has a common header with 20 bytes and then a number of additional fields that describe the link.

前面介绍的若干种消息类型都包含 LSA，它们才是实际携带 LSDB 拓扑信息的字段。LSA 有多种类型，用于传达不同类型链路的信息。与 OSPF 消息本身一样，每条 LSA 都有一个 20 字节的通用首部，随后是描述该链路的若干附加字段。

The LSA header contains sufficient information to identify the link. It uses the subfield structure shown in Table 39-11 and Figure 39-12.

LSA 首部包含足以标识该链路的信息。它采用表 39-11 和图 39-12 所示的子字段结构。

![Table 39-11](images/table_39_11.png)

![Table 39-12](images/table_39_12.png)

![Figure 39-12: OSPF Link State Advertisement header format / 图 39-12：OSPF 链路状态通告首部格式](images/fig_39_12.png)

Following the LSA header comes the body of the LSA. The specific fields in the body depend on the value of the LS Type field (see Table 39-12). Here is a summary:

LSA 首部之后是 LSA 的主体部分。主体中的具体字段取决于 LS Type 字段的值（见表 39-12）。以下是简要汇总：

- For normal links to a router, the LSA includes an identification of the router and the metric to reach it, as well as details about the router such as whether it is a boundary or area border router.

  对于通往路由器的普通链路，LSA 包含该路由器的标识和到达它的度量值，以及关于该路由器的详细信息，例如它是否是边界路由器或区域边界路由器。

- LSAs for networks include a subnet mask and information about other routers on the network.

  用于网络的 LSA 包含子网掩码以及关于该网络上其他路由器的信息。

- Summary LSAs include a metric and a summarized address as well as a subnet mask.

  汇总 LSA（Summary LSA）包含度量值、汇总地址以及子网掩码。

- External LSAs include a number of additional fields that allow the external router to be communicated.

  外部 LSA（External LSA）包含若干附加字段，用于传达外部路由器的信息。

Refer to Appendix A of RFC 2328 if you want all the details about the fields in the LSA body.

如果你想了解有关 LSA 主体中各个字段的全部细节，请参阅 RFC 2328 的附录 A。

# Chapter 40: Border Gateway Protocol (BGP/BGP-4) / 第 40 章：边界网关协议（BGP/BGP-4）

Modern TCP/IP internetworks are composed of autonomous systems (ASes) that are run independently. Each may use an interior routing protocol such as Routing Information Protocol (RIP), Open Shortest Path First (OSPF), Interior Gateway Routing Protocol (IGRP), or Enhanced Interior Gateway Routing Protocol (EIGRP) to select routes between networks within the AS. To form larger internetworks, and especially the “mother of all internetworks,” the Internet, these ASes must be connected together. This requires use of a consistent exterior routing protocol that all ASes can agree upon, and in today’s TCP/IP, that protocol is the Border Gateway Protocol (BGP).

现代 TCP/IP 互联网络由各自独立运行的自治系统（AS）组成。每个自治系统都可以使用内部路由协议，例如路由信息协议（RIP）、开放最短路径优先（OSPF）、内部网关路由协议（IGRP）或增强型内部网关路由协议（EIGRP），来选择 AS 内部各网络之间的路由。为了形成规模更大的互联网络，尤其是“所有互联网络之母”——互联网，必须将这些 AS 连接在一起。这就需要使用一种所有 AS 都认同的一致的外部路由协议，而在当今的 TCP/IP 中，这种协议就是边界网关协议（BGP）。

If you were to ask the average Internet user, or even the typical network administrator, to make a list of the ten most important TCP/IP protocols, BGP probably wouldn’t show up frequently. Routing protocols are worker bees of the TCP/IP protocol suite, and they just are not very exciting. The reality, however, is that BGP is a critically important protocol to the operation of larger internetworks and the Internet itself. It is the glue that binds smaller internetworks (ASes) together, and it ensures that every organization is able to share routing information. It is this function that lets us take disparate networks and internetworks and find efficient routes from any host to any other host, regardless of location.

如果你请普通的互联网用户，甚至是一般的网络管理员列出十个最重要的 TCP/IP 协议，BGP 大概不会经常出现在名单上。路由协议是 TCP/IP 协议族里的“工蜂”，实在算不上多么引人注目。然而，事实是，BGP 对于大型互联网络以及互联网本身的运行至关重要。它是将较小的互联网络（AS）粘合在一起的“胶水”，确保每个组织都能够共享路由信息。正是这一功能，使我们能够将互不相同的网络和互联网络连接起来，并在无论身处何处的任意两台主机之间找到高效的路由。

In this chapter, I describe the characteristics, general operation, and detailed operation of BGP. I start, as usual, with an overview of the protocol and discuss its history, standards, and versions, including a discussion of its key features and characteristics. I then cover basic operational concepts, including topology, the notion of BGP speakers, and neighbor relationships. I discuss BGP traffic types and how policies can be used to control traffic flows on the internetwork. I explain how BGP routers store and advertise routes and how Routing Information Bases function. I describe the basic algorithm used by BGP and how path attributes describe routes. I provide a summary of how the BGP route selection process operates. I then give a general description of BGP’s operation and its high-level use of various messages. Finally, I present a more detailed analysis of the different message types, how they are used, and their format.

在本章中，我将介绍 BGP 的特性、一般运行方式和详细运行机制。与往常一样，我将从协议概述入手，讨论其历史、标准与版本，并探讨其主要功能和特点。接着，我将介绍基本的运行概念，包括拓扑结构、BGP 发言者（BGP speaker）的概念以及邻居关系。随后，我将讨论 BGP 的流量类型，以及如何利用策略来控制互联网络上的流量流向。我将解释 BGP 路由器如何存储和通告路由，以及路由信息库（RIB）如何运作。我还将描述 BGP 所使用的基本算法，以及路径属性如何描述路由，并概述 BGP 路由选择过程的运作方式。之后，我将对 BGP 的运行及各类报文的高层用法进行总体说明。最后，我将对不同报文类型、它们的使用方式及其格式进行更详细的分析。

BGP is another in the rather large group of protocols and technologies that is so complex it would take dozens of chapters to do justice. Therefore, I include here my somewhat standard disclaimer that you will find in this chapter only a relatively high-level look at BGP. You will need to refer to the BGP standards (described in the section on BGP standards and versions) if you need more details.

BGP 也属于那种极其复杂的协议与技术之一，要真正讲透可能需要几十个章节。因此，我在这里照例做一个标准免责声明：本章中你看到的只是对 BGP 相对高层次的介绍。如果需要更多细节，你需要查阅 BGP 标准（见下文关于 BGP 标准与版本的章节）。

> **NOTE:** The current version of BGP is version 4, also called BGP-4. This is the only version widely used today, so unless otherwise indicated, assume that I’m talking about BGP-4 wherever you see BGP.
>
> **注意：** BGP 的当前版本是第 4 版，也称为 BGP-4。这是当今唯一被广泛使用的版本，因此除非另有说明，否则只要看到 BGP，请默认我所讨论的就是 BGP-4。

## BGP Overview / BGP 概述

As I described briefly in the overview of routing protocol concepts in Chapter 37, the way that routers were connected in the early Internet was quite different than it is today. The early Internet had a set of centralized routers functioning as a core AS. These routers used the Gateway-to-Gateway Protocol (GGP) for communication between them within the AS and the aptly named Exterior Gateway Protocol (EGP) to talk to routers outside the core. GGP and EGP are discussed in Chapter 41.

正如我在第 37 章路由协议概念概述中简要介绍过的那样，早期互联网中路由器的连接方式与今天大不相同。早期互联网有一组集中式路由器充当核心 AS。这些路由器在 AS 内部彼此通信时使用网关到网关协议（GGP），在与核心外部的路由器通信时则使用名副其实的外部网关协议（EGP）。GGP 和 EGP 将在第 41 章中讨论。

When the Internet grew and moved to AS architecture, EGP was still able to function as the exterior routing protocol for the Internet. However, as the number of ASes in an internetwork grew, the importance of communication between them grew as well. EGP was functional but had several weaknesses that became more problematic as the Internet expanded. It was necessary to define a new exterior routing protocol that would provide enhanced capabilities for use on the growing Internet.

当互联网不断发展并转向 AS 架构时，EGP 仍能继续作为互联网的外部路由协议发挥作用。然而，随着互联网络中 AS 数量的增加，AS 之间通信的重要性也随之上升。EGP 虽然可用，但存在若干缺陷，且随着互联网的扩张，这些问题变得越来越突出。因此，有必要定义一种新的外部路由协议，为不断成长的互联网提供更强大的能力。

In June 1989, the first version of this new routing protocol was formalized, with the publishing of RFC 1105, “A Border Gateway Protocol (BGP).” This initial version of the BGP standard defined most of the concepts behind the protocol, as well as key fundamentals such as messaging, message formats, and how devices operate in general terms. It established BGP as the Internet’s exterior routing protocol of the future.

1989 年 6 月，随着 RFC 1105《边界网关协议（BGP）》的发布，这种新路由协议的第一个版本正式确立。BGP 标准的这一初始版本定义了该协议背后的大多数概念，以及报文传输、报文格式和设备总体运行方式等关键基础内容。它将 BGP 确立为互联网未来的外部路由协议。

### BGP Versions and Defining Standards / BGP 版本与定义标准

Due to the importance of a protocol that spans the Internet, work continued on BGP for many years after the initial standard was published. The developers of BGP needed to correct problems with the initial protocol, refine BGP’s operation, improve efficiency, and add features. It was also necessary to make adjustments to allow BGP to keep pace with other changes in the TCP/IP protocol suite, such as the invention of classless addressing and routing.

由于一个横跨整个互联网的协议至关重要，在初始标准发布后的许多年里，关于 BGP 的改进工作仍在持续进行。BGP 的开发者需要修正初始协议中的问题、完善 BGP 的运行机制、提高效率并增加新特性。同时，也有必要进行调整，使 BGP 能够跟上 TCP/IP 协议族中的其他变化，例如无类别寻址与无类别路由的发明。

The result of this ongoing work is that BGP has evolved through several versions and standards. These are sometimes called BGP-N, where N is the version number. Table 40-1 shows the history of BGP standards, providing the RFC numbers and names, and a brief summary of the changes made in each version.

这一持续工作的结果是，BGP 历经了多个版本和标准的演进。这些版本有时被称为 BGP-N，其中 N 表示版本号。表 40-1 展示了 BGP 标准的历史，给出了各版本的 RFC 编号、名称以及所做更改的简要总结。

![Table 40-1](images/table_40_1.png)

As you might imagine, changing the version of a protocol like BGP is not an easy undertaking. Any modification of the protocol would require the coordination of many different organizations. The larger the Internet grows, the more difficult this would be. As a result, despite frequent version changes in the early 1990s, BGP-4 remains today the current version of the standard and is the one that is widely used. Unless otherwise specified, any mention of BGP in this book refers to BGP-4.

你可以想象，改变像 BGP 这样的协议版本并非易事。对该协议的任何修改都需要协调众多不同的组织。互联网规模越大，这种协调就越困难。因此，尽管 BGP 在 20 世纪 90 年代初经历了频繁的版本更迭，但 BGP-4 至今仍是当前标准版本，也是被广泛使用的版本。除非另有说明，本书中提及的 BGP 均指 BGP-4。

Supplementing RFC 1771 are three other consecutively numbered RFCs published simultaneously with it, which provide supporting information about BGP’s functions and use, as shown in Table 40-2.

作为对 RFC 1771 的补充，还有另外三个编号连续且同时发布的 RFC，它们提供了关于 BGP 功能与使用的辅助信息，如表 40-2 所示。

![Table 40-2](images/table_40_2.png)

> **KEY CONCEPT:** The exterior routing protocol used in modern TCP/IP internetworks is the Border Gateway Protocol (BGP). Initially developed in the late 1980s as a successor to the Exterior Gateway Protocol (EGP), BGP has been revised many times; the current version is 4, so BGP is also commonly called BGP-4. BGP’s primary function is the exchange of network reachability information between ASes to allow each AS on an internetwork to send messages efficiently to every other one.
>
> **核心概念：** 现代 TCP/IP 互联网络中使用的外部路由协议是边界网关协议（BGP）。BGP 最初于 20 世纪 80 年代末开发，作为外部网关协议（EGP）的继任者，此后经过多次修订；当前版本为第 4 版，因此 BGP 也常被称为 BGP-4。BGP 的主要功能是在 AS 之间交换网络可达性信息，使互联网络中的每个 AS 都能高效地向其他任意 AS 发送报文。

### Overview of BGP Functions and Features / BGP 功能与特性概述

If I were to summarize the job of BGP in one phrase, it would be to exchange network reachability information between ASes and from this information determine routes to networks. In a typical internetwork (and in the Internet), each AS designates one or more routers that run BGP software. BGP routers in each AS are linked to those in one or more other ASes. Each BGP stores information about networks and the routes to them in a set of Routing Information Bases (RIBs). This route information is exchanged between BGP routers and propagated throughout the entire internetwork, allowing each AS to find paths to each other AS, and thereby enabling routing across the entire internetwork.

如果让我用一句话概括 BGP 的工作，那就是在 AS 之间交换网络可达性信息，并据此确定到达各网络的路由。在典型的互联网络（以及互联网）中，每个 AS 会指定一台或多台运行 BGP 软件的路由器。每个 AS 中的 BGP 路由器都与一个或多个其他 AS 中的 BGP 路由器相连。每个 BGP 路由器都将网络及其路由信息存储在一组路由信息库（RIB）中。这些路由信息在 BGP 路由器之间交换并在整个互联网络中传播，从而使每个 AS 都能找到通往其他每个 AS 的路径，进而实现跨越整个互联网络的路由。

BGP supports an arbitrary topology of ASes, meaning that they can be connected in any manner. An AS must have a minimum of one router running BGP, but can have more than one. It is also possible to use BGP to communicate between BGP routers within the same AS.

BGP 支持任意的 AS 拓扑结构，这意味着各 AS 可以按任何方式互联。一个 AS 至少必须有一台运行 BGP 的路由器，但也可以有多台。此外，也可以使用 BGP 在同一 AS 内部的 BGP 路由器之间进行通信。

BGP uses a fairly complex system for route determination. The protocol goes beyond the limited notion of considering only the next hop to a network the way distance-vector algorithms like RIP function. Instead, the BGP router stores more complete information about the path (sequence of ASes) from itself to a network. Special path attributes describe the characteristics of paths and are used in the process of route selection. Because of its storage of path information, BGP is sometimes called a path-vector protocol.

BGP 使用一套相当复杂的系统来确定路由。该协议超越了像 RIP 这类距离矢量算法仅考虑到达网络下一跳的局限观念。相反，BGP 路由器会存储从自身到某个网络的更完整的路径信息（AS 序列）。特殊的路径属性用于描述路径的特征，并在路由选择过程中发挥作用。由于 BGP 存储路径信息，因此它有时也被称为路径矢量协议（path-vector protocol）。

BGP chooses routes using a deterministic algorithm that assesses path attributes and chooses an efficient route, while avoiding router loops and other problem conditions. The selection of routes by a BGP router can also be controlled through a set of BGP policies that specify, for example, whether an AS is willing to carry traffic from other ASes. However, BGP cannot guarantee the most efficient route to any destination, because it cannot know what happens within each AS and therefore what the cost is to traverse each AS.

BGP 使用确定性算法来评估路径属性并选择一条高效的路由，同时避免路由环路和其他异常状况。BGP 路由器对路由的选择还可以通过一组 BGP 策略进行控制，例如指定某个 AS 是否愿意转发来自其他 AS 的流量。不过，BGP 无法保证到达任意目的地的路由都是最高效的，因为它无法得知每个 AS 内部的情况，也就无从知晓穿越每个 AS 的开销。

BGP’s operation is based on the exchange of messages that perform different functions. BGP routers use Open messages to contact neighboring routers and establish BGP sessions. They exchange Update messages to communicate information about reachable networks, sending only partial information as needed. They also use Keepalive and Notification messages to maintain sessions and inform peers of error conditions. The use of these messages is explained thoroughly later in this chapter.

BGP 的运行基于交换执行不同功能的报文。BGP 路由器使用 Open（打开）报文联系相邻路由器并建立 BGP 会话。它们交换 Update（更新）报文来通告可达网络的信息，并且仅按需发送部分信息。此外，它们还使用 Keepalive（保活）报文和 Notification（通知）报文来维持会话并向对等体通报错误状况。这些报文的使用方式将在本章后面详尽说明。

> **KEY CONCEPT:** BGP supports an arbitrary topology of ASes. Each AS using BGP assigns one or more routers to implement the protocol. These devices then exchange messages to establish contact with each other and share information about rates through the internetwork using the Transmission Control Protocol (TCP). BGP employs a sophisticated path vector route calculation algorithm that determines routes from path attributes that describe how different networks can be reached.
>
> **核心概念：** BGP 支持任意的 AS 拓扑结构。每个使用 BGP 的 AS 会指派一台或多台路由器来实现该协议。随后，这些设备使用传输控制协议（TCP）交换报文，以建立彼此联系并共享互联网络中的路由信息（注：原文此处误作 “rates”）。BGP 采用复杂的路径矢量路由计算算法，根据描述各网络可达方式的路径属性来确定路由。

BGP uses the Transmission Control Protocol (TCP) as a reliable transport protocol so that it can take advantage of the many connection setup and maintenance features of that protocol. This also means that BGP doesn’t need to worry about issues such as message sequencing, acknowledgments, or lost transmissions. Since unauthorized BGP messages could wreak havoc with the operation of the Internet, BGP includes an authentication scheme for security.

BGP 使用传输控制协议（TCP）作为可靠传输协议，以便利用 TCP 提供的众多连接建立与维护特性。这也意味着 BGP 无需担心报文排序、确认或传输丢失等问题。由于未经授权的 BGP 报文可能会对互联网的运行造成严重破坏，BGP 还包含了一种用于安全保障的身份验证机制。

> **NOTE:** BGP maintains backward compatibility with the older exterior routing protocol, EGP.
>
> **注意：** BGP 保持了与较旧的外部路由协议 EGP 的向后兼容性。

## BGP Topology / BGP 拓扑

In the preceding section, I boiled down the function of BGP into this summary: the exchange of network reachability information between ASes of routers and networks, and the determination of routes from this information. The actual method that BGP uses to accomplish this, however, is fairly complex.

在上一节中，我将 BGP 的功能浓缩为这样一句话：在由路由器和网络组成的各 AS 之间交换网络可达性信息，并依据这些信息确定路由。然而，BGP 为实现这一目标所采用的实际方法却相当复杂。

One of the most important characteristics of BGP is its flexibility. The protocol can connect together any internetwork of ASes using an arbitrary topology. The only requirement is that each AS have at least one router that is able to run BGP and that this router connect to at least one other AS’s BGP router. Beyond that, “the sky is the limit,” as they say. BGP can handle a set of ASes connected in a full mesh topology (each AS to each other AS), a partial mesh, a chain of ASes linked one to the next, or any other configuration. It also handles changes to topology that may occur over time.

BGP 最重要的特征之一是其灵活性。该协议可以使用任意拓扑结构将任何 AS 互联网络连接到一起。唯一的要求是每个 AS 至少要有一台能够运行 BGP 的路由器，且该路由器至少与另一个 AS 的 BGP 路由器相连。除此之外，正如俗话所说，“海阔凭鱼跃”。BGP 可以处理全网状拓扑（每个 AS 都与其他所有 AS 相连）、部分网状拓扑、首尾相连的链式 AS 拓扑，或任何其他配置。它也能够处理拓扑结构随时间发生的各种变化。

Another important assumption that BGP makes is that it doesn’t know anything about what happens within the AS. This is an important prerequisite to the notion of an AS being autonomous—it has its own internal topology and uses its own choice of routing protocols to determine routes. BGP just takes the information conveyed to it from the AS and shares it with other ASes.

BGP 所做的另一个重要假设是，它对 AS 内部发生的一切一无所知。这是“自治系统之所以自治”的重要前提——每个 AS 都拥有自己的内部拓扑，并自行选择路由协议来确定路由。BGP 只是接收由 AS 传递给它的信息，然后将其与其他 AS 共享。

### BGP Speakers, Router Roles, Neighbors, and Peers / BGP 发言者、路由器角色、邻居与对等体

Creating a BGP internetwork begins with the designation of certain routers in each AS as ones that will run the protocol. In BGP parlance, these are called BGP speakers, since they speak the BGP language. A protocol can reasonably be called a language, but I have not encountered this notion of a speaker in any other protocol, so it’s somewhat interesting terminology.

构建 BGP 互联网络的第一步，是在每个 AS 中指定某些路由器来运行该协议。用 BGP 的行话说，这些路由器被称为 BGP 发言者（BGP speaker），因为它们“说”的是 BGP 语言。将协议称为一种语言固然合理，但我从未在其他任何协议中见过“发言者”这一概念，因此这个术语显得颇为有趣。

An AS can contain many routers that are connected in an arbitrary topology. We can draw a distinction between routers in an AS that are connected only to other routers within the AS versus those that connect to other ASes. Routers in the former group are usually called internal routers, while those in the latter group are called border routers in BGP (as well as similar names in other protocols; for example, in OSPF they are called boundary routers).

一个 AS 可以包含许多按任意拓扑连接的路由器。我们可以将 AS 中的路由器区分为两类：一类仅连接到本 AS 内部的其他路由器，另一类则连接到其他 AS。前一组路由器通常被称为内部路由器（internal router），而后一组在 BGP 中被称为边界路由器（border router，在其他协议中也有类似名称，例如在 OSPF 中被称为 boundary router）。

The notion of a border is the basis for the name of the BGP itself. To actually create the BGP internetwork, the BGP speakers bordering each AS are physically connected to one or more BGP speakers in other ASes, in whatever topology the internetwork designer decrees. When a BGP speaker in one AS is linked to a BGP speaker in another AS, they are deemed neighbors. The direct connection between them allows them to exchange information about the ASes of which they are a part.

“边界”这一概念正是 BGP 名称的由来。为了实际构建 BGP 互联网络，位于每个 AS 边界处的 BGP 发言者会按照互联网络设计者规定的任意拓扑，在物理上连接到其他 AS 中的一个或多个 BGP 发言者。当一个 AS 中的 BGP 发言者与另一个 AS 中的 BGP 发言者相连时，它们就被视为邻居（neighbor）。它们之间的直接连接使其能够交换关于各自所属 AS 的信息。

Most BGP speakers will be connected to more than one other speaker. This provides both greater efficiency in the form of more direct paths to different networks and redundancy to allow the internetwork to cope with either device or connection failures. It is possible (and in many cases, likely) for a BGP speaker to have neighbor relationships with other BGP speakers both within its own AS and outside its AS. A neighbor within the AS is called an internal peer, while a neighbor outside the AS is an external peer. BGP between internal peers is sometimes called Internal BGP (IBGP); use of the protocol between external peers is External BGP (EBGP). The two are similar, but differ in certain areas, especially path attributes and route selection. You can see an example of BGP topology and the designation of internal and external peers in Figure 40-1.

大多数 BGP 发言者都会连接到不止一个其他发言者。这不仅能通过提供通往不同网络的更直接路径来提升效率，还能提供冗余性，使互联网络能够应对设备故障或连接中断。一个 BGP 发言者完全可能（而且在许多情况下很可能）同时与本 AS 内部和外部的其他 BGP 发言者建立邻居关系。位于同一 AS 内的邻居称为内部对等体（internal peer），而位于不同 AS 的邻居称为外部对等体（external peer）。内部对等体之间运行的 BGP 有时被称为内部 BGP（IBGP），而外部对等体之间运行的 BGP 则被称为外部 BGP（EBGP）。两者相似，但在某些方面存在差异，尤其是在路径属性和路由选择方面。图 40-1 展示了 BGP 拓扑以及内部和外部对等体划分的示例。

This diagram is a variation on Figure 37-1 in Chapter 37. It shows the names used by BGP to refer to different types of routers and ASes. Internal routers are shown in faint type, while border routers are in bold type. BGP speakers that communicate within an AS are internal peers, while those that communicate between ASes are external peers. This highly simplified internetwork shows two stub ASes, both of which only connect to the multihomed AS 2. A peer connection between BGP speakers can be either a direct link using some form of layer 2 technology or an indirect link using TCP. This allows the BGP speakers to establish BGP sessions and then exchange routing information, using the messaging system you will see later in this chapter. It also is the means by which actual end-user traffic moves between ASes. External peers are normally connected directly, while internal peers are often linked indirectly.

该图是第 37 章图 37-1 的一个变体。它展示了 BGP 用于指代不同类型路由器和 AS 的名称。内部路由器用细体字表示，而边界路由器用粗体字表示。在 AS 内部通信的 BGP 发言者是内部对等体，在 AS 之间通信的则是外部对等体。这个高度简化的互联网络展示了两个末节 AS（stub AS），它们都只连接到多宿主 AS 2（multihomed AS 2）。BGP 发言者之间的对等连接既可以是采用某种第 2 层技术的直接链路，也可以是使用 TCP 的间接链路。这使得 BGP 发言者能够建立 BGP 会话，随后利用本章后面将介绍的报文系统来交换路由信息。这也是实际终端用户流量在 AS 之间传输的途径。外部对等体通常直接相连，而内部对等体往往间接相连。

You will see in a moment that the method in which ASes are connected has an important impact on the overall function of the internetwork and how traffic is carried on it.

你很快就会看到，AS 的连接方式对整个互联网络的总体功能以及流量如何在其上承载有着重要影响。

![Figure 40-1: Sample BGP topology and designations / 图 40-1：BGP 拓扑与术语示例](images/fig_40_1.png)

> **KEY CONCEPT:** Each router configured to use BGP is called a BGP speaker; these devices exchange route information using the BGP messaging system. Routers that connect only to other routers in the same AS are called internal routers, while those that connect to other ASes are border routers. Neighboring BGP speakers in the same AS are called internal peers, while those in different ASes are external peers.
>
> **核心概念：** 每台配置为使用 BGP 的路由器都称为 BGP 发言者；这些设备使用 BGP 报文系统交换路由信息。仅连接到同一 AS 内其他路由器的路由器称为内部路由器，而连接到其他 AS 的路由器称为边界路由器。同一 AS 内相邻的 BGP 发言者称为内部对等体，而不同 AS 中相邻的 BGP 发言者称为外部对等体。

## BGP AS Types, Traffic Flows, and Routing Policies / BGP AS 类型、流量流向与路由策略

When we connect ASes together to form an internetwork, the paths between AS border routers form the conduit by which messages move from one AS to another. It is very important that the flow of messages between ASes be carefully controlled. Depending on circumstances, we may wish to limit or even prohibit certain types of messages from going to or from a certain AS. These decisions in turn have a direct impact on BGP route determination.

当我们将各 AS 连接在一起形成互联网络时，AS 边界路由器之间的路径就构成了报文从一个 AS 流向另一个 AS 的通道。仔细控制 AS 之间的报文流量非常重要。根据具体情况，我们可能希望限制甚至禁止某些类型的报文流入或流出特定的 AS。这些决策反过来又会对 BGP 的路由确定产生直接影响。

### BGP Traffic Flow and Traffic Types / BGP 流量流向与流量类型

The flow of messages in an internetwork is sometimes collectively called traffic. This term presents a good analogy, because we can consider the matter of traffic flow control in a BGP internetwork in much the same way that we do the streets of a city. You have probably seen signs on residential streets that say “No Through Traffic” or “Local Traffic Only.” These are attempts to control the flow of traffic over those streets. A more extreme example of this would be a street in the neighborhood where I used to live, where a barricade was intentionally erected in the middle to turn a busy through street into a pair of dead ends. Again, the goal was traffic control.

互联网络中报文的流动有时统称为流量（traffic）。这个术语提供了一个很好的类比，因为我们可以像看待城市街道那样看待 BGP 互联网络中的流量控制问题。你可能在居民区街道上见过写着“禁止穿行”或“仅限本地车辆”的标志，这些都是在试图控制街道上的车流。一个更极端的例子是我过去住的社区里有一条街，人们故意在街道中间立起路障，把原本繁忙的贯通街道变成了两条死胡同。同样，其目的也是为了控制流量。

These measures highlight a key distinction between local traffic and through traffic in a neighborhood. The very same categorization is important in BGP, as shown here:

这些措施凸显了社区中本地流量与穿行流量之间的关键区别。完全相同的分类在 BGP 中同样重要，如下所示：

- **Local Traffic** Traffic carried within an AS that either originated in that same AS or is intended to be delivered within that AS. This is like local traffic on a street.
  **本地流量（Local Traffic）：** 在某个 AS 内承载的、要么源自该 AS 要么目的地在该 AS 内的流量。这就像街道上的本地车辆。

- **Transit Traffic** Traffic that was generated outside that AS and is intended to be delivered outside the AS. This is like through traffic on streets.
  **中转流量（Transit Traffic）：** 在该 AS 外部生成且目的地也在该 AS 外部的流量。这就像街道上的穿行车辆。

### BGP AS Types / BGP AS 类型

In the previous section, I discussed the distinction between internal routers and border (or boundary) routers in an AS. We can make a similar distinction between different types of ASes, based on how they are interconnected in the overall BGP topology. There are two main types of ASes:

在上一节中，我讨论了 AS 中内部路由器与边界路由器之间的区别。根据各 AS 在整个 BGP 拓扑中的互联方式，我们也可以对不同类型的 AS 做出类似的区分。AS 主要有两种类型：

- **Stub AS** This is an AS that is connected to only one other AS. It is comparable to a cul-de-sac (dead-end street) in a road analogy; usually, only vehicles coming from or going to houses on the street will be found on that street.
  **末节 AS（Stub AS）：** 指仅连接到另一个 AS 的自治系统。在道路类比中，它相当于死胡同；通常只有进出该街道住户的车辆才会出现在这条街上。

- **Multihomed AS** This is an AS that is connected to two or more other ASes. It is comparable to a through street in the road analogy, because it is possible that vehicles may enter the street and pass through it, without stopping at any of the street’s houses.
  **多宿主 AS（Multihomed AS）：** 指连接到两个或更多其他 AS 的自治系统。在道路类比中，它相当于贯通街道，因为车辆有可能驶入这条街道并穿行而过，而不在街上的任何住户门前停留。

In the example BGP internetwork in Figure 40-1, I have linked border routers in AS 2 to both AS 1 and AS 3. While traffic from AS 2 can flow both to and from AS 1 and AS 3, it is possible that traffic from AS 1 may also flow to AS 3 and vice versa. AS 2 acts as the “through street” for these datagrams.

在图 40-1 的 BGP 互联网络示例中，我将 AS 2 的边界路由器同时连接到了 AS 1 和 AS 3。虽然来自 AS 2 的流量可以与 AS 1 和 AS 3 双向互通，但来自 AS 1 的流量也有可能流向 AS 3，反之亦然。对于这些数据报而言，AS 2 充当了“贯通街道”的角色。

### BGP AS Routing Policies / BGP AS 路由策略

The reason why BGP makes a distinction between traffic types and AS types is the same reason why it is done on the streets: Many folks have a dim view of through traffic. In a neighborhood, everyone wants to be able to get from their homes to anywhere they need to go in the city, but they don’t want a lot of other people using their streets. Similarly, every AS must use at least one other AS to communicate with distant ASes, but many are less than enthusiastic about being a conduit for a lot of external traffic.

BGP 之所以要区分流量类型和 AS 类型，原因与城市街道相同：许多人都对穿行流量心存抵触。在社区里，每个人都希望自己能从家里前往城市里的任何地方，但却不希望大量外人借道自家的街道。同样，每个 AS 都必须借助至少一个其他 AS 来与远端 AS 通信，但很多 AS 并不热衷于成为大量外部流量的转发通道。

This reluctance really does make sense in many cases, either in the case of a neighborhood or in the case of BGP. Having many cars and trucks on a residential street can be a problem in a number of ways: safety issues, wear and tear on the road, pollution, and so forth. Similarly, if a multihomed AS was forced to carry all transit traffic that other ASes want to send to it, it might become overloaded.

无论是在社区还是在 BGP 的语境下，这种不情愿在很多情况下都是完全合情合理的。大量小汽车和卡车涌入居民区街道会带来一系列问题：安全隐患、路面磨损、污染等等。同样，如果一个多宿主 AS 被迫承载其他 AS 想要发给它的所有中转流量，它就可能会陷入过载。

To provide control over the carrying of transit traffic, BGP allows an AS to set up and use routing policies. These are sets of rules that govern how an AS will handle transit traffic. A great deal of flexibility exists in how an AS decides to handle transit traffic. Some of the many options include the following:

为了对中转流量的承载提供控制，BGP 允许 AS 设置并使用路由策略。路由策略是一组规定 AS 如何处理中转流量的规则。AS 在决定如何处理中转流量方面拥有极大的灵活性，众多选项中包括以下几种：

- **No Transit Policy** An AS can have a policy that it will not handle transit traffic at all.
  **无中转策略（No Transit Policy）：** AS 可以制定策略，完全不处理任何中转流量。

- **Restricted AS Transit Policy** An AS may allow for the handling of traffic from certain ASes but not others. In this case, it tells the ASes it will handle that they may send it traffic, but does not say this to the others.
  **受限 AS 中转策略（Restricted AS Transit Policy）：** AS 可以允许处理来自某些特定 AS 的流量，而拒绝其他 AS。在这种情况下，它会告知自己愿意服务的 AS 可以向它发送流量，但不会向其他 AS 发出这种通告。

- **Criteria-Based Transit Policy** An AS may use a number of different criteria to decide whether to allow transit traffic. For example, it might allow transit traffic only during certain times or only when it has enough spare capacity.
  **基于条件的中转策略（Criteria-Based Transit Policy）：** AS 可以依据多种不同条件来决定是否允许中转流量。例如，它可能仅在特定时间段内，或者仅在拥有足够空闲容量时才允许中转流量通过。

> **NOTE:** An AS that is willing to carry transit traffic is sometimes called a transit AS.
>
> **注意：** 愿意承载中转流量的 AS 有时被称为中转 AS（transit AS）。

In a similar manner, policies can be set that control how an AS will have its own traffic handled by other ASes. A stub AS will always connect to the internetwork as a whole using the single AS to which it connects. A multihomed AS, however, may have policies that influence route selection by specifying the conditions under which one AS should be used over another. These policies may be based on considerations of security (if one connecting AS is deemed more secure than another), performance (if one AS is faster than another), reliability, or other factors.

同样地，也可以设置策略来控制一个 AS 自身的流量如何交由其他 AS 处理。末节 AS 总是通过其所连接的唯一 AS 接入整个互联网络。然而，多宿主 AS 可以制定策略，通过指明在何种条件下应优先使用某个 AS 而非另一个 AS，来影响路由选择。这些策略可能基于安全性（如果认为某个相连的 AS 比另一个更安全）、性能（如果某个 AS 比另一个更快）、可靠性或其他因素的考量。

> **KEY CONCEPT:** One important issue in BGP is how to handle the flow of traffic between ASes. Each AS in a BGP internetwork is either a stub AS if it connects to only one other AS, or a multihomed AS if it connects to two or more others. BGP allows the administrators of a multihomed AS to establish routing policies that specify under what conditions the AS is willing to handle transit traffic (messages sent over the AS whose source and destination are both external to that AS).
>
> **核心概念：** BGP 中的一个重要问题是如何处理 AS 之间的流量流向。BGP 互联网络中的每个 AS 要么是末节 AS（如果只连接到另一个 AS），要么是多宿主 AS（如果连接到两个或更多其他 AS）。BGP 允许管理多宿主 AS 的管理员制定路由策略，明确规定该 AS 在什么条件下愿意处理中转流量（即源和目的均位于该 AS 外部、但经由该 AS 转发的报文）。

### Issues with Routing Policies and Internetwork Design / 路由策略与互联网络设计问题

What would happen to a city if every street only allowed local traffic? It would be pretty hard to get around. Of course this problem never occurs in well-designed cities, because traffic planners understand the dual need for connectivity and through-traffic avoidance in residential areas. Cities are laid out in a somewhat hierarchical fashion, so local traffic funnels to thoroughfares intended specifically to carry nonlocal traffic.

如果一座城市里的每条街道都只允许本地车辆通行，会发生什么？人们出行将会变得非常困难。当然，在规划良好的城市里绝不会出现这种问题，因为交通规划者深知兼顾连通性与避免居民区穿行流量的双重需求。城市采用某种层次化的布局，使本地交通能够汇集到专门用于承载非本地流量的主干道上。

The same basic situation exists in an internetwork. It wouldn’t work very well if every AS declared that it was not interested in carrying transit traffic! Usually, internetworks are designed so that certain ASes are intended to carry large amounts of transit traffic. This is typically the function of high-speed, high-capacity backbone connections that serve other ASes as customers. An AS will usually carry another AS’s traffic only if arrangements have been made to allow this.

互联网络中的基本情况也是如此。如果每个 AS 都宣称自己无意承载中转流量，那么整个网络根本无法良好运转！通常，互联网络在设计时会让某些特定的 AS 专门负责承载大量中转流量。这一般是由作为其他 AS 上游服务商的高速、高容量骨干连接来承担的。通常只有在双方事先达成协议的情况下，一个 AS 才会承载另一个 AS 的流量。

## BGP Route Storage and Advertisement / BGP 路由存储与通告

The job of the BGP is to facilitate the exchange of route information between BGP devices so that each router can determine efficient routes to each of the networks on an IP internetwork. This means that descriptions of routes are the key data that BGP devices work with. Every BGP speaker is responsible for managing route descriptions according to specific guidelines established in the BGP standards.

BGP 的任务是促进 BGP 设备之间的路由信息交换，使每台路由器都能确定通往 IP 互联网络中各个网络的高效路由。这意味着路由描述是 BGP 设备处理的核心数据。每个 BGP 发言者都有责任按照 BGP 标准制定的具体指导原则来管理路由描述。

### BGP Route Information Management Functions / BGP 路由信息管理功能

Conceptually, the overall activity of route information management can be considered to encompass four main tasks:

从概念上讲，路由信息管理的总体活动可以认为包含四项主要任务：

- **Route Storage** Each BGP stores information about how to reach networks in a set of special databases. It also uses databases to hold routing information received from other devices.
  **路由存储（Route Storage）：** 每个 BGP 设备都将如何到达各网络的信息存储在一组专门的数据库中，同时也使用数据库来保存从其他设备接收到的路由信息。

- **Route Update** When a BGP device receives an Update message from one of its peers, it must decide how to use this information. Special techniques are applied to determine when and how to use the information received from peers to properly update the device’s knowledge of routes.
  **路由更新（Route Update）：** 当 BGP 设备从某个对等体收到 Update 报文时，必须决定如何使用这些信息。它会应用专门的技术来确定何时以及如何使用从对等体收到的信息，从而正确更新设备自身的路由知识。

- **Route Selection** Each BGP uses the information in its route databases to select good routes to each network on the internetwork.
  **路由选择（Route Selection）：** 每个 BGP 设备都利用其路由数据库中的信息，为互联网络中的每个网络选择优质的路由。

- **Route Advertisement** Each BGP speaker regularly tells its peers what it knows about various networks and methods to reach them. This is called route advertisement and is accomplished using BGP Update messages. You’ll learn more about these messages later in the chapter.
  **路由通告（Route Advertisement）：** 每个 BGP 发言者都会定期向其对等体告知自己对各网络及其到达方式的了解。这称为路由通告，通过 BGP Update 报文实现。你将在本章后面进一步了解这些报文。

### BGP Routing Information Bases (RIBs) / BGP 路由信息库（RIB）

The heart of BGP’s system of routing information management and handling is the database where routes are stored. This database is collectively called the Routing Information Base (RIB), but it is not actually a monolithic entity. It is composed of three separate sections that are used by a BGP speaker to handle the input and output of routing information. Two of these sections consist of several individual parts, or copies.

BGP 路由信息管理与处理系统的核心是存储路由的数据库。这个数据库统称为路由信息库（RIB），但它实际上并非一个单一的整体，而是由三个独立的部分组成，供 BGP 发言者用于处理路由信息的输入与输出。其中两个部分还包含若干各自独立的部分或副本。

The three RIB sections (using the cryptic names given them by the BGP standards) are as follows:

这三个 RIB 部分（采用 BGP 标准赋予它们的晦涩名称）如下：

- **Adj-RIBs-In** A set of input database parts that holds information about routes received from peer BGP speakers.
  **Adj-RIBs-In（邻接输入路由信息库）：** 一组输入数据库部分，用于保存从对等 BGP 发言者接收到的路由信息。

- **Loc-RIB** The local RIB. This is the core database that stores routes that have been selected by this BGP device and are considered valid to it.
  **Loc-RIB（本地路由信息库）：** 即本地 RIB。这是核心数据库，用于存储已被该 BGP 设备选中并被其视为有效的路由。

- **Adj-RIBs-Out** A set of output database parts that holds information about routes that this BGP device has selected to be disseminated to its peers.
  **Adj-RIBs-Out（邻接输出路由信息库）：** 一组输出数据库部分，用于保存该 BGP 设备已选中并准备分发给其对等体的路由信息。

Thus, the RIB can be considered either a single database or a set of related databases, depending on how you look at it. (The previous divisions are conceptual in nature; the entire RIB can be implemented as a single database with an internal structure representing the different components, or implemented as separate databases.)

因此，取决于你如何看待，RIB 既可以被视为单个数据库，也可以被视为一组相关的数据库。（上述划分本质上是概念性的；整个 RIB 既可以实现为一个内部结构代表不同组件的单一数据库，也可以实现为彼此独立的多个数据库。）

The RIB is a fairly complex data structure, not just because of this multisection structure, but also because BGP devices store considerably more information about routes than simpler routing protocols. Routes are also called paths in BGP, and the detailed descriptions of them are stored in the form of special BGP path attributes, which we will examine shortly.

RIB 是一种相当复杂的数据结构，不仅因为这种多部分结构，还因为 BGP 设备存储的路由信息远比更简单的路由协议要多。路由在 BGP 中也被称为路径（path），有关路径的详细描述以特殊的 BGP 路径属性（path attributes）的形式存储，我们稍后将加以探讨。

The three sections of the RIB are the mechanism by which information flow is managed in a BGP speaker. Data received from Update messages transmitted by peer BGP speakers is held in the Adj-RIBs-In, with each Adj-RIB-In holding input from one peer. This data is then analyzed and appropriate portions of it are selected to update the Loc-RIB, which is the main database of routes this BGP speaker is using. On a regular basis, information from the Loc-RIB is placed into the Adj-RIBs-Out to be sent to other peers using Update messages. This information flow is accomplished as part of the system of route update, selection, and advertisement known as the BGP decision process, which I’ll discuss in the “BGP Route Determination and the BGP Decision Process” section later in this chapter.

RIB 的三个部分正是 BGP 发言者内部管理信息流的机制。从对等 BGP 发言者发送的 Update 报文中收到的数据保存在 Adj-RIBs-In 中，每个 Adj-RIB-In 保存来自一个对等体的输入。随后，这些数据会经过分析，并从中选出适当的部分来更新 Loc-RIB——即该 BGP 发言者正在使用的主路由数据库。Loc-RIB 中的信息会被定期放入 Adj-RIBs-Out 中，以便通过 Update 报文发送给其他对等体。这一信息流作为路由更新、选择与通告系统（即所谓的 BGP 决策过程）的一部分得以完成，我将在本章后面的“BGP 路由确定与 BGP 决策过程”一节中对此进行讨论。

> **KEY CONCEPT:** The routine operation of BGP requires BGP speakers to store, update, select, and advertise routing information. The central data structure used for this purpose is the BGP Routing Information Base (RIB). The RIB actually consists of three sections: a set of input databases (Adj-RIBs-In) that hold routing information received from peers; a local database (Loc-RIB) that contains the router’s current routes; and a set of output databases (Adj-RIBs-Out) used by the router to send its routing information to other routers.
>
> **核心概念：** BGP 的日常运行要求 BGP 发言者存储、更新、选择并通告路由信息。为此使用的核心数据结构是 BGP 路由信息库（RIB）。RIB 实际上由三个部分组成：保存从对等体接收到的路由信息的一组输入数据库（Adj-RIBs-In）；包含路由器当前路由的本地数据库（Loc-RIB）；以及供路由器向其他路由器发送其路由信息的一组输出数据库（Adj-RIBs-Out）。

## BGP Path Attributes and Algorithm Overview / BGP 路径属性与算法概述

Routing protocols that use a distance-vector algorithm, such as RIP, are relatively simple in large part because the information each device stores about each route is itself simple. Each router only knows that it can reach a network at a specific cost through a particular next-hop router. It doesn’t have knowledge of the route that datagrams will take to reach any of these networks. This level of knowledge is simply insufficient for the needs of a protocol like BGP.

使用距离矢量算法的路由协议（如 RIP）之所以相对简单，很大程度上是因为每台设备针对每条路由所存储的信息本身也很简单。每台路由器只知道它可以通过某个特定的下一跳路由器以特定开销到达某个网络，而并不了解数据报到达这些网络所经过的完整路由。这种程度的信息对于像 BGP 这样的协议而言远远不够。

In order to handle the calculation of efficient, nonlooping routes in an arbitrary topology of ASes, we need to know not just that we must get Network N7 to send to Router R4, but also the characteristics of the entire path between ourselves and Network N7. By storing this additional information, it is possible to make decisions about how to compute and change routes, using knowledge of the entire path between a router and a network. Thus, instead of advertising networks in terms of a destination and the distance to that destination, BGP devices advertise networks as destination addresses and path descriptions to reach those destinations. This means BGP uses, instead of a distance-vector algorithm, a path-vector algorithm.

为了在任意拓扑的 AS 中计算高效且无环路的路由，我们不仅需要知道到达网络 N7 必须发送给路由器 R4，还需要了解自身与网络 N7 之间整条路径的特征。通过存储这些额外信息，就可以利用路由器与网络之间整条路径的知识，决定如何计算和变更路由。因此，BGP 设备不再以“目的地+到该目的地的距离”来通告网络，而是将网络通告为“目的地址+到达该目的地的路径描述”。这意味着 BGP 使用的不是距离矢量算法，而是路径矢量算法（path-vector algorithm）。

Each communication of a reachable network provides considerable information about the entire sequence of routers to a destination. Due to this inclusion of topology information, path-vector protocols are sometimes described as a combination of distance-vector and link-state algorithms. This doesn’t really do them justice, however, since they do not function in the same way as either of those algorithm types. (If you are interested in additional general information about path-vector algorithms, you can find some in RFC 1322, “A Unified Approach to Inter-Domain Routing.” (Warning: do not read before operating heavy machinery.)

每次关于可达网络的通告都提供了大量有关到达目的地的整个路由序列的信息。由于包含了拓扑信息，路径矢量协议有时被描述为距离矢量算法与链路状态算法的结合体。不过这种说法其实并不准确，因为它的运作方式与这两类算法都不同。（如果你对路径矢量算法的更多一般信息感兴趣，可以参考 RFC 1322《域间路由的统一方法》。警告：操作重型机械前切勿阅读。）

The information about the path to each route is stored in the RIB of each BGP speaker in the form of BGP path attributes. These attributes are used to advertise routes to networks when BGP devices send out Update messages. The storing, processing, sending, and receiving of path attributes is the method by which routers decide how to create routes, so understanding them is obviously quite important.

有关每条路由的路径信息以 BGP 路径属性的形式存储在每个 BGP 发言者的 RIB 中。当 BGP 设备发送 Update 报文时，这些属性被用来通告通往各网络的路由。路径属性的存储、处理、发送与接收正是路由器决定如何建立路由的方式，因此理解它们显然非常重要。

There are several different path attributes, each of which describes a particular characteristic of a route. Attributes are divided into different categories based on their level of importance and specific rules designed to manage their propagation. The most important path attributes are called well-known attributes; every BGP speaker must recognize and process these, but only some are required to be sent with every route. Other attributes are optional and may or not be implemented. These are further differentiated based on how they are handled when received by a device that does not recognize them.

路径属性有多种，每一种都描述路由的某个特定特征。根据重要程度以及管理其传播的具体规则，属性被划分为不同的类别。最重要的路径属性称为公认属性（well-known attributes）；每个 BGP 发言者都必须识别并处理这些属性，但只有其中一部分要求随每条路由一起发送。其他属性则是可选的，可以实现也可以不实现。这些可选属性还会根据无法识别它们的设备在收到时如何处理，而做进一步的区分。

### BGP Path Attribute Classes / BGP 路径属性类别

The four formal classifications of path attributes are as follows:

路径属性的四种正式分类如下：

- **Well-Known Mandatory** These are the most important path attributes. They must be included in every route description in Update messages, and must be processed by each BGP device receiving them.
  **公认必遵（Well-Known Mandatory）：** 这是最重要的路径属性。它们必须包含在 Update 报文的每一条路由描述中，并且每个收到它们的 BGP 设备都必须对其进行处理。

- **Well-Known Discretionary** A BGP device, if received, must recognize these path attributes, but they may or may not be included in an Update message. Thus, they are optional for a sender of information, but mandatory for a receiver to process.
  **公认任意（Well-Known Discretionary）：** BGP 设备如果收到这些路径属性，就必须识别它们，但它们可以包含也可以不包含在 Update 报文中。因此，对于信息发送方而言它们是可选的，而对于接收方而言则是必须处理的。

- **Optional Transitive** These path attributes may be recognized by a BGP router and may be included in an Update message. They must be passed on to other BGP speakers when the route is advertised, even if received by a device that does not recognize the attribute.
  **可选传递（Optional Transitive）：** 这些路径属性可以被 BGP 路由器识别，也可以包含在 Update 报文中。即使收到该属性的设备无法识别它，在通告该路由时也必须将其继续传递给其他 BGP 发言者。

- **Optional Nontransitive** Optional attributes that may be recognized by a BGP device and may be included in an Update message. If received by a device that does not recognize the attribute, it is dropped and not passed on to the next router.
  **可选非传递（Optional Nontransitive）：** 这些可选属性可以被 BGP 设备识别，也可以包含在 Update 报文中。如果收到该属性的设备无法识别它，该属性就会被丢弃，不再传递给下一台路由器。

> **KEY CONCEPT:** Unlike simpler routing protocols that store only limited information about how to reach a network, BGP stores detailed information about complete routes to various networks. This information takes the form of path attributes that describe various characteristics of a path (route) through the ASes that connect a router to a destination network.
>
> **核心概念：** 与那些仅存储少量网络可达性信息的简单路由协议不同，BGP 存储了通往各网络的完整路由的详细信息。这些信息采用路径属性的形式，描述了连接路由器与目的网络的各个 AS 所构成的路径（路由）的多种特征。

> **NOTE:** As you might imagine, all well-known attributes are by definition transitive—they must be passed on from one BGP speaker to the next.
>
> **注意：** 可以想象，根据定义，所有公认属性都是可传递的——它们必须从一个 BGP 发言者传递到下一个 BGP 发言者。

### BGP Path Attribute Characteristics / BGP 路径属性特征

Table 40-3 provides a summary of the characteristics of each of the most common BGP path attributes used to describe the route to a destination. It also provides a summary of the Attribute Type code assigned to each characteristic in BGP Update messages.

表 40-3 概述了用于描述到达目的地路由的每种最常见 BGP 路径属性的特征，同时还汇总了在 BGP Update 报文中为每种属性分配的属性类型（Attribute Type）代码。

![Table 40-3](images/table_40_3.png)

Some of these path attributes are straightforward; others are fairly cryptic and probably confusing. Delving into any more detail on the path attributes leads us into a full-blown description of detailed inter-AS route calculations. We’ll look at that to some degree in the next section.

这些路径属性中，有的直观明了，有的则相当晦涩，甚至可能令人困惑。如果对路径属性做更深入的探讨，就会进入关于详细 AS 间路由计算的全面阐述。我们将在下一节中对这方面的内容做一定程度的介绍。

## BGP Route Determination and the BGP Decision Process / BGP 路由确定与 BGP 决策过程

You have now looked at the fundamentals of how BGP devices store and manage information about routes to networks. This included an overview of the four route information management activities performed by BGP speakers: route storage, update, selection, and advertisement. Route storage is the function of the RIB in each BGP speaker. Path attributes are the mechanism by which BGP stores details about routes and also describes those details to BGP peers.

至此，你已经了解了 BGP 设备如何存储和管理网络路由信息的基础知识，其中包括 BGP 发言者执行的四项路由信息管理活动的概述：路由存储、更新、选择与通告。路由存储是每个 BGP 发言者中 RIB 的功能；路径属性则是 BGP 存储路由详细信息以及向 BGP 对等体描述这些详细信息的机制。

### BGP Decision Process Phases / BGP 决策过程阶段

As you have seen, the RIB also contains sections for holding input information received from BGP peers and for holding output information that each BGP device wants to send to those peers. The functions of route update, selection, and advertisement are concerned with analyzing this input information. They also decide what to include in the local database, update that database, and then choose what routes to send from it to peer devices. In BGP, a mechanism called the decision process is responsible for these tasks. It consists of three overall phases:

正如你所见，RIB 还包含用于保存从 BGP 对等体收到的输入信息的部分，以及用于保存每台 BGP 设备希望发给这些对等体的输出信息的部分。路由更新、选择和通告功能负责分析这些输入信息，决定将哪些内容纳入本地数据库、更新该数据库，并随后从中选择哪些路由发送给对等设备。在 BGP 中，承担这些任务的机制称为决策过程（decision process），它总体上由三个阶段组成：

- **Phase 1** Each route received from a BGP speaker in a neighboring AS is analyzed and assigned a preference level. The routes are then ranked according to preference and the best one for each network advertised to other BGP speakers within the AS.
  **第 1 阶段：** 对从相邻 AS 的 BGP 发言者收到的每条路由进行分析并分配优先级。然后按优先级对路由进行排序，并将每个网络的最佳路由通告给本 AS 内部的其他 BGP 发言者。

- **Phase 2** The best route for each destination is selected from the incoming data based on preference levels, and it’s used to update the local routing information base (the Loc-RIB).
  **第 2 阶段：** 根据优先级从传入数据中为每个目的地选择最佳路由，并用其更新本地路由信息库（Loc-RIB）。

- **Phase 3** Routes in the Loc-RIB are selected to be sent to neighboring BGP speakers in other ASes.
  **第 3 阶段：** 从 Loc-RIB 中选择路由，以发送给其他 AS 中相邻的 BGP 发言者。

### Criteria for Assigning Preferences to Routes / 为路由分配优先级的标准

Obviously, if a BGP speaker only knows of a single route to a network, it will install and use that route (assuming there are no problems with it). The assigning of preferences among routes becomes important only when more than one route has been received by a BGP speaker for a particular network. Preferences can be determined based on a number of different criteria. The following are a few typical ones:

显然，如果一个 BGP 发言者只知道到达某个网络的一条路由，那么它会安装并使用该路由（假设该路由没有问题）。只有当 BGP 发言者针对某个特定网络收到不止一条路由时，为路由分配优先级才会变得重要。优先级可以根据多种不同的标准来确定，以下是几个典型标准：

- The number of ASes between the router and the network (fewer generally being better).
  路由器与目标网络之间经过的 AS 数量（通常越少越好）。

- The existence of certain policies that may make certain routes unusable; for example, a route may pass through an AS that as the BGP speaker is not willing to trust with its data.
  是否存在某些可能导致特定路由不可用的策略；例如，某条路由可能经过一个 BGP 发言者不愿将自身数据托付给它的 AS。

- The origin of the path—that is, where it came from.
  路径的起源——即该路由信息的来源。

In the case where a set of routes to the same network are all calculated to have the same preference, a tie-breaking scheme is used to select from among them. Additional logic is used to handle special circumstances, such as the case of overlapping networks (see the description of the Atomic_Aggregate path attribute in Table 40-3 for an example of this).

如果到达同一网络的一组路由经计算后具有相同的优先级，则会使用一种平局决胜机制（tie-breaking scheme）来从中挑选。此外，还有额外的逻辑用于处理特殊情况，例如网络重叠的情况（这方面的示例可参见表 40-3 中对 Atomic_Aggregate 路径属性的描述）。

The selection of routes for dissemination to other routers in phase 3 is based on a rather complex algorithm that I cannot explain adequately here. Route advertisement is guided by the routing policies I discussed earlier in this chapter. Different rules are used to select routes for advertising to internal peers compared to external peers.

第 3 阶段中用于向其他路由器分发路由的选择基于一个相当复杂的算法，我无法在这里充分展开解释。路由通告受我在本章前面讨论过的路由策略指导。与外部对等体相比，选择向内部对等体通告的路由所遵循的规则有所不同。

> **KEY CONCEPT:** The method used by a BGP speaker to determine what new routes to accept from its peers and what routes to advertise back them is called the BGP decision process. It is a complex algorithm in three phases that involves the computation of the best route based on both preexisting and incoming path information.
>
> **核心概念：** BGP 发言者用于确定接受对等体的哪些新路由以及向对等体通告哪些路由的方法称为 BGP 决策过程。它是一个包含三个阶段的复杂算法，涉及基于已有路径信息和传入路径信息来计算最佳路由。

### Limitations on BGP’s Ability to Select Efficient Routes / BGP 选择高效路由能力的局限性

When considering route selection, it’s very important to remember that BGP is a routing protocol that operates at the inter-AS level. Thus, routes are chosen between ASes, not at the level of individual routers within an AS. So, for example, when BGP stores information about the path to a network, it stores it as a sequence of ASes, not a sequence of specific routers.

在考虑路由选择时，务必牢记 BGP 是一种在 AS 间层面运行的路由协议。因此，路由是在 AS 之间进行选择的，而不是在 AS 内部单个路由器的层面上选择的。例如，当 BGP 存储通往某个网络的路径信息时，它将其存储为一个 AS 序列，而不是特定路由器的序列。

BGP cannot deal with individual routers in an AS because, by definition, the details of what happens within an AS are supposed to be hidden from the outside world. It doesn’t know the structure of ASes outside its own. This has an important implication for how BGP selects routes: BGP cannot guarantee that it will pick the fastest, lowest-cost route to every network. It can select a route that minimizes the number of ASes that lie between itself and a particular network, but, of course, ASes are not all the same. Some ASes are large and consist of many slow links; others are small and fast. Choosing a route through two of the latter types of AS will be better than choosing a route through one of the former, but BGP can’t know that. Policies can be used to influence AS selection to some extent, but in general, since BGP doesn’t know what happens in an AS, it cannot guarantee the efficiency of a route overall. (Incidentally, this is the reason why there is no general cost or distance path attribute in BGP.)

BGP 无法处理 AS 内部的单个路由器，因为根据定义，AS 内部发生的一切细节本就应该对外部世界隐藏。它并不知道自身之外其他 AS 的结构。这对 BGP 如何选择路由产生了重要影响：BGP 无法保证它能为每个网络选出最快、开销最低的路由。它可以选择一条使自身与特定网络之间相隔 AS 数量最少的路由，但 AS 之间当然并非完全相同。有些 AS 规模庞大，包含许多低速链路；而另一些 AS 则小巧而快速。选择一条经过两个后一种类型 AS 的路由，会优于经过一个前一种类型 AS 的路由，但 BGP 对此无从得知。策略可以在一定程度上用来影响 AS 的选择，但总体而言，由于 BGP 不了解 AS 内部的情况，它无法保证路由的整体效率。（顺便说一句，这就是为什么 BGP 中没有通用的开销或距离路径属性的原因。）

> **KEY CONCEPT:** As an exterior routing protocol, BGP operates at the AS level. Its routes are calculated based on paths between ASes, not individual routers. Since BGP, by definition, does not know the internal structure of routers within an AS, it cannot know for certain the cost to send a datagram across a given AS. This means that BGP cannot always guarantee that it will select the absolute lowest-cost route between any two networks.
>
> **核心概念：** 作为一种外部路由协议，BGP 在 AS 层面上运行。其路由是根据 AS 之间的路径而非单个路由器计算的。由于根据定义 BGP 不知道 AS 内部路由器的结构，因此它无法确切得知数据报穿越某个给定 AS 的开销。这意味着 BGP 无法始终保证在任意两个网络之间选出绝对开销最低的路由。

### Originating New Routes and Withdrawing Unreachable Routes / 发起新路由与撤销不可达路由

Naturally, a facility exists to allow BGP speakers to originate new routes to networks. A BGP speaker may obtain knowledge about a new route from an interior routing protocol on an AS to which it is directly attached, and then it may choose to share this information with other ASes. It will create a new entry in its RIB for this network and then send information about it out to other BGP peers.

当然，BGP 也提供了允许 BGP 发言者发起通往网络的新路由的机制。BGP 发言者可以从其直连的 AS 上的内部路由协议中获取有关新路由的信息，然后选择将该信息与其他 AS 共享。它会在其 RIB 中为该网络创建一个新条目，随后将其相关信息发送给其他 BGP 对等体。

BGP also includes a mechanism for advertising routes it cannot reach. These are called unfeasible or withdrawn routes and are mentioned in Update messages to indicate that a router can no longer reach the specific network.

BGP 还包含一种通告不可达路由的机制。这类路由称为不可行路由（unfeasible route）或撤销路由（withdrawn route），会在 Update 报文中提及，用以表明路由器无法再到达该特定网络。

## BGP General Operation and Messaging / BGP 的常规操作与消息机制

In the previous sections, you have seen how BGP stores information about routes and uses it to determine paths to various networks. Let’s now take a high-level look at how BGP operates in general terms. Like many other protocols covered in this book, BGP’s operation can be described primarily in the form of messaging. The use of messages is the means by which route information is communicated between BGP peers. This eventually allows the knowledge of how to reach networks to spread throughout the entire internetwork.

在前面的小节中，你已经看到 BGP 如何存储路由信息，并利用这些信息来确定到达各个网络的路径。现在让我们从总体上大致了解 BGP 是如何运行的。与本书介绍的许多其他协议一样，BGP 的运行主要可以用消息交互（messaging）的形式来描述。消息的使用是在 BGP 对等体（peer）之间传递路由信息的手段，这最终使得关于如何到达各个网络的信息能够传播到整个互连网络。

### Speaker Designation and Connection Establishment / 发言人指定与连接建立

Before messaging can begin, BGP speakers must be designated and then linked together. The BGP standard does not specify how neighboring speakers are determined; this must be done outside the protocol. Once accomplished, ASes are connected into a BGP-enabled internetwork. Topological linking provides the physical connection and the means for datagrams to flow between ASes. At this point, the dance floor is prepared, but nobody is dancing; BGP can function but isn’t yet in operation.

在消息交互开始之前，必须先指定 BGP 发言人（BGP speaker），然后将它们连接起来。BGP 标准并没有规定如何确定相邻的发言人，这项工作必须在协议之外完成。一旦完成，各个自治系统（AS）就被连接成一个启用了 BGP 的互连网络。拓扑连接提供了物理连接以及让数据报在 AS 之间流动的手段。此时，舞池已经准备就绪，但还没有人开始跳舞；BGP 已经具备运行条件，但尚未真正开始运作。

BGP operation begins with BGP peers forming a transport protocol connection. BGP uses TCP for its reliable transport layer, so the two BGP speakers establish a TCP session that remains in place during the course of the subsequent message exchange. When this is done, each BGP speaker sends a BGP Open message. This message is like an invitation to dance, and it begins the process of setting up the BGP link between the devices. In this message, each router identifies itself and its AS, and also tells its peer what parameters it would like to use for the link. This includes an exchange of authentication parameters. Assuming that each device finds the contents of its peer’s Open message acceptable, it acknowledges it with a Keepalive message, and the BGP session begins.

BGP 的运行始于 BGP 对等体之间建立传输协议连接。BGP 使用 TCP 作为其可靠的传输层协议，因此两个 BGP 发言人会建立一个 TCP 会话，并在随后的消息交换过程中一直保持该会话。完成这一步后，每个 BGP 发言人都会发送一条 BGP Open（打开）消息。这条消息就像发出跳舞的邀请，启动了在设备之间建立 BGP 链路的过程。在这条消息中，每台路由器都会标识自己及其所在的 AS，并告知对等体它希望在这条链路上使用的参数，其中还包括认证参数的交换。假定每台设备都觉得对等体 Open 消息的内容可以接受，它就会用一条 Keepalive（保活）消息进行确认，于是 BGP 会话正式开始。

Under normal circumstances, most BGP speakers will maintain simultaneous sessions with more than one other BGP speaker, both within the speaker’s own AS and outside its AS. Links between ASes are what enable BGP routers to learn how to route through the internetwork. Links within the AS are important to ensure that each BGP speaker in the AS maintains consistent information.

在正常情况下，大多数 BGP 发言人会同时与多台其他 BGP 发言人保持会话，既包括本 AS 内部的，也包括本 AS 外部的。AS 之间的链路使 BGP 路由器能够学习如何跨越互连网络进行路由；AS 内部的链路则对于确保 AS 内的每个 BGP 发言人都维护一致的信息非常重要。

### Route Information Exchange / 路由信息交换

Assuming the link is initialized, the two peers begin an ongoing process of telling each other what they know about networks and how to reach them. Each BGP speaker encodes information from its RIBs into BGP Update messages. These messages contain lists of known network addresses, as well as information about paths to various networks, as described in the form of path attributes, as you have already seen. This information is then used for the route determination, as described in the preceding section.

假定链路已完成初始化，两个对等体就会开始一个持续的过程，互相告知自己所了解的网络及到达这些网络的方法。每个 BGP 发言人都会将其路由信息库（RIB）中的信息编码到 BGP Update（更新）消息中。正如你前面已经看到的，这些消息包含已知网络地址的列表，以及以路径属性（path attribute）形式描述的到达各网络的路径信息。然后，这些信息会被用于前一节所述的路由确定过程。

When a link is first set up between two peers, those peers ensure that each router holds complete information by exchanging their complete routing tables. Subsequently, Update messages are sent. They contain only incremental updates about routes that have changed. Exchanging only updated information as needed reduces unnecessary bandwidth on the network, thereby making BGP more efficient than it would be if it sent full routing table information on a regular basis.

当两个对等体之间首次建立链路时，它们会通过交换各自完整的路由表来确保每台路由器都掌握完整的信息。此后发送的 Update 消息则只包含有关已发生变化路由的增量更新。仅在需要时交换更新的信息可以减少不必要的网络带宽占用，从而使 BGP 比定期发送完整路由表信息的方式更加高效。

### Connectivity Maintenance / 连通性维护

The TCP session between BGP speakers can be kept open for a very long time. Update messages need to be sent only when changes occur to routes, which are usually infrequent. This means many seconds may elapse between the transmission of Update messages.

BGP 发言人之间的 TCP 会话可以保持打开非常长的时间。Update 消息只在路由发生变化时才需要发送，而路由变化通常并不频繁。这意味着两次发送 Update 消息之间可能会经过很多秒。

To ensure that the peers maintain contact with each other, they both send Keepalive messages on a regular basis when they don’t have other information to send. These are null messages that contain no data and just tell the peer device “I’m still here.” These messages are sent infrequently—no more often than one per second—but regularly enough that the peers won’t think the session was interrupted.

为了确保对等体之间保持联系，当没有其他信息需要发送时，双方都会定期发送 Keepalive 消息。这些是不包含任何数据的空消息，只是用来告诉对等设备“我还在这里”。这些消息的发送频率不高——最多每秒一条——但足够有规律，使对等体不会认为会话已经中断。

### Error Reporting / 差错报告

The last type of BGP message is the BGP Notification message. This is an error message; it tells a peer that a problem occurred and describes the nature of the error condition. After sending a BGP Notification message, the device that sent it will terminate the BGP connection between the peers. A new connection will then need to be negotiated, possibly after the problem that led to the Notification message has been corrected.

最后一种 BGP 消息是 BGP Notification（通知）消息。这是一种差错消息，它告知对等体发生了问题，并描述错误条件的性质。在发送 BGP Notification 消息之后，发送方设备将终止对等体之间的 BGP 连接。随后需要重新协商建立新连接，且可能需要在导致该 Notification 消息的问题得到纠正之后才能进行。

> **KEY CONCEPT** BGP is implemented through the exchange of four different message types between BGP speakers. A BGP session begins with a TCP connection being established between two routers and each sending an Open message to the other. BGP Update messages are the primary mechanism by which routing information is exchanged between devices. Small BGP Keepalive messages are used to maintain communication between devices between periods when they need to exchange information. Finally, Notification messages are used for problem reporting.
>
> **核心概念** BGP 是通过 BGP 发言人之间交换四种不同类型的消息来实现的。一个 BGP 会话始于两台路由器之间建立 TCP 连接，并由双方互发 Open 消息。BGP Update 消息是设备之间交换路由信息的主要机制。小巧的 BGP Keepalive 消息用于在需要交换信息的间隔期间维持设备之间的通信。最后，Notification 消息用于报告问题。

## BGP Detailed Messaging, Operation, and Message Formats / BGP 详细消息机制、操作与消息格式

So far, I have discussed the concepts and general operation of the BGP. To get a better understanding of exactly how BGP works, it is helpful to take a detailed look at its four different message types—Open, Update, Keepalive, and Notification—and how they are used. As we do this, we can examine the fields in each message type, so that you can comprehend not just the way that messaging is accomplished, but the way that routing data is actually communicated. Let’s begin with a description of common attributes of BGP message generation and transport, and the general format used for all BGP messages.

到目前为止，我已经讨论了 BGP 的基本概念和常规操作。为了更深入地理解 BGP 究竟是如何工作的，有必要详细了解一下它的四种不同消息类型——Open、Update、Keepalive 和 Notification——以及它们的用途。在此过程中，我们可以逐一审视每种消息类型中的字段，使你不仅理解消息交互是如何完成的，还能理解路由数据实际上是如何传达的。下面先介绍 BGP 消息生成和传输的共同属性，以及所有 BGP 消息所采用的通用格式。

### BGP Message Generation and Transport / BGP 消息生成与传输

Each router running BGP generates messages to implement the various functions of the protocol. Some of these messages are created on a regular basis by the BGP software during the course of its normal operation. These are generally controlled by timers that are set and counted down to cause them to be sent. Other messages are sent in response to messages received from BGP peers, possibly after a processing step.

每台运行 BGP 的路由器都会生成消息以实现该协议的各种功能。其中一些消息由 BGP 软件在正常运行过程中定期创建，通常由定时器控制——定时器被设定后开始倒计时，到期时触发消息发送。另一些消息则是为了响应从 BGP 对等体收到的消息而发送的，中间可能经过一个处理步骤。

BGP is different from most other routing protocols in that it was designed from the start to operate using a reliable method of message delivery. TCP is present in the software of every Internet Protocol (IP) router, thereby making it the obvious choice for reliable data communication in a TCP/IP Internet, and that’s what BGP uses. Routing protocols are usually considered part of layer 3, but this one runs over a layer 4 protocol, thereby making BGP a good example of why architectural models are best used only as a guideline.

BGP 与大多数其他路由协议不同，它从一开始就被设计为使用可靠的消息传递方式来运行。每台网际协议（IP）路由器的软件中都包含 TCP，因此在 TCP/IP 互连网中，TCP 是实现可靠数据通信的理所当然之选，BGP 也正是使用了它。路由协议通常被视为第 3 层（网络层）的一部分，但 BGP 却运行在第 4 层（传输层）协议之上，这也使 BGP 成为一个很好的例子，说明体系结构模型最好只作为指导原则来使用。

TCP provides numerous advantages to BGP by taking care of most of the details of session setup and management, thereby allowing BGP to focus on the data it needs to send. TCP takes care of session setup and negotiation, flow control, congestion handling, and any necessary retransmissions of lost messages, thereby ensuring that messages are received and acknowledged. BGP uses well-known TCP port 179 for connections.

TCP 负责处理会话建立与管理的大部分细节，从而为 BGP 提供了诸多优势，使 BGP 能够专注于它需要发送的数据。TCP 负责会话建立与协商、流量控制、拥塞处理以及丢失消息的任何必要重传，从而确保消息能够被接收并确认。BGP 使用知名 TCP 端口 179 建立连接。

### BGP General Message Format / BGP 通用消息格式

The use of TCP also has an interesting impact on the way BGP messages are structured. One thing that stands out when you look at the BGP message format (as you will see shortly) is that a BGP message can have an odd number of bytes. Most routing protocols are sized in units of 4 or 8 bytes, but since TCP sends data as a stream of octets, there is no need for BGP messages to break on a 32-bit or 64-bit boundary. The other impact is the need of a special Marker field to help ensure that BGP messages can be differentiated from each other in the TCP stream (more about this in a moment).

TCP 的使用对 BGP 消息的结构也产生了有趣的影响。当你查看 BGP 消息格式时（马上就会看到），一个很突出的特点是 BGP 消息的长度可以是奇数字节。大多数路由协议的长度都是以 4 字节或 8 字节为单位的，但由于 TCP 将数据作为八位字节流（octet stream）发送，BGP 消息无需在 32 位或 64 位边界上对齐。另一个影响是需要一个特殊的 Marker（标记）字段，以帮助确保能够在 TCP 字节流中将不同的 BGP 消息彼此区分开来（稍后会对此做更多说明）。

Like most messaging protocols, BGP uses a common message format for each of its four message types. Each BGP message is conceptually divided into a header and a body (called the data portion in the BGP standard). The header has three fields and is fixed in length at 19 bytes. The body is variable in length and is omitted entirely in Keepalive messages, since it is not needed for them.

与大多数基于消息的协议一样，BGP 为其四种消息类型都采用了一种通用的消息格式。每条 BGP 消息在概念上都分为首部（header）和主体（body，在 BGP 标准中称为数据部分）。首部包含三个字段，长度固定为 19 字节。主体长度可变，而在 Keepalive 消息中则完全省略，因为 Keepalive 消息不需要主体。

The general format for all BGP message types is shown in Table 40-4 and illustrated in Figure 40-2.

所有 BGP 消息类型的通用格式如表 40-4 所示，并由图 40-2 进行图示说明。

![Table 40-4: BGP General Message Format](images/table_40_4.png)

![Figure 40-2: BGP general message format / 图 40-2：BGP 通用消息格式](images/fig_40_2.png)

The Marker field is the most interesting one in the BGP message format. It is used for both synchronization and authentication. BGP uses a single TCP session to send many messages in a row. TCP is a stream-oriented transport protocol that sends bytes across the link without any knowledge of what the bytes represent. This means that the protocol using TCP is responsible for deciding where the line is drawn between data units—in this case, BGP messages.

Marker 字段是 BGP 消息格式中最有趣的字段，它同时用于同步和认证。BGP 使用单个 TCP 会话连续发送许多条消息。TCP 是一种面向字节流的传输协议，它只是在链路上发送字节，并不了解这些字节代表什么含义。这意味着使用 TCP 的协议必须自行负责界定数据单元（在这里即 BGP 消息）之间的边界。

Normally, the Length field tells each BGP device where to draw the line between the end of one message and the start of the next. However, it is possible that, due to various conditions, a device might lose track of where the message boundary is. The Marker field is filled with a recognizable pattern that clearly marks the start of each message; BGP peers keep synchronized by looking for that pattern.

通常，Length（长度）字段会告诉每台 BGP 设备上一条消息的结束位置和下一条消息的起始位置之间的分界线在哪里。然而，由于各种原因，设备可能会丢失对消息边界的跟踪。Marker 字段填充了一个可识别的模式，清楚地标记每条消息的开始；BGP 对等体通过查找该模式来保持同步。

Before a BGP connection is established, the Marker field is filled with all ones. Thus, this is the pattern used for Open messages. Once a BGP session is negotiated, if agreement is reached on an authentication method between the two devices, the Marker field takes on the additional role of authentication. Instead of looking for a Marker field containing all ones, BGP devices look for a pattern generated using the agreed-upon authentication method. Detection of this pattern simultaneously synchronizes the devices and ensures that messages are authentic.

在 BGP 连接建立之前，Marker 字段全部填充为 1，因此 Open 消息使用的就是这种全 1 模式。一旦 BGP 会话协商完成，如果两台设备就某种认证方法达成一致，Marker 字段就会承担起认证的额外角色。此时，BGP 设备不再查找全 1 的 Marker 字段，而是查找使用商定认证方法生成的模式。检测到该模式既能使设备保持同步，又能确保消息是真实可信的。

In extreme cases, BGP peers may be unable to maintain synchronization, and if so, a Notification message is generated and the session is closed. This will also happen if the Marker field contains the wrong data when authentication is enabled.

在极端情况下，BGP 对等体可能无法维持同步；如果发生这种情况，就会生成一条 Notification 消息并关闭会话。当启用认证但 Marker 字段包含错误数据时，也会发生这种情况。

> **KEY CONCEPT** All four BGP message types use a general message format that contains three fixed header fields—Marker, Length, and Type—and room for a message body that differs for each message type. The large Marker field is used to denote the start of a new BGP message, and it is also used to facilitate the BGP authentication method.
>
> **核心概念** 所有四种 BGP 消息类型都使用同一种通用消息格式，包含三个固定长度的首部字段——Marker、Length 和 Type——以及用于放置因消息类型而异的消息主体的空间。较大的 Marker 字段用于标识一条新 BGP 消息的开始，同时也用于辅助实现 BGP 的认证方法。

## BGP Connection Establishment: Open Messages / BGP 连接建立：Open 消息

Before a BGP session can be used to exchange routing information, a connection must first be established between BGP peers. This process begins with the creation of a TCP connection between the devices. Once this is done, the BGP devices will attempt to create a BGP session by exchanging BGP Open messages.

在 BGP 会话可以用于交换路由信息之前，必须先在 BGP 对等体之间建立连接。这一过程始于设备之间创建 TCP 连接。完成这一步后，BGP 设备将尝试通过交换 BGP Open 消息来创建 BGP 会话。

### BGP Open Message Functions / BGP Open 消息的功能

The Open message has two main purposes. The first is identification and initiation of a link between the two devices; it allows one peer to tell the other, “I am a BGP speaker named X on AS Y, and I want to start exchanging BGP information with you.” The second is the negotiation of session parameters. These are the terms by which the BGP session will be conducted. One important parameter negotiated using Open messages is the method that each device wants to use for authentication. The importance of BGP means that authentication is essential in order to prevent bad information or a malicious person from disrupting routes.

Open 消息有两个主要目的。第一个是标识双方并启动两台设备之间的链路；它允许一个对等体告诉另一个对等体：“我是 AS Y 上名为 X 的 BGP 发言人，我想开始与你交换 BGP 信息。”第二个是协商会话参数，即进行 BGP 会话所要遵循的条件。使用 Open 消息协商的一个重要参数是每台设备希望用于认证的方法。BGP 的重要性决定了认证至关重要，以防止错误信息或恶意攻击者破坏路由。

Each BGP receiving an Open message processes it. If the message’s contents are acceptable, including the parameters the other device wants to use, it responds with a Keepalive message as an acknowledgment. Each peer must send an Open message and receive a Keepalive acknowledgment for the BGP link to be initialized. If either is not willing to accept the terms of the Open message, the link is not established. In that case, a Notification message may be sent to convey the nature of the problem.

每个收到 Open 消息的 BGP 设备都会对其进行处理。如果消息内容（包括对方设备希望使用的参数）可以接受，它就会回复一条 Keepalive 消息作为确认。每个对等体都必须发送一条 Open 消息并收到一条 Keepalive 确认，BGP 链路才能完成初始化。如果任何一方不愿意接受 Open 消息中的条件，链路就不会建立。在这种情况下，可能会发送一条 Notification 消息以说明问题的性质。

### BGP Open Message Format / BGP Open 消息格式

The specific format for BGP Open messages is shown in Table 40-5 and Figure 40-3.

BGP Open 消息的具体格式如表 40-5 和图 40-3 所示。

![Table 40-5: BGP Open Message Format](images/table_40_5.png)

![Table 40-5: BGP Open Message Format (continued)](images/table_40_5_cont.png)

![Table 40-6: BGP Open Message Optional Parameters](images/table_40_6.png)

BGP Open messages currently use only one optional parameter: Authentication Information. Its Parameter Value subfield contains a one-byte Authentication Code sub-subfield, which specifies the type of authentication a device wishes to use. Following this is a variable-length Authentication Data sub-subfield. The Authentication Code specifies how authentication is to be performed, including the meaning of the Authentication Data field, and the manner in which Marker fields are to be calculated.

BGP Open 消息目前只使用一个可选参数：认证信息（Authentication Information）。它的“参数值”（Parameter Value）子字段包含一个 1 字节的“认证代码”（Authentication Code）次级子字段，用于指定设备希望使用的认证类型。其后是一个可变长度的“认证数据”（Authentication Data）次级子字段。认证代码规定了认证应当如何执行，包括认证数据字段的含义以及 Marker 字段的计算方式。

> **KEY CONCEPT** BGP sessions begin with each peer in a connection sending the other a BGP Open message. The purpose of this message is to establish contact between devices, identify the sender of the message and its AS, and negotiate important parameters that dictate how the session will be conducted.
>
> **核心概念** BGP 会话始于连接中的每个对等体向对方发送一条 BGP Open 消息。该消息的目的是在设备之间建立联系，标识消息发送方及其所在的 AS，并协商决定会话如何进行的重要参数。

![Figure 40-3: BGP Open message format / 图 40-3：BGP Open 消息格式](images/fig_40_3.png)

## BGP Route Information Exchange: Update Messages / BGP 路由信息交换：Update 消息

Once BGP speakers have made contact and a link has been established using Open messages, the devices begin the actual process of exchanging routing information. Each BGP router uses the BGP decision process described earlier in this chapter to select certain routes to be advertised to its peer. This information is then placed into BGP Update messages, which are sent to every BGP device for which a session has been established. These messages are the way that network reachability knowledge is propagated around the internetwork.

一旦 BGP 发言人取得联系并使用 Open 消息建立了链路，设备就开始实际交换路由信息的过程。每台 BGP 路由器都使用本章前面描述的 BGP 决策过程来选择要向其对等体通告的特定路由。然后，这些信息被放入 BGP Update 消息中，发送到每一个已建立会话的 BGP 设备。这些消息正是网络可达性信息在整个互连网络中传播的方式。

### BGP Update Message Contents / BGP Update 消息的内容

Each Update message contains either one or both of the following:

每条 Update 消息包含以下一项或两项内容：

- **Route Advertisement** The characteristics of a single route.
- **路由通告（Route Advertisement）**：单条路由的特征信息。

- **Route Withdrawal** A list of networks that are no longer reachable.
- **路由撤销（Route Withdrawal）**：不再可达的网络列表。

Only one route can be advertised in an Update message, but several can be withdrawn. This is because withdrawing a route is simple; it requires just the address of the network for which the route is being removed. In contrast, a route advertisement requires a fairly complex set of path attributes to be described, which takes up a significant amount of space. (Note that it is possible for an Update message to specify only withdrawn routes and not advertise a route at all.)

一条 Update 消息中只能通告一条路由，但可以撤销多条路由。这是因为撤销路由很简单，只需要提供被移除路由所属网络的地址即可。相比之下，通告一条路由需要描述一组相当复杂的路径属性，这会占用大量空间。（请注意，一条 Update 消息也可以只指定撤销的路由，而完全不通告任何新路由。）

### BGP Update Message Format / BGP Update 消息格式

Because of the amount of information it contains and the complexity of that information, BGP Update messages use one of the most complicated structures in TCP/IP. The basic structure of the message is described in Table 40-7 and illustrated in Figure 40-4. As you can see in that table, several of the fields have their own substructure. The Path Attributes field has a complex substructure, which I have shown separately in other tables.

由于包含的信息量巨大且结构复杂，BGP Update 消息采用了 TCP/IP 中最复杂的结构之一。该消息的基本结构如表 40-7 所述，并由图 40-4 进行图示说明。如表中所示，有几个字段还拥有自己的子结构。Path Attributes（路径属性）字段的子结构尤为复杂，我已经在其他表格中单独展示。

![Table 40-7: BGP Update Message Format](images/table_40_7.png)

![Table 40-8: BGP Update Message Path Attributes](images/table_40_8.png)

![Figure 40-4: BGP Update message format. This diagram shows the complete BGP Update message format, including a set of withdrawn routes, path attributes, and NLRI entries. The exploded view shows the substructure of the Attribute Type subfield of the Path Attributes, as described in Tables 40-9 and 40-10. / 图 40-4：BGP Update 消息格式。此图展示了完整的 BGP Update 消息格式，包括一组被撤销的路由、路径属性和 NLRI 条目。放大视图显示了路径属性中 Attribute Type 子字段的子结构，详见表 40-9 和表 40-10。](images/fig_40_4.png)

Table 40-9 shows the structure of the Attribute Flags sub-subfield of the Attribute Type subfield of the Path Attributes field. This subfield contains a set of flags that describe the nature of the attribute and how to process it. You may need to refer to the path attributes description in the “BGP Path Attributes and Algorithm Overview” section earlier in this chapter to make sense of these flags.

表 40-9 展示了 Path Attributes 字段中 Attribute Type 子字段下的 Attribute Flags（属性标志）次级子字段的结构。该子字段包含一组标志，用于描述属性的性质以及如何处理该属性。你可能需要参阅本章前面“BGP Path Attributes and Algorithm Overview”（BGP 路径属性与算法概述）一节中对路径属性的描述，才能理解这些标志的含义。

![Table 40-9: BGP Update Message Attribute Flags](images/table_40_9.png)

The Attribute Type Code sub-subfield of the Attribute Type subfield of the Path Attributes field contains a number that identifies the attribute type. Table 40-10 shows the current values.

Path Attributes 字段中 Attribute Type 子字段下的 Attribute Type Code（属性类型代码）次级子字段包含一个用于标识属性类型的数字。表 40-10 列出了当前的取值。

![Table 40-10: BGP Update Message Attribute Type Codes](images/table_40_10.png)

It may seem confusing that there can be more than one prefix in the Network Layer Reachability Information (NLRI) field, even though I said earlier that an Update message advertises only one route. There is, in fact, no inconsistency here. A single route may be associated with more than one networks; to put it another way, multiple networks may have the same path and path attributes. In that case, specifying multiple network prefixes in the same Update message is more efficient than generating a new one for each network.

虽然我前面说过一条 Update 消息只能通告一条路由，但网络层可达性信息（NLRI）字段中却可以包含多个前缀，这看起来可能让人困惑。事实上，这里并不存在矛盾。单条路由可以与多个网络相关联；换句话说，多个网络可能拥有相同的路径和路径属性。在这种情况下，在同一条 Update 消息中指定多个网络前缀，比为每个网络单独生成一条新消息更加高效。

> **KEY CONCEPT** The most important message type in BGP is the Update message, which is used to send detailed information about routes between BGP devices. It uses a complex structure that allows a BGP speaker to efficiently specify new routes, update existing ones, and withdraw routes that are no longer valid. Each message may include the full description of one existing route and may also withdraw from use a list of multiple routes.
>
> **核心概念** BGP 中最重要的消息类型是 Update 消息，它用于在 BGP 设备之间发送有关路由的详细信息。它使用一种复杂的结构，使 BGP 发言人能够高效地指定新路由、更新现有路由以及撤销不再有效的路由。每条消息可以包含一条现有路由的完整描述，同时还可以撤销一个由多条路由组成的列表。

## BGP Connectivity Maintenance: Keepalive Messages / BGP 连通性维护：Keepalive 消息

Once a BGP connection is established using Open messages, BGP peers will initially use Update messages to send each other a large amount of routing information. They will then settle into a routine in which the BGP session is maintained, but Update messages are sent only when needed. Since these updates correspond to route changes, and route changes are normally infrequent, this means many seconds may elapse between the receipt of consecutive Update messages.

一旦使用 Open 消息建立了 BGP 连接，BGP 对等体最初会使用 Update 消息互相发送大量路由信息。随后它们会进入常态运行阶段：保持 BGP 会话处于打开状态，但只在需要时才发送 Update 消息。由于这些更新对应于路由变化，而路由变化通常并不频繁，这意味着收到两条连续 Update 消息之间可能会间隔很多秒。

### The BGP Hold Timer and Keepalive Message Interval / BGP 保持定时器与 Keepalive 消息间隔

While a BGP peer is waiting to hear the next Update message, it remains sort of like a person who has been put on hold on the telephone. Now seconds may not seem like much to us, but to a computer, they are a very long time. Like you, a BGP speaker that is put on hold for too long might become impatient and might start to wonder if maybe the other guy hung up. Computers don’t get offended at being put on hold, but they might wonder if perhaps a problem arose that led to the connection being interrupted.

当 BGP 对等体正在等待下一条 Update 消息时，它的状态有点像在电话中被要求“请稍候”的人。几秒钟对我们来说可能不算什么，但对计算机来说却是非常长的时间。和你一样，被晾得太久的 BGP 发言人可能会失去耐心，并开始怀疑对方是不是挂断了电话。计算机不会因为被要求等待而生气，但它们可能会怀疑是否出现了导致连接中断的问题。

To keep track of how long it has been on hold, each BGP device maintains a special hold timer. This hold timer is set to an initial value each time its peer sends a BGP message. The timer then counts down until the next message is received, and then it is reset. If the hold timer ever expires, the connection is assumed to have been interrupted and the BGP session is terminated.

为了跟踪自己已经等待了多长时间，每台 BGP 设备都维护着一个专门的保持定时器（hold timer）。每当对等体发送一条 BGP 消息时，该保持定时器都会被设为初始值，然后开始倒计时，直到收到下一条消息时再重新复位。如果保持定时器最终超时，设备就会假定连接已经中断，并终止 BGP 会话。

The length of the hold timer is negotiated as part of session setup using Open messages. It must be at least three seconds long, or may be negotiated as a value of zero. If zero, the hold timer is not used; this means the devices are infinitely patient and don’t care how much time elapses between messages.

保持定时器的时长在会话建立过程中通过 Open 消息协商确定。它必须至少为 3 秒，或者也可以协商为 0。如果为 0，则表示不使用保持定时器；这意味着设备具有无限的耐心，不在乎消息之间间隔了多长时间。

To ensure that the timer doesn’t expire even when no Update messages need to be sent for a long while, each peer periodically sends a BGP Keepalive message. The name says it all: The message just keeps the BGP connection alive. The rate at which Keepalive messages is sent depends on the implementation, but the standard recommends that they be sent with an interval of one-third the value of the hold timer. So if the hold timer has a value of three seconds, each peer sends a Keepalive message every second (unless it needs to send some other message type in that second). To prevent excess bandwidth use, Keepalive messages must be sent no more often than once per second, so that is the minimum interval, even if the hold timer is shorter than three seconds.

为了确保即使在很长一段时间内不需要发送 Update 消息时定时器也不会超时，每个对等体都会定期发送一条 BGP Keepalive 消息。正如其名，这条消息只是为了保持 BGP 连接存活。Keepalive 消息的发送速率取决于具体实现，但标准建议以保持定时器取值三分之一的间隔发送。因此，如果保持定时器的值为 3 秒，每个对等体就会每秒发送一条 Keepalive 消息（除非它在那一秒内需要发送其他类型的消息）。为了防止过度占用带宽，Keepalive 消息的发送频率不得高于每秒一次，因此即使保持定时器短于 3 秒，1 秒也是最小间隔。

### BGP Keepalive Message Format / BGP Keepalive 消息格式

The point of a Keepalive message is the message itself; there’s no data to be communicated. In fact, we want to keep the message short and sweet. Thus, it is really a dummy message that contains only a BGP header—a nice change after that incredibly long Update message format! The format of the Keepalive message is shown in Table 40-11 and Figure 40-5.

Keepalive 消息的意义就在于消息本身，没有需要传递的数据。事实上，我们希望这条消息越简短越好。因此，它实际上只是一条包含 BGP 首部的虚设（dummy）消息——在看完那条长得令人难以置信的 Update 消息格式之后，这真是一个令人愉快的改变！Keepalive 消息的格式如表 40-11 和图 40-5 所示。

![Table 40-11: BGP Keepalive Message Format](images/table_40_11.png)

![Figure 40-5: BGP Keepalive message format / 图 40-5：BGP Keepalive 消息格式](images/fig_40_5.png)

There is also a special use for Keepalive messages: They acknowledge the receipt of a valid Open message during the initial BGP session setup.

Keepalive 消息还有一个特殊用途：在初始建立 BGP 会话期间，它们用于确认收到了一条有效的 Open 消息。

> **KEY CONCEPT** BGP Keepalive messages are sent periodically during idle periods when no real information needs to be sent between connected BGP speakers. They serve only to keep the session alive, and thus contain only a BGP header and no data.
>
> **核心概念** 在已连接的 BGP 发言人之间没有实际信息需要发送的空闲期间，会定期发送 BGP Keepalive 消息。它们的作用仅仅是保持会话存活，因此只包含 BGP 首部，不包含任何数据。

## BGP Error Reporting: Notification Messages / BGP 差错报告：Notification 消息

Once established, a BGP session will remain open for a considerable period of time, allowing routing information to be exchanged between devices on a regular basis. During the course of operation, certain error conditions may crop up that may interfere with normal communication between BGP peers.

一旦建立起来，BGP 会话将会保持打开相当长的一段时间，使设备之间能够定期交换路由信息。在运行过程中，可能会出现某些错误条件，从而干扰 BGP 对等体之间的正常通信。

### BGP Notification Message Functions / BGP Notification 消息的功能

Some of the error conditions that arise are serious enough that the BGP session must be terminated. When this occurs, the device detecting the error will inform its peer of the nature of the problem by sending it a BGP Notification message, and then it will close the connection.

某些出现的错误条件非常严重，以至于必须终止 BGP 会话。当这种情况发生时，检测到错误的设备会向其对等体发送一条 BGP Notification 消息，告知对方问题的性质，然后关闭连接。

Of course, having someone tell you, “I found an error, so I quit” is not of much value. Therefore, the BGP Notification message contains a number of fields that provide information about the nature of the error that caused the message to be sent. This includes a set of primary error codes as well as subcodes within some of these error codes. Depending on the nature of the error, an additional data field may also be included to aid in diagnosing the problem.

当然，如果只是有人告诉你“我发现了一个错误，所以我退出了”，这并没有太大价值。因此，BGP Notification 消息包含多个字段，用于提供导致发送该消息的错误的性质信息，包括一组主错误代码（error code）以及其中某些错误代码下的子代码（subcode）。根据错误的性质，还可能包含一个额外的数据字段，以帮助诊断问题。

In addition to the use of Notification messages to convey the occurrence of an error, this message type is also used for other purposes. For example, one may be sent if two devices cannot agree on how to negotiate a session, which isn’t, strictly speaking, an error. A Notification message is also used to allow a device to tear down a BGP session for reasons that have nothing to do with an error.

除了用于传达错误发生之外，Notification 消息类型还用于其他目的。例如，如果两台设备无法就如何协商会话达成一致，也可能会发送一条 Notification 消息，而这严格来说并不算一个错误。此外，Notification 消息也用于允许设备出于与错误无关的原因主动拆除 BGP 会话。

### BGP Notification Message Format / BGP Notification 消息格式

The format for the BGP Notification messages is detailed in Table 40-12 and illustrated in Figure 40-6.

BGP Notification 消息的格式如表 40-12 所示，并由图 40-6 进行图示说明。

![Table 40-12: BGP Notification Message Format](images/table_40_12.png)

![Figure 40-6: BGP Notification message format / 图 40-6：BGP Notification 消息格式](images/fig_40_6.png)

Tables 40-13 and 40-14 show the values permitted for the Error Code and Error Subcode fields, respectively, and thus provide a good summary of the types of errors that Notification messages can report. They also demonstrate the other nonerror uses of the message type.

表 40-13 和表 40-14 分别展示了 Error Code（错误代码）和 Error Subcode（错误子代码）字段所允许的值，从而很好地总结了 Notification 消息能够报告的错误类型。它们也展示了该消息类型的其他非错误用途。

![Table 40-13: BGP Notification Message Error Codes](images/table_40_13.png)

![Table 40-14: BGP Notification Message Error Subcodes](images/table_40_14.png)

![Table 40-14: BGP Notification Message Error Subcodes (continued)](images/table_40_14_cont.png)

Note that, perhaps ironically, no mechanism exists to report an error in a Notification message itself. This is likely because the connection is normally terminated after such a message is sent.

请注意，或许有些讽刺的是，并不存在用来报告 Notification 消息本身发生错误的机制。这很可能是因为在发送此类消息之后，连接通常就已经终止了。

> **KEY CONCEPT** BGP Notification messages are used for error reporting between BGP peers. Each message contains an Error Code field that indicates what type of problem occurred. For certain Error Code fields, an Error Subcode field provides additional details about the specific nature of the problem. Despite these field names, Notification messages are also used for other types of special nonerror communication, such as terminating a BGP connection.
>
> **核心概念** BGP Notification 消息用于在 BGP 对等体之间报告差错。每条消息都包含一个 Error Code 字段，用于指示发生了哪种类型的问题。对于某些 Error Code 字段，Error Subcode 字段会提供有关问题具体性质的更多细节。尽管有这些字段名称，Notification 消息也用于其他类型的特殊非错误通信，例如终止 BGP 连接。

# Chapter 41: Other Routing Protocols / 第 41 章：其他路由协议

The Routing Information Protocol (RIP), Open Shortest Path First (OSPF), and Border Gateway Protocol (BGP)—detailed in the preceding chapters—are the three most well-known routing protocols used in the TCP/IP protocol suite. But there are several other TCP/IP routing protocols, and they fall into one of two categories. Some protocols are no longer in use today but are nevertheless interesting from a historical perspective. Others are proprietary RIP and OSPF alternatives that you may occasionally encounter in today’s networking world.

前面各章详细介绍的路由信息协议（RIP）、开放最短路径优先（OSPF）和边界网关协议（BGP）是 TCP/IP 协议族中最著名的三种路由协议。不过，还有另外几种 TCP/IP 路由协议，它们可以归为两类：其中一些协议如今已不再使用，但从历史角度来看仍然很有趣；另一些则是专有的 RIP 和 OSPF 替代协议，你在当今的网络世界中偶尔可能还会遇到。

In this chapter, I provide a brief description of five additional TCP/IP routing protocols. I begin with a look at two obsolete interior routing protocols that played an important role in the early Internet: the Gateway-to-Gateway Protocol (GGP) and the HELLO Protocol. I then describe two interior routing protocols (developed by Cisco Systems) that are sometimes seen in the industry today as alternatives to RIP and OSPF: the Interior Gateway Routing Protocol (IGRP) and the Enhanced Interior Gateway Routing Protocol (EIGRP). I conclude with a discussion of the Exterior Gateway Protocol (EGP), the exterior routing protocol that preceded BGP.

在本章中，我将简要介绍另外五种 TCP/IP 路由协议。我首先会介绍两种在早期因特网中发挥过重要作用、现已废弃的内部路由协议：网关到网关协议（GGP）和 HELLO 协议。接着，我将描述两种由思科系统公司（Cisco Systems）开发的、在当今业界有时被用作 RIP 和 OSPF 替代方案的内部路由协议：内部网关路由协议（IGRP）和增强型内部网关路由协议（EIGRP）。最后，我将讨论外部网关协议（EGP），它是 BGP 之前的外部路由协议。

## TCP/IP Gateway-to-Gateway Protocol (GGP) / TCP/IP 网关到网关协议（GGP）

In Chapter 37, I described the evolution of TCP/IP routing architectures. The modern Internet is based on the concept of independent autonomous systems (ASes), which run interior routing protocols within them and exterior routing protocols between them. The early Internet, however, was somewhat simpler. It consisted of a relatively small number of core routers that carried detailed information about the Internet as a whole, as well as noncore routers that knew only partial information about the whole internetwork and were located around the core.

在第 37 章中，我描述了 TCP/IP 路由体系结构的演变。现代因特网建立在独立的自治系统（AS）概念之上，AS 内部运行内部路由协议，AS 之间运行外部路由协议。然而，早期的因特网要简单一些。它由相对较少的核路由器（core router，携带整个因特网的详细信息）以及位于核心周围的非核心路由器（noncore router，仅了解整个互连网络的部分信息）组成。

These core routers used a special routing protocol to communicate called the Gateway-to-Gateway Protocol (GGP). Bolt, Beranek, and Newman, one of the pioneers of the Internet and TCP/IP, originally developed GGP in the early 1980s. It was documented in RFC 823, “The DARPA Internet Gateway,” published September 1982. This protocol is now obsolete, but it played an important role in the early Internet by introducing certain concepts that developers used in later routing protocols.

这些核心路由器使用一种称为网关到网关协议（GGP）的专用路由协议进行通信。因特网和 TCP/IP 的先驱之一 Bolt, Beranek, and Newman 公司最初于 20 世纪 80 年代初开发了 GGP。它被记录在 1982 年 9 月发布的 RFC 823《The DARPA Internet Gateway》中。该协议如今已经废弃，但它在早期因特网中发挥了重要作用，引入了后来开发者在各种路由协议中所沿用的一些概念。

GGP is similar in general operation to RIP (described in Chapter 38) in that it uses a distance-vector algorithm to determine the best routes between devices. Like RIP, the metric is a simple hop count, so GGP will select a route with the shortest number of hops. Although you have seen that hop count is not always the best metric of cost for a router in RIP, it was actually a pretty good method of route determination back then. This is because the early Internet used both computers and links that would be considered glacially slow by today’s standards, thereby making each hop fairly expensive (in terms of the time required to send data) compared to modern routing.

GGP 的常规运行方式与 RIP（第 38 章已介绍）相似，因为它使用距离矢量（distance-vector）算法来确定设备之间的最佳路由。与 RIP 一样，它的度量值是简单的跳数（hop count），因此 GGP 会选择跳数最少的路由。虽然你已经知道在 RIP 中跳数并不总是衡量路由器开销的最佳度量值，但在当时，它实际上是一种相当不错的路由确定方法。这是因为早期因特网所使用的计算机和链路按今天的标准来看都慢得像蜗牛一样，因此与现代路由相比，每一跳的开销（就发送数据所需的时间而言）都相当昂贵。

A router using GGP initially starts out in a null state. It then tests the status of its local networks by seeing if it can send and receive messages on the network. Every 15 seconds, the router sends a GGP Echo message to each of its neighbors. If the neighbor receives the message, it responds with a GGP Echo Reply message. The router sending the Echo messages considers the neighbor up if it receives replies to a certain percentage of messages (the default is 50 percent).

使用 GGP 的路由器最初处于空状态（null state）。然后，它通过查看是否能在网络上发送和接收消息来测试其本地网络的状态。每隔 15 秒，路由器会向它的每个邻居发送一条 GGP Echo（回送）消息。如果邻居收到该消息，就会回复一条 GGP Echo Reply（回送应答）消息。如果收到一定百分比（默认值为 50%）的消息回复，发送 Echo 消息的路由器就认为该邻居处于正常活动（up）状态。

> **NOTE** These messages serve a similar function to the Internet Control Message Protocol version 4 (ICMPv4) Echo and Echo Reply messages (described in Chapter 33), but are not the same.
>
> **注意** 这些消息所起的作用与第 33 章介绍的网际控制消息协议第 4 版（ICMPv4）的 Echo 和 Echo Reply 消息相似，但它们并不是同一种消息。

Actual routing information is communicated by sending GGP Routing Update messages. These are similar in nature to RIP Response messages used in RIP. Each Routing Update message contains the information in the sending router’s routing table, which specifies the networks the router can reach and what the cost (in hops) will be for each.

实际的路由信息是通过发送 GGP Routing Update（路由更新）消息来传递的。这些消息在性质上类似于 RIP 中使用的 RIP Response 消息。每条 Routing Update 消息都包含发送方路由器路由表中的信息，其中指明了该路由器可以到达的网络以及到达每个网络的开销（以跳数计）。

A router that receives a Routing Update message knows that it can reach the router that sent the update. Because of that, it can reach all of the other routers’ reachable networks at the cost of an additional hop. The router uses the information to update its own internal tables of destinations and metrics, and then it sends out its own Routing Update on its own attached networks. This way, it can propagate the information it acquired from other routers on its own networks. This process continues until eventually, routes to all GGP routers spreads across the internetwork, just as this process occurs in RIP.

收到 Routing Update 消息的路由器知道它可以到达发送该更新的路由器。因此，它只需额外付出 1 跳的开销，就能到达对方所能到达的所有网络。路由器利用这些信息更新自己内部的目的地和度量值表，然后在自己相连的网络上发出自己的 Routing Update。这样，它就可以将从其他路由器获取的信息传播到自己的网络上。这一过程会持续进行，直到最终到达所有 GGP 路由器的路由传播到整个互连网络，正如 RIP 中的过程一样。

One interesting difference between GGP and RIP is that in GGP networks and costs aren’t sent in pairs. Instead, a GGP router sends its routing table in groups. If it has three networks it can communicate with directly at a cost of 1, it sends those in a group with a distance value of 1. Next, if the GGP router has a few networks it can reach at a cost of 2, it sends those in a group with a distance value of 2, and so on.

GGP 和 RIP 之间一个有趣的区别是，在 GGP 中，网络和开销并不是成对发送的。相反，GGP 路由器是分组发送其路由表的。如果它有三个可以直接通信、开销为 1 的网络，它就会把这三个网络放在一个距离值为 1 的组中发送。接着，如果该 GGP 路由器还有几个开销为 2 可达的网络，它就会把它们放在一个距离值为 2 的组中发送，依此类推。

Another difference is that GGP Routing Update messages are acknowledged. Each Routing Update message is sent with a sequence number, which ensures that out-of-date information is not propagated. If the Routing Update is received and it has a new sequence number (indicating that it contains recent information), the router processing returns a GGP Acknowledgment message to the originator. If the sequence number indicates the message is stale, a Negative Acknowledgment is sent instead and the message is discarded.

另一个区别是，GGP 的 Routing Update 消息需要确认。每条 Routing Update 消息在发送时都带有一个序列号（sequence number），以确保不会传播过时的信息。如果收到的 Routing Update 具有新的序列号（表明它包含最新信息），处理该消息的路由器就会向发送方返回一条 GGP Acknowledgment（确认）消息。如果序列号表明该消息已经过时，则会改发一条 Negative Acknowledgment（否定确认）消息，并将该消息丢弃。

As a distance-vector algorithm using hop count as a metric, GGP shared most of the same pros and cons as RIP. It had simplicity on its side, but it had numerous problems such as slow convergence and the counting to infinity issue. GGP was a much more rudimentary protocol than RIP, however, and did not include many of the features included in RIP to handle such issues, such as split horizon. GGP was also limited to unsubnetted classful networks, due to its age.

作为一种使用跳数作为度量值的距离矢量算法，GGP 与 RIP 有着大部分相同的优缺点。它的优点是简单，但也存在诸多问题，例如收敛速度慢以及计数到无穷大（counting to infinity）问题。不过，GGP 是一个比 RIP 原始得多的协议，它不包含 RIP 中用来处理这类问题的许多特性，例如水平分割（split horizon）。由于年代久远，GGP 还仅限于未划分子网的分类（classful）网络。

When Internet architecture moved to the use of ASes, GGP was obsoleted. While it was an important part of TCP/IP history, it is today not formally considered a part of the TCP/IP protocol suite.

当因特网体系结构转向使用 AS 之后，GGP 就被废弃了。虽然它是 TCP/IP 历史上的重要组成部分，但如今它已不被正式视为 TCP/IP 协议族的一部分。

> **KEY CONCEPT** The Gateway-to-Gateway Protocol (GGP) was used to communicate route information between core routers on the early Internet. It is a distance-vector protocol that operates in a manner that’s very similar to RIP. Each router periodically sends out its routing table to neighboring routers so that each router can learn the cost, in hops, to reach every network in the AS. GGP is now considered a historical protocol and is no longer part of TCP/IP.
>
> **核心概念** 网关到网关协议（GGP）曾用于在早期因特网的核心路由器之间传递路由信息。它是一种距离矢量协议，其运行方式与 RIP 非常相似。每台路由器会定期向相邻路由器发送自己的路由表，以便每台路由器都能了解到达 AS 中每个网络所需的跳数开销。GGP 现在被视为一个历史协议，不再是 TCP/IP 的一部分。

## The HELLO Protocol (HELLO) / HELLO 协议（HELLO）

The TCP/IP Internet as we know it today evolved over the course of decades. It began as an experimental research project started by the United States Defense Advanced Research Projects Agency (DARPA or ARPA). Called the ARPAnet, the project grew through the addition of other networks, such as the important NSFnet developed by the National Science Foundation (NSF). The NSFnet backbone grew over the course of many years and was instrumental to the eventual creation of the modern Internet.

我们今天所熟知的 TCP/IP 因特网历经数十年的演变才发展起来。它最初是美国国防高级研究计划局（DARPA 或 ARPA）启动的一个实验性研究项目。该项目名为 ARPAnet，随着其他网络（例如美国国家科学基金会（NSF）开发的重要网络 NSFnet）的加入而不断壮大。NSFnet 主干网在多年间不断扩展，对现代因特网的最终诞生起到了至关重要的作用。

The original NSFnet backbone consisted of six Digital Equipment Corporation (absorbed by Compaq years ago) LSI-11 computers located across the United States. These computers ran special software that was colloquially called “fuzzball.” This software enabled the computers to function as routers. These fuzzball routers connected various networks to the NSFnet and the ARPAnet.

最初的 NSFnet 主干网由分布在美国各地的六台数字设备公司（DEC，多年前已被康柏收购）的 LSI-11 计算机组成。这些计算机运行着一种被人们戏称为“毛球”（fuzzball）的专用软件。该软件使这些计算机能够作为路由器发挥作用。这些 fuzzball 路由器将各种网络连接到 NSFnet 和 ARPAnet。

The six NSFnet routers worked as an AS, and like any AS, used an interior routing protocol to exchange routing information. The routing protocol used in these early routers was called the HELLO Protocol. Developed in the early 1980s, it was documented in RFC 891, “DCN Local-Network Protocols,” which was published in December 1983. The name HELLO is capitalized, but it is not an acronym; it simply refers to the word hello, because the protocol uses messages that are sort of analogous to the routers greeting each other.

这六台 NSFnet 路由器作为一个 AS 运行，并且像任何 AS 一样，使用一种内部路由协议来交换路由信息。这些早期路由器中使用的路由协议称为 HELLO 协议。它开发于 20 世纪 80 年代初，并记录在 1983 年 12 月发布的 RFC 891《DCN Local-Network Protocols》中。HELLO 这个名称全部大写，但它并不是首字母缩略词；它只是指英文单词“hello”（你好），因为该协议使用的消息有点类似于路由器在互相打招呼。

> **NOTE** The OSPF routing protocol has a message type called Hello. The use of these messages is sometimes referred to as the Hello protocol. OSPF is not directly related to the HELLO Protocol described in this section, other than the fact that an AS could use both protocols for routing. OSPF may have borrowed the name Hello from the HELLO Protocol.
>
> **注意** OSPF 路由协议有一种消息类型也叫 Hello，这些消息的使用有时也被称为 Hello 协议。除了一个 AS 可以同时使用这两种协议进行路由之外，OSPF 与本节介绍的 HELLO 协议并没有直接关系。OSPF 可能是从 HELLO 协议中借用了“Hello”这个名称。

The HELLO Protocol uses a distance-vector algorithm, like RIP and GGP. What’s interesting about it, however, is that unlike RIP and GGP, HELLO does not use hop count as a metric. Instead, it attempts to select the best route by assessing network delays and choosing the path with the shortest delay.

与 RIP 和 GGP 一样，HELLO 协议也使用距离矢量算法。然而有趣的是，与 RIP 和 GGP 不同，HELLO 不使用跳数作为度量值。相反，它试图通过评估网络延迟并选择延迟最短的路径来选取最佳路由。

One of the key jobs of routers that use HELLO is to compute the time delay required to send and receive datagrams to and from its neighbors. On a regular basis, routers exchange HELLO messages that contain clock and timestamp information. By using a special algorithm to compare the clock value and timestamp in the message to its own clock, a receiving device can compute an estimate for the amount of time it takes to send a datagram over the link.

使用 HELLO 的路由器的关键任务之一是计算向其邻居发送数据报以及从邻居接收数据报所需的时间延迟。路由器会定期交换包含时钟和时间戳信息的 HELLO 消息。接收设备利用一种专用算法将消息中的时钟值和时间戳与自己的时钟进行比较，从而估算出通过该链路发送一个数据报所需的时间。

Like RIP and GGP messages, HELLO messages also contain routing information in the form of pairs of destinations and metrics. These represent places that the sending router is able to reach and a cost to communicate with each one. However, in HELLO, the metric is an estimate of the round-trip delay cost for each destination. This information is added to the computed round-trip delay time for the link over which the message was received, and it is used to update the receiving router’s own routing table.

与 RIP 和 GGP 消息类似，HELLO 消息也以“目的地—度量值”对的形式包含路由信息。它们代表了发送方路由器能够到达的地方以及与每个地方通信的开销。不过，在 HELLO 中，该度量值是到达每个目的地的往返延迟（round-trip delay）开销估计值。接收方会将这一信息与收到该消息的链路的往返延迟计算值相加，然后用来更新自己的路由表。

This seems a bit confusing, but is really similar to the way a hop-count distance-vector protocol like RIP works. Router A, which is using RIP to receive an RIP Response message from Router B, knows it can reach every destination Router B can, but at a cost of one extra hop (the hop from Router A to Router B). Similarly, Router A, which receives a HELLO message from Router B, knows it can reach every destination that Router B can, but at an additional cost of the computed delay for the link between Router A and Router B.

这听起来可能有点令人困惑，但实际上与 RIP 这类基于跳数的距离矢量协议的工作方式非常相似。使用 RIP 的路由器 A 从路由器 B 收到一条 RIP Response 消息后，它就知道自己可以到达路由器 B 所能到达的每一个目的地，但开销要多出一跳（即从路由器 A 到路由器 B 的那一跳）。同样，从路由器 B 收到一条 HELLO 消息的路由器 A 也知道自己可以到达路由器 B 所能到达的每一个目的地，但需要加上路由器 A 与路由器 B 之间链路的计算延迟作为额外开销。

In theory, using delay calculations should result in more efficient route selection than simply using a hop-count algorithm, but this comes at the cost of more complexity. This makes HELLO very interesting indeed, especially for a protocol that is more than 20 years old. However, since the latency of a link is often unrelated to its bandwidth, using time delay as a link metric may lead to spurious results.

从理论上讲，使用延迟计算应当能比单纯使用跳数算法得出更高效的路由选择，但这是以更高的复杂度为代价的。这使得 HELLO 显得非常有趣，尤其是对于一个已经有 20 多年历史的协议而言。然而，由于链路的时延往往与其带宽无关，将时间延迟作为链路度量值可能会导致不可靠的结果。

Furthermore, it is normal for the delay on any link to vary over time; for example, if two routes are similar in cost, fluctuations in the delay for each route could result in rapid changes between routes (a phenomenon sometimes called route flapping). Adjustments are needed to the basic overview of the operation of the HELLO Protocol in order to avoid these sorts of problems.

此外，任何链路上的延迟随时间变化都是很正常的；例如，如果两条路由的开销相近，每条路由延迟的波动可能会导致路由器在两条路由之间频繁快速切换（这种现象有时称为路由抖动，route flapping）。为了避免这类问题，需要对 HELLO 协议的基本运行机制进行调整。

Like other early routing protocols, HELLO does not include anything fancy like authentication. Such features were not needed in the early days of the Internet, when the internetworks were small and could easily be controlled. As the Internet grew, newer routing protocols such as RIP eventually replaced HELLO. It is now considered a historical protocol (in other words, obsolete) and is no longer used.

与其他早期路由协议一样，HELLO 不包含像认证这样的高级特性。在因特网早期，互连网络规模很小且易于控制，因此并不需要此类功能。随着因特网的发展，诸如 RIP 之类的更新路由协议最终取代了 HELLO。它现在被视为一个历史协议（换句话说，已废弃），不再使用。

> **KEY CONCEPT** The HELLO Protocol was used on very early routers on the precursors of the Internet to exchange routing information. It is a distance-vector protocol like RIP and GGP, but differs because it uses calculated delay instead of hop count as a metric. Like GGP, it is now considered a historical protocol and is no longer part of TCP/IP.
>
> **核心概念** HELLO 协议曾用于因特网前身网络中的非常早期的路由器，以交换路由信息。它像 RIP 和 GGP 一样属于距离矢量协议，但不同之处在于它使用计算出的延迟而不是跳数作为度量值。与 GGP 一样，它现在被视为一个历史协议，不再是 TCP/IP 的一部分。

## Interior Gateway Routing Protocol (IGRP) / 内部网关路由协议（IGRP）

I greatly prefer universal, open standards to proprietary standards. I explain the reasons why in Chapter 3, which discusses networking standards. I am not alone in this view, and it’s no exaggeration to say that much of the success of TCP/IP and the Internet is tied to the fact that they were both developed, and still are being developed, with the open RFC process.

比起专有标准，我更偏爱通用的开放标准。我在第 3 章讨论网络标准时已经解释了其中的原因。持有这种观点的并不止我一个人，毫不夸张地说，TCP/IP 和因特网的巨大成功在很大程度上归功于它们都是（并且至今仍然是在）通过开放的 RFC 流程开发的。

That said, in certain situations, a proprietary protocol can be a benefit and can even achieve considerable success if a minimum of two factors is true:

话虽如此，在某些情况下，如果至少满足以下两个条件，专有协议也可能是有益的，甚至能取得相当大的成功：

- There is a lack of a suitable open protocol or a gap in the feature coverage of existing open protocols, creating an opportunity for a proprietary protocol to succeed.
- 缺乏合适的开放协议，或者现有开放协议在功能覆盖上存在空白，从而为专有协议的成功创造了机会。

- The proprietary protocol must be either initiated or strongly supported by a big player in the industry. This helps to ensure that other companies will take notice and give the protocol a chance to become a standard.
- 该专有协议必须由业内的大型厂商发起或给予大力支持。这有助于确保其他公司予以关注，并给该协议一个成为标准的机会。

This situation arose in the 1980s in the world of routing protocols. At that time, the most popular interior routing protocol was RIP, which does a basically good job, but has a number of limitations and problems that are inherent to the protocol and are not easily resolved. In the mid-1980s, open alternatives like OSPF did not yet exist; even if they had, OSPF is much more complex than RIP and therefore sometimes not a good alternative to it.

20 世纪 80 年代的路由协议领域就出现了这种情况。当时，最流行的内部路由协议是 RIP；它基本上能够胜任工作，但它自身存在一些固有的局限性和问题，并且不容易解决。在 20 世纪 80 年代中期，像 OSPF 这样的开放替代协议尚未出现；而且即便当时已经存在，OSPF 也比 RIP 复杂得多，因此有时并不是一个好的替代方案。

Cisco Systems—definitely one of the big names in networking, internetworking, and routing—decided to develop a new routing protocol that would be similar to RIP but would provide greater functionality and solve some of RIP’s inherent problems. Called the Interior Gateway Routing Protocol (IGRP), it conveniently uses the words gateway and routing in its name, illustrating that these two words are used interchangeably in internetworking standards. Cisco designed it as a replacement for RIP. It is similar in many ways and keeps RIP’s simplicity, one of its key strengths. At the same time, IGRP overcomes two key limitations of RIP: the use of hop count solely as a routing metric and the hop count limit of 15.

思科系统公司（Cisco Systems）——无疑是网络、互连网络和路由领域的一大巨头——决定开发一种新的路由协议，它在外观上与 RIP 类似，但能提供更强大的功能，并解决 RIP 的一些固有问题。该协议被称为内部网关路由协议（IGRP），它的名称恰好同时使用了 gateway（网关）和 routing（路由）这两个词，正好说明了这两个词在互连网络标准中是可以互换使用的。思科将其设计为 RIP 的替代品。它在许多方面与 RIP 相似，并保留了 RIP 的一大核心优势——简单性。与此同时，IGRP 克服了 RIP 的两个关键局限：仅使用跳数作为路由度量值，以及最大跳数限制为 15。

Like RIP, IGRP is a distance-vector routing protocol designed for use with an AS, and thus uses the same basic mechanism for route determination. Each router routinely sends out a message on each attached local network that contains a copy of its routing table. This message contains pairs of reachable networks and costs (metrics) to reach each network. A router receiving this message knows it can reach all the networks in the message as long as it can reach the router that sent the message. It computes the cost to reach those networks by adding what it costs to reach the router that sent the message to the networks’ costs. The routers update their tables accordingly and send this information out in their next routine update. Eventually, each router in the AS will have information about the cost to reach each network in it.

与 RIP 一样，IGRP 是一种专为在 AS 内部使用而设计的距离矢量路由协议，因此它采用相同的基本机制来确定路由。每台路由器都会定期在每个相连的本地网络上发送一条包含其路由表副本的消息。该消息包含“可达网络—到达开销（度量值）”对。收到该消息的路由器知道，只要它能到达发送该消息的路由器，就能到达消息中的所有网络。它通过将到达发送方路由器的开销与各网络的开销相加，来计算到达这些网络的开销。路由器据此更新自己的路由表，并在下一次常规更新中将这些信息发送出去。最终，AS 中的每台路由器都会掌握到达 AS 内每个网络的开销信息。

There’s an important difference between RIP and IGRP, however. RIP allows the cost to reach a network to be expressed only in terms of hop count; IGRP provides a much more sophisticated metric. In IGRP, the overall cost to reach a network is computed based on several individual metrics, including internetwork delay, bandwidth, reliability, and load. An administrator can customize the calculation of cost by setting relative weightings to the component metrics that reflect the priorities of that AS. So, if a particular administrator feels that emphasizing reliability over bandwidth would best minimize route cost, he can do this. Such a system provides tremendous flexibility over the rigid hop-count system of RIP. Unlike RIP, IGRP also does not have an inherent limit of 15 hops between networks.

然而，RIP 和 IGRP 之间存在一个重要区别。RIP 只允许用跳数来表示到达网络的开销；而 IGRP 提供了一种复杂得多的度量值。在 IGRP 中，到达网络的综合开销是根据多项单独的度量指标计算出来的，包括互连网络延迟（delay）、带宽（bandwidth）、可靠性（reliability）和负载（load）。管理员可以通过为各项分量度量指标设置反映该 AS 优先级的相对权重，来自定义开销的计算方式。因此，如果某位管理员认为强调可靠性比强调带宽更能优化路由开销，他完全可以这样做。与 RIP 僵化的跳数机制相比，这种机制提供了极大的灵活性。此外，与 RIP 不同，IGRP 在网络之间也没有 15 跳的固有上限。

To this basic algorithm, IGRP adds a feature called multipath routing. This allows multiple paths between routes to be used automatically, with traffic shared between them. The traffic can either be shared evenly or apportioned unevenly based on the relative cost metric of each path. This provides improved performance and flexibility.

在这一基本算法之上，IGRP 还增加了一项名为多路径路由（multipath routing）的功能。它允许自动使用多条路由路径，并在这些路径之间分担流量。流量既可以平均分配，也可以根据每条路径的相对开销度量值按比例不等分。这提升了网络性能和灵活性。

Since IGRP is a distance-vector protocol like RIP, it shares many of RIP’s algorithmic issues. Unsurprisingly, then, IGRP must incorporate many of the same stability features as RIP, including the use of split horizon, split horizon with poisoned reverse (in certain circumstances), and the employment of hold-down timers. Like RIP, IGRP also uses timers to control how often updates are sent, how long routers are held down, and how long routes are held in the routing table before they expire.

由于 IGRP 像 RIP 一样是一种距离矢量协议，它也面临许多与 RIP 相同的算法问题。因此毫不奇怪，IGRP 必须引入许多与 RIP 相同的稳定性特性，包括使用水平分割、毒性逆转水平分割（在某些情况下）以及保持定时器（hold-down timer）。与 RIP 一样，IGRP 也使用定时器来控制更新的发送频率、路由器处于保持状态的时长，以及路由在过期前在路由表中的保留时间。

Cisco originally developed IGRP for Internet Protocol (IP) networks, and since IP is predominant in the industry, these networks are where it is most often seen. IGRP is not specific to IP, however, and can be used with other internetworking protocols if implemented for them. As you will see, Cisco also used IGRP as the basis for an improved routing protocol called EIGRP, which it developed several years after the original.

思科最初是为网际协议（IP）网络开发 IGRP 的，而且由于 IP 在业界占据主导地位，IGRP 最常出现在 IP 网络中。不过，IGRP 并非专用于 IP，只要针对其他互连网络协议进行相应实现，也可以用于这些协议。正如你将看到的，思科还在几年后以 IGRP 为基础开发了一种改进的路由协议，名为 EIGRP。

> **KEY CONCEPT** In the 1980s, Cisco Systems created the Interior Gateway Routing Protocol (IGRP) as an improvement over the industry standard protocol, RIP. Like RIP, IGRP is a distance-vector protocol, but it includes several enhancements. Most important, it eliminates the 15-hop limit between routers and provides the ability to use metrics other than hop count to determine optimal routes.
>
> **核心概念** 20 世纪 80 年代，思科系统公司创建了内部网关路由协议（IGRP），作为对行业标准协议 RIP 的改进。与 RIP 一样，IGRP 是一种距离矢量协议，但它包含若干增强特性。最重要的是，它消除了路由器之间 15 跳的限制，并提供了使用跳数以外的度量值来确定最佳路由的能力。

## Enhanced Interior Gateway Routing Protocol (EIGRP) / 增强型内部网关路由协议（EIGRP）

As discussed in the previous section, IGRP represented a substantial improvement over RIP, but like any successful company, Cisco was not content to rest on its laurels. Cisco developers knew that IGRP had significant room for improvement, so they set to work on creating a better version of IGRP in the early 1990s. The result was the Enhanced Interior Gateway Routing Protocol (EIGRP).

如上一节所述，IGRP 相比 RIP 有了显著改进，但像任何成功的公司一样，思科并没有满足于现状、止步不前。思科的开发人员知道 IGRP 仍有很大的改进空间，因此他们在 20 世纪 90 年代初着手打造更好版本的 IGRP。其成果就是增强型内部网关路由协议（EIGRP）。

Compared to the original protocol, EIGRP is more of an evolution than a revolution. EIGRP is still a distance-vector protocol, but it is more sophisticated than other distance-vector protocols like IGRP or RIP, and it includes certain features that are more often associated with link-state routing protocols like OSPF than distance-vector algorithms. Also, since the Cisco developers realized that many of the organizations that had decided to use EIGRP would be migrating to it from IGRP, they took special steps to ensure compatibility between the two.

与原始协议相比，EIGRP 更多是一次演进而非革命。EIGRP 仍然是一种距离矢量协议，但它比 IGRP 或 RIP 等其他距离矢量协议更加精密复杂，并且包含某些通常与 OSPF 等链路状态（link-state）路由协议（而非距离矢量算法）相关联的特性。此外，由于思科开发人员意识到许多决定使用 EIGRP 的组织都将从 IGRP 迁移过来，他们还采取了专门措施来确保两者之间的兼容性。

The chief differences between IGRP and EIGRP are not in what they do, but how they do it. In an effort to improve the efficiency and speed of route convergence (that is, to improve the agreement between different routers in the internetwork), EIGRP changes the way that routes are calculated. EIGRP is based on a new route calculation algorithm called the Diffusing Update Algorithm (DUAL), developed at SRI International by Dr. J. J. Garcia-Luna-Aceves.

IGRP 和 EIGRP 之间的主要区别不在于它们“做什么”，而在于它们“怎么做”。为了提高路由收敛的效率和速度（即加快互连网络中不同路由器之间达成一致），EIGRP 改变了路由的计算方式。EIGRP 基于一种名为弥散更新算法（DUAL，Diffusing Update Algorithm）的新型路由计算算法，该算法由 SRI International 的 J. J. Garcia-Luna-Aceves 博士开发。

DUAL differs from a typical distance-vector algorithm primarily in that it maintains more topology information about the internetwork than RIP or IGRP do. It uses this information to automatically select least-cost, loop-free routes between networks. EIGRP uses a metric that combines an assessment of the bandwidth of a link with the total delay to send over the link. (Other metrics are configurable as well, though not recommended.) When a neighboring router sends changed metric information, routes are recalculated and updates sent as needed. DUAL will query neighboring routers for reachability information if needed (for example, if an existing route fails).

DUAL 与典型的距离矢量算法的主要区别在于，它维护的互连网络拓扑信息比 RIP 或 IGRP 更多。它利用这些信息自动选择网络之间开销最小且无环路的路由。EIGRP 使用一种综合了链路带宽评估与链路传输总延迟的度量值（其他度量值也可配置，但并不推荐）。当相邻路由器发送发生变化的度量信息时，路由器会重新计算路由，并根据需要发送更新。如果有必要（例如当某条现有路由失效时），DUAL 会向相邻路由器查询可达性信息。

This “as needed” aspect of operation highlights an important way that EIGRP improves performance over IGRP. EIGRP does not send routine route updates, but instead sends only partial updates as required, thereby reducing the amount of traffic generated between routers. Furthermore, these updates are designed so that only the routers that need the updated information receive them.

这种“按需”运行的特点凸显了 EIGRP 相比 IGRP 提升性能的一个重要方面。EIGRP 不会定期发送常规路由更新，而是仅在需要时发送部分更新（partial update），从而减少了路由器之间产生的流量。此外，这些更新被设计为只发送给确实需要更新信息的路由器。

In order to build the tables of information that it needs to calculate routes, EIGRP requires routers to make and maintain contact with other routers on their local networks. To facilitate this, EIGRP incorporates a neighbor discovery and recovery process. This system involves the exchange of small Hello messages that let routers discover the other routers on the local network and periodically check to see whether they’re reachable. This is very similar to the way the identically named Hello messages are used in OSPF (as described in Chapter 39) and has a low impact on bandwidth use because the messages are small and infrequently sent.

为了构建计算路由所需的信息表，EIGRP 要求路由器与其本地网络上的其他路由器建立并维持联系。为此，EIGRP 纳入了邻居发现与恢复（neighbor discovery and recovery）机制。该机制通过交换小巧的 Hello 消息，使路由器能够发现本地网络上的其他路由器，并定期检查它们是否仍然可达。这与 OSPF（第 39 章已介绍）中同名 Hello 消息的用法非常相似，而且由于消息体积小且发送频率低，对带宽占用的影响很小。

Some of the features in IGRP carry through to its successor, such as the use of split horizon with poisoned reverse for improved stability. In addition to the basic improvements of efficiency and route convergence that accrue from the algorithm itself, EIGRP includes some other features. These include support for Variable Length Subnet Masks (VLSM) as well as support for multiple network-layer protocols. This means that EIGRP could be configured to function on a network that is running IP as well as another layer 3 protocol.

IGRP 中的某些特性被其继任者保留了下来，例如使用毒性逆转水平分割以提高稳定性。除了算法本身带来的效率和路由收敛方面的基本改进之外，EIGRP 还包括其他一些特性，例如支持可变长子网掩码（VLSM）以及支持多种网络层协议。这意味着 EIGRP 可以配置为在同时运行 IP 和另一种第 3 层协议的网络上工作。

> **KEY CONCEPT** Developed in the 1990s, the Enhanced Interior Gateway Routing Protocol (EIGRP) is an improved version of Cisco’s IGRP. It is similar to IGRP in many respects, but it uses a more sophisticated route calculation method called the Diffusing Update Algorithm (DUAL). EIGRP also includes several features that make it more intelligent with regard to how it computes routes; it borrows concepts from link-state routing protocols and uses more efficient partial updates, rather than sending out entire routing tables.
>
> **核心概念** 增强型内部网关路由协议（EIGRP）开发于 20 世纪 90 年代，是思科 IGRP 的改进版本。它在许多方面与 IGRP 相似，但它使用一种更精密的路由计算方法——弥散更新算法（DUAL）。EIGRP 还包含多项使其在计算路由方面更加智能的特性：它借鉴了链路状态路由协议的概念，并采用更高效的部分更新，而不是发送整个路由表。

## TCP/IP Exterior Gateway Protocol (EGP) / TCP/IP 外部网关协议（EGP）

In the days of the early Internet, a small number of centralized core routers that maintained complete information about network reachability did the routing. These core routers exchanged information using the historical interior routing protocol, GGP, which we examined earlier in this chapter. Other noncore routers located around the periphery of this core, both stand-alone and in groups, exchanged network reachability information with the core routers using the first TCP/IP exterior routing protocol: the Exterior Gateway Protocol (EGP).

在早期因特网时代，路由工作由少数集中式的核心路由器承担，这些核心路由器维护着完整的网络可达性信息。这些核心路由器使用本章前面讨论过的历史性内部路由协议 GGP 来交换信息。而位于该核心外围的其他非核心路由器（无论是独立运行还是成组运行）则使用第一个 TCP/IP 外部路由协议——外部网关协议（EGP）——与核心路由器交换网络可达性信息。

Internet pioneers Bolt, Beranek, and Newman developed EGP in the early 1980s. It was first formally described in an Internet standard in RFC 827, “Exterior Gateway Protocol (EGP),” published in October 1982, which was later superseded by RFC 904, “Exterior Gateway Protocol Formal Specification,” in April 1984. Like GGP, EGP is now considered obsolete, having been replaced by BGP. However, like GGP, it is an important part of the history of TCP/IP routing, so it is worth examining briefly.

因特网先驱 Bolt, Beranek, and Newman 公司在 20 世纪 80 年代初开发了 EGP。它首次作为因特网标准被正式描述是在 1982 年 10 月发布的 RFC 827《Exterior Gateway Protocol (EGP)》中，随后在 1984 年 4 月被 RFC 904《Exterior Gateway Protocol Formal Specification》所取代。与 GGP 一样，EGP 如今已被视为过时并被 BGP 所取代。不过，与 GGP 一样，它是 TCP/IP 路由历史的重要组成部分，因此值得简要了解一下。

> **NOTE** As I explained in Chapter 37, routers were in the past often called gateways. As such, exterior routing protocols were exterior gateway protocols. The EGP protocol discussed here is a specific instance of an exterior gateway protocol (also known as EGP). Thus, you may occasionally see BGP also called an exterior gateway protocol or an EGP, which is the generic use of the term.
>
> **注意** 正如我在第 37 章中所解释的，路由器在过去常被称为网关（gateway）。因此，外部路由协议也被称为外部网关协议（exterior gateway protocol）。这里讨论的 EGP 协议只是外部网关协议的一个具体实例。所以，你有时可能会看到 BGP 也被称作外部网关协议或 EGP，那是该术语的通用用法。

EGP is responsible for the communication of network reachability information between neighboring routers that may or may not be in different ASes. The operation of EGP is somewhat similar to that of BGP (discussed in Chapter 40). Each EGP router maintains a database of information about which networks it can reach and how to reach them. It sends this information out on a regular basis to each router to which it is directly connected. Routers receive these messages and update their routing tables, and then use this new information to update other routers. Information about how to reach each network propagates across the entire internetwork.

EGP 负责在相邻路由器（这些路由器可能位于不同的 AS 中，也可能位于同一 AS 中）之间传递网络可达性信息。EGP 的运行方式与 BGP（第 40 章已讨论）有些相似。每台 EGP 路由器都维护着一个数据库，记录它可以到达哪些网络以及如何到达这些网络。它会定期将这些信息发送给每一台与之直连的路由器。路由器收到这些消息后更新自己的路由表，再利用这些新信息去更新其他路由器。就这样，有关如何到达每个网络的信息传播到整个互连网络。

The actual process of exchanging routing information involves several steps that discover neighbors and then set up and maintain communications. The steps are as follows:

交换路由信息的实际过程包括几个步骤，用于发现邻居，然后建立并维持通信。这些步骤如下：

1. **Neighbor Acquisition** Each router attempts to establish a connection to each of its neighboring routers by sending Neighbor Acquisition Request messages. A neighbor hearing a request can respond with a Neighbor Acquisition Confirm message, which says that it recognized the request and wishes to connect. It may reject the acquisition by replying with a Neighbor Acquisition Refuse message. For an EGP connection to be established between a pair of neighbors, each message must first successfully acquire the other with a Confirm message.
   **邻居获取（Neighbor Acquisition）**：每台路由器通过发送邻居获取请求（Neighbor Acquisition Request）消息，尝试与它的每一台相邻路由器建立连接。听到请求的邻居可以回复邻居获取确认（Neighbor Acquisition Confirm）消息，表示它已识别该请求并愿意建立连接；它也可以通过回复邻居获取拒绝（Neighbor Acquisition Refuse）消息来拒绝该获取请求。要在一对邻居之间建立 EGP 连接，双方都必须先通过 Confirm 消息成功获取对方。

2. **Neighbor Reachability** After acquiring a neighbor, a router checks to make sure the neighbor is reachable and functioning properly on a regular basis. This is done by sending an EGP Hello message to each neighbor for which a connection has been established. The neighbor replies with an I Heard You (IHU) message. These messages are somewhat analogous to the BGP Keepalive message, but they are used in matched pairs.
   **邻居可达性（Neighbor Reachability）**：获取邻居之后，路由器会定期检查以确保邻居可达且运行正常。这是通过向每个已建立连接的邻居发送 EGP Hello 消息来实现的。邻居会回复一条“我听到了”（I Heard You，IHU）消息。这些消息在某种程度上类似于 BGP 的 Keepalive 消息，但它们是成对使用的。

3. **Network Reachability Update** A router sends Poll messages on a regular basis to each of its neighbors. The neighbor responds with an Update message, which contains details about the networks that it is able to reach. This information is used to update the routing tables of the device that sent the Poll message.
   **网络可达性更新（Network Reachability Update）**：路由器会定期向每个邻居发送轮询（Poll）消息。邻居回复一条 Update 消息，其中包含有关它所能到达的网络的详细信息。这些信息被用来更新发送 Poll 消息的设备的路由表。

A neighbor can decide to terminate a connection (called neighbor deacquisition) by sending a Cease message; the neighbor responds with a Cease-ack (acknowledge) message.

邻居可以通过发送 Cease（终止）消息来决定终止连接（称为邻居解除获取，neighbor deacquisition）；对方则回复 Cease-ack（确认）消息。

An Error message, similar to the BGP Notification message in role and structure (see Chapter 40), is also defined. A neighbor may send this message in response to the receipt of an EGP message either when the message itself has a problem (such as a bad message length or unrecognized data in a field) or to indicate a problem with how the message is being used (such as receipt of Hello or Poll messages at a rate deemed excessive). Unlike with the BGP Notification message, an EGP router does not necessarily close the connection when sending an Error message.

此外，EGP 还定义了一种在作用和结构上类似于 BGP Notification 消息（参见第 40 章）的 Error（差错）消息。当收到的 EGP 消息本身存在问题（例如消息长度错误或某个字段中存在无法识别的数据）时，或者为了指出消息使用方式上的问题（例如以被视为过高的频率收到 Hello 或 Poll 消息）时，邻居可能会发送该消息作为响应。与 BGP Notification 消息不同，EGP 路由器在发送 Error 消息时不一定会关闭连接。

> **KEY CONCEPT** The Exterior Gateway Protocol (EGP) was the first TCP/IP exterior routing protocol and was used with GGP on the early Internet. It functions in a manner similar to BGP. For example, an EGP router makes contact with neighboring routers and exchanges routing information with them. A mechanism is also provided to maintain a session and report errors. EGP is more limited than BGP in capability and is now considered a historical protocol.
>
> **核心概念** 外部网关协议（EGP）是第一个 TCP/IP 外部路由协议，在早期因特网上与 GGP 配合使用。它的功能与 BGP 相似。例如，EGP 路由器会与相邻路由器建立联系并与它们交换路由信息，同时也提供了维持会话和报告差错的机制。EGP 的能力比 BGP 更为有限，如今已被视为一个历史协议。

The early Internet was designed to connect peripheral routers or groups of routers to the Internet core. It was therefore designed under the assumption that the internetwork was connected as a hierarchical tree, with the core as the root. EGP was designed based on this assumption of a tree structure and, for that reason, cannot handle an arbitrary topology of ASes like BGP. It likewise cannot guarantee the absence of routing loops if such loops exist in the interconnection of neighboring routers. This is part of why BGP needed to be developed as the Internet moved to a more arbitrary structure of AS connections, where loops would be possible if steps weren’t taken to avoid them.

早期因特网的设计目标是将外围路由器或路由器组连接到因特网核心。因此，它是基于这样一种假设设计的：互连网络是一个以核心为根的分层树状结构。EGP 正是基于这种树状结构假设设计的，因此它无法像 BGP 那样处理任意的 AS 拓扑结构。同样地，如果相邻路由器的互连中存在环路，EGP 也无法保证不出现路由环路。这也是为什么随着因特网演变为更加任意的 AS 连接结构（如果不采取措施就可能产生环路），人们必须开发出 BGP 的部分原因。
