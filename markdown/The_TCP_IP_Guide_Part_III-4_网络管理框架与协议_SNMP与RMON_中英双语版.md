# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第四部分：TCP/IP 网络管理框架与协议（SMI、MIB、SNMP 与 RMON）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-4: Network Management (SMI, MIB, SNMP & RMON) — Chapters 65–69 (pp. 1142–1211)

## Table of Contents / 目录

- [Part III-4: TCP/IP Network Management Framework and Protocols / 第 III-4 部分：TCP/IP 网络管理框架与协议](#part-iii-4-tcpip-network-management-framework-and-protocols-第-iii-4-部分tcpip-网络管理框架与协议)
- [Chapter 65: TCP/IP Internet Standard Management Framework Overview / 第 65 章：TCP/IP 互联网标准管理框架概述](#chapter-65-tcpip-internet-standard-management-framework-overview-第-65-章tcpip-互联网标准管理框架概述)
  - [Overview and History of the TCP/IP Internet Standard Management Framework and Simple Network Management Protocol (SNMP) / TCP/IP 互联网标准管理框架与简单网络管理协议（SNMP）概述与历史](#overview-and-history-of-the-tcpip-internet-standard-management-framework-and-simple-network-management-protocol-snmp-tcpip-互联网标准管理框架与简单网络管理协议snmp概述与历史)
    - [Early Development of SNMP / SNMP 的早期发展](#early-development-of-snmp-snmp-的早期发展)
    - [The Two Meanings of SNMP / SNMP 的两种含义](#the-two-meanings-of-snmp-snmp-的两种含义)
    - [Design Goals of SNMP / SNMP 的设计目标](#design-goals-of-snmp-snmp-的设计目标)
    - [Further Development of SNMP and the Problem of SNMP Variations / SNMP 的进一步发展与 SNMP 变体问题](#further-development-of-snmp-and-the-problem-of-snmp-variations-snmp-的进一步发展与-snmp-变体问题)
  - [TCP/IP SNMP Operational Model, Components, and Terminology / TCP/IP SNMP 运行模型、组件与术语](#tcpip-snmp-operational-model-components-and-terminology-tcpip-snmp-运行模型组件与术语)
    - [SNMP Device Types / SNMP 设备类型](#snmp-device-types-snmp-设备类型)
    - [SNMP Entities / SNMP 实体](#snmp-entities-snmp-实体)
      - [Managed Node Entities / 受管节点实体](#managed-node-entities-受管节点实体)
      - [Network Management Station Entities / 网络管理站实体](#network-management-station-entities-网络管理站实体)
    - [SNMP Operational Model Summary / SNMP 运行模型总结](#snmp-operational-model-summary-snmp-运行模型总结)
  - [TCP/IP Internet Standard Management Framework Architecture and Protocol Components / TCP/IP 互联网标准管理框架架构与协议组件](#tcpip-internet-standard-management-framework-architecture-and-protocol-components-tcpip-互联网标准管理框架架构与协议组件)
    - [SNMP Framework Components / SNMP 框架组件](#snmp-framework-components-snmp-框架组件)
    - [SNMP Framework Architecture / SNMP 框架架构](#snmp-framework-architecture-snmp-框架架构)
  - [TCP/IP Internet Standard Management Framework and SNMP Versions (SNMPv1, SNMPv2 Variants, and SNMPv3) / TCP/IP 互联网标准管理框架与 SNMP 版本（SNMPv1、SNMPv2 变体与 SNMPv3）](#tcpip-internet-standard-management-framework-and-snmp-versions-snmpv1-snmpv2-variants-and-snmpv3-tcpip-互联网标准管理框架与-snmp-版本snmpv1snmpv2-变体与-snmpv3)
    - [SNMPv1 / SNMPv1](#snmpv1-snmpv1)
    - [SNMPsec / SNMPsec](#snmpsec-snmpsec)
    - [SNMPv2 / SNMPv2](#snmpv2-snmpv2)
    - [SNMPv2 Variants / SNMPv2 变体](#snmpv2-variants-snmpv2-变体)
    - [SNMPv3 / SNMPv3](#snmpv3-snmpv3)
  - [TCP/IP Internet Standard Management Framework and SNMP Standards / TCP/IP 互联网标准管理框架与 SNMP 标准](#tcpip-internet-standard-management-framework-and-snmp-standards-tcpip-互联网标准管理框架与-snmp-标准)
- [Chapter 66: TCP/IP Structure of Management Information (SMI) and Management Information Bases (MIBs) / 第 66 章：TCP/IP 管理信息结构（SMI）与管理信息库（MIB）](#chapter-66-tcpip-structure-of-management-information-smi-and-management-information-bases-mibs-第-66-章tcpip-管理信息结构smi与管理信息库mib)
  - [TCP/IP SMI and MIBs Overview / TCP/IP SMI 与 MIB 概述](#tcpip-smi-and-mibs-overview-tcpip-smi-与-mib-概述)
    - [SNMP’s Information-Oriented Design / SNMP 的面向信息设计](#snmps-information-oriented-design-snmp-的面向信息设计)
    - [MIB and MIB Objects / MIB 与 MIB 对象](#mib-and-mib-objects-mib-与-mib-对象)
    - [Defining MIB Objects: SMI / 定义 MIB 对象：SMI](#defining-mib-objects-smi-定义-mib-对象smi)
  - [TCP/IP MIB Objects, Object Characteristics, and Object Types / TCP/IP MIB 对象、对象特征与对象类型](#tcpip-mib-objects-object-characteristics-and-object-types-tcpip-mib-对象对象特征与对象类型)
    - [MIB Object Characteristics / MIB 对象特征](#mib-object-characteristics-mib-对象特征)
    - [SMI Data Types / SMI 数据类型](#smi-data-types-smi-数据类型)
  - [TCP/IP MIB Object Descriptors and Identifiers and the Object Name Hierarchy / TCP/IP MIB 对象描述符、标识符与对象名称层次结构](#tcpip-mib-object-descriptors-and-identifiers-and-the-object-name-hierarchy-tcpip-mib-对象描述符标识符与对象名称层次结构)
    - [Object Descriptors / 对象描述符](#object-descriptors-对象描述符)
    - [Object Identifiers / 对象标识符](#object-identifiers-对象标识符)
    - [Structure of the MIB Object Name Hierarchy / MIB 对象名称层次结构的结构](#structure-of-the-mib-object-name-hierarchy-mib-对象名称层次结构的结构)
    - [Recursive Definition of MIB Object Identifiers / MIB 对象标识符的递归定义](#recursive-definition-of-mib-object-identifiers-mib-对象标识符的递归定义)
  - [TCP/IP MIB Modules and Object Groups / TCP/IP MIB 模块与对象组](#tcpip-mib-modules-and-object-groups-tcpip-mib-模块与对象组)
    - [The Organization of MIB Objects into Object Groups / 将 MIB 对象组织为对象组](#the-organization-of-mib-objects-into-object-groups-将-mib-对象组织为对象组)
    - [MIB Modules / MIB 模块](#mib-modules-mib-模块)
    - [MIB Module Format / MIB 模块格式](#mib-module-format-mib-模块格式)
- [Chapter 67: TCP/IP Simple Network Management Protocol (SNMP) Concepts and Operation / 第 67 章：TCP/IP 简单网络管理协议（SNMP）概念与操作](#chapter-67-tcpip-simple-network-management-protocol-snmp-concepts-and-operation-第-67-章tcpip-简单网络管理协议snmp概念与操作)
  - [SNMP Protocol Overview / SNMP 协议概述](#snmp-protocol-overview-snmp-协议概述)
    - [Early Development of SNMPv1 / SNMPv1 的早期发展](#early-development-of-snmpv1-snmpv1-的早期发展)
    - [SNMPv2 and the Division of SNMP into Protocol Operations and Transport Mappings / SNMPv2 以及将 SNMP 划分为协议操作与传输映射](#snmpv2-and-the-division-of-snmp-into-protocol-operations-and-transport-mappings-snmpv2-以及将-snmp-划分为协议操作与传输映射)
  - [SNMP Communication Methods / SNMP 通信方法](#snmp-communication-methods-snmp-通信方法)
  - [SNMP Protocol Operations / SNMP 协议操作](#snmp-protocol-operations-snmp-协议操作)
    - [SNMP PDU Classes / SNMP PDU 类别](#snmp-pdu-classes-snmp-pdu-类别)
    - [Basic Request/Response Information Poll Using GetRequest and (Get)Response Messages / 使用 GetRequest 和 (Get)Response 消息的基本请求/响应信息轮询](#basic-requestresponse-information-poll-using-getrequest-and-getresponse-messages-使用-getrequest-和-getresponse-消息的基本请求响应信息轮询)
    - [Table Traversal Using GetNextRequest and GetBulkRequest Messages / 使用 GetNextRequest 和 GetBulkRequest 消息进行表遍历](#table-traversal-using-getnextrequest-and-getbulkrequest-messages-使用-getnextrequest-和-getbulkrequest-消息进行表遍历)
      - [SNMPv1 Table Traversal Using GetNextRequest / 使用 GetNextRequest 的 SNMPv1 表遍历](#snmpv1-table-traversal-using-getnextrequest-使用-getnextrequest-的-snmpv1-表遍历)
      - [SNMPv2/v3 Table Traversal Using GetBulkRequest / 使用 GetBulkRequest 的 SNMPv2/v3 表遍历](#snmpv2v3-table-traversal-using-getbulkrequest-使用-getbulkrequest-的-snmpv2v3-表遍历)
    - [Object Modification Using SetRequest Messages / 使用 SetRequest 消息修改对象](#object-modification-using-setrequest-messages-使用-setrequest-消息修改对象)
    - [Information Notification Using Trap and InformRequest Messages / 使用 Trap 和 InformRequest 消息进行信息通知](#information-notification-using-trap-and-informrequest-messages-使用-trap-和-informrequest-消息进行信息通知)
      - [Use of SNMP Trap and Trapv2 Messages / SNMP Trap 与 Trapv2 消息的使用](#use-of-snmp-trap-and-trapv2-messages-snmp-trap-与-trapv2-消息的使用)
      - [Use of the SNMPv2 InformRequest Message / SNMPv2 InformRequest 消息的使用](#use-of-the-snmpv2-informrequest-message-snmpv2-informrequest-消息的使用)
  - [SNMP Protocol Security Issues and Methods / SNMP 协议安全问题与方法](#snmp-protocol-security-issues-and-methods-snmp-协议安全问题与方法)
    - [Problems with SNMPv1 Security / SNMPv1 安全性的问题](#problems-with-snmpv1-security-snmpv1-安全性的问题)
    - [SNMPv2/v3 Security Methods / SNMPv2/v3 安全方法](#snmpv2v3-security-methods-snmpv2v3-安全方法)
- [Chapter 68: SNMP Protocol Messaging and Message Formats / 第 68 章：SNMP 协议消息传递与消息格式](#chapter-68-snmp-protocol-messaging-and-message-formats-第-68-章snmp-协议消息传递与消息格式)
  - [SNMP Protocol Message Generation / SNMP 协议消息生成](#snmp-protocol-message-generation-snmp-协议消息生成)
  - [SNMP Transport Mappings / SNMP 传输映射](#snmp-transport-mappings-snmp-传输映射)
    - [UDP Message Size Issues / UDP 消息大小问题](#udp-message-size-issues-udp-消息大小问题)
    - [Lost Transmission Issues / 传输丢失问题](#lost-transmission-issues-传输丢失问题)
  - [SNMP General Message Format / SNMP 通用消息格式](#snmp-general-message-format-snmp-通用消息格式)
    - [The Difference Between SNMP Messages and PDUs / SNMP 消息与 PDU 的区别](#the-difference-between-snmp-messages-and-pdus-snmp-消息与-pdu-的区别)
    - [General PDU Format / 通用 PDU 格式](#general-pdu-format-通用-pdu-格式)
  - [SNMP Version 1 (SNMPv1) Message Format / SNMP 版本 1（SNMPv1）消息格式](#snmp-version-1-snmpv1-message-format-snmp-版本-1snmpv1消息格式)
    - [SNMPv1 General Message Format / SNMPv1 通用消息格式](#snmpv1-general-message-format-snmpv1-通用消息格式)
    - [SNMPv1 PDU Formats / SNMPv1 PDU 格式](#snmpv1-pdu-formats-snmpv1-pdu-格式)
  - [SNMP Version 2 (SNMPv2) Message Formats / SNMP 版本 2（SNMPv2）消息格式](#snmp-version-2-snmpv2-message-formats-snmp-版本-2snmpv2消息格式)
    - [SNMP Version 2 (SNMPv2p) Message Format / SNMP 版本 2（SNMPv2p）消息格式](#snmp-version-2-snmpv2p-message-format-snmp-版本-2snmpv2p消息格式)
    - [Community-Based SNMP Version 2 (SNMPv2c) Message Format / 基于社区的 SNMP 版本 2（SNMPv2c）消息格式](#community-based-snmp-version-2-snmpv2c-message-format-基于社区的-snmp-版本-2snmpv2c消息格式)
    - [User-Based SNMP Version 2 (SNMPv2u) Message Format / 基于用户的 SNMP 版本 2（SNMPv2u）消息格式](#user-based-snmp-version-2-snmpv2u-message-format-基于用户的-snmp-版本-2snmpv2u消息格式)
    - [SNMPv2 PDU Formats / SNMPv2 PDU 格式](#snmpv2-pdu-formats-snmpv2-pdu-格式)
  - [SNMP Version 3 (SNMPv3) Message Format / SNMP 版本 3（SNMPv3）消息格式](#snmp-version-3-snmpv3-message-format-snmp-版本-3snmpv3消息格式)
- [Chapter 69: TCP/IP Remote Network Monitoring (RMON) / 第 69 章：TCP/IP 远程网络监控（RMON）](#chapter-69-tcpip-remote-network-monitoring-rmon-第-69-章tcpip-远程网络监控rmon)
  - [RMON Standards / RMON 标准](#rmon-standards-rmon-标准)
  - [RMON MIB Hierarchy and Object Groups / RMON MIB 层次结构与对象组](#rmon-mib-hierarchy-and-object-groups-rmon-mib-层次结构与对象组)
  - [RMON Alarms, Events, and Statistics / RMON 警报、事件与统计](#rmon-alarms-events-and-statistics-rmon-警报事件与统计)

### List of Figures / 插图目录

- Figure 65-1: SNMP operational model / 图 65-1：SNMP 运行模型
- Figure 65-2: Components of the TCP/IP Internet Standard Management Framework / 图 65-2：TCP/IP 互联网标准管理框架的组件
- Figure 66-1: SNMP management information base (MIB) / 图 66-1：SNMP 管理信息库（MIB）
- Figure 66-2: Global object name hierarchy and SNMP MIB hierarchies / 图 66-2：全局对象名称层次结构与 SNMP MIB 层次结构
- Figure 67-1: SNMP information poll process / 图 67-1：SNMP 信息轮询过程
- Figure 67-2: SNMP object modification process / 图 67-2：SNMP 对象修改过程
- Figure 68-1: SNMP general message format / 图 68-1：SNMP 通用消息格式
- Figure 68-2: SNMPv1 general message format / 图 68-2：SNMPv1 通用消息格式
- Figure 68-3: SNMPv1 common PDU format / 图 68-3：SNMPv1 通用 PDU 格式
- Figure 68-4: SNMPv1 Trap-PDU format / 图 68-4：SNMPv1 Trap-PDU 格式
- Figure 68-5: SNMPv2p general message format / 图 68-5：SNMPv2p 通用消息格式
- Figure 68-6: SNMPv2c general message format / 图 68-6：SNMPv2c 通用消息格式
- Figure 68-7: SNMPv2u general message format / 图 68-7：SNMPv2u 通用消息格式
- Figure 68-8: SNMPv2 common PDU format / 图 68-8：SNMPv2 通用 PDU 格式
- Figure 68-9: SNMPv2 GetBulkRequest-PDU format / 图 68-9：SNMPv2 GetBulkRequest-PDU 格式
- Figure 68-10: SNMPv3 general message format / 图 68-10：SNMPv3 通用消息格式
- Figure 69-1: SNMP Remote Network Monitoring (RMON) MIB hierarchy / 图 69-1：SNMP 远程网络监控（RMON）MIB 层次结构

---
# Part III-4: TCP/IP Network Management Framework and Protocols / 第 III-4 部分：TCP/IP 网络管理框架与协议

Modern networks and internetworks are larger, faster, and more capable than their predecessors of years gone by. As we expand, speed up, and enhance our networks, they become more complex, and as a result, more difficult to manage. Years ago, an administrator could get by with very simple tools to keep a network running, but today, more sophisticated network management technologies are required to match the sophistication of our networks.

> 现代网络和互联网比多年前的前辈规模更大、速度更快、功能更强。随着我们不断扩展、提速并增强网络，它们变得越来越复杂，因而也越来越难以管理。多年前，管理员仅靠非常简单的工具就能维持网络运行；而如今，我们需要更加复杂的网络管理技术，以匹配网络的复杂程度。

Some of the most important tools in the network manager’s toolbox are now in the form of software, not hardware. To manage a sprawling, heterogeneous, and complex internetwork, we can employ software applications to gather information and control devices using the internetwork itself. TCP/IP, being the most popular internetworking suite, has such software tools. One of the most important is a pair of protocols that have been implemented as part of an overall method of network management called the TCP/IP Internet Standard Management Framework.

> 如今，网络管理员工具箱中一些最重要的工具是以软件而非硬件的形式存在的。为了管理庞大、异构且复杂的互联网，我们可以利用软件应用程序通过互联网本身来收集信息并控制设备。作为最流行的互联网络协议套件，TCP/IP 就拥有这样的软件工具。其中最重要的工具之一是一组协议，它们作为名为“TCP/IP 互联网标准管理框架”（TCP/IP Internet Standard Management Framework）的整体网络管理方法的一部分而实现。

This part describes the TCP/IP Internet Standard Management Framework, looking at each of its architectural and protocol components and how they interoperate. The first chapter provides an overview of the network management framework itself and serves as an introduction to the chapters that follow. The second chapter discusses the way that network management information is structured and arranged into information stores called management information bases (MIBs). The third chapter describes the concepts behind and operation of the key protocol in TCP/IP network management: the Simple Network Management Protocol (SNMP). The fourth chapter provides details on SNMP’s messaging and message formats. Finally, the fifth chapter takes a brief look at Remote Network Monitoring (RMON), an enhancement of SNMP—sometimes called a protocol, even though it really isn’t—that provides administrators with greater management and monitoring abilities on a TCP/IP internetwork.

> 本部分将介绍 TCP/IP 互联网标准管理框架，逐一探讨其各个架构组件和协议组件以及它们如何协同工作。第一章概述网络管理框架本身，并作为后续章节的引子。第二章讨论网络管理信息如何被结构化并组织到称为管理信息库（MIB）的信息存储中。第三章介绍 TCP/IP 网络管理中的关键协议——简单网络管理协议（SNMP）——背后的概念及其运行机制。第四章详细介绍 SNMP 的消息传递机制和消息格式。最后，第五章简要介绍远程网络监控（RMON），它是 SNMP 的一种增强技术——有时被称为协议，尽管它实际上并非协议——为管理员在 TCP/IP 互联网上提供了更强大的管理和监控能力。

Note that while you may be tempted to jump straight to the chapter on SNMP, what is written there will make a lot more sense if you read the chapters of this part in order.

> 请注意，尽管你可能会想直接跳到关于 SNMP 的章节，但如果你按顺序阅读本部分的各个章节，那里所写的内容将会更容易理解。

# Chapter 65: TCP/IP Internet Standard Management Framework Overview / 第 65 章：TCP/IP 互联网标准管理框架概述

TCP/IP network management functions are most commonly associated with the key protocol responsible for implementing those functions: the Simple Network Management Protocol (SNMP). Many people have heard of SNMP, and it is common for SNMP to be considered “the” way that network management is performed in TCP/IP. This is true to an extent, but is really an oversimplification. The actual SNMP protocol is only one part of a higher-level network management strategy called the Internet Standard Management Framework. In order to really understand how SNMP works, you need to first have some background on the way this network management is structured as a whole.

> TCP/IP 网络管理功能最常与负责实现这些功能的关键协议联系在一起，即简单网络管理协议（SNMP）。许多人都听说过 SNMP，而且人们通常认为 SNMP 就是 TCP/IP 中执行网络管理的“唯一”方式。这在一定程度上是对的，但实际上过于简化了。真正的 SNMP 协议只是被称为互联网标准管理框架（Internet Standard Management Framework）的更高层网络管理策略的一部分。要真正理解 SNMP 的工作原理，你首先需要了解这种网络管理整体结构的一些背景知识。

In this chapter, I provide an introduction to TCP/IP network management by describing the concepts and components of the TCP/IP Internet Standard Management Framework. I begin with an overview and history of the framework, and discuss how it is related to SNMP. I describe the TCP/IP network management model and the key components that compose a network management system. I provide a summary of the architecture of the Internet Standard Management Framework. I then describe the three main versions of the Framework and SNMP and how they compare. I conclude with a discussion of the many standards used to describe this technology.

> 在本章中，我将通过描述 TCP/IP 互联网标准管理框架的概念和组件来介绍 TCP/IP 网络管理。我首先概述该框架及其历史，并讨论它与 SNMP 的关系；接着描述 TCP/IP 网络管理模型以及构成网络管理系统的关键组件；然后总结互联网标准管理框架的架构，并介绍该框架与 SNMP 的三个主要版本及其对比；最后讨论用于描述该技术的众多标准。

## Overview and History of the TCP/IP Internet Standard Management Framework and Simple Network Management Protocol (SNMP) / TCP/IP 互联网标准管理框架与简单网络管理协议（SNMP）概述与历史

An adage from the world of professional sports says that a baseball umpire is doing a good job when you forget that he is there. In many ways, the same could be said of a network administrator. The administrator is doing a good job when the network is running so smoothly and efficiently that users forget that the administrator exists. Because, as the administrator knows all too well, the second there is a problem, the users will all remember very quickly that he or she is there.

> 职业体育界有一句格言：当你忘记棒球裁判的存在时，说明他执法得很出色。在很多方面，这句话也同样适用于网络管理员。当网络运行得如此顺畅高效，以至于用户忘记了管理员的存在时，说明管理员的工作做得很好。因为正如管理员再清楚不过的那样，只要网络一出问题，用户就会在瞬间立刻想起他或她的存在。

A primary job of a network administrator is to keep tabs on the network and ensure that it is operating normally. Information about the hardware and software on the network is a key to performing this task properly.

> 网络管理员的一项首要职责是密切关注网络并确保其正常运行。获取有关网络上硬件和软件的信息是妥善完成这项任务的关键。

When networks were small, an administrator could stay informed about the status of hardware and software using simple means, such as physically walking over to a computer and using it, or using a low-level link layer management protocol. This is simply not possible with modern internetworks, which are large, geographically diverse, and often consist of many different lower-layer technologies. Usually, the only thing all the devices on the network have in common is an implementation of a particular internetworking protocol suite, such as TCP/IP. This makes the internetwork itself a logical way to facilitate the communication of network management information between devices and a network administrator.

> 当网络规模还很小时，管理员可以通过简单的方式掌握硬件和软件的状态，例如亲自走到一台计算机旁边操作它，或者使用底层的链路层管理协议。但在现代互联网中，这根本不可能实现，因为现代互联网规模庞大、地域分布广泛，而且通常包含许多不同的底层技术。通常，网络上所有设备唯一共同点是都实现了某种特定的互联网络协议套件，例如 TCP/IP。这使得互联网本身成为促进设备与网络管理员之间传输网络管理信息的合乎逻辑的途径。

### Early Development of SNMP / SNMP 的早期发展

Many people recognized during the early days of the Internet that some sort of network management technology would be needed for TCP/IP. Unfortunately, at first there was no single standard. In the 1980s, several different technologies were developed by different working groups. There were three main contestants: the High-level Entity Management System (HEMS)/High-level Entity Management Protocol (HEMP) as defined by RFCs 1021 through 1024; the Simple Gateway Monitoring Protocol (SGMP), defined by RFC 1028; and the Common Management Information Protocol (CMIP), which is actually part of the OSI protocol suite.

> 在互联网早期，许多人就意识到 TCP/IP 需要某种网络管理技术。不幸的是，最初并没有统一的标准。在 20 世纪 80 年代，不同的工作组开发了几种不同的技术，主要有三个竞争者：RFC 1021 至 1024 定义的高层实体管理系统（HEMS）/高层实体管理协议（HEMP）；RFC 1028 定义的简单网关监控协议（SGMP）；以及实际上属于 OSI 协议套件的公共管理信息协议（CMIP）。

The Internet Engineering Task Force (IETF) recognized the importance of having a unifying management standard for TCP/IP, and in 1988, published RFC 1052, “IAB Recommendations for the Development of Internet Network Management Standards.” This memo is not a standard, but more a statement of intention and documentation of a meeting held on this subject. The conclusion of RFC 1052 was that SGMP be used as the basis of a new Internet standard to be called the Simple Network Management Protocol (SNMP). This development was to be carried out by the SNMP Working Group.

> 互联网工程任务组（IETF）认识到为 TCP/IP 制定统一管理标准的重要性，并于 1988 年发布了 RFC 1052《IAB 关于制定互联网网络管理标准的建议》。该备忘录并不是一项标准，而更像是一份意向声明以及针对该主题所召开会议的记录。RFC 1052 的结论是将 SGMP 作为新互联网标准的基础，并命名为简单网络管理协议（SNMP）。该开发工作将由 SNMP 工作组负责开展。

### The Two Meanings of SNMP / SNMP 的两种含义

The rationale of the middle two words in the name Simple Network Management Protocol is obvious, but the other two words are slightly more problematic. The word Protocol implies that SNMP is just a TCP/IP communication protocol, like other protocols, such as the Dynamic Host Configuration Protocol (DHCP) and the File Transfer Protocol (FTP). Unfortunately, this is both true and untrue: the name is ambiguous.

> 名称“简单网络管理协议”（Simple Network Management Protocol）中中间两个词的由来显而易见，但另外两个词则略有问题。“协议”（Protocol）一词暗示 SNMP 仅仅是一种 TCP/IP 通信协议，类似于动态主机配置协议（DHCP）和文件传输协议（FTP）等其他协议。不幸的是，这种说法既对又不对：这个名称具有歧义。

At a lower level, SNMP does indeed refer specifically to the actual protocol that carries network management information between devices. This is what most people think of when they talk about SNMP. However, as defined by the SNMP working group, the TCP/IP network management solution as a whole consists of a number of different elements arranged in an architecture. This architecture originally had no specific name, but is now called the Internet Standard Management Framework. Oddly, this higher-level framework is not abbreviated ISMF, but is also called SNMP, which means that context is important in understanding that term.

> 在较底层的意义上，SNMP 确实特指在设备之间承载网络管理信息的实际协议，这也是大多数人在谈论 SNMP 时所想到的东西。然而，按照 SNMP 工作组的定义，TCP/IP 网络管理解决方案作为一个整体，是由按一定架构组织的多个不同元素组成的。该架构最初没有特定名称，现在被称为互联网标准管理框架。奇怪的是，这个更高层的框架并不缩写为 ISMF，而是也被称为 SNMP，这意味着在理解该术语时上下文至关重要。

> **[Note / 说明]** To avoid confusion, I will often use the phrases SNMP Framework and SNMP protocol to differentiate these two uses of the term SNMP.
>
> 为避免混淆，我将经常使用“SNMP 框架”（SNMP Framework）和“SNMP 协议”（SNMP protocol）这两个短语来区分 SNMP 一词的这两种用法。

### Design Goals of SNMP / SNMP 的设计目标

The word Simple in the protocol’s name is another problem. Even in its first iteration, it was only somewhat simple. The most current version of SNMP is fairly complicated indeed, with many different standards defining the SNMP Framework, the SNMP protocol itself, and a number of supporting elements.

> 该协议名称中的“简单”（Simple）一词是另一个问题。即便在其最初的迭代版本中，它也只是相对简单。SNMP 的最新版本实际上相当复杂，由许多不同的标准分别定义了 SNMP 框架、SNMP 协议本身以及一系列辅助元素。

So why is it called Simple? Well, as they say, everything is relative. SNMP is simple when compared to other protocols that are even more complex. Some of this can be seen by looking at the basic goals of the Internet Standard Management Framework and the SNMP protocol as a whole:

> 那么为什么它被称为“简单”呢？嗯，常言道，一切都是相对的。与那些更加复杂的协议相比，SNMP 确实是简单的。通过观察互联网标准管理框架和 SNMP 协议整体的基本目标，我们可以看出这一点：

- SNMP defines a universal way that management information can be easily defined for any object, and then exchanged between that object and a device designed to facilitate network management.
  > SNMP 定义了一种通用方式，可以轻松地为任何对象定义管理信息，并在该对象与用于促进网络管理的设备之间交换这些信息。

- SNMP separates the functions of defining and communicating management information from the applications that are used for network management.
  > SNMP 将定义和通信管理信息的功能与用于网络管理的应用程序分离开来。

- The actual SNMP protocol is fairly simple, consisting of only a few easy-to-understand protocol operations.
  > 实际的 SNMP 协议相当简单，仅由少数几个易于理解的协议操作组成。

- The implementation of SNMP is relatively simple for the designers and manufacturers of products.
  > 对于产品设计者和制造商来说，SNMP 的实现相对简单。

> **[Key Concept / 核心概念]** The Simple Network Management Protocol (SNMP) defines a set of technologies that allow network administrators to remotely monitor and manage TCP/IP network devices. The term SNMP refers both to a specific communication protocol (sometimes called the SNMP protocol) and an overall framework for Internet management (the SNMP Framework).
>
> 简单网络管理协议（SNMP）定义了一组技术，使网络管理员能够远程监控和管理 TCP/IP 网络设备。SNMP 一词既指一种特定的通信协议（有时称为 SNMP 协议），也指用于互联网管理的整体框架（SNMP 框架）。

Since SNMP is a TCP/IP application layer protocol, it can theoretically run over a variety of transport mechanisms. It is most commonly implemented over the Internet Protocol (IP), but the most recent versions also define transport mappings that can allow SNMP information to be carried over other internetworking technologies.

> 由于 SNMP 是一种 TCP/IP 应用层协议，因此从理论上讲它可以运行在多种传输机制之上。它最常在互联网协议（IP）上实现，但最新版本也定义了传输映射，使 SNMP 信息能够通过其他互联网络技术进行承载。

### Further Development of SNMP and the Problem of SNMP Variations / SNMP 的进一步发展与 SNMP 变体问题

The first Internet Standard Management Framework developed (in 1988) is now called SNMP version 1 (SNMPv1). This initial version of SNMP achieved widespread acceptance, and it is still probably the most common version of SNMP.

> 最初开发（1988 年）的互联网标准管理框架现在被称为 SNMP 第 1 版（SNMPv1）。SNMP 的这一初始版本获得了广泛接受，并且至今可能仍然是最常见的 SNMP 版本。

Much of the history of SNMP since that time has been a rather confusing standards nightmare. SNMPv1 had a number of weaknesses, particularly in the area of security. For this reason, shortly after SNMPv1 was done, work began on a new version of SNMP. Unfortunately, this effort became a quagmire, with many competing variations of SNMPv2 being created. After many years of confusion, none of the SNMPv2 variants achieved significant success.

> 自那以后，SNMP 的大部分历史都像是一场相当令人困惑的标准噩梦。SNMPv1 存在若干弱点，特别是在安全性方面。为此，在 SNMPv1 完成后不久，新版本 SNMP 的开发工作便开始了。不幸的是，这项工作陷入了泥潭，出现了许多相互竞争的 SNMPv2 变体。经过多年的混乱，没有任何一个 SNMPv2 变体取得显著成功。

Recently, a third version of the SNMP Framework and protocol has been published, which adds new features and reunites SNMP under a single, universal protocol again. The discussions of SNMP versions and SNMP standards later in this chapter further explore the history of SNMP since 1988. They can be considered a continuation of this historical overview, as they help clarify the very confusing story behind SNMP versions over the last decade and a half.

> 最近，SNMP 框架和协议的第三个版本已经发布，它增加了新功能，并再次将 SNMP 统一在单一、通用的协议之下。本章后面关于 SNMP 版本和 SNMP 标准的讨论将进一步探讨 1988 年以来 SNMP 的历史。它们可以被视为本历史概述的延续，有助于厘清过去十五年来 SNMP 版本背后非常令人困惑的故事。

> **[Related Information / 相关信息]** More background on the SNMP protocol proper can be found in the overview of the actual protocol itself, in Chapter 67.
>
> 关于 SNMP 协议本身的更多背景信息，可以在第 67 章的实际协议概述中找到。

## TCP/IP SNMP Operational Model, Components, and Terminology / TCP/IP SNMP 运行模型、组件与术语

So, it seems the Simple Network Management Protocol isn’t quite so simple after all. There are many versions and standards and uses of SNMP, and so a lot to learn. I think a good place to start in understanding what SNMP does is to look at its model of operation. Then we can examine the components that compose a TCP/IP network management system and define the terminology used to describe them.

> 看来，简单网络管理协议毕竟没有那么简单。SNMP 有许多版本、标准和用途，因此有很多内容需要学习。我认为，要理解 SNMP 的作用，一个很好的起点是先了解它的运行模型；然后我们再检查构成 TCP/IP 网络管理系统的组件，并定义用于描述它们的术语。

### SNMP Device Types / SNMP 设备类型

The overall idea behind SNMP is to allow the information needed for network management to be exchanged using TCP/IP. More specifically, the protocol allows a network administrator to make use of a special network device that interacts with other network devices to collect information from them and modify how they operate. In the simplest sense, two different basic types of hardware devices are defined:

> SNMP 背后的总体思想是允许使用 TCP/IP 来交换网络管理所需的信息。更具体地说，该协议允许网络管理员使用一台特殊的网络设备与其他网络设备交互，以从它们那里收集信息并修改它们的运行方式。从最简单的意义上讲，定义了两种基本的硬件设备类型：

**Managed Nodes** Regular nodes on a network that have been equipped with software to allow them to be managed using SNMP. These are, generally speaking, conventional TCP/IP devices. They are also sometimes called managed devices.

> **受管节点（Managed Nodes）**：网络上配备了软件、从而允许使用 SNMP 进行管理的常规节点。一般来说，它们是传统的 TCP/IP 设备，有时也称为受管设备（managed devices）。

**Network Management Station (NMS)** A designated network device that runs special software to allow it to manage the regular managed nodes mentioned just above. One or more NMSs must be present on the network, as these devices are the ones that really run SNMP.

> **网络管理站（NMS）**：运行特殊软件以管理上述常规受管节点的指定网络设备。网络上必须存在一个或多个 NMS，因为它们才是真正运行 SNMP 的设备。

### SNMP Entities / SNMP 实体

Each device that participates in network management using SNMP runs a piece of software, generically called an SNMP entity. The SNMP entity is responsible for implementing all of the various functions of the SNMP protocol. Each entity consists of two primary software components. Which components make up the SNMP entity on a device depends on whether the device is a managed node or an NMS.

> 每台参与 SNMP 网络管理的设备都会运行一段软件，统称为 SNMP 实体（SNMP entity）。SNMP 实体负责实现 SNMP 协议的所有各种功能。每个实体由两个主要软件组件组成。设备上的 SNMP 实体包含哪些组件，取决于该设备是受管节点还是 NMS。

#### Managed Node Entities / 受管节点实体

The SNMP entity on a managed node consists of the following software elements and constructs:

> 受管节点上的 SNMP 实体由以下软件元素和结构组成：

**SNMP Agent** A software program that implements the SNMP protocol and allows a managed node to provide information to an NMS and accept instructions from it.

> **SNMP 代理（SNMP Agent）**：实现 SNMP 协议的软件程序，允许受管节点向 NMS 提供信息并接受来自 NMS 的指令。

**SNMP Management Information Base (MIB)** An MIB defines the types of information stored about the node that can be collected and used to control the managed node. Information exchanged using SNMP takes the form of objects from the MIB.

> **SNMP 管理信息库（MIB）**：MIB 定义了关于节点的、可被收集并用于控制受管节点的存储信息类型。使用 SNMP 交换的信息以来自 MIB 的对象的形式存在。

#### Network Management Station Entities / 网络管理站实体

The SNMP entity on an NMS consists of the following:

> NMS 上的 SNMP 实体由以下部分组成：

**SNMP Manager** A software program that implements the SNMP protocol, allowing the NMS to collect information from managed nodes and to send instructions to them.

> **SNMP 管理器（SNMP Manager）**：实现 SNMP 协议的软件程序，允许 NMS 从受管节点收集信息并向其发送指令。

**SNMP Applications** One or more software applications that allow a human network administrator to use SNMP to manage a network.

> **SNMP 应用程序（SNMP Applications）**：一个或多个软件应用程序，允许人类网络管理员使用 SNMP 来管理网络。

### SNMP Operational Model Summary / SNMP 运行模型总结

So, to integrate and reiterate all of this, let’s summarize. SNMP consists of a small number of network management stations (NMSs) that interact with regular TCP/IP devices that are called managed nodes. The SNMP manager on the NMS and the SNMP agents on the managed nodes implement the SNMP protocol and allow network management information to be exchanged. SNMP applications run on the NMS and provide the interface to the human administrator, and allow information to be collected from the management information bases (MIBs) at each SNMP agent. Figure 65-1 illustrates the SNMP operational model.

> 为了整合并重申上述内容，我们来做一个总结。SNMP 由少量网络管理站（NMS）组成，它们与被称为受管节点的常规 TCP/IP 设备进行交互。NMS 上的 SNMP 管理器和受管节点上的 SNMP 代理实现了 SNMP 协议，并允许交换网络管理信息。SNMP 应用程序运行在 NMS 上，为人类管理员提供接口，并允许从每个 SNMP 代理处的管理信息库（MIB）收集信息。图 65-1 说明了 SNMP 运行模型。

An SNMP managed node can be pretty much any network device that can communicate using TCP/IP, as long as it is programmed with the proper SNMP entity software. SNMP is designed to allow regular hosts to be managed, as well as intelligent network interconnection devices, such as routers, bridges, hubs, and switches. Other devices—printers, scanners, consumer electronic devices, specialized medical devices, and so on—can also be managed, as long as they connect to a TCP/IP internetwork.

> SNMP 受管节点几乎可以是任何能够使用 TCP/IP 进行通信的网络设备，只要它编写了适当的 SNMP 实体软件。SNMP 的设计不仅允许管理常规主机，还允许管理智能网络互连设备，例如路由器、网桥、集线器和交换机。其他设备——如打印机、扫描仪、消费电子设备、专用医疗设备等——只要连接到 TCP/IP 互联网，也都可以被管理。

On a larger network, an NMS may be a separate, high-powered TCP/IP computer dedicated to network management. However, it is really software that makes a device into an NMS, so the NMS may not be a separate hardware device. It may act as an NMS and also perform other functions on the network.

> 在较大的网络中，NMS 可能是一台专用于网络管理的独立高性能 TCP/IP 计算机。然而，真正使设备成为 NMS 的是软件，因此 NMS 不一定是独立的硬件设备；它既可以充当 NMS，也可以在网络上执行其他功能。

![Figure 65-1: SNMP operational model / 图 65-1：SNMP 运行模型](images/fig_65_1.png)

*Figure 65-1: SNMP operational model.* This diagram shows a simplified implementation of SNMP, with one network management station (NMS) used to maintain three managed nodes. Each device has an SNMP entity, and they communicate using SNMP messages. The SNMP entity of the NMS consists of the SNMP manager and one or more SNMP applications. The managed nodes each run an SNMP agent and maintain a management information base (MIB).

> *图 65-1：SNMP 运行模型。* 该图展示了 SNMP 的简化实现，其中一台网络管理站（NMS）用于维护三个受管节点。每台设备都有一个 SNMP 实体，它们使用 SNMP 消息进行通信。NMS 的 SNMP 实体由 SNMP 管理器和一个或多个 SNMP 应用程序组成。每个受管节点运行一个 SNMP 代理并维护一个管理信息库（MIB）。

> **[Key Concept / 核心概念]** SNMP allows a network administrator using a network management station (NMS) to control a set of managed nodes. Each device incorporates an SNMP entity that implements the technology. In an NMS, the entity consists of an SNMP manager module and a set of SNMP applications. In a managed node, the entity consists of an SNMP agent and management information base (MIB).
>
> SNMP 允许网络管理员使用网络管理站（NMS）来控制一组受管节点。每台设备都包含一个实现该技术的 SNMP 实体。在 NMS 中，该实体由一个 SNMP 管理器模块和一组 SNMP 应用程序组成；在受管节点中，该实体由一个 SNMP 代理和管理信息库（MIB）组成。

## TCP/IP Internet Standard Management Framework Architecture and Protocol Components / TCP/IP 互联网标准管理框架架构与协议组件

The Internet Standard Management Framework encompasses all of the technologies that compose the TCP/IP network management solution. The SNMP Framework consists of a number of architectural components that define how management information is structured, how it is stored, and how it is exchanged using the SNMP protocol. The Framework also describes how the different components fit together, how SNMP is to be implemented in network devices, and how the devices interact.

> 互联网标准管理框架涵盖了构成 TCP/IP 网络管理解决方案的所有技术。SNMP 框架由若干架构组件组成，这些组件定义了管理信息如何结构化、如何存储以及如何使用 SNMP 协议进行交换。该框架还描述了不同组件如何组合在一起、SNMP 如何在网络设备中实现以及设备之间如何交互。

### SNMP Framework Components / SNMP 框架组件

As we will explore in more detail in the next chapter, the Internet Standard Management Framework is entirely information-oriented. It includes four primary components (see Figure 65-2):

> 正如我们将在下一章中更详细地探讨的那样，互联网标准管理框架完全是面向信息的。它包括四个主要组件（见图 65-2）：

**Structure of Management Information (SMI)** To ensure interoperability of various devices, we want to have a consistent way of describing the characteristics of devices to be managed using SNMP. In computer science, a data description language (DDL) is the tool for this job. The SMI is a standard that defines the structure, syntax, and characteristics of management information in SNMP.

> **管理信息结构（SMI）**：为了确保各种设备的互操作性，我们需要一种一致的方式来描述使用 SNMP 进行管理的设备的特性。在计算机科学中，数据描述语言（DDL）正是完成这项工作的工具。SMI 是一项定义了 SNMP 中管理信息的结构、语法和特性的标准。

**Management Information Bases (MIBs)** Each managed device contains a set of variables that is used to manage it. These variables represent information about the operation of the device that is sent to an NMS, and/or parameters sent to the managed device to control it. The MIB is the full set of these variables that describe the management characteristics of a particular type of device. Each variable in a MIB is called a MIB object, and it is defined using the SMI data description language. A device may have many objects, corresponding to the different hardware and software elements it contains.

> **管理信息库（MIB）**：每台受管设备都包含一组用于管理它的变量。这些变量表示发送给 NMS 的关于设备运行的信息，以及/或者发送给受管设备以控制它的参数。MIB 是描述特定类型设备管理特性的这些变量的完整集合。MIB 中的每个变量都称为一个 MIB 对象，它使用 SMI 数据描述语言来定义。一台设备可能有很多对象，对应于它所包含的不同硬件和软件元素。

> **[Note / 说明]** Initially, a single document defined the MIB for SNMP, but this model was inflexible. To allow new MIB objects to be more easily defined, groups of related MIB objects are now defined in separate RFC standards called MIB modules. More than 100 such MIB modules have been defined so far.
>
> 最初，由一份单独的文档来定义 SNMP 的 MIB，但这种模式不够灵活。为了能够更轻松地定义新的 MIB 对象，现在将相关 MIB 对象的分组定义在称为 MIB 模块（MIB modules）的独立 RFC 标准中。迄今为止，已经定义了 100 多个这样的 MIB 模块。

**Simple Network Management Protocol (SNMP)** This is the actual SNMP protocol itself. It defines how information is exchanged between SNMP agents and NMSs. The SNMP protocol operations define the various SNMP messages and how they are created and used. SNMP transport mappings describe how SNMP can be used over various underlying internetworks, such as TCP/IP, IPX, and others.

> **简单网络管理协议（SNMP）**：这就是实际的 SNMP 协议本身。它定义了信息如何在 SNMP 代理和 NMS 之间交换。SNMP 协议操作定义了各种 SNMP 消息以及它们如何创建和使用。SNMP 传输映射描述了 SNMP 如何在各种底层互联网（如 TCP/IP、IPX 等）之上使用。

**Security and Administration** To the previous three main architectural components, the SNMP Framework adds a number of supporting elements. These provide enhancements to the operation of the SNMP protocol for security and address issues related to SNMP implementation, version transition, and other administrative issues.

> **安全与管理（Security and Administration）**：在上述三个主要架构组件之外，SNMP 框架还增加了若干辅助元素。它们为 SNMP 协议的运行提供安全性增强，并解决与 SNMP 实现、版本过渡及其他管理相关的问题。

![Figure 65-2: Components of the TCP/IP Internet Standard Management Framework / 图 65-2：TCP/IP 互联网标准管理框架的组件](images/fig_65_2.png)

*Figure 65-2: Components of the TCP/IP Internet Standard Management Framework.*

> *图 65-2：TCP/IP 互联网标准管理框架的组件。*

> **[Key Concept / 核心概念]** The three main components of the Internet Standard Management Framework (SNMP Framework) are the Structure of Management Information (SMI), management information bases (MIBs), and the SNMP protocol itself. These are supported by SNMP security and administration elements.
>
> 互联网标准管理框架（SNMP 框架）的三个主要组件是管理信息结构（SMI）、管理信息库（MIB）以及 SNMP 协议本身。它们由 SNMP 安全与管理元素提供支持。

### SNMP Framework Architecture / SNMP 框架架构

The creators of SNMP specifically designed the Framework to be modular, because when SNMP was originally created, it was seen as only a temporary solution until a transition could be made to another network management protocol from the OSI protocol suite. The modular architecture separated definitional, data, and functional (protocol) elements, to allow the SNMP protocol itself to be replaced without changing how network management information was defined and described.

> SNMP 的创建者特意将该框架设计为模块化的，因为 SNMP 最初创建时，仅被视为一个临时解决方案，直到可以过渡到 OSI 协议套件中的另一种网络管理协议。模块化架构将定义性元素、数据元素和功能性（协议）元素分离开来，从而允许在不改变网络管理信息定义和描述方式的情况下替换 SNMP 协议本身。

This transition to the OSI protocol never occurred, but the architecture has still proven valuable in defining the entire scope of SNMP and in making its implementation much simpler. Each of the major components discussed in the previous section—the SMI, MIBs, and SNMP itself—are described in different standards. The modularity of the SNMP Framework has also allowed changes to be made to these components relatively independently of each other, making the transition between SNMP versions easier than it would have been if one huge document defined everything.

> 这种向 OSI 协议的过渡从未发生，但事实证明，该架构在定义 SNMP 的整个范围以及使其实现变得更加简单方面仍然很有价值。上一节讨论的每个主要组件——SMI、MIB 和 SNMP 本身——都在不同的标准中进行了描述。SNMP 框架的模块化还允许相对独立地对这些组件进行更改，这使得 SNMP 版本之间的过渡比使用一份庞大文档定义所有内容时要容易得多。

## TCP/IP Internet Standard Management Framework and SNMP Versions (SNMPv1, SNMPv2 Variants, and SNMPv3) / TCP/IP 互联网标准管理框架与 SNMP 版本（SNMPv1、SNMPv2 变体与 SNMPv3）

In Chapter 3, I explained the differences between proprietary, de facto, and open standards, and described the many benefits of open standards. History is replete with examples of technologies that have succeeded because they used an open standard when a competing standard was proprietary.

> 在第 3 章中，我解释了专有标准、事实标准和开放标准之间的区别，并描述了开放标准的诸多优势。历史上不乏这样的例子：某些技术之所以取得成功，是因为它们采用了开放标准，而竞争标准则是专有的。

TCP/IP and the Internet are often held up as a model for proper open-standards development. Thousands of TCP/IP standards have been developed and published using the well-known Request for Comments (RFC) standardization process. The result has been the most successful set of internetworking protocols in computing history, accepted and used worldwide.

> TCP/IP 和互联网经常被奉为正确开发开放标准的典范。数千项 TCP/IP 标准通过著名的请求评论（RFC）标准化流程得以制定和发布。其结果是诞生了计算史上最成功的互联网络协议集，并在全球范围内得到接受和使用。

Nobody is perfect, however, and no process is perfect either. Some problems occurred in the introduction of SNMP version 2, leading to a virtual breakdown in the normally smooth protocol standardization method, and a proliferation of incompatible variants that we aren’t used to seeing in TCP/IP. The story behind this is a continuation of the general SNMP overview and history from earlier in this chapter, and it explains the many SNMP standard names and numbers, so you can make sense of them. At the same time, the discussion serves as a vivid reminder of how important proper standard development is, and what the consequences are when there isn’t universal agreement on how a standard should evolve.

> 然而，人无完人，任何流程也不可能尽善尽美。在引入 SNMP 第 2 版的过程中出现了一些问题，导致通常顺畅的协议标准化方法几乎崩溃，并衍生出我们在 TCP/IP 中不常见到的大量不兼容变体。其背后的故事是本章前面 SNMP 总体概述和历史的延续，它解释了众多的 SNMP 标准名称和编号，以便你能理清它们。同时，这一讨论也生动地提醒我们：正确的标准制定是多么重要，以及在标准应如何演进上没有达成普遍共识时会产生什么后果。

### SNMPv1 / SNMPv1

The first version of SNMP was developed in early 1988 and published in the form of three RFC standards in August 1988. This first version is now known as SNMP version 1 or SNMPv1. The three SNMPv1 standards provided the initial description of the three main Internet Standard Management Framework components: the SMI, MIB, and SNMP protocol itself. However, the term Internet Standard Management Framework was not actually used at that time.

> SNMP 的第一个版本开发于 1988 年初，并于 1988 年 8 月以三份 RFC 标准的形式发布。这第一个版本现在被称为 SNMP 第 1 版或 SNMPv1。这三份 SNMPv1 标准最初描述了互联网标准管理框架的三个主要组件：SMI、MIB 和 SNMP 协议本身。不过，当时实际上还没有使用“互联网标准管理框架”这个术语。

SNMPv1 was generally accepted and widely deployed in many networks. SNMPv1 got the job done and became the standard for TCP/IP network management. It is still widely used today. It is the Old Faithful of SNMP versions. Slight revisions were made to the initial standards, and more and more MIB modules were defined over time, but the technology remained the same for a number of years.

> SNMPv1 得到了普遍接受，并在许多网络中广泛部署。SNMPv1 完成了任务，成为 TCP/IP 网络管理的标准，如今仍被广泛使用。它是 SNMP 版本中的“老忠实”。随着时间的推移，初始标准进行了一些小修订，也定义了越来越多的 MIB 模块，但该技术在好几年里保持不变。

As with any technology, users of SNMPv1 identified weaknesses in it and opportunities for improvement. One of the areas in which SNMPv1 was most criticized was the area of security. SNMPv1 used only a “trivial” (as RFC 3410 puts it) authentication scheme, employing a password-like construct called a community string.

> 与任何技术一样，SNMPv1 的用户也发现了它的弱点和改进机会。SNMPv1 最受批评的领域之一是安全性。SNMPv1 仅使用了一种“微不足道”（正如 RFC 3410 所称）的身份验证方案，采用了一种类似密码的结构，称为团体字符串（community string）。

The issue of security turned out to be the bone of contention that eventually led to serious problems in the development of SNMP. Some people felt that community strings were sufficient security, but many others felt it was important that better security be put into SNMP. There were many different ways proposed to add security to SNMP, but no universal agreement on how to do it. The points raised about the security weaknesses in the original SNMPv1 had some validity, as I explore in the discussion of SNMP protocol operations in Chapter 67.

> 安全性问题最终成为争论的焦点，导致 SNMP 的发展出现了严重问题。有些人认为团体字符串已经足够安全，但其他许多人认为在 SNMP 中加入更好的安全性非常重要。人们提出了许多不同的方法来为 SNMP 添加安全性，但对于如何实现却没有达成普遍共识。关于原始 SNMPv1 安全弱点所提出的观点有一定道理，我将在第 67 章讨论 SNMP 协议操作时对此进行探讨。

### SNMPsec / SNMPsec

The first attempt to add security came in the form of three standards published in July 1992 that defined a new security mechanism using logical identifiers called parties. This is sometimes called SNMP Security or SNMPsec. This method was more secure than the original SNMPv1, but SNMPsec was never widely accepted, and it is now considered historical.

> 首次添加安全性的尝试体现为 1992 年 7 月发布的三份标准，它们使用称为“方”（parties）的逻辑标识符定义了一种新的安全机制。这有时被称为 SNMP 安全或 SNMPsec。该方法比原始的 SNMPv1 更安全，但 SNMPsec 从未得到广泛接受，如今已被视为历史标准。

### SNMPv2 / SNMPv2

The idea of party-based security never went away, however. It was used as the basis of the definition of the first full revision of SNMP, when SNMP version 2 (SNMPv2) was published in RFCs 1441 through 1452 in April 1993. This new version incorporated the new security model, as well as making changes to the actual SNMP protocol operations, changes to the SMI standard (defining version 2 of SMI, SMIv2), and formalizing the concept of the Internet Standard Management Framework.

> 然而，基于方的安全理念从未消失。它被用作定义 SNMP 首次全面修订版的基础，1993 年 4 月，SNMP 第 2 版（SNMPv2）在 RFC 1441 至 1452 中发布。这个新版本纳入了新的安全模型，还对实际的 SNMP 协议操作进行了更改，修订了 SMI 标准（定义了 SMI 的第 2 版，即 SMIv2），并正式确立了互联网标准管理框架的概念。

Unfortunately, this new standard also was never universally accepted. Some people thought the whole new version was a great advance, but others took issue with the party-based security, claiming it was too complex. A great deal of debate and discussion took place over the next couple of years, as an attempt was made to get everyone on board with the new version.

> 不幸的是，这个新标准也从未得到普遍接受。有些人认为整个新版本是一大进步，但另一些人对基于方的安全机制提出异议，声称它过于复杂。在接下来的几年里，人们进行了大量的辩论和讨论，试图让所有人都接受这个新版本。

### SNMPv2 Variants / SNMPv2 变体

Acceptance of SNMPv2 never happened. Instead, different splinter groups broke off and began work on variants of SNMPv2. To prevent confusion, the original SNMPv2 became known as either SNMPv2 classic (reminiscent of the name a particular soft drink) or SNMPv2p, with the p referring to party-based security. Things got very interesting (and confusing) when the following were proposed and/or developed:

> 对 SNMPv2 的广泛接受从未发生。相反，不同的分裂团体独立出来，开始研发 SNMPv2 的变体。为了防止混淆，最初的 SNMPv2 开始被称为 SNMPv2 classic（让人想起某种特定软饮料的名称）或 SNMPv2p，其中的 p 指的是基于方的安全（party-based security）。当以下变体被提出和/或开发出来时，事情变得非常有趣（而且令人困惑）：

**SNMPv1.5** You can tell immediately that an idea is probably going to be a problem when it proposes a version number lower than a number already standardized. SNMPv1.5 was an attempt to retain the uncontroversial elements in SNMPv2p—the enhancements to the SNMP protocol and SMI—while going back to community-based security as in SNMPv1. It never became a standard itself, but became the basis of the next variant.

> **SNMPv1.5**：当一个想法提出比已经标准化的版本号还要低的版本号时，你立刻就能看出它可能会有问题。SNMPv1.5 试图保留 SNMPv2p 中没有争议的元素——即对 SNMP 协议和 SMI 的增强——同时回退到像 SNMPv1 中那样的基于团体的安全机制。它本身从未成为标准，但成为了下一个变体的基础。

**Community-Based SNMPv2 (SNMPv2c)** This is SNMPv2p modified to use community strings instead of party-based security; in essence, the same idea as SNMPv1.5, but with a more official-sounding name and a few changes. Interestingly, the standard that defines this, RFC 1901, still has an experimental status, despite the fact that SNMPv2c actually achieved some degree of commercial success, where the standard SNMPv2p did not. SNMPv2c was defined by standards RFC 1902 through 1908, which incorporate other changes, including a new version of SMI (SMIv2).

> **基于团体的 SNMPv2（SNMPv2c）**：这是修改后的 SNMPv2p，使用团体字符串而非基于方的安全机制；从本质上讲，它与 SNMPv1.5 的理念相同，但名字听起来更正式，而且做了一些改动。有趣的是，定义它的标准 RFC 1901 至今仍处于实验状态，尽管事实上 SNMPv2c 确实取得了一定程度的商业成功，而标准 SNMPv2p 却没有。SNMPv2c 由 RFC 1902 至 1908 标准定义，其中包含了其他变更，包括新版本的 SMI（SMIv2）。

**User-Based SNMPv2 (SNMPv2u)** This is an alternative security method for SNMPv2c, which is based on users rather than community strings. It is considered simpler than party-based but more secure than community-string security. It is defined by RFC 1909 and RFC 1910. It, too, is formally considered experimental.

> **基于用户的 SNMPv2（SNMPv2u）**：这是 SNMPv2c 的一种替代安全方法，它基于用户而非团体字符串。它被认为比基于方的安全机制更简单，但比团体字符串安全机制更安全。它由 RFC 1909 和 RFC 1910 定义，在正式分类上也被视为实验性标准。

**SNMPv2\*** As if all of the other variants were not enough, a well-known vendor decided to define another variant called SNMPv2\* that combined elements of SNMPv2p and SNMPv2u. This was never formally standardized. (Yes, that’s an asterisk in the name. No, there’s no footnote at the bottom of the page, so don’t bother looking for one. Yes, putting an asterisk in a name is extremely confusing. No, I don’t know how it is that marketing people get paid good money to come up with names like this.)

> **SNMPv2\***：似乎所有其他变体还不够多，一家知名厂商决定再定义另一个名为 SNMPv2\* 的变体，它结合了 SNMPv2p 和 SNMPv2u 的元素。该变体从未正式标准化。（是的，名称里确实有个星号。不，页面底部没有脚注，别费劲找了。是的，在名称里放个星号极其令人困惑。不，我也不知道市场人员怎么能拿着高薪想出这种名字。）

Now, imagine that you were a network administrator in the mid-1990s and were faced with SNMPv2p, SNMPv2c, SNMPv2u, and SNMPv2\*. Which one would you choose? Well, if you are like most people, you would choose none of the above, saying, “I think I’ll stick with SNMPv1 until these version 2 folks get their act together!” And that’s basically what happened. Some proponents of these variations promoted them, but there was never any agreement, and the result was that the success of all of the various and sundry SNMPv2s was limited. As I said, this is a classic illustration of how important universal standardization is.

> 现在，想象一下你是 20 世纪 90 年代中期的一名网络管理员，面对 SNMPv2p、SNMPv2c、SNMPv2u 和 SNMPv2\*，你会选择哪一个？嗯，如果你像大多数人一样，你会哪个都不选，而是说：“我想我还是继续用 SNMPv1 吧，等这些第 2 版的人把事情理顺再说！”而这基本上就是当时发生的事情。这些变体的一些支持者推广了它们，但始终没有达成一致，结果就是所有这些五花八门的 SNMPv2 版本所取得的成功都非常有限。正如我所说，这是一个说明统一标准化有多么重要的经典例子。

### SNMPv3 / SNMPv3

I would imagine that, at some point, everyone realized that the situation was a mess and decided enough is enough. In 1996, work began on a new approach to resolve the outstanding issues and return universality to SNMP. In 1998, SNMP version 3 (SNMPv3) was developed, which includes additional enhancements to SNMP and finally gets all the players back on the same team.

> 我想，到了某个时候，每个人都意识到局面一团糟，并决定受够了。1996 年，人们开始着手采用一种新方法来解决遗留问题，让 SNMP 重归统一。1998 年，SNMP 第 3 版（SNMPv3）开发完成，它包含了对 SNMP 的额外增强功能，终于让所有参与者重新回到了同一支队伍中。

SNMPv3 is the most current version of SNMP and is still being actively revised. One of the important changes in SNMPv3 is a more formalized way of handling different security approaches to SNMP—obviously, a lesson learned from the SNMPv2 experience.

> SNMPv3 是 SNMP 的最新版本，目前仍在积极修订中。SNMPv3 的重要变化之一是采用了一种更正式的方式来处理 SNMP 的不同安全方法——这显然是从 SNMPv2 的经历中吸取的教训。

SNMPv3 uses SNMPv2 protocol operations and its protocol data unit (PDU) message format, and the SMIv2 standard from SNMPv2 as well. SNMPv3 allows a number of different security methods to be incorporated into its architecture, and includes standards describing user-based security as defined in SNMPv2u and SNMPv2\*, as well as a new view-based access control model. It also includes additional tools to aid in the administration of SNMP.

> SNMPv3 使用 SNMPv2 协议操作及其协议数据单元（PDU）消息格式，同时也使用了来自 SNMPv2 的 SMIv2 标准。SNMPv3 允许将多种不同的安全方法纳入其架构中，并包含描述基于用户的安全（如 SNMPv2u 和 SNMPv2\* 中所定义）以及新的基于视图的访问控制模型的标准。它还包括有助于管理 SNMP 的额外工具。

## TCP/IP Internet Standard Management Framework and SNMP Standards / TCP/IP 互联网标准管理框架与 SNMP 标准

You’ve now seen that there are three different versions of the Internet Standard Management Framework. Some of these versions have different variants. Each version or variant of the Framework includes multiple modular components. Each component has one or more documents that define it. Some of these have multiple revisions. Add to that dozens of individual MIBs defined for SNMP and other support documents, and what do you have? A boatload of TCP/IP standards, that’s what. There are probably more RFCs defining parts of SNMP than any other single TCP/IP protocol or technology.

> 你现在已经看到，互联网标准管理框架有三个不同的版本，其中某些版本还有不同的变体。框架的每个版本或变体都包含多个模块化组件，每个组件由一份或多份文档定义，其中有些文档还有多个修订版。再加上为 SNMP 定义的数十个独立 MIB 以及其他支持文档，你得到的是什么？一大堆 TCP/IP 标准！定义 SNMP 各个部分的 RFC 数量，可能比任何其他单一 TCP/IP 协议或技术都要多。

It is specifically because there are so many versions and components and documents associated with SNMP that I feel it is important to keep all the standards straight. To that end, Tables 65-1 through 65-6 show the major SNMP standards for each of the versions and variants of the SNMP Framework: SNMPv1, SNMPsec, SNMPv2p, SNMPv2c, SNMPv2u, and SNMPv3. (SNMPv2\* was not standardized using the regular RFC process.) Each individual RFC defines one component of one version of the Framework.

> 正是因为与 SNMP 相关的版本、组件和文档如此之多，我觉得理清所有这些标准非常重要。为此，表 65-1 至表 65-6 列出了 SNMP 框架各个版本和变体——SNMPv1、SNMPsec、SNMPv2p、SNMPv2c、SNMPv2u 和 SNMPv3——的主要 SNMP 标准。（SNMPv2\* 未通过常规 RFC 流程进行标准化。）每一份 RFC 都定义了框架某一版本的一个组件。

The usual way that RFCs work is that when new versions of a standard are released that are direct replacements for older ones, the older ones are obsoleted by the new ones. With SNMP, due to the many versions and the controversy over the variants, this is a bit unclear. For example, the standards defining SNMPv2p are not considered by the IETF to obsolete the standards for SNMPv1, but the IETF says the standards for SNMPv2c and SNMPv2u do obsolete those of SNMPv2p.

> RFC 的通常运作方式是：当发布直接替代旧标准的新版本标准时，旧标准会被新标准废弃（obsolete）。但在 SNMP 中，由于版本众多以及围绕变体的争议，这一点有些不太清晰。例如，IETF 并不认为定义 SNMPv2p 的标准废弃了 SNMPv1 的标准，但 IETF 表示 SNMPv2c 和 SNMPv2u 的标准确实废弃了 SNMPv2p 的标准。

To keep all of this distinct, I decided to show the standards for each version or variant separately. I put the RFC numbers for obsolete RFCs only where those RFCs are for the same SNMP version or variant. For example, RFC 3410 obsoletes 2570 because they both deal with SNMPv3 and 3410 is a direct replacement for 2570. Also, there are a few cases where the name of a standard changed slightly between RFC numbers; I have shown the current name. A full, hyperlinked list of RFCs can be found at http://www.rfc-editor.org/rfc-index.html.

> 为了让所有内容保持清晰，我决定分别列出每个版本或变体的标准。仅当已废弃的 RFC 与当前 RFC 属于同一 SNMP 版本或变体时，我才列出这些已废弃的 RFC 编号。例如，RFC 3410 废弃了 RFC 2570，因为两者都涉及 SNMPv3，且 RFC 3410 是 RFC 2570 的直接替代品。此外，还有少数情况下标准的名称在不同 RFC 编号之间略有变化；我显示的是当前名称。带有超链接的完整 RFC 列表可在 http://www.rfc-editor.org/rfc-index.html 找到。

![Table 65-1: SNMP Version 1 (SNMPv1) Standards / 表 65-1：SNMP 第 1 版（SNMPv1）标准](images/table_65_1.png)

![Table 65-2: SNMP Security (SNMPsec) Standards / 表 65-2：SNMP 安全（SNMPsec）标准](images/table_65_2.png)

![Table 65-3: Party-Based SNMP Version 2 (SNMPv2p) Standards / 表 65-3：基于方的 SNMP 第 2 版（SNMPv2p）标准](images/table_65_3.png)

![Table 65-3: Party-Based SNMP Version 2 (SNMPv2p) Standards (continued) / 表 65-3：基于方的 SNMP 第 2 版（SNMPv2p）标准（续）](images/table_65_3_cont.png)

![Table 65-4: Community-Based SNMP Version 2 (SNMPv2c) Standards / 表 65-4：基于团体的 SNMP 第 2 版（SNMPv2c）标准](images/table_65_4.png)

![Table 65-5: User-Based SNMP Version 2 (SNMPv2u) Standards / 表 65-5：基于用户的 SNMP 第 2 版（SNMPv2u）标准](images/table_65_5.png)

![Table 65-6: SNMP Version 3 (SNMPv3) Standards / 表 65-6：SNMP 第 3 版（SNMPv3）标准](images/table_65_6.png)

In addition to all of the standards listed in these tables, there are dozens of supplemental RFCs that describe MIB modules and also clarify various fine points of operation related to SNMP. You can find all the MIBs in an online list of RFCs by searching for “MIB” or “SNMP.”

> 除了这些表格中列出的所有标准之外，还有数十份补充 RFC，它们描述了 MIB 模块，并澄清了与 SNMP 相关的各种运行细节。你可以通过在 RFC 在线列表中搜索“MIB”或“SNMP”来找到所有 MIB。

# Chapter 66: TCP/IP Structure of Management Information (SMI) and Management Information Bases (MIBs) / 第 66 章：TCP/IP 管理信息结构（SMI）与管理信息库（MIB）

The Internet Standard Management Framework defines three major components that describe how devices can be managed on a TCP/IP internetwork. One of these, the actual Simple Network Management Protocol (SNMP) is relatively well known, but is only part of the overall picture. SNMP describes how information is exchanged between SNMP entities, but two other components are equally important, because they describe the information itself.

> 互联网标准管理框架定义了三个主要组件，用于描述如何在 TCP/IP 互连网络上管理设备。其中之一——实际的简单网络管理协议（SNMP）——相对广为人知，但它只是整体图景的一部分。SNMP 描述了信息如何在 SNMP 实体之间交换，但另外两个组件同样重要，因为它们描述的是信息本身。

In this chapter, I describe these two important supporting elements of the TCP/IP Internet Standard Management Framework: the Management Information Base (MIB) standard that describes types of information that SNMP works with, and the Structure of Management Information (SMI) standard that specifies how MIB information is defined. Understanding these two parts of the SNMP Framework is an important initial step before we examine the actual SNMP protocol itself.

> 在本章中，我将介绍 TCP/IP 互联网标准管理框架的这两个重要支撑要素：描述 SNMP 所处理信息类型的管理信息库（MIB）标准，以及规定如何定义 MIB 信息的管理信息结构（SMI）标准。在研究实际的 SNMP 协议本身之前，理解 SNMP 框架的这两个部分是重要的第一步。

I begin with an overview description of the SMI data description language and how MIBs work. I discuss the MIB object name hierarchy and the notation used to refer to names. I also describe how MIB objects work, discussing the different object types and MIB object groups. I describe MIB concepts common to all of the versions of SNMP, and discuss both of the specific versions of SMI (SMIv1 and SMIv2) used in those SNMP versions.

> 我将从概述 SMI 数据描述语言和 MIB 的工作原理开始。我将讨论 MIB 对象名称层次结构以及用于引用名称的表示法。我还将描述 MIB 对象的工作方式，讨论不同的对象类型和 MIB 对象组。我将介绍所有版本 SNMP 通用的 MIB 概念，并讨论在这些 SNMP 版本中使用的两个特定版本的 SMI（SMIv1 和 SMIv2）。

> **[Background Information / 背景信息]** If you have not yet already read the preceding chapter describing the SNMP Internet Standard Management Framework, you should do so before proceeding here.
>
> 如果你尚未阅读上一章中关于 SNMP 互联网标准管理框架的内容，建议在继续阅读本章之前先阅读上一章。

## TCP/IP SMI and MIBs Overview / TCP/IP SMI 与 MIB 概述

The key to really understanding TCP/IP network management is to comprehend the information-oriented nature of the entire Internet Standard Management Framework (SNMP Framework). To see what I mean by this, let’s step back for a moment and consider in general terms the problem of network management, and more specifically, the problem of managing devices on a network.

> 真正理解 TCP/IP 网络管理的关键，在于领会整个互联网标准管理框架（SNMP 框架）以信息为导向（information-oriented）的本质。为了说明这一点，让我们先退一步，从总体上思考网络管理问题，更具体地说，是管理网络上设备的问题。

### SNMP’s Information-Oriented Design / SNMP 的面向信息设计

A network administrator needs to perform two basic types of actions: gather data about devices to learn how they are functioning and give commands to devices to change how they are functioning. In the simplest terms, the first category can be considered as a read operation, and the second is comparable to a write operation.

> 网络管理员需要执行两类基本操作：收集有关设备的数据以了解其运行状况，以及向设备发出命令以改变其运行方式。用最简单的话来说，第一类可以看作读操作，第二类则类似于写操作。

A classic way of implementing this functionality is to define a communication protocol. Most such protocols are command-oriented—they consist of a specific set of commands to perform the read and write operations. For example, a network management protocol might have a read command such as “report on number of hours device has been in use,” and a write command might be something like “put this device into test mode.” The network manager would control the device by giving the appropriate commands.

> 实现此功能的经典方法是定义一个通信协议。大多数此类协议都是面向命令的（command-oriented）——它们由一组用于执行读操作和写操作的特定命令组成。例如，一个网络管理协议可能包含类似“报告设备已使用的小时数”这样的读命令，以及类似“将此设备置于测试模式”这样的写命令。网络管理员通过发出相应的命令来控制设备。

A command-oriented management protocol has the advantage of simplicity, since it’s clear what the commands are for and how they are to be used. It can be reasonably well suited for use in certain environments, but it doesn’t work well on a large, heterogeneous TCP/IP internetwork. The main reason for this is that command-orientation inextricably ties the protocol to the devices being managed. Consider the following problems:

> 面向命令的管理协议具有简单的优点，因为命令的用途和使用方式非常清晰。它在某些环境中可能相当适用，但在大型、异构的 TCP/IP 互连网络中却表现不佳。主要原因在于，面向命令会将协议与被管理的设备密不可分地绑定在一起。请考虑以下问题：

- Every type of device might require a distinct set of commands. For example, the commands given to a router might need to be different than those given to a host. This would lead either to a proliferation of commands in the protocol or to inflexibility in allowing proper management of different device types.
  > 每种类型的设备可能需要一组不同的命令。例如，发送给路由器的命令可能需要与发送给主机的命令不同。这要么会导致协议中的命令数量急剧膨胀，要么会导致无法灵活、恰当地管理不同类型的设备。

- Every time a company created a new type of device, or made a unique version of a type of device, the network management protocol would need to be changed.
  > 每当某家公司创建了一种新型设备，或者为某类设备制作了独特版本时，网络管理协议都需要进行修改。

- Whenever the operation of a kind of device changed, due perhaps to a change in another protocol, the management protocol would need to be updated.
  > 每当某种设备的运行方式发生变化（例如由于另一个协议的变化）时，管理协议都需要更新。

- The protocol itself could not be easily changed without affecting a lot of hardware.
  > 在不影响大量硬件的情况下，很难轻易更改协议本身。

The solution to the problems of command-oriented management protocols is to use an information-oriented model. Instead of defining specific commands that interrogate or control devices, the devices are defined in terms of units of information that are to be exchanged between the devices and a management station. Instead of read commands and write commands, we have variables that can be read or written. Take the two examples mentioned earlier. Instead of a command like “report on a number of hours device has been in use,” the device keeps a variable called “number of hours in use,” and the network management station can read this as one of many variables, with no need for a specific protocol command. Instead of a write command called “put this device into test mode,” the device has a variable called “current mode.” The network manager can change the mode of the device to test mode by changing the value of the variable.

> 解决面向命令管理协议问题的方法是使用面向信息的模型。我们不再定义用于查询或控制设备的特定命令，而是根据要在设备与管理站之间交换的信息单元来定义设备。我们不再使用读命令和写命令，而是使用可以被读取或写入的变量。以前面提到的两个例子为例：不再使用“报告设备已使用的小时数”这样的命令，而是由设备维护一个名为“已使用小时数”的变量，网络管理站可以将其作为众多变量之一进行读取，而无需特定的协议命令。也不再使用“将此设备置于测试模式”这样的写命令，而是由设备维护一个名为“当前模式”的变量。网络管理员只需更改该变量的值，即可将设备模式切换为测试模式。

This difference may seem subtle, but it underlies every aspect of how SNMP works. I believe part of why the SNMP Framework is hard to understand is because insufficient emphasis is placed on looking at things in the “SNMP way,” which means thinking about information objects and not commands.

> 这种差异看似细微，但它奠定了 SNMP 运作方式的方方面面。我认为 SNMP 框架难以理解的部分原因，在于人们没有足够强调以“SNMP 方式”来看待问题——即从信息对象而非命令的角度去思考。

> **[Key Concept / 核心概念]** Unlike most protocols, which are command-oriented, SNMP is information-oriented. SNMP operations are implemented using objects called variables that are maintained in managed devices. Rather than issuing commands, a network management station checks the status of a device by reading variables, and controls the operation of the device by changing (writing) variables.
>
> 与大多数面向命令的协议不同，SNMP 是面向信息的。SNMP 操作通过使用维护在受管设备中的称为“变量”的对象来实现。网络管理站不是发出命令，而是通过读取变量来检查设备的状态，并通过更改（写入）变量来控制设备的运行。

### MIB and MIB Objects / MIB 与 MIB 对象

Given this backdrop, we can look at the SNMP Framework in a new light. The actual SNMP protocol itself, which we’ll examine in the next couple of chapters, has only a few, generic commands to accomplish read and write tasks. It deals with only the methods by which network management information is exchanged between SNMP agents and SNMP network management stations (NMSs), which were described in the previous chapter. The network management information is really the heart of TCP/IP network management.

> 有了这个背景，我们就可以用全新的视角来看待 SNMP 框架。我们将在接下来的几章中研究的实际 SNMP 协议本身，只有少数几个用于完成读写任务的通用命令。它只处理上一章所描述的 SNMP 代理（agent）与 SNMP 网络管理站（NMS）之间交换网络管理信息的方法。网络管理信息才是 TCP/IP 网络管理的真正核心。

So, instead of SNMP being defined in terms of commands used to control particular devices, it is defined in terms of management information variables, generally called objects. Each object describes a particular characteristic of a device. Some objects are fairly generic and are meaningful for any device on a TCP/IP network; for example, an object describing something related to the Internet Protocol (IP) itself, such as the device’s IP address. Other objects might be particular to a specific type of device; for example, a router will have objects that a regular host’s Ethernet network interface card would not.

> 因此，SNMP 不是根据用于控制特定设备的命令来定义的，而是根据管理信息变量（通常称为对象）来定义的。每个对象描述设备的某一个特定特征。有些对象相当通用，对 TCP/IP 网络上的任何设备都有意义；例如，描述与互联网协议（IP）本身相关内容的对象（如设备的 IP 地址）。其他对象可能特定于某种类型的设备；例如，路由器会拥有普通主机的以太网网卡所没有的对象。

A collection of objects used in SNMP is called a management information base, or MIB. (In fact, SNMP objects are often called MIB objects.) The first version of SNMP, SNMPv1, had a single standard that defined the entire MIB for SNMP. Newer versions provide more flexibility by using different MIB modules that define sets of variables particular to the hardware or software used by a device.

> SNMP 中使用的对象集合称为管理信息库（Management Information Base，简称 MIB）。（事实上，SNMP 对象通常就被称为 MIB 对象。）SNMP 的第一个版本 SNMPv1 使用单一标准来定义 SNMP 的整个 MIB。较新的版本则通过使用不同的 MIB 模块来提供更大的灵活性，这些模块定义了特定于设备所使用的硬件或软件的变量集合。

> **[Key Concept / 核心概念]** The management data variables in a managed device are maintained in a logical collection called a management information base (MIB). The objects in the MIB are often called MIB objects, and they are typically collected into sets called MIB modules.
>
> 受管设备中的管理数据变量维护在一个称为管理信息库（MIB）的逻辑集合中。MIB 中的对象通常称为 MIB 对象，它们一般会被归类成称为 MIB 模块的集合。

Defining objects using modules allows for significant flexibility in defining the variables that allow management of different types of devices. A device can incorporate all the MIB modules appropriate to the hardware and software it uses. For example, if you had a device using Ethernet, it would incorporate variables from the Ethernet MIB. A device using Token Ring would use the Token Ring MIB. Both devices would also use the common SNMP MIB that is used by all TCP/IP devices. Other modules might also be included as needed.

> 使用模块来定义对象，在定义用于管理不同类型设备的变量时具有极大的灵活性。设备可以包含与其所使用的硬件和软件相适配的所有 MIB 模块。例如，如果某台设备使用以太网，它就会包含来自以太网 MIB 的变量；使用令牌环（Token Ring）的设备则会使用令牌环 MIB。这两种设备也都会使用所有 TCP/IP 设备通用的 SNMP MIB。还可以根据需要包含其他模块。

> **[Note / 注意]** Due to its name, the MIB is often called a database. This is, strictly speaking, inaccurate. The MIB is a description of objects. The actual MIB in a device may be implemented as a software database, but that is not required.
>
> 由于其名称，MIB 常被称为“数据库”。严格来说，这种说法并不准确。MIB 是对对象的描述。设备中的实际 MIB 可以实现为软件数据库，但这并非强制要求。

### Defining MIB Objects: SMI / 定义 MIB 对象：SMI

The use of MIB objects solves the problem of the network management protocol being tied to the network management information. However, we must be very particular about how we define these objects. Again, the reason is the wide variety of devices that TCP/IP allows to be connected together. Each device may represent information in a different way. For all of them to communicate with each other, we need to ensure that management information is represented in a consistent manner.

> MIB 对象的使用解决了网络管理协议与网络管理信息绑定的问题。不过，我们必须非常严谨地定义这些对象。原因同样在于 TCP/IP 允许将种类繁多的设备连接在一起，而每种设备可能以不同的方式表示信息。为了让它们之间能够相互通信，我们需要确保管理信息以一致的方式进行表示。

The part of the SNMP Framework that ensures the universality of MIB objects is the Structure of Management Information (SMI) standard. SMI defines the rules for how MIB objects and MIB modules are constructed. In SMI, MIB objects are described using a precise set of definitions based on a data description language called the ISO Abstract Syntax Notation 1 (ASN.1) standard.

> SNMP 框架中用于确保 MIB 对象通用性的部分是管理信息结构（Structure of Management Information，简称 SMI）标准。SMI 定义了构建 MIB 对象和 MIB 模块的规则。在 SMI 中，MIB 对象使用一套基于 ISO 抽象语法表示法 1（ASN.1）数据描述语言标准的精确定义来描述。

In essence, we really have three levels of abstraction in SNMP. The actual SNMP protocol moves values that represent the state of management devices. The MIB defines what these variables are. And the SMI defines how the variables in the MIB are themselves defined.

> 从本质上讲，SNMP 中实际上有三个抽象层次：实际的 SNMP 协议传输代表受管设备状态的数值；MIB 定义这些变量是什么；而 SMI 定义 MIB 中的变量本身该如何定义。

There are two main SMI standards. The original, SMIv1, was part of the first SNMP Framework, SNMPv1, defined in RFC 1155. It sets out the basic rules for MIBs and MIB variables. The second, SMIv2, was defined as part of SNMPv2p in RFC 1442 and further updated in RFC 2578, part of SNMPv3. It is similar to the earlier version, but defines more object types, as well as the structure of MIB modules.

> 主要的 SMI 标准有两个。最初的 SMIv1 是第一个 SNMP 框架 SNMPv1 的一部分，定义于 RFC 1155 中，它规定了 MIB 和 MIB 变量的基本规则。第二个是 SMIv2，最初作为 SNMPv2p 的一部分定义于 RFC 1442 中，后来又在 SNMPv3 的组成部分 RFC 2578 中得到进一步更新。它与早期版本相似，但定义了更多的对象类型以及 MIB 模块的结构。

These SMI standards are responsible for defining the following important information elements in SNMP:

> 这些 SMI 标准负责定义 SNMP 中以下重要的信息要素：

- The general characteristics associated with all MIB objects—the standard way by which all MIB objects are described
  > 与所有 MIB 对象相关的通用特征——即描述所有 MIB 对象的标准方式

- The different types of MIB objects that can be created, such as integers, strings, and more complex data types
  > 可以创建的不同类型的 MIB 对象，例如整数、字符串以及更复杂的数据类型

- A hierarchical structure for naming MIB objects, so they can be addressed in a consistent manner without names overlapping
  > 用于命名 MIB 对象的层次结构，以便能够以一致的方式对其进行寻址而不致名称重叠

- The information associated with each MIB module
  > 与每个 MIB 模块相关的信息

> **[Key Concept / 核心概念]** The Structure of Management Information (SMI) standard is responsible for defining the rules for how MIB objects are structured, described, and organized. SMI allows dissimilar devices to communicate by ensuring that they use a universal data representation for all management information.
>
> 管理信息结构（SMI）标准负责定义 MIB 对象的结构化、描述和组织规则。SMI 通过确保所有管理信息使用通用的数据表示方式，使异构设备能够相互通信。

## TCP/IP MIB Objects, Object Characteristics, and Object Types / TCP/IP MIB 对象、对象特征与对象类型

As explained in the previous sections, the SNMP Framework is designed to facilitate the exchange of management information. The MIB defines a device’s management information and contains a number of variables called MIB objects, also called managed objects. These objects are defined according to the rules set out in the SMI standard.

> 如前几节所述，SNMP 框架旨在促进管理信息的交换。MIB 定义设备的管理信息，并包含许多称为 MIB 对象（也称受管对象）的变量。这些对象是根据 SMI 标准中规定的规则来定义的。

The best place to begin looking at MIB objects is by examining the SMI rules that define them. As I mentioned earlier in this chapter, two different versions of SMI have been created: SMIv1 as part of the original SNMP, and SMIv2 as part of SNMPv2 and SNMPv3. The two are similar in terms of how MIB objects are described, but SMIv2 allows more information to be associated with each object.

> 了解 MIB 对象的最佳起点是研究定义它们的 SMI 规则。正如我在本章前面提到的，目前已创建了两个不同版本的 SMI：作为原始 SNMP 一部分的 SMIv1，以及作为 SNMPv2 和 SNMPv3 一部分的 SMIv2。两者在描述 MIB 对象的方式上非常相似，但 SMIv2 允许为每个对象关联更多信息。

### MIB Object Characteristics / MIB 对象特征

Just as a typical protocol uses a field format for specifying the content of messages sent between devices using the protocol, SMI uses a format that specifies the fundamental characteristics of each MIB object. The most basic of these are five mandatory characteristics defined in SMIv1. These are also used in SMIv2, but a couple of names were changed, and the possible values for some of the fields were modified as well. An MIB object may have the following characteristics (see Figure 66-1):

> 正如典型协议使用字段格式来指定设备间发送的报文内容一样，SMI 也使用一种格式来指定每个 MIB 对象的基本特征。其中最基础的是 SMIv1 中定义的五个必选特征。SMIv2 中也使用了这些特征，不过更改了其中几个名称，并修改了部分字段的可选值。一个 MIB 对象可以具有以下特征（见图 66-1）：

**Object Name** Each object has a name that serves to uniquely identify it. Actually, that’s not entirely true. Each object has two names: a textual name called an object descriptor and a numeric object identifier, which indicates the object’s place in the MIB object name hierarchy. We’ll explore these names and how they are used shortly.

> **对象名称（Object Name）** 每个对象都有一个用于唯一标识它的名称。其实这种说法也不完全准确——每个对象实际上有两个名称：一个是称为对象描述符（object descriptor）的文本名称，另一个是用于指示该对象在 MIB 对象名称层次结构中位置的数字对象标识符（object identifier）。我们稍后将探讨这些名称及其用法。

**Syntax** Defines the object’s data type and the structure that describes it. This attribute is very important because it defines the data type of information that the object contains. There are two basic categories of data types allowed:

> **语法（Syntax）** 定义对象的数据类型以及描述它的结构。此属性非常重要，因为它规定了对象所包含信息的数据类型。允许的数据类型有两个基本类别：

- Regular data types are single pieces of information, of the type we are used to dealing with on a regular basis, such as integers and strings. These are called base types in SMIv2. SMIv1 differentiates between primitive types like integers defined in ASN.1, and defined types that are special forms of primitive types that are still single pieces of information but with certain special meaning attached to how they are used. SMIv2 doesn’t use those two terms.
  > 常规数据类型（Regular data types）是单一的信息项，即我们平时经常处理的类型，例如整数和字符串。这些在 SMIv2 中称为基本类型（base types）。SMIv1 区分了 ASN.1 中定义的整数等原始类型（primitive types），以及定义类型（defined types）——后者是原始类型的特殊形式，虽然仍是单一的信息项，但在使用方式上被赋予了某些特定含义。SMIv2 不再使用这两个术语。

- Tabular data types are collections of multiple data elements. They may take the form of a list of base types or a table of base types. For example, a table of integers could be constructed to represent a set of values. In SMIv1, these are called constructor types; in SMIv2 they are conceptual tables. They can be accessed using special SNMP mechanisms designed for reading tables. See the topic on SNMP table traversal for more on tables.
  > 表格数据类型（Tabular data types）是多个数据元素的集合。它们可以表现为基本类型的列表或基本类型的表。例如，可以构建一个整数表来表示一组值。在 SMIv1 中，这些被称为构造类型（constructor types）；在 SMIv2 中，它们被称为概念表（conceptual tables）。可以使用专为读取表而设计的特殊 SNMP 机制来访问它们。有关表的更多信息，请参阅关于 SNMP 表遍历的主题。

**Access (Max-Access in SMIv2)** This field defines the ways that an SNMP application will normally use the object. In SMIv1, there are four different possible values: read-only, read-write, write-only, and not-accessible. In SMIv2 there are five values, which are described as a hierarchy of sorts. SMIv2 calls this characteristic Max-Access (maximum access) to make it explicit that higher access levels include the lower levels as well. For example, an object with read-create access can also be used in any of the modes below it, such as read-write, but not vice versa. The following are the five SMIv2 access values, in decreasing order of access (note that write-only has been removed in SMIv2):

> **访问权限（Access，SMIv2 中称为 Max-Access）** 此字段定义 SNMP 应用程序通常使用该对象的方式。在 SMIv1 中，有四种可能的值：read-only（只读）、read-write（读写）、write-only（只写）和 not-accessible（不可访问）。在 SMIv2 中有五个值，它们被描述为某种层次结构。SMIv2 将此特征称为 Max-Access（最大访问权限），以明确表示更高的访问级别也包含较低的级别。例如，具有 read-create 访问权限的对象也可以在其下的任何模式（如 read-write）中使用，反之则不然。以下是 SMIv2 的五个访问值，按访问权限从高到低排列（注意 SMIv2 中已移除了 write-only）：

- read-create (object can be read, written, or created)
  > read-create（对象可读取、写入或创建）

- read-write (object can be read or written)
  > read-write（对象可读取或写入）

- read-only (object can only be read)
  > read-only（对象只能读取）

- accessible-for-notify (object can be used only using SNMP notification or SNMP traps)
  > accessible-for-notify（对象只能通过 SNMP 通知或 SNMP 陷阱使用）

- not-accessible (used for special purposes)
  > not-accessible（用于特殊目的）

**Status** Indicates the currency of the object definition. In SMIv1 there are three values: mandatory, optional, and obsolete. In SMIv2, the first two are combined into simply current, meaning a current definition. The value obsolete is retained, and deprecated is added, meaning the definition is obsolete but maintained for compatibility.

> **状态（Status）** 指示对象定义的时效性。在 SMIv1 中有三个值：mandatory（必选）、optional（可选）和 obsolete（废弃）。在 SMIv2 中，前两者合并为简单的 current（当前），表示当前有效的定义。obsolete 值被保留，同时新增了 deprecated（已弃用），表示该定义已过时但为了兼容性而保留。

**Definition (Description in SMIv2)** A textual description of the object.

> **定义（Definition，SMIv2 中称为 Description）** 对该对象的文本描述。

**Optional Characteristics** SMIv2 adds the following optional characteristics that may appear in the definition of an object:

> **可选特征（Optional Characteristics）** SMIv2 添加了以下可能出现在对象定义中的可选特征：

- Units is a textual description of the units associated with the object.
  > Units 是与该对象关联的单位的文本描述。

- Reference is a text cross-reference to a related document or other information relevant to the object.
  > Reference 是指向相关文档或其他与该对象有关信息的文本交叉引用。

- Index is a value used to define objects that are actually more complex rows of other objects.
  > Index 是用于定义实际上属于其他对象更复杂行的对象的值。

- Augments is an alternative to the Index field.
  > Augments 是 Index 字段的替代项。

- DefVal defines an acceptable default value for the object.
  > DefVal 定义该对象的可接受默认值。

> **[Key Concept / 核心概念]** Each management information variable, called an MIB object, has associated with it five key attributes: its name, syntax, maximum access, status, and definition. It may also have a number of optional characteristics.
>
> 每个管理信息变量（即 MIB 对象）都关联有五个关键属性：名称、语法、最大访问权限、状态和定义。它还可以具有若干可选特征。

![Figure 66-1: SNMP management information base (MIB) / 图 66-1：SNMP 管理信息库（MIB）](images/fig_66_1.png)

*Figure 66-1: SNMP management information base (MIB) — This diagram shows an SNMP MIB containing N MIB objects. Each object has five mandatory characteristics and a variable number of optional characteristics.*

> *图 66-1：SNMP 管理信息库（MIB）——该图展示了一个包含 N 个 MIB 对象的 SNMP MIB。每个对象具有五个必选特征和数量不等的可选特征。*

### SMI Data Types / SMI 数据类型

Table 66-1 shows the regular data types supported for objects in both SMIv1 and SMIv2. (The names with 32 in them are the ones used in SMIv2; they were changed to make the type’s bit size explicit.) The first five entries in the table are primitive types; the rest are defined types, using the SMIv1 terminology.

> 表 66-1 显示了 SMIv1 和 SMIv2 中对象所支持的常规数据类型。（名称中带有 32 的是 SMIv2 使用的名称，更改是为了明确类型的位宽。）按 SMIv1 的术语，表中前五项是原始类型，其余是定义类型。

![Table 66-1: SNMP SMI Regular Data Types / 表 66-1：SNMP SMI 常规数据类型](images/table_66_1.png)

![Table 66-1: SNMP SMI Regular Data Types (continued) / 表 66-1：SNMP SMI 常规数据类型（续）](images/table_66_1_cont.png)

In addition to the types shown in Table 66-1, other defined types are also created to indicate more specific semantics for a particular data type. These are called textual conventions and are described in RFC 2579 for SMIv2. For example, a type called TimeStamp is the same as TimeTicks. However, seeing an object using the former rather than the latter makes it more clear that the variable is representing a particular timestamp value. Another is called TimeInterval, which is also just an integer underneath its name, but conveys a different interpreted meaning.

> 除了表 66-1 中显示的类型外，还创建了其他定义类型，以指示特定数据类型的更具体语义。这些类型称为文本约定（textual conventions），在 RFC 2579 中针对 SMIv2 进行了描述。例如，名为 TimeStamp 的类型与 TimeTicks 相同。然而，看到某个对象使用前者而非后者，可以更清楚地表明该变量表示的是一个特定的时间戳值。另一个例子是 TimeInterval，它在名称底层也只是一个整数，但传达了不同的解释含义。

If all of this seems very confusing to you, note that this description is actually a significant simplification of SMI’s object definitions. Check out Listing 66-1, which shows an object definition from RFC 3418, using SMIv2.

> 如果这一切看起来非常令人困惑，请注意上述描述实际上已经对 SMI 的对象定义做了大幅简化。请看清单 66-1，它展示了 RFC 3418 中使用 SMIv2 编写的一个对象定义。

```
sysLocation OBJECT-TYPE
    SYNTAX DisplayString (SIZE (0..255))
    MAX-ACCESS read-write
    STATUS current
    DESCRIPTION "The physical location of this node
        (e.g., 'telephone closet, 3rd floor'). If the location
        is unknown, the value is the zero-length string."
    ::= { system 6 }
```

*Listing 66-1: Example SNMP SMIv2 object definition*

> *清单 66-1：SNMP SMIv2 对象定义示例*

Note that DisplayString is a textual convention for a displayed text string. The last part, `{ system 6 }`, will be explained in the next section.

> 请注意，DisplayString 是用于可显示文本字符串的文本约定。最后一部分 `{ system 6 }` 将在下一节中进行解释。

## TCP/IP MIB Object Descriptors and Identifiers and the Object Name Hierarchy / TCP/IP MIB 对象描述符、标识符与对象名称层次结构

Of the many MIB object characteristics, only one is sufficiently interesting that it really deserves its own exposition. Or perhaps I should say that only one is sufficiently complicated to require further explanation. This is the object name, part of the larger naming system used for MIB objects.

> 在众多 MIB 对象特征中，只有一个足够有趣，值得单独展开说明。或者也许我应该说，只有一个足够复杂，需要进一步解释。这就是对象名称，它是用于 MIB 对象的更庞大命名系统的一部分。

Each MIB object actually has two names: an object descriptor and an object identifier.

> 每个 MIB 对象实际上都有两个名称：对象描述符（object descriptor）和对象标识符（object identifier）。

### Object Descriptors / 对象描述符

The object descriptor is a conventional text name that provides a user-friendly handle to refer to the object. The name is assigned based on the particular MIB object group in which the object is located. In the previous example, `sysLocation` is the object descriptor for that MIB object. I describe these names in greater detail later in this chapter, when I discuss MIB modules and object groups.

> 对象描述符是一个常规的文本名称，为引用该对象提供了对用户友好的句柄。该名称是根据对象所在的特定 MIB 对象组分配的。在前面的例子中，`sysLocation` 就是该 MIB 对象的对象描述符。在本章后面讨论 MIB 模块和对象组时，我将更详细地介绍这些名称。

### Object Identifiers / 对象标识符

Text names are convenient, but they are generally unstructured. There are at present more than 10,000 different MIB objects, and even if each has a distinct text name, a huge collection of such names doesn’t help us to manage these objects and see how they are related. For this, we need a more structured approach to categorizing and naming objects.

> 文本名称很方便，但通常是非结构化的。目前有超过 10,000 个不同的 MIB 对象，即使每个对象都有一个不同的文本名称，如此庞大的名称集合也无助于我们管理这些对象并了解它们之间的关系。为此，我们需要一种更具结构化的方法来对对象进行分类和命名。

This problem is similar to another problem that you may recall reading about: the problem of how to assign names on the Internet. Originally, names for hosts were simple, flat names, but this quickly grew unwieldy. The DNS hierarchical name space (see Chapter 53) allows every device to be arranged into a single hierarchical tree structure. The name of the device can be formed by traversing the tree from the top down to the location of the device, listing the labels traversed separated by dots. For example, the web server of The PC Guide is at http://www.pcguide.com.

> 这个问题与你可能记得读过的另一个问题很相似：如何在互联网上分配名称。最初，主机名是简单的扁平名称，但这很快就变得难以管理。DNS 层次化命名空间（见第 53 章）允许将每台设备安排到单一的层次树结构中。可以通过从树的顶部向下遍历到设备所在位置，并用点号分隔沿途经过的标签来形成设备名称。例如，The PC Guide 的 Web 服务器位于 http://www.pcguide.com。

This same concept is used to organize MIB objects in SNMP. A single, universal hierarchy that contains all MIB objects is used. It is hierarchical in nature, and it is split into levels from the most general to the most specific. Each object has a particular place in the hierarchy.

> 同样的概念也被用于在 SNMP 中组织 MIB 对象。SNMP 使用一个包含所有 MIB 对象的单一、通用的层次结构。它本质上是分层的，从最通用到最具体划分为多个级别。每个对象在层次结构中都有一个特定的位置。

There is an important difference between the MIB name hierarchy and the DNS one: the MIB name hierarchy is even more universal than the one for DNS. The entire subtree of all MIB objects is just one branch of the full, international object hierarchy maintained by the International Organization for Standardization (ISO) and the International Telecommunication Union (ITU). This object identification hierarchy is so general that it can contain a name for every object or variable in use by any technology in the entire world (and possibly other planets or solar systems).

> MIB 名称层次结构与 DNS 层次结构之间有一个重要区别：MIB 名称层次结构比 DNS 的层次结构更加通用。所有 MIB 对象的整个子树只是国际标准化组织（ISO）和国际电信联盟（ITU）维护的完整国际对象层次结构中的一个分支。这个对象标识层次结构非常通用，它可以为全世界（甚至可能是其他行星或太阳系）中任何技术所使用的每一个对象或变量提供名称。

The reason for my jocularity will become apparent in a moment. Suffice it to say that this object tree is enormous. Each node in this tree is identified with both a label and an integer. The labels are for descriptive purposes. Object (or subtree) identifiers are formed by listing the numbers in sequence from the top of the tree down to the node, separated by dots. SNMP doesn’t reverse the order of the labels the way DNS does, however. They are listed top-down from left to right. (The text labels can be used for names, too, but they are not because they would get very long due to how deep the tree structure is.)

> 我刚才开玩笑的原因一会儿就会明了。简而言之，这棵对象树极其庞大。树中的每个节点都同时用一个标签和一个整数来标识。标签用于描述目的。对象（或子树）标识符是通过从树的顶部向下到该节点，依次列出数字并用点号分隔来形成的。不过，SNMP 不像 DNS 那样颠倒标签的顺序，而是自上而下、从左到右排列。（文本标签也可以用作名称，但通常不这样做，因为树结构太深，会导致名称变得非常长。）

> **[Key Concept / 核心概念]** SNMP MIB objects have two names. The first is a text object descriptor, which provides a means of addressing the object in a way that is familiar and easy for humans. The second is the object identifier, which consists of a sequence of integers that specifies the location of the object in the global object hierarchy maintained by the international standards bodies ISO and ITU.
>
> SNMP MIB 对象有两个名称。第一个是文本形式的对象描述符，它提供了一种人类熟悉且易于使用的对象寻址方式。第二个是对象标识符，它由一串整数组成，用于指定该对象在国际标准机构 ISO 和 ITU 维护的全局对象层次结构中的位置。

### Structure of the MIB Object Name Hierarchy / MIB 对象名称层次结构的结构

Let’s explore how the MIB object tree is structured, and more important, how SNMP MIB objects fit into it. Figure 66-2 illustrates the global object name hierarchy and SNMP MIB hierarchies.

> 让我们来探究 MIB 对象树的结构，以及更重要的是，SNMP MIB 对象如何融入其中。图 66-2 展示了全局对象名称层次结构和 SNMP MIB 层次结构。

![Figure 66-2: Global object name hierarchy and SNMP MIB hierarchies / 图 66-2：全局对象名称层次结构与 SNMP MIB 层次结构](images/fig_66_2.png)

*Figure 66-2: Global object name hierarchy and SNMP MIB hierarchies — This diagram shows the object name hierarchy defined by ISO and CCITT (ITU) to allow all types of objects to be universally represented. The path within this larger tree to the tree branches relevant to SNMP can be found by following the shaded boxes. The two subtrees used for SNMP are shown as the hatched boxes under internet(1). Each contains its own substructure (some of which is illustrated here) defining thousands of different MIB objects. The branch on the left side is used for generic MIB objects and the one on the right for private ones. A separate hierarchy is also defined for SNMPv2.*

> *图 66-2：全局对象名称层次结构与 SNMP MIB 层次结构——该图展示了由 ISO 和 CCITT（ITU）定义的对象名称层次结构，用于通用地表示所有类型的对象。沿着阴影方框可以找到这棵大树中通向与 SNMP 相关分支的路径。用于 SNMP 的两个子树在 internet(1) 下显示为斜线填充方框。每个子树都包含其自身的子结构（此处展示了其中一部分），定义了数千个不同的 MIB 对象。左侧的分支用于通用 MIB 对象，右侧的分支用于私有 MIB 对象。此外还为 SNMPv2 定义了一个单独的层次结构。*

The tree’s root has no label, and has three children:

> 该树的根节点没有标签，有三个子节点：

- `ccitt(0)` for ITU (formerly the CCITT) standards (also seen as `itu(0)`).
  > `ccitt(0)` 用于 ITU（原 CCITT）标准（有时也写作 `itu(0)`）。

- `iso(1)` for ISO standards.
  > `iso(1)` 用于 ISO 标准。

- `joint-iso-ccitt(2)` for joint standards (also seen as `joint-iso-itu(2)`).
  > `joint-iso-ccitt(2)` 用于联合标准（有时也写作 `joint-iso-itu(2)`）。

Following the `iso(1)` node, we see the following at the next several levels:

> 沿着 `iso(1)` 节点向下，在接下来的几个层级中可以看到以下内容：

- Within `iso(1)`, the ISO has created a subtree for use by other organizations, called `org(3)`.
  > 在 `iso(1)` 下，ISO 创建了一个供其他组织使用的子树，名为 `org(3)`。

- Within `org(3)`, there is a subtree for the United States Department of Defense (which, as you may recall, was the originator of the Internet): `dod(6)`.
  > 在 `org(3)` 下，有一个供美国国防部（你可能记得，它是互联网的发源地）使用的子树：`dod(6)`。

- Within `dod(6)`, there is a subtree called `internet(1)`.
  > 在 `dod(6)` 下，有一个名为 `internet(1)` 的子树。

Everything we work with in SNMP is under this one very specific subtree: `1.3.6.1`, which if we used the text labels would be `iso.org.dod.internet`. Within this part of the name space, there are six subtrees below:

> 我们在 SNMP 中处理的所有内容都位于这个非常具体的子树之下：`1.3.6.1`，如果使用文本标签表示则是 `iso.org.dod.internet`。在该命名空间的这一部分之下，有六个子树：

- `directory(1)` is reserved for future use by ISO.
  > `directory(1)` 保留供 ISO 将来使用。

- `mgmt(2)` is the primary subtree where MIB objects are located. This is `1.3.6.1.2`. It contains a subtree called `mib(1)`, which is `1.3.6.1.2.1`. When MIB-II was created, a subtree called `mib-2(1)` was created using the same number, `1.3.6.1.2.1`.
  > `mgmt(2)` 是 MIB 对象所在的主要子树，编号为 `1.3.6.1.2`。它包含一个名为 `mib(1)` 的子树，编号为 `1.3.6.1.2.1`。创建 MIB-II 时，使用相同的编号 `1.3.6.1.2.1` 创建了一个名为 `mib-2(1)` 的子树。

- `experimental(3)` contains objects used for standards under development. This is `1.3.6.1.3`.
  > `experimental(3)` 包含用于正在开发中的标准的对象，编号为 `1.3.6.1.3`。

- `private(4)` is used for objects defined by private companies. This node, `1.3.6.1.4`, has a subtree called `enterprise(1)`, which is `1.3.6.1.4.1`.
  > `private(4)` 用于私有公司定义的对象。该节点 `1.3.6.1.4` 有一个名为 `enterprise(1)` 的子树，编号为 `1.3.6.1.4.1`。

- `security(5)` is reserved for security use.
  > `security(5)` 保留供安全用途使用。

- `snmpV2(6)` defines objects used specifically for SNMP version 2.
  > `snmpV2(6)` 定义专用于 SNMP 第 2 版本的对象。

So, what’s the bottom line of all this? Well, basically all MIB module objects are named within one of these two branches of the overall object tree:

> 那么，这一切的要点是什么呢？嗯，基本上所有 MIB 模块对象都在整个对象树的以下两个分支之一中命名：

**Regular MIB Objects** These are in the `mib(1)` subtree under `mgmt(2)`: `1.3.6.1.2.1`.

> **常规 MIB 对象（Regular MIB Objects）** 这些对象位于 `mgmt(2)` 下的 `mib(1)` 子树中：`1.3.6.1.2.1`。

**Private MIB Objects** These are in the `enterprise(1)` subtree under `private(4)`, which is `1.3.6.1.4.1`. For example, within `enterprise(1)`, there is an entry `cisco(9)` for Cisco Systems. So all Cisco-specific MIB objects start with `1.3.6.1.4.1.9`.

> **私有 MIB 对象（Private MIB Objects）** 这些对象位于 `private(4)` 下的 `enterprise(1)` 子树中，即 `1.3.6.1.4.1`。例如，在 `enterprise(1)` 下有一个用于思科系统（Cisco Systems）的条目 `cisco(9)`。因此，所有思科专有的 MIB 对象都以 `1.3.6.1.4.1.9` 开头。

Clear as mud, right? Why didn’t they just make a separate hierarchy where “mib” was at the top instead of six levels deep? How dare you even suggest such a thing? Don’t you understand the importance of global standards?

> 就像一团浆糊一样清楚，对吧？为什么他们不直接创建一个把“mib”放在顶层的单独层次结构，而要把它埋在六层之下呢？你怎么敢提出这种建议！难道你不懂全球标准的重要性吗？

All facetiousness aside, this name hierarchy is a bit cumbersome to deal with (okay, more than a bit), but it does allow us to keep MIB objects organized in a sensible way. Within the `1.3.6.1.2.1` subtree, we find most of the regular MIB objects used in SNMP. Each subtree within `1.3.6.1.2.1` corresponds to one of the regular SNMP object groups or a particular MIB module.

> 玩笑归玩笑，这个名称层次结构处理起来确实有点繁琐（好吧，不止一点），但它确实使我们能够以合理的方式保持 MIB 对象的有序组织。在 `1.3.6.1.2.1` 子树中，我们可以找到 SNMP 中使用的大多数常规 MIB 对象。`1.3.6.1.2.1` 中的每个子树都对应于一个常规 SNMP 对象组或特定的 MIB 模块。

> **[Key Concept / 核心概念]** All MIB objects have object identifiers that fit within two branches of the global object hierarchy. Regular MIB objects (which are not vendor-specific) fit in the `mib(1)` subtree under `mgmt(2)`: `1.3.6.1.2.1`. Private objects, which can be created by a hardware vendor to assist in managing that vendor’s products, are in the `enterprise(1)` subtree under `private(4)`, which is `1.3.6.1.4.1`.
>
> 所有 MIB 对象的对象标识符都位于全局对象层次结构的两个分支内。常规 MIB 对象（非厂商专用）位于 `mgmt(2)` 下的 `mib(1)` 子树中：`1.3.6.1.2.1`。可由硬件厂商创建以协助管理其产品的私有对象，则位于 `private(4)` 下的 `enterprise(1)` 子树中，即 `1.3.6.1.4.1`。

### Recursive Definition of MIB Object Identifiers / MIB 对象标识符的递归定义

An object is given a text object descriptor by putting its name at the start of the object, as shown in Listing 66-1, but the definition of numeric object identifiers is, again, more complex. It is done by defining only the number of the object within its particular subtree. This means the object identifiers are defined recursively (one based on another) and are not explicitly stated for each object. This is syntactically precise, but makes it hard to see at a glance what the number is for any particular object.

> 如清单 66-1 所示，通过将名称放在对象定义的开头，对象就被赋予了一个文本对象描述符，但数字对象标识符的定义则又复杂一些。它只定义对象在其特定子树内的编号。这意味着对象标识符是递归定义的（一个基于另一个），而不会为每个对象显式写出完整编号。这在语法上很精确，但让人难以一眼看出某个特定对象的编号是什么。

Consider again the example in Listing 66-1. For this object, `sysLocation` is the object descriptor and `{ system 6 }` is the object identifier. This means it is object number 6 within the node `system`, which is in turn defined as `{ mib-2 1 }`—it is the first node within the `mib-2` subtree. Since `mib-2` is `1.3.6.1.2.1`, as noted in the previous section, this means `system` is `1.3.6.1.2.1.1` and `sysLocation` is `1.3.6.1.2.1.1.6`.

> 再来看清单 66-1 中的例子。对于这个对象，`sysLocation` 是对象描述符，`{ system 6 }` 是对象标识符。这意味着它是 `system` 节点下的第 6 号对象，而 `system` 本身又被定义为 `{ mib-2 1 }`——它是 `mib-2` 子树中的第 1 个节点。如上一节所述，由于 `mib-2` 是 `1.3.6.1.2.1`，这意味着 `system` 是 `1.3.6.1.2.1.1`，而 `sysLocation` 是 `1.3.6.1.2.1.1.6`。

## TCP/IP MIB Modules and Object Groups / TCP/IP MIB 模块与对象组

The MIB contains the collection of MIB objects that describe the characteristics of a device using the SNMP Framework. When SNMP was first created, there were not that many objects in the MIB. Furthermore, they were mostly generic objects that applied fairly universally to TCP/IP devices as a whole. In fact, most of the MIB objects were variables related to the operation of TCP/IP protocols such as IP, the Transmission Control Protocol (TCP), and the Internet Control Message Protocol (ICMP).

> MIB 包含一组 MIB 对象，这些对象描述使用 SNMP 框架的设备的特征。SNMP 刚创建时，MIB 中的对象并不多。此外，它们大多是通用对象，相当普遍地适用于整个 TCP/IP 设备。事实上，大多数 MIB 对象都是与 TCP/IP 协议（如 IP、传输控制协议（TCP）和互联网控制报文协议（ICMP））运行相关的变量。

For this reason, at first, a single document defined “the” MIB for SNMP. The first of these documents was RFC 1066, part of the initial SNMPv1 specification. It was then revised in RFC 1156. In RFC 1158, a second version of the MIB, MIB II, was defined, which was essentially the same but made a few changes.

> 出于这个原因，最初是由一份单一文档来定义 SNMP 的“那个” MIB。这类文档中的第一份是 RFC 1066，它是最初 SNMPv1 规范的一部分。随后在 RFC 1156 中对其进行了修订。在 RFC 1158 中定义了 MIB 的第二个版本——MIB II，它本质上基本相同，但做了一些改动。

### The Organization of MIB Objects into Object Groups / 将 MIB 对象组织为对象组

The number of MIB objects defined in the early MIB standards was relatively small. However, there were still several dozen of them, and it was recognized from the start that more would be created in time. To help organize the objects in a logical way, they were arranged into object groups. These groups serve the purpose of separating the objects and defining how they should be given object identifiers in the overall object name hierarchy.

> 早期 MIB 标准中定义的 MIB 对象数量相对较少。然而，仍然有几十个之多，而且从一开始人们就认识到，随着时间的推移还会创建更多的对象。为了以合乎逻辑的方式组织这些对象，它们被编排成了对象组（object groups）。这些组的目的是将对象分开，并定义它们在整个对象名称层次结构中应该如何分配对象标识符。

Each group has associated with it three important pieces of information:

> 每个组都关联有三条重要信息：

**Group Name** This is a name that is used as a text label in the object identification tree described earlier in this chapter (see Figure 66-2). These objects are all located within the `iso.org.dod.internet.mgmt.mib` subtree. So, for example, the group `system` would be `iso.org.dod.internet.mgmt.mib.system`.

> **组名（Group Name）** 这是在本章前面描述的对象标识树（见图 66-2）中用作文本标签的名称。这些对象都位于 `iso.org.dod.internet.mgmt.mib` 子树中。因此，例如 `system` 组就是 `iso.org.dod.internet.mgmt.mib.system`。

**Group Number** This number corresponds to the group name used for making numeric identifiers from the object name tree. For example, the group `system` has the number 1, and so the group’s object identifier is `1.3.6.1.2.1.1`. All objects in that group will be under that tree; for example, `sysUpTime` is `1.3.6.1.2.1.1.3`.

> **组编号（Group Number）** 该编号与组名相对应，用于从对象名称树生成数字标识符。例如，`system` 组的编号为 1，因此该组的对象标识符是 `1.3.6.1.2.1.1`。该组中的所有对象都将位于该树下；例如，`sysUpTime` 是 `1.3.6.1.2.1.1.3`。

**Group Code** This is a text label that may be the same as the group name or may be an abbreviation. It is used as a prefix in making object descriptors (the text names of objects). For example, for the group `system`, the code is `sys`, and so an object in this group is `sysUpTime`.

> **组代码（Group Code）** 这是一个文本标签，可以与组名相同，也可以是其缩写。它用作生成对象描述符（即对象的文本名称）时的前缀。例如，对于 `system` 组，组代码是 `sys`，因此该组中的一个对象是 `sysUpTime`。

Table 66-2 shows the eight generic SNMP groups defined in RFC 1158, along with their codes, names, and numbers.

> 表 66-2 显示了 RFC 1158 中定义的通用 SNMP 组及其代码、名称和编号。（注：原文写“eight”，实际表 66-2 中列出了 11 个组。）

![Table 66-2: SNMP Generic MIB Object Groups / 表 66-2：SNMP 通用 MIB 对象组](images/table_66_2.png)

All of the groups in this table are fairly generic, and with the exception of the one about EGP, apply to pretty much every TCP/IP system using SNMP. (The mention of EGP, a routing protocol now considered obsolete, shows the age of this list.) The first five groups and the last one are mandatory for all systems. The others are used only by devices that use the indicated protocols or functions.

> 该表中的所有组都相当通用，除了关于 EGP 的那个组之外，几乎适用于每一个使用 SNMP 的 TCP/IP 系统。（这里提到 EGP——一种现已被认为过时的路由协议——反映出这份列表的年代久远。）前五个组和最后一个组对所有系统都是必选的，其余组仅由使用相应协议或功能的设备使用。

### MIB Modules / MIB 模块

What’s most conspicuous about the object groups listed in Table 66-2 is the groups that are not included. There are no groups for most of the other TCP/IP protocols, nor any for variables that might be needed for specific hardware types. For example, most hosts will have a network card in them using a layer 2 protocol like Ethernet or Token Ring. How does a manager check or control the operation of this hardware? What about newer routing protocols like Open Shortest Path First (OSPF) or Border Gateway Protocol (BGP)? How about objects related to running the Domain Name System (DNS)?

> 表 66-2 中列出的对象组最显眼的地方在于那些未包含在内的组。其中没有大多数其他 TCP/IP 协议对应的组，也没有特定硬件类型可能需要的变量对应的组。例如，大多数主机都会有一块使用以太网或令牌环等第 2 层协议的网卡，管理员如何检查或控制这些硬件的运行呢？像开放最短路径优先（OSPF）或边界网关协议（BGP）这样较新的路由协议又该怎么办？与运行域名系统（DNS）相关的对象又该如何处理？

Updating the MIB document constantly would have been impractical. Instead, in SNMPv2, the MIB was changed from a single document to a group of documents. The basic organization into groups of objects was retained, but instead of all groups being in the same standard, they are divided into multiple standards. A method was also defined for how to create MIB modules that describe new groups of objects specific to a particular technology. A list of these modules is maintained by the Internet Assigned Numbers Authority (IANA), the organization that maintains all of these sorts of numbers. The current list of SNMP MIB modules can be found at http://www.iana.org/assignments/smi-numbers.

> 不断更新单一的 MIB 文档是不切实际的。因此，在 SNMPv2 中，MIB 从单一文档变成了一组文档。按对象组进行组织的基本结构被保留了下来，但不再是所有组都放在同一个标准中，而是拆分到多个标准中。同时还定义了一种方法，用于创建描述特定技术专用新对象组的 MIB 模块。这些模块的列表由互联网数字分配机构（IANA）维护，该机构负责维护所有这类编号。当前的 SNMP MIB 模块列表可以在 http://www.iana.org/assignments/smi-numbers 找到。

The use of MIB modules makes putting SNMP support into a device somewhat like going shopping. The basic groups common to all devices are incorporated into each device, and then other modules/groups are used as needed. Table 66-3 provides a brief selection of MIB modules to give you an idea of what is out there, also showing the module’s group number (within the `1.3.6.1.2.1` name subtree). There are many, many more modules than listed in this table.

> 使用 MIB 模块使在设备中加入 SNMP 支持有点像购物。所有设备通用的基本组会被纳入每台设备，然后根据需要使用其他模块/组。表 66-3 简要列举了一部分 MIB 模块，让你对现有的模块有个大致概念，同时还显示了模块的组编号（在 `1.3.6.1.2.1` 名称子树内）。实际的模块数量远不止表中列出的这些。

![Table 66-3: Some Common SNMP MIB Modules / 表 66-3：一些常见的 SNMP MIB 模块](images/table_66_3.png)

![Table 66-3: Some Common SNMP MIB Modules (continued) / 表 66-3：一些常见的 SNMP MIB 模块（续）](images/table_66_3_cont.png)

The last three entries in Table 66-3 might seem a bit confusing, since there were already groups for IP, TCP, and UDP, as shown in Table 66-2. The reason for these is that when the new modular architecture for MIB objects was created in SNMPv2, the definition of objects for the individual protocols that was part of the one document in SNMPv1 was separated out into individual MIB documents for consistency and to allow them to be updated independently. In fact, the base SNMPv2 and SNMPv3 MIB documents now define only objects in the `system` and `snmp` groups.

> 表 66-3 中的最后三项可能会让人有点困惑，因为如表 66-2 所示，原本就已经有 IP、TCP 和 UDP 组了。出现这种情况的原因是，当 SNMPv2 中创建新的 MIB 对象模块化架构时，为了保持一致性并允许独立更新，原本在 SNMPv1 中位于同一文档里的各个协议的对象定义被拆分到了各自的 MIB 文档中。事实上，基础的 SNMPv2 和 SNMPv3 MIB 文档现在只定义 `system` 和 `snmp` 组中的对象。

> **[Key Concept / 核心概念]** MIB objects created early in SNMP’s history were organized into MIB object groups that reside within the `mib(1)` subtree, starting with identifier code `1.3.6.1.2.1`. As the popularity of TCP/IP grew, it became impractical to centrally define all MIB objects, so sets of objects particular to different hardware devices are now specified in MIB modules.
>
> SNMP 历史早期创建的 MIB 对象被组织成 MIB 对象组，它们位于以标识符代码 `1.3.6.1.2.1` 开头的 `mib(1)` 子树中。随着 TCP/IP 的普及，集中定义所有 MIB 对象变得不切实际，因此现在将特定于不同硬件设备的对象集合分别在 MIB 模块中加以规定。

### MIB Module Format / MIB 模块格式

The format for MIB modules is described in the SMI standard, version 2 (SMIv2). This document specifies how modules are to be defined in a way similar to how objects themselves are defined: by listing a set of characteristics that must be included in each module description. The module fields are as follows:

> MIB 模块的格式在 SMI 第 2 版标准（SMIv2）中描述。该文档以类似于定义对象本身的方式规定了如何定义模块：通过列出一组必须包含在每个模块描述中的特征。模块字段如下：

**Module Name** The name of the module. Remember that modules are really objects, syntactically, so like regular objects, they have a textual object descriptor (like `tcpMIB`) and an object identifier (in the case of `tcpMIB`, the number 50).

> **模块名称（Module Name）** 模块的名称。请记住，从语法上讲，模块实际上也是对象，因此像常规对象一样，它们具有文本对象描述符（如 `tcpMIB`）和对象标识符（对于 `tcpMIB`，编号为 49；原文此处写作 50，见表 66-3）。

**Last Updated** The date and time that the module was last revised.

> **最后更新时间（Last Updated）** 该模块最后一次修订的日期和时间。

**Organization** The name of the organization that is managing the development of the module.

> **组织（Organization）** 负责管理该模块开发的组织名称。

**Contact Information** The name, address, telephone number, and email address of the point person for this module.

> **联系信息（Contact Information）** 该模块联系人的姓名、地址、电话号码和电子邮件地址。

**Description** A description of the module.

> **描述（Description）** 对该模块的描述。

**Revision and Revision Description** One Revision entry is placed for each revision of the module to show its history. Each entry has a description associated with it.

> **修订版本与修订描述（Revision and Revision Description）** 模块的每次修订都会放置一个 Revision 条目，以展示其历史记录。每个条目都关联有一条描述。

After the definition of the module itself, the objects in the module are described. For an example, see RFC 2012, which defines the SNMPv2 TCP MIB.

> 在模块本身的定义之后，会描述模块中的对象。有关示例，请参阅定义 SNMPv2 TCP MIB 的 RFC 2012。

# Chapter 67: TCP/IP Simple Network Management Protocol (SNMP) Concepts and Operation / 第 67 章：TCP/IP 简单网络管理协议（SNMP）概念与操作

The overall network management solution for TCP/IP networks is the Internet Standard Management Framework. In the previous two chapters, we have taken a look at the Framework as a whole, and also discussed the two components that define the management information transmitted between TCP/IP devices to accomplish network management. The third major part of the SNMP Framework is the actual Simple Network Management Protocol (SNMP), which is responsible for moving management information between devices.

> TCP/IP 网络的整体网络管理解决方案是 Internet 标准管理框架（Internet Standard Management Framework）。在前两章中，我们从整体上介绍了该框架，并讨论了用于定义 TCP/IP 设备之间为完成网络管理而传输的管理信息的两个组件。SNMP 框架的第三个主要部分是实际的简单网络管理协议（SNMP），它负责在设备之间传递管理信息。

The core of the protocol consists of a set of protocol operations that allow management information to be exchanged between SNMP agents and managers. Having previously examined the generalities of SNMP and what management information base (MIB) objects are, we can now get down to the nitty gritty of how management information is actually communicated using SNMP.

> 该协议的核心由一组协议操作组成，允许在 SNMP 代理（agent）和管理者（manager）之间交换管理信息。在前面已经了解了 SNMP 的基本概况以及管理信息库（MIB）对象的概念之后，我们现在可以深入探讨如何使用 SNMP 实际通信并传递管理信息。

In this chapter, I provide a detailed description of the operations performed by the SNMP protocol. I begin with a brief overview and history of the protocol. I then provide a general description of how SNMP operates and the two basic methods that devices use to communicate. I also describe SNMP’s message classes and the basic operations performed in SNMP: basic request/response, table traversal, object modification, and notification. I conclude with a discussion of SNMP security issues and a summary of the security methods in each of the SNMP versions.

> 在本章中，我将详细说明 SNMP 协议执行的操作。我首先简要概述该协议及其发展历史，然后总体介绍 SNMP 的工作方式以及设备用于通信的两种基本方法。我还将描述 SNMP 的消息类别以及 SNMP 执行的基本操作：基本请求/响应、表遍历、对象修改和通知。最后，我将讨论 SNMP 的安全问题，并总结各个 SNMP 版本中的安全方法。

> **[Note / 注意]** The number and types of protocol operations in SNMP changed between SNMPv1 and SNMPv2. The operations defined in SNMPv2 have been carried forward into the newest version, SNMPv3. Most of the discussion focuses on SNMPv3 as the newest implementation, noting the differences between it and the original and still widely used SNMPv1.
>
> SNMP 中的协议操作数量和类型在 SNMPv1 与 SNMPv2 之间发生了变化。SNMPv2 中定义的操作已延续到最新版本 SNMPv3 中。本章大部分讨论将重点围绕最新实现 SNMPv3 展开，并指出它与最初且仍广泛使用的 SNMPv1 之间的差异。

## SNMP Protocol Overview / SNMP 协议概述

As explained in the previous chapters, the SNMP Framework is often described as being information-oriented. A specific decision was made in the design of the SNMP Framework to decouple the management information conveyed between SNMP agents and SNMP managers from the protocol used to carry that information. This provides numerous benefits to the technology as a whole, chief among them flexibility and modularity.

> 如前几章所述，SNMP 框架通常被描述为面向信息的（information-oriented）。在设计 SNMP 框架时，人们特意做出了一项决策：将 SNMP 代理与 SNMP 管理者之间传递的管理信息，与用于承载该信息的协议解耦。这为整个技术带来了诸多好处，其中最主要的是灵活性和模块化。

In this model, the operation of the management protocol is not defined in terms of specific commands made to check the status of a device or change how it operates. Instead, the protocol is defined in terms of management information variables called objects, and a communication protocol that allows these objects to be either examined or changed by a network administrator. I describe this concept thoroughly in the previous chapter.

> 在该模型中，管理协议的操作并不是通过用于检查设备状态或改变其运行方式的具体命令来定义的。相反，该协议是通过称为“对象”（object）的管理信息变量，以及一个允许网络管理员查看或更改这些对象的通信协议来定义的。我在上一章中详细介绍了这一概念。

The MIB and Structure of Management Information (SMI) spell out the rules for how MIB objects are created and described. These MIB objects describe the types of information that can be read from the device or written to the device. The last piece of the puzzle is the actual protocol that is responsible for these read- and write-type operations. This is SNMP itself, which I give the somewhat redundant name SNMP protocol to differentiate it from the SNMP Framework.

> MIB 和管理信息结构（SMI）明确规定了如何创建和描述 MIB 对象的规则。这些 MIB 对象描述了可以从设备读取或写入设备的信息类型。拼图的最后一块是负责这些读、写类型操作的实际协议。这就是 SNMP 本身；为了将其与 SNMP 框架区分开来，我给它起了一个略显冗余的名称——“SNMP 协议”（SNMP protocol）。

The result of the separation of the protocol from the management information it carries is that the protocol itself becomes significantly reduced in complexity. Instead of the SNMP protocol needing to define dozens or even hundreds of operations that specify particular network management functions, it needs to deal with only the transmission of MIB object information between SNMP agents and managers. The SNMP protocol itself does not pay attention to what is in these objects; it is merely concerned with moving them around. In some ways, the SNMP protocol is the only really simple part of SNMP!

> 将协议与其承载的管理信息分离开来的结果是，协议本身的复杂度显著降低。SNMP 协议不需要定义几十个甚至几百个用于指定特定网络管理功能的操作，它只需要处理 MIB 对象信息在 SNMP 代理和管理者之间的传输即可。SNMP 协议本身并不关心这些对象里面包含什么内容，它只负责把它们传递来传递去。从某种意义上说，SNMP 协议是 SNMP 中唯一真正“简单”的部分！

### Early Development of SNMPv1 / SNMPv1 的早期发展

The history of the SNMP protocol goes back to the predecessor of the SNMP Framework, the Simple Gateway Monitoring Protocol (SGMP), which was defined in RFC 1028 in 1987. SGMP was designed as an interim solution for network management while larger issues were being explored, as I explained in Chapter 65. However, this standard is where many of the basic design concepts underlying the modern SNMP protocol can be found.

> SNMP 协议的历史可以追溯到 SNMP 框架的前身——简单网关监控协议（SGMP），该协议于 1987 年在 RFC 1028 中定义。正如我在第 65 章中所解释的，SGMP 最初是在探索更宏大问题期间设计的一种临时网络管理解决方案。然而，现代 SNMP 协议背后的许多基本设计概念都源于这一标准。

The SGMP standard specified the basic design model used in SNMP by describing SGMP in terms of only retrievals of, or alterations to, variables stored on an Internet gateway (router). The standard also outlines the small number of protocol operations that are still the basis for SNMP’s operation today.

> SGMP 标准确立了 SNMP 所使用的基本设计模型，即仅从检索或修改存储在 Internet 网关（路由器）上的变量的角度来描述 SGMP。该标准还概述了少数几个协议操作，这些操作至今仍是 SNMP 运行的基础。

The first version of the SNMP Framework, SNMPv1, included the first formal definition of the SNMP protocol in RFC 1067 (later revised by RFCs 1098 and 1157). This standard refines the protocol operations given in the SGMP document. It makes the operation of the SNMP protocol fit into the overall SNMP Framework, working with formally defined MIB objects.

> SNMP 框架的第一个版本 SNMPv1 在 RFC 1067（后来由 RFC 1098 和 RFC 1157 修订）中给出了 SNMP 协议的首次正式定义。该标准完善了 SGMP 文档中给出的协议操作，使 SNMP 协议的运行能够融入整个 SNMP 框架之中，与正式定义的 MIB 对象协同工作。

### SNMPv2 and the Division of SNMP into Protocol Operations and Transport Mappings / SNMPv2 以及将 SNMP 划分为协议操作与传输映射

When SNMPv2 was created, the single document describing the SNMP protocol was split into two standards, to make the protocol more modular and better reflective of the layers used in internetworks:

> 在创建 SNMPv2 时，原本用于描述 SNMP 协议的单一文档被拆分为两个标准，以使协议更具模块化，并能更好地反映互连网络中使用的分层结构：

- **Protocol Operations** The first document of the pair describes the actual mechanics by which MIB objects are moved between SNMP devices using particular SNMP message types. In SNMPv3, it is RFC 3416, “Version 2 of the Protocol Operations for the Simple Network Management Protocol (SNMP).” When people talk about just “the SNMP standard,” this is the document they usually mean.

  > **协议操作（Protocol Operations）** 这两个文档中的第一个描述了使用特定 SNMP 消息类型在 SNMP 设备之间传递 MIB 对象的实际机制。在 SNMPv3 中，它对应于 RFC 3416《简单网络管理协议（SNMP）第 2 版协议操作》。当人们单纯提到“SNMP 标准”时，通常指的就是这份文档。

- **Transport Mappings** The second document details how the SNMP protocol operations described in the first standard can be transported over a variety of different protocol suites. By using the correct mapping, SNMP operations can be carried out using lower-layer technologies other than the Internet Protocol (IP). This standard is represented in SNMPv3 by RFC 3417, “Transport Mappings for the Simple Network Management Protocol (SNMP).”

  > **传输映射（Transport Mappings）** 第二个文档详细说明了如何通过各种不同的协议族来传输第一个标准中所描述的 SNMP 协议操作。通过使用正确的映射，SNMP 操作可以在除 Internet 协议（IP）之外的其他底层技术上执行。在 SNMPv3 中，该标准对应于 RFC 3417《简单网络管理协议（SNMP）的传输映射》。

> **[Key Concept / 核心概念]** The actual mechanism used to communicate management information between network management stations (NMSs) and managed devices is called the Simple Network Management Protocol, which may be called the SNMP protocol to differentiate it from the SNMP Framework. It consists of a number of protocol operations that describe the actual message exchanges that take place between devices, and a set of transport mappings that define how these messages are carried over various types of internetworks. The Internet Protocol (IP) is the most common transport mapping used for SNMP.
>
> 用于在网络管理站（NMS）与被管理设备之间传递管理信息的实际机制称为简单网络管理协议（Simple Network Management Protocol）；为了将其与 SNMP 框架区分开来，也可以称之为“SNMP 协议”。它由两部分组成：一部分是描述设备之间实际消息交换的若干协议操作，另一部分是定义这些消息如何在各种类型的互连网络上传输的一组传输映射。Internet 协议（IP）是 SNMP 最常用的传输映射。

I discuss transport mappings in a little more detail in the description of SNMP messaging later in this chapter, but since the IP/User Datagram Protocol (UDP) method is by far the most common transport mechanism, there isn’t a great deal to say about that aspect of the SNMP protocol.

> 我将在本章后面描述 SNMP 消息传递时稍微详细地讨论传输映射，但由于 IP/用户数据报协议（UDP）方法是迄今为止最常见的传输机制，因此 SNMP 协议的这方面内容并不多。

## SNMP Communication Methods / SNMP 通信方法

For SNMP to be useful in enabling the management of a network, it must allow a network administrator using a network management station (NMS) to easily check the status of SNMP agents in managed devices. In data communications, there are two general techniques that are used in a situation where one entity needs to be kept informed about activity or occurrences on another:

> 为了使 SNMP 能够有效地实现网络管理，它必须允许使用网络管理站（NMS）的网络管理员轻松地检查被管理设备中 SNMP 代理的状态。在数据通信中，当一个实体需要随时了解另一个实体上的活动或事件时，通常会使用两种通用技术：

- **Poll-Driven Communication** This term refers to the general technique of having the one who wants the information ask for it—just like someone might conduct a political poll. In SNMP, the NMS would poll SNMP agents for information. A common real-life example of polling is the model used by the regular mail service; every day you go to check your mailbox to see if you have any mail.

  > **轮询驱动通信（Poll-Driven Communication）** 该术语是指由需要信息的一方主动询问获取信息的通用技术——就像有人进行民意调查一样。在 SNMP 中，NMS 会轮询 SNMP 代理以获取信息。现实生活中轮询的一个常见例子是普通邮政服务的模式：你每天去检查信箱，看看是否有新信件。

- **Interrupt-Driven Communication** This term refers to having a device with information that another needs to know decide to send the information of its own volition. In SNMP, this would refer to an SNMP agent sending information to an NMS without being asked. This is the model used by that most famous of interrupters—the telephone.

  > **中断驱动通信（Interrupt-Driven Communication）** 该术语是指拥有另一方需要了解的信息的设备自行决定发送该信息。在 SNMP 中，这指的是 SNMP 代理在未被询问的情况下主动向 NMS 发送信息。这就是最著名的“中断器”——电话——所采用的模式。

Which communication method is better? The usual answer applies here: Neither is better or worse universally, which is why both options exist. Due to the obvious strengths and weaknesses of these models, the SNMP protocol is designed to use both. Polling is used for the periodic gathering of routine information, such as checking the usage statistics and general status of a device. Interrupts are used in the form of traps that a network administrator can set on a managed device. These traps cause an SNMP agent to interrupt an NMS when an event of importance occurs.

> 哪一种通信方法更好呢？这里适用通常的答案：二者都没有绝对的优劣之分，这正是两个选项同时存在的原因。由于这两种模型各有明显的优点和缺点，SNMP 协议被设计为同时使用这两者。轮询用于定期收集常规信息，例如检查设备的使用统计数据和一般状态；中断则以陷阱（trap）的形式使用，网络管理员可以在被管理设备上设置陷阱。当重要事件发生时，这些陷阱会促使 SNMP 代理向 NMS 发出中断通知。

> **[Key Concept / 核心概念]** SNMP uses two basic methods for exchanging management information. Routine communication uses a poll-driven technique, where the network management station (NMS) requests information from managed nodes. An interrupt-driven model is also supported. In situations where a managed device needs to tell an NMS about an occurrence immediately, it can send a trap message without waiting for a request from the NMS.
>
> SNMP 使用两种基本方法来交换管理信息。常规通信采用轮询驱动技术，即网络管理站（NMS）向被管理节点请求信息。同时也支持中断驱动模型。在被管理设备需要立即向 NMS 报告某事件的情况下，它可以无需等待 NMS 的请求，直接发送陷阱消息。

The focus of most of our look at SNMP in this chapter will concentrate on SNMP protocol operations: what messages are used, how they are structured, and how they are exchanged. In examining these messages, we will see the two main ways that information exchanges occur in SNMP—by polling and by interrupt—and also discover how the SNMP protocol works with MIB objects.

> 本章对 SNMP 的大部分探讨将集中在 SNMP 协议操作上：使用了哪些消息、它们的结构如何以及它们是如何交换的。在研究这些消息的过程中，我们将看到 SNMP 中信息交换的两种主要方式——轮询和中断，并了解 SNMP 协议如何与 MIB 对象协同工作。

## SNMP Protocol Operations / SNMP 协议操作

The actual communication of information in the SNMP protocol is performed in a manner similar to most other protocols, through the exchange of SNMP messages. These messages are sometimes called protocol data units or PDUs. This is a term you may have heard used in other protocols, and it is part of the formal definition of data encapsulation in the OSI Reference Model, as explained in Chapter 5. A message is, of course, a data unit used by the protocol. SNMP messages all have -PDU at the ends of their names to identify them.

> SNMP 协议中实际的信息通信方式与大多数其他协议类似，都是通过交换 SNMP 消息来完成的。这些消息有时被称为协议数据单元（PDU）。你可能在其他协议中听说过这个术语，正如第 5 章所解释的，它是 OSI 参考模型中数据封装正式定义的一部分。当然，消息就是协议使用的数据单元。SNMP 消息的名称末尾都带有 `-PDU`，以示标识。

Some consider protocol data unit to be analogous to the military using oblong, metallic-headed, manually operated, fastener-acceleration device to refer to a hammer. To be fair though, strictly speaking, in SNMP, a PDU and a message are not exactly the same. The PDU is the higher-layer data that SNMP encapsulates, as described by the OSI model. The SNMP message format is a wrapper that encapsulates a PDU along with header fields, as I describe in the next chapter on SNMP messaging. However, the point of a message is to send a PDU, so the two are close enough, and the terms are sometimes used interchangeably.

> 有些人认为“协议数据单元”就好比军方把锤子称为“长圆形金属头手动紧固件加速装置”。不过公平地说，严格来讲，在 SNMP 中 PDU 和消息（message）并不完全相同。按照 OSI 模型的描述，PDU 是 SNMP 封装的高层数据；而正如我在下一章关于 SNMP 消息传递的内容中将要介绍的，SNMP 消息格式是一个包裹了 PDU 及头部字段的外层封装。然而，消息的目的就是发送 PDU，因此两者非常接近，这两个术语有时也会互换使用。

### SNMP PDU Classes / SNMP PDU 类别

SNMPv1 originally defined six PDUs. The number of PDUs was expanded, and some changes were made to their names and uses in SNMPv2 and SNMPv3. The current SNMP Framework categorizes the PDUs into different classes. These classes describe both the function of each message type and the kind of communication they use to perform their task (polling versus interrupting).

> SNMPv1 最初定义了六种 PDU。在 SNMPv2 和 SNMPv3 中，PDU 的数量有所扩充，其名称和用途也发生了一些变化。当前的 SNMP 框架将 PDU 划分为不同的类别。这些类别既描述了每种消息类型的功能，也描述了它们执行任务所使用的通信方式（轮询还是中断）。

> **[Key Concept / 核心概念]** SNMP messages consist of a set of fields wrapped around a data element called a protocol data unit or PDU. In some cases, the terms message and PDU are used interchangeably, although they are technically not the same. SNMP PDUs are arranged into classes based on their function.
>
> SNMP 消息由一组字段组成，这些字段包裹着一个称为协议数据单元（PDU）的数据元素。在某些情况下，尽管“消息”和“PDU”在技术上并不完全相同，但这两个术语可以互换使用。SNMP PDU 根据其功能被划分为不同的类别。

Table 67-1 lists the main SNMPv2/SNMPv3 PDU classes, describes them, and shows which PDUs are in each class in SNMPv2/SNMPv3. These classes were not used in SNMPv1, but for clarity, I also show which messages from SNMPv1 fall into the classes conceptually.

> 表 67-1 列出了主要的 SNMPv2/SNMPv3 PDU 类别，对其进行了说明，并展示了 SNMPv2/SNMPv3 中每个类别包含哪些 PDU。这些类别在 SNMPv1 中并未使用，但为了清晰起见，我也列出了 SNMPv1 中在概念上属于这些类别的消息。

![Table 67-1: SNMP PDU (Message) Classes / 表 67-1：SNMP PDU（消息）类别](images/table_67_1.png)

The GetBulkRequest-PDU and InformRequest-PDU messages are new in SNMPv2/v3. The GetResponse-PDU message was renamed Response-PDU (since it is a response and not a message that gets anything), and the new Trapv2-PDU replaces Trap-PDU.

> GetBulkRequest-PDU 和 InformRequest-PDU 消息是 SNMPv2/v3 中新增的。GetResponse-PDU 消息被重命名为 Response-PDU（因为它是一个响应，而不是获取任何内容的消息），并且新的 Trapv2-PDU 取代了 Trap-PDU。

There are three other special classes defined by the current SNMP Framework that are of less interest to us because they don’t define actively used messages, but which I should mention for completeness. The Internal class contains a special message called Report-PDU defined for internal SNMP communication. The SNMP standards also provide two classes called Confirmed and Unconfirmed, which are used to categorize the messages listed in Table 67-1 based on whether or not they are acknowledged. The Report-PDU, Trapv2-PDU, and Response-PDU messages are considered Unconfirmed, and the rest are Confirmed.

> 当前的 SNMP 框架还定义了另外三个特殊类别，由于它们没有定义实际活跃使用的消息，我们不太关注，但为了完整性这里还是应该提一下。Internal（内部）类包含一个称为 Report-PDU 的特殊消息，用于 SNMP 内部通信。SNMP 标准还提供了两个分别称为 Confirmed（已确认）和 Unconfirmed（未确认）的类别，用于根据表 67-1 中列出的消息是否需要确认来对其进行分类。Report-PDU、Trapv2-PDU 和 Response-PDU 消息被视为 Unconfirmed（未确认），其余的均为 Confirmed（已确认）。

Now we will look at how the major message types in the four main classes are used. Note that in general terms, all protocol exchanges in SNMP are described in terms of one SNMP entity sending messages to another. Most commonly, the entity sending requests is an SNMP manager, and the one responding is an SNMP agent, except for traps, which are sent by agents. For greater clarity, I try to use these more specific terms (manager or agent) when possible, rather than just entity.

> 下面我们将看看四个主要类别中的主要消息类型是如何使用。请注意，从一般意义上讲，SNMP 中的所有协议交换都被描述为一个 SNMP 实体向另一个 SNMP 实体发送消息。最常见的情况是，发送请求的实体是 SNMP 管理者，响应的实体是 SNMP 代理；陷阱消息除外，它是由代理发送的。为了表述更清晰，我尽量在可能的情况下使用更具体的术语（管理者或代理），而不是笼统地使用“实体”。

### Basic Request/Response Information Poll Using GetRequest and (Get)Response Messages / 使用 GetRequest 和 (Get)Response 消息的基本请求/响应信息轮询

The obvious place to begin our detailed look at SNMP protocol operations is with the simplest type of information exchange. This would be a simple poll operation to read one or more management information variables, used by one SNMP entity (typically an SNMP manager) to request or read information from another entity (normally an SNMP agent on a managed device). SNMP implements this as a simple, two-message request/response protocol exchange, similar to the request/reply processes found in so many TCP/IP protocols.

> 详细介绍 SNMP 协议操作最自然的起点是最简单的信息交换类型。这就是用于读取一个或多个管理信息变量的简单轮询操作，由一个 SNMP 实体（通常是 SNMP 管理者）向另一个实体（通常是被管理设备上的 SNMP 代理）请求或读取信息。SNMP 将其实现为一种简单的双消息请求/响应协议交换，类似于众多 TCP/IP 协议中的请求/应答过程。

This information request process typically begins with the user of an application wanting to check the status of a device or look at information about it. As we’ve seen, all this information is stored on the device in the form of MIB objects. The communication, therefore, takes the form of a request for particular MIB objects and a reply from the device containing those objects’ values. In simplified form, the steps in the process are as follows (see Figure 67-1):

> 这种信息请求过程通常始于应用程序用户想要检查设备状态或查看有关该设备的信息。正如我们所看到的，所有这些信息都以 MIB 对象的形式存储在设备上。因此，通信采用请求特定 MIB 对象以及设备返回包含这些对象值的应答的形式。简化后的过程步骤如下（见图 67-1）：

1. **SNMP Manager Creates GetRequest-PDU** Based on the information required by the application and user, the SNMP software on the NMS creates a GetRequest-PDU message. It contains the names of the MIB objects whose values the application wants to retrieve.

   > **SNMP 管理者创建 GetRequest-PDU** 根据应用程序和用户所需的信息，NMS 上的 SNMP 软件创建一个 GetRequest-PDU 消息。该消息包含应用程序希望检索其值的 MIB 对象名称。

2. **SNMP Manager Sends GetRequest-PDU** The SNMP manager sends the PDU to the device that is being polled.

   > **SNMP 管理者发送 GetRequest-PDU** SNMP 管理者将该 PDU 发送给被轮询的设备。

3. **SNMP Agent Receives and Processes GetRequest-PDU** The SNMP agent receives and processes the request. It looks at the list of MIB object names contained in the message and checks to see if they are valid (ones the agent actually implements). It looks up the value of each variable that was correctly specified.

   > **SNMP 代理接收并处理 GetRequest-PDU** SNMP 代理接收并处理该请求。它查看消息中包含的 MIB 对象名称列表，检查它们是否有效（即该代理实际实现的对象），并查找每个正确指定的变量的值。

4. **SNMP Agent Creates Response-PDU** The agent creates a Response-PDU to send back to the SNMP manager. This message contains the values of the MIB objects requested and/or error codes to indicate any problems with the request, such as an invalid object name.

   > **SNMP 代理创建 Response-PDU** 代理创建一个 Response-PDU 以发回给 SNMP 管理者。此消息包含所请求的 MIB 对象的值，以及/或用于指示请求中存在的任何问题（例如无效的对象名称）的错误代码。

5. **SNMP Agent Sends Response-PDU** The agent sends the response back to the SNMP manager.

   > **SNMP 代理发送 Response-PDU** 代理将响应发送回 SNMP 管理者。

6. **SNMP Manager Processes Response-PDU** The manager processes the information in the Response-PDU received from the agent.

   > **SNMP 管理者处理 Response-PDU** 管理者处理从代理收到的 Response-PDU 中的信息。

![Figure 67-1: SNMP information poll process / 图 67-1：SNMP 信息轮询过程](images/fig_67_1.png)

Figure 67-1: SNMP information poll process The basic SNMP information polling process involves a simple exchange of a GetRequest-PDU sent by an SNMP manager and a Response-PDU returned by an SNMP agent.

> 图 67-1：SNMP 信息轮询过程。基本的 SNMP 信息轮询过程涉及 SNMP 管理者发送 GetRequest-PDU 与 SNMP 代理返回 Response-PDU 的简单交换。

> **[Key Concept / 核心概念]** The most basic type of communication in SNMP is an information poll, which allows an NMS to read one or more MIB objects from a managed node using a simple request/reply message exchange.
>
> SNMP 中最基本的通信类型是信息轮询，它允许 NMS 通过简单的请求/应答消息交换从被管理节点读取一个或多个 MIB 对象。

The Response-PDU message is called GetResponse-PDU in SNMPv1. Presumably, this name was chosen based on the fact that it was a response to a get operation, to make the names GetRequest-PDU and GetResponse-PDU somewhat symmetric. The problem is that this name is confusing, for two reasons. First, it sounds to some people like the purpose of the PDU is to “get a response.” Second, the GetResponse-PDU was also defined as the response message for operations other than get operations, including the reply message for SetRequest-PDU. Having a GetResponse message be sent in reply to a SetRequest message is disconcerting. The new name is more generic and avoids these problems.

> Response-PDU 消息在 SNMPv1 中称为 GetResponse-PDU。据推测，选择这个名称是因为它是对 get 操作的响应，从而使 GetRequest-PDU 和 GetResponse-PDU 的名称在某种程度上对称。问题在于这个名称容易令人困惑，原因有二：首先，在某些人听来，这个 PDU 的目的像是“获取一个响应”；其次，GetResponse-PDU 还被定义为除 get 操作之外的其他操作的响应消息，包括 SetRequest-PDU 的应答消息。用 GetResponse 消息来应答 SetRequest 消息令人感到别扭。新的名称更加通用，避免了这些问题。

### Table Traversal Using GetNextRequest and GetBulkRequest Messages / 使用 GetNextRequest 和 GetBulkRequest 消息进行表遍历

The GetRequest-PDU message is used by applications to request values for regular, single variables in an SNMP managed object’s MIB. As I mentioned in Chapter 66, however, the SMI also allows an MIB to contain tabular data.

> 应用程序使用 GetRequest-PDU 消息来请求 SNMP 被管理对象 MIB 中常规单一变量的值。然而，正如我在第 66 章中提到的，SMI 也允许 MIB 包含表格式数据。

MIB tables are a useful way for a device to store and organize a set of related data items. It would be far from ideal to try to structure these items just as collections of regular objects. For example, a device may have multiple IP addresses. It would be inefficient to define one MIB object called ipAddr1, another called ipAddr2, and so on to store IP address information. Instead, an object called ipAddrTable is defined in the original SNMPv1 MIB, which specifies a table containing one or more entries called ipAddrEntry. Each entry contains the IP address and subnet mask for one of the interfaces of the device.

> MIB 表是设备存储和组织一组相关数据项的有用方式。如果试图将这些项目仅仅组织成常规对象的集合，那将远非理想。例如，一台设备可能有多个 IP 地址。若定义一个名为 `ipAddr1` 的 MIB 对象、另一个名为 `ipAddr2` 的对象，以此类推来存储 IP 地址信息，效率会很低下。相反，原始的 SNMPv1 MIB 中定义了一个名为 `ipAddrTable` 的对象，它指定了一个包含一个或多个名为 `ipAddrEntry` 条目的表。每个条目包含该设备某个接口的 IP 地址和子网掩码。

#### SNMPv1 Table Traversal Using GetNextRequest / 使用 GetNextRequest 的 SNMPv1 表遍历

There needs to be a way to let an SNMP manager read the contents of these tables from a device. This can be done using the regular GetRequest-PDU message, by specifying each entry in the table, one after the other. However, this is somewhat crude, and it leaves a problem: the SNMP manager may not know how many entries are in the table, and therefore, how many entries it should request.

> 需要有一种方法让 SNMP 管理者能够从设备读取这些表的内容。这可以通过使用常规的 GetRequest-PDU 消息，逐个指定表中的每个条目来实现。然而，这种方法有些粗糙，并且存在一个问题：SNMP 管理者可能不知道表中有多少个条目，因此也不知道应该请求多少个条目。

The problem of table traversal was addressed in SNMPv1 through the creation of a new message type called GetNextRequest-PDU. You can think of this as a relative of the regular GetRequest-PDU. The GetNextRequest-PDU contains the name of a tabular variable, as well as a particular entry in the table. The device receiving the GetNextRequest-PDU uses this to look up the next value in the table and return it in a GetResponse-PDU message.

> SNMPv1 通过创建一种名为 GetNextRequest-PDU 的新消息类型解决了表遍历问题。你可以将其视为常规 GetRequest-PDU 的近亲。GetNextRequest-PDU 包含一个表变量的名称以及表中的某个特定条目。接收 GetNextRequest-PDU 的设备利用该信息在表中查找下一个值，并在 GetResponse-PDU 消息中将其返回。

The actual protocol exchange is about the same as that described in the previous section: a request is sent by the SNMP manager, and a reply is returned by the SNMP agent. The difference is that instead of the SNMP agent returning the value for the variable specified, it returns the value of the next variable in the table. This is then used as the value for the next request, and so on, until the last entry in the table is reached. Once this happens and a GetNextRequest-PDU is sent that contains this last entry, the responding device indicates this by returning the MIB object that conceptually follows the table in the implementation of the MIB. This signals to the SNMP manager that the table has been fully traversed.

> 实际的协议交换与上一节描述的大致相同：SNMP 管理者发送请求，SNMP 代理返回应答。区别在于，SNMP 代理不是返回所指定变量的值，而是返回表中下一个变量的值。然后该值被用作下一次请求的值，如此往复，直到到达表中的最后一个条目。一旦发生这种情况，并且发送了包含这最后一个条目的 GetNextRequest-PDU，响应设备就会通过返回在 MIB 实现中概念上紧跟在该表之后的 MIB 对象来表明这一点。这向 SNMP 管理者发出信号，表示该表已经完全遍历完毕。

> **[Key Concept / 核心概念]** The SNMP GetNextRequest-PDU message allows an NMS to request a series of consecutive variables in an MIB. This is most commonly used to allow tabular data to be more easily retrieved, without requiring that each variable in the table be individually specified.
>
> SNMP 的 GetNextRequest-PDU 消息允许 NMS 请求 MIB 中一系列连续的变量。它最常用于更方便地检索表格式数据，而无需单独指定表中的每个变量。

#### SNMPv2/v3 Table Traversal Using GetBulkRequest / 使用 GetBulkRequest 的 SNMPv2/v3 表遍历

The GetNextRequest-PDU message is functional, but while it is more elegant than using regular GetRequest-PDU messages, it is not any more efficient—each entry in the table must still be requested one at a time. This means that retrieving the information in a table takes a long time and also results in a great deal of traffic being generated, due to the number of requests and replies that must be sent.

> GetNextRequest-PDU 消息虽然实用，而且比使用常规 GetRequest-PDU 消息更优雅，但它的效率并不高——表中的每个条目仍然必须一次请求一个。这意味着检索表中的信息需要很长时间，并且由于必须发送大量的请求和应答，还会产生大量网络流量。

To make table traversal easier and more conservative in its use of network resources, SNMPv2 introduced a new message type called GetBulkRequest-PDU. You can probably surmise the idea here from the name. Instead of specifying a particular MIB object to get or to get next, a GetBulkRequest-PDU allows an SNMP manager to send a single request that results in a number of entries in a table being returned in a Response-PDU message.

> 为了使表遍历更加容易并且更节省网络资源，SNMPv2 引入了一种名为 GetBulkRequest-PDU 的新消息类型。你可能从名字就能猜出它的设计理念。GetBulkRequest-PDU 不必指定要获取或获取下一个的某个特定 MIB 对象，而是允许 SNMP 管理者发送一个单一请求，从而在一条 Response-PDU 消息中返回表中的多个条目。

The GetBulkRequest-PDU is designed to allow both regular variables and tables to be retrieved in a single request. The PDU includes a list of objects, just as in a GetRequest-PDU or GetNextRequest-PDU. The list is organized so that regular objects appear first and table objects come afterwards. Two special parameters are included in the request:

> GetBulkRequest-PDU 被设计为允许在单个请求中同时检索常规变量和表。与 GetRequest-PDU 或 GetNextRequest-PDU 一样，该 PDU 包含一个对象列表。该列表的组织方式是常规对象排在前面，表对象排在后面。请求中包含两个特殊参数：

- **Non Repeaters** Specifies the number of nonrepeating, regular objects to be retrieved. This is the number of regular objects at the start of the object list.

  > **非重复项（Non Repeaters）** 指定要检索的非重复常规对象的数量，即对象列表开头的常规对象数量。

- **Max Repetitions** Specifies the number of iterations, or entries, to read for the remaining tabular objects.

  > **最大重复次数（Max Repetitions）** 指定对剩余表对象要读取的迭代次数（即条目数量）。

For example, suppose an SNMP manager wanted to request four regular variables and three entries from a table. The GetNextRequest-PDU would contain five MIB object specifications, with the table last. The Non Repeaters field would be set to 4, and the Max Repetitions field set to 3.

> 例如，假设 SNMP 管理者想要请求 4 个常规变量和某个表中的 3 个条目。该 GetNextRequest-PDU（译注：原文如此，此处实际指 GetBulkRequest-PDU）将包含 5 个 MIB 对象说明，表位于最后。Non Repeaters 字段将设为 4，Max Repetitions 字段将设为 3。

> **[Key Concept / 核心概念]** To improve the efficiency of table traversal, SNMPv2 introduced the GetBulkRequest-PDU message, which allows an NMS to request a sequence of MIB objects from a table using a single request to a managed node.
>
> 为了提高表遍历的效率，SNMPv2 引入了 GetBulkRequest-PDU 消息，允许 NMS 通过向被管理节点发送单个请求来获取表中的一系列 MIB 对象。

The original method of traversing tables using GetRequest-PDU and GetNextRequest-PDU from SNMPv1 was retained in SNMPv2 and SNMPv3 when they were developed. However, the introduction of the more efficient GetBulkRequest-PDU means that GetNextRequest-PDU is not as important as it was in SNMPv1. Bear in mind, however, that using GetBulkRequest-PDU does require that the requesting entity know how many entries to ask for. So, some trial and error, or multiple requests, may be required to get a whole table if the number of entries is not known.

> 在开发 SNMPv2 和 SNMPv3 时，保留了 SNMPv1 中使用 GetRequest-PDU 和 GetNextRequest-PDU 遍历表的原始方法。然而，更高效的 GetBulkRequest-PDU 的引入意味着 GetNextRequest-PDU 不再像在 SNMPv1 中那样重要。不过请记住，使用 GetBulkRequest-PDU 确实要求请求实体知道要请求多少个条目。因此，如果不知道条目数量，可能需要进行一些尝试或发送多次请求才能获取整张表。

### Object Modification Using SetRequest Messages / 使用 SetRequest 消息修改对象

The GetRequest-PDU, GetNextRequest-PDU, and GetBulkRequest-PDU messages are the three members of the SNMP Read class of PDUs—they are used to let an SNMP manager read MIB objects from an SNMP agent. The opposite function is represented by the SNMP Write class, which contains a single member: the SNMP SetRequest-PDU message.

> GetRequest-PDU、GetNextRequest-PDU 和 GetBulkRequest-PDU 消息是 SNMP Read（读）类 PDU 的三个成员——它们用于让 SNMP 管理者从 SNMP 代理读取 MIB 对象。相反的功能由 SNMP Write（写）类代表，该类只包含一个成员：SNMP SetRequest-PDU 消息。

The use of this PDU is fairly obvious; where one of the three Get PDUs specifies a variable whose value is to be retrieved, the SetRequest-PDU message contains a specification for variables whose values are to be modified by the network administrator. Remember that SNMP does not include specific commands to let a network administrator control a managed device. This is the control method, which works by setting variables that affect the operation of the managed device.

> 这个 PDU 的用途相当显而易见：三个 Get PDU 中的任意一个都指定了要检索其值的变量，而 SetRequest-PDU 消息则包含要由网络管理员修改其值的变量说明。请记住，SNMP 不包含让网络管理员控制被管理设备的具体命令。这就是控制方法——通过设置影响被管理设备运行的变量来实现控制。

The set process is the complement of the get process, using the same basic idea, but a reversal in how the object values travel and what is done with them. The process follows these steps (see Figure 67-2):

> set 过程是 get 过程的补充，使用了相同的基本思想，只是对象值的传递方向以及对它们的处理方式正好相反。该过程遵循以下步骤（见图 67-2）：

1. **SNMP Manager Creates SetRequest-PDU** Based on the information changes specified by the user through the SNMP application, the SNMP software on the NMS creates a SetRequest-PDU message. It contains a set of MIB object names and the values to which they are to be set.

   > **SNMP 管理者创建 SetRequest-PDU** 根据用户通过 SNMP 应用程序指定的信息更改，NMS 上的 SNMP 软件创建一个 SetRequest-PDU 消息。它包含一组 MIB 对象名称以及它们要被设置的值。

2. **SNMP Manager Sends SetRequest-PDU** The SNMP manager sends the PDU to the device being controlled.

   > **SNMP 管理者发送 SetRequest-PDU** SNMP 管理者将该 PDU 发送给被控制的设备。

3. **SNMP Agent Receives and Processes SetRequest-PDU** The SNMP agent receives and processes the set request. It examines each object in the request, along with the value to which the object is to be set, and determines if the request should or should not be honored.

   > **SNMP 代理接收并处理 SetRequest-PDU** SNMP 代理接收并处理该设置请求。它检查请求中的每个对象以及要为该对象设置的值，并确定是否应该接受该请求。

4. **SNMP Agent Makes Changes and Creates Response-PDU** Assuming that the information in the request was correct (and any security provisions have been satisfied), the SNMP agent makes changes to its internal variables. The agent creates a Response-PDU to send back to the SNMP manager, which either indicates that the request succeeded or contains error codes to indicate any problems with the request found during processing.

   > **SNMP 代理进行更改并创建 Response-PDU** 假设请求中的信息正确（并且满足了所有安全规定），SNMP 代理会对其内部变量进行更改。代理创建一个 Response-PDU 发回给 SNMP 管理者，该消息要么表示请求成功，要么包含错误代码以指示处理过程中发现的任何请求问题。

5. **SNMP Agent Sends Response-PDU** The agent sends the response back to the SNMP manager.

   > **SNMP 代理发送 Response-PDU** 代理将响应发送回 SNMP 管理者。

6. **SNMP Manager Processes Response-PDU** The manager processes the information in the Response-PDU to see the results of the set.

   > **SNMP 管理者处理 Response-PDU** 管理者处理 Response-PDU 中的信息，以查看设置操作的结果。

![Figure 67-2: SNMP object modification process / 图 67-2：SNMP 对象修改过程](images/fig_67_2.png)

Figure 67-2: SNMP object modification process The communication process for setting a MIB object value is very similar to that used for reading one. The main difference is that the object values are sent from the SNMP manager to the SNMP agent, carried in the SetRequest-PDU message.

> 图 67-2：SNMP 对象修改过程。设置 MIB 对象值的通信过程与读取对象值的过程非常相似。主要区别在于，对象值由 SNMP 管理者发送给 SNMP 代理，并承载在 SetRequest-PDU 消息中。

Obviously, telling a device to change a variable’s value is a more significant request than just asking the device to read the value. For this reason, the managed device must very carefully analyze and verify the information in the request to ensure that the request is valid. The checks performed include the following:

> 显然，要求设备更改变量的值比仅仅要求设备读取值是一个更为重大的请求。因此，被管理设备必须非常仔细地分析和验证请求中的信息，以确保请求有效。所执行的检查包括以下内容：

- Verifying the names of the objects to be changed

  > 验证要更改的对象的名称

- Verifying that the objects are allowed to be modified (based on their Access or Max-Access object characteristic, as described in Chapter 66)

  > 验证是否允许修改这些对象（基于第 66 章中描述的 Access 或 Max-Access 对象属性）

- Checking the value included in the request to ensure that its type and size are valid for the object to be changed

  > 检查请求中包含的值，以确保其类型和大小对于要更改的对象是有效的

This is also a place where general protocol security issues become more important, as I’ll discuss near the end of this chapter.

> 正如我将在本章末尾讨论的那样，这也是通用协议安全问题变得更为重要的地方。

> **[Key Concept / 核心概念]** SNMP NMSs control the operation of managed devices by changing MIB objects on those devices. This is done using the SetRequest-PDU message, which specifies the objects to be modified and their values.
>
> SNMP NMS 通过更改被管理设备上的 MIB 对象来控制这些设备的运行。这是通过使用 SetRequest-PDU 消息实现的，该消息指定了要修改的对象及其值。

### Information Notification Using Trap and InformRequest Messages / 使用 Trap 和 InformRequest 消息进行信息通知

Earlier in this chapter, I introduced the two basic methods of communicating information between SNMP devices: using polls or interrupts. All of the message types and exchanges we have examined thus far in this section have been poll-driven. They consist of an SNMP manager making a specific request that results in action being taken, and a response being generated by an SNMP agent.

> 在本章前面，我介绍了 SNMP 设备之间通信信息的两种基本方法：轮询和中断。到目前为止，本节讨论的所有消息类型和交换都是轮询驱动的。它们由 SNMP 管理者发出具体请求，促使 SNMP 代理采取行动并生成响应。

Polling is ideal for the exchange of routine information that needs to be gathered on a regular basis. For example, the regular get requests could be used to verify the settings on a device, examine error counts over a period of time, or check its uptime or use statistics. And, obviously, polling is the only real method for performing a set operation, where data is changed.

> 轮询非常适合交换需要定期收集的常规信息。例如，常规的 get 请求可用于验证设备上的设置、检查一段时间内的错误计数，或者检查设备的运行时间或使用统计数据。而且，显然，轮询是执行需要更改数据的 set 操作的唯一真正有效的方法。

But polling is not well suited for important information that needs to be communicated quickly. The reason is that poll-driven communication is always initiated by the recipient of the information: the SNMP manager. If something significant occurs on a managed device that the manager wasn’t expecting, the manager won’t find out about it unless it specifically asks to see the variable that has changed. This means that important variables would need to be checked all the time by the SNMP manager, which is highly efficient.

> 但是，轮询并不适合需要快速传达的重要信息。原因是轮询驱动的通信总是由信息的接收方（即 SNMP 管理者）发起的。如果被管理设备上发生了管理者意料之外的重大事件，除非管理者专门请求查看发生变化的变量，否则它不会知道这一情况。这意味着 SNMP 管理者需要不停地检查重要变量，这非常“高效”（译注：原文为 highly efficient，此处显系笔误，应为 inefficient / 非常低效）。

In the real world, using polling to implement situations where critical information needs to be sent would be like having the emergency response service in your town call everyone every hour to find out if they needed an ambulance or fire truck. Similarly, in SNMP, a mechanism was needed to let an SNMP agent initiate the communication of information. This capability was originally made part of the SNMPv1 protocol through the inclusion of the Trap-PDU message type.

> 在现实世界中，用轮询来实现需要发送关键信息的场景，就好比让你所在城镇的应急响应服务机构每小时给每个人打电话，询问他们是否需要救护车或消防车。同样，在 SNMP 中也需要一种机制，让 SNMP 代理能够主动发起信息通信。通过在 SNMPv1 协议中纳入 Trap-PDU 消息类型，这一能力最初成为了协议的一部分。

In computer science, a trap is simply a set of conditions that a device monitors continuously. If the appropriate conditions occur, the trap is triggered and causes some sort of action to be taken. In SNMP, traps are programmed into SNMP agents, and when they are triggered, an SNMP Trap-PDU message is sent to an SNMP manager to inform it of the occurrence. Examples of traps in the SNMPv1 specification include ones that trigger in the event of a communication link failure, restart of the device, or an authentication problem.

> 在计算机科学中，陷阱（trap）简单来说就是设备持续监控的一组条件。如果满足相应条件，陷阱就会被触发并引发某种操作。在 SNMP 中，陷阱被编程到 SNMP 代理中；当它们被触发时，代理会向 SNMP 管理者发送一条 SNMP Trap-PDU 消息，通知它该事件的发生。SNMPv1 规范中的陷阱示例包括在通信链路故障、设备重启或身份验证出现问题时触发的陷阱。

#### Use of SNMP Trap and Trapv2 Messages / SNMP Trap 与 Trapv2 消息的使用

The communication in the case of a trap is trivial. The SNMP agent sends the trap, and the SNMP manager is thereby considered informed of what happened. That’s pretty much it. These are Unconfirmed messages, and no reply is made back to the SNMP agent. The triggering of the trap may lead the network administrator to take follow-up action at the device that sent the trap.

> 在陷阱的情况下，通信非常简单。SNMP 代理发送陷阱，SNMP 管理者即被视为已经知晓发生了什么。大致就是这样。这些消息属于 Unconfirmed（未确认）消息，不会向 SNMP 代理返回任何应答。陷阱的触发可能会促使网络管理员在发送陷阱的设备上采取后续操作。

The designer of a particular MIB must determine which traps to create for a particular group of objects. The implementation must specify the conditions under which the traps will trigger and also the destination to which the Trap-PDU message will be sent when this occurs. In SNMPv2, the trap notification message was retained in the form of the Trapv2-PDU message.

> 特定 MIB 的设计者必须确定为某一组特定对象创建哪些陷阱。实现中必须指定触发陷阱的条件，以及触发后将 Trap-PDU 消息发送到的目的地。在 SNMPv2 中，陷阱通知消息以 Trapv2-PDU 消息的形式得到了保留。

#### Use of the SNMPv2 InformRequest Message / SNMPv2 InformRequest 消息的使用

SNMPv2 also incorporates a second notification message type: the InformRequest-PDU message. This type of message is not the same as a trap, but it is related to traps for two reasons: Both message types are used to communicate information without the recipient initiating the process, and the two messages are sometimes used in conjunction.

> SNMPv2 还纳入了第二种通知消息类型：InformRequest-PDU 消息。这种消息与陷阱不同，但它与陷阱有关联，原因有二：两种消息类型都用于在接收方未发起过程的情况下传递信息，并且这两种消息有时会结合使用。

The purpose of the InformRequest-PDU is actually to facilitate the communication of information between NMSs. The SNMP manager on one NMS can choose to inform another of some piece of information by sending an InformRequest-PDU to that other SNMP manager. The receiving manager then replies back with a Response-PDU to the one that sent the InformRequest-PDU, confirming receipt of the inform message.

> InformRequest-PDU 的目的实际上是促进 NMS 之间的信息通信。一台 NMS 上的 SNMP 管理者可以通过向另一台 SNMP 管理者发送 InformRequest-PDU，选择将某些信息通知对方。然后，接收方管理者会向发送 InformRequest-PDU 的管理者回复一条 Response-PDU，以确认收到该通知消息。

A common way that this message is used is to spread the news when a trap occurs. Suppose a device experiences a power failure, which results in a Trapv2-PDU being sent to NMS 1. The network administrator may want to set up NMS 1 so that receipt of particular traps causes the information in the trap to be forwarded to another NMS. The InformRequest-PDU would be used to carry that information from NMS 1 to, say, NMS 2.

> 这种消息的一种常见用法是在发生陷阱时传播消息。假设某台设备发生电源故障，导致向 NMS 1 发送了一条 Trapv2-PDU。网络管理员可能希望设置 NMS 1，使其在收到特定陷阱时将陷阱中的信息转发给另一台 NMS。此时就可以使用 InformRequest-PDU 将该信息从 NMS 1 传递到（比如说）NMS 2。

> **[Key Concept / 核心概念]** SNMP managed devices can inform an NMS of an important occurrence by sending it a Trap-PDU or Trapv2-PDU message. Network administrators determine the circumstances under which one of these messages should be transmitted. SNMPv2 adds to this capability the InformRequest-PDU message, which can be used to propagate information about an event between management stations.
>
> SNMP 被管理设备可以通过向 NMS 发送 Trap-PDU 或 Trapv2-PDU 消息来通知重要事件。网络管理员决定在何种情况下应当发送此类消息。SNMPv2 在此基础上增加了 InformRequest-PDU 消息，它可用于在管理站之间传播有关事件的信息。

## SNMP Protocol Security Issues and Methods / SNMP 协议安全问题与方法

In my description of the various SNMP versions in Chapter 65, it’s possible that I may have been a bit harsh on those who worked on SNMP during the 1990s. The proliferation of many SNMP version 2 variants really was unfortunate, and not something we often see in the world of TCP/IP. However, now that we’ve seen the sort of work that SNMP does, the desire for security in the protocol would seem to be clear. Given that, and given the very low level of security in the initial SNMPv1 protocol, it’s understandable to some extent why a conflict over security issues arose.

> 在第 65 章描述各种 SNMP 版本时，我对 20 世纪 90 年代参与 SNMP 工作的人可能有点苛刻了。众多 SNMP 第 2 版变体的泛滥确实令人遗憾，这在 TCP/IP 世界中并不常见。然而，既然我们已经看到了 SNMP 所做的工作类型，对协议安全性的渴望似乎就显而易见了。考虑到这一点，再加上最初的 SNMPv1 协议安全级别非常低，在一定程度上就可以理解为什么会围绕安全问题产生冲突。

The need for security in SNMP is obvious because the MIB objects being communicated contain critical information about network devices. We don’t want just anyone snooping into our network to find out our IP addresses, how long our machines have been running, whether our links are down, or pretty much anything else. When it comes to object write operations using a SetRequest-PDU, the concerns are magnified even more, because we definitely don’t want strangers being able to control or interfere with our managed devices by issuing bogus commands to change MIB objects that control device operation!

> SNMP 对安全性的需求是显而易见的，因为正在传递的 MIB 对象包含有关网络设备的关键信息。我们不希望随便什么人都能窥探我们的网络，查出我们的 IP 地址、机器运行了多长时间、链路是否断开，或者几乎任何其他信息。当涉及使用 SetRequest-PDU 进行对象写操作时，这种担忧就更加放大了，因为我们绝对不希望陌生人能够通过发出伪造命令来更改控制设备运行的 MIB 对象，从而控制或干扰我们的被管理设备！

### Problems with SNMPv1 Security / SNMPv1 安全性的问题

Unfortunately, the security incorporated into SNMPv1 was extremely limited. It really took the form of only one policy and one simple technology.

> 不幸的是，SNMPv1 中内置的安全机制极其有限。它实际上只表现为一项策略和一项简单的技术。

SNMP was created with the mindset that the MIB objects used in the protocol would be relatively weak. This means that the objects are designed so that any problems in working with them result in minimal damage. The policy of the designers of SNMP was that MIB objects that are normally read should not contain critical information, and objects that are written should not control critical functions.

> SNMP 创建时的思路是，协议中使用的 MIB 对象应当相对“弱化”。这意味着对象的设计应保证在操作它们时即使出现任何问题，所造成的损害也是最小的。SNMP 设计者的策略是：通常读取的 MIB 对象不应包含关键信息，而写入的对象不应控制关键功能。

So, a read-only MIB object containing a description of a machine is fine, but one containing the administrative password is not. Similarly, a read-write MIB object that controls when the computer next reboots is acceptable, but one that tells the object to reformat its hard disk is definitely not!

> 因此，包含机器描述信息的只读 MIB 对象是可以接受的，但包含管理员密码的只读对象就不行。同样，控制计算机下次重启时间的读写 MIB 对象是可以接受的，但指示设备重新格式化硬盘的对象绝对不行！

All the devices in an SNMP network managed by a particular set of NMSs are considered to be in a community. Each SNMPv1 message sent between members of the community is identified by a community string that appears in a field in the message header. This string is like a simple password. Any messages received with the wrong string will be rejected by the recipient.

> 在 SNMP 网络中，由特定一组 NMS 管理的所有设备都被认为位于同一个团体（community）中。团体成员之间发送的每条 SNMPv1 消息都通过出现在消息头部字段中的团体字符串（community string）来标识。该字符串就像一个简单的密码。任何收到的带有错误字符串的消息都会被接收方拒绝。

These security features are better than nothing, but not much. The use of weak objects is comparable to a policy that says not to leave your car in front of the convenience store with the doors unlocked and the key in the ignition—it is basically saying, “Don’t ask for trouble.” This is wise, but it’s not a complete security solution.

> 这些安全特性聊胜于无，但也好不到哪里去。使用弱化对象就好比一项规定，要求你不要把车停在便利店门口还不锁门、钥匙还插在点火开关上——它基本上是在说“别自找麻烦”。这很明智，但并不是一个完整的安全解决方案。

The community strings protect against obvious tampering in the form of unauthorized messages. However, the strings are sent in plain text, and they can easily be discovered and then used to compromise the community. So, this is like locking your doors when parking your car—it protects against the casual thief but not a pro.

> 团体字符串可以防止未经授权的消息这种明显的篡改行为。然而，这些字符串是以明文形式发送的，很容易被发现并随后被用来破坏整个团体。因此，这就像停车时锁好车门一样——能防住随手偷车的小偷，却防不住专业惯犯。

Of course, for some people, not leaving their car running and locking the doors when they park provide enough security, and SNMPv1’s security was also sufficient for some users of SNMP. But in newer, larger internetworks, especially ones spanning large distances or using public carriers, SNMPv1 wasn’t up to the task. This is why all that fun stuff occurred with SNMPv2.

> 当然，对有些人来说，停车时熄火并锁好车门就足以提供安全保障，SNMPv1 的安全性对部分 SNMP 用户来说也是足够的。但在更新、更大规模的互连网络中——尤其是那些跨越长距离或使用公共运营商的网络——SNMPv1 就无法胜任了。这就是 SNMPv2 出现那么多曲折故事的原因。

### SNMPv2/v3 Security Methods / SNMPv2/v3 安全方法

During the evolution of SNMPv2 variants, and eventually the creation of SNMPv3, several new security models were created to improve SNMPv1’s security:

> 在 SNMPv2 各个变体的演进以及最终创建 SNMPv3 的过程中，人们创建了几种新的安全模型以改进 SNMPv1 的安全性：

- **Party-Based Security Model** Party-based security was the model for the original SNMPv2 standard, now called SNMPv2p. A logical entity called a party is defined for communication that specifies a particular authentication protocol and a privacy (encryption) protocol. The information is used to verify that a particular request is authentic, and to ensure that the sender and receiver agree on how to encrypt and decrypt data.

  > **基于方的安全模型（Party-Based Security Model）** 基于方的安全模型用于最初的 SNMPv2 标准（现称为 SNMPv2p）。该模型为通信定义了一个称为“方”（party）的逻辑实体，其中指定了特定的身份验证协议和隐私（加密）协议。这些信息用于验证特定请求的真实性，并确保发送方和接收方就如何加密和解密数据达成一致。

- **User-Based Security Model (USM)** USM was developed in the SNMPv2u variant and used in SNMPv2* (SNMPv2 asterisk). It eventually was adopted in SNMPv3. The idea here is to move away from tying security to the machines and instead use more traditional security based on access rights of a user of a machine. A variety of authentication and encryption protocols can be used to ensure access rights are respected and to protect message privacy. The method relies on timestamps, clock synchronization, and other techniques to protect against certain types of attacks.

  > **基于用户的安全模型（USM）** USM 是在 SNMPv2u 变体中开发的，并用于 SNMPv2\*（SNMPv2 星号版），最终被 SNMPv3 采纳。其核心思想是不再将安全性绑定到机器上，而是改用基于机器用户访问权限的更传统安全机制。可以使用多种身份验证和加密协议来确保访问权限得到遵守并保护消息隐私。该方法依赖时间戳、时钟同步和其他技术来防范特定类型的攻击。

- **View-Based Access Control Model (VACM)** VACM is part of SNMPv3, and it defines a method where more fine control can be placed on access to objects on a device. A view specifies a particular set of MIB objects that can be accessed by a particular group in a particular context. By controlling these views, an administrator can manage what information is accessed by whom.

  > **基于视图的访问控制模型（VACM）** VACM 是 SNMPv3 的组成部分，它定义了一种能够对设备上对象的访问实施更精细控制的方法。视图（view）指定了特定组在特定上下文中可以访问的一组特定 MIB 对象。通过控制这些视图，管理员可以管理谁能够访问哪些信息。

Party-based security pretty much died with SNMPv2p. USM and VACM are part of SNMPv3 and provide enhanced security for those who need it. Again, it’s interesting to note how many networks continue to use SNMPv1, security warts and all.

> 基于方的安全模型基本上随着 SNMPv2p 一起消亡了。USM 和 VACM 是 SNMPv3 的组成部分，为有需要的用户提供了增强的安全性。同样有趣的是，尽管存在种种安全缺陷，仍有如此多的网络继续使用 SNMPv1。

SNMPv3 took another important security-related step in redefining the SNMP architecture to seamlessly support multiple security models. This enables different implementations to choose the security model that is best for them. USM is the default model in SNMPv3.

> SNMPv3 在安全方面还迈出了另一个重要步骤：重新定义了 SNMP 架构，以无缝支持多种安全模型。这使得不同的实现可以选择最适合自己的安全模型。USM 是 SNMPv3 中的默认模型。

# Chapter 68: SNMP Protocol Messaging and Message Formats / 第 68 章：SNMP 协议消息传递与消息格式

As we saw extensively in the previous chapter, the communication of management information is accomplished through the exchange of Simple Network Management Protocol (SNMP) messages that contain protocol data units (PDUs). Like the messages of most TCP/IP protocols, these PDUs are designed to use a particular field format, and are created, addressed, and transported according to specific protocol rules. SNMP messages include fields that control the operation of the protocol, and they carry a payload of management information in the form of management information base (MIB) objects.

> 正如我们在上一章中详细看到的那样，管理信息的通信是通过交换包含协议数据单元（PDU）的简单网络管理协议（SNMP）消息来实现的。与大多数 TCP/IP 协议的消息一样，这些 PDU 被设计为使用特定的字段格式，并按照特定的协议规则进行创建、寻址和传输。SNMP 消息包含用于控制协议运行的字段，并以管理信息库（MIB）对象的形式承载管理信息载荷。

In this chapter, I describe the details of how messaging is accomplished in the SNMP protocol. I begin with a general discussion of issues related to message generation, addressing, and transport, and a description of how retransmission of messages is handled when necessary. I discuss the way fields are defined in SNMP messages and describe their general format, explaining the difference between the overall message and the PDU it contains. I then examine the message format used in all of the important SNMP versions, showing the structure of each message type and the fields used.

> 在本章中，我将详细阐述 SNMP 协议中消息传递的实现方式。首先，我将总体讨论与消息生成、寻址和传输相关的问题，并说明必要时如何处理消息重传。接着，我将讨论 SNMP 消息中字段的定义方式及其通用格式，并解释整个消息与其所包含的 PDU 之间的区别。最后，我将逐一剖析所有重要 SNMP 版本所使用消息的格式，展示每种消息类型的结构及所用字段。

## SNMP Protocol Message Generation / SNMP 协议消息生成

Message generation in SNMP is a bit different than the typical TCP/IP client/server model used for most other protocols. There aren’t really any formal clients and servers in SNMP, since management information can be obtained from any device; it is distributed. Most of the message exchanges use a matched pair of request and reply messages. The network management station (NMS) usually acts as the client in these exchanges, sending a particular get or set request to an SNMP agent, which plays the role of server for the information it contains. However, SNMP agents aren’t usually considered servers in the conventional sense.

> SNMP 中的消息生成与大多数其他协议采用的典型 TCP/IP 客户端/服务器模型略有不同。SNMP 中并没有真正意义上的正式客户端和服务器，因为管理信息可以从任何设备获取，它是分布式的。大多数消息交换使用成对匹配的请求和应答消息。在这些交换中，网络管理站（NMS）通常充当客户端，向 SNMP 代理发送特定的 get 或 set 请求；而 SNMP 代理则针对其所包含的信息扮演服务器的角色。不过，SNMP 代理通常不被视为传统意义上的服务器。

SNMP traps deviate from the normal request/reply model of message generation entirely. When a trap is triggered, an SNMP agent sends a trap message to an NMS on its own, not in reaction to receiving a request. Since trap messages are unconfirmed, there is no reply. Note, however, that the SNMP versions 2 and 3 (SNMPv2 and SNMPv3) InformRequest-PDU message (discussed later in this chapter) is confirmed, and a response message is thus sent back to the NMS that generates it.

> SNMP 陷阱（trap）完全脱离了正常的请求/应答消息生成模型。当陷阱被触发时，SNMP 代理会主动向 NMS 发送一条陷阱消息，而不是在收到请求后作出响应。由于陷阱消息是未确认的，因此没有应答。不过请注意，SNMP 版本 2 和版本 3（SNMPv2 和 SNMPv3）中的 InformRequest-PDU 消息（将在本章后面讨论）是需要确认的，因此会向生成该消息的 NMS 发回一条响应消息。

## SNMP Transport Mappings / SNMP 传输映射

Once a message has been generated, it is sent using the protocols at the levels below the application layer where SNMP resides. As you saw in the overview of the SNMP protocol in the previous chapter, the current SNMP standard set separates the description of protocol operations and PDUs from the methods used to actually send them.

> 消息生成后，会通过 SNMP 所在应用层下方的各层协议发送出去。正如你在上一章 SNMP 协议概述中看到的，当前的 SNMP 标准集将协议操作与 PDU 的描述同实际发送它们的方法分离开来。

Starting with version 2, SNMP has defined several transport mappings that describe how SNMP PDUs can be sent over a variety of internetworking protocol suites, including TCP/IP, OSI, IPX/SPX (Novell), and AppleTalk. Many of the specific details of SNMP messaging depend on the transport mapping that is used in a particular implementation. SNMP is primarily used on TCP/IP internetworks, and TCP/IP is where our interest lies here, so the rest of this discussion will deal with transport issues when SNMP is used over the Internet Protocol (IP).

> 从版本 2 开始，SNMP 定义了多种传输映射，用于描述如何在各种互联网协议族上发送 SNMP PDU，包括 TCP/IP、OSI、IPX/SPX（Novell）和 AppleTalk。SNMP 消息传递的许多具体细节取决于特定实现所使用的传输映射。SNMP 主要用于 TCP/IP 互联网络，这也是我们在此关注的重点，因此接下来的讨论将围绕 SNMP 在网际协议（IP）上运行时的传输问题展开。

The standard IP transport mapping for SNMP calls for it to be carried using the User Datagram Protocol (UDP). This decision goes back to the initial implementation of SNMPv1 (before there were distinct transport mappings). UDP was likely chosen because it is more efficient for the simple request/reply messaging scheme SNMP uses. The many Transmission Control Protocol (TCP) features were not considered necessary and add overhead that SNMP’s designers wanted to avoid. It is possible that TCP could be used to carry SNMP, defined as a different transport mapping, but I don’t believe this is actually done.

> SNMP 的标准 IP 传输映射要求使用用户数据报协议（UDP）来承载。这一决定可以追溯到 SNMPv1 的最初实现（在尚未区分独立传输映射之前）。之所以选择 UDP，很可能是因为它对 SNMP 所使用的简单请求/应答消息机制更为高效。传输控制协议（TCP）的诸多特性被认为并非必需，反而会增加 SNMP 设计者极力避免的开销。虽然理论上也可以将 TCP 定义为另一种传输映射来承载 SNMP，但我认为在实际中并没有这样做。

Two well-known UDP port numbers are reserved for SNMP. The first is port 161, which is the general-purpose SNMP number. All devices that are set up to listen for SNMP requests—both agents and managers—listen on port 161. Each device receives any messages sent and replies back to the client, the SNMP entity that issued the request, which uses an ephemeral port number to identify the requesting process. The second UDP port number is 162, which is reserved for SNMP traps. Having two numbers allows regular messages and traps to be kept separate. Normally, only NMSs would listen on port 162, since agents are not recipients of traps.

> SNMP 预留了两个熟知的 UDP 端口号。第一个是端口 161，这是 SNMP 的通用端口号。所有配置为侦听 SNMP 请求的设备——无论是代理还是管理者——都在端口 161 上侦听。每台设备接收发送给它的消息，并向客户端（即发出请求的 SNMP 实体）返回应答，而请求方使用临时端口号来标识请求进程。第二个 UDP 端口号是 162，它专用于 SNMP 陷阱。使用两个端口号可以将常规消息和陷阱区分开来。通常只有 NMS 会在端口 162 上侦听，因为代理不是陷阱的接收方。

The use of UDP allows SNMP information communication to be streamlined, since there is no need to establish a TCP connection, and since message headers are shorter and processing time slightly reduced. But the use of UDP introduces a couple of issues that SNMP implementations must be concerned with, including message size and lost messages.

> 使用 UDP 可以简化 SNMP 信息的通信流程，因为不需要建立 TCP 连接，而且消息首部更短，处理时间也略有减少。但使用 UDP 也带来了几个 SNMP 实现必须关注的问题，包括消息大小和消息丢失。

### UDP Message Size Issues / UDP 消息大小问题

The first issue is that of message length. SNMP PDUs can carry many MIB objects, which means they could potentially be rather large. However, UDP is limited in the size of message it can carry (where TCP is not). The standards specify that SNMP entities must accept messages up to at least 484 bytes in size. They also recommend that SNMP implementations be able to accept even larger messages, up to 1,472 bytes, which would correspond to the largest size message that can be encapsulated in an Ethernet frame (1,500 bytes, allowing 20 bytes for the IP header and 8 for the UDP header).

> 第一个问题是消息长度。SNMP PDU 可以承载大量 MIB 对象，这意味着它们可能会变得相当大。然而，UDP 对其能够承载的消息大小存在限制（而 TCP 则没有）。标准规定，SNMP 实体必须至少能接收最大为 484 字节的消息。标准还建议 SNMP 实现能够接收更大的消息，最高可达 1,472 字节，这对应于以太网帧中可封装的最大消息大小（1,500 字节减去 20 字节的 IP 首部和 8 字节的 UDP 首部）。

The use of the GetBulkRequest-PDU message type in SNMPv2 and SNMPv3 requires particular care, since it allows a single request to result in many MIB objects being sent back in a response. The Max Repetitions parameter must be chosen conservatively so the SNMP agent doesn’t try to send an enormous message that won’t fit.

> 在 SNMPv2 和 SNMPv3 中使用 GetBulkRequest-PDU 消息类型时需要格外小心，因为它允许单个请求在响应中返回大量 MIB 对象。必须保守地选择 Max Repetitions（最大重复次数）参数，以免 SNMP 代理尝试发送超出大小限制的超大消息。

### Lost Transmission Issues / 传输丢失问题

The second issue with UDP is the price we pay for its efficiency and simplicity: a lack of transport features. UDP doesn’t guarantee data delivery or handle retransmissions, which means a request or reply could, in theory, be lost in transit. Only the device that initially sends a request can know if there was a problem with transport. It sends the request, and if it receives no reply, it knows either the request or response got lost. This puts the responsibility for retransmission on the device that sends the request message.

> UDP 的第二个问题是我们为其高效性和简单性所付出的代价：缺乏传输保障特性。UDP 不保证数据投递，也不处理重传，这意味着请求或应答在理论上可能会在传输过程中丢失。只有最初发送请求的设备才能知道传输是否出了问题。它发出请求后，如果未收到应答，就知道是请求或响应丢失了。这就把重传的责任交给了发送请求消息的设备。

NMSs sending requests to SNMP agents generally use a timer to keep track of how much time has elapsed since a request was sent. If the response doesn’t arrive within a certain time interval, the request is sent again. Because of how SNMP works, having a request be received more than once accidentally will normally not cause any problems (a property known as idempotence). The NMS does need to employ an algorithm to ensure that it does not generate too many retransmissions and clog the network (especially since congestion might be causing the loss of its messages in the first place).

> 向 SNMP 代理发送请求的 NMS 通常会使用定时器来跟踪自发送请求以来所经过的时间。如果响应未在一定时间间隔内到达，就会重新发送该请求。由于 SNMP 的工作方式，请求意外被多次接收通常不会引起任何问题（这一特性称为幂等性，idempotence）。不过，NMS 确实需要采用一种算法，以确保不会产生过多重传而导致网络拥塞（尤其是考虑到最初造成消息丢失的原因很可能就是网络拥塞）。

Since traps are unconfirmed, there is no way for the intended recipient of a trap PDU to know if it did not arrive, nor is there any way for the sender of the trap PDU to know. This is just a weakness in the protocol; the overall reliability of TCP/IP (and the underlying networks) ensures that these messages are not lost very often.

> 由于陷阱是未确认的，因此陷阱 PDU 的预期接收方无法得知它是否未能到达，发送方也同样无法得知。这正是该协议的一个局限性；不过 TCP/IP（以及底层网络）的整体可靠性保证了此类消息不会经常丢失。

> **[Key Concept / 核心概念]** SNMP is designed with a separately defined set of protocol operations and transport mappings, so it can be carried over many different internetworking technologies. The most common of these transport mechanisms is TCP/IP, where SNMP makes use of UDP running over IP, for its efficient and simple communication. The lack of reliability features in UDP means that requests must be tracked by the device sending them and retransmitted if no reply is received. The limited size of UDP messages restricts the amount of information that can be sent in any SNMP PDU.
>
> SNMP 采用分离定义的协议操作集与传输映射集进行设计，因此能够运行在多种不同的互联网络技术之上。其中最常见的传输机制是 TCP/IP，在此环境中 SNMP 利用运行在 IP 之上的 UDP 来实现高效而简单的通信。UDP 缺乏可靠性保障特性，这意味着发送请求的设备必须跟踪请求，并在未收到应答时进行重传。同时，UDP 消息大小的限制也制约了单个 SNMP PDU 中能够发送的信息量。

## SNMP General Message Format / SNMP 通用消息格式

To structure its messages for transport, SNMP uses a special field format, like most protocols. What’s interesting about SNMP, however, is that its standards do not describe the SNMP message format using a simple list of fields the way most TCP/IP standards do. Instead, SNMP messages are defined using the same data description language (Abstract Syntax Notation 1 or ASN.1) that is used to describe MIB objects.

> 为了组织消息以便传输，SNMP 与大多数协议一样使用了一种特殊的字段格式。然而，SNMP 的有趣之处在于，其标准并不像大多数 TCP/IP 标准那样使用简单的字段列表来描述 SNMP 消息格式。相反，SNMP 消息是使用与描述 MIB 对象相同的数据描述语言——抽象语法标记 1（Abstract Syntax Notation 1，ASN.1）来定义的。

The reason for this is that SNMP messages implement the various SNMP protocol operations with the ultimate goal of allowing MIB objects to be conveyed between SNMP entities. These MIB objects become fields within the messages to be sent. The MIB objects carried in SNMP messages are defined using ASN.1 as described in the Structure of Management Information (SMI) standard. So, it makes sense to define SNMP messages and all their fields using the same syntax.

> 之所以这样做，是因为 SNMP 消息实现各种 SNMP 协议操作的最终目标，是在 SNMP 实体之间传递 MIB 对象。这些 MIB 对象会成为待发送消息中的字段。SNMP 消息所承载的 MIB 对象是按照管理信息结构（SMI）标准使用 ASN.1 定义的，因此使用相同的语法来定义 SNMP 消息及其所有字段是合情合理的。

Since all SNMP fields are defined like MIB objects, they are like objects in that they have certain characteristics. Specifically, each field has a name, and its contents are described using one of the standard SMI data types. So, unlike normal message formats where each field has just a name and a length, an SNMP message format field has a name and a syntax, such as Integer, Octet String, or IpAddress. The syntax of the field defines its length and how it is formatted and used.

> 由于所有 SNMP 字段都像 MIB 对象一样定义，它们也具有对象的一些特征。具体来说，每个字段都有一个名称，其内容使用某种标准 SMI 数据类型来描述。因此，与普通消息格式中每个字段只有名称和长度不同，SNMP 消息格式中的字段具有名称和语法（syntax），例如 Integer、Octet String 或 IpAddress。字段的语法定义了它的长度以及它的格式化和使用方式。

Just as regular message formats use integers to represent specific values (for example, the numeric Opcode field in the DNS message header, which indicates the DNS message type), this can be done in SNMP using an enumerated integer type. An example would be the Error Status field, where a range of integer values represents different error conditions.

> 正如常规消息格式使用整数来表示特定值一样（例如 DNS 消息首部中用于指示 DNS 消息类型的数字 Opcode 字段），SNMP 中也可以通过枚举整数类型实现这一点。一个典型的例子是 Error Status（错误状态）字段，其中一系列整数值分别表示不同的错误情况。

The decision to define SNMP messages using ASN.1 allows the message format description to be consistent with how the objects in the format are described, which is nice. Unfortunately, it means that the field formats are very hard to determine from the standards, because they are not described in one place. Instead, the overall message format is defined as a set of components, and those components contain subcomponents that may be defined elsewhere, and so on. In fact, the full message format isn’t even defined in one standard; parts are spread across several standards. So, you can’t look in one place and see the whole message format. Well, I should say that you can’t if you use the standards, but you can if you look here.

> 选择使用 ASN.1 来定义 SNMP 消息可以使消息格式描述与格式中对象的描述方式保持一致，这固然很好。但不幸的是，这也意味着很难直接从标准中理清字段格式，因为它们并不是在一个地方集中描述的。相反，整个消息格式被定义为一组成组件，这些组件又包含可能在其他地方定义的子组件，依此类推。事实上，完整的消息格式甚至没有在同一个标准中定义，而是分散在多个标准之中。因此，你无法在一个地方看到完整的消息格式。好吧，我应该说，如果只看标准文档确实看不到，但在这里你可以看到。

To make things easier for you, I have converted these distributed syntax descriptions into the same tabular field formats I use throughout the rest of this book. I will begin here by describing the general format used for SNMP messages, and in the remainder of the chapter, explore the specific formats used in each version of SNMP.

> 为了方便你阅读，我已将这些分散的语法描述转换为本书其余部分通篇使用的表格字段格式。接下来我将先描述 SNMP 消息使用的通用格式，并在本章余下部分探讨各个 SNMP 版本所使用的具体格式。

### The Difference Between SNMP Messages and PDUs / SNMP 消息与 PDU 的区别

To understand SNMP messages, it is important that you first grasp the difference between SNMP messages and SNMP PDUs. We’ve seen in looking at SNMP protocol operations that the two terms are often used interchangeably. This is because each message carries one PDU, and the PDU is the most important part of the message.

> 要理解 SNMP 消息，首先必须把握 SNMP 消息与 SNMP PDU 之间的区别。在学习 SNMP 协议操作时我们已经看到，这两个术语经常互换使用。这是因为每条消息都承载一个 PDU，而且 PDU 是消息中最重要的部分。

However, strictly speaking, an SNMP PDU and an SNMP message are not exactly the same. The PDU is the actual piece of information that is being communicated between SNMP entities. It is carried within the SNMP message along with a number of header fields, which are used to carry identification and security information. Thus, conceptually, the SNMP message format can be considered to have two overall sections:

> 然而，严格来说，SNMP PDU 和 SNMP 消息并不完全相同。PDU 是在 SNMP 实体之间实际通信的信息单元。它连同若干用于承载标识和安全信息的首部字段一起封装在 SNMP 消息中。因此，从概念上讲，SNMP 消息格式可以认为包含两个总体部分：

- **Message Header** Contains fields used to control how the message is processed, including fields for implementing SNMP security.
> - **消息首部（Message Header）**：包含用于控制消息处理方式的字段，包括用于实现 SNMP 安全性的字段。

- **Message Body (PDU)** Contains the main portion of the message. In this case, the message body is the PDU being transmitted.
> - **消息体（Message Body / PDU）**：包含消息的主要部分。在这里，消息体就是正在传输的 PDU。

The overall SNMP message is sometimes called a wrapper for the PDU, since it encapsulates the PDU and precedes it with additional fields. The distinction between the PDU and the message format as a whole began as a formality in SNMPv1, but it became quite important in later versions. The reason is that it allows the fields used for basic protocol operations (which are in the PDU) to be kept separate from fields used to implement security features. In SNMPv2, the implementation of security became a very big deal indeed, so this flexibility was quite important.

> 整个 SNMP 消息有时被称为 PDU 的封装壳（wrapper），因为它封装了 PDU 并在其前面添加了附加字段。PDU 与整体消息格式之间的区分在 SNMPv1 中最初只是形式上的，但在后续版本中变得相当重要。原因在于，这种设计允许将用于基本协议操作的字段（位于 PDU 中）与用于实现安全特性的字段分离开来。在 SNMPv2 中，安全性的实现确实成为一个非常重要的议题，因此这种灵活性至关重要。

### General PDU Format / 通用 PDU 格式

The fields in each PDU depend on the PDU type, but can be divided into the following general substructure:

> 每个 PDU 中的字段取决于 PDU 类型，但可以划分为以下通用子结构：

- **PDU Control Fields** A set of fields that describe the PDU and communicate information from one SNMP entity to another.
> - **PDU 控制字段（PDU Control Fields）**：一组用于描述 PDU 并在一个 SNMP 实体与另一个 SNMP 实体之间传递信息的字段。

- **PDU Variable Bindings** A set of descriptions of the MIB objects in the PDU. Each object is described as a binding of a name to a value.
> - **PDU 变量绑定（PDU Variable Bindings）**：一组对 PDU 中 MIB 对象的描述。每个对象都被描述为一个名称与值的绑定对。

Each PDU will follow this general structure, which is shown in Figure 68-1, differing only in the number of control fields and variable bindings and how they are used. In theory, each PDU could have a different message format using a distinct set of control fields, but in practice, most PDUs for a given SNMP version use the same control fields (with some exceptions).

> 每个 PDU 都遵循这一通用结构（如图 68-1 所示），区别仅在于控制字段和变量绑定的数量及其使用方式。从理论上讲，每个 PDU 都可以采用使用不同控制字段集合的消息格式，但在实践中，特定 SNMP 版本中的大多数 PDU 都使用相同的控制字段（存在少数例外）。

![Figure 68-1: SNMP general message format / 图 68-1：SNMP 通用消息格式](images/fig_68_1.png)

Each variable binding describes one MIB object. The binding consists of a pair of subfields, one specifying the name of the object in standard SNMP object identifier notation and one its value, formatted to match the object’s SMI syntax. For example, if the object were of type Integer, the value field would be four bytes wide and contain a numeric integer value. Table 68-1 describes the subfield format for each PDU variable binding.

> 每个变量绑定描述一个 MIB 对象。该绑定由一对子字段组成：一个以标准 SNMP 对象标识符表示法指定对象名称，另一个指定其值，并按照对象的 SMI 语法进行格式化。例如，如果对象是 Integer 类型，那么值字段将是 4 字节宽并包含一个数值整数。表 68-1 描述了每个 PDU 变量绑定的子字段格式。

![Table 68-1: SNMP Variable Binding Format / 表 68-1：SNMP 变量绑定格式](images/table_68_1.png)

> **[Key Concept / 核心概念]** The general format of SNMP messages consists of a message header and a message body. The body of the message is also called the protocol data unit, or PDU, and contains a set of PDU control fields and a number of variable bindings. Each variable binding describes one MIB object and consists of the object’s name and value.
>
> SNMP 消息的通用格式由消息首部和消息体组成。消息体也称为协议数据单元（PDU），包含一组 PDU 控制字段和若干变量绑定。每个变量绑定描述一个 MIB 对象，并由该对象的名称和值组成。

## SNMP Version 1 (SNMPv1) Message Format / SNMP 版本 1（SNMPv1）消息格式

The SNMP general message format was first used to define the format of messages in the original SNMP protocol, SNMPv1. This first version of SNMP is probably best known for its relative simplicity compared to the versions that followed it. This is reflected in its message format, which is quite straightforward.

> SNMP 通用消息格式最初用于定义原始 SNMP 协议（SNMPv1）的消息格式。与随后的版本相比，SNMP 的第一个版本或许以其相对简单而著称。这一点也体现在它非常直白的消息格式上。

### SNMPv1 General Message Format / SNMPv1 通用消息格式

The general message format in SNMPv1 is a wrapper consisting of a small header and an encapsulated PDU. Not very many header fields were needed in SNMPv1 because the community-based security method in SNMPv1 is very rudimentary. The overall format for SNMPv1 messages is described in Table 68-2 and illustrated in Figure 68-2.

> SNMPv1 中的通用消息格式是一个由小型首部和被封装 PDU 组成的封装壳。SNMPv1 不需要很多首部字段，因为 SNMPv1 中基于社区（community）的安全机制非常基础。SNMPv1 消息的总体格式如表 68-2 所述，并如图 68-2 所示。

![Table 68-2: SNMP Version 1 (SNMPv1) General Message Format / 表 68-2：SNMP 版本 1（SNMPv1）通用消息格式](images/table_68_2.png)

![Figure 68-2: SNMPv1 general message format / 图 68-2：SNMPv1 通用消息格式](images/fig_68_2.png)

### SNMPv1 PDU Formats / SNMPv1 PDU 格式

All of the PDUs in SNMPv1 have the same format, with one exception: Trap-PDU. The exact semantics of each field in the PDU depend on the particular message. For example, the ErrorStatus field only has meaning in a reply and not a request, and object values are used differently in requests and replies as well.

> SNMPv1 中的所有 PDU 都具有相同的格式，只有一个例外：Trap-PDU。PDU 中每个字段的确切语义取决于具体消息。例如，ErrorStatus 字段仅在应答中有意义而在请求中无意义，对象值在请求和应答中的使用方式也有所不同。

Table 68-3 shows the common format for most of the SNMPv1 PDUs: GetRequest-PDU, GetNextRequest-PDU, SetRequest-PDU, and GetResponse-PDU.

> 表 68-3 展示了大多数 SNMPv1 PDU 的通用格式：GetRequest-PDU、GetNextRequest-PDU、SetRequest-PDU 和 GetResponse-PDU。

![Table 68-3: SNMPv1 Common PDU Format / 表 68-3：SNMPv1 通用 PDU 格式](images/table_68_3.png)

![Table 68-4: SNMPv1 Error Status Field Values / 表 68-4：SNMPv1 错误状态字段值](images/table_68_4.png)

![Figure 68-3: SNMPv1 common PDU format / 图 68-3：SNMPv1 通用 PDU 格式](images/fig_68_3.png)

Table 68-5 describes the special format for the SNMPv1 Trap-PDU, and it is illustrated in Figure 68-4.

> 表 68-5 描述了 SNMPv1 Trap-PDU 的特殊格式，并如图 68-4 所示。

![Table 68-5: SNMPv1 Trap-PDU Format / 表 68-5：SNMPv1 Trap-PDU 格式](images/table_68_5.png)

![Figure 68-4: SNMPv1 Trap-PDU format / 图 68-4：SNMPv1 Trap-PDU 格式](images/fig_68_4.png)

## SNMP Version 2 (SNMPv2) Message Formats / SNMP 版本 2（SNMPv2）消息格式

After SNMPv1 had been in use for several years, certain issues with it were noticed and areas for improvement identified. This led to the development of the original SNMPv2, which was intended to enhance SNMPv1 in many areas, including MIB object definitions, protocol operations, and security. This last area, security, led to the proliferation of SNMPv2 version variants that I described in Chapter 65.

> SNMPv1 使用数年后，人们注意到其中存在一些问题，并确定了需要改进的领域。这促使了原始 SNMPv2 的开发，旨在从多个方面增强 SNMPv1，包括 MIB 对象定义、协议操作和安全性。最后一个领域——安全性，导致了我在第 65 章中描述的多种 SNMPv2 版本变体的出现。

Since there are several different SNMPv2s, there are also several message formats for SNMPv2. This is confusing, but it would be even worse without the modular nature of SNMP messages coming to the rescue. The protocol operations in SNMPv2 were changed from SNMPv1, which necessitated some modifications to the format of SNMPv2 PDUs. However, the protocol operations are the same for all the SNMPv2 variations. The differences between SNMPv2 variants are in the areas of security implementation. Thus, the result of this is that the PDU format is the same for all the SNMPv2 types, while the overall message format differs for each variant. (This is why the distinction between a PDU and a message is not just an academic one!)

> 由于存在多种不同的 SNMPv2，SNMPv2 也就有了多种消息格式。这确实令人困惑，但如果没有 SNMP 消息的模块化特性救场，情况会更糟。SNMPv2 的协议操作相对于 SNMPv1 进行了变更，因此需要对 SNMPv2 PDU 的格式做一些修改。不过，所有 SNMPv2 变体的协议操作都是相同的，它们之间的差异在于安全性的实现。由此产生的结果是：所有 SNMPv2 类型的 PDU 格式都相同，而整体消息格式则因变体而异。（这就是为什么区分 PDU 和消息绝不仅仅是学术上的咬文嚼字！）

During the SNMPv2 divergence, four variations were defined: the original SNMPv2 (SNMPv2p), community-based SNMPv2 (SNMPv2c), user-based SNMPv2 (SNMPv2u), and SNMPv2 asterisk (SNMPv2*). Of these, the first three were documented in sets of SNMP RFC standards, as discussed in Chapter 65; the fourth was not. The structure of the overall message format for each variant is discussed in an administrative or security standard for the variation in question, which makes reference to the shared SNMPv2 standard for the PDU format (RFC 1905).

> 在 SNMPv2 分化期间，定义了四种变体：原始 SNMPv2（SNMPv2p）、基于社区的 SNMPv2（SNMPv2c）、基于用户的 SNMPv2（SNMPv2u）以及 SNMPv2 星号版（SNMPv2*）。正如第 65 章所讨论的，前三种被记录在一系列 SNMP RFC 标准中，而第四种没有。每种变体的整体消息格式结构在其各自的管理或安全标准中加以阐述，这些标准均引用了共享的 SNMPv2 PDU 格式标准（RFC 1905）。

### SNMP Version 2 (SNMPv2p) Message Format / SNMP 版本 2（SNMPv2p）消息格式

The party-based security model is quite complex, but the basic messaging in this version is described through the definition of a management communication, which describes the source and destination party and makes reference to a context for the communication. The overall message format is described in detail in RFC 1445. This information is summarized in Table 68-6 and shown graphically in Figure 68-5.

> 基于参与方（party-based）的安全模型相当复杂，但该版本的基本消息传递是通过定义“管理通信（management communication）”来描述的，其中指定了源参与方和目的参与方，并引用了通信所用的上下文。整体消息格式在 RFC 1445 中有详细描述。表 68-6 汇总了这一信息，图 68-5 以图形方式进行了展示。

![Table 68-6: SNMP Version 2 (SNMPv2p) General Message Format / 表 68-6：SNMP 版本 2（SNMPv2p）通用消息格式](images/table_68_6.png)

![Figure 68-5: SNMPv2p general message format / 图 68-5：SNMPv2p 通用消息格式](images/fig_68_5.png)

### Community-Based SNMP Version 2 (SNMPv2c) Message Format / 基于社区的 SNMP 版本 2（SNMPv2c）消息格式

The community-based version of SNMPv2 was intended to keep the new protocol enhancements introduced by SNMPv2p but go back to the simple SNMPv1 security model. As such, the defining document for SNMPv2c, RFC 1901, specifies that its overall message format is the same as that of SNMPv1, except that the version number is changed. This is shown in Table 68-7 and illustrated in Figure 68-6.

> 基于社区的 SNMPv2 版本旨在保留 SNMPv2p 引入的新协议增强功能，同时回归简单的 SNMPv1 安全模型。因此，SNMPv2c 的定义文档 RFC 1901 规定，其整体消息格式与 SNMPv1 相同，只是更改了版本号。如表 68-7 和图 68-6 所示。

![Table 68-7: Community-Based SNMP Version 2 (SNMPv2c) General Message Format / 表 68-7：基于社区的 SNMP 版本 2（SNMPv2c）通用消息格式](images/table_68_7.png)

![Figure 68-6: SNMPv2c general message format / 图 68-6：SNMPv2c 通用消息格式](images/fig_68_6.png)

### User-Based SNMP Version 2 (SNMPv2u) Message Format / 基于用户的 SNMP 版本 2（SNMPv2u）消息格式

The user-based version of SNMPv2 was defined as an optional security model at the time that SNMPv2c was standardized. RFC 1910 defines the user-based security model and the message format described in Table 68-8 and illustrated in Figure 68-7.

> 在 SNMPv2c 标准化之时，基于用户的 SNMPv2 版本被定义为一种可选的安全模型。RFC 1910 定义了该基于用户的安全模型以及表 68-8 和图 68-7 所示的消息格式。

![Table 68-8: User-Based SNMP Version 2 (SNMPv2u) General Message Format / 表 68-8：基于用户的 SNMP 版本 2（SNMPv2u）通用消息格式](images/table_68_8.png)

![Figure 68-7: SNMPv2u general message format / 图 68-7：SNMPv2u 通用消息格式](images/fig_68_7.png)

![Table 68-9: SNMPv2u Parameter Field Subfields / 表 68-9：SNMPv2u 参数字段子字段](images/table_68_9.png)

### SNMPv2 PDU Formats / SNMPv2 PDU 格式

The format of protocol data units in SNMPv2 is described in RFC 1905, and it is similar to that of SNMPv1. The format for all PDUs in SNMPv2 is the same, except for the GetBulkRequest-PDU message. (Oddly, this includes the Trapv2-PDU message, even though the Trap-PDU message in SNMPv1 used a distinct format.) Table 68-10 shows the common SNMPv2 PDU format. Table 68-11 contains a listing of the different values for the Error Status field and how they are interpreted. Figure 68-8 illustrates the SNMPv2 common PDU format.

> SNMPv2 中协议数据单元的格式在 RFC 1905 中描述，与 SNMPv1 类似。SNMPv2 中所有 PDU 的格式都相同，只有 GetBulkRequest-PDU 消息除外。（奇怪的是，这也包括 Trapv2-PDU 消息，尽管 SNMPv1 中的 Trap-PDU 消息使用了独立的格式。）表 68-10 展示了 SNMPv2 的通用 PDU 格式。表 68-11 列出了 Error Status 字段的不同取值及其含义。图 68-8 展示了 SNMPv2 通用 PDU 格式。

![Table 68-10: SNMPv2 Common PDU Format / 表 68-10：SNMPv2 通用 PDU 格式](images/table_68_10.png)

![Table 68-10 (continued): SNMPv2 Common PDU Format / 表 68-10（续）：SNMPv2 通用 PDU 格式](images/table_68_10_cont.png)

> **[Note / 注意]** The first six Error Status field values (0 to 5) are maintained as used in SNMPv1 for compatibility, but SNMPv2 adds many new error codes that provide more specific indication of the exact nature of an error in a request. The genErr code is still used only when none of the specific error types (either the old codes or the new ones) apply.
>
> 为了保持兼容性，前六个 Error Status 字段值（0 到 5）沿用了 SNMPv1 中的定义，但 SNMPv2 新增了许多错误代码，能够更具体地指明请求中错误的确切性质。genErr 代码仍然仅在没有任何具体错误类型（无论是旧代码还是新代码）适用时使用。

![Table 68-11: SNMPv2 PDU Error Status Field Values / 表 68-11：SNMPv2 PDU 错误状态字段值](images/table_68_11.png)

![Table 68-11 (continued): SNMPv2 PDU Error Status Field Values / 表 68-11（续）：SNMPv2 PDU 错误状态字段值](images/table_68_11_cont.png)

![Figure 68-8: SNMPv2 common PDU format / 图 68-8：SNMPv2 通用 PDU 格式](images/fig_68_8.png)

The special format of the SNMPv2 GetBulkRequest-PDU message is shown in Table 68-12 and illustrated in Figure 68-9.

> SNMPv2 GetBulkRequest-PDU 消息的特殊格式如表 68-12 所示，并如图 68-9 所示。

![Figure 68-9: SNMPv2 GetBulkRequest-PDU format / 图 68-9：SNMPv2 GetBulkRequest-PDU 格式](images/fig_68_9.png)

![Table 68-12: SNMPv2 GetBulkRequest-PDU Format / 表 68-12：SNMPv2 GetBulkRequest-PDU 格式](images/table_68_12.png)

Chapter 67 contains full details on how the Non Repeaters and Max Repetitions fields are used.

> 第 67 章详细介绍了 Non Repeaters（非重复项）和 Max Repetitions（最大重复次数）字段的使用方法。

## SNMP Version 3 (SNMPv3) Message Format / SNMP 版本 3（SNMPv3）消息格式

In the late 1990s, SNMPv3 was created to resolve the problems that occurred with the many different variations of SNMPv2. The SNMPv3 Framework adopts many components that were created in SNMPv2, including the SNMPv2 protocol operations, PDU types, and PDU format. The significant changes made in SNMPv3 include a more flexible way of defining security methods and parameters to allow the coexistence of multiple security techniques.

> 20 世纪 90 年代末，SNMPv3 应运而生，旨在解决 SNMPv2 众多变体所带来的问题。SNMPv3 框架沿用了许多在 SNMPv2 中创建的组件，包括 SNMPv2 协议操作、PDU 类型和 PDU 格式。SNMPv3 做出的重大改进之一，是采用了更加灵活的方式来定义安全方法和参数，从而允许多种安全技术共存。

The general message format for SNMPv3 still follows the same idea of an overall message wrapper that contains a header and an encapsulated PDU, but it is further refined. The fields in the header have themselves been divided into those dealing with security and those that do not deal with security matters. The fields not related to security are common to all SNMPv3 implementations. The use of the security fields can be tailored by each SNMPv3 security model, and processed by the module in an SNMP entity that deals with security. This solution provides considerable flexibility while avoiding the problems that plagued SNMPv2.

> SNMPv3 的通用消息格式仍然沿用整体消息封装壳包含首部和被封装 PDU 的思路，但对其做了进一步细化。首部中的字段本身又被划分为处理安全事务的字段和不涉及安全事务的字段。与安全无关的字段对所有 SNMPv3 实现都是通用的；而安全字段的使用方式则可以由各个 SNMPv3 安全模型按需定制，并由 SNMP 实体中负责安全的模块进行处理。这一解决方案在提供极大灵活性的同时，避免了曾困扰 SNMPv2 的问题。

The overall SNMPv3 message format is described in RFC 3412, which specifies its message processing and dispatching. Table 68-13 describes the SNMPv3 message format, and it is illustrated in Figure 68-10.

> SNMPv3 的整体消息格式在 RFC 3412 中描述，该文档规定了消息处理和分发机制。表 68-13 描述了 SNMPv3 消息格式，图 68-10 对其进行了图示说明。

![Figure 68-10: SNMPv3 general message format / 图 68-10：SNMPv3 通用消息格式](images/fig_68_10.png)

![Table 68-13: SNMP Version 3 (SNMPv3) General Message Format / 表 68-13：SNMP 版本 3（SNMPv3）通用消息格式](images/table_68_13.png)

![Table 68-13 (continued): SNMP Version 3 (SNMPv3) General Message Format / 表 68-13（续）：SNMP 版本 3（SNMPv3）通用消息格式](images/table_68_13_cont.png)

![Table 68-14: SNMPv3 Msg Flags Subfields / 表 68-14：SNMPv3 Msg Flags 子字段](images/table_68_14.png)

![Table 68-15: SNMPv3 Scoped PDU Subfields / 表 68-15：SNMPv3 Scoped PDU 子字段](images/table_68_15.png)

Fortunately, SNMPv3 uses the protocol operations from SNMPv2, as described in RFC 3416, which is just an update of RFC 1904. Thus, the PDU formats for SNMPv3 are the same as those of SNMPv2 (see Tables 68-10 through 68-12 and Figures 68-8 and 68-9).

> 幸运的是，SNMPv3 沿用了 SNMPv2 的协议操作（如 RFC 3416 所述，它只是 RFC 1904 的更新版本）。因此，SNMPv3 的 PDU 格式与 SNMPv2 相同（参见表 68-10 至表 68-12 以及图 68-8 和图 68-9）。

# Chapter 69: TCP/IP Remote Network Monitoring (RMON) / 第 69 章：TCP/IP 远程网络监控（RMON）

We’ve seen in the preceding chapters of this part that the Simple Network Management Protocol (SNMP) defines both a framework and a specific protocol for exchanging network information on a TCP/IP internetwork. The general model used by SNMP is that of a network management station (NMS) that sends requests to SNMP agents running on managed devices. The SNMP agents may also initiate certain types of communication by sending trap messages to tell the NMS when particular events occur.

> 在本部分的前面几章中，我们已经看到简单网络管理协议（SNMP）既定义了一个框架，也定义了一种在 TCP/IP 互联网络上交换网络信息的具体协议。SNMP 采用的一般模型是：网络管理站（NMS）向运行在被管设备上的 SNMP 代理发送请求。SNMP 代理也可以在特定事件发生时通过向 NMS 发送陷阱消息来主动发起某些类型的通信。

This model works well, which is why SNMP has become so popular. However, one fundamental limitation of the protocol and the model it uses is that it is oriented around the communication of network information from SNMP agents that are normally part of regular TCP/IP devices, such as hosts and routers. The amount of information gathered by these devices is usually somewhat limited, because obviously hosts and routers have real work to do—that is, doing the jobs of being hosts and routers. They can’t devote themselves to network management tasks.

> 这一模型运行良好，这也是 SNMP 如此流行的原因。然而，该协议及其所用模型的一个根本局限在于，它围绕的是从 SNMP 代理传递网络信息，而这些代理通常集成在主机、路由器等常规 TCP/IP 设备中。这些设备能够收集的信息量通常比较有限，因为显然主机和路由器还有本职工作要做——也就是充当主机和路由器。它们无法全身心投入到网络管理任务中。

Thus, in situations where more information is needed about a network than is gathered by traditional devices, administrators often use special hardware units called network analyzers, monitors, or probes. These are dedicated pieces of equipment that are connected to a network and used strictly for the purpose of gathering statistics and watching for events of interest or concern to the administrator. It would obviously be very useful if these devices could use SNMP to allow the information they gather to be retrieved, and to let them generate traps when they notice something important. To enable this, the Remote Network Monitoring (RMON) specification was created.

> 因此，当需要比传统设备所能收集的更详尽的网络信息时，管理员通常会使用称为网络分析仪、监控器或探针（probe）的专用硬件设备。这些专用设备连接到网络上，专门用于收集统计数据并监视管理员感兴趣或关注的事件。显然，如果这些设备能够通过 SNMP 让外部检索它们收集的信息，并在发现重要情况时生成陷阱，将会非常有用。为此，人们制定了远程网络监控（RMON）规范。

## RMON Standards / RMON 标准

RMON is often called a protocol, and you will sometimes see SNMP and RMON referred to as the TCP/IP network management protocols. However, RMON really isn’t a separate protocol at all—it defines no protocol operations. RMON is actually part of SNMP, and the RMON specification is simply a management information base (MIB) module that defines a particular set of MIB objects for use by network monitoring probes. Architecturally, it is just one of the many MIB modules that compose the SNMP Framework.

> RMON 常被称为一种协议，你有时会看到人们把 SNMP 和 RMON 合称为 TCP/IP 网络管理协议。然而，RMON 实际上根本不是一个独立的协议——它没有定义任何协议操作。RMON 其实是 SNMP 的一部分，RMON 规范不过是一个管理信息库（MIB）模块，它定义了一组供网络监控探针使用的特定 MIB 对象。从架构上讲，它只是构成 SNMP 框架的众多 MIB 模块之一。

> **[Key Concept / 核心概念]** SNMP Remote Network Monitoring (RMON) was created to enable the efficient management of networks using dedicated management devices such as network analyzers, monitors, or probes. RMON is often called a protocol, but it does not define any new protocol operations. It is actually an MIB module for SNMP that describes objects that permit advanced network management capabilities.
>
> SNMP 远程网络监控（RMON）是为了利用网络分析仪、监控器或探针等专用管理设备实现高效网络管理而创建的。RMON 常被称为一种协议，但它并没有定义任何新的协议操作。它实际上是 SNMP 的一个 MIB 模块，描述了用于实现高级网络管理功能的对象。

The first standard documenting RMON was RFC 1271, “Remote Network Monitoring Management Information Base,” published in 1991. RFC 1271 was replaced by RFC 1757 in 1995, which made a couple of changes to the specification. RFC 2819, published in May 2000, updates RMON to use the new Structure of Management Information version 2 (SMIv2) specification that is part of SNMPv2 but is functionally the same as RFC 1757.

> 记录 RMON 的第一个标准是 1991 年发布的 RFC 1271《远程网络监控管理信息库》。1995 年，RFC 1757 取代了 RFC 1271，并对规范做了一些修改。2000 年 5 月发布的 RFC 2819 更新了 RMON，使其采用作为 SNMPv2 一部分的新管理信息结构版本 2（SMIv2）规范，但在功能上与 RFC 1757 相同。

## RMON MIB Hierarchy and Object Groups / RMON MIB 层次结构与对象组

Since RMON is a MIB module, it consists almost entirely of descriptions for MIB objects, each with the standard characteristics belonging to all such objects. All the objects within RMON are arranged into the SNMP object name hierarchy within the rmon group, which is group number 16 within the SNMP mib (mib-2) object tree, 1.3.6.1.2.1. So, all RMON objects have identifiers starting with 1.3.6.1.2.1.16. This single RMON group is broken down into several lower-level groups that provide more structure for the RMON objects defined by the specification. Figure 69-1 shows this structure.

> 由于 RMON 是一个 MIB 模块，它几乎完全由对 MIB 对象的描述组成，每个对象都具有此类对象所共有的标准特征。RMON 中的所有对象都被组织在 SNMP 对象名称层次结构中的 rmon 组下，该组是 SNMP mib（mib-2）对象树（1.3.6.1.2.1）中的第 16 号组。因此，所有 RMON 对象的标识符都以 1.3.6.1.2.1.16 开头。这单一的 RMON 组又被细分为若干下级组，为规范定义的 RMON 对象提供更清晰的结构。图 69-1 展示了这一结构。

Table 69-1 describes each of the RMON groups, showing its name, group code (which is used as the prefix for object descriptors in the group), and RMON group number and SNMP object hierarchy identifier.

> 表 69-1 描述了每一个 RMON 组，列出了它的名称、组代码（用作该组中对象描述符的前缀）、RMON 组编号以及 SNMP 对象层次结构标识符。

![Figure 69-1: SNMP Remote Network Monitoring (RMON) MIB hierarchy / 图 69-1：SNMP 远程网络监控（RMON）MIB 层次结构](images/fig_69_1.png)

RMON uses a special MIB module, rmon(16), which fits into the overall SNMP object hierarchy tree under mib/mib-2(1) within mgmt(2)—just like other MIB object groups such as sys(1) and if(2); see Figure 66-2 in Chapter 66. Within this group, which has the group identifier 1.3.6.1.2.1.16, are nine subgroups of RMON objects.

> RMON 使用一个特殊的 MIB 模块 rmon(16)，它位于整体 SNMP 对象层次树中 mgmt(2) 下的 mib/mib-2(1) 分支内——就像 sys(1) 和 if(2) 等其他 MIB 对象组一样（参见第 66 章的图 66-2）。在这个组标识符为 1.3.6.1.2.1.16 的组下面，包含九个 RMON 对象子组。

![Table 69-1: SNMP RMON MIB Object Groups / 表 69-1：SNMP RMON MIB 对象组](images/table_69_1.png)

![Table 69-1 (continued): SNMP RMON MIB Object Groups / 表 69-1（续）：SNMP RMON MIB 对象组](images/table_69_1_cont.png)

The original RMON standard was heavily oriented around Ethernet local area networks (LANs), and you can see some of that in Table 69-1. Probes can also gather and report information related to other networking technologies by using other RMON groups created for that purpose. The best example of this was the definition of a set of groups specifically for Token Ring, which was defined in RFC 1513 in 1993.

> 最初的 RMON 标准高度面向以太网局域网（LAN），从表 69-1 中也能看出这一点。探针还可以通过使用专为其他网络技术创建的 RMON 组来收集和报告相关信息。最好的例子是 1993 年在 RFC 1513 中专门为令牌环（Token Ring）定义的一组 RMON 对象组。

## RMON Alarms, Events, and Statistics / RMON 警报、事件与统计

Alarms and events are particularly useful constructs in RMON, as they allow the immediate communication of important information to an NMS. The administrator has full control over what conditions will cause an alarm to be sounded and how an event is generated. This includes specifying which variables or statistics to monitor, how often to check them, and what values will trigger an alarm. A log entry may also be recorded when an event occurs. If an event results in transmission of a trap message, the administrator will thus be notified and can decide how to respond, depending on the severity of the event.

> 警报（alarm）和事件（event）是 RMON 中特别有用的构造，因为它们允许将重要信息立即传达给 NMS。管理员可以完全控制触发警报的条件以及事件的生成方式。这包括指定要监控哪些变量或统计数据、多久检查一次以及什么取值会触发警报。事件发生时还可以记录一条日志条目。如果某个事件导致发送陷阱消息，管理员便会收到通知，并可根据事件的严重程度决定如何响应。

Like all MIB modules and groups, a particular manufacturer may decide which RMON groups to implement. However, certain groups—such as alarm and event—are related, and some groups—such as statistics—are usually implemented in all RMON probes. Obviously, when RMON is used, the NMS must be aware of RMON groups and must allow a network management application to be run that will exploit the capabilities of the RMON MIB objects.

> 与所有 MIB 模块和对象组一样，具体厂商可以自行决定实现哪些 RMON 组。不过，某些组（如 alarm 和 event）彼此相关，而某些组（如 statistics）通常会在所有 RMON 探针中实现。显然，使用 RMON 时，NMS 必须能够识别 RMON 组，并必须允许运行能够充分利用 RMON MIB 对象功能的网络管理应用程序。
