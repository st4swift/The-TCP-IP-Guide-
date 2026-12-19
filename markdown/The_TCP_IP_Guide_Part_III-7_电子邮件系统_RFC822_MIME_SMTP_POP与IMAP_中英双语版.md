# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第七部分：TCP/IP 电子邮件系统（RFC 822、MIME、SMTP、POP 与 IMAP）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-7: TCP/IP Electronic Mail System (RFC 822, MIME, SMTP, POP & IMAP) — Chapters 74–78 (pp. 1290–1389)

## Table of Contents / 目录

- [Part III-7: TCP/IP Electronic Mail System: Concepts and Protocols / 第 III-7 部分：TCP/IP 电子邮件系统：概念与协议](#part-iii-7-tcpip-electronic-mail-system-concepts-and-protocols-第-iii-7-部分tcpip-电子邮件系统概念与协议)
- [Chapter 74: TCP/IP Electronic Mail System Overview and Concepts / 第 74 章：TCP/IP 电子邮件系统概述与概念](#chapter-74-tcpip-electronic-mail-system-overview-and-concepts-第-74-章tcpip-电子邮件系统概述与概念)
  - [TCP/IP Electronic Mail System Overview and History / TCP/IP 电子邮件系统概述与历史](#tcpip-electronic-mail-system-overview-and-history-tcpip-电子邮件系统概述与历史)
    - [The Early Days of Email / 电子邮件的早期发展](#the-early-days-of-email-电子邮件的早期发展)
    - [History of TCP/IP Email / TCP/IP 电子邮件的历史](#history-of-tcpip-email-tcpip-电子邮件的历史)
    - [Overview of the TCP/IP Email System / TCP/IP 电子邮件系统概述](#overview-of-the-tcpip-email-system-tcpip-电子邮件系统概述)
  - [TCP/IP Email Communication Overview / TCP/IP 电子邮件通信概述](#tcpip-email-communication-overview-tcpip-电子邮件通信概述)
  - [TCP/IP Email Message Communication Model / TCP/IP 电子邮件消息通信模型](#tcpip-email-message-communication-model-tcpip-电子邮件消息通信模型)
  - [Protocol Roles in Email Communication / 电子邮件通信中的协议角色](#protocol-roles-in-email-communication-电子邮件通信中的协议角色)
- [Chapter 75: TCP/IP Electronic Mail Addresses and Addressing / 第 75 章：TCP/IP 电子邮件地址与寻址](#chapter-75-tcpip-electronic-mail-addresses-and-addressing-第-75-章tcpip-电子邮件地址与寻址)
  - [TCP/IP Email Addressing and Address Resolution / TCP/IP 电子邮件寻址与地址解析](#tcpip-email-addressing-and-address-resolution-tcpip-电子邮件寻址与地址解析)
    - [Standard DNS-Based Email Addresses / 基于 DNS 的标准电子邮件地址](#standard-dns-based-email-addresses-基于-dns-的标准电子邮件地址)
    - [Special Requirements of Email Addresses / 电子邮件地址的特殊要求](#special-requirements-of-email-addresses-电子邮件地址的特殊要求)
  - [TCP/IP Historical and Special Email Addressing / TCP/IP 历史和特殊电子邮件寻址](#tcpip-historical-and-special-email-addressing-tcpip-历史和特殊电子邮件寻址)
    - [FidoNet Addressing / FidoNet 寻址](#fidonet-addressing-fidonet-寻址)
    - [UUCP-Style Addressing / UUCP 风格寻址](#uucp-style-addressing-uucp-风格寻址)
    - [Addressing for Gatewaying / 用于网关转换的寻址](#addressing-for-gatewaying-用于网关转换的寻址)
  - [TCP/IP Email Aliases and Address Books / TCP/IP 电子邮件别名与地址簿](#tcpip-email-aliases-and-address-books-tcpip-电子邮件别名与地址簿)
    - [Multiple Recipient Addressing / 多收件人寻址](#multiple-recipient-addressing-多收件人寻址)
    - [Mailing Lists / 邮寄列表](#mailing-lists-邮寄列表)
- [Chapter 76: TCP/IP Electronic Mail Message Formats and Message Processing: RFC 822 and MIME / 第 76 章：TCP/IP 电子邮件报文格式与报文处理：RFC 822 与 MIME](#chapter-76-tcpip-electronic-mail-message-formats-and-message-processing-rfc-822-and-mime-第-76-章tcpip-电子邮件报文格式与报文处理rfc-822-与-mime)
  - [TCP/IP Email RFC 822 Standard Message Format Overview / TCP/IP 电子邮件 RFC 822 标准报文格式概述](#tcpip-email-rfc-822-standard-message-format-overview-tcpip-电子邮件-rfc-822-标准报文格式概述)
    - [Development of the RFC 822 Message Format Standard / RFC 822 报文格式标准的发展](#development-of-the-rfc-822-message-format-standard-rfc-822-报文格式标准的发展)
    - [Overview of RFC 822 Messages / RFC 822 报文概述](#overview-of-rfc-822-messages-rfc-822-报文概述)
    - [General RFC 822 Message Structure / RFC 822 通用报文结构](#general-rfc-822-message-structure-rfc-822-通用报文结构)
  - [TCP/IP Email RFC 822 Standard Message Format Header Fields and Groups / TCP/IP 电子邮件 RFC 822 标准报文格式头部字段与字段组](#tcpip-email-rfc-822-standard-message-format-header-fields-and-groups-tcpip-电子邮件-rfc-822-标准报文格式头部字段与字段组)
    - [Header Field Structure / 头部字段结构](#header-field-structure-头部字段结构)
    - [Header Field Groups / 头部字段组](#header-field-groups-头部字段组)
    - [Common Header Field Groups and Header Fields / 常见头部字段组与头部字段](#common-header-field-groups-and-header-fields-常见头部字段组与头部字段)
  - [TCP/IP Email RFC 822 Standard Message Format Processing and Interpretation / TCP/IP 电子邮件 RFC 822 标准报文格式的处理与解析](#tcpip-email-rfc-822-standard-message-format-processing-and-interpretation-tcpip-电子邮件-rfc-822-标准报文格式的处理与解析)
  - [MIME Overview / MIME 概述](#mime-overview-mime-概述)
    - [The Motivation for MIME / MIME 的提出动机](#the-motivation-for-mime-mime-的提出动机)
    - [MIME Capabilities / MIME 的功能](#mime-capabilities-mime-的功能)
    - [MIME Standards / MIME 标准](#mime-standards-mime-标准)
  - [MIME Basic Structures and Headers / MIME 基本结构与头部](#mime-basic-structures-and-headers-mime-基本结构与头部)
    - [Basic Structures / 基本结构](#basic-structures-基本结构)
    - [MIME Entities / MIME 实体](#mime-entities-mime-实体)
    - [Primary MIME Headers / 主要 MIME 头部](#primary-mime-headers-主要-mime-头部)
    - [Additional MIME Headers / 其他 MIME 头部](#additional-mime-headers-其他-mime-头部)
  - [MIME Content-Type Header and Discrete Media / MIME Content-Type 首部与离散媒体](#mime-content-type-header-and-discrete-media-mime-content-type-首部与离散媒体)
    - [Content-Type Header Syntax / Content-Type 首部语法](#content-type-header-syntax-content-type-首部语法)
    - [Discrete Media Types and Subtypes / 离散媒体类型与子类型](#discrete-media-types-and-subtypes-离散媒体类型与子类型)
      - [Text Media Type (text) / 文本媒体类型（text）](#text-media-type-text-文本媒体类型text)
      - [Image Media Type (image) / 图像媒体类型（image）](#image-media-type-image-图像媒体类型image)
      - [Audio Media Type (audio) / 音频媒体类型（audio）](#audio-media-type-audio-音频媒体类型audio)
      - [Video Media Type (video) / 视频媒体类型（video）](#video-media-type-video-视频媒体类型video)
      - [Model Media Type (model) / 模型媒体类型（model）](#model-media-type-model-模型媒体类型model)
      - [Application Media Type (application) / 应用程序媒体类型（application）](#application-media-type-application-应用程序媒体类型application)
  - [MIME Composite Media Types: Multipart and Encapsulated Message Structures / MIME 复合媒体类型：多部分与封装邮件结构](#mime-composite-media-types-multipart-and-encapsulated-message-structures-mime-复合媒体类型多部分与封装邮件结构)
    - [MIME Multipart Message Type / MIME 多部分邮件类型](#mime-multipart-message-type-mime-多部分邮件类型)
      - [MIME Multipart Message Subtypes / MIME 多部分邮件子类型](#mime-multipart-message-subtypes-mime-多部分邮件子类型)
      - [Multipart Message Encoding / 多部分邮件编码](#multipart-message-encoding-多部分邮件编码)
    - [MIME Encapsulated Message Type / MIME 封装邮件类型](#mime-encapsulated-message-type-mime-封装邮件类型)
  - [MIME Content-Transfer-Encoding Header and Encoding Methods / MIME Content-Transfer-Encoding 首部与编码方法](#mime-content-transfer-encoding-header-and-encoding-methods-mime-content-transfer-encoding-首部与编码方法)
    - [7-Bit and 8-Bit Encoding / 7 位与 8 位编码](#7-bit-and-8-bit-encoding-7-位与-8-位编码)
    - [Quoted-Printable Encoding / Quoted-Printable 编码](#quoted-printable-encoding-quoted-printable-编码)
    - [Base64 Encoding / Base64 编码](#base64-encoding-base64-编码)
  - [MIME Extension for non-ASCII Mail Message Headers / 针对非 ASCII 邮件首部的 MIME 扩展](#mime-extension-for-non-ascii-mail-message-headers-针对非-ascii-邮件首部的-mime-扩展)
- [Chapter 77: TCP/IP Electronic Mail Delivery Protocol: The Simple Mail Transfer Protocol (SMTP) / 第 77 章：TCP/IP 电子邮件投递协议：简单邮件传输协议（SMTP）](#chapter-77-tcpip-electronic-mail-delivery-protocol-the-simple-mail-transfer-protocol-smtp-第-77-章tcpip-电子邮件投递协议简单邮件传输协议smtp)
  - [SMTP Overview, History, and Standards / SMTP 概述、历史与标准](#smtp-overview-history-and-standards-smtp-概述历史与标准)
    - [SMTP Standards / SMTP 标准](#smtp-standards-smtp-标准)
  - [SMTP Communication and Message Transport Methods / SMTP 通信与邮件传输方式](#smtp-communication-and-message-transport-methods-smtp-通信与邮件传输方式)
    - [Early Email Communication Using Relaying / 早期使用中继的电子邮件通信](#early-email-communication-using-relaying-早期使用中继的电子邮件通信)
    - [Modern Email Communication Using DNS and Direct Delivery / 使用 DNS 与直接投递的现代电子邮件通信](#modern-email-communication-using-dns-and-direct-delivery-使用-dns-与直接投递的现代电子邮件通信)
    - [Terminology: Client/Server and Sender/Receiver / 术语：客户端/服务器与发送方/接收方](#terminology-clientserver-and-senderreceiver-术语客户端服务器与发送方接收方)
  - [SMTP Connection and Session Establishment and Termination / SMTP 连接、会话的建立与终止](#smtp-connection-and-session-establishment-and-termination-smtp-连接会话的建立与终止)
    - [Overview of Connection Establishment and Termination / 连接建立与终止概述](#overview-of-connection-establishment-and-termination-连接建立与终止概述)
    - [Connection Establishment and Greeting Exchange / 连接建立与问候交互](#connection-establishment-and-greeting-exchange-连接建立与问候交互)
    - [Connection Establishment Using SMTP Extensions / 使用 SMTP 扩展建立连接](#connection-establishment-using-smtp-extensions-使用-smtp-扩展建立连接)
    - [Connection Termination / 连接终止](#connection-termination-连接终止)
  - [SMTP Mail Transaction Process / SMTP 邮件事务处理过程](#smtp-mail-transaction-process-smtp-邮件事务处理过程)
    - [Overview of SMTP Mail Transaction / SMTP 邮件事务概述](#overview-of-smtp-mail-transaction-smtp-邮件事务概述)
    - [SMTP Mail Transaction Details / SMTP 邮件事务详情](#smtp-mail-transaction-details-smtp-邮件事务详情)
  - [SMTP Special Features, Capabilities, and Extensions / SMTP 特殊特性、功能与扩展](#smtp-special-features-capabilities-and-extensions-smtp-特殊特性功能与扩展)
    - [SMTP Special Features and Capabilities / SMTP 特殊特性与功能](#smtp-special-features-and-capabilities-smtp-特殊特性与功能)
    - [SMTP Extensions / SMTP 扩展](#smtp-extensions-smtp-扩展)
  - [SMTP Security Issues / SMTP 安全问题](#smtp-security-issues-smtp-安全问题)
  - [SMTP Commands / SMTP 命令](#smtp-commands-smtp-命令)
  - [SMTP Replies and Reply Codes / SMTP 响应与响应码](#smtp-replies-and-reply-codes-smtp-响应与响应码)
    - [Reply Code Structure and Digit Interpretation / 响应码结构与各位数字含义](#reply-code-structure-and-digit-interpretation-响应码结构与各位数字含义)
    - [SMTP Multiple-Line Text Replies / SMTP 多行文本响应](#smtp-multiple-line-text-replies-smtp-多行文本响应)
    - [Enhanced Status Code Replies / 增强状态码响应](#enhanced-status-code-replies-增强状态码响应)
- [Chapter 78: TCP/IP Electronic Mail Access and Retrieval Protocols and Methods / 第 78 章：TCP/IP 电子邮件访问与检索协议和方法](#chapter-78-tcpip-electronic-mail-access-and-retrieval-protocols-and-methods-第-78-章tcpip-电子邮件访问与检索协议和方法)
  - [TCP/IP Email Mailbox Access Model, Method, and Protocol Overview / TCP/IP 电子邮件邮箱访问模型、方法与协议概述](#tcpip-email-mailbox-access-model-method-and-protocol-overview-tcpip-电子邮件邮箱访问模型方法与协议概述)
    - [Email Access and Retrieval Models / 电子邮件访问与检索模型](#email-access-and-retrieval-models-电子邮件访问与检索模型)
  - [TCP/IP Post Office Protocol (POP/POP3) / TCP/IP 邮局协议（POP/POP3）](#tcpip-post-office-protocol-poppop3-tcpip-邮局协议poppop3)
    - [POP Overview, History, Versions, and Standards / POP 概述、历史、版本与标准](#pop-overview-history-versions-and-standards-pop-概述历史版本与标准)
    - [POP3 General Operation / POP3 常规操作](#pop3-general-operation-pop3-常规操作)
    - [POP3 Session States / POP3 会话状态](#pop3-session-states-pop3-会话状态)
    - [POP3 Authorization State: User Authentication Process and Commands / POP3 授权状态：用户身份验证过程与命令](#pop3-authorization-state-user-authentication-process-and-commands-pop3-授权状态用户身份验证过程与命令)
    - [POP3 Transaction State: Mail and Information Exchange Process and Commands / POP3 事务状态：邮件与信息交换过程及命令](#pop3-transaction-state-mail-and-information-exchange-process-and-commands-pop3-事务状态邮件与信息交换过程及命令)
    - [POP3 Update State: Mailbox Update and Session Termination Process and Commands / POP3 更新状态：邮箱更新与会话终止过程及命令](#pop3-update-state-mailbox-update-and-session-termination-process-and-commands-pop3-更新状态邮箱更新与会话终止过程及命令)
  - [TCP/IP Internet Message Access Protocol (IMAP/IMAP4) / TCP/IP 互联网消息访问协议（IMAP/IMAP4）](#tcpip-internet-message-access-protocol-imapimap4-tcpip-互联网消息访问协议imapimap4)
    - [IMAP Overview, History, Versions, and Standards / IMAP 概述、历史、版本与标准](#imap-overview-history-versions-and-standards-imap-概述历史版本与标准)
    - [IMAP Features / IMAP 特性](#imap-features-imap-特性)
    - [IMAP History and Standards / IMAP 历史与标准](#imap-history-and-standards-imap-历史与标准)
    - [IMAP General Operation / IMAP 常规操作](#imap-general-operation-imap-常规操作)
    - [IMAP Session States / IMAP 会话状态](#imap-session-states-imap-会话状态)
      - [Session Establishment and Greeting / 会话建立与问候](#session-establishment-and-greeting-会话建立与问候)
      - [Preauthentication / 预认证](#preauthentication-预认证)
    - [IMAP Commands, Results, and Responses / IMAP 命令、结果与响应](#imap-commands-results-and-responses-imap-命令结果与响应)
      - [Command Groups / 命令组](#command-groups-命令组)
      - [“Any State” Commands / “任意状态”命令](#any-state-commands-任意状态命令)
      - [Results and Responses / 结果与响应](#results-and-responses-结果与响应)
      - [Result Codes / 结果码](#result-codes-结果码)
      - [Response Codes / 响应码](#response-codes-响应码)
    - [IMAP Not Authenticated State: User Authentication Process and Commands / IMAP 未认证状态：用户认证过程与命令](#imap-not-authenticated-state-user-authentication-process-and-commands-imap-未认证状态用户认证过程与命令)
      - [IMAP Authentication Methods / IMAP 认证方法](#imap-authentication-methods-imap-认证方法)
    - [IMAP Authenticated State: Mailbox Manipulation/Selection Process and Commands / IMAP 已认证状态：邮箱操作/选择过程与命令](#imap-authenticated-state-mailbox-manipulationselection-process-and-commands-imap-已认证状态邮箱操作选择过程与命令)
      - [Authenticated State Commands / 已认证状态命令](#authenticated-state-commands-已认证状态命令)
    - [IMAP Selected State: Message Manipulation Process and Commands / IMAP 已选定状态：邮件操作过程与命令](#imap-selected-state-message-manipulation-process-and-commands-imap-已选定状态邮件操作过程与命令)
      - [Selected State Commands / 已选定状态命令](#selected-state-commands-已选定状态命令)
  - [TCP/IP Direct Server Email Access / TCP/IP 直接服务器电子邮件访问](#tcpip-direct-server-email-access-tcpip-直接服务器电子邮件访问)
  - [TCP/IP World Wide Web Email Access / TCP/IP 万维网电子邮件访问](#tcpip-world-wide-web-email-access-tcpip-万维网电子邮件访问)

### List of Figures / 插图目录

- Figure 74-1: Email communication model / 图 74-1：电子邮件通信模型
- Figure 76-1: MIME multipart message structure / 图 76-1：MIME 多部分邮件结构
- Figure 76-2: MIME base64 encoding / 图 76-2：MIME base64 编码
- Figure 77-1: SMTP transaction session establishment and termination / 图 77-1：SMTP 事务会话的建立与终止
- Figure 77-2: SMTP mail transaction process / 图 77-2：SMTP 邮件事务处理过程
- Figure 78-1: POP3 finite state machine / 图 78-1：POP3 有限状态机
- Figure 78-2: POP3 user authentication process / 图 78-2：POP3 用户身份验证过程
- Figure 78-3: POP3 mail exchange process / 图 78-3：POP3 邮件交换过程
- Figure 78-4: IMAP FSM / 图 78-4：IMAP 有限状态机

---
# Part III-7: TCP/IP Electronic Mail System: Concepts and Protocols / 第 III-7 部分：TCP/IP 电子邮件系统：概念与协议

It is common for human beings to create systems that are reminiscent of ones with which they are already familiar. We are all accustomed to using the regular mail system to send letters and other documents from our location to recipients anywhere that the postal system serves. Naturally, one of the first applications of internetworks was to create an electronic version of this conventional mail system that would allow messages to be sent in a similar manner, but more quickly and easily. Over the course of many years, an electronic mail system for TCP/IP was created and refined. It is now the most widely used means of electronic messaging in the world.

> 人类通常喜欢创建与自己已经熟悉的系统相似的新系统。我们都习惯于使用常规邮政系统将信件和其他文档从自己所在的地方发送给邮政服务覆盖范围内的任何收件人。很自然地，互联网最早的应用之一就是创建这种传统邮政系统的电子版本，以便以类似的方式发送消息，但速度更快、操作更简便。经过多年的发展，一套面向 TCP/IP 的电子邮件系统被创建并不断完善。它如今已成为世界上使用最广泛的电子消息传递方式。

In this part, I describe TCP/IP electronic mail (email) in detail, in five chapters that discuss electronic mail concepts and the various components and protocols that comprise the overall TCP/IP email system. The first chapter provides an overview of TCP/IP email and discusses the way that it is used and the different protocols and methods that make up the system. The second chapter discusses how email messages are addressed, and the third chapter covers standard and special formats for email messages. The fourth and fifth chapters describe the TCP/IP protocols that implement email functionality. These include the Simple Mail Transfer Protocol (SMTP), which is responsible for the delivery of email, and several protocols and methods used for mailbox access and mail retrieval, including the Post Office Protocol version 3 (POP3) and the Internet Message Access Protocol (IMAP).

> 在这一部分中，我将通过五章详细描述 TCP/IP 电子邮件（email），探讨电子邮件概念以及构成整个 TCP/IP 电子邮件系统的各种组件和协议。第一章概述 TCP/IP 电子邮件，讨论其使用方式以及组成该系统的不同协议和方法。第二章讨论电子邮件消息的寻址方式，第三章涵盖电子邮件消息的标准格式和特殊格式。第四章和第五章描述实现电子邮件功能的 TCP/IP 协议，其中包括负责投递电子邮件的简单邮件传输协议（SMTP），以及用于邮箱访问和邮件检索的几种协议和方法，包括邮局协议第 3 版（POP3）和互联网消息访问协议（IMAP）。

This discussion focuses primarily on the mechanisms used for email composition, delivery, and access in modern internetworks. In the email overview in Chapter 74, I mention some techniques used in the past for TCP/IP email, but only briefly for historical completeness and to contrast these methods to the ones presently used.

> 本部分的讨论主要集中在现代互联网中用于电子邮件编写、投递和访问的机制。在第 74 章的电子邮件概述中，我会提到过去用于 TCP/IP 电子邮件的一些技术，但仅作简要介绍，以确保历史叙述的完整性，并将这些旧方法与当前使用的方法进行对比。

# Chapter 74: TCP/IP Electronic Mail System Overview and Concepts / 第 74 章：TCP/IP 电子邮件系统概述与概念

Electronic mail (email) in the TCP/IP protocol suite is not implemented as just a single protocol or technology. Rather, it is a complete system that contains a number of related components that work together. These include standards defining methods for addressing and message formatting and a number of protocols that play different functions in implementing email messaging. Before proceeding to examine each of these pieces, it makes sense to start with an overview of the system as a whole.

> TCP/IP 协议族中的电子邮件（email）并不仅仅作为单个协议或技术来实现。相反，它是一个包含许多相互关联且协同工作的组件的完整系统。这些组件包括定义寻址和消息格式化方法的标准，以及在实现电子邮件消息传递过程中发挥不同作用的多种协议。在逐一研究这些部分之前，先从整体上概述该系统是很有意义的。

In this chapter, I provide an introductory look at TCP/IP email to help you understand the system, how it works, and how different components fit into it. I begin with an overview and history of email and its implementation in TCP/IP. I provide a general overview of the steps involved in the email communication process, concluding with a more specific discussion of the communication model used in TCP/IP and the roles played by various TCP/IP devices and protocols in the sending and receiving of email.

> 在本章中，我将对 TCP/IP 电子邮件进行入门级介绍，帮助你了解该系统、它的工作原理以及不同组件在其中所处的位置。我首先概述电子邮件及其在 TCP/IP 中的实现历史，接着简要介绍电子邮件通信过程所涉及的步骤，最后更具体地讨论 TCP/IP 中使用的通信模型，以及各种 TCP/IP 设备和协议在发送和接收电子邮件过程中所扮演的角色。

## TCP/IP Electronic Mail System Overview and History / TCP/IP 电子邮件系统概述与历史

The need to communicate is as old as humanity itself. Thousands of years ago, communication was of necessity almost exclusively local. Messages were primarily oral, and even when in writing, they were rarely delivered a great distance. Most people never traveled far from their homes and rarely communicated with those distant from themselves. But even in ancient times, leaders used messengers to send short pieces of critical information from place to place. It was slow and unreliable, but some messages were important enough that an effort to communicate often had to be made despite the difficulties.

> 交流的需求与人类自身一样古老。数千年前，交流在客观上几乎完全局限于本地。消息主要以口头形式传递，即使是以书面形式记录，也很少被送到很远的地方。大多数人从未离开家园太远，也很少与远离自己的人沟通。但即使在古代，统治者也会使用信使将简短的关键信息从一个地方传递到另一个地方。这种方式缓慢且不可靠，但某些信息非常重要，以至于尽管困难重重，仍往往必须设法进行传递。

Advances in transportation led to advances in communication capability, eventually resulting in the creation of physical mail systems. Today, these systems have evolved to the point at which anyone in the developed world can send a letter or package to just about anyone else. Reliability has vastly improved, despite all the jokes people make about the postal service. Speed is also much better than it used to be, with messages now taking days to reach their destination instead of weeks or months.

> 交通的进步带动了通信能力的提升，最终促成了实体邮政系统的建立。如今，这些系统已经发展到发达世界的任何人几乎都可以向任何其他人发送信件或包裹的程度。尽管人们对邮政服务开过不少玩笑，但其可靠性已经大大提高。速度也比过去快得多，如今消息只需几天就能到达目的地，而不像过去需要数周或数月。

Waiting even days for a message to get from one place to another is pretty slow by the standards of our modern world. For this reason, one of the most natural applications of networks was to use them as a replacement for the physical transportation of messages from one place to another. Transforming mail from a physical process to an electronic one yields enormous benefits, including greatly increased communication speed, the ability to send one message to multiple recipients instantly, and the ability to get nearly instantaneous feedback upon receipt of a message.

> 按照我们现代世界的标准，即便等待几天让消息从一个地方传到另一个地方也相当缓慢。出于这个原因，网络最自然的应用之一就是用它来替代消息在物理上的搬运。将邮件从物理过程转变为电子过程带来了巨大的好处，包括大幅提高通信速度、能够即时将一条消息发送给多个收件人，以及能够在收到消息时获得几乎即时的反馈。

### The Early Days of Email / 电子邮件的早期发展

The idea behind email is not only as old as computer networks, but it actually predates internetworking. The first email systems were implemented on traditional mainframe computers. These were single large computers accessed by many users simultaneously through connected terminals. An email system on a mainframe consisted of a set of software running on the mainframe that implemented the entire email system. Each user simply had a mailbox that resided on this machine, and mail was delivered by moving messages from one mailbox to the next. Users sent and received mail through a user-interface program.

> 电子邮件背后的理念不仅与计算机网络一样古老，实际上它还早于互联网的出现。最早的电子邮件系统是在传统的大型主机上实现的。这些大型主机是单一的大型计算机，许多用户通过连接的终端同时访问它们。大型主机上的电子邮件系统由一组运行在主机上的软件组成，实现了整个电子邮件系统。每个用户只需在这台机器上拥有一个邮箱，邮件通过将消息从一个邮箱移动到另一个邮箱来完成投递。用户通过用户界面程序发送和接收邮件。

Such an early email system was useful for local communication but not for sending messages to a person in another organization. Mainframe email is somewhat analogous to local mail being sent by one resident of a town to another. There is no way to send mail to a person in a distant town without the infrastructure in place for delivery.

> 这种早期的电子邮件系统适用于本地通信，但无法将消息发送给另一个组织中的人员。大型主机电子邮件在某种程度上类似于同一个城镇的居民之间互相寄送的本地邮件。如果没有相应的投递基础设施，就无法把邮件寄给遥远城镇的人。

The power of internetworking is what really enables email to become a universal method of communication. Internetworks link together systems the way the postal service’s fleet of airplanes and vehicles link together post offices. Mail is sent from user to user over the underlying technology of the internetwork. Since TCP/IP is the most commonly used internetworking protocol suite, and the modern Internet uses TCP/IP to tie together systems across the globe, it is the vehicle used for sending email.

> 真正使电子邮件成为一种通用通信方式的是互联网的力量。互联网将各个系统连接在一起，就像邮政服务的飞机和车辆车队将各个邮局连接在一起一样。邮件借助互联网的底层技术从用户发送给用户。由于 TCP/IP 是最常用的互联网协议族，而且现代互联网使用 TCP/IP 将全球的系统连接在一起，因此它也就成了发送电子邮件的载体。

### History of TCP/IP Email / TCP/IP 电子邮件的历史

As with some other file and message transfer protocols, email on TCP/IP actually goes back to before TCP/IP and the Internet formally existed. The first protocols for email were developed during the days of the ARPAnet. Prior to the creation of email, several Internet RFCs, such as RFC 95 (yes 95, two digits—we are going back a long way here) and RFC 155, describe physical mailing lists that were used for distributing documents in the early 1970s. It was this need to send documents that likely made TCP/IP pioneers realize the usefulness of an electronic messaging system, using the technology they were themselves creating.

> 与其他一些文件和消息传输协议一样，TCP/IP 上的电子邮件实际上可以追溯到 TCP/IP 和互联网正式诞生之前。最早的电子邮件协议是在 ARPAnet 时期开发的。在电子邮件创建之前，有几份互联网 RFC 文档——例如 RFC 95（没错，95，两位数——我们这里追溯到很久以前了）和 RFC 155——描述了 20 世纪 70 年代初用于分发文档的实体邮寄列表。正是这种发送文档的需求，很可能促使 TCP/IP 先驱们意识到利用他们自己正在创造的技术来构建电子消息传递系统的价值。

The first Internet document describing email was probably RFC 196, published in 1971. It describes the Mail Box Protocol, a very rudimentary message transfer method using the predecessors of TCP/IP. This protocol was designed for the specific purpose of sending documents for remote printing. In those days, it was not as common for people to use computers at interactive terminals as it is today, but the idea of electronically mailing documents was the same. The Mail Box Protocol was revised several times in 1971.

> 第一份描述电子邮件的互联网文档很可能是 1971 年发布的 RFC 196。它描述了邮箱协议（Mail Box Protocol），这是一种使用 TCP/IP 前身协议的非常基础的消息传输方法。该协议专为发送文档以进行远程打印而设计。在那个年代，人们在交互式终端前使用计算机并不像今天这样普遍，但通过电子方式邮寄文档的理念是相同的。邮箱协议在 1971 年被修订了好几次。

In the mid-1970s, developers began working on a more comprehensive method of implementing email on the fledgling Internet. The technique was originally described using a number of existing application layer transfer protocols, including the File Transfer Protocol (FTP). In 1980 the “Mail Transfer Protocol (MTP)” was published in RFC 772. This was the first precursor of today’s TCP/IP email and was defined using principles from the Telnet Protocol as well as FTP.

> 20 世纪 70 年代中期，开发人员开始研究一种在初生的互联网上实现电子邮件的更全面方法。该技术最初是使用许多现有的应用层传输协议（包括文件传输协议 FTP）来描述的。1980 年，“邮件传输协议（MTP）”在 RFC 772 中发布。这是当今 TCP/IP 电子邮件的第一个前身，它借鉴了 Telnet 协议以及 FTP 的原理进行定义。

During the time that email protocols were being developed in the 1970s, mail was being exchanged between host systems using a variety of techniques. One of the most common used was the Unix-to-Unix Copy Protocol (UUCP), which was designed to allow files to be transferred between UNIX systems, moving them from one connected system to the next. UUCP was also used for communicating Usenet newsgroup articles and other files.

> 在 20 世纪 70 年代电子邮件协议开发的同一时期，主机系统之间使用了多种技术来交换邮件。最常用的技术之一是 Unix 到 Unix 拷贝协议（UUCP），它旨在允许在 UNIX 系统之间传输文件，将文件从一个相连的系统移动到下一个系统。UUCP 还被用于传递 Usenet 新闻组文章和其他文件。

In 1981, the modern TCP/IP email era came into being with the definition of the Simple Mail Transfer Protocol (SMTP). SMTP described in detail how mail could be moved directly or indirectly from one TCP/IP host to another without the need to use FTP or another file transfer method. (SMTP has its own detailed history and discussion in Chapter 77.) Other complementary specifications were created at around the same time, which formalized or defined other components and elements of the system. We’ll explore these pieces of the puzzle throughout the rest of this chapter.

> 1981 年，随着简单邮件传输协议（SMTP）的定义，现代 TCP/IP 电子邮件时代正式开启。SMTP 详细描述了如何在无需使用 FTP 或其他文件传输方法的情况下，将邮件直接或间接地从一台 TCP/IP 主机移动到另一台主机。（SMTP 在第 77 章中有其独立的详细历史和讨论。）大约在同一时期，还制定了其他补充规范，正式确立或定义了系统的其他组件和元素。我们将在本章的其余部分探讨拼图的这些组成部分。

### Overview of the TCP/IP Email System / TCP/IP 电子邮件系统概述

One of the most important general concepts in the modern email system is that a distinction is made between protocols that deliver email between SMTP hosts on the internetwork and those that let users access received mail on their local hosts. To continue the postal mail analogy, different protocols are used for sending mail between post offices and for home delivery. As you’ll see, this was done intentionally to make it possible to send mail to users, even if they are not connected to the Internet when the mail is sent. This decoupling is critical, as it enables delayed communication, where mail can be sent when the sender wants to transmit it and received when the recipient wants to read it.

> 现代电子邮件系统中最重要的一般概念之一，是区分了在互联网上的 SMTP 主机之间投递电子邮件的协议与让用户在本地主机上访问已接收邮件的协议。继续沿用邮政系统的类比，在邮局之间发送邮件和将邮件投递到户使用的是不同的协议。正如你将看到的，这种区分是有意设计的，目的是使用户即使在邮件发送时没有连接到互联网，也能接收到邮件。这种解耦至关重要，因为它实现了延迟通信：发送方可以在自己想发送的时候发送邮件，接收方可以在自己想阅读的时候接收邮件。

> **[Key Concept / 核心概念]** One of the most important TCP/IP applications is the internetworking equivalent of the real-world postal delivery system, commonly called electronic mail or email. The history of email goes back to the very earliest days of TCP/IP’s development. Today, it is used by millions of people every day to send both simple and complex messages around the world. TCP/IP email is not a single application, but rather a complete system that includes several protocols, software elements, and components.
>
> 最重要的 TCP/IP 应用之一是现实世界邮政投递系统在互联网上的对应物，通常称为电子邮件（electronic mail 或 email）。电子邮件的历史可以追溯到 TCP/IP 发展的最初时期。如今，每天有数百万人使用它向世界各地发送简单和复杂的消息。TCP/IP 电子邮件不是单一的应用程序，而是一个包含多个协议、软件元素和组件的完整系统。

Over the years, the basic components defined in the early 1980s have not changed substantially, but how they are used has evolved and improved. Early email delivery involved the use of route specifications by one SMTP host to dictate how mail was to be delivered through intermediate systems; today, the Domain Name System (DNS) makes much of that obsolete, facilitating nearly immediate direct mail delivery in most cases. Early email supported only simple text, but we can now send graphical images, programs, and other file attachments in email. Modern high-speed Internet connections and updated access protocols allow email to be the realization of the ultimate goal of nearly instantaneous communication, even across continents.

> 多年来，20 世纪 80 年代初定义的基本组件并没有发生实质性变化，但它们的使用方式不断演变和改进。早期的电子邮件投递需要由一台 SMTP 主机使用路由规范来指定邮件如何通过中间系统进行投递；如今，域名系统（DNS）使其中大部分做法变得过时，在大多数情况下促成了几乎即时的直接邮件投递。早期的电子邮件仅支持简单文本，但现在我们可以在电子邮件中发送图形图像、程序和其他文件附件。现代高速互联网连接和更新后的访问协议，使电子邮件能够实现跨越大陆也几乎即时通信的终极目标。

## TCP/IP Email Communication Overview / TCP/IP 电子邮件通信概述

You’ve just seen that TCP/IP email is implemented as a complete system, with a number of elements that perform different portions of the complete job of email communication. These included a standard message format, a specific syntax for recipient addressing, and protocols to both deliver mail and allow access to mailboxes from intermittently connected TCP/IP clients.

> 你刚刚看到，TCP/IP 电子邮件是作为一个完整系统来实现的，其中包含多个执行电子邮件通信完整工作的不同部分的元素。这些元素包括标准消息格式、用于收件人寻址的特定语法，以及既用于投递邮件又允许间歇性连接的 TCP/IP 客户端访问邮箱的协议。

To help set the groundwork for examining these components, here, I provide an overview of the complete end-to-end process of email communication, so you can see how everything works. I will show the basic steps in simplified form and continue the analogy to the regular mail system for comparison.

> 为了给研究这些组件奠定基础，这里我将概述完整的端到端电子邮件通信过程，以便你了解所有部分是如何协同工作的。我将以简化形式展示基本步骤，并继续使用常规邮政系统进行类比。

The modern TCP/IP email communication process consists of five basic steps:

> 现代 TCP/IP 电子邮件通信过程包含五个基本步骤：

1. Mail Composition A user begins the email journey by creating an email message. The message contains two sections: the body and the header. The body of the message is the actual information to be communicated. The header contains data that describes the message and controls how it is delivered and processed. The message must be created so that it matches the standard message format for the email system so that it can be processed (see Chapter 76). It must also specify the email addresses of the intended recipients for the message (see Chapter 75). By way of analogy to “snail mail,” the body of the message is like a letter, and the header is like the addressed and stamped envelope into which the letter is placed.

> 1. 邮件编写（Mail Composition）：用户通过创建一封电子邮件消息来开启邮件旅程。该消息包含两个部分：正文（body）和头部（header）。消息正文是要传达的实际信息。头部包含描述该消息并控制其投递与处理方式的数据。消息必须按照电子邮件系统的标准消息格式创建，以便能够被处理（见第 76 章）。它还必须指定消息的目标收件人的电子邮件地址（见第 75 章）。如果类比“蜗牛邮件”（传统邮政），消息正文就像信纸，而头部就像装有信纸、写好地址并贴好邮票的信封。

2. Mail Submission Email is different from many other internetworking applications in that the sender and receiver of a message do not necessarily need to be connected to the network simultaneously, nor even continuously, to use it. The system is designed so that after composing the message, the user decides when to submit it to the email system so it can be delivered. This is done using SMTP (see Chapter 77). This is analogous to dropping off an envelope at the post office or to a postal worker picking up an envelope from a mailbox and carrying it to the local post office to insert into the mail delivery stream.

> 2. 邮件提交（Mail Submission）：电子邮件与许多其他互联网应用的不同之处在于，消息的发送方和接收方不必同时连接到网络，甚至不必持续在线即可使用它。系统的设计方式是：在编写完消息后，由用户决定何时将其提交给电子邮件系统以便投递。这是通过 SMTP 完成的（见第 77 章）。这类似于将信封送到邮局，或者邮递员从邮箱中取走信封并将其带到当地邮局以投入邮件投递流程。

3. Mail Delivery The email message is accepted by the sender’s local SMTP system for delivery through the mail system to the destination user. Today, this is accomplished by performing a DNS lookup of the intended recipient’s host system and establishing an SMTP connection to that system. SMTP also supports the ability to specify a sequence of SMTP servers through which a message must be passed to reach a destination. Eventually, the message arrives at the recipient’s local SMTP system. This is like the transportation of the envelope through the postal system’s internal “internetwork” of trucks, airplanes, and other equipment to the intended recipient’s local post office.

> 3. 邮件投递（Mail Delivery）：发送方的本地 SMTP 系统接收该电子邮件消息，以便通过邮件系统将其投递给目标用户。如今，这是通过对目标收件人的主机系统执行 DNS 查询并建立到该系统的 SMTP 连接来完成的。SMTP 还支持指定消息到达目的地必须经过的一系列 SMTP 服务器。最终，消息到达接收方的本地 SMTP 系统。这就像信封通过邮政系统由卡车、飞机和其他设备组成的内部“互联网”运送到目标收件人所在的当地邮局。

4. Mail Receipt and Processing The local SMTP server accepts the email message and processes it. It places the mail into the intended recipient’s mailbox, where it waits for the user to retrieve it. In our physical analogy, this is the step at which the recipient’s local post office sorts mail coming in from the postal delivery system and puts the mail into individual post office boxes or bins for delivery.

> 4. 邮件接收与处理（Mail Receipt and Processing）：本地 SMTP 服务器接收并处理该电子邮件消息。它将邮件放入目标收件人的邮箱中，等待用户检索。在我们的实体邮政类比中，这一步相当于收件人所在的当地邮局对来自邮政投递系统的邮件进行分拣，并将其放入各自的邮政信箱或投递格中等待投递。

5. Mail Access and Retrieval The intended recipient periodically checks with its local SMTP server to determine whether any mail has arrived. If so, the recipient retrieves the mail, opens it, and reads its content. This is done using a special mail access protocol or method (see Chapter 78). To save time, the access protocol and client email software may allow the user to scan the headers of received mail (such as the subject and sender’s identity) to decide which mail messages to download. This is analogous to the step where mail is physically picked up at the post office or delivered to the home.

> 5. 邮件访问与检索（Mail Access and Retrieval）：目标收件人定期向其本地 SMTP 服务器查询是否有新邮件到达。如果有，收件人就检索邮件、打开并阅读其内容。这是通过专门的邮件访问协议或方法完成的（见第 78 章）。为了节省时间，访问协议和客户端电子邮件软件可能允许用户先浏览已接收邮件的头部（如主题和发件人身份），以决定下载哪些邮件消息。这类似于在邮局亲自取件或邮件被投递到家的步骤。

> **[Key Concept / 核心概念]** TCP/IP email communication normally involves a sequence of five steps, each of which is analogous to a portion of the journey taken by a regular letter through the postal system. First, email is composed (written); second, it is submitted to the email system; third, it is delivered to recipient’s server; fourth, it is received and processed; and fifth, it is accessed and retrieved by its recipient.
>
> TCP/IP 电子邮件通信通常包含五个连续的步骤，每一步都类似于普通信件通过邮政系统旅程的一部分。首先，编写电子邮件；其次，将其提交给电子邮件系统；第三，将其投递到收件人的服务器；第四，邮件被接收和处理；第五，由收件人进行访问和检索。

In some cases, not all of these steps are performed. If a user is sending email from a device that is already an SMTP server, then step 2 can be omitted. If the recipient is logged in to a device that is also an SMTP server, step 5 will be skipped, as the user can read mail directly on the server. Thus, in the simplest case, all that occurs is composition, delivery, and receipt; this occurs when one user of a dial-up UNIX host sends mail to another. In most cases today, however, all five steps occur.

> 在某些情况下，并非所有这些步骤都会执行。如果用户是从本身就是 SMTP 服务器的设备上发送电子邮件，那么可以省略第 2 步。如果收件人登录的设备同时也是 SMTP 服务器，那么第 5 步会被跳过，因为用户可以直接在服务器上阅读邮件。因此，在最简单的情况下，只会发生编写、投递和接收这三个步骤；例如拨号 UNIX 主机上的一个用户向另一个用户发送邮件时就是如此。不过，在当今大多数情况下，这五个步骤都会执行。

## TCP/IP Email Message Communication Model / TCP/IP 电子邮件消息通信模型

The purpose of the email system as a whole is to accomplish the transmission of messages from a user of a TCP/IP internetwork to one or more recipients. To accomplish this, a special method of communication is required that makes the email system quite different from that used by most other protocols. To understand what I mean by this, just consider the difference in communication between sending a letter and making a phone call.

> 整个电子邮件系统的目的是将消息从 TCP/IP 互联网上的一个用户传输给一个或多个收件人。为了实现这一目标，需要一种特殊的通信方式，这使得电子邮件系统与大多数其他协议使用的通信方式截然不同。要理解我的意思，只需想想寄信和打电话在通信上的区别即可。

Most TCP/IP protocols are analogous to making a phone call in this respect: The sender and the receiver must both be on the network at the same time. You can’t call someone and talk to him if he isn’t around to answer the phone. (I’m ignoring answering machines and voice mail of course!) Most TCP/IP protocols are like this. To send a file using FTP, for example, you must make a direct connection from the sender’s machine to the recipient’s machine. If the recipient’s machine is not on the network at the exact time that the sender’s machine is, no communication is possible. For email, immediate communication of this sort is simply unacceptable.

> 大多数 TCP/IP 协议在这方面都类似于打电话：发送方和接收方必须同时在线。如果对方不在电话旁接听，你就无法打电话和他交谈。（当然，这里我忽略了电话答录机和语音信箱！）大多数 TCP/IP 协议都是如此。例如，使用 FTP 发送文件时，你必须在发送方的机器和接收方的机器之间建立直接连接。如果接收方的机器在发送方机器在线的同一时刻没有连接到网络，就无法进行通信。对于电子邮件来说，这种即时通信方式是完全不可接受的。

As with real-world snail mail, Joe wants to be able to put a message into the system at a time that is convenient for him, and Ellen wants to be able to receive Joe’s mail at a time that works for her. For this to work, email must use a “send and forget” model, just like real mail, where Joe drops the “envelope” into the email system and it eventually arrives at its destination.

> 就像现实世界中的传统邮政一样，Joe 希望能够在对自己方便的时候将消息放入系统中，而 Ellen 希望能够在对自己合适的时候接收 Joe 的邮件。为了实现这一点，电子邮件必须采用“发送即忘”（send and forget）模型，就像现实中的信件一样，Joe 把“信封”投进电子邮件系统，它最终会到达目的地。

This decoupling of the sender and receiver is critical to the design of the email system. This is especially true because many of the users of Internet email are not on the Internet all the time. Just as you wouldn’t want real mail to be rejected if it arrived when you are not home, you wouldn’t want email to not be delivered if you are not on the Internet when it arrives. Similarly, you may not want to be connected to the Internet for the entire time it takes to write a message, especially if you have access to the Internet for only a limited amount of time each day.

> 发送方与接收方的这种解耦对于电子邮件系统的设计至关重要。尤其是因为许多互联网电子邮件用户并不是一直在线的。就像你不希望实体邮件在你不在家时到达而被拒收一样，你也不希望电子邮件在你未连接互联网时到达而无法投递。同样，你可能不想在撰写消息的整个过程中都保持互联网连接，尤其是当你每天只能有限时间访问互联网时。

Also critical to the entire email system is that idea that communication is between specific users, not between particular machines. This makes email inherently different from many other types of communication on TCP/IP internetworks. You’ll see more of why this is important when we look at email addressing in Chapter 75.

> 同样对整个电子邮件系统至关重要的一点是：通信是发生在特定用户之间的，而不是特定机器之间的。这使得电子邮件在本质上不同于 TCP/IP 互联网上的许多其他通信类型。当我们在第 75 章探讨电子邮件寻址时，你会更清楚地看到这一点为什么如此重要。

To allow the type of communication needed for email, the entire system is designed to facilitate the delayed delivery of email messages from one user to another. To see how this works, let’s look again at the example communication we discussed earlier—but this time, consider the roles of the different devices in the exchange (as shown in Figure 74-1):

> 为了实现电子邮件所需的这种通信方式，整个系统被设计为促进电子邮件消息从一个用户到另一个用户的延迟投递。为了了解其工作原理，让我们再看看前面讨论过的通信示例——不过这一次，我们从交换过程中不同设备的角色来看（如图 74-1 所示）：

- Sender’s Client Host The sender composes an email message, generally using a mail client program on her local machine. The mail, once composed, is not immediately sent out over the Internet; it is held in a buffer area called a spool. This allows the user to be “unattached” for the entire time that a number of outgoing messages are created. When the user is done, all of the messages can be sent at once.

> - 发送方客户端主机（Sender’s Client Host）：发送方通常使用本地机器上的邮件客户端程序编写电子邮件消息。邮件编写完成后，并不会立即通过互联网发送出去；它会被暂存在一个称为缓冲池（spool）的缓冲区中。这使得用户在创建多封待发邮件的整个过程中可以处于“离线”状态。等用户完成后，所有邮件可以一次性发送出去。

- Sender’s Local SMTP Server When the user’s mail is ready to be sent, she connects to the internetwork. The messages are then communicated to the user’s designated local SMTP server, normally run by the user’s Internet service provider (ISP). The mail is sent from the client machine to the local SMTP server using SMTP. (It is possible for the sender to be working directly on a device with a local SMTP server, in which case sending is simplified.)

> - 发送方本地 SMTP 服务器（Sender’s Local SMTP Server）：当用户的邮件准备就绪后，她连接到互联网。随后，消息被传递到用户指定的本地 SMTP 服务器，该服务器通常由用户的互联网服务提供商（ISP）运行。邮件通过 SMTP 从客户端机器发送到本地 SMTP 服务器。（发送方也可能直接在运行本地 SMTP 服务器的设备上操作，这种情况下发送过程会得到简化。）

- Recipient’s Local SMTP Server The sender’s SMTP server sends the email using SMTP to the recipient’s local SMTP server over the internetwork. There, the email is placed into the recipient’s incoming mailbox (or inbox). This is comparable to the outgoing spool that existed on the sender’s client machine. It allows the recipient to accumulate mail from many sources over a period of time and retrieve them when it is convenient.

> - 接收方本地 SMTP 服务器（Recipient’s Local SMTP Server）：发送方的 SMTP 服务器通过互联网使用 SMTP 将电子邮件发送到接收方的本地 SMTP 服务器。在那里，电子邮件被放入接收方的收件箱（incoming mailbox 或 inbox）。这类似于发送方客户端机器上的外发缓冲池，它允许接收方在一段时间内积攒来自多个来源的邮件，并在方便的时候进行检索。

- Recipient’s Client Host In certain cases, the recipient may access her mailbox directly on the local SMTP server. More often, however, a mail access and retrieval protocol, such as Post Office Protocol (POP3) or Internet Message Access Protocol (IMAP), is used to read the mail from the SMTP server and display it on the recipient’s local machine. There, it is displayed using an email client program, similar to the one the sender used to compose the message in the first place.

> - 接收方客户端主机（Recipient’s Client Host）：在某些情况下，接收方可能会直接在本地 SMTP 服务器上访问自己的邮箱。然而，更常见的情况是使用邮局协议（POP3）或互联网消息访问协议（IMAP）等邮件访问和检索协议，从 SMTP 服务器读取邮件并在接收方的本地机器上显示。在本地机器上，邮件通过电子邮件客户端程序显示出来，该程序类似于发送方最初用于编写消息的程序。

![Figure 74-1: Email communication model / 图 74-1：电子邮件通信模型](images/fig_74_1.png)
*Figure 74-1: Email communication model This diagram shows the four devices that are involved in a typical email communication between two users. Each device consists of a number of different elements, which communicate as indicated by the black arrows. Note the inherent asymmetry, because the method used to send an email from a user is not the same as that used to retrieve it from the server. The large, shaded arrows show a typical transaction: the sender composes mail and it goes to her local email spool. It is sent to the sender’s local SMTP server using SMTP, and then to the recipient’s SMTP server, where it goes into that user’s inbox. It is then retrieved, usually using a protocol such as POP or IMAP.*

> *图 74-1：电子邮件通信模型。该图展示了两个用户之间典型电子邮件通信所涉及的四台设备。每台设备由多个不同的元素组成，这些元素按照黑色箭头所示进行通信。请注意这里固有的不对称性，因为用户发送电子邮件所使用的方法与从服务器检索邮件所使用的方法不同。大型阴影箭头展示了一次典型的事务：发送方编写邮件，邮件进入其本地邮件缓冲池；随后通过 SMTP 发送至发送方的本地 SMTP 服务器，再发送到接收方的 SMTP 服务器并进入该用户的收件箱；最后通常使用 POP 或 IMAP 等协议将其检索出来。*

## Protocol Roles in Email Communication / 电子邮件通信中的协议角色

You may have noticed that SMTP is used for most of this communication process. In fact, if the recipient uses a machine that runs SMTP software, which is common for those using dial-up UNIX shell Internet access, the process of sending email uses SMTP exclusively. SMTP servers must, however, always be available on the Internet and ready to accept mail. Most people access the Internet using devices that aren’t always online or that don’t run SMTP software. That is why the last step, email access and retrieval, is usually required.

> 你可能已经注意到，SMTP 被用于该通信过程中的大部分环节。事实上，如果接收方使用的是一台运行 SMTP 软件的机器（这对使用拨号 UNIX shell 互联网接入的用户来说很常见），发送电子邮件的过程将完全使用 SMTP。然而，SMTP 服务器必须在互联网上始终可用并随时准备接收邮件。大多数人使用的互联网接入设备并不总是保持在线，或者没有运行 SMTP 软件。这就是为什么通常需要最后一步——电子邮件访问与检索。

It might have been possible to define the email system so that this last step of communication was carried out using SMTP as well, which would mean the entire system used the same protocol. However, SMTP was tailored for the specific purpose of transporting and delivering email, not for remote mailbox access. It made more sense to leave the function of mailbox access to dedicated, separate protocols. This not only allows these protocols to be tailored to the needs of email recipients, but it also provides flexibility by giving users more than one option for how email is retrieved. I discuss email access protocols and methods in Chapter 78, highlighting the two most common protocols: POP and IMAP.

> 原本也可以将电子邮件系统定义为让最后一步通信同样通过 SMTP 来执行，那样整个系统就会使用同一种协议。然而，SMTP 是专门为传输和投递电子邮件而量身定制的，而不是为远程邮箱访问设计的。将邮箱访问功能交给专门的独立协议来完成更有意义。这不仅使这些协议能够根据电子邮件收件人的需求进行定制，还通过为用户提供多种邮件检索方式带来了灵活性。我将在第 78 章讨论电子邮件访问协议和方法，重点介绍两种最常见的协议：POP 和 IMAP。

The three protocols discussed here—SMTP, POP3, and IMAP—get lead billing on the TCP/IP email stage, but they rely on two other elements to play supporting roles. The first is a method of addressing email messages to ensure that they arrive at their destinations. The second is the set of message formats used to encode messages and control how they are delivered and used. These elements don’t usually get as much attention as they deserve, but they do here, as I have devoted the next two chapters to them.

> 这里讨论的三种协议——SMTP、POP3 和 IMAP——在 TCP/IP 电子邮件舞台上担任主角，但它们依赖于另外两个发挥支撑作用的元素。第一个是电子邮件消息的寻址方法，以确保消息到达目的地。第二个是用于对消息进行编码并控制其投递与使用方式的一组消息格式。这些元素通常没有得到应有的关注，但在这里我会予以重视，接下来两章就将专门介绍它们。

> **[Key Concept / 核心概念]** One of the critical requirements of an email system is that the sender and receiver of a message are not required to be on the system at the time mail is sent. TCP/IP therefore uses a communication model with several devices that allow the sender and recipient to be decoupled. The sender’s client device spools mail and moves it to the sender’s local SMTP server when it is ready for transmission; the email is then transmitted to the receiver’s SMTP server using SMTP. The email can remain on the recipient’s server for an indefinite period of time. When the recipient is ready to read it, he retrieves it using one or more of a set of mail access protocols and methods, the two most popular of which are POP and IMAP.
>
> 电子邮件系统的一项关键要求是：在发送邮件时，消息的发送方和接收方不必都在线。因此，TCP/IP 使用了一种包含多台设备的通信模型，使发送方和接收方得以解耦。发送方的客户端设备先缓冲邮件，并在准备就绪时将其移至发送方的本地 SMTP 服务器；随后，电子邮件通过 SMTP 传输至接收方的 SMTP 服务器。邮件可以在接收方的服务器上无限期地保存。当接收方准备阅读时，他会使用一组邮件访问协议和方法中的一种或多种来检索邮件，其中最流行的两种是 POP 和 IMAP。

# Chapter 75: TCP/IP Electronic Mail Addresses and Addressing / 第 75 章：TCP/IP 电子邮件地址与寻址

The entire concept of electronic mail (email) is based on an analogy: sending electronic messages is like sending paper messages. The analogy works well, because email was indeed intended to be like regular mail, only with the advantages of the technological era: speed and flexibility.

> 电子邮件（email）的整个概念建立在一个类比之上：发送电子消息就像发送纸质消息一样。这个类比非常贴切，因为电子邮件最初确实旨在模仿常规邮件，只是兼具了科技时代的优势：速度和灵活性。

One of the many similarities between email and regular mail is the need for addressing. For a message to be delivered, it is necessary for the sender to specify the recipient and provide a reasonable amount of information to indicate how and where the recipient can be reached. In TCP/IP email, a standard electronic mail address format is used for this, and support is also provided for alternative addressing schemes that may be used in special cases.

> 电子邮件与常规邮件的众多相似之处之一是需要寻址。为了使消息能够顺利投递，发送方必须指定收件人，并提供足够的信息来指明如何以及在哪里联系到该收件人。在 TCP/IP 电子邮件中，为此使用了标准的电子邮件地址格式，同时也支持在特殊情况下使用的替代寻址方案。

In this chapter, I describe how email messages are addressed. I begin with a discussion of standard email addressing in TCP/IP and how those addresses are used to determine where email should be sent. I then provide a brief discussion of historical and special email addresses that you may encounter from time to time. I also discuss the use of email address books (aliases) and how multiple recipients may be addressed, and I provide an overview of electronic mailing lists, one of the earliest ways in which electronic group communication was implemented.

> 在本章中，我将描述电子邮件消息的寻址方式。首先，我将讨论 TCP/IP 中的标准电子邮件寻址，以及如何利用这些地址确定电子邮件的发送目的地。接着，我会简要讨论你有时可能会遇到的历史地址和特殊电子邮件地址。我还将讨论电子邮件地址簿（别名）的使用以及如何向多个收件人寻址，并概述电子邮寄列表——这是实现电子群组通信最早的方式之一。

## TCP/IP Email Addressing and Address Resolution / TCP/IP 电子邮件寻址与地址解析

All communication on an internetwork requires some way of specifying the identity of the intended recipient of the communication. Most application protocols, such as the File Transfer Protocol (FTP) and Hypertext Transfer Protocol (HTTP), use conventional TCP/IP constructs—IP addresses and port numbers—to specify the destination of information to be sent. The IP address normally identifies a particular host computer, and the port number indicates a software process or application running on that computer.

> 互联网上的所有通信都需要某种方式来指定通信的目标收件人身份。大多数应用协议（如文件传输协议 FTP 和超文本传输协议 HTTP）使用传统的 TCP/IP 构造——IP 地址和端口号——来指定待发送信息的目的地。IP 地址通常标识一台特定的主机计算机，而端口号指示运行在该计算机上的软件进程或应用程序。

Email, however, uses a model for communication that differs from most applications. As you saw in the discussion of the email model in the previous chapter, one element that sets email apart from many other systems is that communication is user-oriented. Email is not sent from one machine to another, as a file is transferred using FTP. Instead, it is sent from one user to another. This is critical to the operation of the entire system. For one thing, it allows someone to retrieve email that has been sent from any number of different client computers. This allows the recipient to receive email even when traveling, for example.

> 然而，电子邮件使用的通信模型与大多数应用程序不同。正如你在上一章关于电子邮件模型的讨论中所看到的，使电子邮件区别于许多其他系统的一个要素是通信是面向用户的。电子邮件不像使用 FTP 传输文件那样从一台机器发送到另一台机器，而是从一个用户发送到另一个用户。这对整个系统的运行至关重要。首先，它允许人们从任意数量的不同客户端计算机检索发送过来的电子邮件。例如，这使得收件人在旅行时也能接收电子邮件。

Since email messaging is user-based, the addressing scheme must also be user-based. We cannot use conventional IP addresses and ports, so we need a distinct system that specifies two primary pieces of information: who the user is and where the user is located. These are, of course, analogous to a name and address on a regular mail envelope.

> 由于电子邮件消息传递是基于用户的，因此寻址方案也必须基于用户。我们不能使用传统的 IP 地址和端口，因此需要一个独立的系统来指定两个主要信息：用户是谁，以及用户位于哪里。当然，这类似于普通信封上的姓名和地址。

The idea of a user name is relatively straightforward, but identifying the location of the user is not. In regular mail, an address refers to a physical place. It would have been possible to define email addresses in the same way; that is, to have an email address refer to the user’s client machine. However, recall the other important characteristic of email delivery: it is indirect and based on the concept of a user’s local Simple Mail Transfer Protocol (SMTP) server holding received messages until they can be retrieved. The machine that the user employs to access his email may not even routinely be connected to the Internet, and it may thus not be easy to identify. And we also want a user to be able to access email from multiple machines. For all of these reasons, we want addresses to identify not the user’s specific location at any particular time, but the place where the user’s permanent mailbox lives—on the user’s SMTP server, which is permanently connected to the Internet.

> 用户名（user name）的概念相对简单，但确定用户的位置就不那么容易了。在常规邮件中，地址指的是一个物理地点。原本也可以用同样的方式定义电子邮件地址，即让电子邮件地址指向用户的客户端机器。然而，请回想电子邮件投递的另一个重要特征：它是间接的，基于用户的本地简单邮件传输协议（SMTP）服务器代为保存已接收消息直到用户检索这一概念。用户用于访问电子邮件的机器甚至可能不经常连接到互联网，因此可能不容易识别。而且我们也希望用户能够从多台机器访问电子邮件。基于所有这些原因，我们希望地址标识的不是用户在某个特定时间的具体位置，而是用户永久邮箱所在的地方——即永久连接到互联网的用户 SMTP 服务器。

### Standard DNS-Based Email Addresses / 基于 DNS 的标准电子邮件地址

In TCP/IP, the system used for identifying servers (and other machines) is the Domain Name System (DNS). DNS is a big system and is described in Part III-1 of this book, which you should read if you want to learn more. For now, it is important that you realize that in DNS, all devices on the Internet are arranged into a device-naming hierarchy, and any device can be identified using a domain name consisting of a series of text labels separated by dots.

> 在 TCP/IP 中，用于标识服务器（及其他机器）的系统是域名系统（DNS）。DNS 是一个庞大的系统，本书第 III-1 部分对此进行了描述，如果你想了解更多可以去阅读该部分。目前，重要的是要认识到，在 DNS 中，互联网上的所有设备都被排列在一个设备命名层次结构中，任何设备都可以使用由点号分隔的一系列文本标签组成的域名来标识。

The complete TCP/IP address consists of two components: a user name specification and a domain name specification. The two are connected together using the at symbol (@) to form the TCP/IP email address syntax that most of us are familiar with today: `<username>@<domainname>`.

> 完整的 TCP/IP 电子邮件地址由两个部分组成：用户名规范和域名规范。两者使用“@”符号（at symbol）连接在一起，形成我们大多数人今天都熟悉的 TCP/IP 电子邮件地址语法：`<username>@<domainname>`。

The format of `<domainname>` follows the syntax rules of DNS (see Chapter 53), which specify that it can contain only numbers and digits for each label, and periods to separate the labels. The format of `<username>` is slightly less restrictive, allowing special characters such as the underscore (`_`). Other special characters and spaces are also allowed in the `<username>` if they are surrounded by quotation marks (or otherwise marked as being part the name, such as through the use of an escape character). Domain names are case-insensitive; user names may be case-sensitive, depending on the system.

> `<domainname>` 的格式遵循 DNS 的语法规则（见第 53 章），该规则规定每个标签只能包含字母和数字（原文为 numbers and digits），并用句点分隔各个标签。`<username>` 的格式限制略少，允许使用下划线（`_`）等特殊字符。如果用引号括起来（或以其他方式标记为名称的一部分，例如使用转义字符），`<username>` 中也允许包含其他特殊字符和空格。域名不区分大小写；用户名是否区分大小写则取决于具体系统。

An example of a valid email address is `cmk@athena.mit.edu` (an address I used when I was in school many years ago). Here, `cmk` is my user name (my initials); `athena.mit.edu` is the name of the host where I was receiving mail; and `athena` is a particular system at Massachusetts Institute of Technology (`mit`), an educational institution that uses the `.edu` top-level domain.

> 一个有效的电子邮件地址示例是 `cmk@athena.mit.edu`（这是我很多年前上学时使用的地址）。这里，`cmk` 是我的用户名（我的姓名首字母）；`athena.mit.edu` 是我接收邮件的主机名；`athena` 是麻省理工学院（`mit`）的一台特定系统，该校是一所使用 `.edu` 顶级域的教育机构。

It is also possible to specify an email address using an Internet-standard Uniform Resource Locator (URL). This allows a link to be embedded in a hypertext (Web) document; when clicked, it invokes an email client to send mail to a user. Email URLs are created by preceding the address by the special URL scheme string `mailto:`, like this: `mailto:cmk@athena.mit.edu`.

> 也可以使用互联网标准的统一资源定位符（URL）来指定电子邮件地址。这样就可以在超文本（Web）文档中嵌入一个链接；点击该链接时，会调用电子邮件客户端向指定用户发送邮件。电子邮件 URL 的创建方法是在地址前面加上特殊的 URL 方案字符串 `mailto:`，例如：`mailto:cmk@athena.mit.edu`。

### Special Requirements of Email Addresses / 电子邮件地址的特殊要求

Having an email address refer to a user’s local SMTP server provides a great deal of flexibility compared to having the address mention a specific client computer. But this doesn’t provide enough flexibility to handle the following situations:

> 与在地址中指定特定的客户端计算机相比，让电子邮件地址指向用户的本地 SMTP 服务器提供了很大的灵活性。但这仍不足以灵活处理以下情况：

- An organization may want to use generic addresses that do not specify the name of the SMTP server to handle email, to make it easier for senders or clients to remember an email address. For example, if someone knew my real name and that I was at MIT, it would be easier for him to remember my email address as `cmk@mit.edu` than to remember `cmk@athena.mit.edu`.

> - 某个组织可能希望使用不指定处理电子邮件的 SMTP 服务器名称的通用地址，以便发送方或客户更容易记住电子邮件地址。例如，如果有人知道我的真实姓名并且知道我在麻省理工学院，那么记住我的电子邮件地址是 `cmk@mit.edu` 会比记住 `cmk@athena.mit.edu` 更容易。

- An administrator may change which machines handle mail over a period of time. This would mean all the users’ email addresses would have to be changed, too—and most of us know what a pain that is. For example, if I moved from the `athena` machine to the `jabberwocky` machine, my old address would need to be changed to `cmk@jabberwocky.mit.edu`. But if the address were just `cmk@mit.edu`, a server change would not affect the address.

> - 管理员可能会在一段时间后更换负责处理邮件的机器。这意味着所有用户的电子邮件地址也都必须随之更改——我们大多数人都知道那有多麻烦。例如，如果我从 `athena` 机器迁移到 `jabberwocky` 机器，我的旧地址就需要改为 `cmk@jabberwocky.mit.edu`。但如果地址只是 `cmk@mit.edu`，更换服务器就不会影响该地址。

- In larger organizations, it might be desirable to have multiple servers share the load of handling incoming email.

> - 在较大的组织中，可能希望由多台服务器共同分担处理传入电子邮件的负载。

To address all of these requirements, the DNS system includes a feature that was specifically designed to support email addressing. A special mail exchange (MX) record can be set up that specifies which SMTP server should be used for mail arriving at a particular domain name. If properly configured, this allows considerable flexibility to handle the cases described above, and more. For more details, please see the description of the MX record and DNS electronic mail support in Chapter 56.

> 为了满足上述所有要求，DNS 系统包含了一项专门为支持电子邮件寻址而设计的功能。可以设置一种特殊的邮件交换（MX）记录，用来指定发送到特定域名的邮件应由哪台 SMTP 服务器处理。如果配置得当，这将带来极大的灵活性，能够处理上述情况以及更多其他场景。有关更多详细信息，请参阅第 56 章中对 MX 记录和 DNS 电子邮件支持的描述。

> **[Key Concept / 核心概念]** Some form of addressing is required for all network communication; since email is user-oriented, email addresses are also based on users. In modern TCP/IP email, standard addresses consist of a user name, which specifies the recipient, and a domain name, which specifies the DNS domain where the user is located. A special DNS mail exchange (MX) record is set up for each domain that accepts email, so a sending SMTP server can determine what SMTP server it should use to send mail to a particular recipient.
>
> 所有网络通信都需要某种形式的寻址；由于电子邮件是面向用户的，电子邮件地址也基于用户。在现代 TCP/IP 电子邮件中，标准地址由指定收件人的用户名和指定用户所在 DNS 域的域名组成。每个接收电子邮件的域都会设置一条特殊的 DNS 邮件交换（MX）记录，以便发送方 SMTP 服务器能够确定应该使用哪台 SMTP 服务器向特定收件人发送邮件。

Suppose, for example, that I am the owner of the `pcguide.com` domain name. Email can be sent to me at `pcguide.com`, but the mail is not actually stored on any server by that name. Instead, it is redirected to the real server where my inbox is located. This allows me to handle all incoming mail to `pcguide.com`, regardless of where my mailbox is actually located.

> 例如，假设我是 `pcguide.com` 域名的所有者。电子邮件可以发送到 `pcguide.com` 上的我的地址，但邮件实际上并不存储在任何叫这个名字的服务器上。相反，它会被重定向到我的收件箱所在的真实服务器。这使我能够处理所有发送到 `pcguide.com` 的传入邮件，而无需关心我的邮箱实际位于何处。

DNS is also significant in that its MX resource records eliminate the need to relay email from one SMTP server to the next to deliver it. In modern TCP/IP, it is possible to send email directly from the sender’s SMTP server to the recipient’s server, making communication faster and more efficient. This is also discussed in Chapter 56.

> DNS 的另一个重要意义在于，它的 MX 资源记录消除了为了投递电子邮件而将其从一台 SMTP 服务器中继到另一台服务器的需要。在现代 TCP/IP 中，可以直接从发送方的 SMTP 服务器将电子邮件发送到接收方的服务器，从而使通信更快、更高效。第 56 章也对此进行了讨论。

## TCP/IP Historical and Special Email Addressing / TCP/IP 历史和特殊电子邮件寻址

TCP/IP email has been so successful that it is arguably the most important worldwide standard for electronic messaging. The widespread acceptance of email is tied inextricably to that of TCP/IP and the Internet as a whole. Since most organizations want to be part of the Internet, they connect to it and use its technologies, including DNS, which is the basis for TCP/IP email addresses. In turn, the use of simple DNS-style email addresses (`user@domain`) encourages further use of email because people find it conceptually easy to decide how to send messages.

> TCP/IP 电子邮件非常成功，可以说已成为全球最重要的电子消息传递标准。电子邮件的广泛普及与 TCP/IP 以及整个互联网的普及密不可分。由于大多数机构都希望成为互联网的一部分，它们连接到互联网并使用其技术，包括作为 TCP/IP 电子邮件地址基础的 DNS。反过来，简单的 DNS 风格电子邮件地址（`user@domain`）的使用也鼓励了电子邮件的进一步普及，因为人们在概念上觉得很容易理解如何发送消息。

TCP/IP is not, however, the only email system around. Over the years, several other networks have developed email systems. Due to the fact that the Internet is the largest internetwork in the world, TCP/IP email has often been used as a clearinghouse of sorts to link together some of these different email mechanisms. This is called gatewaying, and it allows someone using a non-SMTP email system to interact with someone using TCP/IP, and vice versa. Gatewaying is complex, in part because email systems use different ways of addressing mail. Let’s take a look at a couple of these systems and how they interact with TCP/IP.

> 然而，TCP/IP 并不是唯一的电子邮件系统。多年来，其他几个网络也开发了各自的电子邮件系统。由于互联网是世界上最大的互联网络，TCP/IP 电子邮件常常被用作某种交换中心，将这些不同的电子邮件机制连接在一起。这称为网关转换（gatewaying），它允许使用非 SMTP 电子邮件系统的人与使用 TCP/IP 的人进行交互，反之亦然。网关转换非常复杂，部分原因在于不同的电子邮件系统使用不同的邮件寻址方式。让我们来看看其中的几个系统以及它们如何与 TCP/IP 交互。

### FidoNet Addressing / FidoNet 寻址

One of the earliest independent email systems was the FidoNet, which has been around for a long time and is still in use today. FidoNet is a worldwide network connected using modems and proprietary protocols; it is, in essence, a “competitor” to the global TCP/IP Internet. I put competitor in quotes because FidoNet and the TCP/IP Internet are not really comparable in terms of number of users and the kinds of applications they support, but they are similar in overall objectives: worldwide electronic communication.

> 最早的独立电子邮件系统之一是 FidoNet，它已经存在了很长时间，并且至今仍在使用。FidoNet 是一个通过调制解调器和专有协议连接起来的全球网络；从本质上讲，它是全球 TCP/IP 互联网的一个“竞争对手”。我给“竞争对手”加上引号，是因为在用户数量和所支持的应用类型方面，FidoNet 与 TCP/IP 互联网其实并不具可比性，但它们的总体目标相似：实现全球范围的电子通信。

FidoNet users are identified using four numbers that specify the FidoNet zone, net, node, and point (connection point). These addressing elements are used for sending mail on this system, which again is completely distinct from TCP/IP. However, to allow communication between TCP/IP and FidoNet, the FidoNet administrators have set up a gateway system that allows mail to be sent to FidoNet using TCP/IP-style domain names. This style of mapping was also used by other systems with proprietary mail address formats to allow them to interface with the Internet.

> FidoNet 用户通过四个数字进行标识，这四个数字分别指定 FidoNet 的区（zone）、网络（net）、节点（node）和点（point，即连接点）。这些寻址元素用于在该系统上发送邮件，它与 TCP/IP 完全不同。然而，为了实现 TCP/IP 与 FidoNet 之间的通信，FidoNet 管理员建立了一个网关系统，允许使用 TCP/IP 风格的域名向 FidoNet 发送邮件。其他拥有专有邮件地址格式的系统也采用了这种映射方式，以便与互联网对接。

For example, if a user was on machine 4, node 205, net 141, zone 1 (North America), the FidoNet address would be `1:141/205:4`. The equivalent domain name would be `p4.f205.n141.z1.fidonet.org` and could be used for TCP/IP-style `user@domain` addressing.

> 例如，如果某用户位于第 1 区（北美）、141 号网络、205 号节点、4 号机器上，其 FidoNet 地址就是 `1:141/205:4`。对应的域名则是 `p4.f205.n141.z1.fidonet.org`，可用于 TCP/IP 风格的 `user@domain` 寻址。

### UUCP-Style Addressing / UUCP 风格寻址

An older address style commonly associated with email was the UUCP-style address. The Unix-to-Unix Copy Protocol (UUCP) was commonly used years ago to route mail before SMTP became widely deployed (again, it is still used, just not as much as before). The addresses in this system are specified as a path of hosts separated by exclamation marks (`!`). The path dictates the route that mail takes to get to a particular user, passing through a series of intermediate machines running UUCP. For example, if mail to `joe` at the host `joesplace` had to go through three hosts—`host1`, `host2`, and `host3`, the address would be `host1!host2!host3!joesplace!joe`. Since the slang term for an exclamation mark is bang, this came to be called bang path notation.

> 一种常与电子邮件联系在一起的较旧地址风格是 UUCP 风格地址。多年前，在 SMTP 广泛部署之前，Unix 到 Unix 拷贝协议（UUCP）常被用来路由邮件（同样，它如今仍在使用，只是没有以前那么普遍）。该系统中的地址指定为由感叹号（`!`）分隔的主机路径。该路径规定了邮件到达特定用户所走过的路由，途中经过一系列运行 UUCP 的中间机器。例如，如果发给主机 `joesplace` 上的 `joe` 的邮件必须经过三台主机——`host1`、`host2` 和 `host3`，那么地址就是 `host1!host2!host3!joesplace!joe`。由于感叹号的俚语叫“bang”，这种表示法因此被称为“感叹号路径表示法”（bang path notation）。

The use of UUCP-style notation was sometimes mixed with TCP/IP-style domain name address notation when DNS came into use. So you might have seen something like `host1!user@domain`. There was some confusion in how exactly to interpret such an address: Does it mean to send mail first to `host1` and then to `user@domain`? Or does it mean to first send it to the domain, which then goes to `user` at `host1`? There was no universal answer to this. The problem was mostly resolved both by the decrease in use of UUCP and the move on the part of UUCP systems to TCP/IP-style domain name addressing.

> 在 DNS 投入使用后，UUCP 风格表示法有时会与 TCP/IP 风格的域名地址表示法混用。因此，你可能会看到类似 `host1!user@domain` 这样的地址。对于如何准确解释这类地址，曾存在一些混淆：它是指先把邮件发送到 `host1`，然后再发送到 `user@domain`？还是指先发送到该域名，然后再转交给 `host1` 上的 `user`？对此并没有统一的答案。随着 UUCP 使用量的减少以及 UUCP 系统转向 TCP/IP 风格的域名寻址，这个问题基本上得到了解决。

### Addressing for Gatewaying / 用于网关转换的寻址

You may encounter email addresses that appear as if multiple TCP/IP addresses have been nested using unusual punctuation. For example, you may see something like this: `user%domain1.com@subdomain.domain2.edu`. This is a way of addressing sometimes seen when email gateways are used; it will cause the mail to be sent to `user%domain1.com` at `subdomain.domain2.edu`. The address then is interpreted as `user@domain1.com`. However, again, not all systems are guaranteed to interpret this the same way.

> 你可能会遇到看起来像是用不常见的标点符号将多个 TCP/IP 地址嵌套在一起的电子邮件地址。例如，你可能会看到这样的地址：`user%domain1.com@subdomain.domain2.edu`。这是使用电子邮件网关时有时会看到的一种寻址方式；它会使邮件被发送到 `subdomain.domain2.edu` 上的 `user%domain1.com`。然后该地址被解释为 `user@domain1.com`。然而，同样地，并不能保证所有系统都会以相同的方式解释这种地址。

Email gatewaying is not a simple matter in general, and as you can see, one reason is the use of different email address styles and the problems of consistency in how complex hybrid addresses are interpreted. However, as the Internet expands and TCP/IP becomes more widespread, it is becoming less and less common to see these older special address formats in use. They are becoming more and more a historical curiosity (unless you happen to use one of them).

> 总的来说，电子邮件网关转换并不是一件简单的事情，正如你所看到的，其中一个原因就是存在不同的电子邮件地址风格，以及在如何解释复杂混合地址方面存在一致性问题。然而，随着互联网的扩展和 TCP/IP 的日益普及，这些较旧的特殊地址格式在实际使用中已经越来越少见。它们正越来越成为一种历史奇闻（除非你恰好还在使用其中之一）。

## TCP/IP Email Aliases and Address Books / TCP/IP 电子邮件别名与地址簿

Email is analogous to regular mail but superior to it due to two main advantages of digital and electronic communication. One advantage is speed, which is why modern Internet users have come up with the slang term snail mail to refer to the regular postal service. But the other advantage, flexibility, is also essential. Email allows you to send messages easily in ways that would be cumbersome with regular mail. And one of the ways this flexibility can be seen is in addressing.

> 电子邮件与常规邮件类似，但由于数字和电子通信的两个主要优势而优于常规邮件。一个优势是速度，这就是为什么现代互联网用户发明了“蜗牛邮件”（snail mail）这个俚语来指代常规邮政服务。而另一个优势——灵活性——同样至关重要。电子邮件允许你以在常规邮件中会非常繁琐的方式轻松发送消息。寻址就是体现这种灵活性的方面之一。

The first way that email addressing is flexible is that most email clients support advanced features that allow users to specify the identity of recipients in convenient ways. While TCP/IP addressing is fairly straightforward, remembering the addresses of everyone you know is difficult. In the real world, we use address books to help us remember addresses. With email, we can do the same by allowing email software to associate a name with an email address.

> 电子邮件寻址灵活性的第一个体现是，大多数电子邮件客户端都支持高级功能，允许用户以方便的方式指定收件人的身份。虽然 TCP/IP 寻址相当直观，但记住你认识的每个人的地址却很困难。在现实世界中，我们使用通讯录来帮助记忆地址。在电子邮件中，我们也可以这样做，让电子邮件软件将姓名与电子邮件地址关联起来。

This is usually done in one of two ways. In old-fashioned, text-based email such as that used on many UNIX systems, name and address association is performed using aliases. These are short forms for email addresses that save typing. For example, I often send email to my wife, Robyn, but I’m too lazy to type in her complete address all the time. So I have defined an alias for her in my email program called simply `r`. I enter the mail command and specify the alias `r` as the intended recipient, and it expands her email address for me.

> 这通常通过以下两种方式之一来实现。在许多 UNIX 系统上使用的老式纯文本电子邮件中，姓名与地址的关联是通过别名（aliases）完成的。别名是电子邮件地址的简写形式，可以节省输入时间。例如，我经常给妻子 Robyn 发电子邮件，但我懒得每次都输入她的完整地址。于是我在我的邮件程序中为她定义了一个别名，简称为 `r`。我只需输入邮件命令并将别名 `r` 指定为目标收件人，程序就会自动替我展开为她的电子邮件地址。

In modern graphical email systems, aliases aren’t used. Instead, an electronic address book is usually implemented, which is the equivalent of the paper address book. The difference is that there is no manual copying; you just choose the name from the list using your mouse.

> 在现代图形化电子邮件系统中，不再使用别名，而是通常实现了一个电子地址簿（address book），它相当于纸质通讯录。区别在于无需手动抄写，你只需用鼠标从列表中选择名字即可。

### Multiple Recipient Addressing / 多收件人寻址

Another advantage of email addressing is that it allows the easy specification of multiple recipients. With paper mail, sending a message to ten people means you need ten copies of the message, ten envelopes, and ten stamps. With email, you just list the recipient addresses separated by a comma in the recipient list: `<user1@domain1>,<user2@domain2>,<user3@domain3>`. A separate copy is mailed to each recipient. Of course, aliases and/or address books can be used to specify each recipient here as well, making this even simpler.

> 电子邮件寻址的另一个优势是可以轻松地指定多个收件人。对于纸质邮件，将一封信发送给十个人意味着你需要十份信件副本、十个信封和十张邮票。而对于电子邮件，你只需在收件人列表中用逗号分隔列出各个收件人地址：`<user1@domain1>,<user2@domain2>,<user3@domain3>`。系统会向每个收件人发送一份独立的副本。当然，这里同样可以使用别名和/或地址簿来指定每个收件人，使其更加简便。

Since email makes it so easy for one person to send information to a set of others, so-called one-to-many messaging, it was also one of the first ways in which electronic group communication was implemented. Prior to email, sharing information in a group setting required either a face-to-face meeting or a telephone conference call. In both cases, all parties must be present simultaneously, and a cost is involved, especially when the parties are geographically distant.

> 由于电子邮件使一个人向一组其他人发送信息（即所谓的一对多消息传递）变得非常容易，它也是最早实现电子群组通信的方式之一。在电子邮件出现之前，在群组环境中共享信息要么需要面对面开会，要么需要召开电话会议。在这两种情况下，所有参与方都必须同时在场，而且会产生费用，尤其是当各方在地理位置上相距较远时。

With email, a group of individuals can share information without needing to meet or even be available at the same time. Suppose a group comprises four individuals: Ellen, Joe, Jane, and Tom. Ellen has a proposal that she wants to discuss. She sends it to Joe, Jane, and Tom. Each recipient will read it at a time convenient for him or her. Each person can then reply back to the group. For example, Tom might have a comment on the proposal, so he just sends it to Ellen, Joe, and Jane. Most email clients include a group reply feature for this purpose.

> 有了电子邮件，一组人无需见面，甚至无需同时在线即可共享信息。假设一个小组由四个人组成：Ellen、Joe、Jane 和 Tom。Ellen 有一份提案想要讨论，于是她将其发送给 Joe、Jane 和 Tom。每位收件人都会在各自方便的时间阅读它，然后每个人都可以回复给整个小组。例如，Tom 可能对该提案有意见，于是他只需将回复发送给 Ellen、Joe 和 Jane。大多数电子邮件客户端都为此提供了“全部回复”（group reply）功能。

### Mailing Lists / 邮寄列表

In larger groups, communication by typing the addresses of each recipient becomes cumbersome. Instead, a mailing list is used. The list is created by an individual termed the list owner and contains the email addresses of all the members of the group. A special list address is created, which functions just like a regular email address. However, when anyone sends mail to this special address, it is not simply deposited into a mailbox. It is instead intercepted by special software that processes the message and sends it out automatically to all recipients on the list. Any recipient can reply to the list address, and all members will receive the reply.

> 在较大的群组中，通过手动输入每个收件人的地址来进行通信会变得很繁琐。因此，人们会使用邮寄列表（mailing list）。该列表由称为列表所有者（list owner）的个人创建，其中包含群组所有成员的电子邮件地址。系统会创建一个特殊的列表地址，它的功能就像普通的电子邮件地址一样。但是，当任何人向这个特殊地址发送邮件时，邮件并不会简单地存入某个邮箱，而是会被专用软件拦截，由软件处理并自动转发给列表中的所有收件人。任何收件人都可以回复给该列表地址，所有成员都会收到该回复。

Many other ways can be used by groups to share information today, such as using World Wide Web bulletin boards, Usenet newsgroups, Internet Relay Chat (IRC), and so forth. Some of these have a lot of features that make mailing lists seem unsophisticated by comparison. Despite this, electronic mailing lists are still very popular, largely because email is the most universal Internet communication method and one of the easiest methods to use.

> 如今，群组还可以通过许多其他方式共享信息，例如使用万维网公告板（论坛）、Usenet 新闻组、互联网中继聊天（IRC）等等。其中一些方式具有丰富的功能，相比之下邮寄列表显得比较简单。尽管如此，电子邮寄列表仍然非常流行，很大程度上是因为电子邮件是最通用的互联网通信方式，也是最易于使用的方式之一。

Many thousands of mailing lists are in use on the Internet, covering every subject imaginable. Each list differs in a number of regards, including the following five aspects:

> 互联网上有成千上万个邮寄列表在使用，涵盖了你能想象到的每一个主题。每个列表在多个方面各不相同，其中包括以下五个方面：

- Implementation Usually, some sort of special software is used to allow the list owner to manage it, add and remove users, and set parameters that control how the list operates. These programs are commonly called robots or listservs (list servers). One of the more common listservs is named Majordomo. Some mailing lists are actually implemented and managed using the Web. (The line between Internet applications continues to get more and more blurry.)

> - 实现方式（Implementation）：通常使用某种专用软件，让列表所有者能够管理列表、添加和删除用户，以及设置控制列表运行方式的参数。这些程序通常被称为机器人（robots）或列表服务器（listservs）。较常见的列表服务器之一名叫 Majordomo。有些邮寄列表实际上是通过 Web 实现和管理的。（互联网应用之间的界限正变得越来越模糊。）

- Subscription Rules and Technique Some mailing lists are open to anyone who wishes to join; others are by invitation only. Most allow a new subscriber to join automatically using software; others require the list owner to add new members.

> - 订阅规则与方式（Subscription Rules and Technique）：有些邮寄列表对任何想加入的人开放；另一些则仅限受邀加入。大多数列表允许新订阅者通过软件自动加入；另一些则需要由列表所有者手动添加新成员。

- Management Method and Style The list owner decides what is acceptable for discussion on the list. Some lists are moderated, meaning that all submissions to the list must be approved by the list owner before they are sent to list members. Some lists allow mail to the list from nonmembers, and some do not.

> - 管理方法与风格（Management Method and Style）：列表所有者决定列表中允许讨论的内容。有些列表是经过审核的（moderated），意味着所有提交到列表的邮件在发送给列表成员之前都必须获得列表所有者的批准。有些列表允许非成员向列表发邮件，而另一些则不允许。

- Culture Like all groups, groups of people on mailing lists have their own culture, interesting personalities, and other unique traits. New members of a list are often encouraged to read the list and not send to it for a while until they become accustomed to it and how it works. This is similar to the acclimation process for Usenet newbies (Usenet is covered in Chapter 85).

> - 文化（Culture）：像所有群体一样，邮寄列表中的群体也有自己的文化、有趣的人物以及其他独特特征。列表的新成员通常被鼓励在一段时间内只阅读而不发信，直到他们习惯了列表的氛围和运作方式。这类似于 Usenet 新手的适应过程（Usenet 将在第 85 章中介绍）。

- Special Features Some lists support special features, such as the ability to subscribe in digest mode (where messages are collected into large digests to reduce the number of individual messages sent) or to access messages on the Web.

> - 特殊功能（Special Features）：有些列表支持特殊功能，例如能够以摘要模式（digest mode）订阅（将多条消息收集汇总成大型摘要，以减少发送的单独邮件数量），或者支持通过 Web 访问历史消息。

> **[Key Concept / 核心概念]** One of the many benefits of email is that it is easy to send a message to many people at once, simply by specifying several recipient addresses. This permits easy and simple group communication, because each recipient can then send a group reply to respond to each of the people who were sent the original message. Electronic mailing lists provide a more formalized way for groups to exchange ideas and information; many thousands of such lists are in use on the Internet.
>
> 电子邮件的众多好处之一是可以轻松地一次向多人发送消息，只需指定多个收件人地址即可。这使得群组通信变得轻松简单，因为每个收件人随后都可以发送“全部回复”来回应原始消息的所有收件人。电子邮寄列表为群组交流思想和信息提供了一种更为正式的方式；互联网上有成千上万个这样的列表正在使用中。

# Chapter 76: TCP/IP Electronic Mail Message Formats and Message Processing: RFC 822 and MIME / 第 76 章：TCP/IP 电子邮件报文格式与报文处理：RFC 822 与 MIME

The advantages of using computers for communication are obvious, but some limitations are also imposed by the use of computer technology. When I compare electronic mail (email) to regular mail, I always point out that email is much faster and more flexible in how it can be delivered, and this istrue. An email message can reach its destination in seconds, while a conventional letter can take days.

> 使用计算机进行通信的优势显而易见，但计算机技术的应用也带来了一些限制。当我将电子邮件（email）与传统信件进行比较时，我总是指出电子邮件的投递速度要快得多，方式也更加灵活，这确实如此。一封电子邮件可以在几秒钟内到达目的地，而一封传统信件可能需要几天时间。

However, one significant drawback of using computers to communicate is that they are not very flexible in figuring out how to understand messages. Consider that anyone can put any type of letter, memorandum, or other communication in an envelope and send it to you, and assuming you know the language in which it is written, you can open the envelope and probably understand it. You can figure out how to deal with a date that appears in an unusual place in the letter, or your name appearing at the top compared to the bottom, or the body of the message being structured in different ways. You can read notes that are typed or handwritten in pen, pencil, or crayon—as long as the letters are decipherable, you can understand what is being said.

> 然而，使用计算机进行通信的一个显著缺点是，它们在理解报文内容方面不够灵活。试想一下，任何人都可以把任何类型的信件、备忘录或其他通信内容放进信封寄给你；只要你懂它所使用的语言，打开信封后通常就能看懂。即使日期出现在信中不寻常的位置，或者你的名字出现在顶部而不是底部，又或者正文采用不同的结构，你也能自行弄明白。无论是打印的文字，还是用钢笔、铅笔或蜡笔手写的便条，只要字迹尚可辨认，你都能理解其中传达的意思。

Computers are not good at deciphering such subtleties. It is for that reason that email systems must rely on standard message formats to ensure that all messages have the same form and structure. This then makes it possible for all devices in the email system to read and understand one another’s messages, to enable TCP/IP email to work on many different types of computers.

> 计算机并不擅长辨识这类细微差别。正因如此，电子邮件系统必须依赖标准的报文格式，以确保所有报文都具有相同的形式和结构。这样一来，电子邮件系统中的所有设备就都能读取并理解彼此的报文，从而使 TCP/IP 电子邮件能够在许多不同类型的计算机上正常运行。

In this chapter, I describe the two formats used for TCP/IP email messages: the main TCP/IP email standard, which is called the RFC 822 format after the standard that defines it, and the Multipurpose Internet Mail Extensions (MIME) standard, which greatly expands the ability of email to support the communication of different types of information by defining methods of encoding various media and non-English-language text into the standard RFC 822 format.

> 在本章中，我将介绍用于 TCP/IP 电子邮件报文的两种格式：一是主要的 TCP/IP 电子邮件标准，即以其定义标准命名的 RFC 822 格式；二是多用途互联网邮件扩展（Multipurpose Internet Mail Extensions，MIME）标准，它通过定义将各种媒体和非英语文本编码到标准 RFC 822 格式中的方法，极大地扩展了电子邮件支持多种类型信息通信的能力。

## TCP/IP Email RFC 822 Standard Message Format Overview / TCP/IP 电子邮件 RFC 822 标准报文格式概述

One of the most astute observations I have read about internetworking applications asserts that their usefulness is proportional to the number of people who use them. TCP/IP email is a great example. It is a powerful communication method in large part because almost everyone with a computer today participates in the system. The more people who sign on to use email, the more powerful it becomes.

> 关于互联网应用，我读过最精辟的观点之一是：它们的实用性与使用人数成正比。TCP/IP 电子邮件就是一个绝佳的例子。它之所以成为一种强大的通信方式，很大程度上是因为如今几乎每个拥有计算机的人都参与在这个系统中。注册并使用电子邮件的人越多，它的威力就越大。

The creators of TCP/IP email realized that people who use the system would employ many different types of hardware and software. To ensure that everyone was able to understand all email messages, regardless of who sent them, they specified a common message format for email messages. This format doesn’t have an official fancy name; it is simply known by the name of the standard that defines it: the RFC 822 message format.

> TCP/IP 电子邮件的创建者意识到，使用该系统的人们会采用许多不同类型的硬件和软件。为了确保无论发送者是谁，每个人都能理解所有电子邮件报文，他们为电子邮件制定了一种通用的报文格式。这种格式没有正式的华丽名称，人们通常直接以定义它的标准名称来称呼它：RFC 822 报文格式。

> **[Related Information / 相关信息]** This discussion will make certain references to the discussion of the Simple Mail Transfer Protocol (SMTP; see Chapter 77) but was designed so that you could read it prior to learning about SMTP without getting confused.
>
> 本节讨论会多次提及简单邮件传输协议（SMTP；见第 77 章），但其内容安排使你可以在学习 SMTP 之前先行阅读，而不会产生困惑。

The primary protocol for delivering email is Simple Mail Transfer Protocol (SMTP). For this reason, the message format used for TCP/IP email could be considered SMTP’s protocol message format, not unlike the special message formats discussed for other protocols, such as the Internet Protocol (IP) and the Transmission Control Protocol (TCP). However, the TCP/IP email message format is used not only by SMTP, but by all protocols and applications that deal with email. This includes the mail-access protocols Post Office Protocol (POP3) and Internet Message Access Protocol (IMAP), as well as others. It was also intended to be potentially usable by other non-TCP/IP mail delivery protocols. Perhaps for this reason, the TCP/IP email format was not specified as part of the SMTP itself, RFC 821, but was specified in a companion document, RFC 822. Both were published in1982.

> 投递电子邮件的主要协议是简单邮件传输协议（SMTP）。因此，用于 TCP/IP 电子邮件的报文格式可以被视为 SMTP 的协议报文格式，类似于此前讨论过的其他协议（如互联网协议 IP 和传输控制协议 TCP）的专用报文格式。不过，TCP/IP 电子邮件报文格式不仅被 SMTP 使用，还被所有处理电子邮件的协议和应用程序所使用，包括邮局协议（POP3）、互联网邮件访问协议（IMAP）等邮件访问协议。它还被设计为可能供其他非 TCP/IP 邮件投递协议使用。也许正是出于这个原因，TCP/IP 电子邮件格式并没有作为 SMTP 本身（RFC 821）的一部分来规范，而是在一份配套文档 RFC 822 中加以定义。这两份文档均发布于 1982 年。

### Development of the RFC 822 Message Format Standard / RFC 822 报文格式标准的发展

The history of the message format used in TCP/IP starts long before 1982. It was originally defined as the format for passing text messages on the Internet’s precursor, the ARPAnet, in the early 1970s. The format was refined several times, leading to the publication in 1977 of the important email standard RFC 733, “Standard for the Format of ARPA Network Text Messages.” RFC 822 later streamlined the contents of RFC 733, removing some of the features described in the earlier standard that failed to gain acceptance and simplifying the specification.

> TCP/IP 所用报文格式的历史远早于 1982 年。它最初是在 20 世纪 70 年代初作为在互联网前身 ARPAnet 上传递文本消息的格式而定义的。该格式经过多次改进，最终在 1977 年发布了重要的电子邮件标准 RFC 733——《ARPA 网络文本消息格式标准》（Standard for the Format of ARPA Network Text Messages）。后来，RFC 822 精简了 RFC 733 的内容，移除了早期标准中一些未能得到广泛接受的特性，并简化了规范。

In 2001, both SMTP and the RFC 822 message format were revised; SMTP is now described in RFC 2821 and the message format in RFC 2822. This newer standard makes relatively small changes to the RFC 822 message format to reflect modern use of TCP/IP email. Even though RFC 2822 is the current standard, the original name is still the one most commonly used. I will respect that convention in this discussion, describing the message format based on RFC 2822 while still calling it the RFC 822 message format.

> 2001 年，SMTP 和 RFC 822 报文格式都进行了修订；SMTP 现在由 RFC 2821 描述，报文格式则由 RFC 2822 描述。这一较新的标准对 RFC 822 报文格式所做的改动相对较小，以反映现代 TCP/IP 电子邮件的使用情况。尽管 RFC 2822 是当前标准，但原始名称仍然最为常用。在本章的讨论中，我将沿用这一惯例：基于 RFC 2822 来描述报文格式，但仍称其为 RFC 822 报文格式。

The RFC 822 format describes the form, structure, and content of TCP/IP email messages. It is, as I said, analogous to the message formats used for other protocols in TCP/IP. Like those other formats, the RFC 822 format can be logically divided into two main sections: the message header, which contains important control and descriptive information, and the message body or payload, which carries the data.

> RFC 822 格式描述了 TCP/IP 电子邮件报文的形式、结构和内容。正如我所说，它类似于 TCP/IP 中其他协议所使用的报文格式。与这些格式一样，RFC 822 格式在逻辑上也可以划分为两个主要部分：包含重要控制和描述信息的报文头部（message header），以及承载数据的报文主体（message body）或载荷（payload）。

### Overview of RFC 822 Messages / RFC 822 报文概述

Where RFC 822 differs from the field formats of other protocols is in expression. Most TCP/IP protocols encode header information into a compact set of bytes that are read and understood based on their location in the message and the semantic meaning assigned to them. Consider IP, for example. The ninth byte of every IP datagram is the Time to Live (TTL) field, which is encoded as a value from 0 to 255. A device reading an IP datagram simply knows that byte number 9 contains the TTL value. If it sees the binary value 00010011 there, it knows the TTL value for this datagram is the decimal value 19.

> RFC 822 与其他协议字段格式的不同之处在于表达方式。大多数 TCP/IP 协议将头部信息编码为一组紧凑的字节，并依据它们在报文中的位置及其被赋予的语义来进行读取和理解。以 IP 为例：每个 IP 数据报的第 9 个字节都是生存时间（Time to Live，TTL）字段，编码为 0 到 255 之间的值。读取 IP 数据报的设备直接知道第 9 个字节存放的是 TTL 值；如果它在那里看到二进制值 00010011，就知道该数据报的 TTL 值为十进制的 19。

In contrast, RFC 822 messages do not use a binary format. They are composed entirely of lines of regular ASCII text (as used in the United States, called US-ASCII by the standard), even the headers. Each line ends with an ASCII carriage return (CR) character, followed by a line feed (LF) character; the combination is collectively termed CRLF. Each line of text should be 78 or fewer characters (not including the terminating CRLF) and must not be more than 998 characters (again, excluding the CRLF). Also, the CR and LF characters must not appear by themselves within thetext.

> 相比之下，RFC 822 报文不使用二进制格式。它们完全由普通 ASCII 文本行（美国使用的 ASCII，标准中称为 US-ASCII）组成，就连头部也是如此。每一行都以一个 ASCII 回车符（CR）后跟一个换行符（LF）结尾；这一组合统称为 CRLF。每行文本应不超过 78 个字符（不包括结尾的 CRLF），并且绝不能超过 998 个字符（同样不包括 CRLF）。此外，CR 和 LF 字符不得在文本内部单独出现。

The RFC 822 message begins with a set of lines of text that collectively make upthe message header. Each header field is expressed in the following form, in text: `<header name>: <header value>`. So, for example, if a TTL field were in an RFC 822 message (which it isn’t, as that concept is not particular to email) and a value of 19 needed to be expressed, the header field would appear like this: `Time to Live: 19`.

> RFC 822 报文以一组共同构成报文头部的文本行开头。每个头部字段都采用如下文本形式表示：`<header name>: <header value>`。例如，假设 RFC 822 报文中存在 TTL 字段（实际上并没有，因为这个概念并非电子邮件所特有），且需要表达的值为 19，那么该头部字段就会显示为：`Time to Live: 19`。

This expressing of all fields as simple text means each header takes up more space in each message; the string `Time To Live: 19` takes up 18 bytes including the terminating CRLF, whereas the binary-encoded TTL field in the IP header takes only a single byte. What we gain from this are two important benefits:

> 将所有字段都表示为简单文本意味着每个头部在报文中占用的空间更大；字符串 `Time To Live: 19` 连同结尾的 CRLF 共占用 18 个字节，而 IP 头部中以二进制编码的 TTL 字段仅占用 1 个字节。但这样做为我们带来了两个重要好处：

- Any user can easily check the headers and immediately understand what headers are present and what their values are, which makes RFC 822 messages very readable.

> - 任何用户都可以轻松查看头部，并立即明白存在哪些头部以及它们的值是什么，这使得 RFC 822 报文具有极高的可读性。

- Since each header is explicitly labeled, RFC 822 messages can vary in terms of the number of headers they contain and even in what order they appear, making them flexible.

> - 由于每个头部都有明确的标签，RFC 822 报文在包含的头部数量以及头部出现的顺序上都可以灵活变化，从而具备很强的灵活性。

### General RFC 822 Message Structure / RFC 822 通用报文结构

The RFC 822 message always starts with a set of header fields (as described in the next section). After all the headers, an empty line must occur. This consists simply of the characters CRLF alone, immediately following the CRLF at the end of the final header field line. Seeing two CRLF character pairs in sequence tells the device reading the message that the end of the headers has been reached. All the remaining lines are considered the body of the message. Like the header lines, body lines are composed of ASCII text and must be no more than 998 characters, with 78 characters or fewer recommended (for easier reading on standard 80-character terminal displays).

> RFC 822 报文总是以一组头部字段（如下一节所述）开头。在所有头部之后，必须出现一个空行。该空行仅由单独的 CRLF 字符组成，紧跟在最后一个头部字段行末尾的 CRLF 之后。读取报文的设备一旦看到连续的两个 CRLF 字符对，就知道已经到达了头部的末尾。其余所有行都被视为报文正文。与头部行一样，正文行也由 ASCII 文本组成，长度不得超过 998 个字符，建议不超过 78 个字符（以便在标准的 80 字符终端显示器上更易于阅读）。

> **[Key Concept / 核心概念]** To ensure that every device on a TCP/IP internetwork can read email sent by every other device, all messages are required to adhere to a specific structure. The standard that first specified the form of modern TCP/IP email messages was RFC 822, and as a result, this is now called the RFC 822 message format. An RFC 822 message consists of a set of message headers and a message body, which are separated by a blank line. RFC 822 messages must contain only plain ASCII text characters. Each line must be no more than 1,000 characters in length, and the last two characters must be the ASCII CR and LF characters to mark the end of the line.
>
> 为了确保 TCP/IP 互联网上的每台设备都能读取其他设备发送的电子邮件，所有报文都必须遵循特定的结构。最先规范现代 TCP/IP 电子邮件报文形式的标准是 RFC 822，因此该格式现在被称为 RFC 822 报文格式。RFC 822 报文由一组报文头部和一个报文正文组成，两者之间以一个空行分隔。RFC 822 报文必须仅包含纯 ASCII 文本字符。每行长度不得超过 1,000 个字符，最后两个字符必须是用来标记行尾的 ASCII CR 和 LF 字符。

Since both the header and body of email messages are simply ASCII text, the entire message is just a text file, so these messages are very readable and also easy to create. You can use a simple text editor to create a complete email message, including headers, and it can be read with a simple text display utility. This contributes to email’s universal appeal.

> 由于电子邮件报文的头部和正文都是简单的 ASCII 文本，整封报文其实就是一个文本文件，因此这些报文不仅可读性很高，而且易于创建。你可以使用简单的文本编辑器创建包含头部在内的完整电子邮件报文，也可以用简单的文本显示工具来阅读它。这也造就了电子邮件的普及与广泛吸引力。

The drawback is that the decision to make messages entirely ASCII means that no native support is available in RFC 822 messages for anything that requires more complex structuring or that cannot be expressed using the limited number of ASCII characters. So, you cannot express pictures, binary files, spreadsheets, sound clips, and similar types of files directly using ASCII. Also, the use of ASCII makes RFC 822 well suited to expressing messages in English but not in many other languages thatuse characters that ASCII cannot represent. All of these limitations eventually prompted the creation of the enhanced MIME message format, which we will explore in detail later in this chapter.

> 缺点在于，决定让报文完全采用 ASCII 意味着 RFC 822 报文对任何需要更复杂结构或无法用有限 ASCII 字符表示的内容都不提供原生支持。因此，你不能直接用 ASCII 表示图片、二进制文件、电子表格、音频剪辑及类似类型的文件。此外，使用 ASCII 使 RFC 822 非常适合表达英语报文，但不适用于许多包含 ASCII 无法表示的字符的其他语言。所有这些限制最终促使了增强型 MIME 报文格式的诞生，我们将在本章后面详细探讨。

## TCP/IP Email RFC 822 Standard Message Format Header Fields and Groups / TCP/IP 电子邮件 RFC 822 标准报文格式头部字段与字段组

The RFC 822 message format describes the structure and content of TCP/IP email messages. The structure is intentionally designed to be simple and easy to create and understand. Each message begins with a set of headers that describe the message and its contents. An empty line marks the end of the headers, and then the message body follows.

> RFC 822 报文格式描述了 TCP/IP 电子邮件报文的结构和内容。该结构有意设计得简单，易于创建和理解。每封报文都以一组描述报文及其内容的头部开头，用一个空行标记头部结束，随后是报文正文。

The message body contains the actual text that the sender is communicating to the recipient(s), while the message header contains information that serves various purposes. The header helps control how the message is processed by specifying who the recipients are, describing the contents of the message, and providing information to a recipient of a message about processing that occurred on the message as it was delivered.

> 报文正文包含发送者向收件人传达的实际文本，而报文头部包含用于各种目的的信息。头部通过指定收件人、描述报文内容以及向收件人提供报文在投递过程中经历的处理信息，来帮助控制报文的处理方式。

### Header Field Structure / 头部字段结构

As mentioned earlier, the `<header name>` field is the name of the header, and the `<header value>` is the value associated with that header, which depends on the header type. Like all RFC 822 lines, headers must be no more than 998 characters long and are recommended to be no more than 78 characters in length, for easier readability. The RFC 822 and 2822 standards support a special syntax for allowing headers to be folded onto multiple lines if they are very lengthy. This is done by continuing a header value onto a new line, which must begin with at least one white-space character, such as white space or a tab character, like this:

> 如前所述，`<header name>` 字段是头部的名称，`<header value>` 是与该头部关联的值，其格式取决于头部类型。与所有 RFC 822 行一样，头部长度不得超过 998 个字符，为便于阅读，建议不超过 78 个字符。RFC 822 和 2822 标准支持一种特殊语法，允许在头部非常长时将其折叠（fold）到多行中。具体做法是将头部值延续到一个新行上，且新行必须以至少一个空白字符（如空格或制表符）开头，如下所示：

```
<header name>: <header value part 1>
<white space> <header value part 2>
<white space> <header value part 3>
```

> ```
> <header name>: <header value part 1>
> <white space> <header value part 2>
> <white space> <header value part 3>
> ```

The tab character is most often used for this purpose. So, for example, if we wanted to specify a large number of recipients for a message, we could do it as follows:

> 制表符最常用于此目的。因此，例如，如果我们想为一封报文指定大量收件人，可以按如下方式编写：

```
To:<tab>person1@domain1.org, person2@domain2.com,
<tab>person3@domain3.net, person4@domain4.edu
```

> ```
> To:<tab>person1@domain1.org, person2@domain2.com,
> <tab>person3@domain3.net, person4@domain4.edu
> ```

### Header Field Groups / 头部字段组

The RFC 822 message format specifies many types of headers that can be included in email messages. A small number of headers are mandatory, meaning they must be included in all messages. Some are not mandatory but are usually present, because they are fundamental to describing the message. Other optional headers are included only when needed.

> RFC 822 报文格式规定了许多可以包含在电子邮件报文中的头部类型。少数头部是必需的（mandatory），意味着所有报文中都必须包含它们。有些头部不是必需的，但通常会出现，因为它们对于描述报文至关重要。其他可选头部则仅在需要时包含。

To help organize the many headers, the RFC 2822 standard categorizes them into header field groups (as did RFC 822, though the groups are a little different in the older standard):

> 为了便于组织这众多的头部，RFC 2822 标准将它们划分为若干个头部字段组（RFC 822 也是如此，不过旧标准中的分组略有不同）：

- **Origination Date Field** Specifies the date and time that the message was made ready for delivery; see the next section for details. (This field is in its own group for reasons that are unclear to me; perhaps just because it is so important.)

> - **Origination Date Field（创建日期字段）** 指定报文准备好进行投递的日期和时间；详见下一节。（该字段单独成组，原因我也不太清楚，也许只是因为它非常重要。）

- **Originator Fields** Contain information about the sender of the message.

> - **Originator Fields（发起者字段）** 包含关于报文发送者的信息。

- **Destination Address Fields** Specify the recipient(s) of the message, which may be in one of three different recipient classes: the primary recipients (“To”), copied recipients (“Cc”), and blind-copied recipients (“Bcc”).

> - **Destination Address Fields（目的地址字段）** 指定报文的收件人，收件人可能属于以下三种类别之一：主要收件人（“To”）、抄送收件人（“Cc”）和密送收件人（“Bcc”）。

- **Identification Fields** Contain information to help identify the message.

> - **Identification Fields（标识字段）** 包含有助于标识报文的信息。

- **Informational Fields** Contain optional information to help make clear to the recipient what the message is about.

> - **Informational Fields（信息字段）** 包含可选信息，用于向收件人清楚说明报文的主题内容。

- **Resent Fields** Preserve the original originator, destination, and other fields when a message is resent.

> - **Resent Fields（重发字段）** 当报文被重新发送（转发）时，保留原始的发起者、目的地及其他字段。

- **Trace Fields** Show the path taken by mail as it was transported.

> - **Trace Fields（跟踪字段）** 显示邮件在传输过程中经过的路径。

In addition, the format allows other user-defined fields to be specified, as long as they correspond to the standard `<header name>: <header value>` syntax. This can be used to provide additional information of various sorts. For example, sometimes the email client software will include a header line indicating the name and version of the software used to compose and send the message. As you’ll see later in this chapter, MIME uses new header lines to encode information about MIME messages.

> 此外，该格式还允许指定其他用户自定义字段，只要它们符合标准的 `<header name>: <header value>` 语法即可。这可用于提供各种额外信息。例如，有时电子邮件客户端软件会包含一个头部行，指示用于撰写和发送该报文的软件名称和版本。正如你将在本章后面看到的，MIME 正是使用新的头部行来编码有关 MIME 报文的信息。

> **[Key Concept / 核心概念]** Each RFC 822 message begins with a set of headers that carry essential information about the message. These headers are used to manage how the message is processed and interpreted, and they also describe the contents of the message body. Each header consists of a header name and a header value. More than a dozen different standard RFC 822 headers are available for use and organized into groups. It is also possible to define custom user headers.
>
> 每封 RFC 822 报文都以一组携带报文关键信息的头部开头。这些头部用于管理报文的处理和解析方式，同时也描述报文正文的内容。每个头部都由一个头部名称和一个头部值组成。有十多种不同的标准 RFC 822 头部可供使用，并按组进行组织。此外，还可以定义自定义用户头部。

### Common Header Field Groups and Header Fields / 常见头部字段组与头部字段

Table 76-1 describes the header fields in TCP/IP email messages and how they areused.

> 表 76-1 描述了 TCP/IP 电子邮件报文中的头部字段及其用途。

![Table 76-1: RFC 822 Email Header Field Groups and Fields / 表 76-1：RFC 822 电子邮件头部字段组与字段](images/table_76_1.png)

![Table 76-1: RFC 822 Email Header Field Groups and Fields (continued) / 表 76-1：RFC 822 电子邮件头部字段组与字段（续）](images/table_76_1_cont.png)

## TCP/IP Email RFC 822 Standard Message Format Processing and Interpretation / TCP/IP 电子邮件 RFC 822 标准报文格式的处理与解析

The standards that define SMTP describe the protocol as being responsible for transporting mail objects. A mail object is described as consisting of two components: a message and an envelope. The message is everything in the email message, including both message header and body; the envelope contains all the information necessary to accomplish transport of the message.

> 定义 SMTP 的标准将该协议描述为负责传输邮件对象（mail object）。一个邮件对象由两个部分组成：报文（message）和信封（envelope）。报文是电子邮件中的所有内容，包括报文头部和正文；信封则包含完成报文传输所必需的全部信息。

The distinction between these objects is important technically. Just as the postal service looks only at the envelope and not its contents in determining what to do with a letter, SMTP likewise looks only at the envelope in deciding how to send a message. It does not rely on the information in the actual message itself for basic transport purposes.

> 在技术上，区分这两个对象非常重要。就像邮政服务在决定如何处理一封信时只看信封而不看信封里的内容一样，SMTP 在决定如何发送报文时也只看信封。出于基本传输的目的，它并不依赖实际报文本身中的信息。

So the envelope is not the same as the message headers. However, as you can tell by looking at the list of email headers, each message includes the recipients and other information needed for mail transport. For this reason, it is typical for an email message to be specified with enough header information to accomplish its own delivery. Email software can process and interpret the message to construct the necessary envelope for SMTP to transport the message to its destination mailbox. The distinction between an email message and its envelope is discussed in more detail in the section describing SMTP mail transfers, in Chapter 77.

> 因此，信封与报文头部并不相同。不过，从电子邮件头部列表中可以看出，每封报文都包含了收件人以及邮件传输所需的其他信息。因此，电子邮件报文通常会带有足以完成自身投递的头部信息。电子邮件软件可以处理并解析该报文，以构造 SMTP 将报文传输到目标邮箱所需的信封。第 77 章描述 SMTP 邮件传输的一节将更详细地讨论电子邮件报文与其信封之间的区别。

The processing of RFC 822 messages is relatively straightforward, due again to the simple RFC 822 message format. The creation of the complete email message begins with the creation of a message body and certain headers by the user creating the message. Whenever a message is “handled” by a software program, the headers are examined so the program can determine what to do with it. Additional headers are also added and changed as needed.

> 由于 RFC 822 报文格式非常简单，其处理过程也相对直接。完整电子邮件报文的创建始于用户编写报文正文和某些头部。每当报文被软件程序“经手”时，程序都会检查这些头部，以决定如何处理它。同时，程序还会根据需要添加和修改其他头部。

The following is the sequence of events that occur during the lifetime of a message’s headers.

> 以下是报文头部在其生命周期内所经历的事件顺序。

- **Composition** The human composer of the message writes the message body and tells the email client program the values to use for certain important header fields. These include the intended recipients, the message subject, other informational fields, and certain optional headers such as the Reply-To field.

> - **撰写（Composition）** 报文撰写者编写报文正文，并告知电子邮件客户端程序某些重要头部字段应使用的值。这些字段包括预期收件人、报文主题、其他信息字段，以及诸如 Reply-To 等某些可选头部。

- **Sender Client Processing** The email client processes the message, puts the information the human provided into the appropriate header form, and creates the initial email message. At this time, it inserts certain headers into the message, such as the origination date. The client also parses the intended recipient list to create the envelope for transmission of the message using SMTP.

> - **发送方客户端处理（Sender Client Processing）** 电子邮件客户端处理报文，将用户提供的信息填入适当的头部形式，并创建初始电子邮件报文。此时，它会向报文中插入某些头部，例如创建日期。客户端还会解析预期收件人列表，以创建供 SMTP 传输报文使用的信封。

- **SMTP Server Processing** SMTP servers do not pay attention to most of the fields in a message as they forward it. They will, however, add certain headers, especially trace headers such as Received and Return-Path, as they transport the message. These are generally prepended to the beginning of the message to ensure that existing headers are not rearranged or modified. Note, however, that when gatewaying occurs between email systems (as described in Chapter 75), certain headers must actually be changed to ensure that the message is compatible with non-TCP/IP email software.

> - **SMTP 服务器处理（SMTP Server Processing）** SMTP 服务器在转发报文时不会关注其中的大多数字段。不过，它们在传输报文时会添加某些头部，尤其是跟踪头部（如 Received 和 Return-Path）。这些头部通常会被添加到报文开头，以确保现有头部不被重新排列或修改。但请注意，当在不同电子邮件系统之间进行网关转换时（如第 75 章所述），某些头部实际上必须进行修改，以确保报文与非 TCP/IP 电子邮件软件兼容。

- **Recipient Client Processing** When the message arrives at its destination, the recipient’s SMTP server may add headers to indicate the date and time the message was received.

> - **接收方客户端处理（Recipient Client Processing）** 当报文到达目的地时，收件人的 SMTP 服务器可能会添加头部以指示收到报文的日期和时间。

- **Recipient Access** When the recipient of a message uses client software, optionally via an email access protocol such as POP3 or IMAP, the software analyzes each message in the mailbox. This enables the software to display the messages in a way that’s meaningful to the human user and may also permit the selection of particular messages to be retrieved. For example, most of us like to see a summary list of newly received mail, showing the originator, message subject, and the date and time the message was received, so we can decide what mail we want to read first, what mail to defer to a later time, and what to delete without reading (such as spam).

> - **收件人访问（Recipient Access）** 当报文收件人使用客户端软件（可选地通过 POP3 或 IMAP 等电子邮件访问协议）时，软件会分析邮箱中的每封报文。这使得软件能够以对人类用户有意义的方式显示报文，还可能允许选择性地获取特定报文。例如，我们大多数人都希望看到新收到邮件的摘要列表，其中显示发件人、邮件主题以及收到邮件的日期和时间，以便决定先读哪些邮件、哪些稍后再读，以及哪些不读直接删除（例如垃圾邮件）。

## MIME Overview / MIME 概述

The RFC 822 email message format is the standard for the exchange of email in TCP/IP internetworks. Its use of simple ASCII text makes it easy to create, process, and read email messages, which has contributed to the success of email as a worldwide communication method.

> RFC 822 电子邮件报文格式是 TCP/IP 互联网中交换电子邮件的标准。它使用简单的 ASCII 文本，使电子邮件报文易于创建、处理和阅读，这促成了电子邮件作为一种全球通信方式的成功。

Unfortunately, while ASCII text is great for writing simple memorandums and other short messages, it provides no flexibility to support other types of communication. To allow email to carry multimedia information, arbitrary files, and messages in languages using character sets other than ASCII, the MIME standard was created.

> 不幸的是，虽然 ASCII 文本非常适合编写简单的备忘录和其他短消息，但它没有任何灵活性来支持其他类型的通信。为了让电子邮件能够承载多媒体信息、任意文件以及使用非 ASCII 字符集语言编写的报文，MIME 标准应运而生。

> **[Note / 说明]** While MIME was developed specifically for email, its encoding and data representation methods have proven so useful that it has been adopted by other application protocols as well. One of the best known of these is the Hypertext Transfer Protocol (HTTP), which uses MIME headers for indicating the characteristics of data being transferred. Some elements of MIME were in fact developed not for email but for use by HTTP or other protocols, and I indicate this where appropriate. Be aware that HTTP only uses some elements of MIME; HTTP messages are not MIME-compliant.
>
> 虽然 MIME 是专门为电子邮件开发的，但事实证明其编码和数据表示方法非常有用，因此也被其他应用协议所采用。其中最著名的之一是超文本传输协议（HTTP），它使用 MIME 头部来指示所传输数据的特征。实际上，MIME 的某些元素并非为电子邮件而开发，而是供 HTTP 或其他协议使用的，我将在适当的地方加以说明。请注意，HTTP 仅使用了 MIME 的部分元素；HTTP 报文并不符合 MIME 规范。

Most protocols become successful specifically because they are based on open standards that are widely accepted. The RFC 822 email message format standard is an excellent example; it is used by millions of people every day to send and receive TCP/IP email.

> 大多数协议之所以成功，正是因为它们基于得到广泛接受的开放标准。RFC 822 电子邮件报文格式标准就是一个极好的例子；每天有数百万人使用它来发送和接收 TCP/IP 电子邮件。

However, success of standards comes at a price: reliance on those standards. Once a standard is in wide use, it is very difficult to modify it, even when times change and the standard is no longer sufficient for the requirements of modern computing. Again, unfortunately, the RFC 822 email message format is an excellent example.

> 然而，标准的成功是有代价的：对这些标准的依赖。一旦某个标准得到广泛使用，就很难对其加以修改，即使时代已经改变、该标准不再足以满足现代计算的需求也是如此。同样令人遗憾的是，RFC 822 电子邮件报文格式又是一个极好的例子。

### The Motivation for MIME / MIME 的提出动机

TCP/IP email was developed in the 1960s and 1970s. Compared to the way the world of computers and networking is today, almost everything back then was small. The networks were small; the number of users was small; the computing capabilities of networked hosts was small; the capacity of network connections was small; the number of network applications was small. (The only thing that wasn’t small back then was the size of the computers themselves!)

> TCP/IP 电子邮件是在 20 世纪 60 年代和 70 年代开发的。与当今的计算机和网络世界相比，那时候几乎一切都很小：网络规模小，用户数量少，联网主机的计算能力弱，网络连接容量小，网络应用数量少。（当时唯一不小的就是计算机本身的体积！）

As a result of this, the requirements for electronic mail messaging were also rather . . . small. Most computer input and output back then was text-based, and it was therefore natural that the creators of SMTP and the RFC 822 standard would have envisioned email as being strictly a text medium. Accordingly, they specified RFC 822 to carry text messages.

> 因此，当时对电子邮件通信的需求也相当……有限。那时大多数计算机的输入和输出都是基于文本的，所以 SMTP 和 RFC 822 标准的创建者自然会将电子邮件设想为一种纯粹的文本媒介。相应地，他们将 RFC 822 规范为用于承载文本消息。

The fledgling Internet was also developed within the United States, and at first, the entire internetwork was within American borders. Most people in the United States speak English, a language that as you may know uses a relatively small number of characters that is well-represented using the ASCII character set. Defining the email message format to support United States ASCII (US-ASCII) also made sense at the time.

> 萌芽期的互联网也是在美国境内发展起来的，起初整个互联网络都局限在美国境内。美国大多数人说英语，正如你所知，英语使用的字符数量相对较少，ASCII 字符集足以很好地表示它。因此，将电子邮件报文格式定义为支持美国 ASCII（US-ASCII）在当时也是顺理成章的。

However, as computers developed, they moved away from a strict text model toward graphical operating systems. And predictably, users became interested in sending more than just text. They wanted to be able to transmit diagrams, non-ASCII text documents (such as Microsoft Word files), binary program files, and eventually multimedia information: digital photographs, MP3 audio clips, slide presentations, movie files and much more. Also, as the Internet grew and became global, other countries came “online,” some of which used languages that simply could not be expressed with the US-ASCII character set.

> 然而，随着计算机的发展，它们从纯粹的文本模式转向了图形操作系统。可以预见，用户不再满足于只发送文本。他们希望能够传输图表、非 ASCII 文本文档（如 Microsoft Word 文件）、二进制程序文件，并最终传输多媒体信息：数码照片、MP3 音频剪辑、幻灯片演示文稿、电影文件等等。此外，随着互联网不断发展并走向全球化，其他国家也陆续“联网”，其中一些国家使用的语言根本无法用 US-ASCII 字符集来表达。

Unfortunately, by this point, the die was cast. RFC 822 was in wide use and changing it would have also meant changes to how protocols such as SMTP, POP and IMAP worked, protocols that ran on millions of machines. Yet by the late 1980s, it was quite clear that the limitations of plain ASCII email were a big problem that had to be resolved. A solution was needed, and it came in the form of the Multipurpose Internet Mail Extensions (MIME).

> 不幸的是，到了这个时候，木已成舟。RFC 822 已经被广泛使用，修改它也意味着要修改 SMTP、POP 和 IMAP 等协议的工作方式，而这些协议运行在数百万台机器上。然而到了 20 世纪 80 年代末，纯 ASCII 电子邮件的局限性显然已成为一个必须解决的大问题。人们需要一个解决方案，于是多用途互联网邮件扩展（MIME）应运而生。

> **[Note / 说明]** MIME is usually referred to in the singular, as I will do from here forward, even though it is an abbreviation of a plural term.
>
> 尽管 MIME 是一个复数术语的缩写，但人们通常将其当作单数来使用，我从现在起也会这样做。

### MIME Capabilities / MIME 的功能

The idea behind MIME is both clever and elegant: RFC 822 restricts email messages to ASCII text, but that doesn’t mean that we can’t define a more specific structure for how that ASCII text is created. Instead of just letting the user type an ASCII text message, we can use ASCII text characters to encode nontext data parcels (commonly called attachments). Using this technique, MIME allows regular RFC 822 email messages to carry the following:

> MIME 背后的思想既巧妙又优雅：RFC 822 将电子邮件报文限制为 ASCII 文本，但这并不意味着我们不能为这些 ASCII 文本的创建方式定义更具体的结构。我们可以不只是让用户输入 ASCII 文本消息，而是利用 ASCII 文本字符来编码非文本数据包（通常称为附件）。利用这种技术，MIME 允许普通的 RFC 822 电子邮件报文承载以下内容：

- **Nontext Information** Includes graphics files, multimedia clips, and all the other nontext data examples listed earlier.

> - **非文本信息（Nontext Information）** 包括图形文件、多媒体剪辑以及前面列出的所有其他非文本数据示例。

- **Arbitrary Binary Files** Includes executable programs and files stored in proprietary formats (for example, AutoCAD files, Adobe Acrobat PDF files, and so forth).

> - **任意二进制文件（Arbitrary Binary Files）** 包括可执行程序和以专有格式存储的文件（例如 AutoCAD 文件、Adobe Acrobat PDF 文件等）。

- **Text Messages That Use Character Sets Other Than ASCII** Includes the ability to use non-ASCII characters in the headers of RFC 822 email messages.

> - **使用非 ASCII 字符集的文本消息（Text Messages That Use Character Sets Other Than ASCII）** 包括能够在 RFC 822 电子邮件报文的头部中使用非 ASCII 字符。

MIME even goes one step beyond this, by actually defining a structure that allows multiple files to be encoded into a single email message, including files of different types. For example, someone working on a budget analysis could send one email message that includes a text message, a PowerPoint presentation, and a spreadsheet containing the budget figures. This capability has greatly expanded email’s usefulness in TCP/IP.

> MIME 甚至更进一步，实际上定义了一种结构，允许将多个文件（包括不同类型的文件）编码到同一封电子邮件报文中。例如，做预算分析的人可以发送一封电子邮件，其中同时包含一段文本消息、一份 PowerPoint 演示文稿和一个包含预算数据的电子表格。这项功能极大地扩展了电子邮件在 TCP/IP 中的实用性。

All of this is accomplished through special encoding rules that transform non-ASCII files and information into an ASCII form. Headers are added to the message to indicate how the information is encoded. The encoded message can then be sent through the system like any other message. SMTP and the other protocols that handle mail pay no attention to the message body, so they don’t even know MIME has been used.

> 所有这一切都是通过特殊的编码规则将非 ASCII 文件和信息转换为 ASCII 形式来实现的。报文中会添加头部来指示信息的编码方式。然后，编码后的报文就可以像其他任何报文一样通过系统发送出去。SMTP 和其他处理邮件的协议根本不关心报文正文，因此它们甚至不知道使用了 MIME。

The only change required to the email software is adding support for MIME to email client programs. Both the sender and receiver must support MIME to encode and decode the messages. Support for MIME was not widespread when MIME was first developed, but the value of the technique is so significant that it is present in nearly all email client software today. Furthermore, most clients today can also use the information in MIME headers to not only decode nontext information but pass it to the appropriate application for presentation to the user.

> 电子邮件软件唯一需要的改动就是在电子邮件客户端程序中添加对 MIME 的支持。发送方和接收方都必须支持 MIME 才能对报文进行编码和解码。MIME 刚开发出来时，对它的支持并不普及，但这项技术的价值极其重大，如今几乎所有电子邮件客户端软件都内置了 MIME 支持。此外，现在的大多数客户端不仅能够利用 MIME 头部中的信息来解码非文本信息，还能将其传递给相应的应用程序呈现给用户。

> **[Key Concept / 核心概念]** The use of the RFC 822 message format ensures that all devices are able to read one another’s email messages, but it has a critical limitation: It supports only plain ASCII text. This is insufficient for the needs of modern internetworks, yet reliance on the RFC 822 standard would have made replacing it difficult. MIME specifies several methods that allow email messages to contain multimedia content, binary files, and text files using non-ASCII character sets, all while still adhering to the RFC 822 message format. MIME also further expands email’s flexibility by allowing multiple files or pieces of content to be sent in a single message.
>
> RFC 822 报文格式的使用确保了所有设备都能读取彼此的电子邮件报文，但它有一个致命限制：只支持纯 ASCII 文本。这无法满足现代互联网的需求，但由于对 RFC 822 标准的依赖，将其替换十分困难。MIME 指定了多种方法，使电子邮件报文在仍然遵循 RFC 822 报文格式的前提下，能够包含多媒体内容、二进制文件以及使用非 ASCII 字符集的文本文件。MIME 还允许在单封报文中发送多个文件或多段内容，从而进一步扩展了电子邮件的灵活性。

### MIME Standards / MIME 标准

MIME was first described in a set of two standards, RFC 1341 and RFC 1342, published in June 1992. These were updated by RFCs 1521 and 1522 in September 1993. In March 1994, a supplemental standard was published, RFC 1590, which specified the procedure for defining new MIME media types.

> MIME 最早是在 1992 年 6 月发布的一组两个标准（RFC 1341 和 RFC 1342）中描述的。1993 年 9 月，RFC 1521 和 RFC 1522 对其进行了更新。1994 年 3 月，发布了一份补充标准 RFC 1590，规定了定义新 MIME 媒体类型的流程。

Work continued on MIME through the mid-1990s, and in November 1996, the standards were revised again. This time, the documents were completely restructured to improve the readability of the information and published as a set of five individual standards. These standards are shown in Table 76-2.

> 整个 20 世纪 90 年代中期，MIME 的相关工作仍在继续，并于 1996 年 11 月再次修订了这些标准。这一次，文档进行了彻底重构以提高可读性，并作为一组五个独立的标准发布。这些标准如表 76-2 所示。

Since the time that these five primary MIME standards were released, numerous additional RFCs have been published that have defined various extensions to MIME itself, including additional MIME header types and new media types. Notable examples are RFCs 2183 and 2557, which define the MIME Content-Disposition and Content-Location headers, respectively. Some other MIME capabilities are actually defined as part of other technologies that use MIME; for example, the first HTTP standard, RFC 1945 defines the Content-Length header. Other RFCs define new media types and subtypes (too many to list here).

> 自这五个主要的 MIME 标准发布以来，又发布了大量其他 RFC，定义了 MIME 本身的各种扩展，包括额外的 MIME 头部类型和新的媒体类型。著名的例子有 RFC 2183 和 RFC 2557，它们分别定义了 MIME 的 Content-Disposition 和 Content-Location 头部。另一些 MIME 功能实际上是作为使用 MIME 的其他技术的一部分来定义的；例如，第一个 HTTP 标准 RFC 1945 定义了 Content-Length 头部。还有许多其他 RFC 定义了新的媒体类型和子类型（数量太多，此处不再一一列举）。

![Table 76-2: MIME Standards / 表 76-2：MIME 标准](images/table_76_2.png)

## MIME Basic Structures and Headers / MIME 基本结构与头部

The creators of the MIME standard had a difficult challenge on their hands: how to bring flexibility in the types of data contained in email messages, when RFC 822 said that messages could contain only ASCII text. To accomplish this, MIME creators had to exploit the areas of flexibility that had already been put into the existing RFC 822.

> MIME 标准的创建者面临着一个棘手的挑战：既然 RFC 822 规定报文只能包含 ASCII 文本，又该如何为电子邮件报文所包含的数据类型引入灵活性呢？为了实现这一点，MIME 的创建者必须充分利用现有 RFC 822 中已经具备的灵活空间。

Two such opportunities were available: The first was the fact that RFC 822 message bodies are allowed to contain any type of ASCII text, as long as lines don’t exceed 998 text characters and each line ends with a CRLF control code combination. Even though the creators of RFC 822 naturally assumed this ASCII text would be human-readable, there was nothing stopping it from being machine-readable code. The second opportunity was the facility built into RFC 822 (and the protocols that use it, such as SMTP) that allowed custom user-defined header fields to be added to any email message.

> 当时有两个这样的机会：第一，RFC 822 允许报文正文包含任何类型的 ASCII 文本，只要每行不超过 998 个文本字符且以 CRLF 控制码组合结尾即可。尽管 RFC 822 的创建者理所当然地认为这些 ASCII 文本是供人类阅读的，但并没有任何规定阻止它成为供机器读取的代码。第二，RFC 822（以及使用它的协议，如 SMTP）内置了一项机制，允许向任何电子邮件报文中添加自定义的用户头部字段。

The nonspecific nature of RFC 822 message bodies forms the basis for how MIME itself works. An email client that supports the MIME standard uses special encoding algorithms that transform non-ASCII information into ASCII form. It then places this set of encoded ASCII characters into the body of the message, as ifit had been typed by a user, using one of two special structures.

> RFC 822 报文正文的非特定性构成了 MIME 本身工作原理的基础。支持 MIME 标准的电子邮件客户端使用特殊的编码算法，将非 ASCII 信息转换为 ASCII 形式。然后，它使用两种特殊结构之一，将这组编码后的 ASCII 字符放入报文正文中，就像由用户键入的一样。

The ability to add new headers to RFC 822 is used to communicate information about the use of MIME from the sender to the recipient. The devices transporting a MIME message don’t care that MIME was used, because they don’t pay attention to the contents of the message body. However, when the message reaches its destination, the recipient’s email client program must have some way of knowing that MIME was used and must also be told how the information in the message was encoded. Otherwise, it might just present the encoded non-ASCII data to the user as ASCII text (which would look like random gibberish).

> 向 RFC 822 添加新头部的能力被用来将有关 MIME 使用情况的信息从发送方传递给接收方。传输 MIME 报文的设备并不关心是否使用了 MIME，因为它们不关注报文正文的内容。然而，当报文到达目的地时，接收方的电子邮件客户端程序必须有办法知道报文使用了 MIME，并且还必须被告知报文中的信息是如何编码的。否则，它可能只会把编码后的非 ASCII 数据当作 ASCII 文本直接呈现给用户（看起来就会像一堆随机乱码）。

### Basic Structures / 基本结构

The exact method by which data is encoded in the message body and MIME headers are included depends on the overall structure of the MIME message. Two basic structure types are described, based on the kind of media the message carries:

> 数据在报文正文中的具体编码方式以及所包含的 MIME 头部取决于 MIME 报文的整体结构。根据报文所承载的媒体类型，标准描述了两种基本结构类型：

- **Simple Structure (Discrete Media)** MIME messages carrying a single discrete media type, such as a text message or a graphical image, use a simple structure. Only one encoding of information is present in the body of the message.

> - **简单结构（离散媒体）（Simple Structure / Discrete Media）** 承载单一离散媒体类型（如文本消息或图形图像）的 MIME 报文使用简单结构。报文正文中只存在一种信息编码。

- **Complex Structure (Composite Media)** Some MIME messages carry a composite media type, which allows multiple different media to be contained in a single message, such as a text message and a graphical image, or which allows the email to encapsulate another email message in its entirety. Many of these messages use a more complex structure, where the body of the message contains several MIME body parts.

> - **复杂结构（复合媒体）（Complex Structure / Composite Media）** 某些 MIME 报文承载复合媒体类型，它允许在单封报文中包含多种不同的媒体（例如一段文本消息和一张图形图像），或者允许电子邮件完整地封装另一封电子邮件。许多这类报文使用更复杂的结构，其报文正文中包含多个 MIME 正文部分（body parts）。

### MIME Entities / MIME 实体

Collectively, both whole MIME messages and individual body parts are called MIME entities. Each set of MIME headers provides information about either type of MIME entity: a MIME message as a whole or a body part in a composite message. When a MIME message is received, the recipient first examines the headers in the message as a whole (the RFC 822 headers) to determine the overall message type. This then indicates whether the message uses a simple or complex structure. If the latter is used, the body of the message is parsed and each individual body part is individually interpreted, including its individualized headers. The section “MIME Composite Media Types,” later in this chapter, provides more details on how these body parts are formatted.

> 整个 MIME 报文和各个独立的正文部分统称为 MIME 实体（MIME entities）。每一组 MIME 头部都提供关于这两类 MIME 实体之一的信息：要么是整个 MIME 报文，要么是复合报文中的某个正文部分。当收到一封 MIME 报文时，接收方首先检查整封报文的头部（RFC 822 头部）以确定整体报文类型，这会指明该报文使用的是简单结构还是复杂结构。如果使用的是后者，则会解析报文正文，并分别解释每个独立的正文部分及其各自对应的头部。本章后面的“MIME 复合媒体类型”一节将更详细地介绍这些正文部分的格式。

### Primary MIME Headers / 主要 MIME 头部

The first of the five main MIME standards, RFC 2045, describes a set of five primary MIME headers that communicate basic information about the content ofeach MIME entity (message or body part).

> 五个主要 MIME 标准中的第一个标准 RFC 2045 描述了一组五个主要的 MIME 头部，用于传递有关每个 MIME 实体（报文或正文部分）内容的基本信息。

- **MIME-Version** Each MIME message is required to have a MIME-Version header, which serves two purposes. First, it identifies the email message as being MIME-encoded. Second, even though only one version of MIME has been defined so far, having a version number header provides future proofing in case a new version is created later that may have some incompatibilities with the present one. Currently, all MIME messages use version 1.0. This is the only MIME header that applies to an entire message; it is not used to label individual MIME body parts. This is easy to remember, as it is the only header whose name does not begin with Content-.

> - **MIME-Version** 每封 MIME 报文都必须包含一个 `MIME-Version` 头部，它有两个用途。首先，它表明该电子邮件报文经过了 MIME 编码。其次，尽管到目前为止只定义了一个版本的 MIME，但保留版本号头部可以为未来做准备，以防日后创建与当前版本存在某些不兼容之处的新版本。目前，所有 MIME 报文都使用 1.0 版本。这是唯一一个适用于整封报文的 MIME 头部；它不用于标记单个 MIME 正文部分。这一点很容易记住，因为它是唯一一个名称不以 `Content-` 开头的头部。

- **Content-Type** Describes the nature of the data that is encoded in the MIME entity. This header specifies a content type and a content subtype, which are separated by a slash character. It may optionally also contain certain parameters that convey additional information about the type and subtype. In a message body, this header tells the recipient of the email message what sort of media it contains and whether the body uses a simple or complex structure. In a body part, it describes the media type the body part contains. For example, a message containing an HTML document might have a Content-Type header of text/html, where a message containing a JPEG graphical file might be specified as image/jpeg. For a composite MIME type, the Content-Type header of the whole message will contain something like multipart/mixed or multipart/alternative, and each body part will contain individual Content-Type headers such as text/html or image/jpeg. These are all discussed in detail in the next two sections. This header is optional. When not present, the default of a regular US-ASCII text message is assumed (the media type of regular RFC 822 messages).

> - **Content-Type** 描述 MIME 实体中所编码数据的性质。该头部指定一个内容类型（content type）和一个内容子类型（content subtype），两者之间用斜杠字符分隔。它还可以选择性地包含某些参数，以传递关于该类型和子类型的附加信息。在报文主体中，该头部告诉电子邮件收件人报文包含何种媒体，以及正文使用的是简单结构还是复杂结构。在正文部分中，它描述该正文部分所包含的媒体类型。例如，包含 HTML 文档的报文，其 `Content-Type` 头部可能是 `text/html`；而包含 JPEG 图形文件的报文可能会被指定为 `image/jpeg`。对于复合 MIME 类型，整封报文的 `Content-Type` 头部将包含类似 `multipart/mixed` 或 `multipart/alternative` 的值，并且每个正文部分都会包含各自的 `Content-Type` 头部，如 `text/html` 或 `image/jpeg`。这些内容都将在接下来的两节中详细讨论。该头部是可选的。如果不存在，则默认假定为普通的 US-ASCII 文本报文（即常规 RFC 822 报文的媒体类型）。

- **Content-Transfer-Encoding** For a message using simple structure, specifies the method used to encode the data in the message body; for a composite message, identifies the encoding method for each MIME body part. For data that is already in ASCII form, no special encoding is needed, but other types of data must be converted to ASCII for transmission. This header tells the recipient how to decode the data back into its normal representation. (MIME encoding methods are described later in this chapter.) This header is optional; the default value, if it is not present, is 7-bit encoding, which again is the encoding of regular ASCII.

> - **Content-Transfer-Encoding** 对于使用简单结构的报文，该头部指定用于编码报文正文数据的方法；对于复合报文，它标识每个 MIME 正文部分的编码方法。对于本身已经是 ASCII 形式的数据，不需要特殊编码，但其他类型的数据必须转换为 ASCII 才能传输。该头部告诉收件人如何将数据解码回其正常表示形式。（MIME 编码方法将在本章后面介绍。）该头部是可选的；如果不存在，默认值为 7 位编码（7-bit encoding），同样也就是常规 ASCII 的编码方式。

- **Content-ID** Allows the MIME content to be assigned a specific identification code. This header is analogous to the RFC 822 Message-ID header field but is specific to the MIME content itself. It is optional and is most often used for body parts in multipart MIME messages.

> - **Content-ID** 允许为 MIME 内容分配特定的标识代码。该头部类似于 RFC 822 的 `Message-ID` 头部字段，但专门针对 MIME 内容本身。它是可选的，最常用于多部分 MIME 报文中的正文部分。

- **Content-Description** This optional header allows an arbitrary additional text description to be associated with the MIME entity. In a multipart message, each body part might be given a description header to make clear to the recipient what the parts represent.

> - **Content-Description** 这个可选头部允许将任意额外的文本描述与 MIME 实体关联起来。在多部分报文中，每个正文部分都可以提供一个描述头部，以便收件人清楚了解各部分代表什么。

> **[Key Concept / 核心概念]** MIME provides flexibility in the information that can be carried in email messages, by encoding non-ASCII data in ASCII form, and by adding special headers that describe this data and how it is to be interpreted. The most important MIME headers are Content-Type, which describes what sort of data is in the message, and Content-Transfer-Encoding, which specifies how the data is encoded. MIME supports two basic overall formats: simple structure, in which a single type of discrete media is encoded in a message, and complex structure, which encodes a composite media type that can carry multiple kinds of information.
>
> MIME 通过将非 ASCII 数据编码为 ASCII 形式，并添加描述这些数据及其解析方式的特殊头部，为电子邮件报文所能承载的信息提供了灵活性。最重要的 MIME 头部是 `Content-Type`（描述报文中包含什么类型的数据）和 `Content-Transfer-Encoding`（指定数据的编码方式）。MIME 支持两种基本的总体格式：简单结构（在报文中编码单一类型的离散媒体）和复杂结构（编码可承载多种信息的复合媒体类型）。

### Additional MIME Headers / 其他 MIME 头部

In addition to the five basic headers, the MIME standard allows additional headers to be defined. The only restriction is that they all must start with the word Content-, which clearly labels them as describing content of a MIME entity (message or body part). Both the sender and recipient must support a custom header for it to be useful.

> 除了这五个基本头部之外，MIME 标准还允许定义其他头部。唯一的限制是它们都必须以 `Content-` 开头，从而清楚地将其标记为描述 MIME 实体（报文或正文部分）的内容。自定义头部必须同时得到发送方和接收方的支持才能发挥作用。

Several new MIME headers have in fact been created and documented in various Internet RFCs. Some are actually designed not specifically for use by email messages, but for use by other protocols that make use of MIME technology, such as HTTP. Three are notable:

> 实际上，人们已经创建并在各种互联网 RFC 中记录了多个新的 MIME 首部。其中一些首部并非专门为电子邮件消息设计，而是为使用 MIME 技术的其他协议（例如 HTTP）而设计的。以下三个尤为值得注意：

**Content-Disposition** In multipart MIME messages, this header may be given to MIME body parts to control how information is presented to the user. The two most common values are inline, which says the content is intended to be displayed automatically along with other body parts, and attachment, which indicates that the content is separate from the main document. This header is defined in RFC 2183.

> **Content-Disposition** 在多部分 MIME 邮件中，可以为 MIME 正文部分添加此首部，以控制如何向用户呈现信息。两个最常见的值是 `inline`（表示内容应与其他正文部分一起自动显示）和 `attachment`（表示内容与主文档分离）。该首部在 RFC 2183 中定义。

**Content-Location** Allows the location of a MIME body part to be identified using a Uniform Resource Locator (URL). This is sometimes used when encoding HTML and other multimedia-enabled document formats into email using MIME multipart messages. It is defined in RFC 2557.

> **Content-Location** 允许使用统一资源定位符（URL）来标识 MIME 正文部分的位置。在使用 MIME 多部分邮件将 HTML 及其他支持多媒体的文档格式编码进电子邮件时，有时会用到此首部。它在 RFC 2557 中定义。

**Content-Length** Specifies the length of a MIME entity in bytes. This header is notcommonly used in email applications of MIME but is an important header in HTTP. It is described in the HTTP standards, first appearing in RFC 1945.

> **Content-Length** 以字节为单位指定 MIME 实体的长度。该首部在 MIME 的电子邮件应用中并不常用，但在 HTTP 中是一个重要首部。它在 HTTP 标准中有详细说明，最早出现在 RFC 1945 中。

## MIME Content-Type Header and Discrete Media / MIME Content-Type 首部与离散媒体

MIME uses special techniques to encode various kinds of information into ASCII text form, such as graphical images, sound files, video clips, application programs, compressed data files, and many others. We commonly refer to these as different types of media, and MIME uses the same term to describe them.

> MIME 使用特殊技术将各种信息编码为 ASCII 文本形式，例如图形图像、声音文件、视频剪辑、应用程序、压缩数据文件等等。我们通常将这些信息称为不同类型的媒体（media），MIME 也使用相同的术语来描述它们。

Since MIME supports so many kinds of media, it is necessary that each message contain information that describes what it contains to permit accurate decoding of message contents. This is the function of the important MIME Content-Type header.

> 由于 MIME 支持如此多种类的媒体，因此每条邮件都必须包含描述其内容的信息，以便接收方能够准确地解码邮件内容。这就是重要的 MIME `Content-Type` 首部的功能。

### Content-Type Header Syntax / Content-Type 首部语法

The syntax of the Content-Type header is as follows:

> `Content-Type` 首部的语法如下：

```
Content-Type: <type>/<subtype> [; parameter1 ; parameter2 .. ; parameterN ]
```

The purpose of these different elements is to describe the media in the MIME entity in a way that proceeds from the general to the specific. The first element, `<type>`, is called the top-level media type and describes the overall form of the data. For example, it indicates whether the MIME entity contains text, an image, audio, and so forth. The second element, `<subtype>`, provides specific information about the form or format of the data. For example, a JPEG image and a GIF image are both images, but they are in a different format. Both `<type>` and `<subtype>` are mandatory in the Content-Type header.

> 这些不同元素的目的是以从一般到具体的方式描述 MIME 实体中的媒体。第一个元素 `<type>` 称为顶级媒体类型（top-level media type），用于描述数据的总体形式。例如，它指示 MIME 实体包含的是文本、图像、音频等。第二个元素 `<subtype>` 提供有关数据形式或格式的具体信息。例如，JPEG 图像和 GIF 图像都是图像，但它们的格式不同。在 `Content-Type` 首部中，`<type>` 和 `<subtype>` 都是必需的。

Following these elements may appear one or more parameters, which are usually optional but may be required for some media types. These provide still more details about the nature of the data, when it is required. Each parameter is preceded by a semicolon and is expressed as an attribute/value pair, separated by an equal (=) sign, like this: `; attribute=value`.

> 在这些元素之后可能会出现一个或多个参数（parameter），它们通常是可选的，但对于某些媒体类型可能是必需的。在需要时，这些参数会提供有关数据性质的更多详细信息。每个参数前面都有一个分号，并表示为由等号（`=`）分隔的属性/值对，如下所示：`; attribute=value`。

One example of how parameters may be used is in specifying the character set in a text message. The representation of regular RFC 822 ASCII text is as follows:

> 参数用法的一个例子是在文本邮件中指定字符集。常规 RFC 822 ASCII 文本的表示形式如下：

```
Content-type: text/plain; charset="us-ascii"
```

The top-level media type is text, and the subtype is plain, so this indicates a plain-text message. The parameter charset specifies that the message uses the US-ASCII character set. Another common use for parameters is to specify the name of an attached file, like this:

> 顶级媒体类型是 `text`，子类型是 `plain`，因此这表示一条纯文本邮件。参数 `charset` 指定该邮件使用 US-ASCII 字符集。参数的另一个常见用途是指定附加文件的文件名，如下所示：

```
Content-type: image/jpeg; name="ryanpicture.jpg"
```

### Discrete Media Types and Subtypes / 离散媒体类型与子类型

As I mentioned earlier, MIME supports two basic structures: simple and complex. Asimple message carries only one media type, such as a piece of text, a picture, or an executable file. These are called discrete media types in MIME. A complex message carries a composite media type, which may incorporate multiple body parts. Each body part in turn carries data corresponding to one of the discrete media types. The top-level media type indicates whether the whole message carries a discrete media type or a composite type.

> 如前所述，MIME 支持两种基本结构：简单结构和复杂结构。简单邮件仅携带一种媒体类型，例如一段文本、一张图片或一个可执行文件。这些在 MIME 中称为离散媒体类型（discrete media type）。复杂邮件携带复合媒体类型（composite media type），它可以包含多个正文部分（body part）。每个正文部分又各自携带对应于某一种离散媒体类型的数据。顶级媒体类型指示整封邮件携带的是离散媒体类型还是复合媒体类型。

> **[Key Concept / 核心概念]** The MIME Content-Type header specifies what sort of data is encoded in a MIME message. The header indicates the general form of the message’s content through a top-level media type, and the more specific nature of the data through the specification of a subtype. It may also contain optional parameters that provide still more information about the content.
>
> MIME 的 `Content-Type` 首部指定了 MIME 邮件中编码的数据类型。该首部通过顶级媒体类型指明邮件内容的总体形式，并通过指定子类型来说明数据的具体性质。它还可能包含可选参数，以提供有关内容的更多信息。

The RFC 2046 standard (part two of the set of five standards that describes MIME) defines five discrete top-level media types: text, image, audio, video, and application. They each represent one of the major classes of data commonly transmitted over TCP/IP. Each of these has one or more subtypes, and some alsohave parameters that are used to provide more information about them.

> RFC 2046 标准（描述 MIME 的五项标准中的第二部分）定义了五种离散顶级媒体类型：`text`、`image`、`audio`、`video` 和 `application`。它们各自代表通过 TCP/IP 常见传输的主要数据类别之一。每种类型都有一个或多个子类型，其中一些还具有用于提供更多信息的参数。

The creators of MIME recognized that the standard could not describe every media type and that new ones would be created in the future. RFC 2048 (part four of the MIME set) describes the process by which new media types, subtypes, and parameters can be described and registered with the Internet Assigned Numbers Authority (IANA).

> MIME 的创建者认识到，标准无法描述每一种媒体类型，而且未来还会出现新的媒体类型。RFC 2048（MIME 标准集中的第四部分）描述了如何向互联网号码分配机构（IANA）描述和注册新的媒体类型、子类型及参数的流程。

Thus far, only one new top-level media type has been created; this is the model top-level type, defined for CAD modeling files and similar uses, as described in RFC 2077. However, many dozens of new subtypes have been created over the years, some specified in RFCs and others just registered directly with IANA. This includes many vendor-specific subtypes, which are usually identified by either the prefix x- or vnd. in the subtype name.

> 到目前为止，只新增了一种顶级媒体类型：如 RFC 2077 所述，为 CAD 建模文件及类似用途定义的 `model` 顶级类型。不过，多年来已经创建了数十个新的子类型，其中一些在 RFC 中指定，另一些则直接向 IANA 注册。这包括许多特定于厂商的子类型，它们通常在子类型名称中以前缀 `x-` 或 `vnd.` 来标识。

Literally hundreds of type/subtype combinations now exist, and I will not list them all. You can find a complete list of MIME media organized by top-level media type on IANA’s website: http://www.iana.org/assignments/media-types/index.html. Here, I will briefly describe the six MIME discrete top-level media types. For each, I’ve provided a table showing some of the more commonly encountered MIME subtypes to give you an idea of what is out there.

> 现在确实已经存在数百种类型/子类型组合，我不会在此全部列出。你可以在 IANA 网站（http://www.iana.org/assignments/media-types/index.html）上找到按顶级媒体类型组织的完整 MIME 媒体列表。在这里，我将简要描述这六种 MIME 离散顶级媒体类型。针对每一种类型，我都提供了一个表格，列举了一些较为常见的 MIME 子类型，以便你了解有哪些选项。

#### Text Media Type (text) / 文本媒体类型（text）

The text media type is used for sending data that is primarily in textual form. Table 76-3 describes shows the subtypes.

> `text` 媒体类型用于发送主要为文本形式的数据。表 76-3 列出了相关子类型。

![Table 76-3: MIME text Media Type Subtypes / 表 76-3：MIME text 媒体类型子类型](images/table_76_3.png)

#### Image Media Type (image) / 图像媒体类型（image）

The image media type indicates graphical image files, such as pictures. The subtype normally indicates the specific format to allow the recipient to decode and present the file properly. Some of the more common subtypes are shown in Table 76-4.

> `image` 媒体类型表示图形图像文件，例如图片。子类型通常指明具体格式，以便接收方能够正确解码并显示该文件。表 76-4 显示了一些较常见的子类型。

![Table 76-4: MIME image Media Type Subtypes / 表 76-4：MIME image 媒体类型子类型](images/table_76_4.png)

#### Audio Media Type (audio) / 音频媒体类型（audio）

The audio media type is used for sending audio information. The subtype normally indicates the specific format. Table 76-5 shows a couple of common values.

> `audio` 媒体类型用于发送音频信息。子类型通常指明具体格式。表 76-5 列出了几个常见值。

![Table 76-5: MIME audio Media Type Subtypes / 表 76-5：MIME audio 媒体类型子类型](images/table_76_5.png)

#### Video Media Type (video) / 视频媒体类型（video）

The video media type is used for sending video information. Again, the subtype normally indicates the specific format, as shown in Table 76-6.

> `video` 媒体类型用于发送视频信息。同样，子类型通常指明具体格式，如表 76-6 所示。

![Table 76-6: MIME video Media Type Subtypes / 表 76-6：MIME video 媒体类型子类型](images/table_76_6.png)

#### Model Media Type (model) / 模型媒体类型（model）

The model media type describes a model representation, such as a two-dimensional or three-dimension physical model. Its subtypes are described in Table 76-7.

> `model` 媒体类型描述模型表示，例如二维或三维物理模型。其子类型见表 76-7。

![Table 76-7: MIME model Media Type Subtypes / 表 76-7：MIME model 媒体类型子类型](images/table_76_7.png)

#### Application Media Type (application) / 应用程序媒体类型（application）

The application media type is a catchall for any kind of data that doesn’t fit into one of the preceding categories or that is inherently application-specific. The subtype describes the data by indicating the kind of application that uses it. This can be used to guide the recipient’s email program in choosing an appropriate application program to display it, just as a file extension in Windows tells the operating system how to open different kinds of files.

> `application` 媒体类型是一个包罗万象的类别，用于存放任何不适合归入前述类别或本质上特定于应用程序的数据。子类型通过指明使用该数据的应用程序类型来描述数据。这可用于引导接收方的电子邮件程序选择合适的应用程序来显示它，就像 Windows 中的文件扩展名会告诉操作系统如何打开不同类型的文件一样。

For example, if you have Microsoft Excel installed on your PC, clicking a filename ending with .XLS will launch Excel automatically. Similarly, an Excel spreadsheet will normally be sent using MIME with a media type of application/vnd.ms-excel. This tells the recipient’s email program to launch Excel to read this file.

> 例如，如果你的 PC 上安装了 Microsoft Excel，点击以 `.XLS` 结尾的文件名就会自动启动 Excel。同样，Excel 电子表格通常以 `application/vnd.ms-excel` 这一 MIME 媒体类型发送。这会告诉接收方的电子邮件程序启动 Excel 来读取该文件。

Since so many applications are out there, more than 100 different subtypes exist within this top-level type. Table 76-8 contains a few representative samples.

> 由于存在如此众多的应用程序，该顶级类型下有 100 多种不同的子类型。表 76-8 列出了几个具有代表性的示例。

![Table 76-8: MIME application Media Type Subtypes / 表 76-8：MIME application 媒体类型子类型](images/table_76_8.png)

Of these application subtypes, a special one is worth further mention: the application/octet-stream subtype. This is the catchall within the catchall of the application type, which just means the file is a sequence of arbitrary binary data. Itis usually used when the sender is unsure of what form the data takes or cannot identify it as belonging to a particular application. When this type is used, the recipient will usually be prompted to save the data to a file. He must then figure outwhat application to use to read it.

> 在这些 `application` 子类型中，有一个特殊的子类型值得进一步提及：`application/octet-stream`。它是 `application` 这一包罗万象的类型中的“兜底”类型，仅表示该文件是一串任意的二进制数据。当发送方不确定数据的形式，或者无法将其识别为属于某个特定应用程序时，通常会使用此类型。使用该类型时，系统通常会提示接收方将数据保存为文件，然后由接收方自行确定使用哪个应用程序来读取它。

The application/octet-stream MIME type/subtype may even be used for images, audio, or video in unknown formats. If you try to send a multimedia document that your sending program does not understand, it will generally encode it as application/octet-stream for transmission. This is your email program’s way of saying to the recipient, “I am sending you this file as-is; you figure out what to do with it.”

> `application/octet-stream` MIME 类型/子类型甚至可能用于未知格式的图像、音频或视频。如果你尝试发送一个发送程序无法识别的多媒体文档，它通常会在传输时将其编码为 `application/octet-stream`。这是你的电子邮件程序向接收方表达的方式：“我按原样把这个文件发给你；你自己想办法处理它。”

This application/octet-stream type is also often used for transmitting executable files (programs) especially on Windows systems. Unfortunately, while convenient, this can be a serious security hazard. In recent years, the Internet has been subject to a steady stream of viruses and worms that spread by sending themselves to other users through executable file attachments in email. This makes opening and running any unknown application/octet-stream attachment potentially dangerous.

> `application/octet-stream` 类型也经常用于传输可执行文件（程序），尤其是在 Windows 系统上。遗憾的是，这种做法虽然方便，却可能带来严重的安全隐患。近年来，互联网上不断出现各种病毒和蠕虫，它们通过在电子邮件中夹带可执行文件附件，将自己发送给其他用户来进行传播。这使得打开和运行任何未知的 `application/octet-stream` 附件都具有潜在危险。

## MIME Composite Media Types: Multipart and Encapsulated Message Structures / MIME 复合媒体类型：多部分与封装邮件结构

MIME discrete media types allow MIME to represent hundreds of different kinds of data in email messages. This alone would make MIME an incredibly useful technology, but the MIME standard goes one step further by defining composite media types. These allow MIME to perform even more spectacular feats, such as sending many types of data at once or encapsulating other messages or information into email.

> MIME 离散媒体类型使 MIME 能够在电子邮件中表示数百种不同类型的数据。仅此一点就足以使 MIME 成为一项极其有用的技术，但 MIME 标准更进一步，定义了复合媒体类型（composite media type）。这些类型使 MIME 能够实现更强大的功能，例如一次性发送多种类型的数据，或者将其他邮件或信息封装到电子邮件中。

The use of a MIME composite media type is indicated via the Content-Type header of an RFC 822 message. Instead of one of the six discrete media types (text, image, audio, video, model, or application), one of these two composite media types is used: multipart, which allows one or more sets of data to be sent in a single MIME message, and message, which allows a message to encapsulate another message.

> MIME 复合媒体类型的使用是通过 RFC 822 邮件的 `Content-Type` 首部来指示的。此时不再使用六种离散媒体类型（`text`、`image`、`audio`、`video`、`model` 或 `application`）之一，而是使用以下两种复合媒体类型之一：`multipart`（允许在单个 MIME 邮件中发送一组或多组数据）和 `message`（允许一封邮件封装另一封邮件）。

> **[Key Concept / 核心概念]** Two MIME composite media types exist: message, which allows one message to encapsulate another, and multipart, which allows multiple individual media types to be encoded into a single email message.
>
> MIME 中存在两种复合媒体类型：`message` 允许一封邮件封装另一封邮件，而 `multipart` 允许将多种单独的媒体类型编码到同一封电子邮件中。

### MIME Multipart Message Type / MIME 多部分邮件类型

The multipart media type is the more common of the two types, and for good reason: It is an incredibly powerful mechanism. It allows one message to contain many different kinds of information that can be used in different ways. Each piece of data is encoded separately as a MIME body part, and the parts are combined into a single email message. How these parts are used depends on the semantics of the message, indicated by the MIME subtype. RFC 2046 describes several of these, and a few new ones have also been defined by the IANA registration scheme described earlier.

> 在这两种类型中，`multipart` 媒体类型更为常见，这是有充分理由的：它是一种极其强大的机制。它允许一封邮件包含多种可以不同方式使用的信息。每一部分数据都单独编码为一个 MIME 正文部分（body part），然后这些部分组合成一封电子邮件。如何使用这些部分取决于邮件的语义，该语义由 MIME 子类型指明。RFC 2046 描述了其中几种子类型，前面提到的 IANA 注册机制也定义了一些新的子类型。

#### MIME Multipart Message Subtypes / MIME 多部分邮件子类型

Table 78-9 shows the most common multipart media subtypes and how they are used. The first four are defined in RFC 2046.

> 表 76-9（原文误作 Table 78-9）列出了最常见的 `multipart` 媒体子类型及其用途。前四种在 RFC 2046 中定义。

![Table 76-9: Common MIME multipart Media Type Subtypes / 表 76-9：常见的 MIME multipart 媒体类型子类型](images/table_76_9.png)

![Table 76-9: Common MIME multipart Media Type Subtypes (continued) / 表 76-9：常见的 MIME multipart 媒体类型子类型（续）](images/table_76_9_cont.png)

#### Multipart Message Encoding / 多部分邮件编码

You can see just from the different subtypes shown in Table 78-9 how much flexibility the multipart type provides to MIME, and there are other subtypes. In all cases, the same syntax is used to encode the constituent body parts into a single message. The basic process is as follows:

> 仅从表 76-9（原文误作 Table 78-9）所示的不同子类型就可以看出，`multipart` 类型为 MIME 提供了多大的灵活性，而且此外还有其他子类型。在所有情况下，都使用相同的语法将各个组成正文部分编码为单封邮件。基本过程如下：

1. Each individual piece of data is processed as if it were to be transmitted as the body of a discrete media type MIME message. This includes the specification of appropriate headers, such as Content-Type, Content-ID, and Content-Transfer-Encoding, as needed.

> 1. 每一份单独的数据都像要作为离散媒体类型 MIME 邮件的正文进行传输一样进行处理。这包括根据需要指定相应的首部，例如 `Content-Type`、`Content-ID` 和 `Content-Transfer-Encoding`。

2. A special boundary delimiter is chosen to separate the body parts. It must be selected so that it will not appear in any of the body parts; a random string is sometimes used. It is prepended with two dashes (--) when placed in the message to reduce the chance of it being mistaken for data.

> 2. 选择一个特殊的边界分隔符（boundary delimiter）来分隔各个正文部分。必须确保所选的分隔符不会出现在任何正文部分中；有时会使用随机字符串。将其放入邮件时，会在前面加上两个连字符（`--`），以降低被误认为数据的可能性。

3. The multipart message is assembled. It consists of a preamble text area, then a boundary line, followed by the first body part. Each subsequent body part is separated from the previous one with another boundary line. After the last body part, another boundary line appears, followed by an epilogue text area.

> 3. 组装多部分邮件。它由前导文本区（preamble）、一条边界线和第一个正文部分组成。随后的每个正文部分都通过另一条边界线与前一个正文部分分隔开。在最后一个正文部分之后，会出现另一条边界线，后跟结尾文本区（epilogue）。

4. The special parameter boundary is included in the Content-Type header of the message as a whole, to tell the recipient what pattern separates the body parts.

> 4. 在整封邮件的 `Content-Type` 首部中包含特殊参数 `boundary`，以告知接收方用什么模式来分隔各个正文部分。

> **[Key Concept / 核心概念]** MIME multipart messages are formed by first processing each individual data component to create a MIME body part. Each can have a distinct encoding method and set of headers, as if it were a separate MIME message. These body parts are then combined into a single multipart message and separated with a boundary delimiter. The identity of the delimiter is inserted into the boundary parameter of the Content-Type header, so the recipient can easily separate the individual body parts upon receipt of the message.
>
> MIME 多部分邮件的构建方式是：首先处理每个单独的数据组件，以创建一个 MIME 正文部分。每个正文部分都可以拥有不同的编码方法和首部集合，就像一封独立的 MIME 邮件一样。然后，将这些正文部分组合成一封多部分邮件，并用边界分隔符将其隔开。分隔符的标识会被插入 `Content-Type` 首部的 `boundary` 参数中，以便接收方在收到邮件时可以轻松分离各个正文部分。

These rules may seem rather complicated, but once you’ve seen a couple of multipart messages, the structure will make sense. To help clarify multipart message encoding, Figure 76-1 shows graphically the overall structure of a multipart MIME message.

> 这些规则看起来可能相当复杂，但只要你看过几封多部分邮件，就会明白其结构。为了帮助阐明多部分邮件的编码方式，图 76-1 以图形方式展示了多部分 MIME 邮件的整体结构。

Listing 76-1 contains a specific example of a multipart message (with portions abbreviated to keep the length down), so you can see what one looks like in text form. (If you want to see more, you probably have several in your own email inbox right now!)

> 清单 76-1 给出了一个多部分邮件的具体示例（部分内容有所节选以控制长度），以便你了解它在文本形式下是什么样子。（如果你想查看更多示例，你自己的电子邮件收件箱里现在可能就有好几封！）

```
From: Joe Sender <joe@someplace.org>
To: Jane Receiver <jane@somewhereelse.com>
Date: Sun, 1 Jun 2003 13:28:19 —0800
Subject: Photo and discussion
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="exampledelimtext123"
This is a multipart message in MIME format
—exampledelimtext123
Content-Type: text/plain
Jane, here is the photo you wanted from me for the new client.
Here are some notes on how it was processed.
(Blah blah blah...)
Talk to you soon,
Joe.
—exampledelimtext123
Content-Type: image/jpeg; name="clientphoto.jpg"
Content-Transfer-Encoding: base64
SDc9Pjv/2wBDAQoLCw4NDhwQEBw7KCIoOzs7Ozs7Ozs
...
zv/wAARCADIARoDASIAAhEBAxEB/8QAHAAAAQUBA
—exampledelimtext123
(Epilogue)
```

*Listing 76-1: Example of a MIME multipart message*

> *清单 76-1：MIME 多部分邮件示例*

![Figure 76-1: MIME multipart message structure / 图 76-1：MIME 多部分邮件结构](images/fig_76_1.png)

*Figure 76-1: MIME multipart message structure A MIME multipart message consists of a set of main headers and a main body portion, like all messages. Within the main body are one or more body parts, each of which has its own body-part-specific headers followed by the body part itself; each body part is shown in a black box. The Content-Type header of the message as a whole indicates that the message type is multipart, and the boundary parameter specifies the name of the delimiter, in this case just called “Delimiter.” This delimiter is used to separate the body parts from each other and from the preamble and epilogue that begin and end the message body, respectively.*

> *图 76-1：MIME 多部分邮件结构 与所有邮件一样，MIME 多部分邮件由一组主首部和一个主正文部分组成。主正文内包含一个或多个正文部分，每个正文部分都有自己专用的正文部分首部，后跟正文部分本身；每个正文部分都用黑框表示。整封邮件的 Content-Type 首部指明邮件类型为 multipart，boundary 参数指定分隔符的名称，此处仅称为“Delimiter”。该分隔符用于将各个正文部分彼此隔开，并将它们与分别位于邮件正文开头和结尾的前导文本和结尾文本隔开。*

In this example, Joe is sending Jane a multipart message containing a JPEG photograph and some explanatory text. The main header of the message specifies the multipart/mixed type and a boundary string of exampledelimtext123. The message begins with the preamble, which is ignored by the recipient email client but can be seen by the human reader. It is common to put a string here such as the one given in this example. That way, if a person using a client that does not support MIME receives the message, the recipient will know what it is.

> 在这个示例中，Joe 正在向 Jane 发送一封多部分邮件，其中包含一张 JPEG 照片和一些说明文字。邮件的主首部指定了 `multipart/mixed` 类型和边界字符串 `exampledelimtext123`。邮件以前导文本（preamble）开头，接收方的电子邮件客户端会忽略它，但人类读者可以看到它。通常会在那里放置类似于本例中的字符串。这样一来，如果使用不支持 MIME 的客户端的用户收到了这封邮件，接收方就能知道它是什么。

The first delimiter string is then placed in the message, followed by the first body part, the text Joe is sending Jane. This is preceded by whatever headers are needed by the body part, in this case Content-Type: text/plain. (Note, however, that this is the default in MIME, so it could be omitted here.) After the text message is another delimiter, and then the encoded JPEG photo in the second body part, withits own headers. Finally, there is one more delimiter, and then a space for the epilogue. This is ignored if present and is often not used at all.

> 随后在邮件中放入第一个分隔符字符串，后跟第一个正文部分，即 Joe 发给 Jane 的文本。在此之前是该正文部分所需的任何首部，在本例中为 `Content-Type: text/plain`。（不过请注意，这是 MIME 中的默认值，因此此处可以省略。）文本消息之后是另一个分隔符，然后是第二个正文部分中经过编码的 JPEG 照片及其自身的首部。最后，还有一个分隔符，后面是结尾文本（epilogue）的空间。如果存在结尾文本，它会被忽略，而且通常根本不会使用。

It is possible to send a multipart message that has only a single body part. This is sometimes done to take advantage of the preamble area to provide information about how to decode a nontext media type. Of course, this can also be done by including such text decoding instructions as a body part.

> 发送仅包含一个正文部分的多部分邮件也是可行的。有时这样做是为了利用前导文本区域来提供有关如何解码非文本媒体类型的信息。当然，也可以通过将这些文本解码说明作为一个正文部分包含在内来实现这一点。

### MIME Encapsulated Message Type / MIME 封装邮件类型

The other composite media type is the message type, which is devoted to the special purpose of encapsulating existing email messages within the body of a new message, or encapsulating other types of messages. This may be another email message previously sent or a message of some other kind. This media type also provides flexibility for sending partial messages and other special types of communication. Table 76-10 shows the three subtypes defined in RFC 2046.

> 另一种复合媒体类型是 `message` 类型，它专门用于将现有电子邮件封装到新邮件的正文中，或者封装其他类型的消息。这可能是先前发送的另一封电子邮件，也可能是其他类型的消息。该媒体类型还为发送部分邮件以及其他特殊类型的通信提供了灵活性。表 76-10 显示了 RFC 2046 中定义的三种子类型。

![Table 76-10: Common MIME message Media Type Subtypes / 表 76-10：常见的 MIME message 媒体类型子类型](images/table_76_10.png)

## MIME Content-Transfer-Encoding Header and Encoding Methods / MIME Content-Transfer-Encoding 首部与编码方法

One of the main reasons why MIME was created was the significant restrictions that the RFC 822 standard places on how data in email messages must be formatted. To follow the rules, messages must be encoded in US-ASCII, a 7-bit data representation. This means that even though each byte can theoretically have any of 256 values, in ASCII only 128 values are valid. Furthermore, lines can be no longer than 1,000 characters including the carriage return and line feed (CRLF) characters at the end, and those two characters cannot appear elsewhere.

> 创建 MIME 的主要原因之一是 RFC 822 标准对电子邮件中数据的格式施加了重大限制。为了遵循这些规则，邮件必须使用 US-ASCII（一种 7 位数据表示法）进行编码。这意味着尽管每个字节在理论上可以取 256 个值中的任意一个，但在 ASCII 中只有 128 个值是有效的。此外，每行（包括末尾的回车和换行符 CRLF）的长度不能超过 1,000 个字符，并且这两个字符不能出现在其他位置。

For some types of data, such as text files, this is no big deal; but for others it is a serious problem. This is especially the case with binary data. If you look at the data in a video clip, MP3 file, or executable program, it will appear to be random gibberish. In fact, such data is not random; it is represented using specific rules, but the data is expressed in raw binary form, where any 8-bit byte can contain any value from 0 to 255, which is why it looks like junk to humans. More important, this means that this data does not follow the rules for RFC 822 files and cannot be sent directly in this form.

> 对于某些类型的数据（例如文本文件），这不算什么大问题；但对于其他类型的数据，这就是一个严重的问题。二进制数据尤其如此。如果你查看视频剪辑、MP3 文件或可执行程序中的数据，它看起来就像是随机的乱码。实际上，此类数据并不是随机的；它是使用特定规则表示的，但数据是以原始二进制形式表达的，其中任何 8 位字节都可以包含从 0 到 255 的任意值，这就是为什么它在人类看来像是垃圾数据。更重要的是，这意味着这些数据不符合 RFC 822 文件的规则，无法以这种形式直接发送。

To send non-ASCII data in MIME, it must be encoded. The Content-Transfer-Encoding header is used to specify how a MIME message or body part has been encoded, so that it can be decoded by its recipient. Four types of encoding are defined: 7bit, 8bit/binary, quoted-printable, and base64. The quoted-printable and base64 encodings are the most interesting ones, because they are what allow non-RFC-822 data to be sent using RFC 822.

> 要在 MIME 中发送非 ASCII 数据，必须对其进行编码。`Content-Transfer-Encoding` 首部用于指定 MIME 邮件或正文部分的编码方式，以便接收方可以对其进行解码。定义了四种编码类型：`7bit`、`8bit/binary`、`quoted-printable` 和 `base64`。其中 `quoted-printable` 和 `base64` 编码最值得关注，因为正是它们使得非 RFC-822 数据能够通过 RFC 822 进行发送。

> **[Key Concept / 核心概念]** MIME supports four encoding methods: 7bit, 8bit (binary), quoted-printable, and base64. 7bit encoding is standard ASCII and is used for text. quoted-printable encoding is for output that is mostly text but has some special characters that must be encoded. base64 is used for arbitrary binary files. The 8-bit encoding method is defined in MIME but not used for RFC 822 messages.
>
> MIME 支持四种编码方法：`7bit`、`8bit`（`binary`）、`quoted-printable` 和 `base64`。`7bit` 编码是标准 ASCII，用于文本。`quoted-printable` 编码用于大部分是文本但包含某些必须编码的特殊字符的输出。`base64` 用于任意二进制文件。8 位编码方法虽然在 MIME 中有所定义，但并不用于 RFC 822 邮件。

### 7-Bit and 8-Bit Encoding / 7 位与 8 位编码

7bit encoding indicates that the message is already in ASCII form compatible with RFC 822. It is the default and is what is assumed if no Content-Transfer-Encoding header is present.

> `7bit` 编码表示邮件已经是与 RFC 822 兼容的 ASCII 形式。它是默认选项，如果没有提供 `Content-Transfer-Encoding` 首部，就会假定采用此编码。

The 8bit and binary values are synonymous. They mean the message has beenencoded directly in 8-bit binary form. Yes, I did just say that this would violate the rules of RFC 822. These options appear to have been included to support future mechanisms for transporting binary data directly. RFC 1652 describes an SMTP extension that discusses this in part: “SMTP Service Extension for 8bit-MIMEtransport” (there is no space between MIME and transport). However, the standard clearly states that this still does not allow the transfer of raw binary data using SMTP and RFC 822.

> `8bit` 和 `binary` 这两个值是同义的。它们表示邮件已直接采用 8 位二进制形式进行编码。是的，我刚才确实说过这会违反 RFC 822 的规则。包含这些选项似乎是为了支持未来直接传输二进制数据的机制。RFC 1652 描述了一项部分讨论此问题的 SMTP 扩展：“SMTP Service Extension for 8bit-MIMEtransport”（`MIME` 和 `transport` 之间没有空格）。然而，该标准明确指出，这仍然不允许使用 SMTP 和 RFC 822 传输原始二进制数据。

### Quoted-Printable Encoding / Quoted-Printable 编码

Quotable-printable encoding is a special type that is used when most of the data is ASCII text, but it contains certain violations of the rules of RFC 822. These illegal sections are converted using special encoding rules so the data as a whole is consistent with RFC 822; only the problem bytes are encoded. The result is that RFC 822 compatibility is achieved while maintaining most of the data as regular text so it can still be easily understood by a human.

> `quoted-printable` 编码（原文写作 Quotable-printable）是一种特殊类型，用于数据大部分为 ASCII 文本但包含某些违反 RFC 822 规则的内容的情况。这些非法部分会使用特殊的编码规则进行转换，使数据整体上符合 RFC 822 的要求；只有存在问题的字节才会被编码。其结果是在实现 RFC 822 兼容性的同时，将大部分数据保留为常规文本，以便人类仍能轻松理解。

An example would be letters with tildes or accents, such as those used in French or Spanish. Another would be a text message formed using an editor that inserts carriage return characters in the middle of a line. Most of the message is still text. The quoted-printable encoding can be used here, with the carriage return characters represented as =0D (the hexadecimal value of the character prepended by an equal sign). RFC 2046 contains more details on how this is done.

> 一个例子是带有波浪号或重音符号的字母，例如法语或西班牙语中使用的字母。另一个例子是使用会在行中间插入回车符的编辑器创建的文本邮件。邮件的大部分内容仍然是文本。此时可以使用 `quoted-printable` 编码，将回车符表示为 `=0D`（该字符的十六进制值前加一个等号）。RFC 2046 中包含了关于如何执行此操作的更多详细信息。

### Base64 Encoding / Base64 编码

In contrast, base64 encoding is more often used for raw binary data that is not in human-readable form anyway, such as graphical image, audio, video, and application files. This encoding is used to allow arbitrary binary data to be represented in ASCII form. The data is then sent as ASCII and decoded back into binary form by the recipient. The idea behind this type of encoding is simple: The data that needs to be sent can have any value for each 8-bit byte, which is not allowed. So why not rearrange the bits so the data fits into the 7-bit ASCII limits of RFC 822?

> 相比之下，`base64` 编码更常用于原本就不便于人类阅读的原始二进制数据，例如图形图像、音频、视频和应用程序文件。这种编码用于使任意二进制数据能够以 ASCII 形式表示。随后数据以 ASCII 形式发送，并由接收方解码回二进制形式。这种编码背后的想法很简单：需要发送的数据中每个 8 位字节可以是任意值，而这是不允许的。那么，为什么不重新排列这些位，使数据符合 RFC 822 的 7 位 ASCII 限制呢？

This is done by processing the data to be sent three bytes at a time. There are 24 bits in each three-byte block, which are carved into four sets of 6 bits each. Each 6-bit group has a value from 0 to 63 and is represented by a single ASCII character, as presented in Table 76-11.

> 这是通过每次处理待发送数据的三个字节来实现的。每个三字节块包含 24 位，这些位被划分为四组，每组 6 位。每个 6 位组的值范围为 0 到 63，并由一个 ASCII 字符表示，如表 76-11 所示。

![Table 76-11: MIME base64 Encoding Groups / 表 76-11：MIME base64 编码组](images/table_76_11.png)

For example, suppose the first three bytes of the data to be sent were the decimal values 212, 39, and 247. These cannot all be expressed in 7-bit ASCII. Inbinary form, they are expressed like so:

> 例如，假设要发送数据的前三个字节是十进制值 212、39 和 247。它们不能全部用 7 位 ASCII 表示。以二进制形式表示如下：

```
11010100 00100111 11110111
```

We can divide these into four 6-bit groups:

> 我们可以将它们分为四个 6 位组：

```
110101 - 00 0010 - 0111 11 - 110111
```

Which yields the four values 53, 2, 31, and 55. Thus, the values 214, 39, and 247 would be encoded as the three ASCII characters 1Cf3. The conceptual steps of this process are shown in Figure 76-2.

> 这会得出四个值：53、2、31 和 55。因此，值 212、39 和 247（原文此处误作 214，且将“四个 ASCII 字符”误作 three ASCII characters）会被编码为 ASCII 字符 `1Cf3`。该过程的概念步骤如图 76-2 所示。

> **[Note / 说明]** The sequence of steps for the encoding are intended to help you understand the process. Computers inherently deal directly with bits and would not bother with converting to decimal before encoding the 6-bit groups into ASCII characters.
>
> 上述编码步骤的顺序旨在帮助你理解这一过程。计算机本身直接处理二进制位，在将 6 位组编码为 ASCII 字符之前不会特意转换为十进制。

![Figure 76-2: MIME base64 encoding / 图 76-2：MIME base64 编码](images/fig_76_2.png)

*Figure 76-2: MIME base64 encoding In this simplified example, three binary data bytes are encoded as four ASCII characters using MIME base64 encoding. Instead of transmitting those three bytes, two of which would not be valid in RFC 822, the four ASCII characters 1Cf3 are sent.*

> *图 76-2：MIME base64 编码 在这个简化的示例中，三个二进制数据字节使用 MIME base64 编码被编码为四个 ASCII 字符。发送方不再直接传输那三个字节（其中两个在 RFC 822 中无效），而是发送四个 ASCII 字符 1Cf3。*

This 3-to-4 encoding is done for all the data. The converted ASCII characters are then placed into the body of the entity instead of the raw binary data, 76 characters to a line. I showed how this is done in the second body part in the example inListing 76-1 (except I didn’t use 76 characters per line, to keep the line lengths short). One final character is involved in this scheme, the equal sign (=), which is used as a padding character when needed.

> 所有数据都会进行这种 3 转 4 的编码。然后，转换后的 ASCII 字符将替代原始二进制数据，以每行 76 个字符的格式放入实体的正文中。我在清单 76-1 示例的第二个正文部分中展示了这一做法（只是为了缩短行长，我没有使用每行 76 个字符）。该方案还涉及最后一个字符，即等号（`=`），它在需要时用作填充字符。

Since base64 characters are regular ASCII, they appear to SMTP like a regular text message. Of course, the data looks like gibberish to us, but that’s not a problem since it will be converted back to its regular form and displayed to the recipient as an image, movie, audio, or whatever.

> 由于 `base64` 字符是常规 ASCII 字符，因此在 SMTP 看来它们就像是普通的文本邮件。当然，这些数据对我们来说看起来像是乱码，但这不是问题，因为它们会被转换回常规形式，并以图像、视频、音频或其他格式呈现给接收方。

> **[Key Concept / 核心概念]** MIME uses base64 encoding to transform arbitrary 8-bit files into a form that is acceptable for communication in email. Each set of three 8-bit bytes is divided into four 6-bit groups, and each 6-bit group is represented by an ASCII character. Since the data is ASCII, it conforms to the RFC 822 message format standard, even if it is not human-readable. The receiving device reverses the encoding, changing each four-character block back into three 8-bit bytes.
>
> MIME 使用 `base64` 编码将任意 8 位文件转换为电子邮件通信可接受的形式。每组三个 8 位字节被划分为四个 6 位组，每个 6 位组由一个 ASCII 字符表示。由于数据是 ASCII 格式，即使不便于人类阅读，它也符合 RFC 822 邮件格式标准。接收设备会逆转该编码，将每个四字符块转换回三个 8 位字节。

The main drawback of the base64 method is that it is about 33 percent less efficient than sending binary data directly, using a protocol like the File Transfer Protocol (FTP). The reason is that three 8-bit bytes of binary data are sent as four ASCII characters, but of course, each ASCII character is represented using 8 bits itself. So there is one-third more overhead when using base64. In most cases, this is not a big deal, but it can be significant if downloading very large email files over a slow Internet connection.

> `base64` 方法的主要缺点是，它的效率比使用文件传输协议（FTP）等协议直接发送二进制数据低大约 33%。原因是三个 8 位字节的二进制数据被作为四个 ASCII 字符发送，而每个 ASCII 字符本身当然也是用 8 位表示的。因此，使用 `base64` 会增加三分之一的额外开销。在大多数情况下，这不算什么大问题，但如果通过较慢的互联网连接下载非常大的电子邮件附件，这种开销就会变得很显著。

Note that RFC 2046 also defines two other encodings: ietf-token and x-token. These are included to allow new encoding types to be defined in the future.

> 请注意，RFC 2046 还定义了另外两种编码：`ietf-token` 和 `x-token`。包含它们是为了允许在未来定义新的编码类型。

## MIME Extension for non-ASCII Mail Message Headers / 针对非 ASCII 邮件首部的 MIME 扩展

All of the MIME mechanisms discussed up to this point deal with ways of encoding different kinds of ASCII and non-ASCII data into the body of an RFC 822 message. In addition to these capabilities, MIME also includes a way in which non-ASCII data can be encoded into headers of an RFC 822 message.

> 到目前为止讨论的所有 MIME 机制，处理的都是将不同类型的 ASCII 和非 ASCII 数据编码到 RFC 822 邮件正文中的方法。除了这些功能之外，MIME 还包含一种将非 ASCII 数据编码到 RFC 822 邮件首部中的方法。

At this point, you might be wondering why anyone would want to do this. Sure, it makes sense to be able to use MIME to encode binary data such as an image into an email, but why do it in a header? Well, if you can’t see the need for this, chances are that you are a native English speaker. ASCII does a great job of representing English, but isn’t so good with many other languages. With RFC 822, speakers of languages that use non-ASCII characters were unable to use descriptive headers fully, such as the Subject and Comments headers. Some could not even properly express their own names!

> 此时，你可能会想知道为什么有人会想这样做。当然，使用 MIME 将图像等二进制数据编码到电子邮件中是很有意义的，但为什么要在首部中这样做呢？如果你看不出这样做的必要性，那你很可能是一名英语母语者。ASCII 在表示英语方面表现出色，但对许多其他语言却不太适用。在使用 RFC 822 时，使用非 ASCII 字符语言的用户无法充分利用诸如 `Subject`（主题）和 `Comments`（注释）之类的描述性首部。有些人甚至无法正确地表达自己的姓名！

The solution to this problem is the subject of RFC 2047, the third of the five main MIME standards. It describes how to encode non-ASCII text into ASCII RFC 822 message headers. The idea is straightforward: As with message bodies, the non-ASCII text is replaced with ASCII, and information is provided to describe how this was done.

> 该问题的解决方案是 RFC 2047（五项主要 MIME 标准中的第三部分）的主题。它描述了如何将非 ASCII 文本编码为 ASCII 格式的 RFC 822 邮件首部。其思路很直接：与邮件正文一样，将非 ASCII 文本替换为 ASCII，并提供说明这一转换方式的信息。

With this technique, the value of a regular header is replaced by a MIME encoded-word that has the following syntax:

> 使用这种技术时，常规首部的值会被一个 MIME 编码词（encoded-word）替换，其语法如下：

```
=?<charset>?<encoding>?<encoded-text>?=
```

The strings `=?` and `?=` are used to bracket the non-ASCII header, which flags it as a MIME encoded header to the recipient’s email client. The other elements, separated by `?`, indicate how the non-ASCII text is encoded, as follows:

> 字符串 `=?` 和 `?=` 用于括起非 ASCII 首部，从而向接收方的电子邮件客户端将其标记为 MIME 编码首部。其余由 `?` 分隔的元素指明了非 ASCII 文本的编码方式，如下所示：

**`<charset>`** The character set used, such as iso-8859-1.

> **`<charset>`** 所使用的字符集，例如 `iso-8859-1`。

**`<encoding>`** Two different encoding types are defined, each represented by a single letter for brevity: B indicates base64 encoding, and Q indicates quoted-printable encoding (these encoding types are discussed in the previous section.

> **`<encoding>`** 定义了两种不同的编码类型，为简明起见，每种类型都由单个字母表示：`B` 表示 `base64` 编码，`Q` 表示 `quoted-printable` 编码（这些编码类型已在上一节中讨论）。

**`<encoded-text>`** The non-ASCII text that has been encoded as ASCII using the encoding type indicated.

> **`<encoded-text>`** 使用指定编码类型编码为 ASCII 的非 ASCII 文本。

As you can see, this method is analogous to how a non-ASCII message body orbody part would be encoded, but the information about the encoding has been condensed so everything can fit in a single header line. The `<charset>` parameter is somewhat analogous to the Content-Type header for a message body, but since headers can contain only text, it specifies what kind of text it is. The `<encoding>` parameter is clearly equivalent to the Content-Transfer-Encoding header.

> 正如你所看到的，这种方法类似于非 ASCII 邮件正文或正文部分的编码方式，但有关编码的信息经过了压缩，以便所有内容都能放入单个首部行中。`<charset>` 参数在某种程度上类似于邮件正文的 `Content-Type` 首部，但由于首部只能包含文本，它仅指定这是哪种文本。`<encoding>` 参数显然等价于 `Content-Transfer-Encoding` 首部。

> **[Key Concept / 核心概念]** In addition to its many functions for encoding a variety of data in email message bodies, MIME provides a feature that allows non-ASCII information to be placed into email headers. This is done by encoding the data using either quoted-printable or base64 encoding, and then using a special format for the header value that specifies its encoding andcharacter set. This technique is especially useful for email sent in languages that cannot be represented easily in standard ASCII, such as many Asian languages.
>
> 除了在电子邮件正文中编码各种数据的诸多功能外，MIME 还提供了一项允许将非 ASCII 信息放入电子邮件首部的功能。其做法是使用 `quoted-printable` 或 `base64` 编码对数据进行编码，然后为首部值采用一种特殊格式，以指定其编码方式和字符集。这项技术对于使用难以用标准 ASCII 轻松表示的语言（例如许多亚洲语言）发送的电子邮件尤其有用。

Here’s an example of a non-ASCII header, using the GB2312 character set (for Chinese characters) and base64 encoding:

> 下面是一个非 ASCII 首部的示例，它使用了 GB2312 字符集（用于中文字符）和 `base64` 编码：

```
Subject: =?GB2312?B?u7bTrbLOvNPDwLn61bm74Q==?=
```

I hope that doesn’t say anything inappropriate; I took it from a piece of spam email I received once!

> 希望这句话里没有什么不当内容；我是从曾经收到的一封垃圾邮件里复制下来的！

# Chapter 77: TCP/IP Electronic Mail Delivery Protocol: The Simple Mail Transfer Protocol (SMTP) / 第 77 章：TCP/IP 电子邮件投递协议：简单邮件传输协议（SMTP）

I emphasized in my overall description of TCP/IP email that communication using email requires the interaction of various protocols and elements. One mistake that some people make is to equate the method used for delivering email with the entire system. This is, however, an understandable mistake—just as the postal service is only a part of the whole system of mailing a letter, it is nonetheless a very big part. Likewise, the delivery of email from sender to recipient is arguably the most important part of email as a whole. In modern TCP/IP, this task is the responsibility of the Simple Mail Transfer Protocol (SMTP).

> 我在 TCP/IP 电子邮件的总体说明中曾强调，利用电子邮件进行通信需要多种协议与组件的协同配合。有些人容易犯的一个错误，是将用于投递电子邮件的方法等同于整个电子邮件系统。不过，这种误解是可以理解的——正如邮政投递只是寄信整套体系中的一部分，但它无疑是非常重要的一部分。同样地，将电子邮件从发件人投递至收件人，可以说是整个电子邮件系统中最为关键的环节。在现代 TCP/IP 中，这一任务由简单邮件传输协议（SMTP）负责。

In this chapter, I describe in detail the operation of SMTP. I begin with an overview and history of the protocol and a discussion of the standards that define it. I then examine the way that SMTP client/server communication and message transport work. I explain the way that SMTP servers establish connections and transaction sessions, and then the process by which mail is transferred from one server to another. I describe some of the special features implemented in SMTP and discuss SMTP security issues. I conclude with a reference summary of SMTP commands and replies.

> 在本章中，我将详细介绍 SMTP 的工作原理。我先从该协议的概述、历史以及定义它的相关标准入手；随后剖析 SMTP 客户端/服务器通信以及邮件传输的工作机制；接着说明 SMTP 服务器如何建立连接与事务会话，以及邮件如何在服务器之间进行传输；此外还会介绍 SMTP 实现的部分特殊特性并探讨 SMTP 的安全问题。最后，我将以 SMTP 命令与响应的参考汇总作为结尾。

> **[Background Information / 背景信息]** My discussion of SMTP assumes that you already have a basic understanding of the general concepts of TCP/IP email, as well as familiarity with TCP/IP email addressing and message formatting. These topics are discussed in Chapters 74, 75, and 76, respectively.
>
> 本章对 SMTP 的讨论假设你已经对 TCP/IP 电子邮件的基本概念有了初步了解，并且熟悉 TCP/IP 电子邮件的寻址方式和报文格式。这些主题分别在第 74 章、第 75 章和第 76 章中进行了讨论。

## SMTP Overview, History, and Standards / SMTP 概述、历史与标准

The overview and history of the TCP/IP email system in Chapter 74 describes how TCP/IP evolved from its early beginnings to its current form. Since the mechanism used to deliver email is such a big part of the system as a whole, any overview of the system must of necessity discuss how delivery mechanisms have changed as well. In the case of TCP/IP, the delivery of mail evolved through many forms during the 1970s, as developers sought to find effective ways of communicating email messages between systems. Most of these efforts involved attempts to transmit mail using existing protocols; this makes sense, since it is easier to adapt a technology than design one from scratch.

> 第 74 章关于 TCP/IP 电子邮件系统的概述与历史介绍了 TCP/IP 是如何从早期雏形演变为如今的形态的。由于用于投递电子邮件的机制在整个系统中占据举足轻重的地位，任何对该系统的概述都必然要提及投递机制的演变。就 TCP/IP 而言，在 20 世纪 70 年代，开发人员一直在寻找在不同系统之间高效传递电子邮件的方法，因此邮件投递经历了多种形式。这些尝试大多试图利用现有协议来传输邮件；这很合乎情理，因为改造现有技术要比从头设计一项新技术容易得多。

### SMTP Standards / SMTP 标准

One important achievement in the development of a mail system was the publishing of the Mail Transfer Protocol (MTP), which was first defined in RFC 772 in September 1980, and then updated in RFC 780 in May 1981. MTP describes a set of commands and procedures by which two devices can connect using TCP to exchange email messages. Its operation is described largely using elements borrowed from two early TCP/IP application protocols that were already in use at that time: Telnet and the File Transfer Protocol (FTP). The commands of MTP are actually based directly on those of FTP.

> 邮件系统发展史上的一项重要成就是邮件传输协议（MTP）的发布，它最初于 1980 年 9 月在 RFC 772 中定义，后于 1981 年 5 月在 RFC 780 中更新。MTP 描述了一组命令和规程，使两台设备能够通过 TCP 建立连接并交换电子邮件。其运行机制在很大程度上借用了当时已投入使用的两个早期 TCP/IP 应用层协议的元素：Telnet 和文件传输协议（FTP）。实际上，MTP 的命令就是直接基于 FTP 命令构建的。

Although there was nothing inherently wrong with basing email delivery on FTP, defining it this way made MTP somewhat of a hack. It was also restricted to the capabilities defined by FTP, a general file transfer protocol, so it was not possible to include features in MTP that were specific to sending and receiving mail. Due to the importance of email, a specific protocol designed for the purpose of delivering email was warranted. SMTP was first defined in RFC 788 and published in November 1981.

> 虽然基于 FTP 来设计邮件投递本身并没有什么原则性错误，但这种定义方式让 MTP 显得有些拼凑感。同时，它也受限于 FTP 这一通用文件传输协议所定义的功能范围，因此无法在 MTP 中纳入专门面向邮件收发的特性。鉴于电子邮件的重要性，确实有必要设计一个专用于投递电子邮件的协议。于是，SMTP 最初在 RFC 788 中定义，并于 1981 年 11 月正式发布。

The name suggests that SMTP is simpler than the protocol that it replaced. Whether or not this is true is somewhat a matter of opinion; I do note that RFC 788 is 61 pages long, while the earlier RFC 780 was only 43 pages. What SMTP definitely has over MTP is elegance; the protocol is designed specifically for the transport of email. While it retains certain similarities to FTP, it is an independent protocol running over the Transmission Control Protocol (TCP). So, from a conceptual standpoint, it can be considered simpler than MTP. In terms of mechanics, the process SMTP uses to transfer an email message is indeed rather simple, especially compared to some other protocols.

> 从名字来看，SMTP 似乎比它所替代的协议更简单。至于事实是否如此，在一定程度上见仁见智；我确实注意到 RFC 788 长达 61 页，而早先的 RFC 780 只有 43 页。SMTP 相比 MTP 真正胜出的地方在于其优雅性：该协议是专为电子邮件传输而设计的。尽管它与 FTP 仍保留着某些相似之处，但它是一个直接运行在传输控制协议（TCP）之上的独立协议。因此，从概念角度来看，它可以被认为比 MTP 更简单。而从具体机制上看，SMTP 用于传输电子邮件的流程确实相当简洁，尤其是与其他一些协议相比更是如此。

RFC 788 described the operation of SMTP carrying email messages corresponding to the ARPAnet text message standard as described in RFC 733. Development of both email messages and SMTP continued, and in August 1982, a milestone in TCP/IP email was achieved when RFCs 821 and 822 were published. RFC 821 revised SMTP and became the defining standard for the protocol for the next two decades. RFC 822, its companion standard, became the standard for TCP/IP email messages carried by SMTP.

> RFC 788 描述了 SMTP 承载符合 RFC 733 所定义 ARPAnet 文本报文标准的电子邮件时的运行方式。此后，电子邮件格式和 SMTP 都在不断发展，直到 1982 年 8 月 RFC 821 和 RFC 822 的发布，标志着 TCP/IP 电子邮件迎来了一座里程碑。RFC 821 修订了 SMTP，并在此后二十年里一直作为该协议的核心定义标准；其配套标准 RFC 822 则成为由 SMTP 承载的 TCP/IP 电子邮件报文标准。

> **[Key Concept / 核心概念]** The most important component of the TCP/IP email system is the Simple Mail Transfer Protocol (SMTP). SMTP was derived from the earlier Mail Transfer Protocol (MTP) and is the mechanism used for the delivery of mail between TCP/IP systems and users. The only part of the email system for which SMTP is not used is the final retrieval step by an email recipient.
>
> TCP/IP 电子邮件系统中最重要的组件是简单邮件传输协议（SMTP）。SMTP 衍生自早期的邮件传输协议（MTP），是用于在 TCP/IP 系统与用户之间投递邮件的机制。整个电子邮件系统中唯一不使用 SMTP 的环节，是收件人最后取回邮件的步骤。

As the 1980s progressed, and TCP/IP and the Internet both grew in popularity, SMTP gradually overtook other methods to become the dominant method of email message delivery. For a number of years, the protocol was used mostly as is, with no new RFCs published to define new versions or formally change its behavior. This changed in February 1993, when RFC 1425, “SMTP Service Extensions,” was published. As the name suggests, this standard describes a process for adding new capabilities to extend how SMTP works, while maintaining backward compatibility with existing systems. SMTP with these extensions is sometimes called Extended SMTP or ESMTP (though use of this term seems not to be entirely universal).

> 随着 20 世纪 80 年代的推进，TCP/IP 与互联网日益普及，SMTP 逐渐超越其他方式，成为电子邮件投递的主导方法。在随后的许多年里，该协议基本保持原样使用，没有发布新的 RFC 来定义新版本或正式改变其行为。这一状况在 1993 年 2 月发生了变化，当时发布了 RFC 1425《SMTP 服务扩展》（SMTP Service Extensions）。顾名思义，该标准描述了一种在不破坏与现有系统向后兼容性的前提下，为 SMTP 添加新功能以扩展其工作方式的机制。支持这些扩展的 SMTP 有时被称为扩展 SMTP 或 ESMTP（尽管这一术语的使用似乎并不完全普及）。

As development of SMTP continued, RFC 1425 was revised in RFC 1651 in July 1994, and then in RFC 1869 in November 1995. Along with these revisions, a number of other RFCs defining particular SMTP extensions, such as pipelining and message size declaration, were defined.

> 随着 SMTP 的持续演进，RFC 1425 先后于 1994 年 7 月在 RFC 1651 中、于 1995 年 11 月在 RFC 1869 中进行了修订。伴随着这些修订，还发布了一批定义特定 SMTP 扩展的 RFC，例如流水线处理（pipelining）和邮件大小声明等。

In April 2001, another major milestone in TCP/IP email was reached when revisions of RFC 821 and RFC 822 were published, as RFCs 2821 and 2822, respectively. Both documents are consolidations of updates and changes that had been made to RFCs 821 and 822 between 1982 and 2001. And, no, I don’t think it is a coincidence that the old and new RFC numbers are exactly 2,000 apart. RFCs 2820 and 2823 were both published in May 2000, so it looks like 2821 and 2822 were reserved for the email standards. I think this naming was a great idea, as it makes it clear that the new RFCs are revisions of the old ones.

> 2001 年 4 月，TCP/IP 电子邮件迎来了另一座重要里程碑：RFC 821 和 RFC 822 的修订版分别以 RFC 2821 和 RFC 2822 的编号发布。这两份文档汇总整合了 1982 年至 2001 年间对 RFC 821 和 RFC 822 所做的各项更新与变更。而且，不，我认为新旧 RFC 编号恰好相差 2,000 绝非巧合。RFC 2820 和 RFC 2823 都是在 2000 年 5 月发布的，因此 2821 和 2822 显然是专门为电子邮件标准预留的。我觉得这种编号安排非常棒，因为它清楚地表明了新 RFC 是旧标准的修订版。

RFC 2821 is the current base standard for SMTP. It incorporates the base protocol description from RFC 821 and the latest SMTP extensions as defined in RFC 1869. It updates the description of the email communication model to reflect the realities of modern TCP/IP networks, especially the email features built into the Domain Name System (DNS). We’ll examine this in more detail in the next section.

> RFC 2821 是当前 SMTP 的基础标准。它整合了 RFC 821 中的基本协议描述以及 RFC 1869 中定义的最新 SMTP 扩展，并更新了对电子邮件通信模型的阐述，以反映现代 TCP/IP 网络的实际情况，尤其是域名系统（DNS）内置的电子邮件支持特性。我们将在下一节中对此进行更详细的探讨。

## SMTP Communication and Message Transport Methods / SMTP 通信与邮件传输方式

The TCP/IP email communication model describes the way email messages are conveyed from the sender to the recipient. In most cases, this involves the sender’s client machine sending the email to its local SMTP server, which sends it to the recipient’s local SMTP server, which then sends it to the recipient’s local host. SMTP handles the transport between SMTP servers. In fact, the overall email communication model is largely described by the RFC 821 and 2821 SMTP standards.

> TCP/IP 电子邮件通信模型描述了电子邮件从发件人传递至收件人的方式。在大多数情况下，这一流程包括：发件人的客户机将邮件发送至其本地 SMTP 服务器，该服务器再将其发送至收件人的本地 SMTP 服务器，最后由收件人的服务器发送至收件人的本地主机。SMTP 负责 SMTP 服务器之间的传输。事实上，整个电子邮件通信模型在很大程度上就是由 RFC 821 和 RFC 2821 这两份 SMTP 标准所定义的。

The initial communication takes place between the sender’s client machine and a local SMTP server that the sender is allowed to access. After submission of the email message, that SMTP server becomes responsible for delivering the message to the SMTP server responsible for the recipient’s mailbox.

> 最初的通信发生在发件人的客户机与发件人获准访问的本地 SMTP 服务器之间。电子邮件提交之后，该 SMTP 服务器就负责将邮件投递至管理收件人邮箱的 SMTP 服务器。

### Early Email Communication Using Relaying / 早期使用中继的电子邮件通信

In the early days of email, when RFC 821 and its predecessors were first defined, the Internet was very different from what it is today. There was no DNS, and this made email delivery complex, because there was no way to map a mailbox address to the IP address of the SMTP server that managed that mailbox. Also, many proprietary networks were connected to the Internet, which meant that it was not always possible for any particular system to communicate with any other.

> 在电子邮件早期，也就是 RFC 821 及其前身刚被定义时，互联网与今天截然不同。当时还没有 DNS，这使得邮件投递非常复杂，因为没有办法将邮箱地址映射到管理该邮箱的 SMTP 服务器的 IP 地址。此外，许多专有网络也接入了互联网，这意味着并非任意两个系统之间都能直接相互通信。

Given this, how could email be delivered? The most common way in the early days of SMTP was through a process called relaying. SMTP routing information was included along with the email address, to specify a sequence of SMTP servers that the mail should be relayed through to get to its destination. For example, if a sender using SMTP Server A wanted to send email to someone whose mailbox was on SMTP Server Z, the sender might have needed to specify that the mail be sent through intermediate SMTP Servers D, P, and U to get there. An SMTP connection would be established from Server A to Server D to send the message on one leg of its journey; then it would go from Server D to P, Server P to U, and then Server U to Z. The process is analogous to how Internet Protocol (IP) routing works, but at the application layer (actually using IP routing at a lower level).

> 在这种情况下，电子邮件该如何投递呢？SMTP 早期最常用的方式是一种称为“中继（relaying）”的流程。电子邮件地址中会附带 SMTP 路由信息，用于指定邮件在到达目的地之前应当依次经由哪些 SMTP 服务器进行中继。例如，如果使用 SMTP 服务器 A 的发件人想要给邮箱位于 SMTP 服务器 Z 上的某人发邮件，发件人可能需要指定该邮件依次通过中间 SMTP 服务器 D、P 和 U 才能抵达目的地。此时会先在服务器 A 与服务器 D 之间建立一条 SMTP 连接，将邮件送出第一段旅程；随后依次从服务器 D 传到 P、从 P 传到 U，最后从 U 传到 Z。这一过程类似于网际协议（IP）路由的工作方式，只不过它发生在应用层（底层实际仍依赖 IP 路由）。

You can probably see the problems with this quite easily: It’s cumbersome, requires many devices to handle the mail, results in delays in communication, and requires the communication of source routes between SMTP servers. It was certainly functional, but it was far from ideal.

> 你大概很容易就能看出这种方式存在的问题：它非常繁琐，需要大量设备经手处理邮件，会导致通信延迟，并且要求 SMTP 服务器之间传递源路由信息。它固然能够工作，但远谈不上理想。

### Modern Email Communication Using DNS and Direct Delivery / 使用 DNS 与直接投递的现代电子邮件通信

The creation of DNS radically changed how email delivery worked. DNS includes support for a special mail exchange (MX) record that allows easy mapping from the domain name in an email address to the IP address of the SMTP server that handles mail for that domain. I explain this in the description of the regular email address format in Chapter 76, as well as the section about DNS email support in Chapter 56.

> DNS 的诞生彻底改变了电子邮件的投递方式。DNS 支持一种特殊的邮件交换（MX）记录，能够轻松地将电子邮件地址中的域名映射到负责处理该域邮件的 SMTP 服务器的 IP 地址。我在第 76 章对常规电子邮件地址格式的说明以及第 56 章关于 DNS 电子邮件支持的章节中都对此做过讲解。

In the new system, SMTP communication is much simpler and more direct. The sending SMTP server uses DNS to find the MX record of the domain to which the email is addressed. This gives the sender the DNS name of the recipient’s SMTP server. This is resolved to an IP address, and a connection can be made directly from the sender’s SMTP server to the recipient’s server to deliver the email. While SMTP still supports relaying, direct email delivery using MX records is faster and more efficient, and RFC 2821 makes clear that this is now the preferred method.

> 在新体系下，SMTP 通信变得更加简单直接。发送方 SMTP 服务器利用 DNS 查找收件人电子邮件地址所属域名的 MX 记录，从而获取收件方 SMTP 服务器的 DNS 名称。该名称被解析为 IP 地址后，发送方 SMTP 服务器就可以直接与收件方服务器建立连接并投递邮件。尽管 SMTP 依然支持中继，但利用 MX 记录进行直接邮件投递速度更快、效率更高，RFC 2821 也明确指出这才是如今的首选方式。

In this new system, SMTP is generally used only for two transfers: first, from the sender’s client machine to the sender’s local SMTP server, and then from that server to the recipient’s local SMTP server, as shown in Figure 74-1 in Chapter 74. (A distinct mail access protocol or method is used by the recipient for the last leg of the journey.) Each transfer of an email message between SMTP servers involves the establishment of a TCP connection, and then the transfer of the email headers and body using the SMTP mail transfer process. The following sections describe in detail how this occurs.

> 在这一新体系中，SMTP 通常仅用于两段传输：第一段是从发件人的客户机发送到发件人的本地 SMTP 服务器，第二段是从该服务器发送到收件人的本地 SMTP 服务器，如第 74 章图 74-1 所示（最后一段由收件人使用独立的邮件访问协议或方法完成）。SMTP 服务器之间每次传输电子邮件，都需要先建立一条 TCP 连接，然后通过 SMTP 邮件传输过程传送邮件首部和正文。接下来的各节将详细介绍这一过程。

> **[Key Concept / 核心概念]** In the early days of SMTP, mail was delivered using the relatively inefficient process of relaying from server to server across the internetwork. Today, when an SMTP server has mail to deliver to a user, it determines the server that handles the user’s mail using the Domain Name System (DNS) and sends the mail directly to that server.
>
> 在 SMTP 早期，邮件是通过在互联网络中跨服务器逐跳中继这种效率相对较低的方式进行投递的。如今，当 SMTP 服务器需要向某用户投递邮件时，它会借助域名系统（DNS）确定负责处理该用户邮件的服务器，并将邮件直接发送给该服务器。

### Terminology: Client/Server and Sender/Receiver / 术语：客户端/服务器与发送方/接收方

The original RFC 821 standard referred to the device that initiates an SMTP email transfer as the sender and the device that responds to it as the receiver. These terms were changed to client and server in RFC 2821 to “reflect current industry terminology.” Strictly speaking, this is correct, but in some ways, the more current terminology is significantly less clear.

> 最初的 RFC 821 标准将发起 SMTP 邮件传输的设备称为“发送方（sender）”，将作出响应的设备称为“接收方（receiver）”。RFC 2821 将这两个术语改为了“客户端（client）”和“服务器（server）”，以“反映当前的行业术语”。严格来说这种说法是正确的，但在某些方面，更新后的术语反而明显不够清晰。

As I explained in the general discussion of TCP/IP client/server operation in Chapter 8, the terms client and server are used in many different senses in networking, which often leads to confusion. In common parlance, the computers that handle email on the Internet are usually all called SMTP servers. This is because they run SMTP server software to provide SMTP services to client machines, such as end-user PCs. In addition, these devices are usually dedicated hardware servers running in network centers, typically managed by Internet service providers (ISPs).

> 正如我在第 8 章关于 TCP/IP 客户端/服务器运行机制的一般性讨论中所解释的那样，“客户端”和“服务器”在网络领域有多种不同的含义，这往往容易引发混淆。在日常说法中，互联网上处理电子邮件的计算机通常都被统称为 SMTP 服务器，因为它们运行着 SMTP 服务器软件，为最终用户 PC 等客户机提供 SMTP 服务。此外，这些设备通常是部署在网络中心、一般由互联网服务提供商（ISP）管理的专用硬件服务器。

However, the terms client and server are now used to refer to the roles in a particular SMTP communication as well. Since all SMTP servers both send and receive email, they all act as both clients and servers at different times. An SMTP server that is relaying an email will act as both server and client for that message, receiving it as a server, and then sending it to the next server as a client. Adding to this potential confusion is the fact that the initial stage in sending an email is from the sender’s client machine to the sender’s local SMTP server. Thus, the client role in an SMTP transaction may not be an actual SMTP server, but the server role will always be a server.

> 然而，“客户端”和“服务器”如今也被用来指代某一次具体 SMTP 通信中的角色。由于所有 SMTP 服务器既要发送邮件也要接收邮件，它们会在不同时刻分别扮演客户端和服务器的角色。一台正在中继邮件的 SMTP 服务器对于同一封邮件来说既当服务器又当客户端：它作为服务器接收邮件，随后又作为客户端将其发送给下一台服务器。更增加这种潜在混淆的是，发送邮件的初始阶段是从发件人的客户机发送到发件人的本地 SMTP 服务器。因此，SMTP 事务中的客户端角色可能并非真正的 SMTP 服务器，而服务器角色则始终是服务器。

For all of these reasons, the old terms sender and receiver are still used in places in RFC 2821, where needed for clarity. I consider them much more straightforward and use them in the rest of this chapter.

> 基于以上种种原因，RFC 2821 在需要清晰表述的地方仍然保留使用了旧术语“发送方（sender）”和“接收方（receiver）”。我认为这两个词更加直白明了，因此在本章余下部分也将继续使用它们。

> **[Key Concept / 核心概念]** SMTP servers both send and receive email. The device sending mail acts as a client for that transaction, and the one receiving it acts as a server. To avoid confusion, it is easier to refer to the device sending email as the SMTP sender and the one receiving as the SMTP receiver; these terms were used when SMTP was originally created.
>
> SMTP 服务器既发送邮件也接收邮件。在该次事务中，发送邮件的设备扮演客户端角色，接收邮件的设备扮演服务器角色。为避免混淆，将发送邮件的设备称为 SMTP 发送方、将接收邮件的设备称为 SMTP 接收方更为清晰；这两个术语正是 SMTP 最初创立时所使用的。

## SMTP Connection and Session Establishment and Termination / SMTP 连接、会话的建立与终止

The delivery of email using SMTP involves the regular exchange of email messages among SMTP servers. SMTP servers are responsible for sending email that users of the server submit for delivery. They also receive email intended for local recipients, or for forwarding or relaying to other servers.

> 利用 SMTP 投递电子邮件涉及 SMTP 服务器之间频繁的邮件交换。SMTP 服务器负责发送其用户提交投递的电子邮件，同时也要接收发往本地收件人的邮件，或者需要转发、中继至其他服务器的邮件。

### Overview of Connection Establishment and Termination / 连接建立与终止概述

All SMTP communication is done using TCP. This allows SMTP servers to make use of TCP’s many features that ensure efficient and reliable communication. SMTP servers generally must be kept running and connected to the Internet 24 hours a day, seven days a week, to ensure that mail can be delivered at any time. (This is a big reason why most end users employ access protocols such as the Post Office Protocol to access their received email rather than running their own SMTP servers.) The server listens continuously on the SMTP server port, well-known port number 25, for any TCP connection requests from other SMTP servers.

> 所有 SMTP 通信都基于 TCP 完成，这使得 SMTP 服务器能够利用 TCP 提供的众多特性来确保高效、可靠的通信。SMTP 服务器通常必须保持每周 7 天、每天 24 小时持续运行并连接到互联网，以确保随时都能接收投递过来的邮件（这也是大多数最终用户使用邮局协议等访问协议收取邮件，而不自行运行 SMTP 服务器的重要原因）。服务器在著名的 SMTP 服务端口 25 上持续监听来自其他 SMTP 服务器的任何 TCP 连接请求。

An SMTP server that wishes to send email normally begins with a DNS lookup of the MX record corresponding to the domain name of the intended recipient’s email address to get the name of the appropriate SMTP server. This name is then resolved to an IP address; for efficiency, this IP address is often included as an additional record in the response to the MX request to save the sending server from needing to perform two explicit DNS resolutions.

> 想要发送邮件的 SMTP 服务器通常会先进行一次 DNS 查询，查找与目标收件人电子邮件地址域名相对应的 MX 记录，以获取合适的 SMTP 服务器名称。随后该名称会被解析为 IP 地址；为了提高效率，这个 IP 地址往往会作为附加记录一并包含在 MX 请求的响应中，从而避免发送方服务器必须执行两次显式的 DNS 解析。

The SMTP sender then establishes an SMTP session with the SMTP receiver. Once the session is established, mail transactions can be performed to allow mail to be sent between the devices. When the SMTP sender is finished sending mail, it terminates the connection. All of these processes involve specific exchanges of commands and replies, which are illustrated in Figure 77-1.

> 接下来，SMTP 发送方与 SMTP 接收方之间会建立一个 SMTP 会话。会话一旦建立，就可以执行邮件事务，使两台设备之间能够传递邮件。当 SMTP 发送方完成邮件发送后，它会终止连接。所有这些过程都涉及特定命令与响应的交互，如图 77-1 所示。

Let’s take a look at these processes in more detail, starting with SMTP session establishment.

> 下面让我们更详细地了解一下这些过程，先从 SMTP 会话建立开始。

### Connection Establishment and Greeting Exchange / 连接建立与问候交互

The SMTP sender begins by initiating a TCP connection to the SMTP receiver. The sending SMTP server uses an ephemeral port number, since it is playing the role of the client in the transaction. Assuming that the server is willing to accept a connection, it will indicate that it is ready to receive instructions from the client by sending reply code 220. This is called the greeting or service ready response. It commonly includes the full domain name of the server machine, the version of the SMTP server software it is running, and possibly other information.

> SMTP 发送方首先向 SMTP 接收方发起一条 TCP 连接。由于在本次事务中扮演客户端角色，发送方 SMTP 服务器会使用一个临时端口号。假定服务器愿意接受该连接，它会发送响应码 220，表示已准备好接收来自客户端的指令。这被称为“问候（greeting）”或“服务就绪（service ready）”响应。其中通常包含服务器主机的完整域名、其所运行 SMTP 服务器软件的版本，以及可能的其他信息。

Now, it would be rude for the server acting as a client to start sending commands to the responding server without saying hello first, wouldn’t it? So that’s exactly what comes next: the client says, “Hello.” In the original SMTP protocol, this is done by issuing a HELO command, which includes the domain name of the sending (client) SMTP server as a courtesy. The receiving device then responds back with a return hello message using an SMTP reply code 250.

> 现在，作为客户端的那台服务器要是不先打声招呼就直接向响应服务器发送命令，未免太不礼貌了，不是吗？所以接下来要做的正是打招呼：客户端说一声“你好”。在最初的 SMTP 协议中，这是通过发出 HELO 命令来完成的，作为礼节，该命令中会包含发送方（客户端）SMTP 服务器的域名。随后接收设备会使用 SMTP 响应码 250 回复一条问候消息。

For example, if the SMTP server smtp.sendersite.org was making a connection to the SMTP server mail.receiversplace.com, it would say:

> 例如，如果 SMTP 服务器 smtp.sendersite.org 正在向 SMTP 服务器 mail.receiversplace.com 建立连接，它会说：

```text
HELO smtp.sendersite.org.
```

After receiving this greeting, mail.receiversplace.com would respond back with a hello message of its own, something like this:

> 收到该问候后，mail.receiversplace.com 会回复一条自己的问候消息，大致如下所示：

```text
250 mail.receiversplace.com Hello smtp.sendersite.org, nice to meet you.
```

![Figure 77-1: SMTP transaction session establishment and termination / 图 77-1：SMTP 事务会话的建立与终止](images/fig_77_1.png)

*Figure 77-1: SMTP transaction session establishment and termination An SMTP session begins with the SMTP sender establishing a TCP connection to the SMTP receiver. The receiver sends a ready message; the sender sends a HELO or EHLO command, to which the receiver responds. Assuming no difficulties are encountered, the session is established and mail transactions take place. When the sender is finished, it sends a QUIT command; the receiver responds with a 221 reply and closes the session.*

> *图 77-1：SMTP 事务会话的建立与终止。SMTP 会话从 SMTP 发送方向 SMTP 接收方建立 TCP 连接开始。接收方发送一条就绪消息；发送方发送 HELO 或 EHLO 命令，接收方对此作出响应。假定没有遇到任何问题，会话即告建立，随后进行邮件事务。当发送方完成发送后，它会发送 QUIT 命令；接收方回复 221 响应并关闭会话。*

(The chatty text is of course purely optional; most of the time, SMTP communication is between software programs, so the pleasantries are usually written by programmers who have a sense of humor.)

> （当然，这些客套话纯粹是可选的；大多数情况下，SMTP 通信是在软件程序之间进行的，所以这些寒暄通常是由颇具幽默感的程序员写出来的。）

### Connection Establishment Using SMTP Extensions / 使用 SMTP 扩展建立连接

The SMTP extensions first defined in RFC 1425, and then in subsequent standards up to RFC 2821, define an alternative hello message for the client to use: EHLO (extended hello). An SMTP sender supporting SMTP extensions (and most do) uses EHLO instead of HELO in response to the 220 greeting. This serves both to say hello to the SMTP receiver and to tell it that the sender supports SMTP extensions.

> 最初在 RFC 1425 中定义、并沿用至 RFC 2821 等后续标准的 SMTP 扩展，为客户端规定了另一种问候消息：EHLO（extended hello，扩展问候）。支持 SMTP 扩展的 SMTP 发送方（大多数发送方都支持）在收到 220 问候后会使用 EHLO 来替代 HELO。这样做既向 SMTP 接收方打了招呼，也告知对方自己支持 SMTP 扩展。

If the SMTP receiver supports the extensions, it replies with the usual 250 reply, as well as a series of extra 250 responses. Each of these lists an EHLO keyword that indicates a particular SMTP extension the receiver supports. If the receiving server doesn’t support the extensions, it will reject the EHLO command with a 500 reply code (“syntax error, command not recognized”). This tells the SMTP sender that it cannot use extensions. It will then issue a conventional HELO command, or it will QUIT the connection if it requires the SMTP extension to be present. (In practice, it is rare for a server to require the use of SMTP extensions.)

> 如果 SMTP 接收方支持这些扩展，它会返回常规的 250 响应，以及一系列额外的 250 响应。其中每一行都会列出一个 EHLO 关键字，表明接收方所支持的某一项具体 SMTP 扩展。如果接收方服务器不支持扩展，它会以 500 响应码（“语法错误，无法识别的命令”）拒绝 EHLO 命令。这告知 SMTP 发送方不能使用扩展。此时发送方会改发传统的 HELO 命令，或者如果它强制要求必须使用某项 SMTP 扩展，则会发送 QUIT 关闭连接（在实践中，服务器强制要求使用 SMTP 扩展的情况很少见）。

Here’s the same example used earlier, but using EHLO. The sender says:

> 下面还是刚才那个例子，但改用 EHLO。发送方说：

```text
EHLO smtp.sendersite.org.
```

Assuming mail.receiversplace.com supports the SMTP extensions, a typical reply might look like this:

> 假设 mail.receiversplace.com 支持 SMTP 扩展，一条典型的响应可能如下所示：

```text
250-mail.receiversplace.com Hello smtp.sendersite.org, nice to meet you.
250-SIZE
250-DSN
250 PIPELINING
```

Each of these additional replies identifies a particular SMTP extension supported by mail.receiversplace.com; in this case, message size declaration (SIZE), delivery status notification (DSN), and command pipelining. (The dashes after the 250 indicate a multiple-line response to a command; this is discussed in the “SMTP Multiple-Line Text Replies” section later in the chapter.)

> 这些附加响应中的每一条都标识了 mail.receiversplace.com 所支持的一项具体 SMTP 扩展；在本例中，它们分别是邮件大小声明（SIZE）、投递状态通知（DSN）和命令流水线（PIPELINING）。（250 后面的连字符表示这是一条针对某条命令的多行响应；这一点将在本章后面的“SMTP 多行文本响应”一节中讨论。）

Once the HELO or EHLO command has been sent and the receiving device has responded, the session is initiated. Further commands can be sent by the sending SMTP server to the responding server. These usually take the form of email message transfer transactions using the process described in the upcoming “SMTP Mail Transaction Process” section, and other command/reply exchanges as needed.

> 一旦发送了 HELO 或 EHLO 命令并且接收设备作出了响应，会话便正式建立。发送方 SMTP 服务器可以继续向响应服务器发送后续命令。这些命令通常采用电子邮件传输事务的形式，遵循接下来“SMTP 邮件事务处理过程”一节中描述的流程，以及其他按需进行的命令/响应交互。

### Connection Termination / 连接终止

When the sending device is finished sending all the email it has to transfer to the receiving device, and it has completed all its other activities, it terminates the session by issuing the QUIT command. This normally results in a 221 “goodbye” message from the SMTP receiver, which says something like “closing transmission channel.” The TCP connection is then terminated.

> 当发送设备完成向接收设备传输所有待发邮件并结束其他所有活动后，它会通过发出 QUIT 命令来终止会话。SMTP 接收方通常会回复一条 221“再见”消息，内容大致为“closing transmission channel（正在关闭传输信道）”。随后，TCP 连接被终止。

> **[Key Concept / 核心概念]** An SMTP session consists of three basic phases. The session is first established through the creation of a TCP connection and the exchange of identity information between the SMTP sender and receiver using the HELO command. Once established, mail transactions can be performed. When the SMTP sender is finished with the session, it terminates it using the QUIT command. If SMTP extensions are supported, the SMTP sender uses the EHLO (extended hello) command instead of HELO, and the SMTP receiver replies with a list of extensions it will allow the SMTP sender to use.
>
> 一个 SMTP 会话包含三个基本阶段。首先，通过建立 TCP 连接并使用 HELO 命令在 SMTP 发送方和接收方之间交换身份信息来建立会话。会话建立后，即可执行邮件事务。当 SMTP 发送方结束本次会话时，它使用 QUIT 命令来终止会话。如果支持 SMTP 扩展，SMTP 发送方会使用 EHLO（扩展问候）命令代替 HELO，SMTP 接收方则会回复一份允许发送方使用的扩展列表。

A server may also terminate prematurely in special cases. If it is given a local command to shut down (for example, due to imminent rebooting of the hardware server on which it is running), it may respond to any routine command with a 421 response (“Service not available, closing transmission channel”). A server is not supposed to terminate a session simply due to receipt of an invalid command, however; this should happen only in special cases where session termination cannot be avoided.

> 在特殊情况下，服务器也可能提前终止会话。如果它收到了本地关机命令（例如，由于其所在的硬件服务器即将重启），它可能会对任何常规命令都回复 421 响应（“服务不可用，正在关闭传输信道”）。不过，服务器不应仅因收到一条无效命令就终止会话；提前终止会话只应发生在无法避免的特殊情况下。

## SMTP Mail Transaction Process / SMTP 邮件事务处理过程

As described in the previous section, the delivery of an email message begins with the establishment of an SMTP session between the devices sending and receiving the message. The SMTP sender initiates a TCP connection to the SMTP receiver and then sends a HELO or an EHLO command, to which the receiver responds. Assuming no problems ensue, the session is then established and ready for actual email message transactions.

> 如上一节所述，电子邮件的投递始于发送方与接收方设备之间建立 SMTP 会话。SMTP 发送方向 SMTP 接收方发起 TCP 连接，然后发送 HELO 或 EHLO 命令，接收方对此作出响应。假定没有出现问题，会话即告建立，并准备就绪以执行实际的电子邮件事务。

### Overview of SMTP Mail Transaction / SMTP 邮件事务概述

The SMTP mail transaction process itself consists of three steps:

> SMTP 邮件事务处理过程本身包含三个步骤：

1. Transaction Initiation and Sender Identification The SMTP sender tells the SMTP receiver that it wants to start sending a message and gives the receiver the email address of the message’s originator.

> 1. 事务启动与发件人标识（Transaction Initiation and Sender Identification）：SMTP 发送方告知 SMTP 接收方它打算开始发送一封邮件，并向接收方提供该邮件发起人的电子邮件地址。

2. Recipient Identification The sender tells the receiver the email address(es) of the intended recipients of the message.

> 2. 收件人标识（Recipient Identification）：发送方告知接收方该邮件目标收件人的电子邮件地址（可以是一个或多个）。

3. Mail Transfer The sender transfers the email message to the receiver. This is a complete email message meeting the RFC 822 specification (which may be in MIME format as well).

> 3. 邮件传输（Mail Transfer）：发送方将电子邮件报文传输给接收方。这是一封符合 RFC 822 规范的完整电子邮件（也可能采用 MIME 格式）。

That’s it! So you can see that the word Simple in Simple Mail Transfer Protocol definitely has at least some merit. In fact, one question that sometimes comes up when examining SMTP is “Why couldn’t this process be even simpler?” The first two steps identify the sender of the email and the intended recipient(s). But all of this information is already contained in headers in the message itself. Why doesn’t SMTP just read that information from the message, which would make the mail transaction a one-step process?

> 就这么简单！由此可见，“简单邮件传输协议”中的“简单”一词确实并非浪得虚名。事实上，在研究 SMTP 时有时会产生这样一个疑问：“这个过程为什么不能更简单一些呢？”前两个步骤用于标识邮件的发件人和预期收件人，但这些信息本身就已经包含在邮件首部里了。为什么 SMTP 不直接从邮件中读取这些信息，把邮件事务简化为一个步骤呢？

The explanation isn’t specifically addressed in the SMTP standards, but I believe there are several reasons for this:

> SMTP 标准并没有专门解释这一设计，但我认为主要有以下几个原因：

- Specifying the sender and recipients separately is more efficient, as it gives the SMTP receiver the information it needs up front before the message itself is transmitted. In fact, the SMTP receiver can decide whether or not to accept the message based on the source and destination email addresses.

> - 单独指定发件人和收件人效率更高，因为这让 SMTP 接收方在邮件本身开始传输之前就能提前获得所需信息。实际上，SMTP 接收方完全可以根据源地址和目的地址来决定是否接受这封邮件。

- Having this information specified separately gives greater control on how email is distributed. For example, an email message may be addressed to two recipients, but they may be on totally different systems; the SMTP sender might wish to deliver the mail using two separate SMTP sessions to two different SMTP receivers.

> - 单独指定这些信息能够对邮件的分发方式提供更强的控制力。例如，一封邮件可能寄给两位收件人，但他们位于完全不同的系统中；SMTP 发送方可能希望通过两个独立的 SMTP 会话，分别将邮件投递给两台不同的 SMTP 接收方服务器。

- In a similar vein, there is the matter of delivering blind carbon copies. Someone who is BCC’ed a message must receive it without being mentioned in the message itself.

> - 出于类似的考虑，还有密件抄送（BCC）的投递问题。被密件抄送的人必须收到该邮件，同时不能在邮件正文或首部本身中提及他的地址。

- Having this information separate makes implementing security on SMTP much easier.

> - 将这些信息独立出来，使得在 SMTP 上实现安全机制变得更加容易。

For these reasons, SMTP draws a distinction between the message itself, which it calls the content, and the sender and recipient identification, which it calls the envelope. This is consistent with our running analogy between regular mail and email. Just as the postal service delivers a piece of mail using only the information written on the envelope, SMTP delivers email using the envelope information, not the content of the message. It’s not quite the case that the SMTP server doesn’t look at the message itself, just that this is not the information it uses to manage delivery.

> 出于这些原因，SMTP 将邮件本身称为“内容（content）”，并将发件人与收件人的标识信息称为“信封（envelope）”，二者加以区分。这与我们一直在用的普通信件和电子邮件的类比高度一致：正如邮政系统只依据信封上书写的信息来投递信件一样，SMTP 也是依据信封信息而非邮件内容来投递电子邮件的。这倒不是说 SMTP 服务器完全不看邮件本身，只是它不依赖邮件内容来管理投递过程。

> **[Note / 说明]** It is possible for the sender of a message to generate envelope information based on the contents of the message, but this is somewhat external to SMTP itself. It is described in the standard, but caution is urged in exactly how this is implemented.
>
> 邮件发送方有可能根据邮件内容来生成信封信息，但这在某种程度上超出了 SMTP 本身的范畴。标准中对此有所提及，但提醒在具体实现时必须格外谨慎。

### SMTP Mail Transaction Details / SMTP 邮件事务详情

Let’s take a more detailed look at the SMTP mail transaction process, using as aids the process diagram in Figure 77-2 and the sample transaction of Listing 77-1 (which has commands highlighted in bold and replies in italics).

> 下面让我们借助图 77-2 的流程图和清单 77-1 的事务示例（其中命令以粗体突出显示，响应以斜体显示），更详细地考察 SMTP 邮件事务处理过程。

```text
MAIL FROM:<joe@someplace.org>
250 <joe@someplace.org> . . . Sender ok
RCPT TO:<jane@somewhereelse.com>
250 <jane@somewhereelse.com> . . . Recipient ok
DATA
354 Enter mail, end with "." on a line by itself
From: Joe Sender <joe@someplace.org>
To: Jane Receiver <jane@somewhereelse.com>
Date: Sun, 1 Jun 2003 14:17:31 —0800
Subject: Lunch tomorrow
Hey Jane,
It's my turn for lunch tomorrow. I was thinking we could
[rest of message]
Hope you are free. Send me a reply back when you get a chance.
Joe.
.
250 OK
```

*Listing 77-1: Example of an SMTP mail transaction*

> *清单 77-1：SMTP 邮件事务示例*

![Figure 77-2: SMTP mail transaction process / 图 77-2：SMTP 邮件事务处理过程](images/fig_77_2.png)

*Figure 77-2: SMTP mail transaction process Once an SMTP session is established between a sender and receiver, each mail transaction consists of a set of three command/reply sequences. The sender is first identified using the MAIL command and the recipients are specified using one or more RCPT commands. The actual mail message is then transferred using the DATA command, which involves a preliminary reply before the actual message is sent and a completion reply when it has been fully received.*

> *图 77-2：SMTP 邮件事务处理过程。在发送方和接收方之间建立 SMTP 会话后，每项邮件事务都由三组命令/响应序列组成。首先使用 MAIL 命令标识发件人，然后使用一条或多条 RCPT 命令指定收件人。接着使用 DATA 命令传输实际的邮件报文，该命令在发送实际邮件之前会收到一条初步响应，在邮件完全接收后则会收到一条完成响应。*

The first two steps in the mail transaction are responsible for providing the receiving SMTP server with the envelope information just discussed. The transaction begins by the SMTP sender issuing a MAIL command. This serves to inform the receiver that a new transaction is commencing and also to tell it the from information on the envelope. Here’s an example:

> 邮件事务的前两个步骤负责向接收方 SMTP 服务器提供刚才讨论过的信封信息。事务始于 SMTP 发送方发出 MAIL 命令。这既通知接收方一项新事务即将开始，也告知对方信封上的发件人（From）信息。示例如下：

```text
MAIL FROM:<joe@someplace.org>
```

The email address of the originator is always enclosed in angle brackets (`<` and `>`). The SMTP receiver acknowledges the command with a 250 (“OK”) reply message, sometimes sending back the address as a confirmation. Here’s an example:

> 邮件发起人的电子邮件地址总是用尖括号（`<` 和 `>`）括起来。SMTP 接收方会以 250（“OK”）响应消息确认该命令，有时还会把该地址回显回来以作确认。示例如下：

```text
250 <joe@someplace.org> . . . Sender ok
```

Next, the SMTP sender uses RCPT commands to specify the intended recipients of the email that is being sent. Each RCPT line can contain only one recipient, so if multiple recipients are indicated, two or more RCPT commands must be issued. Each one normally specifies an email address, but if relaying is being used, the command may contain routing information as well. (As described earlier in the “SMTP Communication and Message Transport Methods” section, this is not as commonly done as it was in the past.) Here’s an example:

> 接下来，SMTP 发送方使用 RCPT 命令来指定当前正在发送的电子邮件的预期收件人。每行 RCPT 只能包含一个收件人，因此如果有多个收件人，就必须发出两条或多条 RCPT 命令。每条命令通常指定一个电子邮件地址，但如果使用了中继，命令中也可能包含路由信息（如本章前面“SMTP 通信与邮件传输方式”一节所述，这种做法如今已不如过去常见）。示例如下：

```text
RCPT TO:<jane@somewhereelse.com>
```

Assuming the server accepts the email, it will give a 250 “OK” reply again, like so:

> 假设服务器接受这封邮件，它会再次返回 250 “OK” 响应，如下所示：

```text
250 <jane@somewhereelse.com> . . . Recipient ok
```

The SMTP sender then issues the DATA command, which tells the SMTP receiver that the message is coming:

> 随后，SMTP 发送方发出 DATA 命令，通知 SMTP 接收方邮件正文即将到来：

```text
DATA
```

The SMTP receiver responds with a 354 “intermediate” reply message, such as this:

> SMTP 接收方会回复一条 354 “中间”响应消息，例如：

```text
354 Enter mail, end with "." on a line by itself
```

The SMTP sender then sends the email message, one line at a time, with a single dot (`.`) on a line to terminate it. The server confirms the receipt of the message with another 250 “OK” reply, and the transaction is finished.

> 接着，SMTP 发送方逐行发送电子邮件报文，并在最后单独发送一个包含单个句点（`.`）的行来标识结束。服务器再以另一条 250 “OK” 响应确认收到报文，整项事务就此完成。

> **[Key Concept / 核心概念]** After an SMTP session is established, email messages are sent using the SMTP mail transaction process. The SMTP sender starts the transaction by identifying the sender of the email and then specifying one or more recipients. The email message itself is then transmitted to the SMTP receiver. Each email to be sent is a separate transaction.
>
> 在建立 SMTP 会话之后，电子邮件通过 SMTP 邮件事务处理过程进行发送。SMTP 发送方首先标识发件人，接着指定一个或多个收件人，随后将邮件报文自身传输给 SMTP 接收方。每一封待发送的邮件都是一项独立的事务。

While this indeed is quite simple, notice that I have shown an email transfer from a sender to one recipient, one in which there were no problems or complications in the transaction. Due either to command syntax or server issues, it is possible for various types of errors to occur at different stages of the process, which may result in the transaction failing. As you’ll see shortly, security concerns may come also into play, leading to restrictions in what transactions a server may allow.

> 虽然这一过程确实相当简单，但请注意，我上面展示的是一位发件人向一位收件人发送邮件、且事务过程中未出现任何问题或复杂情况的理想场景。无论是由于命令语法错误还是服务器故障，在流程的不同阶段都可能出现各种类型的错误，从而导致事务失败。正如你很快就会看到的，安全考量也可能介入其中，导致服务器对允许执行的事务施加限制。

## SMTP Special Features, Capabilities, and Extensions / SMTP 特殊特性、功能与扩展

The primary job of the SMTP is to implement the TCP/IP email delivery system. Whenever the user of an SMTP server gives it an email message addressed to a remote mailbox, the server will attempt to transfer it to the appropriate destination server, using the SMTP mail transaction process. Many billions of such transfers are performed every day on the Internet, allowing email to reach its destination quickly anywhere around the world.

> SMTP 的首要任务是实现 TCP/IP 电子邮件投递系统。每当某台 SMTP 服务器的用户向其提交一封发往远程邮箱的电子邮件时，该服务器都会尝试通过 SMTP 邮件事务处理过程将邮件传输给相应的目标服务器。互联网上每天都在执行着数十亿次这样的传输，使电子邮件能够迅速抵达世界各地的目的地。

### SMTP Special Features and Capabilities / SMTP 特殊特性与功能

In addition to this basic transfer mechanism, SMTP includes a number of other features and capabilities. These allow SMTP to support special requirements and auxiliary needs of the mail system, as described in detail in RFC 2821. It would take many pages to describe them all in detail, so I will provide a quick summary of the more important ones here so you know a bit about them.

> 除了上述基本的传输机制外，SMTP 还包含许多其他特性与功能。正如 RFC 2821 中详细描述的那样，这些功能使 SMTP 能够满足邮件系统的特殊需求及辅助需求。如果逐一详述将耗费大量篇幅，因此我在这里对其中较为重要的一些特性作一简要汇总，以便你有所了解。

The following are some of SMTP’s special features:

> 以下是 SMTP 的部分特殊特性：

**Mail Relaying** As discussed in the “SMTP Communication and Message Transport Methods” section earlier in this chapter, the protocol was once widely used in a relaying mode, where email was routed from one SMTP server to another to reach its destination. Today, the more efficient, normal method of email transfer on the Internet is directly from the sender’s SMTP server to the recipient’s server, using DNS MX records to determine the recipient SMTP server address. SMTP still includes the ability to relay mail from one server to another, provided certain conditions are met. Note that many servers won’t relay mail because this feature has been abused for spamming and malicious hacking.

> **邮件中继（Mail Relaying）**：正如本章前面“SMTP 通信与邮件传输方式”一节所讨论的，该协议过去曾广泛采用中继模式，邮件被从一台 SMTP 服务器路由到另一台服务器以抵达目的地。如今，互联网上更高效、常规的邮件传输方式是利用 DNS MX 记录确定收件方 SMTP 服务器地址后，直接从发件方 SMTP 服务器传给收件方服务器。只要满足特定条件，SMTP 依然具备在服务器之间中继邮件的能力。不过请注意，由于这一功能曾被滥用于发送垃圾邮件和恶意攻击，许多服务器已禁止中继邮件。

**Mail Forwarding** Under certain conditions, an SMTP server may agree to accept email for a remote mailbox and forward it to the appropriate destination. This sounds similar to relaying but is used in a different way. A common example is when users change their email address. For example, if you have worked at XYZ Industries for years and then retire, the company may no longer wish to let you receive email at the company’s SMTP server. As a courtesy, however, they may forward email sent to you there, so that you receive it at your new company.

> **邮件转发（Mail Forwarding）**：在特定条件下，SMTP 服务器可能会同意接收发往某个远程邮箱的邮件，并将其转发至合适的目的地。这听起来与中继相似，但用途不同。一个常见例子是用户更换了电子邮件地址。比如，你在 XYZ 工业公司工作多年后退休，公司可能不再希望你继续在其 SMTP 服务器上接收邮件；但出于礼貌，他们可能会将发往你原地址的邮件转发出去，使你能在新公司收到这些邮件。

**Mail Gatewaying** Certain SMTP servers may be configured as email gateways. These devices translate TCP/IP email into a form suitable for another email system, and vice versa. Gatewaying is a complex topic because email systems can be so different. One of the more important problems is the inconsistency of addressing methods of different email systems.

> **邮件网关（Mail Gatewaying）**：某些 SMTP 服务器可被配置为电子邮件网关。这类设备负责将 TCP/IP 电子邮件转换为适用于另一种邮件系统的格式，反之亦然。由于不同电子邮件系统之间的差异可能非常大，网关转发是一个复杂的话题；其中比较突出的一个问题就是不同邮件系统寻址方式的不一致。

**Address Debugging** SMTP includes a VRFY (verify) command that can be used to check the validity of an email address without actually sending mail to it.

> **地址调试（Address Debugging）**：SMTP 包含一条 VRFY（verify，验证）命令，可在不实际发送邮件的情况下用于检查电子邮件地址的有效性。

**Mailing List Expansion** The SMTP command EXPN (expand) can be used to determine the individual email addresses associated with a mailing list. (Note, however, that this has nothing directly to do with mailing list software like Majordomo.)

> **邮件列表展开（Mailing List Expansion）**：SMTP 的 EXPN（expand，展开）命令可用于获取与某个邮件列表关联的各个独立电子邮件地址（但请注意，这与 Majordomo 等邮件列表软件没有直接关系）。

**Turning** The original SMTP included a command that allows the SMTP sender and SMTP receiver to change roles. This could be used to allow SMTP Server A to send email to Server B, and then have Server B send email it has queued for Server A in the same session. In practice, this capability was not widely used for a variety of reasons, including security considerations. It is now officially not recommended but may still be implemented in some SMTP software.

> **角色互换（Turning）**：最初的 SMTP 包含一条允许 SMTP 发送方和 SMTP 接收方互换角色的命令。借助它，SMTP 服务器 A 可以在向服务器 B 发送完邮件后，让服务器 B 在同一个会话中将队列中发往服务器 A 的邮件回传过来。在实践中，出于安全考量等多种原因，这一功能并未得到广泛使用。它如今已正式不再推荐使用，但部分 SMTP 软件中可能仍有实现。

These are just a few of the features that are mentioned in the SMTP standards. In addition, developers of a particular type of SMTP server software may give it other features as well. The HELP command is one way of determining what commands are supported by a particular SMTP server.

> 以上只是 SMTP 标准中提到的部分特性。此外，特定 SMTP 服务器软件的开发者还可能为其添加其他功能。HELP 命令是了解某台特定 SMTP 服务器支持哪些命令的一种途径。

SMTP servers also must perform a great deal of background processing that doesn’t get a great deal of attention. This includes managing connections, checking for errors in commands and email messages, and reacting accordingly. They must also be on the lookout for problem conditions, such as looping that may result in an email message being passed back and forth between two SMTP servers, each thinking the other is the intended recipient. In the event of an initial failure to deliver mail, an SMTP server is also required to retry communication periodically with the destination device and return a failure message to the sender if it cannot deliver the message after a certain period of time. RFC 2821 contains more details.

> SMTP 服务器还必须执行大量往往不引人注目的后台处理工作，包括管理连接、检查命令与邮件报文中的错误并作出相应反应。它们还必须警惕各种异常状况，例如邮件在两台 SMTP 服务器之间来回传递的循环（looping）现象——此时双方都误以为对方才是目标收件人。在初次投递邮件失败的情况下，SMTP 服务器还必须定期重试与目标设备通信，若在一定时间后仍无法投递成功，则向发件人退回一条投递失败通知。RFC 2821 中对此有更详尽的说明。

### SMTP Extensions / SMTP 扩展

As discussed earlier in this chapter, during the 1990s, many extensions to the basic operation of SMTP were defined. These are enabled when two SMTP servers supporting the extension set up a session using the EHLO command and appropriate extension response codes. Table 77-1 summarizes some of the more interesting SMTP extensions that have been defined and gives the RFC number where each is described. You can find the full current set of SMTP extensions at http://www.iana.org/assignments/mail-parameters.

> 如本章前文所述，在 20 世纪 90 年代，人们为 SMTP 的基本运行机制定义了许多扩展。当两台支持相应扩展的 SMTP 服务器使用 EHLO 命令及对应的扩展响应码建立会话时，这些扩展即被启用。表 77-1 总结了一些已定义的较受关注的 SMTP 扩展，并列出了各自对应的 RFC 编号。你可以在 http://www.iana.org/assignments/mail-parameters 处查阅当前完整的 SMTP 扩展列表。

![Table 77-1: SMTP Extensions / 表 77-1：SMTP 扩展](images/table_77_1.png)

> **[Note / 说明]** Certain commands in the basic SMTP description that are considered optional are also sometimes considered extensions, such as the EXPN and HELP commands; I have not listed these here, since they are not true SMTP extensions.
>
> 基本 SMTP 描述中某些被视为可选的命令（如 EXPN 和 HELP 命令）有时也会被视作扩展；由于它们并非真正意义上的 SMTP 扩展，我没有将它们列在此处。

## SMTP Security Issues / SMTP 安全问题

When it comes to security and SMTP, the theme is a common one in TCP/IP: A lack of security in how the protocol is implemented, because it was developed when the Internet was just a small group of machines controlled by individuals who mostly knew and trusted each other or who were able to use physical security. Developers never imagined TCP/IP being used by millions of anonymous average Joes around the world, which necessitates far more attention to security than a small research internetwork like the ARPAnet.

> 谈到安全性与 SMTP，遇到的又是 TCP/IP 领域的一个老生常谈的问题：协议实现本身缺乏安全机制。这是因为 SMTP 诞生于互联网还只是由少数机器组成的年代，当时控制这些机器的人彼此大多相识并互相信任，或者能够依赖物理安全措施。开发者从未设想过 TCP/IP 会被全球数以百万计的匿名普通人使用，而这显然需要比 ARPAnet 那样的小型研究互联网络高得多的安全重视程度。

With SMTP, security matters are, if anything, worse than they are with some of the other protocols. Not only does SMTP not have any real security mechanism, the original relaying model of SMTP communication is entirely designed around the idea of cooperation and trust among servers. Since most SMTP servers would be asked to handle a certain number of intermediate transfers, each server was required to accept mail from any originator to be delivered to any destination.

> 就 SMTP 而言，安全问题相比其他一些协议甚至有过之而无不及。SMTP 不仅没有任何真正的安全机制，其最初的中继通信模型还完全建立在服务器之间相互协作与信任的假设之上。由于大多数 SMTP 服务器都会被要求承担一定数量的中间转发任务，每台服务器都被要求接受来自任意发起人、发往任意目的地的邮件。

The basic assumption in this model is that users of SMTP servers would all be well behaved and not abuse the system by flooding intermediate servers with a lot of mail to be delivered or sending bogus messages to cause problems. This all changed as the Internet exploded in popularity in the 1990s. Con artists, malicious hackers, and disreputable salespeople discovered that email could be used for free delivery of messages simply by submitting them to an SMTP server for delivery. The result was overloaded servers, primarily due to the sending of large quantities of unwanted email, which Internet users commonly call spam.

> 这一模型的基本前提是，SMTP 服务器的用户都会遵守规范，不会向中间服务器灌入大量待投递邮件或发送伪造报文来制造麻烦。然而在 20 世纪 90 年代互联网爆炸式普及之后，这一切都改变了。骗子、恶意黑客以及声名狼藉的推销员发现，只要把邮件提交给 SMTP 服务器，就能免费投递信息。结果导致服务器不堪重负，其主要原因就是大量发送的不请自来的电子邮件，即互联网用户俗称的“垃圾邮件（spam）”。

> **[Note / 说明]** The term spam, in this context, has nothing directly to do with the Hormel processed meat product. Its use in reference to massive amounts of email comes from a Monty Python comedy sketch in which that word is repeated in phrases over and over again.
>
> 在此语境下，“spam”一词与荷美尔（Hormel）公司生产的午餐肉罐头没有直接关系。它之所以被用来指代铺天盖地的电子邮件，源自英国喜剧团体“巨蟒剧团（Monty Python）”的一个小品——在那个小品中，这个词在台词里被没完没了地重复。

It is actually very easy to impersonate an SMTP server. You can use the Telnet Protocol to connect directly to an SMTP server on port 25. SMTP commands are all sent as text, and so are SMTP replies, so you can have a conversation with a server, and even manually perform a mail transaction. This is useful for debugging, but it also makes abuse of a wide-open SMTP server trivially easy. Since spammers often don’t want to be identified, they employ spoofing techniques to make it more difficult to identify them, so resolving these problems is even more difficult.

> 实际上，冒充 SMTP 客户端/服务器非常简单。你可以直接用 Telnet 协议连接到 SMTP 服务器的 25 端口。由于 SMTP 命令和响应全都是纯文本，你可以直接与服务器对话，甚至手动执行一次邮件事务。这对调试很有用，但也让滥用完全开放的 SMTP 服务器变得轻而易举。再加上垃圾邮件发送者通常不想暴露身份，他们会使用欺骗（spoofing）技术增加追踪难度，从而使这些问题更加棘手。

Despite this obvious dilemma, efforts to implement a general security mechanism in SMTP have been resisted for two main reasons. First, there is no foolproof way to retrofit a new security mechanism onto something as widely used as SMTP without creating incompatibilities between newer and older systems. Second, many administrators were reluctant to do away completely with the general notion of cooperation among sites that has helped make the Internet so successful.

> 尽管面临着如此明显的困境，但在 SMTP 中引入通用安全机制的努力还是遭到了抵制，主要原因有二：第一，对于 SMTP 这样使用如此广泛的协议，没有万无一失的方法能够在不造成新旧系统不兼容的前提下为其事后补装新的安全机制；第二，许多管理员不愿彻底抛弃站点之间普遍协作的理念——正是这种理念帮助互联网取得了今日的成功。

Still, something had to be done. The compromise was for system administrators to tighten up their SMTP servers through the imposition of both technical and policy changes. Naturally, these vary from one organization to another. Some of the more common SMTP security provisions include the following:

> 不过，总归得采取一些措施。折衷方案是由系统管理员通过实施技术和策略层面的变更来收紧其 SMTP 服务器。当然，各组织的做法不尽相同。较为常见的 SMTP 安全措施包括以下几种：

- Checking the IP address of a device attempting connection and refusing even to start an SMTP session unless it is in a list of authorized client devices.

> - 检查尝试建立连接的设备的 IP 地址，除非该地址位于已授权客户设备列表中，否则直接拒绝开启 SMTP 会话。

- Restricting certain commands or features, such as email relaying, to authorized users or client servers. This is sometimes done by requiring authentication via the SMTP extension AUTH before the command will be accepted.

> - 将某些命令或功能（例如邮件中继）限制为仅允许授权用户或客户服务器使用。有时会要求在命令被接受之前，先通过 SMTP 扩展 AUTH 进行身份验证。

- Limiting the use of commands such as EXPN to prevent unauthorized users from determining the email addresses of users on mailing lists.

> - 限制 EXPN 等命令的使用，防止未授权用户获知邮件列表中的用户电子邮件地址。

- Checking the validity of envelope information before accepting a message for delivery. Some servers will first verify that the originator’s email address is valid before agreeing to accept the MAIL command. Many will check the recipient’s address and refuse the message if delivery is not to a local mailbox. Others use even more advanced techniques.

> - 在接受邮件进行投递之前检查信封信息的有效性。某些服务器会先验证发起人的电子邮件地址是否有效，再同意接受 MAIL 命令。许多服务器会检查收件人地址，如果投递目标并非本地邮箱就拒绝接收该邮件。还有一些服务器采用更为先进的技术。

- Limiting the size of email messages that may be sent or the number that may be sent in a given period of time.

> - 限制可发送电子邮件的大小，或限制在给定时间段内允许发送的邮件数量。

- Logging all access to the server to keep records of server use and check for abuse.

> - 记录对服务器的所有访问日志，以留存服务器使用记录并排查滥用行为。

Because of all the abuse in recent years, you will find that most SMTP servers implement these or other features, even though most of those features are not formally defined by the SMTP standards. Rather, they are enhancements built into individual SMTP server software packages.

> 由于近年来滥用现象猖獗，你会发现大多数 SMTP 服务器都实现了上述或其他安全功能，尽管其中大多数特性并未由 SMTP 标准正式定义，而是各家 SMTP 服务器软件包内置的增强功能。

SMTP was designed during an era in which Internet security was not much of an issue; as a result, the base protocol includes no security mechanism at all. Since email is so often abused today, most modern SMTP servers incorporate one or more security features to avoid problems.

> SMTP 设计于互联网安全问题尚不突出的时代，因此其基础协议完全不包含任何安全机制。由于如今电子邮件经常遭到滥用，绝大多数现代 SMTP 服务器都会集成一项或多项安全特性以防范问题。

Some of these measures can actually be quite sophisticated. For example, the SMTP server run by pair Networks, the great web-hosting company I have used for years, uses POP-before-SMTP authentication. This means that before the server will accept outgoing mail from the user via SMTP, the user must first log in to check incoming mail using the Post Office Protocol (POP). Since POP includes authentication, a successful POP login tells the server the user is authorized. This “flips a switch” in the server that allows the user to access the SMTP service after that login for a limited period of time. If this seems convoluted, then you’re starting to get an idea of the hassle that spammers and malicious hackers have created for ISPs today.

> 其中某些措施其实相当精巧复杂。例如，我多年来一直使用的优秀虚拟主机服务商 pair Networks 所运行的 SMTP 服务器，就采用了“先 POP 后 SMTP（POP-before-SMTP）”的身份验证方式。这意味着，在服务器接受用户通过 SMTP 发出的外发邮件之前，用户必须先使用邮局协议（POP）登录并检查收件箱。由于 POP 本身包含身份验证，一次成功的 POP 登录就会告知服务器该用户是经过授权的。这相当于在服务器中“拨动了一个开关”，允许用户在登录后的有限时间段内访问 SMTP 服务。如果这听起来很绕弯子，那你就开始体会到如今的垃圾邮件发送者和恶意黑客给 ISP 制造了多少麻烦。

It’s also worth noting that SMTP does not include any mechanism for encryption to ensure the privacy of email transmissions. Users requiring security to control who sees their messages must use a separate encryption scheme to encode the body of the message prior to submission.

> 另外值得注意的是，SMTP 不包含任何用于确保电子邮件传输私密性的加密机制。需要通过安全手段控制邮件可见范围的用户，必须在提交邮件之前使用独立的加密方案对邮件正文进行编码加密。

## SMTP Commands / SMTP 命令

Early TCP/IP email mechanisms were developed by borrowing techniques and elements from existing application protocols, especially Telnet and FTP. SMTP is an independent protocol, but its heritage can still be seen clearly in a few areas. One of the more obvious of these is in the method by which commands are issued by an SMTP sender and replies returned by an SMTP receiver.

> 早期的 TCP/IP 电子邮件机制是通过借鉴现有应用层协议（尤其是 Telnet 和 FTP）的技术与元素发展而来的。SMTP 虽然是一个独立的协议，但它在几个方面依然清晰地留有其渊源的印记。其中较为明显的一点，就是 SMTP 发送方发出命令以及 SMTP 接收方返回响应的方式。

Like FTP, all SMTP commands are sent as plain ASCII text over the TCP connection established between the client and server in an SMTP connection. These commands must end with the two-character CRLF sequence that normally terminates ASCII text as required for the Telnet Network Virtual Terminal (NVT; see Chapter 87). In fact, you can check the function of an SMTP server and even issue commands to it yourself simply by using Telnet to connect to it on port 25.

> 与 FTP 类似，所有 SMTP 命令都作为纯 ASCII 文本，通过 SMTP 会话中客户端与服务器之间建立的 TCP 连接发送。这些命令必须以两字符的 CRLF 序列结尾——这也是 Telnet 网络虚拟终端（NVT，见第 87 章）所要求的常规 ASCII 文本行结束符。实际上，你只需用 Telnet 连接到 SMTP 服务器的 25 端口，就可以检查它的功能，甚至亲自向它发送命令。

All SMTP commands are specified using a four-letter command code. Some commands also either allow or require parameters to be specified. The basic syntax of a command is

> 所有 SMTP 命令都由一个四字母命令码指定。某些命令还允许或要求附带参数。命令的基本语法为：

```text
<command-code> <parameters>
```

When parameters are used, they follow the command code and are separated from it by one or more space characters. For example, the HELO and EHLO commands are specified with the command code, a space character, and then the domain name of the SMTP sender, as you saw earlier in the discussion of SMTP connection establishment.

> 当使用参数时，参数紧跟在命令码之后，并与之以一个或多个空格字符分隔。例如，正如你之前在 SMTP 连接建立的讨论中所看到的，HELO 和 EHLO 命令的格式就是命令码、一个空格字符，再加上 SMTP 发送方的域名。

Table 77-2 lists the commands currently used in modern SMTP in the order they are described in RFC 2821, with a brief description of each.

> 表 77-2 按照 RFC 2821 中的描述顺序列出了现代 SMTP 目前使用的命令，并对每条命令给出了简要说明。

![Table 77-2: SMTP Commands / 表 77-2：SMTP 命令](images/table_77_2.png)

![Table 77-2: SMTP Commands (continued) / 表 77-2：SMTP 命令（续）](images/table_77_2_cont.png)

Like FTP commands, SMTP commands are not case-sensitive.

> 与 FTP 命令一样，SMTP 命令不区分大小写。

> **[Key Concept / 核心概念]** The SMTP sender performs operations using a set of SMTP commands. Each command is identifies using a four-letter code. Since SMTP supports only a limited number of functions, it has a small command set.
>
> SMTP 发送方使用一组 SMTP 命令来执行各种操作。每条命令都由一个四字母代码标识。由于 SMTP 仅支持有限数量的功能，因此其命令集非常精简。

The commands in Table 77-2 are those most commonly used in SMTP today. Certain other commands were also originally defined in RFC 821 but have since become obsolete. These include the following:

> 表 77-2 中的命令是当今 SMTP 中最常用的命令。另有若干最初在 RFC 821 中定义的命令如今已被废弃，其中包括：

**SEND, SAML (Send and Mail), and SOML (Send or Mail)** RFC 821 defined a distinct mechanism for delivering mail directly to a user’s terminal as opposed to a mailbox, optionally in combination with conventional email delivery. These were rarely implemented and obsoleted in RFC 2821.

> **SEND、SAML（Send and Mail，发送并邮寄）和 SOML（Send or Mail，发送或邮寄）**：RFC 821 定义了一种将邮件直接投递到用户终端（而非邮箱）的独立机制，并可选择与常规电子邮件投递相结合。这些命令很少被实现，已在 RFC 2821 中被废弃。

**TURN** Reverses the role of the SMTP sender and receiver as described earlier in the SMTP special features discussion. This had a number of implementation and security issues and was removed from the standard in RFC 2821.

> **TURN**：正如前面讨论 SMTP 特殊特性时所述，用于反转 SMTP 发送方和接收方的角色。该命令存在不少实现与安全方面的问题，已在 RFC 2821 中从标准里移除。

Finally, note that certain SMTP extensions make changes to the basic SMTP command set. For example, the AUTH extension specifies a new command (also called AUTH) that specifies an authentication method the SMTP client wants to use. Other extensions define new parameters for existing commands. For example, the SIZE extension defines a SIZE parameter that can be added to a MAIL command to tell the SMTP receiver the size of the message to be transferred.

> 最后请注意，某些 SMTP 扩展会对基本的 SMTP 命令集做出改动。例如，AUTH 扩展定义了一条新命令（也叫 AUTH），用于指明 SMTP 客户端希望使用的身份验证方法。还有些扩展为现有命令定义了新参数，例如 SIZE 扩展就定义了一个可添加到 MAIL 命令中的 SIZE 参数，用来告知 SMTP 接收方待传输邮件的大小。

## SMTP Replies and Reply Codes / SMTP 响应与响应码

All SMTP protocol operations consist of the plain ASCII text SMTP commands you saw in Table 77-2, issued by the sender to the receiver. The receiver analyzes each command, carries out the instruction requested by the sender if possible, and then sends a reply to the sender. The reply serves several functions: confirming command receipt, indicating whether or not the command was accepted, and communicating the result of processing the command.

> 所有 SMTP 协议操作都由你在表 77-2 中看到的、由发送方发往接收方的纯 ASCII 文本 SMTP 命令组成。接收方会解析每条命令，在可能的情况下执行发送方请求的指令，然后向发送方发回一条响应。该响应具有多重作用：确认已收到命令、表明是否接受该命令，以及传达处理该命令的结果。

Just as SMTP commands are sent in a manner reminiscent of how FTP internal commands work, SMTP replies are formatted and interpreted in a way almost identical to that of FTP replies. As with FTP, the reply consists of not just a string of reply text, but a combination of reply text and a numerical reply code. And as with FTP, these reply codes use three digits to encode various information about the reply, with each digit having a particular significance. The reply code is really the key part of the reply, with the reply text being merely descriptive.

> 正如 SMTP 命令的发送方式让人联想到 FTP 内部命令的工作方式一样，SMTP 响应的格式与解释方式也几乎与 FTP 响应完全相同。和 FTP 一样，响应并不仅仅是一串响应文本，而是响应文本与数字响应码的组合。同样地，这些响应码使用三位数字来编码关于该响应的各类信息，且每一位数字都有其特定含义。响应码才是响应中真正的核心部分，而响应文本仅仅起到描述说明的作用。

> **[Note / 说明]** The discussion of FTP reply codes in Chapter 72 contains a thorough explanation of the benefits of using these structured numeric reply codes.
>
> 第 72 章关于 FTP 响应码的讨论详尽解释了使用这种结构化数字响应码所带来的诸多好处。

### Reply Code Structure and Digit Interpretation / 响应码结构与各位数字含义

SMTP reply codes can be considered to be of the form xyz, where x is the first digit, y is the second, and z is the third.

> SMTP 响应码可以看作 xyz 的形式，其中 x 是第一位数字，y 是第二位数字，z 是第三位数字。

The first reply code digit (x) indicates the success or failure of the command in general terms, whether a successful command is complete or incomplete, and whether an unsuccessful command should be tried again or not. This particular digit is interpreted in exactly the same way as it is in FTP, as shown in Table 77-3.

> 第一位响应码数字（x）从总体上指示命令是成功还是失败、成功的命令是已完成还是尚未完成，以及失败的命令是否应当重试。这一位数字的解释方式与 FTP 完全一致，如表 77-3 所示。

![Table 77-3: SMTP Reply Code Format: First Digit Interpretation / 表 77-3：SMTP 响应码格式：第一位数字的含义](images/table_77_3.png)

![Table 77-3: SMTP Reply Code Format: First Digit Interpretation (continued) / 表 77-3：SMTP 响应码格式：第一位数字的含义（续）](images/table_77_3_cont.png)

The second reply code digit (y) is used to categorize messages into functional groups. This digit is used in the same general way as in FTP, but some of the functional groups are different in SMTP, as you can see in Table 77-4.

> 第二位响应码数字（y）用于将消息划分到不同的功能组中。这一位数字的总体用法与 FTP 相同，但正如你在表 77-4 中所见，SMTP 中的某些功能组与 FTP 有所不同。

![Table 77-4: SMTP Reply Code Format: Second Digit Interpretation / 表 77-4：SMTP 响应码格式：第二位数字的含义](images/table_77_4.png)

The third reply code digit (z) indicates a specific type of message within each of the functional groups described by the second digit. The third digit allows each functional group to have ten different reply codes for each reply type given by the first code digit (preliminary success, transient failure, and so on).

> 第三位响应码数字（z）用于指示由第二位数字所描述的各个功能组内的具体消息类型。这第三位数字允许每个功能组针对第一位数字给出的每种响应类型（初步成功、临时失败等）各自拥有十种不同的响应码。

Again, as in FTP, these x, y, and z digit meanings are combined to make specific reply codes. For example, the reply code 250 is a positive reply indicating command completion, related to the mail system. It is usually used to indicate that a requested mail command was completed successfully.

> 同样地，如同 FTP，x、y、z 这三位数字的含义组合起来构成了具体的响应码。例如，响应码 250 是一条表示命令已完成的肯定响应，且与邮件系统相关；它通常用于表示所请求的邮件命令已成功执行。

Table 77-5 contains a list of some of the more common SMTP reply codes taken from RFC 2821, in numerical order. For each, I have shown the typical reply text specified in the standard and provided additional descriptive information when needed.

> 表 77-5 按数字顺序整理了摘自 RFC 2821 的一些较为常见的 SMTP 响应码。针对每一个响应码，我都列出了标准中规定的典型响应文本，并在需要时补充了额外的说明信息。

As mentioned earlier, the actual text string for each reply code is implementation-specific. While the standard specifies dry response text such as “Requested action completed” for a 250 message, some servers will customize this code or even give different replies to different 250 messages, depending on the context.

> 如前所述，每个响应码所附带的实际文本字符串取决于具体实现。尽管标准为 250 消息规定了诸如“Requested action completed（请求的操作已完成）”之类略显枯燥的响应文本，但某些服务器会自定义这段文本，甚至根据上下文为不同的 250 消息返回不同的响应说明。

![Table 77-5: SMTP Reply Codes / 表 77-5：SMTP 响应码](images/table_77_5.png)

### SMTP Multiple-Line Text Replies / SMTP 多行文本响应

As in FTP, it is possible for an SMTP reply to contain more than one line of text. In this case, each line starts with the reply code, and all lines but the last have a hyphen between the reply code and the reply text to indicate that the reply continues. The last line has a space between the reply code and reply text, just like a single-line reply. See the “Connection Establishment Using SMTP Extensions” section earlier in this chapter for an example of a multiple-line response to an EHLO command.

> 与 FTP 一样，SMTP 响应也可能包含多行文本。在这种情况下，每一行都以响应码开头，并且除最后一行外的所有行都会在响应码与响应文本之间加一个连字符，以表明该响应尚未结束；而最后一行则在响应码与响应文本之间使用空格，就像单行响应那样。有关多行响应的示例，请参阅本章前面“使用 SMTP 扩展建立连接”一节中对 EHLO 命令的响应。

### Enhanced Status Code Replies / 增强状态码响应

When the ENHANCEDSTATUSCODES SMTP extension is enabled, this causes supplemental reply codes to be issued by the SMTP receiver in response to each command. These codes are similar in some respects to the standard reply codes; they also use three digits, but the digits are separated by periods. These enhanced codes provide more information about the results of operations, especially errors.

> 当启用 ENHANCEDSTATUSCODES SMTP 扩展时，SMTP 接收方会在响应每条命令时附带发出补充响应码。这些增强状态码在某些方面与标准响应码相似：它们同样由三位数字组成，不过数字之间以句点分隔。这些增强码能够提供有关操作结果（尤其是错误原因）的更多详细信息。

For example, if you try to issue a RCPT command specifying a remote mailbox on a server that does not support this feature, it will send back a 550 reply, which is a generic error meaning “requested action not taken: mailbox unavailable.” When enhanced status codes are active, the response will be 550 5.7.1, which is the more specific message “delivery not authorized, request refused.” A full description of these enhanced codes can be found in RFC 1893.

> 例如，如果你在一台不支持远程投递功能的服务器上尝试发出指定远程邮箱的 RCPT 命令，它会发回 550 响应，这是一个通用错误，意思是“未执行请求的操作：邮箱不可用”。而在启用增强状态码的情况下，返回的响应会是 `550 5.7.1`，对应的信息更加具体，即“未授权投递，请求被拒绝”。有关这些增强状态码的完整说明，请参阅 RFC 1893。

> **[Key Concept / 核心概念]** Each time the SMTP sender issues a command, it receives a reply from the SMTP receiver. SMTP replies are similar to FTP replies, using both a three-digit reply code and a descriptive text line. A special enhanced status codes SMTP extension is also defined; when enabled, this causes the SMTP receiver to return more detailed result information after processing a command.
>
> 每当 SMTP 发送方发出一条命令，它都会收到来自 SMTP 接收方的响应。SMTP 响应与 FTP 响应类似，同时包含一个三位数字响应码和一行描述性文本。标准中还定义了一个专门的增强状态码 SMTP 扩展；启用该扩展后，SMTP 接收方会在处理命令后返回更加详细的结果信息。

# Chapter 78: TCP/IP Electronic Mail Access and Retrieval Protocols and Methods / 第 78 章：TCP/IP 电子邮件访问与检索协议和方法

The Simple Mail Transfer Protocol (SMTP) is responsible for most of the process of sending an electronic mail (email) message from the originator to the recipient. SMTP’s job ends when the message has been successfully deposited into the recipient’s mailbox on his local SMTP server.

> 简单邮件传输协议（SMTP）负责将电子邮件（email）消息从发件人发送到收件人的大部分过程。当消息成功存入收件人本地 SMTP 服务器上的邮箱时，SMTP 的工作便告结束。

In some cases, this mailbox is the end of the message’s travels through cyberspace. More often, however, it is only a “rest stop”—the last step of the journey is for the message to be accessed and read by the user to whom it was sent. This may require that it be retrieved from the mailbox and transferred to another client machine. For a variety of reasons, SMTP is not used for theprocess of accessing a mailbox; instead, a special set of protocols and methods is designed specifically for email access and retrieval.

> 在某些情况下，这个邮箱就是消息在网络空间中旅程的终点。然而，更常见的情况是，它只是一个“驿站”——旅程的最后一步是由收件人访问并阅读该消息。这可能需要将消息从邮箱中检索出来，并传输到另一台客户端机器上。出于多种原因，SMTP 并不用于访问邮箱的过程；相反，人们专门为电子邮件访问与检索设计了一组特殊的协议和方法。

In this chapter, I describe some of the more common techniques used for TCP/IP email access and retrieval. I begin with an overview of the subject that describes in general the different paradigms used for email access and gives an overview of the protocols.

> 在本章中，我将介绍一些用于 TCP/IP 电子邮件访问与检索的常见技术。我首先对这一主题进行概述，从总体上介绍用于电子邮件访问的不同范式，并对相关协议进行概览。

I then describe the operation of the very popular Post Office Protocol (POP), focusing on version 3 (POP3). I look at the protocol in general terms, discussing its history, the various versions of the protocol, and the standards that define them. I describe POP3’s general operation and the communication between a client and server, concentrating on the three main states through which the session transitions. I then describe each of these states in sequence: the Authorization state, Transaction state, and Update state.

> 接着，我将介绍非常流行的邮局协议（POP）的工作原理，重点是版本 3（POP3）。我会从总体上审视该协议，讨论其历史、各个版本以及定义它们的标准。我将描述 POP3 的常规操作以及客户端与服务器之间的通信，重点关注会话依次转换的三个主要状态。然后，我将按顺序介绍这三个状态：授权状态（Authorization state）、事务状态（Transaction state）和更新状态（Update state）。

Following this, I discuss the other common mail access protocol: the Internet Message Access Protocol (IMAP). This includes a description of its benefits compared to the simpler POP3, a discussion of its operation, and a look at how client and server devices communicate, showing how the IMAP session moves through a series of four states.

> 在此之后，我将讨论另一种常见的邮件访问协议：互联网消息访问协议（IMAP）。内容包括介绍其相对于更简单的 POP3 的优势、讨论其工作原理，并分析客户端和服务器设备如何通信，展示 IMAP 会话如何经历一系列四个状态。

Finally, I conclude with a discussion of two alternative methods of email access and retrieval. The first I call direct server access, which describes several ways that mailboxes are accessed without the use of special remote-access protocols such as POP and IMAP. The second is email access using a web browser. This is the newest email access method and is growing in popularity every year.

> 最后，我将通过讨论两种替代性的电子邮件访问与检索方法作为总结。第一种我称之为直接服务器访问（direct server access），它描述了在不使用 POP 和 IMAP 等特殊远程访问协议的情况下访问邮箱的几种方式。第二种是使用 Web 浏览器访问电子邮件。这是最新的电子邮件访问方法，且其受欢迎程度逐年增长。

## TCP/IP Email Mailbox Access Model, Method, and Protocol Overview / TCP/IP 电子邮件邮箱访问模型、方法与协议概述

In an ideal world, every device on the Internet would run SMTP server software, and that one protocol would be sufficient to implement the entire TCP/IP email system. You would compose email on your machine, your SMTP software would send it to a recipient’s machine, and she would read it.

> 在理想世界中，互联网上的每台设备都会运行 SMTP 服务器软件，仅凭这一种协议就足以实现整个 TCP/IP 电子邮件系统。你在自己的机器上撰写电子邮件，你的 SMTP 软件将其发送到收件人的机器上，然后她就能阅读它。

Here in the real world, however, this is not possible in general terms. An SMTP server must be connected to the Internet and available around the clock to receive email sent at any time by any of the millions of other computers in the world. Most of us either cannot or do not want to run machines continuously connected to the Internet, nor do we want to configure and maintain potentially complex SMTP software. For these reasons, a complete email exchange normally involves not two devices but four: A message is composed on the sender’s client machine, and then transferred to the sender’s SMTP server, then to the recipient’s SMTP server, and finally to the recipient’s machine.

> 然而在现实世界中，这在一般情况下是不可能的。SMTP 服务器必须持续连接到互联网并全天候可用，以便随时接收世界上数百万台其他计算机中任何一台发来的电子邮件。我们大多数人要么无法、要么不愿意让机器持续连接互联网，也不愿意配置和维护可能非常复杂的 SMTP 软件。由于这些原因，一次完整的电子邮件交换通常涉及的不是两台设备，而是四台：消息在发件人的客户端机器上撰写，然后传输到发件人的 SMTP 服务器，再传输到收件人的 SMTP 服务器，最后传输到收件人的机器上。

The communication between SMTP servers is done with SMTP; so is the initial step of sending the email from the sender’s machine to the sender’s SMTP server. However, SMTP is not used for the last part of the process, which is accessing the recipient’s mailbox. Instead, specific mailbox access and retrieval protocols and methods were devised.

> SMTP 服务器之间的通信是通过 SMTP 完成的；从发件人机器向发件人 SMTP 服务器发送电子邮件的初始步骤也是如此。但是，SMTP 并不用于该过程的最后一部分，即访问收件人的邮箱。相反，人们设计了专门的邮箱访问与检索协议和方法。

Why not simply have mail wait on the recipient’s SMTP server, and then have the mail sent to the recipient client device when it comes online, using SMTP? This isn’t possible for two main reasons. First, SMTP was designed for the specific purpose of transporting only email. Having it responsible for client mailbox access would require adding more functionality, making it difficult to keep SMTP simple. In the same vein, SMTP works on a push model, with transactions being initiated by the sender. It would need changes to allow it to respond to requests from a client device that is only online intermittently.

> 为什么不干脆让邮件在收件人的 SMTP 服务器上等待，然后在收件人客户端设备上线时使用 SMTP 将邮件发送过去呢？这主要出于两个原因而不可行。首先，SMTP 是专为传输电子邮件这一特定目的而设计的。如果让它负责客户端邮箱访问，就需要增加更多功能，从而难以保持 SMTP 的简单性。同样，SMTP 采用推送（push）模型工作，事务由发件人发起。若要让它响应仅间歇性在线的客户端设备的请求，就需要对其进行修改。

The second reason is probably more important, because the current protocol configuration allows flexibility in how email is accessed. If we used SMTP, all we would be able to do is transfer email to the recipient’s client machine. This would be functional, but it would greatly limit the capabilities of how email is used, especially, for example, for users who wish to access mail directly on the server and manipulate it there. Also consider the problem of people with special requirements, such as those who travel and may need to access email from a number of different client devices. There is thus an advantage to providing more than one way to access a mailbox.

> 第二个原因可能更为重要，因为当前的协议配置为电子邮件的访问方式提供了灵活性。如果我们使用 SMTP，我们所能做的就只是将电子邮件传输到收件人的客户端机器上。这虽然能用，但会极大地限制电子邮件的使用方式，尤其是对于那些希望直接在服务器上访问和操作邮件的用户而言。另外还要考虑有特殊需求的人群，例如经常出差、可能需要从多台不同客户端设备访问电子邮件的人。因此，提供多种访问邮箱的方式具有明显的优势。

### Email Access and Retrieval Models / 电子邮件访问与检索模型

RFC 1733, “Distributed Electronic Mail Models in IMAP4,” describes three different paradigms, or models, for mail access and retrieval:

> RFC 1733《IMAP4 中的分布式电子邮件模型》描述了用于邮件访问与检索的三种不同范式（即模型）：

- **Online Access Model** We would all be using this mode of access in my ideal world scenario, where every machine was always connected to the Internet running an SMTP server. We would have constant, direct online access to our mailboxes. In the real world, this model is still used by some Internet users, especially those who have UNIX accounts or run their own SMTP servers. I call this direct server access.

> - **在线访问模型（Online Access Model）** 在我所说的每台机器都始终连接互联网并运行 SMTP 服务器的理想世界场景中，我们所有人都会使用这种访问模式，对自己的邮箱拥有持续、直接的在线访问权限。在现实世界中，部分互联网用户仍然在使用这种模型，尤其是拥有 UNIX 账户或运行自己 SMTP 服务器的用户。我将其称为直接服务器访问。

- **Offline Access Model** In this paradigm, a user establishes a connection to a server where his mailbox is located. The user downloads received messages to the client device and then deletes them from the server mailbox. All reading and other activity performed on the mail can be done offline once the mail has been retrieved.

> - **离线访问模型（Offline Access Model）** 在这种范式中，用户与存放其邮箱的服务器建立连接。用户将收到的消息下载到客户端设备，然后将其从服务器邮箱中删除。一旦邮件检索完毕，所有阅读及其他邮件操作都可以在离线状态下完成。

- **Disconnected Access Model** This is a hybrid of online and offline access. The user downloads messages from the server, so she can read or otherwise manipulate them without requiring a continuous connection to the server. However, the mail is not deleted from the server, as in the offline model. At some time in the future, the user connects back with the server and synchronizes any changes made on the local device with the mailbox on the server. What sort of changes can be made? Examples include marking whether or not a message has been read to keep track of read and unread mail, and marking messages to which the user has already replied. These are important tools to help those with busy mailboxes keep track of what they need to do.

> - **断开式访问模型（Disconnected Access Model）** 这是在线访问和离线访问的混合体。用户从服务器下载消息，因此无需与服务器保持持续连接即可阅读或以其他方式操作这些消息。然而，邮件并不会像离线模型中那样从服务器上删除。在将来的某个时刻，用户会重新连接到服务器，并将本地设备所做的任何更改与服务器上的邮箱进行同步。可以进行哪些类型的更改呢？例如标记消息是否已读以跟踪已读和未读邮件，以及标记用户已经回复的消息。对于邮箱繁忙的用户来说，这些是帮助他们跟踪待办事项的重要工具。

None of the three models is entirely better than the others. Each has advantages and disadvantages, which is why it is good that we have these options rather than the single SMTP protocol for mail access.

> 这三种模型中没有哪一种在所有方面都完全优于其他模型。每种模型都有其优缺点，正因如此，我们拥有这些选项而不是仅用单一的 SMTP 协议来访问邮件，是一件好事。

Direct server access has the main benefits of instant speed and universal access from any location. As for disadvantages, you must be online to read mail, and it usually requires that you use UNIX email clients, which with most people are not familiar. However, IMAP can also be used for online access.

> 直接服务器访问的主要优点是速度快，并且可以从任何位置通用访问。至于缺点，你必须在线才能阅读邮件，而且它通常要求你使用大多数人不熟悉的 UNIX 电子邮件客户端。不过，IMAP 也可以用于在线访问。

Offline access has the main advantages of simplicity and short connection time requirements; you can easily connect to the mailbox, download messages, and then read them locally. But that makes this method somewhat inflexible and poorly suited to access from different machines. Still, it is currently the most popular access method because simplicity is important; it is best typified by POP.

> 离线访问的主要优点是简单以及所需的连接时间短；你可以轻松地连接到邮箱、下载消息，然后在本地阅读。但这使得该方法多少有些不够灵活，且不太适合从不同的机器进行访问。尽管如此，由于简单性非常重要，它仍然是目前最流行的访问方法；其最典型的代表是 POP。

Disconnected access attempts to combine the advantages of offline and online access without combining their disadvantages, and it does a pretty good job. The advantages are significant: the ability to access mail quickly and use it offline, while retaining and updating the mailbox on the server to allow access from different client machines. IMAP is popularly used for disconnected access. In the IMAP overview later in this chapter, I explore its advantages over offline access as well as its main disadvantages, which are complexity and far less universal support than POP (though acceptance of IMAP is slowly increasing).

> 断开式访问试图结合离线访问和在线访问的优点，同时避免叠加它们的缺点，而且做得相当不错。其优势非常显著：既能快速访问邮件并离线使用，又能在服务器上保留和更新邮箱，以便从不同的客户端机器进行访问。IMAP 被广泛用于断开式访问。在本章后面的 IMAP 概述中，我将探讨它相对于离线访问的优势，以及它的主要缺点，即复杂性更高，且支持普及程度远不如 POP（尽管 IMAP 的接受度正在缓慢提高）。

Finally, in recent years, a somewhat new mailbox access method has become popular: email access using the World Wide Web. This technique allows a user to access his mailbox from any computer with an Internet connection and a web browser. It is a good example of line blurring, not only between the access models discussed here, but between TCP/IP applications—in this case, the Web and email.

> 最后，近年来一种相对较新的邮箱访问方法开始流行起来：使用万维网（World Wide Web）访问电子邮件。该技术允许用户从任何具有互联网连接和 Web 浏览器的计算机上访问自己的邮箱。这很好地说明了界限正变得模糊——不仅是这里讨论的几种访问模型之间，还包括 TCP/IP 应用之间（在本例中即 Web 与电子邮件之间）。

> **[Key Concept / 核心概念]** For flexibility, TCP/IP uses a variety of mailbox access and retrieval protocols and methods to allow users to read email. Three different models describe how these different methods work: the online model, in which email is accessed and read on the server; theoffline model, in which mail is transferred to the client device and used there; and the disconnected model, in which mail is retrieved and read offline but remains on the server with changes synchronized for consistency.
>
> 为了实现灵活性，TCP/IP 使用了多种邮箱访问与检索协议和方法，使用户能够阅读电子邮件。三种不同的模型描述了这些方法的工作方式：在线模型（在服务器上访问和阅读电子邮件）、离线模型（将邮件传输到客户端设备并在那里使用）以及断开式模型（检索并离线阅读邮件，但邮件仍保留在服务器上，并通过同步更改来保持一致性）。

## TCP/IP Post Office Protocol (POP/POP3) / TCP/IP 邮局协议（POP/POP3）

The overall communication model used for TCP/IP email provides many options to an email user for accessing her electronic mailbox. The most popular access method today is the simple offline access model, in which a client device accesses aserver, retrieves mail, and deletes it from the server. POP was designed for quick, simple, and efficient mail access; it is used by millions of people to access billions of email messages every day.

> TCP/IP 电子邮件使用的整体通信模型为电子邮件用户提供了许多访问电子邮箱的选项。当今最流行的访问方法是简单的离线访问模型，其中客户端设备访问服务器、检索邮件，然后将其从服务器上删除。POP 是为快速、简单且高效的邮件访问而设计的；每天有数百万人使用它访问数十亿封电子邮件。

### POP Overview, History, Versions, and Standards / POP 概述、历史、版本与标准

Of the three mailbox access paradigms—online, offline, and disconnected—the offline model is probably the least capable in terms of features. And it is also the most popular. This may seem counterintuitive, but it is in fact a pattern that repeats itself over and over in the worlds of computing and networking. The reason is that simplicity and ease of implementation are keys to the success of any technology, and the offline mail access model beats the other two in these areas.

> 在在线、离线和断开式这三种邮箱访问范式中，离线模型在功能方面可能是最弱的。但它同时也是最受欢迎的。这看似有违直觉，但实际上这种模式在计算和网络领域屡见不鲜。原因在于，简单性和易于实现是任何技术成功的关键，而离线邮件访问模型在这方面胜过了另外两种模型。

The history of offline email access goes back farther than one might expect—to the early 1980s. Two decades ago, not everyone and his brother were accessing the Internet to check email the way we do today. In fact, only a relatively small number of machines were connected using TCP/IP, and most users of these machines could access their email on a server, using the online access model.

> 离线电子邮件访问的历史比人们想象的要悠久得多——它可以追溯到 20 世纪 80 年代初。二十年前，并不是像今天这样人人都通过互联网查收电子邮件。事实上，当时只有相对较少的机器使用 TCP/IP 连接，这些机器的大多数用户可以通过在线访问模型在服务器上访问自己的电子邮件。

However, even back then, developers recognized the advantages of being able to retrieve email from a server directly to a client computer, rather than accessing the mailbox on the server using Telnet or Network File System (NFS). In 1984, RFC 918 was published, defining POP. This protocol provided a simple way for a client computer to retrieve email from a mailbox on an SMTP server so it could be used locally.

> 然而，即使在当时，开发者也认识到能够将电子邮件从服务器直接检索到客户端计算机上，而不是使用 Telnet 或网络文件系统（NFS）访问服务器邮箱所带来的优势。1984 年，RFC 918 发布并定义了 POP。该协议为客户端计算机提供了一种简单的方法，可从 SMTP 服务器上的邮箱中检索电子邮件，以便在本地使用。

The emphasis was on simple. The RFC for this first version of POP is only five pages long, and the standard it defined is extremely rudimentary. It describes a simple sequence of operations in which a user provides a name and password for authentication and then downloads the entire contents of a mailbox. Simple is good, but simple has limits.

> 其重点在于“简单”。POP 第一个版本的 RFC 文档只有五页长，它所定义的标准极其基础。它描述了一系列简单的操作：用户提供用户名和密码进行身份验证，然后下载邮箱的全部内容。简单固然好，但简单也有其局限性。

RFC 937, “Post Office Protocol - Version 2” was published in February 1985. POP2 expanded the capabilities of POP by defining a much richer set of commands and replies. This included the ability to read only certain messages, rather than dumping a whole mailbox. Of course, this came at the cost of a slight increase in protocol complexity, but POP2 was still quite simple as protocols go.

> RFC 937《邮局协议 - 版本 2》于 1985 年 2 月发布。POP2 通过定义一组丰富得多的命令和回复，扩展了 POP 的功能。其中包括只读取特定消息的能力，而不是将整个邮箱一股脑导出。当然，这是以协议复杂性略有增加为代价的，但就协议而言，POP2 仍然相当简单。

These two early versions of POP were used in the mid-1980s, but not very widely. Again, this is simply because the need for an offline email access protocol was limited at that time; most people were not using the Internet before the 1990s.

> POP 的这两个早期版本在 20 世纪 80 年代中期有所使用，但并不广泛。同样，这仅仅是因为当时对离线电子邮件访问协议的需求有限；在 20 世纪 90 年代之前，大多数人并未使用互联网。

In 1988, RFC 1081 was published, describing POP3. By this time, the personal computer (PC) was transitioning from a curiosity to a place of importance in the worlds of computing and networking. POP3 was based closely on POP2, but the new version was refined and enhanced with the idea of providing a simple and efficient way for PCs and other clients not normally connected to the Internet to access and retrieve email.

> 1988 年，描述 POP3 的 RFC 1081 发布。到这时，个人计算机（PC）正从一种新奇事物转变为计算和网络领域的重要角色。POP3 紧密基于 POP2，但新版本经过了改进和增强，旨在为通常不连接互联网的 PC 和其他客户端提供一种简单、高效的电子邮件访问和检索方式。

Development on POP3 continued through the 1990s, with several new RFCs published every couple of years. RFC 1081 was made obsolete by, in turn, RFCs 1225, 1460, 1725, and 1939. Despite the large number of revisions, the protocol itself has not changed a great deal since 1988; these RFCs contain only relatively minor tweaks to the original description of the protocol. RFC 1939 was published in 1996, and POP3 has not been revised since that time, though a few subsequent RFCs define optional extensions and additions to the basic protocol, such as alternative authentication mechanisms.

> POP3 的开发工作贯穿了整个 20 世纪 90 年代，每隔几年就会发布几个新的 RFC。RFC 1081 依次被 RFC 1225、1460、1725 和 1939 所取代。尽管修订次数众多，但协议本身自 1988 年以来并没有发生太大变化；这些 RFC 仅包含对协议原始描述的相对较小的调整。RFC 1939 发布于 1996 年，此后 POP3 再未修订过，不过随后的一些 RFC 为基本协议定义了可选的扩展和附加功能，例如替代的身份验证机制。

While POP3 has been enhanced and refined, its developers have remained true to the basic idea of a very simple protocol for quick and efficient email transfer. POP3 is a straightforward state-based protocol, with a client and server proceeding through three stages during a session. A very small number of commands is defined to perform simple tasks, and even after all its changes and revisions, the protocol has a minimum of fluff.

> 尽管 POP3 经过了增强和完善，但其开发者始终忠于“用于快速、高效电子邮件传输的极简协议”这一基本理念。POP3 是一种直截了当的基于状态的协议，客户端和服务器在会话期间依次经历三个阶段。协议只定义了极少量的命令来执行简单任务，即使经历了所有这些更改和修订，该协议依然几乎没有多余的繁琐内容。

For reasons that are unclear to me, almost everyone refers to POP with its version number—that is, they say POP3 instead of POP. This is true despite most people not using version numbers with many other protocols, and almost no one using any other version of POP. But it is the convention, and I will follow it in the rest of this discussion.

> 出于我也不清楚的原因，几乎所有人提到 POP 时都会带上它的版本号——也就是说，他们会说 POP3 而不是 POP。尽管大多数人在提到许多其他协议时并不会带上版本号，而且几乎没有人再使用 POP 的其他版本，但事实就是如此。既然这是惯例，我在接下来的讨论中也会沿用这一称呼。

> **[Key Concept / 核心概念]** POP is currently the most popular TCP/IP email access and retrieval protocol. It implements the offline access model, allowing users to retrieve mail from their SMTP server and use it on their local client computers. It is specifically designed to be a simple protocol and has only a small number of commands. The current revision of POP is version 3, and the protocol is usually abbreviated POP3.
>
> POP 是目前最流行的 TCP/IP 电子邮件访问与检索协议。它实现了离线访问模型，允许用户从 SMTP 服务器检索邮件并在本地客户端计算机上使用。它专为简单易用而设计，仅包含少量命令。POP 的当前修订版本是版本 3，该协议通常缩写为 POP3。

> **[Note / 说明]** Some implementations of POP attempt to implement the disconnected access model, with limited success. More often, however, IMAP is used for this purpose, since it is better suited to that access model. See the overview of IMAP later in this chapter for more details.
>
> 一些 POP 实现试图实现断开式访问模型，但收效有限。然而，更常见的做法是使用 IMAP 来达到此目的，因为它更适合该访问模型。有关更多详细信息，请参阅本章后面的 IMAP 概述。

### POP3 General Operation / POP3 常规操作

POP3 is a regular TCP/IP client/server protocol. In order to provide access to mailboxes, POP3 server software must be installed and continuously running on the server on which the mailboxes are located. This does not necessarily have to be the same physical hardware device that runs the SMTP server software that receives mail for those boxes—a mechanism such as NFS may be used to allow both the POP3 and SMTP servers to “see” mailboxes locally. POP3 clients are regular end-user email programs that make connections to POP3 servers to get mail; examples include Microsoft Outlook and Eudora Email.

> POP3 是一种常规的 TCP/IP 客户端/服务器协议。为了提供邮箱访问，必须在存放邮箱的服务器上安装并持续运行 POP3 服务器软件。这不一定是运行接收这些邮箱邮件的 SMTP 服务器软件的同一台物理硬件设备——可以使用诸如 NFS 之类的机制，让 POP3 服务器和 SMTP 服务器都能在本地“看到”这些邮箱。POP3 客户端是连接到 POP3 服务器以获取邮件的常规终端用户电子邮件程序；例如 Microsoft Outlook 和 Eudora Email。

POP3 uses TCP for communication, to ensure the reliable transfer of commands, responses, and message data. POP3 servers listen on well-known port number 110 for incoming connection requests from POP3 clients. After a TCP connection is established, the POP3 session is activated. The client sends commands to the server, which replies with responses and/or email message contents.

> POP3 使用 TCP 进行通信，以确保命令、响应和消息数据的可靠传输。POP3 服务器在知名端口号 110 上监听来自 POP3 客户端的传入连接请求。建立 TCP 连接后，POP3 会话即被激活。客户端向服务器发送命令，服务器则以响应和/或电子邮件消息内容作为回复。

POP3 commands are three or four letters long and are case-insensitive. They are all sent in plain ASCII text and terminated with a CRLF sequence, just as with FTP and SMTP commands. POP3 replies are also textual, but the protocol does not use the complex three-digit reply code mechanism of FTP (and SMTP). In fact, it defines only two basic responses:

> POP3 命令长度为三到四个字母，且不区分大小写。它们都以纯 ASCII 文本发送，并以 CRLF 序列结尾，这与 FTP 和 SMTP 命令相同。POP3 的回复也是文本形式的，但该协议不使用 FTP（和 SMTP）那种复杂的三位数字回复码机制。事实上，它仅定义了两种基本响应：

- `+OK` A positive response, sent when a command or action is successful

> - `+OK` 肯定响应，在命令或操作成功时发送

- `-ERR` A negative response, sent to indicate that an error has occurred

> - `-ERR` 否定响应，用于指示发生了错误

These messages may be accompanied by explanatory text, especially in the case of an ERR response, to provide more information about the nature of the error.

> 这些消息可以附带说明性文本，尤其是在返回 ERR 响应的情况下，以便提供有关错误性质的更多信息。

### POP3 Session States / POP3 会话状态

POP3 is described in terms of a finite state machine (FSM), with a session transitioning through three states during the course of its lifetime, as shown in Figure 78-1. (I describe the concepts behind using FSM as a descriptive tool in Chapter 47.) Fortunately, unlike the FSMs of protocols like TCP, this one really is simple, because it is linear. The session goes through each state once and only once, in the following sequence:

> POP3 是通过有限状态机（FSM）来描述的，会话在其生命周期内会经历三个状态，如图 78-1 所示。（我在第 47 章中介绍了将 FSM 作为描述工具的相关概念。）幸运的是，与 TCP 等协议的 FSM 不同，POP3 的 FSM 确实非常简单，因为它是线性的。会话会按以下顺序经历每个状态一次且仅一次：

1. **Authorization State** The server provides a greeting to the client to indicate that it is ready for commands. The client then provides authentication information to allow access to the user’s mailbox.

> 1. **授权状态（Authorization State）** 服务器向客户端发送问候语，表示已准备好接收命令。随后客户端提供身份验证信息，以获准访问用户的邮箱。

2. **Transaction State** The client is allowed to perform various operations on the mailbox. These include listing and retrieving messages and marking retrieved messages for deletion.

> 2. **事务状态（Transaction State）** 允许客户端对邮箱执行各种操作。这些操作包括列出和检索消息，以及将已检索的消息标记为删除。

![Figure 78-1: POP3 finite state machine / 图 78-1：POP3 有限状态机](images/fig_78_1.png)

*Figure 78-1: POP3 finite state machine POP uses a finite state machine (FSM) to describe its operation, but it is very simple because it is linear. Once a TCP connection is established between a POP3 client and POP3 server, the session proceeds through three states in sequence, after which the connection is terminated.*

> *图 78-1：POP3 有限状态机 POP 使用有限状态机（FSM）来描述其操作，但它非常简单，因为它是线性的。一旦在 POP3 客户端和 POP3 服务器之间建立了 TCP 连接，会话便会按顺序经历三个状态，随后连接终止。*

3. **Update State** When the client is finished with all of its tasks and issues the `QUIT` command, the session enters this state automatically, where the server actually deletes the messages marked for deletion in the Transaction state. Thesession is then concluded, and the TCP connection between the two is terminated.

> 3. **更新状态（Update State）** 当客户端完成所有任务并发出 `QUIT` 命令时，会话会自动进入此状态，此时服务器会实际删除在事务状态中被标记为删除的消息。随后会话结束，双方之间的 TCP 连接终止。

POP3 is designed so that only certain commands may be sent in each of these states. Here, I will describe the activities that take place in these three states, including the commands that are issued by the client in each.

> POP3 被设计为在每个状态中只能发送特定的命令。在这里，我将介绍这三个状态中发生的活动，包括客户端在每个状态中发出的命令。

> **[Key Concept / 核心概念]** POP3 is a client/server protocol that is described using a simple linear sequence of states. A POP3 session begins with a POP3 client making a TCP connection to a POP3 server, at which point the session is in the Authorization state. After successful authentication, the session moves to the Transaction state, where the client can perform mail access transactions. When it is finished, the client ends the session and the Update state is entered automatically, where cleanup functions are performed and the POP3 session ended.
>
> POP3 是一种通过简单的线性状态序列来描述的客户端/服务器协议。POP3 会话始于 POP3 客户端向 POP3 服务器建立 TCP 连接，此时会话处于授权状态。身份验证成功后，会话进入事务状态，客户端可以在此执行邮件访问事务。完成后，客户端结束会话并自动进入更新状态，在该状态下执行清理功能并结束 POP3 会话。

### POP3 Authorization State: User Authentication Process and Commands / POP3 授权状态：用户身份验证过程与命令

A session between a POP3 client and a POP3 server begins when the client sends aTCP connection request to the server. The connection is established using the standard TCP three-way handshake, and the POP3 session commences. The first ofthe three states of a POP3 session, the Authorization state, is responsible for authenticating the POP3 client with the server.

> POP3 客户端与 POP3 服务器之间的会话始于客户端向服务器发送 TCP 连接请求。连接通过标准的 TCP 三次握手建立，随后 POP3 会话开始。POP3 会话三个状态中的第一个——授权状态——负责在服务器上对 POP3 客户端进行身份验证。

When the session first enters this state, the server sends a greeting message to the client. This tells the client that the connection is alive and ready for the client to send the first command. An example of such a greeting follows:

> 会话刚进入此状态时，服务器会向客户端发送一条问候消息。这告知客户端连接处于活动状态，已准备好让客户端发送第一条命令。此类问候语的一个示例如下：

```text
+OK POP3 server ready
```

The client is now required to authenticate the user who is trying to access a mailbox. This proves that the user has the right to access the server and identifies the user so the server knows which mailbox is being requested.

> 现在，客户端需要对试图访问邮箱的用户进行身份验证。这证明了用户有权访问服务器，并标识用户身份，以便服务器知道请求的是哪个邮箱。

The normal method of authorization in POP3 is a standard user name/password login. This is pretty much identical to how a login is performed in FTP; even the commands are the same. First the client issues a `USER` command along with the user’s mailbox name (his user name or email address). The server responds with an intermediate acknowledgment. The client then uses the `PASS` command to send the user’s password. Assuming the login is valid, the server responds to the client with an acknowledgment that indicates successful authentication. The response will also typically specify the number of messages waiting for the user in the mailbox. This process is illustrated in Figure 78-2.

> POP3 中常规的授权方法是标准的用户名/密码登录。这与 FTP 中的登录方式几乎完全相同，甚至连命令都一样。首先，客户端发出 `USER` 命令并附上用户的邮箱名称（其用户名或电子邮件地址）。服务器返回一个中间确认。然后客户端使用 `PASS` 命令发送用户的密码。假设登录信息有效，服务器会向客户端返回一个确认，表明身份验证成功。该响应通常还会指明用户邮箱中等待接收的消息数量。此过程如图 78-2 所示。

![Figure 78-2: POP3 user authentication process / 图 78-2：POP3 用户身份验证过程](images/fig_78_2.png)

*Figure 78-2: POP3 user authentication process Once the TCP connection is established from the client to the server, the server responds with a greeting message, and the simple POP3 authentication process begins. The client sends a user name and password to the server using the USER and PASS commands, and the server evaluates the information to determine whether or not it will allow the client access.*

> *图 78-2：POP3 用户身份验证过程 客户端与服务器建立 TCP 连接后，服务器以问候消息响应，简单的 POP3 身份验证过程随即开始。客户端使用 USER 和 PASS 命令向服务器发送用户名和密码，服务器评估这些信息以决定是否允许客户端访问。*

Listing 78-1 shows an example POP3 authorization, with the client’s commands in boldface and the server’s responses in italics.

> 清单 78-1 展示了一个 POP3 授权示例，其中客户端的命令为粗体，服务器的响应为斜体。

> **[Note / 说明]** Some servers may require only the name of the user (`jane`), while others require the full email address, as shown in Listing 78-1.
>
> 有些服务器可能只需要用户名（`jane`），而其他服务器则需要完整的电子邮件地址，如清单 78-1 所示。

```text
+OK POP3 server ready
USER jane@somewhereelse.com
+OK
PASS *******
+OK jane@somewhereelse.com has 3 messages
```

*Listing 78-1: Example of POP3 authorization*

> *清单 78-1：POP3 授权示例*

If authorization is successful, the POP3 session transitions to the Transaction state, where mail-access commands can be performed. If the user name or password is incorrect, an error response is given, and the session cannot proceed. The authorization may also fail due to technical problems, such as an inability by the server to lock the mailbox (perhaps due to new mail arriving via SMTP).

> 如果授权成功，POP3 会话便会转换到事务状态，此时可以执行邮件访问命令。如果用户名或密码不正确，服务器会返回错误响应，会话无法继续。授权也可能因技术问题而失败，例如服务器无法锁定邮箱（可能是由于有新邮件正在通过 SMTP 到达）。

Since user name/password authorization is considered by many people to be insufficient for the security needs of modern internetworks, the POP3 standard also defines an alternative authentication method using the `APOP` command. This is a more sophisticated technique based on the Message Digest 5 (MD5) encryption algorithm. If the server supports this technique, in its opening greeting it provides a string indicating a timestamp that is unique for each POP3 session. The client then performs an MD5 calculation using this timestamp value and a shared secret known by the server and client. The result of this calculation is included in the client’s `APOP` command. If it matches the server’s calculation, authentication is successful; otherwise, the session remains in the Authorization state.

> 由于许多人认为用户名/密码授权不足以满足现代互联网的安全需求，POP3 标准还定义了一种使用 `APOP` 命令的替代身份验证方法。这是一种基于消息摘要 5（MD5）加密算法的更复杂技术。如果服务器支持该技术，它会在开场问候语中提供一个字符串，用于指示每个 POP3 会话唯一的 timestamp（时间戳）。随后客户端使用该时间戳值以及服务器和客户端共知的共享密钥执行 MD5 计算。计算结果包含在客户端的 `APOP` 命令中。如果它与服务器的计算结果匹配，则身份验证成功；否则，会话停留在授权状态。

POP was also designed to be extendable through the addition of other authentication mechanisms. This process is based on the use of the optional `AUTH` command, as described in RFC 1734.

> POP 还被设计为可以通过添加其他身份验证机制进行扩展。此过程基于可选的 `AUTH` 命令的使用，如 RFC 1734 所述。

> **[Key Concept / 核心概念]** A POP3 session begins in the Authorization state, where the client device is expected to authenticate with the server. By default, POP3 uses only a simple user name/password authentication method. Optional authentication methods are also defined for applications requiring more security.
>
> POP3 会话始于授权状态，客户端设备需要在此向服务器进行身份验证。默认情况下，POP3 仅使用简单的用户名/密码身份验证方法。对于需要更高安全性的应用，协议也定义了可选的身份验证方法。

### POP3 Transaction State: Mail and Information Exchange Process and Commands / POP3 事务状态：邮件与信息交换过程及命令

Once the POP3 client has successfully authenticated the user who is performing mailbox access, the session transitions from the Authorization state to the Transaction state. There’s no real mystery as to what this phase of the connection is all about: The POP3 client issues the commands that perform mailbox access and message retrieval transactions.

> 一旦 POP3 客户端成功验证了正在执行邮箱访问的用户身份，会话便从授权状态转换到事务状态。连接这一阶段的任务显而易见：POP3 客户端发出执行邮箱访问和消息检索事务的命令。

Most of the commands defined in POP3 are valid only in the Transaction state. Table 78-1 lists each of them, in the order in which they appear in RFC 1939.

> POP3 中定义的大多数命令仅在事务状态下有效。表 78-1 按它们在 RFC 1939 中出现的顺序列出了每一个命令。

![Table 78-1: POP3 Transaction Commands / 表 78-1：POP3 事务命令](images/table_78_1.png)

The Transaction state is relatively unstructured in that commands do not need to be issued in any particular order to meet the requirements of the standard. However, there is a natural progression to how a mailbox is retrieved, and that means the commands are usually used in the following order:

> 事务状态相对没有严格结构限制，因为命令无需按照任何特定顺序发出即可满足标准要求。不过，检索邮箱存在一种自然的先后流程，这意味着这些命令通常按以下顺序使用：

1. The client issues a `STAT` command to see the number of messages in the mailbox.

> 1. 客户端发出 `STAT` 命令以查看邮箱中的消息数量。

2. The client issues a `LIST` command, and the server tells it the number of each message to be retrieved.

> 2. 客户端发出 `LIST` 命令，服务器告知它每条待检索消息的编号。

3. The client issues a `RETR` command to get the first message and, if successful, marks it for deletion with `DELE`. The client uses `RETR`/`DELE` for each successive message.

> 3. 客户端发出 `RETR` 命令获取第一条消息；如果成功，则使用 `DELE` 将其标记为删除。客户端对后续的每条消息都依次使用 `RETR`/`DELE`。

Listing 78-2 and Figure 78-3 show a sample access sequence for a mailbox containing two messages that total 574 bytes; the client’s commands are in boldface and the server’s responses are in italics.

> 清单 78-2 和图 78-3 展示了一个访问包含两条总计 574 字节消息的邮箱的示例序列；其中客户端的命令为粗体，服务器的响应为斜体。

```text
STAT
+OK 2 574
LIST
+OK
1 414
2 160
.
RETR 1
+OK
(Message 1 is sent)
.
DELE 1
+OK message 1 deleted
RETR 2
+OK
(Message 2 is sent)
.
DELE 2
+OK message 2 deleted
QUIT
```

*Listing 78-2: Example of the POP3 mail exchange process*

> *清单 78-2：POP3 邮件交换过程示例*

The exact message sent in reply to each command is server-dependent; some say `+OK`, while others provide more descriptive text, as I have done here for the responses to the `DELE` command.

> 回复每条命令时发送的确切消息取决于服务器；有些服务器只说 `+OK`，而有些则提供更具描述性的文本，正如我在这里对 `DELE` 命令的响应所展示的那样。

> **[Key Concept / 核心概念]** After successful authorization, the POP3 session transitions to the Transaction state, where the client actually accesses email messages on the server. The client normally begins by first retrieving statistics about the mailbox from the server and obtaining a list of the messages in the mailbox. The client then retrieves each message one at a time, marking each retrieved message for deletion on the server.
>
> 授权成功后，POP3 会话转换到事务状态，客户端在此实际访问服务器上的电子邮件消息。客户端通常首先从服务器检索邮箱的统计信息并获取邮箱中的消息列表。然后客户端一次检索一条消息，并将每条已检索的消息在服务器上标记为删除。

In some cases, a POP3 client may be configured to not delete messages after retrieving them. This is useful, for example, when Web-based access is being combined with a conventional email client program.

> 在某些情况下，POP3 客户端可能会被配置为在检索消息后不删除它们。例如，当基于 Web 的访问与传统电子邮件客户端程序结合使用时，这会非常有用。

### POP3 Update State: Mailbox Update and Session Termination Process and Commands / POP3 更新状态：邮箱更新与会话终止过程及命令

Once the POP3 client has completed all the email message access and retrieval transactions that it needs to perform, it isn’t quite finished yet. The POP3 standard defines a final session state, the Update state, to perform various housekeeping functions, after which both the POP3 session and the underlying TCP connection are terminated.

> 一旦 POP3 客户端完成了所需执行的所有电子邮件消息访问与检索事务，它还没有完全结束。POP3 标准定义了一个最终会话状态——更新状态，用于执行各种清理维护功能，之后 POP3 会话和底层的 TCP 连接都会终止。

The transition from the Transaction state to the Update state occurs when the POP3 client issues the `QUIT` command. This command has no parameters and serves to tell the POP3 server that the client is finished and wishes to end the session. The POP3 standard lists this command as part of its description of the Update state, though it is actually issued from the Transaction state.

> 从事务状态向更新状态的转换发生在 POP3 客户端发出 `QUIT` 命令之时。该命令没有参数，用于告知 POP3 服务器客户端已完成操作并希望结束会话。尽管该命令实际上是在事务状态中发出的，但 POP3 标准在描述更新状态时将其列为该状态的一部分。

![Figure 78-3: POP3 mail exchange process / 图 78-3：POP3 邮件交换过程](images/fig_78_3.png)

*Figure 78-3: POP3 mail exchange process This diagram shows the typical exchange of commands and replies employed by a POP3 client to retrieve email from a POP3 server. The STAT command is used to get mailbox statistics, followed by the LIST command to obtain a list of message numbers. Each message in turn is then retrieved using RETR and marked for deletion by DELE. (Messages are not actually deleted until the Update state is entered.)*

> *图 78-3：POP3 邮件交换过程 该图展示了 POP3 客户端用于从 POP3 服务器检索电子邮件的典型命令和回复交换过程。首先使用 STAT 命令获取邮箱统计信息，然后使用 LIST 命令获取消息编号列表。接着每条消息依次使用 RETR 检索，并通过 DELE 标记为删除。（直到进入更新状态后，消息才会被实际删除。）*

After the POP3 server receives the `QUIT` command, it deletes any messages that were previously marked for deletion by the `DELE` command in the Transaction state. It’s interesting to note that POP chose to implement this two-stage deletion process. The standard doesn’t describe specifically why this was done, butit seems likely that it is a precaution to insure against accidental deletion and loss of mail.

> POP3 服务器收到 `QUIT` 命令后，会删除此前在事务状态下通过 `DELE` 命令标记为删除的任何消息。值得注意的是，POP 选择了实现这种两阶段删除过程。标准中并未具体说明这样做的原因，但这很可能是为了防范意外删除和邮件丢失而采取的预防措施。

By delaying actual deletion until the Update state, the server can verify that it has received and processed all commands prior to the move to the Update state. This also allows the deletion of messages to be undone if necessary, using the `RSET` command, if the user changes her mind about the deletion prior to exiting the Transaction state. Finally, if any problem occurs with communication between the client and server that causes the TCP connection to be interrupted prematurely before the `QUIT` command is issued, no messages will be removed from the mailbox, giving the client a second chance to retrieve them in case they were not received properly.

> 通过将实际删除延迟到更新状态，服务器可以验证在进入更新状态之前已经接收并处理了所有命令。这也使得在必要时可以撤销消息的删除——如果用户在退出事务状态之前改变了对删除的主意，可以使用 `RSET` 命令。最后，如果客户端与服务器之间的通信发生任何问题，导致 TCP 连接在发出 `QUIT` 命令之前意外中断，则邮箱中的任何消息都不会被移除，从而在邮件未能正确接收的情况下为客户端提供第二次检索的机会。

Once the deleted messages have been removed, the server returns an acknowledgment to the client: `+OK` if the update was successful, or `-ERR` if there was a problem removing one or more of the deleted messages. Assuming no problems occurred, the `+OK` response will also contain a goodbye message of some sort, indicating that the session is about to be closed. The TCP connection between the client and server is then torn down and the session is done.

> 被标记删除的消息移除完成后，服务器会向客户端返回一个确认：如果更新成功则返回 `+OK`，如果在移除一条或多条待删除消息时出现问题则返回 `-ERR`。假设没有发生问题，`+OK` 响应还会包含某种告别消息，表明会话即将关闭。随后客户端与服务器之间的 TCP 连接被拆除，会话结束。

> **[Key Concept / 核心概念]** When the POP3 client is done with its email transactions, it issues the QUIT command. This causes the Update state to be entered automatically, where the server performs necessary cleanup operations, including deleting any messages marked for deletion in the Transaction state.
>
> 当 POP3 客户端完成电子邮件事务后，它会发出 `QUIT` 命令。这会导致会话自动进入更新状态，服务器在该状态下执行必要的清理操作，包括删除在事务状态下标记为删除的所有消息。

A POP3 mail-retrieval session normally lasts a few seconds or minutes, but it can take many minutes if the mailbox is large and the connection between the client and server is slow. There is no limit on how long the client and server can be connected, as long as commands continue to be sent by the client. A POP3 server will normally implement an inactivity timer, however, which is customizable but must have a duration of no less than ten minutes. If the connection is idle for the full duration of the inactivity timer, the server assumes that the client has experienced some sort of a problem and shuts down the connection. If this occurs, the server does not delete any messages marked for deletion—again, this is to give the client another chance to retrieve those messages if a problem occurred getting them the first time.

> 一次 POP3 邮件检索会话通常持续几秒钟或几分钟，但如果邮箱很大且客户端与服务器之间的连接较慢，也可能需要很多分钟。只要客户端继续发送命令，客户端和服务器可以保持连接的时长是没有限制的。不过，POP3 服务器通常会实现一个不活动定时器（inactivity timer），该定时器可自定义，但持续时间不得少于十分钟。如果连接在整个不活动定时器期间都处于空闲状态，服务器会假定客户端遇到了某种问题并关闭连接。如果发生这种情况，服务器不会删除任何被标记为删除的消息——这同样是为了在第一次获取邮件出现问题时，给客户端提供再次检索这些消息的机会。

## TCP/IP Internet Message Access Protocol (IMAP/IMAP4) / TCP/IP 互联网消息访问协议（IMAP/IMAP4）

The offline mailbox access model provides the basic mail access functions that most users need. Using the popular POP3, a user can access her mailbox and retrieve messages so she can read them on her local machine. This model has the advantage of simplicity, but it does not provide many features that are increasingly in demand today, such as keeping track of the status of messages and allowing access from many client devices simultaneously. To provide better control over how mail is accessed and managed, we must use either the online or disconnected access models. IMAP was created to allow these access models to be used; it provides rich functionality and flexibility for the TCP/IP email user.

> 离线邮箱访问模型提供了大多数用户所需的基本邮件访问功能。使用流行的 POP3，用户可以访问自己的邮箱并检索消息，以便在本地机器上阅读。这种模型的优点是简单，但它不提供当今需求日益增长的许多特性，例如跟踪消息状态以及允许从多台客户端设备同时访问。为了更好地控制邮件的访问和管理方式，我们必须使用在线访问模型或断开式访问模型。IMAP 正是为了支持这些访问模型而创建的；它为 TCP/IP 电子邮件用户提供了丰富的功能和灵活性。

> **[Related Information / 相关信息]** The main price that IMAP pays for having a much richer set of functionality than POP is much more complexity. In this section, I have described IMAP in approximately the same level of detail that I did earlier for POP. Please see the appropriate RFC documents for the full description of the protocol and more discussion of some of its nuances, particularly the syntax of the many commands and parameters, which would take dozens of pages to cover fully here.
>
> IMAP 为拥有比 POP 丰富得多的功能集所付出的主要代价是复杂性大大增加。在本节中，我以与前面介绍 POP 大致相同的详细程度描述 IMAP。请参阅相应的 RFC 文档以获取该协议的完整描述以及对其部分细微差别的更多讨论，特别是众多命令和参数的语法，若在此处完整涵盖将需要数十页篇幅。

### IMAP Overview, History, Versions, and Standards / IMAP 概述、历史、版本与标准

POP3 has become the most popular protocol for accessing TCP/IP mailboxes, not because of its rich functionality, but in spite of its lack of functionality. POP implements the offline mail access model, where mail is retrieved and then deleted from the server where the mailbox resides, so it can be used on a local machine. Millions of people use POP3 every day to access incoming mail. Unfortunately, due to the way the offline access model works, POP3 cannot be used for much else.

> POP3 成为访问 TCP/IP 邮箱最流行的协议，并非因为它功能丰富，而恰恰是在它功能匮乏的情况下实现的。POP 实现了离线邮件访问模型，即从存放邮箱的服务器检索并删除邮件，以便在本地机器上使用。每天有数百万人使用 POP3 访问收到的邮件。遗憾的是，由于离线访问模型的工作方式，POP3 几乎无法用于其他用途。

The online model is the one we would use in an ideal world, in which we all would be always connected to the Internet all the time. Offline access is a necessity, however, because most user client machines are connected to the Internet only periodically. The transfer of mail from the server to a client machine removes the requirement that we be online to perform mail functions, but it costs us the benefits of central mail storage on the server.

> 在我们所有人始终保持互联网连接的理想世界中，在线模型才是我们会使用的模型。然而，由于大多数用户客户端机器只是定期连接互联网，离线访问成了一种必然需要。将邮件从服务器传输到客户端机器虽然消除了执行邮件功能时必须在线的要求，却让我们失去了在服务器上集中存储邮件的好处。

This may seem counterintuitive: how can it be better to have mail stored on some remote server rather than on our local computer? The main reason for this is flexibility of access. One of the biggest problems with offline access using POP3 is that mail is transferred permanently from a central server to one client machine. This is fine as long as an individual uses only that one machine, but what if the person has separate work and home computers or travels a great deal? And what about a mailbox shared by many users? These concerns have become more and more important in recent years.

> 这看起来可能有些有违直觉：将邮件存储在某台远程服务器上，怎么会比存储在我们本地计算机上更好呢？这背后的主要原因是访问的灵活性。使用 POP3 进行离线访问的最大问题之一是，邮件从中央服务器永久传输到了某一台客户端机器上。只要个人只使用那一台机器，这倒没什么问题；但如果这个人有分开的工作电脑和家用电脑，或者经常出差呢？还有由多个用户共享的邮箱又怎么办呢？这些问题在近年来变得越来越重要。

Another issue is data security and safety. Mail servers run by Internet service providers (ISPs) are usually located in professionally managed data centers. They are carefully controlled and monitored, and backups occur on a routine basis. Most people do not take this sort of care with their own PCs and Macs, nor do they back up their data routinely. So, it’s less likely that people will lose mail that on the server.

> 另一个问题是数据安全与可靠性。互联网服务提供商（ISP）运行的邮件服务器通常位于专业管理的数据中心内。它们受到严密的控制和监控，并会定期进行备份。大多数人不会这样精心地维护自己的 PC 和 Mac，也不会定期备份数据。因此，人们丢失存储在服务器上的邮件的可能性更小。

Of course, we still have the problem of not wanting to force users to be online all the time to access their mail. The solution is the disconnected mailbox access model, which marries the benefits of online and offline access. Mail is retrieved for local use as in the offline model, so the user does not need to be connected to the server continuously. However, changes made to the mailbox are synchronized between the client and the server. The mail remains on the server, where it can be accessed from a different client in the future, and the server acts as a permanent home base for the user’s mail.

> 当然，我们仍然面临不想强迫用户一直在线才能访问邮件的问题。解决方案是断开式邮箱访问模型，它将在线访问和离线访问的优点结合在了一起。像离线模型一样，邮件会被检索到本地使用，因此用户无需持续连接到服务器。然而，对邮箱所做的更改会在客户端和服务器之间同步。邮件保留在服务器上，未来可以从其他客户端进行访问，服务器充当用户邮件的永久大本营。

Recognizing these benefits, developers made some attempts to implement POP using the disconnected access model. Typically, this was done by using POP commands to retrieve mail but still leave it on the server, which is an option in many client programs. This works, but only to a limited extent; for example, keeping track of which messages are new or old becomes an issue when they are both retrieved and left on the server. POP simply lacks the features required for proper disconnected access because it was not designed for it.

> 认识到这些好处后，开发者曾尝试使用断开式访问模型来实现 POP。通常的做法是使用 POP 命令检索邮件但仍将其保留在服务器上，这是许多客户端程序都提供的一个选项。这样做虽然可行，但程度非常有限；例如，当邮件既被检索又留在服务器上时，跟踪哪些消息是新的、哪些是旧的就会成为一个问题。POP 根本缺乏正确实现断开式访问所需的功能，因为它并不是为此而设计的。

In the mid-1980s, development began at Stanford University on a new protocol that would provide a more capable way of accessing user mailboxes. The result was the Interactive Mail Access Protocol, later renamed the Internet Message Access Protocol (IMAP).

> 20 世纪 80 年代中期，斯坦福大学开始开发一种新协议，旨在提供一种功能更强大的用户邮箱访问方式。其成果就是交互式邮件访问协议（Interactive Mail Access Protocol），后来更名为互联网消息访问协议（IMAP）。

### IMAP Features / IMAP 特性

IMAP was designed for the specific purpose of providing flexibility in how users access email messages. It, in fact, can operate in all three of the access modes: online, offline, and disconnected access. Of these, the online and disconnected access modes are of interest to most users of the protocol; offline access is similar tohow POP works.

> IMAP 是专门为了给用户提供访问电子邮件消息的灵活性而设计的。事实上，它可以在所有三种访问模式下运行：在线、离线和断开式访问。在这三种模式中，大多数协议用户最感兴趣的是在线和断开式访问模式；而离线访问则与 POP 的工作方式类似。

IMAP allows a user to do all of the following:

> IMAP 允许用户执行以下所有操作：

- Access and retrieve mail from a remote server so it can be used locally while retaining it on the server.

> - 从远程服务器访问和检索邮件以便在本地使用，同时将其保留在服务器上。

- Set message flags so that the user can keep track of which messages he has already seen, already answered, and so on.

> - 设置消息标志，以便用户跟踪哪些消息已经查看、已经回复等。

- Manage multiple mailboxes and transfer messages from one mailbox to another. You can organize mail into categories, which is useful for those working on multiple projects or those who are on various mailing lists.

> - 管理多个邮箱，并将消息从一个邮箱转移到另一个邮箱。你可以将邮件按类别组织起来，这对于同时处理多个项目或订阅了多个邮件列表的用户非常有用。

- Determine information about a message prior to downloading it, to decide whether or not to retrieve it.

> - 在下载消息之前先获取其相关信息，以决定是否检索该消息。

- Download only portions of a message, such as one body part from a MIME multipart message. This can be quite helpful in cases where large multimedia files are combined with short text elements in a single message.

> - 仅下载消息的一部分，例如 MIME 多部分消息中的某一个正文部分。当大型多媒体文件与简短文本元素组合在同一条消息中时，这非常有用。

- Manage documents other than email. For example, IMAP can be used to access Usenet messages.

> - 管理电子邮件以外的文档。例如，IMAP 可用于访问 Usenet 消息。

Of course, there are some disadvantages to IMAP, but not many. One disadvantage is that it is more complex, but it’s really not that complex, and the protocol has been around for enough years that this is not a big issue. The most important sticking point with IMAP is simply that it is used less commonly than POP, so providers that support it are not as easy to find as those that support POP. This is changing, however, as more people discover IMAP’s benefits.

> 当然，IMAP 也有一些缺点，但并不多。一个缺点是它更复杂，但其实也没有那么复杂，而且该协议已经存在很多年了，这已经不是什么大问题。IMAP 最主要的障碍仅仅是它的普及程度不如 POP，因此支持它的服务提供商不如支持 POP 的那样容易找到。不过，随着越来越多的人发现 IMAP 的优势，这种情况正在发生改变。

> **[Key Concept / 核心概念]** POP is popular because of its simplicity and long history, but it has few features and normally supports only the rather limited offline mail access method. To provide more flexibility for users in how they access, retrieve, and work with email messages, IMAP was developed. IMAP is used primarily in the online and disconnected access models. It allows users to access mail from many different devices, manage multiple mailboxes, select only certain messages for downloading, and much more. Due to its many capabilities, it is growing in popularity.
>
> POP 因其简单性和悠久历史而广受欢迎，但它的功能很少，通常只支持相当受限的离线邮件访问方法。为了给用户访问、检索和处理电子邮件消息提供更大的灵活性，IMAP 应运而生。IMAP 主要用于在线访问模型和断开式访问模型。它允许用户从多台不同的设备访问邮件、管理多个邮箱、仅选择特定消息进行下载等等。由于其功能强大，IMAP 正变得越来越受欢迎。

### IMAP History and Standards / IMAP 历史与标准

IMAP has had a rather interesting history—interesting in the sense that the normal orderly development process that is used for most TCP/IP protocols broke down. The result wasn’t quite as bad as the chaos that occurred in the development of SNMP version 2 (see Chapter 65), but it was still unusual.

> IMAP 的历史相当有趣——有趣是指大多数 TCP/IP 协议所遵循的正常有序的开发流程在它身上出现了中断。结果虽然没有像 SNMP 版本 2 开发过程中出现的混乱（见第 65 章）那么糟糕，但仍然很不寻常。

The first version of IMAP formally documented as an Internet standard was IMAP version 2 (IMAP2) in RFC 1064, published in July 1988. This was updated in RFC 1176, August 1990, retaining the same version number. However, it seems that

> 第一个作为互联网标准正式记录的 IMAP 版本是 1988 年 7 月在 RFC 1064 中发布的 IMAP 版本 2（IMAP2）。1990 年 8 月，它在 RFC 1176 中进行了更新，并保留了相同的版本号。然而，似乎……

some of the people involved with IMAP were not pleased with RFC 1176, so they created a new document defining version 3 of IMAP (IMAP3): RFC 1203, published in February 1991. This is described by its authors as a “counter proposal.” For whatever reason, however, IMAP3 was never accepted by the marketplace. Instead, people kept using IMAP2 for a while. An extension to the protocol was later created, called IMAP2bis, which added support for Multipurpose Internet Mail Extensions (MIME) to IMAP. This was an important development due to the usefulness of MIME, and many implementations of IMAP2bis were created. Despite this, for some reason IMAP2bis was never published as an RFC. This may have been due to the problems associated with the publishing of IMAP3.

> 一些参与 IMAP 开发的人对 RFC 1176 并不满意，因此他们编写了一份定义 IMAP 第 3 版（IMAP3）的新文档：RFC 1203，发布于 1991 年 2 月。其作者将其描述为一份“反提案”。然而，无论出于何种原因，IMAP3 从未被市场所接受。相反，人们在一段时间内继续使用 IMAP2。后来为该协议创建了一个名为 IMAP2bis 的扩展，为 IMAP 添加了对多用途互联网邮件扩展（MIME）的支持。由于 MIME 非常实用，这是一项重要的发展，并产生了许多 IMAP2bis 实现。尽管如此，出于某种原因，IMAP2bis 从未作为 RFC 发布。这可能是由于与发布 IMAP3 相关的问题所致。

> **[Note / 说明]** *bis* is a Latin word meaning *again*. It is sometimes used to differentiate changed technical documents from their previous versions when no official new version number is allocated.
>
> *bis* 是一个拉丁语单词，意为“再次”。当没有分配官方新版本号时，有时会用它来区分已修改的技术文档及其先前版本。

In December 1994, IMAP version 4 (IMAP4) was published in two RFCs: RFC 1730 describing the main protocol, and RFC 1731 describing authentication mechanisms for IMAP4. IMAP4 is the current version of IMAP that is widely used today. It continues to be refined; the latest specific version is actually called version 4rev1 (IMAP4rev1), defined in RFC 2060, and then most recently by RFC 3501. Most people still just call this IMAP4, and that’s what I will do in the rest of this section.

> 1994 年 12 月，IMAP 第 4 版（IMAP4）在两份 RFC 中发布：RFC 1730 描述主协议，RFC 1731 描述 IMAP4 的认证机制。IMAP4 是当今广泛使用的 IMAP 当前版本。它一直在不断完善；最新的具体版本实际上称为 4rev1 版（IMAP4rev1），定义于 RFC 2060，最近则由 RFC 3501 定义。大多数人仍然只称其为 IMAP4，在本节的其余部分我也将这样称呼它。

### IMAP General Operation / IMAP 常规操作

IMAP4 is a standard client/server protocol like POP3 and most other TCP/IP application protocols. For the protocol to function, an IMAP4 server must be operating on the server where user mailboxes are located. Again, as with POP3, this does not necessarily need to be the same physical server that provides SMTP service. The mailbox must in some way be made accessible to both SMTP for incoming mail, and to IMAP4 for message retrieval and modification. A mechanism for ensuring exclusive access to avoid interference between the various protocols is also needed.

> 与 POP3 和大多数其他 TCP/IP 应用层协议一样，IMAP4 是一种标准的客户端/服务器协议。为了使该协议正常工作，必须在用户邮箱所在的服务器上运行 IMAP4 服务器。同样，与 POP3 一样，这不一定需要是提供 SMTP 服务的同一台物理服务器。邮箱必须以某种方式同时可供 SMTP（用于接收传入邮件）和 IMAP4（用于邮件检索和修改）访问。此外，还需要一种确保独占访问的机制，以避免各种协议之间的相互干扰。

IMAP4 uses the Transmission Control Protocol (TCP) for communication. This ensures that all commands and data are sent reliably and received in the correct order. IMAP4 servers listen on well-known port number 143 for incoming connection requests from IMAP4 clients. After a TCP connection is established, the IMAP4 session begins.

> IMAP4 使用传输控制协议（TCP）进行通信。这确保了所有命令和数据都能可靠发送并按正确顺序接收。IMAP4 服务器在知名端口号 143 上侦听来自 IMAP4 客户端的传入连接请求。建立 TCP 连接后，IMAP4 会话便开始。

### IMAP Session States / IMAP 会话状态

The session between an IMAP4 client and server is described in the IMAP standards using an FSM. Again, this is similar to how POP3 operates, except that IMAP4 is a bit more complex. Its FSM defines four states instead of three, and where a POP3 session is linear (going through each state only once) in IMAP4 the session is not. However, the state flow is still fairly straightforward, mostly following a logical sequence from one state to the next. The IMAP FSM is illustrated in Figure 78-4.

> IMAP 标准使用有限状态机（FSM）来描述 IMAP4 客户端与服务器之间的会话。同样，这与 POP3 的工作方式类似，只是 IMAP4 稍微复杂一些。它的 FSM 定义了四个状态而不是三个，而且 POP3 会话是线性的（每个状态只经过一次），而 IMAP4 中的会话则不是。不过，状态流转仍然相当直观，主要遵循从一个状态到下一个状态的逻辑顺序。IMAP FSM 如图 78-4 所示。

![Figure 78-4: IMAP FSM / 图 78-4：IMAP 有限状态机](images/fig_78_4.png)

*Figure 78-4: IMAP FSM The IMAP FSM is slightly more complex than that of POP (shown in Figure 78-1) but it’s still rather straightforward. Once the TCP connection is made between client and server, the Not Authenticated state is entered; after successful authorization, the session moves to the Authenticated state. The session may move between Authenticated and Selected several times, as different mailboxes are selected for use and then closed when no longer needed. From any state the session may be terminated, entering the Logout state.*

> *图 78-4：IMAP FSM。IMAP 的有限状态机比 POP 的有限状态机（如图 78-1 所示）略微复杂，但仍相当直观。客户端和服务器之间一旦建立 TCP 连接，就会进入未认证状态（Not Authenticated）；授权成功后，会话转入已认证状态（Authenticated）。随着不同邮箱被选中使用并在不再需要时关闭，会话可能会在已认证状态和已选定状态（Selected）之间多次切换。从任何状态都可以终止会话，进入注销状态（Logout）。*

The following are the IMAP states, in the usual sequence in which they occur for a session:

> 以下是 IMAP 的各个状态，按其在会话中通常出现的顺序排列：

1. **Not Authenticated State** The session normally begins in this state after a TCP connection is established, unless the special IMAP preauthentication feature has been used (we’ll get to this feature shortly). At this point, the client cannot really do much aside from providing authentication information so it can move to the next state.

> 1. **未认证状态（Not Authenticated State）**：在建立 TCP 连接后，会话通常以此状态开始，除非使用了特殊的 IMAP 预认证功能（我们稍后会介绍此功能）。此时，客户端除了提供认证信息以便进入下一个状态外，几乎无法执行任何操作。

2. **Authenticated State** The client has completed authentication, either through an authentication process in the prior state or through preauthentication. The client is now allowed to perform operations on whole mailboxes. The client must select a mailbox before individual message operations are permitted.

> 2. **已认证状态（Authenticated State）**：客户端已通过前一状态的认证过程或通过预认证完成了认证。现在允许客户端对整个邮箱执行操作。在允许对单个邮件进行操作之前，客户端必须先选择一个邮箱。

3. **Selected State** After a mailbox has been chosen, the client is allowed to access and manipulate individual messages within the mailbox. When the client is finished with the current mailbox, it can close it and return to the Authenticated state to select a new one to work with, or it can log out to end the session.

> 3. **已选定状态（Selected State）**：选定某个邮箱后，客户端被允许访问和操作该邮箱中的单个邮件。当客户端处理完当前邮箱后，可以将其关闭并返回到已认证状态以选择新邮箱进行处理，也可以注销以结束会话。

4. **Logout State** The client may issue a Logout command from any of the other states to request that the IMAP session be ended. The session may also enter this state if the session inactivity timer expires. The server sends a response, and the connection is terminated.

> 4. **注销状态（Logout State）**：客户端可以从任何其他状态发出注销（Logout）命令，以请求结束 IMAP 会话。如果会话非活动计时器到期，会话也可能会进入此状态。服务器发送响应，然后连接终止。

> **[Key Concept / 核心概念]** IMAP is a client/server application, and an IMAP session begins with the client making a TCP connection to the server. The session then normally starts in the Not Authenticated state and remains there until successful authentication. In the Authenticated state, the client may perform operations on whole mailboxes, but a mailbox must be selected to transition to the Selected state, where individual messages can be manipulated. The client can work with many mailboxes by selecting each one in turn; it then logs out from the server.
>
> IMAP 是一种客户端/服务器应用程序，IMAP 会话从客户端向服务器建立 TCP 连接开始。随后，会话通常在未认证状态开始，并保持在该状态直至成功认证。在已认证状态下，客户端可以对整个邮箱执行操作，但必须选择一个邮箱才能转换到已选定状态，从而对单个邮件进行操作。客户端可以通过依次选择每个邮箱来处理多个邮箱；完成后，它从服务器注销。

Of the four IMAP states, only the first three are interactive, meaning states in which commands are actively issued by the client and responses provided by the server. Some IMAP commands can be used while the session is in any state; others are state-specific.

> 在 IMAP 的四个状态中，只有前三个是交互式的，即客户端主动发出命令、服务器提供响应的状态。某些 IMAP 命令可以在会话处于任何状态时使用；其他命令则特定于某些状态。

#### Session Establishment and Greeting / 会话建立与问候

The server determines in which state the IMAP session begins and sends a greeting message to tell the client the session is established and indicate which state it is in. Normally, the server will begin the session in the Not Authenticated state. This is conveyed to the client with the normal OK greeting message, such as this:

> 服务器决定 IMAP 会话从哪个状态开始，并发送一条问候消息来告知客户端会话已建立，并指明当前所处的状态。通常，服务器会在未认证状态下开始会话。这通过普通的 OK 问候消息传达给客户端，例如：

```
* OK <server-name> server ready
```

> ```
> * OK <server-name> server ready
> ```

#### Preauthentication / 预认证

In certain circumstances, a server may already know the identity of the client, perhaps as a result of some external authentication mechanism not part of the IMAP protocol. In this case, a special greeting is used:

> 在某些情况下，服务器可能已经知道客户端的身份，这可能是通过某种不属于 IMAP 协议一部分的外部认证机制实现的。在这种情况下，会使用一条特殊的问候消息：

```
* PREAUTH <server-name> server ready, logged in as <user-name>
```

> ```
> * PREAUTH <server-name> server ready, logged in as <user-name>
> ```

This tells the client that it is already in the Authenticated state.

> 这会告知客户端它已经处于已认证状态。

If the server decides for whatever reason not to accept a new session from the client, it can respond with a BYE response, instead of OK or PREAUTH, and close the TCP connection.

> 如果服务器出于某种原因决定不接受来自客户端的新会话，它可以回复 BYE 响应（而不是 OK 或 PREAUTH），并关闭 TCP 连接。

### IMAP Commands, Results, and Responses / IMAP 命令、结果与响应

Once an IMAP session is established, all communication between the client and server takes place in the form of commands sent by the client and responses returned by the server. Like POP3, commands and responses are sent as strings of ASCII text and terminated with a CRLF sequence, making them compatible with the way data is sent using the Telnet Protocol. However, IMAP has a few differences from POP and many other TCP/IP application protocols.

> 一旦建立了 IMAP 会话，客户端与服务器之间的所有通信都以客户端发送命令、服务器返回响应的形式进行。与 POP3 一样，命令和响应以 ASCII 文本字符串的形式发送，并以 CRLF 序列结尾，使其与使用 Telnet 协议发送数据的方式兼容。不过，IMAP 与 POP 以及许多其他 TCP/IP 应用层协议相比存在一些差异。

The first interesting thing about IMAP commands is that most are not abbreviated into codes of three or four letters—they are spelled out in full. So where POP3 has a STAT command, the command in IMAP is called STATUS. Commands are normally shown in uppercase, as I do in this book, but they are case-insensitive.

> IMAP 命令的第一个有趣之处在于，大多数命令并没有缩写成三到四个字母的代码，而是完整拼写出来的。因此，在 POP3 中称为 STAT 的命令，在 IMAP 中称为 STATUS。命令通常以大写形式显示（本书中也是如此），但它们不区分大小写。

IMAP also uses an interesting system of command tagging to match client commands explicitly with certain server responses. Each time a client sends a command, it prefixes it with a tag that is unique for the particular session. The tags are usually short strings with a monotonically increasing number in them; the examples in the IMAP standards have the first command tagged a0001, the second a0002, and so on. That said, as long as each command is uniquely labeled, it doesn’t matter what tagging scheme is used. When the server needs to send a response that is specific to a command, it tags the reply with the appropriate command tag. Not all replies are tagged, however.

> IMAP 还使用了一套有趣的命令标记（command tagging）系统，用于将客户端命令与特定的服务器响应显式匹配起来。每次客户端发送命令时，都会在命令前加上一个对于该特定会话唯一的标签。这些标签通常是包含单调递增数字的短字符串；IMAP 标准中的示例将第一个命令标记为 a0001，第二个标记为 a0002，依此类推。话虽如此，只要每个命令都得到唯一标识，使用哪种标记方案并不重要。当服务器需要发送特定于某个命令的响应时，它会用相应的命令标签标记该回复。不过，并非所有回复都会带有标签。

The standard doesn’t state explicitly why this tagging scheme is needed, but I believe it is probably related to IMAP’s multiple command feature. IMAP clients are allowed to send a sequence of commands to the server to be processed, rather than sending commands only one at a time. This can improve performance when certain commands would take a long time to complete. The only restriction is that the commands must be independent enough that the result of executing them all would be the same, regardless of the order in which they were processed. For example, sending a command to read a particular entity in combination with a command to store a value into the same entity is not allowed.

> 标准中并没有明确说明为什么需要这种标记方案，但我认为这可能与 IMAP 的多命令功能有关。允许 IMAP 客户端向服务器发送一系列命令进行处理，而不必一次只发送一个命令。当某些命令需要很长时间才能完成时，这可以提高性能。唯一的限制是，这些命令必须足够独立，以至于无论按何种顺序处理它们，执行所有命令的结果都是相同的。例如，不允许同时发送一条读取某个特定实体的命令和一条向同一实体存储值的命令。

> **[Key Concept / 核心概念]** IMAP tags its commands with a unique identifier. These tags can then be used in replies by the server to match replies with the commands to which they correspond. This enables multiple commands to be sent to an IMAP server in succession.
>
> IMAP 使用唯一标识符为其命令打标签。服务器随后可以在回复中使用这些标签，将回复与其对应的命令相匹配。这使得客户端能够向 IMAP 服务器连续发送多条命令。

#### Command Groups / 命令组

IMAP commands are organized into groups based on which session states the IMAP session may be in when they are used:

> IMAP 命令根据使用它们时 IMAP 会话可能所处的状态被划分为不同的组：

**“Any State” Commands** A small number of commands that can be used at any time during an IMAP session.

> **“任意状态”命令（“Any State” Commands）**：少量可在 IMAP 会话期间的任何时间使用的命令。

**Not Authenticated State Commands** Commands that can be used only in the Not Authenticated state. They are usually used for authentication, of course.

> **未认证状态命令（Not Authenticated State Commands）**：只能在未认证状态下使用的命令。当然，它们通常用于身份认证。

**Authenticated State Commands** Commands used to perform various actions on mailboxes. (Note that despite the name, these commands can also be used in the Selected state.)

> **已认证状态命令（Authenticated State Commands）**：用于对邮箱执行各种操作的命令。（请注意，尽管名称如此，这些命令也可以在已选定状态下使用。）

**Selected State** A set of commands for accessing and manipulating individual messages that can be used only in the Selected state.

> **已选定状态命令（Selected State）**：一组用于访问和操作单个邮件的命令，只能在已选定状态下使用。

The reason for having the distinct Authenticated and Selected states and command groups is that IMAP is designed specifically to enable the manipulation of multiple mailboxes. After the session starts and the client is authenticated, the client is allowed to issue commands that work with entire mailboxes. However, it may not issue commands that manipulate individual messages until it tells the server which mailbox it wants to work with, which puts it in the Selected state. The client can also issue mailbox commands from the Selected state.

> 之所以要区分已认证状态和已选定状态以及相应的命令组，是因为 IMAP 是专门为支持多邮箱操作而设计的。会话开始且客户端通过认证后，客户端被允许发出处理整个邮箱的命令。但是，在它告知服务器要操作哪个邮箱（这将使其进入已选定状态）之前，它不能发出操作单个邮件的命令。客户端也可以在已选定状态下发出邮箱命令。

> **[Note / 说明]** In addition to these four state groups, the standard also defines an extension mechanism that allows new commands to be defined. These must begin with the letter X.
>
> 除了这四个状态组之外，该标准还定义了一种允许定义新命令的扩展机制。这些命令必须以字母 X 开头。

#### “Any State” Commands / “任意状态”命令

Table 78-2 describes the IMAP “any state” commands, which can be used whenever needed.

> 表 78-2 描述了 IMAP 的“任意状态”命令，这些命令可以在需要时随时使用。

![Table 78-2: IMAP "Any State" Commands / 表 78-2：IMAP“任意状态”命令](images/table_78_2.png)

#### Results and Responses / 结果与响应

Each command sent by the IMAP client elicits some sort of reaction from the IMAP server. The server takes action based on what the client requested and then returns one or more text strings to indicate what occurred. The server can send two types of replies after a command is received:

> IMAP 客户端发送的每条命令都会引起 IMAP 服务器的某种反应。服务器根据客户端的请求采取行动，然后返回一个或多个文本字符串来表明发生了什么。服务器在收到命令后可以发送两种类型的回复：

**Result** A reply usually indicating the status or disposition of a command. It may be tagged with the command tag of the command whose result it is communicating, or it may be a general message that is not tagged.

> **结果（Result）**：通常用于指示命令状态或处理结果的回复。它可能带有其所传达结果的对应命令标签，也可能是一条不带标签的通用消息。

**Response** Any type of information that is being sent by the server to the client. It is usually not tagged with a command tag and is not specifically intended to indicate server status.

> **响应（Response）**：服务器发送给客户端的任何类型的信息。它通常不带命令标签，也不是专门用来指示服务器状态的。

> **[Note / 说明]** The IMAP standards sometimes use the terms *result*, *response*, and *reply* in a manner that I find to be inconsistent. Watch out for this if you examine the IMAP RFCs.
>
> 我发现 IMAP 标准有时对 *result*（结果）、*response*（响应）和 *reply*（回复）这三个术语的使用并不一致。如果你查阅 IMAP 的 RFC 文档，请注意这一点。

> **[Key Concept / 核心概念]** IMAP servers issue two basic types of replies to client commands: results are replies that indicate the success, failure, or status of a command; responses are general replies containing many different types of information that the server needs to send to the client.
>
> IMAP 服务器对客户端命令发出两种基本类型的回复：结果（result）是表明命令成功、失败或状态的回复；响应（response）是包含服务器需要发送给客户端的许多不同类型信息的通用回复。

#### Result Codes / 结果码

Three main result codes are sent in reply to a command, and two special ones are used in certain circumstances:

> 在回复命令时会发送三个主要结果码，并在特定情况下使用两个特殊结果码：

**OK** A positive result to a command, usually sent with the tag of the command that was successful. May be sent untagged in the server’s initial greeting when a session starts.

> **OK**：命令的正面结果，通常与已成功执行的命令的标签一起发送。也可以在会话开始时在服务器的初始问候消息中不带标签地发送。

**NO** A negative result to a command. When tagged, indicates the command failed; when untagged, serves as a general warning message about some situation on theserver.

> **NO**：命令的负面结果。带标签时，表示命令执行失败；不带标签时，用作有关服务器上某种情况的常规警告消息。

**BAD** Indicates an error message. It is tagged when the error is directly related to a command that has been sent and otherwise is untagged.

> **BAD**：表示错误消息。当错误与已发送的命令直接相关时会带标签，否则不带标签。

**PREAUTH** An untagged message sent at the start of a session to indicate that no authentication is required; the session goes directly to the Authenticated state.

> **PREAUTH**：在会话开始时发送的不带标签的消息，表示无需认证；会话直接进入已认证状态。

**BYE** Sent when the server is about to close the connection. It is always untagged and is sent in reply to a Logout command or when the connection is to be closed for any other reason.

> **BYE**：当服务器即将关闭连接时发送。它始终不带标签，用于回复注销命令，或在因任何其他原因关闭连接时发送。

#### Response Codes / 响应码

In contrast to results, responses are used to communicate a wide variety of information to the client device. Responses normally include descriptive text that provides details about what is being communicated. They may be sent either directly in reply to a command or incidentally to one. An example of the latter case would be if a new message arrives in a mailbox during a session. In this case, the server will convey this information unilaterally at its first opportunity, regardless of what command was recently sent.

> 与结果不同，响应（response）用于向客户端设备传达各种各样的信息。响应通常包含描述性文本，提供所传达内容的详细信息。它们既可以直接作为命令的回复发送，也可以附带于某个命令发送。后一种情况的一个例子是，如果在会话期间有新邮件到达邮箱，服务器将不管最近发送了什么命令，在第一时间单方面传达此信息。

The following are the response codes defined by the IMAP standard:

> 以下是 IMAP 标准定义的响应码：

**ALERT** An alert message to be sent to the human user of the IMAP client to inform him of something important.

> **ALERT**：发送给 IMAP 客户端人类用户的警报消息，用于通知其重要事项。

**BADCHARSET** Sent when a search fails due to use of an unsupported characterset.

> **BADCHARSET**：当由于使用了不支持的字符集而导致搜索失败时发送。

**CAPABILITY** A list of server capabilities may be sent as part of the initial server greeting so the CAPABILITY command does not need to be used.

> **CAPABILITY**：服务器功能列表可以作为初始服务器问候语的一部分发送，这样就不需要再使用 CAPABILITY 命令。

**PARSE** Sent when an error occurs parsing the headers or MIME content of an email message.

> **PARSE**：当解析电子邮件的标头或 MIME 内容时发生错误时发送。

**PERMANENTFLAGS** Communicates a list of message status flags that the client is allowed to manipulate.

> **PERMANENTFLAGS**：传达允许客户端操作的邮件状态标志列表。

**READ-ONLY** Tells the client that the mailbox is accessible only in a read-only mode.

> **READ-ONLY**：告知客户端该邮箱仅以只读模式可访问。

**READ-WRITE** Tells the client that the mailbox is accessible in read-write mode.

> **READ-WRITE**：告知客户端该邮箱以读写模式可访问。

**TRYCREATE** Sent when an APPEND or COPY command fails due to the target mailbox not existing, to suggest to the client that it try creating the mailbox first.

> **TRYCREATE**：当 APPEND 或 COPY 命令因目标邮箱不存在而失败时发送，用于建议客户端先尝试创建该邮箱。

**UIDNEXT** Sent with a decimal number that specifies the next unique identifier value to use in an operation. These identifiers allow each message to be uniquely identified.

> **UIDNEXT**：随一个十进制数一起发送，指定要在操作中使用的下一个唯一标识符值。这些标识符用于唯一地标识每封邮件。

**UIDVALIDITY** Sent with a decimal number that specifies the unique identifier validity value, used to confirm valid UID values.

> **UIDVALIDITY**：随一个十进制数一起发送，指定唯一标识符有效性值，用于确认 UID 值是否有效。

**UNSEEN** Sent with a decimal number that tells the client the message that is flagged as not yet seen (a new message).

> **UNSEEN**：随一个十进制数一起发送，告知客户端被标记为尚未查看的邮件（新邮件）的编号。

### IMAP Not Authenticated State: User Authentication Process and Commands / IMAP 未认证状态：用户认证过程与命令

An IMAP4 session begins with an IMAP4 client establishing a TCP connection with an IMAP4 server. Under normal circumstances, the IMAP4 server has no idea who the client is, and therefore starts the session in the Not Authenticated state. For security reasons, the client is not allowed to do anything until it is authenticated. Thus, the only purpose of this state is to allow the client to present valid credentials so the session can move on to the Authenticated state.

> IMAP4 会话从 IMAP4 客户端与 IMAP4 服务器建立 TCP 连接开始。在正常情况下，IMAP4 服务器不知道客户端是谁，因此会在未认证状态下启动会话。出于安全原因，在客户端通过认证之前，不允许它执行任何操作。因此，此状态的唯一目的是允许客户端提供有效凭据，以便会话可以进入已认证状态。

#### IMAP Authentication Methods / IMAP 认证方法

The IMAP4 standard defines three different mechanisms by which a client may authenticate itself. These are implemented using one or more of the three different commands allowed only in the Not Authenticated state, which are shown in Table 78-3.

> IMAP4 标准定义了客户端进行自我认证的三种不同机制。这些机制通过仅在未认证状态下允许的三条不同命令中的一条或多条来实现，如表 78-3 所示。

![Table 78-3: IMAP Not Authenticated State Commands / 表 78-3：IMAP 未认证状态命令](images/table_78_3.png)

In response to a LOGIN or AUTHENTICATE command, the server will send an OK message if the authentication was successful, and then transition to the Authenticated state. It will send a NO response if authentication failed due to incorrect information. The client can then try another method of authenticating or terminate the session with the LOGOUT command.

> 在响应 LOGIN 或 AUTHENTICATE 命令时，如果认证成功，服务器将发送 OK 消息，然后转换到已认证状态。如果由于信息不正确导致认证失败，它将发送 NO 响应。客户端随后可以尝试其他认证方法，或者使用 LOGOUT 命令终止会话。

The three authentication methods are as follows:

> 这三种认证方法如下：

**Plain Login** This is the typical user name/password technique, using the LOGIN command by itself. This is similar to the simple scheme used in POP3, except that in IMAP4 one command is used to send both the user name and password. Since the command and parameters are sent in plain text, this is by far the least secure method of authentication and is not recommended by the standard unless some other means is used in conjunction.

> **明文登录（Plain Login）**：这是典型的用户名/密码技术，单独使用 LOGIN 命令。这与 POP3 中使用的简单方案类似，只是在 IMAP4 中使用一条命令同时发送用户名和密码。由于命令和参数是以明文形式发送的，因此这是迄今为止最不安全的认证方法，除非配合其他手段使用，否则标准不推荐使用。

**TLS Login** This is a secure login where the Transport Layer Security (TLS) protocol is first enabled with the STARTTLS command, and then the LOGIN command can be used securely. Note that STARTTLS only causes the TLS negotiation to begin and does not itself cause the IMAP client to be authenticated. Either LOGIN or AUTHENTICATE must still be used.

> **TLS 登录（TLS Login）**：这是一种安全登录方式，首先通过 STARTTLS 命令启用传输层安全（TLS）协议，然后再安全地使用 LOGIN 命令。请注意，STARTTLS 仅启动 TLS 协商，其本身并不会使 IMAP 客户端完成认证。之后仍然必须使用 LOGIN 或 AUTHENTICATE 命令。

**Negotiated Authentication Method** The AUTHENTICATE command allows the client and server to use any authentication scheme that they both support. The server may indicate which schemes it supports in response to a CAPABILITY command. After specifying the authentication mechanism to be used, the server and client exchange authentication information as required by the mechanism specified. This may require one or more additional lines of data to be sent.

> **协商认证方法（Negotiated Authentication Method）**：AUTHENTICATE 命令允许客户端和服务器使用双方都支持的任何认证方案。服务器可以在响应 CAPABILITY 命令时指明其支持的方案。在指定要使用的认证机制后，服务器和客户端会按该机制的要求交换认证信息。这可能需要发送一行或多行额外的数据。

> **[Key Concept / 核心概念]** IMAP supports three basic types of authentication: a plain user name/password login, authentication using the Transport Layer Security (TLS) protocol, or the negotiation of some other authentication method between the client and server. In some cases, the IMAP server may choose to preauthenticate clients that it is able to identify reliably; in which case, the Not Authenticated state is skipped entirely.
>
> IMAP 支持三种基本的认证类型：明文用户名/密码登录、使用传输层安全（TLS）协议进行的认证，或者在客户端与服务器之间协商其他认证方法。在某些情况下，IMAP 服务器可能会选择对它能够可靠识别的客户端进行预认证；在这种情形下，未认证状态将被完全跳过。

### IMAP Authenticated State: Mailbox Manipulation/Selection Process and Commands / IMAP 已认证状态：邮箱操作/选择过程与命令

In the normal progression of an IMAP session, the Authenticated state is the first state in which the IMAP client is able to perform useful work on behalf of its user. This state will normally be reached from the Not Authenticated state after successful authentication using the LOGIN or AUTHENTICATE command. Alternately, a server may preauthenticate a client and begin the session in this state directly.

> 在 IMAP 会话的正常进程中，已认证状态是 IMAP 客户端能够代表用户执行有用工作的第一个状态。通常，在使用 LOGIN 或 AUTHENTICATE 命令成功认证后，会话会从未认证状态进入此状态。或者，服务器也可以对客户端进行预认证，直接在此状态下启动会话。

Once in the Authenticated state, the client is considered authorized to issue commands to the server. However, it may issue only commands that deal with whole mailboxes. As mentioned in the general operation overview, IMAP was created to allow access to, and manipulation of, multiple mailboxes. For this reason, the client must specify dynamically which mailbox it wants to use before commands dealing with individual messages may be given. This is done in this state using the SELECT or EXAMINE command, which both cause a transition to the Selected state.

> 一旦进入已认证状态，客户端即被视为已获授权向服务器发出命令。不过，它只能发出处理整个邮箱的命令。正如在常规操作概述中提到的，IMAP 是为了允许访问和操作多个邮箱而创建的。因此，在发出处理单个邮件的命令之前，客户端必须动态指定它要使用的邮箱。这是通过在此状态下使用 SELECT 或 EXAMINE 命令来完成的，这两个命令都会导致会话转换到已选定状态。

It is also possible that the Authenticated state can be reentered during the course of a session. If the CLOSE command is used from the Selected state to close a particular mailbox, the server will consider that mailbox deselected, and the session will transition back to the Authenticated state until a new selection is made. The same can occur if a new SELECT or EXAMINE command is given from the Selected state but fails.

> 在会话过程中也有可能重新进入已认证状态。如果在已选定状态下使用 CLOSE 命令关闭某个特定邮箱，服务器会将该邮箱视为已取消选择，会话将转换回已认证状态，直到做出新的选择。如果在已选定状态下发出了新的 SELECT 或 EXAMINE 命令但执行失败，也会发生同样的情况。

#### Authenticated State Commands / 已认证状态命令

Table 78-4 provides a brief description of the mailbox-manipulation commands that can be used in the Authenticated state.

> 表 78-4 简要描述了可以在已认证状态下使用的邮箱操作命令。

![Table 78-4: IMAP Authenticated State Commands / 表 78-4：IMAP 已认证状态命令](images/table_78_4.png)

> **[Note / 说明]** All of the commands in Table 78-4 may also be used in the Selected state; they should really be called *Authenticated+Selected state commands*.
>
> 表 78-4 中的所有命令也可以在已选定状态下使用；它们实际上应该被称为*已认证+已选定状态命令*。

When either the SELECT or EXAMINE command is successfully issued, the server will return to the client a set of useful information about the mailbox, which can be used to guide commands issued from the Selected state. This information includes the following three mandatory responses:

> 当成功发出 SELECT 或 EXAMINE 命令时，服务器会向客户端返回一组有关该邮箱的有用信息，可用于指导在已选定状态下发出的命令。这些信息包括以下三条强制性响应：

**<n> EXISTS** Tells the client the number of messages in the mailbox.

> **<n> EXISTS**：告知客户端邮箱中的邮件数量。

**<n> RECENT** Tells the client the number of recently arrived (new) messages.

> **<n> RECENT**：告知客户端最近到达的（新）邮件数量。

**FLAGS (<flag-list>)** Tells the client which flags are supported in the mailbox. These include the following: `\Seen`, `\Answered`, `\Flagged` (marked for special attention), `\Deleted`, `\Draft`, and `\Recent`. (The backslashes are part of the flag names.)

> **FLAGS (<flag-list>)**：告知客户端邮箱支持哪些标志。这些标志包括：`\Seen`、`\Answered`、`\Flagged`（标记为需要特别注意）、`\Deleted`、`\Draft` 和 `\Recent`。（反斜杠是标志名称的一部分。）

The reply from the server may also contain these optional replies:

> 服务器的回复还可能包含以下可选回复：

**UNSEEN <n>** The message number of the first unseen message.

> **UNSEEN <n>**：第一封未读邮件的邮件编号。

**PERMANENTFLAGS (<flag-list>)** A list of flags (as for the FLAGS response above) that the client is allowed to change.

> **PERMANENTFLAGS (<flag-list>)**：允许客户端更改的标志列表（与上面的 FLAGS 响应相同）。

**UIDNEXT <n>** The next unique identifier value. This is used to check for changes made to the mailbox since the client last accessed it.

> **UIDNEXT <n>**：下一个唯一标识符值。这用于检查自客户端上次访问邮箱以来邮箱是否发生了更改。

**UIDVALIDITY <n>** The unique identifier validity value, used to confirm valid UID values.

> **UIDVALIDITY <n>**：唯一标识符有效性值，用于确认有效的 UID 值。

> **[Key Concept / 核心概念]** In the Authenticated state, the IMAP client can perform operations on whole mailboxes, such as creating, renaming, or deleting mailboxes, or listing mailbox contents. The SELECT and EXAMINE commands are used to tell the IMAP server which mailbox the client wants to open for message-specific access. Successful execution of either command causes the server to provide the client with several pieces of important information about the mailbox, after which the session transitions to the Selected state.
>
> 在已认证状态下，IMAP 客户端可以对整个邮箱执行操作，例如创建、重命名或删除邮箱，或者列出邮箱内容。SELECT 和 EXAMINE 命令用于告知 IMAP 服务器客户端想要打开哪个邮箱以进行特定于邮件的访问。成功执行其中任一命令都会使服务器向客户端提供有关该邮箱的几项重要信息，随后会话转入已选定状态。

### IMAP Selected State: Message Manipulation Process and Commands / IMAP 已选定状态：邮件操作过程与命令

Once the IMAP client has been authorized to access the server, it enters the Authenticated state, where it is allowed to execute tasks on whole mailboxes. Since IMAP allows multiple mailboxes to be manipulated, message-specific commands cannot be used until the client tells the server which mailbox in wants to work with. Only one mailbox can be accessed at a time in a given session.

> 一旦 IMAP 客户端获得访问服务器的授权，它就会进入已认证状态，在该状态下可以执行针对整个邮箱的任务。由于 IMAP 允许操作多个邮箱，因此在客户端告知服务器它要操作哪个邮箱之前，不能使用特定于邮件的命令。在给定的会话中，一次只能访问一个邮箱。

After the SELECT or EXAMINE command is successfully issued, the session enters the Selected state. In this state, the full palette of message and mailbox commands is available to the client. This includes the message-specific commands in Table 78-5 as the mailbox commands defined for the Authenticated state. Most of IMAP’s message-specific commands do not include a mailbox name as a parameters, since the server knows automatically that the commands apply to whatever mailbox was selected in the Authenticated state.

> 在成功发出 SELECT 或 EXAMINE 命令后，会话进入已选定状态。在此状态下，客户端可以使用全部邮件和邮箱命令。这包括表 78-5 中特定于邮件的命令以及为已认证状态定义的邮箱命令。大多数特定于邮件的 IMAP 命令不包含邮箱名称作为参数，因为服务器会自动知道这些命令适用于在已认证状态下选定的邮箱。

The session remains in the Selected state for as long as the client continues to have work to do with the particular selected (or examined) mailbox. Three different actions can cause a transition out of the Selected state:

> 只要客户端继续有针对特定选定（或检查）邮箱的工作要处理，会话就会保持在已选定状态。三种不同的操作可以导致会话退出已选定状态：

- If the client has nothing more to do when it is done with the current mailbox, it can use the LOGOUT command to end the session.

> - 如果客户端处理完当前邮箱后没有其他操作要做，可以使用 LOGOUT 命令结束会话。

- The client can use the CLOSE command to tell the server it is finished with the current mailbox but keep the session active. The server will close the mailbox, and the session will go back to the Authenticated state.

> - 客户端可以使用 CLOSE 命令告知服务器它已完成对当前邮箱的处理，但保持会话处于活动状态。服务器将关闭该邮箱，会话将返回到已认证状态。

- The client can issue a new SELECT or EXAMINE command, which will implicitly close the current mailbox and then open the new one. The transition in this case is from the Selected state back to the Selected state, but with a new current mailbox.

> - 客户端可以发出新的 SELECT 或 EXAMINE 命令，这将隐式关闭当前邮箱，然后打开新邮箱。在这种情况下，会话是从已选定状态再次回到已选定状态，但切换到了一个新的当前邮箱。

#### Selected State Commands / 已选定状态命令

Table 78-5 lists the message-specific commands that can be used only in the Selected state.

> 表 78-5 列出了只能在已选定状态下使用的特定于邮件的命令。

![Table 78-5: IMAP Selected State Commands / 表 78-5：IMAP 已选定状态命令](images/table_78_5.png)

The list in Table 78-5 might seem surprisingly short. You might wonder, for example, where the specific commands are to read a message header or body, delete a message, mark a message as read, and so forth. The answer is that these (and much more) are all implemented as part of the powerful and flexible FETCH and STORE commands.

> 表 78-5 中的列表可能看起来出奇地短。例如，你可能会疑惑用于读取邮件标头或正文、删除邮件、将邮件标记为已读等的具体命令在哪里。答案是这些功能（以及更多功能）都是作为强大而灵活的 FETCH 和 STORE 命令的一部分来实现的。

The FETCH command can be used to read a number of specific elements from either one message or a sequence of messages. The list of message data items specifies what information is to be read. The data items that can be read include the headers of the message, the message body, flags that are set for the message, the date of the message, and much more. The FETCH command can even be used to retrieve part of a message, such as one body part of a MIME multipart message, making it very useful indeed. Special macros are also defined for convenience. For example, the client can specify the message data item FULL to get all the data associated with a message.

> FETCH 命令可用于从一封邮件或一系列邮件中读取多个特定元素。邮件数据项列表指定了要读取的信息。可读取的数据项包括邮件标头、邮件正文、为邮件设置的标志、邮件日期等。FETCH 命令甚至可以用于检索邮件的一部分，例如 MIME 多部分邮件中的一个正文部分，这使它确实非常实用。为了方便起见，还定义了特殊宏。例如，客户端可以指定邮件数据项 FULL 来获取与某封邮件关联的所有数据。

The complement to FETCH, the STORE command, is used to make changes to a message. However, this command does not modify the basic message information such as the content of headers and the message body. Rather, it exists for changing the message’s status flags. For example, after replying to a particular message, the client may set the `\Answered` flag for that message using the STORE command.

> 作为 FETCH 的补充，STORE 命令用于对邮件进行更改。不过，此命令不会修改标头内容和邮件正文等基本邮件信息。相反，它的存在是为了更改邮件的状态标志。例如，在回复了某封特定邮件后，客户端可以使用 STORE 命令为该邮件设置 `\Answered` 标志。

Message deletion in IMAP is done in two stages for safety, as in POP and many other protocols. The client sets the `\Deleted` flag for whichever messages are to be removed, using the STORE command. The messages are deleted only when the mailbox is expunged, typically when it is closed.

> 与 POP 和许多其他协议一样，出于安全考虑，IMAP 中的邮件删除分为两个阶段进行。客户端使用 STORE 命令为要移除的任何邮件设置 `\Deleted` 标志。只有在邮箱被清除（expunge）时（通常是在关闭邮箱时），这些邮件才会被真正删除。

The search facility in IMAP4 is also surprisingly quite sophisticated, allowing the client to look for messages based on multiple criteria simultaneously. For example, with the appropriate syntax, you could search for “all posts that are flagged as having been answered that were sent by Jane Jones before April 1, 2004.” Users of IMAP clients can thus easily locate specific messages even in very large mailboxes without needing to download and hunt through hundreds of messages.

> IMAP4 中的搜索功能也出奇地完善，允许客户端同时根据多个条件查找邮件。例如，使用适当的语法，你可以搜索“由 Jane Jones 在 2004 年 4 月 1 日之前发送的、所有标记为已回复的邮件”。因此，即使在非常大的邮箱中，IMAP 客户端的用户也可以轻松找到特定邮件，而无需下载并翻阅数百封邮件。

> **[Key Concept / 核心概念]** After the client opens a specific mailbox, the IMAP session enters the Selected state, where operations such as reading and copying individual email messages may be performed. The two most important commands used in this state are FETCH, which can be used to retrieve a whole message, part of a message, or only certain message headers or flags; and STORE, which sets a message’s status information. IMAP also includes a powerful search facility, providing users with great flexibility in finding messages in a mailbox. When the client is finished working with a particular mailbox, it may choose a different one and reenter the Selected state, close the mailbox and return to the Authenticated state, or log out, automatically entering the Logout state.
>
> 在客户端打开特定邮箱后，IMAP 会话进入已选定状态，在此状态下可以执行读取和复制单个电子邮件等操作。该状态下使用的两条最重要的命令是 FETCH（可用于检索整封邮件、邮件的一部分，或仅检索某些邮件标头或标志）和 STORE（用于设置邮件的状态信息）。IMAP 还包含强大的搜索功能，为用户在邮箱中查找邮件提供了极大的灵活性。当客户端处理完某个特定邮箱后，它可以选择另一个邮箱并重新进入已选定状态，关闭邮箱并返回到已认证状态，或者注销以自动进入注销状态。

## TCP/IP Direct Server Email Access / TCP/IP 直接服务器电子邮件访问

This final portion of the journey of a TCP/IP email message is usually the job of anemail access and retrieval protocol like POP3 or IMAP4. These are customized protocols, by which I mean that they were created specifically for the last step of the email communication process. However, there are also several generic methods by which an email client can gain access to a mailbox, without the use of a special protocol.

> TCP/IP 电子邮件旅程的这最后一部分通常是由 POP3 或 IMAP4 等邮件访问与检索协议来完成的。这些是定制协议，我的意思是它们是专门为电子邮件通信过程的最后一步而创建的。不过，还有几种通用方法，可以让电子邮件客户端在不使用特殊协议的情况下访问邮箱。

These methods are all variations of the online email access model. They generally work by establishing direct access to the server where the mailbox is located. The mailbox itself is just a file on a server somewhere, so if that file can be made available, it can be viewed and manipulated like any other file using an email client program that reads and writes the mailbox file. The following are some of the ways in which this can be done:

> 这些方法都是在线邮件访问模型的变体。它们通常通过建立对邮箱所在服务器的直接访问来工作。邮箱本身只是位于某台服务器上的一个文件，因此如果可以使该文件可供访问，就可以使用能够读写邮箱文件的电子邮件客户端程序像查看和操作其他任何文件一样对其进行处理。以下是一些实现方式：

**Using the SMTP Server Directly** The simplest method for gaining access to the mailbox is to log on to the server itself. This is not an option for most people, and even in years gone by, it was not often done, for security and other reasons. However, some people do run their own SMTP servers, giving them considerable control over access to their email.

> **直接使用 SMTP 服务器（Using the SMTP Server Directly）**：访问邮箱最简单的方法是直接登录到服务器本身。对于大多数人来说，这不是一个可行选项，而且即使在过去，出于安全和其他原因也很少这样做。不过，确实有些人运行自己的 SMTP 服务器，从而对电子邮件的访问拥有相当大的控制权。

**File Sharing Access** Using a protocol such as NFS, it is possible to have a mailbox mounted on a user’s client machine where it can be accessed as if it were a local file. The mail is still on the server and not the client machine, but the communication between the client and the server occurs transparently to both the user and the email client software.

> **文件共享访问（File Sharing Access）**：使用 NFS 等协议，可以将邮箱挂载到用户的客户端计算机上，在那里可以像访问本地文件一样访问它。邮件仍然保存在服务器上而不是客户端计算机上，但客户端与服务器之间的通信对用户和电子邮件客户端软件来说都是透明的。

**Dial-Up Remote Server Access** A user on a client machine dials up a server where her mailbox is located and logs in to it. The user then can issue commands to access mail on that server as if she were logged in to it directly.

> **拨号远程服务器访问（Dial-Up Remote Server Access）**：客户端计算机上的用户拨号连接到其邮箱所在的服务器并登录。然后，用户可以发出命令访问该服务器上的邮件，就像直接登录到该服务器上一样。

**Telnet Remote Server Access** Instead of dialing in to the server, a user can connect to it for remote access using the Telnet Protocol.

> **Telnet 远程服务器访问（Telnet Remote Server Access）**：用户无需拨号连接到服务器，而是可以使用 Telnet 协议连接到该服务器进行远程访问。

These techniques are much more commonly associated with timesharing systems, which commonly use the UNIX family of operating systems more than others. They are also often combined; for example, remote access is often provided for UNIX users, but most companies don’t want users logging in directly to the SMTP server. Instead, an ISP might run an SMTP server on one machine called mail.companyname.com and also operate a different server that is designed for client access called users.companyname.com. A user could access email by dialing into the users machine, which would employ NFS to access user mailboxes on the mail machine.

> 这些技术更常与分时系统相关联，而分时系统使用 UNIX 系列操作系统的情况比其他操作系统更为普遍。它们也经常结合使用；例如，通常会为 UNIX 用户提供远程访问，但大多数公司不希望用户直接登录到 SMTP 服务器。相反，ISP 可能会在一台名为 mail.companyname.com 的机器上运行 SMTP 服务器，同时运行另一台专门用于客户端访问、名为 users.companyname.com 的服务器。用户可以通过拨号连接到 users 机器来访问电子邮件，而该机器将使用 NFS 访问 mail 机器上的用户邮箱。

Direct server access is a method that has been around for decades. At one time, this was how the majority of people accessed email, for two main reasons. First, if you go back far enough, protocols like POP or IMAP had not yet been developed; the TCP/IP email system as a whole predates them by many years, and direct access was the only option back then. Second, the general way that email and networks were used years ago was different from what it is today. Most individuals did not have PCs at home, and no Internet as we know it existed. Remotely accessing a UNIX server using a modem or Telnet for email and other services was just the wayit was done.

> 直接服务器访问是一种已经存在了几十年的方式。曾经有一段时间，这是大多数人访问电子邮件的方式，主要有两个原因。首先，如果追溯得足够久远，当时还没有开发出 POP 或 IMAP 之类的协议；整个 TCP/IP 电子邮件系统比它们早了很多年，那时直接访问是唯一的选择。其次，几年前人们使用电子邮件和网络的一般方式与今天不同。大多数人家里没有个人电脑，也不存在我们今天所知的互联网。使用调制解调器或 Telnet 远程访问 UNIX 服务器以获取电子邮件和其他服务，就是当时的普遍做法。

I got started using direct server access for email more than ten years ago, and Istill use it today. I Telnet in to a client machine and use a UNIX email program called *elm* to access and manipulate my mailbox. To me, this provides numerous advantages:

> 我在十多年前就开始使用直接服务器访问来收发电子邮件，直到今天我仍在使用。我通过 Telnet 登录到一台客户端机器，并使用一个名为 *elm* 的 UNIX 电子邮件程序来访问和操作我的邮箱。对我来说，这提供了诸多优势：

- Most important, I can access my email using Telnet from any machine on the Internet, anywhere around the world.

> - 最重要的是，我可以从世界各地互联网上的任何机器使用 Telnet 访问我的电子邮件。

- Since I am logged in directly, I get immediate notification when new mail arrives, without needing to check routinely for new mail.

> - 由于我是直接登录的，因此当新邮件到达时，我会立即收到通知，而无需定期检查新邮件。

- My mailbox is always accessible, and all my mail is always on a secure server in a professionally managed data center.

> - 我的邮箱始终可访问，而且我所有的邮件始终保存在专业管理的数据中心的安全服务器上。

- I have complete control over my mailbox and can edit it, split it into folders, write custom spam filters, or do anything else I need to do.

> - 我对我的邮箱拥有完全的控制权，可以编辑它、将其拆分成文件夹、编写自定义垃圾邮件过滤器，或执行我需要的任何其他操作。

This probably sounds good, but most people today don’t use direct server access because of the disadvantages of this method. One big issue is that you must be logged in to the Internet to access your email. Another one, perhaps even larger, is the need to be familiar with UNIX and a UNIX email program. UNIX is simply not as user-friendly as a graphical operating systems such as Windows or the Mac. For example, my UNIX email program doesn’t support color and cannot show me attached graphic images. I must extract images and other files from MIME messages and transfer them to my own PC for viewing.

> 这听起来可能不错，但如今大多数人并不使用直接服务器访问，因为这种方法存在缺点。一个大问题是，你必须连接到互联网才能访问你的电子邮件。另一个问题（也许更大）是你需要熟悉 UNIX 和 UNIX 电子邮件程序。UNIX 根本不像 Windows 或 Mac 这样的图形操作系统那样对用户友好。例如，我的 UNIX 电子邮件程序不支持彩色，也无法向我显示附加的图形图像。我必须从 MIME 邮件中提取图像和其他文件，然后将它们传输到我自己的个人电脑上才能查看。

Most ordinary computer users today don’t know UNIX and don’t want to know it. They are much happier using a fancy graphical email program based on POP3 orIMAP4. However, a number of us old UNIX dinosaurs are still around and believe the benefits of direct access outweigh the drawbacks. (Oh, one other benefit that I forgot to mention is that it’s very hard to get a computer virus in email when you use UNIX!)

> 如今大多数普通计算机用户不懂 UNIX，也不想了解它。他们更乐意使用基于 POP3 或 IMAP4 的精致图形电子邮件程序。不过，我们这些老派的 UNIX “恐龙”仍然存在，并且认为直接访问的好处超过了缺点。（哦，我忘了提到另一个好处：当你使用 UNIX 时，电子邮件几乎不可能感染计算机病毒！）

> **[Key Concept / 核心概念]** Instead of using a dedicated protocol like POP3 or IMAP4 to retrieve mail, on some systems it is possible for a user to have direct server access to email. This is most commonly done on UNIX systems, where protocols like Telnet or NFS can give a user shared access to mailboxes on a server. This is the oldest method of email access. It provides the user with the most control over his mailbox and is well suited to those who must access mail from many locations. The main drawback is that it means the user must be on the Internet to read email, and it also usually requires familiarity with the UNIX operating system, which few people use today.
>
> 在某些系统上，用户不必使用 POP3 或 IMAP4 这样的专用协议来检索邮件，而是可以直接通过服务器访问电子邮件。这在 UNIX 系统上最为常见，Telnet 或 NFS 等协议可以让用户共享访问服务器上的邮箱。这是最古老的电子邮件访问方式。它为用户提供对其邮箱的最大控制权，非常适合那些必须从多个地点访问邮件的人。其主要缺点是用户必须连上互联网才能阅读邮件，并且通常需要熟悉 UNIX 操作系统，而如今很少有人使用 UNIX。

## TCP/IP World Wide Web Email Access / TCP/IP 万维网电子邮件访问

Most email users like the advantages of online access, especially the ability to read mail from a variety of different machines. What they don’t care for is direct server access using protocols like Telnet, UNIX, and nonintuitive, character-based email programs. They want online access, but they want it to be simple and easy to use.

> 大多数电子邮件用户喜欢在线访问的优势，尤其是能够从各种不同的机器上阅读邮件。他们不喜欢的是使用 Telnet 之类的协议、UNIX 以及不直观的基于字符的电子邮件程序进行直接服务器访问。他们想要在线访问，但希望它简单易用。

In the 1990s, the World Wide Web was developed and grew in popularity very rapidly, due in large part to its ease of use. Millions of people became accustomed to firing up a web browser to perform a variety of tasks, to the point at which using the Web has become almost second nature. It didn’t take very long before someone figured out that using the Web would be a natural way of providing easy access to email on a server.

> 20 世纪 90 年代，万维网得以发展并迅速普及，这在很大程度上归功于它的易用性。数百万人习惯了打开网页浏览器来执行各种任务，以至于使用 Web 几乎成了第二天性。没过多久，就有人想到使用 Web 将是提供一种便捷访问服务器上电子邮件的自然方式。

This technique is straightforward. It exploits the flexibility of the Hypertext Transfer Protocol (HTTP) to tunnel email from a mailbox server to the client. A web browser (client) is opened and given a URL for a special web server document that accesses the user’s mailbox. The web server reads information from the mailbox and sends it to the web browser, where it is displayed to the user.

> 这种技术非常直接。它利用超文本传输协议（HTTP）的灵活性，通过隧道方式将电子邮件从邮箱服务器传输到客户端。打开网页浏览器（客户端）并输入一个特殊 Web 服务器文档的 URL，该文档负责访问用户的邮箱。Web 服务器从邮箱中读取信息并将其发送到网页浏览器，在浏览器中显示给用户。

This method uses the online access model like direct server access, because requests must be sent to the web server, and this requires the user to be online. The mail also remains on the server, as when NFS or Telnet are used. The big difference between Web-based mail and the UNIX methods is that the former is much easier for nonexperts to use.

> 这种方法与直接服务器访问一样使用在线访问模型，因为请求必须发送到 Web 服务器，这要求用户保持在线。邮件也像使用 NFS 或 Telnet 时那样保留在服务器上。基于 Web 的邮件与 UNIX 方法之间的最大区别在于，前者对于非专业人士来说要容易使用得多。

Since the idea was first developed, many companies have jumped on the Web-mail bandwagon, and the number of people using this technique has exploded into the millions in just a few years. Many free services even popped up in the late 1990s as part of the dot-com bubble, allowing any Internet user to send and receive email using the Web at no charge (except perhaps for tolerating advertising). Many ISPs now offer Web access as an option in additional to conventional POP/IMAP access, which is useful for those who travel.

> 自从这一想法最初提出以来，许多公司纷纷加入 Web 邮件的行列，使用这种技术的人数在短短几年内激增至数百万。20 世纪 90 年代末，作为互联网泡沫的一部分，甚至涌现出了许多免费服务，允许任何互联网用户免费使用 Web 收发电子邮件（除了可能需要忍受广告之外）。许多 ISP 现在除了传统的 POP/IMAP 访问之外，还提供 Web 访问作为一个选项，这对经常出差的人很有用。

There are drawbacks to the technique, however, which as you might imagine are directly related to its advantages. Web-based mail is easy to use, but inflexible; the user does not have direct access to her mailbox and can use only whatever features the provider’s website implements. For example, suppose the user wants to search for a particular string in her mailbox; this requires that the Web interface provide this function. If it doesn’t, the user is out of luck.

> 然而，这种技术也有缺点，而且正如你可能想象的那样，这些缺点与它的优点直接相关。基于 Web 的邮件易于使用，但不够灵活；用户无法直接访问其邮箱，只能使用服务提供商网站所实现的功能。例如，假设用户想在邮箱中搜索某个特定字符串；这要求 Web 界面提供此功能。如果它没有提供，用户就无计可施了。

Web-based mail also has a disadvantage that is an issue for some people: performance. Using conventional UNIX direct access, it is quick and easy to read through a mailbox; the same is true of access using POP3, once the mail is downloaded. Incontrast, Web-based mail services mean each request requires another HTTP request/response cycle. The fact that many Web-based services are free often means server overload that exacerbates the speed issue.

> 基于 Web 的邮件还有一个对某些人来说是个问题的缺点：性能。使用传统的 UNIX 直接访问，浏览邮箱既快捷又方便；一旦邮件下载完成，使用 POP3 访问也是如此。相比之下，基于 Web 的邮件服务意味着每个请求都需要另一次 HTTP 请求/响应周期。许多基于 Web 的服务都是免费的，这一事实往往意味着服务器过载，从而加剧了速度问题。

Note that when Web-based mail is combined with other methods such as POP3, care must be taken to avoid strange results. If the Web interface doesn’t provide all the features of the conventional email client, certain changes made by the client may not show up when Web-based access is used. Also, mail retrieval using POP3 by default removes the mail from the server. If you use POP3 to read your mailbox and then later try to use the Web to access those messages from elsewhere, you will find that the mail is gone—it’s on the client machine where you used the POP3 client. Many email client programs now allow you to specify that you want the mail left on the server after retrieving it using POP3.

> 请注意，当基于 Web 的邮件与 POP3 等其他方法结合使用时，必须小心避免出现奇怪的结果。如果 Web 界面没有提供传统电子邮件客户端的所有功能，那么客户端所做的某些更改在使用 Web 访问时可能不会显示出来。此外，使用 POP3 检索邮件默认会从服务器上删除邮件。如果你使用 POP3 阅读邮箱，随后又试图从其他地方使用 Web 访问这些邮件，你会发现邮件已经不见了——它们在你使用 POP3 客户端的那台客户端计算机上。如今，许多电子邮件客户端程序允许你指定在使用 POP3 检索邮件后将其保留在服务器上。

> **[Key Concept / 核心概念]** In the past few years, a new method has been developed to allow email access using the World Wide Web. This technique is rapidly growing in popularity, because it provides many of the benefits of direct server access, such as the ability to receive email anywhere around the world, while being much simpler and easier than the older methods of direct access such as making a Telnet connection to a server. In some cases, Web-based email can be used in combination with other methods or protocols, such as POP3, giving users great flexibility in how they read their mail.
>
> 在过去几年中，开发出了一种允许使用万维网访问电子邮件的新方法。这种技术正在迅速普及，因为它提供了直接服务器访问的许多好处（例如能够在世界各地的任何地方接收电子邮件），同时又比建立 Telnet 连接到服务器等较旧的直接访问方法简单容易得多。在某些情况下，基于 Web 的电子邮件可以与 POP3 等其他方法或协议结合使用，为用户如何阅读邮件提供了极大的灵活性。
