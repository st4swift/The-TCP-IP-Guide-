# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 《TCP/IP 指南》第二卷 第 II-2 部分：网络接口/网际层连接协议——ARP 与 RARP（第 13–14 章）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Part II-2: TCP/IP Network Interface/Internet Layer Connection Protocols（第 13–14 章：地址解析与 ARP、逆向地址解析与 RARP，原书第 276–307 页，含全部 10 幅原尺寸插图与 3 幅原版表格）

## Table of Contents / 目录

- [Part II-2: TCP/IP Network Interface/Internet Layer Connection Protocols / 第 II-2 部分：TCP/IP 网络接口/网际层连接协议](#part-ii-2-tcpip-network-interfaceinternet-layer-connection-protocols-第-ii-2-部分tcpip-网络接口网际层连接协议)
- [Chapter 13: Address Resolution and the TCP/IP Address Resolution Protocol (ARP) / 第 13 章 地址解析与 TCP/IP 地址解析协议（ARP）](#chapter-13-address-resolution-and-the-tcpip-address-resolution-protocol-arp-第-13-章-地址解析与-tcpip-地址解析协议arp)
  - [Address Resolution Concepts and Issues / 地址解析的概念与问题](#address-resolution-concepts-and-issues-地址解析的概念与问题)
    - [The Need for Address Resolution / 地址解析的必要性](#the-need-for-address-resolution-地址解析的必要性)
      - [Addressing at Layer 2 and Layer 3 / 第 2 层与第 3 层寻址](#addressing-at-layer-2-and-layer-3-第-2-层与第-3-层寻址)
    - [General Address Resolution Methods / 通用地址解析方法](#general-address-resolution-methods-通用地址解析方法)
    - [Address Resolution Through Direct Mapping / 通过直接映射进行地址解析](#address-resolution-through-direct-mapping-通过直接映射进行地址解析)
      - [How Direct Mapping Works / 直接映射的工作原理](#how-direct-mapping-works-直接映射的工作原理)
      - [Problems with Direct Mapping / 直接映射的问题](#problems-with-direct-mapping-直接映射的问题)
    - [Dynamic Address Resolution / 动态地址解析](#dynamic-address-resolution-动态地址解析)
      - [How Dynamic Addressing Works / 动态寻址的工作原理](#how-dynamic-addressing-works-动态寻址的工作原理)
    - [Dynamic Address Resolution Caching and Efficiency Issues / 动态地址解析的缓存与效率问题](#dynamic-address-resolution-caching-and-efficiency-issues-动态地址解析的缓存与效率问题)
      - [Other Enhancements to Dynamic Resolution / 动态解析的其他增强机制](#other-enhancements-to-dynamic-resolution-动态解析的其他增强机制)
  - [TCP/IP Address Resolution Protocol (ARP) / TCP/IP 地址解析协议（ARP）](#tcpip-address-resolution-protocol-arp-tcpip-地址解析协议arp)
    - [ARP Address Specification and General Operation / ARP 地址规范与常规操作](#arp-address-specification-and-general-operation-arp-地址规范与常规操作)
      - [ARP Message Types and Address Designations / ARP 消息类型与地址标识](#arp-message-types-and-address-designations-arp-消息类型与地址标识)
      - [ARP General Operation / ARP 一般操作流程](#arp-general-operation-arp-一般操作流程)
    - [ARP Message Format / ARP 消息格式](#arp-message-format-arp-消息格式)
    - [ARP Caching / ARP 缓存](#arp-caching-arp-缓存)
      - [Static and Dynamic ARP Cache Entries / 静态与动态 ARP 缓存表项](#static-and-dynamic-arp-cache-entries-静态与动态-arp-缓存表项)
      - [Cache Entry Expiration / 缓存表项过期](#cache-entry-expiration-缓存表项过期)
      - [Other Caching Features / 其他缓存特性](#other-caching-features-其他缓存特性)
    - [Proxy ARP / 代理 ARP](#proxy-arp-代理-arp)
  - [TCP/IP Address Resolution for IP Multicast Addresses / 针对 IP 组播地址的 TCP/IP 地址解析](#tcpip-address-resolution-for-ip-multicast-addresses-针对-ip-组播地址的-tcpip-地址解析)
  - [TCP/IP Address Resolution for IP Version 6 / 针对 IPv6 的 TCP/IP 地址解析](#tcpip-address-resolution-for-ip-version-6-针对-ipv6-的-tcpip-地址解析)
- [Chapter 14: Reverse Address Resolution and the TCP/IP Reverse Address Resolution Protocol (RARP) / 第 14 章 逆向地址解析与 TCP/IP 逆向地址解析协议（RARP）](#chapter-14-reverse-address-resolution-and-the-tcpip-reverse-address-resolution-protocol-rarp-第-14-章-逆向地址解析与-tcpip-逆向地址解析协议rarp)
  - [The Reverse Address Resolution Protocol (RARP) / 逆向地址解析协议（RARP）](#the-reverse-address-resolution-protocol-rarp-逆向地址解析协议rarp)
    - [RARP General Operation / RARP 的一般工作流程](#rarp-general-operation-rarp-的一般工作流程)
    - [Limitations of RARP / RARP 的局限性](#limitations-of-rarp-rarp-的局限性)

### List of Figures / 插图目录

- Figure 13-1: Why address resolution is necessary / 图 13-1：为何需要地址解析
- Figure 13-2: Address resolution through direct mapping / 图 13-2：通过直接映射进行地址解析
- Figure 13-3: Address resolution problems with large hardware address size / 图 13-3：硬件地址长度较大时的地址解析问题
- Figure 13-4: Dynamic address resolution / 图 13-4：动态地址解析
- Figure 13-5: Address Resolution Protocol (ARP) transaction process / 图 13-5：地址解析协议（ARP）事务处理流程
- Figure 13-6: ARP message format / 图 13-6：ARP 消息格式
- Figure 13-7: ARP Proxy operation / 图 13-7：代理 ARP 工作流程
- Figure 13-8: Mapping of multicast IP addresses to IEEE 802 multicast MAC addresses / 图 13-8：组播 IP 地址到 IEEE 802 组播 MAC 地址的映射
- Figure 14-1: Operation of the Reverse Address Resolution Protocol (RARP) / 图 14-1：逆向地址解析协议（RARP）的工作过程
- Figure 14-2: Reverse Address Resolution Protocol (RARP) operation / 图 14-2：逆向地址解析协议（RARP）操作流程

---
# Part II-2: TCP/IP Network Interface/Internet Layer Connection Protocols / 第 II-2 部分：TCP/IP 网络接口/网际层连接协议

The second layer of the OSI Reference Model is the data link layer; it corresponds to the TCP/IP network interface layer. At this layer, most local area network (LAN), wide area network (WAN), and wireless LAN (WLAN) technologies are defined, such as Ethernet and IEEE 802.11.

> OSI 参考模型的第二层是数据链路层，它对应于 TCP/IP 模型的网络接口层。大多数局域网（LAN）、广域网（WAN）和无线局域网（WLAN）技术都在这一层定义，例如以太网和 IEEE 802.11。

The third layer of the OSI Reference Model is the network layer, also called the internet layer in the TCP/IP model. At this layer, internetworking protocols are defined, the most notable being the Internet Protocol (IP).

> OSI 参考模型的第三层是网络层，在 TCP/IP 模型中也称为网际层。网络互连协议都在这一层定义，其中最著名的是网际协议（IP）。

The second and third layers are intimately related, because messages sent at the network layer must be carried over individual physical networks at the data link layer. They perform different tasks, but as neighbors in the protocol stack, they must cooperate with each other.

> 第二层和第三层之间关系密切，因为在网络层发送的消息必须通过数据链路层的各个物理网络来承载。尽管它们执行不同的任务，但作为协议栈中的相邻层，它们必须相互协作。

A set of protocols serves the important task of linking together these two layers and allowing them to work together. The problem is deciding where exactly these protocols should live. They are sort of the black sheep of the networking world. Nobody denies their importance, but they always think they belong in “the other guy’s” layer. For example, since these protocols pass data on layer 2 networks, the folks who deal with layer 2 technologies say the protocols belong at layer 3. But those who work with layer 3 protocols consider these low-level protocols that provide services to layer 3, and hence put them as part of layer 2.

> 有一组协议承担着将这两层连接起来并使其协同工作的重要任务。问题在于如何确定这些协议究竟应该归属于哪一层。它们在网络世界中有点像是“异类”。没有人否认它们的重要性，但大家总是认为它们应该属于“别人那一层”。例如，由于这些协议在第 2 层网络上传输数据，负责第 2 层技术的人员认为这些协议属于第 3 层；而研究第 3 层协议的人员则认为这些是为第 3 层提供服务的底层协议，因而将它们划归为第 2 层的一部分。

So where do these protocols go? Well, to some extent, it doesn’t really matter. I consider them somewhat special, so I gave them their own home. Welcome to networking layer limbo, also known as OSI model layer 2.5. This is where I put a couple of protocols that serve as glue between the data link and network layers. The main job performed here is address resolution, or providing mappings between layer 2 and layer 3 addresses. This resolution can be done in either direction, and is represented by the two TCP/IP protocols described in this part: the Address Resolution Protocol (ARP) and the Reverse Address Resolution Protocol (RARP), which, despite their similarities, are used for rather different purposes.

> 那么，这些协议究竟该归到哪里呢？在某种程度上，这其实并不重要。我认为它们颇为特殊，因此为它们安排了一个专属归宿。欢迎来到网络分层的“中间地带”，也被称为 OSI 模型的第 2.5 层。我将几个在数据链路层和网络层之间充当“粘合剂”的协议放在了这里。这一层执行的主要工作是地址解析，即提供第 2 层地址与第 3 层地址之间的映射。这种解析可以双向进行，其代表就是本部分将要介绍的两个 TCP/IP 协议：地址解析协议（ARP）和逆向地址解析协议（RARP）。尽管两者颇为相似，但它们的用途却截然不同。

I suggest familiarity with the basics of layer 2 and layer 3 (described in Parts I-2 and I-3) before proceeding here. In particular, some understanding of IP addressing is helpful, though not strictly necessary.

> 建议在继续阅读本部分之前，先熟悉第 2 层和第 3 层的基础知识（参见第 I-2 部分和第 I-3 部分）。特别是对 IP 寻址有一定了解会很有帮助，尽管这并非严格必需。

# Chapter 13: Address Resolution and the TCP/IP Address Resolution Protocol (ARP) / 第 13 章 地址解析与 TCP/IP 地址解析协议（ARP）

Communication on an internetwork is accomplished by sending data at layer 3 using a network layer address, but the actual transmission of that data occurs at layer 2 using a data link layer address. This means that every device with a fully specified networking protocol stack will have both a layer 2 and a layer 3 address. It is necessary to define some way of being able to link these addresses together. Usually, this is done by taking a network layer address and determining what data link layer address goes with it. This process is called address resolution.

> 互连网络上的通信是通过在第 3 层使用网络层地址发送数据来实现的，但数据的实际传输则发生在第 2 层，使用的是数据链路层地址。这意味着每一台具备完整网络协议栈的设备都会同时拥有第 2 层地址和第 3 层地址。因此，必须定义某种方式将这些地址关联起来。通常的做法是根据已知的网络层地址，确定与之对应的数据链路层地址。这一过程称为地址解析。

In this chapter, I look at the problem of address resolution at both a conceptual and practical level, with, of course, a focus on how it is done in the TCP/IP protocol suite. I begin with an overview of address resolution in general terms, which describes the issues involved in the process. I then fully describe the TCP/IP Address Resolution Protocol (ARP), probably the best-known and most commonly used address resolution technique. I then provide a brief look at how address resolution is done for multicast addresses in the Internet Protocol (IP), and finally, the method used in the new IP version 6 (IPv6).

> 在本章中，我将从概念和实践两个层面探讨地址解析问题，当然重点在于 TCP/IP 协议族是如何实现这一过程的。我首先从一般意义上概述地址解析，介绍这一过程中涉及的各类问题；接着全面阐述 TCP/IP 地址解析协议（ARP），它很可能是最广为人知且使用最广泛的地址解析技术；随后简要介绍网际协议（IP）中组播地址的解析方式，最后探讨新一代 IP 版本 6（IPv6）所采用的方法。

## Address Resolution Concepts and Issues / 地址解析的概念与问题

Due to the prominence of TCP/IP in the world of networking, most discussions of address resolution jump straight to TCP/IP’s ARP. This protocol is indeed important, and we will take a look at it later in this chapter. However, the basic problem of address resolution is not unique to any given implementation that deals with it, such as ARP. To provide better understanding of resolving addresses between the data link layer and the network layer and to support our examination of ARP, we’ll begin by looking at the matter in more general terms.

> 由于 TCP/IP 在网络领域占据主导地位，大多数关于地址解析的讨论都会直接切入 TCP/IP 的 ARP 协议。该协议确实非常重要，我们将在本章稍后对其进行探讨。然而，地址解析这一基本问题并非某个特定实现（如 ARP）所独有。为了更好地理解如何在数据链路层和网络层之间解析地址，并为后续剖析 ARP 打下基础，我们先从更通用的角度来审视这一问题。

I start by discussing the need for address resolution in general terms. I then describe the two main methods for solving the address resolution problem: direct mapping and dynamic resolution. I also explore some of the efficiency issues involved in practical dynamic address resolution, with a focus on the importance of caching.

> 我首先从一般意义上讨论地址解析的必要性，然后介绍解决地址解析问题的两种主要方法：直接映射和动态解析。此外，我还将探讨实际动态地址解析中所涉及的一些效率问题，并重点说明缓存的重要性。

### The Need for Address Resolution / 地址解析的必要性

Some people may balk at the notion of address resolution and the need for protocols that perform this function. In Chapter 5’s discussion of the OSI Reference Model, I talked extensively about how the whole point of having conceptual layers was to separate logical functions and allow higher-layer protocols to be hidden from lower-layer details. Given this, why do you need address resolution protocols that tie protocols and layers together?

> 有些人可能会对地址解析的概念以及专门执行此功能的协议的必要性感到困惑。在第 5 章讨论 OSI 参考模型时，我曾详细阐述过，划分概念层次的全部意义在于分离逻辑功能，使高层协议免受底层细节的影响。既然如此，为什么还需要地址解析协议将不同协议和层次绑定在一起呢？

This is true. However, the OSI Reference Model is exactly that—a model. There are often practicalities that arise that require solutions that don’t strictly fit the layer model. When the model doesn’t fit reality, the model must yield. And so it is in dealing with the problem of address resolution.

> 话虽如此，但 OSI 参考模型终究只是一个模型。现实中经常会出现一些实际需求，要求采用并不严格符合分层模型的解决方案。当模型与现实不符时，模型必须向现实妥协。处理地址解析问题时正是如此。

#### Addressing at Layer 2 and Layer 3 / 第 2 层与第 3 层寻址

When you consider the seven layers of the OSI Reference Model, there are two that deal with addressing: the data link layer and the network layer. The physical layer is not strictly concerned with addressing at all, but rather, only with sending at the bit level. The layers above the network layer all work with network layer addresses.

> 纵观 OSI 参考模型的七个层次，涉及寻址的只有两层：数据链路层和网络层。物理层严格来说完全不关心寻址，只负责比特级别的传输；而网络层之上的各层则都使用网络层地址。

But why is addressing done at two different layers? The answer is that they are very different types of addresses that are used for different purposes. The layer 2 addresses (such as IEEE 802 MAC addresses) are used for local transmissions between hardware devices that can communicate directly. They are used to implement basic local area network (LAN), wireless LAN (WLAN), and wide area network (WAN) technologies. In contrast, layer 3 addresses (most commonly, IP addresses) are used in internetworking to create the equivalent of a massive virtual network at the network layer.

> 那么，为什么要在两个不同的层次上进行寻址呢？答案在于，这两类地址截然不同，用途也各异。第 2 层地址（如 IEEE 802 MAC 地址）用于能够直接通信的硬件设备之间的本地传输，它们用于实现基础的局域网（LAN）、无线局域网（WLAN）和广域网（WAN）技术。相比之下，第 3 层地址（最常见的是 IP 地址）用于网络互连，以便在网络层构建出一个相当于庞大虚拟网络的环境。

The most important distinction between these types of addresses is between layers 2 and 3: Layer 2 deals with directly connected devices (on the same network), while layer 3 deals with indirectly connected devices (as well as directly connected ones). Say, for example, you want to connect to the web server at http://www.tcpipguide.com. This is a website that runs on a server that has an Ethernet card in it that’s used for connecting it to its Internet service provider site. However, even if you know its MAC address, you cannot use it to talk directly to this server using the Ethernet card in your home PC, because the devices are on different networks—in fact, they may be on different continents!

> 这两类地址最重要的区别在于第 2 层与第 3 层的职责不同：第 2 层处理直接相连的设备（位于同一网络中），而第 3 层处理间接相连的设备（同时也涵盖直接相连的设备）。举例来说，假设你想连接到位于 http://www.tcpipguide.com 的 Web 服务器。该网站运行在一台装有以太网卡的服务器上，这张网卡用于将其连接到互联网服务提供商（ISP）站点。然而，即便你知道它的 MAC 地址，也无法使用家中电脑的以太网卡直接与该服务器通信，因为这两台设备位于不同的网络中——事实上，它们甚至可能身处不同的大洲！

Instead, you communicate at layer 3, using the IP and higher-layer protocols such as the Transmission Control Protocol (TCP) and Hypertext Transfer Protocol (HTTP). Your request is routed from your home machine, through a sequence of routers to the server at The TCP/IP Guide, and the response is routed back to you. The communication is, logically, at layers 3 and above; you send the request not to the MAC address of the server’s network card, but rather to the server’s IP address.

> 取而代之的是，你在第 3 层进行通信，使用 IP 以及诸如传输控制协议（TCP）和超文本传输协议（HTTP）等高层协议。你的请求从家中的计算机出发，经由一系列路由器转发至 *The TCP/IP Guide* 的服务器，而响应也会沿路路由返回给你。从逻辑上看，这次通信发生在第 3 层及更高层；你并非将请求发送给服务器网卡的 MAC 地址，而是发送给服务器的 IP 地址。

However, though you can virtually connect devices at layer 3, these connections are really conceptual only. When you send a request using IP, it is sent one hop at a time, from one physical network to the next. At each of these hops, an actual transmission occurs at the physical and data link layers. When your request is sent to your local router at layer 3, the actual request is encapsulated in a frame using whatever method you physically connect to the router, and then passed to the router using its data link layer address. The same happens for each subsequent step, until finally, the router nearest the destination sends to the destination using its data link (MAC) address. This is illustrated in Figure 13-1.

> 然而，尽管你可以在第 3 层实现设备之间的虚拟连接，但这些连接实际上只是概念上的。当你使用 IP 发送请求时，数据是一跳一跳地从一个物理网络传递到下一个物理网络的。在每一跳上，实际传输都发生在物理层和数据链路层。当你的请求在第 3 层被发送给本地路由器时，实际的请求会根据你与路由器之间的物理连接方式封装成一个帧，然后使用路由器的数据链路层地址传递给它。后续的每一步都是如此，直到最后，距离目标最近的路由器使用目标设备的数据链路（MAC）地址将数据发送给目标。图 13-1 展示了这一过程。

![Figure 13-1: Why address resolution is necessary / 图 13-1：为何需要地址解析](images/fig_13_1.png)

Figure 13-1: Why address resolution is necessary. Even though conceptually the client and server are directly connected at layer 3, in reality, information passing between them goes over multiple layer 2 links. In this example, a client on the local network is accessing a server somewhere on the Internet. Logically, this connection can be made directly between the client and server, but in reality, it is a sequence of physical links at layer 2. In this case, there are six such links, most of them between routers that lie between the client and server. At each step, the decision of where to send the data is made based on a layer 3 address, but the actual transmission must be performed using the layer 2 address of the next intended recipient in the route.

> 图 13-1：为何需要地址解析。尽管在概念上客户端与服务器在第 3 层直接相连，但实际上两者之间传递的信息要经过多条第 2 层链路。在本例中，本地网络上的一台客户端正在访问互联网上某处的一台服务器。从逻辑上讲，这种连接可以直接在客户端和服务器之间建立，但现实中它是由一系列第 2 层物理链路组成的。此处共有六条此类链路，其中大多数位于客户端与服务器之间的路由器之间。在每一步中，决定将数据发往何处是基于第 3 层地址做出的，但实际传输必须使用路由中下一个预期接收方的第 2 层地址来完成。

The basic problem is that IP addresses are at too high of a level for the physical hardware on networks to deal with; they don’t understand what they are. When your request shows up at the router that connects to The TCP/IP Guide, it can see the http://www.tcpipguide.com server’s IP address, but that isn’t helpful: It needs to send to server’s MAC address.

> 根本问题在于，对于网络上的物理硬件而言，IP 地址所处的层次太高，硬件根本无法理解它们是什么。当你的请求到达连接到 *The TCP/IP Guide* 的路由器时，路由器可以看到 http://www.tcpipguide.com 服务器的 IP 地址，但这还不够：它需要将数据发送到该服务器的 MAC 地址。

The identical issue exists even with communication between devices on a LAN. Even if the web server is sitting on the same desk as the client, the communication is logically at the IP layer, but must also be accomplished at the data link layer. This means you need a way of translating between the addresses at these two layers. This process is called address resolution.

> 即使在局域网内的设备之间通信，也存在完全相同的问题。哪怕 Web 服务器就放在与客户端同一张桌子上，通信在逻辑上仍处于 IP 层，但同时也必须在数据链路层完成。这意味着你需要一种在这两层地址之间进行转换的方法。这一过程就是地址解析。

> **[Key Concept / 核心概念]**
>
> Address resolution is required because internetworked devices communicate logically using layer 3 addresses, but the actual transmissions between devices take place using layer 2 (hardware) addresses.
>
> 之所以需要地址解析，是因为互连网络中的设备在逻辑上使用第 3 层地址进行通信，而设备之间的实际传输则是使用第 2 层（硬件）地址进行的。

### General Address Resolution Methods / 通用地址解析方法

In fact, not only do you need to have a way of making this translation, but you need to be concerned with the manner in which it is done. Since the translation occurs for each hop of every datagram sent over an internetwork, the efficiency of the process is extremely important. You don’t want to use a resolution method that takes a lot of network resources.

> 事实上，你不仅需要一种完成这种转换的方法，还需要关注实现转换的方式。由于在互连网络中发送的每一个数据报在每一跳上都要进行这种转换，该过程的效率至关重要。你显然不希望采用一种会消耗大量网络资源的解析方法。

Address resolution can be accomplished in two basic ways: direct mapping and dynamic resolution.

> 地址解析可以通过两种基本方式实现：直接映射和动态解析。

> **[Note / 注意]**
>
> By necessity, it is not possible to have a fully general address resolution method that works automatically. Since it deals with linking data link layer addresses to network layer addresses, the implementation must be specific to the technologies used in each of these layers. The only method that could really be considered generic would be the use of static, manually updated tables that say, link this layer 3 address to this layer 2 address.” This, of course, is not automatic and brings with it all the limitations of manual configuration.
>
> 从本质上讲，不可能存在一种能够自动运行的完全通用的地址解析方法。由于它涉及将数据链路层地址与网络层地址关联起来，其实现必须针对这两层所采用的具体技术而设计。唯一真正称得上通用的方法，是使用静态的、人工维护的映射表来指明“将这个第 3 层地址关联到这个第 2 层地址”。当然，这种方法无法自动运行，并且会带来人工配置的所有局限性。

### Address Resolution Through Direct Mapping / 通过直接映射进行地址解析

Network layer addresses must be resolved into data link layer addresses numerous times during the travel of each datagram across an internetwork. You therefore want the process to be as simple and efficient as possible. The easiest method of accomplishing this is to do direct mapping between the two types of addresses.

> 每个数据报在穿越互连网络的过程中，网络层地址必须多次解析为数据链路层地址。因此，人们希望这一过程尽可能简单高效。实现这一目标最容易的方法，就是在两类地址之间进行直接映射。

#### How Direct Mapping Works / 直接映射的工作原理

In the direct mapping technique, a formula is used to map the higher-layer address into the lower-layer address. This is the simpler and more efficient technique, but it has some limitations, especially regarding the size of the data link layer address compared to the network layer address.

> 在直接映射技术中，使用一个公式将高层地址映射为底层地址。这是一种更简单、更高效的技术，但它存在一定的局限性，尤其是在数据链路层地址与网络层地址的长度对比方面。

The basic idea behind direct mapping is to choose a scheme for layer 2 and layer 3 addresses so that you can determine one from the other using a simple algorithm. This enables you to take the layer 3 address and follow a short procedure to convert it into a layer 2 address. In essence, whenever you have the layer 3 address, you already have the layer 2 address.

> 直接映射背后的基本思想，是为第 2 层和第 3 层地址选择一种编址方案，使得通过一个简单的算法就能从一个地址推导出另一个地址。这样一来，只要拿到第 3 层地址，执行一个简短的步骤就能将其转换为第 2 层地址。从本质上说，只要你拥有第 3 层地址，就已经拥有了第 2 层地址。

The simplest example of direct mapping would be if you used the same structure and semantics for both data link and network layer addresses. This is generally impractical, because the two types of addresses serve different purposes, and are therefore based on incompatible standards. However, you can still perform direct mapping if you have the flexibility of creating layer 3 addresses that are large enough to encode a complete data link layer address within them. Then determining the layer 2 address is a simply matter of selecting a certain portion of the layer 3 address.

> 直接映射最简单的例子，是对数据链路层地址和网络层地址采用相同的结构和语义。但这通常并不切实际，因为这两类地址用途不同，所依据的标准也互不兼容。不过，如果你能够灵活地创建足够长的第 3 层地址，使其内部足以编码一个完整的数据链路层地址，那么仍然可以实现直接映射。此时，确定第 2 层地址就仅仅是从第 3 层地址中提取特定部分的问题。

As an example, consider a simple LAN technology like ARCNet. It uses a short, 8-bit data link layer address, with valid values of 1 to 255, which can be assigned by an administrator. You could easily set up an IP network on such a LAN by taking a Class C network and using the ARCNet data link layer as the last octet. So, if the network was, for example, 222.101.33.0, you could assign the IP address 222.101.33.1 to the device with ARCNet address #1, the IP address 222.101.33.29 to the device with ARCNet address #29, and so forth, as shown in Figure 13-2.

> 举例来说，考虑像 ARCNet 这样简单的局域网技术。它使用简短的 8 位数据链路层地址，有效取值范围为 1 到 255，可由管理员分配。你可以很容易地在这样的局域网上搭建一个 IP 网络：选用一个 C 类网络，并将 ARCNet 数据链路层地址用作最后一个八位字节。例如，如果网络号为 222.101.33.0，就可以将 IP 地址 222.101.33.1 分配给 ARCNet 地址为 #1 的设备，将 IP 地址 222.101.33.29 分配给 ARCNet 地址为 #29 的设备，依此类推，如图 13-2 所示。

![Figure 13-2: Address resolution through direct mapping / 图 13-2：通过直接映射进行地址解析](images/fig_13_2.png)

Figure 13-2: Address resolution through direct mapping. With a small hardware address size, you can easily map each hardware address to a layer 3 address. As you can see in this figure, when the hardware address is small, it is easy to define a mapping that directly corresponds to a portion of a layer 3 address. In this example, an 8-bit MAC address, such as the one used for ARCNet, is mapped to the last byte of the device’s IP address, thereby making address resolution a trivial matter.

> 图 13-2：通过直接映射进行地址解析。当硬件地址长度较小时，可以轻松将每个硬件地址映射到第 3 层地址。如图所示，当硬件地址较短时，很容易定义一种直接对应于第 3 层地址某一部分的映射关系。在本例中，一个 8 位 MAC 地址（例如 ARCNet 所使用的地址）被映射到设备 IP 地址的最后一个字节，从而使地址解析变得轻而易举。

The appeal of this system is obvious. Conceptually, it is trivial to understand—to get the hardware address for a device, you just use the final eight bits of the IP address. It’s also very simple to program devices to perform, and highly efficient, requiring no exchange of data on the network at all.

> 这种方案的吸引力显而易见。从概念上讲，它极易理解——要获取某台设备的硬件地址，只需取其 IP 地址的最后 8 位即可。同时，在设备上编程实现也非常简单，而且效率极高，完全不需要在网络上进行任何数据交换。

> **[Key Concept / 核心概念]**
>
> When the layer 2 address is smaller than the layer 3 address, it is possible to define a direct mapping between them so that the hardware address can be determined directly from the network layer address. This makes address resolution extremely simple, but reduces flexibility in how addresses are assigned.
>
> 当第 2 层地址小于第 3 层地址时，可以在两者之间定义直接映射，从而直接从网络层地址推导出硬件地址。这使得地址解析极其简单，但降低了地址分配的灵活性。

#### Problems with Direct Mapping / 直接映射的问题

Unfortunately, direct mapping works only when it is possible to express the data link layer address as a function of the network layer address. Consider instead the same IP address, 222.101.33.29, which is running on an Ethernet network. Here, the data link layer addresses are hardwired into the hardware itself (they can sometimes be overridden, but usually this is not done). More important, the MAC address is 48 bits wide, not 8. This means the layer 2 address is bigger than the layer 3 address, and there is no way to do direct mapping, as Figure 13-3 illustrates. As you can see, when the layer 2 address is larger in size than the layer 3 address, it is not possible to define a mapping between them that can be used for address resolution.

> 遗憾的是，直接映射只有在能够将数据链路层地址表示为网络层地址的函数时才能奏效。不妨换个场景，假设同一个 IP 地址 222.101.33.29 运行在以太网中。在这里，数据链路层地址是固化在硬件本身的（虽然有时可以被覆盖修改，但通常不会这么做）。更重要的是，以太网的 MAC 地址宽度为 48 位，而不是 8 位。这意味着第 2 层地址比第 3 层地址更长，因此无法进行直接映射，如图 13-3 所示。由此可见，当第 2 层地址的长度大于第 3 层地址时，无法在两者之间定义可用于地址解析的映射关系。

![Figure 13-3: Address resolution problems with large hardware address size / 图 13-3：硬件地址长度较大时的地址解析问题](images/fig_13_3.png)

Figure 13-3: Address resolution problems with large hardware address size. Direct mapping is impossible when the layer 2 address is larger in size than the layer 3 address.

> 图 13-3：硬件地址长度较大时的地址解析问题。当第 2 层地址的长度大于第 3 层地址时，直接映射是不可能实现的。

> **[Note / 注意]**
>
> When the hardware address size exceeds the network layer address size, you could do a partial mapping. For example, you could use the IP address to get part of the MAC address and hope you don’t have any duplication in the bits you didn’t use. This method is not well suited to regular transmissions, but is used for resolving multicast addresses in IPv4 to Ethernet addresses. You’ll see how this is done near the end of the chapter.
>
> 当硬件地址长度超过网络层地址长度时，可以进行部分映射。例如，可以利用 IP 地址得到 MAC 地址的一部分，并寄希望于未使用的比特位不会出现冲突。这种方法不太适用于常规传输，但被用于将 IPv4 中的组播地址解析为以太网地址。你将在本章末尾看到具体做法。

In general, then, direct mapping is not possible when the layer 3 address is smaller than the layer 2 address. Consider that Ethernet is the most popular technology at layer 2 and uses a 48-bit address, and IP is the most popular technology at layer 3 and uses a 32-bit address. This is one reason why direct mapping is a technique that is not widely used.

> 因此，总体而言，当第 3 层地址小于第 2 层地址时，直接映射是不可行的。考虑到以太网是最流行的第 2 层技术，采用 48 位地址，而 IP 是最流行的第 3 层技术，采用 32 位地址，这正是直接映射技术未能得到广泛应用的原因之一。

What about the next generation of IP? IPv6 supports massive 128-bit addresses (see Chapter 25). Furthermore, regular (unicast) addresses are even defined using a method that creates them from data link layer addresses using a special mapping. This would, in theory, allow IPv6 to use direct mapping for address resolution. However, the decision was made to have IPv6 use dynamic resolution just as IPv4 does. One reason might be historical, since IPv4 uses dynamic resolution. However, the bigger reason is probably due to a disadvantage of direct mapping: its inflexibility. Dynamic resolution is a more generalized solution, because it allows data link layer and network layer addresses to be independent, and its disadvantages can be mostly neutralized through careful implementation, as you will see.

> 那么下一代 IP 又如何呢？IPv6 支持长达 128 位的海量地址（参见第 25 章）。此外，常规（单播）地址的定义甚至采用了通过特殊映射从数据链路层地址生成的方法。从理论上讲，这将允许 IPv6 使用直接映射来进行地址解析。然而，最终的决策是让 IPv6 像 IPv4 一样采用动态解析。原因之一可能是历史延续性，因为 IPv4 使用的就是动态解析；但更重要的原因很可能是直接映射本身的一个缺点：缺乏灵活性。动态解析是一种更具通用性的解决方案，因为它允许数据链路层地址与网络层地址相互独立，而且正如你即将看到的，通过精心的实现，动态解析的缺点大部分都可以被消除。

In fact, evidence for this can be seen in the fact that dynamic resolution of IP is defined on ARCNet, the example I just used. You could do direct mapping there, but it restricts you to a certain pattern of IP addressing that reduces flexibility.

> 事实上，这一点从我刚才举的 ARCNet 例子中就能得到印证——ARCNet 上同样定义了 IP 的动态解析机制。你固然可以在那里使用直接映射，但它会将你限制在某种特定的 IP 编址模式中，从而降低了灵活性。

### Dynamic Address Resolution / 动态地址解析

You just saw that direct mapping provides a simple and highly efficient means of resolving network layer addresses into data link layer addresses. Unfortunately, it is a technique that you either cannot or should not use in a majority of cases. You cannot use it when the size of the data link layer address is larger than that of the network layer address. You shouldn’t use it when you need flexibility, because direct mapping requires you to make layer 3 and layer 2 addresses correspond.

> 你刚刚看到，直接映射提供了一种将网络层地址解析为数据链路层地址的简单而高效的方法。遗憾的是，在绝大多数情况下，你既不能使用、也不应使用这种技术。当数据链路层地址的长度大于网络层地址时，你无法使用它；当你需要灵活性时，你也不应使用它，因为直接映射要求你必须让第 3 层地址与第 2 层地址形成对应关系。

The alternative to direct mapping is a technique called dynamic address resolution. This uses a special protocol that allows a device with only an IP address to determine the corresponding data link layer address, even if the two address types take completely different forms. This is normally done by interrogating one or more other devices on a local network to determine what data link layer address corresponds to a given IP address. This is more complex and less efficient than direct mapping, but it’s more flexible.

> 直接映射的替代方案是一种称为动态地址解析的技术。它使用一种专用协议，使仅知道 IP 地址的设备能够确定对应的数据链路层地址，即使这两类地址的形式完全不同也没关系。这通常是通过询问本地网络上的一个或多个其他设备，来确定哪个数据链路层地址对应于给定的 IP 地址。与直接映射相比，这种方法更复杂、效率也较低，但它要灵活得多。

#### How Dynamic Addressing Works / 动态寻址的工作原理

To understand how dynamic addressing works, you can consider a simple analogy. I’m sure you’ve seen a limousine driver who is waiting to pick up a person at the airport. (Well, you’ve seen it in a movie, haven’t you?) This is similar to the problem here: The driver knows the name of the person who will be transported, but not the person’s face (a type of “local address” in a manner of speaking!). To find the person, the driver holds up a card bearing that person’s name. Everyone other than that person ignores the card, but the named individual should recognize it and approach the driver.

> 要理解动态寻址的工作原理，可以借助一个简单的类比。你一定见过在机场等候接人的豪华轿车司机（好吧，至少在电影里见过吧？）。这与我们面临的问题很相似：司机知道要接的乘客的姓名，但不知道对方的长相（某种意义上算是一种“本地地址”！）。为了找到这个人，司机会举起一块写有对方姓名的牌子。除了那个人之外，其他人都会忽略这块牌子；而被写到名字的那位乘客则会认出自己的名字并走向司机。

You do the same thing with dynamic address resolution in a network. Let’s say that Device A wants to send to Device B but knows only Device B’s network layer address (its “name”) and not its data link layer address (its “face”). It broadcasts a layer 2 frame containing the layer 3 address of Device B—this is like holding up the card with someone’s name on it. The devices other than Device B don’t recognize this layer 3 address and ignore it. Device B, however, knows its own network layer address. It recognizes this in the broadcast frame and sends a direct response back to Device A. This tells Device A what Device B’s layer 2 address is, and the resolution is complete. Figure 13-4 illustrates the process.

> 网络中的动态地址解析采用的也是同样的方法。假设设备 A 想向设备 B 发送数据，但只知道设备 B 的网络层地址（它的“姓名”），而不知道它的数据链路层地址（它的“长相”）。于是，设备 A 广播一个包含设备 B 第 3 层地址的第 2 层帧——这就好比举起写有某人姓名的接机牌。除设备 B 以外的其他设备不认识这个第 3 层地址，便会忽略它。而设备 B 知道自己的网络层地址，它在广播帧中认出了自己的地址，并直接向设备 A 返回响应。这样一来，设备 A 就知道了设备 B 的第 2 层地址，解析过程随之完成。图 13-4 展示了这一过程。

> **[Key Concept / 核心概念]**
>
> Dynamic address resolution is usually implemented using a special protocol. A device that knows only the network layer address of another device can use this protocol to request the other device’s hardware address.
>
> 动态地址解析通常通过专用协议来实现。仅知道另一台设备网络层地址的设备，可以使用该协议请求对方的硬件地址。

![Figure 13-4: Dynamic address resolution / 图 13-4：动态地址解析](images/fig_13_4.png)

Figure 13-4: Dynamic address resolution. The device that wants to send data broadcasts a request asking for a response with a hardware address from the other device. Device A needs to send data to Device B, but knows only its IP address (IPB) and not its hardware address. Device A broadcasts a request asking to be sent the hardware address of the device using the IP address IPB. Device B responds back to Device A directly with the hardware address.

> 图 13-4：动态地址解析。希望发送数据的设备会广播一个请求，要求另一台设备回复其硬件地址。设备 A 需要向设备 B 发送数据，但只知道其 IP 地址（IPB），不知道其硬件地址。设备 A 广播一个请求，询问使用 IP 地址 IPB 的设备的硬件地址，设备 B 则直接向设备 A 回复自己的硬件地址。

Direct mapping is very simple, but as you can see, dynamic resolution isn’t exactly rocket science either! It’s a simple technique that is easily implemented. Furthermore, it removes the restrictions associated with direct mapping. There is no need for any specific relationship between the network layer address and the data link layer address; they can have a completely different structure and size.

> 直接映射确实非常简单，但如你所见，动态解析也绝非什么高深莫测的火箭科学！它同样是一种简单且易于实现的技术。此外，它消除了直接映射所带来的限制。网络层地址与数据链路层地址之间不再需要存在任何特定的对应关系，它们可以拥有完全不同的结构和长度。

There is one nagging issue though: the efficiency problem. Where direct mapping involves a quick calculation, dynamic resolution requires you to use a protocol to send a message over the network. Fortunately, there are techniques that you can employ to remove some of the sting of this cost through careful implementation.

> 不过，还有一个棘手的问题：效率问题。直接映射只需一次快速计算，而动态解析则需要通过协议在网络上发送消息。幸运的是，通过精心的实现，我们可以采用一些技术来大幅减轻这种开销带来的影响。

### Dynamic Address Resolution Caching and Efficiency Issues / 动态地址解析的缓存与效率问题

You’ve now seen how dynamic address resolution removes the restrictions that you saw in direct mapping, thereby allowing you to easily associate layer 2 and layer 3 addresses of any size or structure. The only problem with it is that each address resolution requires you to send an extra message that would not be required in direct mapping. Worse yet, since you don’t know the layer 2 identity of the recipient, you must use a broadcast message (or at least a multicast), which means that many devices on the local network must take resources to examine the data frame and check which IP address is being resolved.

> 现在你已经看到，动态地址解析消除了直接映射中的种种限制，使你能够轻松关联任意长度或结构的第 2 层和第 3 层地址。它唯一的问题在于，每次地址解析都需要发送一条直接映射所不需要的额外消息。更糟糕的是，由于你不知道接收方的第 2 层身份，必须使用广播消息（或至少是组播消息），这意味着本地网络上的许多设备都不得不消耗资源来检查该数据帧，看看正在解析的是哪个 IP 地址。

Sure, sending one extra message may not seem like that big of a deal, and the frame doesn’t have to be very large since it contains only a network layer address and some control information. However, when you have to do this for every hop of every datagram transmission, the overhead really adds up. For this reason, while basic dynamic address resolution is simple and functional, it’s usually not enough. You must add some intelligence to the implementation of address resolution in order to reduce the impact on the performance of continual address resolutions.

> 诚然，多发一条消息似乎算不上什么大事，而且这个帧也不必很大，因为它只包含一个网络层地址和一些控制信息。然而，如果每次数据报传输的每一跳都要这样做，开销就会迅速累积。正因如此，尽管基本的动态地址解析简单且可行，但通常还远远不够。必须在地址解析的实现中加入一些智能机制，以降低持续进行地址解析对性能造成的影响。

Consider that most devices on a local network send to only a small handful of other physical devices and tend to do so over and over again. This is a phenomenon known as locality of reference, which is observed in a variety of different areas in the computing field. If you send a request to an Internet website from your office PC, it will need to go first to your company network’s local router, so you will need to resolve the router’s layer 2 address. If you later click a link on that site, that request will also need to go to the router. In fact, almost everything you do off your local network probably goes first to that same router (commonly called a default gateway). Having to do a fresh resolution each time would be, well, stupid. It would be like having to look up the phone number of your best friend every time you want to call to say hello.

> 试想一下，本地网络上的大多数设备通常只向极少数几台其他物理设备发送数据，而且往往会反复这样做。这种现象称为引用局部性（locality of reference），在计算机领域的许多方面都能观察到。如果你从办公室电脑向某个互联网网站发送请求，该请求首先需要发往公司网络的本地路由器，因此你需要解析该路由器的第 2 层地址。稍后如果你点击了该网站上的一个链接，这个新请求同样需要发往该路由器。事实上，你发往本地网络之外的几乎所有通信，大概都要先经过这同一台路由器（通常称为默认网关）。如果每次都要重新解析一次，那未免太愚蠢了——这就好比每次想给最好的朋友打电话问好时，都得重新查一遍他的电话号码一样。

To avoid being accused of making address resolution protocols that are, well, stupid, designers always include a caching mechanism. After a device’s network layer address is resolved to a data link layer address, the link between the two is kept in the memory of the device for a period of time. When it needs the layer 2 address the next time, the device just does a quick lookup in its cache. This means that instead of doing a broadcast on every datagram, you do it only once for a whole sequence of datagrams.

> 为了避免被人指责设计出“愚蠢的”地址解析协议，设计者们总是会加入缓存机制。当一台设备的网络层地址被解析为数据链路层地址后，两者之间的对应关系会在设备内存中保留一段时间。下次再需要该第 2 层地址时，设备只需在缓存中进行一次快速查找即可。这意味着，你无需为每个数据报都执行广播，而是对一整串数据报只需广播一次。

Caching is by far the most important performance-enhancing tool in dynamic resolution. It transforms what would otherwise be a very wasteful process into one that, most of the time, is no less efficient than direct mapping. It does, however, add complexity. The cache table entries must be maintained. There is also the problem that the information in the table may become stale over time. What happens if you change the network layer address or the data link layer address of a device? For this reason, cache entries must be set to expire periodically. The discussion of caching in TCP/IP’s ARP later in this chapter shows some of the particulars of how these issues are handled.

> 缓存无疑是动态解析中最重要的性能提升手段。它将一个原本非常浪费资源的过程，转化为在大多数时候效率不亚于直接映射的机制。不过，它也带来了额外的复杂性：缓存表中的条目需要加以维护，而且表中的信息随着时间的推移可能会过时。如果某台设备的网络层地址或数据链路层地址发生了变化该怎么办？因此，必须为缓存条目设置定期过期机制。本章稍后关于 TCP/IP ARP 缓存的讨论将展示处理这些问题的具体细节。

#### Other Enhancements to Dynamic Resolution / 动态解析的其他增强机制

Other enhancements are also possible to the basic dynamic resolution scheme. Let’s consider again our example of sending a request to the Internet. You send a request that needs to go to the local router, so you resolve its address and send it the request. A moment later, the reply comes back to the router to be sent to you, so the router needs your address. Thus, it would have to do a dynamic resolution on you, even though you just exchanged frames. Again, this is stupid. Instead, you can improve efficiency through cross-resolution; when Device A resolves the address of Device B, Device B also adds the entry for Device A to its cache.

> 除了缓存之外，还可以对基本的动态解析方案进行其他增强。让我们再次回到向互联网发送请求的例子。你发送一个需要发往本地路由器的请求，于是你解析了路由器的地址并把请求发了过去。片刻之后，回复返回到路由器并准备转发给你，因此路由器需要你的地址。这样一来，尽管你们刚刚才交换过帧，路由器却不得不对你再做一次动态解析。这同样很愚蠢。相反，可以通过交叉解析（cross-resolution）来提高效率：当设备 A 解析设备 B 的地址时，设备 B 同时也将设备 A 的条目添加到自己的缓存中。

Another improvement can be made, too. If you think about it, the devices on a local network are going to talk to each other fairly often, even if they aren’t chatting right now. If Device A is resolving Device B’s network layer address, it will broadcast a frame that Devices C, D, E, and so on all see. Why not have them also update their cache tables with resolution information that they see, for future use?

> 还可以做出另一项改进。仔细想想，本地网络上的设备之间往往会相当频繁地通信，即便它们眼下并没有在对话。当设备 A 正在解析设备 B 的网络层地址时，它会广播一个帧，而设备 C、D、E 等也都会看到这个帧。为什么不让它们也利用所看到的解析信息来更新各自的缓存表，以备将来使用呢？

These and other enhancements all serve to cut down on the efficiency problems with dynamic address resolution. They combine to make dynamic resolution close enough to direct mapping in overall capability that there is no good reason not to use it. Once again, you can see some more particulars of this in the section that describes ARP’s caching feature.

> 这些增强措施以及其他类似机制，都有助于缓解动态地址解析的效率问题。它们结合在一起，使动态解析在整体能力上已经足够接近直接映射，以至于没有充分的理由不去采用它。同样，你可以在介绍 ARP 缓存特性的小节中看到更多具体细节。

Incidentally, one other performance-improving idea sometimes comes up during this discussion: Instead of preceding a datagram transmission with an extra broadcast step for address resolution, why not just broadcast the datagram and be done with it? You actually could do this, and if the datagram were small enough, it would be more efficient. Usually, though, datagrams are large, while resolution frames can be quite compact; it makes sense to do a small broadcast and then a large unicast rather than a large broadcast. Also, suppose you did broadcast this one datagram. What about the next datagram and the one after that? Each of these would then need to be broadcast also. When you do a resolution with caching, you need to broadcast only once in a while, instead of continually.

> 顺便提一下，在讨论这一问题时，有时还会有人提出另一种提升性能的想法：既然在传输数据报之前还要多走一步地址解析广播，为什么不干脆直接把数据报广播出去一了百了呢？实际上你确实可以这么做，而且如果数据报足够小，这样做的效率还会更高。不过，数据报通常比较大，而地址解析帧则非常紧凑；与其发一个大广播，不如先发一个小广播再发一个大单播，这样显然更合理。此外，假设你把这一个数据报广播出去了，那下一个数据报以及再下一个呢？它们每一个都不得不再次广播。而当你采用带缓存的地址解析时，只需偶尔广播一次，而不必持续不断地广播。

## TCP/IP Address Resolution Protocol (ARP) / TCP/IP 地址解析协议（ARP）

ARP is a full-featured, dynamic resolution protocol used to match IP addresses to underlying data link layer addresses. Originally developed for Ethernet, it has now been generalized to allow IP to operate over a wide variety of layer 2 technologies.

> ARP 是一种功能完备的动态地址解析协议，用于将 IP 地址与底层数据链路层地址相匹配。它最初是为以太网开发的，如今已经通用化，使 IP 能够在多种多样的第 2 层技术上运行。

> **[Note / 注意]**
>
> The Address Resolution Protocol described here is used for resolving unicast addresses in version 4 of the Internet Protocol (IPv4). Multicast addresses under IPv4 use a direct mapping method, and IPv6 uses the new Neighbor Discovery (ND) Protocol instead of ARP. These methods are both discussed near the end of this chapter.
>
> 此处介绍的地址解析协议用于解析网际协议第 4 版（IPv4）中的单播地址。IPv4 中的组播地址采用直接映射方法，而 IPv6 则使用新的邻居发现（ND）协议来取代 ARP。这两种方法都将在本章末尾进行讨论。

> **[Related Information / 相关信息]**
>
> For a discussion of ARP-related issues in networks with mobile IP devices, see Chapter 30.
>
> 关于包含移动 IP 设备的网络中与 ARP 相关的问题讨论，请参阅第 30 章。

> **[Related Information / 相关信息]**
>
> The software application arp, which is used to administer the TCP/IP ARP implementation on a host, is covered in Chapter 88.
>
> 用于在主机上管理 TCP/IP ARP 实现的软件应用程序 `arp`，将在第 88 章中介绍。

Physical networks function at layers 1 and 2 of the OSI Reference Model and use data link layer addresses. In contrast, internetworking protocols function at layer 3, interconnecting these physical networks to create a possibly huge internetwork of devices specified using network layer addresses. Address resolution is the process whereby network layer addresses are resolved into data link layer addresses. This permits data to be sent one hop at a time across an internetwork.

> 物理网络工作在 OSI 参考模型的第 1 层和第 2 层，并使用数据链路层地址。相比之下，网络互连协议工作在第 3 层，将这些物理网络互连起来，从而构建出一个由网络层地址标识的、规模可能极其庞大的互连网络。地址解析就是将网络层地址解析为数据链路层地址的过程，这使得数据能够一跳一跳地跨越互连网络进行传输。

The problem of address resolution was apparent from the very start in the development of the TCP/IP protocol suite. Much of the early development of IP was performed on the then-fledgling Ethernet LAN technology; this was even before Ethernet had been officially standardized as IEEE 802.3. It was necessary to define a way to map IP addresses to Ethernet addresses to allow communication over Ethernet networks.

> 在 TCP/IP 协议族的开发伊始，地址解析问题就已经显现出来。IP 的许多早期开发工作都是在当时尚处起步阶段的以太网局域网技术上进行的，那时以太网甚至尚未正式标准化为 IEEE 802.3。因此，必须定义一种将 IP 地址映射到以太网地址的方法，以实现在以太网上的通信。

As we have already seen in this chapter, there are two basic methods to correlate IP and Ethernet addresses: direct mapping or dynamic resolution. However, Ethernet addresses are 48 bits long, while IP addresses are only 32 bits, which immediately rules out direct mapping. Furthermore, the designers of IP wanted the flexibility that results from using the dynamic resolution model. To this end, they developed the TCP/IP Address Resolution Protocol (ARP). This protocol is described in one of the earliest of the Internet RFCs still in common use: RFC 826, “An Ethernet Address Resolution Protocol,” which was published in 1982.

> 正如我们在本章前面所看到的，关联 IP 地址与以太网地址有两种基本方法：直接映射或动态解析。然而，以太网地址长达 48 位，而 IP 地址只有 32 位，这立刻排除了直接映射的可能。此外，IP 的设计者们也希望获得动态解析模型所带来的灵活性。为此，他们开发了 TCP/IP 地址解析协议（ARP）。该协议定义于至今仍被广泛使用的最早的互联网 RFC 文档之一：发布于 1982 年的 RFC 826《以太网地址解析协议》（“An Ethernet Address Resolution Protocol”）。

The name makes clear that ARP was originally developed for Ethernet. Thus, it represents a nexus between the most popular layer 2 LAN protocol and the most popular layer 3 internetworking protocol. This is true even two decades later. However, it was also obvious from the beginning that even though Ethernet was a very common way of transporting IP, it would not be the only one. Therefore, ARP was made a general protocol that was capable of resolving addresses from IP to Ethernet as well as numerous other data link layer technologies.

> 从名称中可以清楚地看出，ARP 最初是为以太网开发的。因此，它成为了最流行的第 2 层局域网协议与最流行的第 3 层网络互连协议之间的纽带——即使在二十年后依然如此。然而，从一开始人们也很清楚，尽管以太网是承载 IP 的非常常见的方式，但它绝不会是唯一的方式。因此，ARP 被设计成一种通用协议，不仅能够将 IP 地址解析为以太网地址，还能解析为众多其他数据链路层技术的地址。

The basic operation of ARP involves encoding the IP address of the intended recipient in a broadcast message. It is sent on a local network to allow the intended recipient of an IP datagram to respond to the source with its data link layer address. This is done using a simple request and reply method. A special format is used for ARP messages, which are passed down to the local data link layer for transmission.

> ARP 的基本操作是将预期接收方的 IP 地址编码到一条广播消息中。该消息在本地网络上发送，以便 IP 数据报的预期接收方能够用自己的数据链路层地址向源设备做出响应。这是通过一种简单的请求与应答方式完成的。ARP 消息采用专门的格式，并向下传递给本地数据链路层进行传输。

> **[Key Concept / 核心概念]**
>
> ARP was developed to facilitate dynamic address resolution between IP and Ethernet and can now be used on other layer 2 technologies as well. It works by allowing an IP device to send a broadcast on the local network, and it requests a response with a hardware address from another device on the same local network.
>
> 开发 ARP 是为了促进 IP 与以太网之间的动态地址解析，如今也可用于其他第 2 层技术。它的工作原理是允许一台 IP 设备在本地网络上发送广播，请求同一本地网络上的另一台设备回复其硬件地址。

This basic operation is supplemented by methods to improve performance. Since it was known from the start that having to perform a resolution using broadcast for each datagram was ridiculously inefficient, ARP has always used a cache, where it keeps bindings between IP addresses and data link layer addresses on the local network. Over time, various techniques have been developed to improve the methods used for maintaining cache entries. Refinements and additional features, such as support for cross-resolution by pairs of devices as well as proxy ARP, have also been defined over the years and added to the basic ARP feature set.

> 这一基本操作还辅以多种提升性能的方法。由于人们从一开始就知道，为每个数据报都通过广播执行地址解析极其低效，因此 ARP 始终使用缓存来保存本地网络上 IP 地址与数据链路层地址之间的绑定关系。随着时间的推移，人们开发了各种技术来改进缓存条目的维护方法。多年来，人们还定义了许多改进与附加特性（例如支持成对设备之间的交叉解析以及代理 ARP），并将它们添加到基本的 ARP 功能集中。

### ARP Address Specification and General Operation / ARP 地址规范与常规操作

An ARP transaction begins when a source device on an IP network has an IP datagram to send. It must first decide whether the destination device is on the local network or a distant network. If it’s the former, it will send directly to the destination; if it’s the latter, it will send the datagram to one of the routers on the physical network for forwarding. Either way, it will determine the IP address of the device that needs to be the immediate destination of its IP datagram on the local network. After packaging the datagram it will pass it to its ARP software for address resolution.

> 当 IP 网络上的源设备有一个 IP 数据报需要发送时，一次 ARP 事务便开始了。它必须首先判断目标设备是位于本地网络还是远程网络。如果是前者，它将直接发送给目标设备；如果是后者，它会将数据报发送给物理网络上的某台路由器进行转发。无论哪种情况，源设备都会确定其 IP 数据报在本地网络上需要发往的直接目标设备的 IP 地址。封装好数据报之后，源设备会将其交给自身的 ARP 软件进行地址解析。

The basic operation of ARP is a request and response pair of transmissions on the local network. The source (the one that needs to send the IP datagram) transmits a broadcast containing information about the destination (the intended recipient of the datagram). The destination then responds via unicast back to the source, telling the source the hardware address of the destination.

> ARP 的基本操作是在本地网络上进行一对请求与响应传输。源设备（需要发送 IP 数据报的一方）发送一条广播，其中包含有关目标设备（数据报的预期接收方）的信息。随后，目标设备通过单播向源设备返回响应，告知源设备自己的硬件地址。

#### ARP Message Types and Address Designations / ARP 消息类型与地址标识

The terms *source* and *destination* apply to the same devices throughout the transaction. However, there are two different messages sent in ARP: one from the source to the destination and one from the destination to the source. For each ARP message, the *sender* is the one that is transmitting the message and the *target* is the one receiving it. Thus, the identity of the sender and target changes for each message. Here's how the sender and target identities work for requests and replies:

> 在整个事务过程中，**源（source）**和**目的（destination）**这两个术语始终指代同一对设备。然而，ARP 中会发送两条不同的消息：一条从源发往目的，另一条从目的发往源。对于每一条 ARP 消息，**发送方（sender）**是指发出该消息的设备，而**目标（target）**是指接收该消息的设备。因此，发送方与目标的身份会随着每条消息而互换。请求消息与应答消息中发送方和目标的身份对应关系如下：

- **Request:** For the initial request, the sender is the source (the device with the IP datagram to send), and the target is the destination.

> - **请求（Request）：**对于初始请求，发送方是源设备（即需要发送 IP 数据报的设备），目标是目的设备。

- **Reply:** For the reply to the ARP request, the sender is the destination. It replies to the source, which becomes the target.

> - **应答（Reply）：**对于 ARP 请求的应答，发送方是目的设备。它向源设备发回应答，此时源设备成为目标。

Each of the two parties in any message has two addresses (layer 2 and layer 3) to be concerned with, so the following four different addresses are involved in each message:

> 任意一条消息中的通信双方各自都有两个需要关注的地址（第 2 层地址和第 3 层地址），因此每条消息都涉及以下四个不同的地址：

- **Sender Hardware Address:** The layer 2 address of the sender of the ARP message.

> - **发送方硬件地址（Sender Hardware Address）：**ARP 消息发送方的第 2 层地址。

- **Sender Protocol Address:** The layer 3 (IP) address of the sender of the ARP message.

> - **发送方协议地址（Sender Protocol Address）：**ARP 消息发送方的第 3 层（IP）地址。

- **Target Hardware Address:** The layer 2 address of the target of the ARP message.

> - **目标硬件地址（Target Hardware Address）：**ARP 消息目标的第 2 层地址。

- **Target Protocol Address:** The layer 3 (IP) address of the target.

> - **目标协议地址（Target Protocol Address）：**目标的第 3 层（IP）地址。

These addresses each have a position in the ARP message format, which we'll examine shortly.

> 这些地址在 ARP 消息格式中各自占有固定位置，我们稍后就会详细查看。

#### ARP General Operation / ARP 一般操作流程

With that background in place, let's look at the steps that occur in an ARP transaction. (These steps are also shown graphically in the illustration in Figure 13-5.) This diagram shows the sequence of steps that occur in a typical ARP transaction, as well as the message exchanges between a source and destination device, and the cache checking and update functions. (Incidentally, those little stacks are hard disks, not cans of soup!)

> 具备以上背景知识后，我们来看一次 ARP 事务中发生的具体步骤。（这些步骤也在图 13-5 的插图中以图形方式展示。）该图展示了典型 ARP 事务中的步骤顺序、源设备与目的设备之间的消息交互，以及缓存检查和更新功能。（顺便说一句，图中那些小小的圆柱堆叠画的是硬盘，不是汤罐头！）

![Figure 13-5: Address Resolution Protocol (ARP) transaction process / 图 13-5：地址解析协议（ARP）事务处理流程](images/fig_13_5.png)

Figure 13-5: Address Resolution Protocol (ARP) transaction process. ARP works by having the source device broadcast a request to find the destination, which responds using a reply message. ARP caches are also consulted and updated as needed.

> 图 13-5：地址解析协议（ARP）事务处理流程。ARP 的工作原理是由源设备广播一条请求消息以查找目的设备，目的设备则使用应答消息作出响应。过程中还会按需查询并更新 ARP 缓存。

1. **Source Device Checks Cache:** The source device will first check its cache to determine if it already has a resolution of the destination device. If so, it can skip to step 9.

> 1. **源设备检查缓存：**源设备首先检查自己的缓存，判断其中是否已经存有目的设备的解析记录。如果有，就可以直接跳至第 9 步。

2. **Source Device Generates ARP Request Message:** The source device generates an ARP Request message. It puts its own data link layer address as the Sender Hardware Address and its own IP address as the Sender Protocol Address. It fills in the IP address of the destination as the Target Protocol Address. (It must leave the Target Hardware Address blank, since that it is what it is trying to determine!)

> 2. **源设备生成 ARP 请求消息：**源设备生成一条 ARP 请求（ARP Request）消息。它将自身的数据链路层地址填入发送方硬件地址字段，将自身的 IP 地址填入发送方协议地址字段，并将目的设备的 IP 地址填入目标协议地址字段。（目标硬件地址字段必须留空，因为这正是它试图查询的地址！）

3. **Source Device Broadcasts ARP Request Message:** The source broadcasts the ARP Request message on the local network.

> 3. **源设备广播 ARP 请求消息：**源设备在本地网络上广播这条 ARP 请求消息。

4. **Local Devices Process ARP Request Message:** The message is received by each device on the local network. It is processed, with each device looking for a match on the Target Protocol Address. Those that do not match will drop the message and take no further action.

> 4. **本地设备处理 ARP 请求消息：**本地网络上的每台设备都会收到该消息并加以处理，检查目标协议地址是否与自身匹配。不匹配的设备会直接丢弃该消息，不再采取进一步操作。

5. **Destination Device Generates ARP Reply Message:** The one device whose IP address matches the contents of the Target Protocol Address of the message will generate an ARP Reply message. It takes the Sender Hardware Address and Sender Protocol Address fields from the ARP Request message and uses these as the values for the Target Hardware Address and Target Protocol Address of the reply. It then fills in its own layer 2 address as the Sender Hardware Address and its IP address as the Sender Protocol Address. Other fields are filled in, as explained in the description of the ARP message format in the following section.

> 5. **目的设备生成 ARP 应答消息：**唯一一台 IP 地址与消息中目标协议地址字段内容相匹配的设备将生成一条 ARP 应答（ARP Reply）消息。它取出 ARP 请求消息中的发送方硬件地址和发送方协议地址字段，将其用作应答消息中的目标硬件地址和目标协议地址字段的值；接着，它将自身的第 2 层地址填入发送方硬件地址字段，并将自身的 IP 地址填入发送方协议地址字段。其余字段的填充方式将在下一节关于 ARP 消息格式的说明中介绍。

6. **Destination Device Updates ARP Cache:** If the source needs to send an IP datagram to the destination now, it makes sense that the destination will probably need to send a response to the source at some point soon. (After all, most communication on a network is bidirectional.) Next, as an optimization, the destination device will add an entry to its own ARP cache that contains the hardware and IP addresses of the source that sent the ARP Request. This saves the destination from needing to do an unnecessary resolution cycle later on.

> 6. **目的设备更新 ARP 缓存：**既然源设备现在需要向目的设备发送 IP 数据报，那么目的设备很可能很快也需要向源设备发回响应。（毕竟，网络上的绝大多数通信都是双向的。）因此，作为一种优化措施，目的设备接下来会在自己的 ARP 缓存中添加一条表项，记录发送该 ARP 请求的源设备的硬件地址和 IP 地址。这样一来，目的设备稍后就省去了一次不必要的地址解析周期。

7. **Destination Device Sends ARP Reply Message:** The destination device sends the ARP Reply message. This reply is, however, sent unicast to the source device, because there is no need to broadcast it.

> 7. **目的设备发送 ARP 应答消息：**目的设备发出这条 ARP 应答消息。不过，该应答是以单播（unicast）方式直接发给源设备的，因为没有必要广播它。

8. **Source Device Processes ARP Reply Message:** The source device processes the reply from the destination. It stores the Sender Hardware Address as the layer 2 address of the destination and uses that address for sending its IP datagram.

> 8. **源设备处理 ARP 应答消息：**源设备处理来自目的设备的应答，将发送方硬件地址保存为目的设备的第 2 层地址，并使用该地址发送它的 IP 数据报。

9. **Source Device Updates ARP Cache:** The source device uses the Sender Protocol Address and Sender Hardware Address to update its ARP cache for use in the future when transmitting to this device.

> 9. **源设备更新 ARP 缓存：**源设备利用发送方协议地址和发送方硬件地址更新自己的 ARP 缓存，以便日后再次向该设备传输数据时直接使用。

> **[Key Concept / 核心概念]**
>
> ARP is a relatively simple request-and-reply protocol. The source device broadcasts an ARP Request that's looking for a particular device based on the device's IP address. That device responds with its hardware address in an ARP Reply message.
>
> ARP 是一种相对简单的请求—应答协议。源设备广播一条 ARP 请求消息，依据 IP 地址查找特定设备；该设备则通过 ARP 应答消息返回自己的硬件地址。

Note that this description goes a bit beyond the basic steps in address resolution, because two enhancements are mentioned. One is caching, which you'll explore shortly. The other is cross-resolution (described earlier in this chapter in the overview of caching issues in dynamic resolution), which is step 6 of the process. This is why the source device includes its IP address in the request. It isn't really needed for any other reason, so you can see that this feature was built into ARP from the start.

> 请注意，上述描述略微超出了地址解析最基本的步骤，因为其中提到了两项增强特性。第一项是缓存（caching），你稍后就会深入探讨。第二项是交叉解析（cross-resolution，本章前面在概述动态解析的缓存问题时已介绍过），即上述流程中的第 6 步。这正是源设备在请求消息中附上自身 IP 地址的原因——其他环节其实并不需要它，由此可见这一特性从一开始就内建于 ARP 之中。

### ARP Message Format / ARP 消息格式

You've just seen how address resolution is accomplished in ARP, through an exchange of messages between the source device seeking to perform the resolution and the destination device that responds to it. As with other protocols, a special message format is used for containing the information required for each step of the resolution process.

> 你刚刚看到了 ARP 是如何通过请求解析的源设备与作出响应的目的设备之间的消息交换来完成地址解析的。与其他协议一样，ARP 使用一种专用消息格式来承载解析过程每一步所需的信息。

ARP messages use a relatively simple format. It includes a field describing the type of message (its operational code or *opcode*) and information on both layer 2 and layer 3 addresses. In order to support addresses that may be of varying length, the format specifies the type of protocol used at both layer 2 and layer 3, as well as the length of the addresses used at each of these layers. It then includes space for all four of the address combinations described earlier in this chapter: Sender Hardware Address, Sender Protocol Address, Target Hardware Address, and Target Protocol Address.

> ARP 消息采用相对简单的格式。它包含一个用于描述消息类型的字段（即操作代码，或称**操作码（opcode）**），以及关于第 2 层和第 3 层地址的信息。为了支持长度可能各不相同的地址，该格式同时指明了第 2 层和第 3 层所使用的协议类型，以及这两层各自使用的地址长度。随后，它为本章前面介绍过的全部四种地址组合预留了空间：发送方硬件地址、发送方协议地址、目标硬件地址和目标协议地址。

The format used for ARP messages is described in Table 13-1. Figure 13-6 shows how the ARP message format is designed to accommodate layer 2 and layer 3 addresses of various sizes. This diagram shows the most common implementation, which uses 32 bits for the layer 3 ("Protocol") addresses and 48 bits for the layer 2 hardware addresses. These numbers correspond to the address sizes of the IPv4 and IEEE 802 MAC addresses that are used by Ethernet.

> 表 13-1 描述了 ARP 消息所采用的格式。图 13-6 展示了 ARP 消息格式是如何设计以容纳不同长度的第 2 层和第 3 层地址的。该图呈现的是最常见的实现，其中第 3 层（“协议”）地址为 32 位，第 2 层硬件地址为 48 位——这两个数值正好对应以太网所使用的 IPv4 地址和 IEEE 802 MAC 地址的长度。

![Table 13-1: ARP Message Format](images/table_13_1.png)

![Table 13-2: ARP Hardware Type (HRD) Field Values](images/table_13_2.png)

![Table 13-3: ARP Opcode (OP) Field Values](images/table_13_3.png)

![Figure 13-6: ARP message format / 图 13-6：ARP 消息格式](images/fig_13_6.png)

Figure 13-6: ARP message format.

> 图 13-6：ARP 消息格式。

Once the ARP message has been composed, it is passed down to the data link layer for transmission. The entire contents of the ARP message become the payload for the message actually sent on the network, such as an Ethernet frame on an Ethernet LAN. Note that the total size of the ARP message is variable, since the address fields are of variable length. Normally, though, these messages are quite small. For example, they are only 28 bytes for a network carrying IPv4 datagrams in IEEE 802 MAC addresses.

> ARP 消息构造完成后，会被下交给数据链路层进行传输。整条 ARP 消息的内容将成为网络上实际发送帧的载荷，例如以太网局域网中的以太网帧载荷。需要注意的是，由于各地址字段长度可变，ARP 消息的总长度也是可变的。不过通常情况下，这类消息都非常小——例如，在采用 IEEE 802 MAC 地址承载 IPv4 数据报的网络中，ARP 消息仅有 28 字节。

### ARP Caching / ARP 缓存

ARP is a dynamic resolution protocol, which means that every resolution requires the interchange of messages on the network. Each time a device sends an ARP message, it ties up the local network, consuming network bandwidth that cannot be used for other traffic. ARP messages aren't large, but having to send them for every hop of every IP datagram would represent an unacceptable performance hit on the network. It also wastes time compared to the simpler direct mapping method of resolution. On top of this, the ARP Request message is broadcasted, which means every device on the local network must spend CPU time examining the contents of each one.

> ARP 是一种动态解析协议，这意味着每次地址解析都需要在网络上交换消息。设备每次发送 ARP 消息都会占用本地网络，消耗原本可用于其他流量的网络带宽。尽管 ARP 消息本身并不大，但如果为每个 IP 数据报的每一跳都要发送一次 ARP 消息，将给网络带来不可接受的性能损耗；而且与更简单的直接映射解析方式相比，这也会浪费时间。更重要的是，ARP 请求消息是以广播方式发送的，这意味着本地网络上的每台设备都必须消耗 CPU 时间去检查每一条 ARP 请求的内容。

The general solution to the efficiency issues with dynamic resolution is to employ caching. In addition to reducing network traffic, caching also ensures that the resolution of commonly used addresses is fast, thereby making overall performance comparable to direct mapping. For this reason, caching functionality has been built into ARP from the start.

> 解决动态解析效率问题的通用方法是引入缓存机制。缓存不仅能减少网络流量，还能确保常用地址的解析极为迅速，从而使整体性能接近直接映射。正因如此，缓存功能从一开始就内建于 ARP 之中。

#### Static and Dynamic ARP Cache Entries / 静态与动态 ARP 缓存表项

The ARP cache takes the form of a table containing matched sets of hardware and IP addresses. Each device on the network manages its own ARP cache table. There are two different ways that cache entries can be put into the ARP cache:

> ARP 缓存以表格形式存在，其中存放着成对匹配的硬件地址与 IP 地址。网络上的每台设备各自维护自己的 ARP 缓存表。向 ARP 缓存中写入表项有两种不同的方式：

- **Static ARP Cache Entries:** These are address resolutions that are manually added to the cache table for a device and are kept in the cache on a permanent basis. Static entries are typically managed using a tool such as the `arp` software utility (see Chapter 88).

> - **静态 ARP 缓存表项（Static ARP Cache Entries）：**指手动添加到设备缓存表中、并永久保留在缓存里的地址解析记录。静态表项通常使用诸如 `arp` 实用程序之类的工具进行管理（参见第 88 章）。

- **Dynamic ARP Cache Entries:** These are hardware and IP address pairs that are added to the cache by the software itself as a result of past ARP resolutions that were successfully completed. They are kept in the cache for only a period of time and are then removed.

> - **动态 ARP 缓存表项（Dynamic ARP Cache Entries）：**指由软件自身根据此前成功完成的 ARP 解析结果自动添加到缓存中的硬件地址与 IP 地址对。它们只会在缓存中保留一段时间，随后即被移除。

A device's ARP cache can contain both static and dynamic entries, each of which has advantages and disadvantages. However, dynamic entries are used most often because they are automatic and don't require administrator intervention.

> 一台设备的 ARP 缓存可以同时包含静态表项和动态表项，二者各有优缺点。不过，动态表项的使用最为普遍，因为它们自动生成，无需管理员人工干预。

Static ARP entries are best used for devices that a given device needs to communicate with on a regular basis. For example, a workstation might have a static ARP entry for its local router and file server. Since the entry is static, it is always found in step 1 of the ARP transaction process, and there is no need to ever send resolution messages for the destination in that entry. The disadvantage is that these entries must be manually added, and they must also be changed if the hardware or IP addresses of any of the hardware in the entries change. Also, each static entry takes space in the ARP cache, so you don't want to overuse static entries. It wouldn't be a good idea to have static entries for every device on the network, for example.

> 静态 ARP 表项最适合用于某台设备需要频繁通信的对象。例如，工作站可以为其本地路由器和文件服务器配置静态 ARP 表项。由于该表项是静态的，在 ARP 事务流程的第 1 步总能命中它，从而永远不必针对该表项对应的目的设备发送解析消息。其缺点在于这些表项必须手动添加，而且一旦表项中任何设备的硬件地址或 IP 地址发生变化，都必须手动修改。此外，每条静态表项都会占用 ARP 缓存空间，因此不宜过度使用静态表项——例如，为网络上的每一台设备都配置静态表项就不是个好主意。

#### Cache Entry Expiration / 缓存表项过期

Dynamic entries are added automatically to the cache on an as-needed basis, so they represent mappings for hosts and routers that a given device is actively using. They do not need to be manually added or maintained. However, it is also important to realize that dynamic entries cannot be added to the cache and left there forever—dynamic entries left in place for a long time can become *stale*.

> 动态表项是按需自动添加到缓存中的，因此它们代表的是当前设备正在积极通信的主机和路由器的地址映射，无需手动添加或维护。然而，同样必须认识到，动态表项不能写入缓存后就永久留在那里——长期保留的动态表项可能会**过期失效（stale）**。

Consider Device A's ARP cache, which contains a dynamic mapping for Device B, which is another host on the network. If dynamic entries stayed in the cache forever, the following situations might arise.

> 设想设备 A 的 ARP 缓存中包含网络上另一台主机设备 B 的动态映射。如果动态表项永久停留在缓存中，就可能出现以下情况：

- **Device Hardware Changes:** Device B might experience a hardware failure that requires its network interface card to be replaced. The mapping in Device A's cache would become invalid, since the hardware address in the entry is no longer on the network.

> - **设备硬件变更：**设备 B 可能发生硬件故障，需要更换网卡。由于表项中的硬件地址已不再存在于网络上，设备 A 缓存中的映射就会失效。

- **Device IP Address Changes:** Similarly, the mapping in Device A's cache also would become invalid if Device B's IP address changed.

> - **设备 IP 地址变更：**同样地，如果设备 B 的 IP 地址发生变化，设备 A 缓存中的映射也会失效。

- **Device Removal:** Suppose Device B is removed from the local network. Device A would never need to send to it again at the data link layer, but the mapping would remain in Device A's cache, wasting space and possibly taking up search time.

> - **设备移除：**假设设备 B 从本地网络中被移除。设备 A 今后再也不需要在数据链路层向它发送数据，但该映射仍会残留在设备 A 的缓存中，既浪费空间，又可能增加查找耗时。

To avoid these problems, dynamic cache entries must be set to automatically expire after a period of time. This is handled automatically by the ARP implementation, with typical timeout values being 10 or 20 minutes. After a particular entry times out, it is removed from the cache. The next time that address mapping is needed, a fresh resolution is performed to update the cache. This is very slightly less efficient than static entries, but sending two 28-byte messages every 10 or 20 minutes isn't a big deal.

> 为避免这些问题，动态缓存表项必须设定在一段时间后自动过期。这由 ARP 实现自动处理，典型的超时值通常为 10 分钟或 20 分钟。某条表项超时后会被从缓存中删除；下次再需要该地址映射时，系统会执行一次新的解析来更新缓存。这在效率上比静态表项略低一点，但每隔 10 到 20 分钟发送两条 28 字节的消息实在算不上什么开销。

As mentioned in the overview of ARP operation, dynamic cache entries are added not only when a device initiates a resolution, but when it is the destination device as well. This is another enhancement that reduces unnecessary address resolution traffic.

> 如前面概述 ARP 操作时提到的，动态缓存表项不仅在设备主动发起解析时被添加，在它作为目的设备收到请求时也会被添加。这是另一项减少不必要地址解析流量的增强机制。

#### Other Caching Features / 其他缓存特性

Other enhancements are also typically put into place, depending on the implementation. Standard ARP requires that if Device A initiates resolution with a broadcast, each device on the network should update its own cache entries for Device A, even if they are not the device that Device A is trying to reach. However, these "third-party" devices are not required to *create* new cache entries for Device A in this situation.

> 具体取决于实现方式，通常还会引入其他增强特性。标准 ARP 要求，当设备 A 通过广播发起解析时，网络上的每一台设备——即便它并不是设备 A 要寻找的目标——如果缓存中已有设备 A 的表项，都应当更新该表项。不过，在这种情况下，并不要求这些“第三方”设备为设备 A **新建**缓存表项。

The issue here is a trade-off. Creating a new cache entry would save any of those devices from needing to resolve Device A's address in the near future. However, it also means every device on the network will quickly have an ARP cache table filled up with the addresses of most of the other devices on the network. This may not be desirable in larger networks. Even in smaller ones, this model may not make sense, given that modern computing is client/server in nature and peer devices on a LAN may not often communicate directly. Some devices may choose to create such cache entries, but they may set them to expire after a very short time to avoid filling the cache.

> 这里存在一种权衡。为设备 A 新建缓存表项，可以让这些设备在不久的将来免去解析设备 A 地址的开销；但同时这也意味着网络上每台设备的 ARP 缓存表很快就会被网络中绝大多数其他设备的地址填满。这在大型网络中可能并不理想。即便在小型网络中，这种做法也未必合理，因为现代计算以客户端/服务器架构为主，局域网内的对等设备之间可能并不经常直接通信。某些设备可能会选择创建此类缓存表项，但会将它们的过期时间设得很短，以避免占满缓存。

Each ARP implementation is also responsible for any other housekeeping required to maintain the cache. For example, if a device is on a local network with many hosts and its cache table is too small, it might be necessary for older, less frequently used entries to be removed to make room for newer ones. Ideally, the cache should be large enough to hold all the other devices with which a device communicates on a regular basis on the network, along with some room for ones it occasionally talks to.

> 每种 ARP 实现还负责维护缓存所需的其他日常管理工作。例如，如果某台设备位于主机数量众多的本地网络中，而其缓存表容量偏小，就可能需要淘汰较旧、较少使用的表项，为新表项腾出空间。理想情况下，缓存应当足够大，足以容纳该设备在网络上定期通信的所有其他设备，并为偶尔通信的设备留出一定余量。

### Proxy ARP / 代理 ARP

ARP was designed to be used by devices that are directly connected on a local network. Each device on the network should be capable of sending both unicast and broadcast transmissions directly to one another. Normally, if Device A and Device B are separated by a router, they would not be considered local to each other. Device A would not send directly to Device B or vice versa; they would send to the router instead at layer 2 and would be considered two hops apart at layer 3.

> ARP 最初是为直接连接在同一本地网络上的设备设计的。网络中的每台设备都应当能够直接向彼此发送单播和广播传输。通常情况下，如果设备 A 和设备 B 之间隔着一台路由器，它们就不会被视为处于同一本地网络。设备 A 不会直接向设备 B 发送数据，反之亦然；它们在第 2 层会将数据发给路由器，而在第 3 层则被视为相距两跳。

In some networking situations, however, there might be two physical network segments that are in the same IP network or subnetwork and are connected by a router. In other words, Device A and Device B might be on different networks at the data link layer level, but on the same IP network or subnet. When this happens, Device A and Device B will each think the other is on the local network when they look to send IP datagrams.

> 然而，在某些组网场景下，可能存在两个物理网段，它们同属于一个 IP 网络或子网，但由一台路由器相连。换言之，设备 A 和设备 B 在数据链路层上位于不同的网络，而在 IP 层却处于同一个 IP 网络或子网中。出现这种情况时，设备 A 和设备 B 在准备发送 IP 数据报时，都会以为对方就在自己的本地网络上。

In this situation, suppose that Device A wants to send a datagram to Device B. It doesn't have Device B's hardware address in the cache, so it begins an address resolution. When it broadcasts the ARP Request message to get Device B's hardware address, however, it will quickly run into a problem: Device B is not on Device A's local network. The router between them will not pass Device A's broadcast onto Device B's part of the network, because routers don't pass hardware-layer broadcasts. Device B will never get the request, and thus Device A will not get a reply containing Device B's hardware address.

> 在这种情况下，假设设备 A 想要向设备 B 发送一个数据报。它的缓存中没有设备 B 的硬件地址，于是发起一次地址解析。然而，当它广播 ARP 请求消息以获取设备 B 的硬件地址时，很快就会遇到问题：设备 B 并不在设备 A 的本地网络上。两者之间的路由器不会把设备 A 的广播转发到设备 B 所在的那一侧网络，因为路由器不转发硬件层广播。设备 B 永远收不到该请求，因而设备 A 也就无法收到包含设备 B 硬件地址的应答。

The solution to this situation is called *ARP proxying* or *Proxy ARP*. In this technique, the router that sits between the local networks is configured to respond to Device A's broadcast on behalf of Device B. It does not send back to Device A the hardware address of Device B. Since they are not on the same network, Device A cannot send directly to Device B anyway. Instead, the router sends Device A its own hardware address. Device A then sends to the router, which forwards the message to Device B on the other network. Of course, the router also does the same thing on Device A's behalf for Device B, and for every other device on both networks, when a broadcast is sent that targets a device that isn't on the same actual physical network as the resolution initiator. This is illustrated in Figure 13-7.

> 解决这一问题的方案称为 **ARP 代理（ARP proxying）**或**代理 ARP（Proxy ARP）**。在这种技术中，位于两个本地网络之间的路由器被配置为代表设备 B 响应设备 A 的广播。它并不会把设备 B 的硬件地址返回给设备 A——既然两者不在同一个物理网络上，设备 A 无论如何也无法直接向设备 B 发送数据帧。相反，路由器会将**自身的**硬件地址发给设备 A。设备 A 随后将数据发给路由器，再由路由器将其转发到另一侧网络上的设备 B。当然，当设备 B 或两侧网络上的任何其他设备广播请求的目标设备并不与解析发起方位于同一实际物理网络时，路由器也会代表设备 A 或其他目标设备执行同样的操作。图 13-7 演示了这一过程。

Proxy ARP provides flexibility for networks where hosts are not all actually on the same physical network but are configured as if they were at the network layer. It can be used to provide support in other special situations where a device cannot respond directly to ARP message broadcasts. It may be used when a firewall is configured for security purposes. A type of proxying is also used as part of Mobile IP to solve the problem of address resolution when a mobile device travels away from its home network.

> 对于那些主机实际上并未全部位于同一物理网络、但在网络层却按同一网络配置的环境，代理 ARP 提供了灵活性。它还可用于其他设备无法直接响应 ARP 广播消息的特殊场景，例如出于安全目的配置防火墙时。移动 IP（Mobile IP）中也使用了某种形式的代理机制，用以解决移动设备离开归属网络时的地址解析问题。

> **[Key Concept / 核心概念]**
>
> Since ARP relies on broadcasts for address resolution, and broadcasts are not propagated beyond a physical network, ARP cannot function between devices on different physical networks. When such operation is required, a device, such as a router, can be configured as an ARP proxy to respond to ARP requests on the behalf of a device on a different network.
>
> 由于 ARP 依赖广播来进行地址解析，而广播不会跨出物理网络传播，因此 ARP 无法在不同物理网络上的设备之间直接工作。当确实需要此类操作时，可以将路由器等设备配置为 ARP 代理，代表另一网络上的设备响应 ARP 请求。

![Figure 13-7: ARP Proxy operation / 图 13-7：代理 ARP 工作流程](images/fig_13_7.png)

Figure 13-7: ARP Proxy operation. These two examples show how a router acting as an ARP proxy returns its own hardware address in response to requests by one device for an address on the other network. In this small internetwork shown, a single router connects two LANs that are on the same IP network or subnet. The router will not pass ARP broadcasts, but has been configured to act as an ARP proxy. In this example, Device A and Device D are each trying to send an IP datagram to the other, and so each broadcasts an ARP Request. The router responds to the request sent by Device A as if it were Device D, giving to Device A its own hardware address (without propagating Device A's broadcast). It will forward the message sent by Device A to Device D on Device D's network. Similarly, it responds to Device D as if it were Device A, giving its own address, then forwarding what Device D sends to it over to the network where Device A is located.

> 图 13-7：代理 ARP 工作流程。这两个示例展示了充当 ARP 代理的路由器如何在响应某设备对另一网络中地址的请求时，返回自身的硬件地址。在图示的小型互联网络中，一台路由器连接着属于同一 IP 网络或子网的两个局域网。该路由器不会转发 ARP 广播，但已被配置为充当 ARP 代理。在此例中，设备 A 和设备 D 都试图向对方发送 IP 数据报，因此各自广播了一条 ARP 请求。路由器会以仿佛自己就是设备 D 的身份响应设备 A 发出的请求，将自身的硬件地址交给设备 A（同时不向外传播设备 A 的广播），随后再把设备 A 发来的消息转发到设备 D 所在网络上的设备 D。同理，它也以仿佛自己就是设备 A 的身份响应设备 D，返回自身地址，再将设备 D 发给它的数据转发至设备 A 所在的网络。

The main advantage of proxying is that it is transparent to the hosts on the different physical network segments. The technique has some drawbacks, however. First, it introduces added complexity. Second, if more than one router connects two physical networks using the same network ID, problems may arise. Third, it introduces potential security risks; since it essentially means that a router impersonates devices by acting as a proxy for them, the potential for a device spoofing another is real. For these reasons, it may be better to redesign the network so that routing is done between physical networks separated by a router, if possible.

> 代理机制的主要优点是它对不同物理网段上的主机完全透明。然而，这项技术也存在一些缺点。首先，它增加了网络复杂度；其次，如果使用相同网络 ID 的两个物理网络之间连接了不止一台路由器，就可能引发问题；第三，它带来了潜在的安全风险——由于代理的本质是路由器冒充其他设备来代为应答，因此确实存在某台设备借此欺骗（spoofing）另一台设备的隐患。出于这些原因，如果条件允许，最好重新规划网络，使路由器分隔的各个物理网络之间通过标准路由进行通信。

## TCP/IP Address Resolution for IP Multicast Addresses / 针对 IP 组播地址的 TCP/IP 地址解析

Like most discussions of address resolution, most of this chapter so far has focused on unicast communication, where a datagram is sent from one source device to one destination device. Whether direct mapping or dynamic resolution is used for resolving a network layer address, it is a relatively simple matter to resolve addresses when there is only one intended recipient of the datagram. As you've seen, TCP/IP uses ARP for its dynamic resolution scheme, which is designed for unicast resolution only.

> 与大多数关于地址解析的讨论一样，本章到目前为止的大部分内容都聚焦于单播（unicast）通信，即数据报从一台源设备发往一台目的设备。无论是使用直接映射还是动态解析来解析网络层地址，只要数据报只有一个预期接收方，地址解析就相对简单。正如你所见，TCP/IP 使用 ARP 作为其动态解析方案，而 ARP 仅针对单播解析而设计。

However, IP also supports multicasting of datagrams, as I explain in the sections on IP multicasting and IP multicast addressing in Chapters 23 and 17, respectively. In this situation, the datagram must be sent to multiple recipients, which complicates matters considerably. You need to establish a relationship of some sort between the IP multicast group address and the addresses of the devices at the data link layer. You could do this by converting the IP multicast datagram to individual unicast transmissions at the data link layer with each using ARP for resolution, but this would be horribly inefficient.

> 不过，IP 也支持数据报的组播（multicasting），我在第 23 章关于 IP 组播以及第 17 章关于 IP 组播编址的章节中对此作了说明。在这种情况下，数据报必须发送给多个接收方，这使得问题复杂得多。你需要在 IP 组播组地址与数据链路层设备地址之间建立某种对应关系。你固然可以在数据链路层将 IP 组播数据报拆分成多条独立的单播传输，并对每条单播分别使用 ARP 解析，但这样做效率极其低下。

When possible, IP makes use of the multicast addressing and delivery capabilities of the underlying network to deliver multicast datagrams on a physical network. Perhaps surprisingly, even though ARP employs dynamic resolution, multicast address resolution is done using a version of the direct mapping technique. By defining a mapping between IP multicast groups and data link layer multicast groups, you enable physical devices to know when to pay attention to multicasted datagrams.

> 在可能的情况下，IP 会利用底层网络的组播编址与投递能力，在物理网络上交付组播数据报。或许令人意外的是，尽管 ARP 采用的是动态解析，组播地址解析却是借助一种直接映射技术来完成的。通过在 IP 组播组与数据链路层组播组之间定义映射关系，物理设备就能知道何时需要关注组播数据报。

The most commonly used multicast-capable data link addressing scheme is the IEEE 802 addressing system best known for its use in Ethernet networks. These data link layer addresses have 48 bits, arranged into two blocks of 24. The upper 24 bits are arranged into a block called the *organizationally unique identifier (OUI)*, with different values assigned to individual organizations; the lower 24 bits are then used for specific devices.

> 最常用的支持组播的数据链路层编址方案是 IEEE 802 编址体系，它因在以太网中的应用而广为人知。这类数据链路层地址长 48 位，分为两个 24 位的区块。高 24 位称为**组织唯一标识符（organizationally unique identifier，OUI）**，不同组织会被分配不同的值；低 24 位则用于标识具体设备。

The Internet Assigned Number Authority (IANA) itself has an OUI that it uses for mapping multicast addresses to IEEE 802 addresses. This OUI is `01:00:5E`. To form a mapping for Ethernet, 24 bits are used for this OUI, and the 25th (of the 48) is always zero. This leaves 23 bits of the original 48 to encode the multicast address. To do the mapping, the lower-order 23 bits of the multicast address are used as the last 23 bits of the Ethernet address starting with `01:00:5E` for sending the multicast message.

> 互联网号码分配机构（IANA）自身拥有一个 OUI，专门用于将组播地址映射到 IEEE 802 地址，该 OUI 为 `01:00:5E`。为了构成面向以太网的映射，48 位中的高 24 位填入该 OUI，第 25 位恒为 0，这样原本的 48 位中就剩下 23 位用于编码组播地址。执行映射时，只需将 IP 组播地址的低 23 位作为以 `01:00:5E` 开头的以太网地址的最后 23 位，即可用来发送组播消息。

Figure 13-8 illustrates how the multicast address mapping process works.

> 图 13-8 演示了组播地址映射过程的工作原理。

> **[Key Concept / 核心概念]**
>
> IP multicast addresses are resolved to IEEE 802 (Ethernet) MAC addresses using a direct mapping technique that uses 23 of the 28 bits in the IP multicast group address.
>
> IP 组播地址通过一种直接映射技术解析为 IEEE 802（以太网）MAC 地址，该映射使用了 IP 组播组地址中 28 位里的 23 位。

Of course, there are 28 unique bits in IP multicast addresses, so this is a "bit" of a problem! What it means is that there is no unique mapping between IP multicast addresses and Ethernet multicast addresses. Since 5 of the 28 bits of the multicast group cannot be encoded in the Ethernet address, 32 (2⁵) different IP multicast addresses map onto each possible Ethernet multicast address. In theory, this would be a problem, but in practice, it isn't. The chances of any two IP multicast addresses on a single network mapping to the same Ethernet multicast address at the same time are pretty small.

> 当然，IP 组播地址中共有 28 个唯一比特位，所以这就带来了一“点（bit）”小问题！这意味着 IP 组播地址与以太网组播地址之间不存在一对一的唯一映射。由于组播组地址的 28 位中有 5 位无法编码进以太网地址，因此会有 32（2⁵）个不同的 IP 组播地址映射到同一个以太网组播地址上。理论上这会是个问题，但在实践中并非如此——在同一网络上恰好同时有两个 IP 组播地址映射到同一个以太网组播地址的概率相当小。

![Figure 13-8: Mapping of multicast IP addresses to IEEE 802 multicast MAC addresses / 图 13-8：组播 IP 地址到 IEEE 802 组播 MAC 地址的映射](images/fig_13_8.png)

Figure 13-8: Mapping of multicast IP addresses to IEEE 802 multicast MAC addresses. Multicast IP addresses are mapped to IEEE 802 multicast MAC addresses by copying the IANA multicast OUI value (`01-00-5E`) to the top 24 bits, setting the 25th bit to zero, and copying the bottom 23 bits of the multicast address to the remaining 23 bits. To create a 48-bit multicast IEEE 802 (Ethernet) address, the top 24 bits are filled in with the IANA's multicast OUI, `01-00-5E`. The 25th bit is zero, and the bottom 23 bits of the multicast group are put into the bottom 23 bits of the MAC address. This leaves 5 bits (shown hatched) that are not mapped to the MAC address, meaning that 32 different IP addresses may have the same mapped multicast MAC address.

> 图 13-8：组播 IP 地址到 IEEE 802 组播 MAC 地址的映射。将组播 IP 地址映射为 IEEE 802 组播 MAC 地址的方法是：将 IANA 组播 OUI 值（`01-00-5E`）复制到高 24 位，将第 25 位置为 0，再将组播地址的低 23 位复制到其余 23 位中。为生成 48 位的组播 IEEE 802（以太网）地址，高 24 位填入 IANA 的组播 OUI `01-00-5E`，第 25 位为 0，组播组的低 23 位放入 MAC 地址的低 23 位。这样会有 5 位（图中斜线阴影部分）未被映射到 MAC 地址，意味着可能有 32 个不同的 IP 地址映射出相同的组播 MAC 地址。

Still, it is possible that two IP multicast groups might be in use on the same physical network and might map to the same data link layer multicast address. For this reason, devices must not assume that all multicast messages they receive are for their groups; they must pass up the messages to the IP layer to check the full IP multicast address to make sure that they really were supposed to get the multicast datagram they received. If they accidentally get one that was intended for a multicast group they are not a member of, they discard it. This happens infrequently, so the relative lack of efficiency is not a large concern.

> 尽管如此，同一物理网络上仍有可能同时使用两个映射到同一数据链路层组播地址的 IP 组播组。因此，设备绝不能假定自己收到的所有组播消息都属于自己加入的组；它们必须将消息上交给 IP 层，检查完整的 IP 组播地址，以确认自己确实应当接收该组播数据报。如果不小心收到发往自身并未加入的组播组的数据报，设备就会将其丢弃。这种情况很少发生，因此这点效率上的微小损失并不构成大问题。

## TCP/IP Address Resolution for IP Version 6 / 针对 IPv6 的 TCP/IP 地址解析

The TCP/IP ARP is a fairly generic protocol for dynamically resolving network layer addresses into data link layer addresses. Even though it was designed for IPv4, the message format allows for variable-length addresses at both the hardware and network layers. This flexibility means it would have been theoretically possible to use it for the new version of IP, IPv6. Some minor changes might have been required, but the technique could have been about the same.

> TCP/IP 的 ARP 是一种相当通用的协议，用于将网络层地址动态解析为数据链路层地址。尽管它是为 IPv4 设计的，但其消息格式在硬件层和网络层均允许使用可变长度的地址。这种灵活性意味着，从理论上讲完全可以将其沿用于新版 IP——IPv6。或许只需做些微调，但整体技术机制本可以大致相同。

The designers of IPv6 chose not to do this, however. Changing IP is a big job that has been under way for many years, providing a rare opportunity to change various aspects of TCP/IP. The Internet Engineering Task Force (IETF) decided to take advantage of the changes in IPv6 to overhaul not only IP itself, but also many of the protocols that support or assist it. In IPv6, the address resolution job of ARP has been combined with several functions performed by the Internet Control Message Protocol (ICMP) in the original TCP/IP suite, supplemented with additional capabilities and defined as the new *Neighbor Discovery (ND) Protocol*.

> 然而，IPv6 的设计者没有选择这样做。对 IP 进行革新是一项历时多年的浩大工程，它为改进 TCP/IP 的方方面面提供了难得的契机。互联网工程任务组（IETF）决定借 IPv6 变革之机，不仅全面重塑 IP 本身，也一并改造众多支撑或辅助 IP 的协议。在 IPv6 中，ARP 所承担的地址解析职责与原 TCP/IP 协议族中由互联网控制消息协议（ICMP）执行的若干功能合并在一起，并增补了其他能力，共同定义为全新的**邻居发现（Neighbor Discovery，ND）协议**。

The term *neighbor* in IPv6 simply refers to devices on a local network, and as the name implies, ND is responsible for tasks related to communicating information between neighbors (among other things). I describe ND briefly in Chapter 36, including a discussion of the various tasks it performs. Here, I focus specifically on how ND performs address resolution.

> 在 IPv6 中，**邻居（neighbor）**一词指的就是本地网络上的设备；顾名思义，ND 负责（除其他任务外）在邻居之间交互信息的相关工作。我在第 36 章中对 ND 作了简要介绍，并讨论了它所执行的各项任务。这里我专门聚焦于 ND 是如何执行地址解析的。

The basic concepts of address resolution in IPv6 ND aren't all that different from those in IPv4 ARP. Resolution is still dynamic and is based on the use of a cache table that maintains pairings of IPv6 addresses and hardware addresses. Each device on a physical network keeps track of this information for its neighbors.

> IPv6 ND 中地址解析的基本概念与 IPv4 ARP 并无太大差异。解析依然是动态的，并且基于一张维护 IPv6 地址与硬件地址对应关系的缓存表。物理网络上的每台设备都会为自己的邻居记录这些信息。

When a source device needs to send an IPv6 datagram to a local network neighbor but doesn't have its hardware address, it initiates the resolution process. For clarity in the text let's say that, as usual, Device A is trying to send to Device B.

> 当源设备需要向本地网络上的某个邻居发送 IPv6 数据报，却没有对方的硬件地址时，它就会发起解析流程。为了行文清晰，我们照例假设设备 A 正试图向设备 B 发送数据。

Instead of sending an ARP Request message, Device A creates an ND *Neighbor Solicitation* message. Now, here's where the first big change can be seen from ARP. If the underlying data link protocol supports multicasting, as Ethernet does, the Neighbor Solicitation message is not broadcast. Instead, it is sent to the *solicited-node address* of the device whose IPv6 address you are trying to resolve. So Device A won't broadcast the message, but it will multicast it to Device B's solicited-node multicast address.

> 设备 A 不再发送 ARP 请求消息，而是构造一条 ND **邻居请求（Neighbor Solicitation）**消息。此时，相比 ARP 的第一处重大变化便显现出来：如果底层数据链路协议像以太网那样支持组播，邻居请求消息就不再通过广播发送，而是发往你试图解析其 IPv6 地址的那台设备的**被请求节点地址（solicited-node address）**。因此，设备 A 不会广播这条消息，而是将其组播至设备 B 的被请求节点组播地址。

The solicited-node multicast address is a special mapping that each device on a multicast-capable network creates from its unicast address; it is described in Chapter 25's discussion of IPv6 multicast addresses. The solicited-node address isn't unique for every IPv6 address, but the odds of any two neighbors on a given network having the same one are small. Each device that receives a multicasted Neighbor Solicitation must still check to make sure it is the device whose address the source is trying to resolve.

> 被请求节点组播地址是支持组播的网络上每台设备根据自身单播地址生成的一种特殊映射地址，第 25 章讨论 IPv6 组播地址时对此有详细说明。被请求节点地址并非对每个 IPv6 地址都唯一，但在给定网络上任意两个邻居恰好拥有相同被请求节点地址的概率很小。每台收到组播邻居请求的设备仍须检查确认自己是否正是源设备试图解析地址的目标设备。

Why bother with this, if devices still have to check each message? The multicast will affect at most a small number of devices. With a broadcast, each and every device on the local network would receive the message, while the use of the solicited-node address means at most that a couple of devices will need to process it. Other devices don't even have to bother checking the Neighbor Solicitation message at all.

> 既然设备仍然必须检查每条消息，那又何必多此一举呢？原因在于，组播至多只会影响极少数设备。若使用广播，本地网络上的每一台设备都会收到该消息；而采用被请求节点地址后，至多只有一两台设备需要处理它，其他设备甚至根本不必费心去检查这条邻居请求消息。

Device B will receive the Neighbor Solicitation and respond back to Device A with a *Neighbor Advertisement*. This is analogous to the ARP Reply and tells Device A the physical address of Device B. Device A then adds Device B's information to its neighbor cache. For efficiency, cross-resolution is supported, as in IPv4 address resolution. This is done by having Device A include its own layer 2 address in the Neighbor Solicitation, assuming it knows it. Device B will record this along with Device A's IP address in Device B's neighbor cache.

> 设备 B 收到邻居请求后，会向设备 A 发回一条**邻居通告（Neighbor Advertisement）**。这类似于 ARP 应答，用来告知设备 A 设备 B 的物理地址。随后，设备 A 将设备 B 的信息添加到自己的邻居缓存中。出于效率考虑，这里同样像 IPv4 地址解析一样支持交叉解析：只要设备 A 知道自身的第 2 层地址，就会将其附在邻居请求消息中，而设备 B 会把该第 2 层地址连同设备 A 的 IP 地址一并记录在自己的邻居缓存里。

> **[Key Concept / 核心概念]**
>
> Address resolution in IPv6 uses the new Neighbor Discovery (ND) Protocol instead of the Address Resolution Protocol (ARP). A device trying to send an IPv6 datagram sends a Neighbor Solicitation message to get the address of another device, which responds with a Neighbor Advertisement. When possible, to improve efficiency, the request is sent using a special type of multicast address rather than broadcast.
>
> IPv6 中的地址解析采用全新的邻居发现（ND）协议，而非地址解析协议（ARP）。试图发送 IPv6 数据报的设备会发出一条邻居请求消息以获取另一台设备的地址，对方则以邻居通告消息作出响应。在条件允许时，为提高效率，请求会通过一种特殊的组播地址而非广播来发送。

This is actually a fairly simplified explanation of how resolution works in IPv6, because ND is quite complicated. Neighbor solicitations and advertisements are also used for other functions, such as testing the reachability of nodes and determining if duplicate addresses are in use. There are many special cases and issues that ND addresses to ensure that no problems develop during address resolution. ND also supports proxied address resolution.

> 以上其实只是对 IPv6 地址解析工作机制的相当简化说明，因为 ND 协议本身非常复杂。邻居请求与邻居通告还用于其他功能，例如检测节点的可达性以及判定网络中是否存在重复使用的地址。ND 处理了诸多特殊情况和细节问题，以确保地址解析过程中不会出错。此外，ND 同样支持代理地址解析。

> **[Note / 说明]**
>
> Even though I put this discussion where it would be near the other discussions of address resolution, ND really isn't a layer connection or lower-level protocol like ARP. It is analogous to ICMP (Chapter 31) in its role and function, and, in fact, makes use of ICMP(v6) messages. One advantage of this architectural change is that there is less dependence on the characteristics of the physical network, so resolution is accomplished in a way that's more similar to other network support activities. Thus, it is possible to make use of facilities that can be applied to all IP datagram transmissions, such as IP security features. Chapter 36 contains much more information on this subject.
>
> 尽管我把这部分讨论放在靠近其他地址解析内容的位置，但 ND 实际上并不像 ARP 那样属于层间衔接或底层协议。它在定位与功能上更类似于 ICMP（第 31 章），事实上也正是借助 ICMPv6 消息来实现的。这一架构变更的优势之一在于减少了对物理网络特性的依赖，使地址解析能够以更接近其他网络辅助活动的方式完成。由此，它也得以复用适用于所有 IP 数据报传输的机制，例如 IP 安全特性。第 36 章对此主题有更详尽的介绍。

# Chapter 14: Reverse Address Resolution and the TCP/IP Reverse Address Resolution Protocol (RARP) / 第 14 章 逆向地址解析与 TCP/IP 逆向地址解析协议（RARP）

In Chapter 13, you explored the operation of the TCP/IP Address Resolution Protocol (ARP). ARP is used when a device needs to determine the layer 2 (hardware) address of some other device but has only its layer 3 (network, IP) address. It broadcasts a hardware layer request, and the target device responds with the hardware address that matches the known IP address.

> 在第 13 章中，你已经了解了 TCP/IP 地址解析协议（ARP）的工作原理。当设备需要确定另一台设备的第 2 层（硬件）地址，但只知道对方的第 3 层（网络层、IP）地址时，就会使用 ARP。它会广播一条硬件层请求，而目标设备则会返回与该已知 IP 地址相匹配的硬件地址。

In theory, it is also possible to use ARP in the opposite way. If you know the hardware address of a device but not its IP address, you could broadcast a request containing the hardware address and get back a response that contains the IP address. In this chapter, you will briefly explore this concept of reverse address resolution.

> 从理论上讲，也可以反向使用 ARP。如果你知道某台设备的硬件地址，但不知道它的 IP 地址，就可以广播一条包含该硬件地址的请求，并收到包含其 IP 地址的应答。在本章中，你将简要探讨这种逆向地址解析的概念。

The obvious first question is why would you ever need to do this? Since you are dealing with communication on an Internet Protocol (IP) internetwork, you are always going to know the IP address of the destination of the datagram you need to send—it’s right there in the datagram itself. You also know your own IP address as well. Or do you?

> 首先一个显而易见的问题是：为什么会需要这样做呢？既然你是在网际协议（IP）互联网络上进行通信，你总是会知道待发送数据报的目标 IP 地址——它就写在数据报本身之中。同时，你也知道自己的 IP 地址。真的是这样吗？

In a traditional TCP/IP network, every normal host on a network knows its IP address because it is stored somewhere on the machine. When you turn on your PC, the TCP/IP software reads the IP address from a file, which allows your PC to learn and start using its IP address. However, there are some devices, such as diskless workstations, that don’t have any means of storing an IP address where it can be easily retrieved. When these units are powered up, they know their physical address only (because it’s wired into the hardware) but not their IP address.

> 在传统的 TCP/IP 网络中，网络上的每台普通主机都知道自己的 IP 地址，因为该地址保存在本机的某个位置。当你打开个人电脑时，TCP/IP 软件会从文件中读取 IP 地址，从而使电脑获知并开始使用自己的 IP 地址。然而，有些设备（例如无盘工作站）没有任何手段可将 IP 地址存储在易于读取的位置。当这些设备加电启动时，它们只知道自己的物理地址（因为物理地址固化在硬件中），而不知道自己的 IP 地址。

The problem you need to solve here is what is commonly called bootstrapping in the computer industry. This refers to the concept of starting something from a zero state; it is analogous to “pulling yourself up by your own bootstraps.” This is seemingly impossible, just as it seems paradoxical to use TCP/IP to configure the IP address that is needed for TCP/IP communications. However, it is indeed possible to do this, by making use of broadcasts, which allow local communication even when the target’s address is not known.

> 这里需要解决的问题，在计算机行业中通常被称为引导（bootstrapping，亦称“自举”）。它指的是从零状态启动某个系统的概念，类似于英文习语中“拽着自己的鞋带把自己拉起来”。这听起来似乎是不可能的，正如利用 TCP/IP 来配置 TCP/IP 通信本身所需的 IP 地址显得有些自相矛盾一样。不过，借助广播机制，这确实是可以实现的——广播使得设备即使在不知道目标地址的情况下也能进行本地通信。

## The Reverse Address Resolution Protocol (RARP) / 逆向地址解析协议（RARP）

The first method devised to address the bootstrapping problem in TCP/IP was the backward use of ARP, which is described in the previous chapter. This technique was formalized in RFC 903, “A Reverse Address Resolution Protocol (RARP),” published in 1984. ARP allows Device A to say, “I am Device A, and I have Device B’s IP address. Device B please tell me your hardware address.” RARP is used by Device A to say, “I am Device A, and I am sending this broadcast using my hardware address; can someone please tell me my IP address?”

> 为解决 TCP/IP 中的引导问题而设计的第一种方法，就是反向使用上一章所介绍的 ARP。该技术在 1984 年发布的 RFC 903《逆向地址解析协议（RARP）》中得以正式规范化。ARP 允许设备 A 询问：“我是设备 A，我知道设备 B 的 IP 地址，设备 B 请告诉我你的硬件地址。”而 RARP 则用于让设备 A 询问：“我是设备 A，我正在使用自己的硬件地址发送这条广播，请问有谁能告诉我我的 IP 地址？”

The two-step operation of RARP is illustrated in Figure 14-1. As the name suggests, RARP works like ARP but in reverse, which is why this diagram is similar to Figure 13-4.

> 图 14-1 展示了 RARP 的两步工作过程。顾名思义，RARP 的工作原理与 ARP 相似，只是方向相反，这也是该示意图与图 13-4 非常相似的原因。

The next question then is who knows Device A’s IP address if Device A doesn’t? The answer is that a special RARP server must be configured to listen for RARP requests and then issue replies to them. Each physical network where RARP is in use must have RARP software running on at least one machine.

> 那么接下来的问题是：如果设备 A 自己都不知道自己的 IP 地址，谁会知道呢？答案是，必须配置一台专门的 RARP 服务器来监听 RARP 请求并作出应答。在使用 RARP 的每一个物理网络中，都必须至少有一台机器运行 RARP 服务器软件。

RARP is not only very similar to ARP, it basically is ARP. RFC 903 doesn’t define a whole new protocol from scratch; it just describes a new method for using ARP to perform the opposite of its normal function. RARP uses ARP messages in the same format as ARP (described in Chapter 13), but uses different opcodes to accomplish its reverse function. As in ARP, a request and reply are used in an exchange. The meaning of the address fields is the same, too: The sender is the device transmitting a message, while the target is the one receiving it.

> RARP 不仅与 ARP 非常相似，从本质上讲它就是 ARP。RFC 903 并没有从零开始定义一套全新的协议，而只是描述了一种利用 ARP 来执行其常规功能之逆操作的新方法。RARP 使用与 ARP（详见第 13 章）格式完全相同的 ARP 报文，只是采用不同的操作码来实现其逆向功能。与 ARP 一样，一次交互由请求和应答组成。地址字段的含义也相同：发送方（Sender）是发送报文的设备，而目标方（Target）是接收报文的设备。

> **[Key Concept / 核心概念]**
>
> The Reverse Address Resolution Protocol (RARP) is the earliest and simplest protocol that’s designed to allow a device to obtain an IP address for use on a TCP/IP network. It is based directly on ARP and works in basically the same way, but in reverse: A device sends a request containing its hardware address, and a device set up as an RARP server responds back with the device’s assigned IP address.
>
> 逆向地址解析协议（RARP）是最早、最简单的协议，旨在让设备能够获取用于在 TCP/IP 网络中通信的 IP 地址。它直接基于 ARP，工作原理基本相同，只是方向相反：设备发送一条包含自身硬件地址的请求，而配置为 RARP 服务器的设备则会回复分配给该设备的 IP 地址。

![Figure 14-1: Operation of the Reverse Address Resolution Protocol (RARP) / 图 14-1：逆向地址解析协议（RARP）的工作过程](images/fig_14_1.png)

Figure 14-1: Operation of the Reverse Address Resolution Protocol (RARP) RARP works like ARP but in reverse; a device broadcasts its hardware address and an RARP server responds with its IP address. Here, instead of Device A providing the IP address of another device and asking for its hardware address, it is providing its own hardware address and asking for an IP address it can use. The answer, in this case, is provided by Device D, which is serving as an RARP server for this network.

> 图 14-1：逆向地址解析协议（RARP）的工作过程。RARP 的工作方式与 ARP 类似，但方向相反；设备广播自身的硬件地址，RARP 服务器则返回其 IP 地址。在此例中，设备 A 并不是提供另一台设备的 IP 地址并询问其硬件地址，而是提供自己的硬件地址并请求一个可供使用的 IP 地址。这里的应答由设备 D 提供，它正作为该网络的 RARP 服务器运行。

### RARP General Operation / RARP 的一般工作流程

Figure 14-2 shows the steps followed in a RARP transaction. As you can see, RARP uses a simple request and reply exchange to allow a device to obtain an IP address.

> 图 14-2 展示了一次 RARP 事务中遵循的步骤。如图所示，RARP 通过简单的请求与应答交互，使设备得以获取 IP 地址。

![Figure 14-2: Reverse Address Resolution Protocol (RARP) operation / 图 14-2：逆向地址解析协议（RARP）操作流程](images/fig_14_2.png)

Figure 14-2: Reverse Address Resolution Protocol (RARP) operation RARP consists of the exchange of one broadcast request message and one unicast reply message.

> 图 14-2：逆向地址解析协议（RARP）操作流程。RARP 由一条广播请求报文和一条单播应答报文的交互组成。

Here’s what happens at each step:

> 以下是每一步的具体过程：

1. **Source Device Generates RARP Request Message** The source device generates an RARP Request message. Thus, it uses the value 3 for the opcode in the message. It puts its own data link layer address as both the Sender Hardware Address and also the Target Hardware Address. It leaves both the Sender Protocol Address and the Target Protocol Address blank, since it doesn’t know either.

> **1. 源设备生成 RARP 请求报文：** 源设备生成一条 RARP 请求（RARP Request）报文。因此，它在报文中使用值为 3 的操作码。它将自身的数据链路层地址同时填入发送方硬件地址（Sender Hardware Address）和目标硬件地址（Target Hardware Address）字段。由于它对发送方协议地址（Sender Protocol Address）和目标协议地址（Target Protocol Address）均不知情，因此将这两个字段留空。

2. **Source Device Broadcasts RARP Request Message** The source broadcasts the ARP Request message on the local network.

> **2. 源设备广播 RARP 请求报文：** 源设备在本地网络上广播该 ARP 请求报文。

3. **Local Devices Process RARP Request Message** The message is received by each device on the local network and processed. Devices that are not configured to act as RARP servers ignore the message.

> **3. 本地设备处理 RARP 请求报文：** 本地网络上的每台设备都会收到并处理该报文。未配置为 RARP 服务器的设备会忽略该报文。

4. **RARP Server Generates RARP Reply Message** Any device on the network that is set up to act as an RARP server responds to the broadcast from the source device. It generates an RARP Reply using an opcode value of 4. It sets the Sender Hardware Address and Sender Protocol Address to its own hardware and IP address, since it is the sender of the reply. It then sets the Target Hardware Address to the hardware address of the original source device. It looks up in a table the hardware address of the source, determines that device’s IP address assignment, and puts it into the Target Protocol Address field.

> **4. RARP 服务器生成 RARP 应答报文：** 网络中任何配置为 RARP 服务器的设备都会响应来自源设备的广播。它使用值为 4 的操作码生成一条 RARP 应答（RARP Reply）报文。由于它是该应答的发送方，因此将发送方硬件地址和发送方协议地址设置为自身的硬件地址和 IP 地址。接着，它将目标硬件地址设置为原源设备的硬件地址，并在映射表中查找源设备的硬件地址，确定分配给该设备的 IP 地址，并将其填入目标协议地址字段。

5. **RARP Server Sends RARP Reply Message** The RARP server sends the RARP Reply message unicast to the device looking to be configured.

> **5. RARP 服务器发送 RARP 应答报文：** RARP 服务器以单播方式将该 RARP 应答报文发送给等待配置的设备。

6. **Source Device Processes RARP Reply Message** The source device processes the reply from the RARP server. It then configures itself using the IP address in the Target Protocol Address supplied by the RARP server.

> **6. 源设备处理 RARP 应答报文：** 源设备处理来自 RARP 服务器的应答，随后使用 RARP 服务器在目标协议地址字段中提供的 IP 地址完成自身配置。

> **[Note / 注意]**
>
> More than one RARP server may respond to a request, if two or more are configured on any local network. The source device will typically use the first reply and discard the others.
>
> 如果任意本地网络中配置了两台或更多 RARP 服务器，可能会有多台 RARP 服务器对同一个请求作出响应。源设备通常会采用收到的第一条应答，并丢弃其余应答。

### Limitations of RARP / RARP 的局限性

RARP is the earliest and most rudimentary of the class of technologies I call host configuration protocols, which I describe in general terms in Chapter 59. As the first of these protocols, RARP was a useful addition to TCP/IP in the early 1980s, but has several shortcomings, the most important of which are as follows:

> RARP 是我所称的“主机配置协议”这一类技术中最早、也最基础的一种，我将在第 59 章中对这类协议作概括性介绍。作为其中的第一个协议，RARP 在 20 世纪 80 年代初期是 TCP/IP 的一项有益补充，但它存在若干缺陷，其中最重要的几点如下：

- **Low-Level Hardware Orientation** RARP works using hardware broadcasts. This means that if you have a large internetwork with many physical networks, you need an RARP server on every network segment. Worse, if you need reliability to make sure RARP keeps running even if one RARP server goes down, you need two on each physical network. This makes centralized management of IP addresses difficult.

> **底层硬件导向：** RARP 依赖硬件广播来工作。这意味着如果你拥有一个包含许多物理网络的大型互联网络，就必须在每个网段上都部署一台 RARP 服务器。更糟糕的是，如果你需要可靠性——确保在一台 RARP 服务器宕机时 RARP 仍能继续运行——就必须在每个物理网络上部署两台服务器。这使得 IP 地址的集中管理变得非常困难。

- **Manual Assignment** RARP allows hosts to configure themselves automatically, but the RARP server must still be set up with a manual table of bindings between hardware and IP addresses. These must be maintained for each server, which is, again, a lot of work for an administrator.

> **手动分配：** 虽然 RARP 允许主机自动配置自身，但 RARP 服务器上仍然必须手动配置硬件地址与 IP 地址之间的绑定表。每台服务器都需要维护这样的映射表，这同样给管理员带来了沉重的工作量。

- **Limited Information** RARP provides a host with only its IP address. It cannot provide other needed information such as, for example, a subnet mask or default gateway.

> **信息有限：** RARP 仅向主机提供其 IP 地址，而无法提供其他必要信息，例如子网掩码或默认网关。

The importance of host configuration has increased dramatically since the early 1980s. Many organizations assign IP addresses dynamically even for hosts that have disk storage, because of the many advantages this provides in administration and because of the efficient use of address space. For this reason, RARP has been replaced by two more capable technologies that operate at higher layers in the TCP/IP protocol stack: BOOTP and DHCP. They are discussed in the application layer section on host configuration protocols, in Chapters 60 through 64.

> 自 20 世纪 80 年代初以来，主机配置的重要性急剧提升。许多组织即使对配有磁盘存储的主机也采用动态分配 IP 地址的方式，因为这在管理上带来诸多优势，同时能高效利用地址空间。正因如此，RARP 已被两种功能更强大、运行在 TCP/IP 协议栈更高层次的技术所取代：BOOTP 和 DHCP。这两种协议将在应用层部分关于主机配置协议的第 60 章至第 64 章中加以讨论。
