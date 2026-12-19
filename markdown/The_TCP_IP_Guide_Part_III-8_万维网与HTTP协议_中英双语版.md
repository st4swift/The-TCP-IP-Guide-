# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第八部分：TCP/IP 万维网与超文本传输协议（WWW 与 HTTP）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-8: TCP/IP World Wide Web and HTTP — Chapters 79–84 (pp. 1390–1469)

## Table of Contents / 目录

- [Part III-8: TCP/IP World Wide Web and the Hypertext Transfer Protocol (HTTP) / 第 III-8 部分：TCP/IP 万维网与超文本传输协议（HTTP）](#part-iii-8-tcpip-world-wide-web-and-the-hypertext-transfer-protocol-http-第-iii-8-部分tcpip-万维网与超文本传输协议http)
- [Chapter 79: World Wide Web and Hypertext Overview and Concepts / 第 79 章：万维网与超文本概述及概念](#chapter-79-world-wide-web-and-hypertext-overview-and-concepts-第-79-章万维网与超文本概述及概念)
  - [World Wide Web and Hypertext Overview and History / 万维网与超文本概述及历史](#world-wide-web-and-hypertext-overview-and-history-万维网与超文本概述及历史)
    - [History of Hypertext / 超文本的历史](#history-of-hypertext-超文本的历史)
    - [The World Wide Web Today / 今日的万维网](#the-world-wide-web-today-今日的万维网)
  - [World Wide Web System Concepts and Components / 万维网系统概念与组件](#world-wide-web-system-concepts-and-components-万维网系统概念与组件)
    - [Major Functional Components of the Web / 万维网的主要功能组件](#major-functional-components-of-the-web-万维网的主要功能组件)
    - [Web Servers and Web Browsers / Web 服务器与 Web 浏览器](#web-servers-and-web-browsers-web-服务器与-web-浏览器)
  - [World Wide Web Media and the Hypertext Markup Language / 万维网媒体与超文本标记语言](#world-wide-web-media-and-the-hypertext-markup-language-万维网媒体与超文本标记语言)
    - [Overview of HTML / HTML 概述](#overview-of-html-html-概述)
    - [HTML Elements and Tags / HTML 元素与标签](#html-elements-and-tags-html-元素与标签)
    - [Common HTML Elements / 常见 HTML 元素](#common-html-elements-常见-html-元素)
    - [Common Text Formatting Tags / 常见文本格式化标签](#common-text-formatting-tags-常见文本格式化标签)
  - [World Wide Web Addressing: HTTP Uniform Resource Locators / 万维网寻址：HTTP 统一资源定位符](#world-wide-web-addressing-http-uniform-resource-locators-万维网寻址http-统一资源定位符)
    - [HTTP URL Syntax / HTTP URL 语法](#http-url-syntax-http-url-语法)
    - [Resource Paths and Directory Listings / 资源路径与目录列表](#resource-paths-and-directory-listings-资源路径与目录列表)
- [Chapter 80: HTTP General Operation and Connections / 第 80 章：HTTP 常规操作与连接](#chapter-80-http-general-operation-and-connections-第-80-章http-常规操作与连接)
  - [HTTP Versions and Standards / HTTP 版本与标准](#http-versions-and-standards-http-版本与标准)
    - [HTTP/0.9 / HTTP/0.9](#http09-http09)
    - [HTTP/1.0 / HTTP/1.0](#http10-http10)
    - [HTTP/1.1 / HTTP/1.1](#http11-http11)
    - [Future HTTP Versions / 未来的 HTTP 版本](#future-http-versions-未来的-http-版本)
  - [HTTP Operational Model and Client/Server Communication / HTTP 运行模型与客户端/服务器通信](#http-operational-model-and-clientserver-communication-http-运行模型与客户端服务器通信)
    - [Basic HTTP Client/Server Communication / 基本的 HTTP 客户端/服务器通信](#basic-http-clientserver-communication-基本的-http-客户端服务器通信)
    - [Intermediaries and the HTTP Request/Response Chain / 中介设备与 HTTP 请求/响应链](#intermediaries-and-the-http-requestresponse-chain-中介设备与-http-请求响应链)
    - [The Impact of Caching on HTTP Communication / 缓存对 HTTP 通信的影响](#the-impact-of-caching-on-http-communication-缓存对-http-通信的影响)
  - [HTTP Transitory and Persistent Connections and Pipelining / HTTP 临时连接、持久连接与流水线化](#http-transitory-and-persistent-connections-and-pipelining-http-临时连接持久连接与流水线化)
    - [Persistent Connections / 持久连接](#persistent-connections-持久连接)
    - [Pipelining / 流水线化](#pipelining-流水线化)
  - [HTTP Persistent Connection Establishment and Management / HTTP 持久连接的建立与管理](#http-persistent-connection-establishment-and-management-http-持久连接的建立与管理)
- [Chapter 81: HTTP Messages, Methods, and Status Codes / 第 81 章：HTTP 消息、方法与状态码](#chapter-81-http-messages-methods-and-status-codes-第-81-章http-消息方法与状态码)
  - [HTTP Generic Message Format / HTTP 通用消息格式](#http-generic-message-format-http-通用消息格式)
  - [HTTP Request Message Format / HTTP 请求消息格式](#http-request-message-format-http-请求消息格式)
    - [Request Line / 请求行](#request-line-请求行)
      - [Method / 方法](#method-方法)
      - [Request URI / 请求 URI](#request-uri-请求-uri)
      - [HTTP Version / HTTP 版本](#http-version-http-版本)
    - [Headers / 报头](#headers-报头)
  - [HTTP Response Message Format / HTTP 响应消息格式](#http-response-message-format-http-响应消息格式)
    - [Status Line / 状态行](#status-line-状态行)
      - [HTTP Version / HTTP 版本](#http-version-http-版本)
      - [Status Code and Reason Phrase / 状态码与原因短语](#status-code-and-reason-phrase-状态码与原因短语)
    - [Headers / 报头](#headers-报头)
  - [HTTP Methods / HTTP 方法](#http-methods-http-方法)
    - [Common Methods / 常用方法](#common-methods-常用方法)
      - [GET / GET](#get-get)
      - [HEAD / HEAD](#head-head)
      - [POST / POST](#post-post)
    - [Other Methods / 其他方法](#other-methods-其他方法)
    - [Safe and Idempotent Methods / 安全与幂等方法](#safe-and-idempotent-methods-安全与幂等方法)
  - [HTTP Status Codes and Reason Phrases / HTTP 状态码与原因短语](#http-status-codes-and-reason-phrases-http-状态码与原因短语)
    - [Status Code Format / 状态码格式](#status-code-format-状态码格式)
    - [Reason Phrases / 原因短语](#reason-phrases-原因短语)
    - [The 100 (Continue) Preliminary Reply / 100 (Continue) 初步回复](#the-100-continue-preliminary-reply-100-continue-初步回复)
- [Chapter 82: HTTP Message Headers / 第 82 章：HTTP 消息首部](#chapter-82-http-message-headers-第-82-章http-消息首部)
  - [HTTP General Headers / HTTP 通用首部](#http-general-headers-http-通用首部)
    - [Cache-Control Headers / Cache-Control 首部](#cache-control-headers-cache-control-首部)
    - [Warning / Warning 首部](#warning-warning-首部)
    - [Other HTTP General Headers / 其他 HTTP 通用首部](#other-http-general-headers-其他-http-通用首部)
  - [HTTP Request Headers / HTTP 请求首部](#http-request-headers-http-请求首部)
  - [HTTP Response Headers / HTTP 响应首部](#http-response-headers-http-响应首部)
  - [HTTP Entity Headers / HTTP 实体首部](#http-entity-headers-http-实体首部)
- [Chapter 83: HTTP Entities, Transfers, Coding Methods, and Content Management / 第 83 章：HTTP 实体、传输、编码方法与内容管理](#chapter-83-http-entities-transfers-coding-methods-and-content-management-第-83-章http-实体传输编码方法与内容管理)
  - [HTTP Entities and Internet Media Types / HTTP 实体与 Internet 媒体类型](#http-entities-and-internet-media-types-http-实体与-internet-媒体类型)
    - [Media Types and Subtypes / 媒体类型和子类型](#media-types-and-subtypes-媒体类型和子类型)
    - [HTTP’s Use of Media Types / HTTP 对媒体类型的使用](#https-use-of-media-types-http-对媒体类型的使用)
    - [Differences in HTTP and MIME Constructs / HTTP 与 MIME 结构的差异](#differences-in-http-and-mime-constructs-http-与-mime-结构的差异)
  - [HTTP Content and Transfer Encodings / HTTP 内容编码与传输编码](#http-content-and-transfer-encodings-http-内容编码与传输编码)
    - [HTTP’s Two-Level Encoding Scheme / HTTP 的双层编码方案](#https-two-level-encoding-scheme-http-的双层编码方案)
    - [Use of Content and Transfer Encodings / 内容编码和传输编码的使用](#use-of-content-and-transfer-encodings-内容编码和传输编码的使用)
  - [HTTP Data Length Issues, Chunked Transfers, and Message Trailers / HTTP 数据长度问题、分块传输与消息拖尾](#http-data-length-issues-chunked-transfers-and-message-trailers-http-数据长度问题分块传输与消息拖尾)
    - [Dynamic Data Length / 动态数据长度](#dynamic-data-length-动态数据长度)
    - [Chunked Transfers and Message Trailers / 分块传输与消息拖尾](#chunked-transfers-and-message-trailers-分块传输与消息拖尾)
  - [HTTP Content Negotiation and Quality Values / HTTP 内容协商与质量值](#http-content-negotiation-and-quality-values-http-内容协商与质量值)
    - [Content Negotiation Techniques / 内容协商技术](#content-negotiation-techniques-内容协商技术)
    - [Quality Values for Preference Weights / 用于偏好权重的质量值](#quality-values-for-preference-weights-用于偏好权重的质量值)
- [Chapter 84: HTTP Features, Capabilities, and Issues / 第 84 章：HTTP 特性、能力与问题](#chapter-84-http-features-capabilities-and-issues-第-84-章http-特性能力与问题)
  - [HTTP Caching Features and Issues / HTTP 缓存特性与问题](#http-caching-features-and-issues-http-缓存特性与问题)
    - [Benefits of HTTP Caching / HTTP 缓存的优势](#benefits-of-http-caching-http-缓存的优势)
    - [Cache Locations / 缓存位置](#cache-locations-缓存位置)
      - [Caching on the Web Client / Web 客户端缓存](#caching-on-the-web-client-web-客户端缓存)
      - [Caching on the Intermediary / 中介设备缓存](#caching-on-the-intermediary-中介设备缓存)
      - [Caching on the Web Server / Web 服务器缓存](#caching-on-the-web-server-web-服务器缓存)
    - [Cache Control / 缓存控制](#cache-control-缓存控制)
    - [Important Caching Issues / 重要的缓存问题](#important-caching-issues-重要的缓存问题)
  - [HTTP Proxy Servers and Proxying / HTTP 代理服务器与代理机制](#http-proxy-servers-and-proxying-http-代理服务器与代理机制)
    - [Benefits of Proxies / 代理的优势](#benefits-of-proxies-代理的优势)
    - [Comparing Proxies and Caches / 代理与缓存的比较](#comparing-proxies-and-caches-代理与缓存的比较)
    - [Important Proxying Issues / 重要的代理问题](#important-proxying-issues-重要的代理问题)
  - [HTTP Security and Privacy / HTTP 安全与隐私](#http-security-and-privacy-http-安全与隐私)
    - [HTTP Authentication Methods / HTTP 身份验证方法](#http-authentication-methods-http-身份验证方法)
    - [Security and Privacy Concerns and Issues / 安全与隐私方面的关注点与问题](#security-and-privacy-concerns-and-issues-安全与隐私方面的关注点与问题)
    - [Methods for Ensuring Privacy in HTTP / 确保 HTTP 隐私的方法](#methods-for-ensuring-privacy-in-http-确保-http-隐私的方法)
  - [HTTP State Management Using Cookies / 使用 Cookie 进行 HTTP 状态管理](#http-state-management-using-cookies-使用-cookie-进行-http-状态管理)
    - [Issues with Cookies / Cookie 的问题](#issues-with-cookies-cookie-的问题)
    - [Managing Cookie Use / 管理 Cookie 的使用](#managing-cookie-use-管理-cookie-的使用)

### List of Figures / 插图目录

- Figure 79-1: Major functional components of the World Wide Web / 图 79-1：万维网的主要功能组件
- Figure 80-1: HTTP client/server communication / 图 80-1：HTTP 客户端/服务器通信
- Figure 80-2: HTTP request/response chain using intermediaries / 图 80-2：使用中介设备的 HTTP 请求/响应链
- Figure 81-1: HTTP Request message format / 图 81-1：HTTP 请求消息格式
- Figure 81-2: HTTP Response message format / 图 81-2：HTTP 响应消息格式
- Figure 84-1: Impact of caching on the HTTP request/response chain / 图 84-1：缓存对 HTTP 请求/响应链的影响

---
# Part III-8: TCP/IP World Wide Web and the Hypertext Transfer Protocol (HTTP) / 第 III-8 部分：TCP/IP 万维网与超文本传输协议（HTTP）

In my overview of file and message transfer protocols in Chapter 71, I said that the World Wide Web was “almost certainly” the most important TCP/IP application. If anything, I was probably understating the case. The Web is not only quite clearly the most important TCP/IP application today, it is arguably the single most important application in the history of networking, and perhaps even computing as a whole.

> 在第 71 章对文件和消息传输协议的概述中，我曾说过万维网（World Wide Web）“几乎可以肯定”是最重要的 TCP/IP 应用程序。如果说有什么不妥的话，我可能还说保守了。如今，万维网不仅显而易见是最重要的 TCP/IP 应用，甚至可以说是网络发展史上、乃至整个计算机史上最重要的单一应用。

This may sound a little melodramatic, but consider what the Web has done in the decade or so that it has been around. It has transformed not only how internetworks are used, but in many ways, it has also changed society itself. The Web put the Internet on the map, so to speak, moving it from the realm of technicians and academics to the mainstream world.

> 这听起来可能有点夸张，但想想万维网在诞生后的十来年里所带来的一切吧。它不仅彻底改变了互联网的使用方式，还在许多方面改变了社会本身。可以说，正是万维网让互联网声名大噪，将其从技术人员和学术界的专属领域带入了主流世界。

This part contains six chapters that describe the World Wide Web and the all-important Hypertext Transfer Protocol (HTTP), the TCP/IP application layer protocol that makes the Web work. The first chapter discusses the Web and the concepts behind hypertext and hypertext documents in general terms. The second chapter provides an overview of HTTP and describes its operation in general terms, focusing on how connections are established and maintained. The third chapter outlines HTTP messages and how they are formatted, and describes HTTP methods (commands) and status codes. The fourth chapter details the many HTTP headers, which are critically important because they are the primary way that information is communicated between HTTP servers and clients. The fifth chapter provides information about how resources, called entities, are encoded and transferred in HTTP. The sixth and final chapter explores special features and capabilities of the modern HTTP protocol.

> 本部分包含六章，介绍万维网以及至关重要的超文本传输协议（HTTP）——这一支撑万维网运转的 TCP/IP 应用层协议。第一章从总体上讨论万维网以及超文本和超文本文档背后的概念。第二章概述 HTTP 并大致描述其运作方式，重点介绍连接的建立与维护。第三章概括 HTTP 消息及其格式，并介绍 HTTP 方法（命令）和状态码。第四章详述众多 HTTP 头部，它们至关重要，因为它们是 HTTP 服务器与客户端之间传递信息的主要方式。第五章介绍在 HTTP 中如何对称为实体（entity）的资源进行编码与传输。第六章即最后一章探讨现代 HTTP 协议的特殊功能与特性。

Like so many TCP/IP protocols, when HTTP was designed, its creators borrowed elements from other application protocols. In this case, HTTP uses certain elements from email, especially the Multipurpose Internet Mail Extensions (MIME). I would recommend familiarity with both the RFC 822 email message format and MIME, especially MIME headers and media types, before reading this part (both topics are covered in Chapter 76). The relationship between HTTP and MIME is covered more fully in Chapter 83, which discusses HTTP entities and media types.

> 与许多 TCP/IP 协议一样，HTTP 的设计者在设计之初也借鉴了其他应用协议中的元素。在这里，HTTP 借用了电子邮件中的某些元素，尤其是多用途互联网邮件扩展（MIME）。我建议在阅读本部分之前，先熟悉 RFC 822 电子邮件消息格式以及 MIME，特别是 MIME 头部和媒体类型（这两个主题均在第 76 章中介绍）。HTTP 与 MIME 之间的关系将在第 83 章讨论 HTTP 实体和媒体类型时更全面地阐述。

# Chapter 79: World Wide Web and Hypertext Overview and Concepts / 第 79 章：万维网与超文本概述及概念

The World Wide Web (the Web) expands the concepts of messaging beyond the limits of simple text file transfer of electronic mail (email), File Transfer Protocol (FTP), and Usenet. Its power is in its combination of hypertext, a system that allows related documents to be linked together, its rich document format that supports not just text but graphics and multimedia, and the special protocol that allows efficient movement of those media. The result is a powerful system that, once introduced, caught on almost immediately among everyone from large company users to individuals. In a few short years, the Web came to dominate all other applications on the Internet.

> 万维网（Web）将消息传递的概念拓展到了超越电子邮件（email）、文件传输协议（FTP）和 Usenet 等简单文本文件传输的局限。它的强大之处在于将以下三者结合在一起：允许将相关文档相互链接的超文本系统、不仅支持文本还支持图形和多媒体的丰富文档格式，以及能够高效传输这些媒体的专用协议。由此诞生的强大系统一经推出，几乎立即在从大型企业用户到普通个人的所有人中间流行起来。短短几年内，万维网便占据了互联网上所有其他应用的主导地位。

In this chapter, I take a high-level, summarized look at the concepts behind the Web. I begin with a short overview and history of the Web and hypertext and a discussion of the components that make up the Web system. I briefly describe the documents and media used on the Web and explain the importance of the Hypertext Markup Language (HTML). I conclude with an overview of how documents are addressed on the Web using Uniform Resource Locators (URLs).

> 在本章中，我将从高层面对万维网背后的概念进行概括性介绍。首先简要概述万维网和超文本的历史，并讨论构成万维网系统的各个组件。接着简要描述万维网上使用的文档和媒体，并解释超文本标记语言（HTML）的重要性。最后概述万维网上如何使用统一资源定位符（URL）对文档进行寻址。

## World Wide Web and Hypertext Overview and History / 万维网与超文本概述及历史

The World Wide Web is one of the members of the class of Internet messaging applications. But for some reason, it just doesn’t seem like a message transfer protocol to me. This led me to wonder, what is so special about the Web that caused it to become popular in a way that no prior messaging applications ever had?

> 万维网属于互联网消息传递应用这一大类。但不知为何，在我看来它似乎并不像一个单纯的消息传输协议。这让我不禁思考：万维网究竟有什么特别之处，使其能以前所未有的方式风靡全球，超越了此前所有的消息传递应用？

There is no truly accurate one-word answer to this question. However, if I had to give one anyway, it would be this: hypertext. Sure, applications like email and Usenet allow users to send and receive information, and FTP lets a user access a set of files on a server. But what these methods lack is any way of easily representing the relationship between documents or providing a way of moving from one to another. Highly simplified, hypertext does exactly that: It allows the creator of a document to include links to related information, either elsewhere in that document or in other documents. With the appropriate software, a user can easily move from one location to another. So why is this a big deal? In fact, this is more important than it may initially seem.

> 这个问题并没有一个真正准确的单字答案。不过，如果非要我给出一个词，那就是：**超文本**（hypertext）。诚然，电子邮件和 Usenet 等应用允许用户发送和接收信息，FTP 也能让用户访问服务器上的一组文件。但这些方法缺乏一种能够轻松表示文档之间关系或提供从一个文档跳转到另一个文档的机制。高度简化地说，超文本做的正是这件事：它允许文档创建者在文档中嵌入指向相关信息的链接，这些信息既可以位于同一文档的其他位置，也可以位于其他文档中。借助适当的软件，用户可以轻松地从一个位置跳转到另一个位置。这有什么了不起的呢？事实上，它比初看起来要重要得多。

Without some way of linking documents together, they remain in unconnected islands. In some ways, hypertext-linked documents are to unlinked documents what networked computers are to those that are not networked.

> 如果没有某种方式将文档链接在一起，它们就会成为彼此孤立的“信息孤岛”。在某种意义上，超文本链接的文档之于未链接的文档，正如联网的计算机之于未联网的计算机。

### History of Hypertext / 超文本的历史

The ideas behind hypertext actually go back far beyond the Web and even electronic computers. Vannevar Bush (1890–1974) is generally credited with introducing the idea in his 1945 description of a theoretical device called the Memex, which was intended to be used to store and retrieve documents. He described the concept of a trail that would link together related information to make it easier to organize and access the information in the device.

> 超文本背后的思想实际上远远早于万维网，甚至早于电子计算机。人们普遍认为，万尼瓦尔·布什（Vannevar Bush，1890–1974）在其 1945 年对一种名为 Memex 的理论设备的描述中首次提出了这一想法，该设备旨在用于存储和检索文档。他描述了一种“关联轨迹（trail）”的概念，将相关信息链接在一起，从而使设备中的信息更易于组织和访问。

Bush’s ideas were used as the basis of the work of several researchers who followed. One of these was Ted Nelson, who coined the term hypertext and, in 1960, first described a system called Xanadu, which is considered one of the original hypertext software models.

> 布什的思想成为后来几位研究人员工作的基础。其中之一是泰德·尼尔森（Ted Nelson），他创造了“超文本（hypertext）”一词，并于 1960 年首次描述了一个名为 Xanadu（世外桃源）的系统，该系统被认为是最早的超文本软件模型之一。

The history of the Web itself goes back to 1989 at CERN, the European Organization for Nuclear Research, in Geneva. (The acronym stands for Conseil Européen pour la Recherche Nucléaire, the French name of the organization.) Many of the projects undertaken at CERN were large and complex, and they took many years to complete. They also involved many scientists who had to work with and share related documents.

> 万维网本身的历史可以追溯到 1989 年位于日内瓦的欧洲核子研究组织（CERN，其缩写源自该组织的法语名称 Conseil Européen pour la Recherche Nucléaire）。CERN 承担的许多项目规模庞大且结构复杂，往往需要数年才能完成，还涉及众多需要协作并共享相关文档的科学家。

A researcher at CERN, Tim Berners-Lee, proposed the idea of creating a “web” of electronically linked documents. The rapidly growing Internet was the obvious conduit for this project. He designed the first (very crude and simple) version of HTTP for TCP/IP in 1990. He was also responsible for developing or co-developing several of the other key concepts and components behind the Web, such as Uniform Resource Identifiers (URIs) and HTML.

> CERN 的一位研究员蒂姆·伯纳斯-李（Tim Berners-Lee）提出了创建一个由电子链接文档组成的“网（web）”的想法。迅速发展的互联网自然成为该项目的理想载体。1990 年，他为 TCP/IP 设计了 HTTP 的第一个版本（非常粗糙且简单）。他还负责开发或合作开发了万维网背后的其他几个关键概念和组件，例如统一资源标识符（URI）和 HTML。

The ability to link documents and files had tremendous appeal, and it took little time before creative individuals found many different uses for this new technology. The early 1990s saw a flurry of development activity. Web server and client software was developed and refined, and the first graphical web browser, Mosaic, was created by the National Center for Supercomputer Applications (NCSA) in 1993. (The developer of this program, Marc Andreessen, eventually formed Netscape Communications.)

> 链接文档和文件的能力具有巨大的吸引力，没过多久，富有创造力的人们就为这项新技术找到了许多不同的用途。20 世纪 90 年代初掀起了一股开发热潮。Web 服务器和客户端软件得到开发与完善，美国国家超级计算应用中心（NCSA）于 1993 年创建了第一个图形化 Web 浏览器 Mosaic。（该程序的开发者马克·安德森后来创立了网景通信公司 Netscape Communications。）

Once the Web started to form, it grew very quickly indeed. In fact, to call the growth of the Web anything but explosive would not do it justice. In early 1993, only 50 active HTTP web servers existed. By late 1993, more than 1,000 were in service. By late 1995, thousands of new websites were coming online every day, and HTTP requests and responses had overtaken all other TCP/IP application traffic. By the end of the decade, millions of websites and more than a billion documents were available on the Web.

> 万维网一旦开始成形，其发展速度可谓极其惊人。事实上，若不用“爆炸式增长”来形容，都不足以体现其迅猛势头。1993 年初，活跃的 HTTP Web 服务器仅有 50 台；到 1993 年底，投入运行的已超过 1,000 台。到 1995 年底，每天都有数千个新网站上线，HTTP 请求和响应的流量已超过所有其他 TCP/IP 应用的总和。到 20 世纪末，万维网上已有数百万个网站和超过十亿份文档。

### The World Wide Web Today / 今日的万维网

While the rapid growth in the size of the Web is amazing, what is even more fascinating is its growth in scope. Since you are reading a book about networking, you are most likely a Web user who is familiar with the incredible array of different types of information you can find on the Web today. Early hypertext systems were based on the use of only text documents; today the Web is a world of many media including pictures, sounds, and movies. The term hypertext has in many contexts been replaced with the more generic hypermedia—functionally, if not officially.

> 虽然万维网规模的飞速膨胀令人惊叹，但更引人入胜的是其应用范围的拓展。既然你在阅读一本关于网络技术的书，你很可能也是一名 Web 用户，熟悉如今在万维网上可以找到的琳琅满目的各种信息。早期的超文本系统仅基于文本文档；而今天的万维网则是一个包含图片、声音和视频在内的多媒体世界。在许多语境下，“超文本（hypertext）”一词即使在官方定义上尚未被取代，但在功能意义上已被更通用的“超媒体（hypermedia）”所取代。

The Web has also moved beyond providing simple document retrieval to providing a myriad of services. A website can serve up much more than just documents, allowing users to run thousands of kinds of programs to do everything from shop to play music or games online. Websites are also blurring the lines between different types of applications, offering Web-based email, Web-based Usenet access, bulletin boards, and other interactive forums for discussion.

> 万维网还超越了单纯的文档检索，开始提供数不胜数的服务。一个网站所能提供的远不止文档，它允许用户运行成千上万种程序，从在线购物到听音乐、玩游戏，无所不包。网站也在模糊不同类型应用之间的界限，提供基于 Web 的电子邮件、基于 Web 的 Usenet 访问、电子公告板以及其他互动讨论论坛。

The Web has had an impact on both networking and society as a whole that even its most enthusiastic early fans could never have anticipated. In fact, the Web was the ultimate “killer application” for the Internet as a whole. In the early 1990s, big corporations viewed the Web as an amusing curiosity; by the end of the decade, it was for many a business necessity. Millions of individuals and families discovered the wealth of information at their fingertips, and Internet access became for many another necessary utility, like telephone service. In fact, the huge increase in Web traffic volume spawned the spending of billions of dollars on Internet infrastructure.

> 万维网对网络技术乃至整个社会产生的影响，连它早期最狂热的支持者都未曾料到。事实上，万维网是整个互联网终极的“杀手级应用”。20 世纪 90 年代初，大公司还将万维网视为一个有趣的新奇玩意儿；而到了 90 年代末，它已成为许多企业不可或缺的商业必需品。数以百万计的个人和家庭发现海量信息触手可及，互联网接入对许多人来说已成为像电话服务一样的另一项必要公用事业。事实上，Web 流量的巨大增长催生了互联网基础设施领域数十亿美元的投资。

The dot-com collapse of the early twenty-first century took some of the wind out of the Web’s sails. The incredible growth of the Web could not continue at its original pace and has slowed somewhat. But the Web as a whole continues to expand and mature, and it will likely be the most important information and service resource on the Internet for some time to come.

> 21 世纪初的互联网泡沫破裂让万维网的发展势头有所放缓。万维网难以一直维持最初那种惊人的增速，增长脚步确实慢了下来。但作为一个整体，万维网仍在不断扩张和成熟，而且在未来很长一段时间内，它仍将是互联网上最重要的信息和服务资源。

> **[Key Concept / 核心概念]** The World Wide Web (the Web or WWW) began in 1989 as a project designed to facilitate the representation of relationships between documents and the sharing of information between researchers. The main feature of the Web that makes it so powerful is hypertext, which allows links to be made from one document to another. The many benefits of the Web caused it to grow in only a few short years from a small application to the largest and arguably most important application in the world of networking. It is largely responsible for bringing the Internet into the mainstream of society.
>
> 万维网（Web 或 WWW）始于 1989 年，最初是一个旨在便于表示文档间关系以及在研究人员之间共享信息的项目。使万维网如此强大的主要特性是超文本，它允许从一个文档创建指向另一个文档的链接。万维网的诸多优势使其在短短几年内就从一个小型应用发展成为网络世界中规模最大、也可以说是最重要的应用。在很大程度上，正是它将互联网带入了社会主流。

## World Wide Web System Concepts and Components / 万维网系统概念与组件

Hypertext is the main concept that makes the Web more than just another message transfer system. However, the idea behind hypertext had been around for decades before the Web was born, as had certain software products based on that idea. Obviously, more than just a concept is needed for an idea to be developed into a successful system.

> 超文本是使万维网超越普通消息传输系统的核心概念。然而，在万维网诞生前的几十年里，超文本的思想早已存在，基于这一思想的某些软件产品也已出现。显然，要将一个想法发展成一个成功的系统，仅仅依靠一个概念是远远不够的。

The Web became a phenomenon because it combined the basic idea of hypertext with several other concepts and technologies to create a rich, comprehensive mechanism for interactive communication. This system today encompasses so many different concepts and software elements, and is so integrated with other technologies, that it’s difficult to find any two people who agree on what exactly the Web comprises, and which parts are most critical.

> 万维网之所以成为一种现象级技术，是因为它将超文本的基本理念与其他若干概念和技术结合起来，创造了一种丰富、全面的交互式通信机制。如今，这一系统涵盖了如此之多的概念和软件元素，并且与其他技术高度融合，以至于很难找到两个人在“万维网究竟包含什么、哪些部分最为关键”这一问题上完全达成一致。

For example, one of the keys to the success of the Web is undeniably the combination of the TCP/IP internetworking protocol suite and the Internet infrastructure that connects together the computers of the world. Is the Internet then an essential component of the Web? In many ways, it is; and, in fact, due to how popular the Web is today, it is common to hear people refer to the Web as the Internet. We know that this is not a precise use of terms, of course, but it shows how important the Web has become and how closely it is tied to the Internet.

> 例如，不可否认，万维网成功的关键之一在于 TCP/IP 网际互联协议族与将全球计算机连接起来的互联网基础设施的结合。那么，互联网是否是万维网的一个基本组成部分呢？在很多方面，确实如此；事实上，由于如今万维网极其普及，人们经常把万维网直接称为互联网。当然，我们知道这种用词并不严谨，但这恰恰表明了万维网有多么重要，以及它与互联网的联系有多么紧密。

### Major Functional Components of the Web / 万维网的主要功能组件

While the Internet and TCP/IP are obviously important parts of the Web’s success, they are generic in nature. When it comes to defining the Web system itself more specifically, three particular components are usually considered most essential (see Figure 79-1):

> 虽然互联网和 TCP/IP 显然是万维网成功的重要因素，但它们本质上是通用基础设施。当更具体地定义万维网系统本身时，通常认为以下三个特定组件最为核心（见图 79-1）：

- **Hypertext Markup Language** HTML is a text language used to define hypertext documents. The idea behind HTML was to add simple constructs, called tags, to regular text documents, to enable the linking of one document to another, as well as to allow special data formatting and the combining of different types of media. HTML has become the standard language for implementing information in hypertext and has spawned the creation of numerous related languages.

> - **超文本标记语言（HTML）**：HTML 是一种用于定义超文本文档的文本语言。HTML 的设计理念是在普通文本文档中添加称为“标签（tag）”的简单结构，以实现文档之间的相互链接，并支持特殊的数据格式化以及多种媒体的组合。HTML 已成为以超文本形式实现信息的标准语言，并催生了众多相关语言。

- **Hypertext Transfer Protocol** HTTP is the TCP/IP application layer protocol that implements the Web, by enabling the transfer of hypertext documents and other files between a client and server. HTTP began as a very crude protocol for transferring HTML documents between computers, and it has evolved to a full-featured and sophisticated messaging protocol. It supports transfers of many different kinds of documents, streaming of multiple files on a connection, and various advanced features including caching, proxying, and authentication.

> - **超文本传输协议（HTTP）**：HTTP 是实现万维网的 TCP/IP 应用层协议，用于在客户端和服务器之间传输超文本文档及其他文件。HTTP 最初只是一个非常简陋的协议，用于在计算机之间传输 HTML 文档，如今已演变为一个功能完备且复杂的消息传递协议。它支持传输多种不同类型的文档、在单个连接上流式传输多个文件，以及包括缓存、代理和身份验证在内的各种高级功能。

- **Uniform Resource Identifiers** URIs are used to define labels that identify resources on an internetwork so that they can be easily found and referenced. URIs were originally developed to provide a means by which the users of the Web could locate hypertext documents so they could be retrieved. URIs are actually not specific to the Web, though they are most often associated with the Web and HTTP.

> - **统一资源标识符（URI）**：URI 用于定义标识互联网上资源的标签，以便于查找和引用。URI 最初是为了让万维网用户能够定位超文本文档以便检索而开发的。实际上，URI 并非万维网所独有，尽管它最常与万维网和 HTTP 联系在一起。

![Figure 79-1: Major functional components of the World Wide Web / 图 79-1：万维网的主要功能组件](images/fig_79_1.png)

*Figure 79-1: Major functional components of the World Wide Web*

> *图 79-1：万维网的主要功能组件*

> **[Note / 说明]** Uniform Resource Locators (URLs) are actually a subset of Uniform Resource Identifiers (URIs). The terms are often used interchangeably in World Wide Web discussions.
>
> 统一资源定位符（URL）实际上是统一资源标识符（URI）的一个子集。在讨论万维网时，这两个术语经常互换使用。

All three of these components were created and developed at around the same time, and taken together they represent the key technologies that define the Web. In this chapter, I’ll describe HTML and the use of URIs in the context of the Web. HTTP is really the heart of the Web and is covered in the remaining five chapters of this part of the book.

> 这三个组件大致是在同一时期创建和开发的，它们合在一起构成了定义万维网的关键技术。在本章中，我将介绍 HTML 以及 URI 在万维网背景下的使用。HTTP 才是万维网真正的灵魂所在，将在本部分其余五章中进行详细介绍。

### Web Servers and Web Browsers / Web 服务器与 Web 浏览器

These three main Web components are supplemented by a number of other elements that play supporting roles in rounding out the system as a whole. Chief among these are the hardware and software used to implement client/server communication that makes the Web work, also illustrated in Figure 79-1: web servers and web browsers.

> 除了这三个主要组件外，还有许多其他元素起着辅助作用，共同完善了整个系统。其中最主要的是用于实现客户端/服务器通信、支撑万维网运转的硬件和软件（同样如图 79-1 所示）：Web 服务器和 Web 浏览器。

Web servers are computers that run special server software that allows them to provide hypertext documents and other files to clients who request them. Millions of such machines around the world now serve as a virtual distributed repository of the enormous wealth of information that the Web represents.

> Web 服务器是运行专用服务器软件的计算机，它们能够向发出请求的客户端提供超文本文档和其他文件。如今，全球有数百万台这样的机器，共同构成了万维网所代表的庞大信息宝库的虚拟分布式存储库。

Web browsers are HTTP client software programs that run on TCP/IP client computers to access web documents on web servers. These browser programs retrieve hypertext documents and display them, and they also implement many of the Web’s advanced features, such as caching. Today’s browsers support a wide variety of media, allowing the Web to implement many different functions aside from hypertext document transfer. Examples include displaying images, playing sounds, and implementing interactive programs.

> Web 浏览器是运行在 TCP/IP 客户端计算机上的 HTTP 客户端软件程序，用于访问 Web 服务器上的网页文档。这些浏览器程序检索并显示超文本文档，同时还实现了万维网的许多高级功能，如缓存。如今的浏览器支持多种多样的媒体，使万维网在超文本文档传输之外还能实现许多不同的功能，例如显示图像、播放声音和运行交互式程序。

Last, but certainly not least, the users of the Web are perhaps its most important component. User involvement has had more of a role in shaping the development of Web technology than any other networking application. The Web began as a simple means of exchanging documents; today, it has grown to encompass thousands of different applications and services, largely as a result of the creativity of its users. Content providers have pushed the boundaries of what the Web can do by creating new ideas for information and services to satisfy the insatiable demands of the end-user community.

> 最后但同样重要的是，万维网的用户也许是其最关键的组成部分。与其他任何网络应用相比，用户的参与在塑造万维网技术发展方面发挥了更大的作用。万维网最初只是一种交换文档的简单方式；而今天，它已发展成为涵盖数千种不同应用和服务的庞大体系，这在很大程度上归功于用户的创造力。内容提供商不断提出新的信息和服务创意，以满足终端用户群体永不满足的需求，从而不断拓展万维网的能力边界。

> **[Key Concept / 核心概念]** The World Wide Web is a complete system comprising a number of related components, of which three are most essential. Hypertext Markup Language (HTML) describes how hypertext documents are constructed. HTML allows links between documents to be represented. The Hypertext Transfer Protocol (HTTP) is the application layer protocol that moves hypertext and other documents over the Web. The Uniform Resource Identifier (URI) mechanism provides a consistent means of identifying resources, both on the Web and more generally on the Internet as a whole.
>
> 万维网是一个由多个相关组件构成的完整系统，其中三个最为核心。超文本标记语言（HTML）描述如何构建超文本文档，并允许表示文档之间的链接。超文本传输协议（HTTP）是在万维网上传输超文本及其他文档的应用层协议。统一资源标识符（URI）机制则为在万维网以及更广泛的整个互联网上标识资源提供了一种一致的方法。

## World Wide Web Media and the Hypertext Markup Language / 万维网媒体与超文本标记语言

I’ve said the Web is based around the central concept of hypertext. The prefix hyper usually means above or beyond, and thus hypertext is like text but goes beyond it in terms of functionality. Documents written in hypertext are similar to regular text files but include information that implements hypertext functions. These are usually called hypertext documents or hypertext files.

> 前面说过，万维网围绕着超文本这一核心概念构建。前缀“hyper”通常意为“在……之上”或“超越”，因此超文本类似于文本，但在功能上超越了普通文本。用超文本编写的文档与常规文本文件相似，但包含了实现超文本功能的信息。这类文档通常称为超文本文档或超文本文件。

The extra information in a hypertext document is used to tell the computer program that displays the file how to format it. This information takes the form of special instructions that are interspersed with the actual text of the document itself, which are written according to the syntax of a defining language. This addition of extra elements to the content of a document is commonly called marking up the document.

> 超文本文档中的额外信息用于告诉显示该文件的计算机程序该如何对其进行格式化。这些信息以特殊指令的形式穿插在文档本身的实际文本之间，并按照某种定义语言的语法编写。向文档内容中添加额外元素的过程通常称为“标记（marking up）”文档。

### Overview of HTML / HTML 概述

HTML is one of the three primary system components of the Web and was invented in 1990 by the creator of the Web, Tim Berners-Lee. It was not created in a vacuum; rather, it is a specific application of the general concept of a markup language that is described in ISO standard 8879:1986—the Standard Generalized Markup Language (SGML).

> HTML 是万维网的三大主要系统组件之一，由万维网创始人蒂姆·伯纳斯-李于 1990 年发明。它并非凭空产生，而是 ISO 8879:1986 标准——标准通用标记语言（SGML）中所描述的通用标记语言概念的一个具体应用。

A markup language defines special items that provide information to the software displaying the document about how it should be presented. For the purposes of hypertext, the most basic type of information in a document is a special instruction that specifies how one document can be linked to another—after all, this linking process is the defining attribute of hypertext.

> 标记语言定义了一些特殊项目，为显示文档的软件提供关于如何呈现文档的信息。就超文本而言，文档中最基本的信息类型是指定一个文档如何链接到另一个文档的特殊指令——毕竟，这种链接过程正是超文本的本质属性。

However, HTML goes far beyond just this; it defines a full set of text codes used for describing nearly every aspect of how a document is shown to a user. This includes instructions for formatting text (such as defining its color, size, and alignment), interactive forms, methods for displaying tabular data, specifications for how to present images and other media along with the document, and much more. In theory, the language is only supposed to define the document and leave how it should be displayed up to the browser, but in practice, modern HTML documents also usually contain rather specific instructions for how their information should be presented.

> 不过，HTML 的功能远不止于此；它定义了一整套文本代码，用于描述文档呈现给用户的几乎每一个方面。这包括格式化文本的指令（如定义颜色、大小和对齐方式）、交互式表单、显示表格数据的方法、说明如何与文档一起呈现图像及其他媒体的规范等等。理论上，该语言只应负责定义文档结构，而将具体如何显示交由浏览器决定，但在实践中，现代 HTML 文档通常也包含关于如何呈现其信息的相当具体的指令。

To do justice to HTML, I would need to devote several dozen pages to the subject. I have decided not to do this, because even though HTML is an important part of the Web, it is actually not that important in understanding how the Web works. Knowing HTML is essential if you are writing Web content, and it is also critical if you want to understand how to write Web software. Perhaps ironically, though, to the actual mechanisms that make the Web work, such as HTTP, a document is a document. HTTP is not designed under the assumption that it will transfer HTML, and in most cases, servers do not even look at the contents of an HTML file—they just transfer it.

> 如果要完整详尽地介绍 HTML，我需要花上几十页的篇幅。但我决定不这么做，因为尽管 HTML 是万维网的重要组成部分，但对于理解万维网的工作原理而言，它其实并没有那么重要。如果你要编写网页内容，掌握 HTML 必不可少；如果你想理解如何编写 Web 软件，它同样至关重要。然而，略具讽刺意味的是，对于像 HTTP 这样真正使万维网运转的机制来说，文档就是文档。HTTP 并不是在“只会传输 HTML”的假设下设计的，在大多数情况下，服务器甚至根本不查看 HTML 文件的内容——它们只是把它传输过去而已。

That said, a basic understanding of HTML is important, and it just wouldn’t seem right not to provide at least an overview of the language, so I will do that here. I encourage you to seek out one of the many good HTML resources if you want to learn more—you’ll find dozens of them on the Web (where else?).

> 话虽如此，对 HTML 有一个基本了解仍然很重要，如果连该语言的概述都不提供，似乎也说不过去，所以我将在此做简要介绍。如果你想了解更多，我鼓励你去查找众多优秀的 HTML 资源之一——在万维网上就能找到几十个（还能在哪儿呢？）。

### HTML Elements and Tags / HTML 元素与标签

In simplest terms, an HTML document is a plain ASCII text file, like an email message or other text document. The biggest difference between HTML and regular text is that HTML documents are structured; that is, the document is logically organized into a series of elements that are arranged according to the rules of the language. Each element defines one part of the document as a whole. The title of a document, a paragraph, a table, and a hyperlink to another document are all examples of elements.

> 用最简单的话说，HTML 文档就是一个纯 ASCII 文本文件，就像电子邮件消息或其他文本文档一样。HTML 与普通文本最大的区别在于 HTML 文档是**结构化**的；也就是说，文档在逻辑上被组织成一系列按照该语言规则排列的**元素（element）**。每个元素定义了整个文档的一部分。文档的标题、一个段落、一个表格以及指向另一文档的超链接，都是元素的例子。

Each element is described using special text tags that follow a particular syntax. Each tag begins with the `<` symbol, which is then followed by the (case-insensitive) element name, and optionally, additional parameters that describe the element. The tag ends with the `>` symbol. Here’s how a tag looks generally:

> 每个元素都使用遵循特定语法的特殊文本**标签（tag）**来描述。每个标签以 `<` 符号开头，后跟（不区分大小写的）元素名称，以及可选的用于描述该元素的附加参数，最后以 `>` 符号结尾。标签的一般形式如下：

```html
<element parameter1="value1" parameter2="value2". . .>
```

Some elements are entirely described by the presence of a tag, and in such cases, that tag is the entire element. More often, tags occur in pairs surrounding the actual content of the element; the start tag begins with the name of the element, and the end tag begins with a slash symbol followed by the name of the element. For example, the title of a document is an element that can be defined as follows:

> 有些元素完全由一个单独的标签来描述，在这种情况下，该标签本身就是整个元素。但更常见的情况是标签成对出现，包裹着元素的实际内容；开始标签以元素名称开头，结束标签以斜杠符号后跟元素名称组成。例如，文档的标题是一个可以这样定义的元素：

```html
<title>This Is A Great Story</title>
```

The content of each element can contain other elements, which causes tags to be nested within each other. For example, if we wanted to highlight the word Great in our title by displaying it in bold letters, we can add the `<b>` tag as follows:

> 每个元素的内容还可以包含其他元素，这会导致标签彼此嵌套。例如，如果我们想通过以粗体显示来突出标题中的“Great”一词，可以像下面这样添加 `<b>` 标签：

```html
<title>This Is A <b>Great</b> Story</title>
```

Each whole HTML document is defined as a single element called html; the whole document is enclosed in `<html>` and `</html>` tags. Within this element, the document is divided into two standard subelements that must be present in each document: the head and the body. The head of the document contains information that describes the document and how it is to be processed; it most commonly contains the title of the document. The body contains the actual content of the document. These three elements define the basic HTML document structure, as follows:

> 每一份完整的 HTML 文档都被定义为一个名为 `html` 的单一元素；整个文档都包含在 `<html>` 和 `</html>` 标签之间。在这个元素内部，文档被分为两个每个文档都必须具备的标准子元素：`head`（头部）和 `body`（主体）。文档的头部包含描述文档及如何处理它的信息，最常见的就是文档标题。主体包含文档的实际内容。这三个元素定义了基本的 HTML 文档结构，如下所示：

```html
<html>
<head>
(head elements go here...)
</head>
<body>
(body elements go here...)
</body>
</html>
```

The bulk of the document consists of the body elements that are placed between the `<body>` and `</body>` tags. HTML documents can range from very simple bodies containing only elements such as text paragraphs and perhaps a few links, to very sophisticated documents that are computer-generated and contain hundreds or even thousands of nested tags of various sorts.

> 文档的主体部分由放置在 `<body>` 和 `</body>` 标签之间的主体元素构成。HTML 文档既可以非常简洁，仅包含文本段落和几个链接等元素；也可以非常复杂，由计算机自动生成，包含成百上千个各种类型的嵌套标签。

### Common HTML Elements / 常见 HTML 元素

Table 79-1 provides a brief description of some of the more common elements used in the body of an HTML message and the tags that define them, to give you a feel for how the language works.

> 表 79-1 简要介绍了 HTML 消息主体中使用的一些较常见元素及其定义标签，以便你感受一下这门语言的工作方式。

![Table 79-1: Common HTML Elements / 表 79-1：常见 HTML 元素](images/table_79_1.png)

![Table 79-1: Common HTML Elements (continued) / 表 79-1：常见 HTML 元素（续）](images/table_79_1_cont.png)

### Common Text Formatting Tags / 常见文本格式化标签

Numerous tags are used to format the appearance of text within a document; here are some of the more common ones:

> 有许多标签用于格式化文档中文本的外观；以下是一些较常见的标签：

- `<b>text</b>` Present the enclosed text in boldface.
- `<i>text</i>` Present the enclosed text in italics.
- `<u>text</u>` Present the enclosed text underlined.
- `<font (parameters)>text</font>` Present the enclosed text using the indicated font type, size, or color.

> - `<b>text</b>`：将所包含的文本以粗体显示。
> - `<i>text</i>`：将所包含的文本以斜体显示。
> - `<u>text</u>`：将所包含的文本加下划线显示。
> - `<font (parameters)>text</font>`：使用指定的字体类型、大小或颜色显示所包含的文本。

This is just the tip of the iceberg when it comes to HTML. If you are not familiar with HTML, however, knowing these basic tags should help you interpret basic HTML documents and learn how HTTP works.

> 就 HTML 而言，这仅仅是冰山一角。不过，如果你之前不熟悉 HTML，了解这些基本标签应当有助于你理解基本的 HTML 文档并学习 HTTP 的工作原理。

> **[Key Concept / 核心概念]** The language used by World Wide Web hypertext documents is called HTML. HTML documents are like ASCII text files, but they are arranged using a special structure of HTML elements that define the different parts of the document and how they should be displayed to the user. Each element is described using special text tags that define it and its characteristics.
>
> 万维网超文本文档所使用的语言称为 HTML。HTML 文档类似于 ASCII 文本文件，但采用特殊的 HTML 元素结构进行编排，这些元素定义了文档的不同部分以及它们应如何呈现给用户。每个元素都通过定义它及其特征的特殊文本标签来描述。

## World Wide Web Addressing: HTTP Uniform Resource Locators / 万维网寻址：HTTP 统一资源定位符

The main reason that hypertext is so powerful and useful is that it allows related documents to be linked together. In the case of the Web, this is done using a special set of HTML tags that specifies in one document the name of another document that is related in some important way. A user can move from one document to the next using a simple mouse click. The Web has succeeded largely on the basis of this simple and elegant method of referral.

> 超文本之所以如此强大且实用，主要原因在于它允许将相关文档链接在一起。在万维网中，这是通过使用一组特殊的 HTML 标签来实现的，这些标签在一个文档中指定了与之具有某种重要关联的另一个文档的名称。用户只需简单点击鼠标，就能从一个文档跳转到下一个文档。万维网的成功在很大程度上归功于这种简单而优雅的引用方式。

The notion of hyperlinking has some important implications on how Web documents and other resources are addressed. Even though the Web is at its heart a message transfer protocol similar to FTP, the need to be able to define hyperlinks meant that the traditional FTP model of using a set of commands to specify how to retrieve a resource had to be abandoned. Instead, a system was needed whereby a resource could be uniquely specified using a simple, compact string.

> 超链接的概念对 Web 文档及其他资源的寻址方式产生了重要影响。尽管万维网的核心是一种类似于 FTP 的消息传输协议，但定义超链接的需求意味着必须摒弃传统 FTP 那种使用一组命令来指定如何检索资源的模式。取而代之的，是一种能够使用简单、紧凑的字符串来唯一指定资源的系统。

The result of this need was the definition of one of the three primary elements of the Web: the URI. URIs are divided into two categories: Uniform Resource Locators (URLs) and Uniform Resource Names (URNs). While URIs, URLs, and URNs grew out of the development of the Web, they have now been generalized to provide an addressing mechanism for a wide assortment of TCP/IP application layer protocols. They are described in detail in Chapter 70. Here, we will look at how they are used specifically for the Web.

> 这一需求催生了万维网三大基本要素之一的定义：URI。URI 分为两类：统一资源定位符（URL）和统一资源名称（URN）。虽然 URI、URL 和 URN 源自万维网的发展，但如今它们已被推广为各种各样的 TCP/IP 应用层协议提供寻址机制。第 70 章对它们有详细介绍。在这里，我们重点看看它们在万维网中的具体用法。

Currently, the Web uses URLs almost exclusively; URNs are still in development. Web URLs specify the use of HTTP for resource retrieval and are thus normally called HTTP URLs. These URLs allow a resource such as a document, graphical image, or multimedia file to be uniquely addressed by specifying the host name, directory path, and filename where it is located.

> 目前，万维网几乎只使用 URL；URN 仍处于发展阶段。Web URL 指定使用 HTTP 来检索资源，因此通常称为 HTTP URL。这些 URL 通过指定资源所在的主机名、目录路径和文件名，使文档、图形图像或多媒体文件等资源能够被唯一地寻址。

> **[Key Concept / 核心概念]** Uniform Resource Identifiers (URIs) were developed to allow World Wide Web resources to be easily and consistently identified; they are also now used for other protocols and applications. The type of URI currently used on the Web is the Uniform Resource Locator (URL), which identifies the use of HTTP to retrieve a resource, and provides information on where and how it can be found and retrieved.
>
> 统一资源标识符（URI）最初是为便于一致地标识万维网资源而开发的；如今也用于其他协议和应用程序。目前万维网上使用的 URI 类型是统一资源定位符（URL），它指明使用 HTTP 来检索资源，并提供关于在何处以及如何找到并检索该资源的信息。

### HTTP URL Syntax / HTTP URL 语法

HTTP URLs may be absolute or relative (see “URL Relative Syntax and Base URLs” in Chapter 70 for details on the difference between them). Absolute URLs are usually used for hyperlinks from one website to another or by users requesting a new document without any prior context. Absolute HTTP URLs are based on the following common Internet URL syntax:

> HTTP URL 可以是绝对的，也可以是相对的（有关二者差异的详情，请参阅第 70 章中的“URL 相对语法和基准 URL”）。绝对 URL 通常用于从一个网站跳转到另一个网站的超链接，或用于用户在没有任何先前上下文的情况下请求新文档。绝对 HTTP URL 基于以下通用的互联网 URL 语法：

```text
<scheme>://<user>:<password>@<host>:<port>/<urlpath>;<params>?<query>#<fragment>
```

For the Web, the scheme is `http:`, and the semantics of the different URL elements are defined to have meanings that are relevant to the Web. The general structure of an HTTP URL looks like this:

> 对于万维网来说，方案（scheme）是 `http:`，并且各个 URL 元素的语义都被定义为与万维网相关的含义。HTTP URL 的一般结构如下所示：

```text
http://<user>:<password>@<host>:<port>/<url-path>?<query>#<bookmark>
```

These syntactic elements are specifically defined for HTTP absolute URLs as follows:

> 这些语法元素针对 HTTP 绝对 URL 的具体定义如下：

- **`<user>` and `<password>`** Optional authentication information, for resources located on password-protected servers. This construct is rarely used in practice, so most people don’t realize it is an option. It has thus become a target of abuse by con artists who use it to obscure undesirable URLs.

> - **`<user>` 和 `<password>`**：可选的身份验证信息，用于位于受密码保护的服务器上的资源。这种结构在实践中很少使用，因此大多数人并不知道还有这个选项，结果它成了骗子用来掩盖不良 URL 的滥用目标。

- **`<host>`** The host name of the web server where the resource is located. This is usually a fully qualified Domain Name System (DNS) domain name, but it may also be an IP address.

> - **`<host>`**：资源所在的 Web 服务器的主机名。这通常是一个完全限定域名（FQDN）形式的 DNS 域名，但也可以是 IP 地址。

- **`<port>`** The TCP port number to use for connecting to the web server. This defaults to port 80 for HTTP and is usually omitted. In rare cases, you may see some other port number used, sometimes to allow two copies of web server software devoted to different uses on the same IP address. Port 8080 is especially common as an alternative.

> - **`<port>`**：用于连接到 Web 服务器的 TCP 端口号。对于 HTTP，默认端口为 80，通常可以省略。在极少数情况下，你可能会看到使用其他端口号，有时是为了在同一 IP 地址上运行两份用于不同目的的 Web 服务器软件副本。端口 8080 作为替代端口尤为常见。

- **`<url-path>`** The path pointing to the specific resource to be retrieved using HTTP. This is usually a full directory path expressing the sequence of directories to be traversed from the root directory to the place where the resource is located, and then the resource’s name. It’s important to remember that the path is case-sensitive, even though DNS domain names are not.

> - **`<url-path>`**：指向要使用 HTTP 检索的具体资源的路径。这通常是一个完整的目录路径，表示从根目录开始遍历到资源所在位置所经过的目录序列，随后是资源名称。务必记住，该路径是区分大小写的，尽管 DNS 域名并不区分大小写。

- **`<query>`** An optional query or other information to be passed to the web server. This feature is commonly used to implement interactive functions, because the query value can be specified by the user and then be passed from the web browser to the web server. The alternative method is by using the HTTP POST method.

> - **`<query>`**：要传递给 Web 服务器的可选查询字符串或其他信息。该功能通常用于实现交互功能，因为查询值可以由用户指定，然后从 Web 浏览器传递给 Web 服务器。另一种替代方法是使用 HTTP POST 方法。

- **`<bookmark>`** Identifies a particular location within an HTML document. This is commonly used in very large HTML documents to allow a user to click a hyperlink and scroll to a particular place in the document. See the example near the end of Table 79-1.

> - **`<bookmark>`**：标识 HTML 文档内的特定位置。这通常用于非常大的 HTML 文档，让用户可以点击超链接并滚动到文档中的特定位置。请参阅表 79-1 末尾附近的示例。

Although the URL syntax for the Web is quite rich and potentially complex, most Web URLs are actually quite short. The vast majority of these components are omitted, especially the user, password, port, and bookmark elements. Queries are used only for special purposes. This leaves the more simplified form you will usually encounter for URLs:

> 尽管万维网的 URL 语法相当丰富且可能很复杂，但大多数 Web URL 实际上都相当简短。绝大多数组件都被省略了，尤其是用户、密码、端口和书签元素；查询字符串也仅用于特殊用途。剩下的就是你通常见到的更简化的 URL 形式：

```text
http://<host>/<url-path>
```

### Resource Paths and Directory Listings / 资源路径与目录列表

The `<url-path>` used to reference a particular document can also be omitted. This provides a convenient way for a user to see what content is offered on a website without needing to know what particular document to request. For example, a user who wants to see the current headlines on CNN would go to `http://www.cnn.com`. In this case, the request is sent to the web server for the null document (represented by `/`, which is implied if it is not specified; technically, you are supposed to specify `http://www.cnn.com/`).

> 用于引用特定文档的 `<url-path>` 也可以省略。这为用户提供了一种方便的方式，无需知道具体要请求哪个文档，就能查看网站提供了哪些内容。例如，想看 CNN 最新头条新闻的用户会访问 `http://www.cnn.com`。在这种情况下，向 Web 服务器发送的是对“空文档”（用 `/` 表示，未指定时会隐式补上；严格来说，应当写成 `http://www.cnn.com/`）的请求。

How a `/` request is handled depends on the server. Technically, such a request is actually asking the server, “Please show me the contents of the root directory of the server.” However, this is both ugly (a listing of filenames is not the best way to make a first impression) and a potential security issue (as anyone can see the name of every file on the server). Instead, most HTTP servers are set up to recognize such requests automatically and return a default document, often named something like `index.html` or `default.html`. Many servers will similarly return a default document of some sort if any other directory is specified in a URL; for example, typing `http://www.pcguide.com/ref` in the URL address bar of a web browser actually returns `http://www.pcguide.com/ref/index.htm`.

> `/` 请求的处理方式取决于服务器。从技术上讲，这样的请求实际上是在问服务器：“请向我显示服务器根目录的内容。”然而，这既不美观（一堆文件名列表可不是给访客留下好第一印象的方式），也存在潜在的安全隐患（因为任何人都能看到服务器上的每一个文件名）。因此，大多数 HTTP 服务器都被配置为自动识别此类请求并返回一个默认文档，通常命名为 `index.html` 或 `default.html` 之类。如果在 URL 中指定了任何其他目录，许多服务器同样会返回某种默认文档；例如，在 Web 浏览器地址栏中输入 `http://www.pcguide.com/ref`，实际返回的是 `http://www.pcguide.com/ref/index.htm`。

> **[Note / 说明]** While it is technically incorrect to leave the `http://` off an HTTP URL, most web browsers will add it automatically if it’s omitted. As a result, many Web users are in the habit of entering URLs that are simply a host name, such as `www.tcpipguide.com`.
>
> 虽然从技术上讲，省略 HTTP URL 中的 `http://` 是不正确的，但如果省略了它，大多数 Web 浏览器会自动补全。因此，许多 Web 用户养成了只输入主机名作为 URL 的习惯，例如 `www.tcpipguide.com`。

The forms shown here apply to absolute HTTP URLs. URLs may also be relative, which is the norm for links between closely related documents, such as graphics that go with a document, or between documents in a set or project. In this case, usually only a fractional portion of a URL path is specified. This is described fully in Chapter 70.

> 这里展示的形式适用于绝对 HTTP URL。URL 也可以是相对的，这在关系密切的文档之间的链接中非常普遍，例如随文档附带的图形，或者同一套文档或项目中的不同文档之间的链接。在这种情况下，通常只需指定 URL 路径的一部分。第 70 章对此有完整介绍。

# Chapter 80: HTTP General Operation and Connections / 第 80 章：HTTP 常规操作与连接

The Hypertext Transfer Protocol (HTTP) began as an extremely basic protocol, designed to do just one thing: allow a client to send a simple request for a hypertext file and receive it back from the server. Modern HTTP remains at its heart a straightforward request/reply protocol, but now includes many new features and capabilities to support the growing size of the World Wide Web (the Web) and the ever-increasing variety of ways that people have found to use the Web. Therefore, the best place to start explaining HTTP is by looking at its operation as a whole and how communication takes place between a web server and a web client.

> 超文本传输协议（HTTP）最初是一个极为基础的协议，只为做一件事而设计：允许客户端发送一个请求超文本文件的简单请求，并从服务器接收该文件。现代 HTTP 在核心上仍然是一个直接的请求/应答协议，但如今包含了许多新功能和特性，以支持不断膨胀的万维网（Web）规模以及人们不断发掘出的各种 Web 使用方式。因此，解释 HTTP 的最佳切入点是整体审视其运作方式，以及 Web 服务器与 Web 客户端之间是如何进行通信的。

In this chapter, I introduce HTTP by describing its operation in general terms. I start with an overview of HTTP, discussing its versions and the standards that define them. I then discuss its operational model, which is important to understanding how HTTP works. I explain the two types of connections that are supported between HTTP clients and servers, and the method by which requests can be pipelined in the current version of HTTP, HTTP/1.1. I then provide more information about how persistent connections are established, managed, and terminated in HTTP/1.1.

> 在本章中，我将从总体上描述 HTTP 的运作方式来介绍它。首先概述 HTTP，讨论其各个版本以及定义它们的标准。然后讨论其运行模型，这对于理解 HTTP 的工作原理至关重要。我将解释 HTTP 客户端和服务器之间支持的两种连接类型，以及在当前 HTTP 版本 HTTP/1.1 中如何对请求进行流水线化（pipelining）处理。最后，我会提供关于 HTTP/1.1 中持久连接如何建立、管理和终止的更多信息。

## HTTP Versions and Standards / HTTP 版本与标准

The World Wide Web had humble beginnings as a research project at the Swiss research institute, CERN, the European Organization for Nuclear Research. The primary goal of the project was to allow hypertext documents to be electronically linked, so selecting a reference in one document to a second document would cause the reference document to be retrieved. To implement this system, the researchers needed some sort of mechanism to allow a client computer to tell a server to send it a document. To fill this function, the early developers of the Web created a new TCP/IP application layer protocol: the Hypertext Transfer Protocol (HTTP). This first version is now known as HTTP/0.9. Subsequent versions are HTTP/1.0 and HTTP/1.1.

> 万维网起初只是瑞士研究机构——欧洲核子研究组织（CERN）的一个不起眼的研究项目。该项目的主要目标是让超文本文档能够以电子方式相互链接，使得选中某文档中指向另一文档的引用时，能够把被引用的文档检索过来。为了实现这一系统，研究人员需要某种机制，使客户端计算机能够通知服务器向其发送文档。为了完成这一功能，万维网的早期开发者创建了一种新的 TCP/IP 应用层协议：超文本传输协议（HTTP）。这个最初的版本现在称为 HTTP/0.9，后续版本则是 HTTP/1.0 和 HTTP/1.1。

### HTTP/0.9 / HTTP/0.9

The original version of HTTP was intended only for the transfer of hypertext documents, and it was designed to be very simple to make implementation of the fledgling Web easier. This early HTTP specifies that an HTTP client establishes a connection to an HTTP server using the Transmission Control Protocol (TCP). The client then issues a single GET request specifying a resource to be retrieved. The server responds by sending the file as a stream of text bytes, and the connection is terminated. The entire document defining this version of HTTP is only a couple of pages long!

> HTTP 的最初版本仅用于传输超文本文档，且设计得非常简单，以便更容易地实现尚处于起步阶段的万维网。这个早期的 HTTP 规定：HTTP 客户端使用传输控制协议（TCP）与 HTTP 服务器建立连接；接着客户端发出单个 `GET` 请求，指定要检索的资源；服务器则通过以文本字节流的形式发送该文件作出响应，随后连接终止。定义这一版 HTTP 的整个规范文档只有区区两页纸！

This first version of HTTP was functional but extremely limited in its capabilities. It didn’t support the transfer of any types of data other than hypertext, and it didn’t provide any mechanism for any sort of intelligent communication between the client and server. This early HTTP prototype was not up to the task of providing the basis for data transfer for the future of the Web. It was never made an official RFC standard, and, in fact, never even had a formal version number; it is known today as HTTP version 0.9, or HTTP/0.9, using the HTTP version format. I believe this number has no particular significance, other than being a bit smaller than the number of the first official version of the protocol.

> 第一版 HTTP 虽然能用，但功能极其有限。它不支持传输超文本以外的任何数据类型，也没有提供任何让客户端和服务器进行智能通信的机制。这个早期的 HTTP 原型无法胜任为未来万维网的数据传输奠定基础的重任。它从未成为官方 RFC 标准，事实上甚至从未有过正式的版本号；今天人们使用 HTTP 版本格式将其称为 HTTP 0.9 版，或 HTTP/0.9。我认为这个数字并没有什么特别的意义，只不过比该协议第一个正式版本的版本号略小一点而已。

### HTTP/1.0 / HTTP/1.0

HTTP/0.9’s skeleton of functionality formed the basis for a rapid evolution of HTTP in the early 1990s. As the Web grew in size and acceptance, many new ideas and features were incorporated into HTTP. The result of a great deal of development effort was the formalization of the first HTTP standard: version 1.0. The standard for this much enhanced HTTP was published in May 1996 as RFC 1945, “Hypertext Transfer Protocol—HTTP/1.0.” It had been in use for several years prior to that formal publication date, however.

> HTTP/0.9 的功能框架构成了 20 世纪 90 年代初 HTTP 快速演进的基础。随着万维网规模的扩大和普及程度的提高，许多新思想和新特性被纳入 HTTP。经过大量的开发努力，第一个正式的 HTTP 标准得以确立：1.0 版。这一大大增强的 HTTP 标准于 1996 年 5 月作为 RFC 1945（“Hypertext Transfer Protocol—HTTP/1.0”）发布。不过，在正式发布日期之前，它其实已经被使用了好几年。

HTTP/1.0 transformed HTTP from a trivial request/response application to a true messaging protocol. It described a complete message format for HTTP, and explained how it should be used for client requests and server responses. One of the most important changes in HTTP/1.0 was the generalization of the protocol to handle many types of different media, as opposed to strictly hypertext documents. To broaden HTTP’s scope, its developers borrowed concepts and header constructs from the Multipurpose Internet Mail Extensions (MIME) standard defined for email (discussed in Chapter 76). At the same time that it defined much more capable web servers and web clients, HTTP/1.0 retained backward-compatibility with servers and clients still using HTTP/0.9.

> HTTP/1.0 将 HTTP 从一个微不足道的请求/响应应用转变为一个真正的消息传递协议。它描述了完整的 HTTP 消息格式，并说明了如何将其用于客户端请求和服务器响应。HTTP/1.0 最重要的变化之一是将该协议推广到能够处理多种不同类型的媒体，而不再局限于超文本文档。为了拓宽 HTTP 的适用范围，其开发者借鉴了为电子邮件定义的多用途互联网邮件扩展（MIME）标准中的概念和头部结构（第 76 章已讨论）。在定义了功能更强大的 Web 服务器和 Web 客户端的同时，HTTP/1.0 还保留了对仍在使用 HTTP/0.9 的服务器和客户端的向后兼容性。

HTTP/1.0 was the version of HTTP that was widely implemented in the mid-1990s as the Web exploded in popularity. After only a couple of years, HTTP accounted for the majority of the traffic on the burgeoning Internet. The popularity of HTTP was so great that it single-handedly prompted the installation of a lot of new hardware to handle the load of browser requests and web server replies.

> HTTP/1.0 是 20 世纪 90 年代中期万维网爆发式流行时被广泛实现的 HTTP 版本。仅仅过了几年，HTTP 就占据了蓬勃发展的互联网上绝大部分流量。HTTP 如此受欢迎，以至于仅凭一己之力就促使人们部署了大量新硬件，以应对浏览器请求和 Web 服务器应答的负载。

Unfortunately, much of this huge load of traffic was due to some limitations in HTTP itself. These only became apparent due to the tremendous growth in the use of the protocol, which, combined with the normal growing pains of the Internet, led to many frustrated Web users. The inefficiencies of HTTP/1.0 were a result of design limitations, such as the following:

> 不幸的是，这种庞大的流量负载有很大一部分源于 HTTP 本身的一些局限性。这些局限性只是在该协议的使用量出现爆炸式增长后才显现出来，再加上互联网发展过程中的正常“成长烦恼”，让许多 Web 用户感到沮丧。HTTP/1.0 的低效源自以下设计局限：

- The need for each site to be hosted on a different server.
- The fact that each HTTP session handled only one client request.
- A general lack of support for necessary performance-enhancing features such as caching, proxying, and partial resource retrieval.

> - 每个站点都需要托管在不同的服务器上。
> - 每个 HTTP 会话只能处理一个客户端请求。
> - 普遍缺乏对缓存、代理和部分资源检索等必要性能优化功能的支持。

### HTTP/1.1 / HTTP/1.1

While impatient pundits coined sarcastic terms such as the “World Wide Wait,” the Internet Engineering Task Force (IETF) continued to work to improve HTTP. In January 1997, the first draft version of HTTP/1.1 appeared, in RFC 2068. This document was later revised and published as RFC 2616, “Hypertext Transfer Protocol—HTTP/1.1,” in June 1999. HTTP/1.1 retains backward-compatibility with both HTTP/1.0 and HTTP/0.9. It is accompanied by RFC 2617, “HTTP Authentication: Basic and Digest Access Authentication,” which deals with security and authentication issues.

> 当不耐烦的评论家们发明出“世界都在等（World Wide Wait，谐音 WWW）”这样的讽刺说法时，互联网工程任务组（IETF）仍在持续努力改进 HTTP。1997 年 1 月，HTTP/1.1 的首个草案版本在 RFC 2068 中发布。该文档后来经过修订，并于 1999 年 6 月作为 RFC 2616（“Hypertext Transfer Protocol—HTTP/1.1”）正式发布。HTTP/1.1 保留了对 HTTP/1.0 和 HTTP/0.9 的向后兼容性。与之配套的还有涉及安全与身份验证问题的 RFC 2617（“HTTP Authentication: Basic and Digest Access Authentication”）。

HTTP/1.1 introduces several significant improvements over version 1.0 of the protocol, most of which specifically address the performance problems I just described. Some of the more important improvements in HTTP/1.1 include the following:

> HTTP/1.1 相对 1.0 版引入了若干重大改进，其中大多数专门针对我刚刚描述的性能问题。HTTP/1.1 中一些较重要的改进包括：

- **Multiple Host Name Support** In HTTP/1.0, there was no way to specify the host name of the server to which the client needed to connect. As a result, the web server at a particular IP address could support only one domain name. This was not only inefficient, but it also was exacerbating the depletion of IP addresses in the 1990s, because each new web server to come online required a new IP address. HTTP/1.1 allows one web server to handle requests for dozens or even hundreds of different virtual hosts.

> - **多主机名支持**：在 HTTP/1.0 中，没有办法指定客户端需要连接的服务器的主机名。因此，某个特定 IP 地址上的 Web 服务器只能支持一个域名。这不仅效率低下，而且在 20 世纪 90 年代加剧了 IP 地址的枯竭，因为每上线一个新的 Web 服务器就需要一个新的 IP 地址。HTTP/1.1 允许一台 Web 服务器处理数十甚至数百个不同虚拟主机的请求。

- **Persistent Connections** HTTP/1.1 allows a client to send multiple requests for related documents to a server in a single TCP session. This greatly improves performance over HTTP/1.0, where each request required a new connection to the server.

> - **持久连接**：HTTP/1.1 允许客户端在单个 TCP 会话中向服务器发送多个对相关文档的请求。与 HTTP/1.0 每次请求都需要建立新连接相比，这大大提升了性能。

- **Partial Resource Selection** In HTTP/1.1, a client can ask for only part of a resource, rather than needing to get the entire document, which reduces the load on the server and saves transfer bandwidth.

> - **部分资源选择**：在 HTTP/1.1 中，客户端可以只请求资源的一部分，而无需获取整个文档，从而减轻了服务器负载并节省了传输带宽。

- **Better Caching and Proxying Support** HTTP/1.1 includes many provisions to make caching and proxying more efficient and effective than they were in HTTP/1.0. These techniques can improve performance by providing clients with faster replies to their requests while reducing the load on servers, as well as enhancing security and implementing other functionality.

> - **更好的缓存与代理支持**：HTTP/1.1 包含了许多条款，使缓存和代理比 HTTP/1.0 更高效、更有效。这些技术可以通过更快地响应客户端请求来提高性能，同时减轻服务器负载，还能增强安全性并实现其他功能。

- **Content Negotiation** HTTP/1.1 has an additional negotiation feature that allows the client and server to exchange information to help select the best resource or version of a resource when multiple variants are available.

> - **内容协商**：HTTP/1.1 增加了一项协商功能，当有多个资源变体可用时，允许客户端和服务器交换信息，以协助选择最佳资源或版本。

- **Better Security** HTTP/1.1 defines authentication methods and is generally more security-aware than HTTP/1.0 was.

> - **更好的安全性**：HTTP/1.1 定义了身份验证方法，总体上比 HTTP/1.0 更具安全意识。

In addition to these notable improvements, many other minor enhancements were made in HTTP/1.1. Several of these take the form of new headers that can be included in client requests to better control under what circumstances resources are retrieved from the server, and headers in server responses to provide additional information to the client.

> 除了这些显著改进之外，HTTP/1.1 还进行了许多其他细微的增强。其中若干改进以新头部的形式出现：客户端请求中可以包含新头部，以更好地控制在何种情况下从服务器检索资源；服务器响应中则包含新头部，以向客户端提供额外信息。

### Future HTTP Versions / 未来的 HTTP 版本

HTTP/1.1 continues to be the current version of HTTP, even though it is now several years old. This may seem somewhat surprising, given how widely used HTTP is. Then again, it may be because so many millions of servers and clients implement HTTP/1.1 that no new version has been created. For a while, there was speculation that version 1.2 of HTTP would be developed, but this has not happened yet.

> 尽管 HTTP/1.1 问世已有数年，它仍然是当前的 HTTP 版本。考虑到 HTTP 的使用范围如此之广，这可能看起来有些令人惊讶。但转念一想，或许正是因为有数以百万计的服务器和客户端实现了 HTTP/1.1，才没有再推出新版本。有一段时间曾有猜测称会开发 HTTP 1.2 版，但这迄今尚未发生。

In the late 1990s, work began on a method of expanding HTTP through extensions to the existing version 1.1. Development of the HTTP Extension Framework proceeded for a number of years, and in 1998, a proposed draft for a new Internet standard was created. However, HTTP/1.1 is so widely deployed and so important that it was very difficult to achieve consensus on any proposal to modify it. As a result, when the HTTP Extension Framework was finally published in February 2000 as RFC 2774, the universal acceptance required for a new standard did not exist. The framework was given experimental status and never became a formal standard.

> 20 世纪 90 年代末，人们开始致力于通过扩展现有 1.1 版本的方式来拓展 HTTP。HTTP 扩展框架（HTTP Extension Framework）的开发持续了数年，并于 1998 年形成了新互联网标准的建议草案。然而，HTTP/1.1 部署得如此广泛、地位如此重要，以至于很难就任何修改提案达成共识。因此，当 HTTP 扩展框架最终于 2000 年 2 月作为 RFC 2774 发布时，并没有获得成为新标准所需的普遍接受。该框架被赋予了“实验性（experimental）”状态，从未成为正式标准。

> **[Key Concept / 核心概念]** The engine of the World Wide Web (the Web) is the application protocol that defines how web servers and clients exchange information: the Hypertext Transfer Protocol (HTTP). The first version of HTTP, HTTP/0.9, was part of the early Web and was a very simple request/response protocol with limited capabilities that could transfer only text files. The first widely used version was HTTP/1.0, which is a more complete protocol that allows the transport of many types of files and resources. The current version is HTTP/1.1, which expands HTTP/1.0’s capabilities with several features that improve the efficiency of transfers and address many of the needs of the rapidly growing modern Web.
>
> 万维网（Web）的引擎是定义 Web 服务器和客户端如何交换信息的应用层协议：超文本传输协议（HTTP）。HTTP 的第一个版本 HTTP/0.9 是早期万维网的一部分，是一个功能有限、只能传输文本文件的非常简单请求/响应协议。第一个被广泛使用的版本是 HTTP/1.0，它是一个更完整的协议，允许传输多种类型的文件和资源。当前版本是 HTTP/1.1，它通过多项特性扩展了 HTTP/1.0 的能力，提高了传输效率，并满足了快速发展的现代万维网的诸多需求。

## HTTP Operational Model and Client/Server Communication / HTTP 运行模型与客户端/服务器通信

While the Web itself has many different facets, HTTP is concerned with only one basic function: the transfer of hypertext documents and other files from web servers to web clients. In terms of actual communication, clients are chiefly concerned with making requests to servers, which respond to those requests.

> 虽然万维网本身具有许多不同的侧面，但 HTTP 只关心一个基本功能：将超文本文档和其他文件从 Web 服务器传输到 Web 客户端。就实际通信而言，客户端主要负责向服务器发出请求，而服务器则对这些请求作出响应。

Thus, even though HTTP includes a lot of functionality to meet the needs of clients and servers, when you boil it down, you get a very simple, client/server, request/response protocol. In this respect, HTTP more closely resembles a rudimentary protocol like the Boot Protocol (BOOTP) or the Address Resolution Protocol (ARP) than it does other application layer protocols like the File Transfer Protocol (FTP) and the Simple Mail Transfer Protocol (SMTP), which involve multiple communication steps and command/reply sequences.

> 因此，尽管 HTTP 包含大量功能以满足客户端和服务器的需求，但归根结底，它是一个非常简单的、基于客户端/服务器的请求/响应协议。在这方面，HTTP 更像是引导协议（BOOTP）或地址解析协议（ARP）之类的基础协议，而不是像文件传输协议（FTP）和简单邮件传输协议（SMTP）那样涉及多个通信步骤和命令/应答序列的其他应用层协议。

### Basic HTTP Client/Server Communication / 基本的 HTTP 客户端/服务器通信

In its simplest form, the operation of HTTP involves only an HTTP client, usually a web browser on a client machine, and an HTTP server, more commonly known as a web server. After a TCP connection is created, the two steps in communication are as follows (see Figure 80-1):

> 在最简单的形式下，HTTP 的操作只涉及一个 HTTP 客户端（通常是客户端机器上的 Web 浏览器）和一个 HTTP 服务器（更常称为 Web 服务器）。在建立 TCP 连接之后，通信的两个步骤如下（见图 80-1）：

- **Client Request** The HTTP client sends a request message formatted according to the rules of the HTTP standard—an HTTP Request. This message specifies the resource that the client wishes to retrieve or includes information to be provided to the server.

> - **客户端请求**：HTTP 客户端发送一条按照 HTTP 标准规则格式化的请求消息——即 HTTP 请求（HTTP Request）。该消息指定了客户端希望检索的资源，或包含要提供给服务器的信息。

- **Server Response** The server reads and interprets the request. It takes action relevant to the request and creates an HTTP Response message, which it sends back to the client. The response message indicates whether the request was successful, and it may also contain the content of the resource that the client requested, if appropriate.

> - **服务器响应**：服务器读取并解析该请求，执行与请求相关的操作，然后创建一条 HTTP 响应（HTTP Response）消息发回客户端。响应消息指示请求是否成功，并在适当的情况下包含客户端所请求资源的内容。

![Figure 80-1: HTTP client/server communication / 图 80-1：HTTP 客户端/服务器通信](images/fig_80_1.png)

*Figure 80-1: HTTP client/server communication In its simplest form, HTTP communication consists of an HTTP Request message sent by a client to a server, which replies with an HTTP Response message.*

> *图 80-1：HTTP 客户端/服务器通信。在最简单的形式下，HTTP 通信由客户端向服务器发送的一条 HTTP 请求消息以及服务器返回的一条 HTTP 响应消息组成。*

In HTTP/1.0, each TCP connection involves only one such exchange, as shown in Figure 80-1. In HTTP/1.1, multiple exchanges are possible, as you’ll see soon. Note also that, in some cases, the server may respond with one or more preliminary responses prior to sending the full response. This may occur if the server sends a preliminary response using the `100 Continue` status code prior to the actual reply. See the description of HTTP status codes in Chapter 81 for more information.

> 在 HTTP/1.0 中，每个 TCP 连接只涉及一次这样的交换，如图 80-1 所示。而在 HTTP/1.1 中，可以进行多次交换，这一点你很快就会看到。另外请注意，在某些情况下，服务器可能会在发送完整响应之前先返回一条或多条初步响应。例如，服务器可能在实际应答之前先发送使用 `100 Continue` 状态码的初步响应。更多信息请参阅第 81 章对 HTTP 状态码的介绍。

> **[Key Concept / 核心概念]** HTTP is a client/server-oriented, request/reply protocol. Basic communication consists of an HTTP Request message sent by an HTTP client to an HTTP server, which returns an HTTP Response message back to the client.
>
> HTTP 是一种面向客户端/服务器的请求/应答协议。基本通信包括由 HTTP 客户端向 HTTP 服务器发送的 HTTP 请求消息，以及服务器返回给客户端的 HTTP 响应消息。

### Intermediaries and the HTTP Request/Response Chain / 中介设备与 HTTP 请求/响应链

The simple request/response pair between a client and server becomes more complex when intermediaries are placed in the virtual communication path between the client and server. These are devices such as proxies, gateways, or tunnels that are used to improve performance, provide security, or perform other necessary functions for particular clients or servers. Proxies are particularly commonly used on the Web, because they can greatly improve response time for groups of related client computers.

> 当客户端与服务器之间的虚拟通信路径上加入中介设备（intermediary）时，简单的客户端-服务器请求/响应对就会变得更复杂。这些设备包括代理（proxy）、网关（gateway）或隧道（tunnel），用于提高性能、提供安全保障或为特定客户端或服务器执行其他必要功能。代理在万维网上使用得尤为普遍，因为它们能大大缩短一组相关客户端计算机的响应时间。

When an intermediary is involved in HTTP communication, it acts as a middleman. Rather than the client speaking directly to the server and vice versa, each talks to the intermediary. This allows the intermediary to perform functions such as caching, translation, aggregation, and encapsulation. For example, consider an exchange through a single intermediary device. The two-step communication process described in the preceding section would become four steps:

> 当中介设备参与 HTTP 通信时，它充当中间人的角色。客户端和服务器不再直接对话，而是各自与中介设备通信。这使得中介设备能够执行缓存、转换、聚合和封装等功能。例如，考虑通过单个中介设备进行的交换。上一节描述的两步通信过程就会变成四个步骤：

1. **Client Request** The HTTP client sends a request message to the intermediary device.
2. **Intermediary Request** The intermediary processes the request, making changes to it if necessary. It then forwards the request to the server.
3. **Server Response** The server reads and interprets the request, takes appropriate action, and then sends a response. Since it received its request from the intermediary, its reply goes back to the intermediary.
4. **Intermediary Response** The intermediary processes the request, again possibly making changes, and then forwards it back to the client.

> 1. **客户端请求**：HTTP 客户端向中介设备发送请求消息。
> 2. **中介请求**：中介设备处理该请求，必要时进行修改，然后将其转发给服务器。
> 3. **服务器响应**：服务器读取并解析请求，采取相应操作，然后发送响应。由于服务器是从中介设备接收请求的，因此其应答也会返回给中介设备。
> 4. **中介响应**：中介设备处理该响应（原文误作 request），同样可能进行修改，然后将其转发回客户端。

As you can see, the intermediary acts as if it were a server from the client’s perspective and as a client from the server’s viewpoint. Many intermediaries are designed to be able to intercept a variety of TCP/IP protocols, by posing as the server to a client and the client to a server. Most protocols are unaware of the existence of intermediaries. HTTP, however, includes special support for certain intermediaries such as proxy servers, providing headers that control how intermediaries handle HTTP requests and replies. (Proxy servers are discussed in Chapter 84.)

> 可以看到，从客户端的角度看，中介设备就像是服务器；而从服务器的角度看，它又像是客户端。许多中介设备在设计上能够通过“对客户端伪装成服务器、对服务器伪装成客户端”的方式拦截多种 TCP/IP 协议。大多数协议并不知道中介设备的存在。然而，HTTP 为某些中介设备（如代理服务器）提供了专门支持，提供了控制中介设备如何处理 HTTP 请求和应答的头部。（代理服务器将在第 84 章中讨论。）

It is possible for two or more intermediaries to be linked together between the client and server. For example, the client might send a request to intermediary 1, which then forwards to intermediary 2, which then talks to the server, as illustrated in Figure 80-2. The process is reversed for the reply. The HTTP standard uses the phrase request/response chain to refer collectively to the entire set of devices involved in an HTTP message exchange.

> 在客户端和服务器之间，还可以串联两个或多个中介设备。例如，客户端可能先向中介设备 1 发送请求，后者转发给中介设备 2，再由中介设备 2 与服务器通信，如图 80-2 所示。应答过程则恰好相反。HTTP 标准使用“请求/响应链（request/response chain）”一词来统称参与一次 HTTP 消息交换的整组设备。

![Figure 80-2: HTTP request/response chain using intermediaries / 图 80-2：使用中介设备的 HTTP 请求/响应链](images/fig_80_2.png)

*Figure 80-2: HTTP request/response chain using intermediaries Instead of being connected directly, an HTTP client and server may be linked using one or more intermediary devices such as proxies. In this example, two intermediaries are present. The HTTP Request message sent by the client will actually be transferred three times: from the client to the first intermediary, then to the second, and finally to the server. The HTTP Response message will be created once but transmitted three distinct times. The full set of devices participating in the message exchange is called the request/response chain.*

> *图 80-2：使用中介设备的 HTTP 请求/响应链。HTTP 客户端和服务器可以不直接相连，而是通过一个或多个中介设备（如代理）连接。在这个示例中，存在两个中介设备。客户端发送的 HTTP 请求消息实际上会被传输三次：从客户端到第一个中介设备，再到第二个中介设备，最后到达服务器。HTTP 响应消息只创建一次，但会被分别传输三次。参与消息交换的整组设备称为请求/响应链。*

> **[Key Concept / 核心概念]** The simple client/server operational model of HTTP becomes more complicated when intermediary devices such as proxies, tunnels, or gateways are inserted in the communication path between the HTTP client and server. HTTP/1.1 is specifically designed with features to support the efficient conveyance of requests and responses through a series of steps from the client through the intermediaries to the server, and back again. The entire set of devices involved in such a communication is called the request/response chain.
>
> 当代理、隧道或网关等中介设备被插入 HTTP 客户端与服务器之间的通信路径中时，HTTP 简单的客户端/服务器运行模型就会变得更为复杂。HTTP/1.1 专门设计了相应特性，以支持请求和响应从客户端经由中介设备传到服务器、再原路返回的高效传输。参与此类通信的整组设备称为请求/响应链。

### The Impact of Caching on HTTP Communication / 缓存对 HTTP 通信的影响

The normal HTTP communication model is changed through the application of caching to client requests. Various devices on the Web employ caching to store recently retrieved resources so they can be quickly supplied in reply to a request. The client itself will cache recently accessed web documents, so that if the user asks for them again, they can be displayed without even making a request to a server. If a request is required, any intermediary device can satisfy a request for a file if the file is in its cache.

> 对客户端请求应用缓存（caching）会改变正常的 HTTP 通信模型。万维网上的各种设备都会使用缓存来存储最近检索到的资源，以便在收到请求时能够快速提供。客户端本身会缓存最近访问过的网页文档，这样如果用户再次请求这些文档，甚至无需向服务器发送请求就能直接显示。如果确实需要发出请求，只要某个中介设备的缓存中包含该文件，它就可以满足该文件请求。

When a cache is used, the device that has the cached resource requested returns it directly, circumventing the normal HTTP communication process. In the example shown in Figure 80-2, if intermediary 1 has the file the client needs, it will supply it to the client directly, and intermediary 2 and the web server that the client was trying to reach originally will not even be aware that a request was ever made. Chapter 84 provides details on HTTP caching.

> 当使用缓存时，拥有所请求缓存资源的设备会直接返回该资源，从而绕过正常的 HTTP 通信流程。在图 80-2 所示的示例中，如果中介设备 1 存有客户端所需的文件，它就会直接提供给客户端，而中介设备 2 和客户端最初试图访问的 Web 服务器甚至根本不知道曾经发生过请求。第 84 章提供了有关 HTTP 缓存的详细信息。

> **[Note / 说明]** Most requests for web resources are made using HTTP URLs based on a Domain Name System (DNS) host name. The first step in satisfying such requests is to resolve the DNS domain name into an IP address, but this process is separate from the HTTP communication itself.
>
> 大多数 Web 资源请求都是使用基于域名系统（DNS）主机名的 HTTP URL 发出的。满足此类请求的第一步是将 DNS 域名解析为 IP 地址，但这一过程独立于 HTTP 通信本身。

## HTTP Transitory and Persistent Connections and Pipelining / HTTP 临时连接、持久连接与流水线化

You just learned that the basic HTTP communication process is a simple two-step procedure: A client sends a request to a server, and the server replies back to the client. Since this was all that HTTP was intended to do, the first version of the protocol was designed so that after a TCP connection was established between the client and server, a single request/response exchange was performed. After the request was satisfied, the TCP connection was terminated. These transitory connections were the only type supported by the original HTTP/0.9, and the same model was maintained in the more widely deployed HTTP/1.0.

> 你刚刚了解到，基本的 HTTP 通信过程是一个简单的两步流程：客户端向服务器发送请求，服务器向客户端回复。由于最初 HTTP 只打算做这件事，因此该协议的第一版被设计为：在客户端和服务器之间建立 TCP 连接后，仅执行一次请求/响应交换。请求得到满足后，TCP 连接即告终止。这些**临时连接（transitory connection）**是最初 HTTP/0.9 唯一支持的连接类型，并且在部署更广泛的 HTTP/1.0 中也沿用了同一模型。

The advantage of this connection model is its conceptual simplicity. The problem with it is that it is inefficient when the client needs to make many requests to the same server. This is often the case with modern hypertext documents, which usually carry inline references to images and other media. A typical client request for the home page of a website begins with a single request for a Hypertext Markup Language (HTML) file, but then leads to subsequent requests for each of the other related files that go with that document.

> 这种连接模型的优点在于概念简单。它的问题在于，当客户端需要向同一服务器发出大量请求时效率低下。现代超文本文档通常就是这种情况，它们往往包含对图像和其他媒体的内联引用。客户端对网站首页的一次典型请求，始于对超文本标记语言（HTML）文件的单个请求，但随后会引发对该文档配套的每一个其他相关文件的后续请求。

With transitory connections, each of these requests made by the client requires a new, distinct TCP connection to be set up between the client and server. Every connection takes server resources and network bandwidth, so needing to establish a new one for each file is woefully inefficient. Suppose that you were having a conversation with someone whom you needed to ask a series of questions. Now imagine that after answering each question, the other person hung up the phone, and you had to call her again! You get the picture.

> 在临时连接模式下，客户端发出的每一个此类请求都需要在客户端和服务器之间建立一个新的、独立的 TCP 连接。每个连接都会消耗服务器资源和网络带宽，因此为每个文件都建立新连接实在是效率低得可怜。试想一下，你正在和一个人通话，需要问她一系列问题；而每回答完一个问题，对方就挂断电话，你不得不重新拨打！你应该明白这是什么情景了。

There are some people who consider the temporary nature of HTTP/0.9 and HTTP/1.0 connections to be a design flaw of these early versions of HTTP, but I don’t think that this is fair. In the early days, this model of operation was really not a big issue; it became problematic only when the use of the Web and hypertext evolved. For the first few years of its existence, hypertext was primarily that: text. Having an HTTP session last just long enough for one request/response was generally sufficient, since the whole resource was in one file. It was only in the 1990s that hypertext became hypermedia, with a heavy emphasis on embedded graphics and other files. When web pages changed from simple text to multimedia marvels sporting dozens or even hundreds of embedded images, the limitations of HTTP/1.0 became obvious.

> 有些人认为 HTTP/0.9 和 HTTP/1.0 连接的临时性是这些早期 HTTP 版本的设计缺陷，但我觉得这种说法并不公平。在早期，这种运行模式其实算不上什么大问题；它只是在万维网和超文本的使用不断演变后才成为问题的。在诞生后的头几年里，超文本主要就是文本。让一个 HTTP 会话仅持续一次请求/响应的时间通常就足够了，因为整个资源都在同一个文件中。直到 20 世纪 90 年代，超文本才演变成超媒体，开始大量强调嵌入图形和其他文件。当网页从简单的文本变成包含数十甚至数百张嵌入图片的多媒体奇观时，HTTP/1.0 的局限性才变得显而易见。

The solution to the problem came in HTTP/1.1, which allows an HTTP client and server to set up a persistent connection.

> 解决这一问题的方案出现在 HTTP/1.1 中，它允许 HTTP 客户端和服务器建立**持久连接（persistent connection）**。

### Persistent Connections / 持久连接

With persistent connections, the basic operation of HTTP is not changed. The main difference is that, by default, the TCP connection is kept open after each request/response set, so that the next request and response can be exchanged immediately. The session is closed only when the client is finished requesting all the documents it needs.

> 采用持久连接时，HTTP 的基本操作并没有改变。主要区别在于，默认情况下，每次请求/响应交换完成后 TCP 连接会保持打开状态，以便立即交换下一个请求和响应。只有当客户端请求完所有需要的文档后，会话才会关闭。

Keeping the TCP connection between an HTTP client and server alive between requests is probably the single most important way that HTTP/1.1 improves performance over HTTP/1.0. Clients are able to get their files more quickly because they don’t need to wait for a TCP connection before each resource is retrieved. Server load is reduced, and memory use in busy servers is conserved. Network congestion is reduced through the elimination of unnecessary TCP handshaking segments.

> 在两次请求之间保持 HTTP 客户端与服务器之间的 TCP 连接处于活动状态，可能是 HTTP/1.1 相对于 HTTP/1.0 提升性能最关键的方式。客户端能够更快地获取文件，因为无需在检索每个资源之前都等待建立 TCP 连接。服务器负载得以降低，繁忙服务器的内存使用也得以节省。通过消除不必要的 TCP 握手报文段，网络拥塞也随之减少。

### Pipelining / 流水线化

Persistent connections offer another important performance-enhancing option to HTTP clients: the ability to pipeline requests. Suppose the client needs to send a request for Files A, B, and C to a server. Since the requests for all of these files will be sent in the same TCP session, there is no need for the client to wait for a response to its request for File A before sending the request for File B. The client can send requests in a rapid-fire fashion, one after the other. This also improves the efficiency of the server, which will be able to fill the requests in the order in which they are received, as soon as it is able, without needing to pause to wait for each new request to be sent.

> 持久连接还为 HTTP 客户端提供了另一项重要的性能优化选项：对请求进行**流水线化（pipelining）**处理的能力。假设客户端需要向服务器发送获取文件 A、B 和 C 的请求。由于所有这些文件的请求都将在同一个 TCP 会话中发送，因此客户端无需等待对文件 A 请求的响应就可以发送对文件 B 的请求。客户端可以像连珠炮一样一个接一个地发出请求。这也提高了服务器的效率，服务器可以一有能力就按接收顺序立即处理这些请求，而不必停下来等待每个新请求发过来。

> **[Key Concept / 核心概念]** HTTP/0.9 and HTTP/1.0 supported only transitory connections between an HTTP client and server, where just a single request and response could be exchanged on a TCP connection. This is very inefficient for the modern Web, where clients frequently need to make dozens of requests to a server. By default, HTTP/1.1 operates using persistent connections. This means that once a TCP connection is established, the client can send many requests to the server and receive replies to each in turn. This allows files to be retrieved more quickly, and conserves server resources and Internet bandwidth. The client can even pipeline its requests, sending the second request immediately, without needing to wait for a reply to the first request. HTTP/1.1 still supports transitory connections for backward-compatibility, when needed.
>
> HTTP/0.9 和 HTTP/1.0 仅支持 HTTP 客户端与服务器之间的临时连接，即一条 TCP 连接上只能交换一次请求和响应。这对于现代万维网来说非常低效，因为客户端经常需要向服务器发出数十个请求。默认情况下，HTTP/1.1 使用持久连接运行。这意味着一旦建立 TCP 连接，客户端就可以向服务器发送多个请求并依次接收每个请求的回复。这样既能更快地检索文件，又能节省服务器资源和互联网带宽。客户端甚至可以对请求进行流水线化处理，无需等待第一个请求的回复就立即发送第二个请求。为了向后兼容，HTTP/1.1 在需要时仍支持临时连接。

The obvious advantages of persistent connections make them the default for modern HTTP communication, but they do have one drawback: They complicate the process of sending data from the server to the client. With transitory connections, the client knows that all of the data it receives back from the server is in reply to the one request it sent. Once it has all the bytes the server sent and the TCP session ends, the client knows the file is complete.

> 持久连接显而易见的优势使其成为现代 HTTP 通信的默认方式，但它们确实有一个缺点：使服务器向客户端发送数据的过程变得复杂了。在临时连接中，客户端知道从服务器接收到的所有数据都是对自己发出的那唯一一个请求的回复。一旦收齐服务器发送的所有字节且 TCP 会话结束，客户端就知道文件传输完毕。

With persistent connections, and especially when pipelining is used, the server will typically be sending one file after the other to the client, which must differentiate them. Remember that TCP sends data as just a series of unstructured bytes; the application must take care of specifying where the dividing points are between files. This means that persistent connections and pipelining lead to data length issues that must be specially addressed in HTTP.

> 而在持久连接中，尤其是在使用流水线化时，服务器通常会把一个又一个文件接连发送给客户端，客户端必须将它们区分开来。请记住，TCP 只是将一系列无结构的字节作为数据发送；应用程序必须负责指明文件之间的分界点在哪里。这意味着持久连接和流水线化会带来数据长度问题，必须在 HTTP 中加以专门处理。

To provide compatibility with older versions of the software, HTTP/1.1 servers still support transitory connections, and they will automatically close the TCP connection after one response if they receive an HTTP/0.9 or HTTP/1.0 request. HTTP/1.1 clients may also specify in their initial request that they do not want to use persistent connections.

> 为了提供与旧版软件的兼容性，HTTP/1.1 服务器仍然支持临时连接；如果它们收到 HTTP/0.9 或 HTTP/1.0 请求，就会在发送一次响应后自动关闭 TCP 连接。HTTP/1.1 客户端也可以在其初始请求中明确指定不想使用持久连接。

## HTTP Persistent Connection Establishment and Management / HTTP 持久连接的建立与管理

As with most TCP/IP client/server protocols, in establishing a persistent connection, the HTTP server plays the passive role by listening for requests on a particular port number. The default port number for HTTP is well-known TCP port number 80, and is used by web browsers for most HTTP requests, unless a different port number is specified in the Uniform Resource Locator (URL). The client initiates an HTTP connection by opening a TCP connection from itself to the server it wishes to contact.

> 与大多数 TCP/IP 客户端/服务器协议一样，在建立持久连接时，HTTP 服务器扮演被动角色，在特定端口号上监听请求。HTTP 的默认端口号是熟知的 TCP 端口 80；除非统一资源定位符（URL）中指定了其他端口号，否则 Web 浏览器在大多数 HTTP 请求中都会使用该端口。客户端通过从自身向要联系的服务器打开一个 TCP 连接来发起 HTTP 连接。

> **[Note / 说明]** A DNS name resolution step may precede the entire HTTP connection, since most URLs contain a host name, while HTTP requires that the client know the server’s IP address. This can lead to confusion, because DNS uses the User Datagram Protocol (UDP), but HTTP uses TCP. This causes some people to think that HTTP uses UDP.
>
> 在整个 HTTP 连接开始之前，可能会先执行一次 DNS 名称解析步骤，因为大多数 URL 包含的是主机名，而 HTTP 要求客户端知道服务器的 IP 地址。这可能会引起混淆，因为 DNS 使用用户数据报协议（UDP），而 HTTP 使用 TCP。这使得一些人误以为 HTTP 使用的是 UDP。

Once the TCP connection is active, the client sends its first request message. The request specifies which version of HTTP the client is using. If this is HTTP/0.9 or HTTP/1.0, the server will automatically work in the transitory connection model, and it will send only one reply and then close the link. If it is HTTP/1.1, the assumption is that a persistent connection is desired. An HTTP/1.1 client can override this by including the special `Connection: Close` header in its initial request, which tells the server it does not want to keep the session active after the request it is sending has been fulfilled.

> 一旦 TCP 连接处于活动状态，客户端就发送其第一条请求消息。该请求指定了客户端所使用的 HTTP 版本。如果是 HTTP/0.9 或 HTTP/1.0，服务器将自动在临时连接模式下工作，只发送一次回复然后关闭链路。如果是 HTTP/1.1，则假定需要建立持久连接。HTTP/1.1 客户端可以在其初始请求中包含特殊的 `Connection: Close` 头部来覆盖这一默认行为，告诉服务器在所发请求得到满足后不要保持会话处于活动状态。

Assuming that a persistent connection is being used, the client may begin pipelining subsequent requests after sending its first request, while waiting for a response from the server to the initial query. As the server starts to respond to requests, the client processes them and takes action, such as displaying the data retrieved to the user. The data received from the server may also prompt the client to request more files on the same connection, as in the case of an HTML document that contains references to images.

> 假设正在使用持久连接，客户端在发送第一条请求后、等待服务器响应初始查询的同时，就可以开始对后续请求进行流水线化发送。随着服务器开始响应请求，客户端会对响应进行处理并采取相应操作，例如向用户显示检索到的数据。从服务器接收的数据也可能促使客户端在同一连接上请求更多文件，例如包含图像引用的 HTML 文档就是如此。

The server will generally buffer a certain number of pipelined requests from the client. In the case where the client sends too many requests too quickly, the server may throttle back the client using the flow-control mechanism built into TCP. In theory, the server could also just decide to terminate the connection with the client, but it is better for it to use TCP’s existing features. Closing the connection will cause the client to initiate a new connection, potentially exacerbating any overloading problem.

> 服务器通常会缓冲来自客户端的一定数量的流水线化请求。如果客户端发送请求过多且过快，服务器可以使用 TCP 内置的流量控制机制来对客户端进行限流。理论上，服务器也可以直接决定终止与客户端的连接，但更好的是利用 TCP 的现有特性。关闭连接会导致客户端发起新连接，这可能会加剧过载问题。

The flow of requests and responses continues for as long as the client has requests. The connection can be gracefully terminated by the client by including the `Connection: Close` header in the last request it needs to send to the server. All requests are filled in order, so the server will satisfy all outstanding requests, and then close the session.

> 只要客户端还有请求，请求和响应的流转就会持续下去。客户端可以在需要发送给服务器的最后一条请求中包含 `Connection: Close` 头部，从而优雅地终止连接。所有请求都会按顺序得到处理，因此服务器会满足所有尚未完成的请求，然后再关闭会话。

Since HTTP/1.1 supports pipelining of requests, there is usually no need for a client to establish more than one simultaneous connection to the same server. Clients occasionally do this anyway to allow them to get information from a server more quickly. This is considered by many to be “antisocial,” because it can lead to a busy server’s resources being monopolized by one client to the exclusion of others that want to access it.

> 由于 HTTP/1.1 支持请求的流水线化，客户端通常没有必要与同一服务器同时建立多个连接。不过，客户端偶尔仍会这么做，以便更快地从服务器获取信息。许多人都认为这种行为“不合群（antisocial）”，因为它可能导致繁忙服务器的资源被单个客户端独占，从而排斥了其他想要访问该服务器的用户。

Under special circumstances, either the client or the server may unexpectedly close an active persistent connection. For example, if the client detects that too much time has elapsed since the server last replied, it may conclude that the server has crashed and terminate the connection. Similarly, the server might receive a shutdown command from its administrator or for other reasons end a session with a client abruptly. Servers normally avoid closing down a link during the middle of sending a response.

> 在特殊情况下，客户端或服务器都可能会意外关闭一个活动的持久连接。例如，如果客户端检测到距离服务器上次回复已经过去了太长时间，它可能会认定服务器已崩溃并终止连接。同样，服务器也可能收到管理员发出的关机命令，或出于其他原因突然结束与客户端的会话。服务器通常会避免在发送响应的过程中途关闭链路。

Both clients and servers must be able to handle abrupt session termination. For servers, there is not much to do; if the client terminates the connection, the server simply cleans up any resources associated with the connection, and then goes on to service the next client.

> 客户端和服务器都必须能够处理会话突然终止的情况。对于服务器而言，要做的事并不多；如果客户端终止了连接，服务器只需清理与该连接相关的所有资源，然后继续为下一个客户端提供服务。

Clients have more to do when a server prematurely terminates a session, and this is especially the case when requests are pipelined. The client must keep track of all requests sent to the server to ensure that each is filled. If the server closes the session unexpectedly, the client will usually attempt to establish a new connection to retransmit the unfilled requests. Since an abrupt session termination is often a sign of a busy server, the HTTP standard specifies that clients use a binary exponential back-off algorithm to wait a variable but increasing amount of time before resubmitting requests for files (similar in concept to the method used to deal with collisions in Ethernet). This helps prevent clients from piling on requests to a device that is already overwhelmed.

> 当服务器过早终止会话时，客户端需要做的工作就更多了，尤其是在使用请求流水线化的情况下。客户端必须跟踪所有已发送给服务器的请求，以确保每个请求都得到满足。如果服务器意外关闭会话，客户端通常会尝试建立新连接以重新传输尚未完成的请求。由于会话突然终止往往是服务器繁忙的迹象，HTTP 标准规定客户端使用二进制指数退避算法（binary exponential back-off algorithm），在重新提交文件请求之前等待一段可变但不断增加的时间（概念上类似于以太网中处理冲突的方法）。这有助于防止客户端将请求一股脑儿地堆向已经不堪重负的设备。

# Chapter 81: HTTP Messages, Methods, and Status Codes / 第 81 章：HTTP 消息、方法与状态码

As you saw in the previous chapter, the Hypertext Transfer Protocol (HTTP) is entirely oriented around the sending of client requests and server responses. These take the form of HTTP messages sent between clients and servers. As with all protocols, HTTP uses a special format that dictates the structure of both client Request messages and server Response messages. Understanding how these messages work is a big part of comprehending HTTP as a whole.

> 如上一章所述，超文本传输协议（HTTP）完全围绕着客户端请求的发送和服务器响应的返回而设计。这些交互以客户端和服务器之间发送的 HTTP 消息的形式呈现。与所有协议一样，HTTP 使用一种特殊的格式来规定客户端请求消息和服务器响应消息的结构。理解这些消息的工作方式，是全面掌握 HTTP 的重要组成部分。

In this chapter, I describe the messages used by HTTP and the specific commands and responses issued by clients and servers. I begin with a look at the generic HTTP message format and the major components of every HTTP message. I then discuss the specific formats used for both Request and Response messages. I explain the different types of HTTP methods (commands) used in client requests and the HTTP status codes used in server replies.

> 在本章中，我将介绍 HTTP 使用的消息，以及客户端和服务器发出的具体命令和响应。我首先介绍 HTTP 通用消息格式以及每条 HTTP 消息的主要组成部分，然后讨论请求消息和响应消息各自使用的具体格式，最后解释客户端请求中使用的不同类型 HTTP 方法（命令）以及服务器回复中使用的 HTTP 状态码。

> **[Note / 说明]** Much of the functionality of HTTP is implemented using header fields that appear at the start of each HTTP Request and Response message. Headers are covered in detail in the next chapter.
>
> HTTP 的大部分功能是通过出现在每条 HTTP 请求消息和响应消息开头的报头字段来实现的。下一章将详细介绍报头。

## HTTP Generic Message Format / HTTP 通用消息格式

As you learned in the previous chapter, all of the communication between devices using HTTP takes place via HTTP messages, of which there are only two types: Request and Response messages. Clients usually send requests and receive responses, while servers receive requests and send responses. Intermediate devices such as gateways or proxies may send and receive both types of messages.

> 正如你在上一章中学到的，使用 HTTP 的设备之间的所有通信都通过 HTTP 消息进行，而 HTTP 消息只有两种类型：请求消息（Request）和响应消息（Response）。客户端通常发送请求并接收响应，而服务器接收请求并发送响应。网关或代理等中间设备可能同时发送和接收这两种类型的消息。

All HTTP messages are created to fit a message structure that the standard calls the generic message format. Like most of the other TCP/IP messaging protocols, HTTP does not use a binary message format; rather, the messages are text-based. HTTP messages are based loosely on the electronic mail (email) RFC 822 and 2822 message standards, as well as the Multipurpose Internet Mail Extensions (MIME) standard (described in Chapter 76). I say “loosely” because HTTP messages are similar in construction to email messages but do not strictly follow all of the email or MIME format requirements. One difference is that not all of the RFC 822 and MIME headers are used; there are other differences as well, which we will soon examine.

> 所有 HTTP 消息都按照标准所称的“通用消息格式”（generic message format）来构建。与大多数其他 TCP/IP 消息协议一样，HTTP 不使用二进制消息格式，而是采用基于文本的消息。HTTP 消息在很大程度上借鉴了电子邮件（email）的 RFC 822 和 RFC 2822 消息标准，以及多用途互联网邮件扩展（MIME）标准（第 76 章已介绍）。我之所以说“在很大程度上（loosely）”，是因为 HTTP 消息在结构上与电子邮件消息相似，但并未严格遵循所有的电子邮件或 MIME 格式要求。差异之一是 HTTP 并未使用所有的 RFC 822 和 MIME 报头；此外还有其他差异，我们很快就会看到。

The HTTP generic message format is as follows:

> HTTP 通用消息格式如下：

```
<start-line>
<message-headers>
<empty-line>
[<message-body>]
[<message-trailers>]
```

You can see that this is pretty much the same as the format used for email messages: headers, an empty line, and then a message body. All text lines are terminated with the standard carriage return-line feed (CRLF) control character sequence. The empty line contains just those two characters and nothing else. The headers are always sent as regular text. The body, however, may be either text or 8-bit binary information, depending on the nature of the data to be sent. (This is another way that HTTP does not adhere strictly to the RFC 822 standard; see the discussion of entities and media types in Chapter 83 for a full discussion.)

> 可以看出，这与电子邮件消息所用的格式几乎完全相同：报头、一个空行，然后是消息正文。所有文本行都以标准的回车换行（CRLF）控制字符序列结尾。空行仅包含这两个字符，不含其他任何内容。报头始终以普通文本形式发送；但消息正文既可以是文本，也可以是 8 位二进制信息，具体取决于所要发送数据的性质。（这也是 HTTP 未严格遵循 RFC 822 标准的另一处体现；关于实体和媒体类型的完整讨论，请参见第 83 章。）

The generic message format has the following components:

> 通用消息格式包含以下组成部分：

**Start Line** The start line is a special text line that conveys the nature of the message. In a request, this line indicates the nature of the request, in the form of a method, as well as specifying a Uniform Resource Identifier (URI) to indicate the resource that is the object of the request. Responses use the start line to indicate status information in reply to a request. You can find more details on the use of the start line in the following sections in this chapter that detail HTTP Request messages and Response messages.

> **起始行（Start Line）** 起始行是一条特殊的文本行，用于传达消息的性质。在请求消息中，该行以方法（method）的形式指明请求的性质，并指定一个统一资源标识符（URI）来表明作为请求对象的资源。响应消息则使用起始行来表示对请求的状态回复信息。有关起始行用法的更多细节，请参见本章后续详细介绍 HTTP 请求消息和响应消息的小节。

**Message Headers** Many dozens of message headers are defined in HTTP. These headers are organized into groups by function, as described in the following sections in this chapter. Almost all of these headers are optional; the one exception is the Host header, which must be present in each request in HTTP/1.1. Headers may be sent in any order, and they all follow the same header format used in email messages: `<header-name>: <header-value>`.

> **消息报头（Message Headers）** HTTP 定义了几十种消息报头。这些报头按功能分组，如本章后续小节所述。几乎所有报头都是可选的，唯一的例外是 Host 报头，它在 HTTP/1.1 的每个请求中都必须出现。报头可以按任意顺序发送，并且都遵循与电子邮件消息相同的报头格式：`<header-name>: <header-value>`。

**Message Body** The message body is optional, because it is needed only for certain types of messages. The body may carry a set of information to be communicated between the client and server, such as a detailed error message in a response. More commonly, it carries a file or other resource, which is formally called an entity in the HTTP standard. Entities are most often found in the body of a Response message, since most client requests ask for a server to send a file or other resource. However, they can also be found in certain Request messages. HTTP supports many kinds of entities, as described in detail in Chapter 83.

> **消息正文（Message Body）** 消息正文是可选的，因为只有某些类型的消息才需要它。正文可以携带在客户端和服务器之间传递的一组信息，例如响应中的详细错误消息。更常见的情况是，它携带一个文件或其他资源，这在 HTTP 标准中正式称为实体（entity）。实体最常出现在响应消息的正文中，因为大多数客户端请求都是要求服务器发送文件或其他资源；不过，实体也可能出现在某些请求消息中。HTTP 支持多种类型的实体，第 83 章对此有详细介绍。

**Message Trailers** As described in the previous chapter, HTTP/1.1 uses persistent connections by default, so messages are sent in a steady stream from client to server and server to client. This requires some means to mark where one message ends and the next begins, which is usually accomplished in one of two ways. The first is using a special header that indicates the length of the message, so the receiving device knows when the entire message has been received. The second is a method called chunking, where a message is broken into pieces for transmission, and the length of each piece is indicated in the message body. When chunking is done, a set of message trailers may follow the body of the message. Trailers are actually the same as headers, except for their position in the file, but they may only be used for entity headers. See Chapter 83 for more details on trailers and chunked data.

> **消息尾标（Message Trailers）** 正如上一章所述，HTTP/1.1 默认使用持久连接，因此消息会以连续流的形式从客户端发往服务器以及从服务器发往客户端。这就需要某种机制来标记一条消息在哪里结束、下一条消息在哪里开始，通常有两种实现方式。第一种是使用一个特殊报头来指明消息的长度，这样接收设备就知道何时收到了完整的消息。第二种是一种称为分块（chunking）的方法，即将消息拆分成若干片段进行传输，并在消息正文中指明每个片段的长度。采用分块传输时，消息正文后面可能会附带一组消息尾标。除在消息中的位置不同外，尾标实际上与报头相同，但尾标只能用于实体报头。有关尾标和分块数据的更多细节，请参见第 83 章。

> **[Key Concept / 核心概念]** All HTTP messages conform to a structure called the generic message format. This format is based on the RFC 822 and MIME electronic mail message standards, although HTTP does not follow those formats precisely. Each HTTP message begins with a start line, then contains a number of message headers, followed by an empty line and optionally a message body. The body of the message may contain a resource such as a file to be communicated between client and server, called an entity.
>
> 所有 HTTP 消息都符合一种称为“通用消息格式”的结构。该格式基于 RFC 822 和 MIME 电子邮件消息标准，但 HTTP 并未严格遵循这些格式。每条 HTTP 消息都以起始行开头，接着包含若干消息报头，其后是一个空行以及可选的消息正文。消息正文可以包含在客户端和服务器之间传输的资源（如文件），称为实体（entity）。

## HTTP Request Message Format / HTTP 请求消息格式

The client initiates an HTTP session by opening a TCP connection to the HTTP server with which it wishes to communicate. It then sends HTTP Request messages to the server, each of which specifies a particular type of action that the user of the HTTP client would like the server to take. Requests can be generated either by specific user action (such as clicking a hyperlink in a web browser) or indirectly as a result of a prior action (such as a reference to an inline image in an HTML document leading to a request for that image).

> 客户端通过向希望通信的 HTTP 服务器打开 TCP 连接来启动 HTTP 会话，随后向服务器发送 HTTP 请求消息。每条请求消息都指明了 HTTP 客户端用户希望服务器执行的特定类型操作。请求可以由用户的具体操作直接生成（例如在 Web 浏览器中点击超链接），也可以由先前操作间接引发（例如 HTML 文档中引用了内联图像，从而触发对该图像的请求）。

HTTP Request messages use a format that is based on the generic message format described in the previous section, but specific to the needs of requests. The structure of this format is as follows (see Figure 81-1):

> HTTP 请求消息采用一种基于上一节通用消息格式、并针对请求需求定制的格式。该格式的结构如下（见图 81-1）：

```
<request-line>
<general-headers>
<request-headers>
<entity-headers>
<empty-line>
[<message-body>]
[<message-trailers>]
```

![Figure 81-1: HTTP Request message format / 图 81-1：HTTP 请求消息格式](images/fig_81_1.png)

*Figure 81-1: HTTP Request message format This diagram shows the structural elements of an HTTP Request message and an example of the sorts of headers a Request message might contain. Like most HTTP requests, this one carries no entity, so there are no entity headers and the message body is empty. See Figure 81-2 for the HTTP Response message format.*

> *图 81-1：HTTP 请求消息格式 该图展示了 HTTP 请求消息的结构元素，以及请求消息可能包含的报头示例。与大多数 HTTP 请求一样，此请求不携带实体，因此没有实体报头，消息正文也为空。HTTP 响应消息格式请参见图 81-2。*

### Request Line / 请求行

The generic start line that begins all HTTP messages is called a request line in Request messages. It has three main purposes:

> 所有 HTTP 消息开头的通用起始行在请求消息中被称为请求行（request line）。它有三个主要作用：

- To indicate the command or action that the client wants performed
- To specify a resource on which the action should be taken
- To indicate to the server what version of HTTP the client is using

> - 指明客户端希望执行的命令或操作
> - 指定要对其执行操作的资源
> - 向服务器表明客户端正在使用的 HTTP 版本

The formal syntax for the request line is as follows:

> 请求行的正式语法如下：

`<METHOD> <request-uri> <HTTP-VERSION>`

Each of the request line components is discussed in the following sections.

> 下面各小节将分别讨论请求行的每个组成部分。

#### Method / 方法

The method is simply the type of action that the client wants the server to take; it is always specified in uppercase letters. There are eight standard methods defined in HTTP/1.1, of which three are widely used: GET, HEAD, and POST. They are called methods, rather than commands, because the HTTP standard uses terminology from object-oriented programming. I explain this and also describe the methods themselves in the “HTTP Methods” section later in this chapter.

> 方法就是客户端希望服务器执行的操作类型，且始终使用大写字母指定。HTTP/1.1 定义了八种标准方法，其中三种被广泛使用：GET、HEAD 和 POST。它们被称为“方法”而非“命令”，是因为 HTTP 标准沿用了面向对象编程的术语。我将在本章后面的“HTTP 方法”一节中对此进行解释并详细介绍这些方法本身。

#### Request URI / 请求 URI

The request URI is the URI of the resource to which the request applies. While URIs can theoretically refer to either Uniform Resource Locators (URLs) or Uniform Resource Names (URNs), currently, a URI is almost always an HTTP URL that follows the standard syntax rules of Web URLs, as described in Chapter 70.

> 请求 URI 是该请求所适用的资源的 URI。虽然从理论上讲 URI 既可以指统一资源定位符（URL），也可以指统一资源名称（URN），但目前 URI 几乎总是遵循第 70 章所述 Web URL 标准语法规则的 HTTP URL。

Interestingly, the exact form of the URL used in the HTTP request line usually differs from that used in HTML documents or entered by users. This is because some of the information in a full URL is used to control HTTP itself. It is needed as part of the communication between the user and the HTTP client, but not in the request from the client to the server. The standard method of specifying a resource in a request is to include the path and filename in the request line (as well as any optional query information), while specifying the host in the special Host header that must be used in HTTP/1.1 Request messages.

> 有趣的是，HTTP 请求行中使用的 URL 的确切形式，通常与 HTML 文档中使用的或用户输入的 URL 有所不同。这是因为完整 URL 中的部分信息用于控制 HTTP 协议本身——它是用户与 HTTP 客户端之间通信所必需的，但不需要出现在客户端发往服务器的请求中。在请求中指定资源的标准做法是：在请求行中包含路径和文件名（以及任何可选的查询信息），同时在 HTTP/1.1 请求消息中必须使用的专用 Host 报头中指定主机名。

For example, suppose the user enters a URL such as `http://www.myfavoritewebsite.com:8080/chatware/chatroom.php`. We obviously don’t need to send the `http:` to the server. The client would take the remaining information and split it so the URI was specified as `/chatware/chatroom.php` and the Host line would contain `www.myfavoritewebsite.com:8080`. Thus, the start of the request would look like this:

> 例如，假设用户输入了一个 URL，如 `http://www.myfavoritewebsite.com:8080/chatware/chatroom.php`。我们显然不需要把 `http:` 发送给服务器。客户端会将剩余信息拆分，使 URI 指定为 `/chatware/chatroom.php`，并在 Host 行中填入 `www.myfavoritewebsite.com:8080`。因此，请求的开头如下所示：

```
GET /chatware/chatroom.php HTTP/1.1
Host: www.myfavoritewebsite.com:8080
```

The exception to this rule is when a request is being made to a proxy server. In that case, the request is made using the full URL in its original form, so that it can be processed by the proxy just as the original client processed it. The request would look like this:

> 这条规则的例外情况是向代理服务器发送请求。此时，请求必须使用原始形式的完整 URL，以便代理服务器能像原始客户端那样对其进行处理。请求如下所示：

```
GET http://www.myfavoritewebsite.com:8080/chatware/chatroom.php HTTP/1.1
```

Finally, there is one special case where a single asterisk can be used instead of a real URL. This is for the OPTIONS method, which does not require the specification of a resource. (Nominally, the asterisk means the method refers to the server itself.)

> 最后，还有一种特殊情况：可以使用单个星号（`*`）来代替真实的 URL。这种情况用于 OPTIONS 方法，因为该方法不需要指定具体资源。（名义上，星号表示该方法针对的是服务器本身。）

#### HTTP Version / HTTP 版本

The HTTP version element tells the server which version the client is using, so the server knows how to interpret the request, and what to send and not to send the client in its response. For example, a server receiving a request from a client using HTTP/0.9 or HTTP/1.0 will assume that a transitory connection is being used rather than a persistent one (as explained in the previous section), and the server will avoid using HTTP/1.1 headers in its reply. The version token is sent in uppercase letters, as HTTP/0.9, HTTP/1.0, or HTTP/1.1—just the way I’ve been doing throughout my discussion of the protocol.

> HTTP 版本元素用于告知服务器客户端正在使用哪个版本，从而让服务器知道如何解释该请求，以及在响应中应该向客户端发送哪些内容、不应该发送哪些内容。例如，收到来自 HTTP/0.9 或 HTTP/1.0 客户端请求的服务器，会假定正在使用的是临时连接而非持久连接（如前所述），并会在回复中避免使用 HTTP/1.1 报头。版本标记以大写字母发送，即 `HTTP/0.9`、`HTTP/1.0` 或 `HTTP/1.1`——正如我在整个协议讨论中一直使用的那样。

### Headers / 报头

After the request line come any of the headers that the client wants to include in the message. In these headers, details are provided to the server about the request. The headers all use the same structure, but are organized into the following categories based on the functions they serve and whether they are specific to one kind of message:

> 请求行之后是客户端希望包含在消息中的所有报头。这些报头向服务器提供了有关请求的详细信息。所有报头都使用相同的结构，但根据其功能以及是否专用于某一类消息，被划分为以下类别：

**General Headers** General headers refer mainly to the message itself, as opposed to its contents, and they are used to control its processing or provide the recipient with extra information. They are not particular to either Request or Response messages, so they can appear in either. Also, they are not specifically relevant to any entity the message may be carrying.

> **通用报头（General Headers）** 通用报头主要涉及消息本身（而非消息内容），用于控制消息的处理或向接收方提供额外信息。它们不专属于请求消息或响应消息，因此可以在两者中任意出现；同时，它们也不专门与消息可能携带的实体相关。

**Request Headers** These headers convey to the server more details about the nature of the client’s request, and they give the client more control over how the request is handled. For example, special request headers can be used by the client to specify a conditional request—one that is filled only if certain criteria are met. Others can tell the server which formats or encodings the client is able to process in a Response message.

> **请求报头（Request Headers）** 这些报头向服务器传达关于客户端请求性质的更多细节，并让客户端能够更好地控制请求的处理方式。例如，客户端可以使用特殊的请求报头来指定条件请求（仅在满足特定条件时才予以满足的请求）；另一些请求报头可以告知服务器客户端在响应消息中能够处理哪些格式或编码。

**Entity Headers** These are headers that describe the entity contained in the body of the request, if any.

> **实体报头（Entity Headers）** 这些报头用于描述请求正文中包含的实体（如果有）。

> **[Key Concept / 核心概念]** HTTP Request messages are the means by which HTTP clients ask servers to take a particular type of action, such as sending a file or processing user input. Each Request message begins with a request line, which contains three critical pieces of information: the method (type of action) the client is requesting, the URI of the resource on which the client wishes the action to be performed, and the version of HTTP that the client is using. After the request line comes a set of message headers related to the request, followed by a blank line, and then optionally, the message body of the request.
>
> HTTP 请求消息是 HTTP 客户端要求服务器执行特定类型操作（如发送文件或处理用户输入）的手段。每条请求消息都以请求行开头，其中包含三项关键信息：客户端请求的方法（操作类型）、客户端希望执行操作的资源的 URI，以及客户端正在使用的 HTTP 版本。请求行之后是一组与请求相关的消息报头，接着是一个空行，最后是可选的请求消息正文。

Request headers are obviously used only in Request messages, but both general headers and entity headers can appear in either a Request or a Response message. Since there are so many headers and most are not particular to one message type, I describe them in detail in the next chapter.

> 请求报头显然仅用于请求消息，但通用报头和实体报头既可以出现在请求消息中，也可以出现在响应消息中。由于报头数量众多，且大多数并非某一种消息类型所独有，我将在下一章中对其进行详细介绍。

## HTTP Response Message Format / HTTP 响应消息格式

Each Request message sent by an HTTP client to a server prompts the server to send back a Response message. Actually, in certain cases, the server may send two responses: a preliminary response, followed by the real one. Usually though, one request yields one response, which indicates the results of the server’s processing of the request, and a response often also carries an entity (file or resource) in the message body.

> HTTP 客户端向服务器发送的每条请求消息都会促使服务器返回一条响应消息。实际上，在某些情况下，服务器可能会发送两条响应：先发送一条初步响应，再发送真正的响应。不过通常情况下，一个请求对应一个响应，该响应表明服务器处理请求的结果，并且往往还会在消息正文中携带一个实体（文件或资源）。

Like Request messages, Response messages use their own specific format that is based on the HTTP generic message format described earlier in this chapter. The format Response message format header is as follows (see Figure 81-2):

> 与请求消息一样，响应消息也采用基于本章前面所述 HTTP 通用消息格式的专用格式。响应消息格式如下（见图 81-2）：

```
<status-line>
<general-headers>
<response-headers>
<entity-headers>
<empty-line>
[<message-body>]
[<message-trailers>]
```

![Figure 81-2: HTTP Response message format / 图 81-2：HTTP 响应消息格式](images/fig_81_2.png)

*Figure 81-2: HTTP Response message format This figure illustrates the construction of an HTTP Response message and includes an example of both message headers and body. The status code 200 indicates that this is a successful response to a request; it contains a brief text HTML entity in the message body. See Figure 81-1 for the HTTP Request message format.*

> *图 81-2：HTTP 响应消息格式 该图说明了 HTTP 响应消息的构造，并包含消息报头和消息正文的示例。状态码 200 表示这是一个成功的请求响应；它在消息正文中包含一个简短的文本 HTML 实体。HTTP 请求消息格式请参见图 81-1。*

### Status Line / 状态行

The status line (note that this is not called the response line) is the start line used for Response messages. It has two functions: to tell the client what version of the protocol the server is using and to communicate a summary of the results of processing the client’s request. The formal syntax for the status line is as follows:

> 状态行（status line，注意它不叫“响应行”）是响应消息使用的起始行。它有两个功能：告知客户端服务器正在使用的协议版本，以及传达服务器处理客户端请求结果的摘要。状态行的正式语法如下：

`<HTTP-VERSION> <status-code> <reason-phrase>`

Each of the status line components is discussed in the following sections.

> 下面各小节将分别讨论状态行的每个组成部分。

#### HTTP Version / HTTP 版本

The HTTP-VERSION label in the status line serves the same purpose as it does in the request line of a Request message (described in the previous section). Here, it tells the client the version number that the server is using for its response. It uses the same format as in the request line, with the version in uppercase as HTTP/0.9, HTTP/1.0, or HTTP/1.1. The server is required to return an HTTP version number that is no greater than the number the client sent in its request.

> 状态行中的 `HTTP-VERSION` 标签与请求消息请求行中的版本标签（见上一节）作用相同。在这里，它告知客户端服务器在响应中所使用的版本号。它使用与请求行相同的格式，版本以大写形式表示，如 `HTTP/0.9`、`HTTP/1.0` 或 `HTTP/1.1`。服务器返回的 HTTP 版本号不得高于客户端在请求中发送的版本号。

#### Status Code and Reason Phrase / 状态码与原因短语

The status code and reason phrase provide information about the results of processing the client’s request in two different forms. The status code is a three-digit number that indicates the formal result that the server is communicating to the client. It is intended for the client HTTP implementation to process so the software can take appropriate action. The reason phrase is an additional, descriptive text string, which can be displayed to the human users of the HTTP client so they can see how the server responded. I describe status codes and reason phrases later in this chapter, and also list all of the standard codes.

> 状态码（status code）和原因短语（reason phrase）以两种不同的形式提供有关客户端请求处理结果的信息。状态码是一个三位数字，表示服务器向客户端传达的正式结果，它供客户端 HTTP 实现进行处理，以便软件采取相应的操作。原因短语是一个附加的描述性文本字符串，可以展示给 HTTP 客户端的人类用户，使他们能够看懂服务器的响应。我将在本章后面介绍状态码和原因短语，并列出所有标准状态码。

### Headers / 报头

The Response message will always include a number of headers that provide extra information about it. Response message headers fall into three categories:

> 响应消息始终会包含若干报头，以提供有关该响应的额外信息。响应消息报头分为三类：

**General Headers** General headers that refer to the message itself and are not specific to Response messages or the entity in the message body. These are the same as the generic headers that can appear in Request messages (though certain headers appear more often in responses, and others are more common in requests).

> **通用报头（General Headers）** 指涉及消息本身、但不专属于响应消息或消息正文中实体的报头。这些报头与可出现在请求消息中的通用报头相同（尽管某些报头在响应中更常见，另一些则在请求中更常见）。

**Response Headers** These headers provide additional data that expands on the summary result information in the status line. The server may also return extra result information in the body of the message, especially when an error occurs.

> **响应报头（Response Headers）** 这些报头提供额外的数据，对状态行中的结果摘要信息进行补充说明。服务器也可能在消息正文中返回额外的结果信息，尤其是在发生错误时。

**Entity Headers** These are headers that describe the entity contained in the body of the response, if any. These are the same entity headers that can appear in a Request message, but they are seen more often in response messages.

> **实体报头（Entity Headers）** 这些报头用于描述响应正文中包含的实体（如果有）。它们与可出现在请求消息中的实体报头相同，但在响应消息中更为常见。

Most Response messages contain an entity in the message body. In the case of a successful request to retrieve a resource, this is the resource itself. Responses indicating unsuccessful requests usually contain detailed error information, often in the form of an HTML-formatted error message.

> 大多数响应消息在消息正文中都包含一个实体。对于成功检索资源的请求，该实体就是所请求的资源本身。表示请求未成功的响应通常包含详细的错误信息，且往往以 HTML 格式的错误消息呈现。

> **[Note / 说明]** Entity headers may appear in a Response message to describe the resource that is the subject of the request, even if the entity itself is not sent in the message. This occurs when the HEAD method is used to request only the headers associated with an entity.
>
> 即使消息中没有实际发送实体本身，实体报头仍可能出现在响应消息中，用以描述该请求所针对的资源。当使用 HEAD 方法仅请求与实体关联的报头时，就会出现这种情况。

Response headers are used only in Response messages, while the others are general with respect to message type. See Chapter 82 for more details about HTTP headers.

> 响应报头仅用于响应消息，而其他两类报头对于消息类型而言是通用的。有关 HTTP 报头的更多细节，请参见第 82 章。

> **[Key Concept / 核心概念]** Each HTTP Request message sent by a client leads to a server returning one or more HTTP Response messages. Each Response message starts with a status line that contains the server’s HTTP version number, and a numeric status code and text reason phrase that indicate the result of processing the client’s request. The message then contains headers related to the response, followed by a blank line, and then the optional message body. Since most HTTP Request messages ask for a server to return a file or other resource, many HTTP Response messages carry an entity in the message body.
>
> 客户端发送的每条 HTTP 请求消息都会使服务器返回一条或多条 HTTP 响应消息。每条响应消息都以状态行开头，其中包含服务器的 HTTP 版本号，以及指示客户端请求处理结果的数字状态码和文本原因短语。随后是与响应相关的报头、一个空行，以及可选的消息正文。由于大多数 HTTP 请求消息要求服务器返回文件或其他资源，因此许多 HTTP 响应消息在消息正文中都携带一个实体。

## HTTP Methods / HTTP 方法

An HTTP Request message sent by a client to a server obviously requests that the server do something. All client/server protocols provide a way for the client to prompt the server to take action, generally by having the client give the server a series of commands. HTTP, in contrast, has methods, rather than commands. Each client Request message begins with the specification of the method that is the subject of the request.

> 客户端发送给服务器的 HTTP 请求消息显然是要求服务器执行某项操作。所有客户端/服务器协议都提供了让客户端促使服务器采取行动的方式，通常是由客户端向服务器发出一系列命令。相比之下，HTTP 使用的是“方法”（methods）而非“命令”。每条客户端请求消息都以指定该请求所涉及的方法开始。

What is the difference between a method and a command? In practical terms, nothing; they are the same. So why does HTTP use the term method instead of command? That’s a good question. The answer can be found in the abstract of the standard defining HTTP/1.0, RFC 1945. It states, in part, that HTTP is “a generic, stateless, object-oriented protocol which can be used for many tasks. . . .” In highly simplified terms, object-oriented programming is a technique in which software modules are described not as sets of procedures, but as objects that possess attributes. These modules send messages to each other to communicate and to cause actions to be performed, where the action taken depends on the nature of the object. In object-oriented programming, the procedures each object can perform are called methods.

> 方法和命令之间有什么区别？从实际角度看，没有区别，它们是同一回事。那么为什么 HTTP 使用“方法”这个术语而不是“命令”呢？这是个好问题。答案可以在定义 HTTP/1.0 的标准 RFC 1945 的摘要中找到。其中部分内容指出，HTTP 是“一种通用的、无状态的、面向对象的协议，可用于多种任务……”。用极其简化的说法来解释，面向对象编程是一种将软件模块描述为拥有属性的对象（而非一组过程）的技术。这些模块通过互相发送消息来通信并触发操作的执行，而具体执行的操作取决于对象的性质。在面向对象编程中，每个对象可以执行的过程被称为方法（methods）。

HTTP is considered to be object-oriented because, in many cases, the action taken by a server depends on the object that is the subject of the request. For example, if you ask a server to retrieve a text document, it will send that document; but if you ask for a directory, the server may instead return a default document for that directory. In contrast, a request that specifies the name of a program will result in the program being executed and its output returned (as opposed to the program’s source code being returned).

> HTTP 被认为是面向对象的，因为在许多情况下，服务器采取的操作取决于作为请求对象的资源。例如，如果你要求服务器检索一个文本文档，它会发送该文档；但如果你请求的是一个目录，服务器可能会返回该目录的默认文档。相比之下，指定程序名称的请求会导致该程序被执行并返回其输出（而不是返回该程序的源代码）。

### Common Methods / 常用方法

Each method allows the client to specify a particular type of action to be taken by the server. Method names are always in uppercase letters. There are three methods that are commonly used in HTTP: GET, HEAD, and POST.

> 每种方法都允许客户端指定服务器要执行的特定类型操作。方法名称始终采用大写字母。HTTP 中有三种常用的方法：GET、HEAD 和 POST。

#### GET / GET

The GET method requests that server retrieve the resource specified by the URL on the HTTP request line and send it in a response back to the client. This is the most basic type of request and the one that accounts for the majority of HTTP traffic. When you enter a conventional URL or click a link to a document or other file, you are usually prompting your web browser to send a GET request.

> GET 方法请求服务器检索 HTTP 请求行上 URL 所指定的资源，并在响应中将其发送回客户端。这是最基本的请求类型，也是占 HTTP 流量绝大多数的类型。当你在浏览器中输入常规 URL 或点击指向文档及其他文件的链接时，通常就是在促使你的 Web 浏览器发送 GET 请求。

The handling of a GET request depends on a number of factors. If the URL is correct and the server can find the resource, it will send back the appropriate response to the client. The exact resource returned depends on the nature of the object requested. If the request cannot be processed properly, an error message may result. Caching (discussed in Chapter 84) also comes into play, as a proxy server or even the client itself might satisfy the request before it gets to the server.

> GET 请求的处理取决于多种因素。如果 URL 正确且服务器能够找到该资源，它就会向客户端返回相应的响应。具体返回什么资源取决于所请求对象的性质。如果无法正确处理该请求，可能会返回错误消息。缓存（见第 84 章）也会发挥作用，因为代理服务器甚至客户端本身可能在请求到达源服务器之前就已经满足了该请求。

It’s important to remember that the meaning of a GET request may change if certain headers, such as If-Modified-Since or If-Match, are used. These tell the server to send the resource only if certain conditions are met. A request of this sort is sometimes called a conditional GET. Similarly, the client may use the Range header to request that the server send it only part of a resource; this is usually used for large files. When this header is included, the request may be called a partial GET.

> 需要记住的是，如果使用了某些报头（如 `If-Modified-Since` 或 `If-Match`），GET 请求的含义可能会发生变化。这些报头告诉服务器仅在满足特定条件时才发送资源。此类请求有时被称为条件 GET（conditional GET）。同样，客户端可以使用 `Range` 报头请求服务器仅发送资源的一部分，这通常用于大文件。当包含此报头时，该请求可能被称为部分 GET（partial GET）。

#### HEAD / HEAD

The HEAD method is identical to the GET method, but it tells the server not to send the actual body of the message. Thus, the response will contain all of the headers that would have accompanied a reply to the equivalent GET message, including entity headers describing the entity that the server would have sent had the method been GET. The client often uses this method to check the existence, status, or size of a file before deciding whether it wants the server to send the whole file.

> HEAD 方法与 GET 方法完全相同，但它要求服务器不要发送实际的消息正文。因此，响应将包含与等效 GET 消息回复相伴的所有报头，包括描述如果使用 GET 方法服务器本应发送的实体的实体报头。客户端通常使用此方法在决定是否要求服务器发送整个文件之前，先检查文件的存在性、状态或大小。

HEAD requests are processed in the same way as GET requests, except that only the headers are returned, not the actual resource.

> HEAD 请求的处理方式与 GET 请求相同，只不过仅返回报头，而不返回实际资源。

#### POST / POST

The POST method allows the client to send an entity containing arbitrary data to the server for processing. It is commonly used to enable a client to submit information such as an interactive HTML form to a program on the server, which then takes action based on that input and sends a response. This capability is now used for all sorts of online programs. The URL in the request specifies the name of the program on the server that is to accept the data. Contrast this with the PUT method described in the next section.

> POST 方法允许客户端向服务器发送包含任意数据的实体以进行处理。它常用于让客户端将交互式 HTML 表单等信息提交给服务器上的程序，后者根据该输入采取行动并返回响应。此功能现已广泛用于各种在线程序。请求中的 URL 指定了服务器上将接收该数据的程序名称。请将其与下一节介绍的 PUT 方法进行对比。

### Other Methods / 其他方法

The other methods defined by the HTTP standard are not used as often, but I will describe them briefly, as you may still encounter them. Other HTTP methods include the following:

> HTTP 标准定义的其他方法虽然不常使用，但你仍可能会遇到它们，因此我将简要介绍。其他 HTTP 方法包括：

**OPTIONS** This method allows the client to request that the server send it information about available communication options. A URI of a resource may be specified to request information relevant to accessing that resource, or an asterisk (*) may be used to indicate that the query is about the server itself. The response includes headers that give the client more details about how the server may be accessed.

> **OPTIONS** 此方法允许客户端请求服务器发送有关可用通信选项的信息。可以指定某个资源的 URI 来请求与访问该资源相关的信息，也可以使用星号（`*`）来表示查询对象是服务器本身。响应中包含的报头会向客户端提供有关如何访问服务器的更多详细信息。

**PUT** This method requests that the server store the entity enclosed in the body of the request at the URL specified in the request line. In a PUT, the URI identifies the entity in the request; thus a PUT allows a file to be copied to a server, in the exact complement to how a GET requests that a file be copied to the client. In contrast, with a POST, the URI identifies a program intended to process the entity in the request, so it’s used for interactive programs. Now, would you like people to be able to store files on your server in the same way that they request them? Neither would I. This is one primary reason why PUT is not often used. It has valid uses, such as uploading content to a website, and it must be used with authentication in this case. However, storing files on a site is more often accomplished using other means, like the File Transfer Protocol (FTP).

> **PUT** 此方法请求服务器将请求正文中包含的实体存储到请求行指定的 URL 处。在 PUT 中，URI 标识的是请求中的实体；因此，PUT 允许将文件复制到服务器上，这恰好与 GET 请求将文件复制到客户端相对应。相比之下，在 POST 中，URI 标识的是用于处理请求中实体的程序，因此它用于交互式程序。试想一下，你会希望别人能像请求文件那样随意把文件存到你的服务器上吗？我也不想。这就是 PUT 不常使用的主要原因之一。它当然有正当用途（例如向网站上传内容），但在这种情况下必须配合身份验证使用。不过，向网站存储文件通常更常通过其他方式实现，比如文件传输协议（FTP）。

**DELETE** This method requests that the specified resource be deleted. This has the same issues as PUT and is not often used for similar reasons.

> **DELETE** 此方法请求删除指定的资源。它与 PUT 面临相同的问题，因此出于类似的原因也很少使用。

**TRACE** This method allows a client to receive back a copy of the request that it sent to the server, for diagnostic purposes.

> **TRACE** 此方法允许客户端接收其发送给服务器的请求的副本，用于诊断目的。

In addition to these, the standard reserves the method name CONNECT for future use. An earlier version of HTTP/1.1, RFC 2068, defined the methods PATCH, LINK, and UNLINK. These were removed in the final version, but you may still see references to them.

> 除此之外，标准还保留了方法名 CONNECT 以备将来使用。HTTP/1.1 的早期版本 RFC 2068 曾定义了 PATCH、LINK 和 UNLINK 方法。这些方法在最终版本中被移除了，但你可能仍会看到对它们的引用。

> **[Key Concept / 核心概念]** Each HTTP client request specifies a particular type of action that the server should perform; in HTTP, these are called methods, rather than commands. The three most common HTTP methods are GET, which prompts a server to return a resource; HEAD, which returns just the headers associated with a resource; and POST, which allows a client to submit data to a server for processing.
>
> 每条 HTTP 客户端请求都会指明服务器应执行的特定类型操作；在 HTTP 中，这些操作被称为“方法”，而不是“命令”。三种最常用的 HTTP 方法是：GET（促使服务器返回资源）、HEAD（仅返回与资源相关的报头）和 POST（允许客户端向服务器提交数据进行处理）。

### Safe and Idempotent Methods / 安全与幂等方法

As you’ve seen, methods vary greatly in the type of behavior they cause the server to take. The HTTP standard defines two characteristics that can be used to differentiate methods based on the impact they have on a server:

> 正如你所看到的，不同方法触发的服务器行为差异很大。HTTP 标准定义了两个特性，用于根据方法对服务器产生的影响对其进行区分：

**Safe Methods** These are methods that an administrator of a server can feel reasonably comfortable permitting a client to send because they are very unlikely to have any negative side effects. The methods usually put into this category are GET, HEAD, OPTIONS, and TRACE. The methods that cause data to be accepted by the server for processing, or lead to changes on the server, are deemed unsafe: POST, PUT, and DELETE. (The fact that they are considered unsafe doesn’t mean a server never allows them—just that they require more care and detail in handling than the others.)

> **安全方法（Safe Methods）** 指服务器管理员可以比较放心地允许客户端发送的方法，因为它们极不可能产生任何负面副作用。通常归入此类别的方法有 GET、HEAD、OPTIONS 和 TRACE。那些会导致服务器接收数据进行处理或在服务器上引发变更的方法被视为不安全方法：POST、PUT 和 DELETE。（被视为不安全并不意味着服务器绝不允许它们——只是表明在处理它们时需要比其他方法更加谨慎和细致。）

**Idempotent Methods** A method is said to be idempotent if repeating the same method request numerous times causes the exact same results, as if the method were issued only once. For example, if you load a web page in your browser, and then type the same URL in again, you get the same result, at least most of the time. In general, all of the methods in HTTP have this property inherently except one: POST.

> **幂等方法（Idempotent Methods）** 如果多次重复发送相同的方法请求所产生的结果与仅发出一次完全相同，则称该方法是幂等的。例如，如果你在浏览器中加载一个网页，然后再次输入相同的 URL，至少在大多数情况下你会得到相同的结果。总体而言，HTTP 中的所有方法天生都具有这一属性，唯独一个例外：POST。

The POST method is not idempotent because each instance of a POST request causes the receiving server to process the data in the Request message’s body. Submitting a POST request two or more times can often lead to undesirable results. The classic example is clicking the Submit button on a form more than once, which can lead to annoyances such as a duplicate message on an Internet forum or a double order at an online store.

> POST 方法不是幂等的，因为每一次 POST 请求实例都会促使接收服务器处理请求消息正文中的数据。提交两次或多次 POST 请求往往会导致不希望出现的结果。经典的例子是在表单上多次点击“提交”按钮，这可能会引发诸如在网络论坛上重复发帖或在网店重复下单之类的麻烦。

There are also situations where a method that is normally idempotent may not be. A GET request for a simple document is idempotent, but a GET for a script can change files on the server and therefore is not idempotent. Similarly, a sequence of idempotent methods may not be idempotent. For example, consider a situation where a PUT request is followed by a GET for the same resource. This sequence is not idempotent because the second request depends on the results of the first.

> 也有一些情况，通常具有幂等性的方法可能不再幂等。请求普通文档的 GET 是幂等的，但请求某个脚本的 GET 可能会更改服务器上的文件，因此不是幂等的。同样，一组幂等方法的序列也可能不是幂等的。例如，考虑先发送 PUT 请求、再对同一资源发送 GET 请求的情况：这个序列就不是幂等的，因为第二个请求的结果依赖于第一个请求。

The significance of nonidempotence is that clients must handle such requests or sequences specially. The client must keep track of them, making sure that they are filled in order and only once. The HTTP standard also specifies that nonidempotent methods should not be pipelined, to avoid problems if an HTTP session is unexpectedly terminated. For example, if two POST requests were pipelined and the server got hung up handling them, the client would need to reissue them but might not know how many of the original requests had been successfully processed.

> 非幂等性的重要意义在于，客户端必须对这类请求或请求序列进行特殊处理。客户端必须跟踪它们，确保它们按顺序执行且仅执行一次。HTTP 标准还规定，非幂等方法不应进行流水线传输（pipelining），以免 HTTP 会话意外中断时引发问题。例如，如果两个 POST 请求被流水线发送，而服务器在处理时卡住了，客户端就需要重新发送它们，但此时客户端可能不知道原本的两个请求中有多少已经成功处理。

## HTTP Status Codes and Reason Phrases / HTTP 状态码与原因短语

Every request sent by an HTTP client causes one or more responses to be returned by the server that receives it. As you saw earlier in the discussion of the Response message format, the first line of the response is a status line that contains a summary of the results of processing the request. The purpose of this line is to communicate quickly whether or not the request was successful and why.

> HTTP 客户端发送的每条请求都会使接收它的服务器返回一条或多条响应。正如前面在讨论响应消息格式时所看到的，响应的第一行是状态行，其中包含请求处理结果的摘要。该行的目的是快速传达请求是否成功以及原因。

HTTP status lines contain both a numeric status code and a text reason phrase. The reason for having both a number and a text string is that computers can more easily understand the results of a request by looking at a number and then can quickly respond accordingly. Humans, on the other hand, find text descriptions easier to comprehend. The idea of using both forms was taken directly from earlier application layer protocols such as FTP, the Simple Mail Transfer Protocol (SMTP), and the Network News Transfer Protocol (NNTP). The explanation of FTP reply codes in Chapter 72 discusses more completely the reasons why numeric reply codes are used in addition to descriptive text.

> HTTP 状态行同时包含数字状态码和文本原因短语。同时使用数字和文本字符串的原因在于，计算机通过查看数字可以更容易地理解请求结果并迅速作出相应反应；而人类则更容易理解文本描述。同时采用这两种形式的想法直接借鉴自更早的应用层协议，如 FTP、简单邮件传输协议（SMTP）和网络新闻传输协议（NNTP）。第 72 章对 FTP 回复码的解释更完整地讨论了除描述性文本之外为何还要使用数字回复码的原因。

### Status Code Format / 状态码格式

HTTP status codes are three digits in length and follow a particular format, where the first digit has particular significance. Unlike the reply codes used by FTP and other protocols, the second digit does not stand for a functional grouping; the second and third digits together just make 100 different options for each of the categories indicated by the first digit. Thus, the general form of an HTTP status code is xyy, where the first digit, x, is specified as shown in Table 81-1.

> HTTP 状态码长度为三位数字，并遵循特定格式，其中第一位数字具有特殊含义。与 FTP 及其他协议使用的回复码不同，第二位数字并不代表功能分组；第二位和第三位数字组合在一起，只是为第一位数字所指明的每个类别提供 100 种不同的选项。因此，HTTP 状态码的一般形式是 `xyy`，其中第一位数字 `x` 的定义如表 81-1 所示。

![Table 81-1: HTTP Status Code Format: First-Digit Interpretation / 表 81-1：HTTP 状态码格式：第一位数字含义](images/table_81_1.png)

In each of these five groups, the code where yy is 00 is defined as a generic status code for that group, while other two-digit combinations are more specific responses. For example, 404 is the well-known specific error message that means the requested resource was not found by the server, and 400 is the less specific Bad Request error. This system was set up to allow the definition of new status codes that certain clients might not comprehend. If a client receives a strange code, it just treats it as the equivalent of the generic response in the appropriate category. So, if a server response starts with the code 491, and the client has no idea what this is, it treats it as a 400 Bad Request reply.

> 在这五个分组中，`yy` 为 `00` 的代码被定义为该组的通用状态码，而其他两位数字组合则表示更具体的响应。例如，404 是众所周知的具体错误消息，表示服务器未找到请求的资源；400 则是较为笼统的 Bad Request（错误请求）错误。设计这一体系是为了允许定义新状态码，即使某些客户端可能无法理解它们。如果客户端收到一个不认识的代码，只需将其视为所属类别的通用响应即可。因此，如果服务器响应以代码 491 开头，而客户端完全不知道它代表什么，客户端就会将其当作 400 Bad Request 回复来处理。

### Reason Phrases / 原因短语

The reason phrase is a text string that provides a more meaningful description of the error for people who are bad at remembering what cryptic codes stand for (which would be most of us!). The HTTP standard includes sample reason phrases for each status code, but server administrators can customize these phrases if desired. When a server returns a more detailed HTML error message in the body of its Response message, the reason phrase is often used for the title tag in that message body.

> 原因短语是一个文本字符串，为不擅长记忆晦涩代码含义的人（其实我们大多数人都这样！）提供了更有意义的错误描述。HTTP 标准为每个状态码都提供了示例原因短语，但服务器管理员也可以根据需要自定义这些短语。当服务器在响应消息正文中返回更详细的 HTML 错误消息时，原因短语通常用作该消息正文中的 `<title>` 标签。

> **[Key Concept / 核心概念]** Each HTTP Response message includes both a numeric status code and a text reason phrase, both of which indicate the disposition of the corresponding client request. The numeric code allows software programs to easily interpret the results of a request, while the text phrase provides more useful information to human users. HTTP status codes are three digits in length, with the first digit indicating the general class of the reply.
>
> 每条 HTTP 响应消息都同时包含数字状态码和文本原因短语，两者都用于表明对应客户端请求的处理结果。数字代码便于软件程序轻松解释请求结果，而文本短语则为人类用户提供更有用的信息。HTTP 状态码长度为三位数字，第一位数字表示回复的总体类别。

Table 81-2 lists in numerical order the status codes defined by the HTTP/1.1 standard, along with the standard reason phrase and a brief description of each.

> 表 81-2 按数字顺序列出了 HTTP/1.1 标准定义的状态码、标准原因短语及各自的简要说明。

![Table 81-2: HTTP Status Codes and Reason Phrases / 表 81-2：HTTP 状态码与原因短语](images/table_81_2.png)

![Table 81-2: HTTP Status Codes and Reason Phrases (continued) / 表 81-2：HTTP 状态码与原因短语（续）](images/table_81_2_cont.png)

![Table 81-2: HTTP Status Codes and Reason Phrases (continued) / 表 81-2：HTTP 状态码与原因短语（续）](images/table_81_2_cont2.png)

### The 100 (Continue) Preliminary Reply / 100 (Continue) 初步回复

Now, let’s go back to the top of the list in Table 81-2 and look at the special status code 100. Normally, a client sends a complete request to the server and waits for a response to it (while optionally pipelining additional requests, as described in the previous chapter). In certain circumstances, however, the client might wish to check in advance if the server is willing to accept the request before it bothers sending the whole message. This is not a common occurrence, because most requests are quite small, so checking first isn’t worth the bother. However, in cases where a user wants to submit a very large amount of data to an online program or use PUT to store a large file, for example, checking with the server first can be a useful optimization.

> 现在，让我们回到表 81-2 列表的开头，看看特殊的状态码 100。通常情况下，客户端会向服务器发送完整的请求并等待响应（同时可选择流水线发送其他请求，如上一章所述）。然而在某些情况下，客户端可能希望在费力发送整条消息之前，先提前确认服务器是否愿意接受该请求。这种情况并不常见，因为大多数请求都很小，先检查一遍并不划算。但是，在用户希望向在线程序提交非常大量的数据，或例如使用 PUT 存储一个大文件时，先向服务器确认一下可能是一种很有用的优化手段。

In this situation, the client sends a request containing the special header `Expect: 100-Continue`. Assuming that the server supports the feature, it will process the request’s headers and immediately send back the `100 Continue` preliminary reply. This tells the client to continue sending the rest of the request. The server then processes it and responds normally. If the server doesn’t send the 100 response after a certain amount of time, the client will typically just send the rest of the request anyway. Note that in some cases, servers send these preliminary replies even when they are not supposed to, so clients must be prepared to deal with them (they are simply discarded, since they contain no information).

> 在这种情况下，客户端会发送包含特殊报头 `Expect: 100-Continue` 的请求。假设服务器支持该特性，它会处理请求的报头，并立即发回 `100 Continue` 初步回复，告诉客户端继续发送请求的其余部分。随后服务器会处理请求并正常响应。如果服务器在一定时间后没有发送 100 响应，客户端通常会直接发送请求的其余部分。请注意，在某些情况下，服务器甚至会在不应该发送时发送这些初步回复，因此客户端必须做好处理它们的准备（由于它们不包含实质信息，直接丢弃即可）。

# Chapter 82: HTTP Message Headers / 第 82 章：HTTP 消息首部

As you have seen in the preceding two chapters, Hypertext Transfer Protocol (HTTP) communication takes place through the relatively simple exchange of request and response messages. There are only a small number of methods (commands) supported by the protocol, which might give you the impression that the protocol is quite limited. Looks can be deceiving, however. Much of the functionality in HTTP is actually implemented in the form of message headers, which convey important details between clients and servers.

> 正如你在前两章中所看到的，超文本传输协议（HTTP）的通信是通过相对简单的请求和响应消息交换来完成的。该协议仅支持少数几种方法（命令），这可能会给你一种协议功能相当有限的印象。然而，表象可能是具有欺骗性的。HTTP 的大量功能实际上是以消息首部的形式实现的，这些首部在客户端和服务器之间传递重要细节。

Some headers can appear in only HTTP requests, some in only HTTP responses, and some in either type of message. Understanding these headers is important to learning how HTTP works. There are literally dozens of them, and many apply to both Request and Response messages.

> 某些首部只能出现在 HTTP 请求中，某些只能出现在 HTTP 响应中，还有些可以出现在任意一种类型的消息中。理解这些首部对于学习 HTTP 的工作原理非常重要。这样的首部确实有数十个之多，其中许多同时适用于请求和响应消息。

In this chapter, I provide a description of each of the many headers used in HTTP Request and Response messages. The chapter is organized by the four basic types of HTTP headers: general headers, request headers, response headers, and entity headers.

> 在本章中，我将对 HTTP 请求和响应消息中使用的每一个首部进行说明。本章按照 HTTP 首部的四种基本类型进行组织：通用首部、请求首部、响应首部和实体首部。

> **[Background Information / 背景信息]** I assume here that you have already read the preceding chapter describing HTTP message formats.
>
> 在此我假设你已经阅读了前一章关于 HTTP 消息格式的说明。

> **[Note / 说明]** For the purpose of determining how web caches treat HTTP messages, HTTP headers are categorized as either end-to-end or hop-by-hop headers. The former are meaningful only to the ultimate recipient of a message, while the latter are relevant to each device in the chain of devices (such as proxies) connecting a client and server. To avoid unnecessary complication, I have not categorized the headers using these categories; see the full discussion of caching in Chapter 84 for more information. In the descriptions of the individual headers, I indicate which headers are hop-by-hop; all others are end-to-end.
>
> 为了确定 Web 缓存如何处理 HTTP 消息，HTTP 首部被划分为端到端首部（end-to-end header）和逐跳首部（hop-by-hop header）。前者仅对消息的最终接收者有意义，而后者与连接客户端和服务器的设备链（如代理）中的每一台设备都相关。为了避免不必要的复杂性，我没有使用这些类别对首部进行分类；更多信息请参见第 84 章中关于缓存的完整讨论。在各个首部的说明中，我会指出哪些首部是逐跳首部；其余所有首部都是端到端首部。

## HTTP General Headers / HTTP 通用首部

HTTP general headers are so named because, unlike headers in the other three categories, they are not specific to any particular kind of message or message component (request, response, or message entity). General headers are used primarily to communicate information about the message itself, as opposed to what content it carries. They provide general information and control how a message is processed and handled.

> HTTP 通用首部之所以如此命名，是因为与其他三类首部不同，它们并不特定于某种特定的消息或消息组成部分（请求、响应或消息实体）。通用首部主要用于传达关于消息本身的信息，而不是它所承载的内容。它们提供通用信息，并控制消息如何被处理和处置。

Despite not being specific to either requests or replies, some general headers are used either mostly or entirely in one or the other type of message. There are also some general headers that can appear in either a Request or a Reply message, but have a somewhat different meaning in each.

> 尽管并非专用于请求或应答，但某些通用首部主要或完全用于其中一种消息类型。还有一些通用首部可以出现在请求或应答消息中，但在两者中的含义略有不同。

Here, I describe the Cache-Control and Warning headers and then the other more straightforward headers.

> 在这里，我将先介绍 Cache-Control 和 Warning 首部，然后介绍其他更为直观的首部。

### Cache-Control Headers / Cache-Control 首部

A Cache-Control header specifies directives that manage how caching is performed either for an HTTP request or response. These directives affect the handling of a request or response by all devices in the request/response chain from the HTTP client, through any present intermediaries, to the HTTP server (or the other way, from the server, through intermediaries, to the client). They override any default caching behavior performed by a device. See the discussion of caching in Chapter 84 for a full exposition of the subject.

> Cache-Control 首部指定用于管理 HTTP 请求或响应如何执行缓存的指令。这些指令会影响请求/响应链中的所有设备对请求或响应的处理——从 HTTP 客户端经过任何存在的中间设备到 HTTP 服务器（或者反过来，从服务器经过中间设备到客户端）。它们会覆盖设备执行的任何默认缓存行为。关于这一主题的完整阐述，请参见第 84 章中关于缓存的讨论。

There are a dozen individual directives that can appear in this header, the full details of which can be found in RFC 2616. Even though this is a general header, some directives can appear only in a request or a response. Some also include an additional parameter, such as a number of seconds, that control their interpretation. Table 82-1 provides a brief summary of the different Cache-Control options and how they are used.

> 该首部中可能出现十几种不同的独立指令，其完整细节可在 RFC 2616 中找到。尽管这是一个通用首部，但某些指令只能出现在请求或响应中。某些指令还包含一个附加参数（例如秒数）来控制其解释方式。表 82-1 简要总结了不同的 Cache-Control 选项及其用法。

Note that only one directive may appear in a Cache-Control header, but more than one such header can appear in a message.

> 请注意，一个 Cache-Control 首部中只能出现一条指令，但一条消息中可以出现多个这样的首部。

![Table 82-1: HTTP Cache-Control Directives / 表 82-1：HTTP Cache-Control 指令](images/table_82_1.png)

### Warning / Warning 首部

A Warning header is used when it’s needed to provide additional information about the status of a message. Many of the defined warning header types are related to caching. More than one Warning header may appear in a message, and each typically includes a three-digit numeric code as well as a plain text message, following the same basic format used in HTTP response status codes (described in Chapter 81). Table 82-2 briefly lists the warnings defined in RFC 2616.

> 当需要提供有关消息状态的附加信息时，就会使用 Warning 首部。许多已定义的警告首部类型都与缓存相关。一条消息中可以出现多个 Warning 首部，每个首部通常包含一个三位数字代码和一条纯文本消息，遵循与 HTTP 响应状态码（见第 81 章）相同的基本格式。表 82-2 简要列出了 RFC 2616 中定义的警告。

![Table 82-2: HTTP Warning Header Codes / 表 82-2：HTTP Warning 首部代码](images/table_82_2.png)

### Other HTTP General Headers / 其他 HTTP 通用首部

The following are the other types of HTTP general headers:

> 以下是其他类型的 HTTP 通用首部：

**Connection** Contains instructions that pertain only to this particular connection, and must not be retained by proxies and used for further connections. The most common use of this header is with the close parameter, as follows: Connection: close. This overrides the default persistent connection behavior of HTTP/1.1 (described in Chapter 80), forcing the connection to terminate after the server’s response. Connection is a hop-by-hop header.

> **Connection** 包含仅适用于此特定连接的指令，代理不得保留这些指令并将其用于后续连接。该首部最常见的用法是配合 close 参数，如下所示：`Connection: close`。这会覆盖 HTTP/1.1 的默认持久连接行为（见第 80 章），强制连接在服务器响应后终止。Connection 是一个逐跳首部。

**Date** Indicates the date and time when the message originated. This is the same as the Date header in the RFC 822 email format (described in Chapter 76). A typical example is Date: Wed, 17 May 2006 16:43:50 GMT.

> **Date** 指示消息生成的日期和时间。这与 RFC 822 电子邮件格式中的 Date 首部（见第 76 章）相同。一个典型示例是：`Date: Wed, 17 May 2006 16:43:50 GMT`。

**Pragma** Used to enable implementation-specific directives to be applied to all devices in the request/response chain. One common use of this header is to suppress caching by including Pragma: no-cache in a message. This has the same meaning as a Cache-Control: no-cache header, and is included in HTTP/1.1 for backward-compatibility with HTTP/1.0 (which supports Pragma but not Cache-Control).

> **Pragma** 用于使特定于实现的指令能够应用于请求/响应链中的所有设备。该首部的一个常见用途是在消息中包含 `Pragma: no-cache` 以禁止缓存。这与 `Cache-Control: no-cache` 首部的含义相同，包含在 HTTP/1.1 中是为了向后兼容 HTTP/1.0（HTTP/1.0 支持 Pragma，但不支持 Cache-Control）。

**Trailer** When chunked transfers are used (as described in Chapter 83), certain headers may be placed as trailers, after the data being sent. In this case, the Trailer header is included before the data, and it lists the names of the headers that are actually trailers in that message. This warns the recipient to look for them after the data. Trailer is a hop-by-hop header.

> **Trailer** 当使用分块传输时（见第 83 章），某些首部可以作为拖尾（trailer）放在所发送数据的后面。在这种情况下，Trailer 首部会包含在数据之前，并列出该消息中实际作为拖尾出现的首部名称。这会提醒接收方在数据之后查找这些首部。Trailer 是一个逐跳首部。

**Transfer-Encoding** Indicates what encoding has been used for the body of the message, to ensure that it is able to be transferred properly between devices. This header is most often used with the chunked transfer method. Note that this header describes encoding applied to an entire message, and is thus not the same as the Content-Encoding entity header, which specifically describes the entity carried in a message. See Chapter 83 for a full discussion. This header applies only to a single transfer, so it is a hop-by-hop header.

> **Transfer-Encoding** 指示消息主体使用了何种编码，以确保它能够在设备之间正确传输。该首部最常与分块传输方法一起使用。请注意，该首部描述的是应用于整个消息的编码，因此与专门描述消息中所承载实体的 Content-Encoding 实体首部不同。完整讨论请参见第 83 章。该首部仅适用于单次传输，因此它是一个逐跳首部。

**Upgrade** Allows a client device to specify which additional protocols it supports. If the server also supports one of the protocols the client listed, the server may agree to upgrade the connection to the alternative protocol. It indicates the protocol to which it is upgrading by including an Upgrade header in a 101 (Switching Protocols) response to the client. This is a hop-by-hop header.

> **Upgrade** 允许客户端设备指定其支持哪些附加协议。如果服务器也支持客户端列出的某个协议，服务器可能会同意将连接升级到该替代协议。它通过在向客户端发送的 101（Switching Protocols，切换协议）响应中包含 Upgrade 首部来指示将要升级到的协议。这是一个逐跳首部。

**Via** Included by intermediary devices to indicate to the recipient which gateways, proxies, and/or tunnels were used in conveying a request or response. This header allows easy tracing of the path a message took over a potentially complex chain of devices between a client and server.

> **Via** 由中间设备添加，用于向接收方指示在传递请求或响应时使用了哪些网关、代理和/或隧道。该首部使得追踪消息在客户端和服务器之间可能非常复杂的设备链中所经过的路径变得容易。

> **[Key Concept / 核心概念]** HTTP general headers can appear in either an HTTP Request or HTTP Response message. They are used to communicate information about the message itself, as opposed to its contents. General headers are used for functions such as specifying the date and time of a message, controlling how the message is cached, and indicating its transfer encoding method.
>
> HTTP 通用首部可以出现在 HTTP 请求消息或 HTTP 响应消息中。它们用于传达关于消息本身的信息，而不是其内容。通用首部用于诸如指定消息的日期和时间、控制消息如何缓存以及指示其传输编码方法等功能。

## HTTP Request Headers / HTTP 请求首部

HTTP request headers, as you might imagine, are used only in HTTP Request messages, where they serve a number of functions. First, they allow the client to provide information about itself to the server. Second, they give additional details about the nature of the request that the client is making. Third, they allow the client to have greater control over how its request is processed and how (or even if) a response is returned by the server or intermediary.

> 正如你所能想象的，HTTP 请求首部仅用于 HTTP 请求消息中，在其中发挥多种作用。首先，它们允许客户端向服务器提供有关自身的信息。其次，它们提供有关客户端所发请求性质的附加细节。第三，它们允许客户端更好地控制服务器或中间设备如何处理其请求以及如何（甚至是否）返回响应。

This is the largest of the four categories of HTTP headers, containing more than a dozen different types, as follows:

> 这是 HTTP 首部四个类别中最大的一类，包含十几种不同的类型，如下所示：

**Accept** Allows the client to tell the server which Internet media types it is willing to accept in a response. The header may list several different Multipurpose Internet Mail Extensions (MIME) media types and subtypes that the client knows how to deal with. Each may be prepended with a quality value (q parameter) to indicate the client’s preference. If this header is not specified, the default is for the server to assume any media type may be sent to the client. See the discussion of entity media types and content negotiation in Chapter 83 for more information about how this header is used.

> **Accept** 允许客户端告知服务器它在响应中愿意接受哪些 Internet 媒体类型。该首部可以列出客户端知道如何处理的几种不同的多用途互联网邮件扩展（MIME）媒体类型和子类型。每个类型都可以附带一个质量值（q 参数）来指示客户端的偏好。如果未指定此首部，服务器默认可以向客户端发送任何媒体类型。关于该首部用法的更多信息，请参见第 83 章中关于实体媒体类型和内容协商的讨论。

**Accept-Charset** Similar to Accept, but specifies which character sets (charsets) the client is willing to accept in a response, rather than which media types. Again, the listed charsets may use a q value, and again, the default if the header is omitted is for the client to accept any charset.

> **Accept-Charset** 与 Accept 类似，但指定的是客户端在响应中愿意接受的字符集（charset），而不是媒体类型。同样，列出的字符集可以使用 q 值，且如果省略此首部，默认情况下客户端接受任何字符集。

**Accept-Encoding** Similar to Accept and Accept-Charset, but specifies which content encodings the client is willing to accept. This is often used to control whether the server may send content in compressed form. (As you’ll learn in Chapter 83, content codings are not the same as transfer encodings.)

> **Accept-Encoding** 与 Accept 和 Accept-Charset 类似，但指定客户端愿意接受哪些内容编码。这通常用于控制服务器是否可以以压缩形式发送内容。（正如你将在第 83 章中学到的，内容编码与传输编码不同。）

**Accept-Language** Similar to the preceding Accept-type headers, but provides a list of language tags that indicates which languages the client supports or expects the server to use in its response.

> **Accept-Language** 与前面的 Accept 类首部类似，但提供一个语言标签列表，指示客户端支持或期望服务器在其响应中使用的语言。

**Authorization** Used by the client to present authentication information (called credentials) to the server to allow the client to be authenticated. This is required only when the server requests authentication, often by sending a 401 (Unauthorized) response to the client's initial request. This response will contain a WWW-Authenticate header providing the client with details on how to authenticate with the server. See the discussion of security and privacy in Chapter 84 for more information.

> **Authorization** 由客户端用于向服务器提交身份验证信息（称为凭据），以便对客户端进行身份验证。只有当服务器请求身份验证时才需要这样做，服务器通常通过向客户端的初始请求发送 401（Unauthorized，未授权）响应来提出要求。该响应将包含一个 WWW-Authenticate 首部，向客户端提供如何向服务器进行身份验证的详细信息。更多信息请参见第 84 章中关于安全和隐私的讨论。

**Expect** Indicates certain types of actions that the client is expecting the server to perform. Usually, the server will accept the indicated parameters; if not, it will send back a 417 (Expectation Failed) response. The most common use of this field is to control when the server sends a 100 (Continue) response. The client indicates that it wants the server to send this preliminary reply by including the Expect: 100-Continue header in its request. (See the discussion of status codes at the end of Chapter 81 for details.)

> **Expect** 指示客户端期望服务器执行的某些类型的操作。通常，服务器会接受所指示的参数；如果不接受，它将发回 417（Expectation Failed，期望失败）响应。该字段最常见的用途是控制服务器何时发送 100（Continue，继续）响应。客户端通过在请求中包含 `Expect: 100-Continue` 首部来表明它希望服务器发送此初步应答。（详见第 81 章末尾关于状态码的讨论。）

**From** Contains the email address of the human user making the request. This is optional, and since it is easily spoofed, should be used only for informational purposes, and not for any type of access rights determination or authentication.

> **From** 包含发出请求的人类用户的电子邮件地址。这是可选的，并且由于它很容易被伪造，应仅用于提供信息目的，而不应用于任何类型的访问权限判定或身份验证。

**Host** Specifies the Internet host as a Domain Name System (DNS) domain name and may also contain a port number specification as well (typically, only if a port other than the HTTP default of 80 is to be used). This header is used to allow multiple domains to be served by the same web server on a particular Internet Protocol (IP) host. It has the distinction of being the only mandatory header—it must be present in all HTTP/1.1 requests.

> **Host** 以域名系统（DNS）域名的形式指定 Internet 主机，并且还可以包含端口号规范（通常仅在使用除 HTTP 默认端口 80 以外的端口时才包含）。该首部用于允许特定 Internet 协议（IP）主机上的同一台 Web 服务器为多个域名提供服务。它的独特之处在于它是唯一必需的首部——所有 HTTP/1.1 请求中都必须包含它。

**If-Match** Makes a method conditional by specifying the entity tag (or tags) corresponding to the specific entity that the client wishes to access. This is usually used in a GET method, and the server responds with the entity only if it matches the one specified in this header. Otherwise, the server sends a 412 (Precondition Failed) reply.

> **If-Match** 通过指定与客户端希望访问的特定实体相对应的实体标签（一个或多个），使方法成为条件请求。这通常用于 GET 方法中，只有当实体与该首部中指定的标签匹配时，服务器才会响应并返回该实体。否则，服务器将发送 412（Precondition Failed，前提条件失败）应答。

**If-Modified-Since** Makes a method conditional by telling the server to return the requested entity only if it has been modified since the time specified in this header. Otherwise, the server sends a 304 (Not Modified) response. This is used to check if a resource has changed since it was last accessed, to avoid unnecessary transfers.

> **If-Modified-Since** 通过告知服务器仅当所请求的实体自该首部中指定的时间以来已被修改过时才返回它，从而使方法成为条件请求。否则，服务器将发送 304（Not Modified，未修改）响应。这用于检查资源自上次访问以来是否已发生更改，以避免不必要的传输。

**If-None-Match** The opposite of If-Match; it creates a conditional request that is only filled if the specified tag(s) do not match the requested entity.

> **If-None-Match** 与 If-Match 相反；它创建一个条件请求，只有当指定的标签与所请求的实体不匹配时才会满足该请求。

**If-Range** Used in combination with the Range header to effectively allow a client to both check for whether an entity has changed and request that a portion of it be sent in a single request. (The alternative is to first issue a conditional request, and if it fails, issue a second request.) When present, If-Range tells the server to send to the client the part of the entity indicated in the Range header if the entity has not changed. If the entity has changed, the server sends the entire entity in response.

> **If-Range** 与 Range 首部结合使用，以有效地允许客户端在单个请求中同时检查实体是否已更改并请求发送其一部分。（替代方案是先发出条件请求，如果失败再发出第二个请求。）当存在该首部时，If-Range 告知服务器：如果实体未更改，则将 Range 首部中指示的实体部分发送给客户端；如果实体已更改，则服务器在响应中发送整个实体。

**If-Unmodified-Since** The logical opposite of the If-Modified-Since header; the request is filled only if the resource has not been modified since the specified time. Otherwise, the server sends a 412 reply.

> **If-Unmodified-Since** 是 If-Modified-Since 首部的逻辑反面；仅当资源自指定时间以来未被修改时才会满足该请求。否则，服务器将发送 412 应答。

**Max-Forwards** Specifies a limit on the number of times a request can be forwarded to the next device in the request chain. This header is used with the TRACE or OPTIONS methods only, to permit diagnosis of forwarding failures or looping. When present in one of these methods, each time a device forwards the request, the number in this header is decremented. If a device receives a request with a Max-Forwards value of 0, it must not forward it, but rather it should respond back to the client. (In a way, this is somewhat analogous to how the Time to Live field is used in the IP datagram format, as described in Chapter 21.)

> **Max-Forwards** 指定请求可以转发到请求链中下一个设备的次数上限。该首部仅与 TRACE 或 OPTIONS 方法一起使用，以便诊断转发故障或环路。当出现在这些方法之一中时，每当设备转发该请求，此首部中的数字就会减 1。如果设备收到 Max-Forwards 值为 0 的请求，则不得再转发它，而应向客户端返回响应。（在某种程度上，这与第 21 章中描述的 IP 数据报格式中生存时间字段的用法有些类似。）

**Proxy-Authorization** Like the Authorization header, but used to present credentials to a proxy server for authentication, rather than to the end server. It is created using information sent by a proxy in a response containing a Proxy-Authenticate header. This is a hop-by-hop header, sent only to the first proxy that receives the request. If authentication is required with more than one proxy, multiple Proxy-Authorization headers may be put in a message, with each proxy consuming one of the headers.

> **Proxy-Authorization** 类似于 Authorization 首部，但用于向代理服务器（而不是终端服务器）提交凭据以进行身份验证。它是使用代理在包含 Proxy-Authenticate 首部的响应中所发送的信息创建的。这是一个逐跳首部，仅发送给接收请求的第一个代理。如果需要向多个代理进行身份验证，可以在消息中放入多个 Proxy-Authorization 首部，每个代理消费其中一个首部。

**Range** Allows the client to request that the server send it only a portion of an entity, by specifying a range of bytes in the entity to be retrieved. If the requested range is valid, the server sends only the indicated part of the file, using a 206 (Partial Content) status code; if the range requested cannot be filled, the reply is 416 (Requested Range Not Satisfiable).

> **Range** 允许客户端通过指定实体中要检索的字节范围，请求服务器仅向其发送实体的一部分。如果请求的范围有效，服务器将使用 206（Partial Content，部分内容）状态码仅发送文件的指定部分；如果请求的范围无法满足，应答则为 416（Requested Range Not Satisfiable，所请求的范围无法满足）。

**Referer** Tells the server the Uniform Resource Locator (URL) of the resource from which the URL of the current request was obtained. Typically, when a user clicks a link on one web page to load another, the address of the original web page is put into the Referer line when the request for the clicked link is sent. This allows tracking and logging of how the server is accessed. If a human user manually enters a Uniform Resource Identifier (URI) into a web browser, this header is not included in the request. Since this header provides information related to how web pages are used, it has certain privacy implications.

> **Referer** 告知服务器当前请求的 URL 是从哪个资源的统一资源定位符（URL）获取的。通常，当用户在某个网页上点击链接以加载另一个网页时，在发送对被点击链接的请求时，原始网页的地址会被放入 Referer 行中。这允许跟踪和记录服务器是如何被访问的。如果人类用户在 Web 浏览器中手动输入统一资源标识符（URI），则请求中不会包含此首部。由于该首部提供了与网页使用方式相关的信息，因此它具有一定的隐私影响。

> **[Note / 说明]** The proper spelling of this word is referrer. It was misspelled years ago in an earlier version of the HTTP standard, and before this was noticed and corrected, this spelling became incorporated into so much software that the Internet Engineering Task Force (IETF) chose not to correct the spelling in HTTP/1.1.
>
> 这个词的正确拼写是 referrer。多年前在 HTTP 标准的早期版本中它被拼错了，在被发现和纠正之前，这种拼写就已经被集成到了如此多的软件中，以至于互联网工程任务组（IETF）选择不在 HTTP/1.1 中纠正这个拼写。

**TE** Provides information to the server about how the client wishes to deal with transfer encodings for entities sent by the server. If extensions to the standard HTTP transfer encodings are defined, the client can indicate its willingness to accept them in this header. The client can also use the header TE: trailers to indicate its ability to handle having headers sent as trailers following data when chunking of data is done. This is a hop-by-hop header and applies only to the immediate connection.

> **TE** 向服务器提供有关客户端希望如何处理服务器所发送实体的传输编码的信息。如果定义了标准 HTTP 传输编码的扩展，客户端可以在此首部中表明它愿意接受这些扩展。客户端还可以使用 `TE: trailers` 首部来表明，当进行数据分块时，它能够处理跟在数据后面作为拖尾发送的首部。这是一个逐跳首部，仅适用于直接连接。

**User-Agent** Provides information about the client software. This is normally the name and version number of the web browser or other program sending the request. It is used for server access statistic logging and also may be used to tailor how the server responds to the needs of different clients. Note that proxies do not modify this field when forwarding a request; rather, they use the Via header.

> **User-Agent** 提供有关客户端软件的信息。这通常是发送请求的 Web 浏览器或其他程序的名称和版本号。它用于服务器访问统计日志记录，也可能用于根据不同客户端的需求定制服务器的响应方式。请注意，代理在转发请求时不会修改此字段；相反，它们使用 Via 首部。

> **[Key Concept / 核心概念]** HTTP request headers are used only in HTTP Request messages. They allow a client to provide information about itself to a server, provide more details about a request, and allow control over how the request is carried out.
>
> HTTP 请求首部仅用于 HTTP 请求消息中。它们允许客户端向服务器提供有关自身的信息，提供有关请求的更多细节，并允许控制请求的执行方式。

## HTTP Response Headers / HTTP 响应首部

The counterpart to request headers, response headers, appear only in HTTP responses sent by servers or intermediaries. They provide additional data that expands on the summary information that is present in the status line at the beginning of each server reply. Many of the response headers are sent only in response to the receipt of specific types of requests or even to particular headers within certain requests.

> 与请求首部相对应，响应首部仅出现在由服务器或中间设备发送的 HTTP 响应中。它们提供附加数据，扩展了每个服务器应答开头状态行中的摘要信息。许多响应首部仅在收到特定类型的请求，甚至某些请求中的特定首部时才会发送。

There are nine response headers defined for HTTP/1.1:

> HTTP/1.1 定义了九个响应首部：

**Accept-Ranges** Tells the client whether the server accepts partial content requests using the Range request header, and if so, what type. For example, include Accept-Range: bytes indicates the server accepts byte ranges, and Accept-Range: none indicates range requests are not supported. Note that this is header is different from the other Accept- headers, which are used in HTTP requests to perform content negotiation.

> **Accept-Ranges** 告知客户端服务器是否接受使用 Range 请求首部的部分内容请求，如果接受，则说明是什么类型。例如，包含 `Accept-Range: bytes`（原文如此，实际规范为 `Accept-Ranges: bytes`）表示服务器接受字节范围，而 `Accept-Range: none` 表示不支持范围请求。请注意，此首部与其他 Accept- 首部不同，后者用于 HTTP 请求中执行内容协商。

**Age** Tells the client the approximate age of the resource, as calculated by the device sending the response.

> **Age** 告知客户端由发送响应的设备计算出的资源的大致存活时间（年龄）。

**ETag** Specifies the entity tag for the entity included in the response. This value can be used by the client in future requests to uniquely identify an entity, using the If-Match (or similar) request header.

> **ETag** 指定响应中包含的实体的实体标签。客户端可以在将来的请求中使用 If-Match（或类似）请求首部并借助该值来唯一标识实体。

**Location** Indicates a new URL that the server is instructing the client to use in place of the one the client initially requested. This header is normally used when the server redirects a client request to a new location, using a 301, 302, or 307 reply. It is also used to indicate the location of a created resource in a 201 (Created) response to a PUT request. Note that this is not the same as the Content-Location entity header, which is used to indicate the location of the originally requested resource.

> **Location** 指示服务器要求客户端用来替代最初请求的 URL 的新 URL。当服务器使用 301、302 或 307 应答将客户端请求重定向到新位置时，通常会使用该首部。它还用于在对 PUT 请求的 201（Created，已创建）响应中指示所创建资源的位置。请注意，这与 Content-Location 实体首部不同，后者用于指示最初请求资源的位置。

**Proxy-Authenticate** The proxy version of the WWW-Authenticate header (described next). It is included in a 407 (Proxy Authentication Required) response, to indicate how the proxy is requiring the client to perform authentication. The header specifies an authentication method, as well as any other parameters needed for authentication. The client will use this to generate a new request containing a Proxy-Authorization header. This is a hop-by-hop header.

> **Proxy-Authenticate** 是 WWW-Authenticate 首部（下文介绍）的代理版本。它包含在 407（Proxy Authentication Required，需要代理身份验证）响应中，用于指示代理要求客户端如何执行身份验证。该首部指定身份验证方法以及身份验证所需的任何其他参数。客户端将使用此信息生成一个包含 Proxy-Authorization 首部的新请求。这是一个逐跳首部。

**Retry-After** Sometimes included in unsuccessful requests—such as those resulting in a 503 (Service Unavailable) response—to tell the client when it should try its request again. It may also be used with a redirection response such as 301, 302, or 307 to indicate how long the client should wait before sending a request for the redirected URL. The Retry-After header may specify either a time interval to wait (in seconds) or a full date/time when the server suggests the client try again.

> **Retry-After** 有时包含在未成功的请求中（例如导致 503 Service Unavailable 响应的请求），用于告知客户端何时应重试其请求。它也可以与 301、302 或 307 等重定向响应一起使用，以指示客户端在发送针对重定向 URL 的请求之前应等待多长时间。Retry-After 首部可以指定等待的时间间隔（以秒为单位），也可以指定服务器建议客户端重试的完整日期/时间。

**Server** The server’s version of the User-Agent request header. It identifies the type and version of the server software generating the response. Note that proxies do not modify this field when forwarding a response; they put their identification information into a Via header instead.

> **Server** 是 User-Agent 请求首部的服务器版本。它标识生成响应的服务器软件的类型和版本。请注意，代理在转发响应时不会修改此字段；相反，它们将自己的标识信息放入 Via 首部中。

**Vary** Specifies which request header fields fully determine whether a cache is allowed to use this response to reply to subsequent requests for the same resource without revalidation. A caching device inspects the Vary header to ascertain which other headers it needs to examine when the client makes its next request for the resource in this reply, to determine whether it can respond with a cached entry. (See Chapter 84 for more information about caching, which should make the use of this header easier to understand.)

> **Vary** 指定哪些请求首部字段完全决定了缓存是否被允许在无需重新验证的情况下使用此响应来应答对同一资源的后续请求。缓存设备会检查 Vary 首部，以确定当客户端下次请求该应答中的资源时，它需要检查哪些其他首部，从而判断是否可以使用缓存条目进行响应。（关于缓存的更多信息请参见第 84 章，这将使该首部的用法更容易理解。）

**WWW-Authenticate** Included in a 401 (Unauthorized) response to indicate how the server wants the client to authenticate. The header specifies an authentication method as well as any other parameters needed for authentication. The client will use this to generate a new request containing an Authorization header.

> **WWW-Authenticate** 包含在 401（Unauthorized，未授权）响应中，用于指示服务器希望客户端如何进行身份验证。该首部指定身份验证方法以及身份验证所需的任何其他参数。客户端将使用此信息生成一个包含 Authorization 首部的新请求。

> **[Key Concept / 核心概念]** HTTP response headers appear in HTTP Response messages, where they provide additional information about HTTP server capabilities and requirements, and the results of processing a client request.
>
> HTTP 响应首部出现在 HTTP 响应消息中，它们提供有关 HTTP 服务器能力和要求以及处理客户端请求的结果的附加信息。

## HTTP Entity Headers / HTTP 实体首部

Last, but not least, we come to the fourth group of HTTP headers: entity headers. These headers provide information about the resource carried in the body of an HTTP message, called an entity in the HTTP standards. They serve the overall purpose of conveying to the recipient of a message the information it needs to properly process and display the entity, such as its type and encoding method. The most common type of entity is a file or another set of information that has been requested by a client, and for this reason, entity headers most often appear in HTTP Response messages. However, they can also appear in HTTP Request messages, especially those using the PUT and POST methods, which are the ones that transfer data from a client to a server.

> 最后但同样重要的是，我们来到了第四组 HTTP 首部：实体首部。这些首部提供有关 HTTP 消息主体中所承载资源的信息，在 HTTP 标准中该资源称为实体（entity）。它们的总体目的是向消息接收方传达正确处理和显示实体所需的信息，例如其类型和编码方法。最常见的实体类型是客户端请求的文件或其他信息集合，因此实体首部最常出现在 HTTP 响应消息中。然而，它们也可以出现在 HTTP 请求消息中，尤其是那些使用 PUT 和 POST 方法的请求，因为这些方法将数据从客户端传输到服务器。

At least one entity header should appear in any HTTP message that carries an entity. However, they may also be present in certain responses that do not have an actual entity in them. Most notably, a response to a HEAD request will contain all the entity headers associated with the resource specified in the request; these are the same headers that would have been included with the entity had the GET method been used instead of the HEAD method on the same resource. Entity headers may also be present in certain error responses to provide information to help the client make a successful follow-up request.

> 在任何携带实体的 HTTP 消息中，都应至少出现一个实体首部。然而，它们也可能出现在某些不包含实际实体的响应中。最值得注意的是，对 HEAD 请求的响应将包含与请求中指定资源相关的所有实体首部；这些首部与对同一资源使用 GET 方法而非 HEAD 方法时随实体一起包含的首部相同。实体首部也可能出现在某些错误响应中，以提供帮助客户端发出成功后续请求的信息。

> **[Note / 说明]** Many of the entity headers have the same names as certain MIME headers, but they are often used in different ways. See the topic on HTTP Internet media types in Chapter 83 for a full discussion of the relationship between HTTP and MIME.
>
> 许多实体首部与某些 MIME 首部同名，但它们的用法往往不同。有关 HTTP 与 MIME 之间关系的完整讨论，请参见第 83 章中关于 HTTP Internet 媒体类型的主题。

There are ten entity headers defined for HTTP/1.1:

> HTTP/1.1 定义了十个实体首部：

**Allow** Lists all the methods that are supported for a particular resource. This header may be provided in a server response as a guide to the client regarding what methods it may use on the resource in the future. The header must be included when a server returns a 405 (Method Not Allowed) response to a request containing an unsupported method.

> **Allow** 列出特定资源支持的所有方法。该首部可以在服务器响应中提供，作为客户端将来可以对资源使用哪些方法的指南。当服务器对包含不受支持方法的请求返回 405（Method Not Allowed，方法不被允许）响应时，必须包含此首部。

**Content-Encoding** Describes any optional method that may have been used to encode the entity. This header is most often used when transferring entities that have been compressed. It tells the recipient which algorithm has been used so the entity can be uncompressed. Note that this header describes only transformations performed on the entity in a message; the Transfer-Encoding header describes encodings done on the message as a whole. See the discussion of content codings and transfer codings in Chapter 83 for more details.

> **Content-Encoding** 描述可能用于对实体进行编码的任何可选方法。该首部最常用于传输已压缩的实体。它告知接收方使用了哪种算法，以便对实体进行解压缩。请注意，该首部仅描述对消息中的实体执行的转换；Transfer-Encoding 首部描述的是对整个消息执行的编码。有关更多详细信息，请参见第 83 章中关于内容编码和传输编码的讨论。

**Content-Language** Specifies the natural (human) language intended for using the entity. This is an optional header, and it may not be appropriate for all resource types. Multiple languages may be specified, if needed. This header is intended to provide guidance so the entity can be presented to the correct audience; thus, the language should be selected based on who would best use the material, which may not necessarily include all of the languages used in the entity. For example, a German analysis of Italian operas would probably be best tagged only with the language de.

> **Content-Language** 指定实体预期使用的自然（人类）语言。这是一个可选首部，可能并不适用于所有资源类型。如果需要，可以指定多种语言。该首部旨在提供指导，以便将实体呈现给正确的受众；因此，应根据最适合使用该材料的人群来选择语言，而不一定包含实体中使用的所有语言。例如，一篇用德语撰写的关于意大利歌剧的分析文章，最好可能只标记语言 `de`。

**Content-Length** Indicates the size of the entity in octets. This header is important, as it is used by the recipient to determine the end of a message. However, it may be included only in cases where the length of a message can be fully determined prior to transmitting the entity. This is not always possible in the case of dynamically generated content, which complicates message-length calculation; the discussion of data length and chunked transfer encoding in Chapter 83 contains a full exploration of this issue.

> **Content-Length** 以八位字节（字节）为单位指示实体的大小。该首部非常重要，因为接收方使用它来确定消息的结束位置。然而，只有在传输实体之前能够完全确定消息长度的情况下，才可以包含它。对于动态生成的内容，这并不总是可能的，从而使消息长度计算变得复杂；第 83 章中关于数据长度和分块传输编码的讨论对这一问题进行了深入探讨。

**Content-Location** Specifies the resource location of the entity, in the form of an absolute or relative URL. This is an optional header, and it is normally included only in cases where the entity has been supplied from a location different from the one specified in the request. This may occur if a particular resource is stored in multiple places.

> **Content-Location** 以绝对 URL 或相对 URL 的形式指定实体的资源位置。这是一个可选首部，通常仅在实体来自与请求中指定位置不同的地方时才包含。如果特定资源存储在多个位置，就可能出现这种情况。

**Content-MD5** Contains a Message Digest 5 (MD5) digest for the entity, used for checking message integrity.

> **Content-MD5** 包含实体的消息摘要 5（MD5）摘要，用于检查消息完整性。

**Content-Range** Sent when a message contains an entity that is only part of a complete resource—for example, a fragment of a file sent in response to an HTTP GET request containing the Range header. The Content-Range header indicates which portion of the overall file this message contains, as well as the total size of the resource. This information is given as a byte range, with the first byte numbered 0. For example, if the entity contains the first 1200 bytes of a 2000-byte file, this header would have a value of 0-1199/2000.

> **Content-Range** 当消息包含的实体只是完整资源的一部分时发送——例如，为响应包含 Range 首部的 HTTP GET 请求而发送的文件片段。Content-Range 首部指示此消息包含整个文件的哪一部分，以及资源的总大小。该信息以字节范围的形式给出，第一个字节编号为 0。例如，如果实体包含一个 2000 字节文件的前 1200 字节，则此首部的值为 `0-1199/2000`。

**Content-Type** Specifies the media type and subtype of the entity, in a manner very similar to how this header is used in MIME. See Chapter 83 for a full discussion.

> **Content-Type** 指定实体的媒体类型和子类型，其方式与该首部在 MIME 中的用法非常相似。完整讨论请参见第 83 章。

**Expires** Specifies a date and time after which the entity in the message should be considered stale. This may be used to identify certain entities that should be held in HTTP caches for longer or shorter periods of time than usual. This header is ignored if a Cache-Control header containing the max-age directive is present in the message.

> **Expires** 指定一个日期和时间，超过该时间后，消息中的实体应被视为过时（stale）。这可用于标识那些应该在 HTTP 缓存中保留比平时更长或更短时间的特定实体。如果消息中存在包含 max-age 指令的 Cache-Control 首部，则会忽略此首部。

**Last-Modified** Indicates the date and time when the server believes the entity was last changed. This header is often used to determine if a resource has been modified since it was last retrieved. For example, suppose a client machine already contains a copy of a very large file that was obtained two months ago, and its user wants to check if an update to the file is available. The client can send a HEAD request for the file, and compare the value of the returned Last-Modified header to the date of the copy of the file it already has. Then it needs to request the entire file only if it has changed.

> **Last-Modified** 指示服务器认为该实体最后一次更改的日期和时间。该首部常用于确定资源自上次检索以来是否已被修改。例如，假设客户端机器上已经保存了一份两个月前获取的非常大的文件副本，其用户想要检查该文件是否有更新。客户端可以对该文件发送 HEAD 请求，并将返回的 Last-Modified 首部的值与本地已有文件副本的日期进行比较。然后，仅当文件发生更改时才需要请求整个文件。

Note the use of the word “believes” in the preceding description of the Last-Modified header. The reason for this wording is that the server cannot always be certain of the time that a resource was modified. With files this is fairly simple—it is usually the last-modified time stored for the file by the operating system. For other more complex resources such as database records or virtual objects, however, it may be more difficult to ascertain when the last change occurred to a particular piece of information. In the case of dynamically generated content, the Last-Modified date/time may be the same as that of the message as a whole, as specified in the Date field.

> 请注意前面 Last-Modified 首部说明中“认为”（believes）一词的用法。之所以这样措辞，是因为服务器并不总是能确定资源的修改时间。对于文件来说，这相当简单——通常是操作系统为该文件存储的最后修改时间。然而，对于数据库记录或虚拟对象等其他更复杂的资源，可能更难确定特定信息最后一次更改的时间。对于动态生成的内容，Last-Modified 日期/时间可能与 Date 字段中指定的整个消息的日期/时间相同。

> **[Key Concept / 核心概念]** HTTP entity headers appear in either Request or Response messages that carry an entity in the message body. They describe the nature of the entity, including its type, language, and encoding, to facilitate the proper processing and presentation of the entity by the device receiving it.
>
> HTTP 实体首部出现在消息主体中携带实体的请求或响应消息中。它们描述实体的性质，包括其类型、语言和编码，以便接收设备能够正确处理和呈现该实体。

---

# Chapter 83: HTTP Entities, Transfers, Coding Methods, and Content Management / 第 83 章：HTTP 实体、传输、编码方法与内容管理

Hypertext Transfer Protocol (HTTP) message headers are very important, because they are the mechanism that HTTP uses to allow devices to specify the details of client requests and server responses. These headers, however, are only the means to an end, which is the transfer of resources (such as files, form input, and program output) from one device to another. When a resource is carried in the body of an HTTP message, it is called an entity. HTTP defines special rules for how these entities are identified, encoded, and transferred.

> 超文本传输协议（HTTP）消息首部非常重要，因为它们是 HTTP 用来允许设备指定客户端请求和服务器响应细节的机制。然而，这些首部只是实现目的的手段，其目的是将资源（如文件、表单输入和程序输出）从一台设备传输到另一台设备。当资源承载在 HTTP 消息的主体中时，它被称为实体（entity）。HTTP 为如何标识、编码和传输这些实体定义了特殊规则。

In this chapter, I explain how HTTP handles entities. I begin with a discussion of entities in general terms and a look at how their contents are identified. This includes an examination of the relationship between HTTP and Multipurpose Internet Mail Extensions (MIME). I discuss the issues behind the transfer of entities between clients and servers, and the difference between content encodings and transfer encodings. I describe the special issues associated with identifying the length of entities in HTTP messages, and detail the special chunked transfer coding and message trailers. Finally, I describe the methods by which devices can perform content negotiation and how quality values allow clients to intelligently select different variations of a resource.

> 在本章中，我将解释 HTTP 如何处理实体。我首先从总体上讨论实体，并了解如何标识其内容。这包括考察 HTTP 与多用途互联网邮件扩展（MIME）之间的关系。我将讨论在客户端和服务器之间传输实体所涉及的问题，以及内容编码与传输编码之间的区别。我将说明与在 HTTP 消息中标识实体长度相关的特殊问题，并详细介绍特殊的分块传输编码和消息拖尾。最后，我将介绍设备执行内容协商的方法，以及质量值如何允许客户端智能地选择资源的不同变体。

## HTTP Entities and Internet Media Types / HTTP 实体与 Internet 媒体类型

The presence of the word text in the name Hypertext Transfer Protocol is a reminder of the legacy of HTTP. As I explained in Chapter 80, HTTP was originally created to allow text documents to be linked together. This made sense, because at the time that the Web was being created, most computing was being done with text. Accordingly, the first version of HTTP (HTTP/0.9) supported only one type of message body: a plain ASCII text document.

> “超文本传输协议”（Hypertext Transfer Protocol）名称中出现的“文本”（text）一词提醒着我们 HTTP 的历史传承。正如我在第 80 章中所解释的，HTTP 最初是为了让文本文档能够相互链接而创建的。这在当时很合理，因为在 Web 诞生之初，大多数计算工作都是围绕文本进行的。因此，HTTP 的第一个版本（HTTP/0.9）仅支持一种消息主体类型：纯 ASCII 文本文档。

In the early 1990s, the rapid increase in computing power and networking performance transformed the world of information technology from text to multimedia. These were also the Web’s formative years, and it did not take long before many users wanted to exploit the power of the Web to share not only text files, but also pictures, drawings, sound clips, movies, and much more. Thus, HTTP had to evolve as well. Starting with HTTP/1.0, the protocol’s developers made significant changes to allow HTTP to transport and process much more than just text. Today, HTTP really would be better described as dealing with hypermedia than hypertext.

> 在 20 世纪 90 年代初，计算能力和网络性能的迅速提升使信息技术世界从文本转向了多媒体。这也正是 Web 的形成时期，没过多久，许多用户就希望利用 Web 的强大功能不仅共享文本文件，还共享图片、绘图、音频剪辑、电影等更多内容。因此，HTTP 也必须随之演进。从 HTTP/1.0 开始，该协议的开发者进行了重大修改，使 HTTP 能够传输和处理远不止文本的内容。如今，将 HTTP 描述为处理超媒体（hypermedia）而不是超文本（hypertext）其实更为贴切。

One drawback of supporting many types of files in HTTP is added complexity. Previously, every message recipient knew the body contained ASCII text; now any message can contain any of many kinds of data. When HTTP was expanded to support flexible media, it needed a system that would address two specific issues: encoding entities of various types into an HTTP message body and clearly identifying the entity’s characteristics for the recipient of the message.

> 在 HTTP 中支持多种文件类型的一个缺点是增加了复杂性。以前，每个消息接收方都知道主体包含的是 ASCII 文本；现在，任何消息都可能包含多种数据中的任意一种。当 HTTP 扩展以支持灵活的媒体时，它需要一个能够解决两个特定问题的系统：将各种类型的实体编码到 HTTP 消息主体中，以及向消息接收方清楚地标识实体的特征。

At the same time that HTTP was being changed to support nontext entities, another important TCP/IP application was also moving away from its decades-long role as a text-messaging medium to one that could transport multimedia: electronic mail (email). This was accomplished using a technology called MIME (introduced in Chapter 76), which define a mechanism for encoding and identifying nontext data—exactly what HTTP needed to do. Since TCP/IP developers wisely reuse technologies that work, the creators of HTTP borrowed many concepts from MIME, including many of the MIME email headers that are used to identify the contents of a MIME message.

> 在 HTTP 发生变革以支持非文本实体的同时，另一个重要的 TCP/IP 应用也在摆脱其数十年来作为纯文本消息媒介的角色，转向能够传输多媒体的应用：电子邮件（email）。这是通过使用一种名为 MIME 的技术（见第 76 章）实现的，它定义了一种编码和标识非文本数据的机制——这正是 HTTP 需要做的事情。由于 TCP/IP 开发者明智地重用了行之有效的技术，HTTP 的创建者从 MIME 借用了许多概念，包括许多用于标识 MIME 消息内容的 MIME 电子邮件首部。

### Media Types and Subtypes / 媒体类型和子类型

The most important concept that HTTP adopted from MIME was the use of standardized Internet media types, which describe the contents of an HTTP entity. The formal syntax of an HTTP media type is the same as that used in MIME:

> HTTP 从 MIME 采纳的最重要概念是使用标准化的 Internet 媒体类型，用于描述 HTTP 实体的内容。HTTP 媒体类型的正式语法与 MIME 中使用的相同：

```
<type>/<subtype> [; parameter1 ; parameter2 … ; parameterN ]
```

Each media type consists of a top-level media type that defines its general nature and a more specific subtype that indicates its form or structure. For example, text documents use the top-level media type text, with subtypes such as plain for regular unformatted text and html for HTML documents. So, an HTML document of the type commonly transported using HTTP will be identified with a media type of text/html. Similarly, image is a top-level media type, with subtypes such as jpeg, gif, and tiff. Photographs usually are identified as image/jpeg, while line drawings are often seen as image/gif. Additional parameters may also be supplied to provide more information to help a recipient interpret the entity.

> 每种媒体类型都由一个定义其一般性质的顶级媒体类型和一个指示其形式或结构的更具体的子类型组成。例如，文本文档使用顶级媒体类型 `text`，子类型包括用于常规无格式文本的 `plain` 和用于 HTML 文档的 `html`。因此，通常使用 HTTP 传输的 HTML 文档将被标识为媒体类型 `text/html`。类似地，`image` 是一个顶级媒体类型，具有 `jpeg`、`gif` 和 `tiff` 等子类型。照片通常标识为 `image/jpeg`，而线条画通常视为 `image/gif`。还可以提供附加参数，以提供更多信息来帮助接收方解释实体。

### HTTP’s Use of Media Types / HTTP 对媒体类型的使用

In HTTP, media types are most often seen in a special Content-Type entity header, which is present in any HTTP message that carries an entity. This header uses the same format as the header of the same name in MIME:

> 在 HTTP 中，媒体类型最常见于一个特殊的 Content-Type 实体首部中，该首部出现在任何携带实体的 HTTP 消息中。此首部使用与 MIME 中同名首部相同的格式：

```
Content-Type: <type>/<subtype> [; parameter1 ; parameter2 … ; parameterN ]
```

> **[Related Information / 相关信息]** I provide a more complete description of both the Content-Type header and Internet media types, including a description of many types and subtypes, in Chapter 76. HTTP can also support composite media types, such as the multipart media type.
>
> 在第 76 章中，我提供了对 Content-Type 首部和 Internet 媒体类型更完整的描述，包括许多类型和子类型的说明。HTTP 还可以支持复合媒体类型，例如 multipart 媒体类型。

The other place where media types are used in HTTP is in the Accept request header, which may appear in an HTTP request sent by a client. If present, the purpose of this header is to tell the server what sorts of media types the client can handle, so the server will not send a response that cannot be processed. For example, if a client can process only text documents, it might send a request specifying this in an Accept header. This is part of the overall content negotiation process supported by HTTP, which I describe in the “HTTP Content Negotiation and Quality Values” section later in this chapter.

> HTTP 中使用媒体类型的另一个地方是 Accept 请求首部，它可能出现在客户端发送的 HTTP 请求中。如果存在，该首部的目的是告知服务器客户端能够处理哪些类型的媒体类型，以免服务器发送无法处理的响应。例如，如果客户端只能处理文本文档，它可能会在请求中通过 Accept 首部指定这一点。这是 HTTP 支持的整体内容协商过程的一部分，我将在本章后面的“HTTP 内容协商与质量值”一节中对此进行介绍。

When a media type is specified in an Accept header, either the subtype or both the type and subtype can be replaced by the asterisk (*) wildcard to represent any acceptable type. For example, in an Accept header, the specification text/html refers to an HTML document, while text/* means any text type. The string */* means any type of media; this is usually used in combination with a q value, as explained in the discussion of the HTTP content negotiation process later in this chapter.

> 在 Accept 首部中指定媒体类型时，可以用星号（`*`）通配符替换子类型，或者同时替换类型和子类型，以表示任何可接受的类型。例如，在 Accept 首部中，`text/html` 指的是 HTML 文档，而 `text/*` 表示任何文本类型。字符串 `*/*` 表示任何类型的媒体；这通常与 q 值结合使用，正如本章后面关于 HTTP 内容协商过程的讨论中所解释的那样。

> **[Key Concept / 核心概念]** While HTTP is most often associated with hypertext, its messages can transport a large variety of different types of files, including images, audio, video, and much more. To indicate the type of entity contained in an HTTP message, its sender must identify its media type and subtype. This is done using the HTTP Content-Type header, which was borrowed from the Multipurpose Internet Mail Extensions (MIME) specification.
>
> 虽然 HTTP 最常与超文本联系在一起，但它的消息可以传输种类繁多的不同文件类型，包括图像、音频、视频等。为了指示 HTTP 消息中所包含实体的类型，其发送方必须标识其实体的媒体类型和子类型。这是使用从多用途互联网邮件扩展（MIME）规范借用的 HTTP Content-Type 首部来完成的。

### Differences in HTTP and MIME Constructs / HTTP 与 MIME 结构的差异

In addition to media types, HTTP also borrows from MIME in several other ways, such as MIME’s notion of content codings and the use of a header to indicate the length of an entity. It’s important to recognize, however, that even though HTTP’s handling of Internet media is very similar to that of MIME, it is not identical. In fact, there was an early proposal that HTTP use MIME exactly as defined, but HTTP’s developers specifically decided not to do this. We will explore a possible reason why HTTP is not strictly MIME-compliant in the next section.

> 除了媒体类型之外，HTTP 还在其他几个方面借鉴了 MIME，例如 MIME 的内容编码概念以及使用首部来指示实体长度的做法。然而，重要的是要认识到，尽管 HTTP 对 Internet 媒体的处理与 MIME 非常相似，但两者并不完全相同。事实上，早期曾有一项提议建议 HTTP 完全按照 MIME 的定义来使用它，但 HTTP 的开发者明确决定不这样做。我们将在下一节探讨 HTTP 不严格兼容 MIME 的一个可能原因。

The bottom line is that HTTP’s developers chose to adopt concepts from MIME that made sense and to leave other parts out. As a result, HTTP messages are not MIME-compliant, even though you may see several headers in HTTP messages starting with MIME’s Content- prefix. For example, even though HTTP has a Content-Encoding header, its use is quite different from that of MIME’s. The fact that HTTP does not use the MIME-Version header that is required in MIME messages confirms the difference between HTTP and MIME.

> 归根结底，HTTP 的开发者选择了采纳 MIME 中合理的概念，而省略了其他部分。因此，即使你可能会在 HTTP 消息中看到几个以 MIME 的 `Content-` 前缀开头的首部，HTTP 消息也并不兼容 MIME。例如，尽管 HTTP 有一个 Content-Encoding 首部，但它的用法与 MIME 中的大不相同。HTTP 不使用 MIME 消息中必需的 MIME-Version 首部这一事实，进一步证实了 HTTP 与 MIME 之间的区别。

> **[Key Concept / 核心概念]** Even though HTTP borrows several concepts and header types from MIME, the protocol is not MIME-compliant.
>
> 尽管 HTTP 从 MIME 借用了若干概念和首部类型，但该协议并不兼容 MIME。

## HTTP Content and Transfer Encodings / HTTP 内容编码与传输编码

Two specific issues that HTTP must address in order to carry a wide variety of media types in its messages are encoding the data and identifying its type and characteristics. HTTP borrows from MIME the notion of media types and the Content-Type header to handle type identification, as explained in the previous section. It similarly borrows concepts and headers from MIME to deal with the encoding issue. Here, however, we run into some of the important differences between HTTP and MIME.

> 为了在消息中承载各种各样的媒体类型，HTTP 必须解决两个具体问题：对数据进行编码，以及标识其类型和特征。正如上一节所解释的，HTTP 从 MIME 借用了媒体类型概念和 Content-Type 首部来处理类型标识。同样地，它也从 MIME 借用了概念和首部来处理编码问题。然而，在这里我们会遇到 HTTP 与 MIME 之间的一些重要差异。

Encoding was a significant issue for MIME, because it was created for the specific purpose of sending nontext data using the old RFC 822 email message standard (discussed in Chapter 76). RFC 822 imposes several significant restrictions on the messages it carries, the most important of which is that data must be encoded using 7-bit ASCII. RFC 822 messages are also limited to lines of no more than 1,000 characters that end in a carriage return/line feed (CRLF) sequence.

> 编码对于 MIME 来说是一个重要问题，因为它是为了使用旧的 RFC 822 电子邮件消息标准（见第 76 章）发送非文本数据这一特定目的而创建的。RFC 822 对其承载的消息施加了几项重大限制，其中最重要的是数据必须使用 7 位 ASCII 进行编码。RFC 822 消息还限制每行不超过 1,000 个字符，并以回车/换行（CRLF）序列结尾。

These limitations mean that arbitrary binary files, which have no concept of lines and consist of bytes that can each contain a value from 0 to 255, cannot be sent using RFC 822 in their native format. In order for MIME to transfer binary files, they must be encoded using a method such as base64 (described in Chapter 76), which converts three 8-bit characters to a set of four 6-bit characters that can be represented in ASCII. When this sort of transformation is done, the MIME Content-Transfer-Encoding header is included in the message, so the recipient can reverse the encoding to return the data to its normal form. Although this technique works, it is less efficient than sending the data directly in binary, because base64 encoding increases the size of the message by 33 percent (three bytes are encoded using four ASCII characters, each of which takes one byte to transmit).

> 这些限制意味着，没有行概念且由每个值可为 0 到 255 的字节组成的任意二进制文件，无法以原生格式通过 RFC 822 发送。为了让 MIME 传输二进制文件，必须使用诸如 base64（见第 76 章）之类的方法对其进行编码，该方法将三个 8 位字符转换为一组四个可用 ASCII 表示的 6 位字符。进行这种转换时，消息中会包含 MIME 的 Content-Transfer-Encoding 首部，以便接收方可以反转编码，将数据恢复为正常形式。尽管这种技术可行，但它的效率低于直接以二进制形式发送数据，因为 base64 编码会使消息大小增加 33%（三个字节用四个 ASCII 字符编码，每个字符需要一个字节来传输）。

HTTP messages are transmitted directly between the client and server over a Transmission Control Protocol (TCP) connection, and they do not use the RFC 822 standard. Thus, binary data can be sent between HTTP clients and servers without the need for base64 encoding or other transformation techniques. Since it is more efficient to send the data unencoded, this may be one reason why HTTP’s developers decided not to make the protocol strictly MIME-compliant.

> HTTP 消息通过传输控制协议（TCP）连接在客户端和服务器之间直接传输，不使用 RFC 822 标准。因此，可以在 HTTP 客户端和服务器之间直接发送二进制数据，而无需 base64 编码或其他转换技术。由于直接发送未编码的数据效率更高，这可能是 HTTP 开发者决定不使该协议严格兼容 MIME 的原因之一。

### HTTP’s Two-Level Encoding Scheme / HTTP 的双层编码方案

So, encoding would seem to be an area where HTTP is simpler than MIME. There is no need to encode the entity, and thus no need for the Content-Transfer-Encoding header, so we have one less thing to worry about. It is true that HTTP could have been designed so that all entities were just sent one byte at a time with no need to specify encodings, but the developers of the protocol recognized that this would have made the protocol inflexible. There are situations where it might be useful to transform or encode an entity or message for transmission, and then reverse the operation on receipt.

> 如此看来，编码似乎是 HTTP 比 MIME 更简单的一个领域。不需要对实体进行编码，因此也不需要 Content-Transfer-Encoding 首部，我们就少了一件需要担心的事情。确实，HTTP 本可以被设计为所有实体都逐字节发送而无需指定编码，但该协议的开发者意识到这样做会使协议缺乏灵活性。在某些情况下，对实体或消息进行转换或编码以便传输，并在接收时反转该操作，可能会很有用。

This effort to make HTTP flexible resulted in a system of representing encodings that is actually more complicated than MIME’s! The key to understanding it is to recognize that HTTP/1.1 actually splits MIME’s notion of content transfer encoding into two different encoding levels:

> 这种使 HTTP 变得灵活的努力，结果导致了一套实际上比 MIME 更复杂的编码表示系统！理解它的关键在于认识到 HTTP/1.1 实际上将 MIME 的内容传输编码概念拆分为了两个不同的编码层次：

**Content Encoding** This encoding is applied specifically to the entity carried in an HTTP message, to prepare or package it prior to transmission. Content encodings are said to be end-to-end, because the encoding of the entity is done once before it sent by the client or server, and decoded only on receipt by the ultimate recipient: server or client. When this type of encoding is done, the method is identified in the special Content-Encoding entity header. A client may also specify which content encodings it can handle, using the Accept-Encoding header, as you will see in the section on content negotiation later in this chapter.

> **内容编码（Content Encoding）** 这种编码专门应用于 HTTP 消息所承载的实体，用于在传输之前对其进行处理或打包。内容编码被称为端到端的，因为实体的编码是在客户端或服务器发送之前执行一次，并且仅在最终接收方（服务器或客户端）收到时进行解码。当使用这种编码时，所用的方法会在特殊的 Content-Encoding 实体首部中标识。客户端也可以使用 Accept-Encoding 首部来指定它可以处理哪些内容编码，正如你将在本章后面的内容协商一节中看到的那样。

**Transfer Encoding** This encoding is done specifically for the purpose of ensuring that data can be safely transferred between devices. It is applied across an entire HTTP message and not specifically to the entity. This type of encoding is hop-by-hop, because a different transfer encoding may be used for each hop of a message that is transmitted through many intermediaries in the request/response chain. The transfer encoding method, if any, is indicated in the Transfer-Encoding general header.

> **传输编码（Transfer Encoding）** 这种编码专门用于确保数据能够在设备之间安全传输。它应用于整个 HTTP 消息，而不是专门应用于实体。这种编码是逐跳的，因为消息在请求/响应链中经过许多中间设备传输时，每一跳都可能使用不同的传输编码。传输编码方法（如果有）会在 Transfer-Encoding 通用首部中指示。

### Use of Content and Transfer Encodings / 内容编码和传输编码的使用

Since the content and transfer encodings are applied at different levels, it is possible for both to be used at the same time. A content encoding may be applied to an entity and then placed into a message. On some or all of the hops that are used to move the message containing that entity, a transfer encoding may be applied to the entire message (including the entity). The transfer encoding is removed first, and then the content encoding is removed.

> 由于内容编码和传输编码应用于不同的层次，因此可以同时使用这两种编码。可以先对实体应用内容编码，然后将其放入消息中。在用于传输包含该实体的消息的部分或全部跳上，可以对整个消息（包括实体）应用传输编码。在解码时，首先移除传输编码，然后再移除内容编码。

So, what are these types of encodings used for in practice? The answer is not a great deal. The HTTP standard defines a small number of content and transfer encodings, and specifies that additional methods may be registered with the Internet Assigned Numbers Authority (IANA). Currently, only the ones defined in the HTTP/1.1 standard are in use.

> 那么，这些类型的编码在实践中有什么用处呢？答案是用途并不算多。HTTP 标准定义了少量的内容编码和传输编码，并规定可以在互联网号码分配机构（IANA）注册其他方法。目前，仅使用 HTTP/1.1 标准中定义的那些编码。

Content encodings are used only to implement compression. This is a good example of an encoding that, while not strictly necessary, can be useful since it improves performance dramatically for some types of data. RFC 2616 defines three different encoding algorithms:

> 内容编码仅用于实现压缩。这是一个很好的编码示例：虽然不是严格必需的，但因为它能显著提高某些类型数据的性能，所以非常有用。RFC 2616 定义了三种不同的编码算法：

- gzip, which is the compression used by the UNIX gzip program, described in RFC 1952
- compress, which also represents the compression method used by the UNIX program of that name
- deflate, which is a method defined in RFCs 1950 and 1951

> - `gzip`，即 UNIX gzip 程序所使用的压缩方式，在 RFC 1952 中描述
> - `compress`，同样表示同名 UNIX 程序所使用的压缩方法
> - `deflate`，在 RFC 1950 和 RFC 1951 中定义的一种方法

> **[Note / 说明]** It is also possible to apply compression to an entire HTTP message as a transfer encoding. Obviously, if the entity is already compressed using content encoding, this will result in some duplication of effort. Since the size of HTTP headers is not that large compared to some entities that HTTP messages carry, it is usually simpler just to compress the entity using content encoding.
>
> 也可以将压缩作为传输编码应用于整个 HTTP 消息。显然，如果实体已经使用内容编码进行了压缩，这样做会导致一些重复工作。由于与 HTTP 消息携带的某些实体相比，HTTP 首部的大小并不算大，因此通常只需使用内容编码来压缩实体会更简单。

Since transfer encodings are intended to be used to make data safe for transfer, and we’ve already discussed the fact that HTTP can handle arbitrary binary data, this suggests that transfer encodings are not really necessary. However, there is one situation where safe transport does become an issue: the matter of identifying the end of a message. This issue is the subject of the next section.

> 由于传输编码旨在确保数据安全传输，而且我们已经讨论过 HTTP 可以处理任意二进制数据，这似乎表明传输编码并不是真正必需的。然而，有一种情况确实会导致安全传输成为问题：即识别消息结束位置的问题。这个问题是下一节的主题。

> **[Key Concept / 核心概念]** HTTP supports two levels of codings for data transfer. The first is content encoding, which is used in certain circumstances to transform the entity carried in an HTTP message. The second is transfer encoding, which is used to encode an entire HTTP message to ensure its safe transport. Content encodings are often employed when entities are compressed to improve communication efficiency. Transfer encoding is used primarily to deal with the problem of identifying the end of a message.
>
> HTTP 支持用于数据传输的两级编码。第一级是内容编码，在某些情况下用于转换 HTTP 消息中所承载的实体。第二级是传输编码，用于对整个 HTTP 消息进行编码以确保其安全传输。内容编码常用于在压缩实体以提高通信效率时使用。传输编码主要用于解决识别消息结束位置的问题。

## HTTP Data Length Issues, Chunked Transfers, and Message Trailers / HTTP 数据长度问题、分块传输与消息拖尾

As you’ve learned, two different levels of encodings are used in HTTP: content encodings, which are applied to HTTP entities, and transfer encodings, which are used over entire HTTP messages. Content encodings are used for convenience to package entities for transmission. Transfer encodings are hop-specific, and they are intended for use in situations where data needs to be made safe for transfer.

> 正如你所学到的，HTTP 中使用两种不同层次的编码：应用于 HTTP 实体的内容编码，以及作用于整个 HTTP 消息的传输编码。内容编码用于方便地打包实体以便传输。传输编码是特定于跳的，旨在用于需要确保数据安全传输的情况。

However, we’ve already seen that HTTP can transport arbitrary binary data, so unlike the situation where MIME needed to make binary data safe (as defined in RFC 822), this is not an issue with HTTP. Therefore, why are transport encodings needed at all? In theory, they are not, and HTTP/1.0 did not even have a Transfer-Encoding header (though it did use content encodings). The concept of transfer encoding became important in HTTP/1.1 due to another key feature of that version of HTTP: persistent connections (described in Chapter 80).

> 然而，我们已经看到 HTTP 可以传输任意二进制数据，因此不像 MIME 需要确保二进制数据安全（如 RFC 822 中所定义的那样），这在 HTTP 中不是问题。那么，为什么还需要传输编码呢？从理论上讲是不需要的，而且 HTTP/1.0 甚至没有 Transfer-Encoding 首部（尽管它确实使用了内容编码）。传输编码的概念在 HTTP/1.1 中变得重要，是因为该版本 HTTP 的另一项关键特性：持久连接（见第 80 章）。

### Dynamic Data Length / 动态数据长度

Recall that HTTP uses TCP for connections. One of the key characteristics of TCP is that it transmits all data as a stream of unstructured bytes (see Chapter 46). TCP itself does not provide any way of differentiating between the end of one piece of data and the start of the next; this is left up to each application. In HTTP/1.0 (and HTTP/0.9), this was not a problem, because those versions used only transitory connections. Each HTTP session consisted of only one request and one response. Since the client and server each sent only one piece of data, there was no need to worry about differentiating HTTP messages on a connection.

> 回想一下，HTTP 使用 TCP 建立连接。TCP 的一个关键特征是将所有数据作为无结构字节流进行传输（见第 46 章）。TCP 本身不提供任何方法来区分一段数据的结束和下一段数据的开始；这留给各个应用程序来处理。在 HTTP/1.0（和 HTTP/0.9）中，这不是问题，因为这些版本仅使用临时连接。每个 HTTP 会话仅包含一个请求和一个响应。由于客户端和服务器各自只发送一段数据，因此无需担心在一条连接上区分不同的 HTTP 消息。

HTTP/1.1’s persistent connections improve performance by letting devices send requests and responses one after the other over a single TCP connection. However, the fact that messages are sent in sequence makes differentiating them a concern. There are two usual approaches to dealing with this sort of data length issue: using an explicit delimiter to mark the end of the message, or including a length header or field to tell the recipient how long each message is. The first approach could not really have been done easily while maintaining compatibility with older versions of the protocol. This left the second approach. Since HTTP already had a Content-Length entity header, the solution was to use this to indicate the length of each message at transmission time.

> HTTP/1.1 的持久连接允许设备在单个 TCP 连接上一个接一个地发送请求和响应，从而提高了性能。然而，消息按顺序发送这一事实使得区分它们成为一个需要关注的问题。处理这类数据长度问题通常有两种方法：使用显式分隔符来标记消息的结束，或者包含一个长度首部或字段来告知接收方每条消息有多长。在保持与旧版本协议兼容的同时，第一种方法实际上很难实现。这就剩下了第二种方法。由于 HTTP 已经有了 Content-Length 实体首部，因此解决方案是在传输时使用它来指示每条消息的长度。

Using the Content-Length header works fine in cases where the size of the entity to be transferred is known in advance, such as when transmitting a text document, an image, or an executable program needs. However, there are many types of resources that are generated dynamically. In those cases, the total size of such a resource is not known until it has been completely processed.

> 在预先知道待传输实体大小的情况下（例如传输文本文档、图像或可执行程序时），使用 Content-Length 首部效果很好。然而，有许多类型的资源是动态生成的。在这些情况下，直到资源被完全处理完毕，才能知道其总大小。

While not typical in HTTP’s early days, dynamic resources account for a large percentage of Web traffic today. Many web pages are often not static Hypertext Markup Language (HTML) files, but instead are created as output from scripts or programs based on user input; discussion forums are a good example. Even modern HTML files are often not static. They usually contain program elements such as server-side includes (SSIs) that cause code to be generated on the fly, so their exact size cannot be determined in advance.

> 虽然在 HTTP 早期并不常见，但如今动态资源占了 Web 流量的很大比例。许多网页通常不是静态的超文本标记语言（HTML）文件，而是根据用户输入由脚本或程序输出创建的；讨论论坛就是一个很好的例子。即使是现代 HTML 文件也往往不是静态的。它们通常包含服务器端包含（SSI）等程序元素，这些元素会导致代码即时生成，因此无法预先确定它们的确切大小。

The problem of unknown message length could be resolved by buffering the entire resource before transmission. However, this would be wasteful of server memory and would delay the transmission of the entity unnecessarily, since no part could be sent until the entire entity was ready. Instead, a special transfer encoding method was developed to handle the particular problem of not knowing the length of a file. The method is called chunking.

> 未知消息长度的问题可以通过在传输之前缓冲整个资源来解决。然而，这样做会浪费服务器内存，并且会不必要地延迟实体的传输，因为直到整个实体准备就绪之前，任何部分都无法发送。为此，开发了一种特殊的传输编码方法来处理不知道文件长度这一特定问题。该方法称为分块（chunking）。

### Chunked Transfers and Message Trailers / 分块传输与消息拖尾

When the chunking technique is used, instead of sending an entity as a raw sequence of bytes, it is broken into, well, chunks. This allows HTTP to send a dynamically generated resource, such as output from a script, a piece at a time as the data becomes available from the software processing it. To indicate that this method has been used, the special header Transfer-Encoding: chunked is placed in the message. A special format is also used for the body of the HTTP message to delineate the chunks:

> 使用分块技术时，实体不再作为原始字节序列发送，而是被拆分为多个“块”（chunk）。这使得 HTTP 能够在处理动态生成资源（如脚本输出）的软件产生数据时，逐块发送这些数据。为了表明使用了这种方法，消息中会放置特殊首部 `Transfer-Encoding: chunked`。HTTP 消息主体也使用一种特殊格式来界定各个分块：

```
<chunk-1-length>
<chunk-1-data>
<chunk-2-length>
<chunk-2-data>
...
0
<message-trailers>
```

Basically, instead of putting the whole entity in the body and indicating its length in a Content-Length header, each chunk is placed in the body sequentially, each preceded by the length of the chunk. The length is specified in hexadecimal and represented using ASCII characters. All chunk lengths and chunk data are terminated with a CRLF sequence. The recipient knows it has received the last chunk when it sees a chunk length of zero.

> 基本上，不再是将整个实体放在主体中并在 Content-Length 首部中指示其长度，而是将每个分块按顺序放在主体中，每个分块前面都有该分块的长度。长度以十六进制指定，并使用 ASCII 字符表示。所有分块长度和分块数据都以 CRLF 序列结尾。当接收方看到长度为零的分块时，它就知道自己已经收到了最后一个分块。

> **[Note / 说明]** An HTTP/1.1 client can specify that it does not want to use persistent connections by including the Connection: close header in its request. In this case, the server does not have to use chunking in its response. Since the server will close the connection after the first response message, the client knows that everything it receives from the server is part of that response. However, some servers may use chunked transfers anyway, even in this situation.
>
> HTTP/1.1 客户端可以在其请求中包含 `Connection: close` 首部，以指定不想使用持久连接。在这种情况下，服务器不必在其响应中使用分块传输。由于服务器会在第一条响应消息后关闭连接，客户端知道从服务器收到的所有内容都是该响应的一部分。然而，即使在这种情况下，某些服务器仍可能使用分块传输。

When chunked transfer encoding is used, the sender of the message may also choose to specify one or more message trailers. These are the same as entity headers, describing the contents of the message body, but appear after the entity, rather than before it. Message trailers provide flexibility in the same way that chunking itself does: They allow a device to include an HTTP header that may contain information that was not available when the HTTP message transmission began. A good example would be an integrity check field calculated based on the byte values of the entire entity.

> 当使用分块传输编码时，消息的发送方还可以选择指定一个或多个消息拖尾（message trailer）。它们与描述消息主体内容的实体首部相同，但出现在实体之后，而不是之前。消息拖尾以与分块本身相同的方式提供了灵活性：它们允许设备包含一个 HTTP 首部，其中可能包含在 HTTP 消息开始传输时还不可用的信息。一个很好的例子是基于整个实体的字节值计算出来的完整性校验字段。

Trailers are optional, and they will not always be needed. When they are used, they are processed just like regular entity headers. To give the recipient of a message a “heads up” that trailers have been used, the special Trailer header is included at the start of the message, which lists the names of each header that appears as a trailer.

> 拖尾是可选的，并不总是需要。使用时，它们的处理方式与常规实体首部完全相同。为了向消息接收方发出“提醒”说明使用了拖尾，消息开头会包含特殊的 Trailer 首部，列出作为拖尾出现的每个首部的名称。

Yes, I really did say that headers can actually be trailers, in which case, a header called Trailer lists each header that is actually a trailer. An example will help clarify matters somewhat. Suppose we have a server that contains a program that, when supplied with a filename, returns a simple HTML response that contains the size and last modification date of the file. This is obviously dynamic content, so the length of the response cannot be determined in advance. If the server were to buffer the entire output of this program (since it is small), it could construct a conventional HTTP response using the Content-Length header, as shown in the sample output of Listing 83-1.

> 是的，我刚才确实说了首部实际上可以是拖尾，在这种情况下，名为 Trailer 的首部会列出每个实际上作为拖尾的首部。一个例子有助于澄清这一点。假设我们有一台服务器，上面有一个程序，当提供文件名时，它会返回一个包含文件大小和最后修改日期的简单 HTML 响应。这显然是动态内容，因此无法预先确定响应的长度。如果服务器要缓冲该程序的整个输出（因为它很小），它可以使用 Content-Length 首部构造一个常规的 HTTP 响应，如代码清单 83-1 中的示例输出所示。

```
HTTP/1.1 200 OK
Date: Tue, 22 Mar 2005 11:15:03 GMT
Content-Type: text/html
Content-Length: 129
Expires: Sun, 27 Mar 2005 21:12:00 GMT
<html><body><p>The file you requested is 3,400 bytes long and was last modified:
Sun, 20 Mar 2005 21:12:00 GMT.</p></body></html>
```

Listing 83-1: Example of an HTTP Response using a Content-Length header

> 代码清单 83-1：使用 Content-Length 首部的 HTTP 响应示例

Using chunking instead allows the server to send out parts of the response as soon as they become available from the program. The equivalent output of the example shown in Listing 83-1 using chunked transfers is shown in Listing 83-2.

> 改用分块传输可以让服务器在程序产生各部分响应后立即将其发送出去。代码清单 83-1 中的示例使用分块传输时的等效输出如代码清单 83-2 所示。

```
HTTP/1.1 200 OK
Date: Tue, 22 Mar 2005 11:15:03 GMT
Content-Type: text/html
Transfer-Encoding: chunked
Trailer: Expires
29
<html><body><p>The file you requested is
5
3,400
23
bytes long and was last modified:
1d
Sun, 20 Mar 2005 21:12:00 GMT
13
.</p></body></html>
0
Expires: Sun, 27 Mar 2005 21:12:00 GMT
```

Listing 83-2: Example of an HTTP Response using chunked transfer encoding

> 代码清单 83-2：使用分块传输编码的 HTTP 响应示例

In Listing 83-2, notice that the Expires header is now a trailer, so it can be calculated based on the output of the program, and this is indicated by the Trailer: Expires header. Remember that the Content-Length header specifies the length as a decimal number while chunking specifies chunk lengths in hexadecimal; the chunks in this example are 41, 5, 35, 29, and 19 decimal bytes, respectively.

> 在代码清单 83-2 中，请注意 Expires 首部现在变成了一个拖尾，因此它可以根据程序的输出进行计算，并且这通过 `Trailer: Expires` 首部进行了指示。请记住，Content-Length 首部以十进制数指定长度，而分块传输以十六进制指定分块长度；本示例中的各分块按十进制字节数分别为 41、5、35、29 和 19 字节。

> **[Key Concept / 核心概念]** Since HTTP/1.1 uses persistent connections that allow multiple requests and responses to be sent over a TCP connection, clients and servers need some way to identify where one message ends and the next begins. The easier solution is to use the Content-Length header to indicate the size of a message, but this works only when the length of a message can be determined in advance. For dynamic content or other cases where message length cannot be easily computed before sending the data, the special chunked transfer encoding can be used, where the message body is sent as a sequence of chunks, each preceded by the length of the chunk. When chunked transfer encoding is used, the sender of the message may move certain headers from the start of the message to the end, where they are known as trailers. Trailers are interpreted in the same way as normal headers by the recipient. The special Trailer header is used in such messages to tell the recipient to look for trailers after the body of the message.
>
> 由于 HTTP/1.1 使用允许在单个 TCP 连接上发送多个请求和响应的持久连接，因此客户端和服务器需要某种方式来识别一条消息在哪里结束以及下一条消息在哪里开始。较简单的解决方案是使用 Content-Length 首部来指示消息的大小，但这仅在可以预先确定消息长度时才有效。对于动态内容或在发送数据之前无法轻松计算消息长度的其他情况，可以使用特殊的分块传输编码，其中消息主体作为一系列分块发送，每个分块前面都有该分块的长度。使用分块传输编码时，消息的发送方可以将某些首部从消息开头移到末尾，在那里它们被称为拖尾（trailer）。接收方以与常规首部相同的方式解释拖尾。在此类消息中使用特殊的 Trailer 首部来告知接收方在消息主体之后查找拖尾。

## HTTP Content Negotiation and Quality Values / HTTP 内容协商与质量值

Many Internet resources have only one representation, meaning a single way in which they are stored or made available. In this situation, a client request to a server is an all-or-nothing proposition. The client may specify conditions under which it would like the server to send the resource, using the If- series of request headers described in the previous chapter. If the condition is met, the resource will be sent in the server’s response in the one form in which it exists; if the condition is not met, no entity will be returned.

> 许多 Internet 资源只有一种表示形式，即它们仅以单一方式存储或提供。在这种情况下，客户端向服务器发出的请求要么全有、要么全无。客户端可以使用上一章中描述的 `If-` 系列请求首部来指定它希望服务器发送资源的条件。如果满足条件，服务器将在响应中以资源存在的唯一形式发送它；如果不满足条件，则不会返回任何实体。

Other resources, however, may have multiple representations. The most common example is a document that is available in multiple languages, or one that is stored using more than one character set. Similarly, a graphical image might exist in two different formats: a Tagged Image File Format (TIFF) file, for those who want maximum image quality despite the large size of TIFF images, and a more compact JPEG file, for those who need to see the image quickly and don’t care as much about its quality level.

> 然而，其他资源可能具有多种表示形式。最常见的例子是以多种语言提供的文档，或者使用多种字符集存储的文档。同样，一幅图形图像可能以两种不同的格式存在：一种是标记图像文件格式（TIFF）文件，适合那些尽管 TIFF 图像体积很大但仍追求最高图像质量的人；另一种是更紧凑的 JPEG 文件，适合那些需要快速查看图像且不太在意质量水平的人。

To provide flexibility in allowing clients to obtain the best version of resources that exist in multiple forms, HTTP/1.1 defines a set of features that are collectively called content negotiation.

> 为了提供灵活性，让客户端能够获取以多种形式存在的资源的最佳版本，HTTP/1.1 定义了一组统称为内容协商（content negotiation）的功能。

### Content Negotiation Techniques / 内容协商技术

The HTTP/1.1 standard defines two basic methods by which this negotiation may be performed.

> HTTP/1.1 标准定义了执行这种协商的两种基本方法。

**Server-Driven Negotiation** In this technique, the client includes headers in its request that provide guidance to the server about its desired representation for the resource. The server uses an algorithm that processes this information and provides the version of the resource that it feels best matches the client’s preferences.

> **服务器驱动协商（Server-Driven Negotiation）** 在这种技术中，客户端在请求中包含一些首部，向服务器提供有关其所需资源表示形式的指导。服务器使用一种算法来处理这些信息，并提供它认为最符合客户端偏好的资源版本。

**Agent-Driven Negotiation** This method puts the client in charge of the negotiation process. It first sends a preliminary request for the resource to the server. If the resource is available in multiple forms, the server typically sends back a 300 (Multiple Choices) response, which contains a list of the various representations in which the resource is available. The client then sends a second request for the one that it prefers.

> **代理驱动协商（Agent-Driven Negotiation）** 这种方法让客户端主导协商过程。它首先向服务器发送对资源的初步请求。如果该资源有多种形式可用，服务器通常会发回 300（Multiple Choices，多种选择）响应，其中包含该资源可用的各种表示形式的列表。然后，客户端针对它偏好的那个版本发送第二次请求。

To draw an analogy, suppose a co-worker offers to go out at lunchtime to pick up lunch for the two of you. He is going to a new restaurant, where neither of you have eaten before. You could provide him with some parameters regarding what you like to eat—“I like roast beef sandwiches, fish and chips, and pizza, but not chicken”—and then trust him to pick something you will like. Alternatively, he could go to the restaurant, call you on his cell phone, read the menu to you, and let you make a selection. This former approach is like server-driven negotiation; the latter is like agent-driven negotiation.

> 打个比方，假设一位同事主动提出午休时间出去为你们俩买午餐。他要去一家你们俩以前都没吃过的新餐厅。你可以向他提供一些关于你喜欢吃什么的参数——“我喜欢烤牛肉三明治、炸鱼薯条和披萨，但不喜欢鸡肉”——然后相信他会挑选你喜欢的东西。或者，他也可以到了餐厅后用手机给你打电话，把菜单念给你听，让你自己做选择。前一种方法就像服务器驱动协商；后一种方法就像代理驱动协商。

This analogy not only points out the differences between the two methods, but it also highlights the key advantages and disadvantages of each. Trusting your co-worker with your lunch selection is simple and efficient, but not foolproof. It’s possible that the restaurant may not have any of the items you specified, or that your friend may get you something containing another ingredient that you don’t like but forgot to mention. Similarly, server-based negotiation is a best-guess process that does not guarantee that the client will receive the resource in the format it wants. This is exacerbated by the fact that there are only so many ways for the client to specify its preferences using a handful of request headers.

> 这个比喻不仅指出了这两种方法之间的区别，还突出了它们各自的主要优缺点。把午餐选择交给同事既简单又高效，但并非万无一失。餐厅可能没有你指定的任何菜品，或者你的朋友可能给你买了一道包含你忘记提及但你不喜欢的其他食材的菜。类似地，基于服务器的协商是一个“最佳猜测”过程，不能保证客户端一定会收到它想要格式的资源。而且客户端只能通过屈指可数的几个请求首部来指定其偏好，这进一步加剧了这一问题。

Agent-based negotiation, on the other hand, allows the client to select exactly what it wants from the available choices, just as you can choose your favorite dish from the menu of the restaurant. The problem here is that it is inefficient, because two requests and responses are required for each resource access. (Would you really want to read a restaurant’s menu over the phone to someone so he could choose his ideal dish?)

> 另一方面，基于代理的协商允许客户端从可用选项中精确地选择它想要的东西，就像你可以从餐厅菜单中选择你最喜欢的菜肴一样。这里的问题是效率低下，因为每次访问资源都需要两次请求和响应。（你真的愿意在电话里把整份餐厅菜单念给别人听，好让他挑出最理想的菜吗？）

In practice, server-based negotiation is the type that is most commonly used today. The client specifies its preferences using a set of four request headers that indicate what it would prefer in the representation of the resource. The headers each represents one characteristic of a resource: Accept (media type), Accept-Charset (character set), Accept-Encoding (content encoding), and Accept-Language (resource language). Any or all of these may be included in the request. Each Accept- header contains a list of acceptable values that is appropriate to the characteristic that it specifies, separated by a comma. For example, the Accept header lists media types the client considers acceptable, and Accept-Language contains language tags.

> 在实践中，基于服务器的协商是目前最常用的类型。客户端使用一组四个请求首部来指定其偏好，以指示它在资源表示形式中更倾向于什么。每个首部代表资源的一个特征：Accept（媒体类型）、Accept-Charset（字符集）、Accept-Encoding（内容编码）和 Accept-Language（资源语言）。请求中可以包含其中的任意一个或全部。每个 `Accept-` 首部都包含一个与其所指定特征相适应的可接受值列表，以逗号分隔。例如，Accept 首部列出客户端认为可接受的媒体类型，Accept-Language 包含语言标签。

For example, suppose you have a friend who is trilingual in English, French, and Spanish. She can read a particular document in any of these languages, so she might instruct her browser to include the following header in her requests:

> 例如，假设你有一位会英语、法语和西班牙语三种语言的朋友。她可以阅读这些语言中任何一种版本的特定文档，因此她可能会指示她的浏览器在请求中包含以下首部：

```
Accept-Language: en, fr, sp
```

> **[Key Concept / 核心概念]** HTTP includes a feature called content negotiation that allows the selection of a particular variation of a resource that has more than one representation. There are two negotiation techniques: server-driven, where the client includes headers in its request that indicate what it wants and the server does its best to select the most appropriate variant, and agent-driven, where the server sends the client a list of the available resource alternatives and the client chooses one.
>
> HTTP 包含一项称为内容协商的功能，允许从具有多种表示形式的资源中选择特定的变体。有两种协商技术：服务器驱动（客户端在请求中包含表明其需求的首部，服务器尽力选择最合适的变体）和代理驱动（服务器向客户端发送可用资源备选方案的列表，客户端从中选择一个）。

### Quality Values for Preference Weights / 用于偏好权重的质量值

To improve the results of server-driven negotiation, HTTP allows the client to weight each of the items in such a list, to indicate which is preferred of the alternatives. The client specifies weights by adding a decimal quality value after each parameter using the syntax q=<value>, which represents the relative priority of that parameter relative to others. The highest priority is 1, and the lowest priority is 0. The default if no value is indicated is 1. A value of 0 means that the client will not accept documents with that characteristic.

> 为了改善服务器驱动协商的结果，HTTP 允许客户端对这类列表中的每一项赋予权重，以指示在各备选方案中更偏好哪一个。客户端通过使用语法 `q=<value>` 在每个参数后面添加一个小数形式的质量值（quality value）来指定权重，该值表示该参数相对于其他参数的相对优先级。最高优先级是 1，最低优先级是 0。如果未指定值，默认值为 1。值为 0 表示客户端不接受具有该特征的文档。

For example, suppose your trilingual friend knows English, French, and Spanish, but her French is a bit rusty. Furthermore, she may need to share the document she is requesting with a friend of hers who knows only a little Spanish, so it would be best if she got the document in English. Finally, she knows there is a German version of the resource that she definitely does not want. This could be represented as follows:

> 例如，假设你那位会三种语言的朋友懂英语、法语和西班牙语，但她的法语有点生疏了。此外，她可能需要将她正在请求的文档分享给一位只懂一点西班牙语的朋友，因此如果能拿到英文版文档是最好的。最后，她知道该资源有一个德语版本，那是她绝对不想要的。这可以表示如下：

```
Accept-Language: en, fr;q=0.3, sp;q=0.7, de;q=0
```

Translated to English, this means, “I would prefer if you sent me the document in English. If not, Spanish is okay, or French if that is all you have, but definitely don’t send it to me in German.”

> 翻译成通俗语言，这意味着：“我更希望你把英文版文档发给我。如果没有，西班牙语版也行，或者实在只有法语版也可以，但绝对不要把德语版发给我。”

Incidentally, the name quality value is the one used in the HTTP standard, but it is really a poor choice of terminology (a point which, to be fair, is also mentioned in the standard). These values do not have anything to do with quality; for all we know, the German version of this document may be the original and the others could be lousy translations. The q values specify only the relative preference of the client making the request.

> 顺便提一下，“质量值”（quality value）是 HTTP 标准中使用的名称，但这实在是一个糟糕的术语选择（公平地说，标准中也提到了这一点）。这些值与质量没有任何关系；据我们所知，这份文档的德语版本可能是原稿，而其他版本可能是糟糕的译本。q 值仅指定发出请求的客户端的相对偏好。

Finally, the asterisk (*) wildcard can be used in the Accept family of headers to represent any value or everything else. This is often used to tell the server, “If you can’t find what I specifically asked for, then here are my preferences for the alternatives.” Let’s take an example using the Accept header:

> 最后，星号（`*`）通配符可以用于 Accept 系列首部中，以表示任何值或其他所有值。这通常用于告知服务器：“如果你找不到我明确要求的内容，那么以下是我对其他备选方案的偏好。”让我们看一个使用 Accept 首部的例子：

```
Accept: text/html, text/*;q=0.6, */*;q=0.1
```

This header represents the client saying, “My preference (q=1, the default since no q value is indicated) is an HTML text document. If not available, I would prefer some other type of text document. Failing that, you may send me any other type of document relevant to the requested resource.”

> 这个首部表示客户端在说：“我的首选（q=1，因为未指定 q 值，所以这是默认值）是 HTML 文本文档。如果不可用，我更希望得到其他类型的文本文档。如果连这也做不到，你可以向我发送与所请求资源相关的任何其他类型的文档。”

> **[Key Concept / 核心概念]** Server-driven content negotiation is the type most often used in HTTP. A client sending a request can include up to four different headers that provide information about how the server should fill its request. These may include optional quality values that specify the client’s relative preference among a set of alternative resource characteristics such as media type, language, character set, and encoding.
>
> 服务器驱动的内容协商是 HTTP 中最常使用的类型。发送请求的客户端最多可以包含四个不同的首部，提供有关服务器应如何满足其请求的信息。这些首部可以包含可选的质量值，用于指定客户端在一组备选资源特征（如媒体类型、语言、字符集和编码）之间的相对偏好。

# Chapter 84: HTTP Features, Capabilities, and Issues / 第 84 章：HTTP 特性、能力与问题

The previous chapters covered the fundamental concepts and basic operation of the Hypertext Transfer Protocol (HTTP). Modern HTTP, however, goes beyond the simple mechanics by which HTTP requests and responses are exchanged. It includes a number of features and capabilities that extend the basic protocol to improve performance and meet the various needs of organizations using modern TCP/IP internetworks.

> 前几章介绍了超文本传输协议（HTTP）的基本概念和基本操作。然而，现代 HTTP 已不再局限于交换 HTTP 请求和响应的简单机制。它包含了一系列扩展基本协议的特性和能力，以提高性能并满足使用现代 TCP/IP 互联网的组织的各种需求。

In this chapter, I complete my description of HTTP by discussing several important matters that are essential to the operation of the modern World Wide Web. I begin with an overview of HTTP caching, which is the single most important feature that promotes efficiency in web transactions. I discuss the different uses of proxies in HTTP and some of the issues associated with them. I briefly examine the issues related to security and privacy in HTTP and conclude with a discussion of the matter of state management and how it is implemented despite HTTP being an inherently stateless protocol.

> 在本章中，我将通过讨论几个对现代万维网运行至关重要的议题，完成对 HTTP 的介绍。首先概述 HTTP 缓存，它是提升 Web 事务效率最核心的特性；接着探讨 HTTP 中代理的不同用途以及与之相关的一些问题；随后简要审视 HTTP 中的安全与隐私问题；最后讨论状态管理，以及在 HTTP 本质上是无状态协议的情况下如何实现状态管理。

## HTTP Caching Features and Issues / HTTP 缓存特性与问题

The explosive growth of the Web was a marvel for its users but a nightmare for networking engineers. The biggest problem that the burgeoning Web created was an overloading of the internetworks over which it ran. Many of the features that were added to HTTP/1.1 were designed specifically to improve the efficiency of the protocol and reduce unnecessary bandwidth consumed by HTTP requests and responses. Arguably, the most important of these is a set of features designed to support caching.

> Web 的爆炸式增长对用户而言是一个奇迹，但对网络工程师而言却是一场噩梦。蓬勃发展的 Web 带来的最大问题是其所依赖的互联网出现过载。添加到 HTTP/1.1 中的许多特性都是专门为提高协议效率、减少 HTTP 请求和响应所消耗的不必要带宽而设计的。可以说，其中最重要的是一组用于支持缓存的特性。

The subject of caching comes up again and again in discussions of computers and networking, because of a phenomenon that is widely observed in these technologies: Whenever a user, hardware device, or software process requests a particular piece of data, there is a good chance it will ask for that same data again in the near future. Thus, by storing recently retrieved items in a cache, we can eliminate duplicated effort. This is the reason that caching plays an important role in the efficiency of protocols such as the Address Resolution Protocol (ARP) and the Domain Name System (DNS).

> 在计算机和网络的讨论中，缓存这个话题屡屡被提及，这是因为这些技术中普遍存在一个现象：每当用户、硬件设备或软件进程请求某条特定数据时，它在不久的将来很可能会再次请求相同的数据。因此，通过将最近检索到的项目存储在缓存中，我们可以消除重复工作。这就是为什么缓存在地址解析协议（ARP）和域名系统（DNS）等协议的效率方面发挥着重要作用。

### Benefits of HTTP Caching / HTTP 缓存的优势

Caching is important to HTTP because Web users tend to request the same documents over and over again. For example, in writing this section on HTTP, I made reference to RFC 2616 many, many times. Each time, I loaded it from a particular web server. Since the document never changes, it would have been more efficient to just load it from a local cache rather than needing to retrieve it from the distant web server each time.

> 缓存对 HTTP 非常重要，因为 Web 用户往往会反复请求相同的文档。例如，在撰写 HTTP 这一部分时，我非常多次地查阅了 RFC 2616。每次我都是从某个特定的 Web 服务器加载它。由于该文档从不改变，直接从本地缓存加载它显然比每次都从远端 Web 服务器重新获取要高效得多。

However, caching is even more essential to HTTP than to most other protocols or technologies where it used. The reason is that web documents tend to be structured so that a request for one resource leads to a request for many others. Even if you load a number of different documents, they may each refer to common elements that do not change between your requests. Thus, caching can be of benefit in HTTP even if a user never asks for the same document twice, or if a single document changes over time so that caching the document itself would be of little value.

> 然而，缓存对 HTTP 来说比对大多数使用它的其他协议或技术更加不可或缺。原因在于 Web 文档的结构通常会导致对一个资源的请求引发对许多其他资源的请求。即使你加载了许多不同的文档，它们也可能各自引用在你的各次请求之间并未发生变化的公共元素。因此，即便用户从未两次请求同一个文档，或者单个文档随时间变化导致缓存该文档本身价值不大，缓存在 HTTP 中依然能够带来收益。

For example, suppose that each morning, you load CNN’s website to see what isgoing on in the world. Obviously, the headlines will be different every day, so caching of the main CCN.com home page won’t be of much value. However, many of the graphical elements on the page (CNN’s logo, dividing bars, perhaps a “breaking news” graphic, and so on) will be the same every day, and these can be cached. Another example would be a set of discussion forums on a website. As you load different topics to read, each one is different, but they have common elements (such as icons and other images) that would be wasteful to need to retrieve over and over again.

> 例如，假设你每天早上都打开 CNN 的网站查看世界各地发生的事情。显然，每天的新闻头条都不同，因此缓存 CCN.com 的主首页并没有多大价值。不过，页面上的许多图形元素（CNN 的徽标、分隔条、也许还有“突发新闻”图标等等）每天都是相同的，这些元素可以被缓存。另一个例子是网站上的一组讨论论坛。当你加载不同的主题进行阅读时，每个主题的内容都不同，但它们拥有公共元素（如图标和其他图像），如果每次都需要重新获取就会非常浪费。

Caching in HTTP yields two main benefits:

> HTTP 中的缓存带来两个主要好处：

- Reduced bandwidth use, by eliminating unneeded transfers of requests and responses

> - 通过消除不必要的请求和响应传输，减少带宽占用

- Faster response time for the user loading a resource

> - 加快用户加载资源时的响应速度

Consider that on many web pages today, the image files are much larger than the HTML page that references them. Caching these graphics will allow the entire page to load far more quickly. Figure 84-1 illustrates how caching reduces bandwidth and speeds up resource retrieval by short-circuiting the request/response chain.

> 试想一下，如今在许多网页上，图像文件的体积远大于引用它们的 HTML 页面。缓存这些图形将使整个页面的加载速度快得多。图 84-1 说明了缓存如何通过“短路”请求/响应链来减少带宽消耗并加快资源检索。

![Figure 84-1: Impact of caching on the HTTP request/response chain / 图 84-1：缓存对 HTTP 请求/响应链的影响](images/fig_84_1.png)

*Figure 84-1: Impact of caching on the HTTP request/response chain. This diagram illustrates the impact of caching on the request/response chain of (see Figure 80-2 in Chapter 80). In this example, intermediary 2 is able to satisfy the client’s request from its cache. This short-circuits the communication chain after two transfers, which means the client gets its resource more quickly, and the HTTP server is spared the need to process the client’s request.*

> *图 84-1：缓存对 HTTP 请求/响应链的影响。该图展示了缓存对请求/响应链（见第 80 章图 80-2）的影响。在此示例中，中介设备 2 能够从其缓存中满足客户端的请求。这在两次传输后就使通信链“短路”，这意味着客户端能够更快地获取资源，同时 HTTP 服务器也免去了处理该客户端请求的负担。*

The obvious advantages of caching have made it a part of the Web since pretty much the beginning. However, it was not until HTTP/1.1 that the importance of caching was really recognized in the protocol itself, and many features were added to support it. Where the HTTP/1.0 standard makes passing mention of caching and some of the issues related to it, HTTP/1.1 devotes 26 full pages to caching (more than 20 percent of the main body of the document!).

> 缓存显而易见的优势使其几乎从一开始就成为 Web 的一部分。然而，直到 HTTP/1.1，缓存的重要性才真正体现在协议本身之中，并增加了许多特性来支持它。HTTP/1.0 标准对缓存及其相关问题仅是一笔带过，而 HTTP/1.1 则用了整整 26 页的篇幅来阐述缓存（超过文档正文的 20%！）。

### Cache Locations / 缓存位置

HTTP caching can be implemented in a variety of places in the request/response chain. The choice of location involves the fundamental trade-off that always occurs in caching: proximity versus universality. Simply put, the closer the cache is to the requester of the information, the more savings that result when data is pulled from the cache, rather than being fetched from the source. However, the further the cache is from the requester (and thus closer to the source), the greater the number of devices that can benefit from the cache. Let’s see how this manifests itself in the three classes of devices where caches may be found: the web client, intermediary, and web server.

> HTTP 缓存可以在请求/响应链中的多个位置实现。位置的选择涉及缓存中始终存在的一个基本权衡：临近性与通用性。简而言之，缓存离信息请求者越近，从缓存而非源头获取数据时节省的开销就越大。然而，缓存离请求者越远（从而离源头越近），能够从该缓存中受益的设备数量就越多。让我们看看这种权衡如何在可能部署缓存的三类设备——Web 客户端、中介设备和 Web 服务器——中体现出来。

#### Caching on the Web Client / Web 客户端缓存

The cache with which most Internet users are familiar is that found on the local client. It is usually built into the web browser software, and for this reason, it’s called a web browser cache. This cache stores recent documents and files accessed by a particular user, so that they can be made quickly available if that user requests them again.

> 大多数互联网用户最熟悉的缓存位于本地客户端上。它通常内置于 Web 浏览器软件中，因此被称为 Web 浏览器缓存。这种缓存存储特定用户最近访问的文档和文件，以便在该用户再次请求时能够快速提供。

Since the cache is in the user’s own machine, a request for an item that the cache contains is filled instantly, resulting in no network transaction and instant gratification for the user. However, that user is the only one who can benefit from the cache, so it’s sometimes called a private cache.

> 由于该缓存位于用户自己的机器上，对缓存中已包含项目的请求可以瞬间得到满足，不会产生任何网络事务，从而为用户提供即时的响应体验。然而，只有该用户本人能从这个缓存中受益，因此它有时被称为私有缓存。

#### Caching on the Intermediary / 中介设备缓存

Devices such as proxy servers that reside between web clients and servers are also often equipped with a cache. If users want documents that are not in their local client cache, the intermediary may be able to provide it, as shown in Figure 84-1. This is not as efficient as retrieving from the local cache, but far better than going back to the web server.

> 位于 Web 客户端和服务器之间的设备（如代理服务器）也通常配备有缓存。如果用户请求的文档不在其本地客户端缓存中，中介设备或许能够提供，如图 84-1 所示。这虽然不如从本地缓存检索高效，但远比一直回源到 Web 服务器好得多。

An advantage is that all devices using the intermediary can benefit from its cache, which may be termed a public or shared cache. This can be useful, because members of an organization often access similar documents. For example, in an organization developing a hardware product to be used on Apple computers, many different people might be accessing documents on Apple’s website. With a shared cache, a request from User A would often result in items being cached that could be used by User B as well.

> 它的一个优势在于，所有使用该中介设备的设备都可以受益于其缓存，这种缓存可称为公共缓存或共享缓存。这非常有用，因为组织内的成员经常访问相似的文档。例如，在一家开发用于 Apple 计算机的硬件产品的组织中，许多不同的人可能会访问 Apple 网站上的文档。借助共享缓存，用户 A 的请求往往会将一些项目缓存下来，用户 B 也可以直接使用。

#### Caching on the Web Server / Web 服务器缓存

Web servers themselves may also implement a cache. While it may seem a bit strange to have a server maintain a cache of its own documents, this can be of benefit in some circumstances. A resource might require a significant amount of server resources to create. For example, consider a web page that is generated using a complex database query. If this page is retrieved frequently by many clients, there can be a large benefit to creating it periodically and caching it, rather than generating it on the fly for each request.

> Web 服务器本身也可以实现缓存。让服务器维护自己文档的缓存听起来似乎有点奇怪，但在某些情况下这样做很有益处。生成某个资源可能需要消耗大量的服务器资源。例如，考虑一个通过复杂数据库查询生成的网页。如果许多客户端频繁请求该页面，那么定期生成并将其缓存起来，而不是针对每次请求动态实时生成，将会带来巨大的收益。

Since the web server cache is the farthest from the users, this results in the least savings for a cache hit, as the client request and server response must still travel the full path over the network between the client and server. However, this distance from the client also means that all users of the server can benefit from the cache.

> 由于 Web 服务器缓存离用户最远，因此缓存命中时节省的网络开销最少，因为客户端请求和服务器响应仍然必须通过网络走完客户端与服务器之间的完整路径。然而，这种与客户端的距离也意味着该服务器的所有用户都可以从缓存中受益。

> **[Key Concept / 核心概念]** The most important feature that improves the efficiency of operation of HTTP is caching—the storing of recently requested resources in a temporary area. If the same resource is then needed again a short time later, it can be retrieved from the cache rather than requiring a fresh request to the server, resulting in a savings of both time and bandwidth. Caching can be performed by web clients, web servers, and intermediaries. The closer the cache is to the user, the greater the efficiency benefits; the farther from the user, the greater the number of users who can benefit from the cache.
>
> 提高 HTTP 运行效率最重要的特性是缓存——将最近请求的资源存储在临时区域中。如果短时间后再次需要同一资源，就可以从缓存中获取，而不必向服务器发出新的请求，从而节省时间和带宽。缓存可以由 Web 客户端、Web 服务器和中介设备执行。缓存离用户越近，效率提升越大；离用户越远，能够从缓存中受益的用户数量越多。

### Cache Control / 缓存控制

Caching in clients and servers is controlled in the same manner as most other types of control are implemented in HTTP: through the use of special headers. The most important of these is the Cache-Control general header, which has a number of directives that allow the operation of caches to be managed. There are other important caching-related headers, including Expires and Vary. For a great deal of more specific information related to HTTP caching, see RFC 2616, section 13.

> 客户端和服务器中的缓存控制方式与 HTTP 中大多数其他类型的控制相同：通过使用专门的标头。其中最重要的是 Cache-Control 通用标头，它包含许多用于管理缓存操作的指令。还有其他与缓存相关的重要标头，包括 Expires 和 Vary。有关 HTTP 缓存的更多详细信息，请参阅 RFC 2616 第 13 节。

### Important Caching Issues / 重要的缓存问题

While the performance advantages of caching are obvious, caching has one significant drawback: it complicates the operation of HTTP in a number of ways. The following are some of the more important issues that HTTP/1.1 clients, servers, and intermediaries need to address. This list is not exhaustive, but it gives you an idea of what is involved with caching in HTTP.

> 虽然缓存的性能优势显而易见，但它有一个显著的缺点：在许多方面使 HTTP 的操作变得复杂。以下是 HTTP/1.1 客户端、服务器和中介设备需要解决的一些较重要的问题。这个列表并不详尽，但它能让你了解 HTTP 缓存所涉及的内容。

Cache Aging and Staleness When users retrieve a document directly from its original source on the server, they are assured of getting the current version of that resource. When caching is used, that is no longer the case. While many resources change infrequently, almost all will change at some point. For example, at CNN’s website, it is probable that the CNN logo won’t change very often, but it’s possible that the site may be redesigned periodically and the logo modified in some way, such as its size or color. For this reason, a device cannot keep items in an HTTP cache indefinitely. The longer an item is held in a cache—a process called aging—the more likely it is that the resource on the server has changed and the cache has become stale. To make matters even more complex, some resources become stale more quickly than others. As a result, much of the caching-related functionality of HTTP involves dealing with this matter of cache aging.

> **缓存老化与陈旧（Cache Aging and Staleness）**：当用户直接从服务器上的原始源头检索文档时，可以确保获得该资源的当前版本。但使用缓存时，情况就不再如此。虽然许多资源不经常变化，但几乎所有资源都会在某个时刻发生改变。例如，在 CNN 的网站上，CNN 的徽标可能不会经常变化，但网站可能会定期重新设计，徽标也可能在大小或颜色等方面有所修改。因此，设备不能将项目无限期地保留在 HTTP 缓存中。项目在缓存中保存的时间越长——这一过程称为老化（aging）——服务器上的资源发生变化、缓存变得陈旧（stale）的可能性就越大。更复杂的是，某些资源变旧的速度比其他资源更快。因此，HTTP 中与缓存相关的很大一部分功能都用于处理缓存老化问题。

Cache Expiration and Validation One of the ways that HTTP deals with the cache aging issue is through headers and logic that allow caches, clients, and servers to specify how long items should be cached before they expire and must be refreshed. A validation process allows a cache to check with a server at appropriate times to see if an item it has stored has been modified.

> **缓存过期与验证（Cache Expiration and Validation）**：HTTP 处理缓存老化问题的方法之一是使用标头和逻辑，允许缓存、客户端和服务器指定项目在过期并必须刷新之前应当被缓存多长时间。验证过程允许缓存在适当的时候向服务器核实其存储的项目是否已被修改。

Communication of Cache Status to the User In most cases, the fact that an item has been retrieved from a cache rather than its source is transparent to users (though they may notice that the resource loads faster than expected). In certain cases, however, the user may need to be informed that a resource came from a cache and not its original source. This is especially true when a cached item may be stale; in which case, the client should warn the user that the information might be out-of-date.

> **向用户传达缓存状态（Communication of Cache Status to the User）**：在大多数情况下，项目是从缓存而非源头检索的这一事实对用户来说是透明的（尽管用户可能会注意到资源加载速度比预期的快）。然而，在某些情况下，可能需要告知用户资源来自缓存而不是原始源头。当缓存的项目可能已经陈旧时尤其如此；在这种情况下，客户端应当警告用户该信息可能已过时。

Header Caching Caching in HTTP is complicated by the fact that it can occur in multiple places, and some HTTP headers are treated differently than others. HTTP headers are divided into two general categories: end-to-end headers that are intended to accompany a resource all the way to its ultimate recipient, and hop-by-hop headers that are used only for a particular communication between two devices (by the client, server, or intermediary device). End-to-end headers must be stored with a cached resource. Hop-by-hop headers have meaning only for a particular transfer and are not cached.

> **标头缓存（Header Caching）**：HTTP 中的缓存因可能发生在多个位置且某些 HTTP 标头的处理方式与其他标头不同而变得复杂。HTTP 标头分为两大类：端到端标头（end-to-end headers），旨在伴随资源一直到达其最终接收者；以及逐跳标头（hop-by-hop headers），仅用于两个设备之间（客户端、服务器或中介设备）的某次特定通信。端到端标头必须与缓存的资源一起存储；而逐跳标头仅对特定的传输有意义，不会被缓存。

Impact of Resource Updates Some HTTP methods (discussed in Chapter 81) will automatically cause cache entries to become invalidated, because they inherently cause a change to the underlying resource. For example, if a user performs a PUT on a resource that was previously retrieved using GET, any cached copies of that resource should be automatically invalidated to prevent the old version from being supplied from the cache.

> **资源更新的影响（Impact of Resource Updates）**：某些 HTTP 方法（在第 81 章中讨论）会自动导致缓存条目失效，因为它们本身会引起底层资源的改变。例如，如果用户对先前使用 GET 检索过的资源执行 PUT 操作，则该资源的任何缓存副本都应自动失效，以防止缓存继续提供旧版本。

Privacy Concerns In the case of shared caches (such as might exist in a proxy), there are potential privacy issues. In most cases, having User A’s cached resource be made available to User B is advantageous, but we must be careful not to cache any items that might be specific to User A, which User B should not see.

> **隐私问题（Privacy Concerns）**：在共享缓存（例如代理服务器上的缓存）的情况下，存在潜在的隐私问题。在大多数情况下，让用户 B 能够使用用户 A 的缓存资源是有利的，但我们必须小心不要缓存任何可能仅针对用户 A、而不应被用户 B 看到的内容。

## HTTP Proxy Servers and Proxying / HTTP 代理服务器与代理机制

In my overview of the HTTP operational model in Chapter 80, I described how HTTP was designed to support not just communication between a client and server, but also the inclusion of intermediaries that may sit in the communication path between them. One of the most important types of intermediary is a device called a proxy server, or more simply, just a proxy.

> 在第 80 章概述 HTTP 操作模型时，我曾描述过 HTTP 不仅旨在支持客户端与服务器之间的通信，还支持在它们之间的通信路径中纳入中介设备。最重要的中介设备类型之一称为代理服务器（proxy server），或者更简单地称为代理（proxy）。

A proxy is a middleman that acts as both a client and a server. It accepts requests from a client as if it were a server, then forwards those requests (possibly modifying them) to the real server, which sees the proxy as a client. The server responds back to the proxy, which forwards the reply back to the client. Proxies can be either transparent, meaning that they do not modify requests and responses, or nontransparent, if they do modify messages in order to provide a particular service.

> 代理是一个同时充当客户端和服务器的中间人。它像服务器一样接受来自客户端的请求，然后将这些请求（可能经过修改）转发给真正的服务器，而在服务器看来，代理就是一个客户端。服务器将响应发回给代理，代理再将答复转发回客户端。代理可以是透明的（transparent），即它不修改请求和响应；也可以是非透明的（nontransparent），即为了提供特定服务而修改消息。

> **[Note / 说明]** The term transparent proxy can also be used to refer to a proxy that is interposed automatically between a client and server—such as an organization-wide firewall—as opposed to one that a user manually configures.
>
> “透明代理”这一术语也可以用来指自动置于客户端和服务器之间的代理——例如全组织范围的防火墙——而不是由用户手动配置的代理。

### Benefits of Proxies / 代理的优势

Since proxies have the ability to fully process all client requests and server responses, they can be extremely useful in a number of circumstances. They can be used to implement or enhance many important capabilities, such as the following:

> 由于代理能够完整地处理所有客户端请求和服务器响应，因此在许多情况下都非常有用。它们可用于实现或增强许多重要功能，例如：

Security Proxies can be set up to examine both outgoing requests and incoming responses, to address various security concerns. For example, filtering can be set up to prevent users from requesting objectionable content or to screen out harmful replies, such as files containing hidden viruses.

> **安全（Security）**：可以设置代理来检查出站请求和入站响应，以解决各种安全问题。例如，可以设置过滤机制来阻止用户请求不良内容，或者筛除有害的响应（如包含隐藏病毒的文件）。

Caching As you saw earlier, it can be advantageous to set up a shared cache that is implemented on an intermediary, so resources requested by one client can be made available to another. This can be done within a proxy server.

> **缓存（Caching）**：如前所述，在中介设备上设置共享缓存很有优势，这样一个客户端请求的资源就可以提供给另一个客户端使用。这可以在代理服务器内部实现。

Performance In some circumstances, using a proxy server can significantly improve performance, particularly by reducing latency.

> **性能（Performance）**：在某些情况下，使用代理服务器可以显著提高性能，尤其是通过降低延迟。

An excellent example of how a proxy server can improve performance is how proxying is used by my own satellite Internet connection. Due to the distance from the Earth to the satellite, it takes more than 500 milliseconds for a round-trip request/response cycle between my PC and my Internet server provider (ISP). If I loaded a web page containing images, I would need to wait 500+ milliseconds to get the HTML page, and then my browser would need to generate new requests for each graphical element, meaning another 500+ millisecond delay for each. Instead, my ISP has a proxy server to which I send my requests for web pages. The proxy server looks through the HTML of these pages and automatically requests any elements such as graphics for me. It then sends them straight back to my machine, thus drastically reducing the time required to display a full web page.

> 我自己的卫星互联网连接使用代理的方式，就是代理服务器如何提高性能的一个绝佳例子。由于地球到卫星之间的距离，我的 PC 与我的互联网服务提供商（ISP）之间完成一次往返请求/响应周期需要超过 500 毫秒。如果我加载一个包含图像的网页，就需要等待 500 多毫秒来获取 HTML 页面，然后我的浏览器还需要为每个图形元素生成新的请求，这意味着每个元素都要再等待 500 多毫秒的延迟。相反，我的 ISP 部署了一台代理服务器，我把网页请求发送给它。代理服务器会扫描这些页面的 HTML，并自动替我请求图形等元素，然后直接将它们发回我的机器，从而大幅缩短了显示完整网页所需的时间。

> **[Key Concept / 核心概念]** One of the most important types of intermediary devices in HTTP is a proxy server, which acts as a middleman between the client and server, handling both requests and responses. A proxy server may transport messages unchanged or may modify them to implement certain features and capabilities. Proxies are often used to increase the security and/or performance of Web access.
>
> HTTP 中最重要的中介设备类型之一是代理服务器，它作为客户端和服务器之间的中间人，处理请求和响应。代理服务器可以原封不动地传输消息，也可以对其进行修改以实现某些特性和能力。代理通常用于提高 Web 访问的安全性和/或性能。

### Comparing Proxies and Caches / 代理与缓存的比较

Proxying and caching are concepts that have a number of similarities, especially in terms of the impact that they have on basic HTTP operation. Like caching, proxying has become more important in recent years, and it also complicates HTTP in a number of ways. The HTTP/1.1 standard includes a number of specific features to support proxies, and it also addresses a number of concerns related to proxying.

> 代理和缓存是两个有许多相似之处的概念，尤其是在它们对 HTTP 基本操作产生的影响方面。与缓存一样，代理在近年来变得越来越重要，同时也在许多方面使 HTTP 变得复杂。HTTP/1.1 标准包含了多项专门支持代理的特性，也解决了一些与代理相关的问题。

The fact that both proxying and caching represent ways in which basic HTTP client/server communication is changed, combined with the ability of proxies to perform caching, sometimes leads people to think caches and proxies are the same, which is not true. A proxy is a separate element that resides in the HTTP request/response chain. Caches can be implemented within any device in that chain, including a proxy.

> 代理和缓存都改变了基本的 HTTP 客户端/服务器通信方式，再加上代理本身具备执行缓存的能力，有时会让人们误以为缓存和代理是同一个东西，但事实并非如此。代理是位于 HTTP 请求/响应链中的一个独立元素；而缓存可以在该链中的任何设备（包括代理）内部实现。

Another key way that caches and proxies differ is that caches are used automatically when they are enabled, but proxies are not. To use a proxy, client software must be told to use the proxy and supplied with its IP address or domain name. The client then sends all requests to the proxy, rather than to the actual server that the user specifies.

> 缓存和代理的另一个关键区别在于，缓存在启用后会自动使用，而代理不会。要使用代理，必须明确告知客户端软件使用代理并提供其 IP 地址或域名。随后，客户端会将所有请求发送给代理，而不是用户指定的实际服务器。

> **[Note / 说明]** Most of my explanations here have focused on hardware proxy servers, but proxies are also commonly implemented as software in a client device. A software proxy performs the same tasks of processing requests and responses. A software proxy is much cheaper to implement than a hardware proxy, but it cannot be shared by many devices.
>
> 我在这里的大多数解释都集中在硬件代理服务器上，但代理也通常作为软件实现在客户端设备中。软件代理执行相同的处理请求和响应的任务。软件代理的实现成本比硬件代理低得多，但它不能被多台设备共享。

### Important Proxying Issues / 重要的代理问题

As with caching, issues arise when proxies are used in HTTP. The following are some of the more important ones. (For much more information about proxying, refer to RFC 2616).

> 与缓存一样，在 HTTP 中使用代理也会出现一些问题。以下是其中比较重要的几个（有关代理的更多信息，请参阅 RFC 2616）。

Capability Inconsistencies Issues arise when a client and server don’t use the same version of HTTP or don’t support the same features. For example, some servers may not support all of the methods that a client may try to use. This becomes more complex when a proxy enters the picture. Of particular concern is the situation where a client and server may agree on a particular feature that the proxy does not. The proxy must make sure that it passes along headers or other elements that it may not comprehend.

> **能力不一致（Capability Inconsistencies）**：当客户端和服务器未使用相同版本的 HTTP 或不支持相同特性时，就会出现问题。例如，某些服务器可能不支持客户端尝试使用的所有方法。当代理介入后，情况会变得更加复杂。尤其需要关注的是客户端和服务器可能就某项特性达成一致，而代理却不支持该特性的情况。代理必须确保原样转发它可能无法理解的标头或其他元素。

Authentication Requirements The use of proxy servers often introduces new authentication or security requirements. In addition to authenticating with an end server, the proxy may specify that the client needs to present separate authentication credentials to it as well. This is done using the HTTP Proxy-Authorization and Proxy-Authenticate headers, as discussed in the next section in this chapter.

> **身份验证要求（Authentication Requirements）**：使用代理服务器往往会引入新的身份验证或安全要求。除了向最终服务器进行身份验证外，代理还可能要求客户端向其提供单独的身份验证凭据。这通过使用 HTTP 的 Proxy-Authorization 和 Proxy-Authenticate 标头来实现，本章下一节将对此进行讨论。

Caching Interaction Not only do both caching and proxying both complicate HTTP, they can complicate each other. Many of the issues in handling caching—such as header caching, expiration, and validation—become more complex when proxies are involved. Some of the Cache-Control general header directives are specific to proxying. Another issue is that the use of proxying and caching together can lead to distortions in the apparent number of times that a web resource is accessed. This is important in situations where web pages are supported by advertising, based on the number of times the page is accessed. In some cases, special codes called cache busters are placed in URLs to force pages not to be stored in shared caches.

> **缓存交互（Caching Interaction）**：缓存和代理不仅各自使 HTTP 变得复杂，它们还会彼此加剧复杂性。当涉及代理时，处理缓存的许多问题（如标头缓存、过期和验证）都会变得更加复杂。部分 Cache-Control 通用标头指令专门针对代理。另一个问题是，同时使用代理和缓存会导致 Web 资源表面上的访问次数失真。对于依靠页面访问次数来支撑广告收入的网页来说，这一点非常重要。在某些情况下，URL 中会加入称为“缓存破坏者”（cache busters）的特殊代码，以强制页面不被存储在共享缓存中。

Encodings Content encodings (discussed in Chapter 83) are applied end-to-end and so should not be affected by proxies. Transfer encoding is done hop-by-hop, soa proxy may use different encodings in handling different transfers of a single request or response.

> **编码（Encodings）**：内容编码（第 83 章讨论）是端到端应用的，因此不应受到代理的影响。传输编码则是逐跳进行的，因此代理在处理同一个请求或响应的不同传输跳时，可能会使用不同的编码。

Tracing Proxy Handling It is useful in some circumstances, especially when multiple proxies may be in the request/response chain, to be able to trace which proxies have processed a particular message. To this end, HTTP/1.1 requires that each proxy that handles a message identify itself in the Via header.

> **跟踪代理处理（Tracing Proxy Handling）**：在某些情况下，尤其是当请求/响应链中可能存在多个代理时，能够跟踪哪些代理处理过某条特定消息是非常有用的。为此，HTTP/1.1 要求每个处理消息的代理都在 Via 标头中标识自己。

## HTTP Security and Privacy / HTTP 安全与隐私

Many TCP/IP protocols lack security measures, largely because they were developed when security wasn’t a big concern. As the Internet has developed, security has become extremely important, however. In the case of the Web, the issue is even more important due to the significance of the changes that have occurred in the content of HTTP messages since the protocol was first developed.

> 许多 TCP/IP 协议缺乏安全措施，这主要是因为它们开发于安全尚不是大问题的年代。然而，随着互联网的发展，安全性变得极其重要。对于 Web 而言，由于自 HTTP 协议最初开发以来消息内容发生了重大变化，这个问题显得更为关键。

HTTP has become the vehicle for transporting any and every kind of information, including a large amount of personal data. HTTP was initially designed to carry academic documents such as memos about research projects. Today, an HTTP message is more likely to carry someone’s mortgage application, credit card number, or medical details. Thus, not only does HTTP have the usual security issues such as preventing unauthorized access, but it also needs to deal with privacy concerns.

> HTTP 已成为传输各种信息的载体，其中包括大量个人数据。HTTP 最初是为传输学术文档（如研究项目备忘录）而设计的。而如今，一条 HTTP 消息更有可能携带某人的抵押贷款申请、信用卡号或医疗详情。因此，HTTP 不仅面临防止未经授权访问等常规安全问题，还必须应对隐私方面的挑战。

### HTTP Authentication Methods / HTTP 身份验证方法

The main HTTP/1.1 standard, RFC 2616, does not deal extensively with security matters. These are addressed in detail instead in the companion document, RFC 2617, which explains the two methods of HTTP authentication:

> HTTP/1.1 的主标准 RFC 2616 并未深入涉及安全问题。这些问题在配套文档 RFC 2617 中得到了详细阐述，该文档解释了 HTTP 身份验证的两种方法：

Basic Authentication This is a conventional user name/password type of authentication. When a client sends a request to a server that requires authentication to access a resource, the server sends a response to the client’s initial request that contains a WWW-Authenticate header. The client then sends a new request containing the Authorization header, which carries a base64-encoded user name and password combination. Basic authentication is not considered strong security because it sends credentials unencrypted, which means that they can be intercepted.

> **基本身份验证（Basic Authentication）**：这是一种传统的用户名/密码类型的身份验证。当客户端向需要身份验证才能访问资源的服务器发送请求时，服务器会针对客户端的初始请求返回一个包含 WWW-Authenticate 标头的响应。随后，客户端发送一个包含 Authorization 标头的新请求，其中携带经过 Base64 编码的用户名和密码组合。基本身份验证并不被视为强安全性方案，因为它以未加密的方式发送凭据，这意味着凭据可能会被截获。

Digest Authentication Digest authentication uses the same headers as basic authentication, but employs more sophisticated techniques, including encryption, that protect against a malicious person snooping credentials information. Digest authentication is not considered as strong as public key encryption, but it is a lot better than basic authentication. It’s also a lot more complicated. The full details ofhow it works are in RFC 2617.

> **摘要身份验证（Digest Authentication）**：摘要身份验证使用与基本身份验证相同的标头，但采用了更复杂的技术（包括加密），以防止恶意人员窥探凭据信息。摘要身份验证虽然不像公钥加密那样强大，但比基本身份验证安全得多。它也复杂得多。有关其工作原理的完整细节请参阅 RFC 2617。

### Security and Privacy Concerns and Issues / 安全与隐私方面的关注点与问题

Both RFC 2616 and 2617 address some of the specific security concerns and threats that can potentially affect HTTP clients and servers. These include actions such as spoofing, counterfeit servers, replay attacks, and much more. One concern addressed is the potential for man-in-the-middle attacks, where an attacker interposes between the client and server. Since proxies are inherently middlemen, they represent a security concern in this area. The same authentication methods used for servers can also be applied to authentication with proxies. In this case, the Proxy-Authenticate and Proxy-Authorization headers are used instead of WWW-Authenticate and Authorization headers.

> RFC 2616 和 2617 都讨论了一些可能影响 HTTP 客户端和服务器的具体安全隐患与威胁，包括欺骗、伪造服务器、重放攻击等。其中一个重点关注点是中间人攻击（man-in-the-middle attacks）的可能性，即攻击者插入到客户端和服务器之间。由于代理本质上就是中间人，因此它们在这一领域构成了一定的安全隐患。用于服务器的相同身份验证方法也可应用于与代理的身份验证；在这种情况下，使用 Proxy-Authenticate 和 Proxy-Authorization 标头代替 WWW-Authenticate 和 Authorization 标头。

The HTTP standards also discuss a number of privacy issues. The following are particularly worthy of examining.

> HTTP 标准还讨论了一些隐私问题。以下几点尤其值得审视。

Sensitive Information Handling The HTTP protocol can carry any type of information, and it does not inherently protect the privacy of data in HTTP message entities. To ensure the privacy of sensitive information, other techniques must be used (as described in the next section).

> **敏感信息处理（Sensitive Information Handling）**：HTTP 协议可以携带任何类型的信息，但它本身并不保护 HTTP 消息实体中数据的隐私。为了确保敏感信息的隐私性，必须使用其他技术（如下一节所述）。

Information in URLs One issue that sometimes arises in HTTP is that poorly designed websites may inadvertently encode private information into URLs. These URLs may be recorded in web logs, where they could fall into the hands of people who could abuse them. An example of this is a website that submits a user name and password to a server by encoding them as parameters of a GET request such as this: GET http://www.somesite.com/login?name=xxx&password=yyy. The POST method should be used instead for this sort of functionality, because it transmits its data in the body of the message instead of putting it into the URL.

> **URL 中的信息（Information in URLs）**：HTTP 中有时会出现的一个问题是，设计不当的网站可能会无意中将私人信息编码到 URL 中。这些 URL 可能会被记录在 Web 日志中，进而落入可能滥用它们的人手中。一个例子是某网站通过将用户名和密码编码为 GET 请求的参数来提交给服务器，例如：`GET http://www.somesite.com/login?name=xxx&password=yyy`。对于这类功能，应该改用 POST 方法，因为它在消息正文中传输数据，而不是将其放入 URL 中。

Information in Accept Headers While this may seem strange at first, it is possible that private information about the user could be transmitted through the use of certain Accept headers used for content negotiation. For example, some users might not want others to know what languages they speak, so they may be concerned about who looks at the Accept-Language header.

> **Accept 标头中的信息（Information in Accept Headers）**：虽然初听起来可能有些奇怪，但用户的私人信息确实有可能通过用于内容协商的某些 Accept 标头被传输出去。例如，有些用户可能不希望别人知道自己会说什么语言，因此可能会担心谁查看了 Accept-Language 标头。

Information in Referer Headers The Referer (yes, that’s how it’s spelled; see my note in Chapter 82) request header is a double-edged sword. It can be very useful to those who operate websites because it lets them see the sources of links to their resources. At the same time, it can be abused by those who might employ it to study users’ Web-access patterns. There are also potential privacy issues that the HTTP standard raises. For example, a user might not want the name of a private document that references a public web page to be transmitted in a Referer header.

> **Referer 标头中的信息（Information in Referer Headers）**：Referer（是的，就是这样拼写的；见我在第 82 章中的说明）请求标头是一把双刃剑。对于网站运营者而言它非常有用，因为它能让他们看到指向其资源的链接来源。但与此同时，它也可能被那些试图研究用户 Web 访问模式的人滥用。HTTP 标准也提出了一些潜在的隐私问题，例如，用户可能不希望引用某个公开网页的私有文档名称通过 Referer 标头被传输出去。

### Methods for Ensuring Privacy in HTTP / 确保 HTTP 隐私的方法

As mentioned earlier, HTTP does not include any mechanism to protect the privacy of transmitted documents or messages. There are two different methods by which this is normally accomplished:

> 如前所述，HTTP 本身不包含任何用于保护所传输文档或消息隐私的机制。通常通过以下两种不同方法来实现这一点：

Encryption The simplest way is to encrypt the resource on the server and supply valid decryption keys only to authorized users. Even if the entire message is intercepted, the entity itself will still be secured. The level of protection here depends on the quality of the encryption.

> **加密（Encryption）**：最简单的方法是在服务器上加密资源，并且仅向授权用户提供有效的解密密钥。即使整个消息被截获，实体本身仍然是安全的。这里的保护级别取决于加密的质量。

Secure Sockets Layer (SSL) Another more common method is to use a protocol designed specifically to ensure the privacy of HTTP transactions. The one often used today is called Secure Sockets Layer (SSL). Servers employ SSL to protect sensitive resources, such as those associated with financial transactions. They are accessed by using the URL scheme https rather than http in a web browser that supports the protocol. SSL was originally developed by Netscape and is now widely used across theWeb.

> **安全套接层（SSL，Secure Sockets Layer）**：另一种更常见的方法是使用专门为确保 HTTP 事务隐私而设计的协议。如今最常使用的是安全套接层（SSL）。服务器采用 SSL 来保护敏感资源，例如与金融交易相关的资源。在支持该协议的 Web 浏览器中，这些资源通过 URL 方案 `https` 而非 `http` 进行访问。SSL 最初由 Netscape 开发，如今已在整个 Web 上广泛使用。

## HTTP State Management Using Cookies / 使用 Cookie 进行 HTTP 状态管理

Even though modern HTTP has a lot of capabilities and features, it is still, at its heart, a simple request/reply protocol. One of the unfortunate problems that results from this is that HTTP is entirely stateless. This means that each time a server receives a request from a client, it processes the request, sends a response, and then forgets about the request. The next request from the client is treated as independent of any previous ones.

> 尽管现代 HTTP 拥有许多能力和特性，但它在核心上仍然是一个简单的请求/应答协议。由此带来的一个令人遗憾的问题是，HTTP 完全是无状态的。这意味着服务器每次收到客户端的请求时，会处理该请求、发送响应，然后就忘记这个请求。来自该客户端的下一个请求会被视为与先前的任何请求完全独立。

> **[Note / 说明]** The persistent connection feature of HTTP/1.1 (described in Chapter 80) does not change the stateless nature of the protocol. Even though multiple requests and responses can be sent on a single Transmission Control Protocol (TCP) connection, they are still not treated as being related in any way.
>
> HTTP/1.1 的持久连接特性（见第 80 章）并不会改变该协议的无状态本质。即使可以在单个传输控制协议（TCP）连接上发送多个请求和响应，它们在任何意义上仍不会被视为彼此相关。

So why is HTTP being stateless a problem? Isn’t this what we would expect of a protocol designed to allow a client to quickly and efficiently retrieve resources from a server? Well, this is, yet again, another place where HTTP’s behavior was well suited to its original intended uses but not to how the Web is used today. Sure, if all we want to do is to say, “Hey server, please give me that file over there,” then the server doesn’t need to care about whether or not it may have previously provided that client with any other files in the past. This is how HTTP was originally intended to be used.

> 那么，为什么 HTTP 无状态会成为问题呢？对于一个旨在让客户端快速高效地从服务器检索资源的协议来说，这不正是我们所期望的吗？嗯，这再一次说明了 HTTP 的行为非常适合它最初的预期用途，却不适合当今 Web 的使用方式。诚然，如果我们只想说“嘿，服务器，请把那边的那个文件给我”，那么服务器就不需要关心过去是否曾经向该客户端提供过其他文件。这正是 HTTP 最初的预期用途。

Today, the Web is much more than a simple resource-retrieval protocol. If you go to an online store, you want to be able to select a number of items to put into a “shopping cart” and have the store’s server remember them. You might also want to participate in a discussion forum, which requires you to provide a user name and password in order to post a message. Ideally, the server should let you log in once, and then remember who you are so you can post many messages, without needing to enter your login information each and every time. (I have used forums where the latter is required—it gets old very quickly, believe me.)

> 如今，Web 远不止是一个简单的资源检索协议。如果你去一家网店购物，你会希望能够选择多件商品放入“购物车”，并让商店的服务器记住它们。你可能还想参与一个讨论论坛，这需要你提供用户名和密码才能发帖。理想情况下，服务器应该让你登录一次，然后记住你是谁，这样你就可以连续发布多条消息，而不必每次都重新输入登录信息。（我曾用过每次都要重新登录的论坛——相信我，那很快就会让人厌烦。）

For these and other interactive applications, the stateless nature of HTTP is a serious problem. The solution was the addition of a new technology called state management, which allows the state of a client session with a server to be maintained across a series of HTTP transactions. Initially developed by Netscape, this technique was later made a formal Internet standard in RFC 2109, later revised in RFC 2965, “HTTP State Management Mechanism.” This feature is actually not part of HTTP; it is an optional element, but one that has been implemented in most web browsers due to its usefulness.

> 对于这些以及其他交互式应用来说，HTTP 的无状态特性是一个严重的问题。解决方案是引入一种名为状态管理（state management）的新技术，它允许在一系列 HTTP 事务中维护客户端与服务器之间的会话状态。该技术最初由 Netscape 开发，后来在 RFC 2109 中成为正式的互联网标准，之后又在 RFC 2965《HTTP 状态管理机制》（*HTTP State Management Mechanism*）中进行了修订。这一特性实际上并不是 HTTP 本身的一部分；它是一个可选元素，但由于非常实用，绝大多数 Web 浏览器都实现了它。

The idea behind state management is very simple. When a server implements a function that requires state to be maintained across a set of transactions, it sends a small amount of data called a cookie to the web client. The cookie contains important information relevant to the particular web application, such as a customer name, items in a shopping cart, or a user name and password. The client stores the information in the cookie, and then uses it in subsequent requests to the server that set the cookie. The server can then update the cookie based on the information in the new request and send it back to the client. In this manner, state information can be maintained indefinitely, allowing the client and server to have a memory that persists over a period of time.

> 状态管理背后的思想非常简单。当服务器实现需要在一组事务之间维护状态的功能时，它会向 Web 客户端发送一小段称为 cookie 的数据。Cookie 包含与特定 Web 应用相关的重要信息，例如客户姓名、购物车中的商品或用户名和密码。客户端将信息存储在 cookie 中，然后在后续向设置该 cookie 的服务器发出的请求中使用它。服务器随后可以根据新请求中的信息更新该 cookie，并将其发送回客户端。通过这种方式，状态信息可以无限期地维护下去，使客户端和服务器能够在一段时间内保留持续的记忆。

> **[Note / 说明]** Cookie may seem like an odd term, but it is used in a few contexts to refer to a small piece of significant data. Another example is found in the Boot Protocol (BOOTP) and Dynamic Host Configuration Protocol (DHCP) message format. Today, most knowledgeable web users would blink at you if you mentioned the “HTTP state management mechanism,” but they usually know what cookies are.
>
> “Cookie”这个词听起来可能有些奇怪，但它在多个上下文中都被用来指代一小块重要的数据。另一个例子见于引导协议（BOOTP）和动态主机配置协议（DHCP）的消息格式。如今，如果你提起“HTTP 状态管理机制”，大多数懂行的 Web 用户可能会对你一脸茫然，但他们通常都知道 cookie 是什么。

### Issues with Cookies / Cookie 的问题

Cookies sound like a great idea, right? Cookies are absolutely essential for many of the applications that make the Web the powerhouse it is today. Online shopping and discussion forums are just two of the many interactive applications that benefit from cookies. Most of the time, cookies are used for these sorts of useful and benign purposes. Unfortunately, some people have turned cookies to the “dark side” by finding ways to abuse them. There can even be potential problems with cookies when there is no nefarious intent. For this reason, cookies are rather controversial.

> Cookie 听起来是个很棒的主意，对吧？对于许多让 Web 成为如今如此强大平台的应用来说，cookie 绝对是必不可少的。在线购物和讨论论坛只是众多受益于 cookie 的交互式应用中的两个。大多数时候，cookie 都被用于这类有益且善意的用途。不幸的是，有些人通过寻找滥用 cookie 的方式，将其引向了“黑暗面”。即便没有任何恶意意图，cookie 也可能存在潜在问题。正因如此，cookie 相当具有争议性。

Here are some of the issues with cookies:

> 以下是 cookie 存在的一些问题：

Transmission of Sensitive Information Suppose you use an online banking system. You log in to the server, which then stores your user name and password (which controls access to your account) in a cookie. If the application is not implemented carefully, the message containing that cookie could be intercepted, giving someone access to your account. Even if it is not intercepted, someone knowledgeable who gained access to your computer could retrieve the information from the file where cookies are stored.

> **敏感信息的传输（Transmission of Sensitive Information）**：假设你使用一个网上银行系统。你登录服务器后，服务器将你的用户名和密码（它们控制着对你账户的访问权限）存储在 cookie 中。如果该应用实现得不够谨慎，包含该 cookie 的消息可能会被截获，从而让他人获得对你账户的访问权。即使没有被截获，任何懂行且能接触到你计算机的人也可能从存储 cookie 的文件中提取这些信息。

Undesirable Use of Cookies In theory, cookies should be a help to the user, not a hindrance. However, any server can set a cookie for any reason. In some cases, a server could set a cookie for the purpose of tracking the websites that a user visits, which some people consider a violation of their privacy. Since some web browsers do not inform the user when a cookie is being set, the user may not even be aware that this is happening.

> **Cookie 的不良使用（Undesirable Use of Cookies）**：理论上，cookie 应该帮助用户，而不是成为用户的阻碍。然而，任何服务器都可以出于任何理由设置 cookie。在某些情况下，服务器可能会设置 cookie 来跟踪用户访问的网站，有些人认为这是对他们隐私的侵犯。由于某些 Web 浏览器在设置 cookie 时不会通知用户，用户甚至可能没有意识到这种情况正在发生。

Third-Party or Unintentional Cookies While most people think of cookies as being set in the context of a resource they specifically request, a cookie may be set by any server to which a request is sent, whether the user realizes it or not. Suppose you send a request to http://www.myfavoritesite.com/index.htm, and that page contains a reference to a tiny image that is on the server http://www.bigbrotherishere.com. Thesecond site can set a cookie on your machine even though you never intended tovisit it. This is called a third-party cookie.

> **第三方或非预期的 Cookie（Third-Party or Unintentional Cookies）**：虽然大多数人认为 cookie 是在他们明确请求的资源上下文中设置的，但无论用户是否意识到，任何收到请求的服务器都可以设置 cookie。假设你向 `http://www.myfavoritesite.com/index.htm` 发送请求，而该页面包含一个指向服务器 `http://www.bigbrotherishere.com` 上某张小图片的引用。第二个网站就可以在你的机器上设置一个 cookie，尽管你从未打算访问它。这被称为第三方 cookie。

> **[Key Concept / 核心概念]** HTTP is an inherently stateless protocol, because a server treats each request from a client independently, forgetting about all prior requests. This characteristic of HTTP is not an issue for most routine uses of the Web, but is a problem for interactive applications such as online shopping where the server needs to keep track of a user’s information over time. To support these applications, most HTTP implementations include an optional feature called state management. When enabled, a server sends to a client a small amount of information called a cookie, which is stored on the client machine. The data in the cookie is returned to the server with each subsequent request, allowing the server to update it and send it back to the client again. Cookies thus enable servers to remember user data between requests. However, they are controversial, because of certain potential privacy and security concerns related to their use.
>
> HTTP 本质上是一种无状态协议，因为服务器独立地处理来自客户端的每个请求，并忘记所有先前的请求。HTTP 的这一特性对于 Web 的大多数常规用途来说不是问题，但对于在线购物等需要服务器随时间推移持续跟踪用户信息的交互式应用来说却是个问题。为了支持这些应用，大多数 HTTP 实现都包含一个名为状态管理的可选特性。启用后，服务器会向客户端发送一小段称为 cookie 的信息，并将其存储在客户端机器上。Cookie 中的数据会随着每次后续请求返回给服务器，从而使服务器能够更新它并再次发回给客户端。因此，cookie 使服务器能够在各次请求之间记住用户数据。然而，由于与其使用相关的某些潜在隐私和安全问题，cookie 也备受争议。

### Managing Cookie Use / 管理 Cookie 的使用

The RFCs describing the cookie state management technique deal extensively with these and other issues, but there is no clear-cut resolution to these concerns. Like most security and privacy matters, the most important determinant of how significant potential cookie abuse may be is your own personal comfort level. Millions of people browse the Web every day letting any and all sites set whatever cookies they want and never have a problem. Others consider cookies an offensive idea and disable all cookies, which eliminates the privacy concerns but can cause problems with useful applications like interactive websites. As usual, the best approach is usually something in the middle, where you choose when and how you will allow cookies to be set.

> 描述 cookie 状态管理技术的 RFC 文档大量讨论了这些及其他问题，但对于这些担忧并没有明确的解决方案。与大多数安全和隐私问题一样，决定潜在 cookie 滥用有多严重的最重要因素是你个人的接受程度。每天有数百万人浏览 Web，允许任何和所有网站随意设置 cookie，也从未遇到问题。另一些人则认为 cookie 令人反感并禁用所有 cookie，这消除了隐私担忧，但可能会导致交互式网站等有用应用出现问题。像往常一样，最佳方法通常采取折中方案，即由你自行选择何时以及如何允许设置 cookie。

The degree to which cookie control is possible depends greatly on the quality and feature set of your web client software. Many browsers do not provide a great deal of control in how and when cookies are set; others are much better in this regard. Some browsers allow cookies to be disabled, but come with them turned onby default. Since many people are not even aware of the issues associated with cookies, they do not realize when cookies are being sent. Most notable in this regard is the popular Microsoft Internet Explorer, which normally comes set by default to accept all cookies without complaint or even comment.

> 能够控制 cookie 的程度在很大程度上取决于你的 Web 客户端软件的质量和功能集。许多浏览器对如何以及何时设置 cookie 没有提供太多控制；而其他浏览器在这方面则做得好得多。有些浏览器允许禁用 cookie，但默认情况下是开启的。由于许多人甚至不知道与 cookie 相关的问题，他们并不会意识到 cookie 何时被发送。在这方面最著名的是流行的 Microsoft Internet Explorer，它通常默认设置为接受所有 cookie，既不抱怨也不作任何提示。

Internet Explorer does allow you to disable cookies, but you must do it yourself. It also allows you to differentiate between first-party and third-party cookies, but again, you must turn on this feature. Other browsers have more sophisticated settings, which will let you dictate conditions under which cookies may be set and others when they may not. Some browser will even let you allow certain websites to send cookies while prohibiting them from others. Better browsers will also let you visually inspect cookies, and selectively clear the ones you do not want on your machine.

> Internet Explorer 确实允许你禁用 cookie，但你必须自行操作。它还允许你区分第一方 cookie 和第三方 cookie，但同样，你必须手动开启此功能。其他浏览器则拥有更精细的设置，可以让你指定在哪些条件下允许设置 cookie，在哪些条件下不允许。某些浏览器甚至允许你许可特定网站发送 cookie，同时禁止其他网站这样做。更出色的浏览器还会让你直观地查看 cookie，并有选择地清除你不想保留在机器上的 cookie。

Third-party cookies can be used by online advertising companies and others to track the sites that a Web user visits. For this reason, they are considered by many people to fall into the general category of undesirable software called spyware. There are numerous tools that will allow you to identify and remove tracking cookies from your computer; many are available free on the Web.

> 第三方 cookie 可能被在线广告公司和其他机构用于跟踪 Web 用户访问的网站。因此，许多人认为它们属于被称为间谍软件（spyware）的不需要的软件大类。网上有许多工具（其中不少是免费的）可以让你识别并删除计算机上的跟踪 cookie。
