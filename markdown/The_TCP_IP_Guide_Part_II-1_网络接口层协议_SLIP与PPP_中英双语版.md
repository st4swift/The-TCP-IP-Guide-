# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 《TCP/IP 指南》第二卷 第 II-1 部分：网络接口层协议——SLIP 与 PPP（第 9–12 章）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section II & Part II-1: TCP/IP Network Interface Layer Protocols（第 9–12 章：SLIP 与 PPP 基础、LCP/NCP/认证核心协议、扩展特性协议与协议帧格式，原书第 210–275 页，含全部 22 幅原尺寸插图与 16 组原版表格）

## Table of Contents / 目录

- [Section II: TCP/IP Lower-Layer Core Protocols / 第二卷：TCP/IP 底层核心协议](#section-ii-tcpip-lower-layer-core-protocols-第二卷tcpip-底层核心协议)
- [Part II-1: TCP/IP Network Interface Layer Protocols / 第 II-1 部分：TCP/IP 网络接口层协议](#part-ii-1-tcpip-network-interface-layer-protocols-第-ii-1-部分tcpip-网络接口层协议)
- [Chapter 9: TCP/IP Serial Line Internet Protocol (SLIP) and Point-to-Point Protocol (PPP) Overview and Fundamentals / 第 9 章 TCP/IP 串行线路互联网协议（SLIP）与点对点协议（PPP）概述与基础](#chapter-9-tcpip-serial-line-internet-protocol-slip-and-point-to-point-protocol-ppp-overview-and-fundamentals-第-9-章-tcpip-串行线路互联网协议slip与点对点协议ppp概述与基础)
  - [SLIP versus PPP / SLIP 与 PPP 的对比](#slip-versus-ppp-slip-与-ppp-的对比)
  - [Serial Line Internet Protocol (SLIP) / 串行线路互联网协议（SLIP）](#serial-line-internet-protocol-slip-串行线路互联网协议slip)
    - [SLIP Data Framing Method and General Operation / SLIP 数据成帧方法与基本工作原理](#slip-data-framing-method-and-general-operation-slip-数据成帧方法与基本工作原理)
    - [Problems and Limitations of SLIP / SLIP 的问题与局限性](#problems-and-limitations-of-slip-slip-的问题与局限性)
  - [Point-to-Point Protocol (PPP) Overview and Fundamentals / 点对点协议（PPP）概述与基础](#point-to-point-protocol-ppp-overview-and-fundamentals-点对点协议ppp概述与基础)
    - [Development and Standardization / 发展与标准化](#development-and-standardization-发展与标准化)
    - [Function and Architecture / 功能与体系结构](#function-and-architecture-功能与体系结构)
    - [Advantages and Benefits / 优势与益处](#advantages-and-benefits-优势与益处)
    - [PPP Main Components / PPP 的主要组件](#ppp-main-components-ppp-的主要组件)
    - [PPP Functional Groups / PPP 的功能组](#ppp-functional-groups-ppp-的功能组)
    - [General Operation / 基本工作原理](#general-operation-基本工作原理)
    - [PPP Link Setup and Phases / PPP 链路建立与各阶段](#ppp-link-setup-and-phases-ppp-链路建立与各阶段)
      - [Link Dead Phase / 链路静止阶段（Link Dead）](#link-dead-phase-链路静止阶段link-dead)
      - [Link Establishment Phase / 链路建立阶段（Link Establishment）](#link-establishment-phase-链路建立阶段link-establishment)
      - [Authentication Phase / 认证阶段（Authentication）](#authentication-phase-认证阶段authentication)
      - [Network Layer Protocol Phase / 网络层协议阶段（Network Layer Protocol）](#network-layer-protocol-phase-网络层协议阶段network-layer-protocol)
      - [Link Open Phase / 链路打开阶段（Link Open）](#link-open-phase-链路打开阶段link-open)
      - [Link Termination Phase / 链路终止阶段（Link Termination）](#link-termination-phase-链路终止阶段link-termination)
    - [PPP Standards / PPP 标准](#ppp-standards-ppp-标准)
- [Chapter 10: PPP Core Protocols: Link Control, Network Control, and Authentication / 第 10 章 PPP 核心协议：链路控制、网络控制与认证](#chapter-10-ppp-core-protocols-link-control-network-control-and-authentication-第-10-章-ppp-核心协议链路控制网络控制与认证)
  - [Link Control Protocol (LCP) / 链路控制协议（LCP）](#link-control-protocol-lcp-链路控制协议lcp)
    - [LCP Packets / LCP 分组](#lcp-packets-lcp-分组)
    - [LCP Link Configuration / LCP 链路配置](#lcp-link-configuration-lcp-链路配置)
    - [LCP Link Maintenance / LCP 链路维护](#lcp-link-maintenance-lcp-链路维护)
    - [LCP Link Termination / LCP 链路终止](#lcp-link-termination-lcp-链路终止)
    - [Other LCP Messages / 其他 LCP 消息](#other-lcp-messages-其他-lcp-消息)
  - [The Network Control Protocols (IPCP, IPXCP, NBFCP, and Others) / 网络控制协议（IPCP、IPXCP、NBFCP 及其他）](#the-network-control-protocols-ipcp-ipxcp-nbfcp-and-others-网络控制协议ipcpipxcpnbfcp-及其他)
    - [Operation of NCPs / NCP 的运行机制](#operation-of-ncps-ncp-的运行机制)
    - [The Internet Protocol Control Protocol (IPCP): An Example NCP / 互联网协议控制协议（IPCP）：NCP 示例](#the-internet-protocol-control-protocol-ipcp-an-example-ncp-互联网协议控制协议ipcpncp-示例)
  - [PPP Authentication Protocols: PAP and CHAP / PPP 认证协议：PAP 与 CHAP](#ppp-authentication-protocols-pap-and-chap-ppp-认证协议pap-与-chap)
    - [PAP / 密码认证协议（PAP）](#pap-密码认证协议pap)
    - [CHAP / 质询握手认证协议（CHAP）](#chap-质询握手认证协议chap)
- [Chapter 11: PPP Feature Protocols / 第 11 章 PPP 扩展特性协议](#chapter-11-ppp-feature-protocols-第-11-章-ppp-扩展特性协议)
  - [PPP Link Quality Monitoring and Reporting (LQM, LQR) / PPP 链路质量监测与报告（LQM、LQR）](#ppp-link-quality-monitoring-and-reporting-lqm-lqr-ppp-链路质量监测与报告lqmlqr)
    - [LQR Setup / LQR 建立](#lqr-setup-lqr-建立)
    - [Using Link Quality Reports / 使用链路质量报告](#using-link-quality-reports-使用链路质量报告)
  - [PPP Compression Control Protocol (CCP) and Compression Algorithms / PPP 压缩控制协议（CCP）与压缩算法](#ppp-compression-control-protocol-ccp-and-compression-algorithms-ppp-压缩控制协议ccp与压缩算法)
    - [CCP Operation: Compression Setup / CCP 操作：建立压缩](#ccp-operation-compression-setup-ccp-操作建立压缩)
    - [CCP Configuration Options and Compression Algorithms / CCP 配置选项与压缩算法](#ccp-configuration-options-and-compression-algorithms-ccp-配置选项与压缩算法)
    - [Compression Algorithm Operation: Compressing and Decompressing Data / 压缩算法操作：数据压缩与解压缩](#compression-algorithm-operation-compressing-and-decompressing-data-压缩算法操作数据压缩与解压缩)
  - [PPP Encryption Control Protocol (ECP) and Encryption Algorithms / PPP 加密控制协议（ECP）与加密算法](#ppp-encryption-control-protocol-ecp-and-encryption-algorithms-ppp-加密控制协议ecp与加密算法)
    - [ECP Operation: Encryption Setup / ECP 操作：建立加密](#ecp-operation-encryption-setup-ecp-操作建立加密)
    - [ECP Configuration Options and Encryption Algorithms / ECP 配置选项与加密算法](#ecp-configuration-options-and-encryption-algorithms-ecp-配置选项与加密算法)
    - [Encryption Algorithm Operation: Encrypting and Decrypting Data / 加密算法操作：数据加密与解密](#encryption-algorithm-operation-encrypting-and-decrypting-data-加密算法操作数据加密与解密)
  - [PPP Multilink Protocol (MP, MLP, MLPPP) / PPP 多链路协议（MP、MLP、MLPPP）](#ppp-multilink-protocol-mp-mlp-mlppp-ppp-多链路协议mpmlpmlppp)
    - [PPP Multilink Protocol Architecture / PPP 多链路协议架构](#ppp-multilink-protocol-architecture-ppp-多链路协议架构)
    - [PPP Multilink Protocol Setup and Configuration / PPP 多链路协议建立与配置](#ppp-multilink-protocol-setup-and-configuration-ppp-多链路协议建立与配置)
    - [PPP Multilink Protocol Operation / PPP 多链路协议操作](#ppp-multilink-protocol-operation-ppp-多链路协议操作)
  - [PPP Bandwidth Allocation Protocol (BAP) and Bandwidth Allocation Control Protocol (BACP) / PPP 带宽分配协议（BAP）与带宽分配控制协议（BACP）](#ppp-bandwidth-allocation-protocol-bap-and-bandwidth-allocation-control-protocol-bacp-ppp-带宽分配协议bap与带宽分配控制协议bacp)
    - [BACP Operation: Configuring the Use of BAP / BACP 操作：配置 BAP 的使用](#bacp-operation-configuring-the-use-of-bap-bacp-操作配置-bap-的使用)
    - [BAP Operation: Adding and Removing Links / BAP 操作：添加与移除链路](#bap-operation-adding-and-removing-links-bap-操作添加与移除链路)
- [Chapter 12: PPP Protocol Frame Formats / 第 12 章 PPP 协议帧格式](#chapter-12-ppp-protocol-frame-formats-第-12-章-ppp-协议帧格式)
  - [PPP General Frame Format / PPP 通用帧格式](#ppp-general-frame-format-ppp-通用帧格式)
    - [Protocol Field Ranges / 协议字段范围](#protocol-field-ranges-协议字段范围)
    - [Protocol Field Values / 协议字段值](#protocol-field-values-协议字段值)
    - [PPP Field Compression / PPP 字段压缩](#ppp-field-compression-ppp-字段压缩)
  - [PPP General Control Protocol Frame Format and Option Format / PPP 通用控制协议帧格式与选项格式](#ppp-general-control-protocol-frame-format-and-option-format-ppp-通用控制协议帧格式与选项格式)
    - [PPP Control Messages and Code Values / PPP 控制消息与代码值](#ppp-control-messages-and-code-values-ppp-控制消息与代码值)
    - [PPP Control Message Option Format / PPP 控制消息选项格式](#ppp-control-message-option-format-ppp-控制消息选项格式)
    - [Summary of PPP Control Message Formatting / PPP 控制消息格式小结](#summary-of-ppp-control-message-formatting-ppp-控制消息格式小结)
  - [PPP Link Control Protocol (LCP) Frame Formats / PPP 链路控制协议（LCP）帧格式](#ppp-link-control-protocol-lcp-frame-formats-ppp-链路控制协议lcp帧格式)
  - [PAP and CHAP Frame Formats / PAP 与 CHAP 帧格式](#pap-and-chap-frame-formats-pap-与-chap-帧格式)
    - [PPP PAP Control Frame Formats / PPP PAP 控制帧格式](#ppp-pap-control-frame-formats-ppp-pap-控制帧格式)
    - [PPP CHAP Control Frame Formats / PPP CHAP 控制帧格式](#ppp-chap-control-frame-formats-ppp-chap-控制帧格式)
  - [PPP Multilink Protocol (MP) Frame Format / PPP 多链路协议（MP）帧格式](#ppp-multilink-protocol-mp-frame-format-ppp-多链路协议mp帧格式)
    - [PPP MP Frame Fragmentation Process / PPP MP 帧分片过程](#ppp-mp-frame-fragmentation-process-ppp-mp-帧分片过程)
    - [PPP MP Fragment Frame Format / PPP MP 分片帧格式](#ppp-mp-fragment-frame-format-ppp-mp-分片帧格式)
    - [PPP MP Fragmentation Demonstration / PPP MP 分片演示](#ppp-mp-fragmentation-demonstration-ppp-mp-分片演示)

### List of Figures / 插图目录

- Figure 9-1: Operation of the Serial Line Internet Protocol (SLIP) / 图 9-1：串行线路互联网协议（SLIP）的工作原理
- Figure 9-2: PPP location in the TCP/IP architecture / 图 9-2：PPP 在 TCP/IP 体系结构中的位置
- Figure 9-3: Overview of PPP operation / 图 9-3：PPP 工作流程概览
- Figure 9-4: PPP phases / 图 9-4：PPP 各阶段
- Figure 10-1: PPP Link Control Protocol (LCP) message exchanges / 图 10-1：PPP 链路控制协议（LCP）消息交互
- Figure 10-2: PPP LCP link configuration process / 图 10-2：PPP LCP 链路配置过程
- Figure 10-3: PPP IP Control Protocol (IPCP) message exchanges / 图 10-3：PPP IP 控制协议（IPCP）消息交互
- Figure 10-4: PAP authentication / 图 10-4：PAP 认证
- Figure 10-5: PPP Challenge Handshake Authentication Protocol (CHAP) authentication / 图 10-5：PPP 质询握手认证协议（CHAP）认证
- Figure 11-1: Multilink PPP architecture / 图 11-1：多链路 PPP 架构
- Figure 12-1: PPP general frame format / 图 12-1：PPP 通用帧格式
- Figure 12-2: Sample PPP data frame / 图 12-2：PPP 数据帧示例
- Figure 12-3: PPP control message format / 图 12-3：PPP 控制消息格式
- Figure 12-4: PPP control message carrying options / 图 12-4：携带选项的 PPP 控制消息
- Figure 12-5: PPP control message option format / 图 12-5：PPP 控制消息选项格式
- Figure 12-6: PPP PAP Authenticate-Request frame format / 图 12-6：PPP PAP Authenticate-Request 帧格式
- Figure 12-7: PPP PAP Authenticate-Ack and Authenticate-Nak frame format / 图 12-7：PPP PAP Authenticate-Ack 与 Authenticate-Nak 帧格式
- Figure 12-8: PPP CHAP Challenge and Response frame format / 图 12-8：PPP CHAP Challenge 与 Response 帧格式
- Figure 12-9: PPP CHAP Success and Failure frame format / 图 12-9：PPP CHAP Success 与 Failure 帧格式
- Figure 12-10: PPP MP long fragment frame format / 图 12-10：PPP MP 长分片帧格式
- Figure 12-11: PPP MP short fragment frame format / 图 12-11：PPP MP 短分片帧格式
- Figure 12-12: PPP MP fragmentation / 图 12-12：PPP MP 分片演示

---
# Section II: TCP/IP Lower-Layer Core Protocols / 第二卷：TCP/IP 底层核心协议

The TCP/IP protocol suite is largely defined in terms of the protocols that constitute it, and several dozen are covered in this book. Most of the critical protocols of the suite function at the lower layers of the OSI Reference Model (covered in Part I-2): layers 2, 3 and 4, which correspond to the network interface, Internet, and transport layers in the TCP/IP model architecture (described in Part I-3). Included here are the all-important Internet Protocol (IP) at layer 3 and Transmission Control Protocol (TCP) at layer 4, which combine to give TCP/IP its name.

> TCP/IP 协议族主要是由构成它的各个协议所定义的，本书将介绍其中的数十个协议。该协议族中大多数关键协议都工作在 OSI 参考模型（第 I-2 部分已介绍）的底层：即第 2 层、第 3 层和第 4 层，它们分别对应于 TCP/IP 模型体系结构（第 I-3 部分已描述）中的网络接口层、互联网层和传输层。其中包括至关重要的第 3 层互联网协议（IP）和第 4 层传输控制协议（TCP），正是这两者的组合赋予了 TCP/IP 这一名称。

Due to the importance of these and other TCP/IP protocols at the lower layers, this is the largest of the three sections of this book. It contains eight parts. The first describes the two TCP/IP protocols that reside at the network interface layer (layer 2 of the OSI Reference Model): the Point-to-Point Protocol (PPP) and the Serial Line Interface Protocol (SLIP). The second part describes a couple of special protocols that reside architecturally between layers 2 and 3: the Address Resolution Protocol (ARP) and the Reverse Address Resolution Protocol (RARP). The third and fourth parts describe the IP versions 4 and 6 (IPv4 and IPv6). The fifth and sixth parts discuss IP-related feature and support protocols, and the seventh part describes IP routing protocols. Finally, the eighth part covers the two TCP/IP transport layer protocols, the Transmission Control Protocol (TCP) and the User Datagram Protocol (UDP), and related topics such as the use of TCP/IP ports.

> 由于这些协议以及其他底层 TCP/IP 协议的重要性，本卷是本书三卷中篇幅最大的一卷，共包含八个部分。第一部分介绍位于网络接口层（OSI 参考模型第 2 层）的两个 TCP/IP 协议：点对点协议（PPP）和串行线路接口协议（SLIP）。第二部分介绍在体系结构上位于第 2 层和第 3 层之间的两个特殊协议：地址解析协议（ARP）和逆向地址解析协议（RARP）。第三和第四部分介绍 IP 第 4 版和第 6 版（IPv4 和 IPv6）。第五和第六部分讨论与 IP 相关的特性及支持协议，第七部分介绍 IP 路由协议。最后，第八部分涵盖两个 TCP/IP 传输层协议——传输控制协议（TCP）和用户数据报协议（UDP），以及 TCP/IP 端口使用等相关主题。

# Part II-1: TCP/IP Network Interface Layer Protocols / 第 II-1 部分：TCP/IP 网络接口层协议

The lowest layer of the OSI Reference Model is the physical layer, which is responsible for the nitty-gritty details of transmitting information from one place to another on a network. The layer just above the physical layer is the data link layer, called the network interface layer, or just the link layer, in the TCP/IP architectural model. Its primary jobs are to implement networks at the local level and to interface between the hardware-oriented physical layer and the more abstract, software-oriented functions of the network layer and the layers above it.

> OSI 参考模型的最底层是物理层，它负责在网络中将信息从一处传输到另一处的具体底层细节。紧邻物理层之上的是数据链路层，在 TCP/IP 体系结构模型中称为网络接口层，或简称为链路层。它的主要任务是在本地层面上实现网络通信，并在面向硬件的物理层与更抽象、面向软件的网络层及其上层功能之间充当接口。

In the case of TCP/IP, the Internet Protocol (IP) is the main protocol at layer 3, and it serves as the foundation of the whole TCP/IP protocol suite. IP is designed to be layered on top of any number of layer 2 technologies. However, some types of connections do not include a layer 2 protocol over which IP can run. To enable TCP/IP to operate on these kinds of links, two special TCP/IP protocols operate at the network interface layer, connecting IP to the physical layer below.

> 对于 TCP/IP 而言，互联网协议（IP）是第 3 层的主导协议，也是整个 TCP/IP 协议族的基石。IP 在设计上可以叠加运行在任意多种第 2 层技术之上。然而，某些类型的连接本身并不包含可供 IP 运行的第 2 层协议。为了使 TCP/IP 能够在这类链路上运行，有两个特殊的 TCP/IP 协议工作在网络接口层，将 IP 与下方的物理层连接起来。

In this part, I provide a description of the two protocols that reside at the data link, or network interface layer, in the TCP/IP protocol suite. These are the older, simple Serial Line Interface Protocol (SLIP) and the newer, more capable Point-to-Point Protocol (PPP). I begin with a chapter that provides a brief overview of SLIP and PPP, showing how they fit into the TCP/IP protocol suite as a whole and describing them in general terms.

> 在本部分中，我将介绍 TCP/IP 协议族中位于数据链路层（即网络接口层）的两个协议：较早且简单的串行线路接口协议（SLIP）以及较新且功能更强大的点对点协议（PPP）。我首先通过一章对 SLIP 和 PPP 进行简要概述，说明它们如何融入整个 TCP/IP 协议族，并对它们进行总体介绍。

The rest of this part contains three chapters that describe the more important of the two protocols, PPP, in more detail. The first of these three explains the core protocols that are responsible for setting up PPP links and basic operation. The second covers the protocols used to implement various special features in PPP, such as compression and encryption. The last chapter on PPP provides detailed information about the various frame formats used by PPP protocols.

> 本部分的其余内容包含三章，更详细地介绍这两个协议中更重要的一个——PPP。这三章中的第一章讲解负责建立 PPP 链路和基本运行的核心协议；第二章涵盖用于在 PPP 中实现各种特殊功能（如压缩和加密）的协议；关于 PPP 的最后一章则详细介绍各种 PPP 协议所使用的帧格式。

# Chapter 9: TCP/IP Serial Line Internet Protocol (SLIP) and Point-to-Point Protocol (PPP) Overview and Fundamentals / 第 9 章 TCP/IP 串行线路互联网协议（SLIP）与点对点协议（PPP）概述与基础

TCP/IP’s core protocols operate at layers 3 and 4 of the OSI model, corresponding to the Internet layer and host-to-host transport layer of the TCP/IP architectural model (introduced in Chapter 8). That model also defines the network interface layer, which corresponds to the data link layer. However, in most network implementations, TCP/IP doesn’t define any protocols operating at this layer. Instead, TCP/IP assumes that layer 2 functionality is provided by a wide area network (WAN) or local area network (LAN) technology like Ethernet, Token Ring, or IEEE 802.11. These technologies are responsible for the classic layer 2 functions: physical layer addressing, media access control, and especially, layer 2 framing of datagrams received from layer 3.

> TCP/IP 的核心协议运行在 OSI 模型的第 3 层和第 4 层，对应于 TCP/IP 体系结构模型（第 8 章已介绍）中的互联网层和主机到主机传输层。该模型还定义了对应于数据链路层的网络接口层。然而，在大多数网络实现中，TCP/IP 并没有定义运行在该层的任何协议。相反，TCP/IP 假定第 2 层功能由广域网（WAN）或局域网（LAN）技术提供，例如以太网、令牌环或 IEEE 802.11。这些技术负责经典的第 2 层功能：物理层寻址、介质访问控制，尤其是对从第 3 层接收到的数据报进行第 2 层成帧。

There’s a problem with the assumption that Internet Protocol (IP) can run on top of an existing layer 2 protocol because sometimes there isn’t one. Certain technologies, such as a simple serial connection between two devices, establish only a basic, low-level connection at the physical layer. And, of course, one type of serial connection is still very popular: serial dial-up networking. When you connect with a dial-up modem to your ISP, the modems negotiate a connection that architecturally exists only at the physical layer. Since IP assumes certain services will be provided at layer 2, there is no way to make it operate directly over a serial line or other physical layer connection. At a minimum, the most important layer 2 function that is required is some mechanism for framing the IP datagram for transmission; that is, a mechanism that provides the necessary data packaging to let datagrams be transmitted over the physical layer network. Without this, IP datagrams cannot be sent over the link.

> “互联网协议（IP）可以运行在现有第 2 层协议之上”这一假设存在一个问题，因为有时根本没有现成的第 2 层协议。某些技术（例如两台设备之间的简单串行连接）只在物理层建立了基础的底层连接。当然，有一种串行连接至今仍非常流行：串行拨号网络。当你使用拨号调制解调器连接到 ISP 时，调制解调器协商建立的连接在体系结构上仅存在于物理层。由于 IP 假定第 2 层会提供某些服务，因此无法让它直接在串行线路或其他物理层连接上运行。至少，所需的最重要的第 2 层功能是某种用于传输 IP 数据报的成帧机制，即提供必要的数据封装，使数据报能够在物理层网络上进行传输。没有这种机制，IP 数据报就无法通过该链路发送。

## SLIP versus PPP / SLIP 与 PPP 的对比

To fill the gap between IP at layer 3 and the physical connection at layer 1, two protocols operate at layer 2 and provide the services that IP requires to function. One protocol is Serial Line Internet Protocol (SLIP), a very simple layer 2 protocol that provides only basic framing for IP. The other is Point-to-Point Protocol (PPP), a more complex, full-featured data link layer protocol that provides framing as well as many additional features that improve security and performance.

> 为了填补第 3 层 IP 与第 1 层物理连接之间的空白，有两个协议运行在第 2 层，为 IP 提供正常运行所需的服务。其中一个协议是串行线路互联网协议（SLIP），它是一个非常简单的第 2 层协议，仅为 IP 提供基本的成帧功能。另一个是点对点协议（PPP），它是一个更复杂、功能齐全的数据链路层协议，除了成帧之外，还提供许多提高安全性和性能的附加功能。

SLIP is extremely simple and easy to implement but lacks certain features of PPP (like authentication, compression, and error detection), which is full featured but more complicated. To draw an analogy, SLIP is a mostly sturdy, ten-year-old compact sedan, while PPP is a shiny, new luxury SUV. Both will get you from here to grandma’s house, but the SUV is going to be safer, more comfortable, and better able to deal with problems that might crop up on the road. If they cost the same to buy and operate, you’d probably choose the SUV. Both SLIP and PPP cost about the same, and unlike an SUV, PPP causes no air pollution and doesn’t guzzle gas. For this reason, PPP is the choice of most serial line connections today and has all but replaced SLIP.

> SLIP 极其简单且易于实现，但缺乏 PPP 所具备的某些特性（如认证、压缩和差错检测）；而 PPP 虽然功能齐全，但也更复杂。打个比方，SLIP 就像一辆大体结实、开了十年的紧凑型轿车，而 PPP 则是一辆崭新闪亮的豪华 SUV。两者都能把你从这里送到外婆家，但 SUV 会更安全、更舒适，也更能应对路上可能出现的各种状况。如果两者的购买和使用成本相同，你大概会选择 SUV。SLIP 和 PPP 的成本大致相同，而且与 SUV 不同，PPP 不会造成空气污染，也不会耗油。正因如此，PPP 成为当今大多数串行线路连接的首选，几乎已经完全取代了 SLIP。

> **[Key Concept / 核心概念]**
>
> SLIP and PPP provide layer 2 connectivity for TCP/IP implementations that run directly over a physical layer link without a layer 2 technology. While SLIP is simpler, PPP is favored due to its many features and capabilities.
>
> SLIP 和 PPP 为直接运行在没有第 2 层技术的物理层链路上的 TCP/IP 实现提供第 2 层连接能力。尽管 SLIP 更简单，但 PPP 凭借其丰富的功能和特性而更受青睐。

Both SLIP and PPP are designed for connections between just two devices; thus, the name point-to-point protocol. Since there are only two devices, A and B, communication is straightforward: A sends to B and B sends to A, and since both deal only with simple two-device connections, they do not have to manage complexities like media access control, collisions, and unique addressing schemes in the way that technologies like Ethernet must.

> SLIP 和 PPP 都是专为仅两台设备之间的连接而设计的，因此得名“点对点协议”。由于只有 A 和 B 两台设备，通信非常直接：A 发给 B，B 发给 A。而且由于两者都只处理简单的双设备连接，它们不必像以太网等技术那样去处理介质访问控制、冲突和唯一寻址方案等复杂问题。

> **[Note / 注]**
>
> Some people don’t consider SLIP and PPP to be part of the true TCP/IP protocol suite. They argue that TCP/IP is defined at layers 3 and higher on the OSI model, that IP is the basis of TCP/IP at layer 3, and that SLIP and PPP are just extra protocols that can be used under TCP/IP. To support their argument, they note that PPP can be used for protocols other than IP, which is true.
>
> 有些人并不认为 SLIP 和 PPP 属于真正意义上的 TCP/IP 协议族。他们认为 TCP/IP 定义在 OSI 模型的第 3 层及更高层，第 3 层的 IP 是 TCP/IP 的基础，而 SLIP 和 PPP 只是可用于 TCP/IP 之下的额外协议。为了支持这一观点，他们指出 PPP 也可用于 IP 以外的其他协议，这一点确实如此。

## Serial Line Internet Protocol (SLIP) / 串行线路互联网协议（SLIP）

The need for a data link layer protocol to allow IP to operate over serial links was identified very early on in the development of TCP/IP. Engineers working on IP needed a way to send IP datagrams over serial links. To solve the problem, they created the very simple protocol SLIP to frame IP messages for transmission across the serial line.

> 在 TCP/IP 发展的极早期，人们就已经意识到需要一种数据链路层协议来让 IP 在串行链路上运行。从事 IP 研发的工程师需要一种通过串行链路发送 IP 数据报的方法。为了解决这个问题，他们创建了非常简单的协议 SLIP，用于对 IP 报文进行成帧以便在串行线路上传输。

Unlike most TCP/IP protocols, SLIP has never been defined as a formalized standard. It was created informally in the early 1980s, and it became the de facto standard before it was ever described in a Request for Comment (RFC). When it was published in 1988 (RFC 1055, “A Nonstandard for Transmission of IP Datagrams over Serial Lines: SLIP”), the decision was made to designate it a “nonstandard protocol.”

> 与大多数 TCP/IP 协议不同，SLIP 从未被定义为正式标准。它在 20 世纪 80 年代初被非正式地创建出来，在首次被写入征求意见稿（RFC）之前，就已经成为了事实上的标准。当它在 1988 年发布时（RFC 1055，《在串行线路上传输 IP 数据报的非标准：SLIP》），人们决定将其定性为一种“非标准协议”。

SLIP was designated nonstandard because it was developed as a very rudimentary, stopgap measure to provide layer 2 framing when needed. SLIP is so simple that there really isn’t much to standardize. Too, it has so many deficiencies that the Internet Engineering Task Force (IETF) apparently didn’t want to formalize it as a standard. RFC 1055 specifically mentions various problems with SLIP (as I’ll discuss later in this chapter) and the fact that work was already under way to define PPP as a more capable successor to SLIP.

> SLIP 之所以被定性为非标准，是因为它最初只是作为在需要时提供第 2 层成帧的极其简陋的权宜之计而开发的。SLIP 简单到几乎没什么可标准化的内容。此外，它存在太多缺陷，互联网工程任务组（IETF）显然不愿将其正式确立为标准。RFC 1055 特别提到了 SLIP 的诸多问题（我将在本章后面讨论），以及当时已经在着手定义功能更强大的 PPP 作为 SLIP 继任者的事实。

> **[Key Concept / 核心概念]**
>
> SLIP provides a layer 2 framing service for IP datagrams but no other features or capabilities.
>
> SLIP 仅为 IP 数据报提供第 2 层成帧服务，不具备其他任何特性或功能。

### SLIP Data Framing Method and General Operation / SLIP 数据成帧方法与基本工作原理

SLIP performs only one function: the framing of data for transmission. Here’s how SLIP framing works. An IP datagram is passed down to SLIP, which breaks it into bytes and sends those bytes one at a time over the link. After the last byte of the datagram is sent, a special byte value is sent that tells the receiving device that the datagram has ended. This is called the SLIP END character, and it has a byte value of 192 in decimal numbers (C0 in hexadecimal and 11000000 binary). That’s basically SLIP framing in a nutshell: Take the whole datagram, send it one byte at a time, and then send the byte 192 to delimit the end of the datagram.

> SLIP 只执行一项功能：对传输的数据进行成帧。以下是 SLIP 成帧的工作方式：一个 IP 数据报向下传递给 SLIP，SLIP 将其拆分为字节，并在链路上逐字节发送。在数据报的最后一个字节发送完毕后，会发送一个特殊的字节值，告知接收设备该数据报已经结束。这个特殊字节称为 SLIP END 字符，其十进制值为 192（十六进制为 C0，二进制为 11000000）。简而言之，这就是 SLIP 成帧的全部原理：取出整个数据报，逐字节发送，然后发送字节 192 来界定数据报的结束。

One minor enhancement to SLIP’s basic operation is to precede the datagram with an END character as well, thus clearly separating the start of the datagram from anything that precedes it. To see why this might be needed, you can imagine that at a particular time you have only one datagram to send: datagram 1. You send 1, and then send the END character to delimit it. Now, suppose there is a pause before the next datagram shows up. During that time, you aren’t transmitting, but if there is line noise, the other device might pick up spurious bytes here and there. If you later receive datagram 2 and just start sending it, the receiving device might think the noise bytes were part of datagram 2.

> 对 SLIP 基本操作的一项小改进是在数据报之前也加上一个 END 字符，从而将数据报的起始位置与之前的任何内容清晰地分隔开来。为了理解为什么需要这样做，你可以设想在某个时刻你只有一个数据报要发送：数据报 1。你发送数据报 1，然后发送 END 字符来界定它。现在，假设在下一个数据报到来之前有一段停顿。在这段时间里你并没有在发送数据，但如果线路上存在噪声，对方设备可能会断断续续地接收到一些虚假字节。如果随后你收到数据报 2 并直接开始发送，接收设备就可能会把那些噪声字节误认为是数据报 2 的一部分。

Starting datagram 2 off with an END character tells the recipient that anything received between this END character and the previous one is a separate datagram. If that’s just noise, then this “noise datagram” is just gibberish that will be rejected at the IP layer. Meanwhile, it doesn’t corrupt the real datagram you wish to send. If no noise occurred on the line between datagrams, then the recipient will just see the END at the start of datagram 2 right after the one at the end of datagram 1 and will ignore the “null datagram” between the two.

> 用一个 END 字符作为数据报 2 的开头，会告知接收方：在这个 END 字符与前一个 END 字符之间收到的任何内容都是一个独立的数据报。如果那只是噪声，那么这个“噪声数据报”就是一堆乱码，会在 IP 层被丢弃；与此同时，它不会破坏你真正想要发送的数据报。如果两个数据报之间线路上没有发生噪声，那么接收方就会在数据报 1 末尾的 END 之后紧接着看到数据报 2 开头的 END，并忽略两者之间的“空数据报”。

But what if the END character is 192 in decimal numbers; what happens if the byte value 192 appears in the datagram itself? Transmitting it as is would fool the recipient into thinking that the datagram ended prematurely. To avoid this, an Escape character (ESC) is defined, which has a decimal value of 219 (DB in hex, 11011011 in binary). This symbol means that “this byte and the next are special.” When a value of 192 appears in the datagram, the sending device replaces it with the ESC character followed by the value 220 decimal. Thus, a single 192 becomes 219 220 (or DB DC in hexadecimal). The recipient translates back from 219 220 to 192.

> 不过，既然 END 字符的十进制值是 192，如果数据报本身就出现了字节值 192 该怎么办呢？如果原样传输，就会误导接收方以为数据报提前结束了。为了避免这种情况，协议定义了一个转义字符（ESC），其十进制值为 219（十六进制为 DB，二进制为 11011011）。该符号表示“本字节及下一个字节是特殊的”。当数据报中出现值 192 时，发送设备会将其替换为 ESC 字符后跟十进制值 220。因此，单个 192 变成了 219 220（十六进制为 DB DC）。接收方随后再将 219 220 还原为 192。

> **[Note / 注]**
>
> The SLIP ESC character is not the same as the ASCII ESC character. They both perform an “escaping” operation but are otherwise unrelated. If the ESC character itself is in the original datagram—that is, if there’s a byte value of 219 in the IP datagram to be sent—the device uses 219 221 instead of just 219.
>
> SLIP 的 ESC 字符与 ASCII 的 ESC 字符并不相同。它们虽然都执行“转义”操作，但除此之外毫无关联。如果原始数据报本身就包含 ESC 字符——也就是说，待发送的 IP 数据报中存在字节值 219——设备会用 219 221 来代替单独的 219。

To summarize, SLIP does the following:

- Breaks an IP datagram into bytes
- Sends the END character (value 192) after the last byte of the datagram; in better implementations, it sends the END character before the first byte as well
- Replaces any byte to be sent in the datagram that is 192 with 219 220
- Replaces any byte to be sent that is 219 with 219 221

> 综上所述，SLIP 执行以下操作：
>
> - 将 IP 数据报拆分为字节；
> - 在数据报的最后一个字节之后发送 END 字符（值为 192）；在更完善的实现中，也会在第一个字节之前发送 END 字符；
> - 将数据报中待发送的任何值为 192 的字节替换为 219 220；
> - 将待发送的任何值为 219 的字节替换为 219 221。

Figure 9-1 shows an example of how this is done with a sample IP datagram. IP datagrams are passed down to the SLIP software at layer 2 (a simplified one with only five bytes is shown here). There, they are framed by surrounding them with END characters (hexadecimal value C0h, shown with diagonal hatching). Special characters with hexadecimal values DBh and C0h are replaced by two-byte sequences. Note that the presence of the bracketing END characters forces the receiving device to see the noise byte (03h, in black) as a separate IP datagram, rather than part of either of the real ones. It will be rejected when passed up to the IP layer.

> 图 9-1 展示了一个使用示例 IP 数据报执行上述过程的例子。IP 数据报向下传递给第 2 层的 SLIP 软件（此处展示的是一个仅有五个字节的简化数据报）。在那里，通过在数据前后加上 END 字符（十六进制值 C0h，图中以斜线阴影表示）来对其进行成帧。十六进制值为 DBh 和 C0h 的特殊字符会被替换为双字节序列。请注意，首尾包裹的 END 字符迫使接收设备将噪声字节（03h，图中以黑色表示）视为一个独立的 IP 数据报，而不是两个真实数据报中任何一个的一部分。当它向上传递给 IP 层时将被丢弃。

![Figure 9-1: Operation of the Serial Line Internet Protocol (SLIP) / 图 9-1：串行线路互联网协议（SLIP）的工作原理](images/fig_9_1.png)

Figure 9-1: Operation of the Serial Line Internet Protocol (SLIP) SLIP’s only function is to frame data from layer 3 (usually IP datagrams) by surrounding them with END characters and replacing special characters as needed.

> 图 9-1：串行线路互联网协议（SLIP）的工作原理。SLIP 的唯一功能是将来自第 3 层的数据（通常是 IP 数据报）进行成帧，即在数据前后加上 END 字符，并根据需要替换特殊字符。

### Problems and Limitations of SLIP / SLIP 的问题与局限性

SLIP’s simplicity does not come without costs. SLIP simply doesn’t provide many of the features and capabilities you really need on modern serial links. SLIP is most deficient in the following areas:

> SLIP 的简单性并非没有代价。SLIP 根本无法提供现代串行链路真正需要的许多特性和功能。SLIP 在以下几个方面缺陷最为明显：

**Standardized Datagram Size Specification** SLIP’s maximum supported datagram size is not standardized and depends on each implementation. The usual default is 1,006 bytes, which becomes the maximum transmission unit (MTU) for the link (see Chapter 27). If a different size is used, you must program this into the IP layer.

> **标准化的数据报大小规范** SLIP 所支持的最大数据报大小并未标准化，而是取决于具体实现。通常的默认值是 1,006 字节，它成为该链路的最大传输单元（MTU，参见第 27 章）。如果使用其他大小，则必须将其手动配置到 IP 层中。

**Error Detection and Correction Mechanism** SLIP doesn’t provide any way of detecting or correcting errors in transmissions. While such protection is provided at higher layers through IP header checksums and other mechanisms, it is a job traditionally also done at layer 2. The reason is that relying on those higher layers means that errors are detected only after an entire datagram has been sent and passed back up the stack at the recipient. Error correction can come only in the form of resending any datagrams that were corrupted. This is inefficient, especially because serial links are generally much slower than normal LAN links.

> **差错检测与纠正机制** SLIP 不提供任何检测或纠正传输错误的方法。虽然高层通过 IP 首部校验和以及其他机制提供了此类保护，但传统上第 2 层也会承担这项工作。原因在于，如果只依赖高层，错误只有在整个数据报发送完毕并在接收端沿协议栈向上传递后才能被发现，而纠错只能通过重传受损数据报的方式进行。这种做法效率很低，尤其是考虑到串行链路通常比普通局域网链路慢得多。

**Control Messaging** SLIP offers no way for the two devices to communicate control information that may be required to manage the link.

> **控制消息传递** SLIP 没有提供让两台设备相互通信以交换管理链路所需控制信息的方法。

**Type Identification** Since SLIP includes no headers of its own, it is not possible to identify that SLIP is being used. While developed for IP, there is no reason why other layer 3 protocols could not be sent using SLIP (if you were running more than one internetworking protocol at the higher layers). However, without type identification, there is no way to mix datagrams from two or more layer 3 protocols on the same link.

> **类型标识** 由于 SLIP 本身不包含任何首部，因此无法标识正在使用的是 SLIP。尽管它是为 IP 开发的，但并没有理由不能用 SLIP 发送其他第 3 层协议（如果你在高层运行着不止一种网际互联协议）。然而，由于缺乏类型标识，无法在同一条链路上混合传输来自两个或更多第 3 层协议的数据报。

**Address Discovery Method** Addressing isn’t needed at layer 2 because there are only two devices in a point-to-point connection, so each device is obviously only sending to the other one. However, devices do need some way of learning each other’s IP addresses for routing at layer 3. SLIP provides no method for this.

> **地址发现方法** 在点对点连接中只有两台设备，每台设备显然只向另一台发送数据，因此第 2 层不需要寻址。不过，设备确实需要某种方式获知对方的 IP 地址以便在第 3 层进行路由。SLIP 对此没有提供任何方法。

**Support for Compression** Compression would improve performance over serial lines that are otherwise slow compared to other technologies. SLIP provides no compression features. (Note, however, that modems usually do support compression at layer 1 for serial connections that use them.) A variant on SLIP called Compressed SLIP or CSLIP was created in the late 1980s, but it was not as widely deployed as regular SLIP.

> **压缩支持** 与其他技术相比，串行线路本身速度较慢，压缩可以提高其性能。但 SLIP 不提供任何压缩功能。（不过请注意，在使用调制解调器的串行连接中，调制解调器通常会在第 1 层支持压缩。）20 世纪 80 年代末曾出现一种名为压缩 SLIP（CSLIP）的变体，但它并未像普通 SLIP 那样得到广泛部署。

**Security Features** SLIP lacks even basic security features, with no means for authenticating connections or encrypting data.

> **安全特性** SLIP 甚至缺乏最基本的安全特性，既没有连接认证手段，也没有数据加密能力。

SLIP’s many shortcomings have led most implementations to move from SLIP to the PPP, which is a much richer data link protocol for direct connections that resolves SLIP’s problems. SLIP is now outdated. Still, SLIP continues to be used in many places. Simplicity is attractive, and people are famous for their inertia: If something is implemented and is working well, many will refuse to change unless they are forced to do so.

> SLIP 的诸多缺陷促使大多数实现从 SLIP 转向了 PPP——这是一种功能丰富得多的直连数据链路协议，解决了 SLIP 存在的所有问题。SLIP 如今已经过时，但在许多地方仍在使用。简单性自有其吸引力，而且人们向来有惯性：如果某个东西已经部署好了并且运行正常，除非迫不得已，否则很多人都会拒绝改变。

## Point-to-Point Protocol (PPP) Overview and Fundamentals / 点对点协议（PPP）概述与基础

Even as SLIP was being documented, work was underway on a newer protocol that would provide full-featured IP transmission over direct links between pairs of devices. The result is PPP, which defines a complete method for robust data link connectivity between devices using serial lines or other physical layers. It includes numerous capabilities and features, including error detection, compression, authentication, and encryption.

> 甚至在 SLIP 刚被整理成文档之时，人们就已经开始着手研发一种新协议，以便在两台设备之间的直接链路上提供功能齐全的 IP 传输。其成果便是 PPP，它为使用串行线路或其他物理层的设备之间定义了一套完整而稳健的数据链路连接方法。它包含众多能力和特性，包括差错检测、压缩、认证和加密。

The proliferation of serial links, especially for dial-up Internet access, has led to the widespread use of PPP. PPP is now one of the most popular layer 2 WAN technologies in the networking world, and has replaced SLIP as the standard for serial connections on all but legacy implementations. While most often associated with dial-up modem use, PPP can run across any similar type of physical layer link. For example, it is often used to provide layer 2 functionality on Integrated Services Digital Network (ISDN).

> 串行链路的普及（尤其是拨号接入互联网的兴起）推动了 PPP 的广泛使用。PPP 如今已成为网络世界中最受欢迎的第 2 层广域网技术之一，除了遗留系统外，它已全面取代 SLIP 成为串行连接的标准。尽管 PPP 最常与拨号调制解调器联系在一起，但它可以运行在任何类似类型的物理层链路上。例如，它常被用来在综合业务数字网（ISDN）上提供第 2 层功能。

> **[Note / 注]**
>
> Although PPP is called a protocol and is usually considered part of TCP/IP, it is really more a protocol suite, since its operation is based on procedures defined in many individual protocols. Alternatively, its components can be viewed as subprotocols within PPP, even though they are not usually called that in the standards.
>
> 尽管 PPP 被称为一种协议且通常被视为 TCP/IP 的一部分，但它实际上更像是一个协议族，因为它的运行建立在许多独立协议所定义的规程之上。或者也可以将其各个组件视为 PPP 内部的子协议，尽管标准文档中通常并不这样称呼它们。

### Development and Standardization / 发展与标准化

Unlike SLIP, PPP was developed to be a complete protocol suite that would enable fully functional layer 2 connectivity to support not just IP, but the transmission of other network layer protocols as well.

> 与 SLIP 不同，PPP 在开发之初就定位为一个完整的协议族，旨在实现功能完备的第 2 层连接，不仅支持 IP，还支持其他网络层协议的传输。

PPP’s history goes back to the late 1980s, when SLIP was the de facto standard for serial IP implementations. The first formal IETF document related to PPP was RFC 1134 (1989). This RFC was not the standard itself, but a proposal for what would eventually be defined as the first main PPP standard, RFC 1171 (1990). RFC 1171 was revised several times, and several other documents were added to it to define the various protocols that compose the entire PPP suite.

> PPP 的历史可以追溯到 20 世纪 80 年代末，当时 SLIP 还是串行 IP 实现的事实标准。与 PPP 相关的第一份正式 IETF 文档是 RFC 1134（1989 年）。这份 RFC 本身并非标准，而是一份提案，最终演化为第一个主要的 PPP 标准——RFC 1171（1990 年）。RFC 1171 历经多次修订，并陆续增加了若干其他文档，用于定义构成整个 PPP 协议族的各个协议。

> **[Note / 注]**
>
> Rather than try to develop PPP from scratch, the IETF decided to base it on the ISO High-Level Data Link Control (HDLC) protocol, which was initially developed by IBM. HDLC is a derivative of the Synchronous Data Link Control (SDLC) Protocol. PPP’s developers adapted its framing structure and some of its general operation from HDLC.
>
> IETF 没有尝试从零开始开发 PPP，而是决定以 ISO 高级数据链路控制（HDLC）协议为基础，该协议最初由 IBM 开发，是同步数据链路控制（SDLC）协议的衍生协议。PPP 的开发者借鉴并改编了 HDLC 的成帧结构及部分基本工作方式。

### Function and Architecture / 功能与体系结构

PPP is a connection-oriented protocol that enables layer 2 links over a variety of different physical layer connections. It is supported on both synchronous and asynchronous lines and can operate in half-duplex or full-duplex mode. It was designed to carry IP traffic, but is general enough to allow any type of network layer datagram to be sent over a PPP connection. As its name implies, PPP is designed for point-to-point connections between two devices, and it assumes that frames are sent and received in the same order.

> PPP 是一种面向连接的协议，能够在多种不同的物理层连接上建立第 2 层链路。它同时支持同步线路和异步线路，并且可以在半双工或全双工模式下运行。它原本是为承载 IP 流量而设计的，但具备足够的通用性，允许任何类型的网络层数据报通过 PPP 连接传输。顾名思义，PPP 专为两台设备之间的点对点连接而设计，并且假定帧的发送顺序与接收顺序一致。

PPP fits into TCP/IP in the network interface layer (link layer), as shown in Figure 9-2. PPP’s operation follows a specific sequence, including a multistep Link Establishment phase that may include optional authentication.

> 如图 9-2 所示，PPP 位于 TCP/IP 的网络接口层（链路层）。PPP 的运行遵循特定的顺序，其中包括一个包含多个步骤的链路建立阶段，该阶段还可以包含可选的认证过程。

![Figure 9-2: PPP location in the TCP/IP architecture / 图 9-2：PPP 在 TCP/IP 体系结构中的位置](images/fig_9_2.png)

Figure 9-2: PPP location in the TCP/IP architecture PPP is the interface between the IP and a physical link such as a serial line or dial-up networking connection. This corresponds to layer 2 in the OSI Reference Model.

> 图 9-2：PPP 在 TCP/IP 体系结构中的位置。PPP 是 IP 与物理链路（如串行线路或拨号网络连接）之间的接口，对应于 OSI 参考模型中的第 2 层。

### Advantages and Benefits / 优势与益处

A list of PPP’s strengths reads very much like a list of SLIP’s weaknesses, as explained earlier in this chapter. Some of PPP’s specific benefits include the following:

- A more comprehensive framing mechanism compared to the single END character in SLIP
- Specification of the encapsulated protocol to allow multiple layer 3 protocols to be multiplexed on a single link
- Error detection for each transmitted frame through the use of a cyclic redundancy check (CRC) code in each frame header
- A robust mechanism for negotiating link parameters, including the maximum frame size permitted
- A method for testing links before datagram transmission takes place and for monitoring link quality
- Support for authentication of the connection using multiple authentication protocols
- Support for additional optional features, including compression, encryption, and link aggregation (allowing two devices to use multiple physical links as if they were a single, higher-performance link)

> PPP 的优势清单读起来几乎就像本章前面所讲的 SLIP 缺陷清单的反面。PPP 的具体益处包括以下几个方面：
>
> - 相较于 SLIP 的单个 END 字符，拥有更完善的成帧机制；
> - 明确标识所封装的协议类型，允许在单条链路上复用多种第 3 层协议；
> - 通过在每个帧首部（或帧尾校验字段）使用循环冗余校验（CRC）码，为每个传输帧提供差错检测；
> - 具备稳健的链路参数协商机制，包括协商允许的最大帧长度；
> - 提供在数据报传输之前测试链路以及监控链路质量的方法；
> - 支持使用多种认证协议对连接进行认证；
> - 支持额外的可选特性，包括压缩、加密以及链路聚合（允许两台设备将多条物理链路当作一条更高性能的单一链路来使用）。

The proliferation of serial links, especially for dial-up Internet access, has led to widespread use of PPP. It is now one of the most popular layer 2 WAN technologies in the networking world, and it has replaced SLIP as the standard for serial connections on all but legacy implementations. While most often associated with dial-up modem use, PPP can run across any similar type of physical layer link. For example, it is often used to provide layer 2 functionality on ISDN.

> 串行链路的普及（尤其是拨号接入互联网的兴起）促使 PPP 得到广泛使用。它如今已是网络世界中最受欢迎的第 2 层广域网技术之一，除了遗留实现外，它已取代 SLIP 成为串行连接的标准。虽然最常与拨号调制解调器关联，但 PPP 可以运行在任何类似类型的物理层链路上，例如它常用于在 ISDN 上提供第 2 层功能。

> **[Key Concept / 核心概念]**
>
> PPP is a complete link layer protocol suite for devices using TCP/IP. It provides framing, encapsulation, authentication, quality monitoring, and other features that enable robust operation of TCP/IP over a variety of physical layer connections.
>
> PPP 是一套面向 TCP/IP 设备的完整链路层协议族。它提供成帧、封装、认证、质量监控等诸多功能，使 TCP/IP 能够在各种物理层连接上稳健运行。

One key advantage of PPP is that it is extensible. Over the years, new protocols have been added to the suite in order to provide additional features or capabilities. For example, PPP is designed not to use just a single authentication protocol, but to allow a choice.

> PPP 的一大核心优势在于其可扩展性。多年来，不断有新协议被添加到该协议族中，以提供额外的特性或能力。例如，PPP 并非设计为只使用单一认证协议，而是允许在多种协议之间进行选择。

PPP’s success has even led to the development of derivative protocols like PPP over Ethernet (PPPoE) and PPP over ATM (PPPoA). These derivatives actually layer PPP over existing data link layer technologies, which demonstrates how valued PPP’s features are. Even when a layer 2 technology is already in use, you can apply PPP on top to provide authentication and management benefits for services like Digital Subscriber Line (DSL).

> PPP 的成功甚至催生了诸如以太网上的 PPP（PPPoE）和 ATM 上的 PPP（PPPoA）等衍生协议。这些衍生协议实际上是将 PPP 叠加在现有的数据链路层技术之上，这充分表明了 PPP 各项特性的宝贵价值。即使底层已经使用了第 2 层技术，依然可以在其上应用 PPP，从而为数字用户线路（DSL）等业务提供认证和管理方面的优势。

### PPP Main Components / PPP 的主要组件

At the highest level, PPP’s functions can be broken down into several components. Each encompasses a general class of PPP functionality and is represented by either one protocol in the suite or a set of protocols. The PPP standard describes three main components of PPP:

> 从最高层面上看，PPP 的功能可以划分为若干组件。每个组件涵盖一类通用的 PPP 功能，并由协议族中的某一个协议或一组协议来体现。PPP 标准描述了 PPP 的三个主要组件：

**PPP Encapsulation Method** The primary job of PPP is to take higher-layer messages, such as IP datagrams, and encapsulate them for transmission over the underlying physical layer link. To this end, PPP defines a special frame format for encapsulating data for transmission, based on the framing used in HDLC. The PPP frame was designed to be small and contain only simple fields in order to maximize bandwidth efficiency and speed in processing.

> **PPP 封装方法** PPP 的首要任务是接收高层报文（如 IP 数据报），并将其封装以便在底层物理层链路上进行传输。为此，PPP 基于 HDLC 所采用的成帧方式，定义了一种专门用于封装传输数据的帧格式。PPP 帧被设计得非常精简，仅包含简单字段，以最大限度地提高带宽利用率和处理速度。

**Link Control Protocol (LCP)** LCP is responsible for setting up, maintaining, and terminating the link between devices. It is a flexible, extensible protocol that allows many configuration parameters to be exchanged to ensure that both devices agree on how the link will be used.

> **链路控制协议（LCP）** LCP 负责建立、维护和终止设备之间的链路。它是一种灵活且可扩展的协议，允许双方交换大量配置参数，以确保两台设备就链路的使用方式达成一致。

**Network Control Protocols (NCPs)** PPP supports the encapsulation of many different layer 3 datagram types. Some of these require additional setup before the link can be activated. Once the general link setup is completed with LCP, control is passed to the NCP that is specific to the layer 3 protocol being carried on the PPP link. For example, when IP is carried over PPP, the NCP used is the PPP Internet Protocol Control Protocol (IPCP). Other NCPs are defined for supporting the Internetworking Packet Exchange (IPX) protocol, the NetBIOS Frames (NBF) protocol, and so forth.

> **网络控制协议（NCP）** PPP 支持封装多种不同类型的第 3 层数据报，其中有些在链路激活之前需要额外的配置。一旦通过 LCP 完成通用的链路建立，控制权就会移交给与 PPP 链路上所承载的第 3 层协议相对应的 NCP。例如，当 PPP 上承载 IP 时，所使用的 NCP 是 PPP 互联网协议控制协议（IPCP）。此外，还定义了用于支持网际包交换（IPX）协议、NetBIOS 帧（NBF）协议等的其他 NCP。

The PPP encapsulation method and LCP are defined in the main PPP standard and some support standards; the NCPs are described in separate standard documents, one per NCP.

> PPP 封装方法和 LCP 定义在 PPP 主标准及部分支持标准中；而各个 NCP 则分别定义在独立的标准文档中，每个 NCP 对应一份文档。

### PPP Functional Groups / PPP 的功能组

While PPP’s main components constitute much of the total package, I would add two additional functional groups. These represent some of the many extra protocols that have been added to the suite over time to support or enhance its basic operation:

> 虽然 PPP 的主要组件构成了整个体系的大部分内容，但我还想补充两个额外的功能组。它们代表了随着时间推移被添加到协议族中、用于支持或增强其基本运行的众多扩展协议：

**LCP Support Protocols** Several protocols in the PPP suite are used during the link negotiation process, either to manage it or to configure options. Examples include the authentication protocols Challenge Handshake Authentication Protocol (CHAP) and Password Authentication Protocol (PAP), which are used by LCP during the optional Authentication phase. These are discussed in Chapter 10.

> **LCP 支持协议** PPP 协议族中有若干协议用于链路协商过程，负责管理协商或配置选项。例如挑战握手认证协议（CHAP）和口令认证协议（PAP），它们由 LCP 在可选的认证阶段调用。这些协议将在第 10 章中讨论。

**LCP Optional Feature Protocols** A number of protocols have been added to the basic PPP suite over the years to enhance its operation once a link has been set up and datagrams are being passed between devices. For example, the PPP Compression Control Protocol (CCP) allows compression of PPP data; the PPP Encryption Control Protocol (ECP) enables datagrams to be encrypted for security; and the PPP Multilink Protocol (PPP MP) allows a single PPP link to be operated over multiple physical links. These protocols often also require additional setup during link negotiation, so many of them define extensions (such as extra configuration options) that are negotiated as part of LCP.

> **LCP 可选特性协议** 多年来，基础 PPP 协议族中增加了许多协议，用于在链路建立且设备间开始传递数据报后增强其运行能力。例如，PPP 压缩控制协议（CCP）允许对 PPP 数据进行压缩；PPP 加密控制协议（ECP）支持对数据报进行加密以保障安全；PPP 多链路协议（PPP MP）允许单条 PPP 链路在多条物理链路上运行。这些协议通常也需要在链路协商期间进行额外配置，因此它们大多定义了作为 LCP 一部分进行协商的扩展（例如额外的配置选项）。

> **[Note / 注]**
>
> Each optional protocol is defined by a specific standards document, as you will see later in this chapter.
>
> 正如你将在本章后面看到的，每个可选协议都由一份专门的标准文档进行定义。

### General Operation / 基本工作原理

Although the PPP suite includes dozens of protocols, its general operation is really quite straightforward. Essentially, PPP involves the following three basic steps (see Figure 9-3):

1. **Link Setup and Configuration** Before the two devices can exchange information, they must make contact and set up a link between them. During link setup, the devices agree on all the parameters needed to manage the operation of the link. LCP begins this process and invokes the help of support protocols as needed, for options like authentication. Once the link is set up, in order to complete link setup, the appropriate NCP is called for whatever layer 3 technology is being carried on the link.
2. **Link Operation** The devices use the link to send datagrams. Each device transmits by encapsulating layer 3 datagrams and sending them down to layer 1 to be transmitted. Each device receives by taking PPP frames sent up from its own physical layer, stripping off the PPP header and passing the datagram up to layer 3. Where appropriate, optional protocols are used at this stage to offer features such as compression (CCP).
3. **Link Termination** When either device decides that it no longer wants to communicate, it terminates the link.

> 尽管 PPP 协议族包含数十个协议，但它的基本工作流程实际上相当直接。本质上，PPP 包含以下三个基本步骤（见图 9-3）：
>
> 1. **链路建立与配置** 在两台设备能够交换信息之前，它们必须先建立联系并在彼此之间搭建链路。在链路建立期间，双方就管理链路运行所需的所有参数达成一致。LCP 启动这一过程，并在需要时调用支持协议来处理认证等选项。链路初步建立后，为了完成整个链路建立过程，还会针对链路上所承载的第 3 层技术调用相应的 NCP。
> 2. **链路运行** 设备利用该链路发送数据报。发送时，每台设备将第 3 层数据报封装起来，并向下传递给第 1 层进行传输；接收时，每台设备从自身的物理层接收向上传递的 PPP 帧，剥离 PPP 首部，并将数据报向上交给第 3 层。在适用情况下，此阶段会使用可选协议来提供压缩（CCP）等功能。
> 3. **链路终止** 当任意一方设备决定不再通信时，便会终止该链路。

![Figure 9-3: Overview of PPP operation / 图 9-3：PPP 工作流程概览](images/fig_9_3.png)

Figure 9-3: Overview of PPP operation In simplest terms, PPP consists of only three basic steps: link setup, link operation, and link termination.

> 图 9-3：PPP 工作流程概览。简单来说，PPP 仅由三个基本步骤组成：链路建立、链路运行和链路终止。

Link setup is by far the most complicated of these general steps, because it involves several substeps used to negotiate link parameters and options.

> 在这些基本步骤中，链路建立无疑是最复杂的，因为它涉及多个用于协商链路参数和选项的子步骤。

### PPP Link Setup and Phases / PPP 链路建立与各阶段

Before data can be exchanged on a PPP connection, a link must be set up between the two devices. As part of this setup task, a configuration process is undertaken whereby the devices configure the link and agree on the parameters for how data should be passed between them. Only when this is completed can frames actually pass over the link.

> 在 PPP 连接上交换数据之前，必须在两台设备之间建立链路。作为建立任务的一部分，双方会执行配置过程，对链路进行配置并就彼此间传递数据的参数达成一致。只有完成这一过程后，帧才能真正在链路上传输。

LCP is generally in charge of setting up and maintaining PPP links. LCP may invoke an authentication protocol (PAP or CHAP) when PPP is configured to use authentication. Once an LCP link has been opened, PPP invokes one or more NCPs for the layer 3 protocol being carried on the link. These perform any network-layer-specific configuration needed before the link can carry that particular network layer protocol.

> LCP 通常负责建立和维护 PPP 链路。当 PPP 配置为使用认证时，LCP 可能会调用认证协议（PAP 或 CHAP）。一旦 LCP 链路打开，PPP 就会为链路上所承载的第 3 层协议调用一个或多个 NCP。在这些链路能够承载特定的网络层协议之前，NCP 会执行所有与该网络层相关的特定配置。

The operation of a PPP link can be described as having a life of sorts: A PPP link is established, configured, used, and eventually terminated. The process of setting up, using, and closing a PPP link is described in the PPP standard as a series of phases or states. This is a type of finite state machine (FSM), which is a tool used to explain the operation of protocols. The general concept behind an FSM is described in the section discussing the finite state machine of the Transmission Control Protocol (TCP), in Chapter 47.

> PPP 链路的运行可以形容为拥有某种“生命周期”：一条 PPP 链路历经建立、配置、使用，最终被终止。建立、使用和关闭 PPP 链路的过程在 PPP 标准中被描述为一系列阶段或状态。这是一种有限状态机（FSM），即一种用于阐释协议运行机制的工具。关于 FSM 的一般概念，将在第 47 章讨论传输控制协议（TCP）有限状态机的部分中进行介绍。

To better understand how PPP works, let’s look at these phases and how the transition is made from one to the next during the lifetime of the link. For the sake of clarity, this description is based on an example for which Device A is a PC connecting via dial-up networking to Remote Host B (see Figure 9-4).

> 为了更好地理解 PPP 的工作原理，让我们来看看这些阶段，以及在链路的生命周期中状态是如何从一个阶段转换到下一个阶段的。为清晰起见，下面的说明基于这样一个示例：设备 A 是一台通过拨号网络连接到远程主机 B 的个人计算机（见图 9-4）。

> **[Note / 注]**
>
> When we talk about a PPP link overall, we are talking about the status of the LCP connection between the two devices. Once an LCP link has been opened, each of the NCPs used on the link can be opened or closed independently of the overall PPP (LCP) link. You'll see how this works momentarily.
>
> 当我们从整体上谈论一条 PPP 链路时，我们指的是两台设备之间 LCP 连接的状态。一旦 LCP 链路打开，链路上所使用的每一个 NCP 都可以独立于整体 PPP（LCP）链路进行打开或关闭。你很快就会看到它是如何运作的。

#### Link Dead Phase / 链路静止阶段（Link Dead）

By design, the PPP link always begins and ends in the Link Dead phase. This phase represents the situation in which there is no physical layer link established between the two devices. The link remains here until the physical layer link is set up, at which point it proceeds to the Link Establishment phase.

> 按照设计，PPP 链路总是从链路静止阶段开始，并最终回到该阶段。该阶段表示两台设备之间尚未建立物理层链路的状态。链路会一直停留在此阶段，直到物理层链路建立起来，届时它将进入链路建立阶段。

In this example, when Device A is first turned on, there is no physical layer connection (modem connection) between it and Device B. Once the connection is made, the link can proceed to phase 2.

> 在本例中，当设备 A 刚开机时，它与设备 B 之间还没有物理层连接（调制解调器连接）。一旦建立连接，链路就可以进入第 2 阶段。

> **[Note / 注]**
>
> In a direct connection, such as a serial cable linking two PCs, the link may stay in the Link Dead phase for only a fraction of a second, until the physical layer connection is detected.
>
> 在直接连接中（例如用串行电缆连接两台 PC），链路在链路静止阶段可能仅停留极短的一瞬间，直到检测到物理层连接为止。

#### Link Establishment Phase / 链路建立阶段（Link Establishment）

The physical layer is now connected and LCP performs the basic setup of the link. Device A sends an LCP configuration request message to Device B over the physical link, specifying the parameters it wishes to use. If Device B agrees, it replies with an acknowledgment. If Device B doesn’t agree, it returns a negative acknowledgment or rejection, telling Device A what it won’t accept. Device A can then try a different configuration request with new parameters that Device B may accept. (This process is described in more detail in Chapter 10.)

> 此时物理层已连通，LCP 开始执行链路的基本建立工作。设备 A 通过物理链路向设备 B 发送一条 LCP 配置请求报文，指明其希望使用的参数。如果设备 B 同意，就回复一条确认报文；如果设备 B 不同意，就返回一条否认报文或拒绝报文，告知设备 A 哪些内容无法接受。随后，设备 A 可以尝试发送包含新参数的另一条配置请求，以期设备 B 能够接受。（这一过程将在第 10 章中更详细地介绍。）

If Device A and Device B eventually come to agreement, the link status is considered LCP open and will proceed to the Authentication phase. If they cannot agree, the physical link is terminated, and it returns to the Link Dead phase.

> 如果设备 A 和设备 B 最终达成一致，链路状态即被视为 LCP 打开（LCP open），并进入认证阶段。如果双方无法达成一致，物理链路将被终止，并退回到链路静止阶段。

#### Authentication Phase / 认证阶段（Authentication）

In many cases, a device may require authentication before it will permit another device to connect. (This is usually the case when PPP is used for dial-up.) Authentication is not mandatory in PPP, however. When it is used, the appropriate authentication protocol (CHAP or PAP) is employed.

> 在许多情况下，一台设备在允许另一台设备接入之前可能会要求进行认证（PPP 用于拨号接入时通常如此）。不过，认证在 PPP 中并非强制性的。当启用认证时，就会使用相应的认证协议（CHAP 或 PAP）。

After successful authentication, the link proceeds to the Network Layer Protocol phase. If authentication is not successful, the link fails and transitions to the Link Termination phase.

> 认证成功后，链路进入网络层协议阶段。如果认证失败，链路建立失败并转入链路终止阶段。

#### Network Layer Protocol Phase / 网络层协议阶段（Network Layer Protocol）

Once the basic link has been configured and authentication has completed, the general setup of the LCP link is complete. Now, the specific configuration of the appropriate network layer protocol is performed by invoking the appropriate NCP, such as IPCP, IPXCP, and so forth.

> 一旦基本链路配置完毕且认证完成，LCP 链路的通用建立工作就告一段落。接下来，通过调用相应的 NCP（如 IPCP、IPXCP 等），对对应的网络层协议执行具体配置。

Each particular network layer protocol whose NCP is successfully configured is considered to be open on the LCP link. More than one NCP can be open on a particular PPP link, and each can be closed independently when it is no longer needed. Once all necessary NCPs have been invoked, the link proceeds to the Link Open state, even if none of the NCPs were successfully opened.

> 凡是其 NCP 成功配置的网络层协议，都被视为已在该 LCP 链路上打开。在一条特定的 PPP 链路上可以同时打开多个 NCP，而且每个 NCP 在不再需要时都可以独立关闭。一旦所有必需的 NCP 都已调用完毕，链路就进入链路打开状态，即使没有任何一个 NCP 成功打开也是如此。

> **[Note / 注]**
>
> Some PPP features require the negotiation of additional options between the two devices, which may perform their own link establishment process during the Network Layer Protocol phase. The PPP Compression Control Protocol (CCP) sets up data compression in this manner.
>
> 某些 PPP 特性需要两台设备之间协商额外选项，它们可能会在网络层协议阶段执行各自的链路建立过程。PPP 压缩控制协议（CCP）正是以这种方式建立数据压缩的。

#### Link Open Phase / 链路打开阶段（Link Open）

In the Link Open state, the LCP link and one or more NCP links are open and operational. Data can be passed for each NCP that has been successfully set up.

> 在链路打开状态下，LCP 链路以及一个或多个 NCP 链路处于打开并正常运行的状态。每个成功建立的 NCP 都可以开始传输数据。

The link can be terminated at any time by either device for a variety of reasons. These may include a user request (you click Disconnect when you want to log off your dial-up session); link quality problems (the modem hangs up on you due to line noise); or some other cause (you spend too much time in the bathroom and your ISP’s idle timer logs you out). When any of these occur, the LCP link is broken, and the link transitions to the Link Termination phase.

> 任何一方设备都可以随时因各种原因终止链路。这些原因可能包括用户请求（例如你想注销拨号会话时点击“断开连接”）、链路质量问题（调制解调器因线路噪声而挂断），或其他原因（比如你在洗手间待了太久，ISP 的空闲计时器把你强制下线了）。只要发生上述任一情况，LCP 链路就会中断，链路转入链路终止阶段。

#### Link Termination Phase / 链路终止阶段（Link Termination）

The device terminating the link sends a special LCP termination frame, and the other device acknowledges it. The link then returns to the Link Dead phase. If the termination was by request and the physical layer connection is still active, the PPP implementation should specifically signal the physical layer to terminate the layer 1 connection.

> 发起终止链路的设备会发送一个特殊的 LCP 终止帧，对方设备则予以确认。随后链路返回链路静止阶段。如果终止是由请求触发且物理层连接仍处于活动状态，PPP 实现应当明确向物理层发出信号，以终止第 1 层连接。

You should remember that the basic link is established by LCP, and NCP links are set up within the LCP link. Closing an NCP link does not cause the LCP link to be closed. Even if all NCPs are closed, the LCP link remains open. (Of course, no data can be passed until an appropriate NCP link is reestablished; a device is required to discard frames received that contain any layer 3 protocol that does not have an open NCP.) To terminate a PPP connection, only the LCP link needs to be terminated in the Link Termination phase; the NCPs do not need to be explicitly closed.

> 请记住，基础链路是由 LCP 建立的，而 NCP 链路则是在 LCP 链路内部建立的。关闭一条 NCP 链路并不会导致 LCP 链路关闭；即使所有 NCP 都已关闭，LCP 链路仍保持打开状态。（当然，在重新建立相应的 NCP 链路之前无法传输任何数据；如果设备收到包含某个未打开 NCP 的第 3 层协议的帧，必须将其丢弃。）要终止一条 PPP 连接，只需在链路终止阶段终止 LCP 链路即可，无需显式关闭各个 NCP。

Figure 9-4 shows the PPP phases and the circumstances under which transitions occur between them. The PPP connection between two devices begins in the Link Dead state and proceeds through three intermediate phases until the link is fully opened. It remains in the stable Link Open phase until terminated. The lighter boxes show the corresponding change in the status of the PPP link as transitions are made between phases.

> 图 9-4 展示了 PPP 的各个阶段以及它们之间发生状态转换的条件。两台设备之间的 PPP 连接始于链路静止状态，历经三个中间阶段直至链路完全打开，并在稳定的链路打开阶段持续运行直至被终止。图中颜色较浅的方框显示了在各阶段之间转换时 PPP 链路状态的相应变化。

![Figure 9-4: PPP phases / 图 9-4：PPP 各阶段](images/fig_9_4.png)

Figure 9-4: PPP phases A PPP connection follows a mainly linear sequence of transitions from the Link Dead Phase through the Link Open Phase.

> 图 9-4：PPP 各阶段。PPP 连接主要按照线性顺序，从链路静止阶段逐步转换至链路打开阶段。

Table 9-1 summarizes the PPP phases; the LCP Link Status and NCP Link Status columns show the status of the link as the phase starts.

> 表 9-1 总结了 PPP 的各个阶段；其中的“LCP Link Status（LCP 链路状态）”和“NCP Link Status（NCP 链路状态）”两列显示了各阶段开始时的链路状态。

![Table 9-1: PPP Phases](images/table_9_1.png)

### PPP Standards / PPP 标准

While it makes sense for different parts of PPP to be covered in different standards, this does make it much harder to learn how PPP works. Also, literally dozens of RFCs cover PPP’s main operation, its various protocols, and other related issues. You can find most of them by consulting a master list of RFCs and searching for the string “PPP,” but you will find them in numerical (RFC number) order, which isn’t very meaningful in terms of how the protocols are used. You also have to differentiate between the ones that are current and those that are obsolete.

> 虽然将 PPP 的不同部分分散在不同的标准文档中合情合理，但这确实让学习 PPP 的工作原理变得更加困难。此外，涵盖 PPP 主要运行机制、各类协议及其他相关问题的 RFC 确实多达数十份。你可以查阅 RFC 总表并搜索字符串“PPP”来找到其中的大部分文档，但它们是按编号（RFC 编号）顺序排列的，这对理解各协议的实际用途并没有太大帮助。此外，你还必须区分哪些文档是现行有效的，哪些已经废弃。

Table 9-2 lists the most important and interesting PPP-related RFCs. To make it easier to see what the RFCs are about, I have organized them into five groups, as follows:

> 表 9-2 列出了最重要且最值得关注的 PPP 相关 RFC。为了便于理解这些 RFC 的内容，我将它们划分为以下五个组：

**Core** These are PPP’s main documents. They cover the basic operation of PPP including the PPP LCP and encapsulation of datagrams.

> **核心（Core）** 这些是 PPP 的主要文档，涵盖了 PPP 的基本运行机制，包括 PPP LCP 和数据报的封装。

**LCP Support** These protocols support the basic operation of LCP. I’ve only included the ones that provide authentication services during link startup.

> **LCP 支持（LCP Support）** 这些协议支持 LCP 的基本运行。我只收录了在链路启动期间提供认证服务的那些协议。

**NCPs** These protocols negotiate parameters specific to various layer 3 protocols carried over PPP.

> **网络控制协议（NCPs）** 这些协议负责协商 PPP 上所承载的各种第 3 层协议的特定参数。

**Features** These protocols define optional features used with PPP, such as compression and encryption.

> **特性（Features）** 这些协议定义了与 PPP 配合使用的可选特性，例如压缩和加密。

**Applications and Miscellaneous** These are the protocols that describe how PPP can be adapted to run over particular types of links or that don’t really fit into any of the previous groups.

> **应用与杂项（Applications and Miscellaneous）** 这些协议描述了如何对 PPP 进行适配以在特定类型的链路上运行，或者收录了不太适合归入前述任何一组的协议。

Within each group, the RFCs are listed in numerical order, which is also date order. Only the most recent RFC is listed, not earlier ones that were made obsolete (with the exception of RFC 1334, which, despite being made obsolete, is still important).

> 在每一组中，RFC 均按编号顺序排列，这同时也是时间先后顺序。表中仅列出了最新的 RFC，未列出已被废弃的早期版本（RFC 1334 除外，尽管它已被废弃，但仍然很重要）。

![Table 9-2: PPP Standards](images/table_9_2.png)

![Table 9-2: PPP Standards (continued)](images/table_9_2_cont.png)

# Chapter 10: PPP Core Protocols: Link Control, Network Control, and Authentication / 第 10 章 PPP 核心协议：链路控制、网络控制与认证

This chapter describes the protocols responsible for PPP link setup and basic operation, including Link Control Protocol (LCP) and the Network Control Protocols (NCPs) used to configure PPP for different layer 3 protocols. I also discuss the two PPP authentication protocols, Password Authentication Protocol (PAP) and Challenge Handshake Authentication Protocol (CHAP), which are used to provide authentication during link setup.

> 本章介绍负责 PPP 链路建立与基本运行的核心协议，包括链路控制协议（LCP）以及用于针对不同第 3 层协议配置 PPP 的网络控制协议（NCP）。此外，我还将讨论两种 PPP 认证协议——密码认证协议（PAP）和质询握手认证协议（CHAP），它们用于在链路建立阶段提供身份认证。

## Link Control Protocol (LCP) / 链路控制协议（LCP）

Of all the PPP suite protocols, LCP is the most important. It is responsible for PPP’s overall successful operation, and plays a key role in each PPP link stage: configuration, maintenance, and termination (as discussed in Chapter 9). Link configuration is performed during the initial link establishment phase; link maintenance occurs while the link is open, and link termination happens in the link termination phase.

> 在整个 PPP 协议族中，LCP 是最为重要的协议。它负责确保 PPP 的整体正常运行，并在 PPP 链路的每个阶段——配置、维护与终止（如第 9 章所述）——都发挥着关键作用。链路配置在初始的链路建立阶段执行；链路维护在链路打开期间进行；而链路终止则发生在链路终止阶段。

Figure 10-1 provides an overview of many of the message exchanges performed by LCP during different phases of a PPP connection. Link configuration is shown here as a simple exchange of a Configure-Request and Configure-Ack. After subsequent exchanges using other PPP protocols to authenticate and configure one or more NCPs, the link enters the link open phase. In this example, Echo-Request and Echo-Reply messages are first used to test the link, followed by the sending and receiving of data by both devices. One Data message is shown being rejected due to an invalid Code field. Finally, the link is terminated using Terminate-Request and Terminate-Ack messages.

> 图 10-1 概览了 LCP 在 PPP 连接不同阶段所执行的多种消息交互。图中将链路配置展示为一次简单的 Configure-Request（配置请求）与 Configure-Ack（配置确认）交互。随后，通过其他 PPP 协议完成身份认证并配置一个或多个 NCP 后，链路进入链路打开阶段。在此示例中，首先使用 Echo-Request（回显请求）和 Echo-Reply（回显应答）消息测试链路，接着两端设备开始收发数据。图中还展示了一条因 Code（代码）字段无效而被拒绝的 Data（数据）消息。最后，使用 Terminate-Request（终止请求）和 Terminate-Ack（终止确认）消息终止链路。

![Figure 10-1: PPP Link Control Protocol (LCP) message exchanges / 图 10-1：PPP 链路控制协议（LCP）消息交互](images/fig_10_1.png)

Figure 10-1: PPP Link Control Protocol (LCP) message exchanges. This diagram shows the different message exchanges performed by LCP during link configuration, maintenance, and termination.

> 图 10-1：PPP 链路控制协议（LCP）消息交互。该图展示了 LCP 在链路配置、维护与终止阶段所执行的不同消息交互。

### LCP Packets / LCP 分组

Devices use LCP to control the PPP link by sending LCP messages across the physical link between them. These messages are called both LCP packets and LCP frames. Although the standard uses packet, the term frame is preferred because layer 2 messages are normally called frames. The main PPP document defines 11 different LCP frames, which are divided into three groups that correspond to the three link stages. Four LCP frame types are used for link configuration, five for maintenance, and two for termination.

> 设备通过在彼此间的物理链路上发送 LCP 消息，使用 LCP 来控制 PPP 链路。这些消息既被称为 LCP 分组（packet），也被称为 LCP 帧（frame）。尽管标准文档使用的是“分组”一词，但更推荐使用“帧”，因为第 2 层消息通常都称为帧。PPP 主标准文档定义了 11 种不同的 LCP 帧，分为三组，分别对应链路的三个阶段：4 种 LCP 帧类型用于链路配置，5 种用于链路维护，2 种用于链路终止。

In the following section I’ll discuss each of the three major functions of LCP and how the frames are used in each. (Chapter 12 describes the frame formats for the packets themselves.)

> 在接下来的章节中，我将分别讨论 LCP 的三大主要功能，以及各类帧在其中的使用方式。（第 12 章将详细描述这些分组本身的帧格式。）

### LCP Link Configuration / LCP 链路配置

Link configuration is arguably LCP’s most important job in PPP. During the link establishment phase, the two physically connected devices exchange LCP frames that help them negotiate the conditions under which the link will operate. Figure 10-2 shows the entire procedure.

> 链路配置可以说是 LCP 在 PPP 中最重要的工作。在链路建立阶段，两个物理相连的设备会交换 LCP 帧，以协商链路的运行条件。图 10-2 展示了整个过程。

The process begins with the initiating device (Device A) creating a Configure-Request frame that contains a variable number of configuration options that it wants to see set up on the link. This is basically Device A’s “wish list” for how it wants the link created.

> 该过程始于发起方设备（设备 A）创建一个 Configure-Request（配置请求）帧，其中包含数量可变的、它希望在链路上启用的配置选项。这基本上相当于设备 A 对链路建立方式的“愿望清单”。

![Figure 10-2: PPP LCP link configuration process / 图 10-2：PPP LCP 链路配置过程](images/fig_10_2.png)

Figure 10-2: PPP LCP link configuration process. The negotiation process undertaken to configure the link by LCP. This process begins when the PPP link enters the link establishment phase. After successful configuration, the connection transitions to the authentication phase.

> 图 10-2：PPP LCP 链路配置过程。LCP 为配置链路所进行的协商过程。该过程在 PPP 链路进入链路建立阶段时启动。配置成功后，连接将过渡到认证阶段。

RFC 1661, the main PPP document, defines a number of different configuration options that the initiator can specify in this request. Any one of these can be included and if so, filled in with the value corresponding to what Device A wants for that option. If absent, Device A isn’t requesting that option. The six options are as follows:

> PPP 主标准文档 RFC 1661 定义了多种不同的配置选项，发起方可在该请求中加以指定。这些选项均可按需包含；若包含，则填入设备 A 期望该选项采用的取值；若未包含，则表示设备 A 不请求该选项。这六个选项如下：

**Maximum Receive Unit (MRU)** Lets Device A specify the maximum size datagram it wants the link to be able to carry.

> **最大接收单元（MRU）**：允许设备 A 指定它希望链路能够承载的数据报最大尺寸。

**Authentication Protocol** Device A can indicate the type of authentication protocol it wishes to use (if any).

> **认证协议（Authentication Protocol）**：设备 A 可以指明它希望使用的认证协议类型（如果需要认证的话）。

**Quality Protocol** If Device A wants to enable quality monitoring on the link, what quality monitoring protocol to use (though there is only one currently defined: LQR).

> **质量协议（Quality Protocol）**：如果设备 A 希望在链路上启用质量监控，则指定要使用的质量监控协议（尽管目前仅定义了一种：LQR）。

**Magic Number** Used to detect looped-back links or other anomalies in the connection.

> **魔数（Magic Number）**：用于检测环回链路或连接中的其他异常情况。

**Protocol Field Compression** Allows Device A to specify that it wants to use “compressed” (8-bit) Protocol fields in PPP data frames instead of the normal 16-bit Protocol field. This provides a small (one byte) but free savings on each PPP frame. (Note that this has nothing to do with the compression feature offered by Compression Control Protocol, or CCP; see the PPP general frame format discussion in Chapter 12 for more on this feature.)

> **协议字段压缩（Protocol Field Compression）**：允许设备 A 指定在 PPP 数据帧中使用“压缩的”（8 位）协议字段，以替代常规的 16 位协议字段。这能为每个 PPP 帧带来虽小（1 字节）但零成本的开销节省。（请注意，这与压缩控制协议 CCP 所提供的数据压缩功能无关；有关此特性的更多信息，请参阅第 12 章中关于 PPP 通用帧格式的讨论。）

**Address and Control Field Compression (ACFC)** The same as Protocol Field Compression, but used to compress the Address and Control fields for small bandwidth savings. (See the PPP general frame format topic in Chapter 12 for more.)

> **地址和控制字段压缩（ACFC）**：与协议字段压缩类似，但用于压缩地址（Address）和控制（Control）字段，以略微节省带宽。（更多内容请参阅第 12 章中关于 PPP 通用帧格式的主题。）

Other options may also be added to this list by optional feature protocols. For example, Multilink PPP (Chapter 11) adds several options that must be negotiated during link setup.

> 可选功能协议也可以向此列表添加其他选项。例如，多链路 PPP（第 11 章）就增加了几个必须在链路建立期间协商的选项。

The other device (Device B) receives the Configure-Request and processes it. It then has the following three choices of how to respond:

> 另一台设备（设备 B）收到 Configure-Request 后会对其进行处理，随后有以下三种回应方式可供选择：

- If every option in it is acceptable, Device B sends back a Configure-Ack (acknowledge) frame. The negotiation is complete.

> - 如果其中的每一个选项都可以接受，设备 B 将回发一个 Configure-Ack（配置确认）帧，协商就此完成。

- If Device B recognizes all the options that Device A sent as valid and is capable of negotiating, but it doesn’t accept the values, Device B returns a Configure-Nak (negative acknowledge) frame. This message includes a copy of each configuration option that Device B found unacceptable.

> - 如果设备 B 能够识别设备 A 发送的所有选项，认为它们有效且可以进行协商，但不接受其中的某些取值，设备 B 将返回一个 Configure-Nak（配置否认）帧。该消息包含设备 B 认为不可接受的每个配置选项的副本。

- If any of the options that Device A sent were either unrecognized by Device B or represent ways of using the link that Device B considers not only unacceptable, but not even subject to negotiation, it returns a Configure-Reject containing each of the objectionable options.

> - 如果设备 A 发送的某些选项无法被设备 B 识别，或者所代表的链路使用方式在设备 B 看来不仅不可接受、而且根本没有协商余地，设备 B 将返回一个 Configure-Reject（配置拒绝）帧，其中包含每一个被拒绝的选项。

The difference between a Configure-Nak and a Configure-Reject is that the former is like Device B saying, “I don’t accept your terms, but I’ll discuss,” while the latter is Device B basically saying, “No way Jose!” For example, if Device A tries to request PAP as the authentication protocol, but Device B wants to use CHAP, it will send a Configure-Nak. If Device B doesn’t support authentication at all, it will send a Configure-Reject.

> Configure-Nak 与 Configure-Reject 的区别在于：前者就像设备 B 在说“我不接受你的条件，但我们可以商量”，而后者则基本上是设备 B 在说“绝对没门！”。例如，如果设备 A 试图请求使用 PAP 作为认证协议，但设备 B 想使用 CHAP，设备 B 就会发送 Configure-Nak；如果设备 B 根本不支持认证，它就会发送 Configure-Reject。

> **[Note / 注意]**
>
> Even after receiving a rejection, Device A can retry the negotiation with a new Configure-Request.
>
> 即使在收到拒绝（Configure-Reject）之后，设备 A 仍然可以发送新的 Configure-Request 重新尝试协商。

### LCP Link Maintenance / LCP 链路维护

Once the link has been negotiated, LCP passes control to the appropriate authentication and NCP protocols (as discussed below). Eventually the link setup will complete and go into the open state, at which point, LCP messages can then be used by either device to manage or debug the link, as follows:

> 一旦链路协商完成，LCP 就会将控制权移交给相应的认证协议和 NCP 协议（如下文所述）。最终链路建立完成并进入打开状态，此时任一设备都可以使用以下 LCP 消息来管理或调试链路：

**Code-Reject and Protocol-Reject** These frame types are used to provide feedback when one device receives an invalid frame due to either an unrecognized LCP code (LCP frame type) or a bad protocol identifier.

> **Code-Reject（代码拒绝）与 Protocol-Reject（协议拒绝）**：当一方设备因收到无法识别的 LCP 代码（即 LCP 帧类型）或无效的协议标识符而接收到非法帧时，使用这两类帧向对端提供反馈。

**Echo-Request, Echo-Reply, and Discard-Request** These frames can be used for testing the link.

> **Echo-Request（回显请求）、Echo-Reply（回显应答）与 Discard-Request（丢弃请求）**：这些帧可用于测试链路连通性与状态。

### LCP Link Termination / LCP 链路终止

When the link is ready to be shut down, LCP terminates it. The device initiating the shutdown (which may not be the one that initiated the link in the first place) sends a Terminate-Request message. The other device replies with a Terminate-Ack message. A termination request indicates that the device sending it needs to close the link. This is a request that cannot be denied.

> 当链路准备关闭时，由 LCP 负责将其终止。发起关闭的设备（不一定是最初发起建立链路的那一方）会发送一条 Terminate-Request（终止请求）消息，另一台设备则回复一条 Terminate-Ack（终止确认）消息。终止请求表明发送方设备需要关闭链路，这是一项无法被拒绝的请求。

### Other LCP Messages / 其他 LCP 消息

The standard RFC 1570, “PPP LCP Extensions,” also defines two new LCP message types. The Identification message is used to allow a device to identify itself to its peer on the link. The Time-Remaining message lets one device tell the other how much time remains in the current session.

> 标准文档 RFC 1570《PPP LCP 扩展》（PPP LCP Extensions）还定义了两种新的 LCP 消息类型：Identification（身份标识）消息用于允许设备向链路对端表明自身身份；Time-Remaining（剩余时间）消息则让一台设备可以告知对端当前会话还剩余多少时间。

Many of the other protocols used in PPP are modeled after LCP. They use the same basic techniques for establishing protocol connections, and send and receive a subset of LCP message types. They also exchange configuration options in a similar manner.

> PPP 中使用的许多其他协议都是以 LCP 为蓝本设计的。它们采用相同的基本技术来建立协议连接，收发 LCP 消息类型的一个子集，并以类似的方式交换配置选项。

## The Network Control Protocols (IPCP, IPXCP, NBFCP, and Others) / 网络控制协议（IPCP、IPXCP、NBFCP 及其他）

Although PPP was originally created to carry IP datagrams, its designers realized that it could easily carry data from many types of network layer protocols, and that, on some networks, it might even be advantageous to let it carry datagrams from different layer 3 protocols simultaneously.

> 尽管 PPP 最初是为承载 IP 数据报而设计的，但设计者们意识到，它可以轻松地承载多种网络层协议的数据，而且在某些网络中，让它同时承载不同第 3 层协议的数据报甚至可能大有裨益。

Allowing PPP to support multiple network layer protocols would require it to have knowledge of each one’s idiosyncrasies. If you used only LCP for link configuration, the device would need to know all the unique requirements of each layer 3 protocol. This would also require you to update LCP constantly as new layer 3 protocols were defined and as new parameters were defined for existing ones.

> 要让 PPP 支持多种网络层协议，就需要它了解每种协议的特有细节。如果仅使用 LCP 来进行链路配置，设备就必须掌握每一种第 3 层协议的所有独特需求；而且每当有新的第 3 层协议被定义，或者现有协议新增参数时，都必须不断更新 LCP。

To eliminate this potential issue, PPP takes a modular approach to link establishment. LCP performs the basic link setup, and after (optional) authentication, invokes an NCP that is specific to each layer 3 protocol that is to be carried over the link. The NCP negotiates any parameters that are unique to the particular network layer protocol, and more than one NCP can be run for each LCP link (see the discussion of PPP link setup and phases in Chapter 9).

> 为消除这一潜在问题，PPP 在链路建立上采用了模块化设计。LCP 负责执行基础链路建立，并在（可选的）身份认证完成后，针对要在链路上承载的每一种第 3 层协议，调用各自专属的 NCP。NCP 负责协商特定网络层协议独有的各类参数，且每条 LCP 链路上可以同时运行多个 NCP（参见第 9 章关于 PPP 链路建立与阶段的讨论）。

Each of the common network layer technologies has a PPP NCP defined for it in a separate RFC. The most common ones, “The PPP Internet Protocol Control Protocol (IPCP),” “The PPP Internetworking Packet Exchange Control Protocol (IPXCP),” and “The PPP NetBIOS Frames Control Protocol (NBFCP),” are NCPs for IP, IPX, and NBF (also called NetBEUI), respectively. A separate NCP is also defined for IP version 6, the “PPP IP Version 6 Control Protocol (IPv6CP).”

> 每种常见的网络层技术都在单独的 RFC 中定义了对应的 PPP NCP。其中最常见的是“PPP 互联网协议控制协议（IPCP）”、“PPP 网间数据包交换控制协议（IPXCP）”以及“PPP NetBIOS 帧控制协议（NBFCP）”，它们分别是用于 IP、IPX 和 NBF（亦称 NetBEUI）的 NCP。针对 IP 第 6 版，也单独定义了一个 NCP，即“PPP IPv6 控制协议（IPv6CP）”。

### Operation of NCPs / NCP 的运行机制

Each NCP operates very much like a light version of LCP, as you can see in Figure 10-3. (To see the similarities, you should compare Figure 10-3 to Figure 10-1, which shows the messaging for LCP.) Like LCP, each NCP performs functions for link setup, maintenance, and termination, except that it deals only with its particular type of NCP link and not the overall LCP link. Each NCP uses a subset of the following seven of the message types defined in LCP in very much the same way that LCP uses each message type of the same name, as shown for each of these three main link activities:

> 如图 10-3 所示，每个 NCP 的运行方式都非常像一个轻量版的 LCP。（要看清两者的相似之处，可以将图 10-3 与展示 LCP 消息交互的图 10-1 进行对比。）与 LCP 一样，每个 NCP 也执行链路建立、维护与终止功能，只不过它仅处理各自特定类型的 NCP 链路，而非整体的 LCP 链路。每个 NCP 都使用 LCP 中定义的以下七种消息类型的子集，且对各同名消息的使用方式与 LCP 极为相似，具体体现在以下三项主要链路活动中：

**Link Configuration** The process of setting up and negotiating the parameters of a particular NCP link (once an LCP link is established) is accomplished using Configure-Request, Configure-Ack, Configure-Nak, and Configure-Reject messages as discussed for LCP (except that these are particular to each NCP). The configuration options are the network layer protocol parameters being negotiated.

> **链路配置（Link Configuration）**：在 LCP 链路建立完成后，建立并协商特定 NCP 链路参数的过程通过 Configure-Request、Configure-Ack、Configure-Nak 和 Configure-Reject 消息完成，其方式与前文讨论的 LCP 相同（只是这些消息专属于各自的 NCP）。其中的配置选项即正在协商的网络层协议参数。

**Link Maintenance** Code-Reject messages can be sent to indicate invalid code values (NCP frame types).

> **链路维护（Link Maintenance）**：可以发送 Code-Reject（代码拒绝）消息来指示无效的代码值（即 NCP 帧类型）。

**Link Termination** An NCP link can be terminated using Terminate-Request and Terminate-Ack messages. But remember that NCP links are set up within an LCP link, and that there can be more than one NCP link open. Closing NCP links doesn’t terminate the LCP link. (NCP links do not need to be closed when an LCP link is terminated.)

> **链路终止（Link Termination）**：可以使用 Terminate-Request 和 Terminate-Ack 消息终止某条 NCP 链路。但请记住，NCP 链路是建立在 LCP 链路内部的，且可以同时打开多条 NCP 链路。关闭 NCP 链路并不会终止底层的 LCP 链路。（而当 LCP 链路终止时，也无需事先逐一关闭 NCP 链路。）

Figure 10-3 shows how the overall operation of the NCPs, such as IPCP, is very similar to that of LCP. Once LCP configuration (including authentication) is complete, IPCP Configure-Request and Configure-Ack messages are used to establish an IPCP link. IP data can then be sent over the link. If the IPCP connection is no longer needed, it may be terminated, after which the LCP link remains open for other types of data to be transmitted. It is not necessary, however, to explicitly terminate the IPCP link before terminating the LCP connection.

> 图 10-3 展示了 IPCP 等 NCP 的整体运行过程是如何与 LCP 高度相似的。一旦 LCP 配置（包括身份认证）完成，就使用 IPCP 的 Configure-Request 和 Configure-Ack 消息建立 IPCP 链路，随后即可在链路上发送 IP 数据。如果不再需要该 IPCP 连接，可以将其终止；终止后，LCP 链路仍保持打开状态，以便继续传输其他类型的数据。不过，在终止 LCP 连接之前，并不需要显式地先终止 IPCP 链路。

![Figure 10-3: PPP IP Control Protocol (IPCP) message exchanges / 图 10-3：PPP IP 控制协议（IPCP）消息交互](images/fig_10_3.png)

Figure 10-3: PPP IP Control Protocol (IPCP) message exchanges. The message exchanges, performed to configure and terminate IPCP, are quite similar to those used for LCP.

> 图 10-3：PPP IP 控制协议（IPCP）消息交互。用于配置和终止 IPCP 的消息交互与 LCP 所使用的交互极为相似。

> **[Key Concept / 核心概念]**
>
> Once the primary PPP link is established using LCP, each network layer protocol to be carried over the link requires the establishment of the appropriate NCP link. The most important of these is the PPP Internet Protocol Control Protocol (IPCP), which allows IP datagrams to be carried over PPP.
>
> 一旦使用 LCP 建立了主 PPP 链路，要在该链路上承载的每一种网络层协议都需要建立相应的 NCP 链路。其中最重要的是 PPP 互联网协议控制协议（IPCP），它使 IP 数据报能够在 PPP 链路上传输。

### The Internet Protocol Control Protocol (IPCP): An Example NCP / 互联网协议控制协议（IPCP）：NCP 示例

Let’s look at the NCP for IP: IPCP. When PPP is set up to carry IP datagrams, IPCP is invoked in the network layer protocol phase to set up an IP NCP link between the two devices. The setup is carried out using the four Configure- messages. For IP, two configuration options can be specified in an IPCP Configure-Request message:

> 下面我们来看看用于 IP 的 NCP——IPCP。当配置 PPP 以承载 IP 数据报时，会在网络层协议阶段调用 IPCP，在两台设备之间建立一条 IP NCP 链路。建立过程使用四种 Configure- 消息完成。对于 IP，可以在 IPCP Configure-Request 消息中指定两个配置选项：

**IP Compression Protocol** Allows devices to negotiate the use of Van Jacobson TCP/IP header compression, which shrinks the size of TCP and IP headers to save bandwidth. This is similar in concept to the Protocol-Field-Compression and ACFC options in LCP.

> **IP 压缩协议（IP Compression Protocol）**：允许设备协商使用范·雅各布森（Van Jacobson）TCP/IP 首部压缩技术，通过缩小 TCP 和 IP 首部的体积来节省带宽。这在概念上与 LCP 中的协议字段压缩和 ACFC 选项类似。

**IP Address** Allows the device sending the Configure-Request message either to specify an IP address it wants to use for routing IP over the PPP link or to request that the other device supply it with one. This is most commonly used for dial-up networking links.

> **IP 地址（IP Address）**：允许发送 Configure-Request 消息的设备指定一个自己希望在 PPP 链路上用于 IP 路由的 IP 地址，或者请求对端设备为其分配一个 IP 地址。该选项在拨号网络链路中最为常见。

Once configuration is complete, data can be sent for the layer 3 protocol corresponding to the NCP negotiated. This is indicated by using the appropriate value for the Protocol field in PPP data frames containing that layer 3 data.

> 配置完成后，即可发送与所协商 NCP 对应的第 3 层协议数据。这通过在承载该第 3 层数据的 PPP 数据帧中，将 Protocol（协议）字段设为相应的值来加以标识。

## PPP Authentication Protocols: PAP and CHAP / PPP 认证协议：PAP 与 CHAP

PPP was designed to provide layer 2 connectivity over a variety of serial links and other physical layer technologies, some of which introduce more security concerns than others. For example, suppose you connect two machines in your office with a serial cable and want to run PPP between them. When one of these initiates a PPP link with the other, you don’t really need to worry about who’s calling. On the other hand, consider an Internet service provider (ISP) using PPP for remote dial-in users. They generally want to allow only their customers to connect.

> PPP 旨在通过多种串行链路及其他物理层技术提供第 2 层连通性，其中某些技术会比其他技术带来更多的安全隐患。例如，假设你在办公室用一根串行电缆连接了两台机器，并希望在它们之间运行 PPP；当其中一台向另一台发起 PPP 链路时，你并不需要真正担心呼叫方是谁。但另一方面，考虑一家使用 PPP 为远程拨号用户提供接入的互联网服务提供商（ISP）：他们通常只希望允许自己的客户建立连接。

The PPP protocol suite allows for the use of an optional authentication protocol when devices negotiate the basic link setup. The PPP suite initially defined two such protocols: PAP and CHAP. Once an LCP link is set up between two devices, a series of authentication messages are sent using these protocols to verify the identity of the device initiating the link. Only if authentication is successful can the link configuration proceed.

> PPP 协议族允许设备在协商基础链路建立时选用一种认证协议。PPP 协议族最初定义了两种此类协议：PAP 和 CHAP。一旦两台设备之间建立起 LCP 链路，便会使用这些协议发送一系列认证消息，以验证链路发起方设备的身份。只有在认证成功后，链路配置才能继续进行。

### PAP / 密码认证协议（PAP）

PAP is a very straightforward authentication scheme, consisting of only two basic steps, as shown in Figure 10-4.

> PAP 是一种非常直截了当的认证方案，仅包含两个基本步骤，如图 10-4 所示。

**Authentication Request** The initiating device sends an Authenticate-Request message that contains a name and a password.

> **认证请求（Authentication Request）**：发起方设备发送一条包含用户名和密码的 Authenticate-Request（认证请求）消息。

**Authentication Reply** The responding device looks at the name and password and decides whether to accept the initiating device and continue setting up the link. If so, it sends back an Authenticate-Ack message. Otherwise, it sends an Authenticate-Nak message.

> **认证应答（Authentication Reply）**：响应方设备检查用户名和密码，决定是否接受发起方设备并继续建立链路。如果接受，则回发一条 Authenticate-Ack（认证确认）消息；否则，发送一条 Authenticate-Nak（认证否认）消息。

PAP is another example of something that is just too simple for its own good. Chief among its flaws is that it transmits the user name and password in clear text across the link. This is a big “no-no” because eavesdroppers can get the password. PAP also provides no protection against various security attacks. For example, an unauthorized user could try different passwords indefinitely until he discovered the correct one. PAP also puts control of the authentication squarely on the shoulders of the initiating device (usually a client machine), which is not considered desirable, because this is normally a server function that administrators prefer to manage.

> PAP 正是那种“简单过了头反而弄巧成拙”的典型例子。它最主要的缺陷是在链路上以明文形式传输用户名和密码。这是一个大忌，因为窃听者可以轻易截获密码。此外，PAP 对各类安全攻击也毫无防护能力——例如，未经授权的用户可以无限制地尝试不同密码，直到猜出正确密码为止。PAP 还将认证过程的控制权完全交给了发起方设备（通常是客户端机器），而这被认为并不理想，因为认证通常应是由管理员加以管控的服务器端职能。

![Figure 10-4: PAP authentication / 图 10-4：PAP 认证](images/fig_10_4.png)

Figure 10-4: PAP authentication. PAP uses a simple exchange of a request containing name and password information and a reply indicating whether or not authentication was successful.

> 图 10-4：PAP 认证。PAP 采用简单的交互方式：发送一条包含用户名和密码信息的请求，并返回一个指示认证是否成功的应答。

### CHAP / 质询握手认证协议（CHAP）

The most important difference between PAP and CHAP is that CHAP doesn’t transmit the password across the link. When using PAP, the initiator (calling client) sends the authenticator (generally the server that is deciding whether to grant authentication) a message saying essentially, “Here’s the password I know; see if it matches yours.” Each device uses the password to perform a cryptographic computation, and then checks to see if it gets the same result. If so, they know they have the same password.

> PAP 与 CHAP 之间最重要的区别在于，CHAP 不会在链路上传输密码。使用 PAP 时，发起方（呼叫客户端）向认证方（通常是决定是否授予认证的服务器）发送的消息本质上相当于在说：“这是我知道的密码，看看跟你的匹不匹配。”而在 CHAP 中，两端设备各自利用密码执行一次密码学运算，然后检查双方是否得出相同的结果；如果一致，它们就知道彼此拥有相同的密码。

In CHAP, a basic LCP link is first set up between the initiator and authenticator. The authenticator then takes charge of the authentication process, using a technique called a three-way handshake.

> 在 CHAP 中，发起方与认证方之间首先建立一条基础 LCP 链路。随后由认证方主导认证过程，所采用的技术称为三次握手（three-way handshake）。

> **[Note / 注意]**
>
> Three-way handshakes are a fairly common general authentication procedure. The same basic technique is used, for example, in shared key authentication on IEEE 802.11 wireless networking.
>
> 三次握手是一种相当常见的通用认证流程。例如，IEEE 802.11 无线网络中的共享密钥认证也采用了同样的基本技术。

The three-way handshake steps are as follows (see Figure 10-5):

> 三次握手的步骤如下（参见图 10-5）：

**Challenge** The authenticator generates a frame called a Challenge and sends it to the initiator. This frame contains a simple text message (sometimes called the challenge text). The message has no inherent special meaning, so it doesn’t matter if anyone intercepts it. The important thing is that after receipt of the Challenge, both devices have the same Challenge message.

> **质询（Challenge）**：认证方生成一个称为 Challenge（质询）的帧并发送给发起方。该帧包含一段简单的文本消息（有时称为质询文本）。这段消息本身没有特殊的固有含义，因此即使被人截获也无妨。关键在于收到 Challenge 之后，两台设备都拥有了相同的质询消息。

**Response** The initiator uses its password (or some other shared secret that the authenticators also know) to encrypt the challenge text. It then sends the encrypted challenge text as a Response back to the authenticator.

> **响应（Response）**：发起方使用自己的密码（或认证方同样知晓的其他共享密钥）对质询文本进行加密，然后将加密后的质询文本作为 Response（响应）回发给认证方。

**Success or Failure** The authenticator performs the same encryption on the challenge text that the initiator did. If the authenticator gets the same result that the initiator sent it in the Response, it knows that the initiator had the right password when it did its encryption, so the authenticator returns a Success message. Otherwise, it sends a Failure message.

> **成功或失败（Success or Failure）**：认证方对同一段质询文本执行与发起方相同的加密运算。如果认证方算出的结果与发起方在 Response 中发回的结果一致，它就能确认发起方在加密时使用的是正确的密码，于是返回一条 Success（成功）消息；否则，发送一条 Failure（失败）消息。

![Figure 10-5: PPP Challenge Handshake Authentication Protocol (CHAP) authentication / 图 10-5：PPP 质询握手认证协议（CHAP）认证](images/fig_10_5.png)

Figure 10-5: PPP Challenge Handshake Authentication Protocol (CHAP) authentication. CHAP uses a three-way handshake beginning with a Challenge from the authenticating device. This message is encrypted and returned to the authenticating device, which checks to see if the device trying to authenticate used the correct password (or other shared secret).

> 图 10-5：PPP 质询握手认证协议（CHAP）认证。CHAP 采用三次握手机制，由认证设备发送一条 Challenge（质询）消息开始。该消息经加密后返回给认证设备，由其核查试图通过认证的设备是否使用了正确的密码（或其他共享密钥）。

The beauty of this is that it verifies that the two devices have the same shared secret, but it doesn’t require them to send the secret over the link. The Response is calculated based on the password, but the content of the Response is encrypted, and thus it’s much harder to derive the password from. CHAP also provides protection against replay attacks, whereby an unauthorized user captures a message and tries to send it again later on. This is done by changing an identifier in each message and varying the challenge text. Also, in CHAP, the server controls the authentication process, not the client that is initiating the link.

> 这种机制的精妙之处在于，它既能验证两台设备拥有相同的共享密钥，又不需要它们在链路上发送该密钥。Response 是基于密码计算得出的，但其内容经过了加密处理，因此极难从中反推出密码。CHAP 还能防范重放攻击（replay attack，即未经授权的用户截获某条消息后试图在稍后重新发送）；这是通过在每条消息中更改标识符并不断变换质询文本来实现的。此外，在 CHAP 中，由服务器而非发起链路的客户端来控制整个认证过程。

> **[Key Concept / 核心概念]**
>
> PPP supports two authentication protocols: PAP and CHAP. PAP is a simple request-and-reply authentication protocol that is widely considered to be inadequate because it sends the user name and password in clear text and provides little protection against many security concerns. CHAP uses a three-way handshake procedure and is preferred over PAP in most implementations.
>
> PPP 支持两种认证协议：PAP 和 CHAP。PAP 是一种简单的请求-应答式认证协议，由于它以明文发送用户名和密码且对许多安全威胁几乎没有防护能力，普遍被认为不够安全。CHAP 采用三次握手流程，在大多数实现中都优先于 PAP 使用。

CHAP is not perfect, but it’s much better than PAP. In fact, the IETF made a rather strong statement in this regard when it revised the original RFC that described PAP and CHAP to include only CHAP in the new standard. Despite this, PAP is still used in some applications because it is simple. PAP can suffice in situations where security is not a big deal, but CHAP is a much better choice.

> CHAP 并非完美无缺，但远胜于 PAP。事实上，IETF 在修订最初描述 PAP 和 CHAP 的 RFC 时，在新标准中仅保留了 CHAP，以此表明了相当鲜明的立场。尽管如此，由于实现简单，PAP 在某些应用场景中仍在使用。在对安全性要求不高的场合，PAP 尚可胜任，但 CHAP 显然是好得多的选择。

> **[Note / 注意]**
>
> Incidentally, in addition to PAP and CHAP, it is possible to use proprietary authentication schemes. This requires that the appropriate configuration option values be programmed into LCP for placement in the Authentication Protocol configuration option.
>
> 顺便一提，除 PAP 和 CHAP 之外，还可以使用专有认证方案。这需要将相应的配置选项值编入 LCP，以便放入 Authentication Protocol（认证协议）配置选项中。

# Chapter 11: PPP Feature Protocols / 第 11 章 PPP 扩展特性协议

Point-to-Point Protocol (PPP) is the standard for data link layer connectivity over serial links because its core protocols provide a solid operational foundation, as you saw in Chapter 10. However, PPP’s popularity is based not just on its highly capable link establishment and management features, but it also has a number of very useful features that provide important security and performance benefits to network users.

> 正如你在第 10 章所看到的，点对点协议（PPP）之所以成为串行链路上数据链路层连接的标准，是因为其核心协议提供了坚实的运行基础。然而，PPP 广受欢迎不仅归功于其强大的链路建立与管理能力，还在于它拥有一系列非常实用的扩展特性，能为网络用户带来重要的安全性与性能优势。

In this chapter, I describe the protocols that implement several of the most common extra features in PPP. I begin with a discussion of PPP link quality monitoring. I describe the sets of protocols used to configure and implement data compression and data encryption. I then discuss the PPP Multilink Protocol (MP, MLPPP), which allows PPP to bundle multiple low-speed links into a single high-speed link. I also cover the Bandwidth Allocation Protocol (BAP) and Bandwidth Allocation Control Protocol (BACP), which are used to manage the operation of MLPPP.

> 在本章中，我将介绍用于实现 PPP 中几种最常见扩展特性的协议。首先讨论 PPP 链路质量监测；接着介绍用于配置和实现数据压缩与数据加密的两组协议；然后讨论 PPP 多链路协议（MP、MLPPP），它允许 PPP 将多条低速链路捆绑为一条高速链路；最后还会涵盖用于管理 MLPPP 运行的带宽分配协议（BAP）和带宽分配控制协议（BACP）。

## PPP Link Quality Monitoring and Reporting (LQM, LQR) / PPP 链路质量监测与报告（LQM、LQR）

PPP includes optional authentication in recognition of the varying security needs of the many different kinds of links over which PPP may operate. These links also differ greatly in terms of their quality. Just as you don’t need to worry about authentication much when two machines are linked with a short cable, you also can feel pretty confident that data sent between them is going to arrive intact. Now contrast that with a PPP session established over a long-distance telephone call. For that matter, how about PPP over a dial-up call using an analog cellular phone?

> PPP 包含可选的身份认证机制，是因为它可能运行在多种不同类型的链路上，而这些链路的安全需求各不相同。同样，这些链路在质量方面也存在巨大差异。正如两台机器通过一根短线缆直连时，你不必太担心身份认证问题一样，你也可以相当确信它们之间传输的数据能够完好无损地到达。现在将这种情况与通过长途电话建立的 PPP 会话做个对比——再进一步想想，通过模拟蜂窝电话拨号建立的 PPP 连接又会怎样呢？

PPP includes in its basic package a provision for detecting errors in sent frames, and higher-layer protocols like TCP also include methods of providing robustness on noisy lines. These techniques allow a link to tolerate problems, but provide little in the way of useful information about what the status of the link is. In some situations, devices may want to be able to keep track of how well the link is working, and perhaps take action on it. For example, a device experiencing too many errors on a dial-up connection might want to cut off and retry a new call. In some cases, a device might want to try an alternate method of attachment if the current physical link is not working well.

> PPP 在其基本功能包中提供了检测发送帧错误的能力，而像 TCP 这样的高层协议也包含在噪声线路上提供鲁棒性的方法。这些技术能让链路容忍故障，但几乎无法提供有关链路当前状态的有用信息。在某些场景下，设备可能希望能够持续跟踪链路的运行状况，并据此采取相应措施。例如，在拨号连接上遇到过多错误的设备可能会选择断开连接并重新拨号；在另一些情况下，如果当前物理链路工作不佳，设备可能会尝试改用备用的接入方式。

Recognizing this need, the PPP suite includes a feature that allows devices to analyze the quality of the link between them. This is called PPP Link Quality Monitoring or LQM. PPP is set up generically to allow any number of different monitoring functions to be used, but at present, there is only one, called Link Quality Reporting (LQR). LQR allows a device to request that its peer (the other device on the link) keep track of statistics about the link and send periodic reports about them.

> 鉴于这一需求，PPP 协议族加入了一项允许设备分析彼此间链路质量的特性，称为 PPP 链路质量监测（Link Quality Monitoring，LQM）。PPP 在架构上采用通用设计，允许使用任意多种不同的监测功能，但目前实际定义的只有一种，即链路质量报告（Link Quality Reporting，LQR）。LQR 允许设备请求其对等体（链路另一端的设备）持续统计链路相关数据，并定期发送统计报告。

### LQR Setup / LQR 建立

Before LQR can be used, it must be set up, which is done by LCP as part of the negotiation of basic link parameters in the Link Establishment phase (see Chapter 10). The device opening the link requests link monitoring by including the Quality Protocol configuration option in its Configure-Request frame. The configuration option also specifies a reporting period that indicates the longest period of time that the requesting device wants to go between receiving reports.

> 在使用 LQR 之前必须先完成建立过程，这一步由 LCP 在链路建立（Link Establishment）阶段协商基本链路参数时一并完成（参见第 10 章）。发起链路连接的设备通过在其 Configure-Request 帧中包含“质量协议（Quality Protocol）”配置选项来请求启用链路监测。该配置选项还会指定一个报告周期，表示请求设备所期望的接收两份报告之间的最长时间间隔。

Assuming that the negotiation is successful, LQR will be enabled. A number of counters are set up that keep track of various link statistics, and a timer is used to regulate the sending of quality reports over the link. Each time the timer expires, a link quality report is generated and sent in a PPP frame over the link using the special PPP Protocol field hexadecimal value 0xC025.

> 假设协商成功，LQR 就会被启用。系统会建立一组计数器用于跟踪各项链路统计信息，并使用一个计时器来控制通过链路发送质量报告的节奏。每当计时器到期时，设备就会生成一份链路质量报告，并将其封装在 PPP 协议（Protocol）字段为特殊十六进制值 `0xC025` 的 PPP 帧中通过链路发送出去。

Each counter holds information about a different statistic regarding the use of the link. Each counter is reset to zero when LQR is set up and then incremented each time a transmission is made or an event occurs that is relevant to the counter. The statistics tracked include the following:

> 每个计数器都保存着一项与链路使用情况相关的独立统计指标。在 LQR 建立时，所有计数器都会清零；此后每发生一次与该计数器相关的传输或事件，对应的计数器就会递增。所跟踪的统计项包括：

- The number of frames sent or received
- The number of octets (bytes) in all frames sent or received
- The number of errors that have occurred
- The number of frames that had to be discarded
- The number of link quality reports generated

> - 发送或接收的帧数
> - 所有发送或接收帧中的八位字节（字节）总数
> - 发生的错误次数
> - 不得不丢弃的帧数
> - 生成的链路质量报告数量

These counters are reset only at the start of the link, so they contain figures that are kept cumulatively over the life of the connection. The counters can be used in the absolute sense, meaning that the counter value itself is reported. Alternatively, they can be expressed as relative (or delta) values, which represent the change since the last report. This is done when a report is received, simply by subtracting the previous report’s numbers from the ones in the current report.

> 这些计数器仅在链路启动时重置一次，因此其中保存的是整个连接生命周期内的累计数值。计数器可以按绝对值方式使用，即直接上报计数器本身的当前值；也可以表示为相对值（或增量值，delta），反映自上一份报告以来的变化量。计算相对值非常简单：在收到新报告时，用当前报告中的数值减去上一份报告中的对应数值即可。

### Using Link Quality Reports / 使用链路质量报告

LQR specifies the quality reporting mechanism, but not specific standards for link quality, since these are so implementation-dependent. Based on the numbers in these reports, a device can decide for itself what conclusions to draw about link quality and what action to take, if any. Here are some possible behaviors:

> LQR 仅规定了质量报告的传输机制，并未制定具体的链路质量评判标准，因为这些标准高度依赖于具体实现。设备可以根据报告中的统计数值自行判断链路质量，并决定采取何种措施（或不采取措施）。以下是一些可能的行为：

- Some devices might decide to shut down a link if the absolute number of errors seen in any report reaches a certain threshold.
- Some might look at the trend in successive reporting periods and take action if they detect certain trends, such as an increase in the rate of discarded frames.
- Some devices might just log the information and take no action at all.

> - 某些设备可能会在某份报告中看到的绝对错误数达到特定阈值时，决定关闭该链路。
> - 某些设备可能会观察连续多个报告周期的变化趋势，一旦检测到特定趋势（例如丢帧率上升），便采取相应操作。
> - 某些设备可能仅仅记录这些日志信息，而不采取任何操作。

> **[Note / 注意]**
>
> LQR aggregates its statistics for all higher-layer protocols transmitted over a particular link. It doesn’t keep track of statistics for different higher-layer protocols separately, which makes sense, since the quality of the link shouldn’t vary from one higher-layer protocol to the next.
>
> LQR 会汇总在某条特定链路上所传输的所有高层协议的统计数据，而不会针对不同的高层协议分别统计。这很合理，因为链路本身的质量并不会因承载的高层协议不同而发生变化。

## PPP Compression Control Protocol (CCP) and Compression Algorithms / PPP 压缩控制协议（CCP）与压缩算法

PPP is primarily used to provide data link layer connectivity to physical serial links. One of the biggest problems with serial links compared to many other types of layer 1 connections is that they are relatively slow. Consider that while 10 Mbps regular Ethernet is considered sluggish by modern LAN standards, it is actually much faster than most serial lines used for WAN connectivity, which can be ten, one hundred, or even one thousand times slower.

> PPP 主要用于在物理串行链路上提供数据链路层连接。与其他许多类型的第 1 层连接相比，串行链路最大的问题之一是速度相对较慢。想想看，尽管 10 Mbps 的普通以太网按现代局域网（LAN）标准来看已经显得缓慢，但它实际上仍然比大多数用于广域网（WAN）连接的串行线路快得多——后者可能要慢上十倍、一百倍，甚至一千倍。

One way to improve performance over serial links is to compress the data sent over the line. Depending on the data transferred, this can double the performance compared to uncompressed transmissions, and can, in some cases, do even better than that. For this reason, many hardware devices include the ability to compress the data stream at the physical layer. The best example of this is probably the set of compression protocols used on analog modems.

> 提高串行链路性能的一种方法是对在线路上传输的数据进行压缩。根据所传输数据的类型不同，与未压缩传输相比，压缩可以将性能提升一倍，在某些情况下甚至可以达到更高的压缩比。正因如此，许多硬件设备都具备在物理层压缩数据流的能力，其中最典型的例子莫过于模拟调制解调器上使用的一系列压缩协议。

Some physical links don’t provide any compression capabilities, but could still benefit from it. To this end, an optional compression feature was created for PPP. It is implemented using the following two distinct protocol components:

> 然而，有些物理链路本身不提供任何压缩功能，但依然可以从数据压缩中获益。为此，人们为 PPP 设计了一项可选的压缩特性，它由以下两个独立的协议组件共同实现：

**PPP Compression Control Protocol (CCP):** This protocol is responsible for negotiating and managing the use of compression on a PPP link.

> **PPP 压缩控制协议（CCP）：** 该协议负责在 PPP 链路上协商并管理压缩功能的使用。

**PPP Compression Algorithms:** A set of compression algorithms that perform the actual compression and decompression of data. Several of these are defined in RFCs. In addition, it is possible for two devices to negotiate the use of a proprietary compression method if they want to use one that isn’t defined by a public standard.

> **PPP 压缩算法：** 一组实际执行数据压缩和解压缩操作的压缩算法。其中多种算法已在 RFC 中定义；此外，如果两台设备希望使用未被公开标准定义的压缩方式，也可以协商采用专有压缩方法。

> **[Key Concept / 核心概念]**
>
> PPP includes an optional compression feature that can improve performance over slow physical links. A variety of different compression algorithms are supported. To enable compression, both devices on a PPP link use the PPP Compression Control Protocol (CCP) to negotiate a compression algorithm to use. The compression algorithm is then used to compress and decompress PPP data frames.
>
> PPP 包含一项可选的压缩特性，可用于提升低速物理链路的性能，并支持多种不同的压缩算法。要启用压缩功能，PPP 链路两端的设备需要使用 PPP 压缩控制协议（CCP）协商所要采用的压缩算法，随后再由该算法对 PPP 数据帧进行压缩和解压缩。

### CCP Operation: Compression Setup / CCP 操作：建立压缩

When most people talk about compression in PPP, they mention CCP, which is considered “the” compression protocol for PPP. However, CCP is actually used only to configure and control the use of compression; in fact, the algorithms do the real work of compressing and decompressing. This separation of powers provides flexibility, because it allows each implementation to choose what type of compression it wants to use.

> 当大多数人谈论 PPP 中的压缩时，往往都会提到 CCP，把它视为 PPP 的“那个”压缩协议。然而，CCP 实际上仅用于配置和控制压缩功能的使用；真正承担压缩与解压缩工作的是具体的压缩算法。这种职责分离带来了很好的灵活性，使每种实现都可以自由选择希望使用的压缩类型。

CCP is analogous to the Network Control Protocols (NCPs) that negotiate parameters specific to a network layer protocol sent on the link. An NCP lets two devices decide how they will carry layer 3 traffic, such as how Internet Protocol Control Protocol (IPCP) lets the devices determine how to carry IP. CCP lets two devices decide how they will compress data, in the same basic way.

> CCP 类似于网络控制协议（NCP）——NCP 用于协商在链路上传输的某种特定网络层协议的参数。NCP 让两台设备决定如何承载第 3 层流量，例如互联网协议控制协议（IPCP）让设备决定如何承载 IP；而 CCP 以基本相同的方式，让两台设备决定如何压缩数据。

Similarly, just as each NCP is like a “light” version of LCP, CCP is like a light version of LCP. It is used to set up a compression connection called a CCP link within an LCP link between two devices. Once established, compressed frames can be sent between the two devices. CCP also provides messaging capabilities for managing and eventually terminating a CCP link. Again, this is very similar to how each network layer protocol sets up an NCP link within LCP. A CCP link is maintained independently of any NCP links.

> 同样，正如每个 NCP 都像是 LCP 的“轻量级”版本一样，CCP 也像是 LCP 的轻量级版本。它用于在两台设备之间的 LCP 链路内部建立一条称为 CCP 链路的压缩连接。一旦建立完成，两台设备之间就可以发送压缩帧。CCP 还提供了用于管理以及最终终止 CCP 链路的消息机制。这与每种网络层协议在 LCP 内建立 NCP 链路的方式非常相似。CCP 链路的维护独立于任何 NCP 链路。

CCP uses the same subset of seven LCP message types that the NCPs use, and it adds two additional ones. The use of these messages for each of the life stages of a CCP link is as follows (this should look familiar if you’ve read about how the NCPs and LCP work in Chapter 10):

> CCP 沿用了与 NCP 相同的 7 种 LCP 消息类型子集，并额外增加了 2 种消息类型。在 CCP 链路生命周期的各个阶段，这些消息的用途如下（如果你读过第 10 章关于 NCP 和 LCP 工作原理的介绍，这些内容会非常眼熟）：

**Link Configuration:** Like the NCPs, compression configuration is done once CCP reaches the network layer protocol phase. The process of setting up compression and negotiating parameters is accomplished using Configure-Request, Configure-Ack, Configure-Nak, and Configure-Reject messages, just as it is for LCP, except the configuration options are particular to CCP.

> **链路配置：** 与 NCP 一样，压缩配置是在进入网络层协议阶段后进行的。建立压缩与协商参数的过程使用 Configure-Request、Configure-Ack、Configure-Nak 和 Configure-Reject 消息完成，与 LCP 的做法完全相同，只是其中的配置选项专属于 CCP。

**Link Maintenance:** Code-Reject messages can be sent to indicate invalid code values in CCP frames. The two new message types are Reset-Request and Reset-Ack, which are used to reset the compression (the CCP link) in the event of a detected failure in decompression.

> **链路维护：** 可以发送 Code-Reject 消息来指示 CCP 帧中存在无效的代码（Code）值。新增的两种消息类型是 Reset-Request 和 Reset-Ack，用于在检测到解压缩失败时重置压缩状态（即重置 CCP 链路）。

**Link Termination:** A CCP link can be terminated using Terminate-Request and Terminate-Ack. Again, remember that, like the NCP links, the CCP link is set up within an LCP link, and closing it doesn’t terminate the LCP link, which controls PPP overall.

> **链路终止：** 可以使用 Terminate-Request 和 Terminate-Ack 消息终止 CCP 链路。再次记住，与 NCP 链路一样，CCP 链路是建立在 LCP 链路内部的，因此关闭 CCP 链路并不会终止控制整个 PPP 会话的 LCP 链路。

### CCP Configuration Options and Compression Algorithms / CCP 配置选项与压缩算法

CCP configuration options are used only to negotiate the type of compression to be used by the two devices, and to acquire the specifics of how that algorithm is to be employed. The device initiating the negotiation sends a Configure-Request with one option for each of the compression algorithms it supports. The other device compares this list of options to the algorithms it understands. It also checks for any specific details relevant to the option to see if it agrees on how that algorithm should be used. It then sends back the appropriate reply (Ack, Nak, or Reject), and a negotiation ensues until the two devices come up with a common algorithm that both understand. If so, compression is turned on; otherwise, it is not enabled.

> CCP 配置选项仅用于协商两台设备将采用的压缩类型，以及获取该算法具体使用方式的细节参数。发起协商的设备会发送一条 Configure-Request 消息，为其支持的每一种压缩算法附带一个配置选项。另一端设备将这份选项列表与自身支持的算法进行比对，并检查与该选项相关的具体细节，以确认是否同意按此方式使用该算法。随后它返回相应的应答（Ack、Nak 或 Reject），双方由此展开协商，直至达成一致、选定一种彼此都支持的公共算法。如果协商成功，就开启压缩；否则不启用压缩。

The CCP configuration options begin with a Type value that indicates the compression algorithm. When the Type value is 0, this indicates that the option contains information about a special, proprietary compression algorithm that isn’t covered by any RFC standards. This information can be used if both devices understand it. Values from 1 to 254 indicate compression algorithms that have been defined for use with CCP. Table 11-1 shows the most common values of the Type field, including the compression algorithm each corresponds to and the number of the RFC that defines it.

> CCP 配置选项以一个类型（Type）值开头，用于指明压缩算法。当 Type 值为 0 时，表示该选项包含的是未被任何 RFC 标准涵盖的特殊专有压缩算法信息，只要两端设备都能理解即可使用。1 到 254 之间的值则表示已定义为可与 CCP 配合使用的标准压缩算法。表 11-1 列出了最常见的 Type 字段取值，包括每个取值对应的压缩算法及其定义的 RFC 编号。

![Table 11-1: PPP Compression Control Protocol (CCP) Compression Algorithms](images/table_11_1.png)

### Compression Algorithm Operation: Compressing and Decompressing Data / 压缩算法操作：数据压缩与解压缩

Once an algorithm has been successfully negotiated, the compression algorithm is used to compress data before transmission and to decompress it once received. To compress, the transmitting device takes the data that would normally be put in the Information field of an uncompressed PPP frame and runs it through the compression algorithm. To indicate that a frame has been compressed, the special value 0x00FD (hexadecimal) is placed in the PPP Protocol field. When compression is used with multiple links and the links are compressed independently, a different value is used: 0x00FB.

> 一旦某种算法协商成功，该压缩算法就会在数据发送前对其进行压缩，并在接收后对其进行解压缩。压缩时，发送设备会取出原本应放入未压缩 PPP 帧信息（Information）字段中的数据，将其送入压缩算法进行处理。为了标明该帧经过了压缩，PPP 协议（Protocol）字段中会填入特殊值 `0x00FD`（十六进制）。当在多条链路上使用压缩且各链路独立进行压缩时，则会使用另一个不同的值：`0x00FB`。

You’ll recall that in a regular uncompressed frame, the Protocol field indicates which layer 3 protocol the data comes from. Since you still need to know this, the original Protocol value is actually prepended to the data before compression. When the data is decompressed, this value is used to restore the original Protocol field, so the receiving device knows to which higher layer the data belongs.

> 你应当记得，在普通的未压缩帧中，Protocol 字段指明了数据来自哪一种第 3 层协议。由于解压缩后仍然需要知道这一信息，因此原始的 Protocol 值实际上会在压缩之前被前置拼接到数据开头。待数据解压缩后，接收设备便用该值还原原始的 Protocol 字段，从而知道数据属于哪一个高层协议。

For example, if you use IPCP to encapsulate IP data in PPP, the uncompressed frame would have a value of 0x8021 in the Protocol field. This value (0x8021) would be placed at the start of the data to be compressed. The compressed data would be put in a PPP frame with a Protocol value of 0x00FD. The receiving device would see the value 0x00FD in the Protocol field, recognize the frame as compressed, decompress it, and restore the original frame with 0x8021 as the Protocol value. The discussion of the PPP general frame format in Chapter 12 covers this in more detail.

> 例如，如果使用 IPCP 在 PPP 中封装 IP 数据，未压缩帧的 Protocol 字段值为 `0x8021`（注：原文此处以 `0x8021` 为例说明封装与还原过程）。该值（`0x8021`）会被放在待压缩数据的开头，压缩后的数据则封装进一个 Protocol 值为 `0x00FD` 的 PPP 帧中。接收设备在 Protocol 字段中看到 `0x00FD` 后，即可识别出这是一个压缩帧，将其解压缩，并还原出 Protocol 值为 `0x8021` 的原始帧。第 12 章对 PPP 通用帧格式的讨论会对此展开更详细的介绍。

In theory, a compression algorithm can put more than one PPP data frame into a compressed PPP data frame. Despite this, many, if not most, of the algorithms maintain a one-to-one correspondence, putting each PPP data frame into one compressed frame. Note that LCP frames are not compressed, nor are the control frames used for other protocols. For example, a data frame carrying IP traffic would be compressed, but a control frame for IPCP (the NCP for IP) would not be.

> 从理论上讲，压缩算法可以将多个 PPP 数据帧放进同一个压缩后的 PPP 数据帧中。不过尽管如此，许多（甚至绝大多数）算法都保持一对一的对应关系，即将每一个 PPP 数据帧分别封装为一个压缩帧。请注意，LCP 帧不会被压缩，其他协议的控制帧同样不会被压缩。例如，承载 IP 流量的数据帧会被压缩，但 IPCP（即 IP 的 NCP）的控制帧则不会被压缩。

Compression can be combined with encryption. In this case, compression is done before encryption.

> 压缩可以与加密结合使用。在这种情况下，压缩会在加密之前执行。

> **[Note / 注意]**
>
> The compression performed by CCP has nothing to do with the header compression options that can be negotiated as part of LCP. That type of compression doesn’t involve compressing a data stream using a compression algorithm, but rather a simple way of saving space in headers when both ends of a link agree to do so.
>
> CCP 所执行的压缩与可在 LCP 中协商的头部压缩（header compression）选项毫无关系。后一种压缩并不涉及使用压缩算法来压缩数据流，而只是在链路两端达成一致时，通过一种简单方式节省帧头空间。

## PPP Encryption Control Protocol (ECP) and Encryption Algorithms / PPP 加密控制协议（ECP）与加密算法

The PPP authentication protocols Password Authentication Protocol (PAP) and Challenge Handshake Authentication Protocol (CHAP) can be used to ensure that only authorized devices can establish a PPP connection. Once that is done, PPP normally provides no other security to the data being transmitted. In particular, all data is normally sent in the clear (unencrypted), thereby making it easy for someone who intercepts it to read.

> PPP 的身份认证协议——密码认证协议（PAP）和质询握手认证协议（CHAP）——可以用来确保只有经过授权的设备才能建立 PPP 连接。但一旦认证完成，PPP 通常不再为所传输的数据提供其他安全保护。具体而言，所有数据默认都以明文（未加密）形式发送，这使得任何截获数据的人都能轻而易举地读取其内容。

For important data that must be kept secure, encryption prior to transmission is a good idea. This can be done at higher layers using something like IPsec, but PPP also provides an optional feature that allows data to be encrypted and decrypted at the data link layer itself using two protocol components:

> 对于必须保密的重要数据，在传输前进行加密是一个好主意。这可以在高层通过类似 IPsec 的机制实现，但 PPP 自身也提供了一项可选特性，允许直接在数据链路层对数据进行加密和解密，该特性由以下两个协议组件实现：

**PPP Encryption Control Protocol (ECP):** This protocol is responsible for negotiating and managing the use of encryption on a PPP link.

> **PPP 加密控制协议（ECP）：** 该协议负责在 PPP 链路上协商并管理加密功能的使用。

**PPP Encryption Algorithms:** A family of encryption algorithms that perform the actual encryption and decryption of data. Several of these are defined in RFCs, and two devices can also negotiate a proprietary encryption method if they want to use one that isn’t defined by a public standard.

> **PPP 加密算法：** 一系列实际执行数据加密和解密操作的加密算法。其中多种算法已在 RFC 中定义；此外，如果两台设备希望使用未被公开标准定义的加密方式，也可以协商采用专有加密方法。

> **[Key Concept / 核心概念]**
>
> PPP includes an optional encryption feature that provides privacy for data transported over PPP. A number of encryption algorithms are supported. To enable encryption, both devices on a PPP link use the PPP Encryption Control Protocol (ECP) to negotiate which algorithm to use. The selected algorithm is then used to encrypt and decrypt PPP data frames.
>
> PPP 包含一项可选的加密特性，用于为通过 PPP 传输的数据提供隐私保护，并支持多种加密算法。要启用加密功能，PPP 链路两端的设备需要使用 PPP 加密控制协议（ECP）协商所要采用的算法，随后再由选定的算法对 PPP 数据帧进行加密和解密。

### ECP Operation: Encryption Setup / ECP 操作：建立加密

ECP is usually the only part mentioned when encryption in PPP is discussed, but it is actually used only to configure and control the use of encryption; the algorithms do the real work. This technique allows each implementation to choose which type of encryption it wishes to use.

> 讨论 PPP 中的加密时，人们通常只会提到 ECP，但实际上 ECP 仅用于配置和控制加密功能的使用，真正干活的是具体的加密算法。这种设计使每种实现都可以自由选择希望使用的加密类型。

The original ECP defined only a single encryption method, and a couple of others have since been added. Like CCP, ECP is analogous to the NCPs that negotiate parameters specific to a network layer protocol sent on the link, but it deals with how devices encrypt data, rather than how they transport layer 3 traffic. This also means that like the NCPs, ECP is a light version of LCP and works in the same basic way. Once an ECP link is negotiated, devices can send encrypted frames between each other. When no longer needed, the ECP link can be terminated.

> 最初的 ECP 仅定义了一种加密方法，后来又陆续增加了几种。与 CCP 一样，ECP 也类似于为链路上特定网络层协议协商参数的 NCP，只不过它处理的是设备如何加密数据，而不是如何传输第 3 层流量。这也意味着，与 NCP 一样，ECP 是 LCP 的轻量级版本，其基本工作方式完全相同。一旦协商建立起 ECP 链路，设备之间就可以相互发送加密帧；当不再需要时，也可以终止该 ECP 链路。

ECP uses the same subset of seven LCP message types that the NCPs use, and it adds two more. The use of these messages for each of the life stages of an ECP link is as follows:

> ECP 沿用了与 NCP 相同的 7 种 LCP 消息类型子集，并额外增加了 2 种消息类型。在 ECP 链路生命周期的各个阶段，这些消息的用途如下：

**Link Configuration:** Like the NCPs (and also like CCP, of course), encryption configuration is done once ECP reaches the network layer protocol phase. The process of setting up encryption and negotiating parameters is accomplished using Configure-Request, Configure-Ack, Configure-Nak, and Configure-Reject messages, as I explained in the description of LCP in Chapter 10, except the configuration options are particular to ECP.

> **链路配置：** 与 NCP（当然也与 CCP）一样，加密配置是在进入网络层协议阶段后完成的。正如我在第 10 章介绍 LCP 时所说明的，建立加密和协商参数的过程通过 Configure-Request、Configure-Ack、Configure-Nak 和 Configure-Reject 消息完成，只是其中的配置选项专属于 ECP。

**Link Maintenance:** Code-Reject messages can be sent to indicate invalid code values in ECP frames. The two new message types are Reset-Request and Reset-Ack, which are used to reset the encryption (the ECP link) in the event of a detected failure in decryption.

> **链路维护：** 可以发送 Code-Reject 消息来指示 ECP 帧中存在无效的代码（Code）值。新增的两种消息类型是 Reset-Request 和 Reset-Ack，用于在检测到解密失败时重置加密状态（即重置 ECP 链路）。

**Link Termination:** An ECP link can be terminated using Terminate-Request and Terminate-Ack. Again, remember that like the NCP links, the ECP link is set up within an LCP link, so closing it doesn’t terminate the LCP link.

> **链路终止：** 可以使用 Terminate-Request 和 Terminate-Ack 消息终止 ECP 链路。再次记住，与 NCP 链路一样，ECP 链路是建立在 LCP 链路内部的，因此关闭 ECP 链路并不会终止 LCP 链路。

### ECP Configuration Options and Encryption Algorithms / ECP 配置选项与加密算法

ECP configuration options are used solely to negotiate the type of encryption algorithm that will be used by the two devices and the specifics of how that algorithm will be employed. The device initiating the negotiation sends a Configure-Request with one option for each of the encryption algorithms it supports. The other device compares this list of options to the algorithms it understands. It also checks for any details relevant to the option to see if it agrees on how that algorithm should be used. It then sends back the appropriate reply (Ack, Nak, or Reject), and a negotiation ensues until the two devices come up with a common algorithm that they both understand. If so, encryption is enabled; otherwise, it is turned off.

> ECP 配置选项仅用于协商两台设备将采用的加密算法类型，以及该算法具体使用方式的细节参数。发起协商的设备会发送一条 Configure-Request 消息，为其支持的每一种加密算法附带一个配置选项。另一端设备将这份选项列表与自身支持的算法进行比对，并检查与该选项相关的具体细节，以确认是否同意按此方式使用该算法。随后它返回相应的应答（Ack、Nak 或 Reject），双方由此展开协商，直至达成一致、选定一种彼此都支持的公共算法。如果协商成功，就启用加密；否则关闭加密。

The ECP configuration options begin with a Type value that indicates the encryption algorithm. When the Type value is 0, this indicates that the option contains information about a special, proprietary encryption method that isn’t covered by any RFC standards, which can be used if both devices understand it. Values in the range from 1 to 254 indicate encryption algorithms that have been defined for use with ECP; at present, only two are defined. Table 11-2 shows the values of the Type field, including the encryption algorithm each corresponds to and the number of the RFC that defines it.

> ECP 配置选项以一个类型（Type）值开头，用于指明加密算法。当 Type 值为 0 时，表示该选项包含的是未被任何 RFC 标准涵盖的特殊专有加密方法信息，只要两端设备都能理解即可使用。1 到 254 之间的值表示已定义为可与 ECP 配合使用的标准加密算法；目前仅定义了两种。表 11-2 列出了 Type 字段的取值，包括每个取值对应的加密算法及其定义的 RFC 编号。

![Table 11-2: PPP Encryption Control Protocol (ECP) Encryption Algorithms](images/table_11_2.png)

> **[Note / 注意]**
>
> Type value 1 was for the original DES algorithm, which was defined in RFC 1969. It was superseded by DES version 2 in RFC 2419.
>
> Type 值 1 原本用于 RFC 1969 定义的初版 DES 算法，后来已被 RFC 2419 中的 DES 第 2 版取代。

### Encryption Algorithm Operation: Encrypting and Decrypting Data / 加密算法操作：数据加密与解密

Once an encryption algorithm has been successfully negotiated, it is used to encrypt data before transmission and to decrypt data that has been received. To encrypt, the transmitting device takes the data that would normally be put in the Information field of an unencrypted PPP frame and runs it through the encryption algorithm. To indicate that a frame has been encrypted, the special value 0x0053 (hexadecimal) is placed in the PPP Protocol field. When encryption is used with multiple links and the links are encrypted independently, a different value is used: 0x0055.

> 一旦某种加密算法协商成功，它就会在数据发送前对其进行加密，并在接收到数据后对其进行解密。加密时，发送设备会取出原本应放入未加密 PPP 帧信息（Information）字段中的数据，将其送入加密算法进行处理。为了标明该帧经过了加密，PPP 协议（Protocol）字段中会填入特殊值 `0x0053`（十六进制）。当在多条链路上使用加密且各链路独立进行加密时，则会使用另一个不同的值：`0x0055`。

You’ll recall that in a regular unencrypted frame, the Protocol field indicates which layer 3 protocol the data comes from. Since you still need to know this, the original Protocol value is actually prepended to the data before encryption. When the data is decrypted, this value is used to restore the original Protocol field, so the receiving device knows which higher layer the data belongs to.

> 你应当记得，在普通的未加密帧中，Protocol 字段指明了数据来自哪一种第 3 层协议。由于解密后仍然需要知道这一信息，因此原始的 Protocol 值实际上会在加密之前被前置拼接到数据开头。待数据解密后，接收设备便用该值还原原始的 Protocol 字段，从而知道数据属于哪一个高层协议。

For example, if you use IPCP to encapsulate IP data in PPP, the unencrypted frame would have a value of 0x8021 (hex) in the Protocol field. This value (0x8021) would be placed at the start of the data to be encrypted. The encrypted data would be put in a PPP frame with a Protocol value of 0x0053. The receiving device would see the value 0x0053 in the Protocol field, recognize the frame as encrypted, decrypt it, and restore the original frame with 0x8021 as the Protocol value. The discussion of the PPP general frame format in Chapter 12 covers this more completely.

> 例如，如果使用 IPCP 在 PPP 中封装 IP 数据，未加密帧的 Protocol 字段值为 `0x8021`（十六进制）。该值（`0x8021`）会被放在待加密数据的开头，加密后的数据则封装进一个 Protocol 值为 `0x0053` 的 PPP 帧中。接收设备在 Protocol 字段中看到 `0x0053` 后，即可识别出这是一个加密帧，将其解密，并还原出 Protocol 值为 `0x8021` 的原始帧。第 12 章对 PPP 通用帧格式的讨论会对此作更完整的说明。

Each encrypted PPP data frame carries exactly one PPP data frame. Note that, unlike what you saw in compression, LCP frames and the control frames used for other protocols can be encrypted. Compression can be combined with encryption; in this case, compression is done before encryption.

> 每一个加密的 PPP 数据帧都恰好承载一个 PPP 数据帧。请注意，与压缩不同，LCP 帧以及其他协议的控制帧也可以被加密。压缩可以与加密结合使用；在这种情况下，压缩会在加密之前执行。

## PPP Multilink Protocol (MP, MLP, MLPPP) / PPP 多链路协议（MP、MLP、MLPPP）

Most of the time, there is only a single physical layer link between two devices. However, there are some situations for which there may actually be two layer 1 connections between the same pair of devices. This may seem strange. Why would there be more than one link between any pair of machines?

> 大多数时候，两台设备之间只有一条物理层链路。但在某些情况下，同一对设备之间实际上可能存在两条第 1 层连接。这听起来或许有些奇怪：为什么两台机器之间会有不止一条链路呢？

There are a number of situations in which this can occur. A common one is when two links are intentionally placed between a pair of devices. This is often done to increase performance by widening the pipe between two devices, without going to a newer, more expensive technology. For example, if two machines are connected to each other using a regular analog modem that’s too slow, a relatively simple solution is to use two analog modem pairs connecting the machines to double bandwidth.

> 出现这种情况的原因有多种。最常见的一种是有意在两台设备之间部署两条链路，这通常是为了在不升级到更新、更昂贵技术的前提下，通过加宽两台设备之间的“管道”来提升性能。例如，如果两台机器通过一对普通的模拟调制解调器互连但速度太慢，一个相对简单的办法就是使用两对模拟调制解调器连接这两台机器，从而使带宽翻倍。

A slightly different situation occurs when multiplexing creates the equivalent of several physical layer channels between two devices, even if they have only one hardware link between them. Consider ISDN, for example. The most common form of ISDN service (ISDN basic rate interface or BRI) creates two 64,000 bps B channels between a pair of devices. These B channels are time division multiplexed and carried along with a D channel on a single pair of copper wire, but to the devices, they appear as if there were two physical layer links between devices, each of which carries 64 Kbps of data. And the ISDN primary rate interface (PRI) actually creates 23 or more channels, all between the same pair of hardware devices.

> 另一种略有不同的情况是，即便两台设备之间只有一条硬件链路，多路复用技术也能在它们之间创造出相当于多条物理层信道的效果。以 ISDN 为例，最常见的 ISDN 服务形式（ISDN 基本速率接口，即 BRI）会在一对设备之间建立两条 64,000 bps 的 B 信道。这两条 B 信道通过时分复用与一条 D 信道共同承载在一对铜线上，但在设备看来，它们就如同两台设备之间存在两条各自承载 64 Kbps 数据的物理层链路。而 ISDN 基群速率接口（PRI）实际上可以在同一对硬件设备之间建立 23 条甚至更多的信道。

In a situation where you have multiple links, you could just establish PPP over each connection independently. However, this is far from an ideal solution, because you would then have to manually distribute the traffic over the two (or more) channels or links that connect them. If you wanted to connect to the Internet, you would need to make separate connections and then choose which one to use for each action. That isn’t exactly a recipe for fun, and what’s worse is that you could never use all the bandwidth for a single purpose, such as downloading the latest 100 MB Microsoft security patch.

> 在拥有多条链路的情况下，你当然可以在每条连接上独立建立 PPP 会话。然而这远非理想方案，因为你必须手动将流量分配到这两条（或更多条）信道或链路上。如果你想接入互联网，就需要分别建立多个连接，并为每次操作手动选择使用哪一条连接。这不仅麻烦透顶，更糟糕的是，你永远无法将全部带宽集中用于单一任务——比如高速下载最新的 100 MB 微软安全补丁。

What you really want is a solution that will let you combine multiple links and use them as if they were one high-performance link. Some hardware devices actually allow this to be done at the hardware level itself. In ISDN, this technology is sometimes called bonding when done at layer 1. For those hardware units that don’t provide this capability, PPP makes it available in the form of the PPP Multilink Protocol (MP). This protocol was originally described in RFC 1717 and was updated in RFC 1990.

> 你真正需要的是一种能够将多条链路合并在一起、像使用单一高性能链路那样使用它们的方案。有些硬件设备确实支持在硬件层面直接实现这一点；在 ISDN 中，当这种合并在第 1 层完成时，有时被称为绑定（bonding）。对于不具备这种能力的硬件设备，PPP 通过 PPP 多链路协议（MP）提供了相应功能。该协议最初在 RFC 1717 中定义，后来在 RFC 1990 中进行了更新。

> **[Note / 注意]**
>
> The PPP Multilink Protocol is properly abbreviated MP, but it is common to see any of a multitude of other abbreviations used for it. Many of these are actually derived from changing the order of the words in the name into Multilink PPP, so you will frequently see this called ML PPP, MLPPP, MPPP, MLP, and so forth. These are technically incorrect, but widely used, especially MLPPP. I use the correct abbreviation in this book.
>
> PPP 多链路协议的标准缩写是 MP，但人们经常会看到许多其他不同的缩写形式。其中很多实际上源于把协议名称的词序调换成了“Multilink PPP”，因此你常会见到 ML PPP、MLPPP、MPPP、MLP 等叫法。这些缩写从严格技术角度看并不规范，但流传甚广，尤其是 MLPPP。本书将采用正确的缩写 MP。

### PPP Multilink Protocol Architecture / PPP 多链路协议架构

MP is an optional feature of PPP, so it must be designed to integrate seamlessly into regular PPP operation. To accomplish this, MP is implemented as a new architectural sublayer within PPP. In essence, an MP sublayer is inserted between the regular PPP mechanism and any network layer protocols using PPP, as shown in Figure 11-1. This allows MP to take all network layer data to be sent over the PPP link and spread it over multiple physical connections, without causing either the normal PPP mechanisms or the network layer protocol interfaces to PPP to break.

> MP 是 PPP 的一项可选特性，因此必须设计得能够无缝融入常规 PPP 的运行之中。为此，MP 被实现为 PPP 内部的一个全新架构子层。本质上，就是将 MP 子层插入常规 PPP 机制与使用 PPP 的各网络层协议之间，如图 11-1 所示。这样一来，MP 就能接管所有待通过 PPP 链路发送的网络层数据，并将其分散到多条物理连接上传输，而不会破坏正常的 PPP 机制，也不会破坏网络层协议与 PPP 之间的接口。

The column on the left in Figure 11-1 shows the TCP/IP model architecture with corresponding OSI Reference Model layer numbers. The center column shows the normal PPP layer architecture. When MP is used, there are separate PPP implementations running over each of two or more physical links. MP sits, architecturally, between these links and any network layer protocols that will be transported over those links. (In this diagram, only IP is shown because it is most common, but MP can work with multiple network layer protocols, each of which are being sent over each physical link.)

> 图 11-1 左侧一列展示了 TCP/IP 模型架构及其对应的 OSI 参考模型层号；中间一列展示了常规的 PPP 分层架构。当使用 MP 时，两条或更多条物理链路上各自运行着独立的 PPP 实现，而 MP 在架构上位于这些链路与将通过这些链路传输的各网络层协议之间。（图中因为 IP 最常见而仅示出了 IP，但 MP 实际上可以配合多种网络层协议工作，每种协议的数据都可以经由各条物理链路传输。）

![Figure 11-1: Multilink PPP architecture / 图 11-1：多链路 PPP 架构](images/fig_11_1.png)

Figure 11-1: Multilink PPP architecture — When Multilink PPP is used to combine two or more physical links, it sits architecturally above the PPP layers that operate on each physical link.

> 图 11-1：多链路 PPP 架构——当使用多链路 PPP 将两条或更多物理链路合并时，它在架构上位于运行于每条物理链路之上的各 PPP 层上方。

> **[Key Concept / 核心概念]**
>
> The PPP Multilink Protocol (MP) allows PPP to bundle multiple physical links and use them like a single, high-capacity link. It must be enabled during link configuration. Once operational, it works by fragmenting whole PPP frames and sending the fragments over different physical links.
>
> PPP 多链路协议（MP）允许 PPP 将多条物理链路捆绑在一起，像单一高容量链路一样使用。它必须在链路配置阶段启用；一旦投入运行，它便通过将完整的 PPP 帧分片，并将各分片通过不同的物理链路发送来实现多链路传输。

### PPP Multilink Protocol Setup and Configuration / PPP 多链路协议建立与配置

To use MP, both devices must have it implemented as part of their PPP software and must negotiate its use. This is done by LCP as part of the negotiation of basic link parameters in the link establishment phase (just like LQR, as described earlier in this chapter). Three new configuration options are defined to be negotiated to enable MP:

> 要使用 MP，两端设备的 PPP 软件中都必须实现了该功能，并且必须协商启用它。这一过程由 LCP 在链路建立阶段协商基本链路参数时完成（与本章前面介绍的 LQR 相同）。为了启用 MP，协议定义了三个新的配置选项用于协商：

**Multilink Maximum Received Reconstructed Unit:** Provides the basic indication that the device starting the negotiation supports MP and wants to use it. The option contains a value specifying the maximum size of the PPP frame it supports. If the device receiving this option does not support MP, it must respond with a Configure-Reject LCP message.

> **多链路最大接收重组单元（Multilink Maximum Received Reconstructed Unit）：** 用于基本表明发起协商的设备支持 MP 并希望启用它。该选项包含一个数值，用于指定该设备所能支持的 PPP 帧最大长度。如果收到该选项的设备不支持 MP，则必须回复一条 Configure-Reject LCP 消息。

**Multilink Short Sequence Number Header Format:** Allows devices to negotiate the use of a shorter sequence number field for MP frames, for efficiency. (See the section on MP frames in Chapter 12 for a full discussion.)

> **多链路短序列号头部格式（Multilink Short Sequence Number Header Format）：** 允许设备协商在 MP 帧中使用更短的序列号字段以提高传输效率。（关于此项的完整讨论，请参阅第 12 章有关 MP 帧的小节。）

**Endpoint Discriminator:** Uniquely identifies the system. It is used to allow devices to determine which links go to which other devices.

> **端点鉴别符（Endpoint Discriminator）：** 用于唯一标识系统，使设备能够判断哪些链路连接到了哪些对端设备。

Before MP can be used, a successful negotiation of at least the Multilink Maximum Received Reconstructed Unit option must be performed on each of the links between the two devices. Once this is done and an LCP link exists for each of the physical links, a virtual bundle is made of the LCP links, and MP is enabled.

> 在使用 MP 之前，两台设备之间的每一条链路上都必须至少成功协商“多链路最大接收重组单元”选项。一旦协商完成且每条物理链路上都建立起了 LCP 链路，这些 LCP 链路就会组成一个虚拟捆绑（virtual bundle），MP 随之启用。

### PPP Multilink Protocol Operation / PPP 多链路协议操作

As mentioned previously, MP basically sits between the network layer and the regular PPP links and acts as a middleman. Here is what it does for each direction of communication:

> 如前所述，MP 基本上位于网络层与常规 PPP 链路之间，扮演中间人的角色。它在两个通信方向上分别执行以下操作：

**Transmission:** MP accepts datagrams received from any of the network layer protocols configured using appropriate NCPs. It first encapsulates them into a modified version of the regular PPP frame, and then takes that frame and decides how to transmit it over the multiple physical links. Typically, this is done by dividing the frame into fragments that are evenly spread out over the set of links. These are then encapsulated and sent over the physical links. However, you can also implement an alternative strategy as well, such as alternating full-sized frames between the links. Also, smaller frames typically aren’t fragmented, and neither are control frames such as the ones used for link configuration.

> **发送方向：** MP 接收来自任意已通过相应 NCP 配置好的网络层协议的数据报。它首先将这些数据报封装为常规 PPP 帧的修改版本，然后再决定如何通过多条物理链路发送该帧。通常的做法是将帧拆分为若干分片，并均匀分散到链路集合中的各条链路上，随后再进行封装并经由物理链路发送出去。不过，也可以采用其他替代策略，例如在各链路之间轮流发送完整的帧。此外，较小的帧通常不会分片，用于链路配置等用途的控制帧也不会分片。

**Reception:** MP takes the fragments received from all physical links and reassembles them into the original PPP frame. That frame is then processed like any PPP frame by looking at its Protocol field and passing it to the appropriate network layer protocol.

> **接收方向：** MP 收集来自所有物理链路的分片，并将它们重新组装成原始的 PPP 帧。随后该帧就会像普通 PPP 帧一样接受处理——检查其 Protocol 字段，并将其交给对应的网络层协议。

The fragments used in MP are similar in concept to IP fragments, but of course these are different protocols running at different layers. To PPP or MP, an IP fragment is just an IP datagram like any other.

> MP 中使用的分片在概念上与 IP 分片相似，但它们显然是运行在不同协议层的不同协议。对于 PPP 或 MP 而言，一个 IP 分片就和其他任何 IP 数据报一样，并无区别。

The fragmenting of data in MP introduces a number of complexities that the protocol must handle. For example, since fragments are being sent roughly concurrently, you need to identify them with a sequence number to facilitate reassembly. You also need some control information to identify the first and last fragments. A special frame format is used for MP fragments to carry this extra information. I describe this in Chapter 12, which also contains more information about how fragmenting is accomplished, as well as an illustration that demonstrates how it works.

> 在 MP 中对数据进行分片引入了许多必须由协议处理的复杂问题。例如，由于各个分片几乎是并发发送的，因此需要为它们分配序列号以便接收端重组；同时还需要一些控制信息来标识首分片和尾分片。为此，MP 分片采用了一种特殊的帧格式来携带这些额外信息。我将在第 12 章详细介绍这种帧格式，其中还包含关于分片如何实现的更多信息，以及演示其工作过程的示意图。

## PPP Bandwidth Allocation Protocol (BAP) and Bandwidth Allocation Control Protocol (BACP) / PPP 带宽分配协议（BAP）与带宽分配控制协议（BACP）

The PPP MP allows multiple links between a pair of devices, whether physical or in the form of virtual channels, to be combined into a fat pipe (high-capacity channel). This offers tremendous advantages to many PPP users, because it lets them make optimal use of all their bandwidth, especially for applications such as Internet connectivity. It’s no surprise, then, that MP has become one of the most popular features of PPP.

> PPP MP 允许将两台设备之间的多条链路（无论是物理链路还是虚拟信道形式）合并为一条“粗管道”（高容量信道）。这为许多 PPP 用户带来了巨大优势，使他们能够充分利用所有可用带宽，尤其适用于互联网接入等应用。因此，MP 成为 PPP 最受欢迎的特性之一也就不足为奇了。

The original standard defining MP basically assumed that multiple links would be combined into a single bundle. For example, if you had two modem links, they would both be connected and then combined, or two B channels in an ISDN link would be combined. After MP was set up, the bundle would be available for either device to use in its entirety.

> 定义 MP 的原始标准基本上假定多条链路会直接合并成一个单一捆绑。例如，如果你有两条调制解调器链路，就会先将两者都接通并合并；或者将一条 ISDN 链路中的两条 B 信道合并。一旦 MP 建立完成，两端设备就可以随时使用整个捆绑的全部带宽。

There’s one drawback to this system: The fat pipe is always enabled, and in many cases, it is expensive to have this set up all the time. It often costs more to connect two or more layer 1 links than a single one, and it’s not always needed. For example, some ISDN services charge per minute for calls on either of the B channels. In the case of modem dial-up, there are per-minute charges in some parts of the world. Even where regular phone calls are free, there is a cost in the form of tying up a phone line. Consider that in many applications, the amount of bandwidth needed varies over time.

> 这种机制有一个缺点：这条“粗管道”始终处于启用状态，而在许多情况下，长期保持这种连接相当昂贵。同时接通两条或更多条第 1 层链路的费用往往高于单条链路，而且并不总是需要这么高的带宽。例如，某些 ISDN 服务会对任意一条 B 信道上的通话按分钟计费；在世界上的部分地区，调制解调器拨号也会按分钟收费；即便普通电话免费，占用一条电话线本身也是一种成本。要知道，在许多应用场景中，所需的带宽量是随时间动态变化的。

It would be better if you could set up MP so that it could dynamically add links to the bundle when needed (such as when you decided to download some large files), and then automatically drop them when no longer required. This enhancement to the basic MP package was provided in the form of a pair of new protocols described in RFC 2125:

> 如果能够配置 MP，使其在需要时（例如当你准备下载大文件时）动态向捆绑中添加链路，并在不再需要时自动拆除多余链路，那就好得多了。针对基本 MP 功能的这一增强是通过 RFC 2125 中定义的一对新协议实现的：

**Bandwidth Allocation Protocol (BAP):** Describes a mechanism where either device communicating over an MP bundle of layer 1 links may request that a link be added to the bundle or removed from it.

> **带宽分配协议（BAP）：** 定义了一种机制，使通过第 1 层链路 MP 捆绑进行通信的任意一端设备都可以请求向捆绑中添加链路或从中移除链路。

**Bandwidth Allocation Control Protocol (BACP):** Allows devices to configure how they want to use BAP.

> **带宽分配控制协议（BACP）：** 允许设备配置它们希望如何使用 BAP。

> **[Key Concept / 核心概念]**
>
> BAP and BACP are used to provide dynamic control over how PPP MP functions.
>
> BAP 和 BACP 用于为 PPP MP 的运行提供动态控制能力。

### BACP Operation: Configuring the Use of BAP / BACP 操作：配置 BAP 的使用

Let’s start with BACP, since it is the protocol used for the initial setup of the feature. BACP is very similar conceptually to all those other PPP protocols with “Control” in their names, such as LCP, the NCP family, CCP, and ECP, but is actually even simpler. It is used only during link configuration to set up BAP. This is done using Configure-Request, Configure-Ack, Configure-Nak, and Configure-Reject messages, just as described in the LCP topic.

> 我们先从 BACP 讲起，因为它是用于初始建立该特性的协议。BACP 在概念上与其他所有名称中带有“Control（控制）”的 PPP 协议（如 LCP、NCP 家族、CCP 和 ECP）非常相似，但实际上还要更简单。它仅在链路配置阶段用于建立 BAP，同样采用 Configure-Request、Configure-Ack、Configure-Nak 和 Configure-Reject 消息完成，与 LCP 主题中介绍的方式一致。

The only configuration option that is negotiated in BACP is one called Favored-Peer, which is used to ensure that a problem does not occur if the two devices on the link try to send the same request at the same time. If both devices support BAP, then the BACP negotiation will succeed and BAP will be activated.

> BACP 中唯一需要协商的配置选项名为“优先对等体（Favored-Peer）”，用于防止链路两端设备同时发送相同请求时引发冲突。如果两端设备都支持 BAP，BACP 协商就会成功，BAP 随之激活。

### BAP Operation: Adding and Removing Links / BAP 操作：添加与移除链路

BAP defines a set of messages that can be sent between devices to add or drop links to and from the current PPP bundle. What’s particularly interesting about BAP is that it includes the tools necessary to have a device actually initiate different types of physical layer connections (such as dialing a modem for bundled analog links or enabling an extra ISDN channel) when more bandwidth is required. It then shuts them down when they’re no longer needed.

> BAP 定义了一组可在设备之间发送的消息，用于向当前 PPP 捆绑中添加链路或从中拆除链路。BAP 特别有意思的地方在于，它包含让设备在需要更多带宽时真正发起各类物理层连接（例如为捆绑模拟链路拨通调制解调器，或启用一条额外的 ISDN 信道）所需的工具，并在不再需要时将其关闭。

Here’s a brief description of the BAP message types:

> 以下是各 BAP 消息类型的简要说明：

**Call-Request and Call-Response:** When one device on the link wants to add a link to the bundle and initiate the new physical layer link itself, it sends a Call-Request frame to tell the other device, which replies with a Call-Response.

> **Call-Request 与 Call-Response：** 当链路上的某台设备希望向捆绑中添加一条链路并由自己发起新的物理层连接时，它会发送一个 Call-Request 帧通知对端设备，对端设备则以 Call-Response 帧作出回应。

**Callback-Request and Callback-Response:** These are just like the two previous message types, except that they’re used when a device wants its peer (the other device on the link) to initiate the call to add a new link. So, if Device A says, “I need more bandwidth but I want you to call me, instead of me calling you,” it sends Device B a Callback-Request.

> **Callback-Request 与 Callback-Response：** 这两种消息与前两种基本相同，区别在于它们用于某台设备希望由其对等体（链路另一端的设备）发起呼叫以添加新链路的场景。也就是说，如果设备 A 想表达“我需要更多带宽，但我希望由你呼叫我，而不是我呼叫你”，它就会向设备 B 发送一条 Callback-Request。

**Call-Status-Indication and Call-Status-Response:** After a device attempts to add a new link to the bundle (after sending a Call-Request or receiving a Callback-Request), it reports the status of the new link using the Call-Status-Indication frame. The other device then replies with a Call-Status-Response.

> **Call-Status-Indication 与 Call-Status-Response：** 在某台设备尝试向捆绑中添加新链路之后（无论是发送 Call-Request 还是收到 Callback-Request 之后），它会使用 Call-Status-Indication 帧报告新链路的状态，另一端设备随后以 Call-Status-Response 帧回复。

**Link-Drop-Query-Request and Link-Drop-Query-Response:** One device uses these messages to request that a link be dropped, and the other uses them to respond to that request.

> **Link-Drop-Query-Request 与 Link-Drop-Query-Response：** 一端设备使用这些消息请求拆除某条链路，另一端设备则用它们对该请求作出回应。

Note that the decision of when to add or remove links is not made by these protocols. It is left up to the particular implementation.

> 请注意，何时添加或移除链路的决策并非由这些协议做出，而是留给具体实现自行决定。

# Chapter 12: PPP Protocol Frame Formats / 第 12 章 PPP 协议帧格式

The Point-to-Point Protocol (PPP) protocol suite includes a number of different protocols used to send both data and control information in different ways. Each of these packages information into messages called frames, each of which follows a particular frame format.

> 点对点协议（PPP）协议族包含多种不同的协议，用于以不同方式发送数据和控制信息。这些协议各自将信息封装成称为帧（frame）的消息，每种消息都遵循特定的帧格式。

PPP starts with a general frame format that encompasses all frames sent on the link and then includes more specific formats for different purposes. Understanding these formats not only makes diagnosing PPP issues easier, but also helps make more clear how the key PPP protocols function.

> PPP 首先定义了一种涵盖链路上发送的所有帧的通用帧格式，然后针对不同用途进一步规定了更具体的格式。理解这些格式不仅能让诊断 PPP 问题变得更容易，也有助于更清晰地把握核心 PPP 协议的工作方式。

In this chapter, I illustrate the most common frame formats used for sending both data and control information over PPP. I begin with an explanation of the overall format used for all PPP frames. I also describe the general format used for the various control protocols and the option format that most of them use. (One of the nice things about PPP is that so many of the protocols use control frames with a common format.)

> 在本章中，我将介绍通过 PPP 发送数据和控制信息时最常用的帧格式。首先说明所有 PPP 帧使用的整体格式，接着介绍各类控制协议采用的通用格式以及其中大多数协议使用的选项格式。（PPP 的一大优点在于，如此众多的协议都采用统一格式的控制帧。）

I then specifically list the frames used for Link Control Protocol (LCP) and the authentication protocols (PAP and CHAP). I also describe the special format used by the PPP Multilink Protocol (MP) to transport fragments of data over bundled links.

> 随后，我将具体列出链路控制协议（LCP）和认证协议（PAP 与 CHAP）所使用的帧格式，并介绍 PPP 多链路协议（MP）用于在捆绑链路上传输数据分片的特殊格式。

> **[Note / 注意]**
>
> Due to the sheer number of different protocols in PPP (dozens) and the fact that many have their own unique options, I won’t describe all the specific frame formats and option formats for every protocol in detail here. Please refer to the appropriate RFCs (listed in Chapter 9 for more detail).
>
> 由于 PPP 中包含的协议数量庞大（多达数十种），且许多协议都有各自独特的选项，此处不会逐一详述每个协议的所有具体帧格式和选项格式。如需更多细节，请参阅相应的 RFC 文档（第 9 章中列出了相关列表）。

## PPP General Frame Format / PPP 通用帧格式

All messages sent using PPP can be considered either data or control information. The word data describes the higher-layer datagrams you are trying to transport here at layer 2. This is what our “customers” are giving us to send. Control information is used to manage the operation of the various protocols within PPP itself. Even though different protocols in the PPP suite use many types of frames, at the highest level, they all fit into a single, general frame format.

> 使用 PPP 发送的所有消息都可以归类为数据或控制信息。“数据”指需要在第 2 层传输的高层数据报，也就是我们的“客户”交给底层发送的内容。控制信息则用于管理 PPP 自身内部各种协议的运行。尽管 PPP 协议族中的不同协议使用多种类型的帧，但从最高层来看，它们全部归入单一的通用帧格式之中。

You’ll recall that the basic operation of the PPP suite is based on the ISO High-Level Data Link Control (HDLC) protocol. This becomes very apparent when you look at the structure of PPP frames overall—they use the same basic format as HDLC, even to the point of including certain fields that aren’t strictly necessary for PPP itself. The only major change is the addition of a new field to specify the protocol of the encapsulated data. The general structure of PPP frames is defined in RFC 1662, a companion to the main PPP standard RFC 1661.

> 读者可能记得，PPP 协议族的基本运行机制源于 ISO 高级数据链路控制（HDLC）协议。只要审视 PPP 帧的整体结构，这一点便一目了然——它们采用与 HDLC 相同的基本格式，甚至保留了某些对 PPP 本身并非绝对必需的字段。唯一的主要改动是新增了一个字段，用于指明所封装数据的协议类型。PPP 帧的通用结构定义在 RFC 1662 中，它是主 PPP 标准 RFC 1661 的配套文档。

The general frame format for PPP, showing how the HDLC framing is applied to PPP, is described in Table 12-1 and illustrated in Figure 12-1.

> PPP 通用帧格式展示了 HDLC 成帧机制如何应用于 PPP，详见表 12-1 与图 12-1。

![Table 12-1: PPP General Frame Format](images/table_12_1.png)

![Figure 12-1: PPP general frame format / 图 12-1：PPP 通用帧格式](images/fig_12_1.png)

Figure 12-1: PPP general frame format

> 图 12-1：PPP 通用帧格式

### Protocol Field Ranges / 协议字段范围

The Protocol field is the main frame type indicator for the device receiving the frame. For data frames, this is normally the network layer protocol that created the datagram; for control frames, it is usually the PPP protocol that created the control message. In the case of protocols that modify data such as when compression (CCP) or encryption (ECP) are used (as explained in the previous chapter), this field identifies the data as being either compressed or encrypted, and the original Protocol value is extracted after the Information field is decompressed/decrypted.

> 协议（Protocol）字段是接收设备判断帧类型的主要指示符。对于数据帧，该字段通常标识创建该数据报的网络层协议；对于控制帧，它通常标识创建该控制消息的 PPP 协议。对于会修改数据的协议，例如使用压缩（CCP）或加密（ECP）时（如上一章所述），该字段会将数据标识为已压缩或已加密，原始的协议字段值则在信息（Information）字段解压缩或解密后再行提取。

All PPP frames are built on the general format shown in Figure 12-1. The first three bytes are fixed in value, followed by a two-byte Protocol field that indicates the frame type. The variable-length Information field is formatted in a variety of ways, depending on the PPP frame type. Padding may be applied to the frame, which concludes with an FCS field of either two or four bytes (two bytes shown here) and a trailing Flag value of 0x7E. (See Figure 12-2 for an example of how this format is applied.)

> 所有 PPP 帧均建立在图 12-1 所示的通用格式之上。前三个字节为固定值，随后是用于指示帧类型的两字节协议字段。可变长度的信息字段根据 PPP 帧类型的不同而采用多种格式。帧中可以添加填充（Padding），最后以两字节或四字节的帧校验序列（FCS，此处所示为两字节）和一个值为 0x7E 的尾部标志（Flag）字段结束。（该格式的应用示例见图 12-2。）

There are dozens of network layer protocols and PPP control protocols, and a correspondingly large number of Protocol values. The main PPP standard defines four ranges for organizing these values, as shown in Table 12-2.

> 网络层协议和 PPP 控制协议多达数十种，对应的协议字段值也数量繁多。主 PPP 标准定义了四个范围来组织这些取值，如表 12-2 所示。

The standard also specifies that the Protocol value must be assigned so that the first octet is even and the second octet is odd. So, for example, 0x0021 is a valid value, but 0x0121 and 0x0120 are not. (The reason for this will become apparent shortly.) There are also certain blocks that are reserved and not used.

> 该标准还规定，协议字段值在分配时必须满足第一个八位组为偶数、第二个八位组为奇数。因此，例如 0x0021 是有效值，而 0x0121 和 0x0120 则无效。（这样规定的原因很快就会揭晓。）此外，还有某些号段被保留而未使用。

Figure 12-2 shows one common application of the PPP general frame format: carrying data. The value 0x0021 in the Protocol field marks this as an IPv4 datagram. This sample has 1 byte of Padding and a 2-byte FCS as well. (Obviously real IP datagrams are longer than the 32 bytes shown here! These bytes are arbitrary and don’t represent a real datagram.) See Figure 12-12 for an illustration of how this same data frame is formatted and then fragmented for transmission over multiple links using the PPP Multilink Protocol (MP).

> 图 12-2 展示了 PPP 通用帧格式的一种常见应用：承载数据。协议字段中的 0x0021 表明这是一个 IPv4 数据报。此示例还包含 1 字节的填充字段和 2 字节的 FCS。（显然，真实的 IP 数据报远比此处示意的 32 字节要长！这些字节仅为任意示例，并不代表真实数据报。）关于这一相同的数据帧如何格式化并分片以通过 PPP 多链路协议（MP）在多条链路上进行传输，参见图 12-12。

![Table 12-2: PPP Protocol Field Ranges](images/table_12_2.png)

![Figure 12-2: Sample PPP data frame / 图 12-2：PPP 数据帧示例](images/fig_12_2.png)

Figure 12-2: Sample PPP data frame An example of a PPP data frame containing an abbreviated 23-byte IP datagram.

> 图 12-2：PPP 数据帧示例。该图展示了一个包含简化版 23 字节 IP 数据报的 PPP 数据帧。

### Protocol Field Values / 协议字段值

The full list of PPP Protocol values is maintained by the Internet Assigned Numbers Authority (IANA), along with all the other different reserved numbers for Internet standards. Table 12-3 shows some of the more common values.

> 完整的 PPP 协议字段值列表由互联网号码分配机构（IANA）负责维护，同时由其维护的还有互联网标准的其他各类保留编号。表 12-3 列出了一些较常见的取值。

![Table 12-3: Common Protocols Carried in PPP Frames and Protocol Field Values](images/table_12_3.png)

### PPP Field Compression / PPP 字段压缩

PPP uses the HDLC basic framing structure, which includes two fields that are needed in HDLC but aren’t in PPP due to how the latter operates. The fields are the Address and Control fields. Why bother sending two bytes that have the same value for every frame and aren’t used for anything? Originally, they were maintained for compatibility, but this reduces efficiency.

> PPP 采用 HDLC 基本成帧结构，其中包含两个在 HDLC 中必需、但因 PPP 运行方式不同而在 PPP 中并不需要的字段，即地址（Address）字段和控制（Control）字段。既然这两个字节在每个帧中的取值都完全相同且没有任何实际用途，何必费力发送它们？最初保留它们是为了保持兼容性，但这会降低传输效率。

To avoid wasting two bytes in every frame, it is possible during initial link setup using the Link Control Protocol (LCP) for the two devices on the link to negotiate a feature called Address and Control Field Compression (ACFC) using the LCP option by that same name. When enabled, this feature simply causes these two fields not to be sent for most PPP frames (but not for LCP control frames). In fact, the feature would be better named Address and Control Field Suppression, because the fields are just suppressed and compressed down to nothing.

> 为了避免在每个帧中浪费这两个字节，链路两端的设备可以在初始链路建立期间使用链路控制协议（LCP），通过同名的 LCP 选项协商启用“地址与控制字段压缩”（ACFC）功能。启用后，该功能仅是在大多数 PPP 帧中省略发送这两个字段（但不适用于 LCP 控制帧）。事实上，该功能更贴切的名称应为“地址与控制字段抑制”，因为这两个字段只是被直接省略并“压缩”至零字节。

Even when devices agree to use field compression, they must still be capable of receiving both compressed and uncompressed frames. They differentiate one from the other by looking at the first two bytes after the initial Flag field. If they contain the value 0xFF03, they must be the Address and Control fields; otherwise, those fields were suppressed. (The value 0xFF03 is not a valid Protocol field value, so there is no chance of ambiguity.)

> 即使双方设备同意使用字段压缩，它们仍必须能够同时接收压缩帧和未压缩帧。设备通过检查起始标志字段后的前两个字节来区分这两种帧：如果其值为 0xFF03，则这两个字节必定是地址字段和控制字段；否则说明这两个字段已被省略。（0xFF03 并非有效的协议字段值，因此不会产生任何歧义。）

Similarly, it is also possible for the two devices on the link to negotiate compression of the Protocol field, so it takes only one byte instead of two. This is done generally by dropping the first byte if it is zero, a process called Protocol Field Compression (PFC). Recall that the first byte must be even and the second odd. Thus, a receiving device examines the evenness of the first byte of the Protocol field in each frame. If it is odd, this means that a leading byte of zeros in the Protocol field has been suppressed, because the first byte of a full two-byte Protocol value must be even.

> 同样，链路两端的设备也可以协商压缩协议字段，使其仅占 1 字节而非 2 字节。这通常是通过在首个字节为零时将其丢弃来实现的，该过程称为协议字段压缩（PFC）。回想一下，协议字段的第一个字节必须为偶数，第二个字节必须为奇数。因此，接收设备只需检查每个帧中协议字段第一个字节的奇偶性：若为奇数，则说明协议字段中前导的全零字节已被省略，因为完整两字节协议值的首个字节必然是偶数。

> **[Note / 注意]**
>
> This field compression (really suppression) has nothing to do with data compression using PPP’s Compression Control Protocol (CCP) and compression algorithms.
>
> 这里的字段压缩（实质上是字段省略）与使用 PPP 压缩控制协议（CCP）及压缩算法进行的数据压缩毫无关系。

## PPP General Control Protocol Frame Format and Option Format / PPP 通用控制协议帧格式与选项格式

The general frame format you just saw is used for all of the many frame types defined in the PPP protocol suite. Within that format, the Information field carries either encapsulated layer 3 user data or encapsulated control messages. These control messages contain specific information that is used to configure, manage, and discontinue PPP links, and to implement the various features that comprise PPP.

> 前文介绍的通用帧格式适用于 PPP 协议族中定义的众多帧类型。在该格式中，信息字段既可以承载封装的第 3 层用户数据，也可以承载封装的控制消息。这些控制消息包含特定信息，用于配置、管理和终止 PPP 链路，以及实现构成 PPP 的各项功能。

There are many different PPP control protocols that usually can be distinguished by the word Control appearing their names. These include the main PPP Link Control Protocol (LCP); a family of Network Control Protocols (NCPs) such as IPCP, IPXCP, and so forth; and also control protocols for implementing features, such as the Compression Control Protocol (CCP) and the Encryption Control Protocol (ECP). The authentication protocols Password Authentication Protocol (PAP) and Challenge Handshake Authentication Protocol (CHAP) lack Control in the name but also fall into this category.

> PPP 控制协议种类繁多，通常可以通过名称中出现的“Control（控制）”一词加以识别。其中包括主要的 PPP 链路控制协议（LCP）、一系列网络控制协议（NCP，如 IPCP、IPXCP 等），以及用于实现特定功能的控制协议，如压缩控制协议（CCP）和加密控制协议（ECP）。密码认证协议（PAP）和质询握手认证协议（CHAP）虽然名称中不含“Control”，但也归属于这一类别。

The control protocols each use control messages in a slightly different way, but there is also a great deal of commonality between the messages. This is because, as I explained in my discussions of the PPP protocols, most of the control protocols—such as the NCP family, CCP, and ECP—are implemented as subsets of the functionality of the LCP. They perform many of the same functions, so the PPP designers wisely adapted the LCP messaging system for these other control protocols.

> 各个控制协议使用控制消息的方式略有差异，但消息之间也存在大量共性。正如我在讨论 PPP 协议时所解释的，这是因为绝大多数控制协议（如 NCP 协议族、CCP 和 ECP）都是作为 LCP 功能的子集来实现的。它们执行许多相同的任务，因此 PPP 设计者明智地将 LCP 的消息机制沿用到了这些其他控制协议中。

This all means that control protocol frames have a common format that fits within the overall general frame format in PPP. Even protocols like PAP and CHAP, which aren’t based on LCP, use this general control frame format, which is described in Table 12-4.

> 这意味着所有控制协议帧都具有一种通用格式，并嵌套在 PPP 的整体通用帧格式之中。即使是像 PAP 和 CHAP 这样并非基于 LCP 的协议，也采用这种通用控制帧格式，如表 12-4 所述。

![Table 12-4: PPP Control Message Format](images/table_12_4.png)

This entire structure becomes the payload of a PPP frame, meaning that it fits into the Information field of a PPP frame, as shown in Figure 12-3. The four fields of the PPP control message format fit within the Information field of the PPP general frame format. The Data field is subsequently filled in with data specific to the control message type. Thus, the Length field is equal in size to that of the Information field in the PPP frame. The Protocol field of a control frame is set to match the protocol that generated the control frame. For example, it would be 0xC021 for an LCP frame.

> 这一完整结构将作为 PPP 帧的载荷，即装入 PPP 帧的信息字段中，如图 12-3 所示。PPP 控制消息格式的四个字段嵌套在 PPP 通用帧格式的信息字段内，而其中的数据（Data）字段则根据控制消息类型填充特定数据。因此，长度（Length）字段的值等于 PPP 帧中信息字段的大小。控制帧的协议字段则设置为生成该控制帧的对应协议值，例如 LCP 帧的协议字段值为 0xC021。

![Figure 12-3: PPP control message format / 图 12-3：PPP 控制消息格式](images/fig_12_3.png)

Figure 12-3: PPP control message format

> 图 12-3：PPP 控制消息格式

### PPP Control Messages and Code Values / PPP 控制消息与代码值

The Code field indicates the type of control frame within the particular control protocol. Some protocols have a unique set of codes used only by that particular protocol; examples include the authentication protocols (PAP and CHAP) and the Bandwidth Allocation Protocol (BAP). Since the NCPs and many of the feature control protocols like CCP and ECP are based on LCP, they use a common set of message codes and types. Table 12-5 shows these common message codes and indicates which control protocols use them.

> 代码（Code）字段用于指示特定控制协议内部的控制帧类型。某些协议拥有仅供自身使用的独特代码集，例如认证协议（PAP 和 CHAP）以及带宽分配协议（BAP）。由于各 NCP 以及 CCP、ECP 等众多功能控制协议均基于 LCP，它们共用同一套消息代码与类型。表 12-5 列出了这些通用消息代码，并标明了使用它们的控制协议。

![Table 12-5: PPP Control Messages, Code Values, and PPP Protocols](images/table_12_5.png)

> **[Note / 注意]**
>
> I describe the specific ways these frame types are used in the individual topics on LCP, the NCPs, CCP, and ECP in Chapters 10 and 11.
>
> 关于这些帧类型在 LCP、各 NCP、CCP 和 ECP 中的具体用法，我在第 10 章和第 11 章的相关专题中已有详细说明。

The contents of the Data field depend entirely on the type of control message. In some cases, no extra data needs to be sent at all, in which case the Data field may be omitted. In other control messages, it carries information relevant to the message type. For example, a Code-Reject message carries in the Data field a copy of the frame that was rejected.

> 数据（Data）字段的内容完全取决于控制消息的类型。在某些情况下根本无需发送额外数据，此时可以省略数据字段；而在其他控制消息中，该字段承载与消息类型相关的信息。例如，Code-Reject（代码拒绝）消息会在数据字段中携带被拒绝帧的副本。

### PPP Control Message Option Format / PPP 控制消息选项格式

The various Configure- messages are used to negotiate configuration options in LCP and the other control protocols. In their Data fields, they carry one or more options that are, again, specific to the protocol using them. For example, LCP uses one set of configuration options for the link as a whole, CCP uses options to negotiate a compression algorithm, MP uses it to set up multilink bundles, and so on. Figure 12-4 shows how these options, which can vary in length, are placed in the Data field of a PPP control message (which is nested inside the general PPP frame format).

> 各类 Configure-（配置）消息用于在 LCP 及其他控制协议中协商配置选项。它们的数据字段中携带一个或多个选项，这些选项同样因使用它们的协议而异。例如，LCP 使用一组针对整条链路的配置选项，CCP 使用选项来协商压缩算法，MP 使用选项来建立多链路捆绑，依此类推。图 12-4 展示了这些长度可变的选项如何放入 PPP 控制消息的数据字段中（而该控制消息本身又嵌套在 PPP 通用帧格式内）。

This diagram shows a sample PPP control message carrying options in its Data field. Any number of options can be included and mixed with other data, depending on the needs of the message.

> 该图展示了一个在数据字段中携带选项的 PPP 控制消息示例。根据消息需要，其中可以包含任意数量的选项，并可与其他数据混合使用。

![Figure 12-4: PPP control message carrying options / 图 12-4：携带选项的 PPP 控制消息](images/fig_12_4.png)

Figure 12-4: PPP control message carrying options

> 图 12-4：携带选项的 PPP 控制消息

Again, there is commonality here. While every option is different, they all use the same basic format. Each option that appears in any of the many PPP control message types consists of the triplet of Type, Length, and Data, as shown in Table 12-6 and illustrated in Figure 12-5.

> 这里同样存在共性。尽管每个选项的内容各不相同，但它们全部采用相同的基本格式。出现在各类 PPP 控制消息中的每一个选项都由类型（Type）、长度（Length）和数据（Data）三元组构成，如表 12-6 和图 12-5 所示。

![Table 12-6: PPP Control Message Option Format](images/table_12_6.png)

The configuration options are described briefly in the individual protocol topics. I am not showing the specific contents of each option because there are just too many of them. These are in the RFCs.

> 各类配置选项已在各个协议的专题中作过简要介绍。由于选项数量实在过于庞大，此处不再逐一列出每个选项的具体内容，详情请参阅相应的 RFC 文档。

![Figure 12-5: PPP control message option format / 图 12-5：PPP 控制消息选项格式](images/fig_12_5.png)

Figure 12-5: PPP control message option format

> 图 12-5：PPP 控制消息选项格式

### Summary of PPP Control Message Formatting / PPP 控制消息格式小结

My intention here has been to show you the general format used for the different control protocols because they are so similar and I don’t have the time or space to describe each protocol’s frames individually. Here’s a quick summary:

> 我在此处的目的是向读者展示不同控制协议所采用的通用格式，因为它们极为相似，且篇幅和时间所限，无法逐一详述每个协议的帧格式。简要总结如下：

- The PPP general frame format is used for all frames, including all control frames. Its Information field contains the payload, which carries the entire control message within it for control frames.
- The control frame is structured using the general format I gave at the start of this topic. The Code value indicates the type of control frame for each control protocol. The Data field is variable in length, and contains data for that control frame, which in some cases may include one or more configuration options.
- For configuration control frames like Configure-Request and Configure-Ack, the Data field contains an encapsulated set of options using the general structure in the second table in this topic. Each option has its own Data subfield that contains data specific to that option.

> - PPP 通用帧格式适用于所有帧，包括全部控制帧。其信息（Information）字段包含载荷，对于控制帧而言，整个控制消息都承载在其中。
> - 控制帧按照本节开头给出的通用格式构造。代码（Code）值指示各控制协议中控制帧的类型。数据（Data）字段长度可变，包含该控制帧对应的数据，在某些情况下可能包含一个或多个配置选项。
> - 对于 Configure-Request 和 Configure-Ack 等配置控制帧，数据字段包含一组按本节第二个表格（表 12-6）所示通用结构封装的选项。每个选项都有各自的数据（Data）子字段，用于存放该选项特有的数据。

To help make this more clear, the next two sections provide more specific examples of frame formats for LCP and the authentication protocols.

> 为了让这些概念更加清晰，接下来的两节将提供 LCP 和认证协议帧格式的更具体示例。

## PPP Link Control Protocol (LCP) Frame Formats / PPP 链路控制协议（LCP）帧格式

You just explored the general format used by the various protocols in PPP that exchange control messages. Of the many control protocols in PPP, LCP is the most important, because it is responsible for basic PPP link setup and operation. It is also the protocol used as a template for many of the other control protocols.

> 上一节探讨了 PPP 中各类交换控制消息的协议所采用的通用格式。在 PPP 众多控制协议中，LCP 是最重要的一个，因为它负责基本的 PPP 链路建立与运行，同时也是许多其他控制协议所参照的模板。

Since it is so central to PPP, and since many of the other protocols use a similar messaging system, let’s make the general frame format (shown in Figure 12-5) more concrete by showing the specific frame formats used for each of the LCP control frames. There are 13 different frame formats, however, and since they have many fields in common I’ve combined them into a single large summary table.

> 鉴于 LCP 在 PPP 中的核心地位，以及许多其他协议都采用类似的消息机制，下面我们通过展示每种 LCP 控制帧的具体格式，将前文的通用帧格式（原文此处标注为图 12-5，实指通用控制帧结构）具体化。不过 LCP 共有 13 种不同的帧格式，由于它们共享许多相同字段，我将其合并到了一张大型汇总表中。

Table 12-7 shows the contents and meaning for each of the fields in the 13 LCP frame types.

> 表 12-7 列出了全部 13 种 LCP 帧类型中各个字段的内容与含义。

> **[Note / 注意]**
>
> LCP frame types 5, 6, 9, 10, 11, 12, and 13 allow an additional amount of data to be included in the Data field in a manner not strictly described by the protocol. The PPP standard says that there may be zero or more octets that “contain uninterpreted data for use by the sender” and “may consist of any binary value” (RFC 1661). The inclusion of this uninterpreted data is left as an implementation-dependent option.
>
> LCP 帧类型 5、6、9、10、11、12 和 13 允许在数据（Data）字段中包含一定量的附加数据，且协议并未对其格式作严格限定。PPP 标准指出，其中可以包含零个或多个八位组，用于“存放供发送方使用的未解释数据”，并且“可以由任意二进制值组成”（RFC 1661）。是否包含此类未解释数据由具体实现自行决定。

All LCP control frames are encapsulated into a PPP frame by placing the frame structure into its Information field, as you saw earlier. The Protocol field is set to 0xC021 for LCP. (For an explanation of how the frames are used, see the operational description of LCP in Chapter 10.)

> 如前所述，所有 LCP 控制帧都是通过将该帧结构放入 PPP 帧的信息字段中进行封装的，且 LCP 对应的协议字段值设为 0xC021。（关于这些帧的使用方式，请参阅第 10 章中对 LCP 运行机制的说明。）

![Table 12-7: PPP Link Control Protocol (LCP) Frame Types and Codes](images/table_12_7.png)

![Table 12-7: PPP Link Control Protocol (LCP) Frame Types and Codes (continued)](images/table_12_7_cont.png)

## PAP and CHAP Frame Formats / PAP 与 CHAP 帧格式

For links where security is important, PPP provides two optional authentication protocols, PAP and CHAP. These are used during initial link setup by the LCP to deny PPP connections to unauthorized devices.

> 对于重视安全性的链路，PPP 提供了两种可选的认证协议：PAP 和 CHAP。LCP 在初始链路建立阶段使用这两种协议，以拒绝未经授权的设备建立 PPP 连接。

PAP and CHAP are control protocols and thus use the same basic control protocol frame format described earlier in this section. However, since they have a very different purpose than LCP and many of the other control protocols, they use a distinct set of frames with their own unique set of Code values. PAP uses three different control frame types, and CHAP uses four. Let’s look at how PAP and CHAP frames are constructed.

> PAP 和 CHAP 同属控制协议，因此采用本章前面介绍的相同基本控制协议帧格式。然而，由于它们的用途与 LCP 及其他许多控制协议截然不同，二者分别使用了一套独立的帧类型和各自专有的代码（Code）值。PAP 使用三种不同的控制帧类型，而 CHAP 使用四种。下面我们来看看 PAP 和 CHAP 帧是如何构造的。

### PPP PAP Control Frame Formats / PPP PAP 控制帧格式

PAP’s three control frames are constructed as shown in Tables 12-8 and 12-9. The Authenticate-Request uses one format, as illustrated in Figure 12-6, while the other two frame types use a different format, as shown in Figure 12-7.

> PAP 的三种控制帧的构造方式如表 12-8 和表 12-9 所示。Authenticate-Request（认证请求）帧采用一种格式（如图 12-6 所示），而另外两种帧类型则采用另一种格式（如图 12-7 所示）。

![Table 12-8: PPP Password Authentication Protocol (PAP) Frame Types and Codes](images/table_12_8.png)

![Figure 12-6: PPP PAP Authenticate-Request frame format / 图 12-6：PPP PAP Authenticate-Request 帧格式](images/fig_12_6.png)

Figure 12-6: PPP PAP Authenticate-Request frame format

> 图 12-6：PPP PAP Authenticate-Request（认证请求）帧格式

![Figure 12-7: PPP PAP Authenticate-Ack and Authenticate-Nak frame format / 图 12-7：PPP PAP Authenticate-Ack 与 Authenticate-Nak 帧格式](images/fig_12_7.png)

Figure 12-7: PPP PAP Authenticate-Ack and Authenticate-Nak frame format

> 图 12-7：PPP PAP Authenticate-Ack（认证确认）与 Authenticate-Nak（认证否认）帧格式

![Table 12-9: PPP PAP Authenticate-Request Frame Subfields](images/table_12_9.png)

### PPP CHAP Control Frame Formats / PPP CHAP 控制帧格式

The four CHAP frame types are formatted as shown in Tables 12-10 and 12-11. The Challenge and Response frames use one message format, as illustrated in Figure 12-8, while the Success and Failure frames use a different one, as shown in Figure 12-9.

> 四种 CHAP 帧类型的格式如表 12-10 和表 12-11 所示。Challenge（质询）帧和 Response（响应）帧采用一种消息格式（如图 12-8 所示），而 Success（成功）帧和 Failure（失败）帧采用另一种格式（如图 12-9 所示）。

![Table 12-10: PPP Challenge Handshake Authentication Protocol (CHAP) Frame Types and Codes](images/table_12_10.png)

![Table 12-11: CHAP Challenge and Response Frame Subfields](images/table_12_11.png)

![Figure 12-8: PPP CHAP Challenge and Response frame format / 图 12-8：PPP CHAP Challenge 与 Response 帧格式](images/fig_12_8.png)

Figure 12-8: PPP CHAP Challenge and Response frame format

> 图 12-8：PPP CHAP Challenge（质询）与 Response（响应）帧格式

![Figure 12-9: PPP CHAP Success and Failure frame format / 图 12-9：PPP CHAP Success 与 Failure 帧格式](images/fig_12_9.png)

Figure 12-9: PPP CHAP Success and Failure frame format

> 图 12-9：PPP CHAP Success（成功）与 Failure（失败）帧格式

## PPP Multilink Protocol (MP) Frame Format / PPP 多链路协议（MP）帧格式

Some devices are connected not by a single physical layer link but by two or more. These may be either multiple physical connections, such as two connected pairs of modems, or multiplexed virtual layer 1 connections like ISDN B channels. In either case, PPP MP can be used to aggregate the bandwidth of these physical links to create a single, high-speed bundle. I describe how this is done in Chapter 11.

> 有些设备之间并非仅通过单条物理层链路相连，而是通过两条或更多链路连接。这些链路既可以是多条独立的物理连接（例如两对相连的调制解调器），也可以是复用的虚拟第 1 层连接（例如 ISDN B 信道）。无论哪种情况，都可以使用 PPP MP 聚合这些物理链路的带宽，从而形成单一的高速捆绑链路。第 11 章已介绍了其具体实现方法。

After MP is configured and starts working, it operates by employing a strategy for dividing up regular PPP frames among the many individual physical links that compose the MP bundle. This is usually accomplished by chopping up the PPP frames into pieces called fragments and spreading them across the physical links. This allows the traffic on the physical links to be easily balanced.

> MP 配置完成并开始运行后，会采用一种将常规 PPP 帧分配到构成 MP 捆绑的多条独立物理链路上的策略。这通常是通过将 PPP 帧切分成称为分片（fragment）的数据块，并将其分散发送到各条物理链路上来实现的，从而轻松实现物理链路间的流量均衡。

### PPP MP Frame Fragmentation Process / PPP MP 帧分片过程

To accomplish this fragmentation process, the device must follow this three-step process:

> 为了完成这一分片过程，设备必须遵循以下三个步骤：

1. Original PPP Frame Creation The data or other information to be sent is first formatted as a whole PPP frame, but in a modified form, as we will see momentarily.
2. Fragmentation The full-sized PPP frame is chopped into fragments by MP.
3. Encapsulation Each fragment is encapsulated in the Information field of a new PPP MP fragment frame, along with control information that allows the fragments to be reassembled by the recipient.

> 1. **创建原始 PPP 帧**：待发送的数据或其他信息首先被格式化为一个完整的 PPP 帧，但采用的是修改后的形式，下文将立即说明。
> 2. **分片**：完整的 PPP 帧由 MP 切分为若干分片。
> 3. **封装**：每个分片被封装到一个新的 PPP MP 分片帧的信息（Information）字段中，同时附带控制信息，以便接收方将这些分片重新组装。

Several of the fields that normally appear in a whole PPP frame aren’t needed if that frame is going to then be divided and placed into other PPP MP frames, so when fragmentation is to occur, they are omitted when the original PPP frame is constructed for efficiency’s sake. These are fields that are not used when MP is employed:

> 如果一个完整 PPP 帧随后将被拆分并装入其他 PPP MP 帧中，那么常规完整 PPP 帧中的若干字段便不再需要。因此，为了提高效率，在需要进行分片时，构造原始 PPP 帧会省略以下字段。启用 MP 时不使用的字段包括：

- The Flag fields at the start and end are used only for framing for transmission and aren’t needed in the logical frame being fragmented.
- The FCS field is not needed, because each fragment has its own FCS field.
- The special compression options that are possible for any PPP frame are used when creating this original frame—that is, the Address and Control Field Compression (APCP) and Protocol Field Compression (PFC). This means that there are no Address or Control fields in the frame, and the Protocol field is only one byte in size. Note that this inherently restricts fragments to carrying only certain types of information.

> - 首尾的标志（Flag）字段仅用于传输时的帧定界，在待分片的逻辑帧中并不需要。
> - 不需要 FCS 字段，因为每个分片都有各自的 FCS 字段。
> - 在创建该原始帧时会启用所有 PPP 帧均支持的特殊压缩选项——即地址与控制字段压缩（ACFC，原文误作 APCP）和协议字段压缩（PFC）。这意味着帧中不含地址字段和控制字段，且协议字段仅占 1 字节。请注意，这从本质上限制了分片只能承载特定类型的信息。

> **[Key Concept / 核心概念]**
>
> The PPP Multilink Protocol (MP) normally divides data among physical links by creating an original PPP frame with unnecessary headers removed, and then dividing it into fragment frames. Each fragment includes special headers that allow for the reassembly of the original frame by the recipient device.
>
> PPP 多链路协议（MP）通常通过以下方式在多条物理链路间分配数据：先创建一个去除不必要头部的原始 PPP 帧，再将其拆分为多个分片帧。每个分片都包含特殊头部，使接收设备能够重新组装出原始帧。

These changes save a full eight bytes on each PPP frame that will be fragmented. As a result, the original PPP frame has a very small header, consisting of only a one-byte Protocol field. The Protocol value of each fragment is set to 0x003D to indicate a MP fragment, while the Protocol field of the original frame becomes the first byte of data in the first fragment.

> 这些改动为每个待分片的 PPP 帧整整节省了 8 个字节。因此，原始 PPP 帧的头部极其精简，仅由一个 1 字节的协议字段组成。每个分片帧的协议字段值设为 0x003D，以表明这是一个 MP 分片；而原始帧的协议字段则成为第一个分片中的首个数据字节。

### PPP MP Fragment Frame Format / PPP MP 分片帧格式

The Information field of each fragment uses a substructure that contains a four-field MP header along with one fragment of the original PPP frame, as shown in Table 12-12.

> 每个分片帧的信息字段采用一种子结构，其中包含一个由四个字段组成的 MP 头部以及原始 PPP 帧的一个分片，如表 12-12 所示。

![Table 12-12: PPP Multilink Protocol Fragment Frame Format](images/table_12_12.png)

As you can see, the MP frame format comes in two versions: the long format uses a four-byte header, while the short format requires only four bytes. The default MP header format uses a 24-bit Sequence Number and has 6 reserved bits, as shown in Figure 12-10. When MP is set up, it is possible for devices to negotiate the Multilink Short Sequence Number Header Format configuration option. If this is done successfully, shorter 12-bit Sequence Numbers are used instead. Four of the reserved bits are also truncated, to save two bytes on each frame, as illustrated in Figure 12-11. (Considering that 12 bits still allows for over 4,000 fragments per PPP frame, this is usually more than enough!)

> 由此可见，MP 帧格式有两个版本：长格式使用 4 字节头部，而短格式仅需 2 字节（注：原文误写为“four bytes”）。默认的 MP 头部格式采用 24 位序列号和 6 位保留位，如图 12-10 所示。在建立 MP 时，设备可以协商启用“多链路短序列号头部格式”（Multilink Short Sequence Number Header Format）配置选项。若协商成功，则改用更短的 12 位序列号，同时截去 4 个保留位，从而在每个帧上节省 2 字节，如图 12-11 所示。（考虑到 12 位仍足以支持每个 PPP 帧超过 4,000 个分片，这在绝大多数情况下都绰绰有余！）

![Figure 12-10: PPP MP long fragment frame format / 图 12-10：PPP MP 长分片帧格式](images/fig_12_10.png)

Figure 12-10: PPP MP long fragment frame format The long PPP MP frame format uses a full byte for flags and a 24-bit Sequence Number.

> 图 12-10：PPP MP 长分片帧格式。长版 PPP MP 帧格式使用整整 1 个字节存放标志位（及保留位），并使用 24 位序列号。

![Figure 12-11: PPP MP short fragment frame format / 图 12-11：PPP MP 短分片帧格式](images/fig_12_11.png)

Figure 12-11: PPP MP short fragment frame format The short version of the PPP MP format uses 4 bits for flags and a 12-bit Sequence Number.

> 图 12-11：PPP MP 短分片帧格式。短版 PPP MP 格式使用 4 位存放标志位（及保留位），并使用 12 位序列号。

The Fragment Data field contains the actual fragment to be sent. Since the original PPP header (including the Protocol field) is at the start of the original PPP frame, this will appear at the start of the first fragment. The remaining fragments will have just portions of the Information field of the original PPP frame. The last fragment will end with the last bytes of the original PPP frame.

> 分片数据（Fragment Data）字段包含实际待发送的分片内容。由于原始 PPP 头部（包括协议字段）位于原始 PPP 帧的开头，它将出现在第一个分片的起始位置；其余分片则仅包含原始 PPP 帧信息字段的各个部分；最后一个分片以原始 PPP 帧的末尾字节结束。

The receiving device will collect all the fragments for each PPP frame and extract the fragment data and MP headers from each. It will use the Sequence Numbers to reassemble the fragments and then process the resulting PPP frame.

> 接收设备会收集每个 PPP 帧对应的全部分片，并从中提取分片数据和 MP 头部，随后利用序列号将各分片重新组装，再处理还原后的 PPP 帧。

### PPP MP Fragmentation Demonstration / PPP MP 分片演示

Figure 12-12 shows a demonstration of fragmenting a PPP data frame. At the top is the same PPP data frame shown in Figure 12-2 earlier in the chapter.

> 图 12-12 演示了对一个 PPP 数据帧进行分片的过程。最上方正是本章前面图 12-2 所示的同一个 PPP 数据帧。

The eight grayed-out bytes are the ones not used when a frame is to be fragmented. Thus, the PPP frame used for MP is 24 bytes long. This frame is split into eight-byte chunks, each of which is carried in the Fragment Data fields of an MP fragment. Note the consecutive Sequence Number values in the fragment frames. Also note that the Beginning Fragment field is set only for the first fragment, and the Ending Fragment is set only for the last one.

> 图中灰显的 8 个字节是在对帧进行分片时不予使用的部分。因此，实际用于 MP 分片的 PPP 帧长度为 24 字节。该帧被拆分为 3 个 8 字节的数据块，每一块分别承载在一个 MP 分片帧的分片数据（Fragment Data）字段中。请注意各分片帧中连续递增的序列号值，同时还要注意：起始分片（B）标志仅在第一个分片中置位，而结束分片（E）标志仅在最后一个分片中置位。

![Figure 12-12: PPP MP fragmentation / 图 12-12：PPP MP 分片演示](images/fig_12_12.png)

Figure 12-12: PPP MP fragmentation This diagram shows how a single PPP frame is fragmented into three smaller ones.

> 图 12-12：PPP MP 分片演示。该图展示了单个 PPP 帧如何被分片为三个较小的分片帧。
