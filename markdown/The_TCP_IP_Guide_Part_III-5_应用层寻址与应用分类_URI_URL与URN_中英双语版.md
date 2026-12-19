# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第五部分：TCP/IP 应用层寻址与应用分类（URI、URL 与 URN）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-5: TCP/IP Application Layer Addressing and Application Categories — Chapters 70–71 (pp. 1212–1241)

## Table of Contents / 目录

- [Part III-5: TCP/IP Application Layer Addressing and Application Categories / 第 III-5 部分：TCP/IP 应用层寻址与应用类别](#part-iii-5-tcpip-application-layer-addressing-and-application-categories-第-iii-5-部分tcpip-应用层寻址与应用类别)
- [Chapter 70: TCP/IP Application Layer Addressing: Uniform Resource Identifiers, Locators, and Names (URIs, URLs, and URNs) / 第 70 章：TCP/IP 应用层寻址：统一资源标识符、定位符和名称（URI、URL 和 URN）](#chapter-70-tcpip-application-layer-addressing-uniform-resource-identifiers-locators-and-names-uris-urls-and-urns-第-70-章tcpip-应用层寻址统一资源标识符定位符和名称uriurl-和-urn)
  - [URI Overview and Standards / URI 概述与标准](#uri-overview-and-standards-uri-概述与标准)
    - [URI Categories: URLs and URNs / URI 类别：URL 与 URN](#uri-categories-urls-and-urns-uri-类别url-与-urn)
    - [URI Standards / URI 标准](#uri-standards-uri-标准)
  - [URL General Syntax / URL 通用语法](#url-general-syntax-url-通用语法)
    - [Common Internet Scheme Syntax / 通用因特网方案语法](#common-internet-scheme-syntax-通用因特网方案语法)
    - [Omission of URL Syntax Elements / URL 语法元素的省略](#omission-of-url-syntax-elements-url-语法元素的省略)
    - [URL Fragments / URL 片段](#url-fragments-url-片段)
    - [Unsafe Characters and Special Encodings / 不安全字符与特殊编码](#unsafe-characters-and-special-encodings-不安全字符与特殊编码)
  - [URL Schemes and Scheme-Specific Syntaxes / URL 方案与特定于方案的语法](#url-schemes-and-scheme-specific-syntaxes-url-方案与特定于方案的语法)
    - [World Wide Web/Hypertext Transfer Protocol Syntax (http) / 万维网/超文本传输协议语法（http）](#world-wide-webhypertext-transfer-protocol-syntax-http-万维网超文本传输协议语法http)
    - [File Transfer Protocol Syntax (ftp) / 文件传输协议语法（ftp）](#file-transfer-protocol-syntax-ftp-文件传输协议语法ftp)
    - [Electronic Mail Syntax (mailto) / 电子邮件语法（mailto）](#electronic-mail-syntax-mailto-电子邮件语法mailto)
    - [Gopher Protocol Syntax (gopher) / Gopher 协议语法（gopher）](#gopher-protocol-syntax-gopher-gopher-协议语法gopher)
    - [Network News/Usenet Syntax (news) / 网络新闻/Usenet 语法（news）](#network-newsusenet-syntax-news-网络新闻usenet-语法news)
    - [Network News Transfer Protocol Syntax (nttp) / 网络新闻传输协议语法（nntp）](#network-news-transfer-protocol-syntax-nttp-网络新闻传输协议语法nntp)
    - [Telnet Syntax (telnet) / Telnet 语法（telnet）](#telnet-syntax-telnet-telnet-语法telnet)
    - [Local File Syntax (file) / 本地文件语法（file）](#local-file-syntax-file-本地文件语法file)
    - [Special Syntax Rules / 特殊语法规则](#special-syntax-rules-特殊语法规则)
  - [URL Relative Syntax and Base URLs / URL 相对语法与基 URL](#url-relative-syntax-and-base-urls-url-相对语法与基-url)
    - [Interpretation Rules for Relative URLs / 相对 URL 的解释规则](#interpretation-rules-for-relative-urls-相对-url-的解释规则)
    - [Practical Interpretation of Relative URLs / 相对 URL 的实际解释](#practical-interpretation-of-relative-urls-相对-url-的实际解释)
  - [URL Length and Complexity Issues / URL 长度与复杂性问题](#url-length-and-complexity-issues-url-长度与复杂性问题)
    - [URL Wrapping and Delimiting / URL 换行与定界](#url-wrapping-and-delimiting-url-换行与定界)
    - [Explicit URL Delimiting and Redirectors / 显式 URL 定界与重定向服务](#explicit-url-delimiting-and-redirectors-显式-url-定界与重定向服务)
    - [URL Abbreviation / URL 简写](#url-abbreviation-url-简写)
  - [URL Obscuration, Obfuscation, and General Trickery / URL 遮蔽、混淆与常见伎俩](#url-obscuration-obfuscation-and-general-trickery-url-遮蔽混淆与常见伎俩)
  - [URNs / URN](#urns-urn)
    - [The Problem with URLs / URL 的问题](#the-problem-with-urls-url-的问题)
    - [Overview of URNs / URN 概述](#overview-of-urns-urn-概述)
    - [URN Namespaces and Syntax / URN 命名空间与语法](#urn-namespaces-and-syntax-urn-命名空间与语法)
    - [URN Resolution and Implementation Difficulties / URN 解析与实现难点](#urn-resolution-and-implementation-difficulties-urn-解析与实现难点)
- [Chapter 71: File and Message Transfer Overview and Application Categories / 第 71 章：文件与消息传输概述及应用类别](#chapter-71-file-and-message-transfer-overview-and-application-categories-第-71-章文件与消息传输概述及应用类别)
  - [File Concepts / 文件概念](#file-concepts-文件概念)
  - [Application Categories / 应用类别](#application-categories-应用类别)
    - [General File Transfer Applications / 通用文件传输应用](#general-file-transfer-applications-通用文件传输应用)
    - [Message Transfer Applications / 消息传输应用](#message-transfer-applications-消息传输应用)
      - [Electronic Mail (Email) / 电子邮件（Email）](#electronic-mail-email-电子邮件email)
      - [Network News (Usenet) / 网络新闻（Usenet）](#network-news-usenet-网络新闻usenet)
      - [Hypertext (World Wide Web) / 超文本（万维网）](#hypertext-world-wide-web-超文本万维网)
  - [The Merging of File and Message Transfer Methods / 文件传输与消息传输方法的融合](#the-merging-of-file-and-message-transfer-methods-文件传输与消息传输方法的融合)

### List of Figures / 插图目录

- Figure 70-1: Example of a Uniform Resource Locator (URL) / 图 70-1：统一资源定位符（URL）示例

---
# Part III-5: TCP/IP Application Layer Addressing and Application Categories / 第 III-5 部分：TCP/IP 应用层寻址与应用类别

The TCP/IP protocol suite is the foundation of modern internetworking, and for this reason, has been used as the primary platform for the development and implementation of networking applications. Over the past few decades, as the global TCP/IP Internet has grown, hundreds of new applications have been created. These programs support a myriad of different tasks and functions, ranging from implementing essential business tasks to providing pure entertainment. Users may be in the same room or on different continents.

> TCP/IP 协议族是现代互联网的基础，也正因如此，它一直被用作开发和实现网络应用程序的主要平台。在过去的几十年里，随着全球 TCP/IP 因特网的发展，数百种新的应用程序应运而生。这些程序支持无数不同的任务和功能，从执行核心业务任务到提供纯粹的娱乐应有尽有。用户可能身处同一房间，也可能远隔重洋、分处不同大洲。

Of the many TCP/IP applications, a small number are widely considered to be key applications of TCP/IP. Most have been around for a very long time—in some cases, longer than even the modern Internet Protocol (IP) itself. Many of these protocols deal specifically with the sending of information that has been arranged into discrete units called files or messages. For this reason, one of the most important groups of TCP/IP applications is the one that describes the basic mechanisms for moving these files between internetworked devices: file and message transfer applications.

> 在众多的 TCP/IP 应用程序中，有少数被广泛认为是 TCP/IP 的核心应用。其中大多数已经存在了很长时间——在有些情况下，甚至比现代网际协议（IP）本身的历史还要悠久。这些协议中的许多协议专门处理已组织成称为“文件”或“消息”的离散单元的信息发送。因此，TCP/IP 应用程序中最重要的类别之一，就是描述在互联设备之间移动这些文件的基本机制的类别：文件和消息传输应用程序。

The rest of this book deals with the most common definitive TCP/IP applications and application layer protocols. Before describing the applications themselves, however, I need to lay some groundwork related to application protocols as a whole. To that end, this part contains two chapters. In the first, I explain the universal system set up for TCP/IP applications to use for addressing Internet resources: Uniform Resource Identifiers (URIs), which include Uniform Resource Locators (URLs) and Uniform Resource Names (URNs). In the second chapter, I provide an overview of file and message transfer applications, including a description of the differences between them.

> 本书其余部分将介绍最常见、最具代表性的 TCP/IP 应用程序和应用层协议。然而，在描述这些应用程序本身之前，我需要围绕整个应用层协议奠定一些基础。为此，本部分包含两章内容。在第一章中，我将解释为 TCP/IP 应用程序建立的用于寻址因特网资源的通用系统：统一资源标识符（URI），其中包括统一资源定位符（URL）和统一资源名称（URN）。在第二章中，我将概述文件和消息传输应用程序，并说明它们之间的区别。

# Chapter 70: TCP/IP Application Layer Addressing: Uniform Resource Identifiers, Locators, and Names (URIs, URLs, and URNs) / 第 70 章：TCP/IP 应用层寻址：统一资源标识符、定位符和名称（URI、URL 和 URN）

The Internet consists of millions of interconnected servers, each of which is capable of providing useful information to Internet users who request it. The more information a network has, the richer it is, but the more difficult it becomes to locate. In order to use information, we need to be able to find it, and that requires, at a minimum, that we employ some means for labeling each file or object.

> 因特网由数百万台相互连接的服务器组成，每台服务器都能够向提出请求的因特网用户提供有用的信息。网络中的信息越多，内容就越丰富，但定位起来也就越困难。为了使用信息，我们必须能够找到它，而这至少要求我们采用某种方法来标记每个文件或对象。

For this purpose, TCP/IP has defined a system of Uniform Resource Identifiers (URIs) that can be used both on the Internet and on private TCP/IP networks. Each URI uniquely specifies how a client can locate a particular resource and access it so it can be used. URIs are subdivided into Uniform Resource Locators (URLs) and Uniform Resource Names (URNs), which serve a similar purpose but work in different ways.

> 为此，TCP/IP 定义了一套统一资源标识符（URI）系统，既可用于因特网，也可用于私有 TCP/IP 网络。每个 URI 都唯一地指定了客户端如何定位特定资源并访问它以便使用。URI 细分为统一资源定位符（URL）和统一资源名称（URN），二者的目的相似，但工作方式不同。

In this chapter, I describe the system of addressing used on the Internet to identify files, objects, and resources. I begin with an overview, which introduces the concept of URIs and explains the differences between URIs, URLs, and URNs. I then provide a detailed explanation of URLs and how they are used. This includes an overview of the general syntax used for URLs, a description of the URL schemes used for the most common applications, a discussion of relative URLs and how they work, and a comprehensive look at real-world issues associated with URLs, including the intentional obfuscation games being played by some unscrupulous people. Finally, I discuss URNs, including how they solve a major problem with URLs and the impediments to their use.

> 在本章中，我将描述因特网上用于标识文件、对象和资源的寻址系统。首先是一个概述，介绍 URI 的概念并解释 URI、URL 和 URN 之间的区别。接着我将详细解释 URL 及其使用方法，包括 URL 通用语法概述、最常见应用程序所使用的 URL 方案说明、相对 URL 及其工作原理的讨论，以及与 URL 相关的现实世界问题的全面剖析，包括一些不法分子故意玩弄的混淆花招。最后，我将讨论 URN，包括它们如何解决 URL 的一个主要问题以及其应用所面临的障碍。

## URI Overview and Standards / URI 概述与标准

If you’ve been working your way up the OSI Reference Model layers in reading this book, you might have expected that you would be done with addressing by this point. After all, we have already discussed MAC addresses at layer 2, IP addresses at layer 3, and mechanisms for converting between them (see Chapters 13 and 14). We even have ports and sockets that provide transport layer addressing capabilities to let each device run multiple software applications (see Chapter 43). Given all this, the idea of application layer addressing may seem a bit strange, and I am aware that using the term to refer to the subject of this chapter may be a bit unorthodox. The concept isn’t really as odd as it might seem at first, however. It’s true that with an IP address and a port number, we can theoretically access any resource on a TCP/IP internetwork; the problem is finding it.

> 如果你一直按照 OSI 参考模型的层次自下而上阅读本书，那么读到这里时，你可能会以为寻址相关的内容已经讲完了。毕竟，我们已经讨论了第 2 层的 MAC 地址、第 3 层的 IP 地址以及两者之间的转换机制（参见第 13 章和第 14 章）。我们甚至还有提供传输层寻址能力的端口和套接字，使每台设备能够运行多个软件应用程序（参见第 43 章）。既然如此，应用层寻址的想法似乎有点奇怪，我也意识到用这个术语来指代本章的主题可能有些非正统。然而，这个概念其实并不像乍看之下那么古怪。诚然，借助 IP 地址和端口号，我们理论上可以访问 TCP/IP 互联网络上的任何资源；但问题在于如何找到它。

Application layer addressing is not something that is required by the computer software. It is something that makes it easier for humans to identify and locate resources. This is very much the same rationale that is used to justify the creation of name systems, such as the Domain Name System (DNS; see Part III-1). DNS is a form of high-level addressing that allows names to be used instead of IP addresses. It is helpful to people, who find it easier to understand www.intel.com than 198.175.96.33.

> 应用层寻址并不是计算机软件所必需的，它是为了让人更容易标识和定位资源。这与建立命名系统（例如域名系统，即 DNS；参见第 III-1 部分）的理由如出一辙。DNS 是一种高级寻址形式，它允许使用名称代替 IP 地址。这对人们很有帮助，因为相较于 198.175.96.33，人们更容易理解 www.intel.com。

The idea behind a comprehensive application layer addressing scheme is to extend to the next level what DNS has already accomplished. DNS names provide essential high-level abstract addressing, but only of whole devices (whether real or virtual). These names can be used as the basis for a more complete labeling scheme that points not just to a site or device, but to a specific file, object, or other resource. In TCP/IP, these labels are called Uniform Resource Identifiers (URIs).

> 全面的应用层寻址方案背后的理念，是将 DNS 已经取得的成果提升到下一个层次。DNS 名称提供了必要的高级抽象寻址，但仅针对整个设备（无论是物理设备还是虚拟设备）。这些名称可以作为更完整标记方案的基础，不仅指向某个站点或设备，还指向特定的文件、对象或其他资源。在 TCP/IP 中，这些标记称为统一资源标识符（URI）。

URIs were one of the key technologies developed as part of the World Wide Web (WWW), and they are still most often associated with the Web and the protocol that implements it, the Hypertext Transfer Protocol (HTTP; see Part III-8). You have likely used URIs thousands of times in the past; whenever you enter something like http://www.myfavoritewebsite.com into a web browser, you are using a URI.

> URI 是作为万维网（WWW）一部分而开发的关键技术之一，至今它仍然最常与 Web 以及实现 Web 的协议——超文本传输协议（HTTP；参见第 III-8 部分）联系在一起。你过去可能已经使用过数千次 URI；每当你在网页浏览器中输入类似 http://www.myfavoritewebsite.com 的内容时，你就是在用一个 URI。

The reason why URIs are so important to the Web is that they combine into one string all of the information necessary to refer to a resource. This compactness of expression is essential to the entire concept of hypertext resource linking. If we want to be able to have an object in one document point to another, we need to have a simple way of describing that object without requiring a whole set of instructions. URIs allow us to do exactly that.

> URI 对 Web 如此重要的原因在于，它们将引用某个资源所需的全部信息组合成了一个字符串。这种表达的紧凑性对于整个超文本资源链接概念至关重要。如果我们希望能够让一个文档中的对象指向另一个对象，就需要一种简单的方法来描述该对象，而无需一整套复杂的指令。URI 恰好让我们能够做到这一点。

In fact, URIs are so associated with the Web that they are usually described as being part of Web technology specifically. They are not, however, unique to the Web, which is why this chapter is separate from the discussion of WWW and HTTP.

> 事实上，URI 与 Web 的联系如此紧密，以至于它们通常被专门描述为 Web 技术的一部分。然而，它们并非 Web 所独有，这也是为什么本章与 WWW 和 HTTP 的讨论分开安排的原因。

### URI Categories: URLs and URNs / URI 类别：URL 与 URN

URIs are a general-purpose method for referring to many kinds of TCP/IP resources. They are currently divided into two primary categories based on how they describe a resource:

> URI 是一种用于引用多种 TCP/IP 资源的通用方法。根据它们描述资源的方式，目前主要分为两大类：

**Uniform Resource Locators (URLs)** A URL is a URI that refers to a resource through the combination of a protocol or access mechanism and a specific resource location. A URL begins with the name of the protocol to be used for accessing the resource, and then contains sufficient information to point to how it can be obtained.

> **统一资源定位符（URL）**：URL 是一种通过结合协议（或访问机制）与特定资源位置来引用资源的 URI。URL 以用于访问资源的协议名称开头，然后包含足以指明如何获取该资源的信息。

**Uniform Resource Names (URNs)** A URN is a URI that provides a way of uniquely naming a resource without specifying an access protocol or mechanism, and without specifying a particular location.

> **统一资源名称（URN）**：URN 是一种提供唯一命名资源的方法的 URI，它不指定访问协议或机制，也不指定特定位置。

The difference between a URL and a URN is that the former is much more specific and oriented around how to access a resource, while the latter is more abstract and designed more to identify what the resource is than describe how to get it.

> URL 和 URN 之间的区别在于，前者更加具体，侧重于如何访问资源；而后者更加抽象，更多地旨在标识资源“是什么”，而不是描述“如何获取它”。

Giving someone a URL is like giving them directions to find a book, as follows: “Take the train to Albuquerque, then Bus #11 to 41 Albert Street, a red brick house owned by Joanne Johnson. The book you want is the third from the right on the bottom of the bookshelf on the second floor.”

> 给别人一个 URL 就像给他指路去找一本书，如下所示：“乘火车到阿尔伯克基，然后坐 11 路公交车到阿尔伯特街 41 号，那是乔安妮·约翰逊的红砖房子。你要找的那本书在二楼书架最底层从右数第三本。”

A URN is more like referring to a book using its International Standard Book Number (ISBN); it uniquely identifies the book, regardless of where the book may be located, and doesn't tell you how to access it. (In fact, ISBNs are one of the identification systems used with URNs, as you will see in the section about URNs at the end of this chapter.)

> 而 URN 更像是用国际标准书号（ISBN）来指代一本书；无论这本书位于何处，ISBN 都能唯一地标识它，并且不会告诉你如何去获取它。（事实上，ISBN 正是与 URN 配合使用的标识系统之一，在本章末尾关于 URN 的一节中你会看到这一点。）

While URLs and URNs are theoretical peers, in practice, URLs are used far more often than URNs. In fact, URLs are so dominant that most people have never even heard of URIs or URNs. The reason is that even though the example of how to find a book suggests that URNs are more natural than URLs, URLs are easier to use in practice. URLs provide the information needed to access a resource, and without being able to access a resource, simply knowing how to identify it is of limited value. URNs are an attractive concept because they identify a resource without tying it to a specific access mechanism or location. However, the implementation of URNs requires some means of tying the permanent identifier of a resource to where it is at any given moment, which is not a simple task. For this reason, URNs and the methods for using them have been in development for a number of years, while URLs have been in active use all that time.

> 尽管在理论上 URL 和 URN 处于同等地位，但在实践中，URL 的使用频率远远高于 URN。事实上，URL 占据着如此绝对的主导地位，以至于大多数人甚至从未听说过 URI 或 URN。原因在于，虽然找书的例子表明 URN 比 URL 更自然，但 URL 在实践中使用起来更容易。URL 提供了访问资源所需的信息，如果无法访问资源，仅仅知道如何标识它价值有限。URN 是一个很有吸引力的概念，因为它可以在不绑定特定访问机制或位置的情况下标识资源。然而，URN 的实现需要某种方法将资源的永久标识符与它在任何给定时刻所处的位置关联起来，这并非易事。因此，URN 及其使用方法已经开发了很多年，而 URL 在此期间一直处于活跃使用状态。

> **[Key Concept / 核心概念]** Some sort of mechanism is needed on any internetwork to allow resources such as files, directories, and programs to be identified and accessed. In TCP/IP, Uniform Resource Identifiers (URIs) are used for this sort of “application layer addressing.” The two types of URIs are Uniform Resource Locators (URLs), which specify how to access an object using a combination of an access method and location, and Uniform Resource Names (URNs), which identify an object by name but do not indicate how to access it.
>
> 在任何互联网络上，都需要某种机制来标识和访问诸如文件、目录和程序之类的资源。在 TCP/IP 中，统一资源标识符（URI）被用于这种“应用层寻址”。URI 的两种类型分别是：统一资源定位符（URL），它通过访问方法和位置的组合来指定如何访问对象；以及统一资源名称（URN），它通过名称标识对象，但不指明如何访问该对象。

While URLs began with the Web and most URLs are still used with HTTP, they can and do refer to resources that are accessed using many other protocols, such as the File Transfer Protocol (FTP) and Telnet. The compactness of URIs makes them very powerful for such uses. With a URL, we can use one string to tell a program to retrieve a file using FTP. This replaces the complete FTP process of starting an FTP client, establishing a session, logging in, and issuing commands.

> 虽然 URL 起源于 Web，而且大多数 URL 仍与 HTTP 配合使用，但它们也可以并且确实引用了许多其他协议（如文件传输协议 FTP 和 Telnet）所访问的资源。URI 的紧凑性使其在这类用途中非常强大。借助 URL，我们可以用一个字符串告诉程序使用 FTP 检索文件。这取代了启动 FTP 客户端、建立会话、登录和发出命令这一整套 FTP 流程。

### URI Standards / URI 标准

A number of Internet standards published in the 1990s describe the syntax and basic use of URIs, URLs, and URNs. The first was RFC 1630, “Universal Resource Identifiers in WWW,” which was published in 1994 and is still a good overview of the topic. In December 1994, a pair of documents, RFCs 1737 and 1738, provided more specific information about URNs and URLs, respectively. RFC 1808 describes how to define and use relative URLs. RFC 2141 provides more information about the URN syntax.

> 20 世纪 90 年代发布的多项因特网标准描述了 URI、URL 和 URN 的语法和基本用法。第一个是 1994 年发布的 RFC 1630《万维网中的通用资源标识符》（Universal Resource Identifiers in WWW），至今它仍是该主题的一份很好的概述。1994 年 12 月，一对文档 RFC 1737 和 RFC 1738 分别提供了关于 URN 和 URL 的更具体信息。RFC 1808 描述了如何定义和使用相对 URL。RFC 2141 提供了关于 URN 语法的更多信息。

RFC 2396, “Uniform Resource Identifiers (URI): Generic Syntax,” was published in August 1998 to revise and replace some of the information in many of the previous RFCs just mentioned. It is probably the definitive standard on URIs at the present time, although RFCs continue to be published discussing issues related to URIs. This is especially true of URNs, which as I noted earlier, are still in active development.

> 1998 年 8 月发布的 RFC 2396《统一资源标识符（URI）：通用语法》（Uniform Resource Identifiers (URI): Generic Syntax）修订并取代了上述许多先前 RFC 中的部分信息。尽管仍有讨论 URI 相关问题的新 RFC 不断发布，但目前它可能是关于 URI 的权威标准。对于 URN 尤其如此，正如我前面提到的，它仍在积极开发中。

The base documents such as RFC 2396 describe how URLs can be specified for a number of common protocols (called schemes in URL-speak, as we will see when we look at URLs more closely). To provide flexibility, a mechanism was also defined to allow new URL schemes to be registered. This is described in RFC 2717, “Registration Procedures for URL Scheme Names,” and RFC 2718, “Guidelines for new URL Schemes.” There are also a few RFCs that describe specific URL schemes for different protocols, including RFCs 2192 (IMAP), 2224 (NFS), 2368 (email), and 2384 (POP).

> 诸如 RFC 2396 之类的基础文档描述了如何为多种常见协议指定 URL（用 URL 术语来说称为“方案”，即 scheme，稍后我们更深入地查看 URL 时就会看到）。为了提供灵活性，还定义了一种允许注册新 URL 方案的机制。RFC 2717《URL 方案名称注册规程》（Registration Procedures for URL Scheme Names）和 RFC 2718《新 URL 方案指南》（Guidelines for new URL Schemes）对此进行了描述。此外，还有少数 RFC 描述了针对不同协议的特定 URL 方案，包括 RFC 2192（IMAP）、2224（NFS）、2368（电子邮件）和 2384（POP）。

## URL General Syntax / URL 通用语法

URLs are text strings that allow a resource such as a file or other object to be labeled based on its location on an internetwork and the primary method or protocol by which it may be accessed. URLs have become the most common type of URI used for application layer addressing in TCP/IP because of their simplicity.

> URL 是一种文本字符串，它允许根据文件或其他对象等资源在互联网络上的位置以及访问它的主要方法或协议来对其进行标记。由于其简单性，URL 已成为 TCP/IP 应用层寻址中最常用的 URI 类型。

URLs consist of two components that identify how to access a resource on a TCP/IP internetwork: the location of the resource and the method to be used to access it. These two pieces of information, taken together, allow a user with the appropriate software to obtain, read, or otherwise work with many different kinds of resources, such as files, objects, programs, and much more.

> URL 由两个组件组成，用于标识如何访问 TCP/IP 互联网络上的资源：资源的位置以及用于访问它的方法。这两条信息合在一起，使拥有相应软件的用户能够获取、读取或以其他方式处理多种不同类型的资源，例如文件、对象、程序等等。

The most general form of syntax for a URL contains only two elements, which correspond to the two pieces of information just described: `<scheme>:<scheme-specific-part>`. The term scheme refers to a type of access method, which describes the way that the resource is to be used. It usually refers to either an application protocol, such as http or ftp, or a resource type, such as file. A scheme name must contain only letters, plus signs (+), periods (.), and hyphens (-). In practice, scheme names usually contain only letters. Schemes are case-insensitive but usually expressed in lowercase.

> URL 最通用的语法形式仅包含两个元素，分别对应刚刚描述的两条信息：`<scheme>:<scheme-specific-part>`。术语“方案”（scheme）指的是一种访问方法类型，它描述了资源的使用方式。它通常指应用层协议（如 http 或 ftp）或资源类型（如 file）。方案名称只能包含字母、加号（+）、句点（.）和连字符（-）。在实践中，方案名称通常只包含字母。方案不区分大小写，但通常用小写表示。

The rest of the URL after the scheme (and the required colon separator) is scheme-specific. This is necessary because various protocols and access methods require different types and quantities of information to identify a particular resource. When a URL is read, the scheme name tells the program parsing it how to interpret the syntax of the rest of the URL.

> 在方案（以及必需的冒号分隔符）之后，URL 的其余部分是特定于方案的。这是必要的，因为不同的协议和访问方法需要不同类型和数量的信息来标识特定资源。当读取一个 URL 时，方案名称会告诉解析它的程序如何解释该 URL 其余部分的语法。

### Common Internet Scheme Syntax / 通用因特网方案语法

In theory, each scheme may use a completely different syntax for the `<scheme-specific-part>` of a URL. However, many of these schemes share a common syntax for this part, by virtue of the similarities in how they refer to internetwork devices and resources on those devices. For example, both HTTP and FTP are used to point to specific TCP/IP devices using a DNS name or IP address, and then access resources stored in a hierarchical directory structure. It makes sense that their URLs would be at least somewhat similar.

> 理论上，每个方案都可以为 URL 的 `<scheme-specific-part>` 使用完全不同的语法。然而，由于它们在引用互联网络设备及这些设备上的资源的方式上存在相似性，许多方案在这一部分共享一种通用语法。例如，HTTP 和 FTP 都使用 DNS 名称或 IP 地址来指向特定的 TCP/IP 设备，然后访问存储在层次目录结构中的资源。因此，它们的 URL 至少在某种程度上相似是合情合理的。

> **[Key Concept / 核心概念]** URLs are the most widely used type of URI. In its most basic form, a URL consists of two elements: a scheme that defines the protocol or other mechanism for accessing the resource, and a scheme-specific part that contains information that identifies the specific resource and indicates how it should be used. Some schemes use a common syntax for their scheme-specific parts; others use a syntax unique to the scheme.
>
> URL 是使用最广泛的 URI 类型。在最基本的形式中，URL 由两个元素组成：定义用于访问资源的协议或其他机制的方案（scheme），以及包含标识特定资源并指明应如何使用它的信息的特定于方案部分（scheme-specific part）。有些方案在其特定于方案部分使用通用语法；其他方案则使用该方案独有的语法。

The most general form of this common Internet scheme syntax is as follows:

> 这种通用因特网方案语法的最一般形式如下：

`<scheme>://<user>:<password>@<host>:<port>/<url-path>;<params>?<query>#<fragment>`

The syntax elements are as follows:

> 各语法元素说明如下：

- **`<scheme>`** The URL scheme, which refers to a type of access method.

> **`<scheme>`**：URL 方案，指的是一种访问方法类型。

- **`<user>` and `<password>`** Authentication information for schemes requiring a login, in the form of a user name and password.

> **`<user>` 和 `<password>`**：对于需要登录的方案，以用户名和密码形式提供的身份验证信息。

- **`<host>`** An Internet host, usually specified either as a fully qualified DNS domain name or an IP address in dotted decimal notation.

> **`<host>`**：因特网主机，通常指定为完全限定 DNS 域名或点分十进制表示的 IP 地址。

- **`<port>`** A Transmission Control Protocol (TCP) or User Datagram Protocol (UDP) port number to use when invoking the protocol appropriate to the scheme.

> **`<port>`**：调用与方案相对应的协议时要使用的传输控制协议（TCP）或用户数据报协议（UDP）端口号。

- **`<url-path>`** A resource location path. This is usually a full directory path expressing the sequence of directories to be traversed from the root directory to the place where the resource is located, and then the resource’s name. For example, if on a device there is a directory called project1 and within it a subdirectory called memos containing a text file called June11th-minutes.txt, the URL path project1/memos/June11th-minutes.txt would refer to that resource. Note that the slash before the `<url-path>` is required, and while it is technically not considered part of the path, it serves the purpose of acting like the slash denoting the root directory in many file systems. Also, the `<url-path>` may end in a slash, which means that the path refers specifically to a directory. However, this is often not required, as the server will treat the URL as a directory reference by context when needed. A path may also refer to a virtual file, program, or another type of resource.

> **`<url-path>`**：资源位置路径。这通常是一个完整的目录路径，表示从根目录遍历到资源所在位置的目录序列，然后是资源名称。例如，如果某台设备上有一个名为 project1 的目录，其中包含一个名为 memos 的子目录，子目录中有一个名为 June11th-minutes.txt 的文本文件，那么 URL 路径 project1/memos/June11th-minutes.txt 就指向该资源。请注意，`<url-path>` 前面的斜杠是必需的；虽然在技术上它不被视为路径的一部分，但它的作用类似于许多文件系统中表示根目录的斜杠。此外，`<url-path>` 可以以斜杠结尾，这表示该路径专门指向一个目录。然而，这通常不是必需的，因为服务器在需要时会根据上下文将该 URL 视为目录引用。路径也可以指向虚拟文件、程序或其他类型的资源。

- **`<params>`** Scheme-specific parameters included to control how the scheme is used to access the resource. Each parameter is generally of the form `<parameter>=<value>`, with each parameter specification separated from the next using a semicolon.

> **`<params>`**：用于控制如何使用该方案访问资源的特定于方案的参数。每个参数通常采用 `<parameter>=<value>` 的形式，各个参数规范之间用分号分隔。

- **`<query>`** An optional query or other information to be passed to the server when the resource is accessed.

> **`<query>`**：访问资源时传递给服务器的可选查询或其他信息。

- **`<fragment>`** Identifies a particular place within a resource that the user of the URL is interested in.

> **`<fragment>`**：标识 URL 用户感兴趣的资源内的特定位置。

Figure 70-1 illustrates this common syntax and its elements using an example of an HTTP URL.

> 图 70-1 使用一个 HTTP URL 示例展示了这种通用语法及其元素。

![Figure 70-1: Example of a Uniform Resource Locator (URL) / 图 70-1：统一资源定位符（URL）示例](images/fig_70_1.png)

*Figure 70-1: Example of a Uniform Resource Locator (URL) This diagram shows a sample URL that includes almost all of the possible elements in the general scheme syntax, each of them highlighted using shaded boxes. This URL identifies a Web (HTTP) resource that must be accessed using a particular password at the site www.mysite.org using port 8080. The resource in this case is a PHP program in the site’s cgi-bin directory that causes a particular page of photographs to be displayed. The `<fragment>` specifier will cause the picture Reception07 on the retrieved page of wedding photos to be displayed to the user.*

> *图 70-1：统一资源定位符（URL）示例。该图展示了一个包含通用方案语法中几乎所有可能元素的示例 URL，每个元素均使用阴影框突出显示。此 URL 标识了一个必须使用特定密码、通过端口 8080 在站点 www.mysite.org 上访问的 Web（HTTP）资源。在本例中，该资源是站点 cgi-bin 目录中的一个 PHP 程序，它会触发显示特定的一页照片。`<fragment>` 说明符将使检索到的婚礼照片页面上的图片 Reception07 显示给用户。*

### Omission of URL Syntax Elements / URL 语法元素的省略

The full URL syntax may seem very complicated, but bear in mind that this is a formal definition and shows all of the possible elements in a URL at once. Most schemes do not use every one of these elements, and furthermore, many of them are optional, even when they are valid in a particular scheme. For example, the `<login>` and `<password>` elements are officially supported for HTTP URLs, but they are very rarely used. Similarly, port numbers are often omitted, telling the client software to just use the default port number for the scheme. The “URL Schemes and Scheme-Specific Syntaxes” section of this chapter describes some of the most common URL schemes and the specific syntaxes used for them, including how and when these elements are employed.

> 完整的 URL 语法看起来可能非常复杂，但请记住，这是一个形式化定义，它一次性展示了 URL 中所有可能的元素。大多数方案并不会用到这些元素中的每一个，而且即使某些元素在特定方案中有效，其中许多也是可选的。例如，HTTP URL 正式支持 `<login>` 和 `<password>` 元素，但很少使用。同样，端口号也经常被省略，这告诉客户端软件直接使用该方案的默认端口号。本章的“URL 方案与特定于方案的语法”一节描述了一些最常见的 URL 方案及其使用的特定语法，包括这些元素的使用方式和时机。

Even though the richness of the URL syntax isn't often needed, it can be useful for supplying a wide variety of information in special cases. URLs are also very flexible in terms of how they may be expressed. For example, while a `<host>` element is usually a DNS name, it can also be an IP address expressed in many forms, including dotted decimal, regular decimal, hexadecimal, octal, and even a combination of these. Unfortunately, the lack of familiarity that most people have with some of these refinements has led to URLs being abused through deliberate obscuration, to get people to visit “resources” they would normally want to avoid. We’ll explore this later in this chapter, in the “URL Obscuration, Obfuscation, and General Trickery” section.

> 尽管 URL 语法的丰富性并不经常用到，但在特殊情况下它对于提供各种信息非常有用。URL 的表达方式也非常灵活。例如，虽然 `<host>` 元素通常是 DNS 名称，但它也可以是以多种形式表示的 IP 地址，包括点分十进制、常规十进制、十六进制、八进制，甚至是它们的组合。不幸的是，大多数人对这些细节不太熟悉，导致 URL 被通过故意混淆的方式滥用，诱骗人们访问他们通常会避开的“资源”。我们将在本章后面的“URL 遮蔽、混淆与常见伎俩”一节中探讨这一点。

### URL Fragments / URL 片段

It’s worth noting that, technically, a `<fragment>` element is not considered a formal part of the URL by the standards that describe resource naming. The reason is that it identifies only a portion of a resource, and it is not part of the information required to identify the resource itself. It is not sent to the server but retained by the client software, to guide it in how to display or use the resource. Some would make a valid argument, however, that this distinction is somewhat arbitrary. Consider, for example, that the scheme itself is also used only by the client, as is the host itself.

> 值得注意的是，从技术上讲，在描述资源命名的标准中，`<fragment>` 元素并不被视为 URL 的正式组成部分。原因在于它仅标识资源的一部分，而不是标识资源本身所需信息的一部分。它不会被发送到服务器，而是保留在客户端软件中，用于指导客户端如何显示或使用该资源。不过，有些人也会提出一个有道理的观点，即这种区分多少有些武断。例如，考虑一下方案本身也只被客户端使用，主机名本身也是如此。

The most common example of a URL fragment is specifying a particular bookmark to scroll to in displaying a web page. In practice, a fragment identifier is often treated as if it were part of a URL, since it is part of the string that specifies a URL.

> URL 片段最常见的例子是在显示网页时指定要滚动到的特定书签位置。在实践中，片段标识符通常被视为 URL 的一部分，因为它是指定 URL 的字符串的一部分。

### Unsafe Characters and Special Encodings / 不安全字符与特殊编码

URLs are normally expressed in the standard US ASCII character set, which is the default used by most TCP/IP application protocols. Certain characters in the set are called unsafe, because they have special meaning in different contexts, and including them in a URL would lead to ambiguity or problems in of how they should be interpreted. The space character is the classic unsafe character, because spaces are normally used to separate URLs, so including one in a URL would break the URL into pieces. Other characters are unsafe because they have special significance in a URL, such as the colon (:).

> URL 通常用标准 US ASCII 字符集表示，这是大多数 TCP/IP 应用层协议默认使用的字符集。该字符集中的某些字符被称为“不安全字符”，因为它们在不同上下文中具有特殊含义，将其包含在 URL 中会导致解释上的歧义或问题。空格字符是典型的不安全字符，因为空格通常用于分隔 URL，所以在 URL 中包含空格会把 URL 拆成几段。其他字符之所以不安全，是因为它们在 URL 中具有特殊意义，例如冒号（:）。

The safe characters in a URL are alphanumerics (A to Z, a to z, and 0 to 9) and the following special characters: the dollar sign ($), hyphen (-), underscore (_), period (.), plus sign (+), exclamation point (!), asterisk (*), apostrophe ('), left parenthesis ((), and right parenthesis ()). All other unsafe characters can be represented in a URL using an encoding scheme consisting of a percent sign (%) followed by the hexadecimal ASCII value of the character. The most common examples are given in Table 70-1.

> URL 中的安全字符包括字母和数字（A 至 Z、a 至 z 和 0 至 9）以及以下特殊字符：美元符号（$）、连字符（-）、下划线（_）、句点（.）、加号（+）、感叹号（!）、星号（*）、撇号（'）、左括号（(）和右括号（)）。所有其他不安全字符都可以在 URL 中使用一种编码方案来表示，该方案由百分号（%）后跟字符的十六进制 ASCII 值组成。表 70-1 列出了最常见的示例。

![Table 70-1: URL Special Character Encodings / 表 70-1：URL 特殊字符编码](images/table_70_1.png)

![Table 70-1 (continued): URL Special Character Encodings / 表 70-1（续）：URL 特殊字符编码](images/table_70_1_cont.png)

When these sequences are encountered, they are interpreted as the literal character they represent, without any significance. So, the URL http://www.myfavesite.com/are%20you%20there%3F points to a file called “are you there?” on www.myfavesite.com. The %20 codes prevent the spaces from breaking up the URL, and the 3F prevents the question mark in the filename from being interpreted as a special URL character.

> 当遇到这些序列时，它们会被解释为所代表的字面字符，而不带有任何特殊含义。因此，URL http://www.myfavesite.com/are%20you%20there%3F 指向 www.myfavesite.com 上一个名为“are you there?”的文件。%20 编码防止空格截断 URL，而 %3F 防止文件名中的问号被解释为 URL 特殊字符。

> **[Note / 说明]** Since the percent sign is used for this encoding mechanism, it itself is special. When it is encountered, the next values are interpreted as character encodings. So, to embed a literal percent sign, it must be encoded as %25.
>
> 由于百分号用于这种编码机制，它本身也是特殊字符。当遇到百分号时，随后的值会被解释为字符编码。因此，要嵌入一个字面意义上的百分号，必须将其编码为 %25。

Again, these encodings are sometimes abused for nefarious purposes, unfortunately, such as using them for regular ASCII characters to obscure URLs.

> 同样，不幸的是，这些编码有时会被滥用于不良目的，例如用它们来编码常规 ASCII 字符以混淆 URL。

## URL Schemes and Scheme-Specific Syntaxes / URL 方案与特定于方案的语法

As explained in the previous sections, URLs use a general syntax that describes the location and method for accessing a TCP/IP resource:

> 如前几节所述，URL 使用一种通用语法来描述访问 TCP/IP 资源的位置和方法：

`<scheme>://<user>:<password>@<host>:<port>/<urlpath>;<params>?<query>#<fragment>`

Each access method, called a scheme, has its own specific URL syntax, including the various pieces of information required by the method to identify a resource. RFC 1738 includes a description of the specific syntaxes used by several popular URL schemes. Others have been defined in subsequent RFCs using the procedure established for URL scheme registration.

> 每种称为“方案”（scheme）的访问方法都有自己特定的 URL 语法，包括该方法标识资源所需的各种信息。RFC 1738 描述了几种流行 URL 方案使用的特定语法。其他方案则在随后的 RFC 中通过为 URL 方案注册建立的程序进行定义。

Several of the URL schemes use the common Internet pattern shown in Figure 70-1 earlier in the chapter. Other schemes use entirely different (usually simpler) structures based on their needs.

> 有几种 URL 方案使用了本章前面图 70-1 所示的通用因特网模式。其他方案则根据自身需要采用完全不同（通常更简单）的结构。

The following sections describe the most common URL schemes and the scheme-specific syntaxes they use.

> 以下各节描述最常见的 URL 方案及其使用的特定于方案的语法。

### World Wide Web/Hypertext Transfer Protocol Syntax (http) / 万维网/超文本传输协议语法（http）

The Web potentially uses most of the elements of the common Internet scheme syntax, as follows:

> Web 可能会使用通用因特网方案语法中的大多数元素，如下所示：

`http://<user>:<password>@<host>:<port>/<url-path>?<query>#<bookmark>`

As discussed in the overview of resource identifiers, the Web is the primary application using URLs today. A URL can theoretically contain most of the common URL syntax elements, but in practice, most are omitted. Most URLs contain only a host and a path to a resource. The port number is usually omitted, implying that the default value of 80 should be used. The `<query>` construct is often used to pass arguments or information from the client to the web server.

> 正如资源标识符概述中所讨论的，Web 是当今使用 URL 的主要应用。理论上，一个 URL 可以包含大多数通用 URL 语法元素，但在实践中，大部分元素都被省略了。大多数 URL 只包含主机名和资源路径。端口号通常被省略，这意味着应使用默认值 80。`<query>` 结构通常用于将参数或信息从客户端传递给 Web 服务器。

I have provided full details on how Web URLs are used in Chapter 79.

> 我已在第 79 章中提供了有关如何使用 Web URL 的完整细节。

### File Transfer Protocol Syntax (ftp) / 文件传输协议语法（ftp）

The syntax for FTP URLs is:

> FTP URL 的语法为：

`ftp://<user>:<password>@<host>:<port>/<url-path>;type=<typecode>`

FTP (see Chapter 72) is an interactive command-based protocol, so it may seem odd to use a URL for FTP. However, one of the most common uses of FTP is to access and read a single file, and this is what an FTP URL allows a client to do, quickly and easily. The `<user>` and `<password>` elements are used for login and may be omitted for anonymous FTP access. The port number is usually omitted and defaults to the standard FTP control channel port, 21.

> FTP（参见第 72 章）是一种基于交互式命令的协议，因此为 FTP 使用 URL 似乎有些奇怪。然而，FTP 最常见的用途之一是访问和读取单个文件，而 FTP URL 正好允许客户端快速轻松地做到这一点。`<user>` 和 `<password>` 元素用于登录，对于匿名 FTP 访问可以省略。端口号通常被省略，默认为标准 FTP 控制通道端口 21。

The `<url-path>` is interpreted as a directory structure and filename. The appropriate CWD (change working directory) commands are issued to go to the specified directory, and then a RETR (retrieve) command is issued for the named file. The optional type parameter can be used to indicate the file type: a to specify an ASCII file retrieval or i for an image (binary) file. The type parameter is often omitted from the URL, with the correct mode being set automatically by the client based on the name of the file.

> `<url-path>` 被解释为目录结构和文件名。程序会发出相应的 CWD（更改工作目录）命令进入指定目录，然后针对指定文件发出 RETR（检索）命令。可选的 type 参数可用于指示文件类型：a 表示按 ASCII 文件检索，i 表示按图像（二进制）文件检索。URL 中通常会省略 type 参数，客户端会根据文件名自动设置正确的模式。

For example, consider this URL:

> 例如，考虑以下 URL：

`ftp://ftp.hardwarecompanyx.com/drivers/widgetdriver.zip`

This is equivalent to starting an FTP client, making an anonymous FTP connection to ftp.hardwarecompanyx.com, then changing to the drivers directory and retrieving the file widgetdriver.zip. The client will retrieve the file in binary mode because it is a compressed ZIP file.

> 这相当于启动一个 FTP 客户端，与 ftp.hardwarecompanyx.com 建立匿名 FTP 连接，然后切换到 drivers 目录并检索文件 widgetdriver.zip。由于它是一个压缩 ZIP 文件，客户端将以二进制模式检索该文件。

It is also possible to use an FTP URL to get a listing of the files within a particular directory. This allows users to navigate an FTP server's directory structure using URL links to find the file they want, and then retrieve it. This is done by specifying a directory name for the `<url-path>` and using the type parameter with a `<typecode>` of d to request a directory listing. Again, the type parameter is usually omitted, and the software figures out to send a LIST command to the server when a directory name is given in a URL.

> 也可以使用 FTP URL 获取特定目录中的文件列表。这允许用户使用 URL 链接浏览 FTP 服务器的目录结构以找到所需文件，然后将其检索下来。这是通过在 `<url-path>` 中指定目录名称，并将 type 参数的 `<typecode>` 设为 d 来请求目录列表实现的。同样，type 参数通常会被省略，当 URL 中给出目录名称时，软件会自动判断并向服务器发送 LIST 命令。

### Electronic Mail Syntax (mailto) / 电子邮件语法（mailto）

A special syntax is defined to allow a URL to represent the command to send mail to a user:

> 为允许 URL 表示向用户发送邮件的命令，定义了一种特殊语法：

`mailto:<email-address>`

The email address (see Chapter 75) is in standard Internet form: `<username>@<domainname>`. This is really an unusual type of URL because it does not really represent an object at all, though a person can be considered a type of resource. Note that optional parameters, such as the subject of the email, can also be included in a mailto URL. This facility is not often used, however.

> 电子邮件地址（参见第 75 章）采用标准因特网格式：`<username>@<domainname>`。这确实是一种与众不同的 URL 类型，因为它根本不真正代表一个对象，尽管人可以被视为一种资源。请注意，mailto URL 中也可以包含可选参数，例如电子邮件的主题。然而，这一功能并不常用。

### Gopher Protocol Syntax (gopher) / Gopher 协议语法（gopher）

The syntax for the Gopher protocol is similar to that of HTTP and FTP:

> Gopher 协议的语法与 HTTP 和 FTP 类似：

`gopher://<host>:<port>/<gopher-path>`

See Chapter 86 for more information about the Gopher protocol.

> 有关 Gopher 协议的更多信息，请参见第 86 章。

### Network News/Usenet Syntax (news) / 网络新闻/Usenet 语法（news）

Two syntaxes are defined for Usenet newsgroup access:

> 为 Usenet 新闻组访问定义了两种语法：

`news://<newsgroup-name>`
`news://<message-id>`

Both of these URLs are used to access a Usenet newsgroup (see Chapter 85) or a specific message, referenced by message ID. Like the mailto scheme, this is a special type of URL because it defines an access method but does not provide the detailed information to describe how to locate a newsgroup or message.

> 这两种 URL 都用于访问 Usenet 新闻组（参见第 85 章）或通过消息 ID 引用的特定消息。与 mailto 方案类似，这是一种特殊类型的 URL，因为它定义了一种访问方法，但没有提供描述如何定位新闻组或消息的详细信息。

By definition, the first form of this URL is interpreted as being local. So, for example, news://alt.food.sushi means, “Access the newsgroup alt.food.sushi on the local news server, using the default news protocol.” The default news protocol is normally the Network News Transfer Protocol (NNTP). The second URL form is global, because message IDs are unique on Usenet (or at least, they are supposed to be!).

> 根据定义，这种 URL 的第一种形式被解释为本地形式。因此，例如 news://alt.food.sushi 的意思是：“使用默认新闻协议访问本地新闻服务器上的新闻组 alt.food.sushi。”默认新闻协议通常是网络新闻传输协议（NNTP）。第二种 URL 形式是全局的，因为消息 ID 在 Usenet 上是唯一的（或者至少应该是唯一的！）。

### Network News Transfer Protocol Syntax (nttp) / 网络新闻传输协议语法（nntp）

The nntp form is a different URL type for news access:

> nntp 形式是用于新闻访问的另一种 URL 类型：

`nntp://<host>:<port>/<newsgroup-name>/<article-number>`

Unlike news, this URL form specifically requests the use of NNTP (see Chapter 85) and identifies a particular NNTP server. Then it tells the server which newsgroup to access and which article number within that newsgroup. Note that articles are numbered using a different sequence by each server, so this is still a local form of news addressing. The port number defaults to 119.

> 与 news 不同，这种 URL 形式明确请求使用 NNTP（参见第 85 章）并标识特定的 NNTP 服务器。然后它告诉服务器要访问哪个新闻组以及该新闻组中的哪篇文章编号。请注意，每台服务器都使用不同的序列为文章编号，因此这仍然是一种本地形式的新闻寻址。端口号默认为 119。

Even though the nntp form seems to provide a more complete resource specification, the news URL is more often used, because it is simpler. It’s easier just to set up the appropriate NNTP server in the client software once than to specify it each time, since clients usually use only one NNTP server.

> 尽管 nntp 形式似乎提供了更完整的资源规范，但 news URL 更常被使用，因为它更简单。由于客户端通常只使用一台 NNTP 服务器，在客户端软件中一次性设置好相应的 NNTP 服务器比每次都指定它要容易得多。

### Telnet Syntax (telnet) / Telnet 语法（telnet）

This syntax is used to open a Telnet connection to a server (see Chapter 87):

> 此语法用于打开到服务器的 Telnet 连接（参见第 87 章）：

`telnet://<user>:<password>@<host>:<port>`

In practice, the user name and password are often omitted, which causes the Telnet server to prompt for this information. Alternatively, the `<user>` can be supplied and the password left out (to prevent it being seen), and the server will prompt for just the password. The port number defaults to the standard port for Telnet, 23, and is also often omitted.

> 在实践中，用户名和密码通常被省略，这将导致 Telnet 服务器提示输入这些信息。或者，也可以提供 `<user>` 而省略密码（以防密码被他人看到），这样服务器就只会提示输入密码。端口号默认为 Telnet 的标准端口 23，并且也经常被省略。

This type of URL is interesting in that it identifies a resource that is not an object but rather a service.

> 这种类型的 URL 很有趣，因为它标识的资源不是一个对象，而是一项服务。

### Local File Syntax (file) / 本地文件语法（file）

A special URL type is used for referring to files on a particular host computer. The standard syntax is:

> 有一种特殊的 URL 类型用于引用特定主机上的文件。其标准语法为：

`file://<host>:<url-path>`

This type of URL is also somewhat interesting, in that it describes the location of an object but not an access method. It is not sufficiently general to allow access to a file anywhere on an internetwork, but is often used for referencing files on computers on a local area network (LAN) where names have been assigned to different devices.

> 这种类型的 URL 也颇为有趣，因为它描述了对象的位置，却没有描述访问方法。它不够通用，无法访问互联网络上任意位置的文件，但常用于引用已为不同设备分配名称的局域网（LAN）中计算机上的文件。

A special syntax is also defined to refer specifically to files on the local computer:

> 此外还定义了一种专门用于引用本地计算机上文件的特殊语法：

`file:///<url-path>`

Here, the entire `//<host>:` element has been replaced by a set of three slashes, meaning to look on the local host.

> 在这里，整个 `//<host>:` 元素被三个斜杠取代，表示在本地主机上查找。

### Special Syntax Rules / 特殊语法规则

Additional syntax rules are often used by browsers to support the quirks of Microsoft operating systems, especially for the file scheme. First, the backslashes used by Microsoft Windows are expressed as forward slashes as required by TCP/IP. Second, since colons are used in drive letters specifications in Microsoft operating systems, these are replaced by the vertical pipe character (|).

> 浏览器通常会使用额外的语法规则来支持 Microsoft 操作系统的特殊习惯，尤其是在 file 方案中。首先，Microsoft Windows 使用的反斜杠按照 TCP/IP 的要求表示为正斜杠。其次，由于 Microsoft 操作系统在盘符说明中使用冒号，这些冒号被竖线字符（|）取代。

So, to refer to the file C:\WINDOWS\SYSTEM32\DRIVERS\ETC\HOSTS, the following URL could be used:

> 因此，要引用文件 C:\WINDOWS\SYSTEM32\DRIVERS\ETC\HOSTS，可以使用以下 URL：

`file:///C|/WINDOWS/SYSTEM32/DRIVERS/ETC/HOSTS`

Note, however, that some browsers actually do allow the colon in the drive specification.

> 但请注意，某些浏览器实际上确实允许在盘符说明中使用冒号。

## URL Relative Syntax and Base URLs / URL 相对语法与基 URL

The URL syntax described so far is sometimes said to specify an absolute URL. This is because the information in the URL is sufficient to completely identify the resource. Absolute URLs thus have the property of being context-independent, meaning that users can access and retrieve the resource using the URL without any additional information required.

> 到目前为止描述的 URL 语法有时被称为指定绝对 URL。这是因为 URL 中的信息足以完全标识资源。因此，绝对 URL 具有上下文无关的特性，这意味着用户无需任何额外信息即可使用该 URL 访问和检索资源。

Since the entire point of a URL is to provide the information needed to locate and access a resource, it makes sense that we would want them to be absolute in definition most of the time. The problem with absolute URLs is that they can be long and cumbersome. There are cases where many different resources need to be identified that have a relationship to each other; the URLs for these resources often have many common elements. Using absolute URLs in such situations leads to a lot of excess and redundant verbiage.

> 既然 URL 的全部意义在于提供定位和访问资源所需的信息，那么在大多数情况下我们希望它们在定义上是绝对的，这很合理。绝对 URL 的问题在于它们可能又长又笨重。在某些情况下，需要标识许多彼此相关的不同资源；这些资源的 URL 通常有许多共同元素。在这种情况下使用绝对 URL 会导致大量多余且冗余的字符。

In the overview of URIs at the beginning of this chapter, I gave a real-world analogy to a URL in the form of a description of an access method and location for a person retrieving a book: “Take the train to Albuquerque, then Bus #11 to 41 Albert Street, a red brick house owned by Joanne Johnson. The book you want is the third from the right on the bottom of the bookshelf on the second floor.”

> 在本章开头的 URI 概述中，我为 URL 举了一个现实世界的类比，描述一个人取书的访问方法和位置：“乘火车到阿尔伯克基，然后坐 11 路公交车到阿尔伯特街 41 号，那是乔安妮·约翰逊的红砖房子。你要找的那本书在二楼书架最底层从右数第三本。”

What if I also wanted the same person to get a second book located in the same house on the ground floor after getting the first one? Should I start by saying again, “Take the train to Albuquerque, then Bus #11 to 41 Albert Street, a red brick house owned by Joanne Johnson?” Why bother, when they are already there at that house? No, I would give a second instruction in relative terms: “Go downstairs, and also get the blue book on the wood table.” This instruction only makes sense in the context of the original one.

> 如果我还想让同一个人取完第一本书后，再去取同一栋房子一楼的第二本书呢？我是否应该再次从头说起：“乘火车到阿尔伯克基，然后坐 11 路公交车到阿尔伯特街 41 号，那是乔安妮·约翰逊的红砖房子……”？既然他已经在这栋房子里了，何必这么麻烦呢？不，我会用相对的说法给出第二条指令：“下楼，顺便把木桌上的蓝皮书拿上来。”这条指令只有在原来那条指令的上下文中才有意义。

The same need arises in URLs. Consider a web page located at http://www.longdomainnamesareirritating.com/index.htm that has 37 embedded graphic images in it. The poor guy stuck with maintaining this site doesn’t want to have to put http://www.longdomainnamesareirritating.com/ in front of the URL of every image.

> URL 中也会出现同样的需求。考虑一个位于 http://www.longdomainnamesareirritating.com/index.htm 的网页，其中嵌入了 37 张图像。负责维护这个站点的倒霉家伙可不想在每张图片的 URL 前面都加上 http://www.longdomainnamesareirritating.com/。

Similarly, if we have just taken a directory listing at ftp://ftp.somesitesomewhere.org/very/deep/directory/structures/also/stink/, and we want to explore the parent directory, we would like to just say “go up one level,” without having to say ftp://ftp.somesitesomewhere.org/very/deep/directory/structures/also/.

> 同样，如果我们刚刚获取了 ftp://ftp.somesitesomewhere.org/very/deep/directory/structures/also/stink/ 处的目录列表，并且想要查看父目录，我们会希望只说“上一级”，而不必说 ftp://ftp.somesitesomewhere.org/very/deep/directory/structures/also/。

It is for these reasons that URL syntax was extended to include a relative form. In simplest terms, a relative URL is the same as an absolute URL, but with pieces of information omitted that are implied by context. Like our “Go downstairs” instruction, a relative URL does not by itself contain enough information to specify a resource. A relative URL must be interpreted within a context that provides the missing information.

> 正是出于这些原因，URL 语法被扩展为包含相对形式。用最简单的话来说，相对 URL 与绝对 URL 相同，但省略了由上下文隐含的部分信息。就像我们的“下楼”指令一样，相对 URL 本身不包含足以指定资源的信息。相对 URL 必须在提供缺失信息的上下文中进行解释。

### Interpretation Rules for Relative URLs / 相对 URL 的解释规则

The context needed to find a resource from a relative URL is provided in the form of a base URL that provides the missing information. A base URL must be either a specific absolute URL or itself a relative URL that refers to some other absolute base. The base URL may be either explicitly stated or may be inferred from use.

> 从相对 URL 查找资源所需的上下文，是以提供缺失信息的基 URL（base URL）的形式提供的。基 URL 必须是一个具体的绝对 URL，或者本身是一个引用其他绝对基 URL 的相对 URL。基 URL 可以显式声明，也可以从使用环境中推断出来。

The RFCs dealing with URLs define the following three methods for determining the base URL, in the precedence in which they are listed here:

> 处理 URL 的 RFC 定义了以下三种确定基 URL 的方法，按此处列出的优先级排列：

**Base URL Within Document** Some documents allow the base URL to be explicitly stated. If present, this specification is used for any relative URLs in the document.

> **文档内的基 URL**：有些文档允许显式声明基 URL。如果存在，该规范将用于文档中的任何相对 URL。

**Base URL from Encapsulating Entity** In cases where no explicit base URL is specified in a document, but the document is part of a higher-level entity enclosing it, the base URL is the URL of the parent document. For example, a document within a body part of a MIME multipart message (see Chapter 76) can use the URL of the message as a whole as the base URL for relative references.

> **来自封装实体的基 URL**：如果文档中没有指定显式基 URL，但该文档是包含它的更高层实体的一部分，则基 URL 为父文档的 URL。例如，MIME 多部分消息（参见第 76 章）正文部分中的文档可以使用整个消息的 URL 作为相对引用的基 URL。

**Base URL from Retrieval URL** If neither of those two methods are feasible, the base URL is inferred from the URL used to retrieve the document containing the relative URL.

> **来自检索 URL 的基 URL**：如果上述两种方法都不可行，则从用于检索包含该相对 URL 的文档的 URL 中推断出基 URL。

Of these three methods, the first and third are the most common. HTML, the language used for the Web, allows a base URL to be explicitly stated, which removes any doubt about how relative URLs are to be interpreted. Failing this, the third method is commonly used for images and other links in HTML documents that are specified in relative terms.

> 在这三种方法中，第一种和第三种最为常见。用于 Web 的语言 HTML 允许显式声明基 URL，从而消除了关于如何解释相对 URL 的任何疑问。如果不这样做，第三种方法通常用于 HTML 文档中以相对方式指定的图像和其他链接。

> **[Key Concept / 核心概念]** Regular URLs are absolute, meaning that they include all of the information needed to fully specify how to access a resource. In situations where many resources need to be accessed that are approximately in the same place or are related in some way, completely specifying a URL can be inefficient. Instead, relative URLs can be used, which specify how to access a resource relative to the location of another one. A relative URL can be interpreted only within the context of a base URL that provides any information missing from the relative reference.
>
> 常规 URL 是绝对的，这意味着它们包含完整指定如何访问资源所需的全部信息。在需要访问大量位置大致相同或彼此相关的资源时，完整指定 URL 可能效率低下。相反，可以使用相对 URL，它指定如何相对于另一个资源的位置来访问资源。相对 URL 只能在提供该相对引用中缺失信息的基 URL 上下文中进行解释。

For example, let’s go back to the poor slob maintaining http://www.longdomainnamesareirritating.com/index.htm. By default, any images referenced from that index.htm HTML document can use relative URLs—the base URL will be assumed from the name of the document itself. So he can just say companylogo.gif instead of http://www.longdomainnamesareirritating.com/companylogo.gif, as long as that file is in the same directory on the same server as index.htm.

> 例如，让我们回到维护 http://www.longdomainnamesareirritating.com/index.htm 的那位倒霉仁兄。默认情况下，从该 index.htm HTML 文档引用的任何图像都可以使用相对 URL——基 URL 将根据文档本身的名称假定。因此，只要 companylogo.gif 与 index.htm 位于同一台服务器的同一目录中，他就可以直接写 companylogo.gif，而不必写 http://www.longdomainnamesareirritating.com/companylogo.gif。

If all three of these methods fail for whatever reason, then no base URL can be determined. Relative URLs in such a document will be interpreted as absolute URLs, and since they do not contain complete information, they will not work properly.

> 如果由于某种原因这三种方法全部失败，则无法确定基 URL。此类文档中的相对 URL 将被解释为绝对 URL，由于它们不包含完整信息，因此无法正常工作。

### Practical Interpretation of Relative URLs / 相对 URL 的实际解释

This probably seems confusing, but relative URLs are actually fairly easy to understand, because they are interpreted in a rather common-sense way. You simply take the base URL and the relative URL, and you substitute whatever information is in the relative URL for the appropriate information in the base URL to get the resulting equivalent absolute reference. In so doing, you must drop any elements that are more specific than the ones being replaced.

> 这听起来可能有点令人困惑，但相对 URL 实际上相当容易理解，因为它们的解释方式相当符合常识。你只需取基 URL 和相对 URL，用相对 URL 中的信息替换基 URL 中相应的信息，即可得到等效的绝对引用。在此过程中，必须丢弃任何比被替换元素更具体的元素。

What do I mean by “more specific?” Well, most URLs can be considered to move from most general to most specific in terms of the location they specify. As you go from left to right, you go through the host name, then high-level directories, subdirectories, the filename, and optionally, the parameters, query, and fragment applied to the filename. If a relative URL specifies a new file name, it replaces the file name in the base URL, and any parameters, query, and fragment elements are dropped, as they no longer have meaning given that the file name has changed. If the relative URL changes the host name, the entire directory structure, filename, and everything else to the right of the host name goes away, replaced with any that might have been included in the new host name specification.

> “更具体”是什么意思呢？就所指定的位置而言，大多数 URL 都可以看作是从最通用向最具体排列。从左到右依次是主机名、高层目录、子目录、文件名，以及可选的适用于该文件名的参数、查询和片段。如果相对 URL 指定了一个新文件名，它将替换基 URL 中的文件名，而任何参数、查询和片段元素都将被丢弃，因为文件名已经改变，它们不再有意义。如果相对 URL 更改了主机名，那么整个目录结构、文件名以及主机名右侧的所有其他内容都会消失，并替换为新主机名说明中可能包含的任何内容。

This is hard to explain in words but easy to understand with a few examples. Let’s assume we start with the following explicit base URL:

> 这很难用文字解释清楚，但通过几个例子就很容易理解。假设我们从以下显式基 URL 开始：

`http://site.net/dir1/subdir1/file1?query1#bookmark1`

Table 70-2 shows some examples of relative URLs and how they would be interpreted.

> 表 70-2 展示了一些相对 URL 的示例及其解释方式。

![Table 70-2: Relative URL Specifications and Absolute Equivalents / 表 70-2：相对 URL 规范及其等效绝对 URL](images/table_70_2.png)

![Table 70-2 (continued): Relative URL Specifications and Absolute Equivalents / 表 70-2（续）：相对 URL 规范及其等效绝对 URL](images/table_70_2_cont.png)

Relative URLs have meaning only for certain URL schemes. For others, they make no sense and cannot be used. In particular, relative URLs are never used for the telnet, mailto, and news schemes. They are very commonly used for HTTP documents, and may also be used for FTP and file URLs.

> 相对 URL 仅对某些 URL 方案有意义。对于其他方案，它们没有意义，也无法使用。特别是，相对 URL 从不用于 telnet、mailto 和 news 方案。它们非常常用于 HTTP 文档，也可用于 FTP 和 file URL。

Incidentally, there is one other very important benefit of using relative URLs: Avoiding absolute URLs in a document allows it to be more portable by eliminating hard-coded references to names that might change. Going back to our previous example, if the guy maintaining the site http://www.longdomainnamesareirritating.com uses only relative links to refer to graphics and other embedded objects, then if the site is migrated to www.muchshortername.com, he will not need to edit all of his links to the new name. The significance of this in Web URLs is explored further in the detailed discussion of HTTP URLs in Chapter 79.

> 顺便提一下，使用相对 URL 还有一个非常重要的好处：在文档中避免使用绝对 URL 可以消除对可能发生变化的名称的硬编码引用，从而提高文档的可移植性。回到前面的例子，如果维护站点 http://www.longdomainnamesareirritating.com 的人只使用相对链接来引用图像和其他嵌入对象，那么当该站点迁移到 www.muchshortername.com 时，他就不必将所有链接都修改为新名称。这一点在 Web URL 中的重要性将在第 79 章对 HTTP URL 的详细讨论中进一步探讨。

> **[Key Concept / 核心概念]** In addition to being more efficient than absolute URLs, relative URLs have the advantage that they allow a resource designer to avoid the specific mention of names. This increases the portability of documents between locations within a site or between sites.
>
> 除了比绝对 URL 更高效之外，相对 URL 的另一个优势在于它允许资源设计者避免具体提及名称。这提高了文档在同一站点内不同位置之间或不同站点之间的可移植性。

## URL Length and Complexity Issues / URL 长度与复杂性问题

URLs are the most ubiquitous form of resource addressing for some very good reasons: They represent a simple, convenient, and easy-to-understand way of finding documents. Popularized by their use on the Web, URLs can now be seen in everything from electronic document lists to television commercials—a testament to their universality and ease of use.

> URL 之所以是最普遍的资源寻址形式，有着非常充分的理由：它们代表了一种简单、方便且易于理解的查找文档的方式。随着在 Web 上的广泛应用，如今从电子文档列表到电视广告，到处都能看到 URL 的身影——这正是其通用性和易用性的明证。

At least, this is true most of the time.

> 至少，在大多数情况下是如此。

When URLs work, they work very well. Unfortunately, there are also some concerns that arise with respect to how URLs are used. Both accidental and intentional misuse of URLs occurs on a regular basis. Part of why I have devoted so much effort to describing URLs is that most people don’t really understand how they work, and this is part of why problems occur.

> 当 URL 正常工作时，它们表现得非常好。不幸的是，在 URL 的使用方面也出现了一些令人担忧的问题。无论是无意还是故意的 URL 滥用都时有发生。我之所以花这么多精力描述 URL，部分原因在于大多数人并没有真正理解它们是如何工作的，而这正是问题产生的部分原因。

Many of the issues with URLs are directly due to the related matters of length and complexity. URLs work best when they are short and simple, so it is clear what they are about and so they are easy to manipulate. For example, http://www.ibm.com is recognizable to almost everyone as the website of the International Business Machines Corporation (IBM). Similarly, you can probably figure out what this URL does without any explanation: ftp://www.somecomputercompany.com/drivers/videodrivers.zip.

> 关于 URL 的许多问题都直接源于长度和复杂性这两个相关因素。当 URL 简短明了时，它们的效果最好，这样人们就能清楚它们指向什么，也便于操作。例如，几乎每个人都能认出 http://www.ibm.com 是国际商业机器公司（IBM）的网站。同样，你大概不需要任何解释就能弄清楚这个 URL 的用途：ftp://www.somecomputercompany.com/drivers/videodrivers.zip。

However, as you have seen earlier in this chapter, URLs can be much more complex. In particular, the common Internet syntax used by protocols such as HTTP and FTP is extremely flexible, containing a large number of optional elements that can be used when required to provide the information necessary for a particular resource access.

> 然而，正如你在本章前面所看到的，URL 可能会复杂得多。特别是 HTTP 和 FTP 等协议所使用的通用因特网语法极其灵活，包含大量可选元素，可以在需要时用来提供特定资源访问所需的必要信息。

The point that many elements in URL syntax are optional is important. The majority of the time, most of these optional parts are omitted, which makes URLs much simpler in practical use than they are in their descriptions. For example, even though an HTTP URL theoretically contains a user name, password, host, port, path, query, and bookmark, most URLs use only a host name and a path. This is what helps keep URLs short and easy to use.

> URL 语法中的许多元素是可选的，这一点很重要。绝大多数时候，这些可选部分大多被省略，这使得 URL 在实际使用中比在语法描述中简单得多。例如，尽管一个 HTTP URL 理论上包含用户名、密码、主机、端口、路径、查询和书签，但大多数 URL 只使用主机名和路径。这有助于保持 URL 简短易用。

Despite this, you will still find some rather long URLs used on the Internet, for a variety of reasons:

> 尽管如此，出于各种原因，你仍然会在因特网上遇到一些相当长的 URL：

**Long DNS Domain and Host Names** Some people don’t realize that long host names are hard to remember. If you run the Super Auto Body Shop & Pizza Parlor, having a website called www.superauto.com will make it easier for your customers to find you than trying to register www.superautobodyshopandpizza.com. Yet DNS names of 15, 20, or even more characters are surprisingly common.

> **过长的 DNS 域名和主机名**：有些人没有意识到长主机名很难记住。如果你经营“超级汽车车身修理店兼披萨店”（Super Auto Body Shop & Pizza Parlor），使用名为 www.superauto.com 的网站会比注册 www.superautobodyshopandpizza.com 更容易让客户找到你。然而，长度为 15 个、20 个甚至更多字符的 DNS 名称却出人意料地常见。

**Long Document or Directory Names** Similarly, short filenames are better than long ones, and again, many people don’t think about this before putting files on the Internet, which makes things more difficult for those who must access them.

> **过长的文档名或目录名**：同样，短文件名比长文件名更好，但很多人在将文件放到因特网上之前并没有考虑到这一点，这给必须访问这些文件的人带来了困难。

**Use of Unsafe Characters** As discussed saw earlier in this chapter, URLs have a mechanism for dealing with unsafe characters, but it makes them longer and harder to decipher. If you have a file called “{ABC Corp} budget;draft#3; third quarter 2004.htm,” the URL for it will have to be `%7BABC%20Corp%7D%20budget%3B%20draft%20%233%3B%20third%20quarter%202004.htm`. The original long filename was readable, but the URL is a mess. Naming the file “ABC budget draft 3, 3Q2004.htm” would be a better choice, and still includes enough information to be understandable. Even better, you could replace the spaces with underscores, to avoid the need for the %20 encoding entirely: “ABC_budget_draft 3,_3Q2004.htm.”

> **使用不安全字符**：正如本章前面所讨论的，URL 有一种处理不安全字符的机制，但这会使 URL 变得更长且更难辨认。如果你有一个名为“{ABC Corp} budget;draft#3; third quarter 2004.htm”的文件，其 URL 就必须写成 `%7BABC%20Corp%7D%20budget%3B%20draft%20%233%3B%20third%20quarter%202004.htm`。原来的长文件名还算可读，但变成 URL 后就一团糟了。将文件命名为“ABC budget draft 3, 3Q2004.htm”会是更好的选择，而且仍然包含足够的信息以便理解。更好的做法是用下划线替换空格，从而完全避免使用 %20 编码：“ABC_budget_draft 3,_3Q2004.htm。”

**Parameter Strings** In HTTP URLs, the syntax for specifying a query (following a question mark character) is often used to allow a web browser to send various types of information to a web server, especially parameters for interactive queries. These parameter strings can get quite lengthy. For example, I typed in a query to the great web search engine Google to find recipes for potato salad. This is what the URL for one of the recipe files looks like:

> **参数字符串**：在 HTTP URL 中，用于指定查询的语法（跟在问号字符后面）常用于允许网页浏览器向 Web 服务器发送各种类型的信息，特别是用于交互式查询的参数。这些参数字符串可能会变得相当长。例如，我在伟大的网页搜索引擎 Google 中输入了一个查询，以查找土豆沙拉的食谱。其中一个食谱文件的 URL 如下：

`http://groups.google.com/groups?q=%22potato+salad%22&hl=en&lr=&ie=UTF-8&safe=off&selm=B826FB57.89C0%25sbrooks%40ev1.net&rnum=2`

Almost all of that consists of parameters that tell the Google server exactly what document I want based on my query. It is necessary, but still cumbersome.

> 其中几乎所有内容都是参数，用于根据我的查询准确告诉 Google 服务器我需要哪份文档。这是必要的，但仍然很繁琐。

### URL Wrapping and Delimiting / URL 换行与定界

For humans, long and complex URLs are hard to remember and use. In addition to the sheer difficulty of remembering all those characters, there is the issue of URL wrapping, which occurs when they are presented in certain forms. Most programs can display only 78 or 80 characters in a single line. If a URL is longer than this, the characters of the URL will wrap onto multiple lines; when you read that Google example of parameter strings, you probably noticed that.

> 对于人类来说，又长又复杂的 URL 很难记住和使用。除了记住所有这些字符本身的难度之外，还存在 URL 换行问题，当它们以某些形式呈现时就会出现这种情况。大多数程序在一行中只能显示 78 或 80 个字符。如果一个 URL 超过这个长度，其字符就会折行到多行；当你阅读刚才那个 Google 参数字符串示例时，你可能已经注意到了这一点。

URL wrapping can lead to mistakes when copying a URL from one form to another, such as if you copied it from this document into your web browser. If a URL is 81 characters long, and 80 are on the first line and the last character is on the second line, many users may not realize that the URL has wrapped. I have seen URLs that are hundreds of characters long, requiring several manual copy-and-paste operations to get the URL to work.

> 将 URL 从一种形式复制到另一种形式时（例如从本文档复制到网页浏览器中），URL 换行可能会导致错误。如果一个 URL 长 81 个字符，其中 80 个在第一行，最后一个字符在第二行，许多用户可能不会意识到 URL 已经换行了。我见过长达数百个字符的 URL，需要进行多次手动复制和粘贴操作才能使该 URL 正常工作。

Perhaps surprisingly, some software may not handle this wrapping properly either. While this is not a problem when a hyperlink is used in something like an HTML document, it can be troublesome when links are included in an email message or Usenet article.

> 也许令人惊讶的是，有些软件也可能无法正确处理这种换行。虽然在 HTML 文档等地方使用超链接时这不成问题，但当链接包含在电子邮件消息或 Usenet 文章中时，就会变得很麻烦。

Another issue is delimiting where a URL starts and ends when it appears. A URL begins with a scheme name that could, in theory, be used in other contexts that are not URLs. Without a clear way of labeling a URL as being a URL, a software program might not recognize it. Consider discussion of a URL in a document like this one. If I say, “Please visit http://www.thissite.com; you will see the information you need there,” we all know the semicolon is part of the sentence and not part of the URL, but a computer program might not be so sure. And again, this problem is worse when a URL is long and complex, and wraps on to multiple lines of text. How does the program recognize the end of the URL?

> 另一个问题是定界 URL 出现时的起始和结束位置。URL 以方案名称开头，而从理论上讲，该名称也可能用于非 URL 的其他上下文中。如果没有明确的方式将 URL 标记为 URL，软件程序可能无法识别它。考虑在像本文档这样的文档中讨论 URL 的情况。如果我说：“请访问 http://www.thissite.com; 您会在那里看到所需的信息”，我们都知道分号是句子的一部分而不是 URL 的一部分，但计算机程序可能就没这么确定了。同样，当 URL 又长又复杂并且折行到多行文本时，这个问题会更加严重。程序如何识别 URL 的结尾呢？

### Explicit URL Delimiting and Redirectors / 显式 URL 定界与重定向服务

To resolve both the wrapping and delimiting problems, a special URL super-syntax is sometimes employed, especially when URLs are used in other text. This is done by surrounding the URL in angle brackets, possibly including the label URL:. before the scheme name. For example, all of the following are equivalent:

> 为了同时解决换行和定界问题，有时会采用一种特殊的 URL 超语法，尤其是在其他文本中使用 URL 时。做法是用尖括号将 URL 括起来，并且可能在方案名称前加上标签 `URL:`。例如，以下所有形式都是等效的：

`http://www.networkingistoodarnedcomplicated.com`
`<http://www.networkingistoodarnedcomplicated.com>`
`<URL:http://www.networkingistoodarnedcomplicated.com>`

The angle brackets indicate clearly where the URL begins and ends, making it easier for both programs and humans to deal with long URLs.

> 尖括号清楚地标明了 URL 的起始和结束位置，使程序和人类都更容易处理长 URL。

Another solution sometimes used for long URLs are redirection services, provided by many websites. For example, http://www.tinyurl.com is a free service that allows someone to create a short URL that automatically loads a resource at a much longer URL.

> 有时用于解决长 URL 问题的另一种方案是许多网站提供的重定向服务。例如，http://www.tinyurl.com 是一项免费服务，它允许用户创建一个短 URL，自动加载一个长得多得多的 URL 上的资源。

### URL Abbreviation / URL 简写

One final issue I want to discuss isn’t related directly to long or complex URLs, but is related indirectly to the matter of length: URL abbreviation. Many people use URLs so often that they become lazy when it comes to specifying URLs. They tend to leave off portions of the full URL syntax to save time and energy. I don’t mean by this that they specify relative URLs, but rather, they specify absolute URLs with missing pieces.

> 我想讨论的最后一个问题与长或复杂的 URL 没有直接关系，但与长度问题间接相关：URL 简写。许多人使用 URL 如此频繁，以至于在指定 URL 时变得懒惰。为了省时省力，他们往往会省去完整 URL 语法中的某些部分。我这里指的不是他们指定了相对 URL，而是他们指定了缺少部分内容的绝对 URL。

For example, rather than type http://www.sitename.com, they might type http:www.sitename.com, leaving off the two slashes. More commonly, people omit the scheme name entirely, just entering www.sitename.com. Technically, this is not a URL—it is just a domain name. However, most web browsers can handle this, assuming by default that the scheme is http:// if none is provided.

> 例如，他们可能不会输入 http://www.sitename.com，而是输入 http:www.sitename.com，省去了两个斜杠。更常见的情况是，人们完全省略了方案名称，只输入 www.sitename.com。从技术上讲，这并不是一个 URL——它只是一个域名。然而，大多数网页浏览器都能处理这种情况，如果未提供方案，它们会默认假设方案为 http://。

## URL Obscuration, Obfuscation, and General Trickery / URL 遮蔽、混淆与常见伎俩

Most of the time, the owner of a resource wants the URL that refers to the resource to be short, simple and easily understood. Thus, long and complex URLs are usually the result of necessity, accident, or ignorance. Some resources need to have long names for a specific reason, such as the use of the long query string in the Google example earlier; other times, URLs are made long because the owner of the resource doesn’t realize that using a long DNS host name or file name will make for a long and unwieldy URL.

> 大多数时候，资源所有者希望引用该资源的 URL 简短、简单且易于理解。因此，又长又复杂的 URL 通常是出于必要、疏忽或无知。某些资源由于特定原因需要很长的名称，例如前面 Google 示例中的长查询字符串；其他时候，URL 变长是因为资源所有者没有意识到使用长 DNS 主机名或文件名会导致 URL 变得冗长笨重。

Whatever the reasons for these situations, they are not deliberate. Recent years, however, have seen a dramatic rise in the use of intentionally long, complex, confusing and deliberately deceptive URLs. These URLs are either structured so that it is impossible to tell what they are, or worse, they are made to appear as if they point to one resource when they really go to another.

> 无论造成这些情况的原因是什么，它们都不是故意的。然而，近年来，故意制造的冗长、复杂、令人困惑且蓄意欺骗的 URL 使用量急剧上升。这些 URL 要么在结构上让人无法分辨它们到底是什么，要么更糟——它们被伪装成似乎指向某个资源，而实际上却会跳转到另一个资源。

Why would people do this? Because they do not want to be open and honest about their “resources.” And who would these people be? Why, they would be the spammers and con artists who overload our Internet email boxes with offers of every sort imaginable, from making you rich beyond your wildest dreams to inflating the dimensions of certain body parts to unnatural sizes.

> 人们为什么要这么做？因为他们不想对自己的“资源”保持公开和诚实。这些人会是谁呢？他们就是那些用你能想象到的各种推销信息塞爆我们电子邮箱的垃圾邮件发送者和骗子，内容从让你暴富到把身体某些部位增大到不自然的尺寸，无所不包。

They are afraid that if the URL indicated clearly what the “resource” was, you might not click the link, or that if you identify them as spammers you might filter out their email. They also figure that if they can make the URL appear to be something interesting, you’ll load it. Even if it turns out to be something you didn’t expect, maybe you’ll pay attention anyway.

> 他们担心如果 URL 清楚地表明了“资源”是什么，你可能就不会点击链接；或者如果你认出他们是垃圾邮件发送者，你可能会过滤掉他们的邮件。他们还盘算着，如果能让 URL 看起来很有趣，你就会加载它。即使结果不是你预期的那样，也许你还是会留意一下。

You may be thinking that you are too smart to be tricked into buying a product through a deceptive URL. And you would never support a spammer anyway. What a coincidence—same with me! Yet the spam keeps coming. It must work, or they wouldn’t keep doing it . . . would they?

> 你可能会觉得自己太聪明了，不会被欺骗性 URL 骗去买东西。而且无论如何你都不会支持垃圾邮件发送者。真巧——我也一样！然而垃圾邮件依然源源不断。它一定是有效的，否则他们不会一直这么做……不是吗？

It is a cruel irony that the complex syntax that was built into URLs to allow them to be so flexible has been subject to exploitation. Tricksters know that most people are used to seeing simple URLs like http://www.myfavoritesite.com and do not realize that the full URL syntax allows the same resource to be specified in literally millions of different ways. So, desperate for hits to their websites at any cost, they keep coming up with new tricks for manipulating URLs. These are focused on HTTP scheme URLs, though in theory, the tricks can be applied to several other types as well (though they won’t work with some schemes).

> 这是一个残酷的讽刺：为使 URL 如此灵活而构建的复杂语法，反而遭到了利用。骗子们知道大多数人习惯于看到像 http://www.myfavoritesite.com 这样的简单 URL，没有意识到完整的 URL 语法允许以字面意义上数百万种不同的方式来指定同一个资源。因此，为了不惜一切代价给他们的网站骗取点击量，他们不断想出操纵 URL 的新花招。这些花招主要集中在 HTTP 方案的 URL 上，不过从理论上讲，这些技巧也可以应用于其他几种类型（尽管在某些方案上行不通）。

Here are some of the more common gimmicks that have been used (note that if you are trying these out as you read, some examples may not work on certain browsers):

> 以下是一些已经使用过的较为常见的花招（请注意，如果你在阅读时尝试这些例子，某些示例在特定浏览器上可能无法生效）：

**Excessive Length** In some cases, a URL is just made really long by the addition of a lot of gibberish as a query string, so that the user’s eyes glaze over just looking at it. This is a relatively unsophisticated technique, however, since you can easily tell what the real host name is by looking at the start of the URL. Most of the better scammers have moved beyond such simple tricks today.

> **过度加长**：在某些情况下，URL 只是通过在查询字符串中添加大量乱码而被拉得很长，让用户一看就眼花缭乱。不过这是一种相对拙劣的技巧，因为你只需查看 URL 的开头就能轻松分辨出真正的主机名。如今大多数高明一点的骗子都已经不再使用这种简单的把戏了。

**Regular IP Address Hosts** Internet users are so accustomed to using DNS names that they don’t realize that you can access a URL using an IP address. So most people don’t realize that The PC Guide can be accessed as easily using `<http://209.68.14.80>` as `<http://www.PCGuide.com>`. (Note that this is not true of all Internet hosts; those that use virtual names cannot be accessed using just an IP address.) This is not really trickery per se. It is quite legitimate, and in some ways, even necessary; for example, for accessing a site that is having DNS problems. The problem here is that usually you cannot tell what a site is from the IP address alone, and many people will just click an IP address link without bothering to find out what it is.

> **常规 IP 地址主机**：因特网用户太习惯于使用 DNS 名称了，以至于没有意识到也可以使用 IP 地址访问 URL。因此，大多数人并不知道访问 The PC Guide 时，使用 `<http://209.68.14.80>` 和使用 `<http://www.PCGuide.com>` 一样容易。（请注意，这并非对所有因特网主机都适用；使用虚拟主机名的站点不能仅通过 IP 地址访问。）这本身其实算不上骗术，它是完全合法的，甚至在某些情况下是必要的，例如访问遇到 DNS 故障的站点。这里的问题在于，通常你无法仅凭 IP 地址判断一个站点是什么，而许多人会直接点击 IP 地址链接，懒得去弄清楚它到底是什么。

**Numeric Domain Names** It is possible to register a DNS domain name consisting of just a single number. For example, one could register 114.com. And then you could create subdomains within it such as 42.12.205.114.com. At first glance, this appears to be an IP address specification, so someone might think it would resolve to the address 42.12.205.114, but it’s actually some other address. I believe that DNS name registrars have been cracking down on this sort of trickery, so it may not be as prevalent now as it once was.

> **数字域名**：人们可以注册一个仅由单个数字组成的 DNS 域名。例如，有人可以注册 114.com，然后在其中创建诸如 42.12.205.114.com 之类的子域。乍一看，这像是 IP 地址规范，所以有人可能会以为它会解析到地址 42.12.205.114，但实际上它指向的是某个其他地址。我相信 DNS 域名注册商一直在打击这种伎俩，因此它现在可能不像以前那么普遍了。

**Bogus Authentication Information** HTTP URLs theoretically support the inclusion of authentication information, by including `<user>:<password>@` before the host in the URL. Yet the vast majority of websites are open, and neither require nor use this type of information. If you specify an authentication string and it is not needed, it is ignored. One way to abuse this is by including “authentication information” that looks like a benign host, to make the user think the URL is for that host. For example, if I wanted to trick you into visiting The PC Guide, I might use this URL to make it look like clicking it would go to CNN: `<http://www.cnn.com@www.PCGuide.com>`. This is still too obvious, however, so this method is often combined with some of the following techniques.

> **虚假身份验证信息**：HTTP URL 在理论上支持在主机名前面包含 `<user>:<password>@` 来提供身份验证信息。然而，绝大多数网站都是开放的，既不需要也不使用这类信息。如果你指定了身份验证字符串而站点又不需要它，它就会被忽略。滥用这一点的方法之一是填入看起来像良性主机的“身份验证信息”，让用户误以为该 URL 指向那个主机。例如，如果我想骗你访问 The PC Guide，我可能会使用下面这个 URL，让它看起来像是点击后会跳转到 CNN：`<http://www.cnn.com@www.PCGuide.com>`。不过这仍然太明显了，因此这种方法通常与下面的一些技巧结合使用。

**Deceptive Character Encoding** The use of the percent sign to encode special characters such as spaces and punctuation can also be abused to obscure the name of a domain. For example, the following is another way of expressing the DNS name for The PC Guide: `<http://%57%57%57.%50%43%47%55%49%44%45.%43%4F%4D>`. Try it!

> **欺骗性字符编码**：使用百分号来编码空格和标点等特殊字符的机制也可能被滥用来混淆域名。例如，下面是表示 The PC Guide 的 DNS 名称的另一种方式：`<http://%57%57%57.%50%43%47%55%49%44%45.%43%4F%4D>`。不妨试一试！

**IP Address Math Trickery** Okay, this is where things get really bizarre. Most of the time, we express an IP address as a dotted decimal number. Remember, however, that to computers, the IP address is just a 32-bit binary number. Most browsers support a rather shocking number of methods for expressing these numbers. This is unfortunate, because this flexibility is really not needed and almost never used for legitimate purposes. It can lead to some really bizarre URLs that are unrecognizable or that look like regular IP addresses but are not. Here are some examples, all of which are the same as the IP address form of The PC Guide (`<http://209.68.14.80>`):

> **IP 地址数学伎俩**：好了，事情在这里变得真正离奇起来。大多数时候，我们将 IP 地址表示为点分十进制数。然而请记住，对计算机而言，IP 地址只是一个 32 位二进制数。大多数浏览器支持数量令人震惊的多种方式来表示这些数字。这很不幸，因为这种灵活性其实并不需要，也几乎从不用于合法目的。它可能导致一些非常怪异的 URL，要么完全无法辨认，要么看起来像常规 IP 地址却并非如此。以下是一些示例，它们全都等同于 The PC Guide 的 IP 地址形式（`<http://209.68.14.80>`）：

- An IP address in dotted octal uses a leading zero to signify where each byte is in octal, as in `<http://0321.0104.016.0120>`.

> 点分八进制 IP 地址使用前导零来表明每个字节采用八进制，例如 `<http://0321.0104.016.0120>`。

- An IP address in dotted hexadecimal uses a leading zero followed by an x to signify where each byte is in hexadecimal, as in `<http://0xD1.0x44.0x0E.0x50>`.

> 点分十六进制 IP 地址使用前导零后跟一个 x 来表明每个字节采用十六进制，例如 `<http://0xD1.0x44.0x0E.0x50>`。

- We can even take the entire 32-bit number and express it as a single number, and that will work too. In decimal, this would look like `<http://3510898256/>`; in octal, `<http://032121007120/>`; and in hexadecimal, `<http://0xd1440e50/>`.

> 我们甚至可以把整个 32 位数字表示为一个单一的整数，同样能够生效。用十进制表示是 `<http://3510898256/>`；用八进制表示是 `<http://032121007120/>`；用十六进制表示是 `<http://0xd1440e50/>`。

As if these tricks weren’t bad enough taken individually, we can have some real fun by combining them! For example, start with the regular PC Guide URL:

> 仿佛这些花招单独看还不够糟糕似的，我们还可以把它们组合起来找点乐子！例如，从常规的 The PC Guide URL 开始：

`<http://www.PCGuide.com>`

And convert it to IP:

> 将其转换为 IP：

`<http://209.68.14.80>`

Then add some bogus authentication gibberish:

> 然后加上一些虚假的身份验证乱码：

`<http://www.cnn.com@209.68.14.80>`

And convert the real URL into a single number, so it looks like a document on the CNN website:

> 再把真正的地址转换成一个单一的数字，这样它看起来就像是 CNN 网站上的一个文档：

`<http://www.cnn.com@3510898256>`

Alternatively, we can use the octal form, and even include a lot of extra leading zeros just for fun:

> 或者，我们也可以使用八进制形式，甚至为了好玩再多加一大堆前导零：

`<http://www.cnn.com@0000000000000321.00000000104.00000000000016.00000120>`

Believe it or not, this is just the tip of the iceberg. In some browsers, even the IP address numbers can be expressed using percent sign ASCII encoding!

> 信不信由你，这还只是冰山一角。在某些浏览器中，甚至连 IP 地址数字都可以用百分号 ASCII 编码来表示！

While quite irritating, I must give these people points for creativity at least—some of the tricks are quite ingenious. At the same time, their inventiveness is potentially hazardous. While these false URLs are usually more a waste of time than anything harmful, there are sometimes good reasons a person would go to great lengths to hide the identity of a resource. Deceptive URLs are just one more danger that network administrators must deal with today.

> 虽然非常令人恼火，但我至少得给这些人的创造力加分——有些花招确实相当巧妙。与此同时，他们的“独具匠心”也具有潜在的危险性。虽然这些虚假 URL 通常更多的是浪费时间而非造成实质伤害，但有时一个人费尽心机隐藏资源的真实身份确实别有用心。欺骗性 URL 只是当今网络管理员必须应对的又一威胁。

> **[Key Concept / 核心概念]** The syntax of Internet URLs includes many elements that provide great flexibility in how URLs can be constructed. Unfortunately, these capabilities of expression are now often abused by people who create intentionally obfuscated URLs to trick users into accessing their websites and other resources. Some of these can be potentially hazardous, which means that care is required before clicking unknown links or accessing strange URLs.
>
> 因特网 URL 的语法包含许多元素，在如何构造 URL 方面提供了极大的灵活性。不幸的是，这些表达能力如今经常被一些人滥用，他们故意制造混淆的 URL 来诱骗用户访问他们的网站和其他资源。其中有些可能具有潜在危险，这意味着在点击未知链接或访问奇怪的 URL 之前必须格外小心。

## URNs / URN

“HTTP 404 - NOT FOUND”

> “HTTP 404 - NOT FOUND”

Have you ever tried to access a website or other Internet resource, only to see those dreaded words appear? You probably have, and in seeing them, you have experienced firsthand one of the most common problems with URLs.

> 你是否曾经试图访问某个网站或其他因特网资源，结果却看到那几个令人讨厌的字样？你大概遇到过，而看到它们时，你就亲身体验到了 URL 最常见的问题之一。

URLs specify a resource using two key pieces of information: the resource’s location and a method by which the resource may be accessed or retrieved. This focus on the means of access for the resource makes URLs very practical, in that the URL usually contains all the data we need to use the resource. This is why URLs are so widely used today. However, this access orientation also means that URLs have a number of serious limitations.

> URL 使用两条关键信息来指定资源：资源的位置，以及访问或检索该资源的方法。这种对资源访问方式的侧重使 URL 非常实用，因为 URL 通常包含了我们使用该资源所需的全部数据。这就是 URL 如今被如此广泛使用的原因。然而，这种面向访问的设计也意味着 URL 存在一些严重的局限性。

### The Problem with URLs / URL 的问题

The main difficulty with URLs is that since they describe a resource based on its location, they tie the resource and its location together inextricably. While this may not seem to be a big deal, it is actually a fairly serious matter in a number of ways, because a resource and its location are not the same thing. It is only because most Internet resources rarely change location that we don’t notice this issue more often with URLs.

> URL 的主要难题在于，由于它们基于位置来描述资源，因此将资源与其位置密不可分地绑定在了一起。这看起来可能没什么大不了，但实际上在很多方面都是一个相当严重的问题，因为资源和它的位置并不是一回事。只是因为大多数因特网资源很少改变位置，我们才没有更频繁地注意到 URL 的这个问题。

Suppose that your name is Joe Xavier Zachariah and you live at 44 Glendale Crescent in Sydney, Australia. If someone asked you who you were, would you say, “Joe Xavier Zachariah,” or “the man living at 44 Glendale Crescent in Sydney, Australia”? Almost certainly, you would supply the former answer. But a URL would be like describing yourself as a “resource” using the latter description. Since we realize that Mr. Zachariah is obviously not always going to be at 44 Glendale Crescent, we know that describing him using just a location is not sufficient. The same thing occurs with Internet resources when they are identified using only location.

> 假设你的名字叫 Joe Xavier Zachariah，住在澳大利亚悉尼的 Glendale Crescent 44 号。如果有人问你是谁，你会说“Joe Xavier Zachariah”，还是“住在澳大利亚悉尼 Glendale Crescent 44 号的那个男人”？你几乎肯定会给出前一个答案。而 URL 就像是把你作为一个“资源”，用后一种描述方式来指代。既然我们意识到 Zachariah 先生显然不可能永远待在 Glendale Crescent 44 号，我们就知道仅仅用位置来描述他是不够的。当因特网资源仅通过位置来标识时，也会出现同样的问题。

However, the problem with Internet resources and URLs goes beyond just the matter of movement. Consider a situation where a particular resource is very popular and we want to duplicate the same resource in multiple locations. Using URLs, we would need a different identifier for each copy of the resource, even though each copy is the same. Again, the problem is that we are not identifying the resource itself, but rather the place where it can be found.

> 然而，因特网资源和 URL 的问题并不仅限于位置移动。考虑这样一种情况：某个资源非常受欢迎，我们想在多个位置复制同一资源。如果使用 URL，即使每个副本的内容完全相同，我们也需要为该资源的每个副本分配一个不同的标识符。问题再次出在这里：我们标识的并不是资源本身，而是可以找到它的地方。

In recognition of this issue with URLs, an alternative identification mechanism for Internet resources was developed, called Uniform Resource Names (URNs).

> 认识到 URL 的这一问题后，人们开发了一种替代性的因特网资源标识机制，称为统一资源名称（URN）。

### Overview of URNs / URN 概述

The basic standard describing URNs is RFC 1737, “Functional Requirements for Uniform Resource Names,” which was published in 1994. In 1997, RFC 2141 was published, which specifies the syntax of URNs.

> 描述 URN 的基础标准是 1994 年发布的 RFC 1737《统一资源名称的功能要求》（Functional Requirements for Uniform Resource Names）。1997 年发布了 RFC 2141，其中规定了 URN 的语法。

As you can probably tell from that term, a URN is intended to label a resource based on its actual identity, rather than where it can be found. So, where a URL is like Joe Zachariah’s address, a URN would be his name. Or, as I gave as an example in the overview of URIs at the beginning of this chapter, a URN would be identifying a book based on its ISBN number rather than specifying which bookshelf it is on in a building.

> 从这个术语大概就能看出来，URN 旨在根据资源的实际身份而不是它所在的位置来标记资源。因此，如果说 URL 像是 Joe Zachariah 的住址，那么 URN 就是他的名字。或者，正如我在本章开头的 URI 概述中所举的例子，URN 就像是根据 ISBN 号来标识一本书，而不是指定它在某栋大楼的哪一个书架上。

To be useful in identifying a particular resource, it is necessary that a URN be globally unique, and that’s not always as simple as it may at first appear. Consider human names, for example. Even though there is probably only one Charles Marlin Kozierok in the entire world, if your name is John Paul Smith or José Garcia, you likely share that name with thousands of others. This means using common names may not be sufficient for identifying human “resources,” and some other method might need to be devised.

> 为了能够有效地标识特定资源，URN 必须具有全球唯一性，而这并不总是像乍看之下那么简单。以人名为例，尽管全世界可能只有一个 Charles Marlin Kozierok，但如果你的名字叫 John Paul Smith 或 José Garcia，你可能与成千上万的人同名。这意味着使用普通姓名可能不足以标识人类“资源”，也许需要设计某种其他方法。

### URN Namespaces and Syntax / URN 命名空间与语法

There are many types of resources that URNs are intended to identify on the Internet, each of which may require a different form of naming. To allow URNs to represent many kinds of resources, numerous URN namespaces are defined.

> URN 旨在因特网上标识许多类型的资源，每种资源可能需要不同形式的命名。为了使 URN 能够表示多种资源，人们定义了许多 URN 命名空间。

A namespace is referenced using a unique string that tells the person or computer interpreting the URN what type of resource the URN identifies. The namespace also ensures the uniqueness of URNs, when a particular identifier might exist in more than one context. For example, both North American telephone numbers and ISBN numbers consist of ten digits, so a particular number such as 4167819249 could represent both a telephone number and a book number. The namespace identifier tells us what the number means when it is encountered in a URN.

> 命名空间通过一个唯一的字符串来引用，它告诉解释该 URN 的人或计算机这个 URN 标识的是什么类型的资源。当某个特定标识符可能存在于多个上下文中时，命名空间还能确保 URN 的唯一性。例如，北美电话号码和 ISBN 号都由十位数字组成，因此像 4167819249 这样的数字既可以表示电话号码，也可以表示书号。当在 URN 中遇到该数字时，命名空间标识符会告诉我们它的含义。

The general syntax of a URN is as follows:

> URN 的通用语法如下：

`URN:<namespace-ID>:<resource-identifier>`

For example, a book with the ISBN number 0-679-73669-7 could be represented as `URN:isbn:0-679-73669-7`. This string identifies that particular book uniquely, wherever it might happen to be in the world. Many other namespaces have also been defined to specify the URNs for other types of resources, such as documents on the Internet.

> 例如，ISBN 号为 0-679-73669-7 的书可以表示为 `URN:isbn:0-679-73669-7`。无论这本书身处世界何处，这个字符串都能唯一地标识它。此外还定义了许多其他命名空间，用于指定其他类型资源（如因特网上的文档）的 URN。

> **[Key Concept / 核心概念]** Where URLs specify a resource based on an access method and location, Uniform Resource Names (URNs) identify a resource by name. A URN consists of a namespace identifier that indicates what type of name it contains, and a resource identifier that specifies the individual resource within the context of that namespace.
>
> URL 根据访问方法和位置来指定资源，而统一资源名称（URN）则通过名称来标识资源。URN 由一个命名空间标识符（指示它包含的名称类型）和一个资源标识符（在该命名空间上下文中指定具体资源）组成。

### URN Resolution and Implementation Difficulties / URN 解析与实现难点

URNs are a more natural way of identifying resources, which gives them intuitive appeal. Despite this, URNs are still not widely used, even though they have been in development for more than a decade. The main reason for this is somewhat ironic: It is because URNs are independent of location! The very characteristic that provides URNs with identification advantages over URLs also makes URNs much harder to use practically, which has led to long delays in workable URN systems.

> URN 是一种更自然的资源标识方式，这赋予了它们直观的吸引力。尽管如此，即使已经开发了十多年，URN 仍然没有得到广泛使用。其主要原因颇具讽刺意味：正是因为 URN 独立于位置！恰恰是这一使 URN 在标识方面优于 URL 的特性，也使 URN 在实际使用中变得困难得多，从而导致可行的 URN 系统迟迟未能普及。

To understand the problem, consider the example `URN:isbn:0-679-73669-7`. This uniquely identifies a particular book, and will always refer to it no matter where the book may be, unlike a URL. The problem is that while the URL equivalent tells us how to actually find this book, the URN does not. The same thing goes for our previous human example: Identifying Joe Xavier Zachariah by his name is more sensible than identifying him as the man living at 44 Glendale Crescent in Sydney, Australia, but at least with the latter, we know where Joe is!

> 为了理解这个问题，请考虑示例 `URN:isbn:0-679-73669-7`。与 URL 不同，它唯一地标识了一本特定的书，并且无论这本书在哪里，它都永远指向这本书。问题在于，等效的 URL 会告诉我们如何实际找到这本书，而 URN 却不会。我们前面关于人的例子也是如此：用名字标识 Joe Xavier Zachariah 比把他标识为住在澳大利亚悉尼 Glendale Crescent 44 号的男人更合理，但至少通过后者，我们知道 Joe 在哪里！

In order for URNs to be useful on an internetwork, they require an additional mechanism for translating a simple URN identification string into a particular location and/or access method. In other words, we need to be able to change a URN into the equivalent of a URL, so that the resource can be found. This requirement is analogous to the problem of resolving Internet DNS domain names into IP addresses, and the same term is used to describe it: URN resolution.

> 为了使 URN 在互联网络上发挥作用，需要一种额外的机制将简单的 URN 标识字符串转换为特定的位置和/或访问方法。换句话说，我们需要能够将 URN 转换为等效的 URL，以便能够找到该资源。这一要求类似于将因特网 DNS 域名解析为 IP 地址的问题，并且使用了相同的术语来描述它：URN 解析（URN resolution）。

Ideally, we want to be able to use some sort of technique where we specify the name Joe Xavier Zachariah, and we are told where Joe is so we can find him. Or, we provide the string `URN:isbn:0-679-73669-7`, and we are provided with a list of libraries or other places where the book can be found. The power of URNs can also be taken advantage of in such a system, by having the resolution system specify the location of a copy of the resource that is closest (in terms of network distance, cost, or other measurements) to the entity making the request.

> 理想情况下，我们希望能够使用某种技术，只要指定名字 Joe Xavier Zachariah，就能得知 Joe 的位置以便找到他；或者提供字符串 `URN:isbn:0-679-73669-7`，就能得到一份可以找到该书的图书馆或其他地点列表。在这种系统中还可以充分利用 URN 的威力，让解析系统返回距离发出请求的实体最近（按网络距离、成本或其他指标衡量）的那个资源副本的位置。

However, setting up URN resolution mechanisms is a nontrivial task. The matter of URN resolution has been the subject of much of the work on URNs over the past decade. RFC 2483, “URI Resolution Services Necessary for URN Resolution,” was published in 1999 and discusses some of the important issues in URN resolution. In October 2002, a series of RFCs, 3401 to 3405, defined a new system called the Dynamic Delegation Discovery System (DDDS) that was designed not just to resolve URNs, but to handle the entire class of resolution problems where an identifier is given and the output is information about where to get more information about that identifier. RFC 3406 was published at the same time, providing more information about URN namespaces.

> 然而，建立 URN 解析机制并非易事。在过去十年中，URN 解析问题一直是 URN 大量研究工作的主题。1999 年发布的 RFC 2483《URN 解析所需的 URI 解析服务》（URI Resolution Services Necessary for URN Resolution）讨论了 URN 解析中的一些重要问题。2002 年 10 月，RFC 3401 至 3405 系列文档定义了一个名为动态委派发现系统（DDDS）的新系统，该系统不仅用于解析 URN，还用于处理这样一整类解析问题：给定一个标识符，输出有关从何处获取该标识符更多信息的信息。同时发布的 RFC 3406 则提供了有关 URN 命名空间的更多信息。

> **[Key Concept / 核心概念]** Since URNs identify resources by name rather than location, they are a more natural way of identifying resources than using URLs. Unfortunately, this advantage is also a disadvantage, since URNs don’t, by themselves, provide a user with the necessary information to find the resource so it can be used. A process of URN resolution must be performed to transform the URN into a set of information that allows the resource to be accessed.
>
> 由于 URN 通过名称而不是位置来标识资源，因此它们是比使用 URL 更自然的资源标识方式。不幸的是，这个优点同时也是缺点，因为 URN 本身并不向用户提供找到该资源以便使用的必要信息。必须执行 URN 解析过程，将 URN 转换为允许访问该资源的一组信息。

Although progress on URNs has been slow, it has been steady. While it may yet be a few years before URNs are widely used, I believe it is likely that they will play an increasingly prominent role in identifying resources on the Internet in the future.

> 尽管 URN 的进展缓慢，但一直很稳步。虽然可能还需要几年时间 URN 才能得到广泛使用，但我相信，未来它们很可能会在因特网资源标识中扮演越来越重要的角色。

# Chapter 71: File and Message Transfer Overview and Application Categories / 第 71 章：文件与消息传输概述及应用类别

The purpose of networking applications is to allow different types of information to be sent between networked devices. In the world of computers, information is most often arranged into discrete units called files. When those files are created specifically for the purpose of communication, they are often called messages.

> 网络应用程序的目的是允许不同类型的信息在联网设备之间发送。在计算机世界中，信息最常被组织成称为“文件”的离散单元。当这些文件专门为通信目的而创建时，它们通常被称为“消息”。

Transferring files and messages between networked computers is the most basic type of network communication. For this reason, it would not be an exaggeration to say that file and message transfer applications may be the most important class of internetworking applications. Some of the members of this group are so common that many people use them every day without even thinking about it.

> 在联网计算机之间传输文件和消息是最基本的网络通信类型。因此，毫不夸张地说，文件和消息传输应用程序可能是互联网应用中最重要的一类。该组中的某些成员非常常见，以至于许多人每天都在使用它们，甚至习以为常、毫无察觉。

In this brief introductory chapter, I take a general look at the concepts behind file and message transfer, and how different applications treat them. I begin with a discussion of the general concept behind files, then discuss the categories of applications that use them, contrasting message transfer with file transfer.

> 在这个简短的介绍性章节中，我将总体探讨文件和消息传输背后的概念，以及不同的应用程序如何处理它们。我将从文件的一般概念开始讨论，然后介绍使用它们的应用程序类别，并将消息传输与文件传输进行对比。

## File Concepts / 文件概念

To understand the file and message transfer applications, let’s first take a quick step back to look at the fundamental concept of a file. Simply put, a file is just a collection of information that is treated as a single unit by a computer system. Files are stored in directories or folders in a file system. In modern computers, files are normally expressed as a sequence of bytes or characters, and each file is read, written, copied, or otherwise manipulated as an independent object. In addition to the data it contains, each file has associated with it file attributes that describe it.

> 为了理解文件和消息传输应用程序，让我们先退一步，快速回顾一下文件的基本概念。简单地说，文件就是计算机系统将其作为单个单元处理的信息集合。文件存储在文件系统的目录或文件夹中。在现代计算机中，文件通常表示为字节或字符序列，每个文件都作为独立的对象进行读取、写入、复制或其他操作。除了包含的数据外，每个文件还关联有描述它的文件属性。

For our purposes, the critical characteristic of a file is that it is a self-contained object carrying arbitrary information. Since files are the building blocks of information in computer systems, it’s no surprise that the transfer of information in networking was originally defined in terms of the movement of files. Some of the protocols describing how to transfer files predate all of the modern protocols in the lower levels of TCP/IP, including Internet Protocol version 4 (IPv4), the Transmission Control Protocol (TCP), and the User Datagram Protocol (UDP). It’s not the case that file transfer was an early application of internetworking, but that internetworking was invented in large part to permit file transfer!

> 就我们的目的而言，文件的关键特征在于它是一个携带任意信息的自包含对象。既然文件是计算机系统中信息的基本构建块，那么网络中的信息传输最初被定义为文件的移动也就不足为奇了。描述如何传输文件的某些协议，甚至早于 TCP/IP 底层的所有现代协议，包括网际协议第 4 版（IPv4）、传输控制协议（TCP）和用户数据报协议（UDP）。与其说文件传输是互联网的早期应用，不如说互联网在很大程度上就是为了实现文件传输而发明的！

## Application Categories / 应用类别

Files in modern computing systems are inherently designed to be generic; they can contain any type of information. The significance of the contents of a file depends entirely on the user or software program that examines it. The TCP/IP file and message transfer protocols have in common the notion of moving files from one computer to another. Where they differ is in how the files are handled and processed. There are two basic approaches: file transfer and message transfer.

> 现代计算系统中的文件在本质上是通用的；它们可以包含任何类型的信息。文件内容的意义完全取决于查看它的用户或软件程序。TCP/IP 文件和消息传输协议的共同点在于将文件从一台计算机移动到另一台计算机。它们的不同之处在于处理和加工文件的方式。共有两种基本方法：文件传输和消息传输。

### General File Transfer Applications / 通用文件传输应用

General transfer applications normally treat files as a “black box,” moving them from place to place and paying little or no attention to what the files contain. The TCP/IP File Transfer Protocol (FTP) and Trivial File Transfer Protocol (TFTP) fall into this category. FTP has been around in one form or another for more than 30 years now and is still widely used.

> 通用传输应用程序通常将文件视为一个“黑盒”，将它们从一个地方移动到另一个地方，几乎不关心或完全不关心文件的内容。TCP/IP 文件传输协议（FTP）和简单文件传输协议（TFTP）属于这一类别。FTP 以某种形式已经存在了 30 多年，至今仍被广泛使用。

### Message Transfer Applications / 消息传输应用

Other TCP/IP applications work with particular types of files, processing and interpreting them in various ways. These files are usually designed for the specific purpose of communication, and are thus called messages; these applications allow users to construct, send, and receive messages that fit a particular message format. There are several prominent TCP/IP messaging applications we’ll examine in this book.

> 其他 TCP/IP 应用程序处理特定类型的文件，并以各种方式对它们进行处理和解释。这些文件通常专为通信目的而设计，因此被称为“消息”；这些应用程序允许用户构造、发送和接收符合特定消息格式的消息。本书将探讨几种著名的 TCP/IP 消息传输应用。

#### Electronic Mail (Email) / 电子邮件（Email）

Email is a system that allows users to exchange “letters” (in fact, any type of document) in a manner equivalent to the conventional postal system, but with the advantages of great speed and simplicity. Email has not replaced regular mail entirely, but many people now use it for the vast majority of their correspondence.

> 电子邮件是一种允许用户以类似于传统邮政系统的方式交换“信件”（实际上是任何类型的文档）的系统，但它具有速度快、操作简单的优势。电子邮件尚未完全取代常规信件，但许多人现在用它来处理绝大多数往来信函。

#### Network News (Usenet) / 网络新闻（Usenet）

Usenet is an application that is like email in that it allows users to send messages. However, while email is normally used to allow a message to be sent to one user or a small number of recipients, network news is a way for thousands of users to share messages on various topics.

> Usenet 是一种类似于电子邮件的应用程序，它也允许用户发送消息。然而，电子邮件通常用于将消息发送给一个用户或少数收件人，而网络新闻则是一种供数千名用户就各种主题共享消息的方式。

Any user can contribute a message that can be seen by others, any of whom can respond. Unlike the case with email, recipients do not need to be explicitly identified, which makes network news far more suitable to communication among large groups of people who may not even know each other. This was one of the first TCP/IP applications to create something like an electronic bulletin board: an online community.

> 任何用户都可以发布一条供他人查看的消息，而任何人都可以对此作出回应。与电子邮件不同，无需明确指定收件人，这使得网络新闻更加适合互不相识的大群体之间的交流。它是最早创建出类似电子公告板（即在线社区）的 TCP/IP 应用程序之一。

#### Hypertext (World Wide Web) / 超文本（万维网）

You probably don’t even need me to explain what the World Wide Web is, such is its great significance in modern internetworking. Hypertext moves the idea of messaging beyond the simple exchange of text messages or plain files to the notion of rich messages that can contain a variety of types of information. This includes text, graphics, multimedia, and embedded files.

> 你大概甚至不需要我解释什么是万维网，因为它在现代互联网中的意义如此重大。超文本将消息传递的理念从简单地交换文本消息或普通文件，提升到了可以包含多种类型信息的富消息概念，其中包括文本、图像、多媒体和嵌入文件。

Most important, hypertext allows one document to be linked to another, forming the web of related documents that led to the name World Wide Web. The Web is almost certainly the single most important TCP/IP application, used daily by millions of people.

> 最重要的是，超文本允许一个文档链接到另一个文档，从而形成相互关联的文档网，“万维网”（World Wide Web）之名由此而来。Web 几乎可以肯定是最重要的单个 TCP/IP 应用程序，每天都有数百万人使用它。

## The Merging of File and Message Transfer Methods / 文件传输与消息传输方法的融合

In recent years, a number of developments have caused the lines between applications that transfer files and applications that transfer messages to become greatly blurred. Email is no longer limited to simple text messages; it can now be used to carry general files by encoding them into text form using special methods, and even to carry hypertext documents. World Wide Web clients (browsers) continue to be enhanced to let them access other types of servers and files, and can also be used for general file transfer.

> 近年来，一系列发展使得传输文件的应用程序与传输消息的应用程序之间的界限变得非常模糊。电子邮件不再局限于简单的文本消息；它现在可以通过特殊方法将通用文件编码为文本形式来携带它们，甚至可以携带超文本文档。万维网客户端（浏览器）也在不断增强，使其能够访问其他类型的服务器和文件，并且也可以用于通用文件传输。

These developments mean even more functionality and flexibility for the TCP/IP user—and a bit more care required on the part of you, the TCP/IP learner.

> 这些发展为 TCP/IP 用户带来了更强的功能和更大的灵活性——同时也需要作为 TCP/IP 学习者的你多加留意。

> **[Key Concept / 核心概念]** One of the most important groups of TCP/IP applications is the one that enables files to be moved between devices on an internetwork: file and message transfer applications. This group contains many of the common applications that TCP/IP users employ every day to communicate. It can be broken into two main categories: general file transfer applications that are used to move any type of file between devices, and message transfer applications, which allow different types of communication using special file types, such as electronic-mail messages or hypertext files.
>
> TCP/IP 应用程序中最重要的类别之一，是能够在互联网络设备之间移动文件的应用程序：文件和消息传输应用程序。该组包含 TCP/IP 用户每天用来通信的许多常见应用程序。它可以分为两大类：用于在设备之间移动任何类型文件的通用文件传输应用程序，以及使用特殊文件类型（如电子邮件消息或超文本文件）实现不同类型通信的消息传输应用程序。
