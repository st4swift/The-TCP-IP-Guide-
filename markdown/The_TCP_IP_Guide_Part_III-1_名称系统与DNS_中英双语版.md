# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第一部分：名称系统与 TCP/IP 名称注册及解析（DNS）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-1: Name Systems & DNS — Chapters 50–57 (pp. 896–1025)

## Table of Contents / 目录

- [Section III: TCP/IP Application Layer Protocols / 第三卷：TCP/IP 应用层协议](#section-iii-tcpip-application-layer-protocols-第三卷tcpip-应用层协议)
- [Part III-1: Name Systems and TCP/IP Name Registration and Name Resolution / 第 III-1 部分：名称系统与 TCP/IP 名称注册和名称解析](#part-iii-1-name-systems-and-tcpip-name-registration-and-name-resolution-第-iii-1-部分名称系统与-tcpip-名称注册和名称解析)
- [Chapter 50: Name System Issues, Concepts, and Techniques / 第 50 章：名称系统问题、概念与技术](#chapter-50-name-system-issues-concepts-and-techniques-第-50-章名称系统问题概念与技术)
  - [Name System Overview / 名称系统概述](#name-system-overview-名称系统概述)
    - [Symbolic Names for Addressing / 用于寻址的符号名称](#symbolic-names-for-addressing-用于寻址的符号名称)
    - [A Paradox: Name Systems Are Both Essential and Unnecessary / 一个悖论：名称系统既至关重要又非必需](#a-paradox-name-systems-are-both-essential-and-unnecessary-一个悖论名称系统既至关重要又非必需)
    - [Factors That Determine the Necessity of a Name System / 决定名称系统必要性的因素](#factors-that-determine-the-necessity-of-a-name-system-决定名称系统必要性的因素)
  - [Basic Name System Functions: Name Space, Name Registration, and Name Resolution / 基本名称系统功能：名称空间、名称注册和名称解析](#basic-name-system-functions-name-space-name-registration-and-name-resolution-基本名称系统功能名称空间名称注册和名称解析)
  - [Name Spaces and Name Architectures / 名称空间与名称体系结构](#name-spaces-and-name-architectures-名称空间与名称体系结构)
    - [Name Space Functions / 名称空间功能](#name-space-functions-名称空间功能)
    - [Flat Name Architecture (Flat Name Space) / 扁平名称体系结构（扁平名称空间）](#flat-name-architecture-flat-name-space-扁平名称体系结构扁平名称空间)
    - [Hierarchical Name Architecture (Structured Name Space) / 分层名称体系结构（结构化名称空间）](#hierarchical-name-architecture-structured-name-space-分层名称体系结构结构化名称空间)
    - [Comparing Name Architectures / 名称体系结构的比较](#comparing-name-architectures-名称体系结构的比较)
  - [Name Registration Methods, Administration, and Authorities / 名称注册方法、管理与权威机构](#name-registration-methods-administration-and-authorities-名称注册方法管理与权威机构)
    - [Name Registration Functions / 名称注册功能](#name-registration-functions-名称注册功能)
    - [Hierarchical Name Registration / 分层名称注册](#hierarchical-name-registration-分层名称注册)
    - [Name Registration Methods / 名称注册方法](#name-registration-methods-名称注册方法)
    - [Table Name Registration / 表名称注册](#table-name-registration-表名称注册)
    - [Broadcast Name Registration / 广播名称注册](#broadcast-name-registration-广播名称注册)
    - [Database Registration / 数据库注册](#database-registration-数据库注册)
  - [Name Resolution Techniques and Elements / 名称解析技术与要素](#name-resolution-techniques-and-elements-名称解析技术与要素)
    - [Name Resolution Methods / 名称解析方法](#name-resolution-methods-名称解析方法)
    - [Table-Based Name Resolution / 基于表的名称解析](#table-based-name-resolution-基于表的名称解析)
    - [Broadcast Name Resolution / 广播名称解析](#broadcast-name-resolution-广播名称解析)
    - [Client/Server Name Resolution / 客户端/服务器名称解析](#clientserver-name-resolution-客户端服务器名称解析)
    - [Client/Server Name Resolution Functional Elements / 客户端/服务器名称解析的功能要素](#clientserver-name-resolution-functional-elements-客户端服务器名称解析的功能要素)
  - [Efficiency, Reliability, and Other Name Resolution Considerations / 效率、可靠性及其他名称解析考量](#efficiency-reliability-and-other-name-resolution-considerations-效率可靠性及其他名称解析考量)
    - [Efficiency Considerations / 效率考量](#efficiency-considerations-效率考量)
    - [Reliability Considerations / 可靠性考量](#reliability-considerations-可靠性考量)
    - [Other Considerations / 其他考量](#other-considerations-其他考量)
- [Chapter 51: TCP/IP Name Systems Overview and the Host Table Name System / 第 51 章：TCP/IP 名称系统概述与主机表名称系统](#chapter-51-tcpip-name-systems-overview-and-the-host-table-name-system-第-51-章tcpip-名称系统概述与主机表名称系统)
  - [A Brief History of TCP/IP Host Names and Name Systems / TCP/IP 主机名与名称系统简史](#a-brief-history-of-tcpip-host-names-and-name-systems-tcpip-主机名与名称系统简史)
    - [Developing the First Name System: ARPAnet Host Name Lists / 开发第一个名称系统：ARPAnet 主机名列表](#developing-the-first-name-system-arpanet-host-name-lists-开发第一个名称系统arpanet-主机名列表)
    - [Storing Host Names in a Host Table File / 将主机名存储在主机表文件中](#storing-host-names-in-a-host-table-file-将主机名存储在主机表文件中)
    - [Outgrowing the Host Table Name System and Moving to DNS / 超越主机表名称系统并转向 DNS](#outgrowing-the-host-table-name-system-and-moving-to-dns-超越主机表名称系统并转向-dns)
  - [The TCP/IP Host Table Name System / TCP/IP 主机表名称系统](#the-tcpip-host-table-name-system-tcpip-主机表名称系统)
    - [Host Table Name Resolution / 主机表名称解析](#host-table-name-resolution-主机表名称解析)
    - [Host Table Name Registration / 主机表名称注册](#host-table-name-registration-主机表名称注册)
    - [Weaknesses of the Host Table Name System / 主机表名称系统的弱点](#weaknesses-of-the-host-table-name-system-主机表名称系统的弱点)
    - [Use of the Host Table Name System in Modern Networking / 现代网络中对主机表名称系统的使用](#use-of-the-host-table-name-system-in-modern-networking-现代网络中对主机表名称系统的使用)
      - [Small “Island” Networks / 小型“孤岛”网络](#small-island-networks-小型孤岛网络)
      - [Local Name Mappings to Supplement DNS / 用于补充 DNS 的本地名称映射](#local-name-mappings-to-supplement-dns-用于补充-dns-的本地名称映射)
- [Chapter 52: Domain Name System (DNS) Overview, Functions, and Characteristics / 第 52 章：域名系统（DNS）概述、功能与特性](#chapter-52-domain-name-system-dns-overview-functions-and-characteristics-第-52-章域名系统dns概述功能与特性)
  - [DNS Overview, History, and Standards / DNS 概述、历史与标准](#dns-overview-history-and-standards-dns-概述历史与标准)
    - [Early DNS Development and the Move to Hierarchical Domains / 早期 DNS 发展与向层次化域的演进](#early-dns-development-and-the-move-to-hierarchical-domains-早期-dns-发展与向层次化域的演进)
    - [Standardization of DNS and Initial Defining Standards / DNS 标准化与初始定义标准](#standardization-of-dns-and-initial-defining-standards-dns-标准化与初始定义标准)
    - [DNS Evolution and Important Additional Standards / DNS 演进与重要的附加标准](#dns-evolution-and-important-additional-standards-dns-演进与重要的附加标准)
    - [DNS Adaptation for Internet Protocol Version 6 / DNS 对 Internet 协议第 6 版（IPv6）的适配](#dns-adaptation-for-internet-protocol-version-6-dns-对-internet-协议第-6-版ipv6的适配)
  - [DNS Design Goals, Objectives, and Assumptions / DNS 的设计目标、宗旨与假设](#dns-design-goals-objectives-and-assumptions-dns-的设计目标宗旨与假设)
    - [DNS Design Goals and Objectives / DNS 设计目标与宗旨](#dns-design-goals-and-objectives-dns-设计目标与宗旨)
    - [DNS Design Assumptions / DNS 设计假设](#dns-design-assumptions-dns-设计假设)
  - [DNS Components and General Functions / DNS 组件与一般功能](#dns-components-and-general-functions-dns-组件与一般功能)
    - [DNS Name Space / DNS 名称空间](#dns-name-space-dns-名称空间)
    - [Name Registration (Including Administration and Authorities) / 名称注册（含管理与授权机构）](#name-registration-including-administration-and-authorities-名称注册含管理与授权机构)
    - [Name Resolution / 名称解析](#name-resolution-名称解析)
- [Chapter 53: DNS Name Space, Architecture, and Terminology / 第 53 章：DNS 命名空间、架构与术语](#chapter-53-dns-name-space-architecture-and-terminology-第-53-章dns-命名空间架构与术语)
  - [DNS Domains and the DNS Hierarchical Name Architecture / DNS 域与 DNS 层次化名称架构](#dns-domains-and-the-dns-hierarchical-name-architecture-dns-域与-dns-层次化名称架构)
    - [The Essential Concept in the DNS Name Space: Domains / DNS 命名空间的核心概念：域](#the-essential-concept-in-the-dns-name-space-domains-dns-命名空间的核心概念域)
    - [The DNS Hierarchical Tree Structure of Names / DNS 名称的层次化树状结构](#the-dns-hierarchical-tree-structure-of-names-dns-名称的层次化树状结构)
  - [DNS Structural Elements and Terminology / DNS 结构要素与术语](#dns-structural-elements-and-terminology-dns-结构要素与术语)
    - [DNS Tree-Related Terminology / DNS 树状结构相关术语](#dns-tree-related-terminology-dns-树状结构相关术语)
    - [DNS Domain-Related Terminology / DNS 域相关术语](#dns-domain-related-terminology-dns-域相关术语)
    - [DNS Family-Related Terminology / DNS 家族关系相关术语](#dns-family-related-terminology-dns-家族关系相关术语)
  - [DNS Labels, Names, and Syntax Rules / DNS 标签、名称与语法规则](#dns-labels-names-and-syntax-rules-dns-标签名称与语法规则)
    - [DNS Labels and Label Syntax Rules / DNS 标签与标签语法规则](#dns-labels-and-label-syntax-rules-dns-标签与标签语法规则)
    - [Domain Name Construction / 域名的构建](#domain-name-construction-域名的构建)
  - [Absolute (Fully Qualified) and Relative (Partially Qualified) Domain Name Specifications / 绝对（完全限定）与相对（部分限定）域名表示规范](#absolute-fully-qualified-and-relative-partially-qualified-domain-name-specifications-绝对完全限定与相对部分限定域名表示规范)
    - [Fully Qualified Domain Names / 完全限定域名](#fully-qualified-domain-names-完全限定域名)
    - [Partially Qualified Domain Names / 部分限定域名](#partially-qualified-domain-names-部分限定域名)
- [Chapter 54: DNS Name Registration, Public Administration, Zones, and Authorities / 第 54 章：DNS 名称注册、公共管理、区域与权威机构](#chapter-54-dns-name-registration-public-administration-zones-and-authorities-第-54-章dns-名称注册公共管理区域与权威机构)
  - [DNS Hierarchical Authority Structure and the Distributed Name Database / DNS 层次化权威结构与分布式名称数据库](#dns-hierarchical-authority-structure-and-the-distributed-name-database-dns-层次化权威结构与分布式名称数据库)
    - [The DNS Root Domain Central Authority / DNS 根域中央权威机构](#the-dns-root-domain-central-authority-dns-根域中央权威机构)
    - [TLD Authorities / 顶级域权威机构](#tld-authorities-顶级域权威机构)
    - [Lower-Level Authority Delegation / 更低层级的权威委派](#lower-level-authority-delegation-更低层级的权威委派)
    - [Authority Hierarchy’s Relationship to the Name Hierarchy / 权威层次结构与名称层次结构的关系](#authority-hierarchys-relationship-to-the-name-hierarchy-权威层次结构与名称层次结构的关系)
    - [The DNS Distributed Name Database / DNS 分布式名称数据库](#the-dns-distributed-name-database-dns-分布式名称数据库)
  - [DNS Organizational (Generic) TLDs and Authorities / DNS 组织型（通用）顶级域与权威机构](#dns-organizational-generic-tlds-and-authorities-dns-组织型通用顶级域与权威机构)
    - [Original Generic TLDs / 原始通用顶级域](#original-generic-tlds-原始通用顶级域)
    - [New Generic TLDs / 新增通用顶级域](#new-generic-tlds-新增通用顶级域)
  - [DNS Geopolitical (Country Code) TLDs and Authorities / DNS 地缘政治型（国家代码）顶级域与权威机构](#dns-geopolitical-country-code-tlds-and-authorities-dns-地缘政治型国家代码顶级域与权威机构)
    - [Country Code Designations / 国家代码指派](#country-code-designations-国家代码指派)
    - [Country Code TLD Authorities / 国家代码顶级域权威机构](#country-code-tld-authorities-国家代码顶级域权威机构)
    - [Leasing/Sale of Country Code Domains / 国家代码域名的出租与出售](#leasingsale-of-country-code-domains-国家代码域名的出租与出售)
    - [Drawbacks of the Geopolitical TLDs / 地缘政治型顶级域的缺点](#drawbacks-of-the-geopolitical-tlds-地缘政治型顶级域的缺点)
  - [Public Registration for Second-Level and Lower Domains / 二级域及更低级别域的公共注册](#public-registration-for-second-level-and-lower-domains-二级域及更低级别域的公共注册)
    - [Registration Authority / 注册机构](#registration-authority-注册机构)
    - [Registration Coordination / 注册协调](#registration-coordination-注册协调)
  - [DNS Public Registration Disputes and Dispute Resolution / DNS 公共注册争议与争议解决](#dns-public-registration-disputes-and-dispute-resolution-dns-公共注册争议与争议解决)
    - [Public Registration Disputes / 公共注册争议](#public-registration-disputes-公共注册争议)
    - [Methods of Registration Dispute Resolution / 注册争议解决方法](#methods-of-registration-dispute-resolution-注册争议解决方法)
    - [The Uniform Domain Name Dispute Resolution Policy / 统一域名争议解决政策](#the-uniform-domain-name-dispute-resolution-policy-统一域名争议解决政策)
  - [DNS Name Space Administrative Hierarchy Partitioning: DNS Zones of Authority / DNS 名称空间管理层次划分：DNS 权威区域](#dns-name-space-administrative-hierarchy-partitioning-dns-zones-of-authority-dns-名称空间管理层次划分dns-权威区域)
    - [Methods of Dividing a Name Space into Zones of Authority / 将名称空间划分为权威区域的方法](#methods-of-dividing-a-name-space-into-zones-of-authority-将名称空间划分为权威区域的方法)
    - [The Impact of Zones on Name Resolution: Authoritative Servers / 区域对名称解析的影响：权威服务器](#the-impact-of-zones-on-name-resolution-authoritative-servers-区域对名称解析的影响权威服务器)
  - [DNS Private Name Registration / DNS 私有名称注册](#dns-private-name-registration-dns-私有名称注册)
    - [Using Publicly Accessible Private Names / 使用可公开访问的私有名称](#using-publicly-accessible-private-names-使用可公开访问的私有名称)
    - [Using Private Names for Internal Use / 使用仅限内部使用的私有名称](#using-private-names-for-internal-use-使用仅限内部使用的私有名称)
    - [Using Private Names on Networks Not Connected to the Internet / 在未连接互联网的网络上使用私有名称](#using-private-names-on-networks-not-connected-to-the-internet-在未连接互联网的网络上使用私有名称)
- [Chapter 55: DNS Name Server Concepts and Operation / 第 55 章：DNS 域名服务器概念与运行](#chapter-55-dns-name-server-concepts-and-operation-第-55-章dns-域名服务器概念与运行)
  - [DNS General Operation / DNS 总体运行机制](#dns-general-operation-dns-总体运行机制)
    - [DNS Name Server Architecture and the Distributed Name Database / DNS 域名服务器架构与分布式域名数据库](#dns-name-server-architecture-and-the-distributed-name-database-dns-域名服务器架构与分布式域名数据库)
    - [DNS Server Support Functions / DNS 服务器的辅助功能](#dns-server-support-functions-dns-服务器的辅助功能)
    - [The Logical Nature of the DNS Name Server Hierarchy / DNS 域名服务器层次结构的逻辑特性](#the-logical-nature-of-the-dns-name-server-hierarchy-dns-域名服务器层次结构的逻辑特性)
  - [DNS Name Server Data Storage / DNS 域名服务器数据存储](#dns-name-server-data-storage-dns-域名服务器数据存储)
    - [Binary and Text Representations of Resource Records / 资源记录的二进制与文本表示形式](#binary-and-text-representations-of-resource-records-资源记录的二进制与文本表示形式)
    - [Use of RRs and Master Files / 资源记录与主文件的使用](#use-of-rrs-and-master-files-资源记录与主文件的使用)
    - [Common RR Types / 常见资源记录类型](#common-rr-types-常见资源记录类型)
    - [RR Classes / 资源记录类别](#rr-classes-资源记录类别)
  - [DNS Name Server Types and Roles / DNS 域名服务器类型与角色](#dns-name-server-types-and-roles-dns-域名服务器类型与角色)
    - [Master (Primary)/Slave (Secondary) Servers / 主（Primary）域名服务器与从（Secondary）域名服务器](#master-primaryslave-secondary-servers-主primary域名服务器与从secondary域名服务器)
    - [Name Server Roles / 域名服务器角色](#name-server-roles-域名服务器角色)
    - [Caching-Only Name Servers / 仅缓存域名服务器](#caching-only-name-servers-仅缓存域名服务器)
  - [DNS Zone Management, Contacts, and Zone Transfers / DNS 区域管理、联系人与区域传输](#dns-zone-management-contacts-and-zone-transfers-dns-区域管理联系人与区域传输)
    - [Domain Contacts / 域名联系人](#domain-contacts-域名联系人)
    - [Zone Transfers / 区域传输](#zone-transfers-区域传输)
    - [Control of When Zone Transfers Occur / 区域传输触发时机控制](#control-of-when-zone-transfers-occur-区域传输触发时机控制)
    - [Zone Transfer Mechanism](#zone-transfer-mechanism)
  - [DNS Root Name Servers](#dns-root-name-servers)
    - [Root Name Server Redundancy](#root-name-server-redundancy)
    - [Current Root Name Servers](#current-root-name-servers)
  - [DNS Name Server Caching](#dns-name-server-caching)
    - [Name Server Caching](#name-server-caching)
    - [Caching Data Persistence and the Time to Live Interval](#caching-data-persistence-and-the-time-to-live-interval)
    - [Negative Caching](#negative-caching)
  - [DNS Name Server Load Balancing](#dns-name-server-load-balancing)
    - [Using Multiple Address Records to Spread Out Requests to a Domain](#using-multiple-address-records-to-spread-out-requests-to-a-domain)
    - [Using Multiple DNS Servers to Spread Out DNS Requests](#using-multiple-dns-servers-to-spread-out-dns-requests)
  - [DNS Name Server Enhancements](#dns-name-server-enhancements)
    - [Automating Zone Transfers: DNS Notify](#automating-zone-transfers-dns-notify)
    - [Improving Zone Transfer Efficiency: Incremental Transfers](#improving-zone-transfer-efficiency-incremental-transfers)
    - [Dealing with Dynamic IP Addresses: DNS Update/Dynamic DNS](#dealing-with-dynamic-ip-addresses-dns-updatedynamic-dns)
- [Chapter 56: DNS Resolution Concepts and Resolver Operations / 第 56 章：DNS 解析概念与解析器操作](#chapter-56-dns-resolution-concepts-and-resolver-operations-第-56-章dns-解析概念与解析器操作)
  - [DNS Resolver Functions and General Operation / DNS 解析器功能与一般操作](#dns-resolver-functions-and-general-operation-dns-解析器功能与一般操作)
    - [Name Resolution Services / 域名解析服务](#name-resolution-services-域名解析服务)
    - [Functions Performed by Name Resolvers / 域名解析器执行的功能](#functions-performed-by-name-resolvers-域名解析器执行的功能)
  - [DNS Name Resolution Techniques: Iterative and Recursive Resolution / DNS 域名解析技术：迭代解析与递归解析](#dns-name-resolution-techniques-iterative-and-recursive-resolution-dns-域名解析技术迭代解析与递归解析)
    - [Iterative Resolution / 迭代解析](#iterative-resolution-迭代解析)
    - [Recursive Resolution / 递归解析](#recursive-resolution-递归解析)
    - [Contrasting Iterative and Recursive Resolution / 对比迭代解析与递归解析](#contrasting-iterative-and-recursive-resolution-对比迭代解析与递归解析)
  - [DNS Name Resolution Efficiency Improvements: Caching and Local Resolution / DNS 域名解析效率改进：缓存与本地解析](#dns-name-resolution-efficiency-improvements-caching-and-local-resolution-dns-域名解析效率改进缓存与本地解析)
    - [The Motivation for Caching: Locality of Reference / 缓存的动机：局部性原理](#the-motivation-for-caching-locality-of-reference-缓存的动机局部性原理)
    - [Name Resolver Caching / 域名解析器缓存](#name-resolver-caching-域名解析器缓存)
    - [Local Resolution / 本地解析](#local-resolution-本地解析)
  - [DNS Name Resolution Process / DNS 域名解析过程](#dns-name-resolution-process-dns-域名解析过程)
    - [A Simple Example of DNS Name Resolution / DNS 域名解析的一个简单示例](#a-simple-example-of-dns-name-resolution-dns-域名解析的一个简单示例)
    - [Changes to Resolution to Handle Aliases (CNAME Records) / 为处理别名（CNAME 记录）对解析的更改](#changes-to-resolution-to-handle-aliases-cname-records-为处理别名cname-记录对解析的更改)
  - [DNS Reverse Name Resolution Using the IN-ADDR.ARPA Domain / 使用 IN-ADDR.ARPA 域的 DNS 反向域名解析](#dns-reverse-name-resolution-using-the-in-addrarpa-domain-使用-in-addrarpa-域的-dns-反向域名解析)
    - [The Original Method: Inverse Querying / 原始方法：逆向查询](#the-original-method-inverse-querying-原始方法逆向查询)
    - [The IN-ADDR.ARPA Name Structure for Reverse Resolution / 用于反向解析的 IN-ADDR.ARPA 域名结构](#the-in-addrarpa-name-structure-for-reverse-resolution-用于反向解析的-in-addrarpa-域名结构)
    - [RR Setup for Reverse Resolution / 反向解析的 RR 设置](#rr-setup-for-reverse-resolution-反向解析的-rr-设置)
  - [DNS Electronic Mail Support and Mail Exchange (MX) Resource Records / DNS 电子邮件支持与邮件交换（MX）资源记录](#dns-electronic-mail-support-and-mail-exchange-mx-resource-records-dns-电子邮件支持与邮件交换mx资源记录)
    - [Special Requirements for Email Name Resolution / 电子邮件域名解析的特殊要求](#special-requirements-for-email-name-resolution-电子邮件域名解析的特殊要求)
    - [The Mail Exchange (MX) Record and Its Use / 邮件交换（MX）记录及其使用](#the-mail-exchange-mx-record-and-its-use-邮件交换mx记录及其使用)
- [Chapter 57: DNS Messaging and Message, Resource Record, and Master File Formats / 第 57 章：DNS 报文交互以及报文、资源记录和主文件格式](#chapter-57-dns-messaging-and-message-resource-record-and-master-file-formats-第-57-章dns-报文交互以及报文资源记录和主文件格式)
  - [DNS Message Generation and Transport / DNS 报文的生成与传输](#dns-message-generation-and-transport-dns-报文的生成与传输)
    - [DNS Client/Server Messaging Overview / DNS 客户端/服务器报文交互概述](#dns-clientserver-messaging-overview-dns-客户端服务器报文交互概述)
    - [DNS Message Transport Using UDP and TCP / 使用 UDP 和 TCP 传输 DNS 报文](#dns-message-transport-using-udp-and-tcp-使用-udp-和-tcp-传输-dns-报文)
  - [DNS Message Processing and General Message Format / DNS 报文处理与通用报文格式](#dns-message-processing-and-general-message-format-dns-报文处理与通用报文格式)
  - [DNS Message Header Format / DNS 报文头部格式](#dns-message-header-format-dns-报文头部格式)
  - [DNS Question Section Format / DNS 问题部分格式](#dns-question-section-format-dns-问题部分格式)
  - [DNS Message Resource Record Field Formats / DNS 报文资源记录字段格式](#dns-message-resource-record-field-formats-dns-报文资源记录字段格式)
    - [DNS Common RR Format / DNS 通用 RR 格式](#dns-common-rr-format-dns-通用-rr-格式)
    - [RData Field Formats for Common RRs / 常见 RR 的 RData 字段格式](#rdata-field-formats-for-common-rrs-常见-rr-的-rdata-字段格式)
    - [A (Address) RR (Type Value 1) / A（地址）RR（类型值 1）](#a-address-rr-type-value-1-a地址rr类型值-1)
    - [NS (Name Server) RR (Type Value 2) / NS（域名服务器）RR（类型值 2）](#ns-name-server-rr-type-value-2-ns域名服务器rr类型值-2)
    - [CName (Canonical Name) RR (Type Value 5) / CName（规范名称）RR（类型值 5）](#cname-canonical-name-rr-type-value-5-cname规范名称rr类型值-5)
    - [SOA (Start Of Authority) RR (Type Value 6) / SOA（起始授权机构）RR（类型值 6）](#soa-start-of-authority-rr-type-value-6-soa起始授权机构rr类型值-6)
    - [PTR (Pointer) RR (Type Value 12) / PTR（指针）RR（类型值 12）](#ptr-pointer-rr-type-value-12-ptr指针rr类型值-12)
    - [MX (Mail Exchange) RR (Type Value 15) / MX（邮件交换）资源记录（类型值 15）](#mx-mail-exchange-rr-type-value-15-mx邮件交换资源记录类型值-15)
    - [TXT (Text) RR (Type Value 16) / TXT（文本）资源记录（类型值 16）](#txt-text-rr-type-value-16-txt文本资源记录类型值-16)
  - [DNS Name Notation and Message Compression / DNS 名称表示法与报文压缩](#dns-name-notation-and-message-compression-dns-名称表示法与报文压缩)
    - [Standard DNS Name Notation / 标准 DNS 名称表示法](#standard-dns-name-notation-标准-dns-名称表示法)
    - [DNS Electronic Mail Address Notation / DNS 电子邮件地址表示法](#dns-electronic-mail-address-notation-dns-电子邮件地址表示法)
    - [DNS Message Compression / DNS 报文压缩](#dns-message-compression-dns-报文压缩)
      - [Using Message Compression to Avoid Duplication of a Full Name / 使用报文压缩避免完整名称重复](#using-message-compression-to-avoid-duplication-of-a-full-name-使用报文压缩避免完整名称重复)
      - [Using Message Compression to Avoid Duplication of Part of a Name / 使用报文压缩避免部分名称重复](#using-message-compression-to-avoid-duplication-of-part-of-a-name-使用报文压缩避免部分名称重复)
  - [DNS Master File Format / DNS 主文件格式](#dns-master-file-format-dns-主文件格式)
    - [DNS Common Master File Record Format / DNS 通用主文件记录格式](#dns-common-master-file-record-format-dns-通用主文件记录格式)
    - [Use and Interpretation of Partially Qualified Domain Names (PQDNs) / 部分限定域名（PQDN）的使用与解释](#use-and-interpretation-of-partially-qualified-domain-names-pqdns-部分限定域名pqdn的使用与解释)
    - [Master File Directives / 主文件指令](#master-file-directives-主文件指令)
    - [Syntax Rules for Master Files / 主文件语法规则](#syntax-rules-for-master-files-主文件语法规则)
    - [Specific RR Syntax and Examples / 特定 RR 的语法与示例](#specific-rr-syntax-and-examples-特定-rr-的语法与示例)
      - [A (Address) RR / A（地址）资源记录](#a-address-rr-a地址资源记录)
      - [NS (Name Server) RR / NS（域名服务器）资源记录](#ns-name-server-rr-ns域名服务器资源记录)
      - [CName (Canonical Name) RR / CName（规范名称）资源记录](#cname-canonical-name-rr-cname规范名称资源记录)
      - [SOA (Start Of Authority) RR / SOA（起始授权机构）资源记录](#soa-start-of-authority-rr-soa起始授权机构资源记录)
      - [PTR (Pointer) RR / PTR（指针）资源记录](#ptr-pointer-rr-ptr指针资源记录)
      - [MX (Mail Exchange) RR / MX（邮件交换）资源记录](#mx-mail-exchange-rr-mx邮件交换资源记录)
      - [TXT (Text) RR / TXT（文本）资源记录](#txt-text-rr-txt文本资源记录)
    - [Sample Master File / 主文件示例](#sample-master-file-主文件示例)
  - [DNS Changes to Support IPv6 / 为支持 IPv6 而做的 DNS 变更](#dns-changes-to-support-ipv6-为支持-ipv6-而做的-dns-变更)
    - [IPv6 DNS Extensions / IPv6 DNS 扩展](#ipv6-dns-extensions-ipv6-dns-扩展)
    - [Proposed Changes to the IPv6 DNS Extensions / 对 IPv6 DNS 扩展的拟议变更](#proposed-changes-to-the-ipv6-dns-extensions-对-ipv6-dns-扩展的拟议变更)

### List of Figures / 插图目录

- Figure 50-1: Internetwork access without a name system / 图 50-1：没有名称系统时的互联网络访问
- Figure 50-2: Internetwork access with a name system / 图 50-2：有名称系统时的互联网络访问
- Figure 50-3: Name system functions / 图 50-3：名称系统功能
- Figure 50-4: Flat name architecture (flat name space) / 图 50-4：扁平名称体系结构（扁平名称空间）
- Figure 50-5: Hierarchical name architecture (structured name space) / 图 50-5：分层名称体系结构（结构化名称空间）
- Figure 52-1: DNS Functions / 图 52-1：DNS 功能
- Figure 53-1: Example of a global hierarchical domain architecture / 图 53-1：全球层次化域架构示例
- Figure 53-2: DNS tree-related and domain-related terminology / 图 53-2：DNS 树相关与域相关术语
- Figure 53-3: DNS name space “family tree” / 图 53-3：DNS 命名空间“家谱”
- Figure 53-4: DNS labels and domain name construction / 图 53-4：DNS 标签与域名构建
- Figure 54-1: Internet DNS organizational (generic) TLDs / 图 54-1：互联网 DNS 组织型（通用）顶级域
- Figure 54-2: DNS zones of authority / 图 54-2：DNS 权威区域
- Figure 55-1: DNS RR master file and binary field formats / 图 55-1：DNS RR 主文件格式与二进制字段格式
- Figure 55-2: Geographic locations of Internet DNS root name servers / 图 55-2：互联网 DNS 根域名服务器的地理位置
- Figure 56-1: Iterative DNS name resolution / 图 56-1：迭代 DNS 域名解析
- Figure 56-2: Recursive DNS name resolution / 图 56-2：递归 DNS 域名解析
- Figure 56-3: Example of the DNS name resolution process / 图 56-3：DNS 域名解析过程示例
- Figure 56-4: The DNS IN-ADDR.ARPA reverse name resolution hierarchy / 图 56-4：DNS IN-ADDR.ARPA 反向域名解析层次结构
- Figure 57-1: DNS general message format / 图 57-1：DNS 通用报文格式
- Figure 57-2: DNS message header format / 图 57-2：DNS 报文头部格式
- Figure 57-3: DNS message Question section format / 图 57-3：DNS 报文问题部分格式
- Figure 57-4: DNS common RR format / 图 57-4：DNS 通用 RR 格式
- Figure 57-5: DNS Start Of Authority (SOA) RR data format / 图 57-5：DNS 起始授权机构（SOA）资源记录数据格式
- Figure 57-6: DNS standard name notation / 图 57-6：DNS 标准名称表示法

---
# Section III: TCP/IP Application Layer Protocols / 第三卷：TCP/IP 应用层协议

The OSI Reference Model is used to describe the architecture of networking protocols and technologies and to show how they relate to one another. In the chapter describing OSI Reference Model concepts (Chapter 5), I mentioned that its seven layers could be organized into two layer groupings: the lower layers (1 through 4) and the upper layers (5 through 7). While there are certainly other ways to divide the layers, this split best reflects the different roles that the layers play in a network.

> OSI 参考模型用于描述网络协议和技术的体系结构，并展示它们之间的相互关系。在介绍 OSI 参考模型概念的那一章（第 5 章）中，我曾提到其七层结构可以划分为两个层次组：底层（第 1 层至第 4 层）和高层（第 5 层至第 7 层）。虽然当然还有其他划分层次的方式，但这种划分最能反映各层在网络中所扮演的不同角色。

The lower layers are concerned primarily with the mechanics of formatting, encoding, and sending data over a network. These layers involve software elements, but they are often closely associated with networking hardware devices. In contrast, the upper layers are concerned mainly with user interaction and the implementation of software applications, protocols, and services that let us actually use the network. These elements generally don't need to worry about details, relying on the lower layers to ensure that data gets to where it needs to go reliably.

> 底层主要关注数据在网络上的格式化、编码与发送机制。这些层虽然涉及软件要素，但通常与网络硬件设备密切相关。相比之下，高层主要关注用户交互，以及让我们能够实际使用网络的软件应用程序、协议和服务的实现。这些要素通常无需操心底层细节，而是依赖底层来确保数据可靠地送达目的地。

In this section, I describe the details of the many protocols and applications that occupy the upper layers in TCP/IP. The organization of this section is quite different from the previous section’s organization. Since the TCP/IP protocol suite uses an architecture that lumps all the higher layers together, even attempting to differentiate between these layers is not worthwhile. For these reasons, this section is divided by functions, rather than by layers. It contains ten parts: four that discuss application layer protocols that support the operation of TCP/IP, and six that discuss actual application protocols.

> 在本卷中，我将详细介绍位于 TCP/IP 高层的众多协议和应用程序。本卷的组织结构与前一卷大不相同。由于 TCP/IP 协议族采用的体系结构将所有高层合并在了一起，甚至尝试去区分这些高层也没有多大意义。因此，本卷是按功能而非按层次进行划分的。它包含十个部分：四个部分讨论支持 TCP/IP 运行的应用层协议，六个部分讨论实际的应用协议。

The first part discusses naming systems, especially the TCP/IP Domain Name System (DNS). The second part overviews file and resource sharing protocols, with a focus on the Network File System (NFS). The third part covers TCP/IP host configuration and the host configuration protocols: the Boot Protocol (BOOTP) and the Dynamic Host Configuration Protocol (DHCP). The fourth part describes the TCP/IP network management framework, including the Simple Network Management Protocol (SNMP) and Remote Network Monitoring (RMON).

> 第一部分讨论名称系统，尤其是 TCP/IP 的域名系统（DNS）。第二部分概述文件和资源共享协议，重点介绍网络文件系统（NFS）。第三部分涵盖 TCP/IP 主机配置以及主机配置协议：引导协议（BOOTP）和动态主机配置协议（DHCP）。第四部分描述 TCP/IP 网络管理框架，包括简单网络管理协议（SNMP）和远程网络监控（RMON）。

The fifth part introduces TCP/IP applications with a look at application layer addressing and an overview of file and message transfer applications. The sixth part covers the general file transfer protocols: the File Transfer Protocol (FTP) and the Trivial File Transfer Protocol (TFTP). The seventh part explains the many related protocols that together form TCP/IP’s electronic mail application. The eighth part covers the Web and the important Hypertext Transfer Protocol (HTTP). The ninth part describes Usenet (network news) and Gopher. Finally, the tenth part discusses interactive and administrative protocols.

> 第五部分介绍 TCP/IP 应用程序，内容涉及应用层寻址以及文件与消息传输应用程序的概述。第六部分涵盖通用文件传输协议：文件传输协议（FTP）和简单文件传输协议（TFTP）。第七部分解释共同构成 TCP/IP 电子邮件应用的众多相关协议。第八部分涵盖万维网以及重要的超文本传输协议（HTTP）。第九部分描述 Usenet（网络新闻）和 Gopher。最后，第十部分讨论交互式协议和管理协议。

# Part III-1: Name Systems and TCP/IP Name Registration and Name Resolution / 第 III-1 部分：名称系统与 TCP/IP 名称注册和名称解析

Humans and computers first started dealing with each other several decades ago. The relationship between man (and woman!) and machine has been a pretty good one overall, and this is reflected in the fact that while computers were once just the province of techies, they are now mainstream. However, there are areas where humans and computers simply don’t see eye to eye. One of these is in the way that we deal with information.

> 人类和计算机早在几十年前就开始打交道了。人与机器之间的关系总体上相当不错，这一点体现在计算机曾经只是技术专家的专属领地，如今却已成为主流。然而，在某些方面，人类和计算机的“看法”就是完全不同。其中之一就是我们处理信息的方式。

Computers work best with numbers, while most people prefer not to work with numbers. This fundamental difference represented a problem for the designers of networking technology. It made sense from a technical standpoint to design addressing schemes for networks and internetworks using simple numeric identifiers, for simplicity and efficiency. Unfortunately, identifying computers using numeric addresses is cumbersome for people and becomes more so as the number of devices on a network increases. To solve this problem, the techies went to work and came up with name systems for networks. These mechanisms allow computers to continue to use simple, efficient numeric addresses, while letting humans specify names to identify network devices.

> 计算机最擅长处理数字，而大多数人并不喜欢与数字打交道。这种根本差异给网络技术的设计者带来了一个难题。从技术角度看，为了简单和高效，使用简单的数字标识符来设计网络和互联网络的寻址方案是合情合理的。遗憾的是，对人类来说，用数字地址来识别计算机非常繁琐，而且随着网络上设备数量的增加，这种繁琐程度会愈演愈烈。为了解决这个问题，技术专家们着手设计出了网络名称系统。这些机制允许计算机继续使用简单、高效的数字地址，同时让人类能够通过指定名称来标识网络设备。

This part includes eight chapters that explain both the theory and practice behind networking name systems. The first chapter describes the motivation for name systems and the important concepts and techniques behind how they work. The second chapter provides an introduction to name systems on TCP/IP and a brief description of the simple host table name system.

> 本部分包含八个章节，阐述网络名称系统背后的理论与实践。第一章介绍引入名称系统的动机，以及其工作原理背后的重要概念和技术。第二章介绍 TCP/IP 上的名称系统，并简要说明简单的主机表名称系统。

The remaining chapters describe the very important Domain Name System (DNS). The third chapter provides an overview of DNS, including a description of its characteristics and components. The fourth chapter discusses the DNS name space and architecture, and the fifth chapter covers the DNS name registration process, including hierarchical authorities and administration. The sixth chapter describes DNS name servers and how they represent, manage, and provide data when resolution is invoked. The seventh chapter describes DNS clients, called resolvers, how they initiate resolution, and the steps involved in the resolution process. Finally, the eighth chapter ties together the information about name servers and resolvers by providing a look at message exchange between these units, and describing the formats of messages, resource records, and DNS master files. This chapter includes a brief look at the changes made to DNS to support the new version 6 of the Internet Protocol (IPv6) and its much longer addresses.

> 其余各章描述非常重要的域名系统（DNS）。第三章概述 DNS，包括对其特性和组件的说明。第四章讨论 DNS 名称空间与体系结构，第五章涵盖 DNS 名称注册过程，包括分层授权机构与管理。第六章描述 DNS 名称服务器，以及它们如何在调用解析时表示、管理和提供数据。第七章描述称为解析器（resolver）的 DNS 客户端、它们如何发起解析以及解析过程涉及的步骤。最后，第八章将有关名称服务器和解析器的信息串联起来，介绍这些单元之间的报文交换，并说明报文、资源记录和 DNS 主文件的格式。该章还简要介绍了为支持新版本的互联网协议第 6 版（IPv6）及其更长的地址而对 DNS 所做的改动。

Note that even though the abbreviation DNS usually stands for Domain Name System, you will also sometimes see the S stand for other words, especially Service or Server. Also, some documents refer to this name system as the DNS. Most people just say DNS, without the definite article, and that’s the convention I follow here as well.

> 请注意，尽管缩写 DNS 通常代表域名系统（Domain Name System），但你有时也会看到其中的 S 代表其他词，尤其是 Service（服务）或 Server（服务器）。此外，一些文档在提及该名称系统时会在前面加定冠词称作“the DNS”。但大多数人直接说 DNS 而不加定冠词，本书也遵循这一惯例。

A set of related TCP/IP utilities called nslookup, host, and dig can be used by an administrator to query DNS name servers for information. They are useful for a variety of purposes, including manually determining the IP address of a host, checking for specific resource records maintained for a DNS name, and verifying the name resolution function. You can find more information about these utilities in Part III-10.

> 管理员可以使用一组名为 `nslookup`、`host` 和 `dig` 的相关 TCP/IP 实用程序向 DNS 名称服务器查询信息。它们具有多种用途，包括手动确定主机的 IP 地址、检查为某个 DNS 名称维护的特定资源记录，以及验证名称解析功能。你可以在第 III-10 部分中找到有关这些实用程序的更多信息。

# Chapter 50: Name System Issues, Concepts, and Techniques / 第 50 章：名称系统问题、概念与技术

Name systems can be considered as the diplomats of the networking protocol stack. Just as a political diplomat is skilled at speaking multiple languages and ensuring good communications between those who may view the world in different ways, name systems bridge the gulf between the numeric addresses that computers like to use and the simpler names that humans prefer.

> 名称系统可以被看作是网络协议栈中的“外交官”。正如政治外交官擅长使用多种语言，并确保在看待世界的方式不同的人们之间保持良好沟通一样，名称系统弥合了计算机喜欢使用的数字地址与人类偏好的更简单名称之间的鸿沟。

Before looking at specific name systems, it makes sense to discuss them generally. This will help you to understand the reasons why these systems are important and the concepts that underlie all name systems, regardless of their specific implementation.

> 在研究具体的名称系统之前，先从总体上对它们进行讨论是很有意义的。这将帮助你理解这些系统为什么重要，以及所有名称系统（无论其具体实现如何）背后的基本概念。

I begin this chapter with an overview of name systems and a discussion of why they were created. I then discuss the three main functions of a name system: the name space, name registration, and name resolution. I then expand on this functional overview, illustrating how name spaces and architectures work, the issues behind name registration and administration, and finally, name resolution techniques and the practical issues in the resolution process.

> 本章首先概述名称系统并讨论它们为何被创建。然后，我讨论名称系统的三个主要功能：名称空间、名称注册和名称解析。接着，我将扩展这一功能概述，说明名称空间与体系结构如何工作、名称注册与管理背后的问题，以及最后的名称解析技术和解析过程中的实际问题。

This chapter provides an introduction to name systems and doesn’t discuss specific name systems. I like to use examples to explain concepts and, for this purpose, do make reference to the TCP/IP Domain Name System (DNS) at times. However, you do not need to be familiar with DNS to follow this chapter.

> 本章仅对名称系统作一般性介绍，不深入讨论具体的名称系统。我喜欢用示例来解释概念，为此有时会提及 TCP/IP 的域名系统（DNS）。不过，你不需要熟悉 DNS 也能读懂本章。

## Name System Overview / 名称系统概述

One of several important differences between humans and computers is how we prefer to deal with information. Computers work with numbers, while very few humans like to do so. This distinction becomes particularly important when we look at how identifiers, or addresses, are assigned to network devices.

> 人类与计算机之间的几个重要差异之一，是我们偏好处理信息的方式。计算机使用数字工作，而很少有人类喜欢这样做。当我们考察如何为网络设备分配标识符（或地址）时，这种差异变得尤为重要。

### Symbolic Names for Addressing / 用于寻址的符号名称

To a computer, there is no problem with simply giving a number to each device on the network and using those numbers to move information around. Your computer would be perfectly happy if you assigned a number like 341,481,178,295 to it and all the other machines on your network, and then issued commands such as, “Send this file to machine 56,712,489,901.” However, most humans don’t want to use a network in this manner. These long, cryptic numbers don’t mean anything to them. They want to tell their machine, “Send this file to Joe’s computer,” or “Print this on the color laser in the Sales department,” or “Check the latest headlines on CNN’s website.”

> 对计算机而言，只需给网络上的每台设备分配一个数字，然后用这些数字来传输信息，完全没有任何问题。如果你给你的计算机和网络上的所有其他机器分配像 341,481,178,295 这样的数字，然后发出诸如“将此文件发送到机器 56,712,489,901”之类的命令，你的计算机会非常乐意执行。然而，大多数人类不想以这种方式使用网络。这些冗长而晦涩的数字对他们毫无意义。他们想告诉自己的机器：“把这个文件发给乔的电脑”，或者“在销售部的彩色激光打印机上打印这份文件”，或者“查看 CNN 网站的最新头条新闻”。

This difference led to the development of name systems. These technologies allow computers on a network to be given both a conventional numeric address and a more user-friendly, human-readable name, composed of letters, numbers, and other special symbols. Sometimes called a symbolic name, this can be used as an alternative form of addressing for devices. The name system takes care of the functions necessary to manage this system, including ensuring that names are unique, translating from names to numbers, and managing the list of names and numbers.

> 这种差异促成了名称系统的发展。这些技术允许网络上的计算机同时拥有传统的数字地址以及更友好、人类可读的名称（由字母、数字和其他特殊符号组成）。这种名称有时称为符号名称（symbolic name），可以用作设备寻址的另一种形式。名称系统负责管理该体系所需的各项功能，包括确保名称唯一、将名称转换为数字，以及管理名称与数字的列表。

### A Paradox: Name Systems Are Both Essential and Unnecessary / 一个悖论：名称系统既至关重要又非必需

What’s interesting about name systems is that they are extremely important to networks, but at the same time, they often aren’t strictly necessary for a network to operate. This seeming paradox is due again to the difference between humans and computers. Computers need only the numeric addressing scheme, not the names assigned to them. So, without name systems, the computers and the network can still work, but it will be much harder for people to use them!

> 名称系统有趣的地方在于，它们对网络极其重要，但与此同时，它们对网络的运行往往并不是严格必需的。这种看似矛盾的现象同样源于人类与计算机之间的差异。计算机只需要数字寻址方案，而不需要分配给它们的名称。因此，没有名称系统，计算机和网络仍然可以工作，但人类使用起来将会困难得多！

An example of this can most readily be seen when a problem disables the operation of a part of DNS used to provide naming services on the Internet. Technically, DNS isn’t needed to use most parts of the Internet, because all communications use IP addresses. This means that even though you might normally access CNN’s website at www.cnn.com, you could instead just use the IP address 64.236.16.20.

> 当某个故障导致互联网上用于提供命名服务的部分 DNS 无法运行时，最容易看到这种现象的例子。从技术上讲，使用互联网的大多数部分并不需要 DNS，因为所有通信都使用 IP 地址。这意味着，尽管你平时可能通过 www.cnn.com 访问 CNN 的网站，但你也可以直接改用 IP 地址 64.236.16.20。

The problem is that prior to reading this, you probably had no idea what the IP address of CNN’s website is, and that’s true of almost everyone else who uses the site as well. Also, you might want to check not just CNN’s website, but perhaps 1, 2, or 20 other news sites. It would be difficult to remember the numbers for even a small percentage of the thousands of different websites on the Internet, so each time you wanted to access a resource, you would need to manually look up its address, as shown in Figure 50-1.

> 问题在于，在读到这句话之前，你可能根本不知道 CNN 网站的 IP 地址是什么，而且几乎所有其他访问该网站的人也一样。此外，你可能不仅想查看 CNN 网站，还想查看另外 1 个、2 个甚至 20 个新闻网站。互联网上有成千上万个不同的网站，哪怕只记住其中很小一部分的数字也是极其困难的，因此每次你想访问某个资源时，都需要手动查找它的地址，如图 50-1 所示。

![Figure 50-1: Internetwork access without a name system / 图 50-1：没有名称系统时的互联网络访问](images/fig_50_1.png)

*Figure 50-1: Internetwork access without a name system When there is no name system, a user must know the address of any device he or she wishes to access on the internetwork. Since most of us have limited memories for numbers, this means each access must be preceded by an inefficient, tedious, manual address lookup.*

> 图 50-1：没有名称系统时的互联网络访问。当没有名称系统时，用户必须知道自己想要在互联网络上访问的任何设备的地址。由于我们大多数人对数字的记忆力有限，这意味着每次访问之前都必须进行低效、繁琐的手动地址查找。

In contrast, it’s much easier to remember the names of resources. With a name system, you just enter the name of a device, and the name system converts it to an address, as shown in Figure 50-2. This is why name systems are so important, even if they aren’t needed by the networking technologies themselves. In fact, the reliance on name systems like DNS is so significant that many people don’t even realize they can enter IP addresses into their web browsers!

> 相比之下，记住资源的名称要容易得多。有了名称系统，你只需输入设备的名称，名称系统就会将其转换为地址，如图 50-2 所示。这就是为什么即使网络技术本身不需要名称系统，它们却依然如此重要的原因。事实上，人们对像 DNS 这样的名称系统的依赖程度如此之高，以至于许多人甚至没有意识到他们可以在网页浏览器中直接输入 IP 地址！

![Figure 50-2: Internetwork access with a name system / 图 50-2：有名称系统时的互联网络访问](images/fig_50_2.png)

*Figure 50-2: Internetwork access with a name system When an internetwork is equipped with a name system, the user no longer needs to know the address of a device to access it. He or she enters the name, and the name system converts it into an address automatically, like a computerized Rolodex, as shown here. The name system then passes the address to the client software, which uses that address to access the requested resource as if the user had entered it directly.*

> 图 50-2：有名称系统时的互联网络访问。当互联网络配备了名称系统后，用户不再需要知道设备的地址即可访问它。用户只需输入名称，名称系统就会如图所示，像一台计算机化的名片旋转架（Rolodex）一样自动将名称转换为地址。随后，名称系统将该地址传递给客户端软件，客户端软件使用该地址访问所请求的资源，就像用户直接输入了该地址一样。

### Factors That Determine the Necessity of a Name System / 决定名称系统必要性的因素

More generally, the importance of a name system depends greatly on the characteristics of the network where it is used. The following are the three main issues in determining the need for a name system:

> 更一般地说，名称系统的重要性在很大程度上取决于使用它的网络的特性。以下三个主要因素决定了是否需要名称系统：

- Network Size With a really small network and only a handful of computers, having human users remember the numeric addresses for these machines is at least feasible, if not ideal. For example, a small home network with two or three machines doesn’t really need a name system, in theory. If you have thousands or millions of devices, however, the name system becomes essential.

> - 网络规模：对于非常小、只有几台计算机的网络，让人类用户记住这些机器的数字地址虽不理想，但至少是可行的。例如，一个只有两三台机器的小型家庭网络，理论上并不真正需要名称系统。然而，如果你有成千上万甚至数百万台设备，名称系统就变得至关重要了。

- Address Size and Complexity The more complex the numeric addressing scheme, or the larger the numbers used, the more difficult it is for humans to remember the numbers. This makes having a name system all the more essential for the users of those addresses.

> - 地址大小与复杂性：数字寻址方案越复杂，或者所使用的数字越大，人类就越难记住这些数字。这使得拥有名称系统对这些地址的使用者来说更加必不可少。

- User Base Size and Skill In the early days of networks, a small number of highly skilled and well-trained engineers used them, and these people sometimes just memorized the numbers of the machines they worked with every day. In modern networks with thousands or millions of regular users, expecting the average person to remember device numbers is not reasonable.

> - 用户群体规模与技能水平：在网络发展的早期，只有少数技术精湛、训练有素的工程师使用网络，这些人有时会直接背下他们每天打交道的机器的数字地址。而在拥有成千上万乃至数百万普通用户的现代网络中，指望普通人记住设备数字编号是不现实的。

> **[Key Concept / 核心概念]** Networking name systems are important because they allow devices to be assigned efficient numeric addresses, while still enabling humans to access them using names that are easier to remember. Name systems become more important as you increase the size of the network, the address, or the user base. They are also more essential when the user base is limited in skill or experience.
>
> 网络名称系统之所以重要，是因为它们允许为设备分配高效的数字地址，同时仍能让人类使用更易于记忆的名称来访问这些设备。随着网络规模、地址长度或用户群体的增大，名称系统会变得越来越重要。当用户群体的技能或经验有限时，名称系统也更加不可或缺。

Looking at these issues, we can see that the trends in today’s networks are all in the direction of increasing the importance of name systems. Our networks, both private and public, are growing larger, and we have more people using them, including more people without a technical background. We are also increasingly moving from small addresses to larger ones. The best example of this is the upcoming change to IP. While DNS is important for the 32-bit addresses used in IPv4, it’s even more important for dealing with the enormous 128-bit addresses of IPv6 (see Part II-4).

> 纵观这些因素，我们可以看到当今网络的发展趋势都在不断提升名称系统的重要性。无论是专用网络还是公共网络，其规模都在不断扩大，使用它们的人也越来越多，其中包括越来越多没有技术背景的人。同时，我们也越来越多地从较短的地址转向较长的地址。最好的例子就是即将到来的 IP 变更。虽然 DNS 对 IPv4 使用的 32 位地址已经很重要，但在处理 IPv6 庞大的 128 位地址时，它甚至更加重要（参见第 II-4 部分）。

## Basic Name System Functions: Name Space, Name Registration, and Name Resolution / 基本名称系统功能：名称空间、名称注册和名称解析

While the difference between numeric addresses and symbolic names is very significant to the users of network devices, it’s important to remember that both numbers and names really serve the same basic purpose: device identification. Even when we use a name system to make devices easier to access, the computers themselves will still normally need to use the underlying numeric identifier. In essence, every device will end up with (at least) two identifiers: a number and a name.

> 虽然数字地址与符号名称之间的差异对网络设备用户来说非常显著，但必须记住，数字和名称实际上服务于同一个基本目的：标识设备。即使我们使用名称系统来让设备更易于访问，计算机本身通常仍然需要使用底层的数字标识符。本质上，每台设备最终都会拥有（至少）两个标识符：一个数字和一个名称。

The fact that devices end up with multiple identifiers is what allows both people and their machines to use the method of identification they prefer. However, it means that there must be ways of managing the assignment of names to devices and converting between them. A name system involves more than just slapping names on computers. It must be a complete system that allows names to be used by the humans while numbers continue to be used by the devices.

> 设备最终拥有多个标识符这一事实，使得人和机器都可以各自使用自己偏好的标识方法。然而，这也意味着必须有办法管理名称到设备的分配，并在两者之间进行转换。名称系统不仅仅是给计算机随便贴上名称标签。它必须是一个完整的系统，使得人类可以使用名称，而设备则继续使用数字。

At the highest level, a name system must handle three basic functions:

> 在最高层次上，名称系统必须处理三个基本功能：

- Name Space Definition The name system defines a name space for the networking system on which it runs. The name space, also sometimes called a name architecture, describes the rules for how names are structured and used. It also defines how the name of one device is related to the names of other devices in the system and how to ensure that there are no invalid names that would cause problems with the system as a whole.

> - 名称空间定义（Name Space Definition）：名称系统为其所运行的网络系统定义一个名称空间。名称空间有时也称为名称体系结构，它描述了名称如何构成和使用的规则。它还定义了系统中某台设备的名称与其他设备名称之间的关系，以及如何确保不存在会导致整个系统出现问题的无效名称。

- Name Registration To implement the name system, a name must be assigned to each device on the network. Like any addressing system, a name system cannot work properly unless every name on the system is unique. We need some way of managing how the names are assigned so the result is sensible. The process of linking specific names to particular devices is usually called name registration.

> - 名称注册（Name Registration）：为了实现名称系统，必须为网络上的每台设备分配一个名称。像任何寻址系统一样，除非系统上的每个名称都是唯一的，否则名称系统无法正常工作。我们需要某种方式来管理名称的分配，以使结果合理有序。将特定名称关联到具体设备的过程通常称为名称注册。

- Name Resolution Even though humans like symbolic names, computers usually have little use for them. It is necessary to define a mechanism by which a device’s symbolic name can be translated into its numeric address. This process is usually called name resolution.

> - 名称解析（Name Resolution）：尽管人类喜欢符号名称，但计算机通常对它们几乎没有用处。因此有必要定义一种机制，将设备的符号名称转换为其数字地址。这个过程通常称为名称解析。

The name space is more of a descriptive function, which defines how names work in the system. Name registration and resolution are more active functions, with each name system including one or more specific procedures for how these jobs are carried out. Name registration and resolution are in some ways complements of each other, so certain registration techniques are most often associated with particular resolution methods. In turn, the types of registration and resolution methods that are possible depend on the name space, and in particular, its architecture. These relationships are shown in simplified form in Figure 50-3.

> 名称空间更偏向于一种描述性功能，它定义了名称在系统中如何运作。名称注册和解析则是更主动的功能，每个名称系统都包含一个或多个用于执行这些任务的具体规程。名称注册和解析在某些方面互为补充，因此特定的注册技术最常与特定的解析方法相关联。反过来，可能采用的注册和解析方法的类型又取决于名称空间，特别是其体系结构。这些关系以简化的形式如图 50-3 所示。

![Figure 50-3: Name system functions / 图 50-3：名称系统功能](images/fig_50_3.png)

*Figure 50-3: Name system functions This diagram shows the relationships between the three main functions of a name system. The name space defines the structure of the name system and the rules for creating names. The name space is used as the basis for the name registration method, which defines the mappings between names and addresses. When a user wants to access a device by name, a name resolution method is used to consult the name space, determine what address is associated with a name, and then convert the name to an address.*

> 图 50-3：名称系统功能。该图展示了名称系统三个主要功能之间的关系。名称空间定义了名称系统的结构以及创建名称的规则。名称空间用作名称注册方法的基础，而名称注册方法定义了名称与地址之间的映射。当用户希望通过名称访问某台设备时，会使用名称解析方法来查询名称空间，确定与该名称关联的地址，然后将名称转换为地址。

The processes of registration and resolution can be either quite plain or fairly complicated, depending on the type of name system used. Simple name systems are largely manual in operation, easy to understand, and best used in smaller networks. Larger, more complex networks and internetworks require more sophisticated methods of registration and resolution, which involve less administrator intervention and scale better as new machines are added to the network.

> 注册和解析的过程既可能非常朴素简单，也可能相当复杂，这取决于所使用的名称系统的类型。简单的名称系统主要依靠手动操作，易于理解，最适合用于小型网络。更大、更复杂的网络和互联网络则需要更精密的注册和解析方法，这些方法所需的管理员干预较少，并且在向网络添加新机器时具有更好的可扩展性。

Although name registration and name resolution work as functions at the highest level, they are probably better thought of as sets of functions. Name registration is necessarily tied to issues such as name system administration and management, and understanding resolution requires that we look at a number of important implementation issues in the areas of efficiency and reliability. The rest of this chapter expands on this overview by considering each of these three functions in more detail.

> 尽管名称注册和名称解析在最高层面上作为独立功能运行，但更准确地讲，它们应该被视为两组功能。名称注册必然与名称系统的行政管理与维护等问题紧密相连；而要理解名称解析，则需要我们考察效率与可靠性方面的一系列重要实现问题。本章其余部分将通过更详细地探讨这三个功能来扩展上述概述。

> **[Key Concept / 核心概念]** A name system consists of three theoretical high-level functions: the name space, which describes how names are created and organized; the name registration technique, which is used to set up relationships between names and addresses; and the name resolution method, which is responsible for translating names to addresses.
>
> 名称系统由三个理论上的高层功能组成：描述名称如何创建与组织的名称空间、用于建立名称与地址之间关系的名称注册技术，以及负责将名称转换为地址的名称解析方法。

## Name Spaces and Name Architectures / 名称空间与名称体系结构

The main idea of a name system is to provide a way to identify devices using symbolic names. Like any identification mechanism, before it can be used, we must define the way that identification will be performed. Numeric addressing schemes (like IP addresses) have rules for how addresses are created and assign addresses to each device from their address space. In a similar way, devices in a name system are given names from the system’s name space.

> 名称系统的主要思想是提供一种使用符号名称来标识设备的方法。像任何标识机制一样，在使用之前，我们必须定义执行标识的方式。数字寻址方案（如 IP 地址）具有关于如何创建地址并从其地址空间为每台设备分配地址的规则。同样，名称系统中的设备也会从该系统的名称空间中获得名称。

### Name Space Functions / 名称空间功能

Of the three main components of a name system, the name space is the most abstract. It is also the most fundamental part of the system, since it actually describes how the names are created. There are several aspects to what the name space defines in a name system:

> 在名称系统的三个主要组成部分中，名称空间是最抽象的。它也是系统中最基础的部分，因为它实际上描述了名称是如何创建的。名称空间在名称系统中定义的内容涉及以下几个方面：

- Name Size and Maximum Number of Names The name space specifies the number of characters (symbols) that compose names. It also defines the maximum number of names that can appear in the system.

> - 名称长度与最大名称数量：名称空间指定构成名称的字符（符号）数量，同时也定义了系统中允许出现的名称的最大数量。

- Name Rules and Syntax The name space specifies which characters and symbols are allowed in a name. This is used to allow legal names to be chosen for all devices, while avoiding illegal names.

> - 名称规则与语法：名称空间规定了名称中允许使用哪些字符和符号。这用于确保为所有设备选择合法的名称，同时避免使用非法名称。

- Name Architecture and Semantics Each name space uses a specific architecture or structure, which describes how names are constructed and interpreted.

> - 名称体系结构与语义：每个名称空间都采用特定的体系结构或结构，用以描述名称如何构造和解释。

The concepts of name size and name syntax are relatively straightforward. The name architecture is probably the most important differentiating characteristic of name systems. For this reason, name spaces are sometimes even called name architectures. The architecture of the name space determines whether names are assigned and used as a simple unstructured set of symbols or have a more complex internal structure. In the latter case, the name space also must define how elements of a particular name are related to each other.

> 名称长度和名称语法的概念相对直观。名称体系结构可能是名称系统中最重要的区分特征。因此，名称空间有时甚至直接被称为名称体系结构。名称空间的体系结构决定了名称是作为一组简单的非结构化符号来分配和使用，还是具有更复杂的内部结构。在后一种情况下，名称空间还必须定义特定名称中的各个元素之间如何相互关联。

Theoretically, many different name architectures are possible. In practice, most fall into one of two categories: flat and hierarchical.

> 从理论上讲，可能存在许多不同的名称体系结构。在实践中，大多数属于以下两类之一：扁平型（flat）和分层型（hierarchical）。

### Flat Name Architecture (Flat Name Space) / 扁平名称体系结构（扁平名称空间）

In a flat name architecture, names are assigned as a sequence of symbols that are interpreted as a single, whole label without any internal structure. There is no clear relationship between any name and any other name.

> 在扁平名称体系结构中，名称被分配为一串符号，它们被解释为一个单一的、完整的标签，没有任何内部结构。任意一个名称与其他名称之间都不存在明确的关联。

An example of this sort of architecture would be a name system where computers are given unstructured names like Engineering Workstation 1 or Joanne’s PC, as shown in the example in Figure 50-4.

> 这类体系结构的一个例子是这样的名称系统：计算机被赋予诸如 `Engineering Workstation 1` 或 `Joanne’s PC` 之类的非结构化名称，如图 50-4 中的示例所示。

![Figure 50-4: Flat name architecture (flat name space) / 图 50-4：扁平名称体系结构（扁平名称空间）](images/fig_50_4.png)

*Figure 50-4: Flat name architecture (flat name space) This diagram shows an example of a flat name architecture. There is no structure that organizes the names or dictates how they must be constructed. Logically, each device is a peer of each of the others.*

> 图 50-4：扁平名称体系结构（扁平名称空间）。该图展示了一个扁平名称体系结构的示例。其中没有任何结构来组织这些名称或规定它们的构造方式。在逻辑上，每台设备都是其他设备的对等体。

### Hierarchical Name Architecture (Structured Name Space) / 分层名称体系结构（结构化名称空间）

In a hierarchical name architecture, or structured name space, the names are a sequence of symbols, but these symbols are assigned using a specific and clear structure. Each name consists of discrete elements that are related to each other, usually by using hierarchical parent/child semantics. There are many naming architectures in various contexts that use this type of hierarchical structure. For example, consider how a large company might set up an organization chart and name the executives and officers in the organization. One hypothetical example of a hierarchical name architecture is illustrated in Figure 50-5.

> 在分层名称体系结构（或称结构化名称空间）中，名称虽然也是一串符号，但这些符号是按照特定且清晰的结构来分配的。每个名称由彼此关联的离散元素组成，通常采用分层的父/子语义。在各种情境下都有许多采用此类分层结构的命名体系结构。例如，想想一家大公司如何建立组织结构图，并对组织中的高管和主管进行命名。图 50-5 展示了一个假设的分层名称体系结构示例。

The best-known real-world example of a hierarchical name space is the name space of DNS (see Chapter 53), which uses text labels separated by periods (or dots) to form an internal structure. All the names in the system are organized into a structure, and a particular device’s place in the structure can be determined by looking at its name. For example, www.tcpipguide.com refers to the World Wide Web server for The TCP/IP Guide, which is named under the umbrella of commercial (.com) companies.

> 现实世界中最著名的分层名称空间示例是 DNS 的名称空间（参见第 53 章），它使用由句点（或点号）分隔的文本标签来形成内部结构。系统中的所有名称都被组织在一个结构中，并且可以通过查看某台设备的名称来确定它在该结构中的位置。例如，`www.tcpipguide.com` 指的是《TCP/IP 指南》（The TCP/IP Guide）的万维网服务器，它位于商业公司（`.com`）这一大类之下。

![Figure 50-5: Hierarchical name architecture (structured name space) / 图 50-5：分层名称体系结构（结构化名称空间）](images/fig_50_5.png)

*Figure 50-5: Hierarchical name architecture (structured name space) This diagram contains the same devices as Figure 50-4, but they have been arranged using a hierarchical, structured name architecture. In this case, the organization has chosen to structure its device names first by facility location, and then by department. Each name starts with something like USA-Service- or EU-Mfg-. This has immediate benefits by providing local control over device naming without risk of conflicts. If someone named John were hired into the USA sales force, his machine could be named USA-Sales-John, without conflicting with the machine owned by John of the European sales force (EU-Sales-John). The structure also makes it easier to know immediately where a device can be found within the organization.*

> 图 50-5：分层名称体系结构（结构化名称空间）。该图包含与图 50-4 相同的设备，但它们已使用分层的、结构化的名称体系结构进行了排列。在此例中，该组织选择先按办公地点、再按部门来组织其设备名称。每个名称都以类似 `USA-Service-` 或 `EU-Mfg-` 的前缀开头。这带来了立竿见影的好处：既能提供对设备命名的本地控制权，又没有名称冲突的风险。如果美国销售团队雇佣了一位名叫约翰（John）的员工，他的机器可以命名为 `USA-Sales-John`，而不会与欧洲销售团队中约翰拥有的机器（`EU-Sales-John`）发生冲突。这种结构也使得人们更容易一眼就看出某台设备位于组织内的什么位置。

### Comparing Name Architectures / 名称体系结构的比较

As you will see in the next two sections in this chapter, the architecture of the name space is intimately related to how names are registered and managed, and ultimately, how they are resolved. A flat name space requires a central authority of some sort to assign names to all devices in the system to ensure uniqueness. A hierarchical name architecture is ideally suited to a more distributed registration scheme that allows many authorities to share in the registration and administrative process.

> 正如你将在本章接下来的两节中看到的，名称空间的体系结构与名称的注册和管理方式，以及最终的解析方式密切相关。扁平名称空间需要某种中央权威机构为系统中的所有设备分配名称以确保唯一性。而分层名称体系结构则非常适合更分布式的注册方案，允许多个权威机构共同分担注册和管理过程。

All of this means that the advantages and disadvantages of each of these architectures are not a great mystery. Flat name spaces have the advantage of simplicity and the ability to create short and easily remembered names, as shown in Figure 50-4. However, they do not scale well to name systems containing hundreds or thousands of machines, due to the difficulties in ensuring each name is unique. For example, what happens if there are four people named John who all try to name their computers John’s PC? Another issue is the overhead needed to centrally manage these names.

> 所有这些都意味着，每种体系结构的优缺点并不难理解。扁平名称空间的优点在于简单，而且能够创建简短易记的名称，如图 50-4 所示。然而，由于难以确保每个名称都是唯一的，它们无法很好地扩展到包含数百或数千台机器的名称系统。例如，如果有四个名叫约翰的人都试图把自己的电脑命名为 `John’s PC`，会发生什么情况？另一个问题是集中管理这些名称所需的开销。

In contrast, hierarchical name spaces are more sophisticated and flexible, because they allow names to be assigned using a logical structure. We can name our machines using a hierarchy that reflects our organization’s structure, for example, and give authority to different parts of the organization to manage parts of the name space. As long as each department is named uniquely and that unique department name is part of each machine name, we don’t need to worry about each assigned name being unique across the entire organization; it just needs to be unique within the department. Thus, we can have four different machines named with their department name and John, as Figure 50-5 demonstrates. The price of this flexibility is the need for longer names and more complexity in name registration and resolution.

> 相比之下，分层名称空间更精密也更灵活，因为它们允许使用逻辑结构来分配名称。例如，我们可以采用反映组织结构的层级来命名机器，并授权组织的不同部门管理名称空间的各自部分。只要每个部门的名称是唯一的，并且该唯一的部门名称是每台机器名称的一部分，我们就不需要担心分配的每个名称在整个组织内都是唯一的；它只需要在该部门内唯一即可。因此，我们可以有四台不同的机器用各自的部门名称加上 John 来命名，如图 50-5 所示。这种灵活性的代价是需要更长的名称，以及在名称注册和解析方面增加的复杂性。

> **[Key Concept / 核心概念]** The two most common types of name architecture are the flat name space and the hierarchical name space. Names in a flat name space are all peers with no relationship. In a hierarchical architecture, a multiple-level structure is used to organize names in a specific way. The flat system is simpler and satisfactory for small networks. The hierarchical name space is more flexible and powerful, and better suited to larger networks and internetworks.
>
> 两种最常见的名称体系结构是扁平名称空间和分层名称空间。扁平名称空间中的名称彼此都是对等的，没有相互关系。而在分层体系结构中，使用多级结构按特定方式组织名称。扁平系统更简单，适合小型网络。分层名称空间则更灵活、更强大，更适合较大的网络和互联网络。

## Name Registration Methods, Administration, and Authorities / 名称注册方法、管理与权威机构

It seems obvious that for our name system to be implemented, we need some method of assigning names to each of the devices that will use the system. Just as a name system has a name space that is comparable to an addressing system’s address space, it also must implement a set of rules and procedures for assigning names, comparable to how an addressing system assigns addresses. This is called name registration.

> 显而易见，为了实现我们的名称系统，我们需要某种方法来为将使用该系统的每台设备分配名称。正如名称系统拥有相当于寻址系统地址空间的名称空间一样，它还必须实现一套分配名称的规则和规程，这相当于寻址系统分配地址的方式。这称为名称注册（name registration）。

### Name Registration Functions / 名称注册功能

In general, name registration encompasses the following four concepts and tasks:

> 一般来说，名称注册包含以下四个概念和任务：

- Name Assignment and Guarantee of Uniqueness The core task of the name registration process is assigning names to devices. Like all identification schemes, a key requirement of name registration is ensuring that each name is unique. Duplicated names cause ambiguity and make consistent name resolution impossible.

> - 名称分配与唯一性保证：名称注册过程的核心任务是为设备分配名称。与所有标识方案一样，名称注册的一个关键要求是确保每个名称都是唯一的。重复的名称会导致歧义，并使一致的名称解析成为不可能。

- Central Registration Authority Designation Ensuring uniqueness of names requires that there be someone in charge of the name assignment process. This central registration authority may be a single individual that maintains a file containing names, or it may be an organization that is responsible for the overall name registration process. The authority is also charged with resolving problems and conflicts that may arise in registrations.

> - 指定中央注册权威机构：确保名称的唯一性需要有人负责名称分配过程。这个中央注册权威机构可以是一个维护包含名称的文件的个人，也可以是一个负责整个名称注册过程的组织。该权威机构还负责解决注册过程中可能出现的问题和冲突。

- Registration Authority Delegation In smaller name systems, the central registration authority may be responsible for the actual registration process for all devices. In larger, hierarchical name systems, having this process centralized is impractical. Instead, the central registration authority will divide the name space and delegate authority for registering names in different parts of it to subordinate organizations. This requires a delegation policy to be developed and implemented.

> - 注册授权委派：在较小的名称系统中，中央注册权威机构可能负责所有设备的实际注册过程。但在较大的分层名称系统中，集中执行这一过程是不切实际的。相反，中央注册权威机构会将名称空间划分开，并将其中不同部分的名称注册权限委派给下级组织。这就需要制定并实施委派策略。

- Hierarchical Structure Definition When a hierarchical name space is used, the central authority is responsible for defining how the structure will look. This, in turn, dictates how names can be registered in different parts of the hierarchy, and of course, also impacts how authority is delegated.

> - 分层结构定义：当使用分层名称空间时，中央权威机构负责定义该结构的具体形式。这反过来决定了在层级结构的不同部分如何注册名称，当然也会影响权限如何委派。

The complexity of the name registration process depends to a great extent on the size and complexity of the name system as a whole, and, in particular, on the architecture of the name space. In a simple name system using a flat name space, registration is usually accomplished using a single authority. There is no structure and usually no delegation of authority, so there isn’t much to registration. For hierarchical name systems, name registration is tied tightly to the hierarchy used for names.

> 名称注册过程的复杂性在很大程度上取决于整个名称系统的规模与复杂性，特别是名称空间的体系结构。在使用扁平名称空间的简单名称系统中，注册通常由单一权威机构完成。由于没有结构，通常也没有权限委派，因此注册工作非常简单。对于分层名称系统而言，名称注册与名称所使用的层级结构紧密绑定。

### Hierarchical Name Registration / 分层名称注册

The central authority defines the structure of the hierarchy and decides how the hierarchy is to be partitioned into subsets that can be independently administered by other authorities. Those authorities may, in turn, delegate subsets of their name spaces as well, creating a flexible and extensible system.

> 中央权威机构定义层级结构，并决定如何将该层级划分为可由其他权威机构独立管理的子集。这些机构反过来又可以委派自己名称空间的子集，从而创建一个灵活且可扩展的系统。

This ability to delegate authority for name registration is one of the most powerful benefits of a hierarchical name space. For example, in DNS, a central authority is responsible for name registration as a whole. This central authority is in charge of deciding which top-level domains—such as .com, .edu, .info, and .uk—are allowed to exist. Authority for managing each of these subsets of the worldwide hierarchy is then delegated to other organizations. These organizations continue the process of dividing the hierarchy as they see fit. Eventually, each organization is able to decide how it will name its own internal systems independently; for example, IBM can register names in any way it sees fit within the ibm.com name.

> 能够委派名称注册权限，是分层名称空间最强大的优势之一。例如，在 DNS 中，有一个中央权威机构负责整体的名称注册工作。该中央权威机构负责决定允许存在哪些顶级域——例如 `.com`、`.edu`、`.info` 和 `.uk`。随后，管理全球层级中每一个此类子集的权限被委派给其他组织。这些组织根据自身需要继续划分层级。最终，每个组织都能够独立决定如何命名其内部系统；例如，IBM 可以按其认为合适的任何方式在 `ibm.com` 名称下注册名称。

### Name Registration Methods / 名称注册方法

There are several common methods by which the actual process of registration is carried out. These include table name registration, broadcast name registration, and database registration. Each of these has its strengths and weaknesses, and again, some are better suited to flat name spaces and some to hierarchical ones.

> 实际执行注册过程有几种常见方法，包括表名称注册、广播名称注册和数据库注册。每种方法都有其优缺点，而且同样地，有些更适合扁平名称空间，有些则更适合分层名称空间。

### Table Name Registration / 表名称注册

Using table name registration, name assignments are maintained in a table by an administrator. When names need to be added, deleted, or changed, the table is edited.

> 采用表名称注册时，名称分配由管理员维护在一张表中。当需要添加、删除或更改名称时，直接编辑该表即可。

This technique is usually associated with small, flat name space name systems. It has the same benefits and drawbacks as flat architecture in general: It is simple and easy to implement, but doesn’t scale well to larger systems. With a dozen machines, having someone edit name registration tables is practical; with thousands of machines, it is not. It is also not conducive to a hierarchical system where there are multiple authorities, because the table needs to be kept in one place.

> 这种技术通常与小型、扁平名称空间的名称系统相关联。它与一般的扁平体系结构具有相同的优缺点：简单且易于实现，但不能很好地扩展到较大的系统。对于十几台机器而言，让人编辑名称注册表是切实可行的；但对于数千台机器而言，这就行不通了。由于该表需要存放在一个地方，它也不利于存在多个权威机构的分层系统。

In larger internetworks, tables may be used as an adjunct to one of the other, more sophisticated, registration techniques.

> 在较大的互联网络中，表可以作为其他更精密的注册技术的辅助手段来使用。

### Broadcast Name Registration / 广播名称注册

Broadcast name registration is a trial-and-error technique. A device that wants to use a particular name sends out a message to all other devices on the network, asking if anyone else is already using it. If so, it chooses a different name. If not, the name is considered registered and can then be used.

> 广播名称注册是一种试错技术。想要使用某个特定名称的设备会向网络上的所有其他设备发送一条消息，询问是否已有其他设备正在使用该名称。如果有，它就选择另一个名称；如果没有，该名称即被视为已注册并可以投入使用。

This technique is more sophisticated than using tables, but it is still limited to use in relatively small systems. It is not practical to attempt to broadcast to thousands of systems, and this method could not be used over the Internet, since there is no way to broadcast to every device on an internetwork.

> 这种技术比使用表更精密一些，但仍然仅限于在相对较小的系统中使用。尝试向数千个系统发送广播是不切实际的，而且该方法无法在互联网上使用，因为无法向互联网络上的每一台设备进行广播。

### Database Registration / 数据库注册

With database registration, a database of name assignments is maintained. To register a name, a request must be made to have the name assignment added to the database. If the authority for the name system is entirely centralized, the database will be centralized and maintained by that authority. If authority for parts of the hierarchy is delegated, then a distributed database is used for registration, with each authority maintaining the part of the database describing its section of the hierarchy.

> 采用数据库注册时，会维护一个记录名称分配的数据库。要注册一个名称，必须提出请求，将该名称分配添加到数据库中。如果名称系统的权限完全集中，那么该数据库就是集中式的，由该权威机构维护。如果层级中各部分的权限被委派出去，那么注册就会使用分布式数据库，由每个权威机构各自维护描述其所属层级部分的那一部分数据库。

This is the most sophisticated technique and one normally associated with hierarchical name systems like DNS. It has several benefits, including flexibility, reliability, and distribution of maintenance effort. Its main drawback is complexity.

> 这是最精密的技术，通常与 DNS 等分层名称系统相关联。它具有多项优势，包括灵活性、可靠性以及能够分担维护工作量。其主要缺点是复杂性。

> **[Key Concept / 核心概念]** Name registration is the process by which names are linked to addresses in a name system. It encompasses activities such as central registry authority designation and delegation, and name space structure management. The most common methods of name registration, in order of both increasing capability and complexity, are manual table maintenance, broadcast registration, and database registration.
>
> 名称注册是在名称系统中将名称与地址关联起来的过程。它涵盖指定中央注册权威机构、权限委派以及名称空间结构管理等活动。按能力和复杂性由低到高排列，最常见的名称注册方法依次是：手动维护表、广播注册和数据库注册。

## Name Resolution Techniques and Elements / 名称解析技术与要素

As we discussed earlier in this chapter, using a name system creates two parallel identification systems for computers: the numbers used by machines and the names used by people. The job of the name system is to integrate these two schemes. Name registration allows humans to specify which machines use which names. This is only half the process, however; we also need a way for machines to take a name given to them by a human and translate it into the numeric address it can actually use for communication. This is called name resolution.

> 正如我们在本章前面讨论的，使用名称系统会为计算机创建两套并行的标识系统：机器使用的数字和人类使用的名称。名称系统的任务是将这两种方案整合起来。名称注册允许人类指定哪些机器使用哪些名称。然而，这只是整个过程的一半；我们还需要一种方法，让机器能够接收人类提供的名称，并将其转换为它实际上可以用于通信的数字地址。这称为名称解析（name resolution）。

Name resolution, also sometimes called name translation, mapping, or binding, is the most well-known aspect of name systems, because it is where most of the “heavy lifting” of a name system occurs. The name space is generally set up once, and name registration occurs infrequently—only when names must be created or changed. In contrast, every user of a name system instructs the machines he or she uses to perform name resolution, hundreds or even thousands of times a day.

> 名称解析有时也称为名称转换（name translation）、映射（mapping）或绑定（binding），它是名称系统中最广为人知的方面，因为名称系统的大部分“繁重工作”都发生在这里。名称空间通常只设置一次，名称注册也不常发生——仅在必须创建或更改名称时才进行。相比之下，名称系统的每一位用户每天都会指示自己使用的机器执行数百次甚至数千次名称解析。

### Name Resolution Methods / 名称解析方法

Several different techniques can be used for name resolution. How this function is implemented depends a great deal on the other two name system functions: name space and name registration. As you might imagine, a simple name system with a simple name registration method will most often use a simple resolution method as well. Complex hierarchical systems with distributed databases require more sophistication in how names are resolved. There are three common name resolution methods: table name resolution, broadcast name resolution, and client/server name resolution.

> 名称解析可以采用几种不同的技术。这一功能如何实现，很大程度上取决于名称系统的另外两个功能：名称空间和名称注册。不难想象，采用简单名称注册方法的简单名称系统，通常也会采用简单的解析方法。而拥有分布式数据库的复杂分层系统，则在名称解析方式上需要更高的精密性。常见的名称解析方法有三种：表名称解析、广播名称解析和客户端/服务器名称解析。

### Table-Based Name Resolution / 基于表的名称解析

The table used for table-based name registration is consulted by a device when resolution needs to be performed. The table tells the device how to transform the name of the machine it needs to contact into an address.

> 当需要执行解析时，设备会查询用于基于表的名称注册的那张表。该表会告诉设备如何将需要联系的机器名称转换为地址。

This technique obviously corresponds to table name registration. It is the simplest and least capable of the three methods. Table name resolution is suitable for stand-alone use only in very small name systems, but it can be a supplement to other methods as well.

> 这种技术显然与表名称注册相对应。它是三种方法中最简单、能力也最弱的一种。表名称解析仅适合在非常小的名称系统中单独使用，不过它也可以作为其他方法的补充。

### Broadcast Name Resolution / 广播名称解析

When a device needs to resolve a name, it broadcasts a query that says something to this effect: “I need to send to the device named X. Who is that?” The device whose name is X responds, “I’m X, and my numeric address is N.”

> 当设备需要解析某个名称时，它会广播一条大意如下的查询：“我需要向名为 X 的设备发送数据。它是谁？”名为 X 的设备会回应：“我是 X，我的数字地址是 N。”

This is the complement of broadcast name registration. It, too, can be used only in simple systems where every device can hear a broadcast. The use of broadcasts also makes it wasteful of network bandwidth.

> 这是广播名称注册的对应方法。它同样只能用于每台设备都能听到广播的简单系统中。使用广播还会造成网络带宽的浪费。

### Client/Server Name Resolution / 客户端/服务器名称解析

With client/server name resolution, servers are programmed with software that allows them to respond to name resolution requests sent by clients. These servers take the name in the request, look up the associated numeric identifier in a database, and send it back in a response.

> 在客户端/服务器名称解析中，服务器运行着使其能够响应客户端所发名称解析请求的软件。这些服务器提取请求中的名称，在数据库中查找关联的数字标识符，并在响应中将其发送回去。

This technique is generally used in conjunction with database name registration. It is the most complex name resolution method, but it is also the most efficient and the only one that can really work properly on a large, distributed hierarchical name system.

> 这种技术通常与数据库名称注册结合使用。它是最复杂的名称解析方法，但同时也是最高效的，并且是唯一真正能在大型分布式分层名称系统中正常运行的方法。

### Client/Server Name Resolution Functional Elements / 客户端/服务器名称解析的功能要素

Client/server name resolution is the method used for most large, modern name systems. The client/server method of request/reply resolution is similar to how many other protocols function. One thing that is unique about name resolution, however, is that name resolution isn’t often invoked directly by the client. It’s rare, for example, for a human user to say, “Please resolve the following name.” We also certainly wouldn’t want users to need to manually resolve a name to an address each time they wished to contact a device, as this would be cumbersome.

> 客户端/服务器名称解析是大多数大型现代名称系统所采用的方法。这种请求/应答式的客户端/服务器解析方法与许多其他协议的工作方式相似。然而，名称解析有一个独特之处：它通常不是由客户端用户直接调用的。例如，人类用户很少会说“请解析以下名称”。我们当然也不希望用户每次想联系某台设备时，都需要手动将名称解析为地址，因为那会非常繁琐。

Instead, the system is automated by having software accept machine names input by users. The software resolves the name by passing it to a name resolver software component. The resolver acts as the client in the name resolution process. It contacts a name server, which responds to the request. The name resolver and name server constitute the two main functional elements in name resolution.

> 相反，系统通过让软件接收用户输入的机器名称来实现自动化。软件将该名称传递给称为名称解析器（name resolver）的软件组件来进行解析。解析器在名称解析过程中充当客户端的角色。它联系名称服务器，由名称服务器对请求作出响应。名称解析器和名称服务器构成了名称解析中的两个主要功能要素。

> **[Key Concept / 核心概念]** Name resolution is arguably the most important of the main functional elements of a name system, because it is the part of the system that actually converts names into addresses. The two main components of name resolution are name resolvers, which act as clients in the resolution process, and name servers. The three main name resolution methods—table-based, broadcast, and client/server—correspond closely to the table, broadcast, and database methods of name registration.
>
> 名称解析可以说是名称系统主要功能要素中最重要的一个，因为它是系统中实际将名称转换为地址的部分。名称解析的两个主要组件是名称解析器（在解析过程中充当客户端）和名称服务器。三种主要的名称解析方法——基于表、广播和客户端/服务器——与表、广播和数据库这三种名称注册方法密切对应。

In a distributed database for a hierarchical name system, multiple requests may be required, since name servers will contain only information for certain machines and not others. Resolvers follow a special procedure to travel the hierarchy until they find the server that has the information they want. Again, DNS’s name resolution is the best example of this method.

> 在分层名称系统的分布式数据库中，可能需要发送多次请求，因为每个名称服务器只包含部分机器的信息，而不包含其他机器的信息。解析器遵循一套特殊规程遍历层级结构，直到找到拥有所需信息的服务器。同样，DNS 的名称解析就是这种方法的最佳示例。

## Efficiency, Reliability, and Other Name Resolution Considerations / 效率、可靠性及其他名称解析考量

As described in the previous section, the primary function of name resolution is allowing humans to identify devices using names, then converting these names into numbers so that computers can use the numbers instead. This basic task is conceptually quite simple, but it can become quite complex in implementation. The reason for this is the key characteristic that makes name resolution so different from the other tasks performed by a name system: the frequency with which it is done.

> 如上一节所述，名称解析的主要功能是允许人类使用名称来标识设备，然后将这些名称转换为数字，以便计算机转而使用这些数字。这个基本任务在概念上非常简单，但在实现上却可能变得相当复杂。其原因在于一个使名称解析与名称系统所执行的其他任务截然不同的关键特征：它的执行频率。

Name registration is seldom done, but name resolution is done very often. If you consider a large internetwork with thousands of users running various applications, millions of names must be resolved every day. Now, consider something like the Internet, which must process billions of client/server requests and replies daily! Ensuring that such systems work requires that we do more than just implement a resolution process; we must add facilities to ensure that resolution is done as effectively as possible.

> 名称注册很少进行，但名称解析却非常频繁。如果考虑一个拥有数千名运行各种应用程序的用户的大型互联网络，每天必须解析数百万个名称。现在再想想互联网这样规模的系统，它每天必须处理数十亿次客户端/服务器请求和应答！要确保这类系统正常运行，我们不能仅仅实现解析过程；还必须添加各种机制，以确保解析尽可能高效地完成。

### Efficiency Considerations / 效率考量

The first major concern with name resolution is efficiency. Name resolution uses up system resources, especially with resolution techniques that require requests and replies to be sent. This means we want to minimize the number of times resolution is performed, if at all possible. Now, consider that many people will frequently access the same machines over and over again. For example, if you go to a website called www.thisisasite.com for the first time, your system will need to resolve that name. After the home page for that site loads, if you click a link to another page on that site, the page will also be found at that same name: www.thisisasite.com. So, it would be wasteful to need to resolve that name a second time.

> 名称解析面临的第一个主要问题是效率。名称解析会消耗系统资源，尤其是那些需要发送请求和应答的解析技术。这意味着只要有可能，我们就希望尽量减少执行解析的次数。试想一下，许多人经常会反复访问同一台机器。例如，如果你第一次访问名为 `www.thisisasite.com` 的网站，你的系统需要解析该名称。在该网站首页加载完成后，如果你点击链接跳转到该网站的另一个页面，该页面同样位于 `www.thisisasite.com` 这个名称下。因此，如果需要第二次解析该名称，那就太浪费了。

To avoid this, name systems almost always include some sort of caching capability, which allows devices to remember recent name resolutions and retain the mapping from name to address for a period of time. Whenever a name needs to be resolved, the cache is first checked before going through the formal process of resolution. The use of caching eliminates the vast majority of actual name resolution requests that would otherwise be required.

> 为了避免这种情况，名称系统几乎总是包含某种缓存功能，允许设备记住最近的名称解析结果，并在一段时间内保留名称到地址的映射。每当需要解析一个名称时，系统会先检查缓存，然后再执行正式的解析过程。使用缓存可以消除原本所需的绝大多数实际名称解析请求。

The drawbacks of caching are that it requires some system resources of its own and that it adds complexity to the system. One issue is deciding how long to retain data in the cache. If we keep it too short a time, we generate extra unnecessary resolution requests. If we keep it too long, we risk having the mapping become stale if the name assignment for the machine changes. These are issues that a sophisticated name system must handle. A typical solution is to allow each name registration to specify how long information about that name-to-address link may be cached.

> 缓存的缺点在于它本身需要占用一定的系统资源，并且增加了系统的复杂性。其中一个问题是决定数据在缓存中保留多长时间。如果保留时间太短，会产生额外不必要的解析请求。如果保留时间太长，一旦该机器的名称分配发生变化，就面临映射过期的风险。这些都是精密的名称系统必须处理的问题。一种典型的解决方案是允许每条名称注册记录指定该名称到地址的关联信息可以被缓存的时长。

### Reliability Considerations / 可靠性考量

The next main concern after efficiency is name resolution reliability. As I said earlier in this chapter, having a name system isn’t strictly necessary for the computers, but it’s very important for the users, especially on a large network like the Internet.

> 继效率之后的下一个主要问题是名称解析的可靠性。正如我在本章前面所说，对计算机而言，拥有名称系统并非严格必需，但对用户而言却非常重要，尤其是在像互联网这样的大型网络上。

While having a single central place that maintains all information about a name system may make administration simpler, it creates a dangerous single point of failure. If anything happens to the device storing the information, the entire name system fails. Modern name systems employ redundancies to prevent having the entire system rely on any particular device for resolution. A typical approach in a client/server system is to have multiple servers in different locations (or attached to different networks) that can respond to name resolution requests.

> 虽然由单一中心位置维护名称系统的所有信息可能会使管理变得更简单，但这会造成危险的单点故障（single point of failure）。一旦存储这些信息的设备出现任何问题，整个名称系统就会失效。现代名称系统采用冗余机制，以防止整个系统依赖某一台特定设备来进行解析。在客户端/服务器系统中，典型的做法是在不同地点（或连接到不同网络）部署多台服务器，它们都可以响应名称解析请求。

> **[Key Concept / 核心概念]** Since name resolution is the part of a name system that is used most often, it is here that we must pay careful attention to implementation issues. The two most important ones are efficiency and reliability. Efficiency is essential due to the many thousands or millions of resolutions performed every day on a large system. Reliability is a consideration because users of the name system quickly come to rely on it, so we must make sure it is robust.
>
> 由于名称解析是名称系统中使用最频繁的部分，我们必须在这里仔细关注实现问题。其中最重要的两个问题是效率和可靠性。效率之所以至关重要，是因为大型系统每天都要执行成千上万甚至数百万次解析。可靠性也必须加以考量，因为名称系统的用户很快就会对其产生依赖，所以我们必须确保它足够健壮。

### Other Considerations / 其他考量

An optional feature in some name resolution systems is load balancing. When properly implemented, load balancing allows a single name to map to more than one underlying address. This allows requests sent to a particular virtual device to actually be directed to a number of different actual physical devices, spreading the load over multiple machines. A common use of this feature is for very popular websites that are visited often.

> 某些名称解析系统中的一项可选功能是负载均衡（load balancing）。如果实现得当，负载均衡允许单个名称映射到多个底层地址。这使得发送到某个虚拟设备的请求实际上被导向多台不同的物理设备，从而将负载分摊到多台机器上。这一功能的一个常见用途是访问量非常大的热门网站。

Finally, while name resolution is obviously designed to allow names to be mapped to addresses, there are cases where we may wish to go in the other direction: given a numeric address, find the name that goes with it. This process, called reverse resolution, is analogous to having a phone number and trying to find the name of the person or company to which it belongs. Just as we can’t easily find the name matching a phone number using a conventional phone book (we would need to scan every page looking for the number), reverse resolution requires special support on the part of the name system. This is especially true if the name system data is distributed over many servers.

> 最后，虽然名称解析显然是为了将名称映射到地址而设计的，但在某些情况下，我们可能希望反向操作：给定一个数字地址，查找与之对应的名称。这个过程称为反向解析（reverse resolution），类似于手头有一个电话号码，想找出它所属的个人或公司名称。正如我们无法用传统电话簿轻松根据电话号码查出对应姓名（那将需要逐页扫描以寻找该号码）一样，反向解析需要名称系统提供专门的支持。当名称系统的数据分布在多台服务器上时，这一点尤其如此。

# Chapter 51: TCP/IP Name Systems Overview and the Host Table Name System / 第 51 章：TCP/IP 名称系统概述与主机表名称系统

TCP/IP has become sufficiently popular that many people—even those who aren’t geeks—are fairly comfortable working with its numeric identifiers (IP addresses). Even so, it’s a lot easier to work with names than numbers, and it’s certainly easier to remember names. We can consider also that name systems become more important when used on larger networks, and TCP/IP is used to implement the Internet, the world’s largest internetwork. Having a good name system is vital to the operation of the Internet, and thus, has become an important element of TCP/IP as a whole.

> TCP/IP 已经足够普及，以至于很多人——甚至不是技术极客的人——也相当习惯使用它的数字标识符（IP 地址）。即便如此，使用名称仍然比使用数字方便得多，而且无疑更容易记忆。我们还可以看到，名称系统在规模越大的网络上就越重要，而 TCP/IP 正是用于实现全球最大互联网络——Internet 的协议。拥有一个良好的名称系统对 Internet 的运行至关重要，因此它也成为了整个 TCP/IP 的重要组成部分。

In this chapter, I begin the discussion of TCP/IP’s name systems with a look at the history of the use of host names in TCP/IP and the early development of its name systems. I then provide a description of the simple host table name system, the first one used in the protocol suite. I discuss why host tables were replaced by the Domain Name System (DNS) and how, even today, they can be used to complement DNS functions.

> 在本章中，我将首先回顾 TCP/IP 中主机名的使用历史及其名称系统的早期发展，以此开启对 TCP/IP 名称系统的讨论。随后，我会介绍协议族中最早使用的简单主机表名称系统，并探讨为什么主机表最终被域名系统（DNS）所取代，以及时至今日主机表仍如何用于补充 DNS 的功能。

> **[Background Information / 背景信息]** This chapter assumes that you are already familiar with the general concepts and issues of name systems explained in the preceding chapter.
>
> 本章假设你已经熟悉前一章中所解释的有关名称系统的一般概念与问题。

## A Brief History of TCP/IP Host Names and Name Systems / TCP/IP 主机名与名称系统简史

In the previous chapter, I described an interesting paradox: Even though name systems aren’t strictly necessary for the functioning of a networking system, they make using a network so much easier for people that they are considered an essential part of most networks. No better evidence of this can be found than in the history of name system development in TCP/IP.

> 在前一章中，我描述过一个有趣的悖论：尽管从严格意义上讲，名称系统并非网络系统运行所必需，但它让人们使用网络变得非常方便，以至于被视为大多数网络不可或缺的一部分。没有什么比 TCP/IP 名称系统的发展史更能证明这一点了。

### Developing the First Name System: ARPAnet Host Name Lists / 开发第一个名称系统：ARPAnet 主机名列表

The history of name systems in the TCP/IP protocol suite actually goes back well before the Transmission Control Protocol (TCP) and Internet Protocol (IP) were themselves even created. In the late 1960s and early 1970s, when the predecessor of the Internet, called the ARPAnet, was being developed, it used older networking protocols that served the same function that TCP and IP do today.

> TCP/IP 协议族中名称系统的历史，实际上早在传输控制协议（TCP）和网际协议（IP）本身尚未诞生之前就已经开始了。在 20 世纪 60 年代末和 70 年代初，当 Internet 的前身 ARPAnet 正在开发时，它使用的是功能与今天的 TCP 和 IP 相似的更早期的网络协议。

The ARPAnet was very small by today’s standards, containing at first only a few machines, referred to as hosts, just as TCP/IP machines often are called today. The addressing scheme was also very simple, consisting of just the combination of a computer number and a port number for each host. With only a handful of machine names, it was easy to memorize addresses, but as the ARPAnet grew to several dozen machines, this scheme became untenable.

> 按今天的标准来看，ARPAnet 非常小，起初只包含几台机器，这些机器被称为主机（host），就像今天 TCP/IP 中的机器通常被称呼的那样。寻址方案也非常简单，每台主机的地址仅由一个计算机编号和一个端口号组合而成。当只有寥寥几台机器时，记住这些地址还很容易；但随着 ARPAnet 扩展到几十台机器，这种方案就变得难以维持了。

As early as 1971, it was apparent to the engineers designing the ARPAnet that symbolic names were much easier for everyone to work with than numeric addresses. They began to assign simple host names to each of the devices on the network. Each site managed its own host table, which listed the mappings of names to addresses.

> 早在 1971 年，设计 ARPAnet 的工程师就明显意识到，对每个人而言，使用符号名称都比使用数字地址方便得多。他们开始为网络上的每台设备分配简单的主机名。每个站点都自行管理自己的主机表（host table），其中列出了名称到地址的映射。

Naturally, the ARPAnet engineers immediately recognized the dangers of having each site maintain a list of possibly inconsistent host names. Since the internetwork was just a small “club” at this point, they used the Request for Comment (RFC) process itself to document standard host-name-to-address mappings. RFC 226, “Standardization of Host Mnemonics,” is the first RFC I could find showing how host names were assigned. It was published on September 20, 1971.

> 自然，ARPAnet 的工程师们立刻意识到了让每个站点各自维护一份可能不一致的主机名列表所带来的风险。由于当时这个互联网络还只是一个小“俱乐部”，他们便直接利用请求评议（RFC）流程来记录标准的主机名到地址的映射。RFC 226《Standardization of Host Mnemonics》（主机助记符标准化）是我能找到的第一份展示主机名分配方式的 RFC，它发布于 1971 年 9 月 20 日。

This initial name system was about as manual as a system could be. As additions and changes were made to the network, the list of host names was updated in a new RFC, leading to a series of RFCs being published in the 1970s. Each host administrator still maintained his or her own host table, which was updated when a new RFC was published. During this time, the structure of host names was still under discussion, and changes were made to just about every aspect of the name system as new ideas were explored and refined.

> 这个最初的名称系统几乎完全依赖人工操作。随着网络的新增和变更，主机名列表会在新的 RFC 中进行更新，这促使 20 世纪 70 年代发布了一系列相关的 RFC。每台主机的管理员仍然各自维护自己的主机表，并在新 RFC 发布时对其进行更新。在此期间，主机名的结构仍在讨论之中，随着新想法的不断探索和完善，名称系统的几乎每一个方面都在发生改变。

### Storing Host Names in a Host Table File / 将主机名存储在主机表文件中

This early name system worked fine while the ARPAnet was very small, but it presented many problems as the internetwork grew. One problem was that it was extremely slow in responding to network modifications, because additions and changes would be entered into device tables only after a new list was published. Also, even with the centralized list, there were still potential consistency issues, because a site manager might forget to update a file or make a typographical error.

> 在 ARPAnet 规模还非常小的时候，这个早期的名称系统运行良好，但随着互联网络的扩张，它暴露出了许多问题。其中一个问题是它对网络修改的响应极其缓慢，因为只有在新列表发布之后，新增和变更才会被录入设备表中。此外，即使有了集中维护的列表，仍然存在潜在的一致性问题，因为站点管理员可能会忘记更新文件，或者出现拼写错误。

The first improvement was to make the list of host name assignments a standard “master” text file, which was centrally managed and could be downloaded using network protocols like the File Transfer Protocol (FTP). The file was maintained at the Network Information Center (NIC) at Stanford University. The process for defining and using this file was described in RFCs 606 and 608, both entitled “Host Names On-Line,” published in December 1973 and January 1974, respectively. These documents also formally specified the syntax for the TCP/IP host table name system, described later in this chapter.

> 第一项改进是将主机名分配列表制成一个标准的“主”文本文件（master text file），该文件由中心统一管理，并可通过文件传输协议（FTP）等网络协议下载。该文件由斯坦福大学的网络信息中心（NIC）负责维护。RFC 606 和 RFC 608（两者标题均为《Host Names On-Line》，分别发布于 1973 年 12 月和 1974 年 1 月）描述了定义和使用该文件的流程。这两份文档还正式规范了 TCP/IP 主机表名称系统的语法，本章稍后将对此进行介绍。

The use of a centrally managed host table continued through the 1970s. When TCP/IP was developed, the system was maintained, and the mappings were made between host names and 32-bit IP addresses. RFC 810, “DoD Internet Host Table Specification,” shows how host tables were defined for use with IP addresses. It was published in March 1982.

> 集中管理主机表的做法在整个 20 世纪 70 年代得以延续。TCP/IP 开发出来后，这一系统也被保留了下来，映射关系变为了主机名与 32 位 IP 地址之间的对应。发布于 1982 年 3 月的 RFC 810《DoD Internet Host Table Specification》（美国国防部 Internet 主机表规范）展示了如何为配合 IP 地址使用而定义主机表。

### Outgrowing the Host Table Name System and Moving to DNS / 超越主机表名称系统并转向 DNS

The continuing growth of the ARPAnet/Internet made it apparent that the simple host table name system would eventually become unmanageable. With at first dozens, and then hundreds and thousands of new hosts connecting to the internetwork, a single text file maintained in a central location just wasn’t up to the task.

> ARPAnet/Internet 的持续增长让人清楚地看到，简单的主机表名称系统最终将变得无法管理。当接入互联网络的新主机从起初的几十台发展到数百台乃至数千台时，仅靠在中心位置维护单个文本文件已经无法胜任这项任务。

The idea of moving to a hierarchical name system based on the concept of domains was first introduced in September 1981 in RFC 799, “Internet Name Domains.” Considerable discussion and development of this concept occurred in the early 1980s. By 1983, a plan was put in place to migrate from the flat host table name system to the new Domain Name System (DNS). The detailed history of the development of this name system is continued in the overview of DNS in Chapter 52.

> 转向基于“域（domain）”概念的层次化名称系统的想法，最早是在 1981 年 9 月发布的 RFC 799《Internet Name Domains》中提出的。在 20 世纪 80 年代初，人们对这一概念进行了大量讨论和开发。到 1983 年，人们制定了从扁平的主机表名称系统迁移到新的域名系统（DNS）的计划。关于该名称系统发展的详细历史，将在第 52 章的 DNS 概述中继续介绍。

## The TCP/IP Host Table Name System / TCP/IP 主机表名称系统

The pioneers of the modern Internet made the first name system for the TCP/IP suite when they created simple files containing the names and addresses of the machines in the early ARPAnet, as explained in the preceding section. This system was so simple that it originally wasn’t even formally specified as a name system per se. Since the files contained names for network hosts, the process for relating names to addresses was simply called the host name mechanism. Later, these files were called host tables, and for this reason, this technology is commonly called the TCP/IP host table name system.

> 如上一节所述，现代 Internet 的先驱们在早期 ARPAnet 中创建了包含机器名称与地址的简单文件，从而造就了 TCP/IP 协议族的第一个名称系统。这个系统如此简单，以至于它最初本身甚至没有被正式规范为一个名称系统。由于这些文件包含网络主机的名称，将名称与地址关联起来的过程便被简单地称为主机名机制（host name mechanism）。后来，这些文件被称为主机表（host table），因此这项技术通常被称为 TCP/IP 主机表名称系统。

As a system, it is extremely simple, since it consists of nothing more than a text file maintained on each machine on the network. This file is normally called `/etc/hosts` on a UNIX system and `HOSTS` on a Windows system (usually residing in the main Windows directory). The file usually begins with some comment lines and then lists pairs of IP addresses and host names. A very simplified example (using the modern table structure, which is slightly different from the original host table format) is shown in Listing 51-1.

> 作为一个系统，它极其简单，因为它不过是维护在网络上每台机器中的一个文本文件而已。该文件在 UNIX 系统上通常称为 `/etc/hosts`，在 Windows 系统上通常称为 `HOSTS`（一般位于 Windows 主目录下）。文件通常以若干注释行开头，随后列出成对的 IP 地址和主机名。清单 51-1 展示了一个非常简化的示例（采用现代主机表结构，与最初的主机表格式略有不同）。

```text
## Host Database
## This file should contain the addresses and aliases
## for local hosts that share this file.
#
## Each line should take the form:
## <address> <host name>
#
127.0.0.1 localhost
209.68.14.80 www.pcguide.com
216.92.177.143 www.desktopscenes.com
198.175.98.64 ftp.intel.com
```

*Listing 51-1: Example TCP/IP host table*

> 清单 51-1：TCP/IP 主机表示例

The name space and architecture for the host table name system is theoretically flat, with each name being able to take any form, without any real structure. Despite this, for consistency, certain rules were eventually put in place regarding how names should be created, as discussed in Chapter 53. As you will learn later in this chapter, it’s also possible to use host tables to support the implementation of a hierarchical name space, which would mean that the names would need to be created using that name space’s structural rules.

> 主机表名称系统的名称空间和架构在理论上是扁平的，每个名称可以采用任意形式，没有任何真正的结构。尽管如此，为了保持一致性，最终还是制定了一些关于如何创建名称的规则，这将在第 53 章中讨论。正如你将在本章稍后学到的那样，主机表也可以用来支持层次化名称空间的实现，这意味着需要按照该名称空间的结构规则来创建名称。

### Host Table Name Resolution / 主机表名称解析

Name resolution in the host table name system is very simple. Each device reads the host table into memory when it starts up. Users of the system can refer to the names in that host table by using names, instead of a numeric IP addresses, in their invocation of various applications. When the software detects a name has been used in this manner, it refers the name to the internal resolver routine in the device, which looks up the name in the host table in memory and returns its address. There is no need for any transmissions or servers to be contacted; resolution is entirely local.

> 主机表名称系统中的名称解析非常简单。每台设备在启动时都会将主机表读入内存。系统用户在调用各种应用程序时，可以使用该主机表中的名称，而不必使用数字 IP 地址。当软件检测到以这种方式使用了名称时，它会将该名称交给设备内部的解析器例程（internal resolver routine），后者在内存中的主机表里查找该名称并返回其地址。整个过程不需要任何网络传输，也不需要联系任何服务器；解析完全在本地完成。

### Host Table Name Registration / 主机表名称注册

Now, here is the part where I am supposed to say that name registration in the host table name system is simple as well, right? Well, yes and no. From a purely technical standpoint, it certainly is simple. A name is registered on a particular device when the name and corresponding IP address are entered into the device’s host table, and that’s it.

> 那么，现在是不是该轮到我说主机表名称系统中的名称注册也同样简单了？嗯，既是也不是。纯从技术角度来看，它确实很简单：只需将名称及其对应的 IP 地址录入某台设备的主机表中，该名称就算在这台设备上注册好了，仅此而已。

However, name registration is much more complicated from an administrative standpoint, and this is where we find the major weakness of using host tables. Each network device maintains its own host table independent of the others, usually stored as a file on its local hard disk. This is in contrast to database registration systems (see Chapter 50), where the data is centrally stored and managed. This approach to name registration leads to two very important concerns:

> 然而，从管理角度来看，名称注册就要复杂得多，而这正是使用主机表的主要弱点所在。每台网络设备都独立于其他设备维护自己的主机表，通常以文件形式保存在本地硬盘上。这与数据库注册系统（见第 50 章）形成了鲜明对比，后者的数据是集中存储和管理的。这种名称注册方式会引发两个非常重要的问题：

- **Consistency** Since every device has its own host table, how do we ensure that information is consistent throughout all the tables on the different devices?

> **一致性（Consistency）**：既然每台设备都有自己的主机表，我们如何确保不同设备上的所有主机表中的信息保持一致？

- **Modifications** How do we ensure that information about new device mappings and changes to existing ones are propagated to all devices?

> **修改与变更（Modifications）**：我们如何确保新增设备映射以及现有映射的变更能够传播到所有设备？

As explained earlier in this chapter, the original mechanism for name registration was simply hand-editing, with administrators consulting updated published lists of device names. This was a very inefficient method that was prone to error and slow to acknowledge changes to the network. The revised system used a centrally managed master file that was downloaded by all sites on a regular basis. Name registration in this method required that the name/address mapping be submitted to the authority managing the central file, the NIC.

> 如本章前面所述，最初的名称注册机制仅仅是手动编辑，由管理员查阅最新发布的设备名列表来修改。这是一种非常低效的方法，容易出错，且对网络变更的响应十分缓慢。改进后的系统采用了一个集中管理的主文件，由所有站点定期下载。使用这种方法进行名称注册时，需要将名称/地址映射提交给管理中心文件的机构——NIC。

### Weaknesses of the Host Table Name System / 主机表名称系统的弱点

The use of a centralized master file for name registration certainly worked better than using the equivalent of interoffice memos to publish host name lists, but it was practical only in the early days of TCP/IP. As the internetwork grew, more weaknesses of the host table system became apparent:

> 使用集中式主文件进行名称注册，效果肯定比用类似“内部备忘录”的方式发布主机名列表要好，但这仅仅在 TCP/IP 早期才是切实可行的。随着互联网络的不断壮大，主机表系统暴露出了越来越多的弱点：

- **Central Administration Overload** The changes to the central file became more frequent, increasing the administrative load on the individual managing the master file, to the point where changes were being made many times per day. As the Internet continued to grow, it would eventually have become impossible for human beings to enter the changes as fast as they were being submitted.

> **中心管理过载（Central Administration Overload）**：对中心文件的修改变得越来越频繁，增加了主文件管理员的工作负担，以至于每天都要修改很多次。随着 Internet 的持续增长，最终单靠人力录入变更的速度将根本跟不上提交变更的速度。

- **Growth in the Master File Size** Every host needed a line in the master file. When the Internet grew to be thousands and eventually millions of devices, the file size would have become excessive.

> **主文件体积膨胀（Growth in the Master File Size）**：每台主机都需要在主文件中占一行。当 Internet 发展到数千台乃至数百万台设备时，该文件的体积将变得过于庞大。

- **Excessive Bandwidth Use** Since the master file was changing so often, this also meant that all the devices on the network needed to keep downloading this master file repeatedly to stay current. At the same time, the file was also growing in size. Frequent downloads of a big file meant large amounts of network bandwidth were being consumed on something that was, in essence, an overhead activity.

> **过度消耗带宽（Excessive Bandwidth Use）**：由于主文件频繁变化，这意味着网络上的所有设备都需要反复下载该主文件以保持最新。与此同时，文件本身也在不断变大。频繁下载一个大文件意味着大量网络带宽被消耗在本质上属于系统开销的活动上。

- **Flat Name Space Problems** The lack of a hierarchical name space led to conflicts when users chose identical names for their devices, and this further increased the workload on the central administrator. These issues were ameliorated in part by using naming conventions, such as using a prefix with a location before each individual machine name (like the example we saw in Chapter 50), but this was not an ideal solution.

> **扁平名称空间问题（Flat Name Space Problems）**：由于缺乏层次化的名称空间，当不同用户为各自设备选择相同名称时就会发生冲突，这进一步加重了中心管理员的负担。通过使用命名约定（例如在每台机器名称前加上表示位置的前缀，就像我们在第 50 章看到的示例那样），这些问题得以部分缓解，但这并不是一个理想的解决方案。

All of these are reasons why the designers of the Internet eventually moved away from using host tables for the entire Internet to the more capable DNS.

> 以上所有原因，促使 Internet 的设计者们最终放弃在整个 Internet 范围内使用主机表，转而采用功能更强大的 DNS。

> **[Key Concept / 核心概念]** The host table name system was the original mechanism used for implementing names on the early Internet. It consists simply of a set of tables containing mappings between names and addresses maintained on each machine in the internetwork. When a name needs to be resolved, the table is consulted to determine the appropriate address. This system is extremely simple, but not very capable and not well suited to a large global Internet, which is why it was eventually abandoned in favor of DNS.
>
> 主机表名称系统是早期 Internet 上用于实现名称机制的原始方案。它仅由维护在互联网络中每台机器上的一组表组成，表中包含名称与地址之间的映射。需要解析某个名称时，系统会查阅该表以确定对应的地址。该系统极其简单，但能力有限，不太适合规模庞大的全球 Internet，因此最终被弃用，取而代之的是 DNS。

### Use of the Host Table Name System in Modern Networking / 现代网络中对主机表名称系统的使用

Although the host table name system has critical weaknesses, it has not gone away entirely. There are two circumstances in which this technique is still of value, as explained in this section.

> 尽管主机表名称系统存在致命弱点，但它并没有完全消失。正如本节所解释的，在以下两种情况下，这项技术仍然很有价值。

#### Small “Island” Networks / 小型“孤岛”网络

If you are setting up a small local area network (LAN) using TCP/IP, and you don’t need the names of your devices to be accessible by those outside your network, then guess what: You have the equivalent, of sorts, of the early Internet. In that case, the host table system is as applicable to you as it was to the Internet in the 1970s. You can simply set up host tables on each device and manage them manually.

> 如果你正在使用 TCP/IP 搭建一个小型局域网（LAN），而且不需要让网络外部的人访问你设备的名称，那么猜怎么着：你拥有的在某种程度上就相当于早期的 Internet。在这种情况下，主机表系统对你同样适用，就像它在 20 世纪 70 年代对 Internet 一样适用。你只需在每台设备上配置主机表并手动管理即可。

As long as the LAN is small enough that editing these files periodically is not a hassle, this is actually a fast and effective name system, because no exchange of messages is needed for resolution. You can even maintain a master file on one machine and copy it to the others when changes are required using a script, to save time.

> 只要该局域网足够小，定期编辑这些文件不会太麻烦，这实际上就是一个快速且高效的名称系统，因为解析时不需要交换任何报文。为了节省时间，你甚至可以在一台机器上维护一个主文件，并在需要变更时使用脚本将其复制到其他机器上。

#### Local Name Mappings to Supplement DNS / 用于补充 DNS 的本地名称映射

Even though modern systems use DNS for most name resolution, they also usually still support the use of host table files. You can manually enter common name mappings into this file, even for devices that are on the global Internet. Your system can then be set up to consult this list before making use of its assigned DNS server.

> 尽管现代系统在大多数名称解析中都使用 DNS，但它们通常仍支持使用主机表文件。你可以将常用的名称映射手动录入该文件，即使这些设备位于全球 Internet 上也可以。然后可以将你的系统设置为在使用所分配的 DNS 服务器之前，先查阅该列表。

The use of the HOSTS file in conjunction with DNS allows you to manually specify mappings for commonly accessed sites, which may provide a slight performance improvement since there is no need to access a server. Since the HOSTS file doesn’t enforce any particular structure to names, it is naturally quite possible to put DNS-style hierarchical names into the file, as I showed in Listing 51-1. The file is loaded into memory and used to override the normal DNS process for names listed in it.

> 将 HOSTS 文件与 DNS 结合使用，可以让你为常访问的站点手动指定映射；由于无需访问服务器，这可能会带来略微的性能提升。因为 HOSTS 文件并不强制要求名称遵循任何特定结构，所以自然完全可以把 DNS 风格的层次化名称放进该文件中，正如我在清单 51-1 中所展示的那样。该文件会被加载到内存中，并用于覆盖其中所列名称的正常 DNS 解析过程。

Of course, you then subject yourself to all the potential maintenance headaches of manually edited files. You must update these files as host names or addresses are changed in the DNS system. For this reason, this second use of the HOSTS file for Internet sites served by DNS is less popular than the use of the file for local machines.

> 当然，这样做也会让你面临手动编辑文件所带来的各种潜在维护麻烦。当 DNS 系统中的主机名或地址发生变化时，你必须同步更新这些文件。正因如此，将 HOSTS 文件用于由 DNS 服务的 Internet 站点这一第二种用法，不如将其用于本地机器那么流行。

> **[Key Concept / 核心概念]** Even though the host table name system is not the primary mechanism used for TCP/IP naming, it is still used in two circumstances. The first is to implement a basic name system in a small local TCP/IP internetwork. The second is as an adjunct to DNS, where it allows manual mappings to be created that override the DNS process when needed.
>
> 尽管主机表名称系统并非 TCP/IP 命名的主要机制，但它在两种情况下仍然在使用。第一种是在小型本地 TCP/IP 互联网络中实现基本的名称系统。第二种是作为 DNS 的补充，允许创建手动映射，以便在需要时覆盖 DNS 解析过程。

# Chapter 52: Domain Name System (DNS) Overview, Functions, and Characteristics / 第 52 章：域名系统（DNS）概述、功能与特性

The creation of host tables to map computer names to addresses greatly improved the usability of the early Internet and the TCP/IP protocol suite that implemented it. Unfortunately, while the host table name system worked well when the internetwork was small, it did not scale particularly well as the Internet started to grow in size and complexity. The name system had to stay, but the use of host tables had to be dispensed with in favor of a newer, more capable system.

> 创建主机表以将计算机名称映射到地址，极大地提升了早期 Internet 及其实现协议族 TCP/IP 的易用性。不幸的是，虽然主机表名称系统在互联网络规模较小时运行良好，但随着 Internet 开始在规模和复杂度上不断增长，它的扩展性却不尽如人意。名称系统必须保留，但主机表的使用必须被淘汰，取而代之的是一种更新、更强大的系统。

Over the period of several years, many engineers worked to create a system that would meet not just the needs of TCP/IP internetworks of the time, but also those of the future. The new name system was based on a hierarchical division of the network into groups and subgroups, with names reflecting this structure. It was designed to store data in a distributed fashion to facilitate decentralized control and efficient operation, and included flexible and extensible mechanisms for name registration and resolution. This new name system for TCP/IP was called the Domain Name System (DNS).

> 在几年的时间里，许多工程师致力于创建一个不仅能满足当时 TCP/IP 互联网络需求、也能满足未来需求的系统。这个新名称系统基于将网络按层次划分为组和子组的设计，并且名称本身也反映这种结构。它被设计为以分布式方式存储数据，以利于去中心化控制和高效运行，并包含灵活且可扩展的名称注册与解析机制。这个用于 TCP/IP 的新名称系统被称为域名系统（DNS）。

We’ll begin our look at DNS in this introductory chapter. I start by providing an overview of DNS’s development, history, and standards, continuing the history begun in the overall look at TCP/IP name systems. I discuss the design goals and objectives of the creators of DNS, to help you understand better what its designers were trying to do. I then talk about the main components of DNS and the functions it performs, relating these to the basic functions explained in the overview section on name systems.

> 我们将在这一介绍性章节中开始探讨 DNS。首先，我将概述 DNS 的发展、历史与标准，承接前面关于 TCP/IP 名称系统整体概述中的历史部分。接着，我将讨论 DNS 创建者的设计目标与宗旨，帮助你更好地理解其设计者的意图。最后，我将介绍 DNS 的主要组成部分及其执行的功能，并将这些内容与名称系统概述部分中所解释的基本功能联系起来。

## DNS Overview, History, and Standards / DNS 概述、历史与标准

The aversion that most people have to trying to remember numeric identifiers led to the very quick adoption of a name system for devices on the predecessors of what we now call the Internet. In the 1960s and early 1970s, names were given to machines, and these names were maintained in host tables. The TCP/IP host table name system (described in Chapter 51) worked well for a number of years, with a centrally maintained master list used by device administrators to ensure a consistent view of the network.

> 大多数人不喜欢记忆数字标识符，这使得我们今天所说的 Internet 的前身很早就采用了针对设备的名称系统。在 20 世纪 60 年代和 70 年代初，机器被赋予了名称，并维护在主机表中。TCP/IP 主机表名称系统（见第 51 章）在多年里运行良好，由设备管理员使用一份集中维护的主列表来确保对网络的一致视图。

Unfortunately, such a system works well only when the number of devices is small. As the budding Internet grew, numerous weaknesses became apparent in the host table method, as I detailed in Chapter 51. Furthermore, the problems with the system weren’t something that could be easily patched with small changes; the problems were structural, part of the basic idea of host tables as a whole. A completely new approach was needed for how names would be used on the Internet.

> 不幸的是，这样的系统只有在设备数量很少时才运行良好。正如我在第 51 章中详述的那样，随着萌芽中的 Internet 不断发展，主机表方法的诸多弱点逐渐显现。此外，该系统的问题并不是通过小修小补就能轻易解决的；这些问题属于结构性问题，根植于主机表这一基本思路本身。对于如何在 Internet 上使用名称，亟需一种全新的方法。

### Early DNS Development and the Move to Hierarchical Domains / 早期 DNS 发展与向层次化域的演进

The most important paradigm shift made by the TCP/IP engineers was the decision to change the name system from one that used a single, centralized list of names to a more decentralized system. The idea was to create a structured topology where names were organized into domains. This idea was first introduced in RFC 799, “Internet Name Domains,” published in September 1981.

> TCP/IP 工程师们做出的最重要的范式转变，是决定将名称系统从使用单一、集中式名称列表的系统，转变为更加去中心化的系统。其核心思想是创建一个结构化拓扑，将名称组织到各个“域（domain）”中。这一想法最初在 1981 年 9 月发布的 RFC 799《Internet Name Domains》中提出。

RFC 799 actually describes more the mechanics of delivering electronic mail messages between domains than the domains themselves. Interestingly, the standard assumes a flat structure of domains in its discussion, while mentioning the possibility of creating a hierarchical structure instead. It was the decision to go to such a hierarchical name space for domains that led to the creation of DNS in the form in which we know it today.

> 实际上，RFC 799 更多地描述了在域之间投递电子邮件报文的机制，而不是域本身。有趣的是，该标准在讨论中假设域采用扁平结构，同时也提到了改为创建层次化结构的可能性。正是决定对域采用这种层次化的名称空间，才催生了我们今天所熟知的 DNS 形态。

Many RFC documents describing the development of different aspects of DNS were published in the early 1980s. The first real milestone in DNS’s history was probably the publishing, in November 1983, of three initial documents discussing DNS concepts:

> 在 20 世纪 80 年代初，人们发布了很多描述 DNS 各方面发展情况的 RFC 文档。DNS 历史上第一个真正的里程碑，大概是在 1983 年 11 月发布了三份讨论 DNS 概念的初始文档：

- **RFC 881**, “Domain Names Plan and Schedule,” discusses the issues involved in implementing the new DNS and how to migrate from the older host table system.

> **RFC 881**《Domain Names Plan and Schedule》（域名计划与时间表），讨论了实现新 DNS 所涉及的问题，以及如何从旧的主机表系统进行迁移。

- **RFC 882**, “Domain Names: Concepts and Facilities,” describes the concepts and functional elements of DNS in fairly extensive detail. It includes a discussion of the name space, resource records, and how name servers and resolvers work.

> **RFC 882**《Domain Names: Concepts and Facilities》（域名：概念与设施），相当详尽地描述了 DNS 的概念与功能要素，其中包括对名称空间、资源记录，以及名称服务器和解析器如何工作的讨论。

- **RFC 883**, “Domain Names: Implementation Specification,” provides the nitty-gritty details on DNS messaging and operation.

> **RFC 883**《Domain Names: Implementation Specification》（域名：实现规范），提供了有关 DNS 报文与运行的细枝末节的具体细节。

### Standardization of DNS and Initial Defining Standards / DNS 标准化与初始定义标准

The three “Domain Names” RFC documents published in November 1983 were discussed frequently over the months that followed, and the basic DNS mechanism was revised many times. Several subsequent RFCs were published, updating the DNS transition plan and schedule. Finally, in November 1987, agreement on the operation of the system was finalized, and four new RFCs were published that formalized the DNS system for the first time:

> 1983 年 11 月发布的这三份“Domain Names”RFC 文档在随后的几个月里被反复讨论，DNS 的基本机制也经历了多次修订。随后又发布了若干份 RFC，用于更新 DNS 过渡计划和时间表。最终在 1987 年 11 月，各方就系统的运行方式达成一致，并发布了四份新的 RFC，首次正式确立了 DNS 系统：

- **RFC 1032**, “Domain Administrators Guide,” specifies administrative procedures and policies for those running a domain.

> **RFC 1032**《Domain Administrators Guide》（域管理员指南），规定了运营域的人员应遵循的管理流程与策略。

- **RFC 1033**, “Domain Administrators Operations Guide,” provides technical details on how to operate a DNS server, including how to maintain portions of the DNS distributed database of names.

> **RFC 1033**《Domain Administrators Operations Guide》（域管理员操作指南），提供了有关如何运维 DNS 服务器的技术细节，包括如何维护 DNS 分布式名称数据库中的各个部分。

- **RFC 1034**, “Domain Names - Concepts and Facilities,” replaces RFC 882, providing an introduction and conceptual description of DNS.

> **RFC 1034**《Domain Names - Concepts and Facilities》（域名——概念与设施），取代了 RFC 882，提供了 DNS 的入门介绍与概念性描述。

- **RFC 1035**, “Domain Names - Implementation and Specification,” is an update to RFC 883, specifying how DNS works in detail, including resource record definitions, message types, master file format, and resolver and name server implementation details.

> **RFC 1035**《Domain Names - Implementation and Specification》（域名——实现与规范），是 RFC 883 的更新版本，详细规定了 DNS 的工作原理，包括资源记录定义、报文类型、主文件格式，以及解析器和名称服务器的实现细节。

These last two documents, RFCs 1034 and 1035, are considered the definitive original specification for the operation of DNS. While they are now many years old, they still provide the essential description of how DNS works.

> 最后这两份文档——RFC 1034 和 RFC 1035——被视为 DNS 运行的权威原始规范。尽管它们如今已有多年历史，但仍然提供了有关 DNS 工作原理的核心描述。

As the Internet has grown to include thousands and then millions of sites, the importance of DNS has grown as well. Today, most people use DNS almost every time they use TCP/IP to access the Internet. It has gone from an alternative form of addressing for applications to one that is preferred by most users. It is also an important building block of the more complete application layer addressing scheme developed for TCP/IP: Uniform Resource Identifiers (URIs) (described in Chapter 70).

> 随着 Internet 发展到包含数千乃至数百万个站点，DNS 的重要性也随之增长。如今，大多数人在几乎每次使用 TCP/IP 访问 Internet 时都会用到 DNS。它已经从应用的一种替代寻址方式，演变为绝大多数用户的首选方式。同时，它也是为 TCP/IP 开发的更完整的应用层寻址方案——统一资源标识符（URI，见第 70 章）——的重要基石。

The hierarchical nature of the DNS name space has allowed the Internet to grow by making the assignment and mapping of names manageable. The authority structure (which defines who is in charge of parts of the name space) is also hierarchical, giving local administrators control over the names of devices they manage, while ensuring name consistency across the hierarchy as a whole. The distribution of data using many name servers and a standardized resolution technique following a standard message protocol provides efficiency and reliability. These concepts will become clearer as we explore DNS more completely in later sections of this chapter.

> DNS 名称空间的层次化特性使得名称的分配和映射变得易于管理，从而支撑了 Internet 的成长。授权结构（定义了由谁负责名称空间的各个部分）同样是层次化的，这让本地管理员能够控制所管辖设备的名称，同时又保证了整个层次结构中的名称一致性。通过众多名称服务器分发数据，并采用遵循标准报文协议的标准化解析技术，DNS 兼顾了效率与可靠性。随着我们在本章后续小节中更全面地探索 DNS，这些概念将会变得愈发清晰。

### DNS Evolution and Important Additional Standards / DNS 演进与重要的附加标准

TCP/IP and the Internet have both changed a lot since 1987, of course, and DNS has also had to change. Many RFCs have been written since the base documents were published in the late 1980s, most of which further clarify the operation of DNS, expand on its capabilities, or define new features for it. You can find all of these by searching for “domain” or “DNS” in a list of RFCs. There are dozens of these. The following are a few of the more interesting ones:

> 当然，自 1987 年以来，TCP/IP 和 Internet 都发生了巨大变化，DNS 也必须随之演进。自 20 世纪 80 年代末基础文档发布以来，人们编写了许多 RFC，其中大多数都进一步阐明了 DNS 的运行方式、扩展了其能力或为其定义了新特性。你可以通过在 RFC 列表中搜索“domain”或“DNS”找到所有这些文档，数量多达数十份。以下列举其中几份比较值得关注的：

- **RFC 1183**, “New DNS RR Definitions,” defines several new experimental resource record types. Other subsequent RFCs have also defined new resource records.

> **RFC 1183**《New DNS RR Definitions》（新的 DNS 资源记录定义），定义了几种新的实验性资源记录类型。后续的其他 RFC 也定义了新的资源记录。

- **RFC 1794**, “DNS Support for Load Balancing,” discusses load balancing for greater performance in DNS servers.

> **RFC 1794**《DNS Support for Load Balancing》（DNS 对负载均衡的支持），讨论了如何通过负载均衡提升 DNS 服务器的性能。

- **RFC 1995**, “Incremental Zone Transfer in DNS,” specifies a new feature that allows only part of a zone to be transferred to a secondary name server for efficiency.

> **RFC 1995**《Incremental Zone Transfer in DNS》（DNS 中的增量区域传送），规定了一项新特性，为了提高效率，允许仅将区域（zone）的一部分传送到辅助名称服务器。

- **RFC 1996**, “A Mechanism for Prompt Notification of Zone Changes (DNS NOTIFY),” adds a new message type to DNS to allow primary (authoritative) DNS servers to tell secondary servers that information has changed in the main database.

> **RFC 1996**《A Mechanism for Prompt Notification of Zone Changes (DNS NOTIFY)》（区域变更即时通知机制），向 DNS 添加了一种新的报文类型，允许主（权威）DNS 服务器通知辅助服务器主数据库中的信息已发生变更。

- **RFC 2136**, “Dynamic Updates in the Domain Name System (DNS UPDATE),” describes a technique for dynamically making resource record changes in the DNS database (also called Dynamic DNS).

> **RFC 2136**《Dynamic Updates in the Domain Name System (DNS UPDATE)》（域名系统中的动态更新），描述了一种在 DNS 数据库中动态修改资源记录的技术（也称为动态 DNS）。

- **RFC 2181**, “Clarifications to the DNS Specification,” discusses several issues with the main DNS standards as defined in RFCs 1034 and 1035 and how to address them.

> **RFC 2181**《Clarifications to the DNS Specification》（对 DNS 规范的澄清），讨论了 RFC 1034 和 RFC 1035 所定义的主要 DNS 标准中存在的若干问题及解决方法。

- **RFC 2308**, “Negative Caching of DNS Queries (DNS NCACHE),” specifies the operation of negative caching, a feature that allows a server to maintain information about names that do not exist more efficiently.

> **RFC 2308**《Negative Caching of DNS Queries (DNS NCACHE)》（DNS 查询的否定缓存），规定了否定缓存的运行方式，该特性使服务器能够更高效地维护有关不存在名称的信息。

### DNS Adaptation for Internet Protocol Version 6 / DNS 对 Internet 协议第 6 版（IPv6）的适配

Version 6 of the Internet Protocol (IPv6, covered in Part II-4) was developed starting in the mid-1990s and brought with it the need to make changes and enhancements to the operation of DNS. (Even though DNS operates at the higher layers, it deals intimately with addresses, and addresses have changed in IPv6, as discussed in Chapter 25.) The modifications required to allow DNS to support IPv6 were first defined in RFC 1886, “IPv6 DNS Extensions,” which was part of a group of RFCs that laid out the fundamentals of IPv6. Several subsequent standards have been published since that time; these are discussed in the section on IPv6 DNS near the end of Chapter 57.

> Internet 协议第 6 版（IPv6，见第 II-4 部分）自 20 世纪 90 年代中期开始开发，并带来了对 DNS 运行进行修改和增强的需求。（尽管 DNS 运行在较高层，但它与地址紧密相关，而 IPv6 中的地址已经发生了变化，详见第 25 章。）使 DNS 支持 IPv6 所需的修改最初定义在 RFC 1886《IPv6 DNS Extensions》（IPv6 DNS 扩展）中，它是奠定 IPv6 基础的一组 RFC 之一。此后又发布了若干后续标准，这些标准将在第 57 章末尾有关 IPv6 DNS 的小节中讨论。

The rest of this chapter provides a more complete overview of DNS and its development, by discussing the design goals of its creators and the protocol’s key characteristics.

> 本章的其余部分将通过讨论其创建者的设计目标以及该协议的关键特性，为 DNS 及其发展提供更完整的概述。

## DNS Design Goals, Objectives, and Assumptions / DNS 的设计目标、宗旨与假设

As we just saw, the elapsed time from the first RFC discussing TCP/IP domain names to the publishing of the official standards describing the operation of DNS was more than six years. This is a very long time for the development of a system, but it isn’t surprising. A lot of thought had to go into the creation of DNS, to be certain that it would meet all of the many demands that would be placed on it.

> 正如我们刚才看到的，从第一份讨论 TCP/IP 域名的 RFC 到描述 DNS 运行的正式标准发布，历时超过六年。对于一个系统的开发来说，这是一段很长的时间，但并不令人意外。创建 DNS 必须经过深思熟虑，以确保它能够满足人们对其提出的各种要求。

The first problem was that the creators of DNS needed to worry about both how to define the new system and how to migrate from the old one. Considerable time was spent figuring out how all the existing hosts would be moved over to the new DNS name space and how the new protocols for exchanging DNS information would be implemented on them.

> 第一个问题是，DNS 的创建者既需要考虑如何定义新系统，也需要考虑如何从旧系统迁移过来。他们花费了大量时间研究如何将所有现有主机迁移到新的 DNS 名称空间，以及如何在这些主机上实现用于交换 DNS 信息的新协议。

The creators of DNS knew they were making the new system because the old one didn’t scale very well. They also knew that if migration was a difficult problem with the small number of hosts in existence at that time, it would be much more difficult if they needed to go to another new system in the future. This made the key challenge in DNS to create a system that would meet the needs of the Internet not just the day it was introduced, or the following year, but even ten years or more down the road.

> DNS 的创建者知道，他们之所以要打造新系统，是因为旧系统的扩展性不佳。他们还清楚，如果在当时主机数量还不多的时候迁移就已经是一个难题，那么将来若需要再切换到另一个新系统就会困难得多。这使得 DNS 面临的关键挑战是：创建一个不仅能满足引入当天或次年 Internet 需求，而且能满足未来十年甚至更长时间需求的系统。

### DNS Design Goals and Objectives / DNS 设计目标与宗旨

Back in the 1980s, no one had any idea how the Internet would grow as it has in the last decade. That DNS still works as well as it does is a testament to the skill of its designers. Much of this success is due to the early groundwork put into the design of the system. DNS engineers documented some of what they considered to be the main design goals in creating it, which can help us understand not just what DNS does, but also why. These design goals and objectives are as follows:

> 回到 20 世纪 80 年代，没有人能料到 Internet 会像过去十年那样蓬勃发展。DNS 至今依然运转得如此出色，正是其设计者高超技艺的证明。这一成功很大程度上归功于早期在系统设计上打下的坚实基础。DNS 工程师们记录了他们在创建该系统时认为的一些主要设计目标，这不仅有助于我们理解 DNS 做了什么，也能帮助我们理解它为什么这样做。这些设计目标与宗旨如下：

- **Creation of a Global, Scalable, Consistent Name Space** The name space needed to be capable of spanning a large, global internetwork containing millions of machines. It was necessary that it provide a consistent and predictable method for naming devices and resources, so they could be easily found. It was also, obviously, essential that name duplication be avoided, even when conflicts could potentially be between devices on different continents.

> **创建全球化、可扩展且一致的名称空间（Creation of a Global, Scalable, Consistent Name Space）**：名称空间需要能够跨越包含数百万台机器的大型全球互联网络。它必须提供一种一致且可预测的方式来命名设备和资源，以便于查找。显然，还必须避免名称重复，即使潜在冲突可能发生在位于不同大洲的设备之间。

- **Local Control over Local Resources** Administrators of networks and small internetworks on the Internet as a whole needed to be able to have control over the naming of their own devices. It would not be acceptable to need to go through a central authority for naming every single object, nor would it be acceptable for every administrator to need to know the names of everyone else’s networks and machines.

> **对本地资源的本地控制（Local Control over Local Resources）**：整个 Internet 中各个网络和小型互联网络的管理员需要能够控制自己设备的命名。为每一个单独的对象命名都必须经过中心机构，这是不可接受的；要求每个管理员都知道其他所有人的网络和机器的名称，同样是不可接受的。

- **Distributed Design to Avoid Bottlenecks** The designers of DNS knew that they would need to abandon the idea of a centralized database in favor of a distributed approach to data storage, to avoid the bottlenecks that would result in using DNS with many devices.

> **采用分布式设计以避免瓶颈（Distributed Design to Avoid Bottlenecks）**：DNS 的设计者知道，他们需要摒弃集中式数据库的想法，转而采用分布式的数据存储方式，以避免在大量设备使用 DNS 时产生瓶颈。

- **Application Universality** The system needed to be general enough that it would support a wide variety of applications. For example, it needed to support host identification, mail delivery, and other functions.

> **应用通用性（Application Universality）**：该系统需要足够通用，以支持各种各样的应用。例如，它需要支持主机标识、邮件投递以及其他功能。

- **Multiple Underlying Protocol Support** DNS needed to be inherently able to support different underlying protocols. Many people don’t realize, for example, that DNS can support not just IP addresses, but other types of addresses, simply because IP is so dominant in networking today.

> **支持多种底层协议（Multiple Underlying Protocol Support）**：DNS 需要在本质上能够支持不同的底层协议。例如，很多人并没有意识到，DNS 不仅可以支持 IP 地址，还可以支持其他类型的地址，只是因为 IP 在当今网络中占据了绝对主导地位。

- **Hardware Universality** Both large and small computers needed to be able to use the system.

> **硬件通用性（Hardware Universality）**：无论是大型计算机还是小型计算机，都需要能够使用该系统。

Keep these objectives in mind as you learn more about DNS, and they will help you understand better why certain design attributes were chosen. For example, if we consider the first two objectives listed, they seem almost contradictory: How can we have a global name space with unique names if individual administrators were able to assign local names? As you will see, this is where the power of the DNS hierarchical name space shines through.

> 在进一步学习 DNS 的过程中，请牢记这些目标，它们将帮助你更好地理解为什么选择了某些设计属性。例如，如果我们看上面列出的前两个目标，它们似乎几乎是相互矛盾的：如果各个管理员可以自行分配本地名称，我们又怎能拥有一个名称唯一的全球名称空间呢？正如你将会看到的，这正是 DNS 层次化名称空间大显身手的地方。

### DNS Design Assumptions / DNS 设计假设

The design goals tell us what DNS’s creators wanted to make sure the new system addressed. In addition, the engineers that worked on the protocol’s implementation details needed to make decisions based on certain assumptions of how it would be used:

> 设计目标告诉我们 DNS 创建者希望确保新系统解决哪些问题。此外，负责协议实现细节的工程师们还需要基于对该系统使用方式的某些假设来做出决策：

- **Rapidly Growing Database Size** By the mid-1980s, it was obvious that the DNS database of names would start out rather small but would grow quickly. The system needed to be capable of handling this rapid growth.

> **数据库规模快速增长（Rapidly Growing Database Size）**：到 20 世纪 80 年代中期，很明显 DNS 名称数据库起步时会相当小，但会迅速增长。系统需要能够应对这种快速增长。

- **Variable Data Modification Rate** Most of the data in the name database would change only infrequently, but some data would change more often than that. This meant flexibility would be required in how data changes were handled and how information about those changes was communicated.

> **数据修改频率不一（Variable Data Modification Rate）**：名称数据库中的大多数数据很少变更，但部分数据会变更得更加频繁。这意味着在处理数据变更以及传递变更信息的方式上需要具备灵活性。

- **Delegatable Organizational Responsibility** Responsibility for portions of the name database would be delegated primarily on the basis of organizational boundaries. Many organizations would also run their own hardware and software to implement portions of the overall system.

> **可委派的组织责任（Delegatable Organizational Responsibility）**：名称数据库各个部分的责任将主要依据组织边界进行委派。许多组织还将运行自己的硬件和软件来实现整个系统中的相应部分。

- **Relative Importance of Name Information Access** It was assumed that the most important thing about DNS was providing reliable name resolution, so the system was created so that it was always possible for a user to access a name and determine its address. A key decision in creating the system was deciding that even if the information were slightly out of date, it was better than no information at all. If a name server were unable to provide the latest data to fill a request, it would return the best information it had available.

> **名称信息访问的相对重要性（Relative Importance of Name Information Access）**：设计假设认为 DNS 最重要的任务是提供可靠的名称解析，因此该系统被构建为让用户总是能够访问名称并确定其地址。创建系统时的一个关键决策是：即使信息略有过时，也比完全没有信息要好。如果某台名称服务器无法提供最新数据来满足请求，它将返回手头所能提供的最佳信息。

- **Handling of Requests for Missing Information** Since the name data was to be distributed, a particular name server might not have the information requested by a user. In this case, the name server should not just say, “I don’t know.” It should provide a referral to a more likely source of the information or take care of finding the data by issuing its own requests. This led to the creation of the several DNS name resolution techniques: local, iterative, and recursive.

> **缺失信息请求的处理（Handling of Requests for Missing Information）**：由于名称数据是分布式存储的，某台特定的名称服务器可能并不拥有用户所请求的信息。在这种情况下，名称服务器不应仅仅回答“我不知道”，而应当提供指向更可能拥有该信息的来源的引荐（referral），或者通过自己发起请求来负责查找数据。这促成了几种 DNS 名称解析技术的诞生：本地解析（local）、迭代解析（iterative）和递归解析（recursive）。

- **Use of Caching for Performance** From the start, it was assumed that DNS would make extensive use of caching to avoid unnecessary queries to servers containing parts of the distributed name database.

> **使用缓存提升性能（Use of Caching for Performance）**：从一开始，设计者就假设 DNS 会广泛使用缓存，以避免向存有分布式名称数据库各部分的服务器发送不必要的查询。

Arguably, a lot more assumptions were made in creating this system, as is the case in the development of every system. For example, DNS needed to make assumptions about how exactly data would be stored, the transport mechanism for sending messages, the role of administrators, and so on. You’ll learn more about these as we go through our look at the system.

> 可以说，在创建这一系统的过程中还做出了许多其他假设，每个系统的开发都是如此。例如，DNS 需要对数据的具体存储方式、发送报文的传输机制、管理员的角色等做出假设。随着我们对该系统的深入学习，你将了解更多相关内容。

## DNS Components and General Functions / DNS 组件与一般功能

To meet the many objectives set for it by its designers, DNS requires a great deal of functionality. It is a true name system with the emphasis on system, and as such, is considerably more complex than the host table name system used earlier in TCP/IP. In Chapter 50, I divided the many tasks of a full-featured name system into three categories. DNS includes functions in all of these categories, and so using these categories is a good way to take a high-level look at the way DNS works (see Figure 52-1).

> 为了实现设计者为其设定的诸多目标，DNS 需要大量的功能。它是一个真正意义上的名称“系统”（重点在于“系统”二字），因此比 TCP/IP 早期使用的主机表名称系统复杂得多。在第 50 章中，我将一个全功能名称系统的众多任务划分为三个类别。DNS 涵盖了所有这三个类别中的功能，因此使用这些类别是从宏观角度了解 DNS 工作方式的好方法（见图 52-1）。

![Figure 52-1: DNS Functions / 图 52-1：DNS 功能](images/fig_52_1.png)

*Figure 52-1: DNS functions. DNS consists of three main functional categories: name space, name registration, and name servers/resolution. Each of these consists of a number of specific tasks and responsibilities.*

> 图 52-1：DNS 功能。DNS 由三个主要功能类别组成：名称空间、名称注册以及名称服务器/解析。每个类别都包含若干具体的任务与职责。

### DNS Name Space / DNS 名称空间

DNS uses a hierarchical name space consisting of a single, complex, multiple-level structure into which all names in the system fit. The name space is organized starting from a single root into which containers (called domains) are placed. Each can contain either individual device names or more specific subcontainers. The overall structure is somewhat analogous to how a directory system on a computer organizes files from general to specific, using an arbitrary structure that can be optimized to various needs. A specific syntax is used to define valid names, and special terminology is used to describe parts of the structure and identify domain names, from the root down to the device level.

> DNS 使用层次化的名称空间，该名称空间由一个单一、复杂的多级结构组成，系统中的所有名称都归入其中。名称空间从单一的根（root）开始组织，根下放置被称为“域（domain）”的容器。每个容器既可以包含单个设备名称，也可以包含更具体的子容器。整体结构在某种程度上类似于计算机上的目录系统从泛到专组织文件的方式，采用可根据各种需求进行优化的任意结构。DNS 使用特定的语法来定义有效名称，并使用专门的术语来描述该结构的各个部分，以及从根向下直至设备级别的域名标识。

### Name Registration (Including Administration and Authorities) / 名称注册（含管理与授权机构）

DNS name registration is used to enter individual names into the DNS distributed database. DNS uses a hierarchical arrangement of authorities that complements the hierarchical name space. A centralized authority determines the overall shape and structure of the name space and handles registration of names at the highest level. Authority is then delegated to different organizations to manage various parts of the name space. A set of universal policies controls the registration process and deals with problems and conflicts.

> DNS 名称注册用于将单个名称录入 DNS 分布式数据库。DNS 采用与层次化名称空间相配套的层次化授权机构安排。由一个中心机构确定名称空间的整体形态和结构，并负责最高级别的名称注册。随后，权限会被委派给不同的组织来管理名称空间的各个部分。一套通用的策略负责控制注册流程，并处理相关的问题与冲突。

### Name Resolution / 名称解析

DNS uses a powerful, distributed, client/server name resolution mechanism. This is probably the area where the most attention needed to be put into the design of DNS, to ensure that it could scale to handle millions and eventually billions of name resolution requests each day.

> DNS 使用一种强大的分布式客户端/服务器名称解析机制。这或许是在 DNS 设计中需要投入最多精力的领域，以确保其能够扩展到每天处理数百万乃至数十亿次名称解析请求。

The name resolution process is implemented using two basic software elements that play the role of server and client: name servers and name resolvers.

> 名称解析过程通过两个分别扮演服务器和客户端角色的基本软件元素来实现：名称服务器（name server）和名称解析器（name resolver）。

DNS name servers are special programs running on hardware servers that are the heart of DNS. Servers are maintained by organizations that have administrative control over part of the DNS name space. They contain resource records that describe names, addresses, and other characteristics of those portions of the name space. As such, the servers themselves are arranged into a hierarchy analogous to that of the name space, although not identical in structure.

> DNS 名称服务器是运行在硬件服务器上的专用程序，构成了 DNS 的核心。这些服务器由对 DNS 名称空间某一部分拥有管理控制权的组织负责维护。它们包含资源记录（resource record），用于描述相应名称空间部分的名称、地址及其他特征。因此，服务器本身也被排列成类似于名称空间的层次结构，尽管在具体结构上并不完全相同。

The main job of name servers is to receive requests for name resolution and respond with either the data requested from the database or with the name of another name server that will lead to the requested information. Name servers are also responsible for data caching and other administrative tasks to ensure efficient operation of the system as a whole.

> 名称服务器的主要工作是接收名称解析请求，并返回数据库中请求的数据，或者返回能够引导至所请求信息的另一台名称服务器的名称。名称服务器还负责数据缓存及其他管理任务，以确保整个系统的高效运行。

Name resolvers are the usual clients in the name resolution process. When a user makes reference to a name in a networking application, the name is passed to the resolver, which issues a request to a name server. Depending on the configuration, more than one request may be needed, and several different resolution processes may be combined to find the needed information. Resolvers also may employ caching or implement other features.

> 名称解析器通常是名称解析过程中的客户端。当用户在网络应用程序中引用某个名称时，该名称会被传递给解析器，由解析器向名称服务器发出请求。根据配置的不同，可能需要不止一次请求，并且可能会结合使用几种不同的解析过程来查找所需信息。解析器也可能采用缓存或实现其他特性。

> **[Note / 注意]** The division between resolvers and servers is based on roles. As you’ll see when we look at name resolution, name servers may also function as clients in certain exchanges of data. See Chapter 56 for an explanation of this apparent paradox.
>
> 解析器与服务器之间的划分是基于角色的。正如我们在探讨名称解析时将看到的，在某些数据交换中，名称服务器也可能充当客户端。关于这一看似悖论的现象，请参阅第 56 章的解释。

If this seems a lot like the classic description of a name system that I gave in Chapter 50, that’s not a coincidence. DNS is considered the name system against which most others are usually compared. If you understand these high-level descriptions, then you already know the basics of how DNS works. The next three chapters delve into each of these three functional areas in more detail and will help you really learn how DNS does its thing.

> 如果这看起来很像我在第 50 章中给出的名称系统经典描述，那并非巧合。DNS 被视为大多数其他名称系统通常与之对比的标杆。如果你理解了这些高层次的描述，那么你就已经掌握了 DNS 工作原理的基础。接下来的三章将更详细地深入探讨这三个功能领域中的每一个，帮助你真正学会 DNS 是如何运作的。

> **[Key Concept / 核心概念]** As a complete name system, DNS provides numerous capabilities that implement each of the three basic name system functions. The DNS name space is hierarchical and is organized using a multilevel structure with particular naming rules. The DNS name registration system is based on the idea of a hierarchy of domains and registration authorities responsible for them. DNS name resolution is similarly hierarchical, and it is designed around interaction between name resolver and name server software components that consult databases of DNS resource records and communicate using a special messaging protocol to answer client queries.
>
> 作为一个完整的名称系统，DNS 提供了大量功能来实现名称系统的每一项基本职责。DNS 名称空间是层次化的，采用具有特定命名规则的多级结构进行组织。DNS 名称注册系统基于域及其负责注册机构的层次结构理念。DNS 名称解析同样是层次化的，围绕名称解析器与名称服务器这两个软件组件之间的交互而设计；它们查阅 DNS 资源记录数据库，并使用专用报文协议进行通信以响应客户端查询。

# Chapter 53: DNS Name Space, Architecture, and Terminology / 第 53 章：DNS 命名空间、架构与术语

The name space is the most fundamental part of any name system, since it is what defines the ways that the names themselves are created. The name space tells us what form names may take and provides the rules for how they are created. Most important, it specifies the architecture of the names—the internal structure of names themselves. This, in turn, has a critical influence on how name registration and resolution work, making an examination of name space and architecture issues the obvious place to start in learning the details of the Domain Name System (DNS).

> 命名空间（name space）是任何名称系统中最基础的部分，因为它定义了名称本身的创建方式。命名空间规定了名称可以采用何种形式，并提供了创建名称的规则。最重要的是，它指明了名称的架构——即名称本身的内部结构。这反过来又对名称注册和名称解析的工作方式产生决定性影响，因此研究命名空间与架构问题是深入学习域名系统（Domain Name System，DNS）细节的必然起点。

In this chapter, I describe the concepts behind the DNS name space and its structure. I begin with an overview of the DNS name space and description of the hierarchical architecture it uses. I then explain the terminology often used to refer to parts of the name space. Next, I provide a formal description of DNS labels and the official and unofficial rules for creating domain names. I conclude with a description of domain name specifications, and I explain the concept of qualification and how fully qualified and partially qualified names differ.

> 在本章中，我将介绍 DNS 命名空间及其结构背后的概念。首先概述 DNS 命名空间并说明其所采用的层次架构；接着解释常用于指代命名空间各个部分的术语；随后正式描述 DNS 标签（label）以及创建域名的官方与非官方规则；最后说明域名的表示规范，并解释“限定（qualification）”的概念以及完全限定域名与部分限定域名之间的区别。

## DNS Domains and the DNS Hierarchical Name Architecture / DNS 域与 DNS 层次化名称架构

The most important element of a name system’s name space is its name architecture, which describes how names are constructed and interpreted. The architecture of DNS is, unsurprisingly, based on the concept of an abstraction called a domain. This is obviously a good place to start in explaining how DNS works.

> 名称系统的命名空间中最重要的要素是其名称架构（name architecture），它描述了名称是如何构建和解释的。不出所料，DNS 的架构基于一种称为“域（domain）”的抽象概念。这显然是解释 DNS 工作原理的绝佳切入点。

### The Essential Concept in the DNS Name Space: Domains / DNS 命名空间的核心概念：域

Dictionary definitions of the word *domain* generally convey the notion of a sphere of influence or an area of control or rulership. An essential concept is that in various contexts, control or authority can be exerted at many different levels. One sphere of influence may contain smaller ones, which can, in turn, contain still smaller ones. This means that such domains are naturally arranged in a hierarchy.

> 词典中对 *domain*（域）一词的定义通常传达出“势力范围”或“控制/管辖区域”的含义。一个核心概念是：在各种语境下，控制权或管辖权可以在许多不同层级上施加。一个势力范围可以包含更小的范围，而这些更小的范围又可以包含更小的范围。这意味着此类域自然地排列成一种层次结构（hierarchy）。

As an example, consider geopolitical domains. We have no centralized “world government” on earth, but we do have the United Nations, which deals with worldwide issues. At the next level down, we have individual countries. Some of these countries have divisions such as states and provinces. Still lower levels have counties, municipalities, neighborhoods, and individual residences or businesses. The “domains” are inherently hierarchical in organization.

> 以地缘政治域为例。地球上并没有一个集中的“世界政府”，但我们有负责处理全球性事务的联合国。再往下一层是各个主权国家。其中一些国家又划分为州、省等行政区。更低的层级则包括县（郡）、市、社区以及单个住宅或企业。这些“域”在组织结构上天然就是层次化的。

DNS uses the word *domain* in a manner very similar to this, and it employs a hierarchical structure that works in much the same way as the geopolitical example. In DNS, a domain is defined as either a single object or a set of objects that have been collected together based on some type of commonality. Usually, in DNS, that commonality is that they are all administered by the same organization or authority, which makes the name hierarchy tightly linked to the notion of the DNS hierarchical authority structure (see Chapter 54).

> DNS 对 *domain*（域）一词的使用方式与此非常相似，它采用的层次结构在运作方式上也与上述地缘政治的例子如出一辙。在 DNS 中，域被定义为基于某种共同特征而归集在一起的单个对象或一组对象。通常在 DNS 中，这种共同特征是指它们都由同一个组织或管理机构负责管理，这使得名称层次结构与 DNS 的层次化授权结构概念紧密相连（参见第 54 章）。

> **[Note / 注意]** The term *domain* is also used in other contexts in the world of networking. The most notable example of this is in Microsoft networking, where *domain* is also used to represent the notion of a collection of objects under common authority. However, the two types of domains are completely different and not related beyond this conceptual level.
>
> *domain*（域）这一术语在网络世界的其他语境中也有使用。最显著的例子是微软网络（Microsoft networking），其中 *domain* 同样用于表示受共同管理机构管辖的对象集合。不过，这两种域完全不同，除了这一概念层面之外并无任何关联。

### The DNS Hierarchical Tree Structure of Names / DNS 名称的层次化树状结构

We could construct a tree diagram with the United Nations on top, with lines pointing to each of the countries in the world. Then, within the United States, we could draw lines to each of the states. Within each state, we could draw lines to each county, and so on. The result would be something that looks like an upside-down tree, as illustrated in Figure 53-1. This is called a *tree structure*.

> 我们可以绘制一张树状图：把联合国放在最顶部，用线条指向世界上的每一个国家；然后，在美国下面画线指向各个州；在每个州下面画线指向各个县，依此类推。最终得到的结果看起来像一棵倒置的树，如图 53-1 所示。这称为*树状结构*（tree structure）。

Tree structures are common in computing and networking. For example, trees are a type of topology used to connect networks into a local area network. For understanding DNS, the best example of a tree structure is the directory tree used to store files on a computer’s hard disk. The root directory is at the top of the structure and may contain named files and/or named directories. Each directory can itself contain individual files or subdirectories, which can, in turn, contain their own subdirectories, and so on. The domain name structure in DNS is conceptually arranged in the same way, but instead of dealing with files, DNS deals with named objects, usually devices like Internet Protocol (IP) hosts.

> 树状结构在计算和网络领域十分常见。例如，树形拓扑就是用于将网络互连成局域网的一种拓扑类型。为了理解 DNS，树状结构的最佳类比是计算机硬盘上用于存储文件的目录树。根目录位于结构的顶部，可以包含具名文件和/或具名目录。每个目录本身又可以包含单个文件或子目录，而子目录还可以继续包含自己的子目录，如此往复。DNS 中的域名结构在概念上采用同样的排列方式，只不过 DNS 处理的不是文件，而是具名对象，通常是像互联网协议（IP）主机这样的设备。

![Figure 53-1: Example of a global hierarchical domain architecture / 图 53-1：全球层次化域架构示例](images/fig_53_1.png)

*Figure 53-1: Example of a global hierarchical domain architecture* This diagram shows an example of hierarchical architecture, based on political divisions. The United Nations is an umbrella organization representing (to one extent or another) all of the world’s nations. It is the root of the tree; underneath it we find individual nations. Each nation then is further subdivided in a manner it chooses. For example, Canada has provinces and territories, and the United States has individual states. These can be further subdivided in any number of ways.

> 图 53-1：全球层次化域架构示例。此图展示了一个基于政治区划的层次化架构示例。联合国是一个在某种程度上代表世界各国的伞状组织，它位于树根位置；其下是各个独立国家。每个国家随后按其自身选择的方式进一步细分。例如，加拿大分为省和地区，美国分为各个州。这些区域还可以按任意多种方式继续细分。

The highest level is still the root of the tree. It contains a number of domains, each of which can contain individual objects (names) and/or lower-level domains. Lower-level domains can, in turn, have still lower-level domains, allowing the tree as a whole to take on an arbitrary structure.

> 最高层级仍然是树根。它包含若干个域，每个域都可以包含单个对象（名称）和/或更低层级的域。更低层级的域又可以包含再低一层的域，从而使整棵树能够呈现出任意结构。

Like a directory structure, the DNS hierarchical name architecture allows names to be organized from most general to most specific. It also has complete flexibility, allowing us to arrange the structure in any way that we want. For example, we could make a name system that is structured exactly paralleling the geopolitical organization chart shown in Figure 53-1. We could have the root of the name structure represent the United Nations and create a domain for each country. Then, for those countries that have states, we could create state domains within those country domains. Smaller countries not needing those domains could have city domains directly under the country domain. The hierarchy is flexible, because at each level, it can be given a suitable substructure.

> 与目录结构一样，DNS 的层次化名称架构允许名称按照从最概括到最具体的顺序进行组织。它还具备完全的灵活性，允许我们按任意需要来安排结构。例如，我们可以构建一个与图 53-1 所示地缘政治组织架构图完全平行的名称系统：让名称结构的根代表联合国，并为每个国家创建一个域；然后，对于那些设有州的国家，在相应的国家域下创建州域；而不需要这一层级的较小国家，则可以直接在国家域下设置城市域。该层次结构非常灵活，因为在每一层级都可以为其赋予合适的子结构。

> **[Key Concept / 核心概念]** The DNS name space is arranged into a hierarchy of domains shaped like an inverted tree. It is structurally similar to the directory structure of a file system, with a root that contains domains, each of which can contain subdomains and so forth.
>
> DNS 命名空间排列成一个形似倒置树的域层次结构。它在结构上与文件系统的目录结构相似：一个根包含若干域，每个域又可以包含子域，依此类推。

It’s important to remember that every stand-alone internetwork can have its own name space and unique hierarchical structure. Many times, people conflate the idea of *a* DNS name space with *the* DNS name space. The latter refers to the DNS hierarchy used for the global Internet, and it’s obvious that this deserves a great deal of attention. But it is just one possible arrangement, although an important one, of an infinite number of possible structures.

> 务必记住，每一个独立的互联网络都可以拥有自己的命名空间和独特的层次结构。很多时候，人们会把“*一个* DNS 命名空间”的概念与“*那个* DNS 命名空间”混为一谈。后者指的是用于全球互联网的 DNS 层次结构，它显然值得高度关注。但它尽管十分重要，却也只是无数种可能结构中的一种排列方式。

> **[Note / 注意]** Chapter 54 provides more specific information about the Internet’s DNS hierarchy. As you’ll see, geopolitical structures are, in fact, used to assign names to some of the Internet’s computers, but other parts of the hierarchy are different.
>
> 第 54 章提供了有关互联网 DNS 层次结构的更详细信息。正如你将看到的，互联网中确实会使用地缘政治结构来为部分计算机分配名称，但该层次结构的其他部分则有所不同。

## DNS Structural Elements and Terminology / DNS 结构要素与术语

Now that we’ve reviewed the fundamentals of the DNS name space, let’s look at its structure in more detail. At the same time, I’ll define the many different terms used to refer to parts of the DNS domain name hierarchy.

> 回顾完 DNS 命名空间的基础知识之后，我们来更详细地探讨其结构。同时，我将定义许多常用于指代 DNS 域名层次结构各个部分的术语。

### DNS Tree-Related Terminology / DNS 树状结构相关术语

As I explained in the previous section, the DNS name structure is shaped somewhat like a tree. The comparison between structured elements and trees is a common one in networking. The main difference between technology and biology is that DNS trees grow from the top down, instead of reaching for the sky. The analogy to a tree naturally leads to the use of several tree-related terms in describing the DNS name structure, some of which are illustrated in Figure 53-2:

> 正如我在上一节中解释的那样，DNS 名称结构在形状上有点像一棵树。在网络领域中，将结构化元素与树作类比十分常见。技术与生物学的主要区别在于，DNS 树是从上往下生长的，而不是向天空伸展。对树的类比自然引出了一系列与树相关的术语，用于描述 DNS 名称结构，其中一部分如图 53-2 所示：

- **Root** This is the conceptual top of the DNS name structure. The root domain in DNS contains the entire structure. By definition, it has no name; it is null.

  > **根（Root）** 这是 DNS 名称结构在概念上的最顶端。DNS 中的根域包含整个结构。按照定义，它没有名称；它是空的（null）。

- **Branch** A branch is any contiguous portion of DNS hierarchy. It consists of a domain and all the domains and objects within it. All branches connect together to the root, just as in a real tree. (Yes, it would be better if the root were called the trunk, but computer science majors apparently don’t take botany electives.)

  > **分支（Branch）** 分支是 DNS 层次结构中任意连续的部分。它由一个域以及该域内部的所有域和对象组成。所有分支都汇聚连接到根，就像真正的树一样。（没错，如果把“根”叫作“树干”或许更贴切，但计算机科学专业的学生显然不修植物学选修课。）

- **Leaf** This is an end object in the structure; that is, a domain that doesn’t have anything underneath it. The analogy to a leaf being at the end of a sequence of branches is apt.

  > **叶子（Leaf）** 这是结构中的末端对象；也就是说，其下方不再有任何其他内容的域。将它比作长在一系列枝条末端的树叶再贴切不过了。

There is no specific term to refer to a domain that is not a leaf. These are sometimes called *interior nodes*, meaning that they are in the middle of the structure. A *node* is the generic computing term for an object in a topology or structure. So, in DNS, every node is a domain, and it may be an interior node that contains additional domains and/or objects or a leaf that is a specific, named device. The term *domain* is thus somewhat ambiguous, as it can refer to either a collection of objects that represents a branch of the tree or to a specific leaf.

> 目前并没有专门的术语来指代非叶子的域。这类域有时被称为*内部节点*（interior nodes），意指它们位于结构的中间位置。*节点*（node）是计算领域中指代拓扑或结构中某个对象的通用术语。因此，在 DNS 中，每个节点都是一个域，它既可以是包含更多域和/或对象的内部节点，也可以是代表某个特定具名设备的叶子节点。由此可见，*domain*（域）一词在某种程度上存在歧义，因为它既可以指代表树上某个分支的一组对象，也可以指某个具体的叶子。

### DNS Domain-Related Terminology / DNS 域相关术语

There are also several domain-like terms that are often used to refer to domains at different levels of the hierarchy. These terms are also shown in Figure 53-2:

> 此外，还有一些与“域”有关的术语常用于指代层次结构中不同层级的域。这些术语同样展示在图 53-2 中：

- **Root Domain** This is the root of the tree.

  > **根域（Root Domain）** 即树的根部。

- **Top-Level Domains (TLDs)** These are the highest-level domains directly under the root of the tree. They are also sometimes called *first-level domains*.

  > **顶级域（Top-Level Domains，TLDs）** 这些是直接位于树根下方的最高层级域。它们有时也被称为*一级域*（first-level domains）。

- **Second-Level Domains** Shockingly enough, these are the domains located directly below the top-level domains.

  > **二级域（Second-Level Domains）** 毫不出奇，这些是直接位于顶级域下方的域。

- **Subdomains** In some contexts, this term refers only to domains that are located directly below the second-level domains.

  > **子域（Subdomains）** 在某些语境下，该术语仅指直接位于二级域下方的域。

![Figure 53-2: DNS tree-related and domain-related terminology / 图 53-2：DNS 树相关与域相关术语](images/fig_53_2.png)

*Figure 53-2: DNS tree-related and domain-related terminology* The top of the DNS name space is the root of the tree, and it has no name. Under the root comes any number of top-level domains (TLDs). Within each of these can be placed second-level domains, then within those subdomains, and so forth. Some of the tree terminology used in DNS is also shown here. The portion of the tree with the light shading is one branch; the darker area highlights a smaller subbranch within that branch. The darkest nodes within that area are the leaves of that smaller branch of the tree.

> 图 53-2：DNS 树相关与域相关术语。DNS 命名空间的顶部是树根，它没有名称。根下方可以有任意数量的顶级域（TLD）。每个顶级域内部可以放置二级域，二级域内部又可以放置子域，依此类推。图中还标示了 DNS 中使用的一些树状术语：浅色阴影部分是一条分支；较深色区域突出显示了该分支内的一个更小的子分支；该区域内颜色最深的节点则是这个小分支的叶子。

> **[Key Concept / 核心概念]** The top of the DNS name space is the root. Under the root come top-level domains, and within these are second-level domains and then subdomains. In theory, any number of levels of subdomains can be created. A branch is any contiguous portion of the DNS tree. A leaf is a domain with nothing underneath it in the structure, and it usually represents a single device.
>
> DNS 命名空间的顶部是根。根下面是顶级域，顶级域内部是二级域，二级域内部是子域。从理论上讲，可以创建任意多层级的子域。分支是 DNS 树中任意连续的部分。叶子是在结构中其下方没有任何内容的域，通常代表单个设备。

The term *subdomain* can also be used generically, like the word *domain* itself. In that case, it refers simply to the relationship between two domains, with a subdomain being under another domain in the structure. This means, for example, that top-level domains can be said to be subdomains of the root; every second-level domain is a subdomain of a top-level domain, and so on. But again, sometimes *subdomain* means specifically a third-level or lower domain.

> 与 *domain*（域）一词本身一样，*subdomain*（子域）也可以泛指使用。在这种情况下，它仅表示两个域之间的关系，即子域位于结构中的另一个域之下。这意味着，例如可以说顶级域是根的子域；每个二级域是顶级域的子域，依此类推。但再次强调，有时 *subdomain* 专门指三级或更低层级的域。

### DNS Family-Related Terminology / DNS 家族关系相关术语

Another set of terminology related to DNS compares the tree structure not to a living tree, but to another analogy: a family tree. These terms are most often used to describe how a particular domain relates to the other domains or subdomains around it, so they are relative terms. The following family-related terms are common (see Figure 53-3).

> 另一套与 DNS 相关的术语不是将树状结构比作有生命的树木，而是使用了另一种类比：家谱（family tree）。这些术语最常用于描述某个特定域与其周围其他域或子域之间的关系，因此它们是相对术语。以下与家族相关的术语十分常见（参见图 53-3）。

- **Parent Domain** This is the domain that is above this one in the hierarchy. For example, the root domain is the parent of all top-level domains.

  > **父域（Parent Domain）** 在层次结构中位于当前域正上方的域。例如，根域是所有顶级域的父域。

- **Child** This is a domain at the next level down from this one in the hierarchy. Thus, the top-level domains are children of the root.

  > **子域 / 子节点（Child）** 在层次结构中位于当前域正下一层的域。因此，顶级域都是根的子节点。

- **Sibling** This is a peer at the same level as this one in the hierarchy, with the same parent. Thus, all top-level domains are siblings with the root as a parent; all second-level domains within a particular top-level domain are siblings, and so on.

  > **兄弟域 / 兄弟节点（Sibling）** 在层次结构中与当前域处于同一层级、且拥有相同父域的对等节点。因此，所有顶级域互为兄弟（父域均为根）；某个特定顶级域内的所有二级域互为兄弟，依此类推。

![Figure 53-3: DNS name space “family tree” / 图 53-3：DNS 命名空间“家谱”](images/fig_53_3.png)

*Figure 53-3: DNS name space “family tree”* This diagram is similar to Figure 53-2, but the nodes are labeled to show the family-oriented terminology sometimes used in DNS. In this case, the names are relative to the interior node shown in the darker shade. The domain immediately above it is its parent node. Other nodes on the same level are siblings, and subdomains within it are children of that node.

> 图 53-3：DNS 命名空间“家谱”。此图与图 53-2 类似，但节点标注了 DNS 中有时使用的家族关系术语。在此例中，这些名称都是相对于深色阴影所示的内部节点而言的：位于它正上方的域是其父节点；同一层级上的其他节点是其兄弟节点；而它内部的子域则是该节点的子节点。

> **[Key Concept / 核心概念]** The domain above a given domain in the DNS name space is called its parent domain. Domains at the same level within the same parent are siblings. Subdomains are called children of that domain.
>
> 在 DNS 命名空间中，位于给定域上方的域称为其父域；同一父域下处于同一层级的域互为兄弟域；位于该域下方的子域称为其子域（子节点）。

Like a real tree, the DNS name structure must be a true tree in its structure. Every domain can have only one parent (except the root), just as every branch of a tree connects to only one limb (except the root/trunk). Also, no loops can appear in the structure; you cannot have a domain whose child is also its parent, for example.

> 与真正的树一样，DNS 名称结构在拓扑上必须是一棵真正的树。除根之外，每个域都只能有一个父域，正如树上的每条枝杈都只连接到一根主枝（树根/树干除外）。此外，结构中不能出现环路；例如，不能出现某个域的子域同时又是该域父域的情况。

> **[Key Concept / 核心概念]** A DNS name space must be arranged as a true topological tree. This means each domain can have only one parent, and no loops are permitted in the structure.
>
> DNS 命名空间必须排列为一棵真正的拓扑树。这意味着每个域只能有一个父域，且结构中不允许存在环路。

Keep in mind that even though the name hierarchy represents an arrangement of named devices, it is only a logical structure. There is no necessary correspondence to the physical location of devices. A domain with 10 children may represent 11 devices in 11 different countries. We’ll explore this more when we look at DNS authority structures in the next chapter.

> 请记住，尽管名称层次结构代表了具名设备的排列方式，但它仅仅是一种逻辑结构，与设备的物理位置之间并没有必然的对应关系。一个拥有 10 个子节点的域可能代表着分布在 11 个不同国家/地区的 11 台设备。我们在下一章探讨 DNS 授权结构时会进一步研究这一点。

## DNS Labels, Names, and Syntax Rules / DNS 标签、名称与语法规则

We’ve seen how the DNS name space hierarchy allows us to arrange domains into a virtual tree that reflects the characteristics of how the devices themselves are organized. While using a hierarchical name space is inherently more complex than a flat name space, it yields a powerful result: the ability to specify names that can be locally managed while remaining globally unique. At the same time, the complexity of the tree yields the benefit of relatively simple name construction using domain identifiers.

> 我们已经看到，DNS 命名空间层次结构如何让我们将域排列成一棵虚拟树，从而反映设备本身的组织特征。虽然使用层次化命名空间在本质上比扁平命名空间更复杂，但它带来了强大的成果：能够指定既可本地管理又保持全球唯一的名称。与此同时，树结构的复杂性也带来了利用域标识符相对简便地构建名称的好处。

### DNS Labels and Label Syntax Rules / DNS 标签与标签语法规则

Naming in DNS begins with giving each domain, or node, in the DNS name space a text *label*. The label identifies the domain within the structure and must follow several syntax rules:

> DNS 中的命名始于为 DNS 命名空间中的每个域（或节点）赋予一个文本*标签*（label）。标签用于在结构中标识该域，并且必须遵循以下几条语法规则：

- **Length** Each label can theoretically be from 0 to 63 characters in length. In practice, a length of 1 to about 20 characters is most common, with a special exception for the label assigned to the root of the tree (which is 0 characters in length, as explained in the next section).

  > **长度（Length）** 从理论上讲，每个标签的长度可以为 0 到 63 个字符。在实践中，最常见的是 1 到约 20 个字符，但分配给树根的标签是个特例（其长度为 0 个字符，下一节将对此进行解释）。

- **Symbols** Letters and numbers are allowed, as well as the dash character (-). No other punctuation is permitted. For example, an underscore (_) cannot be used in a label.

  > **符号（Symbols）** 允许使用字母、数字以及连字符（`-`）。不允许使用其他标点符号。例如，标签中不能使用下划线（`_`）。

- **Case** Labels are not case-sensitive. For example, `Jabberwocky` and `jabberwocky` are equivalent domain name labels.

  > **大小写（Case）** 标签不区分大小写。例如，`Jabberwocky` 和 `jabberwocky` 是等价的域名标签。

Every label must be unique within its parent domain. So, for example, if we have a top-level domain called `Rocks`, we can have only one subdomain within `Rocks` called `Crystal`. Due to the case-insensitivity of labels, we cannot have both `CRYSTAL` and `Crystal` within `Rocks`, because they are considered the same.

> 每个标签在其父域内必须是唯一的。因此，举例来说，如果我们有一个名为 `Rocks` 的顶级域，那么在 `Rocks` 内只能有一个名为 `Crystal` 的子域。由于标签不区分大小写，我们不能在 `Rocks` 中同时拥有 `CRYSTAL` 和 `Crystal`，因为它们被视为相同的标签。

It is this concept of local uniqueness within a parent domain that ensures the uniqueness of names as a whole, while allowing local control over naming. Whoever is in charge of the `Rocks` domain can assign names to as many individual objects or subdomains as he likes, as long as those names are unique within the domain. Someone else, say, the maintainer of the `Glass` domain, can also create a subdomain called `Crystal` within `Glass`. There will not be a conflict, because the `Glass` and `Rocks` domains are separate. Of course, since all top-level domains have the same parent (the root), all top-level domains must be unique.

> 正是这种“父域内的局部唯一性”概念，在允许对命名进行本地控制的同时，确保了名称在整体上的唯一性。负责管理 `Rocks` 域的人可以为任意多个独立对象或子域分配名称，只要这些名称在该域内唯一即可。另一个人（比如说 `Glass` 域的维护者）也可以在 `Glass` 内创建一个名为 `Crystal` 的子域。这不会产生冲突，因为 `Glass` 和 `Rocks` 是彼此独立的域。当然，由于所有顶级域拥有相同的父域（根），所有顶级域之间必须是唯一的。

> **[Key Concept / 核心概念]** Each node in the DNS name space is identified by a label. Each label must be unique within a parent domain, but it does not need to be unique across domains. This enables each domain to have local control over the names of subdomains, without causing any conflicts in the full domain names created on a global level.
>
> DNS 命名空间中的每个节点都由一个标签标识。每个标签在父域内必须唯一，但无需跨不同域保持唯一。这使得每个域都可以对子域的名称拥有本地控制权，而不会在全球层面创建的完整域名中引发冲突。

### Domain Name Construction / 域名的构建

Each individual domain within the domain name structure can be uniquely identified using the sequence of labels that starts from the root of the tree and progresses down to that domain. The labels at each level in the hierarchy are listed in sequence, starting with the highest level, from right to left, separated by dots. The result is the formal definition of a *domain name*.

> 域名结构中的每一个独立域，都可以通过从树根开始、一路向下直到该域的标签序列来唯一标识。层次结构中每一层的标签从最高层开始、按从右到左的顺序依次排列，并以点号（`.`）分隔。由此得到的结果就是*域名*（domain name）的正式定义。

The root of the name space is given a zero-length, null name by default; that is, the label for the root exists, but it’s empty. This is done because the root technically is part of every domain name, so it must be included in every domain name. If it were something long like `Root`, we would need to include that at the end of every domain name. This would simply make every name longer, while not really adding any useful information—we already know every domain name is under the root.

> 默认情况下，命名空间的根被赋予了一个长度为零的空名称；也就是说，根的标签是存在的，但它是空的。之所以这样设计，是因为在技术上根是每个域名的一部分，因此必须包含在每个域名中。如果它的名称很长（比如 `Root`），我们就不得不在每个域名末尾都加上它。这只会让所有名称变得更长，却没有真正增加任何有用的信息——因为我们早就知道所有域名都位于根下方。

Consider the example of a top-level domain called `Rocks`, within which is a second-level domain `Crystal`. The domain name of `Rocks` is “Rocks.”, with the dot separating `Rocks` and the empty label (the null root). In practice, the trailing dot is often omitted, so the domain name of the top-level domain `Rocks` can be considered as just “Rocks”. The subdomain `Crystal` within `Rocks` has the domain name “Crystal.Rocks”. If we had a device named `Salt` within the `Crystal.Rocks` domain, it would be called “Salt.Crystal.Rocks”. This is fairly straightforward, as you can see in Figure 53-4.

> 考虑一个名为 `Rocks` 的顶级域的例子，其中包含一个二级域 `Crystal`。`Rocks` 的域名是“Rocks.”，其中的点号用于分隔 `Rocks` 和空标签（空根）。在实践中，末尾的点号通常被省略，因此顶级域 `Rocks` 的域名可以直接视作“Rocks”。`Rocks` 内的子域 `Crystal` 的域名是“Crystal.Rocks”。如果我们在 `Crystal.Rocks` 域中还有一台名为 `Salt` 的设备，它就会被称为“Salt.Crystal.Rocks”。这非常直观，如图 53-4 所示。

![Figure 53-4: DNS labels and domain name construction / 图 53-4：DNS 标签与域名构建](images/fig_53_4.png)

*Figure 53-4: DNS labels and domain name construction* Each node in the DNS name space has a label (except the root, whose label is null). The domain name for a node is constructed simply by placing in order the sequence of labels from the top of the tree down to the individual domain, going from right to left, separating each label with a dot (period).

> 图 53-4：DNS 标签与域名构建。DNS 命名空间中的每个节点都有一个标签（根除外，其标签为空）。构建某个节点的域名非常简单，只需将从树顶向下直到该独立域的标签序列按从右到左的顺序排列，并用点号（句点）分隔每个标签即可。

We can use these names to easily identify subdomains of a particular domain. For example, if we start with `Salt.Crystal.Rocks`, it’s obvious that `Crystal.Rocks` is its parent domain. It’s also clear that both `Crystal.Rocks` and `Salt.Crystal.Rocks` are subdomains of `Rocks`; one is a single level down from `Rocks`, and the other is two levels down.

> 我们可以利用这些名称轻松识别某个特定域的子域。例如，从 `Salt.Crystal.Rocks` 出发，很明显 `Crystal.Rocks` 是它的父域。同时也很清楚，`Crystal.Rocks` 和 `Salt.Crystal.Rocks` 都是 `Rocks` 的子域：前者比 `Rocks` 低一级，后者低两级。

Note that there is a maximum limit of 255 characters for a complete domain name, for implementation purposes. In practice, most domain names are much shorter than this limit, as it would violate the whole purpose of domain names if we let them get so long that no one could remember them.

> 请注意，出于实现上的考量，完整域名的最大长度限制为 255 个字符。在实践中，大多数域名都比这一限制短得多，因为如果域名长到没人记得住，那就违背了域名存在的初衷。

> **[Key Concept / 核心概念]** A domain name is a string of text that uniquely identifies a particular node in the name space. The domain name for a node is constructed by concatenating in right-to-left order all the labels in the branch of the DNS tree, starting from the top of the tree down to the particular node, separating each by a dot (period).
>
> 域名是一段用于唯一标识命名空间中某个特定节点的文本字符串。节点的域名是通过将 DNS 树分支上从树顶向下直到该节点的所有标签按从右到左的顺序拼接起来，并用点号（句点）分隔每个标签而构成的。

Finally, note that in many protocols, it is possible to specify a particular resource within a domain name by providing a directory structure after a name. This is done using the standard TCP/IP URL syntax, where a path is indicated using slashes to separate subdirectories. For example, a specific file at `Salt.Crystal.Rocks` might be located at `Salt.Crystal.Rocks/chem/composition`. While DNS names are case-insensitive, the labels in a path are case-sensitive. So, this example would be different from `Salt.Crystal.Rocks/chem/Composition`. See the discussion of URL syntax in Chapter 70 for more details.

> 最后请注意，在许多协议中，可以在域名后面附上目录结构来指定该域名下的某个特定资源。这是通过标准的 TCP/IP URL 语法实现的，其中使用斜杠（`/`）分隔子目录来表示路径。例如，`Salt.Crystal.Rocks` 上的某个特定文件可能位于 `Salt.Crystal.Rocks/chem/composition`。虽然 DNS 名称不区分大小写，但路径中的标签是区分大小写的。因此，这个例子与 `Salt.Crystal.Rocks/chem/Composition` 是不同的。更多细节请参见第 70 章关于 URL 语法的讨论。

## Absolute (Fully Qualified) and Relative (Partially Qualified) Domain Name Specifications / 绝对（完全限定）与相对（部分限定）域名表示规范

As explained in the previous section, we can specify the domain name of any node in the DNS name hierarchy by simply starting at the root node and following the sequence of subdomains down to the node in question, listing each level’s labels separated by a dot. When we do this, we get a single name that uniquely identifies a particular device. In practice, domain names can be specified by their fully qualified names or their partially qualified names.

> 如上一节所述，我们可以通过从根节点开始、沿子域序列向下直至目标节点并列出每一层的标签（以点号分隔），来指定 DNS 名称层次结构中任意节点的域名。这样做会得到一个唯一标识特定设备的名称。在实践中，域名既可以通过其完全限定名（fully qualified name）来指定，也可以通过其部分限定名（partially qualified name）来指定。

### Fully Qualified Domain Names / 完全限定域名

Technically, if a top-level domain `A` contains a subdomain `B` that contains subdomain `C`, the full domain name for `C` is “C.B.A.”. This is called the *fully qualified domain name* (FQDN) for the node. Here, the word *qualified* is synonymous with *specified*. The domain name `C.B.A.` is fully qualified because it gives the full location of the specific domain that bears its name within the whole DNS name space.

> 从技术上讲，如果顶级域 `A` 包含子域 `B`，而 `B` 又包含子域 `C`，那么 `C` 的完整域名就是“C.B.A.”。这称为该节点的*完全限定域名*（fully qualified domain name，FQDN）。在这里，*qualified*（限定）一词与 *specified*（指定）同义。域名 `C.B.A.` 之所以是完全限定的，是因为它给出了承载该名称的具体域在整个 DNS 命名空间中的完整位置。

FQDNs are also sometimes called *absolute domain names*. This term reflects the fact that you can refer unambiguously to the name of any device using its FQDN from any other portion of the name space. Using the FQDN always instructs the person or software interpreting the name to start at the root, and then follow the sequence of domain labels from right to left, going top to bottom within the tree.

> FQDN 有时也被称为*绝对域名*（absolute domain names）。这一术语反映了这样一个事实：你可以从命名空间的任何其他位置，使用某设备的 FQDN 无歧义地指代该设备。使用 FQDN 总是会指示解释该名称的人或软件从根开始，然后按照从右到左的顺序沿域标签序列在树中自上而下进行查找。

### Partially Qualified Domain Names / 部分限定域名

There are also some situations in which you may refer to a device using an incomplete name specification. This is called a *partially qualified domain name* (PQDN), which means that the name only partially specifies the location of the device. By definition, a PQDN is ambiguous, because it doesn’t give the full path to the domain. Thus, you can use a PQDN only within the context of a particular parent domain, whose absolute domain name is known.

> 在某些情况下，你也可能使用不完整的名称表示来指代某个设备。这称为*部分限定域名*（partially qualified domain name，PQDN），意指该名称只部分地指明了设备的位置。按照定义，PQDN 是存在歧义的，因为它没有给出到达该域的完整路径。因此，你只能在某个已知绝对域名的特定父域上下文中使用 PQDN。

We can find the FQDN of a partially specified domain name by appending the partial name to the absolute name of the parent domain. For example, if we have the PQDN `Z` within the context of the FQDN “Y.X.”, we know the FQDN for `Z` is “Z.Y.X.”.

> 我们可以通过将部分名称附加到父域的绝对名称前面，来求出部分限定域名的 FQDN。例如，如果在 FQDN “Y.X.” 的上下文中有一个 PQDN `Z`，那么我们就知道 `Z` 的 FQDN 是“Z.Y.X.”。

Why bother with this? The answer is convenience. An administrator for a domain can use PQDNs as a shorthand to refer to devices or subdomains without needing to repeat the entire full name. For example, suppose you are in charge of the computer science department at the University of Widgetopia. The domain name for the department as a whole is “cs.widgetopia.edu.”, and the individual hosts you manage are named after fruit. In the DNS files you maintain, you could refer to each device by its FQDN every time; for example, “apple.cs.widgetopia.edu.”, “banana.cs.widgetopia.edu.”, and so on. But it’s easier to tell the software, “If you see a name that is not fully qualified, assume it is in the `cs.widgetopia.edu` domain.” Then you can just call the machines `apple`, `banana`, and so on. Whenever the DNS software sees a PQDN such as `kiwi`, it will treat it as “kiwi.cs.widgetopia.edu.”.

> 为什么要多此一举呢？答案是为了方便。域管理员可以将 PQDN 作为简写来指代设备或子域，而无需重复完整的全名。例如，假设你负责威杰托邦大学（University of Widgetopia）计算机科学系，该系整体的域名是“cs.widgetopia.edu.”，而你管理的各台主机都是以水果命名的。在你维护的 DNS 文件中，你当然可以每次都用 FQDN 来指代每台设备，例如“apple.cs.widgetopia.edu.”、“banana.cs.widgetopia.edu.”等等。但更省事的做法是告诉软件：“如果你看到一个不是完全限定的名称，就假定它位于 `cs.widgetopia.edu` 域中。”这样你就可以直接把这些机器叫作 `apple`、`banana` 等等。每当 DNS 软件看到像 `kiwi` 这样的 PQDN 时，它就会将其当作“kiwi.cs.widgetopia.edu.”来处理。

> **[Key Concept / 核心概念]** A fully qualified domain name (FQDN) is a complete domain name that uniquely identifies a node in the DNS name space by giving the full path of labels from the root of the tree down to that node. It defines the absolute location of a domain. In contrast, a partially qualified domain name (PQDN) specifies only a portion of a domain name. It is a relative name that has meaning only within a particular context. The partial name must be interpreted within that context to fully identify the node.
>
> 完全限定域名（FQDN）是一个完整的域名，它通过给出从树根向下直到该节点的完整标签路径，在 DNS 命名空间中唯一标识一个节点，定义了域的绝对位置。相比之下，部分限定域名（PQDN）仅指定域名的一部分。它是一个相对名称，只有在特定上下文中才有意义，必须在该上下文中进行解释才能完整标识目标节点。

I mentioned earlier in this chapter that the trailing dot for the null root domain is usually omitted. This is true in common parlance and when users specify a domain name in an application. You don’t use the trailing dot in your web browser, for instance. However, the dot is used to clearly distinguish a FQDN from a PQDN within DNS master files. This allows us to use both FQDNs and PQDNs together. In our example, `apple` would refer to “apple.cs.widgetopia.edu.”, but “apple.com.” would refer to the FQDN for Apple Computer, Inc. You must be careful about watching the dots here, because `apple.com` (without a trailing period) would be a PQDN and would refer to “apple.com.cs.widgetopia.edu.”, not the domain of Apple Computer.

> 我在本章前面曾提到，表示空根域的末尾点号通常会被省略。在日常交流以及用户在应用程序中输入域名时确实如此——例如，你在 Web 浏览器中不会输入末尾的点号。然而，在 DNS 主文件（master files）中，这个点号被用来清晰地区分 FQDN 和 PQDN，从而使我们能够将 FQDN 和 PQDN 混合使用。在我们刚才的例子中，`apple` 会指代“apple.cs.widgetopia.edu.”，而“apple.com.”则指代苹果公司（Apple Computer, Inc.）的 FQDN。在这里必须格外留意点号，因为 `apple.com`（没有末尾句点）会被视为一个 PQDN，从而指代“apple.com.cs.widgetopia.edu.”，而不是苹果公司的域。

# Chapter 54: DNS Name Registration, Public Administration, Zones, and Authorities / 第 54 章：DNS 名称注册、公共管理、区域与权威机构

The previous chapter explained how the Domain Name System (DNS) name space consists of a hierarchy of domains and subdomains. From the root, we have a number of top-level domains, then second-level domains below them, and still lower-level domains below that. The obvious questions then become: How do we determine the shape and structure of the name space, and who will manage it? More specifically, who will control the root of the tree and decide what the top-level domains will be called? How will we then subdivide control over the rest of the name space? How do we ensure there are no conflicts in choosing the names of sibling subdomains within a domain?

> 上一章解释了域名系统（DNS）名称空间是如何由域和子域的层次结构组成的。从根开始，我们有若干顶级域，其下是二级域，再往下则是更低级别的域。于是，显而易见的问题便来了：我们如何确定名称空间的形态与结构，以及由谁来管理它？更具体地说，由谁来控制树的根并决定顶级域的名称？我们又如何细分对名称空间其余部分的控制权？以及如何确保在同一域内选择同级子域的名称时不会发生冲突？

DNS can be used on private networks controlled by a single organization, and if so, that organization is obviously in charge of the name space. We’ll discuss private naming, but in reality, it’s just not that interesting. The vast majority of DNS use occurs on the public Internet. Here, we have a much greater challenge, because we need to construct a name space that spans the globe and covers millions of machines managed by different organizations. For this, we need a very capable name registration process and administration methods to support it.

> DNS 可以用于由单一组织控制的私有网络，在这种情况下，该组织显然负责管理这个名称空间。我们稍后会讨论私有命名，但实际上这并没有那么有趣。绝大多数 DNS 应用都发生在公共互联网上。在这里，我们面临着大得多的挑战，因为我们需要构建一个横跨全球、涵盖由不同组织管理的数百万台机器的名称空间。为此，我们需要一个非常强大的名称注册流程以及相应的管理方法来加以支持。

In this chapter, I will describe the process of name registration and how authorities are managed within DNS, focusing on the public Internet. I begin with a description of the DNS hierarchical authority structure and how it relates to the hierarchical name space, and a discussion of the concepts behind the DNS distributed name database. I describe the Internet’s organizational and geopolitical top-level domains, and how they are administered by various authorities. I then discuss how authority is delegated to the second-level and lower-level domains, and how public registration of domain names works, including how public registration issues and problems are resolved. I explain how the DNS name space is partitioned into administrative zones of authority, and then I conclude with a brief discussion of private DNS name registration.

> 在本章中，我将重点围绕公共互联网，描述名称注册的流程以及 DNS 中权威机构的管理方式。首先，我将介绍 DNS 的层次化权威结构及其与层次化名称空间之间的关系，并讨论 DNS 分布式名称数据库背后的概念。接着，我将介绍互联网的组织型和地缘政治型顶级域，以及各权威机构是如何管理它们的。然后，我将讨论权威如何委派给二级域和更低级别的域，以及公共域名注册如何运作，包括如何解决公共注册中的问题与争议。之后，我将解释 DNS 名称空间如何被划分为多个行政权威区域（zone），最后简要讨论私有 DNS 名称注册。

> **[Related Information / 相关信息]** Most TCP/IP implementations include a special utility called whois that can be used to interrogate the DNS distributed name database to obtain registration information about domains. This application can be very useful for troubleshooting. For details, see the section discussing whois in Chapter 88.
>
> 大多数 TCP/IP 实现都包含一个名为 whois 的专用实用工具，可用于查询 DNS 分布式名称数据库以获取域的注册信息。该应用程序在故障排除时非常有用。有关详细信息，请参阅第 88 章中讨论 whois 的部分。

## DNS Hierarchical Authority Structure and the Distributed Name Database / DNS 层次化权威结构与分布式名称数据库

In the previous chapter, I explained that the central concept of naming in DNS is based on domains. Each domain can be considered akin to a sphere of influence or control. A domain “spreads its wings” over all the objects and subdomains that it contains. Due to this concept of influence, when we consider any DNS name space, we see that it is hierarchical because it reflects a hierarchy of organizations that control domains and the nodes within them. This means that there is a hierarchical authority structure that complements the hierarchical name structure in DNS.

> 在上一章中，我解释过 DNS 命名的核心概念基于“域”。每个域都可以被视为类似于一个影响力范围或控制范围。一个域会“展开双翼”，覆盖其包含的所有对象和子域。由于这种影响力的概念，当我们审视任何 DNS 名称空间时，会发现它是层次化的，因为它反映了控制这些域及其内部节点的组织的层次结构。这意味着 DNS 中存在一个与层次化名称结构相辅相成的层次化权威结构。

The primary reason why the name space hierarchy leads to an authority hierarchy is the requirement that sibling subdomains be unique within a domain. As soon as we have a need for uniqueness, we must have some sort of authority or process that ensures that each subdomain or object picks a different name within that domain. This is what name registration is all about.

> 名称空间层次结构之所以会衍生出权威层次结构，主要原因在于同一个域内的同级子域必须具有唯一性。一旦存在唯一性的需求，我们就必须有某种权威机构或流程来确保该域内的每个子域或对象都选择不同的名称。这正是名称注册的意义所在。

This concept of a hierarchical authority structure is a bit abstract, but it’s easier to understand if we examine a sample DNS name space and discuss the issues involved in assigning names within it. Naturally, we want to start at the top of the name hierarchy, with the root domain, null.

> 层次化权威结构这一概念略显抽象，但如果我们考察一个示例 DNS 名称空间并讨论在其中分配名称所涉及的问题，就会更容易理解。自然地，我们要从名称层次结构的顶端——根域（null）开始。

### The DNS Root Domain Central Authority / DNS 根域中央权威机构

To start off the name space, we must create top-level domains (TLDs) within the root. Now, each of these must be unique, so one authority must manage the creation of all TLDs. This means that the authority that controls the root domain controls the entire name space.

> 要构建名称空间，我们必须在根域下创建顶级域（TLD）。由于每个顶级域都必须唯一，因此必须由一个权威机构来管理所有顶级域的创建。这意味着控制根域的权威机构就控制了整个名称空间。

In the case of the Internet, this central authority is ultimately responsible for every name in DNS. The central DNS authority for the Internet, which controls the creation of TLDs, was initially called the Network Information Center. It was later the Internet Assigned Numbers Authority (IANA), which is also responsible for protocol numbers, IP addresses, and more. These functions are now shared by IANA and the Internet Corporation for Assigned Names and Numbers (ICANN). We’ll discuss the specific TLDs of the Internet in the next few chapters; IANA, ICANN, and related organizations are discussed in the section on Internet registration authorities in Chapter 3.

> 就互联网而言，这一中央权威机构对 DNS 中的每一个名称负有最终责任。控制顶级域创建的互联网中央 DNS 权威机构最初称为网络信息中心（Network Information Center），后来由互联网号码分配机构（IANA）担任，该机构还负责协议号、IP 地址等事务。如今，这些职能由 IANA 和互联网名称与数字地址分配机构（ICANN）共同承担。我们将在接下来的几章中讨论互联网的具体顶级域；关于 IANA、ICANN 及相关组织的介绍，请参阅第 3 章中有关互联网注册机构的部分。

### TLD Authorities / 顶级域权威机构

At the next level down in the authority hierarchy, we create second-level domains within each of the TLDs. Each TLD must itself be managed using a coordinating authority, however, this is not necessarily the organization that runs the root (IANA). IANA delegates authority for some of the TLDs to other organizations. IANA may delegate control for each TLD to a different authority at this level of the hierarchy. In fact, there can be completely different rules for managing the creation of second-level domains in one TLD than there are in another. And in some TLDs, there are multiple authorities that work together on name registration.

> 在权威层次结构的下一层，我们在每个顶级域下创建二级域。每个顶级域本身也必须由一个协调权威机构来管理，但这不一定是运营根域的组织（IANA）。IANA 会将部分顶级域的管理权委派给其他组织。在这个层级上，IANA 可以将每个顶级域的控制权委派给不同的权威机构。事实上，不同顶级域在管理二级域创建时可以采用完全不同的规则。而在某些顶级域中，还会有多个权威机构协同处理名称注册事务。

### Lower-Level Authority Delegation / 更低层级的权威委派

This process of authority delegation continues as we move down the name space hierarchy. At each level, the name space becomes more specific.

> 随着我们沿着名称空间层次结构向下移动，这一权威委派的过程会继续下去。在每一层，名称空间都会变得更加具体。

If we use an organizational hierarchy, like the .COM TLD, we generally delegate authority for each second-level domain to the organization whose name it represents. So, for example, IBM.COM is managed by IBM. Since IBM is huge, it may itself subdivide the authority structure further, but smaller organizations probably won’t.

> 如果采用组织型层次结构（例如 .COM 顶级域），我们通常会将每个二级域的管理权委派给该名称所代表的组织。例如，IBM.COM 就由 IBM 管理。由于 IBM 规模庞大，它可能会进一步细分内部的权威结构，而较小的组织则可能不会这样做。

### Authority Hierarchy’s Relationship to the Name Hierarchy / 权威层次结构与名称层次结构的关系

The authority hierarchy is complementary to the name hierarchy; they are not exactly the same. It is not necessary that there be a different authority for every level of the hierarchy. In many cases, a single authority may manage a section of the name space that spans more than one level of the structure. For example, IANA manages the Internet root domain (null) and also the .INT TLD, but other TLDs are managed by other organizations. The name hierarchy is divided into zones of authority that reflect the hierarchy of authorities that manage parts of the name space.

> 权威层次结构与名称层次结构相辅相成，但二者并不完全相同。层次结构的每一层并不一定都需要一个独立的权威机构。在许多情况下，单一权威机构可能会管理跨越结构中多个层级的某一部分名称空间。例如，IANA 既管理互联网根域（null），也管理 .INT 顶级域，而其他顶级域则由其他组织管理。名称层次结构被划分为多个权威区域（zone of authority），以反映管理名称空间各部分的权威层次结构。

Also, authority over a domain doesn’t necessarily imply physical control. A domain can contain subdomains that are managed by organizations on different continents, and a single subdomain can contain named devices that are on different continents as well.

> 此外，对某个域拥有权威管理权并不一定意味着拥有物理控制权。一个域可以包含由位于不同大洲的组织所管理的子域，而单一子域也可以包含分布在不同大洲的命名设备。

### The DNS Distributed Name Database / DNS 分布式名称数据库

Of course, with authority comes responsibility, and the main responsibility an authority has for a domain is registering names within the domain. When a name is registered, a set of data is created for it, which can then be used by internetwork devices to resolve the name into an address or perform other functions.

> 当然，权力伴随责任，权威机构对一个域所承担的主要责任是在该域内注册名称。当一个名称被注册时，系统会为其创建一组数据，互连网络设备随后可以使用这些数据将名称解析为地址或执行其他功能。

The set of all the data describing all DNS domains constitutes the DNS name database. Just as registration authority is distributed and hierarchical, this database is distributed and hierarchical. In other words, there is no single place where all DNS name information is stored. Instead, DNS servers carry resource records (see Chapter 57) that describe the domains for which they have authority. As you’ll see, the fact that this database is distributed has major implications on how name resolution is carried out.

> 描述所有 DNS 域的全部数据集合构成了 DNS 名称数据库。正如注册权威是分布式且层次化的一样，该数据库也是分布式且层次化的。换句话说，不存在一个单独的地方存储着所有的 DNS 名称信息。相反，DNS 服务器存储着描述其所负责域的资源记录（见第 57 章）。正如你将会看到的，该数据库是分布式的这一事实，对名称解析的执行方式有着重大影响。

> **[Key Concept / 核心概念]** The name space of the public Internet is managed by a hierarchy of authorities that is similar in structure to the hierarchical DNS name space, though not identical. The top of the hierarchy is centrally managed by IANA/ICANN, which delegates authority to other organizations for registering names in various other parts of the hierarchy. The information about name registrations is maintained in resource records stored in various locations, which form a distributed name database on the Internet.
>
> 公共互联网的名称空间由一个权威层次结构进行管理，其结构与层次化的 DNS 名称空间相似但并不完全相同。该层次结构的顶端由 IANA/ICANN 集中管理，它们将层次结构其他各部分的名称注册权限委派给其他组织。有关名称注册的信息维护在存储于不同位置的资源记录中，这些资源记录共同构成了互联网上的分布式名称数据库。

## DNS Organizational (Generic) TLDs and Authorities / DNS 组织型（通用）顶级域与权威机构

The top of the DNS name hierarchy is managed by a central authority, which controls the entire name space by virtue of deciding which TLDs are allowed to exist. Obviously, it is very important that a great deal of thought go into how the TLDs are chosen. A poor design at this top level would make the entire hierarchy poorly reflect the actual structure of organizations using the name space.

> DNS 名称层次结构的顶端由中央权威机构管理，它通过决定允许存在哪些顶级域来控制整个名称空间。显然，在如何选择顶级域方面投入大量思考至关重要。如果这一顶层的设计不佳，就会导致整个层次结构难以准确反映使用该名称空间的各类组织的实际结构。

The creators of DNS could have chosen any number of ways to structure the Internet’s name hierarchy. One obvious possibility is to structure the Internet based on geopolitical boundaries: countries, states, and so forth. Another sensible idea is to structure the name space based on types of organizations.

> DNS 的创建者原本可以选择多种方式来构建互联网的名称层次结构。一个显而易见的方案是基于地缘政治边界来组织互联网：国家、州/省等等。另一个合理的想法则是基于组织类型来构建名称空间。

The beauty of the hierarchical name space is that we don’t need to choose between different methods of structuring the name space. We can use more than one technique at the same time, and this is exactly what was done when DNS was first implemented. Both the organization type and geography structures were used for TLDs. This gives multiple options for name registration for most groups and individuals.

> 层次化名称空间的妙处在于，我们不需要在不同的组织方式之间二选一。我们可以同时采用多种方式，而 DNS 最初实现时正是这样做的：顶级域同时采用了组织类型和地理位置两种结构。这为大多数团体和个人提供了多种名称注册选择。

I’ll begin here by discussing organizational TLDs, and then we’ll look at geopolitical ones. As you’ll see, although there are only a handful of organizational TLDs, there is no doubt that they have been much more popular than the geopolitical ones.

> 我将先从组织型顶级域开始讨论，然后再来看地缘政治型顶级域。正如你将会看到的，尽管组织型顶级域的数量屈指可数，但毫无疑问，它们远比地缘政治型顶级域更受欢迎。

### Original Generic TLDs / 原始通用顶级域

The initial deployment of DNS featured a set of seven top-level domains that are called generic TLDs. The idea was that each company or organization could choose a name within one of these TLDs; they were generic enough that every organization would find a place that suited them. I prefer to call them organizational, because they divide the generic portion of the name space by organization type.

> DNS 最初部署时包含了一组七个被称为通用顶级域（generic TLD）的顶级域。当时的想法是，每家公司或每个组织都可以从这些顶级域中选择一个来注册名称；它们足够通用，足以让每个组织都能找到适合自己的位置。我更倾向于称它们为“组织型”顶级域，因为它们是按组织类型来划分名称空间中通用部分的。

The initial TLDs and their original intended organization types were as follows:

> 最初的顶级域及其原本设定的组织类型如下：

- **.ARPA** A temporary domain used many years ago for transition to DNS; today, this domain is used for reverse name resolution (see Chapter 56).
  > **.ARPA**：多年前用于向 DNS 过渡的临时域；如今该域用于反向名称解析（见第 56 章）。
- **.COM** Corporations and businesses
  > **.COM**：公司和商业企业
- **.EDU** Universities and other educational organizations
  > **.EDU**：大学及其他教育机构
- **.GOV** Government agencies
  > **.GOV**：政府机构
- **.MIL** Military organizations
  > **.MIL**：军事组织
- **.NET** Organizations that implement, deal with, or manage networking technologies and/or the Internet
  > **.NET**：实现、处理或管理网络技术和/或互联网的组织
- **.ORG** Other organizations that don’t fit into any of the previous classifications
  > **.ORG**：不适合上述任何分类的其他组织

At first glance, this seems like a reasonable way to cover the organizations of the world. However, since the .ARPA domain (whose name refers to the ARPAnet, the precursor of the modern Internet, as described in Chapter 8) was temporary, this left only six categories for all other organizations. Also, the TLDs weren’t all used as was originally foreseen. For example, the .GOV and .MIL domains were not used for all types of government and military organizations, but primarily for the United States federal government and military. The .EDU domain ended up being used only for universities, again in the United States.

> 乍一看，这似乎是涵盖世界各地组织的一种合理方式。然而，由于 .ARPA 域（其名称指代现代互联网的前身 ARPAnet，如第 8 章所述）是临时性的，这只为所有其他组织留下了六个类别。此外，这些顶级域的实际使用情况也并非完全如最初预期的那样。例如，.GOV 和 .MIL 域并没有被用于所有类型的政府和军事机构，而是主要用于美国联邦政府和美国军队。.EDU 域最终也只用于大学，而且同样仅限于美国。

This left only three common TLDs—.COM, .NET, and .ORG—for almost all other groups and companies that wanted to use the organizational hierarchy. Since there were only three such TLDs, they quickly became very crowded, especially the .COM domain. A new fourth domain, .INT for international organizations, was added fairly soon to the original seven. However, it was intended only for a small number of organizations, such as international standards bodies.

> 这导致几乎所有其他想要使用组织型层次结构的团体和公司，只剩下三个常见的顶级域可用：.COM、.NET 和 .ORG。由于这样的顶级域只有三个，它们很快就变得非常拥挤，尤其是 .COM 域。不久之后，在最初的七个域之外又新增了第四个通用域 .INT（用于国际组织）。然而，它仅面向少数机构，例如国际标准组织。

Of course, there was no inherent reason why the generic domains should be limited to only the few that were originally created.

> 当然，通用域本来也没有什么内在理由必须局限于最初创建的这几个。

### New Generic TLDs / 新增通用顶级域

Over the years, many suggestions were made for new generic TLDs that would expand the number of possible second-level domain names and also provide better categorization for different organization types—that is, to make the generic TLDs less generic. There was some resistance at first to adopting these new names, especially because there were so many different ideas about what new TLDs should be created.

> 多年来，人们提出了许多关于新增通用顶级域的建议，希望借此增加可用二级域名的数量，并为不同类型的组织提供更细致的分类——也就是说，让通用顶级域不那么“通用”。最初，采纳这些新名称遭遇了一定阻力，尤其是因为关于究竟应该创建哪些新顶级域，各方意见不一。

IANA took input from a lot of people and followed a complex procedure to determine what new TLDs should be made. In 2001 and 2002, approval was given for the creation of several new TLDs, and decisions were made about authorities for administering them.

> IANA 听取了大量意见，并遵循一套复杂的程序来决定应当设立哪些新的顶级域。在 2001 年和 2002 年，多个新顶级域获准创建，同时确定了管理它们的权威机构。

Of the new TLDs approved in the past few years, the number that has achieved widespread popularity is, to my knowledge, zero. Humans are creatures of inertia, and most people are still used to names ending in .COM, .NET, or .ORG. In time this may change, but it will probably take a few years.

> 据我所知，在过去几年获批的新顶级域中，真正获得广泛普及的数量为零。人类是有惯性的生物，大多数人仍然习惯于以 .COM、.NET 或 .ORG 结尾的名称。随着时间的推移，这种情况可能会有所改变，但这大概还需要几年的时间。

> **[Note / 注意]** Some people actually felt that adding new generic TLDs was a bad idea, since it makes organizations potentially more difficult to locate (due to the possibility of a name ending in a variety of different TLDs). This is debatable, however, especially since the exhaustion of address space in the existing TLDs means many companies have needed to choose unintuitive domain names anyway.
>
> 实际上，有些人认为增加新的通用顶级域是个坏主意，因为这可能会让组织更难以查找（因为名称可能以多种不同的顶级域结尾）。不过这一点仍有争议，特别是考虑到现有顶级域中的名称空间已趋枯竭，许多公司无论如何都已经不得不选择不够直观的域名了。

Table 54-1 shows all the current generic TLDs and describes how they are used, and it lists the current central authority that manages each. The original TLDs are highlighted in italics (I am including .INT as an original TLD, since it was created long before the “new” ones). Figure 54-1 shows the 15 generic TLDs in graphical form.

> 表 54-1 展示了当前所有的通用顶级域，描述了它们的用途，并列出了目前管理每个顶级域的中央权威机构。原始顶级域以斜体突出显示（我将 .INT 也计入原始顶级域，因为它的创建时间远早于那些“新”顶级域）。图 54-1 以图形方式展示了这 15 个通用顶级域。

![Figure 54-1: Internet DNS organizational (generic) TLDs / 图 54-1：互联网 DNS 组织型（通用）顶级域](images/fig_54_1.png)

*Figure 54-1: Internet DNS organizational (generic) TLDs.* There are 15 generic TLDs currently defined for the Internet. They are shown here in alphabetical order, with the original TLDs shown in light shading and the new ones added in 2001/2002 in darker shading.

> *图 54-1：互联网 DNS 组织型（通用）顶级域。* 目前为互联网定义了 15 个通用顶级域。图中按字母顺序排列，原始顶级域以浅色阴影显示，2001/2002 年新增的顶级域以深色阴影显示。

![Table 54-1: Internet DNS Organizational (Generic) Top-Level Domains](images/table_54_1.png)
![Table 54-1: Internet DNS Organizational (Generic) Top-Level Domains (continued)](images/table_54_1_cont.png)

> **[Key Concept / 核心概念]** One of the two ways in which the Internet’s DNS name space is divided is using a set of generic TLDs. These TLDs are intended to provide a place for all companies and organizations to be named based on their organization type. There were originally six such domains, but this has been expanded so that there are now 15.
>
> 互联网 DNS 名称空间的两种划分方式之一是使用一组通用顶级域。这些顶级域旨在为所有公司和组织提供一个按组织类型命名的空间。最初此类域有 6 个，但后来经过扩展，目前已有 15 个。

## DNS Geopolitical (Country Code) TLDs and Authorities / DNS 地缘政治型（国家代码）顶级域与权威机构

In theory, the generic TLDs would be sufficient to meet the needs of all the individuals, companies, and groups in the world. This is especially true since .ORG, by definition, is a catchall that can include anyone or anything. Thus, in an ideal world, everyone in the world would have been able to find a place in those simple domains.

> 从理论上讲，通用顶级域足以满足全球所有个人、公司和团体的需求。尤其是 .ORG，按定义它就是一个包罗万象的类别，可以容纳任何人或任何事物。因此，在理想情况下，世界上的每一个人都能在这些简单的域中找到自己的位置。

However, back at the beginning of DNS, its creators recognized that the generic TLDs might not meet the needs of everyone around the world, especially in certain cases. There are several reasons for this:

> 然而，早在 DNS 诞生之初，其创建者就意识到，通用顶级域可能无法满足全球所有人的需求，尤其是在某些特定情况下。原因有以下几点：

- **Americentricism of the Generic Domains** I don’t mean this as a criticism (I’m an American citizen and love my country!). It is indisputable, however, that United States organizations and companies dominate the generic TLDs. This is not surprising, given that the Internet was first developed in the United States, but it still presents a problem for certain groups. For example, if the United States military controls the .MIL domain, where does, say, Great Britain’s military fit into the name space?
  > **通用域的美国中心化**：我这么说并非出于批评（我是美国公民，而且深爱我的国家！）。但无可争辩的是，美国的组织和公司在通用顶级域中占据主导地位。考虑到互联网最初是在美国发展起来的，这并不令人意外，但它确实给某些群体带来了问题。例如，如果美国军方控制着 .MIL 域，那么比如说英国军方应该在名称空间中处于什么位置呢？
- **Language** Most of the generic domains are populated by organizations that primarily do business in English. There are hundreds of languages in the world, however, and it’s easier for the speakers of those tongues if they can more readily locate resources they can understand.
  > **语言**：大多数通用域中的组织主要使用英语开展业务。然而，世界上有数百种语言，如果使用这些语言的人们能够更轻松地找到自己能理解的资源，就会方便得多。
- **Local Control** Countries around the world rarely agree on much, and they certainly differ on how organizations within their nations should have their Internet presence arranged. There was a desire on the parts of many to allow nations to have the ability to set up subsets of the name space for their own use.
  > **本地控制权**：世界各国很少在什么问题上达成一致，它们在本国组织应当如何安排互联网门户这一问题上自然也意见不一。许多人都希望允许各国有能力建立供本国使用的名称空间子集。

For these and other reasons, the Internet’s name space was set up with a set of country code TLDs paralleling the generic ones, sometimes called ccTLDs. I call these geopolitical TLDs, since they are based on geopolitical divisions of the world (similar to the example I used in the overview of the DNS name space in Chapter 53). In this hierarchy, every country of the world is assigned a particular two-letter code as a TLD, with a specific authority put in charge of administering the domain. For example, the ccTLD for Great Britain is .UK, the one for Canada is .CA, and the one for Japan is .JP. The codes often are more meaningful in the local language than in English. For example, Germany’s is .DE, and Switzerland’s is .CH.

> 出于这些及其他原因，互联网的名称空间设立了一组与通用顶级域并行的国家代码顶级域，有时称为 ccTLD。我称其为“地缘政治型”顶级域，因为它们基于世界的地缘政治划分（类似我在第 53 章概述 DNS 名称空间时使用的示例）。在这一层次结构中，世界上的每个国家都被分配了一个特定的双字母代码作为顶级域，并由一个指定的权威机构负责管理该域。例如，英国的 ccTLD 是 .UK，加拿大是 .CA，日本是 .JP。这些代码在当地语言中往往比在英语中更有意义。例如，德国的是 .DE，瑞士的是 .CH。

### Country Code Designations / 国家代码指派

When I said that countries rarely agree on anything, I wasn’t kidding. In fact, they can’t even agree on what’s a country! Real shooting wars have been fought over whether or not a particular territory was independent or part of another nation, and the creators of DNS wanted no part of this sort of controversy. As the IANA website says, “The IANA is not in the business of deciding what is and what is not a country, nor what code letters are appropriate for a particular country.”

> 我说各国很少在任何事情上达成一致，这可不是在开玩笑。事实上，它们甚至连“什么是国家”都无法达成一致！历史上曾为某个特定地区是独立国家还是另一国的一部分而爆发过真枪实弹的战争，DNS 的创建者可不想卷入这类争议。正如 IANA 网站所言：“IANA 不负责决定什么是国家、什么不是国家，也不负责决定某个国家适用哪些代码字母。”

To remain neutral, IANA’s ccTLD codes are taken directly from the standard country abbreviations maintained by the International Organization for Standardization (ISO) in ISO Standard 3166-1. When a country is recognized by the ISO and a code assigned to it on this list, IANA creates it as a TLD. There are presently more than 200 different geopolitical TLDs. You can find the current list of IANA country code TLDs at http://www.iana.org/cctld/cctld-whois.htm.

> 为了保持中立，IANA 的 ccTLD 代码直接取自国际标准化组织（ISO）在 ISO 3166-1 标准中维护的标准国家缩写。只要某个国家获得 ISO 认可并在该列表中分配了代码，IANA 就会为其创建一个顶级域。目前已有超过 200 个不同的地缘政治型顶级域。你可以在 http://www.iana.org/cctld/cctld-whois.htm 找到当前的 IANA 国家代码顶级域列表。

> **[Key Concept / 核心概念]** Due to the limitations of the generic TLDs, a set of country code top-level domains was created. This geopolitical hierarchy allows each nation on earth to set up its own name system based on its own requirements and to administer it in the manner it sees fit. The IANA determines what is a country based on official decisions made by ISO.
>
> 由于通用顶级域存在局限性，人们创建了一组国家代码顶级域。这一地缘政治层次结构允许地球上的每个国家根据自身需求建立名称系统，并按其认为合适的方式加以管理。IANA 依据 ISO 作出的官方决定来认定什么是国家。

### Country Code TLD Authorities / 国家代码顶级域权威机构

Each country has the authority to set up its TLD with whatever internal substructure it chooses; again, this is the power of a hierarchical structure.

> 每个国家都有权按照自己选择的任何内部子结构来设置其顶级域；这再次体现了层次结构的强大之处。

Some countries enforce a further geographical substructure at the lower levels. For example, the .US domain for the United States was originally set up so that all second-level domains were two-letter state abbreviations (this was later changed).

> 一些国家在更低层级强制实行进一步的地理子结构。例如，美国的 .US 域最初规定所有二级域都必须是双字母的州缩写（这一规定后来有所修改）。

Other countries may actually use organizational subdomains within their country code. For example, Great Britain has .CO.UK for companies in the country (like .COM but for the UK only; they left off the M), and .COM.AU is for corporations in Australia.

> 其他国家则可能在其国家代码下使用组织型子域。例如，英国用 .CO.UK 表示本国公司（类似于 .COM，但仅限英国，省去了字母 M），而澳大利亚用 .COM.AU 表示公司企业。

Other countries may not have any particular substructure at all, especially if they are small.

> 还有一些国家（尤其是小国）可能根本不设置任何特定的子结构。

### Leasing/Sale of Country Code Domains / 国家代码域名的出租与出售

Interestingly, some very small countries with recognizable country codes, especially to English speakers, have used their codes for very creative purposes, including selling or renting the name space to enterprising companies.

> 有趣的是，一些非常小的国家拥有容易被辨认（尤其是对英语使用者而言）的国家代码，它们将这些代码用于极具创意的用途，包括将名称空间出售或出租给富有进取心的公司。

A good example is the .TV domain, which technically belongs to the island nation of Tuvalu. Of course, to most people, “TV” means something quite different. Some folks thought that domain names ending in .TV might be popular in the English-speaking world, so they formed a company called The .TV Corporation and negotiated with the government of Tuvalu to use the .TV domain. Today, the authority for this TLD is this corporation, headquartered in California! Similar arrangements can be found with the .CC, .NU, .TO, and other TLDs.

> 一个很好的例子是 .TV 域，从技术上讲它属于岛国图瓦卢（Tuvalu）。当然，对大多数人来说，“TV”的含义截然不同。有些人认为以 .TV 结尾的域名在英语世界可能会很受欢迎，于是成立了一家名为 The .TV Corporation 的公司，并与图瓦卢政府谈判获得了 .TV 域的使用权。如今，该顶级域的权威管理机构正是这家总部位于加利福尼亚州的公司！在 .CC、.NU、.TO 等其他顶级域中也能看到类似的安排。

This serves as a good reminder that the name space is logical and not physical. Obviously, the many computers with .TV names are not actually located on a remote island in the South Pacific. Similarly, if a website ends with .CA, for example, it probably represents a Canadian organization, but that doesn’t necessarily mean the website itself is actually hosted in Canada.

> 这很好地提醒了我们：名称空间是逻辑上的，而非物理上的。显然，众多使用 .TV 域名的计算机并不真正位于南太平洋的某个偏远岛屿上。同样，如果一个网站以 .CA 结尾，它很可能代表一个加拿大组织，但这并不一定意味着该网站本身真的托管在加拿大。

### Drawbacks of the Geopolitical TLDs / 地缘政治型顶级域的缺点

The geopolitical domains have been very popular for certain uses. National governments and other official institutions like to use them, for obvious reasons. Typing www.gov.xx or www.government.xx, where xx is a country code is likely to bring you to the national government website of most countries. Some companies and organizations use the ccTLDs because they allow them to choose a name already taken in the generic hierarchies or simply to express national pride.

> 地缘政治型域名在某些用途上非常受欢迎。各国政府和其他官方机构显然很喜欢使用它们。输入 www.gov.xx 或 www.government.xx（其中 xx 为国家代码），通常就能访问大多数国家的中央政府网站。一些公司和组织使用 ccTLD，是因为这能让它们选用在通用层次结构中已被占用的名称，或者仅仅是为了表达民族自豪感。

For many other companies and organizations, however, the generic TLDs have been much more popular than the country codes. I think the most important reason for this is that organizations are easier to locate using the generic domains.

> 然而，对于许多其他公司和组织而言，通用顶级域远比国家代码顶级域更受欢迎。我认为这其中最重要的原因是：使用通用域更容易找到相关组织。

Here’s a good example of what I mean. In the town near where I live, a new grocery store called Aldi recently opened. I like the store and wanted to learn more about it, so I fired up my web browser and sought out its website. Yes, I could have typed it into a search engine, but like most people, I’m lazy. It was much easier to just enter www.aldi.com into my browser, and lo and behold, up popped the website of Aldi International.

> 下面举一个很好的例子来说明我的意思。在我住处附近的小镇上，最近新开了一家名为 Aldi 的杂货店。我很喜欢这家店，想多了解一些情况，于是打开浏览器查找它的网站。没错，我本可以在搜索引擎里输入店名，但和大多数人一样，我比较懒。直接在浏览器里输入 www.aldi.com 要省事得多，果不其然，Aldi International 的网站立刻就弹了出来。

Now, Aldi is actually headquartered in Germany, and the company does have a website at www.aldi.de as well. But I didn’t know that. I found them easily by going to www.aldi.com, because I didn’t need to know their physical location, and because I know that most large companies have a .COM domain. Of course, being findable is very important, especially for commercial organizations trying to do business.

> 实际上，Aldi 的总部位于德国，该公司也确实拥有 www.aldi.de 这个网站。但我当时并不知道。我通过访问 www.aldi.com 轻松找到了他们，因为我不需要知道他们的物理位置，而且我知道大多数大公司都有一个 .COM 域名。当然，容易被找到这一点非常重要，尤其是对于试图开展业务的商业机构来说。

Another good example is the United States, which has its own country code, .US, in addition to dominating the generic TLDs. The authority in charge of this domain initially chose to make it follow a strict geographical hierarchy, so every domain had to be of the form organization.city.state-code.us. So, to use this part of the name space, a company in Boston must be within the .boston.ma.us domain. That’s very neat and logical, but it makes names both longer and harder to guess than the generic equivalents.

> 另一个很好的例子是美国，它在主导通用顶级域的同时，也拥有自己的国家代码 .US。负责管理该域的权威机构最初决定让它遵循严格的地理层次结构，因此每个域名都必须采用 organization.city.state-code.us 的形式。这样一来，波士顿的一家公司如果使用这部分名称空间，就必须位于 .boston.ma.us 域下。这种设计非常整洁且合乎逻辑，但它使域名比对应的通用域名既更长又更难猜测。

Suppose you wanted to get information on metals giant Alcoa. If you’re in the industry, you might know Alcoa is located in Pittsburgh, but if not, which is easier to find: www.alcoa.pittsburgh.pa.us or www.alcoa.com? Anyone here know how to spell Albuquerque?

> 假设你想获取金属巨头美国铝业（Alcoa）的信息。如果你在这个行业里，可能会知道 Alcoa 位于匹兹堡；但如果不是呢？哪个更容易找到：www.alcoa.pittsburgh.pa.us 还是 www.alcoa.com？在座的有谁知道 Albuquerque 怎么拼写吗？

It is for this reason that the .US domain achieved success in certain segments of society but not in others, especially commercial entities (corporations). The strict hierarchy does have some real advantages, such as avoiding name space conflicts, but its disadvantages were such that the rules were recently relaxed in the .US domain.

> 正因如此，.US 域在社会的某些领域取得了成功，但在另一些领域——尤其是商业实体（公司）——却未能如此。严格的层次结构确实有一些实实在在的优点，例如避免名称空间冲突，但它的缺点也很明显，以至于 .US 域最近放宽了相关规则。

## Public Registration for Second-Level and Lower Domains / 二级域及更低级别域的公共注册

The IANA is in charge of deciding which TLDs exist in the Internet name space, and as such, they are ultimately responsible for all names in the Internet. The entire point of the authority hierarchy, however, is that IANA should not be responsible for the whole name space. So, while IANA maintains control over certain TLDs, such as .INT and .ARPA, control for managing the others is delegated to secondary authorities for each TLD.

> IANA 负责决定互联网名称空间中存在哪些顶级域，因此它对互联网上的所有名称负有最终责任。然而，设立权威层次结构的全部意义就在于，IANA 不应当独自承担整个名称空间的管理工作。所以，虽然 IANA 保留了对 .INT 和 .ARPA 等特定顶级域的控制权，但其余顶级域的管理权则被委派给各自对应的二级权威机构。

Just as IANA had the choice of how to delegate authority to the subdomains of the root domain, the organization in charge of each TLD gets to make the same decision about how second-level domains are to be created under the TLD.

> 正如 IANA 可以选择如何将权威委派给根域的子域一样，负责每个顶级域的组织也可以作出同样的决定，即如何在该顶级域下创建二级域。

In many TLDs, especially the generic ones, second-level domains are assigned directly to individuals or organizations. For example, a company named XYZ Industries might want to get the domain xyzindustries.com.

> 在许多顶级域中（尤其是通用顶级域），二级域直接分配给个人或组织。例如，一家名为 XYZ Industries 的公司可能会想获取 xyzindustries.com 这个域名。

In other TLDs, second-level domains are set up in a particular structure, like the state codes used in the .US domain. There, you need to go down more levels, but eventually you get to the point where companies and people register their own domains. For example, in the .US domain, XYZ Industries might want to register xyz.phoenix.az.us if it were headquartered in Phoenix.

> 在其他一些顶级域中，二级域则是按照特定结构设置的，比如 .US 域中使用的州代码。在那里，你需要再往下走更多层级，但最终还是会到达公司和个人注册自己域名的那一层。例如，如果 XYZ Industries 的总部位于菲尼克斯，它在 .US 域中可能会想注册 xyz.phoenix.az.us。

This transition point between the authorities granted responsibility for parts of the name space and the regular people and groups who want to get names is important. A process of public registration had to be established to allow such name assignment to occur in a consistent and manageable way. This was not that difficult to accomplish back when the original generic TLDs and country code TLDs were first created. The Internet was quite small, and it made sense to just have the authority in charge of each TLD perform registrations within that TLD. This ensured that there was no duplication of names within a TLD with a minimum of fuss.

> 在被授予部分名称空间管理职责的权威机构与想要获取名称的普通民众和团体之间，这一过渡点非常重要。必须建立一套公共注册流程，以使此类名称分配能够以一致且可管理的方式进行。在最初创建原始通用顶级域和国家代码顶级域时，做到这一点并不太难。当时的互联网规模还很小，直接由负责每个顶级域的权威机构在该顶级域内执行注册是很合理的。这样既能确保顶级域内不会出现重名，又省去了许多麻烦。

### Registration Authority / 注册机构

For very important generic TLDs such as .COM, .NET, and .ORG, the authority in charge of registration was the Internet Network Information Center (the InterNIC). The InterNIC was set up as a service administered by the United States government, who later granted the contract to manage it to Network Solutions Inc. (NSI). NSI was eventually purchased by VeriSign, who later spun it off as a separate venture. (Things change quickly in the networking world!)

> 对于 .COM、.NET 和 .ORG 等非常重要的通用顶级域，负责注册的机构是互联网网络信息中心（InterNIC）。InterNIC 最初是作为一项由美国政府管理的服务而设立的，后来美国政府将管理合同授予了 Network Solutions Inc.（NSI）。NSI 最终被 VeriSign 收购，后者随后又将其分拆为一家独立企业。（网络世界变化真是快啊！）

NSI single-handedly performed all registrations within the .COM, .NET, and .ORG TLDs for many years. The popularity of the original generic TLDs, however, led to an explosion in demand for name registration in these domains in the 1990s. Having a single company in charge of registration led to this becoming another bottleneck in the Internet’s Domain Name System. There were also many folks who didn’t like the lack of accountability and competition that came with having a single monopoly in charge of registration. The InterNIC could set its own price and originally charged $35 per year per domain name, then later $50 per year.

> 多年来，NSI 独自承担了 .COM、.NET 和 .ORG 顶级域内的所有注册工作。然而，原始通用顶级域的普及导致 20 世纪 90 年代这些域的注册需求呈爆炸式增长。由单一公司负责注册使得这一环节成为互联网域名系统中的又一个瓶颈。此外，许多人也不喜欢由单一垄断机构负责注册所带来的缺乏问责机制和缺乏竞争的问题。InterNIC 可以自行定价，最初每个域名每年收费 35 美元，后来涨到了每年 50 美元。

In the late 1990s, responsibility for name registration was given to ICANN. The registration process was deregulated, to borrow a term referring to removal of monopolies from industries like power generation. As of December 1999, there was still a single authority with overall responsibility for each TLD, including .COM, .NET, and .ORG.

> 20 世纪 90 年代末，名称注册的职责移交给了 ICANN。借用一个用于描述电力等行业打破垄断的术语来说，注册流程“放松了管制”。截至 1999 年 12 月，包括 .COM、.NET 和 .ORG 在内的每个顶级域仍然由单一权威机构承担总体责任。

Today, NSI is still the authority running .COM and .NET. However, it isn’t the only organization that registers names within these TLDs. It further delegates registration authority to a multitude of other companies, called accredited registrars. Any registrar can register names within the TLD(s) for which they are accredited.

> 如今，NSI 仍然是运营 .COM 和 .NET 的权威机构。不过，它不再是唯一在这些顶级域内注册名称的组织。它将注册权限进一步委派给了众多其他公司，这些公司被称为“经认证的注册商”（accredited registrar）。任何注册商都可以在其获得认证的顶级域内注册名称。

### Registration Coordination / 注册协调

Naturally, coordination becomes much more of a concern when you have multiple companies registering names in a TLD. A special set of technical and administrative procedures is followed to ensure that there are no problems, such as two registrars trying to grab a name at the same time.

> 自然地，当有多家公司同时在一个顶级域内注册名称时，协调工作就变得至关重要。系统遵循一套专门的技术与行政程序，以确保不会出现诸如两家注册商同时抢注同一名称之类的问题。

The system has worked well, and those who wish to use TLDs where competition exists now can choose from a variety of registering companies. The most noticeable result of this was also the most predictable one: the cost of registering a domain name in the deregulated generic TLDs is usually much lower than the fees originally charged by the InterNIC.

> 这套系统运行良好，如今那些希望使用引入竞争的顶级域的人可以从众多注册商中进行选择。其中最显著、也是最容易预见的结果是：在放松管制的通用顶级域中注册域名的费用，通常远低于 InterNIC 最初收取的费用。

Once a company, individual, or organization has a registered lower-level domain, he/she/it becomes the authority for that domain. Use of the domain then becomes private, but depending on how the domain is used, further public name registration may be required. See the discussion of private registration, near the end of this chapter, for more information.

> 一旦某家公司、个人或组织成功注册了一个较低层级的域，他/她/它就成为了该域的权威机构。此后该域的使用便转为私有性质，但根据该域的具体用途，可能仍需要进一步的公共名称注册。有关更多信息，请参阅本章末尾关于私有注册的讨论。

## DNS Public Registration Disputes and Dispute Resolution / DNS 公共注册争议与争议解决

The Internet started off as a medium for research into networking, evolved into a system for interconnecting scientists, and ended up as a global communications tool used by just about everyone. As part of this evolution, the Internet also became a very important part of how business is done in the world. Money started to come into the Internet picture in the early 1990s, and just a few short years later, its impact on the Internet was so significant that the growth of the stock market to dizzying heights in the late 1990s is now often called “the Internet bubble.”

> 互联网最初是用于网络研究的媒介，随后演变为连接科学家的系统，最终成为几乎人人都在使用的全球通信工具。作为这一演变的一部分，互联网也成为全球商业运作中至关重要的一环。资金在 20 世纪 90 年代初开始涌入互联网领域，短短几年后，它对互联网的影响就已如此巨大，以至于 90 年代末股市飙升至令人眩晕的高度，如今常被称为“互联网泡沫”。

### Public Registration Disputes / 公共注册争议

Unfortunately, the increasing importance of the Internet to commercial interests crashed headlong into the noncommercial original design of Internet technology, and nowhere was this more evident than in DNS. Since there were only a few generic TLDs, each name within a TLD had to be unique, and humans are often confrontational creatures, it didn’t take long before arguments broke out over who should be able to use what name and why. And, of course, from there, it didn’t take long before lawsuits and other unpleasantries were common.

> 不幸的是，互联网对商业利益日益增长的重要性与互联网技术最初的非商业性设计正面相撞，而这一点在 DNS 中表现得最为明显。由于通用顶级域数量寥寥无几，每个顶级域内的名称又必须唯一，再加上人类往往好争斗，很快便围绕“谁应该有权使用哪个名称以及为什么”爆发了争执。当然，由此发展下去，诉讼和其他令人不快的事情很快也变得屡见不鲜。

There are a surprising number of significant problems associated with public registration of domain names:

> 与域名公共注册相关的重大问题数量多得令人惊讶：

- **Corporate Name Conflicts** The .COM domain is for corporations, but many corporations have the same name. The ACME Furniture Company, the ACME Restaurant Supply Corporation, and ACME Footwear, Inc., probably all would like to have the acme.com domain. But there can be only one such domain within .COM. (These are fictional examples; acme.com is actually owned by an organization called Acme Labs.)
  > **公司名称冲突**：.COM 域面向公司企业，但许多公司拥有相同的名称。ACME Furniture Company、ACME Restaurant Supply Corporation 和 ACME Footwear, Inc. 可能都想拥有 acme.com 这个域名，但在 .COM 下只能有一个这样的域名。（这些是虚构的例子；acme.com 实际上由一个名为 Acme Labs 的组织拥有。）
- **Corporate/Individual/Small Business Name Conflicts** There are many corporations that have names similar to or even identical to the names of individuals, leading to potential conflicts. For example, suppose your first name is Wendy and you own a small fabric store called Wendy’s Fabrics. But you are Internet savvy and decide you want to register wendys.com as soon as you hear about the Internet in 1993. Then this big hamburger chain comes along and has a problem with that.
  > **公司/个人/小企业名称冲突**：许多公司的名称与个人姓名相似甚至完全相同，这会导致潜在冲突。例如，假设你的名字叫 Wendy，你经营着一家名为 Wendy’s Fabrics 的小型布料店。你颇具互联网意识，在 1993 年一听说互联网就决定注册 wendys.com。接着，某家大型汉堡连锁店出现了，并对你拥有这个域名表示不满。

> **[Note / 注意]** To my knowledge, no such issue arose with respect to Wendy’s, but there actually was a widely publicized case that shows just how recently most corporations were out of the loop with respect to domain naming. In 1994, a writer for Wired magazine was astonished to find that the mcdonalds.com domain name was unregistered! To show just how unregulated the registration process was, he registered it himself, and caused a bit of a stir as a result. The Golden Arches folks eventually acquired the domain from him in an amicable arrangement, where he relinquished the name and they made a donation to charity.
>
> 据我所知，Wendy’s 并没有发生过这样的纠纷，但确实曾有过一个广为人知的案例，足以说明大多数公司直到不久前才意识到域名的重要性。1994 年，《连线》（Wired）杂志的一名撰稿人惊讶地发现 mcdonalds.com 这个域名居然还没被注册！为了展示当时的注册流程是多么缺乏监管，他自己把这个域名注册了下来，结果引起了一场小小的轰动。“金拱门”（麦当劳）方面最终通过友好协商从他手中拿回了该域名：他放弃域名，而麦当劳向慈善机构捐了一笔款。

- **Corporate Warfare** A particularly ugly type of conflict is when companies intentionally try to take business from each other by registering names that have nothing to do with their own companies. An example would be if Burger King had tried to register mcdonalds.com and use it to advertise Burger King products. (Which they didn’t do, I might add, so please nobody sue me!) Another example is when companies try to use alternate TLDs, such as registering burgerking.org to confuse people trying to find burgerking.com. In fact, many companies have taken the step of registering their names in many different TLDs to prevent this sort of thing from happening.
  > **企业商战**：一种尤为丑陋的冲突类型是，某些公司故意注册与自己毫无关系的名称，企图抢夺竞争对手的生意。例如，假设汉堡王（Burger King）试图注册 mcdonalds.com 并用它来宣传汉堡王的产品。（我要补充一句，他们并没有这么做，所以请别告我！）另一个例子是某些公司试图利用其他顶级域，例如注册 burgerking.org 来混淆试图查找 burgerking.com 的用户。事实上，许多公司都已经采取措施，在多个不同的顶级域下注册自己的名称，以防此类事件发生。
- **Cybersquatting** Some ambitious (to choose a nice term) individuals, recognizing early on the potential value of certain names, registered large volumes of names with the hopes of reselling them. Many people condemned this as exploitative, and the term cybersquatting was created to refer to this type of activity. Unfortunately, a lot of money was made this way, and there are many domain names that, to this day, cannot be used because they have been reserved indefinitely by people or individuals who will never use them.
  > **域名抢注（Cybersquatting）**：一些颇具“抱负”（姑且挑个好听点的词）的人很早就意识到了某些名称的潜在价值，于是大量注册域名以期转售牟利。许多人谴责这种行为是剥削性的，并创造了“域名抢注”（cybersquatting）一词来指代此类活动。不幸的是，有人靠这种方式赚了大钱，而且直到今天，仍有许多域名因为被永远不会使用它们的人无限期占着而无法被利用。
- **Deceptive Naming Practices** Another type of somewhat diabolic creativity has been displayed by people who seek to take advantage of the inability of some of us to spell. For example, if you were a competitor of a large company called Superb Transceivers Inc., which registered superbtransceivers.com, you might register superbtranscievers.com and redirect traffic from there to your own domain. Another example takes advantage of the common mix-up between the letter O and 0 (zero). For example, a software company once registered micros0ft.com, much to the chagrin of the Redmond, Washington software giant.
  > **欺骗性命名行为**：还有一些人展现出了某种带点恶意的“创造力”，专门利用我们当中某些人容易拼错单词的弱点。例如，如果你是一家名为 Superb Transceivers Inc. 的大公司的竞争对手，该公司注册了 superbtransceivers.com，你可能会去注册 superbtranscievers.com（把 ei 拼错为 ie），并将来自该域名的流量重定向到你自己的域。另一个例子是利用字母 O 和数字 0 之间常见的混淆。例如，曾有一家软件公司注册了 micros0ft.com，令这家位于华盛顿州雷德蒙德的软件巨头大为恼火。

Incidentally, it was all this nonsense that led, in part, to the clamor for new generic TLDs. Even though the more complicated schemes used by TLDs like .US are not very popular, they have a huge advantage over the generic domains. Since all these registrations are geographic, there are far fewer conflicts. For example, the ACME Furniture Company might use acme.seattle.wa.us, the ACME Restaurant Supply Corporation might have acme.mendocino.ca.us, and ACME Footwear, Inc., could go with acme.anchorage.ak.us. A dispute would arise only when organizations have the same name and also are in the same state and town. You could still have three Joe’s Pizza Parlors in Chicago duke it out, but it’s not likely to be a problem for big companies.

> 顺便一提，正是所有这些荒唐事在一定程度上引发了人们对新增通用顶级域的呼吁。尽管像 .US 这样的顶级域所使用的更复杂方案不太受欢迎，但它们相比通用域有一个巨大的优势：由于所有注册都基于地理位置，冲突要少得多。例如，ACME Furniture Company 可以使用 acme.seattle.wa.us，ACME Restaurant Supply Corporation 可以使用 acme.mendocino.ca.us，而 ACME Footwear, Inc. 则可以使用 acme.anchorage.ak.us。只有当多个组织不仅名称相同，而且还位于同一个州和同一个城镇时，才会产生争议。芝加哥的三家 Joe’s Pizza Parlor 可能还是得一决高下，但对大公司来说这通常不太会成为问题。

### Methods of Registration Dispute Resolution / 注册争议解决方法

So, how do we resolve these situations? As the saying goes, it can be done either the easy way or the hard way. Here are some methods that have been used for dispute resolution:

> 那么，我们该如何解决这些情况呢？俗话说，要么走简单的路，要么走艰难的路。以下是几种曾用于解决争议的方法：

- **Domain Name Sharing** Sometimes, the antagonists agree on a productive solution. One particularly constructive idea is to agree to share the domain name. For example, the three different ACME companies could each create their own more specifically named domains, such as acmefurniture.com, acmerestaurantsupply.com, and acmefootwear.com. Then they might agree to have the www.acme.com registered to nobody, by having one company register it and not use it for anything. Even better, they could set it up with a simple web page that says the domain is shared, with a link to the three sites. Unfortunately, it seems grade school children understand the concept of sharing better than most corporate executives do, so this type of resolution is rare.
  > **域名共享**：有时，对立双方会就一个富有成效的解决方案达成一致。一个尤为具有建设性的想法是同意共享该域名。例如，三家不同的 ACME 公司可以各自创建名称更具体的域名，如 acmefurniture.com、acmerestaurantsupply.com 和 acmefootwear.com。然后，它们可以约定让 www.acme.com 不专属于任何一方，由其中一家公司注册但不用作他途。更好的做法是在该域名下搭建一个简单的网页，说明此域名为共享域名，并提供指向这三个网站的链接。遗憾的是，看起来小学生似乎比大多数企业高管更懂得“分享”的概念，因此这种解决方式十分罕见。
- **Domain Name Purchase** Another option is purchase. If a big company wants a domain name already registered by an individual or a small business, it will often just purchase the name, as this is the easiest thing to do. During the height of the Internet mania, there were domain names that sold for millions of dollars—just for the right to use the name! Many cybersquatters and other speculators got rich selling names.
  > **域名购买**：另一种选择是购买。如果一家大公司想要某个已被个人或小企业注册的域名，它往往会直接买下该名称，因为这是最省事的做法。在互联网狂热达到顶峰时期，曾有域名以数百万美元的天价成交——仅仅是为了获得该名称的使用权！许多域名抢注者和其他投机者靠倒卖域名发了大财。
- **Litigation** Often, the combatants don’t play nice, and the usual occurs: threats, intimidation, lawsuits, and so forth. Sometimes, a letter from a lawyer is enough to resolve the issue, especially when some poor individual owning a website gets threatened with legal action by a large company—this has happened many times. However, often the disagreeing parties stick to their guns, especially if two companies lock horns and their lawyers refused to back down. Usually, the matter then ends up in the courts, where it is eventually resolved one way or the other. Usually, claims of trademark infringement would be used by a company challenging a prior domain name registration.
  > **诉讼**：争执双方往往不会好好相处，于是老一套戏码便会上演：威胁、恐吓、起诉等等。有时，一封律师函就足以解决问题，尤其是当某个可怜的个人网站所有者遭到大公司的法律威胁时——这种情况已经发生过很多次。不过，争议双方往往会各执己见，特别是当两家公司针锋相对且双方律师都不肯退让时。通常，事情最终会闹上法庭，以某种方式得到裁决。通常情况下，挑战先前域名注册的公司会以商标侵权作为主张依据。

### The Uniform Domain Name Dispute Resolution Policy / 统一域名争议解决政策

Lawsuits are expensive and time-consuming, so there was a desire that some other mechanism exist for resolving these conflicts as well. Since the authority for each TLD controls what happens within it, it also has the right to create its own policies for how to deal with these sorts of issues. For the generic TLDs, the original registering authority, the InterNIC, had a dispute resolution policy that allowed people with a complaint to challenge a domain name registration if they had a trademark interest in that name. The policy was controversial for a number of reasons, not the least of which because it led to some domain names being successfully challenged, even if there was no proof of trademark infringement.

> 诉讼既昂贵又耗时，因此人们希望能有其他机制来解决这些冲突。由于每个顶级域的权威机构控制着该域内的一切事务，它也有权制定自己的政策来处理这类问题。对于通用顶级域，最初的注册机构 InterNIC 曾制定过一项争议解决政策：如果投诉人对某个名称拥有商标权益，就可以对相应的域名注册提出质疑。该政策因多种原因而备受争议，其中一个重要原因是，它导致某些域名在没有商标侵权证据的情况下也被成功挑战。

The current authority for the generic TLDs, IANA/ICANN, created a new Uniform Domain Name Dispute Resolution Policy (UDRP) in 1999, to better handle domain name conflicts. This policy specifies a procedure whereby a company that has a valid trademark can challenge a domain name if it infringes on the trademark, is confusingly similar to it, or was registered by someone else in bad faith. At the same time, it also lists ways that the original registrant can prove that the registration is valid and should be maintained. This new system eliminates many of the problems associated with public registration of domain names—such as deceptive naming, corporate warfare, and cybersquatting—while not automatically allowing a second-comer to shut down a legitimate domain.

> 通用顶级域目前的权威机构 IANA/ICANN 于 1999 年制定了新的《统一域名争议解决政策》（UDRP），以更好地处理域名冲突。该政策规定了一套程序：如果某个域名侵犯了有效商标、与该商标构成令人混淆的近似，或被他人恶意注册，拥有该有效商标的公司即可对该域名提出异议。与此同时，它也列出了原注册人可以证明其注册合法有效并应予保留的途径。这一新制度消除了许多与域名公共注册相关的问题——如欺骗性命名、企业商战和域名抢注——同时又不会让后来者轻而易举地关停一个合法的域名。

## DNS Name Space Administrative Hierarchy Partitioning: DNS Zones of Authority / DNS 名称空间管理层次划分：DNS 权威区域

I explained earlier in this chapter that the DNS name space is arranged in a hierarchy and that there is also a hierarchy of authorities that is related to that hierarchical name structure. However, the two hierarchies are not exactly the same. If they were the same, we would need a separate authority for every domain at every level of the tree, and that’s something we are very unlikely to want to have everywhere in the structure.

> 本章前面我解释过，DNS 名称空间是按层次结构排列的，并且存在一个与该层次化名称结构相关的权威层次结构。然而，这两个层次结构并不完全相同。如果它们完全相同，那么我们就需要为树中每一层的每个域都设立一个独立的权威机构，而我们几乎不可能希望在结构中的每一处都这样做。

At the very top levels of the DNS tree, it seems reasonable that we might want to designate a separate authority at each level of the structure. Consider the geopolitical name hierarchy; IANA/ICANN manages the root domain, but each of the ccTLDs is managed by a distinct national authority.

> 在 DNS 树的最顶层，为结构的每一层指定独立的权威机构似乎是合理的。以地缘政治名称层次结构为例：IANA/ICANN 管理根域，而每个 ccTLD 则由各自独立的国家权威机构管理。

However, when we get to the lower levels of the structure, it is often inconvenient or downright impossible to have each level correspond to a separate authority. As an example, let’s suppose you are in charge of the Googleplex University IT department, which runs its own DNS servers for the googleplex.edu domain. Suppose there were only two schools at this university, teaching fine arts and computer science. Suppose also that the name space for the computers were divided into three subdomains: finearts.googleplex.edu, compsci.googleplex.edu, and admin.googleplex.edu (for central administrative functions, including the IT department itself).

> 然而，当来到结构的较低层级时，让每一层都对应一个独立的权威机构往往很不方便，甚至根本不可能。举个例子，假设你负责 Googleplex 大学的 IT 部门，该部门为 googleplex.edu 域运行着自己的 DNS 服务器。假设这所大学只有两个学院，分别教授美术和计算机科学。再假设这些计算机的名称空间被划分为三个子域：finearts.googleplex.edu、compsci.googleplex.edu 和 admin.googleplex.edu（用于中央行政职能，包括 IT 部门自身）。

Most likely, you don’t want or need the Fine Arts department running its own DNS servers. The same is likely true of the administration machines. However, it’s possible that the Computer Science department does want to run its own DNS servers, because this department probably has many more computers than the other departments, and the staff might use running a DNS server as part of the curriculum.

> 很有可能，你既不希望也不需要美术系自己运行 DNS 服务器。行政部门的机器可能也是如此。不过，计算机科学系倒有可能确实想运行自己的 DNS 服务器，因为该系拥有的计算机数量可能远多于其他系，而且教职员工可能会把运行 DNS 服务器作为课程教学的一部分。

In this case, you might want yourself, the administrator for googleplex.edu, to maintain authority for the finearts.googleplex.edu and admin.googleplex.edu subdomains and everything within them, while delegating authority for compsci.googleplex.edu to whomever in the Computer Science department is designated for the task. DNS is specifically designed to allow these divisions between the name hierarchy and the authority structure to be created.

> 在这种情况下，作为 googleplex.edu 的管理员，你可能希望自己继续保留对 finearts.googleplex.edu 和 admin.googleplex.edu 子域及其内部所有内容的权威管理权，同时将 compsci.googleplex.edu 的管理权委派给计算机科学系指定的负责人。DNS 正是专门设计用来允许在名称层次结构与权威结构之间进行这类划分的。

### Methods of Dividing a Name Space into Zones of Authority / 将名称空间划分为权威区域的方法

The complete DNS name structure is divided by making cuts (as RFC 1034 calls them) between adjacent nodes to create groups of contiguous nodes in the structure. Each group is called a zone of authority, or more commonly, just a zone. Each zone is usually identified by the domain name of the highest-level node in the zone; that is, the one closest to the root. The zones in DNS are by definition non-overlapping—every domain or subdomain is in exactly one zone. The division of the name space into zones can be made in an arbitrary way. At one extreme, we could place a cut between every node, and thereby divide the entire name space so each domain (and subdomain, and so on) was a separate zone. If we did this, the name hierarchy and authority hierarchy would indeed be the same for the entire DNS tree. At the other end of the scale, we could use no cuts at all, defining a single zone encompassing the entire DNS structure. This would mean the root was the authority for the entire tree.

> 完整的 DNS 名称结构是通过在相邻节点之间进行“切割”（cut，这是 RFC 1034 中的叫法）来划分的，从而在结构中形成若干组连续的节点。每一组称为一个“权威区域”（zone of authority），或者更常简称为“区域”（zone）。每个区域通常由该区域内最高层级节点（即最接近根的节点）的域名来标识。按定义，DNS 中的区域互不重叠——每个域或子域都恰好属于一个区域。名称空间划分为区域的方式可以是任意的。在一个极端情况下，我们可以在每两个节点之间都进行切割，从而将整个名称空间划分为每个域（以及子域等）各自成为一个独立区域。如果这样做，整个 DNS 树的名称层次结构与权威层次结构就确实完全一致了。在另一个极端情况下，我们完全不进行任何切割，只定义一个涵盖整个 DNS 结构的单一区域。这意味着根域是整棵树的权威机构。

Of course in practice, neither of these methods is particularly useful, as neither reflects how the real-world administration of DNS works. Instead, we generally divide the name structure in a variety of places, depending on the needs of different parts of the name space. There are many cases where we might want to create a subdomain that is responsible for its own DNS server operation; there are others where we might not want to do that. The significance of a cut in the name hierarchy is that making such a cut represents, in essence, a declaration of DNS independence by the node below the cut from the one above the cut.

> 当然，在实践中，这两种方法都不太有用，因为它们都没有反映出 DNS 在现实世界中的实际管理方式。相反，我们通常会根据名称空间不同部分的需要，在多个不同的位置对名称结构进行划分。在很多情况下，我们可能希望创建一个自行负责 DNS 服务器运维的子域；而在另一些情况下，我们可能并不想这样做。在名称层次结构中进行切割的意义在于，从本质上讲，这样的切割代表了切割线下方节点相对于上方节点的一次“DNS 独立宣言”。

Returning to our example, if googleplex.edu is in charge of its own DNS servers, then there would be a cut in the name space between googleplex.edu and .EDU at the next-higher level. This means that the DNS server for .EDU is no longer in charge of DNS for the googleplex.edu domain; instead, either the university itself or someone hired as a third party must provide DNS for it. In this case, we are assuming the folks at Googleplex U. themselves run their own DNS. Without making any other cuts, the googleplex.edu domain would be a single zone containing everything below that name, including both finearts.googleplex.edu and compsci.googleplex.edu.

> 回到我们的例子：如果 googleplex.edu 自行负责其 DNS 服务器，那么在名称空间中，googleplex.edu 与其上一级的 .EDU 之间就会有一条切割线。这意味着 .EDU 的 DNS 服务器不再负责 googleplex.edu 域的 DNS；相反，必须由该大学自己或聘请的第三方来为它提供 DNS 服务。在这里，我们假设 Googleplex 大学的人员自行运行他们的 DNS。如果不作其他切割，googleplex.edu 域将成为一个单一区域，包含该名称之下的所有内容，既包括 finearts.googleplex.edu 也包括 compsci.googleplex.edu。

In our example, however, we would make another cut, between googleplex.edu and compsci.googleplex.edu. This, in effect, liberates compsci.googleplex.edu, allowing its administrators to be in charge of their own DNS server. In doing this, we end up with two distinct zones: one encompassing googleplex.edu, finearts.googleplex.edu, and admin.googleplex.edu (and everything underneath them) and another for compsci.googleplex.edu (and everything below it). This is illustrated in Figure 54-2.

> 然而在我们的例子中，我们还要在 googleplex.edu 和 compsci.googleplex.edu 之间再切一刀。这实际上“解放”了 compsci.googleplex.edu，使其管理员能够负责自己的 DNS 服务器。这样一来，我们最终得到了两个不同的区域：一个涵盖 googleplex.edu、finearts.googleplex.edu 和 admin.googleplex.edu（及其下方的所有内容），另一个涵盖 compsci.googleplex.edu（及其下方的所有内容）。如图 54-2 所示。

### The Impact of Zones on Name Resolution: Authoritative Servers / 区域对名称解析的影响：权威服务器

The concept of zones is critical to understanding how DNS name servers work, and therefore, how name resolution is performed. All of the information about the subdomains and individual devices in the zone is represented using a set of resource records stored on a DNS name server. Usually, this name server is associated with the highest-level domain name in the zone. A name server that contains the definitive information for the zone is said to be authoritative for the zone.

> 区域的概念对于理解 DNS 名称服务器如何工作，以及名称解析如何执行至关重要。关于区域内子域和各个设备的所有信息，都通过存储在 DNS 名称服务器上的一组资源记录来表示。通常，该名称服务器与区域中最高层级的域名相关联。包含某一区域最终权威信息的名称服务器，被称为该区域的“权威服务器”（authoritative server）。

![Figure 54-2: DNS zones of authority / 图 54-2：DNS 权威区域](images/fig_54_2.png)

*Figure 54-2: DNS zones of authority.* Cuts can be made between nodes in the DNS name tree to create an arbitrary hierarchy of name authorities. This example shows the DNS tree branch for googleplex.edu, with each zone indicated using a different shading. IANA/ICANN is responsible for the root domain, and a separate authority named Educause takes care of .EDU. The third zone covers much of googleplex.edu, except that a cut has been made between googleplex and compsci to create an independent zone of authority for compsci.googleplex.edu.

> *图 54-2：DNS 权威区域。* 可以在 DNS 名称树的节点之间进行切割，以创建任意的名称权威层次结构。此示例展示了 googleplex.edu 的 DNS 树分支，每个区域均用不同的阴影表示。IANA/ICANN 负责根域，名为 Educause 的独立权威机构负责管理 .EDU。第三个区域涵盖了 googleplex.edu 的大部分内容，只是在 googleplex 和 compsci 之间进行了一次切割，从而为 compsci.googleplex.edu 创建了一个独立的权威区域。

An authoritative server for a zone is one that maintains the official information about the zone, and the one that is ultimately responsible for providing name resolution information about it. We’ll discuss this in the section on DNS servers and name resolution in Chapter 56.

> 某一区域的权威服务器是指维护该区域官方信息的服务器，也是最终负责提供该区域名称解析信息的服务器。我们将在第 56 章关于 DNS 服务器与名称解析的部分中对此进行讨论。

> **[Key Concept / 核心概念]** The DNS name registration hierarchy is divided into regions called zones of authority. Each zone represents an area that is administered independently and consists of a contiguous segment of the DNS name tree.
>
> DNS 名称注册层次结构被划分为称为“权威区域”的多个区域。每个区域代表一个独立管理的范围，并由 DNS 名称树中的一个连续片段组成。

Every DNS zone has a set of authoritative servers, which are usually a pair called the primary (or master) and secondary (or slave) servers. However, it is also possible for a single DNS name server to be authoritative for more than one zone.

> 每个 DNS 区域都有一组权威服务器，通常是一对服务器，分别称为主服务器（primary/master）和辅服务器（secondary/slave）。不过，单一 DNS 名称服务器也可以同时充当多个区域的权威服务器。

As mentioned earlier, it is not always necessary for the actual owner of a domain to provide DNS services for it. Very often, especially for the domains owned by small businesses or individuals, DNS services are provided by a third party, often an ISP. For example, I have had pcguide.com registered as a domain since 1997, but my long-time web-hosting provider, pair Networks, has provided DNS services for me since the beginning. This means that pair’s DNS servers in the pair.com hierarchy are responsible for pcguide.com. They are also responsible for many other domains for the company’s customers.

> 如前所述，域的实际所有者并不一定总是需要亲自为其提供 DNS 服务。很多时候（尤其是对于小企业或个人拥有的域），DNS 服务由第三方提供，通常是 ISP。例如，我自 1997 年起就注册了 pcguide.com 这个域名，但我长期使用的网站托管服务商 pair Networks 从一开始就为我提供 DNS 服务。这意味着位于 pair.com 层次结构中的 pair 公司 DNS 服务器负责管理 pcguide.com。它们同时也负责管理该公司客户的许多其他域名。

## DNS Private Name Registration / DNS 私有名称注册

We have now reviewed the hierarchical nature of the DNS name space and the authority structure that administers it. Name registration begins with the generic and country code TLDs within the root of the name hierarchy, then proceeds to second-level domains within the TLDs and then lower-level subdomains below those. As we progress down the name tree, we move from the most general, public authority (IANA/ICANN, which runs all of DNS), through the high-level TLD authorities, and eventually down to the level of individual organizations, corporations, and individuals.

> 至此，我们已经回顾了 DNS 名称空间的层次化特性以及管理它的权威结构。名称注册始于名称层次结构根下的通用顶级域和国家代码顶级域，随后进入顶级域下的二级域，再往下是更低层级的子域。随着我们沿着名称树向下移动，管理权从最通用、最公开的权威机构（管理整个 DNS 的 IANA/ICANN）经过高层级的顶级域权威机构，最终下沉到各个组织、公司和个人层面。

This dividing line between public authorities and private authorities occurs in many different places in the name structure. Wherever it does occur, below that line, responsibility for the domain becomes that of the organization that registered it. The organization can further subdivide the name space, granting parts of it to other organizations, or even reselling it. Alternatively, an organization may decide to use the name space to create a purely internal structure. I call this private name registration, in contrast to the public name registration described earlier in this chapter.

> 公共权威机构与私有权威机构之间的这条分界线，会出现在名称结构中的许多不同位置。无论它出现在哪里，在该分界线以下，域的管理责任就归属于注册该域的组织。该组织可以进一步细分名称空间，将其中部分授予其他组织，甚至进行转售。或者，该组织也可以决定利用该名称空间来创建纯粹的内部结构。我称之为“私有名称注册”（private name registration），以区别于本章前面所描述的公共名称注册。

For example, if a company called XYZ Industries registers xyzindustries.com, that company becomes the owner of not just that domain name, but any subdomain structure or named items within it that the company may choose to create. This is the beauty and power of authority delegation and the hierarchical structure. The company has an important decision to make, however: whether they want to create names that are part of the global DNS name structure or use names within the structure purely privately.

> 例如，如果一家名为 XYZ Industries 的公司注册了 xyzindustries.com，那么该公司不仅成为这个域名的所有者，还拥有它在该域内可能选择创建的任何子域结构或命名项。这就是权威委派和层次结构的妙处与威力所在。不过，该公司需要做出一个重要决定：他们是希望创建属于全球 DNS 名称结构的名称，还是仅将该结构内的名称用于纯粹的私有用途。

### Using Publicly Accessible Private Names / 使用可公开访问的私有名称

If an organization’s administrators want names within their domain to be part of the global DNS name structure, they must perform the work required to properly set up and manage these names so they fit into DNS. The most common example is creating a public World Wide Web server. Most companies name such servers beginning with www, so XYZ Industries would probably wish to have the name www.xyzindustries.com for its web server address.

> 如果一个组织的管理员希望其域内的名称成为全球 DNS 名称结构的一部分，就必须完成必要的工作，正确地设置和管理这些名称，使其融入 DNS。最常见的例子是创建一个公开的万维网（World Wide Web）服务器。大多数公司会用 www 开头来命名此类服务器，因此 XYZ Industries 可能会希望将其 Web 服务器地址命名为 www.xyzindustries.com。

Obviously, the XYZ Industries owners want and need anyone on the Internet to be able to locate this server. Thus, even though they have private control of the xyzindustries.com domain, and own the name www.xyzindustries.com, they must follow proper procedures for ensuring that DNS resource records are set up for their www subdomain so everyone on the Internet can find it. They may do this themselves, if they run their own DNS servers, or may have an ISP or other third party do it for them, as described earlier.

> 显然，XYZ Industries 的所有者希望并且需要互联网上的任何人都能找到这台服务器。因此，尽管他们对 xyzindustries.com 域拥有私有控制权，并拥有 www.xyzindustries.com 这个名称，他们仍必须遵循正确的流程，确保为其 www 子域设置了 DNS 资源记录，以便互联网上的每个人都能找到它。如前所述，如果他们自己运行 DNS 服务器，可以自行完成这项工作；也可以由 ISP 或其他第三方代劳。

### Using Private Names for Internal Use / 使用仅限内部使用的私有名称

The alternative is to create purely private names for use only within the organization. For example, it is likely that even if XYZ wants a public web server, the administrators may wish to name many other machines that are to be accessed only within the company itself. In this case, they don’t need to set up these machines so they are publicly recognizable. They can create private machine names and manage them internally within their own network.

> 另一种选择是创建纯粹的私有名称，仅在组织内部使用。例如，即使 XYZ 需要一台公开的 Web 服务器，管理员很可能还希望为许多仅在公司内部访问的其他机器命名。在这种情况下，他们不需要将这些机器设置为可被公众识别。他们可以创建私有机器名称，并在自己的网络内部进行管理。

> **[Key Concept / 核心概念]** Once an organization registers a particular domain name, it becomes the owner of that name and can decide whether and how to create a substructure within that domain. If an organization wants objects in the domain to be accessible on the public Internet, it must structure its domain to be consistent with Internet DNS standards. Alternately, it can create a purely private domain using any structure and rules it prefers.
>
> 一旦组织注册了某个特定域名，它就成为该名称的所有者，并可以决定是否以及如何在该域内创建子结构。如果该组织希望域中的对象能够在公共互联网上被访问，就必须使域的结构符合互联网 DNS 标准。或者，它也可以使用自己偏好的任何结构和规则创建一个纯粹的私有域。

One common way to do this is to make use of the older host table name system. This system is now archaic for large internetworks, but is often still used in smaller companies due to its simplicity. A name is registered by being added to the host tables on each of the computers within the organization, and resolved when the operating system on a host checks this file prior to using standard DNS resolution methods. The host table supplements DNS in this case (it is not really a part of DNS). The two systems are complementary and can work together, as explained in Chapter 51.

> 实现这一点的常见方法之一是利用较早的主机表（host table）名称系统。对于大型互连网络而言，该系统如今已经过时，但由于其简单性，在小公司中仍经常被使用。注册名称的方法是将其添加到组织内每台计算机的主机表中；解析时，主机操作系统会在使用标准 DNS 解析方法之前先检查该文件。在这种情况下，主机表是对 DNS 的补充（它本身并不真正属于 DNS 的一部分）。正如第 51 章所述，这两个系统相辅相成，可以协同工作。

### Using Private Names on Networks Not Connected to the Internet / 在未连接互联网的网络上使用私有名称

Note that if you are running a purely private network not connected to the Internet at all, you can actually set up your own entirely private name hierarchy and run DNS yourself. In this case, you are in charge of the DNS root and can use any naming system you like.

> 请注意，如果你运行的是一个完全不连接互联网的纯私有网络，实际上你可以建立自己完全私有的名称层次结构并自行运行 DNS。在这种情况下，你掌控着 DNS 的根，可以使用任何你喜欢的命名系统。

This approach is sometimes considered attractive, because you can then use very simple machine names on small networks, without needing to perform any public registration or use names that correspond to the global hierarchy. Instead of the accounting computer in XYZ Industries being named accounting.xyzindustries.com, internally it could be named accounting. You can mix these with real DNS names, too, when accessing resources. For example, Joe’s machine could be called just joe, while the website of UPS would, of course, still be www.ups.com.

> 这种方法有时颇具吸引力，因为你可以在小型网络中使用非常简单的机器名称，而无需进行任何公共注册或使用符合全球层次结构的名称。XYZ Industries 里的财务计算机在内部可以简称为 accounting，而不需要命名为 accounting.xyzindustries.com。在访问资源时，你也可以将它们与真正的 DNS 名称混用。例如，Joe 的机器可以就叫做 joe，而 UPS 的网站当然仍然是 www.ups.com。

The most common example of this mixing of private and public names is the definition of the private local name for the loopback address of a computer. Most Windows and UNIX machines define the name localhost to be the address 127.0.0.1, which means “this computer” on any TCP/IP machine.

> 这种私有名称与公共名称混用的最常见例子，是为计算机的回环地址定义私有本地名称。大多数 Windows 和 UNIX 机器都将名称 localhost 定义为地址 127.0.0.1，它在任何 TCP/IP 机器上都表示“本机”。

# Chapter 55: DNS Name Server Concepts and Operation / 第 55 章：DNS 域名服务器概念与运行

Of all the components and functional elements that combine to form the Domain Name System (DNS), name servers are arguably the most important. These servers, which may be either dedicated devices or software processes running on machines that also perform other tasks, are the workhorses of DNS. They store and manage information about domains, and respond to resolution requests for clients—in some cases, millions of times each day. Understanding how they perform this most basic task and the many support jobs for which they are also responsible is crucial to understanding DNS as a whole.

> 在组成域名系统（DNS）的所有组件和功能要素中，域名服务器（name server）可以说是最重要的。这些服务器既可以是专用设备，也可以是运行在同时执行其他任务的机器上的软件进程，它们是 DNS 的核心主力。它们存储并管理关于域名的信息，并响应客户端的解析请求——在某些情况下，每天要处理数百万次请求。理解它们如何完成这一最基本的任务，以及它们所负责的众多辅助工作，对于从整体上理解 DNS 至关重要。

In this chapter, I describe the concepts related to DNS name servers and explain how they operate. I begin with an overview of DNS name server functions and general operation. I describe the way that DNS name server data is stored in resource records and the role of classes. I discuss the different roles of name servers in DNS and explain the all-important root name servers. I discuss how DNS zones are managed, the notions of domain contacts and zone transfers, and how caching and load balancing are used to improve efficiency in DNS. I conclude with a brief outline of several enhancements to basic DNS server operation, including the new Notify and Update message types and incremental zone transfers.

> 在本章中，我将介绍与 DNS 域名服务器相关的概念，并解释它们的运行方式。我首先概述 DNS 域名服务器的功能和总体运行机制；接着说明 DNS 域名服务器数据如何以资源记录（resource record）的形式存储以及类别（class）的作用；然后讨论 DNS 中域名服务器的不同角色，并解释至关重要的根域名服务器；随后讨论如何管理 DNS 区域（zone）、域名联系人和区域传输（zone transfer）的概念，以及 DNS 中如何利用缓存和负载均衡来提高效率；最后简要概述针对基本 DNS 服务器运行的几项增强特性，包括新的 Notify 和 Update 消息类型以及增量区域传输。

> **[Related Information / 相关信息]** The information in this section should be considered complementary to that in the following chapter on DNS resolvers.
>
> 本节内容应视为与下一章关于 DNS 解析器（resolver）的内容相辅相成。

## DNS General Operation / DNS 总体运行机制

The three major functions of a name system are creating a name space, performing name registration, and providing name resolution services. The previous chapters describe how DNS uses a hierarchical tree structure for its name space (Chapter 53), and a hierarchical tree for name authorities and registration (Chapter 54). I’m sure that, given this, you will have to struggle to contain your surprise when I tell you that name resolution is also oriented around the notion of a hierarchical structure.

> 命名系统的三大主要功能是创建命名空间、执行名称注册以及提供名称解析服务。前面两章已经介绍了 DNS 如何使用层次化树状结构来构建命名空间（第 53 章），以及如何使用层次化树状结构来组织命名授权机构与注册（第 54 章）。鉴于此，当我告诉你名称解析同样围绕层次化结构这一概念展开时，你一定毫不意外。

The devices that are primarily charged with performing the functions required to enable name resolution are name servers. They are arranged in a hierarchy that is closely related to the authority structure of the name system. Just as the authority structure complements the name structure but is not exactly the same as it, the name server architecture complements both the authority structure and the name structure, but may be different from them in its actual composition.

> 主要负责执行名称解析所需功能的设备就是域名服务器。它们按照与命名系统授权结构密切相关的层次进行组织。正如授权结构与命名结构相互配套但并不完全相同一样，域名服务器架构也与授权结构和命名结构相互配套，但在实际构成上可能与二者有所区别。

### DNS Name Server Architecture and the Distributed Name Database / DNS 域名服务器架构与分布式域名数据库

In a large DNS implementation, information about domains is not centralized in a single database run by one authority. Instead, it is distributed across many different authorities that manage particular top-level domains (TLDs), second-level domains, or lower-level subdomains. In the case of the global Internet, literally millions of different authorities, many of them responsible only for their own local domain space, participate cooperatively in running the DNS system.

> 在大型 DNS 实现中，关于域名的信息并不会集中存储在由单一授权机构运行的单个数据库中，而是分散在许多不同的授权机构之间，这些机构各自管理特定的顶级域（TLD）、二级域或更低级别的子域。就全球互联网而言，确实有数以百万计的不同授权机构协同参与运行 DNS 系统，其中许多机构只负责自己本地的域名空间。

With authority for registration distributed in this manner, the information about domains is similarly spread among many entities, resulting in a distributed database. A key concept in DNS name resolution is that each entity that maintains responsibility for a part of the name space must also arrange to have that information stored on a DNS server. This is required so that the server can provide the information about that part of the name space when resolution is performed. As you can see, the existence of a structured hierarchy of authorities directly implies the need for a hierarchy of servers that store that hierarchical name information.

> 由于注册权限以这种方式分布式下放，关于域名的信息也同样分散在许多实体之中，从而形成了一个分布式数据库。DNS 名称解析中的一个核心概念是：每一个负责管理某一部分命名空间的实体，还必须安排将该部分的信息存储在 DNS 服务器上。这样一来，当执行解析时，该服务器就能提供有关该部分命名空间的信息。由此可见，结构化的授权层次本身就直接决定了需要一个存储这些层次化域名信息的服务器层次。

Each DNS zone of authority is required to have one or more DNS servers that are in charge of managing information about that zone. These servers are said to be authoritative for the zone. Storing information about the domains, subdomains, and objects in the zone is done by recording the data in special resource records that are read from DNS master lists maintained by administrators. Servers then respond to requests for this information.

> 每个 DNS 授权区域（zone of authority）都必须拥有一台或多台负责管理该区域信息的 DNS 服务器，这些服务器被称为该区域的权威服务器（authoritative server）。关于区域内域名、子域及对象的信息，通过将数据记录在特殊的资源记录中来存储，这些记录从管理员维护的 DNS 主文件列表中读取。随后，服务器响应针对这些信息的查询请求。

> **[Key Concept / 核心概念]** DNS public name information is stored in a distributed database of DNS name servers that are structured in a hierarchy comparable to the hierarchy of authorities. Each zone has one or more DNS name servers in charge of the zone’s information, called authoritative name servers.
>
> DNS 的公共域名信息存储在一个由 DNS 域名服务器组成的分布式数据库中，这些服务器按照与授权层次结构相对应的层次进行组织。每个区域都有一台或多台负责管理该区域信息的 DNS 域名服务器，称为权威域名服务器（authoritative name server）。

Since information in DNS is stored in a distributed form, there is no single server that has information about every domain in the system. As you’ll see in the next chapter, the process of resolution instead relies on the hierarchy of name servers. At the top of the DNS hierarchy is the root domain, and in that domain are root name servers. These are the most important servers, because they maintain information about the TLDs within the root. They also have knowledge of the servers that can be used to resolve domains one level below them. Those servers, in turn, are responsible for the TLDs and can reference servers that are responsible for second-level domains. Thus, a DNS resolution may require that requests be sent to more than one server.

> 由于 DNS 中的信息是以分布式形式存储的，因此没有任何一台单独的服务器拥有系统中所有域名的信息。正如你将在下一章看到的，解析过程转而依赖域名服务器的层次结构。位于 DNS 层次结构顶端的是根域（root domain），根域中包含根域名服务器（root name server）。这些服务器是最重要的服务器，因为它们维护着根域下各个 TLD 的信息，也知道可用于解析其下一级域名的服务器。这些下一级服务器进而负责各个 TLD，并能够指向负责二级域的服务器。因此，一次 DNS 解析可能需要向不止一台服务器发送请求。

### DNS Server Support Functions / DNS 服务器的辅助功能

The storing and serving of name data (through responses to requests from DNS resolvers) is the main function of a DNS server. However, other support jobs are also typically required of a DNS server:

> 存储并提供域名数据（通过响应来自 DNS 解析器的请求）是 DNS 服务器的主要功能。不过，DNS 服务器通常还需要完成其他辅助工作：

- **Interacting with Other Servers** Because the DNS resolution process often requires that multiple servers be involved, servers must maintain not just name information, but information about the existence of other servers. Depending on the type of DNS request, servers may themselves become clients and generate requests to other servers.

> - **与其他服务器交互**：由于 DNS 解析过程往往需要多台服务器共同参与，服务器不仅要维护域名信息，还必须维护有关其他服务器存在的信息。根据 DNS 请求类型的不同，服务器本身也可能充当客户端，向其他服务器发起请求。

- **Zone Management and Transfers** The server must provide a way for DNS information within the zone to be managed. A facility also exists to allow a zone transfer to be performed between the master (primary) server for a zone and slave (secondary) servers.

> - **区域管理与传输**：服务器必须提供管理区域内 DNS 信息的方式。此外，还存在一种机制，允许在区域的主（primary）服务器与从（secondary）服务器之间执行区域传输。

- **Performance Enhancement Functions** Due to the large number of requests servers handle, they employ numerous techniques to reduce the time required to respond to queries. The most important of these is caching of name information. A variation of regular caching called negative caching may also be used to improve performance, and load balancing is a feature that can be used to improve efficiency of busy devices registered within the DNS system.

> - **性能增强功能**：由于服务器需要处理大量请求，它们会采用多种技术来缩短响应查询的时间。其中最重要的是域名信息缓存（caching）。一种称为否定缓存（negative caching）的常规缓存变体也可用于提升性能；而负载均衡（load balancing）则可用于提高 DNS 系统中繁忙注册设备的效率。

- **Administration** Various other administrative details are required of name servers, such as storing information about the different types of contacts (humans) who are responsible for certain tasks related to management of a domain or zone.

> - **管理**：域名服务器还需要处理其他各种管理细节，例如存储负责域名或区域管理相关任务的不同类型联系人（人员）的信息。

As you’ll see later in this chapter, not all name servers perform all of these tasks described; some perform only a subset.

> 正如你将在本章后面看到的，并非所有域名服务器都会执行上述全部任务；有些服务器只执行其中的一部分。

### The Logical Nature of the DNS Name Server Hierarchy / DNS 域名服务器层次结构的逻辑特性

Like the other hierarchies, the name server hierarchy is logical in nature. I already mentioned that it often is not exactly the same as the authority hierarchy. For one thing, it is common for a single DNS name server to be the authoritative server for a number of domains. Even if a particular group has authority for a subdomain of a particular domain, it’s possible they will share the DNS servers with the authority of their parent domain for efficiency reasons. For example, a university might delegate control over parts of its domain space to different groups (as in the example of DNS zones in Chapter 54) but still manage all subdomains on the same server. In practice, the lower the level of the subdomain in the DNS name hierarchy, the less likely that subdomain has its own DNS server.

> 与其他层次结构一样，域名服务器层次结构在本质上也是逻辑的。我前面已经提到，它往往与授权层次结构不完全相同。首先，一台 DNS 域名服务器同时担任多个域名的权威服务器是很常见的。即使某个团体拥有某个域名下某个子域的授权，出于效率考虑，他们也可能与父域的授权机构共享 DNS 服务器。例如，一所大学可能会将其域名空间的部分控制权委派给不同的团体（如第 54 章中 DNS 区域的例子），但仍然在同一台服务器上管理所有子域。在实践中，子域在 DNS 域名层次结构中的级别越低，它拥有自己独立 DNS 服务器的可能性就越小。

Another important aspect of the logical nature of the name server hierarchy is that there is no necessary relationship between the structure of the name servers and their location. In fact, in many cases, name servers are specifically put in different places for reliability reasons. The best example of this is the set of root name servers. These are all at the top of the DNS server architecture, but they are spread around the globe to prevent a single problem from taking all of them out. Also remember not to be fooled by the structure of a name in the geopolitical DNS name hierarchy (as discussed in Chapter 53). A name server called ns1.blahblah.ca might be in Canada, but it very well might not be located there.

> 域名服务器层次结构逻辑特性的另一个重要方面是：域名服务器的结构与其物理位置之间没有必然联系。事实上，在许多情况下，出于可靠性考虑，域名服务器会被特意部署在不同的地方。最好的例子就是根域名服务器集合：它们全都位于 DNS 服务器架构的顶端，但却分散在全球各地，以防止单点故障导致全部服务器瘫痪。另外，请记住不要被地缘政治 DNS 域名层次结构中的域名形式所迷惑（如第 53 章所讨论的）。一台名为 ns1.blahblah.ca 的域名服务器可能在加拿大，但也完全有可能并不位于加拿大。

> **[Key Concept / 核心概念]** The DNS name server hierarchy is logical in nature and not exactly the same as the DNS name server tree. One server may be responsible for many domains and subdomains. Also, the structure of the DNS name server hierarchy doesn’t necessarily indicate the physical locations of name servers.
>
> DNS 域名服务器层次结构本质上是逻辑的，与 DNS 域名树并不完全相同。一台服务器可以负责许多域名和子域。此外，DNS 域名服务器层次结构的结构也并不一定反映域名服务器的物理位置。

## DNS Name Server Data Storage / DNS 域名服务器数据存储

One of the most important jobs performed by name servers is the storage of name data. Since the authority for registering names is distributed across the internetwork using DNS, the database of name information is likewise distributed. An authoritative server is responsible for storing and managing all the information for the zones of authority it is assigned.

> 域名服务器执行的最重要的工作之一就是存储域名数据。由于注册域名的权限在使用 DNS 的互连网络中是分布式划分的，因此域名信息数据库同样是分布式的。权威服务器负责存储并管理其所分配授权区域的全部信息。

Each DNS server is, in essence, a type of database server. The database contains many kinds of information about the subdomains and individual devices within the domain or zone for which the server is responsible. In DNS, the database entries that contain this name information are called resource records (RRs). A specific set of RRs is associated with each node within the zone.

> 每台 DNS 服务器在本质上都是一种数据库服务器。该数据库包含关于其所负责域名或区域内各个子域及单个设备的多种信息。在 DNS 中，包含这些域名信息的数据库条目被称为资源记录（resource record，RR）。区域内的每个节点都关联着一组特定的 RR。

### Binary and Text Representations of Resource Records / 资源记录的二进制与文本表示形式

The entire point of DNS is to allow humans to work with names and computers to work with numbers. This principle is further reflected in the two very different representations that exist for the DNS RRs themselves (see Figure 55-1):

> DNS 的全部意义在于让人类使用名称、让计算机使用数字。这一原则进一步体现在 DNS 资源记录本身所存在的两种截然不同的表示形式中（见图 55-1）：

- **RR Field Format (Binary) Representation** Name servers are required to respond to queries for name information by sending RRs within DNS messages. Obviously, we want to do this in as efficient a way as possible, so each RR is internally stored using a special field format that is similar to the many field formats used for messages in other protocols. All RRs use a general field format for some of their fields and then have a unique portion that is specific to the RR type.

> - **RR 字段格式（二进制）表示**：域名服务器需要通过在 DNS 消息中发送 RR 来响应域名信息查询。显然，我们希望以尽可能高效的方式完成这一操作，因此每条 RR 在内部都使用一种特殊的字段格式进行存储，这与其他协议消息中使用的众多字段格式类似。所有 RR 的部分字段都采用通用字段格式，此外还有一个因 RR 类型而异的专用部分。

- **Master File (Text) Representation** Computers are happy to exchange binary-encoded field formats and have no problem remembering that, for example, RR type 15 corresponds to a mail exchange (MX) record. However, human administrators want to be able to quickly and easily maintain DNS information without needing to remember cryptic codes or work with binary values. For this reason, DNS uses a master file format for its user-machine interface, which allows RRs to be specified in text form for easier maintenance.

> - **主文件（文本）表示**：计算机乐于交换二进制编码的字段格式，并且可以轻松记住例如 RR 类型 15 对应于邮件交换（MX）记录。然而，人类管理员希望能够快速、轻松地维护 DNS 信息，而无需记住晦涩的代码或处理二进制值。出于这个原因，DNS 在其人机接口中使用了主文件（master file）格式，允许以文本形式指定 RR，以便于维护。

![Figure 55-1: DNS RR master file and binary field formats / 图 55-1：DNS RR 主文件格式与二进制字段格式](images/fig_55_1.png)

Figure 55-1: DNS RR master file and binary field formats. To meet the needs of humans and computers, DNS uses two representations for the data stored in RRs. Administrators enter and maintain information in textual DNS master files. These are read by DNS server software and internally stored in binary format for answering DNS requests.

> 图 55-1：DNS RR 主文件格式与二进制字段格式。为了同时满足人类和计算机的需求，DNS 对存储在 RR 中的数据采用两种表示形式。管理员在文本格式的 DNS 主文件中录入并维护信息；DNS 服务器软件读取这些文件，并将其在内部以二进制格式存储，用于响应 DNS 请求。

### Use of RRs and Master Files / 资源记录与主文件的使用

Each node may have a variable number of records, depending on the node type and what information is being kept for it. The RRs are added, changed, or deleted when DNS information changes, by administrators who make modifications to the text master files on the server computer. These files are then read into memory by the DNS server software, parsed (interpreted), and converted into binary form. Then they are ready for use in resolving DNS name requests and other queries. I describe both the binary RR field formats and master file format in Chapter 57.

> 根据节点类型以及需要为其保存的信息的不同，每个节点可能拥有数量不等的记录。当 DNS 信息发生变化时，管理员会修改服务器计算机上的文本主文件，从而添加、修改或删除 RR。随后，DNS 服务器软件将这些文件读入内存，进行解析（解释），并转换为二进制形式。之后，它们就可以用于解析 DNS 名称请求和其他查询了。我将在第 57 章中详细描述二进制 RR 字段格式和主文件格式。

> **[Key Concept / 核心概念]** DNS name servers store DNS information in the form of resource records (RRs). Each RR contains a particular type of information about a node in the DNS tree. There are two representations for RRs: Conventional binary field formats are used for communication between DNS name servers and resolvers, and text master files are edited by administrators to manage DNS zones.
>
> DNS 域名服务器以资源记录（RR）的形式存储 DNS 信息。每条 RR 都包含关于 DNS 树中某个节点的特定类型信息。RR 有两种表示形式：常规二进制字段格式用于 DNS 域名服务器与解析器之间的通信，而文本主文件则供管理员编辑以管理 DNS 区域。

### Common RR Types / 常见资源记录类型

The main DNS standards, RFC 1034 and 1035, defined a number of RR types. Over time, the list has changed, with new RR types being created in subsequent standards and the use of others changed. Like other Internet parameters, the list of DNS RR types is maintained in a file by the Internet Assigned Numbers Authority (IANA). Also like other Internet parameters, there are actually several dozen defined RRs in DNS, but only a few are commonly used; others are now obsolete, used for special purposes, or experimental in nature. The current list of DNS resource records is maintained in a file that can be found at http://www.iana.org/assignments/dns-parameters.

> 主要的 DNS 标准 RFC 1034 和 RFC 1035 定义了许多 RR 类型。随着时间的推移，这一列表不断演变：后续标准创建了新的 RR 类型，而另一些类型的用途也发生了变化。与其他互联网参数一样，DNS RR 类型列表由互联网号码分配机构（IANA）在一个文件中进行维护。同样与其他互联网参数类似，DNS 中实际上定义了数十种 RR，但常用的只有少数几种；其余的则已经废弃、仅用于特殊用途或属于实验性质。当前的 DNS 资源记录列表维护在 http://www.iana.org/assignments/dns-parameters。

Table 55-1 summarizes the most important RR types. For each, I have shown the numeric Type value for the record, which is used to identify the RR type in message exchanges, and the text code used for the RR in master files.

> 表 55-1 总结了最重要的 RR 类型。对于每一种类型，我都列出了该记录的数字类型值（用于在消息交换中标识 RR 类型），以及在主文件中用于该 RR 的文本代码。

![Table 55-1: Summary of Common DNS Resource Records](images/table_55_1.png)

All of these RRs are used in different ways to define zones and devices within them and then permit name resolution and other functions to take place. You’ll see how they are used in more detail in Chapter 56, which covers name resolution. You can also find a more lengthy description of some of them in the section in Chapter 57 devoted to RR field formats.

> 所有这些 RR 以不同的方式用于定义区域及其中的设备，进而支持名称解析和其他功能的实现。你将在介绍名称解析的第 56 章中更详细地了解它们的使用方式；也可以在第 57 章专门讨论 RR 字段格式的一节中找到对其中部分记录的更详尽描述。

> **[Related Information / 相关信息]** See the topic on IPv6 DNS support near the end of Chapter 57 for IPv6-specific RR types.
>
> 有关 IPv6 专用的 RR 类型，请参阅第 57 章末尾关于 IPv6 DNS 支持的主题。

### RR Classes / 资源记录类别

Finally, I would like to mention a historical note about RRs. When DNS was first created, its inventors wanted it to be as generic as possible. To that end, they designed it so that a DNS server could, theoretically, provide name service for more than one type of underlying protocol; that is, DNS could support TCP/IP as well as other protocols simultaneously.

> 最后，我想补充一段关于 RR 的历史说明。在 DNS 最初创建时，其发明者希望它尽可能通用。为此，他们将其设计为从理论上讲，一台 DNS 服务器可以为不止一种底层协议提供命名服务；也就是说，DNS 可以同时支持 TCP/IP 以及其他协议。

Of course, protocols have different addressing schemes and also varying needs for name resolution. Therefore, DNS was defined so that each protocol could have a distinct set of RR types. Each set of RR types was called a class. Technically, an RR must be identified using both a class identifier and an RR type. Like the RR types, classes have a numeric code number and a text abbreviation. The class for TCP/IP uses the number 1, with the text code IN (for Internet).

> 当然，不同的协议有不同的寻址方案，对名称解析的需求也各不相同。因此，DNS 被定义为每种协议都可以拥有一组独立的 RR 类型，每一组 RR 类型称为一个类别（class）。从技术上讲，一条 RR 必须同时使用类别标识符和 RR 类型来标识。与 RR 类型一样，类别也有一个数字代码和一个文本缩写。TCP/IP 对应的类别使用数字 1，文本代码为 IN（代表 Internet）。

In practice, this notion of multiple classes of RRs never took off. Today, DNS is, to my knowledge, used only for TCP/IP. (There may be some obscure exceptions.) Several other classes have been defined by RFC 1035 and are in the IANA DNS parameters list, but they are for relatively obscure, experimental, or obsolete network types, with names such as CSNET, CHAOS, and Hesiod. You’ll still see this concept of class in the specification of DNS message and RR formats, but there really is only class today: IN for TCP/IP. For this reason, in most cases, the class name can be omitted in DNS-related commands and data entries, and IN will be assumed by default.

> 在实践中，多类别 RR 这一概念从未真正流行起来。据我所知，如今 DNS 只用于 TCP/IP（可能存在极少数鲜为人知的例外）。RFC 1035 还定义了其他几个类别并收录在 IANA DNS 参数列表中，但它们都是针对相对冷门、实验性或已废弃的网络类型，例如 CSNET、CHAOS 和 Hesiod。在 DNS 消息和 RR 格式的规范中，你仍然会看到“类别”这一概念，但如今真正使用的类别只有一个：代表 TCP/IP 的 IN。因此，在大多数情况下，DNS 相关命令和数据条目中的类别名称可以省略，系统会默认假定为 IN。

> **[Key Concept / 核心概念]** The DNS standards were originally created to allow them to work with multiple protocols, by specifying the class of each RR. Today, the only class commonly used is that for TCP/IP, which is called IN (for Internet).
>
> DNS 标准最初通过为每条 RR 指定类别（class）来允许其与多种协议协同工作。如今，唯一常用的类别是针对 TCP/IP 的类别，称为 IN（Internet）。

## DNS Name Server Types and Roles / DNS 域名服务器类型与角色

So far, we have looked at the functions of DNS servers, focusing on the important job of storing name server information. There are many thousands of DNS servers on the Internet, and not all are used in the same way. Each DNS server has a particular role in the overall operation of the name system. The different kinds of servers also interact with each other in a variety of ways.

> 到目前为止，我们已经了解了 DNS 服务器的功能，重点关注了存储域名服务器信息这一重要工作。互联网上有成千上万台 DNS 服务器，但并非所有服务器的用途都相同。每台 DNS 服务器在命名系统的整体运行中都扮演着特定的角色，不同类型的服务器之间也以多种方式相互交互。

### Master (Primary)/Slave (Secondary) Servers / 主（Primary）域名服务器与从（Secondary）域名服务器

Every zone needs to have at least one DNS name server that is responsible for it. These DNS name servers are called authoritative servers for the zone, because they contain the full set of RRs that describe the zone. When any device on the Internet wants to know something about a zone, it consults one of its authoritative servers.

> 每个区域都需要至少有一台负责它的 DNS 域名服务器。这些 DNS 域名服务器被称为该区域的权威服务器，因为它们包含描述该区域的完整 RR 集合。当互联网上的任何设备想要查询某个区域的信息时，就会向该区域的某台权威服务器发起咨询。

From a strictly theoretical perspective, having one name server for each zone or domain is sufficient to provide name resolution services for the entire DNS name structure. From an implementation standpoint, however, having only one name server for each part of the name space is not a wise idea. Instead, each zone usually has associated with it at least two name servers: one primary or master name server, and one secondary or slave name server. Some zones may have more than one secondary name server.

> 严格从理论角度看，每个区域或域名只配备一台域名服务器，就足以为整个 DNS 域名结构提供名称解析服务。但从实现角度看，为命名空间的每个部分只配置一台域名服务器并不是明智的做法。相反，每个区域通常至少关联两台域名服务器：一台主（primary/master）域名服务器和一台从（secondary/slave）域名服务器。某些区域甚至可能有多台从域名服务器。

> **[Note / 说明]** The terms primary and secondary are used often in the DNS standards to refer to the roles of the two authoritative servers for a zone. However, master and slave are now the preferred terms, because primary and secondary are somewhat ambiguous and used in other contexts. You should be prepared to see both terms used.
>
> 在 DNS 标准中，经常使用术语 primary（主）和 secondary（次/从）来指代一个区域的两台权威服务器的角色。不过，现在更推荐使用 master 和 slave，因为 primary 和 secondary 略显含糊，并且也会出现在其他语境中。你应当做好准备，看到这两组术语都会被使用。

The master name server is obviously the most essential server. It is on this name server that the master files for the zone’s RRs are maintained, so the master name server is the final word on information on the zone. However, there are several reasons why slave servers are also important:

> 显然，主域名服务器是最核心的服务器。该区域 RR 的主文件正是在这台域名服务器上维护的，因此主域名服务器对该区域的信息拥有最终决定权。不过，从域名服务器同样重要，原因有以下几点：

- **Redundancy** If there were only one name server and it failed, no one would be able to resolve names such as www.xyzindustries.com into IP addresses, and that would be a Bad Thing. Slave name servers act as a backup for the masters they support. Redundancy is the most important consideration in setting up master and slave name servers. Sticking two machines side by side in a server room, plugged into the same electrical service, both connected to the Internet with the same Internet service provider (ISP), and making one your master DNS server and the other your slave is not a smart move. Ideally, the primary and secondary servers should be as independent as possible; they should be physically distant and have separate connections to the Internet.

> - **冗余性**：如果只有一台域名服务器且它发生故障，那么就没有人能够将 www.xyzindustries.com 之类的域名解析为 IP 地址，这将是一件糟糕的事情。从域名服务器充当其所支持的主服务器的备份。冗余性是部署主从域名服务器时最重要的考量因素。把两台机器并排放在同一个机房里、插在同一条供电线路上、都通过同一家互联网服务提供商（ISP）接入互联网，然后让一台做主 DNS 服务器、另一台做从服务器，这并不是明智的做法。理想情况下，主服务器和从服务器应当尽可能相互独立；它们应该在物理位置上彼此相距较远，并通过独立的网络连接接入互联网。

- **Maintenance** With more than one server, we can easily take the primary server down for maintenance when needed without name resolution service being disrupted.

> - **可维护性**：拥有不止一台服务器时，我们就可以在需要时轻松地将主服务器停机维护，而不会中断名称解析服务。

- **Load Handling** Busy zones can use multiple servers to spread the load of name resolution requests to improve performance.

> - **负载分担**：繁忙的区域可以使用多台服务器来分散名称解析请求的负载，从而提升性能。

- **Efficiency** There are many cases where there is an advantage to positioning a name server in a particular geographical location for the sake of efficiency. For example, a company may have an office in a distant location connected using a low-speed wide area network link. To reduce name resolution traffic across that link, it makes sense to have that zone’s information available in a name server on both sides of the connection, which would require two physical servers.

> - **效率**：在许多情况下，出于效率考虑，将域名服务器部署在特定的地理位置具有优势。例如，一家公司可能有一个位于远端、通过低速广域网链路连接的办事处。为了减少跨越该链路的域名解析流量，在连接两端各部署一台包含该区域信息的域名服务器是非常合理的，这就需要两台物理服务器。

Just as the names master and slave suggest, the secondary name servers are not the original source of information about a zone. They normally obtain their RRs not from human-edited master files, but from updates from the master server. This is accomplished using a process called a zone transfer. These transfers are performed on a regular basis to ensure that the slave servers are kept up-to-date. The slaves can then respond to name resolution requests with current information. Both the master and the slave are considered authoritative for the zone.

> 正如 master 和 slave 这两个名称所暗示的那样，从域名服务器并不是区域信息的原始来源。它们通常不是从人工编辑的主文件中获取 RR，而是从主服务器的更新中获取。这是通过一个称为区域传输（zone transfer）的过程实现的。这些传输会定期执行，以确保从服务器保持最新状态。随后，从服务器便可以使用最新信息响应名称解析请求。主服务器和从服务器都被视为该区域的权威服务器。

### Name Server Roles / 域名服务器角色

The master and slave roles for a zone are logical and do not always correspond to individual physical hardware devices. A single physical name server can play multiple roles in the following cases:

> 区域的主角色和从角色是逻辑上的划分，并不总是对应于独立的物理硬件设备。在以下情况下，一台物理域名服务器可以同时扮演多种角色：

- It can be the master name server for more than one zone. Each zone in this case has a distinct set of RRs maintained in separate master files.

> - 它可以担任多个区域的主域名服务器。在这种情况下，每个区域都有一组独立的 RR，分别维护在各自的主文件中。

- It can be a slave name server for more than one zone.

> - 它可以担任多个区域的从域名服务器。

- It can be a slave name server for certain zones as well as a primary for others.

> - 它可以同时担任某些区域的从域名服务器以及另一些区域的主域名服务器。

Note, however, that a single physical name server cannot be a master and a slave server for the same zone.

> 不过请注意，一台物理域名服务器不能同时担任同一个区域的主服务器和从服务器。

> **[Key Concept / 核心概念]** The master DNS server for a zone is its primary server, which maintains the master copy of DNS information. Most DNS zones also have at least one slave or secondary DNS server. These are important because they serve as backups for the primary server, and they can also help share the load of responding to requests in busy zones. Secondary name servers get their information from primary servers on a routine basis. Both master and slave servers are considered authoritative for the zones whose data they maintain.
>
> 某个区域的主（master）DNS 服务器是其主（primary）服务器，负责维护 DNS 信息的母本。大多数 DNS 区域还至少有一台从（slave/secondary）DNS 服务器。它们之所以重要，是因为它们充当主服务器的备份，还能在繁忙区域中协助分担响应请求的负载。从域名服务器定期从主服务器获取信息。对于它们所维护数据的区域，主服务器和从服务器都被视为权威服务器。

### Caching-Only Name Servers / 仅缓存域名服务器

For efficiency, all DNS servers—both masters and slaves—perform caching of DNS information so it can be used again if requested in the near future. (Caching is described in the “Name Server Caching” section later in this chapter.) The importance of caching is so significant that some servers are set up only to cache information from other DNS servers. Unsurprisingly, these are called caching-only name servers.

> 出于效率考虑，所有 DNS 服务器——包括主服务器和从服务器——都会对 DNS 信息执行缓存，以便在不久后再次被请求时可以直接使用（缓存在本章后面的“Name Server Caching”一节中介绍）。缓存的重要性如此突出，以至于有些服务器的唯一用途就是缓存来自其他 DNS 服务器的信息。毫不意外，这类服务器被称为仅缓存域名服务器（caching-only name server）。

These name servers are not authoritative for any zone or domain, and they don’t maintain any RRs of their own. They can answer name resolution requests only by contacting other name servers that are authoritative and then relaying the information. They then store the information for future requests. Why bother? The reason is performance. Through strategic placement, a caching-only server can increase DNS resolution performance substantially in some networks by cutting down on requests to authoritative servers.

> 这类域名服务器对于任何区域或域名都不具有权威性，也不维护任何属于自己的 RR。它们只能通过联系其他权威域名服务器并转发信息来响应名称解析请求，随后将这些信息存储下来以备将来请求使用。为何要多此一举？原因在于性能。通过战略性部署，仅缓存服务器可以通过减少向权威服务器发起的请求，在某些网络中显著提高 DNS 解析性能。

> **[Key Concept / 核心概念]** There are DNS servers that do not maintain DNS RRs of their own but solely hold recently used information from other zones. These are called caching-only name servers and are not authoritative for any zone.
>
> 存在一类 DNS 服务器，它们不维护自己的 DNS RR，而只保存最近使用过的来自其他区域的信息。这类服务器称为仅缓存域名服务器，它们对任何区域都不具有权威性。

## DNS Zone Management, Contacts, and Zone Transfers / DNS 区域管理、联系人与区域传输

The authority for a particular DNS zone is responsible for performing a variety of tasks to manage it. Zone management encompasses the entire gamut of jobs related to a zone: deciding on the name hierarchy within the zone, specifying procedures for name registration, technical work related to keeping DNS servers running, and other administrative overhead of all sorts. This job can be either very small or incredibly large, depending on the type of organization. A small domain owned by an individual doesn’t require much work to manage, while one for a huge company might require a dedicated staff to maintain.

> 特定 DNS 区域的授权机构负责执行各种任务以对其进行管理。区域管理涵盖了与区域相关的全部工作：决定区域内的命名层次结构、制定名称注册流程、维持 DNS 服务器运行的相关技术工作，以及各种其他管理开销。根据组织类型的不同，这项工作可能非常小，也可能极其庞大。个人拥有的小型域名几乎不需要太多管理工作，而大型公司的域名则可能需要专门的团队来维护。

### Domain Contacts / 域名联系人

It is important that it be possible for anyone on an internetwork to be able to determine who the owner of a domain is, so that person can be reached for whatever reason. On the Internet, each DNS domain has associated with it a set of three contacts that are responsible for different facets of managing a domain:

> 让互连网络上的任何人都能够查明域名的所有者是谁，以便出于任何原因都能联系到该人员，这一点非常重要。在互联网上，每个 DNS 域名都关联着一组三位联系人，他们分别负责域名管理的不同方面：

- **Administrative Contact** The main contact, responsible for the domain as a whole. This individual or organization is considered the overall owner of the domain.

> - **管理联系人（Administrative Contact）**：主要联系人，对整个域名负责。该个人或组织被视为域名的总体所有者。

- **Billing Contact** A contact responsible for handling payment for domain services and other accounting matters.

> - **账单联系人（Billing Contact）**：负责处理域名服务付款及其他账务事宜的联系人。

- **Technical Contact** A contact who handles the technical details of setting up DNS for the domain and making sure it works.

> - **技术联系人（Technical Contact）**：负责处理为域名配置 DNS 并确保其正常运行的技术细节的联系人。

For smaller domains, there usually is no separate billing contact; it is the same as the administrative contact. In contrast, the technical contact is often different from the administrative contact in both large and small domains. Large organizations will make the technical contact someone in their information technology department. Small organizations often let their ISP provide DNS services, and in that case, the technical contact will be someone at that ISP.

> 对于较小的域名，通常没有单独的账单联系人，而是与管理联系人相同。相比之下，无论在大型域名还是小型域名中，技术联系人往往与管理联系人不同。大型组织会将其信息技术部门中的某个人设为技术联系人；小型组织则常常由其 ISP 提供 DNS 服务，在这种情况下，技术联系人就会是该 ISP 中的人员。

> **[Key Concept / 核心概念]** Each DNS domain has associated with it a set of three contact names that indicate who is responsible for managing it. The administrative contact is the person with overall responsibility for the domain. The billing contact is responsible for payment issues; this may be the same as the administrative contact. The technical contact is in charge of technical matters for the domain and is often a different person than the administrative contact, especially when DNS services are outsourced.
>
> 每个 DNS 域名都关联着一组三个联系人姓名，用于标明负责管理该域名的人员。管理联系人对域名负有总体责任；账单联系人负责付款事宜，可能与管理联系人是同一人；技术联系人负责域名的技术事务，通常与管理联系人不是同一人，尤其是在 DNS 服务外包的情况下。

### Zone Transfers / 区域传输

The ultimate purpose of zone management is to ensure that information about the zone is kept current on the zone’s master and slave name servers, so it can be efficiently provided to name resolvers. Thus, the management of a zone begins with decision-making and administrative actions that result in changes to the RRs for the zone. These are reflected in changes made to the DNS master files on the master (primary) DNS server for the zone.

> 区域管理的最终目的，是确保区域信息在该区域的主域名服务器和从域名服务器上保持最新，从而能够高效地提供给名称解析器。因此，区域管理始于导致区域 RR 发生变化的决策与管理操作，这些变化会反映在该区域主（primary）DNS 服务器的 DNS 主文件修改中。

In contrast, each zone’s secondary DNS server(s) act as slaves to the master primary server. They carry information about the zone, but do not load it from local master files that are locally edited. Instead, they obtain their information from the master name server on a regular basis. The procedure responsible for this is called a zone transfer.

> 相比之下，每个区域的从（secondary）DNS 服务器充当主（master/primary）服务器的从属。它们保存有关该区域的信息，但并非从本地人工编辑的主文件中加载，而是定期从主域名服务器获取信息。负责完成这一操作的过程称为区域传输（zone transfer）。

The records on the master name server can be updated at any time. As soon as the master name server’s records have been changed, the information at the slave name servers becomes partially out-of-date. This is not generally a big deal, because most of the data will still be accurate, and the secondary server will continue to respond to resolution requests using the most current information it has. However, it is obviously important that we update the slave servers on a regular basis; if this is not done, eventually their data will become stale and unreliable. To this end, it is necessary that zone transfers be performed on a regular basis.

> 主域名服务器上的记录随时都可能更新。一旦主域名服务器的记录发生改变，从域名服务器上的信息就会部分过时。这通常不是什么大问题，因为大部分数据仍然是准确的，而且从服务器会继续使用它所持有的最新信息响应解析请求。不过，定期更新从服务器显然非常重要；如果不这样做，它们的数据最终会变得陈旧且不可靠。为此，必须定期执行区域传输。

### Control of When Zone Transfers Occur / 区域传输触发时机控制

Controlling when zone transfers happen requires implementation of a communication process between the servers that consists of two basic parts. First, we need a mechanism to allow slave servers to regularly check for changes to the data on the master. Second, we must have a mechanism for copying the RRs for the zone from the primary name server to the secondary server when needed.

> 控制区域传输的发生时机，需要在服务器之间实现一个包含两个基本部分的通信过程。首先，需要一种机制让从服务器定期检查主服务器上的数据是否有变化；其次，需要一种机制在需要时将该区域的 RR 从主域名服务器复制到从域名服务器。

Both mechanisms make use of standard DNS query/response facilities and special fields in the RRs for the zone. Of particular importance is the Start Of Authority (SOA) record for the zone, which contains several parameters that control zone status checking and zone transfers. While the formal description of these parameters can be found in the description of RR formats in Chapter 57, I’ll discuss how they are used here.

> 这两种机制都利用了标准的 DNS 查询/响应功能以及区域 RR 中的特殊字段。其中尤为重要的是该区域的起始授权机构（Start Of Authority，SOA）记录，它包含多个用于控制区域状态检查和区域传输的参数。虽然这些参数的正式说明可以在第 57 章的 RR 格式介绍中找到，但我在这里将讨论它们的使用方式。

When a slave name server starts up, it may have no information about the zone at all, or it may have a copy of the zone’s RRs stored on its local storage, from the last time it was running. In the former case, it must immediately perform a full zone transfer, since it has no information. In the latter case, it will read its last-known copy of the zone from local storage; it may immediately perform a poll on the master server to see if the data has changed, depending on configuration. A poll is done by requesting the SOA RR for the zone.

> 当从域名服务器启动时，它可能完全没有任何关于该区域的信息，也可能在本地存储中保留着上次运行时存储的该区域 RR 副本。在前一种情况下，由于没有任何信息，它必须立即执行一次完整区域传输；在后一种情况下，它会从本地存储读取最后已知的区域副本，并可能根据配置立即向主服务器发起一次轮询（poll），以检查数据是否发生变化。轮询是通过请求该区域的 SOA RR 来完成的。

The Serial field in the SOA record contains a serial number (which may be arbitrary or may be encoded so it has a particular meaning) that acts as the version number of the master server’s zone database. Each time the master file for the zone is modified (either manually by editing or automatically through another means), this serial number is increased. Therefore, a slave server can detect when changes have been made on the master by seeing if the Serial field in the most recent SOA record is greater than the one the slave stored the last time it polled the master. If the serial number has changed, the slave begins a zone transfer.

> SOA 记录中的 Serial（序列号）字段包含一个序列号（可以是任意值，也可以编码为具有特定含义），它充当主服务器区域数据库的版本号。每次修改该区域的主文件时（无论是手动编辑还是通过其他方式自动修改），该序列号都会递增。因此，从服务器可以通过查看最新 SOA 记录中的 Serial 字段是否大于上次轮询主服务器时存储的数值，来检测主服务器上是否发生了变更。如果序列号已发生变化，从服务器就会启动区域传输。

Three other fields in the SOA record control the timing that slave name servers use for polling and updating their information:

> SOA 记录中的另外三个字段控制着从域名服务器用于轮询和更新信息的时间间隔：

- **Refresh** This field specifies how many seconds a slave server waits between attempts to check for an update on the master. Assuming the slave can make contact, this is the longest period of time that data on a slave will become stale when the master changes.

> - **Refresh（刷新时间）**：该字段指定从服务器在两次检查主服务器更新的尝试之间等待的秒数。假设从服务器能够与主服务器建立联系，那么这就是主服务器变更后从服务器上的数据可能保持过时的最长时间。

- **Retry** This field controls how long the slave must wait before trying again to check in with the master if its last attempt failed. This is used to prevent rapid-fire attempts to contact a master that may clog the network.

> - **Retry（重试时间）**：该字段控制当上一次检查尝试失败时，从服务器在再次尝试联系主服务器之前必须等待的时间。这用于防止因高频重复尝试联系主服务器而造成网络拥塞。

- **Expire:** If, for whatever reason, the slave name server is not able to make contact with the master for a number of seconds given by this field’s value, it must assume that the information it has is stale and stop using it. This means that it will stop acting as an authoritative name server for the zone until it receives an update.

> **Expire（过期时间）：** 如果出于某种原因，从域名服务器在该字段值所指定的秒数内无法与主域名服务器建立联系，它必须假定自己所拥有的信息已经过时并停止使用。这意味着在收到更新之前，它将停止作为该区域的权威域名服务器运行。

The fact that these parameters are part of the SOA record for the zone gives the administrator of the zone complete control over how often master name servers are updated. In a small zone where changes are rare, the interval between checks made by the slave servers can be increased; for larger zones or ones that are changed often, the Refresh interval can be decreased.

> 这些参数属于区域的 SOA 记录，这使得区域管理员能够完全控制主域名服务器相关数据的更新频率。在变更很少的小型区域中，可以增大从服务器执行检查的时间间隔；而对于较大或频繁变更的区域，则可以缩短 Refresh（刷新）间隔。

### Zone Transfer Mechanism

> ### 区域传送机制

When a zone transfer is required, it is accomplished using a DNS query sent to the master server using the regular DNS query/response messaging method used for name resolution (discussed in the next section). A special DNS question type, called AXFR (address transfer) is used to initiate the zone transfer. The server will then transfer the RRs for the zone using a series of DNS response messages (assuming that the server that requested the transfer is authorized to do so). Since it’s important that zone transfers be received reliably, and since the amount of data to be sent is large and needs to be managed, a Transmission Control Protocol (TCP) session must first be established and used for zone transfers. This is in contrast to the simpler User Datagram Protocol (UDP) transport used for regular DNS messages (as described in the section discussing the use of UDP and TCP for DNS at the start of Chapter 57).

> 当需要执行区域传送时，它会通过使用常规的 DNS 查询/响应消息传递方式（用于域名解析，将在下一节讨论）向主服务器发送 DNS 查询来完成。为了发起区域传送，会使用一种称为 AXFR（地址传送）的特殊 DNS 查询类型。随后，服务器会通过一系列 DNS 响应消息传送该区域的资源记录（RR）（前提是请求传送的服务器已获得相应授权）。由于确保区域传送被可靠接收非常重要，而且需要发送的数据量很大并需要进行管理，因此必须先建立并使用传输控制协议（TCP）会话来执行区域传送。这与常规 DNS 消息所使用的更简单的用户数据报协议（UDP）传输方式形成对比（如第 57 章开头讨论 DNS 使用 UDP 和 TCP 的部分所述）。

Once the zone transfer is complete, the slave name server will update its database and return to regular operation. It will continue to perform regular polls of the master server every Refresh seconds. If it has a problem with a regular poll, it will try again after Retry seconds. Finally, if an amount of time equal to Expires seconds elapses, the slave name server will stop serving data from the zone until it reestablishes contact with the primary name server.

> 区域传送完成后，从域名服务器会更新其数据库并恢复正常运行。它将继续每隔 Refresh 秒对主服务器执行一次常规轮询。如果常规轮询出现问题，它将在 Retry 秒后重试。最后，如果经过的时间达到 Expires 秒，从域名服务器将停止提供该区域的数据，直到它重新与主域名服务器建立联系。

> **[Key Concept / 核心概念]** Slave name servers do not have their DNS information managed directly by an administrator. Instead, they obtain information from their master name server on a periodic basis through a process called a zone transfer. Several fields in the Start Of Authority (SOA) DNS RR control the zone transfer process, including specifying how often transfers are done and how slave name servers handle problem conditions such as an inability to contact the master server.
>
> 从域名服务器的 DNS 信息并非由管理员直接管理。相反，它们通过称为区域传送（zone transfer）的过程，定期从主域名服务器获取信息。DNS 的起始授权机构（SOA）资源记录中的若干字段控制着区域传送过程，包括指定传送执行的频率，以及从域名服务器如何处理无法联系主服务器等异常情况。

Note that the DNS Notify feature is an enhancement to the basic zone status check/zone transfer model. It allows the master server to notify a slave server when the master’s database has changed. Another new feature allows only part of a zone to be transferred instead of the entire zone. See the discussion of DNS name server enhancements later in this chapter for more information.

> 请注意，DNS 通知（DNS Notify）功能是对基本区域状态检查/区域传送模型的增强。它允许主服务器在其数据库发生变更时通知从服务器。另一项新功能允许仅传送区域的一部分，而不是整个区域。有关更多信息，请参见本章稍后关于 DNS 域名服务器增强功能的讨论。

## DNS Root Name Servers

> ## DNS 根域名服务器

DNS is strongly oriented around the notion of hierarchical structure. The name space, registration authorities, and name servers are all arranged in a tree structure. Like these structures, the name resolution process is also hierarchical. As explained in Chapter 53, a fully qualified domain name (FQDN) is resolved by starting with the least specific domain name element (label) and working toward the most specific one.

> DNS 高度围绕层次结构的概念构建。命名空间、注册机构和域名服务器均按树形结构组织。与这些结构一样，域名解析过程也是分层的。如第 53 章所述，完全限定域名（FQDN）的解析是从最不具体的域名元素（标签）开始，逐步向最具体的元素推进。

Naturally, the least specific portion of every name is the root node under which the entire DNS structure exists. This means that, absent caching and other performance enhancements, all name resolution begins with the root of the name tree. We find here a set of name servers that are responsible for name server functions for the DNS root: the DNS root name servers.

> 自然而然地，每个域名中最不具体的部分就是整个 DNS 结构赖以存在的根节点。这意味着，在没有缓存和其他性能增强机制的情况下，所有域名解析都从域名树的根部开始。在这里，我们可以看到一组负责 DNS 根域名服务器功能的服务器：DNS 根域名服务器。

Like all name servers, DNS root name servers store information about and provide name resolution services for all the nodes within the root zone. This includes certain specific TLDs and subdomains. Most TLDs, however, are in their own zones. The root name servers are used as the “go-to” spot to obtain the names and addresses of the authoritative servers for each of these TLDs. For example, if we want to resolve the name www.xyzindustries.co.uk, the root name servers are where a resolver would find the identity of the name server that is responsible for .UK.

> 与所有域名服务器一样，DNS 根域名服务器存储根区域内所有节点的信息，并为其提供域名解析服务。这包括某些特定的顶级域（TLD）和子域。然而，大多数 TLD 都位于各自独立的区域中。根域名服务器被用作获取每个 TLD 的权威服务器名称和地址的“必经之地”。例如，如果我们想要解析域名 www.xyzindustries.co.uk，解析器就会在根域名服务器处查找负责 .UK 的域名服务器的身份信息。

### Root Name Server Redundancy

> ### 根域名服务器的冗余性

Clearly, these root name servers are extremely important to the functioning of the DNS system as a whole. If anything were to ever happen to cause the root name servers to stop operating, the entire DNS system would essentially shut down. For this reason, there obviously isn’t just one root server, nor are there two or three; there are (at present) thirteen different root name servers.

> 显而易见，这些根域名服务器对整个 DNS 系统的运行至关重要。如果发生任何导致根域名服务器停止运行的情况，整个 DNS 系统实质上将会瘫痪。因此，根服务器显然不可能只有一台，也不只是两三台；（目前）共有十三台不同的根域名服务器。

In fact, there are actually far more than 13 physical servers. Most of the 13 name servers are implemented as clusters of several independent physical hardware servers. Some are distributed collections of servers that are in different physical locations. The best example is the F root server, which has been implemented as a set of more than a dozen mirrors in various places around the world, to provide better service.

> 事实上，物理服务器的数量远远不止 13 台。这 13 个域名服务器中的大多数都被实现为由多台独立物理硬件服务器组成的集群。有些还是分布在不同物理位置的服务器集合。最好的例子是 F 根服务器，它已在世界各地部署为十几个镜像站点，以提供更好的服务。

The principles of redundancy that are a good idea for choosing a secondary name server for a regular domain obviously apply that much more to the root. This is why the various physical devices that compose the 13 root servers are all located in different places all around the globe. Many of them are in the United States, but even these are in many locations throughout the country (albeit concentrated in a couple of hot spots in California and near Washington, DC) and are set up to use different networks to connect to the Internet.

> 在为普通域名选择辅助域名服务器时所遵循的冗余原则，显然更应大力应用于根域名。正因如此，构成这 13 个根服务器的各种物理设备都分布在世界各地的不同地点。其中许多位于美国，但即使是这些设备也分散在全国多个位置（尽管主要集中在加利福尼亚州和华盛顿特区附近的几个热点地区），并且配置为通过不同的网络连接到互联网。

The root name servers are, of course, rather powerful. Despite there being several dozen pieces of hardware to spread the load, they must each handle large amounts of data, 24 hours a day. They are run by networking professionals who ensure that they function efficiently. An Internet standard, RFC 2870, “Root Name Server Operational Requirements,” spells out the basic rules and practices for the operation of these name servers. It specifies extensive procedures for ensuring the security of the servers and for avoiding performance problems due to their pivotal role.

> 当然，根域名服务器的性能非常强大。尽管有数十台硬件设备来分担负载，但它们中的每一台仍必须全天 24 小时处理海量数据。它们由网络专业人员负责运维，以确保高效运行。一项名为 RFC 2870《根域名服务器运行要求》（“Root Name Server Operational Requirements”）的互联网标准详细规定了这些域名服务器运行的基本规则和实践。它制定了全面的流程，以确保服务器的安全，并避免因它们的关键地位而引发性能问题。

> **[Key Concept / 核心概念]** Information about the DNS root and its TLDs is managed by a set of root name servers. These servers are essential to the operation of DNS. They are arranged into 13 groups and physically distributed around the world.
>
> 关于 DNS 根及其顶级域（TLD）的信息由一组根域名服务器进行管理。这些服务器对 DNS 的运行至关重要。它们被编成 13 组，并在物理上分布于世界各地。

Despite all the efforts taken to ensure that the root servers are widely distributed and secure, they still collectively represent a point of weakness in the global Internet. Millions and millions of people depend on these servers. There have been incidents in the past where rogue elements on the Internet have attempted to disrupt DNS by attacking the root name servers. One widely publicized incident was a denial-of-service (DoS) attack against the root servers on October 21, 2002. The attack failed, but it significantly raised awareness of the importance of these servers and how essential DNS security is.

> 尽管人们已尽一切努力确保根服务器分布广泛且安全可靠，但它们作为一个整体，仍然是全球互联网中的一个薄弱环节。数以百万计的人依赖着这些服务器。过去曾发生过互联网上的恶意势力试图通过攻击根域名服务器来破坏 DNS 的事件。其中一起广为人知的事件是 2002 年 10 月 21 日针对根服务器的拒绝服务（DoS）攻击。那次攻击以失败告终，但它极大地提高了人们对这些服务器重要性以及 DNS 安全必要性的认识。

### Current Root Name Servers

> ### 当前的根域名服务器

Originally, the root name servers were given domain names reflecting the organizations that ran them. In these historical names, we can see a veritable who’s who of the big players in the development of the Internet: the Information Sciences Institute (ISI), National Aeronautics and Space Administration (NASA), United States military, and others. Several of the servers are still run by government agencies or the United States military, where added security can be put into place to protect them. For convenience, however, all the root name servers are now given alphabetical letter names in the special domain root-servers.net.

> 最初，根域名服务器被赋予反映其运营机构的域名。在这些历史名称中，我们可以看到一份名副其实的互联网发展巨擘名录：信息科学研究所（ISI）、美国国家航空航天局（NASA）、美国军方以及其他机构。其中几台服务器至今仍由政府机构或美国军方运营，以便部署额外的安全措施加以保护。不过，为了方便起见，所有根域名服务器现在都在专用域 root-servers.net 下被赋予了按字母顺序排列的名称。

Table 55-2 shows the most current information about the DNS root name servers as of the date of publishing of this book. For your interest and amusement, I have also mapped the locations of these servers in Figure 55-2.

> 表 55-2 列出了截至本书出版之日关于 DNS 根域名服务器的最新信息。为了让读者觉得有趣并方便查看，我还在图 55-2 中标出了这些服务器的地理位置。

![Table 55-2: Internet DNS Root Name Servers](images/table_55_2.png)

![Table 55-2: Internet DNS Root Name Servers (continued)](images/table_55_2_cont.png)

![Figure 55-2: Geographic locations of Internet DNS root name servers / 图 55-2：互联网 DNS 根域名服务器的地理位置](images/fig_55_2.png)

The current list of root name servers can be found in the file ftp://ftp.rs.internic.net/domain/named.root. You can also find the information in a more user-friendly format at http://www.root-servers.org.

> 最新的根域名服务器列表可以在文件 ftp://ftp.rs.internic.net/domain/named.root 中找到。你也可以在 http://www.root-servers.org 上以更便于阅读的格式查看这些信息。

## DNS Name Server Caching

> ## DNS 域名服务器缓存

Most of the grunt work done by name servers is responding to name resolution requests. Busy servers—like the root name servers, the ones that carry zone information for the TLDs, and ones that serve very busy zones—must handle hundreds or even thousands of name resolution requests each second. Each of these requests takes time and resources to resolve and takes internetwork bandwidth away from the business of transferring data. It is essential, therefore, that DNS server implementations employ mechanisms to improve their efficiency and cut down on unnecessary name resolution requests. One of the most important of these is caching.

> 域名服务器所做的大部分繁重工作就是响应域名解析请求。繁忙的服务器——例如根域名服务器、承载 TLD 区域信息的服务器以及服务于非常繁忙区域的服务器——每秒必须处理数百甚至数千个域名解析请求。解析这些请求中的每一个都需要耗费时间和资源，并且会占用原本用于数据传输的网际带宽。因此，DNS 服务器实现必须采用相应机制来提高效率，并减少不必要的域名解析请求。其中最重要的机制之一就是缓存（caching）。

### Name Server Caching

> ### 域名服务器缓存

The word cache refers to a store, or a place where something is kept. In the computer world, the term usually refers to an area of memory set aside for storing information that has been recently obtained so it can be used again. In the case of DNS, caching is used by DNS name servers to store the results of recent name resolution and other requests, so that if the request occurs again, it can be satisfied from the cache without requiring another complete run of the name resolution process. Due to how most people use computers, a particular request is often followed by another request for the same name, so caching can significantly reduce the number of requests that result in complete name resolution procedures.

> “cache（缓存）”一词指的是仓库或存放物品的地方。在计算机领域，该术语通常指专门划出的一块内存区域，用于存储最近获取的信息以便再次使用。就 DNS 而言，DNS 域名服务器利用缓存来存储最近的域名解析结果及其他请求的结果，这样当相同的请求再次发生时，就可以直接从缓存中予以满足，而无需再次运行完整的域名解析流程。由于大多数人使用计算机的习惯，某一次特定请求之后往往紧接着又是一次针对同一域名的请求，因此缓存能够显著减少触发完整域名解析过程的请求数量。

An example is the best way to illustrate this. Suppose you are using a host on your company’s local network. This host is probably configured to use your company’s DNS name server to handle resolution requests. You type www.xyzindustries.com into your web browser, which causes a resolution attempt to be made for that address. Most likely, your local DNS server doesn’t know that name, so it will follow the complete name resolution process (described in Chapter 56) to get its address. After doing this, your local DNS server will cache the name www.xyzindustries.com and the address associated with it.

> 用一个例子来说明这一点再合适不过。假设你正在使用公司局域网中的一台主机。这台主机很可能配置为使用公司的 DNS 域名服务器来处理解析请求。你在 Web 浏览器中输入 www.xyzindustries.com，这将触发对该地址的解析尝试。很有可能，你的本地 DNS 服务器并不知道这个域名，因此它将遵循完整的域名解析过程（将在第 56 章中描述）来获取其地址。完成解析后，本地 DNS 服务器就会将域名 www.xyzindustries.com 及其关联的地址缓存起来。

If you click a link for a page at that website, that new page will also probably be somewhere at the www.xyzindustries.com site. This will result in another DNS resolution request being sent off to your local DNS server. However, this time, the local server will not need to perform a resolution. It remembers that this name is in its cache and returns the saved address for the name immediately. Voilà! You get your answer faster, and unnecessary Internet traffic is avoided.

> 如果你点击该网站上某个页面的链接，这个新页面很可能也位于 www.xyzindustries.com 站点下。这将导致向本地 DNS 服务器发送另一次 DNS 解析请求。然而，这一次本地服务器不需要执行解析操作。它记得这个域名已经在缓存中，于是会立即返回为该域名保存的地址。瞧！你更快地得到了答案，同时也避免了不必要的互联网流量。

> **[Key Concept / 核心概念]** Caching is an essential efficiency feature that reduces DNS message traffic by eliminating unnecessary requests for recently resolved names. Whenever a name is resolved, the resulting DNS information is cached so it can be used for subsequent requests that occur shortly thereafter.
>
> 缓存是一项至关重要的效率特性，它通过消除针对近期已解析域名的不必要请求来减少 DNS 消息流量。每当一个域名被解析后，所得的 DNS 信息都会被缓存下来，以便用于随后不久发生的请求。

Of course, things aren’t entirely this simple. One very important issue that comes up with every caching system, including the one used in DNS, is the matter of the freshness of the cache.

> 当然，事情并没有这么简单。每一个缓存系统（包括 DNS 使用的缓存系统）都会面临一个非常重要的问题，那就是缓存的新鲜度（freshness）。

### Caching Data Persistence and the Time to Live Interval

> ### 缓存数据的持久性与生存时间间隔

Suppose your local DNS server resolves the name www.xyzindustries.com, and then caches its address. In this example, where you click a link a few seconds after the XYZ Industries home page loads, you aren’t likely to be too concerned about how fresh the DNS data is. But how about if you shut down your computer to go on vacation for two weeks, and then come back to work and type the name into your browser again. If your local server still has the name in its cache, how do you know the IP address of www.xyzindustries.com hasn’t changed during that two-week period?

> 假设你的本地 DNS 服务器解析了域名 www.xyzindustries.com 并缓存了它的地址。在上述例子中，你在 XYZ Industries 首页加载几秒钟后就点击了一个链接，此时你不太可能担心 DNS 数据是否够新。但如果你关闭电脑去度假两周，回来上班后又在浏览器中输入了这个域名，情况会怎样呢？如果本地服务器的缓存中仍然存有该域名，你怎么知道 www.xyzindustries.com 的 IP 地址在这两周内没有发生变化？

Two different mechanisms are used to address this issue. The first is that when data is cached, the caching server also makes a note of the authoritative server from which it came. When a resolver (client) asks for a name resolution and the address is drawn from the cache, the server marks the answer as non-authoritative to clearly tell the client that the name came from the cache. The server also supplies the name of the authoritative server that originally supplied the data.

> 为解决这一问题，系统采用了两种不同的机制。第一种机制是：当数据被缓存时，缓存服务器还会记录下该数据来自哪台权威服务器。当解析器（客户端）请求域名解析且地址取自缓存时，服务器会将应答标记为“非权威（non-authoritative）”，以明确告知客户端该域名来自缓存。同时，服务器还会提供最初提供该数据的权威服务器的名称。

The client then has a choice: It can either use the non-authoritative answer or issue a request for a fresh name resolution from the authoritative server. This is a trade-off between performance (using the cached data) and currency (asking for a fresh resolution each time). Usually, the cached data can be used safely, because DNS information doesn’t change very often.

> 此时客户端便有了选择：它既可以使用这个非权威应答，也可以向权威服务器发出请求以获取一次全新的域名解析。这是性能（使用缓存数据）与时效性（每次都请求最新解析）之间的权衡。通常情况下，缓存数据可以安全地使用，因为 DNS 信息并不会非常频繁地发生变化。

The second technique for ensuring that caching data doesn’t get too old is a procedure for limiting the persistence of DNS cached data. Each RR has associated with it a time interval, called the Time to Live (TTL). Whenever an RR is read from a server, the TTL for the record is also read. Any server caching the record is supposed to discard the record after that time interval expires.

> 确保缓存数据不会过于陈旧的第二种技术，是限制 DNS 缓存数据的持久时间。每条资源记录（RR）都关联着一个时间间隔，称为生存时间（Time to Live，TTL）。每当从服务器读取一条 RR 时，同时也会读取该记录的 TTL。任何缓存了该记录的服务器，都应该在该时间间隔到期后将记录丢弃。

Each zone also has associated with it a default value for the TTL field to be applied to all records in the zone. This allows an administrator to select a TTL value for all records in a zone without needing to enter TTL numbers for each record individually. At the same time, the administrator can assign an override TTL value to any records that need a number that is different from the default. This default TTL was originally kept in the special SOA RR for each zone, but is now handled using a special directive in the zone’s master file.

> 每个区域还会关联一个 TTL 字段的默认值，应用于该区域内的所有记录。这使得管理员能够为区域中的所有记录选择一个 TTL 值，而无需逐条输入 TTL 数值。同时，管理员也可以为任何需要不同于默认值的记录指定一个覆盖（override）TTL 值。这个默认 TTL 最初存放在每个区域专用的 SOA RR 中，但现在则是通过区域主文件中的一条特殊指令来处理的。

> **[Note / 注意]** This Time to Live (TTL) field is not related to the one used in Internet Protocol (IP) datagrams (see Chapter 21). Obviously, IP and DNS are totally different protocols, but more than that, the TTL fields in IP and DNS don’t have the same meaning at all.
>
> 此处的生存时间（TTL）字段与互联网协议（IP）数据报中使用的 TTL 字段没有任何关系（见第 21 章）。显然，IP 和 DNS 是完全不同的协议，而且更重要的是，IP 和 DNS 中的 TTL 字段含义也完全不同。

It’s worth emphasizing that DNS gives control over caching to the owner of the record, not whoever is running the DNS server doing the caching. While it is possible for a particular caching server to override the TTL and specify how long data will be held in its own cache, DNS is not supposed to work that way. The ability to specify a TTL on a record-by-record basis allows the persistence of cache data to be tailored to the needs of the individual data elements. Data that changes often can be given a small TTL value; infrequently modified records can be given a higher TTL. Selecting the TTL value must be done carefully. This is another trade-off between performance (which is optimized with higher TTL values, reducing the number of queries made for cached data) and freshness of the data (which increases as the TTL values are lowered).

> 值得强调的是，DNS 将缓存的控制权交给了记录的所有者，而不是运行缓存 DNS 服务器的人。虽然某台特定的缓存服务器有可能覆盖 TTL 并自行指定数据在其缓存中保留的时长，但 DNS 原本并不应该这样工作。能够逐条记录指定 TTL，使得缓存数据的持久时间可以根据各个数据元素的需求进行定制。频繁变更的数据可以设置较小的 TTL 值；不常修改的记录则可以设置较高的 TTL 值。选择 TTL 值时必须谨慎权衡。这是性能（较高的 TTL 值可减少针对缓存数据的查询次数，从而优化性能）与数据新鲜度（降低 TTL 值可提高新鲜度）之间的又一次权衡。

> **[Key Concept / 核心概念]** Cached information can become stale over time and result in incorrect responses sent to queries. Each RR can have associated with it a time interval, called the Time to Live (TTL), that specifies how long the record may be held in a cache. The value of this field is controlled by the owner of the RR, who can tailor it to the specific needs of each RR type.
>
> 缓存信息会随着时间的推移而过期，并可能导致对查询返回错误的响应。每条 RR 都可以关联一个称为生存时间（TTL）的时间间隔，用来指定该记录在缓存中可以保留多长时间。该字段的值由 RR 的所有者控制，所有者可以根据每种 RR 类型的具体需求来调整它。

### Negative Caching

> ### 否定缓存

Classic DNS caching stores only the results of successful name resolutions. It is also possible for DNS servers to cache the results of unsuccessful name resolution attempts; this is called negative caching. To extend the example we’ve been using in this section, suppose you mistakenly thought the name of the company’s website was www.xyz-industries.com and typed that into your browser. Your local DNS server would be unable to resolve the name and would mark that name as unresolvable in its cache—a negative cache entry.

> 经典的 DNS 缓存仅存储成功的域名解析结果。DNS 服务器也可以缓存失败的域名解析尝试的结果，这称为否定缓存（negative caching）。沿用本节一直使用的例子，假设你误以为公司网站的名称是 www.xyz-industries.com 并将其输入浏览器。你的本地 DNS 服务器将无法解析该域名，并会在其缓存中将该域名标记为不可解析——即一条否定缓存条目。

Suppose you typed the name in incorrectly because someone mistyped it on an internal memo. If a colleague later tried the same name, the DNS server would say, “I already know this is a bogus name,” and not try to resolve it again. Since there is no RR for an invalid name, the server itself must decide how long to cache this negative information. Negative caching improves performance because resolving a name that doesn’t exist takes resources, just as resolving an existing one does. Note that regular caching is sometimes called positive caching to contrast it with negative caching.

> 假设你之所以输错域名，是因为有人在内部备忘录中打错了字。如果同事稍后也尝试访问同一个域名，DNS 服务器就会说：“我已经知道这是一个假域名了”，而不会再去尝试解析它。由于无效域名没有对应的 RR，服务器本身必须决定将这些否定信息缓存多长时间。否定缓存提高了性能，因为解析一个不存在的域名同样需要消耗资源，就像解析已存在的域名一样。请注意，为了与否定缓存区分开来，常规缓存有时被称为肯定缓存（positive caching）。

The value to be used for negative caching in a zone is now specified by the Minimum field in the SOA RR for each zone. As mentioned in the previous section, this was formerly used to specify the default TTL for a zone.

> 区域中用于否定缓存的值现在由每个区域的 SOA RR 中的 Minimum（最小值）字段指定。如前一节所述，该字段以前用于指定区域的默认 TTL。

## DNS Name Server Load Balancing

> ## DNS 域名服务器负载均衡

The Address (A) RR is the most fundamental one in DNS, since it records an actual mapping between a domain name and an IP address. Let’s consider for a moment one of the words in that sentence in more detail. No, I don’t mean address or RR or mapping. I mean the word an!

> 地址（A）资源记录是 DNS 中最基本的记录，因为它记录了域名与 IP 地址之间的实际映射。让我们稍微仔细地琢磨一下这句话中的一个词。不，我指的不是 address、RR 或 mapping，而是“an（一个）”这个词！

The Address record mentions only a single address for each domain name. This means that each domain name maps to only a single physical hardware device. When the number of requests that a particular server or other device needs to handle is relatively small, this is not a problem; the function can usually be implemented using a single physical hardware device. If the server gets busier, the usual solution is to throw more hardware at the problem—get a bigger machine.

> 地址记录为每个域名只提及一个地址。这意味着每个域名仅映射到一台物理硬件设备。当特定服务器或其他设备需要处理的请求数量相对较少时，这并不是问题，通常用一台物理硬件设备就能实现所需功能。如果服务器变得更加繁忙，常见的解决办法是投入更多硬件——换一台更强大的机器。

However, some hosts on a large internetwork, especially the Internet, feature servers that must handle tremendous amounts of traffic from many clients. There simply is no single hardware device that can readily handle the traffic of a site like www.cnn.com or www.microsoft.com, for example, without becoming unwieldy. Sites like these must use a technique called load balancing to spread requests across multiple hardware servers.

> 然而，大型网际网络（尤其是互联网）上的某些主机包含必须处理来自众多客户端的海量流量的服务器。例如，根本没有任何一台单一的硬件设备能够轻松应对像 www.cnn.com 或 www.microsoft.com 这样网站的流量而不变得笨重难用。像这样的站点必须使用一种称为负载均衡（load balancing）的技术，将请求分散到多台硬件服务器上。

### Using Multiple Address Records to Spread Out Requests to a Domain

> ### 使用多条地址记录分散对同一域名的请求

One simple way to do load balancing would be to have multiple machine names. For example, CNN could create several different websites called www1.cnn.com, www2.cnn.com, and so on, each pointing to a different hardware device. DNS certainly supports this type of solution. The problem with this solution is that it is cumbersome; it requires users to remember multiple server names.

> 实现负载均衡的一种简单方法是拥有多个机器名。例如，CNN 可以创建几个不同的网站，名为 www1.cnn.com、www2.cnn.com 等，每个都指向一台不同的硬件设备。DNS 当然支持这种解决方案。但这种方案的问题在于它非常繁琐：它要求用户记住多个服务器名称。

It would be better if we could balance the load automatically. DNS supports this by providing a simple way to implement load balancing. Instead of specifying a single Address RR for a name, we can create several such records, thereby associating more than one IP address with a particular DNS name. When we do this, each time the authoritative name server for the zone in which that name exists resolves that name, it sends all the addresses on the list back to the requester. The server changes the order of the addresses supplied in the response, choosing the order randomly or in a sequential, round-robin fashion. The client will usually use the first address in the list returned by the server, so by changing the list, the server ensures that requests for that device’s name are resolved to multiple hardware units.

> 如果能够自动实现负载均衡，那就更好了。DNS 通过提供一种简单的方法来实现负载均衡来支持这一需求。我们不必为某个域名只指定一条地址 RR，而是可以创建多条这样的记录，从而将多个 IP 地址与一个特定的 DNS 域名关联起来。这样一来，每当该域名所在区域的权威域名服务器解析这个域名时，它都会将列表中的所有地址发送回请求方。服务器会改变响应中所提供地址的顺序，既可以随机排序，也可以按顺序轮询（round-robin）的方式排列。客户端通常会使用服务器返回列表中的第一个地址，因此通过改变列表顺序，服务器就确保了对该设备名称的请求会被解析到多台硬件单元上。

> **[Key Concept / 核心概念]** Rather than creating a single Address (A) RR for a DNS domain name, it is possible to create multiple ones. This associates several IP addresses with one name, which can be used to spread a large number of requests for one domain name over many physical IP devices. This allows DNS to implement load balancing for busy Internet servers.
>
> 可以为一个 DNS 域名创建多条地址（A）RR，而不是只创建一条。这将多个 IP 地址与一个域名关联起来，从而可用于将针对同一域名的大量请求分散到多台物理 IP 设备上。这使得 DNS 能够为繁忙的互联网服务器实现负载均衡。

As Internet traffic increases, load balancing is becoming more popular. In early 2003, I saw a survey that indicated approximately 10 percent of Internet names at that time used load balancing—a fairly significant number. Most employed either two or three addresses, but some used as many as sixty addresses! Incidentally, at last check, www.cnn.com was associated with eight different IP addresses. (You can check the number of addresses associated with a name using the host command, as described in Chapter 88.)

> 随着互联网流量的增长，负载均衡正变得越来越流行。在 2003 年初，我看到一项调查显示，当时大约有 10% 的互联网域名使用了负载均衡——这是一个相当可观的比例。大多数站点使用两到三个地址，但有些站点使用的地址多达六十个！顺便提一下，据我最后一次检查，www.cnn.com 关联了八个不同的 IP 地址。（你可以使用第 88 章中介绍的 host 命令来检查与某个域名关联的地址数量。）

### Using Multiple DNS Servers to Spread Out DNS Requests

> ### 使用多台 DNS 服务器分散 DNS 请求

The term DNS load balancing also has a completely different meaning from what I described in the previous section. In the discussion of DNS server roles, I talked about how each zone should have at least one slave (secondary) DNS server in addition to the master (primary) server. The usually stated main reason for this is redundancy, in case something happens to cause the master server to fail. However, having a slave server can also allow the load of DNS resolution requests to be balanced between the servers. In fact, some busy domains have more than two servers specifically for this reason.

> “DNS 负载均衡”这个术语还有一种与我在上一节中描述的完全不同的含义。在讨论 DNS 服务器角色时，我曾提到每个区域除主（primary）服务器外，至少应有一台从（secondary）DNS 服务器。通常人们给出的主要原因是冗余，以防主服务器发生故障。然而，拥有从服务器还可以让 DNS 解析请求的负载在多台服务器之间实现均衡。事实上，有些繁忙的域名专门为此配置了超过两台服务器。

Thus, DNS load balancing can refer to either using DNS to spread the load of requests (such as web page requests) to a device that is named using DNS or to spreading the load of DNS requests themselves.

> 因此，DNS 负载均衡既可以指利用 DNS 将针对某台以 DNS 命名的设备的请求负载（例如网页请求）分散开来，也可以指将 DNS 请求本身的负载分散开来。

## DNS Name Server Enhancements

> ## DNS 域名服务器增强功能

The fundamentals of operation of DNS servers, as explained in the preceding sections in this chapter, are specified in the main DNS standards, RFC 1034 and 1035. These documents are pretty old by computer industry standards; they were published in 1987. To the credit of the designers of DNS, most of what they originally put into the DNS protocol is still valid and in use today. The creators of DNS knew that it had to be able to scale to a large size, and the system has successfully handled the expansion of the Internet to a degree far beyond what anyone could have imagined 15 or so years ago.

> 如本章前几节所阐述的，DNS 服务器运行的基本原理规定在主要的 DNS 标准 RFC 1034 和 RFC 1035 中。按计算机行业的标准来看，这些文档相当古老，它们发布于 1987 年。值得称赞的是，DNS 的设计者们最初写入 DNS 协议中的大部分内容至今依然有效且仍在使用。DNS 的创建者们深知它必须能够扩展到很大的规模，而该系统也成功地应对了互联网的扩张，其扩张程度远远超出了大约 15 年前任何人的想象。

As originally defined, DNS requires that DNS information be updated manually by editing master files on the master server for a zone. The zone is then copied in its entirety to slave servers using the polling/zone-transfer mechanism described earlier in this chapter. This method is satisfactory when the internetwork is relatively small and changes to a zone are made infrequently. However, in the modern Internet, large zones may require nearly constant changes to their RRs. Hand-editing and constantly copying master files can be impractical, especially when they grow large, and having slave servers get out of date between zone transfers may lead to reliability and performance concerns. For these reasons, several enhancements to the operation of DNS servers have been proposed over the years. We’ll take a closer look at three of them here: DNS Notify, incremental zone transfers, and Dynamic DNS.

> 根据最初的定义，DNS 要求通过手动编辑区域主服务器上的主文件来更新 DNS 信息。然后，使用本章前面描述的轮询/区域传送机制，将该区域完整地复制到从服务器上。当网际网络相对较小且区域变更不频繁时，这种方法是令人满意的。然而，在现代互联网中，大型区域可能需要几乎持续不断地更改其 RR。手动编辑并不断复制主文件可能变得不切实际，尤其是在主文件变得庞大时；而且从服务器在两次区域传送之间处于过时状态，可能会引发可靠性和性能方面的担忧。基于这些原因，多年来人们提出了多项针对 DNS 服务器运行的增强功能。这里我们将仔细看看其中的三项：DNS 通知（DNS Notify）、增量区域传送（incremental zone transfer）和动态 DNS（Dynamic DNS）。

### Automating Zone Transfers: DNS Notify

> ### 自动化区域传送：DNS 通知

The first problem that many DNS administrators wanted to tackle was the reliance on polling for updating slave name servers. Imagine that you placed an order for a new music CD at your favorite online music store, but it was out of stock—backordered. Which makes more sense: having you call them every six hours to ask if your CD has arrived yet, or having the store simply call you when it shows up?

> 许多 DNS 管理员想要解决的第一个问题是更新从域名服务器时对轮询的依赖。想象一下，你在自己最喜欢的网上音乐商店订购了一张新音乐 CD，但它缺货了——处于延期交货状态。哪种方式更合理：是你每隔六小时打电话问他们你的 CD 到了没有，还是由商店在 CD 到货时直接打电话通知你？

The answer is so obvious that the question seems ridiculous. Yet DNS uses the first model: slave name servers must constantly call up their zone masters and ask them, “Has anything changed yet?” This both generates unnecessary traffic and results in the slave name server being out of date from the time the master does change until the next poll is performed. Tweaking the Refresh time for the zone allows only the choice between more polls or more staleness when changes happen; neither is really good.

> 答案是如此显而易见，以至于这个问题看起来有些荒谬。然而，DNS 采用的正是第一种模式：从域名服务器必须不断地联系其区域主服务器并询问：“有变化了吗？”这不仅会产生不必要的流量，而且还会导致从主服务器发生变更到下一次轮询执行之间的这段时间里，从域名服务器的数据一直处于过时状态。调整区域的 Refresh（刷新）时间只能在“更频繁的轮询”和“变更发生后更长时间的过时”之间做选择，两者都不太理想。

To improve this situation, a new technique was developed and formalized in RFC 1996, published in 1996 (weird coincidence!). This standard, “A Mechanism for Prompt Notification of Zone Changes (DNS NOTIFY),” defines a new DNS message type called Notify and describes a protocol for its use. The Notify message is a variation on the standard DNS message type, with some of the fields redefined to support this new feature.

> 为了改善这种状况，人们开发了一项新技术，并于 1996 年将其正式确立为 RFC 1996（真是奇妙的巧合！）。这项名为《区域变更即时通知机制（DNS NOTIFY）》（“A Mechanism for Prompt Notification of Zone Changes (DNS NOTIFY)”）的标准定义了一种称为 Notify 的新 DNS 消息类型，并描述了其使用协议。Notify 消息是标准 DNS 消息类型的一种变体，重新定义了其中的部分字段以支持这项新功能。

If both the master and slave name servers support this feature, when a modification is made to an RR, the master server will automatically send a Notify message to its slave server(s), saying, “Your CD has arrived!” er… “The database has changed.” The slave then acts as if its Refresh timer had just expired. Enabling this feature allows the Refresh interval to be dramatically increased, since slave servers don’t need to constantly poll the master for changes.

> 如果主域名服务器和从域名服务器都支持该功能，那么每当某条 RR 被修改时，主服务器就会自动向其从服务器发送一条 Notify 消息，相当于说：“你的 CD 到货了！”呃……“数据库已变更。”然后从服务器就像其 Refresh 定时器刚刚到期一样采取行动。启用此功能后，Refresh 间隔可以大幅增加，因为从服务器无需再不停地轮询主服务器以检查是否有变化。

> **[Key Concept / 核心概念]** The optional DNS Notify feature allows a master name server to inform slave name servers when changes are made to a zone. This has two advantages: It cuts down on unnecessary polling by the slave servers to find out if changes have occurred to DNS information, and it also reduces the amount of time that slave name servers have out-of-date records.
>
> 可选的 DNS 通知（DNS Notify）功能允许主域名服务器在区域发生变更时通知从域名服务器。这有两个优点：它减少了从服务器为探查 DNS 信息是否变更而进行的无谓轮询，同时还缩短了从域名服务器持有过时记录的时间。

### Improving Zone Transfer Efficiency: Incremental Transfers

> ### 提高区域传送效率：增量传送

The second issue with regular DNS is the need to transfer the entire zone whenever a change to any part of it is made. There are many zones on the Internet that have truly enormous master files that change constantly. Consider the master files for the .COM zone, for example. Having to copy the entire database to slave name servers every time there is a change to even one record is beyond inefficient—it’s downright insane!

> 常规 DNS 的第二个问题是，每当区域的任何部分发生变更时，都需要传送整个区域。互联网上有许多区域的主文件极其庞大，而且在不断变化。例如，考虑一下 .COM 区域的主文件。每次哪怕只修改一条记录，都要把整个数据库复制给从域名服务器，这已经不只是效率低下了——简直是疯狂！

RFC 1995, “Incremental Zone Transfer in DNS,” specifies a new type of zone transfer called an incremental zone transfer. When this feature is implemented on master and slave name servers in a zone, the master server keeps track of the most recent changes made to the database. Each time a slave server determines that a change has occurred and the slave’s database needs to be updated, it sends an IXFR (incremental transfer) query to the master, which contains the serial number of the slave’s current copy of the database. The master then looks to see what RRs have changed since that serial number was the current one and sends only the updated RRs to the slave server.

> RFC 1995《DNS 中的增量区域传送》（“Incremental Zone Transfer in DNS”）规定了一种称为增量区域传送（incremental zone transfer）的新型区域传送方式。当区域中的主、从域名服务器实现此功能后，主服务器会跟踪记录数据库最近发生的变更。每当从服务器确定已发生变更且需要更新其数据库时，它就会向主服务器发送一条 IXFR（增量传送）查询，其中包含从服务器当前数据库副本的序列号。然后，主服务器查找自该序列号作为当前版本以来发生了哪些 RR 变更，并仅将已更新的 RR 发送给从服务器。

To conserve storage, the master server obviously doesn’t keep all the changes made to its database forever. It will generally track the last few modifications to the database, with the serial number associated with each. If the slave sends an IXFR request that contains a serial number for which recent change information is still on the master server, only the changes are sent in reply. If the request has a serial number so old that the master server no longer has information about some of the changes since that version of the database, a complete zone transfer is performed instead of an incremental one.

> 为了节省存储空间，主服务器显然不会永久保留对其数据库所做的所有变更。它通常会跟踪数据库最近几次修改以及每次修改关联的序列号。如果从服务器发送的 IXFR 请求中包含的序列号在主服务器上仍保留有最近的变更信息，则回复中将只发送变更部分。如果请求中的序列号过于陈旧，导致主服务器不再保留自该数据库版本以来的部分变更信息，则会执行完整的区域传送，而不是增量传送。

> **[Key Concept / 核心概念]** The DNS incremental zone transfer enhancement uses a special message type that allows a slave name server to determine what changes have occurred since it last synchronized with the master server. By transferring only the changes, the amount of time and bandwidth used for zone transfers can be significantly reduced.
>
> DNS 增量区域传送增强功能使用一种特殊的消息类型，使从域名服务器能够确定自上次与主服务器同步以来发生了哪些变更。通过仅传送变更部分，区域传送所耗费的时间和带宽都可以显著减少。

### Dealing with Dynamic IP Addresses: DNS Update/Dynamic DNS

> ### 处理动态 IP 地址：DNS 更新/动态 DNS

The third problem with classic DNS is that it assumes changes are made infrequently to zones, so they can be handled by hand-editing master files. Some zones are so large that hand-editing of the master files would be nearly continuous. However, the problem goes beyond just inconvenience. Regular DNS assumes that the IP address for a host is relatively static. Modern networks, however, make use of host technologies such as the Dynamic Host Configuration Protocol (DHCP) (described in Part III-3), to assign IP addresses dynamically to devices. When DHCP is used, the IP address of each host in a zone could change on a weekly, daily, or even hourly basis! Clearly, there would be no hope of keeping up with this rate of change using a human being and a text editor.

> 经典 DNS 的第三个问题是，它假定区域的变更并不频繁，因此可以通过手动编辑主文件来处理。有些区域非常庞大，手动编辑主文件几乎需要不间断地进行。然而，问题远不止于不便。常规 DNS 假定主机的 IP 地址相对静态。但现代网络使用了动态主机配置协议（DHCP）（在第 III-3 部分中描述）等主机技术来动态地为设备分配 IP 地址。当使用 DHCP 时，区域内每台主机的 IP 地址可能会每周、每天甚至每小时发生变化！显然，仅靠人工和文本编辑器是根本无法跟上这种变更速度的。

In April 1997, RFC 2136, “Dynamic Updates in the Domain Name System (DNS UPDATE),” was published. This standard describes an enhancement to basic DNS operation that allows DNS information to be dynamically updated. When this feature is implemented, the resulting system is sometimes called Dynamic DNS (DDNS).

> 1997 年 4 月，RFC 2136《域名系统中的动态更新（DNS UPDATE）》（“Dynamic Updates in the Domain Name System (DNS UPDATE)”）正式发布。该标准描述了对基本 DNS 操作的一项增强，允许对 DNS 信息进行动态更新。实现此功能后，所得到的系统有时被称为动态 DNS（Dynamic DNS，DDNS）。

RFC 2136 defines a new DNS message type: the Update message. Like the Notify message, the Update message is designed around the structure of regular DNS messages, but with changes to the meanings of several of the fields. As the name implies, Update messages allow RRs to be selectively changed within the master name server for a zone. Using a special message syntax, it is possible to add, delete, or modify RRs.

> RFC 2136 定义了一种新的 DNS 消息类型：Update（更新）消息。与 Notify 消息一样，Update 消息也是围绕常规 DNS 消息的结构设计的，但更改了若干字段的含义。顾名思义，Update 消息允许在区域的主域名服务器中有选择地更改 RR。通过使用特殊的消息语法，可以添加、删除或修改 RR。

Obviously, care must be taken in how this feature is used, since we don’t want just anyone to be making changes willy-nilly to our master records. The standard specifies a detailed process for verifying Update messages, as well as security procedures that must be put into place so the server accepts such messages from only certain individuals or systems.

> 显然，在使用此功能时必须格外小心，因为我们不希望任何人都能随意更改我们的主记录。该标准规定了验证 Update 消息的详细流程，以及必须部署的安全措施，以确保服务器只接受来自特定个人或系统的此类消息。

Dynamic DNS allows administrators to make changes much more easily, but its true power becomes evident only when it is used to integrate DNS with other address-related protocols and services. Dynamic DNS solves a major weakness with traditional DNS: the inability to easily associate a host name with an address assigned using a protocol like DHCP.

> 动态 DNS 使管理员能够更轻松地进行更改，但只有当它用于将 DNS 与其他地址相关协议和服务集成时，其真正的威力才会显现出来。动态 DNS 解决了传统 DNS 的一个主要弱点：无法轻松地将主机名与通过 DHCP 等协议分配的地址关联起来。

With DNS servers supporting this feature, DNS and DHCP can be integrated, allowing automatic address and name assignment, and automatic update of DNS records when a host’s IP address changes. One common application of Dynamic DNS is to allow the use of DNS names by those who access the Internet using a service provider that dynamically assigns IP addresses. Dynamic DNS is similarly used by certain directory services, notably Microsoft’s Active Directory, to associate addresses with device names.

> 借助支持此功能的 DNS 服务器，DNS 和 DHCP 可以集成在一起，从而实现自动地址和名称分配，并在主机 IP 地址变更时自动更新 DNS 记录。动态 DNS 的一个常见应用是允许那些通过动态分配 IP 地址的服务提供商接入互联网的用户使用 DNS 域名。同样，某些目录服务（尤其是微软的 Active Directory）也使用动态 DNS 来将地址与设备名称关联起来。

> **[Key Concept / 核心概念]** An enhancement to DNS, commonly called Dynamic DNS (DDNS), allows DNS information in a server’s database to be updated automatically, rather than always requiring hand-editing of master files. This can not only save time and energy on the part of administrators, but it also allows DNS to better handle dynamic address assignment, such as the type performed by host configuration protocols like DHCP.
>
> DNS 的一项增强功能——通常称为动态 DNS（DDNS）——允许服务器数据库中的 DNS 信息自动更新，而不再总是需要手动编辑主文件。这不仅能为管理员节省时间和精力，还使 DNS 能够更好地处理动态地址分配，例如由 DHCP 等主机配置协议执行的地址分配。

# Chapter 56: DNS Resolution Concepts and Resolver Operations / 第 56 章：DNS 解析概念与解析器操作

In the preceding three chapters, I have described the Domain Name System (DNS) name space, authorities, registration mechanism, and name servers. These elements can all be considered part of the infrastructure of DNS; they are the parts of the system that must be established first to enable it to be used. Once we have these components in place, we can actually get down to the business at hand: name resolution. This is accomplished using a specific set of procedures carried out by DNS clients called resolvers.

> 在前几章（前三章）中，我已经介绍了域名系统（DNS）的命名空间、管理机构、注册机制以及域名服务器。这些元素都可以视为 DNS 基础设施的一部分；它们是系统投入使用前必须首先建立的部分。一旦这些组件就绪，我们就可以真正着手处理眼前的核心工作：域名解析。域名解析是由称为解析器（resolver）的 DNS 客户端执行一系列特定规程来完成的。

In this chapter, I describe DNS name resolvers and the process of name resolution itself. I begin with an overview of the functions performed by DNS resolvers and how they work in general terms. I then describe the two fundamental methods of name resolution used in DNS: iterative and recursive resolution. I discuss the way that resolvers improve efficiency through local resolution and caching. I describe the steps in the actual name resolution algorithm. I then cover two special cases of name resolution: reverse name resolution using the special IN-ADDR.ARPA domain, and the way that DNS provides mail support using Mail Exchange resource records.

> 在本章中，我将介绍 DNS 域名解析器以及域名解析本身的过程。我首先概述 DNS 解析器所执行的功能及其一般工作原理。随后，我将介绍 DNS 中使用的两种基本域名解析方法：迭代解析和递归解析。接着，我将讨论解析器如何通过本地解析和缓存来提高效率，并描述实际域名解析算法中的各个步骤。最后，我将介绍两种特殊的域名解析情况：使用特殊域 IN-ADDR.ARPA 的反向域名解析，以及 DNS 如何利用邮件交换（MX）资源记录提供电子邮件支持。

> **[Related Information / 相关信息]** The information in this section complements that in the previous chapter on DNS name servers. I assume in the topics here that you have at least basic familiarity with DNS servers.
>
> 本节内容是对上一章 DNS 域名服务器相关内容的补充。在接下来的主题中，我假设你至少对 DNS 服务器有基本的了解。

## DNS Resolver Functions and General Operation / DNS 解析器功能与一般操作

Name servers are arguably the most important part of the DNS system as a whole. After all, they store all the data on the system and actually provide the addresses we need when names are given to them. Without these servers, there would be no DNS at all. Of course, what use is a server if nobody is asking for service? The clients in the system, called resolvers, are also important, because they initiate the process of name resolution. Resolvers are where the rubber meets the road, so to speak.

> 可以说，域名服务器是整个 DNS 系统中最重要的部分。毕竟，它们存储着系统的所有数据，并在收到域名时实际提供我们需要的地址。没有这些服务器，根本就不会有 DNS。当然，如果没有人请求服务，服务器又有什么用呢？系统中的客户端——即解析器（resolver）——同样至关重要，因为正是它们发起了域名解析的过程。可以说，解析器是 DNS 真正落到实处的地方。

The operation of DNS resolvers is explained in the two main DNS standards. RFC 1034 describes the functions performed by resolvers and how they work in general terms. This includes a discussion of the algorithm used to conduct name resolution. RFC 1035 deals more with the implementation details of resolvers and the fine points of how they do their jobs. Several subsequent standards have modified these base standards, changing some of the ways that resolvers work in different ways.

> DNS 解析器的操作在两份主要的 DNS 标准中进行了说明。RFC 1034 从总体上描述了解析器执行的功能及其工作原理，其中包括对用于执行域名解析的算法的讨论。RFC 1035 则更多地涉及解析器的实现细节以及它们完成工作的具体要点。随后的若干标准对这些基础标准进行了修改，在不同方面改变了解析器的某些工作方式。

### Name Resolution Services / 域名解析服务

Just as the main job of a DNS server is to store DNS name data and serve it when it receives requests, the main job of a DNS resolver is to, well, resolve. While most people think of name resolution as only the process of transforming a DNS name into an IP address, this is just one of several types of resolution services performed by DNS. The following are a few of the most typical types of DNS resolution:

> 正如 DNS 服务器的主要工作是存储 DNS 域名数据并在收到请求时提供服务一样，DNS 解析器的主要工作自然就是“解析”。虽然大多数人认为域名解析只是将 DNS 域名转换为 IP 地址的过程，但这只是 DNS 执行的几种解析服务之一。以下是一些最典型的 DNS 解析类型：

- **Standard Name Resolution:** Taking a DNS name as input and determining its corresponding IP address.
  > **标准域名解析（Standard Name Resolution）：** 以 DNS 域名作为输入，并确定其对应的 IP 地址。
- **Reverse Name Resolution:** Taking an IP address and determining what name is associated with it.
  > **反向域名解析（Reverse Name Resolution）：** 以 IP 地址作为输入，并确定与其关联的域名。
- **Electronic Mail Resolution:** Determining where to send electronic mail (email) messages based on the email address used in a message.
  > **电子邮件解析（Electronic Mail Resolution）：** 根据邮件中使用的电子邮件地址，确定应将电子邮件（email）发送至何处。

### Functions Performed by Name Resolvers / 域名解析器执行的功能

There are other types of resolution activities as well, though again, most name resolution requests are of the standard variety, making it the primary focus in our discussion. To accomplish this task, name resolvers perform a number of related functions:

> 此外还有其他类型的解析活动，但同样，大多数域名解析请求都属于标准类型，因此它也是我们讨论的重点。为了完成这一任务，域名解析器执行以下几项相关功能：

- **Providing the User Interface:** Normal name resolution usually doesn’t involve explicitly running a piece of resolver software. In your web browser, you don’t have to say, “Please find the IP address for www.xyzindustries.com,” and then say, “Please connect to this IP address for XYZ Industries.” You just type www.xyzindustries.com, and the name resolution happens. There is no magic involved. The resolver is just called implicitly instead of explicitly. The web browser recognizes that a name has been entered instead of an IP address and feeds it to the resolver, saying, “I need you to resolve this name, please.” (Hey, it never hurts to be polite.) The resolver takes care of resolution and provides the IP address to the web browser, which connects to the site. Thus, the resolver is the interface between the user (both the human user and the software user, the browser) and the DNS system.
  > **提供用户接口（Providing the User Interface）：** 正常的域名解析通常不需要显式地运行某个解析器软件。在 Web 浏览器中，你不需要先说“请查找 www.xyzindustries.com 的 IP 地址”，然后再说“请连接到 XYZ Industries 的这个 IP 地址”。你只需输入 www.xyzindustries.com，域名解析就会自动发生。这其中并没有什么魔法，解析器只是被隐式调用而非显式调用。Web 浏览器识别出用户输入的是域名而不是 IP 地址，然后将其交给解析器，并说：“请帮我解析这个域名。”（嘿，讲礼貌总没坏处。）解析器负责完成解析，并将 IP 地址提供给 Web 浏览器，浏览器随后连接到该站点。因此，解析器是用户（既包括人类用户，也包括浏览器等软件用户）与 DNS 系统之间的接口。
- **Forming and Sending Queries:** Given a name to resolve, the DNS resolver must create an appropriate query using the DNS messaging system, determine what type of resolution to perform, and send the query to the appropriate name server.
  > **构造并发送查询（Forming and Sending Queries）：** 在给定待解析的域名后，DNS 解析器必须利用 DNS 消息系统创建合适的查询，确定要执行的解析类型，并将该查询发送给相应的域名服务器。
- **Processing Responses:** The resolver must accept back responses from the DNS server to which it sent its query and decide what to do with the information within the reply. As you’ll see, it may be necessary for more than one server to be contacted for a particular name resolution.
  > **处理响应（Processing Responses）：** 解析器必须接收其所查询的 DNS 服务器返回的响应，并决定如何处理回复中的信息。正如你将会看到的，对于某一次特定的域名解析，可能需要联系不止一台服务器。

> **[Key Concept / 核心概念]** The primary clients in DNS are software modules called DNS name resolvers. They are responsible for accepting names from client software, generating resolution requests to DNS servers, and processing and returning responses.
>
> DNS 中的主要客户端是称为 DNS 域名解析器的软件模块。它们负责接收来自客户端软件的域名，生成发往 DNS 服务器的解析请求，以及处理并返回响应。

These tasks seem fairly simple, and they are in some ways, but implementation can become rather complicated. The resolver may need to juggle several outstanding name resolutions simultaneously. It must keep track of the different requests, queries, and responses and make sure everything is kept straight.

> 这些任务看起来相当简单，在某些方面确实如此，但其具体实现可能会变得相当复杂。解析器可能需要同时处理多个尚未完成的域名解析任务。它必须跟踪不同的请求、查询和响应，并确保一切井井有条、不会混淆。

Name resolvers don’t need to perform nearly as many administrative jobs as name servers do; clients are usually simpler than servers in this regard. One important support function that many name resolvers do perform, however, is caching. Like name servers, name resolvers can cache the results of the name resolutions they perform to save time if the same resolution is required again. (Not all resolvers perform caching, however.)

> 域名解析器无需执行像域名服务器那样多的管理工作；在这方面，客户端通常比服务器简单得多。不过，许多域名解析器确实会执行一项重要的辅助功能，那就是缓存。与域名服务器一样，域名解析器可以缓存其执行过的域名解析结果，以便在再次需要相同解析时节省时间。（但并非所有解析器都会执行缓存。）

Even though resolvers are the DNS components that are most associated with name resolution, name servers can also act as clients in certain types of name resolution. In fact, it is possible to set up a network so that the resolvers on each of the client machines do nothing more than hand resolution requests to a local DNS server and let the server take care of it. In this case, the client resolver becomes little more than a shell, sometimes called a stub resolver. This has the advantage of centralizing name resolution for the network, but a potential disadvantage of performance reduction.

> 尽管解析器是与域名解析联系最紧密的 DNS 组件，但域名服务器在某些类型的域名解析中也可以充当客户端。事实上，完全可以这样配置网络：每台客户机上的解析器除了将解析请求转交给本地 DNS 服务器并由该服务器负责处理之外，什么也不做。在这种情况下，客户端解析器就几乎成了一个空壳，有时称为存根解析器（stub resolver）。这种做法的优点是可以为网络集中管理域名解析，但潜在的缺点是可能导致性能下降。

## DNS Name Resolution Techniques: Iterative and Recursive Resolution / DNS 域名解析技术：迭代解析与递归解析

Conventional name resolution transforms a DNS name into an IP address. At the highest level, this process can be considered to have two phases. In the first phase, we locate a DNS name server that has the information we need: the address that goes with a particular name. In the second phase, we send that server a request containing the name we want to resolve, and it sends back the address required.

> 传统的域名解析将 DNS 域名转换为 IP 地址。从最高层次来看，这一过程可以分为两个阶段。在第一阶段，我们找到一台拥有所需信息（即与特定域名对应的地址）的 DNS 域名服务器。在第二阶段，我们向该服务器发送包含待解析域名的请求，它会返回所需的地址。

Somewhat ironically, the second phase (the actual mapping of the name into an address) is fairly simple. It is the first phase—finding the right server—that is potentially difficult and represents most of the work in DNS name resolution.

> 颇具讽刺意味的是，第二阶段（将域名实际映射为地址）其实相当简单。真正可能比较困难、并占据了 DNS 域名解析绝大部分工作的，反而是第一阶段——找到正确的服务器。

While perhaps surprising, this is a predictable result of how DNS is structured. Name information in DNS is not centralized, but rather distributed throughout a hierarchy of servers, each of which is responsible for one zone in the DNS name space. This means we must follow a special sequence of steps to find the server that has the information we need.

> 虽然这或许令人意外，但它是 DNS 架构方式所带来的可预见结果。DNS 中的域名信息并不是集中存储的，而是分布在由服务器组成的层次结构中，每台服务器负责 DNS 命名空间中的一个区域（zone）。这意味着我们必须遵循一套特定的步骤来找到拥有所需信息的服务器。

The formal process of name resolution parallels the treelike hierarchy of the DNS name space, authorities, and servers. Resolution of a particular DNS name starts with the most general part of the name and proceeds to the most specific part. Naturally, the most general part of every name is the root of the DNS tree, represented in a name as a trailing dot (.), sometimes omitted. The next most specific part is the top-level domain (TLD), then the second-level domain, and so forth. The DNS name servers are linked in that the DNS server at one level knows the name of the servers that are responsible for subdomains in zones below it at the next level.

> 域名解析的正式过程与 DNS 命名空间、管理机构及服务器的树状层次结构相平行。对特定 DNS 域名的解析从域名最通用的部分开始，逐步推进到最具体的部分。自然地，每个域名最通用的部分都是 DNS 树的根，在域名中表现为末尾的点（.），有时会被省略。接下来较具体的部分是顶级域（TLD），然后是二级域，依此类推。DNS 域名服务器之间相互关联：位于某一层的 DNS 服务器知道负责其下一层区域中子域的服务器名称。

Suppose we start with C.B.A. as the fully qualified domain name (FQDN). Formally, every name resolution begins with the root of the tree—this is why the root name servers are so important. It’s possible that the root name servers are authoritative for this name, but this is probably not the case; that’s not what the root name servers are usually used for. What the root name server does know is the name of the server responsible for the TLD: A.. The name server for A. may have the information to resolve C.B.A., but it’s still fairly high level, so C.B.A. is probably not directly within its zone. In that case, it will not know the address we seek, but it will know the name of the server responsible for B.A.. In turn, that name server may be authoritative for C.B.A., or it may just know the address of the server for C.B.A., which will have the information we need. As you can see, it is very possible that several different servers may be needed in a name resolution.

> 假设我们从完全限定域名（FQDN）C.B.A. 开始。从形式上讲，每次域名解析都从树的根开始——这就是根域名服务器如此重要的原因。根域名服务器有可能对这个域名具有权威性，但通常并非如此，因为根域名服务器一般不用于此目的。根域名服务器真正知道的是负责顶级域 A. 的服务器名称。负责 A. 的域名服务器可能拥有解析 C.B.A. 的信息，但它仍然处于较高层级，因此 C.B.A. 很可能并不直接位于其区域内。在这种情况下，它不知道我们想要的地址，但它知道负责 B.A. 的服务器名称。接着，那台域名服务器可能对 C.B.A. 具有权威性，也可能只知道负责 C.B.A. 的服务器地址，而后者拥有我们需要的信息。正如你所看到的，在一次域名解析中很可能需要用到多台不同的服务器。

> **[Key Concept / 核心概念]** Since DNS name information is stored as a distributed database spread across many servers, name resolution cannot usually be performed using a single request/response communication. It is first necessary to find the server that has the information that the resolver requires. This usually requires a sequence of message exchanges, starting from a root name server and proceeding down to the specific server containing the resource records (RRs) that the client requires.
>
> 由于 DNS 域名信息是以分布在众多服务器上的数据库形式存储的，域名解析通常无法通过单次请求/响应通信完成。首先必须找到拥有解析器所需信息的服务器。这通常需要一系列消息交换，从根域名服务器开始，逐级向下直到包含客户端所需资源记录（RR）的具体服务器。

The DNS standards actually define two distinct ways of following this hierarchy of servers to discover the correct one. They both eventually lead to the right device, but they differ in how they assign responsibility for resolution when it requires multiple steps. The two techniques are iterative resolution and recursive resolution.

> DNS 标准实际上定义了两种沿着该服务器层次结构查找正确服务器的不同方法。它们最终都能找到正确的设备，但在解析需要多个步骤时，它们对解析责任的分配方式不同。这两种技术是迭代解析（iterative resolution）和递归解析（recursive resolution）。

### Iterative Resolution / 迭代解析

When a client sends an iterative request to a name server, the server responds with either the answer to the request (for a regular resolution, the IP address we want) or the name of another server that has the information or is closer to it. The original client must then iterate by sending a new request to this referred server, which again may either answer it or provide another server name. The process continues until the correct server is found. The iterative resolution method is illustrated in Figure 56-1.

> 当客户端向域名服务器发送迭代请求时，服务器要么直接返回请求的答案（对于常规解析，就是我们想要的 IP 地址），要么返回另一台拥有该信息或更接近该信息的服务器名称。然后，原始客户端必须进行迭代，向这台被引荐的服务器发送新请求，后者同样可能直接给出答案，或者提供另一台服务器的名称。这一过程不断继续，直到找到正确的服务器为止。迭代解析方法如图 56-1 所示。

![Figure 56-1: Iterative DNS name resolution / 图 56-1：迭代 DNS 域名解析](images/fig_56_1.png)

*Figure 56-1: Iterative DNS name resolution. In this example, the client is performing a name resolution for C.B.A. using strictly iterative resolution. It is thus responsible for forming all DNS requests and processing all replies. It starts by sending a request to the root name server for this mythical hierarchy. That server doesn’t have the address of C.B.A., so it instead returns the address of the name server for A. The client then sends its query to that name server, which points the client to the server for B.A. That name server refers the client to the name server that actually has the address for C.B.A., which returns it to the client. Contrast this to Figure 56-2.*

> 图 56-1：迭代 DNS 域名解析。在此示例中，客户端使用严格的迭代解析来解析 C.B.A.。因此，它负责构造所有 DNS 请求并处理所有回复。它首先向这个虚构层次结构中的根域名服务器发送请求。该服务器没有 C.B.A. 的地址，因此改为返回 A 的域名服务器地址。客户端随后向该域名服务器发送查询，后者将客户端指向 B.A. 的服务器。该域名服务器又将客户端引荐给实际拥有 C.B.A. 地址的域名服务器，最终由该服务器将地址返回给客户端。请将此图与图 56-2 进行对比。

### Recursive Resolution / 递归解析

When a client sends a recursive request to a name server, the server responds with the answer if it has the information sought. If it doesn’t, the server takes responsibility for finding the answer by becoming a client on behalf of the original client and sending new requests to other servers. The original client sends only one request and eventually gets the information it wants (or an error message if it is not available). This technique is shown in Figure 56-2.

> 当客户端向域名服务器发送递归请求时，如果服务器拥有所查找的信息，它会直接返回答案。如果它没有，服务器就会承担起查找答案的责任：代表原始客户端充当客户端角色，向其他服务器发送新请求。原始客户端只需发送一次请求，最终就能获得所需信息（如果信息不可用，则会收到错误消息）。这种技术如图 56-2 所示。

![Figure 56-2: Recursive DNS name resolution / 图 56-2：递归 DNS 域名解析](images/fig_56_2.png)

*Figure 56-2: Recursive DNS name resolution. This is the same theoretical DNS resolution shown in Figure 56-1, but this time, the client asks for the name servers to perform recursive resolution, and they agree to do so. As in the iterative case, the client sends its initial request to the root name server. That server doesn’t have the address of C.B.A., but instead of merely returning to the client the address of the name server for A., it sends a request to that server itself. That name server sends a request to the server for B.A., which sends a request to the server for C.B.A.. The address of C.B.A. is then carried back up the chain of requests, from the server of C.B.A. to that of B.A., then A., then the root, and then finally, back to the client.*

> 图 56-2：递归 DNS 域名解析。这与图 56-1 所示的理论 DNS 解析相同，但这一次，客户端请求域名服务器执行递归解析，并且它们同意这样做。与迭代情况一样，客户端向根域名服务器发送初始请求。该服务器没有 C.B.A. 的地址，但它没有仅仅向客户端返回 A. 的域名服务器地址，而是亲自向该服务器发送请求。该域名服务器向 B.A. 的服务器发送请求，后者又向 C.B.A. 的服务器发送请求。随后，C.B.A. 的地址沿请求链逐级返回：从 C.B.A. 的服务器传到 B.A. 的服务器，再到 A. 的服务器，再到根服务器，最后返回给客户端。

### Contrasting Iterative and Recursive Resolution / 对比迭代解析与递归解析

To help explain the difference between iterative and recursive resolution, let’s take a side trip to a real-world case. Suppose you are trying to find the phone number of your old friend Carol, with whom you haven’t spoken in years. You call your friend Joe. He doesn’t have Carol’s number, but he gives you John’s number, suggesting you call him. So you call John. He doesn’t have the information, but he knows the number of Carol’s best friend, Debbie, and gives that to you. You call Debbie, and she gives you Carol’s information. This is an example of an iterative process.

> 为了帮助说明迭代解析和递归解析之间的区别，我们来看一个现实生活中的例子。假设你正试图查找多年未联系的老朋友 Carol 的电话号码。你打电话给朋友 Joe。他没有 Carol 的号码，但他给了你 John 的号码，建议你打给他。于是你打给 John。他也没有这个信息，但他知道 Carol 最好的朋友 Debbie 的号码，并把它给了你。你打给 Debbie，她给了你 Carol 的信息。这就是一个迭代过程的例子。

In contrast, suppose you call Joe and Joe says, “I don’t know, but I think I know how to find out.” He calls John, and then Debbie, and then calls you back with the phone number. That would be like recursive resolution.

> 相反，假设你打电话给 Joe，Joe 说：“我不知道，但我想我知道怎么查到。”于是他打给 John，再打给 Debbie，然后回电把电话号码告诉你。这就类似于递归解析。

So, in essence, iteration is like doing the job yourself, while recursion is like passing the buck. You might think that everyone would always want to use recursion since it makes the other guy do the work. This is true, but passing the buck is not considered good form if it is not done with permission. Not all name servers support recursion, especially servers near the top of the hierarchy. Obviously, we don’t want to bog down certain name servers—such as the root name servers, the ones that handle .COM, and other critical TLDs—with doing recursion. It is for this reason that clients must request that name servers perform recursion for them. One place where recursion is often used is with the local name server on a network. Rather than making client machine resolvers perform iterative resolution, it is common for the resolver to generate a recursive request to the local DNS server, which then generates iterative requests to other servers as needed. As you can see, recursive and iterative requests can be combined in a single resolution, providing significant flexibility to the process as a whole. This is demonstrated in a more realistic example in the “DNS Name Resolution Process” section later in this chapter.

> 因此，从本质上讲，迭代就像是自己把活儿干了，而递归就像是把事情推给别人办。你可能会认为大家总是愿意使用递归，因为这能让对方去干活。确实如此，但如果未经允许就把差事推给别人，可不算礼貌。并非所有域名服务器都支持递归，尤其是位于层次结构顶端的服务器。显然，我们不希望让某些域名服务器——例如根域名服务器、负责 .COM 以及其他关键顶级域的服务器——因为执行递归而不堪重负。正是出于这个原因，客户端必须请求域名服务器为自己执行递归。递归经常用到的一个地方是网络上的本地域名服务器。通常，解析器不会让客户机自己执行迭代解析，而是向本地 DNS 服务器发送递归请求，再由本地 DNS 服务器根据需要向其他服务器发出迭代请求。正如你所看到的，递归请求和迭代请求可以在同一次解析中结合使用，从而为整个过程提供极大的灵活性。本章后面的“DNS 域名解析过程”一节将通过一个更贴近现实的例子来演示这一点。

Again, remember that for the purpose of understanding resolution, a DNS server can act as a client. As soon as a DNS server accepts a recursive request for resolution on a name it cannot resolve itself, it becomes a client in the process. Also, it is common for resolvers to know the names of not one, but two local DNS servers, so if a problem occurs reaching the first, they can try the second.

> 再次提醒，为了理解解析过程，请记住 DNS 服务器也可以充当客户端。只要某台 DNS 服务器接受了一个针对其自身无法解析的域名的递归解析请求，它在这个过程中就变成了一个客户端。此外，解析器通常会知道两台（而不是一台）本地 DNS 服务器的名称，这样在联系第一台服务器出现问题时，就可以尝试第二台。

> **[Key Concept / 核心概念]** The two methods of name resolution in DNS are iterative resolution and recursive resolution. In iterative resolution, if a client sends a request to a name server that does not have the information the client needs, the server returns a pointer to a different name server, and the client sends a new request to that server. In recursive resolution, if a client sends a request to a server that doesn’t have the requested information, that server takes on the responsibility for sending requests to other servers to find the necessary records, and then returns them to the client. A server doing this takes on the role of client for its requests to other servers.
>
> DNS 中的两种域名解析方法是迭代解析和递归解析。在迭代解析中，如果客户端向一台没有所需信息的域名服务器发送请求，该服务器会返回一个指向另一台域名服务器的指针，然后客户端向那台服务器发送新请求。在递归解析中，如果客户端向一台没有所请求信息的服务器发送请求，该服务器会承担起向其他服务器发送请求以查找必要记录的责任，并将记录返回给客户端。执行此操作的服务器在向其他服务器发送请求时承担客户端的角色。

## DNS Name Resolution Efficiency Improvements: Caching and Local Resolution / DNS 域名解析效率改进：缓存与本地解析

The basic resolution techniques—iterative and recursive—can be considered complete from an algorithmic standpoint. By starting at the top (root) and working our way down, we are “guaranteed” to always eventually arrive at the server that has the information we need. I put guaranteed in quotation marks because, as always, there are no real guarantees in networking—we might have asked for a nonexistent name, or a server might have bad data, for example. But in the absence of such atypical problems, the process leads to the information eventually.

> 从算法角度来看，基本解析技术——迭代解析和递归解析——可以认为是完备的。通过从顶部（根）开始逐级向下查找，我们“保证”最终总能到达拥有所需信息的服务器。我把“保证”加上了引号，因为就像往常一样，网络世界里并没有绝对的保证——例如，我们可能请求了一个不存在的域名，或者某台服务器可能存有错误数据。但在没有这类非典型问题的情况下，这一过程最终会找到所需信息。

The problem is that last word: eventually. Both iterative and recursive resolution will get us to the right server, but they take a long time to do it, especially if the name we are trying to resolve is in a deep part of the DNS hierarchy (for example, F.E.D.C.B.A.). Since resolution is done so often, it is helpful to define changes to the basic resolution process that improve efficiency as much as possible.

> 问题出在最后那个词上：“最终”。迭代解析和递归解析都能带我们找到正确的服务器，但它们需要很长时间才能完成，尤其是当我们要解析的域名位于 DNS 层次结构的较深位置时（例如 F.E.D.C.B.A.）。由于域名解析操作极为频繁，因此有必要对基本解析过程进行改进，以尽可能提高效率。

### The Motivation for Caching: Locality of Reference / 缓存的动机：局部性原理

A computer science principle called locality of reference describes two common phenomena related to how computers (and networks) are used. The first, sometimes called spatial locality of reference, observes that a resource is more likely to be referenced if it is near another resource that was recently referenced. The second, temporal locality of reference, says a resource is more likely to be accessed if it was recently accessed.

> 计算机科学中有一条称为局部性原理（locality of reference）的原则，它描述了与计算机（和网络）使用方式相关的两种常见现象。第一种有时称为空间局部性（spatial locality of reference），它指出如果某个资源靠近另一个最近被引用过的资源，那么它就更有可能被引用。第二种是时间局部性（temporal locality of reference），它指出如果某个资源最近被访问过，那么它就更有可能再次被访问。

We can observe both of these phenomena by using the example of browsing the Web. To observe spatial locality of reference, notice what happens when you visit a site such as http://www.tcpipguide.com. The initial request asks the server for the main index document of The TCP/IP Guide. However, that document contains links to several images and other items, all of which are also located at the domain tcpipguide.com. When your browser asks for the main document, it will shortly thereafter also ask for a number of graphics. As you navigate the site, you will click links to go to other web pages. Again, most of these will be at the same domain, tcpipguide.com.

> 我们可以通过浏览网页的例子来观察这两种现象。要观察空间局部性，请注意当你访问类似 http://www.tcpipguide.com 这样的站点时会发生什么。初始请求向服务器索取《TCP/IP 指南》（The TCP/IP Guide）的主索引文档。然而，该文档包含了指向若干图片和其他项目的链接，这些资源也全都位于 tcpipguide.com 域中。当你的浏览器请求主文档后，紧接着很快就会请求大量图像。当你在该站点内浏览时，你会点击链接前往其他网页，而这些网页大多数同样位于 tcpipguide.com 域中。

What this means is that if we resolve a particular domain name, it is likely that we will need to resolve it again very soon in the future. It would be silly to need to interrogate the same domain server dozens of times, asking it to resolve the same name each time.

> 这意味着，如果我们解析了某个特定域名，很可能在不久的将来就需要再次解析它。如果每次都需要把同一台域名服务器盘问几十遍、让它反复解析同一个域名，那就太蠢了。

The second phenomenon, temporal locality of reference, is one you have probably noticed yourself. You are far more likely to access a resource you have used recently than one you have not looked at in a year. This means that maintaining information about recently used resources can be inherently advantageous.

> 第二种现象——时间局部性——你自己可能也早就注意到了。相比一年没看过的资源，你更有可能访问最近用过的资源。这意味着保留最近使用的资源信息本身就具有优势。

These two phenomena are the rationale for caching in the computer world in general, and as you have seen in Chapter 55, in DNS servers in particular. The same advantages apply to resolvers, and many of them perform caching also, in a way rather similar to how it is done in servers.

> 这两种现象是计算机世界中缓存普遍存在的理论依据，也是你在第 55 章中所看到的 DNS 服务器缓存的依据。同样的优势也适用于解析器，许多解析器同样会执行缓存，其方式与服务器上的做法颇为相似。

### Name Resolver Caching / 域名解析器缓存

On a particular client computer, once a particular name is resolved, it is cached and remains ready for the next time it is needed. Again, this eliminates traffic and load on DNS servers. (Note, however, that not all resolvers perform caching.)

> 在某台特定的客户机上，一旦某个域名被解析，它就会被缓存起来，随时准备供下次需要时使用。同样，这消除了 DNS 服务器上的流量和负载。（不过请注意，并非所有解析器都会执行缓存。）

You might be wondering why we bother having caching on both resolvers and servers. This is not redundant, as it may appear. Or rather, it’s redundant, but in a good way. To understand why, we must recognize that a fundamental trade-off in caching is that a cache provides better performance the closer it is the requester of the data, but better coverage the farther it is from the user.

> 你可能会想知道，为什么我们要大费周章地在解析器和服务器上同时启用缓存。这并不像表面看起来那样多余；或者说，它是多余的，但是一种有益的冗余。要理解原因，我们必须认识到缓存中的一个基本权衡：缓存离数据请求者越近，性能越好；而离用户越远，覆盖面越广。

If resolvers didn’t cache results but our local server did, we could get the information from the server’s cache, but it would require waiting for the exchange of a query and response. The resolver’s cache is closer to the user and so more efficient. At the same time, this doesn’t obviate the need for caching at our network’s local DNS server. The server is farther away from the user than the resolver, but its cache is shared by many machines. They can all benefit from its cache. For example, if you look up a particular name, and then someone else does a few minutes later, she can use your cached resolution, even though she is typing it for the first time.

> 如果解析器不缓存结果而只让本地服务器缓存，我们确实可以从服务器缓存中获取信息，但需要等待一次查询和响应的往返交换。解析器的缓存离用户更近，因此效率更高。与此同时，这并不意味着网络上的本地 DNS 服务器就不需要缓存了。虽然服务器比解析器离用户更远，但它的缓存是由许多机器共享的，它们都可以从中受益。例如，如果你查询了某个域名，几分钟后另一个人也查询这个域名，尽管她是第一次输入它，她仍然可以直接使用你缓存的解析结果。

> **[Key Concept / 核心概念]** In addition to the caching performed by DNS name servers, many (but not all) DNS resolvers also cache the results of recent resolution requests. This cache is checked prior to beginning a name resolution, to save time when multiple requests are made for the same name.
>
> 除了 DNS 域名服务器执行的缓存外，许多（但并非全部）DNS 解析器也会缓存最近解析请求的结果。在开始域名解析之前会先检查该缓存，以便在多次请求同一域名时节省时间。

Caching by name resolvers follows the same general principles and rules as caching by name servers, outlined in Chapter 55. The amount of time a resource record (RR) is held in the cache is specified by its Time to Live (TTL) value. Also, resolvers will not cache the results of certain queries, such as reverse lookups, and may also not cache a resolution if they suspect (for whatever reason) that the data returned is unreliable or corrupted.

> 域名解析器的缓存遵循与第 55 章所述域名服务器缓存相同的一般原则和规则。资源记录（RR）在缓存中保存的时间长短由其生存时间（TTL）值指定。此外，解析器不会缓存某些查询（例如反向查询）的结果，而且如果它（出于任何原因）怀疑返回的数据不可靠或已损坏，也可能不会缓存该解析结果。

### Local Resolution / 本地解析

One other area where resolution efficiency can be improved is the special case where we are trying to resolve the names of computers in our own organizations.

> 另一个可以提高解析效率的领域是特殊情况：当我们试图解析本组织内部计算机的名称时。

Suppose that you, an employee at XYZ Industries, want to get some sales information using the File Transfer Protocol (FTP) from sales.xyzindustries.com. Your FTP client will invoke your local resolver to resolve that name, by sending it to your local DNS server. Now, would it be smart for that server, which is here inside the company, to start the resolution process up at the root name server? Not really.

> 假设你是 XYZ Industries 的一名员工，想使用文件传输协议（FTP）从 sales.xyzindustries.com 获取一些销售信息。你的 FTP 客户端会调用本地解析器，通过将该域名发送给本地 DNS 服务器来进行解析。那么，这台位于公司内部的服务器若是从根域名服务器开始解析过程，这样做明智吗？显然不明智。

The local DNS server that accepts local resolution requests from resolvers on the network may be the authoritative name server for sales.xyzindustries.com. In other cases, it may know how to answer certain resolution requests directly. Obviously, it makes sense for the server to check to see if it can answer a resolver’s query before heading up to the root server, since this provides a faster answer to the client and saves internetwork traffic. This is called local resolution.

> 接受网络上解析器发来的本地解析请求的本地 DNS 服务器，可能本身就是 sales.xyzindustries.com 的权威域名服务器。在其他情况下，它可能知道如何直接回答某些解析请求。显然，在转向上级根服务器之前，服务器先检查自己是否能回答解析器的查询是非常合理的，因为这样能更快地回复客户端并节省互连网络流量。这就是本地解析（local resolution）。

Most DNS servers will perform this check to see if they have the information needed for a request before commencing the formal top-down resolution process. The exception is DNS servers that do not maintain information about any zones: caching-only servers. In some cases, DNS resolvers on client machines may also have access to certain local zone information, in which case, they can use it instead of sending a resolution query at all.

> 大多数 DNS 服务器在开始正式的自顶向下解析过程之前，都会执行这一检查，以确认自己是否拥有请求所需的信息。唯一的例外是不维护任何区域信息的 DNS 服务器：纯缓存服务器（caching-only server）。在某些情况下，客户机上的 DNS 解析器也可能访问某些本地局部区域信息；果真如此，它就可以直接使用这些信息，而根本无需发送解析查询。

> **[Note / 注意]** Most operating systems support the use of the old host table mechanism (described in Chapter 51), which can be useful for local machines on a network. If a host has a host table, the resolver will check the host table to see if it can find a mapping for a name before it will bother with the more time-consuming DNS resolution process. This is not technically part of DNS, but is often used in conjunction with it.
>
> 大多数操作系统都支持使用古老的主机表（host table）机制（见第 51 章），这对于网络上的本地机器可能很有用。如果主机拥有主机表，解析器在进行更耗时的 DNS 解析过程之前，会先检查主机表，看能否找到该域名的映射。从技术上讲，这不属于 DNS 的一部分，但经常与 DNS 结合使用。

## DNS Name Resolution Process / DNS 域名解析过程

In the first half of this chapter, I have described what name resolvers do, explained the basic top-down resolution process using iterative and recursive resolution, and discussed how local resolution and caching are used to improve resolution performance. Now it’s time to tie all this background material together and see how the name resolution process works as a whole.

> 在本章的前半部分，我已经描述了域名解析器的职责，解释了使用迭代解析和递归解析的基本自顶向下解析过程，并讨论了如何利用本地解析和缓存来提高解析性能。现在是时候把所有这些背景知识串起来，看看域名解析过程从整体上是如何工作的了。

As usual, the best way to do this is by example. Here, I will actually combine two examples I have used earlier: the fictitious company XYZ Industries and the nonexistent college, Googleplex University.

> 和往常一样，最好的办法是举例说明。这里，我将结合前面用过的两个例子：虚构的公司 XYZ Industries 和并不存在的高校 Googleplex University。

### A Simple Example of DNS Name Resolution / DNS 域名解析的一个简单示例

Let’s say that XYZ Industries runs its own DNS servers for the xyzindustries.com zone. The master name server is called ns1.xyzindustries.com, and the slave is ns2.xyzindustries.com. These are also used as local DNS servers for resolvers on client machines. We’ll assume for this example that, as is often the case, our DNS servers will accept recursive requests from machines within our company, but we will not assume that other machines will accept such requests. Let’s also assume that both the server and resolver perform caching, and that the caches are empty.

> 假设 XYZ Industries 为 xyzindustries.com 区域运行着自己的 DNS 服务器。主域名服务器称为 ns1.xyzindustries.com，从域名服务器称为 ns2.xyzindustries.com。它们同时也作为客户机上解析器的本地 DNS 服务器使用。在此示例中，我们假设（就像通常情况一样）我们的 DNS 服务器会接受公司内部机器发来的递归请求，但我们不假设其他机器会接受此类请求。此外，我们假设服务器和解析器都执行缓存，并且此时缓存均为空。

Let’s say that Googleplex University runs its own DNS servers for the googleplex.edu domain, as in the example in Chapter 54. There are three subdomains: finearts.googleplex.edu, compsci.googleplex.edu, and admin.googleplex.edu. Of these, compsci.googleplex.edu is in a separate zone with dedicated servers, while the other subdomains are in the googleplex.edu zone (see Figure 54-2).

> 再假设 Googleplex University 像第 54 章的例子那样，为 googleplex.edu 域运行着自己的 DNS 服务器。它有三个子域：finearts.googleplex.edu、compsci.googleplex.edu 和 admin.googleplex.edu。其中，compsci.googleplex.edu 位于一个拥有专用服务器的独立区域中，而另外两个子域则位于 googleplex.edu 区域中（见图 54-2）。

Now, suppose you are an employee within XYZ Industries and one of your clients is in charge of the networking department at Googleplex U. You type into your web browser the address of that department’s web server, www.net.compsci.googleplex.edu. In simplified terms, the procedure would involve the following steps (Figure 56-3 shows the process graphically):

> 现在，假设你是 XYZ Industries 的一名员工，你的某位客户负责 Googleplex 大学的网络部门。你在 Web 浏览器中输入了该部门 Web 服务器的地址：www.net.compsci.googleplex.edu。简化来说，整个过程包含以下步骤（图 56-3 以图形方式展示了该过程）：

1. Your web browser recognizes the request for a name and invokes your local resolver, passing to it the name www.net.compsci.googleplex.edu.
   > 你的 Web 浏览器识别出这是一个域名请求，于是调用本地解析器，并将域名 www.net.compsci.googleplex.edu 传递给它。
2. The resolver checks its cache to see if it already has the address for this name. If it does, it returns it immediately to the web browser, but in this case, we are assuming that it does not. The resolver also checks to see if it has a local host table file. If so, it scans the file to see if this name has a static mapping. If so, it resolves the name using this information immediately. Again, let’s assume it does not, since that would be boring.
   > 解析器检查自己的缓存，看是否已经存有该域名的地址。如果有，它会立即返回给 Web 浏览器，但在本例中我们假设缓存中没有。解析器还会检查自己是否有本地主机表文件；如果有，它会扫描该文件以查看此域名是否有静态映射，若有则立即使用该信息完成解析。同样，为了不让例子显得太乏味，我们假设文件中也没有。
3. The resolver generates a recursive query and sends it to ns1.xyzindustries.com (using that server’s IP address, of course, which the resolver knows).
   > 解析器生成一个递归查询，并将其发送给 ns1.xyzindustries.com（当然，使用的是解析器已知的该服务器 IP 地址）。
4. The local DNS server receives the request and checks its cache. Again, let’s assume it doesn’t have the information needed. If it did, it would return the information, marked non-authoritative, to the resolver. The server also checks to see if it has in its zone resource records that can resolve www.net.compsci.googleplex.edu. Of course, it does not in this case, since they are in totally different domains.
   > 本地 DNS 服务器收到请求后检查其缓存。我们再次假设缓存中没有所需信息；如果有，它会将标记为非权威（non-authoritative）的信息返回给解析器。服务器还会检查自己的区域中是否有可以解析 www.net.compsci.googleplex.edu 的资源记录。在本例中当然没有，因为它们位于完全不同的域中。
5. ns1.xyzindustries.com generates an iterative request for the name and sends it to a root name server.
   > ns1.xyzindustries.com 为该域名生成一个迭代请求，并将其发送给一台根域名服务器。
6. The root name server does not resolve the name. It returns the name and address of the name server for the .edu domain.
   > 根域名服务器不直接解析该域名，而是返回 .edu 域的域名服务器的名称和地址。
7. ns1.xyzindustries.com generates an iterative request and sends it to the name server for .edu.
   > ns1.xyzindustries.com 生成一个迭代请求，并将其发送给 .edu 的域名服务器。
8. The name server for .edu returns the name and address of the name server for the googleplex.edu domain.
   > .edu 的域名服务器返回 googleplex.edu 域的域名服务器的名称和地址。
9. ns1.xyzindustries.com generates an iterative request and sends it to the name server for googleplex.edu.
   > ns1.xyzindustries.com 生成一个迭代请求，并将其发送给 googleplex.edu 的域名服务器。
10. The name server for googleplex.edu consults its records. It sees, however, that this name is in the compsci.googleplex.edu subdomain, which is in a separate zone. It returns the name server for that zone.
    > googleplex.edu 的域名服务器查阅其记录，发现该域名位于 compsci.googleplex.edu 子域中，而该子域处于另一个独立区域内。于是它返回该区域的域名服务器。
11. ns1.xyzindustries.com generates an iterative request and sends it to the name server for compsci.googleplex.edu.
    > ns1.xyzindustries.com 生成一个迭代请求，并将其发送给 compsci.googleplex.edu 的域名服务器。
12. The name server for compsci.googleplex.edu is authoritative for www.net.compsci.googleplex.edu. It returns the IP address for that host to ns1.xyzindustries.com.
    > compsci.googleplex.edu 的域名服务器对 www.net.compsci.googleplex.edu 具有权威性，因此它将该主机的 IP 地址返回给 ns1.xyzindustries.com。
13. ns1.xyzindustries.com caches this resolution.
    > ns1.xyzindustries.com 缓存该解析结果。
14. The local name server returns the resolution to the resolver on your local machine.
    > 本地域名服务器将解析结果返回给你本地机器上的解析器。
15. Your local resolver also caches the information.
    > 你的本地解析器也缓存该信息。
16. The local resolver gives the address to your browser.
    > 本地解析器将该地址交给你的浏览器。
17. Your browser commences an HTTP request to the Googleplex machine’s IP address.
    > 你的浏览器开始向 Googleplex 那台机器的 IP 地址发起 HTTP 请求。

This seems rather complicated and slow. Of course, computers work faster than you can read (or I can type, for that matter). Even given that, the benefits of caching are obvious—if the name were in the cache of the resolver or the local DNS server, most of these steps would be avoided.

> 这看起来相当复杂且缓慢。当然，计算机的运行速度比你阅读（或者说比我打字）要快得多。即便如此，缓存的好处依然显而易见——如果该域名已经在解析器或本地 DNS 服务器的缓存中，那么上述绝大部分步骤都可以省略。

Note that this example is highly simplified and also shows only one possible way that servers might be set up. For one thing, it is possible that even though compsci.googleplex.edu is in a separate zone from googleplex.edu, they might use the same server. In that case, one iteration in the process would be skipped. The example also doesn’t show what happens if an error occurs in the process. Also, if the name entered were an alias, indicated by a CNAME record, this would change the processing as well.

> 请注意，这个例子经过了高度简化，而且只展示了服务器可能采用的一种配置方式。首先，即使 compsci.googleplex.edu 与 googleplex.edu 位于不同的区域，它们也可能使用同一台服务器；在那种情况下，过程中的一次迭代就会被跳过。此外，该示例也没有展示过程中发生错误时的情况。还有，如果输入的域名是由 CNAME 记录指示的别名，处理流程也会随之改变。

![Figure 56-3: Example of the DNS name resolution process / 图 56-3：DNS 域名解析过程示例](images/fig_56_3.png)

*Figure 56-3: Example of the DNS name resolution process. This fairly complex example illustrates a typical DNS name resolution using both iterative and recursive resolution. The user types a DNS name (www.net.compsci.googleplex.edu) into a web browser, which causes a DNS resolution request to be made from her client machine’s resolver to a local DNS name server. That name server agrees to resolve the name recursively on behalf of the resolver, but uses iterative requests to accomplish it. These requests are sent to a DNS root name server, followed in turn by the name servers for .edu, googleplex.edu, and compsci.googleplex.edu. The IP address is then passed to the local name server and then back to the user’s resolver, and finally, to her web browser software.*

> 图 56-3：DNS 域名解析过程示例。这个相当复杂的示例展示了同时使用迭代解析和递归解析的典型 DNS 域名解析。用户在 Web 浏览器中输入一个 DNS 域名（www.net.compsci.googleplex.edu），这会触发她客户机上的解析器向本地 DNS 域名服务器发出解析请求。该域名服务器同意代表解析器递归解析该域名，但采用迭代请求的方式来完成。这些请求依次发送到 DNS 根域名服务器，然后是 .edu、googleplex.edu 和 compsci.googleplex.edu 的域名服务器。随后，IP 地址被传递给本地域名服务器，再返回给用户的解析器，最后交给她的 Web 浏览器软件。

### Changes to Resolution to Handle Aliases (CNAME Records) / 为处理别名（CNAME 记录）对解析的更改

CNAME records are used to allow a constant name for a device to be presented to the outside world, while allowing the actual device that corresponds to the name to vary inside the organization. When a CNAME is used, it changes the name resolution process by adding an extra step: First we resolve the alias to the canonical name, and then we resolve the canonical name.

> CNAME 记录用于向外界呈现一个固定的设备名称，同时允许该名称在组织内部所对应的实际设备发生变化。使用 CNAME 时，域名解析过程会增加一个额外步骤：首先将别名解析为规范名称（canonical name），然后再解析该规范名称。

For example, web servers are almost always named starting with www., so at XYZ Industries, we want people to be able to find our website at www.xyzindustries.com. However, the web server may be shared with other services on bigserver.xyzindustries.com. We can set up a CNAME record to point www.xyzindustries.com to bigserver.xyzindustries.com. Resolution of www will result in a CNAME pointing to bigserver, which is then itself resolved. If in the future, our business grows and we decide to upgrade our web service to run on biggerserver.xyzindustries.com, we just change the CNAME record, and users are unaffected.

> 例如，Web 服务器几乎总是以 www. 开头命名，因此在 XYZ Industries，我们希望人们能通过 www.xyzindustries.com 访问我们的网站。然而，该 Web 服务器可能与其他服务共同运行在 bigserver.xyzindustries.com 上。我们可以设置一条 CNAME 记录，将 www.xyzindustries.com 指向 bigserver.xyzindustries.com。这样，解析 www 时会得到一条指向 bigserver 的 CNAME 记录，然后再对 bigserver 本身进行解析。如果将来业务增长，我们决定将 Web 服务升级到 biggerserver.xyzindustries.com 上运行，只需修改 CNAME 记录，用户完全不受影响。

## DNS Reverse Name Resolution Using the IN-ADDR.ARPA Domain / 使用 IN-ADDR.ARPA 域的 DNS 反向域名解析

If most people were asked to identify the core job of DNS to one function, they would probably say it was converting the names of objects into the numeric IP addresses associated with them. (Well, they would if they knew much about DNS.) For this reason, DNS is sometimes compared to a telephone book, or to telephone 411 (information) service. There are certain problems with this analogy, but at the highest level, it is valid. In both cases, we take a name, consult a database (of one type or another), and produce from it a number that matches that name.

> 如果让大多数人用一项功能来概括 DNS 的核心工作，他们可能会说是将对象的名称转换为与其关联的数字 IP 地址。（好吧，前提是他们对 DNS 有一定了解。）正因如此，DNS 有时会被比作电话簿，或者美国的 411 查号台服务。这个类比存在一定问题，但从最高层次看是成立的：在这两种情况下，我们都是输入一个名称，查询某种数据库，然后从中得到与该名称匹配的号码。

In the real world, there are sometimes situations where you don’t want to find the phone number that goes with a name, but rather, you have a phone number and want to know what person it belongs to. For example, this might happen if your telephone records the number of incoming calls but you don’t have caller ID to display the name associated with a number. You might also find a phone number on a piece of paper and not remember whose number it is.

> 在现实生活中，有时你并不是想根据姓名查电话号码，而是手里有一个电话号码，想知道它属于谁。例如，当你的电话记录了来电号码但没有来电显示来展示对应姓名时，或者你在纸上发现一个电话号码却想不起来是谁的号码时，就会出现这种情况。

Similarly, in the networking world, there are many situations where we have an IP address and want to know what name goes with it. For example, a World Wide Web server records the IP address of each device that connects to it in its server logs, but these numbers are generally meaningless to humans, who prefer to see the names that go with them. A more serious example might be a hacker trying to break into your computer; by converting the IP address into a name, you might be able to find out what part of the world he is from, what Internet service provider (ISP) he is using, and so forth. There are also many reasons why a network administrator might want to find out the name that goes with an address, for setup or troubleshooting purposes.

> 同样，在网络世界中，也有许多情况下我们手里有一个 IP 地址，却想知道它对应的域名。例如，万维网（WWW）服务器会在日志中记录每个连接到它的设备的 IP 地址，但这些数字对人类来说通常毫无意义，人们更希望看到与之对应的名称。一个更严肃的例子是黑客试图侵入你的计算机；通过将 IP 地址转换为域名，你或许能查明他来自世界哪个地区、使用的是哪家互联网服务提供商（ISP）等等。此外，出于配置或故障排除的目的，网络管理员也有很多理由需要查找与某个地址对应的名称。

DNS originally included a feature called inverse querying that would allow this type of “opposite” resolution.

> DNS 最初包含一项名为逆向查询（inverse querying）的功能，以支持这种“相反”的解析。

### The Original Method: Inverse Querying / 原始方法：逆向查询

For inverse querying, a resolver could send a query which, instead of having a name filled in and a space for the server to fill in the IP address, had the IP address and a space for the name. The server would check its RRs and return the name to the resolver.

> 在逆向查询中，解析器可以发送这样一种查询：它不是填入域名、留出空间让服务器填写 IP 地址，而是填入 IP 地址、留出空间让服务器填写域名。服务器会检查自己的资源记录（RR），并将域名返回给解析器。

This works fine in theory, and even in practice, if the internetwork is very small. However, remember that due to the distributed nature of DNS information, the biggest part of the job of resolution is finding the right server. Now, in the case of regular resolution, we can easily find the right server by traversing the hierarchy of servers. This is possible because the servers are connected together following a hierarchy of names.

> 这在理论上行得通，如果互连网络非常小，甚至在实践中也行得通。然而请记住，由于 DNS 信息的分布式特性，解析工作中最大的一部分是找到正确的服务器。在常规解析中，我们可以通过遍历服务器层次结构轻松找到正确的服务器，这是因为服务器是按照域名层次结构连接在一起的。

DNS servers are not, however, arranged based on IP address. This means that to use inverse queries, we need to use the right name server for the IP address we want to resolve into a name, with no easy way to find out what it is. Sure, we could try sending the inverse query to the authoritative DNS server for every zone in the hierarchy. If you tried, it would probably take you longer than it took to write this book, so let’s not go there. The end result of all of this is that inverse queries were never popular, except for local server troubleshooting. They were formally removed from DNS in November 2002 through the publishing of RFC 3425.

> 然而，DNS 服务器并不是按 IP 地址来组织的。这意味着要使用逆向查询，我们必须找到负责将目标 IP 地址解析为域名的正确域名服务器，却没有简便的方法知道它是哪一台。当然，我们可以尝试向层次结构中每个区域的权威 DNS 服务器发送逆向查询。但如果你真这么做了，所花的时间大概比我写这本书还要长，所以我们还是别这么干了。所有这一切的最终结果是，逆向查询除了用于本地服务器故障排除外，从未真正流行起来。2002 年 11 月，随着 RFC 3425 的发布，逆向查询被正式从 DNS 中移除。

So, what to do? Well, the problem is that the servers are arranged by name and not by IP address. The solution, therefore, is as simple as it sounds: Arrange the servers by IP address. This doesn’t mean we remove the name hierarchy, or duplicate all the servers, or anything silly like that. Instead, we create an additional, numerical hierarchy that coexists with the name hierarchy. We then use this to find names from numbers, using a process commonly called reverse name resolution.

> 那么该怎么办呢？问题在于服务器是按域名而非 IP 地址排列的。因此，解决方法听起来很简单：按 IP 地址排列服务器。这并不是说要删除域名层次结构，或者把所有服务器复制一份，或者做其他类似蠢事。相反，我们创建了一个额外的、与域名层次结构并存的数字层次结构。然后，我们利用它通过数字查找域名，这一过程通常称为反向域名解析（reverse name resolution）。

### The IN-ADDR.ARPA Name Structure for Reverse Resolution / 用于反向解析的 IN-ADDR.ARPA 域名结构

The name hierarchy for the Internet is implemented using a special domain called IN-ADDR.ARPA, located within the reserved .ARPA TLD (IN-ADDR stands for INternet ADDRess). Recall from the discussion in Chapter 54 that .ARPA was originally used to transition old Internet hosts to DNS and is now used by the folks that run the Internet for various purposes.

> 互联网的这一名称层次结构是通过一个称为 IN-ADDR.ARPA 的特殊域来实现的，它位于保留顶级域 .ARPA 下（IN-ADDR 代表 INternet ADDRess）。回想第 54 章的讨论，.ARPA 最初用于将旧的互联网主机过渡到 DNS，如今由互联网运营者用于各种用途。

A special numerical hierarchy is created within IN-ADDR.ARPA that covers the entire IP address space (see Figure 56-4):

> 在 IN-ADDR.ARPA 内创建了一个覆盖整个 IP 地址空间的特殊数字层次结构（见图 56-4）：

- At the first level within IN-ADDR.ARPA there are 256 subdomains called 0, 1, 2, and so on, up to 255; for example, 191.IN-ADDR.ARPA. (Actually, there may not be all 256 of these, since some IP addresses are reserved, but let’s ignore that for now.)
  > 在 IN-ADDR.ARPA 内的第一级有 256 个子域，分别命名为 0、1、2，一直到 255；例如 191.IN-ADDR.ARPA。（实际上，由于部分 IP 地址是保留地址，可能并没有全部 256 个，但这里先忽略这一点。）
- Within each of the first-level subdomains, there are 256 further subdomains at the second level, numbered the same way. So, for example, one of these would be 27.191.IN-ADDR.ARPA.
  > 在每个第一级子域下，又有 256 个第二级子域，编号方式相同。例如，其中一个便是 27.191.IN-ADDR.ARPA。
- Again, there are 256 subdomains at the third level within each of the second-level subdomains, such as 203.27.191.IN-ADDR.ARPA.
  > 同样，每个第二级子域下有 256 个第三级子域，例如 203.27.191.IN-ADDR.ARPA。
- Finally, there are 256 subdomains at the fourth level within each of the third-level subdomains, such as 8.203.27.191.IN-ADDR.ARPA.
  > 最后，每个第三级子域下有 256 个第四级子域，例如 8.203.27.191.IN-ADDR.ARPA。

As you can see, within IN-ADDR.ARPA, we have created a name space that parallels the address space of the Internet Protocol (IP). Yes, this means there are several billion nodes and branches in this part of the Internet DNS name space!

> 正如你所看到的，在 IN-ADDR.ARPA 中，我们创建了一个与互联网协议（IP）地址空间相平行的命名空间。是的，这意味着互联网 DNS 命名空间的这一部分包含了数十亿个节点和分支！

### RR Setup for Reverse Resolution / 反向解析的 RR 设置

With this structure in place, we can now associate one entry in this name space with each entry in the real DNS name space. We do this using the Pointer (PTR) RR type. For example, if www.xyzindustries.com has the IP address 191.27.203.8, then the DNS server for its zone will have an Address (A) RR indicating this. In master file text format, it will say something like this:

> 有了这一结构，我们现在就可以将真实 DNS 命名空间中的每个条目与该命名空间中的一个条目关联起来。我们通过指针（PTR）资源记录类型来实现这一点。例如，如果 www.xyzindustries.com 的 IP 地址是 191.27.203.8，那么其所在区域的 DNS 服务器就会有一条地址（A）资源记录来表明这一点。在主文件文本格式中，它大致如下：

```text
www.xyzindustries.com. A 191.27.203.8
```

![Figure 56-4: The DNS IN-ADDR.ARPA reverse name resolution hierarchy / 图 56-4：DNS IN-ADDR.ARPA 反向域名解析层次结构](images/fig_56_4.png)

*Figure 56-4: The DNS IN-ADDR.ARPA reverse name resolution hierarchy. The special IN-ADDR.ARPA hierarchy was created to allow easy reverse lookups of DNS names. IN-ADDR.ARPA contains 256 subdomains numbered 0 to 255, each of which has 256 subdomains numbered 0 to 255, and so forth, down to four levels. Thus, each IP address is represented in the hierarchy. This example shows the DNS domain name www.xyzindustries.com. It would have a conventional RR pointing to its IP address, 191.27.203.8, as well as a reverse resolution record at 8.203.27.191.IN-ADDR.ARPA, pointing to the domain name www.xyzindustries.com.*

> 图 56-4：DNS IN-ADDR.ARPA 反向域名解析层次结构。创建特殊的 IN-ADDR.ARPA 层次结构是为了方便地进行 DNS 域名的反向查找。IN-ADDR.ARPA 包含 256 个编号从 0 到 255 的子域，每个子域又包含 256 个编号从 0 到 255 的子域，以此类推，共四级。因此，每个 IP 地址都在该层次结构中有所表示。本例展示了 DNS 域名 www.xyzindustries.com。它会有一条指向其 IP 地址 191.27.203.8 的常规资源记录，以及一条位于 8.203.27.191.IN-ADDR.ARPA、指向域名 www.xyzindustries.com 的反向解析记录。

However, there will also be the following entry for it within the IN-ADDR.ARPA domain:

> 然而，在 IN-ADDR.ARPA 域中也会有如下对应的条目：

```text
8.203.27.191.IN-ADDR.ARPA PTR www.xyzindustries.com
```

> **[Note / 注意]** Remember that DNS names are case-insensitive, so IN-ADDR.ARPA could also be given as in-addr.arpa.
>
> 请记住，DNS 域名不区分大小写，因此 IN-ADDR.ARPA 也可以写作 in-addr.arpa。

Once this is done, reverse name resolution can be easily performed by doing a name resolution on 8.203.27.191.in-addr.arpa. If we do this, a server for the IN-ADDR.ARPA domain will return to us the name www.xyzindustries.com. This is shown in Figure 56-4.

> 完成这一步后，只需对 8.203.27.191.in-addr.arpa 执行一次域名解析，即可轻松实现反向域名解析。这样做时，IN-ADDR.ARPA 域的服务器会向我们返回域名 www.xyzindustries.com。如图 56-4 所示。

> **[Key Concept / 核心概念]** Most name resolutions require that we transform a DNS domain name into an IP address. However, there are cases where we want to perform a reverse name resolution, by starting with an IP address and finding out what domain name matches it. This is difficult to do using the conventional DNS distributed name hierarchy, because there is no easy way to find the DNS server containing the entries for a particular IP address. To this end, a special hierarchy called IN-ADDR.ARPA was set up for reverse name lookups. This hierarchy contains four levels of numerical subdomains structured so that each IP address has its own node. The node for an IP address contains an entry that points to the DNS domain name associated with that address.
>
> 大多数域名解析要求我们将 DNS 域名转换为 IP 地址。但在某些情况下，我们希望执行反向域名解析，即从 IP 地址出发查找与之匹配的域名。使用传统的 DNS 分布式域名层次结构很难做到这一点，因为没有简便的方法找到包含特定 IP 地址条目的 DNS 服务器。为此，人们建立了一个称为 IN-ADDR.ARPA 的特殊层次结构用于反向域名查找。该层次结构包含四级数字子域，其结构使每个 IP 地址都拥有自己的节点。每个 IP 地址的节点包含一条指向与该地址关联的 DNS 域名的记录。

I’m sure you’ve noticed that the numbers are backward in the IN-ADDR.ARPA domain. We’ve already seen the reason for this: Name resolution proceeds from the least specific to the most specific element, going from right to left. In contrast, IP addresses have the least specific octet on the left and the most specific on the right. Thus, we reverse them to maintain consistency with the DNS name space.

> 我敢肯定你已经注意到，IN-ADDR.ARPA 域中的数字顺序是倒过来的。我们前面已经看到过原因：域名解析是从右向左、从最通用元素推进到最具体元素的。相反，IP 地址的最通用八位组在左边，最具体八位组在右边。因此，我们将它们倒序排列，以与 DNS 命名空间保持一致。

This immediately yields one extra benefit. Just as we can delegate authority for portions of the regular name space, for example, letting XYZ Industries be in charge of everything in xyzindustries.com, we can also delegate authority for parts of the IN-ADDR.ARPA name space. For example, since the Massachusetts Institute of Technology (MIT) owns all IP addresses with a first octet of 18 (at least, I think it still does), it is possible that if MIT wanted to, it could control the 18.IN-ADDR.ARPA domain as well for reverse queries. This would not be possible without reversing the octets.

> 这立即带来了一个额外的好处。正如我们可以委派常规命名空间中某一部分的管理权限（例如，让 XYZ Industries 负责 xyzindustries.com 中的所有内容）一样，我们也可以委派 IN-ADDR.ARPA 命名空间中某一部分的管理权限。例如，由于麻省理工学院（MIT）拥有所有第一个八位组为 18 的 IP 地址（至少我认为它现在仍然拥有），如果 MIT 愿意，它也可以同时控制 18.IN-ADDR.ARPA 域以处理反向查询。如果不把八位组倒序排列，这是不可能实现的。

Note that for this system to work reliably, it is essential that the data in the regular name space and the reverse name space remain consistent. Whenever a new DNS name is registered, an appropriate entry must be made within IN-ADDR.ARPA as well. Special procedures have been put into place to allow these pointer entries to be created automatically.

> 请注意，要使该系统可靠运行，常规命名空间和反向命名空间中的数据必须保持一致。每当注册一个新的 DNS 域名时，也必须在 IN-ADDR.ARPA 中添加相应的条目。目前已经建立了专门的规程，以允许自动创建这些指针条目。

> **[Related Information / 相关信息]** A similar scheme using a different reverse domain is used for DNS under version 6 of the Internet Protocol (IPv6). See the end of Chapter 57 for more information.
>
> 在互联网协议第 6 版（IPv6）下的 DNS 中，也采用了使用不同反向域的类似方案。更多信息请参见第 57 章末尾。

## DNS Electronic Mail Support and Mail Exchange (MX) Resource Records / DNS 电子邮件支持与邮件交换（MX）资源记录

Most savvy users of the Internet know that DNS exists, and they usually associate it with the most common Internet applications. Of these applications, the “Big Kahuna” is the World Wide Web. It’s probably the case that the majority of DNS name resolution requests are spawned as a result of web server domain names being typed into browsers billions of times a day, as well as requests for named pages generated by both user mouse clicks and web-based applications.

> 大多数懂行的互联网用户都知道 DNS 的存在，并且通常将其与最常见的互联网应用联系在一起。在这些应用中，“老大”当属万维网（World Wide Web）。绝大多数 DNS 域名解析请求，很可能都是由每天数十亿次在浏览器中输入 Web 服务器域名，以及用户点击鼠标和基于 Web 的应用所生成的页面请求触发的。

Of course, DNS is not tied specifically to any one application. We can specify names in any place where an IP address would go. For example, you can use a DNS name instead of an address for an FTP client, or even for a troubleshooting utility like traceroute or ping (see Chapter 88). The resolver will, in each case, take care of translating the name for you.

> 当然，DNS 并非专门绑定于某一个应用。我们可以在任何需要填入 IP 地址的地方指定域名。例如，你可以在 FTP 客户端中，甚至在 traceroute 或 ping 等故障排除实用工具（见第 88 章）中，使用 DNS 域名来代替地址。在每种情况下，解析器都会负责为你完成域名翻译。

There’s one application that has always used DNS, but it’s one that doesn’t usually spring to mind when you think about DNS: electronic mail (discussed in Part III-7). Electronic mail (email) is, in fact, more reliant on DNS than just about any other TCP/IP application. Consider that while you may sometimes type an IP address for a command like traceroute, or even type it into a browser, you probably have never sent anyone mail by entering joe@14.194.29.60 into your email client. You type something like joe@xyzindustries.com, and DNS takes care of figuring out where email for XYZ Industries is to go.

> 有一种应用自始至终都在使用 DNS，但你在想到 DNS 时通常不会立刻想到它：电子邮件（见第 III-7 部分）。事实上，电子邮件（email）对 DNS 的依赖程度比几乎任何其他 TCP/IP 应用都要高。想想看，虽然你有时可能会在 traceroute 命令中甚至浏览器里直接输入 IP 地址，但你大概从未在电子邮件客户端中输入 joe@14.194.29.60 来给别人发过邮件。你输入的是类似 joe@xyzindustries.com 这样的地址，而 DNS 则负责查明发往 XYZ Industries 的电子邮件应该送到哪里。

### Special Requirements for Email Name Resolution / 电子邮件域名解析的特殊要求

Name resolution for email addresses is different from other applications in DNS, for three reasons (which I describe in more detail in the discussion of TCP/IP email addressing and address resolution in Chapter 75):

> 电子邮件地址在 DNS 中的域名解析与其他应用不同，原因有三点（我将在第 75 章讨论 TCP/IP 电子邮件寻址与地址解析时更详细地说明）：

- We may not want email to go to the exact machine specified by the address.
  > 我们可能不希望电子邮件被直接发送到该地址所指定的确切机器上。
- We need to be able to change server names without changing everyone’s email address.
  > 我们需要能够在不更改所有人电子邮件地址的情况下更改服务器名称。
- We need to be able to support multiple servers for handling mail.
  > 我们需要能够支持多台服务器来处理邮件。

For example, XYZ Industries might want to use a dedicated mail server called mail.xyzindustries.com to handle incoming mail, but actually construct all of its email addresses to use @xyzindustries.com. This makes addresses shorter and allows the server’s name to be changed without affecting user addresses. If the company wishes, it might decide to use two servers, mail1.xyzindustries.com and mail2.xyzindustries.com, for redundancy, and again have just @xyzindustries.com for addresses.

> 例如，XYZ Industries 可能希望使用一台名为 mail.xyzindustries.com 的专用邮件服务器来处理传入邮件，但实际上将所有电子邮件地址都构造为使用 @xyzindustries.com。这样不仅能使地址更简短，而且允许在更换服务器名称时不影响用户地址。如果公司愿意，还可以决定使用两台服务器 mail1.xyzindustries.com 和 mail2.xyzindustries.com 来提供冗余，同时邮箱地址仍然只使用 @xyzindustries.com。

To allow the flexibility needed for these situations, a special DNS RR type, called a Mail Exchange (MX) record, is defined.

> 为了提供这些场景所需的灵活性，DNS 定义了一种特殊的资源记录类型，称为邮件交换（MX）记录。

### The Mail Exchange (MX) Record and Its Use / 邮件交换（MX）记录及其使用

Each MX record specifies a particular mail server that is to be used to handle incoming email for a particular domain. Once this record is established, resolution of email messages is pretty much similar to regular resolution. Suppose you want to send a message to joe@xyzindustries.com. The basic process is as follows:

> 每条 MX 记录都指定了用于处理特定域传入电子邮件的某台邮件服务器。一旦建立了该记录，电子邮件的解析就与常规解析非常相似了。假设你想给 joe@xyzindustries.com 发送一封邮件，其基本过程如下：

1. Your email client invokes the resolver on your local machine to perform an email resolution on xyzindustries.com.
   > 你的电子邮件客户端调用本地机器上的解析器，对 xyzindustries.com 执行电子邮件解析。
2. Your local resolver and local DNS server follow the process described earlier in this chapter to find the authoritative server for xyzindustries.com, which is ns1.xyzindustries.com.
   > 你的本地解析器和本地 DNS 服务器按照本章前面描述的过程，找到 xyzindustries.com 的权威服务器，即 ns1.xyzindustries.com。
3. ns1.xyzindustries.com finds the MX record for xyzindustries.com and replies back indicating that mail.xyzindustries.com should be used for email.
   > ns1.xyzindustries.com 找到 xyzindustries.com 的 MX 记录，并返回回复，指明应使用 mail.xyzindustries.com 来处理电子邮件。

The email client can’t actually send anything to mail.xyzindustries.com; it needs its IP address. So, it would then need to resolve that name. This resolution request will likely end up right back at the same DNS name server that just handled the MX request. To eliminate the inefficiency of two separate resolutions, the DNS name server can combine the information. In our example, ns1.xyzindustries.com will include the A (Address) RR for mail.xyzindustries.com in the Additional section of the DNS message that it sends in step 3.

> 电子邮件客户端实际上无法直接向 mail.xyzindustries.com 发送任何东西，它需要知道该服务器的 IP 地址。因此，它接下来就需要解析这个域名。该解析请求很可能会再次发往刚刚处理了 MX 请求的同一台 DNS 域名服务器。为了消除两次独立解析所带来的低效，DNS 域名服务器可以将信息合并发送。在我们的例子中，ns1.xyzindustries.com 会在第 3 步发送的 DNS 消息的“附加部分（Additional section）”中一并包含 mail.xyzindustries.com 的 A（地址）资源记录。

> **[Note / 注意]** RFC 1035 originally defined several other RR types related to email as well: Mailbox (MB), Mail Group (MG), and Mail Rename (MR). These are called “experimental” in the standard. I think the experiment failed, whatever it was, because I don’t believe these are used today. There are also two even older mail-related RRs, Mail Destination (MD) and Mail Forwarder (MF), which must have been used at one time but were already obsolete at the time RFC 1035 itself was written.
>
> RFC 1035 最初还定义了其他几种与电子邮件相关的资源记录类型：邮箱（MB）、邮件组（MG）和邮件重命名（MR）。它们在标准中被称为“实验性的（experimental）”。不管那是什么实验，我觉得它失败了，因为我想这些记录如今已经不再使用了。还有两种更古老的邮件相关资源记录——邮件目的地（MD）和邮件转发器（MF），它们过去肯定使用过，但在 RFC 1035 编写时就已经过时了。

It is also possible to specify multiple MX records for a particular domain, each pointing to a different mail server’s name. This provides redundancy, so if there is a problem with one mail server, another can pick up the slack. DNS allows each mail server to be specified with a preference value, so you can clearly indicate which is the main mail server, which is the first backup, the second backup, and so on. The DNS server will choose the mail server with the lowest preference value first, then the next highest one, and so on.

> 也可以为某个特定域指定多条 MX 记录，每条记录指向不同邮件服务器的名称。这提供了冗余能力，因此如果一台邮件服务器出现问题，另一台可以顶上。DNS 允许为每台邮件服务器指定一个优先级值（preference value），这样你就可以清楚地指明哪台是主邮件服务器、哪台是第一备用服务器、哪台是第二备用服务器，以此类推。DNS 服务器会优先选择优先级值最低的邮件服务器，其次是次低的，依此类推。

> **[Key Concept / 核心概念]** Since email is sent using host names and not IP addresses, DNS contains special provisions to support the transfer of email between sites. Special Mail Exchange (MX) DNS RRs are set up that contain the names of mail servers that a domain wants to use for handling incoming email. Before sending email to a site, a device performs a name resolution to get that site’s MX record, so it knows where to send the message.
>
> 由于电子邮件是使用主机名而不是 IP 地址发送的，DNS 包含专门的机制来支持站点之间的电子邮件传输。人们通过设置特殊的邮件交换（MX）DNS 资源记录，来保存某个域希望用于处理传入电子邮件的邮件服务器名称。在向某个站点发送电子邮件之前，设备会执行一次域名解析以获取该站点的 MX 记录，从而知道将邮件发往何处。

# Chapter 57: DNS Messaging and Message, Resource Record, and Master File Formats / 第 57 章：DNS 报文交互以及报文、资源记录和主文件格式

Networking is all about the communication of information between connected devices. In the case of the Domain Name System (DNS), information about names and objects on the internetwork is exchanged during each of the many types of operations DNS performs. This involves sending messages between devices. Like most protocols, DNS uses its own set of messages with distinct field formats, and it follows a particular set of rules for generating them and transporting them over the internetwork.

> 网络通信的核心在于互连设备之间的信息交换。对于域名系统（DNS）而言，在其执行的众多操作中，每一项都需要交换关于互联网络上名称和对象的信息，这涉及在设备之间发送报文。与大多数协议一样，DNS 使用自己的一套具有特定字段格式的报文，并遵循一系列特定规则来生成这些报文以及在互联网络上传输它们。

In this chapter, I explain how messages are generated and sent in DNS, and I describe the formats used for messages and resource records (RRs). I begin with an overview discussion of DNS messages and how they are generated and transported. I provide an overview of the general DNS message format and the five sections it contains. I describe the notation used for names and the special compression method that helps keep DNS messages down in size. I then show the fields in the DNS message Header and Question section. I illustrate the common field format used for all RRs and the specific fields in the most important record types. I also provide a description of the format used for DNS text master files.

> 在本章中，我将解释 DNS 中报文是如何生成和发送的，并描述报文和资源记录（RR）所采用的格式。我首先概述 DNS 报文及其生成和传输方式，并介绍 DNS 通用报文格式及其包含的五个部分。接着，我将描述名称所采用的表示法，以及有助于减小 DNS 报文体积的特殊压缩方法。随后，我将展示 DNS 报文“头部（Header）”和“问题（Question）”部分中的各个字段。我还会阐明所有 RR 共用的字段格式以及最重要记录类型中的特定字段，并对 DNS 文本主文件的格式进行说明。

I conclude with a brief discussion of the changes made to DNS to support Internet Protocol version 6 (IPv6). Most of these changes (but not all of them) are associated with message formats and RRs, the subject of this chapter.

> 最后，我将简要讨论为支持互联网协议第 6 版（IPv6）而对 DNS 所做的改动。这些改动中的大部分（但并非全部）都与本章的主题——报文格式和资源记录——有关。

> **[Background Information / 背景信息]** This chapter assumes that you are already familiar with DNS concepts and operation as described in Chapters 52 through 56.
>
> 本章假定你已经熟悉第 52 章至第 56 章中介绍的 DNS 概念和运行机制。

## DNS Message Generation and Transport / DNS 报文的生成与传输

In the preceding chapters in this part of the book, we have explored the many different tasks that servers and resolvers perform: regular name resolution, reverse name resolution, email resolution, zone transfers, and more. Each of these operations requires that information be exchanged between a pair of DNS devices. Like so many other TCP/IP protocols, DNS is designed to accomplish this information transfer using a client/server model. All DNS exchanges begin with a client sending a request and a server responding with an answer.

> 在本书本部分的前面几章中，我们探讨了服务器和解析器执行的许多不同任务：正向名称解析、反向名称解析、电子邮件解析、区域传送等等。这些操作中的每一项都需要在一对 DNS 设备之间交换信息。与许多其他 TCP/IP 协议一样，DNS 被设计为使用客户端/服务器模型来完成这种信息传输。所有 DNS 交互都以客户端发送请求、服务器返回应答开始。

### DNS Client/Server Messaging Overview / DNS 客户端/服务器报文交互概述

In Chapter 8’s overview of TCP/IP’s client/server nature, I explained a potential source of confusion regarding these terms: the fact that they refer to hardware roles, software roles, and transactional roles. This issue definitely applies when it comes to DNS. You’ve already seen that DNS implementation consists of two sets of software elements: resolvers that act as clients and name servers that are the servers. Resolver software usually runs on client machines like PCs, while name server software often runs on dedicated server hardware. However, these designations are based on the overall role of the hardware and software.

> 在第 8 章关于 TCP/IP 客户端/服务器特性的概述中，我解释了这些术语可能引起混淆的一个原因：它们可以指代硬件角色、软件角色以及事务角色。这个问题在 DNS 中同样存在。你已经看到，DNS 的实现由两组软件元素组成：充当客户端的解析器和充当服务器的域名服务器。解析器软件通常运行在 PC 等客户端机器上，而域名服务器软件通常运行在专用的服务器硬件上。不过，这些称谓是基于硬件和软件的总体角色而言的。

From a messaging viewpoint, the client is the initiator of the communication, regardless of what type of machine does this initiating, and the server is the device that responds to the client. A resolver usually acts as a client and a name server as a server. However, in a particular exchange, a DNS name server can act as a client, in at least two cases. First, in recursive name resolution, a server generates requests to others servers and therefore acts as a client. Second, in administrative functions like zone transfers, one server acts as a client and sends a request to another server. (There are no cases in DNS that I know of where a resolver acts as a server, incidentally.)

> 从报文交互的角度来看，客户端是通信的发起方（无论发起通信的是什么类型的机器），而服务器是响应客户端的设备。解析器通常充当客户端，域名服务器通常充当服务器。但是，在特定的交互中，DNS 域名服务器至少在两种情况下会充当客户端。首先，在递归名称解析中，服务器会向其他服务器生成请求，因此充当客户端。其次，在区域传送等管理功能中，一台服务器会充当客户端并向另一台服务器发送请求。（顺便一提，据我所知，在 DNS 中没有任何情况是解析器充当服务器的。）

Most transactions in DNS consist of the exchange of a single query message and a single response message. The device acting as client for the transaction creates the query and sends it to the server; the server then sends back a reply. In certain cases where a great deal of data needs to be sent, such as zone transfers, the server may send back multiple messages. Multiple such transactions may be required to perform a complete name resolution, as the example of the DNS resolution process in the previous chapter demonstrated.

> DNS 中的大多数事务由单个查询报文和单个响应报文的交换组成。在事务中充当客户端的设备创建查询并将其发送到服务器，然后服务器发回回复。在需要发送大量数据的某些情况下（例如区域传送），服务器可能会发回多个报文。正如上一章中 DNS 解析过程的示例所示，执行一次完整的名称解析可能需要多次这样的事务。

### DNS Message Transport Using UDP and TCP / 使用 UDP 和 TCP 传输 DNS 报文

TCP/IP has two different transport layer protocols: the User Datagram Protocol (UDP) and Transmission Control Protocol (TCP) (see Part II-8). UDP and TCP share layer 4 in the TCP/IP model, because they are so different in terms of capabilities and operation. Some application layer protocols need the services of TCP and can use it to take advantage of them, while others are better off with the simpler UDP. DNS is itself a perfect example of the valid reasons for having both UDP and TCP in the protocol suite (see Chapter 42), because it uses both.

> TCP/IP 有两种不同的传输层协议：用户数据报协议（UDP）和传输控制协议（TCP）（参见第二部分第 8 篇）。UDP 和 TCP 在 TCP/IP 模型中共同处于第 4 层，因为它们在功能和运行方式上差异很大。某些应用层协议需要 TCP 的服务并可以借助它获益，而另一些应用层协议则更适合使用更简单的 UDP。DNS 本身就是协议簇中同时保留 UDP 和 TCP 的绝佳例证（参见第 42 章），因为它同时使用这两种协议。

UDP is a simple connectionless protocol that provides no real features but is very fast. It is ideally suited for small, quick exchanges of information and can be faster than TCP because there is no need to establish a connection. This makes it a good choice for most of the conventional queries used in DNS, because they are normally very short, and fast data exchange is important. For this reason, the DNS standards recommend use of UDP for queries and replies as part of regular and reverse name resolution. UDP DNS messages are limited to 512 bytes; longer messages are truncated, and a special bit in the header is set to indicate that this has occurred. If a message being truncated causes a problem for its recipient, the query must be repeated using TCP.

> UDP 是一种简单的无连接协议，没有提供太多复杂功能，但速度非常快。它非常适合小而快的信息交换，由于无需建立连接，因此可以比 TCP 更快。这使得它成为 DNS 中大多数常规查询的理想选择，因为这些查询通常很短，而且快速的数据交换至关重要。出于这个原因，DNS 标准建议在正向和反向名称解析中使用 UDP 进行查询和回复。UDP DNS 报文的长度限制为 512 字节；更长的报文会被截断，并且头部中的一个特殊标志位会被置位以指示发生了截断。如果报文被截断给接收方造成问题，则必须使用 TCP 重新发送查询。

> **[Note / 注意]** The 512-byte limit on DNS UDP messages can be surpassed if the optional Extension Mechanisms for DNS (EDNS0) are implemented. These are described in RFC 2671.
>
> 如果实现了可选的 DNS 扩展机制（EDNS0），就可以突破 DNS UDP 报文 512 字节的限制。RFC 2671 对此进行了描述。

Since UDP does not provide reliable delivery of messages, DNS clients must keep track of requests they have sent. If no response is received after a particular amount of time, the request must be retransmitted. The need to take care of these details is considered an acceptable trade-off for the lower setup costs involved with UDP, such as not requiring a connection. The rate at which retransmissions are sent is usually set at a minimum of two to five seconds to prevent excessive DNS traffic on the internetwork.

> 由于 UDP 不提供可靠的报文交付，DNS 客户端必须跟踪自己已发送的请求。如果在特定时间内没有收到响应，就必须重新传输该请求。与 UDP 较低的建立开销（例如无需建立连接）相比，自行处理这些细节被视为一种可接受的权衡。重传间隔通常设置为至少 2 到 5 秒，以防止互联网络上出现过多的 DNS 流量。

For certain special DNS transactions, UDP is simply inappropriate. The most common example of such a transaction is a zone transfer. While the query for a zone transfer is small in size, the amount of data sent in response can be quite large. The limit of 512 bytes for UDP is not even close to enough. Furthermore, we really do need to make sure that a zone transfer is accomplished reliably and with flow control and other data transfer management features, or we risk having corrupted zone information in our secondary DNS server databases.

> 对于某些特殊的 DNS 事务，UDP 根本不适用。此类事务中最常见的例子是区域传送。虽然区域传送的查询报文体积很小，但响应中发送的数据量可能非常庞大，UDP 的 512 字节限制远远不够。此外，我们确实需要确保区域传送是可靠完成的，并且具备流量控制和其他数据传输管理特性，否则辅助 DNS 服务器数据库中的区域信息可能会面临损坏的风险。

The solution is to use TCP for these types of exchanges. TCP allows messages to be of arbitrary length, and as a connection-oriented, acknowledged, reliable protocol, automatically provides the mechanisms we need to ensure that zone transfers and other lengthy operations complete successfully. The cost is the small amount of overhead needed to establish the connection, but since zone transfers are infrequent (compared to the sheer volume of regular name resolutions), this is not a problem.

> 解决方案是对这类交互使用 TCP。TCP 允许报文具有任意长度，并且作为一种面向连接、带确认、可靠的协议，它自动提供了确保区域传送和其他冗长操作成功完成所需的机制。其代价是建立连接所需的少量开销，但由于区域传送并不频繁（与常规名称解析的庞大数量相比），这并不是问题。

You can see how DNS nicely illustrates the roles of both TCP and UDP in TCP/IP. Since both transport protocols can be used, name servers listen for UDP and TCP requests on the same well-known port number, 53. The device acting as the client uses an ephemeral port number for the transaction. All DNS messages are sent unicast from one device directly to another.

> 你可以看到 DNS 很好地展示了 TCP 和 UDP 在 TCP/IP 中的各自作用。由于两种传输协议都可能被使用，域名服务器在同一个熟知端口号 53 上同时监听 UDP 和 TCP 请求。充当客户端的设备在事务中使用临时端口号。所有 DNS 报文都以单播方式从一台设备直接发送到另一台设备。

> **[Key Concept / 核心概念]** DNS uses both UDP and TCP to send messages. Conventional message exchanges are short, and thus well suited to the use of the very fast UDP; DNS itself handles the detection and retransmission of lost requests. For larger or more important exchanges of information, especially zone transfers, TCP is used—both for its reliability and its ability to handle messages of any size.
>
> DNS 同时使用 UDP 和 TCP 来发送报文。常规的报文交互很短，因此非常适合使用速度极快的 UDP；DNS 本身负责检测和重传丢失的请求。对于更大或更重要的信息交换（尤其是区域传送），则使用 TCP——既利用其可靠性，也利用其处理任意大小报文的能力。

## DNS Message Processing and General Message Format / DNS 报文处理与通用报文格式

As we’ve just discussed, DNS message exchanges are all based on the principle of client/server computing. In a particular exchange, one device acts as a client, initiating the communication by sending a query; the other acts as the server by responding to the query with an answer. This query/response behavior is an integral part of DNS, and it is reflected in the format used for DNS messages.

> 正如我们刚才讨论的，DNS 报文交换全部基于客户端/服务器计算原则。在一次特定的交互中，一台设备充当客户端，通过发送查询来发起通信；另一台设备充当服务器，通过返回应答来响应该查询。这种查询/响应行为是 DNS 的核心组成部分，并且也体现在 DNS 报文所采用的格式中。

A common message format is used for DNS queries and responses. This message format contains five sections that provide a place for the query asked by the client, the answer(s) provided by the server, and header information that controls the entire process. Table 57-1 describes the DNS general message format, providing a brief summary of each of its sections and how they are used. You can also see a simplified illustration of the message format in Figure 57-1.

> DNS 查询和响应使用同一种通用报文格式。该报文格式包含五个部分，用于存放客户端发起的查询、服务器提供的应答以及控制整个过程的头部信息。表 57-1 描述了 DNS 通用报文格式，简要总结了每个部分及其用途。你还可以在图 57-1 中看到该报文格式的简化示意图。

![Table 57-1: DNS General Message Format / 表 57-1：DNS 通用报文格式](images/table_57_1.png)

The Header section is always present in all messages and is fixed in length. In addition to containing important DNS control information, it has a flag (QR) that indicates whether a message is a query or a response. It also has four “count” fields that tell the recipient the number of entries in the other four sections.

> 头部（Header）部分在所有报文中始终存在，且长度固定。除了包含重要的 DNS 控制信息外，它还有一个标志位（QR）用于指示报文是查询还是响应。它还包含四个“计数”字段，用于告知接收方其余四个部分中的条目数量。

When a client initiates a query, it creates a message with the fields in the Header section filled in, and one or more queries (requests for information) in the Question section. It sets the QR flag to 0 to indicate that this is a query, and it places a number in the QDCount field of the header that indicates the number of questions in the Question section. The number of entries in the other sections are usually 0, so their count fields (ANCount, NSCount, and ARCount) are set to 0 in the header. (Although more than one question can be put into a query, usually only one is included.)

> 当客户端发起查询时，它会创建一个报文，填好头部部分的字段，并在问题（Question）部分放入一个或多个查询（信息请求）。它将 QR 标志设置为 0 以表示这是一个查询，并在头部的 QDCount 字段中填入问题部分中的问题数量。其他部分的条目数通常为 0，因此它们的计数字段（ANCount、NSCount 和 ARCount）在头部中被设置为 0。（虽然一个查询中可以放入多个问题，但通常只包含一个。）

![Figure 57-1: DNS general message format / 图 57-1：DNS 通用报文格式](images/fig_57_1.png)

When the server receives the query, it processes it and performs the information retrieval operation requested (if it can). It then uses the query as the basis for its response message. The Header and Question sections are copied to the response message, and the QR flag is set to 1 to indicate that the message is a reply. Certain fields are also changed in the Header section to provide information back to the client. For example, the server sets the RCode (Response Code) field to indicate whether the query was successful or if an error occurred, and if one did occur, to indicate what the problem was. The next section of this chapter illustrates all the Header fields and indicates how each is used by both client and server.

> 当服务器收到查询时，它会进行处理并执行所请求的信息检索操作（如果可以的话）。然后，它以该查询为基础构建响应报文。头部和问题部分被复制到响应报文中，且 QR 标志被设置为 1 以表示该报文是回复。头部中的某些字段也会被修改，以便向客户端反馈信息。例如，服务器会设置 RCode（响应代码）字段来指示查询是否成功或是否发生错误，以及如果发生错误，具体是什么问题。本章下一节将展示所有头部字段，并说明客户端和服务器如何分别使用每个字段。

The server is also responsible for filling in the other three sections of the message: Answer, Authority, and Additional. These sections share the same basic format, each carrying one or more RRs that use a common record format. The number of records in each section is indicated using the count fields in the message header. The sections differ only in terms of the types of records they carry. Answer records are directly related to the question asked, while Authority records carry RRs that identify other name servers. Authority records are thus the means by which name servers are hierarchically linked when the server doesn’t have the information the client requested.

> 服务器还负责填充报文的另外三个部分：应答（Answer）、权威（Authority）和附加（Additional）。这三个部分共享相同的基本格式，每个部分都携带一条或多条采用通用记录格式的资源记录（RR）。每个部分中的记录数量由报文头部中的计数字段指示。各部分的区别仅在于它们所携带的记录类型。应答记录与所提的问题直接相关，而权威记录携带用于标识其他域名服务器的 RR。因此，当服务器没有客户端所请求的信息时，权威记录就是将域名服务器按层次结构链接起来的手段。

The Additional section exists for the specific purpose of improving DNS efficiency. There are cases where a server supplies an answer to a query that it has reason to believe will lead to a subsequent question that the server can also answer. For example, suppose a server provides the name of another name server in the Authority section (an NS RR). The client may not have the address for that server, which would mean it must perform an extra name resolution to contact the referenced server. If the server providing the NS record already knows the IP address for this name server, it can include it in the Additional section. The same goes for a server providing an MX record as I explained in the discussion of DNS mail support in the previous chapter.

> 附加（Additional）部分专门用于提高 DNS 的效率。在某些情况下，服务器在返回查询结果时，有理由相信客户端接下来会提出另一个该服务器同样能够回答的问题。例如，假设服务器在权威部分提供了另一台域名服务器的名称（一条 NS RR）。客户端可能没有该服务器的地址，这意味着它必须执行一次额外的名称解析才能联系到所引用的服务器。如果提供 NS 记录的服务器已经知道该域名服务器的 IP 地址，就可以将其包含在附加部分中。正如我在上一章讨论 DNS 邮件支持时所解释的，服务器提供 MX 记录时也是如此。

> **[Key Concept / 核心概念]** DNS uses a general message format for all messages. It consists of a fixed 12-byte header, a Question section that contains a query, and then three additional sections that can carry RRs of different types. The Answer section usually contains records that directly answer the question of the message; the Authority section holds the names of name servers being sent back to the client; and the Additional section holds extra information that may be of value to the client, such as the IP address of a name server mentioned in the Authority section.
>
> DNS 对所有报文都使用同一种通用报文格式。它由固定的 12 字节头部、包含查询的问题（Question）部分，以及随后可携带不同类型资源记录（RR）的三个附加部分组成。应答（Answer）部分通常包含直接回答报文问题的记录；权威（Authority）部分保存返回给客户端的域名服务器名称；附加（Additional）部分则保存对客户端可能有价值的额外信息，例如权威部分中提到的域名服务器的 IP 地址。

Another optimization by DNS is a special compression technique used to reduce the size of DNS messages. This is explained in the “DNS Name Notation and Message Compression” section later in this chapter.

> DNS 的另一项优化是用于减小 DNS 报文体积的特殊压缩技术。这一点将在本章后面的“DNS 名称表示法与报文压缩”一节中进行解释。

Note that the special Notify and Update messages use a different format than the regular DNS query/response messages. These special messages (whose use is described in the section about DNS server enhancements in Chapter 55) are based on the regular format but with the meanings of certain fields changed. You can find these field formats in RFC 1996 and RFC 2136, respectively.

> 请注意，特殊的通知（Notify）和更新（Update）报文所使用的格式与常规 DNS 查询/响应报文不同。这些特殊报文（其用途在第 55 章关于 DNS 服务器增强功能的章节中有所描述）基于常规格式，但某些字段的含义有所不同。你可以在 RFC 1996 和 RFC 2136 中分别找到它们的字段格式。

The client/server information exchange in DNS is facilitated using query/response messaging. Both queries and responses have the same general format, containing up to five individual sections carrying information. Of these, two are usually found in both queries and responses: the Header section and the Question section. We will look at these two sections first, and then examine the RR formats used by servers for the other three message sections.

> DNS 中的客户端/服务器信息交换是通过查询/响应报文来实现的。查询和响应具有相同的通用格式，最多包含五个独立的承载信息的部分。其中，通常在查询和响应中都会出现的是两个部分：头部（Header）部分和问题（Question）部分。我们将先查看这两个部分，然后再研究服务器用于其余三个报文部分的 RR 格式。

## DNS Message Header Format / DNS 报文头部格式

The header is the most important part of any message, since it is where critical control fields are carried. In DNS messages, the Header section carries several key control flags, and it also indicates which of the other sections are used in the message. Examining the Header section can help you understand several of the nuances of how messaging works in DNS.

> 头部是任何报文中最重要的部分，因为它是承载关键控制字段的地方。在 DNS 报文中，头部部分携带了若干关键控制标志，同时也指明了报文中使用了哪些其他部分。研究头部部分可以帮助你理解 DNS 报文交互运行机制中的许多细微差别。

The format of the Header section used in all DNS messages is illustrated in Figure 57-2 and described in detail in Tables 57-2, 57-3, and 57-4. Where fields are used differently by the client and server in an exchange, I have mentioned in Table57-2 how the use is differentiated between the two.

> 所有 DNS 报文中使用的头部部分格式如图 57-2 所示，并在表 57-2、表 57-3 和表 57-4 中进行了详细说明。对于客户端和服务器在交互中用法不同的字段，我已经在表 57-2 中指明了两者用法的区别。

Note that the current lists of valid question types, query operation codes, and response codes are maintained by the Internet Assigned Numbers Authority (IANA) as one of its many lists of Internet parameters. Response codes 0 to 5 are part of regular DNS and are defined in RFC 1035; codes 6 to 10 implement Dynamic DNS and are defined in RFC 2136.

> 请注意，当前有效的问题类型、查询操作码和响应代码列表由互联网号码分配机构（IANA）作为其众多互联网参数列表之一进行维护。响应代码 0 至 5 属于常规 DNS 的一部分，定义在 RFC 1035 中；代码 6 至 10 用于实现动态 DNS，定义在 RFC 2136 中。

![Table 57-2: DNS Message Header Format / 表 57-2：DNS 报文头部格式](images/table_57_2.png)

![Table 57-3: Header OpCode Values / 表 57-3：头部 OpCode 值](images/table_57_3.png)

![Table 57-3: Header OpCode Values (continued) / 表 57-3：头部 OpCode 值（续）](images/table_57_3_cont.png)

![Table 57-4: Header RCode Values / 表 57-4：头部 RCode 值](images/table_57_4.png)

![Figure 57-2: DNS message header format / 图 57-2：DNS 报文头部格式](images/fig_57_2.png)

## DNS Question Section Format / DNS 问题部分格式

DNS queries always contain at least one entry in the Question section that specifies what the client in the exchange is trying to find out. These entries are copied to the response message unchanged, for reference on the part of the client if needed. The format used for each entry in the Question section of a DNS message described in detail in Tables 57-5 and 57-6, and illustrated in Figure 57-3.

> DNS 查询总是在问题（Question）部分至少包含一个条目，用于指明交互中的客户端试图查询什么内容。这些条目会原封不动地复制到响应报文中，以便客户端在需要时参考。DNS 报文问题部分中每个条目的格式在表 57-5 和表 57-6 中有详细说明，并在图 57-3 中进行了图示。

![Table 57-5: DNS Message Question Section Format / 表 57-5：DNS 报文问题部分格式](images/table_57_5.png)

![Table 57-6: Question Section QType Values / 表 57-6：问题部分 QType 值](images/table_57_6.png)

![Figure 57-3: DNS message Question section format / 图 57-3：DNS 报文问题部分格式](images/fig_57_3.png)

## DNS Message Resource Record Field Formats / DNS 报文资源记录字段格式

As you’ve learned in this and the previous chapter, the exchange of information in DNS consists of a series of client/server transactions. Clients send requests, or queries, to servers, and the servers send back responses. DNS servers are database servers, and they store DNS name database information in the form of RRs. The questions asked by clients are requests for information from a DNS server’s database, and they are answered by the DNS server looking up the requested RRs and putting them into the DNS response message.

> 正如你在本章和上一章中所学到的，DNS 中的信息交换由一系列客户端/服务器事务组成。客户端向服务器发送请求（即查询），服务器则返回响应。DNS 服务器是数据库服务器，它们以资源记录（RR）的形式存储 DNS 名称数据库信息。客户端提出的问题是对 DNS 服务器数据库中信息的请求，DNS 服务器通过查找所请求的 RR 并将其放入 DNS 响应报文来回答这些问题。

The Answer, Authority, and Additional sections of the overall DNS message format are the places where servers put DNS RRs to be sent back to a client. Each section consists of zero or more records, and in theory, any record can be placed in any section. The sections differ only in the semantics (meaning) that the client draws from a record being in one section rather than in another section.

> DNS 通用报文格式中的应答（Answer）、权威（Authority）和附加（Additional）部分，是服务器放置要发回给客户端的 DNS 资源记录的地方。每个部分由零条或多条记录组成，从理论上讲，任何记录都可以放在任何部分中。各部分的区别仅在于客户端对某条记录位于此部分而非彼部分所赋予的语义（含义）。

RRs have two representations: binary and text. The text format is used for master files edited by humans and is discussed in the “DNS Master File Format” section later in this chapter. The binary representation consists of regular numeric and text fields, just like the other fields in the DNS message format.

> RR 有两种表示形式：二进制和文本。文本格式用于供人类编辑的主文件，这将在本章后面的“DNS 主文件格式”一节中讨论。二进制表示形式由常规的数字和文本字段组成，与 DNS 报文格式中的其他字段一样。

### DNS Common RR Format / DNS 通用 RR 格式

There are certain types of information that are common to all RRs and other types that are unique to each type of record. To handle this, all RRs are represented using a common field format, which contains a single RData field that varies by record type. The common RR format is described in Table 57-7 and illustrated in Figure 57-4.

> 某些类型的信息是所有 RR 共有的，而另一些则是每种记录类型所特有的。为了处理这种情况，所有 RR 都使用一种通用字段格式来表示，其中包含一个随记录类型而变化的单一 RData 字段。通用 RR 格式在表 57-7 中描述，并在图 57-4 中进行了图示。

![Table 57-7: DNS Common Resource Record Format / 表 57-7：DNS 通用资源记录格式](images/table_57_7.png)

### RData Field Formats for Common RRs / 常见 RR 的 RData 字段格式

The RData field consists of one or more subfields that carry the actual payload for the RR. The following sections present the most common RR types. For each, I have indicated the RR text code, name, and type value; provided a brief summary of the RR’s use; and shown the structure of the RData field in a table.

> RData 字段由一个或多个子字段组成，用于承载 RR 的实际有效载荷。以下各节介绍最常见的 RR 类型。对于每一种类型，我都标明了 RR 的文本代码、名称和类型值；简要概述了该 RR 的用途；并在表格中展示了 RData 字段的结构。

![Figure 57-4: DNS common RR format / 图 57-4：DNS 通用 RR 格式](images/fig_57_4.png)

### A (Address) RR (Type Value 1) / A（地址）RR（类型值 1）

A (Address) is the primary RR type in DNS. It contains a 32-bit IP address associated with a domain name, as shown in Table 57-8.

> A（地址）是 DNS 中最主要的 RR 类型。它包含一个与域名相关联的 32 位 IP 地址，如表 57-8 所示。

![Table 57-8: DNS Address RR Data Format / 表 57-8：DNS 地址 RR 数据格式](images/table_57_8.png)

### NS (Name Server) RR (Type Value 2) / NS（域名服务器）RR（类型值 2）

The NSDName data field carries the domain name of a name server, as shown in Table 57-9.

> NSDName 数据字段承载一台域名服务器的域名，如表 57-9 所示。

![Table 57-9: DNS Name Server RR Data Format / 表 57-9：DNS 域名服务器 RR 数据格式](images/table_57_9.png)

### CName (Canonical Name) RR (Type Value 5) / CName（规范名称）RR（类型值 5）

The CName data field contains the real name of a named object that has been referenced using an alias, as shown in Table 57-10.

> CName 数据字段包含通过别名引用的命名对象的真实名称，如表 57-10 所示。

![Table 57-10: DNS Canonical Name RR Data Format / 表 57-10：DNS 规范名称 RR 数据格式](images/table_57_10.png)

### SOA (Start Of Authority) RR (Type Value 6) / SOA（起始授权机构）RR（类型值 6）

The SOA record marks the start of a DNS zone and contains key information about how it is to be managed and used. The SOA record is the most complex of the DNS RR types. Its format is explained in Table 57-11 and illustrated in Figure 57-5. See the discussion of zone transfers in Chapter 55 for information about how the fields in this RR are used.

> SOA 记录标志着一个 DNS 区域的开始，并包含有关如何管理和使用该区域的关键信息。SOA 记录是所有 DNS RR 类型中最复杂的一种。其格式在表 57-11 中说明，并在图 57-5 中进行了图示。有关如何使用此 RR 中各字段的信息，请参阅第 55 章关于区域传送的讨论。

![Table 57-11: DNS Start Of Authority RR Data Format / 表 57-11：DNS 起始授权机构 RR 数据格式](images/table_57_11.png)

### PTR (Pointer) RR (Type Value 12) / PTR（指针）RR（类型值 12）

The PTR record carries a pointer to an RR. It’s used for reverse address lookups. It contains one data field, shown in Table 57-12.

> PTR 记录携带指向某条 RR 的指针，用于反向地址查找。它包含一个数据字段，如表 57-12 所示。

![Table 57-12: DNS Pointer RR Data Format / 表 57-12：DNS 指针 RR 数据格式](images/table_57_12.png)

![Figure 57-5: DNS Start Of Authority (SOA) RR data format / 图 57-5：DNS 起始授权机构（SOA）资源记录数据格式](images/fig_57_5.png)

### MX (Mail Exchange) RR (Type Value 15) / MX（邮件交换）资源记录（类型值 15）

The special MX record contains information about the mail server(s) to be used for sending email to the domain (see Chapter 56). Each record contains two fields, as shown in Table 57-13.

> 特殊的 MX 记录包含用于向该域发送电子邮件的邮件服务器信息（见第 56 章）。每条记录包含两个字段，如表 57-13 所示。

![Table 57-13: DNS Mail Exchange RR Data Format](images/table_57_13.png)

### TXT (Text) RR (Type Value 16) / TXT（文本）资源记录（类型值 16）

The TXT record contains additional descriptive information about the named object, as shown in Table 57-14.

> TXT 记录包含有关被命名对象的附加描述性信息，如表 57-14 所示。

![Table 57-14: DNS Text RR Data Format](images/table_57_14.png)

## DNS Name Notation and Message Compression / DNS 名称表示法与报文压缩

Obviously, the entire DNS protocol is oriented around dealing with names for domains, subdomains, and objects. As you’ve seen in the preceding topics, there are many fields in DNS messages and RRs that carry the names of objects, name servers, and so forth. DNS uses a special notation for encoding names in RRs and fields, a variation of this notation for email addresses, and a special compression method that reduces the size of messages for efficiency.

> 显然，整个 DNS 协议都是围绕处理域、子域和对象的名称而设计的。正如你在前面主题中看到的，DNS 报文和资源记录（RR）中有许多字段用于携带对象、域名服务器等的名称。DNS 使用一种特殊的表示法来在资源记录和字段中编码名称，使用该表示法的一种变体来编码电子邮件地址，并使用一种特殊的压缩方法来减小报文大小以提高效率。

### Standard DNS Name Notation / 标准 DNS 名称表示法

In Chapter 53, you learned how DNS names are constructed. Each node in the name hierarchy has a label associated with it. The fully qualified domain name (FQDN) for a particular device consists of the sequence of labels that starts from the root of the tree and progresses down to that device. The labels at each level in the hierarchy are listed in sequence, starting with the highest level, from right to left, separated by dots. This results in the domain names we are used to working with, such as `www.xyzindustries.com`.

> 在第 53 章中，你已经了解了 DNS 名称是如何构建的。名称层次结构中的每个节点都关联着一个标签（label）。特定设备的完全限定域名（FQDN）由从树根开始向下延伸至该设备的一系列标签组成。层次结构中每一级的标签按从最高级开始的顺序、从右向左依次列出，并以点号分隔。这就形成了我们习惯使用的域名，例如 `www.xyzindustries.com`。

It would be possible to encode these names into RRs or other DNS message fields directly: Put the letter `w` into each of the first three bytes of the name, then put a dot (`.`) into the fourth byte, an `x` into the fifth byte, and so on. The disadvantage of this is that as a computer was reading the name, it wouldn’t be able to tell when each name was finished. We would need to include a length field for each name.

> 其实也可以将这些名称直接编码到 RR 或其他 DNS 报文字段中：在名称的前三个字节中各放入一个字母 `w`，第四个字节放入点号（`.`），第五个字节放入 `x`，依此类推。但这样做的缺点是，当计算机读取名称时，无法判断每个名称在何时结束，因此我们需要为每个名称额外包含一个长度字段。

Instead, DNS uses a special notation for DNS names. Each label is encoded, one after the next, in the name field. Before each label, a single byte is used that holds a binary number indicating the number of characters in the label. Then the label’s characters are encoded, one per byte. The end of the name is indicated by a null label, representing the root; this has a length of zero, so each name ends with just a 0 character, indicating this zero-length root label.

> 相反，DNS 对 DNS 名称采用了一种特殊的表示法。在名称字段中，各个标签一个接一个地进行编码。每个标签之前使用一个单字节，其中存放一个二进制数，用来表示该标签中的字符数。然后对标签的字符进行编码，每个字符占一个字节。名称的结尾由表示根的空标签来指示；它的长度为零，因此每个名称都以一个 `0` 字节结尾，表示这个零长度的根标签。

Note that the dots between the labels aren’t necessary, since the length numbers delineate the labels. The computer reading the name also knows how many bytes are in each label as it reads the name, so it can easily allocate space for the label as it reads it from the name.

> 请注意，标签之间的点号是不必要的，因为长度数值已经分隔了各个标签。读取名称的计算机在读取时也能立刻知道每个标签包含多少个字节，从而可以轻松地为该标签分配存储空间。

For example, `www.xyzindustries.com` would be encoded as follows:

> 例如，`www.xyzindustries.com` 将被编码如下：

```
[3] w w w [13] x y z i n d u s t r i e s [3] c o m [0]
```

I have shown the label lengths in square brackets to distinguish them. Remember that these label lengths are binary encoded numbers, so a single byte can hold a value from 0 to 255; that `[13]` is one byte, not two, as you can see in Figure 57-6. Labels are actually limited to a maximum of 63 characters, and you’ll see shortly why this is significant.

> 我用方括号标出了标签长度以示区分。请记住，这些标签长度是二进制编码的数字，因此单个字节可以容纳 0 到 255 之间的值；正如你在图 57-6 中看到的，`[13]` 只占一个字节，而不是两个字节。标签实际上被限制为最多 63 个字符，你很快就会明白这一点为何如此重要。

![Figure 57-6: DNS standard name notation / 图 57-6：DNS 标准名称表示法](images/fig_57_6.png)

In DNS, every named object or other name is represented by a sequence of label lengths and then labels, with each label length taking one byte and each label taking one byte per character. This example shows the encoding of the name `www.xyzindustries.com`.

> 在 DNS 中，每个被命名对象或其他名称都由一系列“标签长度+标签”组成，每个标签长度占一个字节，标签中每个字符占一个字节。本例展示了名称 `www.xyzindustries.com` 的编码方式。

### DNS Electronic Mail Address Notation / DNS 电子邮件地址表示法

Email addresses are used in certain DNS resource records, such as the RName field in the SOA RR. Email addresses take the form `<name>@<domain-name>`. DNS encodes these in exactly the same way as regular DNS domains, simply treating the `@` like another dot. So, `johnny@somewhere.org` would be treated as `johnny.somewhere.org` and encoded as follows:

> 某些 DNS 资源记录中会使用电子邮件地址，例如 SOA RR 中的 RName 字段。电子邮件地址采用 `<name>@<domain-name>` 的形式。DNS 以与常规 DNS 域名完全相同的方式对它们进行编码，只需把 `@` 当作另一个点号即可。因此，`johnny@somewhere.org` 会被视为 `johnny.somewhere.org`，并编码如下：

```
[6] j o h n n y [9] s o m e w h e r e [3] o r g [0]
```

Note that there is no specific indication that this is an email address. The name is interpreted as an email address instead of a device name based on context.

> 请注意，编码中没有任何专门的标识表明这是一个电子邮件地址。该名称是根据上下文被解释为电子邮件地址而不是设备名称的。

### DNS Message Compression / DNS 报文压缩

A single DNS message may contain many domain names. Now, consider that when a particular name server sends a response containing multiple domain names, they are all usually in the same zone or are related to the zone. Most of these names will have common elements to their names.

> 单个 DNS 报文可能包含许多域名。现在设想一下，当某台域名服务器发送包含多个域名的响应时，这些域名通常都在同一个区域（zone）内，或者与该区域相关。其中大多数名称都会有共同的组成部分。

Consider our previous mail example of a client asking for an MX record for `xyzindustries.com`. The response to this client will contain, among other things, these two records:

> 考虑我们之前的邮件示例：客户端请求 `xyzindustries.com` 的 MX 记录。返回给该客户端的响应除了其他内容外，还将包含以下两条记录：

- **MX Record** An MX record that has `xyzindustries.com` in the Name field of the record and `mail.xyzindustries.com` in the RData field.
  > **MX 记录**：一条 MX 记录，其 Name 字段中为 `xyzindustries.com`，RData 字段中为 `mail.xyzindustries.com`。
- **A Record** Assuming the name server knows the IP address of `mail.xyzindustries.com`, the Additional section will contain an A record that has `mail.xyzindustries.com` in the Name field and its address in the RData field.
  > **A 记录**：假设该域名服务器知道 `mail.xyzindustries.com` 的 IP 地址，那么 Additional（附加）部分将包含一条 A 记录，其 Name 字段中为 `mail.xyzindustries.com`，RData 字段中为其 IP 地址。

This is just one small example of name duplication. It can be much more extreme with other types of DNS messages, with certain string patterns being repeated many times. Normally, this would require that each name be spelled out fully using the encoding method described here. But this would be wasteful, since a large portion of these names is common. To cut down on this duplication, a special technique called *message compression* is used.

> 这只是名称重复的一个小例子。在其他类型的 DNS 报文中，这种情况可能会更加严重，某些字符串模式会被重复很多次。通常情况下，这就要求每个名称都使用这里介绍的编码方法完整拼写出来。但这会造成浪费，因为这些名称中有很大一部分是相同的。为了减少这种重复，DNS 使用了一种称为**报文压缩**（message compression）的特殊技术。

#### Using Message Compression to Avoid Duplication of a Full Name / 使用报文压缩避免完整名称重复

Using message compression, instead of a DNS name encoded using the combination of labels and label lengths, a two-byte subfield represents a pointer to another location in the message where the name can be found. The first two bits of this subfield are set to 1 (the value `11` in binary), and the remaining 14 bits contain an offset that specifies where in the message the name can be found, counting the first byte of the message (the first byte of the ID field) as 0.

> 使用报文压缩时，不再使用标签与标签长度的组合来编码 DNS 名称，而是使用一个两字节的子字段来表示一个指针，指向报文中可以找到该名称的另一个位置。该子字段的前两位被置为 1（二进制值 `11`），其余 14 位包含一个偏移量，指定可以在报文中找到该名称的位置（从报文的第一个字节，即 ID 字段的第一个字节开始，计为 0）。

Let’s go back to our example. Suppose that in the DNS message, the RData field of the MX record, containing `mail.xyzindustries.com`, begins at byte 47. In this first instance, we would find the name encoded in full as follows:

> 让我们回到刚才的例子。假设在 DNS 报文中，MX 记录中包含 `mail.xyzindustries.com` 的 RData 字段从第 47 字节开始。在这个首次出现的位置，我们会看到该名称按如下方式完整编码：

```
[4] m a i l [13] x y z i n d u s t r i e s [3] c o m [0]
```

However, in the second instance, where `mail.xyzindustries.com` shows up in the Name field of the A record, we would instead put two 1 bits, followed by the number 47 encoded in binary. So, this would be the 16-bit binary pattern `11000000 00101111`, or two numeric byte values `192` and `47`. This second instance now takes 2 bytes instead of duplicating the 24 bytes needed for the first instance of the name.

> 然而，在第二次出现的位置——即 `mail.xyzindustries.com` 出现在 A 记录的 Name 字段中时——我们将改为填入两个 1 位，后跟以二进制编码的数字 47。因此，这将是 16 位二进制模式 `11000000 00101111`，或者说两个字节数值 `192` 和 `47`。这样，第二次出现现在只需占用 2 个字节，而不必重复首次编码该名称所需的 24 个字节。

How does a device reading a Name field differentiate a pointer from a real name? This is the reason that `11` is used at the start of the field. Doing this guarantees that the first byte of the pointer will always have a value of 192 or larger. Since labels are restricted to a length of 63 or less, when the host reads the first byte of a name, if it sees a value of 63 or less in a byte, it knows this is a real name; a value of 192 or more means it is a pointer.

> 读取 Name 字段的设备如何区分指针和真实名称呢？这正是字段开头使用 `11` 的原因。这样做可以保证指针的第一个字节的值始终大于或等于 192。由于标签长度被限制在 63 或以下，当主机读取名称的第一个字节时，如果看到的值小于或等于 63，就知道这是一个真实名称；如果值大于或等于 192，则表示它是一个指针。

#### Using Message Compression to Avoid Duplication of Part of a Name / 使用报文压缩避免部分名称重复

The previous example shows how pointers can be used to eliminate duplication of a whole name: The name `mail.xyzindustries.com` was used in two places, and a pointer was used instead of the second. Pointers are even more powerful than this, however. They can also be used to point to only part of a real name or can be combined with additional labels to provide a compressed representation of a name related to another name in a RR. This provides even greater space savings.

> 上面的例子展示了如何使用指针消除整个名称的重复：名称 `mail.xyzindustries.com` 在两个地方使用，第二次便改用指针表示。然而，指针的功能比这还要强大。它们还可以只指向真实名称的一部分，或者与额外的标签组合使用，为与某个 RR 中另一名称相关的名称提供压缩表示。这可以带来更大的空间节省。

In the previous example, this means that even the first instance of `mail.xyzindustries.com` can be compressed. Recall that the MX record will have `xyzindustries.com` in the Name field and `mail.xyzindustries.com` in the RData field. If the Name field of that record starts at byte 19, then we can encode the RData field as follows:

> 在前面的例子中，这意味着即使是第一次出现的 `mail.xyzindustries.com` 也可以被压缩。回想一下，MX 记录的 Name 字段中有 `xyzindustries.com`，RData 字段中有 `mail.xyzindustries.com`。如果该记录的 Name 字段从第 19 字节开始，那么我们可以将 RData 字段编码如下：

```
[4] m a i l [pointer-to-byte-19]
```

The device reading the record will get “mail” for the first label and then read “xyzindustries.com” from the Name field to get the complete name, `mail.xyzindustries.com`.

> 读取该记录的设备会先获得第一个标签 “mail”，然后从 Name 字段读取 “xyzindustries.com”，从而得到完整名称 `mail.xyzindustries.com`。

Similarly, suppose we had a record in this same message that contained a reference to the parent domain for `xyzindustries.com`, which is “com.” This could simply be encoded as follows:

> 类似地，假设在同一报文中还有一条记录引用了 `xyzindustries.com` 的父域，即 “com.”。那么它可以简单地编码如下：

```
[pointer-to-byte-33]
```

The reason is that byte 33 is where we find the `[3] c o m [0]` part of the Name field containing `[13] x y z i n d u s t r i e s [3] c o m [0]`.

> 原因在于，第 33 字节正是包含 `[13] x y z i n d u s t r i e s [3] c o m [0]` 的 Name 字段中 `[3] c o m [0]` 部分的起始位置。

## DNS Master File Format / DNS 主文件格式

DNS servers answer queries from clients by sending reply messages containing RRs. You have already seen in this chapter the binary message formats used to encode these RRs. These message formats are great for transmitted messages, because they are compact and efficient. Computers have no problem reading fields very quickly and knowing how to interpret a particular string of ones and zeros.

> DNS 服务器通过发送包含 RR 的回复报文来响应客户端的查询。在本章中，你已经看到了用于编码这些 RR 的二进制报文格式。这些报文格式非常适合在网络上传输，因为它们紧凑且高效。计算机可以非常迅速地读取各字段，并知道如何解释特定的 0 和 1 序列。

Humans, on the other hand, don’t deal well with cryptic codes in binary. Before an RR can be provided by a server, it is necessary for a human administrator to tell the server what those records are and what information they contain. To make this job easier, DNS includes a special text representation for zones and RRs. Administrators edit special *master files* that describe the zone and the records it contains. These files are then read into memory by the server’s DNS software and converted into binary form for responding to client requests. This is described in more detail in Chapter 56.

> 另一方面，人类并不擅长处理晦涩难懂的二进制代码。在服务器能够提供 RR 之前，需要由人工管理员告诉服务器有哪些记录以及它们包含什么信息。为了简化这项工作，DNS 为区域和 RR 设计了一种特殊的文本表示法。管理员通过编辑特殊的**主文件**（master file）来描述区域及其包含的记录。随后，服务器的 DNS 软件将这些文件读入内存，并转换为二进制形式，以便响应客户端请求。第 56 章对此有更详细的介绍。

Each master file consists of a simple, flat text file that can be created with any sort of text editor. Each file contains a number of lines expressed using a simple set of syntax rules that describe a zone and the records within it. The basic syntactic rules for DNS master files are specified in RFC 1035, Section 5.1. Certain DNS implementations use their own variations on the syntax in the standard, though they are all pretty similar.

> 每个主文件都是一个简单的纯文本文件，可以用任何文本编辑器创建。文件包含若干行，使用一套简单的语法规则来描述一个区域及其中的记录。DNS 主文件的基本语法规则在 RFC 1035 第 5.1 节中规定。某些 DNS 实现会在标准语法的基础上使用自己的变体，不过它们大同小异。

### DNS Common Master File Record Format / DNS 通用主文件记录格式

Just as all RRs are stored internally using a common field format, they also use a common master file format. Each record normally appears on a separate line of the file. This format is as follows, with optional fields shown in square brackets:

> 正如所有 RR 在内部都使用统一的字段格式存储一样，它们在主文件中也使用统一的格式。每条记录通常独占文件中的一行。其格式如下（方括号中显示的是可选字段）：

```
<domain-name> [<ttl>] <class> <type> <rdata>
```

The fields are as follows:

> 各字段含义如下：

- `<domain-name>` A DNS domain name, which may be either an FQDN or a partially qualified name (PQDN).
  > `<domain-name>`：DNS 域名，可以是完全限定域名（FQDN）或部分限定域名（PQDN）。
- `<ttl>` A TTL value, in seconds, for the record. If omitted, the default TTL value for the zone is used. In fact, most RRs do not have a specified TTL and just use the default provided by the SOA record.
  > `<ttl>`：记录的生存时间（TTL）值，单位为秒。如果省略，则使用该区域的默认 TTL 值。事实上，大多数 RR 都不指定 TTL，而是直接使用 SOA 记录提供的默认值。
- `<class>` The RR class. For modern DNS, this field is optional, and it defaults to `IN`, for Internet.
  > `<class>`：RR 类别。对于现代 DNS，此字段是可选的，默认为 `IN`（代表 Internet）。
- `<type>` The RR type, specified using a text code such as `A` or `NS`, not the numeric code.
  > `<type>`：RR 类型，使用文本代码（如 `A` 或 `NS`）而非数字代码指定。
- `<rdata>` RR data, which is a set of space-separated entries that depends on the record type.
  > `<rdata>`：RR 数据，是一组以空格分隔的条目，具体内容取决于记录类型。

The `<rdata>` can be either a single piece of information or a set of entries, depending on the record type. In the case of longer record types, especially the SOA record, multiple entry `<rdata>` fields are spread over several lines and enclosed in parentheses; the parentheses make all the entries act as if they were on a single line. Note that if the `<ttl>` field is present, the order of it and the `<class>` field may be switched without any problems, because one is a number and the other text (`IN`).

> `<rdata>` 可以是单条信息，也可以是一组条目，具体取决于记录类型。对于较长的记录类型（尤其是 SOA 记录），包含多个条目的 `<rdata>` 字段可以跨多行书写并用圆括号括起来；圆括号使所有条目被视为在同一行上。请注意，如果存在 `<ttl>` 字段，它与 `<class>` 字段的顺序可以互换而不会产生任何问题，因为一个是数字，另一个是文本（`IN`）。

### Use and Interpretation of Partially Qualified Domain Names (PQDNs) / 部分限定域名（PQDN）的使用与解释

Domain names may be mixed between FQDNs and PQDNs (described in Chapter 53). PQDNs are used to make master files faster to create and more readable, by cutting down on the common parts of names. They are sort of the human equivalent of DNS message compression. An FQDN is shown as a full domain name ending in a dot (`.`) to represent the DNS name tree root. A PQDN is given as just a partial name with no root, and is interpreted as an FQDN by the software reading the master file. (See the description of the `$ORIGIN` directive in the next section for more information.)

> 域名可以混合使用 FQDN 和 PQDN（详见第 53 章）。PQDN 通过减少名称中的重复公共部分，使主文件创建起来更快且更易读。它们在某种程度上相当于面向人类的 DNS 报文压缩。FQDN 表示为以点号（`.`）结尾的完整域名，点号代表 DNS 名称树的根。PQDN 只给出不含根的部分名称，由读取主文件的软件将其解释为 FQDN。（更多信息请参见下一节中关于 `$ORIGIN` 指令的说明。）

It is important to remember the trailing dot to mark FQDNs. If the origin is `xyzindustries.com` and in its zone file the name `bigisp.net` appears, the server will read this as `bigisp.net.xyzindustries.com`—probably not what you want. Also, email addresses, such as the `<r-name>` field in the SOA record, have the `@` of the email address converted to a dot, following the standard DNS convention.

> 务必记住用末尾的点号来标记 FQDN。如果起始域（origin）是 `xyzindustries.com`，而在其区域文件中出现了 `bigisp.net`，服务器会将其读取为 `bigisp.net.xyzindustries.com`——这通常不是你想要的结果。此外，电子邮件地址（例如 SOA 记录中的 `<r-name>` 字段）按照标准 DNS 约定，会将其中的 `@` 转换为点号。

### Master File Directives / 主文件指令

In addition to RRs, most master file implementations also support the use of directives. These are commands that specify certain important pieces of information to guide how the master file is to be interpreted. The following are three of the most common directives:

> 除 RR 外，大多数主文件实现还支持使用指令（directive）。这些命令指定了某些重要信息，用于指导如何解释主文件。以下是三种最常见的指令：

- `$ORIGIN` Specifies the domain name that is appended to unqualified specifications. This is the base used to convert PQDNs to FQDNs. For example, if the origin is `xyzindustries.com.`, then a PQDN such as “sales” will be interpreted as `sales.xyzindustries.com.` Once defined, the origin can be referenced by just using `@` in place of a name, as you will see in the example of a sample master file shown at the end of this section.
  > `$ORIGIN`：指定附加到非限定名称后面的域名。这是将 PQDN 转换为 FQDN 所使用的基准域。例如，如果起始域是 `xyzindustries.com.`，那么像 “sales” 这样的 PQDN 将被解释为 `sales.xyzindustries.com.`。一旦定义，只需在名称位置使用 `@` 即可引用起始域，正如你在本节末尾的主文件示例中所看到的那样。
- `$TTL` Specifies the default TTL value to be used for any RRs that do not specify a TTL value in the record itself. (This value was formerly specified by the Minimum field in the SOA record.)
  > `$TTL`：指定用于任何未在记录本身中指定 TTL 值的 RR 的默认 TTL 值。（该值以前由 SOA 记录中的 Minimum 字段指定。）
- `$INCLUDE` Allows one master file to include the contents of another. This is sometimes used to save the duplication of certain entries that are common between zones.
  > `$INCLUDE`：允许一个主文件包含另一个主文件的内容。这有时用于避免在多个区域之间重复书写相同的条目。

### Syntax Rules for Master Files / 主文件语法规则

There are a few other syntax rules for DNS master files, some of which are intended to save time or energy on the part of administrators:

> DNS 主文件还有其他几条语法规则，其中一些是为了节省管理员的时间和精力：

- **Multiple-Record Shorthand** If multiple consecutive records pertain to the same domain, the `<domain-name>` is specified for the first one and can be then be left blank for the subsequent ones. The server will assume that any RRs without a `<domain-name>` indicated apply to the last `<domain-name>` it saw.
  > **多记录简写**：如果连续多条记录都属于同一个域，则只需在第一条记录中指定 `<domain-name>`，后续记录可以留空。服务器会假定任何未指明 `<domain-name>` 的 RR 都适用于它最近看到的那个 `<domain-name>`。
- **Comments** A semicolon (`;`) marks a comment. Any text from the semicolon until the end of the line is ignored.
  > **注释**：分号（`;`）标记注释。从分号开始到行尾的任何文本都会被忽略。
- **Escape Character** A backslash (`\`) is used to “escape” the special meaning of a character. For example, a double-quotation (quote) mark (`"`) is used to delimit text strings; a literal double-quote character is indicated by a backslash–double-quote combination (`\"`).
  > **转义字符**：反斜杠（`\`）用于“转义”字符的特殊含义。例如，双引号（`"`）用于分隔文本字符串；如果要表示字面意义上的双引号字符，则使用反斜杠加双引号的组合（`\"`）。
- **White Space** Tabs and spaces are used as delimiters and blank lines are ignored. For readability, most smart administrators indent using tabs to clarify which records belong with which names, and group records using blank lines and comments.
  > **空白字符**：制表符和空格用作分隔符，空行会被忽略。为了提高可读性，大多数精明的管理员都会使用制表符缩进以明确哪些记录属于哪些名称，并使用空行和注释对记录进行分组。
- **Case** Like DNS domain names, master file entries are case-insensitive.
  > **大小写**：与 DNS 域名一样，主文件条目不区分大小写。

### Specific RR Syntax and Examples / 特定 RR 的语法与示例

The following sections show the specific formats and examples for each of the common RR types. The fields are basically the same as the ones explained in the DNS binary record formats. The examples include explanatory comments using the DNS comment format. Assume that these examples are for the zone `googleplex.edu`.

> 以下各节展示了每种常见 RR 类型的具体格式和示例。各字段与前面 DNS 二进制记录格式中解释的基本相同。示例中使用 DNS 注释格式包含了说明性注释。假设这些示例适用于 `googleplex.edu` 区域。

#### A (Address) RR / A（地址）资源记录

The format for an A record is as follows:

> A 记录的格式如下：

```
<domain-name> [<ttl>] IN A <ip-address>
```

Here is an example:

> 示例如下：

```
admin1.googleplex.edu  IN  A  204.13.100.3   ; An FQDN
admin2                 IN  A  204.13.100.44  ; A PQDN equivalent to
                                             ; admin2.googleplex.edu
```

#### NS (Name Server) RR / NS（域名服务器）资源记录

The format for an NS record is as follows:

> NS 记录的格式如下：

```
<domain-name> [<ttl>] IN NS <name-server-name>
```

Here is an example:

> 示例如下：

```
googleplex.edu.  IN  NS  custns.bigisp.net  ; Secondary NS
```

#### CName (Canonical Name) RR / CName（规范名称）资源记录

The format for a CName record is as follows:

> CName 记录的格式如下：

```
<domain-name> [<ttl>] IN CNAME <canonical-name>
```

Here is an example:

> 示例如下：

```
www  IN  CNAME  bigserver  ; www.googleplex.edu is really
                           ; bigserver.googleplex.edu.
```

#### SOA (Start Of Authority) RR / SOA（起始授权机构）资源记录

The format for an SOA record is as follows:

> SOA 记录的格式如下：

```
<domain-name> [<ttl>] IN SOA <m-name> <r-name> (
    <serial-number>
    <refresh-interval>
    <retry-interval>
    <expire-interval>
    <default-ttl>)
```

Here is an example:

> 示例如下：

```
googleplex.edu.  IN  SOA  ns1.googleplex.edu  it.googleplex.edu (
    42      ; Version 42 of the zone.
    21600   ; Refresh every 6 hours.
    3600    ; Retry every hour.
    604800  ; Expire after one week.
    86400)  ; Negative Cache TTL is one day.
```

#### PTR (Pointer) RR / PTR（指针）资源记录

The format for a PTR record is as follows:

> PTR 记录的格式如下：

```
<reverse-domain-name> [<ttl>] IN PTR <domain-name>
```

Here is an example:

> 示例如下：

```
3.100.13.204.IN-ADDR.ARPA.  IN  PTR  admin1.googleplex.edu.
```

Note that the PTR record would actually be in the `IN-ADDR.ARPA` domain.

> 请注意，PTR 记录实际上位于 `IN-ADDR.ARPA` 域中。

#### MX (Mail Exchange) RR / MX（邮件交换）资源记录

The format of an MX record is as follows:

> MX 记录的格式如下：

```
<domain-name> [<ttl>] IN MX <preference-value> <exchange-name>
```

Here is an example:

> 示例如下：

```
googleplex.edu.  IN  MX  10  mainmail.googleplex.edu.
                 IN  MX  20  backupmail.googleplex.edu
```

#### TXT (Text) RR / TXT（文本）资源记录

The format of a TXT record is as follows:

> TXT 记录的格式如下：

```
<domain-name> [<ttl>] IN TXT <text-information>
```

Here is an example:

> 示例如下：

```
googleplex.edu.  IN  TXT  "Contact Joe at X321 for more info."
```

### Sample Master File / 主文件示例

The following is a real-world example of a DNS master file, taken from my own `pcguide.com` server (slightly modified), hosted by (and DNS information provided by) the fine folks at `pair.com`. Note the use of `@` as a shortcut to mean “this domain” (`pcguide.com`).

> 以下是一个真实的 DNS 主文件示例，取自我自己的 `pcguide.com` 服务器（略有修改），该服务器由 `pair.com` 的热心团队托管（并由他们提供 DNS 信息）。请注意其中使用 `@` 作为表示“当前域”（`pcguide.com`）的简写。

```
$ORIGIN pcguide.com.
@          IN  SOA    ns23.pair.com. root.pair.com. (
                      2001072300  ; Serial
                      3600        ; Refresh
                      300         ; Retry
                      604800      ; Expire
                      3600 )      ; Minimum
@          IN  NS     ns23.pair.com.
@          IN  NS     ns0.ns0.com.
localhost  IN  A      127.0.0.1
@          IN  A      209.68.14.80
           IN  MX     50  qs939.pair.com.
www        IN  CNAME  @
ftp        IN  CNAME  @
mail       IN  CNAME  @
relay      IN  CNAME  relay.pair.com.
```

## DNS Changes to Support IPv6 / 为支持 IPv6 而做的 DNS 变更

Version 4 of the Internet Protocol (IPv4) is the basis of today’s Internet and the foundation upon which the TCP/IP protocol suite is built. While IPv4 has served us well for over two decades, it has certain important drawbacks that would limit internetworks of the future if it were to continue to be used. For this reason, the next generation of IP, IP version 6 (IPv6), has been in development for many years. IPv6 will eventually replace IPv4 and take TCP/IP into the future.

> 互联网协议第 4 版（IPv4）是当今互联网的基础，也是构建 TCP/IP 协议族的基石。尽管 IPv4 在二十多年来一直为我们提供良好的服务，但它存在一些重要的缺陷，如果继续使用下去，将会限制未来的互联网络。出于这个原因，下一代 IP——IP 第 6 版（IPv6）已经开发了很多年。IPv6 最终将取代 IPv4，带领 TCP/IP 迈向未来。

The change from IPv4 to IPv6 will have effects that ripple to other TCP/IP protocols, including DNS. DNS is a higher-level protocol, so you might think that based on the principle of layering, a change to IP should not affect it. However, this is another example of how strict layering doesn’t always apply. DNS works directly with IP addresses, and one of the most significant modifications that IPv6 makes to IP is in the area of addressing, so this means that using DNS on IPv6 requires some changes to how the protocol works.

> 从 IPv4 向 IPv6 的转变会对其他 TCP/IP 协议（包括 DNS）产生连锁反应。DNS 是一个较高层的协议，因此你可能会认为，根据分层原则，IP 的变更不应该影响到它。然而，这恰恰说明了严格分层并不总是适用的另一个例子。DNS 直接与 IP 地址打交道，而 IPv6 对 IP 最重大的修改之一就是在寻址领域，因此这意味着在 IPv6 上使用 DNS 需要对该协议的工作方式进行一些调整。

### IPv6 DNS Extensions / IPv6 DNS 扩展

In fact, because DNS is so architecturally distant from IP down there at layer 3, the changes required are not extensive. RFC 1886, “IPv6 DNS Extensions,” published in December 1995, was the Internet Engineering Task Force’s (IETF’s) first formalized attempt to describe the changes needed in DNS to support IPv6. It defines three specific modifications to DNS for IPv6:

> 事实上，由于 DNS 在架构上与位于第 3 层的 IP 相距甚远，所需的变更并不算多。1995 年 12 月发布的 RFC 1886《IPv6 DNS 扩展》是互联网工程任务组（IETF）首次正式尝试描述 DNS 支持 IPv6 所需的变更。它为 IPv6 定义了对 DNS 的三项具体修改：

- **New RR Type—AAAA (IPv6 Address)** The regular DNS Address (A) RR is defined for a 32-bit IPv4 address, so a new one was created to allow a domain name to be associated with a 128-bit IPv6 address. The four As (AAAA) are a mnemonic to indicate that the IPv6 address is four times the size of the IPv4 address. The AAAA record is structured in very much the same way as the A record in both binary and master file formats; it is just much larger. The DNS RR Type value for AAAA is 28.
  > **新的 RR 类型——AAAA（IPv6 地址）**：常规 DNS 地址（A）RR 是为 32 位 IPv4 地址定义的，因此创建了一种新记录类型，以便将域名与 128 位 IPv6 地址关联起来。四个 A（AAAA）是一种助记符，表示 IPv6 地址的长度是 IPv4 地址的四倍。无论是在二进制格式还是主文件格式中，AAAA 记录的结构都与 A 记录非常相似，只是体积大得多。AAAA 的 DNS RR 类型值为 28。
- **New Reverse Resolution Hierarchy** A new hierarchical structure similar to `IN-ADDR.ARPA` is defined for IPv6 reverse lookups, but the IETF put it in a different top-level domain (TLD). The new domain is `IP6.INT` and is used in a way similar to how `IN-ADDR.ARPA` works. However, since IPv6 addresses are expressed in hexadecimal instead of dotted-decimal, `IP6.INT` has 16 subdomains 0 through F, and each of those has 16 subdomains 0 through F, and so on, 16 layers deep. Yes, this leads to a potentially frightfully large reverse resolution database!
  > **新的反向解析层次结构**：为 IPv6 反向查找定义了一种类似于 `IN-ADDR.ARPA` 的新层次结构，但 IETF 将其放在了另一个顶级域（TLD）中。新域名为 `IP6.INT`，其工作方式与 `IN-ADDR.ARPA` 类似。不过，由于 IPv6 地址用十六进制而不是点分十进制表示，`IP6.INT` 有 0 到 F 共 16 个子域，每个子域又各有 0 到 F 共 16 个子域，依此类推，共 16 层深。是的，这可能会导致一个极其庞大的反向解析数据库！
- **Changes to Query Types and Resolution Procedure** All query types that work with A records or result in A records being included in the Additional section of a reply must be changed to also handle AAAA records. Also, queries that would normally result in A records being returned in the Additional section must return the corresponding AAAA records only in the Answer section, not in the Additional section.
  > **查询类型和解析过程的变更**：所有使用 A 记录或会导致在回复的 Additional（附加）部分包含 A 记录的查询类型，都必须修改为同时支持处理 AAAA 记录。此外，通常会导致在 Additional 部分返回 A 记录的查询，必须仅在 Answer（回答）部分返回对应的 AAAA 记录，而不能在 Additional 部分返回。

> **[Key Concept / 核心概念]** Even though DNS resides far above IP in the TCP/IP protocol suite architecture, it works intimately with IP addresses. For this reason, changes are required to allow it to support the new IPv6. These changes include the definition of a new IPv6 address RR (AAAA), a new reverse resolution domain hierarchy, and certain changes to how messaging is performed.
>
> 尽管在 TCP/IP 协议族架构中 DNS 位于 IP 之上的很高层次，但它与 IP 地址的关系却非常密切。因此，必须进行相应的变更以使其支持新的 IPv6。这些变更包括定义新的 IPv6 地址 RR（AAAA）、建立新的反向解析域层次结构，以及对报文处理方式进行某些调整。

### Proposed Changes to the IPv6 DNS Extensions / 对 IPv6 DNS 扩展的拟议变更

In 2000, the IETF published RFC 2874, “DNS Extensions to Support IPv6 Address Aggregation and Renumbering.” This standard proposed a replacement for the IPv6 support introduced in RFC 1886, using a new record type, A6, instead of RFC 1886’s AAAA. The main difference between AAAA and A6 records is that the former are just whole addresses like A records, while A6 records can contain either a whole or partial address.

> 2000 年，IETF 发布了 RFC 2874《支持 IPv6 地址聚合与重新编号的 DNS 扩展》。该标准提议使用一种新的记录类型 A6 来取代 RFC 1886 中引入的 AAAA，从而替代 RFC 1886 的 IPv6 支持方案。AAAA 与 A6 记录的主要区别在于：前者与 A 记录一样只包含完整地址，而 A6 记录既可以包含完整地址，也可以包含部分地址。

The idea behind RFC 2874 was that A6 records could be set up in a manner that complements the IPv6 format for unicast addresses (see Chapter 25). Then name resolution would involve a technique called *chaining* to determine a full address for a name from a set of partially specified address components. In essence, this would make the addresses behave much the way hierarchical names themselves work, providing some potential flexibility benefits.

> RFC 2874 背后的想法是，A6 记录可以采用与 IPv6 单播地址格式互补的方式进行设置（见第 25 章）。然后，名称解析将使用一种称为**链接**（chaining）的技术，从一组部分指定的地址组件中确定某个名称的完整地址。从本质上讲，这将使地址的行为方式非常类似于层次化名称本身，从而带来一些潜在的灵活性优势。

For a couple of years, both RFC 1886 and RFC 2874 were proposed standards, and this led to considerable confusion. In August 2002, RFCs 3363 and 3364 were published, which clarified the situation with these two proposals. RFC 3363 represents the “Supreme Court decision,” which was that RFC 2874 and the A6 record be changed to experimental status and the AAAA record of RFC 1886 be kept as the DNS IPv6 standard.

> 在那两年的时间里，RFC 1886 和 RFC 2874 都是建议标准（Proposed Standard），这导致了相当大的混乱。2002 年 8 月，RFC 3363 和 RFC 3364 发布，澄清了这两项提案的地位。RFC 3363 相当于“最高法院裁决”，它决定将 RFC 2874 和 A6 记录改为实验性（Experimental）状态，并保留 RFC 1886 的 AAAA 记录作为 DNS 的 IPv6 标准。

The full explanation for the decision can be found in RFC 3364. In a nutshell, it boiled down to the IETF believing that there were significant potential risks in the successful implementation of RFC 2874. While the capabilities of the A6 record were interesting, it was not clear that they were needed, and given those risks, the IETF felt that sticking with RFC 1886 was the better move.

> 关于这一决定的完整解释可以在 RFC 3364 中找到。简而言之，其核心原因在于 IETF 认为成功实现 RFC 2874 存在重大的潜在风险。尽管 A6 记录的功能很有趣，但并不清楚它们是否真正必要；考虑到这些风险，IETF 认为坚持使用 RFC 1886 是更明智的举动。
