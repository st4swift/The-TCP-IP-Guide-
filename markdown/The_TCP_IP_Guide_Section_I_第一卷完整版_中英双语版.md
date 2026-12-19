# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 《TCP/IP 指南》第一卷完整版：TCP/IP 概述与背景信息（引言 + 第 1–8 章）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Introduction（引言）+ Section I: Part I-1 网络基础（第 1–4 章）、Part I-2 OSI 参考模型（第 5–7 章）、Part I-3 TCP/IP 协议族与架构（第 8 章），原书第 70–209 页，含全部 21 幅原尺寸插图与 19 幅原版表格

## Table of Contents / 目录

- [Introduction / 引言](#introduction-引言)
  - [Goals of The TCP/IP Guide / 《TCP/IP 指南》的目标](#goals-of-the-tcpip-guide-tcpip-指南的目标)
  - [Scope of The TCP/IP Guide / 《TCP/IP 指南》的涵盖范围](#scope-of-the-tcpip-guide-tcpip-指南的涵盖范围)
  - [The TCP/IP Guide Features / 《TCP/IP 指南》的特色](#the-tcpip-guide-features-tcpip-指南的特色)
  - [The TCP/IP Guide Online! / 《TCP/IP 指南》在线版！](#the-tcpip-guide-online-tcpip-指南在线版)
  - [Your Feedback and Suggestions / 您的反馈与建议](#your-feedback-and-suggestions-您的反馈与建议)
- [Section I: TCP/IP Overview and Background Information / 第一卷：TCP/IP 概述与背景信息](#section-i-tcpip-overview-and-background-information-第一卷tcpip-概述与背景信息)
  - [Part I-1: Networking Fundamentals / 第 I-1 部分：网络基础](#part-i-1-networking-fundamentals-第-i-1-部分网络基础)
- [Chapter 1: Networking Introduction, Characteristics, and Types / 第 1 章 网络概述、特征与类型](#chapter-1-networking-introduction-characteristics-and-types-第-1-章-网络概述特征与类型)
  - [Introduction to Networking / 网络概述](#introduction-to-networking-网络概述)
    - [What Is Networking? / 什么是网络？](#what-is-networking-什么是网络)
    - [The Advantages and Benefits of Networking / 网络的优势与益处](#the-advantages-and-benefits-of-networking-网络的优势与益处)
    - [The Disadvantages and Costs of Networking / 网络的劣势与成本](#the-disadvantages-and-costs-of-networking-网络的劣势与成本)
  - [Fundamental Network Characteristics / 网络的基本特征](#fundamental-network-characteristics-网络的基本特征)
    - [Networking Layers, Models, and Architectures / 网络分层、模型与架构](#networking-layers-models-and-architectures-网络分层模型与架构)
    - [Protocols: What Are They, Anyway? / 协议：它们究竟是什么？](#protocols-what-are-they-anyway-协议它们究竟是什么)
    - [Circuit-Switching and Packet-Switching Networks / 电路交换与分组交换网络](#circuit-switching-and-packet-switching-networks-电路交换与分组交换网络)
      - [Circuit Switching / 电路交换](#circuit-switching-电路交换)
      - [Packet Switching / 分组交换](#packet-switching-分组交换)
      - [Which Switching Method to Choose? / 应当选择哪种交换方式？](#which-switching-method-to-choose-应当选择哪种交换方式)
    - [Connection-Oriented and Connectionless Protocols / 面向连接与无连接协议](#connection-oriented-and-connectionless-protocols-面向连接与无连接协议)
    - [Messages: Packets, Frames, Datagrams, and Cells / 消息：分组、帧、数据报与信元](#messages-packets-frames-datagrams-and-cells-消息分组帧数据报与信元)
    - [Message Formatting: Headers, Payloads, and Footers / 消息格式：首部、载荷与尾部](#message-formatting-headers-payloads-and-footers-消息格式首部载荷与尾部)
    - [Message Addressing and Transmission Methods: Unicast, Broadcast, and Multicast / 消息寻址与传输方式：单播、广播与组播](#message-addressing-and-transmission-methods-unicast-broadcast-and-multicast-消息寻址与传输方式单播广播与组播)
  - [Network Structural Models and Client-Server and Peer-to-Peer Networking / 网络结构模型：客户端-服务器与对等网络](#network-structural-models-and-client-server-and-peer-to-peer-networking-网络结构模型客户端-服务器与对等网络)
  - [Types and Sizes of Networks / 网络的类型与规模](#types-and-sizes-of-networks-网络的类型与规模)
  - [Segments, Networks, Subnetworks, and Internetworks / 网段、网络、子网与互联网络](#segments-networks-subnetworks-and-internetworks-网段网络子网与互联网络)
  - [The Internet, Intranets, and Extranets / 互联网、内联网与外联网](#the-internet-intranets-and-extranets-互联网内联网与外联网)
- [Chapter 2: Network Performance Issues and Concepts / 第 2 章 网络性能问题与概念](#chapter-2-network-performance-issues-and-concepts-第-2-章-网络性能问题与概念)
  - [Putting Network Performance in Perspective / 正确看待网络性能](#putting-network-performance-in-perspective-正确看待网络性能)
  - [Balancing Network Performance with Key Nonperformance Characteristics / 平衡网络性能与关键非性能特性](#balancing-network-performance-with-key-nonperformance-characteristics-平衡网络性能与关键非性能特性)
  - [Performance Measurements: Speed, Bandwidth, Throughput, and Latency / 性能度量指标：速率、带宽、吞吐量与延迟](#performance-measurements-speed-bandwidth-throughput-and-latency-性能度量指标速率带宽吞吐量与延迟)
    - [Speed / 速率](#speed-速率)
    - [Bandwidth / 带宽](#bandwidth-带宽)
    - [Throughput / 吞吐量](#throughput-吞吐量)
    - [Latency / 延迟](#latency-延迟)
    - [Summary of Performance Measurements / 性能度量指标小结](#summary-of-performance-measurements-性能度量指标小结)
  - [Understanding Performance Measurement Units / 理解性能度量单位](#understanding-performance-measurement-units-理解性能度量单位)
    - [Bits and Bytes / 比特与字节](#bits-and-bytes-比特与字节)
    - [Baud / 波特](#baud-波特)
  - [Theoretical and Real-World Throughput, and Factors Affecting Network Performance / 理论吞吐量、实际吞吐量及影响网络性能的因素](#theoretical-and-real-world-throughput-and-factors-affecting-network-performance-理论吞吐量实际吞吐量及影响网络性能的因素)
    - [Normal Network Overhead / 正常网络开销](#normal-network-overhead-正常网络开销)
    - [External Performance Limiters / 外部性能限制因素](#external-performance-limiters-外部性能限制因素)
    - [Network Configuration Problems / 网络配置问题](#network-configuration-problems-网络配置问题)
    - [Asymmetry / 非对称性](#asymmetry-非对称性)
  - [Simplex, Full-Duplex, and Half-Duplex Operation / 单工、全双工与半双工工作模式](#simplex-full-duplex-and-half-duplex-operation-单工全双工与半双工工作模式)
    - [Simplex Operation / 单工模式](#simplex-operation-单工模式)
    - [Half-Duplex Operation / 半双工模式](#half-duplex-operation-半双工模式)
    - [Full-Duplex Operation / 全双工模式](#full-duplex-operation-全双工模式)
  - [Quality of Service (QoS) / 服务质量（QoS）](#quality-of-service-qos-服务质量qos)
- [Chapter 3: Network Standards and Standards Organizations / 第 3 章 网络标准与标准化组织](#chapter-3-network-standards-and-standards-organizations-第-3-章-网络标准与标准化组织)
  - [Proprietary, Open, and De Facto Standards / 专有标准、开放标准与事实标准](#proprietary-open-and-de-facto-standards-专有标准开放标准与事实标准)
    - [Proprietary Standards / 专有标准](#proprietary-standards-专有标准)
    - [Open Standards / 开放标准](#open-standards-开放标准)
    - [De Facto Standards / 事实标准](#de-facto-standards-事实标准)
  - [Networking Standards / 网络标准](#networking-standards-网络标准)
  - [International Networking Standards Organizations / 国际网络标准化组织](#international-networking-standards-organizations-国际网络标准化组织)
  - [Networking Industry Groups / 网络行业组织](#networking-industry-groups-网络行业组织)
  - [Internet Standards Organizations (ISOC, IAB, IESG, IETF, IRSG, and IRTF) / 互联网标准化组织（ISOC、IAB、IESG、IETF、IRSG 与 IRTF）](#internet-standards-organizations-isoc-iab-iesg-ietf-irsg-and-irtf-互联网标准化组织isociabiesgietfirsg-与-irtf)
  - [Internet Registration Authorities and Registries (IANA, ICANN, APNIC, ARIN, LACNIC, and RIPE NCC) / 互联网注册管理机构与注册库（IANA、ICANN、APNIC、ARIN、LACNIC 与 RIPE NCC）](#internet-registration-authorities-and-registries-iana-icann-apnic-arin-lacnic-and-ripe-ncc-互联网注册管理机构与注册库ianaicannapnicarinlacnic-与-ripe-ncc)
    - [Internet Centralized Registration Authorities / 互联网集中式注册管理机构](#internet-centralized-registration-authorities-互联网集中式注册管理机构)
    - [Modern Hierarchy of Registration Authorities / 现代注册管理机构的层次结构](#modern-hierarchy-of-registration-authorities-现代注册管理机构的层次结构)
  - [Internet Standards and the Request for Comment (RFC) Process / 互联网标准与征求意见稿（RFC）流程](#internet-standards-and-the-request-for-comment-rfc-process-互联网标准与征求意见稿rfc流程)
    - [RFC Categories / RFC 分类](#rfc-categories-rfc-分类)
    - [The Internet Standardization Process / 互联网标准化流程](#the-internet-standardization-process-互联网标准化流程)
- [Chapter 4: A Review of Data Representation and the Mathematics of Computing / 第 4 章 数据表示与计算数学回顾](#chapter-4-a-review-of-data-representation-and-the-mathematics-of-computing-第-4-章-数据表示与计算数学回顾)
  - [Binary Information and Representation: Bits, Bytes, Nibbles, Octets, and Characters / 二进制信息与表示：比特、字节、半字节、八位字节和字符](#binary-information-and-representation-bits-bytes-nibbles-octets-and-characters-二进制信息与表示比特字节半字节八位字节和字符)
    - [Binary Information / 二进制信息](#binary-information-二进制信息)
    - [Binary Information Representation and Groups / 二进制信息表示与分组](#binary-information-representation-and-groups-二进制信息表示与分组)
    - [Byte Versus Octet / 字节与八位字节](#byte-versus-octet-字节与八位字节)
  - [Decimal, Binary, Octal, and Hexadecimal Numbers / 十进制、二进制、八进制和十六进制数](#decimal-binary-octal-and-hexadecimal-numbers-十进制二进制八进制和十六进制数)
    - [Binary Numbers and Their Decimal Equivalents / 二进制数及其等值十进制数](#binary-numbers-and-their-decimal-equivalents-二进制数及其等值十进制数)
    - [Making Binary Numbers Easier to Use by Grouping Bits / 通过位分组使二进制数更易于使用](#making-binary-numbers-easier-to-use-by-grouping-bits-通过位分组使二进制数更易于使用)
      - [Octal Numbers / 八进制数](#octal-numbers-八进制数)
      - [Hexadecimal Numbers / 十六进制数](#hexadecimal-numbers-十六进制数)
  - [Decimal, Binary, Octal, and Hexadecimal Number Conversion / 十进制、二进制、八进制和十六进制数制转换](#decimal-binary-octal-and-hexadecimal-number-conversion-十进制二进制八进制和十六进制数制转换)
    - [Binary, Octal, and Hexadecimal Conversions / 二进制、八进制和十六进制之间的转换](#binary-octal-and-hexadecimal-conversions-二进制八进制和十六进制之间的转换)
    - [Conversion from Binary, Octal, or Hexadecimal to Decimal / 从二进制、八进制或十六进制转换为十进制](#conversion-from-binary-octal-or-hexadecimal-to-decimal-从二进制八进制或十六进制转换为十进制)
    - [Conversion from Decimal to Binary, Octal, or Hexadecimal / 从十进制转换为二进制、八进制或十六进制](#conversion-from-decimal-to-binary-octal-or-hexadecimal-从十进制转换为二进制八进制或十六进制)
      - [Conversion from Decimal to Binary / 从十进制转换为二进制](#conversion-from-decimal-to-binary-从十进制转换为二进制)
      - [Conversion from Decimal to Octal or Hexadecimal / 从十进制转换为八进制或十六进制](#conversion-from-decimal-to-octal-or-hexadecimal-从十进制转换为八进制或十六进制)
  - [Binary, Octal, and Hexadecimal Arithmetic / 二进制、八进制和十六进制算术运算](#binary-octal-and-hexadecimal-arithmetic-二进制八进制和十六进制算术运算)
    - [Binary Arithmetic / 二进制算术运算](#binary-arithmetic-二进制算术运算)
    - [Octal and Hexadecimal Arithmetic / 八进制和十六进制算术运算](#octal-and-hexadecimal-arithmetic-八进制和十六进制算术运算)
  - [Boolean Logic and Logical Functions / 布尔逻辑与逻辑函数](#boolean-logic-and-logical-functions-布尔逻辑与逻辑函数)
    - [Boolean Logical Functions / 布尔逻辑函数](#boolean-logical-functions-布尔逻辑函数)
      - [NOT / 非（NOT）](#not-非not)
      - [AND and OR / 与（AND）和或（OR）](#and-and-or-与and和或or)
      - [Exclusive-OR (XOR or EOR) / 异或（XOR 或 EOR）](#exclusive-or-xor-or-eor-异或xor-或-eor)
    - [Combining Boolean Expressions / 组合布尔表达式](#combining-boolean-expressions-组合布尔表达式)
  - [Bit Masking (Setting, Clearing, and Inverting) Using Boolean Logical Functions / 使用布尔逻辑函数进行位掩码操作（置位、清零与取反）](#bit-masking-setting-clearing-and-inverting-using-boolean-logical-functions-使用布尔逻辑函数进行位掩码操作置位清零与取反)
    - [Setting Groups of Bits with OR / 使用 OR（或）运算批量置位](#setting-groups-of-bits-with-or-使用-or或运算批量置位)
    - [Clearing Bits with AND / 使用 AND（与）运算清零位](#clearing-bits-with-and-使用-and与运算清零位)
    - [Inverting Bits with XOR / 使用 XOR（异或）运算对位取反](#inverting-bits-with-xor-使用-xor异或运算对位取反)
- [Part I-2: The Open Systems Interconnection (OSI) Reference Model / 第 I-2 部分：开放系统互连（OSI）参考模型](#part-i-2-the-open-systems-interconnection-osi-reference-model-第-i-2-部分开放系统互连osi参考模型)
- [Chapter 5: General OSI Reference Model Issues and Concepts / 第 5 章 OSI 参考模型的一般问题与概念](#chapter-5-general-osi-reference-model-issues-and-concepts-第-5-章-osi-参考模型的一般问题与概念)
  - [History of the OSI Reference Model / OSI 参考模型的历史](#history-of-the-osi-reference-model-osi-参考模型的历史)
  - [General Reference Model Issues / 参考模型的一般问题](#general-reference-model-issues-参考模型的一般问题)
    - [The Benefits of Networking Models / 网络模型的优势](#the-benefits-of-networking-models-网络模型的优势)
    - [Why Understanding the OSI Reference Model Is Important to You / 为什么理解 OSI 参考模型对你很重要](#why-understanding-the-osi-reference-model-is-important-to-you-为什么理解-osi-参考模型对你很重要)
    - [How to Use the OSI Reference Model / 如何使用 OSI 参考模型](#how-to-use-the-osi-reference-model-如何使用-osi-参考模型)
    - [Other Network Architectures and Protocol Stacks / 其他网络架构与协议栈](#other-network-architectures-and-protocol-stacks-其他网络架构与协议栈)
  - [Key OSI Reference Model Concepts / OSI 参考模型的核心概念](#key-osi-reference-model-concepts-osi-参考模型的核心概念)
    - [OSI Reference Model Networking Layers, Sublayers, and Layer Groupings / OSI 参考模型的网络层次、子层与层次分组](#osi-reference-model-networking-layers-sublayers-and-layer-groupings-osi-参考模型的网络层次子层与层次分组)
    - [“N” Notation and Other OSI Model Layer Terminology / “N”记法及其他 OSI 模型层次术语](#n-notation-and-other-osi-model-layer-terminology-n记法及其他-osi-模型层次术语)
    - [Interfaces: Vertical (Adjacent Layer) Communication / 接口：垂直（相邻层）通信](#interfaces-vertical-adjacent-layer-communication-接口垂直相邻层通信)
    - [Protocols: Horizontal (Corresponding Layer) Communication / 协议：水平（对应层）通信](#protocols-horizontal-corresponding-layer-communication-协议水平对应层通信)
    - [Data Encapsulation, Protocol Data Units (PDUs), and Service Data Units (SDUs) / 数据封装、协议数据单元（PDU）与服务数据单元（SDU）](#data-encapsulation-protocol-data-units-pdus-and-service-data-units-sdus-数据封装协议数据单元pdu与服务数据单元sdu)
    - [Indirect Device Connection and Message Routing / 间接设备连接与报文路由](#indirect-device-connection-and-message-routing-间接设备连接与报文路由)
- [Chapter 6: OSI Reference Model Layers / 第 6 章 OSI 参考模型各层详解](#chapter-6-osi-reference-model-layers-第-6-章-osi-参考模型各层详解)
  - [Physical Layer (Layer 1) / 物理层（第 1 层）](#physical-layer-layer-1-物理层第-1-层)
  - [Data Link Layer (Layer 2) / 数据链路层（第 2 层）](#data-link-layer-layer-2-数据链路层第-2-层)
  - [Network Layer (Layer 3) / 网络层（第 3 层）](#network-layer-layer-3-网络层第-3-层)
  - [Transport Layer (Layer 4) / 传输层（第 4 层）](#transport-layer-layer-4-传输层第-4-层)
  - [Session Layer (Layer 5) / 会话层（第 5 层）](#session-layer-layer-5-会话层第-5-层)
  - [Presentation Layer (Layer 6) / 表示层（第 6 层）](#presentation-layer-layer-6-表示层第-6-层)
  - [Application Layer (Layer 7) / 应用层（第 7 层）](#application-layer-layer-7-应用层第-7-层)
- [Chapter 7: OSI Reference Model Summary / 第 7 章 OSI 参考模型总结](#chapter-7-osi-reference-model-summary-第-7-章-osi-参考模型总结)
  - [Understanding the OSI Model: An Analogy / 理解 OSI 模型：一个类比](#understanding-the-osi-model-an-analogy-理解-osi-模型一个类比)
  - [Remembering the OSI Model Layers: Some Mnemonics / 记忆 OSI 模型各层：几个助记口诀](#remembering-the-osi-model-layers-some-mnemonics-记忆-osi-模型各层几个助记口诀)
  - [Summarizing the OSI Model Layers: A Summary Chart / 总结 OSI 模型各层：汇总表](#summarizing-the-osi-model-layers-a-summary-chart-总结-osi-模型各层汇总表)
- [Part I-3: TCP/IP Protocol Suite and Architecture / 第 I-3 部分：TCP/IP 协议族与架构](#part-i-3-tcpip-protocol-suite-and-architecture-第-i-3-部分tcpip-协议族与架构)
- [Chapter 8: TCP/IP Protocol Suite and Architecture / 第 8 章 TCP/IP 协议族与架构](#chapter-8-tcpip-protocol-suite-and-architecture-第-8-章-tcpip-协议族与架构)
  - [TCP/IP Overview and History / TCP/IP 概述与历史](#tcpip-overview-and-history-tcpip-概述与历史)
    - [TCP/IP History and Development / TCP/IP 的历史与发展](#tcpip-history-and-development-tcpip-的历史与发展)
    - [Important Factors in the Success of TCP/IP / TCP/IP 成功的重要因素](#important-factors-in-the-success-of-tcpip-tcpip-成功的重要因素)
      - [Integrated Addressing System / 一体化寻址系统](#integrated-addressing-system-一体化寻址系统)
      - [Design for Routing / 面向路由的设计](#design-for-routing-面向路由的设计)
      - [Underlying Network Independence / 底层网络无关性](#underlying-network-independence-底层网络无关性)
      - [Scalability / 可扩展性](#scalability-可扩展性)
      - [Open Standards and Development Process / 开放标准与开发流程](#open-standards-and-development-process-开放标准与开发流程)
      - [Universality / 普适性](#universality-普适性)
  - [TCP/IP Services / TCP/IP 服务](#tcpip-services-tcpip-服务)
    - [The TCP/IP Client/Server Structural Model / TCP/IP 客户端/服务器结构模型](#the-tcpip-clientserver-structural-model-tcpip-客户端服务器结构模型)
      - [Hardware and Software Roles / 硬件角色与软件角色](#hardware-and-software-roles-硬件角色与软件角色)
      - [Transactional Roles / 事务角色](#transactional-roles-事务角色)
  - [TCP/IP Architecture and the TCP/IP Model / TCP/IP 架构与 TCP/IP 模型](#tcpip-architecture-and-the-tcpip-model-tcpip-架构与-tcpip-模型)
    - [Network Interface Layer / 网络接口层](#network-interface-layer-网络接口层)
    - [Internet Layer / 网际层](#internet-layer-网际层)
    - [Host-to-Host Transport Layer / 主机到主机传输层](#host-to-host-transport-layer-主机到主机传输层)
    - [Application Layer / 应用层](#application-layer-应用层)
  - [TCP/IP Protocols / TCP/IP 协议](#tcpip-protocols-tcpip-协议)

### List of Figures / 插图目录

- Figure 1-1: Circuit switching / 图 1-1：电路交换
- Figure 1-2: Packet switching / 图 1-2：分组交换
- Figure 1-3: Network message formatting / 图 1-3：网络消息格式
- Figure 1-4: Unicast, multicast, and broadcast message addressing and transmission / 图 1-4：单播、组播与广播消息的寻址与传输
- Figure 1-5: Peer-to-peer networking / 图 1-5：对等网络
- Figure 1-6: Client-server networking / 图 1-6：客户端-服务器网络
- Figure 3-1: Internet standards organizations / 图 3-1：互联网标准化组织
- Figure 4-1: Binary information representations and terms / 图 4-1：二进制信息表示与术语
- Figure 4-2: Binary, octal, and hexadecimal number representations / 图 4-2：二进制、八进制和十六进制数表示法
- Figure 4-3: Clearing bits using an AND bit mask / 图 4-3：使用 AND 位掩码清零比特
- Figure 5-1: OSI Reference Model layers / 图 5-1：OSI 参考模型的层次结构
- Figure 5-2: OSI Reference Model layer relationships and terminology / 图 5-2：OSI 参考模型的层次关系与术语
- Figure 5-3: OSI Reference Model interfaces for vertical communication / 图 5-3：OSI 参考模型中用于垂直通信的接口
- Figure 5-4: OSI Reference Model protocols: horizontal communication / 图 5-4：OSI 参考模型中的协议：水平通信
- Figure 5-5: OSI Reference Model data encapsulation / 图 5-5：OSI 参考模型的数据封装
- Figure 5-6: OSI Reference Model PDU and SDU encapsulation / 图 5-6：OSI 参考模型的 PDU 与 SDU 封装
- Figure 5-7: Message routing in the OSI Reference Model / 图 5-7：OSI 参考模型中的报文路由
- Figure 7-1: OSI Reference Model mnemonics / 图 7-1：OSI 参考模型助记口诀
- Figure 8-1: TCP/IP client/server operation / 图 8-1：TCP/IP 客户端/服务器运行机制
- Figure 8-2: OSI Reference Model and TCP/IP model layers / 图 8-2：OSI 参考模型与 TCP/IP 模型分层
- Figure 8-3: TCP/IP protocols / 图 8-3：TCP/IP 协议

---
# Introduction / 引言

## Goals of The TCP/IP Guide / 《TCP/IP 指南》的目标

Every author who sets out to write a book or other document has certain objectives that he or she hopes to accomplish when the work is completed. This is why you can go into a library or bookstore, pick up several books that cover the same subject, and discover that they are surprisingly different—not just in their content or scope, but in their entire approach to the material.

> 每位着手撰写书籍或其他文档的作者，心中都怀有希望在作品完成时达成的目标。正因如此，当你走进图书馆或书店，拿起几本探讨同一主题的书籍时，往往会惊讶地发现它们大相径庭——不仅在内容或涵盖范围上有所不同，连阐述材料的整体思路也截然不同。

I, too, had a number of goals when I set out to write this book. You certainly don’t need to know them in order to read and appreciate the material, but understanding what I had in mind while I was writing may help you while you are reading. And if you are reading this information prior to buying *The TCP/IP Guide*, knowing what I strove for in writing the book may help you decide if this is the right resource for you.

> 我在动笔写这本书时，同样定下了不少目标。当然，你并不必了解这些目标也能阅读并领会书中内容，但知晓我写作时的初衷，或许能对你阅读有所帮助。如果你是在购买《TCP/IP 指南》之前翻阅这段文字，了解我写作此书所追求的方向，也有助于你判断这本书是否适合自己。

My overall goal in writing this book was to create a resource that would allow anyone to obtain a deep understanding of how TCP/IP technologies really work. To accomplish this, I had a number of specific objectives that guided my writing efforts:

> 我撰写本书的总体目标，是打造一部能让任何人深入理解 TCP/IP 技术真实运作机制的参考书。为实现这一目标，我在写作过程中始终遵循以下几项具体原则：

**Comprehensiveness** Like most authors writing a resource that covers a large subject, I wanted *The TCP/IP Guide* to be comprehensive. Of course, no single document can cover everything, so I have needed to limit the scope of the material. However, I feel I cover more about TCP/IP as a whole than any other single book or other resource.

> **全面性** 与大多数撰写宏大主题参考书的作者一样，我希望《TCP/IP 指南》力求全面。当然，任何一部作品都不可能包罗万象，因此我不得不对内容范围有所取舍。不过，我认为就 TCP/IP 整体而言，本书涵盖的内容比市面上任何其他单本著作或资料都要丰富。

**Comprehensibility** Creating a resource that is comprehensive is important, but I felt that it was even more important that the book be comprehensible. Over the past few years, I’ve had the opportunity to review many hundreds of books, guides, websites, and papers related to networking. I have found that even though most of them are generally high in quality, too many use unexplained technical jargon or assume extensive prior knowledge of networking concepts and technologies on the part of the reader. I worked very hard to ensure that my descriptions, even of very complex concepts, can be understood by almost every student of networking.

> **易懂性** 打造一部内容全面的参考书固然重要，但我觉得让它通俗易懂更为关键。过去几年间，我有机会审阅了数百本与网络相关的书籍、指南、网站和论文。我发现，尽管其中大多数整体质量不俗，但有太多资料充斥着未经解释的技术行话，或者默认读者已经具备深厚的网络概念与技术基础。我倾注了大量心血，力求使我的讲解——哪怕涉及极为复杂的概念——也能让几乎每一位学习网络的读者看得明白。

**Rationale** It’s certainly important to know how every TCP/IP protocol functions. However, to gain a true understanding of complex material, one also needs to understand the reasons behind why things are what they are. In writing this material, I have always tried to explain not just the *what*, but also the *why* of TCP/IP. I have anticipated and answered questions that I believe might commonly arise in the mind of someone learning about this technology.

> **来龙去脉** 了解每一个 TCP/IP 协议如何运作固然重要，但要想真正掌握复杂的技术，还必须理解它们为何会设计成如今的模样。在撰写本书时，我始终力求不仅讲清 TCP/IP“是什么”，更讲透“为什么”。我预先设想了学习这项技术的读者脑海中常会冒出的疑问，并在书中逐一解答。

**Illustrations** A picture is worth a thousand words, as they say. There are many concepts that no amount of verbiage will adequately explain, while a simple illustration will do the trick. For this reason, I spent many months creating more than 300 diagrams (some simple and some not so simple!) to complement the written material in *The TCP/IP Guide*.

> **插图丰富** 俗话说，一图胜千言。有许多概念，任凭堆砌再多文字也难以说清，而一张简洁的插图却能让人豁然开朗。为此，我花费数月时间精心绘制了 300 多幅示意图（有些简单直观，有些则颇为精细！），与《TCP/IP 指南》的文字内容相得益彰。

**User-friendliness** I have intentionally broken many of the rules of conventional book authorship, in creating a document that uses a conversational, first-person style, and no small amount of humor where appropriate. My intention was to make you feel at home while you read material that can be quite technically difficult. I want you to think of me as a friend sitting next to you at your computer explaining how TCP/IP works, rather than a professor preaching at you from a podium.

> **亲切易读** 我刻意打破了传统技术书籍的诸多写作陈规，采用第一人称的对话式口吻，并在恰当之处穿插了不少幽默笔调。我这样做的初衷，是希望你在阅读这些技术难度不小的资料时能够感到轻松自在。我希望你把我当作一位坐在你电脑旁、为你讲解 TCP/IP 工作原理的朋友，而不是站在讲台上对你侃侃而谈的教授。

**Organization** Many networking books consist of dozens of subjects just listed one after the other, leaving the reader to wonder how everything fits together. When I first began this book, I spent weeks just organizing it, with the result being a structure that indicates clearly how subjects are interrelated. I also carefully laid out each individual section to ensure that it covered its topic in a way that made sense.

> **结构清晰** 许多网络书籍只是将几十个主题简单罗列在一起，让读者摸不着头脑，不知道各部分之间如何衔接。刚动笔写这本书时，我单是规划全书框架就花了好几周时间，最终形成的结构能够清晰地展现各个主题之间的内在联系。我还对每一节都进行了精心编排，确保以合乎逻辑的方式展开阐述。

**Multiple levels of detail** I realize that some people reading a TCP/IP book might want only a quick summary of the operation of its constituent protocols, while others want to learn all the nuances of how everything works. I have provided the full details that most readers will want, while also including overview topics in each chapter that summarize each technology for quick perusal. This gives you the option of either skimming the surface or “diving deep,” as you choose.

> **多层次详略兼顾** 我深知，翻阅 TCP/IP 书籍的读者需求各异：有些人只想快速了解协议族中各个协议的运作概要，而另一些人则希望钻研其中的每一处细枝末节。因此，我在提供大多数读者所需的完整技术细节的同时，也在每一章中加入了概述性主题，对各项技术进行提纲挈领的总结，方便快速浏览。这样一来，你是想浅尝辄止还是“深入潜行”，全凭自己选择。

**Platform independence** I have endeavored whenever possible to avoid describing TCP/IP in terms specific to any hardware or software platform. Even though I use a PC for most of my computing and UNIX for some tasks, most of the material is not particular to any type of device or operating system (though I do focus more on networks of smaller computers than larger ones).

> **平台无关性** 我尽可能避免使用特定硬件或软件平台的术语来描述 TCP/IP。尽管我日常工作大多使用 PC，部分任务使用 UNIX，但本书绝大多数内容并不局限于任何特定类型的设备或操作系统（不过相比大型计算机，我确实更侧重于小型计算机组成的网络）。

How successful was I in achieving these goals? I’d like to think I did a pretty good job, but ultimately, you will be the judge!

> 这些目标我究竟实现得如何？我自认为做得还不错，但最终的评判权，还是交给你这位读者！

## Scope of The TCP/IP Guide / 《TCP/IP 指南》的涵盖范围

The first step to dealing with a problem is recognizing that you have one. So, I have to come clean with you, my reader. I have a problem: an addiction to . . . detail.

> 解决问题的第一步，是承认自己存在问题。所以，亲爱的读者，我必须向你坦白。我有个毛病：对……细节有瘾。

Every time I set out to write about a particular protocol, technology, or concept, I start with a modest goal regarding how much I want to write. I always begin knowing that I really need to control myself, to prevent my project from going on forever. But as I explore each subject, I learn more and more, and I start to say to myself things like, “This is important. I simply must include coverage for it,” and, “If I’m going to cover subject #1, I also should cover subject #2, because they are related.” This is how I turn six-month projects into multiyear ordeals.

> 每当我着手撰写某个协议、技术或概念时，起初对篇幅的预期总是相当克制。我一开始总提醒自己一定要管住手，免得项目没完没了地拖下去。然而随着对每个主题的深入钻研，我学得越来越多，便开始自言自语：“这个很重要，我非写进去不可”，或者“既然要讲主题 1，那主题 2 也得讲，因为它们彼此相关”。就是这样，我把原本六个月的项目硬生生拖成了耗时数年的苦旅。

However, even though self-control in this area is a weakness for me, even I realized I could not possibly cover everything related to TCP/IP in this book. Consider that the TCP/IP suite contains dozens of protocols and technologies, each written about in thick books. I was willing to spend years on this project, but not decades! Thus, I had to limit the scope of this book somewhat, both to preserve what remains of my sanity and to spare you from having to wade through a ridiculously large document.

> 不过，即便自制力是我的软肋，连我自己也明白，一本书绝无可能囊括与 TCP/IP 有关的一切。要知道，TCP/IP 协议族包含数十种协议与技术，单是其中每一种都足以写成鸿篇巨著。我愿意为这个项目投入数年心血，但可不想耗上几十年！因此，我不得不对本书的范围加以适当限制——既是为了保住我所剩无几的理智，也是为了免得你不得不啃下一部厚得离谱的大部头。

Here are a few different points that will help explain decisions that I made to limit the scope of *The TCP/IP Guide*:

> 以下几点有助于说明我在界定《TCP/IP 指南》涵盖范围时所做的取舍：

**Theory versus practice** This is primarily a reference resource on the TCP/IP protocol suite. The material here is designed to allow a student to learn the nuts and bolts of how TCP/IP works. I do discuss quite a number of “real-world” practical issues related to how TCP/IP internetworks operate, but this is not my primary focus here. If you want to really understand what TCP/IP is and what makes it work, you’ve come to the right place. If all you want is simple instructions on how to connect a few PCs together in your home using TCP/IP, this probably isn’t the book for you.

> **理论与实践** 本书本质上是一部关于 TCP/IP 协议族的参考著作，旨在帮助学习者深入掌握 TCP/IP 运作的核心机理。书中确实探讨了不少与 TCP/IP 互联网络实际运行相关的“现实世界”实践问题，但这并非本书的首要重点。如果你想真正弄懂 TCP/IP 是什么以及它何以运转，那么你来对地方了；但如果你只想要一份教你怎么在家用 TCP/IP 把几台 PC 连起来的简易操作手册，那这本书大概不适合你。

**Current versus future protocols** Most of the emphasis in this book is on the present state of the art in TCP/IP. The suite is always changing, new protocols are constantly being written, and revisions to existing protocols continue to be published. I have not provided extensive coverage of technologies still in development, to try to keep the size of the book manageable and to prevent the book from being out-of-date before it even hits the store shelves. The one exception to this general rule of thumb is version 6 of the Internet Protocol (IPv6), which represents a significant change to the core of how most of TCP/IP operates. While not universally deployed yet, IPv6 is sufficiently far along in its development that I feel any student of TCP/IP needs to know what it is, learn how it works, and understand its significance. Thus, I have included several detailed chapters on IPv6, and also mentioned how it impacts the operation of several other key protocols such as the Internet Control Message Protocol (ICMP), Domain Name System (DNS), and Dynamic Host Configuration Protocol (DHCP).

> **现行协议与未来协议** 本书的绝大部分笔墨都聚焦于 TCP/IP 当下的成熟技术。这一协议族一直在演进，新协议层出不穷，现有协议的修订版也不断发布。为了把书的篇幅控制在合理范围内，同时也避免书籍还没上架就已经过时，我没有对尚处于开发阶段的技术做大篇幅介绍。这条总原则有一个例外，那就是网际协议第 6 版（IPv6），它代表了对 TCP/IP 核心运作机制的重大变革。尽管 IPv6 尚未全面普及，但其发展已经足够成熟，我认为每一位学习 TCP/IP 的读者都应当了解它是什么、如何工作以及它为何意义重大。因此，本书安排了数章详述 IPv6，并探讨了它对其他若干关键协议——如互联网控制报文协议（ICMP）、域名系统（DNS）和动态主机配置协议（DHCP）——运作方式的影响。

**Application coverage** Many thousands of different applications run on TCP/IP internetworks, and I could not possibly hope to describe all of them. The scope of this book is limited to the most important, “classic” TCP/IP applications and application protocols, such as electronic mail, general file transfer, and the World Wide Web.

> **应用涵盖范围** 运行在 TCP/IP 互联网络上的应用程序成千上万，我绝无可能将它们一一写全。本书仅聚焦于最重要、最“经典”的 TCP/IP 应用及应用层协议，例如电子邮件、通用文件传输以及万维网（World Wide Web）。

**TCP/IP versus the Internet** The TCP/IP protocol suite and the Internet are very closely related in many ways, as you will discover as you read this book. In fact, they are often tied together so much that it is hard to discuss one without the other. However, the Internet as a whole is an enormous subject, and trying to describe it in general terms would have substantially increased the size of this book. Thus, I describe Internet issues only within the context of explanations of TCP/IP technologies. For example, while I cover the World Wide Web in this book, I discuss its generalities only briefly. I focus my technical discussions on how the Hypertext Transfer Protocol (HTTP) that implements it works. I don’t talk about how to set up a website, how to choose a web browser, or any of those sorts of details. Those subjects are covered in a dazzling array of different books, papers, and, of course, websites.

> **TCP/IP 与互联网** 随着阅读的深入，你会发现 TCP/IP 协议族与互联网在诸多方面息息相关。事实上，二者往往紧密交织，谈及一方时几乎绕不开另一方。不过，互联网本身是一个无比庞大的主题，若泛泛而谈，势必会让本书篇幅大幅膨胀。因此，我仅在阐释 TCP/IP 技术的语境下提及互联网相关问题。举例来说，虽然本书会介绍万维网，但对其概貌只是点到为止，技术讨论的重心则放在实现万维网的超文本传输协议（HTTP）的工作原理上。至于如何搭建网站、如何挑选浏览器之类的细节，本书概不涉及——关于这些主题，市面上已有琳琅满目的书籍、文章，当然还有数不清的网站可供参考。

**Limited TCP/IP security coverage** Security is a very important and large topic, especially in modern networking. This book does include a fairly detailed section on the operation of the IP Security protocol (IPSec), and also touches on security issues in describing several other protocols and technologies. However, it is not specifically geared toward detailed discussions of security considerations.

> **有限的 TCP/IP 安全内容** 安全性是一个极其重要且庞大的课题，在现代网络中尤为如此。本书确实包含相当详尽的章节来介绍 IP 安全协议（IPSec）的运作机制，在讲解其他若干协议与技术时也会涉及安全问题，但本书并非专门面向安全考量做深入剖析的著作。

**Small computer orientation** In general terms, TCP/IP technologies can be used to connect together any types of devices that have the appropriate hardware and software. There are some issues, however, where explanations require me to focus on how specific types of underlying networks and devices work; this is especially true of some of my diagrams. In these cases, my preference has generally been to show how TCP/IP is used to connect together typical small computers such as PCs, Macintoshes, and UNIX workstations, which are what most people use.

> **面向小型计算机** 从广义上讲，只要具备相应的软硬件，任何类型的设备都可以通过 TCP/IP 技术互连。不过，在讲解某些问题时，我需要具体剖析特定底层网络和设备的工作方式，这一点在部分插图中尤为明显。遇到这类情况时，我通常倾向于展示 TCP/IP 如何将 PC、Macintosh 以及 UNIX 工作站等典型小型计算机连接起来，毕竟这些才是大多数人日常使用的设备。

## The TCP/IP Guide Features / 《TCP/IP 指南》的特色

I created *The TCP/IP Guide* to provide you with an unparalleled breadth and depth of information about TCP/IP. This meant including a lot of content in this book—it has 88 chapters, several hundred sections, and more than 1,600 pages. However, I recognized as I was writing this tome that the real goal is not just to provide a lot of detailed information, but also to present it in such a way that it can be easily understood by you, the reader. This requires more than just writing large amounts of text and putting it all into a big file.

> 我创作《TCP/IP 指南》，旨在为你提供广度与深度均无出其右的 TCP/IP 知识体系。这意味着全书内容极为充实——共 88 章、数百节，篇幅超过 1,600 页。然而，在撰写这部鸿篇巨制的过程中我意识到，真正的目标不仅是堆砌海量详尽的信息，更在于以易于你——我的读者——理解的方式将其呈现出来。这绝非写下大段文字再塞进一个大文件那么简单。

For this reason, I have incorporated a number of special features into this book to help make it easier for you to “digest.” These include the special structure of the book, special inserts to help you remember topics, and more.

> 为此，我在书中融入了多项特色设计，帮助你更轻松地“消化”内容，包括全书特有的层次结构、助你记忆要点的专门栏框等。

First, *The TCP/IP Guide* uses a three-level structure to organize its content. The book as a whole is divided into three overall sections, covering overview/background information, lower-layer protocols, and higher-layer application protocols, respectively. Within each section is a number of parts, which group together related chapters. Each chapter is, in turn, structured with sections and subsections to present the material in the most understandable way possible.

> 首先，《TCP/IP 指南》采用三层结构来组织内容。全书整体划分为三大卷（section），分别涵盖概述与背景信息、底层协议以及高层应用协议。每一卷下设若干部分（part），将相关章节归类整合；而每一章内部又细分为节与小节，以最清晰易懂的方式呈现知识。

*The TCP/IP Guide* contains more than 300 detailed illustrations, which support the textual descriptions of TCP/IP technologies and protocols, and help make sense of difficult concepts. Most include brief descriptions that allow you to quickly understand what the illustration means without even needing to read the full surrounding text. The book also has more than 300 tables, which present large amounts of information in an organized and readable manner or highlight examples.

> 《TCP/IP 指南》包含 300 多幅精细插图，用以辅助文字讲解 TCP/IP 技术与协议，帮助理解晦涩概念。大多数插图都配有简明说明，即便不通读上下文，你也能迅速领会图示含义。全书还收录了 300 多张表格，以条理分明、便于查阅的方式呈现大量信息或突出示例。

Most of the discussions in *The TCP/IP Guide* are presented as free-form text, as you would expect in any document. However, I use *notes* when I need to clarify or explain something that I feel you need to know, but which is either not directly related to the topic under discussion or is sufficiently “tangential” that it needs to be separated from the main text to avoid disrupting its flow. Examples include terminology explanations, “sidebar” historical discussions, anecdotes, and clarifications relating to how I am describing particular concepts.

> 如你所料，本书的大部分论述采用常规正文形式展开。但当我认为有必要澄清或解释某些你应当了解、却与当前讨论主题没有直接关联，或者较为“旁逸斜出”的内容时，我会使用“说明”（notes），将其与正文区分开来，以免打断阅读的连贯性。这类内容包括术语释义、“边栏式”历史溯源、趣闻轶事，以及对我阐述特定概念所用方式的补充说明。

Last, but definitely not least, are the *key concepts* inserts. I tried very hard in crafting this book to provide a variety of ways to present information, to better suit the learning styles of different readers. To that end, I have created hundreds of these special paragraphs, which summarize and highlight the most important concepts and essential pieces of knowledge in *The TCP/IP Guide*. They can be very useful for quickly distilling the essence of a topic without reading an entire explanation, or for refreshing your memory of a subject. Obviously, however, they contain few details, so you should not assume that you fully understand a topic or concept just by reading this sort of summary.

> 最后但同样重要的是“核心概念”（key concepts）插框。在精心打磨本书的过程中，我竭力采用多样化的信息呈现方式，以契合不同读者的学习习惯。为此，我撰写了数百段这样的特别摘要，用以提炼并突出《TCP/IP 指南》中最关键的概念与核心知识点。无论你是想在不通读整篇详解的情况下迅速把握某个主题的精髓，还是想温故知新，这些插框都非常实用。不过显而易见，它们包含的细节有限，因此切莫以为单靠阅读这类摘要就能完全掌握某个主题或概念。

## The TCP/IP Guide Online! / 《TCP/IP 指南》在线版！

This book had its origins as an online website, called appropriately enough, *The TCP/IP Guide*. The site is still active and presents the same information as this book contains, albeit in a slightly different format and structure.

> 本书最初源自一个名副其实的在线网站——*The TCP/IP Guide*。该网站至今仍在运行，所呈现的内容与本书一致，只是在版式与结构上略有不同。

You may find the online version of the site useful if you are traveling or need to look up TCP/IP information quickly when you don’t have the book handy. As a further bonus, the pages of the site are extensively hyperlinked for ease of use, and the diagrams are in full color. The online version also has a full hyperlinked table of contents and a search engine! Visit the site at: http://www.TCPIPGuide.com.

> 如果你在出差途中，或者手头没带这本书却想快速查阅 TCP/IP 资料，在线版网站会非常实用。更棒的是，网站页面之间设有大量超链接以便查阅，所有插图均为全彩绘制。在线版还提供完整的超链接目录和搜索引擎！欢迎访问：http://www.TCPIPGuide.com。

## Your Feedback and Suggestions / 您的反馈与建议

One of the ways that this book differs from the typical technical reference book is that it is a very personal work. When you read the material here, I want you to feel as though I am explaining the many technologies and concepts to you personally, because that’s how I feel when I am writing. A published book of this sort is by its nature a type of “one-way” communication, from me to you; however, I am also interested in what you have to say to me. For this reason I strongly encourage you to provide me with feedback on this book and suggestions that you may have for it.

> 本书与典型技术参考书的一大不同之处，在于它是一部极具个人色彩的作品。当你阅读这些内容时，我希望你能感觉到仿佛是我正在面对面为你讲解这些技术与概念，因为我写作时正是怀着这样的心情。这类出版物本质上是我向你发出的“单向”交流；不过，我也同样很想知道你想对我说些什么。正因如此，我非常鼓励你向我提供关于本书的反馈与建议。

First, let me point out that all books have mistakes, and despite undergoing a rigorous technical review and multiple-stage editing process, this book is probably no exception. Before contacting me regarding an error or problem with this book, please check the errata page to see if what you found has already been reported. You can find that page here: http://www.tcpipguide.com/bookerrata.htm. I welcome your constructive criticisms and suggestions. If there is something you don’t like about the material, please tell me. Even better, make a suggestion for how to improve it. I am also happy to read your compliments or complaints, and I will gladly answer questions that pertain directly to the use of the book. You can contact me at tcpipbook@tcpipguide.com.

> 首先我要说明，天下无书不出错；尽管本书经过了严格的技术审校和多轮编辑流程，恐怕也难以完全幸免。在就书中的错误或问题联系我之前，请先查看勘误表页面，确认你发现的问题是否已经有人反馈过。勘误表地址为：http://www.tcpipguide.com/bookerrata.htm。我非常欢迎建设性的批评与建议。如果书中有你不满意的地方，请尽管告诉我；若能顺便提出改进方案，那就更好不过了。无论是赞美还是吐槽，我都乐于拜读，也十分愿意解答与本书使用直接相关的问题。你可以通过 tcpipbook@tcpipguide.com 与我联系。

# Section I: TCP/IP Overview and Background Information / 第一卷：TCP/IP 概述与背景信息

They say the best place to start is at the beginning, and that’s exactly where you are now. This initial section contains background information that will help you to understand what networking is about and where TCP/IP fits into the grand scheme of things. This introductory information will help ease you into your studies of TCP/IP, and it is particularly valuable to those who are new to the world of networking.

> 人们常说，最好的起点就是从头开始，而此刻你正站在起点之上。这第一卷收录了各类背景知识，帮助你理解网络究竟是怎么一回事，以及 TCP/IP 在整个宏观图景中处于何种位置。这些入门信息能助你循序渐进地踏入 TCP/IP 的学习之旅，对于初涉网络世界的新手而言尤为宝贵。

This section contains three parts. The first part covers a number of important fundamental aspects of networks, discussing how they are used, the standards that define them, the terminology that describes them, and much more. The second part describes the important OSI Reference Model, which is an essential tool to comprehending the function and organization of networking technologies. The third part contains a high-level overview of the TCP/IP protocol suite, which will frame the more complete discussions of individual TCP/IP protocols that follow in the latter two sections of this book.

> 本卷包含三个部分。第一部分涵盖网络的若干核心基础主题，探讨网络的用途、定义网络的标准、描述网络的术语等诸多内容。第二部分介绍至关重要的 OSI 参考模型（OSI Reference Model），它是理解网络技术功能与组织架构的必备工具。第三部分则从宏观层面概述 TCP/IP 协议族，为本书后两卷对各个具体 TCP/IP 协议的全面探讨搭建框架。

Let’s get started!

> 让我们开始吧！

## Part I-1: Networking Fundamentals / 第 I-1 部分：网络基础

Unlike authors of many other TCP/IP-related resources, I do not assume that readers already know what networking is all about. After all, that’s why you are reading this book!

> 与许多其他 TCP/IP 相关资料的作者不同，我并不假定读者已经通晓网络是怎么一回事。毕竟，这正是你翻开这本书的原因！

This part provides an overview of some of the basic issues related to networking. It includes discussions of some of the most fundamental networking concepts and ideas. It serves not only to provide you with useful background material, but also as a repository for general information, so that I don’t need to repeat it in many different places elsewhere in the book (and if you already know about these basics, you don’t need to skip over them in many other locations). The topics covered here are useful for understanding certain TCP/IP concepts. However, some of the material is very broadly oriented toward networking as a whole and is not specific to TCP/IP internetworking.

> 本部分概述了与网络相关的一些基本问题，讨论了若干最底层的网络概念与思想。它不仅为你提供实用的背景材料，还充当了一个通用知识库，使我不必在全书各处反复赘述这些基础内容（如果你已经掌握了这些基础知识，也无需在后续章节里一次次跳过它们）。这里涵盖的主题有助于理解某些 TCP/IP 概念，不过其中部分内容面向的是广义的网络领域，并不专属于 TCP/IP 互联网络。

This part consists of four chapters. The first chapter in this part introduces networking in broad terms, describes its fundamental characteristics, and differentiates between network sizes and types. The second chapter talks about many different matters related to network performance. The third chapter explains the importance of networking standards and standards organizations. Finally, the fourth chapter provides background information about how data is stored and manipulated in computers; if you are new to computing, you may find this information useful when reading some other parts of this book. If you are experienced in networking and related technologies, you may wish to skip this part of the book. Or, you can scan the headings in the chapters; if you understand the terminology mentioned in a heading, you can probably skip the discussion. Cross-references in other areas of the book refer to information in this part as appropriate, so if you need to fill in your knowledge of a particular fundamental on the fly, you can do so rather easily.

> 本部分共包含四章。第一章从宽泛的角度介绍网络，阐述其基本特征，并区分不同规模和类型的网络。第二章探讨与网络性能相关的诸多议题。第三章阐明网络标准及标准化组织的重要性。最后，第四章提供关于数据在计算机中如何存储与处理的背景知识；如果你是计算机新手，在阅读本书其他部分时可能会发现这些内容颇有助益。如果你在网络及相关技术方面已经颇有经验，大可以跳过这一部分；或者快速浏览各章标题——只要你明白标题中提及的术语，对应的章节通常就可以略过。本书其他地方会在需要时交叉引用本部分的内容，因此即便你临时需要补习某项基础知识，也能轻松查阅。

# Chapter 1: Networking Introduction, Characteristics, and Types / 第 1 章 网络概述、特征与类型

Someone new to networking will usually have some pretty important questions. What is networking all about? What are the most important attributes that describe networks? And what sort of networks exist? The obvious place to begin discussing networking fundamentals is to answer those questions using a high-level introduction to networking as a whole.

> 初识网络的读者通常会怀有几个相当关键的疑问：网络究竟是怎么一回事？描述网络的最重要属性有哪些？世上又存在哪些类型的网络？讨论网络基础最顺理成章的切入点，便是通过对网络进行宏观概览来回答这些问题。

This chapter is divided into three sections. The first provides a quick introduction to networking. I define networking in the most basic terms, then place networking in an overall context by describing some of its advantages and benefits, as well as some of its disadvantages and costs.

> 本章分为三节。第一节对网络进行简明介绍：我会用最通俗的语言定义网络，随后通过阐述其优势与益处，以及劣势与成本，将网络置于更宏大的背景中加以审视。

The second section discusses key concepts that describe and differentiate between types of networks and networking technologies. This is where I’ll define terms and “buzzwords” that you cannot avoid if you are going to learn about networks. The topics here include explanations of protocols, switching methods, types of network messages, message formatting, and ways of addressing messages. I also discuss the differences between client-server and peer-to-peer networking.

> 第二节探讨用于描述和区分不同网络类型与网络技术的核心概念。在这里，我会定义学习网络时绕不开的各类术语与“流行词”，主题包括协议（protocol）、交换方式（switching method）、网络报文类型、报文格式以及报文寻址方式，同时还会讨论客户端-服务器（client-server）网络与对等（peer-to-peer）网络之间的区别。

In the final section, I describe the major types of networks by drawing distinctions between them based on their size and scope, and I also show you how to use each type and size. I discuss LANs, WLANs, and WANs, and a few variations on these three main categories. I also explore the many terms that are related to the various sizes of networks and how they are used, including segments, subnetworks, internetworks, intranets, and extranets.

> 在最后一节中，我将依据规模和覆盖范围来区分并介绍主要的网络类型，并向你说明各类不同规模的网络如何使用。我会讨论局域网（LAN）、无线局域网（WLAN）和广域网（WAN），以及这三大类别的若干变体；此外还将探讨与不同规模网络及其用途相关的众多术语，包括网段（segment）、子网（subnetwork）、互联网络（internetwork）、企业内网（intranet）和企业外网（extranet）。

## Introduction to Networking / 网络概述

In this day and age, networks are everywhere, especially in the form of the Internet. The Internet, the ultimate network, has revolutionized not only the computer world, but the lives of millions. We tend to take for granted that computers should be connected together. In fact, these days, whenever I have two computers in the same room, I have a difficult time not connecting them!

> 在当今时代，网络无处不在，尤以互联网这一形态最为显著。互联网作为终极网络，不仅彻底革新了计算机世界，也改变了数以百万计人的生活。我们早已习以为常地认为计算机理应彼此相连。事实上，如今只要我把两台计算机放在同一个房间里，不把它们连起来我都浑身不自在！

Given the ubiquitousness of networking, it’s hard to believe that the field is still a relatively young one, especially when it comes to hooking up PCs. In approaching any discussion of networking, it is very useful to take a step back and look at networking from a higher level. What is it, exactly, and why is it now considered so important that it is just assumed that most PCs and other devices will be networked?

> 面对如此无所不在的网络，很难相信这一领域其实仍相当年轻，尤其是在将 PC 互连方面。在展开任何关于网络的讨论之前，退后一步从更高的视角审视网络会非常有帮助：网络究竟是什么？为什么如今人们如此重视它，以至于默认绝大多数 PC 和其他设备都会连入网络？

### What Is Networking? / 什么是网络？

For such an extensive and involved subject that includes so many different technologies, hardware devices, and protocols, networking is actually quite simple. A *network* is simply a collection of computers or other hardware devices that are connected together, either physically or logically, using special hardware and software that allows the devices to exchange information and cooperate. *Networking* is the term that describes the processes involved in designing, implementing, upgrading, managing, and otherwise working with networks and network technologies.

> 尽管网络是一门包罗万象、牵涉无数技术、硬件设备和协议的复杂学科，它的本质其实相当简单。所谓*网络*（network），不过是借助专门的硬件和软件在物理上或逻辑上互连在一起的一组计算机或其他硬件设备，使这些设备能够交换信息并协同工作。而*组网/网络技术*（networking）一词，则用来描述设计、实施、升级、管理以及以其他方式操作网络与网络技术所涉及的种种过程。

> **[Key Concept / 核心概念]**
>
> A network is a set of hardware devices connected together, either physically or logically. This allows them to exchange information.
>
> 网络是一组在物理上或逻辑上相互连接的硬件设备，这种连接使它们能够交换信息。

Networks are used for an incredible array of purposes. Most people learning about networking think about networking as interconnecting PCs and other “true” computers, but you use a variety of types of networks every day. Each time you pick up a phone, use a credit card at a store, get cash from an ATM machine, or even plug in an electrical appliance, you are using some type of network.

> 网络的用途广得令人惊叹。大多数初学网络的人往往把网络等同于将 PC 和其他“真正意义上的”计算机互连起来，但实际上你每天都在使用形形色色的网络。每当你拿起电话、在商店刷信用卡、从 ATM 机取现，甚至只是插上家用电器的插头时，你都在使用某种类型的网络。

In fact, the definition can even be expanded beyond the world of technology. I’m sure you’ve heard the term *networking* used to describe the process of finding an employer or employee through friends and associates. Similarly, the idea here is that independent units are connected together to share information and cooperate.

> 事实上，这个定义甚至可以延伸到技术领域之外。我敢肯定你听说过用 networking（拓展人脉）一词来形容通过朋友和同事寻找雇主或招募人才的过程。同样地，这里的核心理念也是将独立的个体连接在一起，以共享信息并展开协作。

The widespread networking of personal computers is a relatively new phenomenon. For the first decade or so of their existence, PCs were very much “islands unto themselves,” and were rarely connected together. In the early 1990s, PC networking began to grow in popularity as businesses realized the advantages that networking could provide. By the late 1990s, networking in homes with two or more PCs really started to take off as well.

> 个人计算机的广泛联网是一个相对较新的现象。在 PC 诞生后的头十年左右，它们大都是“各自为政的孤岛”，很少彼此相连。20 世纪 90 年代初，随着企业意识到联网所带来的种种优势，PC 网络开始普及开来。到了 90 年代末，拥有两台或更多 PC 的家庭组网也真正开始蓬勃发展。

This interconnection of small devices represents, in a way, a return to the good old days of mainframe computers. Before computers were small and personal, they were large and centralized machines that many users operating remote terminals shared. Although having all of that computer power in one place had many disadvantages, one benefit was that all users were connected because they shared the central computer.

> 从某种意义上说，这种小型设备的互连，象征着对大型机（mainframe computer）“黄金时代”的一种回归。在计算机变得小巧并走进个人生活之前，它们是庞大而集中式的机器，由众多用户通过远程终端共同使用。尽管将全部算力集中在一处存在诸多弊端，但有一大好处是所有用户因为共用同一台中央计算机而天然处于互连状态。

Individualized PCs took away that advantage. Networking attempts to move computing to a middle ground. It provides PC users with the best of both worlds: the independence and flexibility of personal computers, and the connectivity and resource sharing of mainframes. In fact, networking today is considered so vital that it’s hard to conceive of an organization with two or more computers that would not want to connect them together!

> 独立使用的 PC 夺走了这一优势，而网络则试图将计算带向一种折中的理想境界。它让 PC 用户鱼与熊掌兼得：既享有个人计算机的独立性与灵活性，又拥有大型机的连通性与资源共享能力。事实上，网络在今天已被视为如此不可或缺，以至于很难想象有哪家拥有两台以上计算机的机构会不想把它们连接起来！

### The Advantages and Benefits of Networking / 网络的优势与益处

You have undoubtedly heard the expression “The whole is greater than the sum of its parts.” This phrase describes networking very well and explains why it has become so popular. A network isn’t just a bunch of computers with wires running between them. Properly implemented, a network is a system that provides its users with unique capabilities, above and beyond what the individual machines and their software applications can provide.

> 你无疑听过“整体大于部分之和”这句话。它恰如其分地描绘了网络，也解释了网络为何会如此普及。网络绝不仅仅是用线缆串在一起的一堆计算机；只要部署得当，网络就是一个能为用户提供独特能力的系统，其效能远远超越单台机器及其软件应用各自所能提供的总和。

Most of the benefits of networking can be divided into two basic categories: *connectivity* and *sharing*. Networks allow computers, and hence their users, to connect to each other. They also allow for the easy sharing of information and resources, and for the simple cooperation between the devices in other ways. Since modern business depends so much on the intelligent flow and management of information, this ease of use tells you a lot about why networking is so valuable.

> 网络的绝大多数益处可归为两大基本类别：*连通性*（connectivity）与*共享*（sharing）。网络使计算机——进而使其用户——能够彼此相连，也让信息与资源的共享变得轻而易举，并促成设备间以其他方式展开便捷协作。鉴于现代商业高度依赖信息的智能流转与管理，这种易用性便足以说明网络为何如此价值连城。

Here, in no particular order, are some of the specific advantages generally associated with networking:

> 以下不分先后顺序，列举人们通常认为网络具备的一些具体优势：

**Connectivity and Communication** Networks connect computers and the users of those computers. Individuals within a building or workgroup can be connected through local area networks (LANs); LANs in distant locations can be interconnected to form larger, wide area networks (WANs). Once computers are connected, it is possible for network users to communicate with each other using technologies such as electronic mail. This makes the transmission of business (or nonbusiness) information easier, more efficient, and less expensive than it would be without the network.

> **连通与通信** 网络将计算机及其用户连接在一起。同一栋大楼或工作组内的个人可以通过局域网（LAN）互连，而相隔遥远的局域网又可以相互连接，构成规模更大的广域网（WAN）。计算机一旦连通，网络用户便能借助电子邮件等技术彼此沟通。与没有网络的情况相比，这使得商业（或非商业）信息的传递更加便捷、高效且经济。

**Data Sharing** One of the most important uses of networking is to allow the sharing of data. Before networking was common, an accounting employee who wanted to prepare a report for her manager would have to produce it on her PC, put it on a floppy disk, and then walk it over to the manager, who would transfer the data to her PC’s hard disk. (This sort of “shoe-based network” was sometimes sarcastically called a *sneakernet*.)

> **数据共享** 网络最重要的用途之一就是实现数据共享。在网络普及之前，一位财务员工若想给经理提交报告，得先在自己的 PC 上做好，拷到软盘里，再亲自走到经理办公桌前交给对方，由经理把数据复制到自己 PC 的硬盘上。（这种靠“两脚走路”的网络有时会被戏称为*球鞋网络*，即 *sneakernet*。）

True networking allows thousands of employees to share data much more easily and quickly than this. It also makes possible applications that enable many people to access and share the same data, such as databases, group software development, and much more.

> 真正的网络能让成千上万名员工以比这轻松快捷得多的方式共享数据。它还催生了允许多人同时访问和共享同一份数据的各类应用，例如数据库、团队协作软件开发等。

**Hardware Sharing** Networks facilitate the sharing of hardware devices. For example, instead of giving each employee in a department an expensive color printer (or resorting to the sneakernet again), you can place one printer on the network for everyone to share.

> **硬件共享** 网络极大地方便了硬件设备的共享。例如，你不必给部门里的每位员工都配一台昂贵的彩色打印机（也不必再次动用“球鞋网络”），只需在网络上部署一台打印机供大家共用即可。

**Internet Access** The Internet is itself an enormous network, so whenever you access the Internet, you are using a network. The significance of the Internet today is hard to exaggerate!

> **互联网接入** 互联网本身就是一个无比庞大的网络，因此每当你访问互联网时，你都在使用网络。互联网在当今时代的重要性无论怎么强调都不为过！

**Internet Access Sharing** Small computer networks allow multiple users to share a single Internet connection. Special hardware devices allow the bandwidth of the connection to be easily allocated to various individuals as they need it, and these devices permit an organization to purchase one high-speed connection instead of many slower ones.

> **互联网接入共享** 小型计算机网络允许多名用户共享同一条互联网连接。专用的硬件设备能够按需将连接带宽轻松分配给不同用户，使机构只需购买一条高速线路，而不必为每人单独拉设多条低速线路。

**Data Security and Management** In a business environment, a network allows the administrators to manage the company’s critical data better. Instead of spreading data over dozens or even hundreds of small computers in a haphazard fashion as users create it, administrators can centralize data on shared servers. This makes it easy for everyone to find the data and makes it possible for the administrators to ensure that the data is regularly backed up. Administrators can also implement security measures to control who can read or change various pieces of critical information.

> **数据安全与管理** 在企业环境中，网络使管理员能够更有效地管理公司的核心数据。管理员不必任由用户创建的数据杂乱无章地散落在数十台甚至数百台小型计算机上，而是可以将数据集中存放在共享服务器上。这不仅便于每个人查找数据，也使管理员能够确保数据定期备份。此外，管理员还可以部署安全措施，严格控制谁有权读取或修改各类关键信息。

**Performance Enhancement and Balancing** Under some circumstances, you can use a network to enhance the overall performance of some applications by distributing the computation tasks to various computers on the network.

> **性能提升与负载均衡** 在某些情况下，你可以借助网络将计算任务分配给网内的多台计算机，从而提升某些应用程序的整体性能。

**Entertainment** Networks facilitate many types of games and entertainment. The Internet itself offers many sources of entertainment. In addition, many multiplayer games operate over a LAN. Many home networks are set up for this reason, and gaming across WANs (including the Internet) has also become quite popular. Of course, if you are running a business and have employees who are easily amused, you might insist that this is really a disadvantage of networking rather than an advantage!

> **娱乐功能** 网络为多种游戏与娱乐形式提供了便利。互联网本身就蕴藏着丰富的娱乐资源；此外，许多多人游戏都在局域网内运行。不少家庭网络正是为此而搭建的，而跨广域网（包括互联网）联机游戏也已相当盛行。当然，如果你经营着一家公司，手下员工又特别容易沉迷玩乐，那你可能会坚持认为这其实是网络的劣势而非优势！

> **[Key Concept / 核心概念]**
>
> At a high level, networks are advantageous because they allow computers and people to be connected together so that they can share resources. Some of the specific benefits of networking include communication, data sharing, Internet access, data security and management, application performance enhancement, and entertainment.
>
> 从宏观来看，网络的优势在于它能让计算机和人彼此相连，从而实现资源共享。网络的具体益处包括通信、数据共享、互联网接入、数据安全与管理、应用性能提升以及娱乐功能。

### The Disadvantages and Costs of Networking / 网络的劣势与成本

Now that I have discussed the great value and many useful benefits of networking, I must bring you crashing back to Earth with that old nemesis of the realistic: TANSTAAFL. For those who are not Heinlein fans, this acronym stands for “There ain’t no such thing as a free lunch.” Even though networking really does represent a whole that is greater than the sum of its parts, it does have some real and significant costs and drawbacks associated with it.

> 既然前面细数了网络的巨大价值和诸多实用益处，现在我必须用现实主义者的老冤家——TANSTAAFL——把你拉回现实。对于不熟悉科幻作家海因莱因（Heinlein）的读者，这个首字母缩略词的意思是“天下没有免费的午餐”（There ain’t no such thing as a free lunch）。尽管网络确实做到了整体大于部分之和，但它也伴随着一些切实且不容小觑的成本与弊端。

Here are a few disadvantages of networking:

> 以下是网络的几项劣势：

**Network Hardware, Software, and Setup Costs** Computers don’t just magically network themselves, of course. Setting up a network requires an investment in hardware and software, as well as funds for planning, designing, and implementing the network. For a home with a small network of two or three PCs, this is relatively inexpensive. It amounts to more or less a hundred dollars with today’s low prices for network hardware, and practically no setup costs considering that the operating systems have already been designed for networks. For a large company, however, costs can easily run into tens of thousands of dollars or more.

> **网络硬件、软件及搭建成本** 计算机当然不会施展魔法自己连成网络。搭建网络需要在软硬件方面投入资金，同时还需支付网络规划、设计与实施的费用。对于只有两三台 PC 的家庭小型网络而言，这笔开销相对低廉：如今网络硬件价格亲民，总共大致只需一百美元左右，而且考虑到操作系统本身已针对网络做好了设计，几乎不存在额外的安装配置成本。然而对于大型企业来说，相关费用动辄高达数万美元甚至更多。

**Hardware and Software Management and Administration Costs** In all but the smallest of implementations, ongoing maintenance and management of the network requires the care and attention of an IT professional. In a smaller organization that already has a system administrator, a network may fall within this person’s job responsibilities, but it will take time away from other tasks. In more substantial organizations, a network administrator may need to be hired, and in large companies an entire department may be necessary.

> **软硬件运维与管理成本** 除了规模极小的部署之外，网络的持续维护与管理都需要 IT 专业人员的照料与投入。在已有系统管理员的小型机构中，网络维护或许会划归其职责范围，但这势必会挤占其处理其他事务的时间。而在规模较大的机构里，可能需要专门聘请网络管理员；到了大型公司，甚至需要设立一整个部门来负责。

**Undesirable Sharing** With the good comes the bad; though networking allows the easy sharing of useful information, it also allows the sharing of undesirable data. One significant sharing problem in this regard has to do with viruses, which are easily spread over networks and the Internet. Mitigating these effects costs time, money, and administrative effort.

> **有害信息的传播** 凡事有利必有弊；网络固然让有用信息的共享轻而易举，却也为不受欢迎的数据大开方便之门。这方面一个突出的问题是计算机病毒，它们极易通过局域网和互联网迅速蔓延。消除这些影响需要耗费大量的时间、金钱与管理精力。

**Illegal or Undesirable Behavior** Similar to the previous point, networking facilitates useful connectivity and communication, but also brings difficulties with it. Typical problems include the abuse of company resources, distractions that reduce productivity, the downloading of illegal or illicit materials, and even software piracy. In larger organizations, these issues must be managed through explicit policies and monitoring, which, again, further increases management costs.

> **违法或不当行为** 与前一点类似，网络在促进有益连通与通信的同时，也带来了不少麻烦。典型问题包括滥用公司资源、分散注意力从而降低工作效率、下载非法或违规内容，甚至盗版软件。在大型机构中，必须通过明文规章制度和监控手段来管控这些问题，而这又会进一步推高管理成本。

**Data Security Concerns** If a network is implemented properly, it is possible to greatly improve the security of important data. In contrast, a poorly secured network puts critical data at risk, exposing it to the potential problems associated with hackers, unauthorized access, and even sabotage.

> **数据安全隐患** 如果网络部署得当，重要数据的安全性便能大幅提升。反之，安全防护薄弱的网络则会让关键数据暴露在风险之中，面临黑客入侵、未授权访问甚至蓄意破坏等潜在威胁。

Most of these costs and potential problems can be managed by those who set up and run networks. In the end, the choice of whether to use a network is a matter of weighing the advantages against the disadvantages. Today, nearly everyone decides that networking is worthwhile.

> 上述大部分成本和潜在问题，都可以通过网络搭建与运维人员的管理加以控制。归根结底，是否使用网络是一个权衡利弊的抉择。而在今天，几乎所有人的结论都是：联网物有所值。

> **[Key Concept / 核心概念]**
>
> Networking has a few drawbacks that you can weigh against its many positive aspects. Setting up a network has costs in hardware, software, maintenance, and administration. It is also necessary to manage a network to keep it running smoothly and to address possible misuse or abuse issues. Data security also becomes a much bigger concern when computers are connected together.
>
> 网络也存在若干缺点，需要与其诸多积极面加以权衡。搭建网络涉及硬件、软件、维护和管理成本；同时必须对网络加以管理，以维持其平稳运行并应对可能出现的误用或滥用问题。此外，当计算机彼此相连后，数据安全也成为了一个更为严峻的课题。

## Fundamental Network Characteristics / 网络的基本特征

There are many different kinds of networks and network technologies that are used to create them. The proliferation of networking methods has generally occurred for a very good reason: Different needs require different solutions. The drawback of this is that there are so many different types of protocols and technologies for the networking student to understand!

> 网络的种类繁多，用于构建这些网络的技术也各不相同。网络技术之所以如此蓬勃发展、百花齐放，通常有着非常充分的理由：不同的需求需要不同的解决方案。但这样做带来的弊端在于，网络学习者需要理解数量极其庞大的各类协议与技术！

Before you can really compare these approaches, you need to understand some of the basic characteristics that make networks what they are. Although network types may be quite dissimilar, they are often described and even contrasted on the basis of a number of common attributes, which I’ll discuss in the following sections.

> 在真正能够对这些方法加以比较之前，你需要先理解使网络之所以成为网络的一些基本特征。尽管不同类型的网络可能大相径庭，但人们通常仍会基于若干共同属性来描述甚至对比它们，我将在接下来的几节中逐一探讨这些属性。

### Networking Layers, Models, and Architectures / 网络分层、模型与架构

One of the reasons why many people find networking difficult to learn is that it can be a very complicated subject. One of the chief reasons for this complexity is that networks consist of so many hardware and software elements. While a network user may perceive that he is using only one computer program (like a web browser) and one piece of hardware (like a PC), these are parts of a much larger puzzle. In order for even the simplest task to be accomplished on a network, dozens of different components must cooperate by passing control information and data to accomplish the overall goal of network communication.

> 许多人觉得网络技术难学，原因之一在于它本身可能是一门非常复杂的学科。造成这种复杂性的主要原因之一，是网络由大量的硬件和软件元素组成。虽然网络用户可能觉得自己只用到了一个计算机程序（例如 Web 浏览器）和一台硬件设备（例如 PC），但它们实际上只是庞大拼图中的一小部分。即使要在网络上完成最简单的任务，也必须有几十个不同的组件协同合作，通过传递控制信息和数据来实现网络通信的总体目标。

The best way to understand any complex system is to break it down into pieces and then analyze what those pieces do and how they interact. The most logical approach is to divide the overall set of functions into modular components, each of which is responsible for a particular function. At the same time, you also need to define interfaces between these components, which describe how they fit together. This enables you to simplify the complexity of networking by approaching it in digestible chunks.

> 理解任何复杂系统的最佳方法，都是将其拆分为若干部分，然后分析每个部分的作用以及它们之间如何交互。最合乎逻辑的做法，是将整体功能划分为模块化的组件，每个组件负责一项特定功能。与此同时，还需要定义这些组件之间的接口，以描述它们如何衔接配合。这样一来，你就能将复杂的网络拆解为易于消化的模块，从而化繁为简。

Networking technologies are most often compartmentalized in this manner by dividing their functions into layers, each of which contains hardware and software elements. Each layer is responsible for performing a particular type of task and interacts with the layers above and below it. Layers are conceptually arranged into a vertical stack. Lower layers are charged with more concrete tasks such as hardware signaling and low-level communication; they provide services to the higher layers. The higher layers, in turn, use these services to implement more abstract functions such as implementing user applications.

> 网络技术最常以这种方式进行划分：将其功能分解为若干“层”（layer），每一层都包含硬件和软件元素。每一层负责执行某一特定类型的任务，并与紧邻其上、其下的各层进行交互。在概念上，这些层按垂直方向排列成一个“栈”（stack）。较低的层承担更具体的任务，例如硬件信号传输和底层通信，并为较高的层提供服务；而较高的层则利用这些服务来实现更抽象的功能，例如实现用户应用程序。

Dividing networks into layers this way is somewhat like the division of labor in a manufacturing facility, and it yields similar benefits. Each hardware device or software program can be specialized to perform the function needed by that layer, like a well-trained specialist on an assembly line. The different modules can be combined in different ways as needed. This way, it’s also easier to understand how a network functions overall.

> 以这种方式将网络分层，有点像制造工厂中的劳动分工，并能带来类似的好处。每个硬件设备或软件程序都可以专门负责所在层所需的功能，就像装配线上训练有素的专职人员一样。不同的模块还可以根据需要以不同方式加以组合。通过这种方式，人们也更容易从整体上理解网络的运作机制。

One other important benefit of layering is that makes it possible for technologies defined by different groups to interoperate. For this to be possible, it is necessary for everyone to agree on how layers will be defined and used. The most common tool for this purpose is a networking model. The model describes what the different layers are in the network, what each is responsible for doing, and how they interact. A universally accepted model ensures that everyone is on the same page when creating hardware and software.

> 分层的另一项重要优势，在于它使不同组织定义的技术能够彼此互操作。为了实现这一点，各方必须就如何定义和使用各层达成共识。用于此目的的最常见工具便是“网络模型”（networking model）。模型描述了网络中包含哪些不同的层、每一层负责什么工作，以及各层之间如何交互。一个被普遍接受的模型能够确保每个人在开发硬件和软件时都遵循同一套基准。

The most common general model in use today is the Open Systems Interconnection (OSI) Reference Model, which consists of seven stacked layers. These range from the physical layer (layer 1) at the bottom, which is responsible for low-level signaling, to the application layer (layer 7) at the top, where application software is implemented. Understanding the OSI model is essential to understanding networking as a whole. I explain models and layers in more detail, and provide a complete description of the OSI Reference Model, in Part I-2 of this book.

> 当今最常用的通用模型是开放系统互连（Open Systems Interconnection，OSI）参考模型，它由自下而上堆叠的 7 个层组成：最底层是负责底层信号传输的物理层（第 1 层），最顶层则是实现应用软件的应用层（第 7 层）。理解 OSI 模型对于从整体上把握网络技术至关重要。我将在本书第 I-2 部分更详细地讲解模型与分层，并对 OSI 参考模型作出完整阐述。

Closely related to the concept of a model is the concept of an architecture. An architecture is essentially a set of rules that describes the function of some portion of the hardware and software that constitutes a stack of layers. Such a ruleset usually takes the form of a specification or standard that describes how equipment and programs using the technology must behave. A networking architecture is designed to implement the functions associated with a particular contiguous set of layers of the OSI Reference Model, either formally or informally.

> 与“模型”概念密切相关的是“架构”（architecture）。架构本质上是一组规则，用于描述构成协议栈的某一部分硬件与软件的功能。这类规则集通常以规范或标准的形式出现，规定了采用该技术的设备和程序必须如何运行。网络架构旨在正式或非正式地实现与 OSI 参考模型中某一组连续层相对应的功能。

In this book, I discuss TCP/IP, the protocol suite that runs the Internet. TCP/IP is a complex set of technologies that spans many layers of the OSI model. By examining the various components of TCP/IP and how they implement different OSI model layers, you will really learn how TCP/IP works. For starters, the name of the suite, TCP/IP, comes from the Transmission Control Protocol (TCP), which operates at layer 4 of the OSI model, and the Internet Protocol (IP), which runs at OSI model layer 3. IP provides services to layer 4 and uses services from layer 2 below it. TCP uses IP’s functions and provides functions to the layers above it.

> 在本书中，我将重点讨论驱动互联网运行的协议族——TCP/IP。TCP/IP 是一套横跨 OSI 模型多个层次的复杂技术集合。通过剖析 TCP/IP 的各个组件以及它们如何实现 OSI 模型的不同层次，你就能真正掌握 TCP/IP 的工作原理。首先，这一协议族的名称 TCP/IP 源自传输控制协议（Transmission Control Protocol，TCP）和网际协议（Internet Protocol，IP）：TCP 运行在 OSI 模型的第 4 层，而 IP 运行在 OSI 模型的第 3 层。IP 为第 4 层提供服务，并使用下方第 2 层提供的服务；TCP 则调用 IP 的功能，并为更上层提供服务。

I’ll start a more complete examination of TCP/IP by looking at its architecture, and by looking at a second, special model that was developed specifically to make sense of TCP/IP. Both are explored in Chapter 8.

> 要对 TCP/IP 展开更全面的探讨，我将先从它的架构入手，并介绍另一种专门为理解 TCP/IP 而开发的特殊模型。这两方面内容都会在第 8 章中详细讨论。

### Protocols: What Are They, Anyway? / 协议：它们究竟是什么？

If there’s one word you will get used to seeing a lot as you go through this book, it is *protocol*. You will see references to networking protocols, internetworking protocols, high-level protocols, low-level protocols, protocol stacks, protocol suites, subprotocols, and so on. Clearly, protocols are important, yet many reference works and standards use the term over and over again without ever explaining it. One reason for this may be because the term is somewhat vague and can have many meanings.

> 如果说你在阅读本书的过程中会频繁见到某一个词，那一定是“协议”（*protocol*）。你会不断看到网络协议、网际互联协议、高层协议、底层协议、协议栈、协议族、子协议等说法。显然，协议非常重要，但许多参考书和标准文档反复使用这一术语，却从未对其加以解释。原因之一或许在于，这个词本身略显宽泛，而且可以包含多种含义。

In some cases, understanding a technical term is easier if you go back to look at how the term is used in plain English. In the real world, a protocol often refers to a code of conduct or a form of etiquette observed by diplomats. These people must follow certain rules of ceremony and formality to ensure that they communicate effectively without causing conflict. They also must understand what is expected of them when they interact with representatives from other nations, making sure that, for example, they do not offend anyone due to an unfamiliarity with local customs. In fact, most people follow various protocols; they are sort of the unwritten rules of society.

> 在某些情况下，回过头看看一个技术术语在日常英语中的用法，会更容易理解它的含义。在现实世界中，protocol 通常指外交官所遵循的行为准则或外交礼仪。外交人员必须遵守特定的仪式和礼节规范，以确保沟通顺畅、避免引发冲突；他们也必须清楚自己在与他国代表交往时应尽的礼数，例如避免因不熟悉当地风俗而冒犯他人。事实上，大多数人在日常生活中都遵循着各式各样的礼仪规范，它们在某种程度上就是社会中不成文的规则。

This may seem to have little to do with networking, but in fact, this is a pretty good high-level description of what networking protocols are about. They define a language and a set of rules and procedures that enable devices and systems to communicate. Obviously, computers do not have local customs, and they hardly have to worry about committing a faux pas that might cause another computer to take offense. Networking protocols concern themselves with ensuring that all the devices on a network or internetwork are in agreement about how various actions must be performed in the total communication process.

> 这听起来似乎与计算机网络关系不大，但实际上，它恰恰高度概括了网络协议的本质。网络协议定义了一套语言、规则与规程，使设备和系统能够彼此通信。显然，计算机并没有地方风俗，也几乎不必担心失礼会惹恼另一台计算机。网络协议关注的，是确保网络或互联网络中的所有设备在整个通信过程中对各项操作的具体执行方式达成一致。

A protocol is thus basically a way of ensuring that devices are able to talk to each other effectively. In most cases, an individual protocol describes how communication is accomplished between one particular software or hardware element in two or more devices.

> 因此，协议本质上就是确保设备之间能够有效对话的一种机制。在大多数情况下，单个协议描述的是两个或多个设备中某一特定软件或硬件元素之间如何完成通信。

In the context of the OSI Reference Model, a protocol is formally defined as a set of rules governing communication between entities at the same layer. For example, TCP is responsible for a specific set of functions on TCP/IP networks. Each host on a TCP/IP network has a TCP implementation, and those hosts all communicate with each other logically at layer 4 of the OSI model.

> 在 OSI 参考模型的语境下，协议被正式定义为规范同一层实体之间通信的一组规则。例如，TCP 在 TCP/IP 网络中负责一组特定功能。TCP/IP 网络上的每台主机都有一个 TCP 实现，这些主机在逻辑上都在 OSI 模型的第 4 层彼此通信。

> **[Note / 说明]**
>
> The formalized OSI Reference Model meaning of the word *protocol* is covered in the OSI Reference Model topic on horizontal layer communication (discussed in Chapter 5, in the section titled “Protocols: Horizontal (Corresponding Layer) Communication”).
>
> OSI 参考模型中“协议”一词的正式定义，将在 OSI 参考模型关于水平层通信的专题中介绍（详见第 5 章“Protocols: Horizontal (Corresponding Layer) Communication”一节）。

While OSI Reference Model definitions are sometimes overly theoretical in nature, this definition of protocol is rather accurate in assessing protocols in real-world networking. If something doesn’t specify a means of communication, it arguably isn’t a protocol.

> 虽然 OSI 参考模型的定义有时在性质上过于理论化，但这一关于协议的定义在衡量现实网络中的协议时却相当准确。如果某项技术并未规定一种通信方式，那么从严格意义上说，它恐怕就称不上是一种协议。

> **[Key Concept / 核心概念]**
>
> A networking protocol defines a set of rules, algorithms, messages, and other mechanisms that enables software and hardware in networked devices to communicate effectively. A protocol usually describes a means for communication between corresponding entities at the same OSI Reference Model layer in two or more devices.
>
> 网络协议定义了一组规则、算法、消息及其他机制，使联网设备中的软件和硬件能够有效通信。协议通常描述两个或多个设备中位于 OSI 参考模型同一层的对等实体之间的通信方式。

Despite this, the term *protocol* is often used colloquially to refer to many different concepts in networking. Some of the more common alternative uses of the word are listed here:

> 尽管如此，在网络领域中，*protocol*（协议）一词在口语和习惯用法中仍常被用来指代许多不同的概念。以下列举了一些较为常见的其他用法：

**Protocol Suites:** It is very common to hear the word *protocol* used to refer to sets of protocols that are more properly called *protocol suites* (or *stacks*, in reference to a stack of layers). For example, TCP/IP is often called just a protocol when it is really a (large) set of protocols.

> **协议族（Protocol Suites）**：人们经常听到用“协议”一词来指代一组协议，而更准确的叫法应当是“协议族”（protocol suite）或“协议栈”（stack，对应分层堆叠的结构）。例如，TCP/IP 常被简称为一种协议，但实际上它是一个（庞大的）协议集合。

**Microsoft Windows Protocols:** One important example of the issue of referring to protocol suites as single protocols is the networking software in Microsoft Windows. It usually calls a full networking stack like TCP/IP or IPX/SPX just a *protocol*. When you install one of these so-called protocols, however, you actually get a software module that supports a full protocol suite.

> **Microsoft Windows 中的“协议”（Microsoft Windows Protocols）**：将协议族称作单一协议的一个典型例子就是 Microsoft Windows 中的网络软件。它通常直接把 TCP/IP 或 IPX/SPX 这样完整的网络协议栈称作“协议”。然而，当你安装这些所谓的“协议”之一时，实际获得的是一个支持整套协议族的软件模块。

**Other Technologies:** Sometimes technologies that are not protocols at all are called protocols, either out of convention or perhaps because people think it sounds good. For example, TCP/IP Remote Network Monitoring (RMON) is often called a protocol when it is really just an enhancement to the Simple Network Management Protocol (SNMP), which *is* a protocol! (See Part III-4 for details on SNMP and RMON.)

> **其他技术（Other Technologies）**：有时，某些根本不是协议的技术也会被称为协议，这或是出于习惯，或是因为人们觉得这样叫听起来更顺口。例如，TCP/IP 的远程网络监控（Remote Network Monitoring，RMON）常被称为一种协议，但实际上它只是简单网络管理协议（Simple Network Management Protocol，SNMP）的一项增强扩展——SNMP 才是真正的协议！（关于 SNMP 与 RMON 的详细内容，参见第 III-4 部分。）

So, does it really matter whether a protocol is a “true” protocol or not? Well, the networking hardware devices and software programs sure don’t care. But hopefully, having read about the term and what it means, you will be able to better understand the word when you encounter it in your studies—especially in the places where it may not always be used in a way that’s entirely consistent with its formal definition.

> 那么，某项技术究竟是不是“真正的”协议，真的有那么重要吗？网络硬件设备和软件程序当然毫不在意。不过，希望在了解了这一术语及其含义之后，你在日后学习中遇到这个词时能够更准确地理解它——尤其是在那些并未完全按照其正式定义来使用该词的场合。

### Circuit-Switching and Packet-Switching Networks / 电路交换与分组交换网络

Networks are devices that are connected together using special hardware and software that allows them to exchange information. The most important word in that sentence is the final one: *information*. As you will see in your exploration of this book, there are many methods for exchanging information between networked devices. There are also a number of ways of categorizing and describing these methods and the types of networks that use them.

> 网络是通过专门的硬件和软件连接在一起、从而能够交换信息的设备集合。这句话中最关键的词是最后一个：*信息*（information）。随着你深入阅读本书，你会看到联网设备之间交换信息的方式有很多种，而对这些方式以及采用它们的网络类型进行分类和描述的方法也有很多种。

One fundamental way to differentiate between networking technologies is on the basis of the method used to determine the path between devices over which information will flow. In highly simplified terms, there are two approaches: a path can be set up between the devices in advance, or the data can be sent as individual data elements over a variable path.

> 区分网络技术的一种基本方法，是看它采用何种方式来确定设备之间供信息流动的路径。高度简化地说，有两种途径：一种是在设备之间预先建立好一条路径；另一种是将数据拆分为独立的数据单元，经由可变路径进行发送。

#### Circuit Switching / 电路交换

In the *circuit-switching* networking method, a connection called a *circuit*, which is used for the whole communication, is set up between two devices. Information about the nature of the circuit is maintained by the network. The circuit may be either a fixed one that is always present or one that is created on an as-needed basis. Even if many potential paths through intermediate devices may exist between the two devices that are communicating, only one will be used for any given dialogue, as shown in Figure 1-1.

> 在*电路交换*（circuit-switching）网络方式中，通信双方设备之间会建立一条称为*电路*（circuit）的连接，并在整个通信过程中一直使用它。网络会维护有关这条电路属性的信息。这条电路既可以是始终存在的固定电路，也可以是按需临时创建的电路。即使两个通信设备之间经过中间设备可能存在多条潜在路径，在任意一次给定的对话中也只会使用其中一条，如图 1-1 所示。

The classic example of a circuit-switched network is the telephone system. When you call someone and she answers, you establish a circuit connection and can pass data in a steady stream. That circuit functions the same way, regardless of how many intermediate devices are used to carry your voice. You use it for as long as you need it and then terminate the circuit. The next time you call, you get a new circuit, which may (probably will) use different hardware than the first circuit did, depending on what’s available at that time in the network.

> 电路交换网络最经典的例子就是电话系统。当你拨打电话且对方接听时，你们之间便建立了一条电路连接，可以持续稳定地传输数据流。无论传输你的语音需要经过多少中间设备，这条电路的运作方式都完全相同。只要需要，你就可以一直使用这条电路，通话结束时再将其拆除。下次再拨打时，你会获得一条新的电路；根据当时网络中的可用资源情况，这条新电路可能会（而且很可能会）使用与第一次不同的硬件设备。

![Figure 1-1: Circuit switching / 图 1-1：电路交换](images/fig_1_1.png)

*Figure 1-1: Circuit switching* — In a circuit-switched network, before communication can occur between two devices, a circuit is established between them. This is shown as a darker line for the conduit of data from Device A to Device B, and a matching lighter line from B back to A. Once it’s set up, all communication between these devices takes place over this circuit, even though there are other possible ways that data could conceivably be passed over the network of devices between them. Contrast this diagram to Figure 1-2.

> *图 1-1：电路交换* —— 在电路交换网络中，两个设备之间必须先建立一条电路，然后才能进行通信。图中较深的线条表示从设备 A 到设备 B 的数据通道，与之对应的较浅线条则表示从设备 B 返回设备 A 的通道。一旦电路建立完成，这两个设备之间的所有通信都会经由该电路进行，即便它们之间经过网络中其他设备原本还存在别的可能路径。可将此图与图 1-2 进行对比。

#### Packet Switching / 分组交换

In the *packet-switching* network type, no specific path is used for data transfer. Instead, the data is chopped up into small pieces called *packets* and sent over the network. You can route, combine, or fragment the packets as required to get them to their eventual destination. On the receiving end, the process is reversed—the data is read from the packets and reassembled to form the original data. A packet-switched network is more analogous to the postal system than it is to the telephone system (though the comparison isn’t perfect). An example is shown in Figure 1-2.

> 在*分组交换*（packet-switching）网络中，数据传输并不使用某条特定路径。相反，数据会被切分成称为*分组*（packet，也常译作数据包）的小块，再通过网络发送出去。你可以根据需要对这些分组进行路由、合并或分片，以将它们送达最终目的地。在接收端，这一过程会反向执行——从各个分组中读取数据，并将其重新组装成原始数据。相比电话系统，分组交换网络更类似于邮政系统（尽管这一类比并不完美）。图 1-2 展示了分组交换的一个示例。

![Figure 1-2: Packet switching / 图 1-2：分组交换](images/fig_1_2.png)

*Figure 1-2: Packet switching* — In a packet-switched network, no circuit is set up prior to sending data between devices. Blocks of data, even from the same file or communication, may take any number of paths as they journey from one device to another. Compare this to Figure 1-1.

> *图 1-2：分组交换* —— 在分组交换网络中，设备在发送数据之前不会预先建立电路。即使来自同一个文件或同一次通信的数据块，在从一台设备传往另一台设备的旅途中，也可能走上任意数量的不同路径。可将此图与图 1-1 进行比较。

> **[Key Concept / 核心概念]**
>
> One way that networking technologies are categorized is based on the path used to carry data between devices. In circuit switching, a circuit is first established and then used to carry all data between devices. In packet switching, no fixed path is created between devices that communicate; it is broken into packets, each of which may take a separate path from sender to recipient.
>
> 网络技术的一种分类方式，是以设备之间传输数据时所采用的路径为依据。在电路交换中，会先建立一条电路，随后用它承载设备之间的全部数据；而在分组交换中，通信设备之间不会创建固定路径，数据会被拆分为一个个分组，每个分组从发送方到接收方都可能沿着各自独立的路径传输。

#### Which Switching Method to Choose? / 应当选择哪种交换方式？

A common temptation when considering alternatives such as these is to ask which is better; the answer is *neither*. There are places for which one is more suited than the other, but if one were clearly superior, both methods wouldn’t be used.

> 面对这类不同的方案时，人们常忍不住想问哪一种更好；答案是*两者都不是绝对更好的*。它们各有更适用的场景——如果其中一种明显占优，也就不会两种方式同时存在并被广泛使用了。

One important issue in selecting a switching method is whether the network medium is shared or dedicated. Your phone line can be used for establishing a circuit because you are the only one who can use it—assuming you can keep that pesky wife/husband/child/sister/brother/father/mother off it. However, this doesn’t work well with LANs, which typically use a single shared medium and baseband signaling. If two devices were to establish a connection, they would lock out all the other devices for a long period of time. It makes more sense to chop the data into small pieces and send them one at a time. Then, if two other devices want to communicate, their packets can be interspersed, and everyone can share the network.

> 选择交换方式时的一个重要考量，是网络介质属于共享型还是专用型。你家的电话线可以用来建立电路，因为只有你一个人在使用它——前提是你能拦住家里那位爱抢电话的妻子、丈夫、孩子、姐妹、兄弟、父亲或母亲。然而，这种方式在局域网（LAN）中就行不通了，因为 LAN 通常使用单一的共享介质和基带信号传输。如果两台设备建立一条独占连接，它们就会把其他所有设备长时间拒之门外。相比之下，将数据切成小块并逐块发送显然更合理：这样一来，当另外两台设备也需要通信时，它们的分组可以穿插其间，所有人都能共享网络。

The ability to have many devices communicate simultaneously without dedicated data paths is one reason why packet switching is becoming predominant today. However, there are some disadvantages of packet switching compared to circuit switching. One is that since all data does not take the same predictable path between devices, it is possible that some pieces of data may get lost in transit or show up in the incorrect order. In some situations this does not matter, but in others it is very important indeed.

> 无需专用数据路径即可让众多设备同时通信的能力，是分组交换如今占据主导地位的原因之一。不过，与电路交换相比，分组交换也有一些缺点。其中之一是，由于并非所有数据都沿着同一条可预测的路径在设备间传输，部分数据块可能会在传输途中丢失，或者乱序到达。在某些场景下这无关紧要，但在另一些场景下却至关重要。

Although the theoretical difference between circuit and packet switching is pretty clear-cut, understanding how to use them is a bit more complicated. One of the major issues is that in modern networks, they are often combined.

> 虽然电路交换与分组交换在理论上的区别非常清晰，但理解它们在实际中如何使用却要复杂得多。一个主要原因在于，现代网络常常将两者结合使用。

For example, suppose you connect to the Internet using a dial-up modem. You will be using IP datagrams (packets) to carry higher-layer data, but it will be over the circuit-switched telephone network. Yet the data may be sent over the telephone system in digital packetized form. So in some ways, both circuit switching and packet switching are being used concurrently.

> 例如，假设你通过拨号调制解调器接入互联网。此时，你使用 IP 数据报（分组）来承载高层数据，但它们运行在电路交换的电话网络之上；而与此同时，数据在电话系统内部又可能是以数字分组化的形式传输的。因此，从某种意义上说，电路交换和分组交换正在同时被使用。

Another issue is the relationship between circuit and packet switching, and whether a technology is connection-oriented or connectionless. The two concepts are related but not the same, as you will see in a moment.

> 另一个需要理清的问题，是电路交换与分组交换同“面向连接”与“无连接”技术之间的关系。正如你马上就会看到的，这两组概念彼此相关，但并不等同。

> **[Note / 说明]**
>
> The word *packet* is only one of several terms that are used to refer to messages that are sent over a network. Other terms that you will encounter include *frame*, *datagram*, *cell*, and *segment*. You will learn more about these terms later in this chapter.
>
> *分组*（packet）只是用来指代网络中所发送消息的若干术语之一。你还会遇到*帧*（frame）、*数据报*（datagram）、*信元*（cell）以及*报文段*（segment）等术语。本章稍后将进一步介绍这些概念。

### Connection-Oriented and Connectionless Protocols / 面向连接与无连接协议

I just compared networking technologies based on whether or not they use a dedicated path or circuit over which they send data. Another way in which technologies and protocols are differentiated has to do with whether or not they use connections between devices. This issue is closely related to the matter of packet versus circuit switching.

> 刚才我根据网络技术是否使用专用路径或电路来发送数据，对它们进行了比较。区分技术与协议的另一种方式，则是看它们是否在设备之间使用连接。这个问题与分组交换和电路交换的区别密切相关。

Protocols are divided into the following two categories based on their use of connections:

> 根据是否使用连接，协议可分为以下两大类：

**Connection-Oriented Protocols:** These protocols require you to establish a logical connection between two devices before transferring data. This is generally accomplished by following a specific set of rules that specify how a connection should be initiated, negotiated, managed, and eventually terminated. Usually, one device begins by sending a request to open a connection, and the other responds. The devices pass control information to determine if and how the connection should be set up. If this is successful, data is sent between the devices. When they are finished, the connection is broken.

> **面向连接协议（Connection-Oriented Protocols）**：这类协议要求在传输数据之前，先在两台设备之间建立一条逻辑连接。这通常通过遵循一套特定规则来实现，规则明确了连接应当如何发起、协商、管理以及最终终止。一般来说，一台设备会先发送打开连接的请求，另一台设备作出响应；双方通过交换控制信息来确定是否建立连接以及如何建立连接。如果协商成功，双方就开始传输数据；传输完成后，再断开连接。

**Connectionless Protocols:** These protocols do not establish a connection between devices. As soon as a device has data to send to another, it just sends it.

> **无连接协议（Connectionless Protocols）**：这类协议不在设备之间建立连接。只要一台设备有数据要发给另一台设备，它直接发送即可。

> **[Key Concept / 核心概念]**
>
> A connection-oriented protocol is one in which a logical connection is first established between devices prior to data being sent. In a connectionless protocol, data is just sent without a connection being created.
>
> 面向连接协议是指在发送数据之前，先在设备之间建立逻辑连接的协议；而在无连接协议中，无需创建连接，数据会直接发送。

You can probably immediately see the relationship between the concepts of circuits and connections. Obviously, in order to establish a circuit between two devices, you must connect them. For this reason, circuit-switched networks are inherently based on connections. This has led to the interchangeable use of the terms *circuit-switched* and *connection-oriented*.

> 你可能立刻就能看出“电路”与“连接”这两个概念之间的关系。显然，要在两台设备之间建立一条电路，就必须先将它们连接起来。正因如此，电路交换网络本质上是基于连接的。这也导致人们经常将*电路交换*（circuit-switched）与*面向连接*（connection-oriented）这两个术语混用。

However, this is an oversimplification that results from a common logical fallacy—people make the mistake of thinking that if A implies B, then B implies A, which is like saying that since all apples are fruit, then all fruit are apples! A connection is needed for a circuit, but a circuit is not a prerequisite for a connection. There are, therefore, protocols that are connection-oriented, even though they aren’t predicated on the use of circuit-based networks at all.

> 然而，这种做法过于简单化，源于一种常见的逻辑谬误——人们误以为如果 A 能推出 B，那么 B 也能推出 A，这就像说“因为所有苹果都是水果，所以所有水果都是苹果”一样！建立电路确实需要连接，但电路并不是建立连接的前提条件。因此，完全存在这样的协议：它们是面向连接的，却根本不依赖于基于电路的网络。

These connection-oriented protocols are important because they enable the implementation of applications that require connections over packet-switched networks that have no inherent sense of a connection. For example, to use the TCP/IP File Transfer Protocol (FTP), you want to be able to connect to a server, enter a login and password, and then execute commands to change directories, send or retrieve files, and so on. This requires the establishment of a connection over which commands, replies, and data can be passed. Similarly, the Telnet Protocol (TP) involves establishing a connection—it lets you remotely use another machine. Yet, both of these work (indirectly) over IP, which is based on the use of packets, through the important principle of layering (see Chapter 5).

> 这些面向连接协议之所以重要，是因为它们使得需要连接的应用程序能够在本身没有连接概念的分组交换网络上得以实现。例如，在使用 TCP/IP 的文件传输协议（File Transfer Protocol，FTP）时，你会希望先连接到服务器，输入登录名和密码，然后执行切换目录、上传或下载文件等命令。这就需要建立一条连接，以便在其上传输命令、响应和数据。同样，Telnet 协议（Telnet Protocol，TP）也涉及建立连接，从而让你能够远程操作另一台计算机。然而，借助重要的分层原则（见第 5 章），这两种协议实际上都是（间接地）运行在基于分组的 IP 协议之上的。

> **[Key Concept / 核心概念]**
>
> Circuit-switched networking technologies are inherently connection-oriented, but not all connection-oriented technologies use circuit switching. Logical connection-oriented protocols can be implemented on top of packet-switching networks to provide higher-layer services to applications that require connections.
>
> 电路交换网络技术天生就是面向连接的，但并非所有面向连接的技术都采用电路交换。逻辑上的面向连接协议完全可以实现在分组交换网络之上，从而为需要连接的应用程序提供高层服务。

To comprehend the relationship between connections and circuits, you must recall the layered nature of modern networking architecture (as I discuss in some detail in Chapter 5). Even though packets may be used at lower layers for the mechanics of sending data, a higher-layer protocol can create logical connections through the use of messages sent in those packets.

> 要彻底理解连接与电路之间的关系，你必须牢记现代网络架构的分层特性（我将在第 5 章中对此作更详细的讨论）。尽管底层可能采用分组机制来完成实际的数据发送，但高层协议可以通过在这些分组中承载控制消息来创建逻辑连接。

TCP/IP has two main protocols that operate at the transport layer of the OSI Reference Model. One is TCP, which is connection-oriented; the other, the User Datagram Protocol (UDP), is connectionless. TCP is used for applications that require the establishment of connections (as well as TCP’s other service features), such as FTP; it works using a set of rules, as described earlier, by which a logical connection is negotiated prior to sending data. UDP is used by other applications that don’t need connections or other features, but do need the faster performance that UDP can offer by not needing to make such connections before sending data.

> TCP/IP 在 OSI 参考模型的传输层上有两个主要协议：一个是面向连接的 TCP，另一个是无连接的用户数据报协议（User Datagram Protocol，UDP）。TCP 用于需要建立连接（以及需要 TCP 其他服务特性）的应用程序，例如 FTP；正如前文所述，它通过一套规则在发送数据之前协商建立逻辑连接。UDP 则用于那些不需要连接或其他附加特性、但看重更高性能的应用程序——由于发送数据前无需建立连接，UDP 能够提供更快的传输速度。

Some people consider the layering of a connection-oriented protocol over a connectionless protocol to be like a simulation of circuit switching at higher network layers; this is perhaps a dubious analogy. Even though you can use a TCP connection to send data back and forth between devices, all that data is indeed still being sent as packets; there is no real circuit between the devices. This means that TCP must deal with all the potential pitfalls of packet-switched communication, such as the potential for data loss or receipt of data pieces in the incorrect order. Certainly, the existence of connection-oriented protocols like TCP doesn’t obviate the need for circuit-switching technologies, though you will get some arguments about that one too.

> 有些人把在无连接协议之上叠加面向连接协议的做法，比作在较高网络层对电路交换的模拟；这一类比或许值得商榷。尽管你可以利用 TCP 连接在设备之间来回发送数据，但所有这些数据本质上依然是以分组的形式发送的，设备之间并不存在真正的电路。这意味着 TCP 必须自行应对分组交换通信的所有潜在隐患，例如数据丢失或数据块乱序到达等问题。当然，像 TCP 这样的面向连接协议的存在，并不会消除人们对电路交换技术的需求——尽管在这个问题上业内也同样存在争论。

The principle of layering also means that there are other ways that connection-oriented and connectionless protocols can be combined at different levels of an internetwork. Just as a connection-oriented protocol can be implemented over an inherently connectionless protocol, the reverse is also true: a connectionless protocol can be implemented over a connection-oriented protocol at a lower level. In a preceding example, I talked about Telnet (which requires a connection) running over IP (which is connectionless). In turn, IP can run over a connection-oriented protocol like Asynchronous Transfer Mode (ATM).

> 分层原则还意味着，面向连接协议与无连接协议可以在互联网络的不同层次上以多种方式组合。正如面向连接协议可以实现在本质上无连接的协议之上，反过来也同样成立：无连接协议也可以实现在底层面向连接协议之上。在前面的例子中，我提到了 Telnet（需要连接）运行在 IP（无连接）之上；而反过来，IP 自身也可以运行在异步传输模式（Asynchronous Transfer Mode，ATM）这样的面向连接协议之上。

### Messages: Packets, Frames, Datagrams, and Cells / 消息：分组、帧、数据报与信元

Many networking technologies are based on packet switching, which involves the creation of small chunks of data to be sent over a network. Even though *packet* appears in the name of this method, the data items sent between networked devices are most generically called *messages*. *Packet* is one of a variety of similar words that are used in different contexts to refer to messages sent from one device to another.

> 许多网络技术都基于分组交换，即生成小块数据并通过网络发送。尽管这种方法的名称中包含“分组”（packet）一词，但联网设备之间发送的数据单元最通用的统称是*消息*（message）。*分组*只是在不同语境下用来指代设备间所发送消息的众多相近词汇之一。

In some cases, the different terms can be very useful, because the name used to refer to a particular message can tell you something about what the message contains, as you will see shortly. In particular, different message names are usually associated with protocols and technologies operating at specific layers of the OSI Reference Model. Thus, the use of these different names can help clarify discussions that involve multiple protocols operating at different layers.

> 在某些情况下，区分这些术语非常有用，因为正如你很快会看到的，用来称呼某种特定消息的名称本身就能透露出该消息所包含内容的一些信息。特别是，不同的消息名称通常与运行在 OSI 参考模型特定层次上的协议和技术相对应。因此，使用这些不同的名称有助于让涉及多层协议的讨论更加清晰明了。

Unfortunately, these terms can also cause confusion, because they are not always applied in a universal or even consistent manner. Some people are strict about applying particular message designations only to the appropriate technologies where they are normally used, while others use the different terms completely interchangeably. This means that you should be familiar with the different message types and how they are normally used, but you should still be prepared for the unexpected.

> 遗憾的是，这些术语有时也会引起混淆，因为它们并不总是被普遍甚至一致地使用。有些人严格要求只在惯常对应的技术领域中使用特定的消息名称，而另一些人则完全将这些术语混用。这意味着你不仅要熟悉各类消息及其常见用法，还要对不按常规出牌的用法有所心理准备。

The most common terms used for messages are the following:

> 最常用来指代消息的术语如下：

**Packet:** This term is considered by many to correctly refer to a message sent by protocols operating at the network layer of the OSI Reference Model. So you will commonly see people refer to *IP packets*. However, this term is commonly also used to refer generically to any type of message, as I mentioned earlier.

> **分组 / 数据包（Packet）**：许多人认为，该术语准确地说是指由运行在 OSI 参考模型网络层的协议所发送的消息。因此，你经常会看到人们提到 *IP 分组*（IP packets）。不过，正如前文所述，该词也常被泛指任何类型的消息。

**Datagram:** This term is basically synonymous with *packet* and is also used to refer to network layer technologies. It is also often used to refer to a message that is sent at a higher level of the OSI Reference Model (more often than *packet* is).

> **数据报（Datagram）**：该术语基本上是*分组*的同义词，也常用于指代网络层技术中的消息。此外，它还常被用来指代在 OSI 参考模型较高层次发送的消息（在这方面比 *packet* 用得更频繁）。

**Frame:** This term is most commonly associated with messages that travel at low levels of the OSI Reference Model. In particular, it is most commonly seen used in reference to data link layer messages. It is occasionally also used to refer to physical layer messages, when message formatting is performed by a layer 1 technology. A frame gets its name from the fact that it is created by taking higher-level packets or datagrams and “framing” them with additional header information needed at the lower level.

> **帧（Frame）**：该术语最常与在 OSI 参考模型较低层次传输的消息联系在一起，尤其常用来指代数据链路层的消息。当消息封装由第 1 层技术完成时，它偶尔也用于指代物理层消息。“帧”之所以得名，是因为它通过为较高层的分组或数据报加上底层所需的额外首部信息，将其“装框”（framing）而成。

**Cell:** Frames and packets, in general, can be of variable length, depending on their contents; in contrast, a *cell* is most often a message that is fixed in size. For example, the fixed-length, 53-byte messages sent in ATM are called *cells*. Like frames, cells are usually used by technologies operating at the lower layers of the OSI model.

> **信元（Cell）**：一般来说，帧和分组的长度是可变的，取决于其承载的内容；与之相反，*信元*通常是指长度固定的消息。例如，ATM 中发送的固定长度为 53 字节的消息就称为*信元*。与帧类似，信元通常由运行在 OSI 模型较低层次的技术使用。

**Protocol Data Unit (PDU) and Service Data Unit (SDU):** These are the formal terms used in the OSI Reference Model to describe protocol messages. A *PDU* at layer N is a message sent between protocols at layer N. It consists of layer N header information and an encapsulated message from layer N+1, which is called both the layer N *SDU* and the layer N+1 PDU. After you stop scratching your head, see the “Data Encapsulation, Protocol Data Units (PDUs), and Service Data Units (SDUs)” section in Chapter 5 for a discussion of this.

> **协议数据单元（PDU）与服务数据单元（SDU）**：这是 OSI 参考模型中用于描述协议消息的正式术语。第 N 层的 *PDU* 是第 N 层协议之间发送的消息，它由第 N 层的首部信息以及封装在其中的来自第 N+1 层的消息组成；而这段被封装的消息既称为第 N 层的 *SDU*，也称为第 N+1 层的 PDU。如果你现在正挠头犯晕，不妨先缓一缓，然后去看看第 5 章“Data Encapsulation, Protocol Data Units (PDUs), and Service Data Units (SDUs)”一节中的详细讲解。

I should also point out that there are certain protocols that use unusual names, which aren’t used elsewhere in the world of networking, to refer to their messages. One prominent example is TCP, which calls its messages *segments*.

> 我还需要指出，有些协议会使用网络领域其他地方并不常见的独特名称来称呼自己的消息。一个突出的例子就是 TCP，它将自己的消息称为*报文段*（segment）。

> **[Key Concept / 核心概念]**
>
> Communication between devices on packet-switched networks is based on items most generically called *messages*. These pieces of information also go by other names such as *packets*, *datagrams*, *frames*, and *cells*, which often correspond to protocols at particular layers of the OSI Reference Model. The formal OSI terms for messages are *protocol data unit (PDU)* and *service data unit (SDU)*.
>
> 分组交换网络上设备之间的通信，建立在最常统称为*消息*（message）的数据单元基础之上。这些信息单元还有*分组*（packet）、*数据报*（datagram）、*帧*（frame）和*信元*（cell）等其他名称，它们通常对应于 OSI 参考模型中特定层次的协议。OSI 中关于消息的正式术语是*协议数据单元（PDU）*和*服务数据单元（SDU）*。

In this book, I have made a specific effort not to imply anything about the nature of a message solely based on the name it uses, but I do follow the most common name used for a particular technology. For example, messages sent over Ethernet are almost always called *Ethernet frames*—they are not generally called *Ethernet datagrams*, for example. However, I do not structure discussions so that the type of name used for a message is the only way to determine what sort of message it is.

> 在本书中，我特意避免仅凭消息所使用的名称就暗示其本质属性，但仍会沿用各项技术最通用的习惯叫法。例如，在以太网上传输的消息几乎总是被称为*以太网帧*（Ethernet frames），而一般不会称为*以太网数据报*（Ethernet datagrams）。不过，我在组织行文时，绝不会让读者只能依靠消息名称来判断它究竟属于哪一类消息。

### Message Formatting: Headers, Payloads, and Footers / 消息格式：首部、载荷与尾部

Messages are the structures used to send information over networks. They vary greatly from one protocol or technology to the next in how they are used, and as just described, they are also called by many different names. Shakespeare had the right idea about names, however. The most important way that messages differ is not in what they are called but in terms of their content.

> 消息是在网络中用于发送信息的结构。不同协议或技术在使用消息的方式上差异极大，而且正如刚才所述，它们也有许多不同的叫法。不过，莎士比亚关于名字的见解在这里同样适用：消息之间最重要的区别不在于它们叫什么名字，而在于它们包含的内容。

Every protocol uses a special formatting method that determines the structure of the messages it employs. Obviously, a message that is intended to connect a web server and a web browser is going to be quite different from one that connects two Ethernet cards at a low level. This is why I separately describe the formats of dozens of different protocol messages in various areas of this book.

> 每种协议都采用一种专门的格式规范来确定其所用消息的结构。显然，用于连接 Web 服务器和 Web 浏览器的消息，与在底层连接两块以太网卡的消息截然不同。正因如此，我在本书的不同章节中分别详细介绍了几十种不同协议的消息格式。

While the format of a particular message type depends entirely on the nature of the technology that uses it, messages on the whole tend to follow a fairly uniform overall structure. In generic terms, each message contains the following three elements (see Figure 1-3):

> 虽然特定类型消息的格式完全取决于使用它的技术特性，但总体而言，消息大多遵循一种相当统一的整体结构。从一般意义上讲，每条消息都包含以下三个元素（见图 1-3）：

**Header:** Information that is placed *before* the actual data. The header normally contains a small number of control-information bytes, which are used to communicate important facts about the data that the message contains and how it is to be interpreted and used. It serves as the communication and control link between protocol elements on different devices.

> **首部（Header，亦称报头）**：置于实际数据*之前*的信息。首部通常包含少量控制信息字节，用于传达关于消息所含数据的重要属性，以及应当如何解释和使用这些数据。它充当不同设备上对等协议元素之间的通信与控制纽带。

**Data:** The actual data to be transmitted, often called the *payload* of the message (metaphorically borrowing a term from the space industry!). Most messages contain some data of one form or another, but some messages actually contain none. They are used for only control and communication purposes. For example, these may be used to set up or terminate a logical connection before data is sent.

> **数据（Data）**：实际要传输的数据，常被称为消息的*载荷*（payload，这一叫法形象地借用了航天工业的术语！）。大多数消息都包含某种形式的数据，但也有一些消息实际上不含任何数据，仅用于控制和通信目的——例如，在正式发送数据之前用于建立或终止逻辑连接的消息。

**Footer:** Information that is placed *after* the data. There is no real difference between the header and the footer, as both generally contain control fields. The term *trailer* is also sometimes used.

> **尾部（Footer）**：置于数据*之后*的信息。首部和尾部在本质上并没有真正区别，因为两者通常都包含控制字段。尾部有时也被称为 *trailer*（帧尾/拖尾）。

![Figure 1-3: Network message formatting / 图 1-3：网络消息格式](images/fig_1_3.png)

*Figure 1-3: Network message formatting* — In the most general of terms, a message consists of a data payload that will be communicated, bracketed by a set of header and footer fields. The data of any particular message sent in a networking protocol will itself contain an encapsulated higher-layer message containing a header, data, and a footer. This “nesting” can occur many times as data is passed down a protocol stack. The header is found in most protocol messages; the footer only in some.

> *图 1-3：网络消息格式* —— 从最一般的意义上看，一条消息由待传输的数据载荷构成，前后分别包裹着一组首部字段和尾部字段。在网络协议中发送的任意一条消息，其数据部分本身又可能包含一条被封装的高层消息，而该高层消息同样由首部、数据和尾部组成。随着数据沿协议栈逐层向下传递，这种“嵌套”可能会发生多次。绝大多数协议消息都包含首部，而尾部则仅出现在部分协议消息中。

Since the header and footer can contain both control and information fields, you might rightly wonder what the point is of having a separate footer anyway. One reason is that some types of control information are calculated using the values of the data itself. In some cases, it is more efficient to perform this computation as the data payload is being sent, and then transmit the result after the payload in a footer. A good example of a field often found in a footer is redundancy data such as *cyclic redundancy check (CRC)* code, which can be used for error detection by the receiving device. Footers are most often associated with lower-layer protocols, especially at the data link layer of the OSI Reference Model.

> 既然首部和尾部都可以包含控制字段和信息字段，你很自然会问：单独设置一个尾部究竟有什么意义？原因之一是，某些类型的控制信息需要根据数据本身的值来计算得出。在有些情况下，一边发送数据载荷一边进行计算，然后再将计算结果放在载荷之后的尾部一并发送，会更加高效。尾部中常见字段的一个典型例子就是冗余校验数据，例如*循环冗余校验（cyclic redundancy check，CRC）*码，接收设备可以用它来进行差错检测。尾部最常见于底层协议，尤其是 OSI 参考模型的数据链路层。

> **[Key Concept / 核心概念]**
>
> The general format of a networking message consists of a header, followed by the data or payload of the message, followed optionally by a footer. Header and footer information is functionally the same except for its position in the message; footer fields are only sometimes used, especially in cases where the data in the field is calculated based on the values of the data being transmitted.
>
> 网络消息的通用格式由首部、紧随其后的消息数据（或称载荷），以及可选的尾部组成。除了在消息中所处的位置不同之外，首部与尾部在功能上并无二致；尾部字段仅在部分情况下使用，尤其是当该字段的内容需要根据正在传输的数据值计算得出时。

Generally speaking, any particular protocol is concerned with only its own header (and footer, if present). It doesn’t care much about what is in the data portion of the message, just as a delivery person worries only about driving the truck and not so much about what it contains. At the beginning of that data will normally be the headers of other protocols that were used higher up in the protocol stack; this, too, is shown in Figure 1-3. In the OSI Reference Model, a message handled by a particular protocol is said to be its PDU; the data it carries in its payload is its SDU. The SDU of a lower-layer protocol is usually a PDU of a higher-layer protocol. The discussion of data encapsulation in Chapter 5 contains a full explanation of this important concept.

> 一般而言，任何特定协议都只关心属于它自己的首部（以及尾部，如果存在的话）。它并不怎么在意消息的数据部分里装着什么，就像送货司机只关心把卡车开到目的地，而不太关心车厢里装的是什么货物一样。在这部分数据的开头，通常正是协议栈中更高层协议所添加的首部，这一点同样在图 1-3 中有所展示。在 OSI 参考模型中，某一特定协议所处理的消息称为它的 PDU，而在其载荷中承载的数据则称为它的 SDU。底层协议的 SDU 通常就是高层协议的 PDU。第 5 章关于数据封装的讨论对这一重要概念作了完整阐述。

### Message Addressing and Transmission Methods: Unicast, Broadcast, and Multicast / 消息寻址与传输方式：单播、广播与组播

In a networking technology that uses messages to send data, you must undertake a number of tasks in order to successfully transmit the data from one place to another. One is simply *addressing* the message—putting an address on it so that the system knows where it is supposed to go. Another is *transmitting* the message, which is sending it to its intended recipient.

> 在采用消息发送数据的网络技术中，要想把数据成功地从一处传到另一处，必须完成若干项任务。其中之一就是消息*寻址*（addressing）——为消息标上地址，让系统知道它应当发往何处；另一项则是消息*传输*（transmitting），即将消息发送到预期接收方。

There are several different ways of addressing and transmitting a message over a network. One way in which messages are differentiated is in how they are addressed and how many recipients will receive them. The method used depends on the function of the message and also on whether or not the sender knows specifically or generally whom they are trying to contact.

> 在网络中对消息进行寻址和传输有多种不同方式。区分消息的一种角度，是看它们如何寻址以及有多少接收方会收到该消息。具体采用哪种方式，既取决于消息本身的功能，也取决于发送方是明确知道还是仅大致知道自己要联系的对象。

To help explain these different methods, I will use a real-world analogy. Consider a social function with 300 people that is being held in a large hall. These people are mingling and having different conversations. There are different kinds of messages that you may need to send in this setting, as is the case with networks.

> 为了帮助理解这些不同的方式，我先用一个现实生活中的类比来说明。想象一场在大型礼堂里举办、有 300 人参加的社交聚会。人们在场内四处走动、各自交谈。在这样的场合中，你可能需要传递多种不同类型的消息，这与网络中的情形如出一辙。

![Figure 1-4: Unicast, multicast, and broadcast message addressing and transmission / 图 1-4：单播、组播与广播消息的寻址与传输](images/fig_1_4.png)

*Figure 1-4: Unicast, multicast, and broadcast message addressing and transmission* — The three basic types of addressing and message delivery in networking are illustrated in this simplified LAN. Device 6 is sending a unicast message to Device 2, shown as the dark, heavy arrow. Device 4 is sending a multicast message to multicast group X, shown as the medium-weight arrows. In this case, that group includes Devices 1 and 3, which are highlighted. Finally, Device 5 is sending a broadcast message, which goes to all other devices on the LAN, shown as the thin, faint arrows.

> *图 1-4：单播、组播与广播消息的寻址与传输* —— 这张简化的局域网示意图展示了网络中三种基本的寻址与消息投递类型。设备 6 正在向设备 2 发送一条单播消息，以深色粗箭头表示。设备 4 正在向组播组 X 发送一条组播消息，以中等粗细的箭头表示；在本例中，该组包含高亮显示的设备 1 和设备 3。最后，设备 5 正在发送一条广播消息，该消息发往局域网上的所有其他设备，以浅色细箭头表示。

Bearing this analogy in mind, consider these three kinds of message transmissions, which are illustrated in Figure 1-4:

> 带着这个类比，我们来看看如图 1-4 所示的以下三种消息传输方式：

**Unicast Messages:** These are messages that are sent from one device to another device; they are not intended for others. If you have a friend at this social event, this is the equivalent of pulling him aside for a private conversation. Of course, there is still the possibility of someone else at the event overhearing your conversation—or even eavesdropping on it. The same is true in networking as well—addressing a message to a particular computer doesn’t guarantee that others won’t also read it; it’s just that they normally will not do so.

> **单播消息（Unicast Messages）**：指从一台设备发往另一台特定设备的消息，并非给其他设备准备的。如果你在这场社交聚会上有一位朋友，这就相当于把他拉到一旁私下交谈。当然，现场仍有可能有人无意中听到你们的谈话，甚至刻意偷听。网络中也是如此——将消息寻址给某台特定计算机，并不能保证其他计算机不会读取它，只是在正常情况下它们不会这么做而已。

**Broadcast Messages:** As the name suggests, these messages are sent to *every* device on a network. You use them when you need to communicate a piece of information to everyone on the network, or when the sending station needs to send it to just one recipient, but doesn’t know its address. For example, suppose a new arrival at the social gathering saw in the parking lot a blue sedan with its lights left on. She does not know who the car belongs to. The best way to communicate this information is to broadcast it by having the host make an announcement that will be heard by all, including the vehicle’s owner. In networks, broadcast messages are used for a variety of purposes, including finding the locations of particular stations or the devices that manage different services.

> **广播消息（Broadcast Messages）**：顾名思义，这类消息会发送给网络上的*每一台*设备。当你需要把一条信息传达给网络上的所有人，或者发送站点只需将信息发给某一个接收方却不知道其地址时，就会用到广播。举个例子，假设刚抵达聚会现场的一位宾客在停车场看到一辆蓝色轿车忘关车灯，但她不知道这辆车是谁的。传达这一信息的最佳方式，就是请主持人面向全场广播一条通知，让包括车主在内的所有人都听到。在网络中，广播消息有多种用途，包括查找特定站点的位置，或定位管理各项服务的设备。

**Multicast Messages:** These are a compromise between the previous two types. Multicast messages are sent to a group of stations that meet a particular set of criteria. These stations are usually related to each other in some way. For example, they serve a common function or are set up into a particular *multicast group*. (Note that you can also consider broadcast messages to be a special case of multicast in which the group is “everyone.”)

> **组播消息（Multicast Messages）**：这是介于前两种类型之间的一种折中方式。组播消息会发送给满足一组特定条件的一组站点。这些站点之间通常存在某种关联，例如它们承担共同的功能，或被划分到某个特定的*组播组*（multicast group）中。（请注意，你也可以将广播消息视为组播的一种特例，只不过其中的组成员是“所有人”。）

Back to our analogy: This would be somewhat like a group of friends who go to this large social hall and then stay together in a small discussion group—or perhaps use radios to talk to each other from a distance. Multicasting requires special techniques that make clear who is in the intended group of recipients.

> 回到我们的类比：这有点像一群朋友来到这座大礼堂后，聚在一起组成一个小讨论圈，或者通过步话机隔着一段距离彼此通话。组播需要借助专门的技术，以明确哪些设备属于预期的接收组。

Since these transmission methods differ based on how many and which devices receive the transmission, they are tied directly to the methods used for addressing, as follows:

> 由于这些传输方式的区别在于接收传输的设备数量及具体对象，因此它们与所使用的寻址方式直接挂钩，具体如下：

**Unicast Addressing:** Unicast delivery requires that a message should be addressed to a specific recipient. This is the most common type of messaging, so this addressing capability is present in almost all protocols.

> **单播寻址（Unicast Addressing）**：单播投递要求消息必须寻址给某一个特定的接收方。这是最常见的消息传递类型，因此几乎所有协议都具备这种寻址能力。

**Broadcast Addressing:** Broadcasts are normally implemented via a special address that is reserved for that function. Whenever devices see a message sent to that address, they all interpret it as “This message goes to everyone.”

> **广播寻址（Broadcast Addressing）**：广播通常通过一个专门为该功能保留的特殊地址来实现。每当设备看到发往该地址的消息时，它们都会将其理解为“这条消息是发给所有人的”。

**Multicast Addressing:** Multicasts are the most complex type of message because they require a means of identifying a set of specific devices that will receive a message. It is often necessary to create several such groups, which may or may not partially overlap in their membership. Some mechanism is needed to manage which devices are in which groups.

> **组播寻址（Multicast Addressing）**：组播是最复杂的一类消息，因为它需要一种手段来标识将要接收消息的一组特定设备。实际应用中往往需要创建多个这样的组，而且各组的成员之间可能存在部分重叠，也可能互不重叠，因此还需要某种机制来管理哪些设备属于哪些组。

> **[Key Concept / 核心概念]**
>
> Three basic methods are used to address and transmit data between networked devices. A unicast transmission goes from one device to exactly one other; this is the most common method used for most message transactions. A broadcast transmission is sent from one device to all connected devices on a network. A multicast transmission is addressed and sent to a select group of devices.
>
> 联网设备之间对数据进行寻址和传输有三种基本方式。单播传输从一台设备发往恰好另一台设备，这是绝大多数消息交互中最常用的方式；广播传输从一台设备发往网络上所有相连的设备；组播传输则是寻址并发送给一组特定的设备。

Finally, one special case in the field of addressing is worth mentioning. In some networks or links, only two devices are connected together, forming what is often called a *point-to-point network*. In this situation, everything sent by one device is implicitly intended for the other, and vice versa. Thus, no addressing of messages on a point-to-point link is strictly necessary.

> 最后，寻址领域还有一种特殊情况值得一提。在某些网络或链路中，只有两台设备彼此相连，构成通常所说的*点对点网络*（point-to-point network）。在这种情况下，其中一台设备发送的所有内容都默认是发给另一台设备的，反之亦然。因此，在点对点链路上，从严格意义上说并不需要对消息进行寻址。

> **[Note / 说明]**
>
> A new type of message-addressing method was defined as part of IP version 6 (IPv6): the *anycast* message. This term identifies a message that should be sent to the closest member of a group of devices. Chapter 25 describes this type of addressing and transmission.
>
> 作为 IP 第 6 版（IPv6）的一部分，标准定义了一种新型的消息寻址方式：*任播*（anycast）消息。该术语表示应当发送给一组设备中距离最近成员的消息。第 25 章将详细介绍这种寻址与传输方式。

## Network Structural Models and Client-Server and Peer-to-Peer Networking / 网络结构模型：客户端-服务器与对等网络

I mentioned in my discussion of the advantages of networking that networks are normally set up for two primary purposes: connectivity and sharing. If you have a network with a number of different machines on it, each computer can interact with another’s hardware and software, which enables you to perform a variety of tasks. How this is actually done depends to a large degree on the overall design of the network.

> 在前文讨论网络优势时我曾提到，组建网络通常出于两个主要目的：连通性与资源共享。如果一个网络中连接了多台不同的机器，每台计算机都可以与另一台计算机的硬件和软件进行交互，从而使你能够完成各种任务。而这具体是如何实现的，在很大程度上取决于网络的整体设计。

One very important issue in network design is how to configure the network for the sharing of resources. Specifically, the network designer must decide whether or not to dedicate resource management functions to the devices that constitute it. In some networks, all devices are treated equally in this regard, while in others, each computer is responsible for a particular job in the overall function of providing services. In this latter arrangement, the devices are sometimes said to have roles, somewhat like actors in a play.

> 网络设计中一个非常重要的问题，是如何配置网络以实现资源共享。具体来说，网络设计者必须决定是否将资源管理功能专门分配给构成网络的特定设备。在某些网络中，所有设备在这方面都被一视同仁；而在另一些网络中，每台计算机在提供服务的整体功能中各自承担特定职责。在后一种安排中，人们有时会说设备扮演着各自的“角色”，有点像戏剧中的演员。

The following two common terms are used to describe these different approaches to setting up a network:

> 以下两个常见术语用于描述这两种不同的网络组建方式：

**Peer-to-Peer Networking** In a strict peer-to-peer networking setup, every computer is an equal, a peer in the network. Each machine can have resources that are shared with any other machine. There is no assigned role for any particular device, and each of the devices usually runs similar software. Any device can and will send requests to any other, as illustrated in Figure 1-5.

> **对等网络（Peer-to-Peer Networking）** 在严格意义上的对等网络配置中，每台计算机都是平等的，彼此都是网络中的对等节点（peer）。每台机器都可以拥有供其他任意机器共享的资源。没有任何特定设备被指派专门的角色，而且各台设备通常运行类似的软件。任意设备都可以并且确实会向其他任意设备发送请求，如图 1-5 所示。

**Client-Server Networking** In this design, a small number of computers are designated as centralized servers and are given the task of providing services to a larger number of user machines called clients, as shown in Figure 1-6. The servers are usually powerful computers with a lot of memory and storage space, and fast network connections. The clients are typically smaller, regular computers like PCs; they are optimized for human use.

> **客户端-服务器网络（Client-Server Networking）** 在这种设计中，少数计算机被指定为集中式服务器，负责为数量更多的用户机器（称为客户端）提供服务，如图 1-6 所示。服务器通常是性能强大的计算机，拥有大容量内存、充裕的存储空间以及高速网络连接。客户端则通常是体积较小、较为普通的计算机（如 PC），专为方便人类使用而优化。

The term client-server also frequently refers to protocols and software, which are designed with matching, complementary components. Usually, server software runs on server hardware, and client software is used on client computers that connect to those servers. Most of the interaction on the network is between client and server, not between clients. Server software is designed to efficiently respond to requests, while client software provides the interface to the human users of the network.

> “客户端-服务器”这一术语也常用于指代由相互匹配、彼此互补的组件构成的协议和软件。通常情况下，服务器软件运行在服务器硬件上，而客户端软件运行在连接到这些服务器的客户端计算机上。网络中的大部分交互都发生在客户端与服务器之间，而非客户端与客户端之间。服务器软件旨在高效地响应请求，而客户端软件则负责向网络中的人类用户提供交互界面。

> **[Key Concept / 核心概念]**
>
> Networks are usually configured to share resources using one of two basic structural models. In a peer-to-peer network, each device is an equal, and none are assigned particular jobs. In a client-server network, however, devices are assigned particular roles—a small number of powerful computers are set up as servers and respond to requests from the other devices, which are clients. Client-server computing also refers to the interaction between complementary protocol elements and software programs. It’s rising in popularity due to its prevalence in TCP/IP and Internet applications.
>
> 网络通常采用两种基本结构模型之一来配置资源共享。在对等网络中，每台设备都是平等的，没有设备被分配特定任务。而在客户端-服务器网络中，设备被赋予了特定角色——少数高性能计算机被配置为服务器，负责响应其余作为客户端的设备发出的请求。客户端-服务器计算也指互补的协议元素和软件程序之间的交互。由于它在 TCP/IP 和互联网应用中的广泛普及，这种模式正变得越来越流行。

![Figure 1-5: Peer-to-peer networking / 图 1-5：对等网络](images/fig_1_5.png)

*Figure 1-5: Peer-to-peer networking* — In this model, each device on the network is treated as a peer, or equal. Each device can send requests and responses, and none are specifically designated as performing a particular role. This model is more often used in very small networks. Contrast this with Figure 1-6.

> *图 1-5：对等网络* —— 在此模型中，网络上的每台设备都被视为对等节点，彼此平等。每台设备都可以发送请求和响应，没有哪台设备被专门指定来承担特定角色。这种模型多用于非常小型的网络。请将其与图 1-6 进行对比。

The choice of client-server or peer-to-peer is sometimes called choosing a structural model for the network. As with most situations in which two different schemes are used, there is no right answer in this regard. Your choice depends entirely on the needs of the particular network.

> 在客户端-服务器与对等网络之间做出选择，有时被称为为网络选择结构模型。与大多数存在两种不同方案的情形一样，这方面并没有绝对正确的答案。你的选择完全取决于具体网络的实际需求。

Peer-to-peer networking has primary advantages of simplicity and low cost, meaning that it has traditionally been used on small networks. Client-server networking provides advantages in the areas of performance, scalability, security, and reliability, but is more complicated and expensive to set up. This makes it better suited to larger networks. Over time, however, there has been a steady evolution toward client-server networking, even on smaller networks. Many years ago, it was common to see even networks with 20 to 50 machines using the peer-to-peer model; today, even networks with only a half-dozen machines are sometimes set up in a client-server mode because of the advantages of centralized resource serving.

> 对等网络的主要优势在于结构简单、成本低廉，这意味着它传统上多用于小型网络。客户端-服务器网络则在性能、可扩展性、安全性和可靠性方面具有优势，但搭建起来更复杂、成本也更高，因此更适合大型网络。然而，随着时间的推移，即使是小型网络也在稳步向客户端-服务器模式演进。多年前，拥有 20 到 50 台机器的网络采用对等模型都很常见；而如今，鉴于集中式资源服务的诸多优势，哪怕只有五六台机器的网络有时也会配置为客户端-服务器模式。

The rise in popularity of client-server networking is ironic because, in some ways, it is actually a throwback to the days of large mainframes decades ago. A mainframe with attached terminals can be thought of as a client-server network, with the mainframe itself being the server and the terminals being clients. This analogy is not perfect, of course, because modern client computers do a lot more work than dumb terminals on mainframes.

> 客户端-服务器网络的兴起颇具讽刺意味，因为从某些方面来看，这实际上是向几十年前大型主机时代的回归。一台连接着多台终端的大型机可以被看作是一个客户端-服务器网络，其中大型机本身是服务器，终端则是客户端。当然，这个类比并不完美，因为现代客户端计算机承担的工作要比大型机上的哑终端多得多。

One of the reasons why the client-server structural model is becoming dominant is that it is the primary model used by the world’s largest network: the Internet. Client-server architecture is the basis for most TCP/IP protocols and services. For example, the term web browser is really another name for a web client, and a website is really a web server.

> 客户端-服务器结构模型逐渐占据主导地位的原因之一，在于它是世界上最大的网络——互联网——所采用的主要模型。客户端-服务器架构是大多数 TCP/IP 协议和服务的基础。例如，“Web 浏览器”这一术语实际上就是 Web 客户端的另一种叫法，而“网站”实际上就是 Web 服务器。

> **[Note / 说明]**
>
> For more information on client-server computing, I recommend that you read the section “TCP/IP Services and Client/Server Operation” in Chapter 8. That topic also contains a very relevant exposition on the different meanings of the terms client and server in hardware, software, and transactional contexts.
>
> 欲了解有关客户端-服务器计算的更多信息，建议阅读第 8 章中的“TCP/IP 服务与客户端/服务器运行机制”一节。该主题还非常切题地阐述了“客户端”和“服务器”这两个术语在硬件、软件以及事务处理语境下的不同含义。

![Figure 1-6: Client-server networking / 图 1-6：客户端-服务器网络](images/fig_1_6.png)

*Figure 1-6: Client-server networking* — In the client-server model, a small number of devices are designated as servers and equipped with special hardware and software that allows them to interact efficiently and simultaneously with multiple client machines. Though the clients can still interact with each other, most of the time they send requests of various sorts to the server, and the server sends back responses to them. Contrast this with the peer-to-peer networking example in Figure 1-5.

> *图 1-6：客户端-服务器网络* —— 在客户端-服务器模型中，少数设备被指定为服务器，并配备专门的硬件和软件，使其能够同时高效地与多台客户端机器交互。尽管客户端之间仍然可以相互通信，但大多数时候它们是向服务器发送各类请求，再由服务器向它们返回响应。请将其与图 1-5 中的对等网络示例进行对比。

## Types and Sizes of Networks / 网络的类型与规模

One of the reasons that understanding networks can be difficult at times is that there are so many different types! When someone talks about a network, she can mean anything from two computers hooked together in an apartment to a globe-spanning entity with millions of nodes. Every network is unique, and each one has an important role to play in filling the communication and data-sharing needs of different individuals and organizations. In fact, the great diversity and flexibility of networking is one of its most important strengths.

> 有时候理解网络之所以显得困难，原因之一就是网络的类型实在太多了！当人们谈论“网络”时，所指的既可能是公寓里连在一起的两台电脑，也可能是一个跨越全球、拥有数百万节点的庞大实体。每个网络都是独一无二的，都在满足不同个人和组织的通信与数据共享需求方面发挥着重要作用。事实上，网络的高度多样性与灵活性正是其最重要的优势之一。

Two of the most basic ways that you can distinguish and contrast various networks are the relative distances between the devices that they connect and the general mechanisms used to communicate between them. The reason for making these distinctions is that the technological needs of a network differ greatly depending on the amount of ground you are trying to cover, and also by the overall way that you want to transmit and receive information.

> 区分和对比各类网络最基本的两种方式，是看它们所连接设备之间的相对距离，以及设备间通信所采用的一般机制。之所以要做出这些区分，是因为网络的技术需求会因试图覆盖的地理范围大小，以及你希望收发信息的总体方式不同而大相径庭。

Many people, including me, like to divide the many kinds of networks in existence into three general classes, as follows:

> 包括我在内的许多人都习惯将现有的众多网络划分为以下三大类：

**Local Area Networks (LANs)** Networks that connect computers that are relatively close to each other—generally, within the same room or building. When most people think about networking PCs and other small computers, this is what they usually have in mind. The vast majority of regular LANs connect using cables, so the term LAN by itself usually implies a wired LAN, but not always.

> **局域网（LAN）** 用于连接彼此距离相对较近的计算机的网络——通常位于同一房间或同一建筑物内。当大多数人想到将 PC 和其他小型计算机联网时，脑海中浮现的通常就是局域网。绝大多数常规 LAN 使用线缆进行连接，因此单独提到 LAN 时通常暗指有线局域网，但也不尽然。

**Wireless LANs (WLANs)** LANs that connect devices without wires, using radio frequencies or light. WLANs can be entirely wireless, but most are not. They usually connect wireless devices to each other as well as to the wired portion of the network. Due to the limits of most wireless technologies, WLANs usually connect devices that are very close to each other, generally within a few hundred feet at most.

> **无线局域网（WLAN）** 不使用线缆，而是利用射频或光信号来连接设备的局域网。WLAN 可以是完全无线的，但大多数并非如此。它们通常既将无线设备彼此相连，又将其接入网络的有线部分。受限于大多数无线技术的传输能力，WLAN 通常连接距离很近的设备，一般最多在几百英尺范围内。

**Wide Area Networks (WANs)** Networks that connect devices or other networks over a greater distance than that which is practical for LANs. If the distance between devices can be measured in miles, you will generally use WAN and not LAN technology to link them.

> **广域网（WAN）** 在超出 LAN 实用距离范围之外，用于连接设备或其他网络的网络。如果设备之间的距离需要以英里来衡量，你通常会采用 WAN 而非 LAN 技术来将它们连接起来。

More often than not, WANs are used to link physically distant LANs. For example, a company with locations in two different cities would normally set up a LAN in each building and then connect them together in a WAN. I also consider most Internet access technologies to be a form of WAN, though some might not agree with that. There is also the term wireless WAN (WWAN), which just refers to a WAN that uses wireless technology.

> 绝大多数情况下，WAN 被用来连接地理位置相距较远的 LAN。例如，一家在两座不同城市设有办公地点的公司，通常会在每栋办公楼内建立一个 LAN，然后通过 WAN 将它们互连起来。我也将大多数互联网接入技术视为 WAN 的一种形式，尽管有些人可能不认同这种看法。此外还有一个术语叫无线广域网（WWAN），顾名思义就是指采用无线技术的 WAN。

As with most other distinctions and categorizations in the world of networking, the lines between these various definitions are not very concrete. As I mentioned already, WLANs are usually not entirely wireless because they contained wired elements. Similarly, trying to say absolutely when a network is “local” and when it is “wide” is difficult.

> 与网络世界中的大多数其他区分和分类一样，这些定义之间的界限并不十分严格。正如我前面提到的，WLAN 通常并非完全无线，因为它们包含有线部分。同样，想要绝对地界定一个网络何时属于“局域”、何时属于“广域”也是很困难的。

It’s also somewhat pointless to spend too much energy on differentiating these network classes precisely. In some cases it’s not the definitions that decide what technology to use, but rather the technology that indicates what kind of network you have! Since some protocols are designed for WANs, if you are using them, many would say you have a WAN, even if all the devices in that technology are near each other. On the other hand, some LAN technologies allow for the use of cables that can run for many miles; most would still consider a mile-long Ethernet fiber link to be a LAN connection, even though it may span WAN distances.

> 花费过多精力去精确区分这些网络类别也多少有些毫无意义。在某些情况下，并不是定义决定了该使用何种技术，反而是所使用的技术决定了你拥有的是哪种网络！由于某些协议是专为 WAN 设计的，如果你在使用这些协议，即使其中的所有设备彼此相距很近，许多人仍会说你搭建的是一个 WAN。另一方面，某些 LAN 技术允许铺设长达数英里的线缆；尽管一条一英里长的以太网光纤链路跨越了 WAN 级别的距离，大多数人仍会将其视为 LAN 连接。

There are many dimensions in which LAN and WAN technologies differ; two of the most important are cost and performance. It’s easy to establish a high-speed conduit for data between two systems that are in the same room, but it’s much more difficult if the two are in different states. This means that in the world of WAN, one either pays a lot more or gets a lot less throughput—often it’s both.

> LAN 和 WAN 技术在许多维度上存在差异，其中最重要的两个方面是成本和性能。在位于同一房间的两台系统之间建立高速数据通道非常容易，但如果两者位于不同的州，难度就会大得多。这意味着在 WAN 的世界里，你要么付出高得多的成本，要么只能获得低得多的吞吐量——而且往往两者兼而有之。

The gray area between LAN and WAN is becoming more muddled every year. One reason is the emergence of intermediate network types that straddle the line between these more familiar terms. Two of the more common ones are as follows:

> LAN 与 WAN 之间的灰色地带正逐年变得更加模糊。原因之一就是出现了一些介于这两个常见术语之间的过渡型网络。其中比较常见的两种如下：

**Campus Area Networks (CANs)** A CAN is one created to span multiple buildings in the same location, such as the campus of a university. Campus area networking is a gray area, since neither LANs nor WANs alone are always well suited for this type of application. Often, a mix of LAN and WAN techniques is used for campus networking, depending on the characteristics of the campus and the needs of the organization.

> **园区网（CAN）** CAN 是为跨越同一区域内多栋建筑物而构建的网络，例如大学校园。园区网络属于一个灰色地带，因为单靠 LAN 或 WAN 往往都无法完全胜任这类应用场景。园区网通常会根据园区的特点和组织的需求，混合采用 LAN 和 WAN 技术。

**Metropolitan Area Networks (MANs)** Another intermediate term that you may see sometimes is the MAN. As the name implies, this refers to a network that spans a particular small region or a city. MANs can be considered small WANs that cover a limited geographical area, or large LANs that cover an area greater than what is normally associated with a local network. Wireless MANs are sometimes called WMANs; IEEE 802.16 is an example of a WMAN standard.

> **城域网（MAN）** 你有时可能会看到的另一个中间术语是 MAN。顾名思义，它指的是覆盖特定小区域或整座城市的网络。MAN 既可以被视为覆盖有限地理区域的小型 WAN，也可以被视为覆盖范围超出传统局域网范畴的大型 LAN。无线城域网有时被称为 WMAN，IEEE 802.16 就是一种 WMAN 标准的例子。

Finally, there is one other term occasionally used that I should mention: the personal area network (PAN). This type of network generally means a very small LAN with a range of only a few feet. PANs mostly connect devices used by a single person (or very small group). The term is most commonly used in reference to Bluetooth/IEEE 802.15 wireless technology, so you will sometimes see the terms wireless PAN (WPAN) and PAN used interchangeably.

> 最后，还有一个偶尔会用到、值得提及的术语：个人区域网（PAN）。这类网络通常指覆盖范围仅有几英尺的超小型 LAN。PAN 主要用于连接单个人（或极小群体）使用的设备。该术语最常用于指代蓝牙（Bluetooth）/ IEEE 802.15 无线技术，因此你有时会看到无线个人区域网（WPAN）和 PAN 这两个词被互换使用。

> **[Key Concept / 核心概念]**
>
> Networks are often divided by size and general communication method into three classes. Local area networks (LANs) generally connect proximate devices, usually using cables. Wireless LANs (WLANs) are like cabled LANs but use radio frequency or light technology to connect devices without wires. Wide area networks (WANs) connect distant devices or LANs to each other. Campus area networks (CANs) and metropolitan area networks (MANs) fall between LANs and WANs in terms of overall size. Personal area networks (PANs) are like very small LANs and often appear as wireless PANs (WPANs).
>
> 网络通常按规模和一般通信方式划分为三大类。局域网（LAN）一般连接彼此邻近的设备，通常使用线缆。无线局域网（WLAN）与有线 LAN 类似，但利用射频或光技术以无线方式连接设备。广域网（WAN）用于连接远距离的设备或将多个 LAN 互连起来。园区网（CAN）和城域网（MAN）在总体规模上介于 LAN 和 WAN 之间。个人区域网（PAN）类似于超小型 LAN，通常以无线个人区域网（WPAN）的形式出现。

## Segments, Networks, Subnetworks, and Internetworks / 网段、网络、子网与互联网络

One of the reasons that networks are so powerful is that they can be used to connect not only individual computers, but also groups of computers. Thus, network connections can exist at multiple levels; one network can be attached to another network, and that entire network can be attached to another set of networks, and so on. The ultimate example of this is, of course, the Internet, which is a huge collection of networks that have been interconnected into . . . dare I say, a web?

> 网络之所以如此强大，原因之一在于它不仅能连接单台计算机，还能连接成组的计算机。因此，网络连接可以存在于多个层级上：一个网络可以连接到另一个网络，而合并后的整个网络又可以连接到另一组网络，以此类推。这方面的终极范例当然是互联网——它是一个庞大的网络集合，彼此互连成了一张……我敢这么说吗，一张“网”（web）？

This means that a larger network can be described as consisting of several smaller networks or even parts of networks that are linked together. Conversely, we can talk about taking individual networks or network portions and assembling them into larger structures. The reason why this concept is important is that certain technologies are best explained when looking at an entire large network at a high level, while others really require that you drill down to the detailed level of how constituent network pieces work.

> 这意味着一个较大的网络可以被描述为由若干较小的网络、甚至网络的局部相互连接而成。反过来，我们也可以讨论如何将各个独立的网络或网络片段组装成更大的结构。这一概念之所以重要，是因为某些技术最好从宏观层面审视整个大型网络来加以解释，而另一些技术则确实需要你深入细节，探究各个组成网络部分的工作原理。

Over time, a collection of terms has evolved in the networking world to describe the relative sizes of larger and smaller networks. Some of the most common ones are as follows:

> 随着时间的推移，网络领域逐渐演化出一套术语，用来描述大小各异的网络的相对规模。其中最常见的一些如下：

**Network** This is the least specific of the terms mentioned here. Basically, a network can be pretty much any size, from two devices to thousands. When networks get very large, however, and are clearly comprised of smaller networks connected together, they are often no longer called networks but internetworks, as you will see momentarily. Despite this, it is fairly common to hear someone refer to something like “Microsoft’s corporate network,” which obviously contains thousands or even tens of thousands of machines.

> **网络（Network）** 这是这里提到的所有术语中最不具特指性的一个。基本上，一个网络可以是任意规模，小到两台设备，大到成千上万台设备。不过，当网络变得非常庞大，并且明显是由多个较小网络互连而成时，人们通常不再称之为网络，而是称之为互联网络（internetwork），稍后你就会看到这一点。尽管如此，听到有人提及诸如“微软的企业网络”之类的说法仍相当常见，而它显然包含数千甚至数万台机器。

**Subnetwork (Subnet)** A subnetwork is a portion of a network, or a network that is part of a larger internetwork. This term is also a rather subjective one; subnetworks can be rather large when they are part of a network that is very large.

> **子网（Subnetwork / Subnet）** 子网是一个网络的一部分，或者是某个更大互联网络中的一个组成网络。这个术语同样带有一定的主观性；当子网隶属于一个非常庞大的网络时，子网本身也可能相当大。

The abbreviated term subnet can refer generically to a subnetwork, but also has a specific meaning in the context of TCP/IP addressing (see Chapter 18).

> 缩写词 subnet 既可以泛指一般的子网，在 TCP/IP 寻址语境下也具有特定的含义（参见第 18 章）。

**Segment (Network Segment)** A segment is a small section of a network. In some contexts, a segment is the same as a subnetwork and the terms are used interchangeably. More often, however, the term segment implies something smaller than a subnetwork. Networks are often designed so that, for the sake of efficiency, computers that are related to each other or that are used by the same groups of people are put on the same network segment.

> **网段（Segment / Network Segment）** 网段是网络中的一个小区块。在某些语境中，网段与子网同义，两个术语可以互换使用。但更常见的是，“网段”一词暗指比子网更小的范围。为了提高效率，网络设计时通常会将彼此关联、或由同一群人使用的计算机放在同一个网段上。

Some LAN technologies—including Ethernet—use the term segment to refer specifically to a collection of geographically proximate machines that are connected directly to each other, either by a single cable or single device such as a hub. Such technologies have specific rules about how many devices can be on a segment, how many segments can be connected together, and so on, depending on what sort of network interconnection devices you are using.

> 包括以太网在内的一些 LAN 技术专门用“网段”一词来指代一组地理位置邻近、通过单根线缆或单个设备（如集线器）直接互连的机器。这类技术对单个网段上可以连接多少台设备、多少个网段可以互连在一起等问题都有明确的规定，具体取决于你所使用的网络互连设备类型。

**Internetwork (or Internet)** Most often, this refers to a larger networking structure that is formed by connecting smaller ones. Again, the term can have either a generic or a specific meaning, depending on context. In some technologies, an internetwork is just a very large network that has networks as components. In others, a network is differentiated from an internetwork based on how the devices are connected together.

> **互联网络（Internetwork，或简称 internet）** 大多数时候，它指由多个较小网络互连而成的更大网络结构。同样，根据语境的不同，该术语既可以有泛指含义，也可以有特定含义。在某些技术中，互联网络仅仅是指以多个网络作为组成部分的超大型网络；而在另一些技术中，网络与互联网络则是根据设备的互连方式来区分的。

An important example of the latter definition is TCP/IP, in which a network usually refers to a collection of machines that are linked at layer 2 of the OSI Reference Model, using technologies like Ethernet or Token Ring, as well as interconnection devices such as hubs and switches. An internetwork is formed when these networks are linked together at layer 3, using routers that pass IP datagrams between networks. Naturally, this is highly simplified, but in studying TCP/IP, you should keep this in mind when you encounter the terms network and internetwork.

> 后一种定义的一个重要例子便是 TCP/IP：在 TCP/IP 中，“网络”通常指在 OSI 参考模型第 2 层通过以太网或令牌环（Token Ring）等技术以及集线器、交换机等互连设备连接起来的一组机器；而当这些网络在第 3 层通过路由器（在网络间转发 IP 数据报）互连在一起时，就构成了“互联网络”。当然，这种说法做了高度简化，但在学习 TCP/IP 时，每当你遇到“网络”和“互联网络”这两个术语，都应当牢记这一区别。

> **[Note / 说明]**
>
> The shorter form of the word internetwork (internet) is often avoided by people who wish to avoid confusion with the proper noun form (Internet). The latter, of course, refers only to the well-known global internetwork of computers and all the services it provides. I personally try to use the word internetwork most of the time in this book instead of internet, for this very reason.
>
> 为了避免与专有名词 Internet（互联网）混淆，人们通常尽量避免使用 internetwork 的缩写形式 internet。后者（大写 Internet）当然仅指众所周知的全球计算机互联网络及其提供的全部服务。正是出于这个原因，我个人在本书中绝大多数时候都尽量使用 internetwork 一词，而不用小写的 internet。

Understanding these different terms is important not only for helping you comprehend what you read about networks, but also because they are important concepts in network design. This is particularly true for LANs in which decisions regarding how to set up segments and how to connect them to each other have an important impact on the overall performance and usability of the network.

> 理解这些不同的术语不仅有助于你读懂有关网络的资料，而且它们本身也是网络设计中的重要概念。对于 LAN 而言尤为如此——关于如何划分网段以及如何将它们互连起来的决策，会对网络的整体性能和可用性产生重大影响。

> **[Key Concept / 核心概念]**
>
> Several terms are often used to describe the relative sizes of networks and parts of networks. The most basic term is network itself, which can refer to most anything, but often means a set of devices connected using an OSI layer 2 technology. A subnetwork is a part of a network (or internetwork), as is a segment, though the latter often has a more specific meaning in certain technologies. An internetwork refers either generically to a very large network, or specifically, to a set of layer 2 networks connected using routers at layer 3.
>
> 有若干术语常用于描述网络及网络各部分的相对规模。最基本的术语就是“网络”本身，它几乎可以指代任何规模的网络，但通常指使用 OSI 第 2 层技术连接起来的一组设备。“子网”是网络（或互联网络）的一部分，“网段”也是如此，不过后者在某些技术中往往有更具体的含义。“互联网络”在广义上指超大型网络，在狭义上则特指在第 3 层通过路由器连接起来的一组第 2 层网络。

The term segment is notably problematic because it is routinely used in two different ways, especially in discussions related to Ethernet. Traditionally, a segment referred to a specific cable. The earliest forms of Ethernet used coaxial cables, and the coaxial cable segment was shared and became the collision domain for the network. Collision domain is a term that refers generally to a collection of hardware devices in which only one can transmit at a time. Devices such as hubs and repeaters were used to extend collision domains by connecting together these segments of cable into wider networks. Over time, the terms collision domain and segment started to be used interchangeably. Thus today a segment can refer either to a specific piece of cable or to a collection of cables connected electrically that represent a single collision domain.

> “网段（segment）”这个术语尤其容易引起歧义，因为人们经常以两种不同的方式使用它，在讨论以太网时更是如此。传统上，网段指的是一根特定的线缆。最早期的以太网使用同轴电缆，这段共享的同轴电缆便构成了该网络的冲突域（collision domain）。冲突域通常指一组同一时刻只允许其中一台设备发送数据的硬件设备集合。诸如集线器和中继器之类的设备被用来将这些线缆网段连接成更宽广的网络，从而扩展了冲突域。久而久之，“冲突域”和“网段”这两个术语便开始被互换使用。因此，如今“网段”既可以指某一根具体的线缆，也可以指在电气上相连、构成单一冲突域的一组线缆。

> **[Note / 说明]**
>
> As if that potential ambiguity in the use of the word segment isn’t bad enough, it also has another, totally unrelated meaning: It is the name of the messages sent in TCP!
>
> 仿佛 segment 一词在用法上的这种潜在歧义还不够让人头疼似的，它还有另一个完全不相干的含义：它也是 TCP 中所发送消息（报文段）的名称！

## The Internet, Intranets, and Extranets / 互联网、内联网与外联网

I mentioned in the preceding discussion of segments, networks, subnetworks, and internetworks that the Internet is really the king of internetworks. After all, you don’t get to be called “the” something unless you pretty much define it!

> 在前文讨论网段、网络、子网和互联网络时，我提到互联网堪称互联网络之王。毕竟，除非你几乎就是某样事物的定义本身，否则是配不上冠以定冠词“the”来称呼的！

In fact, the Internet is not just a large internetwork, but substantially more. The Internet is defined not just as the computers that are connected to each other around the world, but as the set of services and features that it offers. More than that, the Internet defines a specific way of doing things, of sharing information and resources between people and companies. And though it might be a bit melodramatic to say so, to many people, the Internet is a way of life.

> 事实上，互联网不仅仅是一个庞大的互联网络，它的内涵要丰富得多。定义互联网的不仅是遍布全球、彼此相连的计算机，更是它所提供的一整套服务与功能。不仅如此，互联网还定义了一种特定的行事方式——一种在人与人、企业与企业之间共享信息与资源的方式。虽然这么说可能略显夸张，但对许多人而言，互联网就是一种生活方式。

As Internet use exploded in the 1990s, many people realized that the techniques and technologies used on the Internet would be useful if applied to internal company networks as well. The term intranet was coined to refer to an internal network that functioned like a private Internet. It comes from the prefix intra, which means within. Of course, inter is the opposite of intra, so this makes some people think that an intranet is the opposite of an internet. In fact, most intranets are internetworks as well!

> 随着 20 世纪 90 年代互联网使用的爆发式增长，许多人意识到，互联网上使用的技术和方法如果应用到企业内部网络中同样会大有用处。于是“内联网（intranet）”一词应运而生，用来指代运作方式如同私有互联网的内部网络。它源自前缀 intra，意为“在……内部”。当然，inter 是 intra 的反义前缀，这让一些人误以为内联网（intranet）是互联网络（internet）的对立面。实际上，大多数内联网本身也同样是互联网络！

As if that weren’t bad enough from a jargon standpoint, the buzzword buzzards then decided to take matters a step further. If an intranet is extended to allow access to it not only by people or groups strictly from within the organization, but also by people or groups outside the main company, this is sometimes called an extranet. Extra, of course, is a prefix that means outside, or beyond.

> 仿佛单从行话角度来看这还不够折腾人似的，那些热衷造词的“流行词秃鹫”们决定把事情再推进一步。如果一个内联网经过扩展，不仅允许严格意义上属于组织内部的人员或团体访问，还允许主公司之外的人员或团体访问，那么它有时就被称为“外联网（extranet）”。当然，extra 是一个意为“外部”或“超出”的前缀。

So, an extranet is a type of internal, private Internet that, well, isn’t entirely internal. An extranet is an extended intranet, which is really a type of internet that works like the Internet. (You can start to see why I am not a big fan of these fancy terms. But then, I don’t get to choose them; I just have to help you understand them!) An extranet isn’t public and open to all—it is controlled by a private organization. At the same time, it isn’t entirely private either.

> 于是，外联网成了一种……嗯，并不完全“内部”的内部私有互联网。外联网是一种扩展后的内联网，而它本质上又是一种运作方式类似互联网的互联网络。（你大概开始明白为什么我不太喜欢这些花哨的术语了。不过话说回来，这些词也不是我选的；我只是得帮你理解它们罢了！）外联网并非面向所有人公开开放——它由某个私有组织控制；但与此同时，它也并非完全封闭私有的。

> **[Key Concept / 核心概念]**
>
> The generic noun internet is a short form for the word internetwork, while the proper noun Internet refers to the global internetwork of TCP/IP networks that we all know and use. The term intranet refers to an internal network that uses TCP/IP technologies as the Internet does. An extranet is like an intranet that is extended to individuals or organizations outside the company. All these terms can be used ambiguously, so you must take care to determine exactly what they mean in any given context.
>
> 普通名词 internet 是 internetwork（互联网络）的简称，而专有名词 Internet（互联网）则指我们大家熟知并使用的全球 TCP/IP 互联网络。术语“内联网（intranet）”指像互联网一样采用 TCP/IP 技术的内部网络。“外联网（extranet）”则类似于向公司外部的个人或组织延伸的内联网。所有这些术语在用法上都可能存在歧义，因此你必须注意在特定语境中准确判断它们的含义。

As you can see, the lines between the Internet, intranets, and extranets were pretty blurry from the start, and the concepts are rapidly blending into a diffuse gray mass as the whole computing world becomes more tightly integrated. For example, even if you have an entirely private intranet, you will want to connect it to the Internet to communicate with the outside world and to allow access to Internet resources. And an extranet may be implemented, in part, through the public Internet infrastructure, using technologies such as virtual private networking (VPN). I think you get the picture.

> 正如你所见，互联网、内联网与外联网之间的界限从一开始就相当模糊；而随着整个计算世界日益紧密地融为一体，这些概念正迅速混合成一片朦胧的灰色地带。例如，即便你拥有一个完全私有的内联网，你仍然希望将其连接到互联网，以便与外界通信并允许访问互联网资源。而外联网则可能部分借助公共互联网基础设施，通过虚拟专用网络（VPN）等技术来实现。我想你已经明白其中的意思了。

The key that binds all of these concepts together is that they all use Internet technologies, which is a term that is also somewhat vague. This usually refers to the use of the TCP/IP protocol suite, which is the defining technology of the Internet as well as the set of services that are available on the Internet.

> 将所有这些概念联系在一起的关键，在于它们都采用了“互联网技术”——这个术语本身也略显含糊。它通常指使用 TCP/IP 协议族，这既是互联网的核心标志性技术，也是支撑互联网上各类服务的基础。

The bottom line is that being told that a company has an intranet or an extranet—as opposed to a plain old boring network—doesn’t tell you much at all. It is best not to rely on the slogans and instead look at the underlying characteristics of the network or internetwork itself. Furthermore, when designing such a network, you should focus on using the technologies and protocols that make sense—let the marketing people decide what to call it later.

> 归根结底，别人告诉你一家公司拥有“内联网”或“外联网”——而不是一个平平无奇的普通网络——其实并不能提供多少实质信息。最好不要轻信这些宣传口号，而是去考察该网络或互联网络本身的底层特征。此外，在设计此类网络时，你应当专注于选用合理的技术和协议——至于以后该给它起什么名字，就留给市场营销人员去决定吧。

# Chapter 2: Network Performance Issues and Concepts / 第 2 章 网络性能问题与概念

Networking is largely about connecting together devices so that information can be shared between them. Since the idea is to send data from one place to another, a very important characteristic of any network is its speed: How fast can data be transmitted and received? This matter of speed turns out to be only one of several issues that determine the overall performance of a network.

> 网络的核心在于将各种设备连接在一起，以便在它们之间共享信息。既然其目的是将数据从一处传送到另一处，那么任何网络的一项极其重要的特性便是速度：数据能够以多快的速度进行发送和接收？然而事实证明，速度只是决定网络整体性能的诸多因素之一。

In the computing world, performance is, in general, one of the most discussed but least understood characteristics of any system or hardware device. This is true of networking as well. For example, most people know the raw throughput rating of their network hardware, and they may even start to draw conclusions about its capabilities based on those numbers. Many, however, don’t realize that they will never actually achieve that rated amount of performance in the real world.

> 在计算领域，性能通常是任何系统或硬件设备被讨论最多、却又最缺乏深入理解的特性之一，网络领域同样如此。例如，大多数人都知道自己网络硬件的标称原始吞吐量，甚至可能会根据这些数字来推断设备的能力。然而，许多人并没有意识到，在现实环境中他们永远无法真正达到那一标称性能。

Most of the other subtle issues related to performance are also typically ignored or misunderstood, such as the impact of software drivers on hardware performance, and the fact that certain applications need more than just raw bit speed—they need reliable delivery of data. But even beyond all of this, one of the most important issues related to network performance is understanding what your needs are, because then you can make sure you don’t spend too much money for performance you don’t need—or worse, create a network that can’t meet your requirements.

> 与性能相关的其他大多数细微问题也往往遭到忽视或误解，例如软件驱动程序对硬件性能的影响，以及某些应用程序需要的不仅仅是原始比特速率——它们还需要可靠的数据交付。但除此之外，与网络性能相关的最重要问题之一是明确自身需求，因为只有这样，你才能确保不会花冤枉钱去购买并不需要的性能——或者更糟，建出一个无法满足需求的网络。

In this chapter, I discuss various performance issues and concepts that are related to networking in one way or another. First and foremost, I try to put performance in context and also contrast it with nonperformance issues. Then I talk about several key performance terms and metrics: speed, bandwidth, throughput, and latency. I also discuss some of the units used to measure network performance. I then explain how the real-world performance of a network differs from its theoretical performance and talk about factors that have an impact on network performance. I conclude by contrasting full-duplex and half-duplex network operation, and talking about quality of service, which is a concept that is especially important in the use of networks for real-time applications such as streaming multimedia.

> 在本章中，我将讨论与网络息息相关的各类性能问题和概念。首先，也是最重要的，我会把性能放到全局视角中加以审视，并将其与非性能因素进行对比。接着，我将探讨几个关键的性能术语和度量指标：速率、带宽、吞吐量和延迟，并介绍用于衡量网络性能的常用单位。随后，我将解释网络的实际性能与理论性能之间为何存在差异，并分析影响网络性能的各种因素。最后，我将对比全双工与半双工网络工作模式，并讨论服务质量（QoS）——这一概念在将网络用于流媒体等实时应用时尤为重要。

## Putting Network Performance in Perspective / 正确看待网络性能

Performance is probably the mother of all buzzwords in the computer industry. There are many people who consider it the ultimate goal of any computer or computer system, and by extension, any network. A lot of people spend many dollars and hours of time trying to maximize it. There’s good reason for this: Performance is very important. A network that does not offer adequate performance simply will not get the job done for those that rely on it. However, it is very important to keep performance in perspective. Successfully maximizing performance requires that you first take a step back and look at the big picture.

> 性能或许是计算机行业最炙手可热的流行词之母。许多人将其视为任何计算机或计算机系统——进而也是任何网络——的终极目标。无数人为此投入了大量金钱和时间，力求将性能推向极致。这自有其充分理由：性能确实至关重要。一个无法提供足够性能的网络，根本无法满足依赖它的人的工作需要。然而，以客观理性的视角看待性能同样至关重要。要想成功实现性能最大化，你首先必须退后一步，审视全局。

The first question you must ask yourself is also the most essential one: How important is performance to you? Before you answer this question, recall the old auto racing adage: “Speed costs money—how fast do you want to go?” While there are some situations in which you can get much better performance in a network by spending just a little more money, in general, you don’t get more performance without paying for it in some way. That may mean a higher cost for the network, or it may mean a trade-off of some nonperformance feature.

> 你必须问自己的第一个问题，也是最核心的问题是：性能对你究竟有多重要？在回答这个问题之前，不妨回想一下赛车界的一句老话：“速度是要花钱的——你想跑多快？”虽然在某些情况下，只需多花一点钱就能显著提升网络性能，但总体而言，要想获得更高的性能，就必须以某种方式付出代价。这可能意味着更高的网络建设成本，也可能意味着要在某些非性能特性上作出权衡取舍。

If you are designing or specifying a network, it’s very important to keep in mind that your goal is to come up with a system that will meet the needs that were determined for it during requirements analysis. This means coming up with a network that has a level of performance that matches the requirements and leaves some room for expansion. Unless you have an unlimited budget—and who does, right?—your objective is not “performance at any cost.” It is to create a network that meets all of your users’ needs, including balancing performance and nonperformance characteristics, as you will see shortly.

> 如果你正在设计或规划一个网络，务必牢记：你的目标是构建一个能够满足需求分析阶段所确定各项要求的系统。这意味着所设计的网络在性能水平上要与需求相匹配，同时为未来扩展留出一定余量。除非你拥有无限的预算——可谁会有呢，对吧？——否则你的目标绝不是“不计代价追求性能”，而是构建一个满足用户全部需求的网络，其中包括在性能与非性能特性之间取得平衡，这一点你很快就会看到。

> **[Note / 说明]**
>
> Buyer beware. Companies are constantly coming out with the “latest and greatest” high-performance networking technologies. They usually try to sell their technologies by attempting to convince you that you just cannot live without this latest advance; that you “need” to upgrade—immediately, if not sooner! Well, it’s simply not the case. For example, even though you can find Ethernet hardware that runs with a theoretical throughput of 10,000 megabits per second, there are many older networks that continue to work just fine at one 1/100th that speed—or even 1/1,000th!
>
> 购买时务必保持警惕。各大厂商不断推出所谓“最新最强”的高性能网络技术。在推销这些技术时，他们通常会竭力让你相信，没有这项最新突破你就寸步难行，你“必须”升级——而且越快越好，最好立刻就升！但事实根本并非如此。举个例子，尽管市面上已经能买到理论吞吐量高达 10,000 Mbps（兆比特每秒）的以太网硬件，但许多老旧网络在仅为该速率 1/100 甚至 1/1,000 的速度下，依然运行得游刃有余！

Finally, remember that designing a network is usually not an irreversible, permanent decision. Networks can be upgraded and expanded. While it is prudent to build some slack into any network to allow for growth, it is not wise to spend too much time and money planning for the future when changes can be made later. This is especially true given that network hardware prices drop over time. Again, this is a matter of drawing an appropriate balance between future performance planning and budget.

> 最后要记住，设计网络通常并不是一项不可逆转的永久性决策。网络是可以升级和扩展的。尽管在任何网络中预留一定的冗余以应对业务增长是审慎之举，但在日后完全可以进行调整的情况下，为遥远的未来花费过多时间和金钱并不明智。考虑到网络硬件价格会随着时间推移不断下降，这一点就更加明显。归根结底，这依然是在未来性能规划与当前预算之间寻找恰当平衡的问题。

## Balancing Network Performance with Key Nonperformance Characteristics / 平衡网络性能与关键非性能特性

We all know that performance is very important to any network. However, anyone putting together a network must also be concerned with many different nonperformance characteristics as well. Depending on the network, these can be just as essential to the users of the network as performance, and possibly even more critical. More than this, nonperformance issues often trade off against performance, and in fact, more often than not they have to be reduced to get performance to increase.

> 我们都知道性能对任何网络都至关重要。然而，任何搭建网络的人同时也必须关注许多不同的非性能特性。视具体网络而定，这些特性对网络用户而言可能与性能同等重要，甚至更为关键。不仅如此，非性能因素往往与性能存在此消彼长的关系；事实上，很多时候必须牺牲一部分非性能特性，才能换取性能的提升。

Before you can create a very high-performance network, you must understand the key nonperformance network characteristics that you may need to compromise. The following are a few of these issues:

> 在着手构建极高性能的网络之前，你必须了解可能需要作出妥协的关键非性能网络特性。以下是其中的若干要点：

**Design and Implementation Cost** Unless you have bottomless pockets, you must be concerned with the network’s costs. As mentioned earlier, cost is the main trade-off with performance. Going faster usually costs more money.

> **设计与实施成本** 除非你财力雄厚、预算无底，否则就必须关注网络成本。如前所述，成本是与性能最主要的权衡因素。速度越快，通常花钱越多。

**Quality** The quality of the network is a function of the quality of the components used and how they are installed. Quality is important because it impacts all of the other factors, such as reliability and ease of administration, as well as performance. Quality doesn’t trade off directly with performance—you can design high-quality, high-performance networks—but it does compete with performance for resources in the budget. All else being equal, it costs a great deal more to implement a high-quality, high-performance network than a high-quality, low-speed one.

> **质量** 网络质量取决于所选用组件的质量及其安装工艺。质量之所以重要，是因为它不仅影响性能，还影响可靠性、易管理性等所有其他因素。质量并不与性能直接冲突——你完全可以设计出高质量且高性能的网络——但两者会在预算中争夺有限的资源。在其他条件相同的情况下，实施一个高质量、高性能的网络，其成本远高于一个高质量、低速率的网络。

**Standardization** Network protocols and hardware can be designed to meet either universally accepted standards or nonstandard, proprietary ones. Standard designs are almost always preferable, because they make interoperability, upgrading, support, and training easier. Proprietary standards may include enhancements that improve performance, but may increase cost or make management more difficult.

> **标准化** 网络协议和硬件既可以遵循业界公认的通用标准来设计，也可以采用非标准的专有设计。遵循标准的设计几乎总是更受青睐，因为它使互操作性、升级、技术支持和人员培训都更加容易。专有标准或许包含能提升性能的增强功能，但往往会增加成本或加大管理难度。

**Reliability** This is related to several other issues, especially quality and performance. Faster networks aren’t necessarily less reliable, but they are more difficult and expensive to make run reliably than slower ones.

> **可靠性** 可靠性与多项其他因素密切相关，尤其是质量和性能。速度更快的网络未必就更不可靠，但与慢速网络相比，要让高速网络保持可靠运行，难度更大、成本也更高。

**Expandability and Upgradability** It’s very important to always plan for the future when creating a network. Higher-performance networks can be more difficult to expand, and they are certainly more expensive to expand. Once again, the matter of implementing a network with a capacity for future needs now, as opposed to upgrading later if it becomes necessary, is an important network design decision.

> **可扩展性与可升级性** 构建网络时始终为未来做好规划至关重要。性能越高的网络，扩展起来可能越困难，而且扩展成本无疑也越高。再次强调，是在当下就一步到位部署满足未来需求的容量，还是待日后确有必要时再行升级，这是一项重要的网络设计决策。

**Ease of Administration and Maintenance** Higher-performance networks require more work and resources to administer and maintain, and they are more likely to require troubleshooting than slower ones.

> **易管理性与易维护性** 高性能网络需要投入更多的人力和资源进行管理与维护，而且与慢速网络相比，它们更频繁地需要进行故障排查。

**Premises and Utility Issues** Implementation of high-speed networks may be limited by the physical premises or may have an impact on how they are laid out. Choosing a higher-speed option may require more infrastructure to be put in place, thus increasing cost. The classic example of this is choosing between wired and wireless options for a home or small office network. You can go much faster with wires, but do you really want to run them?

> **场地与配套设施问题** 高速网络的部署可能受限于物理场地条件，或者反过来影响场地的布局方式。选择更高速率的方案可能需要铺设更多基础设施，从而推高成本。这方面最经典的例子，就是在家庭或小型办公网络中权衡有线与无线方案：有线网络的速度确实快得多，但你真的愿意到处布线吗？

> **[Key Concept / 核心概念]**
>
> While performance is one of the most important characteristics of any network, there are others that are equally important. In many cases, you must weigh the cost, quality, reliability, expandability, maintainability, and other attributes of a network against overall performance. The faster you want your network to go, the more difficult it is to ensure that these other attributes are kept at sufficiently high levels.
>
> 尽管性能是任何网络最重要的特性之一，但还有其他同等重要的特性。在许多情况下，你必须在网络整体性能与成本、质量、可靠性、可扩展性、可维护性及其他属性之间进行权衡。你希望网络跑得越快，就越难确保这些其他属性同时保持在足够高的水平上。

## Performance Measurements: Speed, Bandwidth, Throughput, and Latency / 性能度量指标：速率、带宽、吞吐量与延迟

A number of terms are commonly used to refer to various aspects of network performance. Some of them are quite similar to each other, and you will often see them used—and in many cases, misused or even abused! I’ll examine each of them to see how they are commonly used and what they really mean.

> 人们常用一系列术语来描述网络性能的各个方面。其中有些术语非常相似，你会经常看到它们被使用——而且在很多情况下是被误用甚至滥用！下面我将逐一剖析这些术语，看看它们的常见用法以及真正的含义。

> **[Note / 说明]**
>
> More than just the issue of different terms related to performance, however, is the more important reality that there are multiple facets to performance. Depending on the application, the manner in which data is sent across the network may be more important than the raw speed at which it is transported. In particular, many multimedia applications require real-time performance; they need data sent in such a manner that it will be delivered steadily. For these purposes, raw speed isn’t as important as consistent speed. This is an issue that is often not properly recognized.
>
> 然而，比区分各种性能术语更重要的现实在于：性能本身具有多个维度。视具体应用而定，数据在网络中的传输方式可能比单纯的原始传输速率更为重要。特别是许多多媒体应用需要实时性能，它们要求数据能够以平稳持续的方式送达。对于这类需求而言，原始速度并不如稳定的速度重要。这一问题往往没有得到应有的认识。

### Speed / 速率

Speed is the most generic performance term used in networking. As such, it can mean just about anything. Most commonly, however, it refers to the rated or nominal speed of a particular networking technology. For example, Fast Ethernet has a nominal speed of 100 Mbps (megabits per second); for that reason, it is often called 100 Mbps Ethernet, or given a designation such as 100BASE-TX.

> 速率（speed）是网络领域中最宽泛的性能术语，因此它几乎可以指代任何与快慢相关的含义。不过最常见的情况是，它指某项特定网络技术的额定速率或标称速率（rated/nominal speed）。例如，快速以太网（Fast Ethernet）的标称速率为 100 Mbps（兆比特每秒），正因如此，它常被称为 100 Mbps 以太网，或被赋予诸如 100BASE-TX 这样的代号。

Rated speed is the biggest performance magic number in networking—you see it used to label hardware devices, and many people bandy the numbers about as if those numbers actually represented the network’s real speed. The problem with using nominal speed ratings is that they are only theoretical, and as such, tell an incomplete story. No networking technology can run at its full-rated speed, and many run substantially below it, due to real-world performance factors.

> 额定速率是网络界最著名的性能“魔数”——你会看到它印在各种硬件设备的标签上，许多人也常常把这些数字挂在嘴边，仿佛它们真的代表了网络的实际运行速度。使用标称额定速率的问题在于，它们仅仅是理论值，因此无法反映全貌。受现实环境中各种性能因素的影响，没有任何网络技术能够以满额标称速率运行，许多技术的实际速率甚至远低于标称值。

Speed ratings such as 100 Mbps Ethernet are also often referred to as the throughput of a technology, even though the maximum theoretical speed of a technology is more analogous to bandwidth than throughput, and the two are not identical.

> 诸如 100 Mbps 以太网这样的额定速率，也经常被称为某项技术的“吞吐量”，尽管一项技术的最大理论速率其实更接近于“带宽”而非“吞吐量”，而且这两者并不完全相同。

### Bandwidth / 带宽

Bandwidth is a widely used term that usually refers to the data-carrying capacity of a network or data-transmission medium. It indicates the maximum amount of data that can pass from one point to another in a unit of time. The term comes from the study of electromagnetic radiation, where it refers to the width of a band of frequencies used to carry data. It is usually given in a theoretical context, though not always.

> 带宽（bandwidth）是一个广泛使用的术语，通常指网络或数据传输介质的数据承载能力。它表示单位时间内能够从一点传送到另一点的最大数据量。该术语源于电磁辐射研究，在那里它指用于承载数据的频带宽度。带宽通常在理论语境下给出，但也不尽然。

Bandwidth is still used in these two senses: frequency bandwidth and data capacity. For example, radio frequencies are used for wireless technologies, and the bandwidth of such technologies can refer to how wide the radio frequency band is. More commonly, though, bandwidth refers to how much data can be sent down a network, and it is often used in relative terms. For example, for Internet access, a cable or xDSL connection is considered high-bandwidth access; using a regular analog modem is low-bandwidth access.

> 如今，带宽仍然在这两种意义上使用：频带宽度和数据容量。例如，无线技术使用射频信号，此类技术的带宽可以指所占无线电频带的宽度。不过更常见的是，带宽指网络能够传输多少数据，且往往以相对概念来使用。例如，在互联网接入方面，有线电视宽带或 xDSL 连接被视为高带宽接入，而使用普通模拟调制解调器则属于低带宽接入。

### Throughput / 吞吐量

Throughput is a measure of how much actual data can be sent per unit of time across a network, channel, or interface. While throughput can be a theoretical term like bandwidth, it is more often used in a practical sense—for example, to measure the amount of data actually sent across a network in the real world. Throughput is limited by bandwidth, or by rated speed: If an Ethernet network is rated at 100 Mbps, that’s the absolute upper limit on throughput, even though you will normally get quite a bit less. So, you may see someone say that they are using a 100 Mbps Ethernet connection but getting throughput of, say, 71.9 Mbps on their network.

> 吞吐量（throughput）衡量的是单位时间内通过网络、信道或接口所能发送的实际数据量。虽然吞吐量也可以像带宽一样用作理论术语，但它更多是在实际意义上使用的——例如，用于衡量现实环境中网络上真正传输的数据量。吞吐量受限于带宽或额定速率：如果一个以太网的额定速率是 100 Mbps，那就是吞吐量的绝对上限，尽管你实际得到的通常会低上不少。因此，你可能会听到有人说，他们使用的是 100 Mbps 以太网连接，但网络上实测吞吐量只有比如 71.9 Mbps。

The terms bandwidth and throughput are often used interchangeably, even though they are really not exactly the same.

> 带宽和吞吐量这两个术语经常被互换使用，尽管它们实际上并不完全相同。

### Latency / 延迟

Latency is a very important, often overlooked term, which refers to the timing of data transfers on a communications channel or network. One important aspect of latency is how long it takes from the time a request for data is made until it starts to arrive. Another aspect is how much control a device has over the timing of the data that is sent, and whether the network can be arranged to allow for the consistent delivery of data over a period of time. Low latency is considered better than high latency.

> 延迟（latency，亦称时延）是一个非常重要却常常被忽视的术语，它指的是通信信道或网络上数据传输的时间特性。延迟的一个重要方面，是从发出数据请求到数据开始到达所需的时间；另一个方面，则是设备对所发送数据时序的控制程度，以及网络能否经过调度，在一段时间内实现数据的持续稳定交付。通常认为低延迟优于高延迟。

### Summary of Performance Measurements / 性能度量指标小结

As with all networking terms, there are no hard-and-fast rules; many people are rather loose with their use of terms relating to performance measurement. You will even see terms such as throughput bandwidth, bandwidth throughput, and other charming inventions from the department of redundancy department. More often, you will just see a lot of mishmashed term usage, and especially, spurious conclusions being drawn about what data streams a network can handle based on its rated speed. Making matters worse is that speed ratings are usually specified in bits per second, but throughput may be given in bits or bytes per second.

> 与所有网络术语一样，这里并没有一成不变的硬性规定；许多人在使用与性能度量相关的术语时相当随意。你甚至会看到诸如“吞吐量带宽（throughput bandwidth）”、“带宽吞吐量（bandwidth throughput）”之类堪称“冗余部门的冗余科”炮制出来的奇妙词汇。更常见的情况是各种术语混杂不清，尤其是仅凭额定速率就对网络所能承载的数据流得出似是而非的结论。雪上加霜的是，额定速率通常以比特每秒（bps）标示，而吞吐量既可能以比特每秒给出，也可能以字节每秒给出。

> **[Key Concept / 核心概念]**
>
> The three terms used most often to refer to the overall performance of a network are speed, bandwidth, and throughput. These are related and often used interchangeably, but are not identical. The term speed is the most generic and often refers to the rated or nominal speed of a networking technology. Bandwidth can mean either the width of a frequency band used by a technology or more generally, data capacity, where it's used as more of a theoretical measure. Throughput is a specific measure of how much data flows over a channel in a given period of time. It is usually a practical measurement.
>
> 用于指代网络整体性能最常见的三个术语是速率、带宽和吞吐量。它们彼此相关且常被混用，但并非同一概念。“速率”最为宽泛，常指某项网络技术的额定或标称速率；“带宽”既可以指技术所用的频带宽度，也可以更宽泛地指数据容量，通常作为理论度量使用；“吞吐量”则是特定时间段内通过信道的数据量的具体度量，通常指的是实际测量值。

In general, speed, bandwidth, and throughput get a lot of attention, while latency gets little. Yet latency considerations are very important for many real-time applications such as streaming audio and video and interactive gaming. In fact, they are often more important than raw bandwidth.

> 总的来说，速率、带宽和吞吐量备受关注，而延迟却鲜有人问津。然而，对于流媒体音视频和互动游戏等许多实时应用而言，延迟的考量至关重要；事实上，延迟往往比原始带宽更为重要。

For example, suppose you move to a rural home, and your choices for Internet access are a regular 28.8 Kbps modem connection or fancy satellite Internet. The companies selling satellite connectivity call it “broadband” and advertise very high rated speeds—400 Kbps or more. They make a big deal about it being “over ten times as fast as dial-up,” and they certainly charge a lot for this very high-tech service. This is a slam dunk, right?

> 举个例子，假设你搬到了一处乡村住宅，可供选择的互联网接入方式只有普通的 28.8 Kbps 调制解调器拨号连接，或者时髦的卫星互联网。销售卫星接入的公司将其标榜为“宽带”，宣传其极高的额定速率——400 Kbps 甚至更高。他们大肆吹嘘它“比拨号上网快十倍以上”，自然也为这项高科技服务收取高昂的费用。这看起来是毫无疑问的选择，对吧？

Wrong. The satellite connection has high bandwidth, but very poor (high) latency due to the time it takes for the signals to travel to and from the satellite. It is definitely much better than the modem for downloading that nice little 150 MB patch from Microsoft. However, it is much worse than the modem for playing the latest online video game with your buddy over the Internet, because of the latency, or lag, in transmissions. Every move you make in your game will be delayed for over half a second as the signal bounces around between the satellite and the earth, making online gaming nearly impossible. Thus, whether satellite Internet is worth the extra money depends entirely on what you plan to use it for.

> 错了。卫星连接虽然带宽很高，但由于信号往返于卫星与地面之间需要耗费时间，它的延迟极差（很高）。如果你要从微软下载一个 150 MB 的补丁包，卫星宽带无疑比调制解调器快得多。但如果你想和好友在网上联机打最新的网络游戏，由于传输延迟（即卡顿，lag），卫星连接的表现反而远不如调制解调器。你在游戏中做出的每一个操作，都会因为信号在卫星与地球之间来回折返而延迟半秒以上，导致联机游戏几乎无法进行。因此，卫星互联网是否值那么多额外的钱，完全取决于你打算拿它来做什么。

> **[Note / 说明]**
>
> An important issue closely related to latency is quality of service, a general term that refers (among other things) to the ability of networks to deliver necessary bandwidth and reliable data transfer for applications that need it. See the section “Quality of Service (QoS)” later in the chapter.
>
> 与延迟密切相关的另一项重要议题是服务质量（QoS），这是一个通用术语，它所涵盖的内容之一，就是网络为有需求的应用程序提供必要带宽和可靠数据传输的能力。详见本章后文的“服务质量（QoS）”一节。

> **[Key Concept / 核心概念]**
>
> Where bandwidth and throughput indicate how fast data moves across a network, latency describes the nature of how it is conveyed. It is most often used to describe the delay between the time that data is requested and the time when it arrives. A networking technology with very high throughput and bad (high) latency can be worse for some applications than one with relatively low throughput but good (low) latency.
>
> 带宽和吞吐量表明数据在网络中移动得有多快，而延迟则描述了数据被传送的方式特性。它最常用于描述从请求数据到数据到达之间的时延。对于某些应用程序而言，一种吞吐量很高但延迟很差（高延迟）的网络技术，其表现可能还不如另一种吞吐量相对较低但延迟良好（低延迟）的技术。

## Understanding Performance Measurement Units / 理解性能度量单位

People who make networking hardware, or write materials that try to tell you how to operate it, use many terms to describe performance, such as throughput and bandwidth. (These terms are explained in the previous section.) In addition, they also use several different units to measure performance. Unfortunately, these units are often used incorrectly, and they are also very similar to each other in name. Worse, they also have overlapping abbreviations, and lots of people use these abbreviations without making clear what the heck they are talking about. Isn’t that great?

> 制造网络硬件的人，以及撰写操作指南材料的人，会使用许多术语来描述性能，例如吞吐量和带宽（这些术语已在上节解释过）。此外，他们还使用多种不同的单位来衡量性能。遗憾的是，这些单位不仅经常被用错，而且名称彼此极为相似。更糟糕的是，它们的缩写也相互重叠，而许多人在使用这些缩写时根本不说明自己到底在指代什么。真够让人头疼的，不是吗？

### Bits and Bytes / 比特与字节

The first issue is the infamous letter B. Or rather, I should say, the matter of the big B and the little b. By popular convention, the capitalized B is supposed to be used for byte, and the lowercase b for bit—this is the way these abbreviations are always used in this book.

> 第一个问题就是臭名昭著的字母 B——或者更准确地说，是大写 B 与小写 b 之争。按照通行惯例，大写 B 应当表示字节（byte），小写 b 表示比特（bit）——本书始终严格遵循这一缩写惯例。

> **[Note / 说明]**
>
> A byte is normally eight bits; sometimes the term octet is used instead. If you aren’t familiar with these terms, refer to Chapter 4 for a primer on binary basics, where you will also find a discussion of the small controversy related to bytes and octets.
>
> 一个字节通常由 8 个比特组成，有时也会使用“八位组（octet）”一词代替。如果你对这些术语不熟悉，请参阅第 4 章的二进制基础知识入门，其中还讨论了关于字节与八位组之间的小争议。

Unfortunately, this convention is not followed strictly by everyone. As a result, you may on occasion see b being used to refer to bytes, and B used for bits. This b and B business causes a tremendous amount of confusion sometimes, with people mistaking bits for bytes and accidentally thinking that networks are running eight times faster or slower than they really are.

> 不幸的是，并非每个人都严格遵守这一惯例。因此，你偶尔会看到有人用 b 表示字节，用 B 表示比特。这种大小写 B/b 的混乱有时会造成极大的误解，人们会把比特误当成字节，从而错误地以为网络运行速度比实际情况快了八倍或慢了八倍。

Bear in mind when looking at speed ratings that they are almost always given in terms of bits, not bytes. The 56K in a modem rating means 56,000 bits, not 56,000 bytes of theoretical transfer speed. (This is true even if someone calls it a “56K” modem.) Similarly, Fast Ethernet operates at 100 megabits per second, not megabytes, and a 1.544 Mbps T1 link sends a theoretical maximum of 1,544,000 bits each second. This, at least, is usually pretty consistent.

> 查看额定速率时请牢记：它们几乎总是以比特而非字节为单位给出的。调制解调器标称的 56K 指的是理论传输速率为 56,000 比特，而不是 56,000 字节（即便人们只简称为“56K”调制解调器，也是如此）。同理，快速以太网的运行速率是 100 兆比特每秒而非兆字节每秒，而 1.544 Mbps 的 T1 链路每秒理论最多发送 1,544,000 比特。至少在这一点上，业界通常还算比较一致。

When it comes to throughput measurements, however, both bits and bytes are used, so you have to be careful. Raw throughput values are normally given in bits per second, but many software applications report transfer rates in bytes per second, including many web browsers and FTP client programs. This often leads to users wondering why they are only getting one-eighth of their expected download or transfer speeds.

> 然而，一旦涉及吞吐量测量，比特和字节两者都会用到，因此必须格外小心。原始吞吐量数值通常以比特每秒给出，但许多软件应用程序——包括许多 Web 浏览器和 FTP 客户端程序——却以字节每秒来报告传输速率。这常常导致用户纳闷，为什么自己的下载或传输速度只有预期值的八分之一。

> **[Key Concept / 核心概念]**
>
> In most cases in discussions of networking performance, the lowercase letter b refers to bits and the uppercase B to bytes. However, these conventions are not always universally followed, so context must be used to interpret a particular measurement.
>
> 在大多数关于网络性能的讨论中，小写字母 b 指比特，大写字母 B 指字节。然而，这些惯例并非放之四海而皆准，因此必须结合上下文来解读具体的度量数值。

The standard unit for bit throughput is the bit per second, which is commonly abbreviated bit/s, bps, or b/s. The byte unit is byte per second, abbreviated bytes/s, Bps or B/s—unless some cruel author decides to use a lowercase b just to confuse you! This means that the maximum theoretical throughput of 100BASE-TX (100 Mbps) Ethernet is about 12 MB/s. Where the context is unclear, it is better to spell out the unit as 100 Mbits/s or 12 Mbytes/s, which, of course, I try to do in this book.

> 比特吞吐量的标准单位是比特每秒，通常缩写为 bit/s、bps 或 b/s。字节单位是字节每秒，缩写为 bytes/s、Bps 或 B/s——除非某个残忍的作者故意用小写 b 来把你绕晕！这意味着 100BASE-TX（100 Mbps）以太网的最大理论吞吐量大约为 12 MB/s。在上下文不够明确的地方，最好将单位完整拼写为 100 Mbits/s 或 12 Mbytes/s，而本书当然也会尽量做到这一点。

You will also occasionally, especially when dealing in the realm of communications, see throughput measured in characters per second, or cps. In most computer systems (including PCs), each character takes up one byte, so cps is equivalent to bytes/s, B/s, or Bps.

> 你偶尔还会看到——尤其是在传统通信领域——用字符每秒（characters per second，缩写为 cps）来衡量吞吐量。在大多数计算机系统（包括 PC）中，每个字符占用一个字节，因此 cps 等价于 bytes/s、B/s 或 Bps。

Of course, most networking technologies don’t move just a few bits and bytes around every second; they move, thousands, millions, or even billions. Thus, most speed ratings are not in bits per second, but rather kilobits (Kb), megabits (Mb), or gigabits (Gb) per second, and the same thing can be done for bytes. Thus, you find terms such as 100 Mbps Ethernet or 700 kb/s ADSL.

> 当然，大多数网络技术每秒传输的绝不仅仅是区区几个比特或字节，而是成千、上百万甚至数十亿个。因此，大多数额定速率并不直接以比特每秒表示，而是采用千比特（Kb）、兆比特（Mb）或吉比特（Gb）每秒，字节单位也是同理。于是你便会见到诸如 100 Mbps 以太网或 700 kb/s ADSL 这样的表述。

Here, you run into another problem: the existence of both decimal and binary versions of the terms kilo, mega, and giga. For example, the decimal form of the prefix for a million (mega) is 10⁶ or 1,000,000, while the binary form is 2²⁰ or 1,048,576. This differential of about 5 percent leads to all sorts of confusion. When you see these abbreviations, bear in mind that in networking, they almost always refer to the decimal form. Thus, 100 Mbps Ethernet is rated at 100,000,000 bits per second, not 104,857,600 bits per second.

> 在这里，你还会遇到另一个问题：千（kilo）、兆（mega）和吉（giga）这些词头同时存在十进制和二进制两个版本。例如，表示百万的词头“兆（mega）”的十进制形式是 10⁶ 即 1,000,000，而二进制形式是 2²⁰ 即 1,048,576。这大约 5% 的差值引发了各种各样的混淆。当你看到这些缩写时，请记住，在网络领域中它们几乎总是采用十进制形式。因此，100 Mbps 以太网的额定速率是每秒 100,000,000 比特，而不是每秒 104,857,600 比特。

> **[Key Concept / 核心概念]**
>
> The unit most often used to express networking throughput is bits per second or bps. This term is often expressed in thousands, millions, or billions as Kbps, Mbps, or Gbps. It almost always uses the decimal, not binary, versions of the kilo, mega, or giga multipliers.
>
> 表示网络吞吐量最常用的单位是比特每秒（bps），并常以千、百万、十亿倍的形式表示为 Kbps、Mbps 或 Gbps。这些单位几乎总是使用十进制而非二进制版本的 kilo、mega、giga 倍率。

### Baud / 波特

Finally, there’s another term that you will encounter frequently in discussions of modems and some other technologies: the baud. Named for telegraphy pioneer Jean-Maurice-Émile Baudot (1845–1903), this unit measures the number of changes, or transitions, that occur in a signal in each second. So, if the signal changes from a one value to a zero value (or vice versa) one hundred times per second, that is a rate of 100 baud.

> 最后，在讨论调制解调器及某些其他技术时，你还会频繁遇到另一个术语：波特（baud）。该单位以电报先驱让-莫里斯-埃米尔·博多（Jean-Maurice-Émile Baudot，1845–1903）的姓氏命名，用于衡量信号每秒钟发生变化（即跳变）的次数。因此，如果信号每秒钟从 1 跳变为 0（或反之）共一百次，其速率就是 100 波特。

In the early days of very slow modems, each bit transition encoded a single bit of data. Thus, 300 baud modems sent a theoretical maximum of 300 bits per second of data. This led to people confusing the terms baud and bits per second—and the terms are still used interchangeably far too often. You will commonly hear people refer to a 28.8 Kbps modem, for example, as running at 28,800 baud.

> 在早期速率极低的调制解调器时代，每次信号跳变只编码一个比特的数据。因此，300 波特的调制解调器理论上每秒最多发送 300 比特数据。这导致人们将“波特”与“比特每秒”混为一谈——至今这两个术语依然太频繁地被混用。例如，你常常会听到有人把 28.8 Kbps 的调制解调器说成以 28,800 波特运行。

But the two units are in fact not the same; one measures data (the throughput of a channel), and the other measures transitions (called the signaling rate). Modern modems use advanced modulation techniques that encode more than one bit of data into each transition. A 28,800 bps modem typically encodes nine bits into each transition; it runs at 3,200 baud, not 28,800 baud (the latter number being the product of 3,200 and 9). In fact, there’s no way to operate a modem on a conventional phone line at 28,800 baud—it exceeds the frequency bandwidth of the phone line. That’s the reason why advanced modulation is used to encode more data into each transition.

> 但这两个单位实际上并不相同：一个衡量的是数据量（信道的吞吐量），另一个衡量的是信号跳变次数（称为码元速率或信令速率，signaling rate）。现代调制解调器采用先进的调制技术，能够在每一次信号跳变中编码多个比特的数据。一台 28,800 bps 的调制解调器通常在每次跳变中编码 9 个比特；它实际运行在 3,200 波特，而不是 28,800 波特（后者是 3,200 × 9 的乘积）。事实上，在传统电话线上根本不可能以 28,800 波特运行调制解调器——这超出了电话线的频带宽度。这正是人们采用先进调制技术以便在每次跳变中编码更多数据的原因。

> **[Key Concept / 核心概念]**
>
> The baud and bps units are often treated equivalently, but are not the same. Baud measures not the throughput of a network but its signaling rate, meaning the number of times that the signal changes value in each second. Since modern encoding and modulation techniques often encode either greater or less than one bit value into each such transition, the throughput and baud rate of network technologies are usually different.
>
> 波特（baud）和比特每秒（bps）常被等同视之，但二者并不相同。波特衡量的不是网络的吞吐量，而是其信令速率，即信号每秒钟改变取值的次数。由于现代编码和调制技术往往在每次跳变中编码多于或少于 1 个比特的信息，网络技术的吞吐量与波特率通常是不同的。

## Theoretical and Real-World Throughput, and Factors Affecting Network Performance / 理论吞吐量、实际吞吐量及影响网络性能的因素

When assessing the performance of networks, keep in mind that there is always a difference between theoretical speed ratings and real-world throughput. If your network is set up well, this difference is relatively small but still significant. Otherwise, the difference can be extremely large. (Notice that the difference between theoretical and practical performance can never be negligible.)

> 在评估网络性能时，请牢记：理论额定速率与实际吞吐量之间永远存在差距。如果你的网络配置得当，这种差距相对较小，但依然不容忽视；否则，差距可能会极其巨大。（请注意，理论性能与实际性能之间的差异绝不可能微不足道。）

There are many reasons for the difference between what a network or communications method is supposed to be able to do and what it actually can do. The reasons generally fall into three categories: normal network overhead, external performance limiters, and network configuration problems.

> 导致网络或通信方式“理论上能做到”与“实际上能做到”之间存在差距的原因有很多，总体上可归为三大类：正常网络开销、外部性能限制因素以及网络配置问题。

> **[Note / 说明]**
>
> There are many different ways of measuring and assessing performance. Synthetic benchmark programs are often used to measure throughput, and can produce impressive performance scores, which usually have little to do with how a network will actually operate. Such metrics are best used for comparison purposes by showing that one network or system is faster than another, rather than by paying too much attention to the actual number the metrics produce. Even when doing comparisons, however, caution is wise.
>
> 测量和评估性能的方法多种多样。合成基准测试程序（synthetic benchmark）常被用来测试吞吐量，并且能跑出令人惊叹的性能分数，但这些分数通常与网络的实际运行表现关系不大。这类指标最适合用于横向对比，以说明某个网络或系统比另一个更快，而不必过分拘泥于测试给出的绝对数值。即便用于对比，保持谨慎也是明智之举。

### Normal Network Overhead / 正常网络开销

Every network has some degree of normal network overhead, which guarantees that you will never be able to use all of the bandwidth of any connection for data. Take as an example 10 Mbps Ethernet. Sure, the line may be able to transmit 10,000,000 bits every second, but not all of those bits are data! Some are used to package and address the data—data can’t just be thrown onto the network in raw form. Also, many of those bits are used for general overhead activities, and they deal with collisions on transmissions and other issues. There are natural inefficiencies in any networking technology.

> 每一个网络都存在一定程度的正常网络开销（overhead），这决定了你永远无法将任何连接的全部带宽都用于传输有效数据。以 10 Mbps 以太网为例：诚然，线路每秒也许能传输 10,000,000 个比特，但这些比特并非全是有效数据！其中一部分用于封装数据和标示地址——数据不能以原始裸露的形式直接丢到网络上。此外，还有许多比特用于常规开销活动，以处理传输冲突及其他问题。任何网络技术都存在固有的效率损耗。

Even beyond this, there are other overhead issues. Any network transaction involves a number of different hardware and software layers, and overhead exists at each of them, from the application and operating system down to the hardware. These overheads mean that you generally lose at least 20 percent of the rated speed of a local area network (LAN) technology off the top, and sometimes even more. For example, 7 Mbps user data throughput on a regular 10 Mbps Ethernet network is actually very good.

> 不仅如此，还有其他层面的开销问题。任何一次网络事务都要经过多个不同的硬件和软件层，从应用程序、操作系统一直到底层硬件，每一层都会引入开销。这些开销意味着，对于局域网（LAN）技术而言，你一上来通常就会损失至少 20% 的额定速率，有时甚至更多。例如，在普通的 10 Mbps 以太网上获得 7 Mbps 的用户数据吞吐量，其实就已经非常不错了。

### External Performance Limiters / 外部性能限制因素

There are external factors that limit the performance of a network. Important issues here include the ability of the hardware to process the data and also any bandwidth limitations that exist in the chain of data transmission between two nodes. Hardware issues most often show up with very fast networking technologies.

> 还有一些外部因素会限制网络的性能，其中关键问题包括硬件处理数据的能力，以及两个节点之间数据传输链路中存在的任何带宽瓶颈。硬件问题在超高速网络技术中尤为常见。

Consider a gigabit (1,000 Mbps) Ethernet connection between two regular PCs. In theory, this connection should allow the transmission of 1 GB of data every second. Even beyond the matter of overhead mentioned earlier, no regular PC is capable of pumping this much data per second. Only high-end servers have this capacity—and even they would have problems sustaining this unless they were doing nothing else. An older PC’s hard disk probably can’t even stream data fast enough to keep a 100 Mbps Ethernet connection busy. Thus, upgrading a 100 Mbps Ethernet card in an older machine to gigabit is not likely to help as much as you might expect.

> 设想两台普通 PC 之间的一条千兆（1,000 Mbps）以太网连接。理论上，这条连接每秒应当能传输 1 GB（注：原文如此，按比特换算应为约 125 MB/s）的数据。抛开前面提到的开销不谈，普通 PC 根本没有能力每秒吞吐这么多数据。只有高端服务器才具备这种处理能力——而且即便是高端服务器，除非专心致志不做其他任何工作，否则也很难持续维持这样的速率。一台老式 PC 的硬盘甚至可能无法以足够快的速度读写数据流来跑满一条 100 Mbps 以太网连接。因此，把老旧机器上的 100 Mbps 网卡升级为千兆网卡，所能带来的提升很可能远不如你预期的那么大。

Bandwidth limitations cause network throughput issues because the entire network can run only as fast as its slowest link. These bottlenecks create reduced performance. As a common example, suppose you have a cable modem connection to the Internet that is rated at 1 Mbps for downloads. It may be very fast most of the time, but if the website you are accessing is totally bogged down or it is having connectivity problems itself, you are not going to download from that site at 1 Mbps. In fact, your download probably won’t even get close to that speed.

> 带宽限制之所以会引发网络吞吐量问题，是因为整个网络的运行速度只能取决于其最慢的那一段链路。这些瓶颈会拉低整体性能。举个常见的例子，假设你的有线宽带互联网连接标称下载速率为 1 Mbps。它在大多数时候可能确实很快，但如果你正在访问的网站本身负载过重，或者它自己的网络连接出了问题，你就不可能以 1 Mbps 的速度从该网站下载内容。事实上，你的下载速度甚至可能远达不到这个水平。

Finally, it’s also important to remember that there are many technologies that simply do not always operate at a constant fixed speed, though they may change speeds based on physical network characteristics. A good example is an analog modem, which can vary greatly in performance depending on the quality of the line over which it operates.

> 最后，同样要记住，许多技术本身并不会始终以恒定不变的速率运行，而是会根据物理网络特性动态调整速率。模拟调制解调器就是一个很好的例子，其性能会因所使用电话线路的质量差异而大幅波动。

### Network Configuration Problems / 网络配置问题

The issues I mentioned earlier are usually ones that you cannot do anything about; they are just the nature of the networking beast. The third category of performance limiters, misconfiguration, is different. This refers to network slowdowns that occur because hardware or software has not been set up correctly. Poor cabling, misconfigured interface cards, or bad drivers can seriously reduce the performance of a network—by 90 percent or even more.

> 前面提到的那些问题通常让你无能为力，因为它们本就是网络技术的固有属性。但第三类性能限制因素——配置错误（misconfiguration）——则截然不同。它指的是由于硬件或软件设置不当而导致的网络变慢。劣质线缆、配置错误的网卡或糟糕的驱动程序，都可能严重拖垮网络性能——使其下降 90% 甚至更多。

These problems can usually be corrected, but only if you are looking for them. Driver problems are particularly insidious because the natural tendency is for people to blame hardware when slowdowns occur. However, you cannot get the most of your hardware devices without proper software to run it. These issues are much more significant with bleeding-edge hardware than with established products, incidentally.

> 这些问题通常是可以修复的，但前提是你得主动去排查。驱动程序问题尤其隐蔽，因为一旦网络变慢，人们的本能反应往往是归咎于硬件。然而，如果没有合适的软件来驱动，你根本无法发挥硬件设备的最大潜能。顺带一提，这类问题在前沿尖端硬件上比在成熟稳定的产品上要突出得多。

Also included in this category of issues are problems that occur due to poor design. For example, putting 30 busy workstations on a shared 10 Mbps Ethernet segment is likely to result in poor performance—using a switch would be much better. Another common mistake is not providing a “fatter pipe” (higher bandwidth connection) to servers in a client/server setup. These issues can be avoided or ameliorated by reconfiguring the network—or even better, by designing it properly in the first place, right?

> 归入这一类的还包括因设计不当引发的问题。例如，将 30 台繁忙的工作站放在同一个共享式 10 Mbps 以太网网段上，很可能会导致性能低下——改用交换机则会好得多。另一个常见错误是在客户端/服务器架构中没有为服务器配备“更粗的管道”（更高带宽的连接）。这些问题可以通过重新配置网络来避免或缓解——或者更好的是，一开始就把网络设计合理，不是吗？

### Asymmetry / 非对称性

Bear in mind that many networking technologies, especially ones used for Internet access, are asymmetric, meaning that they offer much higher bandwidth in one direction than the other. Usually, this is arranged so that more bandwidth goes down to the user than from the user to the network, since most Internet users download far more than they upload. However, it’s always important to find out if a speed rating is for both directions, or for only one direction, and if so, what the other direction’s speed is. Common technologies with asymmetric performance include 56K modems, Asymmetric Digital Subscriber Line (ADSL), cable modems, and satellite Internet access. Beware, because the marketing people who sell these technologies will often try to hide the asymmetry of their services, usually highlighting only the bigger download figure and avoiding mention of the slower uploads.

> 请注意，许多网络技术——尤其是用于互联网接入的技术——都是非对称的（asymmetric），这意味着它们在一个方向上提供的带宽远高于另一个方向。通常，这样安排是为了让下行到用户的带宽大于用户上行到网络的带宽，因为大多数互联网用户的下载量远超上传量。不过，务必弄清楚标称速率是双向一致的，还是仅针对单向的；如果是单向的，另一方向的速率又是多少。常见的非对称性能技术包括 56K 调制解调器、非对称数字用户线（ADSL）、有线电视调制解调器（cable modem）以及卫星互联网接入。要多加留意，因为推销这些技术的营销人员往往会刻意掩饰服务的非对称性，通常只大肆宣扬较大的下载速率数字，而对较慢的上传速率避而不谈。

Asymmetry can also have unexpected effects on network performance, because most communications, even if they seem unidirectional, are not. The most common case is when an Internet access technology has much higher download bandwidth than upload bandwidth. When using TCP/IP to download data, acknowledgments must be sent regularly. If the upstream bandwidth is too low, this may make it impossible to fully exploit the download bandwidth of the link.

> 非对称性还可能对网络性能产生意想不到的影响，因为绝大多数通信即便表面上看起来是单向的，实际上也并非如此。最常见的情况出现在下载带宽远高于上传带宽的互联网接入技术中：当使用 TCP/IP 下载数据时，接收方必须定期发送确认（acknowledgment）消息。如果上行带宽过低，就可能导致根本无法充分利用该链路的下行带宽。

> **[Key Concept / 核心概念]**
>
> The theoretical rated speed of a network is never achieved in practice for a number of reasons. Overhead issues mean that not all of the possible capacity of a network can be used for data. External factors such as hardware bandwidth limitations restrict data input and output. Configuration problems can also greatly reduce real-world performance. Finally, it is important to remember that many technologies are asymmetric, offering higher speed in one direction than the other, and often, the larger number is the one that is advertised.
>
> 出于多种原因，网络的理论额定速率在实践中永远无法达到。开销问题意味着网络并非所有可用容量都能用来传输有效数据；硬件处理能力与链路带宽限制等外部因素会制约数据的输入和输出；配置问题也会大幅降低实际性能。最后必须牢记，许多技术是非对称的，一个方向的速率高于另一个方向，而商家宣传的往往只是较大的那个数字。

## Simplex, Full-Duplex, and Half-Duplex Operation / 单工、全双工与半双工工作模式

Another aspect of performance that is worthy of some attention is the mode of operation of the network or connection. Obviously, whenever we connect together Device A and Device B, there must be some way for Device A to send to Device B and Device B to send to Device A. Many people don’t realize, however, that networking technologies can differ in terms of how these two directions of communication are handled. Depending on how the network is set up and the characteristics of the technologies used, you may be able to improve performance through the selection of performance-enhancing modes.

> 性能的另一个值得关注的方面，是网络或连接的工作模式（mode of operation）。显然，每当我们将设备 A 和设备 B 连接在一起时，必定需要某种机制让设备 A 能向设备 B 发送数据，同时也让设备 B 能向设备 A 发送数据。然而，许多人并没有意识到，不同的网络技术在处理这两个通信方向时存在差异。根据网络的组建方式及所用技术的特性，你或许可以通过选择增强性能的工作模式来提升网络表现。

Let’s begin with a look at the three basic modes of operation that can exist for any network connection, communications channel, or interface.

> 下面我们先来看看任何网络连接、通信信道或接口可能采用的三种基本工作模式。

### Simplex Operation / 单工模式

In simplex operation, a network cable or communications channel can send information in only one direction; it’s a one-way street. This may seem counterintuitive: What’s the point of communications that travel in only one direction? In fact, there are at least two different places in which simplex operation is encountered in modern networking.

> 在单工模式（simplex operation）下，一条网络线缆或通信信道只能沿单一方向发送信息，就像一条单行道。这听起来似乎有违直觉：只能单向传输的通信有什么意义呢？事实上，在现代网络中，至少有两个场景会遇到单工模式。

The first is when two distinct channels are used for communication: one transmits from A to B and the other from B to A. This is surprisingly common, even though it isn’t always obvious. For example, most, if not all, fiber-optic communication is simplex, meaning that it uses one strand to send data in each direction. But this may not be obvious if the pair of fiber strands are combined into one cable.

> 第一种情况是使用两条独立的信道进行通信：一条负责从 A 发送到 B，另一条负责从 B 发送到 A。这种做法其实非常普遍，只是未必一目了然。例如，绝大多数（即便不是全部）光纤通信本质上都是单工的，也就是说每个方向各使用一根光纤来发送数据。但如果把这一对光纤封装在同一根光缆里，这一点就不那么显而易见了。

Simplex operation is also used in special types of technologies, especially ones that are asymmetric. For example, one type of satellite Internet access sends data over the satellite only for downloads, while a regular dial-up modem is used for upload to the service provider. In this case, both the satellite link and the dial-up connection are operating in a simplex mode.

> 单工模式也用于某些特殊类型的技术，尤其是非对称技术。例如，有一种卫星互联网接入方式仅通过卫星链路传输下行下载数据，而上行到服务提供商的数据则通过普通的拨号调制解调器发送。在这种情况下，卫星链路和拨号连接都以单工模式运行。

### Half-Duplex Operation / 半双工模式

Technologies that employ half-duplex operation are capable of sending information in both directions between two nodes, but only one direction or the other can be utilized at a time. This is a fairly common mode of operation when there is only a single network medium (cable, radio frequency, and so forth) between devices.

> 采用半双工模式（half-duplex operation）的技术能够在两个节点之间双向发送信息，但同一时刻只能使用其中一个方向。当设备之间只有单一网络介质（如单根线缆、单个射频信道等）时，这是一种相当常见的工作模式。

While this term is often used to describe the behavior of a pair of devices, it can refer more generally to any number of connected devices that take turns transmitting information. For example, in conventional Ethernet networks, any device can transmit, but only one may do so at a time. For this reason, regular (unswitched) Ethernet networks are often said to be half-duplex, even though it may seem strange to describe a LAN that way.

> 虽然这一术语常用于描述一对设备之间的通信行为，但它可以更广泛地指任意数量互联设备轮流发送信息的情形。例如，在传统以太网中，任何设备都可以发送数据，但同一时刻只允许一台设备发送。正因如此，常规的（非交换式）以太网常被称为半双工网络，尽管用这个词来形容整个局域网听起来可能有些奇怪。

### Full-Duplex Operation / 全双工模式

In full-duplex operation, a connection between two devices is capable of sending data in both directions simultaneously. Full-duplex channels can be constructed either as a pair of simplex links (as described earlier) or by using one channel that’s designed to permit bidirectional simultaneous transmissions. A full-duplex link can connect only two devices, so many such links are required if multiple devices are to be connected together.

> 在全双工模式（full-duplex operation）下，两台设备之间的连接能够同时在两个方向上发送数据。全双工信道既可以由一对单工链路组合而成（如前所述），也可以使用一条专门设计用于支持双向同时传输的单一信道来构建。一条全双工链路只能连接两台设备，因此如果要将多台设备互连起来，就需要多条这样的链路。

> **[Note / 说明]**
>
> The term full-duplex is somewhat redundant; duplex would suffice, but everyone still says full-duplex (likely, to differentiate this mode from half-duplex).
>
> “全双工（full-duplex）”一词其实略显冗余，只说“双工（duplex）”本就足够，但大家依然习惯说“全双工”（大概是为了将其与“半双工”区分开来）。

Of these three options, full-duplex is obviously the one that yields the highest performance. Full-duplex operation doubles the theoretical bandwidth of the connection. If a link normally runs at 1 Mbps but can work in full-duplex mode, it really has 2 Mbps of bandwidth (1 Mbps in each direction). Remember the key word theoretical, however—you do not really get double the performance in real life, because communications usually do not involve sending a lot of data in both directions at once. However, you certainly get better throughput than you do in a half-duplex mode.

> 在这三种模式中，全双工显然能够带来最高的性能。全双工模式将连接的理论带宽翻了一番：如果一条链路通常以 1 Mbps 运行，但支持全双工模式，那么它实际上拥有 2 Mbps 的总带宽（每个方向各 1 Mbps）。不过，请记住这里的关键词是“理论”——在现实生活中你并不会真正获得翻倍的性能，因为日常通信通常不会在两个方向上同时发送大量数据。但即便如此，全双工的吞吐量无疑还是优于半双工模式。

In some cases, the mode of operation is a function of the technology and cannot be changed. In others, however, full-duplex mode is a matter of the correct hardware settings, and also whether the software supports full-duplex operation. Thus, getting higher performance in this area is sometimes simply a matter of ensuring proper configuration.

> 在某些情况下，工作模式由技术本身决定，无法更改。但在另一些情况下，能否启用全双工模式取决于硬件设置是否正确，以及软件是否支持全双工运行。因此，在这一方面获得更高的性能，有时仅仅是确保配置正确的问题。

Full-duplex operation has been pretty much taken for granted in communications for years. The more interesting development has been the rise in the significance of full-duplex operation for local area networking. Traditionally, LANs have always used half-duplex operation on a shared access medium. As the use of switches has increased, thereby allowing dedicated bandwidth to each computer, full-duplex operation has become very popular. Full-duplex operation in Ethernet not only allows the simultaneous transmission of data in both directions, but also eliminates contention for the formerly shared access medium—thus, no more collisions. The combination of these two effects improves performance, sometimes substantially.

> 多年来，全双工模式在广域通信领域几乎已被视为理所当然。更引人注目的发展，是全双工模式在局域网中的重要性日益凸显。传统上，局域网一直是在共享访问介质上采用半双工模式运行。随着交换机的普及，每台计算机得以拥有独占带宽，全双工模式随之大行其道。以太网中的全双工模式不仅允许双向同时传输数据，还彻底消除了对原先共享访问介质的争用——从而不再发生冲突（collision）。这两种效应叠加在一起，显著提升了网络性能，有时提升幅度相当可观。

> **[Key Concept / 核心概念]**
>
> There are three basic operating modes that describe how data is sent between connected devices on a network. In a simplex operation, data can flow in only one direction between two devices. Half-duplex networks allow any device to transmit, but only one may do so at a time. Full-duplex operation means two attached devices can each transmit and receive simultaneously. The latter offers the greatest potential performance, because forcing one device to wait for another before sending data does not decrease throughput.
>
> 有三种基本工作模式用于描述网络中互联设备之间的数据发送方式。在单工模式下，数据只能在两台设备之间沿单一方向流动；半双工网络允许任何设备发送数据，但同一时刻只能有一台发送；全双工模式意味着相连的两台设备可以各自同时进行发送和接收。全双工提供了最大的性能潜力，因为它不会因迫使一台设备等待另一台设备发送完毕而降低吞吐量。

## Quality of Service (QoS) / 服务质量（QoS）

In my discussion of common network performance measurements earlier in this chapter, I mentioned that there are many different aspects to network performance. I also introduced the concept of latency, which measures how long it takes for data to travel across a network. Latency is one important part of a larger issue in networking that is sometimes called quality of service or QoS.

> 在本章前文讨论常见网络性能度量指标时，我曾提到网络性能包含许多不同维度，同时也引入了延迟的概念，它衡量数据穿越网络所需的时间。延迟正是网络领域一个更宏大议题的重要组成部分，这一议题通常被称为服务质量（Quality of Service，简称 QoS）。

The inherent nature of most networking technologies is that they are more concerned with pumping data from one place to another as fast as possible than they are with how the data is sent. For example, the Internet is designed on top of the Internet Protocol (IP), a packet-switching technology (described in Chapter 1) that is designed to get packets from point A to point B in the most effective way, without requiring the user to have any knowledge about what route will be taken. In fact, some packets in the same data stream may be sent along different routes. Packets may be stored for a while before being forwarded to their destination, or even dropped and retransmitted.

> 大多数网络技术的固有特性是，它们更关心如何尽可能快地将数据从一处输送到另一处，而不太关心数据是以何种方式送达的。例如，互联网构建在网际协议（IP）之上，IP 是一种分组交换技术（第 1 章已作介绍），旨在以最高效的方式将数据包从 A 点送到 B 点，而无需用户了解数据包具体走哪条路由。事实上，同一数据流中的某些数据包可能会沿着不同的路由传输；数据包在转发至目的地之前可能会被暂存一段时间，甚至可能被丢弃后再重传。

For most applications, such as simple file or message transfers, this is perfectly fine. However, there are applications for which this sort of service represents low quality. In these cases, the nature of how the data is delivered is more important than merely how fast it is, and there is a need for technologies or protocols that offer QoS. This general term can encompass a number of related features such as the following:

> 对于大多数应用程序（例如简单的文件传输或消息收发）而言，这种机制完全没有问题。然而，对于某些应用程序来说，这种服务恰恰意味着低质量。在这些场景下，数据交付的方式特性比单纯的速度快慢更为重要，因此就需要能够提供 QoS 的技术或协议。这一通用术语可以涵盖多项相关特性，例如：

**Bandwidth Reservation** The ability to reserve a portion of bandwidth in a network or interface for a period of time so that two devices can count on having that bandwidth for a particular operation. This is used for multimedia applications for which data must be streamed in real time, and packet rerouting and retransmission would result in problems. This is also called resource reservation.

> **带宽预留（Bandwidth Reservation）** 在一段时间内为网络或接口预留一部分带宽的能力，使两台设备在进行特定操作时可以确信拥有这部分带宽。它用于需要实时流式传输数据的多媒体应用，在这类应用中，数据包改道或重传都会引发问题。带宽预留也称为资源预留（resource reservation）。

**Latency Management** A feature that limits the latency between two devices in any data transfer to a known value.

> **延迟管理（Latency Management）** 将任意数据传输过程中两台设备之间的延迟限制在已知范围内的特性。

**Traffic Prioritization** In conventional networks, all packets are created equal. A useful QoS feature is the ability to handle packets so that more important connections receive priority over less important ones.

> **流量优先级划分（Traffic Prioritization）** 在传统网络中，所有数据包生而平等。一项非常实用的 QoS 特性是能够区分处理数据包，使更重要的连接相比次要连接获得更高的传输优先级。

**Traffic Shaping** This refers to the use of buffers and limits, both of which restrict traffic across a connection to a value below a predetermined maximum.

> **流量整形（Traffic Shaping）** 指利用缓冲区和速率限制机制，将通过某条连接的流量约束在预设的最大值以下。

**Network Congestion Avoidance** This QoS feature refers to monitoring particular connections in a network and rerouting data when a particular part of the network is becoming congested.

> **网络拥塞避免（Network Congestion Avoidance）** 这项 QoS 特性指的是监测网络中的特定连接，并在网络某一区域即将发生拥塞时将数据重新路由。

So, in essence, QoS in the networking context is analogous to QoS in the real world. It is the difference between getting take-out and sit-down service at a nice French restaurant—both cure the hunger pangs, but they meet very different needs. Some applications, especially multimedia applications such as voice, music, and video, are time dependent and require a constant flow of information more than raw bandwidth.

> 因此，从本质上讲，网络语境中的 QoS 与现实世界中的服务质量并无二致。它就像买一份外带快餐与在高档法式餐厅享用堂食服务之间的区别——两者都能填饱肚子，但满足的是截然不同的需求。某些应用程序，尤其是语音、音乐和视频等多媒体应用，具有很强的时间敏感性，它们对稳定持续的信息流的需求远胜于对原始带宽的追求。

> **[Key Concept / 核心概念]**
>
> The generic term quality of service (QoS) describes the characteristics of how data is transmitted between devices, rather than how quickly it is sent. QoS features seek to provide more predictable streams of data rather than faster ones. Examples of such features include bandwidth reservation, latency minimums, traffic prioritization and shaping, and congestion limitation. QoS is more important for specialty applications, such as multimedia, than for routine applications, such as those that transfer files or messages.
>
> 通用术语服务质量（QoS）描述的是设备之间数据传输的方式特性，而非传输的快慢。QoS 特性致力于提供更具可预测性的数据流，而非仅仅追求更快的速度。此类特性包括带宽预留、延迟下限控制、流量优先级划分与整形以及拥塞限制等。与文件或消息传输等常规应用相比，QoS 对于多媒体等特殊应用更为重要。

To support QoS requirements, many newer technologies have been developed or enhanced to add QoS features to them. This includes the ability to support isochronous transmissions that can reserve a specific amount of bandwidth over time to support applications that must send data in real time. One technology that has received a lot of attention for its QoS features is Asynchronous Transfer Mode (ATM). ATM is designed to support traffic-management features that are not generally available on networks that haven’t been optimized to provide QoS features (such as Ethernet).

> 为了满足 QoS 需求，业界开发了许多新技术，或对现有技术进行了增强以加入 QoS 特性。其中包括支持等时传输（isochronous transmission）的能力，即在一段时间内预留特定数量的带宽，以支撑必须实时发送数据的应用。在众多技术中，因 QoS 特性而备受关注的一项技术是异步传输模式（Asynchronous Transfer Mode，ATM）。ATM 专为支持流量管理特性而设计，而这些特性在未针对 QoS 进行优化的网络（如以太网）上通常是不可用的。

QoS has become a big buzzword lately. By itself, this term conveys about as much useful information about what the technology offers as being told that it is high performance. You have to dig past the marketing-speak and find out exactly what QoS features are being offered.

> 近来，QoS 已然成为一个热门流行词。单凭这个词本身，它向你传达的有效信息量和别人告诉你某项技术“性能很高”差不多。你必须穿透营销辞令，弄清楚它究竟提供了哪些具体的 QoS 特性。

# Chapter 3: Network Standards and Standards Organizations / 第 3 章 网络标准与标准化组织

You can’t study networking and its related technologies without very quickly encountering a whole host of standards that are related to the subject, as well as the organizations that create these standards. Network standards facilitate the interoperability of network technologies and are extremely important. It may be an exaggeration to say that networking would not exist without standards, but it isn’t an exaggeration to say that networking as we know it would not exist without them. Networks are literally everywhere, and every hardware device or protocol is governed by at least one standard and usually many.

> 学习网络及其相关技术时，你很快就会接触到大量与该领域相关的标准，以及制定这些标准的组织。网络标准促进了网络技术之间的互操作性，其重要性不言而喻。说没有标准就没有网络或许有些言过其实，但说没有标准就不会有我们今天所熟知的网络，则毫不夸张。网络确实无处不在，而且每一台硬件设备或每一种协议都至少受一项标准（通常是多项标准）的规范。

In this chapter, I briefly examine the often overlooked subject of network standards and standards organizations. I begin with a background discussion of why standards are important, highlighting the differences between proprietary, de facto, and open standards. I give an overview of networking standards in general terms and then describe the most important international standards organizations and industry groups related to networking. I then describe the structure of the organizations responsible for Internet standards, including the registration authorities and registries that manage resources such as addresses, domain names, and protocol values. I conclude with a discussion of the Request for Comment (RFC) process used for creating Internet standards.

> 在本章中，我将简要探讨网络标准与标准化组织这一常被忽视的主题。我首先从背景入手，讨论标准为何如此重要，重点阐述专有标准、事实标准和开放标准之间的区别。随后，我将从宏观角度概述网络标准，并介绍与网络相关的最重要的国际标准化组织和行业组织。接着，我将描述负责制定互联网标准的组织架构，包括管理地址、域名和协议值等资源的注册管理机构与注册库。最后，我将讨论用于制定互联网标准的征求意见稿（RFC）流程。

## Proprietary, Open, and De Facto Standards / 专有标准、开放标准与事实标准

Why are standards important? An old saw in the computer world says, “The beauty of standards is that there are so many to choose from.” This little joke reflects the frustration that technicians often feel at the thousands of standards that are found in the industry. Aside from differing in terms of content—what technologies and protocols they describe—standards also often differ in terms of their type and how they came about. In fact, part of the reason why there are sometimes so many to choose from in a particular area is because of how they come about.

> 为什么标准如此重要？计算机界流传着一句老话：“标准的美妙之处在于，可供选择的标准实在太多了。”这个小笑话反映了技术人员面对行业中数以千计的标准时常有的无奈。除了在内容上——即所描述的技术和协议——各不相同之外，标准在类型和产生方式上也往往存在差异。事实上，某个特定领域之所以有时会出现众多可供选择的标准，部分原因正是它们各自不同的产生方式。

### Proprietary Standards / 专有标准

In the early days of computing, many people didn’t quite understand just how important universal standards were. Most companies were run by skilled inventors, who came up with great ideas for new technologies, but who weren’t particularly interested in sharing them. It wasn’t considered a smart business move to share information about new inventions with other companies—the competition! Oh sure, companies believed that standards were important, but they thought it was even more important that they be the ones to control those standards.

> 在计算机发展的早期，许多人并没有真正理解通用标准的重要性。大多数公司都由技艺精湛的发明家掌舵，他们为新技术提出了绝妙的构想，但对分享这些构想并无太大兴趣。将新发明的信息分享给其他公司——也就是竞争对手——在当时并不被视为明智的商业之举！当然，各家公司都认可标准的重要性，但他们认为更重要的是由自己来掌控这些标准。

For example, imagine that it’s 1985, and I have just come up with a great networking technology, which I have incorporated into a fancy new local area networking (LAN) product called SooperDooperNet. SooperDooperNet is my product. I have patents on the technology, I control its design and manufacture, and I sure as heck don’t tell anyone else how it works, because if I did, someone would copy me. I could sell interface cards, cables, and accessories for SooperDooperNet, and companies that wanted to use it could install the cards in all of their PCs and be assured that those computers would be able to talk to each other. This solves the interoperability problem for this company by creating a “SooperDooperNet standard.” This would be an example of a proprietary standard—it’s owned by one company or person.

> 举个例子，设想现在是 1985 年，我刚刚构思出一项出色的网络技术，并将其融入了一款名为 SooperDooperNet 的炫酷新型局域网（LAN）产品中。SooperDooperNet 是我的产品。我拥有这项技术的专利，掌控着它的设计和制造，而且我绝不会告诉别人它的工作原理，因为一旦泄露，别人就会抄袭我。我可以销售 SooperDooperNet 的网卡、线缆和配件；想要使用它的企业可以在其所有 PC 中安装这种网卡，并确信这些计算机能够相互通信。通过创立一个“SooperDooperNet 标准”，这家企业内部的互操作性问题得到了解决。这就是专有标准的一个例子——它归某一家公司或个人所有。

The problem with proprietary standards is that other companies are excluded from the standard development process, and therefore have little incentive to cooperate with the standard owner. In fact, just the opposite: They have a strong motivation to develop a competing proprietary standard, even if it doesn’t improve on the existing one.

> 专有标准的问题在于，其他公司被排除在标准制定过程之外，因此几乎没有动力与标准所有者合作。事实恰恰相反：它们有强烈的动机去开发一种相互竞争的专有标准，即便这种新标准在技术上并未超越现有标准。

So when my competition sees what I am doing, he is not going to also create network interface cards that can work with SooperDooperNet, which would require paying me a royalty. Instead, he is going to develop a new line of networking hardware called MegaAwesomeNet, which is very similar to SooperDooperNet in operation but uses different connectors, cable, and logic. He, too, will try to sell bunches of cards and cables to my customers.

> 因此，当我的竞争对手看到我的做法时，他不会也去生产能与 SooperDooperNet 兼容的网卡，因为那样做需要向我支付专利许可费。相反，他会开发一条名为 MegaAwesomeNet 的全新网络硬件产品线，其运行方式与 SooperDooperNet 非常相似，但使用不同的连接器、线缆和逻辑电路。他同样会试图向我的客户推销大批网卡和线缆。

The problem here is that the market ends up with different companies using different products that don’t work together. If you install SooperDooperNet, you have to come to me for any upgrades or changes—you have no choice. Worse, what happens if Acme Manufacturing, which has 50 PCs running SooperDooperNet, merges with Emca Manufacturing, which has 40 PCs running MegaAwesomeNet? The IT people have a problem. Sure, there would be ways to solve it, but wouldn’t everyone be better off avoiding these difficulties in the first place? And how could you create something like the Internet if everyone’s networks use different “standards”?

> 由此带来的问题是，市场上最终充斥着不同公司使用的、彼此无法协同工作的各类产品。如果你安装了 SooperDooperNet，任何升级或变更都只能找我——你别无选择。更糟糕的是，如果拥有 50 台运行 SooperDooperNet 的 PC 的 Acme 制造公司与拥有 40 台运行 MegaAwesomeNet 的 PC 的 Emca 制造公司合并，会发生什么？IT 人员将面临棘手的难题。诚然，总有办法解决这个问题，但如果从一开始就能避免这些麻烦，难道不是对所有人都更有利吗？而且，如果每个人的网络都采用不同的“标准”，又怎能构建出像互联网这样的庞大网络呢？

### Open Standards / 开放标准

Eventually, companies learned that they would be better off with standards that everyone agreed on. This is particularly true of networking, where devices need to talk to each other. If many companies get together and agree to cooperate, they can create an open standard instead of a bunch of proprietary ones. The name is rather self-explanatory; rather than being the closely guarded secret of one organization, an open standard is available to anyone who is interested in using it.

> 最终，各家公司认识到，采用大家共同认可的标准对自己更有利。这一点在设备需要相互通信的网络领域尤为突出。如果许多公司聚在一起并同意合作，它们就能制定出一项开放标准，而不是一堆各自为政的专有标准。顾名思义，开放标准并非某个组织严密守护的机密，而是向任何有兴趣使用它的人开放。

One key to the success of an open standard is a steering organization to promote it. Usually, a neutral, nonprofit trade association or working group is established to develop the standard, and the various for-profit hardware and software companies join this group and support it financially. These groups also work with standards approval bodies like the International Telecommunication Union (ITU) and International Organization for Standardization (ISO) to gain acceptance for their standards. These and other standards organizations are described in the “International Networking Standards Organizations” section later in this chapter.

> 开放标准取得成功的关键之一，在于有一个负责推动它的指导组织。通常会成立一个中立、非营利性的行业协会或工作组来制定标准，而各大营利性的硬件和软件公司则加入该组织并提供资金支持。这些组织还会与国际电信联盟（ITU）和国际标准化组织（ISO）等标准审批机构合作，以使其标准获得认可。本章后面的“国际网络标准化组织”一节将详细介绍这些及其他标准化组织。

Of course, the companies aren’t doing this just to be nice to their customers. In creating open standards, they split the market-share pie among them, but they make the pie grow much larger by attracting more customers. Customers like open standards more than proprietary ones, because those standards give them more choices and increase their ability to interact with other companies, troubleshoot problems, hire skilled workers, and expand in the future. As for the companies, they still compete with their specific offerings, so it’s not like they all end up making the same products. For all of these reasons, open standards are now far more common than proprietary ones.

> 当然，各家公司这么做并非单纯出于对客户的善意。在制定开放标准的过程中，它们虽然需要共同瓜分市场份额这块蛋糕，但同时也通过吸引更多客户把蛋糕做得更大。与专有标准相比，客户更青睐开放标准，因为开放标准赋予了他们更多选择，并增强了他们与其他公司互联互通、排查故障、招聘专业人才以及未来扩展的能力。至于各家厂商，它们仍然会在具体产品上展开竞争，并不会最终都生产出千篇一律的产品。基于以上种种原因，如今开放标准远比专有标准更为普遍。

However, the process involved in creating these standards is often a difficult one. In some cases, the standards organization will draft the standard from the ground up, but in others, it may select one technology as the basis for the standard from several that are submitted in what is commonly called a “technology bake-off.” Thus, many different companies may come to the table with different approaches, each of them vying for selection as the standard for use by the group. Politics can cause groups to get bogged down for years fighting over various options, or even to split into multiple groups. Good examples are what occurred in the conflict between supporters of 100VG-AnyLAN and Fast Ethernet, and the problems with standards politics that have plagued the world of powerline networking.

> 然而，制定这些标准的过程往往困难重重。在某些情况下，标准化组织会从零开始起草标准；而在另一些情况下，它可能会在一场俗称“技术比拼（technology bake-off）”的评选中，从各方提交的多种技术方案里挑选一种作为标准的基础。因此，许多不同的公司可能会带着各自的方案坐到谈判桌前，竞相争取让自己的技术入选为该组织的标准。利益博弈可能会导致组织在各种方案的争执中陷入长达数年的僵局，甚至分裂成多个派系。100VG-AnyLAN 与快速以太网支持者之间的冲突，以及困扰电力线网络领域的标准政治问题，都是很好的例子。

Furthermore, there are still some companies that believe strongly in proprietary standards, because they really want to control and direct the market. One of the most famous (infamous) in this regard is Sony, a company that makes excellent hardware but frequently refuses to accept established standards. For this reason, some people avoid Sony’s products, even though they are good, because they want to stick to industry standards.

> 此外，仍有一些公司坚信专有标准的价值，因为它们非常渴望控制和主导市场。在这方面最著名（也可谓臭名昭著）的莫过于索尼（Sony）——这家公司制造的硬件非常出色，却屡屡拒绝接受既定的行业标准。正因如此，尽管索尼的产品品质优良，仍有一些人对其敬而远之，因为他们希望坚持使用行业标准。

### De Facto Standards / 事实标准

This brings me to the third type of standard that is often seen in the computer world: the de facto standard. “De facto” is Latin for “in fact.” A de facto standard is one that is used as a universal standard just because, over time, it has been widely used, and not because the standard was developed and approved by a standards committee.

> 这就引出了计算机界常见的第三种标准类型：事实标准（de facto standard）。“De facto”在拉丁语中意为“事实上”。事实标准之所以被用作通用标准，仅仅是因为随着时间的推移它得到了广泛使用，而并非因为它是由某个标准委员会制定和批准的。

A good example of a de facto standard is the AT command set used by modems. Virtually all modems use it, but this acceptance didn’t result from an industry group agreeing to adopt and deploy it. Rather, it was developed unilaterally by Hayes, the pioneering modem company, and then adopted by virtually every other modem maker until it became a standard.

> 调制解调器所使用的 AT 命令集便是事实标准的一个绝佳例子。几乎所有调制解调器都使用该命令集，但这种广泛接受并非源于某个行业组织的一致采纳和推广。相反，它是由调制解调器先驱企业 Hayes 单方面开发的，随后几乎所有其他调制解调器制造商都纷纷效仿，最终使其成为了一项标准。

One reason why proprietary standards are still sometimes seen is that some companies want to produce a standard that will become so universally used that it becomes the de facto standard, thus giving them a leadership position in that market. Again, in my estimation, Sony falls into this category—the developers often want to do things their way and create proprietary standards that they try to promote using their powerful market presence.

> 专有标准至今仍时有出现的一个原因在于，一些公司希望推出一种能够被普遍采用、进而成为事实标准的规范，从而为自己在相应市场中赢得领导地位。在我看来，索尼再次属于这一类——其开发者往往希望按自己的方式行事，制定专有标准，并试图凭借其强大的市场影响力加以推广。

Sometimes this succeeds, but often it does not, resulting in a fragmented market of incompatible products. An excellent example is when Sony created a new format for a digital camera’s flash memory (the Memory Stick) rather than using the CompactFlash format used by other camera manufacturers. The end result was that not everyone used memory sticks as Sony had hoped, and there were now two incompatible standards that increased confusion and yielded no real benefit to the customer.

> 这种做法有时会成功，但往往以失败告终，导致市场分裂为互不兼容的产品阵营。一个绝佳的例子是，索尼为数码相机的闪存创造了一种新格式——记忆棒（Memory Stick），而没有采用其他相机制造商使用的 CompactFlash 格式。最终结果是，并没有像索尼期望的那样所有人都改用记忆棒，市场上反而出现了两种互不兼容的标准，徒增了困惑，并未给客户带来任何实际好处。

> **[Key Concept / 核心概念]**
>
> Networking standards can be classified as proprietary, open, or de facto. Proprietary standards are owned by one particular organization. If that organization has sufficient market clout and the industry lacks alternatives to its standard, it may be adopted by the whole industry, becoming a de facto standard. Usually, however, differing proprietary standards compete with each other, resulting in a fragmented market. In contrast, open standards are not owned by anyone—they are created by neutral organizations to ensure that compatible products can be designed and developed by many different companies. This makes life easier for the customer and also promotes the market as a whole.
>
> 网络标准可分为专有标准、开放标准和事实标准。专有标准归某一个特定组织所有。如果该组织具有足够的市场影响力，且行业内缺乏替代方案，该标准就可能被整个行业采纳，成为事实标准。然而在通常情况下，不同的专有标准会相互竞争，导致市场分裂。与之相反，开放标准不归任何一方所有——它们由中立组织制定，以确保众多不同的公司能够设计和开发相互兼容的产品。这不仅为客户带来了便利，也促进了整个市场的发展。

## Networking Standards / 网络标准

All networking technologies have standards associated with them. These are usually highly technical documents, and they often presume that the reader has a fair bit of knowledge about networking. If you aren’t an expert, you will probably have some difficulty understanding networking standards.

> 所有网络技术都有与之相关的标准。这些标准通常是高度技术化的文档，往往假定读者已经具备相当扎实的网络知识。如果你不是专业人士，理解网络标准可能会有一定难度。

In fact, many technologies have quite a number of standards associated with them. A networking technology may have more than one standard for any or all of the following reasons:

> 事实上，许多技术都关联着相当数量的标准。一项网络技术之所以可能拥有多项标准，可能是出于以下任意一项或多项原因：

- The original standard has been revised or updated.
- The technology is sufficiently complex that it needs to be described in more than one document.
- The technology borrows from or builds on documents used in related technologies.
- More than one organization has been involved in developing the technology.

> - 原始标准经过了修订或更新。
> - 该技术足够复杂，需要用多份文档加以描述。
> - 该技术借鉴或建立在相关技术所使用的文档基础之上。
> - 有不止一个组织参与了该技术的开发。

Standards documents created in the United States are usually developed in English, but are also routinely translated into other languages. European standards are often published simultaneously in English, French, German, and perhaps other languages as well.

> 在美国制定的标准文档通常以英语撰写，但也常被翻译成其他语言。欧洲标准则经常以英语、法语、德语甚至其他语言同步发布。

Today, virtually all networking standards are open standards, administered by a standards organization or industry group. As I explained in the previous section, open standards are more popular than proprietary ones in the computer industry, and that’s especially true when it comes to networking. In fact, the few technologies for which there is no universally accepted open standard have been losing ground to those with open standards, particularly in the areas of wireless LANs and home networking. This pretty much proves how important an open process really is.

> 如今，几乎所有的网络标准都是由标准化组织或行业组织管理的开放标准。正如我在上一节所解释的，开放标准在计算机行业中比专有标准更受欢迎，在网络领域更是如此。事实上，少数缺乏公认开放标准的技术一直在败给拥有开放标准的技术，在无线局域网和家庭网络领域尤其明显。这充分证明了开放流程究竟有多重要。

> **[Note / 注意]**
>
> You’ll find discussions of various standards throughout this book. These can usually be found in an overview chapter introducing each technology type, though the discussions of more complex protocols include a section discussing relevant standards.
>
> 本书各处都会涉及对各种标准的讨论。这些内容通常出现在介绍各类技术的概述章节中，不过在探讨较为复杂的协议时，也会设有专门的小节来讨论相关标准。

## International Networking Standards Organizations / 国际网络标准化组织

The rise of open standards has been a great boon to customers of computer and networking products, as well as to the manufacturers that sell to them. In order to facilitate the development of open standards, however, we need organizations that will coordinate the creation and publishing of these documents. Generally, these are nonprofit organizations that specifically take a neutral stance regarding technologies and work for the betterment of the industry as a whole.

> 开放标准的兴起对于计算机和网络产品的客户以及向他们销售产品的制造商而言，都是一大福音。然而，为了促进开放标准的制定，我们需要能够协调这些文档的起草与发布的组织。一般来说，这些都是非营利性组织，它们在技术上明确保持中立立场，致力于推动整个行业的进步。

Here is a selective list of some of the standards organizations that you are likely to encounter when reading about networking and the Internet:

> 以下精选列出了一些你在阅读网络与互联网相关资料时可能会遇到的标准化组织：

**International Organization for Standardization (ISO)** Probably the biggest standards organization in the world, the ISO is really a federation of standards organizations from dozens of nations. In the networking world, the ISO is best known for its OSI Reference Model, which is discussed in Part I-2 of this book.

> **国际标准化组织（ISO）** ISO 很可能是世界上最大的标准化组织，它实际上是由数十个国家的标准化组织组成的联合体。在网络领域，ISO 最著名的是其 OSI 参考模型，本书第 I-2 部分对此有详细讨论。

> **[Note / 注意]**
>
> The shortened name of the International Organization for Standardization is indeed ISO, not IOS, as you might imagine. In fact, it is not an acronym at all. Since the full name of the body differs from one language the next, any acronym for that name would differ as well. Instead, the organization chose the name ISO from the Greek word isos, meaning equal. Many people, especially in the United States, think ISO is short for International Standards Organization, but this is incorrect.
>
> 国际标准化组织（International Organization for Standardization）的简称确实是 ISO，而不是你可能以为的 IOS。事实上，它根本不是一个首字母缩略词。由于该机构的全称在不同语言中各不相同，其首字母缩略词也会随之不同。因此，该组织从希腊语词汇 isos（意为“相等”）中选取了 ISO 作为名称。许多人（尤其是在美国）误以为 ISO 是 International Standards Organization 的缩写，但这种说法并不正确。

**American National Standards Institute (ANSI)** ANSI is the main organization responsible for coordinating and publishing computer and information technology standards in the United States. Although many people think that this organization develops and maintains standards, it does neither. Instead, it oversees and accredits the organizations that actually create the standards, qualifying them as Standards Developing Organizations or SDOs. ANSI also publishes the standards documents created by the SDOs and serves as the United States’ representative to the ISO.

> **美国国家标准学会（ANSI）** ANSI 是负责协调和发布美国计算机与信息技术标准的主要组织。尽管许多人认为该组织负责制定和维护标准，但实际上它这两项工作都不直接从事。相反，它负责监督和认可那些真正制定标准的组织，授予其标准制定组织（SDO）的资格。ANSI 还负责发布 SDO 制定的标准文档，并作为美国代表参与 ISO。

**Information Technology Industry Council (ITIC)** ITIC is a group of several dozen companies in the information technology (computer) industry. ITIC is the SDO approved by ANSI to develop and process standards related to many computer-related topics. It was formerly known as the Computer and Business Equipment Manufacturers Association (CBEMA).

> **信息技术产业委员会（ITIC）** ITIC 是由信息技术（计算机）行业的数十家公司组成的组织。ITIC 是经 ANSI 批准的 SDO，负责制定和处理与众多计算机相关主题有关的标准。它此前曾被称为计算机与商业设备制造商协会（CBEMA）。

**National Committee for Information Technology (NCITS)** NCITS is a committee established by the ITIC to develop and maintain standards related to the information-technology world. NCITS was formerly known by the name Accredited Standards Committee X3, Information Technology, or more commonly, just X3. It maintains several subcommittees that develop and maintain standards for various technical subjects.

> **国家信息技术标准委员会（NCITS）** NCITS 是由 ITIC 设立的委员会，负责制定和维护与信息技术领域相关的标准。NCITS 此前曾被称为信息技术认可标准委员会 X3（Accredited Standards Committee X3, Information Technology），或更常见地简称为 X3。它下设多个分委员会，负责为各种技术主题制定和维护标准。

**Institute of Electrical and Electronics Engineers (IEEE)** The IEEE (pronounced “eye-triple-ee”) is a well-known professional organization for those in the electrical or electronics fields, including computers and networking. IEEE’s main claim to fame in the networking industry is the IEEE 802 Project, which encompasses many popular networking technologies, including Ethernet.

> **电气和电子工程师协会（IEEE）** IEEE（读作“eye-triple-ee”）是电气和电子领域（包括计算机与网络）从业者熟知的专业组织。IEEE 在网络行业最著名的成就是 IEEE 802 项目，该项目涵盖了包括以太网在内的众多流行网络技术。

**Electronic Industries Alliance (EIA)** The EIA is an international industry association that is best known for publishing electrical wiring and transmission standards.

> **电子工业联盟（EIA）** EIA 是一个国际性行业协会，以发布电气布线与传输标准而闻名。

**Telecommunications Industry Association (TIA)** The TIA is the communications sector of the EIA, and it is responsible for developing communications standards. Since communications, wiring, and transmission are all related, and since the TIA and EIA organizations are also related, standards produced by the EIA or TIA are often labeled with the combined prefixes EIA/TIA or TIA/EIA.

> **电信工业协会（TIA）** TIA 是 EIA 的通信部门，负责制定通信标准。由于通信、布线和传输彼此相关，而且 TIA 与 EIA 两个组织也互有关联，因此由 EIA 或 TIA 制定的标准通常会标以组合前缀 EIA/TIA 或 TIA/EIA。

**International Telecommunication Union—Telecommunication Standardization Sector (ITU-T)** ITU-T is another large international body that develops standards for the telecommunications industry. The ITU-T was formerly named the International Telephone and Telegraph Consultative Committee (CCITT; the abbreviation comes from the French version of the organization’s name: Comité Consultatif International Téléphonique et Télégraphique).

> **国际电信联盟电信标准化部门（ITU-T）** ITU-T 是另一个为电信行业制定标准的大型国际机构。ITU-T 的前身是国际电话电报咨询委员会（CCITT；该缩写源自该组织的法语名称：Comité Consultatif International Téléphonique et Télégraphique）。

**European Telecommunications Standards Institute (ETSI)** An organization with members from dozens of countries both within and outside Europe that is dedicated to developing telecommunications standards for the European market (and elsewhere). ETSI is known for, among other things, regulating the use of radio bandwidth in Europe and developing standards such as HiperLAN.

> **欧洲电信标准协会（ETSI）** 该组织的成员来自欧洲内外数十个国家，致力于为欧洲市场（及其他地区）制定电信标准。ETSI 的知名工作包括规范欧洲的无线电频带使用，以及制定 HiperLAN 等标准。

Many of these organizations do not actually develop the various standards. Generally, these are oversight organizations—high-level management, if you will—that work with many other smaller groups who actually develop the standards. Also, in many cases, a particular standard may be published by more than one standards organization, so it may be labeled with more than one name.

> 上述许多组织本身并不直接起草各类标准。通常来说，它们是监督机构——如果可以这样比喻的话，就是高层管理者——与众多实际负责起草标准的小型团体协同工作。此外，在很多情况下，某一项标准可能会由不止一个标准化组织共同发布，因此它可能带有多个名称编号。

> **[Note / 注意]**
>
> The set of related organizations responsible for creating Internet standards is not shown in this list because I have elected to cover them in two dedicated sections later in this chapter, on Internet standards organizations and registration authorities.
>
> 负责制定互联网标准的一系列相关组织并未列入上述清单，因为我选择在本章后面的两个专门小节中，分别介绍互联网标准化组织和注册管理机构。

> **[Key Concept / 核心概念]**
>
> There are a number of well-known international organizations that play important roles in the development of open networking standards. Some of the most important of these are ISO, ANSI, ITIC, IEEE, EIA/TIA, ITU-T, and ETSI. These are oversight organizations, responsible for overall management of the standards development process, rather than for the particulars of creating individual standards.
>
> 有许多著名的国际组织在开放网络标准的制定中发挥着重要作用，其中最重要的包括 ISO、ANSI、ITIC、IEEE、EIA/TIA、ITU-T 和 ETSI。这些机构属于监督组织，负责对标准制定过程进行总体管理，而非直接处理单项标准的具体起草细节。

## Networking Industry Groups / 网络行业组织

While most open standards are coordinated and published by a small number of large, often international, standards organizations, these are not the only groups involved in the development of standards for networking and Internet technologies. Many different networking industry groups play an important role in the standard creation process.

> 尽管大多数开放标准是由少数大型（通常是国际性的）标准化组织协调发布的，但它们并非唯一参与网络与互联网技术标准制定的团体。许多不同的网络行业组织都在标准制定过程中发挥着重要作用。

Networking industry groups differ in a few ways from standards organizations. They are typically dedicated to the promotion of a specific technology, whereas standards organizations are more generic and oversee hundreds of different ones. Industry groups are also generally smaller than standards organizations, with members drawn primarily from the field of developers and manufacturers that create products for the particular technology the group promotes.

> 网络行业组织与标准化组织在几个方面存在差异。行业组织通常专注于推广某一项特定技术，而标准化组织则更具通用性，同时监督着数百种不同的技术。行业组织的规模通常也小于标准化组织，其成员主要来自为该组织所推广的特定技术开发产品的研发商和制造商。

Perhaps most important, industry groups often actually write and maintain the standards, whereas standards organizations generally act as supervisors who ensure that the standards are clear enough to be implemented. Some industry groups, however, are concerned only with marketing and promotion activities.

> 或许最重要的是，行业组织往往实际负责编写和维护标准，而标准化组织通常扮演监督者的角色，确保标准足够清晰以便于实现。不过，也有一些行业组织只专注于市场营销与推广活动。

Obviously, these industry groups work closely together with the standards organizations. In some cases, they may even be part of the same overall organization, and all of the different groups are related in some way. For example, the IEEE 802 Project consists of a number of working groups charged with maintaining and developing specific technology standards, which the larger IEEE organization approves and publishes.

> 显然，这些行业组织与标准化组织之间合作紧密。在某些情况下，它们甚至可能隶属于同一个整体组织，而且所有这些不同的团体之间都存在某种关联。例如，IEEE 802 项目由多个工作组构成，负责维护和制定特定技术标准，再由规模更大的 IEEE 组织予以批准和发布。

One of these working groups is the 802.11 working group, which develops wireless Ethernet technology. At the same time that this group does its thing, there is an industry group called the Wireless Ethernet Compatibility Alliance (WECA). This group works to ensure the cross-vendor compatibility of 802.11b wireless networking hardware and software.

> 其中一个工作组是负责开发无线以太网技术的 802.11 工作组。在该工作组开展工作的同时，还有一个名为无线以太网兼容性联盟（WECA）的行业组织，致力于确保 802.11b 无线网络硬件和软件的跨厂商兼容性。

Other industry groups are formed specifically to develop independent standards that are not approved through a formal standardization process. Examples include groups such as HomePNA, IrDA, and HomeRF.

> 还有一些行业组织是专门为了制定独立标准而成立的，这些标准不经过正式的标准化审批流程。例如 HomePNA、IrDA 和 HomeRF 等组织便属于此类。

One of the problems with these groups is that they usually do not make their standards open to the public. This is undoubtedly due to some sort of security concern or desire to keep the inner workings of their technology secret. Unfortunately for these groups, this policy harms the ability of regular people to learn how their technologies work.

> 这些组织存在的一个问题是，它们通常不向公众公开其标准。这无疑是出于某种安全考量，或希望将技术的内部工作原理保密。但对这些组织而言不幸的是，这一政策妨碍了普通人了解其技术的工作方式。

> **[Note / 注意]**
>
> As an example of what I mean about these closed standards, I can point to my own experience in writing this and other reference works. I was almost always unable to obtain specifications from most of the private industry groups. They either refused to allow me to get the document at all or wanted to charge me a great deal of money for the privilege (well into the thousands of dollars in some cases). In doing this, these groups harm their own cause, thereby making it more difficult for those interested in their technologies to learn about them. This is another key advantage of having open standards managed by public organizations such as ANSI or the IEEE.
>
> 为了举例说明我所说的这类封闭标准，我可以谈谈自己撰写本书及其他参考著作时的亲身经历。我几乎总是无法从大多数私营行业组织那里获取技术规范。他们要么干脆拒绝让我获取文档，要么要求我支付高昂的费用（在某些情况下高达数千美元）才能获此特权。这些组织这样做反倒损害了自身的发展，使对其技术感兴趣的人更难去了解它们。这正是由 ANSI 或 IEEE 等公共组织管理开放标准的又一大关键优势。

## Internet Standards Organizations (ISOC, IAB, IESG, IETF, IRSG, and IRTF) / 互联网标准化组织（ISOC、IAB、IESG、IETF、IRSG 与 IRTF）

High-quality, widely accepted open standards become more important as the number of people that use a network grows. The largest network of all is of course the Internet, which connects millions of people on thousands of individual networks into a globe-spanning internetwork. The Internet has revolutionized not only networking and computing, but also communication, business, and even society as a whole. One of the critical factors in the success of the Internet has been its development using open standards.

> 随着网络使用人数的增长，高质量且被广泛接受的开放标准变得愈发重要。规模最大的网络自然是互联网，它将数千个独立网络上的数百万人连接成一个覆盖全球的互联网络。互联网不仅彻底变革了网络与计算领域，也深刻改变了通信、商业乃至整个社会。互联网取得成功的关键因素之一，便是它依托开放标准而发展。

Of course, nobody sat down one day and said, “Hey, let’s create the Internet!” (No, not even Al Gore.) It began as a small research network, and was developed over time concurrently with the technology set that implemented it: TCP/IP. At first, a relatively small organization was sufficient for managing the development of Internet standards and overseeing its activities, but as the Internet continued to grow, this organization became inadequate. Eventually, a more formalized structure of organizations was required in order to manage the Internet development process and other activities. This ensured the continued success and growth of the Internet and the TCP/IP technologies that powered it.

> 当然，并没有人某天坐下来就说：“嘿，咱们来创造互联网吧！”（没错，连阿尔·戈尔也不是。）它最初只是一个小型研究网络，并在随后的发展历程中与实现它的技术体系——TCP/IP——同步演进。起初，一个规模相对较小的组织就足以管理互联网标准的制定并监督其各项活动；但随着互联网不断壮大，这样的组织便显得力不从心。最终，需要建立一套更加正式的组织架构，以管理互联网的发展进程及其他相关活动。这确保了互联网以及驱动它的 TCP/IP 技术得以持续成功和发展。

Today, six organizations are responsible for the development of the Internet’s architecture, standards and policies, and related activities. They are closely related, with certain organizations responsible for overseeing others. These organizations perform many tasks and can be somewhat confusing to understand, since many have similar-sounding names and responsibilities. Therefore, I will concentrate mostly on their role in the development of Internet standards, since that is the primary interest in this discussion.

> 如今，共有六个组织负责互联网架构、标准与政策的制定及相关活动。它们彼此紧密相连，其中部分组织负责监督另一些组织。这些组织承担着繁多的任务，而且由于许多组织的名称和职责听起来颇为相似，理解起来可能有些令人困惑。因此，我将主要聚焦于它们在互联网标准制定中的作用，因为这正是本节讨论的核心所在。

Here are brief descriptions, rather simplified, of the key Internet standards organizations:

> 以下是对这些主要互联网标准化组织的简要（且相对简化的）介绍：

**Internet Society (ISOC)** A professional society responsible for general, high-level activities related to the management, development, and promotion of the Internet. ISOC has thousands of individual and organizational members that engage in activities such as research, education, public policy development, and standardization. It is responsible for providing financial and administrative support to the other organizations listed in this chapter. From the standpoint of standards development, ISOC’s key role is its responsibility for oversight of the IAB.

> **互联网协会（ISOC）** 这是一个专业协会，负责与互联网管理、发展和推广相关的宏观、高层活动。ISOC 拥有数千名个人和组织成员，从事研究、教育、公共政策制定和标准化等工作。它负责为本章列出的其他互联网组织提供资金和行政支持。从标准制定的角度来看，ISOC 的核心职责是监督 IAB。

**Internet Architecture Board (IAB)** Formerly the Internet Activities Board, the IAB is charged with the overall management of the development of Internet standards. It makes “big-picture” policy decisions related to how Internet technologies and structures should work. This ensures that various standardization efforts are coordinated and consistent with overall development of the Internet. It is responsible for publishing Internet standards (RFCs), as described in the “Internet Standards and the Request for Comment (RFC) Process” section at the end of this chapter. It advises the ISOC and oversees the IETF and IRTF; it also acts as an appeals body for complaints about the standardization activities performed by the IETF. The charter of the IAB is described in RFC 2850.

> **互联网架构委员会（IAB）** 原名互联网活动委员会（Internet Activities Board），负责互联网标准制定工作的总体管理。它就互联网技术和架构应如何运作做出“宏观层面”的政策决策，从而确保各项标准化工作相互协调，并与互联网的整体发展保持一致。它负责发布互联网标准（RFC），具体内容将在本章末尾的“互联网标准与征求意见稿（RFC）流程”一节中介绍。IAB 向 ISOC 提供咨询并监督 IETF 与 IRTF；同时，它还作为申诉机构，受理针对 IETF 标准化活动的投诉。IAB 的章程见 RFC 2850。

**Internet Engineering Task Force (IETF)** The IETF focuses on issues related to the development of current Internet and TCP/IP technologies. It is divided into a number of working groups, each of which is responsible for developing standards and technologies in a particular area, such as routing or security. Each area is managed by an area director, who serves on the IESG. The IETF is overseen directly by the IESG and in turn by the IAB; it is described in RFC 3160.

> **互联网工程任务组（IETF）** IETF 专注于与当前互联网和 TCP/IP 技术开发相关的问题。它划分为多个工作组，每个工作组负责制定路由或安全等特定领域的标准和技术。每个领域由一名领域总监（area director）管理，领域总监同时在 IESG 任职。IETF 直接受 IESG 监督，并进而受 IAB 监督；其相关介绍见 RFC 3160。

**Internet Engineering Steering Group (IESG)** The IESG is directly responsible for managing the IETF and the Internet standards development process. It consists of each of the IETF area directors, who make final decisions about the approval of proposed standards, and works to resolve any issues that may arise in the standardization process. The IESG is technically considered part of the IETF and is also described in RFC 3160.

> **互联网工程指导小组（IESG）** IESG 直接负责管理 IETF 以及互联网标准的制定流程。它由 IETF 的各位领域总监组成，负责就提议标准的批准做出最终决定，并致力于解决标准化过程中可能出现的任何问题。从技术归属上讲，IESG 被视为 IETF 的一部分，同样在 RFC 3160 中有所描述。

**Internet Research Task Force (IRTF)** Where the IETF is focused primarily on short-term development issues, the IRTF is responsible for longer-term research related to the Internet and TCP/IP technologies. It is a much smaller organization than the IETF, consisting of a set of research groups, which are analogous to the IETF’s working groups. The IRTF is overseen by the IRSG and IAB. It is described in RFC 2014.

> **互联网研究任务组（IRTF）** IETF 主要关注短期开发问题，而 IRTF 则负责与互联网及 TCP/IP 技术相关的长期研究工作。它的规模远小于 IETF，由一组类似于 IETF 工作组的研究组构成。IRTF 受 IRSG 和 IAB 监督，相关介绍见 RFC 2014。

**Internet Research Steering Group (IRSG)** The IRSG manages the IRTF in a similar way to how the IESG manages the IETF. It consists of the chairs of each of the IRTF research groups and works with the chair of the whole IRTF to make appropriate decisions on research activities. It is also discussed in RFC 2014.

> **互联网研究指导小组（IRSG）** IRSG 管理 IRTF 的方式与 IESG 管理 IETF 的方式类似。它由 IRTF 各研究组的主席组成，并与整个 IRTF 的主席协作，就各项研究活动做出适当决策。该组织同样在 RFC 2014 中有所讨论。

Figure 3-1 shows the relationship between the Internet standards associations. The ISOC oversees the IAB, which in turn directs the IETF and IRTF. The IETF develops current Internet and TCP/IP standards and is headed by the IESG, which manages IETF working groups. The IRTF is the IETF’s research counterpart, containing research groups led by the IRSG.

> 图 3-1 展示了各互联网标准化组织之间的关系。ISOC 监督 IAB，IAB 进而指导 IETF 和 IRTF。IETF 负责制定当前的互联网和 TCP/IP 标准，由管理各 IETF 工作组的 IESG 领导。IRTF 是与 IETF 对应的研究机构，包含由 IRSG 领导的各个研究组。

![Figure 3-1: Internet standards organizations / 图 3-1：互联网标准化组织](images/fig_3_1.png)

*Figure 3-1: Internet standards organizations* — The ISOC is responsible for overseeing the IAB, which in turn is responsible for the two task forces, the IETF and IRTF, which are headed by the IESG and IRSG, respectively.

> *图 3-1：互联网标准化组织* —— ISOC 负责监督 IAB，IAB 进而负责 IETF 和 IRTF 这两个任务组，它们分别由 IESG 和 IRSG 领导。

Of these organizations, the IETF is the one that you will most often hear referenced, because it is directly responsible for the development of the majority of Internet standards. Thus, whenever I mention Internet standards development efforts in this book, I’m referring to the IETF as the organization doing the work. This is, of course, a bit of an oversimplification, since all of these organizations play a role in the standards development process, as described later in this chapter, in the discussion of the RFC process.

> 在这些组织中，你最常听到提及的是 IETF，因为它直接负责制定绝大多数互联网标准。因此，每当我在本书中提到互联网标准制定工作时，所指的实际执行组织都是 IETF。当然，这在某种程度上是一种简化说法，因为正如本章后面在讨论 RFC 流程时所述，所有这些组织都在标准制定过程中发挥着各自的作用。

Many of these organizations are responsible for a great deal more than just standards development. This is especially true of the ISOC, for which standardization is just one of many activities. The IAB also performs a number of functions not strictly associated with standards development, including managing the assignment of protocol values done by the Internet Assigned Numbers Authority and acting as a liaison between the Internet standards organizations and other standards bodies.

> 这些组织中的许多机构所承担的职责远不止标准制定。ISOC 尤为如此，标准化只是其众多活动之一。IAB 也履行着多项并非严格属于标准制定的职能，包括管理由互联网号码分配机构（IANA）执行的协议值分配工作，以及在互联网标准化组织与其他标准机构之间充当联络桥梁。

> **[Key Concept / 核心概念]**
>
> A group of related organizations is responsible for the development of TCP/IP standards and Internet technologies. The Internet Society (ISOC) has overall responsibility for many Internet activities, including standards development. It oversees the Internet Architecture Board (IAB), which makes high-level decisions about Internet technology development. Most of the actual work of creating current Internet standards is performed by the Internet Engineering Task Force (IETF), which is managed by the Internet Engineering Steering Group (IESG). Longer-term research is done by the IETF’s sibling organization, the Internet Research Task Force (IRTF), which is led by the Internet Research Steering Group (IRSG).
>
> 有一组相互关联的组织负责制定 TCP/IP 标准和发展互联网技术。互联网协会（ISOC）对包括标准制定在内的众多互联网活动负有总体责任。它监督互联网架构委员会（IAB），后者负责就互联网技术发展做出高层决策。制定当前互联网标准的大部分实际工作由互联网工程任务组（IETF）完成，该机构由互联网工程指导小组（IESG）管理。更长期的研究工作则由 IETF 的姊妹组织——互联网研究任务组（IRTF）承担，该机构由互联网研究指导小组（IRSG）领导。

## Internet Registration Authorities and Registries (IANA, ICANN, APNIC, ARIN, LACNIC, and RIPE NCC) / 互联网注册管理机构与注册库（IANA、ICANN、APNIC、ARIN、LACNIC 与 RIPE NCC）

The success of the global Internet relies on the development of universally accepted standards for protocols and other technologies. Internet standards organizations such as the IETF are thus critically important. They manage the standards development process, which ensures that everyone agrees on how to create hardware and software that will work together to communicate worldwide.

> 全球互联网的成功有赖于制定被普遍接受的协议及其他技术标准。因此，像 IETF 这样的互联网标准化组织至关重要。它们管理着标准制定流程，确保各方就如何制造能够在全球范围内协同通信的硬件与软件达成一致。

While the need to standardize protocols seems obvious, there are a couple of other aspects to Internet standardization that are equally important but perhaps not quite as well understood:

> 虽然协议标准化的必要性显而易见，但互联网标准化还有另外两个同样重要、却或许不那么广为人知的方面：

**Parameter Standardization** Most protocols rely on the use of parameters that control how they function. As just two of many, many examples, the IP has a set of numbers that define different IP options, and the Address Resolution Protocol (ARP) has an Operation Code field that can take on many different values. Just as it is essential for devices to agree on what protocols to use, so they must also agree on what parameters to use for those protocols, if communication is to be successful.

> **参数标准化** 大多数协议都依赖参数来控制其运行方式。在数不胜数的例子中仅举两例：IP 拥有一组用于定义不同 IP 选项的编号，而地址解析协议（ARP）则有一个可以取多种不同值的操作码（Operation Code）字段。正如设备必须就使用何种协议达成一致一样，若要成功通信，它们也必须就这些协议所采用的参数达成一致。

**Global Resource Allocation and Identifier Uniqueness** There are a number of resources that are used on the Internet that must be allocated from a fixed set of values. Uniqueness in assignment is essential for these values. The most obvious example is that each TCP/IP host must have a unique IP address. Another important example is ensuring that only one organization uses a given Domain Name System (DNS) domain name. If two devices have the same IP address or two organizations try to use the same domain name, the results would be unpredictable, but almost certainly bad!

> **全球资源分配与标识符唯一性** 互联网上使用的许多资源必须从一组固定值中进行分配，而分配的唯一性对这些值而言至关重要。最明显的例子是每台 TCP/IP 主机都必须拥有唯一的 IP 地址。另一个重要例子是确保给定的域名系统（DNS）域名只能由一个组织使用。如果两台设备拥有相同的 IP 地址，或者两个组织试图使用同一个域名，后果虽然难以预料，但几乎肯定会是灾难性的！

In both of these cases, some sort of centralized organization is required. We need a group to take responsibility for managing parameters. It must ensure that everyone uses the same parameters, and the same protocols. We also need to coordinate the assignment of identifiers such as addresses and names. This ensures that the identifiers are created and allocated in a way that is acceptable to all. In the world of the Internet, these are sometimes called management authorities or registration authorities.

> 在上述两种情况下，都需要某种集中式组织。我们需要一个机构来负责管理参数，确保所有人使用相同的参数和相同的协议；我们还需要协调地址和名称等标识符的分配，以确保这些标识符以各方都能接受的方式创建和分配。在互联网领域，这类机构有时被称为管理机构（management authorities）或注册管理机构（registration authorities）。

### Internet Centralized Registration Authorities / 互联网集中式注册管理机构

The organization originally responsible for managing parameters and identifiers was the Internet Assigned Numbers Authority (IANA). Amazingly, while the name makes it sound like the IANA was a huge bureaucracy, it was effectively one man: Jonathan B. (Jon) Postel, one of the most important pioneers of Internet and TCP/IP technologies. Jon Postel ran IANA until his untimely death in 1998.

> 最初负责管理参数和标识符的组织是互联网号码分配机构（IANA）。令人惊奇的是，虽然这个名字听起来像是一个庞大的官僚机构，但实际上它几乎就是由一个人运作的：乔纳森·B.（乔恩）·波斯特尔（Jonathan B. (Jon) Postel），他是互联网与 TCP/IP 技术最重要的先驱之一。乔恩·波斯特尔一直掌管着 IANA，直到他在 1998 年英年早逝。

IANA was originally charged with managing which IP address blocks had been assigned to different companies and groups, and it maintained lists of periodically published Internet parameters such as UDP and TCP port numbers. It also was in charge of the registrations of DNS domain names, which were more directly handled by the Internet Network Information Center (InterNIC), a service managed by the United States government. Network Solutions, Inc. (NSI) was later granted the contract to manage the InterNIC and was eventually purchased by VeriSign.

> IANA 最初负责管理分配给不同公司和团体的 IP 地址块，并维护定期发布的互联网参数列表，例如 UDP 和 TCP 端口号。它还主管 DNS 域名的注册工作，而该项业务更直接地由美国政府管理的互联网网络信息中心（InterNIC）经办。后来，Network Solutions, Inc.（NSI）获得了管理 InterNIC 的合同，并最终被 VeriSign 收购。

As the Internet continued to grow, an effort commenced in the mid-1990s to define a new organization that would be responsible for the central registration of Internet addresses and names. This took the form of a new private, nonprofit company called the Internet Corporation for Assigned Names and Numbers (ICANN). ICANN is officially charged with all of the centralized registration tasks I have mentioned so far, including IP address assignment, DNS domain name assignment, and protocol parameters management.

> 随着互联网的持续增长，20 世纪 90 年代中期启动了一项计划，旨在设立一个新组织来负责互联网地址与名称的集中注册。该计划最终促成了一家名为互联网名称与数字地址分配机构（ICANN）的新型私营非营利性公司的成立。ICANN 正式承担了我前面提到的所有集中注册任务，包括 IP 地址分配、DNS 域名分配以及协议参数管理。

In a simpler world, this development would have meant that ICANN would have replaced IANA, which would no longer exist. Instead, ICANN kept IANA around, leaving that organization in charge of overseeing IP address registration and Internet parameters. ICANN is now in charge of IANA, so both organizations are responsible for IP addresses and parameters. This often leads to confusion, and to make things worse, it is common to see IANA and ICANN mentioned in conjunction as IANA/ICANN or ICANN/IANA.

> 如果事情简单些，这一演变本应意味着 ICANN 取代 IANA，后者不复存在。然而，ICANN 保留了 IANA，继续由其负责监督 IP 地址注册和互联网参数事务。如今 ICANN 掌管着 IANA，因此两个组织都与 IP 地址和参数有关。这常常令人感到困惑，更糟糕的是，人们经常会看到 IANA 和 ICANN 被并称为 IANA/ICANN 或 ICANN/IANA。

> **[Key Concept / 核心概念]**
>
> Internet registration authorities are centralized organizations responsible for coordinating protocol parameters and globally assigned resources such as IP addresses. The first such organization was the Internet Assigned Numbers Authority (IANA), which was initially in charge of IP address assignment, DNS domain name management, and protocol parameters. Today, the Internet Corporation for Assigned Names and Numbers (ICANN) has overall responsibility for these activities; the IANA operates under the auspices of ICANN and is still responsible for IP address assignment and parameter coordination.
>
> 互联网注册管理机构是负责协调协议参数以及 IP 地址等全球分配资源的集中式组织。首个此类机构是互联网号码分配机构（IANA），它最初负责 IP 地址分配、DNS 域名管理和协议参数事务。如今，互联网名称与数字地址分配机构（ICANN）对这些活动负有总体责任；IANA 在 ICANN 的支持与管辖下运作，目前仍负责 IP 地址分配和参数协调。

### Modern Hierarchy of Registration Authorities / 现代注册管理机构的层次结构

In the original “classful” IP addressing scheme, addresses were assigned to organizations directly by IANA in address blocks: Class A, Class B, and Class C. Today, a hierarchical, classless addressing system called Classless Inter-Domain Routing (CIDR) is used instead. Address assignment in CIDR involves the hierarchical allocation of blocks of addresses, starting with large blocks that are given to big organizations, which split them to assign to smaller groups. (Much more detail on these methods can be found in Chapters 16 through 20, which cover IP addressing.)

> 在最初的“分类（classful）”IP 编址方案中，地址由 IANA 直接按地址块（A 类、B 类和 C 类）分配给各个组织。如今，取而代之的是一种被称为无类别域间路由（CIDR）的分层、无分类编址系统。CIDR 中的地址分配采用分层方式划拨地址块：首先将大块地址分配给大型机构，再由这些机构将其拆分并分配给更小的团体。（关于这些方法的更多详细内容，请参阅讨论 IP 编址的第 16 章至第 20 章。）

IANA, as the organization in charge of all IP addresses, assigns the largest blocks of addresses to regional Internet registries (RIRs) that are responsible for further allocation activities. Each RIR manages IP addresses and other Internet number resources (such as autonomous system numbers) for a particular region. The four regional registries are as follows:

> 作为主管所有 IP 地址的机构，IANA 将最大的地址块分配给区域互联网注册管理机构（RIR），再由它们负责进一步的分配工作。每个 RIR 管理特定区域的 IP 地址及其他互联网号码资源（例如自治系统编号）。这四个区域互联网注册管理机构如下：

**Asia Pacific Network Information Centre (APNIC)** Covers the Asia/Pacific region.

> **亚太互联网络信息中心（APNIC）** 覆盖亚太地区。

**American Registry for Internet Numbers (ARIN)** Manages North America, part of the Caribbean, and subequatorial Africa.

> **美洲互联网号码注册管理机构（ARIN）** 管理北美、部分加勒比海地区以及赤道以南的非洲地区。

**Latin American and Caribbean Internet Addresses Registry (LACNIC)** Responsible for Latin America and part of the Caribbean.

> **拉丁美洲及加勒比海互联网地址注册管理机构（LACNIC）** 负责拉丁美洲及部分加勒比海地区。

**Réseaux IP Européens Network Coordination Center (RIPE NCC)** Takes care of Europe, the Middle East, Central Asia, and Africa north of the equator.

> **欧洲 IP 网络资源协调中心（RIPE NCC）** 负责欧洲、中东、中亚以及赤道以北的非洲地区。

Each registry may assign address blocks to Internet service providers (ISPs) directly or further delegate them to national Internet registries or smaller local Internet registries. (See Chapter 16, which covers IP address allocation issues, for more details.)

> 每个区域注册管理机构既可以直接将地址块分配给互联网服务提供商（ISP），也可以进一步将其委派给国家互联网注册管理机构或规模更小的本地互联网注册管理机构。（详见讨论 IP 地址分配问题的第 16 章。）

Name registration has changed over the last several years. It is no longer part of IANA’s responsibilities, and ICANN has opened up the name registration business, so it is no longer the province of a single organization such as InterNIC/NSI/VeriSign. Now, many different accredited registrars can be used for name registration in many of the popular top-level domains. This is discussed in Chapter 54, which covers DNS public registration. The complete list of documents containing Internet and TCP/IP parameters can be found on the IANA’s website at http://www.iana.org/numbers.html.

> 域名注册在过去几年中也发生了变化。它不再属于 IANA 的职责范围，而且 ICANN 已经开放了域名注册业务，因此这项业务不再由 InterNIC/NSI/VeriSign 这样的单一机构垄断。如今，用户可以通过许多不同的认证注册商，在众多热门顶级域中注册域名。讨论 DNS 公共注册的第 54 章对此有详细介绍。包含互联网和 TCP/IP 参数的完整文档列表可在 IANA 网站上查阅：http://www.iana.org/numbers.html。

## Internet Standards and the Request for Comment (RFC) Process / 互联网标准与征求意见稿（RFC）流程

The precursors of the modern Internet were diminutive networks developed and run by a small group of computer scientists and engineers. These technologists knew that developing open, widely adopted standards would be essential to the eventual growth of the Internet and the TCP/IP protocol suite. But there was no formalized standards development mechanism back then.

> 现代互联网的前身是由一小群计算机科学家和工程师开发并运行的小型网络。这些技术专家深知，制定开放且被广泛采纳的标准对于互联网和 TCP/IP 协议族的最终发展至关重要。但当时并不存在正式的标准制定机制。

Standardization was achieved largely through building consensus through discussion about new technologies and protocols. If someone had a proposal for a new protocol or technology, or an idea for a change to an existing one, that person would create a memorandum describing it and circulate it to others. Since the goal was to solicit comments on the proposal, these memos were called Requests for Comments (RFCs). Not all RFCs described formalized standards; many were just descriptive documents, clarifications, or contained miscellaneous information.

> 当时的标准化主要通过对新技术和新协议展开讨论、进而达成共识来实现。如果有人提出了关于新协议或新技术的建议，或是对现有协议的修改设想，此人就会撰写一份备忘录加以阐述，并分发给其他人传阅。由于目的是就该提议征求意见，这些备忘录被称为征求意见稿（RFC）。并非所有 RFC 都描述了正式标准；其中许多只是说明性文档、澄清材料或包含各类杂项信息。

> **[Note / 注意]**
>
> The documents defining early standards were originally called Internet Engineering Notes (IENs) before they were called RFCs.
>
> 定义早期标准的文档在被称为 RFC 之前，最初被称为互联网工程笔记（IEN）。

Today, of course, the Internet is enormous, and there is an official structure of Internet standards organizations that is responsible for creating new Internet and TCP/IP standards. Due to the many thousands of people who play an active role in developing Internet technologies, an informal system where anyone could just write an RFC would lead to chaos. Thus, Internet and TCP/IP standards are still called RFCs, but the process of creating one is much more formal and organized today.

> 当然，如今的互联网规模无比庞大，已有官方的互联网标准化组织架构负责制定新的互联网与 TCP/IP 标准。由于成千上万的人都在积极参与互联网技术的开发，若沿用任何人都可以随意撰写 RFC 的非正式体系，势必会引发混乱。因此，互联网和 TCP/IP 标准至今仍被称为 RFC，但如今制定一份 RFC 的流程已经变得正式且有序得多。

The IETF is the standards body that is most directly responsible for the creation of Internet standards. The IETF’s working groups, overseen by the IESG and the IAB, develop new protocols and technologies continuously, and these developments are formalized in RFCs.

> IETF 是最直接负责制定互联网标准的机构。在 IESG 和 IAB 的监督下，IETF 的各个工作组持续开发新的协议和技术，并将这些成果正式记录在 RFC 中。

The office of the RFC Editor handles the publishing of RFCs. For nearly 30 years, beginning in 1969, the RFC Editor was Internet pioneer Jon Postel. After his death in 1998, the function was assigned to the networking division of the USC Information Sciences Institute (ISI), where Jon Postel was once director. The function of the RFC Editor is to publish and archive RFCs, and to maintain an online repository of these documents so that they can be accessed and used by the Internet community.

> RFC 编辑办公室（RFC Editor）负责 RFC 的发布工作。从 1969 年开始的近 30 年间，RFC 编辑一直由互联网先驱乔恩·波斯特尔担任。他在 1998 年去世后，这一职能移交给了南加州大学信息科学研究所（USC ISI）的网络部门——乔恩·波斯特尔曾任该部门主任。RFC 编辑的职责是发布和归档 RFC，并维护这些文档的在线存储库，以便互联网社区访问和使用。

The open and free access to RFCs has greatly contributed to the Internet’s success. Even today, if you consider that standards bodies charge thousands of dollars for access to a single standard, the ability to log on and immediately retrieve any of the thousands of RFCs is noteworthy.

> RFC 的开放和免费获取为互联网的成功做出了巨大贡献。即便在今天，考虑到许多标准化机构仅对查阅单份标准就要收取数千美元的费用，能够上网立即获取数以千计 RFC 中的任意一份，仍然是一件非常了不起的事情。

> **[Note / 注意]**
>
> An up-to-date list of RFCs with hyperlinks to each document (except for some of the early ones) can be found at the office of the RFC Editor. Go to http://www.rfc-editor.org/rfc-index.html.
>
> 最新的 RFC 列表及各文档的超链接（部分早期文档除外）可在 RFC 编辑办公室网站查阅，网址为 http://www.rfc-editor.org/rfc-index.html。

### RFC Categories / RFC 分类

As I mentioned, not all RFCs are official Internet standards. This is important to remember. Each RFC has a category or status associated with it that indicates its disposition:

> 正如我前面所提到的，并非所有 RFC 都是官方的互联网标准，这一点务必牢记。每份 RFC 都有与之关联的类别或状态，用以表明其性质：

**Proposed Standard/Draft Standard/Standard** These documents describe technologies that are on the standards track. That means they are either already formally approved as standards, or they are likely to become standards in the future. In many cases, the document is just listed as “standards track,” rather than one of those three precise labels.

> **提议标准 / 草案标准 / 标准（Proposed Standard/Draft Standard/Standard）** 这些文档描述的是处于标准轨道（standards track）上的技术。这意味着它们要么已经正式获批成为标准，要么在未来很有可能成为标准。在许多情况下，文档仅标注为“标准轨道（standards track）”，而非上述三个精确标签之一。

**Best Current Practice** A document providing guideline information or recommendations from the IETF that is not a formal standard.

> **当前最佳实践（Best Current Practice）** 由 IETF 提供的指导性信息或建议文档，但不属于正式标准。

**Informational** A document that provides general information or commentary.

> **信息类（Informational）** 提供一般性信息或评论说明的文档。

**Experimental** A proposal for an experimental standard that is not on the standards track. In some cases, protocols or proposed changes to existing protocols that are not accepted as formal standards are changed to experimental status.

> **实验类（Experimental）** 不处于标准轨道上的实验性标准提议。在某些情况下，未被接受为正式标准的协议或对现有协议的修改提议会被转为实验状态。

**Historic** Former standards that have been made obsolete.

> **历史类（Historic）** 已被淘汰的昔日标准。

### The Internet Standardization Process / 互联网标准化流程

Before a proposal will be considered for the Internet standardization process, it must be published as an Internet Draft (ID). The IETF publishes a set of guidelines that specify how IDs must be created and submitted. Members of working groups within the IETF who are involved in specific projects write most IDs. However, because the standards process is open, any member of the public can independently submit a standard for review by creating an ID for consideration by the IETF and IESG. IDs are usually revised many times based on feedback from other working groups within the IETF.

> 一项提议在进入互联网标准化流程的考量范围之前，必须先以互联网草案（Internet Draft，ID）的形式发布。IETF 发布了一套指南，规定了 ID 必须如何撰写和提交。大多数 ID 由参与特定项目的 IETF 工作组成员编写。不过，由于标准制定过程是开放的，任何公众成员都可以独立撰写一份 ID 并提交给 IETF 和 IESG 审议。ID 通常会根据 IETF 内其他工作组的反馈进行多次修订。

If an ID has been reviewed and is considered valuable, well understood, and stable (meaning that it is not being rapidly updated with new revisions), it may become a candidate for standardization. The IESG can place the ID on the Internet standards track by changing its status to proposed standard. Documents of this status are considered mostly complete, but may still be revised based on further review, testing, and experimentation with the technology.

> 如果一份 ID 经过评审后被认为具有价值、易于理解且趋于稳定（意味着不会再频繁更新新版本），它就可能成为标准化的候选文档。IESG 可以将其状态更改为提议标准（proposed standard），从而将该 ID 纳入互联网标准轨道。处于这一状态的文档被认为已基本完整，但仍可能根据对该技术的进一步评审、测试和实验结果进行修订。

Once the specification is sufficiently mature and widely accepted, it may be elevated from proposed standard to draft standard. A key requirement for such advancement is that the technology must be demonstrated to be functional on at least two independent and interoperable implementations. This proves that the standard has been cleared and completed, and that at least two different groups have been able to implement it compatibly.

> 一旦规范足够成熟并获得广泛认可，它就可以从提议标准晋升为草案标准（draft standard）。实现这一晋升的一项关键要求是，必须证明该技术至少在两个独立且可互操作的实现中能够正常运行。这证明该标准已经理顺完善，并且至少有两个不同的团队能够兼容地实现它。

A document only reaches draft standard when the IETF community believes it is technically mature and the specification is complete. Changes are usually only made to draft standards to correct problems encountered in testing or resolve new issues that arise.

> 只有当 IETF 社区认为某份文档在技术上已经成熟且规范完整时，它才能达到草案标准阶段。对草案标准的修改通常仅限于纠正测试中遇到的问题，或解决新出现的状况。

The final station on the Internet standards track is Internet standard. This designation is applied to only very mature specifications that are popular and that have been widely implemented. A document that reaches this status often describes a technology that is or will become universally implemented, and is assigned an STD (standard) number.

> 互联网标准轨道的最后一站是互联网标准（Internet standard）。这一称号仅授予极其成熟、广受欢迎且已得到广泛实现的规范。达到这一状态的文档通常描述的是一项已经或即将被普遍实现的技术，并会被分配一个 STD（标准）编号。

The RFC development process can take months or even years, depending on how complex the technology is, how many changes are required to the documents, and whether or not the proposal is considered important or interesting. Many RFCs never make it officially to Internet standard status; draft standard status is generally considered stable enough that the technology is often just implemented by companies when that level is reached. Some RFCs never even make it to draft standard status, and the technologies they describe are still used in products.

> RFC 的制定过程可能需要数月甚至数年时间，具体取决于技术的复杂程度、文档需要修改的次数，以及该提议是否被认为重要或具有价值。许多 RFC 从未正式达到互联网标准状态；草案标准状态通常已被认为足够稳定，因此各家公司往往在标准达到这一级别时就直接加以实现。有些 RFC 甚至从未达到草案标准状态，但它们所描述的技术依然被用在了实际产品中。

Once an RFC is published, it cannot be changed. This is a specific policy decision intended to avoid the confusion that would otherwise result from the fact that there were multiple versions of the same RFC. The RFC publication process incorporates a number of steps at which RFC authors can revise their documents and check for editorial omissions and errors.

> RFC 一旦发布，便不可更改。这是一项明确的政策决定，旨在避免因同一份 RFC 存在多个版本而造成混乱。RFC 的发布流程包含多个环节，作者可以在这些环节中修订文档并检查编校遗漏与错误。

This need for a new document whenever a change is made is also why proposals are typically published with a category designation of standards track rather than proposed standard, draft standard, and Internet standard. This eliminates the need to publish a new RFC when a proposal advances down the standards track without requiring any real changes aside from a different category designation.

> 每逢修改就必须发布新文档的要求，也解释了为何提议在发布时通常标注为“标准轨道（standards track）”类别，而非分别标注为提议标准、草案标准和互联网标准。这样一来，当某项提议沿着标准轨道向前推进、且除了类别标识变更之外无需任何实质性修改时，就不必重新发布一份新的 RFC。

I’ve just outlined the process for creating and publishing an Internet standard here. The full details of the standards process can be found in RFC 2026 (where else but an RFC?).

> 以上只是我在这里对互联网标准制定与发布流程的简要概述。该标准流程的完整细节可在 RFC 2026 中查阅（除了 RFC 之外，还能在哪里找到呢？）。

> **[Key Concept / 核心概念]**
>
> Internet standards are described in a series of documents called Requests for Comments (RFCs). The RFC process describes how an Internet standard is usually created. An idea for a new technology or enhancement begins with the creation of an Internet Draft (ID). After review and feedback, if the proposal has support, it may be placed on the Internet standards track, and its status will be changed to proposed standard. As the fledgling standard matures, its status may advance to draft standard and eventually, Internet standard. However, many RFCs are implemented in products without reaching Internet standard status. There are also other RFCs that define experimental technologies or provide information without describing official Internet standards.
>
> 互联网标准由一系列被称为征求意见稿（RFC）的文档加以描述。RFC 流程说明了一项互联网标准通常是如何诞生的。关于新技术或改进方案的构想始于互联网草案（ID）的撰写。经过评审和反馈后，如果该提议获得支持，它可能会被纳入互联网标准轨道，其状态随之变更为提议标准。随着这项尚在成长中的标准日趋成熟，其状态可能会晋升为草案标准，并最终成为互联网标准。不过，许多 RFC 并未达到互联网标准状态就已经在产品中得到实现。此外，还有一些 RFC 用于定义实验性技术或提供一般信息，并不描述官方的互联网标准。

# Chapter 4: A Review of Data Representation and the Mathematics of Computing / 第 4 章 数据表示与计算数学回顾

We use decimal (base 10) numbers to represent numeric information, and we use various alphabets and symbol systems to represent other types of information. In contrast, computers understand only one basic type of information: ones and zeros, which themselves are representative of either an on or off electrical state within the hardware of the device. These ones and zeros are combined in various ways to form more common data elements that we are used to finding in computers: regular numbers, characters, and files. However, all of these are really only abstractions; the ones and zeros are always underneath whatever logical structures are used within the computer.

> 我们使用十进制（以 10 为基数）数来表示数值信息，并使用各种字母表和符号系统来表示其他类型的信息。相比之下，计算机只理解一种最基本的信息类型：1 和 0，它们本身代表设备硬件内部的“通电（开）”或“断电（关）”电信号状态。这些 1 和 0 以各种方式组合起来，构成我们在计算机中司空见惯的数据元素：常规数字、字符和文件。然而，所有这些实质上都只是抽象；无论计算机内部采用何种逻辑结构，其底层始终都是 1 和 0。

This same basic foundation of ones and zeros applies to networking as well. Even though most of the information in a network is exchanged in a logical fashion between higher-layer protocols, ones and zeros sent over the network medium underlie all networking structures. Understanding how data is represented and manipulated in computer systems is important because it will help you comprehend many of the different technologies.

> 同样以 1 和 0 为核心的基本基础也适用于计算机网络。尽管网络中的大多数信息是在高层协议之间以逻辑方式交换的，但通过网络介质发送的 1 和 0 构成了所有网络结构的底层基石。理解数据在计算机系统中如何表示与操作非常重要，因为这将帮助你掌握众多不同的网络技术。

Computer data representation and mathematics are important for explaining how low-level physical layer modulation and encoding techniques work. Those two elements come into play even for higher-level concepts, such as how IP addresses are set up and used on the Internet.

> 计算机数据表示与计算数学对于解释底层物理层调制和编码技术的工作原理至关重要。即便是对于更高层的概念（例如 IP 地址如何在互联网中规划与使用），这两个要素也同样发挥着核心作用。

In this chapter, I provide some general background information on how numerical data is represented, stored, and manipulated within computers and networking hardware. I begin with a description of binary numbers and the different terms used to refer to collections of binary information of various sizes. I describe the different types of numbering systems used in computer systems, such as octal, decimal, and hexadecimal, and how data can be converted between these different types. I explain how arithmetic is performed on binary and hexadecimal numbers. I then discuss boolean logic and how logical functions are used to manipulate binary data.

> 在本章中，我将介绍一些关于数值数据如何在计算机和网络硬件中表示、存储与操作的通用背景知识。我首先介绍二进制数，以及用于指代不同大小二进制信息集合的各种术语；接着说明计算机系统中使用的不同数制类型（如八进制、十进制和十六进制）以及数据如何在这些数制之间相互转换；随后解释如何对二进制数和十六进制数执行算术运算；最后讨论布尔逻辑以及如何使用逻辑函数来操作二进制数据。

These explanations then form the basis for a discussion of how logical functions are used for setting, clearing, inverting, and masking bits. These operations are employed extensively in certain networking technologies and protocols. Masking operations especially are often used in IP addressing, so even though this section seems rather low-level, it is quite relevant to the world of TCP/IP.

> 这些讲解随后将成为讨论如何使用逻辑函数进行位（bit）的置位、清零、取反和掩码操作的基础。这些操作在某些网络技术和协议中得到了广泛应用。尤其是掩码操作经常用于 IP 编址，因此尽管这一节看起来相当底层，但它与 TCP/IP 的世界息息相关。

> **[Note / 注]**
>
> Needless to say, you may know most or all of the information in this chapter, so feel free to skip (or just skim) those topics that you already know. I provide this background detail for the sake of those new to computing or those needing a refresher. However, even those of you who know what a bit and a byte are, and know the difference between binary and decimal numbers, may find the discussion of bit masking worth perusing.
>
> 不用说，你可能已经了解本章中的大部分乃至全部内容，因此对于已经熟悉的主题，可以放心跳过（或仅快速浏览）。我提供这些背景细节，是为了照顾计算机领域的初学者或需要温故知新的读者。不过，即便你已经知道什么是比特和字节、了解二进制数与十进制数的区别，本章关于位掩码的讨论仍然值得一读。

## Binary Information and Representation: Bits, Bytes, Nibbles, Octets, and Characters / 二进制信息与表示：比特、字节、半字节、八位字节和字符

The essence of computing is information. Computer hardware and software are designed to allow the input, storage, transfer, and expression of various types of information. One primary way by which types of information are differentiated is as either analog or digital.

> 计算的本质是信息。计算机硬件和软件的设计目的，就是实现对各类信息的输入、存储、传输与表达。区分信息类型的一种最主要方式，是将其划分为模拟（analog）信息或数字（digital）信息。

Consider, for example, a light switch and a dimmer. A light switch allows a light to be turned on or off; there are no in-between states. These discrete states, on or off, represent digital information. In contrast, a dimmer allows you to fine-tune the light output from fully on to fully off, with an infinite number of intermediate states in between; that’s analog information.

> 举个例子，试想一个普通电灯开关和一个调光器。电灯开关只能让灯打开或关闭，不存在任何中间状态；这种离散的“开”或“关”状态代表数字信息。相比之下，调光器允许你在全亮与全灭之间精细调节亮度，其间包含无数个连续的中间状态；这就是模拟信息。

### Binary Information / 二进制信息

Modern digital computers store information digitally. In the same way a light bulb has only an on or off value, so do the components that store and manipulate information within computers. Millions of transistors compose computer processors and other circuits, and are, in highly simplified form, digital switches. Thus, all information in computers is manipulated as collections of information pieces that can be only on or off, like a switch.

> 现代数字计算机以数字形式存储信息。正如灯泡只有亮或灭两种状态一样，计算机内部用于存储和操作信息的元件也是如此。数以百万计的晶体管构成了计算机处理器和其他电路，从高度简化的角度来看，它们就是一个个数字开关。因此，计算机中的所有信息都是作为若干像开关一样只能处于“开”或“关”状态的信息单元集合来进行处理的。

Since there are only two possible states—on or off—this is called binary information (the prefix *bi* means two). There are several advantages to using binary representation for information. It is a simple way to represent many types of information, whether a light switch is on or off or a file has been successfully copied. It is also possible to combine binary values to represent more complex information.

> 由于只有两种可能的状态——开或关——因此这被称为二进制信息（前缀 *bi* 意为“二”）。使用二进制来表示信息有若干优势：它能够以简洁的方式表示多种类型的信息，无论是电灯开关处于开启还是关闭，抑或某个文件是否已成功复制；同时，还可以将多个二进制值组合起来，以表示更加复杂的信息。

Perhaps most important, binary information is unambiguous: On is always on, and off is always off. This property is important because it allows devices to detect clearly the value of a particular piece of information. Computers like black and white; they are not particularly good at dealing with shades of gray. (This becomes especially important in the field of networking, in which transmission of data can cause signals to become polluted by noise.)

> 或许最重要的是，二进制信息毫无歧义：开永远是开，关永远是关。这一特性非常重要，因为它使设备能够清晰地检测出特定信息单元的值。计算机喜欢非黑即白，并不擅长处理灰色地带。（这一点在网络领域尤为关键，因为数据传输过程可能会导致信号受到噪声污染。）

The on or off condition of a binary value can be expressed in a number of different ways. In logical expressions, we may consider the value to be true or false. When representing mathematical values, the most common representation is one (on) or zero (off).

> 二进制值的“开”或“关”状态可以用多种方式表达。在逻辑表达式中，我们可以将该值视为真（true）或假（false）；而在表示数学数值时，最常见的表示方式是 1（开）或 0（关）。

### Binary Information Representation and Groups / 二进制信息表示与分组

The fundamental building block of computer information is the *bit* (a contraction of *binary digit*). Every bit can be either 0 or 1. Making the value of a bit 1 is commonly called *setting* the bit; changing it to 0 is *resetting* or *clearing* it.

> 计算机信息的基本构成单元是**比特**（bit，即“二进制数字” *binary digit* 的缩写，又称“位”）。每个比特只能是 0 或 1。将一个比特的值变为 1 通常称为对该位**置位**（setting）；将其变为 0 则称为**复位**（resetting）或**清零**（clearing）。

Of course, bits represent only a very small amount of information: a single fact or value. We must make collections of these bits so that we can use them to store large amounts of information and more complex data types. The most common grouping is to take 8 bits and reference them as a single unit. A collection of 8 bits is technically called an *octet*, but is more commonly called a *byte* (more on that in a moment).

> 当然，单个比特所能表示的信息量极其有限：仅代表一个单一的事实或数值。我们必须将这些比特组合起来，才能用它们存储大量信息和更复杂的数据类型。最常见的分组方式是将 8 个比特作为一个整体单元来引用。8 个比特的集合在技术上称为一个**八位字节**（octet），但更常被称为一个**字节**（byte，稍后详述）。

*Byte* is a jocular play on the term *bit*. Over time, various sizes of bit collections have been defined. Some geek comedian decided that if 8 bits made a byte, then 4 bits must be a *nybble* (or “nibble”). Hilarious, no? Larger collections have also been defined and given various names. Table 4-1 summarizes the most common representations of groups of bits and the terms used for them; their relative sizes are also shown graphically in Figure 4-1.

> *Byte*（字节）一词原本是对 *bit*（比特）的诙谐文字游戏。随着时间推移，人们定义了多种不同大小的比特集合。某位极客幽默家拍板决定：既然 8 位叫一个 *byte*（谐音“咬一口”），那么 4 位理应叫作一个 *nybble*（或写作 “nibble”，意为“小口轻咬”，中文译作**半字节**）。很幽默吧？更大的比特集合也陆续得到了定义并被赋予了各自的名称。表 4-1 总结了最常见的比特分组表示方式及相应术语，图 4-1 则以图形方式展示了它们的相对大小。

![Table 4-1: Binary Information Group Representations and Terms](images/table_4_1.png)

A few of the new terms that appear in Table 4-1 are worth special mention. A bit is also sometimes called a *flag*; this term is most often heard when a bit is used by itself to represent a particular information state. For example, a computer might use a Changed flag to represent whether a particular file has been modified; this is an analogy to a flag either being raised or lowered to indicate a condition. These flags are often seen in networking message formats.

> 表 4-1 中出现的几个新术语值得特别说明。比特有时也被称为**标志位**（flag），当某个比特被单独用来表示某种特定信息状态时，最常使用这个词。例如，计算机可能会使用一个“已更改”（Changed）标志位来表示某个特定文件是否被修改过；这就像通过升起或降下旗帜来指示某种状态一样。这类标志位在网络报文格式中十分常见。

The term *character* is also used to express a set of 8 bits. This use comes from the fact that computers often store alphanumeric characters, such as letters and numbers, one to a byte. The 16-bit *word* is used fairly often, but not nearly as much as *byte*. The larger collections of bits, such as *double word* and so on, are not often encountered in everyday parlance; they are used to represent chunks of data in technical fields such as hardware design or programming.

> **字符**（character）一词也常用来表示一组 8 比特的数据。这一用法源于计算机通常以每个字节存储一个字母或数字等字母数字字符的惯例。16 位的**字**（word）使用频率颇高，但远不如*字节*常见。至于更大的比特集合（如*双字*等），在日常用语中并不常见，它们主要用于硬件设计或编程等技术领域，用以表示数据块。

![Figure 4-1: Binary information representations and terms / 图 4-1：二进制信息表示与术语](images/fig_4_1.png)

*Figure 4-1: Binary information representations and terms* — This diagram shows the relative sizes of the most commonly sized collections of binary information.

> *图 4-1：二进制信息表示与术语* —— 该图展示了最常见大小的二进制信息集合之间的相对规模。

Notice that the number of bits used for each of these terms is a power of two. As you will see later in this section, this occurs because when bits come in sets that are a power of two in size, they are easier to represent and manipulate.

> 请注意，上述每个术语对应的比特数都是 2 的幂。正如你在本节稍后将看到的，这是因为当比特以 2 的幂为大小成组出现时，它们更容易表示和操作。

> **[Key Concept / 核心概念]**
>
> Computers store all information in binary digital form. This means that all data—whether it’s text, photographs, audio, or whatever else—is composed of only collections of ones and zeros. The fundamental building block of digital information is the binary digit or bit, which represents a single zero or one state. To represent larger amounts of information, bits can be collected into groups of 4, 8, 16, 32, or 64, called nybbles, bytes, words, long words, and very long words, respectively.
>
> 计算机以二进制数字形式存储所有信息。这意味着所有数据——无论是文本、照片、音频还是其他任何内容——都仅由 1 和 0 的集合构成。数字信息的基本构建单元是二进制数字，即比特（位），它代表单个 0 或 1 的状态。为了表示更大量的信息，可以将比特组合成 4、8、16、32 或 64 位一组，分别称为半字节（nybble）、字节（byte）、字（word）、长字（long word）和超长字（very long word）。

### Byte Versus Octet / 字节与八位字节

There has been some disagreement, and even controversy, surrounding the use of the words *byte* and *octet*. The word *byte* has traditionally been the most commonly used term for a set of 8 bits, especially in North America. However, it is technically not the correct term.

> 围绕 *byte*（字节）和 *octet*（八位字节）这两个词的使用，一直以来存在一些分歧，甚至引发过争议。传统上，*byte* 一直是表示一组 8 个比特的最常用术语，尤其是在北美地区。但从严格的技术角度而言，它并不是最准确的术语。

A byte is, formally, the smallest unit of data that can be read from or written to at one time in a computer system. In almost all cases today, that is indeed 8 bits, but there have been some systems in which a byte was not 8 bits. Some older 36-bit computers used 9-bit bytes, and others had byte sizes of 6 or 7 bits, or even variable-sized bytes. For this reason, many people, especially techie professionals, prefer the term *octet*, which clearly and unambiguously implies 8. This term is much more common outside North America.

> 从正式定义来说，字节是指计算机系统中一次能够读取或写入的最小数据单位。在当今几乎所有情况下，它确实是 8 位，但在历史上曾存在一些字节并非 8 位的系统。某些早期的 36 位计算机使用 9 位字节，另一些系统则采用 6 位或 7 位字节，甚至可变长度字节。正因如此，许多人——尤其是技术专业人士——更倾向于使用 *octet*（八位字节），因为它清晰明确、毫无歧义地指代 8 位。该术语在北美以外的地区要常见得多。

> **[Note / 注]**
>
> This matter of octets and bytes is the kind of tempest in a teapot that computer people love so much. The bottom line in modern computer systems, however, is that an octet is a byte and a byte is an octet, and the terms can generally be used interchangeably without too much danger. You will more often see octets used in technical standards. In this book, I use the term *bytes* because it is the term that most people are familiar with.
>
> 关于八位字节与字节之争，正是计算机从业者向来津津乐道的“茶杯里的风暴”。不过，在现代计算机系统中，归根结底八位字节就是字节，字节也就是八位字节，这两个术语通常可以互换使用而不会带来太大风险。在技术标准文档中，你更常看到 *octet*（八位字节）一词；而在本书中，我将使用 *byte*（字节），因为它是大多数人最熟悉的术语。

> **[Key Concept / 核心概念]**
>
> Formally, an octet is the correct term for exactly 8 bits, while a byte is the smallest number of bits that can be accessed in a computer system, which may or may not equal 8. In practice, modern computers use 8-bit bytes, and the terms are used interchangeably (with *byte* being more common in North America, and *octet* often being preferred in Europe).
>
> 从严格定义上讲，八位字节（octet）才是精确表示 8 个比特的正确术语，而字节（byte）是指计算机系统中可访问的最小位数，它可能等于 8，也可能不等于 8。在实际应用中，现代计算机都采用 8 位字节，这两个术语可以互换使用（北美地区更常用 *byte*，而欧洲地区通常更偏爱 *octet*）。

## Decimal, Binary, Octal, and Hexadecimal Numbers / 十进制、二进制、八进制和十六进制数

The numbers we are accustomed to using in everyday life are called *decimal numbers*. The word *decimal* refers to the number 10. Every digit can take on one of ten values: 0 to 9. Arithmetic performed on decimal numbers is also called *base 10 mathematics*, because of this orientation around the number 10. (Why is the number 10 the foundation of our normal mathematical system? Hold both hands up and count!)

> 我们在日常生活中习惯使用的数字称为**十进制数**（decimal numbers）。*decimal* 一词源于数字 10，每一位数字都可以取 0 到 9 这十个值之一。由于围绕数字 10 展开，对十进制数进行的算术运算也称为**以 10 为基数的数学**（base 10 mathematics）。（为什么数字 10 会成为我们常规数学体系的基础？举起你的双手数一数就知道了！）

Computer systems, however, don’t have fingers or toes; they deal only with *binary numbers*, which have just two values. Each bit can represent only a 0 or a 1. A single 0 or 1 value is sufficient for encoding a single fact, such as whether something is true or false, or whether the answer is yes or no. But a bit is not enough to hold more complex information, such as your bank account balance, a text document, or a picture of the Yellowstone Canyon.

> 然而，计算机系统既没有手指也没有脚趾；它们只处理**二进制数**（binary numbers），每一位只有两个值。单个比特只能表示 0 或 1。单个 0 或 1 足以编码单一事实，例如某件事是真还是假、答案是“是”还是“否”。但一个比特远远不足以容纳更复杂的信息，比如你的银行账户余额、一份文本文档，或者一张黄石大峡谷的照片。

### Binary Numbers and Their Decimal Equivalents / 二进制数及其等值十进制数

For this reason, larger collections of bits have been created by computer scientists, such as bytes (octets), words, and so forth. When individual bits are collected into sets in this way, they can represent larger integers, called *binary numbers*. Since there are only two possible values for each digit in a binary number (0 or 1), binary numbers are also called *base 2 numbers*.

> 出于这个原因，计算机科学家创建了更大的比特集合，例如字节（八位字节）、字等。当各个比特以这种方式组合成集合时，它们就能表示更大的整数，称为**二进制数**。由于二进制数中每一位只有两种可能的值（0 或 1），因此二进制数也称为**以 2 为基数的数**（base 2 numbers）。

The key to understanding binary numbers is to realize that they are exactly the same as decimal numbers, except that each digit has a value in the range of 0 to 1, instead of 0 to 9. For example, when you count in decimals, you go up to 9 in the ones place, and then you need a second place for tens. If you go above 99, you need a third place for hundreds. Each additional place added on the left is a higher power of ten.

> 理解二进制数的关键在于认识到：它与十进制数在本质上完全相同，只不过每一位的取值范围是 0 到 1，而不是 0 到 9。例如，用十进制计数时，个位最大数到 9，随后就需要第二位来表示十位；如果超过 99，就需要第三位来表示百位。向左每增加一位，就对应更高一次的 10 的幂。

Binary is the same, except the limit for each place is 1 instead of 9. So, in binary, you go up to 1 in the ones place, and then need a second place for twos (instead of tens). If you go above 3, you need a third place for fours (instead of hundreds). Each added digit is a subsequent higher power of two, rather than ten.

> 二进制的道理完全一样，只是每一位的上限是 1 而不是 9。因此，在二进制中，个位最大数到 1，随后就需要第二位来表示“二位”（而非十位）；如果超过 3，就需要第三位来表示“四位”（而非百位）。向左每增加一位，对应的就是依次递增的 2 的幂，而不是 10 的幂。

Thus, where counting in decimal goes 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, and so on, counting in binary goes `0`, `1`, `10`, `11`, `100`, `101`, `110`, `111`, `1000`, `1001`, `1010`, `1011`, `1100`, `1101`. For example, the number 13 in decimal is the same as `1101` in binary. How? Well, in decimal, we have a 3 in the ones place, plus a 1 in the tens place, which has a value of 10. This is 3 + 10, or 13. In binary, we start with a 1 in the ones place, add a 1 in the fours place (for a value of 4), plus a 1 in the eights place, for a value of 8. This is 1 + 4 + 8, or 13.

> 因此，十进制计数顺序为 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13……而二进制计数顺序则为 `0`, `1`, `10`, `11`, `100`, `101`, `110`, `111`, `1000`, `1001`, `1010`, `1011`, `1100`, `1101`。举例来说，十进制的 13 等价于二进制的 `1101`。这是怎么算出来的呢？在十进制中，个位是 3，加上十位上的 1（位权值为 10），即 3 + 10 = 13。在二进制中，个位是 1，加上“四位”上的 1（值为 4），再加上“八位”上的 1（值为 8），即 1 + 4 + 8 = 13。

To take a more complex example, 211 in decimal is `11010011` in binary. Table 4-2 shows how the two are equivalent, by adding the values for each binary digit place where there is a 1. Read it from left to right, going top to bottom. Starting in the leftmost column, you can see that the example number has a 1 in the 128s place. So you start with a sum of 128. In the next column there is a 1 in the 64s place, so you add 64 for a running sum of 192. But in the 32s place, the binary digit value is 0, so you don’t add 32 to the sum. If you continue down to the ones place, you’ll get the decimal equivalent of the binary number.

> 再来看一个更复杂的例子：十进制的 211 对应二进制的 `11010011`。表 4-2 通过将每个值为 1 的二进制数位对应的位权相加，展示了二者的等价关系。请按从左到右、从上到下的顺序阅读该表。从最左侧一列开始，可以看到示例数在 128 位上为 1，因此累加和从 128 起步；下一列 64 位上也是 1，于是加上 64，当前累加和变为 192；但在 32 位上，二进制数字为 0，因此不把 32 计入总和。依此类推直到个位，就能得到该二进制数的等值十进制数。

![Table 4-2: Binary and Decimal Number Equivalents](images/table_4_2.png)

As you can see, a binary number with N digits can hold up to 2ᴺ values. So a byte with 8 bits can hold 2⁸, or 256 different values, which are numbered from 0 to 255. A 16-bit word can hold 2¹⁶, or 65,536 values.

> 由此可见，一个包含 N 位的二进制数最多可以表示 2ᴺ 个不同的值。因此，一个 8 位字节可以表示 2⁸ 即 256 个不同的值，编号范围从 0 到 255；一个 16 位字可以表示 2¹⁶ 即 65,536 个值。

### Making Binary Numbers Easier to Use by Grouping Bits / 通过位分组使二进制数更易于使用

One problem with binary numbers is that although computers love them, people have trouble with them because they quickly become long and cumbersome to deal with. For example, 1,000,000 in the decimal system is `11110100001001000000` in the binary system. To make binary numbers easier to work with, two different shorthand notations have been defined. In both of these, instead of working with each bit individually, the numbers are collected into subgroups, each of which is assigned a single digit in an alternative numbering system.

> 二进制数有一个问题：尽管计算机十分钟爱它们，人类处理起来却很吃力，因为它们很快就会变得冗长繁琐。例如，十进制的 1,000,000 在二进制中写作 `11110100001001000000`。为了让二进制数更易于使用，人们定义了两种不同的简写表示法。在这两种方法中，我们不再逐位处理单个比特，而是将数字划分为若干小组，每个小组在另一种数制中用单个数字来表示。

#### Octal Numbers / 八进制数

Consider the binary number `11110100`, which is 244 in decimal. Instead of looking at each bit individually, chop them into groups of three, starting from the right: `11110100` becomes `(11)(110)(100)`. Each of those groups has three bits, so each can have 2³ values: from 0 to 7. In this case, `(11)(110)(100)` = `(3)(6)(4)`, or `364` in the *octal* or *base 8* numbering system (see Figure 4-2). As with binary, octal numbers are the same as decimal numbers, except that they use base 8 instead of base 10. So `364` in octal is just 3 × 64 + 6 × 8 + 4, or 244. As you can see, octal is a lot less cumbersome than binary, especially when dealing with larger numbers. In the decimal system, 1,000,000 is `3641100` in octal. Compare that with `11110100001001000000` in binary.

> 来看二进制数 `11110100`，它在十进制中等于 244。我们不必逐位查看每个比特，而是从右向左将其每三位切分为一组：`11110100` 变为 `(11)(110)(100)`。每组包含 3 个比特，因此每组可表示 2³ 个值，即从 0 到 7。在此例中，`(11)(110)(100)` = `(3)(6)(4)`，即**八进制**（octal，以 8 为基数）数制下的 `364`（见图 4-2）。与二进制类似，八进制数和十进制数的原理一致，只是基数为 8 而非 10。因此，八进制的 `364` 就是 3 × 64 + 6 × 8 + 4，即 244。正如你所见，八进制比二进制简洁得多，在处理较大数值时尤为明显：十进制的 1,000,000 在八进制中是 `3641100`，试将其与二进制的 `11110100001001000000` 对比一下。

![Figure 4-2: Binary, octal, and hexadecimal number representations / 图 4-2：二进制、八进制和十六进制数表示法](images/fig_4_2.png)

*Figure 4-2: Binary, octal, and hexadecimal number representations* — A binary number can be represented in octal form by grouping its bits into sets of three, or in hexadecimal by using sets of four bits. These base 8 and base 16 numbers are far shorter than binary numbers, and hence much easier to work with.

> *图 4-2：二进制、八进制和十六进制数表示法* —— 将二进制数的比特每三位一组即可表示为八进制形式，每四位一组则可表示为十六进制形式。这些八进制和十六进制数比二进制数短得多，因而也更容易处理。

#### Hexadecimal Numbers / 十六进制数

Octal numbers were at one time quite commonly used, but are much less popular today. The problem with octal is that it divides bits into groups of three, but sets of binary numbers typically use a number of bits that is a multiple of four.

> 八进制数曾一度非常流行，但如今已远不如当年常见。八进制的问题在于它将比特按每三位分组，而计算机中的二进制数集合的位数通常是 4 的倍数。

*Hexadecimal* or the *base 16* numbering system is an alternative method that works like octal, but uses groups of four. Since there are 4 bits in each group, each can have one of 16 values. Hexadecimal is commonly called *hex* for short.

> **十六进制**（hexadecimal，以 16 为基数的数制）是另一种替代方法，其工作原理与八进制类似，但采用每四位一组。由于每组有 4 个比特，因此每组可以取 16 个值之一。十六进制通常简称为 *hex*。

> **[Key Concept / 核心概念]**
>
> Regular numbers are called decimal numbers because they are built upon the base 10 system of mathematics. Computers use collections of one or zero bits called binary numbers, which can be treated just like regular numbers except that each digit can only be 0 or 1 instead of 0 to 9. Bits in a binary number can be expressed as octal numbers by grouping three bits into an octal digit that ranges from 0 to 7, or taking sets of four bits to create a single hexadecimal digit from 0 to 15. To represent the values 10 through 15 in hexadecimal numbers using a single character, you use the letters A through F.
>
> 常规数字称为十进制数，因为它们建立在以 10 为基数的数学体系之上。计算机使用由 1 和 0 比特组成的集合，称为二进制数；其运算与处理方式与常规数字无异，只是每一位只能是 0 或 1，而非 0 到 9。将二进制数中的比特每 3 位分为一组，可表示为范围在 0 到 7 的八进制数字；每 4 位分为一组，则可构成范围在 0 到 15 的单个十六进制数字。为了在十六进制数中用单个字符表示 10 到 15 的值，我们使用字母 A 到 F。

> **[Note / 注]**
>
> The term *hexadecimal* was not the first name used for base 16 numbers in computing. Originally, these were called *sexadecimal* numbers. This is actually the correct term, since Latin prefixes (*sexa-*) are normally used for numbers, not Greek ones (*hexa-*). However, in the early 1950s, IBM decided that the word *sexadecimal* was just a little too provocative for their tastes, so they changed it to *hexadecimal*. IBM being IBM—especially back then—meant everyone else followed suit.
>
> 在计算领域，*hexadecimal* 并非十六进制数最初的名称。最初它被称为 *sexadecimal*。从词源学上讲这反而是更规范的叫法，因为数词前缀通常使用拉丁语词根（*sexa-*），而非希腊语词根（*hexa-*）。然而在 20 世纪 50 年代初，IBM 觉得 *sexadecimal* 这个词对他们来说略显“挑逗”，于是将其改名为 *hexadecimal*。以 IBM 当时的行业地位——尤其是那个年代——IBM 一改，业界其他人便纷纷效仿。

Now back to the previous example: `11110100` in binary, 244 in decimal. Next you divide this into groups of four to get `(1111)(0100)`. The binary value `1111` is 15, and `0100` is 4, so you have `(15)(4)`. You need to be able to represent 15, but you only have ten numerals. To solve this problem, the values 10, 11, 12, 13, 14, or 15 in hexadecimal are represented by the letters A, B, C, D, E, and F, respectively. So `11110100` in binary is `(15)(4)`, or `F4` in hexadecimal (also shown in Figure 4-2).

> 现在回到前面的例子：二进制的 `11110100`（十进制 244）。接下来将其按每四位分组，得到 `(1111)(0100)`。二进制值 `1111` 等于 15，`0100` 等于 4，因此得到 `(15)(4)`。你需要用单个符号表示 15，但阿拉伯数字只有十个。为解决这一问题，十六进制中的 10、11、12、13、14、15 分别用字母 A、B、C、D、E、F 表示。因此，二进制的 `11110100` 就是 `(15)(4)`，即十六进制的 `F4`（同样见图 4-2）。

Hexadecimal numbers are in some ways even less intuitive than binary ones (it takes some practice to get used to thinking of letters as numbers). Still, hexadecimal is particularly useful as a way to compactly represent binary information. Where 1,000,000 in decimal numbers is `11110100001001000000` in binary, it is only `F4240` in hexadecimal numbers—even shorter than the decimal number, since 16 is larger than 10. Also, a single byte has 8 bits, so it can be represented using only two hexadecimal digits. This is why hexadecimal numbers are widely used in computing and networking. For example, you will often see hexadecimal numbers used as network addresses or representing different types of information in frame or packet formats.

> 从某些方面看，十六进制数甚至比二进制数更不直观（需要一些练习才能习惯把字母当成数字来看待）。尽管如此，十六进制作为一种紧凑表示二进制信息的方式仍格外有用。十进制的 1,000,000 在二进制中是 `11110100001001000000`，而在十六进制中仅为 `F4240`——甚至比十进制写法还要短，因为 16 大于 10。此外，单个字节包含 8 个比特，因此只需两位十六进制数字即可表示。这就是十六进制数在计算与网络领域得到广泛使用的原因。例如，你经常会看到十六进制数被用作网络地址，或在帧与数据包格式中表示各类信息。

> **[Note / 注]**
>
> If you see a number that has a letter from A to F in it, you know it is a hex number, but not all hex numbers use these letters. Hex numbers are usually displayed in a special notation, to avoid confusing them with decimal numbers. That notation is either a prefix of `0x` or a suffix of `h` (sometimes both). Thus, the number 54 is just 54, but `0x54` is 54 in hexadecimal numbers, which is 5 × 16 + 4, or 84 in decimal numbers. Be sure to watch for these representations.
>
> 如果你看到一个数字中包含 A 到 F 之间的字母，就知道它是一个十六进制数，但并非所有十六进制数都会用到这些字母。为避免与十进制数混淆，十六进制数通常会采用特殊记法来显示，即添加前缀 `0x` 或后缀 `h`（有时两者并用）。因此，54 就是普通的十进制 54，而 `0x54` 表示十六进制的 54，换算为十进制即 5 × 16 + 4 = 84。阅读时务必留意这些表示记法。

## Decimal, Binary, Octal, and Hexadecimal Number Conversion / 十进制、二进制、八进制和十六进制数制转换

Because people and computers speak different number languages, it is often necessary to convert numbers from one system to another. The easiest way to perform the conversion is with a scientific calculator. However, there will be cases for which you need to perform the conversion by hand.

> 由于人类和计算机“说”的是不同的数字语言，因此常常需要将数字从一种数制转换为另一种数制。执行转换最简单的方法是使用科学计算器；不过，有时你仍然需要手工完成转换。

> **[Note / 注]**
>
> If you don’t have a scientific calculator, the Windows Calculator program is a reasonable facsimile. Open it, go to the View menu, and change the setting from Standard to Scientific. Click the button next to a numbering system. Then enter a number, and if you click a button next to a different numbering type, the number will be converted for you. There are similar tools for UNIX and Mac OS.
>
> 如果你手头没有科学计算器，Windows 自带的计算器程序就是一个不错的替代品。打开它，进入“查看（View）”菜单，将模式从“标准型（Standard）”切换为“科学型（Scientific）”。点击某种数制旁边的按钮并输入数字，然后再点击另一种数制类型旁边的按钮，程序就会自动为你完成转换。UNIX 和 Mac OS 上也有类似的工具。

### Binary, Octal, and Hexadecimal Conversions / 二进制、八进制和十六进制之间的转换

To convert between binary, octal, and hex, remember that each octal digit is three binary digits, and each hexadecimal digit is four binary digits. To perform the conversion, group the digits, and convert each group into an octal or hex digit. To convert from hex or octal to binary, convert each hex or octal digit into a set of bits. Table 4-3 shows the conversions from each of the octal and hexadecimal single-digit values to binary (with decimal digits thrown in for convenience).

> 要在二进制、八进制和十六进制之间进行转换，请记住：每位八进制数字对应 3 位二进制数字，每位十六进制数字对应 4 位二进制数字。转换时，只需将二进制位分组，再把每组转换为对应的八进制或十六进制数字即可；反之，要从十六进制或八进制转换为二进制，则把每位十六进制或八进制数字展开为对应的一组比特。表 4-3 列出了每个一位八进制和十六进制数字与二进制之间的转换对照（为方便查阅，同时附带了十进制数字）。

![Table 4-3: Binary, Octal, and Hexadecimal Digit Conversion](images/table_4_3.png)

![Table 4-3: Binary, Octal, and Hexadecimal Digit Conversion (continued)](images/table_4_3_cont.png)

Here are some examples:

> 下面举几个例子：

**Binary to Octal** Start with the binary number `110101001010`. Divide this into groups of three: `(110)(101)(001)(010)`, and then convert each group to a number from 0 to 7 (which is easy to do in your head if you practice a bit). The result is `(6)(5)(1)(2)`, or `6512` octal.

> **二进制转八进制**：从二进制数 `110101001010` 开始，将其按每三位分组为 `(110)(101)(001)(010)`，再把每组转换为 0 到 7 之间的数字（稍加练习即可心算得出）。结果为 `(6)(5)(1)(2)`，即八进制的 `6512`。

**Hexadecimal to Binary** Start with the hex number `0x4D1B`. Convert each digit as given in Table 4-3. Now you have `0x4D1B` = `(0100)(1101)(0001)(1011)`, or `0100110100011011`.

> **十六进制转二进制**：从十六进制数 `0x4D1B` 开始，按照表 4-3 逐位转换每个数字，即可得到 `0x4D1B` = `(0100)(1101)(0001)(1011)`，即 `0100110100011011`。

### Conversion from Binary, Octal, or Hexadecimal to Decimal / 从二进制、八进制或十六进制转换为十进制

Conversions to and from decimal are more complicated, because 2, 8, and 16 are powers of two but ten is not. Of the two directions, conversions to decimal are easier: You take the value of each binary, octal, or hexadecimal digit, convert it to decimal, and then multiply it by the power of 2, 8, or 16 represented by the digit’s place in the number. Then you add all the numbers together. I did this with the example of the decimal number 211 (see Table 4-2).

> 与十进制之间的相互转换要更复杂一些，因为 2、8 和 16 都是 2 的幂，而 10 不是。在两个方向中，转换为十进制相对容易：取出每个二进制、八进制或十六进制数位的值，将其转为十进制，再乘以该数位所对应的 2、8 或 16 的幂，最后将所有结果相加即可。前面十进制数 211 的示例正是采用了这种方法（见表 4-2）。

Table 4-4 shows the hexadecimal number `0x830C` converted to decimal (octal uses a similar process). Read the table from left to right, top to bottom; each digit’s value is multiplied by the appropriate power of 16 and added together, yielding the decimal result of 33,548.

> 表 4-4 展示了将十六进制数 `0x830C` 转换为十进制的过程（八进制采用类似步骤）。按从左到右、从上到下的顺序阅读该表：每个数位的值乘以相应的 16 的幂后再累加，最终得到十进制结果 33,548。

![Table 4-4: Hexadecimal to Decimal Number Conversion](images/table_4_4.png)

### Conversion from Decimal to Binary, Octal, or Hexadecimal / 从十进制转换为二进制、八进制或十六进制

Conversions from decimal requires you to perform the opposite of the previous calculation: You divide and subtract instead of multiply and add.

> 从十进制向外转换需要执行与上述计算相反的操作：不再是乘法和加法，而是除法和减法。

#### Conversion from Decimal to Binary / 从十进制转换为二进制

The easiest of the three conversions from decimal is to binary. Because the maximum value of each digit is 1, there is no dividing, just subtraction. To perform the conversion, do the following:

> 在从十进制出发的三种转换中，转为二进制是最简单的。由于每一位的最大值仅为 1，因此不需要做除法，只需做减法即可。执行转换的步骤如下：

1. Find the largest power of two that is smaller than the number.
2. Put a 1 in the digit place for that power of two and subtract that power of two from the decimal number.
3. Repeat steps 1 and 2 until you are reduced to zero.

> 1. 找出小于（或等于）该数的最大 2 的幂。
> 2. 在该 2 的幂对应的数位上填入 1，并从原十进制数中减去这个 2 的幂。
> 3. 重复步骤 1 和步骤 2，直到余数减为零。

This is easier to explain using an example and a table. Let’s convert the decimal number 689, as shown in Table 4-5. Again, read the table starting from the upper left, and going down and then across. You start by noticing that 1024 is not less than or equal to 689, so the 1024s place gets a 0. In the next place, 512 is less than 689, so you make the 512s place a 1 and subtract 512 from 689 to leave 177. The calculation continues, before it eventually shows that the 689 decimal is `1010110001` binary.

> 结合实例和表格来说明会更容易理解。让我们将十进制数 689 进行转换，如表 4-5 所示。同样从左上角开始，先向下再向右逐列阅读该表。首先注意到 1024 并不小于或等于 689，因此 1024 位填 0；下一位 512 小于 689，于是将 512 位置为 1，并从 689 中减去 512，余下 177。照此继续计算，最终得出十进制 689 对应的二进制数为 `1010110001`。

![Table 4-5: Decimal to Binary Number Conversion](images/table_4_5.png)

#### Conversion from Decimal to Octal or Hexadecimal / 从十进制转换为八进制或十六进制

The process for octal and hexadecimal is almost the same, except that you must divide by powers of two instead of just subtracting, as shown here:

> 转换为八进制和十六进制的过程几乎完全相同，只是不再单纯做减法，而是必须用相应的基数幂（8 或 16 的幂，即 2 的幂）来做除法，步骤如下：

1. Start with the highest power of 16 (hexadecimal) or 8 (octal) that is smaller than the number.
2. Divide the decimal number by that power, keeping only the integer part of the result.
3. Keep the remainder after the division is done.
4. Repeat steps 1 through 3 until you get to the ones place, and then enter whatever is left after the higher digits were done.

> 1. 从小于该数的最大 16 的幂（十六进制）或 8 的幂（八进制）开始。
> 2. 将十进制数除以该幂，仅保留商的整数部分作为当前数位的值。
> 3. 保留除法运算后的余数。
> 4. 重复步骤 1 至步骤 3，直至到达个位，然后将高位处理完毕后剩下的余数填入个位。

Table 4-6 shows the same example as Table 4-5, but goes from decimal to hexadecimal instead of decimal to binary: 689 in decimal is `0x2B1` in hexadecimal.

> 表 4-6 使用与表 4-5 相同的示例，但执行的是十进制到十六进制的转换而非十进制到二进制：十进制的 689 在十六进制中为 `0x2B1`。

![Table 4-6: Decimal to Hexadecimal Number Conversion](images/table_4_6.png)

*(Note: In the original printed table for Table 4-6, the 16¹ column accidentally printed "No" in the fourth row; 16 is indeed smaller than 177, so the division step proceeds as shown.)*

> *（译注：原书表 4-6 印刷时在 16¹ 列第四行误印为“No”，实际上 16 小于 177，故应为 Yes 并照常执行除法步骤。）*

## Binary, Octal, and Hexadecimal Arithmetic / 二进制、八进制和十六进制算术运算

We use arithmetic every day to give us the information we need to make decisions. Like us, computers perform arithmetic operations constantly as part of their normal operation, except that computers use binary numbers to perform their calculations incredibly fast.

> 我们每天都在使用算术运算来获取决策所需的信息。与我们一样，计算机在日常运行中也无时无刻不在执行算术运算，只不过计算机使用的是二进制数，而且计算速度快得惊人。

Binary, octal, and hexadecimal numbers are essentially different representations of numbers, and as such they are not really much different than decimal numbers; they simply have a different number of values per digit. In a similar vein, doing arithmetic with binary, octal, or hexadecimal numbers is not that different from the equivalent operations with decimal numbers. You just have to keep in mind that you are working with powers of 2, 8, or 16, instead of 10, which isn’t always easy.

> 二进制、八进制和十六进制数本质上只是数字的不同表示形式，因此它们与十进制数并无根本区别，只是每一数位允许取值的个数不同而已。同理，对二进制、八进制或十六进制数进行算术运算，与对十进制数执行同类运算并无太大差异；你只需牢记当前处理的是 2、8 或 16 的幂而非 10 的幂——当然，这一点并不总是那么容易适应。

As with number system conversions, calculators are usually the way to go if you need to do math with binary, octal, or hexadecimal numbers. If your calculator does math with only decimal numbers, you can use the trick of converting the numbers to decimal, and then performing the operation and converting the result. However, you can fairly easily do the same addition, subtraction, multiplication, and division on binary, octal, or hexadecimal numbers that you would with decimal numbers by using the Windows Calculator program.

> 与数制转换一样，如果需要进行二进制、八进制或十六进制数学运算，计算器通常是最省事的工具。如果你的计算器只能进行十进制运算，可以采用一个小技巧：先将数值转换为十进制，完成运算后再将结果转换回去。不过，借助 Windows 计算器程序，你可以非常轻松地像计算十进制数一样，直接对二进制、八进制或十六进制数执行加、减、乘、除运算。

Computers often need to perform multiplication and division operations on binary numbers, but people working with computers don’t often perform these operations. Addition and subtraction are much more common operations (especially addition), and they have the added bonus of being much easier to explain. You probably won’t need to do this type of arithmetic that often, but it’s good to understand it. I’ll provide a couple of examples to give you the general idea.

> 计算机经常需要对二进制数执行乘法和除法运算，但从事计算机工作的人通常很少手工做这些运算。加法和减法要常见得多（尤其是加法），而且它们还有一个额外的好处：更容易解释。你可能并不会经常需要手工做这类算术，但理解其原理大有裨益。下面我将举几个例子，让你掌握其基本思路。

### Binary Arithmetic / 二进制算术运算

Let’s start with binary. Adding binary numbers is the same as adding decimal ones, except that you end up doing a lot of the carrying of ones since there are so few values allowed per digit. Table 4-7 shows an example, with one digit in each column; read it from right to left and top to bottom, just as you would usually do with a manual addition. You start by adding the 1 in the ones place from the first number with the 1 in that place from the second number, thereby yielding a raw digit sum of 2. This means the result for the ones digit is 1, and you carry a 1 to the twos place. You continue with this process until you have added all the digits.

> 我们先从二进制说起。二进制加法与十进制加法完全相同，只不过由于每一数位允许的取值极少，你会频繁遇到向高位进 1 的情况。表 4-7 给出了一个示例，每列对应一个数位；请像通常手算加法那样，从右到左、从上到下阅读。首先将第一个数个位上的 1 与第二个数个位上的 1 相加，得到原始数位和为 2。这意味着个位的结果为 1*[译注：此处为原书笔误，个位结果应为 0，见表 4-7]*，并向“二位”进 1。持续这一过程，直至所有数位相加完毕。

![Table 4-7: Binary Addition](images/table_4_7.png)

### Octal and Hexadecimal Arithmetic / 八进制和十六进制算术运算

Octal and hexadecimal are pretty much the same, except that you carry the number if the sum in a particular digit exceeds either 8 or 16, respectively. Hexadecimal is more common, and more interesting, so let’s examine how to add two hexadecimal numbers. While performing the operation, you will need to convert single-digit hexadecimal numbers to decimal and back again, but this isn’t too difficult.

> 八进制和十六进制的加法大同小异，只是当某一数位之和达到或超过 8（八进制）或 16（十六进制）时才向高位进位。十六进制更常用也更有趣，因此我们来看看如何将两个十六进制数相加。在运算过程中，你需要将一位十六进制数字转为十进制再转回去，但这并不困难。

The example shown in Table 4-8 should be read from right to left. You start by adding `8` (decimal 8) to `A` (decimal 10) in the ones place. This yields a raw sum of 18, from which you carry 16 as a 1 to the 16s place and leave a result of `2`. You add this 1 to the `D` (value 13) and `E` (14 value) of the 16s place. This is a total of 28, leaving 12 (`C` in hexadecimal), and you carry a 1 to the 256s place. This continues until you are left with a sum of `6DC2h`.

> 表 4-8 所示的例子同样应从右向左阅读。首先在个位上将 `8`（十进制 8）与 `A`（十进制 10）相加，得到原始和 18；从中将 16 作为 1 进位到 16 位，个位留下结果 `2`。接着将这个进位 1 与 16 位上的 `D`（值 13）和 `E`（值 14）相加，总和为 28，留下 12（即十六进制的 `C`），并向 256 位进 1。依此继续，最终得到总和 `6DC2h`。

![Table 4-8: Hexadecimal Addition](images/table_4_8.png)

## Boolean Logic and Logical Functions / 布尔逻辑与逻辑函数

You’ll recall that every bit in a computer system can hold a value of either 1 or 0, representing the basic on or off states inherent in a binary digital system, and that you can interpret these on or off values as true or false states, respectively. These values can represent various logical conditions within a system, and you can use various logical operations to manipulate and combine these values to represent more complex logical states.

> 你应当记得，计算机系统中的每一个比特只能存储 1 或 0，分别代表二进制数字系统固有的“开”或“关”基本状态，而这些开或关的值又可以分别解释为“真（true）”或“假（false）”状态。这些值能够代表系统内部的各种逻辑条件，并且你可以利用各种逻辑运算来操作和组合这些值，从而表示更加复杂的逻辑状态。

British mathematician George Boole (1815–1864) was one of the pioneering users of binary values in logical equations, and in recognition of his contribution we call this *boolean logic*.

> 英国数学家乔治·布尔（George Boole，1815–1864）是最早将二值引入逻辑方程的先驱之一；为了纪念他的贡献，我们将这套体系称为**布尔逻辑**（Boolean logic）。

### Boolean Logical Functions / 布尔逻辑函数

Boolean logic defines a number of *boolean logical functions*, which are sometimes called *operators*. Each of these functions uses a logical algorithm to compute an output value based on the value of one or more inputs. The algorithm determines when the output is true, based on the combination of true and false values the inputs take. Thus, the table that shows the inputs and outputs for a logical function is called a *truth table*. Each of the logical functions is analogous to a real-world logical operation that you can use to define various logical situations (as you will soon see).

> 布尔逻辑定义了若干**布尔逻辑函数**，有时也称为**逻辑运算符**（operators）。这些函数各自采用一种逻辑规则，根据一个或多个输入值计算出一个输出值。该规则根据各输入取真、假值的不同组合来决定输出何时为真。因此，展示逻辑函数所有输入与输出对应关系的表格称为**真值表**（truth table）。每一种逻辑函数都对应于现实世界中的某种逻辑操作，你可以用它们来定义各种逻辑情境（稍后你就会看到）。

#### NOT / 非（NOT）

Consider the simplest function: `NOT`. As you might expect, this is a just a negation; the output is the opposite of the input. The `NOT` function takes only one input, so it is called a *unary function* or *operator*. The truth table for `NOT` is shown in Table 4-9. As you can see, the output is true when the input is false, and vice versa.

> 先看最简单的函数：`NOT`（非）。正如你所料，它就是取反操作：输出与输入相反。`NOT` 函数只接受一个输入，因此称为**一元函数**或**一元运算符**（unary function/operator）。`NOT` 的真值表见表 4-9。可以看到，当输入为假时输出为真，反之亦然。

![Table 4-9: NOT Operator Truth Table](images/table_4_9.png)

The `NOT` function logically represents the opposite of a condition. For example, suppose you have a bit called B1 whose logical meaning is that when the bit is true, a particular pixel on a screen is lit up. Then the boolean expression `NOT B1` would be the opposite: It would be false when the pixel is lit up, and thus true only when the pixel is not lit up.

> `NOT` 函数在逻辑上表示某个条件的反面。例如，假设有一个名为 B1 的比特，其逻辑含义是当该位为真时屏幕上的某个特定像素点亮。那么布尔表达式 `NOT B1` 就表示相反的情况：当该像素点亮时它为假，仅当该像素未点亮时它才为真。

Since true and false values are represented in computers by 1 or 0 values, boolean logic is often expressed in terms of ones and zeros, instead of true and false. The circuits inside computer processors and other devices manipulate one and zero bits directly using these functions. In some (but not all) cases, they interpret one and zero as true and false, but in either case, the two representations are functionally equivalent.

> 由于真、假值在计算机中是以 1 和 0 来表示的，布尔逻辑通常直接用 1 和 0 而非真和假来表达。计算机处理器和其他设备内部的电路直接利用这些函数来操纵 1 和 0 比特。在部分（但非全部）场景下，电路会将 1 和 0 解释为真和假；无论如何，这两种表示方式在功能上是完全等价的。

Table 4-10 shows the same truth table as Table 4-9, but using bit values. Each true is represented as a 1, and each false is represented as a 0.

> 表 4-10 展示了与表 4-9 相同的真值表，只是改用比特值表示：每个“真”表示为 `1`，每个“假”表示为 `0`。

![Table 4-10: NOT Operator Truth Table (Using Bit Values)](images/table_4_10.png)

#### AND and OR / 与（AND）和或（OR）

The two other primary boolean functions that are widely used are `AND` and `OR`. The output of an `AND` function is true only if its first, and second, and third inputs and so on are true. The output of an `OR` function is true if the first input is true or the second input is true, and so on.

> 另外两个被广泛使用的主要布尔函数是 `AND`（与）和 `OR`（或）。`AND` 函数的输出仅当其第一个、第二个、第三个乃至所有输入均为真时才为真；而 `OR` 函数的输出只要第一个输入为真，或第二个输入为真（以此类推，任意一个输入为真）即为真。

Both `AND` and `OR` can have any number of inputs, with a minimum of two. Table 4-11 shows the truth table for the `AND` function, with two inputs. You can see that the output is a 1 only when both inputs are 1, but it’s 0 otherwise.

> `AND` 和 `OR` 都可以有任意多个输入，最少为两个。表 4-11 展示了二输入 `AND` 函数的真值表。可以看到，只有当两个输入都为 `1` 时输出才为 `1`，其余情况下均为 `0`。

![Table 4-11: AND Operator Truth Table](images/table_4_11.png)

Like `NOT`, `AND` represents a logical operation similar to how we use the word *and* in our everyday speech. For example, at lunchtime, I might say to a colleague, “Let’s go out for lunch and stop at the post office.”

> 与 `NOT` 一样，`AND` 所代表的逻辑操作与我们在日常口语中使用“和/并且（and）”一词的方式非常相似。例如，午饭时间我可能会对同事说：“我们出去吃午饭，并且顺路去一趟邮局吧。”

The truth table for the `OR` function (again with two inputs) is shown in Table 4-12. Here, the output is 1 whenever a 1 appears in at least one input, not necessarily both as in the previous table.

> 表 4-12 展示了二输入 `OR` 函数的真值表。在这里，只要至少有一个输入为 `1`，输出就为 `1`，而不像上一张表那样要求两个输入同时为 `1`。

![Table 4-12: OR Operator Truth Table](images/table_4_12.png)

Interestingly, unlike `AND`, the `OR` function does not have the same meaning as what we take the word *or* to mean in everyday English. In boolean, the word `OR` means that the output is true as long as any of the inputs is true.

> 有趣的是，与 `AND` 不同，`OR` 函数的含义并不等同于日常英语中“或（or）”的通常理解（日常口语中往往隐含“二选一”）。在布尔逻辑中，`OR` 意味着只要任意一个输入为真（包括全部为真），输出就为真。

#### Exclusive-OR (XOR or EOR) / 异或（XOR 或 EOR）

A modification of `OR` called *Exclusive-OR* (abbreviated either `XOR` or `EOR`) represents the way we normally use *or* in the real world. Its output is only true if one input or the other is true, but not both. The truth table for `XOR` is as shown in Table 4-13. Notice the difference between this table and Table 4-12: The output is 0 in the case where both inputs are 1.

> `OR` 的一种变体称为**异或**（Exclusive-OR，缩写为 `XOR` 或 `EOR`），它才真正对应于现实生活中我们通常使用“或者”的含义：当且仅当两个输入中有一个为真、但不同时为真时，输出才为真。`XOR` 的真值表见表 4-13。请注意它与表 4-12 的区别：当两个输入均为 `1` 时，输出为 `0`。

![Table 4-13: Exclusive OR (XOR) Operator Truth Table](images/table_4_13.png)

### Combining Boolean Expressions / 组合布尔表达式

The functions described earlier can also be combined arbitrarily to produce more complex logical conditions. For example, when searching the Web, you might enter “cheese AND (cheddar OR swiss) NOT wisconsin” into a search engine. In response, the search engine might return pages that contain the word *cheese* and the word *cheddar* or *swiss* (or both), but pages that do not contain the word *wisconsin*.

> 上述函数还可以任意组合，以构造更加复杂的逻辑条件。例如，在搜索网页时，你可能会在搜索引擎中输入 `cheese AND (cheddar OR swiss) NOT wisconsin`。搜索引擎据此返回的网页将包含 *cheese* 一词，同时包含 *cheddar* 或 *swiss*（或两者兼有），但不包含 *wisconsin* 一词。

Boolean functions are important because they are the building blocks of much of the circuitry within computer hardware. The functions are implemented as tiny *gates* that are designed to allow electrical energy to flow only to the output based on certain combinations of inputs as described by the truth tables for functions like `NOT`, `AND`, `OR`, and others. In networking, boolean logic is important for describing certain conditions and functions in the operation of networks. Boolean functions are also very important because they are used to set, clear, and mask strings of binary digits, which I will explore in the next section.

> 布尔函数之所以重要，是因为它们构成了计算机硬件中大量电路的基本砖石。这些函数被实现为微小的**逻辑门**（gates），它们按照 `NOT`、`AND`、`OR` 等函数的真值表，仅在满足特定输入组合时才允许电流流向输出端。在网络领域，布尔逻辑对于描述网络运行中的特定条件与功能至关重要；此外，布尔函数还用于对二进制位串进行置位、清零和掩码操作，我将在下一节对此展开探讨。

> **[Key Concept / 核心概念]**
>
> Boolean logic is a system that uses boolean functions to produce output based on varying conditions in input data. The most common boolean functions are as follows: `NOT`, which produces output that is the opposite of its input; `AND`, which is true only if all of its inputs are true; `OR`, which is true if any of its input is true; and `XOR`, which is true only if exactly one of its inputs is true (that is, if the inputs are different). These functions can be used in boolean logic expressions that represent conditional states for making decisions, and they can also be used for bit manipulation.
>
> 布尔逻辑是一种利用布尔函数根据输入数据的不同条件产生输出的体系。最常见的布尔函数包括：`NOT`（非），输出与输入相反；`AND`（与），仅当所有输入均为真时输出才为真；`OR`（或），只要任意一个输入为真输出即为真；以及 `XOR`（异或），仅当恰好有一个输入为真（即两个输入不同）时输出才为真。这些函数既可用于构成表示条件状态、辅助决策的布尔逻辑表达式，也可用于直接的位操作。

## Bit Masking (Setting, Clearing, and Inverting) Using Boolean Logical Functions / 使用布尔逻辑函数进行位掩码操作（置位、清零与取反）

The boolean functions `NOT`, `AND`, `OR`, and `XOR` describe different ways that logical expressions can be used to manipulate true and false values to represent both simple and complex decisions or conditions. However, these functions can also be used in a more mundane manner to allow the direct manipulation of binary data. This use of boolean logic is very important in a number of different applications in networking.

> 布尔函数 `NOT`、`AND`、`OR` 和 `XOR` 描述了逻辑表达式操作真、假值以表达简单或复杂决策与条件的不同方式。然而，这些函数还可以以一种更务实的方式直接用于操作二进制数据。布尔逻辑的这种用法在网络领域的诸多应用中都极为重要。

You should recall that when you give a bit a value you *set* the bit, and when you give it a value of 0, you *reset* or *clear* it. In some situations bits are handled individually and are set or cleared simply by assigning a 0 or 1 value to each bit. However, it is common to have large groups of bits that are used collectively to represent a great deal of information, whenever many bits need to be set or cleared at once. In this situation, the boolean functions come to the rescue.

> 你应当记得，将比特设为 1 称为**置位**（set），将其设为 0 则称为**复位**（reset）或**清零**（clear）。在某些场景下，比特是逐个处理的，只需直接为每个比特赋值为 0 或 1 即可完成置位或清零。但在更常见的情况下，大组比特会被集合在一起以表示大量信息，我们需要一次性对其中许多位同时置位或清零。在这种情形下，布尔函数便大显身手了。

### Setting Groups of Bits with OR / 使用 OR（或）运算批量置位

You can set bits en masse with the `OR` function. Recall that an `OR`’s output is true (equal to 1) if any of its inputs are true (equal to 1). Thus, if you `OR` a bit with a value known to be 1, the result will always be 1, no matter what the other value is. In contrast, if you `OR` with a 0, the original value, 1 or 0, is not changed.

> 你可以使用 `OR`（或）函数批量置位。回想一下，只要任意一个输入为真（等于 1），`OR` 的输出就为真（等于 1）。因此，如果将一个比特与已知的 `1` 进行 `OR` 运算，无论该比特原本的值是什么，结果永远是 `1`；反之，如果与 `0` 进行 `OR` 运算，原值（无论是 `1` 还是 `0`）都会保持不变。

By using a string with 0s and 1s in particular spots, you can set certain bits to 1 while leaving others unchanged. This procedure is comparable to how a painter masks areas that he does not want to be painted, using plastic or perhaps masking tape. Thus, the process is called *masking*. The string of digits used in the operation is called the *bit mask*, or simply the *mask*.

> 通过使用一个在特定位置排布了 0 和 1 的位串，你可以将某些特定比特置为 1，同时让其他比特保持原样。这一过程就像油漆工用塑料薄膜或遮蔽胶带遮盖住不想涂漆的区域一样，因此被称为**掩码操作**（masking），而运算中使用的那个数字位串则称为**位掩码**（bit mask），或简称**掩码**（mask）。

For example, suppose you have the 12-bit binary input number `101001011010`, and you want to set the middle six bits to be all ones. To do this, you `OR` the number with the 12-bit mask `000111111000`. Table 4-14 shows how this works with the changed bits in the result in bold—you simply `OR` each bit in the input with its corresponding bit in the mask:

> 例如，假设你有一个 12 位二进制输入数 `101001011010`，希望将中间的 6 位全部置为 1。为此，只需将该数与 12 位掩码 `000111111000` 进行按位 `OR` 运算。表 4-14 展示了具体过程（结果中发生变化的位以粗体标出）——你只需将输入的每一位与掩码中的对应位逐位执行 `OR` 运算即可：

![Table 4-14: Setting Bits Using an OR Bit Mask](images/table_4_14.png)

### Clearing Bits with AND / 使用 AND（与）运算清零位

To clear a certain pattern of bits, you perform a similar masking operation, but using the `AND` function instead. If you `AND` a bit with 0, it will clear it to 0, regardless of what the bit was before, while `AND`ing with 1 will leave the bit unchanged. For example, to clear the middle six bits in Table 4-14, you `AND` with the reverse bit mask, `111000000111`.

> 要清零特定模式的一组比特，可以执行类似的掩码操作，但改用 `AND`（与）函数。将任意比特与 `0` 进行 `AND` 运算，无论该位原本是什么值，都会将其清零为 `0`；而与 `1` 进行 `AND` 运算则会让该位保持不变。例如，要将表 4-14 中输入数的中间 6 位清零，只需将其与相反的位掩码 `111000000111` 进行按位 `AND` 运算。

Table 4-15 and Figure 4-3 show how a bit mask can be used to clear certain bits in a binary number while preserving others. Each 1 represents a “transparent” area that keeps the corresponding input bit value, while each 0 is a bit where the original value is to be cleared. After performing an `AND` on each bit pair, the first three and last three bits are preserved, while the middle six, since they were each `AND`ed with 0, are forced to 0 in the output.

> 表 4-15 和图 4-3 展示了如何利用位掩码将二进制数中的特定位清零、同时保留其他位。掩码中的每个 `1` 代表一个“透明”区域，会保留对应输入位的值；而每个 `0` 则表示要将原值清零的位置。对每一对位执行 `AND` 运算后，前 3 位和后 3 位得以保留，而中间 6 位由于分别与 `0` 做了 `AND` 运算，在输出中被强制置为 `0`。

![Figure 4-3: Clearing bits using an AND bit mask / 图 4-3：使用 AND 位掩码清零比特](images/fig_4_3.png)

*Figure 4-3: Clearing bits using an AND bit mask* — Applying a bit mask to an input binary number using the AND function clears to 0 all bits where the mask bit was 0 and leaves alone bits where the mask was 1.

> *图 4-3：使用 AND 位掩码清零比特* —— 使用 AND（与）函数对输入二进制数应用位掩码时，掩码位为 0 的所有位置均被清零为 0，而掩码位为 1 的位置则保持原值不变。

![Table 4-15: Clearing Bits Using an AND Bit Mask](images/table_4_15.png)

You can also look at this clearing function a different way. You are clearing the bits where the mask is a 0, and in so doing selecting the bits where the mask is a 1. Thus, `AND`ing with a bit mask essentially means that you keep the bits where the mask is a 1 and remove the bits where it is a 0.

> 你也可以从另一个角度来理解这种清零操作：你在清零掩码为 `0` 的那些位的同时，实际上也筛选出了掩码为 `1` 的那些位。因此，与位掩码做 `AND` 运算本质上意味着：保留掩码为 `1` 的位，去除掩码为 `0` 的位。

### Inverting Bits with XOR / 使用 XOR（异或）运算对位取反

There are also situations in which you want to *invert* some bits; that is, change a 1 value to a 0, or a 0 value to a 1. To do this, you use the `XOR` function. While this is not as intuitive as masking, if you refer to the `XOR` truth table (Table 4-13) you will see that if you `XOR` with a 1, the input value is flipped, while `XOR`ing with a 0 causes the input to be unchanged. To see how this works, use the same input example and invert the middle six bits, as shown in Table 4-16.

> 有时你还需要对某些比特进行**取反**（invert），即将 `1` 变为 `0`、将 `0` 变为 `1`。要实现这一点，可以使用 `XOR`（异或）函数。虽然这种方式不如置位和清零掩码那样直观，但查阅 `XOR` 真值表（表 4-13）就会发现：与 `1` 做 `XOR` 运算会使输入位翻转，而与 `0` 做 `XOR` 运算则会使输入位保持不变。为了直观看到其效果，我们仍用相同的输入示例，将其中的中间 6 位取反，结果如表 4-16 所示。

![Table 4-16: Inverting Bits Using an XOR Bit Mask](images/table_4_16.png)

In the world of networking, bit masking is most commonly used to manipulate addresses. In particular, masking is perhaps best known for its use in differentiating between the host and subnetwork (subnet) portions of Internet Protocol (IP) addresses, a process called *subnet masking* (see Chapter 18, which discusses IP subnet addressing).

> 在网络世界中，位掩码最常用于处理地址。特别是，掩码或许最著名的用途就是区分网际协议（IP）地址中的主机部分与子网（subnetwork/subnet）部分，这一过程称为**子网掩码划分**（subnet masking，详见第 18 章关于 IP 子网编址的讨论）。

> **[Note / 注]**
>
> Masks are often expressed in either hexadecimal or decimal notation for simplicity, as shown in the IP subnetting summary tables in Chapter 18. However, the masks are always applied in binary, as described previously. You should convert the mask to binary if you want to see exactly how the masking operation will work.
>
> 为简洁起见，掩码常以十六进制或十进制记法表示，正如第 18 章 IP 子网划分汇总表中所示。然而，如前所述，掩码在实际应用时始终是以二进制形式按位执行的。如果想确切看清掩码操作是如何起作用的，应当先将掩码转换为二进制。

> **[Key Concept / 核心概念]**
>
> The properties of the `OR` and `AND` boolean functions make them useful when certain bits of a data item need to be set (changed to 1) or cleared (changed to 0). This process is called *bit masking*. To set bits to 1, a mask is created and used in a bit-by-bit `OR` function with the input. When the mask has a value of 1, the bit is forced to a 1, while each 0 bit leaves the corresponding original bit unchanged. Similarly, a mask used with the `AND` function clears certain bits; each 1 bit in the mask leaves the original bit alone, while each 0 forces the output to 0. Finally, `XOR` can be used to invert selected bits using a mask.
>
> `OR`（或）和 `AND`（与）布尔函数的特性使其非常适合用于对数据项中的特定位进行置位（变为 1）或清零（变为 0），这一过程称为**位掩码操作**（bit masking）。要将某些位置为 1，需构造一个掩码并与输入执行按位 `OR` 运算：掩码中值为 1 的位会将对应位强制置为 1，而值为 0 的位则使原位保持不变。同理，将掩码与 `AND` 函数配合使用可清零特定位：掩码中的每个 1 会保留原位不变，每个 0 则将对应输出位强制清零为 0。最后，还可以利用掩码配合 `XOR`（异或）运算对选定的位进行取反。

# Part I-2: The Open Systems Interconnection (OSI) Reference Model / 第 I-2 部分：开放系统互连（OSI）参考模型

Models are useful because they help us understand difficult concepts and complicated systems. When it comes to networking, there are several models that are used to explain the roles played by various technologies and how they interact. Of these, the most popular and commonly used is the Open Systems Interconnection (OSI) Reference Model. The OSI Reference Model makes it easier for networks to be analyzed, designed, built, and rearranged, by allowing them to be considered as modular pieces that interact in predictable ways, rather than enormous, complex monoliths.

> 模型之所以有用，是因为它们能帮助我们理解晦涩的概念和复杂的系统。在网络领域，有多种模型被用来解释各类技术所扮演的角色以及它们之间的交互方式。其中，最受欢迎、应用最广泛的是开放系统互连（OSI）参考模型。OSI 参考模型使人们能够将网络视为以可预测方式相互作用的模块化组件，而非庞大复杂的整体，从而让网络更易于分析、设计、构建和重组。

You’ll find that it’s nearly impossible to read a lot about networking without encountering discussions that presume at least some knowledge of how the OSI Reference Model works. This is why I strongly advise that if you are new to the OSI Reference Model, you read this part carefully. While it is all arguably background material, this information will give you a foundation for understanding networks, as well as make the rest of the book easier to follow. If you are quite familiar with the OSI Reference Model, you may wish to skip this part or just skim through it.

> 你会发现，在大量阅读网络相关资料时，几乎不可能不遇到以读者至少对 OSI 参考模型的工作原理有一定了解为前提的讨论。正因如此，如果你是初次接触 OSI 参考模型，我强烈建议你仔细阅读本部分。尽管这些内容可以说都属于背景知识，但它们将为你理解网络打下坚实基础，并让你更轻松地读懂本书的其余部分。如果你已经对 OSI 参考模型相当熟悉，可以选择跳过本部分或仅作快速浏览。

This part is geared to a discussion of networks and internetworks in general, and not specifically to the TCP/IP protocol suite. Therefore, not all of the material in this section is directly relevant to learning about TCP/IP, although much of it is. You may also wish to refer to Part I-3, which includes a discussion of how the TCP/IP and OSI models compare.

> 本部分面向一般意义上的网络与互联网络展开讨论，并非专门针对 TCP/IP 协议族。因此，尽管本部分的大多数内容与学习 TCP/IP 直接相关，但并非全部如此。你也可以参考第 I-3 部分，其中包含对 TCP/IP 模型与 OSI 模型的对比讨论。

In this part, I describe the OSI Reference Model in detail. I begin with a discussion of some general concepts related to the OSI Reference Model and networking models overall. I then describe each of the seven layers of the OSI Reference Model. I conclude with a summary chapter that includes a useful analogy to help you understand how the reference model works to explain the interaction of networks on multiple levels. That chapter also presents a reference table of the layers and their respective functions.

> 在本部分中，我将详细介绍 OSI 参考模型。我首先探讨与 OSI 参考模型以及一般网络模型相关的一些通用概念，随后逐一介绍 OSI 参考模型的七个层次。最后，我将以一个总结章节收尾，其中包含一个很有用的类比，帮助你理解参考模型如何在多个层次上解释网络的交互，该章还提供了一份各层及其对应功能的参考对照表。

# Chapter 5: General OSI Reference Model Issues and Concepts / 第 5 章 OSI 参考模型的一般问题与概念

The idea behind the OSI Reference Model is to provide a framework for both designing networking systems and explaining how they work. As you read about networking, you will frequently find references to the various levels, or layers, of the OSI Reference Model. However, before I can properly discuss the actual OSI model layers, you need to understand the model as a whole.

> OSI 参考模型的核心理念在于提供一个既能用于设计网络系统、又能用于解释网络工作原理的框架。在阅读网络资料时，你会频繁看到对 OSI 参考模型各个层级（或称“层”）的引用。然而，在我能够恰当地讨论 OSI 模型的具体各层之前，你需要先从整体上理解这一模型。

In this chapter, I introduce the OSI Reference Model and provide some useful background information to help you understand it. I begin with a brief history of the model, including a look at its development and goals. I then introduce networking models in general terms, describing why they are beneficial and how they can best be used. The bulk of the chapter contains important OSI model concepts, which will help you begin to really understand the way model works, the terminology used to describe it, and how it can be of value in explaining the operation of networking technologies.

> 在本章中，我将介绍 OSI 参考模型并提供一些有助于理解它的背景知识。我首先简要回顾该模型的历史，包括它的发展历程与目标；接着从一般意义上介绍网络模型，说明它们的优势以及如何最佳地使用它们。本章的主体内容涵盖了 OSI 模型的重要概念，这些概念将帮助你真正开始理解该模型的运作方式、描述它所用的术语，以及它在解释网络技术运行机制方面的价值。

## History of the OSI Reference Model / OSI 参考模型的历史

A look at the origins of the OSI Reference Model takes us back to several issues related to standards and standards organizations that were discussed in Chapter 3. The idea behind the creation of networking standards is to define widely accepted ways of setting up networks and connecting them together. The OSI Reference Model represented an early attempt to get all of the various hardware and software manufacturers to agree on a framework for developing various networking technologies.

> 回溯 OSI 参考模型的起源，我们会重新触及第 3 章中讨论过的若干与标准及标准组织相关的问题。制定网络标准的初衷，在于定义广泛接受的组网与网络互联方法。OSI 参考模型代表了一次早期的尝试，旨在促使所有不同的硬件和软件厂商就开发各类网络技术的统一框架达成共识。

In the late 1970s, two projects began independently with the same goal: to define a unifying standard for the architecture of networking systems. One was administered by the International Organization for Standardization (ISO), while the other was undertaken by the International Telegraph and Telephone Consultative Committee, or CCITT (the abbreviation is from the French version of the name). These two international standards bodies each developed a document that defined similar networking models.

> 20 世纪 70 年代末，两个彼此独立的项目怀着相同的目标启动：为网络系统的体系结构定义一个统一的标准。其中一个项目由国际标准化组织（ISO）负责管理，另一个则由国际电报电话咨询委员会（CCITT，该缩写源自其法文名称）承担。这两个国际标准机构各自制定了一份定义相似网络模型的文档。

In 1983, these two documents were merged to form a standard called The Basic Reference Model for Open Systems Interconnection. That’s a mouthful, so the standard is usually referred to as the Open Systems Interconnection Reference Model, the OSI Reference Model, or even just the OSI model. It was published in 1984 by both the ISO, as standard ISO 7498, and the renamed CCITT (now called the Telecommunications Standardization Sector of the International Telecommunication Union or ITU-T) as standard X.200. (Incidentally, isn’t the new name for the CCITT much catchier than the old one? Just rolls off the old tongue, doesn’t it?)

> 1983 年，这两份文档合并为一项名为《开放系统互连基本参考模型》（The Basic Reference Model for Open Systems Interconnection）的标准。这个全称实在拗口，因此该标准通常被称为开放系统互连参考模型、OSI 参考模型，或者干脆简称 OSI 模型。它于 1984 年由 ISO（作为 ISO 7498 标准）与更名后的 CCITT（现称国际电信联盟电信标准化部门，即 ITU-T，作为 X.200 标准）共同发布。（顺便一提，CCITT 的新名字岂不是比旧名字顺口多了？念起来真是朗朗上口，不是吗？）

One interesting aspect of the history of the OSI Reference Model is that the original objective was not to create a model primarily for educational purposes, even though many people today think that this was the case. It was intended to serve as the foundation for the establishment of a widely adopted suite of protocols that would be used by international internetworks—basically, what the Internet became. This was called, unsurprisingly, the OSI protocol suite.

> OSI 参考模型历史上一个颇为有趣的事实是，尽管如今许多人认为它最初主要是为了教学目的而创建的，但其实并非如此。它原本的意图是作为建立一套广泛采用的协议族的基础，供国际互联网络使用——基本上就是后来互联网（Internet）所成为的样子。不出所料，这套协议族被称为 OSI 协议族。

However, things didn’t quite work out as planned. The rise in popularity of the Internet and its TCP/IP protocols met the OSI protocol suite head on, and in a nutshell, TCP/IP won. Some of the OSI protocols were implemented, but as a whole, the OSI protocols lost out to TCP/IP when the Internet started to grow.

> 然而，事情的发展并未完全如计划所愿。互联网及其 TCP/IP 协议的普及浪潮与 OSI 协议族迎面相撞；简而言之，TCP/IP 胜出了。虽然部分 OSI 协议得到了实现，但随着互联网开始蓬勃发展，从整体上看，OSI 协议最终输给了 TCP/IP。

The OSI model itself, however, found a home as a device for explaining the operation of not just the OSI protocols, but networking in general. It’s used widely as an educational tool—much as I use it myself—and it’s also used to help describe interactions between the components of other protocol suites and even hardware devices. Although most technologies were not designed specifically to meet the dictates of the OSI model, many are described in terms of how they fit into its layers. This includes networking protocols, software applications, and even different types of hardware devices, such as switches and routers. The model is also useful to those who develop software and hardware products because it clarifies the roles performed by each of the components in a networking system.

> 不过，OSI 模型本身却找到了自己的归宿——成为一种不仅用来解释 OSI 协议、更用来解释一般网络运作机制的工具。它被广泛用作教学工具（正如我本人所做的那样），同时也用于描述其他协议族各组件之间乃至硬件设备之间的交互。尽管大多数技术并非专门为遵循 OSI 模型的规定而设计，但人们仍常根据它们如何对应到 OSI 模型的各个层次来进行描述，这涵盖了网络协议、软件应用程序，甚至交换机和路由器等各类硬件设备。对于软硬件产品开发者而言，该模型也同样大有裨益，因为它厘清了网络系统中各个组件所承担的角色。

> **[Key Concept / 核心概念]**
>
> The Open Systems Interconnection Reference Model (OSI Reference Model or OSI model) was originally created as the basis for designing a universal set of protocols called the OSI protocol suite. This suite never achieved widespread success, but the model became a very useful tool for both education and development. The model defines a set of layers and a number of concepts for their use that make understanding networks easier.
>
> 开放系统互连参考模型（OSI 参考模型或 OSI 模型）最初是作为设计一套通用协议（即 OSI 协议族）的基础而创建的。该协议族从未获得广泛的成功，但这一模型本身却成为了教学与开发两方面都极为有用的工具。该模型定义了一系列层次以及若干用于运用这些层次的概念，从而使网络更易于理解。

## General Reference Model Issues / 参考模型的一般问题

Let’s discuss some of the basic issues related to reference models. In part, I want to explain why I place so much emphasis on the OSI model, even going so far as to build much of this book’s organization around this model and its layers. I also want you to understand why the model is important, and how it benefits networking not only on a conceptual level, but in reality.

> 下面我们来讨论一些与参考模型相关的基本问题。一方面，我想解释为什么我如此重视 OSI 模型，甚至围绕该模型及其层次来构建本书的大部分组织结构；另一方面，我也希望你理解为什么这一模型如此重要，以及它不仅在概念层面上、更在现实世界中如何造福于网络领域。

In the topics that follow, I describe several issues that relate to reference models in general terms, and of course, to the OSI Reference Model specifically. I begin with an overview of why networking models are beneficial and why it is important for you to understand how the OSI model works. I then talk about how best to use the model and contrast it with some “real-world” network architectures and protocol stacks.

> 在接下来的小节中，我将阐述若干与一般参考模型相关的议题，当然也会具体聚焦于 OSI 参考模型。我首先概述网络模型为何有益，以及理解 OSI 模型的工作原理为何对你至关重要；接着讨论如何最佳地使用这一模型，并将其与一些“现实世界”中的网络架构和协议栈进行对比。

### The Benefits of Networking Models / 网络模型的优势

Networking is complicated, and special pains must be taken to try to simplify it. One of the ways in which networking technology is made easier to understand is by splitting it into pieces, each of which plays a particular role or is responsible for a specific job or function.

> 网络技术非常复杂，必须下一番苦功夫来设法简化它。让网络技术更易于理解的方法之一，就是将其拆分为若干部分，每一部分各自扮演特定角色，或负责一项特定的任务或功能。

However, if this is to be done, you must have a way of ensuring that these various pieces can interoperate; that is, each must know what is expected of it and also what it can expect from the other pieces. This is one of the important roles of networking models. They split the multitude of tasks required to implement modern networks into smaller chunks that can be more easily managed. Just as importantly, they establish “walls” between those pieces and rules for passing information over those walls.

> 然而，如果要这样做，就必须有一种机制来确保这些不同部分能够协同工作——也就是说，每一部分都必须清楚外界对它的期望，同时也清楚它可以从其他部分得到什么。这正是网络模型的重要作用之一。它们将实现现代网络所需的繁杂任务拆分为更易于管理的较小模块；同样重要的是，它们在这些模块之间建立起“隔离墙”，并制定跨越这些墙传递信息的规则。

A good analogy of a networking model is that of an assembly line at a manufacturer. No company attempts to have one person build an entire car; even if the company did, it wouldn’t expect that individual to be able to learn how to do it all at once. The division of labor offers several advantages to a company that builds a complex product, such as an automobile. Generally speaking, these include the following:

> 制造业中的装配流水线是对网络模型的一个绝佳类比。没有任何公司会试图让一个人造出一整辆汽车；即便有，公司也不会指望这个人能一下子学会所有的工序。对于制造汽车这类复杂产品的公司而言，分工协作能够带来多项优势。总体而言，这些优势包括：

**Training and Documentation** It is easier to explain how to build a complex system by breaking the process into smaller parts. Training can be done for a specific job without everyone needing to know how everything else works.

> **培训与文档编写** 将复杂系统的构建过程拆分为更小的部分，可以更容易地解释如何建造它。培训可以针对某项具体工作展开，而不必让每个人都了解其他所有环节的工作原理。

**Specialization** If everyone is responsible for doing every job, no one gets enough experience to become an expert at anything. Through specialization, certain individuals develop expertise at particular jobs.

> **专业化** 如果每个人都要负责每一项工作，那么任何人都无法积累足够的经验成为某一领域的专家。通过专业化分工，特定人员能够在特定工作上练就专长。

**Easier Design Modification and Enhancement** By separating the automobile into systems as well as the particular jobs required to build those systems, you can make changes in the future more easily. Without such divisions, it would be much more difficult to determine what the impact might be of a change, which would serve as a disincentive for innovation.

> **更易于修改与增强设计** 将汽车划分为各个子系统以及构建这些子系统所需的具体工序后，日后进行改动会更加容易。如果没有这种划分，就很难评估某项改动可能带来的影响，这反过来会抑制创新。

**Modularity** This is related to each of the previous items. If the automobile’s systems and manufacturing steps are broken down according to a sensible architecture or model, it becomes easier to interchange parts and procedures between vehicles. This saves time and money.

> **模块化** 这一点与前述各项都密切相关。如果汽车的各个系统和制造步骤是按照合理的架构或模型进行划分的，那么在不同车型之间互换零部件和工序就会变得更加容易，从而节省时间和成本。

Networking models yield very similar benefits to the networking world. They represent a framework for dividing up the tasks needed to implement a network by splitting the work into different levels, or layers. Hardware and software running on each layer are responsible for interacting with corresponding hardware and software that are running on other devices on the same layer. The responsibilities of each hardware or software element are defined in part by specifically dividing lines between the layers.

> 网络模型为网络世界带来了极为相似的好处。它们构成了一个框架，通过将工作划分到不同的层级（即“层”）来分解实现网络所需的各项任务。运行在每一层的硬件和软件，负责与其他设备上运行在同一层的对应硬件和软件进行交互。每个硬件或软件元素的职责，在很大程度上正是通过层与层之间明确的界线来界定的。

As a result, you get all of the benefits listed in the previous points: easier training, specialized capabilities at each layer, improved capabilities for modification, and modularity. Modularity is particularly important, because it allows you to interchange technologies that run at different layers. While no one would try to build a vehicle that is partly a compact sedan, partly an SUV, and partly a motorcycle, there are situations in networking for which you may want to do something surprisingly similar to this. Networking models help make this possible.

> 由此，你便获得了前述各项优势：更便捷的培训、每一层的专业化能力、更强的可修改性以及模块化。模块化尤为重要，因为它允许你互换运行在不同层次上的技术。虽然没人会试图造出一辆一部分是紧凑型轿车、一部分是 SUV、一部分又是摩托车的汽车，但在网络领域，某些场景下你可能恰恰希望做一件与此惊人相似的事情。网络模型让这一切成为可能。

> **[Key Concept / 核心概念]**
>
> Networking models such as the OSI Reference Model provide a framework for breaking down complex internetworks into components that can more easily be understood and utilized. The model defines networking functions not as a large, complicated whole, but as a set of layered, modular components, each of which is responsible for a particular function. The result is better comprehension of network operations, improved performance and functionality, easier design and development, and the ability to combine different components in a way that’s best suited to the needs of the network.
>
> 诸如 OSI 参考模型这样的网络模型提供了一个框架，可将复杂的互联网络分解为更易于理解和使用的组件。该模型并非将网络功能定义为一个庞大复杂的整体，而是定义为一组分层的模块化组件，每个组件各司其职。其结果是人们对网络运行机制的理解更加清晰，网络的性能与功能得以提升，设计与开发更加简便，并且能够以最契合网络需求的方式自由组合不同的组件。

### Why Understanding the OSI Reference Model Is Important to You / 为什么理解 OSI 参考模型对你很重要

A lot of networking books and other resources gloss over the OSI Reference Model or relegate it to the back pages of a hard-to-find appendix. The reason usually stated for this is that the OSI model is “too theoretical” and “doesn’t apply to modern networking protocols like TCP/IP.”

> 许多网络书籍和其他资料对 OSI 参考模型一笔带过，或者将其打发到书末难以翻找的附录里。通常给出的理由是，OSI 模型“过于理论化”，而且“不适用于 TCP/IP 等现代网络协议”。

This is a misguided notion. While it is certainly true that the OSI model is primarily theoretical, and that networking protocols aren’t always designed to fit strictly within the confines of their layers, it’s not true that the OSI model has little applicability to the real world. In fact, it is difficult to read about networking technology today without seeing references to the OSI model and its layers, because the model’s structure helps to frame discussions of protocols and contrast various technologies.

> 这是一种误导性的观点。诚然，OSI 模型本质上偏重理论，而且网络协议也并非总是严格按照其层次边界来设计的，但说 OSI 模型在现实世界中没什么适用性却并不符合事实。实际上，如今阅读网络技术资料时，你几乎不可能不看到对 OSI 模型及其各层的引用，因为该模型的结构有助于为协议讨论搭建框架，并便于对比不同的技术。

For example, the OSI Reference Model provides the basis for understanding how technologies like Ethernet and HomePNA are similar; it explains how a PC can communicate using any of several different sets of protocols, even simultaneously; it is an important part of understanding the differences between interconnection devices such as repeaters, hubs, bridges, switches, and routers; and it also explains how many WAN technologies interoperate.

> 例如，OSI 参考模型为理解以太网（Ethernet）和 HomePNA 等技术之间的相似之处提供了基础；它解释了一台 PC 如何能够使用若干套不同协议中的任意一套（甚至同时使用多套）进行通信；它是理解中继器、集线器、网桥、交换机和路由器等互联设备之间差异的重要组成部分；同时，它还解释了许多广域网（WAN）技术是如何协同工作的。

Far from being obsolete, the OSI model layers are now showing up more than ever in discussions of technology. In fact, some protocols are even named specifically in terms of their place in the OSI Reference Model! For an example, consider the Layer Two Tunneling Protocol. Also, switches are now commonly categorized as layer 2, layer 3, or even higher-layer switches.

> OSI 模型的层次远未过时，如今在技术讨论中出现的频率反而比以往任何时候都高。事实上，有些协议甚至直接根据它们在 OSI 参考模型中的位置来命名！举个例子，想想第二层隧道协议（Layer Two Tunneling Protocol，L2TP）。此外，交换机如今也普遍按第 2 层交换机、第 3 层交换机甚至更高层交换机来分类。

In theoretical discussions, the OSI Reference Model helps you to understand how networks and network protocols function in the real world. It also helps you to figure out which protocols and devices can interact with each other. So I encourage you to read on. It’s time well spent.

> 在理论探讨中，OSI 参考模型有助于你理解网络和网络协议在现实世界中如何运作，也能帮助你弄清哪些协议和设备可以相互交互。因此，我鼓励你继续读下去——花在这上面的时间绝对物有所值。

> **[Key Concept / 核心概念]**
>
> While many people scoff at the notion of studying the OSI Reference Model, understanding it is very helpful in making sense of networking protocols and technologies. The model is theoretical, but its concepts are employed regularly to describe the operation of real-world networks.
>
> 尽管许多人对学习 OSI 参考模型嗤之以鼻，但理解它对于弄懂各类网络协议与技术大有裨益。这一模型固然是理论性的，但它的概念在日常中被频繁用来描述现实世界的网络运作。

### How to Use the OSI Reference Model / 如何使用 OSI 参考模型

Although some people tend to downplay the OSI model too much, others go to the opposite extreme. They use it too much, overanalyzing and trying to use it in a way that was never intended.

> 虽然有些人往往过度贬低 OSI 模型，但另一些人却走向了另一个极端：他们过度使用该模型，对其进行过度剖析，并试图以它原本从未打算支持的方式去套用它。

The most common mistake is made when attempting to try to “make everything fit” into the layered structure of the OSI model. I must confess to falling into this trap myself on occasion. When I first started laying out the structure of this book, I wanted to organize everything based on where it fell in terms of OSI model layers. I quickly discovered that this was like attempting to put pegs of various shapes into a board containing only round holes. I had to change my approach. I ended up organizing it based on the OSI layers where it made sense and using a different structure where it did not.

> 最常见的错误就是试图“让一切都严丝合缝地塞进”OSI 模型的分层结构中。我必须坦白，我自己偶尔也会掉进这个陷阱。当初我刚开始规划本书结构时，曾想把所有内容都按照它们在 OSI 模型中所处的层次来组织。但我很快发现，这就像试图把各种形状的木钉硬塞进一块只有圆孔的木板里一样。我不得不改变做法：最终在合理的地方按 OSI 层次来组织内容，而在不合理的地方则采用其他结构。

Learn from my experience. A simple rule of thumb is this: Refer to the OSI Reference Model if it helps you make sense of technologies and understand how they work; don’t use it if it makes things more complicated. In particular, bear the following in mind:

> 请汲取我的经验教训。一条简单的经验法则是：如果 OSI 参考模型能帮助你理清技术脉络、理解其工作原理，就参考它；如果它反而把事情弄得更复杂，就不要强行套用。具体而言，请牢记以下几点：

- It can be very hard to figure out where some technologies fall within the model. Many protocols were designed without the OSI model in mind, and they may not fall neatly into one layer or another. Some overlap two or more layers; other protocol suites may have two protocols that share a layer.

> - 要确定某些技术究竟归属于模型中的哪一层可能会非常困难。许多协议在设计时根本没有考虑 OSI 模型，因此未必能工整地落入某一特定层次。有些协议跨越两层甚至更多层；另一些协议族则可能有两个协议共享同一层。

- The boundaries between the upper layers (session, presentation, and application) get particularly fuzzy. Some protocols are clearly designed to fit on one of these layers, while others may overlap all three. This is one reason why I do not categorize higher-level protocols by layer. (The OSI Reference Model was designed to account for the fact that differentiating between these layers might not make sense.)

> - 高层（会话层、表示层和应用层）之间的界线尤其模糊。有些协议显然是为其中某一层设计的，而另一些协议则可能同时跨越这三层。这也是我不按层次对高层协议进行分类的原因之一。（OSI 参考模型本身在设计时也考虑到了区分这几层可能并无意义的情况。）

- The OSI Reference Model was designed primarily with LANs in mind. WAN technologies often fit very poorly into the model, with a lot of overlapping and partial layer coverage. However, it’s still useful in most cases to look at these protocols in terms of their approximate fit in the OSI model, since parts of WAN technologies are sometimes interchanged.

> - OSI 参考模型在设计时主要面向的是局域网（LAN）。广域网（WAN）技术往往与该模型契合得非常差，存在大量层次重叠以及仅覆盖某一层部分功能的情况。不过，由于广域网技术的某些部分有时会相互替换，在大多数情况下，从它们在 OSI 模型中的大致对应位置来审视这些协议仍然是有价值的。

- The people who design products don’t generally worry about ensuring that their latest inventions implement only specific layers of the model. Thus, sometimes new products come out that break the rules and implement functions across more than one layer, which used to be done by multiple devices at the individual layers. This is usually progress—a good thing!

> - 产品设计者通常不会费心去确保他们的最新发明只实现模型中的某几个特定层次。因此，有时问世的新产品会打破常规，跨越多层实现某些功能——而这些功能过去是由分别处于不同层次的多个设备来完成的。这通常意味着进步，是件好事！

Finally, an observation: I have noticed that people learning about networking—especially those trying to memorize easy answers to difficult questions so they can pass exams—often ask, “At what layer does this piece of hardware operate?” The problem here is not the answer but rather the question, which is simplistic. With the exception of simple physical devices such as connectors and cables, pretty much all networking devices operate at many layers. While a router, for example, is usually associated with layer 3, it has two or more device interfaces that implement layers 2 and 1. A better question is what is the highest layer at which a device functions?

> 最后分享一点观察：我注意到，学习网络的人——尤其是那些为了通过考试而试图死记硬背难题“简单答案”的人——常常会问：“这个硬件设备工作在哪一层？”这里的问题并不在于答案，而在于问题本身过于简单化了。除了连接器和线缆这类简单的物理器件之外，几乎所有网络设备都同时工作在多个层次上。例如，尽管路由器通常与第 3 层联系在一起，但它拥有两个或更多实现第 2 层和第 1 层功能的设备接口。一个更好的提问方式是：该设备发挥作用的最高层次是哪一层？

The bottom line is that the OSI Reference Model is a tool. If you use it wisely, it can be immensely helpful to you. Just remember not to be too inflexible in how you apply it, and you’ll be fine.

> 归根结底，OSI 参考模型是一件工具。如果运用得当，它能为你提供莫大的帮助。只要记住在应用它时不要过于死板教条，就不会出问题。

> **[Key Concept / 核心概念]**
>
> It is just as much a mistake to assign too much importance to the OSI Reference Model as too little. While the model defines a framework for understanding networks, not all networking components, protocols, and technologies will necessarily fall into the model’s strict layering architecture. There are cases in which trying to use the model to describe certain concepts can lead to less clarity rather than more. You should remember that the OSI model is a tool and should be used accordingly.
>
> 过度夸大 OSI 参考模型的重要性，与过度轻视它一样，都是错误的。尽管该模型为理解网络定义了一个框架，但并非所有网络组件、协议和技术都必然严格落入该模型的分层架构之中。在某些情况下，强行用该模型去描述特定概念，反而会降低而非提升清晰度。你应当记住，OSI 模型只是一种工具，应当把它当作工具来灵活使用。

### Other Network Architectures and Protocol Stacks / 其他网络架构与协议栈

The OSI Reference Model is not the only model used to describe the structure of networks; several other models and systems are used to describe various sets of networking technologies that work together. These don’t generally describe theoretical models, but rather groupings of protocols that are actively used in actual networks. They are, therefore, more often called networking architectures and protocol suites than models.

> OSI 参考模型并非唯一用于描述网络结构的模型；还有其他若干模型和体系被用来描述协同工作的各类网络技术集合。这些体系通常描述的不是理论模型，而是实际网络中正在积极使用的协议组合。因此，人们更常称它们为“网络架构”和“协议族”，而非“模型”。

As you just saw, many technologies and protocols don’t “fit” well into the specific layers used in the OSI model. Similarly, most of the protocol suites used in the real world don’t fit the OSI model exactly. This happens, of course, because they were developed independently of the OSI model. Still, most of these architectures and suites still use layers—they are just different from the ones that the OSI model uses.

> 正如你刚刚看到的，许多技术和协议并不能很好地“套入”OSI 模型所划分的具体层次中。同样地，现实世界中使用的大多数协议族也并不完全吻合 OSI 模型。这当然是因为它们都是独立于 OSI 模型开发出来的。即便如此，这些架构和协议族中的大多数依然采用了分层思想——只是它们所划分的层次与 OSI 模型有所不同罢了。

Since the OSI model is referenced so often, it can be very helpful in making sense of other architectures and even comparing them. Regardless of what the individual layers and technologies are called, networking protocol suites all try to accomplish the same goals in implementing a network. Thus, even though the layers are not the same, they are often comparable.

> 由于 OSI 模型被引用得如此频繁，它在帮助我们理解其他架构乃至对它们进行比较方面非常有用。无论各个层次和技术叫什么名字，所有网络协议族在实现网络时试图达成的目标都是相同的。因此，即使它们的层次划分不尽相同，彼此之间也往往具有可比性。

In the case of TCP/IP, a special model called the DoD (Department of Defense) model or TCP/IP model is usually used in discussions of the suite (see Chapter 8). This model has many similarities to the OSI model, but also some important differences. In other areas in the field of networking, still other models are used, such as the IEEE 802 networking architecture model. These, too, are similar in some ways to the OSI model, but they have their own unique characteristics.

> 以 TCP/IP 为例，在讨论该协议族时，通常会使用一种被称为国防部（DoD）模型或 TCP/IP 模型的专用模型（参见第 8 章）。该模型与 OSI 模型有许多相似之处，但也存在一些重要差异。在网络领域的其他分支中，还会用到其他模型，例如 IEEE 802 网络架构模型。这些模型在某些方面也与 OSI 模型相似，但各自都具有独特的特征。

Even within the scope of some individual specific technologies, you can see a layered structure of related protocols. There are technologies that are generally considered to implement a single level of the OSI model, even though they actually have portions that overlap several OSI layers; examples include Ethernet and Asynchronous Transfer Mode (ATM). In fact, some protocols even have subprotocols that are layered within the confines of what is considered a single layer under OSI. A good example is the TCP/IP Point-to-Point Protocol (PPP), which, despite the name, is not a single protocol but a protocol suite unto itself (see Part II-1).

> 甚至在某些单项具体技术的内部，你也能看到相关协议的分层结构。有些技术通常被认为只实现了 OSI 模型的某一个层次，尽管它们实际上包含跨越多个 OSI 层次的部分，例如以太网和异步传输模式（ATM）。事实上，有些协议甚至在 OSI 所定义的单一层次范围之内，还包含进一步分层的子协议。TCP/IP 的点对点协议（PPP）就是一个很好的例子：尽管从名称上看似乎只是单个协议，但它本身其实就是一个完整的协议族（参见第 II-1 部分）。

## Key OSI Reference Model Concepts / OSI 参考模型的核心概念

The OSI Reference Model is valuable as a tool for explaining how networks function, and for describing the relationships between different networking technologies and protocols. To accomplish this, the model relies on a number of important concepts and terms, which I’ll discuss in the following sections.

> OSI 参考模型作为一种工具，其价值在于解释网络的运作方式以及描述不同网络技术与协议之间的关系。为实现这一目的，该模型依托了一系列重要的概念与术语，我将在接下来的各节中逐一讨论。

I’ll begin with a discussion of how the model uses layers. This is perhaps the single most important of all model concepts. I then talk about some of the notation and jargon you are likely to see in general discussions of the model. I define in more detail what interfaces and protocols are in the context of the model. I then explain the important concept of data encapsulation and the terminology used to refer to messages in the OSI Reference Model: protocol data units (PDUs) and service data units (SDUs). Finally, I connect most of the preceding issues by describing how the various layers work to handle the routing of messages on a theoretical basis.

> 我首先探讨该模型如何使用“层”——这或许是所有模型概念中最为重要的一点。接着，我将介绍在有关该模型的一般性讨论中你可能会遇到的一些记法与专业术语；然后在该模型的语境下更详细地界定“接口”和“协议”的含义；随后解释“数据封装”这一重要概念，以及 OSI 参考模型中用来指代报文的术语：协议数据单元（PDU）和服务数据单元（SDU）。最后，我将通过从理论上描述各层如何协同处理报文路由，把前面讨论的大部分内容串联起来。

### OSI Reference Model Networking Layers, Sublayers, and Layer Groupings / OSI 参考模型的网络层次、子层与层次分组

The most important OSI Reference Model concept is that of networking layers. It’s not an exaggeration to say that layers are really the heart of the OSI model—the entire point of the model is to separate networking into distinct functions that operate at different levels. Each layer is responsible for performing a specific task or set of tasks and dealing with the layers above and below it.

> OSI 参考模型中最核心的概念就是“网络层次”。毫不夸张地说，层次确实是 OSI 模型的心脏——该模型的全部意义就在于将网络划分为运行在不同层级上的独立功能。每一层都负责执行一项或一组特定任务，并与紧邻其上和其下的层次打交道。

The OSI Reference Model is composed of seven conceptual layers, each of which is assigned a number from 1 to 7. The layer number represents the position of the layer in the model as a whole, and indicates how close the layer is to the actual hardware used to implement a network. The first and lowest layer is the physical layer, which is where low-level signaling and hardware are implemented. The seventh and highest layer is the application layer, which deals with high-level applications employed by users: both end users and the operating system software.

> OSI 参考模型由七个概念层次组成，每层分别被赋予从 1 到 7 的编号。层号代表该层在整个模型中的位置，并表明该层与实现网络所用的实际硬件之间的接近程度。第 1 层也是最底层，称为物理层（physical layer），负责实现底层信号传输和硬件功能。第 7 层也是最高层，称为应用层（application layer），负责处理用户所使用的高层应用程序——这里的用户既包括最终用户，也包括操作系统软件。

You can see that as you proceed from the first layer to the seventh, you move up the layer stack and, in so doing, increase your level of abstraction. This means that the higher a layer is in the stack, the more it deals with logical concepts and software, and the less it deals with the hardware of a network and the nuts and bolts of making it work. The first layer is the most concrete, because it deals with the actual hardware of networks and the specific methods of sending bits from one device to another. It is the domain of hardware engineers and signaling experts. The second layer is a bit more abstract but still deals with signaling and hardware. As you proceed through the third, fourth, and subsequent layers, the technologies at those layers become increasingly abstract. By the time you reach the seventh layer, you are no longer dealing with hardware or even operating system concepts very much; you are in the realm of the user and high-level programs that rely on lower levels to do the “heavy lifting” for them.

> 你可以看到，随着你从第 1 层推进到第 7 层，你在层次栈中不断上移，抽象程度也随之提高。这意味着某层在栈中的位置越高，它就越多地与逻辑概念和软件打交道，而越少涉及网络硬件以及维持其运转的具体底层细节。第 1 层最为具体，因为它处理的是实际的网络硬件以及将比特从一个设备发送到另一个设备的具体方法，这是硬件工程师和信号专家的领域。第 2 层略微抽象一些，但仍涉及信号传输与硬件。随着你依次经过第 3 层、第 4 层及后续各层，这些层次上的技术变得越来越抽象。到了第 7 层时，你几乎不再与硬件甚至操作系统概念打交道，而是进入了用户以及依赖底层代为完成“繁重基础工作”的高层程序的世界。

The OSI Reference Model does not formally assign any relationship between groups of adjacent layers. However, to help explain how the layers work, it is common to categorize them into two layer groupings:

> OSI 参考模型并未正式规定相邻层次组之间的任何归属关系。然而，为了便于解释各层的工作方式，人们通常将它们归类为两个层次分组：

**Lower Layers (Layers 1, 2, 3, and 4)** As shown in Figure 5-1, the lower layers of the model—physical, data link, network, and transport—are primarily concerned with the formatting, encoding, and transmission of data over the network. They don’t care that much about what the data is or what it is being used for; instead, they just want to know about moving it around. They are implemented in both hardware and software, with the transition from hardware to software occurring as you proceed up from layer 1 to layer 4.

> **底层（第 1、2、3 和 4 层）** 如图 5-1 所示，模型的底层——物理层、数据链路层、网络层和传输层——主要关注数据在网络上的格式化、编码与传输。它们并不怎么关心数据究竟是什么或作何用途，而只关心如何将数据搬运到位。这些层次由硬件和软件共同实现，并且随着从第 1 层向第 4 层上移，实现方式逐渐从硬件过渡到软件。

**Upper Layers (Layers 5, 6, and 7)** The higher layers of the model—session, presentation, and application—are concerned primarily with interacting with the user and implementing the applications that run over the network. The protocols that run at higher layers are less concerned with the low-level details of how data gets sent from one place to another; they rely on the lower layers to deliver the data. These layers are almost always implemented as software running on a computer or other hardware device.

> **高层（第 5、6 和 7 层）** 模型的高层——会话层、表示层和应用层——主要关注与用户交互以及实现运行在网络之上的应用程序。运行在较高层次上的协议不太关心数据如何从一处发送到另一处的底层细节，而是依赖底层来完成数据投递。这些层次几乎总是以运行在计算机或其他硬件设备上的软件形式来实现。

There are some people who would not necessarily agree with how I have chosen to divide the layers in Figure 5-1. In particular, valid arguments can be made for including the transport layer in the upper layer group, since it is usually implemented as software and is fairly abstract. I place it in the lower layer group because its primary job is still providing services to higher layers for moving data. Really, layer 4 is somewhat of a transition zone and is hard to categorize. Figure 5-1 indicates the special position of layer 4 in the stack.

> 有些人未必会赞同我在图 5-1 中划分层次的方式。特别是，将传输层划入高层分组也有充分的理由，因为它通常以软件形式实现且相当抽象。我将它放在底层分组中，是因为它的主要职责仍然是为更高层提供搬运数据的服务。实际上，第 4 层有点像一个过渡地带，很难一刀切地归类。图 5-1 标示出了第 4 层在协议栈中的特殊位置。

> **[Key Concept / 核心概念]**
>
> The most fundamental concept in the OSI Reference Model is the division of networking functions into a set of layers, from layer 1 at the bottom to layer 7 at the top. As you go up the layer stack, you move away from concrete, hardware-specific functions to ones that are increasingly abstract, until you reach the realm of user applications at layer 7. The seven layers are sometimes divided into groupings: the lower layers (1 through 3) and the upper layers (4 through 7). There is some disagreement on whether layer 4 is a lower or upper layer.
>
> OSI 参考模型中最根本的概念，是将网络功能划分为一组层次，从最底部的第 1 层一直到最顶部的第 7 层。随着沿层次栈向上移动，你会从具体的、与特定硬件相关的功能逐步转向越来越抽象的功能，直至在第 7 层进入用户应用程序的领域。这七个层次有时会被划分为两个分组：底层（第 1 至第 3 层）和高层（第 4 至第 7 层）。关于第 4 层究竟属于底层还是高层，业内存在一定分歧。

![Figure 5-1: OSI Reference Model layers / 图 5-1：OSI 参考模型的层次结构](images/fig_5_1.png)

Figure 5-1: OSI Reference Model layers The OSI Reference Model divides networking functions into a stack of seven layers, numbered 1 through 7 from the bottom up, and sometimes divided into two layer groupings—the lower layers and the upper layers.

> 图 5-1：OSI 参考模型的层次结构。OSI 参考模型将网络功能划分为一个由七层组成的栈，自底向上编号为 1 到 7，有时又分为两个层次分组——底层和高层。

There are also certain OSI layers that have natural relationships to each other. The physical and data link layers, in particular, are closely related. For example, most people talk about Ethernet as a layer 2 technology, but Ethernet specifications really deal with both layer 2 and layer 1. Similarly, layers 3 and 4 are often related; protocol suites are often designed so that layer 3 and 4 protocols work together. Good examples are TCP and IP in the TCP/IP protocol suite, and IPX and SPX in the Novell suite.

> 某些 OSI 层次之间还存在着天然的联系。尤其是物理层与数据链路层关系极为紧密。例如，大多数人把以太网称作第 2 层技术，但以太网规范实际上同时涉及第 2 层和第 1 层。类似地，第 3 层和第 4 层也常常彼此关联；协议族的设计往往让第 3 层和第 4 层协议协同工作，TCP/IP 协议族中的 TCP 与 IP，以及 Novell 协议族中的 IPX 与 SPX，都是很好的例子。

In some areas, the layers are so closely related that the lines between them become blurry. This is particularly the case when looking at the higher layers; many technologies implement two or even all three of these layers, which is another reason why I feel they best belong in a group together. One important reason why the distinctions between layers 5 through 7 are blurry is that the TCP/IP protocols are based on the TCP/IP model (covered in Chapter 8), which combines the functions of layers 5 through 7 in a single, thick layer.

> 在某些领域，各层之间的联系紧密到使它们彼此的界线变得模糊。观察较高层次时尤其如此：许多技术会同时实现其中两层甚至全部三层，这也是我认为它们最适合归为同一组的另一个原因。第 5 至第 7 层之间界线模糊的一个重要原因在于，TCP/IP 协议基于 TCP/IP 模型（将在第 8 章介绍），而该模型将第 5 至第 7 层的功能合并到了一个单独的“厚层”之中。

> **[Key Concept / 核心概念]**
>
> The four lower layers of the OSI model are most often discussed individually, because the boundaries between them are reasonably clear-cut. In contrast, the lines between the session, presentation, and application layers are somewhat blurry. As a result, sometimes protocols span two or even all three of these layers; this is especially true of TCP/IP application protocols, since the TCP/IP model treats layers 5 through 7 as a single layer.
>
> OSI 模型的底四层最常被单独拿出来讨论，因为它们之间的边界相对清晰。相比之下，会话层、表示层和应用层之间的界线则颇为模糊。因此，协议有时会跨越其中两层甚至全部三层；对于 TCP/IP 应用层协议而言尤其如此，因为 TCP/IP 模型将第 5 至第 7 层视为单一的一层。

Finally, note that some OSI Reference Model layers are further divided into sublayers to help define more precisely the internal details of protocols and technologies at those layers. This is commonly done at the lower layers, especially at the physical layer and the data link layer.

> 最后需要注意，OSI 参考模型中的某些层次还会被进一步划分为子层（sublayer），以便更精确地定义这些层次上协议和技术的内部细节。这种做法在底层尤为常见，特别是物理层和数据链路层。

### “N” Notation and Other OSI Model Layer Terminology / “N”记法及其他 OSI 模型层次术语

As a theoretical model, the OSI Reference Model comes complete with a set of terminology that is used to describe it and its constituent parts. This is sort of both good news and bad news. The good news is that if you understand this terminology, it can help you comprehend how technologies relate to the model as well as most OSI model discussions in general. The bad news is that the terminology can also increase confusion—especially since it isn’t always used consistently.

> 作为一种理论模型，OSI 参考模型自带了一套用于描述自身及其组成部分的术语。这在某种程度上既是好消息也是坏消息。好消息是，如果你理解了这套术语，它就能帮助你掌握各类技术与模型之间的关系，以及大多数关于 OSI 模型的一般性讨论；坏消息是，这套术语有时也会加剧困惑——尤其是人们使用它们时并不总是保持一致。

Here are a few terminology concepts you will often see used to refer to the OSI Reference Model:

> 以下是你在涉及 OSI 参考模型的资料中经常会看到的几个术语概念：

**Layer Names and Numbers** The various layers of the OSI Reference Model are referred to in a variety of ways. They may have their names spelled out in full, or they may be abbreviated. They are also often simply referenced by their layer number. So, for example, all of these refer to the same thing: data link layer, Data Link Layer, DLL, L2, layer two, and layer 2. Similarly, you will often see layer names being used as adjectives to describe protocols and technologies. For example, a layer 3 technology is one that operates primarily at the network layer.

> **层名与层号** OSI 参考模型的各个层次有多种指代方式：既可以拼出全称，也可以使用缩写，还常常直接用层号指代。例如，以下所有表述指的都是同一层：data link layer、Data Link Layer、DLL、L2、layer two 和 layer 2（均指数据链路层）。同样，你也经常会看到层名或层号被用作定语来修饰协议和技术。例如，“第 3 层技术”（layer 3 technology）指的就是主要工作在网络层的技术。

**N Notation** The letter N is often used to generically refer to a number within the computer world. With respect to the OSI model, it’s common to see this letter used in discussions that relate generically to individual layers without mentioning a specific layer. You will hear terms like N-functions and N-services, which just refer to the functions and services provided within a particular layer. As another example, you might hear someone say that a particular technology “provides a useful service to the N+1 layer.” This just means it provides a function to the layer above the one at which it operates. Conceptually, every layer but the first and seventh have an N-1 layer, an N+1 layer, and so on. If you are looking at the network layer (layer 3), then the N+2 layer is the session layer (layer 5).

> **N 记法** 在计算机领域，字母 N 常被用来泛指某个数字。就 OSI 模型而言，在泛指单个层次而不点明具体是哪一层时，经常会见到这个字母。你会听到诸如“N 功能（N-functions）”和“N 服务（N-services）”之类的术语，它们仅仅是指在某一特定层内提供的功能和服务。再举一例，你可能会听到有人说某项技术“为 N+1 层提供了一项有用的服务”，这只不过是说它为自身所在层的上一层提供了一项功能。从概念上讲，除第 1 层和第 7 层之外的每一层都有一个 N-1 层、一个 N+1 层，以此类推。如果你正在关注网络层（第 3 层），那么 N+2 层就是会话层（第 5 层）。

**Protocols and Interfaces** These words have special meaning within the context of the OSI model. A protocol represents communication between logical or physical devices at the same layer of the model. An interface represents information moving between adjacent layers within the same device. Thus, in N notation, protocols represent communication between layer N on one device and layer N on another device, while interfaces deal with communication between layer N and N+1 or layer N and N-1 on the same device.

> **协议与接口** 这两个词在 OSI 模型的语境中具有特殊含义。协议（protocol）代表模型中处于同一层的逻辑或物理设备之间的通信；接口（interface）则代表同一设备内部相邻层次之间的信息传递。因此，用 N 记法来说，协议表示一台设备上的第 N 层与另一台设备上的第 N 层之间的通信，而接口处理的则是同一台设备上第 N 层与 N+1 层之间、或第 N 层与 N-1 层之间的通信。

**Network Stacks** What do you get when you take a bunch of layers and pile them up on top of each other? You get a stack. This term is used to refer to the entire set of layers in a model or suite of technologies, or a partial set. Since each layer has protocols associated with it, this is also sometimes called the protocol stack.

> **网络栈** 把一堆层次逐层摞在一起会得到什么？你会得到一个“栈”（stack）。这个术语用于指代某一模型或技术族中的全部层次，或者其中的一部分层次。由于每一层都关联着相应的协议，它有时也被称为协议栈（protocol stack）。

**Entities, Functions, Facilities, and Services** These often interchanged, somewhat vague terms refer to specific tasks or jobs performed at various layers in the model. An N-entity is a term that refers to a specific operation or job done at layer N. A function is basically the same thing. Facilities and services are what a layer provides to the layers above it. This is often expressed in N-notation as well: the N+1 layer often uses a set of N services or N facilities provided by the N layer.

> **实体、功能、设施与服务** 这些常常互换使用、略显宽泛的术语，指的是模型各层所执行的特定任务或工作。N 实体（N-entity）指在第 N 层完成的某项特定操作或工作；功能（function）基本与之同义。设施（facilities）和服务（services）则是某一层向其上层提供的内容。这一点也常使用 N 记法来表达：N+1 层通常会使用由 N 层提供的一组 N 服务或 N 设施。

Figure 5-2 serves as a summary of the previous information by showing the relationships between OSI model layers and the terminology used to refer to adjacent layers in the context of any particular layer. Each layer (except layer 7) provides services to the layer above it; each layer (other than layer 1) uses services provided by the layer below it. Another way of saying this is that each layer N provides services to layer N+1 and uses the services of layer N-1. Taking the example of layer 3, the network layer, you see that it provides services to layer 4 and uses services of layer 2. From the standpoint of the network layer, the transport layer is layer N+1 and the data link layer is N-1.

> 图 5-2 对上述信息进行了总结，展示了 OSI 模型各层之间的关系，以及以任意特定层为基准指代相邻各层时所使用的术语。除第 7 层外，每一层都为其紧邻的上一层提供服务；除第 1 层外，每一层都使用其紧邻的下一层所提供的服务。换句话说，每一个第 N 层都向第 N+1 层提供服务，并使用第 N-1 层的服务。以第 3 层（网络层）为例，你可以看到它向第 4 层提供服务，并使用第 2 层的服务。站在网络层的角度来看，传输层就是 N+1 层，而数据链路层则是 N-1 层。

![Figure 5-2: OSI Reference Model layer relationships and terminology / 图 5-2：OSI 参考模型的层次关系与术语](images/fig_5_2.png)

Figure 5-2: OSI Reference Model layer relationships and terminology Each layer has a relationship with the layer above and below it; here, if the network layer is layer N, it provides services to the transport layer (layer N+1) and uses services of the data link layer (layer N-1).

> 图 5-2：OSI 参考模型的层次关系与术语。每一层都与紧邻其上和其下的层次存在关系；图中若将网络层视为第 N 层，则它向传输层（第 N+1 层）提供服务，并使用数据链路层（第 N-1 层）的服务。

You may have just read all of that and said to yourself, “Why do they bother making this so complicated anyway?” Good question. Remember, I did say there was bad news here! Now that you know what all of this stuff is about, if you run into it, you won’t be too confused.

> 刚刚读完这些内容，你也许会在心里嘀咕：“他们干嘛非要把事情搞得这么复杂不可呢？”问得好。别忘了，我前面确实说过这里有坏消息！既然现在你已经知道了这些概念是怎么回事，日后再碰到它们时就不会太过困惑了。

Fortunately, the use of the previous buzzwords is somewhat limited. Most references are to specific layer names or numbers, and in particular, the N-1 and N+1 stuff is rarely used in discussions of real-world technologies. However, it can be very useful in explaining the model itself, as you will see in some of these terms when you read the rest of this chapter.

> 幸运的是，上述这些时髦术语的实际使用范围相当有限。大多数情况下，人们引用的都是具体的层名或层号，尤其是 N-1 和 N+1 这套说法，在讨论现实世界技术时极少出现。不过，在解释模型本身时它们却非常有用，正如你在阅读本章其余部分时会看到其中某些术语再次出现那样。

### Interfaces: Vertical (Adjacent Layer) Communication / 接口：垂直（相邻层）通信

The seven layers of the OSI Reference Model are used to divide the various functions that are required to implement a networking system. On any given device in a network, different software and hardware routines and devices may be functioning on any or all of these layers simultaneously. Because, in general, all of these are supposed to be working together to implement networking functions, there is a need for layers to communicate vertically between the layers within a particular host.

> OSI 参考模型的七个层次用于划分实现网络系统所需的各项功能。在网络中的任意一台设备上，不同的软硬件例程和组件可能同时在这些层次中的部分或全部层次上运行。总体而言，所有这些组件必须协同工作才能实现网络功能，因此特定主机内部的各层之间就需要进行垂直通信。

In OSI Reference Model parlance, the mechanism for communication between adjacent layers in the model is called an interface. Of course, the term interface is also used widely in other contexts in the computer and networking worlds, since its generic meaning refers to connecting just about anything together. However, when someone talks about an interface between OSI model layers, that person typically refers to the process by which data is passed between layer N of the model and layer N-1 or layer N+1. These relationships are demonstrated in Figure 5-3. For example, the layer 2/3 interface is used by a layer 2 and layer 3 protocol to pass data and control information; the layer 3/4 interface connects layers 3 and 4 together.

> 按照 OSI 参考模型的术语，模型中相邻层次之间的通信机制被称为接口（interface）。当然，“接口”一词在计算机和网络领域的其他语境中也广泛使用，因为它的泛义几乎可以指代任何将事物连接在一起的方式。不过，当有人谈及 OSI 模型各层之间的接口时，通常指的是数据在模型第 N 层与第 N-1 层或第 N+1 层之间传递的过程。图 5-3 展示了这些关系。例如，第 2/3 层接口供第 2 层协议和第 3 层协议用来传递数据与控制信息；第 3/4 层接口则将第 3 层与第 4 层连接在一起。

![Figure 5-3: OSI Reference Model interfaces for vertical communication / 图 5-3：OSI 参考模型中用于垂直通信的接口](images/fig_5_3.png)

Figure 5-3: OSI Reference Model interfaces for vertical communication In OSI model terminology, an interface is a conduit for communication between adjacent layers in the layer stack.

> 图 5-3：OSI 参考模型中用于垂直通信的接口。在 OSI 模型术语中，接口是层次栈内相邻各层之间进行通信的通道。

> **[Note / 注]**
>
> Remember that not all layers may be implemented in every system or protocol stack in the real world. So it’s possible that a process that is technically running at layer 7 might communicate with one running at layer 5. However, I am talking about the theoretical model here.
>
> 请记住，在现实世界中，并非每个系统或协议栈都会实现全部七个层次。因此，技术上运行在第 7 层的进程完全有可能直接与运行在第 5 层的进程通信。不过，这里我们讨论的是理论模型。

Vertical communication is done up and down the protocol stack every time anything is sent across the network, and of course, whenever anything is received. This occurs because the higher levels are implemented as logical functions in software; there is no actual physical connection. The higher layers package data and send it down to the lower layers for it to be sent across the network. At the very lowest level, the data is sent over the network. On the receiving end, the process is reversed, with the data traveling back up to the higher layers on the receiving device. I’ll discuss this logical interaction between corresponding layers momentarily.

> 每当有任何内容通过网络发送时——当然，每当接收到任何内容时也是如此——垂直通信都会沿着协议栈上下进行。之所以如此，是因为较高层次是以软件中的逻辑功能实现的，它们之间并不存在实际的物理连接。高层将数据打包并向下传递给底层，以便通过网络发送出去；在最底层，数据被真正发送到网络上。在接收端，这一过程反向进行，数据沿着接收设备的协议栈逐层向上传递至高层。我稍后就会讨论对应层次之间的这种逻辑交互。

One of the primary goals of the OSI Reference Model is to allow the interconnection of different implementations of various layers. Thus, the intention is to have somewhat autonomous individual layers that you can mix and match—to a point. The only way to make this work is to have well-defined ways that the layers connect together, and that brings me back to the matter of interfaces. Each layer must present a consistent, well-documented interface to the layers above it so that any upper layer implementation can use the lower layer properly.

> OSI 参考模型的主要目标之一，是允许不同层次的各种实现方式相互连接。因此，其设计意图是让各个层次具备一定的自主性，使你可以在一定程度上自由混搭。实现这一点的唯一途径，就是为各层之间的衔接制定清晰明确的方式——这就回到了接口的问题上。每一层都必须向其上层提供一个一致且文档完备的接口，这样任何上层实现才能正确地使用该底层。

I’ll provide an example from the world of TCP/IP to illustrate what I mean. The heart of the TCP/IP protocol suite is the Internet Protocol (IP). Whenever you use any application on the Internet—email, websites, FTP, chat rooms, and so on—you are indirectly using IP.

> 下面我举一个 TCP/IP 领域的例子来说明我的意思。TCP/IP 协议族的核心是网际协议（IP）。每当你使用互联网上的任何应用程序——电子邮件、网站、FTP、聊天室等等——你都在间接地使用 IP。

However, you never use IP directly—you generally use one of two transport layer (layer 4) protocols: the Transmission Control Protocol (TCP) or the User Datagram Protocol (UDP) (see Part II-8). A standard interface exists between the network layer and the transport layer in the TCP/IP protocol stack, which defines how IP is to be used by upper layer protocols; this enables TCP and UDP to interface to it. Similarly, both TCP and UDP present a particular interface to the hundreds of higher-layer protocols and applications that use them at higher layers.

> 然而，你从不直接使用 IP——通常你会使用两种传输层（第 4 层）协议之一：传输控制协议（TCP）或用户数据报协议（UDP）（参见第 II-8 部分）。在 TCP/IP 协议栈中，网络层与传输层之间存在一个标准接口，它定义了上层协议如何使用 IP，从而使 TCP 和 UDP 能够与 IP 对接。类似地，TCP 和 UDP 也各自向更高层中使用它们的数百种高层协议和应用程序提供了特定的接口。

Many different types of communication actually take place between layers. Control information is passed to enable the higher layers to utilize the lower ones, and for the lower ones to pass status and results information back to the higher ones. Data is also passed in both directions across the interface. For transmission, it flows down to the lower layer, which normally results in data encapsulation. Upon reception, the process is reversed, with data being sent back up across the interface from a lower to higher layer.

> 实际上，各层之间发生着许多不同类型的通信。控制信息的传递使高层能够调用底层，并使底层能够将状态和结果信息反馈给高层；数据也会跨接口双向传递。发送时，数据向下流入底层，通常伴随着数据封装；接收时，过程正好相反，数据跨接口从底层向上传递至高层。

> **[Key Concept / 核心概念]**
>
> In the OSI Reference Model, an interface defines the mechanism for vertical communication between adjacent layers. The existence of well-defined interfaces between layers is what permits a higher layer to use the services of any of a number of lower layers, without requiring knowledge of how those layers are implemented.
>
> 在 OSI 参考模型中，接口定义了相邻层次之间进行垂直通信的机制。正是层与层之间定义良好的接口，使得高层能够使用任意一种底层所提供的服务，而无需了解这些底层是如何实现的。

### Protocols: Horizontal (Corresponding Layer) Communication / 协议：水平（对应层）通信

Each layer in the OSI Reference Model has a particular role (or roles)—a set of general tasks for which it is responsible. On each system on the network, hardware and software are running at many of the different levels in the model. The routines doing a particular job on Machine A are designed to communicate with similar or complementary ones that are running on Machine B. This horizontal communication is the very heart of what networking is about. It is what enables web browsers and web servers to talk, email applications to exchange messages, and so much more.

> OSI 参考模型中的每一层都有其特定的角色（或多个角色），即它所负责的一组通用任务。在网络中的每一台系统上，硬件和软件都运行在模型的诸多不同层级上。机器 A 上执行某项特定工作的例程，旨在与机器 B 上运行的类似或互补例程进行通信。这种水平通信正是网络技术的核心所在——它让 Web 浏览器得以与 Web 服务器对话，让电子邮件程序得以交换信件，并支撑起更多应用。

Of course, all communication types function only if everyone agrees to the same methods of accomplishing it. Each set of rules describing one type of communication is called a protocol. You can think of a protocol as a language or a set of instructions. Each function or service of a network has its own language; like human languages, some are similar to each other while others are quite unique.

> 当然，所有类型的通信都只有在各方就相同的通信方式达成一致时才能正常运作。描述某一类通信的每一套规则被称为协议（protocol）。你可以把协议想象成一种语言或一组指令。网络的每一项功能或服务都有其专属的“语言”；就像人类语言一样，有些彼此相似，而另一些则相当独特。

If you’ve done any reading at all about networks, you have probably seen the term protocol many, many times. Like the word interface, the word protocol can have many meanings. In fact, it is so fundamental to networking, and used in so many different ways, that I have a discussion devoted to it in Chapter 1.

> 如果你读过哪怕一点网络资料，大概已经无数次见过“协议”这个词了。就像“接口”一词一样，“协议”也可以有多种含义。事实上，它对网络如此基础、用法又如此多样，以至于我在第 1 章中专门辟出了一节来讨论它。

All that aside, you must remember that the OSI Reference Model is intended to be a formal way of describing networks. As such, the term protocol has a formal meaning in the context of the model. It refers specifically to a set of communication rules, instructions, and procedures that describe communication between specific software or hardware elements running at the same layer on different machines within a network.

> 抛开这些不谈，你必须记住，OSI 参考模型旨在提供一种形式化的方法来描述网络。因此，“协议”一词在该模型的语境下具有正式含义：它特指一组通信规则、指令和规程，用于描述网络中不同机器上运行在同一层次的特定软件或硬件元素之间的通信。

Let’s consider how these corresponding layers communicate using protocols. First, you’ll recall that every layer in the model, except the bottom (physical) layer, is really a program or algorithm running on a computer. There is no way for, say, a web browser and a web server to actually connect together directly—they are just software programs, after all. Instead, the software running at various layers communicates logically. That is to say, through the use of software and procedures, a process running at layer 5 on one machine can accomplish logical communication with a similar process running at layer 5 on another machine.

> 让我们来考察这些对应层次是如何利用协议进行通信的。首先，回忆一下：模型中除了最底层的物理层之外，每一层本质上都是运行在计算机上的程序或算法。比如说，Web 浏览器和 Web 服务器不可能真正地直接物理连接在一起——它们归根结底只是软件程序而已。取而代之，运行在各层的软件进行的是逻辑通信。也就是说，借助软件和规程，一台机器上运行在第 5 层的进程可以与另一台机器上运行在第 5 层的同类进程完成逻辑通信。

Since machines are only physically connected at layer 1, the data on the sending machine must pass down the data through the layers between layer 5 and layer 1 in order for a protocol at layer 5 to function. The data is then transmitted over the physical connection to layer 1 of the other machine and passed up on the protocol stack of the receiving machine to layer 5. This is how the two machines are logically linked at layer 5, even though they have no physical connection at that layer.

> 由于机器之间仅在第 1 层存在物理连接，为了让第 5 层的协议正常运作，发送机器上的数据必须依次向下穿过第 5 层到第 1 层之间的各层；随后数据通过物理连接传输到另一台机器的第 1 层，并沿着接收机器的协议栈逐层向上传递至第 5 层。即便两台机器在第 5 层并没有物理连接，它们正是通过这种方式在第 5 层建立起逻辑联系的。

Thus, with the exception of the actual physical connection at layer 1, all horizontal communication also requires vertical communication—down the stack on one machine, and then back up the stack on the other. (The communication doesn’t always go all the way back up the stack for each connection, however, as in the case of routing, as discussed in the “Indirect Device Connection and Message Routing” section at the end of this chapter.)

> 因此，除了第 1 层实际的物理连接之外，所有的水平通信都需要垂直通信的配合——在一台机器上沿协议栈向下传递，然后在另一台机器上沿协议栈向上回传。（不过，并非每次连接中通信都会一直传回到协议栈顶端，例如路由的情形，本章末尾的“间接设备连接与报文路由”一节将对此进行讨论。）

Figure 5-4 illustrates how horizontal communication works. As an example, IP is said to be a layer 3 protocol because each device uses IP software to communicate at layer 3. The actual transmission and reception of data occurs only at the lowest, physical layer; higher-layer protocols communicate logically by passing data down interfaces until it reaches layer 1, transmitting at layer 1, and then passing the data back up to the appropriate layer at the recipient.

> 图 5-4 说明了水平通信的工作原理。举例来说，IP 被称为第 3 层协议，因为每台设备都使用 IP 软件在第 3 层进行通信。数据的实际发送与接收仅发生在最底层的物理层；高层协议通过接口将数据逐层向下传递直至抵达第 1 层，在第 1 层完成传输，再在接收方将数据逐层向上传递回对应的层次，从而实现逻辑通信。

![Figure 5-4: OSI Reference Model protocols: horizontal communication / 图 5-4：OSI 参考模型中的协议：水平通信](images/fig_5_4.png)

Figure 5-4: OSI Reference Model protocols: horizontal communication The term protocol has many meanings; in the context of the OSI Reference Model, it refers specifically to software or hardware elements that accomplish communication between corresponding layers on two or more devices.

> 图 5-4：OSI 参考模型中的协议：水平通信。“协议”一词含义众多；在 OSI 参考模型的语境下，它特指在两台或多台设备的对应层次之间实现通信的软件或硬件元素。

> **[Key Concept / 核心概念]**
>
> In the OSI Reference Model, a protocol refers specifically to a set of rules or procedures that define communication between software or hardware elements running at the same layer on network devices. Physical layer protocols are responsible for the actual transmission and reception of data at layer 1. Protocols at higher layers pass data down through the layers below them to layer 1 for transmission, then across the network and back up to the corresponding entity at the same layer on the receiving device. The result is that software processes running at say, layer 4 on each of two devices can communicate logically as if they were directly connected at layer 4, even though they are not.
>
> 在 OSI 参考模型中，协议特指定义网络设备上运行在同一层次的软件或硬件元素之间通信的一套规则或规程。物理层协议负责在第 1 层实际发送和接收数据。更高层的协议将数据向下经由其下各层传递到第 1 层进行传输，穿过网络后再向上传递至接收设备上同一层次的对应实体。其结果是，两台设备上（例如）运行在第 4 层的软件进程能够进行逻辑通信，就仿佛它们在第 4 层直接相连一样，尽管实际上并非如此。

### Data Encapsulation, Protocol Data Units (PDUs), and Service Data Units (SDUs) / 数据封装、协议数据单元（PDU）与服务数据单元（SDU）

Protocols are what describe the rules that control horizontal communication, that is, conversations between processes that run at corresponding layers within the OSI Reference Model. At every layer (except layer 1), these communications ultimately take the form of some sort of message that is sent between corresponding software elements on two or more devices. Since these messages are the mechanism for communicating information between protocols, they are most generally called protocol data units (PDUs). Each PDU has a specific format that implements the features and requirements of the protocol.

> 协议描述的是控制水平通信——即 OSI 参考模型中运行在对应层次的进程之间对话——的规则。在除第 1 层之外的每一层，这些通信最终都表现为在两台或多台设备的对应软件元素之间发送的某种报文。由于这些报文是协议之间传递信息的载体，它们最常被统称为协议数据单元（Protocol Data Unit，PDU）。每个 PDU 都具有特定的格式，用于实现该协议的功能与要求。

As discussed in the previous section, the communication between layers higher than layer 1 is logical; the only hardware connection is at the physical layer. Thus, in order for a protocol to communicate, it must pass down its PDU to the next lower layer for transmission. You’ve also already seen that, using OSI terminology, lower layers are said to provide services to the layers immediately above them. One of the services each layer provides is this function: to handle and manage data received from the layer above.

> 如上一节所述，第 1 层以上各层之间的通信都是逻辑上的，唯一的硬件连接位于物理层。因此，一个协议为了进行通信，必须将其 PDU 向下传递给紧邻的下一层以供传输。你也已经知道，用 OSI 术语来说，下层为紧邻其上的上层提供服务。每一层所提供的服务之一，就是处理并管理从上一层接收到的数据。

At any particular layer N, a PDU is a complete message that implements the protocol at that layer. However, when this layer N PDU is passed down to layer N-1, it becomes the data that the layer N-1 protocol is supposed to service. Thus, the layer N protocol data unit (PDU) is called the layer N-1 service data unit (SDU). The job of layer N-1 is to transport this SDU, which it does by placing the layer N SDU into its own PDU format, preceding the SDU with its own headers and appending footers as necessary. This process is called data encapsulation, because the entire contents of the higher-layer message are encapsulated as the data payload of the message at the lower layer.

> 在任意特定的第 N 层，PDU 是实现该层协议的完整报文。然而，当这个第 N 层 PDU 向下传递给第 N-1 层时，它就变成了第 N-1 层协议所要服务的数据。因此，第 N 层的协议数据单元（PDU）被称为第 N-1 层的服务数据单元（Service Data Unit，SDU）。第 N-1 层的任务是传输这个 SDU，做法是将该 SDU 放入自身格式的 PDU 中，在其前面加上本层的报头（header），并在必要时在末尾附上报尾（footer）。这一过程被称为数据封装（data encapsulation），因为高层报文的全部内容都被封装为低层报文的数据载荷（payload）。

What does layer N-1 do with its PDU? It passes it down to the next lower layer, where it is treated as a layer N-2 SDU. Layer N-2 creates a layer N-2 PDU containing the layer N-1 PDU and layer N-2’s headers and footers. And so the process continues, all the way down to the physical layer. In the theoretical model, what you end up with is a message at layer 1 that consists of application-layer data that is encapsulated with headers and footers from layers 7 through 2.

> 第 N-1 层又如何处理自己的 PDU 呢？它将该 PDU 向下传递给再下一层，在那里它被视作第 N-2 层 SDU。第 N-2 层构建一个第 N-2 层 PDU，其中包含第 N-1 层 PDU 以及第 N-2 层自己的报头和报尾。这一过程不断继续，一直到达物理层。在理论模型中，最终在第 1 层得到的是这样一条报文：它由应用层数据构成，外层依次封装了第 7 层到第 2 层的报头和报尾。

Figure 5-5 shows a layer 7 PDU consisting of a layer 7 header (labeled L7H) and application data. When this is passed to layer 6, it becomes a layer 6 SDU. The layer 6 protocol prepends to it a layer 6 header (labeled L6H) to create a layer 6 PDU, which is passed to layer 5. The encapsulation process continues all the way down to layer 2, which creates a layer 2 PDU—in this case, shown with both a header and a footer—that is converted to bits and sent at layer 1.

> 图 5-5 展示了一个由第 7 层报头（标为 L7H）和应用数据组成的第 7 层 PDU。当它被传递给第 6 层时，就变成了第 6 层 SDU。第 6 层协议在其前面加上第 6 层报头（标为 L6H），形成第 6 层 PDU 并传递给第 5 层。封装过程一路延续到第 2 层，第 2 层创建出一个第 2 层 PDU（本例中同时带有报头和报尾），随后该 PDU 被转换为比特并在第 1 层发送出去。

![Figure 5-5: OSI Reference Model data encapsulation / 图 5-5：OSI 参考模型的数据封装](images/fig_5_5.png)

Figure 5-5: OSI Reference Model data encapsulation Each protocol creates a protocol data unit (PDU) for transmission, each of which includes headers required by that protocol and data to be transmitted. This data becomes the service data unit (SDU) of the next layer below it.

> 图 5-5：OSI 参考模型的数据封装。每个协议都会创建一个用于传输的协议数据单元（PDU），其中包含该协议所需的报头以及待传输的数据；这份数据随即成为紧邻其下的下一层的服务数据单元（SDU）。

> **[Key Concept / 核心概念]**
>
> The message used to communicate information for a particular protocol is called its protocol data unit (PDU) in OSI model terminology. That PDU is passed down to the next lower layer for transmission; since that layer is providing the service of handling that PDU, it is called the lower layer’s service data unit (SDU). The SDU is encapsulated into that layer’s own PDU and, in turn, sent to the next lower layer in the stack, proceeding until the physical layer is reached. The process is reversed on the recipient device. In summary, a layer N PDU is a layer N-1 SDU, which is encapsulated into a layer N-1 PDU.
>
> 在 OSI 模型术语中，特定协议用于传递信息的报文称为协议数据单元（PDU）。该 PDU 被向下传递给下一层进行传输；由于下一层正在为处理该 PDU 提供服务，因此它被称为下层的服务数据单元（SDU）。该 SDU 被封装进下层自身的 PDU 中，继而发送到协议栈的再下一层，如此持续直至抵达物理层。在接收设备上，这一过程正好相反。总而言之，第 N 层 PDU 就是第 N-1 层 SDU，它又被封装进第 N-1 层 PDU 之中。

The “N-1, N-2” stuff makes this seem more difficult than it really is, so let’s use a real-world (simplified) example instead. TCP operates at layer 4 of the OSI model. It transmits messages called segments that contain data encapsulated from higher-layer protocols. The layer below TCP is IP at layer 3. It receives data from TCP and encapsulates it for transmission.

> 这些“N-1、N-2”的说法把事情显得比实际情况更复杂，因此我们改用一个现实世界中的（简化）例子来说明。TCP 工作在 OSI 模型的第 4 层，它传输的报文称为段（segment），其中包含从高层协议封装而来的数据。TCP 下面一层是位于第 3 层的 IP，它接收来自 TCP 的数据并对其进行封装以便传输。

So, in the formal language of the OSI Reference Model, TCP segments are created as layer 4 PDUs. When passed to IP, they are treated as layer 3 SDUs. The IP software packages these SDUs into messages called IP packets or IP datagrams, which are layer 3 PDUs. These are passed down to a layer 2 protocol, say Ethernet, which treats IP datagrams as layer 2 SDUs, and packages them into layer 2 PDUs (Ethernet frames), which are sent on to layer 1. (Actually, in some technologies, further encapsulation even occurs at layer 1 prior to transmission.)

> 因此，用 OSI 参考模型的正式语言来说，TCP 段是作为第 4 层 PDU 创建的。当传递给 IP 时，它们被视作第 3 层 SDU。IP 软件将这些 SDU 打包为称为 IP 分组（IP packet）或 IP 数据报（IP datagram）的报文，即第 3 层 PDU。这些 PDU 接着向下传递给第 2 层协议（例如以太网），以太网将 IP 数据报视作第 2 层 SDU，并将其打包为第 2 层 PDU（以太网帧），然后送往第 1 层。（实际上，在某些技术中，传输前甚至在第 1 层还会进行进一步的封装。）

On the receiving device, the process of encapsulation is reversed. The Ethernet software inspects the layer 2 PDU (Ethernet frame) and removes from it the layer 2 SDU (IP datagram), which it passes up to IP as a layer 3 PDU. The IP layer removes the layer 3 SDU (TCP segment) and passes it to TCP as a layer 4 PDU. TCP continues the process, going back up the protocol layer stack.

> 在接收设备上，封装过程反向进行。以太网软件检查第 2 层 PDU（以太网帧），从中提取出第 2 层 SDU（IP 数据报），并将其作为第 3 层 PDU 向上传递给 IP。IP 层提取出第 3 层 SDU（TCP 段），并将其作为第 4 层 PDU 传递给 TCP。TCP 则继续沿协议层次栈向上执行这一过程。

Figure 5-6 shows in more detail how OSI PDUs and SDUs are created and encapsulated. A TCP segment (layer 4 PDU) becomes a layer 3 SDU, which is encapsulated into a layer 3 PDU through the addition of an IP header. This becomes the payload of an Ethernet frame, which is a layer 2 PDU containing an Ethernet header, a layer 2 SDU (the IP datagram), and an Ethernet footer. The receiving device extracts the IP datagram from the Ethernet header and passes it to layer 3; the IP software extracts the TCP segment and passes it up to the TCP software.

> 图 5-6 更详细地展示了 OSI PDU 和 SDU 是如何创建和封装的。一个 TCP 段（第 4 层 PDU）成为第 3 层 SDU，通过添加 IP 报头被封装为一个第 3 层 PDU。它进而成为以太网帧的载荷——以太网帧是一个第 2 层 PDU，包含以太网报头、第 2 层 SDU（即 IP 数据报）以及以太网报尾。接收设备从以太网帧中提取出 IP 数据报并传递给第 3 层；IP 软件再提取出 TCP 段并向上传递给 TCP 软件。

This whole matter of encapsulation, passing data up and down the protocol stack, and so on may seem needlessly complex. It also may appear to be rather inefficient; why send a message with so many headers and footers? However, the notion of data encapsulation is critical to creating modular, flexible networks.

> 整套封装、在协议栈中上下传递数据等机制，乍看之下似乎过于繁琐，甚至显得效率不高——为什么要发送一条带着这么多报头和报尾的报文呢？然而，数据封装这一概念对于构建模块化、灵活的网络至关重要。

![Figure 5-6: OSI Reference Model PDU and SDU encapsulation / 图 5-6：OSI 参考模型的 PDU 与 SDU 封装](images/fig_5_6.png)

Figure 5-6: OSI Reference Model PDU and SDU encapsulation Each PDU at one layer of the OSI model becomes an SDU at the next lower layer and is encapsulated into that layer’s PDU.

> 图 5-6：OSI 参考模型的 PDU 与 SDU 封装。OSI 模型中某一层的每个 PDU 都会成为紧邻其下的下一层的 SDU，并被封装进该层的 PDU 之中。

The term protocol data unit or PDU is rather formal. You will see it used in standards and sometimes in discussions, but more often than not, you’ll encounter the message terms, such as frame and datagram, as discussed in Chapter 1. Similarly, data encapsulated by these messages is not normally called a service data unit or SDU, but rather simply the message body or payload, as you saw when you looked at message formatting in Chapter 1. There are cases, however, for which knowing the difference between an SDU and a PDU is important to understanding the technology. One example is the IEEE 802.11 physical layer—the 802.11 standards talk about SDUs and PDUs constantly!

> “协议数据单元”（PDU）这一术语相当正式。你会在标准文档和某些讨论中见到它，但更常见的是第 1 章讨论过的具体报文术语，如帧（frame）和数据报（datagram）。同样，被这些报文封装的数据通常并不被称为“服务数据单元”（SDU），而是简称为报文体（message body）或载荷（payload），正如你在第 1 章了解报文格式时所见。不过，在某些情况下，弄清 SDU 和 PDU 之间的区别对理解相关技术十分重要。IEEE 802.11 物理层就是一个例子——802.11 标准中处处都在谈论 SDU 和 PDU！

> **[Related Information / 相关信息]**
>
> See the OSI Reference Model analogy in the “The Benefits of Networking Models” section earlier in this chapter for an example that compares networking encapsulation to something done in a real-world, nonnetworking context.
>
> 请参阅本章前文“网络模型的优势”一节中的 OSI 参考模型类比，其中提供了一个将网络封装与现实世界非网络场景进行类比的例子。

### Indirect Device Connection and Message Routing / 间接设备连接与报文路由

Most of the explanations that I have provided in the other sections of this chapter have discussed the mechanisms by which machines connect to each other over a network directly. However, one of the most powerful aspects of networking is that it is possible to create internetworks—networks of networks—that allow devices to be connected indirectly. For example, Machine A may send a message to Machine B without really even knowing where it is on the network.

> 本章其他各节中我给出的绝大多数解释，讨论的都是机器通过网络直接彼此相连的机制。然而，网络技术最强大的特性之一，是能够构建互联网络（internetwork）——即“网络的网络”——使设备得以间接相连。例如，机器 A 可以在根本不知道机器 B 位于网络何处的情况下向其发送报文。

If a message is being sent between devices that are not on the same network, then it must be passed between directly connected networks until it reaches its final destination. The process of transmitting a message from one network to another is called forwarding, and the collective process of forwarding from one device to another is routing. These concepts are fundamental to all internetworking, including the Internet itself. Every time you access an Internet resource such as a website, you are sending messages that get routed to that site, and the responses you receive get routed back.

> 如果报文是在并不处于同一网络的两台设备之间发送的，它就必须在直接相连的各个网络之间接力传递，直到抵达最终目的地。将报文从一个网络传送到另一个网络的过程称为转发（forwarding），而报文从一台设备接力转发到另一台设备的整体过程则称为路由（routing）。这些概念是包括互联网本身在内的一切互联网络的基础。每当你访问网站等互联网资源时，你发送的报文都会被路由至该站点，而你收到的响应也会被路由返回。

> **[Note / 注]**
>
> Even though the technically correct term for moving a message from one network to an adjacent network is forwarding, over time, the term routing has come to be used both for a single network-to-network transfer, as well as the overall process of transmitting a message from one device to another.
>
> 尽管从技术上讲，将报文从一个网络传送到相邻网络的准确术语是“转发”（forwarding），但随着时间的推移，“路由”（routing）一词既被用来指代单次的跨网络传送，也被用来指代将报文从一台设备传输到另一台设备的整个过程。

In the context of the OSI Reference Model, routing is an activity that generally takes place at the network layer, layer 3. You’ll recall that data encapsulation causes a higher-layer message to be surrounded by headers and footers at the lower layers. When a message is routed, here’s what happens:

> 在 OSI 参考模型的语境下，路由通常发生在网络层（即第 3 层）。你还记得，数据封装会使高层报文被底层加上报头和报尾。当一条报文被路由时，会发生以下过程：

- A high-level application on a machine decides to send a datagram to a distant computer. The datagram is packaged, and then passed down vertically through the protocol stack on the originating machine. Each layer encapsulates the data, as described in the previous section. The datagram is addressed to the final destination device. When the message gets to the lower layers, however, it is not packaged for local delivery directly to its ultimate destination, but rather passed to an intermediate device. This is the device that is responsible for routing to that destination network. The message is passed down to the data link and physical layers for transmission to that intermediate device.

> - 某台机器上的高层应用程序决定向远端计算机发送一个数据报。该数据报经过打包后，沿着源机器的协议栈垂直向下传递，每一层都如上一节所述对数据进行封装。该数据报的目的地址指向最终目标设备。然而，当报文到达底层时，它并不会被打包成直接本地投递给最终目标设备的格式，而是被发送给一台中间设备——即负责通往该目标网络路由的设备。报文向下传递至数据链路层和物理层，发送给这台中间设备。

- The intermediate device (often called a router) receives the message at the physical layer. It is passed up to the data link layer, where it is processed, checked for errors and so on, and the data link layer headers are removed. The resulting packet is passed up to the network layer. There, the intermediate device determines if the destination machine is on its local network, or if it needs to be forwarded to another intermediate device. It then repackages the message and passes it back down to the data link layer to be sent on the next leg of its journey.

> - 中间设备（通常称为路由器）在物理层接收到该报文，并将其向上传递给数据链路层；在数据链路层完成处理、差错校验等操作后，剥离数据链路层报头。得到的分组被向上传递给网络层。在网络层，中间设备判断目标机器是位于自己的本地网络中，还是需要转发给另一台中间设备；随后它重新封装报文，并将其传回数据链路层，以便送往下一段行程。

- After several potential intermediate devices handle the message, it eventually reaches its destination. Here, it travels back up the protocol stack until it reaches the same layer as the one from the application that generated the message on the originating machine.

> - 经过若干可能存在的中间设备处理后，报文最终抵达目的地。在这里，它沿着协议栈逐层向上传递，直至到达与源机器上生成该报文的应用程序相对应的同一层次。

The key to this description is that in the intermediate devices, the message travels back up the OSI layers only to the network layer. It is then repackaged and sent back along its way. The higher layers are involved only on the source and destination devices. The protocol used at layer 3 must be common across the internetwork, but each individual network can be different. This demonstrates some of the power of layering by enabling even rather dissimilar physical networks to be connected together.

> 这一描述的关键在于：在中间设备中，报文沿 OSI 层次向上传递时只到达网络层，随后便被重新封装并继续踏上旅途。更高的层次仅在源设备和目标设备上才会参与处理。整个互联网络中第 3 层所使用的协议必须是统一的，但各个独立网络本身可以各不相同。这充分展现了分层的威力——它甚至能够将差异颇大的物理网络互连在一起。

Figure 5-7 shows how routing is accomplished conceptually in the OSI model. The intermediate device connects the networks of the message transmitter and recipient. When data is sent, it is passed up to the network layer on the intermediate device, where it is repackaged and sent back down the stack for the next leg of its transmission. Note that the intermediate device actually has two different layer 1 and 2 implementations—one for the interface to each network. Also note that while the layer 3 protocol must be the same across the internetwork, each network can use different technologies at layers 1 and 2.

> 图 5-7 从概念上展示了 OSI 模型中路由是如何完成的。中间设备连接着报文发送方和接收方各自所在的网络。数据发出后，在中间设备上被向上传递到网络层，在那里重新封装后再沿协议栈向下传递，进入下一段传输。请注意，中间设备实际上拥有两套不同的第 1 层和第 2 层实现——分别对应连接到两个网络的接口。另外还需注意，虽然整个互联网络的第 3 层协议必须相同，但每个网络在第 1 层和第 2 层可以采用不同的技术。

![Figure 5-7: Message routing in the OSI Reference Model / 图 5-7：OSI 参考模型中的报文路由](images/fig_5_7.png)

Figure 5-7: Message routing in the OSI Reference Model Routing in the OSI model is accomplished using an intermediate device that connects networks at layer 3. Data passes up to layer 3 in that device on one network and then passes back down to layer 1 on another.

> 图 5-7：OSI 参考模型中的报文路由。OSI 模型中的路由借助一台在第 3 层连接各网络的中间设备来完成：数据在一个网络上向上传递至该设备的第 3 层，随后在另一个网络上向下传回第 1 层。

> **[Key Concept / 核心概念]**
>
> In the OSI model, the process of routing occurs when data is sent not directly from transmitter to ultimate recipient, but indirectly through the use of an intermediate system. That device, normally called a router, connects to two or more physical networks, and thus has multiple interfaces to layer 2. When it receives data, the data passes up only to the network layer, where it is repackaged and then sent on the next leg of its journey over the appropriate layer 2 interface.
>
> 在 OSI 模型中，当数据不是从发送方直接发往最终接收方，而是借助中间系统间接发送时，就会发生路由过程。这种通常被称为路由器的设备连接着两个或多个物理网络，因而拥有多个通往第 2 层的接口。当它收到数据时，数据仅向上传递到网络层，在那里被重新封装，然后通过相应的第 2 层接口发往下一段行程。

# Chapter 6: OSI Reference Model Layers / 第 6 章 OSI 参考模型各层详解

In this chapter, we look at the individual layers of the OSI Reference Model. Each layer in the OSI model has certain characteristics that define it, and also various protocols normally associated with it. I’ll describe how each layer functions in the OSI layer stack, outline the specific types of activities for which each is normally responsible, and provide some examples of the technologies and protocols that reside at each layer. Understanding the nuances of each layer will help you understand all the technologies that use them.

> 本章将逐一剖析 OSI 参考模型的各个层次。OSI 模型中的每一层都有其特定的定义特征，并通常与若干协议相关联。我将介绍每一层在 OSI 协议栈中的运作方式，概述各层通常负责的具体活动类型，并列举位于每一层的技术和协议示例。理解每一层的细微差别，将有助于你掌握所有使用这些层次的网络技术。

Keep in mind, however, that the descriptions in this section are generic. To really comprehend the details of the various layers and how they are used, read the details of the individual protocols that function at each layer later in this book.

> 不过请记住，本节的描述是通用性的。要想真正透彻地理解各层的细节及其实际应用方式，请阅读本书后面对每一层具体协议的详细介绍。

> **[Related Information / 相关信息]**
>
> Chapter 7 contains summary information that may be helpful to you in understanding the OSI model layers. This includes some common mnemonics for remembering the order of the layers and a summary chart for quickly comparing the layers’ key characteristics.
>
> 第 7 章包含有助于你理解 OSI 模型各层的汇总信息，其中包括用于记忆各层顺序的常用助记口诀，以及用于快速对比各层核心特征的汇总表。

## Physical Layer (Layer 1) / 物理层（第 1 层）

The lowest layer of the OSI Reference Model is layer 1, the physical layer; it is commonly abbreviated PHY. This layer is the only one where data is physically moved across the network interface. All other layers perform functions to create messages that implement various protocols, but these messages must all be transmitted down the protocol stack to the physical layer, and they are eventually sent out over the network.

> OSI 参考模型的最底层是第 1 层，即物理层（physical layer），通常缩写为 PHY。这一层是唯一在网络接口上以物理方式传输数据的层次。所有其他层次都执行各自的功能以构造实现各种协议的消息，但这些消息都必须沿着协议栈向下传递到物理层，最终通过网络发送出去。

First, a bit of clarification. The name physical layer can be a bit problematic because it suggests that this layer relates only to the actual network hardware, which is not the case. While some people say that the physical layer is the network interface cards and cables, this is not actually true. The physical layer defines a number of network functions in addition to interfaces with hardware cables and cards.

> 首先需要澄清一点。“物理层”这一名称可能会带来些许误解，因为它似乎暗示这一层只与实际的网络硬件有关，但事实并非如此。尽管有些人说物理层就是网卡和线缆，但这并不准确。除了与硬件线缆和网卡的接口外，物理层还定义了许多网络功能。

People also suggest that all network hardware belongs to the physical layer. Again, this isn’t strictly accurate. All hardware must have some relation to the physical layer in order to send data over the network, but hardware devices generally implement multiple layers of the OSI model in addition to the physical layer. For example, an Ethernet network interface card performs functions at both the physical layer and the data link layer.

> 也有人认为所有网络硬件都属于物理层。同样，这种说法也不够严谨。所有硬件都必须与物理层存在某种关联才能通过网络发送数据，但硬件设备通常除了物理层之外，还会实现 OSI 模型的多个层次。例如，一块以太网网卡就同时执行物理层和数据链路层的功能。

The physical layer technologies deal with the actual ones and zeros that are sent over the network. For example, repeaters, conventional hubs, and transceivers all operate at the physical layer. These devices have no knowledge of the contents of a message; they simply take input bits and send them as output. The physical layer is responsible for the following:

> 物理层技术处理的是在网络上实际传输的 1 和 0。例如，中继器（repeater）、传统集线器（hub）和收发器（transceiver）都工作在物理层。这些设备对消息的内容一无所知；它们只是接收输入比特并将其作为输出发送出去。物理层负责以下工作：

**Hardware Specifications Definition** The details of operation of cables, connectors, wireless radio transceivers, network interface cards, and other hardware devices are generally a function of the physical layer (although also partially the data link layer, layer 2).

> **硬件规范定义（Hardware Specifications Definition）**：线缆、连接器、无线电收发器、网卡及其他硬件设备的工作细节通常属于物理层的职责（尽管部分内容也涉及第 2 层的数据链路层）。

**Encoding and Signaling** The physical layer is responsible for various encoding and signaling functions that transform the data from bits that reside within a computer or another device into signals that can be sent over the network.

> **编码与信令（Encoding and Signaling）**：物理层负责各种编码和信令功能，将计算机或其他设备内部的比特数据转换为能够在网络上传输的信号。

**Data Transmission and Reception** After encoding the data appropriately, the physical layer actually transmits the data, and of course, receives it. (This applies equally to wired and wireless networks, even if there is no tangible cable in a wireless network.)

> **数据发送与接收（Data Transmission and Reception）**：在对数据进行适当编码之后，物理层实际负责发送数据，当然也负责接收数据。（这一点同样适用于有线网络和无线网络，即便无线网络中并没有实体线缆。）

**Topology and Physical Network Design** The physical layer is also considered the domain of many hardware-related network design issues, such as local area network (LAN) and wide area network (WAN) topology.

> **拓扑与物理网络设计（Topology and Physical Network Design）**：物理层还被视为许多与硬件相关的网络设计问题的范畴，例如局域网（LAN）和广域网（WAN）的拓扑结构。

While the physical layer of a network primarily defines the hardware it uses, it is also closely related to the data link layer. Thus, it is not generally possible to define hardware at the physical layer independently from the technology being used at the data link layer. For example, Ethernet is a technology that describes specific types of cables and network hardware, but the physical layer of Ethernet can be isolated from its data link layer aspects only to a point. Though Ethernet cables are the physical layer, the cables’ maximum length is related closely to message format rules that exist at the data link layer.

> 虽然网络的物理层主要定义了所使用的硬件，但它与数据链路层也密切相关。因此，通常无法脱离数据链路层所使用的技术来独立定义物理层硬件。例如，以太网是一项描述特定类型线缆和网络硬件的技术，但以太网的物理层只能在一定程度上与其数据链路层特性相分离。尽管以太网线缆属于物理层，但线缆的最大长度却与数据链路层中的消息格式规则密切相关。

Furthermore, some technologies perform functions at the physical layer that are normally more closely associated with the data link layer. For example, it is common to have the physical layer perform low-level (bit-level) repackaging of data link layer frames for transmission. Error detection and correction may also be done at layer 1 in some cases, though most people would consider these layer 2 functions.

> 此外，某些技术会在物理层执行通常与数据链路层关系更密切的功能。例如，让物理层对数据链路层帧进行底层的（比特级）重新封装以便传输是很常见的做法。在某些情况下，差错检测与纠正也可能在第 1 层完成，尽管大多数人会将这些视为第 2 层的功能。

In many technologies, a number of physical layers can be used with a data link layer. The classic example is Ethernet, for which dozens of different physical layer implementations exist. Each implementation uses the same data link layer (possibly with slight variations).

> 在许多技术中，同一个数据链路层可以搭配多种不同的物理层。经典的例子是以太网，它拥有数十种不同的物理层实现，而每种实现都使用相同的数据链路层（可能略有差异）。

> **[Key Concept / 核心概念]**
>
> The lowest layer in the OSI Reference Model is the physical layer. It is the realm of networking hardware specifications, and is the place where technologies that perform data encoding, signaling, transmission, and reception functions reside. The physical layer is closely related to the data link layer.
>
> OSI 参考模型的最底层是物理层。它是网络硬件规范的领域，也是执行数据编码、信令、发送和接收功能的技术所在之处。物理层与数据链路层密切相关。

Many technologies further subdivide the physical layer into sublayers in order to allow different network media to be supported by the same technology, while sharing other functions at the physical layer that are common between the various media. A good example of this is the physical layer architecture used for Fast Ethernet, Gigabit Ethernet, and 10-Gigabit Ethernet.

> 许多技术会将物理层进一步划分为若干子层，以便让同一种技术能够支持不同的网络介质，同时共享各种介质之间通用的其他物理层功能。快速以太网（Fast Ethernet）、千兆以太网（Gigabit Ethernet）和万兆以太网（10-Gigabit Ethernet）所采用的物理层架构就是很好的例子。

> **[Note / 注意]**
>
> In some contexts, the physical layer technology that’s used to convey bits across a network or communications line is called a transport method (not to be confused with the OSI transport layer, layer 4).
>
> 在某些语境中，用于在网络或通信线路上传送比特的物理层技术被称为“传输方法”（transport method），切勿将其与 OSI 第 4 层的传输层（transport layer）混淆。

## Data Link Layer (Layer 2) / 数据链路层（第 2 层）

The second-lowest layer (layer 2) in the OSI Reference Model stack is the data link layer, often called simply the link layer, or abbreviated DLL. The data link layer is where many wired and wireless LAN technologies primarily function. For example, Ethernet, Token Ring, FDDI, and 802.11 (wireless Ethernet or Wi-Fi) are all sometimes called data link layer technologies. The set of devices connected at the data link layer is commonly considered a simple network (as opposed to an internetwork, which is a collection of networks connected at layer 3).

> OSI 参考模型协议栈中自底向上的第二层（第 2 层）是数据链路层（data link layer），通常简称为链路层，或缩写为 DLL。许多有线和无线局域网技术主要都在数据链路层发挥作用。例如，以太网、令牌环（Token Ring）、FDDI 和 802.11（无线以太网或 Wi-Fi）有时都被称为数据链路层技术。在数据链路层互连的设备集合通常被视为一个单一网络（与在第 3 层将多个网络互连而成的互连网络/网际网相对）。

The data link layer is often conceptually divided into two sublayers: logical link control (LLC) and media access control (MAC). This split is based on the architecture used in the IEEE 802 Project, which is the IEEE working group responsible for creating the standards that define many networking technologies. By separating LLC and MAC functions, interoperability of different network technologies is made easier, as explained in the discussion of networking models in Chapter 5.

> 数据链路层在概念上常被划分为两个子层：逻辑链路控制（LLC）和介质访问控制（MAC）。这种划分源于 IEEE 802 项目的架构，IEEE 802 是负责制定众多网络技术标准的 IEEE 工作组。正如第 5 章关于网络模型的讨论中所解释的那样，将 LLC 和 MAC 功能分离能够让不同网络技术之间的互操作变得更加容易。

The following are the key tasks performed at the data link layer:

> 以下是数据链路层执行的核心任务：

**Logical Link Control (LLC)** Logical link control refers to the functions required for the establishment and control of logical links between local devices on a network. This is usually considered a sublayer; it provides services to the network layer above it and hides the rest of the details of the data link layer, which allows different technologies to work seamlessly with the higher layers. Most LAN technologies use the IEEE 802.2 LLC protocol to implement this part of the data link layer.

> **逻辑链路控制（LLC）**：逻辑链路控制是指在网络中的本地设备之间建立和控制逻辑链路所需的功能。它通常被视为一个子层，向上方的网络层提供服务，并隐藏数据链路层的其余细节，从而使不同技术能够与更高层无缝协作。大多数局域网技术都使用 IEEE 802.2 LLC 协议来实现数据链路层的这一部分。

**Media Access Control (MAC)** This refers to the procedures used by devices to control access to the network medium. Since many networks use a shared medium (such as a single network cable, or a series of cables that are electrically connected into a single virtual medium), it is necessary to have rules for managing the medium to avoid conflicts. For example, Ethernet uses the CSMA/CD method of media access control, while Token Ring uses token passing.

> **介质访问控制（MAC）**：这是指设备用于控制对网络介质访问的规程。由于许多网络使用共享介质（例如单根网络线缆，或在电气上连接成一个单一虚拟介质的一组线缆），因此需要制定管理介质的规则以避免冲突。例如，以太网使用 CSMA/CD 方式进行介质访问控制，而令牌环则使用令牌传递（token passing）。

**Data Framing** The data link layer is responsible for data framing, which is the final encapsulation of higher-level messages into frames that are sent over the network at the physical layer.

> **数据成帧（Data Framing）**：数据链路层负责数据成帧，即将高层消息进行最终封装，打包为帧（frame），交由物理层通过网络发送出去。

**Addressing** The data link layer is the lowest layer in the OSI model that is concerned with addressing. It labels information with a particular destination location. Each device on a network has a unique number that is used by the data link layer protocol to ensure that data intended for a specific machine gets to it properly. This is usually called a hardware address (since it is intimately related with low-level hardware) or a MAC address (after the MAC function described earlier).

> **寻址（Addressing）**：数据链路层是 OSI 模型中涉及寻址的最底层，它为信息标注特定的目标位置。网络上的每台设备都有一个唯一编号，数据链路层协议利用该编号确保发往特定机器的数据能够准确送达。这一编号通常被称为硬件地址（因为它与底层硬件紧密相关）或 MAC 地址（得名于前面介绍的 MAC 功能）。

**Error Detection and Handling** The data link layer handles errors that occur at the lower levels of the network stack. For example, a cyclic redundancy check (CRC) field is often calculated based on the frame’s contents and then included in it. This can be employed to allow the station receiving data to detect if it was received correctly.

> **差错检测与处理（Error Detection and Handling）**：数据链路层处理发生在网络协议栈底层的错误。例如，通常会根据帧的内容计算一个循环冗余校验（CRC）字段并将其附加在帧中，接收数据的站点可以利用该字段来检测数据是否正确接收。

**Physical Layer Standards** The physical layer and the data link layer are very closely related. The requirements for the physical layer of a network are often part of the data link layer standard that describes a particular technology. Certain physical-layer hardware and encoding aspects are specified by the data link layer technology being used. The best example of this is the Ethernet standard, IEEE 802.3, which specifies not just how Ethernet works at the data link layer, but also its various physical layers.

> **物理层标准（Physical Layer Standards）**：物理层和数据链路层关系极为紧密。对网络物理层的要求往往是描述某项特定技术的数据链路层标准的一部分。某些物理层硬件和编码方面的规范是由所采用的数据链路层技术来指定的。最好的例子是以太网标准 IEEE 802.3，它不仅规定了以太网在数据链路层如何工作，还规定了它的各种物理层规范。

> **[Key Concept / 核心概念]**
>
> The second OSI Reference Model layer is the data link layer. This is where most LAN and wireless LAN technologies are defined. Layer 2 is responsible for logical link control (LLC), media access control (MAC), hardware addressing, error detection and handling, and defining physical layer standards. It is often divided into the LLC and MAC sublayers based on the IEEE 802 Project that uses that architecture.
>
> OSI 参考模型的第二层是数据链路层，大多数局域网和无线局域网技术都在这一层定义。第 2 层负责逻辑链路控制（LLC）、介质访问控制（MAC）、硬件寻址、差错检测与处理，以及定义物理层标准。基于采用该架构的 IEEE 802 项目，数据链路层通常被划分为 LLC 和 MAC 两个子层。

Many types of hardware are associated with the data link layer. Network interface cards typically implement a specific data link layer technology, so they are often called Ethernet cards, Token Ring cards, and so on. There are also a number of network interconnection devices that are said to operate at layer 2 in whole or in part because they make decisions about what to do with data they receive by looking at data link layer frames. These devices include most bridges, switches, and brouters, though the latter two also encompass functions performed by layer 3.

> 许多类型的硬件都与数据链路层有关。网卡通常实现某种特定的数据链路层技术，因此常被称为以太网卡、令牌环网卡等。此外，还有一些网络互连设备被称为全部或部分工作在第 2 层，因为它们通过检查数据链路层帧来决定如何处理接收到的数据。这类设备包括大多数网桥（bridge）、交换机（switch）和桥路器（brouter），不过后两者也包含由第 3 层执行的功能。

Some of the most popular technologies and protocols generally associated with layer 2 are Ethernet, Token Ring, FDDI (plus CDDI), HomePNA, IEEE 802.11, Asynchronous Transfer Mode (ATM), TCP/IP’s Serial Line Interface Protocol (SLIP), and TCP/IP’s Point-to-Point Protocol (PPP).

> 通常与第 2 层相关联的一些最流行技术和协议包括：以太网、令牌环、FDDI（以及 CDDI）、HomePNA、IEEE 802.11、异步传输模式（ATM）、TCP/IP 的串行线路接口协议（SLIP）以及 TCP/IP 的点对点协议（PPP）。

## Network Layer (Layer 3) / 网络层（第 3 层）

The third-lowest layer of the OSI Reference Model is the network layer. If the data link layer defines the boundaries of what is considered a network, the network layer defines how internetworks (interconnected networks) function. The network layer is the lowest one in the OSI model that is concerned with actually getting data from one computer to another even if it is on a remote network; in contrast, the data link layer only deals with devices that are local to each other.

> OSI 参考模型自底向上的第三层是网络层（network layer）。如果说数据链路层界定了单一网络的边界，那么网络层则定义了互连网络（internetwork，即相互连接的多个网络）如何运作。网络层是 OSI 模型中关注如何将数据从一台计算机实际送达另一台计算机（即便目标位于远程网络）的最底层；相比之下，数据链路层只处理彼此处于同一本地网络中的设备。

While layers 2 through 6 all act as fences between the layers above and below them, the network layer is particularly important in terms of separating higher and lower-layer functions. It is here that the transition really begins from the more abstract functions of the higher layers—which don’t concern themselves as much with data delivery—into the specific tasks required to get data to its destination. (The transport layer continues this abstraction transition as you go up the OSI protocol stack.)

> 虽然第 2 层到第 6 层都在其上下层之间起到了隔离屏障的作用，但网络层在分隔高层功能与底层功能方面尤为关键。正是在这一层，系统真正开始从高层较为抽象的功能（不太关心具体的数据投递过程）过渡到将数据送达目的地所需的具体任务。（当你沿 OSI 协议栈继续向上移动时，传输层会延续这一抽象过渡过程。）

Some of the specific jobs normally performed by the network layer include the following:

> 网络层通常执行的一些具体工作包括：

**Logical Addressing** Every device that communicates over a network has a logical address associated with it, which identifies the device regardless of its particular location. This is sometimes called a layer 3 address. For example, on the Internet, the Internet Protocol (IP) is the network layer protocol and every machine has an IP address. Logical addresses are independent of particular hardware and must be unique across an entire internetwork.

> **逻辑寻址（Logical Addressing）**：在网络上进行通信的每台设备都关联有一个逻辑地址，无论该设备位于何处，都可以借此识别它。这种地址有时也称为第 3 层地址。例如，在互联网上，网际协议（IP）是网络层协议，每台机器都有一个 IP 地址。逻辑地址独立于特定硬件，并且在整个互连网络中必须保持唯一。

> **[Note / 注意]**
>
> Addressing is done at the data link layer as well, but those addresses refer to local physical devices.
>
> 数据链路层也会进行寻址，但那些地址指向的是本地物理设备。

**Routing** The defining function of the network layer is routing—moving data across a series of interconnected networks. It is the job of the devices and software routines that function at the network layer to handle incoming packets from various sources, determine their final destination, and then figure out where they need to be sent to get them where they are supposed to go. (You’ll find a more complete discussion of routing in the OSI model in the section covering indirect device connection in Chapter 5.)

> **路由（Routing）**：网络层的核心标志性功能是路由——即在一系列互连的网络之间转发数据。工作在网络层的设备和软件例程负责处理来自不同源头的传入数据包，确定其最终目的地，并计算出应当将其发往何处才能到达目标。（你可以在第 5 章关于间接设备连接的章节中找到对 OSI 模型中路由机制的更完整讨论。）

**Datagram Encapsulation** The network layer normally encapsulates messages received from higher layers by placing them into datagrams (also called packets) with a network layer header (the previous chapter discusses encapsulation).

> **数据报封装（Datagram Encapsulation）**：网络层通常将从高层接收到的消息放入带有网络层首部的数据报（datagram，也称为数据包/分组，packet）中，从而完成封装（上一章已讨论过封装概念）。

**Fragmentation and Reassembly** The network layer must send messages down to the data link layer for transmission. Some data link layer technologies limit the length of any message that can be sent. If the packet that the network layer wants to send is too large, the network layer must split the packet up (fragment it), send each piece to the data link layer, and then have the pieces reassembled once they arrive at the network layer on the destination machine. The IP is the best-known example of a protocol that performs these functions; see Chapter 22 for a discussion of IP datagram fragmentation.

> **分片与重组（Fragmentation and Reassembly）**：网络层必须将消息向下传递给数据链路层进行传输，而某些数据链路层技术对可发送消息的长度有所限制。如果网络层要发送的数据包过大，网络层就必须将该数据包拆分（分片，fragment），将每个分片交给数据链路层发送，待它们到达目标机器的网络层后再重新组装起来。IP 是执行这类功能最著名的协议示例；有关 IP 数据报分片的讨论，请参见第 22 章。

**Error Handling and Diagnostics** The network layer uses special protocols to allow devices that are logically connected (or that are trying to route traffic) to exchange information about the status of hosts on the network or the devices themselves.

> **差错处理与诊断（Error Handling and Diagnostics）**：网络层使用专用协议，允许在逻辑上相连的设备（或试图路由流量的设备）交换有关网络中主机状态或设备自身状态的信息。

Network layer protocols offer either connection-oriented or connectionless services for delivering packets across the network. Connectionless ones are far more common at the network layer. In many protocol suites, the network layer protocol is connectionless, and connection-oriented services are provided by the transport layer. For example, in TCP/IP, IP is connectionless, while the layer 4 Transmission Control Protocol (TCP) is connection-oriented. Connection-oriented and connectionless protocols are discussed thoroughly in Chapter 1.

> 网络层协议为跨网络投递数据包提供面向连接或无连接的服务。在网络层，无连接服务要常见得多。在许多协议族中，网络层协议是无连接的，而面向连接的服务则由传输层提供。例如，在 TCP/IP 中，IP 是无连接的，而第 4 层的传输控制协议（TCP）是面向连接的。第 1 章对面向连接和无连接协议进行了详尽的讨论。

The most common network layer protocol is IP, which is why I have already mentioned it a couple of times. IP is the backbone of the Internet and the foundation of the entire TCP/IP protocol suite. There are also several protocols directly related to IP that work with it at the network layer, such as IPsec, IP NAT, and Mobile IP. The Internet Control Message Protocol (ICMP) is the main error-handling and control protocol that is used along with IP. Another notable network layer protocol outside the TCP/IP world is the Novell Internetworking Packet Exchange (IPX) protocol.

> 最常见的网络层协议是 IP，这也是我此前已多次提及它的原因。IP 是互联网的支柱，也是整个 TCP/IP 协议族的基石。此外，还有若干与 IP 直接相关并在网络层与之协同工作的协议，例如 IPsec、IP NAT 和移动 IP（Mobile IP）。互联网控制报文协议（ICMP）是与 IP 配合使用的主要差错处理与控制协议。在 TCP/IP 体系之外，另一个知名的网络层协议是 Novell 的网际分组交换（IPX）协议。

> **[Key Concept / 核心概念]**
>
> The OSI Reference Model’s third layer is the network layer. This is one of the most important layers in the model; it is responsible for the tasks that link together individual networks into internetworks. Network layer functions include internetwork-level addressing, routing, datagram encapsulation, fragmentation and reassembly, and certain types of error handling and diagnostics. The network layer and transport layer are closely related to each other.
>
> OSI 参考模型的第三层是网络层。这是模型中最重要的层次之一，负责将各个独立的网络连接成互连网络。网络层的功能包括互连网络级寻址、路由、数据报封装、分片与重组，以及特定类型的差错处理与诊断。网络层与传输层彼此密切相关。

The network interconnection devices that operate at the network layer are usually called routers. They are responsible for the routing functions I have mentioned, because they receive packets as they are sent along each “hop” of a route and send them on the next leg of their trip. They communicate with each other using routing protocols in order to determine the best routes for sending traffic efficiently. So-called brouters also reside, at least in part, at the network layer, as do the rather obviously named layer 3 switches.

> 工作在网络层的网络互连设备通常称为路由器（router）。它们承担前述的路由功能，在路径的每一“跳”（hop）上接收数据包并将其转发至旅程的下一段。路由器之间通过路由协议相互通信，以确定高效转发流量的最佳路径。所谓的桥路器（brouter）至少有部分功能位于网络层，顾名思义的三层交换机（layer 3 switch）亦然。

## Transport Layer (Layer 4) / 传输层（第 4 层）

The fourth layer of the OSI Reference Model protocol stack is the transport layer, also called the middle layer. The transport layer is in some ways part of both the lower and upper groups of layers in the OSI model. It is more often associated with the lower layers, because it concerns itself with the transport of data, but its functions are also somewhat high level, resulting in its having a fair bit in common with layers 5 through 7 as well.

> OSI 参考模型协议栈的第四层是传输层（transport layer），也被称为中间层。从某种意义上说，传输层同时兼具 OSI 模型底层组与高层组的特征。人们更常将它归入底层，因为它关注的是数据的传输；但它的功能又具有一定的高层属性，使其与第 5 层至第 7 层也颇多共通之处。

You’ll recall that layers 1 through 3 are concerned with the actual packaging, addressing, routing, and delivery of data. The physical layer handles the bits, the data link layer deals with local networks, and the network layer handles routing between networks. The transport layer, in contrast, is sufficiently conceptual that it no longer concerns itself with these nuts-and-bolts matters. It relies on the lower layers to move data between devices.

> 回顾一下，第 1 层至第 3 层关注的是数据的实际封装、寻址、路由和投递：物理层处理比特，数据链路层处理本地网络，网络层处理网络之间的路由。相比之下，传输层已经足够抽象，不再操心这些底层琐事，而是依赖下层在设备之间搬运数据。

The transport layer acts as a liaison of sorts between the abstract world of applications at the higher layers and the concrete functions of layers 1 to 3. Its overall job is to provide the necessary functions to enable communication between software application processes on different computers, which encompasses a number of different but related duties.

> 传输层在高层抽象的应用程序世界与第 1 至第 3 层的具体功能之间扮演着某种联络官的角色。它的总体职责是提供必要的功能，使不同计算机上的软件应用进程能够相互通信，这涵盖了一系列不同但彼此关联的任务。

Because modern computers are multitasking, many different software applications may be trying to send and receive data to the same machine at any given point. The transport layer is charged with providing a means by which these applications can all send and receive data using the same lower-layer protocol implementation. Thus, it is sometimes said to be responsible for end-to-end or host-to-host transport (in fact, the equivalent layer in the TCP/IP model is called the host-to-host transport layer).

> 由于现代计算机是多任务的，在任意时刻都可能有许多不同的软件应用程序试图在同一台机器上收发数据。传输层的职责在于提供一种机制，使这些应用程序都能够共用同一个底层协议实现来收发数据。因此，人们有时称传输层负责端到端（end-to-end）或主机到主机（host-to-host）的传输（事实上，TCP/IP 模型中的对应层次就被称为主机到主机传输层）。

To accomplish this communication between processes, the transport layer must perform several different but related jobs. For transmission, it must track the data from each application, then combine it into a single flow of data to send to the lower layers. The device receiving information must reverse these operations, fragment the data, and funnel it to the appropriate recipient processes. The transport layer is also responsible for defining the means by which potentially large amounts of application data are fragmented for transmission.

> 为了实现进程之间的这种通信，传输层必须执行若干不同但相关的工作。在发送端，它必须跟踪来自每个应用程序的数据，然后将其合并为单一的数据流交给下层发送。接收信息的设备则必须逆向执行这些操作，将数据拆分并分发给相应的目标接收进程。传输层还负责定义如何将可能非常庞大的应用数据切分以便传输。

The transport layer is also responsible for providing connection services for the protocols and applications that run at the levels above it. These can be categorized as either connection-oriented services or connectionless services, and each has its uses. While connection-oriented services can be handled at the network layer, they are more often seen in the transport layer in the real world. (Some protocol suites, such as TCP/IP, provide both a connection-oriented and a connectionless transport layer protocol that suits the needs of different applications.)

> 传输层还负责为运行在其上层的协议和应用程序提供连接服务。这些服务可分为面向连接的服务和无连接的服务，各有用途。尽管面向连接的服务也可以在网络层处理，但在现实世界中更常见于传输层。（某些协议族，如 TCP/IP，同时提供了面向连接和无连接两种传输层协议，以满足不同应用程序的需求。）

The transport layer is also where functions are normally included for adding features to end-to-end data transport. Whereas network layer protocols are normally concerned with just “best-effort” communications for which delivery is not guaranteed, transport layer protocols are given intelligence in the form of algorithms that ensure the reliable and efficient communication between devices. This intelligence encompasses several related jobs, including lost transmission detection and handling, and managing the rate at which data is sent in order to ensure that the receiving device is not overwhelmed.

> 传输层通常还包含用于增强端到端数据传输特性的功能。网络层协议通常只关心“尽力而为”（best-effort）的通信，不保证数据一定送达；而传输层协议则被赋予了算法形式的智能，以确保设备之间实现可靠且高效的通信。这种智能涵盖多项相关工作，包括丢包检测与处理，以及控制数据发送速率以确保接收设备不会被数据淹没。

Transmission quality—ensuring that transmissions are received as sent—is so important that some networking books define the transport layer on the basis of reliability and flow-control functions. However, not all transport layer protocols provide these services. Just as a protocol suite may have a connection-oriented and a connectionless transport layer protocol, it may also have one transport layer protocol that provides reliability and data management services, and one that doesn’t. Again, this is the case with TCP/IP: There is one main transport layer protocol, TCP, that includes reliability and flow-control features, and a second, User Datagram Protocol (UDP), that doesn’t.

> 传输质量——即确保数据按发送时的原样被接收——是如此重要，以至于一些网络教材直接以可靠性和流量控制功能来定义传输层。然而，并非所有传输层协议都提供这些服务。正如一个协议族可能同时拥有面向连接和无连接的传输层协议一样，它也可能包含一个提供可靠性与数据管理服务的传输层协议，以及另一个不提供这些服务的传输层协议。TCP/IP 再次印证了这一点：它有一个包含可靠性和流量控制特性的主传输层协议 TCP，以及第二个不具备这些特性的用户数据报协议（UDP）。

Let’s look at the specific functions often performed at the transport layer in more detail:

> 下面我们更详细地看看传输层通常执行的具体功能：

**Process-Level Addressing** Addressing at the transport layer is used to differentiate between software programs. This is part of what enables many different software programs to use a network layer protocol simultaneously. The best example of transport-layer process-level addressing is the TCP and UDP port mechanism that’s used in TCP/IP, which allows applications to be individually referenced on any TCP/IP device.

> **进程级寻址（Process-Level Addressing）**：传输层的寻址用于区分不同的软件程序，这是使众多不同软件程序能够同时使用同一个网络层协议的关键组成部分。传输层进程级寻址的最佳示例是 TCP/IP 中使用的 TCP 和 UDP 端口（port）机制，它使得任何 TCP/IP 设备上的应用程序都可以被单独标识和引用。

**Multiplexing and Demultiplexing** Using the process-level addresses, transport layer protocols on a sending device multiplex the data received from many application programs for transport, combining them into a single stream of data to be sent. The same protocols receive data and then demultiplex it from the incoming stream of datagrams, and direct each one to the appropriate recipient application processes.

> **多路复用与多路分解（Multiplexing and Demultiplexing）**：借助进程级地址，发送设备上的传输层协议将从多个应用程序接收到的数据进行多路复用，合并为单一数据流进行传输。同一协议在接收数据时，则从传入的数据报流中将其多路分解，并将每份数据准确导向对应的目标应用进程。

**Segmentation, Packaging, and Reassembly** The transport layer segments the large amounts of data it sends over the network into smaller pieces on the source machine, and then reassembles them on the destination machine. This function is similar to the fragmentation function of the network layer. Just as the network layer fragments messages to fit the limits of the data link layer, the transport layer segments messages to suit the requirements of the underlying network layer.

> **分段、封装与重组（Segmentation, Packaging, and Reassembly）**：传输层在源机器上将待通过网络发送的大量数据切分成较小的数据段，然后在目标机器上将其重新组装。这一功能与网络层的分片功能类似：正如网络层对消息进行分片以适应数据链路层的长度限制，传输层对消息进行分段以契合底层网络层的要求。

**Connection Establishment, Management, and Termination** Transport layer connection-oriented protocols are responsible for the series of communications required to establish a connection, maintain it as data is sent over it, and then terminate the connection when it is no longer required.

> **连接建立、管理与终止（Connection Establishment, Management, and Termination）**：传输层的面向连接协议负责建立连接所需的一系列通信交互，在数据传输期间维护连接，并在不再需要时终止连接。

**Acknowledgments and Retransmissions** As mentioned earlier, the transport layer is where many protocols that guarantee reliable delivery of data are implemented. This is done using a variety of techniques, most commonly by combining acknowledgment and retransmission timers. The sending device starts a timer on each occasion that data is sent; if the data is received, the recipient sends back an acknowledgment to the sender to indicate successful transmission. If no acknowledgment is returned before the timer expires, the data is retransmitted. Other algorithms and techniques are usually required to support this basic process.

> **确认与重传（Acknowledgments and Retransmissions）**：如前所述，许多保证数据可靠投递的协议都是在传输层实现的。这需要借助多种技术，最常见的是将确认（acknowledgment）机制与重传定时器（retransmission timer）结合使用。发送设备每次发送数据时都会启动一个定时器；如果数据顺利到达，接收方会向发送方发回一条确认消息以表明传输成功。如果在定时器超时前未收到确认，发送方就会重传该数据。通常还需要其他算法和技术来支持这一基本流程。

**Flow Control** Transport layer protocols that offer reliable delivery also often implement flow-control features. These features allow one device in a communication to specify to another that it must throttle back the rate at which it is sending data. This will prevent the receiver from being bogged down with data. These features allow mismatches in speed between sender and receiver to be detected and handled.

> **流量控制（Flow Control）**：提供可靠投递的传输层协议通常还会实现流量控制特性。这些特性允许通信中的一方告知另一方必须降低发送数据的速率，从而防止接收方因处理不及而被数据压垮，使发送方与接收方之间的速率不匹配问题能够得到检测和处理。

> **[Key Concept / 核心概念]**
>
> The fourth and middle OSI Reference Model layer is the transport layer. This layer represents the transition point between the lower layers that deal with data delivery issues, and the higher ones that work with application software. The transport layer is responsible for enabling end-to-end communication between application processes, which it accomplishes in part through the use of process-level addressing and multiplexing or demultiplexing. Transport layer protocols are responsible for segmenting application data into blocks for transmission and may be either connection-oriented or connectionless. Protocols at this layer also often provide data delivery management services such as reliability and flow control.
>
> OSI 参考模型的第四层即中间层是传输层。这一层是处理数据投递问题的底层与面向应用软件的高层之间的过渡点。传输层负责实现应用进程之间的端到端通信，其中部分工作通过进程级寻址以及多路复用/多路分解来完成。传输层协议负责将应用数据分段为数据块进行传输，既可以是面向连接的，也可以是无连接的。该层协议还常提供可靠性和流量控制等数据投递管理服务。

In theory, the transport and network layers are distinct, but in practice, they are often very closely related to each other. You can see this easily just by looking at the names of common protocol stacks. They are often named after the layer 3 and 4 protocols in the suite, thereby implying their close relationship. For example, the name TCP/IP comes from the suite’s most commonly used transport layer protocol (TCP) and network layer protocol (IP). Similarly, the Novell NetWare suite is often called IPX/SPX for its layer 3 (IPX) and layer 4 (Sequenced Packet Exchange, or SPX) protocols.

> 在理论上，传输层与网络层是相互独立的，但在实践中，它们往往关系极为密切。只需看看常见协议栈的名称就能轻易发现这一点——它们常常以该协议族中的第 3 层和第 4 层协议来命名，由此可见二者联系之紧密。例如，TCP/IP 这一名称就源自该协议族中最常用的传输层协议（TCP）和网络层协议（IP）。类似地，Novell NetWare 协议族常被称为 IPX/SPX，正是得名于它的第 3 层协议（IPX）和第 4 层协议（顺序分组交换协议，即 SPX）。

Typically, specific transport layer protocols use the network layers in the same family. You won’t often find a network using the transport layer protocol from one suite and the network layer protocol from another. The most commonly used transport layer protocols are TCP and UDP in the TCP/IP suite, SPX in the NetWare protocol suite, and NetBEUI in the NetBIOS/NetBEUI/NBF suite (though NetBEUI is more difficult to categorize).

> 通常，特定的传输层协议会使用同一协议族中的网络层协议，你很少会见到一个网络混用来自不同协议族的传输层协议和网络层协议。最常用的传输层协议包括 TCP/IP 协议族中的 TCP 和 UDP、NetWare 协议族中的 SPX，以及 NetBIOS/NetBEUI/NBF 协议族中的 NetBEUI（尽管 NetBEUI 较难归类）。

## Session Layer (Layer 5) / 会话层（第 5 层）

The fifth layer in the OSI Reference Model is the session layer. As you proceed up the OSI layer stack from the bottom, the session layer is the first one where essentially all practical matters related to the addressing, packaging, and delivery of data are left behind; they are functions of layers 4 and below. The session layer is the lowest of the three upper layers, which, as a group, are concerned mainly with software application issues and not with the details of network and internetwork implementation.

> OSI 参考模型的第五层是会话层（session layer）。当你从底向上沿着 OSI 协议栈移动时，会话层是第一个基本不再涉及数据寻址、封装和投递等实际事务的层次——那些都是第 4 层及以下各层的功能。会话层是三个高层中的最底层，这三个高层整体上主要关注软件应用相关的问题，而不关心网络和互连网络的实现细节。

The name session layer is telling: It is designed to allow devices to establish and manage sessions. In general terms, a session is a persistent logical linking of two software application processes that allows them to exchange data over time. In some discussions, these sessions are called dialogs, and, in fact, they are roughly analogous to a telephone call made between two people.

> “会话层”这一名称非常直观：它旨在允许设备建立和管理会话（session）。广义而言，会话是两个软件应用进程之间持久的逻辑链接，使其能够在一段时间内持续交换数据。在某些讨论中，这些会话也被称为对话（dialog）；事实上，它们大致类似于两个人之间的一次通话。

Session layer protocols primarily provide the necessary means for setting up, managing, and ending sessions. In fact, in some ways, session-layer software products resemble sets of tools more than specific protocols. These session-layer tools are normally provided to higher-layer protocols through command sets that are often called application program interfaces or APIs.

> 会话层协议主要提供建立、管理和结束会话所需的手段。事实上，从某些方面来看，会话层软件产品更像是一套工具集，而非某个具体的协议。这些会话层工具通常以命令集的形式提供给更高层的协议，这些命令集常被称为应用程序编程接口（application program interface，简称 API）。

Common APIs include NetBIOS, TCP/IP Sockets, and Remote Procedure Calls (RPCs). APIs allow an application to easily accomplish certain high-level communications over the network by using a standardized set of services. Most of these session-layer tools are of primary interest to the developers of application software. The programmers use the APIs to write software that is able to communicate using TCP/IP without developers having to know the implementation details of how TCP/IP works.

> 常见的 API 包括 NetBIOS、TCP/IP 套接字（Sockets）以及远程过程调用（RPC）。API 使应用程序能够通过一套标准化的服务轻松地在网络上完成某些高层通信。这类会话层工具大多主要面向应用软件开发者。程序员利用这些 API 编写能够通过 TCP/IP 进行通信的软件，而无需了解 TCP/IP 底层工作原理的实现细节。

For example, the Sockets interface lies conceptually at layer 5 and is used by TCP/IP application programmers to create sessions between software programs over the Internet on the UNIX operating system. Windows Sockets similarly lets programmers create Windows software that is Internet capable and able to interact easily with other software that uses that interface. (Strictly speaking, Sockets is not a protocol, but rather a programming method.)

> 例如，Sockets 接口在概念上位于第 5 层，TCP/IP 应用程序员在 UNIX 操作系统上使用它来在互联网上的软件程序之间创建会话。类似地，Windows Sockets 让程序员能够开发具备互联网功能的 Windows 软件，并能轻松与其他使用该接口的软件交互。（严格来说，Sockets 并不是一种协议，而是一种编程方法。）

> **[Note / 注意]**
>
> The boundaries between layers start to blur once you get to the session layer. This makes it hard to categorize what exactly belongs at layer 5, and some technologies really span layers 5 through 7. In the world of TCP/IP in particular, it is not common to identify protocols that are specific to the OSI session layer.
>
> 一旦到了会话层，各层之间的界限就开始变得模糊。这使得准确划分究竟哪些内容属于第 5 层变得困难，有些技术实际上跨越了第 5 层到第 7 层。尤其是在 TCP/IP 世界中，人们很少去区分专属于 OSI 会话层的协议。

> **[Key Concept / 核心概念]**
>
> The fifth layer in the OSI Reference Model is the session layer. As its name suggests, it is the layer intended to provide functions for establishing and managing sessions between software processes. Session layer technologies are often implemented as sets of software tools called application program interfaces (APIs), which provide a consistent set of services that allow programmers to develop networking applications without needing to worry about lower-level details of transport, addressing, and delivery.
>
> OSI 参考模型的第五层是会话层。顾名思义，该层旨在提供在软件进程之间建立和管理会话的功能。会话层技术通常以名为应用程序编程接口（API）的软件工具集形式实现，提供一致的服务集合，使程序员能够在开发网络应用程序时不必操心底层传输、寻址和投递的细节。

> **[Note / 注意]**
>
> The term “session” is somewhat vague, which means that there is sometimes disagreement on the specific functions that belong at the session layer, or about whether certain protocols belong at the session layer or not. To add to this potential confusion, there is the matter of differentiating between a connection and a session. Connections are normally the province of layer 4 and layer 3, yet a TCP connection, for example, can persist for a long time. The longevity of TCP connections makes them hard to distinguish from sessions (and there are some people who feel that the TCP/IP host-to-host transport layer really straddles OSI layers 4 and 5).
>
> “会话”一词本身有些含糊，这意味着人们有时会对究竟哪些具体功能属于会话层，或者某些协议是否属于会话层存在分歧。更令人容易混淆的是“连接”与“会话”之间的区分。连接通常是第 4 层和第 3 层的范畴，但例如一条 TCP 连接却可以持续很长时间。TCP 连接的这种持久性使其难以与会话区分开来（甚至有些人认为 TCP/IP 的主机到主机传输层实际上横跨了 OSI 的第 4 层和第 5 层）。

## Presentation Layer (Layer 6) / 表示层（第 6 层）

The presentation layer is the sixth layer of the OSI Reference Model protocol stack and second from the top. It differs from the other layers in two key respects. First, it has a much more limited and specific function than the other layers. Second, it is used much less often than the other layers and is not required by many types of communications.

> 表示层（presentation layer）是 OSI 参考模型协议栈的第六层，也是自顶向下的第二层。它在两个关键方面与其他各层有所不同：第一，它的功能比其他层要局限和专一得多；第二，它的使用频率远低于其他层，许多类型的通信并不需要它。

This layer deals with the presentation of data. More specifically, it is charged with taking care of any issues that might arise when data sent from one system needs to be viewed in a different way by the receiving system. The presentation layer also handles any special processing that must be done to data from the time an application tries to send it until the time it is sent over the network.

> 这一层处理数据的表示形式。更具体地说，当一个系统发送的数据需要以不同的方式被接收系统解读时，表示层负责处理由此产生的各种问题。此外，从应用程序尝试发送数据到数据实际通过网络发出的这段过程中，所有必须对数据执行的特殊处理也由表示层负责。

Here are some of the specific types of data-handling issues that the presentation layer handles:

> 以下是表示层处理的几种具体类型的数据处理问题：

**Translation** Many different types of computers can exist on the same network, such as PCs, Macs, UNIX systems, AS/400 servers, and mainframes. Each has many distinct characteristics and represents data in different ways (with different character sets, for example). The presentation layer hides the differences between machines.

> **格式转换（Translation）**：同一网络中可能存在多种不同类型的计算机，例如 PC、Mac、UNIX 系统、AS/400 服务器以及大型机。每种系统都有各自独特的特性，并以不同方式表示数据（例如使用不同的字符集）。表示层屏蔽了不同机器之间的这些差异。

**Compression** Compression (and decompression) may be done at the presentation layer to improve the throughput of data.

> **压缩（Compression）**：可以在表示层执行压缩（和解压缩），以提高数据的传输吞吐量。

**Encryption** Some types of encryption (and decryption) are performed at the presentation layer to ensure the security of the data as it travels down the protocol stack. For example, one of the most popular encryption schemes usually associated with the presentation layer is the Secure Sockets Layer (SSL) protocol. (Some encryption is done at lower layers in the protocol stack in technologies such as IPsec.)

> **加密（Encryption）**：某些类型的加密（和解密）在表示层执行，以确保数据沿协议栈向下传输时的安全性。例如，通常与表示层关联的最流行加密方案之一就是安全套接字层（SSL）协议。（另一些加密则在协议栈的更底层完成，例如 IPsec 等技术。）

The presentation layer is not always used in network communications because these functions mentioned are simply not always needed. Compression and encryption are usually considered optional, and translation features are needed only in certain circumstances. Also, the presentation layer’s functions may be performed at the application layer.

> 在网络通信中，表示层并非总是会被用到，因为上述功能并不总是必需的。压缩和加密通常被视为可选项，而格式转换功能也仅在特定情况下才需要。此外，表示层的功能也可以在应用层中完成。

> **[Note / 注意]**
>
> Since its translation job isn’t always needed, the presentation layer is commonly skipped by actual protocol stack implementations; in such implementations protocols at layer 7 may talk directly with those at layer 5. This is part of the reason why all of the functions at layers 5 through 7 may be included in the same software package, as described in the overview of layers and layer groupings in the previous chapter.
>
> 由于其转换工作并非总是需要，实际的协议栈实现通常会跳过表示层；在这类实现中，第 7 层的协议可以直接与第 5 层的协议对话。这也是第 5 层至第 7 层的所有功能可能会被整合进同一个软件包中的部分原因，正如上一章关于层次和层次分组的概述中所述。

> **[Key Concept / 核心概念]**
>
> The sixth OSI model layer is the presentation layer. Protocols at this layer take care of manipulation tasks that transform data from one representation to another, such as translation, compression, and encryption. In many cases, no such functions are required in a particular networking stack; if so, there may not be any protocol active at layer 6, so layer 7 may deal with layer 5.
>
> OSI 模型的第六层是表示层。该层协议负责将数据从一种表示形式转换为另一种表示形式的处理任务，例如格式转换、压缩和加密。在许多情况下，特定网络协议栈并不需要这类功能；此时第 6 层可能没有任何活动协议，第 7 层便直接与第 5 层交互。

## Application Layer (Layer 7) / 应用层（第 7 层）

At the very top of the OSI Reference Model stack of layers, you find layer 7, the application layer. Continuing the trend that you saw in layers 5 and 6, this one is also named very appropriately. The application layer is the one that is used by network applications. These programs are what actually implement the functions performed by users to accomplish various tasks over the network.

> 位于 OSI 参考模型协议栈最顶端的是第 7 层，即应用层（application layer）。延续第 5 层和第 6 层的命名风格，这一层的名字同样十分贴切。应用层是供网络应用程序使用的层次，正是这些程序实际实现了用户在网络上完成各类任务所需的功能。

It’s important to understand that what the OSI model calls an application is not exactly the same as what you normally think of as an application. In the OSI model, the application layer provides services for user applications to employ.

> 必须明白，OSI 模型中所说的“应用”与你平时理解的应用程序并不完全相同。在 OSI 模型中，应用层提供的是供用户应用程序调用的服务。

For example, when you use your web browser, that actual software is an application running on your PC. It doesn’t really reside at the application layer. Rather, it makes use of the services offered by a protocol that operates at the application layer, which is called the Hypertext Transfer Protocol (HTTP). The distinction between the browser and HTTP is subtle but important.

> 例如，当你使用网页浏览器时，浏览器软件本身是运行在你个人电脑上的一个应用程序，它并不真正驻留在应用层；相反，它调用的是运行在应用层的一个协议——超文本传输协议（HTTP）——所提供的服务。浏览器与 HTTP 之间的这一区别虽然微妙，却十分重要。

Not all user applications use the network’s application layer in the same way. Sure, your web browser, email client, and Usenet newsreader do, but if you open a file over the network with a text editor, that editor is not using the application layer—it just sees a file addressed with a name that has been mapped to a network somewhere else. The operating system redirects what the editor does, over the network.

> 并非所有用户应用程序都以相同的方式使用网络的应用层。诚然，你的网页浏览器、电子邮件客户端和 Usenet 新闻阅读器会直接使用应用层，但如果你用文本编辑器通过网络打开一个文件，该编辑器本身并没有使用应用层——它看到的只是一个文件名，而该文件名已被映射到网络上的某个位置，是由操作系统将编辑器的操作重定向到网络上的。

Similarly, not all uses of the application layer are by applications. The operating system itself can (and does) use services directly at the application layer.

> 同样，并非所有对应用层的使用都来自应用程序。操作系统本身也可以（并且确实会）直接使用应用层的服务。

That caveat aside, under normal circumstances, whenever you interact with a program on your computer that is designed specifically for use on a network, you are dealing directly with the application layer. For example, sending an email message, firing up a web browser, and using a chat program involve protocols that reside at the application layer.

> 撇开上述特例不谈，在正常情况下，每当你与计算机上专为网络使用而设计的程序交互时，你都是在直接与应用层打交道。例如，发送电子邮件、打开网页浏览器以及使用聊天程序，都涉及位于应用层的协议。

> **[Note / 注意]**
>
> There are dozens of different application layer protocols. Some of the most popular ones include HTTP, FTP, SMTP, DHCP, NFS, Telnet, SNMP, POP3, NNTP, and IRC. I describe all of these and more in Section III.
>
> 应用层协议有数十种之多，其中最流行的一些包括 HTTP、FTP、SMTP、DHCP、NFS、Telnet、SNMP、POP3、NNTP 和 IRC。我将在第三部分详细介绍所有这些协议以及更多其他协议。

As the top-of-the-stack layer, the application layer is the only one that does not provide any services to the layer above it in the stack—there isn’t one! Instead, it provides services to programs that want to use the network, and to you, the user. So the responsibilities at this layer are simply to implement the functions that are needed by users of the network and to issue the appropriate commands to make use of the services provided by the lower layers.

> 作为协议栈的最顶层，应用层是唯一不向协议栈中更上一层提供服务的层次——因为它上面已经没有别的层了！相反，它向希望使用网络的程序以及作为用户的你提供服务。因此，这一层的职责非常明确：实现网络用户所需的功能，并发出适当的命令以调用下层提供的服务。

> **[Key Concept / 核心概念]**
>
> The application layer is the seventh and highest layer in the OSI Reference Model. Application protocols that implement specific user applications and other high-level functions are defined at this layer. Since they are at the top of the stack, application protocols are the only ones that do not provide services to a higher layer; they use services provided by the layers below.
>
> 应用层是 OSI 参考模型的第七层，也是最高层。实现特定用户应用及其他高层功能的应用协议都在这一层定义。由于处于协议栈顶端，应用层协议是唯一不向更高层提供服务的协议；它们使用下层所提供的服务。

As you’ve seen, the distinctions between the top three layers in the OSI Model are not very clear. In the case of TCP/IP, this is exacerbated by the decision not to separate out the session, presentation, and application layer functions. All of the protocols mentioned earlier are from the TCP/IP protocol family, and some may cover all three of the top three OSI layers, two of them, or one; in the TCP/IP model, they are all just considered applications.

> 如你所见，OSI 模型中最高三层之间的界限并不十分清晰。在 TCP/IP 中，由于设计上决定不将会话层、表示层和应用层的功能拆分开来，这种模糊性更加明显。前面提到的所有协议都属于 TCP/IP 协议族，其中有些可能涵盖 OSI 最高三层的全部三层，有些涵盖其中两层，有些则只涵盖一层；但在 TCP/IP 模型中，它们全都统称为应用。

# Chapter 7: OSI Reference Model Summary / 第 7 章 OSI 参考模型总结

Many students of networking find the OSI Reference Model challenging to deal with. One main reason for this is that the model is somewhat abstract, making it hard to understand and even more difficult to apply to real networking situations. For this reason, I have included in this chapter a set of three tools that I hope will help you better understand and remember the OSI Reference Model’s layers and concepts: an analogy, a set of mnemonics, and a summary table of OSI model layers.

> 许多学习网络技术的读者都会觉得 OSI 参考模型颇具挑战性。其中一个主要原因是该模型较为抽象，不仅难以理解，要将其套用到实际网络场景中则更加困难。为此，我在本章中准备了三件工具，希望能帮助你更好地理解和记忆 OSI 参考模型的各层与核心概念：一个类比、一组助记口诀，以及一张 OSI 模型各层的汇总表。

## Understanding the OSI Model: An Analogy / 理解 OSI 模型：一个类比

I have attempted in this discussion of the OSI Reference Model to provide as much a plain English explanation of how it works as possible. However, there are situations in which a good analogy can accomplish what lots of descriptions cannot. So I am going to illustrate the key OSI model concepts by way of a real-life analogy. You can be the judge of whether it is a good analogy or not. Just remember that no analogy is perfect!

> 在讨论 OSI 参考模型的过程中，我一直尽量用通俗易懂的语言来解释它的工作原理。然而，有时候一个贴切的类比所能达到的效果，是大量文字说明所无法企及的。因此，我将通过一个现实生活中的类比来阐释 OSI 模型的核心概念。这个类比究竟好不好，由你来评判——只需记住，没有任何类比是十全十美的！

Our scenario seems relatively simple and common: The CEO of a Fortune 500 company needs to send a letter to the CEO of another company. Simple, right? Just like firing up your web browser and connecting to your favorite website is simple. However, in both cases, a lot goes on behind the scenes to make the communication happen. In the analogy shown in Table 7-1, I compare these real-world and cyber-world communications.

> 我们的场景看似相当简单且常见：一家《财富》500 强公司的 CEO 需要给另一家公司的 CEO 寄一封信。很简单，对吧？就像你打开网页浏览器访问自己最喜欢的网站一样简单。然而，在这两种情形下，幕后都发生了大量工作才让这次通信得以实现。在表 7-1 所示的类比中，我将现实世界与网络世界的这两种通信过程进行了对比。

![Table 7-1: OSI Reference Model Real-World Analogy](images/table_7_1.png)

![Table 7-1: OSI Reference Model Real-World Analogy (continued)](images/table_7_1_cont.png)

As you can see, the processes have a fair bit in common. The vertical communication and encapsulation are pretty obvious, as is the routing. Also implied is the horizontal communication that occurs logically—the two CEOs seem to be “connected” despite all that happens to enable this to occur. Similarly, in a way, the two assistants are logically connected as well, even though they never actually converse. Of course, this example is highly simplified in just about every way imaginable, so please don’t use it as a way of trying to learn about how TCP/IP works—or courier services, for that matter!

> 如你所见，这两个过程有着相当多的共同点。纵向通信与封装表现得非常明显，路由过程亦是如此。其中还隐含了逻辑上的横向通信——尽管幕后发生了诸多流转才促成此事，两位 CEO 看起来就像是直接“连通”的。同样，在某种意义上，两位行政助理之间也在逻辑上建立了连接，尽管他们从未真正交谈过。当然，这个例子在几乎所有能想到的方面都经过了高度简化，所以千万别用它来学习 TCP/IP 的实际运作原理——也别用它来了解快递公司的业务流程！

## Remembering the OSI Model Layers: Some Mnemonics / 记忆 OSI 模型各层：几个助记口诀

If you spend any amount of time at all dealing with networking design or implementation issues, or learning about how the various protocols operate, the names and numbers of the various layers will eventually become second nature. Many people, however, especially those just learning about networks, find it difficult to recall the names of all the layers, and especially, their exact order. For these people, a number of mnemonics have been created as memory aids. You probably remember mnemonics from elementary school. These are cute phrases in which each word starts with the first letter of an OSI model layer, arranged in the correct order. Some of these go in ascending layer number order, and some go in the other direction.

> 如果你花上一段时间研究网络设计或实现问题，或者学习各种协议的运作方式，各层的名称和编号最终都会烂熟于心。然而，许多人（尤其是网络初学者）往往很难记全所有层次的名称，更难记住它们的准确顺序。为此，人们创作了许多助记口诀作为记忆辅助。你可能还记得小学时用过的助记口诀——这些朗朗上口的短语中，每个单词的首字母按正确顺序对应 OSI 模型各层的首字母。其中一些口诀按层号从低到高排列，另一些则相反。

These two go from physical layer to application layer:

> 以下两句从物理层到应用层（自下而上，第 1 层至第 7 层）：

- Please Do Not Throw Sausage Pizza Away
- Please Do Not Touch Steve’s Pet Alligator

> - **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way（请别把香肠披萨扔掉）
> - **P**lease **D**o **N**ot **T**ouch **S**teve’s **P**et **A**lligator（请别碰史蒂夫的宠物鳄鱼）

And these go the other direction, from application to physical:

> 以下两句方向相反，从应用层到物理层（自上而下，第 7 层至第 1 层）：

- All People Seem To Need Data Processing (a popular one)
- All People Standing Totally Naked Don’t Perspire (hmm, that’s interesting!)

> - **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing（似乎所有人都需要数据处理——非常流行的一句）
> - **A**ll **P**eople **S**tanding **T**otally **N**aked **D**on’t **P**erspire（一丝不挂站着的人都不会出汗——嗯，挺有意思！）

For your convenience, I have illustrated all four of these in Figure 7-1.

> 为了方便你记忆，我在图 7-1 中将这四句口诀全部图示了出来。

![Figure 7-1: OSI Reference Model mnemonics / 图 7-1：OSI 参考模型助记口诀](images/fig_7_1.png)

Figure 7-1: OSI Reference Model mnemonics. These mnemonics may help you to remember the order of the OSI Reference Model layers.

> 图 7-1：OSI 参考模型助记口诀。这些助记口诀可以帮助你记住 OSI 参考模型各层的顺序。

Or try my own creation: All People Should Teach Networking Daily Please.

> 或者也可以试试我自己编的这句：**A**ll **P**eople **S**hould **T**each **N**etworking **D**aily **P**lease（请大家每天都教授网络知识吧）。

## Summarizing the OSI Model Layers: A Summary Chart / 总结 OSI 模型各层：汇总表

To assist you in quickly comparing the layers of the OSI Reference Model, and understanding where they are different and how they relate to each other, I’m offering you the summary chart shown in Table 7-2. It shows each layer’s name and number, describes its key responsibilities, talks about what type of data is generally handled at each layer, and also describes the scope of each layer in approximate terms. I also show some of the more common protocols that are associated with each layer.

> 为了帮助你快速对比 OSI 参考模型的各个层次，理解它们之间的差异以及彼此的关联，我在表 7-2 中提供了一张汇总表。该表列出了每一层的名称与编号，描述了其核心职责，说明了各层通常处理的数据类型，并大致界定了每一层的作用范围。此外，我还列出了一些与各层相关的常见协议。

The standard disclaimers still apply to this table. Namely, the layers aren’t always hard-fast; I haven’t listed every single protocol here, so some may really fit into more than one layer, and so on. In particular, note that many of the technologies listed as being in the data link layer are there because that is the layer where their primary functionality resides. In reality, most of these technologies include components in other layers, especially the physical layer.

> 常规的免责声明同样适用于这张表格：各层的划分并非总是泾渭分明；这里并未穷举所有协议，某些协议实际上可能跨越多个层次，等等。尤其需要注意的是，许多被列入数据链路层的技术之所以归在此处，是因为它们的主要功能位于该层；而在现实中，这些技术大多也包含其他层次（尤其是物理层）的组件。

![Table 7-2: OSI Reference Model Layer Summary](images/table_7_2.png)

![Table 7-2: OSI Reference Model Layer Summary (continued)](images/table_7_2_cont.png)

# Part I-3: TCP/IP Protocol Suite and Architecture / 第 I-3 部分：TCP/IP 协议族与架构

In the first two parts of this “TCP/IP Overview and Background Information” section, I have laid the groundwork for understanding how networks function in general terms. Now we can begin to turn our attention to the main subject of this book: TCP/IP.

> 在本节“TCP/IP 概述与背景信息”的前两部分中，我已经为从宏观上理解网络的工作原理奠定了基础。现在，我们可以开始将注意力转向本书的核心主题：TCP/IP。

Just as Ethernet rules the roost when it comes to local area network (LAN) technologies, and IEEE 802.11 is the boss of the wireless LAN (WLAN) world, TCP/IP dominates and even defines the world of modern internetworking, including the Internet.

> 正如以太网（Ethernet）在局域网（LAN）技术领域占据统治地位、IEEE 802.11 主导着无线局域网（WLAN）世界一样，TCP/IP 主导甚至定义了包括互联网（Internet）在内的现代网际互联世界。

Since TCP/IP is the subject of this entire book, you might be wondering why this part is so small, containing only a single chapter. The reason is that it provides only a high-level overview of the TCP/IP protocol suite. TCP/IP is a collection of several dozen constituent protocols and technologies. These are described in the following two sections of the book, which cover lower-layer and application protocols, respectively. These protocols are summarized in the TCP/IP introduction chapter that follows, which also provides a brief history of TCP/IP and describes its services and model.

> 既然 TCP/IP 是整本书的主题，你可能会好奇为什么这一部分篇幅如此之小，只包含短短一章。原因在于本部分仅提供对 TCP/IP 协议族的高层概述。TCP/IP 是由数十种组成协议与技术构成的集合，这些内容将在本书接下来的两个部分中分别展开介绍，涵盖底层协议与应用层协议。紧随其后的 TCP/IP 导论章节将对这些协议进行汇总，并简要回顾 TCP/IP 的发展历史，介绍其提供的服务及架构模型。

# Chapter 8: TCP/IP Protocol Suite and Architecture / 第 8 章 TCP/IP 协议族与架构

Named for two of its key protocols, the TCP/IP protocol suite has been in continual use and development for about three decades. In that time, it has evolved from an experimental technology that was used to hook together a handful of research computers to the powerhouse of the largest and most complex computer network in history: the global Internet, connecting together millions of networks and end devices.

> TCP/IP 协议族以其两个核心协议命名，已持续使用并演进了大约三十年。在这段时间里，它从一项仅用于连接少数科研计算机的实验性技术，发展成为驱动人类历史上规模最大、结构最复杂的计算机网络——全球互联网——的核心引擎，将数以百万计的网络和终端设备紧密连接在一起。

In this chapter, we begin a magical tour through the mystical world of TCP/IP with an overview and a brief look at its very interesting history. I discuss the services provided in TCP/IP networks and then explain the architectural model used under TCP/IP. I then provide a brief description of each of the most important TCP/IP protocols that are discussed in the remainder of the book.

> 在本章中，我们将以概述和一段颇具趣味的历史回顾为起点，开启深入 TCP/IP 奇妙世界的旅程。我会讨论 TCP/IP 网络所提供的服务，阐释 TCP/IP 所采用的架构模型，随后对本书余下章节将深入探讨的各项重要 TCP/IP 协议逐一作简要说明。

## TCP/IP Overview and History / TCP/IP 概述与历史

The best place to begin an examination of TCP/IP is probably with the name itself. In fact, TCP/IP consists of dozens of different protocols, of which two are usually considered the most important. The Internet Protocol (IP) is the primary OSI model network layer (layer 3) protocol that provides addressing, datagram routing, and other functions in an internetwork. The Transmission Control Protocol (TCP) is the primary transport layer (layer 4) protocol and is responsible for connection establishment and management, and reliable data transport between software processes on devices. Because these two protocols are so important, their abbreviations have come to represent the entire suite: TCP/IP.

> 审视 TCP/IP 的最佳切入点或许就是它的名称本身。事实上，TCP/IP 由数十种不同的协议组成，其中通常认为有两个最为重要。网际协议（IP，Internet Protocol）是对应 OSI 模型网络层（第 3 层）的核心协议，负责在网际网络中提供寻址、数据报路由以及其他功能；传输控制协议（TCP，Transmission Control Protocol）则是传输层（第 4 层）的核心协议，负责连接的建立与管理，以及设备软件进程之间的可靠数据传输。正因为这两个协议举足轻重，它们的缩写便逐渐成为了整个协议族的代称：TCP/IP。

IP and TCP are important because many of TCP/IP’s most critical functions are implemented at layers 3 and 4, where these protocols live. However, there is much more to TCP/IP than just TCP and IP. The protocol suite as a whole requires the work of many different protocols and technologies to make a functional network that can properly provide users with the applications they need.

> IP 和 TCP 之所以重要，是因为 TCP/IP 的许多最关键功能都实现在它们所处的第 3 层和第 4 层。然而，TCP/IP 远不止 TCP 和 IP 两个协议。整个协议族需要多种不同协议和技术的协同运作，才能构建出一个功能完备、能够切实向用户提供所需应用的网络。

TCP/IP uses its own four-layer architecture (which corresponds roughly to the OSI Reference Model), to provide a framework for the various protocols that compose it. It also includes numerous high-level applications, some of which are well known by Internet users who may not realize they are part of TCP/IP, such as the Hypertext Transfer Protocol (HTTP, which powers the World Wide Web) and File Transfer Protocol (FTP). In the coming discussions on TCP/IP architecture and protocols, we’ll look at most of the important TCP/IP protocols and how they fit together.

> TCP/IP 采用其自有的四层架构（与 OSI 参考模型大致对应），为构成它的各种协议提供框架。它还包含众多高层应用，其中一些广为互联网用户熟知——尽管他们未必意识到这些应用同样属于 TCP/IP——例如支撑万维网的超文本传输协议（HTTP，Hypertext Transfer Protocol）和文件传输协议（FTP，File Transfer Protocol）。在接下来关于 TCP/IP 架构和协议的讨论中，我们将了解绝大多数重要的 TCP/IP 协议以及它们是如何协同配合的。

### TCP/IP History and Development / TCP/IP 的历史与发展

The history of the Internet and the history of TCP/IP are so closely related that it is difficult to discuss one without also talking about the other. They were developed together, with TCP/IP providing the mechanism for implementing the Internet. Over the years, TCP/IP has continued to evolve to meet the needs of the Internet and also smaller, private networks that use the technology. We’ll take a brief look at that history here.

> 互联网的历史与 TCP/IP 的历史息息相关，谈论其中之一时几乎无法避开另一个。两者相伴而生，TCP/IP 为互联网的实现提供了技术机制。多年来，TCP/IP 不断演进，以同时满足互联网以及采用该技术的小型私有网络的需求。下面我们简要回顾这段历史。

The TCP/IP protocols were initially created as part of the research network developed by the United States Defense Advanced Research Projects Agency (DARPA or ARPA). Initially, this fledgling network, called the ARPAnet, was designed to use a number of protocols that had been adapted from existing technologies. However, they all had flaws or limitations either in concept or in practical matters, such as capacity when used on the ARPAnet. The developers of the new network recognized that trying to use these existing protocols might eventually lead to problems as the ARPAnet increased in size and was adapted for newer uses and applications.

> TCP/IP 协议最初是作为美国国防高级研究计划局（DARPA，亦称 ARPA）所研发科研网络的一部分而诞生的。起初，这个名为阿帕网（ARPAnet）的新生网络打算采用一批由现有技术改造而来的协议。然而，这些协议在概念或实际运行中都存在缺陷与局限，例如在 ARPAnet 上部署时的容量限制。新网络的开发者们意识到，随着 ARPAnet 规模的扩大并逐步用于更新的用途和应用程序，继续沿用这些既有协议终将引发问题。

In 1973, the development of a full-fledged system of internetworking protocols for the ARPAnet began. Interestingly, early versions of this technology included only one core protocol: TCP. And in fact, these letters didn’t even stand for what they do today; they stood for the Transmission Control Program. The first version of this predecessor of modern TCP was written in 1973, then revised and formally documented in RFC 675, Specification of Internet Transmission Control Program, published in December 1974.

> 1973 年，面向 ARPAnet 的一套完整网际互联协议体系正式启动研发。有趣的是，这项技术的早期版本仅包含一个核心协议：TCP。而且，这三个字母当时所代表的含义甚至与今天不同——它指的是“传输控制程序”（Transmission Control Program）。作为现代 TCP 前身的这一协议，其第一版编写于 1973 年，随后经过修订，并在 1974 年 12 月发布的 RFC 675《互联网传输控制程序规范》（Specification of Internet Transmission Control Program）中正式成文。

> **[Note / 注]**
>
> Internet standards are defined in documents called Requests for Comments (RFCs). These documents, and the process used to create them, are described in Chapter 3.
>
> 互联网标准定义在称为“请求意见稿”（RFC，Requests for Comments）的文档中。第 3 章将详细介绍这些文档及其制定流程。

Testing and development of TCP continued for several years. In March 1977, version 2 of TCP was documented. In August 1977, a significant turning point came in TCP/IP’s development. Jon Postel, one of the most important pioneers of the Internet and TCP/IP, published a set of comments on the state of TCP. In that document (known as Internet Engineering Note number 2, or IEN 2), he provided an excellent example of how reference models and layers aren’t just for textbooks:

> TCP 的测试与开发持续了数年。1977 年 3 月，TCP 第 2 版形成文档。1977 年 8 月，TCP/IP 的发展迎来了重大转折点。互联网与 TCP/IP 最重要的先驱之一乔恩·波斯特尔（Jon Postel）发表了一篇关于 TCP 现状的评述。在这份被称为“互联网工程笔记第 2 号”（IEN 2，Internet Engineering Note number 2）的文档中，他给出了一个绝佳的例证，说明参考模型和分层思想绝不只是教科书里的纸上谈兵：

> We are screwing up in our design of internet protocols by violating the principle of layering. Specifically we are trying to use TCP to do two things: serve as a host level end to end protocol, and to serve as an internet packaging and routing protocol. These two things should be provided in a layered and modular way. I suggest that a new distinct internetwork protocol is needed, and that TCP be used strictly as a host level end to end protocol.
>
> —Jon Postel, IEN 2, 1977

> “我们在互联网协议的设计中犯了错，违背了分层的原则。具体而言，我们试图让 TCP 同时承担两项任务：既充当主机级的端到端协议，又充当互联网的封装与路由协议。这两项功能应当以分层和模块化的方式来提供。我建议需要引入一个新的、独立的网际互联协议，而 TCP 应严格作为主机级的端到端协议来使用。”
>
> ——乔恩·波斯特尔（Jon Postel），IEN 2，1977 年

Postel was essentially saying that the version of TCP created in the mid-1970s was trying to do too much. Specifically, it was encompassing both OSI layer 3 and layer 4 activities. His vision was prophetic, because we now know that having TCP handle all of these activities would have indeed led to problems down the road.

> 波斯特尔本质上是在指出，20 世纪 70 年代中期所创建的 TCP 版本试图包揽过多的职责——具体来说，它同时涵盖了 OSI 第 3 层和第 4 层的工作。他的远见极具前瞻性，因为如今我们深知，如果继续让 TCP 承担所有这些功能，日后确实会引发诸多问题。

Postel’s observation led to the definition of TCP/IP architecture, and the splitting of TCP into TCP at the transport layer and IP at the network layer. The process of dividing TCP into two portions began in 1978 with version 3 of TCP. The first formal standard for the versions of IP and TCP used in modern networks (version 4) was created in 1980.

> 波斯特尔的洞察催生了 TCP/IP 架构的定义，并促成 TCP 拆分为传输层的 TCP 与网络层的 IP。将 TCP 一分为二的工作始于 1978 年的 TCP 第 3 版。现代网络所采用的 IP 和 TCP 版本（第 4 版）的首个正式标准则于 1980 年制定完成。

TCP/IP quickly became the standard protocol set for running the ARPAnet. In the 1980s, more and more machines and networks were connected to the evolving ARPAnet using TCP/IP protocols, and the TCP/IP Internet was born.

> TCP/IP 很快成为运行 ARPAnet 的标准协议集。20 世纪 80 年代，越来越多的计算机和网络通过 TCP/IP 协议接入不断演进的 ARPAnet，基于 TCP/IP 的互联网由此诞生。

> **[Key Concept / 核心概念]**
>
> TCP/IP was initially developed in the 1970s as part of an effort to define a set of technologies to operate the fledgling Internet. The name TCP/IP came about when the original Transmission Control Program (TCP) was split into the Transmission Control Protocol (TCP) and Internet Protocol (IP). The first modern versions of these two key protocols were documented in 1980 as TCP version 4 and IP version 4, respectively.
>
> TCP/IP 最初研发于 20 世纪 70 年代，旨在为初生阶段的互联网定义一套运行技术。当最初的“传输控制程序”（TCP）拆分为传输控制协议（TCP）和网际协议（IP）时，“TCP/IP”这一名称便应运而生。这两个核心协议的首个现代版本于 1980 年正式成文，即 TCP 第 4 版和 IP 第 4 版。

### Important Factors in the Success of TCP/IP / TCP/IP 成功的重要因素

TCP/IP was at one time just one of many different sets of protocols that could be used to provide network-layer and transport-layer functionality. Today there are still other options for internetworking protocols, such as Novell’s IPX/SPX, but TCP/IP is the universally accepted worldwide standard.

> TCP/IP 曾一度只是众多可提供网络层和传输层功能的协议集之一。如今，网际互联协议仍有其他选择（例如 Novell 的 IPX/SPX），但 TCP/IP 已成为全球公认的通用标准。

TCP/IP’s growth in popularity has been due to a number of important factors. Some of these are historical, such as the fact that it is tied to the Internet as described earlier, while others are related to the characteristics of the protocol suite itself.

> TCP/IP 得以广泛普及归功于若干重要因素。其中一部分源于历史原因（例如前文所述它与互联网的紧密绑定），另一部分则与该协议族自身的技术特性密不可分。

#### Integrated Addressing System / 一体化寻址系统

TCP/IP includes within it (as part of IP primarily) a system for identifying and addressing devices on both small and large networks. The addressing system is designed to allow devices to be addressed regardless of the lower-level details of how each constituent network is constructed. Over time, the mechanisms for addressing in TCP/IP have improved to meet the needs of growing networks, especially the Internet. The addressing system also includes a centralized administration capability for the Internet to ensure that each device has a unique address.

> TCP/IP 内置了一套（主要作为 IP 组成部分的）寻址系统，用于在小型和大型网络中标识并寻址设备。这套寻址系统的设计使得设备寻址无需依赖各个组成网络的底层构建细节。随着时间推移，TCP/IP 的寻址机制不断改进，以适应不断扩张的网络（尤其是互联网）的需求。此外，该寻址系统还包含面向互联网的集中管理机制，以确保每台设备都拥有唯一的地址。

#### Design for Routing / 面向路由的设计

TCP/IP is specifically designed to facilitate the routing of information over a network of arbitrary complexity. In fact, TCP/IP is conceptually concerned more with connecting networks than with connecting devices. TCP/IP routers enable data to be delivered between devices on different networks by moving it one step at a time from one network to the next. A number of support protocols in TCP/IP are designed to allow routers to exchange critical information and manage the efficient flow of information from one network to another.

> TCP/IP 专门针对在任意复杂度的网络中实现信息路由而设计。事实上，从概念上讲，TCP/IP 更关注的是如何连接网络，而非仅仅连接单台设备。TCP/IP 路由器通过将数据从一个网络逐跳（一步一步）转发至下一个网络，实现了不同网络上设备之间的数据投递。TCP/IP 中还包含多种辅助协议，专门用于让路由器交换关键信息，并高效管理信息在网络之间的流动。

#### Underlying Network Independence / 底层网络无关性

TCP/IP operates primarily at layers 3 and above, and includes provisions to allow it to function on almost any lower-layer technology, including local area networks (LANs), wireless LANs, and wide area networks (WANs) of various sorts. This flexibility means that you can mix and match a variety of different underlying networks and connect them all using TCP/IP.

> TCP/IP 主要运行在第 3 层及以上，并提供了使其几乎能够在任何底层技术之上运行的机制，包括局域网（LAN）、无线局域网（WLAN）以及各类广域网（WAN）。这种灵活性意味着你可以混合搭配多种不同的底层网络，并用 TCP/IP 将它们全部互联起来。

#### Scalability / 可扩展性

One of the most amazing characteristics of TCP/IP is the scalability of its protocols. Over the decades, it has proven its mettle as the Internet has grown from a small network with just a few machines to a huge internetwork with millions of hosts. While some changes have been required periodically to support this growth, these changes have taken place as part of the TCP/IP development process, yet the core of TCP/IP is basically the same as it was 25 years ago.

> TCP/IP 最令人惊叹的特性之一便是其协议的可扩展性。几十年来，随着互联网从仅包含寥寥数台机器的小型网络成长为拥有数百万台主机的庞大网际网络，TCP/IP 充分证明了自身实力。尽管为了支撑这种增长需要定期作出一些调整，但这些调整都融入在 TCP/IP 的持续演进过程中，而 TCP/IP 的核心架构基本与 25 年前保持一致。

#### Open Standards and Development Process / 开放标准与开发流程

The TCP/IP standards, rather than being proprietary, are open ones, freely available to the public. Furthermore, the process used to develop the TCP/IP standards is also completely open. The TCP/IP standards and protocols are developed and modified using the unique, democratic Request for Comments (RFC) process (described in Chapter 3), with all interested parties invited to participate. This ensures that anyone with an interest in the TCP/IP protocols is given a chance to provide input into their development and also ensures the worldwide acceptance of the protocol suite.

> TCP/IP 标准并非专有标准，而是向公众免费开放的标准。此外，制定 TCP/IP 标准的流程也是完全公开的。TCP/IP 标准和协议采用独特而民主的请求意见稿（RFC）流程（详见第 3 章）进行开发和修订，邀请所有利益相关方参与其中。这不仅确保了任何对 TCP/IP 协议感兴趣的人都有机会为其发展建言献策，也保证了该协议族在全球范围内的广泛接受。

#### Universality / 普适性

Everyone uses TCP/IP because everyone uses it! This last point is, perhaps ironically, arguably the most important. Not only is TCP/IP the underlying language of the Internet, it is also used in most private networks today. Even former competitors to TCP/IP, such as Novell’s NetWare, now use TCP/IP to carry traffic.

> 每个人都使用 TCP/IP，正是因为每个人都在使用它！颇具讽刺意味的是，这最后一点或许才是最重要的原因。TCP/IP 不仅是互联网的底层通用语言，如今也被绝大多数私有网络所采用。甚至连 TCP/IP 昔日的竞争对手（如 Novell 的 NetWare）现在也改用 TCP/IP 来承载流量。

> **[Key Concept / 核心概念]**
>
> While TCP/IP is not the only internetworking protocol suite, it is definitely the most important one. Its unparalleled success is due to a wide variety of factors. These include its technical features, such as its routing-friendly design and scalability, its historical role as the protocol suite of the Internet, and its open standards and development process, which reduce barriers to acceptance of TCP/IP protocols.
>
> 尽管 TCP/IP 并非唯一的网际互联协议族，但它无疑是最重要的一个。其无与伦比的成功源于多方面因素：既包括利于路由的设计和出色的可扩展性等技术优势，也包括其作为互联网协议族的历史地位，以及降低了协议采纳门槛的开放标准与公开开发流程。

## TCP/IP Services / TCP/IP 服务

TCP/IP is most often studied in terms of its layer-based architecture and the protocols that it provides at those different layers. These protocols, however, represent the technical details of how TCP/IP works. They are of interest to us as students of technology, but are normally hidden from users who do not need to see the guts of TCP/IP to know that it works. Before proceeding to these details, let’s take a bigger picture look at what TCP/IP does.

> 人们研究 TCP/IP 时，最常从其分层架构以及各个层次提供的协议入手。然而，这些协议代表的是 TCP/IP 工作原理的技术细节。作为技术学习者，我们对这些细节兴致盎然，但对普通用户而言，它们通常是隐藏起来的——用户无需了解 TCP/IP 的内部构造也能顺畅使用它。在深入这些技术细节之前，我们先从宏观视角看看 TCP/IP 究竟做了些什么。

In the discussion of the OSI Reference Model concepts (in Chapter 5), I mentioned that the theoretical operation of the model is based on the idea of one layer providing services to the layers above it. TCP/IP covers many layers of the OSI model, and so it collectively provides services of this sort as well in many ways. Conceptually, we can divide TCP/IP services into two groups:

> 在讨论 OSI 参考模型概念（第 5 章）时，我曾提到该模型的理论运作基于“下层向上层提供服务”的理念。TCP/IP 涵盖了 OSI 模型的多个层次，因此在许多方面也整体提供着此类服务。从概念上讲，我们可以将 TCP/IP 服务划分为两大类：

**Services Provided to Other Protocols** The first group of services consists of the core functions implemented by the main TCP/IP protocols such as IP, TCP, and User Datagram Protocol (UDP). These services are designed to actually accomplish the internetworking functions of the protocol suite. For example, at the network layer, IP provides functions such as addressing, delivery, datagram packaging, fragmentation, and reassembly. At the transport layer, TCP and UDP are concerned with encapsulating user data and managing connections between devices. Other protocols provide routing and management functionality. Higher-layer protocols use these services, allowing them to concentrate on what they are intended to accomplish.

> **提供给其他协议的服务** 第一类服务由 IP、TCP 和用户数据报协议（UDP，User Datagram Protocol）等主要 TCP/IP 协议实现的核心功能构成。这些服务旨在切实完成协议族的网际互联功能。例如，在网络层，IP 提供寻址、投递、数据报封装、分片与重组等功能；在传输层，TCP 和 UDP 关注用户数据的封装以及设备间的连接管理；其他协议则提供路由和管理功能。高层协议直接调用这些服务，从而能够专注于自身预定目标的实现。

**End-User Services** The second group of services provided by TCP/IP is the set of end-user services. These facilitate the operation of the applications that users run to make use of the power of the Internet and other TCP/IP networks. For example, the Web is arguably the most important Internet application. Web services are provided through HTTP, a TCP/IP application layer protocol. HTTP in turn uses services provided by lower-level protocols. All of these details are hidden from end users, entirely on purpose.

> **终端用户服务** TCP/IP 提供的第二类服务是终端用户服务集，它们支持用户运行各类应用程序，以充分发挥互联网及其他 TCP/IP 网络的威力。例如，万维网（Web）堪称最重要的互联网应用，Web 服务通过 TCP/IP 应用层协议 HTTP 提供，而 HTTP 又反过来调用底层协议提供的服务。所有这些底层细节都刻意对终端用户隐藏了起来。

### The TCP/IP Client/Server Structural Model / TCP/IP 客户端/服务器结构模型

TCP/IP services primarily operate in the client/server model. It’s a system in which a relatively small number of server machines provides services to a much larger number of client hosts (see Chapter 1).

> TCP/IP 服务主要按照客户端/服务器（Client/Server）模型运行。在这种体系中，数量相对较少的服务器机器向数量庞大得多的客户端主机提供服务（参见第 1 章）。

Just as client/server networking applies to hardware, this same concept underlies the design of the TCP/IP protocols and software applications, as shown in Figure 8-1. TCP/IP protocols are not set up so that two machines that want to communicate use identical software. Instead, a conscious decision was made to make communication function using matched, complementary pairs of client and server software. The client initiates communication by sending a request to a server for data or other information. The server then responds with a reply to the client, giving the client what it requested, or else it replies with an alternative response, such as an error message or information about where else it might find the data. Most (but not all) TCP/IP functions work in this manner.

> 正如客户端/服务器组网适用于硬件一样，这一理念同样构成了 TCP/IP 协议与软件应用设计的基础，如图 8-1 所示。TCP/IP 协议并不是让两台需要通信的机器使用完全相同的软件，相反，设计者有意采用相互匹配、功能互补的客户端软件和服务器软件来实现通信。客户端通过向服务器发送数据或其他信息请求来发起通信，服务器随后向客户端返回应答，提供所请求的内容，或者返回其他类型的响应（例如错误消息，或告知可在别处获取该数据的信息）。绝大多数（但非全部）TCP/IP 功能均以此方式运作。

![Figure 8-1: TCP/IP client/server operation / 图 8-1：TCP/IP 客户端/服务器运行机制](images/fig_8_1.png)

Figure 8-1: TCP/IP client/server operation Most TCP/IP protocols involve communication between two devices, typically as client and server, such as this web (HTTP) transaction over the Internet.

> 图 8-1：TCP/IP 客户端/服务器运行机制。大多数 TCP/IP 协议都涉及两台设备之间的通信，它们通常分别扮演客户端和服务器的角色，例如图示中通过互联网进行的 Web（HTTP）事务。

Figure 8-1 is a simplified illustration that shows a common example—a web transaction using HTTP. The web browser is an HTTP client and initiates the communication with a request for a file or other resource sent over the Internet to a website, which is an HTTP server. The server responds to the client with the information requested. (Servers generally respond to many clients simultaneously.)

> 图 8-1 通过一个简化的示意图展示了常见用例——使用 HTTP 进行的 Web 事务。Web 浏览器作为 HTTP 客户端，通过互联网向作为 HTTP 服务器的网站发送文件或其他资源请求，从而发起通信；服务器则向客户端返回所请求的信息。（服务器通常会同时响应多个客户端。）

There are numerous advantages to client/server operation in TCP/IP. Just as client hardware and server hardware can be tailored to their very different jobs, client software and server software can also be optimized to perform their jobs as efficiently as possible. For example, to get information from the Web, web-client software (usually called a browser) sends requests to a web server. The web server then responds with the requested content. (There’s more to it than that, of course, but that’s how it appears to the user.) Among other things, the web browser allows the user to communicate with web servers; the web-server software is designed to receive and respond to requests.

> TCP/IP 采用客户端/服务器模式具有诸多优势。正如客户端硬件与服务器硬件可以针对各自截然不同的任务量身定制一样，客户端软件和服务器软件也可以分别进行优化，以最高效率完成各自职责。例如，为了从万维网获取信息，Web 客户端软件（通常称为浏览器）向 Web 服务器发送请求，Web 服务器随即返回请求的内容。（当然，背后还有更多细节，但在用户看来就是如此。）除其他功能外，Web 浏览器负责让用户与 Web 服务器交互，而 Web 服务器软件则专门设计用于接收并响应请求。

The terms client and server can be confusing in TCP/IP because they are used in several different ways, sometimes simultaneously.

> “客户端”和“服务器”这两个术语在 TCP/IP 中有时会令人困惑，因为它们有多种不同的用法，而且有时还会同时出现。

> **[Key Concept / 核心概念]**
>
> The TCP/IP protocol suite is oriented around the notion of client/server network communication. Rather than all devices and protocol software elements being designed as peers, they are constructed as matched sets. Clients normally initiate communications by sending requests, and servers respond to such requests, providing the client with the desired data or an informative reply.
>
> TCP/IP 协议族围绕客户端/服务器网络通信理念构建。所有设备和协议软件组件并非设计为对等体，而是构建为相互匹配的组合。客户端通常通过发送请求发起通信，服务器则响应这些请求，向客户端提供所需数据或说明性回复。

#### Hardware and Software Roles / 硬件角色与软件角色

The terms client and server usually refer to the primary roles played by networked hardware. A client computer is usually something like a PC or Macintosh used by an individual; it primarily initiates conversations by sending requests. A server is usually a high-powered machine dedicated to responding to client requests, sitting in a computer room somewhere that no one but its administrator ever sees.

> “客户端”和“服务器”这两个术语通常指联网硬件所扮演的主要角色。客户端计算机通常是个人使用的 PC 或 Macintosh 等设备，主要通过发送请求来发起会话；服务器则通常是放置在机房中、除管理员外鲜有人见的高性能专用机器，专门负责响应客户端请求。

As mentioned earlier, TCP/IP uses different software for many protocols to implement client and server roles. For example, a web browser is a piece of client software, while web-server software is completely different. Client software is usually found on client hardware and server software on server hardware, but some devices may run both client and server software.

> 如前所述，TCP/IP 在许多协议中采用不同的软件来分别实现客户端和服务器角色。例如，Web 浏览器属于客户端软件，而 Web 服务器软件则截然不同。客户端软件通常部署在客户端硬件上，服务器软件通常部署在服务器硬件上，但部分设备也可能同时运行客户端软件和服务器软件。

#### Transactional Roles / 事务角色

In any exchange of information, the client is normally the device that initiates communication or sends a query, and then the server responds, usually by providing information. Again, the client software on a client device usually initiates the transaction.

> 在任何信息交换中，客户端通常是发起通信或发送查询的一方，服务器随后作出响应（通常以提供信息的方式）。同样，事务一般由客户端设备上的客户端软件发起。

In a typical organization there will be many smaller individual computers designated as clients and a few larger ones that are servers. The servers normally run server software, and the clients run client software. But servers can also be set up with client software, and clients can be set up with server software.

> 在典型的组织中，会有许多作为客户端的小型个人计算机和少量作为服务器的大型计算机。服务器通常运行服务器软件，客户端运行客户端软件。不过，服务器也可以安装客户端软件，客户端同样可以安装服务器软件。

For example, suppose you are an administrator working in the computer room on server 1 and need to transfer a file to server 2. You start an FTP session to initiate the file transfer with server 2. In this transaction, server 1 is the client, since it is initiating communication. Theoretically, you could even start an FTP transfer from server 1 to a particular client, if that client had FTP server software to answer the server’s request. (This is less common, because server software is often not installed on client machines.)

> 例如，假设你是一名在机房的服务器 1 上工作的管理员，需要将一个文件传输到服务器 2。你启动一个 FTP 会话，向服务器 2 发起文件传输。在这次事务中，服务器 1 就是客户端，因为通信是由它发起的。从理论上讲，只要某台客户端机器上安装了能够应答服务器请求的 FTP 服务器软件，你甚至可以从服务器 1 向该客户端发起 FTP 传输。（这种情况较少见，因为客户端机器上通常不安装服务器软件。）

Transactional roles come into play when communication occurs between servers in certain protocols. For example, when two Simple Mail Transfer Protocol (SMTP) servers communicate to exchange email (even though they are both server programs running on server hardware), during any transaction, one device acts as the client while the other acts as the server. In some cases, devices can even swap client and server roles in the middle of a session.

> 在某些协议中，当服务器之间相互通信时，事务角色就会显现出来。例如，当两台简单邮件传输协议（SMTP，Simple Mail Transfer Protocol）服务器通信以交换电子邮件时（尽管它们都是运行在服务器硬件上的服务器程序），在任意一次事务中，一台设备会充当客户端，另一台则充当服务器。在某些情况下，设备甚至还可以在会话中途互换客户端和服务器角色。

> **[Key Concept / 核心概念]**
>
> Understanding client/server computing concepts in TCP/IP is made more complex due to the very different meanings that the terms client and server can have in various contexts. The two terms can refer to hardware roles—designations given to hardware devices based on whether they usually function as clients or as servers. The terms can also refer to software roles, meaning whether protocol software components function as clients or servers. And they can refer to transactional roles, meaning whether a device and program functions as a client or server in any given exchange of data.
>
> 在 TCP/IP 中理解客户端/服务器计算概念之所以较为复杂，是因为“客户端”和“服务器”在不同语境下可能具有截然不同的含义。这两个术语可以指硬件角色——即根据硬件设备通常承担客户端还是服务器职能而赋予的称谓；也可以指软件角色——即协议软件组件发挥客户端还是服务器的作用；还可以指事务角色——即在某次具体的数据交换中，设备和程序充当的是客户端还是服务器。

> **[Note / 注]**
>
> The client and server roles I have discussed are the traditional ones. The rise of powerful personal computers and widespread Internet access (especially always-on broadband connectivity) has led to a significant blurring of client and server hardware and software. Many client machines now include server software that allows them to, for example, respond to World Wide Web queries from other clients. Also, many file-sharing programs allow clients to communicate using the peer-to-peer structural model. However, most TCP/IP communication is still client/server in nature, so it’s important to keep these roles in mind.
>
> 前文讨论的是传统意义上的客户端和服务器角色。随着高性能个人计算机的普及和互联网接入（尤其是全天候在线宽带连接）的广泛推广，客户端与服务器在硬件和软件上的界限已明显模糊。如今许多客户端机器都内置了服务器软件，例如可以响应来自其他客户端的万维网查询；此外，不少文件共享程序允许客户端采用对等（peer-to-peer）结构模型进行通信。尽管如此，大多数 TCP/IP 通信本质上仍是客户端/服务器模式，因此牢记这些角色划分依然十分重要。

## TCP/IP Architecture and the TCP/IP Model / TCP/IP 架构与 TCP/IP 模型

The OSI Reference Model’s seven layers divide up the tasks required to implement a network, as described in Part I-2 of this book. However, it is not the only such model. In fact, the TCP/IP protocol suite was developed before the OSI Reference Model; as such, its inventors didn’t use the OSI model to explain TCP/IP architecture (even though the OSI model is often used in TCP/IP discussions today).

> 如本书第 I-2 部分所述，OSI 参考模型的七个层次划分了实现网络所需的各项任务。不过，它并不是唯一的此类模型。事实上，TCP/IP 协议族的诞生早于 OSI 参考模型；因此，它的发明者并没有借助 OSI 模型来阐释 TCP/IP 架构（尽管如今讨论 TCP/IP 时经常会用到 OSI 模型）。

The developers of TCP/IP created their own architectural model, which goes by different names including the TCP/IP model, the DARPA model (after the agency that was largely responsible for developing TCP/IP) and the DoD model (after the United States Department of Defense). Most people call it the TCP/IP model.

> TCP/IP 的开发者创建了自己的架构模型，它有多种名称，包括 TCP/IP 模型、DARPA 模型（以主导 TCP/IP 研发的机构命名）以及 DoD 模型（以美国国防部命名）。大多数人称之为 TCP/IP 模型。

Regardless of the model you use to represent the function of a network, the model’s functions are pretty much the same. The TCP/IP and the OSI models are really quite similar, even if they don’t carve up the network functionality precisely the same way.

> 无论你采用哪种模型来表征网络功能，模型所涵盖的功能基本上大同小异。尽管 TCP/IP 模型和 OSI 模型划分网络功能的方式不尽相同，但两者实际上相当相似。

Since the OSI model is so widely used, it is common to explain the TCP/IP architecture both in terms of the TCP/IP layers and the corresponding OSI layers. Figure 8-2 shows the relationship between the two models. The TCP/IP model does not address the physical layer, where hardware devices reside. The next three layers—network interface, internet, and host-to-host transport—correspond to layers 2, 3, and 4 of the OSI model. The TCP/IP application layer conceptually blurs the top three OSI layers. Note, too, that some people consider certain aspects of the OSI session layer to be part of the TCP/IP host-to-host transport layer.

> 由于 OSI 模型应用极为广泛，人们通常会同时结合 TCP/IP 层次和对应的 OSI 层次来讲解 TCP/IP 架构。图 8-2 展示了这两种模型之间的对应关系。TCP/IP 模型不涉及硬件设备所在的物理层；其后的三个层次——网络接口层、网际层和主机到主机传输层——分别对应 OSI 模型的第 2、3、4 层；TCP/IP 的应用层则在概念上融合了 OSI 模型的顶层三层。此外需注意，也有人认为 OSI 会话层的某些特性属于 TCP/IP 的主机到主机传输层。

As shown in Figure 8-2, the TCP/IP model uses four layers that logically span the equivalent of the top six layers of the OSI model. (The physical layer is not covered by the TCP/IP model because the data link layer is considered the point at which the interface occurs between the TCP/IP stack and the underlying networking hardware.) Starting from the bottom, the TCP/IP layers are described in the following sections.

> 如图 8-2 所示，TCP/IP 模型采用四个层次，在逻辑上覆盖了相当于 OSI 模型上六层的范围。（TCP/IP 模型未包含物理层，因为数据链路层被视为 TCP/IP 协议栈与底层网络硬件之间的接口点。）下面将自底向上依次介绍 TCP/IP 模型的各个层次。

### Network Interface Layer / 网络接口层

As its name suggests, the network interface layer is where the actual TCP/IP protocols running at higher layers interface to the local network. This layer is somewhat controversial in that some people don’t even consider it a legitimate part of TCP/IP, usually because none of the core IP protocols run at this layer. Despite this, the network interface layer is part of the architecture. It is equivalent to the data link layer (layer 2) in the OSI Reference Model (see Chapter 6) and is also sometimes called the link layer. You may also see the name network access layer used.

> 顾名思义，网络接口层是运行在更高层次的实际 TCP/IP 协议与本地网络对接的地方。这一层颇具争议，有些人甚至不认为它是 TCP/IP 的正式组成部分，理由通常是没有任何核心 IP 协议运行在这一层。尽管如此，网络接口层仍是该架构的一部分。它等价于 OSI 参考模型中的数据链路层（第 2 层，参见第 6 章），有时也被称为链路层（link layer）或网络接入层（network access layer）。

![Figure 8-2: OSI Reference Model and TCP/IP model layers / 图 8-2：OSI 参考模型与 TCP/IP 模型分层](images/fig_8_2.png)

Figure 8-2: OSI Reference Model and TCP/IP model layers The TCP/IP architectural model has four layers that approximately match six of the seven layers in the OSI Reference Model.

> 图 8-2：OSI 参考模型与 TCP/IP 模型分层。TCP/IP 架构模型包含四个层次，大致对应 OSI 参考模型七层中的上六层。

On many TCP/IP networks, there is no TCP/IP protocol running at all on this layer, because it is simply not needed. For example, if you run TCP/IP over Ethernet, then Ethernet handles layer 2 (and layer 1) functions. However, the TCP/IP standards do define protocols for TCP/IP networks that do not have their own layer 2 implementation. These protocols, the Serial Line Internet Protocol (SLIP) and the Point-to-Point Protocol (PPP), fill the gap between the network layer and the physical layer. They are commonly used to facilitate TCP/IP over direct serial line connections (such as dial-up telephone networking) and other technologies that operate directly at the physical layer.

> 在许多 TCP/IP 网络中，这一层根本没有运行任何 TCP/IP 协议，因为完全不需要。例如，如果在以太网上运行 TCP/IP，以太网本身就负责处理第 2 层（以及第 1 层）的功能。不过，对于自身没有第 2 层实现的 TCP/IP 网络，TCP/IP 标准确实定义了相应协议。这些协议——串行线路网际协议（SLIP，Serial Line Internet Protocol）和点对点协议（PPP，Point-to-Point Protocol）——填补了网络层与物理层之间的空白。它们通常用于在直接串行线路连接（如拨号电话网络）及其他直接工作在物理层的技术上实现 TCP/IP 通信。

### Internet Layer / 网际层

The Internet layer corresponds to the network layer in the OSI Reference Model (thus it is sometimes called the network layer even in TCP/IP model discussions). It is responsible for typical layer 3 jobs, such as logical device addressing, data packaging, manipulation and delivery, and routing. At this layer, you find IP, which is arguably the heart of TCP/IP, as well as support protocols such as the Internet Control Message Protocol (ICMP) and the routing protocols (RIP, OSFP, BGP, and so on). IP version 6, the next-generation IP, is also at this layer.

> 网际层对应于 OSI 参考模型中的网络层（因此即使在讨论 TCP/IP 模型时，它有时也被称为网络层）。它负责典型的第 3 层工作，例如设备逻辑寻址、数据封装、处理与投递以及路由选择。在这一层中，你可以看到堪称 TCP/IP 核心的 IP 协议，以及互联网控制报文协议（ICMP，Internet Control Message Protocol）和各类路由协议（RIP、OSPF、BGP 等）等辅助协议。下一代 IP 协议——IPv6（IP version 6）——也位于这一层。

### Host-to-Host Transport Layer / 主机到主机传输层

This primary job of the host-to-host transport layer is to facilitate end-to-end communication over an internetwork. It is in charge of allowing logical connections to be made between devices that allow data to be sent either unreliably (with no guarantee that it gets there) or reliably (where the protocol keeps track of the data sent and received in order to make sure it arrives, and resends it if necessary). It is also here that identification of the specific source and destination application process is accomplished.

> 主机到主机传输层的核心任务是在网际网络上实现端到端通信。它负责在设备之间建立逻辑连接，使数据能够以不可靠方式（不保证数据一定送达）或可靠方式（协议跟踪已发送和已接收的数据以确保其到达，必要时进行重传）进行传输。对具体源应用进程和目标应用进程的标识也是在这一层完成的。

The formal name of this layer is often shortened to just the transport layer. The key TCP/IP protocols at this layer are TCP and UDP. The TCP/IP transport layer corresponds to the layer of the same name in the OSI model (layer 4) but includes certain elements that are arguably part of the OSI session layer. For example, TCP establishes a connection that can persist for a long period of time, which some people say makes a TCP connection more like a session.

> 这一层的正式名称通常简称为“传输层”。该层的关键 TCP/IP 协议是 TCP 和 UDP。TCP/IP 传输层对应 OSI 模型中的同名层次（第 4 层），但包含了一些可被视作 OSI 会话层组成部分的特性。例如，TCP 建立的连接可以持续很长时间，因此有些人认为 TCP 连接更像是一个会话。

### Application Layer / 应用层

The application layer is the highest layer in the TCP/IP model. It is a rather broad layer, encompassing layers 5 through 7 in the OSI model. While this seems to represent a loss of detail compared to the OSI model, that’s probably a good thing. The TCP/IP model better reflects the somewhat fuzzy nature of the divisions between the functions of the higher layers in the OSI model, which in practical terms often seem rather arbitrary. It really is hard to separate some protocols in terms of which portions of layers 5, 6, or 7 they encompass.

> 应用层是 TCP/IP 模型中的最高层。它的覆盖范围相当广泛，囊括了 OSI 模型的第 5 层至第 7 层。虽然与 OSI 模型相比，这似乎少了一些细节划分，但很可能反而是件好事。TCP/IP 模型更真实地反映了 OSI 模型高层功能之间本就较为模糊的界限——在实践中，OSI 高层的划分往往显得相当武断。对于某些协议，确实很难将其功能精确拆分为第 5、6、7 层中的哪一部分。

Numerous protocols reside at the application layer. These include application protocols such as HTTP, FTP, and SMTP for providing end-user services as well as administrative protocols like Simple Network Management Protocol (SNMP), Dynamic Host Configuration Protocol (DHCP), and Domain Name System (DNS).

> 众多协议都位于应用层，既包括提供终端用户服务的应用协议（如 HTTP、FTP 和 SMTP），也包括简单网络管理协议（SNMP，Simple Network Management Protocol）、动态主机配置协议（DHCP，Dynamic Host Configuration Protocol）和域名系统（DNS，Domain Name System）等管理类协议。

> **[Note / 注]**
>
> The Internet and host-to-host transport layers are usually considered the core of TCP/IP architecture, because they contain most of the key protocols that implement TCP/IP internetworks.
>
> 网际层和主机到主机传输层通常被视为 TCP/IP 架构的核心，因为它们包含了实现 TCP/IP 网际互联的大多数关键协议。

In the following section, I provide a brief look at each of the TCP/IP protocols covered in detail in this book and offer more detail on where they all fit into the TCP/IP architecture. I also discuss a couple of protocols that, interestingly, don’t really fit into the TCP/IP layer model very well at all.

> 在下一节中，我将简要介绍本书详细涵盖的各项 TCP/IP 协议，并进一步说明它们各自在 TCP/IP 架构中所处的位置。我还会讨论几个有趣但实际上并不太容易归入 TCP/IP 分层模型的协议。

> **[Key Concept / 核心概念]**
>
> The architecture of the TCP/IP protocol suite is often described in terms of a layered reference model called the TCP/IP model, DARPA model, or DoD model. The TCP/IP model includes four layers: the network interface layer (responsible for interfacing the suite to the physical hardware on which it runs), the Internet layer (where device addressing, basic datagram communication, and routing take place), the host-to-host transport layer (where connections are managed and reliable communication is ensured), and the application layer (where end-user applications and services reside). The first three layers correspond to layers 2 through 4 of the OSI Reference Model respectively; the application layer is equivalent to OSI layers 5 to 7.
>
> TCP/IP 协议族的架构通常通过一种称为 TCP/IP 模型（又称 DARPA 模型或 DoD 模型）的分层参考模型来描述。TCP/IP 模型包含四个层次：网络接口层（负责将协议族与其运行的物理硬件对接）、网际层（负责设备寻址、基本数据报通信及路由选择）、主机到主机传输层（负责连接管理并保障可靠通信）以及应用层（终端用户应用程序和服务所在之处）。前三层分别对应 OSI 参考模型的第 2 至第 4 层，应用层则等价于 OSI 模型的第 5 至第 7 层。

## TCP/IP Protocols / TCP/IP 协议

Since TCP/IP is a protocol suite, it is most often discussed in terms of the protocols that compose it. Each protocol resides in a particular layer of the TCP/IP architectural model that I just discussed and is charged with performing a certain subset of the total functionality required to implement a TCP/IP network or application. The protocols work together to allow TCP/IP as a whole to operate.

> 由于 TCP/IP 是一个协议族，人们最常从构成它的各个协议的角度来讨论它。每个协议都位于前文所述的 TCP/IP 架构模型的特定层次，承担实现 TCP/IP 网络或应用所需全部功能中的某一子集。这些协议通力协作，使整个 TCP/IP 体系得以正常运转。

> **[Note / 注]**
>
> You will sometimes hear TCP/IP called just a protocol instead of a protocol suite. This is a simplification that, while technically incorrect, is widely used. I believe it arises in large part due to Microsoft referring to protocol suites as protocols in its operating systems. I discuss this issue in more detail in Chapter 1.
>
> 你有时会听到有人把 TCP/IP 直接称为“协议”而不是“协议族”。这种简化说法在技术上虽不严谨，但流传甚广。我认为这很大程度上源于微软在其操作系统中习惯将协议族统称为“协议”。关于这一点，我在第 1 章中有更详细的讨论。

As mentioned earlier, a few TCP/IP protocols are usually called the core of the suite, because they are responsible for its basic operation. In this core, most people would include the main protocols at the Internet and transport layers: IP, TCP, and UDP. These core protocols support many other protocols in order to perform a variety of functions at each of the TCP/IP model layers.

> 如前所述，有少数几个 TCP/IP 协议通常被称为该协议族的核心，因为它们支撑着整个体系的基本运行。大多数人会将网际层和传输层的主要协议——IP、TCP 和 UDP——归入这一核心。这些核心协议支撑着众多其他协议，以在 TCP/IP 模型的各个层次实现丰富多样的功能。

> **[Note / 注]**
>
> On the whole, there are many hundreds of TCP/IP protocols and applications, and I could not begin to cover each and every one in this book. I do include chapters in which I discuss several dozen of the protocols that I consider important for one reason or another. Full coverage of each of these protocols (to varying levels of detail) can be found in Section II and Section III of this book.
>
> 总体而言，TCP/IP 协议和应用多达数百种，本书不可能面面俱到。我挑选了数十种出于不同原因而被我认为十分重要的协议，并在各章中加以论述。关于这些协议的完整介绍（详略程度各异），请参阅本书的第二部分（Section II）和第三部分（Section III）。

Table 8-1 contains a summary of each of the TCP/IP protocols discussed in this book. I have organized them by layer, and I have provided cross-references to the chapters where each is discussed. The organization of protocols in the TCP/IP protocol suite can also be seen at a glance in Figure 8-3. I have also shown in the network interface layer where TCP/IP hardware drivers conceptually reside; these are used at layer 2 when TCP/IP is implemented on a LAN or WAN technology, rather than using SLIP or PPP.

> 表 8-1 汇总了本书讨论的各项 TCP/IP 协议，按层次进行了归类，并附上了对应讨论章节的交叉引用。图 8-3 则以一目了然的方式呈现了 TCP/IP 协议族中各协议的组织结构。此外，我还在网络接口层标出了 TCP/IP 硬件驱动程序在概念上所处的位置——当 TCP/IP 运行在局域网或广域网技术（而非 SLIP 或 PPP）之上时，这些驱动程序将在第 2 层发挥作用。

![Table 8-1: TCP/IP Protocols](images/table_8_1.png)

![Table 8-1: TCP/IP Protocols (continued)](images/table_8_1_cont.png)

![Figure 8-3: TCP/IP protocols / 图 8-3：TCP/IP 协议](images/fig_8_3.png)

Figure 8-3: TCP/IP protocols This diagram shows all the TCP/IP protocols covered in this book, arranged by TCP/IP and OSI Reference Model layer (with the exception of the administration utilities).

> 图 8-3：TCP/IP 协议。本图按 TCP/IP 模型与 OSI 参考模型的层次结构，展示了本书涵盖的所有 TCP/IP 协议（管理工具除外）。

You can see in the previous table and figure that ARP and RARP are the oddballs. In some ways they belong in both layer 2 and layer 3, and in other ways they belong in neither. They really serve to link together the network interface layer and the Internet layer. For this reason, I believe they belong between these two and call them “layer connection” protocols. See Chapters 13 and 14 for more on this issue.

> 从前面的表格和图示中可以看出，ARP 和 RARP 是两个“异类”。从某些角度看，它们似乎同时属于第 2 层和第 3 层；而从另一些角度看，它们又似乎两层都不归属。它们真正的作用是将网络接口层与网际层衔接起来。正因如此，我认为它们应归位于这两层之间，并将其称为“层间连接”（layer connection）协议。有关这一问题的更多细节，请参阅第 13 章和第 14 章。
