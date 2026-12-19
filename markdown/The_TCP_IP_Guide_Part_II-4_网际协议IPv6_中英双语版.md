# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第二卷 第四部分：网际协议第 6 版（IPv6）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section II, Part II-4: Internet Protocol Version 6 (IPv6) — Chapters 24–27 (pp. 438–497)

## Table of Contents / 目录

- [Part II-4: Internet Protocol Version 6 (IPv6) / 第 II-4 部分：网际协议第 6 版（IPv6）](#part-ii-4-internet-protocol-version-6-ipv6-第-ii-4-部分网际协议第-6-版ipv6)
- [Chapter 24: IPv6 Overview, Changes, and Transition / 第 24 章：IPv6 概述、变更与过渡](#chapter-24-ipv6-overview-changes-and-transition-第-24-章ipv6-概述变更与过渡)
  - [IPv6 Motivation and Overview / IPv6 的动机与概述](#ipv6-motivation-and-overview-ipv6-的动机与概述)
  - [IPv6 Standards / IPv6 标准](#ipv6-standards-ipv6-标准)
  - [Design Goals of IPv6 / IPv6 的设计目标](#design-goals-of-ipv6-ipv6-的设计目标)
  - [Major Changes and Additions in IPv6 / IPv6 的主要变更与新增特性](#major-changes-and-additions-in-ipv6-ipv6-的主要变更与新增特性)
  - [Transition from IPv4 to IPv6 / 从 IPv4 向 IPv6 的过渡](#transition-from-ipv4-to-ipv6-从-ipv4-向-ipv6-的过渡)
    - [IPv4 to IPv6 Transition: Differences of Opinion / IPv4 向 IPv6 过渡：意见分歧](#ipv4-to-ipv6-transition-differences-of-opinion-ipv4-向-ipv6-过渡意见分歧)
    - [IPv4 to IPv6 Transition Methods / IPv4 向 IPv6 的过渡方法](#ipv4-to-ipv6-transition-methods-ipv4-向-ipv6-的过渡方法)
- [Chapter 25: IPv6 Addressing / 第 25 章：IPv6 寻址](#chapter-25-ipv6-addressing-第-25-章ipv6-寻址)
  - [IPv6 Addressing Overview: Addressing Model, Address Types, and Address Size / IPv6 寻址概述：寻址模型、地址类型与地址大小](#ipv6-addressing-overview-addressing-model-address-types-and-address-size-ipv6-寻址概述寻址模型地址类型与地址大小)
    - [IPv6 Addressing Model Characteristics / IPv6 寻址模型的特征](#ipv6-addressing-model-characteristics-ipv6-寻址模型的特征)
    - [IPv6 Supported Address Types / IPv6 支持的地址类型](#ipv6-supported-address-types-ipv6-支持的地址类型)
    - [IPv6 Address Size and Address Space / IPv6 地址大小与地址空间](#ipv6-address-size-and-address-space-ipv6-地址大小与地址空间)
  - [IPv6 Address and Address Notation and Prefix Representation / IPv6 地址、地址记法与前缀表示](#ipv6-address-and-address-notation-and-prefix-representation-ipv6-地址地址记法与前缀表示)
    - [IPv6 Address Hexadecimal Notation / IPv6 地址的十六进制记法](#ipv6-address-hexadecimal-notation-ipv6-地址的十六进制记法)
    - [Zero Compression in IPv6 Addresses / IPv6 地址中的零压缩](#zero-compression-in-ipv6-addresses-ipv6-地址中的零压缩)
    - [IPv6 Mixed Notation / IPv6 混合记法](#ipv6-mixed-notation-ipv6-混合记法)
    - [IPv6 Address Prefix Length Representation / IPv6 地址前缀长度表示](#ipv6-address-prefix-length-representation-ipv6-地址前缀长度表示)
  - [IPv6 Address Space Allocation / IPv6 地址空间分配](#ipv6-address-space-allocation-ipv6-地址空间分配)
  - [IPv6 Global Unicast Address Format / IPv6 全球单播地址格式](#ipv6-global-unicast-address-format-ipv6-全球单播地址格式)
    - [Rationale for a Structured Unicast Address Block / 构建结构化单播地址块的理由](#rationale-for-a-structured-unicast-address-block-构建结构化单播地址块的理由)
    - [Generic Division of the Unicast Address Space / 单播地址空间的通用划分](#generic-division-of-the-unicast-address-space-单播地址空间的通用划分)
    - [IPv6 Implementation of the Unicast Address Space / 单播地址空间的 IPv6 实现](#ipv6-implementation-of-the-unicast-address-space-单播地址空间的-ipv6-实现)
    - [Original Division of the Global Routing Prefix: Aggregators / 全球路由前缀的原始划分：聚合器](#original-division-of-the-global-routing-prefix-aggregators-全球路由前缀的原始划分聚合器)
    - [A Sample Division of the Global Routing Prefix into Levels / 全球路由前缀分层划分示例](#a-sample-division-of-the-global-routing-prefix-into-levels-全球路由前缀分层划分示例)
  - [IPv6 Interface Identifiers and Physical Address Mapping / IPv6 接口标识符与物理地址映射](#ipv6-interface-identifiers-and-physical-address-mapping-ipv6-接口标识符与物理地址映射)
  - [IPv6 Special Addresses: Reserved, Private, Unspecified, and Loopback / IPv6 特殊地址：保留地址、私有地址、未指定地址和环回地址](#ipv6-special-addresses-reserved-private-unspecified-and-loopback-ipv6-特殊地址保留地址私有地址未指定地址和环回地址)
    - [Special Address Types / 特殊地址类型](#special-address-types-特殊地址类型)
    - [IPv6 Private Addresses Type Scopes / IPv6 私有地址类型作用域](#ipv6-private-addresses-type-scopes-ipv6-私有地址类型作用域)
  - [IPv6/IPv4 Address Embedding / IPv6/IPv4 地址嵌入](#ipv6ipv4-address-embedding-ipv6ipv4-地址嵌入)
  - [IPv6 Multicast and Anycast Addressing / IPv6 组播与任播寻址](#ipv6-multicast-and-anycast-addressing-ipv6-组播与任播寻址)
    - [IPv6 Multicast Addresses / IPv6 组播地址](#ipv6-multicast-addresses-ipv6-组播地址)
    - [Multicast Scopes / 组播作用域](#multicast-scopes-组播作用域)
    - [Well-Known Multicast Addresses / 知名组播地址](#well-known-multicast-addresses-知名组播地址)
    - [Solicited-Node Multicast Addresses / 被请求节点组播地址](#solicited-node-multicast-addresses-被请求节点组播地址)
    - [IPv6 Anycast Addresses / IPv6 任播地址](#ipv6-anycast-addresses-ipv6-任播地址)
  - [IPv6 Autoconfiguration and Renumbering / IPv6 自动配置与重新编号](#ipv6-autoconfiguration-and-renumbering-ipv6-自动配置与重新编号)
    - [IPv6 Stateless Autoconfiguration / IPv6 无状态自动配置](#ipv6-stateless-autoconfiguration-ipv6-无状态自动配置)
    - [IPv6 Device Renumbering / IPv6 设备重新编号](#ipv6-device-renumbering-ipv6-设备重新编号)
- [Chapter 26: IPv6 Datagram Encapsulation and Formatting / 第 26 章：IPv6 数据报封装与格式](#chapter-26-ipv6-datagram-encapsulation-and-formatting-第-26-章ipv6-数据报封装与格式)
  - [IPv6 Datagram Overview and General Structure / IPv6 数据报概述与总体结构](#ipv6-datagram-overview-and-general-structure-ipv6-数据报概述与总体结构)
  - [IPv6 Datagram Main Header Format / IPv6 数据报主首部格式](#ipv6-datagram-main-header-format-ipv6-数据报主首部格式)
    - [IPv6 Next Header Field / IPv6 Next Header 字段](#ipv6-next-header-field-ipv6-next-header-字段)
    - [Key Changes to the Main Header Between IPv4 and IPv6 / IPv4 与 IPv6 之间主首部的主要变化](#key-changes-to-the-main-header-between-ipv4-and-ipv6-ipv4-与-ipv6-之间主首部的主要变化)
  - [IPv6 Datagram Extension Headers / IPv6 数据报扩展首部](#ipv6-datagram-extension-headers-ipv6-数据报扩展首部)
    - [IPv6 Header Chaining Using the Next Header Field / 使用 Next Header 字段进行 IPv6 首部链接](#ipv6-header-chaining-using-the-next-header-field-使用-next-header-字段进行-ipv6-首部链接)
    - [Summary of IPv6 Extension Headers / IPv6 扩展首部汇总](#summary-of-ipv6-extension-headers-ipv6-扩展首部汇总)
    - [IPv6 Routing Extension Header / IPv6 Routing 扩展首部](#ipv6-routing-extension-header-ipv6-routing-扩展首部)
    - [IPv6 Fragment Extension Header / IPv6 Fragment 扩展首部](#ipv6-fragment-extension-header-ipv6-fragment-扩展首部)
    - [IPv6 Extension Header Order / IPv6 扩展首部顺序](#ipv6-extension-header-order-ipv6-扩展首部顺序)
  - [IPv6 Datagram Options / IPv6 数据报选项](#ipv6-datagram-options-ipv6-数据报选项)
- [Chapter 27: IPv6 Datagram Size, Fragmentation, Reassembly, and Routing / 第 27 章：IPv6 数据报大小、分片、重组与路由](#chapter-27-ipv6-datagram-size-fragmentation-reassembly-and-routing-第-27-章ipv6-数据报大小分片重组与路由)
  - [Overview of IPv6 Datagram Sizing and Fragmentation / IPv6 数据报大小与分片概述](#overview-of-ipv6-datagram-sizing-and-fragmentation-ipv6-数据报大小与分片概述)
  - [Implications of IPv6’s Source-Only Fragmentation Rule / IPv6 仅由源端分片规则的影响](#implications-of-ipv6s-source-only-fragmentation-rule-ipv6-仅由源端分片规则的影响)
  - [The IPv6 Fragmentation Process / IPv6 分片过程](#the-ipv6-fragmentation-process-ipv6-分片过程)
  - [IPv6 Datagram Delivery and Routing / IPv6 数据报传输与路由](#ipv6-datagram-delivery-and-routing-ipv6-数据报传输与路由)

### List of Figures / 插图目录

- Figure 25-1: A (poor) representation of relative IPv4 and IPv6 address space sizes I wanted to make a cool graphic to show the relative sizes of the IPv4 and IPv6 address spaces. You know, where I would show the IPv6 address space as a big box and the IPv4 address space as a tiny one. The problem is that the IPv6 address space is so much larger than the IPv4 space that there is no way to show it to scale! To make this diagram to scale, imagine the IPv4 address space is the 1.6-inch square above. In that case, the IPv6 address space would be represented by a square the size of the solar system! / 图 25-1：IPv4 与 IPv6 地址空间相对大小的（笨拙）示意图。我原本想制作一张很酷的图来展示 IPv4 和 IPv6 地址空间的相对大小——把 IPv6 地址空间画成一个大盒子，把 IPv4 地址空间画成一个小盒子。问题是 IPv6 地址空间比 IPv4 大得多，根本无法按比例画出来！如果要让这张图按比例呈现，想象一下 IPv4 地址空间是上面那个 1.6 英寸的正方形，那么 IPv6 地址空间将需要用一个太阳系那么大的正方形来表示！
- Figure 25-2: Binary, decimal, and hexadecimal representations of IPv6 addresses The top two rows show binary and dotted decimal representations of an IPv6 address; neither is commonly used (other than by computers themselves!). The top row of the lower table shows the full hexadecimal representation, while the next two rows illustrate zero suppression and compression. The last row shows mixed notation, with the final 32 bits of an IPv6 address shown in dotted decimal notation (212.200.31.255). This is most commonly used for embedded IPv4 addresses. / 图 25-2：IPv6 地址的二进制、十进制和十六进制表示形式。最上面两行展示了一个 IPv6 地址的二进制和点分十进制表示；这两种方式都不常用（除了计算机自身！）。下方表格的第一行展示了完整的十六进制表示，接下来的两行演示了零省略和零压缩。最后一行展示了混合记法，其中 IPv6 地址的最后 32 位以点分十进制记法表示（212.200.31.255）。这最常用于嵌入的 IPv4 地址。
- Figure 25-3: IPv6 global unicast address format / 图 25-3：IPv6 全球单播地址格式
- Figure 25-4: Example of IPv6 unicast routing prefix structure The top row shows the global IPv6 unicast address format. The second shows one way to divide the global routing prefix into three levels using 10, 12, and 23 bits, respectively. The third row shows how the first 10 bits are used to create 2¹⁰, or 1,024, different level 1 blocks. The next row illustrates that for each of these 13-bit prefixes, you could have 2¹², or 4,096, level 2 blocks. Then, within each 25-bit level 2 ID, you have 23 bits, or 8,388,608, level 3 blocks. At the bottom, a level 3 or /48 would be assigned to an individual organization. / 图 25-4：IPv6 单播路由前缀结构示例。最上面一行显示全球 IPv6 单播地址格式。第二行显示了一种分别使用 10 位、12 位和 23 位将全球路由前缀划分为三个层级的方法。第三行显示如何使用前 10 位创建 2¹⁰（即 1,024）个不同的 1 级地址块。下一行说明对于每个 13 位前缀，可以有 2¹²（即 4,096）个 2 级地址块。然后，在每个 25 位的 2 级 ID 中，有 23 位，即 8,388,608 个 3 级地址块。最底部是一个 3 级地址块（即 /48），它将被分配给单个组织。
- Figure 25-5: Converting IEEE 802 MAC addresses to IPv6 modified EUI-64 identifiers / 图 25-5：将 IEEE 802 MAC 地址转换为 IPv6 修改型 EUI-64 标识符
- Figure 25-6: IPv4-compatible embedded IPv6 address representation / 图 25-6：兼容 IPv4 的嵌入式 IPv6 地址表示法
- Figure 25-7: IPv4-mapped embedded IPv6 address representation / 图 25-7：映射 IPv4 的嵌入式 IPv6 地址表示法
- Figure 25-8: IPv6 multicast address format / 图 25-8：IPv6 组播地址格式
- Figure 25-9: IPv6 multicast scope / 图 25-9：IPv6 组播作用域
- Figure 25-10: IPv6 solicited-node address calculation / 图 25-10：IPv6 被请求节点地址计算
- Figure 26-1: IPv6 general datagram structure / 图 26-1：IPv6 通用数据报结构
- Figure 26-2: IPv6 main header format / 图 26-2：IPv6 主首部格式
- Figure 26-3: IPv6 extension header linking using the Next Header field The Next Header field allows a device to more easily process the headers in a received IPv6 datagram. When a datagram has no extension headers, the “next header” is actually the header at the start of the IP Data field, which, in this case, is a TCP header with a value of 6. This is the same way the Protocol field is used in IPv4. When extension headers do appear, the Next Header value of each header contains a number indicating the type of the following header in the datagram, so they logically chain together the headers. / 图 26-3：使用 Next Header 字段链接 IPv6 扩展首部。Next Header 字段使设备能够更轻松地处理接收到的 IPv6 数据报中的首部。当数据报没有扩展首部时，“下一个首部”实际上就是 IP Data 字段开头的首部，在本例中是值为 6 的 TCP 首部，这与 IPv4 中 Protocol 字段的用法相同。当存在扩展首部时，每个首部的 Next Header 值都包含一个指示数据报中后续首部类型的编号，从而将这些首部在逻辑上串联起来。
- Figure 26-4: IPv6 Routing extension header format / 图 26-4：IPv6 Routing 扩展首部格式
- Figure 26-5: IPv6 Fragment extension header format / 图 26-5：IPv6 Fragment 扩展首部格式
- Figure 26-6: IPv6 Hop-By-Hop Options and Destination Options header formats Each of these extension headers begins with two fixed fields, Next Header and Header Extension Length. The rest of the header consists of a sequence of variable-length options. Each option has a structure that consists of a type/length/value triplet, shown in Table 26-7. / 图 26-6：IPv6 Hop-By-Hop Options 与 Destination Options 首部格式。这两种扩展首部均以两个固定字段开头：Next Header 和 Header Extension Length。首部的其余部分由一系列可变长度的选项组成。每个选项均采用类型/长度/值（TLV）三元组结构，如表 26-7 所示。
- Figure 27-1: IPv6 datagram fragmentation In this illustration, a 370-byte IPv6 datagram, containing four 30-byte extension headers, is broken into three fragments. The sizes of the fields are shown to scale. The Unfragmentable Part, shown in lighter shading on the left, begins each fragment, followed by the Fragment header (abbreviated as FH in the figure and shown in dark gray). Then, portions of the Fragmentable Part are placed into each fragment in sequence. The Authentication and Destination Options extension headers are part of the Fragmentable Part, so that they appear as part of the first fragment. / 图 27-1：IPv6 数据报分片。本图展示了一个包含四个 30 字节扩展首部的 370 字节 IPv6 数据报被拆分为三个分片的过程。各字段大小按比例绘制。不可分片部分（左侧浅色阴影部分）位于每个分片开头，其后是分片首部（图中缩写为 FH，深灰色显示）。随后，可分片部分的各段按顺序放入各个分片中。认证首部和目的选项扩展首部属于可分片部分，因此它们出现在第一个分片中。

---
# Part II-4: Internet Protocol Version 6 (IPv6) / 第 II-4 部分：网际协议第 6 版（IPv6）

Since 1981, TCP/IP has been built on version 4 of the Internet Protocol (IPv4), discussed at length in the preceding part. IPv4 was created when the giant, worldwide Internet we take for granted today was just a small, experimental network. Considering how much the Internet has grown and changed over the course of two decades, IPv4 has done its job admirably. At the same time, it has been apparent for many years that certain limitations in this venerable protocol would hold back the future growth of the Internet if they were not addressed.

自 1981 年以来，TCP/IP 一直构建在上一部分详细讨论的网际协议第 4 版（IPv4）之上。IPv4 诞生之时，如今我们习以为常的庞大全球互联网还只是一个小型实验性网络。考虑到互联网在二十年间经历了如此巨大的增长与变革，IPv4 的表现堪称出色。然而与此同时，多年来人们也越来越清楚地看到，如果不加以解决，这一历史悠久的协议所存在的某些局限性将会阻碍互联网的未来发展。

Due to the key role that IP plays, changing it is no simple feat. It means a substantial modification to the way that nearly everything in TCP/IP operates. However, even though we find change difficult, most of us know that it is necessary. For the past several years, development of a new version of IP has been under way, officially called Internet Protocol version 6 (IPv6) and also sometimes referred to as IP Next Generation or IPng. IPv6 is poised to take over for IPv4, and it will be the basis for the Internet of the future.

由于 IP 所起的关键作用，对其做出改变绝非易事。这意味着几乎 TCP/IP 中的所有组件的运行方式都要进行重大修改。不过，尽管变革令人感到困难，但我们大多数人都明白它是势在必行的。过去几年中，新一代 IP 协议的研发工作一直在持续推进，其正式名称为网际协议第 6 版（IPv6），有时也被称为下一代 IP 或 IPng。IPv6 正准备接替 IPv4，并将成为未来互联网的基础。

In this part, I provide a detailed description of IPv6. Since IPv6 is still IP, just like IPv4, it performs the same functions: addressing, encapsulation, fragmentation and reassembly, and datagram delivery and routing. For this reason, this discussion of IPv6 is patterned after the discussion of IPv4. There are four chapters: The first covers IPv6 concepts and issues; the second discusses IPv6 addressing; the third discusses IPv6 encapsulation and formatting; and the fourth discusses IPv6 datagram fragmentation, reassembly, and routing.

在本部分中，我将对 IPv6 进行详细阐述。由于 IPv6 与 IPv4 一样本质上仍然是 IP，因此它执行相同的功能：寻址、封装、分片与重组，以及数据报的交付与路由。正因为如此，本部分对 IPv6 的讨论沿用了 IPv4 部分的组织结构，共分为四章：第一章涵盖 IPv6 的概念与相关问题；第二章讨论 IPv6 寻址；第三章讨论 IPv6 封装与格式；第四章讨论 IPv6 数据报的分片、重组与路由。

Since IPv6 represents the evolution of IP, many of its concepts of operation are built on those introduced in IPv4. To avoid unnecessary duplication in this part, I’ve assumed you are familiar with the operation of IPv4, especially addressing and how datagrams are packaged and delivered. If you have not read Part II-3, reviewing it first would be wise, because the description of IPv6 focuses on how it differs from the current IP version.

由于 IPv6 代表了 IP 的演进，其许多运行概念都建立在 IPv4 所引入的基础之上。为避免本部分出现不必要的重复，我假定你已经熟悉 IPv4 的工作原理，尤其是寻址以及数据报的打包与交付方式。如果你尚未阅读第 II-3 部分，建议先回顾一下，因为关于 IPv6 的介绍将重点聚焦于它与现行 IP 版本的不同之处。

You may also wish to refer to the Part II-6, which covers the Internet Control Message Protocol (ICMP), part of which is ICMP version 6—ICMP for IPv6, and the IPv6 Neighbor Discovery (ND) protocol, since these are companions to IPv6.

你还可以参阅第 II-6 部分，其中涵盖了网际控制报文协议（ICMP，包括专为 IPv6 设计的 ICMPv6）以及 IPv6 邻居发现（ND）协议，因为它们都是 IPv6 的配套协议。

# Chapter 24: IPv6 Overview, Changes, and Transition / 第 24 章：IPv6 概述、变更与过渡

Internet Protocol version 6 (IPv6) is destined to be the future of IP, and due to IP’s critical importance, it will form the basis for the future of TCP/IP and the Internet as well. In fact, it’s been under development since the middle of the last decade, and a real IPv6 internetwork has been used for testing for a number of years as well.

网际协议第 6 版（IPv6）注定将成为 IP 的未来，而鉴于 IP 的关键地位，它也将成为 TCP/IP 乃至整个互联网未来的基石。事实上，自上一个十年中期以来，IPv6 就一直在开发之中，而且一个真实的 IPv6 互联网络也已投入测试多年。

Despite this, many people don’t know much about IPv6, other than the fact that it’s a newer version of IP. Some have never even heard of it at all! I’m going to rectify that, of course—but before I delve into the important changes made in IPv6 addressing, packaging, fragmentation, and other functions, let’s start with a bird’s-eye view of IPv6.

尽管如此，许多人除了知道它是 IP 的更新版本之外，对 IPv6 了解甚少，有些人甚至从未听说过它！当然，我打算改变这种状况——但在深入探讨 IPv6 在寻址、封装、分片以及其他功能方面的重要变更之前，让我们先从宏观视角俯瞰一下 IPv6。

In this chapter, I provide a brief higher-level overview of IPv6, including a look at how it differs from IP version 4 (IPv4) in general terms. I begin with a brief overview of IPv6 and why it was created. I list the major changes made in IPv6 and the new additions to the protocol. I also explain some of the difficulties associated with transitioning the enormous global Internet from IPv4 to IPv6.

在本章中，我将对 IPv6 进行简要的高层次概述，包括从总体上了解它与 IP 第 4 版（IPv4）的区别。我首先简要介绍 IPv6 及其诞生的原因，接着列出 IPv6 的主要变更与新增特性，最后阐述将庞大的全球互联网从 IPv4 过渡到 IPv6 所面临的一些困难。

## IPv6 Motivation and Overview / IPv6 的动机与概述

“If it ain’t broke, don’t fix it.” This is one of my favorite pieces of folk wisdom. I generally like to stick with what works, as do most people. And IPv4 works pretty darned well. It’s been around for decades now and has survived the growth of the Internet from a small research network into a globe-spanning powerhouse. So, like a trusty older car that you’ve operated successfully for years, why should you replace it if it still gets the job done?

“没坏就别修。”这是我最喜欢的民间智慧之一。和大多数人一样，我通常也倾向于继续沿用行之有效的东西。而 IPv4 的表现确实相当出色。它已经存在了几十年，并成功支撑互联网从一个小型研究网络发展为跨越全球的强大力量。那么，就像一辆你多年来一直顺利驾驶、值得信赖的老车一样，既然它还能完成任务，为什么要换掉它呢？

Like that older car, you could continue to use IPv4 for the foreseeable future. The question is: at what cost? An older car can be kept in good working order if you are willing to devote the time and money it takes to maintain and service it. However, it will still be limited in some of its capabilities. Its reliability may be suspect. It won’t have the latest features. With the exception of those who like to work on cars as a hobby, it eventually stops making sense to keep fixing up an older vehicle.

正如那辆老车一样，在可预见的未来，你确实可以继续使用 IPv4。但问题是：代价是什么？如果你愿意投入时间和金钱去保养维修，一辆老车也能保持良好的运行状态。然而，它的某些性能终究会受到限制，可靠性可能会令人担忧，而且也不具备最新功能。除了那些把修车当爱好的发烧友之外，一直不停地修补一辆老车最终将不再划算。

In some ways, this isn’t that great of an analogy. Our highways aren’t all that much different than they were in the 1970s, and most other issues related to driving a car haven’t changed all that much in the past 25 years either. The choice of updating a vehicle or not is based on practical considerations more than necessity.

从某些方面看，这个类比并不是很贴切。我们的高速公路与 20 世纪 70 年代相比并没有太大变化，过去 25 年里与开车相关的绝大多数其他情况也同样变化不大。是否更换车辆更多是出于实际考虑，而非迫不得已。

In contrast, look at what has happened to the computer and networking worlds in the last 25 years! Today’s handheld PCs can do more than the most powerful servers could back then. Networking technologies are 100 or even 1,000 times as fast. The number of people connecting to the global Internet has increased by an even larger factor. And the ways that computers communicate have, in many cases, changed dramatically.

相比之下，看看过去 25 年里计算机和网络世界发生了什么！如今的手持 PC 所能完成的工作，甚至超过了当年最强大的服务器。网络技术的速度提升了 100 倍甚至 1,000 倍。接入全球互联网的人数增长了更大的倍数。而且在许多情况下，计算机之间的通信方式也发生了翻天覆地的变化。

IPv4 could be considered in some ways like an older car that has been meticulously maintained and repaired over time. It gets the job done, but its age is starting to show. The main problem with IPv4 is its relatively small address space, a legacy of the decision to use only 32 bits for the IP address. Under the original classful addressing allocation scheme, we would have probably already run out of IPv4 addresses by now. Moving to classless addressing has helped postpone this, as have technologies like IP Network Address Translation (NAT), which allows privately addressed hosts to access the Internet.

在某种意义上，IPv4 就像一辆经过长期精心保养与维修的老车。它依然能完成任务，但已经开始显露老态。IPv4 的主要问题是其地址空间相对较小，这是当初决定仅使用 32 位来表示 IP 地址所遗留下来的问题。如果沿用最初的分类寻址分配方案，我们恐怕现在就已经耗尽 IPv4 地址了。转向无分类寻址（classless addressing）有助于推迟这一时刻的到来，IP 网络地址转换（NAT）等技术也起到了同样作用，它允许使用私有地址的主机访问互联网。

In the end, however, these represent patch jobs and imperfect repairs applied to keep the aging IPv4 automobile on the road. The core problem, the 32-bit address space that is too small for the current and future size of the Internet, can be solved only by moving to a larger address space. This was the primary motivating factor in creating the next version of IP, IPv6.

然而归根结底，这些都只是为了让日渐老化的 IPv4 “汽车”继续上路而打的补丁和不完美的修修补补。最核心的问题——对于互联网当前和未来规模来说都过于狭小的 32 位地址空间——只有通过迁移到更大的地址空间才能真正解决。这正是推动创建下一版 IP 协议即 IPv6 的最主要动机。

> **[Note / 说明]** The reason why the successor to IPv4 is version 6 and not version 5 is because version number 5 was used to refer to an experimental protocol called the Internet Stream Protocol, which was never widely deployed. See Chapter 15 for a full discussion of IP history and versions.
>
> IPv4 的继任者之所以是第 6 版而非第 5 版，是因为版本号 5 曾被用于一个名为网际流协议（Internet Stream Protocol）的实验性协议，而该协议从未得到广泛部署。关于 IP 历史与各版本的完整讨论，请参阅第 15 章。

## IPv6 Standards / IPv6 标准

IPv6 represents the first major change to IP since IPv4 was formalized in 1981. For many years, its core operation was defined in a series of RFCs published in 1998: RFCs 2460 through 2467. The most notable of these are the main IPv6 standard, RFC 2460, “Internet Protocol, Version 6 (IPv6) Specification,” and documents describing the two helper protocols for IPv6: RFC 2461, which describes the IPv6 Neighbor Discovery Protocol (ND), and RFC 2463, which describes Internet Control Message Protocol version 6 (ICMPv6) for IPv6.

IPv6 是自 1981 年 IPv4 正式定型以来对 IP 进行的首次重大变革。多年来，其核心运行机制由 1998 年发布的一系列 RFC 文档（RFC 2460 至 RFC 2467）所定义。其中最值得注意的是 IPv6 主标准 RFC 2460《网际协议第 6 版（IPv6）规范》（*Internet Protocol, Version 6 (IPv6) Specification*），以及描述 IPv6 两个辅助协议的文档：描述 IPv6 邻居发现协议（ND）的 RFC 2461，以及描述用于 IPv6 的网际控制报文协议第 6 版（ICMPv6）的 RFC 2463。

In addition to these, two documents were also written in 1998. They discuss more about IP addressing: RFC 2373, “IP Version 6 Addressing Architecture,” and RFC 2374, “An IPv6 Aggregatable Global Unicast Address Format.” Due to changes in how IPv6 addressing was to be implemented, these were updated in 2003 by RFC 3513, “Internet Protocol Version 6 (IPv6) Addressing Architecture,” and RFC 3587, “IPv6 Global Unicast Address Format.”

除此之外，1998 年还编写了另外两份文档，进一步讨论 IP 寻址：RFC 2373《IP 第 6 版寻址体系结构》（*IP Version 6 Addressing Architecture*）和 RFC 2374《IPv6 可聚合全球单播地址格式》（*An IPv6 Aggregatable Global Unicast Address Format*）。由于 IPv6 寻址实现方式发生了变化，这两份文档在 2003 年分别被 RFC 3513《网际协议第 6 版（IPv6）寻址体系结构》和 RFC 3587《IPv6 全球单播地址格式》所更新。

Many other RFCs define more specifics of how IPv6 works, and many also describe IPv6-compatible versions of other TCP/IP protocols like the Domain Name System (DNS; see Chapter 52) and Dynamic Host Control Protocol (DHCP; see Chapter 61). IPv6 is still very much a work in progress, with new standards being proposed and adopted on a regular basis.

还有许多其他 RFC 定义了 IPv6 工作机制的更多细节，也有不少 RFC 描述了其他 TCP/IP 协议的 IPv6 兼容版本，例如域名系统（DNS，见第 52 章）和动态主机控制协议（DHCP，见第 61 章）。IPv6 仍处于持续演进之中，新标准仍在不断被提出和采纳。

Because IPv6 is the version of IP that’s designed for the next generation of the Internet, it is also sometimes called IP Next Generation or IPng. Personally, I don’t care for this name; it reminds me too much of Star Trek: The Next Generation. Regardless of its name, IPv6 or IPng was designed to take TCP/IP and the Internet “where none have gone before.” (Sorry, I had to!)

由于 IPv6 是为下一代互联网设计的 IP 版本，它有时也被称为下一代 IP（IP Next Generation）或 IPng。我个人不太喜欢这个名字，因为它太容易让我联想到《星际迷航：下一代》（*Star Trek: The Next Generation*）。不管叫什么名字，IPv6（或 IPng）的设计初衷都是带领 TCP/IP 和互联网去往“前人未至之境”。（不好意思，实在忍不住抖了个机灵！）

## Design Goals of IPv6 / IPv6 的设计目标

The problem of addressing was the main motivation for creating IPv6. Unfortunately, this has caused many people to think that the address space expansion is the only change made in IP, which is definitely not the case. Since making a change to IP is such a big deal, it’s something done rarely. It made sense to correct not just the addressing issue, but also to update the protocol in a number of other respects in order to ensure its viability. In fact, even the addressing changes in IPv6 go far beyond just adding more bits to IP address fields.

寻址问题是催生 IPv6 的主要动机。遗憾的是，这导致许多人误以为扩展地址空间是 IP 唯一的改动，事实绝非如此。由于对 IP 进行修改是一件影响极其深远的大事，因此很少轻易为之。既然决定改动，除了解决寻址问题之外，顺便在许多其他方面对协议进行更新以确保其长期生命力显然是明智之举。事实上，即便是 IPv6 在寻址方面的变化，也远远不只是在 IP 地址字段中增加更多位数那么简单。

Some of the most important goals in designing IPv6 include the following:

设计 IPv6 的一些最重要目标包括以下几个方面：

- **Larger Address Space** IPv6 needed to provide more addresses for the growing Internet.

- **更大的地址空间：** IPv6 需要为不断增长的互联网提供更多的地址。

- **Better Management of Address Space** Developers wanted IPv6 to include not only more addresses, but also a more capable way of dividing the address space and using the bits in each address.

- **更好的地址空间管理：** 开发者希望 IPv6 不仅拥有更多地址，还具备更强大的地址空间划分方式以及对每个地址中各比特位的更高效利用机制。

- **Elimination of Addressing Kludges** Technologies like NAT are effectively kludges that make up for the lack of address space in IPv4. IPv6 eliminates the need for NAT and similar work-arounds, allowing every TCP/IP device to have a public address.

- **消除寻址权宜之计：** 诸如 NAT 之类的技术实际上是为了弥补 IPv4 地址空间不足而采用的权宜之计。IPv6 消除了对 NAT 及类似变通方案的需求，使每台 TCP/IP 设备都能拥有一个公网地址。

- **Easier TCP/IP Administration** The designers of IPv6 hoped to resolve some of the current labor-intensive requirements of IPv4, such as the need to configure IP addresses. Even though tools like DHCP eliminate the need to manually configure many hosts, it only partially solves the problem.

- **更简便的 TCP/IP 管理：** IPv6 的设计者希望解决当前 IPv4 中一些耗费人力的管理需求，例如 IP 地址配置。尽管像 DHCP 这样的工具省去了对许多主机进行手动配置的麻烦，但它也只是部分解决了问题。

- **Modern Design for Routing** In contrast to IPv4, which was designed before anyone had an idea what the modern Internet would be like, IPv6 was created specifically for efficient routing in the current Internet, and with the flexibility for the future.

- **面向路由的现代化设计：** 与 IPv4（设计时尚无人能预见现代互联网的模样）不同，IPv6 是专门为了在当前互联网中实现高效路由而创建的，同时兼顾了面向未来的灵活性。

- **Better Support for Multicasting** Multicasting was an option in IPv4 from the start, but support for it has been slow in coming.

- **更好的组播支持：** 组播从一开始就是 IPv4 中的一个可选项，但对它的支持进展缓慢。

- **Better Support for Security** IPv4 was designed at a time when security wasn’t much of an issue because there were a relatively small number of networks on the Internet, and those networks’ administrators often knew each other. Today, security on the public Internet is a big issue, and the future success of the Internet requires that security concerns be resolved.

- **更好的安全支持：** IPv4 设计于安全性尚不是大问题的年代，当时互联网上的网络数量相对较少，而且这些网络的管理员往往彼此相识。如今，公共互联网上的安全是一个重大问题，互联网的未来成功必须妥善解决安全隐患。

- **Better Support for Mobility** When IPv4 was created, there really was no concept of mobile IP devices. The problems associated with computers that move between networks led to the need for Mobile IP. IPv6 builds on Mobile IP and provides mobility support within IP itself.

- **更好的移动性支持：** IPv4 诞生时根本不存在移动 IP 设备的概念。计算机在不同网络间移动所带来的问题催生了对移动 IP（Mobile IP）的需求。IPv6 在移动 IP 的基础上进一步发展，在 IP 协议自身内部直接提供了移动性支持。

> **[Key Concept / 核心概念]** The new version of the IP is Internet Protocol version 6 (IPv6). It was created to correct some of the significant problems of IPv4, especially the looming deficiency of the IPv4 address space, to improve the operation of the protocol as a whole, and to take TCP/IP into the future.
>
> 新版 IP 是网际协议第 6 版（IPv6）。创建它的目的在于纠正 IPv4 的一些重大问题（尤其是日益逼近的 IPv4 地址空间匮乏问题），全面改进协议的运行机制，并引领 TCP/IP 迈向未来。

At the same time that IPv6 was intended to address these and many other issues with traditional IP, its changes are nevertheless evolutionary, not revolutionary. During the many discussions in the Internet Engineering Task Force (IETF) in the 1990s, there were some who said that while we were updating IP, perhaps we should make a complete, radical change to a new type of internetworking protocol completely. The end decision was not to do this, but to define a more capable version of the IP that we’ve been using all along.

尽管 IPv6 旨在解决传统 IP 中的上述问题及许多其他问题，但它的变革依然是渐进式（evolutionary）而非颠覆式（revolutionary）的。在 20 世纪 90 年代互联网工程任务组（IETF）的众多讨论中，曾有人提议趁着更新 IP 的机会，干脆彻底转向一种全新的互联网络协议。但最终的决定并没有这样做，而是定义了一个比我们一直在使用的 IP 更加强大的新版本。

The reason for this is simple: IP, like our trusted older car, works. IPv6 represents an update that strives to add to the best characteristics of IPv4, rather than making everyone start over from scratch with something new and unproven. This design ensures that whatever pain may result from the change from IPv4 to IPv6 can be managed, and hopefully, minimized.

原因很简单：IP 就像我们信赖的那辆老车一样，行之有效。IPv6 代表的是一种在 IPv4 最佳特性基础上力求增色添彩的更新，而不是让所有人都抛开现有基础、从零开始去采用某种未经验证的新技术。这种设计确保了从 IPv4 向 IPv6 过渡所带来的阵痛是可控的，并且有望降到最低。

## Major Changes and Additions in IPv6 / IPv6 的主要变更与新增特性

In the preceding overview, I explained that the primary motivation for creating a new version of IP was to fix the problems with addressing under IPv4. But as you also saw, numerous other design goals existed for the new protocol as well. Once the decision was made to take the significant step of creating a new version of a protocol as important as IP, it made sense to use the opportunity to make as many improvements as possible.

在前面的概述中，我解释了创建新版 IP 的主要动机是解决 IPv4 寻址方面的问题。但正如你也看到的，这一新协议还肩负着许多其他设计目标。一旦决定迈出创建新版 IP 这样重要协议的关键一步，借此机会尽可能多地进行改进显然是合情合理的。

Of course, there is still the problem of the pain of change to worry about, so each potential change or addition in IPv6 needed to have benefits that would outweigh its costs. The resulting design does a good job of providing useful advantages while maintaining most of the core of the original IP. The following are some of the most important changes between IPv4 and IPv6, and they demonstrate some of the ways that the IPv6 team met the design goals for the new protocol:

当然，变革所带来的阵痛仍然是不得不担忧的问题，因此 IPv6 中的每一项潜在变更或新增特性都必须收益大于成本。最终的设计在保留原有 IP 大部分核心机制的同时，出色地提供了诸多实用优势。以下是 IPv4 与 IPv6 之间一些最重要的变化，它们展示了 IPv6 团队实现新协议设计目标的部分方式：

- **Larger Address Space** IPv6 addresses are 128 bits long instead of 32 bits. This expands the address space from around 4 billion addresses to, well, an astronomical number (over 300 trillion trillion trillion addresses).

- **更大的地址空间：** IPv6 地址长度为 128 位，而非 32 位。这使得地址空间从约 40 亿个扩展到了一个天文数字（超过 300 万亿亿亿亿个，即 3 × 10³⁸ 以上）。

- **Hierarchical Address Space** One reason why the IPv6 address size was expanded so much was to allow it to be hierarchically divided to provide a large number of many classes of addresses.

- **分层地址空间：** IPv6 地址长度被大幅扩展的原因之一，是为了能够对其进行分层划分，从而提供数量庞大的各类地址。

- **Hierarchical Assignment of Unicast Addresses** A special global unicast address format was created to allow addresses to be easily allocated across the entire Internet. It allows for multiple levels of network and subnetwork hierarchies at both the Internet service provider (ISP) and the organizational level. It also permits the generation of IP addresses based on underlying hardware interface device IDs such as Ethernet MAC addresses.

- **单播地址的分层分配：** 设计了一种特殊的全球单播地址格式，以便在整个互联网范围内轻松分配地址。它在互联网服务提供商（ISP）和组织机构两个层面上都支持多级网络与子网层次结构。它还允许根据底层硬件接口设备 ID（例如以太网 MAC 地址）自动生成 IP 地址。

- **Better Support for Nonunicast Addressing** Support for multicasting is improved, and support for a new type of addressing, anycast addressing, has been added. This new kind of addressing basically says, “Deliver this message to the easiest-to-reach member of this group,” and potentially enables new types of messaging functionality.

- **更好的非单播寻址支持：** 改进了对组播的支持，并新增了一种新的寻址类型——任播（anycast）寻址。这种新寻址方式的基本含义是“将此报文交付给该组中最容易到达的成员”，从而有可能实现全新的报文传递功能。

- **Autoconfiguration and Renumbering** A provision is included to allow easier autoconfiguration of hosts and renumbering of the IP addresses in networks and subnetworks as needed. A technique also exists for renumbering router addresses.

- **自动配置与重新编号：** 协议中包含相应机制，使主机能够更轻松地进行自动配置，并可在需要时对网络和子网中的 IP 地址进行重新编号。同时也存在用于对路由器地址进行重新编号的技术。

- **New Datagram Format** The IP datagram format has been redefined and given new capabilities. The main header of each IP datagram has been streamlined, and support has been added for the ability to easily extend the header for datagrams that require more control information.

- **全新的数据报格式：** 重新定义了 IP 数据报格式并赋予其新功能。每个 IP 数据报的主首部得到了精简，同时新增了对首部扩展的支持，便于为需要更多控制信息的数据报灵活扩展首部。

- **Support for Quality of Service (QoS)** IPv6 datagrams include QoS features that allow for better support for multimedia and other applications that require QoS.

- **支持服务质量（QoS）：** IPv6 数据报包含 QoS 特性，能够为多媒体及其他需要 QoS 的应用提供更好的支持。

- **Security Support** Security support is designed into IPv6 using the authentication and encryption extension headers and other features.

- **安全支持：** IPv6 在设计上内置了安全支持，通过认证与加密扩展首部以及其他特性来实现安全性。

- **Updated Fragmentation and Reassembly Procedures** The way that the fragmentation and reassembly of datagrams works has been changed in IPv6. The improved routing efficiency better reflects the realities of today’s networks.

- **更新的分片与重组流程：** IPv6 改变了数据报分片与重组的工作方式。改进后的路由效率更好地反映了当今网络的实际情况。

- **Modernized Routing Support** IPv6 is designed to support modern routing systems and allow for expansion as the Internet grows.

- **现代化的路由支持：** IPv6 旨在支持现代路由系统，并允许随着互联网的增长而持续扩展。

- **Transition Capabilities** Since it was recognized from the start that going from IPv4 to IPv6 is a big move, support for the IPv4/IPv6 transition has been provided in numerous areas. This includes a plan for interoperating IPv4 and IPv6 networks, for mapping between IPv4 and IPv6 addresses, and other transition support.

- **过渡能力：** 由于从一开始就认识到从 IPv4 过渡到 IPv6 是一项巨大工程，协议在多个方面提供了对 IPv4/IPv6 过渡的支持，包括 IPv4 与 IPv6 网络互通方案、IPv4 与 IPv6 地址映射以及其他过渡支持机制。

- **Changes to Other Protocols** With the introduction of IPv6, several other TCP/IP protocols that deal intimately with IP have also had to be updated. One of these is ICMP, the most important support protocol for IPv4, which has been revised through the creation of ICMPv6 for IPv6. An addition to TCP/IP is the ND protocol, which performs several functions for IPv6 that were done by the Address Resolution Protocol (ARP) and ICMP in version 4.

- **其他协议的变更：** 随着 IPv6 的引入，其他几个与 IP 紧密相关的 TCP/IP 协议也必须进行更新。其中之一是 IPv4 最重要的辅助协议 ICMP，它已被修订为适用于 IPv6 的 ICMPv6。TCP/IP 还新增了 ND 协议，它为 IPv6 执行了在 IPv4 中原本由地址解析协议（ARP）和 ICMP 完成的多项功能。

The following chapters on IPv6 provide much more detail on these changes and additions to IP. You’ll notice that the majority of these are related to addressing, because that is where the greatest number of important changes were made in IPv6. Of course, routing and addressing are closely related, and the changes to addressing have had a big impact on routing as well.

后续关于 IPv6 的各章将对这些变更和新增特性提供更详细的介绍。你会注意到，其中绝大多数都与寻址有关，因为 IPv6 最重要、数量最多的改动正是在寻址方面。当然，路由与寻址密切相关，寻址方面的变化也对路由产生了重大影响。

## Transition from IPv4 to IPv6 / 从 IPv4 向 IPv6 的过渡

IP is the foundation of the TCP/IP protocol suite and the Internet, and thus it’s somewhat comparable to the foundation of a house in terms of its structural importance. Given this, changing IP is somewhat analogous to making a substantial modification to the foundation of your house. Since IP is used to connect together many devices, it is like changing not just your house, but every house in the world!

IP 是 TCP/IP 协议族和互联网的基石，因此就其结构重要性而言，它在某种程度上堪比一座房子的地基。鉴于此，修改 IP 有点类似于对自家房子的地基进行重大改造。而由于 IP 被用于连接众多设备，这就像不仅要改造你家的房子，还要改造全世界的每一座房子！

How do you change the foundation of a house? Very carefully. The same caution is required with the implementation of IPv6. While most people think IPv6 is something new, the reality is that the planning and development of IPv6 has been underway for nearly a full decade, and if we were starting from scratch, the protocol would have been ready for action years ago. However, there is a truly enormous installed base of IPv4 hardware and software. This means the folks who develop TCP/IP could not just flip a switch and have everyone move over to using IPv6. Instead, a transition from IPv4 to IPv6 had to be planned.

你该如何改造房子的地基？答案是非常小心翼翼。实施 IPv6 同样需要如此谨慎。虽然大多数人认为 IPv6 是个新事物，但现实情况是 IPv6 的规划和开发已经进行了将近整整十年；如果是从零开始的话，该协议早在多年前就已经可以投入使用了。然而，现实中存在着数量极其庞大的 IPv4 软硬件存量设备。这意味着开发 TCP/IP 的人们不可能只是轻按一个开关，就让所有人都切换到 IPv6。相反，必须制定一个从 IPv4 向 IPv6 的过渡计划。

The transition is already under way, though most people don’t know about it. As I said, development of IPv6 itself is pretty much complete, though work continues on refining the protocol and also on the development of IPv6-compatible versions of other protocols. The implementation of IPv6 began with the creation of development networks to test IPv6’s operation. These were connected together to form an experimental IPv6 internetwork called the 6BONE (which is a contraction of the phrase IPv6 backbone). This internetwork has been in operation for several years.

这一过渡其实已经启动，只是大多数人并不知情。如前所述，IPv6 协议本身的开发工作已基本完成，尽管完善协议以及开发其他协议的 IPv6 兼容版本的工作仍在继续。IPv6 的部署始于创建用于测试其运行状况的开发网络。这些网络彼此互联，形成了一个名为 6BONE（“IPv6 backbone”即 IPv6 骨干网的缩写）的实验性 IPv6 互联网络。该互联网络已经运行了好几年。

### IPv4 to IPv6 Transition: Differences of Opinion / IPv4 向 IPv6 过渡：意见分歧

Experimental networks are well and good, but the big issue is transitioning the Internet to IPv6, and here, opinion diverges rather quickly. In one camp are the corporations, organizations, and individuals. All of these groups are quite eager to transition to IPv6 quickly in order to gain the many benefits it promises in the areas of addressing, routing, and security. Others are taking a much more cautious approach, noting that the dire predictions in the mid-1990s of IPv4’s imminent doom have not come to pass, and arguing that we should take our time to make sure IPv6 is going to work on a large scale.

实验网络固然不错，但真正的大问题是如何将整个互联网过渡到 IPv6，而在这个问题上，各方意见很快出现了分歧。一个阵营中的企业、组织和个人都急切希望迅速过渡到 IPv6，以获得它在寻址、路由和安全等领域所承诺的诸多好处。另一些人则采取了谨慎得多的态度，指出 20 世纪 90 年代中期关于 IPv4 即将崩溃的悲观预言并没有成为现实，因此主张我们应该放慢脚步，确保 IPv6 能够在大规模环境下可靠运行。

These two groups will continue to play tug-of-war for the next few years, but it seems that the tide is now turning toward those who want to speed up the now-years-long transition. The move toward adoption of IPv6 as a production protocol is being spearheaded by a number of groups and organizations. IPv6 has a lot of support in areas outside the United States, many of which are running short of IPv4 addresses due to small allocations relative to their size. One such area is Asia, a region with billions of people, rapidly growing Internet use, and a shortage of IPv4 addresses.

这两个阵营在未来几年仍将继续拉锯，但目前风向似乎正在倒向那些希望加快这场已持续多年之过渡进程的人。推动将 IPv6 作为生产协议加以采用的力量，由多个团体和组织率先引领。IPv6 在美国以外的地区获得了大量支持，其中许多地区由于相对于自身规模而言获得的地址分配较少，正面临 IPv4 地址短缺的问题。亚洲就是这样一个地区，它拥有数十亿人口，互联网使用量正在飞速增长，同时 IPv4 地址却十分紧缺。

Within the United States, which has the lion’s share of IPv4 addresses (because the Internet was developed here), there seems to be a bit less enthusiasm for rapid IPv6 deployment. Even here, however, IPv6 got a major shot in the arm in July 2003 when the United States Department of Defense (DoD) announced that starting in October of that year, it would purchase only networking products that included compatibility with IPv6. The DoD (which was responsible for the development of the Internet in the first place) hopes to be fully transitioned to IPv6 by 2008. This will likely have a big impact on the plans of other governmental and private organizations in the United States.

在拥有绝大部分 IPv4 地址的美国（因为互联网正是在这里发展起来的），人们对于快速部署 IPv6 的热情似乎要低一些。不过，即便在这里，IPv6 也在 2003 年 7 月打了一针强心剂：当时美国国防部（DoD）宣布，自当年 10 月起，它将只采购具备 IPv6 兼容能力的网络产品。美国国防部（最初正是它负责开发了互联网）希望在 2008 年前完成向 IPv6 的全面过渡。这很可能会对美国其他政府机构和私营组织的规划产生重大影响。

The creators of IPv6 knew from the start that transition was going to be an important issue with the new protocol. IPv6 is not compatible with IPv4 because the addressing system and datagram format are different. Yet the IPv6 designers knew that since the transition would take many years, it was necessary that they provide a way for IPv4 and IPv6 hosts to interoperate. Consider that in any transition there are always stragglers. Like the old Windows 3.11 PC in the corner that you still need to use once in a while, some devices will remain on IPv4, even when most of the Internet is IPv6, because they were never upgraded.

IPv6 的创建者从一开始就清楚，过渡问题对于新协议来说至关重要。由于寻址系统和数据报格式不同，IPv6 与 IPv4 并不兼容。但 IPv6 的设计者明白，既然过渡需要耗费很多年，就必须提供一种让 IPv4 主机与 IPv6 主机能够相互通信的方法。试想一下，任何过渡过程中总会存在掉队者。就像角落里那台偶尔仍需使用的老旧 Windows 3.11 电脑一样，即使互联网的大部分都已转向 IPv6，仍会有一些设备因为从未升级而停留在 IPv4 上。

> **[Key Concept / 核心概念]** Due to the many differences between IPv4 and IPv6, and the fundamental importance of IP to TCP/IP, an orderly transition has been planned from IPv4 to IPv6 over a period of many years.
>
> 由于 IPv4 与 IPv6 之间存在诸多差异，且 IP 对 TCP/IP 具有根本性的重要意义，人们已规划了一个历时多年的从 IPv4 向 IPv6 的有序过渡过程。

### IPv4 to IPv6 Transition Methods / IPv4 向 IPv6 的过渡方法

The IETF has been working on specific provisions to allow a smooth transition from IPv4 to IPv6, and hardware and software interoperability solutions to let newer IPv6 devices access IPv4 hosts. A technique was included in IPv6 to allow administrators to embed IPv4 addresses within IPv6 addresses. Special methods are defined to handle interoperability, including the following:

IETF 一直在制定专门的机制，以实现从 IPv4 向 IPv6 的平稳过渡，并开发软硬件互操作解决方案，使较新的 IPv6 设备能够访问 IPv4 主机。IPv6 中包含了一项允许管理员将 IPv4 地址嵌入到 IPv6 地址中的技术。为处理互操作性而定义的专门方法包括以下几种：

- **Dual-Stack Devices** Routers and some other devices may be programmed with both IPv4 and IPv6 implementations to allow them to communicate with both types of hosts.

- **双栈设备（Dual-Stack Devices）：** 路由器及其他一些设备可以同时实现 IPv4 和 IPv6 协议栈，从而使其能够与这两种类型的主机进行通信。

- **IPv4/IPv6 Translation** Dual-stack devices may be designed to accept requests from IPv6 hosts, convert them to IPv4 datagrams, send the datagrams to the IPv4 destination, and then process the return datagrams similarly.

- **IPv4/IPv6 转换（Translation）：** 可以将双栈设备设计为接收来自 IPv6 主机的请求，将其转换为 IPv4 数据报并发送至 IPv4 目的地，然后再以类似方式处理返回的数据报。

- **IPv4 Tunneling of IPv6** IPv6 devices that don’t have a path between them consisting entirely of IPv6-capable routers may be able to communicate by encapsulating IPv6 datagrams within IPv4. In essence, they would be using IPv6 on top of IPv4; that is, two network layers. The encapsulated IPv4 datagrams would travel across conventional IPv4 routers.

- **IPv6 over IPv4 隧道（Tunneling）：** 如果两台 IPv6 设备之间的路径并非完全由支持 IPv6 的路由器组成，它们可以通过将 IPv6 数据报封装在 IPv4 数据报内来实现通信。从本质上讲，这是在 IPv4 之上运行 IPv6，即使用两层网络层。封装后的 IPv4 数据报将经由传统的 IPv4 路由器进行传输。

Bear in mind that these solutions generally address only backward compatibility to allow IPv6 devices to talk to IPv4 hardware. Forward compatibility between IPv4 and IPv6 is not possible because IPv4 hosts cannot communicate with IPv6 hosts; they lack the knowledge of how IPv6 works. It is possible that certain special adaptations might be created to allow IPv4 hosts to access IPv6 hosts. But eventually, all IPv4 devices of any importance will want to migrate to IPv6.

请记住，这些解决方案通常只解决了向后兼容性问题，即允许 IPv6 设备与 IPv4 硬件通信。IPv4 与 IPv6 之间的向前兼容性是不可能实现的，因为 IPv4 主机无法直接与 IPv6 主机通信——它们不具备关于 IPv6 工作方式的知识。尽管有可能创建某些特殊适配机制来让 IPv4 主机访问 IPv6 主机，但最终，所有重要的 IPv4 设备都将需要迁移到 IPv6。

The IETF has done such a good job in the past with introducing new technologies, and so much effort has been put into the IPv6 transition, that I am quite confident that the transition to IPv6 will come off with few, if any, problems. One good thing about the transition is that IPv4 is, at the present time, still getting the job done, so there is no big hurry to make the move to IPv6. While technologies such as CIDR and NAT are like Band-Aids on IPv4, they have been very successful ones in extending the useful life of the aging protocol.

IETF 过去在引入新技术方面一直表现出色，而且各方在 IPv6 过渡上也投入了巨大精力，因此我非常有信心向 IPv6 的过渡将会顺利完成，即使遇到问题也会寥寥无几。这一过渡的一大优势在于，IPv4 目前仍然能够完成任务，因此并不急于仓促转向 IPv6。虽然 CIDR 和 NAT 等技术就像是贴在 IPv4 上的创可贴，但它们在延长这一老旧协议的使用寿命方面却非常成功。

# Chapter 25: IPv6 Addressing / 第 25 章：IPv6 寻址

The primary motivation for creating Internet Protocol version 6 (IPv6) was to rectify the addressing problems in version 4 (IPv4). Along with acquiring more addresses, the IPv6 designers desired a way of interpreting, assigning, and using addresses in a way that was more consonant with modern internetworking. So, it’s no surprise that many of the changes in IPv6 are associated with IP addressing. The IPv6 addressing scheme is similar in concept to IPv4 addressing, but has been completely overhauled to create an addressing system that’s capable of supporting continued Internet expansion and new applications for the foreseeable future.

创建互联网协议第 6 版（IPv6）的主要动机是纠正第 4 版（IPv4）中的寻址问题。除了获取更多地址外，IPv6 的设计者还希望以一种更符合现代互联网互联需求的方式来解释、分配和使用地址。因此，IPv6 中的许多变化都与 IP 寻址有关也就不足为奇了。IPv6 寻址方案在概念上与 IPv4 寻址相似，但已经经过了彻底重构，以创建一个在可预见的未来能够支持互联网持续扩展和新应用的寻址系统。

This chapter describes the concepts and methods associated with addressing under IPv6. I begin with a look at some addressing generalities in IPv6, including the addressing model, address types’ size, and address space. I discuss the unique and sometimes confusing representations and notations used for IPv6 addresses and prefixes. Then I look at how addresses are arranged and allocated into types, beginning with an overall look at address space composition and then at the global unicast address format. I describe the new methods used for mapping IP addresses to underlying physical network addresses. I then describe special IPv6 addressing issues, including reserved and private addresses, IPv4 address embedding, anycast and multicast addresses, and autoconfiguration and renumbering of addresses.

本章介绍与 IPv6 寻址相关的概念和方法。我首先介绍 IPv6 中的一些寻址概貌，包括寻址模型、地址类型的大小以及地址空间。接着讨论用于 IPv6 地址和前缀的独特且有时令人困惑的表示法和记法。然后，我将探讨地址是如何排列并分配到各种类型中的，首先从总体上了解地址空间的组成，然后介绍全球单播地址格式。我将描述用于将 IP 地址映射到底层物理网络地址的新方法。随后，我将讨论 IPv6 的特殊寻址问题，包括保留地址和私有地址、IPv4 地址嵌入、任播和组播地址，以及地址的自动配置和重新编号。

Addressing under IPv6 is outlined in the main IPv6 RFC, RFC 2460, “Internet Protocol, Version 6 (IPv6) Specification.” However, most of the details of IPv6 addressing are contained in two other standards: RFC 3513, “Internet Protocol Version 6 (IPv6) Addressing Architecture,” and RFC 3587, “IPv6 Global Unicast Address Format.” These replaced the 1998 standards RFC 2373, “IP Version 6 Addressing Architecture,” and RFC 2374, “An IPv6 Aggregatable Global Unicast Address Format.”

IPv6 下的寻址在主要的 IPv6 RFC——RFC 2460《Internet Protocol, Version 6 (IPv6) Specification》（互联网协议第 6 版规范）中进行了概述。然而，IPv6 寻址的大多数细节包含在另外两个标准中：RFC 3513《Internet Protocol Version 6 (IPv6) Addressing Architecture》（互联网协议第 6 版寻址架构）和 RFC 3587《IPv6 Global Unicast Address Format》（IPv6 全球单播地址格式）。这两个标准取代了 1998 年的标准 RFC 2373《IP Version 6 Addressing Architecture》和 RFC 2374《An IPv6 Aggregatable Global Unicast Address Format》。

> **[Background Information / 背景信息]** As with the other IPv6 chapters in this book, my look at addressing is based somewhat on a contrast to how addressing is done in IPv4. I strongly recommend a thorough understanding of IPv4 addressing, including classless addressing using Classless Inter-Domain Routing (CIDR), as presented in Chapters 16 through 23, before proceeding here. As with the IPv4 addressing sections, familiarity with how binary numbers work, and conversion between binary and decimal numbers is also a good idea. Chapter 4, which provides some background on data representation and the mathematics of computing, may be of assistance in that respect.
>
> 与本书中其他 IPv6 章节一样，我对 IPv6 寻址的介绍在某种程度上基于与 IPv4 寻址方式的对比。在继续阅读本章之前，我强烈建议先透彻理解第 16 章至第 23 章中介绍的 IPv4 寻址知识，包括使用无类别域间路由（CIDR）的无类别寻址。与 IPv4 寻址部分一样，熟悉二进制数的工作原理以及二进制与十进制数之间的转换也是很有必要的。第 4 章提供了关于数据表示和计算数学的一些背景知识，在这方面可能会有所帮助。

## IPv6 Addressing Overview: Addressing Model, Address Types, and Address Size / IPv6 寻址概述：寻址模型、地址类型与地址大小

As you saw in the previous chapter, IPv6 represents a significant update to IP, but its modifications and additions are made without changing the core nature of how IP works. Addressing is the place where most of the differences between IPv4 and IPv6 are seen, but the changes are mostly in how addresses are implemented and used. The overall model used for IP addressing in IPv6 is pretty much the same as it was in IPv4; some aspects have not changed at all, while others have changed only slightly.

正如你在上一章中所看到的，IPv6 代表了对 IP 的重大更新，但其修改和新增内容并没有改变 IP 工作方式的核心本质。寻址是 IPv4 与 IPv6 之间差异最为集中的地方，但这些变化主要体现在地址的实现和使用方式上。IPv6 中用于 IP 寻址的总体模型与 IPv4 基本相同；有些方面完全没有改变，而其他方面也只有轻微的变化。

### IPv6 Addressing Model Characteristics / IPv6 寻址模型的特征

Here are some of the general characteristics of the IPv6 addressing model that are basically the same as in IPv4:

以下是 IPv6 寻址模型中与 IPv4 基本相同的一些总体特征：

- **Core Functions of Addressing:** The two main functions of addressing are still network interface identification and routing. Routing is facilitated through the structure of addresses on the internetwork.

  **寻址的核心功能：** 寻址的两大主要功能仍然是网络接口标识和路由。互联网中的地址结构为路由提供了便利。

- **Network Layer Addressing:** IPv6 addresses are still the ones associated with the network layer in TCP/IP networks and are distinct from data link layer (also sometimes called physical) addresses.

  **网络层寻址：** IPv6 地址仍然是 TCP/IP 网络中与网络层相关联的地址，并且区别于数据链路层（有时也称为物理层）地址。

- **Number of IP Addresses per Device:** Addresses are still assigned to network interfaces, so a regular host like a PC will usually have one (unicast) address, and routers will have more than one for each of the physical networks to which it connects.

  **每台设备的 IP 地址数量：** 地址仍然分配给网络接口，因此像 PC 这样的普通主机通常只有一个（单播）地址，而路由器对于其连接的每个物理网络都会有多个地址。

- **Address Interpretation and Prefix Representation:** IPv6 addresses are like classless IPv4 addresses in that they are interpreted as having a network identifier part and a host identifier part (a network ID and a host ID), but that the delineation is not encoded into the address itself. A prefix-length number, using CIDR-like notation, is used to indicate the length of the network ID (prefix length).

  **地址解释与前缀表示：** IPv6 地址与无类别 IPv4 地址类似，都被解释为包含网络标识部分和主机标识部分（网络 ID 和主机 ID），但两者的分界线并未编码在地址本身之中。这里使用类似于 CIDR 记法的前缀长度数字来表示网络 ID 的长度（前缀长度）。

- **Private and Public Addresses:** Both types of addresses exist in IPv6, though they are defined and used somewhat differently.

  **私有地址与公有地址：** 这两种类型的地址在 IPv6 中都存在，不过它们的定义和使用方式有所不同。

### IPv6 Supported Address Types / IPv6 支持的地址类型

One important change in the addressing model of IPv6 is the address types supported. IPv4 supported three address types: unicast, multicast, and broadcast. Of these, the vast majority of actual traffic was unicast. IP multicast support was not widely deployed until many years after the Internet was established and it continues to be hampered by various issues. Use of broadcast in IP had to be severely restricted for performance reasons (we don’t want any device to be able to broadcast across the entire Internet!).

IPv6 寻址模型中的一个重要变化是所支持的地址类型。IPv4 支持三种地址类型：单播、组播和广播。其中，绝大多数实际流量都是单播。IP 组播支持直到互联网建立许多年后才得到广泛部署，并且至今仍受到各种问题的阻碍。出于性能原因，IP 中的广播使用不得不受到严格限制（我们可不希望任何设备都能在整个互联网上进行广播！）。

IPv6 also supports three address types, but with the following changes:

IPv6 也支持三种地址类型，但有以下变化：

- **Unicast Addresses:** These are standard unicast addresses as in IPv4, one per host interface.

  **单播地址：** 与 IPv4 中的标准单播地址相同，每个主机接口一个。

- **Multicast Addresses:** These are addresses that represent various groups of IP devices. A message sent to a multicast address goes to all devices in the group. IPv6 includes much better multicast features and many more multicast addresses than IPv4. Since multicast under IPv4 was hampered in large part due to lack of support of the feature by many hardware devices, support for multicasting is a required, not optional, part of IPv6.

  **组播地址：** 这些地址代表各种 IP 设备组。发送到组播地址的消息会传递给组中的所有设备。与 IPv4 相比，IPv6 包含更好的组播特性和更多的组播地址。由于 IPv4 下的组播在很大程度上受到许多硬件设备缺乏对该功能支持的阻碍，因此在 IPv6 中，支持组播是强制要求，而非可选项。

- **Anycast Addresses:** Anycast addressing is used when a message must be sent to any member of a group, but does not need to be sent to all of them. Usually the member of the group that is easiest to reach will be sent the message. One common example of how anycast addressing could be used is in load sharing among a group of routers in an organization.

  **任播地址：** 当消息必须发送到某个组中的任意一个成员、但不需要发送到所有成员时，就会使用任播寻址。通常，消息会被发送到该组中最容易到达的成员。任播寻址的一个常见用例是在组织内的一组路由器之间实现负载分担。

Broadcast addressing as a distinct addressing method is gone in IPv6. Broadcast functionality is implemented using multicast addressing to groups of devices. A multicast group to which all nodes belong can be used for broadcasting in a network, for example.

作为一种独立的寻址方法，广播寻址在 IPv6 中已经消失了。广播功能是通过向设备组进行组播寻址来实现的。例如，可以使用一个包含所有节点的组播组来在网络中实现广播。

> **[Key Concept / 核心概念]** IPv6 has unicast and multicast addresses like IPv4. There is, however, no distinct concept of a broadcast address in IPv6. A new type of address, the anycast address, has been added to allow a message to be sent to any one member of a group of devices.
>
> IPv6 与 IPv4 一样拥有单播和组播地址。然而，IPv6 中不再有独立的广播地址概念。新增了一种名为“任播地址”的地址类型，用于将消息发送到一组设备中的任意一个成员。

An important implication of the creation of anycast addressing is removal of the strict uniqueness requirement for IP addresses. Anycast is accomplished by assigning the same IP address to more than one device. The devices must also be specifically told that they are sharing an anycast address, but the addresses themselves are structurally the same as unicast addresses.

创建任播寻址的一个重要影响是取消了对 IP 地址严格唯一性的要求。任播是通过将相同的 IP 地址分配给多台设备来实现的。还必须明确告知这些设备它们正在共享一个任播地址，但这些地址本身在结构上与单播地址相同。

The bulk of the remainder of this chapter focuses on unicast addressing, since it is by far the most important type. Multicast and anycast addressing are given special attention in a separate section later in this chapter.

本章其余大部分内容将重点讨论单播寻址，因为它是迄今为止最重要的地址类型。组播和任播寻址将在本章后面的单独小节中专门介绍。

### IPv6 Address Size and Address Space / IPv6 地址大小与地址空间

Of all the changes introduced in IPv6, easily the most celebrated is the increase in the size of IP addresses, which resulted in a corresponding massive increase in the size of the address space as well. It’s not surprising that these sizes were increased compared to IPv4—everyone has known for years that the IPv4 address space was too small to support the future of the Internet. What’s remarkable is the level of increase and the implications for how Internet addresses are used.

在 IPv6 引入的所有变化中，最受瞩目的无疑是 IP 地址长度的增加，这也带来了地址空间规模相应的巨大增长。与 IPv4 相比，这些规模有所增加并不令人意外——多年来大家都知道 IPv4 地址空间太小，无法支撑互联网的未来。真正令人惊叹的是增长的幅度，以及这对互联网地址使用方式产生的影响。

In IPv4, IP addresses are 32 bits long; these are usually grouped into 4 octets of 8 bits each. The theoretical IPv4 address space is 2³², or 4,294,967,296 addresses. To increase this address space, we simply increase the size of addresses; each extra bit we give to the address size doubles the address space. Based on this, some folks expected the IPv6 address size to increase from 32 to 48 bits, or perhaps 64 bits. Either of these numbers would have given a rather large number of addresses.

在 IPv4 中，IP 地址长度为 32 位，通常分为 4 个 8 位字节（octet）。IPv4 的理论地址空间是 2³²，即 4,294,967,296 个地址。要增加这个地址空间，我们只需增加地址长度；每多增加 1 位，地址空间就会翻倍。基于这一点，有些人曾预计 IPv6 地址长度会从 32 位增加到 48 位，或者可能是 64 位。这两个数字中的任何一个都能提供相当庞大的地址数量。

However, IPv6 addressing doesn’t use either of these figures. Instead, the IP address size jumps all the way to 128 bits, or 16 8-bit octets/bytes. The size of the IPv6 address space is, quite literally, astronomical. Like the numbers that describe the number of stars in a galaxy or the distance to the furthest pulsars, the number of addresses that can be supported in IPv6 is mind-boggling. See Figure 25-1 for an idea of what I mean by astronomical.

然而，IPv6 寻址并未采用这两个数字中的任何一个。相反，IP 地址长度一举跃升至 128 位，即 16 个 8 位字节。IPv6 地址空间的规模毫不夸张地说是一个天文数字。就像描述星系中恒星数量或到最遥远脉冲星的距离一样，IPv6 所能支持的地址数量令人难以置信。请参阅图 25-1，了解我所说的“天文数字”是什么意思。

Since IPv6 addresses are 128 bits long, the theoretical address space, if all addresses were used, is 2¹²⁸ addresses. This number, when expanded out, is 340,282,366,920,938,463,463,374,607,431,768,211,456, which is normally expressed in scientific notation as about 3.4 × 10³⁸ addresses. Whoa! That’s about 340 trillion, trillion, trillion addresses. As I said, it’s pretty hard to grasp just how large this number is. Consider these comparisons:

由于 IPv6 地址长度为 128 位，如果所有地址都被使用，其理论地址空间为 2¹²⁸ 个地址。将这个数字展开就是 340,282,366,920,938,463,463,374,607,431,768,211,456，用科学计数法通常表示为约 3.4 × 10³⁸ 个地址。哇！那大约是 340 万亿 × 万亿 × 万亿（340 undecillion）个地址。正如我所说，很难真正理解这个数字有多庞大。不妨看看下面这些类比：

- It’s enough addresses for many trillions of addresses to be assigned to every human being on the planet.

  它足够为地球上的每一个人分配数万亿个地址。

- The Earth is about 4.5 billion years old. If you had been assigning IPv6 addresses at a rate of 1 billion per second since the Earth was formed, you would have by now used up less than one trillionth of the address space.

  地球的年龄约为 45 亿年。如果从地球形成时起你就以每秒 10 亿个的速度分配 IPv6 地址，到现在所消耗的还不到整个地址空间的万亿分之一。

- The Earth’s surface area is about 510 trillion square meters. If a typical computer has a footprint of about one-tenth of a square meter, you would have to stack computers 10 billion high—blanketing the entire surface of the Earth—to use up that same trillionth of the address space.

  地球的表面积约为 510 万亿平方米。如果一台典型计算机的占地面积约为十分之一平方米，你必须把计算机铺满整个地球表面并堆叠到 100 亿层高，才能用完同样万亿分之一的地址空间。

OK, I think you get the idea. It’s clear that one goal of the decision to go to 128-bit addresses is to make sure that we will never run out of address space again, and it seems quite likely that this will be the case.

好了，我想你已经明白这个意思了。很明显，决定采用 128 位地址的目标之一就是确保我们永远不会再耗尽地址空间，而且看来情况很可能是这样。

![Figure 25-1: A (poor) representation of relative IPv4 and IPv6 address space sizes I wanted to make a cool graphic to show the relative sizes of the IPv4 and IPv6 address spaces. You know, where I would show the IPv6 address space as a big box and the IPv4 address space as a tiny one. The problem is that the IPv6 address space is so much larger than the IPv4 space that there is no way to show it to scale! To make this diagram to scale, imagine the IPv4 address space is the 1.6-inch square above. In that case, the IPv6 address space would be represented by a square the size of the solar system! / 图 25-1：IPv4 与 IPv6 地址空间相对大小的（笨拙）示意图。我原本想制作一张很酷的图来展示 IPv4 和 IPv6 地址空间的相对大小——把 IPv6 地址空间画成一个大盒子，把 IPv4 地址空间画成一个小盒子。问题是 IPv6 地址空间比 IPv4 大得多，根本无法按比例画出来！如果要让这张图按比例呈现，想象一下 IPv4 地址空间是上面那个 1.6 英寸的正方形，那么 IPv6 地址空间将需要用一个太阳系那么大的正方形来表示！](images/fig_25_1.png)

There are drawbacks to having such a huge address space, too. Consider that even with a 64-bit address, we would have a very large address space; 2⁶⁴ equals 18,446,744,073,709,551,616, or about 18 million trillion. These are still probably more addresses than the Internet will ever need. However, by going to 128 bits instead, this has made dealing with IP addresses unruly (as you’ll see in the next section). This has also increased overhead, since every datagram header or other place where IP addresses are referenced must use 16 bytes for each address instead of the 4 bytes that were needed in IPv4, or the 8 bytes that might have been required with a 64-bit address.

拥有如此庞大的地址空间也有缺点。想想看，即使采用 64 位地址，我们也会拥有非常庞大的地址空间；2⁶⁴ 等于 18,446,744,073,709,551,616，即大约 1800 亿亿（约 18 × 10¹⁸）。这可能仍然超过互联网永远所需的地址数量。然而，转而采用 128 位地址却使得处理 IP 地址变得难以驾驭（你将在下一节看到这一点）。这也增加了开销，因为每个数据报头部或其他引用 IP 地址的地方都必须为每个地址使用 16 字节，而不是 IPv4 所需的 4 字节，也不是 64 位地址可能所需的 8 字节。

> **[Key Concept / 核心概念]** The IPv6 address space is really, really big!
>
> IPv6 地址空间真的非常、非常大！

So why the overkill of going to 128 bits? The main reason is flexibility. Even though you can have a couple zillion addresses if we allocate them one at a time, this makes assignment difficult. The developers got rid of class-oriented addressing in IPv4 because it wasted address space. The reality, though, is that being able to waste address space is a useful luxury.

那么，为什么要“杀鸡用牛刀”地用到 128 位呢？主要原因是为了灵活性。即使一个一个地分配地址可以拥有无数个，但这会使分配工作变得困难。开发人员在 IPv4 中摒弃了基于类别的寻址，因为它浪费了地址空间。然而现实是，能够“浪费”地址空间其实是一种非常有用的奢侈。

Having 128 bits allows us to divide the address space and assign various purposes to different bit ranges, while still not having to worry about running out of space. Later in this chapter, in the section describing the IPv6 global unicast address format, you’ll see one way that those 128 bits are put to good use: They allow you to create a hierarchy of networks while still saving 64 bits for host IDs. This hierarchy has its own advantages.

拥有 128 位使我们能够划分地址空间并为不同的位范围指定不同的用途，同时完全不必担心耗尽空间。在本章后面描述 IPv6 全球单播地址格式的一节中，你将看到这 128 位是如何得到有效利用的：它们允许你创建一个网络层次结构，同时仍为主机 ID 保留 64 位。这种层次结构有其自身的优势。

## IPv6 Address and Address Notation and Prefix Representation / IPv6 地址、地址记法与前缀表示

Increasing the size of IP addresses from 32 bits to 128 bits expands the address space to a gargantuan size, thereby ensuring that we will never again run out of IP addresses, and thereby allowing flexibility in how they are assigned and used. Unfortunately, there are some drawbacks to this method, and one of them is that 128-bit numbers are very large. The size makes them awkward and difficult to use.

将 IP 地址长度从 32 位增加到 128 位，使地址空间扩展到了极其庞大的规模，从而确保我们不会再耗尽 IP 地址，并使其分配和使用具有灵活性。不幸的是，这种做法也存在一些缺点，其中之一就是 128 位数字非常大。如此大的长度使得它们笨拙且难以使用。

Computers work in binary, and they have no problem dealing with long strings of ones and zeros, but humans find them confusing. Even the 32-bit addresses of IPv4 are cumbersome for us to deal with, which is why we use dotted decimal notation for them unless we need to work in binary (as with subnetting). However, IPv6 addresses are so much larger than IPv4 addresses that it becomes problematic to use dotted decimal notation. To use this notation, we would split the 128 bits into 16 octets and represent each with a decimal number from 0 to 255. However, we would end up not with 4 of these numbers, but 16. A typical IPv6 address in this notation would appear as follows:

计算机使用二进制工作，处理长串的 1 和 0 对它们来说毫无问题，但人类会觉得它们令人困惑。就连 IPv4 的 32 位地址对我们来说也很繁琐，这就是为什么除非需要用二进制计算（例如子网划分），否则我们都会对它们使用点分十进制记法。然而，IPv6 地址比 IPv4 地址大得多，使用点分十进制记法就会出现问题。如果使用这种记法，我们需要将 128 位拆分为 16 个 8 位字节，并用 0 到 255 之间的十进制数表示每个字节。这样一来，我们最终得到的不是 4 个这样的数字，而是 16 个。一个典型的 IPv6 地址在这种记法下会显示如下：

`128.91.45.157.220.40.0.0.0.0.252.87.212.200.31.255`

The binary and dotted decimal representations of this address are shown near the top of Figure 25-2. In either case, the word elegant doesn’t exactly spring to mind.

该地址的二进制和点分十进制表示形式显示在图 25-2 的顶部附近。无论哪一种，都很难让人联想到“优雅”这个词。

![Figure 25-2: Binary, decimal, and hexadecimal representations of IPv6 addresses The top two rows show binary and dotted decimal representations of an IPv6 address; neither is commonly used (other than by computers themselves!). The top row of the lower table shows the full hexadecimal representation, while the next two rows illustrate zero suppression and compression. The last row shows mixed notation, with the final 32 bits of an IPv6 address shown in dotted decimal notation (212.200.31.255). This is most commonly used for embedded IPv4 addresses. / 图 25-2：IPv6 地址的二进制、十进制和十六进制表示形式。最上面两行展示了一个 IPv6 地址的二进制和点分十进制表示；这两种方式都不常用（除了计算机自身！）。下方表格的第一行展示了完整的十六进制表示，接下来的两行演示了零省略和零压缩。最后一行展示了混合记法，其中 IPv6 地址的最后 32 位以点分十进制记法表示（212.200.31.255）。这最常用于嵌入的 IPv4 地址。](images/fig_25_2.png)

### IPv6 Address Hexadecimal Notation / IPv6 地址的十六进制记法

To make addresses shorter, the decision was made in IPv6 to change the primary method of expressing addresses to use hexadecimal instead of decimal. The advantage of this is that it requires fewer characters to represent an address, and converting from hexadecimal to binary and back again is much easier than converting from binary to decimal or vice versa. The disadvantage is that many people find hexadecimal difficult to comprehend and work with, especially because the notion of 16 values in each digit is a bit strange.

为了缩短地址长度，IPv6 决定将表示地址的主要方法改为使用十六进制而非十进制。这样做的好处是表示一个地址所需的字符更少，而且十六进制与二进制之间的相互转换比二进制与十进制之间的转换容易得多。缺点是许多人觉得十六进制难以理解和使用，尤其是每位有 16 种取值这一概念有点奇怪。

The hexadecimal notation used for IPv6 addresses is similar to the same method used for IEEE 802 MAC addresses, and for technologies like Ethernet. With these MAC addresses, 48 bits are represented by 6 octets, each octet being a hexadecimal number from 0 to FF, separated by a dash or colon, like this:

IPv6 地址使用的十六进制记法类似于 IEEE 802 MAC 地址以及以太网等技术所使用的记法。在这些 MAC 地址中，48 位由 6 个字节表示，每个字节是一个从 0 到 FF 的十六进制数，之间用短横线或冒号分隔，如下所示：

`0A-A7-94-07-CB-D0`

Since IPv6 addresses are larger, they are instead grouped into eight 16-bit words, separated by colons, to create what is sometimes called colon hexadecimal notation, as shown in Figure 25-2. So, the IPv6 address given in the previous example would be expressed as follows:

由于 IPv6 地址更长，它们被分为八个 16 位字（word），之间用冒号分隔，构成了有时被称为冒号十六进制记法（colon hexadecimal notation）的形式，如图 25-2 所示。因此，前面示例中给出的 IPv6 地址将被表示为：

`805B:2D9D:DC28:0000:0000:FC57:D4C8:1FFF`

To keep the address size down, leading zeros can be suppressed in the notation so you can immediately reduce this to the following:

为了缩短地址长度，记法中可以省略前导零（leading zeros），因此你可以立即将其缩减为：

`805B:2D9D:DC28:0:0:FC57:D4C8:1FFF`

Well, it’s definitely shorter than dotted decimal, but still pretty long. When you are dealing with numbers this big, there’s only so much you can do. This is part of why the use of Domain Name System (DNS) names for hosts becomes much more important under IPv6 than it is in IPv4: Who could remember a hex address that long?

嗯，它确实比点分十进制短了，但仍然相当长。处理这么大的数字时，我们能做的也有限。这也是为什么在 IPv6 下为主机使用域名系统（DNS）名称变得比在 IPv4 中重要得多的部分原因：谁能记住那么长的十六进制地址呢？

### Zero Compression in IPv6 Addresses / IPv6 地址中的零压缩

Fortunately, there is a shortcut that can be applied to shorten some addresses even further. This technique is sometimes called zero compression. The method allows a single string of contiguous zeros in an IPv6 address to be replaced by double colons. So, for example, the previous address could be expressed as follows:

幸运的是，还有一种快捷方式可以将某些地址进一步缩短。这种技术有时被称为零压缩（zero compression）。该方法允许将 IPv6 地址中连续的一串零替换为双冒号。例如，前面的地址可以表示为：

`805B:2D9D:DC28::FC57:D4C8:1FFF`

You know how many zeros are replaced by the two colons (::) because you can see how many fully expressed (uncompressed) hexadecimal words are in the address. In this case, there are six, so the :: represents two zero words. To prevent ambiguity, the double colons can appear only once in any IP address, because if it appeared more than once, you could not tell how many zeros were replaced in each instance. So, if the example address were 805B:2D9D:DC28:0:0:FC57:0:0, you could replace either the first pair of zeros or the second, but not both.

你可以通过查看地址中完整表示（未压缩）的十六进制字的数量，来判断双冒号（::）替换了多少个零。在这个例子中，有六个完整的字，所以 :: 代表两个全零字。为了避免歧义，双冒号在任何 IP 地址中只能出现一次，因为如果出现多次，你就无法判断每次各自替换了多少个零。因此，如果示例地址是 `805B:2D9D:DC28:0:0:FC57:0:0`，你可以替换第一对零或第二对零，但不能同时替换两对。

Zero compression doesn’t make the example much shorter, but due to how IPv6 addresses are structured, long strings of zeros are common. For example, consider this address:

零压缩并没有让上面这个例子变短多少，但由于 IPv6 地址的结构特点，长串的零非常常见。例如，考虑下面这个地址：

`FF00:4501:0:0:0:0:0:32`

With compression, this could be shortened as follows:

经过压缩后，它可以缩短为：

`FF00:4501::32`

The technique works even better on special addresses. The full IPv6 loopback address is written as follows:

这种技术在特殊地址上的效果更好。完整的 IPv6 回环地址写作：

`0:0:0:0:0:0:0:1`

With compression, the loopback address looks like this:

经过压缩后，回环地址看起来是这样：

`::1`

For even more fun, consider the especially odd IPv6 unspecified address, as shown here:

更有趣的是，考虑一下非常奇特的 IPv6 未指定地址（unspecified address），如下所示：

`0:0:0:0:0:0:0:0`

Apply zero compression to an address that is all zeros, and what do you get?

对一个全零地址应用零压缩，你会得到什么？

`::`

No numbers at all! Of course, thinking of :: as an address does take some getting used to.

完全没有数字！当然，把 `::` 当作一个地址确实需要适应一下。

> **[Key Concept / 核心概念]** For brevity, IPv6 addresses are represented using eight sets of four hexadecimal digits, a form called colon hexadecimal notation. Additional techniques, called zero suppression and zero compression, are used to reduce the size of displayed addresses further by removing unnecessary zeros from the presentation of the address.
>
> 为了简洁，IPv6 地址使用八组四位十六进制数字来表示，这种形式称为冒号十六进制记法。此外，还使用被称为零省略（zero suppression）和零压缩（zero compression）的技术，通过去掉地址表示中不必要的零来进一步缩短所显示地址的长度。

### IPv6 Mixed Notation / IPv6 混合记法

There is also an alternative notation used in some cases, especially for expressing IPv6 addresses that embed IPv4 addresses (discussed later in this chapter). For these, it is useful to show the IPv4 portion of the address in the older dotted decimal notation, since that’s what you use for IPv4. Since embedding uses the last 32 bits for the IPv4 address, the notation has the first 96 bits in colon hexadecimal notation and the last 32 bits in dotted decimal. So, to take the earlier example again, in mixed notation it would be shown as follows:

在某些情况下还会使用另一种替代记法，尤其是用于表示嵌入了 IPv4 地址的 IPv6 地址（本章后面会讨论）。对于这类地址，将地址中的 IPv4 部分以较旧的点分十进制记法显示会非常有用，因为那正是你在 IPv4 中使用的格式。由于嵌入方式使用最后 32 位来存放 IPv4 地址，因此这种记法将前 96 位表示为冒号十六进制记法，将最后 32 位表示为点分十进制记法。再以上面的示例地址为例，用混合记法表示如下：

`805B:2D9D:DC28::FC57:212.200.31.255`

This isn’t really a great example of mixed notation, because embedding usually involves long strings of zeros followed by the IPv4 address. Thus, zero compression comes in very handy here. Instead of seeing something like this:

这其实并不是混合记法的一个很好的例子，因为地址嵌入通常包含长串的零，后面跟着 IPv4 地址。因此，零压缩在这里非常实用。与其看到下面这样的地址：

`0:0:0:0:0:0:212.200.31.255`

You will typically see this:

你通常会看到这样：

`::212.200.31.255`

At first glance, this appears to be an IPv4 address. You must keep a close eye on those colons in IPv6!

乍一看，这像是一个 IPv4 地址。在 IPv6 中，你必须仔细留意那些冒号！

> **[Key Concept / 核心概念]** A special mixed notation is defined for IPv6 addresses whose last 32 bits contain an embedded IPv4 address. In this notation, the first 96 bits are displayed in regular colon hexadecimal notation, and the last 32 bits are displayed in IPv4-style dotted decimal.
>
> 对于最后 32 位包含嵌入 IPv4 地址的 IPv6 地址，定义了一种特殊的混合记法。在这种记法中，前 96 位以常规的冒号十六进制记法显示，最后 32 位以 IPv4 风格的点分十进制记法显示。

### IPv6 Address Prefix Length Representation / IPv6 地址前缀长度表示

Like IPv4 classless addresses, IPv6 addresses are fundamentally divided into a number of network ID bits followed by a number of host ID bits. The network identifier is called the prefix, and the number of bits used is the prefix length. This prefix is represented by adding a slash after the address and then putting the prefix length after the slash. This is the same method used for classless IPv4 addressing with CIDR. For example, if the first 48 bits of the sample address were the network ID (prefix), then we would express this as `805B:2D9D:DC28::FC57:D4C8:1FFF/48`.

与 IPv4 无类别地址一样，IPv6 地址从根本上也被划分为若干网络 ID 位和随后的若干主机 ID 位。网络标识符称为前缀（prefix），所使用的位数称为前缀长度（prefix length）。该前缀通过在地址后添加一条斜线并在斜线后写上前缀长度来表示。这与使用 CIDR 的无类别 IPv4 寻址所用的方法相同。例如，如果示例地址的前 48 位是网络 ID（前缀），那么我们就将其表示为 `805B:2D9D:DC28::FC57:D4C8:1FFF/48`。

> **[Key Concept / 核心概念]** In IPv6, the size of an address’s prefix is indicated by the prefix length that follows the address, separated with a slash, just as it is done in IPv4 classless addressing.
>
> 在 IPv6 中，地址前缀的大小通过跟在地址后面、以斜线分隔的前缀长度来指示，正如 IPv4 无类别寻址中的做法一样。

As in IPv4, specifiers for whole networks will typically end in long strings of zeros. These can be replaced by double colons (::) using zero compression. For example, the 48-bit network ID for the previous example is `805B:2D9D:DC28:0:0:0:0:0/48`, or `805B:2D9D:DC28::/48`. You must include the “::” if replacing the trailing zeros.

与 IPv4 中一样，用于表示整个网络的标识符通常以长串的零结尾。可以使用零压缩将这些零替换为双冒号（::）。例如，上一个示例的 48 位网络 ID 是 `805B:2D9D:DC28:0:0:0:0:0/48`，或者 `805B:2D9D:DC28::/48`。如果替换了尾部的零，必须包含 “::”。

## IPv6 Address Space Allocation / IPv6 地址空间分配

After dealing for so many years with the very small IPv4 address space, the enormous number of addresses in IPv6 must have made the Internet Engineering Task Force (IETF) engineers feel like kids in a candy shop. They were good kids, however, and didn’t run wild, grabbing all the candy they could find and gobbling it up. They very carefully considered how to divide the address space for various uses. Of course, when you have this much candy, sharing becomes pretty easy.

在面对非常狭小的 IPv4 地址空间那么多年之后，IPv6 中庞大的地址数量肯定让互联网工程任务组（IETF）的工程师们感觉像是走进了糖果店的孩子。不过他们是乖孩子，并没有失控地抓起能找到的所有糖果狼吞虎咽。他们非常谨慎地考虑了如何将地址空间划分为各种用途。当然，当你有这么多“糖果”时，分享也就变得相当容易了。

As was the case with IPv4, the two primary concerns in deciding how to divide the IPv6 address space were address assignment and routing. The designers of IPv6 wanted to structure the address space to make allocation of addresses to Internet service providers (ISPs), organizations, and individuals as easy as possible.

与 IPv4 的情况一样，决定如何划分 IPv6 地址空间时主要关注的两个问题是地址分配和路由。IPv6 的设计者希望通过构建地址空间的结构，使向互联网服务提供商（ISP）、组织和个人分配地址尽可能容易。

At first, perhaps ironically, this led the creators of IPv6 back full circle to the use of specific bit sequences to identify different types of addresses, just like the old classful addressing scheme. The address type was indicated by a set of bits at the start of the address, called the format prefix (FP). The format prefix was conceptually identical to the one to four bits used in IPv4 classful addressing to denote address classes, but was variable in length, ranging from three to ten bits. Format prefixes were described in RFC 2373.

起初，或许有点讽刺的是，这让 IPv6 的创建者绕了一圈又回到了使用特定位序列来标识不同地址类型的做法，就像旧的有类别寻址方案一样。地址类型由地址开头的一组位来指示，称为格式前缀（Format Prefix，简称 FP）。格式前缀在概念上与 IPv4 有类别寻址中用来表示地址类别的 1 到 4 位完全相同，但长度可变，范围从 3 位到 10 位不等。格式前缀在 RFC 2373 中进行了描述。

In the years following the publication of RFC 2373, the gurus who run the Internet had a change of heart regarding how address blocks should be considered. They still wanted to divide the IPv6 address space into variably sized blocks for different purposes. However, they realized that many people were starting to consider the use of format prefixes to be equivalent to the old class-oriented IPv4 system. Their main concern was that implementers might program into IPv6 hardware logic to make routing decisions based only on the first few bits of the address. This was specifically not how IPv6 is supposed to work; for one thing, the allocations are subject to change.

在 RFC 2373 发布后的几年里，掌管互联网的专家们对如何看待地址块的态度发生了转变。他们仍然希望将 IPv6 地址空间划分为不同大小的块以供不同用途。然而，他们意识到许多人开始将格式前缀的使用等同于旧的基于类别的 IPv4 系统。他们的主要担忧是，实现者可能会在 IPv6 硬件中编入仅根据地址前几位就做出路由决策的逻辑。这恰恰不是 IPv6 应有的工作方式；首先，这些分配方案是可能发生变化的。

Thus, one of the modifications made in RFC 3513 was to change the language regarding IPv6 address allocations, and specifically, to remove the term format prefix from the standard. The allocation of different parts of the address space is still done based on particular patterns of the first three to ten bits of the address to allow certain categories to have more addresses than others. The elimination of the specific term denoting this is intended to convey that these bits should not be given special attention.

因此，RFC 3513 所做的修改之一就是改变了关于 IPv6 地址分配的表述，特别是从标准中删除了“格式前缀”这一术语。地址空间不同部分的分配仍然基于地址前 3 到 10 位的特定模式来进行，以允许某些类别拥有比其他类别更多的地址。取消表示这一概念的专门术语，是为了传达不应给予这些位特殊对待的意图。

Table 25-1 shows the allocations of the IPv6 address space and what fraction of the total address space each represents.

表 25-1 展示了 IPv6 地址空间的分配情况以及每部分所占总地址空间的比例。

![Table 25-1](images/table_25_1.png)

This is more complicated than the IPv4 classful scheme because there are so many more categories and they range greatly in size, even if most of them are currently unassigned.

这比 IPv4 有类别方案更复杂，因为类别多得多，且规模差异巨大，尽管其中大部分目前尚未分配。

An easier way to make sense of this table is to consider the division of the IPv6 address space into eighths. Of these eight groups, one (001) has been reserved for unicast addresses; a second (000) has been used to carve out smaller reserved blocks, and a third (111) has been used for sub-blocks for local and multicast addresses. Five are completely unassigned.

理解这张表的一个更简单的方法是将 IPv6 地址空间看作被分成了八等份。在这八组中，一组（001）被保留用于单播地址；第二组（000）被用于划分出较小的保留块；第三组（111）被用于本地和组播地址的子块。其余五组完全未分配。

You can see that the IPv6 designers have taken great care to allocate only the portion of these “eighths” of the address space that they felt was needed for each type of address. For example, only a small portion of the part of the address space beginning 111 was used, with most of it left aside. In total, only 71/512ths of the address space is assigned right now, or about 14 percent. The other 86 percent is unassigned and kept aside for future use. (Bear in mind that even 1/1024th of the IPv6 address space is gargantuan—it represents trillions of trillions of addresses.)

你可以看到，IPv6 的设计者非常谨慎，只从地址空间的这“八等份”中分配了他们认为每种地址类型所需的份额。例如，以 111 开头的那部分地址空间只使用了一小部分，大部分都留作备用。总的来说，目前整个地址空间中只有 71/512 被分配了，约占 14%。另外 86% 尚未分配，保留供将来使用。（请记住，即使是 IPv6 地址空间的 1/1024 也极其庞大——它代表了数万亿乘数万亿个地址。）

Later sections in this chapter provide more information on several of these address blocks. Note that the 0000 0000 reserved block is used for several special address types, including the loopback address, the unspecified address, and IPv4 address embedding. The 1111 1111 format prefix identifies multicast addresses; this string is FF in hexadecimal, so any address beginning with FF is a multicast address in IPv6.

本章后面的小节将提供有关其中几个地址块的更多信息。请注意，0000 0000 保留块用于几种特殊的地址类型，包括回环地址、未指定地址和 IPv4 地址嵌入。1111 1111 格式前缀标识组播地址；这个位串在十六进制中是 FF，因此在 IPv6 中任何以 FF 开头的地址都是组播地址。

## IPv6 Global Unicast Address Format / IPv6 全球单播地址格式

It is anticipated that unicast addressing will be used for the vast majority of Internet traffic under IPv6, as is the case for IPv4. It is for this reason that the largest of the assigned blocks of the IPv6 address space is dedicated to unicast addressing. A full one-eighth slice of the enormous IPv6 address “pie” is assigned to unicast addresses, which are indicated by a 001 in the first three bits of the address. The question is: How do we use the remaining 125 bits in the spacious IP addresses?

与 IPv4 一样，预计在 IPv6 下绝大多数互联网流量都将使用单播寻址。正因为如此，IPv6 地址空间中最大的一个已分配块专门用于单播寻址。在庞大的 IPv6 地址“大饼”中，整整八分之一被分配给了单播地址，这些地址的前三位为 001。问题是：我们该如何使用这宽敞的 IP 地址中剩下的 125 位呢？

### Rationale for a Structured Unicast Address Block / 构建结构化单播地址块的理由

When IPv4 was first created, the Internet was rather small, and the model for allocating address blocks was based on a central coordinator: the Internet Assigned Numbers Authority (IANA). Everyone who wanted address blocks would go straight to the central authority. As the Internet grew, this model became impractical. Today, IPv4’s classless addressing scheme allows variable-length network IDs and hierarchical assignment of address blocks. Big ISPs get large blocks from the central authority, and then subdivide them and allocate them to their customers, and so on. This is managed by today’s ISPs, but there is nothing in the address space that helps manage the allocation process. In turn, each organization has the ability to further subdivide its address allocation to suit its internal requirements.

在 IPv4 刚创建时，互联网规模相当小，分配地址块的模型基于一个中央协调机构：互联网号码分配机构（IANA）。任何想要地址块的人都会直接去找这个中央机构。随着互联网的增长，这种模式变得不切实际。如今，IPv4 的无类别寻址方案允许使用可变长度的网络 ID 并分层分配地址块。大型 ISP 从中央机构获取大块地址，然后将其细分并分配给自己的客户，依此类推。这一过程由当今的 ISP 管理，但地址空间本身并没有任何机制来协助管理这一分配过程。反过来，每个组织也能够进一步细分其分得的地址，以满足内部需求。

The designers of IPv6 had the benefit of this experience and realized there would be tremendous advantages to designing the unicast address structure to reflect the overall topology of the Internet. These include the following:

IPv6 的设计者受益于这些经验，意识到如果将单播地址结构设计成能够反映互联网的整体拓扑，将会带来巨大的优势。这些优势包括：

- Easier allocation of address blocks at various levels of the Internet topological hierarchy.

  更容易在互联网拓扑层次结构的各个级别分配地址块。

- IP network addresses that automatically reflect the hierarchy by which routers move information across the Internet, thereby allowing routes to be easily aggregated for more efficient routing.

  IP 网络地址能够自动反映路由器在互联网中转发信息的层次结构，从而使路由能够轻松聚合以实现更高效的路由。

- Flexibility for organizations like ISPs to subdivide their address blocks for customers.

  ISP 等组织可以灵活地为客户细分其地址块。

- Flexibility for end-user organizations to subdivide their address blocks to match internal networks, much as subnetting did in IPv4.

  终端用户组织可以灵活地细分其地址块以匹配内部网络，这与 IPv4 中的子网划分非常相似。

- Greater meaning to IP addresses. Instead of just being a string of 128 bits with no structure, it would become possible to look at an address and know certain things about it.

  赋予 IP 地址更丰富的含义。它不再只是一串没有结构的 128 位二进制数，而是可以通过查看地址来了解有关它的一些信息。

### Generic Division of the Unicast Address Space / 单播地址空间的通用划分

The most generic way of dividing up the 128 bits of the unicast address space is into three sections, as shown in Table 25-2.

将单播地址空间的 128 位进行划分的最通用方式是分为三个部分，如表 25-2 所示。

![Table 25-2](images/table_25_2.png)

The global routing prefix and subnet identifier represent the two basic levels at which addresses need to be hierarchically constructed: that is, global and site-specific. The routing prefix consists of a number of bits that can be further subdivided according to the needs of Internet registries and ISPs. This subdivision reflects the topography of the Internet as a whole. The subnet ID gives a number of bits to site administrators for creating an internal network structure suiting each administrator’s needs.

全球路由前缀和子网标识符代表了地址需要分层构建的两个基本层次：即全球层面和站点特定层面。路由前缀由若干位组成，可以根据互联网注册机构和 ISP 的需要进行进一步细分。这种细分反映了整个互联网的拓扑结构。子网 ID 则为站点管理员提供若干位，以便创建符合各自需求的内部网络结构。

### IPv6 Implementation of the Unicast Address Space / 单播地址空间的 IPv6 实现

In theory, any size for n and m (see Table 25-2) could be used. The implementation chosen for IPv6, however, assigns 48 bits to the routing prefix and 16 bits to the subnet identifier. This means 64 bits are available for interface identifiers, which are constructed based on the IEEE EUI-64 format, as described in the next section. Thus, the overall IPv6 unicast address format is constructed as shown in Table 25-3 and illustrated in Figure 25-3.

理论上，n 和 m（见表 25-2）可以使用任意大小。然而，IPv6 所选择的实现方案为路由前缀分配 48 位，为子网标识符分配 16 位。这意味着有 64 位可用于接口标识符，接口标识符基于 IEEE EUI-64 格式构建（将在下一节介绍）。因此，整体的 IPv6 单播地址格式如表 25-3 所示，并在图 25-3 中进行了说明。

![Table 25-3](images/table_25_3.png)

![Figure 25-3: IPv6 global unicast address format / 图 25-3：IPv6 全球单播地址格式](images/fig_25_3.png)

> **[Key Concept / 核心概念]** The part of the IPv6 address space set aside for unicast addresses is structured into an address format that uses the first 48 bits for the routing prefix (like a network ID), the next 16 bits for a subnet ID, and the final 64 bits for an interface ID (like a host ID).
>
> IPv6 地址空间中为单播地址预留的部分采用了一种结构化的地址格式：前 48 位用于路由前缀（类似于网络 ID），接下来的 16 位用于子网 ID，最后 64 位用于接口 ID（类似于主机 ID）。

Due to this structure, most end sites (regular companies and organizations, as opposed to ISPs) will be assigned IPv6 networks with a 48-bit prefix. In common parlance, these network identifiers have now come to be called 48s or /48s.

由于这种结构，大多数终端站点（普通公司和组织，相对于 ISP 而言）都会被分配具有 48 位前缀的 IPv6 网络。在通常的说法中，这些网络标识符现在被称为 48 或 /48。

The 16 bits of subnet ID allow each site considerable flexibility in creating subnets that reflect the site’s network structure. Here are some example uses of the 16 bits:

16 位的子网 ID 为每个站点在创建反映其网络结构的子网时提供了相当大的灵活性。以下是这 16 位的一些使用示例：

- A smaller organization can just set all the bits in the subnet ID to zero and have a flat internal structure.

  规模较小的组织可以直接将子网 ID 中的所有位设为零，采用扁平的内部结构。

- A medium-sized organization could use all the bits in the subnet ID to perform the equivalent of straight subnetting under IPv4, thereby assigning a different subnet ID to each subnet. There are 16 bits here, and this allows a whopping 65,536 subnets!

  中等规模的组织可以使用子网 ID 中的所有位来执行相当于 IPv4 中的直接子网划分，从而为每个子网分配一个不同的子网 ID。这里有 16 位，这意味着它允许划分出多达 65,536 个子网！

- A larger organization can use the bits to create a multiple-level hierarchy of subnets, exactly like IPv4’s Variable Length Subnet Masking (VLSM). For example, the company could use two bits to create four subnets. It could then take the next three bits to create eight sub-subnets in some or all of the four subnets. There would still be 11 more bits to create sub-sub-subnets, and so forth.

  规模较大的组织可以使用这些位来创建多级子网层次结构，正如 IPv4 的可变长子网掩码（VLSM）一样。例如，公司可以用 2 位创建 4 个子网，然后再用接下来的 3 位在其中部分或全部 4 个子网中各创建 8 个二级子网。此时仍然还有 11 位可用于创建三级子网，以此类推。

### Original Division of the Global Routing Prefix: Aggregators / 全球路由前缀的原始划分：聚合器

The global routing prefix is similarly divided into a hierarchy, but one that has been designed for the use of the entire Internet, like CIDR. There are 45 bits available here (48 bits minus the first three that are fixed at 001). That is a lot. When the unicast address structure was first detailed in RFC 2374, that document described a specific division of the 45 bits based on a two-level hierarchical topology of Internet registries and providers. These organizations were described as follows:

全球路由前缀同样被划分为一个层次结构，但它是像 CIDR 一样为整个互联网设计使用的。这里有 45 个可用位（48 位减去固定为 001 的前 3 位），数量相当充裕。当 RFC 2374 首次详细说明单播地址结构时，该文档描述了基于互联网注册机构和提供商两级分层拓扑对这 45 位的特定划分。这些组织的描述如下：

- **Top-Level Aggregators (TLAs):** These refer to the largest Internet organizations, which were to be assigned large blocks of IPv6 addresses from registration authorities.

  **顶级聚合器（TLA）：** 指最大的互联网组织，它们将从注册机构获得大块的 IPv6 地址。

- **Next-Level Aggregators (NLAs):** These organizations would get blocks of addresses from TLAs and divide them for end-user organizations (sites).

  **下一级聚合器（NLA）：** 这些组织将从 TLA 获得地址块，并将其划分后分配给终端用户组织（站点）。

The 45 bits were split between these two uses, with a few bits reserved in the middle to allow expansion of either field if needed. Thus, the RFC 2374 structure for the 45 bits appeared as listed in Table 25-4.

这 45 位被分配给这两种用途，并在中间保留了几位以便在需要时扩展任一字段。因此，RFC 2374 中这 45 位的结构如表 25-4 所示。

![Table 25-4](images/table_25_4.png)

You’ll notice my use of the past tense in the description of the TLA/NLA structure, and that table heading is a pretty big giveaway, too. In August 2003, RFC 3587 was published, which in a nutshell says, “Uh, never mind about all that TLA/NLA stuff.” The decision was made that having this structure hardwired into an Internet standard was inflexible, and it made more sense to let the regional Internet registries (APNIC, ARIN, LACNIC, and RIPE) decide for themselves how to use the 45 bits.

你可能会注意到我在描述 TLA/NLA 结构时使用了过去时，而且那个表格标题也透露了很大信息。2003 年 8 月，RFC 3587 正式发布，简单来说它就是在说：“呃，别管那些 TLA/NLA 的东西了。”当时做出的决定是，将这种结构硬编码到互联网标准中缺乏灵活性，让区域互联网注册机构（APNIC、ARIN、LACNIC 和 RIPE）自行决定如何使用这 45 位更为合理。

> **[Note / 说明]** The obsoleting of the TLA/NLA structure occurred after many years of people getting used to it, so for some time to come, you will still routinely see those terms mentioned in IPv6 descriptions. (This is why I included discussion of them here.)
>
> TLA/NLA 结构的废弃是在人们已经习惯了它很多年之后才发生的，因此在未来一段时间内，你仍然会经常在 IPv6 的描述中看到这些术语。（这也是我在此包含对它们讨论的原因。）

### A Sample Division of the Global Routing Prefix into Levels / 全球路由前缀分层划分示例

There is no single structure for determining how the 48-bit routing prefix is divided in the global unicast hierarchy. As one example, it might be possible to divide it into three levels, as shown in Table 25-5 and illustrated in Figure 25-4.

关于如何在全球单播层次结构中划分 48 位路由前缀，并没有单一的固定结构。作为一个示例，可以将其划分为三个层级，如表 25-5 所示，并在图 25-4 中进行了说明。

![Table 25-5](images/table_25_5.png)

![Figure 25-4: Example of IPv6 unicast routing prefix structure The top row shows the global IPv6 unicast address format. The second shows one way to divide the global routing prefix into three levels using 10, 12, and 23 bits, respectively. The third row shows how the first 10 bits are used to create 2¹⁰, or 1,024, different level 1 blocks. The next row illustrates that for each of these 13-bit prefixes, you could have 2¹², or 4,096, level 2 blocks. Then, within each 25-bit level 2 ID, you have 23 bits, or 8,388,608, level 3 blocks. At the bottom, a level 3 or /48 would be assigned to an individual organization. / 图 25-4：IPv6 单播路由前缀结构示例。最上面一行显示全球 IPv6 单播地址格式。第二行显示了一种分别使用 10 位、12 位和 23 位将全球路由前缀划分为三个层级的方法。第三行显示如何使用前 10 位创建 2¹⁰（即 1,024）个不同的 1 级地址块。下一行说明对于每个 13 位前缀，可以有 2¹²（即 4,096）个 2 级地址块。然后，在每个 25 位的 2 级 ID 中，有 23 位，即 8,388,608 个 3 级地址块。最底部是一个 3 级地址块（即 /48），它将被分配给单个组织。](images/fig_25_4.png)

This is just one possible theoretical way that the bits in a /48 network address could be assigned. As you can see, with so many bits, there is a lot of flexibility. In the previous scheme, you can have over four million level 2 organizations, each of which can assign eight million /48 addresses. And each of those is equivalent in size to an IPv4 Class B address (over 65,000 hosts)!

这只是 /48 网络地址中各位可能采用的一种理论分配方式。正如你所看到的，由于位数如此之多，灵活性非常大。在上面的方案中，可以有超过 400 万个 2 级组织，每个组织可以分配 800 万个 /48 地址。而其中的每一个 /48 在规模上都相当于一个 IPv4 B 类地址（超过 65,000 个主机）！

The removal of RFC 2374’s fixed structure for the global routing prefix is consistent with the IPv6 development team’s efforts to emphasize that bit fields and structures are used only for allocating addresses and not for routing purposes. The addresses themselves, once created, are not interpreted by hardware on an internetwork based on this format. To routers, the only structure that matters is the division between the network ID and host ID, given by the prefix length that trails the IP address, and this division can occur at any bit boundary. These hardware devices just see 128 bits of an IP address and use it without any knowledge of hierarchical address divisions or levels.

取消 RFC 2374 中对全球路由前缀的固定结构，符合 IPv6 开发团队一贯的立场：强调位字段和结构仅用于地址分配，而不用于路由目的。地址一旦创建，互联网上的硬件就不会根据这种格式来解释它们。对于路由器来说，唯一重要的结构是由 IP 地址后面的前缀长度所给出的网络 ID 与主机 ID 之间的划分，而且这种划分可以发生在任何位边界上。这些硬件设备只看到 128 位的 IP 地址，并在不了解分层地址划分或层级的情况下使用它。

Incidentally, the key to obtaining the allocation benefits of the aggregatable unicast address format is the abundance of bits available to us under IPv6. The ability to have these hierarchical levels while still allowing 64 bits for the interface identifier is one of the main reasons why IPv6 designers went all the way from 32 bits to 128 bits for address size. By creating this structure, we maintain flexibility, while avoiding the potential chaos of trying to allocate many different network sizes within the 128 bits.

顺便说一下，获得可聚合单播地址格式分配优势的关键在于 IPv6 为我们提供了极其充裕的位数。能够在拥有这些层次化级别的同时，仍然保留 64 位给接口标识符，是 IPv6 设计者将地址长度从 32 位一口气扩展到 128 位的主要原因之一。通过创建这种结构，我们既保持了灵活性，又避免了在 128 位空间内尝试分配许多不同规模网络可能带来的混乱。

Note that anycast addresses are structured in the same way as unicast addresses, so they are allocated according to this same model. (Multicast addresses are not.)

请注意，任播地址的结构与单播地址相同，因此它们按照同一模型进行分配。（组播地址则不然。）

## IPv6 Interface Identifiers and Physical Address Mapping / IPv6 接口标识符与物理地址映射

In IPv4, IP addresses have no relationship to the addresses used for underlying data link layer network technologies. A host that connects to a TCP/IP network using an Ethernet network interface card (NIC) has an Ethernet MAC address and an IP address, but the two numbers are distinct and unrelated in any way. IP addresses are assigned manually by administrators without any regard for the underlying physical address.

在 IPv4 中，IP 地址与底层数据链路层网络技术所使用的地址没有任何关系。使用以太网网卡（NIC）连接到 TCP/IP 网络的主机同时拥有一个以太网 MAC 地址和一个 IP 地址，但这两个编号截然不同，且没有任何关联。IP 地址由管理员手动分配，完全不考虑底层的物理地址。

With the overhaul of addressing in IPv6, an opportunity presented itself to create a better way of mapping IP unicast addresses and physical network addresses. Implementing this superior mapping technique was one of the reasons why IPv6 addresses were made so large. With 128 total bits, even with a full 45 bits reserved for the network prefix and 16 bits for the site subnet, we are still left with 64 bits to use for the interface identifier (interface ID), which is analogous to the host ID under IPv4.

随着 IPv6 对寻址机制的全面重构，出现了一个创建更好方法来映射 IP 单播地址和物理网络地址的契机。实现这种更优越的映射技术，正是将 IPv6 地址设计得如此之大的原因之一。在总共 128 位中，即使为网络前缀保留完整的 45 位、为站点子网保留 16 位，我们仍然剩下 64 位用于接口标识符（interface ID），这类似于 IPv4 中的主机 ID。

Having so many bits at our disposal gives us great flexibility. Instead of using arbitrary, made-up identifiers for hosts, we can base the interface ID on the underlying data link layer hardware address, as long as that address is no greater than 64 bits in length. Since virtually all devices use layer 2 addresses of 64 bits or fewer, there is no problem in using those addresses for the interface ID in IP addresses. This provides an immediate benefit: It makes networks easier to administer, since we don’t need to record two arbitrary numbers for each host. The IP address can be derived from the MAC address and the network ID. It also means that we can tell the IP address from the MAC address and vice versa.

拥有如此多可供支配的位为我们带来了极大的灵活性。只要底层数据链路层硬件地址的长度不超过 64 位，我们就可以基于该地址来生成接口 ID，而不必为主机使用随意编造的标识符。由于几乎所有设备都使用 64 位或更短的第 2 层地址，因此在 IP 地址中使用这些地址作为接口 ID 没有任何问题。这带来了一个直接的好处：使网络更易于管理，因为我们无需为每台主机记录两个毫无关联的编号。IP 地址可以从 MAC 地址和网络 ID 推导出来。这也意味着我们可以通过 MAC 地址得知 IP 地址，反之亦然。

The actual mapping from data link layer addresses to IP interface IDs depends on the particular technology. It is essential that all devices on the same network use the same mapping technique, of course. By far, the most common type of layer 2 addresses in networking are IEEE 802 MAC addresses, which are used by Ethernet and other IEEE 802 Project networking technologies. These addresses have 48 bits, arranged into two blocks of 24. The upper 24 bits are arranged into a block called the organizationally unique identifier (OUI), with different values assigned to individual organizations. The lower 24 bits are then used for an identifier for each specific device.

从数据链路层地址到 IP 接口 ID 的实际映射取决于具体技术。当然，同一网络上的所有设备必须使用相同的映射技术。到目前为止，网络中最常见的第 2 层地址类型是 IEEE 802 MAC 地址，它被以太网和其他 IEEE 802 项目网络技术所使用。这些地址共有 48 位，分为两个 24 位的块。高 24 位构成一个称为组织唯一标识符（OUI）的块，为各个组织分配不同的值。低 24 位则用作每个特定设备的标识符。

The IEEE has also defined a format called the 64-bit extended unique identifier, which is abbreviated EUI-64. It is similar to the 48-bit MAC format, except that while the OUI remains at 24 bits, the device identifier becomes 40 bits instead of 24. This gives each manufacturer 65,536 times as many device addresses within its OUI.

IEEE 还定义了一种称为 64 位扩展唯一标识符的格式，缩写为 EUI-64。它与 48 位 MAC 格式类似，区别在于 OUI 仍保持为 24 位，而设备标识符从 24 位变为 40 位。这使得每个制造商在其 OUI 内拥有的设备地址数量增加了 65,536 倍。

A form of this format, called modified EUI-64, has been adopted for IPv6 interface IDs. To get the modified EUI-64 interface ID for a device, you simply take the EUI-64 address and change the seventh bit from the left (the universal/local, or U/L, bit) from a 0 to a 1.

该格式的一种变体——称为修改型 EUI-64（modified EUI-64）——已被 IPv6 接口 ID 所采用。要获取设备的修改型 EUI-64 接口 ID，只需取其 EUI-64 地址，并将从左数第 7 位（全局/本地位，即 U/L 位）从 0 改为 1。

Of course, most devices still use the older 48-bit MAC address format. These can be converted to EUI-64 and then modified to EUI-64 form for creating an IPv6 interface ID. The process is as follows:

当然，大多数设备仍在使用较旧的 48 位 MAC 地址格式。这些地址可以先转换为 EUI-64，再转换为修改型 EUI-64 形式，以创建 IPv6 接口 ID。具体步骤如下：

1. Take the 24-bit OUI portion, the leftmost 24 bits of the Ethernet address, and put them into the leftmost 24 bits of the interface ID. Take the 24-bit local portion (the rightmost 24 bits of the Ethernet address) and put it into the rightmost 24 bits of the interface ID.

1. 取出 24 位 OUI 部分（以太网地址最左边的 24 位），并将其放入接口 ID 最左边的 24 位。取出 24 位本地部分（以太网地址最右边的 24 位），并将其放入接口 ID 最右边的 24 位。

2. In the remaining 16 bits in the middle of the interface ID, put the value 11111111 11111110, FFFE in hexadecimal.

2. 在接口 ID 中间剩余的 16 位中，填入值 11111111 11111110（十六进制为 FFFE）。

3. The address is now in EUI-64 form. Change the universal/local bit (bit 7 from the left, shown in bold in Figure 25-5) from a 0 to a 1. This gives the modified EUI-64 interface ID.

3. 此时地址已为 EUI-64 格式。将全局/本地位（从左数第 7 位，如图 25-5 中粗体所示）从 0 改为 1，即可得到修改型 EUI-64 接口 ID。

> **[Key Concept / 核心概念]** The last 64 bits of IPv6 unicast addresses are used for interface IDs, which are created in a special format called modified EUI-64. A simple process can be used to determine the interface ID from the 48-bit MAC address of a device like an Ethernet network interface card. This can then be combined with a network prefix (routing prefix and subnet ID) to determine a corresponding IPv6 address for the device.
>
> IPv6 单播地址的最后 64 位用于接口 ID，它采用一种称为修改型 EUI-64 的特殊格式创建。通过一个简单的步骤，就可以从以太网网卡等设备的 48 位 MAC 地址确定其接口 ID。然后，将其与网络前缀（路由前缀和子网 ID）组合，即可确定该设备对应的 IPv6 地址。

Let’s take as an example the Ethernet address of 39-A7-94-07-CB-D0. Here are the steps for conversion (illustrated in Figure 25-5):

我们以以太网地址 39-A7-94-07-CB-D0 为例。以下是转换步骤（如图 25-5 所示）：

1. Take 39-A7-94, the first 24 bits of the identifier, and put it into the first (leftmost) 24 bits of the address. The local portion of 07-CB-D0 becomes the last 24 bits of the identifier.

1. 取出标识符的前 24 位 39-A7-94，并将其放入地址的前（最左）24 位。本地部分 07-CB-D0 成为标识符的后 24 位。

2. The middle 16 bits are given the value FF-FE.

2. 中间的 16 位赋值为 FF-FE。

3. Change the seventh bit from 0 to 1, which changes the first octet from 39 to 3B.

3. 将第 7 位从 0 改为 1，这会使第一个八位组从 39 变为 3B。

The identifier thus becomes 3B-A7-94-FF-FE-07-CB-D0, or in IPv6 colon hexadecimal notation, 3BA7:94FF:FE07:CBD0. The first 64 bits of the device’s address are supplied using the global unicast address format.

因此，该标识符变为 3B-A7-94-FF-FE-07-CB-D0，或者用 IPv6 冒号十六进制表示法写作 3BA7:94FF:FE07:CBD0。设备地址的前 64 位则使用全局单播地址格式提供。

The only drawback of this technique is that if the physical hardware changes, so does the IPv6 address.

这项技术唯一的缺点是：如果物理硬件发生更换，IPv6 地址也会随之改变。

## IPv6 Special Addresses: Reserved, Private, Unspecified, and Loopback / IPv6 特殊地址：保留地址、私有地址、未指定地址和环回地址

Just as certain IPv4 address ranges are designated for reserved, private, and other unusual addresses, a small part of the monstrous IPv6 address space has been set aside for special addresses. The purpose of these addresses and address blocks is to provide addresses for special requirements and private use in IPv6 networks. Since even relatively small pieces of IPv6 are still enormous, setting aside 0.1 percent of the address space for a particular use still generally yields more addresses than anyone will ever need.

正如某些 IPv4 地址范围被指定用于保留、私有和其他特殊用途一样，庞大的 IPv6 地址空间中也有一小部分被留作特殊地址。这些地址和地址块的目的是为 IPv6 网络中的特殊需求和私有使用提供地址。由于即使是 IPv6 中相对很小的一部分也依然巨大无比，因此将 0.1% 的地址空间留作特定用途，通常仍能提供比任何人所需都多得多的地址。

![Figure 25-5: Converting IEEE 802 MAC addresses to IPv6 modified EUI-64 identifiers / 图 25-5：将 IEEE 802 MAC 地址转换为 IPv6 修改型 EUI-64 标识符](images/fig_25_5.png)

### Special Address Types / 特殊地址类型

There are four basic types of special IPv6 addresses:

IPv6 特殊地址有四种基本类型：

Reserved Addresses A portion of the address space is set aside as reserved for various uses by the IETF, both present and future. Unlike IPv4, which has many small reserved blocks in various locations in the address space, the reserved block in IPv6 is at the “top” of the address space, beginning with 0000 0000 (or 00 for the first hexadecimal octet). This represents 1/256th of the total address space. Some of the special addresses you’ll see shortly come from this block. IPv4 address embedding is also done within this reserved address area.

**保留地址（Reserved Addresses）** 一部分地址空间被预留给 IETF 用于当前和未来的各种用途。与 IPv4 在地址空间各处分散着许多小型保留地址块不同，IPv6 的保留地址块位于地址空间的“顶部”，以 0000 0000（或第一个十六进制八位组为 00）开头。这占总地址空间的 1/256。稍后你会看到的一些特殊地址就来自这个地址块。IPv4 地址嵌入也在这个保留地址区域内进行。

> **[Note / 说明]** Reserved addresses are not the same as unassigned addresses. The latter term just refers to blocks whose use has not yet been determined.
>
> 保留地址与未分配地址不同。后者仅指尚未确定用途的地址块。

Private/Unregistered/Nonroutable Addresses A block of addresses is set aside for private addresses, just as in IPv4, except that like everything in IPv6 the private address block in IPv6 is much larger. These private addresses are local only to a particular link or site and, therefore, are never routed outside a particular company’s network. Private addresses are indicated by the address having “1111 1110 1” for the first nine bits. Thus, private addresses have a first octet value of FE in hexadecimal, with the next hexadecimal digit being from 8 to F. These addresses are further divided into two types based on their scope: site-local and link-local, as discussed shortly.

**私有/未注册/不可路由地址（Private/Unregistered/Nonroutable Addresses）** 与 IPv4 一样，有一块地址被留作私有地址，只不过就像 IPv6 中的所有事物一样，IPv6 的私有地址块要大得多。这些私有地址仅在特定链路或站点本地有效，因此绝不会被路由到特定公司网络之外。私有地址通过前 9 位为“1111 1110 1”来标识。因此，私有地址的第一个八位组十六进制值为 FE，下一个十六进制数字为 8 到 F。根据作用域的不同，这些地址进一步分为两种类型：站点本地地址（site-local）和链路本地地址（link-local），稍后将进行讨论。

Loopback Address Like IPv4, a provision has been made for a special loopback address for testing; datagrams sent to this address “loop back” to the sending device. However, in IPv6, there is just one address for this function, not a whole block (which was never needed in the first place). The loopback address is 0:0:0:0:0:0:0:1, which is normally expressed using zero compression as ::1.

**环回地址（Loopback Address）** 与 IPv4 一样，IPv6 也预留了一个用于测试的特殊环回地址；发送到该地址的数据报会“环回”到发送设备。然而，在 IPv6 中，这一功能只有一个地址，而不是一整个地址块（本来也从不需要一整个地址块）。环回地址是 0:0:0:0:0:0:0:1，通常使用零压缩表示为 ::1。

Unspecified Address In IPv4, an IP address of all zeros has a special meaning: It refers to the host itself and is used when a device doesn’t know its own address. In IPv6, this concept has been formalized, and the all-zeros address (0:0:0:0:0:0:0:0) is named the unspecified address. It is typically used in the source field of a datagram sent by a device seeking to have its IP address configured. Zero compression can be applied to this address; since it is all zeros, the address becomes just ::. (I consider this confusing, myself. I think something like 0::0 is a lot clearer and short enough.)

**未指定地址（Unspecified Address）** 在 IPv4 中，全零的 IP 地址具有特殊含义：它指代主机自身，在设备不知道自己地址时使用。在 IPv6 中，这一概念被正式化，全零地址（0:0:0:0:0:0:0:0）被命名为未指定地址。它通常用于设备在请求配置其 IP 地址时所发送数据报的源地址字段。可以对这个地址应用零压缩；由于全是零，该地址就变成了 ::。（我个人认为这容易令人困惑。我觉得像 0::0 这样的写法既清晰得多，也足够简短。）

> **[Key Concept / 核心概念]** In IPv6, a special loopback address, 0:0:0:0:0:0:0:1 (::1 in compressed form) is set aside for testing purposes. The unspecified address, 0:0:0:0:0:0:0:0 (:: in compressed form) is used to indicate an unknown address. A block of private or local addresses is defined. This block is the set of all addresses beginning with 1111 1110 1 as the first nine bits.
>
> 在 IPv6 中，专门预留了一个环回地址 0:0:0:0:0:0:0:1（压缩形式为 ::1）用于测试目的。未指定地址 0:0:0:0:0:0:0:0（压缩形式为 ::）用于表示未知地址。此外还定义了一块私有或本地地址，该地址块是所有前 9 位以 1111 1110 1 开头的地址的集合。

### IPv6 Private Addresses Type Scopes / IPv6 私有地址类型作用域

Now let’s take a closer look at private addresses. In IPv6, these are called local-use addresses, with the name conveying clearly what they are for. They are also sometimes called link-layer addresses. You’ll recall that IPv4 private addresses were commonly used when public addresses could not be obtained for all devices, sometimes in combination with technologies like Network Address Translation (NAT). In IPv6, trickery like NAT isn’t required. Instead, local-use addresses are intended for communication that is inherently designed to be sent to local devices only. For example, neighbor discovery functions using the IPv6 Neighbor Discovery (ND) protocol employ local-use addresses.

现在让我们更仔细地看看私有地址。在 IPv6 中，它们被称为本地使用地址（local-use addresses），这个名称清楚地传达了它们的用途。它们有时也被称为链路层地址。你应该记得，IPv4 私有地址通常在无法为所有设备获取公网地址时使用，有时还与网络地址转换（NAT）等技术结合使用。在 IPv6 中，不需要像 NAT 这样的技巧。相反，本地使用地址专门用于那些本质上只打算发送给本地设备的通信。例如，使用 IPv6 邻居发现（ND）协议的邻居发现功能就采用了本地使用地址。

The scope of local addresses is obviously a local network, not the global scope of public Internet addresses. Local addresses in IPv6 are further divided into two types, reflecting a division of local scope:

本地地址的作用域显然是本地网络，而不是公网互联网地址的全局作用域。IPv6 中的本地地址进一步分为两种类型，体现了本地作用域的划分：

Site-Local Addresses These addresses have the scope of an entire site or organization. They allow addressing within an organization without having to use a public prefix. Routers will forward datagrams using site-local addresses within the site, but not addresses outside it to the public Internet. Site-local addresses are differentiated from link-local addresses by having a tenth bit of 1 following the nine starting address bits that are common to all private IPv6 addresses. Thus, they begin with 1111 1110 11. In hexadecimal, site-local addresses begin with FE, and then C to F for the third digit. So, these addresses start with FEC, FED, FEE, or FEF.

**站点本地地址（Site-Local Addresses）** 这些地址的作用域是整个站点或组织。它们允许在组织内部进行寻址，而不必使用公网前缀。路由器会在站点内部转发使用站点本地地址的数据报，但不会将其转发到站点外部的公网互联网。站点本地地址与链路本地地址的区别在于，在所有私有 IPv6 地址共有的前 9 位起始地址位之后，第 10 位为 1。因此，它们以 1111 1110 11 开头。用十六进制表示，站点本地地址以 FE 开头，第三位十六进制数字为 C 到 F。所以，这些地址以 FEC、FED、FEE 或 FEF 开头。

Link-Local Addresses These addresses have a smaller scope than site-local addresses; they refer only to a particular physical link (physical network). Routers will not forward datagrams using link-local addresses at all—not even within the organization. These addresses are only for local communication on a particular physical network segment. They can be used for address configuration or for ND functions such as address resolution and ND. Link-local addresses are differentiated from site-local addresses by having a tenth bit of 0 following the nine initial address bits common to all private IPv6 addresses: 1111 1110 1. Thus, site-local addresses begin with FE, and then 8 to B for the third hexadecimal digit. So, these addresses start with FE8, FE9, FEA, or FEB.

**链路本地地址（Link-Local Addresses）** 这些地址的作用域比站点本地地址更小，仅指特定的物理链路（物理网络）。路由器完全不会转发使用链路本地地址的数据报——即使在组织内部也不会。这些地址仅用于特定物理网段上的本地通信。它们可用于地址配置或 ND 功能（如地址解析和邻居发现）。链路本地地址与站点本地地址的区别在于，在所有私有 IPv6 地址共有的前 9 位起始地址位之后，第 10 位为 0（即 1111 1110 10；注：原文漏印末位 0）。因此，链路本地地址以 FE 开头，第三位十六进制数字为 8 到 B（注：原文此处误作 site-local，实为 link-local）。所以，这些地址以 FE8、FE9、FEA 或 FEB 开头。

> **[Key Concept / 核心概念]** IPv6 site-local addresses allow data to be sent only to the devices within a site or organization. They begin with FEC, FED, FEE, or FEF in hexadecimal. IPv6 link-local addresses are used only on a particular local link (physical network), typically for special purposes such as address resolution or Neighbor Discovery (ND). They start with FE8, FE9, FEA, or FEB.
>
> IPv6 站点本地地址仅允许将数据发送到站点或组织内部的设备，它们在十六进制下以 FEC、FED、FEE 或 FEF 开头。IPv6 链路本地地址仅在特定的本地链路（物理网络）上使用，通常用于地址解析或邻居发现（ND）等特殊目的，它们以 FE8、FE9、FEA 或 FEB 开头。

Note that site-local IPv6 addresses are the equivalent of IPv4 private addresses, since they are routed throughout the organization. The concept of link-local scope is new to IPv6.

请注意，站点本地 IPv6 地址相当于 IPv4 私有地址，因为它们可以在整个组织内路由。而链路本地作用域的概念是 IPv6 新引入的。

## IPv6/IPv4 Address Embedding / IPv6/IPv4 地址嵌入

Due to the importance of IP and the significance of the changes made in IPv6, deployment of the newer version of the protocol will not occur all at once. A transition from IPv4 to IPv6 will be required. This transition requires careful planning. It is anticipated that the migration from IPv4 to IPv6 will take many years, as I mentioned earlier.

由于 IP 协议的重要性以及 IPv6 所做改变的重大意义，新版本协议的部署不会一蹴而就。从 IPv4 到 IPv6 需要一个过渡过程，这一过渡需要周密的规划。正如我之前提到的，预计从 IPv4 向 IPv6 的迁移将耗费很多年。

IPv6 is backward-compatible with IPv4 provided that you use special techniques. For example, to enable communication between islands of IPv6 devices connected by IPv4 networks, you may need to employ tunneling. To support IPv4/IPv6 compatibility, a scheme was developed to allow IPv4 addresses to be embedded within the IPv6 address structure. This method takes regular IPv4 addresses and puts them in a special IPv6 format, so that they are recognized as being IPv4 addresses by certain IPv6 devices.

只要使用特殊技术，IPv6 就可以向后兼容 IPv4。例如，为了使通过 IPv4 网络互连的 IPv6 设备“孤岛”之间能够通信，你可能需要采用隧道技术。为了支持 IPv4/IPv6 兼容性，人们制定了一种方案，允许将 IPv4 地址嵌入到 IPv6 地址结构中。该方法将常规 IPv4 地址放入一种特殊的 IPv6 格式中，以便某些 IPv6 设备能够将其识别为 IPv4 地址。

Since the IPv6 address space is so much bigger than the one in IPv4, embedding the latter within the former is easy—it’s like tucking a compact sedan into the hold of a cargo ship! The embedding address space is part of the reserved address block whose addresses begin with eight 0 bits, but it’s only a relatively small part.

由于 IPv6 地址空间比 IPv4 大得多，将后者嵌入到前者中非常容易——这就像把一辆小型轿车塞进货船的货舱里一样！用于嵌入的地址空间是前 8 位为 0 的保留地址块的一部分，而且只占其中相对较小的一小块。

Two different embedding formats are used to indicate the capabilities of the device that’s using the embedded address:

两种不同的嵌入格式用于表示使用嵌入地址的设备所具备的能力：

IPv4-Compatible IPv6 Addresses These are special addresses assigned to IPv6-capable devices, such as dual-stack devices that use both IPv4 and IPv6. They have all zeros for the middle 16 bits; thus, they start off with a string of 96 zeros, followed by the IPv4 address. An example of such an address would be 0:0:0:0:0:0:101.45.75.219 in mixed notation, or more succinctly, ::101.45.75.219. Figure 25-6 illustrates IPv4-compatible IPv6 representation.

**兼容 IPv4 的 IPv6 地址（IPv4-Compatible IPv6 Addresses）** 这些是分配给支持 IPv6 的设备（如同时使用 IPv4 和 IPv6 的双栈设备）的特殊地址。它们中间的 16 位全为零；因此，它们以一串 96 个零开头，后面跟着 IPv4 地址。此类地址的一个示例是混合表示法中的 0:0:0:0:0:0:101.45.75.219，或者更简洁地写作 ::101.45.75.219。图 25-6 展示了兼容 IPv4 的 IPv6 地址表示法。

IPv4-Mapped IPv6 Addresses These are regular IPv4 addresses that have been mapped into the IPv6 address space. They are used for devices that are IPv4-capable only. They have a set of 16 ones after the initial string of 80 zeros and then the IPv4 address. So if an IPv4 device has the address 222.1.41.90, such as the one shown in Figure 25-7, it would be represented as 0:0:0:0:0:FFFF:222.1.41.90, or ::FFFF:222.1.41.90.

**映射 IPv4 的 IPv6 地址（IPv4-Mapped IPv6 Addresses）** 这些是被映射到 IPv6 地址空间中的常规 IPv4 地址，用于仅支持 IPv4 的设备。它们在开头一串 80 个零之后跟着一组 16 个 1，然后才是 IPv4 地址。因此，如果一台 IPv4 设备的地址是 222.1.41.90（如图 25-7 所示），它就会被表示为 0:0:0:0:0:FFFF:222.1.41.90，或 ::FFFF:222.1.41.90。

![Figure 25-6: IPv4-compatible embedded IPv6 address representation / 图 25-6：兼容 IPv4 的嵌入式 IPv6 地址表示法](images/fig_25_6.png)

The difference between these two is subtle but important. Both have zeros for the first 80 bits of the address and put the embedded IPv4 address into the last 32 bits of the IPv6 address format. They differ in the value of the 16 remaining bits in between (bits 81 to 96, counting from the left). IPv4-compatible IPv6 addresses are used only for devices that are actually IPv6-aware; the IPv4-compatible address is in addition to its conventional IPv6 address. In contrast, if the FFFF is seen for the 16 bits after the initial 80, this designates a conventional IPv4 devices whose IPv4 address has been mapped into the IPv6 format. It is not an IPv6-capable device.

这两者之间的区别细微但很重要。两者地址的前 80 位均为零，并且都将嵌入的 IPv4 地址放在 IPv6 地址格式的最后 32 位中。它们的区别在于中间剩余 16 位（从左数第 81 至 96 位）的值。兼容 IPv4 的 IPv6 地址仅用于真正支持 IPv6 的设备，它是设备除了常规 IPv6 地址之外额外拥有的地址。相比之下，如果在前 80 位之后的 16 位中看到 FFFF，则表示这是一台传统的 IPv4 设备，其 IPv4 地址被映射到了 IPv6 格式中，它本身并不具备 IPv6 能力。

![Figure 25-7: IPv4-mapped embedded IPv6 address representation / 图 25-7：映射 IPv4 的嵌入式 IPv6 地址表示法](images/fig_25_7.png)

> **[Key Concept / 核心概念]** IPv4 address embedding is used to create a relationship between an IPv4 address and an IPv6 address to help you transition from IPv4 to IPv6. One type, the IPv4-compatible IPv6 address, is used for devices that are compatible with both IPv4 and IPv6; it begins with 96 zero bits. The other, the IPv4-mapped address, is used for mapping IPv4 devices that are not compatible with IPv6 into the IPv6 address space; it begins with 80 zeros followed by 16 ones.
>
> IPv4 地址嵌入用于在 IPv4 地址与 IPv6 地址之间建立关联，以帮助从 IPv4 向 IPv6 过渡。其中一种类型是兼容 IPv4 的 IPv6 地址，用于同时兼容 IPv4 和 IPv6 的设备，它以 96 个零位开头。另一种是映射 IPv4 的地址，用于将不兼容 IPv6 的 IPv4 设备映射到 IPv6 地址空间中，它以 80 个零位后跟 16 个 1 位开头。

## IPv6 Multicast and Anycast Addressing / IPv6 组播与任播寻址

One of the most significant modifications in the general addressing model in IPv6 was a change to the basic types of addresses and how they were used. Unicast addresses are still the choice for the vast majority of communications as in IPv4, but the “bulk” addressing methods are different in IPv6. Broadcast as a specific addressing type has been eliminated. Instead, support for multicast addressing has been expanded and made a required part of the protocol, and a new type of addressing called anycast has been implemented.

IPv6 通用寻址模型中最重大的修改之一，是对基本地址类型及其使用方式的改变。与 IPv4 一样，绝大多数通信仍然选择单播地址，但 IPv6 中的“批量”寻址方式有所不同。作为一种特定寻址类型的广播已经被取消。取而代之的是，组播寻址的支持得到了扩展并成为协议的必选部分，同时还实现了一种称为任播（anycast）的新型寻址方式。

### IPv6 Multicast Addresses / IPv6 组播地址

Let’s start by looking at multicast under IPv6. Multicasting is used to allow a single device to send a datagram to a group of recipients. IPv4 supported multicast addressing using the Class D address block in the classful addressing scheme (see Chapter 17). Under IPv6, multicast addresses are allocated from the multicast block. This is 1/256th of the address space, and it consists of all addresses that begin with 1111 1111. Thus, any address starting with FF in colon hexadecimal notation is an IPv6 multicast address.

我们先来看看 IPv6 中的组播。组播用于允许单个设备向一组接收者发送数据报。IPv4 在分类寻址方案中使用 D 类地址块来支持组播寻址（参见第 17 章）。在 IPv6 中，组播地址从组播地址块中分配。这占整个地址空间的 1/256，由所有以 1111 1111 开头的地址组成。因此，在冒号十六进制表示法中，任何以 FF 开头的地址都是 IPv6 组播地址。

The remaining 120 bits of address space are enough to allow the definition of, well, a gazillion or three multicast addresses. (OK, it’s officially about 1.3 trillion trillion trillion addresses.) The allocation of unicast addresses was organized by using a special format to divide these many bits, and the same thing was done for multicast addresses. The format for multicast addresses is explained in Table 25-6 and illustrated in Figure 25-8.

剩余的 120 位地址空间足以定义——嗯，海量甚至几倍于海量的组播地址。（好吧，正式算下来大约是 1.3 × 10³⁶ 个地址，即 1.3 万亿万亿万亿个地址。）单播地址的分配是通过使用一种特殊格式来划分这许多位的，组播地址也是如此。组播地址的格式在表 25-6 中说明，并在图 25-8 中展示。

![Figure 25-8: IPv6 multicast address format / 图 25-8：IPv6 组播地址格式](images/fig_25_8.png)

![Table 25-6](images/table_25_6.png)

### Multicast Scopes / 组播作用域

The notion of explicitly scoping multicast addresses is important. Globally scoped multicast addresses must be unique across the entire Internet, but locally scoped addresses are unique only within the organization. This provides tremendous flexibility, as every type of multicast address actually comes in several versions: one that multicasts only within a node, one that multicasts on the local link (local network), one that multicasts on the local site, and so on. The scope also allows routers to immediately determine how broadly they should propagate multicast datagrams in order to improve efficiency and eliminate problems with traffic being sent outside the area for which it is intended. Figure 25-9 illustrates the notion of multicast scope graphically.

明确划分组播地址作用域的概念非常重要。全局作用域的组播地址在整个互联网中必须唯一，而本地作用域的地址只需在组织内部唯一即可。这提供了极大的灵活性，因为每种类型的组播地址实际上都有多个版本：仅在节点内组播的版本、在本地链路（本地网络）上组播的版本、在本地站点内组播的版本，等等。作用域还允许路由器立即确定应将组播数据报传播到多大的范围，从而提高效率并避免流量被发送到目标区域之外。图 25-9 以图形方式展示了组播作用域的概念。

> **[Key Concept / 核心概念]** Multicast addresses are used to send data to a number of devices on an internetwork simultaneously. In IPv6, each multicast address can be specified for a variety of different scopes, thereby allowing a transmission to be targeted to either a wide or a narrow audience of recipient devices.
>
> 组播地址用于同时向互联网络上的多个设备发送数据。在 IPv6 中，每个组播地址都可以指定多种不同的作用域，从而允许将传输目标限定在范围较广或较窄的一组接收设备上。

![Figure 25-9: IPv6 multicast scope / 图 25-9：IPv6 组播作用域](images/fig_25_9.png)

*This diagram shows how the notion of scope allows IPv6 multicasts to be limited to specific spheres of influence. The tightest scope is node-local scope, with a scope ID value of 1. As the scope ID value increases, the scope expands to cover the local network, site, organization, and finally, entire Internet.*

*此图展示了作用域的概念如何使 IPv6 组播被限制在特定的影响范围内。最窄的作用域是节点本地作用域，其作用域 ID 值为 1。随着作用域 ID 值的增大，范围逐步扩展至本地网络、站点、组织，最终覆盖整个互联网。*

### Well-Known Multicast Addresses / 知名组播地址

The Transient flag allows for the explicit determination of which multicast addresses are available for normal use compared to which ones are set aside as well known. Several well-known multicast addresses are defined by setting aside certain group IDs that are used for a number of different scope ID values. Table 25-7 shows these values; the x in the multicast address pattern is the hexadecimal digit corresponding to the four-bit scope ID field.

瞬态标志（Transient flag）允许明确区分哪些组播地址可供常规使用，哪些被留作知名地址。通过为若干不同的作用域 ID 值预留特定的组 ID，定义了多个知名组播地址。表 25-7 显示了这些值；组播地址模式中的 x 是与 4 位作用域 ID 字段相对应的十六进制数字。

The all-nodes and all-routers multicast addresses enable the equivalent function of what broadcast used to perform in IPv4. Again, the concept of scope is important in a multicast of this type, because we don’t want to try to send a message to all nodes on the global Internet, for example. So when the all-routers address is used with a scope value of 2, it means “all routers on the local link.” If it is used with a value of 5, it means “all routers in this site.”

全节点（all-nodes）和全路由器（all-routers）组播地址实现了与过去 IPv4 中广播相同的功能。同样，在这种类型的组播中，作用域的概念也很重要，因为我们不想尝试向例如全球互联网上的所有节点发送消息。因此，当全路由器地址与作用域值 2 一起使用时，它表示“本地链路上的所有路由器”；如果与值 5 一起使用，则表示“本站点内的所有路由器”。

### Solicited-Node Multicast Addresses / 被请求节点组播地址

In addition to the regular multicast addresses, each unicast address has a special multicast address called its solicited-node address. This address is created through a special mapping from the device’s unicast address. Solicited-node addresses are used by the IPv6 ND protocol (see Chapter 36) to provide more efficient address resolution than the Address Resolution Protocol (ARP; see Chapter 13) technique used in IPv4.

除了常规组播地址外，每个单播地址还有一个称为被请求节点地址（solicited-node address）的特殊组播地址。该地址通过从设备的单播地址进行特殊映射而创建。被请求节点地址由 IPv6 ND 协议（参见第 36 章）使用，以提供比 IPv4 中使用的地址解析协议（ARP；参见第 13 章）更高效的地址解析。

![Table 25-7](images/table_25_7.png)

All solicited-node addresses have their T flag set to zero and a scope ID of 2, so they start with FF02. The 112-bit group ID is broken down as follows (see Figure 25-10):

所有被请求节点地址的 T 标志都设为 0，作用域 ID 为 2，因此它们都以 FF02 开头。其 112 位组 ID 的划分如下（参见图 25-10）：

- Eighty bits consisting of 79 zeros followed by a single one. This means that the next five hexadecimal values are 0000:0000:0000:0000:0001 in colon hexadecimal notation, or more succinctly, 0:0:0:0:1.

- 80 位，由 79 个 0 后跟一个 1 组成。这意味着接下来的五个十六进制值在冒号十六进制表示法中为 0000:0000:0000:0000:0001，或者更简洁地写作 0:0:0:0:1。

- Eight ones: FF.

- 8 个 1：FF。

- Twenty-four bits taken from the bottom 24 bits of its unicast address.

- 取自其单播地址低 24 位的 24 位。

So, these addresses start with FF02:0:0:0:0:1:FF, followed by the bottom 24 bits of the unicast address. Thus, the node with IP address 805B:2D9D:DC28:0:0:FC57:D4C8:1FFF would have a solicited-node address of FF02:0:0:0:0:1:FFC8:1FFF (or FF02::1:FFC8:1FFF).

因此，这些地址以 FF02:0:0:0:0:1:FF 开头，后面跟着单播地址的低 24 位。这样，IP 地址为 805B:2D9D:DC28:0:0:FC57:D4C8:1FFF 的节点，其被请求节点地址就是 FF02:0:0:0:0:1:FFC8:1FFF（或 FF02::1:FFC8:1FFF）。

![Figure 25-10: IPv6 solicited-node address calculation / 图 25-10：IPv6 被请求节点地址计算](images/fig_25_10.png)

*The solicited-node multicast address is calculated from a unicast address by taking the last 24 bits of the address and prepending them with the IPv6 partial address FF02:0:0:0:0:1:FF. This shows the example address from Figure 25-2 converted to its solicited-node address, FF02::1:FFC8:1FFF.*

*被请求节点组播地址的计算方法是：取单播地址的最后 24 位，并在其前面加上 IPv6 部分地址 FF02:0:0:0:0:1:FF。本图展示了将图 25-2 中的示例地址转换为其被请求节点地址 FF02::1:FFC8:1FFF 的过程。*

> **[Key Concept / 核心概念]** Each unicast address has an equivalent solicited-node multicast address that is created from the unicast address and used when other devices need to reach it on the local network.
>
> 每个单播地址都有一个对应的被请求节点组播地址，它由该单播地址生成，并在其他设备需要在本地网络上联系该节点时使用。

### IPv6 Anycast Addresses / IPv6 任播地址

Anycast addresses are a unique type of address that is new to IP in IPv6. The IPv6 implementation is based on the material in RFC 1546, “Host Anycasting Service.” Anycast addresses can be considered a conceptual cross between unicast and multicast addressing. Where unicast says, “Send this to one address,” and multicast says, “Send this to every member of this group,” anycast says, “Send this to any one member of this group.” Naturally, in choosing which member to send to, we would, for efficiency, normally send to the closest one—that is, the closest in routing terms. So, we can normally also consider anycast to mean, “Send this to the closest member of this group.”

任播地址是 IPv6 在 IP 协议中新引入的一种独特地址类型。IPv6 的实现基于 RFC 1546《主机任播服务》（Host Anycasting Service）。任播地址在概念上可以被视为单播和组播寻址的结合体。单播表示“将此发送到一个地址”，组播表示“将此发送到该组的每个成员”，而任播则表示“将此发送到该组中的任意一个成员”。当然，在选择发送给哪个成员时，为了提高效率，我们通常会发送给最近的那个——即路由意义上的最近成员。因此，我们通常也可以将任播理解为“将此发送到该组中最近的成员”。

The idea behind anycast is to enable functionality that was previously difficult to implement in TCP/IP. Anycast was specifically intended to provide flexibility in situations where we need a service that is provided by a number of different servers or routers but don’t really care which one provides it. In routing, anycast allows datagrams to be sent to whichever router in a group of equivalent routers is closest, and to allow load sharing among routers and dynamic flexibility if certain routers go out of service. Datagrams sent to the anycast address will automatically be delivered to the device that is easiest to reach.

任播背后的理念是实现以前在 TCP/IP 中难以实现的功能。任播专门用于在以下场景提供灵活性：我们需要某种由多个不同服务器或路由器提供的服务，但并不真正关心由哪一个来提供。在路由中，任播允许将数据报发送到一组等价路由器中最近的那一台，并支持在路由器之间分担负载，以及在某些路由器停止服务时提供动态灵活性。发送到任播地址的数据报会自动投递给最容易到达的设备。

Perhaps surprisingly, there is no special anycast-addressing scheme. Anycast addresses are the same as unicast addresses. An anycast address is created automatically when a unicast address is assigned to more than one interface.

也许令人惊讶的是，并不存在特殊的任播寻址方案。任播地址与单播地址完全相同。当一个单播地址被分配给多个接口时，就会自动创建一个任播地址。

> **[Key Concept / 核心概念]** Anycast addresses are new in IPv6 and can be used to set up a group of devices, any one of which can respond to a request sent to a single IP address.
>
> 任播地址是 IPv6 中的新特性，可用于组建一组设备，其中任意一台设备都可以响应发送到单一 IP 地址的请求。

Like multicast, anycast creates more work for routers, because it is more complicated than unicast addressing. In particular, the further apart the devices that share the anycast address are, the more complexity. Anycasting across the global Internet would be potentially difficult to implement, and IPv6 anycasting was designed for devices that are proximate to each other, generally within the same network. Also, at present, due to the Internet community’s relative inexperience with anycast, only routers, not individual hosts, use anycast addresses.

与组播一样，任播也会增加路由器的工作量，因为它比单播寻址更复杂。特别是，共享任播地址的设备相距越远，复杂度就越高。在全球互联网上实现任播可能会非常困难，因此 IPv6 任播是为彼此邻近的设备设计的，通常位于同一网络内。此外，目前由于互联网社区对任播的经验相对不足，只有路由器（而非单个主机）使用任播地址。

## IPv6 Autoconfiguration and Renumbering / IPv6 自动配置与重新编号

One of the most interesting and potentially valuable addressing features implemented in IPv6 is a facility that allows devices on an IPv6 network to actually configure themselves independently. In IPv4, hosts were originally configured manually. Later, host configuration protocols like the Dynamic Host Configuration Protocol (DHCP; see Chapter 61) enabled servers to allocate IP addresses to hosts that joined the network. IPv6 takes this a step further by defining a method for some devices to automatically configure their IP address and other parameters without the need for a server. It also defines a method whereby the IP addresses on a network can be renumbered (changed en masse). These are the sorts of features that make TCP/IP network administrators drool.

IPv6 中实现的最有趣且最具潜在价值的寻址特性之一，是允许 IPv6 网络上的设备独立完成自我配置的机制。在 IPv4 中，主机最初是手动配置的。后来，动态主机配置协议（DHCP；参见第 61 章）等主机配置协议使服务器能够为加入网络的主机分配 IP 地址。IPv6 更进一步，定义了一种无需服务器即可让某些设备自动配置其 IP 地址及其他参数的方法。它还定义了一种可以对网络上的 IP 地址进行重新编号（批量更改）的方法。这些正是让 TCP/IP 网络管理员垂涎欲滴的特性。

The IPv6 autoconfiguration and renumbering feature is defined in RFC 2462, “IPv6 Stateless Address Autoconfiguration.” The word stateless contrasts this method to the server-based method using something like DHCPv6, which is called stateful. (This word, like classful, makes me cringe.) This method is called stateless because it begins with no information (or state) at all for the host to work with. It has no need for a DHCP server.

IPv6 的自动配置和重新编号特性在 RFC 2462《IPv6 无状态地址自动配置》（IPv6 Stateless Address Autoconfiguration）中定义。“无状态”（stateless）一词将该方式与使用 DHCPv6 等工具的基于服务器的方式——即所谓“有状态”（stateful）——区分开来。（这个词和 classful 一样，听着让我直起鸡皮疙瘩。）这种方法之所以称为无状态，是因为在开始时主机没有任何可用信息（或状态），它不需要 DHCP 服务器。

### IPv6 Stateless Autoconfiguration / IPv6 无状态自动配置

Stateless autoconfiguration exploits several other new features in IPv6, including link-local addresses, multicasting, the ND protocol, and the ability to generate the interface ID of an address from the underlying data link layer address. The general idea is to have a device generate a temporary address until it can determine the characteristics of the network it is on, and then create a permanent address it can use based on that information. In the case of multihomed devices, autoconfiguration is performed for each interface separately.

无状态自动配置利用了 IPv6 中的其他多项新特性，包括链路本地地址、组播、ND 协议，以及从底层数据链路层地址生成地址接口 ID 的能力。其总体思路是让设备先生成一个临时地址，直到它能够确定所在网络的特征，然后根据该信息创建一个可供使用的永久地址。对于多宿主设备，每个接口都会分别执行自动配置。

The following is a summary of the steps a device takes when using stateless autoconfiguration:

以下是设备在使用无状态自动配置时所采取步骤的摘要：

1. Link-Local Address Generation The device generates a link-local address. You’ll recall that this is one of the two types of local-use IPv6 addresses. Link-local addresses have 1111 1110 10 for the first 10 bits. The generated address uses those 10 bits, followed by 54 zeros and then the 64-bit interface ID. Typically, this will be derived from the data link layer (MAC) address as explained in the “IPv6 Interface Identifiers and Physical Address Mapping” section earlier in this chapter, or it may be a “token” generated in some other manner.

1. **生成链路本地地址（Link-Local Address Generation）** 设备生成一个链路本地地址。你应该记得，这是两种本地使用 IPv6 地址类型之一。链路本地地址的前 10 位为 1111 1110 10。生成的地址使用这 10 位，后面跟着 54 个零，然后是 64 位接口 ID。通常，该接口 ID 会按照本章前面“IPv6 接口标识符与物理地址映射”一节中的说明从数据链路层（MAC）地址推导得出，也可以是通过其他方式生成的“令牌”（token）。

2. Link-Local Address Uniqueness Test The node tests to ensure that the address it generated isn’t already in use on the local network. (This is very unlikely to be an issue if the link-local address came from a MAC address; it is more likely that the address is already in use if it was based on a generated token.) It sends a Neighbor Solicitation message using the ND protocol. In response, it listens for a Neighbor Advertisement, which indicates that another device is already using its link-local address. If so, either a new address must be generated or autoconfiguration fails, and another method must be employed.

2. **链路本地地址唯一性测试（Link-Local Address Uniqueness Test）** 节点进行测试，以确保其生成的地址在本地网络上尚未被使用。（如果链路本地地址来自 MAC 地址，通常不太可能出现冲突；如果它基于生成的令牌，则地址已被使用的可能性更大。）它使用 ND 协议发送一条邻居请求（Neighbor Solicitation）消息，并监听邻居通告（Neighbor Advertisement）作为响应；如果收到邻居通告，则表明已有另一台设备正在使用该链路本地地址。此时，必须生成新地址，或者自动配置失败并改用其他方法。

3. Link-Local Address Assignment Assuming the uniqueness test passes, the device assigns the link-local address to its IP interface. This address can be used for communication on the local network, but not on the wider Internet (since link-local addresses are not routed).

3. **分配链路本地地址（Link-Local Address Assignment）** 假设唯一性测试通过，设备会将该链路本地地址分配给其 IP 接口。此地址可用于本地网络上的通信，但不能用于更广泛的互联网（因为链路本地地址不会被路由）。

4. Router Contact The node next attempts to contact a local router for more information on continuing the configuration. This is done either by listening for Router Advertisement messages sent periodically by routers or by sending a specific Router Solicitation message to ask a router for information on what to do next. This process is described in the section on the IPv6 ND protocol, in Chapter 36.

4. **联系路由器（Router Contact）** 节点接下来会尝试联系本地路由器，以获取有关继续配置的更多信息。这可以通过监听路由器定期发送的路由器通告（Router Advertisement）消息来实现，也可以通过发送特定的路由器请求（Router Solicitation）消息来询问路由器下一步该怎么做。这一过程将在第 36 章的 IPv6 ND 协议一节中详细说明。

5. Router Direction The router provides direction to the node about how to proceed with the autoconfiguration. It may tell the node that on this network stateful autoconfiguration is in use, and it may give it the address of a DHCP server to use. Alternatively, it will tell the host how to determine its global Internet address.

5. **路由器指示（Router Direction）** 路由器会向节点提供如何继续进行自动配置的指示。它可能会告诉节点该网络使用的是有状态自动配置，并向其提供要使用的 DHCP 服务器地址；或者，它会告诉主机如何确定其全局互联网地址。

6. Global Address Configuration Assuming that stateless autoconfiguration is in use on the network, the host will configure itself with its globally unique Internet address. This address is generally formed from a network prefix provided to the host by the router. The prefix is combined with the device’s identifier, as generated in step 1.

6. **全局地址配置（Global Address Configuration）** 假设网络上使用的是无状态自动配置，主机将为其自身配置全局唯一的互联网地址。该地址通常由路由器提供给主机的网络前缀，与第 1 步中生成的设备标识符组合而成。

Clearly, this method has numerous advantages over both manual and server-based configuration. It is particularly helpful in supporting the mobility of IP devices, because they can move to new networks and get a valid address without any knowledge of local servers or network prefixes. At the same time, it still allows for the management of IP addresses using the (IPv6-compatible) version of DHCP, if that is desired. Routers on the local network will typically tell hosts which type of autoconfiguration is supported using special flags in Internet Control Message Protocol version 6 (ICMPv6) Router Advertisement messages (see Chapter 35).

显然，与手动配置和基于服务器的配置相比，这种方法具有众多优势。它在支持 IP 设备的移动性方面尤为有用，因为设备可以移动到新网络并获取有效地址，而无需了解本地服务器或网络前缀的任何信息。同时，如果需要，它仍然允许使用（兼容 IPv6 的）DHCP 版本来管理 IP 地址。本地网络上的路由器通常会使用第 6 版互联网控制消息协议（ICMPv6）路由器通告消息中的特殊标志来告知主机支持哪种类型的自动配置（参见第 35 章）。

> **[Key Concept / 核心概念]** IPv6 includes an interesting feature called stateless address autoconfiguration, which allows a host to actually determine its own IPv6 address from its layer 2 address by following a special procedure.
>
> IPv6 包含一个名为无状态地址自动配置的有趣特性，它允许主机按照特定步骤直接从其第 2 层地址确定自己的 IPv6 地址。

### IPv6 Device Renumbering / IPv6 设备重新编号

The renumbering of devices is a method related to autoconfiguration. Like host configuration, it can be implemented using protocols like DHCP through the use of IP address leases that expire after a period of time. Under IPv6, networks can be renumbered by having routers specify an expiration interval for network prefixes when autoconfiguration is done. Later, they can send a new prefix to tell devices to regenerate their IP addresses. Devices can actually maintain the old deprecated address for a while, and then move over to the new address.

设备重新编号是一种与自动配置相关的方法。与主机配置一样，它可以通过 DHCP 等协议使用会在一段时间后过期的 IP 地址租约来实现。在 IPv6 中，路由器可以在执行自动配置时为网络前缀指定一个过期间隔，从而实现对网络的重新编号。之后，路由器可以发送一个新的前缀来通知设备重新生成其 IP 地址。设备实际上可以在一段时间内保留旧的已弃用（deprecated）地址，然后再切换到新地址。

RFC 2894 defined a similar technique for renumbering router addresses. It uses special ICMPv6 messages and is described in Chapter 35.

RFC 2894 定义了一种用于重新编号路由器地址的类似技术。它使用特殊的 ICMPv6 消息，相关内容将在第 35 章中介绍。

# Chapter 26: IPv6 Datagram Encapsulation and Formatting / 第 26 章：IPv6 数据报封装与格式

Delivery of data over Internet Protocol version 6 (IPv6) internetworks is accomplished by encapsulating higher-layer data into IPv6 datagrams. These serve the same general purpose for IPv6 as IPv4 datagrams do in the older version of the protocol. However, they have been redesigned as part of the overall changes represented by IPv6. IPv6 datagrams have a flexible structure, and their format better matches the needs of current IP networks.

数据在 Internet Protocol version 6 (IPv6) 互联网上的传输是通过将高层数据封装进 IPv6 数据报来实现的。在 IPv6 中，这些数据报所起的作用与旧版协议中的 IPv4 数据报大体相同。不过，作为 IPv6 整体变革的一部分，它们经过了重新设计。IPv6 数据报具有灵活的结构，其格式更契合现代 IP 网络的需求。

In this chapter, I take a look at the format used for IPv6 datagrams. I begin with an overview of the general structure of IPv6 datagrams, describe the major changes, and show how main and extension headers are arranged in the datagram. I then describe the format of the main header, and define and describe the various extension header types. I conclude with a brief explanation of IPv6 options and how they are implemented.

在本章中，我将探讨 IPv6 数据报所采用的格式。首先概述 IPv6 数据报的总体结构，介绍主要变更，并说明主首部与扩展首部在数据报中的排列方式。随后介绍主首部的格式，并定义和说明各类扩展首部。最后简要解释 IPv6 选项及其实现方式。

> **[Background Information / 背景信息]** This chapter assumes basic understanding of IPv6 addressing concepts (see the previous chapter) and general familiarity with the IPv4 datagram format (described in Chapter 21).
>
> 本章假定读者已基本理解 IPv6 编址概念（见前一章），并大致熟悉 IPv4 数据报格式（见第 21 章）。

## IPv6 Datagram Overview and General Structure / IPv6 数据报概述与总体结构

The method by which IPv6 encapsulates data received from higher-layer protocols for transmission across the internetwork is basically the same as the one used by IPv4. The data received from the transport or higher layers is made the payload of an IPv6 datagram, which has one or more headers that control the delivery of the message. These headers provide information to routers in order to enable them to move the datagram across the network. They also provide information to hosts so they can tell which datagrams they are intended to receive.

IPv6 将来自高层协议的数据进行封装以在互联网上传输的方法，与 IPv4 基本相同。从传输层或更高层接收的数据成为 IPv6 数据报的有效载荷，数据报带有一个或多个用于控制报文传输的首部。这些首部为路由器提供信息，使其能够将数据报在网络中转发；同时也为主机提供信息，使其能够判断哪些数据报是发送给自己的。

While the basic use of datagrams hasn’t changed since IPv4, many modifications were made to their structure and format when IPv6 was created. This was done partly out of necessity: IPv6 addresses are different from IPv4 addresses, and IP addresses go in the datagram header. The increase in the size of IP addresses from 32 bits to 128 bits adds a whopping extra 192 bits, or 24 bytes, of information to the header. This led to an effort to remove fields that weren’t strictly necessary in order to compensate for the necessary increase in size. However, changes were also made to IPv6 datagrams to add features to them and to make them better suit the needs of modern internetworking.

尽管自 IPv4 以来数据报的基本用途没有改变，但在制定 IPv6 时，其结构和格式做出了许多修改。这部分是出于必要：IPv6 地址与 IPv4 地址不同，而 IP 地址需要放在数据报首部中。IP 地址长度从 32 位增加到 128 位，使首部额外增加了整整 192 位（即 24 字节）的信息。为了弥补这一必要的长度增加，设计者设法移除了并非严格必需的字段。不过，对 IPv6 数据报的修改也是为了增加新特性，使其更能适应现代互联网的需求。

The following is a list of the most significant overall changes to datagrams in IPv6:

以下是 IPv6 数据报最主要的几项总体变更：

- **Multiple-Header Structure** Rather than a single header that contains all fields for the datagram (possibly including options), the IPv6 datagram supports a main header and then extension headers for additional information when needed.

  **多首部结构** IPv6 数据报不再使用单个包含数据报全部字段（可能还包括选项）的首部，而是支持一个主首部，并在需要附加信息时使用扩展首部。

- **Streamlined Header Format** Several fields have been removed from the main header to reduce its size and increase efficiency. Only the fields that are truly required for pretty much all datagrams remain in the main header; others are put into extension headers and used as needed. Some were removed because they were no longer needed, such as the Internet Header Length field. The IPv6 header is of fixed length. I’ll examine this more thoroughly in a moment.

  **精简的首部格式** 主首部中移除了多个字段，以减小首部大小并提高效率。只有几乎所有数据报都真正必需的字段才保留在主首部中；其他字段则放入扩展首部，按需使用。有些字段因不再需要而被移除，例如 Internet Header Length 字段。IPv6 主首部具有固定长度。稍后我将对此进行更详细的探讨。

- **Renamed Fields** Some fields have been renamed to better reflect their actual use in modern networks.

  **重命名字段** 一些字段被重新命名，以更准确地反映它们在现代网络中的实际用途。

- **Greater Flexibility** The extension headers allow for a great deal of extra information that will accompany datagrams when needed. Options are also supported in IPv6.

  **更高的灵活性** 扩展首部允许在需要时让大量附加信息随数据报一起传输。IPv6 同样支持选项。

- **Elimination of Checksum Calculation** In IPv6, a checksum is no longer computed on the header. This saves both the calculation time spent by every device that packages IP datagrams (hosts and routers) and the space the checksum field took up in the IPv4 header.

  **取消校验和计算** 在 IPv6 中，不再对首部计算校验和。这既节省了每台封装 IP 数据报的设备（主机和路由器）在校验和计算上的时间开销，也省去了该字段在 IPv4 首部中占用的空间。

- **Improved Quality of Service Support** A new field, the Flow Label, is defined to help support the prioritization of traffic.

  **改进的服务质量支持** 定义了一个新字段 Flow Label，用于协助支持流量优先级处理。

> **[Key Concept / 核心概念]** IPv6 datagrams use a general structure that begins with a mandatory main header that’s 40 bytes in length, followed by optional extension headers, and then a variable-length Data area. This structure was created to allow the main header to be streamlined, while allowing devices to add extra information to datagrams when needed.
>
> IPv6 数据报采用这样一种总体结构：以一个强制性的 40 字节主首部开头，其后是可选的扩展首部，再往后是可变长度的数据（Data）区域。设计这一结构是为了使主首部保持精简，同时允许设备在需要时向数据报中添加额外信息。

As I mentioned previously, IPv6 datagrams now include a main header format (which has no official name in the standards; it’s just “the header”) and zero or more extension headers. The overall structure of an IPv6 datagram is shown in Table 26-1 and illustrated in Figure 26-1.

如前所述，IPv6 数据报现在包含一个主首部格式（标准中并未给它正式名称，仅称之为“首部”）以及零个或多个扩展首部。IPv6 数据报的总体结构如表 26-1 所示，并在图 26-1 中进行了图示。

![Table 26-1](images/table_26_1.png)

![Figure 26-1: IPv6 general datagram structure / 图 26-1：IPv6 通用数据报结构](images/fig_26_1.png)

Note that as with IPv4, large payloads may be fragmented prior to encapsulation in order to ensure that the total size of the datagram doesn’t exceed the maximum size permitted on an underlying network. However, the details of fragmentation in IPv6 are different than in IPv4, as explained in Chapter 27.

请注意，与 IPv4 一样，大型有效载荷在封装之前可能会被分片，以确保数据报的总大小不超过底层网络允许的最大值。不过，IPv6 的分片细节与 IPv4 有所不同，具体内容将在第 27 章中说明。

## IPv6 Datagram Main Header Format / IPv6 数据报主首部格式

IPv6 datagrams use a structure that includes a regular header and, optionally, one or more extension headers. This regular header is like the header of IPv4 datagrams, though it has a different format, as you will see shortly. The standards don’t give this header a name; it is just “the IPv6 header.” To differentiate it from IPv6 extension headers, I call it the main header.

IPv6 数据报采用包含一个常规首部以及（可选）一个或多个扩展首部的结构。这个常规首部类似于 IPv4 数据报的首部，但正如你很快会看到的，它的格式不同。标准并未给该首部命名，只称之为“IPv6 首部”。为了将其与 IPv6 扩展首部区分开来，我将其称为主首部。

The IPv6 main header is required for every datagram. It contains addressing and control information that are used to manage the processing and routing of the datagram. The main header format of IPv6 datagrams is described in Table 26-2 and illustrated in Figure 26-2.

每个 IPv6 数据报都必须包含主首部。它包含用于管理数据报处理和路由的编址与控制信息。IPv6 数据报的主首部格式如表 26-2 所述，并在图 26-2 中给出图示。

![Table 26-2](images/table_26_2.png)

![Table 26-2 (continued)](images/table_26_2_cont.png)

![Figure 26-2: IPv6 main header format / 图 26-2：IPv6 主首部格式](images/fig_26_2.png)

### IPv6 Next Header Field / IPv6 Next Header 字段

The Next Header field is one of the most important additions to the IPv6 datagram format. When an IPv6 datagram uses extension headers, this field contains an identifier for the first extension header, which, in turn, uses its own Next Header field to point to the next header, and so on. The last extension header then references the encapsulated higher-layer protocol. Because the higher-layer protocol’s header appears at the start of the IPv6 Data field, it is like the “next header” to the device receiving the datagram. For some folks, this is a bit tough to see conceptually; you can find more detail on how the field works (including a useful illustration, Figure 26-3) in the “IPv6 Header Chaining Using the Next Header Field” section later in this chapter.

Next Header 字段是 IPv6 数据报格式中最重要的新增内容之一。当 IPv6 数据报使用扩展首部时，该字段包含第一个扩展首部的标识符，而该扩展首部又使用自身的 Next Header 字段指向下一个首部，依此类推。最后一个扩展首部则指向所封装的高层协议。由于高层协议的首部位于 IPv6 Data 字段的开头，因此对于接收该数据报的设备来说，它就相当于“下一个首部”。对有些人来说，这一概念可能不太容易直观理解；你可以在本章后面的“使用 Next Header 字段进行 IPv6 首部链接”一节中找到关于该字段工作原理的更多细节（包括一张很有帮助的示意图，即图 26-3）。

Some of the most common values for the Next Header field in IPv6 are shown in Table 26-3.

IPv6 中 Next Header 字段最常见的一些取值如表 26-3 所示。

![Table 26-3](images/table_26_3.png)

The total length of the main IPv6 header format is 40 bytes. This is double the size of the IPv4 header without options, largely because of the extra 24 bytes needed for the monstrous IPv6 addresses. There are only 8 bytes of nonaddress header fields in the IPv6 main header, compared to 12 in the IPv4 header.

IPv6 主首部格式的总长度为 40 字节。这是不带选项的 IPv4 首部长度的两倍，主要原因是庞大的 IPv6 地址需要额外占用 24 字节。IPv6 主首部中的非地址字段仅占 8 字节，而 IPv4 首部中为 12 字节。

### Key Changes to the Main Header Between IPv4 and IPv6 / IPv4 与 IPv6 之间主首部的主要变化

To summarize, the IPv6 main header compares to the IPv4 header as follows:

概括而言，IPv6 主首部与 IPv4 首部的对比如下：

- **Unchanged Fields** Three fields are used the same way, and they retain the same name (though they have different content and/or size): Version, Source Address, and Destination Address.

  **未变更字段** 有三个字段的用途相同，并保留了相同的名称（尽管其内容和/或大小有所不同）：Version、Source Address 和 Destination Address。

- **Renamed Fields** Two fields are used the same way, but they are renamed: Traffic Class and Hop Limit.

  **重命名字段** 有两个字段的用途相同，但更改了名称：Traffic Class 和 Hop Limit。

- **Modified Fields** Two fields are used in a similar way to their IPv4 predecessors, but they are slightly different in meaning and also renamed: Payload Length and Next Header.

  **修改字段** 有两个字段的使用方式与其 IPv4 前身类似，但含义略有不同且名称也进行了更改：Payload Length 和 Next Header。

- **Added Field** There is one new field: Flow Label.

  **新增字段** 有一个新字段：Flow Label。

- **Removed Fields** To cut down on header length and unnecessary work, five IPv4 header fields are removed from the IPv6 header:

  **移除字段** 为缩短首部长度并减少不必要的工作，IPv6 首部中移除了五个 IPv4 首部字段：

  - The Internet Header Length field is no longer needed, because the main IPv6 header is fixed in length at 40 bytes.

    不再需要 Internet Header Length 字段，因为 IPv6 主首部长度固定为 40 字节。

  - The Identification, Flags, and Fragment Offset fields are used for fragmentation, which is done less in IPv6 than IPv4, so these fields are now found only when needed in the Fragmentation extension header.

    Identification、Flags 和 Fragment Offset 字段用于分片，而在 IPv6 中分片比 IPv4 中少得多，因此这些字段现在仅在需要时才出现在 Fragmentation 扩展首部中。

  - The Header Checksum field is no longer needed, because the decision was made to eliminate header checksum calculations in IPv6. It was viewed as redundant with higher-layer error-checking and data link layer CRC calculations. This saves processing time for routers and 2 bytes in the datagram header.

    不再需要 Header Checksum 字段，因为设计者决定在 IPv6 中取消首部校验和计算。它被认为与高层差错校验以及数据链路层 CRC 计算存在冗余。这一做法节省了路由器的处理时间，并使数据报首部减少 2 字节。

In addition, while options were formerly considered part of the main header in IPv4, they are separate in IPv6.

此外，虽然在 IPv4 中选项原本被视为主首部的一部分，但在 IPv6 中它们是独立的。

## IPv6 Datagram Extension Headers / IPv6 数据报扩展首部

After the mandatory main header in an IPv6 datagram, one or more extension headers may appear before the encapsulated payload. These headers were created in an attempt to provide both flexibility and efficiency in the creation of IPv6 datagrams. All the fields that are needed for only special purposes are put into extension headers and placed in the datagram when needed. This allows the size of the main datagram header to be made small and streamlined, containing only those fields that really must be present all the time.

在 IPv6 数据报中，位于强制性主首部之后、所封装的有效载荷之前，可能会出现一个或多个扩展首部。引入这些首部旨在为 IPv6 数据报的构造兼顾灵活性与效率。所有仅用于特殊目的的字段都被放入扩展首部中，并按需加入数据报。这使得数据报主首部能够保持小巧精简，仅包含那些始终必须存在的字段。

There is often confusion regarding the role of extension headers, especially when compared to datagram options. The IPv4 datagram had only one header, but it included a provision for options, and IPv6 also has options, so why bother with extension headers?

人们经常对扩展首部的作用感到困惑，尤其是在将其与数据报选项进行比较时。IPv4 数据报只有一个首部，但其中提供了选项机制；而 IPv6 同样有选项，那么为什么还要大费周章引入扩展首部呢？

It would have been possible to do everything using options. However, it was deemed a better design to employ extension headers for certain sets of information that are needed for common functions such as fragmenting. Options are indeed still supported in IPv6; they are used to supply even more flexibility by providing variable-length fields that can be used for any purpose. They are themselves defined using extension headers, as you will see shortly.

确实可以用选项来实现所有功能。然而，设计者认为，将某些常见功能（如分片）所需的信息集合封装为扩展首部是更好的设计。IPv6 确实仍然支持选项；它们通过提供可用于任意目的的可变长度字段来进一步增强灵活性。而且正如你很快会看到的，选项本身也是通过扩展首部来定义的。

When extension headers are included in an IPv6 datagram, they appear one after the other following the main header. Each extension header type has its own internal structure of fields.

当 IPv6 数据报包含扩展首部时，它们依次紧跟在主首部之后。每种扩展首部类型都有各自内部的字段结构。

### IPv6 Header Chaining Using the Next Header Field / 使用 Next Header 字段进行 IPv6 首部链接

The only field common to all extension header types is the Next Header field, which actually appears at the end of one header type, the ESP header. The 8-bit Next Header field is used to logically link all the headers in an IPv6 datagram, as follows:

所有扩展首部类型共有的唯一字段是 Next Header 字段，不过在一种首部类型（ESP 首部）中，它实际上位于末尾。8 位的 Next Header 字段用于将 IPv6 数据报中的所有首部在逻辑上链接起来，具体如下：

- The Next Header field in the main header contains a reference number for the first extension header type.

  主首部中的 Next Header 字段包含第一个扩展首部类型的编号。

- The Next Header field in the first extension header contains the number of the second extension header type, if there is a second one. If there’s a third, the second header’s Next Header points to it, and so on.

  如果存在第二个扩展首部，第一个扩展首部中的 Next Header 字段包含第二个扩展首部类型的编号。如果还有第三个，第二个首部的 Next Header 就指向它，依此类推。

- The Next Header field of the last extension header contains the protocol number of the encapsulated higher-layer protocol. In essence, this field points to the “next header” within the payload itself.

  最后一个扩展首部的 Next Header 字段包含所封装高层协议的协议号。本质上，该字段指向有效载荷本身内部的“下一个首部”。

For example, suppose a datagram that encapsulates TCP has a Hop-By-Hop Options extension header and a Fragment extension header. Then, the Next Header fields of these headers would contain the following values:

例如，假设一个封装了 TCP 的数据报带有 Hop-By-Hop Options 扩展首部和 Fragment 扩展首部。那么，这些首部的 Next Header 字段将包含以下值：

- The main header would have a Next Header value of 0, indicating the Hop-By-Hop Options header.

  主首部的 Next Header 值为 0，指示 Hop-By-Hop Options 首部。

- The Hop-By-Hop Options header would have a Next Header value of 44 (decimal), which is the value for the Fragment extension header.

  Hop-By-Hop Options 首部的 Next Header 值为 44（十进制），即 Fragment 扩展首部对应的取值。

- The Fragment header would have a Next Header value of 6.

  Fragment 首部的 Next Header 值为 6。

This is illustrated in Figure 26-3.

这一过程如图 26-3 所示。

![Figure 26-3: IPv6 extension header linking using the Next Header field The Next Header field allows a device to more easily process the headers in a received IPv6 datagram. When a datagram has no extension headers, the “next header” is actually the header at the start of the IP Data field, which, in this case, is a TCP header with a value of 6. This is the same way the Protocol field is used in IPv4. When extension headers do appear, the Next Header value of each header contains a number indicating the type of the following header in the datagram, so they logically chain together the headers. / 图 26-3：使用 Next Header 字段链接 IPv6 扩展首部。Next Header 字段使设备能够更轻松地处理接收到的 IPv6 数据报中的首部。当数据报没有扩展首部时，“下一个首部”实际上就是 IP Data 字段开头的首部，在本例中是值为 6 的 TCP 首部，这与 IPv4 中 Protocol 字段的用法相同。当存在扩展首部时，每个首部的 Next Header 值都包含一个指示数据报中后续首部类型的编号，从而将这些首部在逻辑上串联起来。](images/fig_26_3.png)

> **[Key Concept / 核心概念]** The IPv6 Next Header field is used to chain together the headers in an IPv6 datagram. The Next Header field in the main header contains the number of the first extension header; its Next Header contains the number of the second, and so forth. The last header in the datagram contains the number of the encapsulated protocol that begins the Data field.
>
> IPv6 Next Header 字段用于将 IPv6 数据报中的各个首部链接在一起。主首部中的 Next Header 字段包含第一个扩展首部的编号；该扩展首部的 Next Header 包含第二个扩展首部的编号，依此类推。数据报中的最后一个首部则包含位于 Data 字段开头的被封装协议的编号。

### Summary of IPv6 Extension Headers / IPv6 扩展首部汇总

Table 26-4 lists the different extension headers, showing each one’s Next Header value, length, defining RFC, and a brief description of how it is used.

表 26-4 列出了各种扩展首部，给出了每种首部的 Next Header 值、长度、定义 RFC 以及用途简介。

![Table 26-4](images/table_26_4.png)

Note that the Next Header value of the IPv6 main header is 41; that of an IPv4 header is 4 (its protocol number). There is also a “dummy” extension header called No Next Header that has a value of 59. This is a placeholder that, when found in the Next Header field, indicates that there is nothing after that extension header.

请注意，IPv6 主首部的 Next Header 值为 41；IPv4 首部的值为 4（即其协议号）。此外还有一个名为 No Next Header 的“虚拟”扩展首部，其值为 59。这是一个占位符，当出现在 Next Header 字段中时，表示该扩展首部之后不再有任何内容。

As mentioned in Table 26-4, the formats for several of the headers are provided in other areas of this book. I will describe two of them here, however: the Routing extension header and the Fragment extension header.

如表 26-4 中所述，其中几种首部的格式在本书的其他部分给出。不过，我将在此处介绍其中的两种：Routing 扩展首部和 Fragment 扩展首部。

### IPv6 Routing Extension Header / IPv6 Routing 扩展首部

The Routing extension header is used to perform source routing in IPv6. It is described in Table 26-5 and illustrated in Figure 26-4.

Routing 扩展首部用于在 IPv6 中执行源路由。其格式如表 26-5 所述，并在图 26-4 中进行了图示。

![Table 26-5](images/table_26_5.png)

![Figure 26-4: IPv6 Routing extension header format / 图 26-4：IPv6 Routing 扩展首部格式](images/fig_26_4.png)

### IPv6 Fragment Extension Header / IPv6 Fragment 扩展首部

The Fragment extension header is included in fragmented datagrams to provide the information that’s necessary to allow the fragments to be reassembled. It is described in Table 26-6 and illustrated in Figure 26-5.

Fragment 扩展首部包含在已分片的数据报中，用于提供使分片得以重组所必需的信息。其格式如表 26-6 所述，并在图 26-5 中进行了图示。

![Table 26-6](images/table_26_6.png)

![Figure 26-5: IPv6 Fragment extension header format / 图 26-5：IPv6 Fragment 扩展首部格式](images/fig_26_5.png)

### IPv6 Extension Header Order / IPv6 扩展首部顺序

Each extension header appears only once in any datagram (with one exception, as you’ll see shortly). Also, only the final recipients of the datagram examine extension headers, not intermediate devices (again with one exception, which you will see momentarily).

每个扩展首部在任意数据报中只出现一次（有一个例外，稍后你将看到）。此外，只有数据报的最终接收者才会检查扩展首部，中间设备不会检查（同样有一个例外，稍后也会看到）。

RFC 2460 specifies that when multiple headers appear, they should be in the following order, after the main header and before the higher-layer encapsulated header in the IPv6 datagram payload:

RFC 2460 规定，当出现多个扩展首部时，它们应位于主首部之后、IPv6 数据报有效载荷中的高层封装首部之前，并按以下顺序排列：

1. Hop-By-Hop Options

   逐跳选项（Hop-By-Hop Options）

2. Destination Options (for options to be processed by the destination as well as devices specified in a Routing header)

   目的选项（Destination Options，用于需要由目的地以及 Routing 首部中指定的设备共同处理的选项）

3. Routing

   路由（Routing）

4. Fragmentation

   分片（Fragmentation）

5. Authentication Header

   认证首部（Authentication Header，AH）

6. Encapsulating Security Payload

   封装安全有效载荷（Encapsulating Security Payload，ESP）

7. Destination Options (for options processed only by the final destination)

   目的选项（Destination Options，用于仅由最终目的地处理的选项）

Now let’s look at those exceptions. The only header that can appear twice is Destination Options. Normally, it appears as the last header. However, the datagram may also have a Destination Options header that contains options that must be examined by a list of devices specified in a source route, in addition to the destination. In this case, the Destination Options header for these options is placed before the Routing header. A second such header containing options for only the final destination may also appear.

现在我们来看看上述例外情况。唯一可以出现两次的首部是 Destination Options。通常，它作为最后一个首部出现。不过，数据报也可能包含一个 Destination Options 首部，其中携带的选项除目的地之外，还必须由源路由中指定的一组设备进行检查。在这种情况下，用于存放这些选项的 Destination Options 首部被放置在 Routing 首部之前；同时还可以出现第二个 Destination Options 首部，仅包含供最终目的地处理的选项。

> **[Key Concept / 核心概念]** Each extension header may appear only once in an IPv6 datagram, and each one must appear in a fixed order. The exception is the Destination Options header, which may appear twice: near the start of the datagram for options to be processed by devices en route to the destination and at the end of the extension headers for options intended for only the final destination.
>
> 每个扩展首部在一个 IPv6 数据报中只能出现一次，且必须按固定顺序排列。例外情况是 Destination Options 首部，它可以出现一次或两次：一次靠近数据报开头，用于存放需由通往目的地沿途设备处理的选项；另一次位于扩展首部末尾，用于存放仅供最终目的地使用的选项。

The only header normally examined by all intermediate devices is the Hop-By-Hop Options extension header. It is used specifically to convey management information to all routers in a route. The Hop-By-Hop Options extension header must appear as the first extension header if present. Since it is the only one that every router must read (and this represents a performance drain on routers), it is given top billing to make it easier and faster to find and process.

通常情况下，唯一会被所有中间设备检查的首部是 Hop-By-Hop Options 扩展首部。它专门用于向路由路径上的所有路由器传递管理信息。如果存在 Hop-By-Hop Options 扩展首部，它必须作为第一个扩展首部出现。由于它是唯一需要每台路由器都读取的首部（这会消耗路由器性能），因此将其置于首位，以便于更快地定位和处理。

Finally, note that all extension headers must be a multiple of eight bytes in length for alignment purposes. Also, remember that the Next Header value for a particular extension header appears in the Next Header field of the preceding header, not the header itself.

最后请注意，出于对齐目的，所有扩展首部的长度都必须是 8 字节的倍数。另外还要记住，某个特定扩展首部的 Next Header 值出现在它**前一个**首部的 Next Header 字段中，而不是该首部自身之中。

## IPv6 Datagram Options / IPv6 数据报选项

In IPv4, all extra information required for various purposes is placed into the datagram in the form of options that appear in the IPv4 header. In IPv6, the new concept of extension headers is introduced, as you just saw. These headers take the place of many of the predefined IPv4 options. However, the concept of options is still maintained in IPv6 for a slightly different purpose.

在 IPv4 中，各种用途所需的全部附加信息都以选项的形式放入 IPv4 首部中。在 IPv6 中，正如你刚才看到的，引入了扩展首部这一新概念。这些首部取代了 IPv4 中许多预定义的选项。不过，IPv6 仍保留了选项的概念，只是用途略有不同。

Options allow the IPv6 datagram to be supplemented with arbitrary sets of information that aren’t defined in the regular extension headers. They provide maximum flexibility, thereby allowing the basic IPv6 protocol to be extended in ways the designers never anticipated, with the goal of reducing the chance of the protocol becoming obsolete in the future.

选项允许向 IPv6 数据报中补充常规扩展首部未定义的任意信息集合。它们提供了最大的灵活性，使基本 IPv6 协议能够以设计者当初未能预见的方式进行扩展，从而降低该协议在未来过时的可能性。

I said that IPv6 options supplement extension headers; in fact, they are actually implemented as extension headers. There are two different ones used to encode options. These two headers differ only in terms of how devices will process the options they contain; otherwise, they are formatted the same and used in the same way.

我前面说过，IPv6 选项是对扩展首部的补充；事实上，它们本身就是以扩展首部的形式实现的。有两种不同的扩展首部用于编码选项。这两种首部的区别仅在于设备如何处理它们所包含的选项；除此之外，它们的格式和使用方式完全相同。

The two extension header types are as follows:

这两种扩展首部类型如下：

- **Destination Options** Contains options that are intended only for the ultimate destination of the datagram (and perhaps a set of routers in a Routing header, if present).

  **Destination Options** 包含仅面向数据报最终目的地（以及在存在 Routing 首部时的指定路由器集合）的选项。

- **Hop-By-Hop Options** Contains options that carry information for every device (router) between the source and destination.

  **Hop-By-Hop Options** 包含为源与目的地之间的每台设备（路由器）携带信息的选项。

Each of these header types has a one-byte Next Header field, and a one-byte Header Extension Length field that indicates the header’s overall length. The rest of the header has one or more option fields.

这两种首部类型各自包含一个 1 字节的 Next Header 字段和一个指示首部总长度的 1 字节 Header Extension Length 字段。首部的其余部分由一个或多个选项字段组成。

Figure 26-6 illustrates the overall format of these two headers. The format of each option is similar to that of IPv4 options, as shown in Tables 26-7 and 26-8.

图 26-6 展示了这两种首部的总体格式。每个选项的格式与 IPv4 选项类似，如表 26-7 和表 26-8 所示。

![Figure 26-6: IPv6 Hop-By-Hop Options and Destination Options header formats Each of these extension headers begins with two fixed fields, Next Header and Header Extension Length. The rest of the header consists of a sequence of variable-length options. Each option has a structure that consists of a type/length/value triplet, shown in Table 26-7. / 图 26-6：IPv6 Hop-By-Hop Options 与 Destination Options 首部格式。这两种扩展首部均以两个固定字段开头：Next Header 和 Header Extension Length。首部的其余部分由一系列可变长度的选项组成。每个选项均采用类型/长度/值（TLV）三元组结构，如表 26-7 所示。](images/fig_26_6.png)

![Table 26-7](images/table_26_7.png)

![Table 26-8](images/table_26_8.png)

> **[Note / 说明]** The Option Type subfield is a bit strange in terms of how it is interpreted. Even though it has a substructure with three sub-subfields (as shown in Table 26-8), that structure is informal—the eight bits of this field are taken as a single entity. Despite the special meaning of the three highest-order bits, the entire field is called the Option Type, not just the last five bits, and the whole is used as a single value from 0 to 255. In fact, the sub-subfield names aren’t even specified in the standard; I made them up.
>
> Option Type 子字段在解释方式上有些奇特。尽管它具有包含三个子-子字段的内部结构（如表 26-8 所示），但这一结构是非正式的——该字段的 8 个比特被视为一个整体。尽管最高的 3 个比特具有特殊含义，但整个字段（而不仅仅是最后 5 位）都称为 Option Type，并作为 0 到 255 之间的单一取值来使用。实际上，标准中甚至没有规定这些子-子字段的名称，那些名称是我自己取的。

Since each option has a subfield for type, length, and value (data), the options are sometimes said to be TLV-encoded. If there are multiple options, they are placed one after each other in the header. At the end of all the options, in a Hop-By-Hop Options or Destination Options extension header, a device may place padding to ensure that the header is a multiple of eight bytes in length.

由于每个选项都包含用于表示类型、长度和值（数据）的子字段，这些选项有时被称为采用 TLV 编码。如果有多个选项，它们在首部中一个接一个地排列。在 Hop-By-Hop Options 或 Destination Options 扩展首部中，所有选项的末尾可以放置填充字节，以确保首部长度是 8 字节的倍数。

> **[Key Concept / 核心概念]** Two IPv6 extension header types, Hop-By-Hop Options and Destination Options, are used to carry arbitrary optional information in IPv6 datagrams. Each consists of a set of variable-length options that are defined using three subfields that indicate the option’s type, length, and value.
>
> 两种 IPv6 扩展首部类型——Hop-By-Hop Options 和 Destination Options——用于在 IPv6 数据报中携带任意可选信息。每种首部都由一组可变长度的选项组成，这些选项使用三个子字段来定义，分别指示选项的类型、长度和值。

# Chapter 27: IPv6 Datagram Size, Fragmentation, Reassembly, and Routing / 第 27 章：IPv6 数据报大小、分片、重组与路由

Internet Protocol version 6 (IPv6) changes many of the operating details of IP, but most of the basics are the same. In particular, devices still need to deliver datagrams over an internetwork that may use different underlying network technologies. This means that we must be concerned here, as we were in IPv4, with the mechanics of datagram sizing, handling fragmentation and reassembly, and dealing with issues related to routing.

Internet 协议第 6 版（IPv6）改变了 IP 的许多运行细节，但大多数基本原理保持不变。特别是，设备仍然需要在可能采用不同底层网络技术的互联网络上传输数据报。这意味着我们在这里必须像在 IPv4 中一样，关注数据报大小调整机制、分片与重组的处理，以及与路由相关的问题。

In this chapter, I complete the discussion of IPv6 by examining these matters, with an eye toward contrasting how they work in IPv6. This includes a look at IPv6 datagram sizing, changes to the maximum transmission unit (MTU), and fragmentation and reassembly. I also briefly discuss areas where IPv6 routing is performed in the same way as in IPv4, as well as where routing has changed.

在本章中，我将通过探讨这些内容来结束对 IPv6 的讨论，并着重对比它们在 IPv6 中的工作方式。这包括介绍 IPv6 数据报大小、最大传输单元（MTU）的变化以及分片与重组。我还将简要讨论 IPv6 路由中与 IPv4 相同的地方，以及发生变化的地方。

## Overview of IPv6 Datagram Sizing and Fragmentation / IPv6 数据报大小与分片概述

The job of IP is to convey messages across an internetwork of connected networks. When datagrams are sent between hosts on distant networks, they are carried along their journey by routers, one hop at a time, over many physical network links. On each step of this journey, the datagram is encoded in a data link layer frame for transmission.

IP 的任务是在相互连接的网络所组成的互联网络中传送报文。当数据报在相距较远的网络上的主机之间发送时，它们由路由器逐跳转发，经过许多物理网络链路。在这一传输过程的每一步，数据报都会被封装在数据链路层帧中进行传输。

In order for a datagram to be successfully carried along a route, its size must be small enough to fit within the lower-layer frame at each step of the way. The term maximum transmission unit (MTU) describes the size limit for any given physical network. If a datagram is too large for the MTU of a network, it must be broken into pieces—a process called fragmentation—and then the pieces are reassembled at the destination device. This has been a requirement since IPv4, and I explain the concepts and issues related to datagram size, MTUs, fragmentation, and reassembly in detail in the associated IPv4 discussion, in Chapter 22.

为了使数据报能够沿路由成功传输，其大小必须足够小，以便在路径的每一步都能装入下层帧中。术语“最大传输单元（MTU）”用于描述任意给定物理网络的大小限制。如果数据报对于某个网络的 MTU 来说过大，就必须将其拆分成若干片段——这一过程称为分片（fragmentation）——然后这些片段在目的设备处进行重组。自 IPv4 起这就是一项基本要求，我在第 22 章相关的 IPv4 讨论中详细解释了与数据报大小、MTU、分片和重组有关的概念与问题。

All of these issues apply to sending datagrams in IPv6 as much as they did in IPv4. However, as in other areas of the protocol, some important details of how fragmentation and reassembly are done have changed. These changes were made to improve the efficiency of the routing process and to reflect the realities of current networking technologies: Most can handle average IP datagrams without needing fragmentation.

所有这些问题在 IPv6 中发送数据报时与在 IPv4 中同样适用。然而，与该协议的其他方面一样，分片和重组的执行方式在一些重要细节上发生了变化。这些变化旨在提高路由过程的效率，并反映当前网络技术的现实：大多数网络无需分片即可处理普通的 IP 数据报。

The most important differences between IPv4 and IPv6 with respect to datagram size, MTU, and fragmentation and reassembly are as follows:

在数据报大小、MTU 以及分片与重组方面，IPv4 和 IPv6 之间最重要的区别如下：

- **Increased Default MTU** In IPv4, the minimum MTU that routers and physical links were required to handle was 576 bytes. In IPv6, all links must handle a datagram size of at least 1280 bytes. This more than doubling in size improves efficiency by increasing the ratio of maximum payload to header length and reduces the frequency with which fragmentation is required.

  **提高默认 MTU**：在 IPv4 中，要求路由器和物理链路能够处理的最小 MTU 为 576 字节。在 IPv6 中，所有链路必须能够处理至少 1280 字节的数据报大小。这一翻倍有余的提升增大了最大有效载荷与首部长度之比，从而提高了效率，并降低了需要分片的频率。

- **Elimination of en Route Fragmentation** In IPv4, datagrams may be fragmented by either the source device or by routers during delivery. In IPv6, only the source node can fragment; routers do not. The source must fragment to the size of the smallest MTU on the route before transmission. This has both advantages and disadvantages, as you will see. Reassembly is still done only by the destination, as in IPv4.

  **取消途中分片**：在 IPv4 中，数据报既可以由源设备分片，也可以在传输过程中由路由器分片。在 IPv6 中，只有源节点可以分片；路由器不执行分片。源端必须在传输前将数据报分片至路径上最小 MTU 的大小。正如你将会看到的，这既有优点也有缺点。与 IPv4 一样，重组仍然只由目的端完成。

- **MTU Size Error Feedback** Since routers cannot fragment datagrams, they must drop them if they are forced to try to send a too-large datagram over a physical link. Using the Internet Control Message Protocol version 6 (ICMPv6; see Chapter 31), a feedback process has been defined that allows routers to tell source devices that they are using datagrams that are too large for the route.

  **MTU 大小错误反馈**：由于路由器不能对数据报进行分片，当它们被迫尝试在物理链路上发送过大的数据报时，必须将其丢弃。借助 Internet 控制报文协议第 6 版（ICMPv6；见第 31 章），定义了一种反馈机制，使路由器能够通知源设备其发送的数据报对于该路径而言过大。

- **Path MTU Discovery** Since source devices must decide on the correct size of fragments, it is helpful if they have a mechanism for determining what this should be. This capability is provided through a special technique called Path MTU Discovery, which was originally defined for IPv4 but has been refined for IPv6.

  **路径 MTU 发现**：由于源设备必须决定正确的分片大小，因此拥有一种确定该大小的机制会非常有帮助。这一能力通过一种称为“路径 MTU 发现（Path MTU Discovery）”的特殊技术提供；该技术最初是为 IPv4 定义的，但在 IPv6 中得到了改进。

- **Movement of Fragmentation Header Fields** To reflect the decreased importance of fragmentation in IPv6, the permanent fields related to the process that were in the IPv4 header have been farmed out to a Fragment extension header and are included only when needed.

  **移动分片首部字段**：为了反映分片在 IPv6 中重要性的降低，原先位于 IPv4 首部中与分片过程相关的固定字段已被移至分片扩展首部（Fragment extension header）中，仅在需要时才会包含。

## Implications of IPv6’s Source-Only Fragmentation Rule / IPv6 仅由源端分片规则的影响

I find the changes in the fragmentation and reassembly process interesting. While many other changes in IPv6 represent a shift in responsibility for functions from host devices to routers, this one is the opposite. In IPv4, a source node can send a datagram of any size that its local link can handle, and let the routers take care of fragmenting it as needed. This seems like a sensible model; nodes communicate on a large, virtual network, and the details of splitting messages as needed for physical links are handled invisibly.

我觉得分片和重组过程中的这些变化很有趣。虽然 IPv6 中的许多其他变化代表着将功能职责从主机设备转移到路由器，但这一变化却恰恰相反。在 IPv4 中，源节点可以发送其本地链路能够处理的任意大小的数据报，而让路由器在需要时负责分片。这看起来是一个合理的模型：节点在一个庞大的虚拟网络上通信，而根据物理链路需要拆分报文的细节在后台被无形地处理掉了。

The problem with this is that it represents a performance drag on routing. It is much faster for a router to forward a datagram intact than to spend time fragmenting it. In some cases, fragmentation would need to occur multiple times during the transmission of a datagram, and remember that this must happen for every datagram on a route. It is a lot more efficient for the source to just send datagrams that are the right size in the first place.

这种做法的问题在于，它会拖累路由性能。对于路由器来说，完整地转发一个数据报比花时间将其分片要快得多。在某些情况下，一个数据报在传输过程中可能需要经历多次分片，而且请记住，路径上的每一个数据报都必须如此处理。由源端一开始就发送大小合适的数据报要高效得多。

Of course, there’s a problem here: How does the source know what size to use? The source has no understanding of the physical networks used by the route datagrams will take to a destination; in fact, it doesn’t even know what the routes are! Thus, it has no idea of what MTU would be best. It has two choices:

当然，这里存在一个问题：源端如何知道应该使用多大的尺寸？源端并不了解数据报前往目的地的路径所经过的物理网络；事实上，它甚至不知道路径是什么！因此，它无从得知怎样的 MTU 才是最合适的。它有两种选择：

- **Use the Default MTU** The first option is simply to use the default MTU of 1280 bytes, which all physical networks must be able to handle. This is a good choice, especially for short communications or for sending small amounts of data.

  **使用默认 MTU**：第一种选择是直接使用 1280 字节的默认 MTU，所有物理网络都必须能够处理这一大小。这是一个不错的选择，尤其适用于短时通信或发送少量数据。

- **Use Path MTU Discovery** The alternative is to make use of the Path MTU Discovery feature, as described later in the chapter. This feature, defined in RFC 1981, defines a method whereby a node sends messages over a route to determine what the overall minimum MTU for the path is. It’s a technique that’s very similar to the way it is done in IPv4, as discussed in Chapter 22.

  **使用路径 MTU 发现**：另一种选择是使用路径 MTU 发现功能，正如本章后面所述。该功能在 RFC 1981 中定义，它规定了一种方法，使节点可以通过在路径上发送报文来确定该路径的总体最小 MTU。这种技术与第 22 章中讨论的 IPv4 中的实现方式非常相似。

Since routers can’t fragment in IPv6, if a datagram is sent by a source that is too large for a router, it must drop the datagram. It will then send back to the source feedback about this occurrence, in the form of an ICMPv6 Packet Too Big message. This tells the source that its datagram was dropped and that it must fragment (or reduce the size of its fragments).

由于 IPv6 中的路由器不能进行分片，如果源端发送的数据报对于某个路由器来说过大，该路由器必须丢弃该数据报。然后，它会以 ICMPv6“数据包过大（Packet Too Big）”报文的形式向源端发送关于这一事件的反馈。这会告知源端其数据报已被丢弃，必须进行分片（或减小其分片的大小）。

This feedback mechanism is also used in discovering path MTUs. The source node sends a datagram that has the MTU of its local physical link, since that represents an upper bound on the MTU of the path. If this goes through without any errors, it knows it can use that value for future datagrams to that destination. If it gets back any Packet Too Big messages, it tries again using a smaller datagram size. The advantage of this over the 1280 default is that it may allow a large communication to proceed with a higher MTU, which improves performance.

这一反馈机制也用于发现路径 MTU。源节点发送一个大小等于其本地物理链路 MTU 的数据报，因为这代表了该路径 MTU 的上限。如果该数据报顺利通过且未发生任何错误，它就知道在将来发送给该目的地的数据报中可以使用这个值。如果收到任何 Packet Too Big 报文，它就会尝试使用更小的数据报大小再次发送。相比于 1280 字节的默认值，这种方法的优点在于它可能允许大规模通信使用更高的 MTU，从而提升性能。

> **[Key Concept / 核心概念]** In IPv6, fragmentation is performed only by the device that’s sending a datagram, not by routers. If a router encounters a datagram too large to send over a physical network with a small MTU, the router sends an ICMPv6 Packet Too Big message back to the source of the datagram. This can be used as part of a process called Path MTU Discovery to determine the minimum MTU of an entire route.
>
> 在 IPv6 中，分片仅由发送数据报的设备执行，而不由路由器执行。如果路由器遇到一个对于 MTU 较小的物理网络来说过大的数据报，路由器会向该数据报的源端发回一个 ICMPv6 Packet Too Big 报文。这可以作为称为“路径 MTU 发现（Path MTU Discovery）”的过程的一部分，用于确定整条路径的最小 MTU。

One drawback of the decision to only fragment at the source is that it introduces the potential for problems if there is more than one route between devices or if routes change. In IPv4, fragmentation is dynamic and automatic; it happens on its own and adjusts as routes change. Path MTU Discovery is a good feature, but it is static. It requires that hosts keep track of MTUs for different routes and update them regularly. IPv6 does this by redoing Path MTU Discovery if a node receives a Packet Too Big message on a route for which it has previously performed Path MTU Discovery. However, this takes time.

仅在源端分片这一决定的一个缺点是：如果设备之间存在多条路径，或者路径发生变化，可能会引发潜在问题。在 IPv4 中，分片是动态且自动的；它会自行发生，并随路径变化而调整。路径 MTU 发现虽然是一项很好的功能，但它是静态的。它要求主机跟踪不同路径的 MTU 并定期更新。在 IPv6 中，如果节点在一条先前已经执行过路径 MTU 发现的路径上收到了 Packet Too Big 报文，就会重新执行路径 MTU 发现来实现更新。然而，这需要消耗时间。

## The IPv6 Fragmentation Process / IPv6 分片过程

The actual mechanics of fragmentation in IPv6 are similar to those in IPv4, with the added complication that extension headers must be handled carefully. For purposes of fragmentation, IPv6 datagrams are broken into the following two pieces:

IPv6 中分片的实际机制与 IPv4 类似，但增加了一项复杂性，即必须谨慎处理扩展首部。为了进行分片，IPv6 数据报被划分为以下两个部分：

- **Unfragmentable Part** This includes the main header of the original datagram, as well as any extension headers that need to be present in each fragment. This means the main header, and any of the following headers, if present: Hop-By-Hop Options, Destination Options (for those options to be processed by devices along a route), and Routing.

  **不可分片部分（Unfragmentable Part）**：包括原始数据报的主首部，以及需要在每个分片中出现的任何扩展首部。也就是说，它包含主首部以及以下首部（如果存在）：逐跳选项（Hop-By-Hop Options）、目的选项（Destination Options，指需要由路径上的设备处理的那些选项）和路由首部（Routing）。

- **Fragmentable Part** This includes the data portion of the datagram, along with the other extension headers, if present—Authentication Header, Encapsulating Security Payload, and/or Destination Options (for options to be processed only by the final destination).

  **可分片部分（Fragmentable Part）**：包括数据报的数据部分，以及其他扩展首部（如果存在）——认证首部（Authentication Header）、封装安全载荷（Encapsulating Security Payload）和/或目的选项（Destination Options，指仅由最终目的地处理的选项）。

The Unfragmentable Part must be present in each fragment, while the Fragmentable Part is split up among the fragments. So to fragment a datagram, a device creates a set of fragment datagrams, each of which contains the following, in order:

不可分片部分必须出现在每个分片中，而可分片部分则被拆分开来分配到各个分片中。因此，要对一个数据报进行分片，设备会创建一组分片数据报，每个分片按顺序包含以下内容：

1. **Unfragmentable Part** The full Unfragmentable Part of the original datagram, with its Payload Length changed to the length of the fragment datagram.

   **不可分片部分**：原始数据报完整的不可分片部分，其有效载荷长度（Payload Length）被修改为该分片数据报的有效载荷长度。

2. **Fragment Header** A Fragment header with the Fragment Offset, Identification, and M flags set in the same way they are used in IPv4.

   **分片首部（Fragment Header）**：一个分片首部，其中的片偏移（Fragment Offset）、标识（Identification）和 M 标志的设置方式与 IPv4 中相同。

3. **Fragment** A fragment of the Fragmentable Part of the original datagram. Note that each fragment must have a length that is a multiple of 8 bytes, because the value in the Fragment Offset field is specified in multiples of 8 bytes.

   **分片数据（Fragment）**：原始数据报可分片部分的一个片段。请注意，每个分片的长度必须是 8 字节的整数倍，因为 Fragment Offset 字段中的值是以 8 字节为单位指定的。

> **[Key Concept / 核心概念]** Fragmentation is done in IPv6 in a manner similar to that of IPv4, except that extension headers must be handled specially. Certain extension headers are considered unfragmentable and appear in each fragment; others are fragmented along with the data.
>
> IPv6 中的分片方式与 IPv4 类似，不同之处在于扩展首部必须进行特殊处理。某些扩展首部被视为不可分片的，会出现在每一个分片中；其他扩展首部则会与数据一起被分片。

Let’s use an example to illustrate how IPv6 fragmentation works. Suppose you have an IPv6 datagram exactly 370 bytes wide, consisting of a 40-byte IP header, four 30-byte extension headers, and 210 bytes of data. Two of the extension headers are unfragmentable, while two are fragmentable. (In practice you would never need to fragment such a small datagram, but I am trying to keep the numbers simple.) Suppose you need to send this over a link with an MTU of only 230 bytes. You would actually require three fragments, not the two you might expect, because of the need to put the two 30-byte unfragmentable extension headers in each fragment, and the requirement that each fragment be a length that is a multiple of 8.

让我们用一个例子来说明 IPv6 分片是如何工作的。假设你有一个恰好 370 字节长的 IPv6 数据报，由一个 40 字节的 IP 首部、四个 30 字节的扩展首部和 210 字节的数据组成。其中两个扩展首部是不可分片的，另外两个是可分片的。（在实际情况中，你永远不需要对这么小的数据报进行分片，但我这样做是为了让数字保持简单。）假设你需要通过一条 MTU 仅为 230 字节的链路发送该数据报。实际上你需要三个分片，而不是你可能会想到的两个，这是因为每个分片中都必须包含那两个 30 字节的不可分片扩展首部，而且每个分片的长度都必须是 8 的倍数。

Here is how the fragments would be structured (see Figure 27-1):

这些分片的结构如下（见图 27-1）：

1. **First Fragment** The first fragment would consist of the 100-byte Unfragmentable Part, followed by an 8-byte Fragment header and the first 120 bytes of the Fragmentable Part of the original datagram. This would contain the two fragmentable extension headers and the first 60 bytes of data. This leaves 150 bytes of data to send.

   **第一个分片**：第一个分片由 100 字节的不可分片部分、其后的 8 字节分片首部，以及原始数据报可分片部分的前 120 字节组成。这 120 字节包含两个可分片扩展首部和前 60 字节的数据。此时还剩下 150 字节的数据待发送。

2. **Second Fragment** This would also contain the 100-byte Unfragmentable Part, followed by a Fragment header, and 120 bytes of data (bytes 60 to 179). This would leave 30 bytes of data remaining.

   **第二个分片**：它同样包含 100 字节的不可分片部分，其后是一个分片首部，以及 120 字节的数据（第 60 到 179 字节）。此时还剩下 30 字节的数据。

3. **Third Fragment** The last fragment would contain the 100-byte Unfragmentable Part, a Fragment header, and the final 30 bytes of data.

   **第三个分片**：最后一个分片包含 100 字节的不可分片部分、一个分片首部，以及最后 30 字节的数据。

![Figure 27-1: IPv6 datagram fragmentation In this illustration, a 370-byte IPv6 datagram, containing four 30-byte extension headers, is broken into three fragments. The sizes of the fields are shown to scale. The Unfragmentable Part, shown in lighter shading on the left, begins each fragment, followed by the Fragment header (abbreviated as FH in the figure and shown in dark gray). Then, portions of the Fragmentable Part are placed into each fragment in sequence. The Authentication and Destination Options extension headers are part of the Fragmentable Part, so that they appear as part of the first fragment. / 图 27-1：IPv6 数据报分片。本图展示了一个包含四个 30 字节扩展首部的 370 字节 IPv6 数据报被拆分为三个分片的过程。各字段大小按比例绘制。不可分片部分（左侧浅色阴影部分）位于每个分片开头，其后是分片首部（图中缩写为 FH，深灰色显示）。随后，可分片部分的各段按顺序放入各个分片中。认证首部和目的选项扩展首部属于可分片部分，因此它们出现在第一个分片中。](images/fig_27_1.png)

The M (More Fragments) flag would be set to 1 in the first two fragments and 0 in the third, and the Fragment Offset values would be set appropriately. See Chapter 22, which covers IPv4 fragmentation, for more on how these fields are used. The receiving device reassembles by taking the Unfragmentable Part from the first fragment and then assembling the Fragment data from each fragment in sequence.

前两个分片中的 M（More Fragments，更多分片）标志将被设置为 1，第三个分片中则设置为 0，并且片偏移（Fragment Offset）的值也会相应设置。有关如何使用这些字段的更多信息，请参阅介绍 IPv4 分片的第 22 章。接收设备通过取出第一个分片中的不可分片部分，然后按顺序拼接每个分片中的分片数据来完成重组。

## IPv6 Datagram Delivery and Routing / IPv6 数据报传输与路由

IP functions such as addressing, datagram encapsulation, and, if necessary, fragmentation and reassembly, all lead up to the ultimate objective of the protocol: the actual delivery of datagrams from a source device to one or more destination devices. Most of the concepts related to how datagram delivery is accomplished in IPv6 are the same as in IPv4:

诸如寻址、数据报封装以及必要时的分片与重组等 IP 功能，最终都服务于该协议的根本目标：将数据报从源设备实际传输到一个或多个目的设备。与 IPv6 中如何实现数据报传输相关的大多数概念都与 IPv4 相同：

- Datagrams are delivered directly when the source and destination nodes are on the same network. When they are on different networks, delivery is indirect, using routing to the destination’s network, and then direct to the destination.

  当源节点和目的节点位于同一网络时，数据报采用直接传输。当它们位于不同网络时，采用间接传输，先通过路由转发到目的网络，再直接传输到目的节点。

- Routers look at IP addresses and determine which portion is the network identifier (network ID) and which is the host identifier (host ID). IPv6 does this in the same basic way as in classless IPv4, despite the fact that IPv6 unicast addresses are assigned using a special hierarchical format.

  路由器查看 IP 地址并确定哪一部分是网络标识符（网络 ID），哪一部分是主机标识符（主机 ID）。尽管 IPv6 单播地址采用特殊的层次化格式进行分配，但 IPv6 在这一点的基本方式与无分类 IPv4 相同。

- Routing is still done on a next-hop basis, with sources generally not knowing how datagrams get from point A to point B.

  路由仍然基于下一跳（next-hop）进行，源端通常不知道数据报是如何从 A 点到达 B 点的。

- Routing is performed by devices called routers, which maintain tables of routes that tell them where to forward datagrams to reach different destination networks.

  路由由称为“路由器”的设备执行，路由器维护着路由表，路由表告诉它们应当将数据报转发到何处以到达不同的目的网络。

- Routing protocols are used to allow routers to exchange information about routes and networks.

  路由协议用于使路由器能够交换有关路由和网络的信息。

Most of the changes in routing in IPv6 are directly related to changes in other areas of the protocol, as discussed in the previous chapters. Some of the main issues of note related to routing and routers in IPv6 include the following:

正如前面几章所讨论的，IPv6 中路由的大多数变化都与该协议其他方面的变化直接相关。与 IPv6 路由和路由器相关的一些值得注意的主要问题包括：

- **Hierarchical Routing and Aggregation** One of the goals of the structure used for organizing unicast addresses was to improve routing. The unicast addressing format is designed to provide a better match between addresses and Internet topology and to facilitate route aggregation. Classless addressing using CIDR in IPv4 was an improvement but lacked any formal mechanism for creating a scalable hierarchy.

  **层次化路由与聚合**：用于组织单播地址的结构的目标之一就是改进路由。单播寻址格式旨在使地址与 Internet 拓扑之间实现更好的匹配，并促进路由聚合。IPv4 中使用 CIDR 的无分类寻址虽然有所改进，但缺乏用于创建可扩展层次结构的正式机制。

- **Scoped Local Addresses** Local-use addresses, including site-local and link-local addresses, are defined in IPv6, and routers must be able to recognize them. They must route them or not route them when appropriate. Multicast addresses also have various levels of scope.

  **作用域本地地址**：IPv6 中定义了本地使用地址，包括站点本地地址（site-local）和链路本地地址（link-local），路由器必须能够识别它们，并在适当的时候决定是否转发它们。组播地址也具有不同级别的作用域。

- **Multicast and Anycast Routing** Multicast is standard in IPv6, not optional as in IPv4, so routers must support it. Anycast addressing is a new type of addressing in IPv6.

  **组播与任播路由**：组播在 IPv6 中是标准功能，而不是像 IPv4 中那样是可选的，因此路由器必须支持它。任播（Anycast）寻址是 IPv6 中的一种新寻址类型。

- **More Support Functions** Capabilities must be added to routers to support new features in IPv6. For example, routers play a key role in implementing autoconfiguration without the help of a server and Path MTU Discovery in the new IPv6 fragmentation scheme.

  **更多支持功能**：必须向路由器添加新功能以支持 IPv6 的新特性。例如，路由器在无需服务器辅助的自动配置实现中，以及在新的 IPv6 分片方案下的路径 MTU 发现中，都发挥着关键作用。

- **New Routing Protocols** Routing protocols such as RIP must be updated to support IPv6.

  **新的路由协议**：诸如 RIP 之类的路由协议必须进行更新以支持 IPv6。

- **Transition Issues** Last, but certainly not least, routers play a major role in supporting the transition from IPv4 to IPv6. They will be responsible for connecting together IPv6 “islands” and performing translation to allow IPv4 and IPv6 devices to communicate with each other during the multiyear migration to the new protocol.

  **过渡问题**：最后但同样重要的是，路由器在支持从 IPv4 向 IPv6 的过渡方面发挥着重要作用。在向新协议迁移的多年过程中，它们将负责把 IPv6“孤岛”连接在一起，并执行转换以使 IPv4 和 IPv6 设备能够相互通信。
