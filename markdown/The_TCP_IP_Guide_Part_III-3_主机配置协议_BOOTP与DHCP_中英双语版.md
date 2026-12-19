# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第三部分：主机配置与 TCP/IP 主机配置协议（BOOTP 与 DHCP）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-3: Host Configuration (BOOTP & DHCP) — Chapters 59–64 (pp. 1046–1141)

## Table of Contents / 目录

- [Part III-3: Host Configuration and TCP/IP Host Configuration Protocols / 第 III-3 部分：主机配置与 TCP/IP 主机配置协议](#part-iii-3-host-configuration-and-tcpip-host-configuration-protocols-第-iii-3-部分主机配置与-tcpip-主机配置协议)
- [Chapter 59: Host Configuration Concepts, Issues, and Motivation / 第 59 章：主机配置的概念、问题与动机](#chapter-59-host-configuration-concepts-issues-and-motivation-第-59-章主机配置的概念问题与动机)
  - [The Purpose of Host Configuration / 主机配置的目的](#the-purpose-of-host-configuration-主机配置的目的)
  - [The Problems with Manual Host Configuration / 手动主机配置的问题](#the-problems-with-manual-host-configuration-手动主机配置的问题)
  - [Automating the Process: Host Configuration Protocols / 自动化流程：主机配置协议](#automating-the-process-host-configuration-protocols-自动化流程主机配置协议)
  - [The Role of Host Configuration Protocols in TCP/IP / 主机配置协议在 TCP/IP 中的作用](#the-role-of-host-configuration-protocols-in-tcpip-主机配置协议在-tcpip-中的作用)
- [Chapter 60: TCP/IP Bootstrap Protocol (BOOTP) / 第 60 章：TCP/IP 引导协议（BOOTP）](#chapter-60-tcpip-bootstrap-protocol-bootp-第-60-章tcpip-引导协议bootp)
  - [BOOTP Overview, History, and Standards / BOOTP 概述、历史与标准](#bootp-overview-history-and-standards-bootp-概述历史与标准)
    - [BOOTP: Correcting the Weaknesses of RARP / BOOTP：弥补 RARP 的不足](#bootp-correcting-the-weaknesses-of-rarp-bootp弥补-rarp-的不足)
    - [Vendor-Specific Parameters / 供应商特定参数](#vendor-specific-parameters-供应商特定参数)
    - [Changes to BOOTP and the Development of DHCP / BOOTP 的演变与 DHCP 的发展](#changes-to-bootp-and-the-development-of-dhcp-bootp-的演变与-dhcp-的发展)
  - [BOOTP Client/Server Messaging and Addressing / BOOTP 客户端/服务器报文交互与寻址](#bootp-clientserver-messaging-and-addressing-bootp-客户端服务器报文交互与寻址)
    - [BOOTP Messaging and Transport / BOOTP 报文与传输](#bootp-messaging-and-transport-bootp-报文与传输)
    - [BOOTP Use of Broadcasts and Ports / BOOTP 对广播和端口的使用](#bootp-use-of-broadcasts-and-ports-bootp-对广播和端口的使用)
    - [Retransmission of Lost Messages / 丢失报文的重传](#retransmission-of-lost-messages-丢失报文的重传)
  - [BOOTP Detailed Operation / BOOTP 的详细运行过程](#bootp-detailed-operation-bootp-的详细运行过程)
    - [BOOTP Bootstrapping Procedure / BOOTP 引导流程](#bootp-bootstrapping-procedure-bootp-引导流程)
    - [Interpretation of the Client IP Address (CIAddr) Field / 客户端 IP 地址（CIAddr）字段的解释](#interpretation-of-the-client-ip-address-ciaddr-field-客户端-ip-地址ciaddr字段的解释)
  - [BOOTP Message Format / BOOTP 报文格式](#bootp-message-format-bootp-报文格式)
  - [BOOTP Vendor-Specific Area and Vendor Information Extensions / BOOTP 供应商特定区域与供应商信息扩展](#bootp-vendor-specific-area-and-vendor-information-extensions-bootp-供应商特定区域与供应商信息扩展)
    - [BOOTP Vendor Information Extensions / BOOTP 供应商信息扩展](#bootp-vendor-information-extensions-bootp-供应商信息扩展)
    - [BOOTP Vendor Information Fields / BOOTP 供应商信息字段](#bootp-vendor-information-fields-bootp-供应商信息字段)
  - [BOOTP Relay Agents (Forwarding Agents) / BOOTP 中继代理（转发代理）](#bootp-relay-agents-forwarding-agents-bootp-中继代理转发代理)
    - [The Function of BOOTP Relay Agents / BOOTP 中继代理的功能](#the-function-of-bootp-relay-agents-bootp-中继代理的功能)
    - [Normal BOOTP Operation Using a Relay Agent / 使用中继代理时的常规 BOOTP 运行过程](#normal-bootp-operation-using-a-relay-agent-使用中继代理时的常规-bootp-运行过程)
    - [Relaying BOOTP Requests Using Broadcasts / 使用广播中继转发 BOOTP 请求](#relaying-bootp-requests-using-broadcasts-使用广播中继转发-bootp-请求)
- [Chapter 61: DHCP Overview and Address Allocation Concepts / 第 61 章：DHCP 概述与地址分配概念](#chapter-61-dhcp-overview-and-address-allocation-concepts-第-61-章dhcp-概述与地址分配概念)
  - [DHCP Overview, History, and Standards / DHCP 概述、历史与标准](#dhcp-overview-history-and-standards-dhcp-概述历史与标准)
    - [DHCP: Building on BOOTP’s Strengths / DHCP：立足于 BOOTP 的优势](#dhcp-building-on-bootps-strengths-dhcp立足于-bootp-的优势)
    - [Overview of DHCP Features / DHCP 特性概述](#overview-of-dhcp-features-dhcp-特性概述)
  - [DHCP Address Assignment and Allocation Mechanisms / DHCP 地址指派与分配机制](#dhcp-address-assignment-and-allocation-mechanisms-dhcp-地址指派与分配机制)
    - [DHCP Address Allocation / DHCP 地址分配](#dhcp-address-allocation-dhcp-地址分配)
    - [DHCP Manual Allocation / DHCP 手动分配](#dhcp-manual-allocation-dhcp-手动分配)
    - [DHCP Dynamic Allocation / DHCP 动态分配](#dhcp-dynamic-allocation-dhcp-动态分配)
    - [DHCP Automatic Allocation / DHCP 自动分配](#dhcp-automatic-allocation-dhcp-自动分配)
  - [DHCP Leases / DHCP 租约](#dhcp-leases-dhcp-租约)
    - [DHCP Lease Length Policy / DHCP 租期策略](#dhcp-lease-length-policy-dhcp-租期策略)
    - [Issues with Infinite Leases / 无限租期的问题](#issues-with-infinite-leases-无限租期的问题)
  - [DHCP Lease Life Cycle and Lease Timers / DHCP 租约生命周期与租约定时器](#dhcp-lease-life-cycle-and-lease-timers-dhcp-租约生命周期与租约定时器)
    - [DHCP Lease Life Cycle Phases / DHCP 租约生命周期阶段](#dhcp-lease-life-cycle-phases-dhcp-租约生命周期阶段)
    - [Renewal and Rebinding Timers / 续租定时器与重新绑定定时器](#renewal-and-rebinding-timers-续租定时器与重新绑定定时器)
  - [DHCP Lease Address Pools, Ranges, and Address Management / DHCP 租约地址池、范围与地址管理](#dhcp-lease-address-pools-ranges-and-address-management-dhcp-租约地址池范围与地址管理)
    - [Address Pool Size Selection / 地址池大小选择](#address-pool-size-selection-地址池大小选择)
    - [Lease Address Ranges (Scopes) / 租约地址范围（作用域）](#lease-address-ranges-scopes-租约地址范围作用域)
    - [Other Issues with Address Management / 地址管理的其他问题](#other-issues-with-address-management-地址管理的其他问题)
- [Chapter 62: DHCP Configuration and Operation / 第 62 章：DHCP 配置与操作](#chapter-62-dhcp-configuration-and-operation-第-62-章dhcp-配置与操作)
  - [DHCP Overview of Client and Server Responsibilities / DHCP 客户端与服务器职责概述](#dhcp-overview-of-client-and-server-responsibilities-dhcp-客户端与服务器职责概述)
    - [DHCP Server Responsibilities / DHCP 服务器职责](#dhcp-server-responsibilities-dhcp-服务器职责)
    - [DHCP Client Responsibilities / DHCP 客户端职责](#dhcp-client-responsibilities-dhcp-客户端职责)
    - [DHCP Client/Server Roles / DHCP 客户端/服务器角色](#dhcp-clientserver-roles-dhcp-客户端服务器角色)
    - [DHCP Relay Agents / DHCP 中继代理](#dhcp-relay-agents-dhcp-中继代理)
  - [DHCP Configuration Parameters, Storage, and Communication / DHCP 配置参数、存储与通信](#dhcp-configuration-parameters-storage-and-communication-dhcp-配置参数存储与通信)
    - [Configuration Parameter Management / 配置参数管理](#configuration-parameter-management-配置参数管理)
    - [Parameter Storage / 参数存储](#parameter-storage-参数存储)
    - [Configuration Parameter Communication / 配置参数通信](#configuration-parameter-communication-配置参数通信)
  - [DHCP General Operation and the Client Finite State Machine / DHCP 总体运行与客户端有限状态机](#dhcp-general-operation-and-the-client-finite-state-machine-dhcp-总体运行与客户端有限状态机)
  - [DHCP Lease Allocation, Reallocation, and Renewal / DHCP 租约分配、重新分配与续租](#dhcp-lease-allocation-reallocation-and-renewal-dhcp-租约分配重新分配与续租)
    - [Initial Lease Allocation Process / 初始租约分配流程](#initial-lease-allocation-process-初始租约分配流程)
      - [1. Client Creates DHCPDISCOVER Message / 1. 客户端创建 DHCPDISCOVER 报文](#1-client-creates-dhcpdiscover-message-1-客户端创建-dhcpdiscover-报文)
      - [2. Client Sends DHCPDISCOVER Message / 2. 客户端发送 DHCPDISCOVER 报文](#2-client-sends-dhcpdiscover-message-2-客户端发送-dhcpdiscover-报文)
      - [3. Servers Receive and Process DHCPDISCOVER Message / 3. 服务器接收并处理 DHCPDISCOVER 报文](#3-servers-receive-and-process-dhcpdiscover-message-3-服务器接收并处理-dhcpdiscover-报文)
      - [4. Servers Create DHCPOFFER Messages / 4. 服务器创建 DHCPOFFER 报文](#4-servers-create-dhcpoffer-messages-4-服务器创建-dhcpoffer-报文)
      - [5. Servers Probe and/or Reserve Offered Address (Optional) / 5. 服务器探测和/或保留所提供的地址（可选）](#5-servers-probe-andor-reserve-offered-address-optional-5-服务器探测和或保留所提供的地址可选)
      - [6. Servers Send DHCPOFFER Messages / 6. 服务器发送 DHCPOFFER 报文](#6-servers-send-dhcpoffer-messages-6-服务器发送-dhcpoffer-报文)
      - [7. Client Collects and Processes DHCPOFFER Messages / 7. 客户端收集并处理 DHCPOFFER 报文](#7-client-collects-and-processes-dhcpoffer-messages-7-客户端收集并处理-dhcpoffer-报文)
      - [8. Client Creates DHCPREQUEST Message / 8. 客户端创建 DHCPREQUEST 报文](#8-client-creates-dhcprequest-message-8-客户端创建-dhcprequest-报文)
      - [9. Client Sends DHCPREQUEST Message / 9. 客户端发送 DHCPREQUEST 报文](#9-client-sends-dhcprequest-message-9-客户端发送-dhcprequest-报文)
      - [10. Servers Receive and Process DHCPREQUEST Message / 10. 服务器接收并处理 DHCPREQUEST 报文](#10-servers-receive-and-process-dhcprequest-message-10-服务器接收并处理-dhcprequest-报文)
    - [11. Server Sends DHCPACK or DHCPNAK Message](#11-server-sends-dhcpack-or-dhcpnak-message)
    - [12. Client Receives and Processes DHCPACK or DHCPNAK Message](#12-client-receives-and-processes-dhcpack-or-dhcpnak-message)
    - [13. Client Checks That Address Is Not in Use](#13-client-checks-that-address-is-not-in-use)
    - [14. Client Finalizes Lease Allocation](#14-client-finalizes-lease-allocation)
  - [DHCP Lease Reallocation Process](#dhcp-lease-reallocation-process)
    - [1. Client Creates DHCPREQUEST Message](#1-client-creates-dhcprequest-message)
    - [2. Client Sends DHCPREQUEST Message](#2-client-sends-dhcprequest-message)
    - [3. Servers Receive and Process DHCPREQUEST Message and Generate Replies](#3-servers-receive-and-process-dhcprequest-message-and-generate-replies)
    - [4. Servers Send Replies](#4-servers-send-replies)
    - [5. Client Receives and Processes DHCPACK or DHCPNAK Message](#5-client-receives-and-processes-dhcpack-or-dhcpnak-message)
    - [6. Client Checks That Address Is Not in Use](#6-client-checks-that-address-is-not-in-use)
    - [7. Client Finalizes Lease Allocation](#7-client-finalizes-lease-allocation)
  - [DHCP Lease Renewal and Rebinding Processes](#dhcp-lease-renewal-and-rebinding-processes)
    - [1. Renewal Timer (T1) Expires](#1-renewal-timer-t1-expires)
    - [2. Client Sends DHCPREQUEST Renewal Message](#2-client-sends-dhcprequest-renewal-message)
    - [3. Server Receives and Processes DHCPREQUEST Message and Creates Reply](#3-server-receives-and-processes-dhcprequest-message-and-creates-reply)
    - [4. Server Sends Reply](#4-server-sends-reply)
    - [5. Client Receives and Processes Server Reply](#5-client-receives-and-processes-server-reply)
    - [6. Rebinding Timer (T2) Expires](#6-rebinding-timer-t2-expires)
    - [7. Client Sends DHCPREQUEST Rebinding Message](#7-client-sends-dhcprequest-rebinding-message)
    - [8. Servers Receive and Process DHCPREQUEST Message and Send Reply](#8-servers-receive-and-process-dhcprequest-message-and-send-reply)
    - [9. Server Sends Reply](#9-server-sends-reply)
    - [10. Client Receives Server Reply](#10-client-receives-server-reply)
    - [11. Lease Expires](#11-lease-expires)
  - [DHCP Early Lease Termination (Release) Process](#dhcp-early-lease-termination-release-process)
  - [DHCP Parameter Configuration Process for Clients with Non-DHCP Addresses](#dhcp-parameter-configuration-process-for-clients-with-non-dhcp-addresses)
    - [1. Client Creates DHCPINFORM Message](#1-client-creates-dhcpinform-message)
    - [2. Client Sends DHCPINFORM Message](#2-client-sends-dhcpinform-message)
    - [3. Server Receives and Processes DHCPINFORM Message](#3-server-receives-and-processes-dhcpinform-message)
    - [4. Server Creates DHCPACK Message](#4-server-creates-dhcpack-message)
    - [5. Server Sends DHCPACK Message](#5-server-sends-dhcpack-message)
    - [6. Client Receives and Processes DHCPACK Message](#6-client-receives-and-processes-dhcpack-message)
- [Chapter 63: DHCP Messaging, Message Types, and Formats / 第 63 章：DHCP 报文、报文类型与格式](#chapter-63-dhcp-messaging-message-types-and-formats-第-63-章dhcp-报文报文类型与格式)
  - [DHCP Message Generation, Addressing, Transport, and Retransmission / DHCP 报文的生成、寻址、传输与重传](#dhcp-message-generation-addressing-transport-and-retransmission-dhcp-报文的生成寻址传输与重传)
    - [Message Generation and General Formatting / 报文生成与通用格式](#message-generation-and-general-formatting-报文生成与通用格式)
    - [Message Transport / 报文传输](#message-transport-报文传输)
    - [Retransmission of Lost Messages / 丢失报文的重传](#retransmission-of-lost-messages-丢失报文的重传)
  - [DHCP Message Format / DHCP 报文格式](#dhcp-message-format-dhcp-报文格式)
  - [DHCP Options / DHCP 选项](#dhcp-options-dhcp-选项)
    - [Options and Option Format / 选项与选项格式](#options-and-option-format-选项与选项格式)
    - [Option Categories / 选项类别](#option-categories-选项类别)
    - [Option Overloading / 选项重载](#option-overloading-选项重载)
  - [Summary of DHCP Options/BOOTP Vendor Information Fields / DHCP 选项/BOOTP 厂商信息字段汇总](#summary-of-dhcp-optionsbootp-vendor-information-fields-dhcp-选项bootp-厂商信息字段汇总)
    - [RFC 1497 Vendor Extensions / RFC 1497 厂商扩展](#rfc-1497-vendor-extensions-rfc-1497-厂商扩展)
    - [IP Layer Parameters per Host / 每主机 IP 层参数](#ip-layer-parameters-per-host-每主机-ip-层参数)
    - [IP Layer Parameters per Interface / 每接口 IP 层参数](#ip-layer-parameters-per-interface-每接口-ip-层参数)
    - [Link Layer Parameters per Interface / 每接口链路层参数](#link-layer-parameters-per-interface-每接口链路层参数)
    - [TCP Parameters / TCP 参数](#tcp-parameters-tcp-参数)
    - [Application and Service Parameters / 应用与服务参数](#application-and-service-parameters-应用与服务参数)
    - [DHCP Extensions / DHCP 扩展](#dhcp-extensions-dhcp-扩展)
- [Chapter 64: DHCP Client/Server Implementation, Features, and IPv6 Support / 第 64 章：DHCP 客户端/服务器实现、特性及 IPv6 支持](#chapter-64-dhcp-clientserver-implementation-features-and-ipv6-support-第-64-章dhcp-客户端服务器实现特性及-ipv6-支持)
  - [DHCP Server and Client Implementation and Management Issues / DHCP 服务器和客户端的实现与管理问题](#dhcp-server-and-client-implementation-and-management-issues-dhcp-服务器和客户端的实现与管理问题)
    - [DHCP Server Implementations / DHCP 服务器实现](#dhcp-server-implementations-dhcp-服务器实现)
    - [DHCP Server Software Features / DHCP 服务器软件特性](#dhcp-server-software-features-dhcp-服务器软件特性)
    - [Choosing the Number of Servers / 选择服务器数量](#choosing-the-number-of-servers-选择服务器数量)
    - [Server Placement, Setup, and Maintenance / 服务器部署位置、设置与维护](#server-placement-setup-and-maintenance-服务器部署位置设置与维护)
    - [DHCP Client Implementations / DHCP 客户端实现](#dhcp-client-implementations-dhcp-客户端实现)
  - [DHCP Message Relaying and BOOTP Relay Agents / DHCP 消息中继与 BOOTP 中继代理](#dhcp-message-relaying-and-bootp-relay-agents-dhcp-消息中继与-bootp-中继代理)
    - [BOOTP Relay Agents for DHCP / 用于 DHCP 的 BOOTP 中继代理](#bootp-relay-agents-for-dhcp-用于-dhcp-的-bootp-中继代理)
    - [DHCP Relaying Process / DHCP 中继过程](#dhcp-relaying-process-dhcp-中继过程)
  - [DHCP Autoconfiguration/Automatic Private IP Addressing (APIPA) / DHCP 自动配置/自动专用 IP 寻址 (APIPA)](#dhcp-autoconfigurationautomatic-private-ip-addressing-apipa-dhcp-自动配置自动专用-ip-寻址-apipa)
    - [APIPA Operation / APIPA 的工作原理](#apipa-operation-apipa-的工作原理)
    - [APIPA Limitations / APIPA 的局限性](#apipa-limitations-apipa-的局限性)
  - [DHCP Server Conflict Detection / DHCP 服务器冲突检测](#dhcp-server-conflict-detection-dhcp-服务器冲突检测)
  - [DHCP and BOOTP Interoperability / DHCP 与 BOOTP 的互操作性](#dhcp-and-bootp-interoperability-dhcp-与-bootp-的互操作性)
    - [BOOTP Clients Connecting to a DHCP Server / 连接到 DHCP 服务器的 BOOTP 客户端](#bootp-clients-connecting-to-a-dhcp-server-连接到-dhcp-服务器的-bootp-客户端)
    - [DHCP Clients Connecting to a BOOTP Server / 连接到 BOOTP 服务器的 DHCP 客户端](#dhcp-clients-connecting-to-a-bootp-server-连接到-bootp-服务器的-dhcp-客户端)
  - [DHCP Security Issues / DHCP 安全问题](#dhcp-security-issues-dhcp-安全问题)
    - [DHCP Security Concerns / DHCP 安全隐患](#dhcp-security-concerns-dhcp-安全隐患)
    - [DHCP Authentication / DHCP 身份验证](#dhcp-authentication-dhcp-身份验证)
  - [DHCP for IP Version 6 (DHCPv6) / 适用于 IP 第 6 版的 DHCP (DHCPv6)](#dhcp-for-ip-version-6-dhcpv6-适用于-ip-第-6-版的-dhcp-dhcpv6)
    - [Two Methods for Autoconfiguration in IPv6 / IPv6 中的两种自动配置方法](#two-methods-for-autoconfiguration-in-ipv6-ipv6-中的两种自动配置方法)
    - [DHCPv6 Operation Overview / DHCPv6 运行概述](#dhcpv6-operation-overview-dhcpv6-运行概述)
    - [DHCPv6 Message Exchanges / DHCPv6 消息交换](#dhcpv6-message-exchanges-dhcpv6-消息交换)

### List of Figures / 插图目录

- Figure 60-1: General operation of BOOTP / 图 60-1：BOOTP 的常规运行过程
- Figure 60-2: BOOTP operation / 图 60-2：BOOTP 运行过程
- Figure 60-3: BOOTP message format / 图 60-3：BOOTP 报文格式
- Figure 60-4: BOOTP Vendor-Specific Area format / 图 60-4：BOOTP 供应商特定区域格式
- Figure 60-5: BOOTP operation using a relay agent / 图 60-5：使用中继代理的 BOOTP 运行过程
- Figure 61-1: DHCP life cycle example / 图 61-1：DHCP 生命周期示例
- Figure 61-2: DHCP scope / 图 61-2：DHCP 作用域
- Figure 61-3: DHCP multiple-server non-overlapping scopes / 图 61-3：DHCP 多服务器非重叠作用域
- Figure 62-1: DHCP client finite state machine / 图 62-1：DHCP 客户端有限状态机
- Figure 62-2: DHCP lease allocation process / 图 62-2：DHCP 租约分配过程
- Figure 62-3: DHCP lease reallocation process / 图 62-3：DHCP 租约重新分配过程
- Figure 62-4: DHCP lease renewal and rebinding processes / 图 62-4：DHCP 租约续期和重新绑定过程
- Figure 62-5: DHCP parameter configuration process / 图 62-5：DHCP 参数配置过程
- Figure 63-1: DHCP message format / 图 63-1：DHCP 报文格式
- Figure 63-2: DHCP Options field format / 图 63-2：DHCP 选项字段格式
- Figure 64-1: DHCP Automatic Private IP Addressing (APIPA) / 图 64-1：DHCP 自动专用 IP 寻址 (APIPA)

---
# Part III-3: Host Configuration and TCP/IP Host Configuration Protocols / 第 III-3 部分：主机配置与 TCP/IP 主机配置协议

Each host that is placed on a network or internetwork must be set up and configured before it can be used. Configuration ensures that the host functions properly and that it is told the parameters needed for it to successfully communicate with other hosts and devices. In the good old days, administrators would manually set up each host as it was added to the network, and they would also manually make changes to the configuration as required.

> 每台接入网络或互联网络的主机在使用之前都必须进行设置和配置。配置确保主机能够正常运行，并告知主机与其他主机和设备成功通信所需的参数。在过去，每当有新主机加入网络时，管理员都会手动对其进行设置，并在需要时手动更改配置。

Modern networks, however, are very large, and manual configuration of hosts is a time-consuming chore. Furthermore, we often need features that only automated configuration can provide, particularly for special hosts that have no internal storage. It is for these reasons that host configuration protocols were developed.

> 然而，现代网络规模非常庞大，手动配置主机是一项耗时的繁琐工作。此外，我们经常需要只有自动配置才能提供的功能，尤其是对于没有内部存储的特殊主机而言。正是出于这些原因，主机配置协议应运而生。

This part includes six chapters that describe the concepts behind host configuration protocols and then illustrate the operation of two of the most important ones in use today. The first chapter is an overview of host configuration concepts and issues, which will help you understand why these protocols are so important. In the second chapter, I describe the TCP/IP Bootstrap Protocol (BOOTP), the first truly capable automated configuration tool for Internet Protocol (IP) hosts.

> 本部分包含六章内容，阐述主机配置协议背后的概念，并说明当今最常用的两种主机配置协议的运行机制。第一章概述主机配置的概念和问题，帮助您理解这些协议为何如此重要。在第二章中，我将介绍 TCP/IP 引导协议（BOOTP），它是第一个真正功能强大的互联网协议（IP）主机自动配置工具。

The remaining chapters in this part cover BOOTP’s successor, the feature-filled Dynamic Host Configuration Protocol (DHCP). The third chapter introduces DHCP and talks about the different ways DHCP can assign addresses, with a focus on dynamic addressing. The fourth chapter discusses how DHCP operates, including a look at configuration parameter management and the procedures for allocating addresses and managing those allocations. The fifth chapter describes DHCP messaging and illustrates the DHCP message format. The final chapter details DHCP clients and servers, looks at special features and issues with DHCP, and describes DHCP changes to support the new IP version 6 (IPv6).

> 本部分的其余章节介绍 BOOTP 的继任者——功能丰富的动态主机配置协议（DHCP）。第三章介绍 DHCP，并讨论 DHCP 分配地址的不同方式，重点关注动态寻址。第四章探讨 DHCP 的运行方式，包括配置参数管理以及分配地址和管理这些分配的过程。第五章描述 DHCP 报文交换机制，并展示 DHCP 报文格式。最后一章详细介绍 DHCP 客户端和服务器，探讨 DHCP 的特殊功能和相关问题，并说明为支持新版 IP 第 6 版（IPv6）而对 DHCP 所做的变更。

Technically, the very first host configuration protocol for TCP/IP was the Reverse Address Resolution Protocol (RARP). RARP is a simple, crude protocol that allows very basic host configuration to be performed, but little else. RARP is very different from BOOTP and DHCP, not only because of its more limited capabilities, but because it operates between layers 2 and 3, like the Address Resolution Protocol (ARP) on which it is based. It is therefore covered in Part II-2, which also describes ARP.

> 从技术上讲，TCP/IP 的第一个主机配置协议是反向地址解析协议（RARP）。RARP 是一种简单、粗糙的协议，只能执行非常基础的主机配置，几乎无法完成其他任务。RARP 与 BOOTP 和 DHCP 截然不同，不仅因为它的功能更加有限，还因为它像其所基于的地址解析协议（ARP）一样运行在第 2 层和第 3 层之间。因此，它放在第 II-2 部分中与 ARP 一并介绍。

# Chapter 59: Host Configuration Concepts, Issues, and Motivation / 第 59 章：主机配置的概念、问题与动机

Putting a host on an internetwork requires that certain setup and configuration procedures be followed. Hardware must be selected and set up, and software must be chosen and installed on the hardware. Once the software is set up, we aren’t finished, however. We must also perform other configuration tasks that tell the software how we want it to operate and give it certain parameters, so it knows its role on the network and how to function.

> 将主机接入互联网络需要遵循一定的设置和配置步骤。必须选择并安装好硬件，然后在硬件上选择并安装软件。然而，软件安装完成后，工作并未结束。我们还必须执行其他配置任务，告诉软件我们希望它如何运行，并为它提供某些参数，使其了解自己在网络中的角色以及如何工作。

In this brief chapter, I discuss the purpose of host configuration, the problems associated with it, and host configuration protocols.

> 在这个简短的章节中，我将讨论主机配置的目的、与之相关的问题以及主机配置协议。

## The Purpose of Host Configuration / 主机配置的目的

Probably the most important configuration task that must be performed for each host on an internetwork is to give it an identity, in the form of an address that is unique to it alone. In TCP/IP networks, each device must be given an IP address. Hosts also often require other parameters to ensure that they operate properly. For a TCP/IP network, we might want to tell each host some of the following:

> 对于互联网络上的每台主机而言，最重要的配置任务或许就是赋予它一个身份标识，其形式是仅属于它自己的唯一地址。在 TCP/IP 网络中，每台设备都必须分配一个 IP 地址。主机通常还需要其他参数以确保正常运行。对于 TCP/IP 网络，我们可能需要告知每台主机以下部分信息：

- The address of a default router on the local network

> - 本地网络上默认路由器的地址

- The network mask the host should use

> - 主机应使用的网络掩码

- The addresses of servers providing particular services to the host, such as a mail server or a Domain Name System (DNS) name server

> - 为主机提供特定服务的服务器地址，例如邮件服务器或域名系统（DNS）名称服务器

- The maximum transmission unit (MTU) of the local network (see Chapter 22)

> - 本地网络的最大传输单元（MTU）（见第 22 章）

- What Time to Live (TTL) value to use for IP datagrams (see Chapter 21)

> - IP 数据报应使用的生存时间（TTL）值（见第 21 章）

There may be a lot more information that must be relayed to the host. Dozens of different parameters must be set up for certain networks. Many of these may be common to all the machines on a network, but IP addresses must be unique. The administrator must therefore ensure that each IP address is assigned to only one computer, even as machines are added to and removed from the network.

> 可能还有更多信息需要传递给主机。对于某些网络，必须设置数十个不同的参数。其中许多参数可能是网络上所有机器共用的，但 IP 地址必须是唯一的。因此，即使不断有机器加入或移出网络，管理员也必须确保每个 IP 地址只分配给一台计算机。

## The Problems with Manual Host Configuration / 手动主机配置的问题

If you’re an administrator in charge of a small local area network (LAN) with ten hosts, performing setup and configuration is simple. For each host, you set up the hardware, install the software, and then configure the software. Even making changes and keeping track of IP addresses wouldn’t be a big deal; a single sheet of paper would suffice. However, what happens when your network has a hundred computers, or a thousand computers, or even ten thousand?

> 如果您是负责一个只有 10 台主机的小型局域网（LAN）的管理员，执行设置和配置非常简单。对于每台主机，您只需设置硬件、安装软件，然后配置软件即可。即使进行更改和跟踪 IP 地址也没什么大不了的，一张纸就足够记录。然而，当您的网络有 100 台、1,000 台甚至 10,000 台计算机时，情况又会如何呢？

As the size of the network grows, the work needed for manual configuration grows with it. And while initial hardware setup may be time-consuming, at least it is done mainly when the host is first set up, and rarely changed thereafter. This is not the case with configuration parameters. If the address of the local router changes on a network with a thousand hosts, do you really want to go to each host to edit a configuration file?

> 随着网络规模的扩大，手动配置所需的工作量也随之增加。尽管最初的硬件设置可能很耗时，但至少它主要在主机首次设置时完成，此后很少更改。配置参数却并非如此。如果一个拥有 1,000 台主机的网络中本地路由器的地址发生了变化，您真的愿意逐台走到每台主机前去编辑配置文件吗？

The drudge work associated with manual configuration is significant, but the problems go well beyond the inefficiency issue. There are situations where manual configuration is not just inconvenient, but is actually impossible:

> 手动配置带来的繁琐工作量非常巨大，但问题远远不止效率低下。在某些情况下，手动配置不仅不方便，甚至根本无法实现：

- **Remote Configuration** An administrator cannot be everywhere; modern networks can span cities or nations. Unless we want to train every user on how to configure network hosts, we must use an automated protocol.

> - **远程配置** 管理员不可能无处不在；现代网络可能横跨城市甚至国家。除非我们愿意培训每位用户如何配置网络主机，否则我们必须使用自动配置协议。

- **Mobile Device Configuration** IP was designed when computers were large and attached to each other using heavy cables; today, we have computers that fit in a shirt pocket and communicate using radio waves. IP addresses must be assigned based on the network to which they are attached, and this makes reconfiguration required when a device is moved. This is not conducive to manual configuration at all.

> - **移动设备配置** IP 设计之初，计算机体积庞大，并通过粗重的电缆彼此连接；而如今，我们拥有可以放进衬衫口袋、通过无线电波进行通信的计算机。IP 地址必须根据设备所连接的网络进行分配，这就要求设备在移动时重新配置。这种情况根本不利于手动配置。

- **Dumb Host Configuration** Most of the hosts we use today are full-fledged computers, with their own internal storage. We can assign such a device an address by entering it into a file that the device reads when it starts up. There are certain devices, however, that do not include any form of storage. Since they are mass-produced, they are all identical and cannot have individualized parameters stored within them. Such a device relies on a configuration protocol to learn what it needs to function on a network—especially including its individual identity.

> - **哑主机配置** 我们今天使用的大多数主机都是功能完整的计算机，拥有自己的内部存储。我们可以通过将地址写入设备启动时读取的文件中来为其分配地址。然而，有些设备不包含任何形式的存储。由于它们是批量生产的，彼此完全相同，无法在内部存储个性化的参数。此类设备必须依赖配置协议来获取其在网络上运行所需的信息——尤其是其独立的身份标识。

- **Address Sharing** The proliferation of devices attached to the global Internet has led to a situation where IP addresses must be carefully managed to ensure that they are not wasted on devices that aren’t using them. Some organizations even find themselves with more potential hosts than they have addresses. A host configuration protocol can allow an address to be automatically assigned to a host when needed, and then have that address returned to a common pool for reuse when the host leaves the network. This permits addresses to be shared and reduces the need for more address space.

> - **地址共享** 接入全球互联网的设备数量激增，导致我们必须仔细管理 IP 地址，以确保它们不会浪费在未使用的设备上。有些组织甚至发现潜在主机的数量超过了拥有的地址数量。主机配置协议可以在需要时自动将地址分配给主机，并在主机离开网络时将该地址回收至公共地址池以供复用。这使得地址可以被共享，从而减少了对更多地址空间的需求。

## Automating the Process: Host Configuration Protocols / 自动化流程：主机配置协议

Even though most of us don’t have robots that can automate the hardware portions of the setup and configuration job, we can employ tools that will make the rest of the job easier. This includes the use of special host configuration protocols. These protocols allow hosts to be automatically configured when they are set up and to have additional parameters assigned when needed.

> 尽管我们大多数人没有机器人来自动完成设置和配置工作中的硬件部分，但我们可以利用工具来简化其余工作。这包括使用专门的主机配置协议。这些协议允许主机在设置时自动完成配置，并在需要时分配额外的参数。

Host configuration protocols generally function by having a host send a request for an address and other parameters, which is satisfied by a response from a server. The information in the response is used by the client to set its address, identify a local router, and perform other necessary setup so it can communicate.

> 主机配置协议通常的工作方式是：由主机发送请求以获取地址和其他参数，然后由服务器返回响应来满足该请求。客户端利用响应中的信息来设置自己的地址、识别本地路由器，并执行其他必要的设置以便进行通信。

The use of an automated protocol solves all of the problems associated with manual configuration. We can configure devices remotely, rather than needing to walk to each one. We can instantly assign a valid address to mobile devices. We can have dumb hosts boot up and obtain the information they need to operate. Finally, we can maintain a pool of addresses that is shared by a group of hosts.

> 使用自动配置协议解决了与手动配置相关的所有问题。我们可以远程配置设备，而不必走到每台设备前操作。我们可以立即为移动设备分配有效的地址。我们可以让哑主机启动并获取运行所需的信息。最后，我们可以维护一个供一组主机共享的地址池。

> **[Key Concept / 核心概念]** Host configuration protocols enable administrators to set up hosts so that they can automatically determine their address and other key parameters. They are useful not only because of the effort they save over manual configuration, but because they enable the automatic setup of remote, storageless, or mobile devices.
>
> 主机配置协议使管理员能够将主机设置为自动确定其地址和其他关键参数。它们之所以有用，不仅在于相比手动配置节省了大量精力，更在于它们能够实现远程设备、无存储设备或移动设备的自动设置。

## The Role of Host Configuration Protocols in TCP/IP / 主机配置协议在 TCP/IP 中的作用

You might find it strange that host configuration protocols would exist in the lofty heights of the application layer. It certainly sounds like host configuration is a function related more to the network layer, where internetwork addresses such as IP addresses function. In fact, some host configuration protocols, like the rudimentary Reverse Address Resolution Protocol (RARP, discussed in Chapter 14), do exist down at that level.

> 您可能会觉得奇怪，主机配置协议竟然位于高高在上的应用层。听起来主机配置似乎更像是与网络层相关的功能，因为 IP 地址等互联网络地址就是在网络层发挥作用的。事实上，某些主机配置协议——例如基础的反向地址解析协议（RARP，见第 14 章）——确实位于较低的层次。

However, there are advantages to having host configuration protocols reside at higher levels. A major one is that the operation of the protocol does not depend on the hardware on which it runs, making it more universal. Another is being able to convey host configuration messages between networks, which is not possible with a low-level protocol operating on the local network.

> 然而，将主机配置协议放在较高层次具有诸多优势。一个主要优势是，协议的运行不依赖于其所运行的硬件，从而使其更加通用。另一个优势是能够在不同网络之间传递主机配置消息，这是仅在本地网络上运行的底层协议所无法做到的。

# Chapter 60: TCP/IP Bootstrap Protocol (BOOTP) / 第 60 章：TCP/IP 引导协议（BOOTP）

Before a device on a TCP/IP network can effectively communicate, it needs to know its IP address. While a conventional network host can read this information from its internal disk, some devices have no storage, so they do not have this luxury. They need help from another device on the network to provide them with an IP address and the other information and/or software they need to become active Internet Protocol (IP) hosts. This problem of getting a new machine up and running is commonly called bootstrapping, and to provide this capability to IP hosts, the TCP/IP Bootstrap Protocol (BOOTP) was created.

> 在 TCP/IP 网络上的设备能够有效通信之前，它需要知道自己的 IP 地址。虽然常规的网络主机可以从内部磁盘读取这些信息，但某些设备没有存储空间，因此无法享受这种便利。它们需要网络上另一台设备的帮助，为它们提供 IP 地址以及成为活跃互联网协议（IP）主机所需的其他信息和/或软件。这种让新机器启动并运行起来的问题通常称为“引导”（bootstrapping），为了向 IP 主机提供这种能力，TCP/IP 引导协议（BOOTP）应运而生。

In this chapter, I provide a detailed look at BOOTP. I begin with an overview and history of the protocol and a look at the standards that define it. I then discuss the general client/server nature of BOOTP and how addressing is done in communication between the client and the server. I describe the operation of BOOTP step by step and illustrate the format of BOOTP messages. I conclude with a description of BOOTP vendor extensions, which are used to allow the information sent in BOOTP messages to be customized, and a discussion of BOOTP relay agents, which allow the protocol to operate even when the BOOTP server and client are on different networks.

> 在本章中，我将详细介绍 BOOTP。首先概述该协议的历史及其相关定义标准。接着讨论 BOOTP 常规的客户端/服务器特性，以及客户端与服务器通信时的寻址方式。然后我将逐步描述 BOOTP 的运行过程，并展示 BOOTP 报文格式。最后，我将介绍用于自定义 BOOTP 报文所携带信息的 BOOTP 供应商扩展，并探讨即使在 BOOTP 服务器和客户端位于不同网络时仍能让该协议运行的 BOOTP 中继代理。

> **[Related Information / 相关信息]** BOOTP was the predecessor of the Dynamic Host Configuration Protocol (DHCP). DHCP was built to be substantially compatible with BOOTP, and so the two protocols have a fair degree of commonality. To avoid duplication, certain information has been included only in the following chapters about DHCP (with references to this chapter where appropriate). On the other hand, some of the historical background information behind features like vendor information extensions and relay agents, which were first developed for BOOTP and adopted by DHCP, is in this chapter and referenced from the DHCP chapters. If you plan to read about DHCP as well as BOOTP, I recommend reading this section first. If you don’t plan to read up on DHCP, you may wish to check the discussion of DHCP/BOOTP interoperability in Chapter 64.
>
> BOOTP 是动态主机配置协议（DHCP）的前身。DHCP 的设计旨在与 BOOTP 保持高度兼容，因此这两种协议具有相当多的共同点。为避免重复，某些信息仅包含在后续有关 DHCP 的章节中（并在适当位置引用本章）。另一方面，对于供应商信息扩展和中继代理等最初为 BOOTP 开发并被 DHCP 采纳的功能，其部分历史背景信息保留在本章中，供 DHCP 章节引用。如果您计划同时了解 DHCP 和 BOOTP，建议先阅读本部分内容。如果您不打算深入阅读 DHCP，可以查阅第 64 章中关于 DHCP/BOOTP 互操作性的讨论。

## BOOTP Overview, History, and Standards / BOOTP 概述、历史与标准

The TCP/IP protocol suite has been with us for over two decades, and the problem of how to automate the configuration of parameters on IP hosts has been around almost as long. Back in the early 1980s, networks were small and relatively simple, so manual configuration wasn’t that difficult. Automated host configuration was primarily needed because it was the only way to configure devices like diskless workstations.

> TCP/IP 协议族已经伴随我们二十多年了，如何自动配置 IP 主机参数的问题也存在了几乎同样长的时间。早在 20 世纪 80 年代初，网络规模小且相对简单，因此手动配置并不算困难。当时之所以需要自动主机配置，主要是因为这是配置无盘工作站等设备的唯一途径。

As I discussed in Chapter 59, without a form of internal storage, a device must rely on someone or something to tell it “who it is” (its address) and how to function each time it is powered up. When a device like this is turned on, it is in a difficult position: It needs to use IP to communicate with another device that will tell it how to communicate using IP! This process, called bootstrapping or booting, comes from an analogy to a person “pulling himself up using his own bootstraps.” You’ve likely encountered this term before, if at no other time then when some tech support person has told you to “reboot” your computer.

> 正如我在第 59 章中讨论的那样，如果没有某种形式的内部存储，设备每次加电时都必须依赖某人或某物来告诉它“自己是谁”（即它的地址）以及如何运行。当此类设备开机时，它面临一个棘手的处境：它需要使用 IP 与另一台设备通信，以便那台设备告诉它如何使用 IP 进行通信！这个过程称为引导（bootstrapping）或启动（booting），其说法源自“拉着自己的鞋带把自己提起来”的比喻。您以前很可能遇到过这个词，即便在其他时候没见过，技术支持人员肯定也曾经让您“重启”（reboot）过计算机。

### BOOTP: Correcting the Weaknesses of RARP / BOOTP：弥补 RARP 的不足

The Reverse Address Resolution Protocol (RARP) was the first attempt to resolve this bootstrap problem. Created in 1984, RARP is a direct adaptation of the low-level Address Resolution Protocol (ARP) that binds IP addresses to link-layer hardware addresses (see Chapter 13). RARP is capable of providing a diskless device with its IP address, using a simple client/server exchange of a request and reply between a host and an RARP server.

> 反向地址解析协议（RARP）是解决这一引导问题的首次尝试。RARP 创建于 1984 年，直接改编自将 IP 地址绑定到链路层硬件地址的底层地址解析协议（ARP）（见第 13 章）。RARP 能够通过主机与 RARP 服务器之间简单的客户端/服务器请求与应答交互，为无盘设备提供其 IP 地址。

The difficulty with RARP is that it has so many limitations. It operates at a fairly low level using hardware broadcasts, so it requires adjustments for different hardware types. An RARP server is also required on every physical network to respond to layer 2 broadcasts. Each RARP server must have address assignments manually provided by an administrator. And perhaps worst of all, RARP provides only an IP address to a host and none of the other information a host may need. (I describe these issues in detail in Chapter 14.)

> RARP 的难点在于它有太多的局限性。它在相当低的层次上使用硬件广播进行操作，因此需要针对不同的硬件类型进行调整。此外，每个物理网络上都需要部署一台 RARP 服务器来响应第 2 层广播。每台 RARP 服务器的地址分配都必须由管理员手动提供。或许最糟糕的是，RARP 只向主机提供一个 IP 地址，而不提供主机可能需要的任何其他信息。（我在第 14 章中详细描述了这些问题。）

RARP clearly wasn’t sufficient for the host configuration needs of TCP/IP. To support both diskless hosts and other situations where the benefits of autoconfiguration were required, BOOTP was created. BOOTP was standardized in RFC 951, published in September 1985. This relatively straightforward protocol was designed specifically to address the shortcomings of RARP:

> RARP 显然无法满足 TCP/IP 的主机配置需求。为了同时支持无盘主机以及其他需要自动配置优势的场景，BOOTP 诞生了。BOOTP 在 1985 年 9 月发布的 RFC 951 中实现标准化。这个相对简单的协议专门设计用于解决 RARP 的缺点：

- BOOTP is still based on a client/server exchange, but is implemented as a higher-layer software protocol, using the User Datagram Protocol (UDP) for message transport (see Chapter 44). It is not dependent on the particular hardware of the network as RARP is.

> - BOOTP 仍然基于客户端/服务器交互，但它作为更高层的软件协议实现，使用用户数据报协议（UDP）进行报文传输（见第 44 章）。它不像 RARP 那样依赖于特定的网络硬件。

- It supports sending additional configuration information to a client beyond just an IP address. This extra information can usually be sent in one message for efficiency.

> - 它支持在 IP 地址之外向客户端发送额外的配置信息。为了提高效率，这些额外信息通常可以在一条报文中发送。

- It can handle having the client and server on different networks of an internetwork. This allows the administration of the server providing IP addresses to be more centralized, saving money as well as administrative time and hassle.

> - 它能够处理客户端和服务器位于互联网络中不同网络上的情况。这使得提供 IP 地址的服务器的管理可以更加集中，从而节省资金以及管理时间和精力。

It should be noted that, even though the name of BOOTP implies that it defines everything needed for a storageless device to boot, this isn’t really the case. As the BOOTP standard itself describes, bootstrapping generally requires two phases. In the first, the client is provided with an address and other parameters. In the second, the client downloads software, such as an operating system and drivers, that let it function on the network and perform other tasks. BOOTP really deals with only the first of these phases: address assignment and configuration. The second is assumed to take place using a simple file transfer protocol like the Trivial File Transfer Protocol (TFTP, discussed in Chapter 73).

> 应当指出的是，尽管 BOOTP 的名称暗示它定义了无存储设备启动所需的一切，但事实并非如此。正如 BOOTP 标准本身所描述的那样，引导通常需要两个阶段。在第一阶段，向客户端提供地址和其他参数。在第二阶段，客户端下载操作系统和驱动程序等软件，使其能够在网络上运行并执行其他任务。BOOTP 实际上只处理其中的第一阶段：地址分配和配置。第二阶段假定使用诸如简单文件传输协议（TFTP，见第 73 章）之类的简单文件传输协议来完成。

> **[Key Concept / 核心概念]** The first widely used host configuration protocol for TCP/IP was the Boot Protocol (BOOTP). It was created specifically to enable host configuration while addressing many of the weaknesses of RARP. BOOTP is intended to be used as the first phase of a two-phase boot procedure for storageless devices. After obtaining an IP address and other configuration parameters using BOOTP, the device employs a protocol such as TFTP to download software necessary to function on the network.
>
> TCP/IP 第一个广泛使用的主机配置协议是引导协议（BOOTP）。它专门用于实现主机配置，同时解决了 RARP 的许多弱点。BOOTP 旨在作为无存储设备两阶段启动过程的第一阶段。在使用 BOOTP 获取 IP 地址和其他配置参数后，设备会使用 TFTP 等协议下载在网络上运行所需的软件。

### Vendor-Specific Parameters / 供应商特定参数

One smart decision made when BOOTP was created was the inclusion of a vendor-specific area. This was intended to provide a place where hardware vendors could define parameters relevant to their own products. As the complexity of TCP/IP increased, it was realized that this field could be used to define a method of communicating certain parameters that were commonly needed by IP hosts, and were in fact vendor-independent. This was first proposed in RFC 1048, “BOOTP Vendor Information Extensions,” published in February 1988.

> 创建 BOOTP 时做出的一个明智决定是包含了一个供应商特定区域（vendor-specific area）。这旨在为硬件供应商提供一个定义与其自身产品相关参数的位置。随着 TCP/IP 复杂性的增加，人们意识到该字段可以用来定义一种传递某些参数的方法，这些参数是 IP 主机普遍需要的，并且实际上与供应商无关。这一想法最初在 1988 年 2 月发布的 RFC 1048《BOOTP 供应商信息扩展》（BOOTP Vendor Information Extensions）中提出。

The fact that BOOTP can be used to provide information to a client beyond just an IP address makes it useful even in cases where a device already knows its address. BOOTP can be used to send parameters that the administrator wants all hosts to have, to ensure that they use the network in a consistent manner. Also, in the case of devices that do have local storage (and therefore do not need BOOTP to get an IP address), BOOTP can still be used to let these devices get the name of a boot file for phase two of bootstrapping, in which the client downloads software.

> BOOTP 不仅能提供 IP 地址，还能向客户端提供其他信息，这一事实使其在设备已经知道自己地址的情况下依然非常有用。BOOTP 可用于发送管理员希望所有主机都具备的参数，以确保它们以一致的方式使用网络。此外，对于确实具有本地存储（因此不需要通过 BOOTP 获取 IP 地址）的设备，BOOTP 仍可用于让这些设备获取引导第二阶段所需的引导文件名，以便客户端下载软件。

### Changes to BOOTP and the Development of DHCP / BOOTP 的演变与 DHCP 的发展

BOOTP was the TCP/IP host configuration protocol of choice from the mid-1980s through the end of the 1990s. The vendor extensions introduced in RFC 1048 were popular, and over the years, additional vendor extensions were defined. RFC 1048 was replaced by RFCs 1084, 1395, and 1497 in succession.

> 从 20 世纪 80 年代中期到 90 年代末，BOOTP 一直是 TCP/IP 主机配置协议的首选。RFC 1048 中引入的供应商扩展大受欢迎，多年来又定义了许多额外的供应商扩展。RFC 1048 随后依次被 RFC 1084、1395 和 1497 所取代。

Some confusion also resulted over the years in how some sections of RFC 951 should be interpreted and how certain features of BOOTP work. RFC 1542, “Clarifications and Extensions for the Bootstrap Protocol,” was published in October 1993 to address this and also to make some slight changes to the protocol’s operation. (RFC 1542 is actually a correction of the nearly identical RFC 1532, which had some small errors.)

> 多年来，人们对于如何解释 RFC 951 中的某些章节以及 BOOTP 的某些功能如何工作也产生了一些困惑。1993 年 10 月发布的 RFC 1542《引导协议的澄清与扩展》（Clarifications and Extensions for the Bootstrap Protocol）正是为了解决这些问题，同时对协议的运行方式做了一些细微调整。（RFC 1542 实际上是对几乎相同的 RFC 1532 的修正，后者存在一些小错误。）

While BOOTP was obviously quite successful, it also had certain weaknesses. One of the most important of these was the lack of support for dynamic address assignment. The need for dynamic assignment became much more pronounced when the Internet really started to take off in the late 1990s. This led directly to the development of the Dynamic Host Configuration Protocol (DHCP).

> 尽管 BOOTP 显然非常成功，但它也有一定的弱点。其中最重要的一点是缺乏对动态地址分配的支持。当互联网在 20 世纪 90 年代末真正开始腾飞时，对动态分配的需求变得尤为迫切。这直接促成了动态主机配置协议（DHCP）的发展。

While DHCP replaced BOOTP as the TCP/IP host configuration protocol of choice, it would be inaccurate to say that BOOTP is gone. It is still used to this day in some networks. Furthermore, DHCP was based directly on BOOTP, and they share many attributes, including a common message format. BOOTP vendor extensions were used as the basis for DHCP options, which work in the same way but include extra capabilities. In fact, the successor to RFC 1497 is RFC 1533, which officially merges BOOTP vendor extensions and DHCP options into the same standard.

> 尽管 DHCP 取代了 BOOTP 成为首选的 TCP/IP 主机配置协议，但说 BOOTP 已经消失是不准确的。时至今日，它仍在一些网络中使用。此外，DHCP 直接基于 BOOTP 构建，两者共享许多属性，包括通用的报文格式。BOOTP 供应商扩展被用作 DHCP 选项的基础，两者工作方式相同，只是 DHCP 选项包含更多功能。事实上，RFC 1497 的继任者 RFC 1533 已正式将 BOOTP 供应商扩展和 DHCP 选项合并到了同一个标准中。

## BOOTP Client/Server Messaging and Addressing / BOOTP 客户端/服务器报文交互与寻址

While BOOTP can be used for a variety of devices, one of the primary motives behind its creation was to provide a way to automatically configure “dumb” devices that have no storage. Most of these devices are relatively limited in their capabilities, so requiring them to support a fancy boot protocol would not make sense. BOOTP is thus an uncomplicated protocol, which accomplishes host configuration without a lot of complicated concepts or implementation requirements.

> 虽然 BOOTP 可用于多种设备，但创建它的主要动机之一是提供一种自动配置无存储“哑”设备的方法。这些设备大多功能相对有限，因此要求它们支持复杂的引导协议是没有意义的。因此，BOOTP 是一种并不复杂的协议，它无需大量复杂的概念或实现要求即可完成主机配置。

Like so many other TCP/IP protocols, BOOTP is client/server in nature. The operation of the protocol consists of a single exchange of messages between a BOOTP client and a BOOTP server. A BOOTP client can be any type of device that needs to be configured. A BOOTP server is a network device that has been specially set up to respond to BOOTP client requests, and has been programmed with addressing and other information it can provide to clients when required.

> 与许多其他 TCP/IP 协议一样，BOOTP 本质上是一种客户端/服务器协议。该协议的运行由 BOOTP 客户端和 BOOTP 服务器之间的单次报文交互组成。BOOTP 客户端可以是任何需要配置的设备。BOOTP 服务器则是专门设置用于响应 BOOTP 客户端请求的网络设备，它预先配置了地址及其他信息，可在需要时提供给客户端。

The BOOTP server maintains a special set of information about the clients it serves. One key part of this is a table that maps the hardware (layer 2, the data link layer) addresses of each client to an assigned IP address for that device. The client specifies its hardware address in its request, and the server uses that address to look up the client’s IP address and return it to the client. (Other techniques can also be used, but a mapping table is most common.)

> BOOTP 服务器维护着关于其所服务客户端的一组特殊信息。其中一个关键部分是一张映射表，它将每个客户端的硬件地址（第 2 层，数据链路层）映射到为该设备分配的 IP 地址。客户端在请求中指定自己的硬件地址，服务器则使用该地址查找客户端的 IP 地址并将其返回给客户端。（也可以使用其他技术，但映射表最为常见。）

### BOOTP Messaging and Transport / BOOTP 报文与传输

BOOTP messaging uses UDP as its layer 4 transport protocol, for a couple of reasons:

> BOOTP 报文交互使用 UDP 作为其第 4 层传输协议，原因如下：

- UDP is a lot less complex than the other layer 4 transport protocol, the Transmission Control Protocol (TCP), and is ideal for simple request/reply protocols like BOOTP.

> - UDP 比另一种第 4 层传输协议——传输控制协议（TCP）——简单得多，非常适合像 BOOTP 这样简单的请求/应答协议。

- Since the client obviously doesn’t know the address of a BOOTP server, the request is broadcast on its local network. UDP supports broadcasts; TCP does not.

> - 由于客户端显然不知道 BOOTP 服务器的地址，因此请求是在其本地网络上广播发送的。UDP 支持广播，而 TCP 不支持。

UDP uses a special well-known (reserved) port number for BOOTP servers: UDP port 67. BOOTP servers listen on port 67 for these broadcast BOOTP requests sent by clients. After processing the request, the server sends a reply back to the client. How this is handled depends on whether or not the client knows its own address.

> UDP 为 BOOTP 服务器分配了一个特殊的知名（保留）端口号：UDP 端口 67。BOOTP 服务器在端口 67 上侦听客户端发出的广播 BOOTP 请求。处理完请求后，服务器向客户端发回响应。具体如何处理取决于客户端是否知道自己的地址。

BOOTP is often used to provide an IP address to a client that doesn’t know its address. This is sometimes called a chicken-and-egg problem, because it represents a loop of sorts like the old conundrum of which came first, the chicken or the egg? To resolve this dilemma, the BOOTP server has two choices. If the operating system supports it, the server can use the client’s hardware address to create an ARP entry for the device, and then use a layer 2 unicast to deliver the reply. Otherwise, it must send the reply as a broadcast as well on the local network.

> BOOTP 常用于向不知道自己地址的客户端提供 IP 地址。这有时被称为“先有鸡还是先有蛋”的问题，因为它代表了一种类似于古老谜题的循环。为了解决这一困境，BOOTP 服务器有两种选择。如果操作系统支持，服务器可以使用客户端的硬件地址为该设备创建一个 ARP 表项，然后使用第 2 层单播来发送响应。否则，它也必须将响应作为广播在本地网络上发送。

However, in the case where the BOOTP client already knows its own address, that address can be used by the BOOTP server to send back its reply directly.

> 然而，如果 BOOTP 客户端已经知道自己的地址，BOOTP 服务器就可以直接使用该地址将响应发回给客户端。

### BOOTP Use of Broadcasts and Ports / BOOTP 对广播和端口的使用

The fact that BOOTP servers may need to broadcast back to the client necessitates a bit of a change from the way most TCP/IP protocols use client ports. Recall that normally, the client in a client/server transaction using UDP or TCP generates a temporary, or ephemeral, port number that it uses as the source port in its request. The server sends the reply back to the client’s IP address using that ephemeral port number.

> BOOTP 服务器可能需要向客户端广播响应，这一事实使得它在使用客户端端口的方式上与大多数 TCP/IP 协议略有不同。回想一下，在使用 UDP 或 TCP 的客户端/服务器事务中，客户端通常会生成一个临时（ephemeral）端口号，将其用作请求中的源端口。服务器则使用该临时端口号将响应发回客户端的 IP 地址。

Ephemeral port numbers must be unique for a particular IP address, but may not necessarily be unique across all the devices on a network. For example, Device A may be using ephemeral port number 1248 for an HTTP request to a web server, while Device B may be using port number 1248 on its TCP/IP stack to send a Domain Name System (DNS) request. Since the server in BOOTP is broadcasting, it is not targeting a particular device with a unicast transmission. This means it cannot safely send to an ephemeral port number. This is because some other device on the network may have selected the same ephemeral port number for some other transaction and may mistake the BOOTP server’s response as being intended for itself. To avoid this problem, another well-known port number is used just for BOOTP clients: UDP port 68. Clients listen on this port for broadcast or unicast transmissions; devices that have not sent a BOOTP request will ignore it. This dual-broadcast BOOTP communication process is illustrated in Figure 60-1.

> 临时端口号在特定的 IP 地址上必须是唯一的，但在网络中的所有设备上不一定唯一。例如，设备 A 可能正在使用临时端口号 1248 向 Web 服务器发送 HTTP 请求，而设备 B 可能在其 TCP/IP 协议栈上使用端口号 1248 发送域名系统（DNS）请求。由于 BOOTP 中的服务器采用广播方式发送，它并不是通过单播传输指向某个特定设备。这意味着它不能安全地向临时端口号发送响应，因为网络上的其他某台设备可能正好为其他事务选择了相同的临时端口号，从而误将 BOOTP 服务器的响应当作发给自己的报文。为避免这一问题，系统专门为 BOOTP 客户端分配了另一个知名端口号：UDP 端口 68。客户端在此端口上侦听广播或单播传输；未发送过 BOOTP 请求的设备则会将其忽略。图 60-1 展示了这种双向广播的 BOOTP 通信过程。

![Figure 60-1: General operation of BOOTP / 图 60-1：BOOTP 的常规运行过程](images/fig_60_1.png)

> **[Key Concept / 核心概念]** BOOTP is a relatively simple client/server protocol that relies on broadcasts to permit communication with devices that do not have an assigned IP address. In this example, Device A is trying to determine its IP address and other parameters. It broadcasts a BOOTP request on the local network using UDP port 67 and then listens for a reply on port 68. Device D is configured as a BOOTP server and listens on this port. When it receives the request, it sends a broadcast on port 68 telling Device A what its IP address is. A BOOTP client uses broadcasts to send its requests to any listening BOOTP server. In most cases, the BOOTP client device does not know its own IP address when it uses the protocol. For this reason, a BOOTP server will also typically use broadcast in sending its reply, to be sure it reaches the client.
>
> BOOTP 是一种相对简单的客户端/服务器协议，它依赖广播来与尚未分配 IP 地址的设备进行通信。在此示例中，设备 A 试图确定自己的 IP 地址和其他参数。它通过 UDP 端口 67 在本地网络上广播 BOOTP 请求，然后在端口 68 上侦听响应。设备 D 被配置为 BOOTP 服务器并在此端口（67）上侦听。收到请求后，它在端口 68 上发送广播，告知设备 A 其 IP 地址是什么。BOOTP 客户端使用广播将其请求发送给任何正在侦听的 BOOTP 服务器。在大多数情况下，BOOTP 客户端设备使用该协议时并不知道自己的 IP 地址。因此，BOOTP 服务器通常也会在发送响应时使用广播，以确保响应能够到达客户端。

### Retransmission of Lost Messages / 丢失报文的重传

The drawback of the simplicity of using UDP for BOOTP messaging is that UDP is unreliable, which means a BOOTP request might be lost before it gets to the server, or the server’s response may not get back to the client. Like many other protocols using UDP, BOOTP clients take care of this by using a retransmission timer. If after a certain period of time the client has not received a response, it resends its request.

> 使用 UDP 进行 BOOTP 报文交互固然简单，但其缺点是 UDP 是不可靠的，这意味着 BOOTP 请求可能在到达服务器之前丢失，或者服务器的响应可能无法传回客户端。与许多其他使用 UDP 的协议一样，BOOTP 客户端通过使用重传定时器来处理这一问题。如果经过一定时间后客户端仍未收到响应，它就会重新发送请求。

However, BOOTP clients must take care in how they implement their retransmission strategy. Consider a scenario where a network with 200 BOOTP clients loses power. These machines are all pretty much the same, so when the power comes back on, they all restart and try to send BOOTP requests at about the same time. Most likely, problems will occur due to all these requests: Some will be lost, or the server may drop some due to overload. If all the clients use the same amount of time for retransmission, then after that time elapses, a whole bunch of machines will again send requests and re-create the original problem.

> 然而，BOOTP 客户端在实现其重传策略时必须小心。假设一个拥有 200 台 BOOTP 客户端的网络突然断电。这些机器几乎完全相同，因此当电力恢复时，它们都会重启并几乎同时尝试发送 BOOTP 请求。这么多请求很可能会引发问题：有些请求会丢失，或者服务器可能会因为过载而丢弃部分请求。如果所有客户端都使用相同的重传时间，那么在这段时间过后，一大批机器又会同时发送请求，导致原先的问题重演。

To avoid retransmission problems, the BOOTP standard recommends using an exponential backoff scheme for retransmissions, starting with a retransmission interval of 4 seconds and doubling it for successive tries. A randomness element is also added to prevent many devices from overlapping their retransmissions. The idea is very similar to the backoff method used by Ethernet (in fact, the standard even refers to the Ethernet specification). For example, the first retransmission would occur after a random period of time between 0 and 4 seconds (plus or minus a random amount); a second retransmission, if needed, after a random time interval between 0 and 8 seconds, plus or minus, and so forth. This helps reduce the chances of retransmissions being lost and also helps ensure BOOTP traffic doesn’t bog down the network.

> 为避免重传问题，BOOTP 标准建议在重传时采用指数退避（exponential backoff）方案：初始重传间隔为 4 秒，随后的每次尝试间隔加倍。同时还会引入一个随机因素，以防止众多设备的重传时间相互重叠。这种思想与以太网使用的退避方法非常相似（事实上，标准文档甚至直接引用了以太网规范）。例如，第一次重传会在 0 到 4 秒之间的某个随机时间（加上或减去一个随机量）后发生；如果需要第二次重传，则会在 0 到 8 秒之间的某个随机时间间隔（加减随机量）后发生，依此类推。这有助于降低重传报文丢失的概率，也有助于确保 BOOTP 流量不会拖垮网络。

> **[Key Concept / 核心概念]** BOOTP uses UDP for transport, which provides no reliability features. For this reason, the BOOTP client must detect when its requests are lost and, if necessary, retransmit them.
>
> BOOTP 使用 UDP 进行传输，而 UDP 不提供任何可靠性保障功能。因此，BOOTP 客户端必须检测其请求何时丢失，并在必要时进行重传。

## BOOTP Detailed Operation / BOOTP 的详细运行过程

Now that you have seen how BOOTP messaging works in general terms, let’s take a closer look at the detailed operation of the protocol. This will clarify how clients and servers create and process messages, and also help make sense of some of the important fields in the BOOTP message field format. Understanding the basic operation of BOOTP will also be of use when we examine BOOTP relay agents later in this chapter, and even when we discuss DHCP in the following chapters.

> 既然您已经从总体上了解了 BOOTP 报文交互的工作方式，下面让我们更仔细地研究该协议的详细运行过程。这将有助于阐明客户端和服务器如何创建与处理报文，也能帮助理解 BOOTP 报文格式中的一些重要字段。了解 BOOTP 的基本运行机制，对于本章稍后讨论 BOOTP 中继代理，乃至后续章节讨论 DHCP，也都大有裨益。

### BOOTP Bootstrapping Procedure / BOOTP 引导流程

The following are the basic steps performed by the client and server in a regular BOOTP bootstrapping procedure (see Figure 60-2).

> 以下是常规 BOOTP 引导流程中客户端和服务器执行的基本步骤（见图 60-2）。

**Client Creates Request** The client machine begins the procedure by creating a BOOTP request message. In creating this message, it fills in the following information:

> **客户端创建请求** 客户端机器通过创建 BOOTP 请求报文来启动该流程。在创建此报文时，它会填写以下信息：

- It sets the message type (Op) to the value 1, for a BOOTREQUEST message.

> - 将报文类型（Op）设置为值 1，表示这是一个 BOOTREQUEST 报文。

- If it knows its own IP address that it plans to keep using, it specifies it in the CIAddr (Client IP Address) field. Otherwise, it fills this field with zeros. (The CIAddr field is discussed in more detail in the next section.)

> - 如果客户端知道自己计划继续使用的 IP 地址，就在 CIAddr（客户端 IP 地址）字段中指定该地址；否则，将该字段填满零。（下一节将更详细地讨论 CIAddr 字段。）

- It puts its own layer 2 hardware address in the CHAddr field. This is used by the server to determine the right address and other parameters for the client.

> - 将自己的第 2 层硬件地址填入 CHAddr 字段。服务器使用该地址来确定适用于该客户端的正确地址和其他参数。

- It generates a random transaction identifier and puts this in the XID field.

> - 生成一个随机的事务标识符，并将其填入 XID 字段。

- The client may specify a particular server that it wants to send it a reply and put that in the SName field. It may also specify the name of a particular type of boot file that it wants the server to provide in the File field.

> - 客户端可以在 SName 字段中指定希望由哪台特定服务器向其发送响应，也可以在 File 字段中指定希望服务器提供的特定类型引导文件的名称。

- The client may specify vendor-specific information, if programmed to do so.

> - 如果经过相应编程配置，客户端还可以指定供应商特定信息。

**Client Sends Request** The client broadcasts the BOOTREQUEST message by transmitting it to address 255.255.255.255. Alternatively, if it already knows the address of a BOOTP server, it may send the request unicast.

> **客户端发送请求** 客户端通过向地址 255.255.255.255 发送报文来广播 BOOTREQUEST 报文。或者，如果客户端已经知道某台 BOOTP 服务器的地址，也可以通过单播发送请求。

**Server Receives Request and Processes It** A BOOTP server, listening on UDP port 67, receives the broadcasted request and processes it. If a name of a particular server was specified and this name is different from the name of this server, the server may discard the request. This is especially true if the server knows that the server the client asked for is also on the local network. If no particular server is specified, or this particular server was the one the client wanted, the server will reply.

> **服务器接收并处理请求** 在 UDP 端口 67 上侦听的 BOOTP 服务器会接收该广播请求并进行处理。如果请求中指定了特定服务器的名称，且该名称与本服务器名称不同，本服务器可能会丢弃该请求；尤其是当它知道客户端所请求的服务器也在本地网络上时，更是如此。如果未指定特定服务器，或者指定的正是本服务器，服务器就会做出响应。

**Server Creates Reply** The server creates a reply message by copying the request message and changing several fields:

> **服务器创建响应** 服务器通过复制请求报文并修改其中几个字段来创建响应报文：

- It changes the message type (Op) to the value 2, for a BOOTREPLY message.

> - 将报文类型（Op）更改为值 2，表示这是一个 BOOTREPLY 报文。

- It takes the client’s specified hardware address from the CHAddr field and uses it in a table lookup to find the matching IP address for this host. It then places this value into the YIAddr (Your IP Address) of the reply.

> - 从 CHAddr 字段获取客户端指定的硬件地址，并在映射表中查找该主机对应的 IP 地址，然后将该值填入响应报文的 YIAddr（你的 IP 地址）字段。

- It processes the File field and provides the filename type the client requested, or if the field was blank, the default filename.

> - 处理 File 字段，并提供客户端请求的文件名类型；如果该字段为空，则提供默认文件名。

- It puts its own IP address and name in the SIAddr and SName fields.

> - 将自己的 IP 地址和名称分别填入 SIAddr 和 SName 字段。

- It sets any vendor-specific values in the Vend field.

> - 在 Vend 字段中设置任何供应商特定值。

**Server Sends Reply** The server sends the reply. The method it uses depends on the contents of the request:

> **服务器发送响应** 服务器发送响应报文。它采用的方式取决于请求报文的内容：

- If the B (Broadcast) flag is set, this indicates that the client can’t have the reply sent unicast, so the server will broadcast it.

> - 如果设置了 B（广播）标志，表明客户端无法接收单播响应，因此服务器将广播发送该响应。

- If the CIAddr field is nonzero, the server will send the reply unicast back to that CIAddr.

> - 如果 CIAddr 字段非零，服务器将通过单播把响应发回该 CIAddr 地址。

- If the B flag is zero and the CIAddr field is also zero, the server may either use an ARP entry or broadcast, as described earlier.

> - 如果 B 标志为零且 CIAddr 字段也为零，服务器既可以使用 ARP 表项进行单播，也可以采用广播方式发送（如前所述）。

**Client Processes Reply** The client receives the server’s reply and processes it, storing the information and parameters provided. (See the next section for one important issue related to this processing.)

> **客户端处理响应** 客户端接收服务器的响应并对其进行处理，保存所提供的信息和参数。（有关此过程中的一个重要问题，请参阅下一节。）

**Client Completes Boot Process** Once configured, the client proceeds to phase two of the bootstrapping process, by using a protocol such as TFTP to download its boot file containing operating system software, using the filename the server provided.

> **客户端完成引导过程** 配置完成后，客户端进入引导过程的第二阶段，使用服务器提供的文件名，通过 TFTP 等协议下载包含操作系统软件的引导文件。

### Interpretation of the Client IP Address (CIAddr) Field / 客户端 IP 地址（CIAddr）字段的解释

A complication can arise when a client chooses to specify an IP address in the CIAddr field in its request. The problem is how exactly to interpret this field. Does it mean that the client is already using this IP address? Or is it just the one it used last time it was booted? Then there is the related problem of what to do if the server supplies an address in the YIAddr that is different from the one the client is using. Should the server’s provided address override the client’s address? Or should the client ignore it? Who makes the decision, the server or the client?

> 当客户端选择在请求的 CIAddr 字段中指定一个 IP 地址时，可能会出现复杂情况。问题在于究竟该如何解释这个字段：它是否意味着客户端已经在用这个 IP 地址了？还是说这只是它上次引导时使用的地址？此外还有相关的问题：如果服务器在 YIAddr 中提供的地址与客户端正在使用的地址不同，该怎么办？应该用服务器提供的地址覆盖客户端的地址吗？还是客户端应该忽略它？究竟由谁来做决定——服务器还是客户端？

![Figure 60-2: BOOTP operation / 图 60-2：BOOTP 运行过程](images/fig_60_2.png)

*Figure 60-2: BOOTP operation BOOTP uses a simple two-step message exchange consisting of a broadcast request and broadcast reply. After the client receives configuration information from the BOOTP server, it completes the bootstrapping process using a protocol such as TFTP.*

> 图 60-2：BOOTP 运行过程。BOOTP 使用简单的两步报文交互，由一次广播请求和一次广播响应组成。客户端从 BOOTP 服务器收到配置信息后，会使用 TFTP 等协议完成引导过程。

Much confusion occurred due to the vagueness of the original standard in this regard, and this led to nonuniformity in how different implementations chose to handle this issue. There were even some implementations that used the CIAddr to mean “the client requests this IP address,” which was never part of BOOTP functionality. This is an especially bad idea since it could lead to BOOTP replies never reaching the client.

> 由于原始标准在这方面的表述含糊不清，引发了许多混乱，导致不同实现选择以不一致的方式处理该问题。甚至有一些实现将 CIAddr 解释为“客户端请求此 IP 地址”，但这从来都不是 BOOTP 功能的一部分。这种做法尤为糟糕，因为它可能导致 BOOTP 响应永远无法到达客户端。

RFC 1542 was written in part to try to clean up this mess. It suggests that the following is the best way to handle the meaning of these fields:

> 编写 RFC 1542 的部分目的就是理清这一混乱局面。它建议采用以下最佳方式来处理这些字段的含义：

- If a client is willing to accept whatever IP address the server provides, it sets CIAddr to all zeros, even if it knows a previous address.

> - 如果客户端愿意接受服务器提供的任何 IP 地址，即使它知道自己之前使用过的地址，也应将 CIAddr 设置为全零。

- If the client fills in a value for the field, it is saying it will use this address, and it must be prepared to receive unicast messages sent to that address.

> - 如果客户端在该字段中填入了值，就表示它将使用该地址，并且必须做好接收发往该地址的单播报文的准备。

- If the client specifies an address in CIAddr and receives a different address in the YIAddr field, the server-provided address is ignored.

> - 如果客户端在 CIAddr 中指定了地址，却在 YIAddr 字段中收到了不同的地址，则应忽略服务器提供的地址。

Note that not all hardware devices may necessarily agree with this interpretation as provided by RFC 1542, so there are still potential interoperability concerns here with older equipment. Then again, RFC 1542 was written in 1993, so this is probably no longer much of an issue!

> 请注意，并非所有硬件设备都一定会遵循 RFC 1542 给出的这种解释，因此在与旧设备配合时仍可能存在潜在的互操作性问题。话又说回来，RFC 1542 发布于 1993 年，所以现在这很可能已经不再是什么大问题了！

## BOOTP Message Format / BOOTP 报文格式

The exchange of information in BOOTP takes the form of a request sent by a client and a reply sent back by the server. BOOTP, like a number of other request/reply protocols, uses a common message format for requests and replies. The client starts by setting aside memory space for the message and clearing it to all zeros. It then fills in the fields of the message and sends the request, as you saw in the previous section. The server creates its reply not from scratch, but by copying the request and changing certain fields.

> BOOTP 中的信息交互采取客户端发送请求、服务器返回响应的形式。与许多其他请求/应答协议一样，BOOTP 的请求和响应使用相同的报文格式。客户端首先为报文预留内存空间并将其清零，然后填写报文字段并发送请求（正如上一节所看到的）。服务器并非从头创建响应，而是通过复制请求报文并修改某些字段来生成响应。

BOOTP messages contain a considerable number of fields, so the message format is rather large. It is described in Tables 60-1 and 60-2, and illustrated in Figure 60-3.

> BOOTP 报文包含相当多的字段，因此报文格式比较庞大。表 60-1 和表 60-2 对其进行了描述，图 60-3 则展示了该格式。

![Table 60-1: BOOTP Message Format](images/table_60_1.png)

![Table 60-1: BOOTP Message Format (continued)](images/table_60_1_cont.png)

![Table 60-2: BOOTP Message HType Values](images/table_60_2.png)

As I mentioned earlier in this chapter, both requests and replies are encapsulated into UDP messages for transmission. The BOOTP standard specifies that the use of UDP checksums is optional. Using the checksum provides protection against data-integrity errors and is thus recommended. This may cause unacceptable processing demands on the part of very simple clients, so the checksum can legally be skipped.

> 正如我在本章前面提到的，请求和响应都会封装在 UDP 报文中进行传输。BOOTP 标准规定 UDP 校验和的使用是可选的。使用校验和可以防止数据完整性错误，因此建议启用。但这可能会给非常简单的客户端带来难以承受的处理开销，因此在协议规定上也可以合法地跳过校验和。

Similarly, for simplicity, BOOTP assumes that its messages will not be fragmented. This is to allow BOOTP clients to avoid the complexity of reassembling fragmented messages. Since BOOTP messages are only 300 bytes in length, under the maximum transmission unit (MTU) required for all TCP/IP links, this is not normally an issue.

> 同样，为了简单起见，BOOTP 假定其报文不会被分片。这是为了让 BOOTP 客户端避免重组分片报文的复杂性。由于 BOOTP 报文长度仅为 300 字节，低于所有 TCP/IP 链路所要求的最大传输单元（MTU），因此通常不会出现分片问题。

![Figure 60-3: BOOTP message format / 图 60-3：BOOTP 报文格式](images/fig_60_3.png)

## BOOTP Vendor-Specific Area and Vendor Information Extensions / BOOTP 供应商特定区域与供应商信息扩展

The creators of BOOTP realized that certain types of hardware might require additional information to be passed from the server to the client in order for the client to boot. For this reason, they put into the BOOTP field format the 64-byte Vend field, also called the Vendor-Specific Area. Including this field makes BOOTP flexible, since it allows vendors to decide for themselves how they want to use the protocol and to tailor it to their needs.

> BOOTP 的设计者意识到，某些类型的硬件可能需要服务器向客户端传递额外的信息，客户端才能完成引导。为此，他们在 BOOTP 报文字段格式中加入了 64 字节的 Vend 字段，也称为“供应商特定区域”（Vendor-Specific Area）。包含该字段使 BOOTP 具有很高的灵活性，因为供应商可以自行决定如何使用该协议，并根据自身需求对其进行定制。

A client can use the Vend field by asking for certain types of information in the field when composing its request. The server can then respond to these requests, and it may also include parameters it wants the client to have, even if they were not requested. The original BOOTP protocol does not define any structure for the Vendor-Specific Area, leaving this up to each manufacturer to decide.

> 客户端可以在构造请求时，通过在 Vend 字段中填写内容来请求某些类型的信息。服务器随后可以响应这些请求，并且即使客户端未做请求，服务器也可以包含它希望客户端获得的某些参数。原始的 BOOTP 协议并未为供应商特定区域定义任何结构，而是由各制造商自行决定。

Obviously, there is nothing preventing a client made by one manufacturer from trying to send a request to a server made by another one. If each one is expecting the Vend field to contain something different, the results will be less than satisfactory. Thus, for the Vend field to be used properly, both devices must be speaking the same language when it comes to the meaning of this field. This is done by setting the first four bytes of the field to a special value. Each manufacturer chooses its own magic number, sometimes called a magic cookie, for this four-byte subfield.

> 显然，没有任何机制可以阻止一家制造商生产的客户端向另一家制造商生产的服务器发送请求。如果双方对 Vend 字段内容的预期各不相同，结果必然不尽人意。因此，为了正确使用 Vend 字段，通信双方在理解该字段含义时必须使用“相同的语言”。这是通过将该字段的前 4 个字节设置为一个特殊值来实现的。每家制造商都会为这个 4 字节的子字段选择自己的魔数（magic number），有时也称为“魔法曲奇”（magic cookie）。

> **[Note / 注意]** Why is it called a magic cookie? I’m not sure, to be honest. I have heard that its origin may be the cookie that Alice ate to grow or shrink in the story Alice in Wonderland.
>
> 为什么它被称为“魔法曲奇”（magic cookie）？说实话我也不确定。我曾听说，这个词的来源可能是《爱丽丝梦游仙境》中爱丽丝吃下后身体会变大或变小的那种饼干。

### BOOTP Vendor Information Extensions / BOOTP 供应商信息扩展

Including the Vend field in BOOTP gives the protocol extensibility for vendor-specific information. Unfortunately, the original field format didn’t include any way of extending the information sent from a server to a client for generic, nonvendor-specific TCP/IP information. This was a significant oversight in the creation of the protocol, because there are many types of information that a TCP/IP host needs when it starts up that really have nothing to do with its vendor. For example, when a host boots, we probably want it to be told the address of a default router, the subnet mask for its local subnet, the address of a local DNS server, the MTU of the local network, and much more. None of these things are vendor-specific, but there is no place to put them in the BOOTP reply message.

> 在 BOOTP 中包含 Vend 字段赋予了协议针对供应商特定信息的扩展能力。不幸的是，原始字段格式没有提供任何方式来扩展从服务器发送给客户端的通用、非供应商特定的 TCP/IP 信息。这是协议创建时的一个重大疏漏，因为 TCP/IP 主机在启动时需要许多实际上与其供应商毫无关系的信息。例如，当主机引导时，我们可能希望告知它默认路由器的地址、本地子网的子网掩码、本地 DNS 服务器的地址、本地网络的 MTU 等等。这些信息都不是供应商特定的，但在 BOOTP 响应报文中却没有地方存放它们。

Since there was no nonvendor-specific area field in BOOTP, the decision was made to define a way of using the Vendor-Specific Area (Vend field) for communicating this additional generic information. This was first standardized in RFC 1048 and then refined in later RFCs, as I explained in the BOOTP overview earlier in this chapter. This scheme basically represents one particular way of using the Vend field that most TCP/IP BOOTP implementations have chosen to adopt, regardless of their vendor. This enhancement is formally referred to as BOOTP vendor information extensions.

> 由于 BOOTP 中没有非供应商特定区域字段，人们决定定义一种方法，利用供应商特定区域（Vend 字段）来传递这些额外的通用信息。正如我在本章前面的 BOOTP 概述中所解释的那样，这最初在 RFC 1048 中实现标准化，并在后来的 RFC 中得到完善。该方案本质上代表了一种使用 Vend 字段的特定方式，无论属于哪家供应商，大多数 TCP/IP BOOTP 实现都选择采用这种方式。这项增强功能正式称为“BOOTP 供应商信息扩展”（BOOTP vendor information extensions）。

> **[Key Concept / 核心概念]** The BOOTP message format includes a Vend field that was originally intended for vendor-specific customized fields. It was later changed to a place where additional generic information could be sent from a BOOTP server to a BOOTP client. Each such parameter is carried in a BOOTP vendor information field.
>
> BOOTP 报文格式包含一个 Vend 字段，最初用于存放供应商特定的自定义字段。后来它被改为一个可以由 BOOTP 服务器向 BOOTP 客户端发送额外通用信息的地方。每一个这样的参数都承载在一个 BOOTP 供应商信息字段中。

To clearly mark that this particular meaning of the Vend field is being used, a special, universal magic cookie value of 99.130.83.99 is inserted into the first four bytes of the field. Then the remaining 60 bytes can contain a sequence of one or more vendor information fields. The overall structure of the Vendor-Specific Area when vendor information extensions are used is shown in Figure 60-4.

> 为了明确标记当前使用的是 Vend 字段的这种特定含义，会在该字段的前 4 个字节中插入一个特殊的通用魔数（magic cookie）值：99.130.83.99。然后，剩余的 60 个字节可以包含一个或多个供应商信息字段的序列。图 60-4 展示了使用供应商信息扩展时供应商特定区域的整体结构。

![Figure 60-4: BOOTP Vendor-Specific Area format / 图 60-4：BOOTP 供应商特定区域格式](images/fig_60_4.png)

> **[Note / 注意]** The BOOTP Vendor-Specific Area begins with the four-byte magic cookie and then contains a number of variable-length vendor information fields, each of which has the format shown above and in Table 60-3. Despite the use of IP dotted-decimal notation to represent the value 99.130.83.99, this is not an IP address. It’s just a marker—a magic number that is universally recognized.
>
> BOOTP 供应商特定区域以 4 字节的魔数开头，其后包含若干个可变长度的供应商信息字段，每个字段的格式如上图及表 60-3 所示。尽管这里使用 IP 点分十进制记法来表示值 99.130.83.99，但它并不是一个 IP 地址，而仅仅是一个被普遍识别的标记——一个魔数。

### BOOTP Vendor Information Fields / BOOTP 供应商信息字段

Each vendor information field specifies a particular type of information to be communicated, and it is encoded using a special subfield structure that specifies the field’s type, length, and value. This is a common method of specifying options, called TLV-encoding (for type, length, value). The same basic method is used for encoding Internet Protocol versions 4 and 6 (IPv4 and IPv6) options. Table 60-3 shows the structure and the common names for the subfields of each vendor information field.

> 每个供应商信息字段都指定了要传递的特定信息类型，并使用一种特殊的子字段结构进行编码，该结构指明了字段的类型、长度和值。这是一种常见的选项编码方法，称为 TLV 编码（即 Type、Length、Value）。互联网协议第 4 版和第 6 版（IPv4 和 IPv6）选项的编码也采用了相同的根本方法。表 60-3 展示了每个供应商信息字段的子字段结构及其常用名称。

![Table 60-3: BOOTP Vendor Information Field Format](images/table_60_3.png)

There are two special cases that violate the field format shown in Table 60-3. A Code value of 0 is used as padding when subfields need to be aligned on word boundaries; it contains no information. The value 255 is used to mark the end of the vendor information fields. Both of these codes contain no actual data. To save space, when either is used, just the single Code value is included, and the Len and Data fields are omitted. A device seeing a Code value of 0 just skips it as filler; a device seeing a Code value of 255 knows it has reached the end of the vendor information fields in this Vend field.

> 有两种特殊情况不遵循表 60-3 所示的字段格式。当子字段需要在字边界上对齐时，Code 值 0 用作填充（padding），它不包含任何信息。值 255 用于标记供应商信息字段的结束。这两个代码都不包含实际数据。为节省空间，使用其中任一代码时，只包含单个 Code 值，而省略 Len 和 Data 字段。设备看到 Code 值为 0 时会将其作为填充直接跳过；看到 Code 值为 255 时，就知道已经到达了当前 Vend 字段中供应商信息字段的末尾。

The vendor information extensions of BOOTP have become so popular that the use of this field for sending extra generic information is pretty much standard. In fact, I am not sure if anyone today still uses the Vend field solely for vendor-specific information.

> BOOTP 的供应商信息扩展变得如此流行，以至于利用该字段发送额外通用信息几乎已成为标准做法。事实上，我不确定今天是否还有人仅将 Vend 字段用于供应商特定信息。

When the vendor information extensions were introduced, one was created that points to a file where vendor-specific information can be found. This lets devices have the best of both worlds—they can use the standard vendor-independent fields and can incorporate vendor-specific fields (through the referenced file) where needed. Later, another field type was created that lets vendor-specific fields be mixed with vendor-independent ones directly in a BOOTP message.

> 引入供应商信息扩展时，其中专门定义了一种扩展项，它指向一个可找到供应商特定信息的文件。这使得设备能够两全其美——既可以使用标准的供应商无关字段，又可以在需要时（通过引用的文件）纳入供应商特定字段。后来，又创建了另一种字段类型，允许直接在 BOOTP 报文中将供应商特定字段与供应商无关字段混合使用。

When DHCP was created, the same vendor extension mechanism was maintained and enhanced further, but instead of the field being called vendor information extensions, it was renamed to Options. (A much better name!) The BOOTP vendor information fields were retained in DHCP, and new DHCP-specific options were defined. To avoid duplication, I have listed all the BOOTP vendor information fields and DHCP options in a set of tables in Chapter 63, which covers DHCP messaging. This includes a discussion of how vendor-specific and vendor-independent information can be mixed. You may also want to read the section in Chapter 63 that describes DHCP options, which discusses how they were created from BOOTP vendor information extensions.

> 创建 DHCP 时，这套供应商扩展机制得到了保留并进一步增强，但该字段不再称为“供应商信息扩展”，而是更名为“选项”（Options，这个名字好多了！）。BOOTP 供应商信息字段在 DHCP 中得以保留，同时还定义了新的 DHCP 专用选项。为避免重复，我在第 63 章（涵盖 DHCP 报文交互）的一组表格中列出了所有 BOOTP 供应商信息字段和 DHCP 选项，其中包括关于如何混合使用供应商特定信息与供应商无关信息的讨论。您可能还想阅读第 63 章中描述 DHCP 选项的小节，其中探讨了它们是如何从 BOOTP 供应商信息扩展演变而来的。

## BOOTP Relay Agents (Forwarding Agents) / BOOTP 中继代理（转发代理）

One reason why RARP was quickly replaced by BOOTP is that RARP required the client being configured and the server providing it with an IP address to be on the same physical network. This is fine when you run a small organization with ten machines, which are probably all on the same physical network. Larger networks must be divided into multiple physical networks for efficiency, however. RARP would require a separate RARP server for each network, meaning needing to duplicate all the functions of a single server onto multiple machines. Worse yet, all the configuration information would also be duplicated, and any changes would need to be made to all the different servers each time.

> RARP 之所以迅速被 BOOTP 取代，原因之一是 RARP 要求被配置的客户端和向其提供 IP 地址的服务器位于同一个物理网络上。如果您管理着一个只有 10 台机器的小型组织，它们很可能都在同一个物理网络上，这完全没有问题。然而，为了提高效率，较大的网络必须划分为多个物理网络。如果使用 RARP，就需要在每个网络上分别部署一台 RARP 服务器，这意味着要把单个服务器的所有功能复制到多台机器上。更糟糕的是，所有配置信息也会被重复保存，每次进行任何更改时都必须在所有不同的服务器上逐一修改。

BOOTP is designed to allow the BOOTP server and the clients it serves to be on different networks. This centralizes the BOOTP server and greatly reduces the amount of work required of network administrators. However, implementing this feature means increasing the complexity of the protocol. In particular, we need to involve a third-party device in the configuration process.

> BOOTP 的设计允许 BOOTP 服务器与其服务的客户端位于不同的网络上。这使得 BOOTP 服务器得以集中部署，大大减轻了网络管理员的工作量。然而，实现这一功能意味着要增加协议的复杂性。特别是，我们需要在配置过程中引入第三方设备。

You might rightly wonder why this would be the case. RARP is a low-level protocol that works at the link layer, so that explains why it would have problems putting the client and server on different physical networks. But wasn’t the whole point of making BOOTP a high-level protocol that it was able to use IP? And if BOOTP uses IP, can’t we send from one network to another arbitrarily, just like any IP-based messaging protocol?

> 您可能会很自然地疑惑为什么会这样。RARP 是一种工作在链路层的底层协议，这解释了为什么将客户端和服务器放在不同物理网络上时会遇到问题。但将 BOOTP 设计为高层协议的意义不就在于它能够使用 IP 吗？既然 BOOTP 使用 IP，我们难道不能像任何基于 IP 的报文协议那样，在网络之间任意发送报文吗？

The answer is that even though we are indeed using IP and UDP, BOOTP still has one of the same issues that RARP had: a reliance on broadcasts. The client usually doesn’t know the address of a server, so it must send out its request as a broadcast, saying in essence, “Can anyone hear this and give me the information I need?” For efficiency reasons, routers do not route such broadcasts, as they would clog the network. This means that if the server and client are not on the same network, the server can’t hear the client’s broadcast. Similarly, if the server ever did get the request and broadcast its reply back to the client, the client would never get it anyway. To make this all work, we need something to act as an intermediary between the client and the server: a BOOTP relay agent.

> 答案是，尽管我们确实在使用 IP 和 UDP，但 BOOTP 仍然面临一个与 RARP 相同的问题：依赖广播。客户端通常不知道服务器的地址，因此必须将请求作为广播发出，实质上是在问：“有人能听到这个并给我需要的信息吗？”出于效率考虑，路由器不会路由此类广播，因为它们会堵塞网络。这意味着，如果服务器和客户端不在同一个网络上，服务器就听不到客户端的广播。同样，即使服务器确实收到了请求并将响应广播回客户端，客户端也永远无法收到它。为了使这一切正常工作，我们需要在客户端和服务器之间充当中介的组件：BOOTP 中继代理（BOOTP relay agent）。

### The Function of BOOTP Relay Agents / BOOTP 中继代理的功能

The job of a BOOTP relay agent is to sit on a physical network where BOOTP clients may be located and act as a proxy for the BOOTP server. The agent gets its name because it relays messages between the client and server, and thus enables them to be on different networks.

> BOOTP 中继代理的职责是驻留在可能存在 BOOTP 客户端的物理网络上，充当 BOOTP 服务器的代理。它之所以被称为“中继代理”，是因为它在客户端和服务器之间中继转发报文，从而使两者可以位于不同的网络上。

> **[Note / 注意]** BOOTP relay agents were originally called forwarding agents. RFC 1542 changed the name to make explicit the fact that BOOTP relaying was not the same as conventional IP datagram forwarding by regular routers.
>
> BOOTP 中继代理最初被称为“转发代理”（forwarding agent）。RFC 1542 更改了这一名称，以明确表示 BOOTP 中继不同于常规路由器执行的传统 IP 数据报转发。

In practice, a BOOTP relay agent is not usually a separate piece of hardware. Rather, it’s a software module that runs on an existing piece of hardware that performs other functions. It is common for BOOTP relay agent functionality to be implemented on an IP router. In that case, the router is acting both as a regular router and also playing the role of a BOOTP agent. The forwarding functions required of a BOOTP relay agent are distinct from the normal IP datagram forwarding tasks of a router.

> 在实践中，BOOTP 中继代理通常不是一台独立的硬件设备，而是运行在执行其他功能的现有硬件上的一个软件模块。常见做法是在 IP 路由器上实现 BOOTP 中继代理功能。在这种情况下，该路由器既充当常规路由器，又扮演 BOOTP 代理的角色。BOOTP 中继代理所需的转发功能与路由器的常规 IP 数据报转发任务是相互独立的。

> **[Key Concept / 核心概念]** Since BOOTP uses broadcasts, the BOOTP client and BOOTP server must be on the same physical network to be able to hear each other’s broadcasted transmissions. For a client and server on different networks to communicate, a third party is required to facilitate the transaction: a BOOTP relay agent. This device, which is often a router, listens for transmissions from BOOTP clients and relays them to the BOOTP server. The server responds back to the agent, which then sends the server’s response back to the client.
>
> 由于 BOOTP 使用广播，BOOTP 客户端和 BOOTP 服务器必须位于同一个物理网络上，才能听到彼此的广播传输。为了让位于不同网络上的客户端和服务器进行通信，需要第三方来协助完成事务：BOOTP 中继代理。这种设备（通常是路由器）会侦听来自 BOOTP 客户端的传输，并将其转发给 BOOTP 服务器。服务器将响应发回给代理，再由代理将服务器的响应发送回客户端。

Naturally, the placement of the client and server on different networks and the presence of a relay agent change the normal request/reply process of BOOTP significantly. A couple of specific fields in the BOOTP message format are used to control the process. RFC 951 was rather vague in describing how this process works, so RFC 1542 described it in much more detail.

> 自然，将客户端和服务器放在不同网络上并引入中继代理，会显著改变 BOOTP 正常的请求/应答流程。BOOTP 报文格式中的几个特定字段用于控制这一过程。RFC 951 对该过程如何运行的描述相当含糊，因此 RFC 1542 对其进行了更详细的说明。

### Normal BOOTP Operation Using a Relay Agent / 使用中继代理时的常规 BOOTP 运行过程

The following shows, in simplified form, a revised set of BOOTP operation steps when a relay agent is involved. To keep the size of this discussion manageable, I have omitted the details of the basic request/reply process to focus on the relaying functionality, which you can also see graphically in Figure 60-5.

> 下面以简化的形式展示在涉及中继代理时经过调整的 BOOTP 运行步骤。为了控制篇幅，我省略了基本请求/应答过程的细节，重点关注中继功能，图 60-5 也直观地展示了这一过程。

**Client Creates Request** The client machine creates its request normally. The existence of a relay agent is totally transparent to the client.

> **客户端创建请求** 客户端机器正常创建其请求。中继代理的存在对客户端来说是完全透明的。

**Client Sends Request** The client broadcasts the BOOTREQUEST message by transmitting it to address 255.255.255.255. (Note that in the case where a client already knows both its own address and the address of a BOOTP server, we don’t need the relay agent at all—both the request and reply can be sent unicast over an arbitrary internetwork.)

> **客户端发送请求** 客户端通过向地址 255.255.255.255 发送报文来广播 BOOTREQUEST 报文。（请注意，如果客户端已经同时知道自己的地址和某台 BOOTP 服务器的地址，我们根本不需要中继代理——请求和响应都可以通过单播在任意互联网络上发送。）

**Relay Agent Receives Request and Processes It** The BOOTP relay agent on the physical network where the client is located is listening on UDP port 67 on the server’s behalf. It processes the request as follows:

> **中继代理接收并处理请求** 位于客户端所在物理网络上的 BOOTP 中继代理代表服务器在 UDP 端口 67 上侦听。它按如下方式处理该请求：

- It checks the value of the Hops field. If the value is less than or equal to 16, it increments it. If the value is greater than 16, it discards the request and does nothing further.

> - 检查 Hops 字段的值。如果该值小于或等于 16，就将其加 1；如果该值大于 16，则丢弃该请求且不做进一步处理。

- It examines the contents of the GIAddr field. If this field is all zeros, it knows it is the first relay agent to handle the request and puts its own IP address into this field. (If the agent is a router, it has more than one IP address, so it chooses the one of the interface on which it received the request.)

> - 检查 GIAddr 字段的内容。如果该字段全为零，中继代理就知道自己是处理该请求的第一个中继代理，于是将自己的 IP 地址填入该字段。（如果代理是路由器，它拥有多个 IP 地址，因此会选择接收该请求的接口上的 IP 地址。）

**Relay Agent Relays Request** The relay agent sends the BOOTP request to the BOOTP server. If the relay agent knows the server’s IP address, it will send it unicast directly to the server. Otherwise, if the agent is a router, it may choose to broadcast the request on a different interface from the one on which it received the request. In the latter case, it is possible that multiple relay agents may be required to convey the request to the server. See the next section for more on this.

> **中继代理转发请求** 中继代理将 BOOTP 请求发送给 BOOTP 服务器。如果中继代理知道服务器的 IP 地址，就会通过单播直接发送给服务器。否则，如果代理是路由器，它可能会选择在与接收请求不同的接口上广播该请求。在后一种情况下，可能需要多个中继代理才能将请求传递到服务器。详见下一节。

**Server Receives Request and Processes It** The BOOTP server receives the relayed request from the BOOTP relay agent. It processes it as normal.

> **服务器接收并处理请求** BOOTP 服务器接收来自 BOOTP 中继代理的转发请求，并按常规方式进行处理。

**Server Creates Reply** The server creates a reply message as normal.

> **服务器创建响应** 服务器按常规方式创建响应报文。

**Server Sends Reply** Seeing that the GIAddr field in the request was nonzero, the server knows the request was relayed. Instead of trying to send its reply back to the client that sent the request, it transmits the reply unicast back to the relay agent specified in GIAddr.

> **服务器发送响应** 服务器看到请求中的 GIAddr 字段非零，便知道该请求是经过中继转发的。因此，它不会尝试直接向发送请求的客户端回复，而是将响应通过单播发回给 GIAddr 中指定的中继代理。

**Relay Agent Relays Reply** The BOOTP relay agent transmits the BOOTREPLY message back to the client. It does this either unicast or broadcast, depending on the value of the CIAddr field and the B (Broadcast) flag, just as a server does in the nonrelay case.

> **中继代理转发响应** BOOTP 中继代理将 BOOTREPLY 报文发送回客户端。与非中继情况下的服务器一样，它根据 CIAddr 字段的值和 B（广播）标志，以单播或广播方式发送该报文。

![Figure 60-5: BOOTP operation using a relay agent / 图 60-5：使用中继代理的 BOOTP 运行过程](images/fig_60_5.png)

*Figure 60-5: BOOTP operation using a relay agent In this example, Device A is trying to access a BOOTP server, but the only one is on a different network; the two are connected by a workgroup router that is configured to act as a BOOTP relay agent. Device A broadcasts its request, which the router receives. It relays the request to the BOOTP server, Device D, and puts its own IP address (IPR) into the BOOTP GIAddr field. The BOOTP server sends the reply back to the router using address IPR. The router then broadcasts it on Device A’s local network so that Device A can receive it.*

> 图 60-5：使用中继代理的 BOOTP 运行过程。在此示例中，设备 A 试图访问 BOOTP 服务器，但唯一的服务器位于另一个网络上；这两个网络由一台配置为 BOOTP 中继代理的工作组路由器连接。设备 A 广播其请求，路由器收到该请求后，将其转发给 BOOTP 服务器（设备 D），并把自己的 IP 地址（IPR）填入 BOOTP 的 GIAddr 字段。BOOTP 服务器使用地址 IPR 将响应发回路由器，然后路由器在设备 A 的本地网络上广播该响应，使设备 A 能够接收到它。

### Relaying BOOTP Requests Using Broadcasts / 使用广播中继转发 BOOTP 请求

The simplest case of relaying is when each network has a relay agent that knows the IP address of the BOOTP server. The relay agent captures the request in step 3 of the procedure described in the preceding section, and sends it directly to the BOOTP server, wherever it may be on the network. The request is relayed as a regular unicast UDP message and routed to the BOOTP server. The BOOTP server’s reply is routed back to the BOOTP relay agent, just like any UDP message in an IP datagram, and the relay agent forwards the reply.

> 最简单的中继情况是每个网络都有一个知道 BOOTP 服务器 IP 地址的中继代理。中继代理在上述流程的第 3 步捕获请求，然后直接将其发送给 BOOTP 服务器（无论服务器位于网络何处）。该请求作为常规的单播 UDP 报文被中继转发并路由到 BOOTP 服务器。BOOTP 服务器的响应会像 IP 数据报中的任何 UDP 报文一样路由回 BOOTP 中继代理，再由中继代理转发响应。

It is also possible to set up BOOTP relay agents to relay requests even if they don’t know the BOOTP server’s address. These agents take requests received on one network and relay them to the next, where they expect another agent to continue the relaying process until a BOOTP server is reached. For example, suppose we have a set of three networks. Network N1 is connected to Network N2 using Router RA, and Network N2 connects to Network N3 using Router RB. Both of these routers function as relay agents but don’t know the IP address of the BOOTP server. Here’s what would happen if a client on Network N1 sent a request and the server was on Network N3:

> 也可以在 BOOTP 中继代理不知道 BOOTP 服务器地址的情况下配置中继转发请求。这些代理在一个网络上接收请求，然后将其转发到下一个网络，并期望下一个代理继续进行中继，直到到达 BOOTP 服务器。例如，假设有三个网络：网络 N1 通过路由器 RA 连接到网络 N2，网络 N2 通过路由器 RB 连接到网络 N3。这两台路由器都作为中继代理运行，但都不知道 BOOTP 服务器的 IP 地址。如果网络 N1 上的客户端发送请求，而服务器位于网络 N3 上，则会发生以下过程：

1. The client would send its request.

> 1. 客户端发送其请求。

2. Router RA would capture the request and put its address into GIAddr. It would increment the Hops field to a value of 1 and then broadcast the request out on Network N2.

> 2. 路由器 RA 捕获该请求，将其地址填入 GIAddr，将 Hops 字段加 1（变为 1），然后在网络 N2 上广播该请求。

3. Router RB would capture this request. It would see there is already an address in GIAddr, so it would leave that alone. It would increment the Hops field to a value of 2 and broadcast the request on Network N3.

> 3. 路由器 RB 捕获该请求。它看到 GIAddr 中已经有地址了，因此保持不变；它将 Hops 字段加 1（变为 2），然后在网络 N3 上广播该请求。

4. The BOOTP server would receive the request, process it, and return the reply directly back to Router RA.

> 4. BOOTP 服务器接收该请求，进行处理，并将响应直接返回给路由器 RA。

5. Router RA would relay the reply back to the client.

> 5. 路由器 RA 将响应转发回客户端。

As you can see, the purpose of the Hops field is to ensure that errant requests don’t circle around the network endlessly. Each relay agent increments it, and if the value of 16 is ever exceeded, the request is dropped. You can also see that any relay agents other than the first are involved only for handling the request; the reply is sent unicast back to the agent closest to the client.

> 如您所见，Hops 字段的目的是确保错误的请求不会在网络中无休止地循环。每个中继代理都会将其值加 1，一旦超过 16，该请求就会被丢弃。您还可以看到，除第一个中继代理之外的其他中继代理仅参与处理请求；响应是通过单播直接发回给离客户端最近的那一个代理的。

Incidentally, if this multiple-step relaying process sounds like IP routing (only using broadcasts), and the Hops field sounds like the Time to Live (TTL) field in an IP datagram, then you’ve been paying attention. It is essentially the same idea (as explained in Chapter 21).

> 顺便提一下，如果这个多步中继过程听起来像 IP 路由（只是使用了广播），而 Hops 字段听起来像 IP 数据报中的生存时间（TTL）字段，那说明您看得非常仔细。它们本质上是相同的思想（见第 21 章）。

# Chapter 61: DHCP Overview and Address Allocation Concepts / 第 61 章：DHCP 概述与地址分配概念

In some ways, technological advancement can be considered more a journey than a destination. When a particular technology is refined or replaced with a superior one, it’s usually only a matter of time before it, too, is replaced with something better. And so it was with the TCP/IP Boot Protocol (BOOTP), described in the previous chapter. While BOOTP was far more capable than the protocol it replaced, Reverse Address Resolution Protocol (RARP), after a number of years BOOTP, itself was replaced with a new TCP/IP configuration protocol: the Dynamic Host Configuration Protocol (DHCP).

> 在某些方面，技术进步与其说是一个终点，不如说是一段旅程。当某项特定技术得到改进或被更先进的技术取代时，它本身通常也只是时间问题，迟早会被更好的技术所取代。上一章介绍的 TCP/IP 引导协议（BOOTP）正是如此。尽管 BOOTP 的功能远胜于它所取代的反向地址解析协议（RARP），但在多年之后，BOOTP 本身也被一种新的 TCP/IP 配置协议所取代：动态主机配置协议（DHCP）。

Where BOOTP represented a revolutionary change from RARP, DHCP is more of an evolution of BOOTP. It was built using BOOTP as a foundation, with the same basic message format. The most significant addition in DHCP is the ability to dynamically assign addresses to clients and to centrally manage them. It is this capability that makes DHCP so powerful. Today, DHCP is the standard TCP/IP host configuration protocol and is used in everything from single-client home networks to enterprise-class internetworks.

> 如果说 BOOTP 相对于 RARP 是一场革命性的变革，那么 DHCP 则更像是 BOOTP 的一次演进。它以 BOOTP 为基础构建，并沿用了相同的基本报文格式。DHCP 中最重要的新增功能是能够向客户端动态分配地址并对其进行集中管理。正是这一能力使 DHCP 如此强大。如今，DHCP 已成为标准的 TCP/IP 主机配置协议，广泛应用于从单客户端家庭网络到企业级互联网络的各种场景。

In this first chapter on DHCP, I provide an overview of the protocol and a description of the concepts behind DHCP address assignment and leasing. I take a high-level look at how DHCP address assignment works and give a description of the three DHCP address allocation mechanisms. I then delve into DHCP leases and the policies and techniques used to decide how to implement DHCP leasing. I provide an overview of the lease life cycle from start to finish and describe the two DHCP lease timers that help control the process. Finally, I describe DHCP lease address pools and ranges, and the general concepts behind address management.

> 在关于 DHCP 的这第一章中，我将概述该协议，并介绍 DHCP 地址指派与租约背后的概念。我将从宏观层面探讨 DHCP 地址指派的工作方式，并说明三种 DHCP 地址分配机制。随后，我将深入探讨 DHCP 租约，以及用于决定如何实现 DHCP 租约的策略和技术。我会从头到尾概述租约生命周期，并描述有助于控制该过程的两个 DHCP 租约定时器。最后，我将介绍 DHCP 租约地址池与地址范围，以及地址管理背后的一般概念。

> **[Related Information / 相关信息]** Since DHCP builds on BOOTP, they have a number of things in common. For example, DHCP makes use of BOOTP relay agent functionality, and DHCP options are basically the same as BOOTP vendor information fields. Since DHCP is the more common of the two protocols, I have tried to be complete in describing the operation of these features here, highlighting especially any differences between how they work for DHCP and in BOOTP. However, I have avoided duplicating the history and reasoning for the existence of many of these features. Since BOOTP came first, I have placed more of the historical information in the previous chapter. In general, if you plan to read about DHCP as well as BOOTP, I recommend reading the chapter on BOOTP first. If you don’t plan to read up on BOOTP, you may wish to check the topic on DHCP/BOOTP interoperability in Chapter 64 instead.
>
> 由于 DHCP 构建在 BOOTP 之上，两者有许多共同之处。例如，DHCP 利用了 BOOTP 中继代理功能，而且 DHCP 选项与 BOOTP 厂商信息字段基本相同。由于 DHCP 是这两种协议中更为常见的一种，我在此尽量完整地描述这些特性的运作方式，并特别强调它们在 DHCP 与 BOOTP 中工作方式的差异。不过，我避免重复阐述许多特性存在的历史背景和原因。由于 BOOTP 出现得更早，我把更多的历史信息放在了上一章。总体而言，如果你计划同时了解 DHCP 和 BOOTP，我建议先阅读 BOOTP 那一章。如果你不打算阅读 BOOTP 的内容，也可以改为查阅第 64 章中关于 DHCP/BOOTP 互操作性的主题。

## DHCP Overview, History, and Standards / DHCP 概述、历史与标准

As you learned in the previous chapter, BOOTP represents a significant improvement over RARP because it solves so many of RARP’s problems. BOOTP is a higher-layer protocol, not hardware-dependent like RARP. It can support sending extra information beyond an IP address to a client to enable customized configuration. Also, through the use of BOOTP relay agents, it allows a large organization to use just one or two BOOTP servers to handle clients spread out over many physical networks. In so doing, BOOTP effectively solves one of the major classes of problems that administrators have with manual configuration: the “I have to go configure each host myself” issue. It allows “dumb” (storageless) hosts to configure themselves automatically and saves administrators the hassles of needing to trek to each host individually to specify important configuration parameters.

> 正如你在上一章中所学到的，BOOTP 相对于 RARP 是一次重大改进，因为它解决了 RARP 的诸多问题。BOOTP 是一种更高层的协议，不像 RARP 那样依赖于硬件。它能够支持在 IP 地址之外向客户端发送额外信息，以实现自定义配置。此外，通过使用 BOOTP 中继代理，它允许大型组织仅用一两台 BOOTP 服务器就能处理分布在众多物理网络上的客户端。如此一来，BOOTP 有效解决了管理员在手动配置时面临的一大类问题，即“我必须亲自逐台配置每台主机”的问题。它允许“哑”主机（无存储设备的主机）自动完成自身配置，也免去了管理员逐台奔波指定重要配置参数的麻烦。

BOOTP normally uses a static method of determining what IP address to assign to a device. When a client sends a request, it includes its hardware address, which the server looks up in a table to determine the IP address for that client. (It is possible for BOOTP to use other methods of determining the relationship between an IP and hardware address, but static mapping is usually used.) This means BOOTP works well in relatively static environments, where changes to the IP addresses assigned to different devices are infrequent. Such networks were basically the norm in the 1980s and early 1990s.

> BOOTP 通常使用静态方法来确定分配给设备的 IP 地址。当客户端发送请求时，会包含其硬件地址，服务器在一张表中查找该地址以确定分配给该客户端的 IP 地址。（BOOTP 也可以使用其他方法来确定 IP 地址与硬件地址之间的对应关系，但通常采用静态映射。）这意味着 BOOTP 在相对静态的环境中运行良好，在这种环境中，分配给不同设备的 IP 地址很少发生变更。这类网络在 20 世纪 80 年代和 90 年代初基本是常态。

Over time, many networks quickly started to move away from this model, for a number of reasons. As computers became smaller and lighter, it was more common for them to move from one network to another, where they would require a different address using the new network’s network ID. Laptop and even palmtop computers could literally move from one network to another many times per day. Another major issue was the looming exhaustion of the IP address space (see Chapter 17). For many organizations, permanently assigning a static IP address to each and every computer that might connect to their network was a luxury they could not afford.

> 随着时间的推移，出于多种原因，许多网络迅速开始脱离这种模式。随着计算机变得越来越小巧轻便，它们从一个网络移动到另一个网络变得越来越常见，而在新网络中它们需要使用带有新网络 ID 的不同地址。笔记本电脑甚至掌上电脑一天之内就可能多次在不同网络之间切换。另一个主要问题是日益迫近的 IP 地址空间耗尽危机（见第 17 章）。对于许多组织而言，为每一台可能接入其网络的计算机永久分配一个静态 IP 地址，是一种它们承受不起的奢侈做法。

In many organizations, trying to keep track of constant IP address changes became a daunting task in and of itself. BOOTP, with its static table of mappings between hardware addresses and IP addresses, simply wasn’t up to the task. It also offered no way to reuse addresses; once an address had been assigned, a device could keep it forever, even if it were no longer needed.

> 在许多组织中，跟踪频繁变化的 IP 地址本身就成了一项令人生畏的任务。BOOTP 依赖静态的硬件地址到 IP 地址映射表，根本无法胜任这一工作。它也没有提供地址重用机制；一旦某个地址被分配出去，设备就可以永久保留它，即使不再需要也是如此。

### DHCP: Building on BOOTP’s Strengths / DHCP：立足于 BOOTP 的优势

A new host configuration protocol was needed to serve modern networks, which would move away from static, permanent IP address assignment. The Internet Engineering Task Force (IETF) supplied this in the form of DHCP, first formalized in RFC 1541, published in October 1993. (Actually, it was really originally specified in RFC 1531 in that same month, but due to minor errors in 1531, the standard was quickly revised and 1541 published.)

> 现代网络需要一种新的主机配置协议，以摆脱静态、永久的 IP 地址分配方式。互联网工程任务组（IETF）以 DHCP 的形式提供了这一协议，该协议于 1993 年 10 月发布的 RFC 1541 中首次正式确立。（实际上，它最初是在同一个月由 RFC 1531 规范的，但由于 1531 中存在一些小错误，标准很快被修订并发布了 1541。）

Because BOOTP worked well within its limitations and was also already widely deployed, it would not have made sense to start over from scratch with DHCP. This was especially so given that such a decision would have meant dealing with the inevitable painful transition, as well as compatibility problems associated with having both BOOTP and DHCP around for many years.

> 由于 BOOTP 在其自身局限范围内运行良好，而且当时已经得到广泛部署，因此为 DHCP 从零开始另起炉灶并不合理。尤其是考虑到，如果那样做，就意味着必须面对不可避免的痛苦过渡期，以及未来多年内 BOOTP 与 DHCP 并存所带来的兼容性问题。

So, instead of tossing out BOOTP, DHCP was built on it as a foundation. In its simplest form, DHCP consists of two major components: an address allocation mechanism and a protocol that allows clients to request configuration information and servers to provide it. DHCP performs both functions in a manner similar to BOOTP, but with improvements.

> 因此，DHCP 并没有抛弃 BOOTP，而是以它为基础构建起来。从最简单的形式来看，DHCP 包含两个主要组成部分：地址分配机制，以及允许客户端请求配置信息、服务器提供配置信息的协议。DHCP 实现这两项功能的方式与 BOOTP 相似，但做了诸多改进。

### Overview of DHCP Features / DHCP 特性概述

The most significant differences between BOOTP and DHCP are in the area of address allocation, which is enhanced through the support for dynamic address assignment. Rather than using a static table that absolutely maps hardware addresses to IP addresses, a pool of IP addresses is used to dynamically allocate addresses. Dynamic addressing allows IP addresses to be efficiently allocated, and even shared among devices. At the same time, DHCP still supports static mapping of addresses for devices where this is needed.

> BOOTP 与 DHCP 之间最显著的差异在于地址分配领域——DHCP 通过支持动态地址分配增强了这一功能。它不再使用将硬件地址绝对映射到 IP 地址的静态表，而是使用一个 IP 地址池来动态分配地址。动态寻址使 IP 地址能够得到高效分配，甚至在设备之间共享。同时，对于需要固定地址的设备，DHCP 仍然支持地址的静态映射。

The overall operation and communication between clients and servers are similar to that used by BOOTP, but with changes. The same basic request/reply protocol using UDP was retained for communicating configuration information, but additional message types were created to support DHCP’s enhanced capabilities. BOOTP relay agents can be used by DHCP in a manner very similar to how they are used by BOOTP clients and server. The vendor information extensions from BOOTP were retained as well, but were formalized, renamed DHCP options, and extended to allow the transmission of much more information.

> 客户端与服务器之间的总体操作和通信方式与 BOOTP 相似，但也有所变化。用于传递配置信息的基本请求/应答协议（基于 UDP）得以保留，但新增了更多报文类型以支持 DHCP 的增强功能。DHCP 使用 BOOTP 中继代理的方式也与 BOOTP 客户端和服务器使用它的方式非常相似。来自 BOOTP 的厂商信息扩展同样得到了保留，但被正式规范化、更名为 DHCP 选项（DHCP options），并进行了扩展以支持传输更多信息。

The result of all of this development effort is a widely accepted, universal host configuration protocol for TCP/IP that retains compatibility with BOOTP while significantly extending its capabilities. Today, DHCP is found on millions of networks worldwide. It is used for everything from assigning IP addresses to corporate networks with thousands of hosts, to allowing a home Internet access router to automatically providing the correct Internet configuration information to a single user’s computer.

> 所有这些开发工作的成果是一个被广泛接受的、通用的 TCP/IP 主机配置协议，它在保持与 BOOTP 兼容的同时显著扩展了其功能。如今，全球数百万个网络中都能看到 DHCP 的身影。它既用于为拥有数千台主机的企业网络分配 IP 地址，也用于让家庭互联网接入路由器自动为单个用户的计算机提供正确的互联网配置信息。

> **[Key Concept / 核心概念]** The Dynamic Host Configuration Protocol (DHCP) is the host configuration protocol currently used on modern TCP/IP internetworks. It was based on BOOTP and is similar to its predecessor in many respects, including the use of request/reply message exchanges and a nearly identical message format. However, DHCP includes added functionality, the most notable of which is dynamic address assignment, which allows clients to be assigned IP addresses from a shared pool managed by a DHCP server.
>
> 动态主机配置协议（DHCP）是目前现代 TCP/IP 互联网络上使用的主机配置协议。它基于 BOOTP，在许多方面与其前身相似，包括使用请求/应答报文交互以及几乎相同的报文格式。然而，DHCP 增加了额外的功能，其中最显著的是动态地址分配，它允许从 DHCP 服务器管理的共享地址池中向客户端分配 IP 地址。

The original DHCP specification was revised in March 1997 with the publishing of RFC 2131, also titled “Dynamic Host Configuration Protocol.” This standard defined another new DHCP message (DHCPINFORM) type to allow active IP hosts to request additional configuration information. It also made several other small changes to the protocol. Since that time, numerous other DHCP-related RFCs have been published, most of which either define new DHCP option types (other kinds of information DHCP servers can send to DHCP clients) or slightly refine the way that DHCP is used in particular applications.

> 最初的 DHCP 规范于 1997 年 3 月通过发布 RFC 2131（标题同样为“Dynamic Host Configuration Protocol”）进行了修订。该标准定义了另一种新的 DHCP 报文类型（DHCPINFORM），以允许已处于活动状态的 IP 主机请求额外的配置信息。它还对协议做了其他几处小改动。此后，又发布了众多与 DHCP 相关的 RFC，其中大多数要么定义了新的 DHCP 选项类型（即 DHCP 服务器可发送给客户端的其他种类信息），要么对 DHCP 在特定应用中的使用方式进行了微调。

## DHCP Address Assignment and Allocation Mechanisms / DHCP 地址指派与分配机制

The two main functions of DHCP are to provide a mechanism for assigning addresses to hosts and to provide a method by which clients can request addresses and other configuration data from servers. Both functions are based on the ones implemented in DHCP’s predecessor, BOOTP, but the changes are much more significant in the area of address assignment than they are in communication. It makes sense to start our look at DHCP here, since this will naturally lead us into a detailed discussion of defining characteristic of DHCP: dynamic addressing.

> DHCP 的两项主要功能是：提供向主机指派地址的机制，以及提供让客户端向服务器请求地址和其他配置数据的方法。这两项功能均基于 DHCP 的前身 BOOTP 中所实现的功能，但地址指派方面的变化远比通信方面的变化更为显著。从这里开始了解 DHCP 非常合理，因为这会自然地引导我们详细讨论 DHCP 的标志性特征：动态寻址。

### DHCP Address Allocation / DHCP 地址分配

Providing an IP address to a client is the most fundamental configuration task performed by a host configuration protocol. To provide flexibility for configuring addresses on different types of clients, the DHCP standard includes three different address allocation mechanisms: manual, automatic, and dynamic.

> 为客户端提供 IP 地址是主机配置协议所执行的最基本配置任务。为了给不同类型的客户端配置地址提供灵活性，DHCP 标准包含了三种不同的地址分配机制：手动（manual）、自动（automatic）和动态（dynamic）。

I don’t really care for the names automatic and dynamic allocation, because they don’t do a good job of clearly conveying the differences between these methods. Both methods can be considered automatic, because in each, the DHCP server assigns an address without requiring any administrator intervention. The real difference between them is only in how long the IP address is retained, and therefore, whether a host’s address varies over time. I think better names would be static or permanent automatic allocation and dynamic or temporary automatic allocation.

> 我并不太喜欢“自动分配”和“动态分配”这两个名称，因为它们没能很好地传达这两种方法之间的区别。两者都可以被视为自动的，因为在这两种方式下，DHCP 服务器都会在无需管理员干预的情况下分配地址。它们之间真正的区别仅仅在于 IP 地址的保留时间长短，从而决定了主机的地址是否会随时间变化。我认为更好的称呼应该是“静态（或永久）自动分配”和“动态（或临时）自动分配”。

Regardless of what you call them, all three of these methods exist for configuring IP hosts using DHCP. It is not necessary for administrators to choose one over the others. Instead, they will normally combine the methods, using each where it makes the most sense.

> 无论你如何称呼它们，这三种方法都可用于通过 DHCP 配置 IP 主机。管理员并不需要在它们之间非此即彼；相反，他们通常会结合使用这几种方法，在最合适的场景下选用最合适的方式。

### DHCP Manual Allocation / DHCP 手动分配

With manual allocation, a particular IP address is preallocated to a single device by an administrator. DHCP communicates only the IP address to the device.

> 在手动分配中，管理员会预先将某个特定的 IP 地址分配给单个设备。DHCP 只是将该 IP 地址传达给该设备。

Manual allocation is the simplest method, and it is equivalent to the method BOOTP uses for address assignment, described in the previous chapter. Each device has an address that an administrator gives it ahead of time, and all DHCP does is look up the address in a table and send it to the client for which it is intended. This technique makes the most sense for devices that are mainstays of the network, such as servers and routers. It is also appropriate for other devices that must have a stable, permanent IP address.

> 手动分配是最简单的方法，相当于上一章介绍的 BOOTP 地址指派方式。每台设备都有一个管理员预先给定的地址，DHCP 所做的只是在表中查找该地址并将其发送给对应的客户端。这种技术最适用于网络中的核心支柱设备，例如服务器和路由器。它也适用于其他必须拥有稳定、永久 IP 地址的设备。

Okay, now here’s a fair question you might have. DHCP acts basically like BOOTP in the case of manual allocation. But BOOTP was created for devices that needed help with configuration. Servers and routers are complex devices with their own internal storage, and they obviously don’t need a DHCP server to tell them their IP address as a diskless workstation does, so why bother using DHCP for them at all?

> 好了，你可能有一个很合理的问题：在手动分配的情况下，DHCP 的行为基本就像 BOOTP。但 BOOTP 是为那些需要协助进行配置的设备而创建的。服务器和路由器是复杂的设备，拥有自己的内部存储，它们显然不像无盘工作站那样需要 DHCP 服务器来告知其 IP 地址，那为什么还要费事对它们使用 DHCP 呢？

Well, in fact, you could just manually assign the address to the device directly and tell DHCP to ignore those addresses. However, using DHCP for manual assignments yields a different benefit: an administrative one. It keeps all the IP address information centralized in the DHCP address database, instead of requiring an administrator to go from machine to machine checking addresses and ensuring there are no duplicates. Updates can be made in a single place as well.

> 实际上，你确实可以直接在设备上手动配置地址，并通知 DHCP 忽略这些地址。然而，使用 DHCP 进行手动分配会带来另一项好处：管理上的便利。它把所有 IP 地址信息集中保存在 DHCP 地址数据库中，而无需管理员逐台检查机器的地址以确保没有重复。同时，更新操作也可以在同一个地方统一完成。

### DHCP Dynamic Allocation / DHCP 动态分配

While manual allocation is possible in DHCP, dynamic allocation is its real raison d’etre. With dynamic allocation, DHCP assigns an IP address from a pool of addresses for a limited period of time chosen by the server, or until the client tells the DHCP server that it no longer needs the address. An administrator sets up the pool (usually a range or set of ranges) of IP addresses that are available for use. Each client that is configured to use DHCP contacts the server when it needs an IP address. The server keeps track of which IP addresses are already assigned, and it leases one of the free addresses from the pool to the client. The server decides the amount of time that the lease will last. When the time expires, the client must either request permission to keep using the address (renew the lease) or must get a new one.

> 虽然 DHCP 也支持手动分配，但动态分配才是它真正存在的理由。在动态分配中，DHCP 会从地址池中分配一个 IP 地址，分配时间由服务器决定且是有限的，或者持续到客户端通知 DHCP 服务器它不再需要该地址为止。管理员设置可供使用的 IP 地址池（通常是一个地址范围或一组地址范围）。每台配置为使用 DHCP 的客户端在需要 IP 地址时都会联系服务器。服务器跟踪哪些 IP 地址已经被分配，并从地址池中挑选一个空闲地址租用给客户端。租约的持续时间由服务器决定。当租期届满时，客户端必须要么请求继续使用该地址的许可（续租），要么获取一个新地址。

Dynamic allocation is the method used for most client machines in modern DHCP-enabled IP internetworks. It offers numerous benefits, such as the following:

> 动态分配是现代启用 DHCP 的 IP 互联网络中大多数客户机所采用的方法。它带来了诸多好处，例如以下几点：

- **Automation** Each client can be automatically assigned an IP address when it is needed, without any administrator intervention. Administrators do not need to manually decide which address goes with which client.
  > **自动化**：每台客户端在需要时都可以自动获得一个 IP 地址，无需任何管理员干预。管理员不必手动决定哪个地址分配给哪台客户端。

- **Centralized Management** All the IP addresses are managed by the DHCP server. An administrator can easily look to see which devices are using which addresses and perform other network-wide maintenance tasks.
  > **集中管理**：所有 IP 地址都由 DHCP 服务器管理。管理员可以轻松查看哪些设备正在使用哪些地址，并执行其他全网范围的维护任务。

- **Address Reuse and Sharing** By limiting the amount of time that each device holds an IP address, the DHCP server can ensure that the pool of IP addresses is used only by devices actively using the network. After a period of time, addresses no longer being used are returned to the pool, allowing other devices to use them. This allows an internetwork to support a total number of devices larger than the number of IP addresses available, as long as not all the devices connect to the internetwork at the same time.
  > **地址重用与共享**：通过限制每台设备持有 IP 地址的时间，DHCP 服务器可以确保地址池中的 IP 地址只被当前活跃使用网络的设备占用。一段时间后，不再使用的地址会被回收到地址池中，供其他设备使用。这使得互联网络能够支持的设备总数超过可用 IP 地址的数量，只要这些设备不同时连接到网络即可。

- **Portability and Universality** BOOTP (and DHCP manual allocation) both require that the DHCP server know the identity of each client that connects to it, so the server can find the client’s assigned address. With dynamic allocation, there are no predefined allocations, so any client can request an IP address. This inherently makes dynamic allocation the ideal choice for supporting mobile devices that travel between networks.
  > **可移植性与通用性**：BOOTP（以及 DHCP 手动分配）都要求 DHCP 服务器事先知道每个连接上来的客户端的身份，以便查找分配给该客户端的地址。而在动态分配中，没有预先定义的分配关系，因此任何客户端都可以请求 IP 地址。这使动态分配天生就成为支持在网络间移动的设备的理想选择。

- **Conflict Avoidance** Since IP addresses are all assigned from a pool that is managed by the DHCP server, IP address conflicts are avoided. This, of course, assumes that all the clients use DHCP. The administrator must ensure that the address pool is not used by non-DHCP devices.
  > **避免冲突**：由于所有 IP 地址都从 DHCP 服务器管理的地址池中分配，因此可以避免 IP 地址冲突。当然，这前提是所有客户端都使用 DHCP。管理员必须确保地址池不会被非 DHCP 设备使用。

### DHCP Automatic Allocation / DHCP 自动分配

With the automatic allocation method, DHCP automatically assigns an IP address permanently to a device, selecting it from a pool of available addresses. This method can be used in cases where there are enough IP addresses for each device that may connect to the network, but where devices don’t really care which IP address they use. Once an address is assigned to a client, that device will keep using it. Automatic allocation can be considered a special case of dynamic allocation: It is essentially dynamic allocation where the time limit on the use of the IP address by a client (the lease length) is forever.

> 在自动分配方法中，DHCP 会从可用地址池中选择一个 IP 地址，并永久地自动将其分配给某台设备。这种方法可用于这样一种情况：网络上有足够的 IP 地址可供每台可能接入的设备使用，但这些设备并不关心自己具体使用哪一个 IP 地址。一旦某个地址被分配给客户端，该设备就会一直使用它。自动分配可以被视为动态分配的一种特例：它本质上就是客户端使用 IP 地址的时间限制（租期）为永久的动态分配。

In practice, automatic allocation is not used nearly as much as dynamic allocation, for a simple reason: Automatically assigning an IP address to a device permanently is a risky move. Most administrators feel it is better to use manual allocation for the limited number of machines that really need a permanent IP address assignment and to use dynamic addressing for others.

> 在实践中，自动分配的使用频率远不如动态分配，原因很简单：自动将一个 IP 地址永久分配给设备是一种有风险的做法。大多数管理员认为，最好对确实需要永久 IP 地址的少数机器使用手动分配，而对其他机器使用动态寻址。

> **[Key Concept / 核心概念]** DHCP defines three basic mechanisms for address assignment. Dynamic allocation is the method most often used, and it works by having each client lease an address from a DHCP server for a period of time. The server chooses the address dynamically from a shared address pool. Automatic allocation is like dynamic allocation, but the address is assigned permanently instead of being leased. Manual allocation preassigns an address to a specific device, just as BOOTP does, and is normally used only for servers and other permanent, important hosts.
>
> DHCP 定义了三种基本的地址指派机制。动态分配是最常用的方法，它让每台客户端向 DHCP 服务器租用一段时间的地址；服务器从共享地址池中动态选择该地址。自动分配与动态分配类似，但地址是永久指派而非租用的。手动分配像 BOOTP 一样预先将地址指派给特定设备，通常仅用于服务器和其他永久性的重要主机。

## DHCP Leases / DHCP 租约

Of the three address allocation methods supported by DHCP, dynamic address allocation is by far the most popular and important. The significance of the change that dynamic addressing represents to how IP addresses are used in TCP/IP can be seen in the semantics of how addresses are treated in DHCP. Where conventionally a host was said to own an IP address, when dynamic address allocation is used, hosts are said instead to lease an address.

> 在 DHCP 支持的三种地址分配方法中，动态地址分配无疑是最受欢迎且最重要的一种。动态寻址给 TCP/IP 中 IP 地址使用方式带来的变革意义，从 DHCP 对待地址的语义中就可见一斑。传统上我们说一台主机“拥有”（own）某个 IP 地址，而在使用动态地址分配时，我们改称主机“租用”（lease）一个地址。

The notion of a lease conveys very accurately the difference between dynamic allocation and the other types. A host no longer is strictly entitled to a particular address, with a server merely telling it what the address is. In DHCP, the server remains the real owner of all the IP addresses in the address pool, and it merely gives permission for a client to use the address for a period of time. The server guarantees that it will not try to use the address for another client only during this time. The client is responsible for taking certain actions if it wants to continue using the address. If it does not successfully reacquire permission for using the address after a period of time, it must stop using it or risk creating an IP address conflict on the network.

> “租约”这一概念非常准确地传达了动态分配与其他类型之间的区别。主机不再严格享有对某个特定地址的权利，而服务器也不再只是告诉它地址是什么。在 DHCP 中，服务器始终是地址池中所有 IP 地址的真正所有者，它只是允许客户端在一段时间内使用某个地址。服务器仅在这段时间内保证不会把该地址分配给其他客户端。如果客户端希望继续使用该地址，它有责任采取特定操作。如果在规定时间后未能成功重新获得使用该地址的许可，客户端就必须停止使用它，否则将面临在网络上造成 IP 地址冲突的风险。

> **[Key Concept / 核心概念]** DHCP’s most significant new feature is dynamic allocation, which changes the way that IP addresses are managed. Where in traditional IP each device owns a particular IP address, in DHCP the server owns all the addresses in the address pool, and each client leases an address from the server, usually for only a limited period of time.
>
> DHCP 最重要的新特性是动态分配，它改变了 IP 地址的管理方式。在传统 IP 中，每台设备拥有一个特定的 IP 地址；而在 DHCP 中，服务器拥有地址池中的所有地址，每台客户端向服务器租用地址，且通常只在有限的时间内有效。

### DHCP Lease Length Policy / DHCP 租期策略

When dynamic address allocation is used, the administrator of the network must provide parameters to the DHCP server to control how leases are assigned and managed. One of the most important decisions to be made is the lease length policy of the internetwork: how long the administrator wants client leases to last. This choice will depend on the network, the server, and the clients. The choice of lease time, like so many other networking parameters, comes down to a trade-off between stability and allocation efficiency.

> 在使用动态地址分配时，网络管理员必须向 DHCP 服务器提供参数，以控制租约的分配和管理方式。其中最重要的决策之一是互联网络的租期策略：管理员希望客户端的租约持续多长时间。这一选择取决于网络、服务器和客户端的具体情况。与许多其他网络参数一样，租期长短的选择归根结底是稳定性与分配效率之间的权衡。

The primary benefit of using long lease times is that the addresses of devices are relatively stable. A device doesn’t need to worry about its IP address changing all the time, and neither does its user. This is a significant advantage in many cases, especially when it is necessary for the client to perform certain server functions, accept incoming connections, or use a DNS domain name (ignoring for the moment dynamic DNS capabilities). In those situations, having the IP address of a device moving all over the place can cause serious complications.

> 使用较长租期的主要好处是设备的地址相对稳定。设备及其用户都不必担心 IP 地址频繁变动。这在许多情况下是一个显著优势，尤其是当客户端需要承担某些服务器功能、接受入站连接或使用 DNS 域名时（暂且不考虑动态 DNS 功能）。在这些场景下，设备 IP 地址不断变化会引发严重的复杂问题。

The main drawback of using long leases is that they substantially increase the amount of time that an IP address, once it is no longer needed, is tied up before it can be reused. In the worst-case scenario, the amount of wasted time for an allocation can be almost as long as the lease itself. If we give a device a particular address for six months and after two weeks the device is shut down and no longer used, the IP address that it was using is still unavailable for another five and a half more months.

> 使用较长租期的主要缺点是，一旦某个 IP 地址不再被需要，它被占用且无法重用的时间会大幅增加。在最坏的情况下，一次分配所浪费的时间几乎与整个租期一样长。如果我们给一台设备分配了六个月的租期，而两周后该设备被关机并停用，那么它曾使用的 IP 地址在接下来的五个半月里仍然不可用。

For this reason, many administrators prefer to use short leases. This forces a client to continually renew the lease as long as it needs it. When it stops asking for permission, the address is quickly put back into the pool. This makes shorter leases a better idea in environments where the number of addresses is limited and must be conserved. The drawback is the opposite of the benefit of long leases: constantly changing IP addresses.

> 出于这个原因，许多管理员倾向于使用较短的租期。这会迫使客户端在需要使用地址期间不断续租；一旦它停止请求许可，该地址就会很快被放回地址池中。这使得短租期在地址数量有限且必须节约使用的环境中成为更好的选择。其缺点恰恰与长租期的优点相反：IP 地址会不断变化。

Administrators do not need to pick from short and long lease durations. They can compromise by choosing a number that best suits the network. The following are some examples of lease times and the reasoning behind them:

> 管理员并不一定非要在极短租期和极长租期之间二选一，他们可以通过选择一个最适合当前网络的数值来折中。以下是一些常见租期示例及其背后的考量：

- **One Hour or Less** Ensures maximum IP address allocation efficiency in a very dynamic environment where there are many devices connecting and disconnecting from the network, and the number of IP addresses is limited.
  > **1 小时或更短**：在高度动态的网络环境中（大量设备频繁连接和断开，且 IP 地址数量有限），确保最高的 IP 地址分配效率。

- **One Day** Suitable for situations where guest machines typically stay for a day, to increase IP efficiency when many employees work part time, or otherwise to ensure that every day each client must ask again for permission to use an address.
  > **1 天**：适用于访客设备通常只停留一天的情况，或者在许多员工兼职办公时提高 IP 使用效率，亦或用于确保每台客户端每天都必须重新请求使用地址的许可。

- **Three Days** The default used by Microsoft, which alone makes it a popular choice.
  > **3 天**：微软（Microsoft）所使用的默认值，仅凭这一点它就成为了一个很常见的选择。

- **One Week** A reasonable compromise between the shorter and longer times.
  > **1 周**：较短租期与较长租期之间一个合理的折中方案。

- **One Month** Another compromise, closer to the longer end of the lease time range.
  > **1 个月**：另一种折中方案，偏向租期范围中较长的一端。

- **Three Months** Provides reasonable IP address stability so that addresses don’t change very often in reasonably static environments. Also a good idea if there are many IP addresses available and machines are often turned off for many days or weeks at a time. For example, this duration may be used in a university setting to ensure that IP addresses of returning students are maintained over the summer recess.
  > **3 个月**：在相对静态的环境中提供合理的 IP 地址稳定性，使地址不会频繁变动。如果可用 IP 地址充足，且机器经常连续关机数天或数周，这也是个不错的选择。例如，在大学环境中，可以采用这一租期来确保返校学生的 IP 地址在暑假期间得以保留。

- **One Year** An approximation of an infinite lease.
  > **1 年**：近似于无限租期。

Not only is the administrator not restricted to a limited number of possible lease durations, it is not necessary for the administrator to choose a constant lease length policy for all clients. Depending on the capabilities of the DHCP server, an administrator may select different lease lengths for certain clients. For example, the administrator may decide to use long leases for desktop computers that are permanently assigned to a particular subnet and not moved, and a pool of short-leased addresses for notebook computers and visitors. In some DHCP implementations, this can be done by assigning clients to particular classes. Of course, this requires more work (and may even require multiple servers).

> 管理员不仅不受限于少数几种可选的租期时长，而且也不必为所有客户端选择统一的租期策略。根据 DHCP 服务器的能力，管理员可以为特定客户端选择不同的租期。例如，管理员可以决定对固定分配在某个子网且不移动的台式计算机使用长租期，而为笔记本电脑和访客设置一个短租期地址池。在某些 DHCP 实现中，这可以通过将客户端划分到特定类别来完成。当然，这需要更多的工作量（甚至可能需要部署多台服务器）。

In selecting a lease time policy, the administrator must also bear in mind that, by default, after half the length of a lease, the client will begin attempting to renew the lease. This may make it more advisable to use a longer lease time, to increase the amount of time between when a client tries to renew the lease and when the lease expires. For example, in a network with a single DHCP server, an administrator may want to use leases no shorter than eight hours. This provides a four-hour window for maintenance on the server without leases expiring.

> 在制定租期策略时，管理员还必须牢记：默认情况下，在租期过半后，客户端就会开始尝试续租。因此，使用较长的租期可能更为明智，这样能增加客户端开始尝试续租与租约到期之间的时间间隔。例如，在只有一台 DHCP 服务器的网络中，管理员可能希望将租期设为不少于 8 小时。这样就为服务器维护留出了 4 小时的时间窗口，而不必担心租约在此期间过期。

When a lease is very short, such as minutes or hours, it will typically expire when a client machine is turned off for a period of time, such as overnight. Longer leases will persist across reboots. The client in this case will still contact the DHCP server each time it is restarted to reallocate the address—confirm that it may continue using the address it was assigned.

> 当租期非常短（例如几分钟或几小时）时，如果客户机关机一段时间（如过夜），租约通常会过期。较长的租期则会跨越重启继续有效。在这种情况下，客户端每次重新启动时仍会联系 DHCP 服务器以重新分配（reallocate）该地址——即确认它可以继续使用此前分配给它的地址。

> **[Key Concept / 核心概念]** A key decision that a network administrator using DHCP must make is what the network’s lease length policy will be. Longer leases allow devices to avoid changing addresses too often; shorter leases are more efficient in terms of reallocating addresses that are no longer required. An administrator can choose from a variety of different lease times and may choose longer leases for some devices than for others.
>
> 使用 DHCP 的网络管理员必须做出的一个关键决策是网络的租期策略。较长的租期使设备不必过于频繁地更换地址；较短的租期在回收并重新分配不再需要的地址方面更高效。管理员可以从多种不同的租期时长中进行选择，也可以为某些设备设置比其他设备更长的租期。

### Issues with Infinite Leases / 无限租期的问题

In addition to choosing a particular lease length number, it is possible to specify an infinite lease length duration for certain clients. This effectively turns dynamic allocation into automatic allocation for a particular client. As I said earlier, however, this is generally not done. The reason is that an infinite lease never expires, and as the old saw goes, “Never is a long time.”

> 除了选择具体的租期数值外，还可以为某些客户端指定无限租期。这实际上相当于对该特定客户端将动态分配转变为自动分配。然而，正如我前面所说，通常并不会这么做。原因是无限租期永不过期，而俗话说得好，“永远可是很长的时间”。

Permanently assigning an IP address from a pool is a somewhat risky move, because once assigned, if anything occurs that causes that address to be no longer used, it can never be recovered. A worst-case scenario would be a visitor to a company site who plugs a notebook computer in to the network to check email or transfer a file. If that machine is assigned an IP address using automatic allocation, the visitor will take it with him when he leaves. Obviously, this is not a great idea.

> 从地址池中永久分配一个 IP 地址是相当冒险的做法，因为一旦分配出去，如果发生任何导致该地址不再被使用的情况，它将永远无法被收回。最糟糕的情况莫过于一位来访公司的客人把笔记本电脑接入网络收发邮件或传输文件；如果该机器通过自动分配获得了 IP 地址，访客离开时就会把这个地址“带走”。显然，这并不是个好主意。

For this reason, most administrators prefer to use dynamic allocation instead, with addresses set to a very long time frame, such as a year or two years. This is considered near enough to infinity that it approximates a permanent assignment, but allows an IP address to eventually be recovered if a device stops using it. In such a policy, anything that really, truly needs a permanent assignment is given an address using manual assignment, which requires a conscious decision to dedicate the address to a particular device.

> 出于这个原因，大多数管理员更倾向于使用动态分配，并将租期设为非常长的时间，例如一年或两年。这被认为已经足够接近无限期，可以近似于永久分配，但如果设备停止使用，该 IP 地址最终仍能被收回。在这种策略下，任何真正需要永久地址的设备都会通过手动分配来获得地址，这需要管理员做出明确的决定，将该地址专门留给特定设备。

> **[Related Information / 相关信息]** For a little more information related to lease length selection, see the section on DHCP server implementation problems and issues in Chapter 64.
>
> 关于租期选择的更多信息，请参阅第 64 章中关于 DHCP 服务器实现问题与事项的小节。

## DHCP Lease Life Cycle and Lease Timers / DHCP 租约生命周期与租约定时器

The use of dynamic address allocation in DHCP means a whole new way of thinking about addresses. A client no longer owns an address, but rather leases it. This means that when a client machine is set to use DHCP dynamic addressing, it can never assume that it has an address on a permanent basis. Each time it powers up, it must engage in communications with a DHCP server to begin or confirm the lease of an address. It also must perform other activities over time to manage this lease and possibly terminate it.

> 在 DHCP 中使用动态地址分配意味着需要以全新的方式来看待地址。客户端不再拥有地址，而是租用它。这意味着当客户机设置为使用 DHCP 动态寻址时，它永远不能假设自己永久拥有某个地址。每次开机时，它都必须与 DHCP 服务器通信，以开始或确认地址租约。随着时间推移，它还必须执行其他活动来管理该租约，并在可能的情况下终止它。

Calling dynamic address assignments leases is a good analogy, because a DHCP IP address lease is similar to a real-world lease in a number of respects. For example, when you rent an apartment, you sign the lease. Then you use the apartment for a period of time. Typically, assuming you are happy with the place, you will renew the lease before it expires, so you can keep using it. If by the time you get near the end of the lease the owner of the apartment has not allowed you to renew it, you will probably lease a different apartment to ensure you have somewhere to live. And if you decide, say, to move out of the country, you may terminate the lease and not get another.

> 将动态地址分配称为“租约”是一个很好的类比，因为 DHCP IP 地址租约在许多方面都与现实生活中的租赁合同相似。例如，当你租一套公寓时，你会签署租约，然后在一段时间内使用这套公寓。通常，假设你对这里很满意，你会在租约到期前续租以便继续居住。如果在接近租期结束时房东还没有允许你续租，你大概会另租一套公寓以确保自己有地方住。而如果你决定比如搬到国外去，你可能会终止租约，不再续签。

### DHCP Lease Life Cycle Phases / DHCP 租约生命周期阶段

DHCP leases follow a lease life cycle that generally consists of the following six phases:

> DHCP 租约遵循一个生命周期，通常包含以下六个阶段：

- **Allocation** A client begins with no active lease, and hence, no DHCP-assigned address. It acquires a lease through a process of allocation.
  > **分配（Allocation）**：客户端一开始没有任何有效租约，因此也没有 DHCP 分配的地址。它通过分配过程获取租约。

- **Reallocation** If a client already has an address from an existing lease, then when it reboots or starts up after being shut down, it will contact the DHCP server that granted it the lease to confirm the lease and acquire operating parameters. This is sometimes called reallocation; it is similar to the full allocation process but shorter.
  > **重新分配（Reallocation）**：如果客户端已经从现有租约中获得了一个地址，那么当它重启或关机后再次启动时，它会联系授予该租约的 DHCP 服务器，以确认租约并获取运行参数。这有时被称为重新分配；它与完整的分配过程类似，但更简短。

- **Normal Operation** Once a lease is active, the client functions normally, using its assigned IP address and other parameters during the main part of the lease. The client is said to be bound to the lease and the address.
  > **正常运行（Normal Operation）**：一旦租约生效，客户端就会在租期的主要时段内正常运行，使用所分配的 IP 地址和其他参数。此时称客户端已“绑定”（bound）到该租约和地址。

- **Renewal** After a certain portion of the lease time has expired, the client will attempt to contact the server that initially granted the lease to renew the lease, so it can keep using its IP address.
  > **续租（Renewal）**：在租期经过一定比例后，客户端会尝试联系最初授予租约的服务器以续租，从而继续使用其 IP 地址。

- **Rebinding** If renewal with the original leasing server fails (because, for example, the server has been taken offline), the client will try to rebind to any active DHCP server, in an attempt to extend its current lease with any server that will allow it to do so.
  > **重新绑定（Rebinding）**：如果向原租约服务器续租失败（例如，因为该服务器已下线），客户端会尝试向任何活跃的 DHCP 服务器重新绑定，试图在任何允许的服务器上延长其当前租约。

- **Release** The client may decide at any time that it no longer wishes to use the IP address it was assigned, and may terminate the lease, releasing the IP address. Like the apartment renter moving out of the country, this may be done if a device is moving to a different network, for example. (Of course, unlike DHCP servers, landlords usually don’t let you cancel a lease at your leisure, but hey, no analogy is perfect.)
  > **释放（Release）**：客户端可以在任何时候决定不再使用所分配的 IP 地址，并终止租约、释放该 IP 地址。就像租客搬到国外一样，例如当设备即将移动到另一个网络时，就可能执行此操作。（当然，与 DHCP 服务器不同，房东通常不会让你随心所欲地取消租约，但话说回来，没有哪个类比是完美无缺的。）

Figure 61-1 illustrates the DHCP life cycle using an example that spans three individual leases.

> 图 61-1 通过一个跨越三个独立租约的示例说明了 DHCP 的生命周期。

![Figure 61-1: DHCP life cycle example / 图 61-1：DHCP 生命周期示例](images/fig_61_1.png)

**Figure 61-1: DHCP life cycle example** In this example, the initial lease has a duration of 8 days and begins at day 0. The T1 and T2 timers are set for 4 days and 7 days, respectively. When the T1 timer expires, the client enters the renewal period and successfully renews at day 5 with a new 8-day lease. When this second lease’s T1 timer expires, the client is unable to renew with the original server. It enters the rebinding period when its T2 timer goes off, and it is granted a renewed 8-day lease with a different server. Three days into this lease, it is moved to a different network and no longer needs its leased address, so it voluntarily releases it.

> **图 61-1：DHCP 生命周期示例** 在此示例中，初始租期的持续时间为 8 天，从第 0 天开始。T1 和 T2 定时器分别设置为 4 天和 7 天。当 T1 定时器到期时，客户端进入续租期，并于第 5 天成功续租，获得一个新的 8 天租约。当第二个租约的 T1 定时器到期时，客户端无法向原服务器续租。当其 T2 定时器触发时，客户端进入重新绑定阶段，并从另一台服务器获得了续签的 8 天租约。在该租约进行到第 3 天时，客户端被移动到另一个网络，不再需要所租用的地址，因此它主动释放了该地址。

### Renewal and Rebinding Timers / 续租定时器与重新绑定定时器

The processes of renewal and rebinding are designed to ensure that a client’s lease can be extended before it is scheduled to end, so no loss of functionality or interruption occurs to the user of the client machine. Each time an address is allocated or reallocated, the client starts two timers that control the renewal and rebinding process:

> 续租和重新绑定过程旨在确保客户端的租约能够在预定到期之前得到延长，从而不会导致客户机用户遇到功能丧失或业务中断。每次分配或重新分配地址时，客户端都会启动两个用于控制续租和重新绑定过程的定时器：

- **Renewal Timer (T1)** This timer is set by default to 50 percent of the lease period. When it expires, the client will begin the process of renewing the lease. It is simply called T1 in the DHCP standards.
  > **续租定时器（T1）**：该定时器默认设置为租期的 50%。当它到期时，客户端将开始续租过程。在 DHCP 标准中它被简称为 T1。

- **Rebinding Timer (T2)** This timer is set by default to 87.5 percent of the length of the lease. When it expires, the client will try to rebind, as described in the previous section. It is given the snappy name T2 in the DHCP standards.
  > **重新绑定定时器（T2）**：该定时器默认设置为租期长度的 87.5%。当它到期时，客户端将尝试重新绑定，如上一节所述。在 DHCP 标准中它被赋予了简洁的名字 T2。

Naturally, if the client successfully renews the lease when the T1 timer expires, this will result in a fresh lease, and both timers will be reset. T2 comes into play only if the renewal is not successful. It is possible to change the amount of time to which these timers are set, but obviously T1 must expire before T2, which must expire before the lease itself ends. These usually are not changed from the default, but may be modified in certain circumstances.

> 自然地，如果客户端在 T1 定时器到期时成功续租，就会产生一个新的租约，两个定时器都会被重置。只有在续租不成功时，T2 才会发挥作用。我们可以更改这两个定时器的时长设置，但显然 T1 必须在 T2 之前到期，而 T2 又必须在租约本身到期之前到期。这些值通常不会偏离默认设置，但在特定情况下也可以进行修改。

> **[Key Concept / 核心概念]** DHCP leases follow a conceptual life cycle. The lease is first assigned to the client through a process of allocation; if the device later reboots, it will reallocate the lease. After a period of time controlled by the renewal timer (T1), the device will attempt to renew its lease with the server that allocated it. If this fails, the rebinding timer (T2) will go off, and the device will attempt to rebind the lease with any available server. The client may also release its IP address if it no longer needs it.
>
> DHCP 租约遵循一个概念性的生命周期。租约首先通过分配过程指派给客户端；如果设备后来重启，它会重新分配该租约。在经过由续租定时器（T1）控制的一段时间后，设备会尝试向最初分配地址的服务器续租。如果失败，重新绑定定时器（T2）将会触发，设备将尝试向任何可用的服务器重新绑定租约。如果客户端不再需要其 IP 地址，也可以主动释放它。

The lease life cycle is described in the DHCP standards in the form of states that the client moves through as it acquires a lease, uses it, and then either renews or ends it. The next chapter describes these states and the specific exchanges of messages between a client and server to accomplish different lease activities.

> 在 DHCP 标准中，租约生命周期是以客户端在获取租约、使用租约以及续租或终止租约过程中所经历的状态（states）来描述的。下一章将详细介绍这些状态，以及客户端与服务器之间为完成各种租约活动而进行的具体报文交互。

## DHCP Lease Address Pools, Ranges, and Address Management / DHCP 租约地址池、范围与地址管理

Simpler host configuration methods such as BOOTP (or DHCP manual allocation for that matter) associate a single IP address with each client machine. DHCP dynamic addressing removes this one-to-one correspondence, in favor of flexible address mapping to clients on an as-needed basis. The clients no longer own the addresses, but lease them from the true owner, the server. Thus, a primary job of both a DHCP server and the administrator of that server is to maintain and manage these client addresses.

> 较简单的主机配置方法，如 BOOTP（或者 DHCP 的手动分配），会将单个 IP 地址与每台客户机关联起来。DHCP 动态寻址消除了这种一对一的对应关系，转而采用按需向客户端灵活映射地址的方式。客户端不再拥有这些地址，而是向真正的拥有者——服务器——租用地址。因此，DHCP 服务器及其管理员的一项主要工作就是维护和管理这些客户端地址。

### Address Pool Size Selection / 地址池大小选择

The set of all addresses that a DHCP server has available for assignment is most often called the address pool. The first issue related to address management is ensuring that the address pool is large enough to serve all the clients that will be using the server. The number of addresses required depends on several factors:

> DHCP 服务器可用于分配的所有地址的集合通常被称为地址池（address pool）。与地址管理相关的首要问题是确保地址池足够大，能够服务所有使用该服务器的客户端。所需地址的数量取决于以下几个因素：

- **Number of Clients** This is an obvious factor.
  > **客户端数量**：这是一个显而易见的因素。

- **Stability and Frequency of Use of Clients** If most clients are left on and connected to the network all the time, you will probably need to plan on an address for each one. In contrast, if you are serving part-time employees or consultants who frequently travel, you can get away with sharing a smaller number of addresses.
  > **客户端的稳定性与使用频率**：如果大多数客户端始终保持开机并连接到网络，你可能就需要为每台客户端规划一个地址。相反，如果你服务的是兼职员工或经常出差的顾问，那么共享较少数量的地址也可以应付。

- **Consequences of Overallocation** If having certain clients be unable to get a free address is a problem, you need to more carefully manage the address pool to ensure that you don’t run out of IP addresses. If having a client not get an address is never acceptable, make sure you have as many or more addresses as clients.
  > **超额分配的后果**：如果某些客户端无法获取空闲地址会造成问题，你就需要更仔细地管理地址池，确保 IP 地址不会耗尽。如果绝对不能接受有客户端获取不到地址的情况，就必须保证地址数量不少于客户端数量。

I’m sure you’ve probably noticed that these issues are similar to those that I raised in discussing lease lengths earlier in this chapter. In fact, the two matters are intimately related. Generally speaking, having more addresses gives the administrator the luxury of using longer leases. If you are short on addresses, you probably need to use shorter leases to reduce the chances of any unused addresses continuing to be allocated to devices not needing them.

> 我相信你很可能已经注意到，这些问题与我在本章前面讨论租期时提出的问题非常相似。事实上，这两件事密切相关。一般而言，拥有更多地址可以让管理员有余地使用较长的租期。如果地址紧缺，你可能就需要采用较短的租期，以降低未使用的地址继续被不再需要它的设备占用的几率。

### Lease Address Ranges (Scopes) / 租约地址范围（作用域）

In its simplest form, the address pool takes the form of a list of all addresses that the DHCP server has reserved for dynamic client allocation. Along with each address, the server stores certain parameters, such as a default lease length for the address and other configuration information to be sent to the client when it is assigned that address (for example, a subnet mask and the address of a default router). All of this data is stored in a special database on the server.

> 从最简单的形式来看，地址池就是一张列表，其中包含 DHCP 服务器为动态客户端分配而保留的所有地址。对于每个地址，服务器都会存储某些参数，例如该地址的默认租期，以及在将该地址分配给客户端时要一并发送的其他配置信息（如子网掩码和默认路由器地址）。所有这些数据都存储在服务器上的一个专用数据库中。

Of course, many clients will request addresses from this pool. Most of these clients are equals as far as the DHCP server is concerned, and it doesn’t matter which address each individual client gets. This means most of the information stored with each of the addresses in a pool may be the same, except for the address number itself. Due to this similarity, it would be inefficient to need to specify each address and its parameters individually. Instead, a range of addresses is normally handled as a single group defined for a particular network or subnet. These are not given any particular name in the DHCP standards, but are commonly called scopes. This term has been popularized by Microsoft in its DHCP server implementations. Other operating systems sometimes just call these blocks of addresses ranges, but I prefer scope.

> 当然，会有许多客户端从这个地址池中请求地址。就 DHCP 服务器而言，这些客户端大多是平等的，每台客户端具体获得哪个地址并不重要。这意味着地址池中每个地址所存储的信息，除了地址编号本身之外，大部分可能是相同的。由于这种相似性，逐一单独指定每个地址及其参数会非常低效。相反，通常会将一段地址范围作为一个整体组来处理，并针对特定网络或子网进行定义。DHCP 标准中并没有为它们指定特定名称，但人们通常称之为作用域（scope）。这一术语因微软在其 DHCP 服务器实现中的使用而广为流行。其他操作系统有时只是把这些地址块称为范围（range），但我更倾向于使用“作用域”一词。

> **[Key Concept / 核心概念]** Each DHCP server maintains a set of IP addresses that it uses to allocate leases to clients. These are usually contiguous blocks of addresses assigned to the server by an administrator, called DHCP address ranges or scopes.
>
> 每台 DHCP 服务器都维护着一组用于向客户端分配租约的 IP 地址。这些地址通常是由管理员分配给服务器的连续地址块，被称为 DHCP 地址范围（address ranges）或作用域（scopes）。

The exact method for setting up scopes depends on the particular operating system and DHCP server software. However, each scope definition typically begins by specifying a range of addresses using a starting and an ending IP address. For example, if a company was assigned the IP address block 111.14.56.0/24, the administrator might set up a scope encompassing addresses 111.14.56.20 through 111.14.56.254, as shown in Figure 61-2. Then for that scope, the administrator can set up various parameters to be specified to each client assigned an address from the scope.

> 设置作用域的具体方法取决于特定的操作系统和 DHCP 服务器软件。然而，每个作用域的定义通常都以指定一个起始 IP 地址和结束 IP 地址所构成的地址范围作为开始。例如，如果一家公司被分配了 IP 地址块 111.14.56.0/24，管理员可以设置一个包含 111.14.56.20 至 111.14.56.254 地址的作用域，如图 61-2 所示。随后，管理员可以针对该作用域设置各种参数，用于下发给从该作用域获得地址的每一台客户端。

![Figure 61-2: DHCP scope / 图 61-2：DHCP 作用域](images/fig_61_2.png)

**Figure 61-2: DHCP scope** A single DHCP server scope, encompassing addresses 111.14.56.1 through 111.14.56.254.

> **图 61-2：DHCP 作用域** 单个 DHCP 服务器作用域，涵盖地址 111.14.56.1 至 111.14.56.254。

Why not start at 111.14.56.1? Usually, we will want to set aside certain IP addresses for manual configuration of servers, routers, and other devices requiring a fixed address. One easy way to do that is to simply reserve a block of addresses that aren’t used by DHCP. Alternatively, most DHCP server software will allow you to specify a range but exclude an address or set of addresses from the range. So, we could specify 111.14.56.1 through 111.14.56.254 and individually mark as not available addresses we manually assign. Or we could specify that 111.14.56.1 through 111.14.56.19 are reserved.

> 为什么不从 111.14.56.1 开始呢？通常，我们希望为服务器、路由器以及其他需要固定地址的设备预留出某些 IP 地址，用于手动配置。一种简单的方法就是直接保留一段不被 DHCP 使用的地址块。或者，大多数 DHCP 服务器软件也允许你指定一个地址范围，然后从中排除（exclude）单个或一组地址。因此，我们可以将范围指定为 111.14.56.1 至 111.14.56.254，并将手动分配的地址逐一标记为不可用；或者我们也可以直接指定 111.14.56.1 至 111.14.56.19 为保留地址。

Instead of putting all of its addresses (except excluded ones) in a single scope, a server may use multiple scopes. One common reason for the latter approach is to support more than one subnet on a server. Multiple scopes are also commonly used when multiple DHCP servers are used to serve the same clients. There are two ways to do this: by having either overlapping or non-overlapping scopes.

> 一台服务器可能不会把它的所有地址（排除的地址除外）都放在同一个作用域中，而是使用多个作用域。采用后一种方法的一个常见原因是让一台服务器支持多个子网。当使用多台 DHCP 服务器为同一批客户端提供服务时，也通常会使用多个作用域。实现这一点有两种方式：使用重叠作用域（overlapping scopes）或非重叠作用域（non-overlapping scopes）。

Overlapping scopes allows each server to assign any address from the same pool. However, the DHCP standard doesn’t specify any way for servers to communicate with each other when they assign an address, so if both servers were told they could assign addresses from the same address pool, this could result in both servers trying to assign a particular address to two different devices. As a result, if you are using two DHCP servers (as is often recommended for redundancy reasons), the administrator generally gives them different, non-overlapping scope assignments. Alternatively, the same scope is given to each server, with each server told to exclude from use the addresses the other server is assigning.

> 重叠作用域允许每台服务器从同一个地址池中分配任意地址。然而，DHCP 标准并没有规定服务器在分配地址时彼此通信的方式；因此，如果两台服务器都被告知可以从同一地址池分配地址，就可能导致两台服务器同时尝试将同一个地址分配给两台不同的设备。因此，如果你使用两台 DHCP 服务器（出于冗余考虑，通常建议这样做），管理员一般会为它们分配不同的、互不重叠的作用域。或者，给每台服务器配置相同的作用域，但分别指示每台服务器排除另一台服务器正在分配的地址。

For example, suppose we have two DHCP servers: Server A (the main server) and Server B (the backup). We want to assign most of the addresses to Server A and a few as backup to Server B. We could give both Server A and Server B the scope 111.14.56.1 through 111.14.56.254. We would exclude 111.14.56.1 through 111.14.56.19 from both. Then we would exclude from Server A the range 111.14.56.200 through 111.14.56.254 and exclude from Server B the range 111.14.20 through 111.14.56.199. Figure 61-3 shows how this would work. The main advantage of this method is that if one server goes down, the administrator can quickly remove the exclusion and let the remaining server access all addresses. Also, if one server runs out of addresses while the other has plenty, the allocations can be shifted easily.

> 例如，假设我们有两台 DHCP 服务器：服务器 A（主服务器）和服务器 B（备用服务器）。我们希望把大部分地址分配给服务器 A，把少数地址作为备份分配给服务器 B。我们可以同时给服务器 A 和服务器 B 配置作用域 111.14.56.1 至 111.14.56.254，并在两台服务器上都排除 111.14.56.1 至 111.14.56.19。然后，在服务器 A 上排除 111.14.56.200 至 111.14.56.254 范围，在服务器 B 上排除 111.14.20（原文如此，应为 111.14.56.20）至 111.14.56.199 范围。图 61-3 展示了这种做法的工作方式。该方法的主要优点在于：如果其中一台服务器宕机，管理员可以迅速移除排除项，让剩下的服务器接管所有地址。此外，如果一台服务器地址耗尽而另一台地址充裕，也可以轻松转移分配范围。

![Figure 61-3: DHCP multiple-server non-overlapping scopes / 图 61-3：DHCP 多服务器非重叠作用域](images/fig_61_3.png)

**Figure 61-3: DHCP multiple-server non-overlapping scopes** DHCP Servers A and B have been assigned non-overlapping scopes to ensure that they do not conflict. This has been done by starting with the same scope definition for both. The common reserved range is excluded from each. Then Server A has Server B’s address range excluded (hatched area at right in the top bar), and Server B has Server A’s range excluded (hatched area in the middle at bottom).

> **图 61-3：DHCP 多服务器非重叠作用域** DHCP 服务器 A 和 B 被分配了互不重叠的作用域，以确保它们不会发生冲突。实现方式是首先为两台服务器配置相同的作用域定义，然后从两者中都排除公共保留范围；接着在服务器 A 中排除服务器 B 的地址范围（上方长条右侧的阴影区域），在服务器 B 中排除服务器 A 的地址范围（下方长条中间的阴影区域）。

### Other Issues with Address Management / 地址管理的其他问题

There are many other issues related to address management, which start to get into the guts of DHCP server implementation. For example, as was the case with BOOTP, we may need to use relay agents when the DHCP server is responsible for addresses on a subnet different from its own. There are also special DHCP features that affect how addresses are managed. For example, the DHCP conflict detection feature can actually allow two servers to have overlapping scopes, despite what I said in the previous section. Chapter 64, which covers DHCP implementation and features, describes these issues in more detail.

> 还有许多与地址管理相关的其他问题，它们开始触及 DHCP 服务器实现的核心细节。例如，与 BOOTP 的情况一样，当 DHCP 服务器负责为其所在子网之外的子网分配地址时，我们可能需要使用中继代理。此外还有一些特殊的 DHCP 特性会影响地址的管理方式。例如，尽管我在上一节中有所说明，但 DHCP 冲突检测（conflict detection）特性实际上可以允许两台服务器拥有重叠的作用域。介绍 DHCP 实现与特性的第 64 章将更详细地讨论这些问题。

> **[Key Concept / 核心概念]** If a site has multiple DHCP servers, they can be set up with either overlapping or non-overlapping scopes. Overlapping scopes allow each server to assign from the same pool, providing flexibility, but raising the possibility of two clients being assigned the same address unless a feature such as server conflict detection is employed. Non-overlapping scopes are safer because each server has a dedicated set of addresses for its use, but this means one server could run out of addresses while the other still has plenty, and if a server goes down, its addresses will be temporarily unallocatable.
>
> 如果一个站点拥有多台 DHCP 服务器，既可以将它们配置为重叠作用域，也可以配置为非重叠作用域。重叠作用域允许每台服务器从同一地址池中分配地址，从而提供了灵活性，但除非采用诸如服务器冲突检测之类的特性，否则可能会导致两台客户端被分配到相同的地址。非重叠作用域更为安全，因为每台服务器都拥有专供自己使用的一组地址；不过这意味着一台服务器可能会耗尽地址而另一台仍然充裕，而且如果某台服务器宕机，其负责的地址将暂时无法分配。

# Chapter 62: DHCP Configuration and Operation / 第 62 章：DHCP 配置与操作

The big news in DHCP is dynamic address allocation, along with the concept of address leasing. It is this new functionality that makes DHCP significantly more complex than its predecessor, the Boot Protocol (BOOTP). BOOTP is a simple request/reply protocol—a server only needs to look up a client’s hardware address and send back the client’s assigned IP address and other parameters. In contrast, DHCP clients and servers must do much more to carry out both parameter exchange and the many tasks needed to manage IP address leasing.

> DHCP 的重大革新在于动态地址分配以及地址租用（address leasing）的概念。正是这一新功能使 DHCP 远比其前身引导协议（BOOTP）复杂。BOOTP 是一种简单的请求/应答协议——服务器只需查找客户端的硬件地址，然后返回分配给该客户端的 IP 地址及其他参数。相比之下，DHCP 客户端和服务器必须执行多得多的工作，既要完成参数交换，又要完成管理 IP 地址租用所需的众多任务。

In this chapter, I delve into the nuts and bolts of how DHCP operates. I begin with two background topics. The first provides an overview of the responsibilities of clients and servers in DHCP, and shows in general terms how they relate to each other. The second discusses DHCP configuration parameters and how they are stored and communicated.

> 在本章中，我将深入探讨 DHCP 运行的具体细节。首先介绍两个背景主题：第一个主题概述 DHCP 中客户端与服务器的职责，并从总体上说明它们之间的关系；第二个主题讨论 DHCP 配置参数及其存储与通信方式。

In the rest of the chapter, I illustrate the operation of DHCP in detail. I explain the DHCP client finite state machine, which will give you a high-level look at the entire client lease life cycle, including address allocation, reallocation, renewal, rebinding, and optionally, lease termination. This theoretical description is then used as the basis for several topics that explain the actual processes by which DHCP client lease activities occur. These show the specific actions taken by both client and server and when and how DHCP messages are created and sent. The last part of the chapter describes the special mechanism by which a device not using DHCP for address allocation can request configuration parameters.

> 在本章其余部分，我将详细说明 DHCP 的运行过程。我会先解释 DHCP 客户端有限状态机（FSM），让你从宏观上了解整个客户端租约生命周期，包括地址分配、重新分配、续租、重新绑定以及可选的租约终止。随后，这一理论描述将作为几个主题的基础，用来说明 DHCP 客户端各项租约活动的实际流程，展示客户端和服务器各自采取的具体操作，以及 DHCP 报文在何时、如何创建并发送。本章最后一部分将介绍一种特殊机制：不使用 DHCP 进行地址分配的设备如何请求配置参数。

## DHCP Overview of Client and Server Responsibilities / DHCP 客户端与服务器职责概述

DHCP is the newest and most current TCP/IP host configuration protocol. However, as you saw in the previous chapter, it wasn’t built from scratch—it was designed as an extension of BOOTP. In many ways, DHCP is like BOOTP with more features, and this can be seen in the basic setup of the protocol and how it works.

> DHCP 是最新、最现代的 TCP/IP 主机配置协议。不过，正如上一章所述，它并非从零构建，而是作为 BOOTP 的扩展而设计的。在很多方面，DHCP 就像是功能更丰富的 BOOTP，这一点从该协议的基本架构和工作原理中都可以看出来。

Both BOOTP and DHCP are designed based on the common TCP/IP model of client/server operation (see Chapter 8). In any interaction, one device plays the role of client and the other server. Each has specific responsibilities and must send and receive messages following the protocol described in the DHCP standard. The difference is that where BOOTP involves relatively little work for servers and clients and uses a simple single-message exchange for communication, DHCP requires that both servers and clients do more, and it uses several types of message exchanges.

> BOOTP 和 DHCP 均基于常见的 TCP/IP 客户端/服务器运行模型（见第 8 章）设计。在任何一次交互中，一台设备充当客户端，另一台充当服务器。双方各有特定职责，且必须遵循 DHCP 标准规定的协议来发送和接收报文。区别在于：BOOTP 对服务器和客户端的工作要求相对较少，仅使用简单的单次报文交换进行通信；而 DHCP 要求服务器和客户端承担更多工作，并使用多种类型的报文交换。

### DHCP Server Responsibilities / DHCP 服务器职责

A DHCP server is a network device that has been programmed to provide DHCP services to clients. The server plays a central role in DHCP because DHCP’s main function is host configuration, and the server configures hosts (clients) that communicate with it. Smaller networks may have only a single server to support many clients, while larger networks may use multiple servers. Regardless of the number of servers, each will usually service many clients.

> DHCP 服务器是经编程后用于向客户端提供 DHCP 服务的网络设备。由于 DHCP 的主要功能是主机配置，而服务器负责配置与其通信的主机（客户端），因此服务器在 DHCP 中扮演核心角色。小型网络可能仅使用一台服务器来支持众多客户端，而大型网络可能使用多台服务器。无论服务器数量多少，每台服务器通常都会服务于大量客户端。

The following are the key responsibilities of servers in making DHCP work:

> 以下是服务器使 DHCP 正常运转的关键职责：

- **Address Storage and Management** DHCP servers are the owners of the addresses used by all DHCP clients. The server stores the addresses and manages their use, keeping track of which addresses have been allocated and which are still available.

> - **地址存储与管理** DHCP 服务器是所有 DHCP 客户端所使用地址的拥有者。服务器存储这些地址并管理其使用情况，跟踪哪些地址已被分配、哪些仍可供使用。

- **Configuration Parameter Storage and Management** DHCP servers also store and maintain other parameters that are intended to be sent to clients when requested. Many of these are important configuration values that specify in detail how a client is to operate.

> - **配置参数存储与管理** DHCP 服务器还存储并维护其他拟在客户端请求时发送给客户端的参数。其中许多都是重要的配置值，详细规定了客户端应当如何运行。

- **Lease Management** DHCP servers use leases to dynamically allocate addresses to clients for a limited time. The DHCP server maintains information about each of the leases it has granted to clients, as well as policy information such as lease lengths.

> - **租约管理** DHCP 服务器使用租约在有限时间内将地址动态分配给客户端。DHCP 服务器维护其已授予客户端的每一条租约的信息，以及租约时长等策略信息。

- **Response to Client Requests** DHCP servers respond to different types of requests from clients to implement the DHCP communication protocol. This includes assigning addresses; conveying configuration parameters; and granting, renewing, and terminating leases.

> - **响应客户端请求** DHCP 服务器响应来自客户端的不同类型请求以实现 DHCP 通信协议，包括分配地址、传递配置参数，以及授予、续订和终止租约。

- **Administration Services** To support all of its other responsibilities, the DHCP server includes functionality to allow a human administrator to enter, view, change, and analyze addresses, leases, parameters, and all other information needed to run DHCP.

> - **管理服务** 为了支持所有其他职责，DHCP 服务器还包含相应功能，使人工管理员能够录入、查看、修改和分析地址、租约、参数以及运行 DHCP 所需的全部其他信息。

### DHCP Client Responsibilities / DHCP 客户端职责

A DHCP client is any device that sends DHCP requests to a server to obtain an IP address or other configuration information. Due to the advantages of DHCP, most host computers on TCP/IP internetworks today include DHCP client software, making them potential DHCP clients if their administrator chooses to enable the function. There are several main responsibilities of a DHCP client:

> DHCP 客户端是向服务器发送 DHCP 请求以获取 IP 地址或其他配置信息的任意设备。鉴于 DHCP 的优势，当今 TCP/IP 互联网上的大多数主机都内置了 DHCP 客户端软件，只要管理员选择启用该功能，它们就能成为 DHCP 客户端。DHCP 客户端主要有以下几项职责：

- **Configuration Initiation** The client takes the active role by initiating the communication exchange that results in it being given an IP address and other parameters. The server, in contrast, is passive and will not really do anything for the client until the client makes contact.

> - **配置发起** 客户端扮演主动角色，率先发起通信交换，从而获取 IP 地址及其他参数。相比之下，服务器是被动的，在客户端主动联系之前不会为客户端执行任何实际操作。

- **Configuration Parameter Management** The client maintains parameters that pertain to its configuration, some or all of which may be obtained from a DHCP server.

> - **配置参数管理** 客户端维护与其配置相关的参数，这些参数中的一部分或全部可能来自 DHCP 服务器。

- **Lease Management** Assuming its address is dynamically allocated, the client keeps track of the status of its own lease. It is responsible for renewing the lease at the appropriate time, rebinding if renewal is not possible, and terminating the lease early if the address is no longer needed.

> - **租约管理** 假定其地址是动态分配的，客户端会跟踪自身租约的状态。它负责在适当的时候续租，在无法续租时重新绑定，以及在不再需要该地址时提前终止租约。

- **Message Retransmission** Since DHCP uses the unreliable User Datagram Protocol (UDP, see Chapter 44) for messaging, clients are responsible for detecting message loss and retransmitting requests if necessary.

> - **报文重传** 由于 DHCP 使用不可靠的用户数据报协议（UDP，见第 44 章）传递报文，客户端负责检测报文丢失并在必要时重传请求。

### DHCP Client/Server Roles / DHCP 客户端/服务器角色

The DHCP server and client obviously play complementary roles. The server maintains configuration parameters for all clients. Each client maintains its own parameters, as discussed in the next section.

> DHCP 服务器与客户端显然扮演着互补的角色。服务器维护所有客户端的配置参数；每个客户端则维护自身的参数，这将在下一节讨论。

IP address assignment and lease creation, renewal, rebinding, and termination are accomplished through specific exchanges using a set of eight DHCP message types, as discussed in the “DHCP General Operation and Client Finite State Machine” and “DHCP Lease Allocation, Reallocation, and Renewal” sections later in this chapter. To accomplish this messaging, special rules are followed to generate, address, and transport messages, as explained in Chapter 63.

> IP 地址分配以及租约的创建、续租、重新绑定和终止，都是通过使用一组共八种 DHCP 报文类型进行特定交换来完成的，详见本章后面的“DHCP 总体运行与客户端有限状态机”和“DHCP 租约分配、重新分配与续租”两节。为实现这种报文通信，需要遵循专门的规则来生成、寻址和传输报文，相关内容将在第 63 章中说明。

### DHCP Relay Agents / DHCP 中继代理

Like BOOTP, DHCP also supports a third type of device: the relay agent. Relay agents are neither clients nor servers, but rather intermediaries that facilitate cross-network communication between servers and clients. They are described in more detail in Chapter 64 (where you can also find more of the implementation details of servers and clients).

> 与 BOOTP 一样，DHCP 也支持第三类设备：中继代理（relay agent）。中继代理既不是客户端也不是服务器，而是促进服务器与客户端之间跨网络通信的中介。第 64 章将对中继代理作更详细的介绍（你也可以在那里找到更多关于服务器和客户端的实现细节）。

> **[Key Concept / 核心概念]** DHCP servers are devices programmed to provide DHCP services to clients. They manage address information and other parameters and respond to client configuration requests. DHCP clients are TCP/IP devices that have been set to use DHCP to determine their configuration. They send requests and read responses, and are responsible for managing their own leases, including renewing or rebinding a lease when necessary.
>
> DHCP 服务器是经编程后向客户端提供 DHCP 服务的设备。它们管理地址信息及其他参数，并响应客户端的配置请求。DHCP 客户端是被设置为使用 DHCP 来确定自身配置的 TCP/IP 设备。它们发送请求并读取响应，并负责管理自己的租约，包括在必要时对租约进行续租或重新绑定。

## DHCP Configuration Parameters, Storage, and Communication / DHCP 配置参数、存储与通信

One of the more important oversights in DHCP’s predecessor, BOOTP, was that it allowed a server to tell a client only three pieces of information: its IP address, the name of the server it could use to download a boot file, and the name of the boot file to use. This was a result of BOOTP’s legacy as a protocol created primarily to let diskless workstations be bootstrapped.

> DHCP 前身 BOOTP 的一个较重要疏漏在于，它只允许服务器向客户端告知三项信息：客户端的 IP 地址、可用于下载引导文件的服务器名称，以及要使用的引导文件名称。这是 BOOTP 作为主要面向无盘工作站引导而设计的协议所遗留的局限。

Obviously, the IP address is a very important parameter, but in modern networks it isn’t the only one that a client needs to be given for it to function properly. A typical host needs to be given other essential information to allow it to know how it should operate on its local network and interact with other devices. For example, it needs to know the address of a default local router, the subnet mask for the subnet it is on, parameters for creating outgoing IP datagrams, and much more.

> 显然，IP 地址是一个非常重要的参数，但在现代网络中，它并不是客户端正常运行所需的唯一参数。典型主机还需要获得其他关键信息，以便了解如何在本地网络上运行以及如何与其他设备交互。例如，它需要知道默认本地路由器的地址、所在子网的子网掩码、用于创建出站 IP 数据报的参数等等。

### Configuration Parameter Management / 配置参数管理

The inability to specify additional configuration parameters in BOOTP was resolved by using the special BOOTP Vendor-Specific Area for vendor-independent vendor information fields, as first defined in RFC 1048. In DHCP, this idea has been extended further, and more important, formalized, as part of the effort to make DHCP a more general-purpose configuration tool. Configuration parameter storage, maintenance, and communication are no longer optional features; they are an essential part of the host configuration process.

> BOOTP 无法指定额外配置参数的问题，最初通过 RFC 1048 定义的特殊“BOOTP 厂商特定区域”（Vendor-Specific Area）来存放与厂商无关的厂商信息字段得以解决。在 DHCP 中，为了将其打造成更通用的配置工具，这一理念得到了进一步扩展，更重要的是被正式标准化。配置参数的存储、维护和通信不再是可选功能，而是主机配置过程中不可或缺的一部分。

Just as DHCP servers are the bosses that own and manage IP addresses, they also act as the repository for other configuration parameters that belong to DHCP clients. This centralization of parameter storage provides many of the same benefits that centralizing IP addresses in DHCP does: Administrators can check and adjust parameters in a single place, rather than needing to go to each client machine.

> 正如 DHCP 服务器是拥有并管理 IP 地址的“总管”一样，它们也充当属于 DHCP 客户端的其他配置参数的存储库。这种参数的集中存储带来了与 DHCP 集中管理 IP 地址相同的诸多好处：管理员可以在一处检查和调整参数，而不必逐台前往每台客户端机器。

Each DHCP server is programmed with parameters that are to be communicated to clients in addition to an IP address when an address is assigned. Alternatively, a client that has already been assigned an address using some other mechanism may still query the DHCP server to get parameter information, using the DHCPINFORM message type. (This was actually added to the protocol in RFC 2131; it was not in the original DHCP standard.)

> 每台 DHCP 服务器都预先配置了除 IP 地址之外、在分配地址时需一并传递给客户端的参数。此外，已经通过其他机制获得地址的客户端，仍然可以使用 `DHCPINFORM` 报文类型向 DHCP 服务器查询参数信息。（该报文类型实际上是在 RFC 2131 中加入协议的，最初的 DHCP 标准中并未包含它。）

### Parameter Storage / 参数存储

The exact method of storage of client parameters is to some extent implementation-dependent. Typically, there will be some parameters that apply to all clients. For example, on a small network with only one router, that router will probably be the default router for every DHCP client, regardless of address.

> 客户端参数的具体存储方式在一定程度上取决于实现。通常会有一些适用于所有客户端的参数。例如，在只有一个路由器的小型网络中，无论客户端地址如何，该路由器很可能都是每个 DHCP 客户端的默认路由器。

The DHCP server will also have certain parameters that are client-specific. The IP address itself is an obvious example, but there are other parameters that may apply to only certain clients on a network. These parameters are stored in some sort of a database and indexed using a particular client identifier. The default identifier consists of the client’s IP subnet number and its hardware address. Thus, when a server gets a request from a particular subnet, it can use the client’s hardware address in the request to look up client-specific parameters and return them. The client identifier can be changed if a different identification scheme is desired.

> DHCP 服务器还会保存某些特定于客户端的参数。IP 地址本身就是一个明显的例子，但还有一些其他参数可能只适用于网络上的部分客户端。这些参数存储在某种数据库中，并通过特定的客户端标识符（client identifier）进行索引。默认标识符由客户端的 IP 子网号和硬件地址组成。因此，当服务器收到来自特定子网的请求时，可以利用请求中的客户端硬件地址查找特定于该客户端的参数并将其返回。如果希望采用不同的标识方案，也可以更改客户端标识符。

Clients are also responsible for storing their own parameters. Many of these will be obtained from the DHCP server, although some may be supplied in other ways. The specific implementation of the client determines which parameters it considers important and how they are discovered.

> 客户端也负责存储自身的参数。其中许多参数从 DHCP 服务器获取，不过有些也可能通过其他方式提供。客户端的具体实现决定了它认为哪些参数重要以及如何发现这些参数。

### Configuration Parameter Communication / 配置参数通信

Communication of configuration parameters between DHCP clients and servers is accomplished using DHCP options, which replace BOOTP vendor information fields. A number of options were defined when DHCP was first created, and additional new ones have been created over the years.

> DHCP 客户端与服务器之间的配置参数通信是通过 DHCP 选项（DHCP options）实现的，它取代了 BOOTP 的厂商信息字段。DHCP 最初创建时定义了若干选项，多年来又陆续新增了更多选项。

Today, there are several dozen DHCP options. Obviously, the ability to have so many different parameters automatically delivered to a client provides a great deal of host configuration flexibility to administrators. DHCP options are described further in Chapter 63.

> 如今已有数十个 DHCP 选项。显然，能够将如此多不同的参数自动下发给客户端，为管理员提供了极大的主机配置灵活性。第 63 章将对 DHCP 选项作进一步介绍。

## DHCP General Operation and the Client Finite State Machine / DHCP 总体运行与客户端有限状态机

Dynamic address allocation is probably the most important new capability introduced by DHCP. In the previous chapter, I discussed the significance of the change from IP address ownership to IP address leasing. I also provided a high-level look of the activities involved in leasing, by providing an overview of the DHCP lease life cycle.

> 动态地址分配可能是 DHCP 引入的最重要的新能力。在上一章中，我讨论了从 IP 地址“所有权”转变为 IP 地址“租用”的重要意义，并通过概述 DHCP 租约生命周期，从宏观上介绍了租用涉及的各项活动。

An overview of this sort is useful to get a general handle on how leases work, but to really understand the mechanics of DHCP address assignment and client/server communication, you need more details on how the devices behave and the messages they send. One tool often employed by networking engineers to describe a protocol is a theoretical model called a finite state machine (FSM). Using this technique, the protocol’s specific behavior is illustrated by showing the different states a device can be in, what possible transitions exist from one state to another, what events cause transitions to occur, and what actions are performed in response to an event. The TCP operational overview contains more general background information on FSMs (see Chapter 47).

> 这类概述有助于总体把握租约的工作方式，但要真正理解 DHCP 地址分配以及客户端/服务器通信的机理，还需要更详细地了解设备的行为及所发送的报文。网络工程师常用来描述协议的一种工具是称为有限状态机（FSM）的理论模型。借助这一技术，可以通过展示设备可能处于的不同状态、状态之间可能存在的转换、触发转换的事件以及针对事件执行的动作，来阐明协议的具体行为。TCP 运行概述中包含更多关于 FSM 的通用背景信息（见第 47 章）。

The DHCP standard uses an FSM to describe the lease life cycle from the perspective of a DHCP client. The client begins in an initial INIT state where it has no lease and then transitions through various states as it acquires, renews, rebinds, and/or releases its IP address. The FSM also indicates which message exchanges occurs between the server and client at various stages.

> DHCP 标准使用一个 FSM 从 DHCP 客户端的视角来描述租约生命周期。客户端从没有任何租约的初始 `INIT` 状态开始，随后在获取、续租、重新绑定和/或释放 IP 地址的过程中经历各种状态转换。FSM 还指明了不同阶段服务器与客户端之间发生哪些报文交换。

> **[Note / 注意]** The DHCP standard does not describe the DHCP server’s behavior in the form of a FSM; only the client’s is described this way.
>
> DHCP 标准并未以 FSM 的形式描述 DHCP 服务器的行为，只有客户端的行为是这样描述的。

Some people think FSMs are a little dense and hard to understand, and I can see why. You can skip this topic, of course, but I think the FSM provides a useful way of illustrating in a comprehensive way most of the behavior of a DHCP client.

> 有些人觉得 FSM 有点晦涩难懂，我也能理解这种感受。当然，你可以跳过这一主题，但我认为 FSM 提供了一种非常有效的方式，能够全面展示 DHCP 客户端的绝大部分行为。

Table 62-1 describes each of the DHCP client states, and summarizes the messages sent and received by the client in each, as well as showing the state transitions that occur in response. The FSM’s states, events, and transitions are easier to envision in Figure 62-1, which also incorporates a shading scheme so you can see which states are associated with each of the main DHCP processes.

> 表 62-1 描述了每个 DHCP 客户端状态，总结了客户端在各状态下发送和接收的报文，并展示了响应发生的状态转换。在图 62-1 中，FSM 的状态、事件和转换更易于直观理解；该图还使用了底色分区方案，以便你看出哪些状态与各个主要的 DHCP 流程相关联。

![Table 62-1: DHCP Client Finite State Machine (FSM) States](images/table_62_1.png)

![Table 62-1: DHCP Client Finite State Machine (FSM) States (continued)](images/table_62_1_cont.png)

![Figure 62-1: DHCP client finite state machine / 图 62-1：DHCP 客户端有限状态机](images/fig_62_1.png)

**Figure 62-1: DHCP client finite state machine** This diagram shows the finite state machine (FSM) used by DHCP clients. The shaded background areas show the transitions taken by a DHCP client as it moves through the four primary DHCP processes: allocation, reallocation, renewal, and rebinding.

> **图 62-1：DHCP 客户端有限状态机** 本图展示了 DHCP 客户端所使用的有限状态机（FSM）。阴影背景区域显示了 DHCP 客户端在经历四个主要 DHCP 流程——分配、重新分配、续租和重新绑定——时所进行的状态转换。

This is just a summary of the FSM, and it does not show every possible event and transition, since it is complex enough already. For example, if a client that received two offers in the SELECTING state receives a DHCPNAK from its chosen server in the REQUESTING state, it may choose to send a new DHCPREQUEST to its second choice, instead of starting over from scratch. Also, the client must have logic that lets it time out if it receives no reply to sent messages in various states, such as not receiving any offers in the SELECTING state. The next sections discuss these matters in more detail.

> 以上只是对 FSM 的概述；由于它本身已经足够复杂，因此并未列出所有可能的事件和转换。例如，如果客户端在 `SELECTING` 状态下收到了两个要约（offer），随后在 `REQUESTING` 状态下收到所选服务器发来的 `DHCPNAK`，它可能会选择向第二个备选服务器发送新的 `DHCPREQUEST`，而不是从头开始。此外，客户端还必须具备超时逻辑，以便在各个状态下发出的报文未收到任何回复时进行超时处理，例如在 `SELECTING` 状态下未收到任何要约。接下来的各节将更详细地讨论这些问题。

Also note that this FSM applies to dynamically allocated clients—that is, ones with conventional leases. A device configured using automatic allocation will go through the same basic allocation process, but does not need to renew its lease. The process for manual allocation is somewhat different.

> 另请注意，该 FSM 适用于采用动态分配的客户端，即拥有常规租约的客户端。使用自动分配方式配置的设备会经历相同的基本分配流程，但不需要续租。手动分配的流程则有所不同。

## DHCP Lease Allocation, Reallocation, and Renewal / DHCP 租约分配、重新分配与续租

To implement DHCP, an administrator must first set up a DHCP server and provide it with configuration parameters and policy information: IP address ranges, lease length specifications, and configuration data that DHCP hosts will need to be delivered to them. Host devices can then have their DHCP client software enabled, but nothing will happen until the client initiates communication with the server. When a DHCP client starts up for the first time, or when it has no current DHCP lease, it will be in an initial state where it doesn’t have an address and needs to acquire one. It will do so by initiating the process of lease allocation.

> 要实施 DHCP，管理员必须首先搭建 DHCP 服务器，并为其提供配置参数和策略信息：IP 地址范围、租约长度规格，以及需要下发给 DHCP 主机的配置数据。随后可以在主机设备上启用 DHCP 客户端软件，但在客户端主动发起与服务器的通信之前，不会发生任何事情。当 DHCP 客户端首次启动，或者当前没有任何 DHCP 租约时，它会处于没有地址且需要获取地址的初始状态。它将通过发起租约分配流程来获取地址。

Before we examine the steps in the lease allocation, reallocation, and renewal processes, I need to clarify some issues related to DHCP lease communications. First, DHCP assumes that clients will normally broadcast messages, since they don’t know the address of servers when they initiate contact, but that servers will send replies back unicast to the client. This can be done even before the client has an IP address, by sending the message at the link layer. Some clients don’t support this and require that messages to them be broadcast instead.

> 在研究租约分配、重新分配和续租流程的具体步骤之前，我需要澄清与 DHCP 租约通信有关的几个问题。首先，DHCP 假设客户端通常广播发送报文（因为发起联系时它不知道服务器的地址），而服务器则以单播方式将回复发回客户端。即使在客户端尚未拥有 IP 地址时，也可以通过在链路层发送报文来做到这一点。有些客户端不支持这种方式，因此要求发给它们的报文改为广播。

DHCP uses many of the same basic fields as BOOTP, but much of the extra information the protocol requires is carried in DHCP options. Some of these options aren’t really optional, despite the name—they are needed for the basic function of DHCP. An obvious example is the DHCP Message Type option, which is what specifies the message type itself.

> DHCP 使用了许多与 BOOTP 相同的基本字段，但协议所需的大量额外信息都承载在 DHCP 选项中。尽管名为“选项”，其中一些其实并非可选——它们是实现 DHCP 基本功能所必需的。一个明显的例子就是 DHCP Message Type（DHCP 报文类型）选项，它正是用来指明报文类型本身的。

The details of how messages are created and addressed, along with a full description of all DHCP fields and options, are presented in Chapter 63.

> 关于报文如何创建和寻址的细节，以及所有 DHCP 字段和选项的完整说明，将在第 63 章中介绍。

> **[Note / 注意]** I have assumed that no relay agents are in use here. See the discussion of DHCP/BOOTP relay agents in Chapter 60 for more on how they change the allocation process (and other processes).
>
> 这里假设未使用中继代理。有关中继代理如何改变分配流程（及其他流程）的更多信息，请参阅第 60 章关于 DHCP/BOOTP 中继代理的讨论。

### Initial Lease Allocation Process / 初始租约分配流程

The following are the basic steps taken by a DHCP client and server in the initial allocation of an IP address lease, focusing on the most important tasks each device performs (see Figure 62-2).

> 以下是 DHCP 客户端和服务器在首次分配 IP 地址租约时采取的基本步骤，重点介绍每台设备执行的最重要任务（见图 62-2）。

#### 1. Client Creates DHCPDISCOVER Message / 1. 客户端创建 DHCPDISCOVER 报文

The client begins in the INIT (initialization) state. It has no IP address and doesn’t even know whether or where a DHCP server may be on the network. To find one, it creates a DHCPDISCOVER message, including the following information:

> 客户端从 `INIT`（初始化）状态开始。它没有 IP 地址，甚至不知道网络中是否存在 DHCP 服务器或位于何处。为了找到服务器，它会创建一个 `DHCPDISCOVER` 报文，其中包含以下信息：

- Its own hardware address in the CHAddr field of the message, to identify itself

> - 在报文的 `CHAddr` 字段中填入自身的硬件地址，以标识自己

- A random transaction identifier, put into the XID field (used to identify later messages as being part of the same transaction)

> - 在 `XID` 字段中放入一个随机的事务标识符（用于标识后续报文属于同一事务）

Optionally, the client may request a particular IP address using a Requested IP Address DHCP option, a particular lease length using an IP Address Lease Time option, and/or specific configuration parameters by including a Parameter Request List option in the message

> 作为可选项，客户端可以使用 Requested IP Address（请求 IP 地址）DHCP 选项请求特定 IP 地址，使用 IP Address Lease Time（IP 地址租期）选项请求特定租约长度，和/或在报文中包含 Parameter Request List（参数请求列表）选项以请求特定的配置参数。

#### 2. Client Sends DHCPDISCOVER Message / 2. 客户端发送 DHCPDISCOVER 报文

The client broadcasts the DHCPDISCOVER message on the local network. The client transitions to the SELECTING state, where it waits for replies to its message.

> 客户端在本地网络上广播发送 `DHCPDISCOVER` 报文，随后转换到 `SELECTING` 状态，等待对该报文的回复。

#### 3. Servers Receive and Process DHCPDISCOVER Message / 3. 服务器接收并处理 DHCPDISCOVER 报文

Each DHCP server on the local network receives the client’s DHCPDISCOVER message and examines it. The server looks up the client’s hardware address in its database and determines if it is able to offer the client a lease and what the terms of the lease will be. If the client has made requests for a particular IP address, lease length, or other parameters, the server will attempt to satisfy these requests, but it is not required to do so. A server may decide not to offer a lease to a particular client if it has not been programmed to provide service for it, it has no remaining IP addresses, or for other reasons.

> 本地网络上的每台 DHCP 服务器都会收到客户端的 `DHCPDISCOVER` 报文并加以检查。服务器在数据库中查找客户端的硬件地址，判断是否能够向该客户端提供租约以及租约条款是什么。如果客户端请求了特定的 IP 地址、租约长度或其他参数，服务器会尽量满足这些请求，但并非必须如此。如果服务器未被配置为向该客户端提供服务、没有剩余 IP 地址或基于其他原因，它可以决定不向特定客户端提供租约。

#### 4. Servers Create DHCPOFFER Messages / 4. 服务器创建 DHCPOFFER 报文

Each server that chooses to respond to the client creates a DHCPOFFER message including the following information:

> 每台决定响应客户端的服务器都会创建一个 `DHCPOFFER` 报文，其中包含以下信息：

- The IP address to be assigned to the client, in the YIAddr field (if the server previously had a lease for this client, it will attempt to reuse the IP address it used last time; failing that, it will try to use the client’s requested address, if present; otherwise, it will select any available address)

> - 在 `YIAddr` 字段中填入拟分配给客户端的 IP 地址（如果服务器此前曾为该客户端提供过租约，它会尝试复用上次使用的 IP 地址；如果无法复用，且客户端请求了地址，则尝试使用该请求地址；否则选择任意可用地址）

- The length of the lease being offered

> - 所提供租约的时长

- Any client-specific configuration parameters either requested by the client or programmed into the server to be returned to the client

> - 客户端请求的或服务器上已配置好需返回给该客户端的特定于客户端的配置参数

- Any general configuration parameters to be returned to all clients or clients in this client’s class

> - 需返回给所有客户端或该客户端所属类别的通用配置参数

- The server’s identifier in the DHCP Server Identifier option

> - 在 DHCP Server Identifier（DHCP 服务器标识符）选项中填入服务器的标识符

- The same transaction ID (XID) used in the DHCPDISCOVER message

> - 与 `DHCPDISCOVER` 报文中相同的事务 ID（`XID`）

#### 5. Servers Probe and/or Reserve Offered Address (Optional) / 5. 服务器探测和/或保留所提供的地址（可选）

The DHCP standard specifies that before sending a DHCPOFFER to a client, the server should check to see that the IP address isn’t already in use by sending an ICMP Echo message to that address. It is considered a key part of the DHCP server conflict detection feature (discussed in Chapter 64). This may be disabled by an administrator. Whether or not it probes the address offered, the server may also reserve the address so that if the client decides to use it, it will be available. This isn’t mandatory, because the protocol handles the case where an offered lease is retracted. It is more efficient if servers do reserve addresses, but if IP addresses are in very short supply, such reservations may not be practical.

> DHCP 标准规定，在向客户端发送 `DHCPOFFER` 之前，服务器应向该 IP 地址发送 ICMP Echo（回显）报文，以检查该地址是否已被占用。这被视为 DHCP 服务器冲突检测功能的关键组成部分（见第 64 章），管理员可以禁用该功能。无论是否探测所提供的地址，服务器还可以将该地址保留起来，以便在客户端决定使用它时确保地址可用。这并非强制要求，因为协议能够处理所提供租约被收回的情况。服务器保留地址会更高效，但如果 IP 地址极其紧缺，这种保留做法可能不太现实。

#### 6. Servers Send DHCPOFFER Messages / 6. 服务器发送 DHCPOFFER 报文

Each server sends its DHCPOFFER message. They may not all be sent at exactly the same time. The messages are sent either unicast or broadcast, as mentioned earlier.

> 每台服务器发送各自的 `DHCPOFFER` 报文。这些报文未必都在同一时刻发出。如前所述，报文以单播或广播方式发送。

#### 7. Client Collects and Processes DHCPOFFER Messages / 7. 客户端收集并处理 DHCPOFFER 报文

The client waits for DHCPOFFER messages to arrive in response to its DHCPDISCOVER message. The exact behavior of the client here is implementation-dependent. The client may decide to simply take the first offer it receives, for expediency. Alternatively, it may choose to shop around by waiting for a period of time. It can then process each offer and take the one with the most favorable terms—for example, the one with the longest lease. If no DHCPOFFER messages are received, the client will enter a retransmission mode and try sending the DHCPDISCOVER again for a period of time.

> 客户端等待响应其 `DHCPDISCOVER` 报文的 `DHCPOFFER` 报文到达。此处客户端的具体行为取决于实现：为了快捷，客户端可能会直接接受收到的第一个要约；或者，它也可以选择“货比三家”，等待一段时间后再处理每个要约，挑选条件最优惠的一个（例如租期最长的）。如果没有收到任何 `DHCPOFFER` 报文，客户端将进入重传模式，在一段时间内重新尝试发送 `DHCPDISCOVER`。

#### 8. Client Creates DHCPREQUEST Message / 8. 客户端创建 DHCPREQUEST 报文

The client creates a DHCPREQUEST message for the server offer it has selected. This message serves two purposes: It tells the server whose offer the client has accepted, “Yes, I accept your offer, assuming it is still available,” and also tells the other servers, “Sorry, your offer was rejected.” (Well, except for the “sorry” part; servers are pretty thick-skinned about rejection.) In this message, the client includes the following information:

> 客户端针对其选中的服务器要约创建一个 `DHCPREQUEST` 报文。该报文有两个目的：它向被选中的服务器表明“是的，假设仍然可用，我接受你的要约”，同时也向其他服务器表明“抱歉，你的要约被拒绝了。”（好吧，不包括“抱歉”这部分；服务器对被拒绝早就习以为常了。）在此报文中，客户端包含以下信息：

- The identifier of the chosen server in the DHCP Server Identifier option, so everyone knows who won

> - 在 DHCP Server Identifier 选项中填入所选服务器的标识符，让所有服务器都知道谁中选了

- The IP address that the DHCP server assigned the client in the DHCPOFFER message, which the client puts in the Requested IP Address DHCP option as a confirmation

> - DHCP 服务器在 `DHCPOFFER` 报文中分配给客户端的 IP 地址，客户端将其放入 Requested IP Address DHCP 选项中以示确认

- Any additional configuration parameters it wants in a Parameter Request List option in the message

> - 在报文的 Parameter Request List 选项中列出它希望获取的任何其他配置参数

#### 9. Client Sends DHCPREQUEST Message / 9. 客户端发送 DHCPREQUEST 报文

The client sends the DHCPREQUEST message. Since it is intended for not just the selected DHCP server, but all servers, it is broadcast. After doing this, the client transitions to the REQUESTING state, where it waits for a reply from the chosen server.

> 客户端发送 `DHCPREQUEST` 报文。由于该报文不仅面向所选的 DHCP 服务器，也面向所有其他服务器，因此以广播方式发送。发送完毕后，客户端转换到 `REQUESTING` 状态，等待所选服务器的回复。

#### 10. Servers Receive and Process DHCPREQUEST Message / 10. 服务器接收并处理 DHCPREQUEST 报文

Each of the servers receives and processes the client’s request message. The servers not chosen will take the message as a rejection. However, a client may select one offer, attempt to request the lease, and have the transaction not complete successfully. The client may then come back and try its second-choice offer by sending a DHCPREQUEST containing a different Server Identifier. This means that if Server A receives a single DHCPREQUEST with a Server Identifier of Server B, that doesn’t necessarily mean that Server A is finished with the transaction. For this reason, rejected servers will wait for a while before offering a previously offered lease to another client.

> 每台服务器都会接收并处理客户端的请求报文。未被选中的服务器会将该报文视为拒绝。不过，客户端有可能先选中某个要约并尝试请求租约，但事务未能成功完成；随后客户端可能会回过头来，通过发送包含不同 Server Identifier 的 `DHCPREQUEST` 来尝试第二备选要约。这意味着，如果服务器 A 收到一条 Server Identifier 指向服务器 B 的 `DHCPREQUEST`，并不一定意味着服务器 A 已经结束了该事务。出于这个原因，被拒绝的服务器会先等待一段时间，再将先前提供过的租约分配给其他客户端。

### 11. Server Sends DHCPACK or DHCPNAK Message

> **11. 服务器发送 DHCPACK 或 DHCPNAK 消息**

The chosen server will see that its lease has been selected. If it did not previously reserve the IP address that was offered to the client, it must check to make sure it is still available. If it is not, the server sends back a DHCPNAK (negative acknowledgment) message, which essentially means, “Never mind, that lease is no longer available.” Usually, however, the server will still have that lease. It will create a binding for that client, and send back a DHCPACK (acknowledgment) message that confirms the lease and contains all the pertinent configuration parameters for the client.

> 被选中的服务器会看到自己的租约已被选定。如果它之前没有保留提供给客户端的 IP 地址，则必须检查以确保该地址仍然可用。如果不再可用，服务器会发回一条 DHCPNAK（否定确认）消息，其含义基本上是：“算了，那个租约已经不可用了。”不过通常情况下，服务器仍然保有该租约。它会为该客户端创建一个绑定，并发回一条 DHCPACK（确认）消息，以确认该租约并包含客户端所需的所有相关配置参数。

### 12. Client Receives and Processes DHCPACK or DHCPNAK Message

> **12. 客户端接收并处理 DHCPACK 或 DHCPNAK 消息**

The client receives either a positive or negative acknowledgment for its request. If the message is a DHCPNAK, the client transitions back to the INIT state and starts over—back to square one (step 1). If it is a DHCPACK, the client reads the IP address from the YIAddr field, and records the lease length and other parameters from the various message fields and DHCP options. If the client receives neither message, it may retransmit the DHCPREQUEST message one or more times. If it continues to hear nothing, it must conclude that the server flaked out and go back to step 1.

> 客户端会收到对其请求的肯定或否定确认。如果消息是 DHCPNAK，客户端会转换回 INIT 状态并从头开始——回到起点（步骤 1）。如果消息是 DHCPACK，客户端会从 YIAddr 字段读取 IP 地址，并从各个消息字段和 DHCP 选项中记录租约时长及其他参数。如果客户端未收到这两种消息中的任何一种，它可以重传一次或多次 DHCPREQUEST 消息。如果仍然没有任何回应，它就必须判定服务器出了故障，并返回步骤 1。

### 13. Client Checks That Address Is Not in Use

> **13. 客户端检查地址是否未被占用**

The client device should perform a final check to ensure that the new address isn’t already in use before it concludes the leasing process. This is typically done by generating an Address Resolution Protocol (ARP) request on the local network, to see if any other device thinks it already has the IP address this client was just leased. If another device responds, the client sends a DHCPDECLINE message back to the server, which basically means, “Hey server, you messed up. Someone is already using that address.” The client then goes back to step 1 and starts over.

> 在结束租约获取过程之前，客户端设备应执行最后一次检查，以确保新地址尚未被占用。这通常通过在本地网络上生成地址解析协议（ARP）请求来完成，以查看是否有其他设备认为自己已经拥有该客户端刚刚租用的 IP 地址。如果有其他设备作出响应，客户端会向服务器发回一条 DHCPDECLINE 消息，其含义基本上是：“嘿，服务器，你搞错了，已经有人在使用这个地址了。”随后客户端返回步骤 1 并重新开始。

### 14. Client Finalizes Lease Allocation

> **14. 客户端完成租约分配**

Assuming that the address is not already in use, the client finalizes the lease and transitions to the BOUND state. It also sets its two lease timers, T1 and T2. It is now ready for normal operation.

> 假设该地址尚未被占用，客户端就完成租约分配并转换到 BOUND 状态。它还会设置两个租约计时器：T1 和 T2。此时它已准备好进行正常运行。

As you can see in this description, there are a number of situations that may occur that require a client to retransmit messages. This is because DHCP uses UDP, which is unreliable and can cause messages to be lost. If retransmissions don’t fix a problem such as not receiving a DHCPOFFER or a DHCPACK from a server, the client may need to start the allocation process over from scratch. The client must include enough intelligence to prevent it from simply trying forever to get a lease when there may not be a point. For example, if there are no DHCP servers on the network, no number of retransmissions will help.

> 正如你在上述描述中所看到的，在许多情况下客户端都可能需要重传消息。这是因为 DHCP 使用的是 UDP，而 UDP 是不可靠的，可能导致消息丢失。如果重传无法解决问题（例如没有收到服务器发来的 DHCPOFFER 或 DHCPACK），客户端可能需要从头开始重新执行分配过程。客户端必须具备足够的智能，以免在没有意义的情况下无休止地尝试获取租约。例如，如果网络上根本没有 DHCP 服务器，那么重传多少次也无济于事。

Thus, after a number of retries, the client will give up and the allocation process will fail. If the client is configured to use the Automatic Private IP Addressing (APIPA) feature (see Chapter 64), this is where it would be used to give the client a default address. Otherwise, the client will be, well, dead in the water.

> 因此，在经过一定次数的重试后，客户端会放弃，分配过程随之失败。如果客户端配置了使用自动专用 IP 寻址（APIPA）功能（见第 64 章），此时就会启用该功能为客户端分配一个默认地址。否则，客户端就会彻底瘫痪、无法联网。

![Figure 62-2: DHCP lease allocation process / 图 62-2：DHCP 租约分配过程](images/fig_62_2.png)

*Figure 62-2: DHCP lease allocation process* This diagram shows the steps involved in DHCP client lease allocation. This diagram is a bit different from most of the other client/server exchange diagrams in this book, in that I have shown two servers instead of one. This shows how a client handles responses from multiple DHCP servers and how each server reacts differently, depending on whether its lease offer was chosen by the client.

> *图 62-2：DHCP 租约分配过程* 此图展示了 DHCP 客户端租约分配涉及的各个步骤。该图与本书中的大多数其他客户端/服务器交互图略有不同，因为我画出了两台服务器而不是一台。这说明了客户端如何处理来自多个 DHCP 服务器的响应，以及每台服务器如何根据其租约报价是否被客户端选中而做出不同反应。

> **[Key Concept / 核心概念]** The most important configuration process in DHCP is the lease allocation process, used by clients to acquire a lease. The client broadcasts a request to determine if any DHCP servers can hear it. Each DHCP server that is willing to grant the client a lease sends it an offer. The client selects the lease it prefers and sends a response to all servers telling them its choice. The selected server then sends the client its lease information.
>
> DHCP 中最重要的配置过程是租约分配过程，客户端通过它来获取租约。客户端广播一条请求，以确定是否有 DHCP 服务器能够收到。每台愿意向客户端授予租约的 DHCP 服务器都会向其发送一份报价。客户端选择它偏好的租约，并向所有服务器发送响应以告知其选择。随后，被选中的服务器向客户端发送租约信息。

## DHCP Lease Reallocation Process

> **DHCP 租约重新分配过程**

When a DHCP client starts up for the first time and has no lease, it begins in the INIT (initialize) state and goes through the allocation process described in the preceding section to acquire a lease. The same process is used when a lease ends, if a lease renewal fails, or if something happens to cause a client to need a new lease.

> 当 DHCP 客户端首次启动且没有租约时，它从 INIT（初始化）状态开始，并执行上一节描述的分配过程以获取租约。当租约结束、租约续期失败，或者发生某种情况导致客户端需要新租约时，也会使用相同的过程。

There are, however, certain situations in which a client starts up while it still has a lease already in place. In this situation, the client does not need to go through the entire process of getting an IP address allocation and a new lease setup. Instead, it simply tries to reestablish its existing lease, through a reallocation process.

> 然而，在某些情况下，客户端启动时仍保有已有的租约。此时，客户端不需要走完获取 IP 地址分配和建立新租约的整个流程。相反，它只需通过重新分配过程尝试重新建立其现有租约即可。

A client performs reallocation rather than allocation when it restarts with an existing lease. The length of time that a client lease lasts can range from minutes to years; it is entirely a matter of the lease length policy set for the network and client by the administrator. Many, if not most, client machines are not connected to the network 24 hours a day. They are turned on during the day and then shut down at night, and also shut down on weekends. A client with a very short lease that is shut down and then later started again will probably find that its lease has expired, and it will need to get a new one. However, if a lease is longer than a few days, it will still probably be in effect when the client starts up again. Clients are also sometimes rebooted, to install new software or correct a problem. In this case, even when the lease length is very short, the restarting client will still have a valid lease when it starts up.

> 当客户端在已有租约的情况下重启时，它执行的是重新分配而非分配。客户端租约的持续时间可以从几分钟到几年不等；这完全取决于管理员为网络和客户端设置的租约时长策略。即使不是绝大多数，也有许多客户端机器并非每天 24 小时连接到网络。它们白天开机、晚上关机，周末也会关机。租约非常短的客户端在关机后再次启动时，可能会发现租约已经过期，因此需要获取新租约。但是，如果租约超过几天，那么当客户端再次启动时，它很可能仍然有效。有时客户端还会为了安装新软件或解决问题而重启。在这种情况下，即使租约时长非常短，重启的客户端在启动时也仍然拥有有效租约。

The reallocation process is essentially an abbreviated version of the allocation process described in the previous section. There is no need for the client to go through the whole “Yoohoo, any servers out there want to give me a lease?” routine. Instead, the client attempts to find the server that gave it the lease in the first place, seeking a confirmation that the lease is still valid and that it may resume using its previously allocated IP address. It also receives confirmation of the parameters it should use.

> 重新分配过程本质上是上一节所述分配过程的简化版。客户端无需再走一遍“喂，那边有哪台服务器愿意给我租约吗？”的完整流程。相反，客户端会尝试找到最初授予其租约的服务器，寻求确认该租约仍然有效，并且自己可以继续使用之前分配的 IP 地址。同时，它还会收到应使用参数的确认。

The following steps summarize the reallocation process (see Figure 62-3).

> 以下步骤总结了重新分配过程（见图 62-3）。

### 1. Client Creates DHCPREQUEST Message

> **1. 客户端创建 DHCPREQUEST 消息**

The client begins in the INIT-REBOOT state instead of the INIT state. It creates a DHCPREQUEST message to attempt to find a server with information about its current lease. This may or may not be the server that originally granted the lease. The server responsible for a lease could, theoretically, have changed in the time since the client obtained the lease. Thus, unlike the DHCPREQUEST message in step 8 in the allocation process, the client does not include a DHCP Server Identifier option. It does includes the following information:

> 客户端从 INIT-REBOOT 状态而不是 INIT 状态开始。它创建一条 DHCPREQUEST 消息，以尝试找到保存有其当前租约信息的服务器。该服务器可能是也可能不是最初授予租约的服务器。理论上，自客户端获得租约以来，负责该租约的服务器可能已经发生变化。因此，与分配过程步骤 8 中的 DHCPREQUEST 消息不同，客户端不会包含 DHCP Server Identifier（DHCP 服务器标识符）选项。它确实包含以下信息：

- Its own hardware address in the CHAddr field of the message, to identify itself

> - 在消息的 CHAddr 字段中填入自己的硬件地址，以标识自身

- The IP address of its existing lease, in the Requested IP Address DHCP option (this address is not put into the CIAddr field)

> - 在 Requested IP Address（请求的 IP 地址）DHCP 选项中填入现有租约的 IP 地址（该地址不放入 CIAddr 字段）

- A random transaction identifier, put into the XID field (used to identify later messages as being part of the same transaction)

> - 在 XID 字段中填入随机事务标识符（用于将后续消息标识为同一事务的一部分）

- Any additional configuration parameters it wants, in a Parameter Request List option in the message

> - 在消息的 Parameter Request List（参数请求列表）选项中填入它所需的任何其他配置参数

### 2. Client Sends DHCPREQUEST Message

> **2. 客户端发送 DHCPREQUEST 消息**

The client broadcasts the DHCPREQUEST message. It then transitions to the REBOOTING state, where it waits for a reply from a server.

> 客户端广播该 DHCPREQUEST 消息。随后它转换到 REBOOTING 状态，在该状态下等待服务器的回复。

### 3. Servers Receive and Process DHCPREQUEST Message and Generate Replies

> **3. 服务器接收并处理 DHCPREQUEST 消息并生成回复**

Each server on the network receives and processes the client’s request. The server looks up the client in its database, attempting to find information about the lease. Each server then decides how to reply to the client:

> 网络上的每台服务器都会接收并处理客户端的请求。服务器在其数据库中查找该客户端，试图找到关于该租约的信息。随后，每台服务器决定如何回复客户端：

- If the server has valid client lease information, it sends a DHCPACK message to confirm the lease. It will also reiterate any parameters the client should be using.

> - 如果服务器拥有有效的客户端租约信息，它会发送一条 DHCPACK 消息以确认该租约。它还会重申客户端应使用的所有参数。

- If the server determines the client lease is invalid, it sends a DHCPNAK message to negate the lease request. Common reasons for this happening are the client trying to confirm a lease after it has moved to a different network or after the lease has already expired.

> - 如果服务器判定客户端租约无效，它会发送一条 DHCPNAK 消息以否定该租约请求。发生这种情况的常见原因包括：客户端移动到不同网络后试图确认租约，或者租约已经过期。

- If the server has no definitive information about the client lease, it does not respond. A server is also required not to respond unless its information is guaranteed to be accurate. So, for example, if a server has knowledge of an old expired lease, it cannot assume that the lease is no longer valid and send a DHCPNAK, unless it also has certain knowledge that no other server has a newer, valid lease for that client.

> - 如果服务器没有关于该客户端租约的确切信息，它不会作出响应。除非能够保证其信息准确无误，否则服务器也被要求不作响应。例如，如果某台服务器只知道一个旧的过期租约，它不能想当然地认为该租约不再有效并发送 DHCPNAK，除非它同时确信没有其他服务器持有该客户端更新、有效的租约。

### 4. Servers Send Replies

> **4. 服务器发送回复**

Servers that are going to respond to the client’s DHCPREQUEST send their DHCPACK or DHCPNAK messages.

> 准备响应客户端 DHCPREQUEST 的服务器发送它们的 DHCPACK 或 DHCPNAK 消息。

### 5. Client Receives and Processes DHCPACK or DHCPNAK Message

> **5. 客户端接收并处理 DHCPACK 或 DHCPNAK 消息**

The client waits for a period of time to get a reply to its request. Again, there are three possibilities that match the three in step 3:

> 客户端等待一段时间以获取对其请求的回复。同样，有三种可能，与步骤 3 中的三种情况相对应：

- The client receives a DHCPACK message, which confirms the validity of the lease. The client will prepare to begin using the lease again, and continue with step 6.

> - 客户端收到 DHCPACK 消息，这确认了租约的有效性。客户端将准备重新开始使用该租约，并继续执行步骤 6。

- The client receives a DHCPNAK message, which tells the client that its lease is no longer valid. The client transitions back to the INIT state to get a new lease—step 1 in the allocation process.

> - 客户端收到 DHCPNAK 消息，这告诉客户端其租约不再有效。客户端转换回 INIT 状态以获取新租约——即分配过程的步骤 1。

- If the client receives no reply at all, it may retransmit the DHCPREQUEST message. If no reply is received after a period of time, it will conclude that no server has information about its lease and will return to the INIT state to try to get a new lease.

> - 如果客户端完全没有收到回复，它可以重传 DHCPREQUEST 消息。如果在一段时间后仍未收到回复，它将判定没有服务器保存其租约信息，并返回 INIT 状态尝试获取新租约。

### 6. Client Checks That Address Is Not in Use

> **6. 客户端检查地址是否未被占用**

Before resuming use of its lease, the client device should perform a final check to ensure that the new address isn’t already in use. Even though this should not be the case when a lease already exists, it’s done anyway, as a safety measure. The check is the same as described in step 13 of the allocation process: an ARP request is issued on the local network, to see if any other device thinks it already has the IP address this client was just leased. If another device responds, the client sends a DHCPDECLINE message back to the server, which tells it that the lease is no good because some other device is using the address. The client then goes back to the INIT state to get a new lease.

> 在恢复使用其租约之前，客户端设备应执行最后一次检查，以确保该新地址尚未被占用。尽管在已有租约的情况下本不应出现这种情况，但出于安全措施，仍会执行此检查。该检查与分配过程步骤 13 中描述的相同：在本地网络上发出一条 ARP 请求，以查看是否有其他设备认为自己已经拥有该客户端刚刚租用的 IP 地址。如果有其他设备响应，客户端会向服务器发回一条 DHCPDECLINE 消息，告知该租约无效，因为已有其他设备在使用该地址。随后客户端返回 INIT 状态以获取新租约。

### 7. Client Finalizes Lease Allocation

> **7. 客户端完成租约分配**

Assuming that the address is not already in use, the client finalizes the lease and transitions to the BOUND state. It is now ready for normal operation.

> 假设该地址尚未被占用，客户端就完成租约分配并转换到 BOUND 状态。此时它已准备好进行正常运行。

![Figure 62-3: DHCP lease reallocation process / 图 62-3：DHCP 租约重新分配过程](images/fig_62_3.png)

*Figure 62-3: DHCP lease reallocation process* The lease reallocation process consists of seven steps that correspond approximately to steps 8 through 14 of the full lease allocation process shown in Figure 62-2. In this example, the server that originally granted the lease to the client is Server 2, so it is normally the only one that responds.

> *图 62-3：DHCP 租约重新分配过程* 租约重新分配过程由七个步骤组成，大约对应于图 62-2 所示完整租约分配过程的步骤 8 到步骤 14。在此示例中，最初向客户端授予租约的服务器是 Server 2，因此通常只有它作出响应。

> **[Key Concept / 核心概念]** If a client starts up and already has a lease, it does not need to go through the full lease allocation process; instead, it can use the shorter reallocation process. The client broadcasts a request to find the server that has the current information on its lease. That server responds back to confirm that the client’s lease is still valid.
>
> 如果客户端在启动时已经拥有租约，它就不需要走完完整的租约分配过程，而是可以使用更短的重新分配过程。客户端广播一条请求，以找到持有其租约当前信息的服务器。该服务器随后作出回复，以确认客户端的租约仍然有效。

## DHCP Lease Renewal and Rebinding Processes

> **DHCP 租约续期和重新绑定过程**

Once a DHCP client completes the allocation or reallocation process, it enters the BOUND state. The client is now in its regular operating mode, with a valid IP address and other configuration parameters it received from the DHCP server, and it can be used like any regular TCP/IP host.

> 一旦 DHCP 客户端完成分配或重新分配过程，它就会进入 BOUND 状态。此时客户端处于常规运行模式，拥有从 DHCP 服务器获取的有效 IP 地址和其他配置参数，可以像任何普通的 TCP/IP 主机一样使用。

While the client is in the BOUND state, DHCP essentially lies dormant. As long as the client stays on and functioning normally, no real DHCP activity will occur while in this state. The most common occurrence that causes DHCP to wake up and become active again is arrival of the time when the lease is to be renewed. Renewal ensures that a lease is perpetuated so it can be used for a prolonged period of time, and involves its own message-exchange procedure. (The other way that a client can leave the BOUND state is when it terminates the lease early, as described in the next section.)

> 当客户端处于 BOUND 状态时，DHCP 基本处于休眠状态。只要客户端保持开机并正常运行，在此状态下就不会发生真正的 DHCP 活动。导致 DHCP 唤醒并再次变为活跃的最常见事件，是租约续期时间的到来。续期确保租约得以延续，从而能够长时间使用，它有自己的一套消息交互流程。（客户端离开 BOUND 状态的另一种方式是提前终止租约，如下一节所述。）

If DHCP’s automatic allocation is used, or if dynamic allocation is used with an infinite lease period, the client’s lease will never expire, so it never needs to be renewed. Short of early termination, the device will remain in the BOUND state forever, or at least until it is rebooted. However, most leases are finite in nature. A client must take action to ensure that its lease is extended and normal operation continues.

> 如果使用的是 DHCP 的自动分配，或者使用动态分配但租约期限为无限长，那么客户端的租约永不过期，也就永远不需要续期。除非提前终止，否则该设备将永远保持在 BOUND 状态，或者至少持续到它重启为止。不过，大多数租约本质上是有限期的。客户端必须采取行动，以确保租约得以延长并继续正常运行。

To manage the lease extension process, two timers are set at the time that a lease is allocated. The renewal timer (T1) goes off to tell the client it is time to try to renew the lease with the server that initially granted it. The rebinding timer (T2) goes off if the client is not successful in renewing with that server, and tells it to try any server to have the lease extended. If the lease is renewed or rebound, the client goes back to normal operation. If it cannot be rebound, it will expire, and the client will need to seek a new lease.

> 为了管理租约延长过程，在分配租约时会设置两个计时器。续期计时器（T1）到期时，会提醒客户端是时候尝试向最初授予租约的服务器续期了。如果客户端未能成功向该服务器续期，重新绑定计时器（T2）就会到期，提醒它尝试向任意服务器延长租约。如果租约成功续期或重新绑定，客户端会恢复正常运行。如果无法重新绑定，租约将会过期，客户端就需要寻求新租约。

The following steps summarize the renewal/rebinding process (see Figure 62-4). Obviously, the exact sequence of operations taken by a client depends on what happens in its attempts to contact a server. For example, if it is successful with renewal, it will never need to attempt rebinding.

> 以下步骤总结了续期/重新绑定过程（见图 62-4）。显然，客户端采取的确切操作顺序取决于它在尝试联系服务器时发生的情况。例如，如果续期成功，它就永远不需要尝试重新绑定。

### 1. Renewal Timer (T1) Expires

> **1. 续期计时器（T1）到期**

The renewal timer, T1, is set by default to 50 percent of the length of the lease. When the timer goes off, the client transitions from the BOUND state to the RENEWING state. Note that a client may initiate lease renewal prior to T1 timer expiration, if it desires.

> 续期计时器 T1 默认设置为租约时长的 50%。当该计时器到期时，客户端从 BOUND 状态转换到 RENEWING 状态。请注意，如果需要，客户端也可以在 T1 计时器到期之前主动发起租约续期。

### 2. Client Sends DHCPREQUEST Renewal Message

> **2. 客户端发送 DHCPREQUEST 续期消息**

The client creates a DHCPREQUEST message that identifies itself and its lease. It then transmits the message directly to the server that initially granted the lease, unicast. Note that this is different from the DHCPREQUEST messages used in the allocation/reallocation processes, where the DHCPREQUEST is broadcast. The client may request a particular new lease length, just as it may request a lease length in its requests during allocation, but as always, the server makes the final call on lease length.

> 客户端创建一条标识自身及其租约的 DHCPREQUEST 消息。然后，它以单播方式将该消息直接发送给最初授予租约的服务器。请注意，这与分配/重新分配过程中使用的 DHCPREQUEST 消息不同，后者是广播发送的。客户端可以请求特定的新租约时长，就像它在分配阶段的请求中可以请求租约时长一样，但一如既往，最终的租约时长由服务器决定。

### 3. Server Receives and Processes DHCPREQUEST Message and Creates Reply

> **3. 服务器接收并处理 DHCPREQUEST 消息并创建回复**

Assuming the server is reachable, it will receive and process the client’s renewal request. There are two possible responses:

> 假设服务器可达，它将接收并处理客户端的续期请求。有两种可能的响应：

- The server decides that the client’s lease can be renewed. It prepares to send to the client a DHCPACK message to confirm the lease’s renewal, indicating the new lease length and any parameters that may have changed since the lease was created or last renewed.

> - 服务器决定可以续期该客户端的租约。它准备向客户端发送一条 DHCPACK 消息以确认租约续期，并指明新的租约时长以及自租约创建或上次续期以来可能发生变化的任何参数。

- The server decides, for whatever reason, not to renew the client’s lease. It will create a DHCPNAK message.

> - 服务器出于某种原因决定不续期该客户端的租约。它将创建一条 DHCPNAK 消息。

### 4. Server Sends Reply

> **4. 服务器发送回复**

The server sends the DHCPACK or DHCPNAK message back to the client.

> 服务器将 DHCPACK 或 DHCPNAK 消息发回给客户端。

### 5. Client Receives and Processes Server Reply

> **5. 客户端接收并处理服务器回复**

The client takes the appropriate action in response to the server’s reply:

> 客户端根据服务器的回复采取相应的操作：

- If the client receives a DHCPACK message, renewing the lease, it notes the new lease expiration time and any changed parameters sent by the server, resets the T1 and T2 timers, and transitions back to the BOUND state. The client does not need to do an ARP IP address check when it is renewing.

> - 如果客户端收到确认租约续期的 DHCPACK 消息，它会记下新的租约到期时间以及服务器发送的任何已更改参数，重置 T1 和 T2 计时器，并转换回 BOUND 状态。续期时客户端不需要执行 ARP IP 地址检查。

- If the client receives a DHCPNAK message, which tells it its lease renewal request has been denied, it will immediately transition to the INIT state to get a new lease (step 1 in the allocation process).

> - 如果客户端收到表明租约续期请求被拒绝的 DHCPNAK 消息，它会立即转换到 INIT 状态以获取新租约（分配过程的步骤 1）。

### 6. Rebinding Timer (T2) Expires

> **6. 重新绑定计时器（T2）到期**

If the client receives no reply from the server, it will remain in the RENEWING state and will regularly retransmit the unicast DHCPREQUEST to the server. During this period, the client is still operating normally, from the perspective of its user. If no response from the server is received, eventually the rebinding timer (T2) expires. This will cause the client to transition to the REBINDING state. Recall that by default, the T2 timer is set to 87.5 percent (seven-eighths) of the length of the lease.

> 如果客户端没有收到服务器的回复，它将保持在 RENEWING 状态，并定期向服务器重传单播 DHCPREQUEST。在此期间，从用户的角度看，客户端仍在正常运行。如果始终没有收到服务器的响应，重新绑定计时器（T2）最终会到期。这将导致客户端转换到 REBINDING 状态。请记住，T2 计时器默认设置为租约时长的 87.5%（八分之七）。

### 7. Client Sends DHCPREQUEST Rebinding Message

> **7. 客户端发送 DHCPREQUEST 重新绑定消息**

Having received no response from the server that initially granted the lease, the client gives up on that server and tries to contact any server that may be able to extend its existing lease. It creates a DHCPREQUEST message and puts its IP address in the CIAddr field, indicating clearly that it presently owns that address. It then broadcasts the request on the local network.

> 由于没有收到最初授予租约的服务器的响应，客户端会放弃该服务器，转而尝试联系任何可能能够延长其现有租约的服务器。它创建一条 DHCPREQUEST 消息，并将自己的 IP 地址放入 CIAddr 字段，明确表示它目前拥有该地址。随后它在本地网络上广播该请求。

### 8. Servers Receive and Process DHCPREQUEST Message and Send Reply

> **8. 服务器接收并处理 DHCPREQUEST 消息并发送回复**

Each server receives the request and responds according to the information it has for the client (a server that has no information about the lease or may have outdated information does not respond):

> 每台服务器接收该请求，并根据其掌握的客户端信息作出响应（没有该租约信息或信息可能过时的服务器不作响应）：

- A server may agree to rebind the client’s lease. This happens when the server has information about the client’s lease and can extend it. It prepares for the client a DHCPACK message to confirm the lease’s renewal, indicating any parameters that may have changed since the lease was created or last renewed.

> - 某台服务器可能会同意重新绑定客户端的租约。当该服务器掌握客户端的租约信息且能够延长该租约时，就会发生这种情况。它会为客户端准备一条 DHCPACK 消息以确认租约续期，并指明自租约创建或上次续期以来可能发生变化的任何参数。

- A server may decide that the client cannot extend its current lease. This occurs when the server determines that, for whatever reason, this client’s lease should not be extended. It gets ready to send back to the client a DHCPNAK message.

> - 某台服务器可能会决定客户端不能延长其当前租约。当服务器出于某种原因判定不应延长该客户端的租约时，就会发生这种情况。它会准备向客户端发回一条 DHCPNAK 消息。

### 9. Server Sends Reply

> **9. 服务器发送回复**

Each server that is responding to the client sends its DHCPACK or DHCPNAK message.

> 每台响应客户端的服务器都会发送其 DHCPACK 或 DHCPNAK 消息。

### 10. Client Receives Server Reply

> **10. 客户端接收服务器回复**

The client takes the appropriate action in response to the two possibilities in the preceding step:

> 客户端针对上一步中的两种可能性采取相应操作：

- The client receives a DHCPACK message, rebinding the lease. The client makes note of the server that is now in charge of this lease, the new lease expiration time, and any changed parameters sent by the server. It resets the T1 and T2 timers, and transitions back to the BOUND state. (It may also probe the new address as it does during regular lease allocation.)

> - 客户端收到重新绑定租约的 DHCPACK 消息。客户端记录下当前负责该租约的服务器、新的租约到期时间以及服务器发送的任何已更改参数。它重置 T1 和 T2 计时器，并转换回 BOUND 状态。（它也可能像在常规租约分配期间那样探测该新地址。）

- The client receives a DHCPNAK message, which tells it that some server has determined that the lease should not be extended. The client immediately transitions to the INIT state to get a new lease (step 1 in the allocation process).

> - 客户端收到 DHCPNAK 消息，这告诉它某台服务器已决定不应延长该租约。客户端立即转换到 INIT 状态以获取新租约（分配过程的步骤 1）。

### 11. Lease Expires

> **11. 租约过期**

If the client receives no response to its broadcast rebinding request, it will, as in the RENEWING state, retransmit the request regularly. If no response is received by the time the lease expires, it transitions to the INIT state to get a new lease.

> 如果客户端对其广播的重新绑定请求没有收到任何响应，它将像在 RENEWING 状态一样定期重传该请求。如果在租约过期前仍未收到响应，它就转换到 INIT 状态以获取新租约。

So, why bother with a two-step process: rebinding and renewal? The reason is that this provides the best blend of efficiency and flexibility. We first try to contact the server that granted the lease using a unicast request, to avoid taking up the time of other DHCP servers and disrupting the network as a whole with broadcast traffic. Usually this will work, because DHCP servers don’t change that often and are usually left on continuously. If that fails, we then fall back on the broadcast, giving other servers a chance to take over the client’s existing lease.

> 那么，为什么要费事采用续期和重新绑定这样一个两步过程呢？原因在于这能在效率与灵活性之间实现最佳平衡。我们先尝试使用单播请求联系授予租约的服务器，以避免占用其他 DHCP 服务器的时间，并避免用广播流量干扰整个网络。通常这样做就能奏效，因为 DHCP 服务器不常变更且通常持续开机。如果这样失败了，我们再退回到广播方式，给其他服务器一个接管客户端现有租约的机会。

> **[Key Concept / 核心概念]** Each client’s lease has associated with it a renewal timer (T1), normally set to 50 percent of the length of the lease, and a rebinding timer (T2), usually set to 87.5 percent of the lease length. When the T1 timer goes off, the client will try to renew its lease by contacting the server that originally granted it. If the client cannot renew the lease by the time the T2 timer expires, it will broadcast a rebinding request to any available server. If the lease is not renewed or rebound by the time the lease expires, the client must start the lease allocation process over again.
>
> 每个客户端的租约都关联有一个续期计时器（T1）和一个重新绑定计时器（T2）：T1 通常设置为租约时长的 50%，T2 通常设置为租约时长的 87.5%。当 T1 计时器到期时，客户端会尝试联系最初授予租约的服务器以续期租约。如果在 T2 计时器到期前客户端仍无法续期，它就会向任何可用服务器广播重新绑定请求。如果在租约过期前仍未完成续期或重新绑定，客户端就必须重新开始租约分配过程。

![Figure 62-4: DHCP lease renewal and rebinding processes / 图 62-4：DHCP 租约续期和重新绑定过程](images/fig_62_4.png)

*Figure 62-4: DHCP lease renewal and rebinding processes* This diagram shows the example of a client presently holding a lease with Server 2 attempting to contact it to renew the lease. However, in this case, Server 2 is down for maintenance. The server is unable to respond, and the client remains stuck at step 2 in the renewal/rebinding process. It keeps sending DHCPREQUEST messages to Server 2 until its T2 timer expires. It then enters the rebinding state and broadcasts a DHCPREQUEST message, which is heard by Server 1, which agrees to extend its current lease.

> *图 62-4：DHCP 租约续期和重新绑定过程* 此图展示了一个示例：当前持有 Server 2 租约的客户端尝试联系 Server 2 以续期租约。然而在本例中，Server 2 正在停机维护。该服务器无法响应，客户端因此停留在续期/重新绑定过程的步骤 2。它会不断向 Server 2 发送 DHCPREQUEST 消息，直到其 T2 计时器到期。随后它进入重新绑定状态并广播 DHCPREQUEST 消息，该消息被 Server 1 收到，Server 1 同意延长其当前租约。

## DHCP Early Lease Termination (Release) Process

> **DHCP 租约提前终止（释放）过程**

A TCP/IP host can’t really do much without an IP address; it’s a fundamental component of the Internet Protocol (IP), on which all TCP/IP protocols and applications run. When a host has either a manual IP address assignment or an infinite lease, it obviously never needs to worry about losing its IP address. When a host has a finite DHCP lease, it will use the renewal/rebinding process to try to hang on to its existing IP address as long as possible.

> 没有 IP 地址，TCP/IP 主机几乎什么也做不了；它是网际协议（IP）的基础组成部分，所有 TCP/IP 协议和应用程序都运行在其上。当主机采用手动 IP 地址分配或拥有无限期租约时，它显然永远不必担心失去自己的 IP 地址。当主机持有有限期的 DHCP 租约时，它会使用续期/重新绑定过程来尽可能长久地保留现有 IP 地址。

So, under normal circumstances, a client will continue trying to extend its existing lease indefinitely. In certain cases, however, a host may decide to terminate its lease. This usually will not be something the client just decides to do spontaneously. It will occur in response to a specific request from the user to end the lease. A user may terminate a lease for a number of reasons, including the following:

> 因此，在正常情况下，客户端会不断尝试无限期地延长其现有租约。不过在某些情况下，主机可能会决定终止其租约。这通常不是客户端自发决定的，而是为了响应用户发出的明确结束租约请求。用户可能出于多种原因终止租约，包括以下几种：

- The client is being moved to a different network.

> - 客户端正在被移动到另一个网络。

- The network is having its IP addresses renumbered.

> - 网络正在重新编排 IP 地址。

- The user wants the host to negotiate a new lease with a different server.

> - 用户希望主机与另一台服务器协商新的租约。

- The user wants to reset the lease to fix some sort of a problem.

> - 用户希望重置租约以解决某种问题。

In any of these cases, the user can end the lease through a process called early lease termination or lease release. This is a very simple, unidirectional communication. The client sends a special DHCPRELEASE message unicast to the server that holds its current lease, to tell it that the lease is no longer required. The server then records the lease as having been ended. It does not need to reply back to the client.

> 在上述任何一种情况下，用户都可以通过称为“租约提前终止”或“租约释放”的过程来结束租约。这是一种非常简单、单向的通信。客户端向持有其当前租约的服务器单播发送一条特殊的 DHCPRELEASE 消息，告知不再需要该租约。随后服务器将该租约记录为已结束。它无需向客户端回复。

The reason that the client can just assume that the lease termination has been successful is that this is not a mandatory part of the DHCP protocol. Having clients send DHCPRELEASE to end a lease is considered a courtesy, rather than a requirement. It is more efficient to have clients inform servers when they no longer need a lease, and this also allows the IP address in the terminated lease to be reused more quickly. However, DHCP servers are designed to handle the case where a client seemingly disappears without formally ending an existing lease.

> 客户端之所以可以直接假定租约终止已经成功，是因为这并非 DHCP 协议的强制组成部分。让客户端发送 DHCPRELEASE 来结束租约被视为一种礼节，而非硬性要求。让客户端在不再需要租约时通知服务器会更加高效，这也使得已终止租约中的 IP 地址能够更快地被重新使用。不过，DHCP 服务器在设计上也能够处理客户端在没有正式结束现有租约的情况下似乎“突然消失”的情形。

## DHCP Parameter Configuration Process for Clients with Non-DHCP Addresses

> **针对非 DHCP 地址客户端的 DHCP 参数配置过程**

The majority of DHCP clients make use of the protocol to obtain both an IP address and other configuration parameters. This is the reason why so much of DHCP is oriented around address assignment and leasing. A conventional DHCP client obtains all its configuration parameters at the same time it gets an IP address, using the message exchanges and processes described in the preceding sections of this chapter.

> 大多数 DHCP 客户端都使用该协议同时获取 IP 地址和其他配置参数。这就是为什么 DHCP 的大部分内容都围绕地址分配和租约管理展开。常规的 DHCP 客户端会使用本章前几节所述的消息交互和流程，在获取 IP 地址的同时获取其所有配置参数。

There are cases where a device with an IP address assigned using a method other than DHCP still wants to use DHCP servers to obtain other configuration parameters. The main advantage of this is administrative convenience; it allows a device with a static IP address to still be able to automatically get other parameters the same way that regular DHCP clients do.

> 有时，某台设备虽然使用了 DHCP 以外的方法来分配 IP 地址，但仍然希望通过 DHCP 服务器获取其他配置参数。这样做的主要优势在于管理便利性；它使拥有静态 IP 地址的设备依然能够像普通 DHCP 客户端那样自动获取其他参数。

Ironically, one common case where this capability can be used is in configuring DHCP servers themselves! Administrators normally do not use DHCP to provide an IP address to a DHCP server, but they may want to use it to tell the server other parameters. In this case, the server requesting the parameters actually acts as a client for the purpose of the exchange with another server.

> 颇具讽刺意味的是，这种功能的一个常见应用场景就是配置 DHCP 服务器本身！管理员通常不会用 DHCP 来为 DHCP 服务器分配 IP 地址，但他们可能希望用它来告知服务器其他参数。在这种情况下，请求参数的服务器在与另一台服务器交互时，实际上扮演的是客户端的角色。

The original DHCP standard did not provide any mechanism for this sort of non-IP configuration to take place. RFC 2131 revised the protocol, adding a new message type (DHCPINFORM) that allows a device to request configuration parameters without going through the full leasing process. This message is used as part of a simple bidirectional communication that is separate from the leasing communications we have looked at so far. Since it doesn’t involve IP address assignment, it is not part of the lease life cycle, nor is it part of the DHCP client FSM.

> 最初的 DHCP 标准并未提供任何机制来执行这种非 IP 配置。RFC 2131 修订了该协议，增加了一种新的消息类型（DHCPINFORM），使设备无需经过完整的租约获取过程即可请求配置参数。该消息用于一种简单的双向通信，与我们目前所看的租约通信相互独立。由于它不涉及 IP 地址分配，因此不属于租约生命周期的一部分，也不属于 DHCP 客户端有限状态机（FSM）的一部分。

The following steps show how a device with an externally configured address uses DHCP to get other parameters (see Figure 62-5):

> 以下步骤展示了拥有外部配置地址的设备如何使用 DHCP 获取其他参数（见图 62-5）：

### 1. Client Creates DHCPINFORM Message

> **1. 客户端创建 DHCPINFORM 消息**

The client (which may be a DHCP server acting as a client) creates a DHCPINFORM message. It fills in its own IP address in the CIAddr field, since that IP address is current and valid. It may request specific parameters using the Parameter Request List option or simply accept the defaults provided by the server.

> 客户端（它可能是充当客户端的 DHCP 服务器）创建一条 DHCPINFORM 消息。由于其自身的 IP 地址是当前有效的，它会将该地址填入 CIAddr 字段。它可以使用 Parameter Request List（参数请求列表）选项请求特定参数，也可以直接接受服务器提供的默认参数。

### 2. Client Sends DHCPINFORM Message

> **2. 客户端发送 DHCPINFORM 消息**

The client sends the DHCPINFORM message unicast, if it knows the identity and address of a DHCP server; otherwise, it broadcasts it.

> 如果客户端知道某台 DHCP 服务器的身份和地址，它就以单播方式发送该 DHCPINFORM 消息；否则，它就广播该消息。

### 3. Server Receives and Processes DHCPINFORM Message

> **3. 服务器接收并处理 DHCPINFORM 消息**

The message is received and processed by the DHCP server or servers (if there are multiple servers and the request was broadcast). Each server checks to see if it has the parameters needed by the client in its database.

> 该消息由 DHCP 服务器（如果有多台服务器且请求是广播发送的，则由多台服务器）接收并处理。每台服务器都会检查其数据库中是否存有客户端所需的参数。

### 4. Server Creates DHCPACK Message

> **4. 服务器创建 DHCPACK 消息**

Each server that has the information the client needs creates a DHCPACK message, which includes the needed parameters in the appropriate DHCP option fields. (Often, this will be only a single server.)

> 每台拥有客户端所需信息的服务器都会创建一条 DHCPACK 消息，并在相应的 DHCP 选项字段中包含所需参数。（通常情况下，这只会有一台服务器。）

### 5. Server Sends DHCPACK Message

> **5. 服务器发送 DHCPACK 消息**

The server sends the message unicast back to the client.

> 服务器以单播方式将该消息发回给客户端。

### 6. Client Receives and Processes DHCPACK Message

> **6. 客户端接收并处理 DHCPACK 消息**

The client receives the DHCPACK message sent by the server, processes it, and sets its parameters accordingly.

> 客户端接收服务器发送的 DHCPACK 消息，进行处理，并据此设置其参数。

![Figure 62-5: DHCP parameter configuration process / 图 62-5：DHCP 参数配置过程](images/fig_62_5.png)

*Figure 62-5: DHCP parameter configuration process* A device that already has an IP address can use the simple request/reply exchange shown in this figure to get other configuration parameters from a DHCP server. In this case, the client is broadcasting its request.

> *图 62-5：DHCP 参数配置过程* 已经拥有 IP 地址的设备可以使用本图所示的简单请求/回复交互来从 DHCP 服务器获取其他配置参数。在此示例中，客户端以广播方式发送其请求。

If a client receives no reply to its DHCPINFORM message, it will retransmit it periodically. After a retry period, it will give up and use default configuration values. It will also typically generate an error report to inform an administrator or user of the problem.

> 如果客户端没有收到对其 DHCPINFORM 消息的回复，它会定期重传该消息。经过一段重试期后，它会放弃并使用默认配置值。它通常还会生成一份错误报告，以将该问题告知管理员或用户。

> **[Key Concept / 核心概念]** Devices that are not using DHCP to acquire IP addresses can still use its other configuration capabilities. A client can broadcast a DHCPINFORM message to request that any available server send it parameters for how the network is to be used. DHCP servers respond with the requested parameters and/or default parameters, carried in DHCP options of a DHCPACK message.
>
> 不使用 DHCP 获取 IP 地址的设备仍然可以使用 DHCP 的其他配置功能。客户端可以广播一条 DHCPINFORM 消息，请求任何可用的服务器向其发送有关如何使用网络的参数。DHCP 服务器会在 DHCPACK 消息的 DHCP 选项中携带所请求的参数和/或默认参数作为回复。

# Chapter 63: DHCP Messaging, Message Types, and Formats / 第 63 章：DHCP 报文、报文类型与格式

The preceding chapter on DHCP configuration and operation demonstrated how DHCP works by showing the various leasing and information-exchange processes. All of these procedures rely heavily on the exchange of information between the client and server, which is accomplished through DHCP messages. Like all protocols, DHCP uses a special message format and a set of rules that govern how messages are created, addressed, and transported.

> 上一章关于 DHCP 配置与运作的内容，通过展示各种租约和信息交换过程，说明了 DHCP 的工作原理。所有这些过程都高度依赖客户端与服务器之间的信息交换，而这一交换是通过 DHCP 报文实现的。与所有协议一样，DHCP 使用专门的报文格式以及一套规则来管理报文的创建、寻址和传输方式。

In this chapter, I provide the details of how DHCP creates and sends messages, and show the formats used for DHCP messages and options. I begin with a description of how DHCP creates, addresses, and transports messages, and how it deals with message retransmission. I then outline the DHCP general message format, showing how it is similar to the BOOTP message format on which it is based and also where it differs. I describe DHCP options, the format used for them, and the special option overloading feature used for efficiency. I conclude the section with a complete list of DHCP options.

> 在本章中，我将详细介绍 DHCP 如何创建和发送报文，并展示 DHCP 报文及选项所使用的格式。我首先说明 DHCP 如何创建、寻址和传输报文，以及如何处理报文重传；然后概述 DHCP 通用报文格式，展示它与作为其基础的 BOOTP 报文格式在哪些方面相似、又在哪些方面有所不同。接着我将介绍 DHCP 选项、其使用的格式，以及用于提高效率的特殊选项重载（option overloading）功能。最后，我将列出完整的 DHCP 选项清单。

> **[Related Information / 相关信息]** DHCP is most closely related to BOOTP in the area of messaging. DHCP options are based closely on BOOTP vendor extensions (see Chapter 60), and many of the specific DHCP option types are the same as BOOTP vendor information fields. To avoid duplication, the summary table in this chapter lists the options/extensions for both protocols, indicating which ones are used by both BOOTP and DHCP, and which are used only by DHCP.
>
> 在报文机制方面，DHCP 与 BOOTP 的关系最为密切。DHCP 选项紧密基于 BOOTP 厂商扩展（见第 60 章），许多具体的 DHCP 选项类型与 BOOTP 厂商信息字段相同。为避免重复，本章的汇总表同时列出了这两种协议的选项/扩展，并指明哪些同时用于 BOOTP 和 DHCP，哪些仅用于 DHCP。

## DHCP Message Generation, Addressing, Transport, and Retransmission / DHCP 报文的生成、寻址、传输与重传

As you’ve learned, nearly every aspect of DHCP’s operation is oriented around the notion of a client device exchanging information with a server. You can also see this reflected in all of the major characteristics of DHCP messaging. This includes the format of DHCP messages, as well as the specifics of how DHCP messages are created, addressed, and transmitted, and when necessary, retransmitted.

> 如你所见，DHCP 运作的几乎每一个方面都围绕着客户端设备与服务器交换信息这一概念展开。这一点也体现在 DHCP 报文的所有主要特征中，包括 DHCP 报文的格式，以及 DHCP 报文如何创建、寻址、传输和在必要时重传的具体细节。

### Message Generation and General Formatting / 报文生成与通用格式

DHCP messaging is similar in many ways to that of BOOTP, the protocol on which DHCP was based. BOOTP defined only two message types: a request and a reply. DHCP is much more complex. It uses eight different types of messages, but these are still categorized as either request or reply messages, depending on who sends them and why. DHCP uses a special DHCP Message Type option to indicate the exact DHCP message type, but still treats a message from a client seeking information as a request, and a response from a server containing information as a reply.

> DHCP 的报文机制在许多方面与其所基于的 BOOTP 协议相似。BOOTP 仅定义了两种报文类型：请求（request）和回复（reply）。DHCP 要复杂得多。它使用八种不同类型的报文，但根据发送方及其目的，这些报文仍然被归类为请求报文或回复报文。DHCP 使用专门的 DHCP 报文类型（DHCP Message Type）选项来指明确切的 DHCP 报文类型，但仍将客户端请求信息的报文视为请求，将服务器包含信息的响应视为回复。

A client generates a message using the general DHCP message format, which is very similar to the BOOTP message format. When a server replies to a client message, it does not generate the reply as a completely new message, but rather copies the client request, changes fields as appropriate, and sends the reply back to the client. A special transaction identifier (XID) is placed in the request and maintained in the reply, which allows a client to know which reply goes with a particular request.

> 客户端使用通用 DHCP 报文格式生成报文，该格式与 BOOTP 报文格式非常相似。当服务器回复客户端报文时，它不会将回复作为一条全新的报文生成，而是复制客户端的请求，按需修改相应字段，然后将回复发回给客户端。请求中会放入一个特殊的事务标识符（XID），并在回复中保持不变，从而使客户端能够确定哪条回复对应哪一个特定请求。

### Message Transport / 报文传输

DHCP uses the User Datagram Protocol (UDP) for transport, just as BOOTP does, and for the same reasons: simplicity and support for broadcasts. It also has many of the same addressing concerns as BOOTP, as discussed in Chapter 60. Clients usually will send requests by broadcast on the local network, to allow them to contact any available DHCP server. The exception to this is when a client is trying to renew a lease with a server that it already knows. For compatibility with BOOTP, DHCP uses the same well-known (reserved) UDP port number, 67, for client requests to servers.

> DHCP 与 BOOTP 一样，使用用户数据报协议（UDP）进行传输，原因也相同：简单且支持广播。它也面临许多与 BOOTP 相同的寻址问题（如第 60 章所述）。客户端通常在本地网络上通过广播发送请求，以便联系到任何可用的 DHCP 服务器。唯一的例外是客户端试图向已知的服务器续订租约时。为了与 BOOTP 兼容，DHCP 在客户端发往服务器的请求中使用相同的熟知（保留）UDP 端口号 67。

Some DHCP message exchanges require a server to respond back to a client that has a valid and active IP address. An example is a DHCPACK message sent in reply to a DHCPINFORM request. In this situation, the server can always send a reply unicast back to the client. Other message exchanges, however, present the same chicken-and-egg conundrum that we saw with BOOTP: If a client is using DHCP to obtain an IP address, we can’t assume that IP address is available for us to use to send a reply.

> 某些 DHCP 报文交换要求服务器回复给已经拥有有效且可用 IP 地址的客户端。例如，服务器为响应 DHCPINFORM 请求而发送的 DHCPACK 报文。在这种情况下，服务器总是可以向客户端单播发送回复。然而，其他报文交换则面临与 BOOTP 相同的“先有鸡还是先有蛋”的难题：如果客户端正在使用 DHCP 获取 IP 地址，我们就不能假设该 IP 地址已经可用于向其发送回复。

In BOOTP, there were two possible solutions to this situation: The server could send back its reply using broadcast addressing as well, or the server could send back a reply directly to the host at layer 2. Due to the performance problems associated with broadcasts, DHCP tries to make the latter method the default for server replies. It assumes that a client’s TCP/IP software will be capable of accepting and processing an IP datagram delivered at layer 2, even before the IP stack is initialized.

> 在 BOOTP 中，针对这种情况有两种可能的解决方案：服务器也可以通过广播寻址发回回复，或者服务器在第 2 层直接向主机发回回复。由于广播会带来性能问题，DHCP 尽量将后一种方法设为服务器回复的默认方式。它假定即使在 IP 协议栈初始化之前，客户端的 TCP/IP 软件也能够接收并处理在第 2 层传递的 IP 数据报。

As the standard itself puts it, “DHCP requires creative use of the client’s TCP/IP software and liberal interpretation of RFC 1122.” RFC 1122 is a key standard describing the detailed implementation requirements of TCP/IP hosts. The DHCP standard, however, acknowledges the fact that not all devices may support this behavior. It allows a client to force servers to send back replies using broadcasts instead. This is done by the client setting the special Broadcast (B) flag to 1 in its request.

> 正如标准本身所说：“DHCP 需要创造性地使用客户端的 TCP/IP 软件，并对 RFC 1122 进行宽松解读。”RFC 1122 是一份描述 TCP/IP 主机详细实现要求的关键标准。然而，DHCP 标准也承认并非所有设备都支持这种行为。它允许客户端强制服务器改为通过广播发回回复，具体做法是客户端在其请求中将专门的广播（B）标志位设为 1。

Since DHCP, like BOOTP, must use either layer 2 delivery or layer 3 broadcasts for server replies, it requires a separate well-known port number for servers to send to. Again, for compatibility with BOOTP, the same port number is used, 68. This port number is used whether a server reply is sent unicast or broadcast.

> 由于 DHCP 与 BOOTP 一样，在服务器回复时必须使用第 2 层传递或第 3 层广播，因此它需要一个单独的熟知端口号供服务器发送目标使用。同样，为了与 BOOTP 兼容，它使用相同的端口号 68。无论服务器回复是通过单播还是广播发送，都使用该端口号。

> **[Key Concept / 核心概念]** Requests from BOOTP clients are normally sent broadcast, to reach any available DHCP server. However, there are certain exceptions, such as in lease renewal, when a request is sent directly to a known server. DHCP servers can send their replies either broadcast to the special port number reserved for DHCP clients or unicast using layer 2. The DHCP standards specify that layer 2 delivery should be used when possible to avoid unnecessary broadcast traffic.
>
> 来自 BOOTP 客户端的请求通常以广播方式发送，以便到达任何可用的 DHCP 服务器。但也有某些例外情况，例如在续订租约时，请求会直接发送给已知的服务器。DHCP 服务器可以将回复广播发送到为 DHCP 客户端保留的专用端口号，也可以使用第 2 层进行单播发送。DHCP 标准规定，应尽可能使用第 2 层传递，以避免不必要的广播流量。

### Retransmission of Lost Messages / 丢失报文的重传

Using UDP provides benefits such as simplicity and efficiency to DHCP, but since UDP is unreliable, there is no guarantee that messages will get to their destination. This can lead to potential confusion on the part of a client. Consider, for example, a client sending a DHCPDISCOVER message and waiting for DHCPOFFER messages in reply. If it gets no response, does this mean that there is no DHCP server willing to offer it service or simply that its DHCPDISCOVER got lost somewhere on the network? The same applies to most other request/reply sequences, such as a client waiting for a DHCPACK or DHCPNAK message in reply to a DHCPREQUEST or DHCPINFORM message.

> 使用 UDP 为 DHCP 带来了简单高效等优点，但由于 UDP 是不可靠的，无法保证报文一定能够到达目的地。这可能会让客户端陷入困惑。例如，假设客户端发送了 DHCPDISCOVER 报文并等待 DHCPOFFER 回复。如果没有收到任何响应，这究竟意味着没有 DHCP 服务器愿意提供服务，还是仅仅说明它的 DHCPDISCOVER 在网络中的某处丢失了？这一问题同样适用于大多数其他请求/回复序列，例如客户端在等待对 DHCPREQUEST 或 DHCPINFORM 报文的 DHCPACK 或 DHCPNAK 回复时。

The fact that messages can be lost means that DHCP itself must keep track of messages sent, and if there is no response, retransmit them. Since there are so many message exchanges in DHCP, there is much that can go wrong. As in BOOTP, DHCP puts responsibility for this squarely on the shoulders of the client. This makes sense, since the client initiates contact and can most easily keep track of messages sent and retransmit them when needed. A server can’t know when a client’s request is lost, but a client can react when it doesn’t receive a reply from the server.

> 报文可能丢失这一事实意味着 DHCP 自身必须跟踪已发送的报文，如果未收到响应，则进行重传。由于 DHCP 中的报文交换非常多，可能出错的环节也很多。与 BOOTP 一样，DHCP 将这一责任完全交给客户端承担。这很合理，因为是客户端发起通信，最容易跟踪已发送的报文并在需要时重传。服务器无法知道客户端的请求何时丢失，但客户端可以在未收到服务器回复时做出反应。

In any request/reply message exchange, the client uses a retransmission timer that is set to a period of time that represents how long it is reasonable for it to wait for a response. If no reply is received by the time the timer expires, the client assumes that either its request or the response coming back was lost. The client then retransmits the request. If this request again elicits no reply, the client will continue retransmitting for a period of time.

> 在任何请求/回复报文交换中，客户端都会使用一个重传定时器，将其设置为一个合理等待响应的时间段。如果在定时器超时前未收到回复，客户端会认为要么是自己的请求丢失了，要么是返回的响应丢失了。随后客户端会重传该请求。如果重传的请求仍然没有收到回复，客户端会在一段时间内继续重传。

To prevent large numbers of DHCP clients from retransmitting requests simultaneously (which would potentially clog the network), the client must use a randomized exponential backoff algorithm to determine when exactly a retransmission is made. As in BOOTP, this is similar to the technique used to recover from collisions in Ethernet. The DHCP standard specifies that the delay should be based on the speed of the underlying network between the client and the server. More specifically, it says that in a standard Ethernet network, the first retransmission should be delayed 4 seconds plus or minus a random value from 0 to 1 second; in other words, some value is chosen between 3 and 5 seconds. The delay is then doubled with each subsequent transmission (7 to 9 seconds, then 15 to 17 seconds, and so forth) up to a maximum of 64 ± 1 second.

> 为了防止大量 DHCP 客户端同时重传请求（这可能会阻塞网络），客户端必须使用随机指数退避（randomized exponential backoff）算法来确定具体的重传时机。与 BOOTP 一样，这类似于以太网中用于从冲突中恢复的技术。DHCP 标准规定，延迟时间应基于客户端与服务器之间底层网络的速度。更具体地说，在标准以太网中，第一次重传应延迟 4 秒加减一个 0 到 1 秒之间的随机值；换句话说，在 3 到 5 秒之间随机选取一个值。此后每次传输的延迟都会翻倍（7 到 9 秒，然后 15 到 17 秒，依此类推），最大不超过 64 ± 1 秒。

To prevent it from retrying endlessly, the client normally has logic that limits the number of retries. The amount of time that retransmissions go on depends on the type of request being sent; that is, what process is being undertaken. If a client is forced to give up due to too many retries, it will generally either take some sort of default action or generate an error message.

> 为了防止无休止地重试，客户端通常具备限制重试次数的逻辑。重传持续的时间取决于所发送请求的类型，即当前正在执行的过程。如果客户端因重试次数过多而被迫放弃，它通常会采取某种默认操作或生成错误消息。

> **[Key Concept / 核心概念]** Like BOOTP, DHCP uses UDP for transport, which does not provide any reliability features. DHCP clients must detect when requests are sent and no response is received, and retransmit requests periodically. Special logic is used to prevent clients from sending excessive numbers of requests during difficult network conditions.
>
> 与 BOOTP 一样，DHCP 使用 UDP 进行传输，而 UDP 不提供任何可靠性保障功能。DHCP 客户端必须检测请求发出后未收到响应的情况，并定期重传请求。协议采用专门的逻辑来防止客户端在网络状况不佳时发送过多请求。

## DHCP Message Format / DHCP 报文格式

When DHCP was created, its developers had a bit of an issue related to how exactly they should structure DHCP messages. BOOTP was already widely used, and maintaining compatibility between DHCP and BOOTP was an important goal. This meant that DHCP’s designers needed to continue using the existing BOOTP message format. However, DHCP has more functionality than BOOTP, and this means that it can hold more information than can easily fit in the limited BOOTP message format.

> 在创建 DHCP 时，其开发者在如何具体组织 DHCP 报文结构方面遇到了一个难题。BOOTP 已经得到广泛使用，保持 DHCP 与 BOOTP 之间的兼容性是一个重要目标。这意味着 DHCP 的设计者需要继续使用现有的 BOOTP 报文格式。然而，DHCP 的功能比 BOOTP 更多，这意味着它需要携带的信息超出了有限的 BOOTP 报文格式所能轻松容纳的范围。

This apparent contradiction was resolved in two ways:

> 这一表面上的矛盾通过两种方式得到解决：

- The existing BOOTP message format was maintained for basic functionality, but DHCP clients and servers were programmed to use the BOOTP message fields in slightly different ways.
  > 保留现有的 BOOTP 报文格式以实现基本功能，但通过编程让 DHCP 客户端和服务器以略微不同的方式使用 BOOTP 报文字段。

- The BOOTP vendor extensions were formalized and became DHCP options. Despite the name options, some of these additional fields are for basic DHCP functionality, and they are quite mandatory!
  > 将 BOOTP 厂商扩展正式化并演变为 DHCP 选项。尽管名称叫做“选项”，但其中一些附加字段用于实现 DHCP 的基本功能，实际上是强制性的！

With this dual approach, DHCP devices have access to the extra information they need. Meanwhile, the basic field format is unchanged, allowing DHCP servers to communicate with older BOOTP clients, which ignore the extra DHCP information that doesn’t relate to them. See the discussion of BOOTP/DHCP interoperability (in Chapter 64) for more information.

> 通过这种双重方式，DHCP 设备可以获取所需的额外信息；同时，基本字段格式保持不变，从而允许 DHCP 服务器与较旧的 BOOTP 客户端通信，后者会忽略与自己无关的额外 DHCP 信息。更多信息请参阅第 64 章关于 BOOTP/DHCP 互操作性的讨论。

The DHCP message format is illustrated in Figure 63-1 and described fully in Tables 63-1 and 63-2. In the table, I have specifically indicated which fields are used in DHCP in a manner similar to how they are used in BOOTP, and which are significantly different.

> DHCP 报文格式如图 63-1 所示，并在表 63-1 和表 63-2 中进行了完整说明。在表格中，我特别指明了哪些字段在 DHCP 中的用法与在 BOOTP 中类似，以及哪些字段存在显著差异。

![Figure 63-1: DHCP message format / 图 63-1：DHCP 报文格式](images/fig_63_1.png)

![Table 63-1: DHCP Message Format / 表 63-1：DHCP 报文格式](images/table_63_1.png)

![Table 63-1: DHCP Message Format (continued) / 表 63-1：DHCP 报文格式（续）](images/table_63_1_cont.png)

![Table 63-2: DHCP Message HType Values / 表 63-2：DHCP 报文 HType 值](images/table_63_2.png)

The DHCP standard does not specify the details of how DHCP messages are encapsulated within UDP. I would assume that due to the other similarities to BOOTP, DHCP maintains BOOTP’s optional use of message checksums. It also most likely assumes that messages will not be fragmented (sent with the Do Not Fragment bit set to 1 in the IP datagram). This is to allow BOOTP clients to avoid the complexity of reassembling fragmented messages.

> DHCP 标准并未详细规定 DHCP 报文如何封装在 UDP 中。我推测，由于其他方面与 BOOTP 相似，DHCP 保留了 BOOTP 中可选使用报文校验和的做法。它也很可能假定报文不会被分片（即在 IP 数据报中将“不分片”标志位设为 1 发送），这样做是为了让 BOOTP 客户端避免重组分片报文的复杂性。

Unlike with BOOTP, which has a fixed message size, DHCP messages are variable in length. This is the result of changing BOOTP’s 64-byte Vend field into the variable-length Options field. DHCP relies on options much more than BOOTP does, and a device must be capable of accepting a message with an Options field at least 312 bytes in length. The SName and File fields may also be used to carry options, as described in the next section.

> 与具有固定报文长度的 BOOTP 不同，DHCP 报文的长度是可变的。这是将 BOOTP 的 64 字节 Vend 字段改为可变长度 Options 字段的结果。DHCP 对选项的依赖远高于 BOOTP，设备必须能够接收 Options 字段长度至少为 312 字节的报文。SName 和 File 字段也可以用来携带选项，如下一节所述。

## DHCP Options / DHCP 选项

When BOOTP was first developed, its message format included a 64-byte Vend field, called the Vendor-Specific Area. The idea behind this field was to provide flexibility to the protocol. The BOOTP standard did not define any specific way of using this field. Instead, the field was left open for the creators of different types of hardware to use it to customize BOOTP to meet the needs of their clients and/or servers.

> BOOTP 最初开发时，其报文格式中包含一个 64 字节的 Vend 字段，称为厂商特定区域（Vendor-Specific Area）。设置该字段的初衷是为协议提供灵活性。BOOTP 标准并未定义该字段的任何具体用法，而是将其留空，供不同类型的硬件制造商用来定制 BOOTP，以满足其客户端和/或服务器的需求。

Including this sort of undefined field is a good idea because it makes a protocol easily extensible—allowing the protocol to be easily enhanced in the future through the definition of new fields while not disturbing any existing fields. The problem with the BOOTP Vendor-Specific Area, however, is that the extensibility was vendor-specific. It was useful only for special fields that were particular to a single vendor.

> 包含这类未定义字段是一个好主意，因为它使协议易于扩展——允许将来通过定义新字段来轻松增强协议，同时不会干扰任何现有字段。然而，BOOTP 厂商特定区域的问题在于，这种扩展性是特定于厂商的，它只适用于某个单一厂商独有的特殊字段。

What was really needed was a way to define new fields for general-purpose, vendor-independent parameter communication, but there was no field in the BOOTP message format that would let this happen. The solution came in the form of RFC 1048, which defined a technique called BOOTP vendor information extensions. This method redefines the Vendor-Specific Area to allow it to carry general parameters between a client and server. This idea was so successful that it largely replaced the older vendor-specific use of the Vend field.

> 真正需要的是一种用于定义通用、与厂商无关的参数通信新字段的方法，但 BOOTP 报文格式中没有能实现这一点的字段。解决方案以 RFC 1048 的形式出现，它定义了一种称为 BOOTP 厂商信息扩展（BOOTP vendor information extensions）的技术。该方法重新定义了厂商特定区域，使其能够在客户端和服务器之间携带通用参数。这一想法非常成功，在很大程度上取代了 Vend 字段原有的厂商特定用途。

DHCP maintains, formalizes, and further extends the idea of using the Vend field to carry general-purpose parameters. Instead of being called vendor information extensions or vendor information fields, these fields are now called simply DHCP options. Similarly, the Vend field has been renamed the Options field, reflecting its new role as a way of conveying vendor-independent options between a client and server.

> DHCP 保留、正式化并进一步扩展了使用 Vend 字段携带通用参数的理念。这些字段不再被称为厂商信息扩展或厂商信息字段，而是简称为 DHCP 选项（DHCP options）。同样，Vend 字段也被重命名为 Options（选项）字段，以反映其在客户端和服务器之间传递与厂商无关的选项这一新角色。

### Options and Option Format / 选项与选项格式

Keeping with the desire to maintain compatibility between BOOTP and DHCP, the DHCP Options field is, in most ways, the same as the vendor-independent interpretation of the BOOTP Vend field introduced by RFC 1048. The first four bytes of the field still carry the magic cookie value 99.130.83.99 to identify the information as vendor-independent option fields. The rest of the Option field consists of one or more subfields, each of which has a type, length, value (TLV-encoded) substructure, as in BOOTP.

> 为了保持 BOOTP 与 DHCP 之间的兼容性，DHCP Options 字段在大多数方面与 RFC 1048 引入的 BOOTP Vend 字段的厂商无关解释相同。该字段的前四个字节仍然携带魔数（magic cookie）值 99.130.83.99，用于将信息标识为与厂商无关的选项字段。Option 字段的其余部分由一个或多个子字段组成，与 BOOTP 一样，每个子字段都采用类型-长度-值（TLV 编码）的子结构。

The main differences between BOOTP vendor information fields and DHCP options are the field names and the fact that the DHCP Options field is variable in length (the BOOTP Vend field is fixed at 64 bytes). The structure of the DHCP Options field as a whole is shown in Figure 63-2, and the subfield names of each option are described in Table 63-3.

> BOOTP 厂商信息字段与 DHCP 选项之间的主要区别在于字段名称，以及 DHCP Options 字段的长度是可变的（BOOTP Vend 字段固定为 64 字节）。DHCP Options 字段的整体结构如图 63-2 所示，每个选项的子字段名称在表 63-3 中进行了说明。

![Figure 63-2: DHCP Options field format / 图 63-2：DHCP 选项字段格式](images/fig_63_2.png)

The format of the DHCP Options field is, unsurprisingly, very similar to that of the BOOTP Vendor-Specific Area, as shown in Figure 60-4 in Chapter 60. The Options field begins with the same four-byte magic cookie and then contains a number of variable-length option fields. Each option has the format described in Table 63-3.

> 毫不意外，DHCP Options 字段的格式与第 60 章图 60-4 所示的 BOOTP 厂商特定区域非常相似。Options 字段以相同的 4 字节魔数开头，随后包含若干可变长度的选项字段。每个选项的格式如表 63-3 所述。

All of the DHCP options follow the format shown in Table 63-3, except for two special cases, again the same as with BOOTP. A Code value of 0 is used as a pad, when subfields need to be aligned on word boundaries; it contains no information. The value 255 is used to mark the end of the vendor information fields. Both of these codes contain no actual data, so to save space, when either is used, just the single Code value is included and the Len and Data fields are omitted. A device seeing a Code value of 0 just skips it as filler. A device seeing a Code value of 255 knows it has reached the end of the fields in this Options field.

> 除了两种特殊情况（同样与 BOOTP 相同）外，所有 DHCP 选项都遵循表 63-3 所示的格式。当子字段需要按字边界对齐时，Code 值为 0 用作填充（pad），它不包含任何信息。值 255 用于标记厂商信息字段的结束。这两个代码都不包含实际数据，因此为节省空间，在使用其中任何一个时，仅包含单个 Code 值，并省略 Len 和 Data 字段。设备看到 Code 值 0 时只需将其作为填充跳过；看到 Code 值 255 时就知道已到达该 Options 字段中所有字段的末尾。

![Table 63-3: DHCP Option Format / 表 63-3：DHCP 选项格式](images/table_63_3.png)

### Option Categories / 选项类别

Before DHCP was invented, a series of BOOTP standards was published defining the current list of BOOTP vendor information extensions. When DHCP was developed, a single standard was created that merged both BOOTP vendor information extensions and DHCP options, since again, they are basically the same. The most recent of these is RFC 2132, entitled (ta-da!) “DHCP Options and BOOTP Vendor Extensions.”

> 在 DHCP 发明之前，业界曾发布了一系列 BOOTP 标准来定义当时的 BOOTP 厂商信息扩展清单。在开发 DHCP 时，人们创建了一份单一标准，将 BOOTP 厂商信息扩展和 DHCP 选项合并在一起，因为它们本质上是相同的。其中最新的一份是 RFC 2132，标题为“DHCP 选项与 BOOTP 厂商扩展”（DHCP Options and BOOTP Vendor Extensions）。

RFC 2132 lists several dozen fields that can be used either as DHCP options or BOOTP vendor information fields, grouped into several categories. In addition, there is also a set of fields that are used only in DHCP, not in BOOTP. Despite being called options, only some really are optional; others are necessary for the basic operation of DHCP. They are carried as option fields for only one reason: to allow DHCP to keep using the same basic message format as BOOTP for compatibility. Table 63-4 summarizes the categories used for DHCP options.

> RFC 2132 列出了几十个既可用作 DHCP 选项也可用作 BOOTP 厂商信息字段的字段，并将其划分为几个类别。此外，还有一组仅在 DHCP 中使用而不用于 BOOTP 的字段。尽管这些字段被称为“选项”，但只有一部分是真正可选的，其他部分对于 DHCP 的基本运作是必需的。它们之所以以选项字段的形式携带，原因只有一个：让 DHCP 能够为了兼容性而继续使用与 BOOTP 相同的基本报文格式。表 63-4 总结了 DHCP 选项的类别。

![Table 63-4: DHCP Option Categories / 表 63-4：DHCP 选项类别](images/table_63_4.png)

The tables at the end of this chapter provide a complete list of the DHCP options defined in RFC 2132.

> 本章末尾的表格提供了 RFC 2132 中定义的 DHCP 选项的完整清单。

Due to the popularity of DHCP, several other options have been defined since that standard was published. Each time a new option is created, documenting it would have required a new successor to RFC 2132, which would be confusing and time-consuming. Instead, the maintenance of these options and extensions has been moved from the RFC process to a set of files maintained by the Internet Assigned Numbers Authority (IANA), just like so many other parameters. There is also a process by which a developer can request additional standard extensions to be added to DHCP. This is described in section 10 of RFC 2132.

> 由于 DHCP 的普及，在该标准发布后又定义了若干其他选项。如果每创建一个新选项就需要发布一份新的 RFC 2132 替代标准来记录它，那将既令人困惑又耗时。因此，正如许多其他参数一样，这些选项和扩展的维护工作已从 RFC 流程转移到由互联网号码分配机构（IANA）维护的一组文件中。此外，还存在一个供开发者申请向 DHCP 添加新标准扩展的流程，该流程在 RFC 2132 第 10 节中进行了说明。

> **[Key Concept / 核心概念]** DHCP takes BOOTP’s vendor information extensions and formalizes them into an official feature called DHCP options. The BOOTP Vendor Specific Area field becomes the DHCP Options field, and it can contain an arbitrary number of parameters to be sent from the server to the client. Some of these include pieces of data that are actually mandatory for the successful operation of DHCP. There are several dozen DHCP options, which are divided into functional categories.
>
> DHCP 吸纳了 BOOTP 的厂商信息扩展，并将其正式化为名为“DHCP 选项”的官方特性。BOOTP 的厂商特定区域字段演变为 DHCP Options 字段，它可以包含任意数量由服务器发送给客户端的参数。其中一些数据对于 DHCP 的正常运行实际上是强制性的。DHCP 选项共有几十个，按功能划分为多个类别。

### Option Overloading / 选项重载

Since DHCP relies so much more on the use of options than BOOTP did, the size of the Options field could theoretically grow quite large. However, since DHCP is using UDP for transport, the overall size of a message is limited. This theoretically could have led to a situation where a message might run out of room and be unable to carry all its options. Meanwhile, there are two more spacious fields in the message format: SName and File, which are 64 bytes and 128 bytes, respectively. These fields might not even be needed in some cases, because many devices use DHCP for getting a lease and parameters, not to download a boot image. Even if they are needed, they might be carrying much less information than their large fixed size allows.

> 由于 DHCP 对选项的依赖程度远高于 BOOTP，Options 字段的大小在理论上可能会变得非常大。然而，由于 DHCP 使用 UDP 进行传输，报文的总大小是有限制的。这在理论上可能导致报文空间不足，无法携带所有选项的情况。与此同时，报文格式中还有两个空间较大的字段：SName 和 File，长度分别为 64 字节和 128 字节。在某些情况下，这些字段甚至根本用不到，因为许多设备使用 DHCP 是为了获取租约和参数，而不是下载引导镜像。即使需要用到它们，所携带的信息量也可能远小于其巨大的固定长度所允许的容量。

To make better use of the total space in the message format, DHCP includes a special feature called option overloading, which allows the SName and File fields to be used to carry more option fields instead of their conventional information. Use of this option is itself indicated through the use of a DHCP option, Option Overload, which tells a device receiving a message how to interpret the two fields. If option overloading is used, the SName and/or File fields are read and interpreted in the same way as the Options field, after all of the options in the Options field are parsed. If the message actually does need to carry a server name or boot file, these are included as separate options (number 66 and number 67, respectively), which are variable in length and can therefore be made exactly the length needed.

> 为了更充分地利用报文格式中的总空间，DHCP 引入了一项名为“选项重载”（option overloading）的特殊功能，它允许将 SName 和 File 字段用于携带更多选项字段，而非其原本的常规信息。是否使用此功能本身也是通过一个 DHCP 选项——选项重载（Option Overload）——来指示的，该选项告知接收报文的设备如何解释这两个字段。如果使用了选项重载，在解析完 Options 字段中的所有选项后，会以与 Options 字段相同的方式读取并解释 SName 和/或 File 字段。如果报文确实需要携带服务器名称或引导文件名，则将它们作为单独的选项（分别是选项 66 和选项 67）包含进来；这两个选项的长度是可变的，因此可以按实际所需长度精确设置。

Incidentally, the creators of DHCP did recognize that even though vendor-independent options are important, a vendor might want to be able to send vendor-specific information just as the original BOOTP defined. To this end, they created a DHCP option called Vendor Specific Information. This option allows a vendor to encapsulate a set of vendor-specific option fields within the normal DHCP option structure. In essence, you can think of this as a way of nesting a conventional BOOTP Vend field (of variable length) within a single DHCP option. Other DHCP options can be carried simultaneously, subject to overall message-length limits. Note that this supplements an already existing BOOTP option that allows reference to be made to a file containing vendor-specific information.

> 顺便一提，DHCP 的设计者确实意识到，尽管与厂商无关的选项很重要，但厂商可能仍希望像原始 BOOTP 所定义的那样发送厂商特定信息。为此，他们创建了一个名为“厂商特定信息”（Vendor Specific Information）的 DHCP 选项。该选项允许厂商在正常的 DHCP 选项结构内封装一组厂商特定的选项字段。本质上，你可以将其视为在单个 DHCP 选项内嵌套一个（可变长度的）传统 BOOTP Vend 字段。在报文总长度限制内，其他 DHCP 选项可以同时携带。请注意，这是对现有 BOOTP 选项（允许引用包含厂商特定信息的文件）的补充。

> **[Key Concept / 核心概念]** Since DHCP messages can contain so many options, a special feature called option overloading was created. When enabled, overloading allows options to make use of the large SName and File fields in the DHCP message format for options.
>
> 由于 DHCP 报文可能包含大量选项，因此设计了一项名为“选项重载”的特殊功能。启用后，重载允许选项利用 DHCP 报文格式中空间较大的 SName 和 File 字段来存放选项。

## Summary of DHCP Options/BOOTP Vendor Information Fields / DHCP 选项/BOOTP 厂商信息字段汇总

BOOTP vendor information fields are used to carry additional vendor-independent configuration parameters. These were used as the basis for DHCP options, which extend the concept to include parameters used to manage the operation of DHCP as a whole, as described in the previous section. Since BOOTP vendor information fields and DHCP options are essentially the same (except for the DHCP-specific fields), they are described in the same TCP/IP standard, and hence, in this single part of the book.

> BOOTP 厂商信息字段用于携带额外的、与厂商无关的配置参数。这些字段被用作 DHCP 选项的基础，而 DHCP 选项扩展了这一概念，将用于管理 DHCP 整体运作的参数也纳入其中（如上一节所述）。由于 BOOTP 厂商信息字段和 DHCP 选项本质上是相同的（DHCP 专用字段除外），因此它们在同一份 TCP/IP 标准中进行了描述，也就集中在本书的这一部分进行介绍。

The following tables list each of the DHCP options/BOOTP vendor information fields. The tables show each option’s Code value, the length of the Data subfield for the option, the formal name of the option, and a brief description of how it is used. For simplicity in the tables, where I say option, please read it as option/vendor information field, since they are the same (except, for the DHCP-specific options).

> 下面的表格列出了每一个 DHCP 选项/BOOTP 厂商信息字段。表格展示了每个选项的 Code（代码）值、Data（数据）子字段的长度、选项的正式名称，以及其用途的简要说明。为简化表格表述，表中凡提到“选项”，请将其理解为“选项/厂商信息字段”，因为二者是相同的（DHCP 专用选项除外）。

> **[Note / 注意]** There are a lot of options in these tables, and some of them define parameters that are used by somewhat obscure protocols that I do not cover in this book. The brief descriptions may not be enough for you to completely understand how each and every option is used. Note in particular that many of the original BOOTP vendor information fields that are used to communicate the addresses of certain types of servers are now archaic and may no longer be used.
>
> 这些表格中包含大量选项，其中一些定义了本书未涵盖的较为冷门协议所使用的参数。简要说明可能不足以让你完全理解每一个选项的具体用法。请特别注意，许多最初用于传递特定类型服务器地址的 BOOTP 厂商信息字段如今已经过时，可能不再使用。

### RFC 1497 Vendor Extensions / RFC 1497 厂商扩展

Table 63-5 shows the DHCP/BOOTP options that were originally defined in RFC 1497.

> 表 63-5 展示了最初在 RFC 1497 中定义的 DHCP/BOOTP 选项。

![Table 63-5: DHCP/BOOTP Options: RFC 1497 Vendor Extensions / 表 63-5：DHCP/BOOTP 选项：RFC 1497 厂商扩展](images/table_63_5.png)

![Table 63-5: DHCP/BOOTP Options: RFC 1497 Vendor Extensions (continued) / 表 63-5：DHCP/BOOTP 选项：RFC 1497 厂商扩展（续）](images/table_63_5_cont.png)

### IP Layer Parameters per Host / 每主机 IP 层参数

Table 63-6 shows the parameters that control the operation of IP on a host as a whole. They are not interface-specific.

> 表 63-6 展示了从整体上控制主机 IP 运作的参数。这些参数并非特定于某个接口。

![Table 63-6: DHCP/BOOTP Options: IP Layer Parameters per Host / 表 63-6：DHCP/BOOTP 选项：每主机 IP 层参数](images/table_63_6.png)

### IP Layer Parameters per Interface / 每接口 IP 层参数

Table 63-7 shows the parameters that are specific to a particular host interface at the IP level.

> 表 63-7 展示了在 IP 层特定于主机某个接口的参数。

![Table 63-7: DHCP/BOOTP Options: IP Layer Parameters per Interface / 表 63-7：DHCP/BOOTP 选项：每接口 IP 层参数](images/table_63_7.png)

![Table 63-7: DHCP/BOOTP Options: IP Layer Parameters per Interface (continued) / 表 63-7：DHCP/BOOTP 选项：每接口 IP 层参数（续）](images/table_63_7_cont.png)

### Link Layer Parameters per Interface / 每接口链路层参数

Table 63-8 lists the DHCP/BOOTP options that are specific to a particular link layer (layer 2) interface.

> 表 63-8 列出了特定于某个链路层（第 2 层）接口的 DHCP/BOOTP 选项。

![Table 63-8: DHCP/BOOTP Options: Link Layer Parameters per Interface / 表 63-8：DHCP/BOOTP 选项：每接口链路层参数](images/table_63_8.png)

### TCP Parameters / TCP 参数

The options impacting the operation of TCP are shown in Table 63-9.

> 影响 TCP 运作的选项如表 63-9 所示。

![Table 63-9: DHCP/BOOTP Options: TCP Parameters / 表 63-9：DHCP/BOOTP 选项：TCP 参数](images/table_63_9.png)

### Application and Service Parameters / 应用与服务参数

Table 63-10 shows the miscellaneous options that control the operation of various applications and services.

> 表 63-10 展示了控制各种应用和服务运作的其他选项。

![Table 63-10: DHCP/BOOTP Options: Application and Service Parameters / 表 63-10：DHCP/BOOTP 选项：应用与服务参数](images/table_63_10.png)

![Table 63-10: DHCP/BOOTP Options: Application and Service Parameters (continued) / 表 63-10：DHCP/BOOTP 选项：应用与服务参数（续）](images/table_63_10_cont.png)

![Table 63-11: NetBIOS Over TCP/IP Node Type (Option 46) Values / 表 63-11：NetBIOS over TCP/IP 节点类型（选项 46）取值](images/table_63_11.png)

### DHCP Extensions / DHCP 扩展

Last, but certainly not least, Table 63-12 describes the DHCP-only options that control the operation of the DHCP protocol.

> 最后但同样重要的是，表 63-12 描述了用于控制 DHCP 协议运作的 DHCP 专用选项。

![Table 63-12: DHCP Options: DHCP Extensions / 表 63-12：DHCP 选项：DHCP 扩展](images/table_63_12.png)

![Table 63-12: DHCP Options: DHCP Extensions (continued) / 表 63-12：DHCP 选项：DHCP 扩展（续）](images/table_63_12_cont.png)

![Table 63-13: DHCP Message Type (Option 53) Values / 表 63-13：DHCP 报文类型（选项 53）取值](images/table_63_13.png)

# Chapter 64: DHCP Client/Server Implementation, Features, and IPv6 Support / 第 64 章：DHCP 客户端/服务器实现、特性及 IPv6 支持

The preceding chapters in this part describe the fundamentals of the operation of DHCP: the address leasing system, configuration processes, and messaging. With this foundation in place, we can now proceed to look into some of the more interesting details of how DHCP is implemented. We can also delve into some of the extra capabilities and special features that change the basic DHCP mechanisms we have already studied.

> 本部分的前面几章介绍了 DHCP 运行的基本原理：地址租约系统、配置流程以及消息传递机制。有了这一基础，我们现在可以继续探讨 DHCP 实现方式中一些更有趣的技术细节，也可以深入研究一些能够扩展或改变前述基本 DHCP 机制的附加功能和特殊特性。

In this chapter, I discuss DHCP client/server implementation issues, special features that enhance the protocol, and some of the problems and issues related to making DHCP work. I begin with a discussion of DHCP server and client implementation and management issues. I discuss DHCP message relaying and how it is related to the relaying feature used for the Boot Protocol (BOOTP). I describe the DHCP feature for providing automatic default addressing when a client cannot contact a server, and the conflict detection feature for multiple servers. I then cover some of the issues related to interoperability of DHCP and BOOTP, and provide an outline of some of the more important problems and issues related to DHCP security. I conclude with an overview of DHCP for IP version 6 (DHCPv6).

> 在本章中，我将讨论 DHCP 客户端/服务器的实现问题、增强该协议的特殊特性，以及与 DHCP 正常运行相关的一些问题和事项。我首先讨论 DHCP 服务器和客户端的实现与管理问题；接着讨论 DHCP 消息中继及其与引导协议（BOOTP）所使用的中继功能之间的关系；然后介绍当客户端无法联系到服务器时提供自动默认寻址的 DHCP 特性，以及面向多服务器环境的冲突检测特性。随后，我将探讨 DHCP 与 BOOTP 互操作性相关的一些问题，并概述与 DHCP 安全性相关的一些较为重要的问题。最后，我将概述适用于 IP 第 6 版的 DHCP（DHCPv6）。

## DHCP Server and Client Implementation and Management Issues / DHCP 服务器和客户端的实现与管理问题

DHCP is a client/server protocol, relying on both the server and client to fulfill certain responsibilities. Of the two device roles, the DHCP server is arguably the more important, because it is in the server that most of the functionality of DHCP is actually implemented.

> DHCP 是一种客户端/服务器协议，依赖服务器和客户端共同履行各自的职责。在这两种设备角色中，DHCP 服务器可以说更为重要，因为 DHCP 的绝大多数功能实际上都是在服务器上实现的。

### DHCP Server Implementations / DHCP 服务器实现

The server maintains the configuration database, keeps track of address ranges, and manages leases. For this reason, DHCP servers are typically much more complex than DHCP clients. In essence, without a DHCP server, there really is no DHCP. Thus, deciding how to implement DHCP servers is a large part of implementing the protocol.

> 服务器负责维护配置数据库、跟踪地址范围并管理租约。因此，DHCP 服务器通常比 DHCP 客户端复杂得多。从本质上讲，没有 DHCP 服务器，也就无所谓 DHCP。所以，决定如何实现 DHCP 服务器是部署该协议的很大一部分工作。

A classic DHCP server consists of DHCP server software running on a server hardware platform of one sort or another. A DHCP server usually will not be a dedicated computer, except on very large networks. It is more common for a hardware server to provide DHCP services along with performing other functions, such as acting as an application server, serving as a general database server, providing DNS services, and so forth. So, a DHCP server does not need to be a special computer; any device that can run a DHCP server implementation can act as a server.

> 经典的 DHCP 服务器由运行在某种服务器硬件平台上的 DHCP 服务器软件组成。除非常大型的网络外，DHCP 服务器通常不会是一台专用计算机。更常见的情况是，一台硬件服务器在提供 DHCP 服务的同时还承担其他功能，例如充当应用服务器、通用数据库服务器、提供 DNS 服务等。因此，DHCP 服务器不必是特殊的计算机；任何能够运行 DHCP 服务器实现软件的设备都可以充当服务器。

In fact, the DHCP server may not even need to be a host computer at all. Today, many routers include DHCP functionality. Programming a router to act as a DHCP server allows clients that connect to the router to be automatically assigned IP addresses. This provides numerous potential advantages in an environment where a limited number of public IP addresses is shared among multiple clients, or where IP Network Address Translation (NAT; see Chapter 28) is used to dynamically share a small number of addresses. Since DHCP requires a database, a router that acts as a DHCP server requires some form of permanent storage. This is often implemented using flash memory on routers; “true” servers use hard disk storage.

> 事实上，DHCP 服务器甚至根本不必是一台主机。如今，许多路由器都内置了 DHCP 功能。将路由器配置为 DHCP 服务器后，连接到该路由器的客户端就可以自动获配 IP 地址。在多个客户端共享有限公网 IP 地址的环境中，或者在使用 IP 网络地址转换（NAT；参见第 28 章）动态共享少量地址的环境中，这带来了许多潜在优势。由于 DHCP 需要数据库，充当 DHCP 服务器的路由器必须具备某种形式的永久性存储。路由器上通常使用闪存（flash memory）来实现这一点；而“真正的”服务器则使用硬盘存储。

Virtually all modern operating systems include support for DHCP, including most variants of UNIX, Linux, newer versions of Microsoft Windows, Novell NetWare, and others. In some cases, you may need to run the server version of the operating system to have a host act as a DHCP server. For example, while Microsoft Windows XP supports DHCP, I don’t believe that a DHCP server comes in the Windows XP Home Edition, though you could install one yourself.

> 几乎所有现代操作系统都支持 DHCP，包括大多数 UNIX 变体、Linux、较新版本的 Microsoft Windows、Novell NetWare 等。在某些情况下，你可能需要运行操作系统的服务器版本，才能让主机充当 DHCP 服务器。例如，尽管 Microsoft Windows XP 支持 DHCP，但我认为 Windows XP 家庭版（Home Edition）中并未自带 DHCP 服务器，不过你可以自行安装一个。

### DHCP Server Software Features / DHCP 服务器软件特性

In most networks, you will choose the operating system based on a large number of factors. The choice of operating system will then dictate what options you have for selecting DHCP server software. Most common operating systems have a number of options available for software. While all will implement the core DHCP protocol, they will differ in terms of the usual software attributes: cost, performance, ease of use, and so on. They may also differ in terms of their features, such as the following:

> 在大多数网络中，你会根据大量因素来选择操作系统，而操作系统的选择又决定了你在选择 DHCP 服务器软件时有哪些选项。大多数常见操作系统都有多种软件可供选择。虽然所有软件都会实现核心的 DHCP 协议，但它们在常规软件属性（如成本、性能、易用性等）上会有所不同。它们在特性方面也可能存在差异，例如以下几个方面：

- How they allow address ranges (scopes) to be defined
  > 如何允许定义地址范围（作用域，scopes）

- How clients can be grouped and managed
  > 如何对客户端进行分组和管理

- The level of control an administrator has over parameters returned to a client
  > 管理员对返回给客户端的参数的控制程度

- The level of control an administrator has over general operation of the protocol, such as specification of the T1 and T2 timers and other variables, and how leases are allocated and renewals handled
  > 管理员对协议整体运行的控制程度，例如指定 T1 和 T2 定时器及其他变量，以及如何分配租约和处理续租

- Security features
  > 安全特性

- Ability to interact with DNS to support dynamic device naming
  > 与 DNS 交互以支持动态设备命名的能力

- Optional features such as BOOTP support, conflict detection, and Automatic Private IP Addressing (all discussed later in this chapter)
  > 可选特性，例如 BOOTP 支持、冲突检测和自动专用 IP 寻址（本章稍后都将讨论）

### Choosing the Number of Servers / 选择服务器数量

In setting up DHCP for a network, there are a number of important factors to consider and decisions to be made. One of the most critical is the number of servers you want to have. In theory, each network requires only one DHCP server; in practice, this is often not a great idea. Servers sometimes experience hardware or software failures, or they must be taken down for maintenance. If there is only one server and clients can’t reach it, no DHCP clients will be able to get addresses. For this reason, two or more servers are often used.

> 为网络搭建 DHCP 时，有许多重要因素需要考虑和决策。其中最关键的一项是决定要部署多少台服务器。理论上，每个网络只需要一台 DHCP 服务器；但在实践中，这通常不是个好主意。服务器有时会发生硬件或软件故障，或者必须停机维护。如果只有一台服务器且客户端无法联系到它，那么所有 DHCP 客户端都将无法获取地址。出于这个原因，通常会使用两台或更多台服务器。

If you do use more than one server, you need to carefully plan how you will configure each one. One of the first decisions you will need to make is which servers will be responsible for which addresses and clients. You need to determine whether you want the servers to have distinct or overlapping address pools, as discussed in the explanation of DHCP address ranges in Chapter 61. Distinct pools ensure that addresses remain unique, but result in unallocatable addresses if a server fails. Overlapping addresses are more flexible, but risk address conflicts unless a feature like conflict detection (described later in this chapter) is used.

> 如果确实使用多台服务器，你需要仔细规划每台服务器的配置方式。首先需要决定的事情之一是哪些服务器负责哪些地址和客户端。你需要确定是希望服务器拥有互不重叠的独立地址池，还是重叠的地址池（正如第 61 章对 DHCP 地址范围的解释中所讨论的那样）。独立地址池可以确保地址唯一，但在某台服务器故障时会导致其地址无法分配。重叠地址池更灵活，但除非使用冲突检测（本章稍后介绍）之类的特性，否则存在地址冲突的风险。

### Server Placement, Setup, and Maintenance / 服务器部署位置、设置与维护

Once you know how many servers you want, you need to determine on which part of the network you want to place them. If you have many physical networks, you may also need to use DHCP relaying to allow all clients to reach a server. Since the structure of the network may affect the number of servers you use, many of these decisions are interrelated.

> 确定了所需的服务器数量后，你需要决定将它们部署在网络的哪个部分。如果有多个物理网络，可能还需要使用 DHCP 中继，以便所有客户端都能联系到服务器。由于网络结构可能会影响你使用的服务器数量，这些决策中的许多方面都是相互关联的。

You must make policy decisions related to all the DHCP operating parameters discussed in the previous chapters. The two big decisions are the size and structure of the address pool, and making lease policy decisions such as the lease length and the settings for the T1 and T2 timers. You also must decide which clients will be dynamically allocated addresses and how manually configured clients will be handled.

> 你必须针对前面各章讨论的所有 DHCP 运行参数做出策略决策。其中两个重大决策是地址池的大小与结构，以及制定租约策略（例如租约时长以及 T1 和 T2 定时器的设置）。你还必须决定哪些客户端将动态分配地址，以及如何处理手动配置的客户端。

Finally, it’s essential for the administrator to remember that an organization’s DHCP server is a database server and must be treated accordingly. Like any database server, it must be maintained and managed carefully. Administrative policies must be put into place to ensure the security and efficient operation of the server. Also, unlike certain other types of database systems, the DHCP database is not automatically replicated; the server database should therefore be routinely backed up, and using RAID storage is also a good idea.

> 最后，管理员必须牢记：组织的 DHCP 服务器是一台数据库服务器，必须以对待数据库服务器的方式来对待它。与任何数据库服务器一样，必须对其进行仔细的维护和管理。必须制定管理策略，以确保服务器的安全与高效运行。此外，与某些其他类型的数据库系统不同，DHCP 数据库不会自动复制；因此应当定期备份服务器数据库，使用 RAID 存储也是一个好主意。

### DHCP Client Implementations / DHCP 客户端实现

Just as a DHCP server consists of server software running on a server platform or hardware acting as a server, a DHCP client is simply DHCP client software running on a client device. Most often, a client device is a host computer connected to a TCP/IP internetwork. DHCP is so widely accepted today that virtually all hosts include DHCP client software. The DHCP client is usually integrated into graphical operating systems like Windows, or is implemented using a specific client daemon like dhclient or dhcpd on UNIX/Linux.

> 正如 DHCP 服务器由运行在服务器平台或充当服务器的硬件上的服务器软件组成一样，DHCP 客户端就是运行在客户端设备上的 DHCP 客户端软件。客户端设备通常是连接到 TCP/IP 互联网络的主机。DHCP 如今已被广泛接受，几乎所有主机都包含 DHCP 客户端软件。DHCP 客户端通常集成在 Windows 这样的图形化操作系统中，或者在 UNIX/Linux 上通过特定的客户端守护进程（如 dhclient 或 dhcpd）实现。

Since the entire idea behind DHCP is to put the server in charge of parameter storage, configuration, and address management, DHCP clients are relatively simple. The client implements the messaging protocol and communicates parameters received from the DHCP server to the rest of the TCP/IP software components as needed. It doesn’t do a whole lot else.

> 由于 DHCP 的整体设计理念是让服务器负责参数存储、配置和地址管理，因此 DHCP 客户端相对简单。客户端实现消息传递协议，并根据需要将从 DHCP 服务器接收到的参数传递给其余 TCP/IP 软件组件。它基本不做其他太多事情。

In fact, there’s not really much for an administrator to do to set up a client to use DHCP. In some operating systems, it’s as simple as “throwing a switch,” by enabling DHCP support within the client itself. This prompts the client to then stop using any manually configured parameters and start searching for a DHCP server instead. The server then becomes responsible for the client’s configuration and address assignment.

> 实际上，要让客户端使用 DHCP，管理员并没有太多需要配置的地方。在某些操作系统中，这就像“拨动开关”一样简单，只需在客户端内部启用 DHCP 支持即可。这会促使客户端停止使用任何手动配置的参数，转而开始搜索 DHCP 服务器。随后，服务器便负责该客户端的配置和地址分配。

Since the client doesn’t do a great deal in DHCP other than communicate with the server, not much is required in the way of user software for a DHCP client. In most cases, control over the DHCP client software is accomplished using a TCP/IP configuration utility, as described in Chapter 88. Windows clients use the programs ipconfig or winipcfg to display the status of their current DHCP leases. These programs also allow the client to manually release the current lease or renew it.

> 由于客户端在 DHCP 中除了与服务器通信外并不做太多工作，因此 DHCP 客户端不需要太多的用户软件。在大多数情况下，对 DHCP 客户端软件的控制是通过 TCP/IP 配置实用程序完成的（如第 88 章所述）。Windows 客户端使用 ipconfig 或 winipcfg 程序来显示其当前 DHCP 租约的状态。这些程序还允许客户端手动释放当前租约或对其进行续租。

Releasing the lease means early lease termination using the DHCPRELEASE message. This is usually the only way that a lease is terminated. Renewing the lease is a manual version of the automated renewal process. Releasing and renewing the lease may be done in sequence to reset a client that is in a confused state or is having some other type of DHCP or connectivity problem.

> 释放租约是指使用 DHCPRELEASE 消息提前终止租约。这通常是终止租约的唯一方式。续租则是自动续租过程的手动版本。可以依次执行释放租约和续租操作，以重置处于混乱状态或遇到其他 DHCP 或连接问题的客户端。

## DHCP Message Relaying and BOOTP Relay Agents / DHCP 消息中继与 BOOTP 中继代理

DHCP is the third-generation host configuration protocol for TCP/IP. We’ve already discussed extensively how it was based directly on BOOTP, which was, in turn, an enhancement of the earlier Reverse Address Resolution Protocol (RARP). Even though each new protocol has made significant improvements over its predecessor, each iteration has retained certain limitations that are actually common to all host configuration protocols.

> DHCP 是 TCP/IP 的第三代主机配置协议。我们已经广泛讨论过它如何直接基于 BOOTP，而 BOOTP 又是对早期反向地址解析协议（RARP）的增强。尽管每一代新协议都在前代基础上做出了重大改进，但每次迭代都保留了某些实际上是所有主机配置协议共有的局限性。

One of the most important limitations with host configuration protocols is the reliance on broadcasts for communication. Whenever we are dealing with a situation where a client needs to communicate but doesn’t know its IP address and doesn’t know the address of a server that will provide it, the client needs to use broadcast addressing. However, for performance reasons, broadcasts are normally propagated only on the local network. This means that the client and server would always need to be on the same physical network for host configuration to occur. Of course, we don’t want this to be the case. It would require that a large internetwork have a different server on every network, greatly reducing the benefits of centralized configuration information and creating numerous administrative hassles.

> 主机配置协议最重要的局限性之一是依赖广播进行通信。每当遇到客户端需要通信但既不知道自己的 IP 地址、也不知道提供地址的服务器地址的情况时，客户端就必须使用广播寻址。然而，出于性能考虑，广播通常只在本地网络内传播。这意味着客户端和服务器必须始终位于同一个物理网络上才能完成主机配置。当然，我们不希望如此——那将要求大型互联网络在每个网络上都部署不同的服务器，大大削弱集中管理配置信息的优势，并带来大量管理麻烦。

RARP didn’t have any solution to this problem, which is one reason why it was so limited in usefulness. BOOTP’s solution is to allow a client and server to be on different networks through the use of BOOTP relay agents.

> RARP 对此没有任何解决方案，这也是其实用性如此受限的原因之一。BOOTP 的解决方案是通过使用 BOOTP 中继代理（BOOTP relay agents），允许客户端和服务器位于不同的网络上。

### BOOTP Relay Agents for DHCP / 用于 DHCP 的 BOOTP 中继代理

A relay agent is a device that is not a BOOTP server, but which runs a special software module that allows it to act in the place of a server. A relay agent can be placed on networks where there are BOOTP clients but no BOOTP servers. The relay agent intercepts requests from clients and relays them to the server. The server then responds back to the agent, which forwards the response to the client. A full rationale and description of operation of BOOTP relay agents can be found in Chapter 60.

> 中继代理是一种并非 BOOTP 服务器的设备，但它运行着一个特殊的软件模块，使其能够代替服务器行事。中继代理可以部署在存在 BOOTP 客户端但没有 BOOTP 服务器的网络中。它拦截来自客户端的请求并将其转发给服务器。然后服务器向代理发回响应，代理再将响应转发给客户端。关于 BOOTP 中继代理的完整原理及工作说明，可参见第 60 章。

The designers of DHCP were satisfied with the basic concepts and operation behind BOOTP relay agents, which had already been in use for many years. For this reason, they made the specific decision to continue using BOOTP relay agent functionality in DHCP. In fact, this is one of the reasons why the decision was made to retain the BOOTP message format in DHCP, and also the basic two-message request/reply communication protocol. This allows BOOTP relay agents to handle DHCP messages as if they were BOOTP messages. This is also why the mention of BOOTP in the title of this topic is not a typo—DHCP uses BOOTP relay agents. Even the DHCP standard says that a “BOOTP relay agent is an Internet host or router that passes DHCP messages between DHCP clients and DHCP servers.”

> DHCP 的设计者对 BOOTP 中继代理背后的基本概念和运行机制感到满意，这些机制当时已经使用了很多年。因此，他们明确决定在 DHCP 中继续使用 BOOTP 中继代理功能。事实上，这也是当初决定在 DHCP 中保留 BOOTP 消息格式以及基本双消息请求/应答通信协议的原因之一。这使得 BOOTP 中继代理能够像处理 BOOTP 消息一样处理 DHCP 消息。这也是为什么本节标题中出现 BOOTP 并非笔误——DHCP 确实使用 BOOTP 中继代理。甚至 DHCP 标准也指出：“BOOTP 中继代理是在 DHCP 客户端和 DHCP 服务器之间传递 DHCP 消息的互联网主机或路由器。”

In practice, the agents are indeed sometimes called DHCP relay agents. You may also see the terms BOOTP/DHCP relay agent and DHCP/BOOTP relay agent.

> 在实践中，这些代理确实有时被称为 DHCP 中继代理。你可能还会看到 BOOTP/DHCP 中继代理和 DHCP/BOOTP 中继代理等术语。

### DHCP Relaying Process / DHCP 中继过程

Since DHCP was designed specifically to support BOOTP relay agents, the agents behave in DHCP much as they do in BOOTP. Although DHCP has much more complex message exchanges, they are all still designed around the notion of a client request and server response. There are just more requests and responses. The BOOTP agent looks for broadcasts sent by the client and then forwards them to the server (as described in the BOOTP relay agent behavior discussion in Chapter 60), and then returns replies from the server. The additional information in the DHCP protocol is implemented using additions to the BOOTP message format in the form of DHCP options, which the relay agent doesn’t look at. It just treats them as it does BOOTP requests and replies.

> 由于 DHCP 专门设计为支持 BOOTP 中继代理，这些代理在 DHCP 中的行为与在 BOOTP 中非常相似。尽管 DHCP 的消息交换要复杂得多，但它们仍然都是围绕“客户端请求—服务器响应”这一概念设计的，只是请求和响应的数量更多而已。BOOTP 代理监听客户端发送的广播，然后将其转发给服务器（如第 60 章关于 BOOTP 中继代理行为的讨论所述），随后返回来自服务器的应答。DHCP 协议中的附加信息是通过在 BOOTP 消息格式中添加 DHCP 选项来实现的，中继代理并不会查看这些选项，而只是将它们当作普通的 BOOTP 请求和应答来处理。

> **[Key Concept / 核心概念]** To permit DHCP clients and DHCP servers to reside on different physical networks, an intermediary device is required to facilitate message exchange between networks. DHCP uses the same mechanism for this as BOOTP: the deployment of BOOTP relay agents. The relay agent captures client requests, forwards them to the server, and then returns the server’s responses back to the client.
>
> 为了允许 DHCP 客户端和 DHCP 服务器位于不同的物理网络上，需要一个中间设备来促进网络间的消息交换。DHCP 对此使用与 BOOTP 相同的机制：部署 BOOTP 中继代理。中继代理捕获客户端请求，将其转发给服务器，然后再将服务器的响应返回给客户端。

In summary, when a relay agent is used, here’s what the various client requests and server replies in the DHCP operation section become:

> 综上所述，使用中继代理时，DHCP 运行过程涉及的各种客户端请求和服务器应答会变为如下流程：

- **Client Request** When a client broadcasts a request, the relay agent intercepts it on UDP port 67. It checks the Hops field and discards the request if the value is greater than 16; otherwise, it increments the field. The agent puts its own address into the GIAddr field unless another relay agent has already put its address in the field. It then forwards the client request to a DHCP server, either unicast or broadcast on another network.
  > **客户端请求**：当客户端广播请求时，中继代理会在 UDP 端口 67 上将其拦截。它检查 Hops（跳数）字段，如果值大于 16 则丢弃该请求；否则将该字段加 1。除非另一个中继代理已经将自己的地址填入 GIAddr 字段，否则该代理会将自己的地址放入 GIAddr 字段。然后，它以单播或广播方式将客户端请求转发到另一个网络上的 DHCP 服务器。

- **Server Reply** The server sees a nonzero value in the GIAddr field and sends the reply to the relay agent whose IP address is in that field. The relay agent then sends the reply back to the client, using either unicast or broadcast (as explained in the discussion of DHCP addressing in Chapter 61).
  > **服务器应答**：服务器看到 GIAddr 字段中的非零值，便将应答发送给该字段中 IP 地址对应的中继代理。然后，中继代理使用单播或广播方式将应答发回给客户端（如第 61 章关于 DHCP 寻址的讨论所述）。

One difference between BOOTP and DHCP is that certain communications from the client to the server are unicast. The most noticeable instance of this is when a client tries to renew its lease with a specific DHCP server. Since it sends this request unicast, it can go to a DHCP server on a different network using conventional IP routing, and the relay agent does not need to be involved.

> BOOTP 与 DHCP 之间的一个区别在于，DHCP 中客户端到服务器的某些通信采用单播方式。最明显的例子是客户端尝试向特定的 DHCP 服务器续租时。由于该请求通过单播发送，因此可以利用常规 IP 路由直接送达不同网络上的 DHCP 服务器，而无需中继代理介入。

## DHCP Autoconfiguration/Automatic Private IP Addressing (APIPA) / DHCP 自动配置/自动专用 IP 寻址 (APIPA)

The IP address of a TCP/IP host is, in many ways, its identity. Every TCP/IP network requires that all hosts have unique addresses to facilitate communication. When a network is manually configured with a distinct IP address for each host, the hosts permanently know who they are. When hosts are made DHCP clients, they no longer have a permanent identity; they rely on a DHCP server to tell them who they are.

> 在许多方面，TCP/IP 主机的 IP 地址就是它的身份标识。每个 TCP/IP 网络都要求所有主机拥有唯一地址以便通信。当网络为每台主机手动配置不同的 IP 地址时，主机永久性地知道自己是谁。而当主机成为 DHCP 客户端后，它们不再拥有永久身份，而是依赖 DHCP 服务器来告知自己是谁。

This dependency is not a problem as long as DHCP is functioning normally and a host can get a lease, and, in fact, has many benefits that we have explored. Unfortunately, a number of circumstances can arise that result in a client failing to get a lease. The client may not be able to obtain a lease, reacquire one after reboot, or renew an existing lease. There are several possible reasons why this might happen:

> 只要 DHCP 正常运行且主机能够获得租约，这种依赖关系就不是问题，而且正如我们探讨过的，它实际上带来了许多好处。不幸的是，在多种情况下客户端可能无法获得租约——它可能无法初始获取租约、无法在重启后重新获取租约，或者无法续租现有租约。出现这种情况可能有以下几种原因：

- The DHCP server may have experienced a failure or may be taken down for maintenance.
  > DHCP 服务器可能发生了故障，或者因维护而停机。

- The relay agent on the client’s local network may have failed.
  > 客户端本地网络上的中继代理可能发生了故障。

- Another hardware malfunction or power failure may make communication impossible.
  > 其他硬件故障或断电可能导致无法通信。

- The network may have run out of allocatable addresses.
  > 网络可能已经耗尽了可分配的地址。

Without a lease, the host has no IP address, and without an address, the host is effectively dead in the water. The base DHCP specification doesn’t really specify any recourse for the host in the event that it cannot successfully obtain a lease. It is left up to the implementor to decide what to do, and when DHCP was first created, many host implementations would simply display an error message and leave the host unusable until an administrator or user took action.

> 没有租约，主机就没有 IP 地址；而没有地址，主机就实际上陷入瘫痪。基本的 DHCP 规范并没有规定主机在无法成功获取租约时应采取什么补救措施，而是将其留给实现者自行决定。在 DHCP 刚推出时，许多主机实现只是简单地显示一条错误消息，让主机保持不可用状态，直到管理员或用户采取行动。

Clearly, this is far from an ideal situation. It would be better if we could just have a DHCP client that is unable to reach a server automatically configure itself. In fact, the Internet Engineering Task Force (IETF) reserved a special IP address block for this purpose (see Chapter 17). This block, 169.254.0.1 through 169.254.255.254 (or 169.254.0.0/16 in classless notation) is reserved for autoconfiguration, as mentioned in RFC 3330, “Hosts obtain these addresses by auto-configuration, such as when a DHCP server may not be found.”

> 显然，这种情况远非理想。如果能让无法联系到服务器的 DHCP 客户端自动完成配置，那就好多了。事实上，互联网工程任务组（IETF）专门为此预留了一个特殊 IP 地址块（参见第 17 章）。该地址块为 169.254.0.1 至 169.254.255.254（用无类别表示法记作 169.254.0.0/16），专用于自动配置。正如 RFC 3330 所述：“主机通过自动配置获取这些地址，例如在找不到 DHCP 服务器时。”

Strangely, however, no TCP/IP standard was defined to specify how such autoconfiguration works. To fill the void, Microsoft created an implementation that it calls Automatic Private IP Addressing (APIPA). Due to Microsoft's market power, APIPA has been deployed on millions of machines, and has thus become a de facto standard in the industry. Many years later, the IETF did define a formal standard for this functionality, in RFC 3927, “Dynamic Configuration of IPv4 Link-Local Addresses.”

> 然而奇怪的是，当时并没有制定 TCP/IP 标准来规定这种自动配置如何工作。为了填补这一空白，微软创建了一种称为“自动专用 IP 寻址”（APIPA）的实现。凭借微软的市场影响力，APIPA 已被部署在数百万台机器上，从而成为事实上的行业标准。多年以后，IETF 才在 RFC 3927《IPv4 链路本地地址的动态配置》中为该功能定义了正式标准。

### APIPA Operation / APIPA 的工作原理

APIPA is really so simple that it’s surprising it took so long for someone to come up with the idea. It takes over at the point where any DHCP lease process fails. Instead of just halting with an error message, APIPA randomly chooses an address within the aforementioned private addressing block. It then performs a test very similar to the one in step 13 in the DHCP allocation process (see Chapter 62): It uses ARP to generate a request on the local network to see if any other client responds using the address it has chosen. If there is a reply, APIPA tries another random address and repeats the test. When the APIPA software finds an address that is not in use, it is given to the client as a default address. The client will then use default values for other configuration parameters that it would normally receive from the DHCP server. This process is illustrated in Figure 64-1.

> APIPA 实际上非常简单，令人惊讶的是竟然过了这么久才有人想到这个主意。它会在任何 DHCP 租约过程失败时接管工作。APIPA 不会只是报错停机，而是在前述专用地址块中随机选择一个地址。随后，它执行一个与 DHCP 分配过程第 13 步（参见第 62 章）非常相似的测试：使用 ARP 在本地网络上发送请求，查看是否有其他客户端使用该地址作出响应。如果收到回复，APIPA 会尝试另一个随机地址并重复测试。当 APIPA 软件找到一个未被使用的地址时，就将其作为默认地址分配给客户端。客户端随后会为通常从 DHCP 服务器接收的其他配置参数使用默认值。图 64-1 展示了这一过程。

A client using an autoconfigured address will continue to try to contact a DHCP server periodically. By default, this check is performed every five minutes. If and when it finds one, it will obtain a lease and replace the autoconfigured address with the proper leased address.

> 使用自动配置地址的客户端会继续定期尝试联系 DHCP 服务器。默认情况下，此检查每 5 分钟执行一次。一旦找到 DHCP 服务器，客户端就会获取租约，并用正式的租约地址替换自动配置的地址。

APIPA is ideally suited to small networks, where all devices are on a single physical link. Conceivably, with 20 APIPA-enabled DHCP clients on a network with a single DHCP server, you could take the server down for maintenance and still have all the clients work properly, using 169.254.x.x addresses.

> APIPA 非常适合小型网络，即所有设备都位于同一物理链路上的环境。可以想象，在一个只有一台 DHCP 服务器且有 20 个启用了 APIPA 的 DHCP 客户端的网络中，你可以将服务器停机维护，而所有客户端仍然能使用 169.254.x.x 地址正常工作。

Bear in mind, however, that APIPA is not a proper replacement for full DHCP.

> 不过请记住，APIPA 并不是完整 DHCP 的正式替代方案。

![Figure 64-1: DHCP Automatic Private IP Addressing (APIPA) / 图 64-1：DHCP 自动专用 IP 寻址 (APIPA)](images/fig_64_1.png)

Figure 64-1: DHCP Automatic Private IP Addressing (APIPA) In this example, Client 1 is trying to get an IP address from its DHCP server, but the server is out of addresses, so it does not respond to the client’s requests. The client is configured to use APIPA, so it randomly selects an address from the APIPA address block. It sends an ARP request on the local network to see if any other device is using that address. Usually, there will be no conflict, but here Client 2 is using the address, so it responds. Client 1 chooses a different address, and this time gets no reply. It begins using that address, while continuing to check regularly for a DHCP server to come online.

> 图 64-1：DHCP 自动专用 IP 寻址 (APIPA)。在此示例中，Client 1 正尝试从其 DHCP 服务器获取 IP 地址，但服务器地址已耗尽，因此没有响应客户端的请求。该客户端已配置为使用 APIPA，因此它从 APIPA 地址块中随机选择一个地址，并在本地网络上发送 ARP 请求，查看是否有其他设备正在使用该地址。通常不会发生冲突，但在此例中 Client 2 正在使用该地址，因此作出响应。Client 1 选择了另一个地址，这一次没有收到回复。于是它开始使用该地址，同时继续定期检查是否有 DHCP 服务器上线。

### APIPA Limitations / APIPA 的局限性

The 169.254.0.0/16 block is a private IP range and comes with all the limitations of private IP addresses, including inability to use these addresses on the Internet. Also, APIPA cannot provide the other configuration parameters that a client may need to get from a DHCP server. Finally, APIPA will not work properly in conjunction with proxy ARP, because the proxy will respond for any of the private addresses, so they will all appear to be used.

> 169.254.0.0/16 地址块属于专用 IP 地址范围，因此带有专用 IP 地址的所有局限性，包括无法在互联网上使用这些地址。此外，APIPA 无法提供客户端可能需要从 DHCP 服务器获取的其他配置参数。最后，APIPA 与代理 ARP（proxy ARP）无法协同正常工作，因为代理会为任何专用地址作出响应，导致所有地址看起来都处于被使用状态。

Since it uses ARP to check for address conflicts, APIPA is not well suited for large internetworks. To use it on an internetwork with multiple subnets would require software that allows each subnet to use a different portion of the full 169.254.0.0/16 blocks, to avoid conflicts.

> 由于 APIPA 使用 ARP 来检查地址冲突，它并不适合大型互联网络。若要在包含多个子网的互联网络中使用它，则需要软件支持，使每个子网使用完整 169.254.0.0/16 地址块中的不同部分，以避免冲突。

In practice, APIPA is a solution for small networks. Large internetworks deal with the problem of not being able to contact a DHCP server by taking steps to ensure that a client can always contact a DHCP server.

> 在实践中，APIPA 是面向小型网络的解决方案。大型互联网络则是通过采取措施确保客户端始终能够联系到 DHCP 服务器，来解决无法联系服务器的问题。

> **[Key Concept / 核心概念]** An optional DHCP feature called Automatic Private IP Addressing (APIPA) was developed to allow clients to still be able to communicate in the event that they are unable to obtain an IP address from a DHCP server. When enabled, the client chooses a random address from a special reserved block of private IP addresses and checks to make sure the address is not already in use by another device. It continues to check for a DHCP server periodically until it is able to find one.
>
> 人们开发了一种称为自动专用 IP 寻址（APIPA）的可选 DHCP 特性，使客户端在无法从 DHCP 服务器获取 IP 地址时仍能进行通信。启用该特性后，客户端会从一个专门预留的专用 IP 地址块中随机选择一个地址，并检查该地址是否未被其他设备使用。它还会继续定期检查 DHCP 服务器，直到找到为止。

## DHCP Server Conflict Detection / DHCP 服务器冲突检测

One of the primary decisions any TCP/IP administrator using DHCP must make is how many DHCP servers to deploy. A single server has the advantage of simplicity, but provides no redundancy in the event of failure. It also means that whenever the DHCP server is down, clients can’t get addresses. For these reasons, most larger networks use two or more servers.

> 任何使用 DHCP 的 TCP/IP 管理员必须做出的主要决策之一是部署多少台 DHCP 服务器。单台服务器具有简单易管的优点，但在发生故障时不具备冗余能力。这也意味着只要该 DHCP 服务器宕机，客户端就无法获取地址。出于这些原因，大多数较大的网络都会使用两台或更多台服务器。

When you have two servers or more—let’s say two for sake of this discussion—you then have another decision to make: How do you divide the address pool between the servers? As I explored in detail in the discussion of DHCP address pools in Chapter 61, there are two options: give the servers overlapping addresses or making them non-overlapping. Unfortunately, in classic DHCP, neither is really a great solution. Overlapping ranges mean both servers might try to assign the same address, since DHCP includes no provision for communication between servers. Non-overlapping ranges avoid this problem, but make only some of the addresses available to each server.

> 当拥有两台或更多服务器时（为方便讨论，假设有两台），你还需要做另一个决定：如何在服务器之间划分地址池？正如我在第 61 章对 DHCP 地址池的讨论中详细探讨的那样，有两种选择：为服务器分配重叠的地址范围，或使其互不重叠。遗憾的是，在经典 DHCP 中，这两种方案都不算完美。重叠范围意味着两台服务器可能会尝试分配同一个地址，因为 DHCP 没有规定服务器之间的通信机制。非重叠范围避免了这个问题，但每台服务器只能使用部分地址。

It’s strange that the DHCP standard didn’t provide better support for cross-server coordination, even though there clearly was a need for it. However, certain DHCP implementations include an optional feature to allow two servers to have overlapping scopes without address clashes occurring. This is a feature commonly found on Microsoft DHCP servers and may also be present in other implementations. It is called DHCP server conflict detection.

> 奇怪的是，尽管明显存在需求，DHCP 标准却没有为跨服务器协调提供更好的支持。不过，某些 DHCP 实现包含一项可选特性，允许两台服务器拥有重叠的作用域而不会发生地址冲突。这一特性常见于微软 DHCP 服务器，也可能存在于其他实现中，称为 DHCP 服务器冲突检测（DHCP server conflict detection）。

The idea behind conflict detection is very simple. Suppose a DHCP server receives a DHCPDISCOVER message from a client and decides to offer it a lease. Before sending the DHCPOFFER message, the server conducts a probe by sending ICMP Echo (ping) messages (see Chapter 33) out to the address it plans to offer. It then waits a short period of time to hear if it receives any ICMP Echo Reply messages back. If it does, it knows the IP address is in use and chooses a different one.

> 冲突检测背后的思路非常简单。假设一台 DHCP 服务器收到客户端发来的 DHCPDISCOVER 消息并决定向其提供租约。在发送 DHCPOFFER 消息之前，服务器会先进行探测：向计划提供的地址发送 ICMP Echo（ping）消息（参见第 33 章），然后等待一小段时间，查看是否收到任何 ICMP Echo Reply 消息。如果收到回复，服务器就知道该 IP 地址正在使用中，于是另选一个地址。

If all DHCP servers are configured to do this before offering an address, then it is possible to give all of them the same, overlapping addresses for assignment. They won’t have any way of coordinating with each other, but as long as they ask first by doing an ICMP check, there won’t be any problems. This provides an administrator with the advantages of overlapping address ranges—simplicity and access to all addresses by all servers—without risk of address conflicts. The only small drawback is a little extra network traffic to perform the check, and possibly a few milliseconds of server CPU time if a new address needs to be chosen.

> 如果所有 DHCP 服务器都配置为在提供地址前执行此检查，就可以为它们全部配置相同的重叠地址池用于分配。尽管服务器之间无法相互协调，但只要它们在分配前先通过 ICMP 检查确认一遍，就不会出现问题。这使管理员既能享受重叠地址范围的优势——配置简单且所有服务器均可使用全部地址——又不必担心地址冲突风险。唯一的小缺点是执行检查会产生少量额外的网络流量，并且如果需要重新选择地址，可能会多消耗几毫秒的服务器 CPU 时间。

If you were paying attention when you read about the DHCP allocation process in Chapter 62, you may have noticed that what I am describing here sounds familiar. In fact, it’s true that this feature isn’t anything new. The use of ICMP to check an address before offering it is actually mentioned in RFC 2131 as part of the standard DHCP allocation process, and you can find it mentioned as step 5 in the allocation process description.

> 如果你在第 62 章阅读 DHCP 分配过程时足够仔细，可能会注意到这里描述的内容听起来很熟悉。事实上，这一特性确实并非新鲜事物。在提供地址前使用 ICMP 进行检查，实际上在 RFC 2131 中就已作为标准 DHCP 分配过程的一部分被提及，你可以在分配过程说明的第 5 步中找到它。

So why was conflict detection required to be an extra feature? The reason is that the use of ICMP wasn’t mandatory because the standard says servers should do it, not that they must do it. This choice was made to provide flexibility in implementing DHCP, but that flexibility comes at a cost. So, if you want to use this feature, you need to look for support for it in your server software.

> 那么，为什么冲突检测需要作为一项额外特性来实现呢？原因是使用 ICMP 并非强制要求——标准中说的是服务器“应当”（should）这样做，而不是“必须”（must）这样做。这一选择是为了在实现 DHCP 时提供灵活性，但这种灵活性是有代价的。因此，如果你想使用该特性，就需要检查你的服务器软件是否支持它。

> **[Key Concept / 核心概念]** Some DHCP implementations include a feature called server conflict detection. When this feature is activated, it causes each server to always check to make sure an address is not in use before granting it to a client. When conflict detection is used by all DHCP servers on a network, the servers can be given overlapping scopes, so each can assign any of the organization’s IP addresses, while at the same time not needing to be concerned about two clients being assigned the same address by different servers.
>
> 某些 DHCP 实现包含称为“服务器冲突检测”的特性。激活该特性后，每台服务器在将地址授予客户端之前，都会始终检查以确保该地址未被使用。当网络上的所有 DHCP 服务器都启用冲突检测时，就可以为它们配置重叠的作用域，使每台服务器都能分配组织内的任何 IP 地址，同时不必担心两台客户端被不同的服务器分配到相同的地址。

## DHCP and BOOTP Interoperability / DHCP 与 BOOTP 的互操作性

I’ve talked extensively about how DHCP was designed based on BOOTP and how they use the same basic communication method and message format. This was done for several reasons, one of the most important of which was ensuring interoperability of the two protocols. Given this, you might expect that we could simply say that BOOTP and DHCP are compatible with each other, and that’s that.

> 我已经多次讨论过 DHCP 是如何基于 BOOTP 设计的，以及它们如何使用相同的基本通信方式和消息格式。这样做的原因有好几个，其中最重要的一个就是确保两种协议的互操作性。鉴于此，你可能会以为我们大可以直接说 BOOTP 和 DHCP 彼此兼容，仅此而已。

It is true that DHCP was intended to be compatible with BOOTP. RFC 2131 lists the following as one of DHCP’s design goals: “DHCP must provide service to existing BOOTP clients.” This seems pretty clear. The reuse of the BOOTP message format is one of the keys to DHCP and BOOTP compatibility. DHCP functionality is implemented not through new fields, but rather through DHCP-specific options, such as the DHCP Message Type option that specifies the all-important type of DHCP messages. DHCP devices can look for this extra information, while BOOTP devices can ignore it.

> DHCP 确实旨在与 BOOTP 兼容。RFC 2131 将以下内容列为 DHCP 的设计目标之一：“DHCP 必须为现有的 BOOTP 客户端提供服务。”这一点似乎非常明确。重用 BOOTP 消息格式是实现 DHCP 与 BOOTP 兼容的关键之一。DHCP 功能不是通过新增字段实现的，而是通过 DHCP 专属选项（例如用于指定至关重要的 DHCP 消息类型的“DHCP 消息类型”选项）来实现的。DHCP 设备可以识别这些附加信息，而 BOOTP 设备则可以忽略它们。

However, while DHCP and BOOTP are similar, they are not the same, and so there are some interoperability concerns that crop up when they are used together. The DHCP message format is structurally the same as the BOOTP format, but the interpretation of certain fields is slightly different. BOOTP clients don’t understand DHCP, so when BOOTP and DHCP are used together, the DHCP client or server must sometimes behave slightly differently to compensate. Further complicating matters are the facts that not all implementations of DHCP and BOOTP are necessarily exactly the same and that certain specifications in the DHCP standard are not mandatory.

> 然而，尽管 DHCP 和 BOOTP 很相似，但它们并不完全相同，因此当两者一起使用时会出现一些互操作性问题。DHCP 消息格式在结构上与 BOOTP 格式相同，但某些字段的解释略有不同。BOOTP 客户端不理解 DHCP，因此当 BOOTP 和 DHCP 混合使用时，DHCP 客户端或服务器有时必须略微改变行为以进行兼容补偿。使情况更加复杂的是，并非所有 DHCP 和 BOOTP 实现都完全一致，而且 DHCP 标准中的某些规范并非强制性的。

For these reasons, we cannot just assume that DHCP and BOOTP will work together. To address some of these issues, the IETF published RFC 1534, “Interoperation Between DHCP and BOOTP,” at the same time that DHCP was originally created. This document looks at how the protocols work together, focusing on the two distinct client/server interoperating combinations: a BOOTP client connecting to a DHCP server, and a DHCP client connecting to a BOOTP server. Let’s consider each case.

> 基于这些原因，我们不能简单地假定 DHCP 和 BOOTP 能够顺畅协同工作。为了解决其中一些问题，IETF 在最初创建 DHCP 的同时发布了 RFC 1534《DHCP 与 BOOTP 之间的互操作》。该文档探讨了这两种协议如何协同工作，重点关注两种不同的客户端/服务器互操作组合：BOOTP 客户端连接到 DHCP 服务器，以及 DHCP 客户端连接到 BOOTP 服务器。下面我们逐一讨论。

### BOOTP Clients Connecting to a DHCP Server / 连接到 DHCP 服务器的 BOOTP 客户端

As indicated by the preceding quote from RFC 2131, DHCP was specifically intended to allow a DHCP server to handle requests from BOOTP clients. The protocol itself is set up to enable this, but it does require that the DHCP server be given certain intelligence to know how to deal with BOOTP clients.

> 正如前面引用的 RFC 2131 内容所示，DHCP 专门设计为允许 DHCP 服务器处理来自 BOOTP 客户端的请求。协议本身已为此做好了准备，但这确实要求 DHCP 服务器具备一定的智能，以了解如何处理 BOOTP 客户端。

One of the most important issues is that BOOTP clients will follow the BOOTP configuration process and not the DHCP leasing processes. The DHCP server must use BOOTP messages with the BOOTP meanings for fields when dealing with BOOTP clients. A server determines that a client is using BOOTP instead of DHCP by looking for the presence of the DHCP Message Type option, which must be present in all DHCP messages but is not used for BOOTP.

> 最重要的问题之一是，BOOTP 客户端遵循的是 BOOTP 配置过程，而不是 DHCP 租约过程。在处理 BOOTP 客户端时，DHCP 服务器必须使用按 BOOTP 语义解释字段的 BOOTP 消息。服务器通过检查是否存在“DHCP 消息类型”（DHCP Message Type）选项来判断客户端使用的是 BOOTP 还是 DHCP——所有 DHCP 消息中都必须包含该选项，而 BOOTP 不使用该选项。

If a DHCP server detects that it is dealing with a BOOTP client, it can respond with configuration information for the client. The server can use either manual or automatic allocation for the client. Automatic allocation means the server chooses an address from its pool of unused addresses, but assigns it permanently. BOOTP clients are not capable of dynamic allocation, since BOOTP is static in nature.

> 如果 DHCP 服务器检测到正在处理的是 BOOTP 客户端，就可以向该客户端返回配置信息。服务器可以对客户端采用手动分配或自动分配。自动分配意味着服务器从未使用的地址池中选择一个地址，但将其永久分配给客户端。由于 BOOTP 本质上是静态的，BOOTP 客户端不支持动态分配。

A DHCP server may include BOOTP vendor information fields in its response to a BOOTP client, including ones defined since BOOTP was created. However, it obviously must not send any DHCP-specific options.

> DHCP 服务器在对 BOOTP 客户端的响应中可以包含 BOOTP 厂商信息字段（包括自 BOOTP 创建以来定义的字段）。不过，它显然绝不能发送任何 DHCP 专属选项。

### DHCP Clients Connecting to a BOOTP Server / 连接到 BOOTP 服务器的 DHCP 客户端

A DHCP client can obtain configuration information from a BOOTP server, because the server will respond to the client’s initial DHCPDISCOVER message as if it were a BOOTP BOOTREQUEST message. The DHCP client can tell that a BOOTP reply has been received because there will be no DHCP Message Type option.

> DHCP 客户端可以从 BOOTP 服务器获取配置信息，因为服务器会把客户端初始的 DHCPDISCOVER 消息当作 BOOTP 的 BOOTREQUEST 消息来响应。DHCP 客户端可以通过检查其中是否缺少“DHCP 消息类型”选项，来判断自己收到的是 BOOTP 应答。

A response from a BOOTP server should be treated as an infinite lease, since again, that’s all that BOOTP supports. Note that if a DHCP client receives a response from both a BOOTP server and a DHCP server, it should use the DHCP response and not the BOOTP response (even if this means it gets a shorter lease).

> 来自 BOOTP 服务器的响应应被视为无限期租约，因为如前所述，BOOTP 只支持这种分配方式。请注意，如果 DHCP 客户端同时收到来自 BOOTP 服务器和 DHCP 服务器的响应，它应当使用 DHCP 响应而不是 BOOTP 响应（即使这意味着得到的租约更短）。

## DHCP Security Issues / DHCP 安全问题

DHCP was designed in the early 1990s, when the number of organizations on the Internet was relatively small. Furthermore, it was based on BOOTP, which was created in the 1980s, when the Internet as we know it today barely even existed. In those days, Internet security wasn’t a big issue, because it was mostly a small group of research and educational organizations using TCP/IP on the Internet. As a result, DHCP, like many protocols of that era, doesn’t do much to address security concerns.

> DHCP 设计于 20 世纪 90 年代初，当时接入互联网的组织数量还相对较少。而且，它基于创建于 80 年代的 BOOTP，那时我们今天所熟知的互联网几乎还不存在。在那个年代，互联网安全并不是什么大问题，因为当时主要是一小批科研和教育机构在互联网上使用 TCP/IP。因此，与那个时代的许多协议一样，DHCP 在解决安全问题方面并没有做太多工作。

Actually, this is a bit understated. Not only does DHCP run over the Internet Protocol (IP) and the User Datagram Protocol (UDP), which are inherently insecure, but the DHCP protocol itself has no security provisions whatsoever. This is a fairly serious issue in modern networks, because of the sheer power of DHCP, which deals with critical configuration information.

> 实际上，这么说还有点保守了。不仅 DHCP 运行在本身就不安全的互联网协议（IP）和用户数据报协议（UDP）之上，而且 DHCP 协议自身根本没有任何安全机制。在现代网络中，这是一个相当严重的问题，因为 DHCP 处理的是关键配置信息，具有极大的权限和影响力。

### DHCP Security Concerns / DHCP 安全隐患

There are two different classes of potential security problems related to DHCP:

> 与 DHCP 相关的潜在安全问题分为两大类：

- **Unauthorized DHCP Servers** If a malicious person plants a rogue DHCP server, it is possible that this device could respond to client requests and supply them with spurious configuration information. This could be used to make clients unusable on the network, or worse, set them up for further abuse later on. For example, a hacker could exploit a bogus DHCP server to direct a DHCP client to use a router under the hacker’s control, rather than the one the client is supposed to use.
  > **未经授权的 DHCP 服务器**：如果恶意人员架设了一台流氓 DHCP 服务器，该设备就有可能响应客户端请求并向其提供虚假的配置信息。这可能使客户端无法在网络上正常使用，更糟糕的是，还可能为后续攻击埋下伏笔。例如，黑客可以利用伪造的 DHCP 服务器，诱使 DHCP 客户端使用由黑客控制的路由器，而不是它本应使用的路由器。

- **Unauthorized DHCP Clients** A client could be set up that masquerades as a legitimate DHCP client and thereby obtain configuration information intended for that client. This information could then be used to compromise the network later on. Alternatively, a malicious person could use software to generate a lot of bogus DHCP client requests to use up all the IP addresses in a DHCP server’s pool. More simply, this could be used by a thief to steal an IP address from an organization for his own use.
  > **未经授权的 DHCP 客户端**：攻击者可以配置一台客户端伪装成合法的 DHCP 客户端，从而获取原本发给该合法客户端的配置信息。这些信息随后可能被用于攻陷网络。或者，恶意人员可以使用软件生成大量伪造的 DHCP 客户端请求，以耗尽 DHCP 服务器地址池中的所有 IP 地址。更简单地说，这也可能被用来从某个组织窃取一个 IP 地址供自己使用。

These are obviously serious concerns. The normal recommended solutions to these risks generally involve providing security at lower layers. For example, one of the most important techniques for preventing unauthorized servers and clients is careful control over physical access to the network: layer 1 security. Security techniques implemented at layer 2 may also be of use—for example, in the case of wireless LANs. Since DHCP runs over UDP and IP, one could use IPSec at layer 3 to provide authentication.

> 这些显然都是严重的安全隐患。针对这些风险，通常推荐的解决方案是在较低协议层提供安全保护。例如，防止未经授权的服务器和客户端最重要的技术之一是严格控制对网络的物理访问，即第 1 层（物理层）安全。在第 2 层（数据链路层）实施的安全技术也可能派上用场——例如在无线局域网（WLAN）中。由于 DHCP 运行在 UDP 和 IP 之上，还可以在第 3 层（网络层）使用 IPSec 来提供身份验证。

### DHCP Authentication / DHCP 身份验证

To try to address some of the more specific security concerns within DHCP itself, in June 2001, the IETF published RFC 3118, “Authentication for DHCP Messages.” This standard describes an enhancement that replaces the normal DHCP messages with authenticated ones. Clients and servers check the authentication information and reject messages that come from invalid sources. The technology involves the use of a new DHCP option type, the Authentication option, and operating changes to several of the leasing processes to use this option.

> 为了尝试解决 DHCP 协议自身内部的一些特定安全问题，IETF 于 2001 年 6 月发布了 RFC 3118《DHCP 消息的身份验证》。该标准描述了一种增强机制，用经过身份验证的消息替代普通的 DHCP 消息。客户端和服务器会检查身份验证信息，并拒绝来自无效来源的消息。该技术涉及使用一种新的 DHCP 选项类型——“身份验证”（Authentication）选项，并对多个租约流程的运行方式进行修改以配合使用该选项。

Unfortunately, 2001 was pretty late in the DHCP game, and there are millions of DHCP clients and servers around that don’t support this new standard. Both the client and server must be programmed to use authentication for this method to have value. A DHCP server that supports authentication could use it for clients that support the feature and skip it for those that do not. However, the fact that this option is not universal means that it is not widely deployed, and most networks must rely on more conventional security measures.

> 不幸的是，2001 年在 DHCP 的发展历程中已经相当晚了，全球有数以百万计的 DHCP 客户端和服务器不支持这一新标准。客户端和服务器双方都必须经过编程以使用身份验证，该方法才有意义。支持身份验证的 DHCP 服务器可以对支持该特性的客户端使用它，而对不支持的客户端跳过它。然而，由于该选项并未普及，它没有得到广泛部署，大多数网络仍须依赖更传统的安全措施。

## DHCP for IP Version 6 (DHCPv6) / 适用于 IP 第 6 版的 DHCP (DHCPv6)

DHCP is currently the standard host configuration protocol for the TCP/IP protocol suite. TCP/IP is built on version 4 of IP (IPv4). However, development work has been under way since the early 1990s on a successor to IPv4: version 6 of the Internet Protocol (IPv6; see Part II-4 for more information). This new IP standard will be the future of TCP/IP.

> DHCP 目前是 TCP/IP 协议族的标准主机配置协议。TCP/IP 构建在 IP 第 4 版（IPv4）之上。然而，自 20 世纪 90 年代初以来，IPv4 的继任者——互联网协议第 6 版（IPv6；详见第 II-4 部分）的研发工作就一直在进行中。这一新的 IP 标准将代表 TCP/IP 的未来。

While most of the changes that IPv6 brings impact technologies at the lower layers of the TCP/IP architectural model, the significance of the modifications means that many other TCP/IP protocols are also affected. This is particularly true of protocols that work with addresses or configuration information, including DHCP. For this reason, a new version of DHCP is required for IPv6. Development has been under way for quite some time on DHCP for IPv6, also sometimes called DHCPv6. At the time of writing, DHCPv6 has not yet been formally published—it is still an Internet draft under discussion.

> 虽然 IPv6 带来的大多数变化影响的是 TCP/IP 体系结构模型的较低层技术，但其修改意义重大，意味着许多其他 TCP/IP 协议也会受到影响。对于处理地址或配置信息的协议（包括 DHCP）来说尤其如此。因此，IPv6 需要一个新版本的 DHCP。适用于 IPv6 的 DHCP（有时也称为 DHCPv6）的研发工作已经进行了相当长一段时间。在撰写本书时，DHCPv6 尚未正式发布——它仍然是一份正在讨论中的互联网草案（Internet draft）。

> **[Note / 注意]** In discussions purely oriented around IPv6, DHCPv6 is sometimes just called DHCP, and the original DHCP is called DHCPv4.
>
> 在纯粹围绕 IPv6 展开的讨论中，DHCPv6 有时直接被称为 DHCP，而原来的 DHCP 则被称为 DHCPv4。

### Two Methods for Autoconfiguration in IPv6 / IPv6 中的两种自动配置方法

One of the many enhancements introduced in IPv6 is an overall strategy for easier administration of IP devices, including host configuration. There are two basic methods defined for autoconfiguration of IPv6 hosts:

> IPv6 引入的众多增强功能之一是旨在简化 IP 设备管理（包括主机配置）的总体策略。IPv6 为主机自动配置定义了两种基本方法：

- **Stateless Autoconfiguration** A method defined to allow a host to configure itself without help from any other device.
  > **无状态自动配置（Stateless Autoconfiguration）**：一种允许主机在没有任何其他设备帮助的情况下自行完成配置的方法。

- **Stateful Autoconfiguration** A technique where configuration information is provided to a host by a server.
  > **有状态自动配置（Stateful Autoconfiguration）**：一种由服务器向主机提供配置信息的技术。

Which of these methods is used depends on the characteristics of the network. Stateless autoconfiguration is described in RFC 2462 and discussed in Chapter 24. Stateful autoconfiguration for IPv6 is provided by DHCPv6. As with regular DHCP, DHCPv6 may be used to obtain an IP address and other configuration parameters, or just to get configuration parameters when the client already has an IP address.

> 使用哪种方法取决于网络的特性。无状态自动配置在 RFC 2462 中有所描述，并在第 24 章中讨论。IPv6 的有状态自动配置则由 DHCPv6 提供。与常规 DHCP 一样，DHCPv6 既可用于获取 IP 地址及其他配置参数，也可在客户端已拥有 IP 地址时仅用于获取配置参数。

### DHCPv6 Operation Overview / DHCPv6 运行概述

The operation of DHCPv6 is similar to that of DHCPv4, but the protocol itself has been completely rewritten. It is not based on the older DHCP or on BOOTP, except in conceptual terms. It still uses UDP, but it uses new port numbers, a new message format, and restructured options. All of this means that the new protocol is not strictly compatible with DHCPv4 or BOOTP, though I believe work is under way on a method to allow DHCPv6 servers to work with IPv4 devices.

> DHCPv6 的运行方式与 DHCPv4 相似，但协议本身已经完全重写。除概念层面外，它不再基于旧版 DHCP 或 BOOTP。它仍然使用 UDP，但采用了新的端口号、新的消息格式以及重新设计的选项结构。这一切意味着新协议与 DHCPv4 或 BOOTP 并不严格兼容，不过我认为目前正在研究让 DHCPv6 服务器与 IPv4 设备协同工作的方法。

> **[Key Concept / 核心概念]** Since DHCP works with IP addresses and other configuration parameters, the change from IPv4 to IPv6 requires a new version of DHCP commonly called DHCPv6. This new DHCP represents a significant change from the original DHCP and is still under development. DHCPv6 is used for IPv6 stateful autoconfiguration. The alternative is stateless autoconfiguration, a feature of IPv6 that allows a client to determine its IP address without need for a server.
>
> 由于 DHCP 处理 IP 地址及其他配置参数，从 IPv4 向 IPv6 的转变需要一个新版本的 DHCP，通常称为 DHCPv6。这一新版 DHCP 相对原版 DHCP 做出了重大改变，目前仍在开发中。DHCPv6 用于 IPv6 的有状态自动配置；其替代方案是无状态自动配置，这是 IPv6 的一项特性，允许客户端无需服务器即可确定自己的 IP 地址。

DHCPv6 is also oriented around IPv6 methods of addressing, especially the use of link-local scoped multicast addresses (see Chapter 25). This allows efficient communication even before a client has been assigned an IP address. Once a client has an address and knows the identity of a server, it may communicate with the server directly using unicast addressing.

> DHCPv6 也围绕 IPv6 的寻址方式设计，特别是使用链路本地范围（link-local scoped）的组播地址（参见第 25 章）。这使得客户端在尚未分配到 IP 地址之前就能进行高效通信。一旦客户端获得了地址并知道了服务器的身份，就可以使用单播寻址直接与服务器通信。

### DHCPv6 Message Exchanges / DHCPv6 消息交换

There are two basic client/server message exchanges that are used in DHCPv6: the four-message exchange and the two-message exchange. The former is used when a client needs to obtain an IPv6 address and other parameters. This process is similar to the regular DHCP address allocation process. Highly simplified, it involves these steps:

> DHCPv6 中使用两种基本的客户端/服务器消息交换：四消息交换和两消息交换。前者在客户端需要获取 IPv6 地址及其他参数时使用，该过程类似于常规 DHCP 的地址分配过程。高度简化后，它包含以下步骤：

1. The client sends a multicast Solicit message to find a DHCPv6 server and ask for a lease.
   > 客户端发送组播的 Solicit（请求/征求）消息，以查找 DHCPv6 服务器并请求租约。

2. Any server that can fulfill the client’s request responds to it with an Advertise message.
   > 任何能够满足客户端请求的服务器都会向其回复 Advertise（通告）消息。

3. The client chooses one of the servers and sends a Request message to it, asking to confirm the offered address and other parameters.
   > 客户端选择其中一台服务器，并向其发送 Request（请求）消息，请求确认所提供的地址及其他参数。

4. The server responds with a Reply message to finalize the process.
   > 服务器回复 Reply（应答）消息以完成整个过程。

There is also a shorter variation of the four-message process above, where a client sends a Solicit message and indicates that a server should respond back immediately with a Reply message.

> 上述四消息过程还有一种更简短的变体：客户端发送 Solicit 消息，并指示服务器立即直接回复 Reply 消息。

If the client already has an IP address, either assigned manually or obtained in some other way, a simpler process can be undertaken, similar to how in regular DHCP the DHCPINFORM message is used:

> 如果客户端已经拥有 IP 地址（无论是手动分配还是通过其他方式获取的），则可以执行一个更简单的过程，类似于常规 DHCP 中使用 DHCPINFORM 消息的方式：

1. The client multicasts an Information-Request message.
   > 客户端组播发送 Information-Request（信息请求）消息。

2. A server with configuration information for the client sends back a Reply message.
   > 拥有该客户端配置信息的服务器发回 Reply（应答）消息。

3. As in regular DHCP, a DHCPv6 client renews its lease after a period of time by sending a Renew message. DHCPv6 also supports relay agent functionality, as in DHCPv4.
   > 与常规 DHCP 一样，DHCPv6 客户端会在一段时间后通过发送 Renew（续租）消息来续租其租约。与 DHCPv4 类似，DHCPv6 也支持中继代理功能。
