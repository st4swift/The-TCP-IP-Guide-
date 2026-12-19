# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第二卷 第三部分：网际协议第 4 版（IP/IPv4）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section II, Part II-3: Internet Protocol Version 4 (IP/IPv4) — Chapters 15–23 (pp. 308–437)

## Table of Contents / 目录

- [Part II-3: Internet Protocol Version 4 (IP/IPv4) / 第 II-3 部分：网际协议第 4 版（IP/IPv4）](#part-ii-3-internet-protocol-version-4-ipipv4-第-ii-3-部分网际协议第-4-版ipipv4)
- [Chapter 15: Internet Protocol Versions, Concepts, and Overview / 第 15 章 网际协议的版本、概念与概述](#chapter-15-internet-protocol-versions-concepts-and-overview-第-15-章-网际协议的版本概念与概述)
  - [IP Overview and Key Operational Characteristics / IP 概述与主要运行特征](#ip-overview-and-key-operational-characteristics-ip-概述与主要运行特征)
  - [IP Functions / IP 的功能](#ip-functions-ip-的功能)
  - [IP History, Standards, Versions, and Closely Related Protocols / IP 的历史、标准、版本及密切相关协议](#ip-history-standards-versions-and-closely-related-protocols-ip-的历史标准版本及密切相关协议)
    - [IP Versions and Version Numbers / IP 版本与版本号](#ip-versions-and-version-numbers-ip-版本与版本号)
    - [IP-Related Protocols / 与 IP 相关的协议](#ip-related-protocols-与-ip-相关的协议)
- [Chapter 16: IPv4 Addressing Concepts and Issues / 第 16 章 IPv4 编址的概念与问题](#chapter-16-ipv4-addressing-concepts-and-issues-第-16-章-ipv4-编址的概念与问题)
  - [IP Addressing Overview and Fundamentals / IP 编址概述与基础](#ip-addressing-overview-and-fundamentals-ip-编址概述与基础)
    - [Number of IP Addresses Per Device / 每台设备的 IP 地址数量](#number-of-ip-addresses-per-device-每台设备的-ip-地址数量)
    - [Address Uniqueness and Network Specificity / 地址唯一性与网络特定性](#address-uniqueness-and-network-specificity-地址唯一性与网络特定性)
    - [Contrasting IP Addresses and Data Link Layer Addresses / IP 地址与数据链路层地址的对比](#contrasting-ip-addresses-and-data-link-layer-addresses-ip-地址与数据链路层地址的对比)
    - [Private and Public IP Network Addresses / 私有与公有 IP 网络地址](#private-and-public-ip-network-addresses-私有与公有-ip-网络地址)
    - [IP Address Configuration and Addressing Types / IP 地址配置与编址类型](#ip-address-configuration-and-addressing-types-ip-地址配置与编址类型)
  - [IP Address Size, Address Space, and Notation / IP 地址长度、地址空间与表示法](#ip-address-size-address-space-and-notation-ip-地址长度地址空间与表示法)
    - [IP Address Size and Binary Notation / IP 地址长度与二进制表示法](#ip-address-size-and-binary-notation-ip-地址长度与二进制表示法)
    - [IP Address Dotted Decimal Notation / IP 地址的点分十进制表示法](#ip-address-dotted-decimal-notation-ip-地址的点分十进制表示法)
    - [IP Address Space / IP 地址空间](#ip-address-space-ip-地址空间)
  - [IP Basic Address Structure and Main Components / IP 基本地址结构与主要组成部分](#ip-basic-address-structure-and-main-components-ip-基本地址结构与主要组成部分)
    - [Network ID and Host ID / 网络标识（Network ID）与主机标识（Host ID）](#network-id-and-host-id-网络标识network-id与主机标识host-id)
    - [Location of the Division Between Network ID and Host ID / 网络标识与主机标识的划分位置](#location-of-the-division-between-network-id-and-host-id-网络标识与主机标识的划分位置)
  - [IP Addressing Categories and IP Address Adjuncts / IP 编址类别与 IP 地址附加信息](#ip-addressing-categories-and-ip-address-adjuncts-ip-编址类别与-ip-地址附加信息)
    - [Conventional (Classful) Addressing / 传统（有类）编址](#conventional-classful-addressing-传统有类编址)
    - [Subnetted Classful Addressing / 划分子网的有类编址](#subnetted-classful-addressing-划分子网的有类编址)
    - [Classless Addressing / 无类编址](#classless-addressing-无类编址)
    - [Subnet Mask and Default Gateway / 子网掩码与默认网关](#subnet-mask-and-default-gateway-子网掩码与默认网关)
  - [Number of IP Addresses and Multihoming / IP 地址数量与多宿主（Multihoming）](#number-of-ip-addresses-and-multihoming-ip-地址数量与多宿主multihoming)
  - [IP Address Management and Assignment Methods and Authorities / IP 地址管理、分配方法与管理机构](#ip-address-management-and-assignment-methods-and-authorities-ip-地址管理分配方法与管理机构)
- [Chapter 17: Classful (Conventional) Addressing / 第 17 章 分类（传统）编址](#chapter-17-classful-conventional-addressing-第-17-章-分类传统编址)
  - [IP Classful Addressing Overview and Address Classes / IP 分类编址概述与地址类别](#ip-classful-addressing-overview-and-address-classes-ip-分类编址概述与地址类别)
    - [IP Address Classes / IP 地址类别](#ip-address-classes-ip-地址类别)
    - [Rationale for Classful Addressing / 分类编址的设计理据](#rationale-for-classful-addressing-分类编址的设计理据)
  - [IP Classful Addressing Network and Host Identification and Address Ranges / IP 分类编址的网络与主机标识及地址范围](#ip-classful-addressing-network-and-host-identification-and-address-ranges-ip-分类编址的网络与主机标识及地址范围)
    - [Classful Addressing Class Determination Algorithm / 分类编址的类别判定算法](#classful-addressing-class-determination-algorithm-分类编址的类别判定算法)
    - [Determining Address Class from the First Octet Bit Pattern / 根据首八位组位模式判定地址类别](#determining-address-class-from-the-first-octet-bit-pattern-根据首八位组位模式判定地址类别)
  - [IP Address Class A, B, and C Network and Host Capacities / A、B、C 类 IP 地址的网络与主机容量](#ip-address-class-a-b-and-c-network-and-host-capacities-abc-类-ip-地址的网络与主机容量)
  - [IP Addresses with Special Meanings / 具有特殊含义的 IP 地址](#ip-addresses-with-special-meanings-具有特殊含义的-ip-地址)
  - [IP Reserved, Private, and Loopback Addresses / IP 保留地址、私有地址与环回地址](#ip-reserved-private-and-loopback-addresses-ip-保留地址私有地址与环回地址)
    - [Reserved Addresses / 保留地址](#reserved-addresses-保留地址)
    - [Private, Unregistered, Nonroutable Addresses / 私有、未注册与不可路由地址](#private-unregistered-nonroutable-addresses-私有未注册与不可路由地址)
    - [Loopback Addresses / 环回地址](#loopback-addresses-环回地址)
    - [Reserved, Private, and Loopback Addressing Blocks / 保留地址、私有地址与环回地址块](#reserved-private-and-loopback-addressing-blocks-保留地址私有地址与环回地址块)
  - [IP Multicast Addressing / IP 多播编址](#ip-multicast-addressing-ip-多播编址)
    - [Multicast Address Types and Ranges / 多播地址类型与范围](#multicast-address-types-and-ranges-多播地址类型与范围)
    - [Well-Known Multicast Addresses / 知名多播地址](#well-known-multicast-addresses-知名多播地址)
  - [Problems with Classful IP Addressing / IP 分类编址的问题](#problems-with-classful-ip-addressing-ip-分类编址的问题)
- [Chapter 18: IP Subnet Addressing (Subnetting) Concepts / 第 18 章 IP 子网编址（子网划分）概念](#chapter-18-ip-subnet-addressing-subnetting-concepts-第-18-章-ip-子网编址子网划分概念)
  - [IP Subnet Addressing Overview, Motivation, and Advantages / IP 子网编址概述、动机与优势](#ip-subnet-addressing-overview-motivation-and-advantages-ip-子网编址概述动机与优势)
  - [IP Subnetting: Three-Level Hierarchical IP Subnet Addressing / IP 子网划分：三级层次化 IP 子网编址](#ip-subnetting-three-level-hierarchical-ip-subnet-addressing-ip-子网划分三级层次化-ip-子网编址)
  - [IP Subnet Masks, Notation, and Subnet Calculations / IP 子网掩码、表示法与子网计算](#ip-subnet-masks-notation-and-subnet-calculations-ip-子网掩码表示法与子网计算)
    - [Function of the Subnet Mask / 子网掩码的作用](#function-of-the-subnet-mask-子网掩码的作用)
    - [Subnet Mask Notation / 子网掩码表示法](#subnet-mask-notation-子网掩码表示法)
    - [Applying the Subnet Mask: An Example / 应用子网掩码：示例](#applying-the-subnet-mask-an-example-应用子网掩码示例)
    - [Rationale for Subnet Mask Notation / 子网掩码表示法的由来](#rationale-for-subnet-mask-notation-子网掩码表示法的由来)
  - [IP Default Subnet Masks for Address Classes A, B, and C / A、B、C 类地址的默认 IP 子网掩码](#ip-default-subnet-masks-for-address-classes-a-b-and-c-abc-类地址的默认-ip-子网掩码)
  - [IP Custom Subnet Masks / 自定义 IP 子网掩码](#ip-custom-subnet-masks-自定义-ip-子网掩码)
    - [Deciding How Many Subnet Bits to Use / 确定使用的子网位数](#deciding-how-many-subnet-bits-to-use-确定使用的子网位数)
    - [Determining the Custom Subnet Mask / 确定自定义子网掩码](#determining-the-custom-subnet-mask-确定自定义子网掩码)
    - [Subtracting Two from the Number of Hosts per Subnet and (Possibly) Subnets per Network / 每个子网的主机数及（可能）每个网络的子网数减 2 的原因](#subtracting-two-from-the-number-of-hosts-per-subnet-and-possibly-subnets-per-network-每个子网的主机数及可能每个网络的子网数减-2-的原因)
  - [IP Subnet Identifiers, Subnet Addresses, and Host Addresses / IP 子网标识符、子网地址与主机地址](#ip-subnet-identifiers-subnet-addresses-and-host-addresses-ip-子网标识符子网地址与主机地址)
    - [Subnet Identifiers / 子网标识符](#subnet-identifiers-子网标识符)
    - [Subnet Addresses / 子网地址](#subnet-addresses-子网地址)
    - [Host Addresses Within Each Subnet / 每个子网内的主机地址](#host-addresses-within-each-subnet-每个子网内的主机地址)
  - [IP Subnetting Summary Tables for Class A, Class B, and Class C Networks / A 类、B 类和 C 类网络的子网划分汇总表](#ip-subnetting-summary-tables-for-class-a-class-b-and-class-c-networks-a-类b-类和-c-类网络的子网划分汇总表)
  - [IP Variable Length Subnet Masking (VLSM) / IP 可变长子网掩码（VLSM）](#ip-variable-length-subnet-masking-vlsm-ip-可变长子网掩码vlsm)
    - [The Solution: Variable Length Subnet Masking / 解决方案：可变长子网掩码](#the-solution-variable-length-subnet-masking-解决方案可变长子网掩码)
    - [Multiple-Level Subnetting Using VLSM / 使用 VLSM 进行多级子网划分](#multiple-level-subnetting-using-vlsm-使用-vlsm-进行多级子网划分)
- [Chapter 19: IP Subnetting: Practical Subnet Design and Address Determination Example / 第 19 章 IP 子网划分：实用子网设计与地址确定实例](#chapter-19-ip-subnetting-practical-subnet-design-and-address-determination-example-第-19-章-ip-子网划分实用子网设计与地址确定实例)
  - [IP Subnetting Step 1: Analyzing Requirements / IP 子网划分第 1 步：需求分析](#ip-subnetting-step-1-analyzing-requirements-ip-子网划分第-1-步需求分析)
  - [IP Subnetting Step 2: Partitioning Network Address Host Bits / IP 子网划分第 2 步：划分网络地址的主机位](#ip-subnetting-step-2-partitioning-network-address-host-bits-ip-子网划分第-2-步划分网络地址的主机位)
    - [Class C Subnetting Design Example / C 类子网划分设计示例](#class-c-subnetting-design-example-c-类子网划分设计示例)
    - [Class B Subnetting Design Example / B 类子网划分设计示例](#class-b-subnetting-design-example-b-类子网划分设计示例)
  - [IP Subnetting Step 3: Determining the Custom Subnet Mask / IP 子网划分第 3 步：确定自定义子网掩码](#ip-subnetting-step-3-determining-the-custom-subnet-mask-ip-子网划分第-3-步确定自定义子网掩码)
    - [Calculating the Custom Subnet Mask / 计算自定义子网掩码](#calculating-the-custom-subnet-mask-计算自定义子网掩码)
      - [Class C Custom Subnet Mask Calculation Example / C 类自定义子网掩码计算示例](#class-c-custom-subnet-mask-calculation-example-c-类自定义子网掩码计算示例)
      - [Class B Custom Subnet Mask Calculation Example / B 类自定义子网掩码计算示例](#class-b-custom-subnet-mask-calculation-example-b-类自定义子网掩码计算示例)
    - [Determining the Custom Subnet Mask Using Subnetting Tables / 使用子网划分汇总表确定自定义子网掩码](#determining-the-custom-subnet-mask-using-subnetting-tables-使用子网划分汇总表确定自定义子网掩码)
  - [IP Subnetting Step 4: Determining Subnet Identifiers and Subnet Addresses / IP 子网划分第 4 步：确定子网标识符和子网地址](#ip-subnetting-step-4-determining-subnet-identifiers-and-subnet-addresses-ip-子网划分第-4-步确定子网标识符和子网地址)
    - [Class C Subnet ID and Address Determination Example / C 类子网 ID 与地址确定示例](#class-c-subnet-id-and-address-determination-example-c-类子网-id-与地址确定示例)
    - [Class B Subnet ID and Address Determination Example / B 类子网 ID 与地址确定示例](#class-b-subnet-id-and-address-determination-example-b-类子网-id-与地址确定示例)
    - [Using Subnet Address Formulas to Calculate Subnet Addresses / 使用子网地址公式计算子网地址](#using-subnet-address-formulas-to-calculate-subnet-addresses-使用子网地址公式计算子网地址)
  - [IP Subnetting Step 5: Determining Host Addresses for Each Subnet / IP 子网划分第 5 步：确定每个子网的主机地址](#ip-subnetting-step-5-determining-host-addresses-for-each-subnet-ip-子网划分第-5-步确定每个子网的主机地址)
    - [Class C Host Address Determination Example / C 类主机地址确定示例](#class-c-host-address-determination-example-c-类主机地址确定示例)
    - [Class B Host Address Determination Example / B 类主机地址确定示例](#class-b-host-address-determination-example-b-类主机地址确定示例)
    - [Shortcuts for Computing Host Addresses / 计算主机地址的快捷方法](#shortcuts-for-computing-host-addresses-计算主机地址的快捷方法)
- [Chapter 20: IP Classless Addressing—Classless Inter-Domain Routing (CIDR)/Supernetting / 第 20 章：IP 无类编址——无类域间路由（CIDR）/超网划分](#chapter-20-ip-classless-addressingclassless-inter-domain-routing-cidrsupernetting-第-20-章ip-无类编址无类域间路由cidr超网划分)
  - [IP Classless Addressing and Supernetting Overview / IP 无类编址与超网划分概述](#ip-classless-addressing-and-supernetting-overview-ip-无类编址与超网划分概述)
    - [The Main Problem with Classful Addressing / 有类编址的主要问题](#the-main-problem-with-classful-addressing-有类编址的主要问题)
    - [The Solution: Eliminate Address Classes / 解决方案：取消地址类](#the-solution-eliminate-address-classes-解决方案取消地址类)
    - [The Many Benefits of Classless Addressing and Routing / 无类编址与路由的诸多优势](#the-many-benefits-of-classless-addressing-and-routing-无类编址与路由的诸多优势)
  - [IP Supernetting: CIDR Hierarchical Addressing and Notation / IP 超网划分：CIDR 层次化编址与表示法](#ip-supernetting-cidr-hierarchical-addressing-and-notation-ip-超网划分cidr-层次化编址与表示法)
    - [CIDR (Slash) Notation / CIDR（斜杠）表示法](#cidr-slash-notation-cidr斜杠表示法)
    - [Supernetting: Subnetting the Internet / 超网划分：对整个互联网进行子网划分](#supernetting-subnetting-the-internet-超网划分对整个互联网进行子网划分)
    - [Common Aspects of Classful and Classless Addressing / 有类编址与无类编址的共同点](#common-aspects-of-classful-and-classless-addressing-有类编址与无类编址的共同点)
  - [IP Classless Addressing Block Sizes and Classful Network Equivalents / IP 无类编址地址块大小及等效有类网络](#ip-classless-addressing-block-sizes-and-classful-network-equivalents-ip-无类编址地址块大小及等效有类网络)
  - [IP CIDR Addressing Example / IP CIDR 编址示例](#ip-cidr-addressing-example-ip-cidr-编址示例)
    - [First Level of Division / 第一级划分](#first-level-of-division-第一级划分)
    - [Second Level of Division / 第二级划分](#second-level-of-division-第二级划分)
    - [Third Level of Division / 第三级划分](#third-level-of-division-第三级划分)
- [Chapter 21: Internet Protocol Datagram Encapsulation and Formatting / 第 21 章：网际协议数据报封装与格式](#chapter-21-internet-protocol-datagram-encapsulation-and-formatting-第-21-章网际协议数据报封装与格式)
  - [IP Datagram Encapsulation / IP 数据报封装](#ip-datagram-encapsulation-ip-数据报封装)
  - [IP Datagram General Format / IP 数据报通用格式](#ip-datagram-general-format-ip-数据报通用格式)
    - [IP Datagram Time to Live (TTL) Field / IP 数据报生存时间（TTL）字段](#ip-datagram-time-to-live-ttl-field-ip-数据报生存时间ttl字段)
    - [IP Datagram Type of Service (TOS) Field / IP 数据报服务类型（TOS）字段](#ip-datagram-type-of-service-tos-field-ip-数据报服务类型tos字段)
  - [IP Datagram Options and Option Format / IP 数据报选项与选项格式](#ip-datagram-options-and-option-format-ip-数据报选项与选项格式)
- [Chapter 22: IP Datagram Size, Fragmentation, and Reassembly / 第 22 章：IP 数据报大小、分片与重组](#chapter-22-ip-datagram-size-fragmentation-and-reassembly-第-22-章ip-数据报大小分片与重组)
  - [IP Datagram Size, MTU, and Fragmentation Overview / IP 数据报大小、MTU 与分片概述](#ip-datagram-size-mtu-and-fragmentation-overview-ip-数据报大小mtu-与分片概述)
    - [IP Datagram Size and the Underlying Network Frame Size / IP 数据报大小与底层网络帧大小](#ip-datagram-size-and-the-underlying-network-frame-size-ip-数据报大小与底层网络帧大小)
    - [MTU and Datagram Fragmentation / MTU 与数据报分片](#mtu-and-datagram-fragmentation-mtu-与数据报分片)
    - [Multiple-Stage Fragmentation / 多阶段分片](#multiple-stage-fragmentation-多阶段分片)
    - [Internet Minimum MTU: 576 Bytes / 互联网最小 MTU：576 字节](#internet-minimum-mtu-576-bytes-互联网最小-mtu576-字节)
    - [MTU Path Discovery / MTU 路径发现](#mtu-path-discovery-mtu-路径发现)
  - [IP Message Fragmentation Process / IP 报文分片过程](#ip-message-fragmentation-process-ip-报文分片过程)
    - [The IP Fragmentation Process / IP 分片过程](#the-ip-fragmentation-process-ip-分片过程)
    - [Fragmentation-Related IP Datagram Header Fields / 与分片相关的 IP 数据报首部字段](#fragmentation-related-ip-datagram-header-fields-与分片相关的-ip-数据报首部字段)
  - [IP Message Reassembly / IP 报文重组](#ip-message-reassembly-ip-报文重组)
- [Chapter 23: IP Routing and Multicasting / 第 23 章：IP 路由与多播](#chapter-23-ip-routing-and-multicasting-第-23-章ip-路由与多播)
  - [IP Datagram Delivery / IP 数据报交付](#ip-datagram-delivery-ip-数据报交付)
    - [Direct Datagram Delivery / 直接数据报交付](#direct-datagram-delivery-直接数据报交付)
    - [Indirect Datagram Delivery (Routing) / 间接数据报交付（路由）](#indirect-datagram-delivery-routing-间接数据报交付路由)
    - [The Relationship Between Datagram Routing and Addressing / 数据报路由与编址的关系](#the-relationship-between-datagram-routing-and-addressing-数据报路由与编址的关系)
  - [IP Routing Concepts and the Process of Next-Hop Routing / IP 路由概念与下一跳路由过程](#ip-routing-concepts-and-the-process-of-next-hop-routing-ip-路由概念与下一跳路由过程)
  - [IP Routes and Routing Tables / IP 路由与路由表](#ip-routes-and-routing-tables-ip-路由与路由表)
  - [IP Routing in a Subnet or Classless Addressing (CIDR) Environment / 子网或无类别编址（CIDR）环境中的 IP 路由](#ip-routing-in-a-subnet-or-classless-addressing-cidr-environment-子网或无类别编址cidr环境中的-ip-路由)
  - [IP Multicasting / IP 多播](#ip-multicasting-ip-多播)
    - [Multicast Addressing / 多播编址](#multicast-addressing-多播编址)
    - [Multicast Group Management / 多播组管理](#multicast-group-management-多播组管理)
    - [Multicast Datagram Processing and Routing / 多播数据报处理与路由](#multicast-datagram-processing-and-routing-多播数据报处理与路由)

### List of Figures / 插图目录

- Figure 15-1: The main function of IP: internetwork datagram delivery / 图 15-1：IP 的主要功能：网际数据报交付
- Figure 16-1: IP interfaces for common network devices / 图 16-1：常见网络设备的 IP 接口
- Figure 16-2: IP address binary, hexadecimal, and dotted decimal representations / 图 16-2：IP 地址的二进制、十六进制与点分十进制表示
- Figure 16-3: Basic IP address division: network ID and host ID / 图 16-3：IP 地址的基本划分：网络标识与主机标识
- Figure 16-4: Mid-octet IP address division / 图 16-4：八位组中间位置的 IP 地址划分
- Figure 16-5: Multihomed devices on an IP internetwork / 图 16-5：IP 网际网络上的多宿主设备
- Figure 17-1: Division of IPv4 address space into classes / 图 17-1：IPv4 地址空间的类别划分
- Figure 17-2: Class determination algorithm for classful IP addresses / 图 17-2：分类 IP 地址的类别判定算法
- Figure 17-3: IP address class bit assignments and network/host ID sizes / 图 17-3：IP 地址类别的位分配及网络/主机 ID 长度
- Figure 17-4: IP Multicast address ranges and uses / 图 17-4：IP 多播地址范围与用途
- Figure 17-5: The main problem with classful addressing / 图 17-5：分类编址的主要问题
- Figure 18-1: Subnetting a Class B network / 图 18-1：对 B 类网络进行子网划分
- Figure 18-2: Determining the subnet mask of a subnetted network / 图 18-2：确定子网化网络的子网掩码
- Figure 18-3: Determining the subnet ID of an IP address through subnet masking / 图 18-3：通过子网掩码运算确定 IP 地址的子网 ID
- Figure 18-4: Default subnet masks for Class A, Class B, and Class C networks / 图 18-4：A 类、B 类和 C 类网络的默认子网掩码
- Figure 18-5: Custom subnet masks for Class C networks / 图 18-5：C 类网络的自定义子网掩码
- Figure 18-6: Class C (/24) network split into eight conventional subnets / 图 18-6：将 C 类（/24）网络划分为八个传统子网
- Figure 18-7: Class C (/24) network split using VLSM / 图 18-7：使用 VLSM 划分 C 类（/24）网络
- Figure 18-8: VLSM example / 图 18-8：VLSM 示例
- Figure 19-1: Subnetting design trade-off for Class C networks / 图 19-1：C 类网络的子网划分设计权衡
- Figure 19-2: Example of Class C subnetting / 图 19-2：C 类子网划分示例
- Figure 19-3: Example of Class B subnetting / 图 19-3：B 类子网划分示例
- Figure 19-4: Determining the custom subnet mask for a Class C network / 图 19-4：确定 C 类网络的自定义子网掩码
- Figure 19-5: Determining the custom subnet mask for a Class B network / 图 19-5：确定 B 类网络的自定义子网掩码
- Figure 19-6: Determining subnet addresses for a Class C network / 图 19-6：确定 C 类网络的子网地址
- Figure 19-7: Determining subnet addresses for a Class B network / 图 19-7：确定 B 类网络的子网地址
- Figure 19-8: Determining host addresses for a Class C network / 图 19-8：确定 C 类网络的主机地址
- Figure 20-1: Classless addressing (CIDR) solves the granularity problem / 图 20-1：无类编址（CIDR）解决了粒度问题
- Figure 20-2: CIDR (slash) notation and its subnet mask equivalent / 图 20-2：CIDR（斜杠）表示法及其等效子网掩码
- Figure 20-3: Example of a hierarchical division of a /15 CIDR address block / 图 20-3：对一个 /15 CIDR 地址块进行层次化划分的示例
- Figure 20-4: Hierarchical address division using CIDR / 图 20-4：使用 CIDR 进行层次化地址划分
- Figure 21-1: IP datagram encapsulation / 图 21-1：IP 数据报封装
- Figure 21-2: IPv4 datagram format / 图 21-2：IPv4 数据报格式
- Figure 21-3: IPv4 Options field format / 图 21-3：IPv4 选项字段格式
- Figure 22-1: IP maximum transmission unit (MTU) and fragmentation. In this simple example, Device A is sending to Device B over a small internetwork consisting of one router and two physical links. The link from Device A to the router has an MTU of 3,300 bytes, but from the router to Device B, it is only 1,300 bytes. Thus, any IP datagrams larger than 1,300 bytes will need to be fragmented. / 图 22-1：IP 最大传输单元（MTU）与分片。在这个简单示例中，设备 A 通过一个由一台路由器和两条物理链路组成的小型互联网络向设备 B 发送数据。从设备 A 到路由器的链路 MTU 为 3,300 字节，但从路由器到设备 B 的链路 MTU 仅为 1,300 字节。因此，任何大于 1,300 字节的 IP 数据报都需要进行分片。
- Figure 22-2: IPv4 datagram fragmentation. This example illustrates a two-step fragmentation of a large IP datagram. The boxes represent datagrams or datagram fragments and are shown to scale. The original datagram is 12,000 bytes, represented by the large, gray box. To transmit this data over the first local link, Device A splits it into four fragments, shown on the left. The first router must fragment each of these into smaller fragments to send them over the 1,300-byte MTU link, as shown on the bottom. Note that the second router does not reassemble the 1,300-byte fragments, even though its link to Device B has an MTU of 3,300 bytes. (The “IP Fragmentation Process” section later in this chapter describes the process by which the fragments in this example are created.) / 图 22-2：IPv4 数据报分片。本示例演示了一个大型 IP 数据报的两步分片过程。图中的方框按比例表示数据报或数据报分片。原始数据报为 12,000 字节，以大型灰色方框表示。为了通过第一条本地链路传输该数据，设备 A 将其拆分为四个分片（如左侧所示）。第一台路由器必须将每个分片进一步拆分为更小的分片，以便通过 MTU 为 1,300 字节的链路发送（如底部所示）。请注意，尽管第二台路由器到设备 B 的链路 MTU 为 3,300 字节，但第二台路由器并不会对这些 1,300 字节的分片进行重组。（本章后文的“IP 分片过程”一节将说明本示例中各个分片的生成过程。）
- Figure 22-3: IPv4 datagram fragmentation process. In this diagram, the MF and Fragment Offset fields of each fragment are shown for reference. The Data fields are shown to scale (the length of each is proportional to the number of bytes in the fragment). / 图 22-3：IPv4 数据报分片过程。本图标出了每个分片的 MF 字段和片偏移（Fragment Offset）字段以供参考。各分片的数据字段均按比例绘制（每个数据字段的长度与该分片中的字节数成正比）。
- Figure 23-1: Direct and indirect (routed) delivery of IP datagrams / 图 23-1：IP 数据报的直接交付与间接（路由）交付
- Figure 23-2: IP datagram next-hop routing / 图 23-2：IP 数据报下一跳路由
- Figure 23-3: IP routing and routing tables / 图 23-3：IP 路由与路由表

---
# Part II-3: Internet Protocol Version 4 (IP/IPv4) / 第 II-3 部分：网际协议第 4 版（IP/IPv4）

The idea of singling out any one protocol as being more important than the others in a network is kind of pointless, if you think about it. The protocols and technologies work as a team to accomplish the goal of communication across the network. As with any team, no single member can get the job done alone, no matter how good it is. Still, if we were to try to pick a “most valuable player” in the world of networking, a good case could be made that we have it in the TCP/IP Internet Protocol (IP).

> 仔细想想，在网络中单拎出某个协议说它比其他协议更重要，其实没什么意义。各种协议和技术就像一支团队，协同合作以实现跨网络通信的目标。如同任何团队一样，无论单个成员有多出色，都无法独自完成全部工作。不过，如果一定要在网络世界里评出一位“最有价值球员”，我们完全有充分的理由将这一称号授予 TCP/IP 的网际协议（Internet Protocol，IP）。

Even though it gets second billing in the name of the TCP/IP protocol suite, IP is the workhorse of TCP/IP. It implements key network layer functions including addressing, datagram handling, and routing, and it is the foundation on which other TCP/IP protocols are built. Even the ones lower in the TCP/IP architecture, such as the Address Resolution Protocol (ARP) and the Point-to-Point Protocol (PPP), are easier to understand when you know how IP works.

> 尽管在“TCP/IP 协议族”的名称中排在第二位，IP 却是整个 TCP/IP 的中坚力量。它实现了包括编址、数据报处理和路由在内的关键网络层功能，并且是构建其他 TCP/IP 协议的基石。即便是 TCP/IP 体系结构中位于更底层的协议——例如地址解析协议（ARP）和点对点协议（PPP）——在了解了 IP 的工作原理之后，也会变得更容易理解。

This part includes nine chapters that provide considerable coverage of IP. The first chapter gives an overview of IP as a whole, including a discussion of its versions, while the rest of the chapters focus on the details of operation of the most popular current version of the protocol, IP version 4 (IPv4).

> 本部分共包含九章，对 IP 进行了相当详尽的阐述。第一章从整体上概述 IP，包括对其各个版本的讨论；其余各章则聚焦于该协议目前最流行版本——IP 第 4 版（IPv4）——的运行细节。

The second through sixth chapters discuss in great detail the concepts and practice behind IP addressing. The second chapter provides an overview of IPv4 addressing concepts and issues. The third discusses the original, class-based (classful) IP addressing scheme and how the different classes work. The fourth and fifth chapters are devoted to IP subnets and subnet addressing. They discuss subnetting concepts and include an illustration of practical step-by-step subnetting. The sixth chapter describes the new classless addressing system, also sometimes called supernetting.

> 第二章至第六章详细探讨 IP 编址背后的概念与实践。第二章概述 IPv4 编址的概念与相关问题；第三章讨论最初的基于类别（有类）的 IP 编址方案以及不同地址类的工作方式；第四章和第五章专门讲解 IP 子网与子网编址，探讨子网划分概念并给出循序渐进的实用子网划分示例；第六章介绍新的无类编址体系，有时也称为超网划分（supernetting）。

The seventh through ninth chapters discuss important practical issues related to how IPv4 datagrams are created and handled. You’ll find a full description of the IPv4 message format and options in the seventh chapter; explanations of IP datagram sizing, fragmentation, and reassembly in the eighth chapter; and coverage of routing and multicasting in the ninth chapter.

> 第七章至第九章讨论与 IPv4 数据报的创建和处理相关的重要实际问题。你将在第七章中看到 IPv4 报文格式和选项的完整说明；第八章解释 IP 数据报大小确定、分片与重组；第九章涵盖路由与组播。

As the title of this part implies, the coverage here is limited to IPv4. (For simplicity, in this part, I use the simpler designation IP rather than IPv4, except where the version number is required for clarity.) IP version 6 (IPv6) is covered in its separate section (Part II-4), as are the IP-related protocols. That said, some of the principles here will also apply to IPv6, as well as IP Network Address Translation (NAT), IPsec, and Mobile IP (Part II-4) in a limited manner.

> 正如本部分标题所示，这里的内容仅限于 IPv4。（为简明起见，在本部分中，除非为了表达清晰而必须指明版本号，否则我将使用更简洁的称呼“IP”而非“IPv4”。）IP 第 6 版（IPv6）以及与 IP 相关的协议将在单独的部分（第 II-4 部分）中介绍。话虽如此，本部分阐述的某些原理在一定程度上同样适用于 IPv6，以及 IP 网络地址转换（NAT）、IPsec 和移动 IP（第 II-4 部分）。

# Chapter 15: Internet Protocol Versions, Concepts, and Overview / 第 15 章 网际协议的版本、概念与概述

The Internet Protocol (IP) is a very important protocol in internetworking. It would be no exaggeration to say that you can’t really comprehend modern networking without a good understanding of IP. Unfortunately, IP can be somewhat difficult to understand. A large amount of complexity has become associated with it over the years, and this has allowed it to meet the many demands placed on it.

> 网际协议（IP）是网际互联中一项极为重要的协议。毫不夸张地说，如果不充分理解 IP，就无法真正掌握现代网络技术。遗憾的是，IP 理解起来可能有一定难度。多年来，大量复杂机制逐渐与 IP 结合在一起，正是这些复杂性使其能够满足人们施加给它的种种需求。

Before diving into the details of how IP works, we’ll look at the basic concepts underlying IP. In this chapter, I explain how IP operates in basic terms and the most important aspects of how it does its job. We’ll look at its main functions, its history, and how it has spawned the development of several IP-related protocols.

> 在深入研究 IP 的工作细节之前，我们先来看看 IP 背后的基本概念。在本章中，我将以浅显的方式解释 IP 的基本运行机制，以及它完成自身任务时最核心的几个方面。我们将了解它的主要功能、发展历史，以及它如何催生了若干与 IP 相关的协议。

## IP Overview and Key Operational Characteristics / IP 概述与主要运行特征

IP is the core of the TCP/IP protocol suite and the main protocol at the network layer. The network layer is primarily concerned with the delivery of data between devices that may be on different networks, which are interconnected in an arbitrary manner. In other words, an internetwork. IP is the mechanism by which this data is sent on TCP/IP networks (with help from other protocols at the network layer, too, of course).

> IP 是 TCP/IP 协议族的核心，也是网络层的主要协议。网络层主要关注在可能位于不同网络上的设备之间交付数据，而这些网络是以任意方式相互连接的——换句话说，即构成一个网际网络（internetwork）。IP 正是在 TCP/IP 网络上发送此类数据的机制（当然，也离不开网络层其他协议的协助）。

Let’s look at the TCP/IP layer model and consider what IP does from an architectural standpoint. As the layer 3 protocol, it provides a service to layer 4 in the TCP/IP stack, represented mainly by the Transmission Control Protocol (TCP) and User Datagram Protocol (UDP) (see Part II-8). IP takes data that has been packaged by either TCP or UDP, manipulates it as necessary, and sends it out (see Figure 15-1).

> 让我们从 TCP/IP 分层模型的体系结构视角，来看看 IP 所承担的工作。作为第 3 层协议，IP 为 TCP/IP 协议栈中的第 4 层提供服务，而第 4 层主要由传输控制协议（TCP）和用户数据报协议（UDP）代表（参见第 II-8 部分）。IP 接收已经由 TCP 或 UDP 封装好的数据，按需对其进行处理，然后发送出去（参见图 15-1）。

This service is sometimes called internetwork datagram delivery. There are many details that explain exactly how this service is accomplished, but in a nutshell, IP sends data from point A to point B over an internetwork of connected networks.

> 这项服务有时被称为网际数据报交付（internetwork datagram delivery）。解释该服务具体如何实现的细节有很多，但简而言之，IP 的工作就是通过由多个互联网络组成的网际网络，将数据从 A 点发送到 B 点。

![Figure 15-1: The main function of IP: internetwork datagram delivery / 图 15-1：IP 的主要功能：网际数据报交付](images/fig_15_1.png)

Figure 15-1: The main function of IP: internetwork datagram delivery IP’s overall responsibility is to deliver data between devices on unconnected networks. This figure shows how IP delivers datagrams from one device to another over an internetwork; in this case, a distant client and server communicate with each other by passing IP datagrams over a series of interconnected networks.

> 图 15-1：IP 的主要功能：网际数据报交付。IP 的总体职责是在并未直接相连的网络上的设备之间交付数据。此图展示了 IP 如何通过网际网络将数据报从一台设备交付到另一台设备；在此例中，相距遥远的客户端与服务器通过在一系列互联网络间传递 IP 数据报来实现彼此通信。

> **[Key Concept / 核心概念]**
>
> While the Internet Protocol has many functions and characteristics, it can be boiled down to one primary purpose: the delivery of datagrams across an internetwork of connected networks.
>
> 尽管网际协议具有众多功能与特征，但归根结底只有一个核心目标：在由多个互联网络组成的网际网络上交付数据报。

Of course, there are many ways in which IP could have been implemented in order to accomplish this task. To understand how the designers of TCP/IP made IP work, let’s take a look at the key characteristics used to describe IP and the general manner in which it operates:

> 当然，要完成这项任务，IP 本可以有多种实现方式。为了理解 TCP/IP 的设计者是如何让 IP 运转起来的，让我们来看看用来描述 IP 及其总体运行方式的关键特征：

**Universally Addressed** In order to send data from point A to point B, it is necessary to ensure that devices know how to identify which device is point B. IP defines the addressing mechanism for the network and uses these addresses for delivery purposes.

> **全局编址（Universally Addressed）** 为了将数据从 A 点发送到 B 点，必须确保设备知道如何识别哪台设备是 B 点。IP 为网络定义了编址机制，并利用这些地址来完成数据交付。

**Underlying Protocol-Independent** IP is designed to allow the transmission of data across any type of underlying network that is designed to work with a TCP/IP stack. It includes provisions that allow it to adapt to the requirements of various lower-level protocols such as Ethernet or IEEE 802.11. IP can also run on the special data link protocols, Serial Line Interface Protocol (SLIP) and Point-to-Point Protocol (PPP), that were created for it (see Part II-1). An important example is IP’s ability to fragment large blocks of data into smaller ones in order to match the size limitations of physical networks, and then have the recipient reassemble the pieces again as needed.

> **独立于底层协议（Underlying Protocol-Independent）** IP 的设计使其能够跨越任何支持 TCP/IP 协议栈的底层网络类型传输数据。它包含适配各种底层协议（如以太网或 IEEE 802.11）要求的机制。IP 还可以运行在专门为其创建的特殊数据链路层协议之上，例如串行线路接口协议（SLIP）和点对点协议（PPP）（参见第 II-1 部分）。一个重要例子是，IP 能够将大数据块分片为更小的数据块，以匹配物理网络的长度限制，随后再由接收方按需将这些分片重新组装起来。

**Connectionless Delivery** IP is a connectionless protocol. This means that when point A wants to send data to point B, it doesn’t first set up a connection to point B and then send the data—it just makes the datagram and sends it. (See the section in Chapter 1 on connection-oriented and connectionless protocols for more information on this.)

> **无连接交付（Connectionless Delivery）** IP 是一种无连接协议。这意味着当 A 点想要向 B 点发送数据时，它不会先与 B 点建立连接再发送数据——它只是构造好数据报并直接发送。（有关此主题的更多信息，参见第 1 章中关于面向连接协议与无连接协议的章节。）

**Unreliable Delivery** IP is said to be an unreliable protocol. That doesn’t mean that one day your IP software will decide to go fishing rather than run your network. It does mean that when datagrams are sent from Device A to Device B, Device A just sends each one and then moves on to the next. IP doesn’t keep track of the ones it sent. It does not provide reliability or service-quality capabilities, such as error protection for the data it sends (though it does on the IP header), flow control, or retransmission of lost datagrams. For this reason, IP is sometimes called a best-effort protocol. It does what it can to get data to where it needs to go, but makes no guarantees that the data will actually get there.

> **不可靠交付（Unreliable Delivery）** IP 被称为一种不可靠协议。这并不是说某天你的 IP 软件会突然决定去钓鱼而撂挑子不管网络了；它的意思是，当数据报从设备 A 发送到设备 B 时，设备 A 只是逐个发出数据报，然后接着处理下一个。IP 不会追踪已发送的数据报。它不提供可靠性或服务质量保障功能，例如不对所发送的数据载荷提供差错保护（不过会对 IP 首部进行校验），也不提供流量控制或丢失数据报的重传。正因如此，IP 有时也被称为尽最大努力交付（best-effort）协议：它会竭尽所能把数据送往目的地，但不保证数据一定能够送达。

**Unacknowledged Delivery** Corresponding with its unreliable nature, IP doesn’t use acknowledgements. When Device B gets a datagram from Device A, it doesn’t send back a “thank you note” to tell Device A that the datagram was received. It leaves Device A in the dark, so to speak.

> **无确认交付（Unacknowledged Delivery）** 与其不可靠的特性相对应，IP 不使用确认机制。当设备 B 收到来自设备 A 的数据报时，它不会发回一封“感谢信”来告知设备 A 数据报已收到。可以说，它让设备 A 一直蒙在鼓里。

These last three characteristics might be enough to make you cringe, thinking that giving your data to IP would be somewhat like trusting a new car to your 16-year-old son. If you are going to build an entire network around this protocol, why design it so that it works without connections, doesn’t guarantee that the data will get there, and has no means of acknowledging receipt of data?

> 最后这三个特征可能足以让你心里打鼓，觉得把数据交给 IP 就好比把一辆新车交给 16 岁的儿子去开。既然要围绕这个协议构建整个网络，为什么还要把它设计成无连接、不保证数据送达、且没有任何接收确认手段的样子呢？

The reason is simple: Establishing connections, guaranteeing delivery, error checking, and similar insurance-type functions have a cost in performance. It takes time, computer resources, and network bandwidth to perform these tasks, and they aren’t always necessary for every application. Now, consider that IP carries pretty much all user traffic on a TCP/IP network. To build this complexity into IP would burden all traffic with this overhead, whether or not it was needed.

> 原因很简单：建立连接、保证交付、差错校验以及类似的“保险”型功能都会带来性能代价。执行这些任务需要耗费时间、计算机资源和网络带宽，而且并非所有应用程序都需要它们。再想想，IP 几乎承载了 TCP/IP 网络上的全部用户流量。如果把这些复杂机制都内置到 IP 中，那么无论是否需要，所有流量都将背负这份额外开销。

The solution taken by the designers of TCP/IP was to exploit the power of layering. If service-quality features such as connections, error checking, or guaranteed delivery are required by an application, they are provided at the transport layer (or possibly, the application layer). On the other hand, applications that don’t need these features can avoid using them. This is the major distinction between the two TCP/IP transport layer protocols: TCP and UDP. TCP is full featured but a bit slower than UDP; UDP is spartan in its capabilities, but faster than TCP. This system is really the best of both worlds, and it works.

> TCP/IP 设计者采取的解决方案是充分发挥分层的威力。如果某个应用程序需要连接管理、差错校验或可靠交付等服务质量特性，这些功能就由传输层（或者应用层）来提供；另一方面，不需要这些特性的应用程序则可以避开它们。这正是 TCP/IP 两种传输层协议——TCP 和 UDP——之间的主要区别：TCP 功能完备，但速度比 UDP 稍慢；UDP 功能极为精简，但速度比 TCP 更快。这种设计真正做到了两全其美，而且行之有效。

## IP Functions / IP 的功能

The exact number of IP functions depends on where you draw the line between certain activities. For explanatory purposes, however, I view IP as having four basic functions (or more accurately, function sets):

> IP 具体有多少项功能，取决于你如何在某些活动之间划定界线。不过，为了便于讲解，我将 IP 视为具有四项基本功能（或者更准确地说，四个功能集合）：

**Addressing** Before it can deliver datagrams, IP must know where to deliver them. For this reason, IP includes a mechanism for host addressing. Furthermore, since IP operates over internetworks, its system is designed to allow for the unique addressing of devices across arbitrarily large networks. It also contains a structure to facilitate the routing of datagrams to distant networks, if that is required. Since most of the other TCP/IP protocols use IP, an understanding the IP addressing scheme is of vital importance to comprehending much of what goes on in TCP/IP. It is explored fully in Chapters 16 through 20.

> **编址（Addressing）** 在交付数据报之前，IP 必须知道要将它们发往何处。因此，IP 包含了一套主机编址机制。此外，由于 IP 运行在网际网络之上，其编址体系被设计为允许在任意规模的网络中对设备进行唯一编址。它还具备一种内在结构，以便在需要时支持将数据报路由到远端网络。由于绝大多数其他 TCP/IP 协议都依赖 IP，理解 IP 编址方案对于领会 TCP/IP 中许多运作机制至关重要。第 16 章至第 20 章将对此进行全面探讨。

**Data Encapsulation and Formatting/Packaging** As the TCP/IP network layer protocol, IP accepts data from the transport layer protocols UDP and TCP. It then encapsulates this data into an IP datagram using a special format prior to transmission.

> **数据封装与格式化/打包（Data Encapsulation and Formatting/Packaging）** 作为 TCP/IP 的网络层协议，IP 接收来自传输层协议 UDP 和 TCP 的数据，然后在传输之前采用特定格式将这些数据封装成 IP 数据报。

**Fragmentation and Reassembly** IP datagrams are passed down to the data link layer for transmission on the local network. However, the maximum frame size of each physical and data link network using IP may be different. For this reason, IP includes the ability to fragment IP datagrams into pieces, so that they can each be carried on the local network. The receiving device uses the reassembly function to re-create the whole IP datagram. Some people view fragmentation and reassembly as distinct functions, though clearly they are complementary, and I view them as being part of the same job.

> **分片与重组（Fragmentation and Reassembly）** IP 数据报会被向下传递给数据链路层，以便在本地网络上进行传输。然而，使用 IP 的每个物理网络和数据链路网络的最大帧长度可能各不相同。因此，IP 具备将 IP 数据报分片为若干小块的能力，使每一片都能在本地网络上传输；接收设备则利用重组功能重新还原出完整的 IP 数据报。有些人将分片与重组视为两项独立的功能，但显然它们相辅相成，我将其归为同一项工作。

**Routing and Indirect Delivery** When an IP datagram must be sent to a destination on the same local network, you can do this easily with the network’s underlying local area network (LAN), wireless LAN (WLAN), or wide area network (WAN) protocol, using what is sometimes called direct delivery. However, in many (if not most cases) the final destination is on a distant network that isn’t directly attached to the source. In this situation, the datagram must be delivered indirectly. This is accomplished by routing the datagram through intermediate devices (routers). IP accomplishes this in concert with support from the other protocols including the Internet Control Message Protocol (ICMP) and the TCP/IP gateway/routing protocols such as the Routing Information Protocol (RIP) and the Border Gateway Protocol (BGP).

> **路由与间接交付（Routing and Indirect Delivery）** 当需要将 IP 数据报发送到同一本地网络上的目的地时，可以直接借助底层的局域网（LAN）、无线局域网（WLAN）或广域网（WAN）协议轻松完成，这有时被称为直接交付（direct delivery）。然而，在许多（甚至大多数）情况下，最终目的地位于并未与源端直接相连的远端网络上。此时，数据报必须通过间接交付来送达，即借助中间设备（路由器）对数据报进行路由转发。IP 在其他协议的协同支持下完成这一过程，包括网际控制报文协议（ICMP）以及 TCP/IP 网关/路由协议，如路由信息协议（RIP）和边界网关协议（BGP）。

## IP History, Standards, Versions, and Closely Related Protocols / IP 的历史、标准、版本及密切相关协议

Since IP is really the architectural foundation for the entire TCP/IP protocol suite, you might have expected that it was created first, and that the other protocols were built upon it. That’s usually how you build a structure, after all! The history of IP, however, is a bit more complex. The functions it performs were defined at the birth of the protocol, but IP itself didn’t exist for the first few years that the protocol suite was being defined.

> 既然 IP 实际上是整个 TCP/IP 协议族的体系结构基石，你可能会以为它是最先被创建出来的，其他协议都是建立在它之上的——毕竟盖房子通常都是先打地基！然而，IP 的历史要稍微复杂一些。虽然它所执行的功能在协议族诞生之初就已定义，但在该协议族制定最初的几年里，IP 本身并不作为独立协议存在。

I explore the early days of TCP/IP in Chapter 8, which provides an overview of the suite as a whole. What is notable about the development of IP is that its functions were originally part of TCP. As a formal protocol, IP was born when an early version of TCP developed in the 1970s for predecessors of the modern Internet was split into TCP at layer 4 and IP at layer 3. The key milestone in the development of IP was the publication of RFC 791, “Internet Protocol,” in September 1981. This standard, a revision of the similar RFC 760 of the previous year, defined the core functionality and characteristics of the version of IP that has been in widespread use for the last two decades.

> 我在第 8 章对整个协议族做概述时探讨了 TCP/IP 的早期历史。IP 发展历程中值得注意的是，它的功能最初曾是 TCP 的一部分。作为一项正式协议，IP 诞生于 20 世纪 70 年代——当时为现代互联网前身所开发的早期 TCP 被拆分成了第 4 层的 TCP 和第 3 层的 IP。IP 发展过程中的关键里程碑是 1981 年 9 月发布的 RFC 791《网际协议》（Internet Protocol）。该标准是对前一年发布的类似文档 RFC 760 的修订，它定义了近二十年来一直广泛使用的这一版本 IP 的核心功能与特征。

### IP Versions and Version Numbers / IP 版本与版本号

The IP defined in RFC 791 was the first widely used version of IP. Interestingly, however, it is not version 1 of IP but version 4! This would of course imply that there were earlier versions of the protocol at one point. Interestingly, however, there really weren’t. IP was created when its functions were split out from an early version of TCP that combined both TCP and IP functions. TCP evolved through three earlier versions and was split into TCP and IP for version 4. That version number was applied to both TCP and IP for consistency.

> RFC 791 所定义的 IP 是第一个得到广泛应用的 IP 版本。不过有趣的是，它并不是 IP 第 1 版，而是第 4 版！这听起来似乎意味着此前曾有过更早版本的 IP 协议。但耐人寻味的是，实际上并没有。IP 是在将原本同时包含 TCP 和 IP 功能的早期 TCP 拆分后才诞生的。TCP 历经了三个早期版本，在第 4 版时被拆分为 TCP 和 IP。为保持一致性，这个版本号被同时赋予了 TCP 和 IP。

> **[Key Concept / 核心概念]**
>
> Version 4 of the Internet Protocol (IP) is actually the first version that was widely deployed and is currently the one in widespread use.
>
> 网际协议（IP）的第 4 版实际上是第一个被广泛部署的版本，也是目前普遍使用的版本。

So, when you use IP today, you are using IP version 4, which is frequently abbreviated IPv4. Unless otherwise qualified, it’s safe to assume that IP means IP version 4—at least for the next few years. (This version number is carried in the appropriate field of all IP datagrams, as described in the topic discussing the IP datagram format in Chapter 21.)

> 因此，今天当你使用 IP 时，你使用的就是 IP 第 4 版，通常简称为 IPv4。除非另有说明，否则完全可以放心认为“IP”指的就是 IP 第 4 版——至少在未来几年内仍是如此。（该版本号携带在所有 IP 数据报的相应字段中，详见第 21 章关于 IP 数据报格式的主题。）

Given that it was originally designed for an internetwork a tiny fraction of the size of our current Internet, IPv4 has proven itself remarkably capable. Various additions and changes have been made over time to how IP is used, especially with respect to addressing, but the core protocol is basically what it was in the early 1980s. There’s good reason for this. Changing something as fundamental as IP requires a great deal of development effort and also introduces complexities during transition.

> 考虑到它最初只是为一个规模远不及当今互联网九牛一毛的网际网络而设计，IPv4 已经证明了自己极其出色的适应能力。随着时间推移，人们在 IP 的使用方式上（尤其是编址方面）做出了各种补充和改动，但其核心协议基本仍保持着 20 世纪 80 年代初的原貌。这背后有充分的理由：改动像 IP 这样基础性的协议需要耗费巨大的开发精力，而且在过渡期间还会引入诸多复杂问题。

IPv4 has served us well, but people understood that, for various reasons, a new version of IP would eventually be required. Due to the difficulties associated with making such an important change, development of this new version of IP has actually been under way since the mid-1990s. This new version of IP is formally called Internet Protocol version 6 (IPv6) and also sometimes referred to as IP Next Generation or IPng. I discuss the reasons why IPv6 was developed and how it differs from IPv4 in considerable detail in Part II-4 of this book.

> IPv4 一直很好地服务着我们，但人们也明白，出于种种原因，终究还是需要一个新版本的 IP。由于推行如此重大的变革困难重重，这一新版 IP 的研发实际上自 20 世纪 90 年代中期便已启动。该新版 IP 的正式名称是网际协议第 6 版（IPv6），有时也被称为下一代 IP（IP Next Generation 或 IPng）。我在本书第 II-4 部分中相当详细地讨论了开发 IPv6 的原因以及它与 IPv4 的区别。

A natural question at this point is, “What happened to version 5 of IP?” The answer is that it doesn’t exist. While this may seem confusing, version 5 was in fact intentionally skipped in order to avoid confusion, or at least to rectify it. The problem with version 5 relates to an experimental TCP/IP protocol called the Internet Stream Protocol, version 2, originally defined in RFC 1190. This protocol was originally seen by some as being a peer of IP at the Internet layer in the TCP/IP architecture, and in its standard version, these packets were assigned IP version 5 to differentiate them from normal IP packets (version 4). This protocol apparently never went anywhere, but to be absolutely sure that there would be no confusion, version 5 was skipped over in favor of version 6.

> 说到这里，一个很自然的问题便是：“那 IP 第 5 版怎么了？”答案是它并不存在。虽然这听起来令人费解，但第 5 版实际上是为了避免混淆（或者至少是为了消除已有混淆）而故意跳过的。第 5 版的问题源于一种实验性的 TCP/IP 协议——网际流协议第 2 版（Internet Stream Protocol, version 2），最初定义于 RFC 1190。起初有人将该协议视为 TCP/IP 体系结构网际层中与 IP 平级的协议，在其标准版本中，这类分组被分配了 IP 版本号 5，以区别于普通的 IP 分组（版本号 4）。该协议后来显然没有发展起来，但为了彻底杜绝混淆，版本号 5 被直接跳过，转而采用了版本号 6。

### IP-Related Protocols / 与 IP 相关的协议

In addition to the old and new versions of IP, there are several protocols that are IP-related. These are protocols that add to or expand on the capabilities of IP functions for special circumstances, but they are not part of IP proper. These are as follows:

> 除了新旧版本的 IP 之外，还有若干与 IP 相关的协议。这些协议针对特定场景补充或扩展了 IP 的功能，但它们并不属于 IP 协议本身。具体如下：

**IP Network Address Translation (IP NAT or NAT)** This protocol provides IP address translation capabilities that allow private networks to be interfaced to public networks in a flexible manner. It allows public IP addresses to be shared and improves security by making it more difficult for hosts on the public network to gain unauthorized access to hosts. It is commonly called NAT. This protocol is discussed in Chapter 28.

> **IP 网络地址转换（IP NAT 或 NAT）** 该协议提供 IP 地址转换功能，使私有网络能够以灵活的方式接入公有网络。它允许多个设备共享公有 IP 地址，并通过增加公网主机未经授权访问内网主机的难度来提高安全性。该协议通常简称为 NAT，将在第 28 章中讨论。

**IP Security (IPsec)** IPsec defines a set of subprotocols that provide a mechanism for the secure transfer of data using IP. It is rapidly growing in popularity as a security protocol that enables virtual private networks. This protocol is discussed in Chapter 29.

> **IP 安全（IPsec）** IPsec 定义了一组子协议，为使用 IP 安全传输数据提供了机制。作为支撑虚拟专用网络（VPN）的安全协议，它正迅速普及。该协议将在第 29 章中讨论。

**Mobile IP** This is a protocol that addresses some of the difficulties associated with using IP on computers that frequently move from one network to another. It provides a mechanism that allows data to be automatically routed to a mobile host (such as a notebook computer), without requiring a constant reconfiguration of the device’s IP address. This protocol is discussed in Chapter 30.

> **移动 IP（Mobile IP）** 该协议旨在解决在频繁从一个网络移动到另一个网络的计算机上使用 IP 时遇到的一些难题。它提供了一种机制，使数据能够自动路由到移动主机（如笔记本电脑），而无需不断重新配置设备的 IP 地址。该协议将在第 30 章中讨论。

# Chapter 16: IPv4 Addressing Concepts and Issues / 第 16 章 IPv4 编址的概念与问题

The primary job of the Internet Protocol (IP) is delivering messages between devices, and like any good delivery service, it can’t do its job too well if it doesn’t know where the recipients are located. Obviously then, one of the most important functions of IP is addressing. IP addressing is used not only to uniquely identify IP addresses, but also to facilitate the routing of IP datagrams over internetworks. IP addresses are used and referred to extensively in TCP/IP networking.

> 网际协议（IP）的首要职责是在设备之间交付报文；正如任何优秀的递送服务一样，如果不知道收件人在哪里，它就无法出色地完成任务。因此显而易见，IP 最重要的功能之一就是编址。IP 编址不仅用于唯一标识 IP 地址（注：此处指网络接口），还用于支持 IP 数据报在网际网络上的路由转发。在 TCP/IP 网络中，IP 地址被广泛使用和引用。

Even though the original IP addressing scheme was relatively simple, it has become complex over time as changes have been made to it to allow it to deal with various addressing requirements. The more advanced styles of IP addressing, such as subnetting and classless addressing, are the ones used most in modern networks. However, they can be a bit confusing to understand. To help make sense of them, we must start at the beginning with a discussion of the fundamentals of IP addressing.

> 尽管最初的 IP 编址方案相对简单，但随着人们不断对其进行修改以应对各种编址需求，它逐渐变得复杂起来。更高级的 IP 编址方式（例如子网划分和无类编址）是现代网络中最常采用的方案，但理解起来可能稍显晦涩。为了弄懂它们，我们必须从头开始，先探讨 IP 编址的基础知识。

In this chapter, I begin a larger exploration of IP addressing by explaining the key concepts and issues behind it. I begin with an overview of IP addressing and a discussion of what it is all about. I describe the size of IP addresses, the concept of its address space, and the notation usually used for IP addresses. I provide basic information on the structure of an IP address and how it is divided into a network identifier and host identifier. I then describe the different types of IP addresses and the additional information, such as a subnet mask and default gateway, that often accompanies an IP address on larger networks. I provide a brief description of how multiple addresses are sometimes assigned to single devices and why. I conclude with a description of the process by which public IP addresses are registered and managed, and the organizations that do this work for the global Internet.

> 在本章中，我将从解释 IP 编址背后的核心概念和关键问题入手，开启对 IP 编址的全面探索。首先概述 IP 编址并探讨其本质含义；接着介绍 IP 地址的长度、地址空间的概念以及 IP 地址常用的表示法；然后提供有关 IP 地址结构的基本信息，说明它如何划分为网络标识和主机标识；随后描述不同类型的 IP 地址，以及在较大型网络中通常伴随 IP 地址出现的附加信息（例如子网掩码和默认网关）；接着简要说明为何有时会为单台设备分配多个地址以及具体方式；最后介绍公有 IP 地址的注册与管理流程，以及负责全球互联网这项工作的相关机构。

> **[Background Information / 背景信息]**
>
> If you are not familiar with at least the basics of how binary numbers work, and also with how to convert between binary and decimal numbers, I recommend reading Chapter 4, which provides some background on data representation and the mathematics of computing, before you proceed here.
>
> 如果你还不熟悉二进制数的基本原理以及二进制与十进制之间的转换方法，建议在继续阅读本章之前先阅读第 4 章，该章介绍了数据表示法与计算数学的相关背景知识。

## IP Addressing Overview and Fundamentals / IP 编址概述与基础

IP addressing is important because it facilitates the primary function of the IP: the delivery of datagrams across an internetwork. When you examine this in more detail, it becomes apparent that the IP address actually has two different functions, as follows:

> IP 编址之所以重要，是因为它支撑着 IP 的首要功能——跨网际网络交付数据报。如果更细致地审视，你会发现 IP 地址实际上承担着两项不同的功能，具体如下：

**Network Interface Identification** Like a street address, the IP address provides unique identification of the interface between a device and the network. This is required to ensure that the datagram is delivered to the correct recipients.

> **网络接口标识（Network Interface Identification）** 就像街道门牌号一样，IP 地址为设备与网络之间的接口提供唯一标识。这是确保数据报交付给正确接收方所必需的。

**Routing** When the source and destination of an IP datagram are not on the same network, the datagram must be delivered indirectly using intermediate systems. This is a process called routing. The IP address is an essential part of the system used to route datagrams.

> **路由（Routing）** 当 IP 数据报的源端和目的端不在同一网络上时，数据报必须借助中间系统进行间接交付，这一过程称为路由。IP 地址是用于路由数据报的体系中不可或缺的组成部分。

You may have noticed a couple of things about this short list. One is that I said the IP address identifies the network interface, not that it identifies the device itself. This distinction is important because it underscores the concept that IP is oriented around connections to a large, virtual network at layer 3, which can span multiple physical networks. Some devices, such as routers, will have more than one network connection, necessary to take datagrams from one network and route them onto another. This means they will also have more than one IP address—one per connection.

> 你可能已经注意到了这个简短列表中的两点。其一，我说的是 IP 地址标识“网络接口”，而不是标识设备本身。这一区分非常重要，因为它强调了这样一个理念：IP 是面向第 3 层大型虚拟网络上的连接而设计的，而该虚拟网络可以跨越多个物理网络。某些设备（如路由器）拥有不止一个网络连接，以便将数据报从一个网络接收并路由转发到另一个网络。这意味着它们也会拥有不止一个 IP 地址——每个连接对应一个。

You might also find it curious that I said that the IP address facilitates routing. How can it do that? The answer is that the addressing system is designed with a structure that can be interpreted to allow routers to determine what to do with a datagram based on the values in the address. Numbers related to the IP address, such as the subnet mask when subnetting is used, support this function.

> 你可能还会对“IP 地址支持路由”这一说法感到好奇。它是如何做到的呢？答案在于，编址体系本身被赋予了一种可解析的结构，使路由器能够根据地址中的数值来决定如何处理数据报。与 IP 地址相关的辅助数值（例如划分子网时使用的子网掩码）也支撑着这一功能。

Let’s look at some of the more important issues and characteristics associated with IP addresses in general terms.

> 下面我们从总体上看看与 IP 地址相关的一些较为重要的问题与特征。

### Number of IP Addresses Per Device / 每台设备的 IP 地址数量

Any device that has data sent to it at the network layer will have at least one IP address: one per network interface. This means that normal hosts such as computers and network-capable printers usually get one IP address, while routers get more than one IP address. Some special hosts may have more than one IP address if they are multihomed—connected to more than one network.

> 任何在网络层接收数据的设备都至少拥有一个 IP 地址：每个网络接口对应一个。这意味着计算机和联网打印机等普通主机通常只有一个 IP 地址，而路由器则拥有多个 IP 地址。某些特殊主机如果是多宿主（multihomed）的——即连接到不止一个网络——也可能拥有多个 IP 地址。

Lower-level network interconnection devices—such as repeaters, bridges, and switches—don’t require an IP address because they pass traffic based on layer 2 (data link layer) addresses. Network segments connected by bridges and switches form a single broadcast domain, and any devices on them can send data to each other directly without routing. To IP, these devices are essentially invisible; they are no more significant than the wires that connect devices together (with a couple of exceptions). Such devices may, however, optionally have an IP address for management purposes. In this regard, they are acting like a regular host on the network.

> 较低层次的网络互联设备——如中继器、网桥和交换机——不需要 IP 地址，因为它们是基于第 2 层（数据链路层）地址来转发流量的。由网桥和交换机连接起来的网段构成同一个广播域，其上的任何设备都可以直接互相发送数据而无需路由。对于 IP 而言，这些设备本质上是不可见的，其作用与连接设备的网线无异（少数例外情况除外）。不过，这类设备也可以选择性地配置一个用于管理目的的 IP 地址；在这方面，它们的行为就像网络上的普通主机一样。

Figure 16-1 shows the IP interfaces of a few common LAN devices as small circles. Each regular host has one interface, while the router that serves this LAN has three, since it connects to three different networks. Note that the LAN switch has no IP interfaces; it connects the hosts and router at layer 2. (Also see Figure 16-5, which shows the IP interfaces of devices in a more complex configuration.)

> 图 16-1 用小圆圈标出了几种常见局域网设备的 IP 接口。每台普通主机有一个接口，而服务于该局域网的路由器有三个接口，因为它连接着三个不同的网络。请注意，局域网交换机没有 IP 接口，它是在第 2 层将主机与路由器连接起来的。（另见图 16-5，其中展示了更复杂配置下各设备的 IP 接口。）

![Figure 16-1: IP interfaces for common network devices / 图 16-1：常见网络设备的 IP 接口](images/fig_16_1.png)

Figure 16-1: IP interfaces for common network devices Regular hosts have one interface; routers usually have more than one; and switches have none (because they operate at layer 2).

> 图 16-1：常见网络设备的 IP 接口。普通主机有一个接口；路由器通常有不止一个接口；而交换机没有接口（因为它们工作在第 2 层）。

### Address Uniqueness and Network Specificity / 地址唯一性与网络特定性

Each IP address on a single internetwork must be unique. (This seems rather obvious, although there are exceptions in IPv6, in the form of special anycast addresses, as discussed in Chapter 25.)

> 在同一个网际网络上，每个 IP 地址都必须是唯一的。（这一点似乎显而易见，不过在 IPv6 中存在特例，即特殊的任播地址，详见第 25 章。）

Since IP addresses represent network interfaces and are used for routing, the IP address is specific to the network to which it is connected. If the device moves to a new network, the IP address will usually have to change as well. For the full reason why, see the discussion of basic IP address structure later in this chapter. This issue was a primary motivation for the creation of Mobile IP (covered in Chapter 30).

> 由于 IP 地址代表网络接口且用于路由，因此 IP 地址与其所连接的网络密切相关。如果设备移动到了一个新的网络，它的 IP 地址通常也必须随之改变。关于其中完整的原因，请参见本章后面关于 IP 基本地址结构的讨论。这一问题正是催生移动 IP（第 30 章介绍）的主要动因。

### Contrasting IP Addresses and Data Link Layer Addresses / IP 地址与数据链路层地址的对比

IP addresses are used for network-layer data delivery across an internetwork. This makes IP addresses quite different from the data link layer address of a device, such as its Ethernet MAC address. (In TCP/IP parlance, these are sometimes called physical addresses or hardware addresses.)

> IP 地址用于跨越网际网络的网络层数据交付，这使 IP 地址与设备的数据链路层地址（例如以太网 MAC 地址）截然不同。（在 TCP/IP 术语中，数据链路层地址有时被称为物理地址或硬件地址。）

At the network layer, a single datagram may be sent from Device A to Device B. However, the actual delivery of the datagram may require that it passes through a dozen or more physical devices if Device A and Device B are not on the same network.

> 在网络层，一个数据报可能从设备 A 发往设备 B；但如果设备 A 和设备 B 不在同一个网络上，该数据报的实际交付过程可能需要途经十几个甚至更多的物理设备。

It is also necessary to provide a function that maps between IP and data link layer addresses. In TCP/IP, this is the job of the Address Resolution Protocol (ARP; see Chapter 13).

> 此外，还必须提供一种在 IP 地址与数据链路层地址之间进行映射的功能。在 TCP/IP 中，这项工作由地址解析协议（ARP，参见第 13 章）负责。

In a physical network such as an Ethernet, the MAC address is all the information needed to send data between devices. In contrast, an IP address represents only the final delivery point of the datagram. The route taken depends on the characteristics of the network paths between the source and destination devices. It is even possible that there may not be a route between any two devices, which means two devices cannot exchange data, even if they know each other’s addresses!

> 在以太网这样的物理网络中，仅凭 MAC 地址就足以在设备之间发送数据。相比之下，IP 地址只代表数据报的最终交付终点；实际经过的路径取决于源设备与目的设备之间各条网络路径的特性。甚至有可能任意两台设备之间根本不存在可达路由，这意味着即便它们知道彼此的 IP 地址，也无法交换数据！

### Private and Public IP Network Addresses / 私有与公有 IP 网络地址

There are two distinct ways that a network can be set up with IP addresses. On a private network, a single organization controls the assignment of the addresses for all devices; they have pretty much absolute control to do what they wish in selecting numbers, as long as each address is unique.

> 为网络配置 IP 地址有两种截然不同的方式。在私有网络中，由单个组织控制所有设备的地址分配；只要确保每个地址唯一，该组织几乎可以随心所欲地挑选地址编号。

In contrast, on a public network, a mechanism is required to ensure that organizations don’t use overlapping addresses and that they enable efficient routing of data between organizations. The best-known example of this is the Internet, where public IP registration and management facilities have been created to address this issue. There are also advanced techniques now, such as IP Network Address Translation (NAT), which allow a network using private addresses to be interfaced to a public TCP/IP network.

> 相反，在公有网络中，必须有一套机制来确保不同组织不会使用相互重叠的地址，并实现组织间数据的高效路由。最著名的例子便是互联网，为此人们专门建立了公有 IP 注册与管理体系来解决这一问题。如今还有诸如 IP 网络地址转换（NAT）这样的高级技术，允许使用私有地址的网络与公有 TCP/IP 网络实现互联。

### IP Address Configuration and Addressing Types / IP 地址配置与编址类型

IP addresses can be set up as either a static or dynamic configuration. In a static configuration setup, each device is manually configured with an IP address that doesn’t change. This is fine for small networks but quickly becomes an administrative nightmare in larger networks, when changes are required. The alternative, dynamic configuration, allows IP addresses to be assigned to devices and changed under software control. The two host configuration protocols, BOOTP and DHCP, were created to fill this latter function (see Part III-3).

> IP 地址既可以采用静态配置，也可以采用动态配置。在静态配置方式下，每台设备都需要手动设置一个固定不变的 IP 地址。这对于小型网络而言尚可应付，但在较大型网络中一旦需要变更，便会迅速演变成一场管理噩梦。另一种替代方式是动态配置，它允许在软件控制下向设备自动分配和更改 IP 地址。引导协议（BOOTP）和动态主机配置协议（DHCP）这两种主机配置协议正是为此功能而诞生的（参见第 III-3 部分）。

Additionally, provision is included in the IP addressing scheme for all three basic types of addressing: unicast, multicast, and broadcast.

> 此外，IP 编址方案还涵盖了对全部三种基本编址类型的支持：单播（unicast）、组播（multicast）和广播（broadcast）。

> **[Key Concept / 核心概念]**
>
> IP addresses serve the dual function of device identification and routing. Each network interface requires one IP address, which is network specific. IP addresses can be either statically or dynamically allocated, and come in unicast, multicast, and broadcast forms.
>
> IP 地址兼具设备标识与路由两项功能。每个网络接口都需要一个 IP 地址，且该地址与所在网络相关。IP 地址既可静态分配也可动态分配，并分为单播、组播和广播三种形式。

## IP Address Size, Address Space, and Notation / IP 地址长度、地址空间与表示法

Now that you have looked at the general issues and characteristics associated with IP addresses, it’s time to get past the introductions and dig into the “meat” of the IP address discussion. Let’s start by looking at the physical construction and size of the IP address and how it is referred to and used.

> 了解了与 IP 地址相关的一般性问题和特征之后，现在是时候跳过引言，深入探讨 IP 地址的核心内容了。让我们先从 IP 地址的物理构成、长度以及它的表示和使用方式入手。

### IP Address Size and Binary Notation / IP 地址长度与二进制表示法

At its simplest, the IP address is just a 32-bit binary number: a set of 32 ones or zeros. At their lowest levels, computers always work in binary, and this also applies to networking hardware and software. While different meanings are ascribed to different bits in the address, the address itself is just a 32-digit binary number.

> 从最简单的层面来看，IP 地址不过是一个 32 位的二进制数：由 32 个 1 或 0 组成的序列。在最底层，计算机始终以二进制方式工作，网络硬件和软件也是如此。虽然地址中的不同比特位被赋予了不同含义，但地址本身就是一个 32 位的二进制数。

People don’t work too well with binary numbers, because they are long and complicated, and the use of only two digits makes them hard to differentiate. (Quick, which of these is larger: 11100011010100101001100110110001 or 11100011010100101001101110110001?) For this reason, when you use IP addresses, you don’t work with them in binary except when absolutely necessary.

> 人类并不擅长直接处理二进制数，因为它们冗长繁杂，而且只用到两个数字，极难分辨。（快答一下，下面两个数哪个更大：11100011010100101001100110110001 还是 11100011010100101001101110110001？）因此，在使用 IP 地址时，除非绝对必要，否则我们不会以二进制形式操作它们。

The first thing that people would naturally do with a long string of bits is to split it into four eight-bit octets (or bytes, even though the two aren’t technically the same; see Chapter 4), to make it more manageable. So 11100011010100101001101110110001 would become 11100011 - 01010010 - 10011101 - 10110001. Then you could convert each of those octets into a more manageable two-digit hexadecimal number to yield the following: E3 - 52 - 9D - B1. This is, in fact, the notation used for IEEE 802 MAC addresses, except that they are 48 bits long, so they have six two-digit hex numbers, and they are usually separated by colons, not dashes, as I used here.

> 面对一长串比特，人们最自然的第一步做法就是将其拆分为四个 8 位八位组（octet，或称字节，尽管两者在技术上并不完全相同，参见第 4 章），以便管理。于是 11100011010100101001101110110001 就会变成 11100011 - 01010010 - 10011101 - 10110001（注：原书此处第三段由 10011011 笔误为 10011101，对应后文十六进制 9D 及十进制 157）。接着可以将每个八位组转换成更易于处理的双位十六进制数，得到：E3 - 52 - 9D - B1。实际上，这正是 IEEE 802 MAC 地址所采用的表示法，只不过 MAC 地址长 48 位，因此有六个双位十六进制数，且通常用冒号而非我这里使用的连字符分隔。

(Incidentally, the second binary number is the larger one.)

> （顺便一提，上面那两个二进制数中，第二个更大。）

### IP Address Dotted Decimal Notation / IP 地址的点分十进制表示法

Most people still find hexadecimal a bit difficult to work with. So, IP addresses are normally expressed with each octet of eight bits converted to a decimal number and the octets separated by a period (a dot). Thus, the previous example would become 227.82.157.177, as shown in Figure 16-2. This is usually called dotted decimal notation for rather obvious reasons. Each of the octets in an IP address can take on the values from 0 to 255, so the lowest value is theoretically 0.0.0.0 and the highest is 255.255.255.255.

> 大多数人仍然觉得十六进制用起来有些吃力。因此，IP 地址通常会将每个 8 位八位组转换为一个十进制数，并在各八位组之间用句点（圆点）分隔。这样，前面的例子就会变成 227.82.157.177，如图 16-2 所示。出于显而易见的原因，这通常被称为点分十进制表示法（dotted decimal notation）。IP 地址中的每个八位组可以取 0 到 255 之间的值，因此理论上最小值是 0.0.0.0，最大值是 255.255.255.255。

> **[Key Concept / 核心概念]**
>
> IP addresses are 32-bit binary numbers, which can be expressed in binary, hexadecimal, or decimal form. Most commonly, they are expressed by dividing the 32 bits into four bytes and converting each to decimal, then separating these numbers with dots to create dotted decimal notation.
>
> IP 地址是 32 位二进制数，可用二进制、十六进制或十进制形式表示。最常见的表示方式是将这 32 位划分为四个字节，将每个字节转换为十进制数，再用圆点分隔，形成点分十进制表示法。

![Figure 16-2: IP address binary, hexadecimal, and dotted decimal representations / 图 16-2：IP 地址的二进制、十六进制与点分十进制表示](images/fig_16_2.png)

Figure 16-2: IP address binary, hexadecimal, and dotted decimal representations The binary, hexadecimal, and decimal representations of an IP address are all equivalent.

> 图 16-2：IP 地址的二进制、十六进制与点分十进制表示。IP 地址的二进制、十六进制和十进制表示形式完全等价。

Dotted decimal notation provides a convenient way to work with IP addresses when communicating among people. Never forget that to the computers, the IP address is always a 32-bit binary number; you’ll understand the importance of this when you look at how the IP address is logically divided into components in the next topic, and when you examine techniques that manipulate IP addresses, such as subnetting.

> 点分十进制表示法为人们之间交流和处理 IP 地址提供了极大便利。但切记，对于计算机而言，IP 地址始终是一个 32 位的二进制数；当你在下一个主题中了解 IP 地址在逻辑上如何划分为各个组成部分，以及研究诸如子网划分之类操作 IP 地址的技术时，就会体会到这一点有多重要。

### IP Address Space / IP 地址空间

Since the IP address is 32 bits wide, this provides a theoretical address space of 2³², or 4,294,967,296 addresses. This seems like quite a lot of addresses, and in some ways, it is. However, as you will see, due to how IP addresses are structured and allocated, not every one of those addresses can actually be used.

> 由于 IP 地址宽 32 位，这提供了 2³² 即 4,294,967,296 个地址的理论地址空间。这听起来像是极其庞大的地址数量，从某些角度来看也确实如此。然而正如你即将看到的，由于 IP 地址的结构和分配方式，并非其中每一个地址都能实际使用。

One of the unfortunate legacies of the fact that IP was originally created on a rather small internetwork is that decisions were made that wasted much of the address space. For example, all IP addresses starting with 127 in the first octet are reserved for the loopback function. Just this one decision makes 1/256th of the total number, or 16,277,216 addresses, no longer available. There are also other ways that the IP address space was not conserved. This caused difficulty as the Internet grew in size. (You’ll see more about this in Chapter 17, which covers classful addressing.)

> IP 最初诞生于一个相当小型的网际网络，这留下了一个令人遗憾的历史遗留问题：早期做出的一些决策浪费了大量地址空间。例如，所有第一个八位组以 127 开头的 IP 地址都被保留用于环回（loopback）功能。仅这一个决定就使总地址数的 1/256——即 16,277,216（注：原书此处笔误，2²⁴ 实际应为 16,777,216）个地址——无法用于常规分配。此外还有其他未能节约 IP 地址空间的做法，随着互联网规模的膨胀，这些做法带来了严峻挑战。（第 17 章讲解有类编址时将进一步介绍。）

> **[Key Concept / 核心概念]**
>
> Since IP addresses are 32 bits long, the total address space of IPv4 is 2³² or 4,294,967,296 addresses. However, not all of these addresses can be used, for a variety of reasons.
>
> 由于 IP 地址长 32 位，IPv4 的总地址空间为 2³² 即 4,294,967,296 个地址。但出于种种原因，并非所有这些地址都可供使用。

This IP address space dictates the limit on the number of addressable interfaces in each IP internetwork. So, if you have a private network, you can, in theory, have four-billion-plus addresses. However, in a public network such as the Internet, all devices must share the available address space. Techniques such as Classless Inter-Domain Routing (CIDR), or supernetting, and NAT were designed in part to utilize the existing Internet IP address space more efficiently. IPv6 expands the IP address size from 32 bits all the way up to 128, which increases the address space to a ridiculously large number and makes the entire matter of address space size moot.

> 这一 IP 地址空间决定了每个 IP 网际网络中可编址接口数量的上限。因此，如果你拥有一个私有网络，理论上可以拥有超过四十亿个地址。但在互联网这样的公有网络中，所有设备都必须共享这片可用地址空间。无类域间路由（CIDR，即超网划分）和 NAT 等技术，在某种程度上正是为了更高效地利用现有的互联网 IP 地址空间而设计的。IPv6 则将 IP 地址长度从 32 位一路扩展到 128 位，使地址空间增大到一个惊人的天文数字，从而彻底消除了地址空间大小的问题。

## IP Basic Address Structure and Main Components / IP 基本地址结构与主要组成部分

As I mentioned in the IP addressing overview, one of the ways that IP addresses are used is to facilitate the routing of datagrams in an IP internetwork. This is made possible because of the way that IP addresses are structured and how that structure is interpreted by network routers.

> 正如我在 IP 编址概述中提到的，IP 地址的用途之一是支持 IP 网际网络中的数据报路由。之所以能够做到这一点，正是得益于 IP 地址的构造方式以及网络路由器对该结构的解析方式。

### Network ID and Host ID / 网络标识（Network ID）与主机标识（Host ID）

As you just saw, each IPv4 address is 32 bits long. When you refer to the IP address, you use a dotted decimal notation, while the computer converts this into binary. However, even though these sets of 32 bits are considered a single entity, they have an internal structure containing two components:

> 如前所述，每个 IPv4 地址长 32 位。人们在提及 IP 地址时使用点分十进制表示法，而计算机会将其转换为二进制。不过，尽管这 32 位被视为一个整体，其内部却包含两个组成部分：

**Network Identifier (Network ID)** A certain number of bits, starting from the left-most bit, is used to identify the network where the host or other network interface is located. This is also sometimes called the network prefix or even just the prefix.

> **网络标识（Network Identifier，Network ID）** 从最左端比特开始的若干比特位，用于标识主机或其他网络接口所在的网络。它有时也被称为网络前缀（network prefix）或简称前缀（prefix）。

**Host Identifier (Host ID)** The remainder of the bits is used to identify the host on the network.

> **主机标识（Host Identifier，Host ID）** 其余的比特位用于标识该网络上的具体主机。

> **[Note / 注]**
>
> By convention, IP devices are often called hosts for simplicity, as I do throughout this book. Even though each host usually has a single IP address, you should remember that IP addresses are strictly associated with network layer network interfaces, not physical devices, and a device may therefore have more than one IP address (especially a router or multihomed host).
>
> 按照惯例，为了简明起见，IP 设备常被称为“主机”，本书通篇亦沿用此习惯。尽管每台主机通常只有一个 IP 地址，但请记住，IP 地址严格来说是与网络层的网络接口而非物理设备绑定的，因此一台设备可能拥有不止一个 IP 地址（尤其是路由器或多宿主主机）。

As you can see in Figure 16-3, this really is a fairly simple concept. The fundamental division of the bits of an IP address is into a network ID and host ID. In this illustration, the network ID is 8 bits long, and the host ID is 24 bits in length. This is similar to the structure used for phone numbers in North America. The telephone number (401) 555-7777 is a ten-digit number that’s usually referred to as a single phone number. However, it has a structure. In particular, it has an area code (401) and a local number (555-7777).

> 如图 16-3 所示，这其实是一个相当简单的概念。IP 地址各比特最基本的划分就是分成网络标识和主机标识。在该示意图中，网络标识长 8 位，主机标识长 24 位。这与北美电话号码的结构非常相似：电话号码 (401) 555-7777 是一个通常被当作单一号码看待的十位数字，但它具有内部结构——具体而言，包含区号（401）和本地号码（555-7777）。

The fact that the network ID is contained in the IP address is what partially facilitates the routing of IP datagrams when the address is known. Routers look at the network portion of the IP address to first determine if the destination IP address is on the same network as the host IP address. Then routing decisions are made based on information the routers keep about where various networks are located. Again, this is conceptually similar to how the area code is used by the equivalent of routers in the phone network to switch telephone calls. The host portion of the address is used by devices on the local portion of the network.

> IP 地址中包含网络标识，这在一定程度上使得只要知道了地址就能对 IP 数据报进行路由。路由器查看 IP 地址中的网络部分，首先判断目的 IP 地址是否与源主机 IP 地址位于同一网络；随后依据路由器所保存的各网络位置信息做出路由决策。这在概念上同样类似于电话网络中相当于路由器的交换设备利用区号来转接电话呼叫。而地址中的主机部分则供本地网络上的设备使用。

![Figure 16-3: Basic IP address division: network ID and host ID / 图 16-3：IP 地址的基本划分：网络标识与主机标识](images/fig_16_3.png)

Figure 16-3: Basic IP address division: network ID and host ID This diagram shows one of the many ways to divide an IP address into a network ID and host ID.

> 图 16-3：IP 地址的基本划分：网络标识与主机标识。此图展示了将 IP 地址划分为网络标识和主机标识的众多方式之一。

### Location of the Division Between Network ID and Host ID / 网络标识与主机标识的划分位置

One difference between IP addresses and phone numbers is that the dividing point between the bits used to identify the network and those that identify the host isn’t fixed. It depends on the nature of the address, the type of addressing being used, and other factors.

> IP 地址与电话号码的一个不同之处在于，用于标识网络的比特位与用于标识主机的比特位之间的分界点并不是固定的。它取决于地址的性质、所采用的编址类型以及其他因素。

Take the previous example of 227.82.157.177 (see Figure 16-2). It is possible to divide this into a network ID of 227.82 and a host ID of 157.177. Alternatively, the network ID might be 227 and the host ID might be 82.157.177 within that network.

> 以前面的 227.82.157.177 为例（参见图 16-2）。它可以被划分为网络标识 227.82 和主机标识 157.177；或者，网络标识也可以是 227，而该网络内的主机标识是 82.157.177。

To express the network and host IDs as 32-bit addresses, you add zeros to replace the missing pieces. With a network ID of 227 and a host ID of 82.157.177, the address of the network becomes 227.0.0.0 and the address of the host 0.82.157.177. (In practice, network addresses of this sort are routinely seen with the added zeros; network IDs are not seen as often in 32-bit form this way.)

> 要将网络标识和主机标识表示为 32 位地址，需要用零来补齐缺失的部分。当网络标识为 227、主机标识为 82.157.177 时，该网络的地址写作 227.0.0.0，主机地址写作 0.82.157.177。（在实际应用中，像这样补零的网络地址非常常见；而主机标识——注：原书此处写作 network IDs，应为 host IDs 之笔误——以这种 32 位形式出现的情况则相对少见。）

Lest you think from these examples that the division must always be between whole octets of the address, you should know that it’s also possible to divide it in the middle of an octet. For example, you could split the IP address 227.82.157.177 so that there were 20 bits for the network ID and 12 bits for the host ID. The process is the same, but determining the dotted decimal ID values is more tricky because here, the 157 is split into two binary numbers. The results are 227.82.144.0 for the network ID and 0.0.0.13.177 for the host ID, as shown in Figure 16-4.

> 为了避免你看了这些例子后误以为分界点必须总是落在完整的八位组之间，你需要知道：也可以在某个八位组的中间进行划分。例如，你可以将 IP 地址 227.82.157.177 拆分为 20 位网络标识和 12 位主机标识。拆分过程完全相同，但确定点分十进制标识值会稍微棘手一些，因为这里的 157 被拆成了两个二进制部分。最终得到的网络标识是 227.82.144.0，主机标识是 0.0.0.13.177（注：原书此处笔误，多了一个 0，应为 0.0.13.177），如图 16-4 所示。

Since IP addresses are normally expressed as four dotted-decimal numbers, educational resources often show the division between the network ID and host ID occurring on an octet boundary. However, it’s essential to remember that the dividing point often appears in the middle of one of these eight-bit numbers. In Figure 16-4, the network ID is 20 bits long, and the host ID 12 bits long. This results in the third number of the original IP address, 157, being split into 144 and 13.

> 由于 IP 地址通常表示为四个点分十进制数，教学资料往往将网络标识与主机标识的分界点展示在八位组边界上。然而必须牢记，分界点经常会落在其中一个 8 位数的中间。在图 16-4 中，网络标识长 20 位，主机标识长 12 位，这导致原 IP 地址中的第三个数字 157 被拆分成了 144 和 13。

The place where the line is drawn between the network ID and the host ID must be known in order for devices such as routers to know how to interpret the address. This information is conveyed either implicitly or explicitly, depending on the type of IP addressing in use, as I discuss next.

> 路由器等设备必须知道网络标识和主机标识之间的分界线划在哪里，才能正确解析该地址。这一信息既可以隐式传达，也可以显式传达，具体取决于所采用的 IP 编址类型，这正是我接下来要讨论的内容。

![Figure 16-4: Mid-octet IP address division / 图 16-4：八位组中间位置的 IP 地址划分](images/fig_16_4.png)

Figure 16-4: Mid-octet IP address division IP addresses need not be divided between network ID and host ID on octet boundaries. The division here is into a 20-bit network ID and a 12-bit host ID.

> 图 16-4：八位组中间位置的 IP 地址划分。IP 地址的网络标识与主机标识不必在八位组边界处划分。此处的划分为 20 位网络标识和 12 位主机标识。

> **[Key Concept / 核心概念]**
>
> The basic structure of an IP address consists of two components: the network ID and host ID. The dividing point of the 32-bit address is not fixed, but depends on a number of factors and can occur in a variety of places, including in the middle of a dotted-decimal octet.
>
> IP 地址的基本结构由网络标识和主机标识两部分组成。32 位地址的分界点并非固定不变，而是取决于多种因素，可能出现在不同位置，包括点分十进制八位组的中间。

Since the IP address can be split into network ID and host ID components, it is also possible to use either one or the other by itself, depending on context. These addresses are assigned special meanings. For example, if the network ID is used with all ones as the host ID, this indicates a broadcast to the entire network. Similarly, if the host ID is used by itself with all zeros for the network ID, this implies an IP address sent to the host of that ID on the local network, whatever that might be. This is explained in much more detail in Chapter 17.

> 由于 IP 地址可以拆分为网络标识和主机标识两部分，根据上下文不同，也可以单独使用其中任意一部分。这类地址被赋予了特殊含义。例如，如果将网络标识与全 1 的主机标识组合使用，则表示向整个网络进行广播；类似地，如果将全 0 的网络标识与单独的主机标识组合使用，则表示发往本地网络（无论本地网络是什么）上具有该主机标识的主机的 IP 地址。第 17 章对此有更详尽的解释。

It is the inclusion of the network ID in the IP address of each host on the network that causes the IP addresses to be network-specific. If you move a device from one network to a different one, the network ID must change to that of the new network. Therefore, the IP address must change as well. This is an unfortunate drawback that shows up most commonly when dealing with mobile devices; see Chapter 30.

> 正是因为网络中每台主机的 IP 地址都包含了网络标识，才使得 IP 地址具有网络特定性。如果你将一台设备从一个网络移动到另一个不同的网络，其网络标识就必须更改为新网络的网络标识，因此 IP 地址也必须随之改变。这是一个令人遗憾的缺点，在处理移动设备时尤为常见；详见第 30 章。

## IP Addressing Categories and IP Address Adjuncts / IP 编址类别与 IP 地址附加信息

We just explored how the 32 bits in an IP address are fundamentally divided into the network ID and host ID. The network ID is used for routing purposes, and the host ID uniquely identifies each network interface on the network. In order for devices to know how to use IP addresses on the network, they must be able to tell which bits are used for each ID. However, the dividing line is not predefined. It depends on the type of addressing used in the network.

> 我们刚刚探讨了 IP 地址中的 32 位在根本上是如何划分为网络标识和主机标识的。网络标识用于路由，主机标识则唯一标识网络上的每个网络接口。为了让设备知道如何在网络中使用 IP 地址，它们必须能够分辨哪些比特位属于哪个标识。然而，这条分界线并非预先固定，而是取决于网络所采用的编址类型。

Understanding how these IDs are determined leads us into a larger discussion of the three main categories of IP addressing schemes: classful, subnetted, and classless. Each of these uses a slightly different system of indicating where in the IP address the host ID is found.

> 理解如何确定这些标识，将引导我们深入探讨 IP 编址方案的三大主要类别：有类编址、子网编址和无类编址。它们各自采用略有不同的方式来指示主机标识在 IP 地址中所处的位置。

### Conventional (Classful) Addressing / 传统（有类）编址

The original IP addressing scheme is set up so that the dividing line occurs only in one of a few locations: on octet boundaries. Three main classes of addresses—A, B, and C—are differentiated based on how many octets are used for the network ID and how many for the host ID. For example, Class C addresses devote 24 bits to the network ID and 8 bits to the host ID. This type of addressing is now often referred to by the made-up word classful to differentiate it from the newer classless scheme.

> 最初的 IP 编址方案规定，分界线只能出现在少数几个位置之一，即八位组边界上。根据用于网络标识和主机标识的八位组数量，地址被划分为 A、B、C 三个主要类别。例如，C 类地址将 24 位分配给网络标识，将 8 位分配给主机标识。这种编址类型如今常被称为“有类（classful）”（一个生造词），以区别于较新的无类（classless）方案。

This most basic addressing type uses the simplest method to divide the network and host IDs: The class, and therefore the dividing point, are encoded into the first few bits of each address. Routers can tell from these bits which octets belong to which identifier.

> 这种最基本的编址类型采用了最简单的方法来划分网络标识和主机标识：地址类别（以及相应的分界点）直接编码在每个地址的开头几个比特位中。路由器只需查看这几个比特位，就能判断哪些八位组属于哪个标识。

### Subnetted Classful Addressing / 划分子网的有类编址

In the subnet addressing system, the two-tier network and host division of the IP address is made into a three-tier system by taking some number of bits from a Class A, B, or C host ID and using them for a subnet identifier (subnet ID). The network ID is unchanged. The subnet ID is used for routing within the different subnetworks that constitute a complete network, thereby providing extra flexibility for administrators. For example, consider a Class C address that normally uses the first 24 bits for the network ID and remaining 8 bits for the host ID. The host ID can be split into, say, 3 bits for a subnet ID and 5 bits for the host ID.

> 在子网编址体系中，原本分为网络和主机两层的 IP 地址结构变成了三层结构：从 A 类、B 类或 C 类地址的主机标识中借用若干比特位，用作子网标识（subnet ID），而网络标识保持不变。子网标识用于在构成完整网络的各个子网之间进行路由，从而为管理员提供额外的灵活性。例如，对于一个通常将前 24 位用作网络标识、后 8 位用作主机标识的 C 类地址，可以将这 8 位主机标识进一步拆分为 3 位子网标识和 5 位主机标识。

This system is based on the original classful scheme, so the dividing line between the network ID and full host ID is based on the first few bits of the address as before. The dividing line between the subnet ID and the “subhost” ID is indicated by a 32-bit number called a subnet mask. In the previous example, the subnet mask would be 27 ones followed by 5 zeros—the zeros indicate what part of the address is the host. In dotted decimal notation, this would be 255.255.255.224.

> 该体系建立在原有的有类方案之上，因此网络标识与完整主机标识之间的分界线仍和以前一样由地址的开头几位决定；而子网标识与“子主机”标识之间的分界线则由一个称为子网掩码（subnet mask）的 32 位数值来指示。在上面的例子中，子网掩码由 27 个 1 后接 5 个 0 组成——其中的 0 标明了地址中属于主机的部分。用点分十进制表示，即为 255.255.255.224。

### Classless Addressing / 无类编址

In the classless system, the classes of the original IP addressing scheme are tossed out the window. The division between the network ID and host ID can occur at an arbitrary point, not just on octet boundaries, as in the classful scheme.

> 在无类编址体系中，原有 IP 编址方案中的地址类别被彻底摒弃。网络标识与主机标识之间的分界点可以出现在任意位置，而不必像有类方案那样局限于八位组边界。

The dividing point is indicated by putting the number of bits used for the network ID, called the prefix length, after the address. (Recall that the network ID bits are also sometimes called the network prefix, so the network ID size is the prefix length.) For example, if 227.82.157.177 is part of a network where the first 27 bits are used for the network ID, that network would be specified as 227.82.157.160/27. The /27 is conceptually the same as the 255.255.255.224 subnet mask, since it has 27 one bits followed by 5 zeros.

> 分界点通过在地址后面附上用于网络标识的比特数来表示，这个数字称为前缀长度（prefix length）。（回想一下，网络标识比特有时也被称为网络前缀，因此网络标识的长度就是前缀长度。）例如，如果 227.82.157.177 属于一个前 27 位用作网络标识的网络，那么该网络就可表示为 227.82.157.160/27。从概念上讲，/27 与子网掩码 255.255.255.224 完全等价，因为后者同样是由 27 个 1 后接 5 个 0 构成的。

> **[Key Concept / 核心概念]**
>
> An essential factor in determining how an IP address is interpreted is the addressing scheme in which it is used. The three methods, arranged in increasing order of age, complexity, and flexibility, are classful addressing, subnetted classful addressing, and classless addressing.
>
> 决定如何解析 IP 地址的一个关键因素，是它所采用的编址方案。按出现时间（注：原文“increasing order of age”意指由早到晚的演进顺序）、复杂度和灵活性递增排列，这三种方法分别是有类编址、划分子网的有类编址和无类编址。

This introduction to the concepts of classful, subnetted, and classless addressing was designed to show you how they impact the way the IP address is interpreted. I have greatly summarized important concepts here. All three methods are explained in their own chapters in full detail.

> 以上对有类、子网和无类编址概念的介绍，旨在向你展示它们如何影响 IP 地址的解析方式。我在这里对这些重要概念做了高度概括，这三种方法都将在各自的专门章节中予以详尽阐述。

### Subnet Mask and Default Gateway / 子网掩码与默认网关

In the original classful scheme, the division between network ID and host ID is implied. However, if either subnetting or classless addressing is used, then the subnet mask (or slash number, which is equivalent) is required to fully qualify the address. These numbers are considered adjuncts to the IP address and usually mentioned with the address itself, because without them, it is not possible to know where the network ID ends and the host ID begins.

> 在最初的有类方案中，网络标识与主机标识的分界是隐含确定的。然而，如果使用子网划分或无类编址，就必须提供子网掩码（或与之等价的斜杠记法数字）才能完整限定该地址。这些数值被视为 IP 地址的附加信息，通常会与地址本身一并提及，因为没有它们就无法判断网络标识在哪里结束、主机标识从哪里开始。

One other number that is often specified along with the IP address for a device is the default gateway identifier. In simplest terms, this is the IP address of the router that provides default routing functions for a particular device. When a device on an IP network wants to send a datagram to a device it can’t see on its local IP network, it sends it to the default gateway, which takes care of routing functions. Without this, each IP device would also need to have knowledge of routing functions and routes, which would be inefficient. See Chapter 23, which discusses IP routing concepts, and Chapter 37 through 41, which cover TCP/IP routing protocols, for more information.

> 另一个常与设备 IP 地址一同指定的数值是默认网关标识（default gateway identifier）。简而言之，它就是为特定设备提供默认路由功能的路由器的 IP 地址。当 IP 网络上的某台设备想要向本地 IP 网络上看不到的设备发送数据报时，它会把数据报发给默认网关，由默认网关负责路由转发。如果没有默认网关，每台 IP 设备就都需要掌握路由功能和路由信息，这显然十分低效。欲了解更多信息，请参见讨论 IP 路由概念的第 23 章，以及介绍 TCP/IP 路由协议的第 37 章至第 41 章。

## Number of IP Addresses and Multihoming / IP 地址数量与多宿主（Multihoming）

Each network interface on an IP internetwork has a separate IP address. In a classic network, each regular computer, usually called a host, attaches to the network in exactly only one place, so it will have only one IP address. This is what most of us are familiar with when using an IP network (and is also why most people use the term host when they really mean network interface).

> IP 网际网络上的每个网络接口都有一个独立的 IP 地址。在典型网络中，每台普通计算机（通常称为主机）只在唯一一处接入网络，因此它只有一个 IP 地址。这也是我们大多数人在使用 IP 网络时最熟悉的情形（同时也是大多数人在实际指代“网络接口”时却习惯说“主机”的原因）。

If a device has more than one interface to the internetwork, it will have more than one IP address. The most obvious case where this occurs is with routers, which connect together different networks and thus must have an IP address for the interface on each one. It is also possible for hosts to have more than one IP address, however. Such a device is sometimes said to be multihomed.

> 如果一台设备拥有不止一个接入网际网络的接口，它就会拥有不止一个 IP 地址。最明显的例子是路由器，它将不同网络连接在一起，因此每个网络上的接口都必须有一个 IP 地址。不过，主机也可能拥有不止一个 IP 地址，这类设备有时被称为多宿主（multihomed）设备。

There are two ways that a host can be multihomed:

> 主机实现多宿主有两种方式：

**Two or More Interfaces to the Same Network** Devices such as servers or high-powered workstations may be equipped with two physical interfaces to the same network for performance and reliability reasons. They will have two IP addresses on the same network with the same network ID.

> **连接到同一网络的两个或多个接口** 出于性能和可靠性考虑，服务器或高性能工作站等设备可能会配备两个连接到同一网络的物理接口。它们将在同一网络上拥有两个具有相同网络标识的 IP 地址。

**Interfaces to Two or More Different Networks** Devices may have multiple interfaces to different networks. The IP addresses will typically have different network IDs in them.

> **连接到两个或多个不同网络的接口** 设备可以拥有多个连接到不同网络的接口，其 IP 地址中通常包含不同的网络标识。

Figure 16-5 shows examples of both types of multihomed device. Of course, these could be combined, with a host having two connections to one network and a third to another network. There are also some other special cases, such as a host with a single network connection having multiple IP address aliases.

> 图 16-5 展示了这两种多宿主设备的示例。当然，这两种方式也可以结合使用——例如一台主机有两个连接接入某个网络，同时有第三个连接接入另一个网络。此外还存在一些其他特殊情况，例如仅有一个网络连接的主机配置了多个 IP 地址别名。

> **[Note / 注]**
>
> When subnetting is used, the same distinction can be made between multihoming to the same subnet or a different subnet.
>
> 在采用子网划分时，同样可以区分连接到同一子网的多宿主和连接到不同子网的多宿主。

Now, let’s consider the second case. If a host has interfaces to two or more different networks, could it pass IP datagrams between them? Yes, if it had the right software running on it. And wouldn’t that make the host a router, of sorts? In fact, that is exactly the case. A multihomed host with interfaces to two networks can use software to function as a router. This is sometimes called software routing.

> 现在，让我们来看看第二种情况。如果一台主机拥有连接到两个或多个不同网络的接口，它能否在这些网络之间传递 IP 数据报呢？可以，只要它运行着合适的软件就行。那这岂不是让这台主机在某种意义上变成了一台路由器吗？事实正是如此。拥有两个不同网络接口的多宿主主机可以通过软件发挥路由器的作用，这有时被称为软件路由（software routing）。

Using a host as a router has certain advantages and disadvantages compared to a hardware router. A server that is multihomed can perform routing functions and also, well, act as a server. A dedicated hardware router is designed for the job of routing and usually will be more efficient than a software program running on a host.

> 与硬件路由器相比，将主机用作路由器各有利弊。多宿主服务器既能执行路由功能，同时还能继续充当服务器；而专用硬件路由器专为路由任务而设计，其效率通常高于运行在主机上的路由软件。

> **[Key Concept / 核心概念]**
>
> A host with more than one IP network interface is said to be multihomed. A multihomed device can have multiple connections to the same network, to different networks, or both. A host connected to two networks can be configured to function as a router.
>
> 拥有不止一个 IP 网络接口的主机称为多宿主主机。多宿主设备可以拥有多条通往同一网络的连接、通往不同网络的连接，或两者兼具。连接到两个网络的主机可以被配置为充当路由器。

Multihoming was once considered a fairly esoteric application, but has become more common in recent years. This is also true of multihoming on different networks for software routing use. In fact, you may be doing this in your home without realizing it.

> 多宿主技术一度被视为相当小众的高级应用，但近年来已变得越来越普遍，将多宿主连接至不同网络以实现软件路由的用法也是如此。事实上，你可能已经在家里不知不觉地用上了它。

Suppose you have two PCs networked together and a single phone line to connect to the Internet. One computer dials up to your Internet service provider (ISP) and runs software such as Microsoft’s Internet Connection Sharing (ICS) to let the other computer access the Internet. Millions of people do this every day—they have a multihomed system (the one connecting to the Internet and the other PC) with ICS acting in the role of a software router (though there are some technical differences between ICS and a true router, of course).

> 假设你有两台连成局域网的个人电脑和一条用于连接互联网的电话线。其中一台电脑拨号连接到互联网服务提供商（ISP），并运行诸如微软的“Internet 连接共享（ICS）”之类的软件，让另一台电脑也能访问互联网。每天有数百万人在这样做——他们拥有的正是一台多宿主系统（同时连接着互联网和另一台电脑），而 ICS 则扮演了软件路由器的角色（当然，ICS 与真正的路由器在技术上仍存在一些差异）。

## IP Address Management and Assignment Methods and Authorities / IP 地址管理、分配方法与管理机构

What would happen if you told someone that you lived at 34 Elm Street, and when he turned onto your road, he found four different houses with the number 34 on them? He probably would find your place eventually but wouldn’t be too pleased. Neither would you or your mail carrier! And all of you folks are much smarter than computers. Like street addresses, IP addresses must be unique for them to be useful.

> 试想一下，如果你告诉别人你住在榆树街 34 号，可当他拐进你家那条街时，却发现有四栋不同的房子都挂着 34 号的门牌，会发生什么？他最终也许能找到你家，但肯定不会太高兴——你和你的邮递员也不会高兴！而且你们这些人都比计算机聪明得多。就像街道门牌号一样，IP 地址必须保持唯一才能发挥作用。

![Figure 16-5: Multihomed devices on an IP internetwork / 图 16-5：IP 网际网络上的多宿主设备](images/fig_16_5.png)

Figure 16-5: Multihomed devices on an IP internetwork This internetwork consists of two LANs, A (above) and B (below). LAN A has a multihomed workstation, shown with two IP network interface “circles.” The two LANs are connected together through a multihomed, shared server that has been configured to route traffic between them. Note that this server also handles all traffic passing between LAN B and the Internet (since the Internet connection is in LAN A only).

> 图 16-5：IP 网际网络上的多宿主设备。该网际网络由两个局域网组成：局域网 A（上方）和局域网 B（下方）。局域网 A 中有一台多宿主工作站，图中以两个 IP 网络接口“圆圈”标示。两个局域网通过一台多宿主共享服务器互连，该服务器已配置为在两者之间路由流量。请注意，由于互联网连接仅位于局域网 A 中，这台服务器还承担着局域网 B 与互联网之间往来的全部流量。

Since IP datagrams are sent only within the confines of the IP internetwork, they must be unique within each internetwork. If you are a company with your own private internetwork, this isn’t really a big problem. Whoever is in charge of maintaining the internetwork keeps a list of what numbers have been used where and makes sure that no two devices are given the same address. However, what happens in a public network with many different organizations? Here, it is essential that the IP address space be managed across the organizations to ensure that they use different addresses. It’s not feasible to have each organization coordinate its activities with each other one. Therefore, some sort of centralized management authority is required.

> 由于 IP 数据报仅在 IP 网际网络的范围内传输，因此 IP 地址必须在各自所属的网际网络内保持唯一。如果你是一家拥有私有网际网络的公司，这其实算不上什么大问题：负责维护网际网络的人员只需保存一份已用编号及其位置的清单，确保没有任何两台设备被分配到相同的地址即可。然而，在包含众多不同组织的公有网络中又该怎么办呢？在这种情况下，必须跨组织对 IP 地址空间进行统一管理，以确保它们使用互不冲突的地址。让每个组织两两之间自行协调是不切实际的，因此必须设立某种集中式管理机构。

At the same time that you need someone to ensure that there are no conflicts in address assignment, you don’t want users of the network to have to go to this central authority every time they need to make a change to their network. It makes more sense to have the authority assign numbers in blocks or chunks to organizations based on the number of devices they want to connect to the network. The organizations can manage those blocks as they see fit, and the authority’s job is made easier because it deals in blocks instead of billions of individual addresses and machines.

> 在需要有人确保地址分配不发生冲突的同时，你也不希望网络用户每次需要调整自己的网络时都得去向这个中央机构申请。更合理的做法是由该机构根据各组织希望接入网络的设备数量，以地址块的形式成批分配编号。各组织可以根据自身需要灵活管理这些地址块，而中央机构的工作也大大简化，因为它只需处理地址块，而无需直接面对数十亿个单独的地址和机器。

The Internet, as the big IP internetwork, requires this coordination task to be performed for millions of organizations worldwide. The job of managing IP address assignment on the Internet was originally carried out by a single organization: the Internet Assigned Number Authority (IANA). IANA was responsible for allocating IP addresses, along with other important centralized coordination functions such as managing universal parameters used for TCP/IP protocols. In the late 1990s, a new organization called the Internet Corporation for Assigned Names and Numbers (ICANN) was created. ICANN now oversees the IP address assignment task of IANA, as well as managing other tasks such as Domain Name System (DNS) name registration (see Chapter 54).

> 互联网作为全球最大的 IP 网际网络，需要为全世界数以百万计的组织完成这项协调工作。互联网上的 IP 地址分配管理最初由单一机构——互联网号码分配机构（Internet Assigned Number Authority，IANA）——承担。IANA 负责分配 IP 地址，并履行其他重要的集中协调职能，例如管理 TCP/IP 协议所用的全局参数。20 世纪 90 年代末，一个名为互联网名称与数字地址分配机构（Internet Corporation for Assigned Names and Numbers，ICANN）的新组织成立。如今，ICANN 负责监督 IANA 的 IP 地址分配工作，并管理诸如域名系统（DNS）名称注册等其他事务（参见第 54 章）。

IP addresses were originally allocated directly to organizations. The original IP addressing scheme was based on classes, and so IANA would assign addresses in Class A, B, and C blocks. Today, addressing is classless, using CIDR’s hierarchical addressing scheme. IANA doesn’t assign addresses directly, but rather delegates them to regional Internet registries (RIRs). These are APNIC, ARIN, LACNIC, and RIPE NCC. Each RIR can, in turn, delegate blocks of addresses to lower-level registries such as national Internet registries (NIRs) and local Internet registries (LIRs).

> 最初，IP 地址是直接分配给各个组织的。由于早期的 IP 编址方案基于地址类，IANA 会以 A 类、B 类和 C 类地址块的形式进行分配。如今，编址已转为无类方式，采用 CIDR 的分层编址体系。IANA 不再直接分配地址，而是将其委派给区域互联网注册管理机构（RIR），包括 APNIC、ARIN、LACNIC 和 RIPE NCC。每个 RIR 又可以依次将地址块委派给更低层级的注册机构，如国家级互联网注册管理机构（NIR）和本地互联网注册管理机构（LIR）。

Eventually, blocks of addresses are obtained by ISPs for distribution to end-user organizations. Some of the ISP’s customers are end-user organizations, but others are (smaller) ISPs themselves. They can, in turn, use or delegate the addresses in their blocks. This can continue for several stages in a hierarchical fashion. This arrangement helps ensure that IP addresses are assigned and used in the most efficient manner possible. See Chapter 20, which discusses CIDR, for more information on how this works.

> 最终，地址块由 ISP 获取，再分配给终端用户组织。ISP 的客户中有些是终端用户组织，另一些则是规模较小的 ISP，它们又可以继续使用或向下委派自己所拥有的地址块。这种分层委派可以延续多个层级。这种安排有助于确保 IP 地址以尽可能高效的方式得到分配和利用。有关其具体运作机制的更多信息，参见讨论 CIDR 的第 20 章。

IANA, ICANN, and the RIRs are responsible for more than just IP address allocation, though I have concentrated on IP addresses here for obvious reasons. For more general information on IANA, ICANN, APNIC, ARIN, LACNIC, and RIPE NCC, try a can of alphabet soup—or Chapter 3, which provides an overview of the Internet registration authorities.

> IANA、ICANN 和各大 RIR 的职责远不止 IP 地址分配，不过出于显而易见的原因，我在这里只聚焦于 IP 地址。如果想了解有关 IANA、ICANN、APNIC、ARIN、LACNIC 和 RIPE NCC 的更多综合信息，不妨喝一碗字母汤——或者翻看第 3 章，那里概述了各大互联网注册管理机构。

# Chapter 17: Classful (Conventional) Addressing / 第 17 章 分类（传统）编址

The original addressing method for IP addresses divided the IP address space into five chunks of different sizes called classes, and assigned blocks of addresses to organizations from these classes based on the size and requirements of the organization. In this classful addressing scheme, each class is reserved for a particular purpose, with the main address classes differentiated based on how many octets are used for the network identifier (network ID) and how many are used for the host identifier (host ID).

> IP 地址最初的编址方法将整个 IP 地址空间划分为五个大小不同的区块，称为“类”（class），并根据各个组织的规模与需求，从这些类别中向其分配地址块。在这种分类编址方案中，每个类别都保留用于特定用途，而主要的地址类别则根据用于网络标识符（网络 ID）和主机标识符（主机 ID）的八位组数量加以区分。

In this chapter, I describe classful IP addressing. I begin with an overview of the concept and general description of the different classes. I discuss the network and host IDs and address ranges associated with the different classes. I discuss the capacities of each of the commonly used classes, meaning how many networks belong to each and how many hosts each network can contain. I discuss the special meanings assigned to certain IP address patterns and the special ranges reserved for private IP addressing, loopback functions, and multicasting. I conclude with a discussion of the problems with this type of addressing, which led to it being abandoned in favor of subnetting, and eventually, classless assignment of the IP address space.

> 本章将介绍 IP 分类编址。首先，我将概述这一概念并对各个类别作总体说明；接着讨论各类别对应的网络 ID、主机 ID 与地址范围；然后介绍各常用类别的容量，即每个类别包含多少个网络以及每个网络可容纳多少台主机；随后探讨赋予特定 IP 地址模式的特殊含义，以及为私有 IP 编址、环回功能和多播保留的特殊地址范围。最后，我将讨论这种编址方式存在的问题——正是这些问题促使其被弃用，并逐步转向子网划分，最终演进为 IP 地址空间的无类分配方式。

> **[Note / 注意]**
>
> The classful addressing scheme has been replaced by the classless addressing system described in Chapter 20. However, I think it is still important to understand how this original system operates, as it forms the basis for the more sophisticated addressing mechanisms.
>
> 分类编址方案已被第 20 章所述的无类编址体系所取代。不过，我认为理解这一原始体系的运作原理仍然十分重要，因为它构成了后续更复杂编址机制的基础。

## IP Classful Addressing Overview and Address Classes / IP 分类编址概述与地址类别

The developers of the Internet Protocol (IP) recognized that organizations come in different sizes and would therefore need varying numbers of IP addresses on the Internet. They devised a system to divide the IP address space into classes, each of which contained a portion of the total addresses and was dedicated to specific uses. Some classes would be devoted to large networks on the Internet, while others would be reserved for smaller organizations or special purposes.

> 网际协议（IP）的开发者们认识到，不同组织的规模各异，因此在互联网上所需的 IP 地址数量也不尽相同。他们设计了一套体系，将 IP 地址空间划分为若干类别，每个类别包含全部地址中的一部分，并专门用于特定用途。其中一些类别专供互联网上的大型网络使用，另一些类别则留给较小规模的组织或特殊用途。

This original system had no name; it was simply “the” IP addressing system. Today it is called the classful addressing scheme to differentiate it from the newer classless scheme.

> 这一最初的体系原本并没有专门的名称，当时它就被称为“那个”IP 编址体系。如今人们称之为分类编址方案（classful addressing scheme），以区别于较新的无类编址方案（classless scheme）。

### IP Address Classes / IP 地址类别

There are five classes in the classful system, which are assigned the letters A through E. Table 17-1 provides some general information about the classes, their intended uses, and their characteristics.

> 分类体系中共有五个类别，分别用字母 A 至 E 命名。表 17-1 提供了这些类别的概要信息、预期用途及其特征。

![Table 17-1: IP Address Classes and Class Characteristics](images/table_17_1.png)

Looking at this table (and Figure 17-1), you can see that Classes A, B, and C take up most of the total address space (seven-eighths of it). These are the classes used for unicast IP addressing and messages sent to a single network interface. (The blocks also include associated broadcast addresses for these networks.) This is what I usually consider normal IP addressing.

> 查看该表（以及图 17-1）可以看出，A、B、C 三类占据了总地址空间的绝大部分（八分之七）。这些类别用于单播 IP 编址以及发送给单个网络接口的消息。（这些地址块同时也包含对应网络的相关广播地址。）这正是我通常所称的常规 IP 编址。

![Figure 17-1: Division of IPv4 address space into classes / 图 17-1：IPv4 地址空间的类别划分](images/fig_17_1.png)

Figure 17-1: Division of IPv4 address space into classes

> 图 17-1：IPv4 地址空间的类别划分

You can think of Classes A, B, and C as the papa bear, mama bear, and baby bear of traditional IP addressing. They allow the Internet to provide addressing for a small number of very large networks, a moderate number of medium-sized organizations, and a large number of smaller companies. This approximately reflects the distribution of organization sizes in the real world, though the large gulf in the maximum number of hosts allowed for each address class leads to inflexibility, as I will discuss later in the chapter.

> 你可以把 A、B、C 三类想象成传统 IP 编址里的“熊爸爸、熊妈妈和熊宝宝”。它们使互联网能够为少数超大型网络、适量的中型组织以及大量小型企业提供编址。这大致反映了现实世界中组织规模的分布，但各类地址所允许的最大主机数量之间存在巨大鸿沟，从而导致了缺乏灵活性的问题，我将在本章后面详细讨论。

As you can see, the classes differ in where they draw the line between the network ID and the host ID portions of the addresses they contain. However, in each case, the division is made on octet boundaries. In classful addressing, the division does not occur within an octet.

> 如你所见，各类别的区别在于它们在所含地址的网络 ID 与主机 ID 部分之间划界的位置不同。不过，无论哪种类别，这一划分都落在八位组边界上。在分类编址中，划分不会发生在八位组内部。

Classes D and E are special—to the point where many people don’t even realize they exist. Class D is used for IP multicasting, while Class E is reserved for experimental use (by designers of the Internet). I discuss IP multicast addressing later in this chapter.

> D 类和 E 类非常特殊——特殊到许多人甚至不知道它们的存在。D 类用于 IP 多播，而 E 类保留用于实验用途（供互联网设计者使用）。我将在本章后面讨论 IP 多播编址。

> **[Key Concept / 核心概念]**
>
> The classful IP addressing scheme divides the IP address space into five classes, A through E, of differing sizes. Classes A, B, and C are the most important ones, designated for conventional unicast addresses and taking up seven-eighths of the address space. Class D is reserved for IP multicasting, and Class E is reserved for experimental use.
>
> IP 分类编址方案将 IP 地址空间划分为大小不等的五个类别（A 至 E）。其中 A、B、C 类最为重要，专门用于常规单播地址，占据了整个地址空间的八分之七。D 类保留用于 IP 多播，E 类保留用于实验用途。

### Rationale for Classful Addressing / 分类编址的设计理据

While the drawbacks of the classful system are often discussed today (as you’ll see later in this chapter), it’s important to keep in context what the size of the Internet was when this system was developed. The Internet was tiny then, and the 32-bit address space seemed enormous by comparison to even the number of machines its creators envisioned years into the future. It’s only fair to also remember the following advantages of the classful system developed over 25 years ago:

> 尽管如今人们经常谈论分类体系的弊端（如你将在本章后文所见），但结合该体系诞生时互联网的规模来理解同样至关重要。当时的互联网规模极小，即便与设计者们所能预见的未来多年的主机数量相比，32 位地址空间也显得无比庞大。公平起见，我们也应当铭记这套二十五年前设计的分类体系所具备的以下优势：

**Simplicity and Clarity** There are only a few classes to choose from, and it’s very simple to understand how the addresses are split up. The distinction between classes is clear and obvious. The divisions between network ID and host ID in Classes A, B, and C are on octet boundaries, making it easy to tell what the network ID is of any address.

> **简洁明了** 可供选择的类别很少，地址是如何划分的一目了然。各类别之间的界限清晰直观。A、B、C 类中网络 ID 与主机 ID 的分界线位于八位组边界上，因此很容易辨认任意地址的网络 ID。

**Reasonable Flexibility** Three levels of granularity match the sizes of large, medium-sized, and small organizations reasonably well. The original system provided enough capacity to handle the anticipated growth rate of the Internet at the time.

> **适度的灵活性** 三个粒度层级能够较好地匹配大型、中型和小型组织的规模。原始体系提供了足够的容量，以应对当时所预期的互联网增长速度。

**Routing Ease** As you will see shortly, the class of the address is encoded right into the address to make it easy for routers to know what part of any address is the network ID and what part is the host ID. There was no need for adjunct information such as a subnet mask.

> **路由简便** 正如你很快就会看到的，地址的类别直接编码在地址本身之中，使路由器能够轻松识别任意地址中哪一部分是网络 ID、哪一部分是主机 ID，而无需借助子网掩码等附加信息。

**Reserved Addresses** Certain addresses are reserved for special purposes. This includes not just Classes D and E, but also special reserved address ranges for private addressing.

> **保留地址** 特定地址被保留用于特殊用途。这不仅包括 D 类和 E 类，还包括用于私有编址的特殊保留地址范围。

Of course, it turned out that some of the decisions in the original IP addressing scheme were regrettable—but that’s the benefit of hindsight. I’m sure we would all like to have back the 268-odd million addresses that were set aside for Class E. While it may seem wasteful now to have reserved a full one-sixteenth of the address space for experimental use, remember that the current size of the Internet was never anticipated even 10 years ago, never mind 25. Furthermore, it’s good practice to reserve some portion of any scarce resource for future use.

> 当然，事实证明原始 IP 编址方案中的某些决策令人遗憾——但那不过是事后诸葛亮。我相信大家都希望能收回划给 E 类的那 2.68 亿多个地址。尽管现在看来将整整十六分之一的地址空间保留作实验用途似乎很浪费，但别忘了，哪怕是在 10 年前也没人预料到互联网会发展到今天的规模，更何况是 25 年前。此外，为任何稀缺资源预留一部分以备将来之需，本身也是良好的工程实践。

## IP Classful Addressing Network and Host Identification and Address Ranges / IP 分类编址的网络与主机标识及地址范围

The classful IP addressing scheme divides the total IP address space into five classes, A through E. One of the benefits of the relatively simple classful scheme is that information about the classes is encoded directly into the IP address. This means you can determine in advance which address ranges belong to each class. It also means the opposite is possible: You can identify which class is associated with any address by examining just a few bits of the address. This latter benefit was one of the main motivators for the initial creation of the classful system.

> IP 分类编址方案将整个 IP 地址空间划分为 A 至 E 五个类别。相对简单的分类方案带来的好处之一，就是有关类别的信息直接编码在 IP 地址之中。这意味着你可以预先确定哪些地址范围属于哪一类；反过来也同样成立：只需检查地址中的寥寥数位，就能判定任意地址归属于哪一类。后一项优势正是当初创建分类体系的主要动因之一。

### Classful Addressing Class Determination Algorithm / 分类编址的类别判定算法

When TCP/IP was first created, computer technology was still in its infancy. Routers needed to be able to quickly make decisions about how to move IP datagrams around. The IP address space was split into classes in such a way that, by looking at only the first few bits of any IP address, the router could easily tell how to choose between the network and host ID, and thus what to do with the datagram.

> 在 TCP/IP 创立之初，计算机技术尚处于起步阶段。路由器必须能够迅速做出决策，以确定如何转发 IP 数据报。IP 地址空间按类划分的方式使得路由器只需查看任意 IP 地址的前几位，就能轻松判断如何区分网络 ID 与主机 ID，从而决定该如何处理该数据报。

The number of bits the router needs to look at may be as few as one or as many as four, depending on what it finds when it starts looking. The algorithm used to determine the class corresponds to the system used to divide the address space, as illustrated in Figure 17-2.

> 路由器需要检查的位数最少为 1 位、最多为 4 位，具体取决于它在开始检查时读到的比特值。用于判定类别的算法与划分地址空间的体系一一对应，如图 17-2 所示。

![Figure 17-2: Class determination algorithm for classful IP addresses / 图 17-2：分类 IP 地址的类别判定算法](images/fig_17_2.png)

Figure 17-2: Class determination algorithm for classful IP addresses. The simplicity of the classful IP addressing can be seen in the very uncomplicated algorithm used to determine the class of an address.

> 图 17-2：分类 IP 地址的类别判定算法。从判定地址类别的这一极其简洁的算法中，可以看出分类 IP 编址的简单性。

Here are the four very basic steps in the algorithm:

> 该算法包含以下四个非常基本的步骤：

1. If the first bit is a 0, it’s a Class A address, and you’re done. (Half the address space has a 0 for the first bit, so this is why Class A takes up half the address space.) If it’s a 1, continue to step 2.

> 1. 如果第 1 位是 0，则该地址为 A 类地址，判定结束。（地址空间中有一半的首位为 0，这就是 A 类占据一半地址空间的原因。）如果第 1 位是 1，则继续执行第 2 步。

2. If the second bit is a 0, it’s a Class B address, and you’re done. (Half of the remaining non–Class A addresses, or one quarter of the total.) If it’s a 1, continue to step 3.

> 2. 如果第 2 位是 0，则该地址为 B 类地址，判定结束。（占剩余非 A 类地址的一半，即总空间的四分之一。）如果第 2 位是 1，则继续执行第 3 步。

3. If the third bit is a 0, it’s a Class C address, and you’re done. (Half again of what’s left, or one-eighth of the total.) If it’s a 1, continue to step 4.

> 3. 如果第 3 位是 0，则该地址为 C 类地址，判定结束。（再占剩余空间的一半，即总空间的八分之一。）如果第 3 位是 1，则继续执行第 4 步。

4. If the fourth bit is a 0, it’s a Class D address. (Half the remainder, or one-sixteenth of the address space.) If it’s a 1, it’s a Class E address. (The other half, one-sixteenth.)

> 4. 如果第 4 位是 0，则该地址为 D 类地址。（占剩余空间的一半，即总地址空间的十六分之一。）如果第 4 位是 1，则为 E 类地址。（占另一半，即十六分之一。）

And that’s pretty much it.

> 大致就是这样。

### Determining Address Class from the First Octet Bit Pattern / 根据首八位组位模式判定地址类别

As humans, of course, we generally work with addresses in dotted decimal notation and not in binary, but it’s pretty easy to see the ranges that correspond to the classes. For example, consider Class B. The first two bits of the first octet are 10. The remaining bits can be any combination of ones and zeros. This is normally represented as 10xx xxxx (shown as two groups of four for readability). Thus, the binary for the first octet can range from 1000 0000 to 1011 1111 (128 to 191 in decimal). So in the classful scheme, any IP address whose first octet is between 128 and 191 inclusive is a Class B address.

> 当然，作为人类，我们平时处理地址时通常采用点分十进制表示法而非二进制，但看出与各类别对应的数值范围同样十分容易。以 B 类为例，第一个八位组的前两位为 `10`，其余各位可以是 1 和 0 的任意组合，通常记作 `10xx xxxx`（为便于阅读而分成两组各 4 位）。因此，首八位组的二进制取值范围是从 `1000 0000` 到 `1011 1111`（十进制为 128 至 191）。所以在分类方案中，凡是第一个八位组介于 128 至 191（含）之间的 IP 地址，均属于 B 类地址。

Table 17-2 shows the bit patterns for each of the five classes and the way that the first octet ranges can be calculated. The first column shows the format of the first octet of the IP address; the xs can be either a zero or a one. Next are the lowest and highest value columns for each class in binary (the fixed few bits are in bold print so you can see that they do not change while the others do), followed by the corresponding range for the first octet, in decimal.

> 表 17-2 列出了五个类别各自的位模式以及首八位组范围的计算方式。第一列展示了 IP 地址首八位组的格式，其中的 `x` 可以是 0 或 1；接下来两列给出了每个类别首八位组在二进制下的最小值和最大值（固定的前几位以粗体标出，以便直观看出它们保持不变，而其余位可以变化）；其后是对应的首八位组十进制取值范围。

![Table 17-2: IP Address Class Bit Patterns, First-Octet Values, and Address Ranges](images/table_17_2.png)

This table also shows the theoretical lowest and highest IP address ranges for each of the classes. This means that they are the result of taking the full span of binary numbers possible in each class. In reality, some of the values are not available for normal use. For example, even though the range 192.0.0.0 to 192.0.0.255 is technically in Class C, it is reserved and not actually used by hosts on the Internet. Also, certain IP addresses cannot be used because they have special meaning. For example, 255.255.255.255 is a reserved broadcast address. In a similar vein, note that the range for Class A is from 1 to 126 and not 0 to 127 as you might have expected. This is because Class A networks 0 and 127 are reserved; 127 is the network that contains the IP loopback address. These special and reserved addresses are discussed later in this chapter.

> 该表还列出了每个类别理论上的最低至最高 IP 地址范围，也就是取该类别中所有可能二进制数全跨度所得的结果。实际上，其中部分数值并不能用于常规编址。例如，尽管 192.0.0.0 到 192.0.0.255 在技术上属于 C 类，但它是保留地址，实际上并不供互联网上的主机使用。此外，某些 IP 地址因具有特殊含义而不可用作普通地址，例如 255.255.255.255 是一个保留的广播地址。同理，请注意 A 类的范围是 1 到 126，而非你可能预想的 0 到 127，这是因为 A 类网络 0 和 127 是保留网络，其中 127 是包含 IP 环回地址的网络。这些特殊地址与保留地址将在本章稍后讨论。

Recall that Classes A, B, and C differ in where the dividing line is between the network ID and the host ID: 1 for network and 3 for host for Class A, 2 for each for Class B, and 3 for network and 1 for host for Class C. Based on this division, in Table 17-2, I have highlighted the network ID portion of the IP address ranges for each of Classes A, B, and C. The plain text corresponds to the range of host IDs for each allowable network ID. Figure 17-3 shows graphically how bits are used in each of the five classes.

> 回顾前文，A、B、C 三类的区别在于网络 ID 与主机 ID 之间的分界位置：A 类为 1 个八位组作网络、3 个八位组作主机；B 类各占 2 个八位组；C 类为 3 个八位组作网络、1 个八位组作主机。基于这一划分，我在表 17-2 中高亮标出了 A、B、C 各类 IP 地址范围中的网络 ID 部分，而普通文本部分则对应每个允许的网络 ID 下的主机 ID 范围。图 17-3 以图示方式展示了五个类别中各比特位的用途。

![Figure 17-3: IP address class bit assignments and network/host ID sizes / 图 17-3：IP 地址类别的位分配及网络/主机 ID 长度](images/fig_17_3.png)

Figure 17-3: IP address class bit assignments and network/host ID sizes. This illustration shows how the 32 bits of IP address are assigned for each of the five IP address classes. Classes A, B, and C are the normal classes used for regular unicast addresses; each has a different dividing point between the network ID and host ID. Classes D and E are special and are not divided in this manner.

> 图 17-3：IP 地址类别的位分配及网络/主机 ID 长度。此图展示了五个 IP 地址类别分别如何分配 IP 地址的 32 个比特位。A、B、C 类是用于常规单播地址的普通类别，各自在网络 ID 与主机 ID 之间有着不同的分界点。D 类和 E 类属于特殊类别，不按此方式划分。

> **[Key Concept / 核心概念]**
>
> In the classful IP addressing scheme, the class of an IP address is identified by looking at the first one, two, three, or four bits of the address. This can be done both by humans working with these addresses and routers making routing decisions. The use of these bit patterns means that IP addresses in different classes fall into particular address ranges that allow an address’s class to be determined by looking at the first byte of its dotted decimal address.
>
> 在 IP 分类编址方案中，通过查看地址的前 1、2、3 或 4 位即可识别 IP 地址的类别。无论是处理这些地址的人员，还是做出路由决策的路由器，都可以这样做。采用这些位模式意味着不同类别的 IP 地址落入特定的地址范围，从而只需查看点分十进制地址的第一个字节就能判定该地址所属的类别。

For example, consider Class C. The lowest IP address is 192.0.0.0, and the highest is 223.255.255.255. The first three octets are the network ID and can range from 192.0.0 to 223.255.255. For each network ID in that range, the host ID can range from 0 to 255.

> 以 C 类为例，最低 IP 地址为 192.0.0.0，最高为 223.255.255.255。前三个八位组为网络 ID，范围从 192.0.0 到 223.255.255。对于该范围内的每一个网络 ID，其主机 ID 的取值范围均为 0 到 255。

> **[Note / 注意]**
>
> It is common to see resources refer to the network ID of a classful address as including only the significant bits; that is, only the ones that are not common to all networks of that class. For example, you may see a Class B network ID shown in a diagram as having 14 bits, with the 10 that starts all such networks shown separately, as if it were not part of the network ID. Remember that the network ID does include those bits as well; it is 8 full bits for Class A, 16 for Class B, and 24 for Class C. In the case of Class D addresses, all 32 bits are part of the address, but only the lower 28 bits are part of the multicast group address; see the topic on multicast addressing later in this chapter for more.
>
> 许多资料常将分类地址的网络 ID 仅指代为“有效位”，即不包含该类所有网络所共有的前缀位。例如，你可能会在某些图表中看到 B 类网络 ID 被标为 14 位，而所有 B 类网络共有的开头 `10` 被单独标出，仿佛不属于网络 ID。请记住，网络 ID 实际上也包含这些前缀位：A 类是完整的 8 位，B 类是 16 位，C 类是 24 位。至于 D 类地址，全部 32 位都属于该地址，但只有低 28 位属于多播组地址；详情请参阅本章后面的多播编址主题。

## IP Address Class A, B, and C Network and Host Capacities / A、B、C 类 IP 地址的网络与主机容量

So far, I have introduced the concepts of IP address classes and showed how the classes relate to ranges of IP addresses. Of the five classes, D and E are dedicated to special purposes, so I will leave those alone for now. Classes A, B, and C are the ones actually assigned for normal (unicast) addressing purposes on IP internetworks, and therefore they are the primary focus of our continued attention.

> 到目前为止，我已经介绍了 IP 地址类别的概念，并展示了各类别与 IP 地址范围之间的对应关系。在五个类别中，D 类和 E 类专用于特殊用途，因此我暂且将它们搁置一旁。A、B、C 三类才是 IP 互连网上实际分配用于常规（单播）编址的类别，因而也是我们接下来关注的重点。

As you’ve seen, the classes differ in the number of bits (and octets) used for the network ID compared to the host ID. The number of different networks possible in each class is a function of the number of bits assigned to the network ID, and likewise, the number of hosts possible in each network depends on the number of bits provided for the host ID. You must also take into account the fact that one, two, or three of the bits in the IP address are used to indicate the class itself, so it is effectively excluded from use in determining the number of networks (though again, it is still part of the network ID).

> 如你所见，各类别的区别在于用于网络 ID 与主机 ID 的比特数（以及八位组数）不同。每个类别中可容纳的不同网络数量取决于分配给网络 ID 的比特数，同样，每个网络中可容纳的主机数量取决于为主机 ID 提供的比特数。你还必须考虑到，IP 地址中有 1 位、2 位或 3 位被用来标识类别本身，因此这些位实际上不能用于计算网络数量（尽管再次强调，它们仍然是网络 ID 的组成部分）。

Based on this information, you can calculate the number of networks in each class, and for each class, the number of host IDs per network. Table 17-3 shows the calculations.

> 基于这些信息，你就可以计算出每个类别包含的网络数量，以及每个类别中单个网络所含的主机 ID 数量。表 17-3 展示了具体的计算过程与结果。

![Table 17-3: IP Address Class Network and Host Capacities](images/table_17_3.png)

Let’s walk through one line of this table so you can see how it works using Class B as an example. The basic division is into 16 bits for network ID and 16 bits for host ID. However, the first 2 bits of all Class B addresses must be 10, so that leaves only 14 bits to uniquely identify the network ID. This gives us a total of 2¹⁴ or 16,384 Class B network IDs. For each of these, you have 2¹⁶ host IDs, less two, for a total of 65,534.

> 让我们以 B 类为例，逐步推导表中的一行，看看它是如何计算的。B 类的基本划分是 16 位用于网络 ID，16 位用于主机 ID。然而，所有 B 类地址的前 2 位必须固定为 `10`，因此只剩下 14 位用于唯一标识网络 ID。这使我们总共得到 2¹⁴ 个，即 16,384 个 B 类网络 ID。对于其中的每一个网络 ID，都有 2¹⁶ 个主机 ID，再减去 2 个，共计 65,534 个。

Why less two? For each network ID, two host IDs cannot be used: the host ID with all zeros and the ID with all ones. These are addresses with special meanings, as described in the next section. Also notice that two is subtracted from the number of network IDs for Class A. This is because two of the Class A network IDs (0 and 127) are reserved.

> 为什么要减去 2 呢？对于每一个网络 ID，都有两个主机 ID 不能分配给普通主机：全 0 的主机 ID 和全 1 的主机 ID。它们是具有特殊含义的地址，将在下一节详细说明。另外请注意，A 类的网络 ID 总数也减去了 2，这是因为有两个 A 类网络 ID（0 和 127）是保留的。

Several other address ranges are set aside in all three of the classes shown here. They are listed in the “IP Reserved, Private, and Loopback Addresses” section later in this chapter.

> 在这里展示的三个类别中，还另行预留了其他几个地址范围，它们列在本章后面的“IP 保留地址、私有地址与环回地址”一节中。

> **[Key Concept / 核心概念]**
>
> In the classful IP addressing scheme, a Class A network contains addresses for about 16 million network interfaces; a Class B network contains about 65,000; and a Class C network contains 254.
>
> 在 IP 分类编址方案中，一个 A 类网络包含约 1,600 万个网络接口的地址，一个 B 类网络包含约 65,000 个，而一个 C 类网络包含 254 个。

As you can see, there is quite a disparity in the number of hosts available for each network in each of these classes. What happens if an organization needs 1,000 IP addresses? It must use either four Class Cs or one Class B (and in so doing, waste over 90 percent of the possible addresses in the Class B network). Bear in mind that there are only about 16,000 Class B network IDs available worldwide, and you begin to understand one of the big problems with classful addressing.

> 如你所见，这三个类别中每个网络可用的主机数量相差极其悬殊。如果一个组织需要 1,000 个 IP 地址，该怎么办？它要么必须使用四个 C 类网络，要么使用一个 B 类网络（而这样做会浪费该 B 类网络中超过 90% 的可用地址）。请记住，全球范围内可用的 B 类网络 ID 总共只有大约 16,000 个——想到这里，你便开始明白分类编址的一大弊端所在了。

## IP Addresses with Special Meanings / 具有特殊含义的 IP 地址

Some IP addresses do not refer directly to specific hardware devices; instead, they are used to refer indirectly to one or more devices. To draw an analogy with language, most IP addresses refer to proper nouns, like “John” or “the red table in the corner.” However, some are used more the way you use pronouns such as “this one” or “that group over there.” I call these IP addresses with special meanings.

> 某些 IP 地址并不直接指向特定的硬件设备，而是用来间接指代一台或多台设备。打个语言学上的比方：大多数 IP 地址相当于专有名词，如“约翰”或“角落里的那张红桌子”；而另一些地址的用法则更像代词，如“这一个”或“那边那一组”。我将这类地址称为具有特殊含义的 IP 地址。

These special addresses are constructed by replacing the normal network ID or host ID (or both) in an IP address with one of two special patterns:

> 这些特殊地址是通过将 IP 地址中正常的网络 ID 或主机 ID（或两者同时）替换为以下两种特殊位模式之一来构造的：

**All Zeros** When the network ID or host ID bits are replaced by a set of all zeros, the special meaning is the equivalent of the pronoun this, referring to whatever was replaced. It can also be interpreted as the default or the current. For example, if you replace the network ID with all zeros but leave the host ID alone, the resulting address means “the device with the host ID given, on this network,” or “the device with the host ID specified, on the default network or the current network.”

> **全 0** 当网络 ID 或主机 ID 的所有位被替换为全 0 时，其特殊含义相当于代词“本（this）”，指代被替换的那一部分，也可解释为“默认（default）”或“当前（current）”。例如，若将网络 ID 替换为全 0 而保留主机 ID 不变，所得地址的含义就是“本网络上具有该给定主机 ID 的设备”，或“默认网络/当前网络上具有该指定主机 ID 的设备”。

**All Ones** When the network ID or host ID bits are replaced by a set of all ones, this has the special meaning of all, meaning that the IP address refers to all hosts on the network. This is generally used as a broadcast address for sending a message to everyone.

> **全 1** 当网络 ID 或主机 ID 的所有位被替换为全 1 时，其特殊含义是“所有（all）”，表示该 IP 地址指向网络上的全部主机。这通常用作广播地址，以便向所有人发送消息。

> **[Key Concept / 核心概念]**
>
> When the network ID or host ID of an IP address is replaced by a pattern of all ones or all zeros, the result is an address with a special meaning. Examples of such addresses include “all hosts” broadcast addresses and addresses that refer to a specific host or a whole network.
>
> 当 IP 地址的网络 ID 或主机 ID 被替换为全 1 或全 0 模式时，就会产生具有特殊含义的地址。此类地址的例子包括“所有主机”广播地址，以及指代特定主机或整个网络的地址。

There are many special addresses. A small number apply to the entire TCP/IP network, while others exist for each network or host ID. Since two special patterns can be applied to the network ID, host ID, or both, there are six potential combinations, each of which has its own meaning. Of these, five are used.

> 特殊地址有很多种。少数适用于整个 TCP/IP 网络，其余的则分别针对每个网络 ID 或主机 ID 存在。由于这两种特殊模式可以应用于网络 ID、主机 ID 或两者同时应用，因此共有六种潜在组合，每种组合各有其含义。在这六种组合中，实际使用的是五种。

Table 17-4 describes each of these special meanings and includes examples from Class A, B, and C. Note how an IP address in each of the common classes can be modified to have special meaning forms. (The first row shows the examples in their normal form, for reference.)

> 表 17-4 说明了这些特殊含义中的每一种，并给出了 A、B、C 类的示例。请注意各常用类别中的 IP 地址是如何通过修改变成具有特殊含义的形式的。（第一行展示了这些示例的常规形式，以供对照参考。）

![Table 17-4: IP Address Patterns with Special Meanings](images/table_17_4.png)

> **[Note / 注意]**
>
> The missing combination from Table 17-4 is that of the network ID being all ones and the host ID normal. Semantically, this would refer to “all hosts of a specific ID on all networks,” which doesn’t really mean anything useful in practice, so it’s not used. Note also that, in theory, a special address where the network ID is all zeros and the host ID is all ones would have the same meaning as the all-ones limited broadcast address. The latter is used instead, however, because it is more general, not requiring knowledge of where the division is between the network ID and the host ID.
>
> 表 17-4 中缺少的那种组合是“网络 ID 全 1 而主机 ID 正常”。从语义上讲，这将指代“所有网络上具有某个特定主机 ID 的全部主机”，在实践中并无实际意义，因此不被使用。另请注意，理论上网络 ID 全 0 且主机 ID 全 1 的特殊地址，与全 1 的受限广播地址具有相同含义；但实际使用的是后者，因为它更具通用性，无需事先知道网络 ID 与主机 ID 之间的分界位置。

Since the all-zeros and all-ones patterns are reserved for these special meanings, they cannot be used for regular IP addresses. This is why, when you looked at the number of hosts per network in each of the classes, you had to subtract two from the theoretical maximum: one for the all-zeros case and one for the all-ones case.

> 由于全 0 和全 1 模式被保留用于上述特殊含义，它们不能用作常规 IP 地址。这就是为什么前面在计算各类别中每个网络的主机数量时，必须从理论最大值中减去 2：一个对应全 0 情况，另一个对应全 1 情况。

Similarly, the network ID cannot be all zeros either. However, this doesn’t require specific exclusion because the entire block of addresses with 0 in the first octet (0.x.x.x) is one of the reserved sets of IP addresses. These reserved addresses, described in the next section, further restrict the use of certain addresses in the IP address space for regular uses.

> 同样，网络 ID 也不能为全 0。不过这无需额外单独排除，因为首八位组为 0 的整个地址块（`0.x.x.x`）本身就属于保留 IP 地址集合之一。下一节将介绍这些保留地址，它们进一步限制了 IP 地址空间中某些地址的常规使用。

## IP Reserved, Private, and Loopback Addresses / IP 保留地址、私有地址与环回地址

In addition to the unusable numbers with special meanings just discussed, several other sets of IP addresses have special uses, and are therefore not available for normal address assignment. These generally fall into three categories: reserved, private, and loopback addresses.

> 除了刚刚讨论的具有特殊含义而不可用的编号外，还有其他几组 IP 地址拥有特殊用途，因而无法用于常规地址分配。它们大致可分为三类：保留地址、私有地址和环回地址。

### Reserved Addresses / 保留地址

Several blocks of addresses were designated as reserved with no specific indication given as to what they were reserved for. Perhaps they were set aside for future experimentation or for internal use in managing the Internet. (In general, it’s a good idea to set aside some portion of any limited resource for unanticipated needs.) A couple of these blocks appear in each of the three main classes (A, B, and C), at the beginning and end of each class. (All of Class D and E are also reserved, since they aren’t used for regular addressing.)

> 有几个地址块被指定为“保留”，但并未明确说明具体留作何用。也许它们是留给未来实验或用于互联网内部管理的。（一般来说，为任何有限资源预留一部分以应对未预见的需求，都是明智之举。）在三个主要类别（A、B、C）中，每一类的开头和末尾各存在几个这样的地址块。（D 类和 E 类的全部地址也都属于保留地址，因为它们不用于常规编址。）

### Private, Unregistered, Nonroutable Addresses / 私有、未注册与不可路由地址

You’ll recall that in the IP address overview in Chapter 16, I contrasted private and public IP addresses. Every IP address on an IP network must be unique. In the case of a public IP network, addresses are allocated by a central authority to ensure that there is no overlap. In contrast, on a private network, you can use whatever addresses you want.

> 你应当记得，在第 16 章的 IP 地址概述中，我对比过私有 IP 地址与公有 IP 地址。IP 网络上的每一个 IP 地址都必须唯一。对于公有 IP 网络，地址由中央管理机构统一分配，以确保不会发生重叠；相比之下，在私有网络上，你可以随意使用自己想要的任何地址。

Then why not just pick any random block of Class A, B, or C addresses for your private network and use that? You could, and some people did. For example, if you weren’t connected to the Internet you could use, say, the Class A network 18.x.x.x that is reserved on the Internet to the Massachusetts Institute of Technology (MIT). Since you aren’t connected to MIT, you would think that wouldn’t matter.

> 那么，为什么不随便挑一个 A、B 或 C 类地址块直接用于你的私有网络呢？你当然可以这样做，事实上也有人这么干过。例如，如果你的网络没有连接到互联网，你可以借用诸如 `18.x.x.x` 这样的 A 类网络——它在互联网上原本是分配给麻省理工学院（MIT）的。既然你没有连上 MIT，你可能会觉得这无伤大雅。

However, as the Internet grew, those disconnected private networks needed to connect to the public Internet after all, and then they had a conflict. If they used the 18.x.x.x addresses, they would have to renumber all their devices to avoid getting a big bunch of computer geeks really angry. (There were, in fact, cases where companies that had used IP address space belonging to other companies accidentally connected those machines to the Internet, causing a small amount of ruckus in the process.)

> 然而，随着互联网的发展，那些原本孤立的私有网络最终还是需要接入公共互联网，这时冲突就爆发了。如果它们用了 `18.x.x.x` 地址，就不得不给旗下所有设备重新编址，以免惹怒一大群计算机极客。（事实上，确实曾发生过一些公司误将使用着别家公司 IP 地址空间的机器接入互联网的案例，并因此引发了不小的骚动。）

RFC 1918 (superseding RFC 1597) provided the solution. It defines a set of unroutable, special address blocks just for private addresses. These addresses simply don’t exist on the public Internet. For this reason, they are not registered like other public addresses; they are sometimes called unregistered. Anyone can use them, but they cannot connect to the Internet because routers are not programmed to forward traffic with these address ranges outside of local organizations. RFC 1918 was published to encourage the use of these private blocks in order to cut down on the number of devices on the public Internet that didn’t really need to be publicly accessible. This was in response to the need to conserve the public address space.

> RFC 1918（取代了 RFC 1597）提供了解决方案。它定义了一组不可路由的特殊地址块，专门用于私有地址。这些地址在公共互联网上根本不存在；因此，它们不像其他公有地址那样经过注册，有时也被称为“未注册地址”（unregistered）。任何人都可以使用这些地址，但它们无法直接连通互联网，因为路由器并未配置为将包含这些地址范围的流量转发到本地组织之外。发布 RFC 1918 旨在鼓励使用这些私有地址块，从而减少公共互联网上那些其实并不需要公开访问的设备数量，以回应节约公有地址空间的迫切需求。

> **[Note / 注意]**
>
> In order to connect a network using private addressing to the public Internet, it is necessary to employ additional hardware and software. A gateway machine can be used as an interface between the public and private networks. Technologies such as Network Address Translation (NAT; see Chapter 28) are often used in conjunction with private IP addresses to allow these hosts to communicate on the public IP network.
>
> 要将使用私有编址的网络连接到公共互联网，必须借助额外的硬件和软件。可以使用网关设备作为公有网络与私有网络之间的接口。网络地址转换（NAT，参见第 28 章）等技术常与私有 IP 地址配合使用，使这些主机能够在公有 IP 网络上进行通信。

> **[Key Concept / 核心概念]**
>
> Private address blocks were created to allow private IP Internets to be created using addresses that were guaranteed not to conflict with public IP addresses. They are commonly used in internetworks that aren’t connected to the global Internet; devices using them can also access the global Internet by using NAT.
>
> 私有地址块的设立，使得构建私有 IP 互连网时能够使用保证不会与公有 IP 地址冲突的地址。它们常用于未连接全球互联网的互连网；使用这些地址的设备也可以借助 NAT 访问全球互联网。

### Loopback Addresses / 环回地址

Normally, when a TCP/IP application wants to send information, that information travels down the protocol layers to IP, where it is encapsulated in an IP datagram. That datagram then passes down to the data link layer of the device’s physical network for transmission to the next hop, on the way to the IP destination.

> 通常情况下，当 TCP/IP 应用程序需要发送信息时，这些信息会沿协议栈向下传递至 IP 层，在那里被封装成 IP 数据报。随后，该数据报被传往设备物理网络的数据链路层，以便发送至下一跳，最终到达 IP 目的地。

However, one special range of addresses, 127.0.0.0 to 127.255.255.255, is set aside for loopback functionality. IP datagrams sent by a host to a 127.x.x.x loopback address are not passed down to the data link layer for transmission; instead, they loop back to the source device at the IP level. In essence, this short-circuits the normal protocol stack; data is sent by a device’s layer 3 IP implementation and then immediately received by it.

> 然而，有一个特殊的地址范围——127.0.0.0 到 127.255.255.255——被预留用于环回功能。主机发往 `127.x.x.x` 环回地址的 IP 数据报不会被传递到数据链路层进行发送，而是在 IP 层直接环回给源设备本身。从本质上讲，这相当于将正常的协议栈“短路”了：数据由设备的第 3 层 IP 实现发出，随即立刻被它自己接收。

This loopback range is used for testing the TCP/IP protocol implementation on a host. Since the lower layers are short-circuited, sending to a loopback address allows you to isolate and test the higher layers (IP and above) without interference from the lower layers. 127.0.0.1 is the address most commonly used for testing purposes.

> 该环回地址范围用于测试主机上的 TCP/IP 协议实现。由于底层被短路，向环回地址发送数据能够让你隔离并测试高层协议（IP 层及以上），而不受底层干扰。127.0.0.1 是最常用于测试目的的地址。

> **[Key Concept / 核心概念]**
>
> Portions of the IP address space are set aside for reserved, private, and loopback addresses.
>
> IP 地址空间中划出了一部分，专门用于保留地址、私有地址和环回地址。

### Reserved, Private, and Loopback Addressing Blocks / 保留地址、私有地址与环回地址块

Table 17-5 shows all of the special blocks set aside from the normal IP address space in numerical order, with a brief explanation of how each is used. It lists both the classful and the classless notation representing each of these blocks because the Internet now uses classless addressing, and because some of the private blocks don’t correspond to single Class A, B, or C networks.

> 表 17-5 按数值顺序列出了从常规 IP 地址空间中划出的所有特殊地址块，并简要说明了各自用途。表中同时给出了每个地址块的分类表示法与无类表示法，这是因为如今互联网已采用无类编址，且部分私有地址块并不对应单一的 A、B 或 C 类网络。

Note especially the private address block from 192.168.0.0 to 192.168.255.255. This is the size of a Class B network, but it isn’t Class B in the classful scheme, because the first octet of 192 puts it in the Class C part of the address space. It is actually 256 contiguous Class C networks.

> 请特别留意从 192.168.0.0 到 192.168.255.255 的私有地址块。它的规模与一个 B 类网络相当，但在分类方案中它并不属于 B 类，因为首八位组 192 决定了它落在 C 类地址空间中。它实际上是由 256 个连续的 C 类网络组成的。

You may also notice the special Class B (/16) block 169.254.x.x. This is reserved for Automatic Private IP Addressing (APIPA), discussed in Chapter 64. Systems that are configured to use this feature will automatically assign systems addresses from this block to enable them to communicate even if no server can be found for proper IP address assignment using the Dynamic Host Control Protocol (DHCP).

> 你可能还会注意到特殊的 B 类（`/16`）地址块 `169.254.x.x`。它保留用于自动私有 IP 编址（APIPA），第 64 章将对此进行讨论。配置了该功能的系统会自动从这一地址块中为自身分配地址，使得即便找不到服务器通过动态主机配置协议（DHCP）正常分配 IP 地址，系统之间仍然能够通信。

![Table 17-5: Reserved, Private, and Loopback IP Addresses](images/table_17_5.png)

## IP Multicast Addressing / IP 多播编址

The vast majority of traffic on IP internetworks is unicast, which is one source device sending to one destination device. IP also supports multicasting, which is a source device sending to a group of devices. Multicasting is not used a great deal on the present-day Internet, mainly due to a lack of widespread hardware support, though it is useful in certain circumstances, especially as a more efficient alternative to broadcasting.

> IP 互连网上的绝大多数流量都是单播（unicast），即一台源设备向一台目的设备发送数据。IP 也支持多播（multicasting），即一台源设备向一组设备发送数据。多播在当今互联网上的应用并不算广泛，主要原因是缺乏普遍的硬件支持，不过它在特定场景下非常有用，尤其是作为比广播更高效的替代方案。

The classful IP addressing scheme sets aside one-sixteenth of the address space for multicast addresses as Class D. Multicast addresses are identified by the pattern 1110 in the first four bits, which corresponds to a first octet of 224 to 239. Thus, the full range of multicast addresses is from 224.0.0.0 to 239.255.255.255.

> IP 分类编址方案将地址空间的十六分之一划为 D 类，专供多播地址使用。多播地址通过前 4 位的 `1110` 模式来识别，对应的首八位组取值范围为 224 至 239。因此，多播地址的完整范围是 224.0.0.0 到 239.255.255.255。

Since multicast addresses represent a group of IP devices (sometimes called a host group), they can be used only as the destination of a datagram, never the source.

> 由于多播地址代表一组 IP 设备（有时称为主机组，host group），因此它们只能用作数据报的目的地址，而绝不能用作源地址。

### Multicast Address Types and Ranges / 多播地址类型与范围

The other 28 bits in the IP address define the multicast group address. The size of the Class D multicast address space is therefore 2²⁸, or 268,435,456 multicast groups. No substructure defines the use of these 28 bits, and there is no specific concept of a network ID and host ID as in Class A, B, and C. However, certain portions of the address space are set aside for specific uses. Table 17-6 and Figure 17-4 show the general allocation of the Class D address space.

> IP 地址中的其余 28 位定义了多播组地址。因此，D 类多播地址空间的容量为 2²⁸，即 268,435,456 个多播组。这 28 位没有规定进一步的子结构，也不存在像 A、B、C 类中那样的网络 ID 与主机 ID 的特定概念。不过，该地址空间的某些部分仍被划定用于特定用途。表 17-6 和图 17-4 展示了 D 类地址空间的总体分配情况。

![Table 17-6: IP Multicast Address Ranges and Uses](images/table_17_6.png)

> **[Note / 注意]**
>
> As with the other IP address classes, the entire 32 bits of the address is always used. It is only the least significant 28 bits that are interesting, because the upper four bits never change.
>
> 与其他 IP 地址类别一样，地址的全部 32 位始终都会被使用。之所以只需关注最低有效的 28 位，是因为高 4 位永远不会改变。

![Figure 17-4: IP Multicast address ranges and uses / 图 17-4：IP 多播地址范围与用途](images/fig_17_4.png)

Figure 17-4: IP Multicast address ranges and uses. All multicast addresses begin with 1110. The well-known group has zeros for the first 20 bits of the multicast group address, with 8 bits available to define 255 special multicast addresses. Multicast addresses starting with 1110 1111 are locally scoped; all other addresses are globally scoped (this includes addresses starting with 1110 0000 other than the 255 well-known addresses).

> 图 17-4：IP 多播地址范围与用途。所有多播地址均以 `1110` 开头。知名多播组在多播组地址的前 20 位均为 0，余下的 8 位可用于定义 255 个特殊多播地址。以 `1110 1111` 开头的多播地址属于本地作用域；其余所有地址均属于全局作用域（其中包括除那 255 个知名地址之外、以 `1110 0000` 开头的地址）。

> **[Related Information / 相关信息]**
>
> The concept of multicast address scope was more completely defined in IPv6, and I discuss it in more detail in the discussion of IPv6 multicast addresses in Chapter 25.
>
> 多播地址作用域的概念在 IPv6 中得到了更完整的定义，我将在第 25 章讨论 IPv6 多播地址时作更详细的阐述。

The bulk of the address space is in the middle multicast range. These are normal multicast addresses, like the Class A, B, and C unicast addresses, and they can be assigned to various groups.

> 多播地址空间的绝大部分位于中间范围。这些是常规多播地址，类似于 A、B、C 类单播地址，可以分配给各个多播组。

The last address range is for administratively scoped multicast groups. This is a fancy term for multicast groups used within a private organization. This block, representing one-sixteenth of the total multicast address space, is comparable to the private addresses you saw earlier in this chapter. It is further subdivided into site-local multicast addresses, organization-local addresses, and so forth.

> 最后一个地址范围用于管理作用域（administratively scoped）多播组——这是对私有组织内部使用的多播组的正式称呼。该地址块占整个多播地址空间的十六分之一，类似于本章前面介绍的私有地址。它还可以进一步细分为站点本地多播地址、组织本地多播地址等。

### Well-Known Multicast Addresses / 知名多播地址

The first block of 256 addresses is used to define special, well-known multicast address blocks (Table 17-7 has a selective listing). These do not represent arbitrary groups of devices and cannot be assigned in that manner. Instead, they have a special meaning that allows a source to send a message to a predefined group.

> 最初的 256 个地址块用于定义特殊的知名多播地址（表 17-7 给出了部分精选列表）。它们并不代表任意的设备分组，也不能按那种方式随意分配；相反，它们具有特定含义，使源设备能够向预定义的组发送消息。

![Table 17-7: Well-Known IP Multicast Addresses](images/table_17_7.png)

Delivery of IP multicast traffic is more complex than unicast traffic due to the existence of multiple recipients. Instead of the normal resolution method through the Address Resolution Protocol (ARP) used for unicast datagrams, the IP multicast group and a hardware multicast group are mapped.

> 由于存在多个接收方，IP 多播流量的投递比单播流量更为复杂。多播并不采用单播数据报所使用的常规地址解析协议（ARP）解析方式，而是将 IP 多播组与硬件多播组进行映射。

## Problems with Classful IP Addressing / IP 分类编址的问题

The classful addressing system was the first major attempt to define a method for universal addressing of a large IP internetwork. There was a reasonable rationale for the system, as I mentioned in the overview of the classful scheme, and given that it was developed decades ago for a network that was limited in size, it did the job remarkably well for a long time.

> 分类编址体系是为大型 IP 互连网定义通用编址方法的首次重大尝试。正如我在分类方案概述中提到的，该体系有着合理的设计依据；考虑到它是几十年前针对规模有限的网络开发的，它在相当长一段时间内表现得相当出色。

No one ever expected the Internet to mushroom to anything close to its current size. As the Internet grew, the classful IP addressing mechanism showed some problems.

> 当时没有人预料到互联网会迅速膨胀到接近如今的规模。随着互联网的发展，IP 分类编址机制暴露出了一些问题。

The three main problems with classful addressing are as follows:

> 分类编址存在以下三大主要问题：

**Lack of Internal Address Flexibility** Big organizations are assigned large, monolithic blocks of addresses that aren’t a good match for the structure of their underlying internal networks.

> **缺乏内部地址灵活性** 大型组织分到的是一整块庞大而铁板一块的地址块，与其底层内部网络的结构并不匹配。

**Inefficient Use of Address Space** The existence of only three block sizes (Classes A, B, and C) leads to a waste of limited IP address space.

> **地址空间利用效率低下** 仅有三种地址块规模（A、B、C 类），导致有限的 IP 地址空间遭到浪费。

**Proliferation of Router Table Entries** As the Internet grows, more and more entries are required for routers to route IP datagrams. This causes performance problems for routers. Attempting to reduce inefficient address space allocation leads to even more router table entries.

> **路由表项急剧膨胀** 随着互联网规模扩大，路由器为转发 IP 数据报所需的表项越来越多，从而引发路由器性能问题。而试图缓解地址空间分配低效的做法，反而会导致路由表项进一步增加。

The first issue results primarily from the fact that in the classful system, big companies are assigned a rather large (Class B) or truly enormous (Class A) block of addresses. They are considered by the Internet routers to be a single network, with one network ID. Now imagine that you are running a medium-to-large-sized company with 5,000 computers, and you are assigned a Class B address for your network. Do you really have 5,000 computers all hooked into a single network? I sure as heck hope you don’t! Yet you would be forced to try to fit all of these into a single IP network in the original classful method. There was no way to create an internal hierarchy of addresses.

> 第一个问题主要源于在分类体系中，大公司被分配到的是一个相当大（B 类）甚至极其庞大（A 类）的地址块。互联网路由器将它们视为拥有单一网络 ID 的单个网络。试想一下，你经营着一家拥有 5,000 台计算机的中大型公司，获配了一个 B 类网络地址。你真的会把 5,000 台计算机全接在同一个网络里吗？我可真希望你没有这么干！然而在最初的分类编址方法下，你却被迫把所有这些设备塞进同一个 IP 网络中，完全无法在内部建立地址层级结构。

The second and third issues both stem from the fact that the granularity in the classful system is simply too low to be practical in a large internetwork; there are simply too few choices in the sizes of available networks. Three sizes seem fine in principle, but the gaps between the sizes are enormous, and the sizes don’t match up well with the distribution of organizations in the real world. Consider the difference in size between Class C and Class B networks—a jump from 254 hosts all the way up to over 65,000! There are many, many companies that need more than 254 IP address but a lot fewer than 65,000. And what about Class A? How many companies need 16 million IP addresses, even the truly large ones? Probably none, if you think about it, yet that’s half the IP address space right there.

> 第二个和第三个问题都源于分类体系的粒度实在太粗，难以在大型互连网中实用——可用网络规模的选择实在太少。三种规模在原则上听起来不错，但各档规模之间的跨度极其巨大，与现实世界中组织规模的分布并不吻合。看看 C 类和 B 类网络之间的规模落差吧：主机数从 254 台一下飙升到 65,000 多台！有数不清的公司需要的 IP 地址多于 254 个，却远远少于 65,000 个。那 A 类又如何呢？即便是真正的大型企业，又有几家需要 1,600 万个 IP 地址？仔细想想，恐怕一家也没有，可这一下子就占去了整个 IP 地址空间的一半。

What class of network should the company with 5,000 computers use? As Figure 17-5 shows, the classful scheme offers no good match for this company’s needs. If it were assigned a Class B, over 90 percent of the IP addresses would be wasted.

> 那么，这家拥有 5,000 台计算机的公司究竟该使用哪一类网络呢？如图 17-5 所示，分类方案根本无法很好地满足该公司的需求。如果给它分配一个 B 类网络，超过 90% 的 IP 地址都将被白白浪费。

The alternative to wasting all these IP addresses would be to give this fictitious company a bunch of Class C addresses instead of one Class B; but they would need 20 of them. While this would use the address space more efficiently, it leads to the third issue: Every router on the Internet then has to replace the single Class B router table entry with 20 Class C router entries. Multiply this by a few thousand medium-sized companies, and you can see that this method would add dramatically to the size of router tables. The larger these tables, the more time it takes for routers to make routing decisions.

> 避免浪费这么多 IP 地址的替代方案，是给这家虚构的公司分配一批 C 类地址来代替一个 B 类地址——但它们需要足足 20 个 C 类网络。虽然这样做能更高效地利用地址空间，却引出了第三个问题：互联网上的每一台路由器都必须用 20 条 C 类路由表项来取代原本只需 1 条的 B 类路由表项。把这个数字乘以几千家中型公司，你就能看出这种做法会使路由表规模急剧膨胀。路由表越庞大，路由器做出路由决策所需的时间就越长。

![Figure 17-5: The main problem with classful addressing / 图 17-5：分类编址的主要问题](images/fig_17_5.png)

Figure 17-5: The main problem with classful addressing. In this scale diagram, each square represents 50 available addresses. Since a Class C address has only 254 addresses, and a Class B contains 65,534 addresses, an organization with 5,000 hosts is caught in the middle. It can only choose to either waste 90 percent of a Class B address or use 20 different Class C networks.

> 图 17-5：分类编址的主要问题。在这张按比例绘制的示意图中，每个小方格代表 50 个可用地址。由于一个 C 类地址仅有 254 个地址，而一个 B 类地址包含 65,534 个地址，拥有 5,000 台主机的组织便陷入了进退两难的境地：它只能选择要么浪费一个 B 类地址的 90%，要么使用 20 个不同的 C 类网络。

The problems with classful addressing have been solved by three enhancements, as you’ll see in later chapters. The first, which primarily addresses the first issue, was the development of subnetting. The second was the move to classless addressing and routing, which replaces the classful system with a new method with higher granularity. This tackles the second and third issues by letting addresses be assigned based on real organizational needs, without requiring numerous routing table entries for each organization. The third improvement is the new IP version 6 (IPv6), which finally does away with the cramped 32-bit IP address space in favor of a gargantuan 128-bit one.

> 正如你将在后续章节中看到的，分类编址的这些问题已通过三项改进措施得以解决。第一项改进是子网划分（subnetting）的发展，它主要解决第一个问题。第二项改进是向无类编址与无类路由的演进，用一种粒度更细的新方法取代了分类体系；它允许根据组织的实际需求分配地址，而无需为每个组织维护大量路由表项，从而解决了第二个和第三个问题。第三项改进是新一代的 IP 第 6 版（IPv6），它最终摒弃了捉襟见肘的 32 位 IP 地址空间，转而采用极其庞大的 128 位地址空间。

Other support technologies, such as NAT, have helped to extend the life of IPv4 by allowing multiple devices to share public addresses. This alone has added years to the life of the IPv4 addressing system.

> 其他辅助技术（如 NAT）通过允许多台设备共享公有地址，帮助延长了 IPv4 的使用寿命。仅此一项，就为 IPv4 编址体系续命了多年。

# Chapter 18: IP Subnet Addressing (Subnetting) Concepts / 第 18 章 IP 子网编址（子网划分）概念

In the previous chapter, we looked at the original classful IP addressing scheme, which conceptually divides a large internetwork into a simple two-level hierarchy that includes many networks of different sizes, each of which contains a number of hosts. The system works well for smaller organizations that may connect all their machines in a single network. However, it lacks flexibility for large organizations that often have many subnetworks, or subnets. To better meet the administrative and technical requirements of larger organizations, the classful IP addressing system was enhanced through a technique known as subnet addressing, or more simply, subnetting.

> 在上一章中，我们探讨了最初的分类 IP 编址方案。该方案在概念上将大型互联网络划分为简单的两级层次结构：包含许多不同规模的网络，每个网络中又包含若干台主机。这种体系对于能将所有机器连接在单一网络中的小型组织而言运转良好；但对于通常拥有众多子网络（简称子网）的大型组织来说，则缺乏灵活性。为了更好地满足大型组织在管理与技术上的需求，人们通过一种称为子网编址（subnet addressing），或更简称为子网划分（subnetting）的技术，对分类 IP 编址体系进行了增强。

In this chapter, I describe the concepts and general techniques associated with IP subnet addressing. I begin with an overview of subnetting, including a discussion of the motivation for the system and its advantages. I discuss how the traditional two-level method for dividing IP addresses becomes three-level for subnetting. I talk about subnet masks and how they are used in calculations for addressing and routing. I discuss the default subnet masks used to represent the classful Class A, B, and C networks in a subnetting environment and then how custom subnet masks are used for these classes. I then discuss subnet identifiers and general concepts behind determining subnet and host addresses in a subnet environment. I provide summary tables for subnetting Class A, B, and C networks. I conclude with a brief discussion of Variable Length Subnet Masking (VLSM), an enhancement of conventional subnetting that improves its flexibility further.

> 在本章中，我将介绍与 IP 子网编址相关的概念和通用技术。首先概述子网划分，讨论引入该机制的动机及其优势；接着探讨传统的两级 IP 地址划分方式在子网划分中如何演变为三级结构；然后讲解子网掩码及其在编址与路由计算中的用法；随后介绍在子网环境中用于表示分类 A、B、C 类网络的默认子网掩码，以及针对这些地址类别的自定义子网掩码。接下来，我将讨论子网标识符，以及在子网环境中确定子网地址和主机地址的基本概念，并提供 A、B、C 类网络的子网划分汇总表。最后，我将简要讨论可变长子网掩码（VLSM）——它是对传统子网划分的进一步增强，能够大幅提升其灵活性。

> **[Note / 注意]**
>
> I provide a great deal of coverage of subnetting, because understanding it is an important part of learning about how IP addresses work, and hence, how TCP/IP functions. However, the technique is today considered mostly historical because it is based on classful addressing. The concept of a subnet and subnet mask has certainly not disappeared, but the idea of being assigned a Class A, B, or C Internet address block and then explicitly subnetting it is no longer relevant.
>
> 我花了大量篇幅来讲解子网划分，因为理解它是掌握 IP 地址工作原理——进而理解 TCP/IP 如何运作——的重要组成部分。不过，由于该技术建立在分类编址的基础之上，如今在很大程度上已被视为历史技术。子网和子网掩码的概念固然并未消失，但“被分配一个 A 类、B 类或 C 类互联网地址块，然后再对其进行显式子网划分”的做法已不再适用。

> **[Related Information / 相关信息]**
>
> This is the first of two chapters dedicated to IP address subnetting. Chapter 19 describes the step-by-step process for subnetting using examples. If you find that after reading this concepts section that you don't quite understand subnetting, try reading the example-based section, and you may find that it helps make it all click. On the other hand, if you are already somewhat familiar with subnetting, you may find that you can skip this concepts section and just go through the step-by-step examples. You will find much more in that chapter in the way of gory details of subnet mask, subnet address, and host address calculations. Putting the practical details there allows this section to concentrate on concepts without getting too bogged down in numbers.
>
> 本章是专门讨论 IP 地址子网划分的两章中的第一章。第 19 章将结合实例逐步讲解子网划分的具体过程。如果你读完本章的概念部分后对子网划分仍不太理解，不妨去阅读以实例为主的第 19 章，或许会豁然开朗。另一方面，如果你对子网划分已经有一定了解，也可以跳过本章的概念讲解，直接学习第 19 章的分步示例。在那一章中，你会看到更多关于子网掩码、子网地址和主机地址计算的详尽细节。将实操细节放到第 19 章，可以让本章专注于核心概念，而不至于过多陷入繁琐的数字计算中。

> **[Background Information / 背景知识]**
>
> Understanding subnetting requires familiarity with binary numbers and how they are manipulated. This includes the concept of using boolean operators such as AND to "mask" binary digits. If reading that last sentence made you go "huh?" I strongly recommend reviewing the background section on computing mathematics (Chapter 4) before you proceed.
>
> 理解子网划分需要熟悉二进制数及其运算方式，包括使用诸如 AND（与）之类的布尔运算符对二进制位进行“掩码（mask）”操作的概念。如果读到上一句话时你感到一头雾水，强烈建议在继续阅读之前先回顾第 4 章中关于计算数学的背景知识。

## IP Subnet Addressing Overview, Motivation, and Advantages / IP 子网编址概述、动机与优势

As I discussed in the previous chapter, IP addressing was originally designed around the assumption of a strict two-level hierarchy for internetworks: the first level was the network, and the second level the host. Each organization was usually represented by a single network identifier (network ID) that indicated a Class A, B, or C block dedicated to them. Within that network, the organization needed to put all of the devices it wanted to connect to the public IP network.

> 如上一章所述，IP 编址最初是基于互联网络严格采用两级层次结构的假设设计的：第一级是网络，第二级是主机。每个组织通常由单一的网络标识符（network ID）表示，该标识符对应分配给它的某个专用 A 类、B 类或 C 类地址块。组织必须将其所有希望接入公共 IP 网络的设备都放入这个网络之中。

It did not take long after this scheme was developed for serious inadequacies in it to be noticed, especially by larger organizations. In order to address this problem, RFC 950 [1985] defined a new addressing procedure called subnet addressing or subnetting.

> 该方案推出后不久，其严重缺陷便暴露了出来，大型组织对此体会尤深。为了解决这一问题，RFC 950（1985 年）定义了一种新的编址机制，称为子网编址（subnet addressing）或子网划分（subnetting）。

Subnet addressing adds an additional hierarchical level to the way IP addresses are interpreted: Instead of having just hosts, the network has subnets and hosts. Each subnet is a subnetwork, and functions much the way a full network does in conventional classful addressing. A three-level hierarchy is thus created: networks, which contain subnets, each of which then has a number of hosts. Thus, an organization can organize hosts into subnets that reflect the way internal networks are structured. In essence, subnet addressing allows each organization to have its own internetwork within the Internet. This change brought numerous advantages over the old system, such as the following:

> 子网编址为 IP 地址的解析方式增加了一个新的层次：网络中不再只有主机，而是包含子网和主机。每个子网都是一个子网络，其功能与传统分类编址中的完整网络非常相似。由此便形成了一个三级层次结构：网络包含多个子网，而每个子网又包含若干主机。这样，组织就可以将主机划分到不同的子网中，以反映内部网络的实际架构。从本质上讲，子网编址使每个组织都能在互联网内部拥有自己的互联网络。与旧体系相比，这一变革带来了诸多优势，包括以下几点：

- **Better Match to Physical Network Structure:** Hosts can be grouped into subnets that reflect the way they are actually structured in the organization's physical network.

> **更贴合物理网络结构：** 可以将主机分组到各个子网中，从而准确反映它们在组织物理网络中的实际布局。

- **Flexibility:** The number of subnets and number of hosts per subnet can be customized for each organization. Each can decide on its own subnet structure and change it as required.

> **灵活性：** 每个组织都可以自定义子网数量以及每个子网的主机数量，自行决定其子网结构，并根据需要随时调整。

- **Invisibility to Public Internet:** Subnetting was implemented so that the internal division of a network into subnets is visible only within the organization. To the rest of the Internet, the organization is still just one big, flat network. This also means that any changes made to the internal structure are not visible outside the organization.

> **对公共互联网透明：** 子网划分的实现方式使得网络内部的子网划分仅在组织内部可见。对于互联网的其余部分而言，该组织仍然只是一个庞大而扁平的网络。这也意味着，对内部网络结构所做的任何变更都不会暴露给组织外部。

- **No Need to Request New IP Addresses:** Organizations don't need to constantly requisition more IP addresses, as they would in the workaround of using multiple small Class C blocks.

> **无需频繁申请新的 IP 地址：** 组织不必像采用多个小型 C 类地址块这种变通做法那样，不断申请更多的 IP 地址。

- **No Routing Table Entry Proliferation:** Since the subnet structure exists only within the organization, routers outside that organization know nothing about it. The organization still maintains a single (or perhaps a few) routing table entries for all of its devices. Only routers inside the organization need to worry about routing between subnets.

> **不会导致路由表项激增：** 由于子网结构仅存在于组织内部，组织外部的路由器对此一无所知。该组织的所有设备在外部仍只需维持一条（或极少数几条）路由表项，只有组织内部的路由器才需要处理子网之间的路由转发。

The change to subnetting affects both addressing and routing in IP networks. Addressing changes because, instead of having just a network ID and host ID, you now also have a subnet ID to be concerned with. The size of the subnet ID can vary for each network, so an additional piece of information is needed to supplement the IP address to indicate what part of the address is the subnet ID and what part is the host ID. This is a 32-bit number commonly called a subnet mask. The mask is used both for calculating subnet and host addresses, and by routers for determining how to move IP datagrams around a subnetted network.

> 转向子网划分同时影响了 IP 网络的编址与路由。编址之所以发生变化，是因为你现在不仅要关注网络 ID 和主机 ID，还要关注子网 ID。由于每个网络的子网 ID 长度可能不同，因此需要额外补充一条信息来配合 IP 地址，指明地址中哪一部分是子网 ID、哪一部分是主机 ID。这条信息就是一个通常被称为子网掩码（subnet mask）的 32 位数字。子网掩码既用于计算子网地址和主机地址，也被路由器用来确定如何在划分子网的网络中转发 IP 数据报。

Routing changes because of the additional level of hierarchy. In regular classful addressing, when a router receives an IP datagram, it only needs to decide if the destination is on the same network or a different network. Under subnetting, it must also look at the subnet ID of the destination and make one of three choices: same subnet, different subnet on the same network, or different network. Changes are also required to routing protocols, such as the Routing Information Protocol (RIP; see Chapter 38), to deal with subnets and subnet masks.

> 路由之所以发生变化，是因为增加了新的层次。在常规分类编址中，当路由器收到一个 IP 数据报时，只需判断目的地址是位于同一网络还是不同网络。而在子网划分机制下，路由器还必须检查目的地址的子网 ID，并从三种情况中做出判断：同一子网、同一网络中的不同子网，或不同网络。此外，诸如路由信息协议（RIP，见第 38 章）之类的路由协议也需要进行修改，以支持子网和子网掩码。

> **[Key Concept / 核心概念]**
>
> Subnet addressing adds an additional hierarchical level to how IP addresses are interpreted by dividing an organization's IP network into subnets. This allows each organization to structure its address space to match its internal physical networks, rather than being forced to treat them a flat block. This solves a number of problems with the original classful addressing scheme, but requires changes to how addressing and routing work, as well as modifications to several TCP/IP protocols.
>
> 子网编址通过将组织的 IP 网络划分为多个子网，为 IP 地址的解析增加了一个额外的层次。这使得每个组织都能按照内部物理网络的结构来规划地址空间，而不必被迫将其视为一个扁平的整体。这解决了原始分类编址方案中的诸多问题，但也要求对编址与路由的工作方式以及若干 TCP/IP 协议做出相应修改。

It's funny, but the main drawbacks to subnetting, compared with the older addressing scheme, have more to do with understanding how subnetting works than with the technology itself. More effort is required to deal with addressing and routing in a subnet environment, and administrators must learn how to subdivide their network into subnets and properly assign addresses. This can be a bit confusing to someone who is new to subnetting. However, the technology today is quite well established, so even this is not much of a problem.

> 有趣的是，与旧的编址方案相比，子网划分的主要缺点更多在于人们对其工作原理的理解门槛，而非技术本身。在子网环境中处理编址和路由需要投入更多精力，管理员也必须学会如何将网络细分为子网并合理分配地址。对于初次接触子网划分的人来说，这可能会显得有些令人困惑。不过，如今这项技术已经相当成熟，因此就连这一点也算不上什么大问题了。

## IP Subnetting: Three-Level Hierarchical IP Subnet Addressing / IP 子网划分：三级层次化 IP 子网编址

As I mentioned earlier, subnetting adds an additional level to the hierarchy of structures used in IP addressing. To support this, IP addresses must be broken into three elements instead of two. This is done by leaving the network ID alone and dividing the host ID into a subnet ID and host ID. These subnet ID bits are used to identify each subnet within the network. Hosts are assigned to the subnets in whatever manner makes the most sense for that network.

> 正如前面提到的，子网划分为 IP 编址所用的层次结构增加了一级。为了支持这一机制，IP 地址必须拆分为三个部分而非两个。具体做法是保持网络 ID 不变，将原来的主机 ID 拆分为子网 ID 和新的主机 ID。这些子网 ID 位用于标识网络中的各个子网，而主机则按照最适合该网络的方式被分配到各个子网中。

Interestingly, the earlier analogy to telephone numbers still holds in the world of subnetting and shows how subnetting changes the way IP addresses are interpreted. For example, a phone number like (401) 555-7777 has an area code (401) and a local number (555-7777). The local number, however, can itself be broken down into two parts: the exchange (555) and the local extension (7777). This means phone numbers really are comprised of three hierarchical components, just as IP addresses are in subnetting.

> 有趣的是，前面用电话号码作的类比在子网划分领域依然适用，并能直观地展示子网划分如何改变 IP 地址的解析方式。例如，电话号码 (401) 555-7777 包含区号（401）和本地号码（555-7777）。但本地号码本身还可以进一步拆分为两部分：局号（555）和本地分机号（7777）。这意味着电话号码实际上由三个层次化部分组成，正如子网划分中的 IP 地址一样。

Of course, the number of bits in an IP address is fixed at 32. This means that in splitting the host ID into subnet ID and host ID, you reduce the size of the host ID portion of the address. In essence, you are stealing bits from the host ID to use for the subnet ID. Class A networks have 24 bits to split between the subnet ID and host ID; Class B networks have 16; and Class C networks have only 8.

> 当然，IP 地址的总位数固定为 32 位。这意味着在将主机 ID 拆分为子网 ID 和主机 ID 时，地址中主机 ID 部分的位数会相应减少。从本质上讲，你是从主机 ID 中“借用”若干位来充当子网 ID。A 类网络有 24 位可在子网 ID 和主机 ID 之间分配，B 类网络有 16 位，而 C 类网络只有 8 位。

> **[Key Concept / 核心概念]**
>
> A classful network is subnetted by dividing its host ID portion, leaving some of the bits for the host ID while allocating others to a new subnet ID. These bits are then used to identify individual subnets within the network, into which hosts are assigned.
>
> 对分类网络进行子网划分的方法是拆分其主机 ID 部分：保留一部分位继续作为主机 ID，同时将另一部分位分配给新的子网 ID。随后，这些子网 ID 位用于标识网络中的各个子网，并将主机分配到这些子网中。

Now remember that when we looked at the sizes of each of the main classes in the previous chapter, we saw that, for each class, the number of networks and the number of hosts per network are a function of how many bits we use for each. The same applies to the splitting of the host ID. Since we are dealing with binary numbers, the number of subnets is two to the power of the size of the subnet ID field. Similarly, the number of hosts per subnet is two to the power of the size of the host ID field (less two for excluded special cases).

> 回想上一章中我们在分析各主要地址类的规模时看到：对于每个地址类，网络数量和每个网络的主机数量都取决于各自占用的位数。这一规律同样适用于主机 ID 的拆分。由于我们使用的是二进制数，子网数量等于 2 的“子网 ID 字段位数”次方；同理，每个子网的主机数量等于 2 的“主机 ID 字段位数”次方（再减去需要排除的 2 个特殊地址）。

Let's take a brief example to see how this works. Imagine that you start with Class B network 154.71.0.0, with 16 bits for the network ID (154.71) and 16 are for the host ID. In regular classful addressing, there are no subnets and 65,534 hosts total. To subnet this network, you can decide to split those 16 bits however you feel best suits the needs of the network: 1 bit for the subnet ID and 15 for the host ID, or 2 and 14, 3 and 13, and so on. Most any combination will work, as long as the total is 16; I've used 5 and 11 in the example shown in Figure 18-1. The more bits you steal from the host ID for the subnet ID, the more subnets you can have, but the fewer hosts you can have for each subnet.

> 我们通过一个简短的例子来看看它是如何运作的。假设你从一个 B 类网络 154.71.0.0 开始，其中 16 位用于网络 ID（154.71），16 位用于主机 ID。在常规分类编址中，没有子网，总计可容纳 65,534 台主机。要对该网络进行子网划分，你可以按照最符合网络需求的方式拆分这 16 位：1 位用于子网 ID、15 位用于主机 ID，或者 2 位与 14 位、3 位与 13 位，依此类推。只要总和为 16，几乎任何组合都是可行的；在图 18-1 所示的示例中，我采用了 5 位和 11 位的划分。你从主机 ID 中借给子网 ID 的位数越多，能够拥有的子网就越多，但每个子网能容纳的主机也就越少。

![Figure 18-1: Subnetting a Class B network / 图 18-1：对 B 类网络进行子网划分](images/fig_18_1.png)

Figure 18-1: Subnetting Class B network. We begin with the Class B network 154.71.0.0, which has 16 bits in its host ID block. We then subnet this network by dividing the host ID into a subnet ID and host ID. In this case, 5 bits have been allocated to the subnet ID, leaving 11 bits for the host ID.

> 图 18-1：对 B 类网络进行子网划分。我们从 B 类网络 154.71.0.0 出发，其主机 ID 区块包含 16 位。随后通过将主机 ID 拆分为子网 ID 和主机 ID 来对该网络进行子网划分。在此示例中，5 位分配给了子网 ID，剩下 11 位留给主机 ID。

Choosing how to split the host ID into subnet and host bits is one of the most important design considerations in setting up a subnetted IP network. The number of subnets is generally determined based on the number of physical subnetworks in the overall organizational network, and the number of hosts per subnetwork must not exceed the maximum allowed for the particular subnetting choice you make. Choosing how to divide the original host ID bits into subnet ID bits and host ID bits is sometimes called custom subnetting and is described in more detail later in this chapter.

> 选择如何将主机 ID 拆分为子网位和主机位，是搭建子网化 IP 网络时最重要的设计考量之一。子网数量通常取决于组织整体网络中的物理子网络数量，而每个子网络中的主机数量不得超过所选子网划分方案允许的最大值。决定如何将原始主机 ID 位划分为子网 ID 位和主机 ID 位的过程有时称为自定义子网划分（custom subnetting），本章稍后将对此作更详细的介绍。

## IP Subnet Masks, Notation, and Subnet Calculations / IP 子网掩码、表示法与子网计算

Subnetting divides an organization's network into a two-level structure of subnets and hosts that is entirely internal and hidden from all other organizations on the Internet. One of the many advantages of this is that each organization gets to make its own choice about how to divide the classful host ID into subnet ID and host ID.

> 子网划分将组织的网络分为子网和主机两级结构，且该结构完全位于内部，对互联网上的所有其他组织均不可见。这样做带来的众多优势之一，便是每个组织都可以自主决定如何将分类编址中的主机 ID 拆分为子网 ID 和主机 ID。

In a nonsubnetted classful environment, routers use the first octet of the IP address to determine what the class of the address is, and from this they know which bits are the network ID and which are the host ID. When you use subnetting, these routers also need to know how that host ID is divided into subnet ID and host ID. However, this division can be arbitrary for each network. Furthermore, there is no way to tell how many bits belong to each simply by looking at the IP address.

> 在未划分子网的分类编址环境中，路由器通过 IP 地址的第一个八位字节（octet）即可判断该地址的类别，进而得知哪些位是网络 ID、哪些位是主机 ID。而在使用子网划分时，路由器还需要知道原主机 ID 是如何拆分为子网 ID 和主机 ID 的。然而，每个网络的这种划分都可以是任意的，而且仅凭查看 IP 地址本身，根本无法判断两者各自占用了多少位。

In a subnetting environment, the additional information about which bits are for the subnet ID and which are for the host ID must be communicated to devices that interpret IP addresses. This information is given in the form of a 32-bit binary number called a subnet mask. The term mask comes from the binary mathematics concept called bit masking. This is a technique where a special pattern of ones and zeros can be used in combination with boolean functions such as AND and OR to select or clear certain bits in a number. (I explain bit masking in the background section on binary numbers and mathematics, in Chapter 4.)

> 在子网划分环境中，必须将“哪些位属于子网 ID、哪些位属于主机 ID”这一额外信息传达给需要解析 IP 地址的设备。该信息以一个 32 位二进制数的形式提供，称为子网掩码（subnet mask）。“掩码（mask）”一词源于二进制数学中的位掩码（bit masking）概念——这是一种将特定的 1 和 0 组合模式与 AND（与）、OR（或）等布尔函数结合使用，以筛选或清零数字中某些特定位的技术。（我在第 4 章关于二进制数与数学的背景部分中对位掩码做过详细说明。）

### Function of the Subnet Mask / 子网掩码的作用

There's something about subnet masks that seems to set people's hair on end, especially if they aren't that familiar with binary numbers. However, the idea behind them is quite straightforward. The mask is a 32-bit number, just as the IP address is a 32-bit number. Each of the 32 bits in the subnet mask corresponds to the bit in the IP address in the same location in the number. The bits of the mask in any given subnetted network are chosen so that the bits used for either the network ID or subnet ID are ones, while the bits used for the host ID are zeros.

> 子网掩码似乎总让不少人望而生畏，尤其是那些不太熟悉二进制数的人。然而，它背后的思想其实非常直白。子网掩码和 IP 地址一样，都是一个 32 位数字；掩码中的每一位都与 IP 地址中相同位置的位一一对应。在任意给定的子网化网络中，子网掩码的各位被设定为：凡是对应网络 ID 或子网 ID 的位均为 1，而对应主机 ID 的位均为 0。

> **[Key Concept / 核心概念]**
>
> The subnet mask is a 32-bit binary number that accompanies an IP address. It is created so that it has a one bit for each corresponding bit of the IP address that is part of its network ID or subnet ID, and a zero for each bit of the IP address's host ID. The mask thus tells TCP/IP devices which bits in that IP address belong to the network ID and subnet ID, and which are part of the host ID.
>
> 子网掩码是伴随 IP 地址使用的 32 位二进制数。它的构造规则是：IP 地址中属于网络 ID 或子网 ID 的每一位在掩码中对应为 1，属于主机 ID 的每一位在掩码中对应为 0。因此，掩码能够告诉 TCP/IP 设备，该 IP 地址中哪些位属于网络 ID 和子网 ID，哪些位属于主机 ID。

Why bother doing this with a 32-bit binary number? The answer is the magic of boolean logic. You use the subnet mask by applying the boolean AND function between it and the IP address. For each of the 32 "bit pairs" in the IP address and subnet mask, you employ the AND function, the output of which is one only if both bits are one. What this means in practical terms is the following, for each of the 32 bits:

> 为什么要费事用一个 32 位二进制数来做这件事呢？答案在于布尔逻辑的魔力。使用子网掩码时，只需将它与 IP 地址进行按位布尔 AND（与）运算即可。对于 IP 地址和子网掩码中对应的每一对位（共 32 对），执行 AND 运算——只有当两个位都为 1 时，结果才为 1。具体到这 32 位中的每一位，其实际效果如下：

- **Subnet Bit Is a One:** In this case, you are ANDing either a zero or one in the IP address with a one. If the IP address bit is a zero, the result of the AND will be zero; if it is a one, the AND will be one. In other words, where the subnet bit is a one, the IP address is preserved unchanged.

> **掩码位为 1：** 此时是将 IP 地址中的 0 或 1 与 1 做 AND 运算。如果 IP 地址位是 0，AND 结果为 0；如果是 1，AND 结果为 1。换言之，凡是子网掩码位为 1 的地方，IP 地址中对应的位都会原样保留。

- **Subnet Bit Is a Zero:** Here, you are ANDing with a zero, so the result is always zero, regardless of what the IP address is. Thus, when the subnet bit is a zero, the IP address bit is always cleared to zero.

> **掩码位为 0：** 此时是与 0 做 AND 运算，无论 IP 地址位原本是什么，结果恒为 0。因此，当子网掩码位为 0 时，IP 地址中对应的位总是被清零。

Thus, when you use the subnet mask on an IP address, the bits in the network ID and subnet ID are left intact, while the host ID bits are removed. Like a mask that blocks part of your face but lets other parts show, the subnet mask blocks some of the address bits (the host bits) and leaves others alone (the network and subnet bits). A router that performs this function is left with the address of the subnet. Since it knows from the class of the network what part is the network ID, it also knows what subnet the address is on.

> 因此，当你对一个 IP 地址应用子网掩码时，网络 ID 和子网 ID 中的位会完整保留，而主机 ID 中的位会被清除。就像面具遮住脸部的一部分而露出其余部分一样，子网掩码“遮挡”了一部分地址位（主机位），并让另一部分位（网络位和子网位）显露出来。执行该运算后，路由器得到的便是子网地址；由于路由器根据网络类别已经知道哪一部分是网络 ID，因此它也就确切知道了该地址位于哪个子网之中。

> **[Key Concept / 核心概念]**
>
> To use a subnet mask, a device performs a boolean AND operation between each bit of the subnet mask and each corresponding bit of an IP address. The resulting 32-bit number contains only the network ID and subnet ID of the address, with the host ID cleared to zero.
>
> 设备使用子网掩码的方式，是将子网掩码的每一位与 IP 地址中对应的每一位执行布尔 AND 运算。所得的 32 位数字仅保留该地址的网络 ID 和子网 ID，而主机 ID 则全部清零。

### Subnet Mask Notation / 子网掩码表示法

Like IP addresses, subnet masks are always used as a 32-bit binary number by computers. And like IP addresses, using them as 32-bit binary numbers is difficult for humans. Therefore, they are usually converted to dotted decimal notation for convenience, just as IP addresses are.

> 与 IP 地址一样，计算机在内部始终将子网掩码作为 32 位二进制数来处理；同样与 IP 地址一样，直接以 32 位二进制数的形式来阅读和使用掩码对人类而言十分困难。因此，为了方便起见，子网掩码通常也会像 IP 地址一样转换为点分十进制表示法（dotted decimal notation）。

For example, suppose you decide to subnet the Class B network 154.71.0.0 using 5 bits for the subnet ID and 11 bits for the host ID (see Figure 18-2). In this case, the subnet mask will have 16 ones for the network portion (since this is Class B) followed by 5 ones for the subnet ID, and 11 zeros for the host ID. That's `11111111 11111111 11111000 00000000` in binary, with the bits corresponding to the subnet ID highlighted. In dotted decimal, the subnet mask would be `255.255.248.0`.

> 例如，假设你决定对 B 类网络 154.71.0.0 进行子网划分，使用 5 位作为子网 ID，11 位作为主机 ID（见图 18-2）。在这种情况下，子网掩码将包含 16 个 1 表示网络部分（因为这是 B 类网络），紧接着 5 个 1 表示子网 ID，最后是 11 个 0 表示主机 ID。用二进制表示就是 `11111111 11111111 11111000 00000000`（其中对应子网 ID 的位在原文中做了高亮标记）。转换为点分十进制后，该子网掩码即为 `255.255.248.0`。

![Figure 18-2: Determining the subnet mask of a subnetted network / 图 18-2：确定子网化网络的子网掩码](images/fig_18_2.png)

Figure 18-2: Determining the subnet mask of a subnetted network. The Class B network from Figure 18-1 is shown at the top, with 5 bits assigned to the subnet ID and 11 bits left for the host ID. To create the subnet mask, you fill in a 32-bit number with 1 for each network ID and subnet ID bit, and 0 for each host ID bit. You can then convert this to dotted decimal.

> 图 18-2：确定子网化网络的子网掩码。上方展示的是图 18-1 中的 B 类网络，其中 5 位分配给子网 ID，11 位留给主机 ID。要构造子网掩码，只需在一个 32 位数字中将每个网络 ID 位和子网 ID 位填为 1，将每个主机 ID 位填为 0，然后即可将其转换为点分十进制形式。

### Applying the Subnet Mask: An Example / 应用子网掩码：示例

Now, let's see how the subnet mask might be used. Suppose you have a host on this network with an IP of 154.71.150.42 and a router needs to figure out which subnet this address is on. To do so, it performs the masking operation shown in Table 18-1 and Figure 18-3.

> 现在来看看子网掩码具体是如何使用。假设该网络上有一台主机，其 IP 地址为 154.71.150.42，路由器需要弄清楚该地址位于哪个子网。为此，它会执行表 18-1 和图 18-3 所示的掩码运算。

![Table 18-1: Determining the Subnet ID of an IP Address](images/table_18_1.png)

![Figure 18-3: Determining the subnet ID of an IP address through subnet masking / 图 18-3：通过子网掩码运算确定 IP 地址的子网 ID](images/fig_18_3.png)

Figure 18-3: Determining the subnet ID of an IP address through subnet masking. Subnet masking involves performing a boolean AND between each corresponding bit in the subnet mask and the IP address. The subnet mask can be likened to a physical mask; each 1 in it lets the corresponding bit of the IP address show through, while each 0 blocks the corresponding IP address bit. In this way the host ID bits of the address are stripped so the device can determine the subnet to which the address belongs.

> 图 18-3：通过子网掩码运算确定 IP 地址的子网 ID。子网掩码运算就是将子网掩码与 IP 地址中对应的每一位执行布尔 AND 运算。子网掩码可以比作一个物理面具：其中的每一个 1 都让 IP 地址中对应的位透出来，而每一个 0 则挡住对应的 IP 地址位。通过这种方式，地址中的主机 ID 位被剥离，设备便能确定该地址所属的子网。

This result, 154.71.144.0, is the IP address of the subnet to which 154.71.150.42 belongs. There is no need to explicitly differentiate the network ID bits from the subnet ID bits, because you are still using classful addresses. Any router can see that since the first two bits of the address are 10, this is a Class B address. So the network ID is 16 bits, and this means the subnet ID must be bits 17 to 21, counting from the left. Here, the subnet is the portion highlighted earlier: 10010, or subnet 18. (I'll explain this better in the "IP Custom Subnet Masks" section later in this chapter.)

> 这一运算结果 154.71.144.0，就是 154.71.150.42 所属子网的 IP 地址。这里无需显式区分网络 ID 位和子网 ID 位，因为你使用的仍然是分类地址。任何路由器都能看出，由于该地址的前两位是 10，它属于 B 类地址；因此网络 ID 占 16 位，这意味着从左数第 17 位到第 21 位必然是子网 ID。在本例中，子网部分即前文高亮显示的 `10010`，也就是子网 18。（我将在本章稍后的“自定义 IP 子网掩码”一节中对此作更清楚的解释。）

> **[Key Concept / 核心概念]**
>
> The subnet mask is often expressed in dotted decimal notation for convenience, but is used by computers as a binary number and usually must be expressed in binary to understand how the mask works and the number of subnet ID bits it represents.
>
> 为方便起见，子网掩码常以点分十进制表示法书写，但在计算机内部它是作为二进制数使用的；通常也必须将其展开为二进制形式，才能理解掩码的工作原理及其所代表的子网 ID 位数。

### Rationale for Subnet Mask Notation / 子网掩码表示法的由来

In practical terms, the subnet mask actually conveys only a single piece of information: the line between the subnet ID and host ID. Then why bother with a big 32-bit binary number in that case, instead of just specifying the bit number where the division occurs? Instead of carrying the subnet mask of 255.255.248.0 around, why not just divide the IP address after bit 21? Even if devices want to perform a masking operation, couldn't they just create the mask as needed?

> 从实际意义上讲，子网掩码其实只传达了一条信息：子网 ID 与主机 ID 之间的分界线在哪里。既然如此，为什么还要费劲使用一个冗长的 32 位二进制数，而不是直接标明划分发生在第几位呢？与其到处带着 `255.255.248.0` 这样的子网掩码，为什么不直接说明在第 21 位之后划分 IP 地址？即便设备需要执行掩码运算，难道不能在需要时自行生成掩码吗？

That's a very good question. There are two historical reasons: efficiency considerations and support for noncontiguous masks. The subnet mask expression is efficient because it allows routers to perform a quick masking operation to determine the subnet address. (This is not really an issue today given the speed of today's machines.)

> 这是一个非常好的问题。背后有两个历史原因：效率考量以及对非连续掩码（noncontiguous masks）的支持。子网掩码表达方式之所以高效，是因为它允许路由器直接执行快速的掩码运算来确定子网地址。（鉴于当今计算机的运算速度，这一点如今已不再是问题。）

When splitting the bits in the host ID for subnet ID and host ID, RFC 950 specifies that they may be split in more than one place. In the previous example, you could, instead of splitting the 16 bits into 5 bits for subnet ID and 11 for host ID, have done it as 2 bits for the subnet ID, then 4 bits for the host ID, then 3 more bits for the subnet ID, and finally 7 more bits for host ID. This would be represented by the subnet mask pattern `11000011 10000000` for those 16 bits (following the 16 ones for the network ID). Of course, subnetting this way makes assigning addresses extremely confusing. For this reason, while technically legal, noncontiguous subnet masking is not recommended and not done in practice.

> 在将主机 ID 中的位拆分为子网 ID 和主机 ID 时，RFC 950 规定可以在不止一处进行拆分。在前面的例子中，你可以不把这 16 位简单分成 5 位子网 ID 和 11 位主机 ID，而是拆成：先 2 位子网 ID，接着 4 位主机 ID，再 3 位子网 ID，最后 7 位主机 ID。这 16 位对应的子网掩码模式（紧跟在 16 个表示网络 ID 的 1 之后）就是 `11000011 10000000`。当然，以这种方式划分子网会让地址分配变得极其混乱。因此，非连续子网掩码虽然在技术规范上合法，但并不推荐使用，在实际中也无人采用。

Given that noncontiguous masks are not used, and today's computers are faster, the alternative method of expressing masks with just a single number is now often used. Instead of writing "IP address of 154.71.150.42 with subnet mask of 255.255.248.0," you can simply write "154.71.150.42/21." This is sometimes called slash notation or Classless Inter-Domain Routing (CIDR) notation. While this is more commonly used in Variable Length Subnet Masking (VLSM) environments and is the standard for specifying classless addresses under the CIDR addressing scheme (see Chapter 20), it is also sometimes seen in regular subnetting discussions.

> 既然非连续掩码不会被使用，而且如今的计算机速度也快得多，因此现在经常采用仅用一个数字来表示掩码的替代方法。你可以不必写“IP 地址 154.71.150.42，子网掩码 255.255.248.0”，只需简写为“154.71.150.42/21”。这种写法有时称为斜杠表示法（slash notation）或无类域间路由（CIDR）表示法。尽管它更常用于可变长子网掩码（VLSM）环境，并且是 CIDR 编址方案（见第 20 章）下指定无类地址的标准写法，但在常规子网划分的讨论中也时常能见到它。

> **[Note / 注意]**
>
> Since these weird masks were never really used, some resources say that the subnet mask always had to be contiguous, but this is not true—originally, it was legal but advised against. Later, this practice became so out of favor that many hardware devices would not support it. Today, now that classless addressing and CIDR are standard, noncontiguous masks are simply illegal.
>
> 由于这些古怪的掩码从未真正投入实用，有些资料称子网掩码历来都必须是连续的，但这并不准确——最初它其实是合法的，只是不被提倡。后来，这种做法变得如此不受欢迎，以至于许多硬件设备根本不再支持它。而如今，随着无类编址和 CIDR 成为标准，非连续掩码已彻底成为非法用法。

## IP Default Subnet Masks for Address Classes A, B, and C / A、B、C 类地址的默认 IP 子网掩码

In order to better understand how subnets divide a Class A, B, or C network, let's look at how the Class A, B, and C networks are represented in a subnetted environment. This might seem unnecessary if you aren't planning to create subnets, but the fact is, once subnetting became popular, most operating systems, networking hardware, and software assumed that subnetting would be used. Even if you decide not to subnet, you may need to express your unsubnetted network using a subnet mask.

> 为了更好地理解子网是如何划分 A 类、B 类或 C 类网络的，我们先来看看在子网化环境中如何表示 A、B、C 类网络。如果你并不打算创建子网，这听起来似乎多余；但事实是，自子网划分普及以来，大多数操作系统、网络硬件和软件都默认会使用子网划分。即便你决定不划分子网，也往往需要用子网掩码来表示你的未划分子网的网络。

In essence, a nonsubnetted Class A, B, or C network can be considered the default for the more general, custom-subnetted network. You can think of a nonsubnetted network as being the case where you choose to divide the host ID so that exactly zero bits are used for the subnet ID, and all the bits are used for the host ID. This default case is the basis for the more practical subnetting you will examine shortly.

> 从本质上讲，未划分子网的 A 类、B 类或 C 类网络可视为更一般的自定义子网化网络的默认情形。你可以将未划分子网的网络理解为这样一种拆分方式：在拆分主机 ID 时，恰好分配 0 位给子网 ID，并将所有位全部留给主机 ID。这种默认情形正是我们稍后将要探讨的实际子网划分的基础。

As is always the case, the subnet mask for a default, unsubnetted Class A, B, or C network has ones for each bit that is used for the network ID or subnet ID and zeros for the host ID bits. Of course, I just said you aren't subnetting, so there are no subnet ID bits! Thus, the subnet mask for this default case has ones for the network ID portion and zeros for the host ID portion. This is called the default subnet mask for each of the IP address classes.

> 按照一贯的规则，默认的、未划分子网的 A 类、B 类或 C 类网络的子网掩码，在所有网络 ID 或子网 ID 位上均为 1，在所有主机 ID 位上均为 0。当然，前面已经说过你并未划分子网，因此根本没有子网 ID 位！于是，这种默认情形下的子网掩码便是在网络 ID 部分全为 1，在主机 ID 部分全为 0。这就称为各个 IP 地址类的默认子网掩码（default subnet mask）。

Since Class A, B, and C divide the network ID from the host ID on octet boundaries, the subnet mask will always have all ones or all zeros in an octet. Therefore, the default subnet masks will always have 255s or 0s when expressed in decimal notation. Table 18-2 summarizes the default subnet masks for each of the classes. They are also shown graphically in Figure 18-4.

> 由于 A、B、C 类地址都是在八位字节（octet）边界处划分网络 ID 和主机 ID 的，因此子网掩码的每个八位字节要么全为 1，要么全为 0。这样一来，默认子网掩码用十进制表示时必然只包含 255 或 0。表 18-2 汇总了各个地址类的默认子网掩码，图 18-4 也以图形方式对其进行了展示。

![Table 18-2: Default Subnet Masks for Class A, Class B, and Class C Networks](images/table_18_2.png)

![Figure 18-4: Default subnet masks for Class A, Class B, and Class C networks / 图 18-4：A 类、B 类和 C 类网络的默认子网掩码](images/fig_18_4.png)

Figure 18-4: Default subnet masks for Class A, Class B, and Class C networks.

> 图 18-4：A 类、B 类和 C 类网络的默认子网掩码。

Thus, the three default subnet masks are 255.0.0.0 for Class A, 255.255.0.0 for Class B, and 255.255.255.0 for Class C.

> 因此，这三种默认子网掩码分别是：A 类为 `255.0.0.0`，B 类为 `255.255.0.0`，C 类为 `255.255.255.0`。

While all default subnet masks use only 255 and 0, not all subnet masks with 255 and 0 are defaults. There are a small number of custom subnets that divide on octet boundaries as well. These are as follows:

> 虽然所有默认子网掩码都只使用 255 和 0，但并非所有只包含 255 和 0 的子网掩码都是默认掩码。有少数自定义子网同样是在八位字节边界上进行划分的，具体如下：

- **255.255.0.0:** This is the default mask for Class B, but can also be the custom subnet mask for dividing a Class A network using 8 bits for the subnet ID (leaving 16 bits for the host ID).

> **255.255.0.0：** 这是 B 类的默认掩码，但也可以作为自定义子网掩码，用于将 A 类网络按 8 位子网 ID（剩余 16 位为主机 ID）进行划分。

- **255.255.255.0:** This is the default subnet mask for Class C, but can be a custom Class A with 16 bits for the subnet ID or a Class B with 8 bits for the subnet ID.

> **255.255.255.0：** 这是 C 类的默认子网掩码，但也可以用作自定义掩码，表示使用 16 位子网 ID 的 A 类网络，或使用 8 位子网 ID 的 B 类网络。

> **[Key Concept / 核心概念]**
>
> Each of the three IP unicast and broadcast address classes, A, B, and C, has a default subnet mask defined that has a one for each bit of the class's network ID, a zero for each bit of its host ID, and no subnet ID bits. The three default subnet masks are 255.0.0.0 for Class A, 255.255.0.0 for Class B, and 255.255.255.0 for Class C.
>
> A、B、C 这三个 IP 单播和广播地址类各自都定义了一个默认子网掩码：对应所属类别网络 ID 的每一位均为 1，对应主机 ID 的每一位均为 0，且不包含子网 ID 位。这三个默认子网掩码分别为：A 类 `255.0.0.0`、B 类 `255.255.0.0` 和 C 类 `255.255.255.0`。

## IP Custom Subnet Masks / 自定义 IP 子网掩码

A default subnet mask doesn't really represent subnetting because you are assigning zero bits to the subnet ID. To do real subnetting, you must dedicate at least one of the bits of the presubnetted host ID to the subnet ID.

> 默认子网掩码其实并不代表真正的子网划分，因为你给子网 ID 分配了 0 位。要进行真正的子网划分，必须从划分前的主机 ID 中至少拿出 1 位专门用于子网 ID。

Since you can choose the dividing point between subnet ID and host ID to suit the network, this is sometimes called customized subnetting. The subnet mask that you use when creating a customized subnet is, in turn, called a custom subnet mask. The custom subnet mask is used by network hardware to determine how you have decided to divide the subnet ID from the host ID in the network.

> 由于你可以根据网络需求自行选择子网 ID 与主机 ID 之间的分界点，这种做法有时被称为自定义子网划分（customized subnetting）。相应地，创建自定义子网时所用的子网掩码称为自定义子网掩码（custom subnet mask）。网络硬件正是依靠自定义子网掩码来获知你在该网络中如何划分子网 ID 和主机 ID 的。

### Deciding How Many Subnet Bits to Use / 确定使用的子网位数

The key decision in customized subnetting is how many bits to take from the host ID portion of the IP address to put into the subnet ID. You'll recall that the number of subnets possible on the network is two to the power of the number of bits you use to express the subnet ID, and the number of hosts possible per subnet is two to the power of the number of bits left in the host ID (less two, as I explain later in this section).

> 自定义子网划分中最关键的决策，是从 IP 地址的主机 ID 部分借用多少位作为子网 ID。你还记得，网络中可划分的子网数量等于 2 的“子网 ID 位数”次方，而每个子网可容纳的主机数量等于 2 的“剩余主机 ID 位数”次方（再减去 2，原因我将在本节稍后解释）。

Thus, the decision of how many bits to use for each of the subnet ID and host ID represents a fundamental trade-off in subnet addressing:

> 因此，决定子网 ID 和主机 ID 各自占用多少位，体现了子网编址中的一个根本权衡：

- Each bit taken from the host ID for the subnet ID doubles the number of subnets that are possible in the network.

> 每从主机 ID 中借用 1 位给子网 ID，网络中可划分的子网数量就会翻倍。

- Each bit taken from the host ID for the subnet ID (approximately) halves the number of hosts that are possible within each subnet on the network.

> 每从主机 ID 中借用 1 位给子网 ID，网络中每个子网可容纳的主机数量就会（近似）减半。

For example, say you start with a Class B network with the network address 154.71.0.0. Since this is Class B, 16 bits are for the network ID (154.71) and 16 are for the host ID. In the default case, there are no subnets and 65,534 hosts total. To subnet this network, you can use the following:

> 例如，假设你从一个网络地址为 154.71.0.0 的 B 类网络开始。因为它是 B 类网络，所以 16 位用于网络 ID（154.71），16 位用于主机 ID。在默认情况下，没有子网，总计 65,534 台主机。要对该网络进行子网划分，你可以采用以下方案：

- One bit for the subnet ID and 15 bits for the host ID. If you do this, then the total number of subnets is 2¹, or 2. The first subnet is 0, and the second is 1. The number of hosts available for each subnet is 2¹⁵ − 2, or 32,766.

> 1 位用于子网 ID，15 位用于主机 ID。这样做的话，子网总数为 2¹，即 2 个：第一个子网是 0，第二个是 1。每个子网可用的主机数量为 2¹⁵ − 2，即 32,766 台。

- Two bits for the subnet ID and 14 for the host ID. In this case, you double the number of subnets. You now have 2², or 4 subnets: 00, 01, 10, and 11 (subnets 0, 1, 2, and 3). But the number of hosts is now only 2¹⁴ − 2, or 16,382.

> 2 位用于子网 ID，14 位用于主机 ID。此时子网数量翻倍，你现在拥有 2²，即 4 个子网：00、01、10 和 11（子网 0、1、2 和 3）。但每个子网的主机数量现在只有 2¹⁴ − 2，即 16,382 台。

- Any combination of bits that add up to 16 as long as they allow you at least two hosts per subnet: 4 and 12, 5 and 11, and so on.

> 只要能保证每个子网至少容纳两台主机，任何总和为 16 的位数搭配都是可行的：4 位与 12 位、5 位与 11 位，依此类推。

The way you decide to divide the classful host ID into subnet ID and host ID bits is the key design decision in subnetting. You make your choice based on the number of subnets in the network, and also on the maximum number of hosts that need to be assigned to each subnet in the network. For example, if you have 10 total subnets for your Class B network, you need 4 bits to represent this, because 2⁴ is 16 while 2³ is only 8. This leaves 12 bits for the host ID, for a maximum of 4,094 hosts per subnet.

> 如何将分类编址的主机 ID 拆分为子网 ID 位和主机 ID 位，是子网划分的核心设计决策。你的选择取决于网络中的子网数量，以及每个子网所需分配的最大主机数量。例如，如果你的 B 类网络共有 10 个子网，就需要 4 位来表示，因为 2⁴ 等于 16，而 2³ 只有 8。这样还剩下 12 位给主机 ID，每个子网最多可容纳 4,094 台主机。

However, suppose instead that you have 20 subnets. If so, 4 bits for subnet ID won't suffice; you need 5 bits (2⁵ = 32). This means that you now have only 11 bits for the host ID, for a maximum of 2,046 hosts per subnet. (Step 2 of the practical subnetting example in Chapter 19 discusses these decisions in more detail.)

> 不过，假如你拥有 20 个子网，那么 4 位子网 ID 就不够了，你需要 5 位（2⁵ = 32）。这意味着现在只剩下 11 位给主机 ID，每个子网最多可容纳 2,046 台主机。（第 19 章子网划分实操示例的第 2 步对这些决策有更详细的讨论。）

Now if you have 20 subnets and also need a maximum of 3,000 hosts per subnet, you have a problem. You need 5 bits to express 20 different subnets, but you need 12 bits to express the number 3,000 for the host ID. That's 17 bits—too many. What's the solution? You might be able to shuffle your physical networks so that you only have 16. If not, you need a second Class B network.

> 现在，如果你有 20 个子网，同时每个子网最多还需要 3,000 台主机，那就遇到麻烦了。表示 20 个不同子网需要 5 位，而为主机 ID 表示 3,000 台主机需要 12 位，加起来一共需要 17 位——超出了上限。解决办法是什么？你或许可以调整物理网络布局，使子网总数缩减到 16 个；如果不行，就需要再申请第二个 B 类网络。

> **[Key Concept / 核心概念]**
>
> The fundamental trade-off in subnetting is that each addition of a bit to the subnet ID (and thus, subtraction of that bit from the host ID) doubles the number of subnets, and approximately halves the number of hosts in each subnet. Each subtraction of a bit from the subnet ID (and addition of that bit to the host ID) does the opposite.
>
> 子网划分的根本权衡在于：每为子网 ID 增加 1 位（即从主机 ID 减少 1 位），子网数量就会翻倍，而每个子网的主机数量则会近似减半；反之，每从子网 ID 减少 1 位（即为主机 ID 增加 1 位），效果正好相反。

### Determining the Custom Subnet Mask / 确定自定义子网掩码

Once you determine how many bits to devote to the subnet and host IDs, you can determine the subnet mask. You begin with the default subnet mask in binary for the appropriate class of the network. You start with the leftmost zero in that mask and change as many bits to one as you have dedicated to the subnet ID, at which point you can express the subnet mask in dotted decimal form. Figure 18-5 shows how the custom subnet mask can be determined for each of the subnetting options of a Class C network in both binary and decimal.

> 一旦确定了分配给子网 ID 和主机 ID 的位数，就可以求出子网掩码。首先写出该网络对应地址类的二进制默认子网掩码，然后从该掩码最左边的 0 开始，将与子网 ID 位数相等数量的位改为 1，最后即可将该子网掩码转换为点分十进制形式。图 18-5 以二进制和十进制两种形式，展示了 C 类网络各种子网划分选项下自定义子网掩码的确定方法。

Consider the Class C network 200.13.94.0 in Figure 18-5. There are eight bits in the original host ID, which gives you six different subnetting options (you can't use seven or eight bits for the subnet ID, for reasons I will discuss shortly). Suppose you use three of these for the subnet ID, leaving five for the host ID. To determine the custom subnet mask, you start with the Class C default subnet mask:

> 以图 18-5 中的 C 类网络 200.13.94.0 为例。原始主机 ID 中共有 8 位，这为你提供了 6 种不同的子网划分选项（不能将 7 位或 8 位用于子网 ID，原因我很快会讲到）。假设你拿出其中 3 位作为子网 ID，留下 5 位作为主机 ID。为了确定自定义子网掩码，先从 C 类默认子网掩码开始：

```text
11111111 11111111 11111111 00000000
```

You then change the first three zeros to ones, to get the custom subnet mask:

> 接着将前三个 0 改为 1，得到自定义子网掩码：

```text
11111111 11111111 11111111 11100000
```

In dotted decimal format, this is 255.255.255.224.

> 用点分十进制格式表示，就是 `255.255.255.224`。

> **[Note / 注意]**
>
> Once you've made the choice of how to subnet, you determine the custom subnet mask by starting with the default subnet mask for the network and changing each subnet ID bit from a zero to a one.
>
> 一旦选定了子网划分方案，确定自定义子网掩码的方法就是：从该网络的默认子网掩码出发，将每个子网 ID 位由 0 改为 1。

> **[Note / 注意]**
>
> In regular subnetting, the choice of how many bits to use for the subnet ID is fixed for the entire network. You can't have subnets of different sizes—they must all be the same. Thus, the number of hosts in the largest subnet will dictate how many bits you need for the host ID. This means that in the previous case, if you had a strange configuration where 19 subnets had only 100 hosts each but the 20th had 3,000, you would have a problem. If this were the case, you could solve the problem easily by dividing that one oversized subnet into two or more smaller ones. An enhancement to subnetting called Variable Length Subnet Masking (VLSM) was created in large part to remove this restriction. VLSM is described later in the chapter.
>
> 在常规子网划分中，子网 ID 所使用的位数对整个网络而言是固定不变的。你不能拥有不同规模的子网——所有子网的大小必须完全一致。因此，最大子网中的主机数量决定了主机 ID 所需的位数。这意味着在前面那个例子中，如果你遇到一种特殊情况：19 个子网各自只有 100 台主机，唯独第 20 个子网有 3,000 台主机，你就会陷入困境。若真如此，你可以轻松地将那个超大的子网拆分为两个或更多较小的子网来解决问题。而一项名为可变长子网掩码（VLSM）的子网划分增强技术，在很大程度上正是为了消除这一限制而诞生的。本章稍后将介绍 VLSM。

![Figure 18-5: Custom subnet masks for Class C networks / 图 18-5：C 类网络的自定义子网掩码](images/fig_18_5.png)

Figure 18-5: Custom subnet masks for Class C networks. Since there are 8 host ID bits in a Class C network address, there are six different ways that the network can be subnetted. Each corresponds to a different custom subnet mask, which is created by changing the allocated subnet ID bits from zero to one.

> 图 18-5：C 类网络的自定义子网掩码。由于 C 类网络地址中有 8 个主机 ID 位，因此有 6 种不同的子网划分方式。每种方式对应一个不同的自定义子网掩码，通过将分配给子网 ID 的位从 0 改为 1 来生成。

### Subtracting Two from the Number of Hosts per Subnet and (Possibly) Subnets per Network / 每个子网的主机数及（可能）每个网络的子网数减 2 的原因

You've seen how you must subtract two from the number of hosts allowed in each network in regular classful addressing. This is necessary because two host IDs in each subnet have special meanings: the all-zeros host ID (for "this network") and the all-ones host ID (for broadcasts to all hosts on the network). These restrictions apply to each subnet under subnetting, too, which is why you must continue to subtract two from the number of hosts per subnet. (This is also why dividing the eight host ID bits of a Class C network into seven bits for subnet ID and one bit for host ID is meaningless: It leaves 2¹ − 2 = 0 hosts per subnet, which is not particularly useful.)

> 你已经知道，在常规分类编址中，每个网络允许的主机数量必须减去 2。这是因为每个网络中有两个主机 ID 具有特殊含义：全 0 主机 ID（表示“本网络”）和全 1 主机 ID（用于向网络上的所有主机广播）。在子网划分中，这些限制同样适用于每一个子网，因此你仍然必须将每个子网的主机数量减去 2。（这也是为什么将 C 类网络的 8 个主机 ID 位拆分为 7 位子网 ID 和 1 位主机 ID 毫无意义：这样做每个子网只剩下 2¹ − 2 = 0 台主机，根本派不上用场。）

A similar issue occurs with the subnet ID as well. When subnetting was originally defined in RFC 950, the standard specifically excluded the use of the all-zeros and all-ones subnets. This was due to concern that routers might become confused by these cases. A later standard, RFC 1812, "Requirements for IP Version 4 Routers," removed this restriction in 1995. Thus, modern hardware now has no problem with the all-zeros or all-ones subnets, but some very old hardware may still balk at it.

> 子网 ID 也存在类似的问题。当 RFC 950 最初定义子网划分时，该标准明确禁止使用全 0 子网和全 1 子网，因为人们担心路由器可能会被这两种情况搞糊涂。后来的标准 RFC 1812《IP 第 4 版路由器需求》（*Requirements for IP Version 4 Routers*）在 1995 年取消了这一限制。因此，现代硬件处理全 0 或全 1 子网已毫无问题，但某些非常老旧的硬件可能仍然无法支持。

> **[Key Concept / 核心概念]**
>
> The number of hosts allowed in each subnet is the binary power of the number of host ID bits remaining after subnetting, less two. The reduction by two occurs because the all-zeros and all-ones host IDs within each subnet are reserved for two special meaning addresses: to refer to the subnetwork itself and to refer to its local broadcast address. In some implementations, the number of subnets is also reduced by two because the all-zeros and all-ones subnet IDs were originally not allowed to be used.
>
> 每个子网允许的主机数量等于 2 的“子网划分后剩余主机 ID 位数”次方再减去 2。减 2 的原因是每个子网中的全 0 和全 1 主机 ID 被保留用于两种特殊含义的地址：分别指代子网络本身及其本地广播地址。在某些实现中，由于最初不允许使用全 0 和全 1 子网 ID，子网总数也会相应减去 2。

For this reason, you will sometimes see discussions of subnetting that exclude these cases. When that is done, you lose two potential subnets: the all-zeros and all-ones subnets. If you do this, then choosing one bit for subnet ID is no longer valid, as it yields 2¹ − 2 = 0 subnets. You must choose two bits if you need two subnets.

> 正因如此，你有时会看到某些关于子网划分的讨论将这两种情况排除在外。一旦如此处理，你就会损失两个潜在子网：全 0 子网和全 1 子网。在这种情况下，选择 1 位作为子网 ID 就不再有效，因为它只能产生 2¹ − 2 = 0 个子网；如果你需要两个子网，就必须选择 2 位。

> **[Note / 注意]**
>
> In this book, I assume you are dealing with modern hardware and do not exclude the all-zeros and all-ones subnets, but I do try to make explicit note of this fact wherever relevant. Summary tables later in this chapter show the trade-off in subnetting each of Classes A, B, and C, and the subnet mask for each of the choices.
>
> 在本书中，我假设你使用的是现代硬件，因此不排除全 0 和全 1 子网，但凡涉及之处我都会尽量予以明确说明。本章稍后的汇总表将展示 A、B、C 类网络各自进行子网划分时的权衡关系，以及每种选择对应的子网掩码。

## IP Subnet Identifiers, Subnet Addresses, and Host Addresses / IP 子网标识符、子网地址与主机地址

The main advantage that conventional classful addressing without subnets offers over subnets is simplicity. For example, even though there can be problems with managing thousands of devices in a single Class B network, it is simple to assign addresses within the network: They are all lumped together, so any combination of bits can be used within the host ID (except for all-zeros and all-ones).

> 与子网划分相比，不划分子网的传统分类编址的主要优势在于简单。例如，尽管在单个 B 类网络中管理数千台设备可能会带来麻烦，但在该网络内分配地址却很简单：所有设备都归在一起，因此主机 ID 中可以使用任意位组合（全 0 和全 1 除外）。

When you subnet, however, you create a two-level structure within the classful host ID: subnet ID and host ID. This means you must choose IP addresses for devices more carefully. In theory, you are selecting subnets to correspond to the physical networks within the organization, so you want to assign IP addresses in a way that is consistent with the physical network structure.

> 然而，一旦进行子网划分，你就在分类编址的主机 ID 内部建立起了一个两级结构：子网 ID 和主机 ID。这意味着你必须更谨慎地为设备选择 IP 地址。从理论上讲，你所划分的子网对应着组织内部的各个物理网络，因此你希望分配 IP 地址的方式能够与物理网络结构保持一致。

### Subnet Identifiers / 子网标识符

Once you decide how many subnets you will have, you need to identify the subnets and determine their addresses. You begin with the subnet identifier, the subnet ID of any subnets on our network. Subnets are numbered starting with zero and increasing up to one less than the maximum number of subnets, which is a function of how many bits are in the subnet ID. (If the all-zero and all-ones subnet IDs are excluded, as specified in RFC 950, then the first subnet ID is one.)

> 确定子网数量之后，就需要标识这些子网并求出它们的地址。你首先从子网标识符（subnet identifier）入手，即网络中各个子网的子网 ID。子网从 0 开始编号，依次递增至最大子网数减 1，而最大子网数取决于子网 ID 所占的位数。（如果按照 RFC 950 的规定排除了全 0 和全 1 子网 ID，那么第一个子网 ID 就是 1。）

Of course, you may not need all of the subnets that can be defined. For example, if you have 20 subnets, you need five bits for the subnet identifier, which allows a theoretical maximum of 32 subnets. You would use only subnets 0 to 19; 20 through 31 would be reserved for future use. These subnets could be expressed either in decimal form (0, 1, 2 . . . up to 19) or in binary (00000, 00001, 00010, and so on, up to 10011).

> 当然，你可能并不需要使用所有可以定义出来的子网。例如，如果你有 20 个子网，就需要 5 位来表示子网标识符，这在理论上最多可容纳 32 个子网。你只需使用子网 0 到 19，将 20 到 31 留作日后扩展之用。这些子网既可以用十进制表示（0、1、2……直到 19），也可以用二进制表示（00000、00001、00010，依此类推，直到 10011）。

### Subnet Addresses / 子网地址

For each subnet, you can also determine the subnet address. To do this, you start with the IP address for the overall network, which has all zeros in the classful host ID field (8 bits, 16 bits, or 24 bits). You then insert the subnet ID for a particular subnet into the designated subnet bits.

> 对于每个子网，你还可以确定其子网地址（subnet address）。做法是从整个网络的 IP 地址出发——该地址在分类编址的主机 ID 字段（8 位、16 位或 24 位）中全为 0——然后将特定子网的子网 ID 填入指定的子网位中。

For example, to subnet the Class B network 154.71.0.0 shown in Figure 18-2, in which you use five subnet ID bits, you start with the following network IP address, with the subnet ID bits highlighted:

> 例如，要对图 18-2 所示的 B 类网络 154.71.0.0 进行子网划分（使用 5 位子网 ID），先从以下网络 IP 地址开始（其中子网 ID 位在原文中做了高亮标记）：

```text
10011010 01000111 00000000 00000000
```

To find the address of say, subnet 11, you substitute 01011 for these bits, leaving the host ID bits zero, as follows:

> 要找出（比如说）子网 11 的地址，只需将这 5 位替换为 `01011`，同时保持主机 ID 位为 0，如下所示：

```text
10011010 01000111 01011000 00000000
```

You can then convert this from binary form to dotted decimal, resulting in a subnet address of 154.71.88.0.

> 然后将其从二进制形式转换为点分十进制，即可得到子网地址 `154.71.88.0`。

> **[Key Concept / 核心概念]**
>
> The subnet identifier of a subnet is just its subnet ID. The subnet address of a subnet is determined by substituting its subnet ID into the subnet bits of the overall network address.
>
> 子网的子网标识符就是它的子网 ID。子网地址则是通过将该子网的子网 ID 代入整体网络地址中的子网位来确定的。

When you look at subnet addressing, especially when you substitute subnet IDs in sequence, a pattern becomes immediately visible. The first subnet address is always the address of the overall network, because the subnet ID is all zeros. Then you find the second subnet address in decimal form by adding a specific multiple of two to one of the octets. The third address is then found by adding this same number to the second address, and so on.

> 当你观察子网编址——尤其是按顺序依次代入子网 ID 时——一个规律会立刻显现出来：第一个子网地址始终就是整个网络的地址，因为它的子网 ID 全为 0。接着，在某个八位字节上加上一个特定的 2 的幂次倍数，就能得到十进制形式的第二个子网地址；在第二个地址上再加上同一个数，就得到第三个地址，依此类推。

In fact, the decimal value of each subnet address can be expressed as a formula, based on the class of the original network and the number of bits being used for the subnet ID. For example, consider a Class B network with the overall address of `x.y.0.0` (it doesn't matter what `x` and `y` are for these purposes). Now say you are using two bits for the subnet ID. You have four subnet addresses here:

> 事实上，根据原始网络的地址类别以及子网 ID 所用的位数，每个子网地址的十进制值都可以用公式表示出来。例如，考虑一个整体地址为 `x.y.0.0` 的 B 类网络（这里 `x` 和 `y` 具体是什么并不重要）。假设你使用 2 位作为子网 ID，那么就会得到以下四个子网地址：

- The address of subnet 0 will be the same as the network address: `x.y.0.0`.

> 子网 0 的地址与网络地址相同：`x.y.0.0`。

- The address of subnet 1 will be found by substituting `01` for the first two bits of the third octet. This yields an address of `x.y.01000000.00000000`, or `x.y.64.0` in straight decimal.

> 将第三个八位字节的前两位替换为 `01`，即可得到子网 1 的地址：`x.y.01000000.00000000`，即十进制的 `x.y.64.0`。

- Subnet 2's address is found by substituting `10` for the subnet ID bits, so it is `x.y.10000000.00000000`, or `x.y.128.0` in straight decimal.

> 将子网 ID 位替换为 `10`，即可得到子网 2 的地址：`x.y.10000000.00000000`，即十进制的 `x.y.128.0`。

- Subnet 3's address will be `x.y.192.0`.

> 子网 3 的地址则为 `x.y.192.0`。

So, the formula in this case for subnet N is `x.y.N*64.0`. If you use five bits for a subnet, the formula is `x.y.N*8.0`. As you saw earlier, the subnet address for subnet 11 in network 154.71.0.0 is 154.71.88.0. I have shown the formulas for all of the combinations of subnet ID and host ID size in the subnetting summary tables (Tables 18-3, 18-4, and 18-5). These formulas can be a real time-saver once you become more familiar with subnetting.

> 因此，在这种情况下，子网 N 的地址公式为 `x.y.N*64.0`。如果使用 5 位子网 ID，公式则是 `x.y.N*8.0`。正如前面所见，网络 154.71.0.0 中子网 11 的子网地址就是 `154.71.88.0`。我在子网划分汇总表（表 18-3、表 18-4 和表 18-5）中列出了所有子网 ID 与主机 ID 位数搭配对应的计算公式。一旦你对子网划分更加熟悉，这些公式将能大大节省你的时间。

### Host Addresses Within Each Subnet / 每个子网内的主机地址

Once you know the subnet address for a particular subnet, you assign IP addresses by plugging in values into the remaining host ID bits. You skip the all-zeros value, so the first host in the subnet has all zeros for the host ID except for a one in the rightmost bit position. Then the next host has all zeros except for "10" at the end (2 in decimal). You can do this all the way up to one less than the all-ones value. Again, you then convert each IP address from binary to decimal.

> 知道了某个特定子网的子网地址后，只需在剩余的主机 ID 位中填入数值，即可分配主机 IP 地址。需要跳过全 0 值，因此子网中的第一台主机的主机 ID 除最右一位为 1 外其余全为 0；下一台主机的主机 ID 除末尾为 `10`（十进制的 2）外其余全为 0。你可以按此方式一直分配到比全 1 小 1 的数值，然后再将每个 IP 地址从二进制转换为十进制。

> **[Note / 注意]**
>
> You can find exactly these details in Chapter 19's coverage of practical subnetting.
>
> 你可以在第 19 章关于子网划分实操的内容中找到这些确切细节。

## IP Subnetting Summary Tables for Class A, Class B, and Class C Networks / A 类、B 类和 C 类网络的子网划分汇总表

Since there are only a few options for how to subnet Class A, Class B, and Class C networks, I list the options for each class in summary Tables 18-3 through 18-5. These tables can help you quickly decide how many bits to use for subnet ID and host ID, and then what the subnet mask is for their selection. They also summarize nicely what I've discussed so far in this chapter.

> 由于对 A 类、B 类和 C 类网络进行子网划分的方案数量有限，我在汇总表 18-3 至表 18-5 中列出了各类网络的全部选项。这些表格可以帮助你快速决定子网 ID 和主机 ID 各自应使用多少位，并查出所选方案对应的子网掩码；它们也很好地总结了本章迄今为止讨论的内容。

Each row of each table shows one possible subnetting option for that class, including the number of bits for each of the subnet ID and host ID, and the number of subnets and hosts based on the number of bits. I then show the subnet mask in binary and decimal form, as well as in CIDR notation (covered in Chapter 20). Finally, I include the formula for calculating the addresses for each subnet under each of the options.

> 每张表的每一行都展示该地址类的一种可行子网划分方案，包括子网 ID 和主机 ID 各自的位数，以及基于这些位数得出的子网数量和主机数量。随后列出了二进制、十进制以及 CIDR 表示法（见第 20 章）形式的子网掩码。最后，还给出了每种方案下用于计算各个子网地址的公式。

A few additional explanatory notes are in order regarding these tables:

> 关于这些表格，还有几点补充说明需要注意：

- The values for the number of subnets per network assume that the all-zeros and all-ones subnets are allowed. If not, you must subtract two from those figures. This also means that the option using only one bit for the subnet ID becomes invalid, and the subnet address formulas no longer work as shown.

> 表中“每个网络的子网数”均假设允许使用全 0 和全 1 子网。若不允许，则必须将这些数值减去 2；这也意味着仅使用 1 位作为子网 ID 的方案将失效，且表中的子网地址公式也不再按所示方式适用。

- The number of hosts per subnet excludes the all-zeros and all-ones cases, so it is two to the power of the number of host ID bits, less two.

> “每个子网的主机数”已经排除了全 0 和全 1 两种情况，即等于 2 的“主机 ID 位数”次方减 2。

- The first row of each table shows the default case where the number of subnet bits is zero, and thus the subnet mask is the default subnet mask for the class.

> 每张表的第一行展示的是默认情况，此时子网位数为 0，因此子网掩码即为该地址类的默认子网掩码。

- In the subnet mask for all options but the default, I have highlighted the portion of the subnet mask corresponding to the subnet ID, for clarity. This has been done for each individual bit of the binary mask, and for each octet in the dotted decimal representation of the mask where part of the subnet ID is found.

> 为了清晰起见，在除默认选项外的所有方案中，我都在子网掩码里高亮标出了对应于子网 ID 的部分：在二进制掩码中按具体位进行了高亮，在点分十进制掩码中则对包含子网 ID 的每个八位字节进行了高亮。

- In looking at these tables, you will see that not all of the divisions make a great deal of sense in the real world, though you might be surprised. For example, at first glance, it seems silly to think that you might want to assign 14 bits of a Class B host ID to the subnet ID and leave 2 bits for the host ID—what sort of real network has 16,384 subnets with two hosts on each? Yet, some larger Internet service companies may indeed require thousands of tiny subnets when setting up connections between routers or between their core network and their customers.

> 浏览这些表格时你会发现，并非所有划分方式在现实世界中都显得很有意义——不过有些情况可能会让你感到意外。例如，乍一看，把 B 类主机 ID 中的 14 位分配给子网 ID、只留 2 位给主机 ID 似乎很荒唐：现实中哪有网络需要 16,384 个子网、而每个子网只有 2 台主机？然而，一些大型互联网服务提供商在建立路由器之间、或核心网络与客户之间的点对点连接时，确实可能需要数千个这样的微型子网。

- The subnet address formulas in the last column of each table show the address for subnet N (numbering from zero up to one less than the maximum number of subnets). See the end of step 4 in the step-by-step subnetting discussion (Chapter 19) for a full explanation of how these formulas work.

> 每张表最后一列的子网地址公式给出了子网 N（编号从 0 到最大子网数减 1）的地址。有关这些公式工作原理的完整解释，请参阅第 19 章分步子网划分讨论中第 4 步的末尾部分。

![Table 18-3: Subnetting Summary Table for Class A Networks](images/table_18_3.png)

![Table 18-3: Subnetting Summary Table for Class A Networks (continued)](images/table_18_3_cont.png)

![Table 18-4: Subnetting Summary Table for Class B Networks](images/table_18_4.png)

![Table 18-4: Subnetting Summary Table for Class B Networks (continued)](images/table_18_4_cont.png)

![Table 18-5: Subnetting Summary Table for Class C Networks](images/table_18_5.png)

## IP Variable Length Subnet Masking (VLSM) / IP 可变长子网掩码（VLSM）

The main weakness with conventional subnetting is that the subnet ID represents only one additional hierarchical level in how IP addresses are interpreted and used for routing.

> 传统子网划分的主要弱点在于：在 IP 地址的解析和路由使用上，子网 ID 仅仅增加了一个额外的层次。

It may seem greedy to look at subnetting and say, "What, only one additional level?" However, in large networks, the need to divide the entire network into only one level of subnetworks doesn't represent the best use of the IP address block. Furthermore, you have already seen that since the subnet ID is the same length throughout the network, you can have problems if you have subnetworks with very different numbers of hosts on them. The subnet ID must be chosen based on whichever subnet has the greatest number of hosts, even if most of subnets have far fewer. This is inefficient even in small networks, and can result in the need to use extra addressing blocks while wasting many of the addresses in each block.

> 看着子网划分说“什么，才多了一级？”似乎显得有些贪心。然而在大型网络中，被迫将整个网络仅划分为单一层级的子网，并不能实现对 IP 地址块的最佳利用。此外，你前面也已经看到，由于整个网络中的子网 ID 长度必须完全一致，当各个子网上的主机数量悬殊时就会出现问题：即使绝大多数子网的主机数都少得多，子网 ID 的长度也必须迁就主机数最多的那个子网来确定。这种做法即便在小型网络中也是低效的，不仅可能导致必须申请额外的地址块，还会造成每个地址块内大量地址被白白浪费。

For example, consider a relatively small company with a Class C network, 201.45.222.0/24. The administrators have six subnetworks in their network. The first four subnets (S1, S2, S3, and S4) are relatively small, containing only 10 hosts each. However, one of them (S5) is for their production floor and has 50 hosts, and the last (S6) is their development and engineering group, which has 100 hosts. The total number of hosts needed is thus 190.

> 例如，考虑一家规模相对较小的公司，它拥有一个 C 类网络 `201.45.222.0/24`。管理员在其网络中需要划分 6 个子网：前 4 个子网（S1、S2、S3 和 S4）规模较小，每个仅包含 10 台主机；但其中一个子网（S5）用于生产车间，有 50 台主机；最后一个子网（S6）用于研发与工程部门，有 100 台主机。因此，所需的总主机数为 190 台。

Without subnetting, the company has enough hosts in the Class C network to handle them all. However, when they try to subnet, they have a big problem. In order to have six subnets, they need to use three bits for the subnet ID. This leaves only five bits for the host ID, which means every subnet has the identical capacity of 30 hosts, as shown in Figure 18-6. This is enough for the smaller subnets but not enough for the larger ones. The only solution with conventional subnetting, other than shuffling the physical subnets, is to get another Class C block for the two big subnets and use the original for the four small ones. But this is expensive and means wasting hundreds of IP addresses!

> 如果不划分子网，这个 C 类网络的主机容量完全足以容纳所有设备。但当他们尝试划分子网时，就遇到了大麻烦：为了划分出 6 个子网，他们必须使用 3 位作为子网 ID，这样就只剩下 5 位留给主机 ID，意味着每个子网的容量都固定为 30 台主机，如图 18-6 所示。这对较小的子网来说足够了，却无法满足较大的子网。在传统子网划分下，除了重新调整物理子网外，唯一的解决办法就是再申请一个 C 类地址块给两个大子网用，原来的地址块只留给四个小子网用。但这不仅成本高昂，还意味着浪费了数百个 IP 地址！

![Figure 18-6: Class C (/24) network split into eight conventional subnets / 图 18-6：将 C 类（/24）网络划分为八个传统子网](images/fig_18_6.png)

Figure 18-6: Class C (/24) network split into eight conventional subnets. With traditional subnetting, all subnets must be the same size, which creates problems when there are some subnets that are much larger than others. Contrast this with Figure 18-7.

> 图 18-6：将 C 类（/24）网络划分为八个传统子网。在传统子网划分中，所有子网的大小必须完全相同，当某些子网远大于其他子网时，这就会引发问题。请将其与图 18-7 进行对比。

### The Solution: Variable Length Subnet Masking / 解决方案：可变长子网掩码

The solution is an enhancement to the basic subnet addressing scheme called Variable Length Subnet Masking (VLSM). The idea is that you subnet the network and then subnet the subnets just the way you originally subnetted the network. In fact, you can do this multiple times, creating subnets of subnets of subnets, as many times as you need (subject to how many bits you have in the host ID of your address block).

> 解决这一问题的方案，是对基本子网编址机制的一项增强技术，称为可变长子网掩码（Variable Length Subnet Masking，简称 VLSM）。其核心思想是：先对网络划分子网，然后再像最初划分网络那样对子网继续划分子网。实际上，你可以多次重复这一过程，根据需要创建“子网的子网的子网”（只要受限于地址块中主机 ID 所拥有的位数）。

It is possible to choose to apply this multiple-level splitting to only some of the subnets, thereby allowing you to selectively cut the IP address pie so that some of the slices are bigger than others. This means that the company in the previous example could create six subnets to match the needs of its networks, as shown in Figure 18-7.

> 你可以只对其中一部分子网应用这种多级划分，从而有选择地切分这块 IP 地址“蛋糕”，让其中一些切片比另一些更大。这意味着前面例子中的公司可以创建出恰好契合其各部门网络需求的 6 个子网，如图 18-7 所示。

![Figure 18-7: Class C (/24) network split using VLSM / 图 18-7：使用 VLSM 划分 C 类（/24）网络](images/fig_18_7.png)

Figure 18-7: Class C (/24) network split using VLSM. Using VLSM, an organization can divide its IP network multiple times to create subnets that match the size requirements of its physical networks much better. Contrast this with Figure 18-6.

> 图 18-7：使用 VLSM 划分 C 类（/24）网络。借助 VLSM，组织可以对 IP 网络进行多次划分，创建出更贴合其物理网络规模需求的子网。请将其与图 18-6 进行对比。

> **[Key Concept / 核心概念]**
>
> Variable Length Subnet Masking (VLSM) is a technique for which subnetting is performed multiple times in iteration to allow a network to be divided into a hierarchy of subnetworks that vary in size. This allows an organization to better match the size of its subnets to the requirements of its networks.
>
> 可变长子网掩码（VLSM）是一种通过迭代多次执行子网划分的技术，允许将一个网络划分为规模各异的多级子网结构。这使得组织能够更好地使子网规模与实际网络需求相匹配。

### Multiple-Level Subnetting Using VLSM / 使用 VLSM 进行多级子网划分

VLSM subnetting is done the same way as regular subnetting; it just involves extra levels of subnetting hierarchy. To implement it, you first subnet the network into large subnets and then further break down one or more of the subnets as required. You add bits to the subnet mask for each of the sub-subnets and sub-sub-subnets to reflect their smaller size.

> VLSM 子网划分的操作方式与常规子网划分相同，只是引入了更多层级的子网结构。实施时，你先将网络划分为较大的子网，然后根据需要进一步细分其中的一个或多个子网；对于每一个次级子网（sub-subnet）和三级子网（sub-sub-subnet），只需在子网掩码中增加相应的位数，以反映其更小的规模。

In VLSM, the slash notation of classless addressing is commonly used instead of binary subnet masks (it works very much like CIDR), so that's what I will use.

> 在 VLSM 中，通常使用无类编址的斜杠表示法来代替二进制子网掩码（其运作方式与 CIDR 非常相似），因此下面我也将采用这种表示法。

> **[Note / 注意]**
>
> If you're feeling a bit uncomfortable with how subnetting works, consider reading the chapter on practical subnetting (Chapter 19) before proceeding with the VLSM example that follows.
>
> 如果你对子网划分的工作原理仍感到有些生疏，不妨先阅读讲解子网划分实操的第 19 章，再继续看下面的 VLSM 示例。

For example, consider the Class C network, `201.45.222.0/24`. You do three subnettings as follows (see Figure 18-8 for an illustration of the process).

> 例如，考虑 C 类网络 `201.45.222.0/24`。你可以按如下方式进行三次子网划分（该过程的示意图见图 18-8）：

![Figure 18-8: VLSM example / 图 18-8：VLSM 示例](images/fig_18_8.png)

Figure 18-8: VLSM example. This diagram illustrates the example described in the text, of a Class C (/24) network divided using three hierarchical levels. It is first divided into two subnets; one subnet is divided into two sub-subnets; and one sub-subnet is divided into four sub-sub-subnets. The resulting six subnets, shown with thick black borders, have a maximum capacity of 126, 62, 14, 14, 14, and 14 hosts.

> 图 18-8：VLSM 示例。该图演示了正文中描述的例子：将一个 C 类（/24）网络按三级层次结构进行划分。先将其划分为两个子网；其中一个子网再划分为两个次级子网；其中一个次级子网再划分为四个三级子网。最终得到的六个子网（以粗黑边框标出）的最大主机容量分别为 126、62、14、14、14 和 14 台。

- You first do an initial subnetting by using one bit for the subnet ID, leaving you seven bits for the host ID and two subnets: `201.45.222.0/25` and `201.45.222.128/25`. Each of these can have a maximum of 126 hosts. You set aside the first of these for subnet S6 and its 100 hosts.

> 首先进行第一次子网划分：使用 1 位作为子网 ID，剩下 7 位作为主机 ID，从而得到两个子网：`201.45.222.0/25` 和 `201.45.222.128/25`。每个子网最多可容纳 126 台主机。你将第一个子网划拨给 S6 及其 100 台主机。

- You take the second subnet, `201.45.222.128/25`, and subnet it further into two sub-subnets by taking one bit from the seven bits left in the host ID. This gives you the sub-subnets `201.45.222.128/26` and `201.45.222.192/26`, each of which can have 62 hosts. You set aside the first of these for subnet S5 and its 50 hosts.

> 接着取出第二个子网 `201.45.222.128/25`，从剩余的 7 位主机 ID 中再借用 1 位，将其进一步划分为两个次级子网：`201.45.222.128/26` 和 `201.45.222.192/26`，每个最多可容纳 62 台主机。你将第一个次级子网划拨给 S5 及其 50 台主机。

- You take the second sub-subnet, `201.45.222.192/26`, and subnet it further into four sub-sub-subnets. You take two bits from the six that are left in the host ID, which gives you four sub-sub-subnets that each can have a maximum of 14 hosts. These are used for S1, S2, S3, and S4.

> 最后取出第二个次级子网 `201.45.222.192/26`，从剩余的 6 位主机 ID 中借用 2 位，将其进一步划分为四个三级子网，每个三级子网最多可容纳 14 台主机。这四个子网正好分配给 S1、S2、S3 和 S4。

Although I've chosen these numbers so that they work out perfectly, you should get the picture. VLSM greatly improves both the flexibility and the efficiency of subnetting.

> 尽管我刻意挑选了这些数字以便它们恰好严丝合缝，但你应该已经领会其中的要义了。VLSM 极大地提升了子网划分的灵活性和地址利用效率。

> **[Note / 注意]**
>
> In order to use VLSM, routers that support VLSM-capable routing protocols must be employed. VLSM also requires more care in how routing tables are constructed to ensure that there is no ambiguity in how to interpret an address in the network.
>
> 要使用 VLSM，必须部署支持具备 VLSM 能力的路由协议的路由器。同时，VLSM 还要求在构建路由表时更加谨慎，以确保网络中对地址的解析不存在任何歧义。

As I mentioned earlier, VLSM is similar in concept to the way CIDR is performed. The difference between VLSM and CIDR is primarily one of focus. VLSM deals with subnets of a single network in a private organization. CIDR takes the concept you just saw in VLSM to the Internet as a whole by changing how organizational networks are allocated, replacing the single-level classful hierarchy with a multiple-layer hierarchy.

> 正如前面提到的，VLSM 在概念上与 CIDR 的运作方式十分相似，两者的区别主要在于侧重点不同。VLSM 面向的是私有组织内部单一网络的子网划分；而 CIDR 则是将你刚才在 VLSM 中看到的理念推广到整个互联网，通过改变组织网络的分配方式，用多级层次结构取代了单一层级的分类编址体系。

# Chapter 19: IP Subnetting: Practical Subnet Design and Address Determination Example / 第 19 章 IP 子网划分：实用子网设计与地址确定实例

When educators ask students what they consider to be the most confusing aspect in learning about networking, many say that it is IP address subnetting. While subnetting isn’t all that difficult in concept, it can be a bit mind-boggling, in part due to the manipulations of binary numbers required. Many people understand the ideas behind subnetting but find it hard to follow the actual steps required to subnet a network.

> 当教师询问学生学习网络知识时最令人困惑的部分是什么，许多人都会回答是 IP 地址子网划分。虽然子网划分在概念上并不算特别难，但多少有些令人头大，部分原因在于其中涉及二进制数的运算与操作。很多人理解子网划分背后的思想，但在真正动手划分网络时，却很难理顺具体的操作步骤。

For this reason, even though I explained the concepts behind subnetting in detail in the previous chapter, I felt it would be valuable to have another that provides a step-by-step look at how to perform custom subnetting. This chapter divides subnetting into five relatively straightforward stages that cover determining requirements; deciding how many bits to use for the subnet ID and host ID; and then determining important numbers such as the subnet mask, subnet addresses, and host addresses.

> 正因如此，尽管我在上一章已经详细讲解了子网划分的相关概念，我仍然认为有必要再单辟一章，循序渐进地演示如何执行自定义子网划分。本章将子网划分拆分为五个相对直观的阶段，涵盖需求确定、决定为子网 ID 和主机 ID 各分配多少位，以及随后确定子网掩码、子网地址和主机地址等关键数值。

My focus here is on showing the practical “how” of subnetting. The topics work through two examples using a Class B and a Class C sample network to show you how subnetting is done, and I am explicit in showing how everything is calculated. This means the section is a bit number heavy. Also, I try not to duplicate conceptual issues covered in the previous section, though a certain amount of overlap does occur. Overall, if you are not familiar with how subnetting works at all, you will want to read the previous chapter first. I do refer to topics in that chapter where appropriate, especially the summary tables. Incidentally, I only cover conventional subnetting here, not Variable Length Subnet Masking (VLSM).

> 本章的重点在于展示子网划分在实践中的“具体做法”。各小节将通过一个 B 类示例网络和一个 C 类示例网络演示子网划分的全过程，并明确写出每一项数值的计算步骤。这意味着本章会包含较多数字运算。同时，我尽量避免重复上一章已经讨论过的概念性内容，尽管一定程度的重叠在所难免。总的来说，如果你对子网划分的工作原理尚不熟悉，建议先阅读上一章。我会在适当之处引用上一章的主题，尤其是其中的汇总表。顺便说明一下，本章只讨论常规子网划分，不涉及可变长子网掩码（VLSM）。

This section may serve as a useful refresher or summary of subnetting for someone who is already familiar with the basics but just wants to review the steps performed in subnetting. Again, bear in mind that subnetting is based on the older, classful IP addressing scheme, and today’s Internet is classless, using Classless Inter-Domain Routing (CIDR; see Chapter 20).

> 对于已经熟悉基础知识、只想温习子网划分具体步骤的读者而言，本章也是一份实用的复习材料或要点总结。请再次牢记，子网划分建立在较早的有类 IP 编址方案之上，而当今的互联网已经采用无类编址，即无类域间路由（CIDR；参见第 20 章）。

> **[Note / 注]**
>
> If in reading this chapter, you find yourself wanting to do binary-to-decimal conversions or binary math, remember that most versions of Windows (and many other operating systems) have a calculator program that incorporates scientific functions.
>
> 如果在阅读本章时你需要进行二进制与十进制转换或二进制运算，请记住，大多数版本的 Windows（以及许多其他操作系统）都自带包含科学计算功能的计算器程序。

## IP Subnetting Step 1: Analyzing Requirements / IP 子网划分第 1 步：需求分析

When you are building or upgrading a network as a whole, the first step isn’t buying hardware, or figuring out protocols, or even design. It’s requirements analysis, the process of determining what it is the network needs to do. Without this foundation, you risk implementing a network that may perfectly match your design, but not meet the needs of your organization. The same rule applies to subnetting as well. Before you look at the gory details of host addresses and subnet masks, you must decide how to subnet the network. To do that, you must understand the requirements of the network.

> 在整体建设或升级一个网络时，第一步并不是采购硬件、研究协议，甚至也不是着手设计，而是需求分析——即明确网络究竟需要完成什么任务的过程。如果没有打好这一基础，你最终部署出的网络或许完美符合设计方案，却无法满足组织的实际需求。这一原则同样适用于子网划分。在深究主机地址和子网掩码这些繁琐细节之前，你必须先确定如何划分网络；而要做到这一点，就必须充分理解网络的需求。

Analyzing the requirements of the network for subnetting isn’t difficult, because there are only a few issues that you need to consider. Since requirements analysis is usually done by asking questions, here’s a list of the most important questions in analyzing subnetting requirements:

> 针对子网划分开展网络需求分析并不困难，因为需要考虑的问题并不多。既然需求分析通常是通过提问来完成的，下面列出了分析子网划分需求时最重要的几个问题：

- What class is the IP address block?
  > 该 IP 地址块属于哪一类？
- How many physical subnets are on the network today? (A physical subnet generally refers to a broadcast domain on a LAN—a set of hosts on a physical network bounded by routers.)
  > 当前网络中有多少个物理子网？（物理子网通常指局域网上的一个广播域——即由路由器划定边界的物理网络上的一组主机。）
- Do you anticipate adding any more physical networks in the near future, and if so, how many?
  > 你预计在不久的将来还会增加更多物理网络吗？如果会，预计增加多少个？
- How many hosts do you have in the largest of the subnets today?
  > 当前规模最大的子网中有多少台主机？
- How many hosts do you anticipate having in the largest subnet in the near future?
  > 你预计在不久的将来，规模最大的子网中会有多少台主机？

> **[Key Concept / 核心概念]**
>
> To successfully subnet a network, you must begin by learning what the requirements of the network will be. The most important parameters to determine are the number of subnets required and the maximum number of hosts needed per subnet. Numbers should not be based on just present needs, but also take into account requirements anticipated in the near future.
>
> 要成功划分一个网络的子网，必须首先了解该网络的需求。最需要确定的两个关键参数是：所需的子网数量，以及每个子网所需的最大主机数量。这些数值不应只基于当前需求，还应兼顾近期可预见的增长需求。

The first question is important because everything in subnetting is based around dividing up a Class A, Class B, or Class C network, so you need to know which one you are dealing with. If you are in the process of designing a network from scratch and don’t have a Class A, B, or C block yet, then you will determine which one you need based on the approximate size of the organization.

> 第一个问题至关重要，因为子网划分中的一切操作都围绕着对 A 类、B 类或 C 类网络进行切分，因此你必须明确自己处理的是哪一类网络。如果你正在从零开始设计网络，尚未获得 A 类、B 类或 C 类地址块，那么就需要根据组织的大致规模来确定自己需要哪一类地址块。

After that, you need to determine two key numbers: how many physical subnets you have and the maximum number of hosts per subnet. You need to know these not only for the present network, but for the near future as well. The current values for these two numbers represent how the network needs to be designed today. However, designing only for the present is not a good idea.

> 接下来，你需要确定两个核心数字：物理子网的数量，以及每个子网的最大主机数。你不仅需要掌握当前网络的这两个数值，还需要预估近期未来的情况。当前的数值代表了网络今天的设计需求，但仅仅面向当下进行设计并不是一个好主意。

Suppose you have exactly four subnetworks in the network now. In theory, you could use only two bits for the subnet ID, since 2² equals 4. However, if the company were growing rapidly, this would be a poor choice. When you needed to add a fifth subnet, you would have a problem!

> 假设你的网络目前恰好有四个子网。从理论上讲，你只需用 2 位作为子网 ID，因为 2² 等于 4。然而，如果公司正处于快速发展阶段，这就会是一个糟糕的选择——一旦需要新增第五个子网，你就会陷入困境！

Similarly, consider the growth in the number of hosts in a subnet. If the current largest subnet has 60 hosts, you don’t want six bits for the host ID, because that limits you to 62 hosts. You can divide large subnets into smaller ones, but this may just mean unnecessary additional work.

> 同样地，也要考虑单个子网内主机数量的增长。如果当前最大的子网已有 60 台主机，你就不应该只为主机 ID 分配 6 位，因为那会把上限卡在 62 台主机。虽然事后也可以把大子网拆分成更小的子网，但这往往只是平添不必要的额外工作量。

So what is the “near future?” The term is necessarily vague, because it depends on how far into the future the organization wants to look. On the one hand, planning for several years’ growth can make sense, if you have enough IP addresses to do it. On the other, you don’t want to plan too far out, since changes in the short term may cause you to completely redesign your network anyway.

> 那么，究竟什么才算“不久的将来”呢？这个说法本身就必然带有一定的模糊性，因为它取决于组织希望向前看多远。一方面，如果你手头有充足的 IP 地址，提前规划数年的增长是合理的；另一方面，你也不必把规划做得过于长远，因为短期内的业务变化无论如何都可能迫使你重新设计整个网络。

## IP Subnetting Step 2: Partitioning Network Address Host Bits / IP 子网划分第 2 步：划分网络地址的主机位

After you complete the brief requirements analysis, you should know the two critical parameters that you must have in order to subnet the network: the number of subnets required for the network and the maximum number of hosts per subnetwork. In using these figures to design the subnetted network, you will be faced with the key design decision in subnetting: how to divide the 8, 16, or 24 bits in the classful host ID into the subnet ID and host ID.

> 完成简短的需求分析后，你就应当掌握了划分子网所必需的两个关键参数：网络所需的子网数量，以及每个子网的最大主机数量。在运用这两个数字设计子网化网络时，你将面临子网划分中最核心的设计决策：如何将有类地址中原本的 8 位、16 位或 24 位主机 ID 划分为子网 ID 和新的主机 ID。

Put another way, you need to decide how many bits to steal from the host ID to use for the subnet ID. As I explained in the section on custom subnet masks in the previous chapter, the fundamental trade-off in choosing this number is as follows:

> 换句话说，你需要决定从主机 ID 中“借用”多少位来充当子网 ID。正如我在上一章关于自定义子网掩码一节中所解释的，选择这一位数时的根本权衡如下：

- Each bit taken from the host ID for the subnet ID doubles the number of subnets that are possible in the network.
  > 每从主机 ID 中借用 1 位用于子网 ID，网络中可容纳的子网数量就会翻倍。
- Each bit taken from the host ID for the subnet ID (approximately) halves the number of hosts that are possible within each subnet on the network.
  > 每从主机 ID 中借用 1 位用于子网 ID，网络中每个子网可容纳的主机数量就会（大约）减半。

There are six possible ways this decision can be made for a Class C network, as illustrated in Figure 19-1.

> 对于 C 类网络而言，这一决策共有六种可行方案，如图 19-1 所示。

![Figure 19-1: Subnetting design trade-off for Class C networks / 图 19-1：C 类网络的子网划分设计权衡](images/fig_19_1.png)

Figure 19-1: Subnetting design trade-off for Class C networks This drawing shows the options for subnetting a Class C network. As you increase the number of bits for the host ID, you increase the number of subnets, but decrease the size of each.

> 图 19-1：C 类网络的子网划分设计权衡。该图展示了对 C 类网络进行子网划分的各种方案。随着分配给子网 ID 的位数增加（译注：原文此处写作 host ID，实指从主机位中借用于子网 ID 的位数），子网数量随之增加，但每个子网的规模则相应缩小。

The relationship between the bits and the number of subnets and hosts is as follows:

> 位数与子网数量、主机数量之间的关系如下：

- The number of subnets allowed in the network is two to the power of the number of subnet ID bits.
  > 网络中允许的子网数量等于 2 的“子网 ID 位数”次方。
- The number of hosts allowed per subnet is two to the power of the number of host ID bits, less two.
  > 每个子网允许的主机数量等于 2 的“主机 ID 位数”次方再减 2。

You subtract two from the number of hosts in each subnet to exclude the special meaning cases where the host ID is all zeros or all ones. As I explained in the previous chapter, this exclusion was originally also applied to the subnet ID, but is no longer in newer systems.

> 之所以要从每个子网的主机数中减 2，是为了排除主机 ID 全为 0 或全为 1 这两种具有特殊含义的情况。正如我在上一章所说明的，这一排除规则最初也适用于子网 ID，但在较新的系统中已不再沿用。

To choose how many bits to use for the subnet, you could use trial and error. By this, I mean you could try to first calculate the number of subnets and hosts when you use one bit for the subnet ID and leave the rest for the host ID. You could then try with two bits for the subnet ID, and then try with three, and so on. This would be silly, however; it’s time-consuming and makes it hard for you to choose the best option. There’s an easier method: You can use the subnetting summary tables, presented in the previous chapter. They let you look at all the options, and you can usually see immediately the best one for you.

> 要决定为子网分配多少位，你当然可以采用试错法。也就是说，你可以先试算用 1 位作为子网 ID、其余位作为主机 ID 时能得到多少个子网和主机，再试试用 2 位作为子网 ID，接着试 3 位，依此类推。不过这样做未免太笨拙了：既耗时，又不利于挑出最佳方案。其实有一种更简便的方法——直接使用上一章给出的子网划分汇总表。这些表格将所有方案一览无余地呈现出来，你通常一眼就能看出最适合自己的选项。

### Class C Subnetting Design Example / C 类子网划分设计示例

Let’s take an example. Suppose you have a Class C network, base address 211.77.20.0, with a total of seven subnets. The maximum number of hosts per subnet is 25. Looking at the subnetting summary table for Class C (Table 18-5 in Chapter 18), the answer is instantly clear: You need three bits for the subnet ID. Why? This allows you eight subnets and 30 hosts per subnet. If you try to choose two bits, you can’t define enough subnets (only four). As Figure 19-2 shows, if you choose four bits for the subnet ID, then you can have only 14 hosts per subnet.

> 让我们来看一个例子。假设你有一个基地址为 211.77.20.0 的 C 类网络，总共需要 7 个子网，每个子网最多有 25 台主机。查阅 C 类网络的子网划分汇总表（第 18 章的表 18-5），答案立刻一目了然：你需要用 3 位作为子网 ID。原因在于，这样可提供 8 个子网，且每个子网可容纳 30 台主机。如果你只选 2 位，就无法定义足够多的子网（只有 4 个）；而如图 19-2 所示，如果你选 4 位作为子网 ID，每个子网就只能容纳 14 台主机。

![Figure 19-2: Example of Class C subnetting / 图 19-2：C 类子网划分示例](images/fig_19_2.png)

Figure 19-2: Example of Class C subnetting In this particular example, where seven subnets are needed and 25 hosts are needed for the largest subnet, there is only one choice of subnet ID size that meets the requirements. It’s an easy decision!

> 图 19-2：C 类子网划分示例。在这个需要 7 个子网且最大子网需容纳 25 台主机的具体例子中，只有一种子网 ID 长度能够满足需求。这个决定非常容易做出！

### Class B Subnetting Design Example / B 类子网划分设计示例

In some cases, especially with larger networks, you may have multiple choices. Consider, as a more interesting example, the larger Class B network 166.113.0.0, where you have a total of 15 subnets and the largest has 450 hosts. Examining the subnet summary table for Class B (Table 18-4 in Chapter 18) suggests four acceptable options, as shown in Figure 19-3.

> 在某些情况下，尤其是面对规模较大的网络时，你可能会有多个备选方案。来看一个更有意思的例子：一个较大的 B 类网络 166.113.0.0，总共有 15 个子网，其中最大的子网有 450 台主机。查看 B 类网络的子网汇总表（第 18 章的表 18-4）可以发现有四种可行的方案，如图 19-3 所示。

In all four of these options, the number of subnets is equal to 15 or greater, and the number of hosts per subnet is over 450. So which option should you choose? Usually, you want to pick something in the middle. If you use four bits for the subnet ID, this gives you a maximum of only 16 subnets, which limits growth in the number of subnets, since you already have 15. The same applies to the choice of seven bits for the subnet ID, since you already have 450 hosts in one subnet now, and that limits you to 510. Thus, you probably want either five or six bits here. If you expect more growth in the number of hosts in the largest subnet, you should choose five bits; if you expect more growth in the number of subnets, you should choose six bits. If you’re unsure, it’s probably best to assume more growth in the number of hosts per subnet, so here you would choose five bits.

> 在这四种方案中，子网数都大于或等于 15，每个子网的主机数也都超过 450。那么应该选择哪一种呢？通常来说，折中方案最为稳妥。如果用 4 位作为子网 ID，最多只能划分 16 个子网，而你现在已经有 15 个了，这会严重限制子网数量的后续增长。选用 7 位作为子网 ID 也面临同样的问题：你现在单个子网已有 450 台主机，而 7 位子网 ID 会把每个子网的主机上限限制在 510 台。因此，这里更合适的选择是 5 位或 6 位。如果你预计最大子网中的主机数增长更快，就应选择 5 位；如果你预计子网数量增长更快，就应选择 6 位。如果实在拿不准，通常最好假设每个子网的主机数会有更多增长，因此这里可以选用 5 位。

The converse problem may also occur: You may be in a position where there don’t appear to be any options—no rows in the summary table match. For example, if the Class C example had 35 hosts in the largest subnet instead of 25, you would be out of luck, because there is no combination of subnet ID and host ID size that works. The same is true in the Class B example if you had 4,500 hosts in that big subnet instead of 450. In this situation, you would need to divide the large subnet into a smaller one, use more than one IP address block, or upgrade to a larger block.

> 相反的问题也可能出现：你可能发现似乎没有任何方案可行——汇总表中没有任何一行能同时满足要求。例如，在前面的 C 类示例中，如果最大子网有 35 台主机而不是 25 台，那你就无计可施了，因为没有任何子网 ID 与主机 ID 的位数分配组合能够满足条件。同样，在 B 类示例中，如果那个大子网有 4,500 台主机而不是 450 台，也会无解。在这种情况下，你就需要将大子网拆分成较小的子网，或者使用多个 IP 地址块，抑或升级到更大的地址块。

![Figure 19-3: Example of Class B subnetting / 图 19-3：B 类子网划分示例](images/fig_19_3.png)

Figure 19-3: Example of Class B subnetting This Class B network needs at least 15 subnets and must allow up to 450 hosts per subnet. Three subnet ID bits are too few, and eight bits means only 254 hosts per subnet, which is insufficient. This leaves four acceptable options, so you must choose wisely.

> 图 19-3：B 类子网划分示例。这个 B 类网络至少需要 15 个子网，且每个子网必须允许容纳多达 450 台主机。3 位子网 ID 太少，而 8 位子网 ID 则意味着每个子网只有 254 台主机，同样不够用。这留下了四种可行方案，需要你审慎权衡选择。

> **[Key Concept / 核心概念]**
>
> If there is more than one combination of subnet ID and host ID sizes that will meet requirements, try to choose a middle-of-the-road option that best anticipates future growth requirements. If no combination meets the requirements, the requirements have to change!
>
> 如果存在多种能够满足需求的子网 ID 与主机 ID 位数分配组合，应尽量选择一种折中方案，以最大程度兼顾未来的增长需求。如果没有任何组合能满足需求，那么就必须调整需求本身！

## IP Subnetting Step 3: Determining the Custom Subnet Mask / IP 子网划分第 3 步：确定自定义子网掩码

Once you have decided how many bits to use for the subnet ID and how many to leave for the host ID, you can determine the custom subnet mask for the network. Now, don’t go running for cover on me. A lot of people’s eyes glaze over at mention of the subnet mask, but it’s really quite simple to figure out once you have done the homework in making the design decision you did in step 2. In fact, there are two ways of doing this; one is less work than the other, but they’re both quite easy. I was going to call them the hard way and the easy way, but instead, I’ll call them easy and easier.

> 一旦决定了为子网 ID 分配多少位、为主机 ID 保留多少位，你就可以确定该网络的自定义子网掩码了。先别急着打退堂鼓！许多人一听到“子网掩码”就眼神发直，但只要你在第 2 步已经做好了设计决策的功课，算出子网掩码其实非常简单。事实上，有两种方法可以做到这一点：其中一种比另一种更省事，但两者都非常容易。我原本打算把它们叫做“难方法”和“简单方法”，但仔细想想，还是称它们为“简单法”和“更简单法”更贴切。

### Calculating the Custom Subnet Mask / 计算自定义子网掩码

Let’s start with the easy method, in which you calculate the subnet mask in binary form from the information you already have about the network, and then convert the mask to decimal. To refresh your memory and guide the process, remember this: The subnet mask is a 32-bit binary number where a one represents each bit that is part of the network ID or subnet ID, and a zero represents each bit of the host ID.

> 我们先从“简单法”开始：根据你已经掌握的网络信息，先用二进制形式写出子网掩码，再将其转换为十进制。为了唤起你的记忆并指导具体过程，请记住这句话：子网掩码是一个 32 位二进制数，其中 1 代表属于网络 ID 或子网 ID 的每一位，0 代表属于主机 ID 的每一位。

#### Class C Custom Subnet Mask Calculation Example / C 类自定义子网掩码计算示例

Refer back to the Class C example in the previous section (Figure 19-2). Say you decided to use three bits for the subnet ID, leaving five bits for the host ID. Here are the steps you will follow to determine the custom subnet mask for this network (illustrated in Figure 19-4):

> 回顾上一节的 C 类示例（图 19-2）。假设你决定用 3 位作为子网 ID，留下 5 位作为主机 ID。下面列出确定该网络自定义子网掩码的具体步骤（如图 19-4 所示）：

1. **Determine Default Subnet Mask** Each of Classes A, B, and C has a default subnet mask, which is the subnet mask for the network prior to subnetting. It has a one for each network ID bit and a zero for each host ID bit. For Class C, the subnet mask is 255.255.255.0. In binary, this is:

   `11111111 11111111 11111111 00000000`

   > 1. **确定默认子网掩码**：A 类、B 类和 C 类网络各自都有一个默认子网掩码，即网络在划分子网之前的掩码。它在每个网络 ID 位上都是 1，在每个主机 ID 位上都是 0。对于 C 类网络，默认子网掩码是 255.255.255.0，用二进制表示为：`11111111 11111111 11111111 00000000`。

2. **Change Leftmost Zeros to Ones for Subnet Bits** You have decided to use three bits for the subnet ID. The subnet mask must have a one for each of the network ID or subnet ID bits. The network ID bits are already one from the default subnet mask, so, you change the three leftmost zero bits in the default subnet mask from a 0 to 1, as shown in bold here. This results in the following custom subnet mask for the network:

   11111111 11111111 11111111 **111**00000

   > 2. **将最左侧的若干个 0 改为 1 以表示子网位**：你已决定使用 3 位作为子网 ID。子网掩码必须在所有网络 ID 位和子网 ID 位上都为 1。默认子网掩码中的网络 ID 位已经是 1，因此你只需将默认子网掩码最左侧的 3 个 0 改为 1（如上文加粗部分所示），从而得到该网络的自定义子网掩码：11111111 11111111 11111111 **111**00000。

3. **Convert Subnet Mask to Dotted Decimal Notation** You take each of the octets in the subnet mask and convert it to decimal. The result is the custom subnet mask in the form you usually see it: 255.255.255.224.

   > 3. **将子网掩码转换为点分十进制表示法**：将子网掩码中的每个八位组分别转换为十进制，就得到了常见形式的自定义子网掩码：255.255.255.224。

4. **Express Subnet Mask in Slash Notation** Alternatively, you can express the subnet mask in slash notation. This is just a slash followed by the number of ones in the subnet mask. 255.255.255.224 is equivalent to /27.

   > 4. **用斜线记法表示子网掩码**：此外，你也可以用斜线记法来表示子网掩码，即一条斜线后跟子网掩码中 1 的个数。255.255.255.224 等价于 /27。

![Figure 19-4: Determining the custom subnet mask for a Class C network / 图 19-4：确定 C 类网络的自定义子网掩码](images/fig_19_4.png)

Figure 19-4: Determining the custom subnet mask for a Class C network

> 图 19-4：确定 C 类网络的自定义子网掩码。

#### Class B Custom Subnet Mask Calculation Example / B 类自定义子网掩码计算示例

Now let’s do the same example with the Class B network (166.113.0.0) with five bits for the subnet ID (with a bit less narration this time; see Figure 19-5):

> 现在我们对使用 5 位子网 ID 的 B 类网络（166.113.0.0）做同样的计算（这次解说简略一些；参见图 19-5）：

1. **Determine Default Subnet Mask** For Class B, the subnet mask is 255.255.0.0. In binary, this is:

   `11111111 11111111 00000000 00000000`

   > 1. **确定默认子网掩码**：B 类网络的默认子网掩码是 255.255.0.0，二进制形式为：`11111111 11111111 00000000 00000000`。

2. **Change Leftmost Zeros to Ones for Subnet Bits** If you use five bits for the subnet ID, you change the five leftmost zero bits from a 0 to 1, as shown in bold, to give you the binary custom subnet mask, as follows:

   11111111 11111111 **11111**000 00000000

   > 2. **将最左侧的若干个 0 改为 1 以表示子网位**：如果使用 5 位作为子网 ID，则将最左侧的 5 个 0 改为 1（如上文加粗部分所示），得到如下二进制自定义子网掩码：11111111 11111111 **11111**000 00000000。

3. **Convert Subnet Mask to Dotted Decimal Notation** You take each of the octets in the subnet mask and convert it to decimal to give you a custom subnet mask of 255.255.248.0.

   > 3. **将子网掩码转换为点分十进制表示法**：将子网掩码的每个八位组转换为十进制，得到自定义子网掩码 255.255.248.0。

4. **Express Subnet Mask in Slash Notation** You can express the subnet mask 255.255.248.0 as /21, since it is 21 ones followed by 11 zeros. In other words, its prefix length is 21.

   > 4. **用斜线记法表示子网掩码**：由于 255.255.248.0 由 21 个 1 后跟 11 个 0 组成，因此可表示为 /21。换言之，其前缀长度为 21。

![Figure 19-5: Determining the custom subnet mask for a Class B network / 图 19-5：确定 B 类网络的自定义子网掩码](images/fig_19_5.png)

Figure 19-5: Determining the custom subnet mask for a Class B network

> 图 19-5：确定 B 类网络的自定义子网掩码。

### Determining the Custom Subnet Mask Using Subnetting Tables / 使用子网划分汇总表确定自定义子网掩码

Now, what could be easier than that? Well, you could simply refer to the subnetting summary tables, presented in Chapter 18. Find the table for the appropriate class, and then find the row that you selected in the previous step that matches the number of subnet ID bits you want to use. You can see the matching subnet mask right there.

> 还有什么能比这更简单呢？答案是：你只需直接查阅第 18 章给出的子网划分汇总表。找到对应类别的表格，再定位到你在上一步中选定的、与所需子网 ID 位数相对应的那一行，就能直接看到对应的子网掩码。

(Hey, it’s good to know how to do it yourself! You may not always have tables to refer to!)

> （嘿，自己会算总归是有好处的！你可不一定随时都有汇总表可以查！）

## IP Subnetting Step 4: Determining Subnet Identifiers and Subnet Addresses / IP 子网划分第 4 步：确定子网标识符和子网地址

The network ID assigned to the network applies to the entire network. This includes all subnets and all hosts in all subnets. Each subnet, however, needs to be identified with a unique subnet identifier, or subnet ID, so it can be differentiated from the other subnets in the network. This is the purpose of the subnet ID bits that you took from the host ID bits in subnetting. After you have identified each subnet, you need to determine the address of each subnet, so you can use this in assigning hosts specific IP addresses.

> 分配给网络的网络 ID 适用于整个网络，涵盖了其中的所有子网以及所有子网内的全部主机。不过，每个子网还需要一个唯一的子网标识符（即子网 ID），以便与同一网络中的其他子网区分开来。这正是我们在子网划分中从主机 ID 位里借用子网 ID 位的目的。在标识出每个子网之后，你还需要确定每个子网的地址，以便后续据此为主机分配具体的 IP 地址。

This is another step in subnetting that is not really hard to understand or do. The key to understanding how to determine subnet IDs and subnet addresses is to always work in binary form, and then convert to decimal later. You will also look at a shortcut for determining addresses in decimal directly, which is faster but less conceptually simple.

> 这也是子网划分中并不难理解、也不难操作的又一个步骤。理解如何确定子网 ID 和子网地址的关键在于：始终先用二进制形式进行运算，之后再转换为十进制。你稍后还会看到一种直接在十进制下确定地址的快捷方法，它速度更快，但在概念上不如二进制方法直观。

> **[Note / 注]**
>
> I assume in this description that you will be using the all-zeros and all-ones subnet numbers. In the original RFC 950 subnetting system, those two subnets are not used, which changes most of the following calculations. See Chapter 18 for an explanation.
>
> 在以下说明中，我假定你将使用全 0 和全 1 的子网编号。在最初的 RFC 950 子网划分体系中，这两个子网是不可用的，这会改变下文的大多数计算结果。相关说明请参见第 18 章。

You number the subnets starting with 0, and then 1, 2, 3, and so on, up to the highest subnet ID that you need. You determine the subnet IDs and addresses as follows:

> 你可以从 0 开始依次为子网编号，然后是 1、2、3，依此类推，直到你所需的最高子网 ID。确定子网 ID 和子网地址的方法如下：

**Subnet ID** This is just the subnet number, and it can be expressed in either binary or decimal form.

> **子网 ID**：它就是子网的编号，可以用二进制形式表示，也可以用十进制形式表示。

**Subnet Address** This is the address formed by taking the address of the network as a whole and substituting the (binary) subnet ID for the subnet ID bits. You need to do this in binary, but only for the octets where there are subnet ID bits; the ones where there are only network ID bits or only host ID bits are left alone.

> **子网地址**：它是将整个网络的地址中的子网 ID 位替换为（二进制的）子网 ID 后所形成的地址。你需要在二进制下执行这一替换操作，但只需处理包含子网 ID 位的八位组；那些只包含网络 ID 位或只包含主机 ID 位的八位组保持不变即可。

Seem complicated? Let’s go back to the examples, and you’ll see that it really isn’t.

> 听起来有点复杂？让我们回到前面的示例，你很快就会发现其实一点也不难。

### Class C Subnet ID and Address Determination Example / C 类子网 ID 与地址确定示例

You’ll recall the Class C example network, 211.77.20.0. The network address in binary is as follows:

`11010011 01001101 00010100 00000000`

> 你还记得前面那个 C 类示例网络 211.77.20.0。其网络地址的二进制形式如下：`11010011 01001101 00010100 00000000`。

You are subnetting using three bits for the subnet ID, leaving five bits for the host ID. Now let’s see the network address with the subnet bits in bold:

11010011 01001101 00010100 **000**00000

> 这里我们使用 3 位作为子网 ID，留下 5 位作为主机 ID。现在来看看将子网位加粗后的网络地址：11010011 01001101 00010100 **000**00000。

These are the bits that you substitute with the subnet ID for each subnet. Notice that since the first three octets contain network ID bits, and the network ID is the same for every subnet, they never change. You don’t even really need to look at them in binary form, though for clarity, you will do so here.

> 加粗的这几位就是你在计算每个子网时要用子网 ID 去替换的位。请注意，由于前三个八位组包含的是网络 ID 位，而网络 ID 对所有子网都是相同的，因此它们永远不会改变。你其实甚至不需要查看它们的二进制形式，尽管为了清晰起见，这里还是会把它们写出来。

Here’s how you determine the subnet IDs and addresses, again, starting with 0 (see Figure 19-6):

> 下面演示如何从 0 开始依次确定各个子网的 ID 和地址（参见图 19-6）：

**Subnet 0** This has a subnet ID of 0, or 000 in binary. To find the address, you start with the network address in binary and substitute 000 for the subnet ID bits. Well gee, those bits are already all zero! What this means is that the address for subnet 0 is the same as the address for the network as a whole: 211.77.20.0. This is always the case: subnet 0 always has the same address as the network.

> **子网 0**：其子网 ID 为 0，用二进制表示即 000。要找出它的地址，先写出二进制网络地址，再把子网 ID 位替换为 000。瞧，那几位本来就全都是 0！这意味着子网 0 的地址与整个网络的地址完全相同：211.77.20.0。这种情况总是成立：子网 0 的地址永远与网络地址相同。

**Subnet 1** This has a subnet ID of 1 in decimal or 001 in binary. To find the address, you substitute 001 for the subnet ID bits, which yields the following:

11010011 01001101 00010100 **001**00000

Converting to decimal, you get 211.77.20.32.

> **子网 1**：其子网 ID 的十进制为 1，二进制为 001。将子网 ID 位替换为 001，得到：11010011 01001101 00010100 **001**00000。转换为十进制后，即得 211.77.20.32。

**Subnet 2** This has a subnet ID of 2, or 010 in binary. To find its address, you substitute 010 for the subnet ID bits, to give you the following:

11010011 01001101 00010100 **010**00000

Which is 211.77.20.64 in binary.

> **子网 2**：其子网 ID 为 2，二进制为 010。将子网 ID 位替换为 010，得到：11010011 01001101 00010100 **010**00000。转换为十进制即为 211.77.20.64（译注：原文末尾误作 in binary，应为 in decimal）。

**Subnet 3** This has a subnet ID of 011. As you can see, the first three octets of the address are always 211.77.20. The last octet here is 01100000, which is 96 in decimal, so the whole address is 211.77.20.96.

> **子网 3**：其子网 ID 为 011。可以看到，地址的前三个八位组始终是 211.77.20。这里的最后一个八位组是 01100000，换算为十进制是 96，因此完整地址为 211.77.20.96。

Starting to see a pattern here? Yes, the address of any subnet can be found by adding 32 to the last octet of the previous subnet. This pattern occurs for all subnetting choices; the increment depends on how many bits you are using for the subnet ID. Here, the increment is 32, which is 2⁵; 5 is the number of host ID bits left after you took three subnet ID bits.

> 开始看出规律了吗？没错，任意一个子网的地址都可以通过在前一个子网地址的最后一个八位组上加 32 来求得。这种规律适用于所有子网划分方案，而增量大小取决于你为子网 ID 分配了多少位。在这里，增量是 32，也就是 2⁵；其中的 5 正是借走 3 个子网 ID 位之后剩余的主机 ID 位数。

**Subnet 4** This has a subnet ID of 100. Its address is 211.77.20.128.

> **子网 4**：子网 ID 为 100，地址为 211.77.20.128。

**Subnet 5** This has a subnet ID of 101. Its address is 211.77.20.160.

> **子网 5**：子网 ID 为 101，地址为 211.77.20.160。

**Subnet 6** This has a subnet ID of 110. Its address is 211.77.20.192.

> **子网 6**：子网 ID 为 110，地址为 211.77.20.192。

**Subnet 7** This has a subnet ID of 111. Its address is 211.77.20.224.

> **子网 7**：子网 ID 为 111，地址为 211.77.20.224。

![Figure 19-6: Determining subnet addresses for a Class C network / 图 19-6：确定 C 类网络的子网地址](images/fig_19_6.png)

Figure 19-6: Determining subnet addresses for a Class C network This diagram shows each of the eight possible subnets created when you use three bits for the subnet ID in a Class C network. The binary subnet ID is simply substituted for the subnet bits, and the resulting 32-bit number is converted to dotted decimal form.

> 图 19-6：确定 C 类网络的子网地址。该图展示了在 C 类网络中使用 3 位作为子网 ID 时所创建出的全部 8 个可能子网。只需将二进制子网 ID 直接替换到子网位中，再将得到的 32 位数转换为点分十进制形式即可。

> **[Key Concept / 核心概念]**
>
> The subnet addresses in a subnetted network are always evenly spaced numerically, with the spacing depending on the number of subnet ID bits.
>
> 在划分了子网的网络中，各子网地址在数值上总是均匀间隔分布的，间隔大小取决于子网 ID 的位数。

This example needed only seven subnets, 0 through 6. Subnet 7 would be a spare. Notice that the last subnet has the same last octet as the subnet mask for the network? That’s because I substituted 111 for the subnet ID bits, just as in the subnet mask calculation.

> 这个示例实际上只需要 7 个子网，即子网 0 到子网 6，子网 7 将作为备用。你注意到最后一个子网的最后一个八位组与该网络的子网掩码相同吗？这是因为我们把子网 ID 位替换成了 111，与计算子网掩码时的做法如出一辙。

### Class B Subnet ID and Address Determination Example / B 类子网 ID 与地址确定示例

Let’s look at the other example now, Class B network 166.113.0.0. In binary this is as follows:

`10100110 01110001 00000000 00000000`

> 现在再来看另一个示例——B 类网络 166.113.0.0。其二进制形式如下：`10100110 01110001 00000000 00000000`。

You’re using five bits for the subnet ID, leaving 11 host ID bits. The network address with the subnet ID bits highlighted is as follows:

10100110 01110001 **00000**000 00000000

> 这里使用 5 位作为子网 ID，留下 11 位作为主机 ID。将子网 ID 位高亮显示后的网络地址如下：10100110 01110001 **00000**000 00000000。

Here, only the third octet will ever change for the different subnets. The first two will always be 166.113, and the last octet will always be 0. There are 32 possible subnets; I’ll list the first few so you can see the pattern (refer to Figure 19-7 as well):

> 在此例中，不同子网之间只有第三个八位组会发生变化：前两个八位组始终为 166.113，最后一个八位组始终为 0。总共有 32 个可能的子网，下面我只列出前几个，以便你看清其中的规律（同时可参考图 19-7）：

**Subnet 0** This has a subnet ID of 00000. This means the address will be 166.113.0.0, which is the network address, as you would expect.

> **子网 0**：子网 ID 为 00000。这意味着地址将是 166.113.0.0，正如你所预料的，它就是网络地址。

**Subnet 1** This has a subnet ID of 00001. The address becomes

10100110 01110001 **00001**000 00000000

This is 116.113.8.0 in decimal.

> **子网 1**：子网 ID 为 00001，地址变为 10100110 01110001 **00001**000 00000000，转换为十进制为 166.113.8.0（译注：原文此处及下文子网 2、子网 3 均误印为 116.113.x.0，正确应为 166.113.x.0）。

**Subnet 2** This has a subnet ID of 00010, giving an address of 116.113.00010000.0 or 116.113.16.0.

> **子网 2**：子网 ID 为 00010，得到的地址为 166.113.00010000.0，即 166.113.16.0（原文误印为 116.113.16.0）。

**Subnet 3** This has a subnet ID of 00011 and a subnet address of 116.113.24.0.

> **子网 3**：子网 ID 为 00011，子网地址为 166.113.24.0（原文误印为 116.113.24.0）。

![Figure 19-7: Determining subnet addresses for a Class B network / 图 19-7：确定 B 类网络的子网地址](images/fig_19_7.png)

Figure 19-7: Determining subnet addresses for a Class B network This is the same as Figure 19-6, but for a Class B network with five subnet ID bits (I have not shown all 32 subnets, for obvious reasons).

> 图 19-7：确定 B 类网络的子网地址。该图与图 19-6 类似，但针对的是具有 5 位子网 ID 的 B 类网络（出于显而易见的原因，这里并未画出全部 32 个子网）。

Again, the pattern here is obvious: You add eight to the third octet to get successive addresses. The last subnet here is 31, which has a subnet address of 166.113.248.0, which has the same third and fourth octets as the subnet mask of 255.255.248.0.

> 这里的规律同样显而易见：每次在第三个八位组上加 8，即可依次得到后续子网的地址。这里的最后一个子网是子网 31，其子网地址为 166.113.248.0，它的第三个和第四个八位组与子网掩码 255.255.248.0 完全相同。

### Using Subnet Address Formulas to Calculate Subnet Addresses / 使用子网地址公式计算子网地址

Since the subnet addresses form a pattern, and the pattern depends on the number of subnet ID bits, it is possible to express the subnet addresses using a single formula for each subnetting option. I have shown these formulas for each of the Classes A, B, and C in the subnetting summary tables in Chapter 18. The formulas can be used to directly calculate the address of subnet N, where N is numbered from 0 up to one less than the total number of subnets, as I have done earlier.

> 由于子网地址呈现出固定规律，且该规律取决于子网 ID 的位数，因此完全可以为每一种子网划分方案写出一个统一的计算公式。我已经在第 18 章的 A 类、B 类和 C 类子网划分汇总表中列出了这些公式。利用这些公式可以直接算出子网 N 的地址，其中 N 的编号与前文一致，从 0 开始，一直到总子网数减 1。

In these formulas, the network ID bits are shown as x., x.y., or x.y.z. for the three classes. This just means that the subnet addresses have as those octets whatever the numbers are in those octets for the network address. In the examples, x.y would be 166.113 for the Class B network, and x.y.z would be 211.77.20 for the Class C network.

> 在这些公式中，三类网络的网络 ID 位分别用 `x.`、`x.y.` 或 `x.y.z.` 来表示。这仅仅意味着子网地址中对应八位组的数值与原网络地址中的数值保持一致。在我们的示例中，B 类网络的 `x.y` 为 `166.113`，C 类网络的 `x.y.z` 为 `211.77.20`。

When the number of subnet bits is eight or less, the formula is relatively simple, and a calculation is done for only one octet, as a multiplication of N, such as N*4 or N*32. This is usually the case, since the number of subnets is usually less than 256, and it’s the case with both of the examples.

> 当子网位数为 8 位或更少时，公式相对简单，只需对单个八位组做一次关于 N 的乘法运算，例如 `N*4` 或 `N*32`。大多数实际场景都属于这种情况，因为子网数量通常少于 256 个；我们的两个示例也正是如此。

In the Class C network with three subnet ID bits, the formula from the table is x.y.z.N*32. For this network, all subnets are of the form 211.77.20.N*32, with N going from zero to seven. So, subnet 5 is 211.77.20.(5*32), which is 211.77.20.160, as you saw before. Similarly, in the Class B network with five subnet ID bits, the formula is x.y.N*8.0. In this case, x.y is 166.113. Subnet 26 would have the address 166.113.(26*8).0, or 166.113.208.0.

> 在使用 3 位子网 ID 的 C 类网络中，汇总表给出的公式是 `x.y.z.N*32`。因此，该网络的所有子网地址都具有 `211.77.20.N*32` 的形式，其中 N 取值从 0 到 7。于是子网 5 的地址就是 `211.77.20.(5*32)`，即 `211.77.20.160`，与前文结果一致。同样，在使用 5 位子网 ID 的 B 类网络中，公式为 `x.y.N*8.0`，此处 `x.y` 为 `166.113`，那么子网 26 的地址就是 `166.113.(26*8).0`，即 `166.113.208.0`。

This is pretty simple stuff, and it makes the formulas a good shortcut for quickly determining subnet addresses, especially when there are many subnets. They can also be used in a spreadsheet.

> 这套方法非常简单，使得公式成为快速确定子网地址的实用捷径，在子网数量众多时尤其如此。此外，你还可以直接把这些公式放进电子表格里使用。

The only place where using the formulas requires a bit of care is when the number of subnet bits is nine or more. This means that the subnet identifier crosses an octet boundary, and this causes the formula to become more complex.

> 使用公式时唯一需要稍加留心的情形，是子网位数达到 9 位或更多的时候。这意味着子网标识符跨越了八位组的边界，从而使公式变得复杂一些。

When the number of subnet bits is greater than eight, some of the octets are of the form N divided by an integer, such as N/8. This is an integer division, which means divide N by 8, keep the integer part, and drop the fractional part or remainder. Other octets are calculated based on the modulo of N, shown as N%8. This is the exact opposite: It means divide N by 8, drop the integer, and keep the remainder. For example, 33/5 in integer math is 6 (6 with a remainder of 3, drop the remainder, or alternately, 6.6, drop the fraction), and 33%5 is 3 (6 with a remainder of 3, drop the 6, keep the remainder).

> 当子网位数大于 8 时，某些八位组的计算形式会是 N 除以一个整数（例如 `N/8`）。这里指的是整数除法，意思是把 N 除以 8，只保留整数部分，舍弃小数部分或余数。另一些八位组则基于 N 的取模运算（记作 `N%8`）来计算，它恰好相反：把 N 除以 8，舍弃整数商，只保留余数。例如，在整数运算中，`33/5` 等于 6（商 6 余 3，舍去余数；或者写作 6.6 后舍去小数部分），而 `33%5` 等于 3（商 6 余 3，舍去商 6，保留余数）。

Let’s take as an example the Class B network and suppose that for some strange reason you decided to use ten bits for the subnet ID instead of five. In this case, the formula is x.y.N/4.(N%4)*64. Subnet 23 in this case would have the address 166.113.23/4.(23%4)*64. The 23/4 becomes just 5 (the fractional .75 is dropped). 23 modulo 4 is 3, which is multiplied by 64 to get 192. So the subnet address is 166.113.5.192. Subnet 709 would be 116.113.709/4.(709%4)*64, which is 116.113.177.64.

> 仍以前面的 B 类网络为例，假设出于某种奇怪的原因，你决定用 10 位而不是 5 位作为子网 ID。此时公式为 `x.y.N/4.(N%4)*64`。那么子网 23 的地址将是 `166.113.23/4.(23%4)*64`：其中 `23/4` 得 5（舍去小数部分 `.75`），23 对 4 取模得 3，乘以 64 得 192，所以该子网地址为 `166.113.5.192`。而子网 709 的地址则为 `166.113.709/4.(709%4)*64`，即 `166.113.177.64`（译注：原文此处同样误印为 `116.113.177.64`）。

Okay, now for the real fun! If you subnet a Class A address using more than 16 bits for the subnet ID, you are crossing two octet boundaries, and the formulas become very . . . interesting, involving both integer division and modulo. Suppose you were in charge of Class A address 21.0.0.0 and decide to subnet it. However, you sat down to do this after having had a few stiff ones at the office holiday party, so your judgment is a bit impaired. You decide that it would be a great idea to choose 21 bits for the subnet ID, since you like the number 21. This gives you a couple million subnets.

> 好啦，真正好玩的部分来了！如果你对一个 A 类地址进行子网划分，并且为子网 ID 分配了超过 16 位，那么你就会同时跨越两个八位组边界，公式也会变得非常……有意思，同时涉及整数除法和取模运算。假设你负责管理 A 类网络 21.0.0.0 并打算对其进行子网划分。不过，你是在公司假日派对上喝了几杯烈酒之后才坐下来干活的，判断力有点受影响——因为你喜欢 21 这个数字，便觉得选 21 位作为子网 ID 是个绝妙的主意。这样一来，你将得到两百多万个子网。

The formula for subnet addresses in this case is rather long and complicated: x.N/8192.(N/32)%256.(N%32)*8. Yikes. Well, this is a bit involved—so much so that it might be easier to just take a subnet number and do it in binary, the long way. But let’s take an example and see how it works for, say, subnet 987654. The first octet is 21. The second octet is 987654/8192, integer division. This is 120. The third octet is (987654/32)%256. The result of the division is 30864 (you drop the fraction). Then you take 30864%256, which yields a remainder of 144. The fourth octet is (987654%32)*8. This is 6*8 or 48. So subnet address 987654 is 21.120.144.48.

> 此时计算子网地址的公式相当冗长复杂：`x.N/8192.(N/32)%256.(N%32)*8`。天哪！这确实有点绕——绕到甚至不如直接拿着子网编号老老实实用二进制一步步算来得省事。不过我们还是拿一个例子来看看它如何运作，比如子网 987654：第一个八位组是 21；第二个八位组是 `987654/8192`（整数除法），结果为 120；第三个八位组是 `(987654/32)%256`，先做整数除法得 30864（舍去小数部分），再计算 `30864%256`，得余数 144；第四个八位组是 `(987654%32)*8`，即 `6*8 = 48`。因此，子网 987654 的地址就是 `21.120.144.48`。

(Don’t drink and drive. Don’t drink and subnet either.)

> （切勿酒后驾车，也切勿酒后划分子网。）

## IP Subnetting Step 5: Determining Host Addresses for Each Subnet / IP 子网划分第 5 步：确定每个子网的主机地址

Once you know the addresses of each of the subnets in the network, you use these addresses as the basis for assigning IP addresses to the individual hosts in each subnet. You start by associating a subnet base address with each physical network (since at least in theory, the subnets correspond to the physical networks). You then sequentially assign hosts particular IP addresses within the subnet (or in a different manner, if you prefer!).

> 一旦掌握了网络中各个子网的地址，你就可以以此为基础，为每个子网内的具体主机分配 IP 地址。首先，你需要将一个子网基地址与对应的物理网络关联起来（因为至少在理论上，子网与物理网络是一一对应的）；接着，在该子网内按顺序为各台主机分配具体的 IP 地址（当然，如果你愿意，也可以采用其他分配顺序！）。

Determining host addresses is really quite simple once you know the subnet address. All you do is substitute the numbers 1, 2, 3, and so on for the host ID bits in the subnet address. You must do this in binary and then convert the address to decimal form. Again, you can take some shortcuts once the rather obvious pattern of how to assign addresses emerges. You’ll look at those near the end of the chapter.

> 知道了子网地址之后，确定主机地址其实非常简单。你所要做的只是把数字 1、2、3 等依次替换到子网地址的主机 ID 位中。你需要在二进制下完成这一替换，再将结果转换为十进制形式。同样，一旦看出地址分配中相当明显的规律，你也可以使用一些快捷方法；我们将在本章末尾介绍这些技巧。

### Class C Host Address Determination Example / C 类主机地址确定示例

Let’s start with the Class C example again, 211.77.20.0, which you divided into eight subnets using three subnet bits. Here’s how the address appears with the subnet bits shown in bold, and the host ID bits shown in italics:

11010011 01001101 00010100 **000** *00000*

> 我们再次从那个 C 类示例网络 211.77.20.0 说起，此前我们用 3 个子网位将其划分为 8 个子网。下面以加粗表示子网位、斜体表示主机 ID 位，展示该网络地址的二进制形式：11010011 01001101 00010100 **000** *00000*。

The first subnet is subnet 0, which has all zeros for those subnet bits, and thus the same address as the network as a whole: 211.77.20.0. You substitute the numbers 1, 2, 3, and so on for the italicized bits to get the host IDs. (Remember that you don’t start with zero here because for the host ID, the all-zeros and all-ones binary patterns have special meaning.) So it goes like this:

> 第一个子网是子网 0，其子网位全为 0，因此地址与整个网络的地址相同，即 211.77.20.0。将数字 1、2、3 等依次替换到斜体位中，即可得到各个主机 ID。（请记住，这里不能从 0 开始，因为对于主机 ID 而言，全 0 和全 1 的二进制组合都具有特殊含义。）具体过程如下：

The first host address has the number 1 for the host ID, or 00001 in binary. So it is as follows:

11010011 01001101 00010100 **000** *00001*

In decimal, this is 211.77.20.1.

> 第 1 台主机的地址取主机 ID 为 1（二进制为 00001），因此二进制地址为：11010011 01001101 00010100 **000** *00001*，十进制形式为 211.77.20.1。

The second host address has the number 2 for the host ID, or 00010 in binary. Its binary value is as follows:

11010011 01001101 00010100 **000** *00010*

In decimal, this is 211.77.20.2.

> 第 2 台主机的地址取主机 ID 为 2（二进制为 00010），其二进制值为：11010011 01001101 00010100 **000** *00010*，十进制形式为 211.77.20.2。

I’m sure you get the picture already; the third host will be 211.77.20.3, the fourth 211.77.20.4, and so on. There is a maximum of 30 hosts in each subnet, as you saw earlier. So the last host in this subnet will be found by substituting 30 (11110 in binary) for the host ID bits, resulting in a decimal address of 211.77.20.30.

> 相信你已经明白其中的套路了：第 3 台主机是 211.77.20.3，第 4 台是 211.77.20.4，依此类推。正如前面所看到的，每个子网最多可容纳 30 台主机，因此该子网中的最后一台主机地址是将 30（二进制为 11110）代入主机 ID 位后求得的，对应的十进制地址为 211.77.20.30。

You can do the same thing for each of the other subnets; the only thing that changes is the values in the subnet ID bits. Let’s take subnet 6, for example. It has 110 for the subnet bits instead of 000. So its subnet base address is 211.77.20.192, or

11010011 01001101 00010100 **110** *00000*

> 你可以对其他每一个子网执行完全相同的操作，唯一变化的是子网 ID 位上的取值。以子网 6 为例，它的子网位是 110 而不是 000，因此其子网基地址为 211.77.20.192，即：11010011 01001101 00010100 **110** *00000*。

You assign hosts to this subnet by substituting 00001, then 00010, then 00011 for the host ID bits as shown earlier. Let’s take the hosts one at a time:

> 按照前面的方法，依次将 00001、00010、00011 等代入主机 ID 位，即可为该子网分配主机地址。让我们逐一来看：

The first host address is as follows:

11010011 01001101 00010100 **110** *00001*

or 211.77.20.193.

> 第 1 台主机的地址为：11010011 01001101 00010100 **110** *00001*，即 211.77.20.193。

The second host address is

11010011 01001101 00010100 **110** *00010*

or 211.77.20.194.

> 第 2 台主机的地址为：11010011 01001101 00010100 **110** *00010*，即 211.77.20.194。

And so on, all the way up to the last host in the subnet, which is 211.77.20.222. Figure 19-8 shows graphically how subnet and host addresses are calculated for this sample network.

> 依此类推，一直排到该子网的最后一台主机，其地址为 211.77.20.222。图 19-8 以图解形式展示了该示例网络的子网地址和主机地址是如何计算出来的。

One more address you may wish to calculate is the broadcast address for the subnet. This is one of the special cases, as discussed in Chapter 18, found by substituting all ones for the host ID. For subnet 0, this would be 211.77.20.31. For subnet 6, it would be 211.77.20.223. That’s pretty much all there is to it.

> 还有一个地址你可能希望一并算出来，那就是该子网的广播地址。正如第 18 章所讨论的，这是特殊地址之一，通过将主机 ID 位全部替换为 1 即可求得。对于子网 0，广播地址是 211.77.20.31；对于子网 6，广播地址是 211.77.20.223。整个过程大致就是如此。

![Figure 19-8: Determining host addresses for a Class C network / 图 19-8：确定 C 类网络的主机地址](images/fig_19_8.png)

Figure 19-8: Determining host addresses for a Class C network This diagram shows how both subnet addresses and host addresses are determined in a two-step process. The subnet addresses are found by substituting subnet ID values (shown in bold) for the subnet ID bits of the network. Then, for any given subnet address, you can determine a host address by substituting a host number (shown in bold and italicized) for the host ID bits within that subnet. So, for example, host 2 in subnet 6 has 110 for the subnet ID and 00010 for the host ID, resulting in a final octet value of 11000010, or 194.

> 图 19-8：确定 C 类网络的主机地址。该图展示了如何通过两步过程分别确定子网地址和主机地址。首先，将子网 ID 值（加粗显示）代入网络地址的子网 ID 位，求得子网地址；然后，针对任意给定的子网地址，将主机编号（加粗斜体显示）代入该子网的主机 ID 位，即可确定主机地址。例如，子网 6 中的 2 号主机，其子网 ID 为 110，主机 ID 为 00010，组合而成的最后一个八位组值为 11000010，即 194。

### Class B Host Address Determination Example / B 类主机地址确定示例

You can do the same thing for the Class B network, naturally. The address of that network is 166.113.0.0. Now say you want to define the hosts that go in subnet 13. You substitute 13 in binary (01101) for the subnet ID bits to get the following subnet address, which is shown with the subnet ID bits in bold and the host ID bits in italics:

10100110 01110001 **01101** *000 00000000*

> 对于 B 类网络，你自然也可以如法炮制。该网络的地址是 166.113.0.0。假设现在要确定属于子网 13 的主机地址：将 13 的二进制值（01101）代入子网 ID 位，即可得到如下子网地址（子网 ID 位用加粗表示，主机 ID 位用斜体表示）：10100110 01110001 **01101** *000 00000000*。

This is the subnet address 166.113.104.0. Now you have 11 bits of host ID, so you can have a maximum of 2,046 hosts. The first is found by substituting 000 00000001 for the host ID bits, which gives an address of 166.113.104.1. The second host is 166.113.104.2, and so on. The last is found by substituting 111 11111110, which gives an address of 166.113.111.254. Note that since the host ID bits extend over two octets, two octets change as you increment the host ID, unlike the Class C example. The broadcast address is 166.113.111.255.

> 这对应的子网地址是 166.113.104.0。由于现在有 11 位主机 ID，该子网最多可容纳 2,046 台主机。将 `000 00000001` 代入主机 ID 位可得到第 1 台主机的地址 166.113.104.1；第 2 台主机是 166.113.104.2，依此类推。将 `111 11111110` 代入则可得到最后一台主机的地址 166.113.111.254。请注意，由于主机 ID 位跨越了两个八位组，随着主机 ID 不断递增，会有两个八位组同时发生变化，这一点与前面的 C 类示例不同。该子网的广播地址是 166.113.111.255。

> **[Key Concept / 核心概念]**
>
> In a subnetted network, the address of Host H within subnet number S is found by plugging in the binary value of S for the network’s subnet ID bits, and the binary value of H for the subnet’s host ID bits.
>
> 在划分了子网的网络中，编号为 S 的子网内第 H 号主机的地址，可通过将 S 的二进制值填入网络地址的子网 ID 位，并将 H 的二进制值填入该子网的主机 ID 位来求得。

### Shortcuts for Computing Host Addresses / 计算主机地址的快捷方法

As you can see, defining the host IDs is really quite straightforward. If you can substitute bits and convert to decimal, you have all you need to know. You can also see that, as was the case with defining the subnet addresses, there are patterns that you can use in defining host IDs and understanding how they work. These generally define ways for which you can more quickly determine certain host addresses by working directly in decimal instead of bothering with binary substitutions. This is a bit more complex conceptually, so proceed only if you are feeling a bit brave.

> 正如你所看到的，确定主机 ID 其实非常直截了当。只要会替换二进制位并将其转换为十进制，你就已经掌握了所需的全部技能。你也能发现，与确定子网地址时一样，主机 ID 的分配同样存在规律，利用这些规律可以更好地理解其运作方式。这些规律通常提供了一些直接在十进制下更快求出特定主机地址的方法，从而免去了二进制位替换的麻烦。不过它们在概念上稍微复杂一点，所以只有当你觉得自己胆子够大时再继续往下看吧。

The following are some of the shortcuts you can use in determining host IP addresses in a subnet environment:

> 下面列出了在子网环境中确定主机 IP 地址的几种快捷方法：

**First Host Address** The first host address is always the subnet address with the last octet incremented by 1. So in the Class C example, subnet 3’s base address is 211.77.20.96. The first host address in subnet 3 is thus 211.77.20.97.

> **第一个主机地址**：第一个主机地址总是将子网地址的最后一个八位组加 1。因此，在 C 类示例中，子网 3 的基地址是 211.77.20.96，子网 3 的第一个主机地址便是 211.77.20.97。

**Subsequent Host Addresses** After you find the first host address, to get the next one, you just add one to the last octet of the previous address. If this makes the last octet 256 (which can happen only if there are more than eight host ID bits), you “wrap around” this to zero and increment the third octet.

> **后续主机地址**：找到第一个主机地址后，要获取下一个主机地址，只需在前一个地址的最后一个八位组上加 1。如果这样做导致最后一个八位组变成 256（只有在主机 ID 位数超过 8 位时才会发生），就将其“回绕”为 0，并给第三个八位组加 1。

**Directly Calculating Host Addresses** If the number of host ID bits is eight or less, you can find host N’s address by adding N to the last octet’s decimal value. For example, in the Class C example, subnet 3’s base address is 211.77.20.96. Therefore, host 23 in this subnet has an address of 211.77.20.119. If there are more than eight bits in the host ID, this works for only the first 255 hosts, after which you need to wrap around and increase the value of the third octet. Consider again subnet 13 in the Class B example, which has a base address of 166.113.104.0. Host 214 on this subnet has address 166.113.104.0, but host 314 isn’t 166.113.104.314. It is 166.113.105.58 (host 255 is 166.113.104.255, then host 256 is 166.113.105.0, and you count up 58 more (314–256) to get to 314, 166.113.105.58).

> **直接计算主机地址**：如果主机 ID 的位数为 8 位或更少，只需将 N 加到子网基地址最后一个八位组的十进制值上，即可求得第 N 号主机的地址。例如，在 C 类示例中，子网 3 的基地址是 211.77.20.96，因此该子网中第 23 号主机的地址是 211.77.20.119。如果主机 ID 超过 8 位，这种方法只适用于前 255 台主机；超出之后就需要进位回绕，增加第三个八位组的值。再以 B 类示例中的子网 13 为例，其基地址为 166.113.104.0。该子网中第 214 号主机的地址是 166.113.104.214（译注：原文此处误印为 166.113.104.0），但第 314 号主机的地址并不是 166.113.104.314，而是 166.113.105.58（第 255 号主机是 166.113.104.255，接着第 256 号主机是 166.113.105.0，再往上数 58 个，即 314 − 256，便得到第 314 号主机 166.113.105.58）。

**Range of Host Addresses** For a range of hosts for any subnet, the first address is the base address of subnet with last octet incremented by one. The last address is the base address of next subnet after this one, less two in the last octet (which may require changing a 0 in the last octet to 254 and reducing the value of the third octet by 1). For example, consider subnet 17 in the Class B example. Its subnet address is 166.113.136.0. The address of subnet 18 is 166.113.144.0. So the range of hosts for subnet 17 is 166.113.136.1 to 166.113.143.254.

> **主机地址范围**：对于任意子网的主机地址范围，起始地址是该子网基地址的最后一个八位组加 1；结束地址是紧随其后的下一个子网基地址的最后一个八位组减 2（这可能需要将最后一个八位组的 0 借位变为 254，并将第三个八位组的值减 1）。例如，考察 B 类示例中的子网 17：其子网地址为 166.113.136.0，子网 18 的地址为 166.113.144.0，因此子网 17 的主机地址范围是 166.113.136.1 到 166.113.143.254。

**Broadcast Address** The broadcast address for a subnet is always one less than the base address of the subsequent subnet. Or alternatively, one more than the last real host address of the subnet. So for subnet 17 in the Class B example, the broadcast address is 166.113.143.255.

> **广播地址**：子网的广播地址总是比下一个子网的基地址小 1，或者等价地说，比本子网最后一个可用主机地址大 1。因此，在 B 类示例中，子网 17 的广播地址是 166.113.143.255。

Did I just confuse you? Well, remember that these are shortcuts, and sometimes when you take a shortcut, you get lost. Just kidding; it’s really not that hard once you play around with it a bit.

> 我刚才把你绕晕了吗？好吧，记住这些只是捷径，而抄近路有时难免会迷路。开个玩笑啦——只要自己动手练上几次，其实真没那么难。

In closing, remember the following quick summary when working with IP addresses in a subnet environment:

> 最后，在子网环境中处理 IP 地址时，请牢记以下简明要点：

- The network ID is the same for all hosts in all subnets and for all subnets in the network.
  > 网络 ID 对于网络中的所有子网以及所有子网中的全部主机都是相同的。
- The subnet ID is the same for all hosts in each subnet, but it’s unique to each subnet in the network.
  > 子网 ID 对于同一子网内的所有主机都是相同的，但在整个网络中对每个子网是唯一的。
- The host ID is unique within each subnet. Each subnet has the same set of host IDs.
  > 主机 ID 在每个子网内部是唯一的，而每个子网都拥有同一套主机 ID 编号集合。
- Subnetting is fun! (Okay, okay, sorry. . . .)
  > 子网划分很有趣！（好吧，好吧，抱歉……）

# Chapter 20: IP Classless Addressing—Classless Inter-Domain Routing (CIDR)/Supernetting / 第 20 章：IP 无类编址——无类域间路由（CIDR）/超网划分

As the Internet began to grow dramatically, three main problems arose with the original classful addressing scheme described in the previous chapters. These difficulties were addressed partially through subnet addressing, which provides more flexibility for the administrators of individual networks on an Internet. Subnetting, however, doesn’t really tackle the problems in general terms. Some of these issues remain due to the use of classes even with subnets.

随着互联网开始急剧扩张，前几章所述的原始有类编址方案暴露出三个主要问题。子网编址在一定程度上缓解了这些难题，为互联网上各个独立网络的管理员提供了更高的灵活性。然而，子网划分并没有从根本上普遍解决这些问题。即便采用了子网划分，由于地址类依然存在，其中一些问题仍然挥之不去。

While development began on version 6 of the Internet Protocol (IPv6; see Part II-4) and its roomy 128-bit addressing system in the mid-1990s, developers recognized that it would take many years before widespread deployment of IPv6 would be possible. In order to extend the life of IPv4 until the newer version could be completed, it was necessary to take a new approach to addressing IPv4 devices. This new system calls for eliminating the notion of address classes entirely, creating a new classless addressing scheme sometimes called Classless Inter-Domain Routing (CIDR).

尽管互联网协议第 6 版（IPv6，参见第 II-4 部分）及其宽裕的 128 位编址系统在 20 世纪 90 年代中期便已启动研发，但开发者们意识到，要实现 IPv6 的广泛部署还需要许多年的时间。为了在新版本完成之前延长 IPv4 的使用寿命，必须采用一种全新的方式来为 IPv4 设备编址。这一新体系要求彻底取消地址类的概念，从而建立起一种新的无类编址方案，通常称为无类域间路由（CIDR）。

In this chapter, I describe modern classless IP addressing. I begin with an overview of the concepts behind classless addressing and the idea behind supernetting, including why it was created and what its advantages and disadvantages are. I then define CIDR and describe how the system works in more detail, including the notation used for address blocks. I list each of the CIDR address block sizes and show how they relate to the older Class A, B, and C networks. I conclude with a CIDR addressing example that’s similar to the examples in Chapter 19, but this one focuses on CIDR and is a bit more condensed.

本章将介绍现代无类 IP 编址。我首先概述无类编址背后的概念以及超网划分的思想，包括它诞生的原因及其优缺点。接着，我将定义 CIDR 并更详细地阐述该系统的工作原理，包括用于表示地址块的记法。随后，我将列出每一种 CIDR 地址块的大小，并说明它们与旧式 A 类、B 类和 C 类网络之间的对应关系。最后，我将给出一个与第 19 章类似的 CIDR 编址示例，但本例聚焦于 CIDR，且内容更为精炼。

## IP Classless Addressing and Supernetting Overview / IP 无类编址与超网划分概述

Subnet addressing was an important development in the evolution of IP addressing, because it solved some important issues with the conventional, two-level class-based addressing scheme. Subnetting’s contribution to flexibility in IP addressing was to allow each network to have its own two-level hierarchy, thereby giving the administrator of each network the equivalent of an Internet within the Internet.

子网编址是 IP 编址演进过程中的一项重要发展，因为它解决了传统两级有类编址方案中的若干关键问题。子网划分对 IP 编址灵活性的贡献在于，它允许每个网络拥有自己的两级层次结构，从而让每个网络的管理员在互联网内部获得了相当于一个小型互联网的管理能力。

When you looked at the advantages of subnetting in Chapter 18, you saw that subnetting was local within each organization and invisible to other organizations. This is an advantage in that it lets each organization tailor its network without other groups having to worry about the details of how this is done. Unfortunately, this invisibility also represents a key disadvantage of subnetted classful addressing: It cannot correct the fundamental inefficiencies associated with that type of addressing, because organizations are still assigned address blocks based on classes.

在第 18 章探讨子网划分的优势时，你已经看到，子网划分仅在各组织内部局部生效，对其他组织是不可见的。这一点的好处在于，各组织可以按需定制自己的网络，而无需让其他机构操心其具体实现细节。遗憾的是，这种不可见性同时也构成了采用子网划分的有类编址的一大缺陷：它无法纠正这类编址方式固有的低效问题，因为各组织所获得的地址块仍然是基于地址类进行分配的。

### The Main Problem with Classful Addressing / 有类编址的主要问题

A key weakness of the subnetting system is its low granularity. A Class B address block contains a very large number of addresses (65,534), but a Class C block has only a relatively small number (254). There are many thousands of medium-sized organizations that need more than 254 IP addresses, but a small percentage of these needs 65,534 or anything even close to it. (The lack of a good match to a medium-sized organization with 5,000 hosts is illustrated in Figure 17-5 in Chapter 17.) When setting up their networks, these companies and groups would tend to request Class B address blocks and not Class C blocks, because they needed more than 254 hosts, without considering how many of the 65,000-odd addresses they really would use.

子网划分体系的一个主要弱点是粒度过粗。一个 B 类地址块包含数量极为庞大的地址（65,534 个），而一个 C 类地址块仅包含相对较少的地址（254 个）。成千上万的中型组织需要超过 254 个 IP 地址，但其中只有极少数需要多达 65,534 个或接近该数量的地址。（第 17 章中的图 17-5 展示了拥有 5,000 台主机的中型组织无法找到合适地址块的窘境。）在搭建网络时，由于所需主机数超过 254 台，这些企业和机构往往会申请 B 类地址块而非 C 类地址块，而不会去考虑在这六万五千多个地址中自己真正能用上多少。

Due to how the classes of the older system were designed, there are over two million Class C address blocks, but only 16,384 Class B networks. While 16,384 seems like a lot at first glance, there are millions of organizations and corporations around the world. Class B allocations were being consumed at a rapid pace, while the smaller Class C networks were relatively unused.

由于旧体系中地址类的设计方式，C 类地址块超过两百万个，而 B 类网络仅有 16,384 个。乍一看 16,384 似乎并不少，但放眼全球，各类组织和企业却数以百万计。结果便是 B 类地址分配以惊人的速度被消耗殆尽，而较小的 C 类网络却相对闲置。

The folks handing out Internet addresses needed a way to better utilize the address space so that it would not run out before the transition to IPv6. Subnetting didn’t help a great deal with this problem. Why? Because it only works within the classful address blocks. If an organization needing 2,000 IP addresses requested a Class B block, they could use subnetting to more efficiently manage their block. However, subnetting could do nothing about the fact that this organization would never use over 62,000 of the addresses in its block—about 97 percent of their allocated address space.

负责分配互联网地址的机构亟需一种更高效地利用地址空间的方法，以免在过渡到 IPv6 之前地址就已耗尽。子网划分对解决这一问题帮助不大。原因何在？因为它只能在已分配的有类地址块内部发挥作用。如果一个需要 2,000 个 IP 地址的组织申请了一个 B 类地址块，他们确实可以利用子网划分更高效地管理该地址块；但是，该地址块中超过 62,000 个地址——约占其获配地址空间的 97%——永远不会被用到，对此子网划分束手无策。

The only solution to this would be to convince—or at worst case, force—companies to use many smaller Class C blocks instead of wasting the bulk of a Class B assignment. Many organizations resisted this due to the complexity involved, and this caused the other main problem that subnetting didn’t correct: the growth of Internet routing tables. Replacing one Class B network with 10 Class C networks means ten times as many entries for routers to maintain.

唯一的解决办法似乎是说服——在最坏情况下则是强制——企业改用多个较小的 C 类地址块，而不是浪费掉一个 B 类地址块中的绝大部分地址。由于此举带来的复杂性，许多组织对此颇为抵触，而这又引发了子网划分未能解决的另一个主要问题：互联网路由表的膨胀。用 10 个 C 类网络替代 1 个 B 类网络，意味着路由器需要维护十倍数量的路由表项。

### The Solution: Eliminate Address Classes / 解决方案：取消地址类

It was clear that as long as there were only three sizes of networks, the allocation efficiency problem could never be properly rectified. The solution was to get rid of the classes completely, in favor of a classless allocation scheme. This system would solve both of the main problems with classful addressing: inefficient address space use and the exponential growth of routing tables.

显而易见，只要网络规模仍局限于三种固定大小，地址分配效率低下的问题就永远无法得到妥善解决。根本的解决方案是彻底摒弃地址类，转而采用无类分配方案。这一体系能够同时解决有类编址的两大顽疾：地址空间利用率低下以及路由表的指数级增长。

This system was developed in the early 1990s and formalized in 1993 in RFCs 1517, 1518, 1519, and 1520. The technology was called Classless Inter-Domain Routing (CIDR). Despite this name, the scheme deals with both addressing and routing matters, since they are inextricably linked.

该体系于 20 世纪 90 年代初研发完成，并在 1993 年通过 RFC 1517、1518、1519 和 1520 正式标准化。这项技术被称为无类域间路由（CIDR）。尽管名称如此，该方案实际上同时涉及编址与路由两方面的问题，因为二者密不可分。

The idea behind CIDR is to adapt the concept of subnetting a single network to the entire Internet. In essence, classless addressing means that instead of breaking a particular network into subnets, you can aggregate networks into larger “supernets.” CIDR is sometimes called supernetting for this reason: It applies the principles of subnetting to larger networks. It is this aggregation of networks into supernets that allowed CIDR to resolve the problem of growing Internet routing tables.

CIDR 背后的核心思想，是将针对单个网络的子网划分概念推广应用到整个互联网。从本质上讲，无类编址意味着你不再仅仅是把某个特定网络拆分为子网，还可以将多个网络聚合为更大的“超网（supernets）”。正因如此，CIDR 有时也被称为超网划分（supernetting）：它将子网划分的原理应用于更大规模的网络。正是这种将网络聚合为超网的能力，使得 CIDR 得以解决互联网路由表不断膨胀的问题。

Of course, if you are going to apply subnetting concepts to the entire Internet, you need to be able to have subnets of different sizes. After all, that’s one of the primary goals in eliminating the classes. So, more accurately, CIDR is an Internet-wide application of not just regular one-level subnetting, but of Variable Length Subnet Masking (VLSM), introduced in Chapter 18. Just as VLSM allows you split a network as many times as you want to create subnets, sub-subnets, and sub-sub-subnets, CIDR lets you do this with the entire Internet, as many times as needed.

当然，如果要将子网划分的概念应用于整个互联网，就必须能够创建大小各异的子网。毕竟，这正是取消地址类的首要目标之一。因此，更准确地说，CIDR 并不是普通单级子网划分在互联网范围内的应用，而是第 18 章介绍的可变长子网掩码（VLSM）在全互联网范围内的应用。正如 VLSM 允许你根据需要任意多次地拆分网络，以创建子网、子子网乃至更深层次的子网一样，CIDR 允许你在整个互联网范围内按需任意多次地执行这种划分。

> **[Key Concept / 核心概念]** Classless Inter-Domain Routing (CIDR) is a system of IP addressing and routing that solves the many problems of classful addressing by eliminating fixed address classes in favor of a flexible, multiple-level, hierarchical structure of networks of varying sizes.
>
> 无类域间路由（CIDR）是一种 IP 编址与路由体系，它通过取消固定的地址类，代之以一种由大小各异的网络构成的灵活、多级层次化结构，从而解决了有类编址的诸多问题。

### The Many Benefits of Classless Addressing and Routing / 无类编址与路由的诸多优势

CIDR provides numerous advantages over the classful addressing scheme, whether or not subnetting is used:

无论是否配合子网划分使用，CIDR 相比有类编址方案都具有诸多优势：

- **Efficient Address Space Allocation**: Instead of allocating addresses in fixed-size blocks of low granularity, under CIDR, addresses are allocated in sizes of any binary multiple. So a company that needs 5,000 addresses can be assigned a block of 8,190 instead of 65,534, as shown in Figure 20-1. Or to think of it another way, the equivalent of a single Class B network can be shared among eight companies that each need 8,190 or fewer IP addresses.

  **高效的地址空间分配**：在 CIDR 下，地址不再按粒度粗糙的固定大小块进行分配，而是可以按任意 2 的幂次倍数大小来分配。因此，如图 20-1 所示，一家需要 5,000 个地址的公司可以获配一个包含 8,190 个主机地址的地址块，而不必占用 65,534 个地址。换个角度看，相当于一个 B 类网络的空间可以由八家各需不超过 8,190 个 IP 地址的公司共同分享。

- **Elimination of Class Imbalances**: There are no more Class A, B, and C networks, so there is no problem with some portions of the address space being widely used while others are neglected.

  **消除地址类失衡**：由于不再存在 A 类、B 类和 C 类网络，也就不会再出现部分地址空间被过度抢占而其他部分无人问津的失衡现象。

- **Efficient Routing Entries**: CIDR’s multiple-level hierarchical structure allows a small number of routing entries to represent a large number of networks. Network descriptions can be aggregated and represented by a single entry. Since CIDR is hierarchical, the detail of lower-level, smaller networks can be hidden from routers that move traffic between large groups of networks. This is discussed more completely in Chapter 23, which covers IP routing issues.

  **高效的路由表项**：CIDR 的多级层次化结构允许使用极少量的路由表项来代表数量庞大的网络。多个网络的路由信息可以聚合为单条表项。由于 CIDR 具有层次性，较低层级的小型网络细节可以对那些在大型网络群组之间转发流量的路由器隐藏起来。第 23 章在讨论 IP 路由问题时将对此作更完整的阐述。

- **No Separate Subnetting Method**: CIDR implements the concepts of subnetting within the Internet itself. An organization can use the same method used on the Internet to subdivide its internal network into subnets of arbitrary complexity, without needing a separate subnetting mechanism.

  **无需单独的子网划分方法**：CIDR 将子网划分的理念直接融入互联网本身。组织可以采用与互联网相同的机制，将内部网络细分为任意复杂程度的子网，而无需一套独立的子网划分机制。

![Figure 20-1: Classless addressing (CIDR) solves the granularity problem / 图 20-1：无类编址（CIDR）解决了粒度问题](images/fig_20_1.png)

*Figure 20-1: Classless addressing (CIDR) solves the granularity problem. Figure 17-5 in Chapter 17 illustrates the primary problem with classful addressing: the great distance between the size of Class B and Class C networks. CIDR solves this issue by allowing any number of bits to be used for the network ID. In the case of an organization with 5,000 hosts, a /19 network with 8,190 hosts can be assigned. This reduces the address space waste for such an organization by about 95%.*

*图 20-1：无类编址（CIDR）解决了粒度问题。第 17 章中的图 17-5 展示了有类编址的首要问题：B 类网络与 C 类网络规模之间存在巨大鸿沟。CIDR 通过允许使用任意位数作为网络 ID 解决了这一问题。对于拥有 5,000 台主机的组织，可以为其分配一个容纳 8,190 台主机的 /19 网络，这使得该组织的地址空间浪费减少了约 95%。*

Since the main benefit of classful addressing was its simplicity, it’s no surprise that the main drawback of CIDR is its greater complexity. One issue is that it is no longer possible to determine, by looking at the first octet, how many bits of an IP address represent the network ID and how many represent the host ID. A bit more care needs to be used in setting up routers as well, to make sure that routing is accomplished correctly.

既然有类编址的主要优点在于简单，那么 CIDR 的主要缺点就是复杂度更高，这并不令人意外。其中一个问题是，现在无法再仅凭第一个八位组（octet）就判断出 IP 地址中有多少位表示网络 ID、多少位表示主机 ID。此外，在配置路由器时也需要更加细致谨慎，以确保路由能够正确执行。

## IP Supernetting: CIDR Hierarchical Addressing and Notation / IP 超网划分：CIDR 层次化编址与表示法

When you first looked at IP addressing in Chapter 17, you saw that IP addresses were designed to be divided into a network identifier (network ID) and host identifier (host ID). Then, when subnets were introduced, you “stole” bits from the host ID to create a subnet ID, giving the IP address a total of three hierarchical levels. With VLSM, you further subnetted the subnets, taking more bits from the host ID to give you a multiple-level hierarchy with sub-subnets, sub-sub-subnets, and so forth.

在第 17 章初次接触 IP 编址时，你了解到 IP 地址原本被设计为划分为网络标识符（网络 ID）和主机标识符（主机 ID）两部分。随后引入子网后，我们从主机 ID 中“借用”若干位来构造子网 ID，使 IP 地址总共具备了三级层次结构。而借助 VLSM，我们进一步对子网进行再划分，从主机 ID 中借用更多位，从而形成了包含子子网、子子子网等的多级层次结构。

In a classless environment, you completely change how you look at IP addresses by applying VLSM concepts not just to one network, but to the entire Internet. In essence, the Internet becomes just one giant network that is subnetted into a number of large blocks. Some of these large blocks are then broken down into smaller blocks, which can in turn be broken down further. This breaking down can occur multiple times, allowing you to split the “pie” of Internet addresses into slices of many different sizes to suit the needs of the organization.

在无类环境中，我们彻底改变了对 IP 地址的看待方式——不再仅仅将 VLSM 概念应用于单个网络，而是应用于整个互联网。从本质上讲，整个互联网变成了一个庞大的单一网络，它首先被划分为若干大地址块；其中一部分大地址块又被细分为更小的地址块，而这些小块还可以继续进一步拆分。这种拆分可以反复进行多次，使我们能够把互联网地址这块“大饼”切分成各种不同大小的份额，以契合不同组织的实际需求。

As the name implies, classless addressing completely eliminates the prior notions of classes. There are no more Class A, B, and C blocks that are divided by the first few bits of the address. Instead, under CIDR, all Internet blocks can be of arbitrary size. Instead of having all networks use 8 (Class A), 16 (Class B), or 24 (Class C) bits for the network ID, you can have large networks with, say, 13 bits for the network ID (leaving 19 bits for the host ID), or very small ones that use 28 bits for the network ID (only 4 bits for the host ID). The size of the network is still based on the binary power of the number of host ID bits.

顾名思义，无类编址彻底消除了先前的地址类概念。不再存在依靠地址前几位来区分的 A 类、B 类和 C 类地址块；相反，在 CIDR 体系下，所有互联网地址块都可以具有任意大小。网络不再被迫只能使用 8 位（A 类）、16 位（B 类）或 24 位（C 类）作为网络 ID，而是可以拥有大型网络——例如使用 13 位网络 ID（余下 19 位作为主机 ID），也可以拥有极小型网络——例如使用 28 位网络 ID（仅余 4 位作为主机 ID）。网络的规模依然取决于主机 ID 位数对应的 2 的幂次。

### CIDR (Slash) Notation / CIDR（斜杠）表示法

You’ll recall that when you used subnetting, you had a problem: Subnetting could be done by taking any number of available host ID bits, so how would devices know where the line was between the subnet ID and host ID? The same problem occurs under CIDR. There are no classes, so you can’t tell anything by looking at the first few bits of an IP address. Since addresses can have the dividing point between host ID and network ID occur anywhere, you need additional information in order to interpret IP addresses properly. Under CIDR, this impacts not only addresses within an organization, but also addresses in the entire Internet, since there are no classes and each network can be a different size.

你或许还记得，在使用子网划分时曾遇到一个问题：既然可以通过借用任意数量的可用主机 ID 位来划分子网，那么设备该如何知道子网 ID 与主机 ID 之间的分界线在哪里？CIDR 同样面临这个问题。由于没有了地址类，仅看 IP 地址的前几位无法得出任何结论。既然网络 ID 与主机 ID 的分界点可以出现在任意位置，就需要额外信息才能正确解析 IP 地址。在 CIDR 环境下，这不仅影响组织内部的地址，而且影响整个互联网上的所有地址，因为地址类已不复存在，每个网络的规模都可能各不相同。

For this reason, just as subnetting required the use of a subnet mask to show which bits belong to the network ID or subnet ID and which belong to the host ID, CIDR uses a subnet mask to show where the line is drawn between host ID and network ID. However, for simplicity, under CIDR you don’t usually work with 32-bit binary subnet masks. Instead, you use slash notation, more properly called CIDR notation. This notation shows the size of the network, sometimes called the prefix length, by following an IP address with an integer that tells you how many bits are used for the network ID (prefix).

正因如此，正如子网划分需要使用子网掩码来标明哪些位属于网络 ID 或子网 ID、哪些位属于主机 ID 一样，CIDR 也使用子网掩码来标明网络 ID 与主机 ID 的分界位置。不过，为简便起见，在 CIDR 中通常不直接使用 32 位二进制子网掩码，而是采用斜杠表示法（slash notation），更规范的名称是 CIDR 表示法（CIDR notation）。这种表示法在 IP 地址后面加上斜杠和一个整数，用来指明用于网络 ID（即前缀）的位数，从而表示网络的规模（有时称为前缀长度，prefix length）。

> **[Key Concept / 核心概念]** Since there are no address classes in CIDR, you cannot tell the size of the network ID of an address from the address alone. In CIDR, the length of the prefix (network ID) is indicated by placing it following a slash after the address. This is called CIDR notation, or slash notation.
>
> 由于 CIDR 中不存在地址类，仅凭 IP 地址本身无法判断其网络 ID 的长度。在 CIDR 中，通过在地址后添加斜杠并跟上前缀（网络 ID）长度来表示这一信息。这被称为 CIDR 表示法，或称斜杠表示法。

For example, consider the network specification `184.13.152.0/22`. The 22 means this network has 22 bits for the network ID and 10 bits for the host ID. This is equivalent to specifying a network with an address of `184.13.152.0` and a subnet mask of `255.255.252.0`, as you can see in Figure 20-2. This sample network provides a total of 1,022 hosts (2¹⁰ − 2). The table in the following section shows all the different possible network sizes that can be configured under CIDR.

例如，考虑网络表示 `184.13.152.0/22`。其中的 22 表示该网络有 22 位用于网络 ID，10 位用于主机 ID。如图 20-2 所示，这等价于指定网络地址为 `184.13.152.0`、子网掩码为 `255.255.252.0` 的网络。这个示例网络总共可提供 1,022 个主机地址（2¹⁰ − 2）。下一节的表格列出了 CIDR 下所有可能配置的不同网络规模。

![Figure 20-2: CIDR (slash) notation and its subnet mask equivalent / 图 20-2：CIDR（斜杠）表示法及其等效子网掩码](images/fig_20_2.png)

*Figure 20-2: CIDR (slash) notation and its subnet mask equivalent. A classless network is normally specified in CIDR, or slash notation, such as this example: `184.13.152.0/22`. Here, the `/22` means the first 22 bits of the address are the network ID. The equivalent subnet mask can be calculated by creating a 32-bit number with 22 ones followed by 10 zeros.*

*图 20-2：CIDR（斜杠）表示法及其等效子网掩码。无类网络通常采用 CIDR（斜杠）表示法来指定，例如本例中的 `184.13.152.0/22`。这里的 `/22` 表示地址的前 22 位为网络 ID。等效子网掩码可以通过构造一个由 22 个 1 后跟 10 个 0 组成的 32 位数计算得出。*

> **[Note / 说明]** You may recall that under classful subnetting, the bits used for the subnet ID did not need to be contiguous. Even though this ability was almost never used to avoid confusion, noncontiguous subnet ID bits were possible. Under CIDR, the requirement for contiguous subnet ID bits has been made official—you could not use slash notation otherwise.
>
> 你可能还记得，在有类子网划分中，用于子网 ID 的位并不要求必须连续。尽管为避免混淆，人们几乎从未使用过这一特性，但非连续的子网 ID 位在理论上是可行的。而在 CIDR 下，子网 ID 位必须连续的要求已被正式确立——否则就根本无法使用斜杠表示法。

### Supernetting: Subnetting the Internet / 超网划分：对整个互联网进行子网划分

In theory, then, what CIDR does is provide the central address-assignment authority with the flexibility to hand out address blocks of different sizes to organizations based on their need. However, when CIDR was developed, a shift was made in the method by which public IP addresses were assigned. Having everyone in the world attempt to get addresses from one organization wasn’t the best method. It was necessary under the classful scheme because the hierarchy was only two levels deep. The Internet Assigned Numbers Authority (IANA) handed out network IDs to everyone, who then assigned host IDs (or subnetted).

那么从理论上讲，CIDR 所做的就是赋予中央地址分配机构按需向各组织分发不同大小地址块的灵活性。然而，在 CIDR 发展之际，公网 IP 地址的分配方式也随之发生了转变。让全世界所有人都向同一个机构申请地址并不是最佳方案。在有类编址体系下，由于层次结构只有两级，这样做是不得已的：由互联网号码分配机构（IANA）向所有申请者分发网络 ID，后者再自行分配主机 ID（或进行子网划分）。

Under CIDR, you have many hierarchical levels: You split big blocks into smaller blocks, and then still-smaller blocks, and so on. It makes sense to manage blocks in a similar hierarchical manner as well. So what happens is that IANA/ICANN divides addresses into large blocks, which it distributes to the four regional Internet registries (RIRs): APNIC, ARIN, LACNIC, and RIPE NCC. These then further divide the address blocks and distribute them to lower-level national Internet registries (NIRs), local Internet registries (LIRs), and/or individual organizations such as Internet service providers (ISPs). This is all explained in the background discussion of Internet authorities and registries in Chapter 3.

在 CIDR 体系下，存在多个层次级别：先将大地址块拆分为较小的地址块，再拆分为更小的地址块，以此类推。因此，以类似的层次化方式来管理地址块也是顺理成章的。具体做法是：IANA/ICANN 将地址划分为大型地址块，分配给区域互联网注册管理机构（RIR），包括 APNIC、ARIN、LACNIC 和 RIPE NCC。这些 RIR 随后进一步划分地址块，并将其分发给下一级的国家互联网注册机构（NIR）、本地互联网注册机构（LIR）以及/或者互联网服务提供商（ISP）等独立组织。第 3 章关于互联网管理与注册机构的背景讨论中对此已有详尽说明。

ISPs can then divide these blocks into smaller ones and then allocate them to their customers. These customers are sometimes smaller ISPs themselves, which repeat the process. They split their blocks into pieces of different sizes and allocate them to their customers, some of whom are even smaller ISPs and some of whom are end users. The number of times this can occur is limited only by how many addresses are in the original block.

ISP 随后可以将这些地址块划分为更小的块并分配给自己的客户。这些客户本身有时也是规模较小的 ISP，它们会重复上述过程：把自己的地址块拆分成大小不一的块并分配给下游客户，其中有的客户是更小的 ISP，有的则是最终用户。这种逐级划分可以进行多少次，仅受限于原始地址块中所包含的地址总数。

It’s also worth noting that while CIDR is based on subnetting concepts, subnetting itself is not used in CIDR—or at least, not in the way it is used under classful addressing. There is no explicit subnetting using a subnet ID within CIDR. All IP addresses are interpreted only as having a network ID and a host ID. An organization does the equivalent of subnetting by dividing its own network into subnetworks using the same general method that ISPs do. This probably seems a bit confusing. Later in this chapter, I provide a detailed example of hierarchical address block assignments and how splitting works under CIDR.

同样值得注意的是，虽然 CIDR 基于子网划分的理念，但 CIDR 本身并不使用“子网划分”——至少不是有类编址下那种方式。在 CIDR 中，并不存在使用独立子网 ID 的显式子网划分。所有 IP 地址都只被解释为包含网络 ID 和主机 ID 两部分。组织若要实现等同于子网划分的效果，只需采用与 ISP 相同的通用方法，将自己的网络划分为更小的子网络即可。这听起来可能略显费解；本章稍后将提供一个详细示例，展示 CIDR 下的层次化地址块分配及其拆分过程。

### Common Aspects of Classful and Classless Addressing / 有类编址与无类编址的共同点

There are a few aspects of addressing that were defined under the “classful” scheme that don’t change under CIDR:

在“有类”编址方案中定义的若干编址规则在 CIDR 下并未改变：

- **Private Address Blocks**: Certain blocks of addresses are still reserved for private network addressing. These addresses are not directly routed on the Internet, but can be used in conjunction with Network Address Translation (NAT; see Chapter 28) to allow IP hosts without public addresses to access the Internet.

  **私有地址块**：特定的地址块仍然保留用于私有网络编址。这些地址不会在互联网上直接路由，但可以与网络地址转换（NAT，参见第 28 章）配合使用，使没有公网地址的 IP 主机能够访问互联网。

- **Addresses with Special Meanings**: The special meanings assigned to certain network ID and host ID patterns are the same as before. This is also why you still must subtract two from the number of hosts in each network. These represent the all-zeros case that refers to the network as a whole and the all-ones address used for broadcast.

  **具有特殊含义的地址**：赋予某些网络 ID 和主机 ID 位模式的特殊含义与此前保持一致。这也是为什么每个网络中的可用主机数仍然必须减 2 的原因——被减去的两个地址分别代表指代整个网络的全 0 主机地址和用于广播的全 1 主机地址。

- **Loopback Addresses**: The network `127.0.0.0` is still reserved for loopback functionality. (In CIDR it is given the notation `127.0.0.0/8`.)

  **环回地址**：`127.0.0.0` 网络仍然保留用于环回功能（在 CIDR 中记作 `127.0.0.0/8`）。

Finally, note that use of classless addressing requires hardware and software designed to handle it. If the hardware and software are still assuming that they are operating in a classful environment, they will not properly interpret addresses. Since CIDR has now been around for more than a decade, this is usually not a problem with modern systems.

最后需要注意，使用无类编址需要支持它的硬件和软件。如果硬件和软件仍然假设自己运行在有类环境中，它们就无法正确解析地址。不过，由于 CIDR 问世至今已超过十年，对于现代系统而言，这通常不再构成问题。

## IP Classless Addressing Block Sizes and Classful Network Equivalents / IP 无类编址地址块大小及等效有类网络

Because CIDR allows you to divide IP addresses into network IDs and host IDs along any bit boundary, it allows for the creation of dozens of different sizes of networks. As with subnetting, the size of network is a trade-off between the number of bits used for the network ID and the number used for the host ID. Unlike conventional subnetting, where a single choice is made for all subnets, CIDR allows many levels of hierarchical division of the Internet, so many sizes of networks exist simultaneously. Larger networks are created and subdivided into smaller ones.

由于 CIDR 允许在任意位边界上将 IP 地址划分为网络 ID 和主机 ID，因此可以创建出几十种不同规模的网络。与子网划分一样，网络的规模取决于用于网络 ID 的位数与用于主机 ID 的位数之间的权衡。但与传统子网划分（所有子网只能采用同一种划分长度）不同，CIDR 允许对互联网进行多级层次化划分，因而各种不同规模的网络能够同时共存：较大的网络先被创建出来，再逐级细分为更小的网络。

Since many people are used to looking at IP address blocks in terms of their classful sizes, it is common to express CIDR address blocks in terms of their classful equivalents. First, at this point it should be simple to see that a CIDR `/8` network is equal in size to a Class A network, a `/16` is equivalent to a Class B network, and a `/24` is equivalent to a Class C network. This is because Class A networks use 8 bits for the network ID, Class B networks use 16, and Class C networks use 24. However, remember that these CIDR equivalents do not need to have any particular ranges for their first octets as in the classful scheme.

由于许多人习惯用有类网络的规模来衡量 IP 地址块，人们常常将 CIDR 地址块折算为等效的有类网络数量来表述。首先，读到这里应当很容易看出：一个 CIDR `/8` 网络的大小等同于一个 A 类网络，`/16` 等同于一个 B 类网络，`/24` 等同于一个 C 类网络。这是因为 A 类网络使用 8 位网络 ID，B 类使用 16 位，C 类使用 24 位。但请记住，这些等效的 CIDR 网络并不像有类方案那样要求第一个八位组必须落在特定范围内。

Each time you reduce the prefix length, you are defining a network about double the size of the one with the higher number, since you have increased the number of bits in the host ID by one. So, a `/15` network is equal in size to two `/16` networks.

每将前缀长度减 1，所定义的网络规模就会大约翻倍，因为主机 ID 增加了 1 位。因此，一个 `/15` 网络的大小等同于两个 `/16` 网络。

Table 20-1 shows each of the possible theoretical ways to divide the 32 bits of an IP address into network ID and host ID bits under CIDR. For each, I have shown the number of hosts in each network, and the way a network of each size is represented in both slash notation and as a conventional subnet mask. I have also shown the equivalent number of Class A, Class B, and Class C networks for each. Keep the following things in mind while looking at this table:

表 20-1 列出了在 CIDR 下将 IP 地址的 32 位划分为网络 ID 和主机 ID 的每一种理论组合。对于每一种划分，我都标明了单个网络可容纳的主机数量、该规模网络对应的斜杠表示法与传统子网掩码，以及各自等效的 A 类、B 类和 C 类网络数量。查阅此表时请留意以下几点：

- Some of the entries shown are more theoretical than practical and are included merely for completeness. This is particularly the case with the larger networks. For example, I doubt anyone ever actually works with a `/1` or `/2` CIDR network; there would be only two of the former and four of the latter encompassing the entire IP address space! Most of the time, you will be working with smaller networks, `/16` and below.

  表中列出的部分条目更多具有理论意义而非实际用途，收录于此仅为保证完整性，这一点在大型网络中尤为明显。例如，几乎不可能有人在实际中使用 `/1` 或 `/2` CIDR 网络——前者仅 2 个、后者仅 4 个就能囊括整个 IP 地址空间！绝大多数情况下，你打交道的都是 `/16` 及以下规模的较小网络。

- Under normal circumstances, you cannot have a `/31` or `/32` CIDR network, because it would have zero valid host IDs. (There is a special case: `/31` networks can be used for point-to-point links, where it is obvious who the intended recipient is of each transmission, and where broadcasts are not necessary. This is described in RFC 3021.)

  在正常情况下，不能使用 `/31` 或 `/32` CIDR 网络，因为它们的有效主机 ID 数量为零。（不过存在一个特例：`/31` 网络可用于点对点链路，在这种链路上每次传输的接收方显而易见，且无需广播。RFC 3021 对此作了规定。）

- In the columns showing the number of equivalent Class A, B, and C networks I have only shown numbers in the range of 1/256 to 256 for simplicity. Obviously, a `/6` network, in addition to being equal in size to four Class A networks, also equals 1,024 Class B networks, and 262,144 Class C networks, but few people would bother referring to a `/6` as being 262,144 Class C networks.

  在显示等效 A 类、B 类和 C 类网络数量的各列中，为简洁起见，我仅列出了 1/256 至 256 范围内的数值。显然，一个 `/6` 网络除了等同于 4 个 A 类网络外，也等同于 1,024 个 B 类网络和 262,144 个 C 类网络，但很少有人会大费周章地把一个 `/6` 称作 262,144 个 C 类网络。

![Table 20-1](images/table_20_1.png)

## IP CIDR Addressing Example / IP CIDR 编址示例

The multiple hierarchical levels of CIDR make the technology seem rather complicated. However, understanding how CIDR works really is not that difficult, assuming you already know how subnetting is done. In particular, if you know how VLSM functions, you basically already know how CIDR works, since they are pretty much the same thing. They differ only in the way that the hierarchical division of networks is accomplished, and in the terminology.

CIDR 的多级层次结构让这项技术看起来相当复杂。然而，只要你已经掌握了子网划分的方法，理解 CIDR 的工作原理其实并不难。特别是如果你了解 VLSM 的运作机制，那么你基本上就已经懂了 CIDR，因为二者本质上如出一辙，区别仅在于实现网络层次化划分的方式以及所使用的术语。

To show how CIDR works better, let’s take an example that will illustrate the power of classless addressing: its ability to selectively subdivide a large block of addresses into smaller ones that suit the needs of various organizations. Since address allocation in CIDR typically starts with larger blocks owned by larger ISPs, let’s start there as well.

为了更直观地展示 CIDR 的工作原理，我们来看一个能够体现无类编址强大之处的示例：即它能够有选择地将一大块地址细分为适合各类组织需求的小地址块。既然 CIDR 中的地址分配通常始于大型 ISP 拥有的大地址块，我们也从这里入手。

Suppose you have an ISP that is just starting up. It’s not a major ISP, but a moderate-sized one with only a few customers, so it needs only a relatively small allocation. It begins with the block `71.94.0.0/15`. The `/15` on the end of the block address tells you that this is a block of addresses where the first 15 bits are the network ID and the last 17 are the host ID. This block was obtained from a larger ISP, carved from a larger block of addresses by that ISP. For example, `71.94.0.0/15` would be equal to half of the address block `71.92.0.0/14`, a quarter of the block `71.88.0.0/13`, and so on.

假设有一家刚刚起步的 ISP。它并非大型运营商，而是一家中等规模、目前只有少数客户的 ISP，因此只需要相对较小的地址分配。它起步时获得的地址块是 `71.94.0.0/15`。地址块末尾的 `/15` 表明，该地址块的前 15 位是网络 ID，后 17 位是主机 ID。这一地址块是从一家更大的 ISP 处获得的，由那家上级 ISP 从其更大的地址块中切分出来。例如，`71.94.0.0/15` 恰好相当于地址块 `71.92.0.0/14` 的一半、地址块 `71.88.0.0/13` 的四分之一，以此类推。

The ISP’s block is equal in size to two Class B networks and has a total of 131,070 possible host addresses. This ISP can choose to divide this block in a variety of ways, depending on the needs of its clients and its own internal use. However, this ISP is just starting up, so it is not even sure of what its ultimate needs will be. Let’s say it expects to resell about half of its address space to other ISPs, but isn’t sure what sizes they will need yet. Of the other half, it plans to split it into four different sizes of blocks to match the needs of different-sized organizations.

这家 ISP 的地址块大小等同于两个 B 类网络，总共包含 131,070 个可用主机地址。它可以根据客户需求和自身内部使用情况，选择多种方式来划分这一地址块。不过，由于该 ISP 刚刚起步，尚不确定最终需求如何。假设它预计将大约一半的地址空间转售给其他 ISP，但目前还不清楚对方需要什么规格的地址块；至于另一半，它计划拆分为四种不同大小的块，以匹配不同规模组织的需求。

To imagine how the ISP divides its address space, you can consider the analogy of cutting up a pie. The ISP will first cut the pie in half and reserve one-half for its future ISP customers. It will then cut the other half into some large pieces and some small pieces. This is illustrated in Figure 20-3. (Okay, I know it’s a square pie. I wanted to show the individual small blocks to scale.)

为了形象理解该 ISP 如何划分地址空间，不妨借用切馅饼的比喻。该 ISP 首先把整块馅饼一分为二，保留其中一半留给未来的 ISP 客户；然后把另一半切成若干大块和若干小块。图 20-3 展示了这一过程。（好吧，我知道图里画的是块方形馅饼，我是为了按比例展示各个小地址块的大小。）

The actual process of division might follow the progression described in the following section and illustrated in Figure 20-4.

实际的划分过程可以按照下文所述并如图 20-4 所示的步骤逐步展开。

### First Level of Division / 第一级划分

The “pie” is initially cut down the middle by using the single leftmost host ID bit as an extra network bit. Here’s the network address block, `71.94.0.0/15` in binary, with the leftmost host ID bit shown in bold:

最初通过将主机 ID 最左边的 1 位用作额外的网络位，把这块“馅饼”从正中一分为二。下面是网络地址块 `71.94.0.0/15` 的二进制表示，其中最左边的主机 ID 位以粗体标出：

01000111 0101111**0** 00000000 00000000

![Figure 20-3: Example of a hierarchical division of a /15 CIDR address block / 图 20-3：对一个 /15 CIDR 地址块进行层次化划分的示例](images/fig_20_3.png)

*Figure 20-3: Example of a hierarchical division of a `/15` CIDR address block. This diagram shows one method by which an ISP with a relatively large `/15` address block (131,070 hosts) might choose to hierarchically divide it. In this case it is first divided in half into two `/16` blocks. One is reserved, while the other is divided into four `/18` blocks. Each of those is divided into blocks of a different size to allow allocation to organizations requiring up to 62, 126, 254, or 510 hosts, respectively.*

*图 20-3：对一个 `/15` CIDR 地址块进行层次化划分的示例。该图展示了拥有相对较大的 `/15` 地址块（131,070 台主机）的 ISP 对其进行层次化划分的一种方式。在此例中，它首先被均分为两个 `/16` 块；其中一个保留，另一个被划分为四个 `/18` 块；这四个 `/18` 块又各自划分为不同大小的块，以便分别分配给需要最多 62、126、254 或 510 台主机的组织。*

To make the split, you make one network equal to this binary network address with the highlighted bit remaining zero, and the other one with it changed to a one. This creates two subnetworks—not subnets as in the classful sense of the word, but portions of the original network—that I have numbered based on the numeric value of what is substituted into the new network ID bits, as follows:

要完成这次拆分，只需让其中一个网络保持该高亮位为 0，而将另一个网络的高亮位改为 1。这样就创建出两个子网络（subnetwork）——并非有类编址意义上的子网，而是原网络的两个组成部分——我根据填入新增网络 ID 位的数值对它们进行编号，如下所示：

Subnetwork 0: 01000111 0101111**0** 00000000 00000000
Subnetwork 1: 01000111 0101111**1** 00000000 00000000

子网络 0：01000111 0101111**0** 00000000 00000000
子网络 1：01000111 0101111**1** 00000000 00000000

Because bit 16 is now also part of the network address, these are `/16` networks, the size of a classful Class B network. So the subnetworks are as follows:

由于第 16 位现在也成为了网络地址的一部分，这两个都是 `/16` 网络，规模等同于有类编址中的一个 B 类网络。因此，这两个子网络如下所示：

Subnetwork 0: `71.94.0.0/16`
Subnetwork 1: `71.95.0.0/16`

子网络 0：`71.94.0.0/16`
子网络 1：`71.95.0.0/16`

You’ll notice subnetwork 0 has the same IP address as the larger network it came from; this is always true of the subnetwork 0 in a network.

你会注意到，子网络 0 的 IP 地址与划分出它的那个大网络完全相同；对于任何网络中的子网络 0 而言，情况总是如此。

![Figure 20-4: Hierarchical address division using CIDR / 图 20-4：使用 CIDR 进行层次化地址划分](images/fig_20_4.png)

### Second Level of Division / 第二级划分

Let’s say you set aside subnetwork 0 earlier for future ISP allocations. You then choose to divide the second subnetwork into four. These you will then further subdivide into different sizes to meet the customer’s needs. To divide into four groups, you need two more bits from the host ID of subnetwork 1, as shown here in bold and underlined next to the original subnet bit:

假设前面已将子网络 0 预留给未来的 ISP 分配，接下来你选择将第二个子网络一分为四，之后再将这四个部分进一步细分为不同大小以满足客户需求。要分成四组，需要从子网络 1 的主机 ID 中再借用 2 位，如下所示（紧邻原划分位，以粗体加下划线标出）：

01000111 0101111**1** <u>**00**</u>000000 00000000

These two bits are replaced by the patterns `00`, `01`, `10`, and `11` to get four sub-subnetworks. They will be `/18` networks, since you took two extra bits from the host ID of a `/16` as shown here:

将这两位分别替换为 `00`、`01`、`10` 和 `11`，即可得到四个二级子网络（sub-subnetwork）。由于是从一个 `/16` 网络的主机 ID 中额外借用了 2 位，它们都是 `/18` 网络，如下所示：

Sub-subnetwork 1-0: 01000111 01011111 **00**000000 00000000 (`71.95.0.0/18`)
Sub-subnetwork 1-1: 01000111 01011111 **01**000000 00000000 (`71.95.64.0/18`)
Sub-subnetwork 1-2: 01000111 01011111 **10**000000 00000000 (`71.95.128.0/18`)
Sub-subnetwork 1-3: 01000111 01011111 **11**000000 00000000 (`71.95.192.0/18`)

二级子网络 1-0：01000111 01011111 **00**000000 00000000（`71.95.0.0/18`）
二级子网络 1-1：01000111 01011111 **01**000000 00000000（`71.95.64.0/18`）
二级子网络 1-2：01000111 01011111 **10**000000 00000000（`71.95.128.0/18`）
二级子网络 1-3：01000111 01011111 **11**000000 00000000（`71.95.192.0/18`）

Each of these has 16,382 addresses.

其中每一个都包含 16,382 个可用主机地址。

### Third Level of Division / 第三级划分

You now take each of the four `/18` networks and further subdivide it. You want to make each of these contain a number of blocks of different sizes corresponding to the potential customers. One way to do this would be as follows:

现在，你将这四个 `/18` 网络分别做进一步细分，使每个 `/18` 块中包含若干与潜在客户规模相匹配的不同大小的地址块。其中一种划分方式如下：

- **Larger Organizations**: Customers needing up to 510 addresses require a `/23` network. You divide sub-subnetwork 1-0, `71.95.0.0/18`, by taking five bits from the host ID field:

  01000111 01011111 00**00000**0 00000000

  You substitute into these five bits `00000`, `00001`, `00010` and so on, giving you 32 different `/23` networks in this block, each containing nine bits for the host ID, for 510 hosts. The first will be sub-sub-subnetwork 1-0-0, `71.95.0.0/23`; the second sub-sub-subnetwork 1-0-1, `71.95.2.0/23`; the last will be sub-sub-subnetwork 1-0-31: `71.95.62.0/23`.

  **较大规模组织**：需要最多 510 个地址的客户需要一个 `/23` 网络。你从二级子网络 1-0（`71.95.0.0/18`）的主机 ID 字段中借用 5 位进行划分：

  01000111 01011111 00**00000**0 00000000

  在这 5 位中依次填入 `00000`、`00001`、`00010` 等组合，即可在该地址块中得到 32 个不同的 `/23` 网络，每个网络保留 9 位主机 ID，可容纳 510 台主机。第一个是三级子网络 1-0-0（`71.95.0.0/23`），第二个是三级子网络 1-0-1（`71.95.2.0/23`），最后一个是三级子网络 1-0-31（`71.95.62.0/23`）。

- **Medium-Sized Organizations**: For customers needing up to 254 addresses, you divide sub-subnetwork 1-1, `71.95.64.0/18`, by taking six bits from the host ID field:

  01000111 01011111 01**000000** 00000000

  This gives you 64 different `/24` networks. The first will be sub-sub-subnetwork 1-1-0, `71.95.64.0/24`, the second sub-sub-subnetwork 1-1-1, `71.95.65.0/24`, and so on.

  **中等规模组织**：对于需要最多 254 个地址的客户，你从二级子网络 1-1（`71.95.64.0/18`）的主机 ID 字段中借用 6 位进行划分：

  01000111 01011111 01**000000** 00000000

  这样可以得到 64 个不同的 `/24` 网络。第一个是三级子网络 1-1-0（`71.95.64.0/24`），第二个是三级子网络 1-1-1（`71.95.65.0/24`），以此类推。

- **Smaller Organizations**: For customers with up to 126 hosts, you divide sub-subnetwork 1-2, `71.95.128.0/18`, by taking seven bits from the host ID field, as follows:

  01000111 01011111 10**000000** **0**0000000

  Seven bits allow 128 of these `/25` networks within the `/18` block. The first will be `71.95.128.0/25`, the second `71.95.128.128/25`, the third `71.95.129.0/25`, and so on.

  **较小规模组织**：对于主机数不超过 126 台的客户，你从二级子网络 1-2（`71.95.128.0/18`）的主机 ID 字段中借用 7 位进行划分，如下所示：

  01000111 01011111 10**000000** **0**0000000

  7 位可以在该 `/18` 地址块内划分出 128 个 `/25` 网络。第一个是 `71.95.128.0/25`，第二个是 `71.95.128.128/25`，第三个是 `71.95.129.0/25`，以此类推。

- **Very Small Organizations**: For customers with up to 60 hosts, you divide sub-subnetwork 1-3, `71.95.192.0/18`, by taking eight bits from the host ID field:

  01000111 01011111 11**000000** **00**000000

  This gives you 256 different `/26` networks within the `/18` block. The first will be `71.95.192.0/26`, the second `71.95.192.64/26`, and so on.

  **极小规模组织**：对于主机数不超过 60 台的客户，你从二级子网络 1-3（`71.95.192.0/18`）的主机 ID 字段中借用 8 位进行划分：

  01000111 01011111 11**000000** **00**000000

  这样可以在该 `/18` 地址块内划分出 256 个不同的 `/26` 网络。第一个是 `71.95.192.0/26`，第二个是 `71.95.192.64/26`，以此类推。

This example shows only one of many different ways to slice up this pie. The ISP might decide that creating four different sizes of customer networks in advance was not the right way to go. It might instead just take the tack of dividing the pie in half, dividing it in half again, and so on, as many times as needed to create slices of the right size. Alternatively, if most of their customers needed around 50, 100, 200, or 500 hosts, the previous example might be the easiest to administer.

本示例仅仅展示了切分这块“馅饼”的众多可行方案之一。该 ISP 也许会认为预先创建四种不同规格的客户网络并非最佳策略，转而采取按需对半切分、再对半切分的方式，反复细分直至切出大小合适的份额。反之，如果其大多数客户恰好都需要大约 50、100、200 或 500 台主机，那么上述示例的划分方案或许就是最便于管理的。

It would still be possible for the ISP to divide any of the smaller blocks further if they needed to do so. They could split a `/26` sub-sub-subnetwork into four `/28` sub-sub-sub-subnetworks for very small customers, for example. Also, an individual customer of this ISP could do the same thing, dividing its own block to suit the internal structure of its network.

如果有必要，该 ISP 仍然可以对其中的任意较小地址块做进一步划分。例如，它可以将一个 `/26` 三级子网络拆分为四个 `/28` 四级子网络，供极小型客户使用。同样地，这家 ISP 的单个客户也可以采取完全相同的做法，将分到的地址块再行细分，以契合其内部网络结构。

# Chapter 21: Internet Protocol Datagram Encapsulation and Formatting / 第 21 章：网际协议数据报封装与格式

The primary job of the Internet Protocol (IP) is to deliver data between devices over an internetwork. On its journey between two hosts in an internetwork, this data may travel across many physical networks. To help ensure that the data is sent and received properly, it is encapsulated within a message called an IP datagram. This datagram includes several fields that help manage the operation of IP and ensure that data gets where it needs to go.

网际协议（IP）的主要职责是在互联网络中的设备之间传递数据。在互联网络中两台主机之间传输的旅程中，这些数据可能会穿越多个物理网络。为了帮助确保数据能够正确发送和接收，它会被封装在一种称为 IP 数据报（IP datagram）的消息中。该数据报包含多个字段，用于管理 IP 的运行并确保数据能够到达目的地。

In this chapter, I take a look at how IP takes data passed to it from higher layers and packages it for transmission. I begin with a general discussion of IP datagrams and encapsulation. I then describe the general format of IP datagrams, including the fields used in the IP header and how they are interpreted. I also include a brief discussion of IP datagram options and their use.

在本章中，我将探讨 IP 如何接收来自高层的数据并将其打包以供传输。首先，我将概括性地讨论 IP 数据报与封装的概念；接着，我将介绍 IP 数据报的通用格式，包括 IP 报头中使用的各个字段及其含义；最后，我还将简要讨论 IP 数据报选项及其用途。

> **[Background Information / 背景信息]** This chapter assumes at least passing familiarity with IP addressing concepts, as outlined in Chapters 16–20. It also makes reference to the chapter on datagram fragmentation and reassembly (Chapter 22).
>
> 本章假定读者对第 16 至第 20 章中概述的 IP 编址概念至少有初步了解，同时还会涉及关于数据报分片与重组的章节（第 22 章）。

> **[Note / 说明]** IP datagrams are sometimes called IP packets. Whether datagram or packet is the preferred term seems to depend on whom you ask; even the standards don’t use one term exclusively. On the other hand, I have seen IP datagrams called IP frames, and that’s definitely not correct! Chapter 1 describes these terms more completely.
>
> IP 数据报有时也被称为 IP 分组（IP packet）。究竟“数据报”还是“分组”是更恰当的术语，似乎取决于你问谁；即便在各种标准文档中，也没有只使用其中一个术语。另一方面，我也见过有人把 IP 数据报称为“IP 帧”，这显然是不正确的！第 1 章对这些术语有更完整的说明。

## IP Datagram Encapsulation / IP 数据报封装

In Chapter 5, which described OSI Reference Model concepts, I looked at several ways that protocols at various layers in a networking protocol stack interact with each other. One of the most important concepts in interprotocol operation is that of encapsulation. Most data originates within the higher layers of the OSI model. The protocols at these layers pass the data down to lower layers for transmission, usually in the form of discrete messages. Upon receipt, each lower-level protocol takes the entire contents of the message received and encapsulates it into its own message format, adding a header and possibly a footer that contain important control information.

在介绍 OSI 参考模型概念的第 5 章中，我探讨了网络协议栈中各层协议之间相互协作的几种方式。协议间操作中最重要的概念之一就是封装（encapsulation）。大多数数据都产生于 OSI 模型的较高层次。这些层的协议通常以离散消息的形式将数据向下传递给较低层以进行传输。每一层较低级别的协议在收到消息后，都会将收到的消息全部内容封装到自己的消息格式中，并添加包含重要控制信息的报头（header），有时还会添加报尾（footer）。

You might think of encapsulation as similar to sending a letter enclosed in an envelope. You write a letter and put it in an envelope with a name and address, but if you give it to a courier for overnight delivery; the courier takes that envelope and puts it in a larger delivery envelope. In a similar way, messages at higher networking layers are encapsulated in lower-layer messages, which can then in turn be further encapsulated.

你可以将封装想象成把信装进信封寄出一样。你写好一封信，装进写有姓名和地址的信封里；如果你把它交给快递公司进行隔夜寄送，快递公司就会把这个信封装进一个更大的快递信封中。类似地，网络高层中的消息会被封装进低层消息，而低层消息又可以依次被进一步封装。

Due to the prominence of TCP/IP, IP is one of the most important places where data encapsulation occurs on a modern network. Data is passed to IP typically from one of the two main transport layer protocols: the Transmission Control Protocol (TCP) or User Datagram Protocol (UDP). This data is already in the form of a TCP or UDP message with TCP or UDP headers. This is then encapsulated into the body of an IP message, usually called an IP datagram or IP packet. Encapsulation and formatting of an IP datagram is also sometimes called packaging—again, the envelope is an obvious comparison.

由于 TCP/IP 的核心地位，IP 是现代网络中发生数据封装的最重要环节之一。传递给 IP 的数据通常来自两种主要的传输层协议之一：传输控制协议（TCP）或用户数据报协议（UDP）。这些数据本身已经是带有 TCP 或 UDP 报头的 TCP 或 UDP 消息。随后，它们会被封装到 IP 消息的正文中，这种 IP 消息通常称为 IP 数据报或 IP 分组。对 IP 数据报进行封装和格式化的过程有时也被称为打包（packaging）——同样，用信封来类比非常直观。

Figure 21-1 displays this entire process, which looks very similar to the drawing of the OSI Reference Model as a whole, as shown in Figure 5-5 in Chapter 5. As you can see, an upper-layer message is packaged into a TCP or UDP message. This then becomes the payload of an IP datagram, shown here with only one header (things can get a bit more complex than this). The IP datagram is then passed down to layer 2, where it is encapsulated into some sort of local area network (LAN), wide area network (WAN), or wireless LAN (WLAN) frame, and then converted to bits and transmitted at the physical layer.

图 21-1 展示了这一完整过程，它看起来与第 5 章图 5-5 中所示的整个 OSI 参考模型示意图非常相似。如图所示，高层消息首先被打包成 TCP 或 UDP 消息，然后成为 IP 数据报的有效载荷（payload）；图中仅画出了一个报头（实际情况可能会更复杂一些）。接着，IP 数据报被向下传递到第 2 层，并在那里封装为某种局域网（LAN）、广域网（WAN）或无线局域网（WLAN）帧，最后在物理层转换为比特流并发送出去。

If the message to be transmitted is too large to pass through the underlying network, it may first be fragmented. This is analogous to splitting up a large delivery into multiple smaller envelopes or boxes. In this case, each IP datagram carries only part of the higher-layer message. The receiving device must reassemble the message from the IP datagrams.

如果待传输的消息过大，无法直接通过底层网络，则可能先对其进行分片（fragmented）。这就好比把一件大包裹拆分成多个较小的信封或箱子来寄送。在这种情况下，每个 IP 数据报只承载高层消息的一部分，接收设备必须从这些 IP 数据报中重新组装出完整的消息。

![Figure 21-1: IP datagram encapsulation / 图 21-1：IP 数据报封装](images/fig_21_1.png)

*Figure 21-1: IP datagram encapsulation.* The upper-layer message is packaged into a TCP or UDP message, which becomes the payload of an IP datagram. The IP datagram is then passed down to layer 2, where it is encapsulated in a LAN, WAN, or WLAN frame. It is then converted to bits and transmitted at the physical layer.

*图 21-1：IP 数据报封装。* 高层消息被打包成 TCP 或 UDP 消息，成为 IP 数据报的有效载荷。随后 IP 数据报被向下传递到第 2 层，封装为 LAN、WAN 或 WLAN 帧，最后在物理层转换为比特流并进行传输。

The IP datagram is somewhat similar in concept to a frame used in Ethernet or another data link layer, except that IP datagrams are designed to facilitate transmission across an internetwork, while data link layer frames are used only for direct delivery within a physical network. The fields included in the IP header are used to manage internetwork datagram delivery. This includes key information for delivery, such as the address of the destination device, identification of the type of frame, and control bits. The header follows a format that you will examine shortly.

IP 数据报在概念上与以太网或其他数据链路层使用的帧有些相似，不同之处在于，IP 数据报旨在支持跨互联网络的传输，而数据链路层帧仅用于单个物理网络内的直接交付。IP 报头中包含的各个字段用于管理互联网络上的数据报交付，其中包括用于交付的关键信息，例如目的设备的地址、帧（协议）类型的标识以及控制位。报头遵循特定的格式，我们很快就会详细探讨。

Once data is encapsulated into an IP datagram, it is passed down to the data link layer for transmission across the current “hop” of the internetwork. There it is further encapsulated, IP header and all, into a data link layer frame such as an Ethernet frame. An IP datagram may be encapsulated into many such data link layer frames as it is routed across the internetwork; on each hop, the IP datagram is removed from the data link layer frame and then repackaged into a new one for the next hop. The IP datagram, however, is not changed (except for some control fields) until it reaches its final destination.

一旦数据被封装成 IP 数据报，它就会被向下传递到数据链路层，以便在互联网络的当前“跳”（hop）上进行传输。在数据链路层中，整个 IP 数据报（包括 IP 报头在内）会被进一步封装到一个数据链路层帧（例如以太网帧）中。当 IP 数据报在互联网络中被路由转发时，它可能会被封装进许多这样的数据链路层帧中；在每一跳上，IP 数据报都会从旧的数据链路层帧中取出，然后重新打包进一个新的帧中以发往下一跳。然而，在到达最终目的地之前，IP 数据报本身（除了某些控制字段外）并不会发生变化。

## IP Datagram General Format / IP 数据报通用格式

Data transmitted over an internetwork using IP is carried in messages called IP datagrams. As is the case with all network protocol messages, IP uses a specific format for its datagrams. Here, I will discuss the IP version 4 (IPv4) datagram format, which was defined in RFC 791 along with the rest of IPv4.

使用 IP 在互联网络上传输的数据承载在称为 IP 数据报的消息中。与所有网络协议消息一样，IP 为其数据报规定了特定的格式。这里我将讨论网际协议第 4 版（IPv4）的数据报格式，该格式与 IPv4 的其余部分一同定义在 RFC 791 中。

The IPv4 datagram is conceptually divided into two pieces: the header and the payload. The header contains addressing and control fields, while the payload carries the actual data to be sent over the internetwork. Unlike some message formats, IP datagrams do not have a footer following the payload.

IPv4 数据报在概念上分为两部分：报头（header）和有效载荷（payload）。报头包含编址和控制字段，而有效载荷承载要在互联网络上发送的实际数据。与某些消息格式不同，IP 数据报在有效载荷之后没有报尾。

Even though IP is a relatively simple, connectionless, and unreliable protocol, the IPv4 header carries a fair bit of information, which makes it rather large. It is at least 20 bytes long, and with options it can be significantly longer. The IP datagram format is described in Tables 21-1, 21-2, and 21-3, and illustrated in Figure 21-2.

尽管 IP 是一种相对简单、无连接且不可靠的协议，但 IPv4 报头携带了相当多的信息，因此体积较大。它的长度至少为 20 字节，如果包含选项，长度还会显著增加。IP 数据报格式在表 21-1、表 21-2 和表 21-3 中进行了说明，并在图 21-2 中以图示呈现。

![Table 21-1](images/table_21_1.png)

![Table 21-1 (continued)](images/table_21_1_cont.png)

![Table 21-2](images/table_21_2.png)

![Table 21-3](images/table_21_3.png)

> **[Note / 说明]** The last two entries in Table 21-3 are used when IPSec inserts additional headers into the datagram: the AH or ESP headers. See Chapter 29 for more information.
>
> 表 21-3 中的最后两项用于 IPSec 向数据报中插入附加报头（即 AH 报头或 ESP 报头）时的情况。详见第 29 章。

![Figure 21-2: IPv4 datagram format / 图 21-2：IPv4 数据报格式](images/fig_21_2.png)

*Figure 21-2: IPv4 datagram format.* This diagram shows the all-important IPv4 datagram format. The first 20 bytes are the fixed IP header, followed by an optional Options section, and a variable-length Data area. Note that the Type of Service field is shown as originally defined in the IPv4 standard.

*图 21-2：IPv4 数据报格式。* 该图展示了至关重要的 IPv4 数据报格式。前 20 字节为固定长度的 IP 报头，随后是可选的“选项”（Options）部分，以及可变长度的“数据”（Data）区域。请注意，图中的“服务类型”（Type of Service）字段是按照 IPv4 标准最初的定义来展示的。

### IP Datagram Time to Live (TTL) Field / IP 数据报生存时间（TTL）字段

Let’s look at the Time to Live (TTL) field. Since IP datagrams are sent from router to router as they travel across an internetwork, a datagram could be passed from Router A to Router B to Router C, and then back to Router A. This is called a router loop, and it’s something that we don’t want to happen.

下面我们来看生存时间（Time to Live，TTL）字段。由于 IP 数据报在穿越互联网络时是从一个路由器转发到另一个路由器的，数据报有可能从路由器 A 传到路由器 B，再传到路由器 C，然后又传回路由器 A。这种情况称为路由环路（router loop），是我们极力希望避免的。

To ensure that datagrams don’t circle around endlessly, the TTL field was designed to contain a time value (in seconds), which would be filled in when the datagram was originally sent. Routers would decrease the time value periodically, and if it ever hit zero, destroy the datagram. The TTL field was also designed to ensure that time-critical datagrams wouldn’t become stale or pass their expiration date.

为了确保数据报不会无休止地循环转发，TTL 字段最初被设计为包含一个时间值（以秒为单位），在数据报最初发出时填入。路由器会定期递减该时间值，一旦该值降为零，就会销毁该数据报。TTL 字段的设计目的还在于确保对时间敏感的数据报不会变得过时或超过其有效期限。

In practice, this field is not used in exactly this manner. Routers today are fast and usually take far less than a second to forward a datagram, which makes it impractical to measure the time that a datagram lives. Instead, this field is used as a maximum hop count for the datagram. Each time a router processes a datagram, it reduces the value of the TTL field by one. If doing this results in the field being zero, the datagram is said to have expired, at which point it is dropped, and usually an Internet Control Message Protocol (ICMP) Time Exceeded message is sent to inform the originator of the message that it has expired. The TTL field is one of the primary mechanisms by which networks are protected from router loops. (See the description of ICMP Time Exceeded messages in Chapter 32 for more on how TTL helps IP handle router loops.)

在实际应用中，该字段并不是完全按这种方式使用的。现代路由器的处理速度非常快，转发一个数据报通常只需要远小于一秒的时间，因此测量数据报的实际存活时间并不切实际。相反，该字段被用作数据报的最大跳数（maximum hop count）。每当路由器处理一个数据报时，都会将其 TTL 字段的值减 1。如果减 1 后该字段变为零，则认为该数据报已过期，此时它会被丢弃，并且路由器通常会发送一条网际控制报文协议（ICMP）超时（Time Exceeded）消息，通知数据报的发送方该消息已过期。TTL 字段是保护网络免受路由环路影响的主要机制之一。（关于 TTL 如何帮助 IP 处理路由环路的更多内容，请参阅第 32 章对 ICMP 超时消息的说明。）

### IP Datagram Type of Service (TOS) Field / IP 数据报服务类型（TOS）字段

The Type of Service (TOS) field is a one-byte field that was originally intended to provide certain quality-of-service (QoS) features for IP datagram delivery. It allowed IP datagrams to be tagged with information indicating not only their precedence, but also the preferred manner in which they should be delivered. It was divided into a number of subfields, as shown in Table 21-4 and Figure 21-2.

服务类型（Type of Service，TOS）字段是一个单字节字段，最初旨在为 IP 数据报交付提供一定的服务质量（QoS）特性。它允许为 IP 数据报标记相关信息，不仅指示其优先级（precedence），还指明希望采用的交付方式。该字段被划分为若干子字段，如表 21-4 和图 21-2 所示。

The lack of QoS features has been considered a weakness of IP for a long time. But as you can see in Table 21-4, these features were built into IP from the start. The fact is that even though this field was defined in the standard in the early 1980s, it was not widely used by hardware and software. For years, it was just passed around with all zeros in the bits and mostly ignored.

长期以来，缺乏 QoS 特性一直被视为 IP 的一大弱点。但正如你在表 21-4 中看到的，这些特性其实从一开始就内置在 IP 中了。事实是，尽管该字段早在 20 世纪 80 年代初就在标准中得以定义，但硬件和软件并未广泛采用它。多年来，它的所有位都只是被置零传递，基本遭到忽略。

The Internet Engineering Task Force (IETF), seeing the field unused, attempted to revive its use. In 1998, RFC 2474 redefined the first six bits of the TOS field to support a technique called Differentiated Services (DS). Under DS, the values in the TOS field are called codepoints and are associated with different service levels. (See RFC 2474 for all the details.)

互联网工程任务组（IETF）看到该字段长期闲置，便试图重新启用它。1998 年，RFC 2474 重新定义了 TOS 字段的前 6 位，以支持一种称为区分服务（Differentiated Services，DS）的技术。在区分服务机制下，TOS 字段中的值被称为代码点（codepoints），并与不同的服务级别相关联。（完整细节请参阅 RFC 2474。）

> **[Related Information / 相关信息]** Be sure to read the remainder of this chapter for more information on how IP options are used in datagrams and Chapter 22 for some more context on the use of fragmentation-related fields such as Identification, Fragment Offset, and More Fragments.
>
> 请务必继续阅读本章的剩余部分，以进一步了解 IP 选项在数据报中的用法；同时可参阅第 22 章，了解与分片相关的字段（如标识、片偏移和更多分片）的更多背景知识。

![Table 21-4](images/table_21_4.png)

## IP Datagram Options and Option Format / IP 数据报选项与选项格式

All IP datagrams must include the standard 20-byte header that contains key information such as the source and destination address of the datagram, fragmentation control parameters, length information, and more. In addition to these invariable fields, the creators of IPv4 included the ability to add options that provide additional flexibility in how IP handles datagrams. Use of these options is, of course, optional. However, all devices that handle IP datagrams must be capable of properly reading and handling them.

所有 IP 数据报都必须包含标准的 20 字节报头，其中涵盖数据报的源地址和目的地址、分片控制参数、长度信息等关键内容。除了这些固定不变的字段外，IPv4 的设计者还加入了添加选项（options）的能力，以便为 IP 处理数据报提供额外的灵活性。使用这些选项当然是可选的；不过，所有处理 IP 数据报的设备都必须能够正确读取并处理它们。

The IP datagram may contain zero, one, or more options, so the total length of the Options field in the IP header is variable. Each of the options can be a single byte or multiple bytes in length, depending on how much information the option needs to convey. When more than one option is included, they are concatenated and put into the Options field as a whole. Since the IP header must be a multiple of 32 bits, a Padding field is included if the number of bits in all options together is not a multiple of 32 bits.

IP 数据报中可以包含零个、一个或多个选项，因此 IP 报头中“选项”字段的总长度是可变的。每个选项的长度可以是单字节或多字节，具体取决于该选项需要传达的信息量。当包含多个选项时，它们会首尾相连并作为一个整体放入“选项”字段中。由于 IP 报头的总长度必须是 32 位的整数倍，如果所有选项加起来的位数不是 32 位的倍数，就需要加入“填充”（Padding）字段。

Each IP option has its own subfield format, generally structured as shown in Tables 21-5 and 21-6, and illustrated in Figure 21-3. For most options, all three subfields are used: Option Type, Option Length, and Option Data. For a few simple options, however, this complex substructure is not needed. In those cases, the option type itself communicates all the information required, so the Option Type field appears, and the Option Length and Option Data subfields are omitted.

每个 IP 选项都有其自身的子字段格式，其一般结构如表 21-5 和表 21-6 所示，并在图 21-3 中以图示展示。对于大多数选项而言，都会使用全部三个子字段：选项类型（Option Type）、选项长度（Option Length）和选项数据（Option Data）。然而，对于少数简单选项来说，并不需要如此复杂的子结构；在这些情况下，选项类型本身就已经传达了所需的全部信息，因此仅出现“选项类型”字段，而省略“选项长度”和“选项数据”子字段。

![Table 21-5](images/table_21_5.png)

![Table 21-6](images/table_21_6.png)

Table 21-7 lists the most common IPv4 options, showing the option class, option number, and length for each (a length of 1 indicates that an option consists of only an Option Type field). The table also provides a brief description of how each is used.

表 21-7 列出了最常见的 IPv4 选项，并给出了每个选项的选项类别、选项编号和长度（长度为 1 表示该选项仅由一个“选项类型”字段组成）。该表还简要说明了每个选项的用途。

![Figure 21-3: IPv4 Options field format / 图 21-3：IPv4 选项字段格式](images/fig_21_3.png)

*Figure 21-3: IPv4 Options field format.* This diagram shows the full field format for an IPv4 option. Note that a few simple options may consist of only the Option Type subfield, with the Option Length and Option Data subfields omitted.

*图 21-3：IPv4 选项字段格式。* 该图展示了 IPv4 选项的完整字段格式。请注意，少数简单选项可能仅包含“选项类型”（Option Type）子字段，而省略“选项长度”（Option Length）和“选项数据”（Option Data）子字段。

![Table 21-7](images/table_21_7.png)

> **[Key Concept / 核心概念]** Each IPv4 datagram has a 20-byte mandatory header and may also include one or more options. Each option has its own field format, and most are variable in size.
>
> 每个 IPv4 数据报都有一个 20 字节的强制报头，还可以包含一个或多个选项。每个选项都有其自身的字段格式，且大多数选项的长度都是可变的。

Normally, IP datagrams are routed without any specific instructions from devices about the path a datagram should take from the source to the destination. It’s the job of routers to use routing protocols and to figure out those details. In some cases, however, it may be advantageous to have the source of a datagram specify the route a datagram takes through the network. This process is called source routing.

通常情况下，IP 数据报在路由转发时，设备不会对数据报从源到目的地的路径下达任何具体指令；利用路由协议确定这些路径细节是路由器的职责。然而，在某些情况下，由数据报的源端来指定数据报穿越网络的路径可能会更有优势。这一过程称为源路由（source routing）。

There are two IP options that support source routing. In each, the option includes a list of IP addresses that specify the routers that must be used to reach the destination. When strict source routing is used, the path specified in the option must be used exactly, in sequence, with no other routers permitted to handle the datagram at all. In contrast, loose source routing specifies a list of IP addresses that must be followed in sequence, but it allows intervening hops between the devices on the list. (For full details on the exact structure used by each option type, please refer to RFC 791.)

有两个 IP 选项支持源路由。在这两个选项中，都包含一个 IP 地址列表，用于指定到达目的地必须经过的路由器。使用严格源路由（strict source routing）时，数据报必须严格按照选项中指定的路径顺序传输，完全不允许其他任何路由器处理该数据报。相比之下，宽松源路由（loose source routing）虽然也指定了一个必须按顺序经过的 IP 地址列表，但允许列表中的设备之间存在其他中间跳。（有关每种选项类型所使用精确结构的完整细节，请参阅 RFC 791。）

# Chapter 22: IP Datagram Size, Fragmentation, and Reassembly / 第 22 章：IP 数据报大小、分片与重组

The main responsibility of the Internet Protocol (IP) is to deliver data between internetworked devices. As you saw in the preceding chapter, this requires that data received from higher layers be encapsulated into IP datagrams for transmission. These datagrams are then passed down to the data link layer, where they are sent over physical network links. In order for this to work properly, each datagram must be small enough to fit within the frame format of the underlying technology. If the message is bigger than the maximum frame size of the underlying network, it may be necessary to fragment the message. The datagrams are then sent individually and reassembled into the original message.

互联网协议（IP）的主要职责是在互联网络中的设备之间交付数据。正如你在上一章中所看到的，这要求将从高层接收到的数据封装为 IP 数据报进行传输。随后，这些数据报会被向下传递给数据链路层，并通过物理网络链路发送出去。为了使这一过程正常运行，每个数据报都必须足够小，以适应底层技术的帧格式。如果报文大于底层网络的最大帧大小，就可能需要对该报文进行分片。分片后的数据报将分别发送，最后再重组为原始报文。

IP is designed to manage datagram size and to make fragmentation and reassembly seamless. This chapter explores issues related to managing the size of IP datagrams. I start with an overview of datagram size issues and the important concept of a network’s maximum transmission unit (MTU), discussing why fragmentation is necessary. I then describe the process by which messages are fragmented by the source device, and possibly by routers along the path to the destination, and how they are reassembled by the recipient.

IP 在设计上专门负责管理数据报大小，并使分片与重组过程无缝衔接。本章将探讨与管理 IP 数据报大小相关的各项问题。我首先概述数据报大小问题以及网络的最大传输单元（MTU）这一重要概念，并讨论为何必须进行分片；随后，我将详细说明源设备（以及可能位于通往目的地路径上的路由器）如何对报文进行分片，以及接收方如何将其重组。

> **[Background Information / 背景信息]** Understanding fragmentation and reassembly requires some knowledge of the basic format of IP datagrams and some of the fields they contain. If you haven’t yet read the chapter describing the general format of IP datagrams in Chapter 21, you may wish to review it before proceeding here.
>
> 理解分片与重组需要对 IP 数据报的基本格式及其包含的部分字段有一定了解。如果你尚未阅读第 21 章中关于 IP 数据报通用格式的内容，建议在继续阅读本章之前先回顾一下。

## IP Datagram Size, MTU, and Fragmentation Overview / IP 数据报大小、MTU 与分片概述

As the core network layer protocol of the TCP/IP protocol suite, IP is designed to implement potentially large internetworks of devices. When we work with IP, we get used to the concept of hosts being able to send information back and forth, even though the hosts may be quite far apart. Although we can usually consider the TCP/IP internetwork to be like a large, abstract virtual network of devices, we must always remember that underneath the network layer, data always travels across one or more physical networks. The implementation of IP must take this reality into account as well.

作为 TCP/IP 协议族的核心网络层协议，IP 旨在构建由大量设备组成的互联网络。在使用 IP 时，我们习惯于认为主机之间可以自由地双向收发信息，即便这些主机相距甚远。尽管我们通常可以把 TCP/IP 互联网络看作一个庞大而抽象的虚拟设备网络，但必须始终牢记：在网络层之下，数据始终是跨越一个或多个物理网络进行传输的。IP 的实现也必须将这一现实情况考虑在内。

In order to send messages using IP, we encapsulate the higher-layer data into IP datagrams. These datagrams must then be sent down to the data link layer, where they are further encapsulated into the frames of whatever technology will be used to physically convey them, either directly to their destination or indirectly to the next intermediate step in their journey to their intended recipient. The data link layer implementation puts the entire IP datagram into the data portion (the payload) of its frame format, just as IP puts transport layer messages—transport headers and all—into its IP Data field. This immediately presents us with a potential issue: matching the size of the IP datagram to the size of the underlying data link layer frame size.

为了使用 IP 发送报文，我们需要将高层数据封装成 IP 数据报。这些数据报随后必须向下传递给数据链路层，在那里被进一步封装为特定物理传输技术所使用的帧，进而直接送往目的地，或者间接送往通往预期接收方的下一跳中间节点。数据链路层的实现会将整个 IP 数据报放入其帧格式的数据部分（即载荷），这正如 IP 将传输层报文——连同传输层首部一并——放入其 IP 数据字段一样。这就立刻带来了一个潜在问题：如何使 IP 数据报的大小与底层数据链路层的帧大小相匹配。

### IP Datagram Size and the Underlying Network Frame Size / IP 数据报大小与底层网络帧大小

The underlying network that a device uses to connect to other devices could be a local area network (LAN) connection (like Ethernet or Token Ring), wireless LAN (WLAN) link (such as 802.11), dial-up connection, Digital Subscriber Line (DSL) connection, T1 link, or other wide area network (WAN) connection. Each physical network will generally use its own frame format, and each format has a limit on how much data can be sent in a single frame. If the IP datagram is too large for the data link layer frame format’s payload section, we have a problem!

设备用于连接其他设备的底层网络可能是局域网（LAN）连接（如以太网或令牌环）、无线局域网（WLAN）链路（如 802.11）、拨号连接、数字用户线（DSL）连接、T1 链路或其他广域网（WAN）连接。每种物理网络通常都有各自的帧格式，而每种帧格式对单个帧中能够发送的数据量都有上限。如果 IP 数据报太大，无法装入数据链路层帧格式的载荷部分，问题就出现了！

For example, consider a Fiber Distributed Data Interface (FDDI) network. The maximum size of the data field in FDDI is around 4,470 bytes. This means FDDI can handle an IP datagram of up to 4,470 bytes. In contrast, a regular Ethernet frame uses a frame format that limits the size of the payload it sends to 1,500 bytes. This means that Ethernet cannot deal with IP datagrams greater than 1,500 bytes.

例如，考虑光纤分布式数据接口（FDDI）网络。FDDI 帧中数据字段的最大长度约为 4,470 字节，这意味着 FDDI 能够处理最大 4,470 字节的 IP 数据报。相比之下，常规以太网帧所使用的帧格式将其发送的载荷大小限制为 1,500 字节，这意味着以太网无法处理超过 1,500 字节的 IP 数据报。

Now, remember that in sending a datagram across an internetwork, it may pass across more than one physical network. To access a site on the Internet, for example, we typically send a request through our local router, which then connects to other routers that eventually relay the request to the Internet site. Each hop as the datagram is forwarded may use a different physical network, with a different maximum underlying frame size.

同时请记住，在跨越互联网络发送数据报时，它可能会经过不止一个物理网络。例如，要访问互联网上的某个站点，我们通常会通过本地路由器发送请求，再由该路由器连接至其他路由器，最终将请求中继到目标站点。数据报在转发过程中的每一跳都可能使用不同的物理网络，因而具有不同的底层最大帧大小。

The whole idea behind a network layer protocol is to implement this concept of a virtual network where devices can communicate over great distances. This means that higher layers shouldn’t need to worry about details like the size limits of underlying data link layer technologies. This task falls to IP.

网络层协议的核心理念正是实现这样一种虚拟网络，使设备能够跨越遥远的距离进行通信。这意味着高层协议无需操心底层数据链路层技术的大小限制等细节——这项任务落在了 IP 身上。

### MTU and Datagram Fragmentation / MTU 与数据报分片

Each device on an IP internetwork must know the capacity of its immediate data link layer connection to other devices. This capacity is called the maximum transmission unit (MTU) of the network, also known as the maximum transfer unit. If an IP layer receives a message to be sent across the internetwork, it looks at the size of the message and then computes how large the IP datagram would be after the addition of the 20 or more bytes needed for the IP header. If the total length is greater than the MTU of the underlying network, the IP layer will fragment the message into multiple IP fragments. Thus, if a host is connected to its local network using an Ethernet LAN, it may use an MTU of 1,500 bytes for IP datagrams, and it will fragment anything larger.

IP 互联网络上的每台设备都必须了解其通往其他设备的直接数据链路层连接的传输容量。这一容量称为网络的最大传输单元（MTU，maximum transmission unit，也称 maximum transfer unit）。当 IP 层收到一个需要跨互联网络发送的报文时，它会检查该报文的大小，并计算加上 20 字节或更长的 IP 首部之后整个 IP 数据报的总长度。如果总长度大于底层网络的 MTU，IP 层就会将该报文分割为多个 IP 分片。因此，如果某台主机通过以太网局域网连接到本地网络，它可能会对 IP 数据报采用 1,500 字节的 MTU，并对任何超过该大小的数据报进行分片。

Figure 22-1 shows an example of different MTUs and fragmentation.

图 22-1 展示了不同 MTU 与分片的一个示例。

> **[Key Concept / 核心概念]** The size of the largest IP datagram that can be transmitted over a physical network is called that network’s maximum transmission unit (MTU). If a datagram is passed from a network with a high MTU to one with a low MTU, it must be fragmented to fit the other network’s smaller MTU.
>
> 物理网络上能够传输的最大 IP 数据报大小称为该网络的最大传输单元（MTU）。如果一个数据报从 MTU 较大的网络传递到 MTU 较小的网络，就必须对其进行分片，以适应后一个网络较小的 MTU。

Since some physical networks on the path between devices may have a smaller MTU than others, it may be necessary to fragment the datagram more than once. For example, suppose the source device wants to send an IP message 12,000 bytes long. Its local connection has an MTU of 3,300 bytes. It will need to divide this message into four fragments for transmission: three that are about 3,300 bytes long and a fourth remnant about 2,100 bytes long. (I’m oversimplifying by ignoring the extra headers required; the “The IP Message Fragmentation Process” section later in this chapter includes the full details of the fragmentation process.)

由于设备之间路径上的某些物理网络可能比其他网络具有更小的 MTU，因此有时可能需要对数据报进行多次分片。例如，假设源设备想要发送一个长 12,000 字节的 IP 报文，而其本地连接的 MTU 为 3,300 字节。它需要将该报文分成四个分片进行传输：三个长度约为 3,300 字节，第四个剩余部分长度约为 2,100 字节。（这里我为了简化而忽略了额外所需的首部开销；本章后文的“IP 报文分片过程”一节将详细介绍分片的完整过程。）

![Figure 22-1: IP maximum transmission unit (MTU) and fragmentation. In this simple example, Device A is sending to Device B over a small internetwork consisting of one router and two physical links. The link from Device A to the router has an MTU of 3,300 bytes, but from the router to Device B, it is only 1,300 bytes. Thus, any IP datagrams larger than 1,300 bytes will need to be fragmented. / 图 22-1：IP 最大传输单元（MTU）与分片。在这个简单示例中，设备 A 通过一个由一台路由器和两条物理链路组成的小型互联网络向设备 B 发送数据。从设备 A 到路由器的链路 MTU 为 3,300 字节，但从路由器到设备 B 的链路 MTU 仅为 1,300 字节。因此，任何大于 1,300 字节的 IP 数据报都需要进行分片。](images/fig_22_1.png)

### Multiple-Stage Fragmentation / 多阶段分片

While the IP fragments are in transit, they may need to pass over a hop between two routers where the physical network’s MTU is only 1,300 bytes. In this case, each of the fragments will again need to be fragmented. The 3,300-byte fragments will end up in three pieces each (two of about 1,300 bytes and one of around 700 bytes), and the final 2,100-byte fragment will become a 1,300-byte and 800-byte fragment. So, instead of having four fragments, we will end up with eleven (3 × 3 + 1 × 2) fragments, as shown in Figure 22-2.

当这些 IP 分片在传输途中时，它们可能需要经过两台路由器之间的一跳，而该跳物理网络的 MTU 仅为 1,300 字节。在这种情况下，每一个分片都需要再次被分片。每个 3,300 字节的分片最终会被拆成三块（两块约 1,300 字节，一块约 700 字节），而最后一个 2,100 字节的分片则会变成一个 1,300 字节和一个 800 字节的分片。因此，原本的四个分片最终会变成十一个（3 × 3 + 1 × 2）分片，如图 22-2 所示。

![Figure 22-2: IPv4 datagram fragmentation. This example illustrates a two-step fragmentation of a large IP datagram. The boxes represent datagrams or datagram fragments and are shown to scale. The original datagram is 12,000 bytes, represented by the large, gray box. To transmit this data over the first local link, Device A splits it into four fragments, shown on the left. The first router must fragment each of these into smaller fragments to send them over the 1,300-byte MTU link, as shown on the bottom. Note that the second router does not reassemble the 1,300-byte fragments, even though its link to Device B has an MTU of 3,300 bytes. (The “IP Fragmentation Process” section later in this chapter describes the process by which the fragments in this example are created.) / 图 22-2：IPv4 数据报分片。本示例演示了一个大型 IP 数据报的两步分片过程。图中的方框按比例表示数据报或数据报分片。原始数据报为 12,000 字节，以大型灰色方框表示。为了通过第一条本地链路传输该数据，设备 A 将其拆分为四个分片（如左侧所示）。第一台路由器必须将每个分片进一步拆分为更小的分片，以便通过 MTU 为 1,300 字节的链路发送（如底部所示）。请注意，尽管第二台路由器到设备 B 的链路 MTU 为 3,300 字节，但第二台路由器并不会对这些 1,300 字节的分片进行重组。（本章后文的“IP 分片过程”一节将说明本示例中各个分片的生成过程。）](images/fig_22_2.png)

### Internet Minimum MTU: 576 Bytes / 互联网最小 MTU：576 字节

Routers are required to handle an MTU of at least 576 bytes. This value is specified in RFC 791; it was chosen to allow a data block of at least 512 bytes, plus room for the standard IP header and options. Since this is the minimum size specified in the IP standard, 576 bytes has become a common default MTU value used for IP datagrams. Even if a host is connected over a local network with an MTU larger than 576 bytes, it may choose to use an MTU value of 576 to ensure that no further fragmentation will be required by intermediate routers.

路由器必须能够处理至少 576 字节的 MTU。这一数值由 RFC 791 规定，选定它的目的是允许携带至少 512 字节的数据块，并为标准 IP 首部及选项留出空间。由于这是 IP 标准规定的最小尺寸，576 字节已成为 IP 数据报常用的默认 MTU 值。即使主机所连接的本地网络具有大于 576 字节的 MTU，主机也可能会选择使用 576 字节的 MTU 值，以确保中间路由器无需对其进行进一步分片。

> **[Note / 说明]** While intermediate routers may further fragment an already-fragmented IP message, they do not reassemble fragments. Reassembly is done only by the recipient device. This has some advantages and some disadvantages, as we will see when we examine the reassembly process in the “IP Message Reassembly” section later in this chapter.
>
> 虽然中间路由器可以对已经分片的 IP 报文进行进一步分片，但它们不会重组分片。重组操作仅由接收方设备执行。这种设计既有优点也有缺点，我们在本章后文的“IP 报文重组”一节中探讨重组过程时将会看到。

### MTU Path Discovery / MTU 路径发现

When we’re trying to send a great deal of data, efficiency in message transmissions becomes important. The larger the IP datagram we send, the smaller the percentage of bytes wasted for overhead such as header fields. This means that, ideally, we want to use the largest MTU possible without requiring fragmentation for its transmission.

当我们需要发送大量数据时，报文传输的效率就变得至关重要。我们发送的 IP 数据报越大，用于首部字段等协议开销的字节占比就越小。这意味着，理想情况下，我们希望在不触发分片的前提下，使用尽可能大的 MTU。

To determine the optimal MTU to use for a route between two devices, we would need to know the MTU of every link on that route—information that the endpoints of the connection simply don’t have. However, the connection endpoint can determine the MTU of the overall route by using MTU path discovery, which uses an error-reporting mechanism built into TCP/IP Internet Control Message Protocol (ICMP).

要确定两台设备之间某条路由的最佳 MTU，我们需要知道该路由上每一条链路的 MTU——但连接的端点根本不掌握这些信息。不过，连接端点可以通过 MTU 路径发现（MTU path discovery）来确定整条路由的 MTU，该机制利用了内置于 TCP/IP 互联网控制报文协议（ICMP）中的差错报告机制。

One of the message types defined in ICMP version 4 (ICMPv4) is the Destination Unreachable message (see Chapter 32), which is returned under various conditions where an IP datagram cannot be delivered. One of these situations is when a datagram is too large to be forwarded by a router over a physical link, but this datagram has its Don’t Fragment (DF) flag set to prevent fragmentation. In this case, the datagram must be discarded and a Destination Unreachable message sent back to the source. A device can exploit this capability by testing the path with datagrams of different sizes, to see how large they must be before they are rejected.

ICMP 第 4 版（ICMPv4）定义的报文类型之一是目的不可达（Destination Unreachable）报文（参见第 32 章），它在 IP 数据报因各种原因无法交付时返回。其中一种情况是：数据报太大，路由器无法通过某条物理链路将其转发，但该数据报又设置了不分片（DF，Don’t Fragment）标志以禁止分片。此时，路由器必须丢弃该数据报，并向源端发回一条目的不可达报文。设备可以利用这一特性，使用不同大小的数据报来探测路径，从而确定数据报大到何种程度会被拒绝。

The source node typically sends a datagram that has the MTU of its local physical link, since that represents an upper bound for any path to or from that device. If this datagram goes through without any errors, the device knows it can use that value for future datagrams to that destination. If it gets back any Destination Unreachable - Fragmentation Needed and DF Set messages, it knows that a link between it and the destination has a smaller MTU. It tries again using a smaller datagram size, and it continues until it finds the largest MTU that can be used on the path.

源节点通常会发送一个大小等于其本地物理链路 MTU 的数据报，因为该值代表了进出该设备的任何路径的上限。如果这个数据报顺利通过且没有返回任何错误，设备就知道后续发往该目的地的数据报都可以使用这一数值。如果收到了“目的不可达——需要分片且已设置 DF（Destination Unreachable - Fragmentation Needed and DF Set）”报文，源节点就知道自己与目的地之间的某条链路具有更小的 MTU。于是它会换用更小的数据报大小再次尝试，如此持续下去，直到找到该路径上能够使用的最大 MTU。

## IP Message Fragmentation Process / IP 报文分片过程

As explained in the previous section, when an IP datagram is too large for the MTU of the underlying data link layer technology used for the next leg of its journey, it must be fragmented before it can be sent across the network. The higher-layer message to be transmitted is not sent in a single IP datagram, but rather broken down into fragments that are sent separately. In some cases, the fragments themselves may need to be fragmented further.

如上一节所述，当一个 IP 数据报大于下一段传输所使用的底层数据链路层技术的 MTU 时，必须先对其进行分片，然后才能通过网络发送。待传输的高层报文并非装在单个 IP 数据报中发送，而是被拆分成多个分片分别发送。在某些情况下，这些分片本身还可能需要被进一步分片。

Fragmentation is key to implementing a network-layer internetwork that is independent of lower-layer details, but it introduces significant complexity to IP. Remember that IP is an unreliable, connectionless protocol. IP datagrams can take any of several routes on their way from the source to the destination, and some may not even make it to the destination at all. When a message is fragmented, this converts a single datagram into many, which introduces several new concerns:

分片是实现独立于底层细节的网络层互联网络的关键，但它也为 IP 引入了相当大的复杂性。请记住，IP 是一种不可靠、无连接的协议。IP 数据报在从源端前往目的地的途中可能走多条不同路由中的任意一条，有些甚至根本无法到达目的地。当一个报文被分片后，单个数据报变成了多个数据报，从而带来了几个新的问题：

**Sequencing and Placement:** The fragments will typically be sent in sequential order from the beginning of the message to the end, but they won’t necessarily show up in the order in which they were sent. The receiving device must be able to determine the sequence of the fragments to reassemble them in the correct order. In fact, some implementations send the last fragment first, so the receiving device will immediately know the full size of the original, complete datagram. This makes keeping track of the order of segments even more essential.

**排序与定位：** 分片通常按从报文开头到结尾的顺序发送，但它们到达接收端时未必遵循发送顺序。接收设备必须能够确定各分片的先后顺序，才能按正确次序将其重组。事实上，有些实现会先发送最后一个分片，以便接收设备立即得知原始完整数据报的总大小。这使得跟踪各片段的顺序变得更加必不可少。

**Separation of Fragmented Messages:** A source device may need to send more than one fragmented message at a time, or it may send multiple datagrams that are fragmented en route. This means that the destination may be receiving multiple sets of fragments that must be put back together. Imagine a box containing pieces from two, three, or more jigsaw puzzles, and you understand this issue.

**区分不同的分片报文：** 源设备可能同时需要发送不止一个分片报文，或者发送了多个在途中被分片的数据报。这意味着目的地可能同时收到多组需要分别拼合的分片。想象一个盒子里混装着两副、三副甚至更多副拼图的碎片，你就能理解这个问题了。

**Completion:** The destination device must be able to tell when it has received all of the fragments so it knows when to start reassembly (or when to give up if it didn’t get all the pieces).

**完整性判断：** 目的设备必须能够判断何时已经收齐了所有分片，以便知道何时开始重组（或者在未能收齐所有片段时决定何时放弃）。

To address these concerns and allow the proper reassembly of the fragmented message, IP includes several fields in the IP format header that convey information from the source to the destination about the fragments. Some of these fields contain a common value for all the fragments of the message; others are different for each fragment.

为了解决这些问题并确保分片报文能够正确重组，IP 在 IP 首部格式中包含了多个字段，用于从源端向目的端传递有关分片的信息。其中一些字段在该报文的所有分片中取值相同，另一些字段则因分片而异。

### The IP Fragmentation Process / IP 分片过程

The device performing the fragmentation follows a specific algorithm to divide the message into fragments for transmission. The exact implementation of the fragmentation process depends on the device. For example, consider an IP message 12,000 bytes wide (including the 20-byte IP header) that needs to be sent over a link with an MTU of 3,300 bytes. Figure 22-3 depicts a typical method by which this fragmentation might be performed.

执行分片的设备会遵循特定算法将报文拆分为多个分片以便传输。分片过程的具体实现取决于设备本身。例如，考虑一个总长 12,000 字节（包含 20 字节 IP 首部）的 IP 报文，需要通过一条 MTU 为 3,300 字节的链路发送。图 22-3 描绘了执行这种分片的一种典型方法。

![Figure 22-3: IPv4 datagram fragmentation process. In this diagram, the MF and Fragment Offset fields of each fragment are shown for reference. The Data fields are shown to scale (the length of each is proportional to the number of bytes in the fragment). / 图 22-3：IPv4 数据报分片过程。本图标出了每个分片的 MF 字段和片偏移（Fragment Offset）字段以供参考。各分片的数据字段均按比例绘制（每个数据字段的长度与该分片中的字节数成正比）。](images/fig_22_3.png)

The four fragments shown in Figure 22-3 are created as follows:

图 22-3 中所示的四个分片按如下步骤生成：

- The first fragment is created by taking the first 3,300 bytes of the 12,000-byte IP datagram. This includes the original header, which becomes the IP header of the first fragment (with certain fields changed, as described in the next section). So, 3,280 bytes of data are in the first fragment. This leaves 8,700 bytes (11,980 − 3,280) to encapsulate.

  第一个分片通过截取 12,000 字节 IP 数据报的前 3,300 字节生成。其中包括原始首部，它将成为第一个分片的 IP 首部（其中某些字段会被修改，下一节将对此进行说明）。因此，第一个分片包含 3,280 字节的数据，还剩下 8,700 字节（11,980 − 3,280）的数据待封装。

- The next 3,280 bytes of data are taken from the 8,700 bytes that remain after the first fragment is built and paired with a new header to create the second fragment. This leaves 5,420 bytes.

  从构建第一个分片后剩余的 8,700 字节中再取出接下来的 3,280 字节数据，并配上一个新首部，生成第二个分片。此时还剩 5,420 字节。

- The third fragment is created from the next 3,280 bytes of data, with a 20-byte header. This leaves 2,140 bytes of data.

  第三个分片由接下来的 3,280 字节数据加上一个 20 字节的首部构成。此时还剩 2,140 字节的数据。

- The remaining 2,140 bytes are placed into the fourth fragment, with a 20-byte header.

  剩余的 2,140 字节数据加上一个 20 字节的首部，放入第四个分片中。

There are two important points here. First, IP fragmentation does not work by fully encapsulating the original IP message into the Data fields of the fragments. If this were the case, the first 20 bytes of the Data field of the first fragment would contain the original IP header. (This technique is used by some other protocols, such as the PPP Multilink Protocol, discussed in Chapter 9.) The original IP header is transformed into the IP header of the first fragment.

这里有两个要点值得注意。第一，IP 分片并不是将原始 IP 报文完整地封装进各个分片的数据字段中。如果那样做的话，第一个分片的数据字段的前 20 字节就会包含原始 IP 首部。（某些其他协议确实采用了这种技术，例如第 9 章讨论的 PPP 多链路协议。）相反，原始 IP 首部会直接转化为第一个分片的 IP 首部。

Second, note that the total number of bytes transmitted increases: we are sending 12,060 bytes (3,300 × 3 + 2,160), instead of 12,000 bytes. The extra 60 bytes are from the additional headers in the second, third, and fourth fragments. (The increase in size could theoretically be even larger if the headers contain options.)

第二，请注意实际传输的总字节数增加了：我们发送的是 12,060 字节（3,300 × 3 + 2,160），而不是原来的 12,000 字节。多出的 60 字节来自第二、第三和第四个分片中新增的首部。（如果首部包含选项，增加的字节数在理论上还会更大。）

### Fragmentation-Related IP Datagram Header Fields / 与分片相关的 IP 数据报首部字段

When a sending device or router fragments a datagram, it must provide information that will allow the receiving device to identify the fragments and reassemble them into the original datagram. This information is recorded by the fragmenting device in a number of fields in the IP datagram header:

当发送设备或路由器对数据报进行分片时，它必须提供必要的信息，使接收设备能够识别各个分片并将它们重组为原始数据报。执行分片的设备会将这些信息记录在 IP 数据报首部的以下几个字段中：

**Total Length:** After fragmenting, the Total Length field indicates the length of each fragment, not the length of the overall message. Normally, the fragment size is selected to match the MTU value in bytes. However, fragments must have a length that is a multiple of 8, to allow proper offset specification (handled by the Fragment Offset field). The last fragment will usually be shorter than the others because it will contain a leftover piece, unless the message length happens to be an exact multiple of the fragment size.

**总长度（Total Length）：** 分片之后，总长度字段表示的是每个分片自身的长度，而非整个报文的长度。通常，分片大小会按字节数选定为与 MTU 值相匹配。不过，分片数据长度必须是 8 的倍数，以便准确指定偏移量（由片偏移字段处理）。最后一个分片通常比其他分片短，因为它承载的是剩余部分——除非报文长度恰好是分片大小的整数倍。

**Identification:** To solve the problem of pieces from many jigsaw puzzles in the same box, a unique identifier is assigned to each message being fragmented. This is like writing a different number on the bottom of each piece of a jigsaw puzzle before tossing it in the box. This value is placed in the Identification field in the IP header of each fragment sent. The Identification field is 16 bits wide, so a total of 65,536 different identifiers can be used. Obviously, we want to make sure that each message that is being fragmented for delivery has a different identifier. The source can decide how it generates unique identifiers. This may be done through something as simple as a counter that is incremented each time a new set of fragments is created.

**标识（Identification）：** 为了解决同一个盒子里混有多副拼图碎片的问题，系统会为每个被分片的报文分配一个唯一标识符。这就像在把拼图丢进盒子之前，给每一副拼图的所有碎片背面写上相同的编号、而不同拼图写上不同编号一样。该数值被填入所发送的每个分片的 IP 首部标识字段中。标识字段宽 16 位，因此总共可以使用 65,536 个不同的标识符。显然，我们希望确保每个正在分片传输的报文都拥有不同的标识符。源端可以自行决定如何生成唯一标识符，例如简单地使用一个计数器，每次创建新的一组分片时就将其加 1。

**More Fragments:** The More Fragments flag is set to a 1 for all fragments except the last one, which has it set to 0. When the fragment with a value of 0 in the More Fragments flag is seen, the destination knows it has received the last fragment of the message.

**更多分片（More Fragments，MF）：** 除最后一个分片将该标志置为 0 之外，其余所有分片的更多分片标志均置为 1。当目的端看到更多分片标志为 0 的分片时，就知道已经收到了该报文的最后一个分片。

**Fragment Offset:** The Fragment Offset field solves the problem of sequencing fragments by indicating to the recipient device where in the overall message each particular fragment should be placed. The field is 13 bits wide, so the offset can be from 0 to 8,191. Fragments are specified in units of 8 bytes, which is why fragment length must be a multiple of 8. Uncoincidentally, 8,191 × 8 is 65,528, just about the maximum size allowed for an IP datagram. In the example shown in Figure 22-3, the first fragment would have a Fragment Offset of 0, the second would have an offset of 410 (3,280 / 8), the third would have an offset of 820 (6,560 / 8), and the fourth would have an offset of 1,230.

**片偏移（Fragment Offset）：** 片偏移字段通过向接收设备指明每个分片在整个报文中应当放置的位置，解决了分片排序的问题。该字段宽 13 位，因此偏移值的范围为 0 到 8,191。偏移量以 8 字节为单位进行计量，这也是分片数据长度必须为 8 的倍数的原因。并非巧合的是，8,191 × 8 等于 65,528，几乎恰好是 IP 数据报所允许的最大长度。在图 22-3 所示的示例中，第一个分片的片偏移为 0，第二个为 410（3,280 / 8），第三个为 820（6,560 / 8），第四个则为 1,230。

An IP datagram has a couple of other fields related to fragmentation. First, if a datagram containing options must be fragmented, some of the options may be copied to each of the fragments. This is controlled by the Copied flag in each option field.

IP 数据报中还有另外几个与分片相关的字段。首先，如果一个包含选项的数据报必须被分片，其中某些选项可能需要复制到每一个分片中，这由每个选项字段中的复制（Copied）标志来控制。

Second, in the IP header, there is a flag called Don’t Fragment. This field can be set to 1 by a transmitting device to specify that a datagram should not be fragmented in transit. This may be used in certain circumstances where the entire message must be delivered intact for some reason. It may also be used if the destination device has a limited IP implementation and cannot reassemble fragments, and it is also used for testing the MTU of a link. Normally, however, devices don’t care about fragmentation, and this field is left at 0.

其次，IP 首部中有一个名为不分片（Don’t Fragment，DF）的标志。发送设备可以将该字段置为 1，以指明该数据报在传输途中不得被分片。在某些出于特定原因必须完整交付整个报文的场景下会用到这一标志；如果目的设备的 IP 实现受限而无法重组分片，也可能会使用它；此外，它还被用于测试链路的 MTU。但在通常情况下，设备并不介意分片，该字段保持为 0。

If a router encounters a datagram too large to pass over the next physical network but with the Don’t Fragment bit set to 1, it cannot fragment the datagram and it cannot pass it along either, so it is stuck. It will generally drop the datagram and return an ICMP Destination Unreachable error message: “Fragmentation Needed and Don’t Fragment Bit Set.” This is used in MTU path discovery, as described earlier in this chapter.

如果路由器遇到一个过大而无法通过下一个物理网络、同时不分片位又被置为 1 的数据报，它既不能对其分片，也无法将其转发，因而陷入两难。此时，路由器通常会丢弃该数据报，并返回一个 ICMP 目的不可达差错报文：“需要分片且已设置不分片位（Fragmentation Needed and Don’t Fragment Bit Set）”。正如本章前文所述，这正是 MTU 路径发现所利用的机制。

> **[Key Concept / 核心概念]** When an MTU requirement forces a datagram to be fragmented, it is split into several smaller IP datagrams, each containing part of the original. The header of the original datagram is changed into the header of the first fragment, and new headers are created for the other fragments. Each is set to the same Identification value to mark them as part of the same original datagram. The Fragment Offset of each is set to the location where the fragment belongs in the original. The More Fragments field is set to 1 for all fragments but the last, to let the recipient know when it has received all the fragments.
>
> 当 MTU 要求迫使数据报必须分片时，它会被拆分为多个较小的 IP 数据报，每个分片包含原始数据报的一部分。原始数据报的首部会修改为第一个分片的首部，其余分片则会生成新的首部。每个分片都设置为相同的标识（Identification）值，以表明它们属于同一个原始数据报；每个分片的片偏移（Fragment Offset）都设置为该分片在原始数据报中的对应位置；除最后一个分片外，所有分片的更多分片（More Fragments）字段均置为 1，以便接收方得知何时已收齐所有分片。

## IP Message Reassembly / IP 报文重组

When a datagram is fragmented, it becomes multiple fragment datagrams. The destination of the overall message must collect these fragments and reassemble them into the original message.

当一个数据报被分片后，它会变成多个分片数据报。整个报文的目的端必须收集这些分片，并将它们重新组装成原始报文。

While reassembly is the complement to fragmentation, the two processes are not symmetric. A primary differentiation between the two is that intermediate routers can fragment a single datagram or further fragment a datagram that is already a fragment, but intermediate devices do not perform reassembly; reassembly happens only at the message’s ultimate destination. Thus, if a datagram at an intermediate router on one side of a physical network with an MTU of 1,300 bytes causes fragmentation of a 3,300-byte datagram, the router on the other end of this 1,300 MTU link will not restore the 3,300-byte datagram to its original state. It will send all the 1,300-byte fragments on down the internetwork, as shown in Figure 22-2, earlier in the chapter.

尽管重组是分片的逆过程，但两者并不对称。两者之间最主要的区别在于：中间路由器既可以对单个数据报进行分片，也可以对已经是分片的数据报进行进一步分片，但中间设备绝不执行重组；重组只发生在报文的最终目的地。因此，如果位于 MTU 为 1,300 字节的物理网络一侧的中间路由器将一个 3,300 字节的数据报分片，那么位于这条 1,300 字节 MTU 链路另一端的路由器并不会把该 3,300 字节的数据报恢复原状，而是会将所有 1,300 字节的分片继续沿互联网络向下游转发，正如本章前面的图 22-2 所示。

In IP version 4 (IPv4), fragmentation can be performed by a router between the source and destination of an IP datagram, but reassembly is done only by the destination device.

在 IP 第 4 版（IPv4）中，分片可以由位于 IP 数据报源端和目的端之间的路由器执行，但重组只能由目的设备完成。

There are a number of reasons why the decision was made to implement IP reassembly this way. Perhaps the most important reason is that fragments can take different routes to get from the source to destination, so any given router may not see all the fragments in a message. Another reason is that if routers needed to worry about reassembling fragments, their complexity would increase. Finally, reassembly of a message requires that we wait for all fragments before sending on the reassembled message. Having routers do this would slow down routing. Since routers don’t reassemble messages, they can immediately forward all fragments on to the ultimate recipient.

之所以决定以这种方式实现 IP 重组，有多方面的原因。或许最重要的一点是，分片在从源端前往目的地的途中可能走不同的路由，因此任何一台路由器都未必能看到某个报文的全部分片。另一个原因是，如果路由器还需要处理分片重组，其复杂度将会大幅增加。最后，重组一个报文需要等待所有分片到齐后才能继续转发重组后的报文，让路由器承担这项工作会拖慢路由速度。由于路由器不负责重组报文，它们可以立即将收到的所有分片转发给最终接收方。

However, there are drawbacks to this design as well. One is that it results in more, smaller fragments traveling over longer routes than if intermediate reassembly occurred. This increases the chances of a fragment getting lost and the entire message being discarded. Another is a potential inefficiency in the utilization of data link layer frame capacity. In the example of a 3,300-byte datagram being fragmented for a 1,300-byte MTU link, the 1,300-byte fragments would not be reassembled back into a 3,300-byte datagram at the end of the 1,300-MTU link. If the next link after that one also had an MTU of 3,300 bytes, we would need to send three frames, each encapsulating a 1,300-byte fragment, instead of a single larger frame, which is slightly slower.

不过，这种设计也存在缺点。其一是与执行中间重组相比，会有更多更小的分片在更长的路径上传输，这增加了某个分片丢失进而导致整个报文被丢弃的概率。其二是可能导致数据链路层帧容量的利用率低下。仍以 3,300 字节数据报在 1,300 字节 MTU 链路上被分片为例，这些 1,300 字节的分片在离开该 1,300 字节 MTU 链路后不会被重新组装回 3,300 字节的数据报。如果紧接着的下一条链路 MTU 同样为 3,300 字节，我们仍需发送三个帧（每个帧封装一个 1,300 字节的分片），而不是发送单个较大的帧，这会使传输略微变慢。

As described in the previous section, several IP header fields are filled in when a message is fragmented to give the receiving device the information it requires to properly reassemble the fragments. The receiving device follows a procedure to keep track of the fragments as they are received and build up its copy of the total received message from the source device. Most of its efforts are geared toward dealing with the potential difficulties associated with IP being an unreliable protocol.

如上一节所述，在报文分片时会填写多个 IP 首部字段，以向接收设备提供正确重组分片所需的信息。接收设备遵循一套流程来跟踪陆续到达的分片，并逐步拼出从源设备接收到的完整报文副本。它的大部分工作都旨在应对因 IP 是不可靠协议而带来的潜在难题。

The details of implementation of the reassembly process are specific to each device, but reassembly generally includes the following functions:

重组过程的具体实现细节因设备而异，但通常包含以下几项功能：

**Fragment Recognition and Fragmented Message Identification:** The recipient knows it has received a message fragment the first time it sees a datagram with the More Fragments bit set to 1 or the Fragment Offset a value other than 0. It identifies the message based on the source and destination IP addresses, the protocol specified in the header, and the Identification field generated by the sender.

**分片识别与分片报文标识：** 当接收方首次看到一个更多分片位为 1 或片偏移值不为 0 的数据报时，它就知道自己收到了一个报文分片。接收方依据源 IP 地址、目的 IP 地址、首部中指定的协议以及发送方生成的标识（Identification）字段来识别该报文。

**Buffer Initialization:** The receiving device initializes a buffer where it can store the fragments of the message as they are received. It keeps track of which portions of this buffer have been filled with received fragments, perhaps using a special table. By doing this, it knows when the buffer is partially filled with received fragments and when it is completely full.

**缓冲区初始化：** 接收设备会初始化一个缓冲区，用于存放陆续收到的报文分片。它会跟踪该缓冲区中哪些部分已被收到的分片填满（例如借助一张专用表）。通过这种方式，它就能掌握缓冲区何时处于部分填充状态，何时已被完全填满。

**Timer Initialization:** The receiving device sets up a timer for reassembly of the message. Since it is possible that some fragments may never show up, this timer ensures that the device will not wait an infinite time trying to reassemble the message.

**定时器初始化：** 接收设备会为该报文的重组启动一个定时器。由于某些分片有可能永远不会到达，该定时器可以确保设备不会无休止地等待重组该报文。

**Fragment Receipt and Processing:** Whenever a fragment of this message arrives (as indicated by its having the same source and destination addresses, protocol, and Identification as the first fragment), the fragment is processed. It is inserted into the message buffer in the location indicated by its Fragment Offset field. The device also makes note of the fact that this portion of the message has been received.

**分片接收与处理：** 每当该报文的某个分片到达时（表现为其源地址、目的地址、协议和标识字段均与第一个分片相同），设备就会对其进行处理，将其插入报文缓冲区中由其片偏移字段所指示的位置，并记录报文的这一部分已经收到。

Reassembly is complete when the entire buffer has been filled and the fragment with the More Fragments bit set to 0 is received, indicating that it is the last fragment of the datagram. The reassembled datagram is then processed in the same way as a normal, unfragmented datagram. On the other hand, if the timer for the reassembly expires with any of the fragments missing, the message cannot be reconstructed. The fragments are discarded, and an ICMP Time Exceeded message is generated. Since IP is unreliable, it relies on higher-layer protocols such as the Transmission Control Protocol (TCP) to determine that the message was not properly received and then retransmit it.

当整个缓冲区都已填满，并且收到了更多分片位为 0 的分片（表明这是该数据报的最后一个分片）时，重组即告完成。随后，重组后的数据报会像普通的未分片数据报一样得到处理。另一方面，如果在重组定时器超时时仍有任何分片缺失，该报文就无法重建；所有已收到的分片都将被丢弃，并生成一条 ICMP 超时（Time Exceeded）报文。由于 IP 是不可靠的，它依赖传输控制协议（TCP）等高层协议来发现报文未能正确接收并重新传输。

# Chapter 23: IP Routing and Multicasting / 第 23 章：IP 路由与多播

The essential functions of Internet Protocol (IP) datagram encapsulation and addressing are sometimes compared to putting a letter in an envelope and then writing the address of the recipient on it. Once our IP datagram “envelope” is filled and labeled, it is ready to go, but it’s still sitting on our desk. The last of the main functions of IP is to get the envelope to our intended recipient. This is the process of datagram delivery. When the recipient is not on our local network, this delivery requires that the datagram be routed from our network to the one where the destination resides.

互联网协议（IP）数据报封装与编址的核心功能，有时会被比作把信装进信封并在信封上写下收件人地址。一旦我们的 IP 数据报“信封”装好并贴好地址标签，它就做好了出发的准备，但此时它仍然静静地躺在我们的书桌上。IP 的最后一项主要功能，就是把这个信封送到预期收件人手中，这一过程称为数据报交付（datagram delivery）。当收件人不在我们的本地网络中时，这种交付就需要将数据报从我们的网络路由到目的设备所在的网络。

This chapter concludes our look at IP version 4 (IPv4) with a discussion of some of the particulars of how it routes datagrams over an internetwork. I begin with an overview of the process and contrast direct and indirect delivery of data between devices. I discuss the main method used to route datagrams over the internetwork, and I explain briefly how IP routing tables are built and maintained. I describe how the move from classful to classless addressing using Classless Inter-Domain Routing (CIDR) has impacted routing.

本章将探讨 IP 第 4 版（IPv4）在互联网络中路由数据报的一些具体细节，以此结束我们对 IPv4 的介绍。我首先概述这一过程，并对比设备之间数据的直接交付与间接交付；接着讨论在互联网络中路由数据报的主要方法，简要说明 IP 路由表是如何构建和维护的；然后阐述采用无类别域间路由（CIDR）从分类编址转向无类别编址后对路由产生的影响。

I conclude with a brief look at the issues related to IP multicasting. Multicasting isn’t really a part of routing, but many of the issues in multicasting are related to datagram delivery and routing.

最后，我将简要探讨与 IP 多播（multicasting）相关的问题。多播严格来说并不属于路由的一部分，但多播中的许多问题都与数据报交付和路由密切相关。

> **[Related Information / 相关信息]** This chapter focuses on routing issues that are directly related to how IP works. Routing is a complex and important topic in networking, and you’ll find much more information about it in Chapters 37 through 41.
>
> 本章重点讨论与 IP 工作原理直接相关的路由问题。路由是网络技术中一个复杂且重要的主题，你可以在第 37 章至第 41 章中找到更多详细信息。

## IP Datagram Delivery / IP 数据报交付

The overall job of IP is to transmit messages from higher-layer protocols over an internetwork of devices. These messages must be packaged and addressed, and fragmented if necessary, and then they must be delivered. The process of delivery can be either simple or complex, depending on the proximity of the source and destination devices. We can divide all IP datagram deliveries into two general types: direct delivery and indirect delivery. Figure 23-1 shows some examples of IP datagram delivery types.

IP 的总体职责是在由众多设备组成的互联网络中传输来自高层协议的报文。这些报文必须经过封装与编址，必要时还需进行分片，然后才能进行交付。交付过程可能简单也可能复杂，具体取决于源设备与目的设备之间的远近关系。我们可以将所有 IP 数据报的交付分为两大类：直接交付（direct delivery）和间接交付（indirect delivery）。图 23-1 展示了几种 IP 数据报交付类型的示例。

![Figure 23-1: Direct and indirect (routed) delivery of IP datagrams / 图 23-1：IP 数据报的直接交付与间接（路由）交付](images/fig_23_1.png)

*Figure 23-1: Direct and indirect (routed) delivery of IP datagrams. This diagram shows three examples of IP datagram delivery. The first transmission (#1, dark arrow) shows a direct delivery between two devices on the local network. The second (#2, light arrow) shows indirect delivery within the local network, between a client and server separated by a router. The third (#3, medium arrow) shows a more distant indirect delivery, between a client on the local network and a server across the Internet.*

*图 23-1：IP 数据报的直接交付与间接（路由）交付。该图展示了三个 IP 数据报交付示例。第一次传输（#1，深色箭头）表示本地网络中两台设备之间的直接交付。第二次传输（#2，浅色箭头）表示本地网络内部、被路由器隔开的客户端与服务器之间的间接交付。第三次传输（#3，中等深浅箭头）表示更远距离的间接交付，即本地网络中的客户端与互联网另一端服务器之间的交付。*

### Direct Datagram Delivery / 直接数据报交付

When datagrams are sent between two devices on the same physical network, the datagrams may be delivered directly from the source to the destination. For example, if you wanted to deliver a letter to a neighbor on your street, you would probably just put her name on the envelope and stick it right in her mailbox.

当数据报在同一物理网络上的两台设备之间发送时，数据报可以从源设备直接交付给目的设备。例如，如果你想把一封信送给同街的邻居，你很可能只需在信封上写上她的名字，然后直接塞进她的信箱即可。

Direct delivery is obviously a simple delivery method. The source simply sends the IP datagram down to its data link layer implementation. The data link layer encapsulates the datagram in a frame that is sent over the physical network directly to the recipient’s data link layer, which passes it up to the IP layer.

直接交付显然是一种简单的交付方式。源设备只需将 IP 数据报向下传递给其数据链路层实现，数据链路层将数据报封装在帧中，通过物理网络直接发送给接收方的数据链路层，接收方的数据链路层再将其向上传递给 IP 层。

### Indirect Datagram Delivery (Routing) / 间接数据报交付（路由）

When two devices are not on the same physical network, the delivery of datagrams from one to the other is indirect. Since the source device cannot see the destination on its local network, it must send the datagram through one or more intermediate devices to deliver it. Indirect delivery is like mailing a letter to a friend in a different city. You don’t deliver it yourself; you use the postal system. The letter journeys through the postal system, possibly taking several intermediate steps, and ends up in your friend’s neighborhood, where a postal carrier puts it into his mailbox.

当两台设备不在同一物理网络上时，它们之间的数据报交付就是间接的。由于源设备在本地网络上看不到目的设备，它必须通过一台或多台中间设备来转发该数据报。间接交付就像给外地的朋友寄信：你不会亲自去送，而是借助邮政系统。信件在邮政系统中辗转传递，可能经过若干中间环节，最终到达你朋友所在的街区，由邮递员投递进他的信箱。

Indirect delivery is much more complicated, because we can’t send the data straight to the recipient. In fact, we usually will not even know exactly where the recipient is. Sure, we have its address, but we may not know what network it is on, or where that network is relative to our own. (If I told you my address, you would know it’s somewhere in Bennington, Vermont, but could you find it?) Just as we must rely on the postal system in the envelope analogy, we must rely on the internetwork itself to indirectly deliver datagrams. And like the postal system, IP doesn’t require you to know how to get the message to its recipient; you just put it into the system.

间接交付要复杂得多，因为我们无法把数据直接发给收件人。事实上，我们通常甚至不知道收件人的确切位置。诚然，我们有它的地址，但我们可能并不知道它位于哪个网络，也不知道该网络相对于我们自身网络的位置。（如果我告诉你我的地址，你会知道它在佛蒙特州本宁顿的某个地方，但你能找到它吗？）正如在信封类比中我们必须依赖邮政系统一样，我们也必须依赖互联网络本身来间接交付数据报。与邮政系统类似，IP 并不要求你知道如何把报文送到收件人手中，你只需将其投入系统即可。

The devices that accomplish this magic of indirect delivery are generally known as routers, and indirect delivery is more commonly called routing. Like entrusting a letter to your local mail carrier or mailbox, a host that needs to deliver a message to a distant device generally sends datagrams to its local router. The router connects to one or more other routers, and they each maintain information about where to send datagrams so that they reach their final destination.

实现这种间接交付“魔力”的设备通常称为路由器（router），而间接交付则更常被称为路由（routing）。就像把信交给当地邮递员或投进邮筒一样，需要向远端设备发送报文的主机通常会将数据报发送给自己的本地路由器。该路由器连接到一台或多台其他路由器，每台路由器都维护着关于应将数据报发往何处才能到达最终目的地的路由信息。

Indirect delivery is almost always required when communicating with distant devices, such as those on the Internet or across a wide area network (WAN) link. However, it may also be needed even to send a message to a device in the next room of your office, if that device is not connected directly to your device at layer 2.

在与远端设备通信时（例如在互联网上或跨越广域网 WAN 链路），几乎总是需要间接交付。不过，即便只是向你办公室隔壁房间的设备发送消息，只要该设备在二层未与你的设备直接相连，也同样需要间接交付。

> **[Note / 说明]** In the past, routers were often called gateways. Today, this term more generally can refer to devices that connect networks in a variety of ways. You will still sometimes hear routers called gateways, especially in the context of terms like default gateway, but since it is ambiguous, the term router is preferred.
>
> 过去，路由器常被称为网关（gateway）。如今，这个术语更宽泛地指代以各种方式连接网络的设备。有时你仍会听到人们把路由器称作网关，尤其是在“默认网关（default gateway）”这类术语的语境下；但由于“网关”一词存在歧义，现在更倾向于使用“路由器”这一术语。

### The Relationship Between Datagram Routing and Addressing / 数据报路由与编址的关系

Each time a datagram is to be sent, the sender must determine first whether it can be delivered directly or if routing is required. IP addressing is what allows a device to quickly determine whether or not it is on the same network as its intended recipient. The following are the three main categories of addressing (see Chapter 16):

每次发送数据报时，发送方都必须首先判断该数据报是可以直接交付，还是需要进行路由。正是 IP 编址机制使设备能够快速判断自己与目标收件人是否处于同一网络。以下是编址的三大主要类别（参见第 16 章）：

**Conventional Classful Addressing** We know the class of each address by looking at the first few bits. This tells us which bits of an address are the network ID. If the network ID of the destination is the same as our own, the recipient is on the same network; otherwise, it is not. Refer to Chapter 17 for more on classful addressing.

**传统分类编址（Conventional Classful Addressing）** 通过查看地址的前几位，我们可以知道每个地址所属的类别，从而确定地址中哪些位属于网络号（network ID）。如果目的地址的网络号与我们自身的网络号相同，则收件人在同一网络上；否则就不在同一网络上。有关分类编址的更多内容，请参阅第 17 章。

**Subnetted Classful Addressing** We use our subnet mask to determine our network ID and subnet ID and that of the destination address. If the network ID and subnet are the same, the recipient is on the same subnet. If only the network ID is the same, the recipient is on a different subnet of the same network. If the network ID is different, the destination is on a different network entirely. See Chapter 18 for a full discussion of subnetting.

**划分子网的分类编址（Subnetted Classful Addressing）** 我们使用子网掩码来确定自身及目的地址的网络号和子网号（subnet ID）。如果网络号和子网号都相同，则收件人在同一子网中；如果只有网络号相同，则收件人位于同一网络的不同子网中；如果网络号也不同，则目的设备完全位于另一个网络中。关于子网划分的完整讨论，请参见第 18 章。

**Classless Addressing** The same basic technique is used as for subnetted classful addressing, except that there are no subnets. We use the slash number to determine what part of the address is the network ID and compare the source and destination as before; see Chapter 20. (There are complications here, however, as discussed in the “IP Routing in a Subnet or Classless Addressing (CIDR) Environment” section later in this chapter.)

**无类别编址（Classless Addressing）** 其基本技术与划分子网的分类编址相同，只是不存在传统意义上的子网概念。我们使用斜杠后的前缀长度（slash number）来确定地址中哪一部分是网络号，然后像之前一样比较源地址和目的地址（参见第 20 章）。（不过这里存在一些复杂情况，本章后面的“子网或无类别编址（CIDR）环境中的 IP 路由”一节将对此进行讨论。）

> **[Key Concept / 核心概念]** The delivery of IP datagrams is divided into two categories: direct and indirect. Direct delivery is possible when two devices are on the same physical network. When they are not, indirect delivery, more commonly called routing, is required to get the datagrams from the source to the destination. A device can tell which type of delivery is required by looking at the IP address of the destination, in conjunction with supplemental information such as the subnet mask, which tells the device what network or subnet it is on.
>
> IP 数据报的交付分为两类：直接交付和间接交付。当两台设备位于同一物理网络时，可以进行直接交付；当它们不在同一物理网络时，就需要通过间接交付（更常称为路由）将数据报从源设备送达目的设备。设备可以通过查看目的 IP 地址，并结合子网掩码等辅助信息（用于确定设备所在的网络或子网），来判断需要采用哪种交付方式。

The determination of what type of delivery is required is the first step in the source deciding where to send a datagram. If it realizes the destination is on the same local network, it will address the datagram to the recipient directly at the data link layer. Otherwise, it will send the datagram to the data link layer address of one of the routers to which it is connected. The IP address of the datagram will still be that of the ultimate destination. Mapping between IP addresses and data link layer addresses is accomplished using the TCP/IP Address Resolution Protocol (ARP), which is discussed in Chapter 13.

判断需要哪种交付方式，是源设备决定将数据报发往何处的第一步。如果它发现目的设备位于同一本地网络，就会在数据链路层直接将数据报编址给该收件人；否则，它会将数据报发送到与其相连的某台路由器的数据链路层地址，而数据报中的目的 IP 地址仍然是最终目的设备的地址。IP 地址与数据链路层地址之间的映射是通过 TCP/IP 地址解析协议（ARP）完成的，详见第 13 章。

Routing is done in indirect delivery to get the datagram to the local network of the recipient. Once the datagram has been routed to the recipient’s physical network, it is sent to the recipient by the recipient’s local router. So, you could say that indirect delivery includes direct delivery as its final step.

间接交付中的路由旨在将数据报送达收件人所在的本地网络。一旦数据报被路由至收件人的物理网络，就会由收件人的本地路由器直接发送给收件人。因此，可以说间接交付的最后一步本身就是直接交付。

> **[Note / 说明]** Strictly speaking, any process of delivery between a source and destination device can be considered routing, even if the devices are on the same network. It is common, however, for the process of routing to refer more specifically to indirect delivery.
>
> 严格来说，源设备与目的设备之间的任何交付过程都可以被视为路由，即便两台设备位于同一网络上。但在通常用法中，“路由”一词更特指间接交付过程。

## IP Routing Concepts and the Process of Next-Hop Routing / IP 路由概念与下一跳路由过程

IP’s ability to route information is what allows us to use it to create the equivalent of a virtual internetwork that spans potentially thousands of physical networks, allowing devices even on opposite ends of the globe to communicate. Let’s take a brief look at key IP routing concepts.

正是 IP 路由信息的能力，使我们能够构建出一个横跨成千上万个物理网络的虚拟互联网络，让即使身处地球两端的设备也能相互通信。下面我们简要了解 IP 路由的核心概念。

To continue with our postal system analogy, I can send a letter from my home in the United States to someone in, say, India, and the postal systems of both countries will work (or should work) to deliver the letter to its destination. However, when I drop a letter in the mailbox, it’s not like someone shows up, grabs the letter, and hand-delivers it to the right address in India. The letter travels from the mailbox to my local post office. From there, it probably goes to a regional distribution center, and then from there, to a hub for international traffic. It goes to India, perhaps via an intermediate country. When it gets to India, the Indian postal system uses its own network of offices and facilities to route the letter to its destination. The envelope hops from one location to the next, until it reaches its destination.

继续沿用我们的邮政系统类比：我可以从美国的家寄一封信给比如印度某地的收件人，两国的邮政系统会协同工作（或理应如此）将信送到目的地。然而，当我把信投进邮筒时，并不会有人突然出现，拿起这封信一路亲自送到印度的那个地址。信件会先从邮筒送到我当地的邮局，再从那里发往区域分拣中心，接着送到国际邮件枢纽，然后（可能途经某个中转国家）运往印度。到达印度后，印度邮政系统会利用其自身的邮局与分拣设施网络，将信件逐步送达目的地。这个信封就这样从一站“跳”到下一站，直到抵达终点。

IP routing works in very much the same manner. Even though IP lets devices connect over the internetwork using indirect delivery, all of the actual communication of datagrams occurs over physical networks using routers. We don’t know exactly where the destination device’s network is, and we certainly don’t have any way to connect directly to each of the thousands of networks out there. Instead, we rely on these intermediate devices—routers—that are each physically connected to each other in a variety of ways to form a mesh containing millions of paths between networks. The datagram is handed off from one router to the next, until it gets to the physical network of the destination device. This process is called next-hop routing, as illustrated in Figure 23-2.

IP 路由的工作方式与此极为相似。尽管 IP 允许设备通过间接交付在互联网络上建立连接，但所有实际的数据报通信都是通过路由器在物理网络上完成的。我们并不知道目的设备所在的网络具体在哪里，也绝无可能直接连接到外界成千上万个网络中的每一个。相反，我们依赖这些中间设备——路由器——它们彼此以多种方式在物理上相连，构成一张在各个网络之间包含数百万条路径的网状结构。数据报就这样在一台台路由器之间接力转发，直到抵达目的设备所在的物理网络。这一过程称为下一跳路由（next-hop routing），如图 23-2 所示。

This is a critical concept in how IP works: routing is done step by step, one hop at a time. When we decide to send a datagram to a device on a distant network, we don’t know the exact path that the datagram will take; we have only enough information to send it to the correct router to which we are attached. That router, in turn, looks at the IP address of the destination and decides where the datagram should hop to next. This process continues until the datagram reaches the destination host’s network.

这是 IP 工作原理中的一个关键概念：路由是循序渐进、逐跳完成的。当我们决定向远端网络中的某台设备发送数据报时，我们并不知道该数据报将要经过的确切路径；我们掌握的信息只够把它发给与我们相连的正确路由器。随后，该路由器会查看目的 IP 地址，决定数据报的下一跳应去往何处。这一过程不断重复，直到数据报抵达目的主机所在的网络。

At first, next-hop routing may seem like a strange way of sending datagrams over an internetwork. In fact, it is part of what makes IP so powerful. On each step of the journey to any other host, a router needs to know only where the next step for the datagram is. Without this concept, each device and router would need to know what path to take to every other host on the internetwork, which would be quite impractical.

乍看之下，下一跳路由似乎是一种在互联网络中发送数据报的奇怪方式。但事实上，这正是 IP 如此强大的原因之一。在通往任何其他主机的旅程中，每一步的路由器只需知道该数据报的下一步应发往哪里即可。如果没有这一机制，每台设备和路由器都必须记住通往互联网络中每一台主机的完整路径，这在现实中是完全不切实际的。

> **[Key Concept / 核心概念]** Indirect delivery of IP datagrams is accomplished using a process called next-hop routing, where each message is handed from one router to the next until it reaches the network of the destination. The main advantage of this is that each router needs to know only which neighboring router should be the next recipient of a given datagram, rather than needing to know the exact route to every destination network.
>
> IP 数据报的间接交付是通过一种称为下一跳路由的过程实现的，每个报文都会在一台台路由器之间接力转发，直到抵达目的网络。这种方法的主要优势在于，每台路由器只需知道哪一台相邻路由器应作为给定数据报的下一个接收者，而无需知晓通往每一个目的网络的完整精确路径。

![Figure 23-2: IP datagram next-hop routing / 图 23-2：IP 数据报下一跳路由](images/fig_23_2.png)

*Figure 23-2: IP datagram next-hop routing. This is the same diagram as that shown in Figure 23-1, except it explicitly shows the hops taken by each of the three sample transmissions. The direct delivery of the first transmission has only one hop (remember that the switch doesn’t count because it is invisible at layer 3). The local indirect delivery passes through one router, so it has two hops. The Internet delivery has six hops. (Actual Internet routes can be much longer.)*

*图 23-2：IP 数据报下一跳路由。该图与图 23-1 相同，但明确标出了三次示例传输所经过的跳数。第一次传输的直接交付只有 1 跳（请记住，交换机不计入跳数，因为它在第三层是不可见的）。本地间接交付经过了一台路由器，因此有 2 跳。互联网交付则有 6 跳。（实际的互联网路由可能会长得多。）*

Another key concept related to the principle of next-hop routing is that routers, not hosts, are designed to accomplish routing. Most hosts are connected to the rest of the internetwork (or Internet) using only one router. It would be a maintenance nightmare to need to give each host the intelligence to know how to route to every other host. Instead, hosts decide only if they are sending to their own local network or to another network. If the destination is another network, a host just sends the datagram to its router and says, “Here, you take care of this.” If a host has a connection to more than one router, it needs to know only which router to use for certain sets of distant networks.

与下一跳路由原则相关的另一个核心概念是：负责完成路由工作的是路由器，而不是主机。大多数主机仅通过一台路由器连接到互联网络（或互联网）的其余部分。如果让每台主机都具备知道如何路由到其他所有主机的智能，那将会成为维护上的噩梦。相反，主机只需判断数据报是发往本地网络还是其他网络。如果目的地在其他网络，主机只需将数据报交给它的路由器，相当于说：“给你，这事由你来处理。”如果一台主机连接到多台路由器，它也只需知道访问特定远端网络集合时应使用哪台路由器即可。

Again, each hop consists of the traversal of a physical network. Once a source sends a datagram to its local router, the data link layer on the router passes it up to the router’s IP layer. There, the datagram’s header is examined, and the router decides which device should get the datagram next. It then passes the datagram back down to the data link layer to be sent over one of the router’s physical network links, typically to another router. The router will have a record of the physical addresses of the routers to which it is connected, or it will use ARP to determine these addresses.

再次强调，每一跳都对应着穿越一个物理网络。一旦源设备将数据报发送给其本地路由器，路由器的数据链路层就会将其向上传递给路由器的 IP 层。在 IP 层，路由器检查数据报的首部，决定下一跳应由哪台设备接收该数据报，随后再将数据报向下传回数据链路层，经由路由器的某条物理网络链路发送出去（通常是发往另一台路由器）。路由器会记录与其相连的其他路由器的物理地址，或者使用 ARP 来解析这些地址。

## IP Routes and Routing Tables / IP 路由与路由表

As described in the previous section, routers are responsible for forwarding traffic on an IP internetwork. Each router accepts datagrams from a variety of sources, examines the IP address of the destination, and decides the next hop that the datagram needs to take to get it that much closer to its final destination. But how does a router know where to send different datagrams?

如上一节所述，路由器负责在 IP 互联网络中转发流量。每台路由器从各种来源接收数据报，检查目的 IP 地址，并决定数据报下一步需要跳转的位置，使其更接近最终目的地。那么，路由器是如何知道该把不同的数据报发往何处的呢？

Each router maintains a set of information that provides a mapping between different network IDs and the other routers to which it is connected. This information is contained in a data structure normally called a routing table. Each entry in the table, called a routing entry, provides information about one network (or subnetwork or host). It basically says, “If the destination of this datagram is in the following network, the next hop you should take is to the following device.” Each time a datagram is received, the router checks its destination IP address against the routing entries in its table to decide where to send the datagram and then sends it on to its next hop.

每台路由器都维护着一组信息，用于提供不同网络号与其所连接的其他路由器之间的映射关系。这些信息保存在一种通常称为路由表（routing table）的数据结构中。表中的每一项称为一条路由表项（routing entry），提供关于某一个网络（或子网、主机）的信息。它的基本含义是：“如果此数据报的目的地位于以下网络，那么你应选择的下一跳是以下设备。”每当收到一个数据报，路由器就会将其目的 IP 地址与路由表中的表项进行比对，决定转发目标，然后将其发送到下一跳。

> **[Key Concept / 核心概念]** A router makes decisions about how to route datagrams using its internal routing table. The table contains entries specifying to which router datagrams should be sent in order to reach a particular network.
>
> 路由器利用其内部路由表来决定如何路由数据报。路由表中的表项指明了为了到达某个特定网络，应将数据报发往哪一台路由器。

Obviously, the fewer entries in this table, the faster the router can decide what to do with datagrams. (This was a big part of the motivation for classless addressing, which aggregates routes into supernetworks to reduce router table size, as described in the next section.) Some routers have connections to only two other devices, so they don’t have much of a decision to make. Typically, the router will simply take datagrams coming from one of its interfaces and, if necessary, send them out on the other one. For example, consider a small company’s router acting as the interface between a network of three hosts and the Internet. Any datagrams sent to the router from a host on this network will need to go over the router’s connection to the router at the Internet service provider (ISP).

显然，路由表中的表项越少，路由器决定如何处理数据报的速度就越快。（这正是提出无类别编址的重要动因之一——它通过将路由聚合为超网来缩减路由表规模，详见下一节。）有些路由器只连接到另外两台设备，因此几乎不需要做什么决策。通常，这类路由器只需接收来自其中一个接口的数据报，如有需要便从另一个接口发出去。例如，一家小公司的路由器充当由三台主机组成的内部网络与互联网之间的接口：该网络中任何主机发给这台路由器的数据报，都需要通过它与互联网服务提供商（ISP）路由器之间的连接发往外部。

When a router has connections to more than two devices, things become considerably more complex. A certain distant network may be more easily reachable using a particular connection. The routing table not only contains information about the networks directly connected to the router, but also information that the router has learned about more distant networks.

当一台路由器连接到两台以上设备时，情况就会复杂得多。某个远端网络可能通过某一条特定连接更容易到达。此时，路由表中不仅包含与路由器直接相连的网络信息，还包含该路由器学习到的关于更远端网络的信息。

Figure 23-3 shows an example with four routers. Routers R1, R2, and R3 are connected in a triangle, so that each router can send directly to the others, as well as to its own local network. R1’s local network is 11.0.0.0/8, R2’s is 12.0.0.0/8, and R3’s is 13.0.0.0/8. R1 knows that any datagram it sees with 11 as the first octet is on its local network. It will also have a routing entry that says that any IP address starting with 12 should go to R2, and any IP address starting with 13 should go to R3. R1 also connects to router R4, which has 14.0.0.0/8 as its local network. R1 will have an entry for this local network, but R2 and R3 also need to know how to reach 14.0.0.0/8, even though they don’t connect to its router directly. Most likely, they will have an entry that says that any datagrams intended for 14.0.0.0/8 should be sent to R1. R1 will then forward them to R4. Similarly, R4 will send any traffic intended for 12.0.0.0/8 or 13.0.0.0/8 through R1.

图 23-3 展示了一个包含四台路由器的示例。路由器 R1、R2 和 R3 连成一个三角形，因此每台路由器既可以直接向另外两台发送数据，也可以向自己的本地网络发送数据。R1 的本地网络是 11.0.0.0/8，R2 的是 12.0.0.0/8，R3 的是 13.0.0.0/8。R1 知道，它看到的任何以 11 作为第一个八位字节的数据报都属于自己的本地网络；同时它还会拥有路由表项，指明任何以 12 开头的 IP 地址应发往 R2，任何以 13 开头的 IP 地址应发往 R3。R1 还连接到路由器 R4，而 R4 的本地网络是 14.0.0.0/8。R1 会有针对该网络的路由表项，但 R2 和 R3 虽然没有直接连接到 R4，也同样需要知道如何到达 14.0.0.0/8。最可能的情况是，它们各自都有一条路由表项，指明凡是发往 14.0.0.0/8 的数据报都应发送给 R1，再由 R1 转发给 R4。同理，R4 会将所有发往 12.0.0.0/8 或 13.0.0.0/8 的流量都经由 R1 发送。

![Figure 23-3: IP routing and routing tables / 图 23-3：IP 路由与路由表](images/fig_23_3.png)

*Figure 23-3: IP routing and routing tables. This diagram shows a small, simple internetwork consisting of four LANs each served by a router. The routing table for each lists the router to which datagrams for each destination network should be sent. Notice that due to the triangle, R1, R2, and R3 can send to each other. However, R2 and R3 must send through R1 to deliver to R4, and R4 must use R1 to reach either of the others.*

*图 23-3：IP 路由与路由表。该图展示了一个小型的简单互联网络，包含四个各自连接一台路由器的 LAN。每台路由器的路由表都列出了发往各个目的网络的数据报应转发给哪台路由器。请注意，由于呈三角形连接，R1、R2 和 R3 可以彼此直接发送；但 R2 和 R3 必须通过 R1 才能向 R4 交付数据，而 R4 也必须借助 R1 才能到达 R2 或 R3。*

Now, imagine that this process is expanded to handle thousands of networks and routers. Not only do routers need to know which of their local connections to use for each network, but they want to know, if possible, what is the best connection to use for each network. Since routers are interconnected in a mesh, there are usually multiple routes between any two devices, but we want to take the best route whenever we can. This may be the shortest route, the least congested route, or the route considered optimal based on other criteria.

现在，想象一下将这一过程扩展到需要处理成千上万个网络和路由器的规模。路由器不仅需要知道针对每个网络该使用哪一条本地连接，还希望尽可能知道哪一条才是到达每个网络的最佳连接。由于路由器以网状结构互连，任意两台设备之间通常存在多条路由，但我们总是希望尽可能选择最佳路由。它可能是最短的路径、最不拥塞的路径，或者是基于其他标准被判定为最优的路径。

Determining which routes we should use for different networks is an important but very complex job. Routers plan routes and exchange information about routes and networks using IP routing protocols. R2 and R3 use these protocols to find out that 14.0.0.0/8 exists and that it is connected to them via R1. (I discuss these support protocols in Chapters 37 through 41.)

为不同网络确定应当使用的路由，是一项重要但极其复杂的工作。路由器利用 IP 路由协议（routing protocols）来规划路由，并交换有关路由和网络的信息。R2 和 R3 正是通过这些协议得知 14.0.0.0/8 的存在，并且知道它经由 R1 与自己相连。（我将在第 37 章至第 41 章中讨论这些辅助协议。）

> **[Note / 说明]** There is a difference between a routable protocol and a routing protocol. IP is a routable protocol, which means its messages (datagrams) can be routed. Examples of routing protocols are the Routing Information Protocol (RIP) and Border Gateway Protocol (BGP), which are used to exchange routing information between routers (see Chapter 38 and Chapter 40).
>
> “可路由协议（routable protocol）”与“路由协议（routing protocol）”之间存在区别。IP 是一种可路由协议，这意味着它的报文（数据报）可以被路由。而路由协议的例子则包括路由信息协议（RIP）和边界网关协议（BGP），它们用于在路由器之间交换路由信息（参见第 38 章和第 40 章）。

## IP Routing in a Subnet or Classless Addressing (CIDR) Environment / 子网或无类别编址（CIDR）环境中的 IP 路由

As discussed in the previous chapters, there are three main categories of IP addressing: classful, subnetted classful, and classless. The method used for determining whether direct or indirect delivery of a datagram is required is different for each type of addressing. The type of addressing used in the network also impacts how routers decide to forward traffic in an internetwork.

如前几章所述，IP 编址主要分为三大类：分类编址、划分子网的分类编址和无类别编址。针对每种编址类型，判断数据报需要直接交付还是间接交付的方法各不相同。网络所采用的编址类型也会影响路由器在互联网络中决定如何转发流量。

One of the main reasons why the traditional class-based addressing scheme was created was that it made both addressing and routing relatively simple. Remember that IPv4 was developed in the late 1970s, when the cheap and powerful computer hardware we take for granted today was still science fiction. For the internetwork to function properly, routers needed to be able to look at an IP address and quickly decide what to do with it.

当年设计传统分类编址方案的主要原因之一，就是它使编址和路由都相对简单。请记住，IPv4 诞生于 20 世纪 70 年代末，那时我们如今习以为常的廉价而强大的计算机硬件还只是科幻小说里的东西。为了使互联网络正常运转，路由器必须能够在看到一个 IP 地址后迅速决定该如何处理它。

Classful addressing was intended to make this possible. There was only a two-level hierarchy for the entire internetwork: network ID and host ID. Routers could tell by looking at the first four bits which of the bits in any IP address were the network ID and which were the host ID. Then they needed only consult their routing tables to find the network ID and see which router offered the best route to that network.

分类编址正是为了实现这一点。整个互联网络只有两级层次结构：网络号和主机号。路由器只需查看任意 IP 地址的前 4 位，就能分辨出哪些位是网络号、哪些位是主机号；然后只需查询路由表找到对应的网络号，即可知道哪台路由器提供了通往该网络的最佳路径。

The addition of subnetting to conventional addressing didn’t really change this for the main routers on the Internet, because subnetting is internal to the organization. The main routers handling large volumes of traffic on the Internet didn’t look at subnets at all. The additional level of hierarchy that subnets represent existed only for the routers within each organization that chose to use subnetting. These routers, when deciding what to do with datagrams within the organization’s network, needed to extract not only the network ID of IP addresses, but also the subnet ID. This told them which internal physical network should get the datagram.

在传统编址中引入子网划分后，对互联网上的主干路由器而言其实并没有真正改变这种机制，因为子网划分是组织内部的事情。在互联网上处理海量流量的主干路由器根本不关心子网。子网所代表的额外一层层次结构，仅对那些选择使用子网划分的组织内部路由器才有意义。这些内部路由器在决定如何处理组织网络内的数据报时，不仅需要提取 IP 地址中的网络号，还需要提取子网号，从而确定该数据报应当送往哪一个内部物理网络。

Classless addressing is formally called Classless Inter-Domain Routing (CIDR). The fact that the name includes routing but not addressing is evidence that CIDR was introduced in large part to improve the efficiency of routing. This improvement occurs because classless networks use a multiple-level hierarchy. Each network can be broken down into subnetworks, sub-subnetworks, and so on. This means that when we are deciding how to route in a CIDR environment, we can also describe routes in a hierarchical manner. Many smaller networks can be described using a single, higher-level network description that represents them all to routers in the rest of the internetwork. This technique, sometimes called route aggregation, reduces routing table size.

无类别编址的正式名称是无类别域间路由（CIDR）。其名称中包含“路由（Routing）”而非“编址（Addressing）”，本身就证明引入 CIDR 在很大程度上是为了提高路由效率。之所以能实现这种效率提升，是因为无类别网络采用多级层次结构：每个网络都可以划分为子网、子子网，依此类推。这意味着在 CIDR 环境中进行路由决策时，我们也可以采用层次化的方式来描述路由。许多较小的网络可以用一条更高层级的网络描述来统一代表，向互联网络其余部分的路由器通告。这种技术有时称为路由聚合（route aggregation），能够有效缩减路由表的规模。

Let’s refer back to the detailed example I presented in Chapter 20. An ISP started with the block 71.94.0.0/15 and subdivided it multiple times to create smaller blocks for itself and its customers. To the customers and users of this block, these smaller blocks must be differentiated; the ISP obviously needs to know how to route traffic to the correct customer. To everyone else on the Internet, however, these details are unimportant in deciding how to route datagrams to anyone in that ISP’s block.

让我们回顾一下我在第 20 章中给出的详细示例。一家 ISP 最初拥有地址块 71.94.0.0/15，并对其进行了多次细分，为自身及客户划分出更小的地址块。对于该地址块的客户和用户而言，这些较小的地址块必须加以区分；ISP 显然需要知道如何将流量准确路由到对应的客户。然而，对于互联网上的其他所有设备来说，在决定如何向该 ISP 地址块中的任意目标路由数据报时，这些内部细节并不重要。

For example, suppose I am using a host with IP address 211.42.113.5 and I need to send a message to 71.94.1.43. My local router and the main routers on the Internet don’t know where in the 71.94.0.0/15 block that address is, and they don’t need to know. They just know that anything with the first 15 bits containing the binary equivalent of 71.94 goes to the router that handles 71.94.0.0/15, which is the aggregated address of the entire block. They let the ISP’s routers figure out which of its constituent subnetworks contains 71.94.1.43.

例如，假设我正在使用 IP 地址为 211.42.113.5 的主机，需要向 71.94.1.43 发送一条消息。我的本地路由器以及互联网上的主干路由器既不知道该地址位于 71.94.0.0/15 地址块中的具体哪个位置，也无需知道。它们只需知道，凡是前 15 位与 71.94 二进制表示相同的地址，都发往负责处理 71.94.0.0/15（即整个地址块的聚合地址）的路由器即可。至于 71.94.1.43 究竟属于哪一个下属子网，则交由该 ISP 自己的路由器去判断。

Contrast this with a classful environment. Here, each of the customers of this ISP would probably have one or more Class C address blocks, each of which would require a separate routing entry, and these blocks would need to be known by all routers on the Internet. Thus, instead of just one 71.94.0.0/15 entry, there would be dozens or even hundreds of entries for each customer network. In the classless scheme, only one entry exists, for the parent ISP.

不妨将其与分类编址环境做一对比。在分类编址下，这家 ISP 的每个客户很可能各自拥有一个或多个 C 类地址块，每个地址块都需要一条独立的路由表项，且互联网上的所有路由器都必须知晓这些地址块。因此，原本只需一条 71.94.0.0/15 表项，此时却会变成针对各个客户网络的数十条甚至数百条表项。而在无类别方案中，只需为上级 ISP 保留一条表项即可。

CIDR provides benefits to routing but also increases its complexity. Under CIDR, we cannot determine which bits are the network ID and which are the host ID just from the IP address. To make matters worse, we can have networks, subnetworks, sub-subnetworks, and so on that all have the same base address!

CIDR 为路由带来了诸多好处，但也增加了路由的复杂性。在 CIDR 下，我们无法仅凭 IP 地址本身就判断出哪些位是网络号、哪些位是主机号。更棘手的是，网络、子网、子子网等甚至可能拥有完全相同的基地址！

In our example, 71.94.0.0/15 is the complete network, and subnetwork 0 is 71.94.0.0/16. They have a different prefix length (the number of network ID bits) but the same base address. If a router has more than one match for a network ID in this manner, it must use the match with the longest network identifier first, since it represents a more specific network description.

在我们的示例中，71.94.0.0/15 是完整的网络，而子网 0 是 71.94.0.0/16。它们的前缀长度（即网络号的位数）不同，但基地址相同。如果路由器以这种方式匹配到多条网络号表项，它必须优先使用网络标识符最长的那一条匹配项，因为该表项代表了更精确的网络描述。

## IP Multicasting / IP 多播

The great bulk of TCP/IP communications uses IP to send messages from one source device to one recipient device, in a process called unicast communication. This is the type of messaging we normally use TCP/IP for, so when you use the Internet, you are using unicast for pretty much everything.

绝大多数 TCP/IP 通信都是通过 IP 将报文从一台源设备发送到一台接收设备，这一过程称为单播通信（unicast communication）。这是我们使用 TCP/IP 时最常见的通信方式，因此当你使用互联网时，几乎所有操作都在使用单播。

IP does, however, also support the ability to have one device send a message to a set of recipients. This is called multicasting. IP multicasting has been officially supported since IPv4 was first defined, but has not seen widespread use over the years, due largely to lack of support for multicasting in many hardware devices. Interest in multicasting has increased in recent years, and support for multicasting was made a standard part of the next-generation IP version 6 (IPv6) protocol. Here, we will take a brief look at multicasting, which is a large and complex subject.

不过，IP 也支持让一台设备向一组接收方发送报文的能力，这称为多播（multicasting）。自 IPv4 最初定义以来，IP 多播就已获得官方支持，但多年来并未得到广泛普及，很大程度上是因为许多硬件设备缺乏对多播的支持。近年来，人们对多播的兴趣有所上升，对多播的支持也成为了下一代 IP 第 6 版（IPv6）协议的标准组成部分。这里我们将简要介绍一下多播这一庞大而复杂的主题。

The idea behind IP multicasting is to allow a device on an IP internetwork to send datagrams not to just one recipient, but to an arbitrary collection of other devices. IP multicasting is modeled after the similar function used in the data link layer to allow a single hardware device to send to various members of a group. Multicasting is relatively easy at the data link layer, however, because all the devices can communicate directly. In contrast, at the network layer, we are connecting together devices that may be quite far away from each other and must route datagrams between these different networks. This necessarily complicates multicasting when done using IP (except in the special case where we use IP multicasting only between devices on the same data link layer network).

IP 多播的设计初衷，是允许 IP 互联网络中的某台设备将数据报发送给任意一组其他设备，而不仅仅是一个接收方。IP 多播借鉴了数据链路层的类似功能——后者允许单个硬件设备向一个组内的多个成员发送数据。然而，多播在数据链路层相对容易实现，因为所有设备都可以直接通信；相比之下，在网络层中，我们连接的是可能相距甚远的设备，必须在这些不同网络之间路由数据报。这使得通过 IP 实现多播不可避免地变得复杂（除非是在仅限于同一数据链路层网络内设备之间使用 IP 多播的特殊情况）。

There are three primary functions that must be performed to implement IP multicasting: addressing, group management, and datagram processing/routing.

实现 IP 多播必须完成三项主要功能：编址、组管理以及数据报处理与路由。

### Multicast Addressing / 多播编址

Special addressing must be used for multicasting. A multicast address identifies not a single device, but a multicast group of devices that listen for certain datagrams sent to them. In IPv4, one-sixteenth of the entire address space was set aside for multicast addresses: the Class D block of the original classful addressing scheme. Various techniques are used to define the meaning of addresses within this block and to define a mapping between IP multicast and data link layer multicast addresses. (See the discussion of IP multicast addressing in Chapter 17; mapping of IP multicast addresses to hardware layer multicast addresses is discussed in Chapter 13.)

多播必须使用专门的编址方式。多播地址标识的不是单台设备，而是一个监听发往该组的特定数据报的设备多播组（multicast group）。在 IPv4 中，整个地址空间的十六分之一被保留用于多播地址，即原始分类编址方案中的 D 类地址块。人们采用各种技术来定义该地址块内地址的含义，并规定 IP 多播地址与数据链路层多播地址之间的映射关系。（关于 IP 多播编址的讨论请参见第 17 章；IP 多播地址到硬件层多播地址的映射在第 13 章中讨论。）

### Multicast Group Management / 多播组管理

Group management encompasses all of the activities required to set up groups of devices. Devices must be able to dynamically join groups and leave groups, and information about groups must be propagated around the IP internetwork. To support these activities, additional techniques are required. The Internet Group Management Protocol (IGMP) is the chief tool used for this purpose. It defines a message format to allow information about groups and group membership to be sent between devices and routers on the Internet.

组管理涵盖建立设备组所需的所有活动。设备必须能够动态加入和离开多播组，而且有关组的信息必须在整个 IP 互联网络中传播。为支持这些活动，需要引入额外的技术。互联网组管理协议（IGMP）是用于这一目的的主要工具，它定义了一种报文格式，使互联网上的设备与路由器之间能够传递有关多播组及组成员关系的信息。

### Multicast Datagram Processing and Routing / 多播数据报处理与路由

Handling and routing datagrams in a multicast environment is probably the most complicated function. There are several issues here:

在多播环境中处理和路由数据报可能是最复杂的功能，其中涉及以下几个问题：

- Since we are sending from one device to many, we need to actually create multiple copies of the datagram for delivery, in contrast to the single datagram used in the unicast case. Routers must be able to tell when they need to create these copies.

  由于我们是从一台设备向多台设备发送，与单播情况下仅需一个数据报不同，我们实际上需要为交付创建数据报的多个副本。路由器必须能够判断何时需要创建这些副本。

- Routers must use special algorithms to determine how to forward multicast datagrams. Since each one can lead to many copies being sent to various places, efficiency is important to avoid creating unnecessary volumes of traffic.

  路由器必须使用专门的算法来决定如何转发多播数据报。由于每一个多播数据报都可能衍生出许多副本并被发往各处，因此效率至关重要，以免产生大量不必要的网络流量。

- Routers must be able to handle datagrams sent to a multicast group, even if the source is not a group member.

  即使源设备本身不是多播组成员，路由器也必须能够处理发往该多播组的数据报。

Routing in a multicast environment requires significantly more intelligence on the part of router hardware. Several special protocols, such as the Distance Vector Multicast Routing Protocol (DVMRP) and the multicast version of Open Shortest Path First (OSPF), are used to enable routers to forward multicast traffic effectively. These algorithms must balance the need to ensure that every device in a group receives a copy of all datagrams intended for that group with the need to prevent unnecessary traffic from moving across the internetwork.

在多播环境中进行路由，对路由器硬件的智能程度提出了高得多的要求。距离矢量多播路由协议（DVMRP）以及开放最短路径优先（OSPF）的多播版本等多种专用协议，被用来帮助路由器高效地转发多播流量。这些算法必须在两方面之间取得平衡：既要确保组内每台设备都能收到所有发往该组的数据报副本，又要防止不必要的流量在互联网络中泛滥。

> **[Key Concept / 核心概念]** IP multicasting allows special applications to be developed where one device sends information to multiple devices, across a private internetwork or the global Internet. It is more complex than conventional unicast IP and requires special attention, particularly in the areas of addressing and routing.
>
> IP 多播支持开发这样一类特殊应用：由一台设备跨越私有互联网络或全球互联网向多台设备发送信息。它比传统的单播 IP 更为复杂，需要特别关注编址和路由等方面的问题。

This overview has only scratched the surface of IP multicasting. The complexity involved in handling groups and forwarding messages to multicast groups is one reason why support for the feature has been quite uneven and, as a consequence, it is not used widely. Another issue is the demanding nature of multicasting: It uses a great deal of network bandwidth for copies of messages, and it also requires more work of already-busy routers.

这里的概述仅仅触及了 IP 多播的皮毛。管理多播组以及向多播组转发报文的复杂性，正是该特性所获支持参差不齐、因而未能广泛普及的原因之一。另一个问题在于多播对资源的高要求：报文副本会消耗大量网络带宽，同时也给本已繁忙的路由器带来更重的处理负担。
