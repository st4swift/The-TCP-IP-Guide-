# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第二卷 第五部分：IP 相关特性协议（NAT、IPsec 与 Mobile IP）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section II, Part II-5: IP-Related Feature Protocols — Chapters 28–30 (pp. 498–579)

## Table of Contents / 目录

- [Part II-5: IP-Related Feature Protocols / 第 II-5 部分：IP 相关特性协议](#part-ii-5-ip-related-feature-protocols-第-ii-5-部分ip-相关特性协议)
- [Chapter 28: IP Network Address Translation (NAT) Protocol / 第 28 章：IP 网络地址转换（NAT）协议](#chapter-28-ip-network-address-translation-nat-protocol-第-28-章ip-网络地址转换nat协议)
  - [IP NAT Overview / IP NAT 概述](#ip-nat-overview-ip-nat-概述)
    - [Advantages of IP NAT / IP NAT 的优点](#advantages-of-ip-nat-ip-nat-的优点)
    - [Disadvantages of IP NAT / IP NAT 的缺点](#disadvantages-of-ip-nat-ip-nat-的缺点)
  - [IP NAT Address Terminology / IP NAT 地址术语](#ip-nat-address-terminology-ip-nat-地址术语)
  - [IP NAT Static and Dynamic Address Mappings / IP NAT 静态与动态地址映射](#ip-nat-static-and-dynamic-address-mappings-ip-nat-静态与动态地址映射)
    - [Static Mappings / 静态映射](#static-mappings-静态映射)
    - [Dynamic Mappings / 动态映射](#dynamic-mappings-动态映射)
    - [Choosing Between Static and Dynamic Mapping / 在静态映射与动态映射之间进行选择](#choosing-between-static-and-dynamic-mapping-在静态映射与动态映射之间进行选择)
  - [IP NAT Unidirectional (Traditional/Outbound) Operation / IP NAT 单向（传统/出站）操作](#ip-nat-unidirectional-traditionaloutbound-operation-ip-nat-单向传统出站操作)
  - [IP NAT Bidirectional (Two-Way/Inbound) Operation / IP NAT 双向（入站）操作](#ip-nat-bidirectional-two-wayinbound-operation-ip-nat-双向入站操作)
  - [IP NAT Port-Based (Overloaded) Operation / IP NAT 基于端口（过载）操作](#ip-nat-port-based-overloaded-operation-ip-nat-基于端口过载操作)
  - [IP NAT Overlapping/Twice NAT Operation / IP NAT 重叠/双重 NAT 操作](#ip-nat-overlappingtwice-nat-operation-ip-nat-重叠双重-nat-操作)
  - [IP NAT Compatibility Issues and Special Handling Requirements / IP NAT 兼容性问题与特殊处理要求](#ip-nat-compatibility-issues-and-special-handling-requirements-ip-nat-兼容性问题与特殊处理要求)
- [Chapter 29: IP Security (IPsec) Protocols / 第 29 章：IP 安全（IPsec）协议](#chapter-29-ip-security-ipsec-protocols-第-29-章ip-安全ipsec协议)
  - [IPsec Overview, History, and Standards / IPsec 概述、历史与标准](#ipsec-overview-history-and-standards-ipsec-概述历史与标准)
    - [Overview of IPsec Services and Functions / IPsec 服务与功能概述](#overview-of-ipsec-services-and-functions-ipsec-服务与功能概述)
    - [IPsec Standards / IPsec 标准](#ipsec-standards-ipsec-标准)
  - [IPsec General Operation, Components, and Protocols / IPsec 的一般工作原理、组件与协议](#ipsec-general-operation-components-and-protocols-ipsec-的一般工作原理组件与协议)
    - [IPsec Core Protocols / IPsec 核心协议](#ipsec-core-protocols-ipsec-核心协议)
    - [IPsec Support Components / IPsec 支持组件](#ipsec-support-components-ipsec-支持组件)
  - [IPsec Architectures and Implementation Methods / IPsec 架构与实现方法](#ipsec-architectures-and-implementation-methods-ipsec-架构与实现方法)
    - [Integrated Architecture / 集成架构](#integrated-architecture-集成架构)
    - [Bump in the Stack (BITS) Architecture / 协议栈插入式（BITS）架构](#bump-in-the-stack-bits-architecture-协议栈插入式bits架构)
    - [Bump in the Wire (BITW) Architecture / 线路插入式（BITW）架构](#bump-in-the-wire-bitw-architecture-线路插入式bitw架构)
  - [IPsec Modes: Transport and Tunnel / IPsec 模式：传输模式与隧道模式](#ipsec-modes-transport-and-tunnel-ipsec-模式传输模式与隧道模式)
    - [Transport Mode / 传输模式](#transport-mode-传输模式)
    - [Tunnel Mode / 隧道模式](#tunnel-mode-隧道模式)
    - [Comparing Transport and Tunnel Modes / 传输模式与隧道模式的比较](#comparing-transport-and-tunnel-modes-传输模式与隧道模式的比较)
  - [IPsec Security Constructs / IPsec 安全结构](#ipsec-security-constructs-ipsec-安全结构)
    - [Security Policies, Security Associations, and Associated Databases / 安全策略、安全关联与相关数据库](#security-policies-security-associations-and-associated-databases-安全策略安全关联与相关数据库)
    - [Selectors / 选择器](#selectors-选择器)
    - [Security Association Triples and Security Parameter Index (SPI) / 安全关联三元组与安全参数索引（SPI）](#security-association-triples-and-security-parameter-index-spi-安全关联三元组与安全参数索引spi)
  - [IPsec Authentication Header (AH) / IPsec 认证头（AH）](#ipsec-authentication-header-ah-ipsec-认证头ah)
  - [AH Datagram Placement and Linking / AH 数据报的放置与链接](#ah-datagram-placement-and-linking-ah-数据报的放置与链接)
    - [IPv6 AH Placement and Linking / IPv6 AH 的放置与链接](#ipv6-ah-placement-and-linking-ipv6-ah-的放置与链接)
    - [IPv4 AH Placement and Linking / IPv4 AH 的放置与链接](#ipv4-ah-placement-and-linking-ipv4-ah-的放置与链接)
  - [AH Format / AH 格式](#ah-format-ah-格式)
  - [IPsec Encapsulating Security Payload (ESP) / IPsec 封装安全载荷（ESP）](#ipsec-encapsulating-security-payload-esp-ipsec-封装安全载荷esp)
    - [ESP Fields / ESP 字段](#esp-fields-esp-字段)
    - [ESP Operations and Field Use / ESP 操作与字段使用](#esp-operations-and-field-use-esp-操作与字段使用)
      - [Header Calculation and Placement / 报头计算与放置](#header-calculation-and-placement-报头计算与放置)
      - [Trailer Calculation and Placement / 报尾计算与放置](#trailer-calculation-and-placement-报尾计算与放置)
      - [ESP Authentication Field Calculation and Placement / ESP 认证字段计算与放置](#esp-authentication-field-calculation-and-placement-esp-认证字段计算与放置)
    - [ESP Format / ESP 格式](#esp-format-esp-格式)
  - [IPsec Internet Key Exchange (IKE) / IPsec 互联网密钥交换（IKE）](#ipsec-internet-key-exchange-ike-ipsec-互联网密钥交换ike)
    - [IKE Overview / IKE 概述](#ike-overview-ike-概述)
    - [IKE Operation / IKE 操作](#ike-operation-ike-操作)
- [Chapter 30: Internet Protocol Mobility Support (Mobile IP) / 第 30 章：因特网协议移动性支持（Mobile IP）](#chapter-30-internet-protocol-mobility-support-mobile-ip-第-30-章因特网协议移动性支持mobile-ip)
  - [Mobile IP Overview, History, and Motivation / Mobile IP 概述、历史与动机](#mobile-ip-overview-history-and-motivation-mobile-ip-概述历史与动机)
    - [The Problem with Mobile Nodes in TCP/IP / TCP/IP 中移动节点面临的问题](#the-problem-with-mobile-nodes-in-tcpip-tcpip-中移动节点面临的问题)
    - [The Solution: Mobile IP / 解决方案：Mobile IP](#the-solution-mobile-ip-解决方案mobile-ip)
    - [Limitations of Mobile IP / Mobile IP 的局限性](#limitations-of-mobile-ip-mobile-ip-的局限性)
  - [Mobile IP Concepts and General Operation / Mobile IP 概念与一般工作机制](#mobile-ip-concepts-and-general-operation-mobile-ip-概念与一般工作机制)
    - [Mobile IP Device Roles / Mobile IP 设备角色](#mobile-ip-device-roles-mobile-ip-设备角色)
    - [Mobile IP Functions / Mobile IP 功能](#mobile-ip-functions-mobile-ip-功能)
  - [Mobile IP Addressing: Home and Care-Of Addresses / Mobile IP 寻址：归属地址与转交地址](#mobile-ip-addressing-home-and-care-of-addresses-mobile-ip-寻址归属地址与转交地址)
    - [Foreign Agent Care-Of Address / 外地代理转交地址](#foreign-agent-care-of-address-外地代理转交地址)
    - [Co-Located Care-Of Address / 同址转交地址](#co-located-care-of-address-同址转交地址)
    - [Advantages and Disadvantages of the Care-Of Address Types / 两种转交地址类型的优缺点](#advantages-and-disadvantages-of-the-care-of-address-types-两种转交地址类型的优缺点)
  - [Mobile IP Agent Discovery / Mobile IP 代理发现](#mobile-ip-agent-discovery-mobile-ip-代理发现)
    - [Agent Discovery Process / 代理发现过程](#agent-discovery-process-代理发现过程)
    - [Agent Advertisement and Agent Solicitation Messages / 代理通告与代理请求消息](#agent-advertisement-and-agent-solicitation-messages-代理通告与代理请求消息)
    - [Agent Solicitation Message Format / 代理请求消息格式](#agent-solicitation-message-format-代理请求消息格式)
    - [Agent Advertisement Message Format / 代理通告消息格式](#agent-advertisement-message-format-代理通告消息格式)
  - [Mobile IP Home Agent Registration and Registration Messages / 移动 IP 归属代理注册与注册消息](#mobile-ip-home-agent-registration-and-registration-messages-移动-ip-归属代理注册与注册消息)
    - [Mobile Node Registration Events / 移动节点注册事件](#mobile-node-registration-events-移动节点注册事件)
    - [Registration Request and Registration Reply Messages / 注册请求与注册应答消息](#registration-request-and-registration-reply-messages-注册请求与注册应答消息)
    - [Registration Process / 注册过程](#registration-process-注册过程)
    - [Registration Request Message Format / 注册请求消息格式](#registration-request-message-format-注册请求消息格式)
    - [Registration Reply Message Format / 注册应答消息格式](#registration-reply-message-format-注册应答消息格式)
  - [Mobile IP Data Encapsulation and Tunneling / 移动 IP 数据封装与隧道](#mobile-ip-data-encapsulation-and-tunneling-移动-ip-数据封装与隧道)
    - [Mobile IP Conventional Tunneling / 移动 IP 常规隧道](#mobile-ip-conventional-tunneling-移动-ip-常规隧道)
    - [Mobile IP Reverse Tunneling / 移动 IP 反向隧道](#mobile-ip-reverse-tunneling-移动-ip-反向隧道)
  - [Mobile IP and TCP/IP Address Resolution Protocol (ARP) Operation / 移动 IP 与 TCP/IP 地址解析协议（ARP）运行](#mobile-ip-and-tcpip-address-resolution-protocol-arp-operation-移动-ip-与-tcpip-地址解析协议arp运行)
  - [Mobile IP Efficiency Issues / 移动 IP 效率问题](#mobile-ip-efficiency-issues-移动-ip-效率问题)
  - [Mobile IP Security Considerations / 移动 IP 安全性考量](#mobile-ip-security-considerations-移动-ip-安全性考量)

### List of Figures / 插图目录

- Figure 28-1: IP Network Address Translation (NAT) terminology Hopefully this diagram will help you to better understand the whole “inside/outside/local/global” thing. / 图 28-1：IP 网络地址转换（NAT）术语——希望此图能帮助你更好地理解整个“内部/外部/本地/全局”概念。
- Figure 28-2: Operation of unidirectional (traditional/outbound) NAT. You can see the four steps in this process by following the steps in clockwise order. Translated addresses are shown in bold. Refer to Table 28-1 and Figure 28-1 for an explanation of the four address types. / 图 28-2：单向（传统/出站）NAT 的操作过程。按顺时针顺序即可看到该过程的四个步骤。经转换的地址以粗体显示。有关这四种地址类型的说明，请参阅表 28-1 和图 28-1。
- Figure 28-3: Operation of bidirectional (two-way/inbound) NAT. This figure is very similar to Figure 28-2, except that the transaction is in reverse, so start at the upper right and go counterclockwise. Translated addresses are shown in bold. Table 28-2 contains a complete explanation of the four steps. Refer to Figure 28-1 for an explanation of address types. / 图 28-3：双向（入站）NAT 的操作过程。此图与图 28-2 非常相似，区别在于事务方向相反，因此请从右上角开始按逆时针方向查看。经转换的地址以粗体显示。表 28-2 包含这四个步骤的完整说明。有关地址类型的说明，请参阅图 28-1。
- Figure 28-4: Operation of Port-Based (overloaded) NAT. This figure is very similar to Figure 28-4, except that the source and destination port numbers have been shown, since they are used in this type of NAT. Translated addresses and ports are in bold. Table 28-3 contains a complete explanation of the four steps in Port-Based NAT. Refer to Figure 28-1 for an explanation of address types. / 图 28-4：基于端口（过载）NAT 的操作过程。此图与图 28-4（原文如此，实指图 28-2）非常相似，区别在于标出了源端口号和目的端口号，因为这种 NAT 会使用它们。经转换的地址和端口以粗体显示。表 28-3 包含基于端口的 NAT 这四个步骤的完整说明。有关地址类型的说明，请参阅图 28-1。
- Figure 28-5: Operation of Overlapping NAT/Twice NAT. This figure is very similar to Figure 28-2, except that as you can see, the NAT router translates both source and destination addresses each time (shown in bold). Table 28-4 contains a complete explanation of the four steps in overlapping NAT. Refer to Figure 28-1 for an explanation of address types. / 图 28-5：重叠 NAT/双重 NAT 的操作过程。此图与图 28-2 非常相似，区别在于如图所示，NAT 路由器每次都会同时转换源地址和目的地址（以粗体显示）。表 28-4 包含重叠 NAT 这四个步骤的完整说明。有关地址类型的说明，请参阅图 28-1。
- Figure 29-1: Overview of IPsec protocols and components. IPsec consists of two core protocols, AH and ESP, and three supporting components. / 图 29-1：IPsec 协议与组件概述。IPsec 由两个核心协议（AH 和 ESP）和三个支持组件组成。
- Figure 29-2: IPsec bump in the stack (BITS) architecture. In this type of IPsec implementation, IPsec becomes a separate layer in the TCP/IP stack. It is implemented as software that sits below IP and adds security protection to datagrams created by the IP layer. / 图 29-2：IPsec 协议栈插入式（BITS）架构。在这种类型的 IPsec 实现中，IPsec 成为 TCP/IP 协议栈中的一个独立层。它以软件形式实现，位于 IP 层下方，为 IP 层创建的数据报添加安全保护。
- Figure 29-3: IPsec bump in the wire (BITW) architecture. In this IPsec architecture, IPsec is actually implemented in separate devices that sit between the devices that wish to communicate securely. These repackage insecure IP datagrams for transport over the public Internet. / 图 29-3：IPsec 线路插入式（BITW）架构。在这种 IPsec 架构中，IPsec 实际上是在位于希望进行安全通信的设备之间的独立设备中实现的。这些设备会重新打包不安全的 IP 数据报，以便通过公共互联网进行传输。
- Figure 29-4: IPsec transport mode operation. When IPsec operates in transport mode, it is integrated with IP and used to transport the upper layer (TCP/UDP) message directly. After processing, the datagram has just one IP header that contains the AH and ESP IPsec headers. Contrast this to tunnel mode, shown in Figure 29-5. / 图 29-4：IPsec 传输模式运行过程。当 IPsec 工作在传输模式下时，它与 IP 集成并用于直接传输上层（TCP/UDP）消息。经过处理后，数据报只有一个 IP 首部，其中包含 AH 和 ESP IPsec 首部。可将其与图 29-5 所示的隧道模式进行对比。
- Figure 29-5: IPsec tunnel mode operation. IPsec tunnel mode is so named because it represents an encapsulation of a complete IP datagram, thereby forming a virtual tunnel between IPsec-capable devices. The IP datagram is passed to IPsec, where a new IP header is created with the AH and ESP IPsec headers added. Contrast this to transport mode, shown in Figure 29-4. / 图 29-5：IPsec 隧道模式运行过程。IPsec 隧道模式之所以得名，是因为它代表了对完整 IP 数据报的封装，从而在支持 IPsec 的设备之间形成一条虚拟隧道。IP 数据报被传递给 IPsec，在那里创建一个新的 IP 首部并添加 AH 和 ESP IPsec 首部。可将其与图 29-4 所示的传输模式进行对比。
- Figure 29-6: IPv6 datagram format with IPsec Authentication Header (AH). This is an example of an IPv6 datagram with two extension headers that are linked using the standard IPv6 mechanism (see Figure 26-3 in Chapter 26). When AH is applied in transport mode, it is simply added as a new extension header (as shown in dark shading) that goes between the Routing extension header and the Destination Options header. In tunnel mode, the entire original datagram is encapsulated into a new IPv6 datagram that contains the AH header. In both cases, the Next Header fields are used to link each header one to the next. Note the use of Next Header value 41 in tunnel mode, which is the value for the encapsulated IPv6 datagram. / 图 29-6：带有 IPsec 认证报头（AH）的 IPv6 数据报格式。这是一个带有两个扩展报头的 IPv6 数据报示例，它们使用标准的 IPv6 机制链接在一起（参见第 26 章的图 26-3）。在传输模式下应用 AH 时，它只是作为新的扩展报头（如深色阴影所示）添加到路由扩展报头和目标选项报头之间。在隧道模式下，整个原始数据报被封装到一个包含 AH 报头的新 IPv6 数据报中。在这两种情况下，都使用“下一个报头”字段将各个报头依次链接起来。请注意隧道模式下使用了“下一个报头”值 41，这是被封装的 IPv6 数据报对应的协议值。
- Figure 29-7: IPv4 datagram format with IPsec AH. Here is an example of an IPv4 datagram; it may or may not contain IPv4 options (which are not distinct entities as they are in IPv6). In transport mode, the AH header is added between the IP header and the IP data; the Protocol field of the IP header points to it, while its Next Header field contains the IP header’s prior protocol value (in this case 6, for TCP). In tunnel mode, the IPv4 datagram is encapsulated into a new IPv4 datagram that includes the AH header. Note that in tunnel mode, the AH header uses the value 4 (which means IPv4) in its Next Header field. / 图 29-7：带有 IPsec AH 的 IPv4 数据报格式。这是一个 IPv4 数据报示例；它可能包含也可能不包含 IPv4 选项（在 IPv4 中，选项不像 IPv6 中那样是独立实体）。在传输模式下，AH 报头被添加在 IP 报头和 IP 数据之间；IP 报头的“协议”字段指向它，而它的“下一个报头”字段包含 IP 报头先前的协议值（本例中为 6，表示 TCP）。在隧道模式下，IPv4 数据报被封装到一个包含 AH 报头的新 IPv4 数据报中。请注意，在隧道模式下，AH 报头在其“下一个报头”字段中使用值 4（表示 IPv4）。
- Figure 29-8: IPsec Authentication Header (AH) format / 图 29-8：IPsec 认证报头（AH）格式
- Figure 29-9: IPv6 datagram format with IPsec ESP. Here is the same example of an IPv6 datagram with two extension headers that you saw in Figure 29-6. When ESP is applied in transport mode, the ESP Header field is added to the existing datagram as in AH, and the ESP Trailer and ESP Authentication Data fields are placed at the end. In tunnel mode, the ESP Header and Trailer fields bracket the entire encapsulated IPv6 datagram. Note the encryption and authentication coverage in each case, and also how the Next Header field points back into the datagram since it appears in the ESP Trailer. / 图 29-9：带有 IPsec ESP 的 IPv6 数据报格式。这里展示的是你在图 29-6 中看到的同一个带有两个扩展报头的 IPv6 数据报示例。在传输模式下应用 ESP 时，ESP 报头字段像 AH 一样添加到现有数据报中，而 ESP 报尾和 ESP 认证数据字段放置在末尾。在隧道模式下，ESP 报头和报尾字段将整个被封装的 IPv6 数据报包裹在中间。请注意每种情况下的加密和认证覆盖范围，以及由于“下一个报头”字段出现在 ESP 报尾中，它是如何回指数据报内部的。
- Figure 29-11: IPsec ESP format. Note that most of the fields and sections in this format are variable length. The exceptions are the SPI and Sequence Number fields, which are four bytes long, and the Pad Length and Next Header fields, which are one byte each. / 图 29-11：IPsec ESP 格式。请注意，该格式中的大多数字段和部分都是可变长度的。例外情况是 SPI 和序列号字段（各长 4 字节），以及填充长度和下一个报头字段（各长 1 字节）。
- Figure 30-1: The main problem with mobile devices on IP internetworks — In this example, a mobile device (the notebook PC) has been moved from its home network in London to another network in Tokyo. A remote client (upper left) decides to send a datagram to the mobile device. However, it has no idea the device has moved. Since it sends by using the mobile node’s home address, 71.13.204.20, its request is routed to the router responsible for that network, which is in London. The mobile device isn’t there, so the router can’t deliver it. Mobile IP solves this problem by giving mobile devices and routers the capability to forward datagrams from one location to another. / 图 30-1：IP 互联网络中移动设备的主要问题——在此示例中，移动设备（笔记本 PC）已从其位于伦敦的归属网络移动到东京的另一个网络。远程客户端（左上角）决定向该移动设备发送一个数据报，但它完全不知道设备已经移动。由于它使用的是移动节点的归属地址 71.13.204.20 进行发送，其请求被路由到负责该网络的路由器，即位于伦敦的路由器。由于移动设备不在那里，路由器无法交付该数据报。Mobile IP 通过赋予移动设备和路由器将数据报从一个位置转发到另一个位置的能力来解决这一问题。
- Figure 30-2: General operation of Mobile IP — This diagram is similar to Figure 30-1, except that it shows Mobile IP implemented. The mobile node’s home router serves as home agent, and the router in Tokyo serves as the foreign agent. The mobile has been assigned a temporary “care-of” address to use while in Tokyo (which in this case is a co-located care-of address, meaning that it is assigned directly to the mobile node. Figure 30-3 shows the same example using the other type of care-of address). In step 1, the remote client sends a datagram to the mobile using its home address, as in normal TCP/IP. It arrives in London as usual. In step 2, the home agent encapsulates that datagram in a new one and sends it to the mobile node in Tokyo. / 图 30-2：Mobile IP 的一般工作机制——此图与图 30-1 类似，不同之处在于它展示了已实现 Mobile IP 的情形。移动节点的归属路由器充当归属代理（home agent），东京的路由器充当外地代理（foreign agent）。移动节点在东京期间被分配了一个临时的“转交”地址（care-of address）（在本例中为同址转交地址，即直接分配给移动节点的地址；图 30-3 展示了使用另一种转交地址的相同示例）。在步骤 1 中，远程客户端像在常规 TCP/IP 中一样，使用移动节点的归属地址向其发送数据报，该数据报照常到达伦敦。在步骤 2 中，归属代理将该数据报封装到一个新的数据报中，并发送给位于东京的移动节点。
- Figure 30-3: Mobile IP operation with a foreign agent care-of address — This diagram is similar to Figure 30-2, except that instead of the mobile node having a co-located (distinct) IP address, here the mobile node is using a foreign agent care-of address. This means that the node’s care-of address is actually that of the foreign agent itself. Step 1 is the same as in Figure 30-2, but in step 2, the home agent forwards not to the mobile node directly, but to the foreign agent (since that router is the one whose IP address the mobile is using). In step 3, the foreign agent strips off the home agent’s packaging and delivers the original datagram to the mobile node. This is typically done using whatever layer 2 (LAN or WLAN) technology connects the mobile node and foreign agent. / 图 30-3：使用外地代理转交地址的 Mobile IP 工作机制——此图与图 30-2 类似，但移动节点不再拥有同址（独立的）IP 地址，而是使用外地代理转交地址。这意味着该节点的转交地址实际上就是外地代理本身的地址。步骤 1 与图 30-2 相同，但在步骤 2 中，归属代理不是直接转发给移动节点，而是转发给外地代理（因为移动节点使用的正是该路由器的 IP 地址）。在步骤 3 中，外地代理剥离归属代理添加的封装，并将原始数据报交付给移动节点。这通常通过连接移动节点与外地代理的任何第 2 层（LAN 或 WLAN）技术完成。
- Figure 30-4: Mobile IP Mobility Agent Advertisement Extension format — This extension appears after the normal fields of a Router Advertisement message, as shown in Chapter 33. / 图 30-4：Mobile IP 移动代理通告扩展格式——如第 33 章所示，该扩展紧接在路由器通告消息的常规字段之后。
- Figure 30-5: Mobile IP Prefix-Lengths Extension format. This extension appears after the normal fields of a Router Advertisement message, as shown in Chapter 33. / 图 30-5：移动 IP 前缀长度扩展格式。该扩展紧跟在路由器通告消息的常规字段之后，如第 33 章所示。
- Figure 30-6: Mobile IP Registration Request message format. This message is carried in the payload of a User Datagram Protocol (UDP) message, the headers of which are not shown. / 图 30-6：移动 IP 注册请求消息格式。该消息承载在用户数据报协议（UDP）消息的载荷中，图中未显示 UDP 头部。
- Figure 30-7: Mobile IP Registration Reply Message format. This message is carried in the payload of a UDP message, the headers of which are not shown. / 图 30-7：移动 IP 注册应答消息格式。该消息承载在 UDP 消息的载荷中，图中未显示 UDP 头部。
- Figure 30-8: Mobile IP encapsulation and tunneling. This example illustrates how a typical request/reply message exchange in Mobile IP results in a triangle of communication. In step 1, the mobile node sends a request to a remote server somewhere on the Internet. It uses its own home address as the source for this request, so in step 2, the reply goes back to the home agent. Step 3 consists of the home agent tunneling the reply back to the mobile node. / 图 30-8：移动 IP 封装与隧道。此示例说明了移动 IP 中典型的请求/应答消息交换如何形成三角通信路径。在步骤 1 中，移动节点向互联网上某处的远程服务器发送请求。由于它使用自己的归属地址作为该请求的源地址，因此在步骤 2 中，应答被发回归属代理。步骤 3 为归属代理通过隧道将应答传回给移动节点。
- Figure 30-9: ARP proxying by Mobile IP home agent. The home agent must take special steps to deal with transmissions from devices on the local network to the mobile node. In this example (using short hardware addresses for simplicity), the hardware address of the mobile node is 48 and the home agent is 63. A local client on the home network with hardware address 97 sends an ARP Request to find out the hardware address of the mobile node. The home agent responds on the mobile’s behalf, specifying not hardware address 48 but rather its own address: 63. The client will thus send to the home agent, which can then forward the data to the mobile node on the foreign network. / 图 30-9：移动 IP 归属代理的 ARP 代理机制。归属代理必须采取特殊步骤来处理本地网络设备向移动节点发送的传输。在此示例中（为简化起见使用短硬件地址），移动节点的硬件地址为 48，归属代理为 63。归属网络上硬件地址为 97 的本地客户端发送 ARP 请求以查找移动节点的硬件地址。归属代理代表移动节点作出应答，返回的不是硬件地址 48，而是它自己的地址 63。因此客户端会将数据发送给归属代理，再由其转发给外部网络上的移动节点。
- Figure 30-10: A Mobile IP inefficiency worst-case scenario. This diagram shows the worst possible case of Mobile IP inefficiency. When a device on the foreign network where the mobile is located tries to send data to the mobile device, the sender here, 210.4.79.11, uses the mobile node’s home address so that the transmission must be routed all the way back to London, and then forwarded back to Tokyo, even though the two devices might be sitting on the same desk! / 图 30-10：移动 IP 低效问题的最坏情况场景。此图展示了移动 IP 效率最低的最坏情形。当移动设备所在外部网络上的另一台设备试图向其发送数据时，这里的发送方 210.4.79.11 使用的是移动节点的归属地址，导致传输必须一路路由回伦敦，再转发回东京，尽管这两台设备可能就摆在同一张桌子上！

---
# Part II-5: IP-Related Feature Protocols / 第 II-5 部分：IP 相关特性协议

The previous two parts thoroughly explored versions 4 and 6 of the Internet Protocol (IP). IP is a very capable protocol that provides the functionality necessary to address, package, and deliver information on TCP/IP internetworks. However, IP was intentionally designed to be simple, without a lot of bells and whistles. To deal with special needs, a number of other protocols have been created to enhance or expand on IP’s capabilities. I call these IP-related feature protocols.

前两部分深入探讨了互联网协议（IP）的第 4 版和第 6 版。IP 是一个功能非常强大的协议，提供了在 TCP/IP 互联网络上进行寻址、打包和传递信息所需的各种功能。然而，IP 在设计之初就刻意保持简洁，没有加入过多花哨的附加功能。为了满足特殊需求，人们创建了许多其他协议来增强或扩展 IP 的能力。我将其称为 IP 相关特性协议。

This part contains three chapters that provide complete explanations of three of the more important IP-related feature protocols. The first chapter describes IP Network Address Translation (IP NAT or NAT), which allows private networks to be accessed on the Internet and IP addresses to be shared. The second chapter explores IP Security (IPsec), a set of subprotocols that allows IP datagrams to be authenticated and/or encrypted. The third chapter covers the Mobile IP protocol, which corrects some of the problems associated with using TCP/IP with mobile hosts.

本部分包含三章，对三个较为重要的 IP 相关特性协议进行完整说明。第一章介绍 IP 网络地址转换（IP NAT 或 NAT），它允许在互联网上访问私有网络并实现 IP 地址共享。第二章探讨 IP 安全（IPsec），这是一组子协议，用于对 IP 数据报进行身份认证和/或加密。第三章涵盖移动 IP（Mobile IP）协议，它解决了一些在移动主机上使用 TCP/IP 时相关的问题。

This part assumes that you have a good understanding of the operation of IP, discussed in Parts II-3 and II-4.

本部分假设你已经对第 II-3 部分和第 II-4 部分中讨论的 IP 运行机制有较好的理解。

# Chapter 28: IP Network Address Translation (NAT) Protocol / 第 28 章：IP 网络地址转换（NAT）协议

To help extend the life of the Internet Protocol version 4 (IPv4) addressing scheme while the newer IPv6 protocol is developed and deployed, other technologies have been developed. One of the most important of these is IP Network Address Translation (NAT). This technology allows a small number of public IP addresses to be shared by a large number of hosts using private addresses. This essential work-around allows the global Internet to actually have far more hosts on it than its address space would normally support. At the same time, it provides some security benefits by making hosts more difficult to address directly by foreign machines on the public Internet.

为了在较新的 IPv6 协议开发和部署期间延长第 4 版互联网协议（IPv4）寻址方案的使用寿命，人们开发了其他一些技术。其中最重要的技术之一就是 IP 网络地址转换（NAT）。这项技术允许大量使用私有地址的主机共享少量公有 IP 地址。这种至关重要的变通方案使全球互联网实际上能够容纳远超其地址空间通常所能支持的主机数量。与此同时，由于它使得公有互联网上的外部机器更难直接对内部主机进行寻址，因此还提供了一定的安全优势。

In this chapter, I provide a description of the concepts behind IP NAT and an explanation of operation of IP NAT types. I begin with an overview of the protocol and discussion of its advantages and disadvantages. I describe the address terminology that you need to know in order to understand how NAT functions and the differences between various translation techniques. I explain the way that address mappings are performed and the difference between static and dynamic address mapping.

在本章中，我将描述 IP NAT 背后的概念，并解释各种 IP NAT 类型的运行机制。我首先对该协议进行概述，并讨论其优缺点。接着介绍理解 NAT 工作方式以及各种转换技术之间差异所需的地址术语。然后说明地址映射的执行方式，以及静态地址映射与动态地址映射之间的区别。

I then explain the operation of the four main types of NAT: unidirectional, bidirectional, port-based, and overlapping. I conclude with a bit more information on compatibility issues associated with NAT.

随后，我将解释四种主要 NAT 类型的运行机制：单向、双向、基于端口以及重叠 NAT。最后，我将提供一些关于 NAT 兼容性问题的补充信息。

NAT was developed in large part to deal with the address shortage problem in IPv4, so it is associated and used with IPv4. It is possible to implement an IPv6-compatible version of NAT, but address translation isn’t nearly as important in IPv6, which was designed to give every TCP/IP device its own unique address. For this reason, in this chapter, I focus in on the use of NAT with IPv4.

NAT 在很大程度上是为了解决 IPv4 中的地址短缺问题而开发的，因此它与 IPv4 相关联并在 IPv4 中使用。虽然也可以实现兼容 IPv6 的 NAT 版本，但在 IPv6 中地址转换远没有那么重要，因为 IPv6 的设计初衷就是为每台 TCP/IP 设备分配自己唯一的地址。因此，在本章中，我将重点讨论 NAT 在 IPv4 中的使用。

> **[Note / 注意]** Incidentally, most people just call this technology Network Address Translation without the IP. However, this sounds to me rather generic, and since the version I’m discussing here is specific to IP, I prefer to make it clear that this is an IP feature. That said, for simplicity I often just say “NAT,” too, since that’s shorter. I should also point out that there are quite a few people who don’t consider NAT to be a protocol in the strictest sense of the word.
>
> 顺便提一下，大多数人只称这项技术为“网络地址转换”，而不加“IP”。不过，在我看来这样听起来过于宽泛，而且由于我在这里讨论的版本是专门针对 IP 的，我更倾向于明确指出这是一项 IP 特性。尽管如此，为了简便起见，我也常常直接说“NAT”，因为更简短。我还需要指出，有相当多的人从严格意义上并不认为 NAT 是一种协议。

## IP NAT Overview / IP NAT 概述

The decision to make IP addresses only 32 bits long as part of the original design of IP led to a serious problem when the Internet exploded in popularity beyond anyone’s expectations: the exhaustion of the address space. Classless addressing helped make better use of the address space, and IPv6 was created to ensure that we will never run out of addresses again. However, classless addressing has only slowed the consumption of the IPv4 address space, and IPv6 has taken years to develop and will require years more to deploy.

在 IP 的最初设计中，将 IP 地址长度定为仅 32 位的决定，在互联网的普及程度超出所有人预期而爆炸式增长时，导致了一个严重的问题：地址空间枯竭。无类别寻址帮助更有效地利用了地址空间，而 IPv6 的创建则是为了确保我们再也不会耗尽地址。然而，无类别寻址只是减缓了 IPv4 地址空间的消耗速度，而 IPv6 花了多年时间开发，并且还需要更多年才能完成部署。

The shortage of IP addresses promised to grow critical by the end of the 1990s unless some sort of solution was implemented until the transition to IPv6 was completed. Creative engineers on the Internet Engineering Task Force (IETF) were up to the challenge. They created a technique that would not only forestall the depletion of the address space, but could also be used to address the following two other growing issues in the mid- to late 1990s:

除非在向 IPv6 过渡完成之前实施某种解决方案，否则 IP 地址短缺问题在 20 世纪 90 年代末势必变得极为严峻。互联网工程任务组（IETF）中富有创造力的工程师们迎接了这一挑战。他们创建了一项技术，不仅能够延缓地址空间的耗尽，还可以用来应对 20 世纪 90 年代中后期日益突出的另外两个问题：

- **Increasing Cost of IP Addresses** As any resource grows scarce, it becomes more expensive. Even when IP addresses were available, it cost more to get a larger number from a service provider than a smaller number. It was desirable to conserve them not only for the sake of the Internet as a whole, but to save money.

  **IP 地址成本不断上升** 正如任何资源随着稀缺而变得更昂贵一样，即使在还有 IP 地址可分配的时候，从服务提供商那里获取大量地址的成本也高于少量地址。节约 IP 地址不仅是为了整个互联网的利益，也是为了节省资金。

- **Growing Concerns over Security** As Internet use increased in the 1990s, more bad guys started using the network also. The more machines a company had directly connected to the Internet, the greater their potential exposure to security risks.

  **对安全性的担忧日益加剧** 随着 20 世纪 90 年代互联网使用量的增加，越来越多的不法分子也开始利用网络。一家公司直接连接到互联网的机器越多，其面临的潜在安全风险就越大。

One solution to these problems was to set up a system whereby a company’s network was not connected directly to the Internet, but rather indirectly. Setting up a network this way is possible due to the following important characteristics of how most organizations use the Internet:

解决这些问题的一种方法是建立这样一种系统：公司的网络不是直接连接到互联网，而是间接连接。能够以这种方式构建网络，得益于大多数组织使用互联网时的以下重要特征：

- **Most Hosts Are Client Devices** The Internet is client/server based, and the majority of hosts are clients. Client devices generally don’t need to be made publicly accessible. For example, when using your local PC to access the World Wide Web, you issue requests to servers and they respond back, but servers don’t have any reason to try to initiate contact with you. Clients, not servers, begin most correspondence, by definition.

  **大多数主机是客户端设备** 互联网基于客户端/服务器架构，绝大多数主机都是客户端。客户端设备通常不需要对外公开访问。例如，当你使用本地 PC 访问万维网（World Wide Web）时，你向服务器发出请求，服务器随后作出响应，但服务器没有任何理由主动尝试与你建立联系。按定义，大多数通信都是由客户端而非服务器发起的。

- **Few Hosts Access the Internet Simultaneously** When you have a large number of hosts that are connected to the Internet on the same network, usually only a small number of those hosts are trying to access the Internet at any given time. It isn’t necessary to assume they will all need to access servers at once. Even while you actively browse the Web, you pause for a number of seconds to read information from time to time; you are only accessing the web server for the time it takes to perform a transaction.

  **同时访问互联网的主机很少** 当同一网络上有大量主机连接到互联网时，在任意给定时刻通常只有一小部分主机正在尝试访问互联网。没有必要假设它们会全部同时需要访问服务器。即使在你积极浏览网页时，你也会时不时停顿几秒钟来阅读信息；你只有在执行一次事务的那段时间内才访问 Web 服务器。

- **Internet Communications Are Routed** Communications between an organization’s network and the Internet go through a router, which acts as a control point for traffic flows.

  **互联网通信经过路由** 组织网络与互联网之间的通信都要经过一台路由器，该路由器充当流量传输的控制点。

The best way to explain why these attributes matter is to draw an analogy to how telephones are used an organization, because many of the same attributes apply there. Most of the telephones in a typical organization are used to let employees make calls out. Usually there is no need to have any way to call employees directly; instead, one system or person can handle all incoming calls. Only a few employees are ever making a call to the outside world at any given time. And all calls are routed through a central point that manages the telephone system.

解释这些属性为何重要，最好的方法是类比组织中电话的使用方式，因为其中许多属性是相通的。典型组织中的大多数电话都是供员工对外拨打的。通常不需要有直接拨给员工的途径；相反，一个系统或一个人就可以处理所有来电。在任意给定时刻，通常只有少数员工正在向外界打电话。而且所有通话都通过管理电话系统的中心节点进行路由。

For these reasons, to save money, organizations don’t run separate public telephone lines to every employee’s desk. Instead, they set up a telephone system whereby each employee gets an extension, which is basically a local telephone number valid only within the organization. A small number of outside lines is made available in a pool for employees to share, and the telephone system matches the inside extensions to the outside lines as needed. A voice mail system and human receptionist handle the routing of calls into the organization. (Yes, of course some companies have a direct mapping between extension numbers and real telephone numbers.)

出于这些原因，为了节省资金，组织不会为每位员工的办公桌单独拉一条公用电话线。相反，他们建立了一套电话系统，为每位员工分配一个分机号，这本质上是一个仅在组织内部有效的本地电话号码。少量外线放在一个共享池中供员工共同使用，电话系统根据需要将内部分机与外线进行匹配。语音信箱系统和人工前台负责处理呼入组织的电话转接。（当然，有些公司的分机号和真实电话号码之间确实存在直接映射。）

A very similar technique can be used for connecting an organization’s computers to the Internet. In TCP/IP networks, this technology was first formalized in RFC 1631, “The IP Network Address Translator (NAT),” which was adopted in May 1994. The word translator refers to the device (router) that implements NAT. More commonly, the technology as a whole is called IP Network Address Translation (IP NAT or NAT).

将组织的计算机连接到互联网时，也可以使用非常类似的技术。在 TCP/IP 网络中，这项技术最初于 1994 年 5 月被采纳的 RFC 1631《The IP Network Address Translator (NAT)》（IP 网络地址转换器）中正式化。“转换器”（translator）一词指代实现 NAT 的设备（路由器）。更常见的是，这项技术整体上被称为 IP 网络地址转换（IP NAT 或 NAT）。

> **[Note / 注意]** The document status of RFC 1631 is informational. This means that, technically, IP NAT is not an official Internet standard.
>
> RFC 1631 的文档状态是信息性的（informational）。这意味着从技术上讲，IP NAT 并不是正式的互联网标准。

A basic implementation of NAT involves setting up an organization’s internal network using one of the private addressing ranges set aside for local IP networks. One or more public (Internet) addresses are also assigned to the organization as well, and one or more NAT-capable routers are installed between the local network and the public Internet. The public IP addresses are like outside lines in the telephone system, and the private addresses are like internal extensions.

NAT 的基本实现包括：使用为本地 IP 网络预留的私有地址范围之一来搭建组织内部网络。同时为组织分配一个或多个公有（互联网）地址，并在本地网络与公有互联网之间安装一台或多台支持 NAT 的路由器。公有 IP 地址就像电话系统中的外线，私有地址就像内部分机。

The NAT router plays the role of telephone system computer and receptionist. It maps internal extensions to outside lines as needed, and also handles “incoming calls” when required. It does this by not just routing IP datagrams, but also by modifying them as needed, thereby translating addresses in datagrams from the private network into public addresses for transmission on the Internet, and back again.

NAT 路由器扮演着电话系统计算机和前台接待员的角色。它根据需要将内部分机映射到外线，并在必要时处理“来电”。它实现这一点的途径不仅是对 IP 数据报进行路由，还在需要时修改数据报，从而将来自私有网络的数据报中的地址转换为用于在互联网上传输的公有地址，并在返回时再次转换回来。

> **[Key Concept / 核心概念]** IP Network Address Translation (IP NAT or NAT) is a technique that allows an organization to set up a network using private addresses, while still allowing for communication on the public Internet. A NAT-capable router translates private to public addresses and vice versa as needed. This allows a small number of public IP addresses to be shared among a large number of devices and provides other benefits as well, but it also has some drawbacks.
>
> IP 网络地址转换（IP NAT 或 NAT）是一种允许组织使用私有地址搭建网络、同时仍能与公有互联网通信的技术。支持 NAT 的路由器根据需要在私有地址和公有地址之间进行双向转换。这使得大量设备可以共享少量公有 IP 地址并带来其他好处，但也存在一些缺点。

Over time, newer versions of NAT have also been created. They solve other problems or provide additional capabilities. Port-Based NAT allows for the sharing of even more hosts on a limited number of IP addresses by letting two or more devices share one IP address at a time. So-called twice NAT helps with the implementation of virtual private networks (VPNs) by translating both source and destination addresses in both incoming and outgoing datagrams.

随着时间的推移，人们还创建了更新版本的 NAT，用于解决其他问题或提供额外功能。基于端口的 NAT（Port-Based NAT）通过允许两台或多台设备同时共享一个 IP 地址，使有限数量的 IP 地址能够支持更多主机共享。所谓的双向转换 NAT（twice NAT）通过在入站和出站数据报中同时转换源地址和目的地址，来协助实现虚拟专用网络（VPN）。

### Advantages of IP NAT / IP NAT 的优点

NAT is one of those technologies that has a long list of advantages and disadvantages. This means it can be extremely useful in a variety of scenarios, but also problematic in others. The main advantages are as follows:

NAT 属于那种优缺点都列得很长的技术。这意味着它在各种场景下可能非常有用，但在另一些场景下也可能带来问题。其主要优点如下：

- **Public IP Address Sharing** A large number of hosts can share a small number of public IP addresses. This saves money and also conserves IP address space.

  **公有 IP 地址共享** 大量主机可以共享少量公有 IP 地址。这不仅节省了资金，也节约了 IP 地址空间。

- **Easier Expansion** Since local network devices are privately addressed and a public IP address isn’t needed for each one, it is easy to add new clients to the local network.

  **更易于扩展** 由于本地网络设备使用私有地址，无需为每台设备配备公有 IP 地址，因此向本地网络添加新客户端非常容易。

- **Greater Local Control** Administrators get all the benefits of control that come with a private network, but can still connect to the Internet.

  **更强的本地控制能力** 管理员既能获得私有网络所带来的全部控制优势，又仍然能够连接到互联网。

- **Greater Flexibility in Internet Service Provider (ISP) Service** Changing the organization’s ISP is easier, because only the public addresses change. It isn’t necessary to renumber all the client machines on the network.

  **互联网服务提供商（ISP）服务方面具有更高的灵活性** 更换组织的 ISP 更加容易，因为只有公有地址发生变化，无需为网络上的所有客户端机器重新编址。

- **Increased Security** The NAT translation represents a level of indirection. Thus, it automatically creates a type of firewall between the organization’s network and the public Internet. It is more difficult for any client devices to be accessed directly by someone malicious because the clients don’t have publicly known IP addresses.

  **增强安全性** NAT 转换引入了一层间接性，因此自动在组织网络与公有互联网之间建立起一种防火墙。由于客户端没有公开已知的 IP 地址，恶意攻击者更难直接访问任何客户端设备。

- **(Mostly) Transparent** NAT implementation is mostly transparent, because the changes take place in one or perhaps a few routers. The dozens or hundreds of hosts themselves don’t need to be changed.

  **（基本）透明** NAT 的实现基本上是透明的，因为改动只发生在一台或少数几台路由器上。几十台或几百台主机本身无需进行修改。

### Disadvantages of IP NAT / IP NAT 的缺点

The previously listed advantages are all good reasons to use NAT, but there are drawbacks to the technique as well:

前面列出的优点都是使用 NAT 的充分理由，但这项技术同样存在缺点：

- **Complexity** NAT represents one more complexity in terms of setting up and managing the network. It also makes troubleshooting more confusing due to address substitutions.

  **复杂性** 在搭建和管理网络方面，NAT 增加了一层复杂性。同时，由于存在地址替换，故障排查也变得更加令人困惑。

- **Problems Due to Lack of Public Addresses** Certain functions won’t work properly due to lack of a real IP address in the client host machines.

  **缺少公有地址引发的问题** 由于客户端主机没有真实的公有 IP 地址，某些功能将无法正常工作。

- **Compatibility Problems with Certain Applications** I said earlier that NAT was only mostly transparent. There are, in fact, compatibility issues with certain applications that arise because NAT tinkers with the IP header fields in datagrams but not in the application data. This means tools like the File Transfer Protocol (FTP; see Chapter 72), which pass IP addresses and port numbers in commands, must be specially handled, and some applications may not work.

  **与某些应用程序的兼容性问题** 我之前说过 NAT 只是“基本”透明。事实上，由于 NAT 修改了数据报中的 IP 报头字段，却没有修改应用层数据中的内容，因此某些应用程序会出现兼容性问题。这意味着像文件传输协议（FTP；见第 72 章）这样在命令中传递 IP 地址和端口号的工具必须进行特殊处理，而且有些应用程序可能根本无法工作。

- **Problems with Security Protocols** Protocols like IPsec are designed to detect modifications to headers and commonly balk at the changes that NAT makes, since they cannot differentiate those changes from malicious datagram hacking. It is still possible to combine NAT and IPsec, but this becomes more complicated.

  **与安全协议的问题** 像 IPsec 这样的协议旨在检测报头的修改，通常会拒绝 NAT 所做的更改，因为它们无法区分这些更改与恶意的篡改行为。虽然仍然可以将 NAT 与 IPsec 结合使用，但这会变得更为复杂。

- **Poor Support for Client Access** The lack of a public IP address for each client is a double-edged sword; it protects against hackers trying to access a host, but it also makes it difficult for legitimate access to clients on the local network. Peer-to-peer applications are harder to set up, and something like an organizational website (accessed from the Internet as a whole) usually needs to be set up without NAT.

  **对客户端访问的支持较差** 每个客户端缺少公有 IP 地址是一把双刃剑：它虽然能防止黑客试图访问主机，但也使对本地网络客户端的合法访问变得困难。点对点（P2P）应用程序更难配置，而像组织网站这样（需要从整个互联网访问）的服务通常需要在不使用 NAT 的情况下部署。

- **Performance Reduction** Each time a datagram transitions between the private network and the Internet, an address translation is required. In addition, other work must be done as well, such as recalculating header checksums. Each individual translation takes little effort, but when you add it up, you are giving up some performance.

  **性能下降** 每当数据报在私有网络和互联网之间穿越时，都需要进行一次地址转换。此外，还必须完成其他工作，例如重新计算报头校验和。单次转换的开销很小，但累加起来就会损失一定的性能。

Some of these cancel out some of the benefits of certain items in the previous list. However, many organizations feel that the advantages outweigh the disadvantages, especially if they use the Internet in primarily a client/server fashion, as most do. For this reason, NAT has become quite popular. However, bear in mind that the main problem that led to NAT is lack of address space. IPv6 fixes this problem, while NAT merely finds a clever work-around for it. For this reason, many people consider NAT a kludge. Once IPv6 is deployed, it will no longer be needed, and some folks don’t like it even for IPv4. On the other hand, some feel its other benefits make it worthy of consideration even in IPv6.

其中一些缺点抵消了前面列表中的部分优点。不过，许多组织认为优点大于缺点，尤其是像大多数机构那样主要以客户端/服务器模式使用互联网时。正因为如此，NAT 变得相当流行。但请记住，导致 NAT 出现的主要问题是地址空间不足。IPv6 彻底解决了这个问题，而 NAT 只是为此找到了一个巧妙的变通方案。出于这个原因，许多人将 NAT 视为一种权宜之计（kludge）。一旦 IPv6 部署完成，就不再需要它了，甚至有些人连在 IPv4 中也不喜欢使用它。另一方面，也有人认为它的其他优点使其即便在 IPv6 中也值得考虑。

> **[Note / 注意]** A kludge (or kluge) is something that is used to address a problem in an inelegant way, like hammering a nail using the side of an adjustable wrench.
>
> 权宜之计（kludge 或 kluge）是指用不够优雅的方式解决问题的东西，就好比用活动扳手的侧面去砸钉子一样。

## IP NAT Address Terminology / IP NAT 地址术语

As its name clearly indicates, IP NAT is all about the translation of IP addresses. When datagrams pass between the private network of an organization and the public Internet, the NAT router changes one or more of the addresses in these datagrams. This translation means that every transaction in a NAT environment involves not just a source address and a destination address, but also potentially multiple addresses for each of the source and destination.

正如其名称清楚表明的那样，IP NAT 的核心就是 IP 地址的转换。当数据报在组织的私有网络与公有互联网之间传递时，NAT 路由器会更改这些数据报中的一个或多个地址。这种转换意味着在 NAT 环境中，每次通信不仅涉及一个源地址和一个目的地址，而且源和目的各自都可能对应多个地址。

In order to make clearer the explanation of how NAT operates, several special designations have been developed to refer to the different types of addresses that can be found in an IP datagram when NAT is used. Unfortunately, the terminology used for addressing in NAT can be confusing, because it’s hard to visualize what the differences are between the (often similar-sounding) names. However, without knowing what these addresses mean, a proper understanding of NAT operation is impossible.

为了更清晰地解释 NAT 的运行方式，人们制定了若干专用名称来指代使用 NAT 时 IP 数据报中可能出现的不同类型的地址。遗憾的是，NAT 寻址所使用的术语可能会让人感到困惑，因为很难直观地想象出这些（往往听起来很相似的）名称之间有什么区别。然而，如果不理解这些地址的含义，就不可能正确掌握 NAT 的工作机制。

The first way that addresses are differentiated is based on where the device is in the network that the address is referring to, as follows:

区分地址的第一种方式是根据该地址所指代的设备在网络中所处的位置，具体如下：

- **Inside Address** Any device on the organization’s private network that is using NAT is said to be on the inside network. Thus, any address that refers to a device on the local network in any form is called an inside address.

  **内部地址（Inside Address）** 组织私有网络上使用 NAT 的任何设备都被称为位于内部网络（inside network）中。因此，以任何形式指代本地网络上设备的地址都被称为内部地址。

- **Outside Address** The public Internet—that is, everything outside the local network—is considered the outside network. Any address that refers to a public Internet device is an outside address.

  **外部地址（Outside Address）** 公有互联网——即本地网络之外的一切——被视为外部网络（outside network）。指代公有互联网设备的任何地址都是外部地址。

> **[Key Concept / 核心概念]** In NAT, the terms inside and outside are used to identify the location of devices. Inside addresses refer to devices on the organization’s private network. Outside addresses refer to devices on the public Internet.
>
> 在 NAT 中，术语“内部（inside）”和“外部（outside）”用于标识设备的位置。内部地址指代组织私有网络上的设备；外部地址指代公有互联网上的设备。

An inside device always has an inside address; an outside device always has an outside address. However, there are two different ways of addressing either an inside or an outside device, depending on the part of the network in which the address appears in a datagram:

内部设备始终具有内部地址；外部设备始终具有外部地址。但是，无论是内部设备还是外部设备，都有两种不同的寻址方式，具体取决于该地址在数据报中出现在网络的哪一部分：

- **Local Address** This term describes an address that appears in a datagram on the inside network, whether it refers to an inside or outside address.

  **本地地址（Local Address）** 该术语描述出现在内部网络数据报中的地址，无论它指代的是内部设备还是外部设备。

- **Global Address** This term describes an address that appears in a datagram on the outside network, again whether it refers to an inside or outside address.

  **全局地址（Global Address）** 该术语描述出现在外部网络数据报中的地址，同样无论它指代的是内部设备还是外部设备。

> **[Key Concept / 核心概念]** In NAT, the terms local and global are used to indicate in what network a particular address appears. Local addresses are used on the organization’s private network (whether to refer to an inside device or an outside device). Global addresses are used on the public Internet (again, whether referring to an inside or outside device).
>
> 在 NAT 中，术语“本地（local）”和“全局（global）”用于指示特定地址出现在哪个网络中。本地地址用于组织的私有网络中（无论是引用内部设备还是外部设备）；全局地址用于公有互联网中（同样无论是引用内部设备还是外部设备）。

This is a bit confusing, so I will try to explain further. The NAT translating router has the job of interfacing the inside network to the outside network (the Internet). Inside devices need to be able to talk to outside devices and vice versa, but inside devices can use only addressing consistent with the local network-addressing scheme. Similarly, outside devices cannot use local addressing. Thus, both inside and outside devices can be referred to with local or global address versions. This yields four different specific address types:

这确实有点容易混淆，所以我试着进一步解释。NAT 转换路由器的任务是将内部网络与外部网络（互联网）连接起来。内部设备需要能够与外部设备通信，反之亦然，但内部设备只能使用符合本地网络寻址方案的地址。同样，外部设备也不能使用本地寻址。因此，内部设备和外部设备都可以用本地地址或全局地址版本来指代。这就产生了四种具体的地址类型：

- **Inside Local Address** An address of a device on the local network, expressed using its normal local device representation. So, for example, if you had a client on a network using the 10.0.0.0 private address block and assigned it address 10.0.0.207, this would be its inside local address.

  **内部本地地址（Inside Local Address）** 本地网络上设备的地址，使用其正常的本地设备表示形式来表达。例如，如果某客户端位于使用 10.0.0.0 私有地址块的网络中，并被分配了地址 10.0.0.207，那么这就是它的内部本地地址。

- **Inside Global Address** This is a global, publicly routable IP address that’s used to represent an inside device to the outside world. In a NAT configuration, inside global addresses are those real IP addresses assigned to an organization for use by the NAT router. Let’s say that device 10.0.0.207 wants to send an HTTP request to an Internet server located at address 204.51.16.12. It forms the datagram using 10.0.0.207 as the source address. However, if this datagram is sent out to the Internet as is, the server cannot reply back because 10.0.0.207 is not a publicly routable IP address. So the NAT router will translate 10.0.0.207 in the datagram into one of the organization’s registered IP addresses, let’s say, 194.54.21.10. This is the inside global address that corresponds to 10.0.0.207. It will be used as the destination when the server sends its HTTP response. Note that, in some situations, the inside local address and outside local address may be the same.

  **内部全局地址（Inside Global Address）** 这是一个全局的、可在公网路由的 IP 地址，用于向外部世界代表内部设备。在 NAT 配置中，内部全局地址就是分配给组织供 NAT 路由器使用的那些真实 IP 地址。假设设备 10.0.0.207 想要向位于地址 204.51.16.12 的互联网服务器发送 HTTP 请求。它使用 10.0.0.207 作为源地址构造数据报。但是，如果该数据报按原样发送到互联网，服务器将无法回复，因为 10.0.0.207 不是公网可路由的 IP 地址。因此，NAT 路由器会将数据报中的 10.0.0.207 转换为该组织注册的 IP 地址之一，比如 194.54.21.10。这就是与 10.0.0.207 相对应的内部全局地址。当服务器发送 HTTP 响应时，它将作为目的地址使用。请注意，在某些情况下，内部本地地址和外部本地地址可能相同。

- **Outside Global Address** An address of an external (public Internet) device as it is referred to on the global Internet. This is basically a regular, publicly registered address of a device on the Internet. In the previous example, 204.51.16.12 is an outside global address of a public server.

  **外部全局地址（Outside Global Address）** 外部（公有互联网）设备在全球互联网上被引用的地址。这基本上就是互联网上某台设备的常规公网注册地址。在前面的例子中，204.51.16.12 就是该公网服务器的外部全局地址。

- **Outside Local Address** An address of an external device as it is referred to by devices on the local network. In some situations, this may be identical to the outside global address of that outside device.

  **外部本地地址（Outside Local Address）** 外部设备被本地网络上的设备所引用时使用的地址。在某些情况下，它可能与该外部设备的外部全局地址相同。

Phew, it’s still confusing, isn’t it? Let’s try another way of looking at this. Of these four addresses, two types are the addresses as they are known natively by either an inside or outside device, while the other two are translated addresses. Here is a summary:

呼，是不是还是觉得有点绕？我们换一种角度来看。在这四种地址中，有两种是内部或外部设备原本就知晓的原生地址，而另外两种则是转换后的地址。总结如下：

- **Inside Device Designations** For an inside device, the inside local address is its normal, or native, address. The inside global address is a translated address used to represent the inside device on the outside network, when necessary.

  **内部设备标识** 对于内部设备来说，内部本地地址是其正常地址或原生地址；内部全局地址是在需要时用于在外部网络上代表该内部设备的转换后地址。

- **Outside Device Designations** For an outside device, the outside global address is its normal, or native, address. The outside local address is a translated address used to represent the outside device on the inside network, when necessary.

  **外部设备标识** 对于外部设备来说，外部全局地址是其正常地址或原生地址；外部本地地址是在需要时用于在内部网络上代表该外部设备的转换后地址。

So what NAT does then is translate the identity of either inside or outside devices from local representations to global representations and vice versa. Which addresses are changed and how will depend on the specific type of NAT employed. For example, in traditional NAT, inside devices refer to outside devices using their proper (global) representation, so the outside global and outside local addresses of these outside devices are the same.

因此，NAT 所做的就是将内部设备或外部设备的身份标识从本地表示转换为全局表示，反之亦然。具体更改哪些地址以及如何更改，取决于所采用的特定 NAT 类型。例如，在传统 NAT 中，内部设备使用外部设备恰当的（全局）表示形式来引用它们，因此这些外部设备的外部全局地址和外部本地地址是相同的。

> **[Key Concept / 核心概念]** A NAT router translates local addresses to global ones and vice versa. Thus, an inside local address is translated to an inside global address (and vice versa) and an outside local address is translated to an outside global address (and vice versa).
>
> NAT 路由器在本地地址和全局地址之间进行双向转换。因此，内部本地地址会被转换为内部全局地址（反之亦然），外部本地地址也会被转换为外部全局地址（反之亦然）。

And after all that, it’s still confusing! One of the big problems is that the words inside and local are somewhat synonymous, as are outside and global, yet they mean different things in NAT. And the typical paradox in trying to explain networking concepts rears its ugly head here again: I wanted to define these addresses to make describing NAT operation easier, but find myself wanting to use an example of NAT operation to clarify how the addresses are used.

说了这么多，可能还是让人困惑！其中一个大问题是，“内部（inside）”和“本地（local）”在某种程度上是同义词，“外部（outside）”和“全局（global）”也是如此，但在 NAT 中它们却代表不同的含义。解释网络概念时常见的悖论又在这里冒出来了：我原本想先定义这些地址，以便更容易描述 NAT 的运行机制，结果却发现自己想举一个 NAT 运行的例子来澄清这些地址是如何使用的。

Even after writing this material I find these terms confusing, so I created Figure 28-1, which shows this same terminology in graphical form and may be of some help. That diagram is also used as a template for the illustrations of each of the different types of NAT in the rest of this chapter. As you read about NAT operation, look back here if you want to double-check the meaning of address types. Don’t get discouraged if it takes a couple of times to get the addresses straight.

即使在写完这些内容之后，我仍然觉得这些术语容易混淆，所以我创建了图 28-1，以图形形式展示同一套术语，或许会有所帮助。该图也被用作本章其余部分中每种不同 NAT 类型图示的模板。在你阅读 NAT 运行机制时，如果想再次确认各种地址类型的含义，可以回头查看这张图。如果花了两三次才把这些地址理清楚，也不要气馁。

![Figure 28-1: IP Network Address Translation (NAT) terminology Hopefully this diagram will help you to better understand the whole “inside/outside/local/global” thing. / 图 28-1：IP 网络地址转换（NAT）术语——希望此图能帮助你更好地理解整个“内部/外部/本地/全局”概念。](images/fig_28_1.png)

## IP NAT Static and Dynamic Address Mappings / IP NAT 静态与动态地址映射

NAT allows you to connect a private (inside) network to a public (outside) network such as the Internet by using an address translation algorithm implemented in a router that connects the two. Each time a NAT router encounters an IP datagram that crosses the boundary between the two networks, it must translate addresses as appropriate. But how does it know what to translate and what to use for the translated address?

NAT 允许你通过在连接两个网络的路由器中实现地址转换算法，将私有（内部）网络连接到公有（外部）网络（例如互联网）。每当 NAT 路由器遇到跨越两个网络边界的 IP 数据报时，它都必须适当地转换地址。但是，它如何知道应该转换什么，以及使用什么地址作为转换后的地址呢？

The NAT software in the router must maintain a translation table to tell it how to operate. The translation table contains information that maps the inside local addresses of internal devices (their regular addresses) to inside global address representations (the special public addresses used for external communication). It may also contain mappings between outside global addresses and outside local addresses for inbound transactions, if appropriate.

路由器中的 NAT 软件必须维护一张转换表，以指示它如何运行。转换表中包含将内部设备的内部本地地址（它们的常规地址）映射到内部全局地址表示（用于外部通信的专用公有地址）的信息。在适当的情况下，它还可能包含用于入站通信的外部全局地址与外部本地地址之间的映射。

There are two basic ways that entries can be added to the NAT translation table: statically or dynamically.

向 NAT 转换表添加条目有两种基本方式：静态方式和动态方式。

### Static Mappings / 静态映射

A static mapping represents a permanent, fixed relationship defined between a global and a local representation of the address of either an inside or an outside device. For example, you can use a static translation if you want the internal device with an inside local address of 10.0.0.207 to always use the inside global address of 194.54.21.10. Whenever 10.0.0.207 initiates a transaction with the Internet, the NAT router will replace that address with 194.54.21.10.

静态映射表示在内部设备或外部设备的全局地址表示与本地地址表示之间定义的永久、固定关系。例如，如果你希望内部本地地址为 10.0.0.207 的内部设备始终使用内部全局地址 194.54.21.10，就可以使用静态转换。每当 10.0.0.207 向互联网发起通信时，NAT 路由器都会将该地址替换为 194.54.21.10。

### Dynamic Mappings / 动态映射

With dynamic mapping, global and local address representations are generated automatically by the NAT router, which is used as needed and then discarded. The most common way that this is employed is in allowing a pool of inside global addresses to be shared by a large number of inside devices.

使用动态映射时，全局和本地地址表示由 NAT 路由器自动生成，按需使用，用后即丢弃。这种方式最常见的用法是允许大量内部设备共享一个内部全局地址池。

For example, say you were using dynamic mapping with a pool of inside global addresses available from 194.54.21.1 through 194.54.21.20. When 10.0.0.207 sent a request to the Internet, it would not automatically have its source address replaced by 194.54.21.10. One of the 20 addresses in the pool would be chosen by the NAT router. The router would then watch for replies back using that address and translate them back to 10.0.0.207. When the session was completed, it would discard the entry to return the inside global address to the pool.

例如，假设你使用动态映射，并有一个包含 194.54.21.1 到 194.54.21.20 的可用内部全局地址池。当 10.0.0.207 向互联网发送请求时，它的源地址不会自动被替换为 194.54.21.10，而是由 NAT 路由器从地址池的 20 个地址中选择一个。随后路由器会监听使用该地址返回的响应，并将其转换回 10.0.0.207。当会话结束时，它会丢弃该条目，将内部全局地址归还到地址池中。

### Choosing Between Static and Dynamic Mapping / 在静态映射与动态映射之间进行选择

The trade-offs between static and dynamic NAT mappings are pretty much the same as they always are when the choice is between static and dynamic. For example, the same issues arises in Address Resolution Protocol (ARP) caching; see Chapter 13.

静态 NAT 映射与动态 NAT 映射之间的权衡，与通常在静态和动态之间做选择时几乎是一样的。例如，在地址解析协议（ARP）缓存中也会出现类似的问题；请参见第 13 章。

Static mappings are permanent and therefore ideal for devices that need to be always represented with the same public address on the outside network. They may also be used to allow inbound traffic to a particular device; that is, they can be used for transactions initiated on the public network that send to a special server on the inside network. However, they require manual setup and maintenance, and they don’t allow IP sharing on the internal network.

静态映射是永久性的，因此非常适合那些需要在外部网络上始终以相同公有地址呈现的设备。它们也可以用于允许入站流量到达特定设备；也就是说，可用于从公有网络发起、发送给内部网络中某台专用服务器的通信。然而，静态映射需要手动设置和维护，而且不允许内部网络共享 IP 地址。

Dynamic mapping is normally used for regular clients in order to facilitate public IP address sharing—a prime goal of most NAT implementations. It is more complicated than static mapping, but once you set it up, it’s automatic.

动态映射通常用于普通客户端，以便实现公有 IP 地址共享——这是大多数 NAT 实现的首要目标。它比静态映射更复杂，但一旦配置完成，就会自动运行。

It is possible to mix dynamic and static mapping on the same system, of course. You can designate certain devices that are statically mapped and let the rest use dynamic mapping. You just have to make sure that the static mappings don’t overlap with the pool used for dynamic assignment.

当然，也可以在同一系统上混合使用动态映射和静态映射。你可以指定某些设备采用静态映射，而让其余设备使用动态映射。只需确保静态映射使用的地址不与动态分配池中的地址重叠即可。

Incidentally, another way you can perform dynamic mapping of global and local addressing is through domain name resolution using the Domain Name System (DNS; see Chapter 52). This is particularly common when external devices access internal hosts using bidirectional NAT (inbound transactions). Since hosts on the public Internet know nothing about the organization’s private network, they issue a request for the DNS name of the device they want to access. This causes the generation of a NAT translation entry that maps the inside local public address of the host to an inside global address for use by those outside the network. See the description of bidirectional NAT later in this chapter for more details on how this works.

顺便说一下，另一种实现全局地址与本地地址动态映射的方法，是通过域名系统（DNS；见第 52 章）进行域名解析。这在外部设备使用双向 NAT 访问内部主机（入站通信）时尤为常见。由于公有互联网上的主机对组织的私有网络一无所知，它们会针对想要访问的设备的 DNS 名称发出解析请求。这会触发生成一条 NAT 转换条目，将该主机的内部本地地址映射到供网络外部使用的内部全局地址。关于这一机制如何运作的更多细节，请参阅本章后面的双向 NAT 说明。

## IP NAT Unidirectional (Traditional/Outbound) Operation / IP NAT 单向（传统/出站）操作

Now it’s time to get down to the nitty gritty of how it works. There are many different flavors of NAT, and four common ones are covered in this chapter. It makes sense to start by looking at the original variety of NAT described in RFC 1631. This is the simplest NAT method, and therefore the easiest one to explain.

现在是时候深入了解它的具体工作原理了。NAT 有许多不同的变体，本章将介绍其中四种常见的类型。从 RFC 1631 中描述的原始 NAT 类型入手是合理的，因为这是最简单的 NAT 方法，因而也是最容易解释的。

NAT was designed to allow hosts on a private network to share public IP addresses in accessing an Internet. Since most hosts are clients that initiate transactions, NAT was designed under the assumption that a client/server request/response communication would begin with a datagram sent from the inside network to the outside. For this reason, this first type of NAT is sometimes called unidirectional or outbound NAT. Since it is the oldest flavor, it is also now called traditional NAT to differentiate it from newer varieties.

NAT 的设计初衷是允许私有网络上的主机共享公有 IP 地址来访问互联网。由于大多数主机都是发起通信的客户端，NAT 在设计时假设客户端/服务器的请求/响应通信会以从内部网络发送到外部网络的数据报作为开始。因此，这第一种 NAT 有时被称为单向 NAT（unidirectional NAT）或出站 NAT（outbound NAT）。由于它是最古老的一种变体，现在也被称为传统 NAT（traditional NAT），以区别于更新的变体。

To show how unidirectional NAT works, I will use an example. Let’s assume the inside network has 250 hosts that use private (inside local) addresses from the 10.0.0.0/8 address range (which I selected because it has small numbers!). These hosts use dynamic NAT sharing a pool of 20 inside global addresses from 194.54.21.1 through 194.54.21.20.

为了说明单向 NAT 的工作原理，我将举一个例子。假设内部网络有 250 台主机，使用 10.0.0.0/8 地址范围内的私有（内部本地）地址（我选它是因为数字比较小！）。这些主机使用动态 NAT，共享一个由 194.54.21.1 到 194.54.21.20 共 20 个内部全局地址组成的地址池。

In this example, device 10.0.0.207 wants to access the World Wide Web server at public address 204.51.16.12. Table 28-1 shows the four basic steps that are involved in this (simplified) transaction. I did this in table form so I could show you explicitly what happens to the addresses in both the request datagram (in steps 1 and 2) and the response datagram (steps 3 and 4). I have also highlighted the translated address values for clarity, and provided Figure 28-2, which shows the process graphically.

在这个例子中，设备 10.0.0.207 想要访问位于公有地址 204.51.16.12 的万维网服务器。表 28-1 展示了这一（简化后的）通信所涉及的四个基本步骤。我采用表格形式，以便明确展示请求数据报（步骤 1 和步骤 2）以及响应数据报（步骤 3 和步骤 4）中地址发生的变化。为了清晰起见，我还突出显示了转换后的地址值，并提供了图 28-2 以图形方式展示这一过程。

![Table 28-1](images/table_28_1.png)

![Figure 28-2: Operation of unidirectional (traditional/outbound) NAT. You can see the four steps in this process by following the steps in clockwise order. Translated addresses are shown in bold. Refer to Table 28-1 and Figure 28-1 for an explanation of the four address types. / 图 28-2：单向（传统/出站）NAT 的操作过程。按顺时针顺序即可看到该过程的四个步骤。经转换的地址以粗体显示。有关这四种地址类型的说明，请参阅表 28-1 和图 28-1。](images/fig_28_2.png)

As you can see, this really isn’t rocket science, and it’s fairly easy to understand what is going on as soon as you get used to the terminology and concepts. In unidirectional NAT, the source address is translated on outgoing datagrams and the destination address is translated on incoming ones. Traditional NAT supports only this sort of outbound transaction, which is started by a device on the inside network. It cannot handle a device that sends a request to a private address on the public Internet.

如你所见，这其实并不深奥，只要熟悉了相关术语和概念，就很容易理解其中的原理。在单向 NAT 中，出站数据报的源地址会被转换，而入站数据报的目的地址会被转换。传统 NAT 仅支持这种由内部网络设备发起的出站事务。它无法处理从公共互联网向私有地址发送请求的情况。

> **[Key Concept / 核心概念]** In unidirectional (traditional) NAT, the NAT router translates the source address of an outgoing request from inside local to inside global form. It then transforms the destination address of the response from inside global to inside local. The outside local and outside global addresses are the same in both request and reply.
>
> 在单向（传统）NAT 中，NAT 路由器将出站请求的源地址从内部本地（inside local）形式转换为内部全局（inside global）形式，随后将响应的目的地址从内部全局形式转换为内部本地形式。在请求和应答中，外部本地（outside local）地址与外部全局（outside global）地址保持一致。

Also note that even though I am focusing on the changes that the NAT router makes to addresses, it also must make other changes to the datagram. Changing any field in the IP header means that the IP Header Checksum field will need to be recalculated. User Datagram Protocol (UDP) and Transmission Control Protocol (TCP) checksums need to be recalculated, and depending on the nature of the data in the datagram, other changes may also be required. I discuss these issues in the section on NAT compatibility issues, at the end of this chapter.

还需注意的是，尽管这里我重点讨论的是 NAT 路由器对地址所做的修改，但它还必须对数据报做出其他修改。修改 IP 报头中的任何字段，都意味着需要重新计算 IP 报头校验和（IP Header Checksum）字段。用户数据报协议（UDP）和传输控制协议（TCP）的校验和也需要重新计算；而且根据数据报中数据的性质，可能还需要进行其他修改。我将在本章末尾有关 NAT 兼容性问题的一节中讨论这些内容。

Incidentally, this simplified example assumes the existence of just one router between the private and public networks. It is possible to have more than one router between these networks. If this configuration is used, however, it is essential that they both use the same translation table. Otherwise, if Router R1 processes the request, but Router R2 receives the response, Router R2 won’t know how to translate back the destination address on the incoming datagram. This makes dynamic mapping extremely difficult: Routers would have to coordinate their address mappings.

顺便提一下，这个简化的示例假设私有网络和公共网络之间只有一台路由器。实际上，这两个网络之间也可以有多台路由器。不过，如果采用这种配置，两台路由器就必须使用同一张转换表。否则，如果路由器 R1 处理了请求，而路由器 R2 收到了响应，路由器 R2 将不知道如何把入站数据报中的目的地址转换回去。这使得动态映射变得极其困难：各台路由器必须相互协调它们的地址映射。

## IP NAT Bidirectional (Two-Way/Inbound) Operation / IP NAT 双向（入站）操作

Traditional NAT is designed to handle only outbound transactions; clients on the local network initiate requests and devices on the Internet and send back responses. However, in some circumstances, we may want to go in the opposite direction. That is, we may want to have a device on the outside network initiate a transaction with one on the inside. To permit this, we need a more capable type of NAT than the traditional version. This enhancement goes by various names, most commonly Bidirectional NAT, Two-Way NAT, and Inbound NAT. All of these convey the concept that this kind of NAT allows both the type of transaction you saw in the previous topic and also transactions initiated from the outside network.

传统 NAT 仅用于处理出站事务：本地网络上的客户端发起请求，互联网上的设备发回响应。然而，在某些情况下，我们可能希望反向进行。也就是说，我们可能希望让外部网络上的设备向内部网络上的设备发起事务。为此，我们需要一种比传统版本功能更强的 NAT。这种增强型 NAT 有多种名称，最常见的是双向 NAT（Bidirectional NAT、Two-Way NAT）和入站 NAT（Inbound NAT）。这些名称都表达了同一个概念：这种 NAT 既允许上一节介绍的出站事务，也允许从外部网络发起的事务。

Performing NAT on inbound transactions is more difficult than conventional outbound NAT. To understand why, remember that the network configuration when using NAT is inherently asymmetric: The inside network generally knows the IP addresses of outside devices, since they are public, but the outside network doesn’t know the private addresses of the inside network. Even if they did know them, they could never be specified as the target of an IP datagram initiated from outside since they are not routable—there would be no way to get them to the private network’s local router.

对入站事务执行 NAT 比传统的出站 NAT 更加困难。要理解其中的原因，请记住使用 NAT 时的网络配置本质上是不对称的：内部网络通常知道外部设备的 IP 地址（因为它们是公网地址），但外部网络不知道内部网络的私有地址。即使外部网络知道这些私有地址，也永远无法将它们指定为外部发起的 IP 数据报的目的地，因为私有地址不可路由——根本没有办法将它们送到私有网络的本地路由器。

Why does this matter? Well, consider the case of outbound NAT from Device A on the inside network to Device B on the outside. The local client, A, always starts the transaction, so Device A’s NAT router is able to create a mapping between Device A’s inside local and inside global address during the request. Device B is the recipient of the already-translated datagram, so the fact that Device A is using NAT is hidden. Device B responds back, and the NAT router does the reverse translation without Device B ever even knowing NAT was used for Device A.

为什么这很重要呢？不妨考虑从内部网络的设备 A 向外部网络的设备 B 发起出站 NAT 的情形。本地客户端 A 总是事务的发起方，因此设备 A 的 NAT 路由器能够在请求过程中建立设备 A 的内部本地地址与内部全局地址之间的映射。设备 B 接收到的已经是经过转换的数据报，因此设备 A 使用 NAT 的事实对它来说是隐藏的。设备 B 发回响应，NAT 路由器执行反向转换，而设备 B 甚至从未意识到设备 A 使用了 NAT。

Now let’s look at the inbound case. Here, Device B is trying to send to Device A, which is using NAT. Device B can’t send to Device A’s private (inside local) address. It needs Device A’s inside global address in order to start the ball rolling. However, Device A’s NAT router isn’t proximate to Device B. In fact, Device B probably doesn’t even know the identity of Device A’s NAT router!

现在来看看入站的情形。在这里，设备 B 试图向使用 NAT 的设备 A 发送数据。设备 B 无法向设备 A 的私有（内部本地）地址发送数据，它需要设备 A 的内部全局地址才能启动通信。然而，设备 A 的 NAT 路由器并不靠近设备 B。事实上，设备 B 甚至很可能根本不知道设备 A 的 NAT 路由器是什么！

This leaves only two methods. One is to use static mapping for devices like servers on the inside network that need to be accessed from the outside. When static mapping is employed, the global address of the device that is using the static mapping will be publicly known, which solves the “where do I send my request to” problem.

这就只剩下两种方法。一种是对内部网络上需要从外部访问的设备（例如服务器）使用静态映射。采用静态映射时，使用该静态映射的设备的全局地址将是公开已知的，从而解决了“我应该把请求发送到哪里”的问题。

The other solution is to make use of DNS. As explained in detail in the section on DNS (see Part III-1), this protocol allows requests to be sent as names instead of IP addresses. The DNS server translates these names to their corresponding addresses. It is possible to integrate DNS and NAT so they work together. This process is described in RFC 2694, “DNS Extensions to Network Address Translators (DNS_ALG).”

另一种解决方案是利用 DNS。正如 DNS 相关章节（见第 III-1 部分）中详细说明的那样，该协议允许以名称而不是 IP 地址的形式发送请求，由 DNS 服务器将这些名称转换为对应的地址。可以将 DNS 与 NAT 集成起来协同工作。这一过程在 RFC 2694《网络地址转换器的 DNS 扩展（DNS_ALG）》中有详细描述。

In this technique, an outside device can make use of dynamic mapping. The basic process (highly simplified) is as follows:

在这种技术中，外部设备可以使用动态映射。其基本过程（高度简化）如下：

1. The outside device sends a DNS request using the name of the device on the inside network it wishes to reach. For example, it might be www.ilikenat.com.

   外部设备使用它希望访问的内部网络设备的名称发送 DNS 请求。例如，该名称可能是 www.ilikenat.com。

2. The DNS server for the internal network resolves the www.ilikenat.com name into an inside local address for the device that corresponds to this DNS entry.

   内部网络的 DNS 服务器将 www.ilikenat.com 名称解析为与该 DNS 记录对应的设备的内部本地地址。

3. The inside local address is passed to NAT and used to create a dynamic mapping between the inside local address of the server being accessed from the outside, and an inside global address. This mapping is put into the NAT router’s translation table.

   该内部本地地址被传递给 NAT，用于在从外部访问的服务器的内部本地地址与一个内部全局地址之间创建动态映射。此映射被写入 NAT 路由器的转换表中。

4. When the DNS server sends back the name resolution, it tells the outside device the inside global (public) address mapped in the previous step, not the inside local (private) address of the server being sought.

   当 DNS 服务器返回名称解析结果时，它告知外部设备的是上一步映射得到的内部全局（公网）地址，而不是目标服务器的内部本地（私有）地址。

Once the inside global address of the device on the inside network is known by the outside device, the transaction can begin. Let’s use the same example as in the previous section, but let’s reverse it so that the outside device 204.51.16.12 is initiating a request (and is thus now the client) to inside device 10.0.0.207 (which is the server). Let’s say that either static mapping or DNS has been used so that the outside device knows the inside global address of 10.0.0.207 is actually 194.54.21.6. Table 28-2 describes the transaction in detail, and it is illustrated Figure 28-3.

一旦外部设备知道了内部网络设备的内部全局地址，事务就可以开始了。让我们沿用上一节的示例，但将其方向反转：由外部设备 204.51.16.12（现在作为客户端）向内部设备 10.0.0.207（作为服务器）发起请求。假设已经通过静态映射或 DNS 让外部设备得知 10.0.0.207 的内部全局地址实际上是 194.54.21.6。表 28-2 详细描述了该事务，图 28-3 对其进行了说明。

![Figure 28-3: Operation of bidirectional (two-way/inbound) NAT. This figure is very similar to Figure 28-2, except that the transaction is in reverse, so start at the upper right and go counterclockwise. Translated addresses are shown in bold. Table 28-2 contains a complete explanation of the four steps. Refer to Figure 28-1 for an explanation of address types. / 图 28-3：双向（入站）NAT 的操作过程。此图与图 28-2 非常相似，区别在于事务方向相反，因此请从右上角开始按逆时针方向查看。经转换的地址以粗体显示。表 28-2 包含这四个步骤的完整说明。有关地址类型的说明，请参阅图 28-1。](images/fig_28_3.png)

![Table 28-2](images/table_28_2.png)

As you can see, once the outside device knows the inside device’s inside global address, you’ll find that inbound NAT is very similar to outbound NAT. It just does the exact opposite translation. Instead of modifying the source address on the outbound request and the destination on the inbound response, the router changes the destination on the inbound request and the source on the outbound reply.

如你所见，一旦外部设备知道了内部设备的内部全局地址，就会发现入站 NAT 与出站 NAT 非常相似，它只是执行完全相反的转换。路由器不再是修改出站请求的源地址和入站响应的目的地址，而是修改入站请求的目的地址和出站应答的源地址。

> **[Key Concept / 核心概念]** In traditional NAT, a transaction must begin with a request from a client on the local network, but in bidirectional (two-way/inbound) NAT, it is possible for a device on the public Internet to access a local network server. This requires the use of either static mapping or DNS to provide to the outside client the address of the server on the inside network. Then the NAT transaction is pretty much the same as in the unidirectional case, except in reverse: The incoming request has its destination address changed from inside global to inside local; the response has its source changed from inside local to inside global.
>
> 在传统 NAT 中，事务必须由本地网络上的客户端发起请求；但在双向（入站）NAT 中，公共互联网上的设备也可以访问本地网络上的服务器。这需要使用静态映射或 DNS，向外部客户端提供内部网络服务器的地址。随后的 NAT 事务与单向情况基本相同，只是方向相反：入站请求的目的地址从内部全局地址转换为内部本地地址；响应的源地址从内部本地地址转换为内部全局地址。

## IP NAT Port-Based (Overloaded) Operation / IP NAT 基于端口（过载）操作

Both traditional NAT and bidirectional NAT work by swapping inside network and outside network addresses as needed in order to allow a private network to access a public one. For each transaction, there is a one-to-one mapping between the inside local address of a device on the private network and the inside global address that represents it on the public network. We can use dynamic address assignment to allow a large number of private hosts to share a small number of registered public addresses.

传统 NAT 和双向 NAT 都是根据需要交换内部网络和外部网络的地址，从而让私有网络能够访问公共网络。对于每个事务，私有网络设备的内部本地地址与它在公共网络上所对应的内部全局地址之间存在一对一映射。我们可以使用动态地址分配，让大量私有主机共享少量已注册的公网地址。

However, there is a potential snag here. Consider the earlier NAT example, where 250 hosts share 20 inside global (public) addresses. If 20 hosts already have transactions in progress, what happens when the 21st tries to access the Internet? There aren’t any inside global addresses available for it to use, so it won’t be able to.

然而，这里存在一个潜在的问题。考虑前面的 NAT 示例：250 台主机共享 20 个内部全局（公网）地址。如果已经有 20 台主机正在进行事务，那么当第 21 台主机试图访问互联网时会发生什么？由于已经没有可用的内部全局地址供其使用，它将无法访问。

Fortunately, there is a mechanism already built into TCP/IP that can help us alleviate this situation. The two TCP/IP transport layer protocols, TCP and UDP, both make use of additional addressing components called ports. The port number in a TCP or UDP message helps identify individual connections between two addresses. It is used to allow many different applications on a TCP/IP client and server to talk to each simultaneously, without interference. For example, you use this capability when you open multiple browser windows to access more than one web page on the same site at the same time. This sharing of IP addresses among many connections is called multiplexing. Chapter 43, which describes TCP and UDP ports, covers all of this in much more detail.

幸运的是，TCP/IP 内部已经内置了一种机制，可以帮助我们缓解这种情况。两种 TCP/IP 传输层协议——TCP 和 UDP——都使用了称为“端口（port）”的附加寻址组件。TCP 或 UDP 报文中的端口号用于标识两个地址之间的各个独立连接。它使得 TCP/IP 客户端和服务器上的许多不同应用程序能够同时相互通信而互不干扰。例如，当你打开多个浏览器窗口同时访问同一站点上的多个网页时，使用的就是这项功能。这种在多个连接之间共享 IP 地址的方式称为多路复用（multiplexing）。第 43 章介绍了 TCP 和 UDP 端口，对此有更详细的说明。

Now let’s come back to NAT. We are already translating IP addresses as we send datagrams between the public and private portions of the internetwork. What if we could also translate port numbers? Well, we can! The combination of an address and port uniquely identifies a connection. As a datagram passes from the private network to the public one, we can change not just the IP address, but also the port number in the TCP or UDP header. The datagram will be sent out with a different source address and port. The response will come back to this same address and port combination (called a socket) and can be translated back again.

现在让我们回到 NAT。当数据报在互联网的公共部分和私有部分之间传输时，我们已经在转换 IP 地址了。如果我们也能转换端口号呢？实际上，我们确实可以做到！地址与端口的组合可以唯一地标识一个连接。当数据报从私有网络传递到公共网络时，我们不仅能修改 IP 地址，还能修改 TCP 或 UDP 报头中的端口号。这样，数据报发出去时将带有不同的源地址和源端口。响应会返回到同一个地址和端口的组合（称为套接字，socket），然后再被转换回来。

This method goes by various names. Since it is a technique that can have multiple inside local addresses share a single inside global address, it is called overloading of an inside global address, or alternatively, just overloaded NAT. More elegant names that better indicate how the technique works include Port-Based NAT, Network Address Port Translation (NAPT), and Port Address Translation (PAT).

这种方法有多种名称。由于该技术可以让多个内部本地地址共享单个内部全局地址，因此被称为“内部全局地址过载（overloading of an inside global address）”，或者简称为过载 NAT（overloaded NAT）。更能准确反映其工作原理、也更规范的名称包括：基于端口的 NAT（Port-Based NAT）、网络地址端口转换（NAPT）以及端口地址转换（PAT）。

> **[Key Concept / 核心概念]** Port-Based or overloaded NAT is an enhancement of regular NAT that allows a large number of devices on a private network to simultaneously share a single inside global address by changing the port numbers used in TCP and UDP messages.
>
> 基于端口的 NAT（过载 NAT）是对常规 NAT 的增强，它通过修改 TCP 和 UDP 报文中所使用的端口号，允许私有网络上的大量设备同时共享单个内部全局地址。

Whatever its name, the use of ports in translation has tremendous advantages. It can allow all 250 hosts on the private network to use only 20 IP addresses—and potentially even fewer than that. In theory, you could even have all 250 share a single public IP address at once! You don’t want to share so many local hosts that you run out of port numbers, but there are thousands of port numbers to choose from.

无论叫什么名字，在转换中使用端口都具有巨大的优势。它可以让私有网络上的全部 250 台主机仅使用 20 个 IP 地址——甚至可能更少。从理论上讲，你甚至可以让所有 250 台主机同时共享单个公网 IP 地址！当然，你不会希望共享过多本地主机以致耗尽端口号，不过可供选择的端口号有数千个之多。

Port-Based NAT requires a router that is programmed to make the appropriate address and port mappings for datagrams as it transfers them between networks. The disadvantages of the method include this greater complexity, and also the potential for more compatibility issues (such as with applications like FTP), since you must now watch for port numbers at higher layers and not just IP addresses.

基于端口的 NAT 要求路由器经过专门编程，以便在网络之间转发数据报时执行适当的地址和端口映射。该方法的缺点包括更高的复杂性，以及可能引发更多兼容性问题（例如对于 FTP 这类应用程序），因为现在除了 IP 地址之外，还必须留意更高层中的端口号。

The operation of NAPT/PAT is very similar to the way regular NAT works, except that port numbers are also translated. For a traditional outbound transaction, the source port number is changed on the request at the same time that the source address is modified; the destination port number is modified on the response with the destination address.

NAPT/PAT 的操作方式与常规 NAT 非常相似，只是同时还会转换端口号。对于传统的出站事务，在修改请求的源地址的同时也会修改源端口号；在修改响应的目的地址的同时也会修改目的端口号。

Let’s consider again the example you looked at in the topic on traditional NAT, but this time in a PAT environment. Device 10.0.0.207 was one of 250 hosts on a private network accessing the World Wide Web server at 204.51.16.12. Let’s say that because PAT is being used, in order to save money, all 250 hosts are sharing a single inside global address, 194.54.21.7, instead of a pool of 20. The transaction would proceed as described in Table 28-3 and illustrated in Figure 28-4.

让我们再来看看传统 NAT 那一节中的示例，不过这次是在 PAT 环境下。设备 10.0.0.207 是私有网络上 250 台主机中的一台，正在访问位于 204.51.16.12 的万维网服务器。假设为了节省费用，由于使用了 PAT，所有 250 台主机共享单个内部全局地址 194.54.21.7，而不是一个包含 20 个地址的地址池。该事务的执行过程如表 28-3 所述，并在图 28-4 中给出图示。

> **[Key Concept / 核心概念]** In Port-Based NAT, the NAT router translates the source address and port of an outgoing request from inside local to inside global form. It then transforms the destination address and port of the response from inside global to inside local. The outside local and outside global addresses are the same in both request and reply.
>
> 在基于端口的 NAT 中，NAT 路由器将出站请求的源地址和源端口从内部本地形式转换为内部全局形式，随后将响应的目的地址和目的端口从内部全局形式转换为内部本地形式。在请求和应答中，外部本地地址与外部全局地址保持一致。

One other issue related to NAPT/PAT is worth mentioning: It assumes that all traffic uses either UDP or TCP at the transport layer. Although this is generally the case, it may not always be true. If there is no port number, port translation cannot be done and the method will not work.

还有另一个与 NAPT/PAT 相关的问题值得一提：它假设所有流量在传输层都使用 UDP 或 TCP。虽然通常确实如此，但并非总是如此。如果数据报中没有端口号，就无法进行端口转换，这种方法也就无法工作。

![Figure 28-4: Operation of Port-Based (overloaded) NAT. This figure is very similar to Figure 28-4, except that the source and destination port numbers have been shown, since they are used in this type of NAT. Translated addresses and ports are in bold. Table 28-3 contains a complete explanation of the four steps in Port-Based NAT. Refer to Figure 28-1 for an explanation of address types. / 图 28-4：基于端口（过载）NAT 的操作过程。此图与图 28-4（原文如此，实指图 28-2）非常相似，区别在于标出了源端口号和目的端口号，因为这种 NAT 会使用它们。经转换的地址和端口以粗体显示。表 28-3 包含基于端口的 NAT 这四个步骤的完整说明。有关地址类型的说明，请参阅图 28-1。](images/fig_28_4.png)

![Table 28-3](images/table_28_3.png)

## IP NAT Overlapping/Twice NAT Operation / IP NAT 重叠/双重 NAT 操作

All three of the versions of NAT discussed so far—traditional, bidirectional, and Port-Based—are normally used to connect a network using private, nonroutable addresses to the public Internet, which uses unique, registered, routable addresses. With these kinds of NAT, there will normally be no overlap between the address spaces of the inside and outside network, since the former are private and the latter are public. This enables the NAT router to be able to immediately distinguish inside addresses from outside addresses just by looking at them.

到目前为止讨论的所有三种 NAT 版本——传统 NAT、双向 NAT 和基于端口的 NAT——通常都用于将使用私有、不可路由地址的网络连接到使用唯一、已注册、可路由地址的公共互联网。在这些 NAT 类型中，内部网络和外部网络的地址空间通常不会重叠，因为前者是私有地址，后者是公网地址。这使得 NAT 路由器仅凭查看地址本身就能立即区分内部地址和外部地址。

In the examples you’ve seen so far, the inside addresses were all from the RFC 1918 block 10.0.0.0. These can’t be public Internet addresses, so the NAT router knew any address referenced by a request from the inside network within this range was a local reference within the inside network. Similarly, any addresses outside this range are easy to identify as belonging to the outside world.

在你目前看到的示例中，内部地址全都来自 RFC 1918 的 10.0.0.0 地址块。这些地址不可能是公共互联网地址，因此 NAT 路由器知道，来自内部网络的请求中所引用的该范围内的任何地址都是内部网络中的本地地址。同样，任何超出该范围的地址也很容易被识别为属于外部网络。

There are circumstances, however, in which there may indeed be an overlap between the addresses used for the inside network, and the addresses used for part of the outside network. Consider the following cases:

然而，在某些情况下，内部网络所使用的地址与外部网络某一部分所使用的地址之间确实可能存在重叠。请考虑以下几种情形：

- **Private Network–to–Private Network Connections:** The example network using 10.0.0.0 block addresses might want to connect to another network using the same method. This situation might occur if two corporations merged and happened to be using the same addressing scheme (and there aren’t that many private IP blocks, so this isn’t that uncommon).

  **私有网络到私有网络的连接：** 使用 10.0.0.0 地址块的示例网络可能希望连接到另一个采用相同地址方案的网络。如果两家公司合并，且恰巧使用了相同的编址方案（私有 IP 地址块本来就不多，所以这种情况并不罕见），就可能出现这种情形。

- **Invalid Assignment of Public Address Space to Private Network:** Some networks might have been set up, not by using a designated private address block, but rather by using a block containing valid Internet addresses. For example, suppose an administrator decided that the network he was setting up would never be connected to the Internet (ha!), and numbered the whole thing using 18.0.0.0 addresses, which belong to the Massachusetts Institute of Technology (MIT). Then later, this administrator’s shortsightedness would backfire when the network did indeed need to be connected to the Internet.

  **向私有网络无效分配公网地址空间：** 某些网络在搭建时可能没有使用指定的私有地址块，而是使用了一个包含有效互联网地址的地址块。例如，假设某位管理员认为他正在搭建的网络永远不会连接到互联网（哈！），于是使用属于麻省理工学院（MIT）的 18.0.0.0 地址给整个网络编了址。后来，当该网络确实需要接入互联网时，这位管理员的短视就会带来严重后果。

- **Stale Public Address Assignment:** Company A might have been using a particular address block for years that was reassigned or reallocated for whatever reason to Company B. Company A might not want to go through the hassle of renumbering its network, and would then keep its addresses, even while Company B started using them on the Internet.

  **过期的公网地址分配：** A 公司可能多年来一直在使用某个特定的地址块，而该地址块后来因某种原因被重新分配或划拨给了 B 公司。A 公司可能不想费事给整个网络重新编址，于是继续保留原有地址，而与此同时 B 公司也开始在互联网上使用这些地址。

What these situations all have in common is that the inside addresses used in the private network overlap with addresses on the public network. When a datagram is sent from within the local network, the NAT router can’t tell if the intended destination is within the inside network or the outside network. For example, if you want to connect host 10.0.0.207 in the private network to host 10.0.0.199 in a different network, and you put 10.0.0.199 in the destination of the datagram and send it, how does the router know if you mean 10.0.0.199 on your own local network or the remote one? For that matter, you might need to send a request to 10.0.0.207 in the other private network, your own address! Take the network that was numbered with MIT’s address block. How does the router know when a datagram is actually being sent to MIT as opposed to another device on the private network?

这些情况的共同点在于，私有网络中使用的内部地址与公共网络上的地址发生了重叠。当本地网络内部发出一个数据报时，NAT 路由器无法判断其预期目的地是在内部网络还是外部网络。例如，如果你想让私有网络中的主机 10.0.0.207 连接到另一个网络中的主机 10.0.0.199，并把 10.0.0.199 填入数据报的目的地址后发出去，路由器怎么知道你指的是自己本地网络上的 10.0.0.199 还是远程网络上的那个？更甚者，你可能还需要向另一个私有网络中的 10.0.0.207 发送请求——那正是你自己的地址！再看那个用 MIT 地址块编址的网络：路由器怎么知道某个数据报究竟是要发往 MIT，还是发往私有网络上的另一台设备？

The solution to this dilemma is to use a more sophisticated form of NAT. The other versions you have seen so far always translate either the source address or the destination address as a datagram passes from the inside network to the outside network or vice versa. To cope with overlapping addresses, we must translate both the source address and the destination address on each transition from the inside to the outside or the other direction. This technique is called overlapping NAT in reference to the problem it solves, or Twice NAT due to how it solves it. (Incidentally, despite the latter name, regular NAT is not called Once NAT.)

解决这一困境的方法是使用一种更复杂的 NAT 形式。到目前为止你看到的其他版本，在数据报从内部网络传往外部网络（或反向传输）时，总是只转换源地址或目的地址之一。为了应对重叠地址问题，我们必须在数据报每次从内部转到外部或从外部转到内部时，同时转换源地址和目的地址。这项技术根据它所解决的问题被称为重叠 NAT（overlapping NAT），又根据它的解决方式被称为双重 NAT（Twice NAT）。（顺便说一句，尽管有后者这个名字，常规 NAT 并不叫“单重 NAT”。）

Twice NAT functions by creating a set of mappings not only for the private network the NAT router serves, but also for the overlapping network (or networks) that conflict with the inside network’s address space. In order for this to function, Twice NAT relies on the use of DNS, just as does bidirectional NAT. This lets the inside network send requests to the overlapping network in a way that can be uniquely identified. Otherwise, the router can’t tell what overlapping network our inside network is trying to contact.

双重 NAT 的工作方式是：不仅为 NAT 路由器所服务的私有网络创建一组映射，还为与内部网络地址空间发生冲突的重叠网络（一个或多个）创建映射。为了正常运行，双重 NAT 与双向 NAT 一样也依赖于 DNS。这使得内部网络能够以可被唯一标识的方式向重叠网络发送请求。否则，路由器无法判断内部网络究竟试图联系哪个重叠网络。

Let’s try a new example. Suppose the network has been improperly numbered so that it is not in the 10.0.0.0 private block but in the 18.0.0.0 block used by MIT. A client on our private network, 18.0.0.18, wants to send a request to the server www.twicenat.mit.edu, which has the address 18.1.2.3 at MIT. The client can’t just make a datagram with 18.1.2.3 as the destination and send out, as the router will think it’s on the local network and not route it. Instead, 18.0.0.18 uses a combination of DNS and NAT to get the outside device address, as follows:

我们来看一个新示例。假设某个网络被错误地编址，没有使用 10.0.0.0 私有地址块，而是使用了 MIT 所用的 18.0.0.0 地址块。我们私有网络上的一个客户端 18.0.0.18 想要向服务器 www.twicenat.mit.edu 发送请求，该服务器在 MIT 的地址为 18.1.2.3。客户端不能直接构造一个以 18.1.2.3 为目的地址的数据报发出去，因为路由器会认为它在本地网络上而不会将其路由出去。相反，18.0.0.18 会结合使用 DNS 和 NAT 来获取外部设备的地址，步骤如下：

1. The client on the local network (18.0.0.18) sends a DNS request to get the address of www.twicenat.mit.edu.

   本地网络上的客户端（18.0.0.18）发送 DNS 请求，以获取 www.twicenat.mit.edu 的地址。

2. The (Twice-NAT compatible) NAT router serving the local network intercepts this DNS request. It then consults its tables to find a special mapping for this outside device. Let’s say that it is programmed to translate www.twicenat.mit.edu into the address 172.16.44.55. This is a private, nonroutable RFC 1918 address.

   服务于本地网络的（兼容双重 NAT 的）NAT 路由器拦截该 DNS 请求，随后查询其表项，为这台外部设备查找特殊映射。假设它被编程为将 www.twicenat.mit.edu 转换为地址 172.16.44.55。这是一个私有的、不可路由的 RFC 1918 地址。

3. The NAT router returns this value, 172.16.44.55, to the source client, which uses it for the destination.

   NAT 路由器将该值 172.16.44.55 返回给源客户端，客户端将其用作目的地址。

Once the client has the translated address, it initiates a transaction just as before. NAT will now perform translation of the inside devices and the outside devices as well. The outside device address must be translated because the inside device is using 172.16.44.55, which isn’t a valid address for the server it is trying to reach. The inside device address must still be translated as in regular NAT because 18.0.0.18 is not a valid public address for you. It may refer to a real machine in MIT and you aren’t supposed to be using it on the Internet!

一旦客户端获得了转换后的地址，它就会像以前一样发起事务。此时 NAT 将同时对内部设备和外部设备的地址执行转换。外部设备地址必须转换，因为内部设备使用的是 172.16.44.55，而这并不是它试图访问的服务器的有效地址。内部设备地址也必须像常规 NAT 中那样进行转换，因为 18.0.0.18 并不是你可以合法使用的公网地址——它可能指向 MIT 里一台真实存在的机器，你不应该在互联网上使用它！

Let’s say that you are still using the pool of 20 inside global addresses from 194.54.21.1 through 194.54.21.20 for inside addresses, and let’s further suppose that the NAT router chooses 194.54.21.12 for this particular exchange. The transaction sequence would be roughly as described in Table 28-4 and illustrated in Figure 28-5.

假设你仍然为内部地址使用从 194.54.21.1 到 194.54.21.20 的 20 个内部全局地址池，并且进一步假设 NAT 路由器为这一次通信选择了 194.54.21.12。那么该事务的顺序大致如表 28-4 所述，并在图 28-5 中给出图示。

Overlapping NAT is used in situations where both the source and destination addresses in a datagram are private addresses or otherwise cannot be used regularly on the public Internet. In this case, unlike with the other types of NAT, the NAT router translates both the source and destination addresses of incoming and outgoing datagrams. On outgoing messages, inside local addresses are changed to inside global and outside local to outside global; on incoming messages, inside global addresses are changed to inside local and outside global addresses are changed to outside local.

重叠 NAT 用于数据报中的源地址和目的地址均为私有地址，或因其他原因无法在公共互联网上正常使用的场景。在这种情况下，与其他类型的 NAT 不同，NAT 路由器会同时转换入站和出站数据报的源地址和目的地址。对于出站报文，内部本地地址被转换为内部全局地址，外部本地地址被转换为外部全局地址；对于入站报文，内部全局地址被转换为内部本地地址，外部全局地址被转换为外部本地地址。

![Table 28-4](images/table_28_4.png)

As you can see, in this example, the outside local and outside global addresses are different, unlike in the preceding NAT examples. Twice NAT can also handle an inbound transaction by watching for datagrams coming in from the Internet that overlap with the addresses used on the local network and doing double substitutions as required.

如你所见，在这个示例中，外部本地地址与外部全局地址是不同的，这与前面的 NAT 示例不同。双重 NAT 也可以处理入站事务，方法是监视从互联网传入的、与本地网络所用地址发生重叠的数据报，并根据需要执行双重替换。

## IP NAT Compatibility Issues and Special Handling Requirements / IP NAT 兼容性问题与特殊处理要求

In a perfect world NAT could be made transparent to the devices using it. We would like to be able to have a NAT router change IP addresses in request datagrams as they leave the network and change them back in responses that come back, and have none of the hosts be any wiser. Unfortunately, this isn’t a perfect world.

在理想世界中，NAT 可以对使用它的设备做到完全透明。我们希望 NAT 路由器能在请求数据报离开网络时修改其中的 IP 地址，并在响应返回时把地址改回来，而所有主机对此毫无察觉。遗憾的是，现实世界并不完美。

![Figure 28-5: Operation of Overlapping NAT/Twice NAT. This figure is very similar to Figure 28-2, except that as you can see, the NAT router translates both source and destination addresses each time (shown in bold). Table 28-4 contains a complete explanation of the four steps in overlapping NAT. Refer to Figure 28-1 for an explanation of address types. / 图 28-5：重叠 NAT/双重 NAT 的操作过程。此图与图 28-2 非常相似，区别在于如图所示，NAT 路由器每次都会同时转换源地址和目的地址（以粗体显示）。表 28-4 包含重叠 NAT 这四个步骤的完整说明。有关地址类型的说明，请参阅图 28-1。](images/fig_28_5.png)

It is not possible for NAT to be completely transparent to the devices that use it. There are potential compatibility problems that arise if NAT doesn’t perform certain functions. These functions go beyond simply swapping IP addresses and possibly port numbers in the IP header. The main problem is that even though IP addresses are supposedly the domain of IP, they are really used by other protocols as well, both at the network layer and in higher layers. When NAT changes the IP address in an IP datagram, it must often also change addresses in other places to make sure that the addresses in various headers and payloads still match.

NAT 不可能对使用它的设备做到完全透明。如果 NAT 不执行某些特定功能，就会产生潜在的兼容性问题。这些功能远远超出了简单地替换 IP 报头中的 IP 地址（以及可能还有端口号）。主要问题在于，尽管 IP 地址按理说属于 IP 协议的管辖范围，但无论是在网络层还是在更高层，其他协议实际上也都在使用它们。当 NAT 修改 IP 数据报中的 IP 地址时，它通常还必须修改其他地方的地址，以确保各个报头和载荷中的地址仍然相互匹配。

These compatibility issues require that even though NAT should theoretically work only at the level of IP at the network layer, in practical terms, NAT routers must be aware of many more protocols and perform special operations as required. Some are required for all datagrams that are translated; others only apply to certain datagrams and not others. And even when these techniques are added to NAT routers, some things still may not work properly in a NAT environment.

这些兼容性问题意味着，尽管从理论上讲 NAT 应该只在网络层的 IP 级别工作，但在实际操作中，NAT 路由器必须能够识别更多协议，并根据需要执行特殊操作。有些操作是所有被转换的数据报都必须进行的；另一些操作则只适用于特定数据报。而且，即使在 NAT 路由器中加入了这些技术，某些功能在 NAT 环境下仍然可能无法正常工作。

Let’s take a look at some of the main issues and requirements:

下面我们来看看其中的一些主要问题和要求：

- **TCP and UDP Checksum Recalculations:** Changing the IP addresses in the IP header means that the IP header checksum must be calculated. Since both UDP and TCP also have checksums, and these checksums are computed over a pseudo header that contains the IP source and destination address as well, they too, must be recalculated each time a translation is made.

  **TCP 和 UDP 校验和重新计算：** 修改 IP 报头中的 IP 地址意味着必须重新计算 IP 报头校验和。由于 UDP 和 TCP 也都有校验和，并且这些校验和是基于包含 IP 源地址和目的地址的伪报头（pseudo header）计算的，因此每次执行地址转换时，它们也必须重新计算。

- **ICMP Manipulations:** Since NAT works so intimately with IP headers, and since IP is closely related to its “assistant” protocol the Internet Control Management Protocol (ICMP; see Chapter 31), NAT must also look for certain ICMP messages and make changes to addresses contained within them. Many ICMP messages, such as Destination Unreachable and Parameter Problem, contain the original IP header of the datagram that lead to the ICMP message as data. Since NAT is translating addresses in IP headers, it must watch for these messages and translate addresses in included headers as required.

  **ICMP 处理：** 由于 NAT 与 IP 报头联系极其紧密，而 IP 又与其“助手”协议——互联网控制报文协议（ICMP，见第 31 章）——密切相关，因此 NAT 还必须检查特定的 ICMP 报文，并修改其中包含的地址。许多 ICMP 报文（如“目的不可达”和“参数问题”）会在其数据部分包含触发该 ICMP 报文的原始数据报的 IP 报头。既然 NAT 在转换 IP 报头中的地址，它就必须监视这些报文，并根据需要转换其中所附带的报头里的地址。

- **Applications That Embed IP Addresses:** A number of TCP/IP applications embed IP addresses within the actual application data payload. The most notorious example of this is FTP, which actually sends address and port assignments as text information in datagrams between devices during a connection. In order for NAT to support FTP, it must be specifically programmed with algorithms to look for this information and make changes as needed. The level of complication can go even beyond this. Consider what happens when an FTP message containing these text addresses or port numbers is fragmented. Part of the address that will be translated may be in two different IP datagrams and may be hard to recognize!

  **嵌入 IP 地址的应用程序：** 有许多 TCP/IP 应用程序会把 IP 地址直接嵌入到应用层数据载荷中。最臭名昭著的例子是 FTP，它在连接期间实际上会以文本信息的形式在设备之间的数据报中发送地址和端口分配信息。为了支持 FTP，NAT 必须专门编写算法来查找这些信息，并根据需要进行修改。复杂程度甚至还不止于此：想一想，当包含这些文本地址或端口号的 FTP 报文被分片时会发生什么？需要转换的那部分地址可能会落在两个不同的 IP 数据报中，从而变得难以识别！

- **Additional Issues with Port Translation:** When Port-Based NAT (PAT) is used, the previous issues that apply to addresses now apply to ports as well, making even more work for the router to perform.

  **端口转换带来的附加问题：** 当使用基于端口的 NAT（PAT）时，上述适用于地址的问题现在同样也适用于端口，这给路由器增加了更多的工作量。

- **Cascading Impact of Changes to Address or Port Numbers:** Take the example of an FTP datagram encoding an IP address that NAT must change. The address being substituted might require more characters than the original; in the first example, 10.0.0.207 (10 ASCII characters) is replaced by 194.54.21.11 (12 ASCII characters). Making this substitution changes the size of the payload! This means that TCP sequence numbers (see Chapter 46) also must be modified. In these situations, NAT itself is supposed to take care of any additional work that may be required.

  **地址或端口号修改的连锁影响：** 以包含需要 NAT 修改的 IP 地址编码的 FTP 数据报为例。用于替换的新地址可能比原地址需要更多字符；在第一个示例中，10.0.0.207（10 个 ASCII 字符）被替换为 194.54.21.11（12 个 ASCII 字符）。这种替换会改变载荷的大小！这意味着 TCP 序列号（见第 46 章）也必须随之修改。在这些情况下，NAT 本身应当负责处理由此引发的一切额外工作。

- **Problems with IPsec:** When IPsec is used in transport mode, both the Authentication Header (AH) and Encapsulating Security Payload (ESP) protocols use an integrity check that is based on the value of the entire payload. When NAT tries to update the TCP or UDP checksum in the IP datagram, this changes the value of data that the receiving device uses in performing the AH or ESP integrity check. The check will fail. Thus, NAT can’t be used in IPsec transport mode. It may still work in tunnel mode, but there can be complications here as well.

  **IPsec 带来的问题：** 当 IPsec 工作在传输模式（transport mode）下时，认证头（AH）和封装安全载荷（ESP）协议都会使用基于整个载荷值的完整性校验。当 NAT 试图更新 IP 数据报中的 TCP 或 UDP 校验和时，这会改变接收设备在执行 AH 或 ESP 完整性校验时所使用的数据值，从而导致校验失败。因此，NAT 无法在 IPsec 传输模式下使用。它在隧道模式（tunnel mode）下可能仍能工作，但同样会存在一些复杂问题。

Most NAT implementations do take at least some of the previous issues into account. Certainly, common applications like FTP are widely supported by NAT routers, or no one would want to use NAT. That said, there might be some applications that will not work over NAT. The fact that NAT really isn’t transparent and must do these extra sorts of “hacks” to other protocol headers and even payloads is a big part of the reason why many people refer to NAT as a kludge; elegant solutions don’t have so many special cases that need special handling.

大多数 NAT 实现确实至少考虑了上述问题中的一部分。当然，像 FTP 这样的常用应用程序得到了 NAT 路由器的广泛支持，否则也就没人愿意使用 NAT 了。话虽如此，仍可能有一些应用程序无法通过 NAT 正常工作。事实上，NAT 并非真正透明，而必须对其他协议的报头乃至载荷执行这些额外的“修补”操作——这正是许多人称 NAT 为“拼凑方案（kludge）”的重要原因；优雅的解决方案不会有如此之多需要特殊处理的特例。

# Chapter 29: IP Security (IPsec) Protocols / 第 29 章：IP 安全（IPsec）协议

One of the weaknesses of the original Internet Protocol (IP) is that it lacks any sort of general-purpose mechanism for ensuring the authenticity and privacy of data as it is passed over the internetwork. Since IP datagrams must usually be routed between two devices over unknown networks, any information in them is subject to being intercepted and even possibly changed. With the increased use of the Internet for critical applications, security enhancements were needed for IP. To this end, a set of protocols called IP Security or IPsec was developed.

原始网际协议（IP）的弱点之一，是它缺乏任何通用的机制来确保数据在互联网络中传输时的真实性和私密性。由于 IP 数据报通常必须通过未知网络在两台设备之间进行路由转发，其中的任何信息都有可能被截获，甚至被篡改。随着互联网越来越多地用于关键应用，IP 亟需安全增强功能。为此，人们开发了一组称为 IP 安全（IP Security，简称 IPsec）的协议。

In this chapter, I provide a brief description of IPsec concepts and protocols. I begin with an overview of IPsec, including a discussion of the history of the technology and a definition of the standards. I describe the main components and protocols of the IPsec suite and its different architectures and methods for implementation. I then move to actually discussing how IPsec works, beginning with a description of the two IPsec modes (transport and tunnel) and how they differ. I describe security associations and related constructs such as the Security Parameter Index (SPI). The last three topics cover the three main IPsec protocols: IPsec Authentication Header (AH), IPsec Encapsulating Security Payload (ESP), and the IPsec Internet Key Exchange (IKE).

在本章中，我将简要介绍 IPsec 的概念与协议。我先对 IPsec 进行概述，包括讨论该技术的历史以及相关标准的定义。接着介绍 IPsec 协议族的主要组件和协议，以及其不同的架构与实现方法。随后我将实际讨论 IPsec 的工作原理，首先说明 IPsec 的两种模式（传输模式和隧道模式）及其区别。我将介绍安全关联以及安全参数索引（SPI）等相关结构。最后三个主题将涵盖 IPsec 的三个主要协议：IPsec 认证头（AH）、IPsec 封装安全载荷（ESP）和 IPsec 因特网密钥交换（IKE）。

> **[Note / 注意]** IPsec was initially developed with IPv6 in mind, but has been engineered to provide security for both IPv4 and IPv6 networks, and operation in both versions is similar. There are some differences in the datagram formats used for AH and ESP. These differences depend on whether you use IPsec in IPv4 or IPv6, because the two versions have different datagram formats and addressing. I highlight these differences where appropriate.
>
> IPsec 最初是针对 IPv6 开发的，但经过设计后可同时为 IPv4 和 IPv6 网络提供安全保护，且在两个版本中的运行方式相似。AH 和 ESP 所使用的数据报格式存在一些差异。这些差异取决于你在 IPv4 还是 IPv6 中使用 IPsec，因为这两个版本具有不同的数据报格式和寻址方式。我会在适当的地方重点指出这些差异。

## IPsec Overview, History, and Standards / IPsec 概述、历史与标准

The big problem with the original IP version (IPv4) is the pending exhaustion of its address space. This situation arose due to the rapid expansion of the Internet beyond anyone’s expectations when IPv4 was developed. This same mismatch between how the Internet was when IPv4 was created and how it is now has led to another major problem with IP: the lack of a definitive means of ensuring security on IP internetworks.

原始 IP 版本（IPv4）的一大问题是其地址空间面临枯竭。这种情况的产生，是因为互联网的迅猛扩张超出了 IPv4 开发时所有人的预期。IPv4 创建时的互联网状况与如今互联网现状之间的这种不匹配，还导致了 IP 的另一个重大问题：缺乏确保 IP 互联网络安全性的明确手段。

The security problem arose because 25 years ago, the Internet was tiny and relatively private. Today it is enormous and truly public. As the Internet has grown, the need for security has grown with it. Consider that TCP/IP and the early Internet precursors were developed as very small networks used by government researchers at the United States Defense Advanced Research Projects Agency (DARPA or ARPA). People who were well known and would generally have had security clearance controlled all the hardware. In such a network, you don’t need to build security into the protocols—you build it into the building! It’s easier to use locks and guards to ensure security than fancy encryption. The easiest way to keep someone from snooping or tampering with data on the network is simply to deny them access to the hosts that connect to the network.

安全问题之所以出现，是因为 25 年前互联网规模很小且相对封闭。而如今，它极其庞大且真正面向公众。随着互联网的发展，对安全性的需求也随之增长。试想一下，TCP/IP 以及早期的互联网前身是作为非常小型的网络开发出来的，供美国国防高级研究计划局（DARPA 或 ARPA）的政府研究人员使用。所有硬件都由彼此熟知且通常拥有安全许可的人员控制。在这样的网络中，你不需要把安全性构建到协议里——而是把它构建到大楼里！用门锁和警卫来确保安全，比使用花哨的加密技术要容易得多。防止他人窥探或篡改网络数据最简单的方法，就是直接禁止他们接触连接到该网络的主机。

This worked fine at first when there were only a few dozen machines on the Internet. And even when the Internet first started to grow, it was used pretty much only to connect together researchers and other networking professionals. New sites were added to the network slowly at first, and at least someone knew the identity of each new site added to the growing internetwork. However, as the Internet continued to increase in size and was eventually opened to the public, maintaining security of the network as a whole became impossible. Today, the “great unwashed masses” are on the Internet. Many routers—owned by “who knows” and administered by “who knows”—stand between you and most other devices you want to connect with. You cannot assume that the data you send or receive is secure.

最初互联网上只有几十台机器时，这种方法行之有效。甚至在互联网刚开始增长时，它也几乎仅用于连接研究人员和其他网络专业人员。新站点起初加入网络的速度很慢，至少总有人知道加入这个不断扩大的互联网络的每个新站点的身份。然而，随着互联网规模持续扩大并最终向公众开放，从整体上维护网络安全变得不可能。如今，普通大众（所谓“普罗大众”）都连上了互联网。在你和大多数想要连接的其他设备之间，隔着许多由“不知是谁”拥有并由“不知是谁”管理的路由器。你不能假设自己发送或接收的数据是安全的。

A number of methods have evolved over the years to address the need for security. Most of these are focused at the higher layers of the OSI protocol stack in order to compensate for IP’s lack of security. These solutions are valuable for certain situations, but they can’t be generalized easily because they are particular to various applications. For example, we can use Secure Sockets Layer (SSL) for certain applications like World Wide Web access or File Transfer Protocol (FTP), but there are dozens of applications that this type of security was never intended to work with.

多年来，为了满足安全需求，人们发展出了许多方法。为了弥补 IP 缺乏安全性的缺陷，这些方法大多集中在 OSI 协议栈的较高层。这些解决方案在特定情况下很有价值，但难以轻松推广，因为它们是针对特定应用的。例如，我们可以对万维网访问或文件传输协议（FTP）等某些应用使用安全套接层（SSL），但还有几十种应用在设计之初根本就没打算配合这类安全机制使用。

What was really needed was a solution to allow security at the IP level so all higher-layer protocols in TCP/IP could take advantage of it. When the decision was made to develop a new version of IP (IPv6), this was the golden opportunity to resolve not just the addressing problems in the older IPv4, but the lack of security as well. New security technology was developed with IPv6 in mind, but since IPv6 has taken years to develop and roll out, and the need for security is now, the solution was designed to be usable for both IPv4 and IPv6.

真正需要的是一种能够在 IP 层提供安全的解决方案，这样 TCP/IP 中的所有高层协议都可以利用它。当人们决定开发新版本的 IP（IPv6）时，这是一个绝佳的机会，不仅可以解决旧版 IPv4 的寻址问题，还可以解决安全性缺失的问题。新的安全技术是针对 IPv6 开发的，但由于 IPv6 的开发和推广耗费了数年时间，而对安全的需求迫在眉睫，因此该解决方案被设计为可同时用于 IPv4 和 IPv6。

The technology that brings secure communications to the IP is called IP Security, commonly abbreviated IPsec. The capitalization of this abbreviation is variable, so you’ll see IPSec and IPSEC.

为 IP 带来安全通信的技术称为 IP 安全（IP Security），通常缩写为 IPsec。该缩写的大小写形式不固定，因此你也会看到 IPSec 和 IPSEC 等写法。

### Overview of IPsec Services and Functions / IPsec 服务与功能概述

IPsec is not a single protocol, but rather a set of services and protocols that provide a complete security solution for an IP network. These services and protocols combine to provide various types of protection. Since IPsec works at the IP layer, it can provide these protections for any higher-layer TCP/IP application or protocol without the need for additional security methods, which is a major strength. Some of the kinds of protection services offered by IPsec include the following:

IPsec 并非单一协议，而是一组为 IP 网络提供完整安全解决方案的服务和协议。这些服务和协议结合在一起，提供各种类型的保护。由于 IPsec 工作在 IP 层，它无需额外的安全方法即可为任何高层的 TCP/IP 应用或协议提供这些保护，这是一个主要优势。IPsec 提供的一些保护服务包括以下内容：

- Encryption of user data for privacy

  对用户数据进行加密以确保私密性

- Authentication of the integrity of a message to ensure that it is not changed en route

  对消息完整性进行认证，以确保其在传输途中未被更改

- Protection against certain types of security attacks, such as replay attacks

  抵御某些类型的安全攻击，例如重放攻击

- The ability for devices to negotiate the security algorithms and keys required to meet their security needs

  使设备能够协商满足其安全需求所需的安全算法和密钥的能力

- Two security modes, tunnel and transport, to meet different network needs

  提供两种安全模式（隧道模式和传输模式），以满足不同的网络需求

> **[Key Concept / 核心概念]** IPsec is a contraction of IP Security, and it consists of a set of services and protocols that provide security to IP networks. It is defined by a sequence of several Internet standards.
>
> IPsec 是 IP Security（IP 安全）的缩写，它由一组为 IP 网络提供安全保护的服务和协议组成，并由一系列互联网标准进行定义。

### IPsec Standards / IPsec 标准

Since IPsec is actually a collection of techniques and protocols, it is not defined in a single Internet standard. Instead, a collection of RFCs defines the architecture, services, and specific protocols used in IPsec. Some of the most important of these are shown in Table 29-1, all of which were published in November 1998.

由于 IPsec 实际上是一组技术和协议的集合，因此它并不是在单一的互联网标准中定义的。相反，是一组 RFC 文档定义了 IPsec 中使用的架构、服务和具体协议。其中一些最重要的标准列于表 29-1 中，它们均于 1998 年 11 月发布。

![Table 29-1](images/table_29_1.png)
![Table 29-1 (continued)](images/table_29_1_cont.png)

Deployment of IPsec has only really started to take off in the last few years. A major use of the technology is in implementing virtual private networks (VPNs). It appears that the future is bright for IPsec, as more and more individuals and companies decide that they need to take advantage of the power of the Internet, while also protecting the security of the data they transport over it.

IPsec 的部署直到最近几年才真正开始起飞。该技术的一个主要用途是实现虚拟专用网络（VPN）。随着越来越多的个人和公司决定在利用互联网强大功能的同时，也必须保护通过互联网传输的数据的安全性，IPsec 的前景看起来十分光明。

## IPsec General Operation, Components, and Protocols / IPsec 的一般工作原理、组件与协议

IPsec isn’t the only difficult topic in this book, but it is definitely a subject that baffles many. Most discussions of it jump straight to describing the mechanisms and protocols, without providing a general description of what it does and how the pieces fit together. Well, I recognized that IPsec is important, and I don’t shy away from a challenge. Thus, here’s my attempt to provide a framework for understanding IPsec’s various bits and pieces.

IPsec 并不是本书中唯一难懂的主题，但它绝对是令许多人感到困惑的一个主题。大多数关于 IPsec 的讨论都会直接切入其机制和协议的描述，而没有先总体说明它是做什么的以及各个部分是如何协同工作的。好吧，我认识到 IPsec 非常重要，而且我从不畏惧挑战。因此，下面是我为理解 IPsec 的各个组成部分所构建的一个框架。

So what exactly does IPsec do, and how does it do it? In general terms, it provides security services at the IP layer for other TCP/IP protocols and applications to use. What this means is that IPsec provides the tools that devices on a TCP/IP network need in order to communicate securely. When two devices (either end-user hosts or intermediate devices such as routers or firewalls) want to engage in secure communications, they set up a secure path between themselves that may traverse across many insecure intermediate systems. To accomplish this, they must perform (at least) the following tasks:

那么，IPsec 究竟做什么，又是如何做到的呢？从总体上讲，它在 IP 层提供安全服务，供其他 TCP/IP 协议和应用使用。这意味着 IPsec 为 TCP/IP 网络上的设备提供了安全通信所需的工具。当两台设备（无论是最终用户主机，还是路由器、防火墙等中间设备）想要进行安全通信时，它们会在彼此之间建立一条安全路径，该路径可能会穿过许多不安全的中间系统。为了实现这一点，它们至少必须执行以下任务：

- They must agree on a set of security protocols to use so that each one sends data in a format the other can understand.

  它们必须就使用哪一组安全协议达成一致，以便双方都能以对方可以理解的格式发送数据。

- They must decide on a specific encryption algorithm to use in encoding data.

  它们必须决定用于对数据进行编码的具体加密算法。

- They must exchange keys that are used to “unlock” data that has been cryptographically encoded.

  它们必须交换用于“解锁”已加密编码数据的密钥。

- Once this background work is completed, each device must use the protocols, methods, and keys previously agreed upon to encode data and send it across the network.

  一旦这些背景工作完成，每台设备就必须使用事先商定的协议、方法和密钥来对数据进行编码，并通过网络发送出去。

### IPsec Core Protocols / IPsec 核心协议

To support these activities, a number of different components make up the total package known as IPsec, as shown in Figure 29-1. The two main pieces are a pair of technologies sometimes called the core protocols of IPsec, which actually do the work of encoding information to ensure security:

为了支持上述活动，如图 29-1 所示，若干不同的组件构成了称为 IPsec 的完整套件。其中两个主要部分是一对有时被称为 IPsec 核心协议的技术，它们实际负责对信息进行编码以确保安全：

**IPsec Authentication Header (AH)** This protocol provides authentication services for IPsec. It allows the recipient of a message to verify that the supposed originator of a message was actually the one that sent it. It also allows the recipient to verify that intermediate devices en route haven’t changed any of the data in the datagram. It also provides protection against so-called replay attacks, whereby a message is captured by an unauthorized user and resent.

**IPsec 认证头（AH）**：该协议为 IPsec 提供认证服务。它允许消息接收方验证声称的消息发起方是否确实是实际发送方。它还允许接收方验证传输途中的中间设备没有更改数据报中的任何数据。此外，它还能抵御所谓的重放攻击，即未授权用户截获消息并将其重新发送。

**Encapsulating Security Payload (ESP)** AH ensures the integrity of the data in a datagram, but not its privacy. When the information in a datagram is “for your eyes only,” it can be further protected using ESP, which encrypts the payload of the IP datagram.

**封装安全载荷（ESP）**：AH 确保数据报中数据的完整性，但不确保其私密性。当数据报中的信息属于“仅供你查看”的机密内容时，可以使用 ESP 对其进行进一步保护，ESP 会对 IP 数据报的载荷进行加密。

![Figure 29-1: Overview of IPsec protocols and components. IPsec consists of two core protocols, AH and ESP, and three supporting components. / 图 29-1：IPsec 协议与组件概述。IPsec 由两个核心协议（AH 和 ESP）和三个支持组件组成。](images/fig_29_1.png)

### IPsec Support Components / IPsec 支持组件

AH and ESP are commonly called protocols, though this is another case where the use of this term is debatable. They are not really distinct protocols but are implemented as headers that are inserted into IP datagrams, as you will see. They thus do the “grunt work” of IPsec, and can be used together to provide both authentication and privacy. However, they cannot operate on their own. To function properly, they need the support of several other protocols and services (see Figure 29-1). The most important of these include the following:

AH 和 ESP 通常被称为协议，尽管在这个例子中使用该术语同样值得商榷。正如你将看到的，它们并不是真正独立的协议，而是作为插入到 IP 数据报中的首部来实现的。因此，它们承担了 IPsec 的“苦力活”，并且可以配合使用以同时提供认证和私密性。然而，它们无法单独运行。为了正常工作，它们需要其他若干协议和服务的支持（见图 29-1）。其中最重要的包括以下几项：

**Encryption/Hashing Algorithms** AH and ESP are generic and do not specify the exact mechanism used for encryption. This gives them the flexibility to work with a variety of such algorithms and to negotiate which one to use as needed. Two common ones used with IPsec are Message Digest 5 (MD5) and Secure Hash Algorithm 1 (SHA-1). These are also called hashing algorithms because they work by computing a formula called a hash based on input data and a key.

**加密/哈希算法**：AH 和 ESP 是通用的，它们不指定用于加密的具体机制。这使它们能够灵活地配合多种算法工作，并根据需要协商使用哪一种。IPsec 中常用的两种算法是消息摘要 5（MD5）和安全哈希算法 1（SHA-1）。它们也被称为哈希算法，因为它们的工作原理是根据输入数据和密钥计算一个称为哈希（hash）的公式。

**Security Policies, Security Associations, and Management Methods** Since IPsec provides flexibility in letting different devices decide how they want to implement security, they require some means to keep track of the security relationships between themselves. This is done in IPsec using constructs called security policies and security associations, and by providing ways to exchange security association information.

**安全策略、安全关联与管理方法**：由于 IPsec 允许不同设备灵活地决定如何实现安全保护，它们需要某种手段来跟踪彼此之间的安全关系。在 IPsec 中，这是通过使用称为安全策略（security policy）和安全关联（security association）的结构，以及提供交换安全关联信息的方法来实现的。

**Key Exchange Framework and Mechanism** For two devices to exchange encrypted information, they need to be able to share keys for unlocking the encryption. They also need a way to exchange security association information. In IPsec, a protocol called the Internet Key Exchange (IKE) provides these capabilities.

**密钥交换框架与机制**：为了让两台设备能够交换加密信息，它们需要能够共享用于解密的密钥。它们还需要一种交换安全关联信息的方式。在 IPsec 中，称为因特网密钥交换（IKE）的协议提供了这些功能。

> **[Key Concept / 核心概念]** IPsec consists of a number of different components that work together to provide security services. The two main ones are protocols called the Authentication Header (AH) and Encapsulating Security Payload (ESP), which provide authenticity and privacy to IP data in the form of special headers added to IP datagrams.
>
> IPsec 由若干协同工作的不同组件组成，共同提供安全服务。其中两个主要组件是称为认证头（AH）和封装安全载荷（ESP）的协议，它们通过向 IP 数据报添加特殊首部的形式，为 IP 数据提供真实性和私密性保护。

Well, that’s at least a start at providing a framework for understanding what IPsec is all about and how the pieces fit together. You’ll examine these components and protocols in more detail as you proceed through this chapter.

好吧，这至少为理解 IPsec 的本质以及各部分如何协同工作提供了一个框架的起点。随着本章的推进，你将更详细地研究这些组件和协议。

## IPsec Architectures and Implementation Methods / IPsec 架构与实现方法

The main reason that IPsec is so powerful is that it provides security to IP, which is the basis for all other TCP/IP protocols. In protecting IP, you are protecting pretty much everything else in TCP/IP as well. An important issue, then, is how exactly do you get IPsec into IP? There are several implementation methods for deploying IPsec. These represent different ways that IPsec may modify the overall layer architecture of TCP/IP.

IPsec 之所以如此强大，主要原因在于它为 IP 提供安全保护，而 IP 是所有其他 TCP/IP 协议的基础。保护了 IP，也就几乎保护了 TCP/IP 中的其他所有内容。那么，一个重要的问题是：究竟该如何将 IPsec 引入 IP 之中呢？部署 IPsec 有多种实现方法。它们代表了 IPsec 可能以不同的方式修改 TCP/IP 的整体分层架构。

Three different implementation architectures are defined for IPsec in RFC 2401. The one you use depends on various factors including the version of IP used (IPv4 or IPv6), the requirements of the application, and other factors. These, in turn, rest on a primary implementation decision: Should IPsec be programmed into all hosts on a network, or just into certain routers or other intermediate devices? This is a design decision that must be based on the requirements of the network:

RFC 2401 为 IPsec 定义了三种不同的实现架构。具体使用哪一种取决于多种因素，包括所使用的 IP 版本（IPv4 或 IPv6）、应用需求以及其他因素。而这些因素反过来又取决于一个首要的实现决策：应该将 IPsec 编程实现到网络中的所有主机上，还是仅实现到某些路由器或其他中间设备上？这是一个必须基于网络需求做出的设计决策：

**End-Host Implementation** Putting IPsec into all host devices provides the most flexibility and security. It enables end-to-end security between any two devices on the network. However, there are many hosts on a typical network, so this means far more work than just implementing IPsec in routers.

**端主机实现**：将 IPsec 部署到所有主机设备中可提供最大的灵活性和安全性。它能够实现网络上任意两台设备之间的端到端安全通信。然而，典型网络中的主机数量众多，因此这意味着比仅在路由器中实现 IPsec 要多得多的工作量。

**Router Implementation** This option is much less work because it means you make changes to only a few routers instead of hundreds or thousands of clients. It provides protection only between pairs of routers that implement IPsec, but this may be sufficient for certain applications such as VPNs. The routers can be used to provide protection for just the portion of the route that datagrams take outside the organization, thereby leaving connections between routers and local hosts unsecured (or possibly, secured by other means).

**路由器实现**：该选项的工作量要小得多，因为这意味着你只需更改少数几台路由器，而不必更改成百上千台客户端。它仅在实现 IPsec 的路由器对之间提供保护，但对于 VPN 等某些应用来说，这可能已经足够。这些路由器可以仅对数据报在组织外部传输的那部分路径提供保护，从而使路由器与本地主机之间的连接保持不加密状态（或者可能通过其他方式进行保护）。

Three different architectures are defined that describe methods for how to get IPsec into the TCP/IP protocol stack: integrated, bump in the stack, and bump in the wire.

标准定义了三种不同的架构，用于描述如何将 IPsec 引入 TCP/IP 协议栈：集成架构（integrated）、协议栈插入式（bump in the stack）和线路插入式（bump in the wire）。

### Integrated Architecture / 集成架构

Under ideal circumstances, we would integrate IPsec’s protocols and capabilities directly into IP itself. This is the most elegant solution, because it allows all IPsec security modes and capabilities to be provided just as easily as regular IP. No extra hardware or architectural layers are needed.

在理想情况下，我们会将 IPsec 的协议和功能直接集成到 IP 本身之中。这是最优雅的解决方案，因为它使所有 IPsec 安全模式和功能都能像普通 IP 一样轻松地提供。不需要额外的硬件或架构层次。

IPv6 was designed to support IPsec. Thus, it’s a viable option for hosts or routers. With IPv4, integration would require making changes to the IP implementation on each device, which is often impractical (to say the least!).

IPv6 在设计时就支持 IPsec。因此，对于主机或路由器而言，这是一个可行的选项。而在 IPv4 中，集成架构需要对每台设备上的 IP 实现进行修改，这往往是不切实际的（至少可以这么说！）。

### Bump in the Stack (BITS) Architecture / 协议栈插入式（BITS）架构

In the bump in the stack (BITS) technique, IPsec is made a separate architectural layer between IP and the data link layer. The cute name refers to the fact that IPsec is an extra element in the networking protocol stack, as you can see in Figure 29-2. IPsec intercepts IP datagrams as they are passed down the protocol stack, provides security, and passes them to the data link layer.

在协议栈插入式（BITS）技术中，IPsec 被作为一个独立的架构层放在 IP 和数据链路层之间。这个有趣的名称指的是 IPsec 是网络协议栈中的一个额外元素，如图 29-2 所示。当 IP 数据报沿着协议栈向下传递时，IPsec 会将其截获，提供安全保护，然后再传递给数据链路层。

![Figure 29-2: IPsec bump in the stack (BITS) architecture. In this type of IPsec implementation, IPsec becomes a separate layer in the TCP/IP stack. It is implemented as software that sits below IP and adds security protection to datagrams created by the IP layer. / 图 29-2：IPsec 协议栈插入式（BITS）架构。在这种类型的 IPsec 实现中，IPsec 成为 TCP/IP 协议栈中的一个独立层。它以软件形式实现，位于 IP 层下方，为 IP 层创建的数据报添加安全保护。](images/fig_29_2.png)

The advantage of this technique is that IPsec can be retrofitted to any IP device, since the IPsec functionality is separate from IP. The disadvantage is that there is a duplication of effort compared to the integrated architecture. BITS is generally used for IPv4 hosts.

这种技术的优点是可以对任何 IP 设备进行改造以支持 IPsec，因为 IPsec 功能与 IP 是分离的。缺点是与集成架构相比，存在重复处理的情况。BITS 通常用于 IPv4 主机。

### Bump in the Wire (BITW) Architecture / 线路插入式（BITW）架构

In the bump in the wire (BITW) method, we add a hardware device that provides IPsec services. For example, suppose we have a company with two sites. Each has a network that connects to the Internet using a router that is not capable of IPsec functions. We can interpose a special IPsec device between the router and the Internet at both sites, as shown in Figure 29-3. These devices will then intercept outgoing datagrams, add IPsec protection to them, and strip it off incoming datagrams.

在线路插入式（BITW）方法中，我们添加一个提供 IPsec 服务的硬件设备。例如，假设有一家拥有两个站点的公司，每个站点都有一个通过不具备 IPsec 功能的路由器连接到互联网的网络。我们可以在两个站点的路由器与互联网之间各插入一台专门的 IPsec 设备，如图 29-3 所示。这些设备随后会截获发出的数据报，为其添加 IPsec 保护，并在收到传入的数据报时剥离该保护。

![Figure 29-3: IPsec bump in the wire (BITW) architecture. In this IPsec architecture, IPsec is actually implemented in separate devices that sit between the devices that wish to communicate securely. These repackage insecure IP datagrams for transport over the public Internet. / 图 29-3：IPsec 线路插入式（BITW）架构。在这种 IPsec 架构中，IPsec 实际上是在位于希望进行安全通信的设备之间的独立设备中实现的。这些设备会重新打包不安全的 IP 数据报，以便通过公共互联网进行传输。](images/fig_29_3.png)

Just as BITS lets you add IPsec to legacy hosts, BITW can retrofit non-IPsec routers to provide security benefits. The disadvantages are complexity and cost.

正如 BITS 允许你为旧版主机添加 IPsec 一样，BITW 可以对不支持 IPsec 的路由器进行改造以提供安全优势。其缺点是复杂性和成本较高。

> **[Key Concept / 核心概念]** Three different architectures or implementation models are defined for IPsec. The best is integrated architecture, in which IPsec is built into the IP layer of devices directly. The other two are bump in the stack (BITS) and bump in the wire (BITW), which are ways of layering IPsec underneath regular IP, using software and hardware solutions, respectively.
>
> IPsec 定义了三种不同的架构或实现模型。最佳方案是集成架构，其中 IPsec 直接内置于设备的 IP 层中。另外两种是协议栈插入式（BITS）和线路插入式（BITW），它们分别通过软件和硬件解决方案将 IPsec 分层置于普通 IP 之下。

As you will see in the next section, the choice of architecture has an important impact on which of the two IPsec modes can be used. Incidentally, even though BITS and BITW seem quite different, they actually do the same thing. In the case of BITS, we have an extra software layer that adds security to existing IP datagrams; in BITW, distinct hardware devices do this same job. In both cases, the result is the same, and the implications on the choice of IPsec mode is likewise the same.

正如你将在下一节中看到的，架构的选择对可以使用哪两种 IPsec 模式中的哪一种具有重要影响。顺便提一句，尽管 BITS 和 BITW 看起来大不相同，但它们实际上做的是同一件事。在 BITS 的情况下，我们有一个额外的软件层，为现有的 IP 数据报添加安全性；在 BITW 中，则由独立的硬件设备完成同样的工作。在这两种情况下，结果是相同的，对 IPsec 模式选择的影响也同样相同。

## IPsec Modes: Transport and Tunnel / IPsec 模式：传输模式与隧道模式

You just saw that three different basic implementation architectures could be used to provide IPsec facilities to TCP/IP networks. The choice of which implementation you use, as well as whether you implement in end hosts or routers, impacts the specific way that IPsec functions. Two specific modes of operation that are related to these architectures are defined for IPsec. They are called transport mode and tunnel mode.

你刚刚看到，可以使用三种不同的基本实现架构来为 TCP/IP 网络提供 IPsec 功能。你选择使用哪一种实现方式，以及是在端主机还是路由器中实现，都会影响 IPsec 的具体运行方式。针对这些架构，IPsec 定义了两种具体的运行模式，分别称为传输模式（transport mode）和隧道模式（tunnel mode）。

IPsec modes are closely related to the function of the two core protocols, AH and ESP. Both of these protocols provide protection by adding a header (and possibly other fields) containing security information to a datagram. The choice of mode does not affect the method by which each generates its header, but rather, changes what specific parts of the IP datagram are protected and how the headers are arranged to accomplish this. In essence, the mode really describes, not prescribes, how AH or ESP do their thing. It is used as the basis for defining other constructs, such as security associations (SAs).

IPsec 模式与两个核心协议 AH 和 ESP 的功能密切相关。这两个协议都通过向数据报添加包含安全信息的首部（以及可能的其他字段）来提供保护。模式的选择不会影响它们各自生成首部的方法，而是会改变 IP 数据报中哪些具体部分受到保护，以及如何排列首部以实现这种保护。本质上，模式实际上是在描述（而非规定）AH 或 ESP 如何执行其操作。它被用作定义其他结构（如安全关联 SA）的基础。

### Transport Mode / 传输模式

As its name suggests, in transport mode, the protocol protects the message passed down to IP from the transport layer. The message is processed by AH and/or ESP, and the appropriate header(s) are added in front of the transport (UDP or TCP) header. The IP header is then added in front of that by IP.

顾名思义，在传输模式下，该协议保护从传输层向下传递给 IP 的消息。该消息由 AH 和/或 ESP 进行处理，并将相应的首部添加到传输层（UDP 或 TCP）首部之前。随后，IP 层再在其前面添加 IP 首部。

Another way of looking at this is as follows: Normally, the transport layer packages data for transmission and sends it to IP. From IP’s perspective, this transport layer message is the payload of the IP datagram. When IPsec is used in transport mode, the IPsec header is applied only over this IP payload, not the IP header. The AH and ESP headers appear between the original, single IP header and the IP payload. This is illustrated in Figure 29-4.

换一种理解方式如下：通常情况下，传输层打包数据以备传输并将其发送给 IP。从 IP 的角度来看，这个传输层消息就是 IP 数据报的载荷。当在传输模式下使用 IPsec 时，IPsec 首部仅应用于该 IP 载荷，而不应用于 IP 首部。AH 和 ESP 首部出现在原本唯一的 IP 首部与 IP 载荷之间。这如图 29-4 所示。

### Tunnel Mode / 隧道模式

In tunnel mode, IPsec is used to protect a completely encapsulated IP datagram after the IP header has already been applied to it. The IPsec headers appear in front of the original IP header, and then a new IP header is added in front of the IPsec header. That is to say, the entire original IP datagram is secured and then encapsulated within another IP datagram. This is shown in Figure 29-5.

在隧道模式下，IPsec 用于在 IP 首部已经添加到数据报之后，保护一个完整封装的 IP 数据报。IPsec 首部出现在原始 IP 首部之前，然后再在 IPsec 首部之前添加一个新的 IP 首部。也就是说，整个原始 IP 数据报都受到了保护，然后被封装在另一个 IP 数据报之内。这如图 29-5 所示。

### Comparing Transport and Tunnel Modes / 传输模式与隧道模式的比较

The bottom line in understanding the difference between the two IPsec modes is this: Tunnel mode protects the original IP datagram as a whole, header and all, while transport mode does not. Thus, in general terms, the order of the headers is as follows:

理解这两种 IPsec 模式之间差异的根本在于：隧道模式将原始 IP 数据报作为一个整体（包括首部在内的全部内容）进行保护，而传输模式则不然。因此，从总体上讲，首部的排列顺序如下：

**Transport Mode** IP header, IPsec headers (AH and/or ESP), IP payload (including transport header)

**传输模式**：IP 首部、IPsec 首部（AH 和/或 ESP）、IP 载荷（包括传输层首部）

**Tunnel Mode** New IP header, IPsec headers (AH and/or ESP), old IP header, IP payload

**隧道模式**：新 IP 首部、IPsec 首部（AH 和/或 ESP）、旧 IP 首部、IP 载荷

![Figure 29-4: IPsec transport mode operation. When IPsec operates in transport mode, it is integrated with IP and used to transport the upper layer (TCP/UDP) message directly. After processing, the datagram has just one IP header that contains the AH and ESP IPsec headers. Contrast this to tunnel mode, shown in Figure 29-5. / 图 29-4：IPsec 传输模式运行过程。当 IPsec 工作在传输模式下时，它与 IP 集成并用于直接传输上层（TCP/UDP）消息。经过处理后，数据报只有一个 IP 首部，其中包含 AH 和 ESP IPsec 首部。可将其与图 29-5 所示的隧道模式进行对比。](images/fig_29_4.png)

Again, this is a simplified view of how IPsec datagrams are constructed; the reality is significantly more complex. The exact way that the headers are arranged in an IPsec datagram in both transport and tunnel modes depends on which version of IP is being used. IPv6 uses extension headers that must be arranged in a particular way when IPsec is used. The header placement also depends on which IPsec protocol is being used, AH or ESP. Note that it is also possible to apply both AH and ESP to the same datagram; if so, the AH header always appears before the ESP header.

同样，这只是 IPsec 数据报构造方式的简化视图；实际情况要复杂得多。在传输模式和隧道模式下，IPsec 数据报中首部的确切排列方式取决于所使用的 IP 版本。IPv6 使用扩展首部，当使用 IPsec 时，这些扩展首部必须以特定方式排列。首部的位置还取决于使用的是哪一种 IPsec 协议（AH 还是 ESP）。请注意，也可以对同一个数据报同时应用 AH 和 ESP；如果这样做，AH 首部始终出现在 ESP 首部之前。

There are thus three variables and eight basic combinations of mode (tunnel or transport), IP version (IPv4 or IPv6) and protocol (AH or ESP). The coming discussions of AH and ESP describe the four format combinations of transport/tunnel mode and IPv4/IPv6 applicable to each protocol. Note that ESP also includes an ESP trailer that goes after the data protected.

因此，存在三个变量，以及模式（隧道或传输）、IP 版本（IPv4 或 IPv6）和协议（AH 或 ESP）之间的八种基本组合。接下来关于 AH 和 ESP 的讨论将分别介绍适用于各自协议的四种格式组合（传输/隧道模式 × IPv4/IPv6）。请注意，ESP 还包括一个位于受保护数据之后的 ESP 尾部（ESP trailer）。

You could probably tell by reading these descriptions how the two modes relate to the choice of IPsec architecture you looked at earlier. Transport mode requires that IPsec be integrated into IP, because AH/ESP must be applied as the original IP packaging is performed on the transport layer message. This is often the choice for implementations requiring end-to-end security with hosts that run IPsec directly.

通过阅读这些描述，你大概已经可以看出这两种模式与前面提到的 IPsec 架构选择有何关联。传输模式要求将 IPsec 集成到 IP 中，因为必须在对传输层消息执行原始 IP 封装时应用 AH/ESP。这通常是需要直接运行 IPsec 的主机之间实现端到端安全通信时的选择。

![Figure 29-5: IPsec tunnel mode operation. IPsec tunnel mode is so named because it represents an encapsulation of a complete IP datagram, thereby forming a virtual tunnel between IPsec-capable devices. The IP datagram is passed to IPsec, where a new IP header is created with the AH and ESP IPsec headers added. Contrast this to transport mode, shown in Figure 29-4. / 图 29-5：IPsec 隧道模式运行过程。IPsec 隧道模式之所以得名，是因为它代表了对完整 IP 数据报的封装，从而在支持 IPsec 的设备之间形成一条虚拟隧道。IP 数据报被传递给 IPsec，在那里创建一个新的 IP 首部并添加 AH 和 ESP IPsec 首部。可将其与图 29-4 所示的传输模式进行对比。](images/fig_29_5.png)

Tunnel mode represents an encapsulation of IP within the combination of IP plus IPsec. Thus, it corresponds with the BITS and BITW implementations, where IPsec is applied after IP has processed higher-layer messages and has already added its header. Tunnel mode is a common choice for VPN implementations, which are based on the tunneling of IP datagrams through an unsecured network such as the Internet.

隧道模式代表将 IP 封装在“IP 加 IPsec”的组合之内。因此，它对应于 BITS 和 BITW 实现方式，在这些方式中，IPsec 是在 IP 处理完高层消息并已添加其首部之后才应用的。隧道模式是 VPN 实现的常见选择，VPN 的基础就是通过互联网等不安全的网络对 IP 数据报进行隧道传输。

> **[Key Concept / 核心概念]** IPsec has two basic modes of operation. In transport mode, IPsec AH and ESP headers are added as the original IP datagram is created. Transport mode is associated with integrated IPsec architectures. In tunnel mode, the original IP datagram is created normally, and then the entire datagram is encapsulated into a new IP datagram containing the AH/ESP IPsec headers. Tunnel mode is most commonly used with bump in the stack (BITS) and bump in the wire (BITW) implementations.
>
> IPsec 有两种基本运行模式。在传输模式下，IPsec 的 AH 和 ESP 首部是在创建原始 IP 数据报时添加的；传输模式与集成式 IPsec 架构相关联。在隧道模式下，原始 IP 数据报按正常方式创建，然后整个数据报被封装进一个包含 AH/ESP IPsec 首部的新 IP 数据报中；隧道模式最常用于协议栈插入式（BITS）和线路插入式（BITW）实现。

## IPsec Security Constructs / IPsec 安全结构

Important IPsec security constructs include security associations, the security association database, security policies, the security policy database, selectors, and the security parameter index. These items are all closely related and essential to understand before you begin looking at the core IPsec protocols. These constructs are used to guide the operation of IPsec in a general way and particularly to guide exchanges between devices. The constructs control how IPsec works and ensure that each datagram coming into or leaving an IPsec-capable device is treated properly.

重要的 IPsec 安全结构包括安全关联（security association）、安全关联数据库（SAD）、安全策略（security policy）、安全策略数据库（SPD）、选择器（selector）以及安全参数索引（SPI）。在你开始了解核心 IPsec 协议之前，理解这些密切相关的内容至关重要。这些结构从总体上指导 IPsec 的运行，特别是指导设备之间的交换。它们控制 IPsec 的工作方式，并确保进入或离开支持 IPsec 设备的每个数据报都能得到正确处理。

### Security Policies, Security Associations, and Associated Databases / 安全策略、安全关联与相关数据库

Let’s begin by considering the problem of how to apply security in a device that may be handling many different exchanges of datagrams with others. There is overhead involved in providing security, so you do not want to do it for every message that comes in or out. Some types of messages may need more security; others may need less. Also, exchanges with certain devices may require different processing than others.

让我们先思考这样一个问题：在一台可能正在与其他设备处理许多不同数据报交换的设备上，该如何应用安全保护？提供安全保护会带来开销，因此你不会想对进出的每一条消息都这么做。某些类型的消息可能需要更高的安全性，而其他消息可能不需要那么多。此外，与特定设备的交换可能需要与其他设备不同的处理方式。

To manage all of this complexity, IPsec is equipped with a flexible, powerful way of specifying how different types of datagrams should be handled. To understand how this works, you must first define the following two important logical concepts:

为了管理所有这些复杂性，IPsec 配备了一种灵活且强大的方式来指定应如何处理不同类型的网络数据报。要理解其工作原理，首先必须定义以下两个重要的逻辑概念：

**Security Policies and the Security Policy Database (SPD)** A security policy is a rule that is programmed into the IPsec implementation. It tells the implementation how to process different datagrams received by the device. For example, security policies decide if a particular packet needs to be processed by IPsec or not. AH and ESP entirely bypass those that do not need processing. If security is required, the security policy provides general guidelines for how it should be provided, and if necessary, links to more specific detail. Security policies for a device are stored in the device’s security policy database (SPD).

**安全策略与安全策略数据库（SPD）**：安全策略是编程写入 IPsec 实现中的规则。它告诉该实现如何处理设备接收到的不同数据报。例如，安全策略决定某个特定数据包是否需要由 IPsec 处理。对于不需要处理的数据包，AH 和 ESP 会完全绕过它们。如果需要安全保护，安全策略会提供关于如何提供保护的总体指导，并在必要时链接到更具体的细节。设备的安全策略存储在设备的安全策略数据库（SPD）中。

**Security Associations (SAs) and the Security Association Database (SAD)** A security association (SA) is a set of security information that describes a particular kind of secure connection between one device and another. You can consider it a contract, if you will, that specifies the particular security mechanisms that are used for secure communications between the two. A device’s security associations are contained in its security association database (SAD).

**安全关联（SA）与安全关联数据库（SAD）**：安全关联（SA）是一组安全信息，用于描述一台设备与另一台设备之间特定类型的安全连接。如果你愿意，可以将其视为一份“契约”，它规定了两者之间进行安全通信所使用的具体安全机制。设备的安全关联保存在其安全关联数据库（SAD）中。

It’s often hard to distinguish between the SPD and the SAD, because they are similar in concept. The main difference between them is that security policies are general, while security associations are more specific. To determine what to do with a particular datagram, a device first checks the SPD. The security policies in the SPD may reference a particular SA in the SAD. If so, the device will look up that SA and use it for processing the datagram.

人们常常难以区分 SPD 和 SAD，因为它们在概念上很相似。两者之间的主要区别在于，安全策略是通用的，而安全关联则更为具体。为了确定如何处理某个特定数据报，设备首先检查 SPD。SPD 中的安全策略可能会引用 SAD 中的某个特定 SA。如果是这样，设备就会查找该 SA 并使用它来处理该数据报。

### Selectors / 选择器

One issue I haven’t covered yet is how a device determines what security policies or SAs to use for a specific datagram. Again here, IPsec defines a very flexible system that lets each security association define a set of rules for choosing datagrams that the SA applies to. Each of these rule sets is called a selector. For example, you might define a selector that says that a particular range of values in the Source Address of a datagram, combined with another value in the Destination Address, means that a specific SA must be used for the datagram.

我尚未涉及的一个问题是，设备如何确定对特定数据报使用哪些安全策略或 SA。在这里，IPsec 同样定义了一个非常灵活的系统，允许每个安全关联定义一组规则，用于选择该 SA 所适用的数据报。每一组这样的规则都称为一个选择器（selector）。例如，你可以定义一个选择器，规定当数据报的源地址处于特定值范围且与目的地址中的另一个值组合时，必须对该数据报使用某个特定的 SA。

### Security Association Triples and Security Parameter Index (SPI) / 安全关联三元组与安全参数索引（SPI）

Each secure communication that a device makes to another requires that an SA be established. SAs are unidirectional, so each one only handles either inbound or outbound traffic for a particular device. This allows the level of security for a flow from Device A to Device B to be different than the level for traffic coming from Device B to Device A. In a bidirectional communication of this sort, both Device A and Device B would have two SAs; Device A would have SAs that you could call SAdeviceBin and SAdeviceBout. Device B would have SAs SAdeviceAin and SAdeviceAout.

设备与另一台设备进行的每次安全通信都需要建立一个 SA。SA 是单向的，因此每个 SA 对于特定设备而言只处理入站流量或出站流量。这使得从设备 A 到设备 B 的流量安全级别可以不同于从设备 B 到设备 A 的流量安全级别。在这种双向通信中，设备 A 和设备 B 都会各有两个 SA；设备 A 拥有可称为 SAdeviceBin 和 SAdeviceBout 的 SA，而设备 B 拥有 SAdeviceAin 和 SAdeviceAout。

SAs don’t actually have names, however. They are instead defined by a set of three parameters, called a triple:

然而，SA 实际上并没有名称。相反，它们由一组称为三元组（triple）的三个参数来定义：

**Security Parameter Index (SPI)** A 32-bit number that is chosen to uniquely identify a particular SA for any connected device. The SPI is placed in AH or ESP datagrams and thus links each secure datagram to the security association. It is used by the recipient of a transmission so it knows what SA governs the datagram.

**安全参数索引（SPI）**：一个 32 位数字，用于为任何连接的设备唯一标识特定的 SA。SPI 被放置在 AH 或 ESP 数据报中，从而将每个安全数据报与安全关联链接起来。传输的接收方使用它来得知该数据报受哪一个 SA 的管辖。

**IP Destination Address** The address of the device for which the SA is established.

**IP 目的地址**：为其建立 SA 的设备的地址。

**Security Protocol Identifier** Specifies whether this association is for AH or ESP. If both are in use with this device, they have separate SAs.

**安全协议标识符**：指定此关联用于 AH 还是 ESP。如果与该设备同时使用这两种协议，它们各自拥有独立的 SA。

As you can see, the two security protocols AH and ESP are dependent on SAs, security policies, and the various databases that control the operation of those SAs and policies. Management of these databases is important, but it’s another complex subject entirely. Generally, SAs can either be set up manually (which is of course extra work) or you can deploy an automated system using a protocol like IKE (discussed near the end of this chapter).

正如你所见，AH 和 ESP 这两个安全协议依赖于 SA、安全策略以及控制这些 SA 和策略运行的各种数据库。对这些数据库的管理很重要，但那完全是另一个复杂的主题。通常，SA 可以手动设置（这当然会带来额外工作），或者你也可以使用类似 IKE（本章末尾将讨论）这样的协议来部署自动化系统。

Confused? I don’t blame you, despite my best efforts, and remember that this is all highly simplified. Welcome to the wonderful world of networking security. If you are ever besieged by insomnia, I highly recommend RFC 2401!

感到困惑了吗？我不怪你，尽管我已经尽了最大努力，而且别忘了这还都是高度简化后的版本。欢迎来到美妙的网络安全世界。如果你哪天被失眠困扰，我强烈推荐你去读一读 RFC 2401！

## IPsec Authentication Header (AH) / IPsec 认证头（AH）

As I mentioned earlier in this chapter, AH is one of the two core security protocols in IPsec. This is another protocol whose name has been well chosen. It provides authentication of either all or part of the contents of a datagram through the addition

正如我在本章前面提到的，AH 是 IPsec 的两个核心安全协议之一。这也是一个命名贴切的协议。它通过添加……来提供对数据报全部或部分内容的认证

of a header that is calculated based on the values in the datagram. The parts of the datagram that are used for the calculation, and the placement of the header, depend on the mode (tunnel or transport) and the version of IP (IPv4 or IPv6).

它是一个基于数据报中各个字段的值计算出来的报头。用于计算的数据报部分以及该报头的放置位置，取决于所使用的模式（隧道模式或传输模式）以及 IP 版本（IPv4 或 IPv6）。

The operation of AH is surprisingly simple, especially for any protocol that has anything to do with network security. The simplicity is analogous to the algorithms used to calculate checksums or perform cyclic redundancy (CRC) checks for error detection. In those cases, the sender uses a standard algorithm to compute a checksum or CRC code based on the contents of a message. This computed result is transmitted along with the original data to the destination, which repeats the calculation and discards the message if any discrepancy is found between its calculation and the one done by the source.

AH 的工作原理出奇地简单，特别是对于任何与网络安全有关的协议而言。这种简单性类似于用于计算校验和或执行循环冗余校验（CRC）以进行错误检测的算法。在这些情况下，发送方使用标准算法根据报文内容计算校验和或 CRC 码。该计算结果随原始数据一起传输到目标设备，目标设备重复该计算，如果发现自己的计算结果与源设备的计算结果之间存在任何差异，就丢弃该报文。

This is the same idea behind AH, except that instead of using a simple algorithm known to everyone, it uses a special hashing algorithm and a specific key known only to the source and the destination. An SA between two devices specifies these particulars, so that the source and destination know how to perform the computation but nobody else can. On the source device, AH performs the computation and puts the result (called the integrity check value, or ICV) into a special header with other fields for transmission. The destination device does the same calculation using the key that the two devices share. This enables the device to see immediately if any of the fields in the original datagram were modified (due to either error or malice).

AH 背后的思想与此相同，只不过它没有使用每个人都知道的简单算法，而是使用了一种特殊的哈希算法以及一个只有源设备和目标设备知道的特定密钥。两台设备之间的 SA 指定了这些具体参数，因此只有源设备和目标设备知道如何执行该计算，而其他任何人都无法做到。在源设备上，AH 执行该计算，并将结果（称为完整性检查值，即 ICV）连同其他字段放入一个专用报头中进行传输。目标设备使用两台设备共享的密钥执行相同的计算。这使得该设备能够立即发现原始数据报中的任何字段是否被修改（无论是由于错误还是恶意篡改）。

Just as a checksum doesn’t change the original data, neither does the ICV calculation change the original data. The presence of the AH header allows us to verify the integrity of the message, but doesn’t encrypt it. Thus, AH provides authentication but not privacy (that’s what ESP is for).

正如校验和不会改变原始数据一样，ICV 计算也不会改变原始数据。AH 报头的存在使我们能够验证报文的完整性，但并不会对其加密。因此，AH 提供认证功能，但不提供隐私保护（这正是 ESP 的用途）。

## AH Datagram Placement and Linking / AH 数据报的放置与链接

The calculation of AH is similar for both IPv4 and IPv6. One difference is in the exact mechanism used for placing the header into the datagram and for linking the headers together. I’ll describe IPv6 first because it is simpler, and because AH was really designed to fit into its mechanism for this.

AH 在 IPv4 和 IPv6 中的计算方式相似。一个区别在于将报头放入数据报以及将各个报头链接在一起的具体机制。我将首先介绍 IPv6，因为它更简单，而且 AH 实际上就是为了契合 IPv6 的这一机制而设计的。

### IPv6 AH Placement and Linking / IPv6 AH 的放置与链接

In IPv6, the AH is inserted into the IP datagram as an extension header, following the normal IPv6 rules for extension header linking. It is linked by the previous header (extension or main), which puts the assigned value for the AH header (51) into its Next Header field. The AH header then links to the next extension header or the transport layer header using its Next Header field.

在 IPv6 中，AH 作为扩展报头插入到 IP 数据报中，遵循常规的 IPv6 扩展报头链接规则。它由前一个报头（扩展报头或主报头）通过在其“下一个报头”（Next Header）字段中填入 AH 报头的分配值（51）来进行链接。然后，AH 报头使用其自身的“下一个报头”字段链接到下一个扩展报头或传输层报头。

In transport mode, the AH is placed into the main IP header and appears before any Destination Options header that contains options intended for the final destination, and before an ESP header if present, but after any other extension headers. In tunnel mode, it appears as an extension header of the new IP datagram that encapsulates the original one being tunneled. This is shown graphically in Figure 29-6.

在传输模式下，AH 被放入主 IP 报头之后，位于任何包含发往最终目标选项的目标选项（Destination Options）报头之前，以及 ESP 报头（如果存在）之前，但在任何其他扩展报头之后。在隧道模式下，它作为封装了被隧道传输的原始数据报的新 IP 数据报的扩展报头出现。这一点在图 29-6 中有直观展示。

![Figure 29-6: IPv6 datagram format with IPsec Authentication Header (AH). This is an example of an IPv6 datagram with two extension headers that are linked using the standard IPv6 mechanism (see Figure 26-3 in Chapter 26). When AH is applied in transport mode, it is simply added as a new extension header (as shown in dark shading) that goes between the Routing extension header and the Destination Options header. In tunnel mode, the entire original datagram is encapsulated into a new IPv6 datagram that contains the AH header. In both cases, the Next Header fields are used to link each header one to the next. Note the use of Next Header value 41 in tunnel mode, which is the value for the encapsulated IPv6 datagram. / 图 29-6：带有 IPsec 认证报头（AH）的 IPv6 数据报格式。这是一个带有两个扩展报头的 IPv6 数据报示例，它们使用标准的 IPv6 机制链接在一起（参见第 26 章的图 26-3）。在传输模式下应用 AH 时，它只是作为新的扩展报头（如深色阴影所示）添加到路由扩展报头和目标选项报头之间。在隧道模式下，整个原始数据报被封装到一个包含 AH 报头的新 IPv6 数据报中。在这两种情况下，都使用“下一个报头”字段将各个报头依次链接起来。请注意隧道模式下使用了“下一个报头”值 41，这是被封装的 IPv6 数据报对应的协议值。](images/fig_29_6.png)

### IPv4 AH Placement and Linking / IPv4 AH 的放置与链接

In IPv4, a method that is similar to the IPv6 header-linking technique is employed. In an IPv4 datagram, the Protocol field indicates the identity of the higher-layer protocol (typically TCP or UDP) that’s carried in the datagram. As such, this field points to the next header, which is at the front of the IP payload. AH takes this value and puts it into its Next Header field, and then places the protocol value for AH itself (51 in dotted decimal) into the IP Protocol field. This makes the IP header point to the AH, which then points to whatever the IP datagram pointed to before.

在 IPv4 中，采用了与 IPv6 报头链接技术类似的方法。在 IPv4 数据报中，“协议”（Protocol）字段指示数据报中所承载的高层协议（通常是 TCP 或 UDP）的身份。因此，该字段指向位于 IP 载荷最前面的下一个报头。AH 会取出这个值并将其放入自己的“下一个报头”（Next Header）字段中，然后将 AH 本身的协议值（十进制为 51）放入 IP 的“协议”字段中。这使得 IP 报头指向 AH，而 AH 再指向该 IP 数据报原本所指向的内容。

Again, in transport mode, the AH header is added after the main IP header of the original datagram; in tunnel mode it is added after the new IP header that encapsulates the original datagram that’s being tunneled. This is shown in Figure 29-7.

同样，在传输模式下，AH 报头被添加在原始数据报的主 IP 报头之后；在隧道模式下，它被添加在封装了被隧道传输的原始数据报的新 IP 报头之后。这一点如图 29-7 所示。

![Figure 29-7: IPv4 datagram format with IPsec AH. Here is an example of an IPv4 datagram; it may or may not contain IPv4 options (which are not distinct entities as they are in IPv6). In transport mode, the AH header is added between the IP header and the IP data; the Protocol field of the IP header points to it, while its Next Header field contains the IP header’s prior protocol value (in this case 6, for TCP). In tunnel mode, the IPv4 datagram is encapsulated into a new IPv4 datagram that includes the AH header. Note that in tunnel mode, the AH header uses the value 4 (which means IPv4) in its Next Header field. / 图 29-7：带有 IPsec AH 的 IPv4 数据报格式。这是一个 IPv4 数据报示例；它可能包含也可能不包含 IPv4 选项（在 IPv4 中，选项不像 IPv6 中那样是独立实体）。在传输模式下，AH 报头被添加在 IP 报头和 IP 数据之间；IP 报头的“协议”字段指向它，而它的“下一个报头”字段包含 IP 报头先前的协议值（本例中为 6，表示 TCP）。在隧道模式下，IPv4 数据报被封装到一个包含 AH 报头的新 IPv4 数据报中。请注意，在隧道模式下，AH 报头在其“下一个报头”字段中使用值 4（表示 IPv4）。](images/fig_29_7.png)

> **[Key Concept / 核心概念]** The IPsec Authentication Header (AH) protocol allows the recipient of a datagram to verify its authenticity. It is implemented as a header that’s added to an IP datagram that contains an integrity check value (ICV), which is computed based on the values of the fields in the datagram. The recipient can use this value to ensure that the data has not been changed in transit. AH does not encrypt data and thus does not ensure the privacy of transmissions.
>
> IPsec 认证报头（AH）协议允许数据报的接收方验证其真实性。它是作为添加到 IP 数据报中的一个报头实现的，其中包含一个完整性检查值（ICV），该值基于数据报中各个字段的值计算得出。接收方可以使用该值来确保数据在传输过程中未被更改。AH 不加密数据，因此不能确保传输的隐私性。

## AH Format / AH 格式

The format of AH is described in Table 29-2 and illustrated in Figure 29-8.

AH 的格式在表 29-2 中进行了描述，并在图 29-8 中进行了图示。

![Table 29-2](images/table_29_2.png)

![Figure 29-8: IPsec Authentication Header (AH) format / 图 29-8：IPsec 认证报头（AH）格式](images/fig_29_8.png)

The size of the Authentication Data field is variable to support different datagram lengths and hashing algorithms. Its total length must be a multiple of 32 bits. Also, the entire header must be a multiple of either 32 bits (for IPv4) or 64 bits (for IPv6), so additional padding may be added to the Authentication Data field if necessary.

“认证数据”（Authentication Data）字段的长度是可变的，以支持不同的数据报长度和哈希算法。其总长度必须是 32 位的整数倍。此外，整个报头的长度必须是 32 位（对于 IPv4）或 64 位（对于 IPv6）的整数倍，因此在必要时可能会向认证数据字段中添加额外的填充位。

You may also notice that no IP addresses appear in the header, which is a prerequisite for it being the same for both IPv4 and IPv6.

你可能还会注意到，报头中没有出现 IP 地址，这是该报头在 IPv4 和 IPv6 中保持相同的先决条件。

## IPsec Encapsulating Security Payload (ESP) / IPsec 封装安全载荷（ESP）

The IPsec AH provides integrity authentication services to IPsec-capable devices so that they can verify that messages are received intact from other devices. For many applications, however, this is only one piece of the puzzle. We want to not only protect against intermediate devices changing the datagrams, but also to protect against them examining their contents as well. For this level of private communication, AH is not enough; we need to use the ESP protocol.

IPsec AH 为支持 IPsec 的设备提供完整性认证服务，使它们能够验证从其他设备接收到的报文是否完好无损。然而，对于许多应用来说，这只是问题的一部分。我们不仅希望防止中间设备修改数据报，还希望防止它们查看数据报的内容。要实现这种级别的私密通信，仅靠 AH 是不够的；我们需要使用 ESP 协议。

The main job of ESP is to provide the privacy we seek for IP datagrams by encrypting them. An encryption algorithm combines the data in the datagram with a key to transform it into an encrypted form. This is then repackaged using a special format that you will see shortly, and then transmitted to the destination, which decrypts it using the same algorithm. ESP also sports its own authentication scheme like the one used in AH, or it can be used in conjunction with AH.

ESP 的主要职责是通过加密 IP 数据报来提供我们所需的隐私保护。加密算法将数据报中的数据与密钥结合，将其转换为加密形式。随后，它使用你很快就会看到的一种特殊格式重新打包，并传输到目标设备，目标设备使用相同的算法将其解密。ESP 还带有与 AH 类似的自有认证方案，或者也可以与 AH 结合使用。

### ESP Fields / ESP 字段

ESP has several fields that are the same as those used in AH, but it packages its fields in a very different way. Instead of having just a header, it divides its fields into three components:

ESP 有几个字段与 AH 中使用的相同，但它以截然不同的方式封装这些字段。它并不仅仅包含一个报头，而是将其字段划分为三个组成部分：

- **ESP Header** This contains two fields, SPI and Sequence Number, and comes before the encrypted data. Its placement depends on whether ESP is used in transport mode or tunnel mode, as explained earlier in this chapter.

- **ESP 报头（ESP Header）**：它包含 SPI 和序列号（Sequence Number）两个字段，位于加密数据之前。其放置位置取决于 ESP 是用于传输模式还是隧道模式，如本章前面所述。

- **ESP Trailer** This section is placed after the encrypted data. It contains padding that is used to align the encrypted data through a Padding and Pad Length field. Interestingly, it also contains the Next Header field for ESP.

- **ESP 报尾（ESP Trailer）**：该部分位于加密数据之后。它包含填充字节，通过“填充”（Padding）和“填充长度”（Pad Length）字段来对齐加密数据。有趣的是，它还包含 ESP 的“下一个报头”（Next Header）字段。

- **ESP Authentication Data** This field contains an ICV that’s computed in a manner that’s similar to how the AH protocol works. The field is used when ESP’s optional authentication feature is employed.

- **ESP 认证数据（ESP Authentication Data）**：该字段包含一个 ICV，其计算方式类似于 AH 协议的工作原理。当启用 ESP 的可选认证功能时，会使用该字段。

There are two reasons why these fields are broken into pieces like this. The first is that some encryption algorithms require the data to be encrypted to have a certain block size, and so padding must appear after the data and not before it. That’s why padding appears in the ESP Trailer field. The second is that the ESP Authentication Data appears separately because it is used to authenticate the rest of the encrypted datagram after encryption. This means that it cannot appear in the ESP Header or ESP Trailer.

将这些字段拆分成这几个部分有两个原因。第一，某些加密算法要求被加密的数据具有特定的块大小，因此填充字节必须出现在数据之后而不是之前，这就是为什么填充字段出现在 ESP 报尾中的原因。第二，ESP 认证数据单独出现，是因为它用于在加密之后对加密数据报的其余部分进行认证。这意味着它不能出现在 ESP 报头或 ESP 报尾中。

### ESP Operations and Field Use / ESP 操作与字段使用

This is still a bit boggling so I’m going to try to explain this procedurally by considering three basic steps performed by ESP: calculating the header, then the trailer, and then the Authentication field.

这可能仍然有点令人费解，所以我将按步骤来解释，重点关注 ESP 执行的三个基本步骤：计算报头、计算报尾，然后计算认证字段。

#### Header Calculation and Placement / 报头计算与放置

The first thing to consider is how the ESP header is placed. This is similar to how AH works and depends on the IP version, as follows:

首先要考虑的是如何放置 ESP 报头。这与 AH 的工作方式类似，并且取决于 IP 版本，具体如下：

- **IPv6** The ESP Header field is inserted into the IP datagram as an extension header, following the normal IPv6 rules for extension-header linking. In transport mode, it appears before a Destination Options header that contains options intended for the final destination, but after any other extension headers, if present. In tunnel mode, it appears as an extension header of the new IP datagram that encapsulates the original one being tunneled. This is shown in Figure 29-9.

- **IPv6**：ESP 报头字段作为扩展报头插入到 IP 数据报中，遵循常规的 IPv6 扩展报头链接规则。在传输模式下，它位于任何包含发往最终目标选项的目标选项报头之前，但如果存在其他扩展报头，则位于它们之后。在隧道模式下，它作为封装了被隧道传输的原始数据报的新 IP 数据报的扩展报头出现。这一点如图 29-9 所示。

- **IPv4** As with AH, the ESP Header field is placed after the normal IPv4 header. In transport mode, it appears after the IP header of the original datagram; in tunnel mode, it appears after the IP header of the new IP datagram that’s encapsulating the original one. You can see this in Figure 29-10.

- **IPv4**：与 AH 一样，ESP 报头字段被放置在常规 IPv4 报头之后。在传输模式下，它位于原始数据报的 IP 报头之后；在隧道模式下，它位于封装原始数据报的新 IP 数据报的 IP 报头之后。你可以在图 29-10 中看到这一点。

#### Trailer Calculation and Placement / 报尾计算与放置

The ESP Trailer field is appended to the data that will be encrypted. ESP then performs the encryption. The payload (TCP/UDP message or encapsulated IP datagram) and the ESP trailer are both encrypted, but the ESP header is not. Note again that any other IP headers that appear between the ESP header and the payload are also encrypted. In IPv6, this can include a Destination Options extension header.

ESP 报尾字段被附加到将要加密的数据之后。然后 ESP 执行加密。载荷（TCP/UDP 报文或被封装的 IP 数据报）和 ESP 报尾都会被加密，但 ESP 报头不会被加密。再次注意，出现在 ESP 报头和载荷之间的任何其他 IP 报头也会被加密。在 IPv6 中，这可能包括目标选项扩展报头。

Normally, the Next Header field would appear in the ESP Header and would be used to link the ESP Header to the header that comes after it. However, the Next Header field in ESP appears in the trailer and not the header, which makes the linking seem a bit strange in ESP. The method is basically the same as what’s used in AH and in IPv6 in general, with the Next Header and Protocol fields being used to tie everything together. However, in ESP the Next Header field appears after the encrypted data, and so it points back to one of the following: a Destination Options extension header (if present), a TCP/UDP header (in transport mode), or an IPv4/IPv6 header (in tunnel mode). This is also shown in Figures 29-9 and 29-10.

通常，“下一个报头”字段会出现在 ESP 报头中，用于将 ESP 报头链接到其后的报头。然而，ESP 中的“下一个报头”字段出现在报尾中而不是报头中，这使得 ESP 中的链接看起来有点奇怪。其方法与 AH 以及一般 IPv6 中使用的方法基本相同，都是通过“下一个报头”和“协议”字段将所有内容串联起来。不过，在 ESP 中，“下一个报头”字段出现在加密数据之后，因此它会回指以下内容之一：目标选项扩展报头（如果存在）、TCP/UDP 报头（在传输模式下）或 IPv4/IPv6 报头（在隧道模式下）。这一点也在图 29-9 和图 29-10 中有所展示。

#### ESP Authentication Field Calculation and Placement / ESP 认证字段计算与放置

If the optional ESP authentication feature is being used, it is computed over the entire ESP datagram (except the Authentication Data field itself, of course). This includes the ESP header, payload, and trailer.

如果使用了可选的 ESP 认证功能，则会针对整个 ESP 数据报（当然，不包括认证数据字段本身）进行计算。这包括 ESP 报头、载荷和报尾。

> **[Key Concept / 核心概念]** The IPsec ESP protocol allows the contents of a datagram to be encrypted, which ensures that only the intended recipient is able to see the data. ESP is implemented using three components: an ESP Header that’s added to the front of a protected datagram, an ESP Trailer that follows the protected data, and an optional ESP Authentication Data field that provides authentication services similar to those provided by AH.
>
> IPsec ESP 协议允许对数据报的内容进行加密，从而确保只有预期的接收方能够看到数据。ESP 使用三个组成部分实现：添加到受保护数据报前面的 ESP 报头、紧跟受保护数据的 ESP 报尾，以及一个可选的 ESP 认证数据字段，用于提供与 AH 类似的认证服务。

![Figure 29-9: IPv6 datagram format with IPsec ESP. Here is the same example of an IPv6 datagram with two extension headers that you saw in Figure 29-6. When ESP is applied in transport mode, the ESP Header field is added to the existing datagram as in AH, and the ESP Trailer and ESP Authentication Data fields are placed at the end. In tunnel mode, the ESP Header and Trailer fields bracket the entire encapsulated IPv6 datagram. Note the encryption and authentication coverage in each case, and also how the Next Header field points back into the datagram since it appears in the ESP Trailer. / 图 29-9：带有 IPsec ESP 的 IPv6 数据报格式。这里展示的是你在图 29-6 中看到的同一个带有两个扩展报头的 IPv6 数据报示例。在传输模式下应用 ESP 时，ESP 报头字段像 AH 一样添加到现有数据报中，而 ESP 报尾和 ESP 认证数据字段放置在末尾。在隧道模式下，ESP 报头和报尾字段将整个被封装的 IPv6 数据报包裹在中间。请注意每种情况下的加密和认证覆盖范围，以及由于“下一个报头”字段出现在 ESP 报尾中，它是如何回指数据报内部的。](images/fig_29_9.png)

![Figure 29-10: IPv4 datagram format with IPsec ESP. Here is the same sample IPv4 datagram that you saw in Figure 29-7. When ESP processes this datagram in transport mode, the ESP Header field is placed between the IPv4 header and data, with the ESP Trailer and ESP Authentication Data fields following. In tunnel mode, the entire original IPv4 datagram is surrounded by these ESP components, rather than just the IPv4 data. Again, as in Figure 29-9, note the encryption and authentication coverage, and how the Next Header field points back to specify the identity of the encrypted data or datagram. / 图 29-10：带有 IPsec ESP 的 IPv4 数据报格式。这里展示的是你在图 29-7 中看到的同一个 IPv4 数据报示例。当 ESP 在传输模式下处理该数据报时，ESP 报头字段被放置在 IPv4 报头和数据之间，其后紧跟 ESP 报尾和 ESP 认证数据字段。在隧道模式下，整个原始 IPv4 数据报（而不仅仅是 IPv4 数据）都被这些 ESP 组件包围。与图 29-9 一样，请再次注意加密和认证覆盖范围，以及“下一个报头”字段如何回指以指定被加密数据或数据报的身份。](images/fig_29_10.png)

### ESP Format / ESP 格式

The format of the ESP sections and fields is described in Table 29-3 and illustrated in Figure 29-11. In both the figure and the table, I have shown the encryption and authentication coverage of the fields explicitly, to clarify how it all works.

ESP 各部分和字段的格式在表 29-3 中进行了描述，并在图 29-11 中进行了图示。在图和表中，我都明确标注了各字段的加密和认证覆盖范围，以阐明它们是如何协同工作的。

![Table 29-3](images/table_29_3.png)

![Figure 29-11: IPsec ESP format. Note that most of the fields and sections in this format are variable length. The exceptions are the SPI and Sequence Number fields, which are four bytes long, and the Pad Length and Next Header fields, which are one byte each. / 图 29-11：IPsec ESP 格式。请注意，该格式中的大多数字段和部分都是可变长度的。例外情况是 SPI 和序列号字段（各长 4 字节），以及填充长度和下一个报头字段（各长 1 字节）。](images/fig_29_11.png)

The Padding field is used when encryption algorithms require it. Padding is also used to make sure that the ESP Trailer field ends on a 32-bit boundary. That is, the size of the ESP Header field plus the Payload field, plus the ESP Trailer field must be a multiple of 32 bits. The ESP Authentication Data field must also be a multiple of 32 bits.

当加密算法有要求时，会使用“填充”（Padding）字段。填充还用于确保 ESP 报尾字段在 32 位边界上结束。也就是说，ESP 报头字段加上载荷字段，再加上 ESP 报尾字段的总长度必须是 32 位的整数倍。ESP 认证数据字段的长度也必须是 32 位的整数倍。

## IPsec Internet Key Exchange (IKE) / IPsec 互联网密钥交换（IKE）

IPsec, like many secure networking protocol sets, is based on the concept of a shared secret. Two devices that want to send information securely encode and decode it using a piece of information that only the devices know. Anyone who isn’t in on the secret is able to intercept the information but is prevented either from reading it (if ESP is used to encrypt the payload) or from tampering with it undetected (if AH is used). Before either AH or ESP can be used, however, it is necessary for the two devices to exchange the secret that the security protocols themselves will use. The primary support protocol used for this purpose in IPsec is called Internet Key Exchange (IKE).

与许多安全网络协议集一样，IPsec 基于共享秘密（shared secret）的概念。两台希望安全发送信息的设备，会使用只有它们彼此知道的信息来对数据进行编码和解码。任何不知晓该秘密的人虽然可以拦截这些信息，但要么无法读取其内容（如果使用 ESP 对载荷加密），要么无法在不被察觉的情况下篡改它（如果使用 AH）。然而，在使用 AH 或 ESP 之前，两台设备必须先交换安全协议自身将要使用的秘密。IPsec 中用于此目的的主要支持协议称为互联网密钥交换（IKE）。

IKE is defined in RFC 2409, and it is one of the more complicated of the IPsec protocols to comprehend. In fact, it is simply impossible to truly understand more than a real simplification of its operation without significant background in cryptography. I don’t have a background in cryptography, and I must assume that you, my reader, do not either. So rather than fill this topic with baffling acronyms and unexplained concepts, I will just provide a brief outline of IKE and how it is used.

IKE 定义于 RFC 2409 中，是 IPsec 中较难理解的协议之一。事实上，如果没有深厚的密码学背景，要真正理解其工作机制（而不仅仅是高度简化的版本）几乎是不可能的。我没有密码学背景，我必须假设作为读者的你也没有。因此，与其在本节中堆砌令人费解的缩写和未加解释的概念，不如仅简要概述 IKE 及其使用方式。

### IKE Overview / IKE 概述

The purpose of IKE is to allow devices to exchange information that’s required for secure communication. As the title suggests, this includes cryptographic keys that are used for encoding authentication information and performing payload encryption. IKE works by allowing IPsec-capable devices to exchange SAs, which populate their SADs. These SADs are then used for the actual exchange of secured datagrams with the AH and ESP protocols.

IKE 的目的是允许设备交换安全通信所需的信息。顾名思义，这包括用于编码认证信息和执行载荷加密的加密密钥。IKE 的工作方式是允许支持 IPsec 的设备交换安全关联（SA），并将其填充到各自的安全关联数据库（SAD）中。随后，这些 SAD 用于通过 AH 和 ESP 协议实际交换受保护的数据报。

IKE is considered a hybrid protocol because it combines (and supplements) the functions of three other protocols. The first of these is the Internet Security Association and Key Management Protocol (ISAKMP). This protocol provides a framework for exchanging encryption keys and security association information. It operates by allowing security associations to be negotiated through a series of phases.

IKE 被认为是一种混合协议，因为它结合（并补充）了另外三种协议的功能。第一种是互联网安全关联和密钥管理协议（ISAKMP）。该协议提供了一个用于交换加密密钥和安全关联信息的框架。它通过允许在一系列阶段中协商安全关联来运作。

ISAKMP is a generic protocol that supports many different key exchange methods. In IKE, the ISAKMP framework is used as the basis for a specific key exchange method that combines features from two key exchange protocols:

ISAKMP 是一种通用协议，支持多种不同的密钥交换方法。在 IKE 中，ISAKMP 框架被用作一种特定密钥交换方法的基础，该方法结合了以下两种密钥交换协议的特性：

- **OAKLEY** Describes a specific mechanism for exchanging keys through the definition of various key exchange modes. Most of the IKE key exchange process is based on OAKLEY.

- **OAKLEY**：通过定义各种密钥交换模式来描述交换密钥的具体机制。IKE 的大部分密钥交换过程都基于 OAKLEY。

- **SKEME** Describes a different key exchange mechanism than OAKLEY. IKE uses some features from SKEME, including its method of public key encryption and its fast rekeying feature.

- **SKEME**：描述了一种与 OAKLEY 不同的密钥交换机制。IKE 借鉴了 SKEME 的部分特性，包括其公钥加密方法和快速密钥更新特性。

### IKE Operation / IKE 操作

IKE doesn’t strictly implement either OAKLEY or SKEME but takes bits of each to form its own method of using ISAKMP. Clear as mud, I know. Because IKE functions within the framework of ISAKMP, its operation is based on the ISAKMP phased-negotiation process. There are two phases, as follows:

IKE 并没有严格实现 OAKLEY 或 SKEME，而是各取一部分，形成了自己使用 ISAKMP 的方法。我知道，这听起来简直一头雾水。由于 IKE 在 ISAKMP 的框架内运行，其操作基于 ISAKMP 的分阶段协商过程。它包含以下两个阶段：

- **ISAKMP Phase 1** The first phase is a setup stage where two devices agree on how to exchange further information securely. This negotiation between the two units creates an SA for ISAKMP itself: an ISAKMP SA. This security association is then used for securely exchanging more detailed information in Phase 2.

- **ISAKMP 第 1 阶段（Phase 1）**：第一阶段是建立阶段，两台设备在此协商如何安全地交换进一步的信息。两台设备之间的这一协商会为 ISAKMP 本身创建一个 SA，即 ISAKMP SA。随后，该安全关联将用于在第 2 阶段中安全地交换更详细的信息。

- **ISAKMP Phase 2** In this phase, the ISAKMP SA established in Phase 1 is used to create SAs for other security protocols. Normally, this is where the parameters for the “real” SAs for the AH and ESP protocols would be negotiated.

- **ISAKMP 第 2 阶段（Phase 2）**：在这一阶段中，利用第 1 阶段建立的 ISAKMP SA 来为其他安全协议创建 SA。通常，正是在这里协商用于 AH 和 ESP 协议的“真正”SA 的参数。

An obvious question is why IKE bothers with this two-phased approach. Why not just negotiate the SA for AH or ESP in the first place? Well, even though the extra phase adds overhead, multiple Phase 2 negotiations can be conducted after one Phase 1, which amortizes the extra cost of the two-phase approach. It is also possible to use a simpler exchange method for Phase 2 once the ISAKMP SA has been established in Phase 1.

一个显而易见的问题是，为什么 IKE 要费事采用这种两阶段的方法？为什么不从一开始就直接为 AH 或 ESP 协商 SA 呢？其实，尽管额外的阶段增加了开销，但在完成一次第 1 阶段协商之后，可以进行多次第 2 阶段协商，这分摊了两阶段方法的额外成本。而且，一旦在第 1 阶段建立了 ISAKMP SA，第 2 阶段就可以使用更简单的交换方法。

The ISAKMP SA negotiated during Phase 1 includes the negotiation of the following attributes used for subsequent negotiations:

在第 1 阶段协商的 ISAKMP SA 包括以下用于后续协商的属性：

- An encryption algorithm, such as the Data Encryption Standard (DES)

- 一种加密算法，例如数据加密标准（DES）

- A hash algorithm (MD5 or SHA, as used by AH or ESP)

- 一种哈希算法（MD5 或 SHA，供 AH 或 ESP 使用）

- An authentication method, such as authentication using previously shared keys

- 一种认证方法，例如使用预先共享密钥进行认证

- A Diffie-Hellman group

- 一个 Diffie-Hellman 组

> **[Note / 说明]** Diffie and Hellman were two pioneers in the industry who invented public-key cryptography. In this method, instead of encrypting and decrypting with the same key, data is encrypted using a public key that anyone can know, and decrypted using a private key that is kept secret. A Diffie-Hellman group defines the attributes of how to perform this type of cryptography. Four predefined groups derived from OAKLEY are specified in IKE, and provision is allowed for defining new groups as well.
>
> Diffie 和 Hellman 是该领域的两位先驱，他们发明了公钥密码学。在这种方法中，加密和解密不再使用同一个密钥，而是使用任何人都可获知的公钥来加密数据，并使用保密的私钥来解密数据。Diffie-Hellman 组定义了如何执行这种加密的属性。IKE 中指定了四个源自 OAKLEY 的预定义组，同时也允许定义新组。

Note that even though SAs in general are unidirectional, the ISAKMP SA is established bidirectionally. Once Phase 1 is complete, either device can set up a subsequent SA for AH or ESP using the ISAKMP SA.

请注意，尽管 SA 通常是单向的，但 ISAKMP SA 是双向建立的。一旦第 1 阶段完成，任何一台设备都可以利用该 ISAKMP SA 为 AH 或 ESP 建立后续的 SA。

# Chapter 30: Internet Protocol Mobility Support (Mobile IP) / 第 30 章：因特网协议移动性支持（Mobile IP）

The Internet Protocol (IP) is the most successful network layer protocol in computing due to its many strengths, but it also has some weaknesses, most of which have become more important as networks has evolved over time. Technologies like classless addressing and Network Address Translation (NAT) combat the exhaustion of the IP version 4 (IPv4) address space, while IPsec provides it with the secure communications it lacks. Another weakness of IP is that it was not designed with mobile computers in mind.

由于拥有众多优势，因特网协议（IP）成为计算领域最成功的网络层协议，但它也存在一些缺陷，而且随着网络的发展，其中大多数缺陷变得愈发突出。无分类编址（classless addressing）和网络地址转换（NAT）等技术用于应对 IP 第 4 版（IPv4）地址空间枯竭的问题，而 IPsec 则为其提供了原本缺乏的安全通信能力。IP 的另一大缺陷在于，它在设计之初并未考虑移动计算机的需求。

While mobile devices can certainly use IP, the way that devices are addressed and datagrams routed causes a problem when they are moved from one network to another. At the time IP was developed, computers were large and rarely moved. Today, we have millions of notebook computers and smaller devices, some of which even use wireless networking to connect to the wired network. The importance of providing full IP capabilities for these mobile devices has grown dramatically. To support IP in a mobile environment, a new protocol called IP Mobility Support, or more simply, Mobile IP, was developed.

尽管移动设备当然可以使用 IP，但当设备从一个网络移动到另一个网络时，IP 的设备寻址方式和数据报路由方式就会引发问题。在 IP 开发之初，计算机体积庞大且很少移动。如今，我们拥有数百万台笔记本电脑和更小型的设备，其中一些甚至通过无线网络连接到有线网络。为这些移动设备提供完整 IP 能力的重要性急剧上升。为了在移动环境中支持 IP，人们开发了一种名为 IP 移动性支持（IP Mobility Support）的新协议，简称为 Mobile IP。

In this chapter, I describe the special protocol that was developed to overcome the problems with mobile computers attaching to IP internetworks. I begin with an overview of Mobile IP and a more detailed description of why it was created. I discuss important concepts that define Mobile IP and its general mode of operation. I then move on to some of the specifics of how Mobile IP works. This includes a description of the special Mobile IP addressing scheme, an explanation of how agents are discovered by mobile devices, a discussion of the process of registration with the device’s home agent, and finally, an explanation of how data is encapsulated and routed. I discuss the impact that Mobile IP has on the operation of the TCP/IP Address Resolution Protocol (ARP). I end the chapter by examining some of the efficiency and security issues that come into play when Mobile IP is used.

在本章中，我将介绍为解决移动计算机接入 IP 互联网络时的各种问题而开发的这一专用协议。首先，我将概述 Mobile IP 并更详细地说明其创建背景，接着讨论定义 Mobile IP 的重要概念及其一般工作模式。随后，我将深入介绍 Mobile IP 工作机制的具体细节，包括特殊的 Mobile IP 寻址方案、移动设备发现代理的方式、向设备归属代理（home agent）进行注册的过程，以及数据的封装与路由方式。我还会讨论 Mobile IP 对 TCP/IP 地址解析协议（ARP）运行的影响。最后，我将探讨使用 Mobile IP 时所涉及的一些效率和安全性问题。

> **[Note / 注意]** This section specifically describes how IP mobility support is provided for IPv4 networks. It does not deal with the more specific details for how mobility is implemented in IPv6.
>
> 本节专门介绍如何在 IPv4 网络中提供 IP 移动性支持，不涉及 IPv6 中移动性实现的具体细节。

> **[Background Information / 背景信息]** If you are not familiar with the basics of IP addressing and routing, I strongly suggest reading at least Chapters 16 and 23 before reading about Mobile IP.
>
> 如果你还不熟悉 IP 寻址和路由的基础知识，强烈建议在阅读 Mobile IP 之前先阅读至少第 16 章和第 23 章。

## Mobile IP Overview, History, and Motivation / Mobile IP 概述、历史与动机

Mobile computing has greatly increased in popularity over the past several years, largely due to advances in miniaturization. Today, we can get the power that once required a hulking behemoth of a machine in a notebook PC or even a handheld computer. We also have wireless LAN (WLAN) technologies that easily let a device move from place to place and retain networking connectivity at the data link layer. Unfortunately, IP was developed back in the era of the behemoths, and it isn’t designed to deal gracefully with computers that move around. To understand why IP doesn’t work well in a mobile environment, you must take a look back at how IP addressing and routing work.

过去几年中，移动计算的普及程度大幅提升，这在很大程度上归功于设备小型化技术的进步。如今，过去需要庞然大物般机器才能实现的计算能力，已经可以在笔记本 PC 甚至手持计算机中获得。此外，我们还拥有无线局域网（WLAN）技术，使设备能够轻松地在各地移动并在数据链路层保持网络连接。遗憾的是，IP 诞生于“庞然大物”的时代，在设计上并未考虑如何优雅地应对移动的计算机。要理解为什么 IP 在移动环境中表现不佳，就必须回顾 IP 寻址和路由的工作原理。

### The Problem with Mobile Nodes in TCP/IP / TCP/IP 中移动节点面临的问题

If you’ve read any of the materials in this book on IP addressing—and I certainly hope that you have—you know that IP addresses are fundamentally divided into two portions: a network identifier (network ID) and a host identifier (host ID). The network ID specifies which network a host is on, and the host ID uniquely specifies hosts within a network. This structure is fundamental to datagram routing, because devices use the network ID portion of the destination address of a datagram to determine if the recipient is on a local network or a remote one, and routers use it to determine how to route the datagram.

如果你读过本书中关于 IP 寻址的内容（我当然希望你读过），就会知道 IP 地址从根本上分为两部分：网络标识符（network ID）和主机标识符（host ID）。网络 ID 指明主机位于哪个网络，而主机 ID 在网络内唯一标识各台主机。这一结构是数据报路由的基础，因为设备利用数据报目的地址中的网络 ID 部分来判断接收方位于本地网络还是远程网络，路由器也利用它来决定如何路由该数据报。

This is a great system, but it has one critical flaw: The IP address is tied tightly to the network where the device is located. Most devices never (or at least rarely) change their attachment point to the network, so this is not a problem for them, but it is certainly an issue for a mobile device. When the mobile device travels away from its home location, the system of routing based on IP address breaks. This is illustrated in Figure 30-1.

这是一个非常出色的系统，但它有一个致命缺陷：IP 地址与设备所在的网络紧密绑定。大多数设备从不（或至少很少）改变其网络接入点，因此这对它们来说不是问题；但对于移动设备而言，这无疑是个大问题。当移动设备离开其归属位置时，基于 IP 地址的路由体系就会失效。图 30-1 展示了这一情况。

The tight binding of network ID and host IP address means that there are only two real options under conventional IP when a mobile device moves from one network to another:

网络 ID 与主机 IP 地址的紧密绑定意味着，在传统 IP 下，当移动设备从一个网络移动到另一个网络时，实际上只有两种可行的选择：

- **Change IP Address:** We can change the IP address of the host to a new address that includes the network ID of the network to which it is moving.

  **更改 IP 地址：** 我们可以将主机的 IP 地址更改为一个包含其目标网络之网络 ID 的新地址。

- **Decouple IP Routing from Address:** We can change the way routing is done for the device, so that instead of routers sending datagrams to a device based on its network ID, they route based on its entire address.

  **将 IP 路由与地址解耦：** 我们可以改变该设备的路由方式，使路由器不再根据网络 ID 向设备发送数据报，而是根据其完整地址进行路由。

![Figure 30-1: The main problem with mobile devices on IP internetworks — In this example, a mobile device (the notebook PC) has been moved from its home network in London to another network in Tokyo. A remote client (upper left) decides to send a datagram to the mobile device. However, it has no idea the device has moved. Since it sends by using the mobile node’s home address, 71.13.204.20, its request is routed to the router responsible for that network, which is in London. The mobile device isn’t there, so the router can’t deliver it. Mobile IP solves this problem by giving mobile devices and routers the capability to forward datagrams from one location to another. / 图 30-1：IP 互联网络中移动设备的主要问题——在此示例中，移动设备（笔记本 PC）已从其位于伦敦的归属网络移动到东京的另一个网络。远程客户端（左上角）决定向该移动设备发送一个数据报，但它完全不知道设备已经移动。由于它使用的是移动节点的归属地址 71.13.204.20 进行发送，其请求被路由到负责该网络的路由器，即位于伦敦的路由器。由于移动设备不在那里，路由器无法交付该数据报。Mobile IP 通过赋予移动设备和路由器将数据报从一个位置转发到另一个位置的能力来解决这一问题。](images/fig_30_1.png)

These both seem like viable options at first glance, and if only a few devices tried them, they might work. Unfortunately, they are both inefficient, often impractical, and neither is scalable (practical when thousands or millions of devices try them) for these reasons:

乍看之下，这两种方案似乎都行得通；如果只有少数设备尝试，它们或许能奏效。但不幸的是，由于以下原因，这两种方案既低效又往往不切实际，而且都不具备可扩展性（在数千或数百万台设备同时使用时难以实际运作）：

- Changing the IP address each time a device moves is time-consuming and normally requires manual intervention. In addition, the entire TCP/IP stack would need to be restarted, thereby breaking any existing connections.

  每次设备移动时更改 IP 地址十分耗时，而且通常需要人工干预。此外，整个 TCP/IP 协议栈都需要重新启动，从而中断所有现有连接。

- If we change the mobile device’s IP address, how do we communicate the change of address to other devices on the Internet? These devices will only have the mobile node’s original home address, which means they won’t be able to find it, even if we give it a new address matching its new location.

  如果我们更改了移动设备的 IP 地址，又该如何将地址变更通知因特网上的其他设备呢？这些设备只知道移动节点原来的归属地址，这意味着即便我们为其分配了与新位置匹配的新地址，它们也无法找到它。

- Routing based on the entire address of a host would mean the entire Internet would be flooded with routing information for each and every mobile computer. Considering how much trouble has gone into developing technologies like classless addressing to reduce routing table entries, it’s obvious this is a Pandora’s box no one wants to touch.

  基于主机完整地址进行路由将意味着整个因特网都会被每一台移动计算机的路由信息所淹没。考虑到人们为了减少路由表条目而在开发无分类编址等技术上付出了多少心血，这显然是一个谁都不想打开的潘多拉魔盒。

> **[Key Concept / 核心概念]** The basic problem with supporting mobile devices in IP internetworks is that routing is performed using the IP address. This means the IP address of a device is tied to the network where that device is located. If a device changes networks, data sent to its old address cannot be delivered by conventional means. Traditional work-arounds, such as routing by the full IP address or changing IP addresses manually, often create more problems.
>
> 在 IP 互联网络中支持移动设备的基本问题在于，路由是使用 IP 地址进行的。这意味着设备的 IP 地址与其所在网络紧密绑定。如果设备更换了网络，发送给其旧地址的数据就无法通过常规方式交付。传统的变通办法（如按完整 IP 地址路由或手动更改 IP 地址）往往会带来更多问题。

### The Solution: Mobile IP / 解决方案：Mobile IP

The solution to these difficulties was to define a new protocol especially to support mobile devices, which adds to the original IP. This protocol, called IP Mobility Support for IPv4, was first defined in RFC 2002, was updated in RFC 3220, and is now described in RFC 3344. The formal name given in that document title is rather long; the technology is more commonly called Mobile IP, both in the RFC itself and by networking professionals.

解决这些困难的方法是在原有 IP 的基础上，专门定义一个支持移动设备的新协议。该协议名为“IPv4 的 IP 移动性支持”（IP Mobility Support for IPv4），最初定义于 RFC 2002，后在 RFC 3220 中更新，目前描述于 RFC 3344 中。该文档标题给出的正式名称相当冗长，无论在 RFC 本身还是在网络专业人员口中，这项技术通常都被称为 Mobile IP。

To ensure its success, Mobile IP’s designers had to meet a number of important goals. The resulting protocol has these key attributes and features:

为确保成功，Mobile IP 的设计者必须实现若干重要目标。最终形成的协议具有以下关键属性和特性：

- **Seamless Device Mobility Using Existing Device Address:** Mobile devices can change their physical network attachment method and location while continuing to use their existing IP address.

  **使用现有设备地址实现无缝设备移动性：** 移动设备可以改变其物理网络接入方式和位置，同时继续使用其原有的 IP 地址。

- **No New Addressing or Routing Requirements:** The overall scheme for addressing and routing as in regular IP is maintained. IP addresses are still assigned in the conventional way by the owner of each device. No new routing requirements are placed on the internetwork, such as host-specific routes.

  **无新的寻址或路由要求：** 保留与常规 IP 相同的总体寻址和路由方案。IP 地址仍由各设备所有者按常规方式分配。不会对互联网络施加诸如特定主机路由之类的新路由要求。

- **Interoperability:** Mobile IP devices can still send to and receive from existing IP devices that do not know how Mobile IP works, and vice versa.

  **互操作性：** Mobile IP 设备仍然可以与不了解 Mobile IP 工作原理的现有 IP 设备互相收发数据，反之亦然。

- **Layer Transparency:** The changes made by Mobile IP are confined to the network layer. Transport layer and higher-layer protocols and applications are able to function as in regular IPv4, and existing connections can even be maintained across a move.

  **层次透明性：** Mobile IP 所做的更改仅限于网络层。传输层及更高层的协议和应用程序能够像在常规 IPv4 中一样运行，现有连接甚至可以在移动过程中得以保持。

- **Limited Hardware Changes:** Changes are required to the mobile device’s software as well as to routers used directly by the mobile device. Other devices, however, do not need changes, including routers between the ones on the home and visited networks.

  **有限的硬件/设备更改：** 仅需更改移动设备的软件以及移动设备直接使用的路由器。其他设备则无需任何更改，包括位于归属网络和拜访网络路由器之间的所有中间路由器。

- **Scalability:** Mobile IP allows a device to change from any network to any other, and supports this for an arbitrary number of devices. The scope of the connection change can be global; you could detach a notebook from an office in London and move it to Australia or Brazil, for example, and it will work the same as if you took it to the office next door.

  **可扩展性：** Mobile IP 允许设备从任意网络切换到任意其他网络，并支持任意数量的设备。连接变更的范围可以是全球性的；例如，你可以将一台笔记本电脑从伦敦的办公室断开并带到澳大利亚或巴西，其工作方式就像你把它拿到隔壁办公室一样。

- **Security:** Mobile IP works by redirecting messages, and includes authentication procedures to prevent an unauthorized device from causing problems.

  **安全性：** Mobile IP 通过重定向消息来工作，并包含身份验证过程，以防止未经授权的设备引发问题。

Mobile IP accomplishes these goals by implementing a forwarding system for mobile devices. When a mobile unit is on its home network, it functions normally. When it moves to a different network, datagrams are sent from its home network to its new location. This allows normal hosts and routers that don’t know about Mobile IP to continue to operate as if the mobile device had not moved. Special support services are required to implement Mobile IP; these services allow activities such as letting a mobile device determine where it is, telling the home network where to forward messages, and more.

Mobile IP 通过为移动设备实现一套转发系统来达成这些目标。当移动单元位于其归属网络时，它按正常方式运行。当它移动到另一个网络时，数据报会从其归属网络发送到它的新位置。这使得不了解 Mobile IP 的普通主机和路由器能够像移动设备没有移动一样继续工作。实现 Mobile IP 需要特殊的支持服务，这些服务使移动设备能够执行诸如确定自身所在位置、告知归属网络应将消息转发到何处等操作。

> **[Key Concept / 核心概念]** Mobile IP solves the problems associated with devices that change network locations by setting up a system whereby datagrams sent to the mobile node’s home location are forwarded to it wherever it may be located. It is particularly useful for wireless devices, but can be used for any device that moves between networks periodically.
>
> Mobile IP 通过建立一套系统来解决设备更换网络位置所带来的问题，该系统将发送至移动节点归属位置的数据报转发到移动节点当前所在的任何位置。它对无线设备尤其有用，但也适用于任何定期在网络之间移动的设备。

Mobile IP is often associated with wireless networks, since devices using WLAN technology can move so easily from one network to another. However, it wasn’t designed specifically for wireless. It can be equally useful for moving from an Ethernet network in one building to a network in another building, city, or country. Mobile IP can be of great benefit in numerous applications for traveling salespeople, consultants who visit client sites, administrators who walk around a campus troubleshooting problems, and many more.

Mobile IP 常常与无线网络联系在一起，因为使用 WLAN 技术的设备可以非常轻松地从一个网络移动到另一个网络。然而，它并非专门为无线网络设计。对于从一栋建筑中的以太网移动到另一栋建筑、另一个城市或另一个国家的网络，它同样非常有用。在许多应用场景中，Mobile IP 都能为出差的销售人员、走访客户现场的顾问、在园区内四处排查故障的管理员等带来极大便利。

### Limitations of Mobile IP / Mobile IP 的局限性

It’s important to realize that Mobile IP has certain limitations in its usefulness in a wireless environment. It was designed to handle the mobility of devices, but only relatively infrequent mobility. This is due to the work involved with each change. This overhead isn’t a big deal when you move a computer once a week, once a day, or even once an hour. It can be an issue for “real-time” mobility, such as roaming in a wireless network, where handoff functions operating at the data link layer may be more suitable. Mobile IP was designed under the specific assumption that the attachment point would not change more than once per second.

必须认识到，Mobile IP 在无线环境中的实用性存在一定局限。它虽然旨在处理设备的移动性，但仅适用于相对不频繁的移动。这是因为每次位置变更都需要执行一系列工作。当你每周、每天甚至每小时移动一次计算机时，这种开销算不了什么；但对于“实时”移动性（例如在无线网络中漫游）而言，这可能会成为问题，此时在数据链路层运行的切换（handoff）功能可能更为合适。Mobile IP 的设计明确假设接入点的变更频率不超过每秒一次。

Mobile IP is intended to be used with devices that maintain a static IP configuration. Since the device needs to be able to always know the identity of its home network and normal IP address, it is much more difficult to use it with a device that obtains an IP address dynamically, using something like the Dynamic Host Configuration Protocol (DHCP).

Mobile IP 旨在用于保持静态 IP 配置的设备。由于设备需要始终知道其归属网络的身份和常规 IP 地址，因此它很难用于通过动态主机配置协议（DHCP）等方式动态获取 IP 地址的设备。

## Mobile IP Concepts and General Operation / Mobile IP 概念与一般工作机制

I like analogies because they provide a way of explaining often dry technical concepts in terms that you can relate to. The problem of mobile devices in an IP internetwork can easily be compared to a real-life mobility and information transmission problem: mail delivery for those who travel.

我喜欢打比方，因为这能用你容易产生共鸣的方式来解释通常枯燥的技术概念。IP 互联网络中的移动设备问题，可以很容易地类比为现实生活中的一种移动与信息传递问题：出差人员的邮件投递。

Suppose you are a consultant working for a large corporation with many offices. Your home office is in London, England, and you spend about half your time there. The rest of the time is split between other offices in, say, Rome, Tokyo, New York City, and Toronto. You also occasionally visit client sites that can be just about anywhere in the world. You may be at these remote locations for weeks at a time.

假设你是一家拥有众多办事处的大型公司的顾问。你的常驻办事处（大本营）在英国伦敦，你大约一半的时间待在那里，其余时间则分配在罗马、东京、纽约和多伦多等其他办事处。你偶尔还会前往世界任何地方的客户现场，并且可能一次在这些远程地点待上好几周。

The problem is how do you arrange things so that you can receive your mail regardless of your location? You have the same problem that regular IP has with a mobile device, and without taking special steps, you have the same two unsatisfactory options for resolving it: address changing or decoupling routing from your address. You can’t change your address each time you move because you would be modifying it constantly; by the time you told everyone about your new address, it would change again. And you certainly can’t “decouple” the routing of mail from your address, unless you want to set up your own postal system!

问题在于，该如何安排才能确保无论身处何地都能收到信件？你面临着与常规 IP 处理移动设备时完全相同的问题。如果不采取特殊措施，你同样只有两种令人不满意的解决选项：更改地址，或者将路由与地址解耦。你不可能每次移动都更改地址，因为那样你就得不停地修改它；等你把新地址告诉所有人时，它可能又变了。而且，除非你想自己建一套邮政系统，否则你当然也无法将信件路由与地址“解耦”！

The solution to this dilemma is mail forwarding. Let’s say that you leave London for Tokyo for a couple of months. You tell the London post office (PO) that you will be in Tokyo. They intercept mail headed for your normal London address, relabel it, and forward it to Tokyo. Depending on where you are staying, this mail might be redirected either straight to a new address in Tokyo or to a Tokyo PO where you can pick it up. If you leave Tokyo to go to another city, you just call the London PO and tell them your new location. When you come home, you cancel the forwarding and get your mail as always. (Yes, I’m assuming London and Tokyo each have only one PO.)

解决这一困境的办法是邮件转寄。假设你离开伦敦去东京待上几个月。你告知伦敦邮局（PO）你将在东京。他们会拦截寄往你常规伦敦地址的信件，重新贴上标签，然后转寄到东京。根据你的住宿情况，这些信件可能会直接重定向到你在东京的新地址，或者送到东京邮局供你自取。如果你离开东京前往另一个城市，只需给伦敦邮局打个电话告知你的新位置即可。当你返回伦敦时，取消转寄并像往常一样收信。（是的，这里我假设伦敦和东京各自只有一个邮局。）

The advantages of this system are many. It is relatively simple to understand and implement. It is also transparent to everyone who sends you mail; they still send to you in London and it gets wherever it needs to go. And handling of the forwarding mechanism is done only by the London PO and possibly the PO where you are presently located; the rest of the postal system doesn’t even know anything out of the ordinary is going on.

这种系统的优点很多。它相对容易理解和实现；对所有给你寄信的人来说也是透明的——他们仍然把信寄到伦敦，而信件最终会到达需要去的地方；而且转寄机制仅由伦敦邮局以及可能由你当前所在地的邮局负责处理，邮政系统的其余部分甚至根本不知道发生了什么特别的事情。

There are some disadvantages, too. The London PO may allow occasional forwarding for free, but would probably charge you if you did this on a regular basis. You might also need a special arrangement in the city you travel to. You need to keep communicating with your home PO each time you move. And every piece of mail must be sent through the system twice—first to London and then to wherever you are located—which is inefficient.

当然，这种系统也有一些缺点。伦敦邮局或许允许偶尔免费转寄，但如果你经常这么做，它很可能会向你收费。你可能还需要在前往的城市做特殊安排。每次移动时，你都必须不断与归属地的邮局保持沟通。此外，每一封信都必须在系统中传递两次——先到伦敦，再转寄到你所在的位置——这显然是低效的。

Mobile IP works in a manner very similar to the mail-forwarding system I just described. The traveling consultant is the device that goes from network to network. Each network can be considered like a different city, and the internetwork of routers is like the postal system. The router that connects any network to the Internet is like that network’s post office, from an IP perspective.

Mobile IP 的工作方式与我刚才描述的邮件转寄系统非常相似。四处出差的顾问就是在不同网络之间移动的设备。每个网络都可以看作一座不同的城市，由路由器组成的互联网络就像是邮政系统。从 IP 的角度来看，将任意网络连接到因特网的路由器就像是该网络的邮局。

The mobile node is normally resident on its home network, which is the one that is indicated by the network ID in its IP address. Devices on the internetwork always route using this address, so the pieces of “mail” (datagrams) always arrive at a router at the device’s “home.” When the device travels to another network, the home router (“post office”) intercepts these datagrams and forwards them to the device’s current address. It may send them straight to the device using a new, temporary address, or it may send them to a router on the device’s current network (the “other post office” or Tokyo in our analogy) for final delivery. You can see an overview of Mobile IP operation in Figure 30-2.

移动节点通常驻留在其归属网络上，即其 IP 地址中的网络 ID 所指明的那个网络。互联网络上的设备总是使用这个地址进行路由，因此这些“信件”（数据报）总是先到达位于设备“家”中的路由器。当设备移动到另一个网络时，归属路由器（“邮局”）会拦截这些数据报并将其转发到设备的当前地址。它可能会使用一个新的临时地址将数据报直接发送给设备，也可能会将其发送给设备当前所在网络上的路由器（即我们类比中的“另一个邮局”或东京邮局）进行最终交付。你可以在图 30-2 中看到 Mobile IP 运行机制的概览。

![Figure 30-2: General operation of Mobile IP — This diagram is similar to Figure 30-1, except that it shows Mobile IP implemented. The mobile node’s home router serves as home agent, and the router in Tokyo serves as the foreign agent. The mobile has been assigned a temporary “care-of” address to use while in Tokyo (which in this case is a co-located care-of address, meaning that it is assigned directly to the mobile node. Figure 30-3 shows the same example using the other type of care-of address). In step 1, the remote client sends a datagram to the mobile using its home address, as in normal TCP/IP. It arrives in London as usual. In step 2, the home agent encapsulates that datagram in a new one and sends it to the mobile node in Tokyo. / 图 30-2：Mobile IP 的一般工作机制——此图与图 30-1 类似，不同之处在于它展示了已实现 Mobile IP 的情形。移动节点的归属路由器充当归属代理（home agent），东京的路由器充当外地代理（foreign agent）。移动节点在东京期间被分配了一个临时的“转交”地址（care-of address）（在本例中为同址转交地址，即直接分配给移动节点的地址；图 30-3 展示了使用另一种转交地址的相同示例）。在步骤 1 中，远程客户端像在常规 TCP/IP 中一样，使用移动节点的归属地址向其发送数据报，该数据报照常到达伦敦。在步骤 2 中，归属代理将该数据报封装到一个新的数据报中，并发送给位于东京的移动节点。](images/fig_30_2.png)

### Mobile IP Device Roles / Mobile IP 设备角色

As you can see, just as mail forwarding requires support from one or more POs, Mobile IP requires the help of two routers. The following special names are given to the three main players that implement the protocol (also shown in Figure 30-2):

正如你所见，就像邮件转寄需要一个或多个邮局的支持一样，Mobile IP 也需要两台路由器的协助。实现该协议的三个主要参与者被赋予了以下专用名称（如图 30-2 所示）：

- **Mobile Node:** This is the mobile device, the one moving around the internetwork.

  **移动节点（Mobile Node，MN）：** 即在互联网络中四处移动的移动设备。

- **Home Agent:** This is a router on the home network that is responsible for catching datagrams intended for the mobile node and forwarding them to it when it is traveling. It also implements other support functions that are necessary to run the protocol.

  **归属代理（Home Agent，HA）：** 位于归属网络上的路由器，负责在移动节点外出期间捕获发往它的数据报并将其转发给它。它还实现运行该协议所需的其他支持功能。

- **Foreign Agent:** This is a router on the network to which the mobile node is currently attached. It serves as a “home away from home” for the mobile node, and normally acts as its default router and implements Mobile IP functions. Depending on the mode of operation, it may receive forwarded datagrams from the home agent and forward them to the mobile node. It also supports the sharing of mobility information to make Mobile IP operate. The foreign agent may not be required in some Mobile IP implementations but is usually considered part of how the protocol operates.

  **外地代理（Foreign Agent，FA）：** 位于移动节点当前所接入网络上的路由器。它充当移动节点的“异乡之家”，通常作为其默认路由器并实现 Mobile IP 功能。根据工作模式的不同，它可能会从归属代理接收转发的数据报，再将其转发给移动节点。它还支持共享移动性信息以维持 Mobile IP 的运行。在某些 Mobile IP 实现中可能不需要外地代理，但它通常被视为该协议运行机制的一部分。

> **[Key Concept / 核心概念]** Mobile IP operates by setting up the TCP/IP equivalent of a mail-forwarding system. A router on a mobile node’s home network serves as the mobile device’s home agent, and one on its current network acts as the foreign agent. The home agent receives datagrams destined for the mobile’s normal IP address and forwards them to the mobile node’s current location, either directly or by sending the datagrams to the foreign agent. The home agent and foreign agent are also responsible for various communication and setup activities that are required for Mobile IP to work.
>
> Mobile IP 通过建立一套相当于 TCP/IP 版邮件转寄系统的机制来运行。移动节点归属网络上的一台路由器充当该移动设备的归属代理，其当前所在网络上的一台路由器充当外地代理。归属代理接收发往移动设备常规 IP 地址的数据报，并将其转发到移动节点的当前位置——既可以直接发送，也可以先发送给外地代理。归属代理和外地代理还负责 Mobile IP 正常运行所需的各种通信和设置工作。

### Mobile IP Functions / Mobile IP 功能

An important difference between Mobile IP and this mail-forwarding example is one that represents the classic distinction between people and computers: People are smart, and computers are not. When the consultant is traveling in Tokyo, he always knows he’s in Tokyo and that his mail is being forwarded. He knows that he must deal with the Tokyo PO to get his mail. The PO in London knows what forwarding is all about and how to do it. The traveler and the POs can communicate easily using the telephone.

Mobile IP 与上述邮件转寄示例之间有一个重要区别，它体现了人与计算机之间的经典差异：人是聪明的，而计算机不是。当顾问在东京出差时，他始终知道自己在东京，也知道自己的信件正在被转寄。他知道必须与东京邮局打交道才能取信。伦敦邮局也清楚转寄是怎么回事以及该如何操作。旅行者和邮局之间可以轻松通过电话沟通。

In contrast, in the computer world, when a device travels using Mobile IP, things are more complicated. Let’s suppose the consultant flies to Tokyo, turns on his notebook, and plugs it in to the network. When the notebook is first turned on, it has no clue what is going on. The notebook has to figure out that it is in Tokyo. It needs to find a foreign agent in Tokyo. It needs to know what address to use while in Tokyo. It needs to communicate with its home agent back in London to tell it that it is in Tokyo and that the agent should start forwarding datagrams. Furthermore, it must accomplish its communication without any telephone.

相比之下，在计算机世界中，当设备使用 Mobile IP 移动时，情况要复杂得多。假设顾问飞到东京，打开笔记本电脑并接入网络。笔记本刚开机时，对发生的一切一无所知。它必须自行判断自己身处东京；它需要找到东京的外地代理；它需要知道在东京期间该使用什么地址；它还需要与远在伦敦的归属代理通信，告知对方自己现在在东京，归属代理应当开始转发数据报。而且，它必须在没有任何“电话”的情况下完成所有这些通信。

To this end, Mobile IP includes a host of special functions that are used to set up and manage datagram forwarding. To see how these support functions work, let’s look at the general operation of Mobile IP as a simplified series of steps:

为此，Mobile IP 包含了一系列用于建立和管理数据报转发的特殊功能。为了解这些支持功能如何协同工作，让我们将 Mobile IP 的一般运行过程简化为以下几个步骤：

1. **Agent Communication:** The mobile node finds an agent on its local network by engaging in the Agent Discovery process. It listens for Agent Advertisement messages that are sent out by agents, and from this it can determine where it is located. If it doesn’t hear these messages it can ask for one using an Agent Solicitation message.

   **代理通信（Agent Communication）：** 移动节点通过代理发现（Agent Discovery）过程在本地网络上查找代理。它监听代理发出的代理通告（Agent Advertisement）消息，并据此确定自身所处的位置。如果未收到此类消息，它可以通过发送代理请求（Agent Solicitation）消息来请求代理发送通告。

2. **Network Location Determination:** The mobile node determines whether it is on its home network or on a foreign one by looking at the information in the Agent Advertisement message.

   **网络位置判定（Network Location Determination）：** 移动节点通过查看代理通告消息中的信息，判断自己位于归属网络还是外地网络。

If it is on its home network, it functions using regular IP. To show how the rest of the process works, let’s say the device sees that it just moved to a foreign network. The remaining steps are as follows:

如果它位于归属网络，就会按常规 IP 方式运行。为了说明其余过程如何工作，假设该设备发现自己刚刚移动到了一个外地网络，那么接下来的步骤如下：

1. **Care-Of Address Acquisition:** The device obtains a temporary address called a care-of address. This either comes from the Agent Advertisement message from the foreign agent or through some other means. This address is used only as the destination point for forwarding datagrams, and for no other purpose.

   **转交地址获取（Care-Of Address Acquisition）：** 设备获取一个称为转交地址（care-of address，CoA）的临时地址。该地址要么来自外地代理的代理通告消息，要么通过其他方式获得。此地址仅用作转发数据报的目的地，不作其他用途。

2. **Agent Registration:** The mobile node informs the home agent on its home network of its presence on the foreign network and enables datagram forwarding by registering with the home agent. This may be done either directly between the node and the home agent or indirectly using the foreign agent as a conduit.

   **代理注册（Agent Registration）：** 移动节点向其归属网络上的归属代理注册，以此通知归属代理自己当前位于外地网络，并启用数据报转发功能。这一过程既可以直接在移动节点与归属代理之间完成，也可以以外地代理为中介间接完成。

3. **Datagram Forwarding:** The home agent captures datagrams intended for the mobile node and forwards them. It may send them either directly to the node or indirectly to the foreign agent for delivery, depending on the type of care-of address in use.

   **数据报转发（Datagram Forwarding）：** 归属代理捕获发往移动节点的数据报并将其转发。根据所使用的转交地址类型，它可能将数据报直接发送给移动节点，也可能间接发送给外地代理再由其交付。

Datagram forwarding continues until the current agent registration expires. The device can then renew it. If it moves again, it repeats the process to get a new care-of address and then registers its new location with the home agent. When the mobile node returns to its home network, it deregisters to cancel datagram forwarding and resumes normal IP operation.

数据报转发会一直持续，直到当前代理注册过期。届时设备可以续期。如果设备再次移动，它会重复上述过程以获取新的转交地址，然后向归属代理注册其新位置。当移动节点返回其归属网络时，它会执行注销（deregister）操作以取消数据报转发，并恢复正常的 IP 运行模式。

The following sections look in more detail at the functions summarized in each of the previous steps.

接下来的各节将更详细地探讨前面每个步骤所概述的功能。

## Mobile IP Addressing: Home and Care-Of Addresses / Mobile IP 寻址：归属地址与转交地址

Just as most of us have only a single address used for mail, most IP devices have only a single address. Our traveling consultant, however, needs to have two addresses; a normal one and one that is used while he is away. Continuing the earlier analogy, the Mobile IP–equipped notebook the consultant carries needs to have two addresses:

正如我们大多数人只有一个收信地址一样，大多数 IP 设备也只有一个地址。然而，我们那位出差的顾问需要两个地址：一个常规地址，以及一个外出期间使用的地址。延续之前的类比，顾问携带的支持 Mobile IP 的笔记本电脑也需要两个地址：

- **Home Address:** The normal, permanent IP address assigned to the mobile node. This is the address used by the device on its home network, and the one to which datagrams intended for the mobile node are always sent.

  **归属地址（Home Address）：** 分配给移动节点的常规、永久 IP 地址。这是该设备在其归属网络上使用的地址，也是发往该移动节点的数据报始终使用的目的地址。

- **Care-Of Address:** A secondary, temporary address used by a mobile node while it is traveling away from its home network. It is a normal 32-bit IP address in most respects, but is used only by Mobile IP for forwarding IP datagrams and for administrative functions. Higher layers never use it, nor do regular IP devices when creating datagrams.

  **转交地址（Care-Of Address）：** 移动节点在离开归属网络外出期间使用的辅助性临时地址。在大多数方面，它是一个普通的 32 位 IP 地址，但仅由 Mobile IP 用于转发 IP 数据报和执行管理功能。高层协议从不使用它，常规 IP 设备在创建数据报时也从不使用它。

The care-of address is a slightly tricky concept. There are two different types, which correspond to two distinctly different methods of forwarding datagrams from the home agent router.

转交地址是一个略显微妙的概念。它有两种不同类型，对应于从归属代理路由器转发数据报的两种截然不同的方法。

### Foreign Agent Care-Of Address / 外地代理转交地址

The care-of address is provided by a foreign agent in its Agent Advertisement message. It is, in fact, the IP address of the foreign agent itself. When this type of care-of address is used, all datagrams captured by the home agent are not relayed directly to the mobile node, but indirectly to the foreign agent, which is responsible for final delivery. In this arrangement, the mobile node has no distinct IP address valid on the foreign network, so this is typically done using a layer 2 technology. This arrangement is illustrated in Figure 30-3.

这种转交地址由外地代理在其代理通告消息中提供，实际上就是外地代理自身的 IP 地址。当使用这种类型的转交地址时，归属代理捕获的所有数据报都不会直接中继给移动节点，而是间接发送给外地代理，再由外地代理负责最终交付。在这种安排下，移动节点在外地网络上没有独立有效的 IP 地址，因此最终交付通常借助第 2 层（数据链路层）技术完成。图 30-3 展示了这种安排。

![Figure 30-3: Mobile IP operation with a foreign agent care-of address — This diagram is similar to Figure 30-2, except that instead of the mobile node having a co-located (distinct) IP address, here the mobile node is using a foreign agent care-of address. This means that the node’s care-of address is actually that of the foreign agent itself. Step 1 is the same as in Figure 30-2, but in step 2, the home agent forwards not to the mobile node directly, but to the foreign agent (since that router is the one whose IP address the mobile is using). In step 3, the foreign agent strips off the home agent’s packaging and delivers the original datagram to the mobile node. This is typically done using whatever layer 2 (LAN or WLAN) technology connects the mobile node and foreign agent. / 图 30-3：使用外地代理转交地址的 Mobile IP 工作机制——此图与图 30-2 类似，但移动节点不再拥有同址（独立的）IP 地址，而是使用外地代理转交地址。这意味着该节点的转交地址实际上就是外地代理本身的地址。步骤 1 与图 30-2 相同，但在步骤 2 中，归属代理不是直接转发给移动节点，而是转发给外地代理（因为移动节点使用的正是该路由器的 IP 地址）。在步骤 3 中，外地代理剥离归属代理添加的封装，并将原始数据报交付给移动节点。这通常通过连接移动节点与外地代理的任何第 2 层（LAN 或 WLAN）技术完成。](images/fig_30_3.png)

In the consultant analogy, this type of care-of address is like forwarding from the London PO to the Tokyo PO. The London personnel would take a letter for John Smith sent to his London address, and repackage it for delivery to John Smith, care of the Tokyo post office. The Tokyo PO (or John Smith himself) would need to worry about the last leg of the delivery.

在顾问的类比中，这种转交地址就好比从伦敦邮局转寄到东京邮局。伦敦邮局工作人员会拿起寄给 John Smith 伦敦地址的信件，重新打包并注明“寄交东京邮局转 John Smith”。东京邮局（或 John Smith 本人）则负责解决最后一段的投递。

### Co-Located Care-Of Address / 同址转交地址

The co-located care-of address is assigned directly to the mobile node using some means that is external to Mobile IP. For example, it may be assigned on the foreign network manually, or it may be assigned automatically using DHCP. In this situation, the care-of address is used to forward traffic from the home agent directly to the mobile node. This was the type of address shown earlier in Figure 30-2.

同址转交地址（co-located care-of address）是通过 Mobile IP 之外的某种方式直接分配给移动节点的。例如，它可以在外地网络上手动分配，也可以通过 DHCP 自动分配。在这种情况下，转交地址用于将流量从归属代理直接转发给移动节点。这正是前面图 30-2 中所展示的地址类型。

In the consultant analogy, this is like John Smith obtaining a temporary address for his use while in Tokyo. The London PO would forward directly to his Tokyo address. They would not specifically send it to the Tokyo PO (although that PO would handle the mail at some point).

在顾问的类比中，这就像 John Smith 在东京期间为自己申请了一个临时地址。伦敦邮局会直接把信件转寄到他的东京地址，而不会特意发给东京邮局（尽管该邮局在某个环节仍会经手这封信）。

> **[Key Concept / 核心概念]** In Mobile IP, each mobile device uses a temporary care-of address while on a foreign network. A co-located care-of address is one that is assigned directly to the mobile node and enables direct delivery of datagrams to the node. The alternative is to use a foreign agent care-of address. In this situation, the mobile node actually uses the IP address of the foreign agent. Datagrams are sent to the foreign agent, which delivers them to the mobile node.
>
> 在 Mobile IP 中，每个移动设备在外地网络上都会使用一个临时的转交地址。同址转交地址是直接分配给移动节点的地址，可实现将数据报直接交付给该节点。另一种选择是使用外地代理转交地址，在这种情况下，移动节点实际上借用外地代理的 IP 地址，数据报先发送给外地代理，再由外地代理交付给移动节点。

### Advantages and Disadvantages of the Care-Of Address Types / 两种转交地址类型的优缺点

The foreign agent care-of address is considered the type used in classic Mobile IP, where there is both a home agent and a foreign agent. While it seems less efficient than the co-located address method, it offers some important advantages, a key one being that the same foreign agent care-of address can be used for all mobile nodes visiting that network. Datagrams for all mobile nodes on that network are sent to the foreign agent, which completes the delivery to the individual nodes. Since the mobile nodes use the foreign agent’s address, no extra addresses or extra work is required for each mobile node.

外地代理转交地址被视为经典 Mobile IP（同时存在归属代理和外地代理）中所采用的类型。虽然它看起来不如同址转交地址方式高效，但它具有一些重要优势，其中一个关键优势是：同一个外地代理转交地址可供所有访问该网络的移动节点共同使用。发往该网络上所有移动节点的数据报都会发送到外地代理，再由外地代理完成向各个节点的交付。由于移动节点使用的是外地代理的地址，因此无需为每个移动节点分配额外地址或执行额外工作。

The co-located care-of address has the advantage that traffic can be forwarded directly from the home agent to the mobile node. In this type of arrangement, it is possible for a Mobile IP device to travel to a foreign network where there is no Mobile IP–aware router to act as a foreign agent. This does mean, however, that the Mobile IP implementation must include all the functions of communicating with the home agent that the foreign agent normally performs.

同址转交地址的优势在于，流量可以从归属代理直接转发到移动节点。在这种安排下，Mobile IP 设备可以移动到没有支持 Mobile IP 的路由器充当外地代理的外地网络。不过，这也意味着移动节点上的 Mobile IP 实现必须自己包含原本通常由外地代理执行的、与归属代理通信的所有功能。

When co-located care-of addresses are used, an issue is how the temporary address is obtained. In many foreign networks, automatic assignment of an IP address using something like DHCP may be possible, but if not, a temporary IP address would need to be assigned. Either way, some of the foreign network’s limited IP address space would need to be set aside for mobile nodes, each of which would use an address while present on the network. In some cases, this could lead to an address depletion issue.

使用同址转交地址时，一个问题是该如何获取临时地址。在许多外地网络中，可能可以通过 DHCP 之类的机制自动分配 IP 地址；但如果不行，就需要手动分配一个临时 IP 地址。无论哪种方式，外地网络都必须从其有限的 IP 地址空间中划出一部分专门留给移动节点使用，每个移动节点在该网络停留期间都会占用一个地址。在某些情况下，这可能会导致地址枯竭问题。

Foreign agent care-of addressing is usually preferred due to its more automatic nature, when a foreign agent is present on the visited network. Considering that all datagrams will need to go through some router on the foreign network to reach the mobile node anyway, we might as well save the extra IP addresses. Co-located care-of addresses would be used when there is no foreign agent, or might be practical for long-term connections even when a foreign agent is present.

当拜访网络上存在外地代理时，通常更倾向于使用外地代理转交寻址，因为它更加自动化。考虑到所有数据报反正都需要经过外地网络上的某台路由器才能到达移动节点，我们不妨省下额外的 IP 地址。同址转交地址则用于没有外地代理的情况，或者在有外地代理的情况下，对于需要长期维持的连接也可能比较实用。

> **[Key Concept / 核心概念]** In Mobile IP, co-located care-of addresses have the advantage of flexibility, but require each device to have a unique IP address on the remote network. Foreign agent care-of addresses have the chief advantage of allowing many mobile devices on a foreign network without each requiring a distinct IP address.
>
> 在 Mobile IP 中，同址转交地址的优势在于灵活性高，但要求每台设备在远程网络上都拥有唯一的 IP 地址；外地代理转交地址的主要优势则是允许多个移动设备共用同一个外地网络上的地址，而无需为每台设备单独分配不同的 IP 地址。

Remember that the care-of address represents only the destination to which mobile node datagrams are forwarded. Foreign agents provide services other than forwarding, so it is possible for a mobile node to use a co-located care-of address even when a foreign agent is present, while continuing to take advantage of the other foreign agent services.

请记住，转交地址仅代表发往移动节点的数据报被转发到的目的地。外地代理除了转发之外还提供其他服务，因此即使存在外地代理，移动节点也可以使用同址转交地址，同时继续享受外地代理提供的其他服务。

For more information on how datagrams are forwarded between the home agent and the mobile node’s care-of address, see the section on Mobile IP encapsulation and tunneling, later in this chapter.

有关数据报如何在归属代理和移动节点的转交地址之间转发的更多信息，请参阅本章后面关于 Mobile IP 封装与隧道技术的部分。

## Mobile IP Agent Discovery / Mobile IP 代理发现

When a mobile node is first turned on, it cannot assume that it is still at home, the way normal IP devices do. It must first determine where it is, and if it is not at home, begin the process of setting up datagram forwarding from its home network. This process is accomplished by communicating with a local router that’s serving as an agent through the process called Agent Discovery.

当移动节点刚开机时，它不能像普通 IP 设备那样默认自己仍在归属网络中。它必须先确定自己所在的位置；如果不在归属网络，就需要启动从归属网络建立数据报转发机制的过程。这一过程通过名为“代理发现”（Agent Discovery）的机制，与充当代理的本地路由器进行通信来完成。

### Agent Discovery Process / 代理发现过程

Agent discovery encompasses the first three steps in the simplified five-step Mobile IP operational summary I gave earlier in discussing general Mobile IP operation. The main goals of Agent Discovery include the following:

代理发现涵盖了前面在讨论 Mobile IP 一般工作机制时所给出的简化五步操作中的前三个步骤。代理发现的主要目标包括以下几点：

- **Agent/Node Communication:** Agent Discovery is the method by which a mobile node first establishes contact with an agent on the local network to which it is attached. Messages containing important information about the agent are sent from the agent to the node. A message can also be sent from the node to the agent asking for this information to be sent.

  **代理/节点通信：** 代理发现是移动节点首次与其所接入本地网络上的代理建立联系的方法。代理会向节点发送包含代理重要信息的消息，节点也可以向代理发送消息以请求其发送这些信息。

- **Orientation:** The node uses the Agent Discovery process to determine where it is. Specifically, it learns whether it is on its home network or a foreign network by identifying the agent that sends it messages.

  **定位：** 节点利用代理发现过程来确定自己的位置。具体而言，它通过识别向其发送消息的代理，来了解自己当前是位于归属网络还是外地网络。

- **Care-Of Address Assignment:** The Agent Discovery process is the method used to tell a mobile node the care-of address it should use, when foreign agent care-of addressing is used.

  **转交地址分配：** 在采用外地代理转交寻址时，代理发现过程用于告知移动节点它应该使用的转交地址。

Mobile IP agents are routers that have been given additional programming to make them Mobile IP-aware. The communication between a mobile node and the agent on its local network is basically the same as the normal communication required between a device on an IP network and its local router, except more information needs to be sent when the router is an agent.

Mobile IP 代理是经过额外编程以支持 Mobile IP 的路由器。移动节点与其本地网络上代理之间的通信，基本上与 IP 网络上设备和其本地路由器之间的常规通信相同，只不过当路由器充当代理时，需要发送更多的信息。

### Agent Advertisement and Agent Solicitation Messages / 代理通告与代理请求消息

Provision already exists for exchanges of data between a router and a node in the form of Internet Control Message Protocol (ICMP) messages that are used for the regular IP Router Discovery process. Two messages are used for this purpose: Router Advertisement messages that let routers tell local nodes that they exist and describe their capabilities, and Router Solicitation messages that let a node prompt a router to send an advertisement. These are described in Chapter 33.

在常规 IP 路由器发现（Router Discovery）过程中，已经存在以因特网控制消息协议（ICMP）消息形式在路由器和节点之间交换数据的机制。该过程使用两种消息：路由器通告（Router Advertisement）消息（让路由器告知本地节点其存在并描述其能力）和路由器请求（Router Solicitation）消息（让节点促使路由器发送通告）。这两种消息将在第 33 章中介绍。

Given the similarity to normal Router Discovery, it made sense to implement Agent Discovery as a modification to the existing process rather than set up a whole new system. The messages used in the Agent Discovery process are as follows:

鉴于它与常规路由器发现非常相似，将代理发现实现为对现有过程的修改，要比另起炉灶建立一套全新的系统合理得多。代理发现过程中使用的消息如下：

- **Agent Advertisement:** This is a message transmitted regularly by a router acting as a Mobile IP agent. It consists of a regular Router Advertisement message that has one or more extensions added that contain Mobile IP–specific information for mobile nodes.

  **代理通告（Agent Advertisement）：** 这是由充当 Mobile IP 代理的路由器定期发送的消息。它由常规路由器通告消息加上一个或多个扩展字段组成，这些扩展包含面向移动节点的 Mobile IP 专用信息。

- **Agent Solicitation:** This message can be sent by a Mobile IP device to nudge a local agent to send an Agent Advertisement message.

  **代理请求（Agent Solicitation）：** Mobile IP 设备可以发送此消息，以促使本地代理发送代理通告消息。

The use of these messages is described in the Mobile IP standard in detail, and unsurprisingly, is very similar to how regular Router Advertisement and Router Solicitation messages are employed. Agents are normally configured to send out Agent Advertisements on a regular basis, with the rate set to ensure reasonably fast contact with mobile nodes without consuming excessive network bandwidth. They are required to respond to any Agent Solicitation messages they receive by sending an Advertisement. It is possible that some agents may be configured to send Advertisements only upon receipt of a Solicitation.

Mobile IP 标准详细描述了这些消息的用法，不出所料，它们与常规路由器通告和路由器请求消息的用法非常相似。代理通常配置为定期发出代理通告，其发送频率被设置为既能确保与移动节点较快建立联系，又不至于消耗过多网络带宽。代理必须对收到的任何代理请求消息作出响应，发送一条代理通告。不过，某些代理也可能被配置为仅在收到请求时才发送通告。

Mobile nodes are required to accept and process Agent Advertisements. They distinguish these from regular Router Advertisements by looking at the size of the message. They then parse the extension(s) to learn the capabilities of the local agent. They determine whether they are on their home network or a foreign network, and in the case of a foreign agent, how the agent should be used. Mobile nodes are required to use Agent Advertisements to detect when they have moved, using one of two algorithms defined in the standard. Mobile nodes are also required to detect when they have returned to their home network after they have been traveling. Finally, they are also required to be able to send Agent Solicitation messages if they don’t receive an Agent Advertisement after a certain period of time. They are restricted to sending these only infrequently, however, in order to keep traffic manageable.

移动节点必须接收并处理代理通告。它们通过检查消息的大小来将其与常规路由器通告区分开来，然后解析扩展字段以了解本地代理的能力。它们据此判断自己位于归属网络还是外地网络；如果是外地代理，还会了解应如何使用该代理。移动节点必须使用标准中定义的两种算法之一，通过代理通告来检测自己是否已发生移动。移动节点还必须能够检测自己外出后何时返回了归属网络。最后，如果经过一定时间后仍未收到代理通告，移动节点还必须能够发送代理请求消息。不过，为了控制网络流量，移动节点被限制为只能低频率地发送此类请求。

Now let’s look at the formats of the two message types.

下面我们来看看这两种消息类型的格式。

### Agent Solicitation Message Format / 代理请求消息格式

The Agent Solicitation message is simple. In fact, there is no new message format defined for this at all; it is identical to the format of a Router Solicitation message (see Chapter 33).

代理请求消息非常简单。事实上，标准并没有为它定义任何新的消息格式；它与路由器请求消息的格式完全相同（参见第 33 章）。

The reason no new message type is required here is that a solicitation is an extremely simple message: “Hey, if there are any routers out there, please tell me who you are and what you can do.” No extra Mobile IP information needs to be sent. When a regular IP router receives a Router Solicitation, it will send a Router Advertisement, but a Mobile IP router automatically sends the longer Agent Advertisement instead when prompted by any solicitation, whether it comes from a Mobile IP node or a regular IP device.

这里无需新消息类型的原因在于，请求消息本身极其简单：“嘿，如果附近有路由器，请告诉我你是谁以及你能做什么。”不需要发送任何额外的 Mobile IP 信息。当常规 IP 路由器收到路由器请求时，它会发送路由器通告；而 Mobile IP 路由器在收到任何请求时（无论该请求来自 Mobile IP 节点还是常规 IP 设备），都会自动改发更长的代理通告。

### Agent Advertisement Message Format / 代理通告消息格式

The Agent Advertisement begins with the normal fields of an ICMP Router Advertisement message (see Chapter 33). The destination of the message is either the “all devices” multicast address (224.0.0.1) if multicast is supported on the local network, or the broadcast address (255.255.255.255) otherwise. The Router Address fields are filled in with the address(es) of the agent.

代理通告以 ICMP 路由器通告消息的常规字段开头（参见第 33 章）。如果本地网络支持多播，消息的目的地址为“所有设备”多播地址（224.0.0.1）；否则为广播地址（255.255.255.255）。路由器地址（Router Address）字段中填入代理的地址。

> **[Note / 注意]** It is possible that a device may wish to advertise its ability to handle Mobile IP messages, but not act as a regular router. In this case it changes the normal Code field in the header of the Router Advertisement message from 0 to 16.
>
> 某台设备可能希望通告自己处理 Mobile IP 消息的能力，但并不充当常规路由器。在这种情况下，它会将路由器通告消息头部中的常规 Code 字段从 0 改为 16。

Following the regular fields, one or more extensions are added:

在常规字段之后，会添加一个或多个扩展：

- **Mobility Agent Advertisement Extension:** This is the main extension used to convey Mobile IP capabilities of the agent to mobile nodes on the local network. This field is described in Tables 30-1 and 30-2 and illustrated in Figure 30-4.

  **移动代理通告扩展（Mobility Agent Advertisement Extension）：** 这是用于向本地网络上的移动节点传达代理之 Mobile IP 能力的主要扩展。该字段在表 30-1 和表 30-2 中有详细描述，并在图 30-4 中进行了图示。

- **Prefix-Lengths Extension:** This is an optional extension that tells a mobile node the prefix length(s) of the router address(es) contained in the regular portion of the Agent Advertisement message; that is, the Router Address field in the regular Router Advertisement part of the message. The prefix length is another term for the number of bits of a network ID in an address, so this specifies the network ID in the router addresses. This field is described in Table 30-3 and illustrated in Figure 30-5.

  **前缀长度扩展（Prefix-Lengths Extension）：** 这是一个可选扩展，用于告知移动节点代理通告消息常规部分中所含路由器地址的前缀长度，即消息中常规路由器通告部分的 Router Address 字段对应的前缀长度。前缀长度是地址中网络 ID 位数的另一种说法，因此该字段指定了路由器地址中的网络 ID。该字段在表 30-3 中有描述，并在图 30-5 中进行了图示。

- **One-Byte Padding Extension:** Some implementations require ICMP messages to be an even number of bytes, so a byte of padding is needed. This field is just a single byte of all zeros.

  **单字节填充扩展（One-Byte Padding Extension）：** 某些实现要求 ICMP 消息的长度为偶数字节，因此需要一个字节的填充。该字段仅为一个全零字节。

> **[Key Concept / 核心概念]** Mobile IP Agent Discovery is the process by which a mobile node determines where it is located and establishes contact with a home or foreign agent. To indicate their capabilities, routers that can function as agents regularly send Agent Advertisement messages, which are modified versions of regular Router Advertisements. To request the sending of an Advertisement, a mobile node can also send an Agent Solicitation, which is the same as a regular Router Solicitation.
>
> Mobile IP 代理发现是移动节点确定自身位置并与归属代理或外地代理建立联系的过程。为了表明自身能力，能够充当代理的路由器会定期发送代理通告消息，即经过修改的常规路由器通告。移动节点也可以发送与常规路由器请求相同的代理请求消息，以请求代理发送通告。

I should point out that Mobile IP does not include any provisions for the authentication of Agent Advertisement and Agent Solicitation messages. They may be authenticated using IPsec, if that has been implemented.

我需要指出的是，Mobile IP 并未包含任何针对代理通告和代理请求消息的身份验证机制。如果已经部署了 IPsec，则可以使用 IPsec 对这些消息进行身份验证。

![Figure 30-4: Mobile IP Mobility Agent Advertisement Extension format — This extension appears after the normal fields of a Router Advertisement message, as shown in Chapter 33. / 图 30-4：Mobile IP 移动代理通告扩展格式——如第 33 章所示，该扩展紧接在路由器通告消息的常规字段之后。](images/fig_30_4.png)

![Table 30-1](images/table_30_1.png)

![Table 30-2](images/table_30_2.png)

![Table 30-3](images/table_30_3.png)

![Figure 30-5: Mobile IP Prefix-Lengths Extension format. This extension appears after the normal fields of a Router Advertisement message, as shown in Chapter 33. / 图 30-5：移动 IP 前缀长度扩展格式。该扩展紧跟在路由器通告消息的常规字段之后，如第 33 章所示。](images/fig_30_5.png)

See the section on Mobile IP encapsulation later in this chapter for details on minimal and Generic Routing Encapsulation (GRE) encapsulation and reverse tunneling.

有关最小封装、通用路由封装（GRE）以及反向隧道的详细信息，请参阅本章后面的“移动 IP 数据封装与隧道”一节。

## Mobile IP Home Agent Registration and Registration Messages / 移动 IP 归属代理注册与注册消息

Once a mobile node has completed Agent Discovery, it knows whether it is on its home network or a foreign network. If it’s on its home network, it communicates as a regular IP device, but if it’s on a foreign network, it must activate Mobile IP. This requires that it communicate with its home agent so that information and instructions can be exchanged between the two. This process is called home agent registration, or more simply, just registration.

一旦移动节点完成代理发现（Agent Discovery），它就会知道自己当前是位于归属网络还是外部网络。如果位于归属网络，它就作为普通的 IP 设备进行通信；但如果位于外部网络，它就必须激活移动 IP。这要求它与归属代理进行通信，以便在两者之间交换信息和指令。这一过程称为归属代理注册（home agent registration），或简称为注册（registration）。

The main purpose of registration is to actually start Mobile IP working. The mobile node must contact the home agent and tell it that it is on a foreign network and request that datagram forwarding be turned on. It also must let the home agent know its care-of address so the home agent knows where to send the forwarded datagrams. The home agent needs to communicate various types of information back to the mobile node when registration is performed. Note that the foreign agent is not really involved in registration, except perhaps to relay messages.

注册的主要目的是让移动 IP 真正开始工作。移动节点必须联系归属代理，告知其自己位于外部网络，并请求开启数据报转发功能。它还必须让归属代理知道其转交地址（care-of address），以便归属代理知道将转发的数据报发往何处。在执行注册时，归属代理也需要向移动节点回传各类信息。请注意，除了可能负责中继消息之外，外部代理实际上并不直接参与注册决策。

### Mobile Node Registration Events / 移动节点注册事件

Successful registration establishes what is called in the standard a mobility binding between a home agent and a mobile node. For the duration of the registration, the mobile node’s regular home address is tied to its current care-of address, and the home agent will encapsulate and forward datagrams addressed to the home address over to the care-of address. The mobile node is supposed to manage its registration and handle various events using the following actions:

注册成功会在归属代理与移动节点之间建立标准中称为“移动性绑定（mobility binding）”的关系。在注册有效期内，移动节点的常规归属地址与其当前的转交地址相关联，归属代理会将目的地址为该归属地址的数据报封装并转发到该转交地址。移动节点应通过以下操作来管理其注册并处理各种事件：

- **Registration** The mobile node initiates a registration when it first detects it has moved from its home network to a foreign network.

  **注册（Registration）**：当移动节点首次检测到自己已从归属网络移动到外部网络时，便会发起注册。

- **Deregistration** When the mobile node returns home, it should tell the home agent to cancel forwarding—a process called deregistration.

  **注销（Deregistration）**：当移动节点返回归属网络时，应通知归属代理取消转发，这一过程称为注销。

- **Reregistration** If the mobile node moves from one foreign network to another, or if its care-of address changes, it must update its registration with the home agent. It also must do so if its current registration is about to expire, even if it remains stationary on one foreign network.

  **重新注册（Reregistration）**：如果移动节点从一个外部网络移动到另一个外部网络，或者其转交地址发生变化，它必须向归属代理更新其注册信息。此外，即使它仍停留在同一外部网络上，只要当前注册即将过期，也必须执行重新注册。

Each registration is established only for a specific length of time, which is why regular reregistration is required whether or not the device moves. Registrations are time-limited to ensure that they do not become stale. If, for example, a node forgets to deregister when it returns home, the datagram forwarding will eventually stop when the registration expires.

每次注册都只在特定时长内有效，这就是无论设备是否移动都需要定期重新注册的原因。对注册设定时间限制是为了确保其不会变得陈旧失效。例如，如果某个节点在返回归属网络时忘记注销，那么当注册过期时，数据报转发最终也会自动停止。

### Registration Request and Registration Reply Messages / 注册请求与注册应答消息

To perform registration, two new message types have been defined in Mobile IP: the Registration Request and the Registration Reply. Each of these does what you would expect from its name. Interestingly, these are not ICMP messages like the ones used in Agent Discovery; they are User Datagram Protocol (UDP) messages. Thus, technically speaking, registration is performed at a higher layer than the rest of Mobile IP communication. Agents listen for Registration Requests on well-known UDP port 434, and respond back to mobile nodes using whatever ephemeral port the node used to send the message.

为了执行注册，移动 IP 定义了两种新的消息类型：注册请求（Registration Request）和注册应答（Registration Reply）。它们各自的功能正如其名称所示。有趣的是，它们并不是像代理发现中使用的那种 ICMP 消息，而是用户数据报协议（UDP）消息。因此，从技术上讲，注册是在比移动 IP 其余通信更高的协议层上执行的。代理在熟知 UDP 端口 434 上监听注册请求，并使用移动节点发送该消息时所用的临时端口向其发回响应。

### Registration Process / 注册过程

There are two different procedures defined for registration, depending on the type of care-of address used by the mobile node, and other specifics that I will get into shortly. The first is the direct registration method, which has only two steps:

根据移动节点所使用的转交地址类型以及我稍后会介绍的其他具体细节，移动 IP 为注册定义了两种不同的流程。第一种是直接注册方法，只有两个步骤：

1. The mobile node sends a Registration Request to the home agent.

   移动节点向归属代理发送注册请求。

2. The home agent sends a Registration Reply back to the mobile node.

   归属代理向移动节点发回注册应答。

In some cases, however, a slightly more complex process is required, whereby the foreign agent conveys messages between the home agent and the mobile node. In this situation, the process has four steps:

然而在某些情况下，需要采用稍微复杂一点的流程，由外部代理在归属代理和移动节点之间传递消息。此时，该流程包含四个步骤：

1. The mobile node sends a Registration Request to the foreign agent.

   移动节点向外部代理发送注册请求。

2. The foreign agent processes the Registration Request and forwards it to the home agent.

   外部代理处理该注册请求并将其转发给归属代理。

3. The home agent sends a Registration Reply to the foreign agent.

   归属代理向外部代理发送注册应答。

4. The foreign agent processes the Registration Reply and sends it back to the mobile node.

   外部代理处理该注册应答并将其发回给移动节点。

The first, simpler method is normally used when a mobile node is using a co-located care-of address. In that situation, the node can easily communicate directly with the home agent, and the mobile node is also set up to directly receive information and datagrams from the home agent. When there is no foreign agent, this is obviously the only method available. It is also obviously the only method when a mobile node is deregistering with its home agent after it arrives back on the home network.

第一种更简单的方法通常在移动节点使用同址转交地址（co-located care-of address）时采用。在这种情况下，节点可以轻松地直接与归属代理通信，并且移动节点也已配置为直接接收来自归属代理的信息和数据报。当没有外部代理时，这显然是唯一可用的方法；而当移动节点返回归属网络后向归属代理注销时，这同样是唯一的方法。

The second method is required when a mobile node is using a foreign care-of address. You’ll recall that in this situation, the mobile node doesn’t have its own unique IP address at all; it is using a shared address that was given to it by the foreign agent, which precludes direct communication between the node and the home agent. Also, if a mobile node receives an Agent Advertisement with the R flag set, it also should go through the foreign agent, even if it has a co-located care-of address.

当移动节点使用外部代理转交地址时，必须采用第二种方法。你会记得，在这种情况下，移动节点根本没有属于自己的唯一 IP 地址；它使用的是外部代理提供的共享地址，这使得节点与归属代理之间无法直接通信。此外，如果移动节点收到一个置位了 R 标志的代理通告，即使它拥有同址转交地址，也应通过外部代理进行注册。

Note that the foreign agent really is just a middleman; the exchange is still really between the home agent and the mobile node. However, the foreign agent can deny registration if the request violates whatever rules are in place for using the foreign network. It is for this reason that some foreign agents may require that they be the conduits for registrations even if the mobile node has a co-located care-of address. Of course, if the foreign agent can’t contact the home agent the registration will not be able to proceed.

请注意，外部代理实际上只是一个中间人；真正的交互仍然发生在归属代理和移动节点之间。不过，如果请求违反了外部网络的使用规则，外部代理可以拒绝该注册。正是出于这个原因，某些外部代理可能会要求即使移动节点拥有同址转交地址，也必须通过它们作为注册通道。当然，如果外部代理无法联系到归属代理，注册也将无法继续进行。

> **[Key Concept / 核心概念]** Mobile IP home agent registration is the process by which a mobility binding is created between a home agent and a traveling mobile node to enable datagram forwarding to be performed. The mobile node that sends a Registration Request message performs registration, and the home agent returns a Registration Reply. The foreign agent may be required to act as a middleman in order to facilitate the transaction, but is otherwise not involved.
>
> 移动 IP 归属代理注册是在归属代理与漫游移动节点之间创建移动性绑定，从而启用数据报转发的过程。发送注册请求消息的移动节点发起注册，归属代理则返回注册应答。外部代理可能需要充当中间人以促成该交互，但除此之外不直接参与。

The previous description is really a highly simplified explanation of the basics of registration. The Mobile IP standard specifies many more details on exactly how agents and nodes perform registration, including particulars on when requests and replies are sent, how to handle various special conditions such as invalid requests, rules for how home agents maintain a table of mobility bindings, and much more. The standard covers the definition of extensions to the regular registration messages that support authentication, which is required for secure communications (see the section on security issues later in this chapter for more details). It also includes the ability to have a mobile node that maintains more than one concurrent binding, when needed.

前面的描述其实只是对注册基本原理的极大简化说明。移动 IP 标准对代理和节点具体如何执行注册规定了多得多的细节，包括何时发送请求和应答的具体规则、如何处理无效请求等各种特殊情况、归属代理如何维护移动性绑定表的规则等等。该标准还定义了对常规注册消息的扩展以支持身份验证，这是安全通信所必需的（详情请参阅本章后面的安全问题一节）。此外，在需要时，它还允许移动节点同时维护多个并发绑定。

### Registration Request Message Format / 注册请求消息格式

Registration Request messages have the format shown in Tables 30-4 and Table 30-5 and illustrated in Figure 30-6. See the section on Mobile IP encapsulation later in this chapter for details on minimal and GRE encapsulation and reverse tunneling.

注册请求消息的格式如表 30-4 和表 30-5 所示，并在图 30-6 中进行了图示。有关最小封装、GRE 封装以及反向隧道的详细信息，请参阅本章后面的“移动 IP 数据封装与隧道”一节。

![Table 30-4](images/table_30_4.png)

![Table 30-5](images/table_30_5.png)

![Figure 30-6: Mobile IP Registration Request message format. This message is carried in the payload of a User Datagram Protocol (UDP) message, the headers of which are not shown. / 图 30-6：移动 IP 注册请求消息格式。该消息承载在用户数据报协议（UDP）消息的载荷中，图中未显示 UDP 头部。](images/fig_30_6.png)

### Registration Reply Message Format / 注册应答消息格式

Registration Reply messages are formatted as shown in Table 30-6 and illustrated in Figure 30-7.

注册应答消息的格式如表 30-6 所示，并在图 30-7 中进行了图示。

![Table 30-6](images/table_30_6.png)

![Figure 30-7: Mobile IP Registration Reply Message format. This message is carried in the payload of a UDP message, the headers of which are not shown. / 图 30-7：移动 IP 注册应答消息格式。该消息承载在 UDP 消息的载荷中，图中未显示 UDP 头部。](images/fig_30_7.png)

## Mobile IP Data Encapsulation and Tunneling / 移动 IP 数据封装与隧道

Once a mobile node on a foreign network has completed a successful registration with its home agent, the Mobile IP datagram forwarding process described earlier in this chapter will be fully “activated.” The home agent will intercept datagrams intended for the mobile node as they are routed to its home network, and forward them to the mobile node. Encapsulating the datagrams, and then sending them to the node’s care-of address, does this.

一旦位于外部网络上的移动节点成功完成向其归属代理的注册，本章前面介绍的移动 IP 数据报转发过程便会被完全“激活”。当发往移动节点的数据报被路由到其归属网络时，归属代理会将其截获并转发给移动节点。这一过程是通过将数据报封装后再发送到节点的转交地址来实现的。

Encapsulation is required because each datagram that you intercept and forward needs to be resent over the network to the device’s care-of address. In theory, the designers might conceivably have done this by just having the home agent change the destination address and stick it back out on the network, but there are various complications that make this unwise. It makes more sense to take the entire datagram and wrap it in a new set of headers before retransmitting. In my mail-forwarding analogy, this is comparable to taking a letter received for the traveling consultant and putting it into a fresh envelope for forwarding, as opposed to just crossing off the original address and putting a new one on.

之所以需要封装，是因为每一个截获并转发的数据报都必须重新通过网络发送到设备的转交地址。理论上，设计者也许可以考虑让归属代理直接修改目的地址然后重新发回网络，但各种复杂问题使得这种做法并不明智。更合理的做法是将整个数据报包裹在一组新的头部之中再进行重传。在我之前的邮件转寄类比中，这相当于把寄给出差顾问的信件装进一个新的信封里进行转寄，而不是直接划掉原地址再写上新地址。

The default encapsulation process used in Mobile IP is called IP Encapsulation within IP, which is as it’s defined in RFC 2003. It’s commonly abbreviated IP-in-IP. It is a relatively simple method that describes how to take an IP datagram and make it the payload of another IP datagram. In Mobile IP, the new headers specify how to send the encapsulated datagram to the mobile node’s care-of address.

移动 IP 中使用的默认封装方式称为“IP 内封装 IP（IP Encapsulation within IP）”，定义于 RFC 2003，通常缩写为 IP-in-IP。这是一种相对简单的方法，描述了如何将一个 IP 数据报作为另一个 IP 数据报的载荷。在移动 IP 中，新的头部指定了如何将该封装数据报发送到移动节点的转交地址。

In addition to IP-in-IP, the following two encapsulation methods may be optionally used: Minimal Encapsulation within IP, which is defined in RFC 2004, and Generic Routing Encapsulation (GRE), which is defined in RFC 1701. To use either of these, the mobile node must request the appropriate method in its Registration Request, and the home agent must agree to use it. If foreign agent care-of addressing is used, the foreign agent also must support the method desired.

除了 IP-in-IP 之外，还可以选择使用以下两种封装方法：定义于 RFC 2004 的“IP 内最小封装（Minimal Encapsulation within IP）”，以及定义于 RFC 1701 的“通用路由封装（Generic Routing Encapsulation，GRE）”。要使用这两种方法中的任何一种，移动节点必须在其注册请求中申请相应的方法，且归属代理必须同意使用。如果采用的是外部代理转交地址，外部代理也必须支持所需的方法。

### Mobile IP Conventional Tunneling / 移动 IP 常规隧道

The encapsulation process creates a logical construct called a tunnel between the device that encapsulates and the one that decapsulates. This is the same idea of a tunnel used in discussions of virtual private networks (VPNs), IPsec tunnel mode, or the various other tunneling protocols used for security. The tunnel represents a conduit over which datagrams are forwarded across an arbitrary internetwork, with the details of the encapsulated datagram (meaning the original IP headers) temporarily hidden.

封装过程在执行封装的设备与执行解封装的设备之间建立了一个称为“隧道（tunnel）”的逻辑结构。这与讨论虚拟专用网络（VPN）、IPsec 隧道模式以及其他各种安全隧道协议时所用的隧道概念相同。隧道代表一条穿过任意互联网络转发数据报的通道，而被封装数据报的细节（即原始 IP 头部）会在传输过程中被暂时隐藏起来。

In Mobile IP, the start of the tunnel is the home agent, which does the encapsulation. The end of the tunnel depends on which of the two types of care-of address is being used:

在移动 IP 中，隧道的起点是执行封装的归属代理。隧道的终点则取决于所使用的转交地址类型：

- **Foreign Agent Care-Of Address** The foreign agent is the end of the tunnel. It receives encapsulated messages from the home agent, strips off the outer IP header, and then delivers the datagram to the mobile node. This is generally done using layer 2, because the mobile node and foreign agent are on the same local network, and the mobile node does not have its own IP address on that network, because it is using the foreign agent’s address.

  **外部代理转交地址（Foreign Agent Care-Of Address）**：外部代理是隧道的终点。它接收来自归属代理的封装消息，剥离外层 IP 头部，然后将数据报投递给移动节点。这一步通常在第 2 层完成，因为移动节点和外部代理位于同一本地网络上，而且移动节点使用的是外部代理的地址，在该网络上并没有属于自己的 IP 地址。

- **Co-Located Care-Of Address** The mobile node itself is the end of the tunnel and strips off the outer header.

  **同址转交地址（Co-Located Care-Of Address）**：移动节点本身就是隧道的终点，由它负责剥离外层头部。

Normally, the tunnel described previously is used only for datagrams that have been sent to the mobile node and captured by the home agent. When the mobile node wants to send a datagram, it doesn’t tunnel it back to the home agent; this would be needlessly inefficient. Instead, it just sends out the datagram directly using whatever router it can find on its current network, which may or may not be a foreign agent. When it does this, it uses its own home address as the source address for any requests it sends. As a result, any response to those requests will go back to the home network. This sets up a triangle of three transmissions for these kinds of transactions (illustrated in Figure 30-8):

通常，上述隧道仅用于发送给移动节点并被归属代理截获的数据报。当移动节点想要发送数据报时，它并不会通过隧道发回给归属代理——那样做会产生不必要的低效。相反，它直接利用当前网络上能找到的任意路由器（可能是也可能不是外部代理）将数据报发出去。在这样做时，它使用自己的归属地址作为所发请求的源地址。因此，对这些请求的任何响应都会被发回给归属网络。这就为此类交互形成了一个由三次传输构成的三角路径（如图 30-8 所示）：

1. The mobile node sends a request from the foreign network to some third-party device somewhere on the internetwork.

   移动节点从外部网络向互联网络上某处的第三方设备发送请求。

2. The third-party device responds back to the mobile node. However, this sends the reply back to the mobile node’s home address on its home network.

   第三方设备向移动节点发回响应，但该应答会被发送回移动节点在归属网络上的归属地址。

3. The home agent intercepts the response on the home network and tunnels it back to the mobile node.

   归属代理在归属网络上截获该响应，并通过隧道将其传回给移动节点。

![Figure 30-8: Mobile IP encapsulation and tunneling. This example illustrates how a typical request/reply message exchange in Mobile IP results in a triangle of communication. In step 1, the mobile node sends a request to a remote server somewhere on the Internet. It uses its own home address as the source for this request, so in step 2, the reply goes back to the home agent. Step 3 consists of the home agent tunneling the reply back to the mobile node. / 图 30-8：移动 IP 封装与隧道。此示例说明了移动 IP 中典型的请求/应答消息交换如何形成三角通信路径。在步骤 1 中，移动节点向互联网上某处的远程服务器发送请求。由于它使用自己的归属地址作为该请求的源地址，因此在步骤 2 中，应答被发回归属代理。步骤 3 为归属代理通过隧道将应答传回给移动节点。](images/fig_30_8.png)

The reverse transaction would be pretty much the same, except in the reverse order. In that case, the third-party (Internet) device would send a request to the mobile node, which would be received and forwarded by the home agent. The mobile node would reply back directly to the Internet host.

反向交互过程基本相同，只是顺序相反。在这种情况下，第三方（互联网）设备会向移动节点发送请求，由归属代理接收并转发。移动节点随后会直接向该互联网主机发回响应。

> **[Key Concept / 核心概念]** Once Mobile IP is set up and operational, it works by having the home agent encapsulate and tunnel received datagrams to the mobile node. The mobile device normally sends datagrams directly to Internet hosts, which respond back to the mobile’s home agent, which forwards those datagrams to the mobile node. This means a request/reply communication takes three transmissions.
>
> 移动 IP 建立并运行后，其工作方式是让归属代理将接收到的数据报封装并通过隧道发送给移动节点。移动设备通常直接向互联网主机发送数据报，互联网主机将响应发回移动设备的归属代理，再由归属代理转发给移动节点。这意味着一次请求/应答通信需要三次传输。

### Mobile IP Reverse Tunneling / 移动 IP 反向隧道

There may be situations where it is not feasible or desired to have the mobile node send datagrams directly to the internetwork using a router on the foreign network, as you just saw. In this case, an optional feature called reverse tunneling may be deployed if it is supported by the mobile node, the home agent, and, if relevant, the foreign agent. When this is done, a reverse tunnel that complements the normal one is set up between the mobile node and the home agent, or between the foreign agent and the home agent, depending on the care-of address type. All transmissions from the mobile node are tunneled back to the home network where the home agent transmits them over the internetwork, thereby resulting in a more symmetric operation as opposed to the triangle just described. This is basically what I described earlier as being needlessly inefficient, because it means each communication requires four steps. Thus, it is used only when necessary.

在某些情况下，像刚才看到的那样让移动节点直接使用外部网络上的路由器将数据报发送到互联网络可能并不可行或不可取。这时，如果移动节点、归属代理以及（如适用）外部代理都支持，就可以部署一种称为“反向隧道（reverse tunneling）”的可选特性。启用后，系统会根据转交地址类型，在移动节点与归属代理之间（或外部代理与归属代理之间）建立一条与常规隧道相对应的反向隧道。移动节点的所有发送数据都会通过隧道传回归属网络，再由归属代理发送到互联网络上，从而形成一种比前述三角路径更对称的运行方式。这基本上就是我前面所说的那种会产生不必要低效的做法，因为它意味着每次通信都需要四个步骤。因此，它只在必要时才会使用。

One situation for which reverse tunneling may be required is if the network where the mobile node is located has implemented certain security measures that prohibit the node from sending datagrams using its normal IP address. In particular, a network may be set up to disallow outgoing datagrams with a source address that doesn’t match its network prefix. This is often done to prevent spoofing (impersonating another’s IP address).

可能需要反向隧道的一种情况是：移动节点所在的网络实施了某些安全措施，禁止节点使用其常规 IP 地址发送数据报。具体来说，网络可能会配置为拒绝源地址与其网络前缀不匹配的出站数据报。这种做法通常是为了防止地址欺骗（即冒充他人的 IP 地址）。

> **[Key Concept / 核心概念]** An optional feature called reverse tunneling may be used in certain cases, such as when a network does not allow outgoing datagrams with a foreign source IP address. When enabled, rather than sending datagrams directly, the mobile node tunnels all transmissions back to the home agent, which sends them on the Internet.
>
> 在某些情况下（例如当网络不允许发送源 IP 地址为外部地址的出站数据报时），可能会使用称为“反向隧道”的可选功能。启用后，移动节点不会直接发送数据报，而是将所有传输通过隧道发回给归属代理，再由归属代理将其发送到互联网上。

Note that everything I’ve just discussed is applicable to normal—meaning unicast—datagrams that are sent to and from the mobile node. Broadcast datagrams on the home network, which would normally be intended for the mobile node if it were at home, are not forwarded unless the node specifically asks for this service during registration. Multicast operation on the foreign network is also supported, but extra work is required by the mobile node to set it up.

请注意，刚才讨论的所有内容都只适用于发往和来自移动节点的常规（即单播）数据报。归属网络上的广播数据报（如果移动节点在本地，通常也会发给它）不会被转发，除非节点在注册期间明确请求此项服务。外部网络上的组播操作也得到支持，但需要移动节点进行额外的配置工作。

## Mobile IP and TCP/IP Address Resolution Protocol (ARP) Operation / 移动 IP 与 TCP/IP 地址解析协议（ARP）运行

Mobile IP is a protocol that does a good job of implementing a difficult function: It transparently allows an IP device to travel to a different network. Unfortunately, a problem with any protocol that tries to change how IP works is dealing with special cases. Having a home agent intercept datagrams and tunnel them to the mobile node works well in general terms, but there are some instances in which extra work is required. One of these is the use of ARP, which breaks under Mobile IP unless we take special steps.

移动 IP 在实现一项相当困难的功能方面表现出色：它透明地允许 IP 设备漫游到不同的网络。遗憾的是，任何试图改变 IP 工作方式的协议都会面临处理特殊情况的难题。让归属代理截获数据报并通过隧道转发给移动节点在总体上运作良好，但在某些情形下还需要额外的工作。其中之一就是 ARP 的使用——除非采取特殊措施，否则 ARP 在移动 IP 环境下会失效。

> **[Background Information / 背景知识]** Some understanding of how ARP works in general terms is assumed in this topic. This includes ARP proxying, which is described in Chapter 13.
>
> 本主题假设读者对 ARP 的总体工作原理有一定了解，其中包括第 13 章中介绍的 ARP 代理（proxy ARP）机制。

To understand what the problem is with ARP, consider a mobile node that is on a foreign network and has successfully registered with its home agent. The home agent will intercept all datagrams that come onto the home network, particularly the ones intended for the mobile node, and then encapsulate and forward them. For this to happen, though, the home agent (home router) must see the datagram. This normally occurs only when a datagram comes onto the home network from the outside and is processed by the router.

要理解 ARP 存在的问题，请设想一个位于外部网络且已成功向归属代理注册的移动节点。归属代理会截获所有进入归属网络的数据报（尤其是发往该移动节点的数据报），然后对其进行封装和转发。不过，要实现这一点，归属代理（归属路由器）必须能够看到该数据报。而这通常只有在数据报从外部进入归属网络并经过路由器处理时才会发生。

What happens when a local device on the home network itself wants to transmit to a mobile node that has traveled elsewhere? Remember that this device may not be mobile itself and probably knows nothing about Mobile IP. It will follow the standard process for deciding what to do with a datagram that it needs to send, as explained in Chapter 23. It will compare its network ID to that of the mobile node and realize that it doesn’t need to route its datagram; it can send it directly to the mobile node.

当归属网络上的本地设备想要向已经漫游到别处的移动节点发送数据时，会发生什么情况呢？请记住，这台设备本身可能并不是移动设备，很可能对移动 IP 一无所知。它会按照第 23 章所述的标准流程来决定如何处理要发送的数据报：它会将自己的网络 ID 与移动节点的网络 ID 进行比较，然后认为不需要经过路由，可以直接将数据报发给移动节点。

The local host will attempt to use ARP to find the data link layer address of the mobile node so that it can send the datagram to it directly. The host will start by looking in its ARP cache, and if it finds the node’s data link layer address there, it will use it to send at layer 2. The mobile node is no longer on the local network segment, so the message will never be received. If there is no ARP cache entry, the host on the home network will attempt to send an ARP Request to the mobile node to determine its layer 2 address. Again, the mobile node has traveled away, so this request will go unanswered.

该本地主机会尝试使用 ARP 来查找移动节点的数据链路层地址，以便直接发送数据报。它会先查看自己的 ARP 缓存；如果找到了该节点的数据链路层地址，就会使用它在第 2 层发送。但由于移动节点已不再位于本地网段上，该消息永远不会被收到。如果没有 ARP 缓存条目，归属网络上的主机就会尝试向移动节点发送 ARP 请求以确定其第 2 层地址。同样，因为移动节点已经离开，该请求也将无人应答。

Solving this problem requires the intervention of, you guessed it, the home agent. It must perform two tasks to enable local hosts to send to the mobile node:

要解决这个问题，正如你所料，需要归属代理的介入。它必须执行两项任务，才能让本地主机向移动节点发送数据：

- **ARP Proxying** The home agent must listen for any ARP Requests that are sent by nodes on the same network as any of the mobile nodes that are currently registered to it. When it hears one, it replies in the mobile node’s stead, and specifies its own data link layer address as the binding for the mobile node’s IP address. This will cause hosts on the home network to send any datagrams that are intended for the mobile node to the home agent where they can be forwarded. This process is illustrated in Figure 30-9.

  **ARP 代理（ARP Proxying）**：归属代理必须监听与其当前已注册移动节点位于同一网络上的节点所发出的所有 ARP 请求。当它听到此类请求时，会代表移动节点作出应答，并将自己的数据链路层地址作为该移动节点 IP 地址对应的绑定地址返回。这会使归属网络上的主机将所有发往该移动节点的数据报都发送给归属代理，以便由其转发。这一过程如图 30-9 所示。

- **Gratuitous ARP** Proxying helps with ARP Requests, but what about devices that already have cache entries for the mobile node? As soon as the mobile node leaves the network, these become automatically stale. To correct them, the home agent sends what is called a gratuitous ARP message, which tells devices on the local network to associate the mobile node’s IP address with the home agent’s data link layer address. The term *gratuitous* refers to the fact that the device isn’t sending the message in order to perform an actual address resolution, but merely to cause caches to be updated. It may be sent more than once to ensure that every device gets the message.

  **无故 ARP（Gratuitous ARP）**：代理功能可以解决 ARP 请求的问题，但那些已经缓存了移动节点条目的设备怎么办呢？一旦移动节点离开网络，这些缓存条目就会自动过期失效。为了纠正它们，归属代理会发送所谓的“无故 ARP”消息，通知本地网络上的设备将该移动节点的 IP 地址与归属代理的数据链路层地址关联起来。这里的 *gratuitous*（无故/免费）一词指的是设备发送该消息并不是为了执行实际的地址解析，而只是为了促使其他设备更新缓存。该消息可能会发送不止一次，以确保每台设备都能收到。

![Figure 30-9: ARP proxying by Mobile IP home agent. The home agent must take special steps to deal with transmissions from devices on the local network to the mobile node. In this example (using short hardware addresses for simplicity), the hardware address of the mobile node is 48 and the home agent is 63. A local client on the home network with hardware address 97 sends an ARP Request to find out the hardware address of the mobile node. The home agent responds on the mobile’s behalf, specifying not hardware address 48 but rather its own address: 63. The client will thus send to the home agent, which can then forward the data to the mobile node on the foreign network. / 图 30-9：移动 IP 归属代理的 ARP 代理机制。归属代理必须采取特殊步骤来处理本地网络设备向移动节点发送的传输。在此示例中（为简化起见使用短硬件地址），移动节点的硬件地址为 48，归属代理为 63。归属网络上硬件地址为 97 的本地客户端发送 ARP 请求以查找移动节点的硬件地址。归属代理代表移动节点作出应答，返回的不是硬件地址 48，而是它自己的地址 63。因此客户端会将数据发送给归属代理，再由其转发给外部网络上的移动节点。](images/fig_30_9.png)

> **[Key Concept / 核心概念]** In theory, problems can occur with hosts on the mobile node’s home network that are trying to send datagrams to the host at layer 2. To address these issues, the home agent is required to use proxy ARP to direct such devices to send to the home agent so they can be forwarded. It must also use gratuitous ARP to update any existing ARP caches to that effect. Once these steps are taken, ARP should function normally on the home link.
>
> 从理论上讲，移动节点归属网络上试图在第 2 层向该主机发送数据报的其他主机会遇到问题。为了解决这些问题，归属代理必须使用代理 ARP 来引导这些设备将数据发送给归属代理，以便进行转发。此外，它还必须使用无故 ARP 来更新所有现有的 ARP 缓存以达到同样的效果。采取这些步骤后，ARP 就能在归属链路上正常运行。

When the mobile device returns back to the home network, the process must be reversed. Upon deregistration with the home agent, the home agent will stop proxying for the mobile node. Both the mobile node and the home agent will also send gratuitous ARP broadcasts that update local device caches. These will again associate the mobile node’s IP address with its own layer 2 address, instead of the layer 2 address of the home agent.

当移动设备返回归属网络时，这一过程必须逆转。在向归属代理注销后，归属代理将停止为该移动节点进行代理。移动节点和归属代理都会发送无故 ARP 广播来更新本地设备的缓存，重新将移动节点的 IP 地址关联回它自己的第 2 层地址，而不是归属代理的第 2 层地址。

## Mobile IP Efficiency Issues / 移动 IP 效率问题

Having the home agent forward all datagrams to the mobile node wherever it may be is a convenient solution to mobility, but it’s also a rather inefficient one. Since the device must send every datagram first to the home network and then forward it to the mobile node, the datagrams are going to travel over some part of the internetwork twice. The degree of inefficiency represented by forwarding can be significant and may lead to problems with certain applications.

无论移动节点身在何处，都由归属代理将所有数据报转发给它，这固然是一种方便的移动性解决方案，但效率也相当低下。由于每个数据报都必须先发往归属网络，然后再转发给移动节点，因此数据报将在互联网络的某一部分上传输两次。转发所带来的低效程度可能非常显著，并可能导致某些应用程序出现问题。

To see what the problem is, let’s consider a traveling mobile Node M and a regular device that wants to send to it, Device A. The degree of the inefficiency of Mobile IP is a function of the internetwork distance between Device A and Node M’s home network, compared to the internetwork distance between Device A and Node M’s current network. By distance, I mean the term as it is used in determining routes on an internetwork. Two devices are closer when it takes less time and fewer hops to communicate between them, and they are farther when more hops are required. (I use geography in the following examples to represent this notion of distance, but remember that geographical distance is only one factor in internetwork distance.)

为了说明这一问题，让我们考虑一个漫游中的移动节点 M 和一台想要向它发送数据的普通设备 A。移动 IP 的低效程度取决于设备 A 与节点 M 的归属网络之间的互联网络距离，同设备 A 与节点 M 的当前网络之间的互联网络距离的对比。我这里说的“距离”是指在互联网络上确定路由时所用的概念：两台设备之间通信所需的时间越短、跳数越少，它们就越“近”；所需跳数越多，它们就越“远”。（我在下面的示例中使用地理位置来代表这一距离概念，但请记住，地理距离只是影响互联网络距离的因素之一。）

Let’s consider the case in which mobile Node M is on a foreign network that’s quite far from home, and Device A wants to send a datagram using Node M’s home IP address. Suppose the home network is in London and the device is again in Tokyo. Let’s look at the inefficiency factor of Mobile IP, compared to the alternative of having the mobile node just get a new temporary IP address on the foreign network and not use Mobile IP. The following examples are arranged in order of increasing inefficiency:

让我们设想移动节点 M 位于一个距离归属网络相当远的外部网络上，而设备 A 想要使用节点 M 的归属 IP 地址向其发送数据报。假设归属网络在伦敦，而该移动设备位于东京。我们来对比一下移动 IP 与另一种方案（让移动节点在外部网络上直接获取一个新的临时 IP 地址而不使用移动 IP）相比的低效程度。以下示例按低效程度递增的顺序排列：

- **Sending Device on Home Network** In this situation, Device A will send a datagram that is immediately intercepted by the home agent on the home network and forwarded to the mobile node. There is really no inefficiency here at all (except for overhead for encapsulation and such), because even if Device A did send the datagram directly to the mobile node with a new foreign address, the datagram would probably be routed through the home agent router anyway.

  **发送设备位于归属网络**：在这种情况下，设备 A 发送的数据报会立即被归属网络上的归属代理截获并转发给移动节点。这里几乎不存在任何效率损失（除了封装等带来的额外开销），因为即使设备 A 直接向使用外部新地址的移动节点发送数据报，该数据报多半也会经过归属代理路由器转发。

- **Sending Device on Network Close to Home Network** Let’s say a device in Paris wants to send to the mobile node. The datagram goes from Paris to London and then to Tokyo. That’s not too bad.

  **发送设备位于靠近归属网络的网络**：假设巴黎的一台设备想要向该移动节点发送数据。数据报从巴黎传到伦敦，再传到东京。这还不算太糟。

- **Sending Device on Network Close to Foreign Network** Now suppose the sending device is in Taipei, Taiwan. In this situation, Mobile IP becomes quite inefficient. The datagram must be sent from Taipei all the way to London, and then all the way back to Tokyo.

  **发送设备位于靠近外部网络的网络**：现在假设发送设备位于台湾台北。在这种情况下，移动 IP 就变得相当低效了。数据报必须先从台北一路传到伦敦，然后再一路传回东京。

- **Sending Device on Foreign Network** The greatest inefficiency occurs when the sending device is actually on the foreign network that the mobile node is visiting. If Device A is on the mobile node’s current network in Tokyo, it must send all the way to London, and then have the result forwarded all the way back again to Tokyo. Without Mobile IP, all you would need to do is use ARP and then deliver directly at layer 2 without needing routing at all! This scenario is illustrated in Figure 30-10.

  **发送设备位于外部网络**：最严重的低效发生在发送设备实际上就位于移动节点当前访问的那个外部网络上时。如果设备 A 位于东京移动节点所在的当前网络上，它的数据必须一路发往伦敦，然后再一路被转发回东京。而如果不使用移动 IP，只需使用 ARP 就能在第 2 层直接投递，根本不需要任何路由！这一场景如图 30-10 所示。

Unfortunately, the worst-case scenario of the sending device on a foreign network is one that occurs quite often. It’s common for a mobile device to connect with a foreign network in order for it to communicate specifically with the hosts on that network.

不幸的是，发送设备位于外部网络这种最糟糕的情况实际上相当常见。移动设备连接到某个外部网络，往往正是为了专门与该网络上的主机进行通信。

![Figure 30-10: A Mobile IP inefficiency worst-case scenario. This diagram shows the worst possible case of Mobile IP inefficiency. When a device on the foreign network where the mobile is located tries to send data to the mobile device, the sender here, 210.4.79.11, uses the mobile node’s home address so that the transmission must be routed all the way back to London, and then forwarded back to Tokyo, even though the two devices might be sitting on the same desk! / 图 30-10：移动 IP 低效问题的最坏情况场景。此图展示了移动 IP 效率最低的最坏情形。当移动设备所在外部网络上的另一台设备试图向其发送数据时，这里的发送方 210.4.79.11 使用的是移动节点的归属地址，导致传输必须一路路由回伦敦，再转发回东京，尽管这两台设备可能就摆在同一张桌子上！](images/fig_30_10.png)

To make matters worse, consider what happens if reverse tunneling is used! Here, tunneling is done not just for datagrams sent to the mobile node, but for datagrams sent from the device as well. In the worst-case example, a request/reply pair from the mobile node to another device on the foreign network requires two complete round-trips from Tokyo to London and back. Clearly, this is far from ideal.

更糟糕的是，想象一下如果启用了反向隧道会发生什么！此时，不仅发往移动节点的数据报需要经过隧道，从该移动设备发出的数据报也同样如此。在前述最坏情况的示例中，移动节点与外部网络上另一台设备之间的一次请求/应答交互，需要两次完整地从东京往返伦敦。显然，这远非理想状况。

> **[Key Concept / 核心概念]** Since datagrams are sent to a Mobile IP at its home address, each datagram sent to the mobile device must first go back to its home network and then be forwarded to its current location. The level of inefficiency that results depends on how far the sender is from the mobile’s home network. The worst case actually occurs if the sender and mobile are on the same foreign network, in which case each transmission must make a round-trip to the mobile’s home network and then back again.
>
> 由于数据报是按移动 IP 设备的归属地址发送的，因此每一个发往移动设备的数据报都必须先回到其归属网络，再被转发到其当前位置。由此导致的低效程度取决于发送方距离移动设备的归属网络有多远。最坏的情况实际上发生在发送方与移动设备位于同一外部网络时，此时每次传输都必须往返一趟移动设备的归属网络。

There really isn’t any solution to this problem within Mobile IP itself; it’s just a natural consequence of how the protocol works. The only way to really improve things is to “hack in” a solution that ultimately boils down to one of the two options we always have in IP without mobility support: Either give the mobile device a temporary real IP address on the foreign network, or use a host-specific route for the mobile device while it’s on the foreign network.

在移动 IP 协议本身内部，这个问题实际上并没有任何解决方案；它只是该协议工作方式的自然结果。真正能够改善状况的唯一方法是“强行加入”一种变通方案，而这归根结底又回到了没有移动性支持时 IP 一直拥有的两个选项之一：要么在外部网络上给移动设备分配一个临时的真实 IP 地址，要么在移动设备位于外部网络期间为其使用主机特定路由（host-specific route）。

You’ve already seen that these both have problems, which is why Mobile IP was created in the first place. There may be situations, however, in which efficiency is more important than the transparent portability that Mobile IP provides. For a long-term deployment on a foreign network far from the home network, or for applications where efficiency is paramount, it may make sense to employ one of these techniques. For example, a corporation that has a small number of offices in different cities that are connected using the Internet might set up special routing. This would let mobile devices visiting from other cities talk directly to nodes that are local to the foreign part of the network without being routed across the Internet.

你已经看到这两种方法各自都有问题，这也正是最初创造移动 IP 的原因。不过，在某些情况下，效率可能比移动 IP 所提供的透明可移植性更为重要。对于在远离归属网络的外部网络上进行的长期部署，或者对于效率至关重要的应用，采用上述技术之一可能是合理的。例如，一家通过互联网连接不同城市少量办事处的公司可能会设置特殊路由，使得从其他城市来访的移动设备能够直接与外部网络本地的节点通信，而无需再绕道互联网路由。

## Mobile IP Security Considerations / 移动 IP 安全性考量

Security is always a concern in any internetworking environment these days, but is especially important with Mobile IP. There are a number of reasons for this. The reasons are related to both how the protocol is used and the specific mechanisms by which it is implemented.

如今在任何互联网络环境中，安全性始终是人们关注的问题，而在移动 IP 中这一点尤为重要。这有多方面的原因，既与该协议的使用方式有关，也与其实现所依赖的具体机制有关。

In terms of use, security was kept in mind during Mobile IP’s development because mobile devices often use wireless networking technologies. Wireless communication is inherently less secure than wired communication, because transmissions are sent out in the open, where they can be intercepted. It’s also easier for malicious users to disrupt the operation of wireless devices.

就使用方式而言，移动 IP 在制定过程中一直将安全性放在心上，因为移动设备通常使用无线网络技术。无线通信在本质上不如有线通信安全，因为传输信号是在开放空间中传播的，容易被截获。恶意用户也更容易干扰无线设备的正常运行。

In terms of operation, Mobile IP has a number of risks due to the fact that it uses a registration system and then forwards datagrams across an unsecured internetwork. A malicious device could interfere with the registration process, thereby causing the datagrams intended for a mobile device to be diverted. A bad guy might also interfere with the data forwarding process itself by encapsulating a bogus datagram to trick a mobile node into thinking it was sent something that it never was.

就运行机制而言，由于移动 IP 使用注册系统并通过不受保护的互联网络转发数据报，因此存在诸多风险。恶意设备可能会干扰注册过程，从而导致原本发往移动设备的数据报被重定向劫持。攻击者还可能通过封装伪造的数据报来干扰数据转发过程本身，欺骗移动节点使其误以为收到了从未真正发送给它的数据。

For these reasons, the Mobile IP standard includes a limited number of explicit provisions to safeguard against various security risks. One security measure was considered sufficiently important that it was built into the Mobile IP standard directly: the authentication of Registration Request and Registration Reply messages. This authentication process is accomplished in a manner that’s somewhat similar to how the IPsec Authentication Header (AH) operates, as described in Chapter 29. Its goal is to prevent unauthorized devices from intercepting traffic by tricking an agent into setting up, renewing, or canceling a registration improperly.

出于这些原因，移动 IP 标准包含了一定数量的明确条款，以防范各种安全风险。其中有一项安全措施被认为极为重要，因而直接内置于移动 IP 标准中：对注册请求和注册应答消息进行身份验证。这一身份验证过程的实现方式与第 29 章中介绍的 IPsec 认证头（AH）的运作方式有些类似。其目标是防止未经授权的设备通过欺骗代理非法建立、续期或取消注册来截获流量。

All Mobile IP devices are required to support authentication. Nodes must use it for requests, and agents must use it for replies. Keys must be assigned manually because there is no automated system for secure key distribution. The default authentication method uses HMAC-MD5 (specified in RFC 2403), which is one of two hashing algorithms used by IPsec.

所有移动 IP 设备都必须支持身份验证。节点在发送请求时必须使用它，代理在发送应答时也必须使用它。由于不存在用于安全密钥分发的自动化系统，密钥必须手动分配。默认的身份验证方法使用 HMAC-MD5（定义于 RFC 2403），它是 IPsec 所使用的两种哈希算法之一。

Another concern is a security problem called a replay attack. In this type of attack, a third party intercepts a datagram, holds on to it, and then resends it later on. This seems fairly harmless, but consider the importance of timing. Imagine a mobile node that registers with its home agent, and then later returns home and deregisters. If a malicious device captures a copy of the original Registration Request and resends it, the home agent might be fooled into thinking the node has traveled away from home when it has not. It could then intercept the forwarded datagrams.

另一个值得关注的问题是被称为“重放攻击（replay attack）”的安全隐患。在这类攻击中，第三方会截获一个数据报，将其保存下来，然后在稍后重新发送。这听起来似乎无害，但请考虑时序的重要性。设想一个移动节点先向其归属代理注册，随后返回归属网络并注销。如果恶意设备捕获了原始注册请求的副本并将其重新发送，归属代理就可能被欺骗，误以为该节点仍然离开归属网络在外漫游，从而被攻击者截获随后转发的数据报。

The Identification field used in Registration Request and Registration Reply messages is designed to prevent replay attacks. Since each request has a different Identification number, nodes and agents can match up requests with replies and reject any datagrams they receive that are repeats of ones they have seen already. The Mobile IP standard also specifies alternative methods for protecting against replays.

注册请求和注册应答消息中使用的“标识（Identification）”字段就是专门用来防止重放攻击的。由于每个请求都带有不同的标识号，节点和代理可以将请求与应答一一匹配，并拒绝任何与先前已收到的消息重复的数据报。移动 IP 标准还规定了用于防范重放攻击的其他替代方法。

While Mobile IP includes authentication measures for registration messages, it does not for other types of messages. It also doesn’t specify authentication of encapsulated datagrams being forwarded from the home agent to the mobile node. Encryption is also not provided to safeguard the privacy of either control messages or forwarded datagrams. The obvious solution when stronger assurances of privacy or authenticity are required is to make use of the IPsec AH and/or Encapsulating Security Payload (ESP) protocols (described in Chapter 29).

虽然移动 IP 为注册消息提供了身份验证措施，但并未对其他类型的消息提供验证。它也没有规定对从归属代理转发给移动节点的封装数据报进行身份验证。此外，它还不提供加密功能来保护控制消息或转发数据报的隐私。当需要更强的隐私保护或真实性保障时，显而易见的解决方案是使用 IPsec AH 和/或封装安全载荷（ESP）协议（如第 29 章所述）。
