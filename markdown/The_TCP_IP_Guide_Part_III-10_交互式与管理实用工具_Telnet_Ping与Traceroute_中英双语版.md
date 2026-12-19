# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第十部分：交互式与管理实用工具及协议（Telnet、Ping、Traceroute 等）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-10: Interactive and Administrative Utilities and Protocols — Chapters 87–88 (pp. 1510–1565)

## Table of Contents / 目录

- [Part III-10: Interactive and Administrative Utilities and Protocols / 第 III-10 部分：交互式与管理类实用工具及协议](#part-iii-10-interactive-and-administrative-utilities-and-protocols-第-iii-10-部分交互式与管理类实用工具及协议)
- [Chapter 87: TCP/IP Interactive and Remote Application Protocols / 第 87 章：TCP/IP 交互式与远程应用协议](#chapter-87-tcpip-interactive-and-remote-application-protocols-第-87-章tcpip-交互式与远程应用协议)
  - [Telnet Protocol / Telnet 协议](#telnet-protocol-telnet-协议)
    - [Telnet Overview, History, and Standards / Telnet 概述、历史与标准](#telnet-overview-history-and-standards-telnet-概述历史与标准)
      - [Telnet History / Telnet 历史](#telnet-history-telnet-历史)
      - [Fundamental Telnet Concepts / Telnet 基本概念](#fundamental-telnet-concepts-telnet-基本概念)
      - [Telnet Applications / Telnet 应用](#telnet-applications-telnet-应用)
    - [Telnet Connections and Client/Server Operation / Telnet 连接与客户机/服务器运行机制](#telnet-connections-and-clientserver-operation-telnet-连接与客户机服务器运行机制)
      - [TCP Sessions and Client/Server Communication / TCP 会话与客户机/服务器通信](#tcp-sessions-and-clientserver-communication-tcp-会话与客户机服务器通信)
      - [Use of Telnet to Access Other Servers / 使用 Telnet 访问其他服务器](#use-of-telnet-to-access-other-servers-使用-telnet-访问其他服务器)
    - [Telnet Communications Model and the Network Virtual Terminal (NVT) / Telnet 通信模型与网络虚拟终端（NVT）](#telnet-communications-model-and-the-network-virtual-terminal-nvt-telnet-通信模型与网络虚拟终端nvt)
      - [The NVT / NVT](#the-nvt-nvt)
      - [NVT ASCII Control Codes / NVT ASCII 控制码](#nvt-ascii-control-codes-nvt-ascii-控制码)
      - [Half-Duplex and Full-Duplex Modes / 半双工与全双工模式](#half-duplex-and-full-duplex-modes-半双工与全双工模式)
    - [Telnet Protocol Commands / Telnet 协议命令](#telnet-protocol-commands-telnet-协议命令)
    - [Telnet Interrupt Handling / Telnet 中断处理](#telnet-interrupt-handling-telnet-中断处理)
  - [Telnet Options and Option Negotiation / Telnet 选项与选项协商](#telnet-options-and-option-negotiation-telnet-选项与选项协商)
    - [Common Telnet Options / 常见 Telnet 选项](#common-telnet-options-常见-telnet-选项)
    - [Telnet Option Negotiation / Telnet 选项协商](#telnet-option-negotiation-telnet-选项协商)
    - [Option Subnegotiation / 选项子协商](#option-subnegotiation-选项子协商)
  - [Berkeley Remote (r) Commands / 伯克利远程（r）命令](#berkeley-remote-r-commands-伯克利远程r命令)
    - [Berkeley Remote Login (rlogin) / 伯克利远程登录（rlogin）](#berkeley-remote-login-rlogin-伯克利远程登录rlogin)
    - [Berkeley Remote Shell (rsh) / 伯克利远程 Shell（rsh）](#berkeley-remote-shell-rsh-伯克利远程-shellrsh)
    - [Other Berkeley Remote Commands / 其他伯克利远程命令](#other-berkeley-remote-commands-其他伯克利远程命令)
  - [Internet Relay Chat Protocol (IRC) / 互联网中继聊天协议（IRC）](#internet-relay-chat-protocol-irc-互联网中继聊天协议irc)
    - [IRC Communication Model and Client/Server Operation / IRC 通信模型与客户端/服务器操作](#irc-communication-model-and-clientserver-operation-irc-通信模型与客户端服务器操作)
    - [Messaging and IRC Channels / 消息传递与 IRC 频道](#messaging-and-irc-channels-消息传递与-irc-频道)
    - [IRC and the Modern Internet / IRC 与现代互联网](#irc-and-the-modern-internet-irc-与现代互联网)
- [Chapter 88: TCP/IP Administration and Troubleshooting Utilities and Protocols / 第 88 章：TCP/IP 管理与故障排除实用程序及协议](#chapter-88-tcpip-administration-and-troubleshooting-utilities-and-protocols-第-88-章tcpip-管理与故障排除实用程序及协议)
  - [TCP/IP Host Name Utility (`hostname`) / TCP/IP 主机名实用程序（`hostname`）](#tcpip-host-name-utility-hostname-tcpip-主机名实用程序hostname)
  - [TCP/IP Communication Verification Utility (`ping`) / TCP/IP 通信验证实用程序（`ping`）](#tcpip-communication-verification-utility-ping-tcpip-通信验证实用程序ping)
    - [Operation of the `ping` Utility / `ping` 实用程序的工作原理](#operation-of-the-ping-utility-ping-实用程序的工作原理)
    - [Basic Use of `ping` / `ping` 的基本用法](#basic-use-of-ping-ping-的基本用法)
    - [Methods of Diagnosing Connectivity Problems Using `ping` / 使用 `ping` 诊断连通性问题的方法](#methods-of-diagnosing-connectivity-problems-using-ping-使用-ping-诊断连通性问题的方法)
    - [`ping` Options and Parameters / `ping` 的选项和参数](#ping-options-and-parameters-ping-的选项和参数)
  - [TCP/IP Route Tracing Utility (`traceroute`) / TCP/IP 路由跟踪实用程序（`traceroute`）](#tcpip-route-tracing-utility-traceroute-tcpip-路由跟踪实用程序traceroute)
    - [Operation of the `traceroute` Utility / `traceroute` 实用程序的工作原理](#operation-of-the-traceroute-utility-traceroute-实用程序的工作原理)
    - [Basic Use of the `traceroute` Utility / `traceroute` 实用程序的基本用法](#basic-use-of-the-traceroute-utility-traceroute-实用程序的基本用法)
    - [`traceroute` Options and Parameters / `traceroute` 的选项和参数](#traceroute-options-and-parameters-traceroute-的选项和参数)
  - [TCP/IP Address Resolution Protocol Utility (`arp`) / TCP/IP 地址解析协议实用程序（`arp`）](#tcpip-address-resolution-protocol-utility-arp-tcpip-地址解析协议实用程序arp)
  - [TCP/IP DNS Name Resolution and Lookup Utilities (`nslookup`, `host`, and `dig`) / TCP/IP DNS 名称解析与查询实用程序（`nslookup`、`host` 和 `dig`）](#tcpip-dns-name-resolution-and-lookup-utilities-nslookup-host-and-dig-tcpip-dns-名称解析与查询实用程序nslookuphost-和-dig)
    - [The `nslookup` Utility / `nslookup` 实用程序](#the-nslookup-utility-nslookup-实用程序)
    - [The `host` Utility / `host` 实用程序](#the-host-utility-host-实用程序)
    - [The dig Utility / dig 实用工具](#the-dig-utility-dig-实用工具)
  - [TCP/IP DNS Registry Database Lookup Utility (whois/nicname) / TCP/IP DNS 注册数据库查询实用工具（whois/nicname）](#tcpip-dns-registry-database-lookup-utility-whoisnicname-tcpip-dns-注册数据库查询实用工具whoisnicname)
  - [TCP/IP Network Status Utility (netstat) / TCP/IP 网络状态实用工具（netstat）](#tcpip-network-status-utility-netstat-tcpip-网络状态实用工具netstat)
    - [The UNIX netstat Utility / UNIX netstat 实用工具](#the-unix-netstat-utility-unix-netstat-实用工具)
    - [The Windows netstat Utility / Windows netstat 实用工具](#the-windows-netstat-utility-windows-netstat-实用工具)
  - [TCP/IP Configuration Utilities (ifconfig, ipconfig, and winipcfg) / TCP/IP 配置实用工具（ifconfig、ipconfig 和 winipcfg）](#tcpip-configuration-utilities-ifconfig-ipconfig-and-winipcfg-tcpip-配置实用工具ifconfigipconfig-和-winipcfg)
    - [The ifconfig Utility for UNIX / 适用于 UNIX 的 ifconfig 实用工具](#the-ifconfig-utility-for-unix-适用于-unix-的-ifconfig-实用工具)
    - [The ipconfig for Windows NT, 2000, and XP / 适用于 Windows NT、2000 和 XP 的 ipconfig](#the-ipconfig-for-windows-nt-2000-and-xp-适用于-windows-nt2000-和-xp-的-ipconfig)
    - [The winipcfg Utility for Windows 95, 98, and Me / 适用于 Windows 95、98 和 Me 的 winipcfg 实用工具](#the-winipcfg-utility-for-windows-95-98-and-me-适用于-windows-9598-和-me-的-winipcfg-实用工具)
  - [Miscellaneous TCP/IP Troubleshooting Protocols / 其他 TCP/IP 故障排除协议](#miscellaneous-tcpip-troubleshooting-protocols-其他-tcpip-故障排除协议)

### List of Figures / 插图目录

- Figure 87-1: Telnet communication and the Network Virtual Terminal (NVT) / 图 87-1：Telnet 通信与网络虚拟终端（NVT）
- Figure 88-1: Operation of the traceroute/tracert utility / 图 88-1：traceroute/tracert 实用程序的工作原理
- Figure 88-2: Windows 95/98/Me winipcfg utility / 图 88-2：Windows 95/98/Me winipcfg 实用工具

---
# Part III-10: Interactive and Administrative Utilities and Protocols / 第 III-10 部分：交互式与管理类实用工具及协议

File and message transfer applications include the File Transfer Protocol (FTP), electronic mail (email), and the World Wide Web, which makes file and message transfer the most important category of classic TCP/IP applications. However, those applications do not represent the only ways that TCP/IP internetworks are used. While not as glamorous as some of the application protocols we have examined so far in this section, interactive and administrative protocols are also important and worth understanding.

> 文件与消息传输应用包括文件传输协议（FTP）、电子邮件（email）以及万维网，这使得文件与消息传输成为经典 TCP/IP 应用中最重要的一类。不过，这些应用并不是使用 TCP/IP 互联网络的唯一方式。尽管交互式与管理类协议不像本节目前为止讨论的某些应用协议那样引人注目，但它们同样重要且值得理解。

This final part of the book covers a couple other categories of TCP/IP applications. The first chapter describes interactive and remote application protocols, which are used traditionally to allow a user of one computer to access another, or to permit the real-time exchange of information. The second chapter discusses TCP/IP administration and troubleshooting utilities, which can be employed by both administrators and end users to manage TCP/IP networks and diagnose problems with them.

> 本书的最后这一部分涵盖另外两类 TCP/IP 应用。第一章介绍交互式与远程应用协议，它们传统上用于允许一台计算机的用户访问另一台计算机，或实现信息的实时交换。第二章讨论 TCP/IP 管理与故障排查实用工具，管理员和最终用户都可以借助它们来管理 TCP/IP 网络并诊断其中的问题。

# Chapter 87: TCP/IP Interactive and Remote Application Protocols / 第 87 章：TCP/IP 交互式与远程应用协议

When it comes to TCP/IP applications, file and message transfer applications get the most attention, because they are the ones used most often on modern internetworks. Another category of TCP/IP application protocols that is less well known is the group that allows users to interactively access and use other computers directly over an internetwork, such as the public Internet. These applications are not often employed by end users today, but they are still important—both from a historical perspective and because of their usefulness in certain circumstances, especially to network administrators.

> 谈及 TCP/IP 应用时，文件与消息传输应用往往最受关注，因为它们是现代互联网络中使用最频繁的一类。另一类不太为人所知的 TCP/IP 应用协议，是允许用户通过互联网络（例如公共互联网）直接以交互方式访问和使用其他计算机的协议组。如今最终用户很少直接使用这些应用，但它们依然很重要——无论是从历史角度来看，还是因为它们在特定场景下的实用性（尤其是对网络管理员而言）。

In this chapter, I provide a brief description of the classic interactive and remote application protocols used in TCP/IP. I first describe the Telnet Protocol, one of the earliest and most conceptually important application protocols in TCP/IP. This discussion includes a description of Telnet client/server communication, the Telnet Network Virtual Terminal (NVT), and Telnet’s protocol commands and options. I then describe the Berkeley remote access family, often called the r commands or protocols because their command names begin with that letter. Finally, I provide a brief overview of the Internet Relay Chat (IRC) protocol, the original interactive chat application of the Internet and one still used widely today.

> 在本章中，我将简要介绍 TCP/IP 中使用的经典交互式与远程应用协议。首先介绍 Telnet 协议，它是 TCP/IP 中最早出现、在概念上也最为重要的应用协议之一；这部分内容涵盖 Telnet 客户机/服务器通信、Telnet 网络虚拟终端（NVT），以及 Telnet 的协议命令与选项。接着介绍伯克利远程访问家族——由于其命令名称均以字母 r 开头，它们常被称为 r 命令或 r 协议。最后，我将简要概述互联网中继聊天（IRC）协议，它是互联网上最早的交互式聊天应用，并且至今仍被广泛使用。

## Telnet Protocol / Telnet 协议

In the very earliest days of internetworking, one of the most important problems that computer scientists needed to solve was how to allow someone operating one computer to access and use another as if that remote user were connected to it locally. The protocol created to meet this need was called Telnet, and the effort to develop it was tied closely to that of the Internet and TCP/IP as a whole. Even though most Internet users today never invoke the Telnet Protocol directly, they use some of its underlying principles indirectly all the time. Every time you send a piece of email, use the File Transfer Protocol (FTP) to transfer a file, or load a web page, you are using technology based on Telnet. For this reason, the Telnet Protocol can make a valid claim to the title of the most historically important application protocol in TCP/IP.

> 在网络互联的最早期阶段，计算机科学家需要解决的最重要问题之一，就是如何让操作一台计算机的人像本地连接一样访问和使用另一台计算机。为满足这一需求而创建的协议名为 Telnet，它的研发工作与互联网以及整个 TCP/IP 协议族的发展紧密相连。尽管如今大多数互联网用户从不直接调用 Telnet 协议，但他们却无时无刻不在间接使用它的一些底层原理。每当你发送一封电子邮件、使用文件传输协议（FTP）传输文件或加载一个网页时，你都在使用基于 Telnet 的技术。正因如此，Telnet 协议完全有资格被称为 TCP/IP 历史上最重要的应用协议。

> **[Background Information / 背景知识]** A basic comprehension of the Transmission Control Protocol (TCP), especially its sliding window mechanism and flow control features, will be helpful in understanding Telnet. Those topics are covered in Chapters 48 and 49.
>
> 对传输控制协议（TCP）——尤其是其滑动窗口机制和流量控制特性——有基本了解，将有助于理解 Telnet。这些主题在第 48 章和第 49 章中进行了介绍。

### Telnet Overview, History, and Standards / Telnet 概述、历史与标准

The history of Telnet actually goes back over a decade before the modern TCP/IP protocol suite that we know today. As I mentioned in my overview of FTP, the early developers of TCP/IP internetworking technologies identified two overall application needs for networks to fill: enabling direct access to resources and also allowing indirect access to resources. FTP was created for indirect access, by allowing users to retrieve a resource from a remote host, use it locally, and if desired, copy it back to its source. Telnet was designed for direct access, by allowing users to access a remote machine and use it as if they were connected to it locally.

> 实际上，Telnet 的历史比我们今天所熟知的现代 TCP/IP 协议族还要早十多年。正如我在 FTP 概述中提到的，早期 TCP/IP 互联网络技术的开发者确定了网络需要满足的两类总体应用需求：一是实现资源的直接访问，二是实现资源的间接访问。FTP 是为间接访问而创建的，它允许用户从远程主机获取资源，在本地使用，并在需要时将其复制回源主机。而 Telnet 则是为直接访问而设计的，它允许用户访问远程机器，并像在本地连接该机器一样使用它。

#### Telnet History / Telnet 历史

Telnet was initially developed in the late 1960s. This was well before the era of the small personal computers that so many of us use exclusively today. All computers of that period were large and usually shared by many users. To work on a computer, you had to access a physical terminal connected to that machine, which was usually specially tailored to the needs and requirements of the host. Two specific issues resulted from this situation:

> Telnet 最初开发于 20 世纪 60 年代末。那时远早于我们今天普遍独家使用小型个人计算机的时代，所有的计算机都是大型机，通常由众多用户共享。要在计算机上工作，你必须使用连接到该机器的物理终端，而这些终端通常专门针对主机的需求和规范进行了定制。这种情况带来了两个具体问题：

- If an organization had several different computers, each user needed a separate terminal to access each computer that he or she used. This was expensive and inefficient. I can recall reading a quote from a book that compared this situation to having a room containing a number of television sets, each of which could only display a single channel.

> 如果某个组织拥有多台不同的计算机，那么每位用户就需要为自己使用的每台计算机配备一台单独的终端。这既昂贵又低效。我记得在一本书里读到过一个比喻：这种情况就像一个房间里摆着好几台电视机，而每台电视机只能显示一个频道。

- Perhaps a more significant issue was the difficulty in allowing a user at one site to access and use a machine at another site. The only method at the time for accomplishing this was to install a dedicated data circuit from the site of the computer to the site of the user, to connect the user’s terminal to the remote machine. Again, each circuit would enable access to only one machine. Every combination of user and computer required a separate, expensive circuit to be installed and maintained.

> 也许更突出的问题是，很难让位于一个站点的用户访问和使用位于另一个站点的机器。当时实现这一点的唯一方法，是在计算机所在站点与用户所在站点之间铺设一条专用数据电路，以将用户的终端连接到远程机器。同样，每条电路只能用于访问一台机器。用户与计算机的每一种组合都需要安装并维护一条独立且昂贵的电路。

The solution to both of these issues was to create a more general way of allowing any terminal to access any computer. The underlying internetwork provided the mechanism for communicating information between computers. This became the physical network connecting sites and the TCP/IP protocol suite connecting networks. On top of this ran an application protocol that allowed a user to establish a session to any networked computer and use it. That application protocol is Telnet.

> 解决这两个问题的办法，是创建一种更通用的方法，允许任意终端访问任意计算机。底层互联网络提供了在计算机之间传递信息的机制，这演变成了连接各站点的物理网络以及连接各网络的 TCP/IP 协议族。在这之上运行着一个应用协议，允许用户与网络上的任意计算机建立会话并使用它——这个应用协议就是 Telnet。

Telnet was the first application protocol demonstrated on the fledgling ARPAnet, in 1969. The first RFC specifically defining Telnet was RFC 97, “First Cut at a Proposed Telnet Protocol,” published in February 1971. Development of Telnet continued throughout the 1970s, with quite a number of different RFCs devoted to revisions of the protocol and discussions of issues related to it. It took many years to refine Telnet and resolve all the difficulties that were associated with its development. The final version of the protocol, “Telnet Protocol Specification,” was published as RFC 854 in May 1983. Over the years, other RFCs have been published to clarify the use of the protocol and address various issues such as authentication. There are also a number of other RFCs that define Telnet options, as discussed in the “Telnet Options and Option Negotiation” section later in this chapter.

> 1969 年，Telnet 成为首个在初生的 ARPAnet 上演示的应用协议。第一份专门定义 Telnet 的 RFC 是 1971 年 2 月发布的 RFC 97《提议的 Telnet 协议初稿》（First Cut at a Proposed Telnet Protocol）。整个 20 世纪 70 年代，Telnet 的开发一直在持续，有相当多不同的 RFC 专门用于修订该协议以及讨论相关问题。完善 Telnet 并解决开发过程中遇到的所有难题花费了多年时间。该协议的最终版本《Telnet 协议规范》（Telnet Protocol Specification）于 1983 年 5 月作为 RFC 854 发布。多年来，还有其他 RFC 相继发布，以澄清该协议的使用并解决身份验证等各类问题。此外，还有一些 RFC 用于定义 Telnet 选项，这将在本章后面的“Telnet 选项与选项协商”一节中讨论。

#### Fundamental Telnet Concepts / Telnet 基本概念

At first glance, it may be surprising that Telnet took so long to develop, because in theory, it should be a very simple protocol to define. All it needs to do is send keystrokes and program output over the network like any other protocol. Its definition would be simple if every terminal and computer used the same communication method, but they do not. Telnet becomes complicated because it needs to allow a terminal from one manufacturer to be able to talk to a computer that may use a very different data representation.

> 乍看之下，Telnet 花费如此长的时间才开发完成或许令人惊讶，因为从理论上讲，它应该是一个非常容易定义的协议——它只需要像其他协议一样通过网络发送按键输入和程序输出即可。如果每台终端和每台计算机都使用相同的通信方式，它的定义确实会很简单，但事实并非如此。Telnet 之所以复杂，是因为它需要让某一家制造商生产的终端能够与可能采用截然不同数据表示法的计算机进行通信。

Telnet solves this problem by defining a method that ensures compatibility between terminal types and computers, while allowing special features to be used by computers and terminals that agree to support them. The protocol is built on a foundation of three main concepts.

> Telnet 通过定义一种方法来解决这一问题：既确保不同终端类型与计算机之间的兼容性，又允许在计算机和终端双方协商同意支持的情况下使用特殊功能。该协议建立在三个核心概念的基础之上。

Network Virtual Terminal (NVT) Telnet defines a standardized, fictional terminal called the Network Virtual Terminal (NVT) that is used for universal communication by all devices. A Telnet client takes input from a user and translates it from its native form to the NVT format to send to a Telnet server running on a remote computer. The server translates from NVT to whatever representation the computer being accessed requires. The process is reversed when data is sent from the remote computer back to the user. This system allows clients and servers to communicate even if they use entirely different hardware and internal data representations. Special Telnet commands are interspersed with the data to allow the client and server devices to perform various functions needed to manage the operation of the protocol.

> 网络虚拟终端（NVT）：Telnet 定义了一种标准化的虚拟终端，称为网络虚拟终端（NVT），供所有设备用于通用通信。Telnet 客户机接收用户输入，将其从本地格式转换为 NVT 格式，再发送给运行在远程计算机上的 Telnet 服务器。服务器随后将 NVT 格式转换为被访问计算机所需的任意表示形式。当数据从远程计算机发回给用户时，该过程反向执行。这套机制使客户机和服务器即便使用完全不同的硬件和内部数据表示法也能相互通信。数据流中还穿插了特殊的 Telnet 命令，以便客户机和服务器设备执行管理协议运行所需的各种功能。

Options and Option Negotiation Having Telnet clients and servers act as NVTs avoids incompatibilities between devices, but does so by stripping all terminal-specific functionality to provide a common base representation that is understood by everyone. Since there are many cases where more intelligent terminals and computers may wish to use more advanced communication features and services, Telnet defines a rich set of options and a mechanism by which a Telnet client and server can negotiate their use. If the client and server agree on the use of an option, it can be enabled; if not, they can always fall back on the NVT to ensure basic communication.

> 选项与选项协商：让 Telnet 客户机和服务器充当 NVT 可以避免设备间的不兼容，但这是通过剥离所有特定于终端的功能、仅保留所有人都能理解的公共基础表示法来实现的。由于在许多情况下，功能更强大的智能终端和计算机可能希望使用更高级的通信特性和服务，Telnet 定义了丰富的选项集合，以及客户机和服务器协商使用这些选项的机制。如果客户机与服务器就某个选项的使用达成一致，就可以启用该选项；如果未达成一致，双方随时可以退回到 NVT 以确保基本通信。

Symmetric Operation While Telnet is a client/server protocol, it is specifically designed to not make assumptions about the nature of the client and server software. Once a Telnet session is established, the computers can each send and receive data as equals. They can also each initiate the negotiation of options. This makes the protocol extremely flexible and has led to its use in a variety of places, as discussed in the next section.

> 对称操作：尽管 Telnet 是一种客户机/服务器协议，但它在设计上特意不对客户机和服务器软件的本质做任何假设。一旦 Telnet 会话建立，双方计算机就可以作为对等体各自发送和接收数据，也都可以主动发起选项协商。这使得该协议极具灵活性，并促使其在多种场景中得到应用，下一节将对此进行讨论。

#### Telnet Applications / Telnet 应用

Telnet is most often associated with remote login, which is its common traditional use. A user typically uses a Telnet client program to open a Telnet connection to a remote server, which then treats the Telnet client like a local terminal, allowing the user to log in and access the server’s resources as if he were using a directly attached terminal. Telnet is still used this way quite extensively by UNIX users, who often need to log in to remote hosts from their local machines (I use Telnet in this manner every day to access a machine hundreds of miles away). However, this use of Telnet is not nearly as common among the majority of Internet users who work on Windows or Apple computers, where network resources are accessed not through direct login, but by other means.

> Telnet 最常与远程登录联系在一起，这是它最常见的传统用途。用户通常使用 Telnet 客户机程序打开到远程服务器的 Telnet 连接，服务器随后将该 Telnet 客户机视为一台本地终端，允许用户登录并像使用直连终端一样访问服务器资源。UNIX 用户至今仍相当广泛地以这种方式使用 Telnet，他们经常需要从本地机器登录到远程主机（我每天都用这种方式通过 Telnet 访问几百英里外的一台机器）。然而，在大多数使用 Windows 或苹果计算机的互联网用户中，这种 Telnet 用法远没有那么普遍，因为他们通常不是通过直接登录、而是通过其他方式来访问网络资源的。

Although remote login is a big part of what Telnet is about, the protocol was not inherently designed for that specific function. When Telnet is used to access a remote device, the protocol itself is used only to set up the connection between the client and server machines, encode data to be transmitted according to the rules of the Telnet NVT, and facilitate the negotiation and use of options. The client and server devices decide whether Telnet is used for remote access or for some other purpose.

> 虽然远程登录是 Telnet 应用的重要组成部分，但该协议本身并非专门为这一特定功能而设计。当使用 Telnet 访问远程设备时，协议本身仅用于在客户机与服务器之间建立连接、按照 Telnet NVT 规则对要传输的数据进行编码，以及促进选项的协商与使用。至于 Telnet 是用于远程访问还是其他用途，则由客户机和服务器设备自行决定。

This flexibility, combined with Telnet’s age in the TCP/IP suite, has led to its being adopted for a variety of other protocols. Since Telnet doesn’t make assumptions about what a client is and what a server is, any program or application can use it. Many of the file and message transfer applications—such as FTP, Simple Mail Transfer Protocol (SMTP), Network News Transfer Protocol (NNTP), and Hypertext Transfer Protocol (HTTP)—communicate by sending text commands and messages, and use Telnet’s NVT specification to ensure the compatibility of communication between devices. They don’t actually establish Telnet sessions or use features like option negotiation; they just send data in a manner consistent with how Telnet works. Thus, even though modern Internet users may never intentionally invoke Telnet specifically, they use it indirectly every time they send or receive email or browse the Web. Administrators can even use Telnet client software to access devices such as FTP and HTTP servers, and send those devices commands manually.

> 这种灵活性加上 Telnet 在 TCP/IP 协议族中的悠久历史，使其被许多其他协议所采纳。由于 Telnet 不对客户机和服务器的性质做任何假设，任何程序或应用都可以使用它。许多文件与消息传输应用——例如 FTP、简单邮件传输协议（SMTP）、网络新闻传输协议（NNTP）和超文本传输协议（HTTP）——都通过发送文本命令与消息进行通信，并采用 Telnet 的 NVT 规范来确保设备间的通信兼容性。它们实际上并不建立 Telnet 会话，也不使用选项协商等特性；它们只是以与 Telnet 工作方式一致的形式发送数据。因此，尽管现代互联网用户可能从未刻意调用过 Telnet，但每次收发电子邮件或浏览网页时，他们都在间接使用它。管理员甚至可以直接用 Telnet 客户机软件连接到 FTP 和 HTTP 服务器等设备，并手动向它们发送命令。

> **[Key Concept / 核心概念]** Telnet is one of the oldest protocols in the TCP/IP suite, first developed in the 1960s to allow a user on one computer system to directly access and use another. It is most often used for remote login, with Telnet client software on a user’s machine establishing a session with a Telnet server on a remote host to let the user work with the host as if connected directly. To ensure compatibility between terminals and hosts that use different hardware and software, communication between Telnet client and server software is based on a simplified, fictional data representation, called the Network Virtual Terminal (NVT), which can be enhanced through the negotiation of options.
>
> Telnet 是 TCP/IP 协议族中最古老的协议之一，最初开发于 20 世纪 60 年代，旨在允许一台计算机系统的用户直接访问和使用另一台计算机。它最常用于远程登录：用户机器上的 Telnet 客户机软件与远程主机上的 Telnet 服务器建立会话，使用户能像直接连接该主机一样进行工作。为了确保使用不同硬件和软件的终端与主机之间的兼容性，Telnet 客户机与服务器软件之间的通信基于一种简化的虚拟数据表示法，称为网络虚拟终端（NVT），并可通过选项协商对其进行增强。

### Telnet Connections and Client/Server Operation / Telnet 连接与客户机/服务器运行机制

Telnet’s overall function is to define a means by which a user or process on one machine can access and use another machine as if it were locally connected. This makes Telnet inherently client/server in operation, like so many other application protocols in TCP/IP. Usually, the Telnet client is a piece of software that acts as an interface to the user, processing keystrokes and user commands and presenting output from the remote machine. The Telnet server is a program running on a remote computer that has been set up to allow remote sessions.

> Telnet 的总体功能是定义一种方式，使一台机器上的用户或进程能够像本地连接一样访问和使用另一台机器。这使得 Telnet 与 TCP/IP 中的众多应用协议一样，本质上采用客户机/服务器模式运行。通常，Telnet 客户机是一段充当用户界面的软件，负责处理按键输入与用户命令，并呈现来自远程机器的输出；而 Telnet 服务器是运行在已配置为允许远程会话的远程计算机上的程序。

#### TCP Sessions and Client/Server Communication / TCP 会话与客户机/服务器通信

Telnet is used for the interactive communication of data and commands between a client and server over a prolonged period of time, and is thus strongly based on the concept of a session. For this reason, Telnet runs over the connection-oriented Transmission Control Protocol (TCP). Telnet servers listen for connections on well-known TCP port number 23. When a client wants to access a particular server, it initiates a TCP connection to the appropriate server, which responds to set up a TCP connection using the standard TCP three-way handshake (described in Chapter 47).

> Telnet 用于客户机与服务器之间长时间的数据与命令交互通信，因此高度依赖“会话”的概念。出于这一原因，Telnet 运行在面向连接的传输控制协议（TCP）之上。Telnet 服务器在熟知 TCP 端口号 23 上监听连接。当客户机希望访问某台特定服务器时，它会向该服务器发起 TCP 连接，服务器响应并通过标准的 TCP 三次握手（见第 47 章）建立 TCP 连接。

The TCP connection is maintained for the duration of the Telnet session, which can remain alive for hours, days, or even weeks at a time. The quality of service features of TCP guarantee that data is received reliably and in order, and ensure that data is not sent at too high a rate for either client or server. A machine offering Telnet service can support multiple simultaneous sessions with different users, keeping each distinct by identifying it using the IP address and port number of the client.

> 在整个 Telnet 会话期间，该 TCP 连接会一直保持，有时甚至能持续数小时、数天乃至数周。TCP 的服务质量特性保证了数据可靠且按序到达，同时确保发送速率不会超出客户机或服务器的承受能力。提供 Telnet 服务的机器可以同时支持多个不同用户的会话，并通过使用客户机的 IP 地址和端口号来区分并标识每个会话。

Since TCP is a full-duplex protocol, both the client and server can send information at will over the Telnet session. By default, both devices begin by using the standard NVT method for encoding data and control commands (which we will explore fully a little later in this chapter). They can also negotiate the use of Telnet options to provide greater functionality for the session. While option negotiation can occur at any time, it is normal for there to be a burst of such option exchanges when a Telnet session is first established and only occasional option command exchanges thereafter.

> 由于 TCP 是全双工协议，客户机和服务器都可以在 Telnet 会话上随时发送信息。默认情况下，双方设备一开始都使用标准的 NVT 方法对数据和控制命令进行编码（我们将在本章稍后详细探讨）。双方还可以协商使用 Telnet 选项，以为会话提供更丰富的功能。尽管选项协商在任何时刻都可以发生，但通常在 Telnet 会话刚建立时会集中出现一波选项交换，此后则仅偶尔交换选项命令。

With the TCP connection in place and the Telnet session active, the client and server software begin their normal jobs of interfacing the user to the remote host. To the user, the Telnet session appears fundamentally the same as sitting down at a terminal directly connected to the remote host. In most cases, the server will begin the user’s session by sending a login prompt to ask for a user name and password. The Telnet client will accept this information from the user and send it to the server. Assuming the information is valid, the user will be logged in and can use the host in whatever manner her account authorizes.

> 当 TCP 连接就绪且 Telnet 会话激活后，客户机和服务器软件就开始执行其常规工作——将用户与远程主机对接。在用户看来，Telnet 会话在本质上与坐在直接连接到远程主机的终端前完全相同。在大多数情况下，服务器会通过发送登录提示符、要求输入用户名和密码来开启用户会话。Telnet 客户机从用户处接收这些信息并发送给服务器。假设信息有效，用户便成功登录，可以按照其账户所授权的方式使用该主机。

As mentioned in the Telnet overview, even though the protocol is commonly used for remote login, it does not need to be used in this manner. The administrator of the computer that is running the Telnet server determines how it is to be used on that machine. As just one example, a Telnet server can be interfaced directly to a process or program providing a service. I can recall years ago using an Internet server that provided weather information to the public using Telnet. After using the protocol to connect to that machine, users were presented not with a login prompt, but with a menu of weather display options. Today, the Web has replaced most of such facilities, as it is far better suited to this type of information retrieval.

> 如 Telnet 概述中所述，尽管该协议通常用于远程登录，但并不一定非要这样使用。运行 Telnet 服务器的计算机管理员决定了它在该机器上的用途。举个例子，Telnet 服务器可以直接与提供某项服务的进程或程序对接。我记得多年前曾使用过一台通过 Telnet 向公众提供天气信息的互联网服务器。用该协议连接到那台机器后，用户看到的不是登录提示符，而是一份天气显示选项菜单。如今，万维网已经取代了绝大多数此类设施，因为它更适合这种类型的信息检索。

> **[Key Concept / 核心概念]** Telnet is a client/server protocol that uses TCP to establish a session between a user terminal and a remote host. The Telnet client software takes input from the user and sends it to the server, which feeds it to the host machine’s operating system. The Telnet server takes output from the host and sends it to the client to display to the user. While Telnet is most often used to implement remote login capability, it is not specifically designed for logins. The protocol is general enough to allow it to be used for a variety of functions.
>
> Telnet 是一种使用 TCP 在用户终端与远程主机之间建立会话的客户机/服务器协议。Telnet 客户机软件接收用户输入并将其发送给服务器，服务器再将其传递给主机操作系统；Telnet 服务器获取主机输出并发送给客户机以显示给用户。尽管 Telnet 最常用于实现远程登录功能，但它并非专为登录而设计；该协议足够通用，可以用于多种功能。

#### Use of Telnet to Access Other Servers / 使用 Telnet 访问其他服务器

The Telnet NVT representation is used by a variety of other protocols such as SMTP and HTTP. This means that the same Telnet client that allows you to access a Telnet server can be used to directly access other application servers. All you need to do is specify the port number corresponding to the service. For example, the following command will allow you to directly interface to a web server:

> Telnet 的 NVT 表示法也被 SMTP 和 HTTP 等多种其他协议所采用。这意味着，用于访问 Telnet 服务器的同一个 Telnet 客户机，也可以用于直接访问其他应用服务器。你只需指定对应服务的端口号即可。例如，以下命令允许你直接与一台 Web 服务器交互：

```
telnet www.someserversomewhere.org 80
```

You will not receive a login prompt, but instead the server will wait for you to send an HTTP Request message, as if you were a web browser. If you enter a valid request, the server will send you an HTTP Response message. Used in this way, Telnet can be very valuable as a diagnostic tool.

> 此时你不会收到登录提示符，而是服务器会等待你发送 HTTP 请求消息，就像你是 Web 浏览器一样。如果你输入了一个有效的请求，服务器就会向你返回一条 HTTP 响应消息。按这种方式使用时，Telnet 可以成为非常有价值的诊断工具。

> **[Key Concept / 核心概念]** The Telnet Network Virtual Terminal (NVT) data representation has been adopted by a host of other TCP/IP protocols as the basis for their messaging systems. Telnet client software can thus be used not only to connect to Telnet servers, but also to connect to servers of protocols such as SMTP and HTTP, which is useful for diagnostic purposes.
>
> Telnet 网络虚拟终端（NVT）数据表示法已被众多其他 TCP/IP 协议采纳为其消息系统的基础。因此，Telnet 客户机软件不仅可以用于连接 Telnet 服务器，还可以用于连接 SMTP 和 HTTP 等协议的服务器，这在故障诊断中非常有用。

### Telnet Communications Model and the Network Virtual Terminal (NVT) / Telnet 通信模型与网络虚拟终端（NVT）

At its heart, Telnet is a rather simple protocol. Once a TCP connection is made and the Telnet session begins, the only real task for the client and server software is to capture input and output, and redirect it over the network. So, when the user presses a key on his local terminal, the Telnet client software captures it and sends it over the network to the remote machine. There, the Telnet server software sends the keypress to the operating system, which treats it as if it had been typed locally. When the operating system produces output, the process is reversed: Telnet server software captures the output and sends it over the network to the user’s client program, which displays it on the printer or monitor.

> 从本质上讲，Telnet 是一个相当简单的协议。一旦建立 TCP 连接并开启 Telnet 会话，客户机和服务器软件唯一真正的任务就是捕获输入与输出，并通过网络进行重定向。因此，当用户在本地终端上按下一个键时，Telnet 客户机软件会捕获该按键并通过网络发送给远程机器。在远程端，Telnet 服务器软件将该按键传递给操作系统，操作系统则像对待本地敲击的按键一样处理它。当操作系统产生输出时，过程恰恰相反：Telnet 服务器软件捕获输出并通过网络发送给用户的客户机程序，由后者在打印机或显示器上将其呈现出来。

To invoke two well-known clichés, I could say that this looks good on paper, but that the devil is in the details. This simplified implementation would work only if every computer and terminal used the exact same hardware, software, and data representation. Of course, this is far from the case today, and was even worse when Telnet was being developed. Computers back in the “good old days” were highly proprietary and not designed to interoperate. They differed in numerous ways—from the type of keyboard a terminal used and the keystrokes it could send, to the number of characters per line and lines per screen on a terminal, to the character set used to encode data and control functions. In short, Computer A was designed to accept input in a particular form from its own terminals, and not those of Computer B.

> 借用两句众所周知的俗话，我可以说这“纸上谈兵看起来很美”，但“魔鬼藏在细节里”。这种简化的实现只有在每台计算机和每台终端都使用完全相同的硬件、软件和数据表示法时才能奏效。当然，今天的情况远非如此，而在 Telnet 开发之初更是糟糕得多。在所谓“美好旧时光”里的计算机高度专有，根本没有考虑过互操作性。它们在无数方面存在差异——从终端使用的键盘类型及其能够发送的按键编码，到终端每行字符数和每屏行数，再到用于编码数据和控制功能的字符集。简而言之，计算机 A 被设计为只接受来自其自家终端的特定格式输入，而不接受来自计算机 B 终端的输入。

This is actually a fairly common issue in the world of networking, and one to which I can draw a real-world analogy to help explain the problem and how it may be solved. Suppose that an important international conference was attended by 30 ambassadors from different nations, each of which had one assistant. Every ambassador and assistant pair spoke only their own language and thus could only speak to each other—just like a computer and terminal designed to interface only to each other. To allow the assistant from one country to speak to the ambassador from the others, one solution would be to train the assistants to speak the languages of all the other attending nations. Back in the computing world, this would be like defining the Telnet Protocol so that every Telnet client software implementation understood how to speak to every computer in existence. This would work, but it would be quite impractical and difficult to do.

> 这实际上是网络世界中相当常见的问题，我可以打一个现实生活中的比方来解释这个问题及其解决办法。假设一场重要的国际会议有来自不同国家的 30 位大使参加，每位大使带一名助手。每对大使和助手只会说本国语言，因此彼此只能内部交流——就像被设计成只能互相配合的计算机与终端一样。为了让一个国家的助手能与其他国家的大使交谈，一种办法是培训所有助手掌握所有与会国家的语言。回到计算机世界，这相当于把 Telnet 协议定义为要求每一种 Telnet 客户机软件实现都懂得如何与现存的每一台计算机对话。这虽然行得通，但相当不切实际且难以做到。

An alternative approach is to define a single common language and have all the ambassadors and assistants learn it. While this would require some work, it would be a lot less than requiring people to learn dozens of languages. Each ambassador and assistant would speak both a native language and this chosen common language. Each could communicate with all of the others using this common language, without needing to know all of the languages that might be used by anyone at the conference. Even more important, if an ambassador and assistant showed up at the conference speaking a new, 31st language, all the other delegates wouldn’t need to learn it.

> 另一种办法是定义一种单一的公共语言，让所有大使和助手都学习它。虽然这也需要一些工作，但工作量远小于要求人们去学几十种语言。每位大使和助手都掌握自己的母语和这种选定的公共语言，每个人都可以用这种公共语言与其他所有人交流，而无需了解会上其他人可能使用的所有语言。更重要的是，如果后来又有一位大使和助手带着第 31 种新语言来到会场，其他所有代表都无需再去学习这种新语言。

Telnet uses a very similar approach for dealing with its problem of hardware and software compatibility. Rather than having terminals and hosts communicate using their various native languages, all Telnet clients and servers agree to send data and commands that adhere to a fictional, virtual terminal type call the NVT.

> Telnet 在处理软硬件兼容性问题时采用了非常相似的方法。并非让终端和主机使用各自不同的“母语”进行通信，而是所有 Telnet 客户机和服务器约定发送符合一种名为 NVT 的虚拟终端类型规范的数据与命令。

#### The NVT / NVT

The NVT defines a set of rules for how information is formatted and sent, such as character set, line termination, and how information about the Telnet session itself is sent.

> NVT 定义了一套有关信息如何格式化和发送的规则，包括字符集、行终止符，以及如何发送与 Telnet 会话本身有关的信息。

Each Telnet client running on a terminal understands both its native language and the NVT language. When users enter information on their local terminal, it is converted to NVT form for transmission over the network. When the Telnet server receives this information, it translates it from NVT form to the format that the remote host expects to receive it. The identical process is performed for transmissions from the server to the client, in reverse. This is illustrated in Figure 87-1.

> 运行在终端上的每个 Telnet 客户机同时理解其本地语言和 NVT 语言。当用户在本地终端上输入信息时，它会被转换为 NVT 格式以便在网络上传输。当 Telnet 服务器收到这些信息时，它将其从 NVT 格式翻译为远程主机期望接收的格式。从服务器发往客户机的传输则执行完全相同的反向过程。图 87-1 对此进行了说明。

![Figure 87-1: Telnet communication and the Network Virtual Terminal (NVT) / 图 87-1：Telnet 通信与网络虚拟终端（NVT）](images/fig_87_1.png)

*Figure 87-1: Telnet communication and the Network Virtual Terminal (NVT) Telnet uses the Network Virtual Terminal (NVT) representation to allow a user terminal and remote host that use different internal formats to communicate. / 图 87-1：Telnet 通信与网络虚拟终端（NVT） Telnet 使用网络虚拟终端（NVT）表示法，使采用不同内部格式的用户终端与远程主机能够进行通信。*

> **[Key Concept / 核心概念]** The Telnet Network Virtual Terminal (NVT) is a uniform data representation that ensures the compatibility of communication between terminals and hosts that may use very different hardware, software, and data formats. The Telnet client translates user input from the terminal’s native form to NVT form for transport to the Telnet server, where it is converted to the host’s internal format. The process is reversed for output from the host to the user.
>
> Telnet 网络虚拟终端（NVT）是一种统一的数据表示法，用于确保可能采用截然不同硬件、软件和数据格式的终端与主机之间的通信兼容性。Telnet 客户机将用户输入从终端的本地格式转换为 NVT 格式并传输给 Telnet 服务器，由服务器再转换为远程主机的内部格式；主机发往用户的输出则执行反向过程。

The NVT is defined to consist of a logical keyboard for input and a logical printer for output (the age of the protocol is reflected in these terms; decades ago there were no monitors, all output was on paper). NVT uses the 7-bit United States ASCII (US-ASCII) character set. Each character is encoded using one 8-bit byte. However, a client and server can use Telnet options to negotiate other data representations, including the transmission of either extended ASCII or even full 8-bit binary data.

> NVT 被定义为由一个用于输入的逻辑键盘和一个用于输出的逻辑打印机组成（这些术语反映了该协议的年代；几十年前还没有显示器，所有输出都打印在纸上）。NVT 使用 7 位美国 ASCII（US-ASCII）字符集，每个字符使用一个 8 位字节进行编码。不过，客户机和服务器可以通过 Telnet 选项协商采用其他数据表示法，包括传输扩展 ASCII 甚至完整的 8 位二进制数据。

#### NVT ASCII Control Codes / NVT ASCII 控制码

Regular ASCII consists of 95 regular, printable characters (codes 32 through 126) and 33 control codes (0 through 31 and 127). The Telnet standard specifies that the output device must be able to handle all the printable characters, and it mandates how several of the other common ASCII control codes should be interpreted. Of these codes, three (0, 10, and 13) are required to be accepted by all Telnet software; five others are optional, but if supported, must be interpreted in a manner consistent with the Telnet specification. Table 87-1 describes the standard Telnet NVT ASCII control codes.

> 常规 ASCII 由 95 个普通可打印字符（编码 32 至 126）和 33 个控制码（0 至 31 以及 127）组成。Telnet 标准规定，输出设备必须能够处理所有可打印字符，并强制规定了若干常见 ASCII 控制码应如何解释。在这些控制码中，有三个（0、10 和 13）是所有 Telnet 软件都必须接受的；另外五个是可选的，但只要支持，就必须按照与 Telnet 规范一致的方式进行解释。表 87-1 描述了标准的 Telnet NVT ASCII 控制码。

![Table 87-1: Interpretation of Standard Telnet NVT ASCII Control Codes / 表 87-1：标准 Telnet NVT ASCII 控制码的解释](images/table_87_1.png)

The Telnet NVT scheme defines the combination of the carriage return (CR) and line feed (LF) characters to represent the end of a line of ASCII text. The literal meaning of these two characters is return to the left margin (the CR) and go to the next line (the LF). However, NVT treats the CRLF sequence as more than just two independent characters; they are taken collectively to define a logical end-of-line character. This is necessary because not all terminal types define an end of line using both CR and LF. Translation of end-of-line characters between the native and NVT formats is one of the functions that Telnet client and server software must perform to ensure compatibility between terminals and hosts.

> Telnet NVT 方案将回车（CR）和换行（LF）字符的组合定义为一行 ASCII 文本的结束标志。这两个字符的字面含义分别是回到左边界（CR）和移到下一行（LF）。不过，NVT 并不仅仅将 CRLF 序列视为两个独立的字符，而是将其整体作为一个逻辑行结束符来对待。这很有必要，因为并非所有终端类型都同时使用 CR 和 LF 来定义行尾。在本地格式与 NVT 格式之间转换行结束符，是 Telnet 客户机和服务器软件为确保终端与主机兼容性而必须执行的功能之一。

> **[Key Concept / 核心概念]** The Telnet NVT format is based on 7-bit US-ASCII, with each byte carrying one character. The standard specifies that devices must handle all standard printable ASCII characters, as well as three mandatory control characters. Two of these are the carriage return (CR) and line feed (LF) characters; when combined, these define the logical end of a line of text. The Telnet standard also describes the interpretation of five other optional ASCII control characters.
>
> Telnet NVT 格式基于 7 位 US-ASCII，每个字节携带一个字符。该标准规定设备必须能够处理所有标准可打印 ASCII 字符以及三个强制控制字符。其中两个是回车（CR）和换行（LF）字符；它们组合在一起定义了一行文本的逻辑结尾。Telnet 标准还描述了另外五个可选 ASCII 控制字符的解释。

#### Half-Duplex and Full-Duplex Modes / 半双工与全双工模式

Another artifact of the age of Telnet is that for maximum compatibility, the NVT specification is designed under the assumption of half-duplex operation: only one device can transmit at a time. A device that is sending data is supposed to end its transmission with the special Telnet Go Ahead command, telling the other device that it may now transmit (the next section describes Telnet protocol commands). This is similar to how people using walkie-talkies end each transmission with “Over,” to tell their partners that they may now respond.

> Telnet 年代久远的另一处印记是：为了获得最大兼容性，NVT 规范是在假定半双工操作的前提下设计的——同一时间只能有一台设备进行传输。正在发送数据的设备应当在传输结束时发送特殊的 Telnet Go Ahead（请继续）命令，告知对方现在可以开始传输（下一节将介绍 Telnet 协议命令）。这类似于人们使用对讲机时在每次发言结尾说“完毕”（Over），以提示对方现在可以回应。

Of course, modern networks operate in a full-duplex mode, and using half-duplex communication would be needlessly inefficient. In most cases, the Telnet client and server agree to use an option (Suppress Go Ahead) that eliminates the need to send this command. However, having this as the default is a good example of how NVT acts as a least common denominator in Telnet, in case the simpler operating mode is needed by either device.

> 当然，现代网络运行在全双工模式下，采用半双工通信会带来不必要的低效。在大多数情况下，Telnet 客户机和服务器会协商使用一个选项（Suppress Go Ahead，抑制继续命令），从而无需再发送该命令。然而，将其设为默认行为很好地体现了 NVT 在 Telnet 中作为“最小公分母”的作用，以防某一方设备需要这种更简单的工作模式。

### Telnet Protocol Commands / Telnet 协议命令

Most of the input that users enter at a terminal takes the form of data and commands that are sent to the application program they are using. However, computer systems also provide a means by which users can instruct the terminal to send certain commands that control how the terminal itself operates, and how it interacts with the computer to which it is connected. The best example of this is the command to interrupt a process, which is usually sent by pressing a special key or key combination on the user terminal.

> 用户在终端上输入的大部分内容，都是发送给所使用应用程序的数据和命令。不过，计算机系统还提供了一种方式，允许用户指示终端发送某些控制命令，以控制终端自身的运行方式以及它与所连接计算机之间的交互。最好的例子是中断进程的命令，通常通过在用户终端上按下某个特殊键或组合键来发送。

Telnet needs to have a way to allow such commands to be entered by the user. However, here we run into the same problem that arises in the communication of data between terminals and computers: a lack of uniformity in representation. While all terminals and computers support the ability to interrupt a running program, for example, they may each use a different keystroke to invoke it. For example, on most UNIX systems, the key combination CTRL-C interrupts a program, but typing this on a Windows system will not (it usually represents the copy data function!).

> Telnet 需要有一种方法允许用户输入此类命令。然而，这里遇到了与终端和计算机间数据通信相同的问题：表示法缺乏统一。例如，虽然所有终端和计算机都支持中断正在运行的程序，但各自可能使用不同的按键来触发它。在大多数 UNIX 系统上，组合键 CTRL-C 会中断程序，但在 Windows 系统中按下它却不会（在 Windows 中它通常表示复制数据功能！）。

Since the problem is the same as the one we ran into in representing data flow, it’s not too surprising that the solution is the same: the use of a universal representation for a set of standard commands to be passed between the terminal and host computer. All keystrokes that represent these commands are translated to the standard Telnet codes for transmission, and then translated to the specific needs of the host computer. So, if a user presses CTRL-C on a UNIX terminal where this is defined as the interrupt function, instead of sending that exact keystroke, the Telnet client sends the special Telnet Interrupt Process command, which is translated by the Telnet server to the command code appropriate for the connected host.

> 既然这个问题与我们在表示数据流时遇到的问题相同，那么解决办法也如出一辙也就不足为奇了：为在终端与主机之间传递的一组标准命令使用统一的表示法。所有代表这些命令的按键都会先被转换为标准 Telnet 编码进行传输，然后再被翻译成适合目标主机的特定形式。因此，如果用户在将 CTRL-C 定义为中断功能的 UNIX 终端上按下 CTRL-C，Telnet 客户机不会直接发送该原始按键，而是发送特殊的 Telnet“中断进程”（Interrupt Process）命令，再由 Telnet 服务器将其转换为适合所连接主机的命令码。

The Telnet standard includes a number of these special codes to allow a user to control the operation of the remote computer. It also defines a set of commands that are specific to the Telnet Protocol itself; these let the Telnet client and Telnet server software communicate. Collectively, these are called Telnet protocol commands.

> Telnet 标准包含多个这样的特殊编码，使用户能够控制远程计算机的操作。此外，它还定义了一组专用于 Telnet 协议本身的命令，供 Telnet 客户机与 Telnet 服务器软件之间进行通信。这些命令统称为 Telnet 协议命令。

All Telnet commands are sent in the same communication stream as regular data. They are represented using special byte values in the range from 240 to 254. To differentiate between data bytes of these values and Telnet commands, every command is preceded by a special escape character, given the name Interpret As Command (IAC). IAC has a value of 255; when the recipient sees this character, it knows the next byte is a command, not data. So, since the Telnet Interrupt Process command has the value 244, to send this command, the Telnet client would transmit the byte 255 and then 244. If the actual data byte value 255 needs to be sent, it is transmitted as two 255 bytes. Some Telnet commands also include additional bytes of data, which are sent after the command code itself. A good example is the use of parameters in Telnet option negotiation, as you will see in the “Telnet Options and Option Negotiation” section later in this chapter.

> 所有 Telnet 命令都与普通数据在同一个通信流中发送，并使用取值范围在 240 至 254 之间的特殊字节值表示。为了区分取值落在该范围内的数据字节与 Telnet 命令，每个命令前面都必须加上一个特殊的转义字符，名为“解释为命令”（Interpret As Command，IAC）。IAC 的值为 255；接收方看到这个字符时，就知道下一个字节是命令而非数据。因此，由于 Telnet 的中断进程（Interrupt Process）命令的值为 244，要发送该命令，Telnet 客户机就会先发送字节 255，再发送字节 244。如果需要发送实际值为 255 的数据字节，则会连续发送两个 255 字节。某些 Telnet 命令还附带额外的数据字节，紧跟在命令码之后发送。一个典型例子就是 Telnet 选项协商中使用的参数，你将在本章后面的“Telnet 选项与选项协商”一节中看到。

> **[Key Concept / 核心概念]** The Telnet Protocol defines a set of protocol commands that are used for two purposes: first, to represent standard control functions that need to be sent between a terminal and host, such as the command to interrupt a process, and second, to enable protocol communication between the Telnet client and server software. Protocol commands are sent in the normal data communication stream over the Telnet session’s TCP connection. Each is represented by a byte value from 240 to 254, and is preceded by the Interpret As Command (IAC) command, byte value 255, which tells the recipient that the next byte in the stream is a command.
>
> Telnet 协议定义了一组协议命令，它们有两个用途：第一，表示需要在终端与主机之间发送的标准控制功能（例如中断进程的命令）；第二，支持 Telnet 客户机与服务器软件之间的协议通信。协议命令通过 Telnet 会话的 TCP 连接在普通数据通信流中发送。每个命令用一个 240 到 254 之间的字节值表示，并且前面带有“解释为命令”（IAC）命令（字节值 255），以告知接收方流中的下一个字节是一条命令。

You may be wondering at this point why the IAC character is needed at all. After all, Telnet uses US-ASCII, which is 7-bit data in the byte range of 0 to 127, and the Telnet commands have values higher than 127. One general rationale for using the IAC escape character is to be explicit that a command is being sent. A more specific reason is to accommodate the optional sending of 8-bit binary data over Telnet, which the client and server can negotiate. If this mode were enabled and commands were not preceded by the IAC character, this would require all data bytes with values from 240 to 255 to be marked somehow so they would be interpreted as data and not commands. It is more efficient to include an extra byte for commands than data, since commands are sent less frequently. By escaping commands, only data byte value 255 requires two bytes to be sent.

> 看到这里你可能会疑惑，到底为什么需要 IAC 字符？毕竟，Telnet 使用的是 US-ASCII，属于 0 到 127 字节范围内的 7 位数据，而 Telnet 命令的值都大于 127。使用 IAC 转义字符的一个总体理由是明确无误地表明正在发送的是一条命令；更具体的原因则是为了兼容通过 Telnet 可选地发送 8 位二进制数据（客户机与服务器可协商启用该模式）。如果启用了该模式而命令前没有 IAC 字符，那就必须以某种方式标记所有取值在 240 到 255 之间的数据字节，以便将其解释为数据而非命令。由于命令的发送频率远低于数据，为命令增加一个额外字节比为数据增加更高效。通过对命令进行转义，就只有数据字节值 255 需要用两个字节来发送。

Table 87-2 lists the Telnet protocol commands in numerical byte value order, showing for each its command code and name, and describing its meaning and use.

> 表 87-2 按字节数值顺序列出了 Telnet 协议命令，展示了每条命令的命令码与名称，并描述了其含义和用途。

![Table 87-2: Telnet Protocol Commands / 表 87-2：Telnet 协议命令](images/table_87_2.png)

Perhaps ironically, the Telnet commands are not used as much today as they were when Telnet was in its early days, because many of the compatibility issues that we discussed earlier no longer exist. ASCII has become the standard character set of the computing world, so many of the functions such as aborting output or interrupting a process no longer require the use of Telnet commands. They are still widely used, however, for internal Telnet operations such as option negotiation.

> 也许颇具讽刺意味的是，如今 Telnet 命令的使用频率已不如 Telnet 早期那么高，因为我们前面讨论过的许多兼容性问题已不复存在。ASCII 已成为计算世界的标准字符集，因此中止输出或中断进程等许多功能不再需要使用 Telnet 命令。不过，它们仍被广泛用于诸如选项协商之类的 Telnet 内部操作。

### Telnet Interrupt Handling / Telnet 中断处理

All the bytes of data sent from a Telnet client to a server are received in the order that they were sent, and vice versa. This is the way that we expect an application to operate. In fact, ensuring that data is not received out of order is one of the jobs that we assume of the reliable transport protocol TCP, over which Telnet runs. However, this can cause a problem for Telnet because of the way Telnet sends both data and commands over the same connection.

> 从 Telnet 客户端发送到服务器的所有数据字节都会按照发送顺序被接收，反之亦然。这正是我们期望应用程序运行的方式。事实上，确保数据不会乱序接收是我们寄望于可靠传输协议 TCP 的职责之一，而 Telnet 正是运行在 TCP 之上的。然而，由于 Telnet 通过同一条连接同时发送数据和命令，这可能会给 Telnet 带来问题。

The most important case where this issue arises is when a user needs to interrupt a process. Suppose that you are using Telnet to run an interactive program that takes user input, processes it, and then produces output. You are merrily typing away when you notice that you haven’t seen any output from the program for a while. It has apparently hung up due to a programming error or other glitch.

> 出现此问题最典型的情况是用户需要中断某个进程。假设你正在使用 Telnet 运行一个交互式程序，该程序接收用户输入、进行处理，然后产生输出。你正愉快地敲着键盘，突然发现有一段时间没看到程序的任何输出了。它显然因为编程错误或其他故障而挂起了。

If you were using the program on a directly connected terminal, you would simply use the key or keystroke command appropriate to that terminal to interrupt or abort the process and restart it. Instead, you are using Telnet, so you enter the appropriate keystroke, which gets converted to the special Telnet Interrupt Process command code (byte value 244, preceded by the Telnet Interpret As Command code, 255).

> 如果你是在直接连接的终端上使用该程序，只需按下该终端对应的按键或组合键命令来中断或中止进程并重新启动它即可。但现在你使用的是 Telnet，因此你输入的相应按键会被转换为特殊的 Telnet 中断进程（Interrupt Process）命令代码（字节值 244，前面带有 Telnet “解释为命令”代码 255）。

Since Telnet uses only a single stream for commands and data, that code is placed into the TCP data stream to be sent over to the Telnet server. Since you were entering data for a while, that Telnet Interrupt Process code will be sitting behind a bunch of regular data bytes. Now the remote process has stopped reading this data, which means the TCP receive buffer on the server will start to fill up. The Interrupt Process command will thus remain stuck in the buffer, waiting to be read. In fact, if the number of data bytes in front of the command is high enough, the TCP buffer on the server may fill entirely, causing the server to close the client’s TCP send window. This means the Interrupt Process command will wait in the client’s outgoing TCP queue and never be sent to the remote host!

> 由于 Telnet 只使用单一数据流来传输命令和数据，该代码会被放入 TCP 数据流中发送给 Telnet 服务器。因为你之前已经输入了一段时间的数据，这个 Telnet Interrupt Process 代码会排在一堆常规数据字节的后面。此时远程进程已经停止读取这些数据，这意味着服务器上的 TCP 接收缓冲区将开始填满。因此，Interrupt Process 命令会被卡在缓冲区中等待读取。事实上，如果该命令前面的数据字节数量足够多，服务器上的 TCP 缓冲区可能会完全填满，导致服务器关闭客户端的 TCP 发送窗口。这意味着 Interrupt Process 命令会一直停留在客户端的 TCP 发送队列中，永远无法发送到远程主机！

What we need here is some way to be able to flag the Interrupt Process command, so that it can be sent to the remote host regardless of the number of data bytes outstanding in front of it. If you’ve already perused the chapters devoted to TCP, you may be thinking that you have already read about a feature of that protocol that seems ideally suited for this exact problem, and you would be correct! The TCP urgent function (described in Chapter 48) allows an important piece of data to be marked so that it is given priority over regular data, a process sometimes called out-of-band signaling (because the signal is outside the normal data stream). Telnet uses this feature of TCP to define what it calls the synch function.

> 这里我们需要某种方法来标记 Interrupt Process 命令，使其无论前面堆积了多少未处理的数据字节，都能被发送给远程主机。如果你已经仔细阅读过专门介绍 TCP 的章节，你可能会想到你已经读到过该协议中一个似乎非常适合解决这个问题的特性，你的想法完全正确！TCP 紧急功能（在第 48 章中介绍）允许将一段重要数据标记出来，使其优先于常规数据得到处理，这一过程有时被称为带外信令（out-of-band signaling，因为该信号位于正常数据流之外）。Telnet 利用 TCP 的这一特性定义了所谓的同步（synch）功能。

When needed, the synch function is invoked by the client sending the special Telnet Data Mark (DM) protocol command, while instructing its TCP layer to mark that data as urgent. The URG bit in the TCP segment carrying this command causes it to bypass TCP’s normal flow control mechanism so it is sent over to the remote host. The Telnet server software, seeing the synch in the data stream, searches through all of the data in its buffer looking only for Telnet control commands such as Interrupt Process, Abort Output, and Are You There. These commands are then executed immediately. The server continues to search for important commands up to the point where the Data Mark command is seen. All intervening data is discarded; it will need to be retransmitted. After the Data Mark is processed, the server returns to normal operation.

> 需要时，客户端通过发送特殊的 Telnet 数据标记（Data Mark，DM）协议命令来调用 synch 功能，同时指示其 TCP 层将该数据标记为紧急数据。携带此命令的 TCP 报文段中的 URG 比特会使其绕过 TCP 的正常流量控制机制，直接发送到远程主机。Telnet 服务器软件在数据流中看到 synch 后，会搜索其缓冲区中的所有数据，仅查找诸如 Interrupt Process、Abort Output 和 Are You There 之类的 Telnet 控制命令。这些命令随后会被立即执行。服务器会持续搜索重要命令，直到遇到 Data Mark 命令为止。其间的所有数据都会被丢弃；这些数据将需要重新传输。在处理完 Data Mark 后，服务器恢复正常运行。

It is also possible for the server to use the synch function in communication with the user on the client device. For example, if the user sends the Abort Output command to the server, she is telling the server to discard all remaining output from the current process. The server will stop sending that output, and can also use the synch function to clear all outstanding data that is waiting in buffers to be sent to the client machine (since it causes data to be discarded).

> 服务器在与客户端设备上的用户通信时也可以使用 synch 功能。例如，如果用户向服务器发送 Abort Output 命令，就是告诉服务器丢弃当前进程的所有剩余输出。服务器将停止发送该输出，并且还可以使用 synch 功能清除缓冲区中等待发送给客户端的所有未发数据（因为它会导致数据被丢弃）。

> **[Key Concept / 核心概念]** Telnet protocol commands are sent in the same stream with user data, which means a problem with the remote host that stops the flow of data might cause user commands to become backed up and never received by the host. Since this may include commands issued by the user to try to fix the problem on the host, this can be a serious problem. To alleviate this situation, Telnet includes the synch function, which uses TCP’s urgent data transmission feature to force the receipt of essential commands, even when regular data is not being processed.
>
> Telnet 协议命令与用户数据在同一个数据流中发送，这意味着如果远程主机出现故障导致数据流停止，用户命令可能会积压并永远无法被主机接收。由于其中可能包含用户为尝试修复主机问题而发出的命令，这可能是一个严重的问题。为缓解这种情况，Telnet 包含了 synch 功能，它利用 TCP 的紧急数据传输特性来强制接收关键命令，即使常规数据没有被处理也不受影响。

## Telnet Options and Option Negotiation / Telnet 选项与选项协商

The basic Telnet NVT specification solves the problem of compatibility between different terminal and computer types by defining a common representation for data and commands that every Telnet client and server uses. The price for this universal representation, however, is very high: All of the advanced or special capabilities of terminals and hosts are stripped off. The result is a language that everyone can speak but that is not capable of much more than basic conversation.

> 基本的 Telnet NVT 规范通过为每个 Telnet 客户端和服务器定义统一的数据和命令表示方式，解决了不同终端和计算机类型之间的兼容性问题。然而，这种通用表示方式的代价非常高昂：终端和主机的所有高级或特殊功能都被剥离掉了。其结果是一种所有人都能懂，但除了基本对话之外几乎无能为力的语言。

The creators of Telnet recognized that, while it was important to define NVT as a common base to ensure cross-device compatibility, it was also essential that some means be provided by which clients and servers could agree to use more advanced means of communication. They defined a set of Telnet options and a mechanism by which a Telnet client and server can negotiate which options they want to use.

> Telnet 的设计者认识到，虽然定义 NVT 作为公共基础以确保跨设备兼容性非常重要，但同样必须提供一种方式，使客户端和服务器能够协商使用更高级的通信手段。他们定义了一组 Telnet 选项，以及一套供 Telnet 客户端和服务器协商要使用哪些选项的机制。

Most Telnet options are used for improving the efficiency of how data is transferred between devices. For example, by default, the NVT assumes half-duplex operation with each device, requiring it to use the Go Ahead command after each transmission. However, virtually all hardware now supports full-duplex communication, so devices will usually agree to use the Suppress Go Ahead option to eliminate the need to send this character. Similarly, it is possible for devices to negotiate the sending of 8-bit binary data instead of the standard 7-bit ASCII of the Telnet NVT.

> 大多数 Telnet 选项都用于提高设备之间数据传输的效率。例如，在默认情况下，NVT 假定每台设备都采用半双工操作，要求在每次传输后使用 Go Ahead 命令。然而，如今几乎所有硬件都支持全双工通信，因此设备通常会协商使用“抑制继续前进”（Suppress Go Ahead）选项，以消除发送该字符的需要。同样，设备也可以协商发送 8 位二进制数据，而不是 Telnet NVT 标准的 7 位 ASCII 数据。

The process of Telnet option negotiation is described in the main Telnet standard document, RFC 854, as well as a companion document, RFC 855, “Telnet Option Specifications.” The options themselves are described in a separate set of Internet standards. Several of these were published at the same time as RFCs 854 and 855; others were defined earlier as part of previous versions of Telnet; and still others have been added over the years. There are now several dozen different Telnet options in existence. A master list is maintained by Internet Assigned Numbers Authority (IANA), just as it maintains other TCP/IP parameters. An up-to-date listing of all Telnet options can be found on the IANA website at http://www.iana.org/assignments/telnet-options.

> Telnet 选项协商的过程在 Telnet 主标准文档 RFC 854 及其配套文档 RFC 855《Telnet 选项规范》中进行了描述。选项本身则在另一组独立的互联网标准中定义。其中一些与 RFC 854 和 RFC 855 同时发布；另一些更早作为早期 Telnet 版本的一部分而定义；还有更多是在多年来陆续添加的。目前已有数十种不同的 Telnet 选项。互联网数字分配机构（IANA）维护着一份主列表，正如它维护其他 TCP/IP 参数一样。所有 Telnet 选项的最新列表可在 IANA 网站 http://www.iana.org/assignments/telnet-options 上找到。

### Common Telnet Options / 常见 Telnet 选项

Each Telnet option is identified using a decimal byte code with a possible value of 0 to 254. The value 255 is reserved to extend the option list should more than 255 options ever be needed. Each option also has a text code string associated with it, which is often used as a symbol in place of the code number in both protocol discussions and diagnostic output. Table 87-3 lists some of the more interesting Telnet options and provides a brief description of each.

> 每个 Telnet 选项都用一个十进制字节代码来标识，取值范围为 0 到 254。值 255 被保留，以便将来需要超过 255 个选项时用于扩展选项列表。每个选项还关联有一个文本代码字符串，在协议讨论和诊断输出中常被用作代码编号的替代符号。表 87-3 列出了其中一些较受关注的 Telnet 选项，并对每个选项进行了简要说明。

![Table 87-3: Common Telnet Options / 表 87-3：常见 Telnet 选项](images/table_87_3.png)

![Table 87-3: Common Telnet Options (continued) / 表 87-3：常见 Telnet 选项（续）](images/table_87_3_cont.png)

> **[Key Concept / 核心概念]** The Telnet NVT specification ensures that all devices using Telnet can talk to each other, but accomplishes this communication at the lowest level. To allow the use of more sophisticated formats and services, Telnet defines a number of options. If a client and server both implement a particular option, they can enable its use through a process of negotiation.
>
> Telnet NVT 规范确保所有使用 Telnet 的设备都能够彼此通信，但它只在最低层面上实现这种通信。为了支持使用更复杂的格式和服务，Telnet 定义了大量选项。如果客户端和服务器都实现了某个特定选项，它们就可以通过协商过程来启用该选项。

### Telnet Option Negotiation / Telnet 选项协商

The first stage in Telnet option negotiation is for the client and server to decide whether they want to enable a particular option. One of the aspects of Telnet’s symmetry of operation is that either device may choose to initiate the use of an option. The initiating device may either specify that it wants to start using an option or that it wants the other device to start using it. The responding device may agree or disagree. An option can be enabled only if both devices agree to its use.

> Telnet 选项协商的第一阶段是让客户端和服务器决定是否要启用某个特定选项。Telnet 操作对称性的一个体现是：任何一方设备都可以选择发起某个选项的使用。发起方设备既可以指定自己想要开始使用某个选项，也可以要求对方设备开始使用该选项。响应方设备可以同意或不同意。只有当双方都同意使用时，选项才能被启用。

This negotiation is performed using four Telnet protocol commands: WILL, WONT, DO, and DONT.

> 这一协商是通过四个 Telnet 协议命令完成的：WILL、WONT、DO 和 DONT。

To specify that it wants to start using an option, the initiator sends the WILL command to the other device. There are two possible replies by the responding device:

> 为了表示自己想要开始使用某个选项，发起方会向对方设备发送 WILL 命令。响应方设备有两种可能的回复：

- DO: Sent to indicate agreement that the initiator should use the option; it is then considered enabled.
- DONT: Sent to specify that the initiator must not use the option.

> - DO：发送该命令表示同意发起方使用该选项；此后该选项即被视为已启用。
> - DONT：发送该命令表示发起方不得使用该选项。

If the initiator wants the other device to start using an option, it sends the DO command. That device may respond in two ways:

> 如果发起方希望对方设备开始使用某个选项，则会发送 DO 命令。对方设备可以以两种方式响应：

- WILL: Sent to specify that the responding device will agree to use the option; the option is enabled.
- WONT: Sent to tell the initiator that the responder will not use the option requested.

> - WILL：发送该命令表示响应方设备同意使用该选项；该选项随之启用。
> - WONT：发送该命令通知发起方响应方不会使用所请求的选项。

The symmetry of Telnet and the fact that both DO and WILL can be used either to initiate a negotiation or respond to one make Telnet’s option negotiation potentially complicated. Since either device can initiate negotiation of an option at any time, this could result in acknowledgment loops if both devices were to try to enable an option simultaneously or each kept responding to the other’s replies. For this reason, the Telnet standard specifies restrictions on when the WILL and DO commands are used. One is that a device may send a negotiation command only to request a change in the status of an option; it cannot send DO or WILL just to confirm or reinforce the current state of the option. Another is that a device receiving a request to start using an option it is already using should not acknowledge it using DO or WILL.

> Telnet 的对称性以及 DO 和 WILL 既可用于发起协商又可用于响应协商的事实，使 Telnet 的选项协商在潜在上变得很复杂。由于任何一方设备都可以在任何时候发起某个选项的协商，如果双方同时尝试启用某个选项，或者各自不断回应彼此的回复，就可能会导致确认循环。为此，Telnet 标准规定了使用 WILL 和 DO 命令的限制。其中一条限制是：设备只能在请求更改某个选项的状态时发送协商命令，不能仅仅为了确认或重申选项的当前状态而发送 DO 或 WILL。另一条限制是：设备在收到开始使用某个自己已经在使用的选项的请求时，不应使用 DO 或 WILL 来进行确认。

Since an option may be activated only if both devices agree to use it, either may disable the use of an option at any time by sending one of these commands:

> 由于选项只有在双方设备都同意使用时才能激活，因此任何一方都可以随时通过发送以下命令之一来禁用某个选项：

- WONT: Sent by a device to indicate that it is going to stop using an option. The other device must respond with DONT as a confirmation.
- DONT: Sent by a device to indicate that it wants the other device to stop using an option. The other device must respond with WONT.

> - WONT：由某台设备发送，表示自己将停止使用某个选项。对方设备必须以 DONT 作为确认。
> - DONT：由某台设备发送，表示自己希望对方设备停止使用某个选项。对方设备必须以 WONT 进行响应。

> **[Key Concept / 核心概念]** Either device may choose to negotiate the use of a Telnet option. The initiator uses the WILL command to specify that it wants to start using a particular option; if the other device agrees, it responds with DO; otherwise, it sends DONT. Alternatively, the initiator can use the DO command to indicate that it wants the other device to start using an option; that device responds with WILL if it agrees to do so or WONT if it does not. Either device may disable the use of an option at any time by sending the other a WONT or DONT command.
>
> 任何一方设备都可以选择协商某个 Telnet 选项的使用。发起方使用 WILL 命令表明自己希望开始使用某个特定选项；如果对方同意，则响应 DO；否则发送 DONT。或者，发起方也可以使用 DO 命令表明希望对方设备开始使用某个选项；对方若同意则响应 WILL，若不同意则响应 WONT。任何一方都可以随时通过向对方发送 WONT 或 DONT 命令来禁用某个选项。

### Option Subnegotiation / 选项子协商

All of the DO/DONT/WILL/WONT negotiation just described serves only to enable or disable an option. Some options, such as the binary transmission option (TRANSMIT-BINARY), are either only off or on; in which case, this option negotiation is sufficient. Other options require that after they are enabled, the client and server exchange parameters to control how the option works. For example, the TERMINAL-TYPE option requires some way for the client to send the server the name of the terminal. Telnet allows the client and server to send an arbitrary amount of data related to the option using a process called option subnegotiation.

> 前面介绍的全部 DO/DONT/WILL/WONT 协商仅仅用于启用或禁用某个选项。某些选项（例如二进制传输选项 TRANSMIT-BINARY）只有关闭或开启两种状态；在这种情况下，这种选项协商就足够了。另一些选项则要求在启用后，客户端和服务器交换参数以控制该选项的工作方式。例如，TERMINAL-TYPE 选项需要某种机制让客户端将终端名称发送给服务器。Telnet 允许客户端和服务器通过称为“选项子协商”（option subnegotiation）的过程来发送与该选项相关的任意数量的数据。

A device begins the subnegotiation process by sending a special sequence of Telnet protocol commands and data. First, the device sends the SB (subnegotiation) command, followed by the option number and parameters as defined by the particular option, and then ending the subnegotiation data by sending the SE (subnegotiation end) command. Both SB and SE must be preceded by the Interpret As Command (IAC) command byte.

> 设备通过发送一个特殊的 Telnet 协议命令与数据序列来开始子协商过程。首先，设备发送 SB（子协商）命令，随后是该特定选项所定义的选项编号和参数，最后通过发送 SE（子协商结束）命令来结束子协商数据。SB 和 SE 的前面都必须带有“解释为命令”（IAC）命令字节。

Let’s take the terminal type negotiation as an example. Suppose the server supports this option and would like the client to use it. The server starts option negotiation by sending the DO command:

> 让我们以终端类型协商为例。假设服务器支持该选项并希望客户端使用它。服务器通过发送 DO 命令发起选项协商：

`IAC DO TERMINAL-TYPE`

> `IAC DO TERMINAL-TYPE`

Assuming the client agrees, it will respond with the WILL command:

> 假设客户端同意，它会使用 WILL 命令进行响应：

`IAC WILL TERMINAL-TYPE`

> `IAC WILL TERMINAL-TYPE`

Now the terminal type option is in effect, but the server still doesn’t know which terminal the client is using. It can prompt the client to provide that information by sending this command:

> 现在终端类型选项已经生效，但服务器仍然不知道客户端使用的是哪种终端。它可以通过发送以下命令提示客户端提供该信息：

`IAC SB TERMINAL-TYPE SEND IAC SE`

> `IAC SB TERMINAL-TYPE SEND IAC SE`

The client receiving this option subnegotiation command will respond with the following:

> 收到此选项子协商命令的客户端会回复以下内容：

`IAC SB TERMINAL-TYPE IS <some_terminal_type> IAC SE`

> `IAC SB TERMINAL-TYPE IS <some_terminal_type> IAC SE`

> **[Key Concept / 核心概念]** The WILL and DO commands only turn on a Telnet option that a client and server agree to use. In some cases, an option requires additional information to be sent between the client and server device for it to function properly. This is accomplished through a process of option subnegotiation. Either device sends the other a set of data relevant to the option, bracketed by the SB (subnegotiation) and SE (subnegotiation end) Telnet protocol commands.
>
> WILL 和 DO 命令只是开启客户端和服务器同意使用的 Telnet 选项。在某些情况下，某个选项需要在客户端和服务器设备之间发送附加信息才能正常工作。这通过选项子协商过程实现。任何一方设备都可以向对方发送一组与该选项相关的数据，并用 SB（子协商）和 SE（子协商结束）Telnet 协议命令将其括起来。

## Berkeley Remote (r) Commands / 伯克利远程（r）命令

TCP/IP has achieved success in large part due to its universality—it has been implemented on virtually every major computing platform. While the suite is thus not specific to any operating system, there is no denying that its history is closely tied to a particular one—UNIX. Most of the computers on the early Internet used UNIX, and the development of TCP/IP has paralleled that of UNIX in a number of respects.

> TCP/IP 之所以取得成功，很大程度上归功于它的通用性——它几乎在所有主流计算平台上都得到了实现。虽然该协议族因此并不局限于任何特定操作系统，但不可否认的是，它的历史与一个特定操作系统——UNIX——紧密相连。早期互联网上的大多数计算机都运行 UNIX，TCP/IP 的发展在许多方面都与 UNIX 的发展齐头并进。

One of the most important organizations involved in the development of UNIX, and thus TCP/IP indirectly, was the University of California at Berkeley (UCB). The well-known UCB-developed Berkeley Software Distribution (BSD) UNIX has been in widespread use for over 20 years. They also developed a set of commands for BSD UNIX to facilitate various remote operation functions over a TCP/IP internetwork. Each of these programs begins with the letter r (for remote), so they have come to be known as both the Berkeley remote commands (or utilities) and also simply the r commands. Since their initial creation, they have been adopted for most variations of UNIX and some other operating systems as well.

> 参与 UNIX 开发（并因此间接推动 TCP/IP 发展）的最重要机构之一是加州大学伯克利分校（UCB）。著名的由 UCB 开发的伯克利软件发行版（BSD）UNIX 已被广泛使用了 20 多年。他们还为 BSD UNIX 开发了一组命令，用于方便在 TCP/IP 互联网上执行各种远程操作功能。这些程序中的每一个都以字母 r（代表 remote，远程）开头，因此它们既被称为伯克利远程命令（或实用工具），也简称为 r 命令。自最初创建以来，它们已被大多数 UNIX 变体以及其他一些操作系统所采用。

> **[Background Information / 背景信息]** This section will probably make much more sense to those who have some understanding of the UNIX operating system than those who do not.
>
> 对于对 UNIX 操作系统有一定了解的读者来说，本节内容可能会比没有相关背景的读者更容易理解。

### Berkeley Remote Login (rlogin) / 伯克利远程登录（rlogin）

The head of the Berkeley remote protocol family is the remote login command, rlogin. As the name clearly implies, the purpose of this program is to allow a user on a UNIX host to log in to another host over a TCP/IP internetwork. Since Telnet is also often used for remote login, rlogin and Telnet are sometimes considered alternatives to each other for TCP/IP remote login. While they can be used in a similar way, they are quite different in a few respects.

> 伯克利远程协议族的带头程序是远程登录命令 rlogin。顾名思义，该程序的目的是允许 UNIX 主机上的用户通过 TCP/IP 互联网登录到另一台主机。由于 Telnet 也常用于远程登录，rlogin 和 Telnet 有时被视为 TCP/IP 远程登录中彼此的替代方案。虽然它们的使用方式相似，但在某些方面却大不相同。

From a conceptual standpoint, Telnet is designed as a protocol to enable terminal/host communication. As I mentioned in the Telnet overview earlier in this chapter, that protocol was not designed specifically for the purpose of remote login. In contrast, rlogin was intended for that specific purpose, and this is reflected in its operation.

> 从概念上看，Telnet 被设计为一种支持终端/主机通信的协议。正如我在本章前面的 Telnet 概述中提到的，该协议并不是专门为远程登录目的而设计的。相比之下，rlogin 正是为此特定目的而设计的，这一点也体现在它的运行方式中。

The protocol requires rlogin server software to be running on the host that is going to allow remote access; it is usually called rlogind (for rlogin daemon, the latter word being the standard UNIX term for a background server process). The server listens for incoming connection requests on TCP port 513. Users who want to remotely log in to the server run the rlogin command on their local host and specify the name of the server. The client makes a TCP connection to the server and then sends to the server a string containing the following information:

> 该协议要求在允许远程访问的主机上运行 rlogin 服务器软件；它通常被称为 rlogind（代表 rlogin daemon，daemon 是 UNIX 中用于指代后台服务器进程的标准术语）。服务器在 TCP 端口 513 上监听传入的连接请求。想要远程登录到服务器的用户在其本地主机上运行 rlogin 命令并指定服务器名称。客户端与服务器建立 TCP 连接，然后向服务器发送一个包含以下信息的字符串：

- The login name of the user on the client machine
- The login name that the user wants to use on the server (which is often the same as the user’s login name on the client, but not always)
- Control information such as the type and speed of the terminal

> - 用户在客户端机器上的登录名
> - 用户想要在服务器上使用的登录名（通常与客户端上的登录名相同，但并不总是如此）
> - 诸如终端类型和速率之类的控制信息

The server processes this information and begins the login process. It will normally prompt the user for a password to log in to the remote host. Assuming the password is correct, the user will be logged in to the remote host and can use it as if the user were locally connected.

> 服务器处理这些信息并启动登录过程。通常它会提示用户输入密码以登录到远程主机。假设密码正确，用户就会登录到远程主机，并可以像本地连接一样使用它。

From a practical standpoint, the rlogin command is much simpler than Telnet; it does not support Telnet’s full command structure, nor capabilities such as option negotiation. It does include a small set of commands, however. The client is able to send to the server one key piece of information: the current size of the terminal window in use. The server is able to tell the client to turn on or off flow control, request that the client send it the current window size, or ask the client to flush pending output that the server has sent, up to a certain point in the data stream.

> 从实用角度来看，rlogin 命令比 Telnet 简单得多；它不支持 Telnet 完整的命令结构，也不支持选项协商之类的功能。不过，它确实包含了一小组命令。客户端可以向服务器发送一条关键信息：当前使用的终端窗口大小。服务器可以通知客户端开启或关闭流量控制，请求客户端发送当前窗口大小，或者要求客户端刷新服务器已发送至数据流中某个位置之前的待处理输出。

Some organizations have many different UNIX hosts that are used every day, and needing to constantly type passwords when using rlogin can be somewhat of a chore. On these systems, it is possible for administrators to set up control files that specify combinations of host names, user names, and passwords. If set up correctly, this enables an authorized user to use rlogin to remotely access a host automatically, without needing to enter either a login name or password.

> 一些组织有许多日常使用的不同 UNIX 主机，在使用 rlogin 时需要不断输入密码会是一件颇为繁琐的事。在这些系统上，管理员可以设置控制文件，指定主机名、用户名和密码的组合。如果配置正确，这将使获得授权的用户能够使用 rlogin 自动远程访问主机，而无需输入登录名或密码。

As originally designed, rlogin is a classic example of a protocol from the early days of TCP/IP, since it emphasizes simplicity and usability over security. This is especially true of the automated login process just described. The original schemes used by rlogin for authentication are considered inadequate for modern TCP/IP internetworks, especially those connected to the Internet. Later versions of rlogin have been enhanced with more secure authorization methods. There is also a newer program called slogin (for secure login) that uses stronger authentication and encryption, which is intended to replace rlogin on newer systems.

> 按最初的设计来看，rlogin 是 TCP/IP 早期时代协议的典型例子，因为它将简单性和易用性置于安全性之上。对于刚才描述的自动登录过程而言尤其如此。rlogin 最初使用的身份验证方案在现代 TCP/IP 互联网（特别是连接到互联网的网络）上被认为是不够安全的。rlogin 的后续版本已经通过更安全的授权方法得到了增强。还有一个更新的程序称为 slogin（安全登录），它使用更强的身份验证和加密机制，旨在较新的系统中取代 rlogin。

> **[Key Concept / 核心概念]** The Berkeley remote, or r, commands facilitate remote operations between UNIX hosts on a TCP/IP internetwork. The base command of the family is the remote login command, rlogin, which allows a device on one host to access and use another as if it were locally connected to it. rlogin is often used as an alternative to Telnet. It is simpler than Telnet, both conceptually and practically.
>
> 伯克利远程命令（即 r 命令）用于方便 TCP/IP 互联网上 UNIX 主机之间的远程操作。该命令族的基础命令是远程登录命令 rlogin，它允许一台主机上的设备像本地连接一样访问和使用另一台主机。rlogin 常被用作 Telnet 的替代方案。无论在概念上还是实用上，它都比 Telnet 更简单。

### Berkeley Remote Shell (rsh) / 伯克利远程 Shell（rsh）

A user would normally use rlogin when he needs to log in to a server to perform a number of tasks. There are some situations, however, where a user needs to only enter one command on a remote host. With rlogin, the user would need to log in to the host, execute the command, and then log back out again. This isn’t exactly an earth-shattering amount of inconvenience, especially when the correct configuration files are set up to allow automatic login. Over the course of time, however, all the extra logging in and out can become tedious. As a convenience, a variation of rlogin, called rsh (for remote shell), allows a user to access a remote host and execute a single command on it without requiring the login and logout steps.

> 当用户需要登录到服务器执行多项任务时，通常会使用 rlogin。然而，在某些情况下，用户只需要在远程主机上输入一条命令。如果使用 rlogin，用户需要先登录到主机，执行该命令，然后再注销退出。这算不上什么惊天动地的不便，特别是在配置好文件以支持自动登录的情况下。但随着时间推移，所有这些额外的登录和注销操作会变得乏味。为方便起见，rlogin 的一个变体——称为 rsh（remote shell，远程 Shell）——允许用户访问远程主机并在其上执行单条命令，而无需经历登录和注销步骤。

> **[Note / 说明]** Shell is the standard term used in UNIX to refer to the user interface that accepts commands from the user and displays output on the screen.
>
> Shell 是 UNIX 中用于指代接收用户命令并在屏幕上显示输出的用户界面的标准术语。

The rsh command is based on rlogin and works in much the same way, except that it is oriented around executing a command rather than establishing a persistent login session. The server process on the remote host is usually called rshd (for remote shell daemon) and listens for incoming rsh requests. When one is received, the user is logged in through the same mechanism as rlogin. The command runs on the remote host, and then the user is automatically logged out.

> rsh 命令基于 rlogin，工作方式大致相同，只是它侧重于执行单条命令，而不是建立持久的登录会话。远程主机上的服务器进程通常称为 rshd（remote shell 守护进程），负责监听传入的 rsh 请求。收到请求后，系统会通过与 rlogin 相同的机制为用户登录。命令在远程主机上运行，随后用户被自动注销。

rsh is most useful when automatic login is employed, so that the program can be run without the need for the user to enter a login name or password. In that case, it is possible to have programs use rsh to automatically run commands on remote hosts without the need for human intervention, which opens up a number of possibilities for UNIX users. The normal UNIX user interface concepts of standard input (stdin), standard output (stdout), and standard error (stderr) also apply to rsh, so you can use it to execute a remote command and redirect the output to a local file. For example, the following command would let a user get a listing of his home directory on the host server and store it in the local file named remotelist:

> 在启用自动登录时，rsh 最为有用，因为此时运行该程序无需用户输入登录名或密码。在这种情况下，程序可以利用 rsh 在没有人工干预的情况下自动在远程主机上运行命令，这为 UNIX 用户开辟了许多可能性。标准的 UNIX 用户界面概念——标准输入（stdin）、标准输出（stdout）和标准错误（stderr）——同样适用于 rsh，因此你可以用它执行远程命令并将输出重定向到本地文件。例如，以下命令可让用户获取其在服务器主机上的主目录列表，并将其存储在名为 remotelist 的本地文件中：

`rsh <somehost> ls -l >remotelist`

> `rsh <somehost> ls -l >remotelist`

> **[Key Concept / 核心概念]** The rsh (remote shell) command is similar to the Berkeley rlogin command, but instead of opening a login session on a remote host, it executes a single, user-provided command. rsh can be helpful for users who need to perform a quick operation on a remote host, and it can also be employed by other programs to automate network tasks.
>
> rsh（远程 Shell）命令与伯克利 rlogin 命令相似，但它不会在远程主机上打开登录会话，而是执行用户提供的单条命令。rsh 对需要在远程主机上执行快速操作的用户很有帮助，也可以被其他程序用来自动化网络任务。

Since rsh is based on rlogin, all of the concerns that apply to rlogin are also relevant here, especially with regard to security. (We really don’t want unauthorized users running commands on our servers!) As with rlogin, newer versions of rsh support more advanced authentication options than the original software. Also, just as slogin is a newer, more secure version of rlogin, there is a program called ssh (for secure shell) that replaces rsh on many systems.

> 由于 rsh 基于 rlogin，适用于 rlogin 的所有顾虑同样适用于此处，尤其是在安全性方面。（我们绝不希望未经授权的用户在我们的服务器上运行命令！）与 rlogin 一样，较新版本的 rsh 支持比原始软件更高级的身份验证选项。此外，正如 slogin 是 rlogin 更新、更安全的版本一样，还有一个名为 ssh（secure shell，安全 Shell）的程序在许多系统中取代了 rsh。

> **[Note / 说明]** On some systems, if rsh is entered without a command specified to execute, an interactive remote session is established, exactly as if the rlogin command had been entered instead of rsh.
>
> 在某些系统上，如果在输入 rsh 时没有指定要执行的命令，则会建立一个交互式远程会话，其效果与输入 rlogin 命令而非 rsh 完全相同。

### Other Berkeley Remote Commands / 其他伯克利远程命令

The rlogin and rsh commands are the generic members of the Berkeley r family of programs that allow remote access to a host. To complement these, the developers also defined a small number of specific remote commands. These are essentially remote versions of some of the more common UNIX functions. Instead of the command being applied to only one system, however, it is used between two systems or across all systems on a TCP/IP network.

> rlogin 和 rsh 命令是伯克利 r 程序族中用于允许远程访问主机的通用成员。作为补充，开发者还定义了少量专用的远程命令。这些命令本质上是一些较常见 UNIX 功能的远程版本。然而，这些命令不再仅应用于单个系统，而是用于在两个系统之间或整个 TCP/IP 网络的所有系统之间使用。

All of these commands are based on rlogin in the same way as rsh is. They work in the same way, but instead of opening a session or passing a user-specified command to the remote host, they execute a particular function. The following are the most common of these remote commands:

> 所有这些命令都像 rsh 一样基于 rlogin。它们的工作方式相同，但不是打开会话或将用户指定的命令传递给远程主机，而是执行某个特定功能。以下是最常见的一些远程命令：

- **Remote Copy (rcp):** This is the remote version of the UNIX copy (cp) command. It allows a file to be copied between the local host and the remote host or between two remote hosts. The usual syntax is basically the same as the regular cp command, but the source and/or destination is specified as being on a remote host. The rcp command can be used in a manner similar to FTP, but is much simpler and less capable. Or, to put it another way, rcp is to FTP what rlogin is to Telnet. (That’s not a perfect analogy, but it’s pretty close.)
- **Remote Uptime (ruptime):** The UNIX command uptime displays how long a computer has been running since it was last booted, along with information related to its current load. ruptime is the remote version of this command; it displays the current status of each machine on the network (up or down), how long each up machine has been up since its last boot, and its load statistics.
- **Remote Who (rwho):** This is the remote version of the who command. Where who shows all the users logged on to the host where it is run, rwho shows all users logged on to all machines on the network.

> - **远程复制（Remote Copy，rcp）：** 这是 UNIX 复制命令（cp）的远程版本。它允许在本地主机和远程主机之间，或在两台远程主机之间复制文件。常用语法与普通 cp 命令基本相同，只是源和/或目标被指定为位于远程主机上。rcp 命令的用法类似于 FTP，但简单得多，功能也弱得多。或者换句话说，rcp 之于 FTP，就好比 rlogin 之于 Telnet。（这个类比并不完美，但相当贴切。）
> - **远程运行时间（Remote Uptime，ruptime）：** UNIX 命令 uptime 用于显示计算机自上次启动以来的运行时长，以及与其当前负载相关的信息。ruptime 是该命令的远程版本；它显示网络中每台机器的当前状态（运行或停机）、每台运行中机器自上次启动以来的持续时间及其负载统计信息。
> - **远程用户查看（Remote Who，rwho）：** 这是 who 命令的远程版本。who 显示登录到当前运行该命令的主机上的所有用户，而 rwho 显示登录到网络中所有机器上的所有用户。

The ruptime and rwho commands both rely on the presence of the rwhod (for remote who daemon) running in the background on networked machines. These processes routinely share information with each other about host uptime and who is logged on to each system, so it can be quickly displayed when either ruptime or rwho is run.

> ruptime 和 rwho 命令都依赖联网机器后台运行的 rwhod（remote who 守护进程）。这些进程定期相互共享有关主机运行时间以及每个系统上登录用户的信息，以便在运行 ruptime 或 rwho 时能够迅速显示出来。

On some operating systems, other remote commands may also be implemented. As with rlogin and rsh, security issues may apply to these commands, and there may be efficiency concerns with others (such as rwho). For these reasons, on many networks, these commands are no longer used.

> 在某些操作系统上，可能还会实现其他远程命令。与 rlogin 和 rsh 一样，这些命令可能存在安全问题，而另一些命令（例如 rwho）则可能存在效率方面的顾虑。出于这些原因，在许多网络中，这些命令已不再被使用。

## Internet Relay Chat Protocol (IRC) / 互联网中继聊天协议（IRC）

The primary advantage that electronic mail (email) offers over conventional mail is speed. Instead of needing to wait for days or weeks for a message to be delivered, it usually arrives in minutes or even seconds. This makes email far more useful than the regular postal service for most types of information transfer. There are some cases, however, where speed of delivery is not sufficient to make email an ideal mechanism for communication. One such case is where a dialogue is required between two parties.

> 电子邮件（email）相对于传统邮件的主要优势在于速度。无需等待几天或几周消息才能送达，电子邮件通常在几分钟甚至几秒钟内就能到达。这使得电子邮件在大多数信息传输场景中比普通邮政服务有用得多。然而，在某些情况下，仅靠投递速度并不足以使电子邮件成为理想的通信机制。其中一个例子就是需要双方进行实时对话的场景。

Consider that even though email may be delivered very quickly, it uses a decoupled model of communication. Say that Ellen sends an email to Jane. The message may show up in Jane’s inbox in a matter of seconds, but Jane may not be around to read it at the time it arrives. Jane might not see the message until hours later. Then Jane would send a response to Ellen, who might not see it for a while. If the subject they are discussing requires several dozen iterations of this sort, it could take a very long time before the exchange is completed.

> 请想一想，尽管电子邮件可能送达得非常快，但它采用的是解耦的通信模型。假设 Ellen 给 Jane 发了一封电子邮件。这封邮件可能在几秒钟内就出现在 Jane 的收件箱中，但 Jane 在邮件到达时可能并不在电脑旁阅读。Jane 也许要过几个小时才能看到邮件。然后 Jane 给 Ellen 回信，而 Ellen 可能又过了一阵子才看到。如果他们讨论的话题需要几十次这样的来回交流，整个沟通可能需要很长时间才能完成。

In the real world, of course, most of us would never use email for such a conversation, preferring instead that high-tech communication device that we call the telephone. Many people using computers realized that it would be useful to have a way for two or more people to interactively discuss issues in a manner similar to a telephone conversation. In the online world, this is commonly called chatting, and one of the first and most important application protocols designed to implement it in TCP/IP was the Internet Relay Chat (IRC) Protocol.

> 当然，在现实世界中，我们大多数人绝不会用电子邮件进行这样的对话，而是会更倾向于使用我们称之为电话的“高科技通信设备”。许多计算机用户意识到，如果能有一种方式让两个或更多人以类似电话交谈的方式进行交互式讨论，那将会非常有用。在网络世界中，这通常被称为“聊天”（chatting），而在 TCP/IP 中最早且最重要的实现该功能的应用层协议之一便是互联网中继聊天（IRC）协议。

Prior to the widespread use of the Internet, people with computers would often communicate by dialing in to a bulletin board system (BBS) or other proprietary service. IRC was originally created by a gentleman from Finland named Jarkko Oikarinen, based on his experience with chat applications on BBSes. He wrote the first client and server software in 1988. The protocol was later formally defined in RFC 1459, “Internet Relay Chat Protocol,” published May 1993. In April 2000, the IRC standard was revised and enhanced with several new extended capabilities, and published as a set of four smaller documents: RFCs 2810 through 2813. Each of these focuses on one particular area of IRC functionality.

> 在互联网普及之前，计算机用户通常通过拨号连接到电子公告板系统（BBS）或其他专有服务来进行交流。IRC 最初由一位名叫 Jarkko Oikarinen 的芬兰人根据他在 BBS 聊天应用方面的经验创建。他于 1988 年编写了第一套客户端和服务器软件。该协议后来在 1993 年 5 月发布的 RFC 1459《互联网中继聊天协议》中得到正式定义。2000 年 4 月，IRC 标准进行了修订并增强了若干新的扩展功能，随后以四份较短文档的形式发布：RFC 2810 至 RFC 2813，每份文档都专注于 IRC 功能的某个特定领域。

> **[Note / 说明]** RFC 1459 has the experimental RFC status, and the RFC 2810 to 2813 group is designated Informational. This makes IRC optional; it does not need to be implemented on TCP/IP devices.
>
> RFC 1459 属于实验性（Experimental）RFC，而 RFC 2810 至 2813 这组文档被定为信息性（Informational）。这使得 IRC 成为可选协议；它不需要在 TCP/IP 设备上强制实现。

### IRC Communication Model and Client/Server Operation / IRC 通信模型与客户端/服务器操作

IRC is an interesting protocol in that it is not based strictly on the standard client/server model of TCP/IP protocol operation. IRC servers are TCP/IP machines that run IRC server software. They are configured with information that allows them to establish TCP connections to each other. IRC uses TCP because the connections are maintained over a long period of time, and reliable transport of data is required. Server connections are used to exchange control information and user data, forming a logical IRC network at the application level, which allows any server to send to any other server, using intermediate servers as conduits. Servers are managed by IRC operators (IRCops) who have special privileges that allow them to ensure that everything runs smoothly on the network.

> IRC 是一个很有趣的协议，因为它并非严格基于 TCP/IP 协议运行的标准客户端/服务器模型。IRC 服务器是运行 IRC 服务器软件的 TCP/IP 机器。它们配置有相关信息，以便彼此之间建立 TCP 连接。IRC 使用 TCP，是因为连接需要长期维持，且要求可靠的数据传输。服务器连接用于交换控制信息和用户数据，在应用层形成一个逻辑上的 IRC 网络，使任何服务器都能借助中间服务器作为通道向其他任何服务器发送数据。服务器由 IRC 操作员（IRCops）管理，他们拥有特殊权限，以确保网络上的一切运行顺畅。

The IRC network forms the backbone of the IRC communication service. A user can access the network by running IRC client software on any TCP/IP-enabled device. The user enters the name of one of the servers on the network and establishes a TCP connection to that server. This causes the user to be connected directly to one server, and thus, indirectly to all of the others on the network. This allows that user to send and receive messages to and from all other users connected either to the user’s server or other servers.

> IRC 网络构成了 IRC 通信服务的主干。用户可以在任何支持 TCP/IP 的设备上运行 IRC 客户端软件来访问该网络。用户输入网络中某台服务器的名称，并与该服务器建立 TCP 连接。这样，用户就直接连接到了一台服务器，从而间接地连接到了网络上的所有其他服务器。这使得该用户可以向连接到同一服务器或其他服务器上的所有其他用户发送和接收消息。

### Messaging and IRC Channels / 消息传递与 IRC 频道

The most common type of communication in IRC is group messaging, which is accomplished using IRC channels. A channel is a virtual meeting place of sorts and is also sometimes called a chat room (though IRC purists scoff at the use of that term). Every IRC network has hundreds or even thousands of different channels, each of which is dedicated to a particular type of discussion, ranging from the serious to the silly. For example, a group of people interested in talking about meteorology could establish a channel called #weather, where they would meet regularly to discuss various aspects of climatology and interesting weather events.

> IRC 中最常见的通信方式是群组消息传递，这是通过 IRC 频道（channel）实现的。频道是一种虚拟聚会场所，有时也被称为“聊天室”（尽管 IRC 的纯粹主义者对这个叫法不屑一顾）。每个 IRC 网络都有数百甚至数千个不同的频道，每个频道都专注于某一特定类型的讨论，内容从严肃的话题到无厘头的闲聊不等。例如，一群对气象学感兴趣的人可以建立一个名为 #weather 的频道，定期在那里讨论气候学的各个方面和有趣的天气事件。

IRC is an inherently text-based protocol (though it is also possible to use IRC clients to transfer arbitrary files between users, including images and executable programs). To communicate in a channel, all a user needs to do is enter text in the appropriate spot in the IRC client program, and then the program automatically sends this text to every other member of the channel. The IRC network handles the relaying of these messages in real time from the sender’s connected server to other servers in the network, and then to all user machines on those servers. When other users see the first user’s message, they can reply with messages of their own, which will, in turn, be propagated across the network. Each IRC user chooses a nickname (often abbreviated nick) that is like a handle used for communication while connected to the network.

> IRC 本质上是一种基于文本的协议（不过也可以通过 IRC 客户端在用户之间传输任意文件，包括图像和可执行程序）。要在频道中交流，用户只需在 IRC 客户端程序的相应位置输入文本，程序便会自动将该文本发送给频道中的每一位其他成员。IRC 网络负责将这些消息实时地从发送方所连接的服务器中继到网络中的其他服务器，然后再传送到那些服务器上的所有用户机器。当其他用户看到第一条消息时，他们可以回复自己的消息，而这些回复又会被依次传播到整个网络。每位 IRC 用户都会选择一个昵称（通常简写为 nick），作为连接到网络期间进行通信的代号。

IRC also supports one-to-one communication, which can be used for private conversation. To use this method, a user just needs the nickname of another user to whom she wants to talk. She uses a special command to send messages directly to that user, who can respond in kind. This is not a secure form of communication, since the messages are not encrypted, and they pass through servers where they could be monitored. However, there is so much traffic on a typical IRC network that any given message is unlikely to be monitored.

> IRC 还支持一对一通信，可用于私密对话。使用这种方式时，用户只需知道自己想与之交谈的另一位用户的昵称，并使用特定命令直接向该用户发送消息，对方即可同样直接回复。这并不是一种安全的通信方式，因为消息没有加密，并且会经过可能被监控的服务器。不过，典型的 IRC 网络上流量极大，因此某条特定消息被监控的可能性不大。

The IRC Protocol defines a rich command set that allows users to perform essential functions, such as joining or leaving a channel, changing nicknames, changing servers, setting operating modes for channels, and so forth. The exact command set and features available depend both on the specific software used for the user’s IRC client and the features available on the IRC network itself. Not all IRC networks run the same version of the protocol.

> IRC 协议定义了一套丰富的命令集，允许用户执行各种基本功能，例如加入或离开频道、更改昵称、切换服务器、设置频道运行模式等。具体可用的命令集和功能既取决于用户所使用的 IRC 客户端软件，也取决于 IRC 网络本身提供的功能。并非所有 IRC 网络都运行相同版本的协议。

### IRC and the Modern Internet / IRC 与现代互联网

IRC became very popular in the early 1990s because of the powerful way that it allows users from anywhere on the Internet to meet and share information dynamically. It acts like a text-based telephone, but users across the globe don’t have the expense of long-distance calls.

> IRC 在 20 世纪 90 年代初变得非常流行，因为它提供了一种强大的方式，使来自互联网世界各地的用户能够实时相聚并动态共享信息。它就像一部基于文本的电话，但全球各地的用户无需承担长途电话费用。

One of the most important characteristics of IRC is its open-ended nature; it gives every person the freedom to communicate in whatever way he or she considers best. For example, every IRC channel has an owner, who has certain rights related to how the channel is used, including the ability to decide who should be allowed in the channel. This may seem autocratic, but IRC lets anyone start a new channel instantly and become that channel’s owner, without the need for prior registration or authorization. This means that if you don’t like how a particular channel is run, you can start your own with a minimum of fuss. You are not forced to adhere to anyone’s rules, other than the rules set forth for the server (which are usually just intended to prevent abuse).

> IRC 最重要的特征之一是它的开放性；它赋予每个人以自己认为最佳的方式进行交流的自由。例如，每个 IRC 频道都有一个所有者（频道管理员），拥有与频道使用方式相关的某些权利，包括决定允许谁进入该频道。这听起来似乎有些专制，但 IRC 允许任何人立即创建一个新频道并成为该频道的所有者，而无需事先注册或授权。这意味着如果你不喜欢某个特定频道的管理方式，你可以轻而易举地自己创建一个。除了服务器制定的规则（通常只是为了防止滥用）外，你无需被迫遵守任何人的规则。

This same principle extends to the IRC networks themselves. There isn’t just one single IRC network; there are dozens of different ones. Some are large, well-established networks that may have more than 100 servers and thousands of users; others are smaller and devoted to specific areas of interest or geographical regions. Anyone can set up their own IRC network if they have the hardware and software, and some organizations have set up private, dedicated IRC servers for their own use.

> 同样的原则也延伸到了 IRC 网络本身。并不存在单一的 IRC 网络；而是有几十个不同的 IRC 网络。有些是大型、成熟的网络，可能拥有超过 100 台服务器和数千名用户；另一些则规模较小，专注于特定的兴趣领域或地理区域。只要有硬件和软件，任何人都可以搭建自己的 IRC 网络，一些组织还搭建了私有的专用 IRC 服务器供内部使用。

IRC is considered by many to be the most important ancestor of the related interactive applications collectively known as instant messaging. These services are offered by several organizations, including America Online (AOL), Yahoo, and Microsoft’s MSN. The idea behind them is very similar to that of IRC. Each allows a message sent by one user to be displayed immediately to another, though most are focused primarily on user-to-user messages rather than group messaging. Instant messaging has surpassed IRC in overall use, perhaps due to the large subscriber base of services like AOL. However, IRC is still widely used by thousands of enthusiasts on a daily basis for both entertainment and business purposes.

> IRC 被许多人视为被统称为“即时消息”（instant messaging）的一系列交互式应用最重要的鼻祖。这些服务由美国在线（AOL）、雅虎（Yahoo）和微软 MSN 等多家机构提供。它们背后的理念与 IRC 非常相似：都能让一位用户发送的消息立即显示在另一位用户的屏幕上，尽管它们大多数主要侧重于用户对用户的消息传递，而非群组消息传递。在总体使用量上，即时消息已经超过了 IRC，这或许归功于像 AOL 这样的服务所拥有的庞大订阅用户群。然而，每天仍有成千上万的爱好者出于娱乐和商务目的广泛使用 IRC。

# Chapter 88: TCP/IP Administration and Troubleshooting Utilities and Protocols / 第 88 章：TCP/IP 管理与故障排除实用程序及协议

This final chapter on application protocols is a bit different from the previous ones. It doesn’t describe applications designed for end users. Rather, it discusses a set of TCP/IP troubleshooting utilities and protocols, which are normally the province of internetwork administrators.

> 这最后一章关于应用层协议的内容与前面几章有所不同。它不描述面向最终用户的应用程序，而是讨论一组通常由互联网络管理员使用的 TCP/IP 故障排除实用程序和协议。

Even though millions of people use TCP/IP every day without even knowing that these applications exist—much less how they work—they are critically important to those who maintain TCP/IP internetworks. Since many of you are studying TCP/IP so that you can implement and administer this technology, understanding how these applications work is well worth your time.

> 尽管数百万人每天都在使用 TCP/IP，却甚至不知道这些应用程序的存在——更不用说它们如何工作了——但对于维护 TCP/IP 互联网络的人员来说，它们至关重要。由于许多读者学习 TCP/IP 是为了实施和管理这项技术，因此花时间了解这些应用程序的工作原理是非常值得的。

In this chapter, I provide an overview of a number of software utilities that are commonly employed to help set up, configure, and maintain TCP/IP internetworks. These programs allow a network administrator to perform functions such as checking the identity of a host, verifying connectivity between two hosts, checking the path of routers between devices, examining the configuration of a computer, and looking up a Domain Name System (DNS) domain name.

> 在本章中，我将概述许多通常用于帮助建立、配置和维护 TCP/IP 互联网络的软件实用程序。这些程序允许网络管理员执行诸如检查主机身份、验证两台主机之间的连通性、检查设备之间的路由器路径、检查计算机配置以及查询域名系统（DNS）域名等功能。

The goal of this chapter is to provide explanations of the general purpose andfunction of troubleshooting utilities, so you will know how they can help you manage TCP/IP networks. As part of these descriptions, I demonstrate the typical syntax used to invoke each utility in both UNIX and Windows. Due to variations in software implementations, you will need to consult your operating system documentation for the details on exactly how each program should be used on your network. On Windows systems, try `<program> /?` to see the syntax of the program; on UNIX/Linux, try `man <program>`.

> 本章的目标是解释故障排除实用程序的一般用途和功能，以便您了解它们如何帮助管理 TCP/IP 网络。作为这些说明的一部分，我将演示在 UNIX 和 Windows 中调用每个实用程序的典型语法。由于软件实现存在差异，您需要查阅操作系统文档，了解每个程序在您的网络上的确切使用细节。在 Windows 系统中，可尝试 `<program> /?` 查看程序语法；在 UNIX/Linux 中，可尝试 `man <program>`。

> **[Background Information / 背景信息]** Many of the software tools described in this section are designed to manage the operation of other TCP/IP protocols, such as the Internet Protocol (IP), theDomain Name System (DNS), and the Dynamic Host Configuration Protocol (DHCP). To fully appreciate how these utilities work, you need to understand the basics of these and other key TCP/IP protocols. In particular, a number of the utilities discussed here communicate use Internet Control Message Protocol (ICMP) messages, so I would recommend familiarity with ICMP (discussed in Part II-6) before proceeding.
>
> 本节描述的许多软件工具旨在管理其他 TCP/IP 协议的运行，例如网际协议（IP）、域名系统（DNS）和动态主机配置协议（DHCP）。要充分理解这些实用程序的工作原理，您需要了解这些以及其他关键 TCP/IP 协议的基础知识。特别是，这里讨论的许多实用程序使用网际控制报文协议（ICMP）报文进行通信，因此在继续阅读之前，建议您先熟悉 ICMP（在第 II-6 部分中讨论）。

## TCP/IP Host Name Utility (`hostname`) / TCP/IP 主机名实用程序（`hostname`）

One of the most fundamental of tasks in diagnosing problems with a networked computer is identifying it. Just as the first thing we usually do when we meet someone is exchange names, one of the first actions an administrator takes when accessing a device is to determine its name, if it is not known. This is accomplished using the `hostname` utility.

> 诊断联网计算机问题时，最基本的任务之一是识别该计算机。就像我们与人见面时通常做的第一件事是互换姓名一样，管理员访问设备时（如果不知道其名称）采取的首批操作之一就是确定其名称。这可以通过 `hostname` 实用程序来完成。

You may recall from our discussion of TCP/IP name systems in Part III-1 that there are two different ways that hosts can be named. The first way is to manually assign flat names to devices using host tables or equivalent means; this is most often used for devices that not going to be accessed on the public Internet. The second is to give a device a domain name within DNS. The `hostname` utility can be used for both types of named hosts, but it functions in a slightly different way for each.

> 您可能还记得第 III-1 部分中关于 TCP/IP 命名系统的讨论：主机有两种不同的命名方式。第一种方式是使用主机表或等效方法手动为设备分配扁平名称；这最常用于不会在公共互联网上访问的设备。第二种方式是在 DNS 中为设备指定域名。`hostname` 实用程序可用于这两种类型的主机，但它对每种类型的作用方式略有不同。

On most systems, including Windows and many UNIX implementations, the `hostname` utility is very simple. When you enter the command by itself on a line with no arguments, it displays the full name of the host. If it is entered with the `-s` (short) parameter and the host name is a fully qualified DNS domain name, only the local label of the node is shown and not the full domain name; if the host has a flat (non-DNS) name, the `-s` parameter has no effect. Here is a simple example:

> 在大多数系统（包括 Windows 和许多 UNIX 实现）中，`hostname` 实用程序都非常简单。当您在命令行中单独输入该命令而不带任何参数时，它会显示主机的完整名称。如果使用 `-s`（short，简短）参数输入，且主机名是完全限定 DNS 域名，则仅显示节点的本地标签而不显示完整域名；如果主机具有扁平（非 DNS）名称，则 `-s` 参数无效。下面是一个简单示例：

```text
% hostname
fearn.pair.com
% hostname –s
fearn
```

The `hostname` utility is also intended to allow an administrator to set the name of a host. The syntax for this is also simple; you just supply the name of the host as a parameter, as follows:

> `hostname` 实用程序也旨在允许管理员设置主机名。其语法同样简单，只需将主机名作为参数提供即可，如下所示：

```text
hostname <new-hostname>
```

However, in most implementations, the use of the `hostname` command for setting a device’s name is either disabled or restricted. In Windows systems, a special applet in the Control Panel is used to set the device’s name; attempting to set it using `hostname` will result in an error message. In UNIX, the superuser of the system can use `hostname` to set the device’s name, but it is more common for this to be done by other means, such as editing the configuration file `/etc/hosts`. If a simple flat name is being assigned to this host, the administrator has full control over it. However, if DNS is used, then the proper procedures for registering the name must be followed.

> 然而，在大多数实现中，使用 `hostname` 命令设置设备名称的功能要么被禁用，要么受到限制。在 Windows 系统中，需要通过控制面板中的专用小程序来设置设备名称；尝试使用 `hostname` 设置会导致错误消息。在 UNIX 中，系统的超级用户可以使用 `hostname` 设置设备名称，但更常见的是通过其他方式完成，例如编辑配置文件 `/etc/hosts`。如果为该主机分配的是简单的扁平名称，管理员对其拥有完全控制权。但如果使用的是 DNS，则必须遵循注册名称的适当程序。

> **[Note / 说明]** The `hostname` utility is not, strictly speaking, tied into the operation of DNS or other formal mechanisms for identifying a host. It simply displays what the administrator has set it to show. It makes sense for this to be set to the host’s DNS name, but there may be exceptions, such as in small networks that might not use DNS.
>
> 严格来说，`hostname` 实用程序并不与 DNS 或其他正式的主机识别机制的运行绑定。它只是显示管理员为它设置的内容。将其设置为主机的 DNS 名称是合理的，但也可能存在例外情况，例如在可能不使用 DNS 的小型网络中。

In most operating systems, the `-s` parameter is the only one that this command supports. The parameter is not supported on all implementations of the `hostname` command, however. On some implementations, if you use `hostname -s`, the system may report its host name as being `-s`. On certain Linux systems, the `hostname` utility includes a few additional parameters that allow different ways for the host name to be displayed, as well as some miscellaneous functions such as showing the version number of the program.

> 在大多数操作系统中，`-s` 参数是该命令唯一支持的参数。不过，并非所有 `hostname` 命令的实现都支持此参数。在某些实现中，如果使用 `hostname -s`，系统可能会将其主机名报告为 `-s`。在某些 Linux 系统中，`hostname` 实用程序还包含一些附加参数，允许以不同方式显示主机名，并提供一些杂项功能，如显示程序版本号。

> **[Key Concept / 核心概念]** The simplest and most basic of TCP/IP administrative utilities is `hostname`, which returns the name of the host on which it is run.
>
> 最简单、最基本的 TCP/IP 管理实用程序是 `hostname`，它返回运行该命令的主机名称。

## TCP/IP Communication Verification Utility (`ping`) / TCP/IP 通信验证实用程序（`ping`）

One of the most common problems that network administrators are asked to solve is that two hosts are not able to communicate. For example, a user on a corporate network might not be able to retrieve one of his files from a local server, or another user might be having difficulty loading her favorite website. In these and similar situations, one important step in diagnosing the problem is to verify that basic communication is possible between the TCP/IP software stacks on the two machines. This is most often done using the `ping` utility, or `ping6` in Internet Protocol version 6 (IPv6) implementations. The IPv6 version of `ping` works in much the same way as IPv4 `ping`, but `ping6`’s options and parameters reflect the changes made in addressing and routing in IPv6.

> 网络管理员经常需要解决的最常见问题之一是两台主机无法通信。例如，企业网络中的用户可能无法从本地服务器检索自己的文件，或者另一位用户可能难以加载自己喜欢的网站。在这些及类似情况下，诊断问题的一个重要步骤是验证两台机器上的 TCP/IP 软件栈之间是否能够进行基本通信。这最常使用 `ping` 实用程序来完成，而在网际协议第 6 版（IPv6）实现中则使用 `ping6`。IPv6 版本的 `ping` 与 IPv4 的 `ping` 工作方式基本相同，但 `ping6` 的选项和参数反映了 IPv6 在寻址和路由方面所做的更改。

> **[Note / 说明]** Some people say that *ping* is an acronym for *Packet Internet Groper*, while others insist that it is actually based on the use of the term to refer to a sonar pulse sent by a submarine to check for nearby objects. I really don’t know which of these is true, but I prefer the second explanation. Consider that the utility works in a way similar to a sonar ping, and that it was originally written by a gentleman named Mike Muuss, who worked at the United States Army Ballistics Research Laboratory.
>
> 有些人说 *ping* 是 *Packet Internet Groper*（数据包因特网探测者）的缩写，而另一些人则坚持认为它实际上源于潜艇用来探测附近物体的声呐脉冲术语。我确实不知道哪种说法是真的，但我更喜欢第二种解释。请想一想，该实用程序的工作方式类似于声呐脉冲（ping），而且它最初是由在美国陆军弹道研究实验室工作的 Mike Muuss 先生编写的。

`ping` is one of the most commonly used diagnostic utilities, and it is present in just about every TCP/IP implementation. It is usually implemented and accessed asa command-line utility, though there are also now graphical and menu-based versions of the program on some operating systems.

> `ping` 是最常用的诊断实用程序之一，几乎存在于每一个 TCP/IP 实现中。它通常作为命令行实用程序实现和访问，不过现在在某些操作系统上也有图形界面和菜单版本的程序。

### Operation of the `ping` Utility / `ping` 实用程序的工作原理

The `ping` utility is implemented using Internet Control Message Protocol (ICMP) Echo (Request) and Echo Reply messages, which are designed specifically for this type of diagnostic use. When Device A sends an ICMP Echo message to Device B, Device B responds by sending an ICMP Echo Reply message back to Device A. The same functionality exists in ICMPv6, the IPv6 version of ICMP; the ICMPv6 Echo and Echo Reply messages differ from the IPv4 ones only slightly in their field structure.

> `ping` 实用程序是使用网际控制报文协议（ICMP）的回显（请求）（Echo Request）和回显应答（Echo Reply）报文实现的，这些报文专门为此类诊断用途而设计。当设备 A 向设备 B 发送 ICMP 回显报文时，设备 B 通过向设备 A 发回 ICMP 回显应答报文进行响应。在 IPv6 版本的 ICMP（即 ICMPv6）中也存在相同的功能；ICMPv6 的回显和回显应答报文与 IPv4 报文仅在字段结构上略有不同。

This would seem to indicate that `ping` would be an extremely simple utility that would send one Echo message and wait to see if an Echo Reply was received back. If so, this would mean that the two devices were able to communicate; if not, this would indicate a problem somewhere on the internetwork between the two. However, almost all `ping` implementations are much more complex than this. They use multiple sets of Echo and Echo Reply messages, along with considerable internal logic, to allow an administrator to determine all of the following, and more:

> 这似乎表明 `ping` 是一个极为简单的实用程序，只需发送一条回显报文并等待是否收到回显应答即可。如果收到，说明两台设备能够通信；如果未收到，则表明两台设备之间的互联网络某处存在问题。然而，几乎所有的 `ping` 实现都要比这复杂得多。它们使用多组回显和回显应答报文以及相当多的内部逻辑，使管理员能够确定以下所有内容，甚至更多信息：

- Whether or not the two devices can communicate

> - 两台设备是否能够通信

- Whether congestion or other problems exist that might allow communication to succeed sometimes but cause it to fail in others, seen as *packet loss*; if so, how bad the loss is

> - 是否存在拥塞或其他问题，导致通信有时成功、有时失败（即表现为*丢包*）；如果存在，丢包有多严重

- How much time it takes to send a simple ICMP message between devices, which gives an indication of the overall latency between the hosts and also indicates if there are certain types of problems

> - 在设备之间发送一条简单的 ICMP 报文需要多长时间，这可以反映主机之间的总体延迟，也能指示是否存在某些类型的问题

### Basic Use of `ping` / `ping` 的基本用法

The most basic use of the `ping` command is to enter it by itself with the IP address of a host. Virtually all implementations also allow you to use a host name, which will be resolved to an IP address automatically. When you invoke the utility with no additional options, it uses default values for parameters such as what size message to send, how many messages to be sent, how long to wait for a reply, and so on. The utility will transmit a series of Echo messages to the host and report back whether or not a reply was received for each. If a reply is seen, it will also indicate how long it took for the response to be received. When the program is finished, it will provide a statistical summary showing what percentage of the Echo messages received a reply and the average amount of time it took for them to be received.

> `ping` 命令最基本的用法是单独输入该命令并附带主机的 IP 地址。几乎所有实现也都允许使用主机名，主机名会被自动解析为 IP 地址。在不使用任何附加选项的情况下调用该实用程序时，它会为发送报文的大小、发送报文的次数、等待应答的时间等参数使用默认值。该实用程序会向主机发送一系列回显报文，并报告每条报文是否收到应答。如果收到应答，它还会显示收到响应所花费的时间。程序运行结束时，它会提供一份统计摘要，显示收到应答的回显报文所占百分比以及收到这些应答的平均时间。

> **[Note / 说明]** While the inability to get a response from a device to a `ping` has traditionally been interpreted as a problem in communication, this is not always necessarily the case. In the current era of increased security consciousness, some networks are set up to not respond to Echo messages, to protect against attacks that use floods of such messages. In this case, a `ping` will fail, even though the host may be quite reachable.
>
> 虽然传统上将无法从设备收到 `ping` 响应解释为通信问题，但这并不一定总是如此。在安全意识日益增强的当今时代，一些网络被配置为不响应回显报文，以防范利用此类报文洪水进行攻击。在这种情况下，即使主机实际上完全可达，`ping` 也会失败。

Listing 88-1 shows an example of using the `ping` command on a Windows XP computer (mine!), which, by default, sends four 32-byte Echo messages and allows four seconds before considering an Echo message lost. I use a satellite Internet connection that has fairly high latency and also occasionally drops packets. This isn’t great for me, but it is useful for illustrating how `ping` works.

> 清单 88-1 展示了在一台 Windows XP 计算机（就是我的计算机！）上使用 `ping` 命令的示例。默认情况下，它会发送四个 32 字节的回显报文，并允许等待 4 秒，超时后即认为该回显报文丢失。我使用的是卫星互联网连接，它的延迟相当高，而且偶尔会丢包。这对我来说不太理想，但正好用来说明 `ping` 的工作原理。

```text
D:\aa>ping www.pcguide.com
Pinging pcguide.com [209.68.14.80] with 32 bytes of data:
Reply from 209.68.14.80: bytes=32 time=582ms TTL=56
Reply from 209.68.14.80: bytes=32 time=601ms TTL=56
Request timed out.
Reply from 209.68.14.80: bytes=32 time=583ms TTL=56
Ping statistics for 209.68.14.80:
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
Minimum = 582ms, Maximum = 601ms, Average = 588ms
```

*Listing 88-1: Verifying communication using the ping utility / 清单 88-1：使用 `ping` 实用程序验证通信*

### Methods of Diagnosing Connectivity Problems Using `ping` / 使用 `ping` 诊断连通性问题的方法

Most people find that using `ping` with default settings is enough for their needs. In fact, the utility can be used in this simplest form to perform a surprising number ofdiagnostic checks. In many cases, you can use the `ping` command to diagnose connectivity problems by issuing it multiple times in sequence, often starting with checks at or close to the transmitting device and then proceeding outward toward the other device with which the communication problem has been observed. Here are some examples of how `ping` can be used in this way:

> 大多数人发现，使用默认设置的 `ping` 就足以满足他们的需求。事实上，这种最简单形式的实用程序可以执行数量惊人的诊断检查。在许多情况下，您可以通过按顺序多次发出 `ping` 命令来诊断连通性问题，通常从发送设备本身或靠近发送设备的位置开始检查，然后向外逐步推进至出现通信问题的另一台设备。以下是以这种方式使用 `ping` 的一些示例：

**Internal Device TCP/IP Stack Operation** By performing a `ping` on the device’s own address, you can verify that its internal TCP/IP stack is working. This can also be done using the standard IP loopback address, `127.0.0.1`.

> **设备内部 TCP/IP 协议栈运行状态**：通过对设备自身地址执行 `ping`，可以验证其内部 TCP/IP 协议栈是否正常工作。这也可以使用标准 IP 环回地址 `127.0.0.1` 来完成。

**Local Network Connectivity** If the internal test succeeds, it’s a good idea to do a `ping` on another device on the local network, to verify that local communication is possible.

> **本地网络连通性**：如果内部测试成功，最好对本地网络上的另一台设备执行 `ping`，以验证本地通信是否可行。

**Local Router Operation** If there is no problem on the local network, it makes sense to `ping` whatever local router the device is using to make sure it is operating and reachable.

> **本地路由器运行状态**：如果本地网络没有问题，那么合理的做法是 `ping` 该设备所使用的任何本地路由器，以确保其正常运行且可达。

**Domain Name Resolution Functionality** If a `ping` performed on a DNS domain name fails, you should try it with the device’s IP address instead. If that works, this implies either a problem with domain name configuration or resolution.

> **域名解析功能**：如果对 DNS 域名执行的 `ping` 失败，您应该改用设备的 IP 地址重试。如果这样可以成功，则说明域名配置或解析存在问题。

**Remote Host Operation** If all the preceding checks succeed, you can try performing a `ping` to a remote host to see if it responds. If it does not, you can try a different remote host. If that one works, it is possible that the problem is actually with the first remote device itself and not with your local device.

> **远程主机运行状态**：如果上述所有检查都成功，您可以尝试 `ping` 远程主机，看看它是否响应。如果不响应，可以尝试另一个远程主机。如果另一个远程主机能够响应，那么问题可能实际上出在第一个远程设备本身，而不是您的本地设备。

> **[Key Concept / 核心概念]** The TCP/IP `ping` utility is used to verify the ability of two devices on a TCP/IP internetwork to communicate. It operates by having one device send ICMP Echo (Request) messages to another, which responds with Echo Reply messages. The program can be helpful in diagnosing a number of connectivity issues, especially if it is used to test the ability to communicate with other devices in different locations. It also allows the average round-trip delay to exchange messages with another device to be estimated.
>
> TCP/IP 的 `ping` 实用程序用于验证 TCP/IP 互联网络上两台设备之间进行通信的能力。其工作原理是由一台设备向另一台设备发送 ICMP 回显（请求）报文，后者则以回显应答报文作为响应。该程序有助于诊断许多连通性问题，特别是当用于测试与不同位置的其他设备进行通信的能力时。它还可以用来估算与另一台设备交换报文的平均往返延迟。

### `ping` Options and Parameters / `ping` 的选项和参数

In addition to the basic uses described in the previous sections, all `ping` implementations include a number of options and parameters that allow an administrator to fine-tune how it works. They allow `ping` to be used for more extensive or specific types of testing. For example, `ping` can be set in a mode where it sends Echo messages continually, to check for an intermittent problem over a long period of time. You can also increase the size of the messages sent or the frequency with which they are transmitted, to test the ability of the local network to handle large amounts of traffic.

> 除了前几节描述的基本用法外，所有 `ping` 实现都包含许多选项和参数，允许管理员微调其工作方式。它们使 `ping` 能够用于更广泛或更特定类型的测试。例如，可以将 `ping` 设置为持续发送回显报文的模式，以便在较长时间内检查间歇性问题。您还可以增加发送报文的大小或发送频率，以测试本地网络处理大量流量的能力。

As with the other utilities described in this chapter, the exact features of the `ping` program are implementation-dependent. Even though UNIX and Windows systems often include many of the same options, they usually use completely different option codes. Table 88-1 shows some of the more important options that are often defined for the utility on many UNIX systems, and where appropriate, the parameters supplied with the option. Table 88-2 shows `ping` options for a typical Windows system.

> 与本章描述的其他实用程序一样，`ping` 程序的确切功能取决于具体实现。尽管 UNIX 和 Windows 系统通常包含许多相同的选项，但它们通常使用完全不同的选项代码。表 88-1 显示了许多 UNIX 系统上通常为该实用程序定义的一些较重要的选项，并在适用的情况下列出了随选项提供的参数。表 88-2 显示了典型 Windows 系统的 `ping` 选项。

![Table 88-1: Common UNIX ping Utility Options and Parameters / 表 88-1：常见 UNIX ping 实用程序选项和参数](images/table_88_1.png)

![Table 88-2: Common Windows ping Utility Options and Parameters / 表 88-2：常见 Windows ping 实用程序选项和参数](images/table_88_2.png)

## TCP/IP Route Tracing Utility (`traceroute`) / TCP/IP 路由跟踪实用程序（`traceroute`）

The `ping` utility is extremely helpful for checking whether two devices are able to communicate with each other. However, it provides very little information regarding what is going on between those two devices. In the event that `ping` shows either a total inability to communicate or intermittent connectivity with high loss of transmitted data, administrators need to know more about what is happening to IP datagrams as they are carried across the internetwork. This is especially important when the two devices are far from each other, especially if you are trying to reach a server on the public Internet.

> `ping` 实用程序对于检查两台设备之间是否能够通信非常有帮助。但是，它几乎不提供有关这两台设备之间发生情况的信息。如果 `ping` 显示完全无法通信，或者存在间歇性连通性和高丢包率，管理员就需要进一步了解 IP 数据报在互联网络上传输时发生了什么。当两台设备相距较远时（尤其是当您尝试访问公共互联网上的服务器时），这一点尤为重要。

I described in my overview of IP datagram delivery that when two devices are not on the same network, data sent between them must be delivered from one network to the next until it reaches its destination. This means that any time data is sent from Device A on one network to Device B on another, it follows a route, which may not be the same for each transmission. When communication problems arise, it is very useful to be able to check the specific route taken by data between two devices. A special route tracing utility is provided for this function, called `traceroute` (abbreviated `tracert` in Windows systems, a legacy of the old eight-character limit for DOS program names).

> 我在概述 IP 数据报交付时提到过，当两台设备不在同一网络上时，它们之间发送的数据必须从一个网络传递到下一个网络，直到到达目的地。这意味着，每当数据从一个网络上的设备 A 发送到另一个网络上的设备 B 时，它都会遵循一条路由，而且每次传输的路由可能并不相同。当出现通信问题时，能够检查数据在两台设备之间所采取的具体路由非常有用。为此提供了一个专用的路由跟踪实用程序，称为 `traceroute`（在 Windows 系统中缩写为 `tracert`，这是旧 DOS 程序名称 8 字符限制的历史遗留）。

The IPv6 equivalent of this program is called `traceroute6`, which functions in avery similar manner to its IPv4 predecessor. It obviously uses IPv6 datagrams instead of IPv4 ones, and responses from traced devices are in the form of ICMPv6 Time Exceeded and Destination Unreachable messages rather than their ICMPv4 counterparts.

> 该程序的 IPv6 等效版本称为 `traceroute6`，其工作方式与其 IPv4 前身非常相似。显然，它使用 IPv6 数据报而非 IPv4 数据报，而且来自被跟踪设备的响应采用 ICMPv6 超时（Time Exceeded）和目标不可达（Destination Unreachable）报文的形式，而非 ICMPv4 对应的报文。

### Operation of the `traceroute` Utility / `traceroute` 实用程序的工作原理

Like the `ping` utility, `traceroute` is implemented using ICMP messages. However, unlike `ping`, `traceroute` was not originally designed to use a special ICMP message type intended exclusively for route tracing. Instead, it makes clever use of the IP and ICMP features that are designed to prevent routing problems.

> 与 `ping` 实用程序一样，`traceroute` 也是使用 ICMP 报文实现的。但与 `ping` 不同，`traceroute` 最初并非设计为使用专门用于路由跟踪的特殊 ICMP 报文类型。相反，它巧妙地利用了旨在防止路由问题的 IP 和 ICMP 特性。

Recall that the IP datagram format includes a Time to Live (TTL) field. This field is set to the maximum number of times that a datagram may be forwarded before it must be discarded; it exists to prevent datagrams from circling an internetwork endlessly. If a datagram must be discarded due to expiration of the TTL field, the device that discards it is supposed to send an ICMP Time Exceeded message back to the device that sent the discarded datagram. (This is explained in detail in Chapter 32.) Under normal circumstances, this occurs only when there is a problem, such as a router loop or another misconfiguration issue. What `traceroute` does is to force each router in a route to report back to it by intentionally setting the TTL value in test datagrams to a value too low to allow them to reach their destination.

> 请回想一下，IP 数据报格式中包含一个生存时间（TTL）字段。该字段设置为数据报在必须被丢弃之前可被转发的最大次数；它的存在是为了防止数据报在互联网络中无休止地循环。如果数据报因 TTL 字段到期而必须被丢弃，丢弃它的设备应当向发送该被丢弃数据报的设备发回一条 ICMP 超时（Time Exceeded）报文（这在第 32 章中有详细说明）。在正常情况下，这仅在发生问题（如路由环路或其他错误配置问题）时才会出现。`traceroute` 的做法是故意将测试数据报中的 TTL 值设置得过低，使其无法到达目的地，从而迫使路由上的每个路由器向它发回报告。

Suppose you have Device A and Device B, which are separated by Routers R1 and R2—three hops total (A to R1, R1 to R2 and R2 to B). If you do a `traceroute` from Device A to Device B, here’s what happens (see Figure 88-1):

> 假设您有设备 A 和设备 B，它们之间隔着路由器 R1 和 R2——总共三跳（A 到 R1、R1 到 R2 以及 R2 到 B）。如果您从设备 A 向设备 B 执行 `traceroute`，将会发生以下过程（见图 88-1）：

1. The `traceroute` utility sends a dummy User Datagram Protocol (UDP) message (sometimes called a *probe*) to a port number that is intentionally selected to be invalid. The TTL field of the IP datagram is set to 1. When Router R1 receives the message, it decrements the field, which will make its value 0. That router discards the probe and sends an ICMP Time Exceeded message back to Device A.

> 1. `traceroute` 实用程序向一个故意选择为无效的端口号发送一条虚拟用户数据报协议（UDP）报文（有时称为*探测包*）。IP 数据报的 TTL 字段设置为 1。当路由器 R1 收到该报文时，它会将该字段减 1，使其值变为 0。该路由器随即丢弃此探测包，并向设备 A 发回一条 ICMP 超时（Time Exceeded）报文。

2. Device A sends a second UDP message with the TTL field set to 2. This time, Router R1 reduces the TTL value to 1 and sends it to Router R2, which reduces the TTL field to 0 and sends a Time Exceeded message back to Device A.

> 2. 设备 A 发送第二条 UDP 报文，其 TTL 字段设置为 2。这一次，路由器 R1 将 TTL 值减为 1 并将其发送给路由器 R2；R2 将 TTL 字段减为 0，然后向设备 A 发回一条超时（Time Exceeded）报文。

3. Device A sends a third UDP message, with the TTL field set to 3. This time, the message will pass through both routers and be received by Device B. However, since the port number was invalid, the message is rejected by Device B, which sends back a Destination Unreachable message to Device A.

> 3. 设备 A 发送第三条 UDP 报文，其 TTL 字段设置为 3。这一次，该报文将穿过两台路由器并被设备 B 接收。然而，由于端口号无效，该报文会被设备 B 拒绝，设备 B 会向设备 A 发回一条目标不可达（Destination Unreachable）报文。

So Device A sends out three messages to Device B, and it gets back three error messages and is happy about it! The route to Device B is thus indicated by the identities of the devices sending back the error messages, in sequence. By keeping track of the time between when it sent each UDP message and received back the corresponding error message, the `traceroute` utility can also display how long it took to communicate with each device. In practice, usually three dummy messages are sent with each TTL value, so their transit times can be averaged by the user if desired.

> 因此，设备 A 向设备 B 发送了三条报文，收到了三条错误报文，并且对此“非常满意”！通往设备 B 的路由就这样由按顺序发回错误报文的设备身份指示出来。通过记录发送每条 UDP 报文与收到对应错误报文之间的时间间隔，`traceroute` 实用程序还可以显示与每台设备通信所花费的时间。在实际操作中，通常会对每个 TTL 值发送三条虚拟报文，以便用户在需要时对它们的传输时间求平均值。

> **[Note / 说明]** Not all `traceroute` utility implementations use the technique described here. Microsoft’s `tracert` works by sending ICMP Echo messages with increasing TTL values, rather than UDP packets. It knows it has reached the final host when it gets back an Echo Reply message. A special ICMP Traceroute message was also developed in 1993, which was intended to improve the efficiency of `traceroute` by eliminating the need to send many UDP messages for each route tracing. Despite its technical advantages, since this message was introduced long after TCP/IP was widely deployed, it never became a formal Internet standard and its use is not seen as often as the traditional method.
>
> 并非所有 `traceroute` 实用程序的实现都使用这里描述的技术。Microsoft 的 `tracert` 通过发送 TTL 值递增的 ICMP 回显报文（而不是 UDP 数据包）来工作。当它收到回显应答报文时，就知道已经到达了最终主机。1993 年还开发了一种特殊的 ICMP Traceroute 报文，旨在通过消除每次路由跟踪需要发送大量 UDP 报文的必要来提高 `traceroute` 的效率。尽管它具有技术优势，但由于这种报文是在 TCP/IP 广泛部署很久之后才引入的，它从未成为正式的互联网标准，其使用频率也不及传统方法。

![Figure 88-1: Operation of the traceroute/tracert utility / 图 88-1：traceroute/tracert 实用程序的工作原理](images/fig_88_1.png)

*Figure 88-1: Operation of the traceroute/tracert utility The traceroute utility identifies the devices in a route by forcing them to report back failures to route datagrams with parameters intentionally set to invalid values. The first message sent by Device A here has a Time to Live (TTL) value of 1, which will cause Router R1 it to drop it and send an ICMP Time Exceeded message back to Device A. The second message has a TTL value of 2, so it will be dropped and reported by Router R2. The third message will pass both routers and get to the destination host, Device B, but since the message is deliberately chosen with a bogus port number, this will cause an ICMP Destination Unreachable message to be returned. These error messages identify the sequence of devices in the route between Devices A and B. / 图 88-1：`traceroute`/`tracert` 实用程序的工作原理。`traceroute` 实用程序通过故意将数据报参数设置为无效值，迫使路由上的设备发回路由失败报告，从而识别路由中的设备。图中设备 A 发送的第一条报文的生存时间（TTL）值为 1，这将导致路由器 R1 丢弃该报文并向设备 A 发回 ICMP 超时报文。第二条报文的 TTL 值为 2，因此会被路由器 R2 丢弃并报告。第三条报文将穿过两台路由器并到达目标主机设备 B，但由于该报文故意选择了虚假端口号，这将导致返回一条 ICMP 目标不可达报文。这些错误报文标识了设备 A 和设备 B 之间路由上的设备序列。*

> **[Key Concept / 核心概念]** The `traceroute` utility takes the idea behind `ping` one step further, allowing administrators to not only check communication between two devices, but also letting them see a list of all the intermediate devices between the pair. It works by having the initiating host send a series of test datagrams with TTL values that cause each to expire sequentially at each device on the route. The `traceroute` program also shows how much time it takes to communicate with each device between the sending host and a destination device.
>
> `traceroute` 实用程序将 `ping` 背后的思路又推进了一步，使管理员不仅能够检查两台设备之间的通信情况，还能看到这对设备之间所有中间设备的列表。它的工作原理是由发起主机发送一系列测试数据报，这些数据报的 TTL 值会使其在路由上的每个设备上依次过期。`traceroute` 程序还会显示与发送主机和目标设备之间的每台设备进行通信所需的时间。

### Basic Use of the `traceroute` Utility / `traceroute` 实用程序的基本用法

Listing 88-2 shows an example of a `traceroute` sent between two of the UNIX computers I use on a regular basis. I added the `-q2` parameter to change the default of three dummy messages per hop to two, so the output would fit better on the page.

> 清单 88-2 展示了在我经常使用的两台 UNIX 计算机之间执行 `traceroute` 的示例。我添加了 `-q2` 参数，将每跳默认的三条虚拟报文改为两条，以便输出更适合放在页面上。

```text
traceroute -q2 www.pcguide.com
traceroute to www.pcguide.com (209.68.14.80), 40 hops max, 40 byte packets
1 cisco0fe0-0-1.bf.sover.net (209.198.87.10) 1.223 ms 1.143 ms
2 cisco1fe0.bf.sover.net (209.198.87.12) 1.265 ms 1.117 ms
3 cisco0a5-0-102.wnskvtao.sover.net (216.114.153.170) 8.004 ms 7.270 ms
4 207.136.212.234 (207.136.212.234) 7.163 ms 7.601 ms
5 sl-gw18-nyc-2-0.sprintlink.net (144.232.228.145) 15.948 ms 20.931 ms
6 sl-bb21-nyc-12-1.sprintlink.net (144.232.13.162) 21.578 ms 16.324 ms
7 sl-bb27-pen-12-0.sprintlink.net (144.232.20.97) 18.296 ms *
8 sl-bb24-pen-15-0.sprintlink.net (144.232.16.81) 18.041 ms 18.338 ms
9 sl-bb26-rly-0-0.sprintlink.net (144.232.20.111) 20.259 ms 21.648 ms
10 sl-bb20-rly-12-0.sprintlink.net (144.232.7.249) 132.302 ms 37.825 ms
11 sl-gw9-rly-8-0.sprintlink.net (144.232.14.22) 23.085 ms 20.082 ms
12 sl-exped4-1-0.sprintlink.net (144.232.248.126) 43.374 ms 42.274 ms
13 * *
14 pcguide.com (209.68.14.80) 41.310 ms 49.455 ms
```

*Listing 88-2: Route tracing using the traceroute utility / 清单 88-2：使用 `traceroute` 实用程序进行路由跟踪*

In this case, the servers are separated by 14 hops. Notice how the elapsed time generally increases as the distance from the transmitting device increases, but it is not consistent because of random elements in the delay between any two devices (see the incongruously large value in hop 10, for example). Also notice the asterisk (`*`) in the seventh hop, which means that no response was received before the timeout period for the second transmission with a TTL value of 7. Finally, there is no report at all for hop 13. This machine may have been configured not to send Time Exceeded messages.

> 在这个例子中，两台服务器之间相隔 14 跳。请注意，随着与发送设备距离的增加，所花费的时间总体上呈增长趋势，但并不完全一致，因为任意两台设备之间的延迟都存在随机因素（例如，第 10 跳中那个显得异常大的数值）。还要注意第 7 跳中的星号（`*`），它表示 TTL 值为 7 的第二次传输在超时周期内没有收到响应。最后，第 13 跳完全没有任何报告，这台机器可能被配置为不发送超时（Time Exceeded）报文。

Additional unusual results may be displayed under certain circumstances. For example, the `traceroute` program may display a code such a `!H`, `!N`, or `!P` to indicate receipt of an unexpected Destination Unreachable message for a host, network, orprotocol, respectively. Other error messages may also exist, depending on the implementation.

> 在某些情况下，还可能会显示其他异常结果。例如，`traceroute` 程序可能会显示诸如 `!H`、`!N` 或 `!P` 之类的代码，分别表示收到了针对主机、网络或协议的意外目标不可达（Destination Unreachable）报文。根据实现的不同，还可能存在其他错误消息。

### `traceroute` Options and Parameters / `traceroute` 的选项和参数

As is the case with `ping`, `traceroute` can be used with an IP address or host name. If no parameters are supplied, default values will be used for key parameters. On the system I use, the defaults are three probes for each TTL value, a maximum of 64 hops tested, and packets 40 bytes in size. However, my implementation also supports a number of options and parameters to give me more control over how the utility functions (such as the `-q` parameter I used in Listing 88-2). Some of the typical options available in UNIX systems are described in Table 88-3. A smaller set of options exists in Windows, as shown in Table 88-4.

> 与 `ping` 一样，`traceroute` 可以与 IP 地址或主机名一起使用。如果未提供参数，关键参数将使用默认值。在我使用的系统中，默认值是每个 TTL 值发送三个探测包、最多测试 64 跳、数据包大小为 40 字节。不过，我的实现也支持许多选项和参数，让我可以更好地控制该实用程序的工作方式（例如我在清单 88-2 中使用的 `-q` 参数）。表 88-3 描述了 UNIX 系统中一些常用的典型选项。Windows 中的选项集合较小，如表 88-4 所示。

![Table 88-3: Common UNIX traceroute Utility Options and Parameters / 表 88-3：常见 UNIX traceroute 实用程序选项和参数](images/table_88_3.png)

![Table 88-3: Common UNIX traceroute Utility Options and Parameters (continued) / 表 88-3：常见 UNIX traceroute 实用程序选项和参数（续）](images/table_88_3_cont.png)

![Table 88-4: Common Windows tracert Utility Options and Parameters / 表 88-4：常见 Windows tracert 实用程序选项和参数](images/table_88_4.png)

## TCP/IP Address Resolution Protocol Utility (`arp`) / TCP/IP 地址解析协议实用程序（`arp`）

All devices on an internetwork are considered to be virtually connected at layer 3, since the process of routing lets any device communicate with any other device. However, there is no way for devices on distant networks to communicate directly. The internetwork communication at layer 3 actually consists of a number of steps, called *hops*, that carry the data from its source to destination. Each hop in a route requires that data be sent between a pair of hardware devices, and each transmission must use layer 2 hardware addresses. Since TCP/IP uses layer 3 addresses, this means each hop requires that we translate the IP address of the target of the hop to a hardware address. This is called *address resolution*; the reasons why it is needed and the methods used for it are explained in detail in Chapter 13.

> 互联网络上的所有设备在第 3 层都被视为虚拟相连，因为路由过程允许任何设备与任何其他设备通信。但是，位于遥远网络上的设备无法直接通信。第 3 层的互联网络通信实际上由许多称为*跳（hop）*的步骤组成，这些步骤将数据从源端传递到目的地。路由中的每一跳都要求在一对硬件设备之间发送数据，且每次传输都必须使用第 2 层硬件地址。由于 TCP/IP 使用第 3 层地址，这意味着每一跳都需要将该跳目标的 IP 地址转换为硬件地址。这称为*地址解析（address resolution）*；第 13 章详细解释了为什么需要地址解析以及所用的方法。

In TCP/IP, address resolution functions are performed by the aptly named Address Resolution Protocol (ARP). When a device needs to transmit to a device with a particular IP address, it can use ARP’s request/reply messaging protocol to find out which hardware device corresponds to that IP address. However, each such message exchange takes time and network bandwidth, so for efficiency, every device maintains an *ARP cache*, which is a table containing mappings between IP and hardware addresses. The ARP cache table can contain a combination of static cache entries that are manually inserted for frequently accessed devices, and dynamic entries, which are entered automatically when a request/reply resolution is done. The next time it is necessary to send a device mapped in the ARP cache table, the lookup process can be avoided.

> 在 TCP/IP 中，地址解析功能由名副其实的地址解析协议（ARP）执行。当设备需要向具有特定 IP 地址的设备传输数据时，它可以使用 ARP 的请求/应答报文协议来找出哪个硬件设备对应于该 IP 地址。然而，每次这样的报文交换都会消耗时间和网络带宽，因此为了提高效率，每台设备都维护着一个 *ARP 缓存*，这是一张包含 IP 地址与硬件地址之间映射关系的表。ARP 缓存表可以包含两种条目的组合：为经常访问的设备手动插入的静态缓存条目，以及在执行请求/应答解析时自动填入的动态条目。下次需要向 ARP 缓存表中已映射的设备发送数据时，就可以避免查找过程。

To allow administrators to manage this ARP cache table, TCP/IP devices include an `arp` utility. It has the following three basic functions, which are invoked using three different versions of the command (which, for once, are the same in UNIX and Windows):

> 为了让管理员管理这张 ARP 缓存表，TCP/IP 设备包含一个 `arp` 实用程序。它具有以下三个基本功能，分别使用该命令的三种不同形式调用（难得这一次在 UNIX 和 Windows 中是相同的）：

**ARP Cache Table Display** When the `-a` option is used with the utility, it displays the current contents of the ARP cache table. The syntax is `arp -d <host-name>`. Each entry in the table shows the IP address and hardware address pair for one device (interface, actually). Usually, it also indicates whether each entry is static or dynamic. The exact format of the display varies from one implementation to the next; some programs show IP addresses, others show host names, and still others may show both. Some systems default to displaying host names but allow the `-n` option to also be used to force only IP addresses (not names) to be displayed.

> **ARP 缓存表显示**：对该实用程序使用 `-a` 选项时，会显示 ARP 缓存表的当前内容。（注：原文此处误印为 `arp -d <host-name>`，实际显示语法通常为 `arp -a`。）表中的每个条目显示一台设备（实际上是一个接口）的 IP 地址和硬件地址对。通常，它还会指示每个条目是静态的还是动态的。具体的显示格式因实现而异；有些程序显示 IP 地址，有些显示主机名，还有一些可能同时显示两者。有些系统默认显示主机名，但允许使用 `-n` 选项强制仅显示 IP 地址（而不显示名称）。

**ARP Cache Table Entry Addition** This version allows an administrator to make a new manual ARP cache table entry that maps the given host name to the specified hardware address. The syntax is `arp -s <host-name> <hw-addr>`.

> **ARP 缓存表条目添加**：此形式允许管理员手动创建一条新的 ARP 缓存表条目，将给定的主机名映射到指定的硬件地址。语法为 `arp -s <host-name> <hw-addr>`。

**ARP Cache Table Entry Deletion** Using `arp` with the `-d` option removes the specified cache entry from the table. Some implementations allow the addition of another parameter to specify that all entries should be removed from the cache. The basic syntax is `arp -d <host-name>`.

> **ARP 缓存表条目删除**：使用带有 `-d` 选项的 `arp` 会从表中删除指定的缓存条目。某些实现允许添加另一个参数，以指定应从缓存中删除所有条目。基本语法为 `arp -d <host-name>`。

> **[Key Concept / 核心概念]** The TCP/IP `arp` utility is used by an administrator to inspect or modify a host’s ARP cache table, which contains mappings between TCP/IP host names and IP addresses.
>
> 管理员使用 TCP/IP 的 `arp` 实用程序来检查或修改主机的 ARP 缓存表，该表包含 TCP/IP 主机名和 IP 地址（译注：原文如此，技术上应为 IP 地址与硬件地址）之间的映射关系。

Certain versions of the software may also supplement these basic commands with additional features. One common additional option on UNIX systems is the ability to specify a file from which cache table entries may be read, using the syntax `arp -f <file-name>`. This saves a considerable amount of time and effort compared to typing each entry manually using `arp -s`.

> 某些版本的软件还可能为这些基本命令补充附加功能。UNIX 系统中一个常见的附加选项是允许指定一个文件来读取缓存表条目，语法为 `arp -f <file-name>`。与使用 `arp -s` 手动输入每个条目相比，这节省了大量时间和精力。

Note also that the operating system may allow only authorized users to access options that cause the ARP cache table to be changed. This is especially true of the delete function.

> 另请注意，操作系统可能仅允许授权用户访问会导致 ARP 缓存表发生更改的选项。对于删除功能尤其如此。

## TCP/IP DNS Name Resolution and Lookup Utilities (`nslookup`, `host`, and `dig`) / TCP/IP DNS 名称解析与查询实用程序（`nslookup`、`host` 和 `dig`）

DNS is a critically important part of TCP/IP internetworks, especially the modern Internet, because it allows hosts to be accessed using easily remembered names rather than confusing numerical addresses. Two different primary types of devices are involved in the operation of DNS: *DNS name servers* that store information about domains and *DNS resolvers* that query DNS servers to transform names into addresses, as well as perform other necessary functions.

> DNS 是 TCP/IP 互联网络（尤其是现代互联网）中至关重要的组成部分，因为它允许使用易于记忆的名称而不是令人困惑的数字地址来访问主机。DNS 的运行涉及两种主要类型的设备：存储域名信息的 *DNS 域名服务器*，以及查询 DNS 服务器以将名称转换为地址并执行其他必要功能的 *DNS 解析器*。

DNS resolvers are employed by Internet users on a continual basis to translate DNS names into address, but under normal circumstances, they are always invoked indirectly. Each time a user types a DNS name into a program such as a web browser or File Transfer Protocol (FTP) client—or even uses it in one of the other utilities described in this chapter, such as `ping` or `traceroute`—the resolver automatically performs the name resolution without the user having to ask. For this reason, there is no need for users to manually resolve DNS names into addresses.

> 互联网用户不断使用 DNS 解析器将 DNS 名称转换为地址，但在正常情况下，它们总是被间接调用的。每当用户在 Web 浏览器或文件传输协议（FTP）客户端等程序中输入 DNS 名称——甚至在本章描述的其他实用程序（如 `ping` 或 `traceroute`）中使用 DNS 名称时——解析器都会自动执行名称解析，而无需用户请求。因此，用户不需要手动将 DNS 名称解析为地址。

However, administrators often do need to perform a DNS resolution manually. For example, when troubleshooting a problem, the administrator may know a host’s name but not its address. In the case of a security problem, the address may show up in a log file but the host name may not be known. In addition, even though users do not need to know the specifics of the resource records that define a DNS domain, administrators often need to be able to check these details, to make sure adomain is set up properly. Administrators also need some way to be able to diagnose problems with DNS servers themselves. To support all of these needs, modern TCP/IP implementations come equipped with one or more DNS name resolution and information lookup utilities. Here, we will look at three such utilities: `nslookup`, `host`, and `dig`.

> 然而，管理员经常需要手动执行 DNS 解析。例如，在排除故障时，管理员可能知道主机名但不知道其地址。在发生安全问题时，日志文件中可能会显示地址，但主机名可能未知。此外，尽管用户不需要了解定义 DNS 域名的资源记录的具体细节，但管理员经常需要能够检查这些细节，以确保域名设置正确。管理员还需要某种方法来诊断 DNS 服务器本身的问题。为了满足所有这些需求，现代 TCP/IP 实现都配备了一个或多个 DNS 名称解析和信息查询实用程序。在这里，我们将介绍三种这样的实用程序：`nslookup`、`host` 和 `dig`。

### The `nslookup` Utility / `nslookup` 实用程序

One of the most common DNS diagnostic utilities is `nslookup` (for *name server lookup*), which has been around for many years. The details of how the program is implemented depend on the operating system, though most of them offer versions that are quite similar in operation and settings. The utility can normally be used in two modes: *interactive* or *noninteractive*.

> 最常见的 DNS 诊断实用程序之一是 `nslookup`（即 *name server lookup*，域名服务器查询），它已经存在很多年了。该程序的实现细节取决于操作系统，不过大多数操作系统提供的版本在操作和设置上都非常相似。该实用程序通常可以在两种模式下使用：*交互式（interactive）*或*非交互式（noninteractive）*。

The noninteractive version of `nslookup` is the simplest, and it is most often used when an administrator wants to just quickly translate a name into an address or vice versa. To run this version, issue the `nslookup` command using the following simple syntax:

> `nslookup` 的非交互式版本最为简单，最常用于管理员只想快速将名称转换为地址（或反之）的情况。要运行此版本，请使用以下简单语法发出 `nslookup` 命令：

```text
nslookup <host> [<server>]
```

Here, `<host>` can be a DNS domain name, for performing a normal resolution, or it may be an IP address, for a reverse resolution to return the associated DNS domain name. The `<server>` parameter is optional; if it’s omitted, the program uses the default name server of the host where the command was issued. Listing 88-3 shows a simple example of noninteractive use of `nslookup`.

> 在这里，`<host>` 可以是一个 DNS 域名（用于执行正向解析），也可以是一个 IP 地址（用于执行反向解析以返回关联的 DNS 域名）。`<server>` 参数是可选的；如果省略，程序将使用发出该命令的主机的默认域名服务器。清单 88-3 展示了非交互式使用 `nslookup` 的简单示例。

```text
D:\aa>nslookup www.pcguide.com
Server: ns1-mar.starband.com
Address: 148.78.249.200
Non-authoritative answer:
Name: pcguide.com
Address: 209.68.14.80
Aliases: www.pcguide.com
```

*Listing 88-3: DNS name resolution using the nslookup utility / 清单 88-3：使用 `nslookup` 实用程序进行 DNS 名称解析*

This example was done on my home PC that uses the Starband satellite Internet service, which is configured to use Starband’s name server (`ns1-mar.starband.com`). The answer provided here is labeled *non-authoritative*, because it came from the Starband name server’s DNS cache, rather than one of the DNS name servers that is a DNS authority for `www.pcguide.com`.

> 这个示例是在我使用 Starband 卫星互联网服务的家用 PC 上执行的，该 PC 配置为使用 Starband 的域名服务器（`ns1-mar.starband.com`）。此处提供的应答被标记为*非权威（non-authoritative）*，因为它来自 Starband 域名服务器的 DNS 缓存，而不是作为 `www.pcguide.com` DNS 权威机构的域名服务器之一。

> **[Note / 说明]** It is also possible to specify one or more options to modify the behavior of the lookup in noninteractive mode. These options are the same as the parameters controlled by the `nslookup set` command described in Table 88-5. They are specified by preceding them with a dash. For example, `nslookup -timeout=10 www.pcguide.com` would perform the same lookup as in Listing 88-3, but with the timeout interval set to 10 seconds.
>
> 在非交互式模式下，也可以指定一个或多个选项来修改查询行为。这些选项与表 88-5 中描述的 `nslookup set` 命令所控制的参数相同。指定方法是在它们前面加上短横线。例如，`nslookup -timeout=10 www.pcguide.com` 将执行与清单 88-3 相同的查询，但将超时间隔设置为 10 秒。

The interactive mode of `nslookup` is selected by simply issuing the name of the command with no parameters. This will cause the program to display the current default name server’s DNS name and address, and then provide a prompt at which the administrator may enter commands. Interactive mode allows someone to perform multiple lookups easily without having to type `nslookup` each time. More important, it provides more convenient control over the types of information that can be requested and how the lookups are performed.

> 只需输入不带参数的命令名称，即可选择 `nslookup` 的交互式模式。这将使程序显示当前默认域名服务器的 DNS 名称和地址，然后提供一个提示符，管理员可以在其中输入命令。交互式模式允许用户轻松执行多次查询，而不必每次都输入 `nslookup`。更重要的是，它为可请求的信息类型以及查询的执行方式提供了更方便的控制。

You can usually determine the exact command set available in an `nslookup` implementation by issuing the command `help` or `?` at the `nslookup` prompt. Table 88-5 shows some of the commands that are usually found in most `nslookup` implementations.

> 通常可以在 `nslookup` 提示符下发出 `help` 或 `?` 命令，以确定某个 `nslookup` 实现中可用的确切命令集。表 88-5 显示了大多数 `nslookup` 实现中常见的一些命令。

![Table 88-5: Typical nslookup Utility Commands / 表 88-5：典型的 nslookup 实用程序命令](images/table_88_5.png)

The `nslookup` utility is widely deployed on both UNIX and Windows systems, but the program is not without its critics. The complaints about it mainly center around its use of nonstandard methods of obtaining information, rather than standard resolution routines. I have also read reports that it can produce spurious results in some cases. One example of a significant problem with the command is that it will abort if it is unable to perform a reverse lookup of its own IP address. This can cause confusion, because users mistake that error for an error trying to find the name they were looking up. For this and other reasons, a number of people in UNIX circles consider `nslookup` to be a hack of sorts. In some newer UNIX systems, `nslookup` has been *deprecated* (still included in the operating system for compatibility, but not recommended and may be removed in the future). Instead, a pair of newer utilities is provided: `host` and `dig`.

> `nslookup` 实用程序在 UNIX 和 Windows 系统上都得到了广泛部署，但该程序并非没有批评者。对它的抱怨主要集中在它使用非标准方法（而不是标准解析例程）来获取信息。我也读到过一些报告，称它在某些情况下可能会产生错误结果。该命令的一个显著问题示例是：如果它无法对自身 IP 地址执行反向查询，就会中止运行。这可能会引起混淆，因为用户会把该错误误认为是查找目标名称时出错。出于这个原因以及其他一些原因，UNIX 圈子里的许多人认为 `nslookup` 有点像一种“凑合的补丁工具”。在一些较新的 UNIX 系统中，`nslookup` 已被*弃用（deprecated）*（为了兼容性仍保留在操作系统中，但不推荐使用，将来可能会被移除）。取而代之的是提供了一对较新的实用程序：`host` 和 `dig`。

### The `host` Utility / `host` 实用程序

The `host` utility is most often used for simple queries such as those normally performed using `nslookup`’s noninteractive mode. It is invoked in the same way as noninteractive `nslookup`:

> `host` 实用程序最常用于通常使用 `nslookup` 非交互式模式执行的简单查询。它的调用方式与非交互式 `nslookup` 相同：

```text
host <host> [<server>]
```

The output is also similar to that of noninteractive `nslookup`, but less verbose. Here is an example:

> 其输出也与非交互式 `nslookup` 相似，但没那么冗长。下面是一个示例：

```text
%host www.pcguide.com
www.pcguide.com is an alias for pcguide.com.
pcguide.com has address 209.68.14.80
```

Even though `host` does not operate interactively, it includes a number of options that can allow an administrator to get the same information that would have been obtained using `nslookup`’s interactive mode. Some of the more common options are shown in Table 88-6.

> 尽管 `host` 不以交互方式运行，但它包含许多选项，允许管理员获取原本需要使用 `nslookup` 交互式模式才能获得的信息。表 88-6 显示了一些较常见的选项。

![Table 88-6: Typical host Utility Options and Parameters / 表 88-6：典型的 host 实用程序选项和参数](images/table_88_6.png)

### The dig Utility / dig 实用工具

The second alternative to nslookup is dig, which stands for Domain Information Groper (likely a play on the supposed origin of the name ping). It differs from the host command in that it provides considerably more information about a domain, even when invoked in the simplest of ways. It is also quite a bit more complicated, with a large number of options and features, such as a batch mode for obtaining information about many domains.

> nslookup 的第二个替代工具是 dig，它是 Domain Information Groper（域名信息探测工具）的缩写（很可能是模仿 ping 名称的假定由来而起的双关语）。它与 host 命令的不同之处在于，即使以最简单的方式调用，它也能提供关于域的相当多的信息。它也复杂得多，具有大量选项和功能，例如用于获取多个域信息的批处理模式。

The basic syntax for the dig command is different from that of nslookup and host. If you specify a nondefault name server, it is prepended with an at sign (@) and comes before the host to be looked up. You can also specify a specific type of resource record, like this:

> dig 命令的基本语法与 nslookup 和 host 不同。如果指定非默认域名服务器，需在其前面加上 @ 符号，并放在要查询的主机之前。你还可以指定特定类型的资源记录，如下所示：

```text
dig [@<server>] <host> [<type>]
```

Listing 88-4 shows the output from running dig on the same domain (www.pcguide.com) that I used as an example for nslookup (Listing 88-3) and host.You can see that it provides much more information about the domain.

> 代码清单 88-4 显示了在同一个域（www.pcguide.com）上运行 dig 的输出，我曾将其用作 nslookup（代码清单 88-3）和 host 的示例。你可以看到，它提供了关于该域多得多的信息。

```text
%dig www.pcguide.com
; <<>> DiG 9.2.1 <<>> www.pcguide.com
;; global options: printcmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15912
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 2, ADDITIONAL: 0
;; QUESTION SECTION:
;www.pcguide.com. IN A
;; ANSWER SECTION:
www.pcguide.com. 3600 IN CNAME pcguide.com.
pcguide.com. 3600 IN A 209.68.14.80
;; AUTHORITY SECTION:
pcguide.com. 3600 IN NS ns0.ns0.com.
pcguide.com. 3600 IN NS ns23.pair.com.
;; Query time: 1840 msec
;; SERVER: 209.68.1.87#53(209.68.1.87)
;; WHEN: Tue Nov 18 16:05:08 2003
;; MSG SIZE rcvd: 109Server: ns1-mar.starband.com
```

*Listing 88-4: DNS name resolution using the nslookup utility / 代码清单 88-4：使用 nslookup 实用工具进行 DNS 名称解析*

> **[Note / 说明]** The dig utility is very useful, but has still not been implemented on some systems. Fortunately, there is an online dig utility you can access using your browser on the Internet. Find it at http://www.gont.com.ar/tools/dig.
>
> dig 实用工具非常有用，但在某些系统上仍未实现。幸运的是，互联网上有一个在线 dig 实用工具，你可以使用浏览器访问它。访问地址为 http://www.gont.com.ar/tools/dig。

The dig command includes dozens of options and settings. Since this chapter is already getting very long and dig is by far the most advanced of the three utilities, I will stop here. Consult your system’s documentation for the full instructions on how dig works and a list of its parameters.

> dig 命令包含数十个选项和设置。由于本章已经变得很长，而且 dig 是这三个实用工具中迄今为止最高级的一个，我就介绍到这里。有关 dig 工作原理的完整说明及其参数列表，请参阅你的系统文档。

> **[Key Concept / 核心概念]** Most TCP/IP implementations provide one or more utilities that can be employed by an administrator to manually resolve DNS domain names to IP addresses or perform related searches for DNS information. One of the most common is nslookup, which allows a host name to be translated to an address or vice versa; it has both interactive and noninteractive modes. On some operating systems, nslookup has been replaced by the host utility for simple DNS lookups and by the dig program for more detailed inspections of DNS resource information.
>
> 大多数 TCP/IP 实现都提供一个或多个实用工具，管理员可以用它们手动将 DNS 域名解析为 IP 地址，或执行与 DNS 信息相关的搜索。最常见的工具之一是 nslookup，它可以将主机名转换为地址，或反向转换；它同时具有交互模式和非交互模式。在某些操作系统上，nslookup 已被用于简单 DNS 查询的 host 实用工具以及用于更详细检查 DNS 资源信息的 dig 程序所取代。

## TCP/IP DNS Registry Database Lookup Utility (whois/nicname) / TCP/IP DNS 注册数据库查询实用工具（whois/nicname）

Utilities such as nslookup and host allow administrators to resolve a DNS domain name to an address and also view detailed information about a domain’s resource records. There are cases, however, where administrators need to know its DNS registration information, rather technical information about a domain. This includes details such as which organization owns the domain, when its registration expires, and who are the designated contacts who manage it.

> nslookup 和 host 等实用工具允许管理员将 DNS 域名解析为地址，并查看有关域资源记录的详细信息。然而，在某些情况下，管理员需要了解的是其 DNS 注册信息，而不仅仅是关于域的技术信息。这包括诸如哪个组织拥有该域、注册何时到期以及负责管理该域的指定联系人是谁等详细信息。

In the early days of DNS, all domain names were centrally registered by a single authority, called the Internet Network Information Center (InterNIC or just NIC). To allow Internet users to look up information about domains and contacts, InterNIC set up a special server. To allow users to retrieve information from this server, developers created a protocol called both nicname and whois. It was initially described in RFC 812 (in 1982) and then later in RFC 943 (in 1985). Over time, the name whois has become the preferred of the two, and it is the one used today for the utility program that allows an administrator to look up DNS registration data. (It can also be used to look up information about IP addresses, but is used for that purpose much less commonly.)

> 在 DNS 的早期，所有域名都由一个名为互联网网络信息中心（Internet Network Information Center，简称 InterNIC 或 NIC）的单一机构集中注册。为了让互联网用户查询有关域和联系人的信息，InterNIC 建立了一台专用服务器。为了让用户能够从这台服务器检索信息，开发人员创建了一种同时被称为 nicname 和 whois 的协议。它最初在 RFC 812（1982 年）中描述，后来又在 RFC 943（1985 年）中进行了说明。随着时间的推移，whois 成为这两个名称中更受青睐的一个，如今它用于指代允许管理员查询 DNS 注册数据的实用程序。（它也可以用来查询 IP 地址的信息，但用于该目的的情况要少得多。）

As the Internet grew and expanded, it moved away from having a single centralized authority. The modern Internet has a hierarchical structure of authorities that are responsible for registering domain names in different portions of the DNS name space. In recent years, this has been further complicated by the deregulation process that allows multiple registries for the generic top-level domains such as .COM, .NET, and .ORG. All of this means that more work is needed to look up domain registration information, since it is distributed across many databases on different servers.

> 随着互联网的发展和扩张，它不再只有单一的集中式管理机构。现代互联网采用分层结构的管理机构，分别负责在 DNS 命名空间的不同部分注册域名。近年来，由于放松管制使得 .COM、.NET 和 .ORG 等通用顶级域允许存在多个注册机构，这种情况变得进一步复杂。所有这些都意味着查询域注册信息需要更多工作，因为这些信息分布在不同服务器上的许多数据库中。

To make it easier for administrators to find information about domains in this large distributed database, modern TCP/IP implementations generally come with an intelligent version of the whois utility. It is able to accept as input the name of a domain and automatically locate the appropriate registry in which that domain’s information is located. The utility is usually used as follows:

> 为了让管理员更容易在这个庞大的分布式数据库中查找域信息，现代 TCP/IP 实现通常附带智能版本的 whois 实用工具。它能够接受域名作为输入，并自动定位保存该域信息的相应注册机构。该实用工具通常按如下方式使用：

```text
whois [-h <whois-host>] <domain>
```

In this syntax, `<domain>` represents the name about which registration information is requested. The administrator can use the `-h` parameter to force the program to query a particular whois server, but again, this is usually not required. Some implementations also include other options that can be used to direct queries to particular registries.

> 在此语法中，`<domain>` 表示请求查询注册信息的域名。管理员可以使用 `-h` 参数强制程序查询特定的 whois 服务器，但同样，这通常不是必需的。某些实现还包括其他选项，可用于将查询定向到特定的注册机构。

Listing 88-5 shows the sample output of the whois command on a FreeBSD UNIX machine (I have stripped out some of the preliminary general information and legal disclaimers to shorten the listing).

> 代码清单 88-5 显示了在 FreeBSD UNIX 机器上运行 whois 命令的示例输出（为了缩短清单长度，我删除了一些前期的常规信息和法律免责声明）。

```text
%whois pcguide.com
Registrant:
The PC Guide
2080 Harwood Hill Road
Bennington, VT 05201
US
ixl@fearn.pair.com
+1.8025555555
Domain Name: PCGUIDE.COM
Administrative & Technical Contact:
Charles Kozierok
The PC Guide
2080 Harwood Hill Road
Bennington, VT 05201
US
ixl@fearn.pair.com
+1.8025555555
Domain Name Servers:
NS23.PAIR.COM
NS0.NS0.COM
Created: August 25, 1997
Modified: July 7, 2003
Expires: August 24, 2008
** Register Now at http://www.pairNIC.com/ **
```

*Listing 88-5: DNS domain registry lookup using the whois program / 代码清单 88-5：使用 whois 程序查询 DNS 域注册信息*

In this case, the registrar of the domain pcguide.com is pairNIC, the DNS registry division of pair Networks, the company I have used for web hosting for many years (since 1997, as you can see). This output is public information and lets anyone who has an interest in pcguide.com determine that I own the domain and learn how to contact me. (No, 555-5555 is not my real phone number.) It also tells them that pair Networks runs the name servers that contain domain information for my domain.

> 在本例中，域 pcguide.com 的注册商是 pairNIC，它是 pair Networks 的 DNS 注册部门，而 pair Networks 是我多年来一直使用的网页托管公司（如你所见，自 1997 年起）。此输出是公开信息，允许任何对 pcguide.com 感兴趣的人确认我拥有该域并了解如何联系我。（不，555-5555 不是我的真实电话号码。）它还告诉他们 pair Networks 运行着包含我域名信息的域名服务器。

Many operating systems, including Windows, do not come with a whois command implementation, but there are third-party programs that will support the function. In recent years, many different organizations have also set up websites that implement the whois function, which is much more convenient and user-friendly to those more accustomed to graphical user interface operating systems like Windows. Many of these sites are provided as free services by DNS registrars, so customers can check if a name they are interested in is already taken, and if so, bywhom.

> 包括 Windows 在内的许多操作系统并没有内置 whois 命令实现，但有支持该功能的第三方程序。近年来，许多不同的组织也建立了实现 whois 功能的网站，这对于更习惯于 Windows 等图形用户界面操作系统的用户来说更加方便和友好。其中许多网站是由 DNS 注册商作为免费服务提供的，以便客户检查他们感兴趣的名称是否已被占用，如果已被占用，是被谁占用的。

One drawback of some of these systems is that they usually do not have the intelligence to check all the different registries where domain name records are stored. In most cases, a whois service provided by a registrar will search for names only in the particular top-level domains in which the registrar operates. So, if the registrar deals with .COM, .ORG, and .NET, it may support whois queries only for those top-level domains. To check the registration information for domains in more obscure domains, such as some of the less common geopolitical (country code) domains, a considerable amount of searching may be required.

> 其中一些系统的一个缺点是，它们通常不具备检查存储域名记录的所有不同注册机构的智能。在大多数情况下，注册商提供的 whois 服务只会在该注册商运营的特定顶级域中搜索名称。因此，如果注册商处理 .COM、.ORG 和 .NET，它可能只支持对这些顶级域进行 whois 查询。要检查较冷门域（例如一些不太常见的国家/地区代码顶级域）的注册信息，可能需要进行相当多的搜索工作。

> **[Key Concept / 核心概念]** The TCP/IP whois utility allows registration information to be displayed for a DNS domain, such as its owner, contact information, and the date that its registration expires. The program is most commonly found on UNIX operating systems, where it is given intelligence that allows it to automatically query the correct servers to find the information for most domains. Newer Web-based whois utilities also exist, but they are usually limited to displaying information about domains in only a specific subset of top-level domains.
>
> TCP/IP whois 实用工具可用于显示 DNS 域的注册信息，例如其所有者、联系信息和注册到期日期。该程序最常见于 UNIX 操作系统上，并具有智能化功能，可自动查询正确的服务器以查找大多数域的信息。现在也存在基于 Web 的新型 whois 实用工具，但它们通常仅限于显示特定顶级域子集中的域名信息。

## TCP/IP Network Status Utility (netstat) / TCP/IP 网络状态实用工具（netstat）

Given how complex TCP/IP is, it’s actually quite amazing that most of the time, all of the different protocols, services, and programs perform their jobs both efficiently and silently. Most of us don’t even realize just how much is going on in the background, and that’s as it should be. On the other hand, when a problem does occur on a TCP/IP network, the administrator charged with fixing it needs to obtain as much information as possible about what all those bits and pieces of the suite are doing behind the scenes. The network status utility, netstat, serves this purpose.

> 考虑到 TCP/IP 是如此复杂，大多数时候所有不同的协议、服务和程序都能高效而静默地完成各自的工作，这实际上相当令人惊叹。我们大多数人甚至没有意识到后台正在发生多少事情，而本该如此。另一方面，当 TCP/IP 网络确实出现问题时，负责修复问题的管理员需要尽可能多地获取有关该协议套件的各个组件在幕后做什么的信息。网络状态实用工具 netstat 正是为此目的服务的。

The netstat program is very simple in concept, being designed for only one purpose: to show information about the operation of TCP/IP on a device. The complexity of TCP/IP, however, leads to netstat being rather elaborate itself. The program can provide a large variety of information. As usual, the options and output of netstat depend on the particular operating system type and version. It is somewhat different on UNIX and Windows machines, so I will describe each platform’s version separately.

> netstat 程序在概念上非常简单，它只为一个目的而设计：显示设备上 TCP/IP 运行的相关信息。然而，TCP/IP 的复杂性导致 netstat 本身也相当复杂。该程序可以提供种类繁多的信息。与往常一样，netstat 的选项和输出取决于特定的操作系统类型和版本。它在 UNIX 和 Windows 机器上有所不同，因此我将分别介绍每个平台的版本。

### The UNIX netstat Utility / UNIX netstat 实用工具

On most UNIX systems, the netstat utility is very full-featured, with a typical implementation including dozens of options that can be used to control what information is displayed. These options may not all be used simultaneously; rather, they are arranged into option groups, each of which presents one class of information. Within each group, one option is mandatory, and that is the one that identifies the group, and hence the general kind of information that will be displayed. Other options are also possible in each group, which are optional and modify the command to provide better control of exactly what is output. In essence, netstat is like many related utilities rolled into one.

> 在大多数 UNIX 系统上，netstat 实用工具功能非常齐全，典型实现包含数十个可用于控制显示哪些信息的选项。这些选项可能无法全部同时使用；相反，它们被组织成选项组，每个选项组呈现一类信息。在每个组中，有一个选项是必需的，它用于标识该组，从而确定将要显示的信息的一般类型。每个组中还可能有其他选项，这些选项是可选的，用于修改命令以更精确地控制输出内容。本质上，netstat 就像是许多相关实用工具合而为一。

Table 88-7 provides a simplified summary of the option groups for a typical UNIX netstat implementation, in this case FreeBSD.

> 表 88-7 简要总结了典型 UNIX netstat 实现（此处为 FreeBSD）的选项组。

![Table 88-7: Typical UNIX netstat Option Groups, Options, and Parameters / 表 88-7：典型 UNIX netstat 选项组、选项和参数](images/table_88_7.png)

Most of the options shown in the option groups in Table 88-7 are particular to those groups; for example, you cannot use `-s` when issuing the command `netstat -i`. However, there are also a number of universal options that can be used with more than one of these groups to modify the behavior of netstat variations in a consistent way. These options are described in Table 88-8.

> 表 88-7 所示选项组中的大多数选项都是特定于这些组的；例如，在发出 `netstat -i` 命令时，不能使用 `-s`。然而，还有一些通用选项可以与多个选项组一起使用，以一致的方式修改 netstat 各种形式的行为。表 88-8 对这些选项进行了说明。

![Table 88-8: Typical UNIX netstat Universal Options and Parameters / 表 88-8：典型 UNIX netstat 通用选项和参数](images/table_88_8.png)

The netstat command can produce a startling amount of output, especially if you do not restrict it with some of the options in Table 88-8. This is particularly true for netstat by itself and with the `-s` option. Listing 88-6 shows sample output from running “plain” netstat, but I have truncated the list of connections so it would not be too long (I also reformatted the listing so it would fit on the page better). Notice the last column, which shows the current state of the TCP connection (see the TCP finite state machine description in Chapter 47).

> netstat 命令会产生惊人数量的输出，尤其是当你不使用表 88-8 中的某些选项对其进行限制时。对于单独运行 netstat 以及使用 `-s` 选项时尤其如此。代码清单 88-6 显示了运行“普通”netstat 的示例输出，但我截断了连接列表以免过长（我还重新调整了清单格式，以便更好地适应页面）。请注意最后一列，它显示了 TCP 连接的当前状态（参见第 47 章中对 TCP 有限状态机的描述）。

```text
%netstat
Active Internet connections
Prot Rcv Snd Local Address Foreign Address (state)
tcp4 0 0 pcguide.com.http c-24-118-141-124.3384 ESTABLISHED
tcp4 0 827 pcguide.com.http webcacheB03a.cac.46075 ESTABLISHED
tcp4 0 0 qs36.smtp MV1-24.171.17.64.1339 ESTABLISHED
tcp4 0 0 pcguide.com.http 1Cust234.tnt1.le.1338 ESTABLISHED
tcp4 0 0 pcguide.com.http 1Cust234.tnt1.le.1337 FIN_WAIT_1
tcp4 0 84 pcguide.com.http dial81-131-97-70.2902 FIN_WAIT_1
tcp4 0 0 pcguide.com.http 216.76.14.221.9954 FIN_WAIT_2
tcp4 0 0 pcguide.com.http 216.76.14.221.9945 FIN_WAIT_2
tcp4 0 0 pcguide.com.http 1Cust234.tnt1.le.1326 TIME_WAIT
```

*Listing 88-6: Sample connections list from the UNIX netstat utility / 代码清单 88-6：UNIX netstat 实用工具的示例连接列表*

Listing 88-7 shows an example of the output of `netstat -s`. Here, I have limited the output by using `-p ip` to tell the program to show me only the statistics for IP.

> 代码清单 88-7 显示了 `netstat -s` 的输出示例。在这里，我通过使用 `-p ip` 来限制输出，告诉程序只显示 IP 的统计信息。

```text
%netstat -s -p ip
ip:
57156204 total packets received
0 bad header checksums
4 with size smaller than minimum
0 with data size < data length
0 with ip length > max ip packet size
0 with header length < data size
0 with data length < header length
0 with bad options
0 with incorrect version number
138 fragments received
6 fragments dropped (dup or out of space)
128 fragments dropped after timeout
2 packets reassembled ok
57085912 packets for this host
24736 packets for unknown/unsupported protocol
0 packets forwarded (0 packets fast forwarded)
44957 packets not forwardable
4 packets received for unknown multicast group
0 redirects sent
66183465 packets sent from this host
177 packets sent with fabricated ip header
0 output packets dropped due to no bufs, etc.
0 output packets discarded due to no route
0 output datagrams fragmented
0 fragments created
0 datagrams that can't be fragmented
0 tunneling packets that can't find gif
22 datagrams with bad address in header
```

*Listing 88-7: Sample IP statistics from the UNIX netstat utility / 代码清单 88-7：UNIX netstat 实用工具的示例 IP 统计信息*

### The Windows netstat Utility / Windows netstat 实用工具

The Windows netstat utility is quite a bit simpler than the UNIX one, because it has a lot fewer options. This is good news for those learning about the program, but not so wonderful for those who want maximum power and flexibility in using it. Like the UNIX netstat version, the Windows utility has a set of options groups that dictate the general type of information shown, and a few universal options that can be used with multiple groups. The option groups and generic options are shown in Tables 88-9 and 88-10, respectively.

> Windows 的 netstat 实用工具比 UNIX 版本简单得多，因为它的选项少了很多。对于正在学习该程序的人来说这是个好消息，但对于希望在使用时获得最大功能和灵活性的人来说就不那么理想了。与 UNIX 的 netstat 版本一样，Windows 实用工具也有一组选项组来决定所显示信息的一般类型，以及几个可与多个选项组一起使用的通用选项。选项组和通用选项分别如表 88-9 和表 88-10 所示。

![Table 88-9: Typical Windows netstat Option Groups, Options, and Parameters / 表 88-9：典型 Windows netstat 选项组、选项和参数](images/table_88_9.png)

![Table 88-10: Typical Windows netstat Universal Options and Parameters / 表 88-10：典型 Windows netstat 通用选项和参数](images/table_88_10.png)

The output from the Windows netstat program is fairly similar to that of the UNIX utility when the same or similar options are given, but the UNIX version usually provides more details. Listing 88-8 shows an example illustrating TCP/IP statistics on my home Windows XP machine, using `-p icmp` to restrict the output toICMP statistics only.

> 当给出相同或相似的选项时，Windows netstat 程序的输出与 UNIX 实用工具相当类似，但 UNIX 版本通常提供更多详细信息。代码清单 88-8 显示了一个示例，演示了我家用 Windows XP 机器上的 TCP/IP 统计信息，使用 `-p icmp` 将输出限制为仅显示 ICMP 统计信息。

```text
D:\aa>netstat -s -p icmp
ICMPv4 Statistics
Received Sent
Messages 243 248
Errors 0 0
Destination Unreachable 9 4
Time Exceeded 7 0
Parameter Problems 0 0
Source Quenches 0 0
Redirects 0 0
Echos 224 20
Echo Replies 3 224
Timestamps 0 0
Timestamp Replies 0 0
Address Masks 0 0
Address Mask Replies 0 0
```

*Listing 88-8: Sample ICMP statistics from the Windows netstat utility / 代码清单 88-8：Windows netstat 实用工具的示例 ICMP 统计信息*

Listing 88-9 shows the routing table display from netstat (which I modified slightly to fit the page). You would get similar output using the UNIX `netstat -s -p icmp` or `netstat -r` command, but with additional information.

> 代码清单 88-9 显示了 netstat 的路由表显示（我略作修改以适应页面）。在 UNIX 中使用 `netstat -s -p icmp` 或 `netstat -r` 命令会得到类似的输出，但包含更多信息。

```text
D:\aa>netstat -r
Route Table
=================================================================
Interface List
0x1 ........................... MS TCP Loopback interface
0x2 ...00 04 76 4e 75 3f ...... 3Com 10/100 Mini PCI Ethernet
=================================================================
=================================================================
Active Routes:
Network Dest Netmask Gateway Interface Met
0.0.0.0 0.0.0.0 148.64.128.1 148.64.133.73 30
127.0.0.0 255.0.0.0 127.0.0.1 127.0.0.1 1
148.64.128.0 255.255.192.0 148.64.133.73 148.64.133.73 30
148.64.133.73 255.255.255.255 127.0.0.1 127.0.0.1 30
148.64.255.255 255.255.255.255 148.64.133.73 148.64.133.73 30
224.0.0.0 240.0.0.0 148.64.133.73 148.64.133.73 30
255.255.255.255 255.255.255.255 148.64.133.73 148.64.133.73 1
Default Gateway: 148.64.128.1
=================================================================
Persistent Routes:
None
```

*Listing 88-9: Sample routing table display from the Windows netstat utility / 代码清单 88-9：Windows netstat 实用工具的示例路由表显示*

> **[Key Concept / 核心概念]** TCP/IP implementations include the netstat utility to allow information about network status to be displayed. On UNIX systems, netstat is a full-featured program with many options arranged into option groups, each of which shows a particular type of information about the operation of TCP/IP protocols. On Windows systems, netstat is somewhat more limited in function, but it still can display a considerable amount of information.
>
> TCP/IP 实现中包含 netstat 实用工具，用于显示有关网络状态的信息。在 UNIX 系统上，netstat 是一个功能齐全的程序，其许多选项被排列成多个选项组，每个组显示有关 TCP/IP 协议运行的特定类型信息。在 Windows 系统上，netstat 的功能略有限制，但仍能显示相当多的信息。

## TCP/IP Configuration Utilities (ifconfig, ipconfig, and winipcfg) / TCP/IP 配置实用工具（ifconfig、ipconfig 和 winipcfg）

A significant part of any network administrator’s job is setting up and maintaining the devices that make a TCP/IP network function, a process generally called configuration. Networked hosts consist of both hardware and software that work together to implement all the layers and functions of the protocol stack. An administrator uses hardware tools to configure physical devices, performing tasks such as installing network interface cards, connecting cables, and manipulating switches and other hardware settings. Similarly, administrators need tools to configure the software that runs TCP/IP interfaces and controls the operation of higher-layer protocols on networked hosts. UNIX administrators use the ifconfig utility. On Windows NT, 2000, and XP, the configuration tool is ipconfig. Earlier versions of Windows have the winipcfg utility.

> 任何网络管理员工作中很大一部分是设置和维护使 TCP/IP 网络正常运行的设备，这一过程通常称为配置。联网主机由共同协作以实现协议栈所有层和功能的硬件和软件组成。管理员使用硬件工具来配置物理设备，执行诸如安装网卡、连接线缆以及操作交换机和其他硬件设置等任务。同样，管理员也需要工具来配置运行 TCP/IP 接口并控制联网主机上高层协议运行的软件。UNIX 管理员使用 ifconfig 实用工具。在 Windows NT、2000 和 XP 上，配置工具是 ipconfig。早期版本的 Windows 则提供 winipcfg 实用工具。

### The ifconfig Utility for UNIX / 适用于 UNIX 的 ifconfig 实用工具

On UNIX systems, administrators use the interface configuration utility, ifconfig, to view and modify the software settings that control how TCP/IP functions on a host. It is a very powerful program that allows an administrator to set up and manage a very wide array of network settings. The implementation of ifconfig varies greatly between flavors of UNIX; while most are similar in general terms, they may have different options and syntaxes.

> 在 UNIX 系统上，管理员使用接口配置实用工具 ifconfig 来查看和修改控制 TCP/IP 在主机上如何运行的软件设置。它是一个非常强大的程序，允许管理员设置和管理非常广泛的网络设置。ifconfig 的实现在不同 UNIX 发行版之间差异很大；虽然大多数在总体上相似，但它们可能具有不同的选项和语法。

You can use the ifconfig program for a variety of purposes: to create or remove a network interface, change its settings, or simply examine the existing configuration. Thus, like the netstat utility, ifconfig is like several related programs combined into one, and how it works depends on the syntax you used to invoke it. And also like netstat, ifconfig has a number of universal options that can be applied to many of its different uses.

> 你可以将 ifconfig 程序用于多种目的：创建或删除网络接口、更改其设置，或者只是检查现有配置。因此，与 netstat 实用工具一样，ifconfig 就像是几个相关程序合而为一，其工作方式取决于你调用它时使用的语法。而且也像 netstat 一样，ifconfig 有许多通用选项，可应用于其许多不同用途。

Table 88-11 provides a simplified summary of the different functions that ifconfig can perform and the syntaxes that are used to specify each in a typical UNIX implementation (NetBSD in this case). You can use ifconfig to modify an interface’s configuration by setting any of several dozen configuration parameters, using the syntax shown in the last row of that table. Table 88-12 describes the common options and parameters that can be used for many of these different modes. I have provided a brief description of some sample parameters in Table 88-13 (see your ifconfig documentation for a complete list).

> 表 88-11 简要总结了 ifconfig 可以执行的不同功能，以及在典型 UNIX 实现（此处为 NetBSD）中用于指定每项功能的语法。你可以使用表 88-11 最后一行所示的语法，通过设置数十个配置参数中的任意参数来使用 ifconfig 修改接口配置。表 88-12 描述了可用于许多不同模式的常见选项和参数。我在表 88-13 中简要介绍了一些示例参数（完整列表请参阅你的 ifconfig 文档）。

![Table 88-11: Typical UNIX ifconfig Syntaxes, Options, and Parameters / 表 88-11：典型 UNIX ifconfig 语法、选项和参数](images/table_88_11.png)

![Table 88-12: Typical UNIX ifconfig Universal Options and Parameters / 表 88-12：典型 UNIX ifconfig 通用选项和参数](images/table_88_12.png)

![Table 88-12: Typical UNIX ifconfig Universal Options and Parameters (continued) / 表 88-12：典型 UNIX ifconfig 通用选项和参数（续）](images/table_88_12_cont.png)

![Table 88-13: Typical UNIX ifconfig Interface Configuration Parameters / 表 88-13：典型 UNIX ifconfig 接口配置参数](images/table_88_13.png)

> **[Note / 说明]** Since creating, destroying, or modifying interfaces can cause a host to stop working properly, administrative (superuser) rights are generally required on most systems in order to do anything with ifconfig other than examining the existing configuration.
>
> 由于创建、销毁或修改接口可能会导致主机停止正常工作，因此在大多数系统上，除了检查现有配置之外，使用 ifconfig 执行任何其他操作通常都需要管理员（超级用户）权限。

Listing 88-10 shows sample output of the `ifconfig -a` command on one of the UNIX machines I use regularly, showing the settings for its interfaces.

> 代码清单 88-10 显示了我经常使用的一台 UNIX 机器上 `ifconfig -a` 命令的示例输出，其中展示了其接口的设置。

```text
%ifconfig -a
fxp0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> mtu 1500
address: 00:a0:c9:8c:f4:a1
media: Ethernet autoselect (100baseTX full-duplex)
status: active
inet 166.84.1.3 netmask 0xffffffe0 broadcast 166.84.1.31
inet alias 166.84.1.13 netmask 0xffffffff broadcast 166.84.1.13
lo0: flags=8009<UP,LOOPBACK,MULTICAST> mtu 33228
inet 127.0.0.1 netmask 0xff000000
```

*Listing 88-10: Sample output of the UNIX ifconfig -a command / 代码清单 88-10：UNIX `ifconfig -a` 命令的示例输出*

### The ipconfig for Windows NT, 2000, and XP / 适用于 Windows NT、2000 和 XP 的 ipconfig

Windows takes a somewhat different approach to network configuration than UNIX. As described in the previous section, you can use the UNIX ifconfig program both to view and modify a wide range of configuration parameters. In Windows, however, most setup and parameter modification is done using the Windows Control Panel. Windows does include a utility that is somewhat similar to UNIX’s ifconfig, but it has far less functionality and is used mainly to inspect the existing configuration, not change it. It also allows an administrator to easily perform a few simple functions on a host.

> Windows 采用的网络配置方法与 UNIX 有所不同。如上一节所述，你可以使用 UNIX 的 ifconfig 程序查看和修改各种配置参数。然而，在 Windows 中，大多数设置和参数修改都是通过 Windows 控制面板完成的。Windows 确实包含一个与 UNIX 的 ifconfig 有些相似的实用工具，但它的功能要少得多，主要用于检查现有配置，而不是更改配置。它还允许管理员在主机上轻松执行几个简单功能。

On Windows NT, 2000, and XP, the equivalent of ifconfig is a command-line utility called ipconfig. Like ifconfig, the Windows utility is controlled using options that are supplied to the program. However, because it is so much simpler than ifconfig, there are only a few options, as summarized in Table 88-14.

> 在 Windows NT、2000 和 XP 上，相当于 ifconfig 的工具是一个名为 ipconfig 的命令行实用工具。与 ifconfig 一样，该 Windows 实用工具通过提供给程序的选项进行控制。然而，由于它比 ifconfig 简单得多，因此只有少数几个选项，如表 88-14 所示。

![Table 88-14: Typical Windows ipconfig Options and Parameters / 表 88-14：典型 Windows ipconfig 选项和参数](images/table_88_14.png)

As mentioned earlier, ipconfig is most often used to just examine the existing configuration. You can see from the list of options in Table 88-14 that most of the other uses of ipconfig are related to controlling the operation of protocols such as DNS and the Dynamic Host Configuration Protocol (DHCP), rather than configuring a host. One common use of ipconfig is to force a host to seek out a new DHCP lease, which can be done using `ipconfig /release` followed by `ipconfig /renew`.

> 如前所述，ipconfig 最常用于仅检查现有配置。从表 88-14 的选项列表中可以看出，ipconfig 的大多数其他用途都与控制 DNS 和动态主机配置协议（DHCP）等协议的运行有关，而不是配置主机。ipconfig 的一个常见用途是强制主机获取新的 DHCP 租约，这可以通过先执行 `ipconfig /release` 再执行 `ipconfig /renew` 来完成。

Listing 88-11 shows an example of the output from using the ipconfig command without any options. For detailed information on interfaces, you can use the `/all` option, as shown in the example in Listing 88-12 (which I’ve modified slightly so it is easier to read).

> 代码清单 88-11 显示了不带任何选项使用 ipconfig 命令的输出示例。要获取有关接口的详细信息，可以使用 `/all` 选项，如代码清单 88-12 中的示例所示（我略作修改以便于阅读）。

```text
D:\aa>ipconfig
Windows IP Configuration
Ethernet adapter Local Area Connection 2:
Connection-specific DNS Suffix . :
IP Address. . . . . . . . . . . . : 148.64.133.73
Subnet Mask . . . . . . . . . . . : 255.255.192.0
Default Gateway . . . . . . . . . : 148.64.128.1
```

*Listing 88-11: Simplified configuration information from the Windows ipconfig utility / 代码清单 88-11：Windows ipconfig 实用工具的简化配置信息*

```text
D:\aa>ipconfig /all
Windows IP Configuration
Host Name . . . . . . . . . . . . : ixl
Primary Dns Suffix . . . . . . . :
Node Type . . . . . . . . . . . . : Hybrid
IP Routing Enabled. . . . . . . . : No
WINS Proxy Enabled. . . . . . . . : No
Ethernet adapter Local Area Connection 2:
Connection-specific DNS Suffix . :
Description . . . . . . . . . . . : 3Com PCI Ethernet Adapter
Physical Address. . . . . . . . . : 00-04-76-4E-75-3F
Dhcp Enabled. . . . . . . . . . . : Yes
Autoconfiguration Enabled . . . . : Yes
IP Address. . . . . . . . . . . . : 148.64.133.73
Subnet Mask . . . . . . . . . . . : 255.255.192.0
Default Gateway . . . . . . . . . : 148.64.128.1
DHCP Server . . . . . . . . . . . : 148.64.128.1
DNS Servers . . . . . . . . . . . : 148.78.249.200
148.78.249.201
Lease Obtained. . . . . . . . . . : April 19, 2003 11:51:37 AM
Lease Expires . . . . . . . . . . : April 19, 2003 12:21:37 PM
```

*Listing 88-12: Detailed configuration information from the Windows ipconfig utility / 代码清单 88-12：Windows ipconfig 实用工具的详细配置信息*

### The winipcfg Utility for Windows 95, 98, and Me / 适用于 Windows 95、98 和 Me 的 winipcfg 实用工具

Windows 95, 98, and Me have a graphical tool called winipcfg, instead of the ipconfig command-line utility. This program allows you to examine the configuration parameters in much the same way as ipconfig, and also to release and renew DHCP leases, but it does not support the other options of ipconfig (such as displaying the host’s DNS cache). An example of the main winipcfg screen is shown in Figure 88-2.

> Windows 95、98 和 Me 提供了一个名为 winipcfg 的图形化工具，而不是 ipconfig 命令行实用工具。该程序允许你以与 ipconfig 非常相似的方式检查配置参数，还可以释放和续订 DHCP 租约，但它不支持 ipconfig 的其他选项（例如显示主机的 DNS 缓存）。图 88-2 显示了 winipcfg 主界面的示例。

> **[Key Concept / 核心概念]** On UNIX systems, the ifconfig utility can be used to display or modify a large number of TCP/IP configuration settings. Windows systems provide either the command-line utility ipconfig or the graphical tool winipcfg. Both let an administrator see basic TCP/IP configuration information for a host and allow tasks to be performed such as renewing a DHCP lease, but they are otherwise quite limited compared with the UNIX ifconfig program.
>
> 在 UNIX 系统上，ifconfig 实用工具可用于显示或修改大量 TCP/IP 配置设置。Windows 系统提供命令行实用工具 ipconfig 或图形化工具 winipcfg。两者都让管理员可以查看主机的基本 TCP/IP 配置信息，并允许执行诸如续订 DHCP 租约之类的任务，但除此之外，与 UNIX 的 ifconfig 程序相比，它们的功能相当有限。

![Figure 88-2: Windows 95/98/Me winipcfg utility / 图 88-2：Windows 95/98/Me winipcfg 实用工具](images/fig_88_2.png)

*Figure 88-2: Windows 95/98/Me winipcfg utility. The winipcfg utility can be used in older, consumer-oriented versions of Windows to check the configuration of a host and release/renew DHCP leases. / 图 88-2：Windows 95/98/Me winipcfg 实用工具。winipcfg 实用工具可用于面向消费者的较旧版本 Windows 中，用于检查主机配置以及释放/续订 DHCP 租约。*

## Miscellaneous TCP/IP Troubleshooting Protocols / 其他 TCP/IP 故障排除协议

As soon as you set up a network, it will very quickly develop problems that you will need to address. Recognizing that the complexity of TCP/IP internetworks would make diagnosing certain problems difficult, the suite’s architects defined a number of miscellaneous utility protocols that can be helpful in testing and troubleshooting networks. Despite having been around for more than 20 years, these protocols are somewhat obscure and get little attention. However, even though they are no longer implemented on many systems, I feel they are worth a quick look.

> 一旦你建立了一个网络，它很快就会出现需要解决的问题。考虑到 TCP/IP 互联网络的复杂性会使某些问题的诊断变得困难，该协议套件的设计者定义了一些有助于测试和排除网络故障的其他实用协议。尽管这些协议已经存在了 20 多年，但它们相对冷门，很少受到关注。不过，即使它们不再在许多系统上实现，我仍然认为值得快速了解一下。

These simple protocols are designed to be implemented as services that run on TCP/IP servers. Each listens for requests on a dedicated well-known port number and then responds with a particular type of information. These protocols can be used with both TCP and UDP, enabling each transport protocol to be tested. In the case of UDP, the server counts each UDP datagram sent to it as a request and sends a response to it. When used with TCP, a connection is first established by the client to the server. In some of the protocols, this connection is then used to send data continuously between the client and server; in others, the establishment of the connection is considered an implied request to the server, which will immediately send a response and then close the connection.

> 这些简单的协议被设计为作为运行在 TCP/IP 服务器上的服务来实现。每个协议都在专用的熟知端口号上侦听请求，然后以特定类型的信息进行响应。这些协议可以同时与 TCP 和 UDP 一起使用，从而能够测试每种传输协议。在 UDP 的情况下，服务器将发送给它的每个 UDP 数据报计为一个请求，并向其发送响应。当与 TCP 一起使用时，客户端首先与服务器建立连接。在其中某些协议中，此连接随后用于在客户端和服务器之间连续发送数据；而在另一些协议中，建立连接本身就被视为向服务器发出的隐式请求，服务器会立即发送响应，然后关闭连接。

Table 88-15 provides a brief description of each of these troubleshooting protocols under both UDP and TCP. I have shown for each the port number that the service uses and also the RFC that defines it.

> 表 88-15 简要描述了这些故障排除协议在 UDP 和 TCP 下的各自行为。我为每个协议列出了该服务使用的端口号以及定义它的 RFC。

![Table 88-15: Miscellaneous TCP/IP Troubleshooting Protocols / 表 88-15：其他 TCP/IP 故障排除协议](images/table_88_15.png)
