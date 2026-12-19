# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第二卷 第六部分：IP 辅助协议（ICMP 与 IPv6 邻居发现）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section II, Part II-6: IP Support Protocols — Chapters 31–36 (pp. 580–663)

## Table of Contents / 目录

- [Part II-6: IP Support Protocols / 第 II-6 部分：IP 辅助协议](#part-ii-6-ip-support-protocols-第-ii-6-部分ip-辅助协议)
- [Chapter 31: ICMP Concepts and General Operation / 第 31 章：ICMP 概念与常规操作](#chapter-31-icmp-concepts-and-general-operation-第-31-章icmp-概念与常规操作)
  - [ICMP Overview, History, Versions, and Standards / ICMP 概述、历史、版本与标准](#icmp-overview-history-versions-and-standards-icmp-概述历史版本与标准)
  - [ICMP General Operation / ICMP 常规操作](#icmp-general-operation-icmp-常规操作)
    - [The ICMP Message-Passing Service / ICMP 报文传递服务](#the-icmp-message-passing-service-icmp-报文传递服务)
    - [ICMP Error Reporting Limited to the Datagram Source / ICMP 差错报告仅限于数据报源端](#icmp-error-reporting-limited-to-the-datagram-source-icmp-差错报告仅限于数据报源端)
  - [ICMP Message Classes, Types, and Codes / ICMP 报文类别、类型与代码](#icmp-message-classes-types-and-codes-icmp-报文类别类型与代码)
    - [ICMP Message Classes / ICMP 报文类别](#icmp-message-classes-icmp-报文类别)
    - [ICMP Message Types / ICMP 报文类型](#icmp-message-types-icmp-报文类型)
    - [ICMP Message Codes / ICMP 报文代码](#icmp-message-codes-icmp-报文代码)
    - [ICMP Message Class and Type Summary / ICMP 报文类别与类型摘要](#icmp-message-class-and-type-summary-icmp-报文类别与类型摘要)
  - [ICMP Message Creation and Processing Conventions and Rules / ICMP 报文创建与处理约定及规则](#icmp-message-creation-and-processing-conventions-and-rules-icmp-报文创建与处理约定及规则)
    - [Limitations on ICMP Message Responses / 对 ICMP 报文响应的限制](#limitations-on-icmp-message-responses-对-icmp-报文响应的限制)
    - [ICMP Message Processing Conventions / ICMP 报文处理约定](#icmp-message-processing-conventions-icmp-报文处理约定)
  - [ICMP Common Message Format and Data Encapsulation / ICMP 通用报文格式与数据封装](#icmp-common-message-format-and-data-encapsulation-icmp-通用报文格式与数据封装)
    - [ICMP Common Message Format / ICMP 通用报文格式](#icmp-common-message-format-icmp-通用报文格式)
    - [Original Datagram Inclusion in ICMP Error Messages / ICMP 差错报文中包含原始数据报](#original-datagram-inclusion-in-icmp-error-messages-icmp-差错报文中包含原始数据报)
    - [ICMP Data Encapsulation / ICMP 数据封装](#icmp-data-encapsulation-icmp-数据封装)
- [Chapter 32: ICMPv4 Error Message Types and Formats / 第 32 章：ICMPv4 差错报文类型与格式](#chapter-32-icmpv4-error-message-types-and-formats-第-32-章icmpv4-差错报文类型与格式)
  - [ICMPv4 Destination Unreachable Messages / ICMPv4 目的地不可达报文](#icmpv4-destination-unreachable-messages-icmpv4-目的地不可达报文)
    - [ICMPv4 Destination Unreachable Message Format / ICMPv4 目的地不可达报文格式](#icmpv4-destination-unreachable-message-format-icmpv4-目的地不可达报文格式)
    - [ICMPv4 Destination Unreachable Message Subtypes / ICMPv4 目的地不可达报文子类型](#icmpv4-destination-unreachable-message-subtypes-icmpv4-目的地不可达报文子类型)
    - [Interpretation of Destination Unreachable Messages / 目的地不可达报文的解读](#interpretation-of-destination-unreachable-messages-目的地不可达报文的解读)
  - [ICMPv4 Source Quench Messages / ICMPv4 源抑制报文](#icmpv4-source-quench-messages-icmpv4-源抑制报文)
    - [ICMPv4 Source Quench Message Format / ICMPv4 源抑制报文格式](#icmpv4-source-quench-message-format-icmpv4-源抑制报文格式)
    - [Problems with Source Quench Messages / 源抑制报文存在的问题](#problems-with-source-quench-messages-源抑制报文存在的问题)
  - [ICMPv4 Time Exceeded Messages / ICMPv4 超时报文](#icmpv4-time-exceeded-messages-icmpv4-超时报文)
    - [ICMPv4 Time Exceeded Message Format / ICMPv4 超时报文格式](#icmpv4-time-exceeded-message-format-icmpv4-超时报文格式)
    - [Applications of Time Exceeded Messages / 超时报文的实际应用](#applications-of-time-exceeded-messages-超时报文的实际应用)
  - [ICMPv4 Redirect Messages / ICMPv4 重定向报文](#icmpv4-redirect-messages-icmpv4-重定向报文)
    - [ICMPv4 Redirect Message Format / ICMPv4 重定向报文格式](#icmpv4-redirect-message-format-icmpv4-重定向报文格式)
    - [Redirect Message Interpretation Codes / 重定向报文解读代码](#redirect-message-interpretation-codes-重定向报文解读代码)
    - [Limitations of Redirect Messages / 重定向报文的局限性](#limitations-of-redirect-messages-重定向报文的局限性)
  - [ICMPv4 Parameter Problem Messages / ICMPv4 参数问题报文](#icmpv4-parameter-problem-messages-icmpv4-参数问题报文)
    - [ICMPv4 Parameter Problem Message Format / ICMPv4 参数问题报文格式](#icmpv4-parameter-problem-message-format-icmpv4-参数问题报文格式)
    - [Parameter Problem Message Interpretation Codes and the Pointer Field / 参数问题报文解读代码与指针字段](#parameter-problem-message-interpretation-codes-and-the-pointer-field-参数问题报文解读代码与指针字段)
- [Chapter 33: ICMPv4 Informational Message Types and Formats / 第 33 章：ICMPv4 信息性报文类型与格式](#chapter-33-icmpv4-informational-message-types-and-formats-第-33-章icmpv4-信息性报文类型与格式)
  - [ICMPv4 Echo (Request) and Echo Reply Messages / ICMPv4 回显（请求）和回显应答报文](#icmpv4-echo-request-and-echo-reply-messages-icmpv4-回显请求和回显应答报文)
    - [ICMPv4 Echo and Echo Reply Message Format / ICMPv4 回显和回显应答报文格式](#icmpv4-echo-and-echo-reply-message-format-icmpv4-回显和回显应答报文格式)
    - [Application of Echo and Echo Reply Messages / 回显和回显应答报文的应用](#application-of-echo-and-echo-reply-messages-回显和回显应答报文的应用)
  - [ICMPv4 Timestamp (Request) and Timestamp Reply Messages / ICMPv4 时间戳（请求）和时间戳应答报文](#icmpv4-timestamp-request-and-timestamp-reply-messages-icmpv4-时间戳请求和时间戳应答报文)
    - [ICMPv4 Timestamp and Timestamp Reply Message Format / ICMPv4 时间戳和时间戳应答报文格式](#icmpv4-timestamp-and-timestamp-reply-message-format-icmpv4-时间戳和时间戳应答报文格式)
    - [Issues Using Timestamp and Timestamp Reply Messages / 使用时间戳和时间戳应答报文的问题](#issues-using-timestamp-and-timestamp-reply-messages-使用时间戳和时间戳应答报文的问题)
  - [ICMPv4 Router Advertisement and Router Solicitation Messages / ICMPv4 路由器通告和路由器请求报文](#icmpv4-router-advertisement-and-router-solicitation-messages-icmpv4-路由器通告和路由器请求报文)
    - [The Router Discovery Process / 路由器发现过程](#the-router-discovery-process-路由器发现过程)
    - [ICMPv4 Router Advertisement Message Format / ICMPv4 路由器通告报文格式](#icmpv4-router-advertisement-message-format-icmpv4-路由器通告报文格式)
    - [ICMPv4 Router Solicitation Message Format / ICMPv4 路由器请求报文格式](#icmpv4-router-solicitation-message-format-icmpv4-路由器请求报文格式)
    - [Addressing and Use of Router Advertisement and Router Solicitation Messages / 路由器通告和路由器请求报文的寻址与使用](#addressing-and-use-of-router-advertisement-and-router-solicitation-messages-路由器通告和路由器请求报文的寻址与使用)
  - [ICMPv4 Address Mask Request and Reply Messages / ICMPv4 地址掩码请求和应答报文](#icmpv4-address-mask-request-and-reply-messages-icmpv4-地址掩码请求和应答报文)
    - [ICMPv4 Address Mask Request and Address Mask Reply Message Format / ICMPv4 地址掩码请求和地址掩码应答报文格式](#icmpv4-address-mask-request-and-address-mask-reply-message-format-icmpv4-地址掩码请求和地址掩码应答报文格式)
    - [Use of Address Mask Request and Address Mask Reply Messages / 地址掩码请求和地址掩码应答报文的使用](#use-of-address-mask-request-and-address-mask-reply-messages-地址掩码请求和地址掩码应答报文的使用)
  - [ICMPv4 Traceroute Messages / ICMPv4 跟踪路由报文](#icmpv4-traceroute-messages-icmpv4-跟踪路由报文)
    - [ICMPv4 Traceroute Message Format / ICMPv4 跟踪路由报文格式](#icmpv4-traceroute-message-format-icmpv4-跟踪路由报文格式)
    - [Use of Traceroute Messages / 跟踪路由报文的使用](#use-of-traceroute-messages-跟踪路由报文的使用)
- [Chapter 34: ICMPv6 Error Message Types and Formats / 第 34 章：ICMPv6 错误消息类型与格式](#chapter-34-icmpv6-error-message-types-and-formats-第-34-章icmpv6-错误消息类型与格式)
  - [ICMPv6 Destination Unreachable Messages / ICMPv6 目的不可达消息](#icmpv6-destination-unreachable-messages-icmpv6-目的不可达消息)
    - [ICMPv6 Destination Unreachable Message Format / ICMPv6 目的不可达消息格式](#icmpv6-destination-unreachable-message-format-icmpv6-目的不可达消息格式)
    - [ICMPv6 Destination Unreachable Message Subtypes / ICMPv6 目的不可达消息子类型](#icmpv6-destination-unreachable-message-subtypes-icmpv6-目的不可达消息子类型)
    - [Processing of Destination Unreachable Messages / 目的不可达消息的处理](#processing-of-destination-unreachable-messages-目的不可达消息的处理)
  - [ICMPv6 Packet Too Big Messages / ICMPv6 分组过大消息](#icmpv6-packet-too-big-messages-icmpv6-分组过大消息)
    - [ICMPv6 Packet Too Big Message Format / ICMPv6 分组过大消息格式](#icmpv6-packet-too-big-message-format-icmpv6-分组过大消息格式)
    - [Applications of Packet Too Big Messages / 分组过大消息的应用](#applications-of-packet-too-big-messages-分组过大消息的应用)
  - [ICMPv6 Time Exceeded Messages / ICMPv6 超时消息](#icmpv6-time-exceeded-messages-icmpv6-超时消息)
    - [ICMPv6 Time Exceeded Message Format / ICMPv6 超时消息格式](#icmpv6-time-exceeded-message-format-icmpv6-超时消息格式)
    - [Applications of Time Exceeded Messages / 超时消息的应用](#applications-of-time-exceeded-messages-超时消息的应用)
  - [ICMPv6 Parameter Problem Messages / ICMPv6 参数问题消息](#icmpv6-parameter-problem-messages-icmpv6-参数问题消息)
    - [ICMPv6 Parameter Problem Message Format / ICMPv6 参数问题消息格式](#icmpv6-parameter-problem-message-format-icmpv6-参数问题消息格式)
    - [Parameter Problem Message Interpretation Codes and the Pointer Field / 参数问题消息解释代码与指针字段](#parameter-problem-message-interpretation-codes-and-the-pointer-field-参数问题消息解释代码与指针字段)
- [Chapter 35: ICMPv6 Informational Message Types and Formats / 第 35 章：ICMPv6 信息报文类型与格式](#chapter-35-icmpv6-informational-message-types-and-formats-第-35-章icmpv6-信息报文类型与格式)
  - [ICMPv6 Echo Request and Echo Reply Messages / ICMPv6 回显请求与回显应答报文](#icmpv6-echo-request-and-echo-reply-messages-icmpv6-回显请求与回显应答报文)
    - [ICMPv6 Echo and Echo Reply Message Format / ICMPv6 回显请求与回显应答报文格式](#icmpv6-echo-and-echo-reply-message-format-icmpv6-回显请求与回显应答报文格式)
    - [Application of Echo and Echo Reply Messages / 回显请求与回显应答报文的应用](#application-of-echo-and-echo-reply-messages-回显请求与回显应答报文的应用)
  - [ICMPv6 Router Advertisement and Router Solicitation Messages / ICMPv6 路由器通告与路由器请求报文](#icmpv6-router-advertisement-and-router-solicitation-messages-icmpv6-路由器通告与路由器请求报文)
    - [ICMPv6 Router Advertisement Message Format / ICMPv6 路由器通告报文格式](#icmpv6-router-advertisement-message-format-icmpv6-路由器通告报文格式)
    - [ICMPv6 Router Solicitation Message Format / ICMPv6 路由器请求报文格式](#icmpv6-router-solicitation-message-format-icmpv6-路由器请求报文格式)
    - [Addressing of Router Advertisement and Router Solicitation Messages / 路由器通告与路由器请求报文的寻址](#addressing-of-router-advertisement-and-router-solicitation-messages-路由器通告与路由器请求报文的寻址)
  - [ICMPv6 Neighbor Advertisement and Neighbor Solicitation Messages / ICMPv6 邻居通告与邻居请求报文](#icmpv6-neighbor-advertisement-and-neighbor-solicitation-messages-icmpv6-邻居通告与邻居请求报文)
    - [ICMPv6 Neighbor Advertisement Message Format / ICMPv6 邻居通告报文格式](#icmpv6-neighbor-advertisement-message-format-icmpv6-邻居通告报文格式)
    - [ICMPv6 Neighbor Solicitation Message Format / ICMPv6 邻居请求报文格式](#icmpv6-neighbor-solicitation-message-format-icmpv6-邻居请求报文格式)
    - [Addressing of Neighbor Advertisement and Neighbor Solicitation Messages / 邻居通告与邻居请求报文的寻址](#addressing-of-neighbor-advertisement-and-neighbor-solicitation-messages-邻居通告与邻居请求报文的寻址)
  - [ICMPv6 Redirect Messages / ICMPv6 重定向报文](#icmpv6-redirect-messages-icmpv6-重定向报文)
    - [ICMPv6 Redirect Message Format / ICMPv6 重定向报文格式](#icmpv6-redirect-message-format-icmpv6-重定向报文格式)
    - [Application of Redirect Messages / 重定向报文的应用](#application-of-redirect-messages-重定向报文的应用)
  - [ICMPv6 Router Renumbering Messages / ICMPv6 路由器重新编号报文](#icmpv6-router-renumbering-messages-icmpv6-路由器重新编号报文)
    - [IPv6 Router Renumbering / IPv6 路由器重新编号](#ipv6-router-renumbering-ipv6-路由器重新编号)
    - [ICMPv6 Router Renumbering Message Format / ICMPv6 路由器重新编号报文格式](#icmpv6-router-renumbering-message-format-icmpv6-路由器重新编号报文格式)
    - [Addressing of Router Renumbering Messages / 路由器重新编号报文的寻址](#addressing-of-router-renumbering-messages-路由器重新编号报文的寻址)
  - [ICMPv6 Informational Message Options / ICMPv6 信息报文选项](#icmpv6-informational-message-options-icmpv6-信息报文选项)
    - [Source Link-Layer Address Option Format / 源链路层地址选项格式](#source-link-layer-address-option-format-源链路层地址选项格式)
    - [Target Link-Layer Address Option Format / 目标链路层地址选项格式](#target-link-layer-address-option-format-目标链路层地址选项格式)
    - [Prefix Information Option Format / 前缀信息选项格式](#prefix-information-option-format-前缀信息选项格式)
    - [Redirected Header Option Format / 重定向首部选项格式](#redirected-header-option-format-重定向首部选项格式)
    - [MTU Option Format / MTU 选项格式](#mtu-option-format-mtu-选项格式)
- [Chapter 36: IPv6 Neighbor Discovery (ND) Protocol / 第 36 章：IPv6 邻居发现（ND）协议](#chapter-36-ipv6-neighbor-discovery-nd-protocol-第-36-章ipv6-邻居发现nd协议)
  - [IPv6 ND Overview / IPv6 ND 概述](#ipv6-nd-overview-ipv6-nd-概述)
    - [Formalizing Local Network Functions: The Neighbor Concept / 规范化本地网络功能：邻居概念](#formalizing-local-network-functions-the-neighbor-concept-规范化本地网络功能邻居概念)
    - [Neighbor Discovery Standards / 邻居发现标准](#neighbor-discovery-standards-邻居发现标准)
  - [IPv6 ND General Operational Overview / IPv6 ND 总体运作概述](#ipv6-nd-general-operational-overview-ipv6-nd-总体运作概述)
    - [Host-Router Discovery Functions / 主机-路由器发现功能](#host-router-discovery-functions-主机-路由器发现功能)
    - [Host-Host Communication Functions / 主机-主机通信功能](#host-host-communication-functions-主机-主机通信功能)
    - [Redirect Function / 重定向功能](#redirect-function-重定向功能)
    - [Relationships Between Functions / 各功能之间的关系](#relationships-between-functions-各功能之间的关系)
    - [ICMPv6 Messages Used by ND / ND 使用的 ICMPv6 消息](#icmpv6-messages-used-by-nd-nd-使用的-icmpv6-消息)
  - [IPv6 ND Functions Compared to Equivalent IPv4 Functions / IPv6 ND 功能与 IPv4 等效功能的比较](#ipv6-nd-functions-compared-to-equivalent-ipv4-functions-ipv6-nd-功能与-ipv4-等效功能的比较)
  - [IPv6 ND Host-Router Discovery Functions / IPv6 ND 主机-路由器发现功能](#ipv6-nd-host-router-discovery-functions-ipv6-nd-主机-路由器发现功能)
    - [Host-Router Discovery Functions Performed by Routers / 路由器执行的主机-路由器发现功能](#host-router-discovery-functions-performed-by-routers-路由器执行的主机-路由器发现功能)
    - [Host-Router Discovery Functions Performed by Hosts / 主机执行的主机-路由器发现功能](#host-router-discovery-functions-performed-by-hosts-主机执行的主机-路由器发现功能)
  - [IPv6 ND Host-Host Communication Functions / IPv6 ND 主机-主机通信功能](#ipv6-nd-host-host-communication-functions-ipv6-nd-主机-主机通信功能)
    - [Next-Hop Determination / 下一跳确定](#next-hop-determination-下一跳确定)
    - [Address Resolution / 地址解析](#address-resolution-地址解析)
    - [Updating Neighbors Using Neighbor Advertisement Messages / 使用邻居通告消息更新邻居](#updating-neighbors-using-neighbor-advertisement-messages-使用邻居通告消息更新邻居)
    - [Neighbor Unreachability Detection and the Neighbor Cache / 邻居不可达检测与邻居缓存](#neighbor-unreachability-detection-and-the-neighbor-cache-邻居不可达检测与邻居缓存)
    - [Duplicate Address Detection / 重复地址检测](#duplicate-address-detection-重复地址检测)
  - [IPv6 ND Redirect Function / IPv6 ND 重定向功能](#ipv6-nd-redirect-function-ipv6-nd-重定向功能)

### List of Figures / 插图目录

- Figure 31-1: ICMP general operation A typical use of ICMP is to provide a feedback mechanism when an IP message is sent. In this example, Device A is trying to send an IP datagram to Device B. However, when it gets to Router R3, a problem of some sort is detected that causes the datagram to be dropped. Router R3 sends an ICMP message back to Device A to tell it that something happened, hopefully with enough information to let Device A correct the problem, if possible. Router R3 can only send the ICMP message back to Device A, not to Router R2 or R1. / 图 31-1：ICMP 常规操作 ICMP 的一个典型用途是在发送 IP 报文时提供反馈机制。在此示例中，设备 A 试图向设备 B 发送一个 IP 数据报。然而，当数据报到达路由器 R3 时，检测到了某种问题导致该数据报被丢弃。路由器 R3 向设备 A 发回一条 ICMP 报文，告知其发生了某种情况，并希望提供足够的信息以便设备 A 在可能的情况下纠正问题。路由器 R3 只能将 ICMP 报文发回给设备 A，而不能发回给路由器 R2 或 R1。
- Figure 31-2: ICMP common message format This overall, generic message format is used for both ICMPv4 and ICMPv6 message types. / 图 31-2：ICMP 通用报文格式 这种总体上的通用报文格式同时用于 ICMPv4 和 ICMPv6 的各类报文。
- Figure 32-1: ICMPv4 Destination Unreachable message format / 图 32-1：ICMPv4 目的地不可达报文格式
- Figure 32-2: ICMPv4 Source Quench message format / 图 32-2：ICMPv4 源抑制报文格式
- Figure 32-3: Expiration of an IP datagram and Time Exceeded message generation In this example, Device A sends an IP datagram to Device B, which has a Time to Live (TTL) field value of only 4 (perhaps not realizing that Device B is seven hops away). On the fourth, hop the datagram reaches Router R4, which decrements its TTL field to 0 and then drops it as it expires. Router R4 then sends an ICMP Time Exceeded message back to Device A. / 图 32-3：IP 数据报过期与超时报文的生成 在此示例中，设备 A 向设备 B 发送一个 IP 数据报，其生存时间（TTL）字段值仅为 4（也许没有意识到设备 B 相距七跳）。在第四跳时，数据报到达路由器 R4，R4 将其 TTL 字段减至 0，随后因过期而将其丢弃。路由器 R4 接着向设备 A 发回一条 ICMP 超时报文。
- Figure 32-4: ICMPv4 Time Exceeded message format / 图 32-4：ICMPv4 超时报文格式
- Figure 32-5: Host redirection using an ICMP Redirect message In this example, Host H1 sends to Router R1 a datagram destined for Network N2. However, Router R1 notices that Router R2 is on the same network and is a more direct route to Network N2. It forwards the datagram on to Router R2, but also sends an ICMP Redirect message back to Host H1 to tell it to use Router R2 next time. / 图 32-5：使用 ICMP 重定向报文进行主机重定向 在此示例中，主机 H1 向路由器 R1 发送一个目的地为网络 N2 的数据报。然而，路由器 R1 注意到路由器 R2 位于同一网络上，且是通往网络 N2 更直接的路由。于是 R1 将数据报转发给路由器 R2，同时也向主机 H1 发回一条 ICMP 重定向报文，指示它下次直接使用路由器 R2。
- Figure 32-6: ICMPv4 Redirect message format / 图 32-6：ICMPv4 重定向报文格式
- Figure 32-7: ICMPv4 Parameter Problem message format / 图 32-7：ICMPv4 参数问题报文格式
- Figure 33-1: ICMPv4 Echo and Echo Reply message format / 图 33-1：ICMPv4 回显和回显应答报文格式
- Figure 33-2: ICMPv4 Timestamp and Timestamp Reply message format / 图 33-2：ICMPv4 时间戳和时间戳应答报文格式
- Figure 33-3: ICMPv4 Router Advertisement Message format / 图 33-3：ICMPv4 路由器通告报文格式
- Figure 33-4: ICMPv4 Router Solicitation Message format / 图 33-4：ICMPv4 路由器请求报文格式
- Figure 33-5: ICMPv4 Address Mask Request and Address Mask Reply message format / 图 33-5：ICMPv4 地址掩码请求和地址掩码应答报文格式
- Figure 33-6: ICMPv4 Traceroute message format / 图 33-6：ICMPv4 跟踪路由报文格式
- Figure 34-1: ICMPv6 Destination Unreachable message format / 图 34-1：ICMPv6 目的不可达消息格式
- Figure 34-2: ICMPv6 Packet Too Big message format / 图 34-2：ICMPv6 分组过大消息格式
- Figure 34-3: An example of a router loop This diagram shows a simple internetwork consisting of four networks, each of which is served by a router. It is an adaptation of Figure 23-3 from Chapter 23, but in this case, the routing tables have been set up incorrectly. Router R1 thinks that it needs to route any traffic intended for Network N4 to Router R3, which thinks it goes to Router R2, which thinks it goes back to Router R1. This means that when any device tries to send to Network N4, the datagram will circle this triangle until its Hop Limit is reached, at which point an ICMPv6 Time Exceeded message will be generated. / 图 34-3：路由器环路示例。该图展示了一个由四个网络组成的简单互连网络，每个网络各由一台路由器提供服务。它改编自第 23 章中的图 23-3，但在此例中路由表被错误配置。路由器 R1 认为所有发往网络 N4 的流量都应路由至路由器 R3，R3 认为应发往路由器 R2，而 R2 又认为应发回路由器 R1。这意味着当任何设备尝试向网络 N4 发送数据时，数据报会在这个三角形环路中不断循环，直到其跳数限制（Hop Limit）耗尽，此时便会生成一条 ICMPv6 超时消息。
- Figure 34-4: ICMPv6 Time Exceeded message format / 图 34-4：ICMPv6 超时消息格式
- Figure 34-5: ICMPv6 Parameter Problem message format / 图 34-5：ICMPv6 参数问题消息格式
- Figure 35-1: ICMPv6 Echo Request and Echo Reply message format / 图 35-1：ICMPv6 回显请求与回显应答报文格式
- Figure 35-2: ICMPv6 Router Advertisement message format / 图 35-2：ICMPv6 路由器通告报文格式
- Figure 35-3: ICMPv6 Router Solicitation message format / 图 35-3：ICMPv6 路由器请求报文格式
- Figure 35-4: ICMPv6 Neighbor Advertisement message format / 图 35-4：ICMPv6 邻居通告报文格式
- Figure 35-5: ICMPv6 Neighbor Solicitation message format / 图 35-5：ICMPv6 邻居请求报文格式
- Figure 35-6: ICMPv6 Redirect message format / 图 35-6：ICMPv6 重定向报文格式
- Figure 35-7: ICMPv6 Router Renumbering message format / 图 35-7：ICMPv6 路由器重新编号报文格式
- Figure 35-8: ICMPv6 Source Link-Layer Address option format / 图 35-8：ICMPv6 源链路层地址选项格式
- Figure 35-9: ICMPv6 Target Link-Layer Address option format / 图 35-9：ICMPv6 目标链路层地址选项格式
- Figure 35-10: ICMPv6 Prefix Information option format / 图 35-10：ICMPv6 前缀信息选项格式
- Figure 35-11: ICMPv6 Redirected Header option format / 图 35-11：ICMPv6 重定向首部选项格式
- Figure 35-12: ICMPv6 MTU option format / 图 35-12：ICMPv6 MTU 选项格式
- Figure 36-1: Neighbor Discovery (ND) protocol functional groups and functions. Two main groups of functions in ND are those for handling router discovery and those for handling communications between hosts. A third functional group consists of just the Redirect function. / 图 36-1：邻居发现（ND）协议的功能组与功能。ND 中的两个主要功能组分别用于处理路由器发现和处理主机间通信。第三个功能组仅包含重定向（Redirect）功能。
- Figure 36-2: ND host redirection using an ICMPv6 Redirect message. Host H1 sends to Router R1 an IPv6 datagram destined for a device on Network N2. However, Router R1 notices that Router R2 is on the same network as the source device and is a more direct route to Network N2. It forwards the datagram on to Router R2 but also sends an ICMPv6 Redirect message back to Host H1 to tell it to use Router R2 next time. / 图 36-2：使用 ICMPv6 重定向消息进行 ND 主机重定向。主机 H1 向路由器 R1 发送一个目的地址位于网络 N2 上的 IPv6 数据报。然而，路由器 R1 注意到路由器 R2 与源设备位于同一网络，且通往网络 N2 的路由更为直接。它在将数据报转发给路由器 R2 的同时，也向主机 H1 发回一条 ICMPv6 重定向消息，通知其下次直接使用路由器 R2。

---
# Part II-6: IP Support Protocols / 第 II-6 部分：IP 辅助协议

The Internet Protocol (IP) is the key network layer protocol that implements the TCP/IP protocol suite. Since IP is the protocol that provides the mechanism for delivering datagrams between devices, it is designed to be relatively basic. For example, it lacks provisions for some way to allow errors to be reported back to a transmitting device, and for tests and special tasks to be accomplished. These auxiliary capabilities are necessary for the operation of an internetwork, however, so TCP/IP includes support protocols that help IP perform these tasks. This part examines the two main IP support protocols: the Internet Control Message Protocol (ICMP) and the Neighbor Discovery (ND) protocol.

互联网协议（IP）是实现 TCP/IP 协议族的关键网络层协议。由于 IP 负责提供在设备之间传递数据报的机制，因此它被设计得相对基础。例如，它缺乏向发送设备报告错误的机制，也缺乏用于执行测试和特殊任务的规定。然而，这些辅助能力对于互联网络的运行至关重要，因此 TCP/IP 包含了帮助 IP 执行这些任务的辅助协议。本部分将探讨两种主要的 IP 辅助协议：互联网控制报文协议（ICMP）和邻居发现（ND）协议。

The bulk of this part thoroughly describes ICMP, which was initially developed to be a companion to the original IP version 4 (IPv4). With the creation of IP version 6 (IPv6), a new version of ICMP, called ICMP version 6 (ICMPv6), was created as well. The original ICMP is now sometimes called ICMPv4 to differentiate it, just as the original IP is now often called IPv4.

本部分的大部分篇幅将详细阐述 ICMP，它最初是作为原始 IP 第 4 版（IPv4）的配套协议而开发的。随着 IP 第 6 版（IPv6）的诞生，一个新版本的 ICMP 也随之产生，称为 ICMP 第 6 版（ICMPv6）。为了加以区分，原始的 ICMP 现在有时被称为 ICMPv4，正如原始的 IP 现在常被称为 IPv4 一样。

The two versions of ICMP have some differences in their specifics, but they are very similar in overall operation. For this reason, I have integrated the general operation description of both versions of ICMP in the first chapter of this part. The area where ICMPv4 and ICMPv6 most differ is in specific message types and formats, so these have been described separately in the second through fifth chapters. These chapters describe the error messages and informational messages in each version.

这两个版本的 ICMP 在具体细节上存在一些差异，但在总体运行方式上非常相似。出于这个原因，我将两个版本 ICMP 的常规操作描述整合在本部分的第一章中。ICMPv4 和 ICMPv6 差异最大的方面在于具体的报文类型和格式，因此这些内容在第二章至第五章中分别加以介绍。这些章节描述了各个版本中的差错报文和信息报文。

The final chapter describes ND, which was created specifically to assist in the operation of IPv6 and is closely related to ICMPv6.

最后一章介绍 ND（邻居发现协议），它是专门为辅助 IPv6 运行而创建的，与 ICMPv6 密切相关。

Due to the close relationship between ICMP and IP, this part assumes that you are familiar with basic IP concepts, including IP addressing, the general format of IP datagrams, and how they are routed (covered in Part II-3). To better understand ICMPv6 details, you may also want to reference the IPv6 addressing and datagram encapsulation information (covered in Part II-4).

由于 ICMP 与 IP 之间关系紧密，本部分假定你已经熟悉基本的 IP 概念，包括 IP 寻址、IP 数据报的通用格式以及它们的路由方式（见第 II-3 部分）。为了更好地理解 ICMPv6 的细节，你可能还希望参考有关 IPv6 寻址和数据报封装的信息（见第 II-4 部分）。

# Chapter 31: ICMP Concepts and General Operation / 第 31 章：ICMP 概念与常规操作

The Internet Control Message Protocol (ICMP) is one of the underappreciated “worker bees” of the networking world. Everyone knows how important key protocols such as the Internet Protocol (IP) are to TCP/IP, but few realize that the suite as a whole relies on many functions that ICMP provides. Originally created to allow the reporting of a small set of error conditions, ICMP messages are now used to implement a wide range of error-reporting, feedback, and testing capabilities. While each message type is unique, they are all implemented using a common message format, sent, and then received based on relatively simple protocol rules. This makes ICMP one of the easiest TCP/IP protocols to understand. (Yes, I actually said something in this book was easy!)

互联网控制报文协议（ICMP）是网络世界中常被低估的“工蜂”之一。每个人都知道互联网协议（IP）等关键协议对 TCP/IP 有多重要，但很少有人意识到整个协议族都依赖于 ICMP 提供的众多功能。ICMP 最初创建于用于报告一小部分差错情况，而如今 ICMP 报文已用于实现广泛的差错报告、反馈和测试功能。虽然每种报文类型都是独一无二的，但它们都采用通用的报文格式实现，并基于相对简单的协议规则进行发送和接收。这使得 ICMP 成为最容易理解的 TCP/IP 协议之一。（没错，我确实在这本书里说某个东西很简单！）

In this chapter, I provide a general description of ICMP. I begin with an overview of ICMP, discussing its purpose, history, and the versions and standards that define it. I describe the general method by which ICMP operates and discuss the rules that govern how and when ICMP messages are created and processed. I then outline the common format used for ICMP messages in versions 4 and 6 of the protocol (ICMPv4 and ICMPv6), and how data is encapsulated in them in general terms. I conclude with a discussion of ICMP message classifications and a summary of different message types and codes for both ICMPv4 and ICMPv6.

在本章中，我将对 ICMP 进行总体描述。我首先概述 ICMP，讨论其用途、历史以及定义它的版本和标准。接着我描述 ICMP 的一般运行方式，并讨论管理 ICMP 报文创建和处理时机及方式的规则。然后，我概述该协议第 4 版和第 6 版（ICMPv4 和 ICMPv6）中使用的通用报文格式，以及一般意义上数据如何封装在其中。最后，我讨论 ICMP 报文的分类，并总结 ICMPv4 和 ICMPv6 中不同的报文类型和代码。

## ICMP Overview, History, Versions, and Standards / ICMP 概述、历史、版本与标准

IP is the foundation of the TCP/IP protocol suite, because it is the mechanism responsible for delivering datagrams. Three of the main characteristics that describe IP’s datagram delivery method are connectionless, unreliable, and unacknowledged. This means that datagrams are just sent over the internetwork with no prior connection established, no assurance they will show up, and no acknowledgment sent back to the sender that they arrived. On the surface, this seems like it would result in a protocol that is difficult to use and impossible to rely on, and thus would be a poor choice for designing a protocol suite. However, even though IP makes no guarantees, it works very well because most of the time, IP internetworks are sufficiently robust that messages get where they need to go.

IP 是 TCP/IP 协议族的基础，因为它是负责传递数据报的机制。描述 IP 数据报传递方式的三个主要特征是：无连接（connectionless）、不可靠（unreliable）和无确认（unacknowledged）。这意味着数据报在通过互联网络发送时，不会事先建立连接，不保证数据报一定会到达，也不会向发送方发回已到达的确认。从表面上看，这似乎会导致协议难以使用且无法依赖，因此作为协议族的设计基础会是一个糟糕的选择。然而，尽管 IP 不做任何保证，它却运行得非常好，因为在大多数情况下，IP 互联网络足够健壮，报文能够到达它们需要去的地方。

Even the best-designed system still encounters problems, of course. Incorrect packets are occasionally sent, hardware devices have problems, routes are found to be invalid, and so forth. IP devices also often need to share specific information in order to guide them in their operation, and they need to perform tests and diagnostics. However, IP itself includes no provision that allows devices to exchange low-level control messages. Instead, these features are provided in the form of a companion protocol to IP called the Internet Control Message Protocol (ICMP).

当然，即使设计得最好的系统也仍然会遇到问题。偶尔会有错误的数据包被发送、硬件设备出现故障、路由被发现无效，等等。IP 设备也常常需要共享特定信息以指导其运行，还需要执行测试和诊断。然而，IP 本身并不包含允许设备交换底层控制报文的机制。相反，这些功能是以 IP 的配套协议——互联网控制报文协议（ICMP）的形式提供的。

A good analogy for the relationship between IP and ICMP is to consider the one between a high-powered executive and her experienced administrative assistant. The executive is busy and her time is very expensive. She is paid to do a specific job and to do it well, and not to spend time on administrative tasks. However, without someone doing those tasks, the executive could not do her job properly. The administrative assistant does the important support jobs that make it possible for the executive to focus on her work. The working relationship between them is very important; a good pair will work together like a cohesive team, even anticipating each other’s needs.

要理解 IP 和 ICMP 之间的关系，一个很好的类比是一位位高权重的高管和她经验丰富的行政助理。高管事务繁忙，时间非常宝贵。她拿薪水是为了完成特定的核心工作并把它做好，而不是把时间花在行政事务上。然而，如果没有人处理那些事务，高管就无法正常完成工作。行政助理承担着重要的辅助工作，使高管能够专注于自己的工作。他们之间的工作关系非常重要；一对默契的搭档会像一个紧密协作的团队一样共同工作，甚至能预判彼此的需求。

In TCP/IP, IP is the executive, and ICMP is its administrative assistant. IP focuses on its core activities, such as addressing, datagram packaging, and routing. ICMP provides critical support to IP in the form of ICMP messages that allow different types of communication to occur between IP devices. These messages use a common general format and are encapsulated in IP datagrams for transmission. They are divided into different categories, and each type has a specific use and internal field format.

在 TCP/IP 中，IP 就是高管，而 ICMP 就是它的行政助理。IP 专注于其核心活动，例如寻址、数据报封装和路由。ICMP 则以 ICMP 报文的形式为 IP 提供关键支持，使 IP 设备之间能够进行不同类型的通信。这些报文使用通用的总体格式，并封装在 IP 数据报中进行传输。它们被分为不同的类别，每种类型都有特定的用途和内部字段格式。

Just as an administrative assistant often has a special location in an organization chart, and usually connects with a dotted line directly to the executive she assists, ICMP occupies a unique place in the TCP/IP protocol architecture (see Chapter 8). Technically, you might consider ICMP to belong to layer 4, because it creates messages that are encapsulated in IP datagrams and sent using IP at layer 3. However, in the standard that first defined it, ICMP is specifically declared to be not only part of the network layer, but also, as stated in RFC 792, is “actually an integral part of IP, [that] must be implemented by every IP module.” This was the initial defining standard for ICMP, titled simply “Internet Control Message Protocol.” It was published at the same time as the standard for IP, which was RFC 791. This is further indication that IP and ICMP really are a team of sorts.

正如行政助理在组织结构图中通常占据一个特殊位置，并且通常用虚线直接连接到她所辅助的高管一样，ICMP 在 TCP/IP 协议体系结构中也占据着独特的地位（见第 8 章）。从技术上讲，你可能会认为 ICMP 属于第 4 层，因为它创建的报文会被封装在 IP 数据报中，并使用位于第 3 层的 IP 来发送。然而，在最初定义它的标准中，ICMP 被明确声明不仅是网络层的一部分，而且如 RFC 792 所述，“实际上是 IP 不可分割的一部分，必须由每个 IP 模块实现”。这就是最初定义 ICMP 的标准，标题简称为《Internet Control Message Protocol》（互联网控制报文协议）。它与 IP 标准 RFC 791 同时发布。这进一步表明，IP 和 ICMP 的确是一个密不可分的团队。

Due to the close relationship between the two, when the new version 6 of the Internet Protocol (IPv6) was developed in the mid-1990s, it was necessary to define a new version of ICMP as well. This was of course called the “Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6 (IPv6) Specification.” It was first published as RFC 1885 in 1995, and revised in RFC 2463 in 1998. Just as the original IP is now often called IPv4 to differentiate it from IPv6, the original ICMP is now also called ICMPv4.

由于两者之间的紧密关系，当 20 世纪 90 年代中期开发出新版本的互联网协议第 6 版（IPv6）时，也有必要同时定义一个新版本的 ICMP。它自然被称为《Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6 (IPv6) Specification》（用于 IPv6 的互联网控制报文协议 ICMPv6 规范）。它于 1995 年首次作为 RFC 1885 发布，并于 1998 年在 RFC 2463 中进行了修订。正如原始的 IP 现在常被称为 IPv4 以与 IPv6 区分一样，原始的 ICMP 现在也被称为 ICMPv4。

> **[Key Concept / 核心概念]** In TCP/IP, diagnostic, test, and error-reporting functions at the internetwork layer are performed by the Internet Control Message Protocol (ICMP), which is like IP’s “administrative assistant.” The original version, now called ICMPv4, is used with IPv4, and the newer ICMPv6 is used with IPv6.
>
> 在 TCP/IP 中，互联网络层的诊断、测试和差错报告功能由互联网控制报文协议（ICMP）执行，它就像是 IP 的“行政助理”。原始版本（现称为 ICMPv4）与 IPv4 配合使用，而较新的 ICMPv6 与 IPv6 配合使用。

These two RFCs, 792 and 2463, define the basic operation of ICMPv4 and ICMPv6, respectively, and also describe some of the ICMP message types supported by each version of the protocol. ICMPv4 and ICMPv6 are very similar in most respects, although they have some differences, most of which are a direct result of the changes made to IP itself. Another document, RFC 1122, “Requirements for Internet Hosts—Communication Layers,” contains rules for how ICMPv4 is used, as you will see soon in the section on ICMP message creation and processing conventions later in this chapter. RFC 1812, “Requirements for IP Version 4 Routers,” is also relevant.

RFC 792 和 RFC 2463 这两份文档分别定义了 ICMPv4 和 ICMPv6 的基本操作，并描述了该协议各个版本所支持的部分 ICMP 报文类型。ICMPv4 和 ICMPv6 在大多数方面都非常相似，尽管它们存在一些差异，其中大部分是 IP 本身发生变化所直接导致的。另一份文档 RFC 1122《Requirements for Internet Hosts—Communication Layers》（互联网主机要求——通信层）包含了有关如何使用 ICMPv4 的规则，正如你很快将在本章后面的“ICMP 报文创建和处理约定”一节中看到的那样。RFC 1812《Requirements for IP Version 4 Routers》（IP 第 4 版路由器要求）也与此相关。

Both versions of the protocol define a general messaging system that was designed to be expandable. This means that in addition to the messages defined in the ICMP standards themselves, other protocols may also define message types used in ICMP. Some of the more important of these are shown in Table 31-1.

该协议的两个版本都定义了一个旨在具备可扩展性的通用报文系统。这意味着除了 ICMP 标准本身定义的报文之外，其他协议也可以定义在 ICMP 中使用的报文类型。其中一些比较重要的协议如表 31-1 所示。

![Table 31-1](images/table_31_1.png)

This chapter includes a full list of the ICMPv4 and ICMPv6 message types covered in this book and the standards that define each one.

本章包含本书所涵盖的 ICMPv4 和 ICMPv6 报文类型的完整列表，以及定义每种报文的标准。

## ICMP General Operation / ICMP 常规操作

ICMP is one of the simplest protocols in the TCP/IP protocol suite. Most protocols implement a particular type of functionality to either facilitate basic operation of a part of the network stack or an application. To this end, they include many specific algorithms and tasks that define the protocol, which is where most of the complexity lies. ICMP, in contrast, is exactly what its name suggests: a protocol that defines control messages. As such, pretty much all of what ICMP is about is providing a mechanism for any IP device to send control messages to another device.

ICMP 是 TCP/IP 协议族中最简单的协议之一。大多数协议实现某种特定类型的功能，以促进网络协议栈某一部分或某个应用程序的基本运行。为此，它们包含了许多定义该协议的具体算法和任务，而这正是大多数复杂性的来源。相比之下，ICMP 正如其名称所示：它是一个定义控制报文的协议。因此，ICMP 的全部核心内容几乎就是为任何 IP 设备提供一种向另一台设备发送控制报文的机制。

### The ICMP Message-Passing Service / ICMP 报文传递服务

Various message types are defined in ICMP that allow different types of information to be exchanged. These are usually either generated for the purpose of reporting errors or for exchanging important information of different sorts that is needed to keep IP operating smoothly. ICMP itself doesn’t define how all the different ICMP messages are used; this is done by the protocols that use the messages. In this manner, ICMP describes a simple message-passing service to other protocols.

ICMP 中定义了多种报文类型，允许交换不同类型的信息。这些报文通常是为了报告错误而生成的，或者是为了交换维持 IP 顺畅运行所需的各种重要信息而生成的。ICMP 本身并不定义所有不同 ICMP 报文的具体使用方式；这由使用这些报文的协议来完成。通过这种方式，ICMP 为其他协议提供了一种简单的报文传递服务。

> **[Key Concept / 核心概念]** ICMP is not like most other TCP/IP protocols in that it does not perform a specific task. It defines a mechanism by which various control messages can be transmitted and received to implement a variety of functions.
>
> ICMP 与大多数其他 TCP/IP 协议不同，它不执行某项单一的特定任务。它定义了一种机制，通过该机制可以发送和接收各种控制报文，从而实现多种多样的功能。

As mentioned in the preceding section, ICMP is considered an integral part of IP, even though it uses IP to send its messages. Typically, the operation of ICMP involves some portion of the TCP/IP protocol software on a machine detecting a condition that causes it to generate an ICMP message. This is often the IP layer itself, though it may be some other part of the software. The message is then encapsulated and transmitted like any other TCP/IP message, and is given no special treatment compared to other IP datagrams. The message is sent over the internetwork to the IP layer at the receiving device, as shown in Figure 31-1.

如上一节所述，尽管 ICMP 使用 IP 来发送报文，但它仍被视为 IP 不可分割的一部分。通常，ICMP 的运行涉及某台机器上的 TCP/IP 协议软件的某个部分检测到了触发生成 ICMP 报文的条件。这通常是 IP 层本身，但也可能是软件的其他部分。随后，该报文像其他任何 TCP/IP 报文一样被封装和传输，与其他 IP 数据报相比不会受到任何特殊对待。该报文通过互联网络发送到接收设备的 IP 层，如图 31-1 所示。

Again, since many of the ICMP messages are actually intended to convey information to a device’s IP software, the IP layer itself may be the ultimate destination of an ICMP message once a recipient gets it. In other cases, the ultimate destination may be some other part of the TCP/IP protocol software, which is determined by the type of message received. ICMP does not use ports like the User Datagram Protocol (UDP) or Transmission Control Protocol (TCP) to direct its messages to different applications on a host. The software recognizes the message type and directs it accordingly within the software.

同样，由于许多 ICMP 报文实际上旨在向设备的 IP 软件传达信息，因此一旦接收方收到 ICMP 报文，IP 层本身可能就是其最终目的地。在其他情况下，最终目的地可能是 TCP/IP 协议软件的其他某个部分，这取决于所接收到的报文类型。ICMP 不像用户数据报协议（UDP）或传输控制协议（TCP）那样使用端口来将报文导向主机上的不同应用程序。协议软件会识别报文类型，并在软件内部将其导向相应的位置。

ICMP was originally designed with the idea that most messages would be sent by routers, but they can be sent by both routers and by regular hosts as well, depending on the message type. Some are obviously sent only by routers, such as Redirect messages; others may be sent by either routers or hosts. Many of the ICMP messages are used in matched pairs, especially in various kinds of Request and Reply messages, and Advertisement and Solicitation messages.

ICMP 最初设计时认为大多数报文将由路由器发送，但根据报文类型的不同，路由器和普通主机都可以发送 ICMP 报文。有些报文显然只由路由器发送，例如重定向（Redirect）报文；其他报文则可以由路由器或主机发送。许多 ICMP 报文是成对使用的，尤其是各种请求（Request）和应答（Reply）报文，以及通告（Advertisement）和请求（Solicitation）报文。

![Figure 31-1: ICMP general operation A typical use of ICMP is to provide a feedback mechanism when an IP message is sent. In this example, Device A is trying to send an IP datagram to Device B. However, when it gets to Router R3, a problem of some sort is detected that causes the datagram to be dropped. Router R3 sends an ICMP message back to Device A to tell it that something happened, hopefully with enough information to let Device A correct the problem, if possible. Router R3 can only send the ICMP message back to Device A, not to Router R2 or R1. / 图 31-1：ICMP 常规操作 ICMP 的一个典型用途是在发送 IP 报文时提供反馈机制。在此示例中，设备 A 试图向设备 B 发送一个 IP 数据报。然而，当数据报到达路由器 R3 时，检测到了某种问题导致该数据报被丢弃。路由器 R3 向设备 A 发回一条 ICMP 报文，告知其发生了某种情况，并希望提供足够的信息以便设备 A 在可能的情况下纠正问题。路由器 R3 只能将 ICMP 报文发回给设备 A，而不能发回给路由器 R2 或 R1。](images/fig_31_1.png)

### ICMP Error Reporting Limited to the Datagram Source / ICMP 差错报告仅限于数据报源端

One interesting general characteristic of ICMP’s operation is that when errors are detected, they can be reported using ICMP, but only back to the original source of a datagram. This is actually a big drawback in how ICMP works. Refer back to Figure 31-1 and consider again client Host A sending a message to server Host B, with a problem detected in the datagram by Router R3. Even if Router R3 suspects that the problem was caused by one of the preceding routers that handled the message, such as Router R2, it cannot send a problem report to Router R2. It can send an ICMP message only back to Host A.

ICMP 运行的一个有趣的总体特征是，当检测到错误时，可以使用 ICMP 报告这些错误，但只能报告给数据报的原始源端。这实际上是 ICMP 工作方式中的一个很大缺陷。回看图 31-1，再次考虑客户机主机 A 向服务器主机 B 发送报文，而路由器 R3 在该数据报中检测到问题的情况。即使路由器 R3 怀疑问题是由之前处理该报文的某台路由器（例如路由器 R2）引起的，它也不能向路由器 R2 发送问题报告。它只能将 ICMP 报文发回给主机 A。

This limitation is an artifact of how IP works. You may recall from looking at the IP datagram format that the only address fields are for the original source and ultimate destination of the datagram. (The only exception is if the IP Record Route option is used, but devices cannot count on this.) When Router R3 receives a datagram from Router R2 that Router R2 in turn received from Router R1 (and prior to that, from Device A), it is only Device A’s address in the datagram. Thus, Router R3 must send a problem report back to Device A, and Device A must decide what to do with it. Device A may decide to change the route it uses or to generate an error report that an administrator can use to troubleshoot Router R2.

这一限制是由 IP 的工作方式造成的。你可能还记得在查看 IP 数据报格式时，其中仅有的地址字段是数据报的原始源地址和最终目的地址。（唯一的例外是使用了 IP 的记录路由选项，但设备不能依赖这一点。）当路由器 R3 从路由器 R2 收到一个数据报（而路由器 R2 又是从路由器 R1 收到的，再之前则来自设备 A）时，数据报中只有设备 A 的地址。因此，路由器 R3 必须将问题报告发回给设备 A，由设备 A 决定如何处理。设备 A 可能会决定更改其使用的路由，或者生成一条错误报告供管理员用来排查路由器 R2 的故障。

In addition to this basic limitation, several special rules and conventions have been put in place to govern the circumstances under which ICMP messages are generated, sent, and processed. I’ll discuss these later in the chapter.

除了这一基本限制之外，还制定了若干特殊规则和约定来管理 ICMP 报文的生成、发送和处理情况。我将在本章后面讨论这些内容。

> **[Key Concept / 核心概念]** ICMP error-reporting messages sent in response to a problem seen in an IP datagram can be sent back only to the originating device. Intermediate devices cannot be the recipients of an ICMP message because their addresses are normally not carried in the IP datagram’s header.
>
> 为响应在 IP 数据报中发现的问题而发送的 ICMP 差错报告报文，只能发回给发起该数据报的原始设备。中间设备不能成为此类 ICMP 报文的接收方，因为它们的地址通常不会携带在 IP 数据报的首部中。

## ICMP Message Classes, Types, and Codes / ICMP 报文类别、类型与代码

ICMP messages are used to allow the communication of different types of information between IP devices on an internetwork. The messages themselves are used for a wide variety of purposes, and they are organized into general categories as well as numerous specific types and subtypes.

ICMP 报文用于在互联网络上的 IP 设备之间传递不同类型的信息。这些报文用途广泛，被组织成若干大类，以及众多具体的类型和子类型。

### ICMP Message Classes / ICMP 报文类别

At the highest level, ICMP messages are divided into two classes:

在最高层次上，ICMP 报文分为两大类：

- **Error Messages** These messages are used to provide feedback to a source device about an error that has occurred. They are typically generated specifically in response to some sort of action, usually the transmission of a datagram, as shown in the example in Figure 31-1. Errors are usually related to the structure or content of a datagram or to problem situations on the internetwork encountered during datagram routing.

- **差错报文（Error Messages）** 这些报文用于向源设备提供有关已发生错误的反馈。它们通常是专门为响应某种操作（通常是数据报的传输）而生成的，如图 31-1 的示例所示。错误通常与数据报的结构或内容有关，或者与数据报路由期间在互联网络上遇到的问题情况有关。

- **Informational (or Query) Messages** These are messages that are used to let devices exchange information, implement certain IP-related features, and perform testing. They do not indicate errors and are typically not sent in response to a regular datagram transmission. They are generated either when directed by an application or on a regular basis to provide information to other devices. An informational ICMP message may also be sent in reply to another informational ICMP message, since they often occur in request/reply or solicitation/advertisement functional pairs.

- **信息（或查询）报文（Informational or Query Messages）** 这些报文用于让设备交换信息、实现某些与 IP 相关的功能以及执行测试。它们不指示错误，通常也不会作为对常规数据报传输的响应而发送。它们要么在应用程序的指示下生成，要么定期生成以向其他设备提供信息。信息类 ICMP 报文也可能作为对另一条信息类 ICMP 报文的应答而发送，因为它们通常以“请求/应答”（request/reply）或“请求/通告”（solicitation/advertisement）的功能对形式出现。

> **[Key Concept / 核心概念]** ICMP messages are divided into two general categories: error messages that are used to report problem conditions, and informational messages that are used for diagnostics, testing, and other purposes.
>
> ICMP 报文分为两大类：用于报告问题状况的差错报文，以及用于诊断、测试和其他目的的信息报文。

### ICMP Message Types / ICMP 报文类型

Each individual kind of message in ICMP is given its own unique Type value, which is put into the field of that name in the ICMP common message format. This field is 8 bits wide, so a theoretical maximum of 256 message types can be defined. A separate set of Type values is maintained for each of ICMPv4 and ICMPv6.

ICMP 中的每一种独立报文都被赋予了唯一的“类型”（Type）值，该值被放入 ICMP 通用报文格式中的同名字段。该字段宽 8 位，因此理论上最多可以定义 256 种报文类型。ICMPv4 和 ICMPv6 各自维护一套独立的 Type 值。

In ICMPv4, Type values were assigned sequentially to both error and informational messages on a first-come, first-served basis (sort of), so we cannot tell just by the Type value what type of message each is. One minor improvement made in ICMPv6 was that the message types were separated. In IPv6, error messages have Type values from 0 to 127, and informational messages have values from 128 to 255. Only some of the Type values are currently defined.

在 ICMPv4 中，Type 值基本上是按“先到先得”的原则依次分配给差错报文和信息报文的，因此我们无法仅通过 Type 值就判断出报文属于哪一类。ICMPv6 做的一项小改进是将这两类报文区分开来。在 IPv6 中，差错报文的 Type 值范围为 0 到 127，信息报文的 Type 值范围为 128 到 255。目前只有一部分 Type 值已被定义。

> **[Key Concept / 核心概念]** A total of 256 different possible message types can be defined for each of ICMPv4 and ICMPv6. The Type field that appears in the header of each message specifies the kind of ICMP message. In ICMPv4, there is no relationship between Type value and message type. In ICMPv6, error messages have a Type value of 0 to 127, and informational messages have a Type value of 128 to 255.
>
> ICMPv4 和 ICMPv6 各自总共可以定义 256 种不同的可能报文类型。出现在每条报文首部中的 Type 字段指定了 ICMP 报文的种类。在 ICMPv4 中，Type 值与报文类别之间没有对应关系。在 ICMPv6 中，差错报文的 Type 值为 0 到 127，信息报文的 Type 值为 128 到 255。

### ICMP Message Codes / ICMP 报文代码

The message type indicates the general purpose of each kind of ICMP message. ICMP also provides an additional level of detail within each message type in the form of a Code field, which is also 8 bits. You can consider this field as a message subtype. Thus, each message type can have up to 256 subtypes that are more detailed subdivisions of the message’s overall functionality. A good example is the Destination Unreachable message, which is generated when a datagram cannot be delivered. In this message type, the Code value provides more information on exactly why the delivery was not possible.

报文类型表明了每种 ICMP 报文的总体用途。ICMP 还在每种报文类型内部以“代码”（Code）字段的形式提供了额外层次的细节，该字段同样为 8 位。你可以将该字段视为报文子类型。因此，每种报文类型最多可以有 256 个子类型，它们是对报文整体功能的更详细细分。一个很好的例子是“目的不可达”（Destination Unreachable）报文，它在数据报无法交付时生成。在这种报文类型中，Code 值提供了有关究竟为什么无法交付的更多信息。

### ICMP Message Class and Type Summary / ICMP 报文类别与类型摘要

The next four chapters of the book describe all of the major ICMP message types for both ICMPv4 and ICMPv6. For convenience, I have summarized all these message types in Table 31-2, which shows each of the Type values for the messages covered in this book, the name of each message, a very brief summary of its purpose, and the RFC that defines it. (To keep the table from being egregiously large, I have not shown each of the Code values for each Type value; these can be found in the individual message type descriptions.) The table is organized into sections that correspond to the four chapters that describe ICMP message types, except this table is sorted by ascending Type value within each category for easier reference.

本书接下来的四章将描述 ICMPv4 和 ICMPv6 的所有主要 ICMP 报文类型。为了方便查阅，我在表 31-2 中总结了所有这些报文类型，列出了本书涵盖的每种报文的 Type 值、报文名称、其用途的简要说明以及定义它的 RFC。（为了避免表格过于庞大，我没有列出每个 Type 值对应的所有 Code 值；这些内容可以在各报文类型的单独描述中找到。）该表的组织结构与描述 ICMP 报文类型的那四章相对应，只是为了便于参考，表格在每个类别内按 Type 值升序排列。

![Table 31-2](images/table_31_2.png)

![Table 31-2 (continued)](images/table_31_2_cont.png)

![Table 31-2 (continued 2)](images/table_31_2_cont2.png)

You can see that several of the message types are quite similar in ICMPv4 and ICMPv6, but there are some slight differences. An obvious one is that Redirect is considered an error message in ICMPv4, but it’s an informational message in ICMPv6. Messages are often used differently as well. In IPv6, the use of many of the ICMP informational messages is described in the Neighbor Discovery (ND) protocol, which is new to IPv6 (see Chapter 36).

可以看到，ICMPv4 和 ICMPv6 中有几种报文类型非常相似，但也存在一些细微差异。一个明显的例子是：重定向（Redirect）在 ICMPv4 中被视为差错报文，但在 ICMPv6 中却是信息报文。报文的使用方式也常常不同。在 IPv6 中，许多 ICMP 信息报文的使用方式是在 IPv6 新增的邻居发现（ND）协议中描述的（见第 36 章）。

Note that the Information Request and Information Reply messages were originally created to allow devices to determine an IP address and possibly other configuration information. This function was later implemented using host configuration protocols such as the Reverse Address Resolution Protocol (RARP; see Chapter 14), Boot Protocol (BOOTP; see Chapter 60), and Dynamic Host Configuration Protocol (DHCP, discussed in Chapters 61 through 64). These message types are now obsolete.

请注意，信息请求（Information Request）和信息应答（Information Reply）报文最初是为了让设备确定 IP 地址以及其他可能的配置信息而创建的。这一功能后来通过主机配置协议来实现，例如反向地址解析协议（RARP，见第 14 章）、引导协议（BOOTP，见第 60 章）和动态主机配置协议（DHCP，见第 61 至 64 章）。这些报文类型现已废弃。

## ICMP Message Creation and Processing Conventions and Rules / ICMP 报文创建与处理约定及规则

In the overview of ICMP earlier in this chapter, I compared the relationship between IP and ICMP to that between an executive and an administrative assistant. One of the characteristics that many executives value in a good assistant is that the assistant does his work independently, without causing unnecessary disruption. A good assistant should save the executive time, not cost her time.

在本章前面的 ICMP 概述中，我将 IP 和 ICMP 之间的关系比作高管与行政助理之间的关系。许多高管看重一位好助理的特质之一，就是助理能够独立完成工作，而不会造成不必要的打扰。好助理应该为高管节省时间，而不是浪费她的时间。

As the assistant to IP, ICMP must similarly help IP function without taking up too much of its resources. Here, the resource being conserved is not so much time as bandwidth. ICMP messages are important, but must be considered part of the overhead of running a network. They carry no user data, so each one represents a small loss of overall end-user bandwidth on the network. For this reason, we want to send them only when necessary, and to carefully control the circumstances under which they are generated.

作为 IP 的助理，ICMP 同样必须在帮助 IP 运行的同时不占用过多资源。在这里，需要节约的资源与其说是时间，不如说是带宽。ICMP 报文虽然重要，但必须被视为运行网络的一部分开销。它们不携带用户数据，因此每一条 ICMP 报文都代表着网络整体最终用户带宽的一点点损失。出于这个原因，我们希望只在必要时才发送它们，并仔细控制生成它们的条件。

Administrative assistants have some serious advantages over networking protocols: common sense and experience. They usually know where the line is drawn between help and hindrance; computers don’t. To partially compensate, ICMP’s operation is guided by a set of conventions or rules for how messages are created and processed. For ICMPv4, these conventions are described in part in the defining RFC 792, but much more in RFC 1122, “Requirements for Internet Hosts—Communication Layers,” which provides specific information on implementing TCP/IP in host devices. In ICMPv6, the information related to ICMP implementation that appears in RFC 1122 has been largely incorporated into the main document that defines ICMPv6, RFC 2463.

行政助理相比网络协议拥有一些明显的优势：常识和经验。他们通常知道帮助与妨碍之间的界限在哪里；而计算机不知道。为了部分弥补这一点，ICMP 的运行受到一套关于如何创建和处理报文的约定或规则的指导。对于 ICMPv4，这些约定有一部分在定义标准 RFC 792 中进行了描述，但更多内容在 RFC 1122《Requirements for Internet Hosts—Communication Layers》（互联网主机要求——通信层）中描述，该文档提供了在主机设备中实现 TCP/IP 的具体信息。在 ICMPv6 中，RFC 1122 中与 ICMP 实现相关的信息已大部分被整合到定义 ICMPv6 的主文档 RFC 2463 中。

Most of the issues related to message generation have to do with error messages, not informational messages. The latter class of messages usually doesn’t cause problems because they are generated based on specific rules already established in the protocols that use them. For example, routers send Router Advertisement messages on a regular basis, and the routers make sure this is infrequent. They are also sent in response to Router Solicitation messages sent on occasion by hosts, and as long as a host doesn’t go haywire and start sending tons of Solicitations, there won’t be a problem. Even then, you can give a router enough smarts not to send Router Advertisements too often.

与报文生成有关的大多数问题都涉及差错报文，而不是信息报文。后一类报文通常不会引发问题，因为它们是基于使用这些报文的协议中已经确立的特定规则生成的。例如，路由器会定期发送路由器通告（Router Advertisement）报文，并且路由器会确保发送频率不高。它们也会作为对主机偶尔发送的路由器请求（Router Solicitation）报文的响应而发送，只要主机没有失控并开始发送大量请求报文，就不会有问题。即便如此，你也可以赋予路由器足够的智能，使其不会过于频繁地发送路由器通告报文。

### Limitations on ICMP Message Responses / 对 ICMP 报文响应的限制

The problem comes up with error messages specifically because they are sent in response to so many situations. Potentially, they may even be sent in response to each other. Without special care, loops or cascading message generation might occur. For example, consider a situation in which Device A encounters an error and sends an error report to Device B. Device B finds an error in Device A’s message and sends an error report back to Device A. This could result in billions of messages being sent back and forth, thereby clogging the network, until a human figures out what is wrong and fixes it.

差错报文之所以容易出问题，正是因为它们会被用来响应非常多的情况。潜在地，它们甚至可能相互响应。如果不加特别注意，就可能出现循环或级联式报文生成。例如，考虑这样一种情况：设备 A 遇到一个错误并向设备 B 发送了一份差错报告；设备 B 在设备 A 的报文中又发现了一个错误，并向设备 A 发回了一份差错报告。这可能导致数十亿条报文来回发送，从而堵塞网络，直到有人查出问题所在并将其修复。

To prevent such problems, an ICMP error message must not be generated in response to any of the following:

为了防止此类问题，在响应以下任何一种情况时，不得生成 ICMP 差错报文：

- **An ICMP Error Message** This prevents loops of the type just mentioned. Note, however, that an ICMP error message can be generated in response to an ICMP informational message.

- **ICMP 差错报文（An ICMP Error Message）** 这可以防止刚才提到的那种循环。不过请注意，可以针对 ICMP 信息报文生成 ICMP 差错报文。

- **A Broadcast or Multicast Datagram** What would happen if a datagram were broadcast to 5,000 hosts, and each of them found an error in it and tried to send a report back to the source? Something unpleasant!

- **广播或组播数据报（A Broadcast or Multicast Datagram）** 如果一个数据报被广播给 5,000 台主机，而每台主机都在其中发现了错误并试图向源端发回报告，会发生什么？那将是一场灾难！

- **IP Datagram Fragments Except the First** In many cases, the same situation that might cause a device to generate an error for one fragment would also apply to each successive one, causing unnecessary ICMP traffic. For this reason, when a datagram is fragmented, a device may send an error message only in response to a problem in the first fragment.

- **除第一个分片外的 IP 数据报分片（IP Datagram Fragments Except the First）** 在许多情况下，导致设备为某个分片生成错误的原因同样适用于后续的每一个分片，从而产生不必要的 ICMP 流量。出于这个原因，当一个数据报被分片时，设备只能针对第一个分片中的问题发送差错报文。

- **Datagrams with Non-Unicast Source Address** If a datagram’s source address doesn’t define a unique, unicast device address, an error message cannot be sent back to that source. This prevents ICMP messages from being broadcast, unicast, or sent to nonroutable special addresses such as the loopback address.

- **具有非单播源地址的数据报（Datagrams with Non-Unicast Source Address）** 如果数据报的源地址没有定义一个唯一的单播设备地址，就无法将差错报文发回给该源端。这可以防止 ICMP 报文被广播、错误地单播，或发送到诸如环回地址之类的不可路由特殊地址。

> **[Key Concept / 核心概念]** In order to prevent excessive numbers of ICMP messages from being sent on a network, a special set of rules governs when and how they may be created. Most of these are designed to eliminate situations in which very large numbers of ICMP error messages would be generated in response to certain occurrences.
>
> 为了防止在网络上发送过多的 ICMP 报文，一套特殊的规则规定了创建它们的时机和方式。其中大多数规则旨在消除针对某些事件生成大量 ICMP 差错报文的情况。

These rules apply to both ICMPv4 and ICMPv6, but in ICMPv6 there are a couple of special cases. In certain circumstances, an ICMPv6 Packet Too Big message may be sent to a multicast address, as this is required for Path MTU Discovery (described in Chapter 27) to work. Certain Parameter Problem messages may also be sent to multicast or broadcast addresses. Finally, in addition to the rules just mentioned, IPv6 implementations are specifically directed to limit the rate at which they send ICMPv6 messages overall.

这些规则同时适用于 ICMPv4 和 ICMPv6，但在 ICMPv6 中存在几个特殊情况。在某些情况下，ICMPv6 的“数据包过大”（Packet Too Big）报文可以发送到组播地址，因为这是路径 MTU 发现（见第 27 章）正常工作所必需的。某些“参数问题”（Parameter Problem）报文也可以发送到组播或广播地址。最后，除了上述规则外，IPv6 实现还被明确要求在整体上限制其发送 ICMPv6 报文的速率。

### ICMP Message Processing Conventions / ICMP 报文处理约定

Message processing generally takes place as described earlier in the section on ICMP general operation, with the ICMP message delivered either to the IP software or other protocol software implementation as required. What is done with the message usually depends on its type. Some messages are destined for only the IP software itself, but many are intended for the higher-layer protocol that generated the datagram that led to the error. In the next section, you will see that ICMP error messages include information that allows the upper-layer protocol to be extracted for the purpose of passing the message to the appropriate software layer.

报文处理通常按照前面“ICMP 常规操作”一节中描述的方式进行，ICMP 报文会根据需要被交付给 IP 软件或其他协议软件实现。对该报文执行什么操作通常取决于其类型。有些报文仅面向 IP 软件本身，但许多报文面向生成导致错误的那个数据报的更高层协议。在下一节中，你将看到 ICMP 差错报文包含的信息允许提取上层协议信息，以便将报文传递给相应的软件层。

In IPv6, the class of message (error or informational) can be determined from the Type value. This knowledge can then be used to guide processing of ICMP messages with unknown Type values. The rule is that ICMP error messages with unknown Type values must be passed to the appropriate upper-layer protocol. Informational messages with unknown Type values are discarded without taking action.

在 IPv6 中，可以根据 Type 值确定报文的类别（差错或信息）。随后可以利用这一信息来指导如何处理具有未知 Type 值的 ICMP 报文。其规则是：具有未知 Type 值的 ICMP 差错报文必须传递给相应的上层协议；具有未知 Type 值的 ICMP 信息报文则直接丢弃，不采取任何操作。

In addition to these general rules, there are specific rules put into place to guide the processing of some of the message types. I describe some of these conventions in the chapters that discuss individual ICMP messages.

除了这些通用规则之外，还制定了特定规则来指导某些报文类型的处理。我将在讨论各个具体 ICMP 报文的章节中介绍其中一些约定。

An important final point is that ICMP messages, especially error messages, are not considered binding on the device that processes them. To stick with the office analogy, they have the equivalent status in an office of only of an FYI memo, not an assignment. It is often the case that a device should take action upon processing an ICMP message, but the device is not required to. The exception, again, is when informational messages are used for specific purposes. For example, most of the messages that come in pairs are designed so that a Request results in the matching Reply and a Solicitation yields an Advertisement.

最后一个重要的要点是，ICMP 报文（尤其是差错报文）对处理它们的设备并不具有约束力。沿用前面的办公室类比，它们在办公室里的地位仅仅相当于一份“仅供参考（FYI）”的备忘录，而不是一项必须执行的任务。设备在处理 ICMP 报文后通常应该采取行动，但并非必须如此。同样，例外情况是信息报文被用于特定目的的时候。例如，大多数成对出现的报文都被设计为：收到 Request（请求）就会返回匹配的 Reply（应答），收到 Solicitation（请求）就会返回 Advertisement（通告）。

> **[Key Concept / 核心概念]** A device receiving an ICMP message is not required to take action unless a protocol using a message type dictates a specific response to a particular message type. In particular, devices are not mandated to perform any specific task when receiving an ICMP error message.
>
> 接收 ICMP 报文的设备无需强制采取行动，除非使用某种报文类型的协议明确规定了对该特定报文类型的响应方式。特别是，设备在收到 ICMP 差错报文时并没有被强制要求执行任何特定任务。

## ICMP Common Message Format and Data Encapsulation / ICMP 通用报文格式与数据封装

As you have seen so far in this chapter, ICMP is not so much a protocol that performs a specific function as a framework for the exchange of error reports and information. Since each of the message types is used for a different purpose, they differ in the types of information they contain. This means each ICMP message has a slightly different format. At the same time, however, ICMP message types also have a degree of commonality—a portion of each message is common between message types.

如本章前面所见，ICMP 与其说是一个执行特定功能的协议，不如说是一个用于交换差错报告和信息的框架。由于每种报文类型都用于不同的目的，它们所包含的信息类型也有所不同。这意味着每种 ICMP 报文的格式都略有差异。然而与此同时，各类 ICMP 报文也具有一定程度的共同点——每条报文中都有一部分是各报文类型所共有的。

### ICMP Common Message Format / ICMP 通用报文格式

You can think of the structure of an ICMP message as having a common part and a unique part. The common part consists of three fields that have the same size and same meaning in all ICMP messages (although the values in the fields aren’t the same for each ICMP message type). The unique part contains fields that are specific to each type of message.

你可以将 ICMP 报文的结构理解为由“通用部分”和“特有部分”组成。通用部分由三个字段组成，这三个字段在所有 ICMP 报文中都具有相同的大小和相同的含义（尽管对于每种 ICMP 报文类型，字段中的值各不相同）。特有部分则包含特定于每种报文类型的字段。

Interestingly, the common message format is basically the same for ICMPv4 and ICMPv6. It is described in Table 31-3 and illustrated in Figure 31-2.

有趣的是，ICMPv4 和 ICMPv6 的通用报文格式基本上是相同的。表 31-3 对其进行了说明，图 31-2 对其进行了展示。

![Table 31-3](images/table_31_3.png)

![Figure 31-2: ICMP common message format This overall, generic message format is used for both ICMPv4 and ICMPv6 message types. / 图 31-2：ICMP 通用报文格式 这种总体上的通用报文格式同时用于 ICMPv4 和 ICMPv6 的各类报文。](images/fig_31_2.png)

### Original Datagram Inclusion in ICMP Error Messages / ICMP 差错报文中包含原始数据报

The message body typically contains one or several fields that carry information of relevance to each specific type of ICMP message. All ICMP error messages include a portion of the original IP datagram that led to the ICMP error message. This aids in diagnosing the problem that caused the ICMP message to be generated, by allowing the error to be communicated to higher layers.

报文体通常包含一个或多个字段，用于携带与每种特定类型 ICMP 报文相关的信息。所有 ICMP 差错报文都会包含导致该 ICMP 差错报文的原始 IP 数据报的一部分。这有助于通过将错误传达给更高层来诊断导致生成该 ICMP 报文的问题。

The inclusion of original IP datagram information is done differently for the two ICMP versions:

两个 ICMP 版本在包含原始 IP 数据报信息的方式上有所不同：

- **ICMPv4 Error Messages** Each error message includes the full IP header and the first 8 bytes of the payload. Since the beginning of the payload will contain the encapsulated higher-layer header, the ICMP message also carries either the full UDP header or the first 8 bytes of the TCP header. In both cases, the source and destination port numbers are part of what is included. If the original header was a standard IP header with no options, the Message Body will therefore have a length of 28 bytes; if options are present, it will be larger.

- **ICMPv4 差错报文（ICMPv4 Error Messages）** 每条差错报文都包含完整的 IP 首部以及有效载荷的前 8 个字节。由于有效载荷的开头包含所封装的更高层协议首部，因此该 ICMP 报文还会携带完整的 UDP 首部或 TCP 首部的前 8 个字节。在这两种情况下，源端口号和目的端口号都在包含的范围内。因此，如果原始首部是不带选项的标准 IP 首部，则报文体（Message Body）的长度为 28 字节；如果存在选项，则会更长。

- **ICMPv6 Error Messages** Each error message includes as much of the IPv6 datagram as will fit without causing the size of the ICMPv6 error message (including its IP header encapsulation) to exceed the minimum IPv6 maximum transmission unit size, which is 1280 bytes. This provides additional information for diagnostic purposes when compared to ICMPv4, while ensuring that no ICMPv6 error messages will be too large for any physical network segment. The larger size of the included data allows the IPv6 extension headers to be included in the error message, since the error could be in one of those extension headers.

- **ICMPv6 差错报文（ICMPv6 Error Messages）** 每条差错报文都会尽可能多地包含原始 IPv6 数据报的内容，前提是不导致该 ICMPv6 差错报文（包括其 IP 首部封装）的总大小超过 IPv6 最小最大传输单元（MTU）大小，即 1280 字节。与 ICMPv4 相比，这为诊断提供了更多信息，同时确保没有任何 ICMPv6 差错报文会因过大而无法通过任何物理网段。所包含数据的更大容量使得 IPv6 扩展首部也能被包含在差错报文中，因为错误可能正出现在某个扩展首部之中。

> **[Note / 注意]** Remember that in IPv6, routers cannot fragment IP datagrams; any datagram that is oversized for an underlying physical network is dropped. ICMPv6 is thus designed to ensure that this does not happen by not creating ICMPv6 datagrams over the universal IPv6 MTU size of 1280.
>
> 请记住，在 IPv6 中，路由器不能对 IP 数据报进行分片；任何超过底层物理网络承载能力的大数据报都会被丢弃。因此，ICMPv6 被设计为绝不创建超过通用 IPv6 MTU 大小（1280 字节）的 ICMPv6 数据报，以确保不会发生这种情况。

> **[Key Concept / 核心概念]** Each kind of ICMP message contains data unique to that message type, but all messages are structured according to a common ICMP message format. ICMP error messages always include in their message body field some portion of the original IP datagram that resulted in the error being generated.
>
> 每种 ICMP 报文都包含特定于该报文类型的数据，但所有报文都按照通用的 ICMP 报文格式来组织。ICMP 差错报文的报文体字段中总是包含导致生成该错误的原始 IP 数据报的一部分。

### ICMP Data Encapsulation / ICMP 数据封装

After an ICMP message is formatted, it is encapsulated in an IP datagram like any other IP message. This is why some people believe ICMP is architecturally a higher layer than IP, though as I discussed earlier, it is really more of a special case. You can also see that when an ICMP error message is generated, we end up with the original IP header and part or all of the payload, encapsulated in the ICMP message, which in turn is encapsulated within a new IP header that will be sent back as an error report, usually to the device that sent the original IP message.

ICMP 报文格式化完成后，会像其他任何 IP 报文一样被封装在 IP 数据报中。这就是为什么有些人认为从体系结构上讲 ICMP 是位于 IP 之上的更高层，尽管正如我前面所讨论的，它实际上更像是一种特例。你还可以看到，当生成一条 ICMP 差错报文时，最终得到的是：原始 IP 首部以及部分或全部有效载荷被封装在 ICMP 报文中，而该 ICMP 报文又被封装在一个新的 IP 首部内，并作为差错报告发回（通常发回给发送原始 IP 报文的设备）。

# Chapter 32: ICMPv4 Error Message Types and Formats / 第 32 章：ICMPv4 差错报文类型与格式

Routers and hosts use Internet Control Message Protocol (ICMP) error messages to tell a device that sent a datagram about problems that were encountered during delivery. The original ICMP version 4 (ICMPv4) defined five different error messages, which are all described in the original ICMP standard, RFC 792. These are some of the most important ICMP messages. They provide critical feedback about error conditions and may help a transmitting device take corrective action to ensure reliable and efficient datagram delivery.

路由器和主机使用互联网控制报文协议（ICMP）差错报文，向发送数据报的设备通报在传输过程中遇到的问题。最初的 ICMP 第 4 版（ICMPv4）定义了五种不同的差错报文，它们全部在最初的 ICMP 标准 RFC 792 中进行了描述。这些是最重要的 ICMP 报文之一。它们提供有关差错情况的关键反馈，并可能帮助发送设备采取纠正措施，以确保数据报可靠且高效地传输。

In this first of four chapters on specific ICMP types, I look at the ICMPv4 error messages. I begin with Destination Unreachable messages, which are sent due to datagram delivery failures, and Source Quench messages, which are used to tell a device to slow down the rate at which it sends datagrams. Next, I describe Time Exceeded messages, which are sent when a datagram has been traveling the network too long or takes too long to be reassembled from fragments, and Redirect messages, which let a router provide feedback about better routes to a host. Finally, I discuss Parameter Problem messages, which are generic messages used for problems not covered by other ICMP error messages.

在专门介绍特定 ICMP 类型的四章中的这一首章里，我将重点探讨 ICMPv4 差错报文。我首先介绍因数据报传输失败而发送的“目的地不可达（Destination Unreachable）”报文，以及用于告知设备降低数据报发送速率的“源抑制（Source Quench）”报文。接下来，我将描述当数据报在网络中传输时间过长或分片重组耗时过长时发送的“超时（Time Exceeded）”报文，以及让路由器能够向主机反馈更优路由的“重定向（Redirect）”报文。最后，我将讨论“参数问题（Parameter Problem）”报文，这是一种通用报文，用于处理其他 ICMP 差错报文未涵盖的问题。

## ICMPv4 Destination Unreachable Messages / ICMPv4 目的地不可达报文

Since the Internet Protocol (IP) is an unreliable protocol, there are no guarantees that a datagram sent by one device to another will ever actually get there. The internetwork of hosts and routers will make a best effort to deliver the datagram, but it may not get where it needs to for any number of reasons. Devices on an IP network understand that and are designed accordingly. IP software never assumes its datagrams will always be received, and higher-layer protocols like the Transmission Control Protocol (TCP) take care of providing reliability and acknowledgments of received data for applications that need these features.

由于互联网协议（IP）是一种不可靠的协议，一台设备发送给另一台设备的数据报并不能保证一定能够到达目的地。由主机和路由器组成的互联网会尽最大努力交付该数据报，但由于种种原因，它可能无法到达目的地。IP 网络上的设备理解这一点，并相应地进行了设计。IP 软件从不假设其数据报总能被接收，而像传输控制协议（TCP）这样的高层协议则负责为需要这些功能的应用程序提供可靠性和已接收数据的确认机制。

This setup, with higher layers handling failed deliveries, is sufficient in some cases. For example, suppose Device A tries to send to Device B, but a router near Device B is overloaded, so it drops the datagram. In this case, the problem is likely intermittent, so Device A can retransmit and eventually reach Device B. But what about a situation where a device is trying to send to an IP address that doesn’t exist, or a problem with routing that isn’t easily corrected? Having the source just continually retry in this case would be inefficient, to say the least.

这种由高层处理交付失败的机制在某些情况下是足够的。例如，假设设备 A 试图向设备 B 发送数据，但设备 B 附近的一台路由器过载，因而丢弃了该数据报。在这种情况下，问题很可能是间歇性的，因此设备 A 可以重传并最终到达设备 B。但是，如果一台设备试图向一个不存在的 IP 地址发送数据，或者出现了一个不易纠正的路由问题，情况又会怎样呢？在这种情况下，让源设备只是不断地重试，至少可以说效率极其低下。

IP is designed to allow IP datagram deliveries to fail, and we should take any such failures seriously. What we really need is a feedback mechanism that can tell a source device that something improper is happening and why. In IP version 4 (IPv4), this service is provided through the transmission of Destination Unreachable ICMP messages. When a source node receives one of these messages, it knows there was a problem sending a datagram, and can then decide what action, if any, it wants to take. Like all ICMP error messages, Destination Unreachable messages include a portion of the datagram that could not be delivered, which helps the recipient of the error figure out what the problem is.

IP 的设计允许 IP 数据报交付失败，而我们应当认真对待任何此类失败。我们真正需要的是一个反馈机制，能够告知源设备发生了异常情况以及原因。在 IP 第 4 版（IPv4）中，这一服务是通过发送 ICMP 目的地不可达（Destination Unreachable）报文来提供的。当源节点收到这些报文之一时，它就知道发送数据报时出现了问题，然后可以决定是否采取行动以及采取什么行动。与所有 ICMP 差错报文一样，目的地不可达报文包含未能交付的数据报的一部分，这有助于差错报文的接收方查明问题所在。

### ICMPv4 Destination Unreachable Message Format / ICMPv4 目的地不可达报文格式

Table 32-1 and Figure 32-1 show the specific format for ICMPv4 Destination Unreachable messages.

表 32-1 和图 32-1 展示了 ICMPv4 目的地不可达报文的具体格式。

![Table 32-1](images/table_32_1.png)

![Figure 32-1: ICMPv4 Destination Unreachable message format / 图 32-1：ICMPv4 目的地不可达报文格式](images/fig_32_1.png)

### ICMPv4 Destination Unreachable Message Subtypes / ICMPv4 目的地不可达报文子类型

There are many different reasons why it may not be possible for a datagram to reach its destination. Some of these may be due to erroneous parameters (like the invalid IP address example mentioned earlier). A router might have a problem reaching a particular network for whatever reason. There can also be other more esoteric reasons related to why a datagram cannot be delivered.

数据报无法到达目的地可能有很多不同的原因。其中一些可能是由于参数错误（例如前面提到的无效 IP 地址示例）。路由器可能出于某种原因无法到达某个特定网络。此外，还可能存在其他较为生僻的原因导致数据报无法交付。

For this reason, the ICMPv4 Destination Unreachable message type can be considered as a class of related error messages. The receipt of a Destination Unreachable message tells a device that the datagram it sent couldn’t be delivered, and the Code field in the ICMP header indicates the reason for the nondelivery. Table 32-2 shows the different Code values, corresponding message subtypes, and a brief explanation of each.

因此，ICMPv4 目的地不可达报文类型可以被视为一类相关的差错报文。收到目的地不可达报文会告知设备其发送的数据报无法交付，而 ICMP 报头中的 Code（代码）字段则指明了无法交付的原因。表 32-2 列出了不同的 Code 值、对应的报文子类型以及各自的简要说明。

![Table 32-2](images/table_32_2.png)

![Table 32-2 (continued)](images/table_32_2_cont.png)

As you can see in Table 32-2, not all of these codes are actively used at this time. For example, code 8 is obsolete and code 0 is used instead of 6. Also, some of the higher numbers related to the Type of Service field aren’t actively used because Type of Service isn’t actively used.

正如你在表 32-2 中所看到的，目前并非所有这些代码都在实际使用中。例如，代码 8 已废弃，并且现在使用代码 0 替代代码 6。此外，一些与 Type of Service（服务类型）字段相关的较大编号也不再活跃使用，因为服务类型字段本身并未被广泛使用。

> **KEY CONCEPT / 核心概念**
>
> ICMPv4 Destination Unreachable messages are used to inform a sending device of a failure to deliver an IP datagram. The message’s Code field provides information about the nature of the delivery problem.
>
> ICMPv4 目的地不可达报文用于通知发送设备某个 IP 数据报交付失败。报文中的 Code（代码）字段提供了有关该交付问题性质的信息。

### Interpretation of Destination Unreachable Messages / 目的地不可达报文的解读

It’s important to remember that just as IP is a best effort, the reporting of unreachable destinations using ICMP is also a best effort. Realize that these ICMP messages are themselves carried in IP datagrams. More than that, however, remember that there may be problems that prevent a router from detecting failure of delivery of an ICMP message, such as a low-level hardware problem. A router could, theoretically, also be precluded from sending an ICMP message even when failure of delivery is detected for whatever reason.

必须记住，正如 IP 是尽最大努力交付的一样，使用 ICMP 报告不可达目的地也是尽最大努力的。要知道，这些 ICMP 报文自身也是封装在 IP 数据报中传输的。不仅如此，还请记住可能存在一些问题（例如底层硬件故障）会阻止路由器检测到 ICMP 报文的交付失败。从理论上讲，即使出于某种原因检测到了交付失败，路由器也可能被阻止发送 ICMP 报文。

For this reason, the sending of Destination Unreachable messages should be considered supplemental. There is no guarantee that every problem sending a datagram will result in a corresponding ICMP message. No device should count on receiving an ICMP Destination Unreachable for a failed delivery any more than it counts on the delivery in the first place. This is why the higher-layer mechanisms mentioned at the start of this discussion are still important.

因此，目的地不可达报文的发送应当被视为一种补充机制。不能保证每次发送数据报出现问题时都会产生相应的 ICMP 报文。任何设备都不应指望在交付失败时一定能收到 ICMP 目的地不可达报文，正如它最初也不能指望数据报一定能交付成功一样。这就是为什么在本节开头提到的高层机制仍然至关重要的原因。

## ICMPv4 Source Quench Messages / ICMPv4 源抑制报文

When a source device sends out a datagram, it will travel across the internetwork and eventually arrive at its intended destination (at least, that’s what we hope will happen). At that point, it is up to the destination device to process the datagram by examining it and determining which higher-layer software process to hand the datagram.

当源设备发出一个数据报时，它会穿越互联网并最终到达预期的目的地（至少我们希望如此）。此时，由目的设备负责处理该数据报：检查报头内容，并决定将该数据报交给哪个高层软件进程。

If a destination device is receiving datagrams at a relatively slow rate, it may be able to process each datagram on the fly as it is received. However, datagram receipt in a typical internetwork can tend to be uneven or bursty, with alternating higher and lower rates of traffic. To allow for times when datagrams are arriving faster than they can be processed, each device has a buffer where it can temporarily hold datagrams it has received until it has a chance to deal with them.

如果目的设备接收数据报的速率相对较慢，它可能能够在收到每个数据报时即时处理。然而，在典型的互联网中，数据报的到达往往是不均匀或突发性的，流量速率会高低交替。为了应对数据报到达速度快于处理速度的情况，每台设备都有一个缓冲区，用于暂时存放接收到的数据报，直到设备有机会处理它们。

However, this buffer is itself limited in size. Assuming the device has been properly designed, the buffer may be sufficient to smooth out high-traffic and low-traffic periods most of the time. Certain situations can still arise in which traffic is received so rapidly that the buffer fills up entirely. Some examples of scenarios in which this might happen include the following:

然而，这个缓冲区本身的大小是有限的。假设设备设计合理，缓冲区在大多数情况下可能足以平滑高流量和低流量时段之间的波动。但在某些情况下，流量到达得实在太快，缓冲区仍可能会被完全填满。可能发生这种情况的一些示例场景包括：

- A single destination is overwhelmed by datagrams from many sources, such as a popular website being swamped by HTTP requests.
  单个目的设备被来自众多源设备的数据报淹没，例如一个热门网站被大量 HTTP 请求冲垮。
- Device A and Device B are exchanging information, but Device A is a much faster computer than Device B, and can generate outgoing and process incoming datagrams much faster than Device B can.
  设备 A 和设备 B 正在交换信息，但设备 A 的计算速度远快于设备 B，其生成发往外部的数据报以及处理传入数据报的速度都远远超过设备 B。
- A router receives a large number of datagrams over a high-speed link that it needs to forward over a low-speed link; they start to pile up while waiting to be sent over the slow link.
  一台路由器通过高速链路接收了大量数据报，而它需要将这些数据报通过低速链路转发出去；数据报在等待通过慢速链路发送时开始堆积。
- A hardware failure or other situation causes datagrams to sit at a device unprocessed.
  硬件故障或其他情况导致数据报滞留在设备中而未被处理。

A device that continues to receive datagrams when it has no more buffer space is forced to discard them and is said to be congested. A source that has its datagram discarded due to congestion won’t have any way of knowing this, since IP itself is unreliable and unacknowledged. Therefore, while it is possible to simply allow higher-layer protocols to detect the dropped datagrams and generate replacements, it makes a lot more sense to have the congested device provide feedback to the sources by telling them that it is overloaded.

当设备没有多余的缓冲区空间却仍继续接收数据报时，它会被迫丢弃这些数据报，此时称该设备处于拥塞（congested）状态。由于 IP 本身是不可靠且无确认的，因拥塞而被丢弃数据报的源设备无从得知这一情况。因此，虽然也可以仅仅依赖高层协议去检测丢弃的数据报并重新生成替换报文，但让发生拥塞的设备直接向源设备反馈自身过载的情况要合理得多。

In IPv4, a device that is forced to drop datagrams due to congestion provides feedback to the sources that overwhelmed it by sending them ICMPv4 Source Quench messages. Just as you use water to quench a fire, a Source Quench message is a signal that attempts to quench a source device that is sending too fast. In other words, it’s a polite way for one IP device to tell another, “Slow down!” When a device receives one of these messages, it knows it needs to reduce the speed at which it is sending datagrams to the device that sent it.

在 IPv4 中，因拥塞而被迫丢弃数据报的设备会向使其过载的源设备发送 ICMPv4 源抑制（Source Quench）报文以提供反馈。正如你用水扑灭（quench）火焰一样，源抑制报文是一种试图“抑制”发送过快的源设备的信号。换句话说，这是一台 IP 设备礼貌地告诉另一台设备“慢一点！”的方式。当设备收到此类报文时，它就知道需要降低向该报文发送方发送数据报的速度。

### ICMPv4 Source Quench Message Format / ICMPv4 源抑制报文格式

Table 32-3 and Figure 32-2 show the specific format for ICMPv4 Source Quench messages.

表 32-3 和图 32-2 展示了 ICMPv4 源抑制报文的具体格式。

![Table 32-3](images/table_32_3.png)

![Figure 32-2: ICMPv4 Source Quench message format / 图 32-2：ICMPv4 源抑制报文格式](images/fig_32_2.png)

### Problems with Source Quench Messages / 源抑制报文存在的问题

What’s interesting about the Source Quench format is that it is basically a null message. It tells the source that the destination is congested but provides no specific information about that situation, nor does it specify what exactly the destination wants the source to do other than cut back on its transmission rate in some way. There is also no method for the destination to signal a source that it is no longer congested, and that the source should resume its prior sending rate. This means the response to a Source Quench message is left up to the device that receives it. Usually, a device will cut back its transmission rate until it no longer receives the messages, and then it may try to slowly increase the rate again.

源抑制报文格式的有趣之处在于，它本质上是一个空信息报文。它告诉源设备目的地发生了拥塞，但没有提供关于拥塞状况的任何具体信息，除了要求源设备以某种方式降低发送速率外，也没有指明目的地究竟希望源设备怎么做。此外，也没有任何方法能让目的地通知源设备自己不再拥塞、源设备可以恢复先前的发送速率。这意味着对源抑制报文的响应完全由接收该报文的设备自行决定。通常，设备会降低传输速率，直到不再收到此类报文为止，然后可能会尝试慢慢地再次提高速率。

In a similar manner, there are no rules about when and how a device generates Source Quench messages in the first place. A common convention is that one message is generated for each dropped datagram. However, more intelligent algorithms may be employed, especially on higher-end routers, to predict when the device’s buffer will be filled and preemptively quench certain sources that are sending too quickly. Devices may also decide whether to quench all sources when they become busy, or only certain ones. As with other ICMP error messages, a device cannot count on a Source Quench message being sent when a busy device discards one of its datagrams.

同样地，对于设备最初应当在何时以及如何生成源抑制报文，也没有统一的规定。一种常见惯例是每丢弃一个数据报就生成一个源抑制报文。不过，尤其是在较高端的路由器上，可能会采用更智能的算法来预测设备缓冲区何时会填满，并提前抑制某些发送过快的源设备。设备还可以决定在繁忙时是抑制所有源设备，还是仅抑制特定的源设备。与其他 ICMP 差错报文一样，当繁忙的设备丢弃了某个数据报时，源设备不能指望对方一定会发送源抑制报文。

The lack of information communicated in Source Quench messages makes them a rather crude tool for managing congestion. In general terms, the process of regulating the sending of messages between two devices is called flow control, and this is usually a function of the transport layer. TCP actually has a flow control mechanism (discussed in Chapter 49) that is far superior to the use of ICMP Source Quench messages.

源抑制报文所能传达的信息过于匮乏，这使其成为一种相当粗糙的拥塞管理工具。广义而言，调节两台设备之间报文发送速率的过程称为流量控制（flow control），这通常是传输层的功能。实际上，TCP 拥有一套流量控制机制（将在第 49 章讨论），远比使用 ICMP 源抑制报文优越得多。

Another issue with Source Quench messages is that they can be abused. Transmission of these messages by a malicious user can cause a host to be slowed down when there is no valid reason. This security issue, combined with the superiority of the TCP method for flow control, has caused the use of Source Quench messages to largely fall out of favor.

源抑制报文的另一个问题是它可能被滥用。恶意用户发送这些报文，可以在没有任何正当理由的情况下迫使某台主机减速。这一安全问题，加上 TCP 流量控制方法的优越性，导致源抑制报文的使用已基本不受青睐。

> **KEY CONCEPT / 核心概念**
>
> ICMPv4 Source Quench messages are sent by a device to request that another reduce the rate at which it is sending datagrams. The messages are a rather crude method of flow control compared to more capable mechanisms such as those provided by TCP.
>
> ICMPv4 源抑制报文由一台设备发送，以请求另一台设备降低其发送数据报的速率。与 TCP 等提供的更强大机制相比，这种报文是一种相当粗糙的流量控制方法。

## ICMPv4 Time Exceeded Messages / ICMPv4 超时报文

Large IP internetworks can have thousands of interconnected routers that pass datagrams between devices on various networks. In large internetworks, the topology of connections between routes can become complex, which makes routing more difficult. Routing protocols will normally allow routers to find the best routes between networks, but in some situations, an inefficient route might be selected for a datagram. In the worst case, a router loop may occur. An example of this situation is where Router A thinks datagrams intended for Network X should next go to Router B, which thinks they should go to Router C, which thinks they need to go to Router A. (See the ICMPv6 Time Exceeded Message description in Chapter 34 for an illustration of a router loop.)

大型 IP 互联网可能包含数千台相互连接的路由器，在各个网络上的设备之间传递数据报。在大型互联网中，路由之间的连接拓扑可能会变得十分复杂，从而增加了路由的难度。路由协议通常能让路由器找到网络之间的最佳路由，但在某些情况下，可能会为数据报选择一条低效的路由。在最坏的情况下，可能会出现路由环路（router loop）。例如：路由器 A 认为发往网络 X 的数据报下一步应该发给路由器 B，路由器 B 认为应该发给路由器 C，而路由器 C 又认为需要发回给路由器 A。（关于路由环路的图示，请参阅第 34 章中对 ICMPv6 超时报文的描述。）

If a loop like this occurred, datagrams for Network X that were entering this part of the internetwork would circle forever, chewing up bandwidth and eventually leading to the network being unusable. As insurance against this occurrence, each IP datagram includes in its header a Time to Live (TTL) field. This field was originally intended to limit the maximum time (in seconds) that a datagram could be on the internetwork, but now limits the life of a datagram by limiting the number of times the datagram can be passed from one device to the next. The TTL is set to a value by the source that represents the maximum number of hops it wants for the datagram. Each router decrements the value; if it ever reaches zero, the datagram is said to have expired and is discarded.

如果发生这样的环路，进入互联网这一部分且目的地为网络 X 的数据报将永远绕圈打转，耗尽带宽并最终导致网络无法使用。作为防止此类情况发生的保险措施，每个 IP 数据报的报头中都包含一个生存时间（Time to Live，TTL）字段。该字段最初旨在限制数据报在互联网上停留的最长时间（以秒为单位），但现在改为通过限制数据报从一台设备传递到下一台设备的次数来限制其生存周期。TTL 由源设备设置为一个数值，代表它允许该数据报经过的最大跳数。每台路由器都会将该值减 1；如果该值减至 0，则称数据报已过期并会被丢弃。

When a datagram is dropped due to expiration of the TTL field, the device that dropped the datagram will inform the source of this occurrence by sending it an ICMPv4 Time Exceeded message, as shown in Figure 32-3. Receipt of this message indicates to the original sending device that there is a routing problem when sending to that particular destination, or that it set the TTL field value too low in the first place. As with all ICMP messages, the device receiving it must decide whether and how to respond to receipt of the message. For example, it may first try to resend the datagram with a higher TTL value.

当数据报因 TTL 字段过期而被丢弃时，丢弃该数据报的设备会向源设备发送一条 ICMPv4 超时（Time Exceeded）报文来通报此事，如图 32-3 所示。收到该报文会向原始发送设备表明，在发往该特定目的地时存在路由问题，或者它最初将 TTL 字段值设置得过低。与所有 ICMP 报文一样，接收设备必须自行决定是否以及如何对该报文作出响应。例如，它可能会先尝试使用更高的 TTL 值重发该数据报。

![Figure 32-3: Expiration of an IP datagram and Time Exceeded message generation In this example, Device A sends an IP datagram to Device B, which has a Time to Live (TTL) field value of only 4 (perhaps not realizing that Device B is seven hops away). On the fourth, hop the datagram reaches Router R4, which decrements its TTL field to 0 and then drops it as it expires. Router R4 then sends an ICMP Time Exceeded message back to Device A. / 图 32-3：IP 数据报过期与超时报文的生成 在此示例中，设备 A 向设备 B 发送一个 IP 数据报，其生存时间（TTL）字段值仅为 4（也许没有意识到设备 B 相距七跳）。在第四跳时，数据报到达路由器 R4，R4 将其 TTL 字段减至 0，随后因过期而将其丢弃。路由器 R4 接着向设备 A 发回一条 ICMP 超时报文。](images/fig_32_3.png)

There is another time expiration situation where ICMP Time Exceeded messages are used. When an IP message is broken into fragments, the destination device is charged with reassembling them into the original message. One or more fragments may not make it to the destination, so to prevent the device from waiting forever, it sets a timer when the first fragment arrives. If this timer expires before the others are received, the device gives up on this message. The fragments are discarded, and a Time Exceeded message is generated.

还有另一种时间过期的情况也会使用 ICMP 超时报文。当一个 IP 报文被拆分为分片（fragments）时，目的设备负责将这些分片重新组装成原始报文。由于一个或多个分片可能无法到达目的地，为了防止设备无限期地等待下去，它会在第一个分片到达时启动一个计时器。如果在收到其余分片之前该计时器就已超时，设备就会放弃该报文，丢弃已收到的分片，并生成一条超时报文。

### ICMPv4 Time Exceeded Message Format / ICMPv4 超时报文格式

Table 32-4 and Figure 32-4 show the specific format for ICMPv4 Time Exceeded messages.

表 32-4 和图 32-4 展示了 ICMPv4 超时报文的具体格式。

![Table 32-4](images/table_32_4.png)

![Figure 32-4: ICMPv4 Time Exceeded message format / 图 32-4：ICMPv4 超时报文格式](images/fig_32_4.png)

### Applications of Time Exceeded Messages / 超时报文的实际应用

ICMP Time Exceeded messages are usually sent in response to the two conditions described in Table 32-4: TTL or reassembly timer expiration. Generally, routers generate TTL expiration messages as they try to route a datagram, while end hosts indicate reassembly violations. However, there is actually a very clever application of these messages that has nothing to do with reporting errors at all.

ICMP 超时报文通常是针对表 32-4 中描述的两种情况发送的：TTL 过期或重组计时器过期。一般来说，路由器在尝试路由数据报时生成 TTL 过期报文，而终端主机则报告重组超时。不过，实际上这些报文还有一个非常巧妙的应用，与报告差错完全无关。

The TCP/IP traceroute (or tracert) utility is used to show the sequence of devices over which a datagram is passed on a particular route between a source and destination. The traceroute utility also shows the amount of time it takes for a datagram to reach each hop in that route. This utility was originally implemented using Time Exceeded messages by sending datagrams with successively higher TTL values.

TCP/IP 中的 `traceroute`（或 `tracert`）实用程序用于显示数据报在源和目的地之间的特定路由上所经过的设备序列。`traceroute` 实用程序还会显示数据报到达该路由中每一跳所花费的时间。该实用程序最初就是利用超时报文实现的，其方法是发送 TTL 值逐次递增的数据报。

First, a dummy datagram is sent with a TTL value of 1, causing the first hop in the route to discard the datagram and send back an ICMP Time Exceeded message; the time elapsed for this could then be measured. Then, a second datagram is sent with a TTL value of 2. This causes the second device in the route to report back a Time Exceeded message, and so on. By continuing to increase the TTL value you can get reports back from each hop in the route. See Chapter 88 for more details on traceroute’s operation.

首先，发送一个 TTL 值为 1 的虚拟数据报，这会导致路由中的第一跳丢弃该数据报并发回一条 ICMP 超时报文，从而可以测量这一过程耗费的时间。接着，发送第二个 TTL 值为 2 的数据报，这会导致路由中的第二台设备发回超时报文，以此类推。通过不断增加 TTL 值，你就能从路由中的每一跳获得反馈报告。有关 `traceroute` 工作原理的更多详情，请参阅第 88 章。

> **KEY CONCEPT / 核心概念**
>
> ICMPv4 Time Exceeded messages are sent in two different time-related circumstances. The first is if a datagram’s Time to Live (TTL) field is reduced to zero, causing it to expire and the datagram to be dropped. The second is when all the pieces of a fragmented message are not received before the expiration of the recipient’s reassembly timer.
>
> ICMPv4 超时报文在两种不同的时间相关情形下发送。第一种是数据报的生存时间（TTL）字段减至零，导致其过期并被丢弃；第二种是在接收方的重组计时器过期之前，未能收到一个分片报文的全部片段。

## ICMPv4 Redirect Messages / ICMPv4 重定向报文

Every device on an internetwork needs to be able to send to every other device. If hosts were responsible for determining the routes to each possible destination, each host would need to maintain an extensive set of routing information. Since there are so many hosts on an internetwork, this would be a very time-consuming and maintenance-intensive situation.

互联网上的每台设备都需要能够向其他任何设备发送数据。如果由主机来负责确定通往每个可能目的地的路由，那么每台主机都需要维护一套极其庞大的路由信息。由于互联网上的主机数量众多，这将是一个非常耗时且维护成本极高的局面。

Instead, IP internetworks are designed around a fundamental design decision: Routers are responsible for determining routes and maintaining routing information. Hosts determine only when they need a datagram routed, and then hand the datagram off to a local router to be sent where it needs to go. I discuss this in more detail in my overview of IP routing concepts (see Chapter 23).

相反，IP 互联网是围绕一个基本设计决策构建的：由路由器负责确定路由并维护路由信息；主机只需判断何时需要对数据报进行路由，然后将数据报交给本地路由器，由其发送到目的地。我在 IP 路由概念概述（请参阅第 23 章）中对此进行了更详细的讨论。

Since most hosts do not maintain routing information, they must rely on routers to know about routes and where to send datagrams intended for different destinations. Typically, a host on an IP network will start out with a routing table that basically tells it to send everything not on the local network to a single default router, which will then figure out what to do with it. Obviously, if there is only one router on the network, the host will use that as the default router for all nonlocal traffic. However, if there are two or more routers, sending all datagrams to just one router may not make sense. It is possible that a host could be manually configured to know which router to use for which destinations, but another mechanism in IP can allow a host to learn this automatically.

由于大多数主机不维护路由信息，它们必须依赖路由器来了解路由以及如何转发发往不同目的地的数据报。通常，IP 网络上的主机在启动时会拥有一张路由表，该表基本上只指示它将所有不在本地网络上的流量发送到一台单一的默认路由器，再由该路由器决定如何处理。显然，如果网络上只有一台路由器，主机就会将其作为所有非本地流量的默认路由器。然而，如果网络上有两台或更多路由器，把所有数据报都只发给一台路由器可能就不太合理了。虽然可以通过手动配置让主机知道前往哪些目的地该使用哪台路由器，但 IP 中还有另一种机制可以让主机自动学习这一点。

Consider a Network N1 that contains a number of hosts (H1, H2, and so on) and two routers, R1 and R2. Host H1 has been configured to send all datagrams to Router R1, as its default router. Suppose it wants to send a datagram to a device on Network N2. However, Network N2 is most directly connected to Network N1 using Router R2, not R1. The datagram will first be sent to Router R1, which will look in its routing table and see that datagrams for Network N2 need to be sent through Router R2. “But wait,” R1 says. “R2 is on the local network, and H1 is on the local network—so why am I needed as a middleman? H1 should just send datagrams for N2 directly to R2 and leave me out of it.”

设想一个包含若干主机（H1、H2 等）和两台路由器（R1 与 R2）的网络 N1。主机 H1 被配置为将所有数据报发送到作为其默认路由器的路由器 R1。假设它想向网络 N2 上的某台设备发送一个数据报，然而网络 N2 是通过路由器 R2 而非 R1 最直接地连接到网络 N1 的。该数据报首先会被发送到路由器 R1，R1 查看自己的路由表后会发现发往网络 N2 的数据报需要经由路由器 R2 转发。“可是等一下，”R1 心想，“R2 在本地网络上，H1 也在本地网络上——那为什么还需要我这个中间人呢？H1 完全应该把发往 N2 的数据报直接发给 R2，把我撇开。”

In this situation, Router R1 will send an ICMPv4 Redirect message back to Host H1, telling it that in the future, it should send this type of datagram directly to Router R2. This situation is shown in Figure 32-5. Router R1 will also forward the datagram to Router R2 for delivery, since there is no reason to drop the datagram. Thus, despite usually being grouped along with true ICMP error messages, Redirect messages are really arguably not error messages at all. They represent a situation in which only inefficiency exists, not outright error. (In fact, in ICMPv6, they have been reclassified.)

在这种情况下，路由器 R1 会向主机 H1 发回一条 ICMPv4 重定向（Redirect）报文，告诉它今后应将此类数据报直接发送给路由器 R2。这一情景如图 32-5 所示。同时，路由器 R1 仍会将该数据报转发给路由器 R2 以完成交付，因为没有任何理由丢弃它。因此，尽管重定向报文通常与真正的 ICMP 差错报文归为一类，但严格来说它们其实根本不算差错报文。它们只代表存在效率低下的情况，而非彻底的错误。（事实上，在 ICMPv6 中，它们已被重新分类。）

### ICMPv4 Redirect Message Format / ICMPv4 重定向报文格式

Table 32-5 and Figure 32-6 show the specific format for ICMPv4 Redirect messages.

表 32-5 和图 32-6 展示了 ICMPv4 重定向报文的具体格式。

![Figure 32-5: Host redirection using an ICMP Redirect message In this example, Host H1 sends to Router R1 a datagram destined for Network N2. However, Router R1 notices that Router R2 is on the same network and is a more direct route to Network N2. It forwards the datagram on to Router R2, but also sends an ICMP Redirect message back to Host H1 to tell it to use Router R2 next time. / 图 32-5：使用 ICMP 重定向报文进行主机重定向 在此示例中，主机 H1 向路由器 R1 发送一个目的地为网络 N2 的数据报。然而，路由器 R1 注意到路由器 R2 位于同一网络上，且是通往网络 N2 更直接的路由。于是 R1 将数据报转发给路由器 R2，同时也向主机 H1 发回一条 ICMP 重定向报文，指示它下次直接使用路由器 R2。](images/fig_32_5.png)

![Table 32-5](images/table_32_5.png)

![Figure 32-6: ICMPv4 Redirect message format / 图 32-6：ICMPv4 重定向报文格式](images/fig_32_6.png)

### Redirect Message Interpretation Codes / 重定向报文解读代码

When a Redirect message is received back by a device, it inspects the included portion of the original datagram. Since this contains the original destination address of the redirected target device, this tells the original sender which addresses should be redirected in the future. The Internet Address field tells it which router it should use for subsequent datagrams. The Code field tells the sender how broadly to interpret the redirection. There are four different Code values, as shown in Table 32-6.

当设备收到发回的重定向报文时，它会检查报文中包含的原始数据报部分。由于其中含有被重定向目标设备的原始目的地址，这便告知原始发送方今后应对哪些地址执行重定向。Internet Address（互联网地址）字段告知它在后续数据报中应当使用哪台路由器。Code（代码）字段则告诉发送方该重定向的适用范围有多广。如表 32-6 所示，共有四种不同的 Code 值。

![Table 32-6](images/table_32_6.png)

> **NOTE / 注意**
>
> One problem with Redirects for whole networks is that the network specification may be ambiguous in an environment where subnetting or classless addressing is used. For this reason, the use of Code values 0 and 2 was prohibited by RFC 1812; the values are considered obsolete on the modern Internet.
>
> 针对整个网络进行重定向存在一个问题：在使用子网划分或无类编址的环境中，网络规格的界定可能会产生歧义。因此，RFC 1812 禁止使用代码值 0 和 2；这两个值在现代互联网中已被视为废弃。

Obviously, routers usually generate Redirect messages and send them to hosts; hosts do not normally create them. The specific rules for when Redirect messages are created can be fairly complex, as a number of conditions may exist that preclude these messages from being sent. In particular, special rules exist for when a router may redirect an entire network (or subnet) instead of just a single host. Also, remember that the TOS field is optional and often not used, so Redirects with Code values of 2 or 3 are less common than those with values of 0 and 1.

显然，通常由路由器生成重定向报文并发送给主机；主机一般不会创建此类报文。何时生成重定向报文的具体规则可能相当复杂，因为可能存在多种情况会阻止这些报文的发送。特别是对于路由器何时可以重定向整个网络（或子网）而不仅仅是单个主机，存在专门的规则。此外，请记住 TOS（服务类型）字段是可选的且经常不被使用，因此代码值为 2 或 3 的重定向报文不像代码值为 0 和 1 的那样常见。

### Limitations of Redirect Messages / 重定向报文的局限性

Keep in mind that ICMP Redirect messages are not a mechanism by which the general routing process in IP is implemented; they are only a support function. They are a convenient way for hosts to be given information about routes by local routers, but are not used to communicate route information between routers.

请记住，ICMP 重定向报文并不是实现 IP 通用路由过程的机制；它们只是一种辅助功能。它们为本地路由器向主机提供路由信息提供了一种便捷方式，但并不用于在路由器之间传递路由信息。

This means that a Redirect message can tell a host to use a more efficient first-hop router, but cannot tell a router to use a more efficient second-hop router. In the previous example (illustrated in Figure 32-5), suppose that in addition to the connections mentioned, Router R2 is connected to Router R3 and Router R4. Router R2 sends the datagram in question to Router R3, which realizes it needs to send to Router R4, a router already directly connected to Router R2. Router R3 cannot send a Redirect message to Router R2 telling it to use Router R4 next time. The messages are simply not designed for this purpose—remember that ICMP messages always go back to the source of the original datagram, which would not be Router R2 in this case. Such inefficiencies must be resolved using routing protocols.

这意味着，重定向报文可以告诉主机使用更高效的第一跳路由器，却不能告诉路由器使用更高效的第二跳路由器。在前面的示例（如图 32-5 所示）中，假设除了已经提到的连接之外，路由器 R2 还连接到了路由器 R3 和路由器 R4。路由器 R2 将该数据报发给路由器 R3，R3 意识到它需要转发给路由器 R4，而 R4 已经与 R2 直接相连了。但 R3 不能向 R2 发送重定向报文，指示它下次直接使用 R4。这类报文根本不是为此目的设计的——请记住，ICMP 报文总是发回给原始数据报的源设备，而在这种情况下源设备并不是路由器 R2。此类效率低下的问题必须通过路由协议来解决。

> **KEY CONCEPT / 核心概念**
>
> A router uses ICMPv4 Redirect messages to inform a host of a preferred router that will be used for future datagrams that are sent to a particular host or network. They are not used to alter routes between routers.
>
> 路由器使用 ICMPv4 重定向报文通知主机在今后向特定主机或网络发送数据报时应优先使用的路由器。它们不用于改变路由器之间的路由。

## ICMPv4 Parameter Problem Messages / ICMPv4 参数问题报文

The previous sections in this chapter describe four specific ICMPv4 message types that allow a device to report various error conditions to the original sender of a datagram. However, other error situations may arise that don’t correspond to any of these four specific message types. Typically, the problem results when a device attempts to process the header fields of an IP datagram and finds something in it that doesn’t make sense.

本章前面几节描述了四种特定的 ICMPv4 报文类型，它们允许设备向数据报的原始发送方报告各种差错状况。然而，还可能出现其他与这四种特定报文类型都不对应的差错情况。通常，这类问题发生在设备尝试处理 IP 数据报的报头字段并在其中发现不合理的内容时。

If a device finds a problem with any of the parameters in an IP datagram header that is serious enough that it cannot complete processing the header, it must discard the datagram. As in other cases where a datagram must be tossed out, this is serious enough to warrant communication of the problem back to the device that sent the original datagram. This is accomplished in ICMPv4 using the Parameter Problem message type.

如果设备发现 IP 数据报报头中的任何参数存在问题，且严重到无法继续完成报头处理，就必须丢弃该数据报。正如其他必须丢弃数据报的情况一样，这一问题非常严重，有必要将其通报回发送原始数据报的设备。在 ICMPv4 中，这是通过参数问题（Parameter Problem）报文类型来实现的。

This is a catchall type of message that can be used to indicate an error in any header field of an IP datagram. The message type does not contain any specific fields or coding to indicate what the problem is. This was done intentionally to keep the Parameter Problem message generic and ensure that it could indicate any sort of error. Instead of special error codes, most Parameter Problem messages tell the original source which parameter caused the problem by including a special pointer that indicates which field in the original datagram header caused the problem. Both hosts and routers can generate Parameter Problem messages.

这是一种兜底类型的报文，可用于指示 IP 数据报任何报头字段中的错误。该报文类型不包含任何专门用于指明具体问题的字段或编码。这样设计是有意为之，目的是保持参数问题报文的通用性，确保它能够指示任何类型的错误。大多数参数问题报文并不使用专门的错误代码，而是通过包含一个特殊的指针（pointer）来告知原始源设备是原始数据报报头中的哪个字段引发了问题。主机和路由器都可以生成参数问题报文。

### ICMPv4 Parameter Problem Message Format / ICMPv4 参数问题报文格式

Table 32-7 and Figure 32-7 show the specific format for ICMPv4 Parameter Problem messages.

表 32-7 和图 32-7 展示了 ICMPv4 参数问题报文的具体格式。

![Figure 32-7: ICMPv4 Parameter Problem message format / 图 32-7：ICMPv4 参数问题报文格式](images/fig_32_7.png)

![Table 32-7](images/table_32_7.png)

### Parameter Problem Message Interpretation Codes and the Pointer Field / 参数问题报文解读代码与指针字段

When a Parameter Problem message is generated due to a specific bad field in the original message, the Pointer field is used to show the location of the problem. This meaning of the Parameter Problem message is the one that was defined in the original ICMP standard, RFC 792, and is associated with Code value 0. There are some cases of a parameter problem in which a pointer to a specific field in the original message really wouldn’t make sense, so other standards have defined two new Code field values for Parameter Problem messages. Table 32-8 shows the three Code values and provides a brief explanation of each one.

当参数问题报文是因原始报文中的某个特定错误字段而生成时，会使用 Pointer（指针）字段来指出问题所在的位置。参数问题报文的这一含义是在最初的 ICMP 标准 RFC 792 中定义的，并与代码值 0 相关联。但在某些参数问题场景中，使用指针指向原始报文中的某个特定字段毫无意义，因此其他标准为参数问题报文定义了两个新的 Code 字段值。表 32-8 列出了这三个 Code 值，并给出了各自的简要说明。

![Table 32-8](images/table_32_8.png)

> **KEY CONCEPT / 核心概念**
>
> The ICMPv4 Parameter Problem message is a generic catchall that can be used to convey an error of any type in an IP datagram. A special Pointer field is normally used to indicate to the message’s recipient where the problem was in the original datagram.
>
> ICMPv4 参数问题报文是一种通用的兜底报文，可用于传达 IP 数据报中任何类型的错误。通常使用一个特殊的 Pointer（指针）字段来向报文接收方指示原始数据报中出现问题的位置。

Note that the Pointer field is only eight bits wide, but since this allows for values of up to 256, it is sufficient for allowing it to point to any location within the IP header. It is possible for the Pointer field to point to a field within an IP option.

请注意，Pointer（指针）字段的宽度仅为 8 位，但由于这允许表示最多 256 个取值，因此足以指向 IP 报头内的任何位置。Pointer 字段也有可能指向某个 IP 选项内的字段。

# Chapter 33: ICMPv4 Informational Message Types and Formats / 第 33 章：ICMPv4 信息性报文类型与格式

The five Internet Control Message Protocol (ICMP) error message types we examined in the previous chapter communicate important information about error or problem conditions encountered during the operation of an Internet Protocol (IP) internetwork. In contrast, the other class of ICMP messages contains those messages that are informational. They are not sent in response to some issue with a regular IP datagram, but are used on their own to implement various support functions for IP. Informational messages are used for testing and diagnostic purposes, as well as for allowing devices to share critical information that they need to function correctly.

我们在上一章中探讨的五种互联网控制报文协议（ICMP）差错报文类型，用于传达互联网协议（IP）互连网络运行过程中遇到的错误或问题状况的重要信息。相比之下，另一类 ICMP 报文则包含信息性报文。它们并非针对常规 IP 数据报的某种问题而发送，而是独立用于实现 IP 的各种辅助功能。信息性报文既用于测试与诊断目的，也用于让设备共享其正常运行所需的关键信息。

In this chapter, I describe nine different ICMP version 4 (ICMPv4) informational messages. Because many of these messages are used in functional sets, pairs of related messages are described together. I begin with a discussion of the Echo (Request) and Echo Reply messages used for network testing, and Timestamp (Request) and Timestamp Reply messages used for clock synchronization. I explain the use and format of Router Advertisement and Router Solicitation messages, which allow hosts to discover the identity of local routers and learn important information about them. I also describe the Address Mask Request and Address Mask Reply messages that communicate subnet mask information. I conclude with a look at the Traceroute message, which implements a more sophisticated version of the traceroute utility.

在本章中，我将介绍九种不同的 ICMP 版本 4（ICMPv4）信息性报文。由于其中许多报文是成组发挥功能的，因此我将成对地介绍相关报文。我首先讨论用于网络测试的回显（请求）（Echo (Request)）和回显应答（Echo Reply）报文，以及用于时钟同步的时间戳（请求）（Timestamp (Request)）和时间戳应答（Timestamp Reply）报文。接着，我解释路由器通告（Router Advertisement）和路由器请求（Router Solicitation）报文的用途与格式，它们使主机能够发现本地路由器的身份并了解有关它们的重要信息。我还将介绍用于传达子网掩码信息的地址掩码请求（Address Mask Request）和地址掩码应答（Address Mask Reply）报文。最后，我将介绍跟踪路由（Traceroute）报文，它实现了更为复杂的 traceroute 实用程序版本。

> **NOTE** The original ICMP standard also defined two more informational message types: Information Request and Information Reply. These were intended to allow devices to determine an IP address and possibly other configuration information. This function was later implemented using host configuration protocols such as the Reverse Address Resolution Protocol (RARP), Boot Protocol (BOOTP), and Dynamic Host Configuration Protocol (DHCP). These message types are now obsolete; therefore, they are not discussed in this chapter.
>
> **注意**：最初的 ICMP 标准还定义了另外两种信息性报文类型：信息请求（Information Request）和信息应答（Information Reply）。它们原本旨在让设备确定 IP 地址以及可能的其他配置信息。这一功能后来通过反向地址解析协议（RARP）、引导协议（BOOTP）和动态主机配置协议（DHCP）等主机配置协议来实现。这些报文类型现已废弃，因此本章不再讨论。

## ICMPv4 Echo (Request) and Echo Reply Messages / ICMPv4 回显（请求）和回显应答报文

One of the main purposes of ICMP informational messages is to enable testing and diagnostics in order to help identify and correct problems on an internetwork. The most basic test that can be conducted between two devices is simply checking if they are capable of sending datagrams to each other. The usual way that this is done is to have one device send a test message to a second device, which receives the message and replies back to tell the first device it received the message.

ICMP 信息性报文的主要目的之一是实现测试与诊断，以帮助识别并纠正互连网络上的问题。两台设备之间能够进行的最基本测试，就是简单地检查它们是否能够互相发送数据报。通常的做法是让一台设备向第二台设备发送一条测试报文，第二台设备收到该报文后发回响应，告知第一台设备它已收到该报文。

ICMPv4 includes a pair of messages specifically for connection testing. Suppose Device A wants to see if it can reach Device B. Device A begins the test process by sending an ICMPv4 Echo message to Device B. Device B, when it receives the Echo, responds back to Device A with an Echo Reply message. When Device A receives this message, it knows that it is able to communicate (both send and receive) successfully with Device B.

ICMPv4 包含一对专门用于连接测试的报文。假设设备 A 想确认自己是否能够到达设备 B。设备 A 通过向设备 B 发送一条 ICMPv4 回显（Echo）报文来启动测试过程。设备 B 收到该 Echo 报文后，向设备 A 返回一条回显应答（Echo Reply）报文。当设备 A 收到这条报文时，它就知道自己能够与设备 B 成功通信（既能发送也能接收）。

> **NOTE** The name of the first message in this pair is often given as Echo Request. While this does convey the paired nature of the Echo and Echo Reply messages, the formal name used in the standards is simply an Echo message.
>
> **注意**：这一对报文中的第一条通常被称为“回显请求（Echo Request）”。虽然这一名称确实传达了 Echo 与 Echo Reply 报文的配对性质，但标准中使用的正式名称仅仅是回显（Echo）报文。

### ICMPv4 Echo and Echo Reply Message Format / ICMPv4 回显和回显应答报文格式

Table 33-1 and Figure 33-1 show the format for both ICMPv4 Echo and Echo Reply messages.

表 33-1 和图 33-1 展示了 ICMPv4 回显（Echo）和回显应答（Echo Reply）报文的格式。

![Table 33-1](images/table_33_1.png)

It is possible that a source device may want to send more than one Echo message to either a single destination or multiple destinations. Conversely, a single destination might receive Echo messages from more than one source. It is essential that a device receiving an Echo Reply message knows which Echo message prompted it to be sent.

源设备可能会希望向单一目的设备或多个目的设备发送不止一条 Echo 报文。反之，单一目的设备也可能收到来自多个源设备的 Echo 报文。因此，收到 Echo Reply 报文的设备必须知道是哪一条 Echo 报文触发了它的发送，这一点至关重要。

![Figure 33-1: ICMPv4 Echo and Echo Reply message format / 图 33-1：ICMPv4 回显和回显应答报文格式](images/fig_33_1.png)

Two special fields are used within the format of these messages. They allow devices to match Echo and Echo Reply messages together, and exchange a sequence of messages. The Identifier field was envisioned as being used as a higher-level label, like a session identifier, while the Sequence Number was seen as something to identify individual test messages within a series. However, the use of these fields is up to the particular implementation. In some cases, the Identifier field is filled in with the process number of the application that is using the Echo or Echo Reply message to allow several users to use utilities like ping without interference.

这些报文的格式中使用了两个特殊字段，它们使设备能够将 Echo 和 Echo Reply 报文配对起来，并交换一系列报文。标识符（Identifier）字段最初设想用作较高级别的标签（类似于会话标识符），而序列号（Sequence Number）则用于标识一系列测试报文中的各个单独报文。不过，这些字段的具体用法取决于特定实现。在某些情况下，Identifier 字段会填入使用 Echo 或 Echo Reply 报文的应用程序的进程号，从而允许多个用户同时使用 ping 等实用程序而不互相干扰。

### Application of Echo and Echo Reply Messages / 回显和回显应答报文的应用

The most common way that you may use the Echo and Echo Reply messages is through the popular utility ping, which is used to test host reachability. While the basic test simply consists of sending an Echo message and waiting for an Echo Reply message, modern versions of ping are quite sophisticated. They allow the user to specify many parameters, including the number of Echo messages sent, how often they are sent, the size of message transmitted, and more. They also provide a great deal of information about the connection, including the number of Echo Reply messages received, the time elapsed for the pair of messages to be exchanged, and a lot more. See the description of ping in Chapter 88 for a full explanation of the utility.

使用 Echo 和 Echo Reply 报文最常见的方式，是通过广受欢迎的 ping 实用程序来测试主机可达性。虽然基本测试只是简单地发送一条 Echo 报文并等待一条 Echo Reply 报文，但现代版本的 ping 已经相当复杂。它们允许用户指定许多参数，包括发送 Echo 报文的数量、发送频率、传输报文的大小等。它们还能提供大量有关连接的信息，包括收到的 Echo Reply 报文数量、交换这一对报文所耗费的时间等等。有关 ping 的完整说明，请参阅第 88 章中的介绍。

> **KEY CONCEPT** ICMPv4 Echo (Request) and Echo Reply messages are used to facilitate network reachability testing. A device can test its ability to perform basic communication with another one by sending an Echo message and waiting for an Echo Reply message to be returned by the other device. The ping utility, a widely used diagnostic tool in TCP/IP internetworks, makes use of these messages.
>
> **核心概念**：ICMPv4 回显（请求）和回显应答报文用于促进网络可达性测试。设备可以通过发送一条 Echo 报文并等待对方返回一条 Echo Reply 报文，来测试其与另一台设备进行基本通信的能力。在 TCP/IP 互连网络中广泛使用的诊断工具 ping 就利用了这些报文。

## ICMPv4 Timestamp (Request) and Timestamp Reply Messages / ICMPv4 时间戳（请求）和时间戳应答报文

All of the hosts and routers on an internetwork operate independently of each other. One aspect of this autonomy is that each device maintains a separate system clock. There's a problem, however: Even highly accurate clocks have slight differences in both how accurately they keep time and the time with which they were initialized at startup. This means that under normal circumstances, no two devices on an internetwork are guaranteed to have exactly the same time.

互连网络上的所有主机和路由器都是彼此独立运行的。这种自治性的一个方面是，每台设备都维护着一个独立的系统时钟。然而，这带来了一个问题：即使是高度精确的时钟，在走时精度和启动时初始化的时间方面也存在细微差异。这意味着在正常情况下，无法保证互连网络上的任意两台设备拥有完全相同的时间。

The creators of TCP/IP recognized that certain applications might not work properly if there were too much differential between the system clocks of a pair of devices. To support this requirement, they created a pair of ICMP messages that allow devices to exchange system time information. The initiating device creates a Timestamp message and sends it to the device with which it wishes to synchronize. That device responds with a Timestamp Reply message. Timestamp fields in these messages are used to mark the times that these messages are sent and received to allow the devices' clocks to be synchronized.

TCP/IP 的创建者认识到，如果一对设备的系统时钟之间存在过大差异，某些应用程序可能无法正常运行。为了满足这一需求，他们创建了一对 ICMP 报文，使设备能够交换系统时间信息。发起设备创建一条时间戳（Timestamp）报文，并将其发送给它希望与之同步的设备。该设备以一条时间戳应答（Timestamp Reply）报文作为响应。这些报文中的时间戳字段用于标记报文发送和接收的时间，从而使两台设备的时钟得以同步。

> **NOTE** As with the Echo message (described in the previous section), the Timestamp message is sometimes seen as Timestamp Request, though the word Request doesn't appear in its formal name.
>
> **注意**：与上一节介绍的 Echo 报文一样，Timestamp 报文有时也被称为“时间戳请求（Timestamp Request）”，不过“Request”一词并未出现在其正式名称中。

### ICMPv4 Timestamp and Timestamp Reply Message Format / ICMPv4 时间戳和时间戳应答报文格式

The ICMPv4 Timestamp and Timestamp Reply messages have the same format. The originating device fills in some of the fields, and the replying device fills in others. The format is as shown in Table 33-2 and Figure 33-2.

ICMPv4 时间戳（Timestamp）和时间戳应答（Timestamp Reply）报文具有相同的格式。发起设备填写其中一些字段，应答设备填写其余字段。具体格式如表 33-2 和图 33-2 所示。

![Table 33-2](images/table_33_2.png)

The Identifier and Sequence Number fields are used to match Timestamp and Timestamp Reply messages, exactly as they are used for Echo and Echo Reply messages. The Identifier field is intended as a higher-level label, like a session identifier, while the Sequence Number is often used to identify individual messages within a series. However, the use of these fields is up to the particular implementation.

标识符（Identifier）和序列号（Sequence Number）字段用于匹配 Timestamp 和 Timestamp Reply 报文，其用法与在 Echo 和 Echo Reply 报文中完全相同。Identifier 字段旨在用作较高级别的标签（如会话标识符），而 Sequence Number 通常用于标识一系列报文中的各个单独报文。不过，这些字段的使用方式取决于具体实现。

![Figure 33-2: ICMPv4 Timestamp and Timestamp Reply message format / 图 33-2：ICMPv4 时间戳和时间戳应答报文格式](images/fig_33_2.png)

All three timestamps are represented as the number of milliseconds since midnight, Universal Time (UT, also called Greenwich mean time or GMT). The reason there are three timestamps instead of the two you might ordinarily expect is that the responding device records a separate timestamp when it receives the Timestamp message and when it generates the Timestamp Reply. When the Reply message is received back by the originating device, it then has the times that both the Timestamp and the Timestamp Reply messages were sent. This allows the originating device to differentiate between the time required for transmitting datagrams over the network and the time for the other device to process the Timestamp message and turn it into a Timestamp Reply message.

这三个时间戳均表示为自世界时（UT，也称格林威治标准时间或 GMT）午夜以来的毫秒数。之所以有三个时间戳而不是你通常预期的两个，是因为应答设备在收到 Timestamp 报文时和生成 Timestamp Reply 报文时会分别记录一个时间戳。当发起设备收到应答报文时，它便同时拥有了 Timestamp 报文和 Timestamp Reply 报文的发送时间。这使得发起设备能够区分在网络上传输数据报所需的时间，以及另一台设备处理 Timestamp 报文并将其转换为 Timestamp Reply 报文所需的时间。

### Issues Using Timestamp and Timestamp Reply Messages / 使用时间戳和时间戳应答报文的问题

In practice, even with these three timestamp fields, it is difficult to coordinate system clocks over an internetwork, especially a large one like the Internet. The main problem is that the amount of time it takes to send a datagram between any pair of devices varies from one datagram to the next. And again, since IP is unreliable, it's possible that the time for a datagram to be received could be infinite. In fact, it might be lost or dropped by a router.

在实践中，即使有这三个时间戳字段，也很难在互连网络（尤其是像互联网这样的大型网络）上协调系统时钟。主要问题在于，在任意一对设备之间发送数据报所需的时间因数据报而异。此外，由于 IP 是不可靠的，数据报的接收时间甚至可能是无限长——事实上，它可能会丢失或被路由器丢弃。

This means that a simple exchange of Timestamp and Timestamp Reply messages is simply not a method that's reliable enough to ensure that two devices are synchronized on a typical IP internetwork. For this reason, modern devices often use a more sophisticated method for time synchronization, such as the Network Time Protocol (NTP).

这意味着，在典型的 IP 互连网络上，简单地交换 Timestamp 和 Timestamp Reply 报文并不足以可靠地确保两台设备保持同步。因此，现代设备通常采用更复杂的时间同步方法，例如网络时间协议（NTP）。

Note that unlike many of the other ICMP message types, support for Timestamp and Timestamp Reply messages is optional, for both hosts and routers.

请注意，与许多其他 ICMP 报文类型不同，无论是主机还是路由器，对 Timestamp 和 Timestamp Reply 报文的支持都是可选的。

## ICMPv4 Router Advertisement and Router Solicitation Messages / ICMPv4 路由器通告和路由器请求报文

In Chapter 23, which described IP routing fundamentals, I discussed a critical aspect of IP internetwork design: the difference between the roles of a router and the roles of a host with regard to routing. Routers are charged with the job of routing datagrams, and therefore, of knowing routes and exchanging route information. Hosts generally do not know a great deal about routes; they rely on routers to convey datagrams intended for destinations outside the local network.

在介绍 IP 路由基础的第 23 章中，我讨论了 IP 互连网络设计中的一个关键方面：在路由方面路由器角色与主机角色之间的区别。路由器负责路由数据报，因此需要了解路由并交换路由信息。主机通常对路由了解不多；它们依赖路由器来转发发往本地网络之外目的地的数据报。

This dependence means that before a host can really participate on an internetwork, it needs to know the identity of at least one router on the local network. One way to ensure that this is the case is to just manually configure each host with the address of a local router as its default router. This method is simple, but has the typical drawbacks associated with manual processes: It is time-consuming to set up, difficult to maintain, and inflexible.

这种依赖性意味着，主机在真正参与互连网络之前，需要知道本地网络上至少一台路由器的身份。确保做到这一点的一种方法是手动为每台主机配置一台本地路由器的地址作为其默认路由器。这种方法很简单，但具有手动操作常见的缺点：设置耗时、难以维护且缺乏灵活性。

### The Router Discovery Process / 路由器发现过程

It would be better if there were some method whereby a host could automatically discover the identity of local routers and learn important information about them. In IP, this process is called Router Discovery and was first defined in RFC 1256, “ICMP Router Discovery Messages.” The messages referenced in the RFC title are the ICMP Router Advertisement message and the Router Solicitation message. They were added to the ICMP message types that were defined in earlier standards such as RFC 792.

如果有某种方法能让主机自动发现本地路由器的身份并了解有关它们的重要信息，那就更好了。在 IP 中，这一过程称为“路由器发现（Router Discovery）”，它最初在 RFC 1256《ICMP Router Discovery Messages》中定义。该 RFC 标题所指的报文就是 ICMP 路由器通告（Router Advertisement）报文和路由器请求（Router Solicitation）报文。它们被添加到 RFC 792 等早期标准所定义的 ICMP 报文类型之中。

Routers are responsible for sending Router Advertisement messages. These messages tell listening devices that the router exists, and they provide important information about the router such as its address (or addresses, if it has more than one) and how long the host should retain information about the router. Routine Router Advertisement messages are sent on a regular basis, and an administrator can configure the time between messages (usually between seven and ten minutes). Hosts listen for these messages; when an advertisement is received, the host processes it and adds the information about the router to its routing table.

路由器负责发送 Router Advertisement 报文。这些报文告知正在侦听的设备该路由器的存在，并提供有关该路由器的重要信息，例如其地址（如果有多于一个地址，则包含多个地址）以及主机应保留有关该路由器信息的时间长度。常规的 Router Advertisement 报文会定期发送，管理员可以配置报文之间的发送间隔（通常在 7 到 10 分钟之间）。主机侦听这些报文；当收到通告时，主机会处理它，并将该路由器的信息添加到自己的路由表中。

A host that does not have any manually configured routing information will have no knowledge of routers when it first powers on. Having it sit for many minutes while it looks for a routine Router Advertisement message is inefficient. Instead of waiting, the host may send a Router Solicitation message on its local network(s). This will prompt any router that hears it to immediately send out an extra Router Advertisement message directly to that host.

没有任何手动配置路由信息的主机，在刚开机时对路由器一无所知。让它干等好几分钟去接收常规的 Router Advertisement 报文是低效的。主机可以不必等待，而是在其本地网络上发送一条 Router Solicitation 报文。这将促使任何听到该报文的路由器立即直接向该主机发送一条额外的 Router Advertisement 报文。

### ICMPv4 Router Advertisement Message Format / ICMPv4 路由器通告报文格式

The ICMPv4 Router Advertisement message format is shown in Table 33-3 and Figure 33-3.

ICMPv4 路由器通告（Router Advertisement）报文的格式如表 33-3 和图 33-3 所示。

![Table 33-3](images/table_33_3.png)

![Figure 33-3: ICMPv4 Router Advertisement Message format / 图 33-3：ICMPv4 路由器通告报文格式](images/fig_33_3.png)

### ICMPv4 Router Solicitation Message Format / ICMPv4 路由器请求报文格式

ICMPv4 Router Solicitation messages are much simpler, because they need to convey only the following single piece of information: “If you are a router and can hear this, please send a Router Advertisement to me.” The format is therefore just the trivial set of fields shown in Table 33-4 and illustrated in Figure 33-4.

ICMPv4 路由器请求（Router Solicitation）报文要简单得多，因为它只需要传达以下单一信息：“如果你是路由器并且能听到这条消息，请向我发送一条 Router Advertisement。”因此，它的格式只是表 33-4 和图 33-4 所示的一组非常简单的字段。

![Table 33-4](images/table_33_4.png)

![Figure 33-4: ICMPv4 Router Solicitation Message format / 图 33-4：ICMPv4 路由器请求报文格式](images/fig_33_4.png)

### Addressing and Use of Router Advertisement and Router Solicitation Messages / 路由器通告和路由器请求报文的寻址与使用

If possible, both Router Advertisement and Router Solicitation messages are sent out as multicast for efficiency. Router Advertisements use the “all devices” multicast address (224.0.0.1), because they are intended for hosts to hear. Router Solicitation messages use the “all routers” multicast address (224.0.0.2). If the local network does not support multicast, messages are instead sent out by broadcast (to address 255.255.255.255).

为了提高效率，如果可能的话，Router Advertisement 和 Router Solicitation 报文都通过组播方式发送。Router Advertisement 使用“所有设备”组播地址（224.0.0.1），因为它们旨在供主机接收。Router Solicitation 报文使用“所有路由器”组播地址（224.0.0.2）。如果本地网络不支持组播，这些报文将改为通过广播发送（发送至地址 255.255.255.255）。

It is important to remember that just like ICMP Redirect messages, Router Advertisement messages are not a generalized method for exchanging routing information. They are a support mechanism only, used to inform hosts about the existence of routers. Detailed information about routes is communicated between routers using routing protocols, like the Routing Information Protocol (RIP) and Open Shortest Path First (OSPF).

务必记住，与 ICMP 重定向（Redirect）报文一样，Router Advertisement 报文并非交换路由信息的通用方法。它们仅仅是一种辅助机制，用于通知主机路由器的存在。有关路由的详细信息是通过路由协议（如路由信息协议（RIP）和开放最短路径优先（OSPF））在路由器之间传达的。

Although Router Discovery is one alternative to manual configuration of a host's default router, there are other alternatives as well. For example, a host configuration protocol like the Dynamic Host Configuration Protocol (DHCP) can allow a host to learn the address of a default router on the local network.

虽然路由器发现是手动配置主机默认路由器的一种替代方案，但还有其他替代方案。例如，动态主机配置协议（DHCP）等主机配置协议也可以让主机获知本地网络上默认路由器的地址。

Finally, note that when Mobile IP is implemented, Router Advertisement messages are used as the basis for Mobile IP–aware routers to send Agent Advertisements. One or more special extensions are added to the regular Router Advertisement format to create an Agent Advertisement. This is discussed extensively in the section on Mobile IP Agent Discovery in Chapter 31.

最后，请注意在实现移动 IP（Mobile IP）时，支持 Mobile IP 的路由器以 Router Advertisement 报文为基础来发送代理通告（Agent Advertisement）。在常规 Router Advertisement 格式的基础上添加一个或多个特殊扩展，即可生成代理通告。这一点在第 31 章有关移动 IP 代理发现的一节中有详细讨论。

> **KEY CONCEPT** ICMP Router Advertisement messages are sent regularly by IP routers to inform hosts of their presence and characteristics. This way, hosts know to use them for delivery of datagrams to distant hosts. A host that is new to a network and wants to find out immediately what routers are present may send a Router Solicitation message, which will prompt listening routers to send out Router Advertisement messages.
>
> **核心概念**：IP 路由器会定期发送 ICMP 路由器通告报文，以通知主机其存在和特性。这样，主机就知道使用它们将数据报传送给远端主机。刚加入网络的主机如果想立即了解有哪些路由器存在，可以发送一条路由器请求报文，这将促使正在侦听的路由器发送路由器通告报文。

## ICMPv4 Address Mask Request and Reply Messages / ICMPv4 地址掩码请求和应答报文

When IP was first developed, IP addresses were based on a simple two-level structure, with a network identifier (network ID) and host identifier (host ID). To provide more flexibility, a technique called subnetting was soon developed. Subnetting expands the addressing scheme into a three-level structure, with each address containing a network ID, subnet identifier, and host ID. The subnet mask is a 32-bit number that tells devices (and users) which bits are part of the subnet identifier, as compared to the host ID. All of this is described in considerable detail in the part on IP addressing (Part II-3).

IP 最初开发时，IP 地址基于简单的两级结构，包含网络标识符（网络 ID）和主机标识符（主机 ID）。为了提供更大的灵活性，很快便开发出了一种称为子网划分（subnetting）的技术。子网划分将寻址方案扩展为三级结构，每个地址包含网络 ID、子网标识符和主机 ID。子网掩码是一个 32 位数字，用于告诉设备（和用户）哪些位属于子网标识符，哪些位属于主机 ID。关于这些内容，在 IP 寻址部分（第 II-3 部分）中有非常详细的介绍。

To function properly in a subnetting environment, each host must know the subnet mask that corresponds to each address it is assigned. Without the mask, it cannot properly interpret IP addresses. Just as in determining the identity of a local router, a host can be informed of the local network's subnet mask either manually or automatically. The manual method is to simply manually assign the subnet mask to each host. The automatic method makes use of a pair of ICMP messages designed for subnet mask determination, which were defined in RFC 950, the same standard that defined subnetting itself.

为了在子网划分环境中正常运行，每台主机都必须知道与其分配的每个地址相对应的子网掩码。没有掩码，它就无法正确解释 IP 地址。就像确定本地路由器的身份一样，主机可以通过手动或自动方式获知本地网络的子网掩码。手动方法就是简单地为每台主机手动分配子网掩码。自动方法则利用一对专门用于确定子网掩码的 ICMP 报文，这对报文定义在 RFC 950 中，也就是定义子网划分本身的那份标准。

To use this method, a host sends an Address Mask Request message on the local network, usually to get a response from a router. If it knows the address of a local router, it may send the request directly (unicast); otherwise, the host will broadcast the request to any listening router. A local router (or other device) will receive this message and respond back with an Address Mask Reply message that contains the subnet mask for the local network. This process is somewhat similar to the mechanism used by a host to solicit a router to respond with a Router Advertisement message, except that routers do not routinely send subnet mask information—that information must be requested.

要使用此方法，主机会在本地网络上发送一条地址掩码请求（Address Mask Request）报文，通常旨在从路由器获取响应。如果主机知道本地路由器的地址，它可以直接发送请求（单播）；否则，主机会将该请求广播给任何正在侦听的路由器。本地路由器（或其他设备）会收到此报文，并返回一个包含本地网络子网掩码的地址掩码应答（Address Mask Reply）报文。这个过程有点类似于主机请求路由器以 Router Advertisement 报文响应的机制，不同之处在于路由器不会定期发送子网掩码信息——该信息必须由主机主动请求。

### ICMPv4 Address Mask Request and Address Mask Reply Message Format / ICMPv4 地址掩码请求和地址掩码应答报文格式

The Address Mask Request and Address Mask Reply, like some other request and reply pairs, have the same basic format. The host creates the request with all fields filled in except for the subnet mask value itself, and the router supplies the mask and sends the reply back to the host. The format is described in Table 33-5 and illustrated in Figure 33-5.

与其他一些请求和应答报文对一样，Address Mask Request 和 Address Mask Reply 具有相同的基本格式。主机创建请求报文时，除子网掩码值本身外填写所有字段，然后由路由器提供掩码并将应答发回给主机。该格式在表 33-5 中进行了说明，并在图 33-5 中进行了展示。

![Table 33-5](images/table_33_5.png)

![Figure 33-5: ICMPv4 Address Mask Request and Address Mask Reply message format / 图 33-5：ICMPv4 地址掩码请求和地址掩码应答报文格式](images/fig_33_5.png)

The Identifier and Sequence Number fields can be used to match up requests and replies, as they are for Echo and Echo Reply messages. However, a host won't normally send multiple requests for subnet masks the way it might send Echo messages for testing. For this reason, the Identifier and Sequence Number fields may be ignored by some implementations.

与 Echo 和 Echo Reply 报文一样，标识符（Identifier）和序列号（Sequence Number）字段可用于匹配请求和应答。不过，主机通常不会像发送 Echo 测试报文那样发送多个子网掩码请求。因此，某些实现可能会忽略 Identifier 和 Sequence Number 字段。

### Use of Address Mask Request and Address Mask Reply Messages / 地址掩码请求和地址掩码应答报文的使用

Note that the use of Address Mask Request and Address Mask Reply messages is optional, just as the Router Discovery described in the previous section is. Other methods besides these messages or manual configuration may be used to tell a host what subnet mask to use. Again, a common alternative to ICMP for this is to use a host configuration protocol like DHCP. Routers do need to be able to respond to Address Mask Requests for hosts that choose to send them.

请注意，与上一节介绍的路由器发现一样，Address Mask Request 和 Address Mask Reply 报文的使用也是可选的。除了这些报文或手动配置之外，还可以使用其他方法告知主机应使用哪个子网掩码。同样，ICMP 的常见替代方案是使用 DHCP 等主机配置协议。不过，对于选择发送 Address Mask Request 的主机，路由器确实需要能够做出响应。

## ICMPv4 Traceroute Messages / ICMPv4 跟踪路由报文

The Echo and Echo Reply messages you saw earlier in this chapter are used for the most basic type of test that can be conducted between two devices: checking if they can communicate. A more sophisticated test can also be performed in order to see not only if the devices are able to talk, but also to discover the exact sequence of routers used to move datagrams between them. In TCP/IP, this diagnostic is performed using the traceroute (or tracert) utility.

本章前面介绍的 Echo 和 Echo Reply 报文用于两台设备之间最基本的测试类型：检查它们是否能够通信。此外，还可以执行更复杂的测试，不仅查看设备是否能够对话，而且还发现用于在它们之间传输数据报的确切路由器序列。在 TCP/IP 中，这种诊断是通过 traceroute（或 tracert）实用程序来执行的。

The first implementation of traceroute used a clever application of Time Exceeded error messages, as described in the previous chapter. By sending a test message to a destination first with a Time to Live (TTL) value of 1, then 2, then 3, and so on, each router in the path between the source and destination would successively discard the test messages and send back a Time Exceeded message. Each router would then display the sequence of routers between the two hosts.

如上一章所述，traceroute 的最初实现巧妙地利用了超时（Time Exceeded）差错报文。通过向目的地发送测试报文，先将生存时间（TTL）值设为 1，然后设为 2，再设为 3，依此类推，源和目的地之间路径上的每个路由器都会依次丢弃测试报文并返回一条 Time Exceeded 报文。这样就能依次显示两台主机之间的路由器序列。

This bit of trickery works well enough in general terms, but is suboptimal in a couple of respects. For example, it requires the source device to send one test message for each router in the path, instead of just a single test message. It also doesn't take into account the possibility that the path between two devices may change during the test.

这个小技巧在大多数情况下效果还不错，但在某些方面并不理想。例如，它要求源设备为路径上的每个路由器各发送一条测试报文，而不仅仅是一条测试报文。它也没有考虑到测试期间两台设备之间的路径可能会发生变化。

Recognizing these limitations, a new experimental standard was developed in 1993 that defined a more efficient way to conduct a traceroute: RFC 1393, “Traceroute Using an IP Option.” As the title suggests, this method of doing a traceroute works by having the source device send a single datagram to the destination that contains a special Traceroute IP option. Each router that sees that option while the test message is conducted along the route responds back to the original source with an ICMP Traceroute message, which is also defined in RFC 1393.

认识到这些局限性后，人们在 1993 年制定了一项新的实验性标准，定义了一种更高效执行 traceroute 的方法：RFC 1393《Traceroute Using an IP Option》。顾名思义，这种执行 traceroute 的方法是让源设备向目的地发送一条包含特殊 Traceroute IP 选项的单个数据报。测试报文沿路径传输时，每个看到该选项的路由器都会使用同样在 RFC 1393 中定义的 ICMP Traceroute 报文向原始源设备作出响应。

### ICMPv4 Traceroute Message Format / ICMPv4 跟踪路由报文格式

Since the Traceroute message was specifically designed for the traceroute utility, it was possible to incorporate extra information in it that a host tracing a route could use. The message format is as shown in Table 33-6 and Figure 33-6.

由于 Traceroute 报文是专门为 traceroute 实用程序设计的，因此可以在其中包含可供跟踪路由的主机使用的额外信息。其报文格式如表 33-6 和图 33-6 所示。

![Table 33-6](images/table_33_6.png)

![Figure 33-6: ICMPv4 Traceroute message format / 图 33-6：ICMPv4 跟踪路由报文格式](images/fig_33_6.png)

### Use of Traceroute Messages / 跟踪路由报文的使用

Although this method of implementing traceroute has advantages over the older Time Exceeded messages method, it has one critical flaw as well: It requires changes to both hosts and routers to support the new IP option and the Traceroute ICMP message. People aren't big on change, especially when it comes to the basic operation of IP. For this reason, RFC 1393 never moved beyond experimental status, and most IP devices still use the older method of implementing traceroute. It is possible that you may encounter ICMP Traceroute messages, however, so it's good that you know they exist.

尽管这种实现 traceroute 的方法相比旧的 Time Exceeded 报文方法具有优势，但它也有一个致命缺陷：它要求同时修改主机和路由器以支持新的 IP 选项和 Traceroute ICMP 报文。人们并不喜欢改动，尤其是在涉及 IP 基本操作的时候。因此，RFC 1393 从未超出实验性状态，大多数 IP 设备仍然使用旧方法来实现 traceroute。不过，你仍有可能遇到 ICMP Traceroute 报文，因此了解它们的存在是有益的。

> **KEY CONCEPT** ICMP Traceroute messages were designed to provide a more capable way of implementing the traceroute (tracert) utility. However, most TCP/IP implementations still use ICMP Time Exceeded messages for this task.
>
> **核心概念**：ICMP 跟踪路由报文旨在为实现 traceroute（tracert）实用程序提供更强大的方式。然而，大多数 TCP/IP 实现仍使用 ICMP 超时报文来完成这项任务。

# Chapter 34: ICMPv6 Error Message Types and Formats / 第 34 章：ICMPv6 错误消息类型与格式

The original Internet Control Message Protocol (ICMP) defined for version 4 of the Internet Protocol (IPv4) has a number of error messages that allow for the communication of problems on an internetwork. When IP version 6 (IPv6) was developed, the differences between IPv4 and IPv6 were significant enough that a new version of ICMP was also required: version 6 (ICMPv6), which is currently specified in RFC 2463. Like ICMPv4, ICMPv6 defines several error messages for informing a source that something has gone wrong.

最初为互联网协议第 4 版（IPv4）定义的互联网控制消息协议（ICMP）包含多种错误消息，用于在互连网络中通报各种问题。在开发 IP 第 6 版（IPv6）时，由于 IPv4 与 IPv6 之间的差异非常显著，因此也需要一个新版本的 ICMP，即第 6 版（ICMPv6），该协议目前在 RFC 2463 中定义。与 ICMPv4 一样，ICMPv6 定义了多种错误消息，用于通知源设备发生了某些错误。

In this chapter, I describe the four ICMPv6 error messages defined in RFC 2463. I first discuss ICMPv6 Destination Unreachable messages, which are used to tell a device that the datagram it sent could not be delivered for a variety of reasons. I describe Packet Too Big error messages, which are sent when a datagram can’t be sent due to being too large for an underlying network it needs to traverse. I explain the use of Time Exceeded messages, which indicate that too much time was taken to accomplish a transmission. I conclude with a look at Parameter Problem messages, which provide a generalized way of reporting errors that are not described by any of the preceding ICMPv6 error message types.

在本章中，我将介绍 RFC 2463 中定义的四种 ICMPv6 错误消息。首先，我将讨论 ICMPv6 目的不可达（Destination Unreachable）消息，该消息用于告知设备其发送的数据报因各种原因无法投递。接着，我将介绍分组过大（Packet Too Big）错误消息，当数据报因体积过大而无法通过其必须经过的底层网络时，就会发送该消息。随后，我将解释超时（Time Exceeded）消息的用途，它用于表明完成某次传输花费了过长的时间。最后，我将介绍参数问题（Parameter Problem）消息，它提供了一种通用的方式，用于报告前面任何一种 ICMPv6 错误消息类型都未涵盖的错误。

> **NOTE:** Three of the four ICMPv6 error messages (all except Packet Too Big) are equivalent to the ICMPv4 error messages that have the same names. However, to allow this chapter to stand on its own, I describe each one fully, in addition to pointing out any significant differences between the ICMPv4 and ICMPv6 version of the message.
>
> **注意：** 四种 ICMPv6 错误消息中有三种（除分组过大外的所有消息）与同名的 ICMPv4 错误消息相对应。不过，为了使本章内容能够独立成篇，我将完整介绍每一种消息，并指出 ICMPv4 与 ICMPv6 版本之间的任何重要差异。

## ICMPv6 Destination Unreachable Messages / ICMPv6 目的不可达消息

IPv6 includes some important enhancements over the older version 4, but the basic operation of the two protocols is still fundamentally the same. Like IPv4, IPv6 is an unreliable network protocol that makes a best effort to deliver datagrams, but offers no guarantees that they will always get there. Just as they did in IPv4, devices on an IPv6 network must not assume that datagrams sent to a destination will always be received.

与较旧的第 4 版相比，IPv6 包含了一些重要的增强功能，但这两个协议的基本运作方式在本质上仍然相同。与 IPv4 一样，IPv6 是一种不可靠的网络协议，它尽力而为地（best effort）投递数据报，但不保证数据报总能送达目的地。就像在 IPv4 中一样，IPv6 网络上的设备绝不能假定发往某个目的地的数据报总能被收到。

When a datagram cannot be delivered, recovery from this condition normally falls to higher-layer protocols like the Transmission Control Protocol (TCP), which will detect the miscommunication and resend the lost datagrams. In some situations, such as a datagram that was dropped due to the congestion of a router, this is sufficient, but in other cases, a datagram may not be delivered due to an inherent problem with how it is being sent. For example, the source may have specified an invalid destination address, which means that even if it were resent many times, the datagram would never get to its intended recipient.

当数据报无法投递时，从这种状况中恢复的责任通常落到更高层协议（例如传输控制协议 TCP）身上，由它们检测通信故障并重新发送丢失的数据报。在某些情况下（例如数据报因路由器拥塞而被丢弃），这样做就足够了；但在另一些情况下，数据报无法投递是由于其发送方式本身存在固有问题。例如，源设备可能指定了一个无效的目的地址，这意味着即使重新发送很多次，该数据报也永远无法到达预期接收方。

In general, having the source just resend undelivered datagrams while having no idea why they were lost is inefficient. It is better to have a feedback mechanism that can tell a source device about undeliverable datagrams and provide some information about why the datagram delivery failed. As in ICMPv4, in ICMPv6 this is done with Destination Unreachable messages. Each message includes a code that indicates the basic nature of the problem that caused the datagram not to be delivered, as well as all or part of the datagram that was undelivered in order to help the source device diagnose the problem.

一般来说，让源设备在完全不知道丢包原因的情况下盲目重发未投递的数据报是低效的。更好的做法是建立一种反馈机制，告知源设备哪些数据报无法投递，并提供关于投递失败原因的一些信息。与 ICMPv4 一样，ICMPv6 通过目的不可达（Destination Unreachable）消息来实现这一机制。每条消息都包含一个代码（Code），用于表明导致数据报无法投递的问题的基本性质，同时还包含未投递数据报的全部或部分内容，以帮助源设备诊断问题。

### ICMPv6 Destination Unreachable Message Format / ICMPv6 目的不可达消息格式

Table 34-1 and Figure 34-1 show the specific format for ICMPv6 Destination Unreachable messages.

表 34-1 和图 34-1 展示了 ICMPv6 目的不可达消息的具体格式。

![Figure 34-1: ICMPv6 Destination Unreachable message format / 图 34-1：ICMPv6 目的不可达消息格式](images/fig_34_1.png)

![Table 34-1](images/table_34_1.png)

### ICMPv6 Destination Unreachable Message Subtypes / ICMPv6 目的不可达消息子类型

There are a number of different reasons why a destination may be unreachable. To provide additional information about the nature of the problem to the device that originally tried to send the datagram, a value is placed in the message’s Code field. One interesting difference between ICMPv4 and ICMPv6 Destination Unreachable messages is that there are many fewer Code values for ICMPv6. The ICMPv6 Code values were streamlined, mainly because several of the ICMPv4 codes were related to relatively obscure features that aren’t applicable to ICMPv6.

目的地不可达的原因有多种。为了向最初尝试发送数据报的设备提供有关问题性质的更多信息，会在消息的 Code（代码）字段中填入一个值。ICMPv4 与 ICMPv6 目的不可达消息之间一个有趣的区别是，ICMPv6 的 Code 值数量少得多。ICMPv6 对 Code 值进行了精简，主要是因为有几个 ICMPv4 代码涉及相对冷门且不适用于 ICMPv6 的功能。

Table 34-2 shows the different Code values, corresponding message subtypes, and a brief explanation of each.

表 34-2 列出了不同的 Code 值、对应的消息子类型以及各自的简要说明。

![Table 34-2](images/table_34_2.png)

Note that Code value 2 is not used. Also, Destination Unreachable messages are sent only when there is a fundamental problem with delivering a particular datagram; they are not sent when a datagram is dropped simply due to congestion of a router.

请注意，代码值 2 未被使用。此外，只有当投递特定数据报存在根本性问题时，才会发送目的不可达消息；如果数据报仅仅是因为路由器拥塞而被丢弃，则不会发送该消息。

### Processing of Destination Unreachable Messages / 目的不可达消息的处理

It is up to the recipient of an ICMPv6 Destination Unreachable message to decide what to do with it. However, just as the original datagram may not reach its destination, the Destination Unreachable message may do the same. Therefore, a device cannot rely on the receipt of one of these error messages to inform it of every delivery problem. This is especially true given that it is possible that some unreachable destination problems may not be detectable.

收到 ICMPv6 目的不可达消息后如何处理，取决于接收方。不过，正如原始数据报可能无法到达目的地一样，目的不可达消息也可能遭遇同样的问题。因此，设备不能依赖收到此类错误消息来获知每一个投递问题。考虑到某些目的不可达问题甚至可能是无法检测到的，这一点尤为重要。

> **KEY CONCEPT:** ICMPv6 Destination Unreachable messages are used in the same manner as the ICMPv4 Destination Unreachable messages: to inform a sending device of a failure to deliver an IP datagram. The message’s Code field provides information about the nature of the delivery problem (though the Code values are different from those in ICMPv4).
>
> **核心概念：** ICMPv6 目的不可达消息的使用方式与 ICMPv4 目的不可达消息相同：用于通知发送设备 IP 数据报投递失败。消息的 Code 字段提供有关投递问题性质的信息（尽管其 Code 值与 ICMPv4 中的不同）。

## ICMPv6 Packet Too Big Messages / ICMPv6 分组过大消息

One of the most interesting changes made to the operation of IP in version 6 is related to the process of datagram fragmentation and reassembly. In IPv4, a host can send a datagram of any size that’s allowed by the IP specification out onto the internetwork. If a router needs to send the datagram over a physical link that has a maximum transmission unit (MTU) size that is too small for the size of the datagram, it will automatically fragment the datagram and send the fragments individually so they will fit. The destination device will receive the fragments and reassemble them. I explain the basics behind this in Chapter 22.

IP 第 6 版在运作方式上最有趣的变化之一，与数据报的分片（fragmentation）和重组（reassembly）过程有关。在 IPv4 中，主机可以向互连网络发送 IP 规范所允许的任意大小的数据报。如果路由器需要通过某条物理链路发送该数据报，而该链路的最大传输单元（MTU）小于数据报的大小，路由器会自动将数据报分片并逐片发送，以适应链路限制。目的设备收到这些分片后再将其重组。我在第 22 章中解释了这一机制的基本原理。

Even though it is convenient for hosts to be able to rely on routers to automatically fragment messages as needed, it is inefficient for routers to spend time doing this. For this reason, in IPv6 developers made the decision to not allow routers to fragment datagrams. This puts the responsibility on each host to ensure that the datagrams they send out are small enough to fit over every physical network between itself and any destination. This is done either by using the IPv6 default minimum MTU of 1280, which every physical link must support, or a special Path MTU Discovery process for determining the minimum MTU between a pair of devices. Again, the full details are in Chapter 22.

尽管主机能够依赖路由器按需自动分片消息很方便，但让路由器花时间执行这项工作是低效的。因此，IPv6 的开发者决定不允许路由器对数据报进行分片。这就将责任转移到了每台主机上，由主机确保自己发出的数据报足够小，能够通过其与任何目的地之间的每一个物理网络。实现这一点有两种方式：要么使用每条物理链路都必须支持的 IPv6 默认最小 MTU（1280 字节），要么通过专门的路径 MTU 发现（Path MTU Discovery）过程来确定一对设备之间的最小 MTU。同样，完整细节请参阅第 22 章。

If an IPv6 router is not allowed to fragment an IPv6 datagram that is too large to fit on the next physical link over which it must be forwarded, what should the router do with it? The datagram can’t be forwarded, so the router has no choice but to discard it. When this happens, the router is required to report this occurrence back to the device that initially sent the datagram, using an ICMPv6 Packet Too Big message. The source device will know that it needs to fragment the datagram in order to have it successfully reach its destination.

如果 IPv6 路由器遇到一个对于下一跳物理链路而言过大的 IPv6 数据报，且不允许对其进行分片，那么路由器应该如何处理它呢？该数据报无法转发，因此路由器别无选择，只能将其丢弃。发生这种情况时，路由器必须使用 ICMPv6 分组过大（Packet Too Big）消息将这一情况报告回最初发送该数据报的设备。源设备由此就会知道，它需要对该数据报进行分片，才能使其成功到达目的地。

> **NOTE:** Recall that *packet* is a synonym for *datagram*, so you can think of this as the “Datagram Too Big” message.
>
> **注意：** 请回想一下，*packet*（分组/数据包）是 *datagram*（数据报）的同义词，因此你可以将其理解为“数据报过大”消息。

### ICMPv6 Packet Too Big Message Format / ICMPv6 分组过大消息格式

Table 34-3 and Figure 34-2 show the format for ICMPv6 Packet Too Big messages.

表 34-3 和图 34-2 展示了 ICMPv6 分组过大消息的格式。

![Table 34-3](images/table_34_3.png)

![Figure 34-2: ICMPv6 Packet Too Big message format / 图 34-2：ICMPv6 分组过大消息格式](images/fig_34_2.png)

> **KEY CONCEPT:** In IPv6, routers are not allowed to fragment datagrams that are too large to send over a physical link to which they are connected. An oversized datagram is dropped, and an ICMPv6 Packet Too Big message is sent back to the datagram’s originator to inform it of this occurrence.
>
> **核心概念：** 在 IPv6 中，不允许路由器对过大而无法通过其所连物理链路发送的数据报进行分片。超大的数据报会被丢弃，并向数据报的发起方发送一条 ICMPv6 分组过大消息，以通知其发生了这一情况。

### Applications of Packet Too Big Messages / 分组过大消息的应用

While Packet Too Big is obviously an error message, it also has another use: the implementation of Path MTU Discovery. This process, described in RFC 1981, defines a way for a device to determine the minimum MTU for a path to a destination. To perform Path MTU Discovery, the source device sends a series of test messages, decreasing the size of the datagram until it no longer receives Packet Too Big messages back in response to its tests. See Chapter 27 for a bit more detail on this.

虽然分组过大消息显然是一种错误消息，但它还有另一个用途：实现路径 MTU 发现（Path MTU Discovery）。RFC 1981 描述的这一过程定义了一种方法，使设备能够确定通往目的地的路径上的最小 MTU。为了执行路径 MTU 发现，源设备会发送一系列测试消息，并逐步减小数据报的大小，直到它不再收到针对这些测试的分组过大消息为止。有关这方面的更多细节，请参阅第 27 章。

> **NOTE:** The Packet Too Big message is new to ICMPv6. However, its use is somewhat similar to the use of the Fragmentation Needed and DF Set version of the ICMP4 Destination Unreachable message type, which is used as part of IPv4’s Path MTU Discovery feature.
>
> **注意：** 分组过大消息是 ICMPv6 新增的消息类型。不过，它的用途与 ICMPv4 目的不可达消息中的“需要分片且已设置 DF（Fragmentation Needed and DF Set）”子类型有些相似，后者在 IPv4 的路径 MTU 发现功能中使用。

Incidentally, Packet Too Big is an exception to the rule that ICMP messages are sent only in response to unicast datagrams; it may be sent in reply to an oversized multicast datagram. If this occurs, it is important to realize that some of the intended targets of the multicast may still have received it, if the path the multicast took to them did not go through the link with the small MTU that caused the error.

顺便说一下，“ICMP 消息仅针对单播数据报发送”这一规则有一个例外，那就是分组过大消息；它可能会作为对超大组播（multicast）数据报的响应而被发送。如果发生这种情况，重要的一点是要意识到：如果组播到达某些预期目标的路径没有经过那条引发错误的低 MTU 链路，那么这些目标可能仍然已经收到了该数据报。

## ICMPv6 Time Exceeded Messages / ICMPv6 超时消息

The engineers who first designed IP recognized that due to the nature of how routing works on an internetwork, there was always a danger that a datagram might get lost in the system and spend too much time being passed from one router to another. They included in IPv4 datagrams a field called Time to Live (TTL), which was intended to be set to a time value by the device sending the datagram and used as a timer to cause the datagram to be discarded if it took too long to get to its destination.

最初设计 IP 的工程师认识到，由于互连网络中路由工作机制的本质，数据报总是存在在系统中迷失、并花费过长时间在路由器之间来回传递的风险。他们在 IPv4 数据报中引入了一个名为“生存时间”（Time to Live，TTL）的字段，最初打算由发送数据报的设备将其设为一个时间值，并作为计时器使用，以便在数据报花费过长时间仍未到达目的地时将其丢弃。

Eventually, the meaning of this field was changed, so it represented not a time in seconds but the number of hops the datagram was allowed to traverse. In IPv6, the new meaning of this field was formalized when it was renamed Hop Limit. Regardless of its name, the field still has the same basic purpose: It restricts how long a datagram can exist on an internetwork by limiting the number of times routers can forward it. This is particularly designed to provide protection against router loops that may occur in large or improperly configured internetworks. An example of this situation is where Router A thinks datagrams intended for Network X should next go to Router B, which thinks they should go to Router C, which thinks they need to go to Router A. Without a Hop Limit, such datagrams would circle forever, clogging networks and never accomplishing anything useful. Figure 34-3 illustrates the router loop problem.

后来，该字段的含义发生了变化，不再表示以秒为单位的时间，而是表示允许数据报经过的跳数（hops）。在 IPv6 中，该字段被重命名为跳数限制（Hop Limit），从而正式确立了这一新含义。无论名称如何，该字段的基本目的仍然相同：通过限制路由器转发数据报的次数，来限制数据报在互连网络上的存活时间。这专门用于防范在大型或配置不当的互连网络中可能出现的路由器环路（router loops）。例如，路由器 A 认为发往网络 X 的数据报下一跳应送往路由器 B，而路由器 B 认为应送往路由器 C，路由器 C 又认为应送回路由器 A。如果没有跳数限制，这样的数据报就会永远循环下去，堵塞网络而无法完成任何有用的传输。图 34-3 演示了路由器环路问题。

Each time a router passes an IPv6 datagram, it decreases the Hop Limit field. If the value ever reaches zero, the datagram expires and is discarded. When this happens, the router that dropped the datagram sends an ICMPv6 Time Exceeded message back to the datagram’s originator to inform it that the datagram was dropped. This is basically the same as the ICMPv4 Time Exceeded message. As in the ICMPv4 case, the device receiving the message must decide whether and how to respond to receipt of the message. For example, since a device using a Hop Limit that was too low can cause the error, the device may try to resend the datagram with a higher value before concluding that there is a routing problem and giving up. (See Chapter 32 for an illustration of how TTL expiration works.)

每当路由器转发一个 IPv6 数据报时，它都会将跳数限制字段减 1。如果该值降为零，数据报就会过期并被丢弃。此时，丢弃该数据报的路由器会向数据报的发起方发回一条 ICMPv6 超时（Time Exceeded）消息，通知其数据报已被丢弃。这与 ICMPv4 的超时消息基本相同。正如 ICMPv4 中的情况一样，收到该消息的设备必须决定是否以及如何对此作出响应。例如，由于使用过低的跳数限制也可能导致此错误，该设备可能会先尝试使用更高的跳数限制值重新发送数据报，然后再断定存在路由问题并放弃。（有关 TTL 过期如何运作的图示，请参阅第 32 章。）

Just as with the ICMPv4 equivalent, there is also another time expiration situation in which ICMPv6 Time Exceeded messages are used. When an IP message is broken into fragments that are sent independently, the destination device is charged with reassembling the fragments into the original message. One or more fragments may not make it to the destination, however. To prevent the device from waiting forever, it sets a timer when the first fragment arrives. If this timer expires before all of the other fragments are also received, the device gives up on this message. The fragments are tossed out, and a Time Exceeded message is generated.

与 ICMPv4 中对应的消息一样，在另一种超时情况下也会使用 ICMPv6 超时消息。当一条 IP 消息被拆分为多个独立发送的分片时，目的设备负责将这些分片重组为原始消息。然而，可能有一个或多个分片未能到达目的地。为了防止设备无限期地等待，它会在收到第一个分片时启动一个计时器。如果在收到所有其他分片之前该计时器就到期了，设备就会放弃这条消息。这些分片会被丢弃，并生成一条超时消息。

![Figure 34-3: An example of a router loop This diagram shows a simple internetwork consisting of four networks, each of which is served by a router. It is an adaptation of Figure 23-3 from Chapter 23, but in this case, the routing tables have been set up incorrectly. Router R1 thinks that it needs to route any traffic intended for Network N4 to Router R3, which thinks it goes to Router R2, which thinks it goes back to Router R1. This means that when any device tries to send to Network N4, the datagram will circle this triangle until its Hop Limit is reached, at which point an ICMPv6 Time Exceeded message will be generated. / 图 34-3：路由器环路示例。该图展示了一个由四个网络组成的简单互连网络，每个网络各由一台路由器提供服务。它改编自第 23 章中的图 23-3，但在此例中路由表被错误配置。路由器 R1 认为所有发往网络 N4 的流量都应路由至路由器 R3，R3 认为应发往路由器 R2，而 R2 又认为应发回路由器 R1。这意味着当任何设备尝试向网络 N4 发送数据时，数据报会在这个三角形环路中不断循环，直到其跳数限制（Hop Limit）耗尽，此时便会生成一条 ICMPv6 超时消息。](images/fig_34_3.png)

### ICMPv6 Time Exceeded Message Format / ICMPv6 超时消息格式

Table 34-4 and Figure 34-4 show the format for ICMPv6 Time Exceeded messages.

表 34-4 和图 34-4 展示了 ICMPv6 超时消息的格式。

![Table 34-4](images/table_34_4.png)

![Figure 34-4: ICMPv6 Time Exceeded message format / 图 34-4：ICMPv6 超时消息格式](images/fig_34_4.png)

> **KEY CONCEPT:** Like their ICMPv4 namesakes, ICMPv6 Time Exceeded messages are sent in two different time-related circumstances. The first is if a datagram’s Hop Limit field is reduced to zero, thereby causing it to expire and the datagram to be dropped. The second is when all the pieces of a fragmented message are not received before the recipient’s reassembly timer expires.
>
> **核心概念：** 与同名的 ICMPv4 消息一样，ICMPv6 超时消息会在两种与时间相关的情况之下发送。第一种情况是数据报的跳数限制字段减为零，从而导致其过期并被丢弃。第二种情况是在接收方的重组计时器到期之前，未能收齐分片消息的所有片段。

### Applications of Time Exceeded Messages / 超时消息的应用

In IPv4, ICMP Time Exceeded messages are used both as an error message and in a clever application to implement the TCP/IP `traceroute` command. This is done by first sending a dummy datagram with a TTL value of 1, thereby causing the first hop in the route to discard the datagram and send back an ICMP Time Exceeded message. Then a second datagram is sent to the same destination with a TTL value of 2, thus causing the second device in the route to report back a Time Exceeded message, and so on.

在 IPv4 中，ICMP 超时消息既用作错误消息，又被巧妙地用于实现 TCP/IP 的 `traceroute` 命令。其做法是先发送一个 TTL 值为 1 的测试数据报，从而使路由上的第一跳丢弃该数据报并发回一条 ICMP 超时消息。然后再向同一目的地发送一个 TTL 值为 2 的第二个数据报，使路由上的第二台设备发回超时消息，依此类推。

There is an IPv6 version of `traceroute` that is sometimes called `traceroute6`. Due to the fact that IPv6 and its protocols and applications are still in development, I have not been able to confirm definitively that `traceroute6` is implemented using ICMPv6 Time Exceeded messages in the manner described earlier, but I believe this is the case (and it certainly would make sense). See Chapter 88 for more information about `traceroute`.

IPv6 也有一个版本的 `traceroute`，有时称为 `traceroute6`。由于 IPv6 及其协议和应用程序当时仍在发展中，我未能最终确认 `traceroute6` 是否完全按照上述方式使用 ICMPv6 超时消息实现，但我相信确实如此（而且这显然也合情合理）。有关 `traceroute` 的更多信息，请参阅第 88 章。

## ICMPv6 Parameter Problem Messages / ICMPv6 参数问题消息

The ICMPv6 Destination Unreachable, Packet Too Big, and Time Exceeded messages described in the previous sections are used to indicate specific error conditions to the original sender of a datagram. Recognizing that a router or host may encounter some other problem in processing a datagram that is not covered by any of these message types, ICMPv6 includes a generic error message type, just as ICMPv4 did. This is called the ICMPv6 Parameter Problem message.

前面几节介绍的 ICMPv6 目的不可达、分组过大和超时消息，都用于向数据报的原始发送方指示特定的错误状况。考虑到路由器或主机在处理数据报时可能会遇到上述消息类型均未涵盖的其他问题，ICMPv6 像 ICMPv4 一样包含了一种通用的错误消息类型，称为 ICMPv6 参数问题（Parameter Problem）消息。

As the name suggests, a Parameter Problem message indicates that a device found a problem with a parameter (another name for a datagram field) while attempting to work its way through the header (or headers) in an IPv6 datagram. This message is generated only when the error encountered is serious enough that the device could not make sense of the datagram and had to discard it. So, if an error is found that a device is able to recover from (does not need to drop the datagram), no Parameter Problem message is created.

顾名思义，参数问题消息表明设备在尝试解析 IPv6 数据报的报头（或多重报头）时，发现某个参数（即数据报字段的另一种称呼）存在问题。只有当遇到的错误严重到设备无法理解该数据报而不得不将其丢弃时，才会生成该消息。因此，如果发现的错误是设备能够从中恢复的（无需丢弃数据报），则不会创建参数问题消息。

As was the case for the ICMPv4 version of this message, the ICMPv6 message was designed to be generic, so it can indicate an error in basically any field in the original datagram. A special Pointer field is used that points to the place in that datagram where the error was encountered. By looking at the structure of the original message (which, as you may recall, is included up to a certain size in the ICMP message format), the original device can tell which field contained the problem. The Code value is also used to communicate additional general information about the nature of the problem.

与该消息的 ICMPv4 版本一样，ICMPv6 版本也被设计成通用的，因此它基本上可以指示原始数据报中任意字段出现的错误。它使用一个特殊的指针（Pointer）字段，指向该数据报中遇到错误的位置。通过查看原始消息的结构（你可能记得，ICMP 消息格式中会在一定大小限制内包含原始数据报的内容），源设备就能判断出是哪个字段存在问题。此外，Code 值也用于传达有关问题性质的更多一般信息。

### ICMPv6 Parameter Problem Message Format / ICMPv6 参数问题消息格式

Table 34-5 and Figure 34-5 show the format for ICMPv6 Parameter Problem messages.

表 34-5 和图 34-5 展示了 ICMPv6 参数问题消息的格式。

![Table 34-5](images/table_34_5.png)

![Figure 34-5: ICMPv6 Parameter Problem message format / 图 34-5：ICMPv6 参数问题消息格式](images/fig_34_5.png)

### Parameter Problem Message Interpretation Codes and the Pointer Field / 参数问题消息解释代码与指针字段

The Pointer field, which was only 8 bits wide in ICMPv4, has been widened to 32 bits in ICMPv6 in order to provide more flexibility in isolating the error. The Code value is also used somewhat differently in ICMPv6 than it was in the ICMPv4 version of this message type. In ICMPv4, the Pointer was used only when the Code field was 0, and other code values indicated other problem categories for which the Pointer field did not make sense. In ICMPv6, the Pointer field is used with all Code types to indicate the general nature of what the problem is. This means the Pointer field tells the recipient of the Parameter Problem message where the problem happened in the message, and the Code field tells it what the nature of the problem is.

在 ICMPv4 中仅 8 位宽的 Pointer 字段，在 ICMPv6 中被扩展到了 32 位，以便在定位错误时提供更大的灵活性。Code 值在 ICMPv6 中的用法也与该消息类型的 ICMPv4 版本略有不同。在 ICMPv4 中，Pointer 字段仅在 Code 字段为 0 时使用，而其他代码值表示 Pointer 字段不适用的其他问题类别。在 ICMPv6 中，Pointer 字段会与所有 Code 类型配合使用，以指示问题的一般性质。这意味着 Pointer 字段告诉参数问题消息的接收方问题发生在消息的什么位置，而 Code 字段则告诉它问题的性质是什么。

Table 34-6 shows the three Code values and provides a brief explanation of each.

表 34-6 列出了这三个 Code 值，并提供了各自的简要说明。

![Table 34-6](images/table_34_6.png)

> **KEY CONCEPT:** The ICMPv6 Parameter Problem message is a generic error message that can be used to convey an error of any type in an IP datagram. The Pointer field is used to indicate where the problem was in the original datagram to the recipient of the message.
>
> **核心概念：** ICMPv6 参数问题消息是一种通用错误消息，可用于传达 IP 数据报中任何类型的错误。Pointer 字段用于向消息接收方指明问题出现在原始数据报中的位置。

# Chapter 35: ICMPv6 Informational Message Types and Formats / 第 35 章：ICMPv6 信息报文类型与格式

In the previous chapter, we explored a number of Internet Control Message Protocol version 6 (ICMPv6) error messages. These are sent back to the originator of an Internet Protocol version 6 (IPv6) datagram when the originator detects an error it, thereby making it impossible for the error to be delivered. Like the original version of ICMP (ICMPv4), ICMPv6 also defines another message class: informational messages. These ICMPv6 messages are used not to report errors, but to allow the sharing of information required to implement various test, diagnostic, and support functions critical to the operation of IPv6.

在上一章中，我们探讨了若干互联网控制报文协议第 6 版（ICMPv6）差错报文。当检测到错误并导致数据报无法交付时，这些报文会被发回给互联网协议第 6 版（IPv6）数据报的发起端（注：原文此处表述有笔误）。与原始版本的 ICMP（ICMPv4）一样，ICMPv6 也定义了另一类报文：信息报文。这些 ICMPv6 报文并非用于报告错误，而是用于共享实现各种对 IPv6 运行至关重要的测试、诊断和辅助功能所必需的信息。

In this chapter, I describe eight different ICMPv6 informational messages in five topics (six of these messages are used in matching pairs, and the pairs are described together). I begin by describing ICMPv6 Echo Request and Echo Reply messages, which are used for network connectivity testing. I explain the format of Router Advertisement and Router Solicitation messages, which are used to let hosts discover local routers and learn necessary parameters from them. I then describe ICMPv6 Neighbor Advertisement and Neighbor Solicitation messages, which are used for various communications between hosts on a local network, including IPv6 address resolution. I discuss IPv6 Redirect messages, which let routers inform hosts of better first-hop routers, and IPv6 Router Renumbering messages.

在本章中，我将分五个主题介绍八种不同的 ICMPv6 信息报文（其中六种报文成对使用，因此将成对的报文放在一起介绍）。我首先介绍用于网络连通性测试的 ICMPv6 回显请求（Echo Request）和回显应答（Echo Reply）报文；接着解释用于让主机发现本地路由器并从中获取必要参数的路由器通告（Router Advertisement）和路由器请求（Router Solicitation）报文的格式；然后介绍用于本地网络主机之间各种通信（包括 IPv6 地址解析）的 ICMPv6 邻居通告（Neighbor Advertisement）和邻居请求（Neighbor Solicitation）报文；最后讨论让路由器告知主机更优第一跳路由器的 IPv6 重定向（Redirect）报文，以及 IPv6 路由器重新编号（Router Renumbering）报文。

Several of the ICMPv6 informational messages include additional information that is either optional, recommended, or mandatory, depending on the circumstances under which the message is generated. Some of these are shared between message types, so they are described in a separate topic at the end of the chapter.

有几种 ICMPv6 信息报文包含额外信息，根据生成报文时的具体情况，这些信息可能是可选的、建议的或必需的。其中一些额外信息在多种报文类型之间共享，因此在本章末尾作为单独的主题进行介绍。

In IPv4, the use of many of the ICMP informational messages was described in a variety of different standards. In IPv6, many of the functions using informational messages have been gathered together and formalized in the IPv6 Neighbor Discovery (ND) protocol. The solicitation and advertisement of local routers and neighboring hosts, as well as the communication of redirection information are both examples of activities for which ND is responsible. In fact, five of the ICMP messages described in this chapter are actually defined in the ND standard, RFC 2461.

在 IPv4 中，许多 ICMP 信息报文的使用方式分散在各种不同的标准中描述。在 IPv6 中，许多使用信息报文的功能已经被集中起来，并在 IPv6 邻居发现（ND）协议中正式规范化。本地路由器和邻居主机的请求与通告，以及重定向信息的传递，都是 ND 负责的活动示例。事实上，本章介绍的五种 ICMP 报文实际上是在 ND 标准 RFC 2461 中定义的。

> **[Related Information / 相关信息]** Neighbor Discovery (ND) and ICMPv6 are obviously closely related, given that ND describes the use of several of the ICMP messages: Router Advertisement, Router Solicitation, Neighbor Advertisement, Neighbor Solicitation, and Redirect. Thus, just as ICMPv4 is an important assistant to IPv4, both ICMPv6 and ND are important helpers for IPv6. In this book, I provide most of the description of how these messages are used in the next chapter, which discusses ND. In this chapter, I provide only a brief summary of their use, while focusing primarily on message format and the meaning of each of the fields in that format.
>
> 鉴于 ND 描述了多种 ICMP 报文（路由器通告、路由器请求、邻居通告、邻居请求和重定向）的使用方式，邻居发现（ND）与 ICMPv6 显然关系密切。因此，正如 ICMPv4 是 IPv4 的重要助手一样，ICMPv6 和 ND 都是 IPv6 的重要帮手。在本书中，我将关于这些报文如何使用的大部分说明放在讨论 ND 的下一章中。在本章中，我仅简要总结它们的用途，而主要关注报文格式以及该格式中每个字段的含义。

## ICMPv6 Echo Request and Echo Reply Messages / ICMPv6 回显请求与回显应答报文

IP is a relatively simple protocol that does not include any method for performing tests between devices to help in diagnosing internetwork problems. This means that this job, like other support tasks, falls to ICMP. The simplest test performed when there is a problem using TCP/IP is usually a check that a pair of devices is able to send datagrams to each other. This is most often done by an initiating device that sends a test message to a second device, which receives it and replies back to tell the first device it received the message.

IP 是一个相对简单的协议，不包含任何在设备之间执行测试以帮助诊断互联网络问题的方法。这意味着这项工作和其他辅助任务一样，都落在了 ICMP 身上。使用 TCP/IP 出现问题时执行的最简单测试，通常是检查一对设备是否能够相互发送数据报。这通常通过由发起设备向第二台设备发送一条测试报文来完成，第二台设备收到报文后发回响应，告知第一台设备已收到该报文。

Like ICMPv4, ICMPv6 includes a pair of messages specifically for connection testing. To use them, Device A begins the test process by sending an ICMPv4 Echo Request message to Device B, which responds back to Device A with an Echo Reply message. When Device A receives this message, it knows that it is able to communicate (both send and receive) successfully with Device B.

与 ICMPv4 一样，ICMPv6 包含一对专门用于连接测试的报文。使用时，设备 A 首先向设备 B 发送一条 ICMPv6 回显请求（Echo Request）报文（注：原文误写为 ICMPv4）以启动测试过程，设备 B 则向设备 A 返回一条回显应答（Echo Reply）报文。当设备 A 收到该报文时，它就知道自己能够成功地与设备 B 进行双向通信（既能发送也能接收）。

> **[Note / 注意]** In ICMPv4 the first message type was named just Echo but was often called Echo Request. In ICMPv6, Request is part of the formal message name—a modest but useful improvement from a clarity standpoint.
>
> 在 ICMPv4 中，第一条报文类型仅命名为 Echo，但常被称为 Echo Request。在 ICMPv6 中，Request 成为了正式报文名称的一部分——从清晰度角度来看，这是一个不大但很实用的改进。

### ICMPv6 Echo and Echo Reply Message Format / ICMPv6 回显请求与回显应答报文格式

The format for ICMPv6 Echo Request and Echo Reply messages is very similar to that of the ICMPv4 version, as shown in Table 35-1 and Figure 35-1.

ICMPv6 回显请求和回显应答报文的格式与 ICMPv4 版本非常相似，如表 35-1 和图 35-1 所示。

![Table 35-1](images/table_35_1.png)

![Figure 35-1: ICMPv6 Echo Request and Echo Reply message format / 图 35-1：ICMPv6 回显请求与回显应答报文格式](images/fig_35_1.png)

It is often necessary to match an Echo Reply message with the Echo Request message that led to it being generated. Two special fields are used within the format of these messages to allow Echo Request and Echo Reply messages to be matched together, and to allow a sequence of messages to be exchanged. The Identifier field is provided so that a particular test session can be identified, and the Sequence Number field allows a series of tests in a session to be numbered. The use of both fields is optional.

通常需要将回显应答报文与触发其生成的回显请求报文进行匹配。这些报文的格式中使用了两个特殊字段，以便将回显请求和回显应答报文配对在一起，并允许交换一系列报文。标识符（Identifier）字段用于标识特定的测试会话，而序列号（Sequence Number）字段允许对会话中的一系列测试进行编号。这两个字段的使用都是可选的。

### Application of Echo and Echo Reply Messages / 回显请求与回显应答报文的应用

ICMPv6 Echo Request and Echo Reply messages are used via the IPv6 version of the IP ping utility, which is commonly called ping6. Like its IPv4 predecessor, this utility allows an administrator to configure a number of test options to perform either a simple or rigorous test of the connection between a pair of devices. See Chapter 88 for a full explanation.

ICMPv6 回显请求和回显应答报文通过 IP ping 实用程序的 IPv6 版本（通常称为 `ping6`）来使用。与其 IPv4 前身一样，该实用程序允许管理员配置许多测试选项，以对一对设备之间的连接执行简单或严格的测试。完整说明请参见第 88 章。

> **[Key Concept / 核心概念]** ICMPv6 Echo Request and Echo Reply messages are used to facilitate network reachability testing. A device tests its ability to communicate with another by sending it an Echo Request message and waiting for an Echo Reply in response. The ping utility, a widely used diagnostic tool in TCP/IP internetworks, makes use of these messages.
>
> ICMPv6 回显请求和回显应答报文用于促进网络可达性测试。设备通过向另一台设备发送回显请求报文并等待其返回回显应答报文，来测试自身与对方通信的能力。TCP/IP 互联网络中广泛使用的诊断工具 `ping` 就利用了这些报文。

## ICMPv6 Router Advertisement and Router Solicitation Messages / ICMPv6 路由器通告与路由器请求报文

At the highest level, we can separate IP devices into two groups: hosts and routers. Both participate in the use of the internetwork, but they have different roles. An important IP principle related to this division is that routers take care of routing—moving data between networks—while hosts generally don’t need to worry about this job. Hosts rely on the routers on their local networks to facilitate communication to all other hosts except those on the local network.

在最高层次上，我们可以将 IP 设备分为两组：主机和路由器。两者都参与互联网络的使用，但扮演着不同的角色。与这种分工相关的一个重要 IP 原则是：路由器负责路由——在网络之间移动数据——而主机通常不需要操心这项工作。除了本地网络上的主机外，主机依赖本地网络上的路由器来完成与其他所有主机的通信。

The implications of this are clear: A host cannot really use an internetwork until it knows the identity of at least one local router and the method by which that router is to be used. In IPv4, a technique known as Router Discovery was invented, which provides a means by which a host can locate a router and learn important parameters related to the operation of the local network. Router Discovery in IPv6 works in a very similar manner by having routers send Router Advertisement messages both on a regular basis and in response to hosts prompting for them using Router Solicitation messages. The Router Discovery function has been incorporated into the ND protocol, where it is part of a larger class of tools that I call host–Router Discovery functions.

这一点的含义很明确：在知道至少一台本地路由器的身份以及使用该路由器的方法之前，主机无法真正使用互联网络。在 IPv4 中，发明了一种称为“路由器发现”（Router Discovery）的技术，它为主机提供了一种定位路由器并了解与本地网络运行相关的重要参数的方法。IPv6 中的路由器发现工作方式非常相似：路由器既会定期发送路由器通告（Router Advertisement）报文，也会在主机使用路由器请求（Router Solicitation）报文发出提示时进行响应。路由器发现功能已被纳入 ND 协议，成为我称之为“主机—路由器发现”（host–Router Discovery）功能这一更大工具类别的一部分。

### ICMPv6 Router Advertisement Message Format / ICMPv6 路由器通告报文格式

The ICMPv6 Router Advertisement and Router Solicitation messages are fairly similar to their counterparts in ICMPv4. The main differences are in the parameters that are communicated. Since routers are responsible for a few more functions in IPv6 than they are in IPv4, the Router Advertisement message in ICMPv6 has a few more fields than the older version.

ICMPv6 路由器通告和路由器请求报文与 ICMPv4 中的对应报文相当相似。主要差异在于所传递的参数。由于路由器在 IPv6 中承担的功能比在 IPv4 中多一些，因此 ICMPv6 中的路由器通告报文比旧版本多出几个字段。

The format of an ICMPv6 Router Advertisement message is described in Table 35-2 and shown in Figure 35-2.

ICMPv6 路由器通告报文的格式如表 35-2 所述，并如图 35-2 所示。

![Figure 35-2: ICMPv6 Router Advertisement message format / 图 35-2：ICMPv6 路由器通告报文格式](images/fig_35_2.png)

![Table 35-2](images/table_35_2.png)

![Table 35-3](images/table_35_3.png)

### ICMPv6 Router Solicitation Message Format / ICMPv6 路由器请求报文格式

The format of an ICMPv6 Router Solicitation message is shown in Table 35-4 and Figure 35-3.

ICMPv6 路由器请求报文的格式如表 35-4 和图 35-3 所示。

![Table 35-4](images/table_35_4.png)

![Figure 35-3: ICMPv6 Router Solicitation message format / 图 35-3：ICMPv6 路由器请求报文格式](images/fig_35_3.png)

### Addressing of Router Advertisement and Router Solicitation Messages / 路由器通告与路由器请求报文的寻址

Router Solicitation messages are normally sent to the IPv6 “all routers” multicast address; this is the most efficient method, because routers are required to subscribe to this multicast address while hosts will ignore it. A routine (unsolicited) Router Advertisement message is sent to all devices using the “all nodes” multicast address for the local network. A Router Advertisement message that is sent in response to a Router Solicitation message goes in unicast back to the device that sent the solicitation.

路由器请求报文通常发送到 IPv6 的“所有路由器”（all routers）组播地址；这是最高效的方法，因为路由器必须订阅该组播地址，而主机则会忽略它。常规（非请求触发的）路由器通告报文则使用本地网络的“所有节点”（all nodes）组播地址发送给所有设备。作为对路由器请求报文的响应而发送的路由器通告报文，则以单播方式发回给发送该请求的设备。

> **[Key Concept / 核心概念]** ICMPv6 Router Advertisement messages are sent regularly by IPv6 routers to inform hosts of their presence and characteristics, and to provide hosts with parameters that they need to function properly on the local network. A host that wants to find out immediately which routers are present may send a Router Solicitation message, which will prompt listening routers to send out Router Advertisements.
>
> IPv6 路由器定期发送 ICMPv6 路由器通告报文，以告知主机它们的存在和特性，并为主机提供在本地网络上正常运行所需的参数。想要立即了解有哪些路由器存在的主机可以发送一条路由器请求报文，这将促使正在监听的路由器发回路由器通告报文。

## ICMPv6 Neighbor Advertisement and Neighbor Solicitation Messages / ICMPv6 邻居通告与邻居请求报文

The previous section described the Router Advertisement and Router Solicitation messages, which are used to facilitate host–Router Discovery functions as part of the IPv6 ND protocol. The other main group of tasks for which ND is responsible relates to the exchange of information between neighboring hosts on the same network. I call these host-host communication or host-host discovery functions.

上一节介绍了路由器通告和路由器请求报文，它们作为 IPv6 ND 协议的一部分，用于支持主机—路由器发现功能。ND 负责的另一大类主要任务与同一网络上相邻主机之间的信息交换有关。我称之为“主机—主机通信”或“主机—主机发现”功能。

Arguably, the most important additions to the ND protocol are the functions that formalize the exchange of parameters and the methods that determine the existence of neighboring hosts. These tasks include the new method of address resolution in IPv6 as well as the processes of next-hop determination and neighbor unreachability detection. They require the use of two ICMPv6 messages: the Neighbor Solicitation message and the Neighbor Advertisement message.

可以说，ND 协议中最重要的新增功能是规范化参数交换以及确定邻居主机存在性的方法。这些任务包括 IPv6 中新的地址解析方法，以及下一跳确定（next-hop determination）和邻居不可达检测（neighbor unreachability detection）过程。它们需要使用两种 ICMPv6 报文：邻居请求（Neighbor Solicitation）报文和邻居通告（Neighbor Advertisement）报文。

The Neighbor Solicitation message allows a device to check that a neighbor exists and is reachable, and lets a device initiate address resolution. The Neighbor Advertisement message confirms the existence of a host or router, and also provides layer 2 address information when needed. As you can see, these two messages are comparable to the Router Advertisement and Router Solicitation messages, but they are used differently and include different parameters.

邻居请求报文允许设备检查邻居是否存在且可达，并让设备发起地址解析。邻居通告报文用于确认主机或路由器的存在，并在需要时提供第 2 层地址信息。可以看到，这两种报文可以与路由器通告和路由器请求报文相类比，但它们的用途不同，包含的参数也不同。

### ICMPv6 Neighbor Advertisement Message Format / ICMPv6 邻居通告报文格式

The format for the Neighbor Advertisement message is shown in Table 35-5 and Figure 35-4.

邻居通告报文的格式如表 35-5 和图 35-4 所示。

![Table 35-5](images/table_35_5.png)

![Figure 35-4: ICMPv6 Neighbor Advertisement message format / 图 35-4：ICMPv6 邻居通告报文格式](images/fig_35_4.png)

![Table 35-6](images/table_35_6.png)

### ICMPv6 Neighbor Solicitation Message Format / ICMPv6 邻居请求报文格式

The Neighbor Solicitation message format is much simpler, as shown in Table 35-7 and Figure 35-5.

邻居请求报文的格式要简单得多，如表 35-7 和图 35-5 所示。

![Table 35-7](images/table_35_7.png)

![Figure 35-5: ICMPv6 Neighbor Solicitation message format / 图 35-5：ICMPv6 邻居请求报文格式](images/fig_35_5.png)

### Addressing of Neighbor Advertisement and Neighbor Solicitation Messages / 邻居通告与邻居请求报文的寻址

Neighbor Solicitation messages are sent either unicast to the address of the target device or to the solicited-node multicast address of the target. This latter address is a special type that’s used to allow a device to send a multicast that will be heard by the target whose address it is trying to resolve, but won’t be heard by most other devices; it is explained in Chapter 25, which describes IPv6 address resolution.

邻居请求报文既可以单播发送到目标设备的地址，也可以发送到目标的请求节点（solicited-node）组播地址。后者是一种特殊类型的地址，它允许设备发送一条组播报文，该报文会被正在尝试解析其地址的目标设备收到，但不会被大多数其他设备收到；关于它的说明请参见介绍 IPv6 地址解析的第 25 章。

When a Neighbor Advertisement message is generated in response to a Neighbor Solicitation message, it is sent unicast back to the device that sent the Solicitation message, unless that message was sent from the unspecified address, in which case it is multicast to the “all nodes” multicast address. If the Neighbor Advertisement message is sent unsolicited (for example, by a device that wishes to inform others of a change in link-layer address), it is sent to the “all nodes” multicast address.

当邻居通告报文作为对邻居请求报文的响应而生成时，它会以单播方式发回给发送该请求报文的设备，除非该请求报文是从未指定地址（unspecified address）发送的——在这种情况下，通告报文将被组播到“所有节点”组播地址。如果邻居通告报文是未经请求而主动发送的（例如，某台设备希望通知其他设备其链路层地址发生了变化），它将被发送到“所有节点”组播地址。

> **[Key Concept / 核心概念]** ICMPv6 Neighbor Advertisement and Neighbor Solicitation messages are similar in many ways to the Router Advertisement and Router Solicitation messages. However, rather than being used to communicate parameters from routers to hosts, they are used for various types of communication between hosts on a physical network, such as address resolution, next-hop determination, and neighbor unreachability detection.
>
> ICMPv6 邻居通告和邻居请求报文在许多方面与路由器通告和路由器请求报文相似。然而，它们并不是用于从路由器向主机传递参数，而是用于物理网络上主机之间的各种通信，例如地址解析、下一跳确定和邻居不可达检测。

## ICMPv6 Redirect Messages / ICMPv6 重定向报文

Because of the different roles of routers and hosts in an IPv6 internetwork, hosts don’t need to know very much about routes. They send datagrams intended for destinations on the local network directly, while they send those for other networks to their local routers and let them “do the driving,” so to speak.

由于路由器和主机在 IPv6 互联网络中扮演着不同的角色，主机不需要了解太多关于路由的信息。它们将发往本地网络目的地址的数据报直接发送出去，而将发往其他网络的数据报交给本地路由器，可谓让路由器“掌舵驾驶”。

If a local network has only a single router, it will send all such nonlocal traffic to that router. If it has more than one local router, the host then must decide which router to use for which traffic. In general terms, a host will not know the most efficient choice of router for every type of datagram it may need to send. In fact, many nodes start out with a limited routing table that says to send everything to a single default router, even if there are several routers on the network.

如果本地网络中只有一台路由器，主机就会将所有此类非本地流量发送给该路由器。如果存在多台本地路由器，主机就必须决定对哪些流量使用哪台路由器。一般来说，主机并不知道对于它可能需要发送的每一种数据报而言，哪台路由器是最有效的选择。事实上，即使网络上有好几台路由器，许多节点在启动时也只有一个简单的路由表，指示将所有非本地流量都发送到同一台默认路由器。

When a router receives datagrams destined for certain networks, it may realize that it would be more efficient if a host to a different router on the local network sent such traffic. If so, it will invoke the Redirect function by sending an ICMPv6 Redirect message to the device that sent the original datagram. This is the last of the functions that is performed in IPv6 by the ND protocol and is explained in Chapter 36.

当路由器收到发往某些网络的数据报时，它可能会意识到：如果主机将此类流量发送到本地网络上的另一台路由器，效率会更高。在这种情况下，它将通过向发送原始数据报的设备发送一条 ICMPv6 重定向（Redirect）报文来调用重定向功能。这是 IPv6 中由 ND 协议执行的最后一项功能，将在第 36 章中进行解释。

> **[Note / 注意]** In ICMPv6, the Redirect message is informational and no longer considered an error message as it was in ICMPv4.
>
> 在 ICMPv6 中，重定向报文属于信息报文，不再像在 ICMPv4 中那样被视为差错报文。

### ICMPv6 Redirect Message Format / ICMPv6 重定向报文格式

The format of ICMPv6 Redirect messages is shown in Table 35-8 and Figure 35-6.

ICMPv6 重定向报文的格式如表 35-8 和图 35-6 所示。

![Table 35-8](images/table_35_8.png)

![Table 35-8 (continued)](images/table_35_8_cont.png)

![Figure 35-6: ICMPv6 Redirect message format / 图 35-6：ICMPv6 重定向报文格式](images/fig_35_6.png)

Redirect messages are always sent in unicast to the address of the device that originally sent the datagram that originally created the Redirect message.

重定向报文总是以单播方式发送到最初发出触发该重定向报文的数据报的设备地址。

### Application of Redirect Messages / 重定向报文的应用

The Redirect message has always been somewhat of an oddball. In ICMPv4, it is considered an error message, but this makes it different from other error messages. For one thing, it’s not really an error, since it doesn’t represent a failure to deliver, only an inefficiency in doing so. For this reason, in ICMPv6 it was moved into the set of informational message types. Here, too, it doesn’t really fit in with the others, since it is sent in reaction to a regular IP message, and it also includes a copy of (part of) the datagram that spawned it, as error messages do.

重定向报文一直显得有些“另类”。在 ICMPv4 中，它被视为差错报文，但这使它与其他差错报文有所不同。首先，它并不是真正的错误，因为它并不代表交付失败，而只是代表交付效率不高。出于这个原因，在 ICMPv6 中，它被移到了信息报文类型集合中。然而在这里，它与其他报文也并不完全契合，因为它是作为对常规 IP 报文的反应而发送的，而且像差错报文一样，它也包含触发它的那个数据报（的一部分）的副本。

> **[Key Concept / 核心概念]** ICMPv6 Redirect messages are used by a router to inform a host of a better router to use for future datagrams that were sent to a particular host or network. They are not used to alter routes between routers, however.
>
> ICMPv6 重定向报文由路由器用来通知主机：对于后续发往特定主机或网络的数据报，应该使用哪台更优的路由器。然而，它们并不用于改变路由器之间的路由。

## ICMPv6 Router Renumbering Messages / ICMPv6 路由器重新编号报文

One of the more interesting decisions made in IPv6 was the selection of a very large 128-bit address size. This provides an address space far larger than what humans are ever likely to need, and probably larger than needed for IPv6, strictly speaking. What this wealth of bits provides is the flexibility to assign meaning to different bits in the address structure. This, in turn, serves as the basis for important features such as the autoconfiguration and automated renumbering of IPv6 addresses.

IPv6 中比较有趣的决策之一是选择了非常庞大的 128 位地址长度。这提供了一个远远超过人类实际可能需要的地址空间，严格来说甚至可能超过了 IPv6 本身所需的大小。如此丰富的比特位所带来的，是为地址结构中不同位赋予含义的灵活性。这反过来又成为 IPv6 地址自动配置和自动重新编号等重要功能的基础。

### IPv6 Router Renumbering / IPv6 路由器重新编号

The renumbering feature in IPv6 is of particular interest to network administrators, since it has the potential to make large network migrations and merges much simpler. In August 2000, the IETF published RFC 2894, “Router Renumbering for IPv6,” which describes a similar technique that allows routers in an autonomous system to be renumbered by giving them new prefixes (network identifiers).

IPv6 中的重新编号功能特别受网络管理员关注，因为它有潜力使大型网络的迁移和合并变得简单得多。2000 年 8 月，IETF 发布了 RFC 2894《Router Renumbering for IPv6》（IPv6 路由器重新编号），其中描述了一种类似的技术，允许通过赋予新前缀（网络标识符）来对自治系统中的路由器进行重新编号。

Router renumbering is actually a fairly simple process, especially if we avoid the gory details, which is exactly what I intend to do. A network administrator uses a device on the internetwork to generate one or more Router Renumbering Command messages. These messages provide a list of prefixes of routers that are to be renumbered. Each router processes these messages to see if the addresses on any of their interfaces match the specified prefixes. If so, they change the matched prefixes to the new ones specified in the message. Additional information is also included in the Router Renumbering Command message to control how and when the renumbering is done.

路由器重新编号实际上是一个相当简单的过程，尤其是当我们避开繁琐的底层细节时——而这正是我打算做的。网络管理员使用互联网络上的某台设备生成一条或多条路由器重新编号命令（Router Renumbering Command）报文。这些报文提供了待重新编号的路由器前缀列表。每台路由器都会处理这些报文，查看其任意接口上的地址是否与指定的前缀匹配。如果匹配，它们就会将匹配的前缀更改为报文中指定的新前缀。路由器重新编号命令报文中还包含额外信息，用于控制重新编号的方式和时机。

If requested, each router processing a Command message will respond with a Router Renumbering Result message. This serves as feedback to the originator of the Command message, indicating whether the renumbering was successful, and what changes, if any, were made.

如果有请求，每台处理命令报文的路由器都会返回一条路由器重新编号结果（Router Renumbering Result）报文作为响应。这用于向命令报文的发起方提供反馈，指明重新编号是否成功以及进行了哪些更改（如果有）。

The router renumbering standard also defines a few important management features. Many of these reflect the great power of something that can mass-renumber routers, and hence, they represent the potential for such power to be abused. Command messages may be sent in a test mode, in which they are processed but the renumbering is not actually done. Messages include a sequence number to guard against replay attacks, and a special Sequence Number Reset message can be used to reset the sequence number information that was previously sent. For added security, the standard specifies that messages be authenticated and have their identity checked.

路由器重新编号标准还定义了一些重要的管理功能。其中许多功能反映了能够批量对路由器进行重新编号这一强大能力，因而也体现了这种能力可能被滥用的风险。命令报文可以在测试模式下发送，在这种模式下报文会被处理，但不会实际执行重新编号。报文包含一个序列号以防止重放攻击，并且可以使用特殊的序列号重置（Sequence Number Reset）报文来重置先前发送的序列号信息。为了增强安全性，该标准规定报文必须经过身份验证并检查其身份。

### ICMPv6 Router Renumbering Message Format / ICMPv6 路由器重新编号报文格式

The format of Router Renumbering messages is shown in Table 35-9 and Figure 35-7.

路由器重新编号报文的格式如表 35-9 和图 35-7 所示。

![Figure 35-7: ICMPv6 Router Renumbering message format / 图 35-7：ICMPv6 路由器重新编号报文格式](images/fig_35_7.png)

![Table 35-9](images/table_35_9.png)

![Table 35-9 (continued)](images/table_35_9_cont.png)

Table 35-10 shows the Router Renumbering Message flags. The first four flags (T, R, A, and S) control the operation of Command messages. They are just copied verbatim in a Result message from the Command message that led to the Result message being created. The P flag is used only in Result messages (0 in Command messages).

表 35-10 显示了路由器重新编号报文标志位。前四个标志位（T、R、A 和 S）控制命令报文的操作；在结果报文中，它们只是原封不动地从触发该结果报文的命令报文中复制而来。P 标志位仅在结果报文中使用（在命令报文中为 0）。

![Table 35-10](images/table_35_10.png)

### Addressing of Router Renumbering Messages / 路由器重新编号报文的寻址

Since Router Renumbering messages are intended for all routers on a site, they are normally sent to the “all routers” multicast address, using either link-local or site-local scope. They may also be sent to local unicast addresses.

由于路由器重新编号报文是面向站点上所有路由器的，因此它们通常使用链路本地（link-local）或站点本地（site-local）范围发送到“所有路由器”组播地址。它们也可以发送到本地单播地址。

## ICMPv6 Informational Message Options / ICMPv6 信息报文选项

Each of the five ICMPv6 informational message types defined and used by the protocol has an Options field into which one or more options may be inserted. This probably isn’t the best name for these sets of data, since they are only optional in certain cases. In fact, in some cases the option is actually the entire point of the message. For example, a Neighbor Advertisement message containing a link-layer address for address resolution carries it in an Options field, but the message wouldn’t be of much use without it!

该协议定义和使用的五种 ICMPv6 信息报文类型各自都有一个“选项”（Options）字段，可以在其中插入一个或多个选项。对于这些数据集合来说，“选项”可能并不是最贴切的名称，因为它们仅在某些情况下才是真正可选的。事实上，在有些情况下，选项本身就是整个报文的核心目的。例如，用于地址解析并包含链路层地址的邻居通告报文，就是在 Options 字段中携带该地址的；如果没有这个选项，这条报文也就没什么用处了！

Each option has its own structure of subfields based on the classic type, length, and value triplet used in many message formats. The Type subfield indicates the option type, and the Length field indicates its length, so that the device processing the option can determine where it ends. The value may be contained in one or more fields, which hold the actual information for which the option is being used.

每个选项都有其自己的子字段结构，基于许多报文格式中使用的经典“类型—长度—值”（TLV）三元组。Type 子字段指示选项类型，Length 字段指示其长度，以便处理该选项的设备能够确定它的结束位置。值（value）可以包含在一个或多个字段中，保存着该选项所用于携带的实际信息。

Some options are used for only one kind of ICMPv6 message; others are used for more than one variety. So, they are best thought of as modular components used in different types of messages as needed. I describe the format of each of these five options in the following sections.

有些选项仅用于一种 ICMPv6 报文；其他选项则用于多种报文。因此，最好将它们视为根据需要在不同类型报文中使用的模块化组件。我将在以下各节中介绍这五种选项各自的格式。

### Source Link-Layer Address Option Format / 源链路层地址选项格式

The Source Link-Layer Address Option carries the link-layer address of a device sending an ICMPv6 message, as shown in Table 35-11 and Figure 35-8. It’s used in Router Advertisement, Router Solicitation, and Neighbor Solicitation messages.

源链路层地址选项（Source Link-Layer Address Option）携带发送 ICMPv6 报文的设备的链路层地址，如表 35-11 和图 35-8 所示。它用于路由器通告、路由器请求和邻居请求报文中。

![Table 35-11](images/table_35_11.png)

![Figure 35-8: ICMPv6 Source Link-Layer Address option format / 图 35-8：ICMPv6 源链路层地址选项格式](images/fig_35_8.png)

### Target Link-Layer Address Option Format / 目标链路层地址选项格式

The Target Link-Layer Address option carries the link-layer address corresponding to the Target Address field in Neighbor Advertisement and Redirect messages. Its format is shown in Table 35-12 and Figure 35-9.

目标链路层地址选项（Target Link-Layer Address option）携带邻居通告和重定向报文中与目标地址（Target Address）字段对应的链路层地址。其格式如表 35-12 和图 35-9 所示。

![Table 35-12](images/table_35_12.png)

![Figure 35-9: ICMPv6 Target Link-Layer Address option format / 图 35-9：ICMPv6 目标链路层地址选项格式](images/fig_35_9.png)

### Prefix Information Option Format / 前缀信息选项格式

The Prefix Information option provides a prefix and related information in Router Advertisement messages. This is the longest and most complex of the options, as you can see in Table 35-13 and Figure 35-10.

前缀信息选项（Prefix Information option）在路由器通告报文中提供前缀及相关信息。如表 35-13 和图 35-10 所示，这是所有选项中最长、最复杂的一个。

![Table 35-13](images/table_35_13.png)

![Table 35-13 (continued)](images/table_35_13_cont.png)

![Figure 35-10: ICMPv6 Prefix Information option format / 图 35-10：ICMPv6 前缀信息选项格式](images/fig_35_10.png)

![Table 35-14](images/table_35_14.png)

### Redirected Header Option Format / 重定向首部选项格式

In a Redirect message, the Redirected Header option provides a copy of the original message (or a portion of it) that led to the Redirect message being generated. This option’s format is shown in Table 35-15 and Figure 35-11.

在重定向报文中，重定向首部选项（Redirected Header option）提供触发该重定向报文的原始报文（或其一部分）的副本。该选项的格式如表 35-15 和图 35-11 所示。

![Table 35-15](images/table_35_15.png)

![Figure 35-11: ICMPv6 Redirected Header option format / 图 35-11：ICMPv6 重定向首部选项格式](images/fig_35_11.png)

### MTU Option Format / MTU 选项格式

The MTU option lets a router convey a recommended MTU value in Router Advertisement messages. Its format is shown in Table 35-16 and Figure 35-12.

MTU 选项允许路由器在路由器通告报文中传递建议的 MTU 值。其格式如表 35-16 和图 35-12 所示。

![Table 35-16](images/table_35_16.png)

![Figure 35-12: ICMPv6 MTU option format / 图 35-12：ICMPv6 MTU 选项格式](images/fig_35_12.png)

# Chapter 36: IPv6 Neighbor Discovery (ND) Protocol / 第 36 章：IPv6 邻居发现（ND）协议

The new Internet Protocol version 6 (IPv6) represents an evolution of the venerable IP. It maintains the same basic operational principles of IPv4, but makes some important modifications, particularly in the area of addressing. In fact, some of the more significant changes in IPv6 are actually not in IP itself, but in the protocols that support IP. One of the most interesting of these was the creation of an entirely new support protocol for IPv6. It combines several tasks previously performed by other protocols in IPv4, adds some new functions, and makes numerous improvements to the whole package. This new standard is called the IPv6 Neighbor Discovery (ND) protocol.

新的互联网协议第 6 版（IPv6）代表了历史悠久的 IP 协议的演进。它保留了 IPv4 的基本运作原则，但在某些方面（尤其是寻址领域）作出了重要修改。事实上，IPv6 中一些更为重大的变化并不在于 IP 本身，而在于支持 IP 的协议。其中最有趣的一项变化，是为 IPv6 创建了一个全新的支持协议。它将此前在 IPv4 中由其他协议执行的若干任务整合在一起，增加了一些新功能，并对整个机制进行了大量改进。这一新标准被称为 IPv6 邻居发现（Neighbor Discovery，简称 ND）协议。

In this chapter, I describe the new ND protocol used in IPv6. I begin with an overview of the protocol, discussing its history, the motivation for its creation, and the standards that define it. I then describe its operation in general terms, listing the fundamental functions that ND performs, the three groups these functions fit into, and the Internet Control Message Protocol version 6 (ICMPv6) message types used to carry them out. I describe the key differences between ND and the way that its functions were carried out in IPv4. I then provide more information on the three functional groups in ND: those that involve discovery of important internetwork information from routers, those that are related to address resolution and neighbor communication between hosts, and finally, those involved with router redirection.

在本章中，我将介绍 IPv6 中使用的这一全新 ND 协议。首先，我将对该协议进行概述，讨论其历史背景、创建动机以及定义它的相关标准。接着，我将从整体上描述其运作方式，列出 ND 执行的基本功能、这些功能所归属的三个功能组，以及用于实现这些功能的互联网控制消息协议第 6 版（ICMPv6）消息类型。随后，我将说明 ND 与 IPv4 中相应功能实现方式之间的关键差异。最后，我将更详细地介绍 ND 的三个功能组：从路由器发现重要互连网络信息的功能、与地址解析及主机间邻居通信相关的功能，以及与路由器重定向相关的功能。

> **BACKGROUND INFORMATION:** This chapter assumes basic comprehension of IPv6, which, in turn, requires understanding IPv4. ND uses ICMPv6 messages, so I reference Chapters 31 to 35, which discuss them. Finally, since ICMP performs some of the functions done by the Address Resolution Protocol (ARP) in IPv4, you may need to refer to Chapter 13 if you’re unfamiliar with ARP’s operation.
>
> **背景知识：** 本章假定读者已基本理解 IPv6，而这反过来又要求理解 IPv4。由于 ND 使用 ICMPv6 消息，因此文中会引用讨论这些消息的第 31 至 35 章。最后，由于 ICMPv6 执行了部分在 IPv4 中由地址解析协议（ARP）完成的任务，如果你不熟悉 ARP 的工作原理，可能需要参阅第 13 章。

## IPv6 ND Overview / IPv6 ND 概述

The purpose of network layer protocols like IP is to provide a means of connecting together individual local networks to create a much larger internetwork. To higher-layer protocols and to users, this internetwork behaves in most respects as if it were a single large network, because the lower layers hide the details that hold together the individual networks. Any device can send information to any other regardless of where it is located, and like magic, it will work—at least most of the time.

像 IP 这样的网络层协议，其目的是提供一种将各个独立的本地网络连接起来以构成更大互连网络的方法。对于高层协议和用户而言，这个互连网络在大多数方面表现得就像是一个单一的大型网络，因为底层协议隐藏了将各个网络维系在一起的细节。任何设备都可以向其他任何设备发送信息，无论对方位于何处，而且它就像变魔术一样能够正常工作——至少大多数时候如此。

The existence of an internetwork means that devices can treat all other devices as peers, at least from the perspective of higher-layer protocols and applications. From the standpoint of lower layers, however, there is a very important difference between devices that are on a host’s local network and those that are elsewhere. In a general sense, most devices have a more important relationship with the devices that are on their local network than those that are far away. Some of the most obvious tasks that a device must perform specifically with other devices on its local network include the following:

互连网络的存在意味着，至少从高层协议和应用程序的角度来看，设备可以将所有其他设备视为对等体。然而，从底层的角度来看，位于主机本地网络上的设备与位于其他位置的设备之间存在着非常重要的区别。从一般意义上讲，大多数设备与本地网络上的设备之间的关系，要比与远方设备之间的关系更为密切。设备必须专门与本地网络上的其他设备执行的一些最明显的任务包括：

- **Direct Datagram Delivery** Devices deliver data directly to other devices on their local network, while data going to distant devices must be indirectly delivered (routed).

  **直接数据报投递（Direct Datagram Delivery）：** 设备可以直接向本地网络上的其他设备投递数据，而发往远方设备的数据必须间接投递（通过路由转发）。

- **Layer 2 Addressing** To facilitate direct delivery, devices need to know the layer 2 addresses of the other devices on the local network; they don’t need to know them for nonlocal devices.

  **第 2 层寻址（Layer 2 Addressing）：** 为了实现直接投递，设备需要知道本地网络上其他设备的第 2 层地址；但不需要知道非本地设备的第 2 层地址。

- **Router Identification** To deliver indirectly, a device needs to find a router on its local network that it can talk to.

  **路由器识别（Router Identification）：** 为了进行间接投递，设备需要在本地网络上找到一台可以与之通信的路由器。

- **Router Communication** The local router must communicate information to each of the local hosts using it, so the hosts know how best to use it.

  **路由器通信（Router Communication）：** 本地路由器必须向使用它的每台本地主机传达信息，以便主机知道如何最有效地利用该路由器。

- **Configuration** Hosts will usually look to information provided by local devices to let them perform configuration tasks such as determining their own IP address.

  **配置（Configuration）：** 主机通常会依据本地设备提供的信息来执行配置任务，例如确定自身的 IP 地址。

To support these and other requirements, several special protocols and functions were developed along with the original IP (version 4). The IP addressing scheme lets devices differentiate local addresses from distant ones. The Address Resolution Protocol (ARP) lets devices determine layer 2 addresses from layer 3 addresses. ICMP provides a messaging system to support various communication requirements between local devices, including the ability of a host to find a local router and the router to provide information to local hosts.

为了支持这些及其他需求，随原始 IP（第 4 版）一同开发了若干专门的协议和功能。IP 寻址方案使设备能够区分本地地址与远方地址。地址解析协议（ARP）使设备能够根据第 3 层地址确定第 2 层地址。ICMP 提供了一个消息传递系统，以支持本地设备之间的各种通信需求，包括主机查找本地路由器以及路由器向本地主机提供信息的能力。

These features all work properly in IPv4, but they were developed in sort of an ad hoc manner. They are defined not in a single place, but rather in a variety of different Internet standards. There were also some limitations with the way these local device functions were implemented.

这些功能在 IPv4 中都能正常工作，但它们某种程度上是以临时拼凑的方式逐步发展起来的。它们并非定义在单一标准中，而是分散在各种不同的互联网标准里。而且，这些本地设备功能的实现方式也存在一些局限性。

### Formalizing Local Network Functions: The Neighbor Concept / 规范化本地网络功能：邻居概念

IPv6 represents the biggest change in decades to not just the IP itself, but the entire TCP/IP suite. It thus provided an ideal opportunity to formalize and integrate the many disparate functions and tasks related to communication between local devices. The result was the creation of a new protocol: Neighbor Discovery for IP version 6, also commonly called the IPv6 Neighbor Discovery protocol. Since this protocol is new in IPv6, there is no IPv4 version of it, so the name is usually just seen as the ND protocol with no further qualifications; its use with IPv6 is implied.

IPv6 不仅是 IP 本身几十年来最大的变革，也是整个 TCP/IP 协议族几十年来最大的变革。因此，它提供了一个绝佳的机会，将与本地设备间通信相关的众多零散功能和任务加以规范化并整合起来。其结果是诞生了一个新协议：IP 第 6 版邻居发现协议（Neighbor Discovery for IP version 6），通常也称为 IPv6 邻居发现协议。由于该协议是 IPv6 新增的，不存在对应的 IPv4 版本，因此在不作进一步限定的情况下，人们通常直接称其为 ND 协议，默认它用于 IPv6。

The term *neighbor* is one that has been used for years in various networking standards and technologies to refer to devices that are local to each other. In the context of the current discussion, two devices are neighbors if they are on the same local network, meaning that they can send information to each other directly. The term can refer to either a regular host or a router. I think this is a good analogy to the way humans refer to those who live or work nearby. Just as most of us have a special relationship with people who are our neighbors and communicate more with them than with those who are far away, so do IP devices.

“邻居（neighbor）”这一术语多年来已在各种网络标准和技术中用于指代彼此处于同一本地网络上的设备。在当前的讨论语境下，如果两台设备位于同一个本地网络上——也就是说，它们可以直接相互发送信息——那么它们就是邻居。该术语既可以指普通主机，也可以指路由器。我认为这与人类对居住或工作在附近的人的称呼非常相似。正如我们大多数人与邻居有着特殊的关系、并与他们比与远方的人交流更多一样，IP 设备也是如此。

Since a neighbor is a local device, the name of the ND protocol would seem to indicate that ND is all about how neighbors discover each other’s existence. In the context of this protocol, however, the term *discovery* has a much more generic meaning: It refers to discovering not just who our neighbors are, but also discovering important information about them. In addition to letting devices identify their neighbors, ND facilitates all the tasks listed earlier, including such functions as address resolution, parameter communication, autoconfiguration, and much more, as you will see in this chapter.

既然邻居是本地设备，那么 ND 协议的名称似乎表明它只涉及邻居如何发现彼此的存在。然而，在该协议的语境中，“发现（discovery）”一词具有更广泛的含义：它不仅指发现邻居是谁，还指发现有关它们的各种重要信息。除了让设备识别自己的邻居之外，ND 还支持前面列出的所有任务，包括地址解析、参数传递、自动配置等功能，正如你将在本章中看到的那样。

> **KEY CONCEPT:** The new IPv6 Neighbor Discovery (ND) protocol formalizes for IPv6 a number of functions related to communication between devices on a local network that are performed in IPv4 by protocols such as ARP and ICMP. ND is considered another helper protocol for IPv6 and is closely related to ICMPv6.
>
> **核心概念：** 全新的 IPv6 邻居发现（ND）协议为 IPv6 规范化了一系列与本地网络设备间通信相关的功能，这些功能在 IPv4 中由 ARP 和 ICMP 等协议执行。ND 被视为 IPv6 的另一个辅助协议，并与 ICMPv6 密切相关。

### Neighbor Discovery Standards / 邻居发现标准

The ND protocol was originally defined in RFC 1970, published in August 1996, and revised in the current defining standard, RFC 2461, published December 1998. Most of the functions of the ND protocol are implemented using a set of five special ICMPv6 control messages, which were discussed in the previous chapter. Thus, to some extent, the operation of ND is partially described by the ICMPv6 standard, RFC 2463. Where ICMPv4 can be considered IPv4’s “administrative assistant,” IPv6 really has two such assistants working closely together: ICMPv6 and ND. I discuss more of the differences between the ways IPv4 and IPv6 implement ND’s functions later in this chapter.

ND 协议最初定义于 1996 年 8 月发布的 RFC 1970，随后在 1998 年 12 月发布的现行定义标准 RFC 2461 中进行了修订。ND 协议的大部分功能都是通过上一章讨论的五种特殊 ICMPv6 控制消息来实现的。因此，从某种程度上讲，ND 的运作也部分地由 ICMPv6 标准 RFC 2463 所描述。如果说 ICMPv4 可以被视为 IPv4 的“行政助理”，那么 IPv6 实际上有两位紧密协作的此类助理：ICMPv6 和 ND。我将在本章后面进一步讨论 IPv4 与 IPv6 在实现 ND 各项功能方面的差异。

## IPv6 ND General Operational Overview / IPv6 ND 总体运作概述

As I just mentioned, the name of the ND protocol really does not do it justice. The protocol facilitates not merely the discovery of neighboring devices, but also a substantial number of functions related to local network connectivity, datagram routing, and configuration. Both regular hosts and routers in an IPv6 environment count on the ND protocol to facilitate important exchanges of information that are necessary for proper internetwork operation.

正如我刚才提到的，ND 协议的名称其实并不足以体现它的全部作用。该协议不仅促进邻居设备的发现，还支持大量与本地网络连通性、数据报路由以及配置相关的功能。在 IPv6 环境中，普通主机和路由器都依赖 ND 协议来完成互连网络正常运行所必需的重要信息交换。

The ND protocol has a number of similarities to ICMP. An important one is that like ICMP, ND is a messaging protocol. It doesn’t implement a single specific function, but rather a group of activities that are performed through the exchange of messages. This means I can’t explain the operation of ND through a specific description of what ND does, but rather must define its operation by means of a list of messages that ND provides, and the specific ways that those messages are used.

ND 协议与 ICMP 有许多相似之处。其中很重要的一点是，与 ICMP 一样，ND 是一种消息传递协议。它并不实现某一项单一的具体功能，而是通过消息交换来执行一组活动。这意味着我无法用对某一单一行为的描述来解释 ND 的运作，而必须通过列出 ND 提供的消息以及这些消息的具体使用方式来定义其运作机制。

Any local network on an internetwork will have both regular hosts and routers, and the term *neighbor* can refer to either. Of course, hosts and routers play different roles on a network, and as a result, ND is very different for each. The ND standard describes nine specific functions performed by the protocol. To better understand these functions and how they are related, we can divide them into three functional groups based on communication type and the kinds of devices involved, as illustrated in Figure 36-1.

互连网络上的任何本地网络都会同时包含普通主机和路由器，而“邻居”一词可以指代这两者中的任意一种。当然，主机和路由器在网络中扮演着不同的角色，因此 ND 对它们的意义也有很大不同。ND 标准描述了该协议执行的九项具体功能。为了更好地理解这些功能及其相互关系，我们可以根据通信类型和所涉及的设备种类，将它们划分为三个功能组，如图 36-1 所示。

![Figure 36-1: Neighbor Discovery (ND) protocol functional groups and functions. Two main groups of functions in ND are those for handling router discovery and those for handling communications between hosts. A third functional group consists of just the Redirect function. / 图 36-1：邻居发现（ND）协议的功能组与功能。ND 中的两个主要功能组分别用于处理路由器发现和处理主机间通信。第三个功能组仅包含重定向（Redirect）功能。](images/fig_36_1.png)

### Host-Router Discovery Functions / 主机-路由器发现功能

ND host-router discovery functions are those that facilitate the discovery of local routers and the exchange of information between routers and hosts. This includes four specific functions:

ND 的主机-路由器发现功能用于促进本地路由器的发现以及路由器与主机之间的信息交换。这包括四项具体功能：

- **Router Discovery (RD)** RD is the core function of this group. It’s the method by which hosts locate routers on their local network.

  **路由器发现（Router Discovery，RD）：** RD 是该功能组的核心功能，它是主机定位本地网络上路由器的方法。

- **Prefix Discovery** Closely related to the process of RD is Prefix Discovery. Recall that the term *prefix* refers to the network identifier portion of an IP address. Hosts use this function to determine the network they are on, which, in turn, tells them how to differentiate between local and distant destinations and whether to attempt direct or indirect delivery of datagrams.

  **前缀发现（Prefix Discovery）：** 与 RD 过程密切相关的是前缀发现。请回想一下，“前缀（prefix）”是指 IP 地址中的网络标识符部分。主机使用此功能来确定自己所在的网络，进而学会如何区分本地目的地与远方目的地，以及应尝试直接投递还是间接投递数据报。

- **Parameter Discovery** Also closely related to RD, this is the method by which a host learns important parameters about the local network and/or routers, such as the maximum transmission unit (MTU) of the local link.

  **参数发现（Parameter Discovery）：** 同样与 RD 密切相关，它是主机获取有关本地网络和/或路由器的重要参数（例如本地链路的最大传输单元 MTU）的方法。

- **Address Autoconfiguration** Hosts in IPv6 are designed to be able to automatically configure themselves, but this requires information that is normally provided by a router.

  **地址自动配置（Address Autoconfiguration）：** IPv6 主机被设计为能够自动配置自身，但这需要由路由器通常提供的信息。

### Host-Host Communication Functions / 主机-主机通信功能

The other main group of functions is associated with information determination and communication directly between nodes, usually hosts. Some of these functions can be performed between hosts and routers, but this group is not specifically related to RD. Host-host communication functions include the following:

另一个主要功能组与节点（通常是主机）之间的直接信息确定和通信有关。其中部分功能也可以在主机与路由器之间执行，但该功能组并不专门针对 RD。主机-主机通信功能包括以下内容：

- **Address Resolution** The process by which a device determines the layer 2 address of another device on the local network from that device’s layer 3 (IP) address. This is the job performed by ARP in IPv4.

  **地址解析（Address Resolution）：** 设备根据本地网络上另一台设备的第 3 层（IP）地址来确定其第 2 层地址的过程。这在 IPv4 中是由 ARP 完成的工作。

- **Next-Hop Determination** The method for looking at an IP datagram’s destination address and determining where it should next be sent.

  **下一跳确定（Next-Hop Determination）：** 检查 IP 数据报的目的地址并确定其下一步应发往何处的方法。

- **Neighbor Unreachability Detection** The process of determining whether or not a neighbor device can be directly contacted.

  **邻居不可达检测（Neighbor Unreachability Detection）：** 确定是否能够直接联系到某个邻居设备的过程。

- **Duplicate Address Detection** Determining if an address that a device wishes to use already exists on the network.

  **重复地址检测（Duplicate Address Detection）：** 确定设备希望使用的地址是否已在网络上存在。

### Redirect Function / 重定向功能

The last functional group contains just one function: Redirect. This is the technique whereby a router informs a host of a better next-hop node to use for a particular destination.

最后一个功能组仅包含一项功能：重定向（Redirect）。这是路由器通知主机对于特定目的地应使用更优下一跳节点的技术。

> **KEY CONCEPT:** ND encompasses nine individual functions, many of which are related to each other. They are organized into three functional groups: host-router discovery functions, host-host communications functions, and the Redirect function.
>
> **核心概念：** ND 涵盖了九项独立功能，其中许多功能彼此相关。它们被组织为三个功能组：主机-路由器发现功能、主机-主机通信功能和重定向功能。

### Relationships Between Functions / 各功能之间的关系

The division of ND’s overall functionality into nine tasks in three groups is somewhat arbitrary, but provides a good frame of reference for understanding what the protocol does. Some of the functions in different groups are related; next-hop determination uses information obtained as part of Parameter Discovery. The Redirect function is also a form of router-host communication but is distinct from RD.

将 ND 的整体功能划分为三个组、九项任务在一定程度上具有人为划分的性质，但这为理解该协议的作用提供了一个良好的参考框架。不同功能组中的某些功能是相互关联的；例如，下一跳确定会使用作为参数发现一部分所获取的信息。重定向功能也是路由器-主机通信的一种形式，但它与 RD 有所区别。

### ICMPv6 Messages Used by ND / ND 使用的 ICMPv6 消息

Just as ND is similar to ICMP in its operation, the two protocols are related in another way: the way that they perform messaging. ND actually implements its functions using ICMPv6 messages. A set of five message types is described in the ND standard:

正如 ND 在运作上与 ICMP 相似一样，这两个协议在另一个方面也密切相关：它们传递消息的方式。ND 实际上是使用 ICMPv6 消息来实现其功能的。ND 标准中描述了五种消息类型：

- **Router Advertisement Messages** Sent regularly by routers to tell hosts that they exist and provide important prefix and parameter information to them.

  **路由器通告消息（Router Advertisement Messages）：** 由路由器定期发送，用于告知主机自己的存在，并向主机提供重要的前缀和参数信息。

- **Router Solicitation Messages** Sent by hosts to request that any local routers send a Router Advertisement message so they don’t have to wait for the next regular advertisement message.

  **路由器请求消息（Router Solicitation Messages）：** 由主机发送，用于请求任何本地路由器发送路由器通告消息，这样主机就不必等待下一次常规通告消息的到来。

- **Neighbor Advertisement Messages** Sent by hosts to indicate the existence of the host and provide information about it.

  **邻居通告消息（Neighbor Advertisement Messages）：** 由主机发送，用于表明该主机的存在并提供关于它的信息。

- **Neighbor Solicitation Messages** Sent to verify the existence of another host and to ask it to transmit a Neighbor Advertisement message.

  **邻居请求消息（Neighbor Solicitation Messages）：** 用于验证另一台主机的存在，并请求其发送一条邻居通告消息。

- **Redirect Messages** Sent by a router to tell a host of a better method to route data to a particular destination.

  **重定向消息（Redirect Messages）：** 由路由器发送，用于告知主机向特定目的地路由数据的更佳方法。

We’ll look at how these message types are used later in this chapter. See Chapter 35 for the structures of each of these five ICMPv6 message types used by ND.

我们将在本章后面探讨这些消息类型的具体使用方式。有关 ND 使用的这五种 ICMPv6 消息类型的结构，请参阅第 35 章。

## IPv6 ND Functions Compared to Equivalent IPv4 Functions / IPv6 ND 功能与 IPv4 等效功能的比较

The IPv6 ND protocol has the distinction of being the only truly new protocol created as part of the core of IPv6; there is no previous version of ND. Of course, most of the services that ND provides to IPv6 were also required in IPv4. They were just provided in a rather diverse set of protocols and standards that the ND protocol has formalized, integrated, and improved.

IPv6 ND 协议的独特之处在于，它是作为 IPv6 核心部分而创建的唯一真正全新的协议；ND 没有旧版本。当然，ND 为 IPv6 提供的大多数服务在 IPv4 中同样是必需的。只不过在 IPv4 中，它们是由相当分散的一组协议和标准提供的，而 ND 协议将其规范化、整合并加以改进。

What this means is that while ND is new, the jobs it does are equivalent to the tasks performed by several other protocols in IPv4. Specifically, the bulk of ND functions correspond to the following set of standards, features, and message types in IPv4:

这意味着，虽然 ND 是全新的协议，但它所完成的工作等价于 IPv4 中其他若干协议所执行的任务。具体来说，ND 的绝大部分功能对应于 IPv4 中的以下标准、功能和消息类型：

- **ICMPv4 Router Discovery** Most of the functions associated with identifying and obtaining information from routers in ND are based on the use of ICMPv4 Router Advertisement and Router Solicitation messages, as defined in RFC 1256.

  **ICMPv4 路由器发现：** ND 中与识别路由器及从路由器获取信息相关的大多数功能，都基于 RFC 1256 中定义的 ICMPv4 路由器通告和路由器请求消息。

- **Address Resolution Protocol** ND provides enhanced address resolution capabilities that are similar to the functions provided in IPv4 by ARP.

  **地址解析协议（ARP）：** ND 提供了增强的地址解析能力，与 IPv4 中由 ARP 提供的功能相似。

- **ICMPv4 Redirect** ND’s Redirect function and Redirect messages are based on similar functionality defined in IPv4 and ICMPv4.

  **ICMPv4 重定向：** ND 的重定向功能和重定向消息基于 IPv4 和 ICMPv4 中定义的类似功能。

There are other aspects of ND that only somewhat correlate to how things work in IPv4. There are also improvements or new functionality compared to how these IPv4 functions work. Some of these are due to differences in how IPv6 itself operates compared to IPv4. For example, Prefix Discovery in ND is sort of related to the Address Mask Request and Address Mask Reply messaging in ICMPv4.

ND 还有一些其他方面与 IPv4 的工作方式仅部分相关。与这些 IPv4 功能的运作方式相比，ND 还包含一些改进或全新功能。其中某些改进源于 IPv6 本身与 IPv4 在运作方式上的差异。例如，ND 中的前缀发现某种程度上与 ICMPv4 中的地址掩码请求（Address Mask Request）和地址掩码应答（Address Mask Reply）消息有关。

Overall, ND represents a substantial improvement compared to the way its job was done in IPv4. Like IPv6 itself, ND is generally better suited to the needs of modern networks than the older protocols. Some of the more important specific improvements made in ND compared to how its job was done in IPv4 include the following:

总体而言，与 IPv4 中完成这些任务的方式相比，ND 代表着一次实质性的改进。就像 IPv6 本身一样，ND 通常比旧协议更适合现代网络的需求。与 IPv4 中的对应实现相比，ND 所做的一些更重要的具体改进包括：

- **Formalizing of Router Discovery** In IPv4, the process of RD and solicitation was arguably an afterthought. ND formalizes this process and makes it part of the core of the TCP/IP protocol suite.

  **路由器发现的规范化：** 在 IPv4 中，路由器发现与请求过程可以说是事后补充的。ND 将这一过程规范化，使其成为 TCP/IP 协议族核心的一部分。

- **Formalizing of Address Resolution** In a similar manner, address resolution is handled in a superior way in ND, which functions at layer 3 and is tightly tied to IP, just as ICMP is. There is no more need for an ambiguously layered protocol like ARP, whose implementation depends greatly on the underlying physical and data link layers.

  **地址解析的规范化：** 同样地，ND 以更优越的方式处理地址解析：它运作在第 3 层，并像 ICMP 一样与 IP 紧密结合。不再需要像 ARP 那样层次归属模糊、实现严重依赖底层物理层和数据链路层的协议。

- **Ability to Perform Functions Securely** ND operates at the network layer, so it can make use of the authentication and encryption capabilities of IPsec for tasks such as address resolution and RD.

  **安全执行功能的能力：** ND 运行在网络层，因此它能够利用 IPsec 的身份验证和加密能力来保护地址解析和路由器发现等任务。

- **Autoconfiguration** In combination with features built into IPv6, ND allows many devices to automatically configure themselves, without the need for something like a Dynamic Host Configuration Protocol (DHCP) server (though DHCPv6 does also exist).

  **自动配置：** 结合 IPv6 内置的功能，ND 允许许多设备自动完成配置，而无需像动态主机配置协议（DHCP）服务器这样的设施（尽管 DHCPv6 同样存在）。

- **Dynamic Router Selection** Devices use ND to detect if neighbors are reachable. If a device is using a router that stops being reachable, it will detect this and automatically switch to another one.

  **动态路由器选择：** 设备使用 ND 来检测邻居是否可达。如果设备正在使用的路由器变得不可达，它会检测到这一情况并自动切换到另一台路由器。

- **Multicast-Based Address Resolution** Address resolution is performed using special multicast addresses instead of broadcasts, thereby reducing unnecessary disruption of “innocent bystanders” when resolution messages must be sent.

  **基于组播的地址解析：** 地址解析使用特殊的组播地址而非广播来执行，从而在必须发送解析消息时减少对“无辜旁观者”的不必要干扰。

- **Better Redirection** Improvements have been made to the method for generating and using Redirect messages.

  **更好的重定向：** 对生成和使用重定向消息的方法进行了改进。

## IPv6 ND Host-Router Discovery Functions / IPv6 ND 主机-路由器发现功能

Connecting individual networks together creates internetworks. The devices that are responsible for this connection of networks are routers, which send data from one network to the next. A host must rely on a router to forward transmissions to all devices other than those on the local network. For this reason, before a host can properly use an internetwork, it needs to find a local router and learn important information about both the router and the network itself. Enabling this information exchange is one of the most important jobs of the IPv6 ND protocol.

将各个独立的网络连接在一起就构成了互连网络。负责连接这些网络的设备是路由器，它将数据从一个网络转发到下一个网络。对于除本地网络以外的所有设备，主机都必须依赖路由器来转发传输的数据。因此，在主机能够正确使用互连网络之前，它需要找到一台本地路由器，并了解有关该路由器和网络本身的重要信息。支持这种信息交换是 IPv6 ND 协议最重要的职责之一。

The general term used to describe most of the ND communication between hosts and routers on a local network is *discovery*. As I mentioned earlier in this chapter, the term encompasses not merely discovery of the router, but also communication of important parameters. Most of this communication flows from the routers to the hosts, since routers control the way that each network is used. They provide information to hosts so the hosts know how best to operate.

用来描述本地网络上主机与路由器之间大部分 ND 通信的通用术语是“发现（discovery）”。正如我在本章前面提到的，这个术语不仅涵盖发现路由器本身，还包括重要参数的传递。由于路由器控制着每个网络的使用方式，这类通信大部分是从路由器流向主机的。它们向主机提供信息，以便主机知道如何以最佳方式运行。

The various discovery features related to host-router communication are all facilitated by the same exchange of two different ICMPv6 message types. Router Advertisement messages are sent only by routers, and they contain information about the router and the network on which it is located. Router Solicitation messages are optional, and they are sent by hosts when they want to find a local router. The format of each of these messages is described in Chapter 35.

与主机-路由器通信相关的各项发现功能，都是通过交换两种不同的 ICMPv6 消息类型来实现的。路由器通告（Router Advertisement）消息仅由路由器发送，其中包含有关该路由器及其所在网络的信息。路由器请求（Router Solicitation）消息是可选的，由主机在希望查找本地路由器时发送。这两种消息的格式在第 35 章中有详细描述。

Note that both Router Advertisement and Router Solicitation messages may include an optional layer 2 address of the device sending the message. This is used to update address resolution caches to save time when address resolution is needed later.

请注意，路由器通告消息和路由器请求消息都可以包含发送该消息的设备的可选第 2 层地址。这用于更新地址解析缓存，以便日后需要地址解析时节省时间。

The mechanisms for using these messages are not really that complicated. The best way to see how the discovery process works overall is to look at the specific tasks performed both by routers and hosts in ND. Let’s start by looking at the functions that routers perform.

使用这些消息的机制其实并不复杂。要从整体上理解发现过程是如何运作的，最好的方法是分别查看 ND 中由路由器和主机执行的具体任务。让我们先来看看路由器执行的功能。

### Host-Router Discovery Functions Performed by Routers / 路由器执行的主机-路由器发现功能

Routers are responsible for the following functions:

路由器负责以下功能：

- **Routine Advertisement** The main job that routers do in ND is to regularly transmit Router Advertisement messages. Each router maintains a timer that controls how often an advertisement is sent out. Advertisements are also sent when any sort of special situation arises. For example, a message will be sent if key information about the router changes, such as its address on the local network. Router Advertisement messages include key information about both the router and the network. See Chapter 35 for a full description of the Router Advertisement message format.

  **常规通告（Routine Advertisement）：** 路由器在 ND 中的主要工作是定期发送路由器通告消息。每台路由器都维护着一个计时器，用于控制通告的发送频率。在出现任何特殊情况时也会发送通告。例如，如果有关路由器的关键信息（如其在本地网络上的地址）发生变更，就会立即发送一条消息。路由器通告消息包含有关路由器和网络两者的关键信息。有关路由器通告消息格式的完整说明，请参阅第 35 章。

- **Parameter Maintenance** Routers are responsible for maintaining key parameters about the local network, so they can be sent in advertisements. These include the default Hop Limit field value that should be used by hosts on the network, a default MTU value for the network, and information such as network prefixes, which are used for both first-hop routing by hosts and autoconfiguration. Again, some more details on these can be found in Chapter 35.

  **参数维护（Parameter Maintenance）：** 路由器负责维护有关本地网络的关键参数，以便在通告中发送。这些参数包括网络上主机应使用的默认跳数限制（Hop Limit）字段值、网络的默认 MTU 值，以及网络前缀等信息（这些前缀同时用于主机的第一跳路由和自动配置）。同样，有关这些内容的更多细节可以在第 35 章中找到。

- **Solicitation Processing** Routers listen for Router Solicitation messages. When one is received, they will immediately send a Router Advertisement to the requesting host.

  **请求处理（Solicitation Processing）：** 路由器监听路由器请求消息。一旦收到请求消息，它们就会立即向发起请求的主机发送一条路由器通告。

### Host-Router Discovery Functions Performed by Hosts / 主机执行的主机-路由器发现功能

For their part, hosts are responsible for three main functions:

就主机而言，它们负责三项主要功能：

- **Advertisement Processing** Hosts listen for advertisements on their local network and process them. They then set appropriate parameters based on the information in these messages. This includes maintaining various data structures such as lists of prefixes and routers, which are updated regularly as new advertisement information comes in.

  **通告处理（Advertisement Processing）：** 主机在本地网络上监听通告并进行处理，然后根据这些消息中的信息设置相应的参数。这包括维护各种数据结构（如前缀列表和路由器列表），并随着新的通告信息到达而定期更新它们。

- **Solicitation Generation** Under certain conditions, a host will generate a Router Solicitation and send it out on the local network. This very simple message just requests that any local routers that hear it immediately send a Router Advertisement message back to the device that made the request. This is most often done when a host is first turned on, so it doesn’t have to sit waiting for the next routine advertisement.

  **请求生成（Solicitation Generation）：** 在特定条件下，主机将生成一条路由器请求并发送到本地网络上。这条非常简单的消息只是请求听到它的任何本地路由器立即向发起请求的设备发回一条路由器通告消息。这最常发生在主机刚开机的时候，这样它就不必坐等下一次常规通告了。

- **Autoconfiguration** When required, and if the network supports the function, the host will use information from the local router to allow it to automatically configure itself with an IP address and other parameters.

  **自动配置（Autoconfiguration）：** 在需要时，并且如果网络支持该功能，主机将使用来自本地路由器的信息，自动为自己配置 IP 地址和其他参数。

> **KEY CONCEPT:** One of the two main functional groups of ND is the set of host-router discovery functions. They allow hosts on a local network to discover the identity of a local router and learn important parameters about how the network is to be used. Host-router discovery operations are performed using ICMPv6 Router Advertisement and Router Solicitation messages.
>
> **核心概念：** ND 的两个主要功能组之一是主机-路由器发现功能集合。它们使本地网络上的主机能够发现本地路由器的身份，并了解有关如何使用该网络的重要参数。主机-路由器发现操作通过 ICMPv6 路由器通告消息和路由器请求消息来执行。

## IPv6 ND Host-Host Communication Functions / IPv6 ND 主机-主机通信功能

The delivery of datagrams in IP can be divided into two methods: direct and indirect. Indirect datagram delivery requires that routers provide help to hosts, which leads to the host-router discovery functions described in the previous section. Direct delivery of datagrams is performed from one host to another on the same network. This doesn’t require the use of routers, but necessitates other IPv6 ND protocol functions that involve communication directly between local hosts. These include next-hop determination, address resolution, neighbor unreachability detection, and duplicate address detection.

IP 中的数据报投递可以分为两种方式：直接投递和间接投递。间接数据报投递需要路由器向主机提供帮助，从而引出了上一节介绍的主机-路由器发现功能。直接数据报投递是在同一网络上从一台主机向另一台主机执行的。这不需要使用路由器，但需要涉及本地主机之间直接通信的其他 IPv6 ND 协议功能，包括下一跳确定、地址解析、邻居不可达检测和重复地址检测。

### Next-Hop Determination / 下一跳确定

The first task that any host must perform when it wants to send a datagram is next-hop determination. This is the process by which a device looks at the destination address in a datagram and decides whether direct or indirect delivery is required. In early IPv4, this was done by looking at the class of the address, and later on, by using the subnet mask. In IPv6, the prefix information obtained from local routers is compared to the destination of the datagram to determine if the destination device is local or distant. If it is local, the next hop is the same as the destination address; if it is not local, the next hop is chosen from the device’s list of local routers (which are determined either by manual configuration or using the host-router discovery features of ND).

任何主机在想要发送数据报时必须执行的第一个任务是下一跳确定（next-hop determination）。这是设备检查数据报中的目的地址并决定需要采用直接投递还是间接投递的过程。在早期的 IPv4 中，这是通过查看地址类别来实现的，后来则使用子网掩码。在 IPv6 中，主机会将从本地路由器获取的前缀信息与数据报的目的地址进行比较，以判断目的设备是本地的还是远方的。如果是本地的，则下一跳与目的地址相同；如果不是本地的，则从设备的本地路由器列表（这些路由器通过手动配置或使用 ND 的主机-路由器发现功能确定）中选择下一跳。

For efficiency purposes, hosts do not perform this next-hop determination for each and every datagram. They maintain a *destination cache* that contains information about what the next hop should be for recent devices to which datagrams have been sent. Each time a next-hop determination is performed for a particular destination, information from that determination is entered into the cache so that it can be used the next time datagrams are sent to that device.

出于效率考虑，主机不会为每一个数据报都重复执行下一跳确定。它们维护着一个“目的缓存（destination cache）”，其中包含最近向其发送过数据报的设备所对应的下一跳信息。每当为某个特定目的地执行了下一跳确定后，该确定的结果就会写入缓存，以便下次向该设备发送数据报时直接使用。

### Address Resolution / 地址解析

If a host determines that the destination of a datagram is local, it will then need to send the datagram to that device. The actual transmission will occur using whatever physical layer and data link layer technology has been used to implement the local network. This requires the host to know the layer 2 address of the destination, even though it generally has only the layer 3 address from the datagram. Getting from the layer 3 address to the layer 2 address is known as the *address resolution* problem.

如果主机确定数据报的目的地位于本地，它接下来就需要将该数据报发送给那台设备。实际的传输将使用本地网络所采用的物理层和数据链路层技术来进行。这要求主机知道目的设备的第 2 层地址，尽管它通常只拥有数据报中的第 3 层地址。从第 3 层地址获取第 2 层地址的过程被称为“地址解析（address resolution）”问题。

In IPv6, the ND protocol is responsible for address resolution. When a host wants to get the layer 2 address of a datagram destination it sends an ICMPv6 Neighbor Solicitation message containing the IP address of the device whose layer 2 address it wishes to determine. That device responds back with a Neighbor Advertisement message that contains its layer 2 address. Instead of using a broadcast that would disrupt each device on the local network, the solicitation is sent using a special multicast to the destination device’s solicited-node address. See Chapters 13 and 25 for more information about address resolution in IPv6.

在 IPv6 中，ND 协议负责执行地址解析。当主机想要获取某个数据报目的地的第 2 层地址时，它会发送一条 ICMPv6 邻居请求消息，其中包含待查询其第 2 层地址的设备的 IP 地址。该设备随后会回复一条包含其第 2 层地址的邻居通告消息。这种请求并非使用会干扰本地网络上所有设备的广播，而是通过向目的设备的被请求节点（solicited-node）组播地址发送特殊的组播来实现。有关 IPv6 地址解析的更多信息，请参阅第 13 章和第 25 章。

Note also that even though this discussion does concentrate on communication between hosts, address resolution may also be done when a host needs to send a datagram to a local router and has no entry for it in its destination cache. In the context of address resolution, a destination device is just a neighbor. Whether it is a host or a router matters only in terms of what happens after the datagram has been sent and received. In other words, these host-to-host functions are so named only because they are not specific to the communication between hosts and routers like the tasks in the preceding section.

另请注意，尽管此处的讨论集中在主机之间的通信上，但当主机需要向本地路由器发送数据报且目的缓存中没有其条目时，同样可能需要执行地址解析。在地址解析的语境中，目的设备只是一个邻居；它究竟是主机还是路由器，只关系到数据报被发送和接收之后发生的事情。换句话说，这些主机到主机功能之所以这样命名，仅仅是因为它们不像上一节的任务那样专属于主机与路由器之间的通信。

### Updating Neighbors Using Neighbor Advertisement Messages / 使用邻居通告消息更新邻居

Devices do not routinely send Neighbor Advertisement messages the way that routers send Router Advertisement messages. There really isn’t any need for this: Neighbors don’t change much over time, and resolution will occur naturally over time as devices send datagrams to each other. In addition, having advertisements sent regularly by so many devices on a network would be wasteful.

设备不会像路由器定期发送路由器通告消息那样，常规性地发送邻居通告消息。这确实没有必要：邻居信息随时间变化不大，而且随着设备之间互相发送数据报，地址解析会自然而然地发生。此外，让网络上如此众多的设备定期发送通告也会造成浪费。

A host may, however, send an unsolicited Neighbor Advertisement message under certain conditions where it feels it is necessary to immediately provide updated information to other neighbors on the local network. A good example of this is a hardware failure—in particular, the failure of a network interface card. When the card is replaced, the device’s layer 2 (MAC) address will change. Assuming the device’s IP layer can detect this, it can send out an unsolicited Neighbor Advertisement message to tell other devices to update their resolution caches with the new MAC address.

不过，在某些情况下，如果主机认为有必要立即向本地网络上的其他邻居提供更新后的信息，它可能会发送一条非请求的（unsolicited）邻居通告消息。一个很好的例子是硬件故障——特别是网卡故障。更换网卡后，设备的第 2 层（MAC）地址会发生变化。假设设备的 IP 层能够检测到这一点，它就可以发出一条非请求的邻居通告消息，告知其他设备使用新的 MAC 地址来更新其解析缓存。

### Neighbor Unreachability Detection and the Neighbor Cache / 邻居不可达检测与邻居缓存

Neighbor Solicitation and Neighbor Advertisement messages are most often associated with address resolution, but they also have other purposes. One of these is *neighbor unreachability detection*. Each device maintains information about each of its neighbors and updates it dynamically as network conditions change. The information is kept for both host and router devices that are neighbors on the local network. Knowing that a device has become unreachable is important because a host can adapt its behavior accordingly. In the case of an unreachable host, a device may wait a certain period of time before trying to send datagrams to an unreachable host, instead of flooding the network with repeated attempts to send to the host. An unreachable router, on the other hand, is a signal that the device needs to find a new router to use, if an alternate is available.

邻居请求和邻居通告消息最常与地址解析联系在一起，但它们还有其他用途。其中之一就是邻居不可达检测（neighbor unreachability detection）。每台设备都会维护关于其各个邻居的信息，并随着网络状况的变化动态更新这些信息。无论是作为本地网络邻居的主机还是路由器，都会保存此类信息。知道某个设备变得不可达非常重要，因为主机可以据此调整自己的行为。对于不可达的主机，设备可能会等待一段时间后再尝试向其发送数据报，而不是反复尝试发送从而淹没网络。另一方面，路由器不可达则是一个信号，表明如果存在备用路由器，设备就需要寻找一台新的路由器来使用。

Each host maintains a *neighbor cache* that contains information about neighboring devices. Each time a host receives a datagram from a neighbor, it knows the neighbor is reachable at that particular moment, so the device makes an entry in the cache for the neighbor to indicate this. Of course, receiving a datagram from a neighbor means only that the neighbor is reachable now; the more time that elapses since the last datagram was received, the greater the chance that something has happened to make the neighbor no longer reachable.

每台主机都维护着一个“邻居缓存（neighbor cache）”，其中包含有关邻居设备的信息。每当主机收到来自某个邻居的数据报时，它就知道该邻居在那一刻是可达的，因此会在缓存中为该邻居创建或更新一个条目以表明这一点。当然，收到邻居的数据报只意味着该邻居在当前时刻是可达的；距离上次收到数据报的时间越长，发生某种情况导致该邻居不再可达的可能性就越大。

For this reason, neighbor reachability information must be considered temporary. Each time a neighbor is entered into the cache as reachable, a timer is started. When the timer expires, the reachability information for that neighbor is considered stale, and reachability is no longer assumed for that neighbor. When a new datagram is received from the neighbor in question, the timer is reset and the cache is again set to indicate that the device is reachable. The amount of time a host should consider a neighbor reachable before expiring it is communicated by a local router using a field in a Router Advertisement message.

因此，邻居的可达性信息必须被视为临时性的。每当一个邻居作为“可达”状态写入缓存时，就会启动一个计时器。计时器到期后，该邻居的可达性信息就被视为已陈旧（stale），不再假定其可达。当再次收到来自该邻居的新数据报时，计时器将被重置，缓存也会重新标记该设备为可达。主机在判定邻居信息过期之前应将其视为可达的时间长度，是由本地路由器通过路由器通告消息中的一个字段告知的。

A host can also dynamically seek out a neighbor if it needs to know its reachability status. It sends a Neighbor Solicitation message to the device and waits for a Neighbor Advertisement message in response. It then updates the cache accordingly.

如果主机需要了解某个邻居的可达性状态，它也可以动态地主动探测该邻居：向该设备发送一条邻居请求消息，并等待其发回邻居通告消息作为响应，然后相应地更新缓存。

### Duplicate Address Detection / 重复地址检测

The last use of the two messages we have been discussing here is for *duplicate address detection*. When a host uses the IPv6 autoconfiguration facility, one of the steps in the process is to ensure that the address it is trying to use doesn’t already exist on the network. This is done by sending a Neighbor Solicitation message to the address the device wishes to use. If a Neighbor Advertisement message is received in reply, the address is already in use.

我们在此讨论的这两种消息的最后一个用途是重复地址检测（duplicate address detection）。当主机使用 IPv6 自动配置功能时，该过程中的步骤之一是确保它试图使用的地址尚未在网络上存在。其做法是向设备希望使用的地址发送一条邻居请求消息。如果收到了邻居通告消息作为回复，则说明该地址已经被占用。

> **KEY CONCEPT:** The second of the two main functional groups of ND is the set of host-host communication functions. Two ICMPv6 messages, Neighbor Advertisement and Neighbor Solicitation, are defined. They enable a variety of types of essential communication between adjacent hosts on a local network. These include address resolution, determining the next hop to which a datagram should be sent, and also the assessment of a neighboring device’s reachability.
>
> **核心概念：** ND 的两个主要功能组之二是主机-主机通信功能集合。为此定义了两条 ICMPv6 消息：邻居通告（Neighbor Advertisement）和邻居请求（Neighbor Solicitation）。它们支持本地网络上相邻主机之间的多种基本通信，包括地址解析、确定数据报应发往的下一跳，以及评估邻居设备的可达性。

## IPv6 ND Redirect Function / IPv6 ND 重定向功能

The last of the major responsibilities of the IPv6 ND protocol is the Redirect function. This is used by a router to inform a host of a better route to use for datagrams that have been sent to a particular destination. An argument could be made that the Redirect function should be part of the host-router group since it represents a form of communication between routers and regular hosts. However, it is somewhat different from the other discovery functions, and so the standard treats it separately.

IPv6 ND 协议的最后一项主要职责是重定向（Redirect）功能。路由器使用该功能来通知主机：对于发往某个特定目的地的数据报，存在一条更好的路由可供使用。有人可能会认为，既然重定向功能代表了路由器与普通主机之间的一种通信形式，它就应该归入主机-路由器组。然而，它与其他发现功能有所不同，因此标准将其单独列出。

Routers are responsible for detecting situations where a host on the local network has made an inefficient first-hop routing decision, and then attempting to correct it. For example, consider a network that has two routers on it, R1 and R2. A Host H1 wants to send a datagram to Device X2 on another network that is connected to Host H1’s network through Router R2. If Host H1 sends the datagram to Router R1, that router will know it must go through Router R2, and will send it there. Seeing that Router R2 was also on the local network, Router R1 therefore knows that Host H1 made a poor initial routing decision: The datagram should have been sent to Router R2 directly, not Router R1. If this sounds very similar to ICMPv4’s redirect feature, that’s because it is!

路由器负责检测本地网络上的主机作出低效第一跳路由决策的情况，并尝试加以纠正。例如，考虑一个拥有两台路由器 R1 和 R2 的网络。主机 H1 想要向另一个网络上的设备 X2 发送一个数据报，而该网络通过路由器 R2 与主机 H1 所在的网络相连。如果主机 H1 将数据报发送给路由器 R1，R1 会知道该数据报必须经过路由器 R2，并将其转发给 R2。看到路由器 R2 也位于同一个本地网络上，路由器 R1 因此知道主机 H1 作出了糟糕的初始路由决策：数据报本应直接发送给路由器 R2，而不是路由器 R1。如果这听起来与 ICMPv4 的重定向功能非常相似，那是因为它确实如此！

In response, Router R1 will create a special ICMPv6 Redirect message. This message will tell Host H1 that for any subsequent datagrams that will be sent to Device X2 should be first sent to Router R2, instead of to Router R1. It is also possible that a router may determine other situations where the first hop from a particular host should be different and will advise the host using a Redirect message. This is illustrated in Figure 36-2.

作为回应，路由器 R1 将生成一条特殊的 ICMPv6 重定向（Redirect）消息。该消息会告诉主机 H1，今后发往设备 X2 的任何数据报都应首先发送给路由器 R2，而不是路由器 R1。路由器也可能判定在其它情况下特定主机的第一跳应该不同，并同样通过重定向消息告知该主机。图 36-2 演示了这一过程。

Only routers send Redirect messages, not hosts. Hosts are responsible for looking for these Redirect messages and processing them. A host receiving such a message will look in it to see which destination’s datagram led to the redirection notice, and which new first hop the router is saying the host should use in the future for that destination. In this example, Host H1 will see that Router R1 is saying that any further datagrams to Device X2 should be sent to Router R2 instead of Router R1. Host H1 will update its destination cache for Device X2 accordingly.

只有路由器会发送重定向消息，主机不会。主机负责接收并处理这些重定向消息。收到此类消息的主机会查看其中信息，以了解是发往哪个目的地的数据报引发了重定向通知，以及路由器建议今后对该目的地使用哪个新的第一跳。在这个例子中，主机 H1 会看到路由器 R1 告知它今后发往设备 X2 的所有数据报都应发送给路由器 R2，而不是路由器 R1。主机 H1 会相应地更新其针对设备 X2 的目的缓存。

![Figure 36-2: ND host redirection using an ICMPv6 Redirect message. Host H1 sends to Router R1 an IPv6 datagram destined for a device on Network N2. However, Router R1 notices that Router R2 is on the same network as the source device and is a more direct route to Network N2. It forwards the datagram on to Router R2 but also sends an ICMPv6 Redirect message back to Host H1 to tell it to use Router R2 next time. / 图 36-2：使用 ICMPv6 重定向消息进行 ND 主机重定向。主机 H1 向路由器 R1 发送一个目的地址位于网络 N2 上的 IPv6 数据报。然而，路由器 R1 注意到路由器 R2 与源设备位于同一网络，且通往网络 N2 的路由更为直接。它在将数据报转发给路由器 R2 的同时，也向主机 H1 发回一条 ICMPv6 重定向消息，通知其下次直接使用路由器 R2。](images/fig_36_2.png)

> **KEY CONCEPT:** The ND Redirect function allows a router to tell a host to use a different router for future transmissions to a particular destination. It is similar to the IPv4 redirect feature and is implemented using ICMPv6 Redirect messages.
>
> **核心概念：** ND 重定向功能允许路由器告知主机在今后向特定目的地传输数据时改用另一台路由器。它与 IPv4 的重定向功能类似，并通过 ICMPv6 重定向消息来实现。

When a router sends a Redirect message, it may also include in the message the data link layer address of the destination to which it is redirecting. This address is used by the host to update its address resolution cache, if necessary. This may save bandwidth in the future by eliminating an address resolution cycle, when the redirected host tries to send to the new, redirected location. In the example, Router R1 may include Router R2’s own layer 2 address in the Redirect message. This can be used by Host H1 the next time it has a datagram for Device X2.

当路由器发送重定向消息时，它还可以在消息中包含被重定向目的地的第 2 层（数据链路层）地址。主机在必要时会使用该地址来更新其地址解析缓存。当被重定向的主机尝试向新的重定向目标发送数据时，这可以省去一次地址解析周期，从而在未来节省带宽。在这个例子中，路由器 R1 可以在重定向消息中包含路由器 R2 自身的第 2 层地址，供主机 H1 下次向设备 X2 发送数据报时直接使用。

IPv6 also supports the authentication of Redirect messages to prevent unauthorized devices from causing havoc by sending inappropriate Redirect messages. A host may be configured to discard Redirect messages that are not properly authenticated.

IPv6 还支持对重定向消息进行身份验证，以防止未经授权的设备通过发送不当的重定向消息造成混乱。可以将主机配置为丢弃未经过正确身份验证的重定向消息。
