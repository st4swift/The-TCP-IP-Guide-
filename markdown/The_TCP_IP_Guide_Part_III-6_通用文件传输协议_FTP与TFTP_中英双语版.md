# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第六部分：TCP/IP 通用文件传输协议（FTP 与 TFTP）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-6: TCP/IP General File Transfer Protocols (FTP & TFTP) — Chapters 72–73 (pp. 1242–1289)

## Table of Contents / 目录

- [Part III-6: TCP/IP General File Transfer Protocols / 第 III-6 部分：TCP/IP 通用文件传输协议](#part-iii-6-tcpip-general-file-transfer-protocols-第-iii-6-部分tcpip-通用文件传输协议)
- [Chapter 72: File Transfer Protocol (FTP) / 第 72 章：文件传输协议（FTP）](#chapter-72-file-transfer-protocol-ftp-第-72-章文件传输协议ftp)
  - [FTP Overview, History, and Standards / FTP 概述、历史与标准](#ftp-overview-history-and-standards-ftp-概述历史与标准)
    - [FTP Development and Standardization / FTP 的发展与标准化](#ftp-development-and-standardization-ftp-的发展与标准化)
    - [Overview of FTP Operation / FTP 运行概述](#overview-of-ftp-operation-ftp-运行概述)
  - [FTP Operational Model, Protocol Components, and Key Terminology / FTP 运行模型、协议组件与关键术语](#ftp-operational-model-protocol-components-and-key-terminology-ftp-运行模型协议组件与关键术语)
    - [The Server-FTP Process and User-FTP Process / Server-FTP 进程与 User-FTP 进程](#the-server-ftp-process-and-user-ftp-process-server-ftp-进程与-user-ftp-进程)
    - [FTP Control Connection and Data Connection / FTP 控制连接与数据连接](#ftp-control-connection-and-data-connection-ftp-控制连接与数据连接)
    - [FTP Process Components and Terminology / FTP 进程组件与术语](#ftp-process-components-and-terminology-ftp-进程组件与术语)
      - [Server-FTP Process Components / Server-FTP 进程组件](#server-ftp-process-components-server-ftp-进程组件)
      - [User-FTP Process Components / User-FTP 进程组件](#user-ftp-process-components-user-ftp-进程组件)
    - [Third-Party File Transfer (Proxy FTP) / 第三方文件传输（代理 FTP）](#third-party-file-transfer-proxy-ftp-第三方文件传输代理-ftp)
  - [FTP Control Connection Establishment, User Authentication, and Anonymous FTP Access / FTP 控制连接建立、用户身份验证与匿名 FTP 访问](#ftp-control-connection-establishment-user-authentication-and-anonymous-ftp-access-ftp-控制连接建立用户身份验证与匿名-ftp-访问)
    - [FTP Login Sequence and Authentication / FTP 登录序列与身份验证](#ftp-login-sequence-and-authentication-ftp-登录序列与身份验证)
    - [FTP Security Extensions / FTP 安全扩展](#ftp-security-extensions-ftp-安全扩展)
    - [Anonymous FTP / 匿名 FTP](#anonymous-ftp-匿名-ftp)
  - [FTP Data Connection Management / FTP 数据连接管理](#ftp-data-connection-management-ftp-数据连接管理)
    - [Normal (Active) Data Connections / 普通（主动）数据连接](#normal-active-data-connections-普通主动数据连接)
    - [Passive Data Connections / 被动数据连接](#passive-data-connections-被动数据连接)
    - [Efficiency and Security Issues Related to the Connection Methods / 与连接方法相关的效率与安全问题](#efficiency-and-security-issues-related-to-the-connection-methods-与连接方法相关的效率与安全问题)
  - [FTP General Data Communication and Transmission Modes / FTP 通用数据通信与传输模式](#ftp-general-data-communication-and-transmission-modes-ftp-通用数据通信与传输模式)
    - [Stream Mode / 流模式](#stream-mode-流模式)
    - [Block Mode / 块模式](#block-mode-块模式)
    - [Compressed Mode / 压缩模式](#compressed-mode-压缩模式)
  - [FTP Data Representation: Data Types, Format Control, and Data Structures / FTP 数据表示：数据类型、格式控制与数据结构](#ftp-data-representation-data-types-format-control-and-data-structures-ftp-数据表示数据类型格式控制与数据结构)
    - [FTP Data Types / FTP 数据类型](#ftp-data-types-ftp-数据类型)
    - [ASCII Data Type Line-Delimiting Issues / ASCII 数据类型的行分隔问题](#ascii-data-type-line-delimiting-issues-ascii-数据类型的行分隔问题)
    - [FTP Format Control / FTP 格式控制](#ftp-format-control-ftp-格式控制)
    - [FTP Data Structures / FTP 数据结构](#ftp-data-structures-ftp-数据结构)
  - [FTP Internal Command Groups and Protocol Commands / FTP 内部命令组与协议命令](#ftp-internal-command-groups-and-protocol-commands-ftp-内部命令组与协议命令)
    - [FTP Command Groups and Commands / FTP 命令组与命令](#ftp-command-groups-and-commands-ftp-命令组与命令)
  - [FTP Replies / FTP 响应](#ftp-replies-ftp-响应)
    - [Advantages of Using Both Text and Numeric Replies / 同时使用文本与数字响应的优势](#advantages-of-using-both-text-and-numeric-replies-同时使用文本与数字响应的优势)
    - [Reply Code Structure and Digit Interpretation / 响应码结构与各位数字含义](#reply-code-structure-and-digit-interpretation-响应码结构与各位数字含义)
    - [FTP Multiple-Line Text Replies / FTP 多行文本响应](#ftp-multiple-line-text-replies-ftp-多行文本响应)
  - [FTP User Interface and User Commands / FTP 用户界面与用户命令](#ftp-user-interface-and-user-commands-ftp-用户界面与用户命令)
    - [Command-Line and Graphical FTP Interfaces / 命令行与图形化 FTP 界面](#command-line-and-graphical-ftp-interfaces-命令行与图形化-ftp-界面)
    - [Typical FTP User Commands / 典型 FTP 用户命令](#typical-ftp-user-commands-典型-ftp-用户命令)
  - [Sample FTP Session / FTP 会话示例](#sample-ftp-session-ftp-会话示例)
- [Chapter 73: Trivial File Transfer Protocol (TFTP) / 第 73 章：简单文件传输协议（TFTP）](#chapter-73-trivial-file-transfer-protocol-tftp-第-73-章简单文件传输协议tftp)
  - [TFTP Overview, History, and Standards / TFTP 概述、历史与标准](#tftp-overview-history-and-standards-tftp-概述历史与标准)
    - [Why TFTP Was Needed / 为何需要 TFTP](#why-tftp-was-needed-为何需要-tftp)
    - [Comparing FTP and TFTP / 比较 FTP 与 TFTP](#comparing-ftp-and-tftp-比较-ftp-与-tftp)
    - [Overview of TFTP Operation / TFTP 运行机制概述](#overview-of-tftp-operation-tftp-运行机制概述)
  - [TFTP General Operation, Connection Establishment, and Client/Server Communication / TFTP 总体运行、连接建立与客户端/服务器通信](#tftp-general-operation-connection-establishment-and-clientserver-communication-tftp-总体运行连接建立与客户端服务器通信)
    - [Connection Establishment and Identification / 连接建立与标识](#connection-establishment-and-identification-连接建立与标识)
    - [Lock-Step Client/Server Messaging / 锁定步调的客户端/服务器报文交换](#lock-step-clientserver-messaging-锁定步调的客户端服务器报文交换)
    - [Difficulties with TFTP’s Simplified Messaging Mechanism / TFTP 简化报文机制的问题](#difficulties-with-tftps-simplified-messaging-mechanism-tftp-简化报文机制的问题)
  - [TFTP Detailed Operation and Messaging / TFTP 详细运行与报文机制](#tftp-detailed-operation-and-messaging-tftp-详细运行与报文机制)
    - [Initial Message Exchange / 初始报文交换](#initial-message-exchange-初始报文交换)
    - [Data Block Numbering / 数据块编号](#data-block-numbering-数据块编号)
    - [TFTP Read Process Steps / TFTP 读取流程步骤](#tftp-read-process-steps-tftp-读取流程步骤)
    - [TFTP Write Process Steps / TFTP 写入流程步骤](#tftp-write-process-steps-tftp-写入流程步骤)
  - [TFTP Options and Option Negotiation / TFTP 选项与选项协商](#tftp-options-and-option-negotiation-tftp-选项与选项协商)
    - [TFTP Option Negotiation Process / TFTP 选项协商过程](#tftp-option-negotiation-process-tftp-选项协商过程)
    - [TFTP Options / TFTP 选项](#tftp-options-tftp-选项)
  - [TFTP Message Formats / TFTP 报文格式](#tftp-message-formats-tftp-报文格式)
    - [Read Request and Write Request Messages / 读请求与写请求报文](#read-request-and-write-request-messages-读请求与写请求报文)
    - [Data Messages / 数据报文](#data-messages-数据报文)
    - [Acknowledgment Messages / 确认报文](#acknowledgment-messages-确认报文)
    - [Error Messages / 错误报文](#error-messages-错误报文)
    - [Option Acknowledgment Messages / 选项确认报文](#option-acknowledgment-messages-选项确认报文)

### List of Figures / 插图目录

- Figure 72-1: FTP operational model / 图 72-1：FTP 运行模型
- Figure 72-2: FTP connection establishment and user authentication / 图 72-2：FTP 连接建立与用户身份验证
- Figure 72-3: FTP active data connection / 图 72-3：FTP 主动数据连接
- Figure 72-4: FTP passive data connection / 图 72-4：FTP 被动数据连接
- Figure 72-5: FTP reply code format / 图 72-5：FTP 响应码格式
- Figure 73-1: TFTP read process / 图 73-1：TFTP 读取流程
- Figure 73-2: TFTP write process / 图 73-2：TFTP 写入流程
- Figure 73-3: TFTP read process with option negotiation / 图 73-3：带选项协商的 TFTP 读取流程
- Figure 73-4: TFTP RRQ/WRQ message format / 图 73-4：TFTP RRQ/WRQ 报文格式
- Figure 73-5: TFTP data message format / 图 73-5：TFTP 数据报文格式
- Figure 73-6: TFTP acknowledgment message format / 图 73-6：TFTP 确认报文格式
- Figure 73-7: TFTP error message format / 图 73-7：TFTP 错误报文格式
- Figure 73-8: TFTP OACK message format / 图 73-8：TFTP OACK 报文格式

---
# Part III-6: TCP/IP General File Transfer Protocols / 第 III-6 部分：TCP/IP 通用文件传输协议

File and message transfer protocols represent the most basic type of network communication: the simple movement of blocks of data. Of the many file and message transfer methods, the most fundamental application is what I call general file transfer. General file transfer protocols perform one main function: allowing files to be copied from one computer to another. Since file transfer protocols move files from place to place without much consideration of their contents, they are relatively unsophisticated compared with certain message-processing applications. However, the idea of being able to move files around is so important that general file transfer protocols were one of the very first applications in internetworking. While many people now use electronic mail or web browsers to perform the functions formerly performed exclusively using general file transfer, these older protocols are still very important and widely used, and important to understand.

> 文件和消息传输协议代表了最基本的网络通信类型：简单地移动数据块。在众多文件和消息传输方法中，最基础的应用就是我所说的通用文件传输。通用文件传输协议执行一项主要功能：允许将文件从一台计算机复制到另一台计算机。由于文件传输协议在各地之间移动文件时不太考虑其内容，因此与某些消息处理应用相比，它们相对简单。然而，能够四处移动文件的想法非常重要，以至于通用文件传输协议成为了网络互联中最早的应用之一。尽管现在许多人使用电子邮件或 Web 浏览器来执行以前完全由通用文件传输完成的功能，但这些较早的协议仍然非常重要且被广泛使用，因此理解它们也很重要。

This part covers the two TCP/IP general file transfer protocols: the File Transfer Protocol (FTP) and the Trivial File Transfer Protocol (TFTP). Each is described in its own chapter.

> 本部分介绍两种 TCP/IP 通用文件传输协议：文件传输协议（FTP）和简单文件传输协议（TFTP）。每种协议都在各自的章节中进行了说明。

The relationship between FTP and TFTP is similar to that of the two transport protocols, the Transmission Control Protocol (TCP) and the User Datagram Protocol (UDP) at layer 4 (discussed in Part II-8). FTP is full-featured, session-oriented, and somewhat complex. It is the more often used of the two protocols, providing a full command interface and taking advantage of the reliability and stream-transfer functions of TCP, over which it runs. TFTP, like the UDP it uses at the transport layer, is a stripped-down version of FTP. It has far fewer commands and capabilities than FTP, but it is ideal for cases where simplicity and small software program size are important, such as in the case of embedded software in devices.

> FTP 与 TFTP 之间的关系类似于第 4 层的两种传输协议——传输控制协议（TCP）和用户数据报协议（UDP）（在第 II-8 部分中讨论）。FTP 功能齐全、面向会话，且略显复杂。它是这两种协议中更常用的一种，提供完整的命令接口，并利用其底层运行的 TCP 的可靠性和流传输功能。TFTP 就像它在传输层使用的 UDP 一样，是 FTP 的精简版本。它的命令和功能远少于 FTP，但在注重简单性和小型软件程序体积的场景中（例如设备中的嵌入式软件），它是理想的选择。

# Chapter 72: File Transfer Protocol (FTP) / 第 72 章：文件传输协议（FTP）

The primary general file transfer protocol in the TCP/IP suite shows its generality directly through its unqualified name: the File Transfer Protocol (FTP). FTP is one of the most widely used application protocols in the world. It was designed to allow the efficient transfer of files between any two devices on a TCP/IP internetwork. It automatically takes care of the details of how files are moved, provides a rich command syntax to allow various supporting file operations to be performed (such as navigating the directory structure and deleting files), and operates using the Transmission Control Protocol (TCP) transport service for reliability.

> TCP/IP 协议族中最主要的通用文件传输协议，直接通过其不加限定的名称展现了它的通用性：文件传输协议（File Transfer Protocol，FTP）。FTP 是世界上使用最广泛的应用协议之一。它的设计目的是允许在 TCP/IP 互连网络上的任意两台设备之间高效地传输文件。它自动处理文件移动的细节，提供丰富的命令语法以支持执行各种辅助文件操作（如浏览目录结构和删除文件），并利用传输控制协议（TCP）传输服务来保证可靠性。

In this chapter, I describe in detail the operation of FTP. I begin with an overview of FTP, a discussion of its long history, and the standards that define it. I then explain the key concepts related to FTP and how it functions. This includes a description of the FTP operational model and a look at how FTP control connections are established, how and when normal and passive data connections are used, and FTP’s transmission modes and data representation methods. I then move on to the details of FTP commands and how they work, including a discussion of FTP command groups, reply codes, and user commands. Finally, I provide a sample illustration of a user FTP session showing the internal commands used for each action.

> 在本章中，我将详细描述 FTP 的运行机制。我首先概述 FTP、讨论其悠久历史以及定义它的标准。接着，我解释与 FTP 及其工作方式相关的关键概念，包括描述 FTP 运行模型、探讨如何建立 FTP 控制连接、何时以及如何使用普通（主动）和被动数据连接，以及 FTP 的传输模式和数据表示方法。然后，我进一步介绍 FTP 命令及其工作细节，包括讨论 FTP 命令组、响应代码和用户命令。最后，我提供一个用户 FTP 会话示例，展示每个操作所使用的内部命令。

## FTP Overview, History, and Standards / FTP 概述、历史与标准

The TCP/IP protocol suite as we know it today was developed in the late 1970s and early 1980s, with the watershed event probably the publishing of the version 4 standards of IP and TCP in 1980. Modern TCP/IP was the result of experimentation and development work that had been underway since the 1960s. This work included both the design and implementation of the protocols that would implement internetworks and also the creation of the first networking applications to allow users to perform different tasks.

> 我们今天所熟知的 TCP/IP 协议族是在 20 世纪 70 年代末和 80 年代初发展起来的，其分水岭事件可能是 1980 年 IP 和 TCP 第 4 版标准的发布。现代 TCP/IP 是自 20 世纪 60 年代以来一直在进行的实验和开发工作的成果。这项工作既包括设计和实现用于构建互连网络的协议，也包括创建首批允许用户执行不同任务的网络应用。

### FTP Development and Standardization / FTP 的发展与标准化

The developers of early applications conceptually divided methods of network use into two categories: direct and indirect. Direct network applications let a user access a remote host and use it as if it were local, creating the illusion that the remote network doesn’t even exist (or at least, minimizing the importance of distance). Indirect network use meant getting resources from a remote host and using them on the local system, and then transferring them back. These two methods of use became the models for the first two formalized TCP/IP networking applications: Telnet for direct access (see Chapter 87) and the FTP for indirect network use.

> 早期应用的开发者从概念上将网络的使用方式分为两类：直接和间接。直接网络应用让用户访问远程主机并像使用本地主机一样使用它，营造出远程网络仿佛根本不存在的错觉（或者至少将距离的重要性降到最低）。间接网络使用意味着从远程主机获取资源并在本地系统上使用，然后再将其传回。这两种使用方式成为了最早的两个正式 TCP/IP 网络应用的模型：用于直接访问的 Telnet（见第 87 章）和用于间接网络使用的 FTP。

The first FTP standard was RFC 114, published in April 1971, before TCP and IP even existed. This standard defined the basic commands of the protocol and the formal means by which devices communicate using it. At this time, the predecessor of TCP (called the Network Control Protocol or NCP) was used for conveying network traffic. There was no Internet back then. Its precursor, the ARPAnet, was tiny, consisting of only a small group of development computers.

> 第一个 FTP 标准是 1971 年 4 月发布的 RFC 114，当时 TCP 和 IP 甚至还不存在。该标准定义了协议的基本命令以及设备使用该协议进行通信的正式方法。当时，使用的是 TCP 的前身（称为网络控制协议，即 NCP）来传送网络流量。那时还没有互联网。它的前身 ARPAnet 规模很小，仅由一小群开发计算机组成。

A number of subsequent RFCs refined the operation of this early version of FTP, with revisions published as RFC 172 in June 1971 and RFC 265 in November 1971. The first major revision was RFC 354, published in July 1972, which for the first time contained a description of the overall communication model used by modern TCP and details on many of the current features of the protocol. In subsequent months, many additional RFCs were published that defined features for FTP or raised issues with it. In RFC 542, published in August 1973, the FTP specification looks remarkably similar to the one we use today, more than three decades later, except that it was still defined to run over NCP.

> 随后的多个 RFC 完善了这一早期版本 FTP 的操作，包括 1971 年 6 月发布的 RFC 172 和 1971 年 11 月发布的 RFC 265。第一次重大修订是 1972 年 7 月发布的 RFC 354，它首次包含了现代 TCP 所使用的整体通信模型的描述以及该协议许多现有特性的细节。在接下来的几个月里，又发布了许多额外的 RFC，用于定义 FTP 的功能或提出相关问题。在 1973 年 8 月发布的 RFC 542 中，FTP 规范看起来已经与三十多年后我们今天使用的规范非常相似，只是它当时仍被定义为在 NCP 之上运行。

After a number of subsequent RFCs that defined and discussed changes, the formal standard for modern FTP was published in RFC 765, “File Transfer Protocol Specification,” in June 1980. This was the first standard to define FTP operation over modern TCP/IP and was created at around the same time as the other primary defining standards for TCP/IP.

> 经过一系列定义和讨论变更的后续 RFC 之后，现代 FTP 的正式标准于 1980 年 6 月在 RFC 765《文件传输协议规范》（File Transfer Protocol Specification）中发布。这是第一个定义在现代 TCP/IP 之上运行 FTP 的标准，大约与 TCP/IP 的其他主要定义标准同时创建。

RFC 959, “File Transfer Protocol (FTP),” was published in October 1985 and made some revisions to RFC 765, including the addition of several new commands, and it is now the base specification for FTP. Since that time, a number of other standards have been published that define extensions to FTP, better security measures, and other features.

> 1985 年 10 月发布的 RFC 959《文件传输协议（FTP）》对 RFC 765 进行了一些修订，包括添加了几条新命令，它现在是 FTP 的基础规范。从那时起，又发布了许多其他标准，用于定义 FTP 的扩展、更好的安全措施以及其他功能。

### Overview of FTP Operation / FTP 运行概述

FTP was created with the overall goal of allowing indirect use of computers on a network by making it easy for users to move files from one place to another. Like most TCP/IP protocols, FTP is based on a client/server model, with an FTP client on a user machine creating a connection to an FTP server to send and retrieve files to and from the server. The main objectives of FTP were to make file transfer simple and to shield the user from implementation details of how the files are actually moved from one place to another. To this end, FTP is designed to deal automatically with many of the issues that can potentially arise due to format differences in files stored on differing systems.

> 创建 FTP 的总体目标是通过让用户能够轻松地将文件从一个地方移动到另一个地方，从而实现对网络上计算机的间接使用。与大多数 TCP/IP 协议一样，FTP 基于客户端/服务器模型，用户机器上的 FTP 客户端创建到 FTP 服务器的连接，以便向服务器发送文件和从服务器检索文件。FTP 的主要目标是简化文件传输，并向用户屏蔽文件实际如何在不同地点之间移动的实现细节。为此，FTP 被设计为能够自动处理由于不同系统上存储的文件格式差异而可能出现的许多问题。

To ensure that files are sent and received without loss of data that could corrupt them, FTP uses the reliable TCP at the transport layer. An authentication system is used to ensure that only authorized clients are allowed to access a server. At the same time, a feature sometimes called anonymous FTP allows an organization that wishes it to set up a general information server to provide files to anyone who might want to retrieve them.

> 为了确保文件在发送和接收过程中不会因数据丢失而损坏，FTP 在传输层使用可靠的 TCP。身份验证系统用于确保只有经过授权的客户端才被允许访问服务器。同时，一项有时被称为匿名 FTP（anonymous FTP）的功能允许有此需求的组织建立一个通用信息服务器，向任何想要检索文件的人提供文件。

After a TCP connection is established, an FTP control connection is created. Internal FTP commands are passed over this logical connection based on formatting rules established by the Telnet Protocol. Each command sent by the client receives a reply from the server to indicate whether it succeeded or failed. A data connection is established for each individual data transfer to be performed. FTP supports normal and passive data connections, allowing either the server or client to initiate the data connection. Multiple data types and file types are supported to allow flexibility for various types of transfers.

> 在 TCP 连接建立后，会创建一个 FTP 控制连接。内部 FTP 命令根据 Telnet 协议建立的格式规则在此逻辑连接上传输。客户端发送的每条命令都会收到来自服务器的响应，以指示该命令是成功还是失败。对于每次要执行的数据传输，都会建立一个数据连接。FTP 支持普通（主动）和被动数据连接，允许由服务器或客户端发起数据连接。它还支持多种数据类型和文件类型，以便为各种类型的传输提供灵活性。

The interface between an FTP user and the protocol is provided in the form of a set of interactive user commands. After establishing a connection and completing authentication, two basic commands can be used to send or receive files. Additional support commands are provided to manage the FTP connection as well as to perform support functions such as listing the contents of a directory or deleting or renaming files. In recent years, graphical implementations of FTP have been created to allow users to transfer files using mouse clicks instead of having to memorize commands. Also, other applications can use FTP directly to move files from one place to another.

> FTP 用户与协议之间的接口以一组交互式用户命令的形式提供。在建立连接并完成身份验证后，可以使用两条基本命令来发送或接收文件。还提供了额外的辅助命令来管理 FTP 连接，并执行诸如列出目录内容、删除或重命名文件等辅助功能。近年来，人们创建了 FTP 的图形化实现，允许用户通过鼠标点击来传输文件，而无需记忆命令。此外，其他应用程序也可以直接使用 FTP 将文件从一个地方移动到另一个地方。

> **[Key Concept / 核心概念]** The most important general file transfer protocol in TCP/IP is the simply named File Transfer Protocol (FTP). The need to be able to move files of any type between machines is so fundamental that FTP’s history goes back more than 30 years. FTP runs over TCP to ensure that files are transferred reliably with no data loss. The protocol uses a set of FTP commands sent from an FTP client to an FTP server to perform file-transfer operations; the FTP server sends to the client FTP replies that indicate the success or failure of commands.
>
> TCP/IP 中最重要的通用文件传输协议就是名称简朴的文件传输协议（FTP）。在机器之间移动任何类型文件的需求非常基本，因此 FTP 的历史可以追溯到 30 多年前。FTP 运行在 TCP 之上，以确保文件可靠传输且没有数据丢失。该协议使用一组从 FTP 客户端发送到 FTP 服务器的 FTP 命令来执行文件传输操作；FTP 服务器则向客户端发送指示命令成功或失败的 FTP 响应。

## FTP Operational Model, Protocol Components, and Key Terminology / FTP 运行模型、协议组件与关键术语

The standards that define FTP describe its overall operation using a simple conceptual tool called the FTP model. This model defines the roles of the devices that participate in a file transfer and the two communication channels that are established between them. It also describes the components of FTP that manage these channels and defines the terminology used for the components. This makes it an ideal place for us to see how FTP works in broad terms.

> 定义 FTP 的标准使用一个名为 FTP 模型的简单概念工具来描述其整体运行方式。该模型定义了参与文件传输的设备的角色，以及它们之间建立的两个通信通道。它还描述了管理这些通道的 FTP 组件，并定义了用于这些组件的术语。这使其成为我们从宏观上了解 FTP 工作原理的理想切入点。

### The Server-FTP Process and User-FTP Process / Server-FTP 进程与 User-FTP 进程

FTP is a classic client/server protocol, as mentioned earlier. However, the client is not called by that name, but rather is called the user. The name comes from the fact that the human user that issues FTP commands works on the client machine. The full set of FTP software operating on a device is called a process. The FTP software on the server is called the server-FTP process, while the software on the client is the user-FTP process.

> 如前所述，FTP 是一种经典的客户端/服务器协议。然而，客户端在协议中并不被称为“客户端”，而是被称为“用户”（user）。这一名称源于发出 FTP 命令的人类用户在客户端机器上工作这一事实。在设备上运行的整套 FTP 软件被称为一个“进程”（process）。服务器上的 FTP 软件称为 server-FTP 进程，而客户端上的软件则称为 user-FTP 进程。

> **[Key Concept / 核心概念]** The FTP client is sometimes called the user device, since the human user interacts with the client directly. The FTP client software is called the user-FTP process; the FTP server software is the server-FTP process.
>
> FTP 客户端有时被称为用户设备，因为人类用户直接与客户端交互。FTP 客户端软件称为 user-FTP 进程；FTP 服务器软件称为 server-FTP 进程。

### FTP Control Connection and Data Connection / FTP 控制连接与数据连接

A critical concept in understanding FTP is that, although it uses TCP like many other applications, it does not use just one TCP connection for all communication the way most protocols do. Instead, the FTP model is designed around two logical channels of communication between the server and user FTP processes:

> 理解 FTP 的一个关键概念是，尽管它像许多其他应用一样使用 TCP，但它并不像大多数协议那样仅使用一个 TCP 连接进行所有通信。相反，FTP 模型是围绕服务器和用户 FTP 进程之间的两个逻辑通信通道来设计的：

- **Control Connection** This is the main logical TCP connection that is created when an FTP session is established. It is maintained throughout the FTP session and is used only for passing control information, such as FTP commands and replies. It is not used to send files.

> - **控制连接（Control Connection）**：这是在建立 FTP 会话时创建的主逻辑 TCP 连接。它在整个 FTP 会话期间保持打开状态，并且仅用于传递控制信息，如 FTP 命令和响应。它不用于发送文件。

- **Data Connection** Each time data is sent from the server to the client or vice versa, a distinct TCP data connection is established between them. Data is transferred over this connection. When the file transfer is complete, the connection is terminated.

> - **数据连接（Data Connection）**：每当数据从服务器发送到客户端或从客户端发送到服务器时，它们之间都会建立一个独立的 TCP 数据连接。数据通过此连接进行传输。文件传输完成后，该连接即被终止。

Using separate channels provides flexibility in how the protocol is used, but it also adds complexity to FTP.

> 使用独立的通道为协议的使用方式提供了灵活性，但也增加了 FTP 的复杂性。

> **[Key Concept / 核心概念]** Unlike most protocols, FTP does not use a single TCP connection. When a session is set up, a permanent control connection is established using TCP for passing commands and replies. When files or other data are to be sent, they are passed over separate TCP data connections that are created and then dismantled as needed.
>
> 与大多数协议不同，FTP 不使用单个 TCP 连接。建立会话时，会使用 TCP 建立一个持久的控制连接，用于传递命令和响应。当需要发送文件或其他数据时，它们会通过按需创建并随后拆除的独立 TCP 数据连接进行传递。

### FTP Process Components and Terminology / FTP 进程组件与术语

Since the control and data functions are communicated using distinct channels, the FTP model divides the software on each device into two logical protocol components that are responsible for each channel. The protocol interpreter (PI) is a piece of software that is charged with managing the control connection, issuing and receiving commands and replies. The data transfer process (DTP) is responsible for actually sending and receiving data between the client and server. In addition to these two elements, the user FTP process includes a third component, a user interface, that interacts with the human FTP user; it is not present on the server side.

> 由于控制功能和数据功能通过不同的通道进行通信，FTP 模型将每台设备上的软件划分为两个逻辑协议组件，分别负责各自对应的通道。协议解释器（protocol interpreter，PI）是一段负责管理控制连接、发出和接收命令及响应的软件。数据传输进程（data transfer process，DTP）负责在客户端和服务器之间实际发送和接收数据。除了这两个元素外，用户 FTP 进程还包含第三个组件——用户界面（user interface），用于与人类 FTP 用户交互；服务器端没有该组件。

Thus, two server process components and three client (user) process components are included in FTP. These components are referred to in the FTP model by specific names, which are used in the standard to describe the detailed operation of the protocol. I plan to do the same in this chapter, so I will now describe more fully the components in each device of this model, which are illustrated in Figure 72-1.

> 因此，FTP 包含两个服务器进程组件和三个客户端（用户）进程组件。在 FTP 模型中，这些组件都有特定的名称，标准中使用这些名称来描述协议的详细操作。我计划在本章中也这样做，因此现在我将更完整地描述该模型中每台设备的组件，如图 72-1 所示。

![Figure 72-1: FTP operational model / 图 72-1：FTP 运行模型](images/fig_72_1.png)

*Figure 72-1: FTP operational model FTP is a client/server protocol, with communication taking place between the user-FTP process on the client and the server-FTP process on the server. Commands, replies, and status information are passed between the user-PI and server-PI over the control connection, which is established once and maintained for the session. Data is moved between devices over data connections that are set up for each transfer.*

> *图 72-1：FTP 运行模型　FTP 是一种客户端/服务器协议，通信在客户端的 user-FTP 进程和服务器的 server-FTP 进程之间进行。命令、响应和状态信息通过控制连接在 user-PI 和 server-PI 之间传递，该连接建立一次并在整个会话期间保持。数据则通过为每次传输而建立的数据连接在设备之间移动。*

#### Server-FTP Process Components / Server-FTP 进程组件

The server-FTP process contains two protocol elements:

> server-FTP 进程包含两个协议元素：

- **Server Protocol Interpreter (Server-PI)** The protocol interpreter is responsible for managing the control connection on the server. It listens on the main reserved FTP port for incoming connection requests from users (clients). Once a connection is established, it receives commands from the user-PI, sends back replies, and manages the server data transfer process.

> - **服务器协议解释器（Server-PI）**：该协议解释器负责管理服务器上的控制连接。它在主要预留的 FTP 端口上监听来自用户（客户端）的传入连接请求。连接建立后，它接收来自 user-PI 的命令，发回响应，并管理服务器数据传输进程。

- **Server Data Transfer Process (Server-DTP)** The DTP on the server side is used to send or receive data to or from the user-DTP. The server-DTP may either establish a data connection or listen for a data connection coming from the user. It interacts with the server’s local file system to read and write files.

> - **服务器数据传输进程（Server-DTP）**：服务器端的 DTP 用于向 user-DTP 发送数据或从中接收数据。server-DTP 可以主动建立数据连接，也可以监听来自用户的数据连接。它与服务器的本地文件系统交互以读写文件。

#### User-FTP Process Components / User-FTP 进程组件

The User-FTP Process contains three protocol elements:

> User-FTP 进程包含三个协议元素：

- **User Protocol Interpreter (User-PI)** This protocol interpreter is responsible for managing the control connection on the client. It initiates the FTP session by issuing a request to the server-PI. Once a connection is established, it processes commands received from the user interface, sends them to the server-PI, and receives replies. It also manages the user data transfer process.

> - **用户协议解释器（User-PI）**：该协议解释器负责管理客户端上的控制连接。它通过向 server-PI 发出请求来发起 FTP 会话。连接建立后，它处理从用户界面接收到的命令，将其发送到 server-PI，并接收响应。它还管理用户数据传输进程。

- **User Data Transfer Process (User-DTP)** The DTP on the user side sends or receives data to or from the server-DTP. The user-DTP may either establish a data connection or listen for a data connection coming from the server. It interacts with the client device’s local file system.

> - **用户数据传输进程（User-DTP）**：用户端的 DTP 用于向 server-DTP 发送数据或从中接收数据。user-DTP 可以主动建立数据连接，也可以监听来自服务器的数据连接。它与客户端设备的本地文件系统交互。

- **User Interface** The user interface provides a more friendly FTP interface to a human user. It allows simpler user-oriented commands to be used for FTP functions rather than the somewhat cryptic internal FTP commands, and it allows results and information to be conveyed back to the person operating the FTP session.

> - **用户界面（User Interface）**：用户界面为人类用户提供一个更加友好的 FTP 接口。它允许使用更简单、面向用户的命令来执行 FTP 功能，而不是使用略显晦涩的内部 FTP 命令，并允许将结果和信息反馈给操作 FTP 会话的人员。

> **[Key Concept / 核心概念]** The server-FTP process and user-FTP process both contain a protocol interpreter (PI) element and a data transfer process (DTP) element. The server-PI and user-PI are logically linked by the FTP control connection; the server-DTP and user-DTP are logically linked by data connections. The user-FTP process includes a third component, the user interface, which provides the means for the human user to issue commands and see responses from the FTP software.
>
> server-FTP 进程和 user-FTP 进程都包含一个协议解释器（PI）元素和一个数据传输进程（DTP）元素。server-PI 和 user-PI 通过 FTP 控制连接逻辑相连；server-DTP 和 user-DTP 通过数据连接逻辑相连。user-FTP 进程还包含第三个组件——用户界面，它为人类用户提供发出命令和查看 FTP 软件响应的手段。

### Third-Party File Transfer (Proxy FTP) / 第三方文件传输（代理 FTP）

The FTP standard actually defines a separate model for an alternative way of using the protocol. In this technique, a user on one host performs a file transfer from one server to another. This is done by opening two control connections: one each from the user-PI on the user’s machine to the two server-PIs on the two servers. Then, a server-DTP is invoked on each server to send data; the user-DTP is not used. This method, sometimes called third-party file transfer or proxy FTP, is not widely used today. A major reason for its lack of use is that it raises security concerns and has been exploited in the past. Thus, while it is worth mentioning, I will not be discussing it further in my coverage of FTP.

> FTP 标准实际上为使用该协议的另一种方式定义了一个单独的模型。在这种技术中，某台主机上的用户执行从一台服务器到另一台服务器的文件传输。这是通过打开两个控制连接来实现的：从用户机器上的 user-PI 分别连接到两台服务器上的两个 server-PI。然后，在每台服务器上调用 server-DTP 来发送数据；不使用 user-DTP。这种方法有时被称为第三方文件传输（third-party file transfer）或代理 FTP（proxy FTP），如今并未得到广泛使用。它不被广泛使用的一个主要原因是它会引发安全隐患，并且过去曾被攻击者利用。因此，虽然值得一提，但在我后续对 FTP 的介绍中将不再进一步讨论它。

## FTP Control Connection Establishment, User Authentication, and Anonymous FTP Access / FTP 控制连接建立、用户身份验证与匿名 FTP 访问

You just saw how FTP uses distinct logical data and control channels that are established between an FTP client (user) and an FTP server. Before the data connection can be used to send actual files, the control connection must be established. A specific process is followed to set up this connection and thereby create the permanent FTP session between devices that can be used for transferring files.

> 你刚刚了解了 FTP 如何使用在 FTP 客户端（用户）和 FTP 服务器之间建立的不同逻辑数据通道和控制通道。在数据连接可用于发送实际文件之前，必须先建立控制连接。需要遵循特定的流程来设置此连接，从而在设备之间创建可用于传输文件的持久 FTP 会话。

As with other client/server protocols, the FTP server assumes a passive role in the control connection process. The server protocol interpreter (server-PI) listens on the special well-known TCP port reserved for FTP control connections: port 21. The user-PI initiates the connection by opening a TCP connection from the user device to the server on this port. It uses an ephemeral port number as its source port in the TCP connection.

> 与其他客户端/服务器协议一样，FTP 服务器在控制连接过程中扮演被动角色。服务器协议解释器（server-PI）在为 FTP 控制连接预留的专用知名 TCP 端口上监听：端口 21。user-PI 通过从用户设备打开到服务器该端口的 TCP 连接来发起连接。它在 TCP 连接中使用一个临时端口号作为其源端口。

Once TCP has been set up, the control connection between the devices is established, allowing commands to be sent from the user-PI to the server-PI and reply codes to be sent back in response. The first order of business after the channel is operating is user authentication, which the FTP standard calls the login sequence. This process has two purposes:

> TCP 建立后，设备之间的控制连接也就建立起来了，从而允许从 user-PI 向 server-PI 发送命令，并将响应代码发回作为回应。通道开始运行后的首要任务是用户身份验证，FTP 标准称之为登录序列（login sequence）。此过程有两个目的：

- **Access Control** The authentication process allows access to the server to be restricted to only authorized users. It also lets the server control what types of access each user has.

> - **访问控制（Access Control）**：身份验证过程允许将对服务器的访问限制在仅经过授权的用户范围内。它还允许服务器控制每个用户拥有的访问类型。

- **Resource Selection** By identifying the user making the connection, the FTP server can make decisions about what resources to make available to the user.

> - **资源选择（Resource Selection）**：通过识别发起连接的用户，FTP 服务器可以决定向该用户提供哪些资源。

### FTP Login Sequence and Authentication / FTP 登录序列与身份验证

The FTP’s regular authentication scheme is quite rudimentary: it is a simple user name/password login scheme, shown in Figure 72-2. Most of us are familiar with this type of authentication for various types of access on the Internet and elsewhere. First, the user is identified by sending a user name from the user-PI to the server-PI using the USER command. Then, the user’s password is sent using the PASS command.

> FTP 的常规身份验证方案非常基础：它是一个简单的用户名/密码登录方案，如图 72-2 所示。我们大多数人都熟悉在互联网及其他地方用于各种访问的这种身份验证类型。首先，使用 USER 命令将用户名从 user-PI 发送到 server-PI 以识别用户。然后，使用 PASS 命令发送用户的密码。

The server checks the user name and password against its user database to verify that the connecting user has valid authority to access the server. If the information is valid, the server sends back a greeting to the client to indicate that the session is opened. If the user improperly authenticates (by specifying an incorrect user name or password), the server will request that the user attempt authorization again. After a number of invalid authorization tries, the server may time out and terminate the connection.

> 服务器对照其用户数据库检查用户名和密码，以验证正在连接的用户是否具有访问服务器的有效权限。如果信息有效，服务器会向客户端发回一条问候消息，表明会话已打开。如果用户身份验证失败（指定了错误的用户名或密码），服务器会要求用户再次尝试授权。经过多次无效的授权尝试后，服务器可能会超时并终止连接。

Assuming that the authentication succeeds, the server then sets up the connection to allow the type of access to which the user is authorized. Some users may have access to only certain files or certain types of files. Some servers may allow particular users to read and write files on the server, while other users may only retrieve files. The administrator can thus tailor FTP access as needed.

> 假设身份验证成功，服务器随后会设置连接以允许该用户被授权的访问类型。某些用户可能只能访问特定的文件或特定类型的文件。某些服务器可能允许特定用户在服务器上读写文件，而其他用户可能只能检索文件。因此，管理员可以根据需要定制 FTP 访问权限。

![Figure 72-2: FTP connection establishment and user authentication / 图 72-2：FTP 连接建立与用户身份验证](images/fig_72_2.png)

*Figure 72-2: FTP connection establishment and user authentication An FTP session begins with the establishment of a TCP connection between the client and server. The client then sends the user name and password to authenticate with the server. Assuming that the information is accepted by the server, it sends a greeting reply to the client and the session is open.*

> *图 72-2：FTP 连接建立与用户身份验证　FTP 会话从客户端和服务器之间建立 TCP 连接开始。然后，客户端发送用户名和密码以向服务器进行身份验证。假设信息被服务器接受，它会向客户端发送问候响应，会话随即打开。*

Once the connection is established, the server can also make resource selection decisions based on the user’s identity. For example, on a system with multiple users, the administrator can set up FTP so that when any user connects, she automatically is taken to her own home directory. The optional ACCT (account) command also allows a user to select a particular account if she has more than one.

> 连接建立后，服务器还可以根据用户的身份做出资源选择决定。例如，在具有多个用户的系统上，管理员可以设置 FTP，使得当任何用户连接时，她都会自动进入自己的主目录。可选的 ACCT（账户）命令还允许用户在拥有多个账户时选择特定的账户。

### FTP Security Extensions / FTP 安全扩展

Like most older protocols, the simple login scheme used by FTP is a legacy of the relatively closed nature of the early Internet. It is not considered secure by today’s global Internet standards, because the user name and password are sent across the control connection in clear text. This makes it relatively easy for login information to be intercepted by intermediate systems and accounts to be compromised. RFC 2228, “FTP Security Extensions,” defines more sophisticated authentication and encryption options for those who need added security in their FTP software.

> 与大多数较早的协议一样，FTP 使用的简单登录方案是早期互联网相对封闭性质的遗留产物。按照当今全球互联网的标准，它被认为是不安全的，因为用户名和密码是以明文形式通过控制连接发送的。这使得登录信息相对容易被中间系统截获，从而导致账户受损。RFC 2228《FTP 安全扩展》（FTP Security Extensions）为那些需要在其 FTP 软件中增加安全性的人员定义了更复杂的身份验证和加密选项。

> **[Key Concept / 核心概念]** An FTP session begins with the establishment of a control connection between an FTP client and server. After the TCP connection is made, the user must authenticate with the server using a simple user name/password exchange between client and server. This provides only rudimentary security, so if more security is required, it must be implemented using FTP security extensions or through other means.
>
> FTP 会话始于在 FTP 客户端和服务器之间建立控制连接。在建立 TCP 连接后，用户必须通过在客户端和服务器之间进行简单的用户名/密码交换来向服务器进行身份验证。这仅提供最基本的安全性，因此如果需要更高的安全性，必须使用 FTP 安全扩展或其他方式来实现。

### Anonymous FTP / 匿名 FTP

Perhaps surprisingly, many organizations did not see the need for an enhanced level of security. These organizations, in fact, went in the opposite direction: They used FTP without any authentication at all. But why would any business want to allow just anybody access to its FTP server? The answer is pretty simple: Anyone who wants to use the server can do so to provide information to the general public.

> 也许令人惊讶的是，许多组织并不认为需要更高级别的安全性。事实上，这些组织走向了相反的方向：他们使用根本不需要任何身份验证的 FTP。但是，为什么企业会希望允许任何人访问其 FTP 服务器呢？答案很简单：任何想要使用该服务器的人都可以这样做，以便向公众提供信息。

Today, most organizations use the World Wide Web to distribute documents, software, and other files to customers and others who want to obtain them. But in the 1980s, before the Web became popular, FTP was often used to distribute such information. For example, today, if you had a 3Com network interface card and wanted to obtain a driver for it, you would go to the web server www.3com.com, but several years ago, you might have accessed the 3Com FTP server (ftp.3com.com) to download a driver.

> 如今，大多数组织使用万维网向客户和其他有需要的人分发文档、软件和其他文件。但在 20 世纪 80 年代 Web 普及之前，FTP 常被用于分发此类信息。例如，今天如果你有一张 3Com 网卡并想获取它的驱动程序，你会访问 Web 服务器 www.3com.com；但在几年前，你可能会访问 3Com 的 FTP 服务器（ftp.3com.com）来下载驱动程序。

Clearly, requiring every customer to have a user name and password on such a server would be ridiculously difficult. For this reason, RFC 1635, published in 1994, defined a use for the protocol called anonymous FTP. In this technique, a client connects to a server and provides a default user name to log in as a guest. Usually the names anonymous or ftp are supported. Seeing this name, the server responds back with a special message, saying something like “Guest login OK, send your complete email address as password.” The password in this case isn’t really a password; it is used simply to allow the server to log who is accessing it.

> 显然，要求每个客户在此类服务器上都拥有用户名和密码是极其困难的。为此，1994 年发布的 RFC 1635 定义了该协议的一种用法，称为匿名 FTP（anonymous FTP）。在这种技术中，客户端连接到服务器并提供一个默认用户名以访客身份登录。通常支持的名称是 anonymous 或 ftp。看到这个名称后，服务器会发回一条特殊消息，大意是“访客登录成功，请发送您的完整电子邮件地址作为密码（Guest login OK, send your complete email address as password）”。在这种情况下，密码实际上并不是真正的密码；它只是用来允许服务器记录是谁在访问它。

The guest is then able to access the site, though the server will usually severely restrict the access rights of guests on the system. Many FTP servers support both identified and anonymous access, with authorized users having more permissions (such as being able to traverse the full directory path and having the right to delete or rename files) and anonymous users restricted to only reading files from a particular directory set up for public access.

> 然后访客就能够访问该站点，不过服务器通常会严格限制访客在系统上的访问权限。许多 FTP 服务器同时支持实名（已识别）和匿名访问：授权用户拥有更多权限（如能够遍历完整目录路径、有权删除或重命名文件），而匿名用户则被限制为只能读取为公共访问而设置的特定目录中的文件。

> **[Key Concept / 核心概念]** Many FTP servers support anonymous FTP, which allows a guest who has no account on the server to have limited access to server resources. This is often used by organizations that wish to make files available to the public for purposes such as technical support, customer support, or distribution.
>
> 许多 FTP 服务器支持匿名 FTP，它允许在服务器上没有账户的访客有限地访问服务器资源。这通常被希望出于技术支持、客户支持或分发等目的向公众提供文件的组织所使用。

## FTP Data Connection Management / FTP 数据连接管理

The control channel created between the server-PI and the user-PI using the FTP connection establishment and authentication process is maintained throughout the FTP session. Over the control channel, the protocol interpreters exchange commands and replies, but not data.

> 通过 FTP 连接建立和身份验证过程在 server-PI 和 user-PI 之间创建的控制通道会在整个 FTP 会话期间保持。在控制通道上，协议解释器交换命令和响应，但不交换数据。

Each time files or other data need to be sent between the server and user FTP processes, a data connection must be created. The data connection links the user-DTP with the server-DTP. This connection is required both for explicit file transfer actions (getting or receiving a file) and for implicit data transfers, such as requesting a list of files from a directory on the server.

> 每当需要在服务器和用户 FTP 进程之间发送文件或其他数据时，都必须创建一个数据连接。数据连接将 user-DTP 与 server-DTP 连接起来。无论是显式的文件传输操作（获取或接收文件），还是隐式的数据传输（例如请求服务器目录中的文件列表），都需要此连接。

The FTP standard specifies two different ways of creating a data connection, though it doesn’t really explain them in a way that is very easy to understand. The two methods differ primarily in which device—the client or the server—initiates the connection. This may at first seem like a trivial matter, but as you’ll see shortly, it is actually quite important.

> FTP 标准指定了两种不同的数据连接创建方式，尽管它并没有以非常易于理解的方式来解释它们。这两种方法的主要区别在于哪台设备——客户端还是服务器——发起连接。这乍一看似乎是一件微不足道的小事，但正如你很快就会看到的，它实际上非常重要。

### Normal (Active) Data Connections / 普通（主动）数据连接

The first method is sometimes called creating a normal data connection (because it is the default method) and sometimes an active data connection (in contrast with the passive method we will discuss in a moment). In this type of connection, the server-DTP initiates the data channel by opening a TCP connection to the user-DTP. The server uses the special reserved port number 20 (one less than the well-known control FTP port number 21) for the data connection. On the client machine, the default port number used is the same as the ephemeral port number used for the control connection, but as you’ll see shortly, the client will often choose a different port for each transfer.

> 第一种方法有时被称为创建普通数据连接（normal data connection，因为它是默认方法），有时被称为主动数据连接（active data connection，与我们稍后将讨论的被动方法相对应）。在这种连接类型中，server-DTP 通过打开到 user-DTP 的 TCP 连接来发起数据通道。服务器使用专用预留端口号 20（比知名的 FTP 控制端口号 21 小 1）作为数据连接端口。在客户端机器上，默认使用的端口号与用于控制连接的临时端口号相同，但正如你很快就会看到的，客户端通常会为每次传输选择一个不同的端口。

Let’s use an example to see how this works. Suppose the user-PI established a control connection from its ephemeral port number 1678 to the server’s FTP control port of 21. Then, to create a data connection for data transfer, the server-PI would instruct the server-DTP to initiate a TCP connection from the server’s port 20 to the client’s port 1678. The client would acknowledge this, and then data could be transferred (in either direction—remember that TCP is bidirectional).

> 让我们通过一个例子来看看它是如何工作的。假设 user-PI 从其临时端口号 1678 建立了到服务器 FTP 控制端口 21 的控制连接。然后，为了创建用于数据传输的数据连接，server-PI 会指示 server-DTP 发起一个从服务器端口 20 到客户端端口 1678 的 TCP 连接。客户端对此进行确认，然后数据就可以开始传输（可以在任一方向上传输——请记住 TCP 是双向的）。

In practice, having the client’s control and data connection on the same port is not a good idea; it complicates the operation of FTP and can lead to some tricky problems. For this reason, it is strongly recommended that the client specify a different port number using the PORT command prior to the data transfer. For example, suppose the client specifies port 1742 using PORT. The server-DTP would then create a connection from its port 20 to the client’s port 1742 instead of 1678. This process is shown in Figure 72-3.

> 在实践中，让客户端的控制连接和数据连接使用同一个端口并不是一个好主意；它会使 FTP 的操作变得复杂，并可能导致一些棘手的问题。因此，强烈建议客户端在数据传输之前使用 PORT 命令指定一个不同的端口号。例如，假设客户端使用 PORT 指定了端口 1742。那么 server-DTP 就会从其端口 20 创建到客户端端口 1742（而不是 1678）的连接。这一过程如图 72-3 所示。

### Passive Data Connections / 被动数据连接

The second method is called a passive data connection. The client tells the server to be passive—that is, to accept an incoming data connection initiated by the client. The server replies, giving the client the server IP address and port number that it should use. The server-DTP then listens on this port for an incoming TCP connection from the user-DTP. By default, the user machine uses the same port number it used for the control connection, as in the active case. However, here again, the client can choose to use a different port number for the data connection if necessary (typically an ephemeral port number).

> 第二种方法称为被动数据连接（passive data connection）。客户端告诉服务器进入被动状态——即接受由客户端发起的传入数据连接。服务器作出响应，将客户端应使用的服务器 IP 地址和端口号告诉客户端。然后，server-DTP 在此端口上监听来自 user-DTP 的传入 TCP 连接。默认情况下，用户机器使用与控制连接相同的端口号，这与主动模式一样。然而，同样地，如有必要，客户端也可以选择为数据连接使用不同的端口号（通常是一个临时端口号）。

Let’s consider our example again, with the control connection from port 1678 on the client to port 21 on the server, but this time consider data transfer using a passive connection, as illustrated in Figure 72-4. The client would issue the PASV command to tell the server it wanted to use passive data control. The server-PI would reply with a port number for the client to use—say port 2223. The server-PI would then instruct the server-DTP to listen on this port 2223. The user-PI would instruct the user-DTP to create a connection from client port 1742 to server port 2223. The server would acknowledge this, and then data could be sent and received, again in either direction.

> 让我们再次看刚才的例子，控制连接是从客户端端口 1678 到服务器端口 21，但这次我们考虑使用被动连接进行数据传输，如图 72-4 所示。客户端会发出 PASV 命令，告诉服务器它希望使用被动数据控制。server-PI 会回复一个供客户端使用的端口号——比如端口 2223。然后 server-PI 会指示 server-DTP 在该端口 2223 上进行监听。user-PI 会指示 user-DTP 创建一个从客户端端口 1742 到服务器端口 2223 的连接。服务器对此进行确认，然后同样可以在任一方向上发送和接收数据。

![Figure 72-3: FTP active data connection / 图 72-3：FTP 主动数据连接](images/fig_72_3.png)

*Figure 72-3: FTP active data connection In a conventional, or active, FTP data connection, the server initiates the transfer of data by opening the data connection to the client. In this case, the client first sends a PORT command to tell the server to use port 1742. The server then opens the data connection from its default port number of 20 to client port 1742. Data is then exchanged between the devices using these ports.*

> *图 72-3：FTP 主动数据连接　在传统的或主动的 FTP 数据连接中，服务器通过打开到客户端的数据连接来发起数据传输。在这种情况下，客户端首先发送 PORT 命令，告诉服务器使用端口 1742。然后服务器从其默认端口号 20 打开到客户端端口 1742 的数据连接。此后设备之间使用这些端口交换数据。*

### Efficiency and Security Issues Related to the Connection Methods / 与连接方法相关的效率与安全问题

At this point, you may be wondering what the practical difference is between the active and passive connection types. I already said that in either case, the data transfer can go in both directions. So what does it matter who initiates the data connection? Isn’t this like arguing over who makes a local telephone call?

> 说到这里，你可能会好奇主动和被动连接类型之间究竟有什么实际区别。我已经说过，无论哪种情况，数据传输都可以双向进行。那么谁发起数据连接又有什么关系呢？这难道不像在争论谁打了一个本地电话吗？

The answer is related to the dreaded “S word:” security. The fact that FTP uses more than one TCP connection can cause problems for the hardware and software that people use to ensure the security of their systems.

> 答案与那个令人头疼的词有关：“安全”（security）。FTP 使用不止一个 TCP 连接这一事实，可能会给人们用于确保系统安全的硬件和软件带来问题。

Consider what is happening in the case of an active data connection, as described in Figure 72-3. From the perspective of the client, an established control connection exists from the client’s port 1678 to the server’s port 21. But the data connection is initiated by the server. So the client sees an incoming connection request to port 1678 (or some other port). Many clients are suspicious about receiving such incoming connections, since under normal circumstances, clients establish connections—they don’t respond to them. Since incoming TCP connections can potentially be a security risk, many clients are configured to block them using firewall hardware or software.

> 考虑图 72-3 所描述的主动数据连接中发生的情况。从客户端的角度来看，存在一个从客户端端口 1678 到服务器端口 21 的已建立控制连接。但数据连接是由服务器发起的。因此，客户端会看到一个指向端口 1678（或其他某个端口）的传入连接请求。许多客户端对接收此类传入连接心存戒备，因为在正常情况下，客户端是发起连接的一方——而不是响应连接的一方。由于传入的 TCP 连接可能会带来安全风险，许多客户端被配置为使用防火墙硬件或软件来阻止它们。

![Figure 72-4: FTP passive data connection / 图 72-4：FTP 被动数据连接](images/fig_72_4.png)

*Figure 72-4: FTP passive data connection In a passive FTP data connection, the client uses the PASV command to tell the server to wait for the client to establish the data connection. The server responds, telling the client what port it should use on the server for the data transmission—in this case, port 2223. The client then opens the data connection using that port number on the server and a client port number of its own choosing—in this case, 1742.*

> *图 72-4：FTP 被动数据连接　在被动 FTP 数据连接中，客户端使用 PASV 命令告诉服务器等待客户端建立数据连接。服务器作出响应，告诉客户端应在服务器上使用哪个端口进行数据传输——本例中为端口 2223。然后客户端使用服务器上的该端口号和它自己选择的客户端端口号（本例中为 1742）打开数据连接。*

Why not just make it so that the client always accepts connections to the port number one above the ephemeral number used for the control connection? The problem here is that clients often use different port numbers for each transfer by using the PORT command. This is done because of the rules of TCP. As I describe in Chapter 47, after a connection is closed, a period of time must elapse before the port can be used again to prevent mixing up consecutive sessions. This would cause delays when sending multiple files one after the other, so to avoid this, clients usually use different port numbers for each transfer. This is more efficient, but it means a firewall protecting the client would be asked to accept incoming connections that appear to be going to many unpredictable port numbers.

> 为什么不干脆让客户端总是接受连接到比控制连接所用临时端口号大 1 的端口呢？这里的问题在于，客户端通常通过 PORT 命令为每次传输使用不同的端口号。这样做是由 TCP 的规则决定的。正如我在第 47 章中描述的那样，在连接关闭后，必须经过一段时间才能再次使用该端口，以防混淆连续的会话。在连续发送多个文件时，这会导致延迟，因此为了避免这种情况，客户端通常为每次传输使用不同的端口号。这样做更高效，但它意味着保护客户端的防火墙将被要求接受似乎发往许多不可预测端口号的传入连接。

The use of passive connections largely eliminates this problem. Most firewalls have a lot more difficulty dealing with incoming connections to odd ports than outgoing connections. RFC 1579, “Firewall-Friendly FTP,” discusses this issue in detail. It recommends that clients use passive data connections by default instead of using normal connections with the PORT command to avoid the port-blocking problem.

> 使用被动连接在很大程度上消除了这个问题。与传出连接相比，大多数防火墙在处理发往奇怪端口的传入连接时要困难得多。RFC 1579《防火墙友好的 FTP》（Firewall-Friendly FTP）详细讨论了这个问题。它建议客户端默认使用被动数据连接，而不是使用带有 PORT 命令的普通连接，以避免端口阻止问题。

Of course, passive data connections don’t really eliminate the problem; they just push it off onto servers. These servers now must face the issue of incoming connections to various ports. Still, it is, generally speaking, easier to deal with security issues on a relatively smaller number of servers than on a large number of clients. FTP servers must be able to accept passive mode transfers from clients anyway, so the usual approach is to set aside a block of ports for this purpose, which the server’s security provisions allow to accept incoming connections, while blocking incoming connection requests on other ports.

> 当然，被动数据连接并没有真正消除这个问题；它们只是把问题推给了服务器。这些服务器现在必须面对发往各种端口的传入连接问题。尽管如此，一般而言，在数量相对较少的服务器上处理安全问题要比在大量客户端上容易得多。无论如何，FTP 服务器都必须能够接受来自客户端的被动模式传输，因此通常的做法是为此目的留出一组端口，服务器的安全策略允许这组端口接受传入连接，同时阻止其他端口上的传入连接请求。

> **[Key Concept / 核心概念]** FTP supports two different models for establishing data connections between the client and server. In normal, or active, data connections, the server initiates the connection when the client requests a transfer, and the client responds; in a passive data connection, the client tells the server it will initiate the connection, and the server responds. Since TCP is bidirectional, data can flow either way in both cases; the chief difference between the two modes has to do with security. In particular, passive mode is often used because many modern client devices are not able to accept incoming connections from servers.
>
> FTP 支持在客户端和服务器之间建立数据连接的两种不同模型。在普通（或主动）数据连接中，当客户端请求传输时，服务器发起连接，客户端作出响应；在被动数据连接中，客户端告诉服务器它将发起连接，服务器作出响应。由于 TCP 是双向的，这两种情况下数据都可以向任一方向流动；两种模式之间的主要区别在于安全性。特别是，被动模式经常被使用，因为许多现代客户端设备无法接受来自服务器的传入连接。

Another point worth mentioning is that it is a significant violation of the layering principle of networks to pass IP addresses and port numbers in FTP commands such as PORT and PASV and the replies to them. This isn’t just a philosophical issue. Applications aren’t supposed to deal with port numbers, and this creates issues when certain lower-layer technologies are used. For example, consider the use of Network Address Translation (NAT; see Chapter 28), which modifies IP addresses and possibly port numbers. To prevent NAT from “breaking” when FTP is used, special provisions must be made to handle the protocol.

> 另一点值得一提的是，在 PORT 和 PASV 等 FTP 命令及其响应中传递 IP 地址和端口号，严重违反了网络的分层原则。这不仅仅是一个哲学问题。应用程序本来不应该处理端口号，当使用某些底层技术时，这会引发问题。例如，考虑网络地址转换（NAT；见第 28 章）的使用，它会修改 IP 地址并可能修改端口号。为了防止使用 FTP 时 NAT “失效”，必须制定特殊规定来处理该协议。

## FTP General Data Communication and Transmission Modes / FTP 通用数据通信与传输模式

Once a data connection has been established between the server-DTP and the user-DTP, data is sent directly from the client to the server, or the server to the client, depending on the specific command issued. Since control information is sent using the distinct control channel, the entire data channel can be used for data communication. (These two logical channels are multiplexed at lower layers along with all other TCP and User Datagram Protocol (UDP) connections on both devices, so this doesn’t actually represent a performance improvement over a single channel.)

> 一旦在 server-DTP 和 user-DTP 之间建立了数据连接，数据就会根据发出的具体命令直接从客户端发送到服务器，或从服务器发送到客户端。由于控制信息是通过独立的控制通道发送的，整个数据通道都可以用于数据通信。（这两个逻辑通道在底层与两台设备上的所有其他 TCP 和用户数据报协议（UDP）连接一起被复用，因此这实际上并不代表相对于单通道的性能提升。）

FTP defines three different transmission modes (also called transfer modes) that specify exactly how data is sent from one device to another over an open data channel: stream mode, block mode, and compressed mode.

> FTP 定义了三种不同的传输模式（transmission modes，也称为 transfer modes），确切地指定了数据如何通过打开的数据通道从一台设备发送到另一台设备：流模式、块模式和压缩模式。

### Stream Mode / 流模式

In stream mode, data is sent simply as a continuous stream of unstructured bytes. The sending device simply starts pushing data across the TCP data connection to the recipient. No message format with distinct header fields is used, making this method quite different from the way many other protocols send information in discrete chunks. It relies strongly on the data streaming and reliable transport services of TCP. Since there is no header structure, the end of the file is indicated simply by the sending device closing the data connection when it is done.

> 在流模式（stream mode）中，数据仅仅作为连续的无结构字节流发送。发送设备只需开始将数据通过 TCP 数据连接推送给接收方即可。它不使用具有不同头部字段的消息格式，这使得该方法与许多其他协议以离散数据块发送信息的方式截然不同。它强烈依赖于 TCP 的数据流和可靠传输服务。由于没有头部结构，文件的结束仅仅通过发送设备在传输完成时关闭数据连接来指示。

Of the three modes, stream is by far the most widely used in real FTP implementations, for three main reasons:

> 在这三种模式中，流模式是迄今为止在实际 FTP 实现中使用最广泛的，主要有三个原因：

- It is the default and also the simplest method, so it is the easiest to implement and is required for compatibility.

> - 它是默认且最简单的方法，因此最容易实现，也是兼容性所必需的。

- It is the most general, because it treats all files as simple streams of bytes without paying attention to their content.

> - 它是最通用的，因为它将所有文件都视为简单的字节流，而不关注其内容。

- It is the most efficient method because no bytes are wasted on overhead such as headers.

> - 它是最有效的方法，因为没有字节浪费在头部等开销上。

### Block Mode / 块模式

Block mode is a more conventional data transmission mode, in which data is broken into data blocks and encapsulated into individual FTP blocks, or records. Each record has a three-byte header that indicates its length and contains information about the data blocks being sent. A special algorithm is used to keep track of the transmitted data and to detect and restart an interrupted transfer.

> 块模式（block mode）是一种更传统的数据传输模式，其中数据被拆分成数据块，并封装成单独的 FTP 块（或记录）。每条记录都有一个三字节的头部，用于指示其长度并包含有关正在发送的数据块的信息。它使用一种特殊的算法来跟踪已传输的数据，并检测和重新启动中断的传输。

### Compressed Mode / 压缩模式

Compressed mode is a transmission mode in which a relatively simple compression technique called run-length encoding is used to detect repeated patterns in the data being sent, which then represents data in such a way that the overall message takes fewer bytes. The compressed information is sent in a way similar to block mode, using a header-plus-payload record format.

> 压缩模式（compressed mode）是一种传输模式，它使用一种相对简单的压缩技术——游程编码（run-length encoding）——来检测正在发送的数据中的重复模式，然后以使整个消息占用更少字节的方式来表示数据。压缩后的信息以类似于块模式的方式发送，使用“头部加有效载荷”的记录格式。

Compressed mode seems on the surface to be useful. In practice, however, compression is often implemented in other places in a typical networking software stack, making it unnecessary in FTP. For example, if you are transferring a file over the Internet using an analog modem, your modem normally performs compression down at layer 1. Large files on FTP servers are also often already compressed using something like the ZIP format, meaning further compression would serve no purpose.

> 压缩模式表面上看起来很有用。然而在实践中，压缩通常在典型网络软件栈的其他位置实现，使得在 FTP 中没有必要再进行压缩。例如，如果你使用模拟调制解调器通过互联网传输文件，调制解调器通常会在第 1 层执行压缩。FTP 服务器上的大文件也往往已经使用类似 ZIP 的格式进行了压缩，这意味着进一步的压缩没有任何作用。

> **[Key Concept / 核心概念]** FTP includes three different transmission modes: stream, block, and compressed. In stream mode, the most commonly used mode, data is sent as a continuous sequence of bytes. In block mode, data is formatted into blocks with headers. In compressed mode, bytes are compacted using run-length encoding.
>
> FTP 包含三种不同的传输模式：流模式、块模式和压缩模式。在最常用的流模式中，数据作为连续的字节序列发送。在块模式中，数据被格式化为带有头部的块。在压缩模式中，字节使用游程编码进行压缩。

## FTP Data Representation: Data Types, Format Control, and Data Structures / FTP 数据表示：数据类型、格式控制与数据结构

The most general way of designing FTP would have been to make it treat all files as “black boxes.” A file would be represented as just as a set of bytes. FTP would pay no attention to what the file contained and would simply move the file, one byte at a time, from one place to another. In this scenario, FTP would seem to be very similar to the Copy command that is implemented on most file systems, which likewise creates a copy without looking into the file to see what it contains.

> 设计 FTP 最通用的方法是让它将所有文件都视为“黑匣子”。文件将仅表示为一组字节。FTP 不会关注文件包含什么内容，而只是每次一个字节地将文件从一个地方移动到另一个地方。在这种情况下，FTP 看起来与大多数文件系统上实现的 Copy 命令非常相似，后者同样在不查看文件内容的情况下创建副本。

So what would be the problem with that, you may wonder? Well, for some types of files, this is exactly what we want, but for others, it introduces a problem. Certain types of files use different representations on different systems. If you copy a file from one place to another on the same computer using a Copy command, there is no problem, because the same representation for files is used everywhere within that computer. But when you copy it to a computer that uses a different representation, you may encounter difficulties.

> 你可能会问，那样做会有什么问题呢？嗯，对于某些类型的文件，这正是我们想要的，但对于其他类型的文件，它会引入问题。某些类型的文件在不同系统上使用不同的表示方式。如果你在同一台计算机上使用 Copy 命令将文件从一个地方复制到另一个地方，没有问题，因为该计算机内部各处都使用相同的文件表示方式。但是当你将它复制到使用不同表示方式的计算机时，就可能会遇到困难。

The most common example of this is a type of file that may surprise you: simple text files. All ASCII text files use the ASCII character set, but they differ in the control characters used to mark the end of a line of text. On UNIX, a line feed (LF) character is used; on Apple computers, a carriage return (CR) is used; and Windows machines use both (CR+LF).

> 最常见的例子可能是一个会让你感到惊讶的文件类型：简单的文本文件。所有 ASCII 文本文件都使用 ASCII 字符集，但它们用来标记文本行结束的控制字符不同。在 UNIX 上，使用换行符（LF）；在 Apple 计算机上，使用回车符（CR）；而在 Windows 机器上，两者都使用（CR+LF）。

If you move a text file from one type of system to another using regular FTP, the data will all get moved exactly as it is. Moving a text file from a UNIX system to a PC as just a set of bytes would mean programs would not properly recognize end-of-line markers. To avoid this predicament, FTP moves past the idea that all files are just bytes and incorporates some intelligence to handle different types of files. The FTP standard recognizes this by allowing the specification of certain details about a file’s internal representation prior to transfer.

> 如果你使用常规 FTP 将文本文件从一种系统移动到另一种系统，数据将完全按原样移动。仅仅作为一组字节将文本文件从 UNIX 系统移动到 PC，意味着程序将无法正确识别行尾标记。为了避免这种困境，FTP 超越了“所有文件都只是字节”的理念，融入了一定的智能来处理不同类型的文件。FTP 标准通过允许在传输前指定有关文件内部表示的某些细节来解决这一问题。

### FTP Data Types / FTP 数据类型

The first piece of information that can be provided about a file is its data type, which dictates the overall representation of the file. Four different data types are specified in the FTP standard:

> 关于文件可以提供的第一条信息是其数据类型（data type），它决定了文件的整体表示方式。FTP 标准中指定了四种不同的数据类型：

- **ASCII** This data type defines an ASCII text file, with lines marked by some sort of end-of-line marker.

> - **ASCII**：此数据类型定义一个 ASCII 文本文件，其中的行由某种行尾标记分隔。

- **EBCDIC** Conceptually, EBCDIC is the same as the ASCII type, but it is used for files using IBM’s EBCDIC character set.

> - **EBCDIC**：从概念上讲，EBCDIC 与 ASCII 类型相同，但它用于使用 IBM EBCDIC 字符集的文件。

- **Image** With the image data type, the file has no formal internal structure and is sent one byte at a time without any processing; this is the black box mode mentioned earlier.

> - **Image（图像/二进制）**：使用图像数据类型时，文件没有正式的内部结构，每次发送一个字节，不进行任何处理；这就是前面提到的黑匣子模式。

- **Local** This data type is used to handle files that may store data in logical bytes containing a number of bits other than eight. Specifying this type along with the way the data is structured allows the data to be stored on the destination system in a manner consistent with its local representation.

> - **Local（本地）**：此数据类型用于处理可能将逻辑字节中的数据存储为非 8 位比特数的文件。指定此类型以及数据的结构方式，允许数据以与其本地表示一致的方式存储在目标系统上。

> **[Note / 说明]** The term byte conventionally refers to eight bits, but strictly speaking, the term used to describe eight bits is octet. A byte may in fact contain a number of bits other than eight on certain systems. For details, see “Binary Information and Representation: Bits, Bytes, Nibbles, Octets, and Characters” in Chapter 4.
>
> 术语“字节”（byte）习惯上指 8 位，但严格来说，用于描述 8 位的术语是“八位字节”（octet）。在某些系统上，一个字节实际上可能包含非 8 位的比特数。详情请参阅第 4 章中的“二进制信息与表示：位、字节、半字节、八位字节与字符”。

In practice, the two data types most often used are ASCII and image. The ASCII type is used for text files, and allows them to be moved between systems with line-end codes converted automatically. The Image type is used for generic binary files, such as graphical images, ZIP files, and other data that is represented in a universal manner. It is also often called the binary type for that reason.

> 在实践中，最常用的两种数据类型是 ASCII 和 image。ASCII 类型用于文本文件，允许它们在系统之间移动时自动转换行尾代码。Image 类型用于通用二进制文件，例如图形图像、ZIP 文件以及其他以通用方式表示的数据。因此它也常被称为二进制（binary）类型。

### ASCII Data Type Line-Delimiting Issues / ASCII 数据类型的行分隔问题

When the ASCII data type is used, differences in internal representations between systems are handled by using a universal external representation that acts as a common language. Lines of the file being transmitted are converted by the sending FTP process from the sender’s internal representation to the neutral ASCII representation used by the Telnet Protocol (NETASCII), with each line ending in CR+LF. The receiving device then converts from this neutral representation to the internal format used by the recipient file system.

> 当使用 ASCII 数据类型时，系统间内部表示方式的差异通过一种充当通用语言的统一外部表示法来处理。发送端 FTP 进程会将被传输文件的每一行从发送方的内部表示法转换为 Telnet 协议使用的中性 ASCII 表示法（NETASCII），每行均以 CR+LF 结尾。接收设备随后再将这种中性表示法转换为接收方文件系统所使用的内部格式。

For example, when using FTP to move a text file from a Macintosh to a UNIX system, each line would have the CR changed to a CR+LF for transmission over the FTP data channel. The receiving UNIX system would change each CR+LF to just LF so UNIX programs could read it properly.

> 例如，使用 FTP 将文本文件从 Macintosh 传输到 UNIX 系统时，每行的 CR 都会被改为 CR+LF，以便通过 FTP 数据通道进行传输。接收端的 UNIX 系统则会将每个 CR+LF 改回仅包含 LF，从而使 UNIX 程序能够正确读取该文件。

Note that because of these changes, the resulting file can be bigger or smaller than the original if it is transferred between systems using ASCII mode. Also, since FTP works by converting to a neutral representation for universality, sending an ASCII file from a UNIX system to a UNIX system means each LF is changed to CR+LF for transmission, and then it’s changed back to LF by the recipient. It’s slightly inefficient, but not that big a deal.

> 请注意，由于这些转换，使用 ASCII 模式在不同系统间传输后，生成的文件可能会比原文件更大或更小。此外，由于 FTP 为了通用性而先转换为中性表示法，即使在两个 UNIX 系统之间传输 ASCII 文件，每个 LF 也会在传输前被改为 CR+LF，再由接收端改回 LF。这种做法效率略低，但影响不大。

It’s very important that the correct data type be specified with the appropriate user command. Sending a text file between dissimilar systems without setting the ASCII mode will result in either a file that cannot be properly read on the destination or one that contains stray characters. Conversely, binary files must be sent in binary mode. If you send something like a ZIP file or a JPG graphic in ASCII mode, the FTP software will think it is a text file. It will treat the file as if it were text, and each time it encounters bytes in the file that look like CR, LF, or CR+LF, it will convert them, which you do not want. (Having the wrong data type set is a leading cause of corrupted files when using FTP to move files between PCs and UNIX systems. I know from experience!)

> 通过相应的用户命令指定正确的数据类型非常重要。如果在不同系统间传输文本文件时未设置 ASCII 模式，会导致文件在目标系统上无法正确读取，或包含多余的杂乱字符。相反，二进制文件必须以二进制模式发送。如果你以 ASCII 模式发送 ZIP 文件或 JPG 图片之类的文件，FTP 软件会将其误认为文本文件，并按文本方式处理——每当遇到看起来像 CR、LF 或 CR+LF 的字节时，它就会对其进行转换，而这绝非你所希望的。（在 PC 与 UNIX 系统间使用 FTP 传输文件时，数据类型设置错误是导致文件损坏的主要原因。我对此深有体会！）

> **[Key Concept / 核心概念]** FTP defines four data types: ASCII, EBCDIC, image, and local. ASCII and EBCDIC are used for text files in the ASCII and EBCDIC character sets, respectively. The image type is used for files with no specific structure. The local type is used for local representation. The ASCII type is important because it allows text files to be transferred successfully between file systems that may use different methods of indicating the end of a line of text. The image type, also called binary, is used for files that must be sent and received byte-for-byte with no transformation, such as executable files, graphics, and files with arbitrary formats.
>
> FTP 定义了四种数据类型：ASCII、EBCDIC、image（图像）和 local（本地）。ASCII 和 EBCDIC 分别用于采用 ASCII 和 EBCDIC 字符集的文本文件。image 类型用于没有特定结构的文件。local 类型用于本地表示法。ASCII 类型之所以重要，是因为它允许文本文件在不同行尾标记方式的文件系统之间成功传输。image 类型也称为 binary（二进制），用于必须逐字节原样收发而不能做任何转换的文件，例如可执行文件、图形文件以及任意格式的文件。

### FTP Format Control / FTP 格式控制

For the ASCII and EBCDIC types, FTP defines an optional parameter called format control, which allows a user to specify a particular representation for how vertical formatting is used to describe a file. The format control option was created to handle files transferred from host devices to printers. It is not used today, to my knowledge (or if it is used, it is used only in special applications).

> 对于 ASCII 和 EBCDIC 类型，FTP 定义了一个名为“格式控制（format control）”的可选参数，允许用户指定一种特定的表示方式，用于说明文件如何进行垂直排版格式化。格式控制选项最初是为了处理从主机设备传输到打印机的文件而创建的。据我所知，该选项如今已不再使用（或者即便使用，也仅限于某些特殊应用中）。

Three options can be used in this control:

> 该控制参数可使用三个选项：

- **Non Print** This is the default, indicating no vertical formatting.

> **Non Print（非打印）** 这是默认选项，表示不进行垂直格式化。

- **Telnet Format** The file uses vertical format control characters, as specified in the Telnet Protocol.

> **Telnet Format（Telnet 格式）** 文件使用 Telnet 协议中规定的垂直格式控制字符。

- **Carriage Control/FORTRAN** The file uses format control characters given as the first character of each line, as specified for the FORTRAN programming language.

> **Carriage Control/FORTRAN（回车控制/FORTRAN）** 文件将每行的第一个字符作为格式控制字符，遵循 FORTRAN 编程语言的规定。

### FTP Data Structures / FTP 数据结构

In addition to specifying a file’s data type, it is also possible to specify the file’s data structure in three ways:

> 除了指定文件的数据类型外，还可以按以下三种方式指定文件的数据结构：

- **File Structure** The file is a contiguous stream of bytes with no internal structure. This is the default and is used for most types of files.

> **File Structure（文件结构）** 文件是连续的字节流，没有内部结构。这是默认设置，用于大多数类型的文件。

- **Record Structure** The file consists of a set of sequential records, each of which is delimited by an end-of-record marker. The record structure can be used for ASCII text files, but these are more commonly sent with the regular file structure using the ASCII data type.

> **Record Structure（记录结构）** 文件由一组顺序记录组成，每条记录都由记录结束标记分隔。记录结构可用于 ASCII 文本文件，但这类文件更常使用 ASCII 数据类型并配合常规的文件结构进行发送。

- **Page Structure** The file contains a set of special indexed data pages. This structure is not commonly used; it was initially created for a now archaic type of computer used in the early ARPAnet.

> **Page Structure（页结构）** 文件包含一组特殊的索引数据页。这种结构不常使用，它最初是为早期 ARPAnet 中一种如今已淘汰的计算机类型而创建的。

## FTP Internal Command Groups and Protocol Commands / FTP 内部命令组与协议命令

Once a connection is established between an FTP server and user, all communication to manage the operation of the protocol takes place over the control channel. The user-PI sends protocol commands to the server-PI, which processes them and takes appropriate action. The server-PI responds with reply codes to tell the user-PI the result of the commands it issued and convey other important information.

> 一旦 FTP 服务器与用户之间建立连接，所有用于管理协议运行的通信都通过控制通道进行。用户协议解释器（user-PI）向服务器协议解释器（server-PI）发送协议命令，后者对命令进行处理并采取相应操作。server-PI 会返回响应码，告知 user-PI 所发命令的执行结果，并传递其他重要信息。

Interestingly, the actual transmission of FTP commands over the control channel is done using specifications based on the Telnet Protocol. You may recall from the “FTP Overview, History, and Standards” section earlier in this chapter that Telnet and FTP are two of the very oldest TCP/IP applications, the former being for direct network use and the latter for indirect resource access. They were developed at around the same time, and setting up the FTP control channel to act as a type of Telnet connection is a good example of how Internet standards try not to reinvent the wheel.

> 有趣的是，FTP 命令在控制通道上的实际传输采用的是基于 Telnet 协议的规范。你可能还记得本章前面“FTP 概述、历史与标准”一节提到过，Telnet 和 FTP 是两个最古老的 TCP/IP 应用，前者用于直接网络使用，后者用于间接资源访问。它们几乎在同一时期开发，将 FTP 控制通道设计为类似 Telnet 连接的形式，正是互联网标准力求避免重复造轮子的一个典型例子。

### FTP Command Groups and Commands / FTP 命令组与命令

Each command is identified by a short, three- or four-letter command code for convenience, and the command performs a specific task in the overall functionality of FTP. Several dozen of these protocol commands are available, and to help organize them, the FTP standard categorizes them into three groups, based on overall function type:

> 为便于使用，每条命令都由一个简短的三字母或四字母命令码标识，并在 FTP 的整体功能中执行特定任务。这类协议命令共有数十条，为了便于组织，FTP 标准根据总体功能类型将它们划分为三组：

- **Access Control Commands** Commands that are part of the user login and authentication process, are used for resource access, or are part of general session control. See Table 72-1.

> **访问控制命令（Access Control Commands）** 属于用户登录与身份认证过程、用于资源访问或常规会话控制的命令。参见表 72-1。

- **Transfer Parameter Commands** Commands that specify parameters for how data transfers should occur. For example, commands in this group specify the data type of a file to be sent, indicate whether passive or active data connections will be used, and so forth. See Table 72-2.

> **传输参数命令（Transfer Parameter Commands）** 用于指定数据传输方式参数的命令。例如，这一组中的命令可指定待发送文件的数据类型、指明是使用被动还是主动数据连接等。参见表 72-2。

- **FTP Service Commands** Commands that actually perform file operations, such as sending and receiving files, and to implement support functions, such as deleting or renaming files. This is the largest group. See Table 72-3.

> **FTP 服务命令（FTP Service Commands）** 实际执行文件操作（如发送和接收文件）以及实现辅助功能（如删除或重命名文件）的命令。这是最大的一组。参见表 72-3。

> **[Key Concept / 核心概念]** FTP operation is controlled through the issuing of protocol commands from the FTP client to the FTP server. Each command has a three- or four-letter command code that indicates its function. The commands are organized into three groups: access control commands used for login and general session control, transfer parameter commands that control how transfers are performed, and FTP service commands that are used to perform actual file operations.
>
> FTP 的运行通过 FTP 客户端向 FTP 服务器发送协议命令来控制。每条命令都有一个三字母或四字母的命令码以表明其功能。这些命令分为三组：用于登录和常规会话控制的访问控制命令、控制传输执行方式的传输参数命令，以及用于执行实际文件操作的 FTP 服务命令。

Since the commands are based on the Telnet specifications, they are sent as plain text, as specified by Telnet’s Network Virtual Terminal (NVT) conventions. Tables 72-1, 72-2, and 72-3 list and describe the FTP internal protocol commands in the access control, transfer parameters, and service command groups. They are shown in the order that they appear in the FTP standard (RFC 959).

> 由于这些命令基于 Telnet 规范，它们会按照 Telnet 的网络虚拟终端（NVT）约定以纯文本形式发送。表 72-1、表 72-2 和表 72-3 分别列出并描述了访问控制组、传输参数组和服务命令组中的 FTP 内部协议命令，其排列顺序与 FTP 标准（RFC 959）中的出现顺序一致。

![Table 72-1: FTP Access Control Commands / 表 72-1：FTP 访问控制命令](images/table_72_1.png)

![Table 72-2: FTP Transfer Parameter Commands / 表 72-2：FTP 传输参数命令](images/table_72_2.png)

![Table 72-3: FTP Protocol Service Commands / 表 72-3：FTP 协议服务命令](images/table_72_3.png)

![Table 72-3: FTP Protocol Service Commands (continued) / 表 72-3：FTP 协议服务命令（续）](images/table_72_3_cont.png)

> **[Note / 说明]** FTP commands are not case-sensitive, but they have been shown in uppercase for clarity in Tables 72-1, 72-2, and 72-3.
>
> FTP 命令不区分大小写，但为了清晰起见，表 72-1、表 72-2 和表 72-3 中均以大写形式显示。

FTP commands are all sent between FTP elements; they are not usually issued directly by users. Instead, a special set of user commands is employed for this purpose. The FTP user interface implements the link between the user and the user-FTP process, including the translation of user commands into FTP commands. We’ll explore these commands later in this chapter.

> 所有 FTP 命令都是在 FTP 各组件之间发送的，通常不会由用户直接发出。相反，用户使用的是另一组专门的用户命令。FTP 用户界面负责实现用户与 user-FTP 进程之间的连接，其中包括将用户命令翻译为 FTP 协议命令。我们将在本章稍后探讨这些命令。

## FTP Replies / FTP 响应

Each time the user-PI sends a command to the server-PI over the control connection, the server sends back a reply. FTP replies serve three main purposes:

> 每当 user-PI 通过控制连接向 server-PI 发送一条命令时，服务器都会发回一条响应。FTP 响应主要有三个用途：

- They serve as confirmation that the server received a command.

> 它们用于确认服务器已经收到命令。

- They tell the user device whether or not the command was accepted, and if an error occurred, what it was.

> 它们告知用户设备命令是否被接受；如果发生错误，还会说明错误是什么。

- They communicate various types of information to the user of the session, such as the status of a transfer.

> 它们向会话用户传达各种信息，例如传输状态。

### Advantages of Using Both Text and Numeric Replies / 同时使用文本与数字响应的优势

For a human user, a string of reply text would be sufficient to satisfy the requirements just mentioned, and FTP replies do include descriptive text. But having only a text string would make it difficult or impossible for FTP software on the client side to interpret results coming from the server. FTP was designed to allow software applications to interact with each other over the FTP command link. For this reason, the protocol’s reply system uses reply codes.

> 对于人类用户而言，一段响应文本字符串就足以满足上述需求，而且 FTP 响应确实包含描述性文本。但是，如果只有文本字符串，客户端的 FTP 软件就会很难甚至无法解释服务器返回的结果。FTP 的设计初衷是允许软件应用通过 FTP 命令链路相互交互。因此，该协议的响应系统采用了响应码（reply code）。

FTP reply codes are three-digit numeric responses that can be easily interpreted by a computer program. They are also useful for human users who are familiar with FTP, because they communicate at a glance the results of various operations. While each FTP server implementation may differ in the text sent for each type of reply, the reply codes are used in a consistent manner based on the specifications of the FTP standard. It is, therefore, the codes that are examined to determine the results of a command; the text is just descriptive.

> FTP 响应码是三位数字响应，计算机程序可以轻松解析它们。对于熟悉 FTP 的人类用户来说，响应码也很有用，因为它们能让人一眼看出各种操作的结果。尽管不同的 FTP 服务器实现对各类响应所发送的文本可能有所不同，但响应码是严格遵循 FTP 标准规范统一使用的。因此，判断命令结果时检查的是响应码，文本仅起到描述作用。

### Reply Code Structure and Digit Interpretation / 响应码结构与各位数字含义

To make reply codes even more useful, they are not just assigned in a linear or random order. Rather, a special encoding scheme is used, in which each code has three digits that each communicate a particular type of information and categorize replies. A code can be considered to be of the form xyz, where x is the first digit, y is the second, and z is the third.

> 为了让响应码更加实用，它们并不是按线性或随机顺序分配的，而是采用了一种特殊的编码方案：每个响应码由三位数字组成，每一位都传达特定类型的信息并对响应进行分类。响应码可视为 xyz 的形式，其中 x 是第一位数字，y 是第二位，z 是第三位。

The first digit indicates the success or failure of the command in general terms, whether a successful command is complete or incomplete, and whether or not an unsuccessful command should be retried. Table 72-4 shows the possible values.

> 第一位数字从总体上指示命令是成功还是失败、成功的命令是已完成还是尚未完成，以及失败的命令是否应重试。表 72-4 显示了可能的取值。

![Table 72-4: FTP Reply Code Format: First Digit Interpretation / 表 72-4：FTP 响应码格式：第一位数字含义](images/table_72_4.png)

The second digit of the reply code is used to categorize messages into functional groups. These groups are shown in Table 72-5.

> 响应码的第二位数字用于将消息划分到不同的功能组中。这些组如表 72-5 所示。

![Table 72-5: FTP Reply Code Format: Second Digit Interpretation / 表 72-5：FTP 响应码格式：第二位数字含义](images/table_72_5.png)

The third digit indicates a specific type of message within each of the functional groups described by the second digit. The third digit allows each functional group to have ten different reply codes for each reply type given by the first code digit (preliminary success, transient failure, and so on).

> 第三位数字表示在第二位数字所描述的各个功能组内的具体消息类型。对于第一位数字给出的每种响应类型（初步成功、临时失败等），第三位数字使每个功能组最多可以拥有十个不同的响应码。

These x, y, and z digit meanings are combined to make specific reply codes. For example, consider reply code 530, diagrammed in Figure 72-5. The first digit tells you that this is a permanent negative reply, and the second indicates that it is related to login or accounting. (It is, in fact, an error message received when a login fails.) The third digit tells you the specific type of error that has occurred.

> 这些 x、y 和 z 数字的含义组合起来构成具体的响应码。例如，考虑图 72-5 中图示的响应码 530。第一位数字告诉你这是一个永久性否定响应，第二位数字表明它与登录或记账有关（实际上，这是登录失败时收到的错误消息）。第三位数字则说明所发生的具体错误类型。

![Figure 72-5: FTP reply code format / 图 72-5：FTP 响应码格式](images/fig_72_5.png)

*Figure 72-5: FTP reply code format This diagram shows how the three-digit FTP reply code format is interpreted. In reply code 530, the 5 indicates a permanent error, the 3 specifies that the error is related to authentication or accounting, and the 0 is the specific error type. A similar method is used for reply codes in many other TCP/IP application protocols, including the Simple Mail Transfer Protocol (SMTP) and Hypertext Transfer Protocol (HTTP).*

*图 72-5：FTP 响应码格式　本图展示了三位 FTP 响应码格式的解析方式。在响应码 530 中，5 表示永久性错误，3 指定该错误与身份认证或记账有关，0 则是具体的错误类型。许多其他 TCP/IP 应用协议也采用了类似的响应码机制，包括简单邮件传输协议（SMTP）和超文本传输协议（HTTP）。*

Using encoded reply codes allows the code itself to communicate information immediately and provides a way of keeping different types of responses organized. This idea was adapted for use by several other application protocols, including the Simple Mail Transfer Protocol (SMTP) for email, the Network News Transfer Protocol (NNTP) for network news, and the Hypertext Transfer Protocol (HTTP) for the World Wide Web.

> 使用编码响应码可以让代码本身立即传达信息，并为不同类型响应的归类组织提供了方法。这一思路后来被其他多个应用协议采用，包括用于电子邮件的简单邮件传输协议（SMTP）、用于网络新闻的网络新闻传输协议（NNTP）以及用于万维网的超文本传输协议（HTTP）。

Table 72-6 contains a list of some of the more common FTP reply codes taken from RFC 959. They are shown in numerical order, along with the reply text presented as typical in that document and additional descriptive information as needed.

> 表 72-6 列出了取自 RFC 959 的一些较常见的 FTP 响应码。它们按数字顺序排列，并附有该文档中给出的典型响应文本以及必要的补充说明信息。

![Table 72-6: FTP Reply Codes / 表 72-6：FTP 响应码](images/table_72_6.png)

![Table 72-6: FTP Reply Codes (continued) / 表 72-6：FTP 响应码（续）](images/table_72_6_cont.png)

![Table 72-6: FTP Reply Codes (continued) / 表 72-6：FTP 响应码（续）](images/table_72_6_cont2.png)

> **[Key Concept / 核心概念]** Each command sent by the FTP client results in a reply sent by the FTP server. FTP replies consist of a three-digit numeric reply code, along with a line of descriptive text. The reply code serves to standardize FTP replies, both so they can be interpreted by client software and so experienced users can see at a glance the results of a command. The reply code is structured so that the first two digits indicate the type of reply and to what category it belongs.
>
> FTP 客户端发送的每条命令都会促使 FTP 服务器发回一条响应。FTP 响应由一个三位数字的响应码以及一行描述性文本组成。响应码用于标准化 FTP 响应，既方便客户端软件解析，也方便有经验的用户一眼看出命令的执行结果。响应码的结构设计使得前两位数字即可表明响应的类型及其所属类别。

### FTP Multiple-Line Text Replies / FTP 多行文本响应

It is possible for a reply to contain more than one line of text. In this case, each line starts with the reply code, and all lines but the last have a hyphen between the reply code and the reply text, to indicate that the reply continues. The last line includes a space between the reply code and reply text, just like a single-line reply. This facility is often used to provide additional response information after a user logs in, via the 230 reply code. Listing 72-1 contains an example.

> 一条响应也可能包含多行文本。在这种情况下，每一行都以响应码开头；除最后一行外，所有行在响应码与响应文本之间都带有一个连字符（`-`），以表明响应尚未结束。最后一行在响应码与响应文本之间使用空格，与单行响应相同。这一机制常用于用户登录后通过 230 响应码提供额外的响应信息。清单 72-1 给出了一个示例。

```text
230-Welcome user to FTP server jabberwockynocky.
230-
230-You are user #17 of 100 simultaneous users allowed.
230-
230-
230-Please see the file "faq.txt" for help using this server.
230-
230 Logged in.
```

Listing 72-1: FTP multiple-line text reply example

> 清单 72-1：FTP 多行文本响应示例

As I mentioned, the actual text string for each reply code is implementation-specific. You can sometimes find some rather humorous text strings associated with some of these error messages. For example, I tried some commands using the FreeBSD FTP client on one of my Internet accounts. I tried to send or receive a file before I was logged in, and it didn’t return an error like “Requested action not taken. File unavailable.” Instead, it told me this: “Login first, then I might let you do that.”

> 正如我所提到的，每个响应码对应的实际文本字符串取决于具体实现。有时你会在某些错误消息中看到相当幽默的文本字符串。例如，我曾在一个互联网账号上使用 FreeBSD FTP 客户端测试过几条命令：在登录之前就尝试发送或接收文件，它并没有返回类似“Requested action not taken. File unavailable.（未执行请求的操作，文件不可用）”的错误，而是告诉我：“Login first, then I might let you do that.（先登录，然后我才可能让你那么做。）”

## FTP User Interface and User Commands / FTP 用户界面与用户命令

The FTP command set provides a rich, complete set of instructions for implementing FTP. A human user could employ these commands to perform file-transfer functions directly with an FTP server. But to do this, the user must have an intimate knowledge of how FTP works. The user must know exactly which commands to send at which time, and in what order.

> FTP 命令集为实现 FTP 提供了一套丰富而完整的指令。人类用户也可以直接使用这些命令与 FTP 服务器执行文件传输功能。但要做到这一点，用户必须对 FTP 的工作原理有深入的了解，必须准确知道在何时发送哪些命令，以及按什么顺序发送。

Gaining knowledge of internal FTP commands might be a reasonable assignment for an internetworking expert, but not for a typical TCP/IP application user. For this reason, the FTP protocol defines an additional protocol component as part of the user-FTP process: the FTP user interface. It provides three main benefits to the FTP user:

> 掌握内部 FTP 命令对于网络互联专家而言或许是合理的要求，但对于普通的 TCP/IP 应用用户则并非如此。因此，FTP 协议在 user-FTP 进程中定义了一个额外的协议组件：FTP 用户界面。它为 FTP 用户提供了三大好处：

- **User Friendliness** The FTP user interface presents FTP to the human user in a way that is easier and simpler to use than issuing protocol commands. Instead of requiring the knowledge of all those four-letter codes, the user interface can allow functions to be performed with more intuitive human-language commands. For example, we can say get a file instead of having to use the command RETR.

> **用户友好性（User Friendliness）** FTP 用户界面以比直接发送协议命令更简单易用的方式向人类用户呈现 FTP。它不需要用户记住所有那些四字母代码，而是允许使用更直观的人类语言命令来执行功能。例如，我们可以输入 `get` 来获取文件，而不必使用 `RETR` 命令。

- **Customization** The command used to perform a particular function can be customized based on common parlance in the networking industry, without requiring changes to be made to FTP itself. For example, the image transfer mode is now also commonly called binary mode, so a user command called binary has been created to set this mode.

> **可定制性（Customization）** 执行特定功能的命令可以根据网络行业的通用术语进行定制，而无需修改 FTP 本身。例如，image 传输模式如今也常被称为 binary（二进制）模式，因此就创建了一个名为 `binary` 的用户命令来设置该模式。

- **Detail Abstraction and Command Sequence Simplification** A single user command can be made to issue multiple FTP protocol commands, hiding internal FTP details and making the protocol easier to use. In particular, commands that are related to the maintenance of the connection and other overhead issues that users don’t want to deal with can be automated. For example, an FTP client normally issues a PASV or PORT command prior to each data transfer. The user interface can take care of issuing this command automatically prior to a RETR or STOR command when a user tells FTP to get or send a file.

> **细节抽象与命令序列简化（Detail Abstraction and Command Sequence Simplification）** 一条用户命令可以触发多条 FTP 协议命令，从而隐藏 FTP 的内部细节，使协议更易于使用。尤其是与连接维护和其他用户不想处理的开销问题相关的命令，都可以实现自动化。例如，FTP 客户端通常会在每次数据传输前发出 `PASV` 或 `PORT` 命令；当用户指示 FTP 获取或发送文件时，用户界面可以自动在 `RETR` 或 `STOR` 命令之前发出该命令。

### Command-Line and Graphical FTP Interfaces / 命令行与图形化 FTP 界面

Traditionally, FTP clients have used a command-line interface. In this familiar arrangement, an FTP client is invoked and the user is automatically asked for a user name and password to establish an FTP session. Then the user is presented with a command prompt, where the user can type various FTP commands to perform different functions. Text responses from the server are displayed to the user to indicate the results of various commands. Normally, the internal protocol commands (such as PASV and STOR) sent by the client are suppressed to avoid screen clutter, but their display can be enabled in a debug mode.

> 传统上，FTP 客户端采用命令行界面。在这种熟悉的交互方式中，启动 FTP 客户端后，系统会自动提示用户输入用户名和密码以建立 FTP 会话。随后屏幕上会出现命令提示符，用户可以在其中输入各种 FTP 命令来执行不同功能。来自服务器的文本响应会显示给用户，以表明各项命令的结果。通常，为了避免屏幕杂乱，客户端发送的内部协议命令（如 `PASV` 和 `STOR`）会被隐藏，但在调试（debug）模式下可以启用其显示。

Command-line utilities are efficient, but some folks don’t care for them. They are rather “old school” in the context of modern graphical operating systems and applications. Thus, many modern FTP clients are graphical in nature. They allow actions to be performed by the user clicking buttons instead of typing commands. Some FTP clients allow files to be transferred by dragging and dropping from a local file system display to one on a remote server. These make FTP even easier to use.

> 命令行工具非常高效，但有些人并不喜欢它们。在现代图形化操作系统和应用的背景下，它们显得颇为“老派”。因此，许多现代 FTP 客户端都是图形化的，允许用户通过点击按钮而不是输入命令来执行操作。某些 FTP 客户端还允许通过将文件从本地文件系统视图拖放到远程服务器视图中来传输文件。这些设计使 FTP 更加易于使用。

> **[Key Concept / 核心概念]** The FTP user interface is the component on the FTP client that acts as an intermediary between the human user and the FTP software. The existence of the user interface allows FTP to be used in a friendly manner without requiring knowledge of FTP’s internal protocol commands. Most FTP software uses either a command-line interface that understands English-like user commands or a graphical interface, where mouse clicks and other graphical operations are translated into FTP commands.
>
> FTP 用户界面是 FTP 客户端上的一个组件，充当人类用户与 FTP 软件之间的中介。用户界面的存在使用户能够以友好的方式使用 FTP，而无需了解 FTP 的内部协议命令。大多数 FTP 软件要么使用能够理解类英语用户命令的命令行界面，要么使用图形界面，将鼠标点击和其他图形操作翻译为 FTP 命令。

### Typical FTP User Commands / 典型 FTP 用户命令

To discover the specific commands supported by an FTP client, consult its documentation. In a command-line client, you can enter the command `?` to see a list of supported commands. Table 72-7 shows some of the common commands encountered in typical FTP command-line clients, along with the typical parameters they require.

> 要了解某个 FTP 客户端支持的具体命令，请参阅其文档。在命令行客户端中，可以输入命令 `?` 来查看受支持的命令列表。表 72-7 显示了典型 FTP 命令行客户端中常见的一些命令及其通常所需的参数。

Note how many of these commands are actually synonyms, such as `bye`, `exit`, and `quit`. Similarly, you can use the command `type ascii` to set the ASCII data type or use the `ascii` command. This is all done for the user’s convenience and is one of the benefits of having a flexible user interface that is distinct from the FTP command set.

> 请注意，其中有许多命令实际上是同义词，例如 `bye`、`exit` 和 `quit`。类似地，你既可以使用 `type ascii` 命令来设置 ASCII 数据类型，也可以使用 `ascii` 命令。这些设计都是为了方便用户，也是拥有独立于 FTP 命令集的灵活用户界面所带来的好处之一。

Finally, an alternative way of using FTP is through the specification of an FTP Uniform Resource Locator (URL). While FTP is at its heart an interactive system, FTP URLs allow simple functions, such as retrieving a single file, to be done quickly and easily. They also allow FTP file references to be integrated with hypertext (World Wide Web) documents. See “URL Schemes and Scheme-Specific Syntaxes” in Chapter 70 for more on how FTP uses URLs.

> 最后，使用 FTP 的另一种方式是通过指定 FTP 统一资源定位符（URL）。虽然 FTP 本质上是一个交互式系统，但 FTP URL 允许快速轻松地完成简单操作（例如获取单个文件）。它们还使得 FTP 文件引用能够与超文本（万维网）文档集成在一起。有关 FTP 如何使用 URL 的更多信息，请参阅第 70 章中的“URL 方案与特定方案语法”。

![Table 72-7: Common FTP User Commands / 表 72-7：常用 FTP 用户命令](images/table_72_7.png)

![Table 72-7: Common FTP User Commands (continued) / 表 72-7：常用 FTP 用户命令（续）](images/table_72_7_cont.png)

![Table 72-7: Common FTP User Commands (continued) / 表 72-7：常用 FTP 用户命令（续）](images/table_72_7_cont2.png)

## Sample FTP Session / FTP 会话示例

Having now seen all the details of how FTP works, let’s tie everything together by looking at a sample FTP session between an FTP client and server, to see FTP commands and replies in action. In this example, I will invoke FTP from a client to retrieve a text file from an FTP server, and then I’ll delete the file from the server and the directory that contained it. In the process, I will issue some additional commands to illustrate more of how FTP works. I will enable debug mode in the FTP client so that for each user command, you can see the actual FTP commands generated.

> 在了解了 FTP 工作原理的所有细节之后，让我们通过查看一个 FTP 客户端与服务器之间的会话示例，将所有内容串联起来，看看实际的 FTP 命令与响应是如何交互的。在这个示例中，我将从客户端启动 FTP，从 FTP 服务器获取一个文本文件，然后删除服务器上的该文件及其所在目录。在此过程中，我还会发出一些额外的命令，以更全面地演示 FTP 的工作方式。我将在 FTP 客户端中启用调试模式，这样对于每条用户命令，你都能看到实际生成的 FTP 协议命令。

Table 72-8 shows the sample FTP session, slightly simplified. The first column contains commands entered by the user (that’s me, of course) on the FTP client. The second shows the actual protocol command(s) sent to the FTP server in highlighted text and the reply returned from the server to the client in plain text. The third column contains descriptive comments.

> 表 72-8 展示了这个略加简化的 FTP 会话示例。第一列包含用户在 FTP 客户端上输入的命令（当然就是我本人）。第二列以高亮文本显示发送给 FTP 服务器的实际协议命令，并以普通文本显示服务器返回给客户端的响应。第三列包含说明性注释。

![Table 72-8: Sample FTP Session / 表 72-8：FTP 会话示例](images/table_72_8.png)

![Table 72-8: Sample FTP Session (continued) / 表 72-8：FTP 会话示例（续）](images/table_72_8_cont.png)

# Chapter 73: Trivial File Transfer Protocol (TFTP) / 第 73 章：简单文件传输协议（TFTP）

In Chapter 72, you saw how the File Transfer Protocol (FTP) implements a full set of commands and reply functionalities that enables a user to perform a wide range of file movement and manipulation tasks. Although FTP is ideal as a general-purpose protocol for file transfer between computers, on certain types of hardware, it is too complex to implement easily and provides more capabilities than are really needed. In cases where only the most basic file transfer functions are required while simplicity and small program size is of paramount importance, a companion to FTP called the Trivial File Transfer Protocol (TFTP) can be used.

> 在第 72 章中，你已经看到文件传输协议（FTP）如何实现一整套命令和应答功能，使用户能够执行各种文件移动与操作任务。虽然 FTP 非常适合作为计算机之间通用的文件传输协议，但在某些类型的硬件上，它过于复杂而难以轻松实现，并且提供的功能远远超出了实际需要。在只需要最基本的文件传输功能、且简单性和小巧的程序体积至关重要的情况下，可以使用 FTP 的配套协议——简单文件传输协议（TFTP）。

This chapter provides a description of the operation of TFTP, beginning with an overview description of the protocol, its history and motivation, and the relevant standards that describe it. I discuss its operation in general terms, cover how TFTP clients and servers communicate, and explain TFTP messaging in detail. I then discuss TFTP options and the TFTP option negotiation mechanism. The chapter concludes by showing the various TFTP message formats.

> 本章将介绍 TFTP 的工作原理，首先概述该协议、其历史背景与设计动机，以及描述它的相关标准。接着我会从总体上讨论其运行机制，涵盖 TFTP 客户端与服务器之间的通信方式，并详细解释 TFTP 报文机制。随后我会讨论 TFTP 选项以及 TFTP 选项协商机制。本章最后将展示各种 TFTP 报文格式。

> **[Background Information / 背景信息]** While TFTP is a distinct protocol from FTP, explaining the former is easier when the reader is familiar with the latter. I assume that the reader has some understanding of FTP, since it is the more commonly used protocol. If you have come to this chapter prior to reading Chapter 72, I recommend at least reading the section “FTP Overview, History, and Standards” in that chapter before proceeding here.
>
> 虽然 TFTP 是与 FTP 不同的协议，但如果读者熟悉 FTP，理解 TFTP 会更容易。由于 FTP 是更常用的协议，我假定读者对 FTP 有一定了解。如果你在阅读第 72 章之前就来到了本章，建议你在继续阅读之前，至少先阅读第 72 章中的“FTP Overview, History, and Standards（FTP 概述、历史与标准）”一节。

## TFTP Overview, History, and Standards / TFTP 概述、历史与标准

FTP is the main protocol used for the majority of general file transfers in TCP/IP internetworks. One of the objectives of the designers of FTP was to keep the protocol relatively simple, but that was possible only to a limited extent. To enable the protocol to be useful in a variety of cases and between many kinds of devices, FTP needed a fairly large set of features and capabilities. As a result, while FTP is not as complex as certain other protocols, it is still fairly complicated in a number of respects.

> FTP 是 TCP/IP 互联网中绝大多数通用文件传输所使用的主要协议。FTP 设计者的目标之一是让协议保持相对简单，但这只能在有限的程度上实现。为了使协议在各种场景和多种设备之间都能发挥作用，FTP 需要相当多的特性和功能。因此，虽然 FTP 不像某些其他协议那样复杂，但它在许多方面仍然相当繁琐。

### Why TFTP Was Needed / 为何需要 TFTP

The complexity of FTP is partly due to the protocol itself, with its dozens of commands and reply codes, and partly due to the need of using TCP for connections and data transport. The reliance on TCP means that any device wanting to use FTP needs not only the FTP program but a full TCP implementation as well. It must handle FTP’s need for simultaneous data and control channel connections and other requirements.

> FTP 的复杂性一方面源于协议本身（包含数十条命令和应答码），另一方面源于它需要使用 TCP 来建立连接和传输数据。对 TCP 的依赖意味着任何想要使用 FTP 的设备不仅需要 FTP 程序，还需要完整的 TCP 实现。它必须处理 FTP 对同时维持数据通道和控制通道连接的需求以及其他要求。

For a conventional computer, such as a regular PC, Macintosh, or UNIX workstation, none of this is really an issue, especially with today’s large hard disks and fast, cheap memory. But remember that FTP was developed more than three decades ago, when hardware was slow and memory was expensive. Furthermore, even today, regular computers are not the only devices used on networks. Some networked devices do not have the capabilities of true computers, but they still need to be able to perform file transfers. For these devices, a full FTP and TCP implementation is a nontrivial matter.

> 对于传统计算机（例如普通 PC、Macintosh 或 UNIX 工作站），这些都不是什么问题，尤其是在如今拥有大容量硬盘以及高速、廉价内存的情况下。但请记住，FTP 开发于三十多年前，那时硬件速度慢且内存昂贵。此外，即使在今天，网络上使用的也不只是普通计算机。某些联网设备并不具备真正计算机的能力，但它们仍然需要能够执行文件传输。对于这些设备而言，实现完整的 FTP 和 TCP 并非易事。

One of the most notable examples of such devices are diskless workstations—computers that have no permanent storage, so when they start up, they cannot read a whole TCP/IP implementation from a hard disk like most computers easily do. They start with only a small amount of built-in software and must obtain configuration information from a server and then download the rest of their software from another network device. The same issue arises for certain other hardware devices with no hard disks.

> 此类设备中最典型的例子之一是无盘工作站——它们没有永久性存储设备，因此在启动时无法像大多数计算机那样轻松地从硬盘读取完整的 TCP/IP 实现。它们启动时只带有一小段内置软件，必须从服务器获取配置信息，然后再从另一个网络设备下载其余软件。某些其他没有硬盘的硬件设备也会遇到同样的问题。

The process of starting up these devices is commonly called bootstrapping and occurs in two phases. First, the workstation is provided with an IP address and other parameters through the use of a host configuration protocol such as the Bootstrap Protocol (BOOTP; see Chapter 60) or the Dynamic Host Control Protocol (DHCP; see Chapters 61 to 64). Second, the client downloads software, such as an operating system and drivers, that let it function on the network like any other device. This requires that the device have the ability to transfer files quickly and easily. The instructions to perform this bootstrapping must fit onto a read-only memory (ROM) chip, and this makes the size of the software an important issue—again, especially many years ago.

> 启动这些设备的过程通常称为自举（bootstrapping），分为两个阶段。第一阶段，通过主机配置协议——例如自举协议（BOOTP；见第 60 章）或动态主机配置协议（DHCP；见第 61 至 64 章）——为工作站分配 IP 地址及其他参数。第二阶段，客户端下载操作系统和驱动程序等软件，使其能够像其他设备一样在网络上正常工作。这要求设备具备快速、简便地传输文件的能力。执行自举所需的指令必须能够放入只读存储器（ROM）芯片中，这使得软件体积成为一个重要问题——同样，这在多年前尤为突出。

The solution to this need was to create a “light” version of FTP that would emphasize small program size and simplicity over functionality. This new protocol, TFTP, was initially developed in the late 1970s and first standardized in 1980. The modern version, TFTP version 2, was documented in RFC 783 in 1981, which was revised and published as RFC 1350, “The TFTP Protocol (Revision 2),” in 1992. This is the current version of the standard.

> 针对这一需求的解决方案是创建一个“轻量级”版本的 FTP，将小巧的程序体积和简单性置于功能性之上。这一新协议即 TFTP，最初开发于 20 世纪 70 年代末，并于 1980 年首次标准化。现代版本 TFTP 第 2 版于 1981 年记录在 RFC 783 中，随后经过修订，于 1992 年作为 RFC 1350《The TFTP Protocol (Revision 2)》（TFTP 协议修订版 2）发布。这就是该标准的现行版本。

### Comparing FTP and TFTP / 比较 FTP 与 TFTP

Probably the best way to understand the relationship between TFTP and FTP is to compare it to the relationship between the Transmission Control Protocol (TCP) and User Datagram Protocol (UDP) at the transport layer. UDP is a simplified, stripped-down alternative to TCP that is used when simplicity is more important than rich functionality. Similarly, TFTP is a greatly simplified version of FTP that allows only basic operations and lacks some of FTP’s fancy capabilities in order to keep its implementation easy (even trivial) and its program size small.

> 理解 TFTP 与 FTP 之间关系的最佳方式，莫过于将其类比为传输层上运输控制协议（TCP）与用户数据报协议（UDP）之间的关系。UDP 是 TCP 的简化、精简替代方案，用于简单性比丰富功能更重要的场合。类似地，TFTP 是 FTP 的大幅简化版本，只允许基本操作，并省去了 FTP 的一些高级功能，以使其实现变得容易（甚至微不足道）且程序体积保持小巧。

Due to its limitations, TFTP is a complement to FTP, not a replacement for it. TFTP is used only when its simplicity is important and its lack of features is not. Its most common application is bootstrapping, as described above, though it can be used for other purposes. One specific application that the TFTP standard describes for the protocol is the transport of electronic mail (email). While the protocol supports this explicitly, TFTP is not generally used for this purpose today.

> 由于自身的局限性，TFTP 是 FTP 的补充，而非替代品。只有在看重简单性且不在意功能缺失的情况下才会使用 TFTP。如前所述，它最常见的应用是自举，尽管它也可以用于其他目的。TFTP 标准中描述的一个具体应用是传输电子邮件（email）。虽然协议明确支持这一用途，但如今通常不会用 TFTP 来传输电子邮件。

FTP and TFTP have significant differences in at least four significant areas:

> FTP 和 TFTP 在至少四个重要方面存在显著差异：

- **Transport** The comparison to TCP and UDP is apt not only based on the features/simplicity trade-off, but because FTP uses TCP for transport while TFTP uses UDP. Like TFTP, UDP is simple, and this makes the two ideal for embedding together as a hardware program set in a network device.

> - **传输层协议**：将其与 TCP 和 UDP 进行类比不仅在功能与简单性的权衡上非常贴切，而且 FTP 实际上使用 TCP 进行传输，而 TFTP 使用 UDP。与 TFTP 一样，UDP 也很简单，这使得两者非常适合作为一套硬件程序一同嵌入到网络设备中。

- **Limited Command Set** FTP includes a rich set of commands to allow files to be sent, received, renamed, deleted, and so forth. TFTP allows files only to be sent and received.

> - **有限的命令集**：FTP 包含丰富的命令集，允许发送、接收、重命名、删除文件等。TFTP 则只允许发送和接收文件。

- **Limited Data Representations** TFTP does not include some of FTP’s fancy data representation options; it allows only simple ASCII or binary file transfers.

> - **有限的数据表示方式**：TFTP 不包含 FTP 的一些高级数据表示选项；它只允许简单的 ASCII 或二进制文件传输。

- **Lack of Authentication** UDP uses no login mechanism or other means of authentication. This is again a simplification, though it means the operators of TFTP servers must severely restrict the files they make available for access. (It is also part of why TFTP specifically does not allow the client to perform dangerous file operations such as deletion.)

> - **缺乏身份验证**：UDP 不使用登录机制或其他身份验证方式。这同样是为了简化，但这意味 TFTP 服务器的运维人员必须严格限制允许访问的文件。（这也是 TFTP 明确不允许客户端执行删除等危险文件操作的部分原因。）

### Overview of TFTP Operation / TFTP 运行机制概述

Communication and messaging in TFTP is very different from FTP because of the different transport layer protocols used by each. FTP makes use of TCP’s rich functionality, including its stream data orientation, to allow it to send bytes of data directly over the FTP data connection. TCP also takes care of reliable delivery of data for FTP, ensuring that files are received correctly. In contrast, since TFTP uses UDP, it must package data into individual messages for both protocol control and data communication. TFTP must also take care of timing transmissions to detect lost datagrams and then retransmitting as needed.

> 由于所使用的传输层协议不同，TFTP 的通信和报文机制与 FTP 截然不同。FTP 利用 TCP 的丰富功能（包括其面向字节流的特性），直接通过 FTP 数据连接发送数据字节。TCP 还负责为 FTP 提供可靠的数据交付，确保文件被正确接收。相比之下，由于 TFTP 使用 UDP，它必须将协议控制和数据通信的内容都打包成一个个独立的报文。TFTP 还必须负责对传输进行计时，以检测丢失的数据报并在需要时重新传输。

TFTP servers allow connections from TFTP clients to perform file send and receive operations. Many hosts that run FTP servers will also run a separate TFTP server module. TFTP users initiate connections by starting a TFTP client program, which generally uses a command-line interface similar to that of many FTP clients; the main difference is the much smaller number of commands in TFTP.

> TFTP 服务器允许 TFTP 客户端发起连接以执行文件发送和接收操作。许多运行 FTP 服务器的主机也会运行一个独立的 TFTP 服务器模块。TFTP 用户通过启动 TFTP 客户端程序来发起连接，该程序通常使用与许多 FTP 客户端类似的命令行界面；主要区别在于 TFTP 中的命令数量要少得多。

> **[Key Concept / 核心概念]** For situations in which the full FTP is either unnecessary or impractical, the simpler Trivial File Transfer Protocol (TFTP) was developed. TFTP is like FTP in that it is used for general file transfer between a client and server device, but it is stripped down in its capabilities. Rather than including a full command set and using TCP for communication, like FTP, TFTP can be used only for reading or writing a single file, and it uses the fast but unreliable UDP for transport. It is often preferred in situations where small files must be transferred quickly and simply, such as for bootstrapping diskless workstations.
>
> 针对不需要或不切实际使用完整 FTP 的场景，人们开发了更简单的简单文件传输协议（TFTP）。TFTP 与 FTP 的相似之处在于它也用于客户端与服务器设备之间的通用文件传输，但功能经过了精简。与包含完整命令集并使用 TCP 通信的 FTP 不同，TFTP 只能用于读取或写入单个文件，并且使用快速但不可靠的 UDP 进行传输。在需要快速、简单地传输小文件的场景（例如无盘工作站的自举）中，人们往往更倾向于使用 TFTP。

The basic operation of TFTP has not changed since RFC 1350 was published, but a new feature was added to the protocol in 1995. RFC 1782, “TFTP Option Extension,” defines a mechanism by which a TFTP client and TFTP server can negotiate certain parameters that will control a file transfer prior to the transfer commencing. This allows more flexibility in how TFTP is used, adding a slight amount of complexity to TFTP, but not a great deal.

> 自 RFC 1350 发布以来，TFTP 的基本运行机制没有发生变化，但在 1995 年该协议新增了一项特性。RFC 1782《TFTP Option Extension》（TFTP 选项扩展）定义了一种机制，使 TFTP 客户端和 TFTP 服务器能够在文件传输开始之前协商用于控制该传输的某些参数。这为 TFTP 的使用提供了更大的灵活性，虽然为 TFTP 增加了一点点复杂性，但幅度不大。

The option extension is backward-compatible with regular TFTP and is used only if both server and client support it. Two subsequent RFCs define the actual options that can be negotiated: RFC 1783, “TFTP Blocksize Option,” and RFC 1784, “TFTP Timeout Interval and Transfer Size Options.” This set of three RFCs (1782, 1783, and 1784) was replaced in 1998 by updated versions in RFCs 2347, 2348, and 2349.

> 该选项扩展向后兼容常规 TFTP，并且仅在服务器和客户端双方都支持时才会使用。随后的两份 RFC 定义了实际可协商的选项：RFC 1783《TFTP Blocksize Option》（TFTP 块大小选项）和 RFC 1784《TFTP Timeout Interval and Transfer Size Options》（TFTP 超时间隔与传输大小选项）。这组三份 RFC（1782、1783 和 1784）于 1998 年被更新版本 RFC 2347、2348 和 2349 所取代。

## TFTP General Operation, Connection Establishment, and Client/Server Communication / TFTP 总体运行、连接建立与客户端/服务器通信

Since the T in TFTP stands for Trivial, and the protocol was specifically designed to be simple, you would think that describing how it works would, in fact, be simple, wouldn’t you? And, actually, that’s pretty much true. TFTP communication is client/server based, as discussed in the overview. The process of transferring a file consists of three main phases:

> 既然 TFTP 中的“T”代表 Trivial（简单），而且该协议是专门为简单而设计的，你可能会觉得描述它的工作原理实际上应该很简单，对吧？事实也确实如此。正如概述中所讨论的，TFTP 通信基于客户端/服务器模式。传输一个文件的过程包含三个主要阶段：

- **Initial Connection** The TFTP client establishes the connection by sending an initial request to the server. The server responds back to the client, and the connection is effectively opened.

> - **初始连接**：TFTP 客户端通过向服务器发送初始请求来建立连接。服务器向客户端作出响应，连接即告实际建立。

- **Data Transfer** Once the connection is established, the client and server exchange TFTP messages. One device sends data, and the other sends acknowledgments.

> - **数据传输**：一旦连接建立，客户端和服务器就交换 TFTP 报文。一方发送数据，另一方发送确认。

- **Connection Termination** When the last TFTP message containing data has been sent and acknowledged, the connection is terminated.

> - **连接终止**：当包含数据的最后一条 TFTP 报文发送完毕并获得确认后，连接即告终止。

### Connection Establishment and Identification / 连接建立与标识

The matter of a connection is somewhat different in TFTP than it is with a protocol like FTP that uses TCP. FTP must establish a connection at the TCP level before anything can be done by FTP itself. TFTP, however, uses the connectionless UDP for transport, so there is no connection in the sense that one exists in TCP. In TFTP, the connection is more in a logical sense, meaning that the client and server are participating in the protocol and exchanging TFTP messages.

> TFTP 中的连接概念与使用 TCP 的 FTP 等协议有所不同。FTP 必须先在 TCP 层建立连接，然后才能执行任何 FTP 本身的操作。然而，TFTP 使用无连接的 UDP 进行传输，因此不存在 TCP 意义上的连接。在 TFTP 中，连接更多是逻辑意义上的，意思是客户端和服务器正在共同参与该协议并交换 TFTP 报文。

The TFTP server listens continuously for requests on well-known UDP port number 69, which is reserved for TFTP. The client chooses for its initial communication an ephemeral port number, as is usually the case in TCP/IP. This port number actually identifies the data transfer and is called a transfer identifier (TID).

> TFTP 服务器持续在为 TFTP 保留的熟知 UDP 端口号 69 上监听请求。与 TCP/IP 中的通常做法一样，客户端在初始通信时会选择一个临时端口号。这个端口号实际上用于标识该次数据传输，称为传输标识符（TID）。

What’s different about TFTP, however, is that the server also selects a pseudorandom TID that it uses for sending responses back to the client; it doesn’t send them from port number 69. This is done because by using a unique client port number and source port number, multiple TFTP exchanges can be conducted simultaneously by a server. Each transfer is identified automatically by the source and destination port number, so there is no need to identify in data messages the transfer to which each block data belongs. This keeps the TFTP header size down, allowing more of each UDP message to contain actual data.

> 然而，TFTP 的不同之处在于，服务器也会选择一个伪随机的 TID 用于向客户端发送响应，而不是从端口号 69 发送响应。这样做的原因是，通过使用唯一的客户端端口号和服务器源端口号，服务器可以同时进行多个 TFTP 交互。每次传输都可以通过源端口号和目的端口号自动标识，因此无需在数据报文中指明每个数据块属于哪一次传输。这减小了 TFTP 报头的大小，使每条 UDP 报文能够承载更多实际数据。

For example, suppose the TFTP client selects a TID of 3145 for its initial message. It would send a UDP transmission from its port 3145 to the server’s port 69. Say the server selects a TID of 1114. It would send its reply from its port 1114 to the client’s port 3145. From then on, the client would send messages back to server port 1114 until the TFTP session was completed.

> 例如，假设 TFTP 客户端为其初始报文选择了 TID 3145，它会从自身的 3145 端口向服务器的 69 端口发送 UDP 传输。假设服务器选择了 TID 1114，它会从自身的 1114 端口向客户端的 3145 端口发送应答。此后，直到该 TFTP 会话结束，客户端都会将报文发往服务器的 1114 端口。

### Lock-Step Client/Server Messaging / 锁定步调的客户端/服务器报文交换

After the initial exchange, the client and server exchange data and acknowledgment messages in lock-step fashion. Each device sends a message for each message it receives: one device sends data messages and waits for acknowledgments; the other sends acknowledgments and waits for data messages. This form of rigid communication is less efficient than allowing the transmitter to fire away with one data message after another, but it is important because it keeps TFTP simple when it comes to an important issue: retransmissions.

> 在初始交互之后，客户端和服务器以锁定步调（lock-step）的方式交换数据报文和确认报文。每台设备每收到一条报文就发送一条报文：一方发送数据报文并等待确认，另一方发送确认报文并等待数据报文。与允许发送方连续不断地发出一连串数据报文相比，这种刻板的通信方式效率较低，但它非常重要，因为在一个关键问题——重传——上，它让 TFTP 保持了简单。

Like all protocols using the unreliable UDP, TFTP has no assurances that any messages sent will actually arrive at their destination, so it must use timers to detect lost transmissions and resend them. What is different about TFTP is that both clients and servers perform retransmission. The device that is sending data messages will resend the data message if it doesn’t receive an acknowledgment in a reasonable period of time; the device sending the acknowledgments will resend the acknowledgment if it doesn’t receive the next data message promptly. The lock-step communication greatly simplifies this process, since each device needs to keep track of only one outstanding message at a time. It also eliminates the need to deal with complications such as reorganizing blocks received out of order (which protocols like FTP rely on TCP to manage).

> 与所有使用不可靠 UDP 的协议一样，TFTP 无法保证发送的任何报文一定能到达目的地，因此它必须使用定时器来检测丢失的传输并重新发送。TFTP 的不同之处在于客户端和服务器双方都会执行重传。发送数据报文的一方如果在合理时间内没有收到确认，就会重新发送该数据报文；发送确认报文的一方如果没有及时收到下一个数据报文，就会重新发送该确认报文。锁定步调的通信方式极大地简化了这一过程，因为每台设备一次只需跟踪一条未完成的报文。它也省去了处理乱序接收数据块重组等复杂问题的需要（而 FTP 等协议是依赖 TCP 来管理这些问题的）。

> **[Key Concept / 核心概念]** Since TFTP uses UDP rather than TCP, no explicit concept of a connection exists as in FTP. A TFTP session instead uses the concept of a logical connection, which is opened when a client sends a request to a server to read or write a file. Communication between the client and server is performed in lock-step fashion: one device sends data messages and receives acknowledgments so it knows the data messages were received; the other sends acknowledgments and receives data messages so it knows the acknowledgments were received.
>
> 由于 TFTP 使用 UDP 而不是 TCP，它不像 FTP 那样存在显式的连接概念。TFTP 会话改用逻辑连接的概念，当客户端向服务器发送读取或写入文件的请求时，逻辑连接即被打开。客户端与服务器之间的通信采用锁定步调方式进行：一方发送数据报文并接收确认，从而知道数据报文已被收到；另一方发送确认并接收数据报文，从而知道确认已被收到。

### Difficulties with TFTP’s Simplified Messaging Mechanism / TFTP 简化报文机制的问题

One of the most important drawbacks with this technique is that while it simplifies communication, it does so at the cost of performance. Since only one message can be in transit at a time, this limits throughput to a maximum of 512 bytes for exchange of messages between the client and server. In contrast, when using FTP, large amounts of data can be pipelined; there is no need to wait for an acknowledgment for the first piece of data before sending the second.

> 这种技术最主要的缺点之一在于，它虽然简化了通信，但却以牺牲性能为代价。由于一次只能有一条报文处于传输中，这将客户端与服务器之间每次报文交换的吞吐量限制在最多 512 字节。相比之下，使用 FTP 时，大量数据可以流水线式传输；无需等待第一份数据的确认就能发送第二份数据。

Another complication is that if a data or an acknowledgment message is resent and the original was not lost but rather just delayed, two copies will show up. The original TFTP rules stated that upon receipt of a duplicate datagram, the device receiving it may resend the current datagram. So, receipt of a duplicate block 2 by a client doing a read would result in the client sending a duplicate acknowledgment for block 2. This would result in two acknowledgments being received by the server, which would in turn send block 3 twice. Then there would be two acknowledgments for block 3, and so on.

> 另一个复杂问题是，如果某个数据报文或确认报文被重传，而原始报文并未丢失、只是延迟到达，那么就会出现两份副本。最初的 TFTP 规则规定，设备在收到重复的数据报时，可以重新发送当前的数据报。因此，正在执行读取操作的客户端如果收到重复的第 2 块数据，就会对第 2 块发送重复的确认。这会导致服务器收到两个确认，进而将第 3 块发送两次。随后第 3 块又会产生两个确认，如此循环往复。

The end result of this is that once the initial duplication occurs, every message thereafter is sent twice. This has been affectionately dubbed the Sorcerer’s Apprentice bug, after the story used as the basis of the famous scene in the movie Fantasia, where Mickey Mouse cuts animated brooms in half only to find that each half comes to life. This problem was fixed by changing the rules so that only the device receiving a duplicate data message may send a duplicate acknowledgment. Receipt of a duplicate acknowledgment does not result in sending a duplicate data message. Since only one of the two devices can send duplicates, this fixes the problem.

> 这样做的最终结果是，一旦发生最初的重复，此后的每一条报文都会被发送两次。这个问题被戏称为“魔法师的学徒（Sorcerer’s Apprentice）”漏洞，典出电影《幻想曲》中那个著名场景的原型故事：米老鼠把施了魔法的扫帚劈成两半，结果每一半都活了过来。通过修改规则，这个问题得到了解决：只有收到重复数据报文的设备才可以发送重复确认；收到重复确认则不会触发发送重复数据报文。由于通信双方中只有一方可以发送重复报文，该问题由此得以修复。

It’s also worth emphasizing that TFTP includes absolutely no security, so no login or authentication process is in place. As mentioned earlier, administrators must use caution in deciding what files to make available via TFTP and in allowing write access to TFTP servers.

> 同样值得强调的是，TFTP 完全不包含任何安全机制，没有登录或身份验证流程。如前所述，管理员在决定通过 TFTP 开放哪些文件以及是否允许对 TFTP 服务器进行写访问时，必须格外谨慎。

## TFTP Detailed Operation and Messaging / TFTP 详细运行与报文机制

You saw earlier that TFTP operation consists of three general steps: initial connection, data transfer, and connection termination. All operations are performed through the exchange of specific TFTP messages. Let’s take a more detailed look now at these three phases of operation and the specifics of TFTP messaging.

> 前面你已经看到，TFTP 的运行由三个总体步骤组成：初始连接、数据传输和连接终止。所有操作都是通过交换特定的 TFTP 报文来完成的。现在让我们更详细地了解一下这三个运行阶段以及 TFTP 报文的具体细节。

### Initial Message Exchange / 初始报文交换

The first message sent by the client to initiate TFTP is either a read request (RRQ) message or a write request (WRQ) message. This message serves implicitly to establish the logical TFTP connection and to indicate whether the file is to be sent from the server to the client (read request) or the client to the server (write request). The message also specifies the type of file transfer to be performed. TFTP supports two transfer modes: netascii mode (ASCII text files as used by the Telnet Protocol) and octet mode (binary files).

> 客户端为启动 TFTP 而发送的第一条报文，要么是读请求（RRQ）报文，要么是写请求（WRQ）报文。该报文隐式地建立逻辑 TFTP 连接，并指明文件是从服务器发送给客户端（读请求），还是从客户端发送给服务器（写请求）。该报文还指定要执行的文件传输类型。TFTP 支持两种传输模式：netascii 模式（Telnet 协议所使用的 ASCII 文本文件）和 octet 模式（二进制文件）。

> **[Note / 说明]** Originally, a third file type option existed, called mail mode, but TFTP was never really designed for transmitting mail and this option is now obsolete.
>
> 最初还存在第三种文件类型选项，称为 mail（邮件）模式，但 TFTP 从未真正为传输邮件而设计，该选项现已废弃。

Assuming no problem occurred with the request (such as a server problem, inability to find the file, and so on), the server will respond with a positive reply. In the case of a read request, the server will immediately send the first data message back to the client. In the case of a write request, the server will send an acknowledgment message to the client, telling it that it may proceed to send the first data message.

> 假设请求没有出现问题（例如服务器故障、找不到文件等），服务器就会返回肯定应答。对于读请求，服务器会立即向客户端发送第一条数据报文。对于写请求，服务器会向客户端发送一条确认报文，通知它可以继续发送第一条数据报文。

After the initial exchange, the client and server exchange data and acknowledgment messages in lock-step fashion as described earlier. For a read, the server sends one data message and waits for an acknowledgment from the client before sending the next one. For a write, the client sends one data message and the server sends an acknowledgment for it, before the client sends the next data message.

> 在初始交互之后，客户端和服务器如前所述以锁定步调的方式交换数据报文和确认报文。对于读操作，服务器发送一条数据报文，等待客户端确认后再发送下一条。对于写操作，客户端发送一条数据报文，服务器对其发送确认后，客户端再发送下一条数据报文。

### Data Block Numbering / 数据块编号

Each data message contains a block of between 0 and 512 bytes of data. The blocks are numbered sequentially, starting with 1. The number of each block is placed in the header of the data message carrying that block and then used in the acknowledgment for that block so the original sender knows it was received. The device sending the data will always send 512 bytes of data at a time for as long as it has enough data to fill the message. When it gets to the end of the file and has fewer than 512 bytes to send, it will send only as many bytes as remain. (Interestingly, this means that if the size of the file is an exact multiple of 512, the last message sent will have zero bytes of data!)

> 每条数据报文包含一个 0 到 512 字节的数据块。数据块从 1 开始按顺序编号。每个数据块的编号都放在承载该数据块的数据报文报头中，并在该数据块的确认报文中原样使用，以便原发送方知道它已被收到。只要还有足够的数据填满报文，发送数据的一方总是每次发送 512 字节。当到达文件末尾且剩余数据不足 512 字节时，它只发送剩余的字节数。（有趣的是，这意味着如果文件大小恰好是 512 的整数倍，那么发送的最后一条报文将包含 0 字节的数据！）

The receipt of a data message with between 0 and 511 bytes of data signals that this is the last data message. Once this is acknowledged, it automatically signals the end of the data transfer. There is no need to terminate the connection explicitly, just as it was not necessary to establish it explicitly.

> 收到包含 0 到 511 字节数据的数据报文，即表明这是最后一条数据报文。一旦该报文得到确认，就自动标志着数据传输结束。与无需显式建立连接一样，此处也无需显式终止连接。

### TFTP Read Process Steps / TFTP 读取流程步骤

Let’s look at an example that shows how TFTP messaging works. Suppose the client wants to read a particular file that is 1200 bytes long. Here are the steps in simplified form (also displayed in Figure 73-1):

> 让我们看一个展示 TFTP 报文如何工作的示例。假设客户端想要读取一个长度为 1200 字节的文件。以下是简化后的步骤（同时也在图 73-1 中展示）：

1. The client sends a read request to the server, specifying the name of the file.

> 1. 客户端向服务器发送读请求，并指定文件名。

2. The server sends back a data message containing block 1, carrying 512 bytes of data.

> 2. 服务器发回包含第 1 块的数据报文，承载 512 字节的数据。

3. The client receives the data and sends back an acknowledgment for block 1.

> 3. 客户端接收该数据，并发回对第 1 块的确认。

4. The server sends block 2, with 512 bytes of data.

> 4. 服务器发送第 2 块，包含 512 字节的数据。

5. The client receives block 2 and sends back an acknowledgment for it.

> 5. 客户端接收第 2 块，并发回确认。

6. The server sends block 3, containing 176 bytes of data. It waits for an acknowledgment before terminating the logical connection.

> 6. 服务器发送第 3 块，包含 176 字节的数据。它在终止逻辑连接前等待确认。

7. The client receives the data and sends an acknowledgment for block 3. Since this data message had fewer than 512 bytes, it knows the file is complete.

> 7. 客户端接收该数据，并发回对第 3 块的确认。由于这条数据报文少于 512 字节，它知道文件已经传输完毕。

8. The server receives the acknowledgment and knows the file was received successfully.

> 8. 服务器收到确认，得知文件已成功接收。

![Figure 73-1: TFTP read process / 图 73-1：TFTP 读取流程](images/fig_73_1.png)

*Figure 73-1: TFTP read process In this example, the client starts the process of reading a file by sending a request for it to the server. The server acknowledges this request by immediately sending a DATA message carrying block 1, containing the first 512 bytes of the file. The client acknowledges this with an ACK message for block 1. The server then sends block 2, containing bytes 513 to 1024, which the client acknowledges. When the client receives block 3, it realizes it has only 176 bytes, which marks it as the last block of the file.*

> *图 73-1：TFTP 读取流程。在此示例中，客户端通过向服务器发送请求来开始读取文件。服务器立即发送承载第 1 块（包含文件前 512 字节）的 DATA 报文以响应此请求。客户端用针对第 1 块的 ACK 报文进行确认。随后服务器发送包含第 513 至 1024 字节的第 2 块，客户端予以确认。当客户端收到第 3 块时，它发现只有 176 字节，从而将其标记为文件的最后一个数据块。*

### TFTP Write Process Steps / TFTP 写入流程步骤

Here are the steps in the same process, but where the client is writing the file (see Figure 73-2):

> 以下是同一过程的步骤，但改为由客户端写入文件（见图 73-2）：

1. The client sends a write request to the server, specifying the name of the file.

> 1. 客户端向服务器发送写请求，并指定文件名。

2. The server sends back an acknowledgment. Since this acknowledgment is prior to the receipt of any data, it uses block 0 in the acknowledgment.

> 2. 服务器发回一条确认。由于该确认发生在收到任何数据之前，它在确认中使用块编号 0。

3. The client sends a data message containing block 1, with 512 bytes of data.

> 3. 客户端发送包含第 1 块的数据报文，带有 512 字节的数据。

4. The server receives the data and sends back an acknowledgment for block 1.

> 4. 服务器接收该数据，并发回对第 1 块的确认。

5. The client sends block 2, containing 512 bytes of data.

> 5. 客户端发送第 2 块，包含 512 字节的数据。

6. The server receives the data and sends back an acknowledgment for block 2.

> 6. 服务器接收该数据，并发回对第 2 块的确认。

7. The client sends block 3, containing 176 bytes of data. It waits for an acknowledgment before terminating the logical connection.

> 7. 客户端发送第 3 块，包含 176 字节的数据。它在终止逻辑连接前等待确认。

8. The server receives block 3 and sends an acknowledgment for it. Since this data message had fewer than 512 bytes, the transfer is done.

> 8. 服务器接收第 3 块并发回确认。由于这条数据报文少于 512 字节，传输就此完成。

9. The client receives the acknowledgment for block 3 and knows the file write was completed successfully.

> 9. 客户端收到对第 3 块的确认，得知文件写入已成功完成。

![Figure 73-2: TFTP write process / 图 73-2：TFTP 写入流程](images/fig_73_2.png)

*Figure 73-2: TFTP write process This example shows the client sending the same 1200-byte file to the server that it read in Figure 73-1. The client sends a write request to the server, which acknowledges it; it uses block 0 to represent acknowledgment of the request prior to receipt of any data. The client then sends blocks of data one at a time, each of which is acknowledged by the server. When the server receives block 3 containing fewer than 512 bytes of data, it knows it has received the whole file.*

> *图 73-2：TFTP 写入流程。此示例展示客户端将图 73-1 中读取的同一个 1200 字节文件发送给服务器。客户端向服务器发送写请求，服务器予以确认；它使用块编号 0 来表示在收到任何数据之前对请求的确认。随后客户端每次发送一个数据块，每个数据块都由服务器确认。当服务器收到包含少于 512 字节数据的第 3 块时，它就知道自己已经收到了整个文件。*

> **[Key Concept / 核心概念]** A TFTP read operation begins with the client sending a read request message to the TFTP server; the server then sends the file in 512-byte data messages, waiting after each one for the client to acknowledge receipt before sending the next. A TFTP write operation starts with a write request sent by the client to the server, which the server acknowledges. The client then sends the file in 512-byte data blocks, waiting after each for the server to acknowledge receipt. In both cases, there is no explicit means by which the end of a transfer is marked; the device receiving the file simply knows the transfer is complete when it receives a data message containing fewer than 512 bytes.
>
> TFTP 读操作从客户端向 TFTP 服务器发送读请求报文开始；随后服务器以 512 字节的数据报文发送文件，每发送一条就等待客户端确认收到后再发送下一条。TFTP 写操作从客户端向服务器发送写请求开始，服务器对此进行确认。随后客户端以 512 字节的数据块发送文件，每发送一个就等待服务器确认收到。在这两种情况下，都没有显式标记传输结束的方式；接收文件的设备只要收到包含少于 512 字节数据的数据报文，就知道传输已经完成。

If a problem is encountered at any stage of the connection establishment or transfer process, a device may reply with an error message instead of a data or acknowledgment message, as appropriate. An error message normally results in the failure of the data transfer; this is one of the prices paid for the simplicity of TFTP.

> 如果在连接建立或传输过程的任何阶段遇到问题，设备可以视情况回复错误报文，而不是数据报文或确认报文。错误报文通常会导致数据传输失败；这就是为 TFTP 的简单性所付出的代价之一。

Each TFTP file transfer proceeds using the process described, which transfers a single file. If another file needs to be sent or received, a new logical communication is established, in a manner analogous to how FTP creates data connections. The main difference is that TFTP has no persistent control connection, as FTP does.

> 每次 TFTP 文件传输都按照上述流程进行，且只传输单个文件。如果需要发送或接收另一个文件，就需要建立新的逻辑通信，这与 FTP 创建数据连接的方式类似。主要区别在于，TFTP 没有像 FTP 那样的持久控制连接。

## TFTP Options and Option Negotiation / TFTP 选项与选项协商

One of the difficulties that designers of simple protocols and applications seem to have is keeping them simple. Many protocols start out small, but over time well-intentioned users suggest improvements that are added slowly but surely. Eventually, the program that was once lean and mean has become, shall we say, “well-marbled.” In the software industry, this is called feature creep and has happened to many protocols and applications.

> 简单协议和应用程序的设计者似乎普遍面临的一个难题，就是如何保持它们的简单性。许多协议起初都很小巧，但随着时间的推移，出于好意的用户会提出改进建议，这些功能被一点一点但确定无疑地加了进去。最终，曾经精干高效的程序就会变得——怎么说呢——“肥腻臃肿”。在软件行业中，这被称为“功能蔓延（feature creep）”，许多协议和应用程序都遭遇过这种情况。

The temptation to add features is especially strong when the program or protocol has few to begin with. Given this, the maintainers of TFTP have done a good job over the years of avoiding this pitfall. However, they did allow one new feature to be added to the protocol in 1995: the “TFTP Option Extension,” which describes how a TFTP client and server can negotiate options before transferring a file.

> 当程序或协议原本功能很少时，添加新特性的诱惑尤其强烈。鉴于此，TFTP 的维护者多年来在避开这一陷阱方面做得相当出色。不过，他们确实在 1995 年允许向该协议添加一项新特性：“TFTP 选项扩展”，它描述了 TFTP 客户端和服务器如何在传输文件之前协商选项。

The reason for adding this capability is that the original TFTP provided no way at all for the client and server to exchange important control information prior to sending a file. This limited the flexibility of the protocol to deal with special cases, such as the transfer of data over unusual network types. The TFTP option negotiation feature allows additional parameters to be exchanged between the client and server that govern how data is transferred. It does this without significantly complicating the protocol and is backward-compatible with normal TFTP. It is used only if both client and server support it, and one device trying to use the feature will not cause problems if the other doesn’t support it.

> 添加这一能力的原因在于，最初的 TFTP 完全没有为客户端和服务器提供在发送文件前交换重要控制信息的途径。这限制了协议处理特殊情况（例如在特殊类型网络上传输数据）的灵活性。TFTP 选项协商功能允许客户端和服务器之间交换用于控制数据传输方式的附加参数。它并没有显著增加协议的复杂性，并且向后兼容普通 TFTP。只有当客户端和服务器双方都支持时才会使用该功能，而且即使一方尝试使用该功能而另一方不支持，也不会造成问题。

### TFTP Option Negotiation Process / TFTP 选项协商过程

The client begins the negotiation by sending a modified TFTP read request or write request message. In addition to the normal information that appears in this message (described in the “TFTP Message Formats” section later in this chapter), a list of options may also be included. Each is specified with an option code and an option value. The names and values are expressed as ASCII strings, terminated by a null character (0 byte). Multiple options may be specified in the request message.

> 客户端通过发送经过修改的 TFTP 读请求或写请求报文来发起协商。除了该报文中通常出现的信息（将在本章稍后的“TFTP 报文格式”一节中描述）之外，还可以包含一个选项列表。每个选项都由一个选项代码和一个选项值指定。名称和值均以 ASCII 字符串表示，并以空字符（0 字节）结尾。请求报文中可以指定多个选项。

The server receives the request containing the options, and if it supports the option extension, it processes them. It then returns a special option acknowledgment (OACK) message to the client, where it lists all the options that the client specified that the server recognizes and accepts. Any options that the client requested but the server rejects are not included in the OACK. The client may use only the options that the server accepts. If the client rejects the server’s response, it may send back an error message (with error code 8) upon receipt of the unacceptable OACK message.

> 服务器收到包含选项的请求后，如果支持选项扩展，就会对它们进行处理。随后，它向客户端返回一条特殊的选项确认（OACK）报文，在其中列出客户端所指定、且服务器能够识别并接受的所有选项。客户端请求但被服务器拒绝的任何选项都不会包含在 OACK 中。客户端只能使用服务器接受的选项。如果客户端拒绝服务器的响应，它在收到不可接受的 OACK 报文后可以发回一条错误报文（错误代码为 8）。

The server may specify an alternative value in its response for certain options, if it recognizes the option but doesn’t like the client’s suggested value. Obviously, if the server doesn’t support options at all, it will ignore the client’s option requests and respond with a data message (for a read) or a regular acknowledgment (for a write) as in normal TFTP.

> 如果服务器识别某个选项但不接受客户端建议的值，它可以在响应中为某些选项指定替代值。显然，如果服务器根本不支持选项，它就会忽略客户端的选项请求，并像普通 TFTP 那样直接回复数据报文（对于读操作）或常规确认报文（对于写操作）。

If the server did send an OACK, the client proceeds to send messages using the regular messaging exchange described in the previous section. In the case of a write, the OACK replaces the regular acknowledgment in the message dialog. In the case of a read, the OACK is the server’s first message instead of the first data block that it would normally send. TFTP doesn’t allow the same device to send two datagrams in a row, so a reply from the client must be received before that first block can be sent. The client does this by sending a regular acknowledgment with a block number of 0 in it—the same form of acknowledgment a server normally sends for a write.

> 如果服务器确实发送了 OACK，客户端就会使用上一节描述的常规报文交互继续发送报文。对于写操作，OACK 在报文对话中取代了常规确认报文。对于读操作，OACK 成为服务器发送的第一条报文，而不是通常情况下要发送的第一个数据块。由于 TFTP 不允许同一台设备连续发送两个数据报，因此必须先收到客户端的应答，才能发送第一个数据块。客户端通过发送一条块编号为 0 的常规确认报文来做到这一点——其形式与服务器通常为写请求发送的确认报文相同。

> **[Key Concept / 核心概念]** TFTP is supposed to be a small and simple protocol, so it includes few extra features. One that it does support is option negotiation, where a TFTP client and server attempt to come to agreement on additional parameters that they will use in transferring a file. The TFTP client includes one or more options in its read request or write request message; the TFTP server then sends an option acknowledgment (OACK) message listing each option the server agrees to use. The use of options when reading a file means that an extra acknowledgment must be sent by the client—to acknowledge the OACK—before the server sends the first block of the file.
>
> TFTP 旨在成为一个小巧、简单的协议，因此很少包含额外功能。它确实支持的一项功能是选项协商，即 TFTP 客户端和服务器尝试就传输文件时要使用的附加参数达成一致。TFTP 客户端在其读请求或写请求报文中包含一个或多个选项；随后 TFTP 服务器发送一条选项确认（OACK）报文，列出服务器同意使用的每个选项。在读取文件时使用选项意味着在服务器发送文件的第一个数据块之前，客户端必须额外发送一条确认报文——用于确认该 OACK。

For review, let’s take a look at each of the four possible cases: read and write, with and without options.

> 作为回顾，让我们来看看四种可能的情况：带选项和不带选项的读操作与写操作。

The initial message exchange for a normal read (without option negotiation), as shown in Figure 73-1, is as follows:

> 如图 73-1 所示，普通读操作（不带选项协商）的初始报文交换如下：

1. Client sends read request.

> 1. 客户端发送读请求。

2. Server sends data block 1.

> 2. 服务器发送数据块 1。

3. Client acknowledges data block 1.

> 3. 客户端确认数据块 1。

And so on . . .

> 以此类推……

With option negotiation, a read is as follows (see Figure 73-3):

> 带选项协商时，读操作如下（见图 73-3）：

1. Client sends read request with options.

> 1. 客户端发送带选项的读请求。

2. Server sends OACK.

> 2. 服务器发送 OACK。

3. Client sends regular acknowledgment for block 0; that is, it acknowledges the OACK.

> 3. 客户端发送针对块 0 的常规确认；即确认该 OACK。

4. Server sends data block 1.

> 4. 服务器发送数据块 1。

5. Client acknowledges data block 1.

> 5. 客户端确认数据块 1。

And so on . . .

> 以此类推……

![Figure 73-3: TFTP read process with option negotiation / 图 73-3：带选项协商的 TFTP 读取流程](images/fig_73_3.png)

*Figure 73-3: TFTP read process with option negotiation This diagram shows the same example illustrated in Figure 73-1, but with one added message exchange used for option negotiation. The client’s initial read request here includes options that it wants to use for this transfer. The server responds not immediately with the first data block, but with an OACK. The client indicates receipt of the OACK by sending an acknowledgment using block 0. The server sends data block 1, and the rest of the exchange proceeds as normal.*

> *图 73-3：带选项协商的 TFTP 读取流程。此图展示了与图 73-1 相同的示例，但增加了一轮用于选项协商的报文交换。客户端的初始读请求在此包含了它希望用于本次传输的选项。服务器没有立即以第一个数据块作出响应，而是回复了一条 OACK。客户端通过发送块编号为 0 的确认来表示已收到 OACK。随后服务器发送数据块 1，其余交互按正常方式继续进行。*

The initial message exchange for a normal write (without option negotiation) is as follows:

> 普通写操作（不带选项协商）的初始报文交换如下：

1. Client sends write request.

> 1. 客户端发送写请求。

2. Server sends acknowledgment.

> 2. 服务器发送确认。

3. Client sends data block 1.

> 3. 客户端发送数据块 1。

4. Server acknowledges data block 1.

> 4. 服务器确认数据块 1。

And so on . . .

> 以此类推……

And here’s a write with option negotiation:

> 以下是带选项协商的写操作：

1. Client sends write request with options.

> 1. 客户端发送带选项的写请求。

2. Server sends option acknowledgment (instead of regular acknowledgment).

> 2. 服务器发送选项确认（取代常规确认）。

3. Client sends data block 1.

> 3. 客户端发送数据块 1。

4. Server acknowledges data block 1.

> 4. 服务器确认数据块 1。

And so on . . .

> 以此类推……

### TFTP Options / TFTP 选项

Table 73-1 contains a summary of the three TFTP options currently defined.

> 表 73-1 汇总了目前已定义的三个 TFTP 选项。

![Table 73-1: TFTP Options / 表 73-1：TFTP 选项](images/table_73_1.png)

## TFTP Message Formats / TFTP 报文格式

Unlike FTP, all communication in TFTP is accomplished in the form of discrete messages that follow a particular message format. The reason why TFTP and FTP are so different in this regard is because of the different transport protocols they use. FTP uses TCP, which allows data to be streamed a byte at a time; FTP also makes use of a dedicated channel for commands. TFTP runs on UDP, which uses a conventional header/data formatting scheme.

> 与 FTP 不同，TFTP 中的所有通信都是以遵循特定格式的离散报文形式完成的。TFTP 和 FTP 在这方面如此不同的原因在于它们使用的传输协议不同。FTP 使用 TCP，允许数据逐字节以流的方式传输；FTP 还使用专用通道来发送命令。TFTP 运行在 UDP 之上，采用传统的报头/数据格式化方案。

The original TFTP standard defines five different types of messages: read request (RRQ), write request (WRQ), data (DATA), acknowledgment (ACK), and error (ERROR). The TFTP option extension feature defines a sixth message: option acknowledgment (OACK). Of these six messages, the first two share the same message format. The only common field in every TFTP message is the operation code (Opcode), which tells the recipient of the message what type it is.

> 最初的 TFTP 标准定义了五种不同类型的报文：读请求（RRQ）、写请求（WRQ）、数据（DATA）、确认（ACK）和错误（ERROR）。TFTP 选项扩展功能定义了第六种报文：选项确认（OACK）。在这六种报文中，前两种共享相同的报文格式。每条 TFTP 报文中唯一共有的字段是操作码（Opcode），它告诉报文接收方这是什么类型的报文。

TFTP’s message formats are different than those used for certain other protocols, because many of the fields in TFTP are variable in length. Usually, variable-length fields in messages are expressed using a preceding length field that specifies the length of the variable-sized field. Instead, TFTP sends such fields as strings of ASCII characters using netascii, the Telnet version of ASCII. The end of the string is marked by a zero byte. The exception to this is the data field in data messages, the content of which depends on the transfer mode.

> TFTP 的报文格式与某些其他协议使用的格式不同，因为 TFTP 中的许多字段长度都是可变的。通常，报文中的可变长字段会通过在前面加一个长度字段来指明其长度。而 TFTP 改用 netascii（Telnet 版本的 ASCII）以 ASCII 字符字符串的形式发送此类字段，字符串的结尾由一个 0 字节标记。唯一的例外是数据报文中的数据字段，其内容取决于传输模式。

The remainder of the chapter contains the details on each of the TFTP messages.

> 本章的其余部分包含每种 TFTP 报文的详细信息。

### Read Request and Write Request Messages / 读请求与写请求报文

These messages use a common message format, described in Table 73-2 and shown graphically in Figure 73-4.

> 这两种报文使用共同的报文格式，如表 73-2 所述并在图 73-4 中以图形方式展示。

![Table 73-2: TFTP RRQ/WRQ Message Format / 表 73-2：TFTP RRQ/WRQ 报文格式](images/table_73_2.png)

![Figure 73-4: TFTP RRQ/WRQ message format / 图 73-4：TFTP RRQ/WRQ 报文格式](images/fig_73_4.png)

*Figure 73-4: TFTP RRQ/WRQ message format*

> *图 73-4：TFTP RRQ/WRQ 报文格式*

### Data Messages / 数据报文

Data blocks are sent using the simplified format shown in Table 73-3 and Figure 73-5.

> 数据块使用表 73-3 和图 73-5 所示的简化格式发送。

![Table 73-3: TFTP Data Message Format / 表 73-3：TFTP 数据报文格式](images/table_73_3.png)

![Figure 73-5: TFTP data message format / 图 73-5：TFTP 数据报文格式](images/fig_73_5.png)

*Figure 73-5: TFTP data message format*

> *图 73-5：TFTP 数据报文格式*

### Acknowledgment Messages / 确认报文

Acknowledgments have the simplest format of any TFTP message, as you can see in Table 73-4 and Figure 73-6.

> 确认报文是所有 TFTP 报文中格式最简单的，如表 73-4 和图 73-6 所示。

![Table 73-4: TFTP Acknowledgment Message Format / 表 73-4：TFTP 确认报文格式](images/table_73_4.png)

![Figure 73-6: TFTP acknowledgment message format / 图 73-6：TFTP 确认报文格式](images/fig_73_6.png)

*Figure 73-6: TFTP acknowledgment message format*

> *图 73-6：TFTP 确认报文格式*

### Error Messages / 错误报文

Error messages can be sent by either the client or server in cases where a problem is detected in the communication. They have the format indicated in Table 73-5 and Figure 73-7.

> 在通信中检测到问题时，客户端或服务器都可以发送错误报文。它们的格式如表 73-5 和图 73-7 所示。

![Table 73-5: TFTP Error Message Format / 表 73-5：TFTP 错误报文格式](images/table_73_5.png)

![Figure 73-7: TFTP error message format / 图 73-7：TFTP 错误报文格式](images/fig_73_7.png)

*Figure 73-7: TFTP error message format*

> *图 73-7：TFTP 错误报文格式*

### Option Acknowledgment Messages / 选项确认报文

OACK messages are used to acknowledge receipt of TFTP options. They are structured as shown in Table 73-6 and Figure 73-8.

> OACK 报文用于确认收到 TFTP 选项。其结构如表 73-6 和图 73-8 所示。

![Table 73-6: TFTP OACK Message Format / 表 73-6：TFTP OACK 报文格式](images/table_73_6.png)

![Figure 73-8: TFTP OACK message format / 图 73-8：TFTP OACK 报文格式](images/fig_73_8.png)

*Figure 73-8: TFTP OACK message format*

> *图 73-8：TFTP OACK 报文格式*
