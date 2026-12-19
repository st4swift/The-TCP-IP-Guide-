# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第九部分：其他文件与消息传输应用（Usenet/NNTP 与 Gopher）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-9: Other File and Message Transfer Applications (Usenet/NNTP & Gopher) — Chapters 85–86 (pp. 1470–1509)

## Table of Contents / 目录

- [Part III-9: Other File and Message Transfer Applications / 第 III-9 部分：其他文件与消息传输应用](#part-iii-9-other-file-and-message-transfer-applications-第-iii-9-部分其他文件与消息传输应用)
- [Chapter 85: Usenet (Network News) and the TCP/IP Network News Transfer Protocol (NNTP) / 第 85 章：Usenet（网络新闻）与 TCP/IP 网络新闻传输协议（NNTP）](#chapter-85-usenet-network-news-and-the-tcpip-network-news-transfer-protocol-nntp-第-85-章usenet网络新闻与-tcpip-网络新闻传输协议nntp)
  - [Usenet Overview, History, and Operation / Usenet 概述、历史与运作](#usenet-overview-history-and-operation-usenet-概述历史与运作)
    - [History of Usenet / Usenet 的历史](#history-of-usenet-usenet-的历史)
    - [Usenet Operation and Characteristics / Usenet 的运作与特点](#usenet-operation-and-characteristics-usenet-的运作与特点)
    - [Usenet Transport Methods / Usenet 传输方式](#usenet-transport-methods-usenet-传输方式)
  - [Usenet Communication Model / Usenet 通信模型](#usenet-communication-model-usenet-通信模型)
    - [Usenet’s Public Distribution Orientation / Usenet 的公开分发导向](#usenets-public-distribution-orientation-usenet-的公开分发导向)
    - [Usenet Communication Process / Usenet 通信过程](#usenet-communication-process-usenet-通信过程)
    - [Message Propagation and Server Organization / 消息传播与服务器组织](#message-propagation-and-server-organization-消息传播与服务器组织)
  - [Usenet Addressing: Newsgroups / Usenet 寻址：新闻组](#usenet-addressing-newsgroups-usenet-寻址新闻组)
    - [The Usenet Newsgroup Hierarchies / Usenet 新闻组层次结构](#the-usenet-newsgroup-hierarchies-usenet-新闻组层次结构)
    - [The “Big Eight” Newsgroup Hierarchies / “八大”新闻组层次结构](#the-big-eight-newsgroup-hierarchies-八大新闻组层次结构)
    - [Alt and Other Newsgroup Hierarchies / Alt 与其他新闻组层次结构](#alt-and-other-newsgroup-hierarchies-alt-与其他新闻组层次结构)
    - [Unmoderated and Moderated Newsgroups / 非审核与审核新闻组](#unmoderated-and-moderated-newsgroups-非审核与审核新闻组)
    - [Cross-Posting to Multiple Newsgroups / 交叉发帖至多个新闻组](#cross-posting-to-multiple-newsgroups-交叉发帖至多个新闻组)
  - [Usenet Message Format and Special Headers / Usenet 消息格式与专用报头](#usenet-message-format-and-special-headers-usenet-消息格式与专用报头)
    - [Usenet Header Categories and Common Headers / Usenet 报头类别与常见报头](#usenet-header-categories-and-common-headers-usenet-报头类别与常见报头)
    - [Additional Usenet Headers / 其他 Usenet 报头](#additional-usenet-headers-其他-usenet-报头)
    - [Usenet MIME Messages / Usenet MIME 消息](#usenet-mime-messages-usenet-mime-消息)
  - [NNTP Overview and General Operation / NNTP 概述与一般运作](#nntp-overview-and-general-operation-nntp-概述与一般运作)
  - [NNTP Interserver Communication Process: News Article Propagation / NNTP 服务器间通信过程：新闻文章传播](#nntp-interserver-communication-process-news-article-propagation-nntp-服务器间通信过程新闻文章传播)
    - [The Usenet Server Structure / Usenet 服务器结构](#the-usenet-server-structure-usenet-服务器结构)
    - [Basic NNTP Propagation Methods / 基本 NNTP 传播方法](#basic-nntp-propagation-methods-基本-nntp-传播方法)
    - [Article Propagation Using the Push Model / 使用推模式传播文章](#article-propagation-using-the-push-model-使用推模式传播文章)
    - [Improving Propagation Efficiency with Streaming Mode / 使用流模式提高传播效率](#improving-propagation-efficiency-with-streaming-mode-使用流模式提高传播效率)
    - [Article Propagation Using the Pull Model / 使用拉模式传播文章](#article-propagation-using-the-pull-model-使用拉模式传播文章)
  - [NNTP Client-Server Communication Process: News Posting and Access / NNTP 客户端-服务器通信过程：新闻发布与访问](#nntp-client-server-communication-process-news-posting-and-access-nntp-客户端-服务器通信过程新闻发布与访问)
    - [News Posting, Access, and Reading / 新闻发布、访问与阅读](#news-posting-access-and-reading-新闻发布访问与阅读)
    - [News Access Methods / 新闻访问方法](#news-access-methods-新闻访问方法)
    - [Other Client/Server Functions / 其他客户端/服务器功能](#other-clientserver-functions-其他客户端服务器功能)
    - [Article Threading / 文章线索化](#article-threading-文章线索化)
  - [NNTP Commands and Command Extensions / NNTP 命令与命令扩展](#nntp-commands-and-command-extensions-nntp-命令与命令扩展)
    - [Command Syntax / 命令语法](#command-syntax-命令语法)
    - [Base Command Set / 基本命令集](#base-command-set-基本命令集)
    - [NNTP Command Extensions / NNTP 命令扩展](#nntp-command-extensions-nntp-命令扩展)
    - [NNTP Transport Extensions / NNTP 传输扩展](#nntp-transport-extensions-nntp-传输扩展)
    - [NNTP Newsreader Extensions / NNTP 新闻阅读器扩展](#nntp-newsreader-extensions-nntp-新闻阅读器扩展)
    - [Other NNTP Extensions / 其他 NNTP 扩展](#other-nntp-extensions-其他-nntp-扩展)
  - [NNTP Status Responses and Response Codes / NNTP 状态响应与响应代码](#nntp-status-responses-and-response-codes-nntp-状态响应与响应代码)
- [Chapter 86: Gopher Protocol (Gopher) / 第 86 章：Gopher 协议（Gopher）](#chapter-86-gopher-protocol-gopher-第-86-章gopher-协议gopher)
  - [Gopher Overview and General Operation / Gopher 概述与一般操作](#gopher-overview-and-general-operation-gopher-概述与一般操作)
    - [Information Storage on Gopher Servers / Gopher 服务器上的信息存储](#information-storage-on-gopher-servers-gopher-服务器上的信息存储)
    - [Gopher Client/Server Operation / Gopher 客户端/服务器操作](#gopher-clientserver-operation-gopher-客户端服务器操作)
    - [Important Differences Between Gopher and the Web / Gopher 与 Web 之间的重要区别](#important-differences-between-gopher-and-the-web-gopher-与-web-之间的重要区别)
    - [Gopher’s Role in the Modern Internet / Gopher 在现代互联网中的角色](#gophers-role-in-the-modern-internet-gopher-在现代互联网中的角色)

### List of Figures / 插图目录

- Figure 85-1: Usenet (network news) communication model / 图 85-1：Usenet（网络新闻）通信模型
- Figure 85-2: Usenet newsgroup hierarchies / 图 85-2：Usenet 新闻组层次结构
- Figure 85-3: NNTP article propagation using the push model / 图 85-3：使用推模式的 NNTP 文章传播
- Figure 85-4: NNTP full newsgroup retrieval process / 图 85-4：NNTP 完整新闻组检索过程

---
# Part III-9: Other File and Message Transfer Applications / 第 III-9 部分：其他文件与消息传输应用

The previous three parts of this book have examined several of the most widely used TCP/IP file and message transfer protocols: the File Transfer Protocol (FTP), the Trivial File Transfer Protocol (TFTP), electronic mail (email), and the World Wide Web. Ofcourse, hundreds of other applications are in use on the Internet today, and we couldn’t possibly examine them all here. However, there are a couple of other protocols that are considered part of the group of classic applications of TCP/IP like FTP, email, and the Web that I feel are worth discussing.

> 本书的前三个部分探讨了几种应用最为广泛的 TCP/IP 文件与消息传输协议：文件传输协议（FTP）、简单文件传输协议（TFTP）、电子邮件（email）以及万维网（World Wide Web）。当然，如今互联网上还有数百种其他应用在使用，我们不可能在这里逐一探讨。不过，还有另外几个协议与 FTP、电子邮件和万维网一样，被视为 TCP/IP 经典应用群的一部分，我认为值得讨论一下。

This part contains two chapters that cover these other file and message transfer applications. The first chapter describes Usenet (network news), which is one of the original methods of group communication on the Internet. The second chapter describes the Gopher protocol, which while no longer widely used today is worth a brief discussion, especially due to its role as a historical precursor of the Web.

> 本部分包含两章，介绍这些其他的文件与消息传输应用。第一章介绍 Usenet（网络新闻），它是互联网上最早的群组通信方式之一。第二章介绍 Gopher 协议，尽管如今已不再广泛使用，但仍值得简要讨论，尤其是因为它是万维网的历史前身。

# Chapter 85: Usenet (Network News) and the TCP/IP Network News Transfer Protocol (NNTP) / 第 85 章：Usenet（网络新闻）与 TCP/IP 网络新闻传输协议（NNTP）

Electronic mail (email) is one of the stalwarts of message transfer on the modern Internet, but it is really designed only for communication within a relatively small group of specific users. There are many situations in which email is not ideally suited, such as when information needs to be shared among a large number of participants, not all of whom may necessarily even know each other. One classic example of this is sharing news. In this case, the person providing news often wants to make it generally available to anyone who is interested, rather than specifying a particular set of recipients.

> 电子邮件（email）是现代互联网上消息传输的中坚力量之一，但它实际上只适用于相对较小的特定用户群体之间的通信。在许多情况下，电子邮件并不十分合适，例如当信息需要在大量参与者之间共享，且这些参与者彼此之间未必相互认识时。一个经典的例子就是分享新闻。在这种情况下，提供新闻的人通常希望任何感兴趣的人都能普遍获取该新闻，而不是指定一组特定的收件人。

For distributing news and other types of general information over internetworks, a messaging system called both Usenet and network news was created. Like email, this application allows messages to be written and read by large numbers of users. However, it is designed using a very different model than email—one that is focused on public sharing and feedback. In Usenet, anyone can write a message that can be read by any number of recipients, and anyone can respond to messages written by others. Usenet was one of the first widely deployed internetwork-based group communication applications, and it has grown into one of the largest online communities in the world, used by millions of people for sharing information, asking questions, and discussing thousands of different topics.

> 为了在互联网络上分发新闻和其他类型的通用信息，人们创建了一个既称为 Usenet 又称为网络新闻（network news）的消息系统。与电子邮件一样，该应用允许大量用户编写和阅读消息。然而，它的设计采用了一种与电子邮件截然不同的模型——一种专注于公开共享和反馈的模型。在 Usenet 中，任何人都可以编写一条消息供任意数量的接收者阅读，而且任何人都可以回复他人编写的消息。Usenet 是最早广泛部署的基于互联网络的群组通信应用之一，如今已发展成为世界上最大的在线社区之一，数百万人用它来分享信息、提出问题以及讨论数以千计的不同主题。

In this chapter, I describe Usenet and network news in detail, discussing how they are used and how they work. I provide an overview and history of Usenet, a high-level look at its model of communication and how messages are created and manipulated, an explanation of Usenet newsgroups, and a description of the Usenet message format and headers. Then I provide a detailed description of the operation of the Network News Transfer Protocol (NNTP), the means used for transferring messages on modern Usenet. Starting as usual with an overview of the protocol, I then explain the two fundamentals ways that NNTP is used: for the propagation of news articles between servers and for client article posting and access. From there, I move on to the technical details of NNTP commands, command extensions, responses, and response codes.

> 在本章中，我将详细介绍 Usenet 和网络新闻，讨论它们的使用方式和工作原理。我将提供 Usenet 的概述和历史、对其通信模型以及消息如何创建和处理的宏观介绍、对 Usenet 新闻组的解释，以及对 Usenet 消息格式和报头的描述。随后，我将详细阐述网络新闻传输协议（NNTP）的运作方式，这是现代 Usenet 上用于传输消息的手段。按照惯例，我将先概述该协议，然后解释 NNTP 的两种基本用途：在服务器之间传播新闻文章，以及供客户端发帖和访问文章。接下来，我将进一步介绍 NNTP 命令、命令扩展、响应和响应码的技术细节。

> **[Background Information / 背景信息]** Several aspects of how Usenet works are closely related to the standards and techniques used for email. If you have not read Part III-7, which covers email, I suggest that you at least review the overview of the email system in Chapter 74 and the discussion of the email message format in Chapter 76, since Usenet messages are based on the RFC 822 email message standard.
>
> Usenet 的多个工作原理方面与电子邮件所使用的标准和技术密切相关。如果你还没有阅读涵盖电子邮件的第 III-7 部分，建议至少回顾一下第 74 章中对电子邮件系统的概述，以及第 76 章中对电子邮件消息格式的讨论，因为 Usenet 消息是基于 RFC 822 电子邮件消息标准的。

## Usenet Overview, History, and Operation / Usenet 概述、历史与运作

Where email is the modern equivalent of the handwritten letter or the interoffice memo, Usenet is the updated version of the company newsletter, the cafeteria bulletin board, the coffee break chat, and the watercooler gossip session, all rolled into one. Spread worldwide over the Internet, Usenet newsgroup messages provide a means for people with common interests to form online communities to discuss happenings, solve problems, and provide support to each other, as well as to engage in plain old socializing and entertainment.

> 如果说电子邮件相当于现代的手写信件或办公室内部备忘录，那么 Usenet 就是公司通讯、食堂布告栏、茶歇闲聊和饮水机旁八卦聚会的集大成升级版。Usenet 新闻组消息通过互联网遍布全球，为有着共同兴趣的人们提供了一种组建在线社区的方式，用来讨论时事、解决问题、互相支持，以及进行纯粹的社交和娱乐。

We are by nature both highly social and creative animals, and as a result, we are always finding new ways to communicate. It did not take long after computers were first connected together for it to be recognized that those interconnections provided the means to link together people as well. The desire to use computers to create an online community led to the creation of Usenet more than two decades ago.

> 我们天性中既高度社会化又富有创造力，因此总是在寻找新的交流方式。在计算机首次互连后不久，人们就意识到这些互连也为将人联系在一起提供了途径。二十多年前，利用计算机创建在线社区的愿望催生了 Usenet。

### History of Usenet / Usenet 的历史

Like almost everything associated with networking, Usenet had very humble beginnings. In 1979, Tom Truscott was a student at Duke University in North Carolina, and he spent the summer as an intern at Bell Laboratories, the place where the UNIX operating system was born. He enjoyed the experience so much that when he returned to school that autumn, he missed the intensive UNIX environment at Bell Labs. He used the Unix-to-Unix Copy Protocol (UUCP) to send information from his local machine to other machines and vice versa, including establishing electronic connectivity back to Bell Labs.

> 就像几乎所有与网络相关的事物一样，Usenet 的起步也非常朴素。1979 年，汤姆·特拉斯科特（Tom Truscott）是北卡罗来纳州杜克大学的一名学生，他在那个夏天前往 UNIX 操作系统的诞生地贝尔实验室实习。他非常享受这段经历，以至于秋季返校后十分怀念贝尔实验室浓厚的 UNIX 环境。于是他使用 Unix 到 Unix 复制协议（UUCP）在本地机器与其他机器之间双向发送信息，包括建立回连到贝尔实验室的电子连接。

Building on this idea, Truscott and a fellow Duke student, Jim Ellis, teamed up with other UNIX enthusiasts at Duke and the nearby University of North Carolina (UNC) at Chapel Hill, to develop the idea of an online community. The goal was to create a system where students could use UNIX to write and read messages, to allow them to obtain both technical help and maintain social contacts. They designed the system based on an analogy to an online newsletter that was open to all users of a connected system. To share information, messages were posted to newsgroups, where any user could access the messages to read them and respond to them.

> 在这一想法的基础上，特拉斯科特和杜克大学的同学吉姆·埃利斯（Jim Ellis）与杜克大学以及附近的北卡罗来纳大学教堂山分校（UNC）的其他 UNIX 爱好者合作，发展了在线社区的构想。其目标是创建一个系统，让学生能够使用 UNIX 编写和阅读消息，既能获得技术帮助，又能保持社交联系。他们以面向所有互连系统用户开放的在线通讯为类比来设计这个系统。为了分享信息，消息被发布到新闻组（newsgroup）中，任何用户都可以访问这些消息、阅读它们并进行回复。

The early work at Duke and UNC resulted in the development of both the initial message format and the software for the earliest versions of this system, which became known both as network news (net news) and Usenet (a contraction of User’s network). At first, the system had just two computers, sharing messages posted in a pair of different newsgroups. The value of the system was immediately recognized, however, and soon many new sites were added to the system. These sites were arranged in a structure to allow messages to be efficiently passed using direct UUCP connections. The software used for passing news articles also continued to evolve and become more capable, as did the software for reading and writing articles.

> 杜克大学和北卡罗来纳大学的早期工作促成了初始消息格式和该系统最早版本软件的开发，这一系统后来既被称为网络新闻（network news，简称 net news），也被称为 Usenet（User’s network 的缩写）。起初，该系统只有两台计算机，共享发布在两个不同新闻组中的消息。然而，该系统的价值很快得到了认可，不久就有许多新站点加入其中。这些站点被组织成一定的结构，以便通过直接的 UUCP 连接高效地传递消息。用于传递新闻文章的软件以及用于阅读和编写文章的软件也在不断演进，功能越来越强大。

The newsgroups themselves also changed over time. Many new newsgroups were created, and a hierarchical structure was defined to help keep the newsgroups organized in a meaningful way. As more sites and users joined Usenet, more areas of interest were identified. Today, there are a staggering number of Usenet newsgroups: more than 100,000. While many of these groups are not used, many thousands of active ones discuss nearly every topic imaginable—from space exploration, to cooking, to biochemistry, to PC troubleshooting, to raising horses. There are also regional newsgroups devoted to particular areas; for example, there is a set of newsgroups for discussing events in Canada and another for discussing happenings in the New York area, and so on.

> 新闻组本身也随着时间的推移而发生了变化。许多新的新闻组被创建出来，并且定义了一种层次结构，以帮助以有意义的方式组织这些新闻组。随着越来越多的站点和用户加入 Usenet，更多的兴趣领域被确定下来。如今，Usenet 新闻组的数量惊人：超过了 100,000 个。虽然其中许多组并未被使用，但仍有数千个活跃的新闻组在讨论几乎所能想象到的每一个主题——从太空探索、烹饪、生物化学、PC 故障排除到养马。此外还有专门面向特定地区的区域性新闻组；例如，有一组用于讨论加拿大事件的新闻组，另一组用于讨论纽约地区动态的新闻组，等等。

### Usenet Operation and Characteristics / Usenet 的运作与特点

Usenet begins with a user writing a message to be distributed. After the message is posted to say, the group on TCP/IP networking, it is stored on that user’s local news server, and special software sends copies of it to other connected news servers. The message eventually propagates around the world, where anyone who chooses to read the TCP/IP networking newsgroup can see the message.

> Usenet 的运作始于用户编写一条待分发的消息。当消息被发布到例如关于 TCP/IP 网络的新闻组后，它会被存储在该用户的本地新闻服务器上，随后专用软件会将其副本发送到其他已连接的新闻服务器。该消息最终会传播到世界各地，任何选择阅读 TCP/IP 网络新闻组的人都可以看到它。

The real power of Usenet is that after reading a message, any user can respond to it on the same newsgroup. Like the original message, the reply will propagate to each connected system, including the one used by the author of the original message. This makes Usenet very useful for sharing information about recent happenings, for social discussions, and especially for receiving assistance with problems, such as resolving technical glitches or getting help with a diet program.

> Usenet 真正的强大之处在于，任何用户在阅读消息后，都可以在同一个新闻组中予以回复。与原始消息一样，该回复也会传播到每一个已连接的系统，包括原始消息作者所使用的系统。这使得 Usenet 非常适合分享近期发生的信息、进行社交讨论，尤其是就各类问题寻求帮助，比如解决技术故障或获取饮食计划方面的建议。

What is particularly interesting about Usenet is that it is not a formalized system in any way, and it is not based on any formally defined standards. It is a classic example of the development of a system in an entirely ad hoc manner: The software was created, people started using it, the software was refined, and things just took off from there. Certain standards have been written to codify how Usenet works—such as RFC 1036, which describes the Usenet message format—but these serve more as historical documents than as prescriptive standards.

> Usenet 特别有趣的一点在于，它无论从哪方面看都不是一个正式化的系统，也不基于任何正式定义的标准。它是系统完全以临时自发（ad hoc）方式发展起来的经典范例：软件被创建出来，人们开始使用它，软件得到改进，一切便由此蓬勃发展起来。虽然编写了某些标准来规范 Usenet 的运作方式——例如描述 Usenet 消息格式的 RFC 1036——但这些文档更多是作为历史记录，而非强制性标准。

There is likewise no central authority that is responsible for Usenet’s operation, even though new users often think there is one. Unlike a dial-up bulletin board system or Web-based forum, Usenet works simply by virtue of cooperation between sites; there is no manager in charge. For this reason, Usenet is sometimes called an anarchy, but this is not accurate. It isn’t the case that there are no rules. It is up to the managers of participating systems to make policy decisions such as which newsgroups to support. There are also certain dictatorial aspects of the system, in that only certain people (usually system administrators) can decide whether to create some kinds of new newsgroups. The system also has socialistic elements in that machine owners are expected to share messages with each other. So, the simplified political labels really don’t apply to Usenet.

> 同样，也没有一个中央权威机构负责 Usenet 的运作，尽管新用户经常以为存在这样一个机构。与拨号公告牌系统或基于 Web 的论坛不同，Usenet 仅仅依靠各站点之间的合作来运转；并没有一个负责统筹的管理者。因此，Usenet 有时被称为“无政府状态”，但这并不准确。并非完全没有规则。参与系统的管理员有权做出策略决定，例如支持哪些新闻组。该系统也有一定的“独裁”色彩，因为只有特定人员（通常是系统管理员）才能决定是否创建某些类型的新新闻组。该系统还带有“社会主义”元素，因为机器所有者应当彼此共享消息。所以，简化的政治标签其实并不适用于 Usenet。

Every community has a culture, and the same is true of online communities, including Usenet. There is an overall culture that prescribes acceptable behavior on Usenet, and also thousands of newsgroup-specific cultures in Usenet, each of which has evolved through the writings of thousands of participants over the years. There are even newsgroups devoted to explaining how Usenet itself operates, where you can learn about newbies (new users), netiquette (rules of etiquette for posting messages), and related subjects.

> 每个社区都有自己的文化，包括 Usenet 在内的在线社区也是如此。Usenet 既有规定整体可接受行为的总体文化，也有数千个各自独立的新闻组文化，每一种文化都是通过多年来数千名参与者的发文逐步演变而来的。甚至还有专门解释 Usenet 本身如何运作的新闻组，你可以在其中了解“新手”（newbies，即新用户）、“网络礼仪”（netiquette，即发帖礼仪规则）以及相关主题。

### Usenet Transport Methods / Usenet 传输方式

As I said earlier, Usenet messages were originally transported using UUCP, which was created to let UNIX systems communicate directly, usually using telephone lines. For many years, all Usenet messages were simply sent from machine to machine using computerized telephone calls (just as email once was). Each computer joining the network would connect to one already on Usenet and receive a feed of messages from it periodically. The owner of that computer had to agree to provide messages to other computers.

> 如前所述，Usenet 消息最初是使用 UUCP 传输的，UUCP 的设计目的是让 UNIX 系统能够直接通信，通常通过电话线进行。多年来，所有 Usenet 消息都只是通过计算机化的电话呼叫在机器之间传递（就像电子邮件曾经的做法一样）。每台加入网络的计算机都会连接到一台已在 Usenet 上的计算机，并定期从中接收消息馈送（feed）。该计算机的所有者必须同意向其他计算机提供消息。

Once TCP/IP was developed in the 1980s and the Internet grew to a substantial size and scope, it made sense to start using it to carry Usenet messages rather than UUCP. The Network News Transfer Protocol (NNTP) was developed specifically to describe the mechanism for communicating Usenet messages over theTransmission Control Protocol (TCP). It was formally defined in RFC 977, published in 1986, with NNTP extensions described in RFC 2980, published in October 2000.

> 一旦 TCP/IP 在 20 世纪 80 年代发展起来，且互联网成长到相当的规模和范围，开始使用它而不是 UUCP 来承载 Usenet 消息就显得顺理成章了。网络新闻传输协议（NNTP）正是专门为描述如何通过传输控制协议（TCP）传输 Usenet 消息的机制而开发的。它在 1986 年发布的 RFC 977 中得到正式定义，而 NNTP 扩展则在 2000 年 10 月发布的 RFC 2980 中进行了描述。

For many years, Usenet was carried using both NNTP and UUCP, but NNTP is now the mechanism used for the vast majority of Usenet traffic, and for this reason is the primary focus of my Usenet discussion. NNTP is employed not only to distribute Usenet articles to various servers, but also for other client actions, such as posting and reading messages. It is thus used for most of the steps in Usenet message communication.

> 多年来，Usenet 同时使用 NNTP 和 UUCP 进行传输，但如今绝大多数 Usenet 流量都使用 NNTP，因此 NNTP 是我讨论 Usenet 的主要焦点。NNTP 不仅用于将 Usenet 文章分发到各个服务器，还用于其他客户端操作，例如发布和阅读消息。因此，它被应用于 Usenet 消息通信的大多数步骤中。

> **[Note / 说明]** Many people often equate the Usenet system as a whole with the NNTP protocol that is used to carry Usenet messages on the Internet. They are not the same however; Usenet predates NNTP, which is simply a protocol for conveying Usenet messages.
>
> 许多人经常将整个 Usenet 系统等同于用于在互联网上承载 Usenet 消息的 NNTP 协议。然而，它们并不相同；Usenet 早于 NNTP 出现，NNTP 只是用于传输 Usenet 消息的一种协议。

It is because of the critical role of NNTP and the Internet in carrying messages in today’s Usenet that the concepts are often confused. It’s essential to remember, however, that Usenet does not refer to any type of physical network or internetworking technology; rather, it is a logical network of users. That logical network has evolved from UUCP data transfers to NNTP and TCP/IP, but Usenet itself is the same.

> 正是因为 NNTP 和互联网在当今 Usenet 消息传输中发挥着至关重要的作用，这两个概念才经常被混淆。然而，必须记住，Usenet 并不指代任何类型的物理网络或互联网络技术；相反，它是一个由用户组成的逻辑网络。这个逻辑网络已经从 UUCP 数据传输演进到了 NNTP 和 TCP/IP，但 Usenet 本身依然如故。

Today, Usenet faces competition from many other group messaging applications and protocols, including Web-based bulletin board systems and chat rooms. After a quarter of a century, however, Usenet has established itself and is used by millions of people every day. While to some, the primarily text-based medium seems archaic, it is a mainstay of global group communication and likely to continue to be so for many years to come.

> 如今，Usenet 面临着来自许多其他群组消息应用和协议的竞争，包括基于 Web 的公告牌系统和聊天室。然而，经过四分之一个世纪的发展，Usenet 已经站稳了脚跟，每天仍有数百万人在使用它。尽管在某些人看来，这种以文本为主的媒介显得有些古老，但它仍是全球群组通信的中流砥柱，并且很可能在未来许多年里继续如此。

> **[Key Concept / 核心概念]** One of the very first online electronic communities was set up in 1979 by university students who wanted to keep in touch and share news and other information. Today, Usenet (for User’s network), also called network news, has grown into a logical network that spans the globe. By posting messages to a Usenet newsgroup, people can share information ona variety of subjects of interest. Usenet was originally implemented in the form of direct connections established between participating hosts. Today, the Internet is the vehicle for message transport.
>
> 最早的在线电子社区之一由大学生于 1979 年建立，目的是保持联系并分享新闻和其他信息。如今，Usenet（User’s network 的缩写），也称为网络新闻，已经发展成为一个跨越全球的逻辑网络。通过向 Usenet 新闻组发布消息，人们可以分享各种感兴趣主题的信息。Usenet 最初是在参与主机之间建立直接连接的形式实现的。如今，互联网是消息传输的载体。

## Usenet Communication Model / Usenet 通信模型

When the students at Duke University decided to create their online community, email was already in wide use, and there were many mailing lists in operation as well. Email was usually transported using UUCP—the same method that Usenet was designed to employ—during these pre-Internet days. Then why not simply use email to communicate between sites?

> 当杜克大学的学生决定创建自己的在线社区时，电子邮件已经得到广泛应用，并且也有许多邮件列表在运行。在那个前互联网时代，电子邮件通常使用 UUCP 传输——这与 Usenet 设计采用的方式相同。那么，为什么不干脆直接用电子邮件在站点之间进行通信呢？

The main reason is that email is not designed to facilitate the creation of an online community where information can be easily shared in a group. The main issue with email in this respect is that only the individuals who are specified as recipients of a message can read it. There is no facility whereby someone can write amessage and put it in an open place where anyone who wants to can read it, analogous to posting a newsletter in a public place.

> 主要原因在于，电子邮件并非设计用来促进创建易于在群组内共享信息的在线社区。电子邮件在这方面的主要问题是，只有被指定为某条消息收件人的个人才能阅读它。它没有提供一种机制让某人编写消息并将其放在一个开放的地方供任何想看的人阅读，类似于在公共场所张贴通讯。

Another problem with email in large groups is related to efficiency. Consider that if you put 1,000 people on a mailing list, each message sent to that list must be duplicated and delivered 1,000 times. Early networks were limited in bandwidth and resources, so using email for wide-scale group communication was possible, but far from ideal.

> 电子邮件在大型群组中的另一个问题与效率有关。试想一下，如果你将 1,000 人放入一个邮件列表，发送到该列表的每条消息都必须被复制并投递 1,000 次。早期网络的带宽和资源有限，因此使用电子邮件进行大规模群组通信虽然可行，但远非理想方案。

> **[Key Concept / 核心概念]** While email can be used for group communications, it has two important limitations. First, a message must be specifically addressed to each recipient, making public messaging impossible. Second, each recipient requires delivery of a separate copy of the message, so sending a message to many recipients requires the use of a large number of resources.
>
> 虽然电子邮件可以用于群组通信，但它有两个重要的局限性。第一，消息必须明确地寻址给每一个收件人，这使得公开发布消息成为不可能。第二，每个收件人都需要投递一份单独的消息副本，因此向大量收件人发送消息需要消耗大量资源。

### Usenet’s Public Distribution Orientation / Usenet 的公开分发导向

To avoid the problems of using email for group messaging, Usenet was designed using a rather different communication and message-handling model than email. The defining difference between the Usenet communication model and that used for email is that Usenet message handling is oriented around the concept of public distribution, rather than private delivery to an individual user. This affects every aspect of how Usenet communication works, as follows:

> 为了避免使用电子邮件进行群组消息传递所带来的问题，Usenet 在设计上采用了一种与电子邮件截然不同的通信和消息处理模型。Usenet 通信模型与电子邮件通信模型之间的决定性区别在于，Usenet 的消息处理是围绕“公开分发”这一概念展开的，而不是面向单个用户的私密投递。这一点影响了 Usenet 通信运作的方方面面，具体如下：

- Addressing Messages are not addressed from a sender to any particular recipient or set of recipients, but rather to a group, which is identified with a newsgroup name.

> **寻址（Addressing）**：消息不是由发件人寻址给任何特定的收件人或收件人集合，而是寻址给一个群组，该群组由新闻组名称来标识。

- Storage Messages are not stored in individual mailboxes, but rather in a central location on a server, where any user of the server can access them.

> **存储（Storage）**：消息不是存储在个人邮箱中，而是存储在服务器上的一个中心位置，该服务器的任何用户都可以访问它们。

- Delivery Messages are not conveyed from the sender’s system to the recipient’s system, but rather are spread over the Internet to all connected systems so anyone can read them.

> **投递（Delivery）**：消息不是从发件人的系统传递到收件人的系统，而是通过互联网传播到所有已连接的系统，以便任何人都可以阅读它们。

### Usenet Communication Process / Usenet 通信过程

To help illustrate in more detail how Usenet communication works, let’s take a look at the steps involved in writing, transmitting, and reading a typical Usenet message (also called an article—the terms are used interchangeably). Let’s suppose the process begins with a user, Ellen, posting a request for help with a sick horse to the newsgroup misc.rural. Since she is posting the message, she would be known as the message poster. Simplified, the steps in the process (illustrated in Figure 85-1) are as follows:

> 为了更详细地说明 Usenet 通信是如何运作的，我们来看一下编写、传输和阅读一条典型 Usenet 消息（也称为文章，这两个术语可以互换使用）所涉及的步骤。假设这个过程始于用户 Ellen 向新闻组 `misc.rural` 发布一条为生病的马寻求帮助的请求。因为她正在发布消息，所以她被称为发帖人（message poster）。简化来看，该过程的步骤（如图 85-1 所示）如下：

1. Article Composition Ellen begins by creating a Usenet article, which is structured according to the special message format required by Usenet. This message is similar to an email message in that it has a header and a body. The body contains the actual message to be sent, while the header contains header lines that describe the message and control how it is delivered. For example, one important header line specifies for which newsgroup(s) the article is intended.

> 1. **文章撰写（Article Composition）**：Ellen 首先创建一篇 Usenet 文章，该文章按照 Usenet 要求的特殊消息格式进行组织。这条消息与电子邮件消息相似，都包含报头（header）和正文（body）。正文包含要发送的实际消息内容，而报头包含描述消息并控制其投递方式的报头行。例如，其中一条重要的报头行指明了该文章面向哪些新闻组。

2. Article Posting and Local Storage After completing her article, Ellen submits the article to Usenet, a process called posting. A client software program on Ellen’s computer transmits Ellen’s message to her local Usenet server. The message is stored in an appropriate file storage area on that server. It is now immediately available to all other users of that server who decide to read misc.rural.

> 2. **文章发布与本地存储（Article Posting and Local Storage）**：完成文章后，Ellen 将文章提交到 Usenet，这一过程称为发帖（posting）。Ellen 计算机上的客户端软件程序将她的消息传输到她的本地 Usenet 服务器。该消息随后被存储在该服务器上适当的文件存储区域中。此时，该服务器上所有选择阅读 `misc.rural` 的其他用户都可以立即看到它。

3. Article Propagation At this point, Ellen’s local server is the only one that has a copy of her message. The article must be sent to other sites, a process called distribution, or more commonly, propagation. Ellen’s message travels from her local Usenet server to other servers to which her server directly connects. It then propagates from those servers to others they connect to, and so on, until all Usenet servers that want it have a copy of the message.

> 3. **文章传播（Article Propagation）**：此时，只有 Ellen 的本地服务器拥有她的消息副本。该文章必须被发送到其他站点，这一过程称为分发（distribution），或者更常被称为传播（propagation）。Ellen 的消息从她的本地 Usenet 服务器传送到与其直接相连的其他服务器。然后，它再从这些服务器传播到与它们相连的其他服务器，依此类推，直到所有需要该消息的 Usenet 服务器都拥有了一份副本。

![Figure 85-1: Usenet (network news) communication model / 图 85-1：Usenet（网络新闻）通信模型](images/fig_85_1.png)

4. Article Access and Retrieval Since Usenet articles are stored on central servers, in order to read them, they must be accessed on the server. This is done using a Usenet newsreader program. For example, some other reader of misc.rural named Jane might access that group and find Ellen’s message. If Jane were able to help Ellen, she could reply to Ellen by posting an article of her own. This would then propagate back to Ellen’s server, where she could read it and reply. All other readers of misc.rural could jump into the conversation at any time as well, which is what makes Usenet so useful for group communication.

> 4. **文章访问与检索（Article Access and Retrieval）**：由于 Usenet 文章存储在中央服务器上，为了阅读它们，必须在服务器上进行访问。这是通过使用 Usenet 新闻阅读器（newsreader）程序来完成的。例如，`misc.rural` 的另一位读者 Jane 可能会访问该组并发现 Ellen 的消息。如果 Jane 能够帮到 Ellen，她可以通过发布自己的文章来回复 Ellen。这篇回复随后会传播回 Ellen 的服务器，Ellen 可以在那里阅读并回复。`misc.rural` 的所有其他读者也可以随时加入对话，这正是 Usenet 在群组通信中如此有用的原因。

*Figure 85-1: Usenet (network news) communication model This figure illustrates the method by which messages are created, propagated, and read using NNTP on modern Usenet; it is similar in some respects to the email model diagram (Figure 74-1 in Chapter 74). In this example, a message is created by the poster, Ellen, and read by a reader, Jane. The process begins with Ellen creating a message in an editor and posting it. Her NNTP client sends it to her local NNTP server. It is then propagated from that local server to adjacent servers, usually including its upstream server, which is used to send the message around the Internet. Other NNTP servers receive the message, including the one upstream from Jane’s local server. It passes the message to Jane’s local server, and Jane accesses and reads the message using an NNTP client. Jane could respond to the message; in which case, the same process would repeat, but going in the opposite direction, back to Ellen (and also back to thousands of other readers, not shown here).*

> *图 85-1：Usenet（网络新闻）通信模型 该图展示了在现代 Usenet 上使用 NNTP 创建、传播和阅读消息的方法；它在某些方面与电子邮件模型图（第 74 章中的图 74-1）相似。在此示例中，一条消息由发帖人 Ellen 创建，并由读者 Jane 阅读。该过程始于 Ellen 在编辑器中创建消息并将其发布。她的 NNTP 客户端将其发送到她的本地 NNTP 服务器。随后，该消息从该本地服务器传播到相邻服务器，通常包括其上游服务器，用于将消息发送到互联网各地。其他 NNTP 服务器接收该消息，包括 Jane 的本地服务器的上游服务器。它将消息传递给 Jane 的本地服务器，Jane 则使用 NNTP 客户端访问并阅读该消息。Jane 可以回复该消息；在这种情况下，相同的过程将重复进行，只是方向相反，传回给 Ellen（同时也传回给此处未显示的数千名其他读者）。*

> **[Key Concept / 核心概念]** Usenet communication consists of four basic steps. A message is first composed and then posted to the originator’s local server. The third step is propagation, where the message is transmitted from its original server to others on the Usenet system. The last step in the process is article retrieval, where other members of the newsgroup access and read the article. The Network News Transfer Protocol (NNTP) is the technology used for moving Usenet articles from one host to the next.
>
> Usenet 通信包含四个基本步骤。消息首先被撰写，然后发布到发起者的本地服务器上。第三步是传播，即消息从其原始服务器传输到 Usenet 系统中的其他服务器。该过程的最后一步是文章检索，即新闻组的其他成员访问并阅读该文章。网络新闻传输协议（NNTP）是用于将 Usenet 文章从一台主机移动到下一台主机的技术。

### Message Propagation and Server Organization / 消息传播与服务器组织

Propagation is definitely the most complex part of the Usenet communication process. In the past, UUCP was used for propagation. Each Usenet server would be programmed to regularly dial up another server and give it all new articles it had received since the last connection. Articles would flood across Usenet from one server to another. This was time-consuming and inefficient, and it worked only because the volume of articles was relatively small.

> 传播无疑是 Usenet 通信过程中最复杂的部分。过去，传播是通过 UUCP 完成的。每台 Usenet 服务器都会被设定为定期拨号连接另一台服务器，并将其自上次连接以来收到的所有新文章发送给对方。文章会以泛洪的方式在 Usenet 的服务器之间逐台传递。这种方式既耗时又低效，之所以能够奏效，只是因为当时的文章数量相对较少。

As I noted in the previous section, in modern Usenet, NNTP is used for all stages of transporting messages between devices. Articles are posted using an NNTP connection between a client machine and a local server, which then uses the same protocol to propagate the articles to other adjacent NNTP servers. The client newsreader software also uses NNTP to retrieve messages from a server.

> 正如我在上一节中提到的，在现代 Usenet 中，NNTP 被用于设备之间传输消息的所有阶段。文章通过客户端机器与本地服务器之间的 NNTP 连接发布，然后服务器使用相同的协议将文章传播到其他相邻的 NNTP 服务器。客户端新闻阅读器软件也使用 NNTP 从服务器检索消息。

NNTP servers are usually arranged in a hierarchy of sorts, with the largest andfastest servers providing service to smaller servers downstream from them. Depending on how the connections are arranged, an NNTP server may establish a connection to immediately send a newly posted article to an upstream server for distribution to the rest of Usenet, or the server may passively wait for a connection from the upstream server to ask if there are any new articles to be sent. With the speed of the modern Internet, it typically takes only a few minutes (or seconds) for articles to propagate from one server to another, even across continents.

> NNTP 服务器通常按某种层次结构排列，最大、最快的服务器为其下游较小的服务器提供服务。根据连接安排的方式，NNTP 服务器可以主动建立连接，立即将新发布的文章发送到上游服务器以分发到 Usenet 的其余部分，也可以被动等待上游服务器的连接来询问是否有新文章需要发送。凭借现代互联网的速度，文章从一台服务器传播到另一台服务器通常只需要几分钟（甚至几秒钟），即使跨越各大洲也是如此。

It is also possible to restrict the propagation of a Usenet message, a technique often used for discussions that are of relevance only in certain regions or on certain systems. Discussing rural issues such as horses is of general interest, and Ellen might find help anywhere around the world, so global propagation of her message makes sense. However, if Ellen lived in the Boston area and was interested in knowing the location of a good local restaurant, posting a query to ne.food (New England food discussions) with only local distribution would make more sense. There are also companies that use Usenet to provide “in-house” newsgroups that are not propagated off the local server at all. However, because so many news providers are now national or international, limiting the distribution of messages has largely fallen out of practice.

> 也可以限制 Usenet 消息的传播范围，这种技术常用于仅与特定地区或特定系统相关的讨论。讨论养马这样的乡村话题具有普遍兴趣，Ellen 可能在世界各地都能找到帮助，因此让她的消息在全球范围内传播是合理的。然而，如果 Ellen 住在波士顿地区，想了解当地哪家餐厅不错，那么在 `ne.food`（新英格兰美食讨论）发布仅限本地分发的查询会更合理。还有一些公司使用 Usenet 来提供完全不会传播出本地服务器的“内部”新闻组。不过，由于如今许多新闻提供商都是全国性或国际性的，限制消息分发范围的做法已经基本不再使用了。

## Usenet Addressing: Newsgroups / Usenet 寻址：新闻组

A key concept in Usenet communication is the newsgroup. Newsgroups are the addressing mechanism for Usenet, and sending a Usenet article to a newsgroup is equivalent to sending email to an email address. Newsgroups are analogous to other group communication venues such as mailing lists, chat rooms, Internet Relay Chat (IRC) channels, or bulletin board system (BBS) forums (though calling a newsgroup a list, room, channel, or BBS is likely to elicit a negative reaction from Usenet old-timers!).

> Usenet 通信中的一个核心概念是新闻组（newsgroup）。新闻组是 Usenet 的寻址机制，向新闻组发送 Usenet 文章就相当于向电子邮件地址发送电子邮件。新闻组类似于其他群组通信场所，如邮件列表、聊天室、互联网中继聊天（IRC）频道或公告牌系统（BBS）论坛（不过把新闻组称为列表、房间、频道或 BBS 很可能会引起 Usenet 老用户的反感！）。

Like any addressing mechanism, newsgroups must be uniquely identifiable. Each newsgroup has a newsgroup name that describes the topic of the newsgroup and differentiates it from other newsgroups. Since there are many thousands of different newsgroups, they are arranged into sets called hierarchies. Each hierarchy contains a tree structure of related newsgroups.

> 与任何寻址机制一样，新闻组必须能够被唯一标识。每个新闻组都有一个新闻组名称，用来描述该新闻组的主题并将其与其他新闻组区分开来。由于存在成千上万个不同的新闻组，它们被组织成称为层次结构（hierarchies）的集合。每个层次结构都包含一个由相关新闻组组成的树状结构。

### The Usenet Newsgroup Hierarchies / Usenet 新闻组层次结构

The total collection of newsgroup hierarchies is in many ways similar to the domain name tree structure used in the Domain Name System (DNS). Each Usenet hierarchy is like a collection of all the domain names within a DNS top-level domain. Just as a domain name like www.pcguide.com is formed by appending the label of the top-level domain .com to the second-level domain name pcguide and the subdomain www, newsgroup names are created in the same way. They are created from a top-level newsgroup hierarchy name, to which are attached a set of descriptive labels that describes the newsgroup’s place in the hierarchy.

> 新闻组层次结构的整体集合在很多方面类似于域名系统（DNS）中使用的域名树结构。每个 Usenet 层次结构就像是 DNS 顶级域中的所有域名集合。正如 `www.pcguide.com` 这样的域名是通过将顶级域标签 `.com` 附加到二级域名 `pcguide` 和子域名 `www` 上而形成的一样，新闻组名称也是以同样的方式创建的。它们由一个顶级新闻组层次结构名称组成，并在其后附上一组描述性标签，以说明该新闻组在层次结构中的位置。

One difference between DNS and Usenet hierarchies is that while DNS names are created from right to left as you go down the tree, Usenet newsgroup names are formed in the more natural (for English speakers) left-to-right order. For example, one of the main Usenet hierarchies is the comp hierarchy, devoted to computer topics. Within comp is a subhierarchy on data communications called dcom, and within that is a group that discusses data cabling. This group is called comp.dcom.cabling. Almost all newsgroups are structured in this manner.

> DNS 与 Usenet 层次结构的一个区别在于：沿着树向下时，DNS 名称是从右向左构建的，而 Usenet 新闻组名称则是按照（对英语母语者而言）更自然的从左向右的顺序构成的。例如，Usenet 的主要层次结构之一是致力于计算机主题的 `comp` 层次结构。在 `comp` 之下有一个关于数据通信的子层次结构 `dcom`，在 `dcom` 之下又有一个讨论数据布线的新闻组。这个新闻组就叫做 `comp.dcom.cabling`。几乎所有的新闻组都是以这种方式组织的。

### The “Big Eight” Newsgroup Hierarchies / “八大”新闻组层次结构

One problem with the decentralized nature of Usenet is ensuring coordination in certain areas where we want everyone to be on the same page, and one of these is newsgroup naming. If we let just anyone create a newsgroup, we might end up with many groups that all discuss the same topic. Imagine that someone had a question on data cabling and didn’t realize that comp.dcom.cabling existed, so he created a new group called comp.datacomm.cabling. The two groups could coexist, but this would lead to both confusion and fragmenting of the pool of people interested in this topic.

> Usenet 去中心化特性带来的一个问题是，如何在某些需要大家达成共识的领域确保协调一致，新闻组命名就是其中之一。如果我们允许任何人随意创建新闻组，最终可能会出现许多讨论同一主题的新闻组。想象一下，有人有一个关于数据布线的问题，但没有意识到 `comp.dcom.cabling` 已经存在，于是他创建了一个名为 `comp.datacomm.cabling` 的新组。这两个组虽然可以共存，但这会导致混乱，并分散对该主题感兴趣的人群。

To avoid problems with newsgroup creation, administrators of large Usenet systems collaborated on a system for organizing many of the more commonly used Usenet groups into eight hierarchies, and devised a specific procedure for creating new newsgroups within them. Today, these are called the Big Eight Usenet hierarchies, which are summarized in Table 85-1.

> 为了避免新闻组创建方面的问题，大型 Usenet 系统的管理员合作建立了一套系统，将许多较常用的 Usenet 新闻组组织成八个层次结构，并设计了一套在其中创建新新闻组的特定程序。如今，这些层次结构被称为 Usenet“八大”（Big Eight）层次结构，其概要如表 85-1 所示。

![Table 85-1: Usenet Big Eight Newsgroup Hierarchies / 表 85-1：Usenet 八大新闻组层次结构](images/table_85_1.png)

These eight hierarchies contain many of the most widely used groups on Usenet today. For example, professional baseball is discussed in rec.sport.baseball, Intel computers in comp.sys.intel, and Middle East politics in talk.politics.mideast. The Big Eight hierarchies are rather tightly controlled in terms of their structure and the newsgroups they contain. The process to create a new Big Eight newsgroup is democratic and open. Anyone can propose a new group, and if there is enough support, it will be created by the cooperating system administrators who agree to follow the Big Eight system. However, this creation process is rather complex and time-consuming. Some people find this unacceptable and even object to the entire concept of this restricted process. Others consider the system advantageous, as it keeps the Big Eight hierarchies relatively orderly by slowing the rate of change to existing newsgroups and the number of new groups added.

> 这八个层次结构包含了当今 Usenet 上许多使用最广泛的新闻组。例如，职业棒球在 `rec.sport.baseball` 中讨论，Intel 计算机在 `comp.sys.intel` 中讨论，中东政治在 `talk.politics.mideast` 中讨论。八大层次结构在其结构和所包含的新闻组方面受到相当严格的控制。创建新的八大新闻组的过程是民主且开放的。任何人都可以提议创建新组，如果有足够的支持，同意遵循八大系统的合作系统管理员就会将其创建出来。然而，这一创建过程相当复杂且耗时。有些人认为这是不可接受的，甚至反对这种受限流程的整个概念。另一些人则认为该系统具有优势，因为它通过减缓现有新闻组的变化速度以及控制新增组的数量，使八大层次结构保持相对有序。

### Alt and Other Newsgroup Hierarchies / Alt 与其他新闻组层次结构

For those who prefer a more freewheeling environment and do not want to submit to the Big Eight procedures, there is an alternative Usenet hierarchy, which begins with the hierarchy name alt. This hierarchy includes many thousands of groups. Some are quite popular, but many are not used at all; this is a side effect of the relative ease with which an alt group can be created.

> 对于那些喜欢更自由随性的环境、不愿遵循八大层次结构流程的人来说，还有一个替代性的 Usenet 层次结构，其层次结构名称以 `alt` 开头。该层次结构包含数千个新闻组。有些组非常受欢迎，但也有许多组完全无人使用；这是 `alt` 组相对容易创建所带来的副作用。

In addition to these nine hierarchies, there are dozens of additional, smaller hierarchies. Many of these are regional or even company-specific. For example, the ne. hierarchy contains a set of newsgroups discussing issues of relevance to New England; fr.* covers France, and de.* pertains to Germany. Microsoft has its own set of public newsgroups in the microsoft.* hierarchy. Figure 85-2 shows the Big Eight hierarchies and some of the other hierarchies that exist.

> 除了这九个层次结构外，还有几十个额外的、较小的层次结构。其中许多是区域性的，甚至是特定公司的。例如，`ne.` 层次结构包含一组讨论与新英格兰相关问题的新闻组；`fr.*` 覆盖法国，`de.*` 与德国相关。微软在 `microsoft.*` 层次结构中拥有自己的一组公共新闻组。图 85-2 展示了八大层次结构以及现有的一些其他层次结构。

![Figure 85-2: Usenet newsgroup hierarchies / 图 85-2：Usenet 新闻组层次结构](images/fig_85_2.png)

*Figure 85-2: Usenet newsgroup hierarchies Usenet newsgroups are arranged into tree-like structures called hierarchies. Eight of these are centralized, widely used, general-purpose hierarchies, which are today called the Big Eight. The alternate (alt) hierarchy is a very loosely structured set of thousands of groups covering every topic imaginable. In addition to these, there are many hundreds of regional, private, and special-purpose hierarchies.*

> *图 85-2：Usenet 新闻组层次结构 Usenet 新闻组被组织成称为层次结构的树状结构。其中八个是集中管理的、广泛使用的通用层次结构，如今被称为“八大”（Big Eight）。替代（alt）层次结构是一个结构非常松散的集合，包含数千个涵盖几乎所有能想象到主题的新闻组。除此之外，还有数百个区域性、私有以及专用层次结构。*

> **[Key Concept / 核心概念]** Usenet messages are not addressed to individual users; rather, they are posted to newsgroups. Each newsgroup represents a topic. Those with an interest in the subject of a group can read messages in it and reply to them as well. Usenet newsgroups are arranged into tree-like hierarchies that are similar in structure to DNS domains. Many of the most widely used newsgroups are found in a collection of general-interest hierarchies called the Big Eight. Analternate (alt) hierarchy offers an alternative to the Big Eight. There are also many regional and special-purpose hierarchies.
>
> Usenet 消息不是寻址给单个用户的；相反，它们被发布到新闻组中。每个新闻组代表一个主题。对该组主题感兴趣的人可以阅读其中的消息并予以回复。Usenet 新闻组被组织成结构上类似于 DNS 域的树状层次结构。许多使用最广泛的新闻组都位于名为“八大”（Big Eight）的通用兴趣层次结构集合中。替代（alt）层次结构为八大层次结构提供了一个替代方案。此外还有许多区域性和专用层次结构。

### Unmoderated and Moderated Newsgroups / 非审核与审核新闻组

Most newsgroups are open to all to use and are called unmoderated because a message sent to them goes directly out to the whole Usenet server internetwork. Incontrast, a small percentage of newsgroups is moderated, which means that all messages sent to the group are screened and only the ones that are approved by amoderator (or moderator team) are really posted.

> 大多数新闻组对所有人开放使用，被称为非审核（unmoderated）新闻组，因为发送到这些组的消息会直接传送到整个 Usenet 服务器互联网络。相比之下，一小部分新闻组是审核（moderated）新闻组，这意味着发送到该组的所有消息都会经过筛选，只有经过版主（或版主团队）批准的消息才会真正发布。

The purpose of moderated groups is to ensure that discussions in a particular group remain on-topic. They are often created to handle topics that are controversial, to ensure that debates remain constructive and disruption is avoided. For example, rec.guns is moderated to ensure that discussions focus on the use of guns and not on endless political arguments related to gun control and the like (which has a place, in talk.politics.guns). Moderated groups are also sometimes used forspecialty groups intended only for announcements, or for groups where the content is restricted. For example, rec.food.recipes is moderated so that it contains only recipes and recipe requests, which helps people find recipes easily without needing to wade through a lot of discussion. Finally, moderated versions of unmoderated groups are sometimes created when a few disruptive elements choose to post large volumes in the unmoderated groups, making normal discussion difficult.

> 审核新闻组的目的是确保特定组中的讨论紧扣主题。它们通常被创建用来处理有争议的话题，以确保辩论保持建设性并避免干扰。例如，`rec.guns` 是经过审核的，以确保讨论集中在枪支的使用上，而不是无休止地进行与枪支管制等相关的政治争论（这类争论有其专门的地方，即 `talk.politics.guns`）。审核新闻组有时也用于仅发布公告的专用组，或者内容受限的组。例如，`rec.food.recipes` 是经过审核的，以便其中只包含食谱和求食谱的帖子，这有助于人们轻松找到食谱，而不必在一大堆讨论中翻找。最后，当少数捣乱分子选择在非审核组中大量发帖导致正常讨论变得困难时，有时也会创建该非审核组的审核版本。

### Cross-Posting to Multiple Newsgroups / 交叉发帖至多个新闻组

It is possible for a single article to be posted to multiple newsgroups. This process, called cross-posting, is used when a message pertains to two topics, or to allow a sender to reach a wider audience. For example, if you live in the Seattle area and have a problem with your house, you might legitimately cross-post to seattle.general and misc.consumers.house.

> 一篇文章可以同时发布到多个新闻组。这一过程称为交叉发帖（cross-posting），当一条消息涉及两个主题，或者为了使发件人能够触达更广泛的受众时使用。例如，如果你住在西雅图地区并且你的房子出了问题，你可以合理地交叉发帖到 `seattle.general` 和 `misc.consumers.house`。

Cross-posting is more efficient than posting the same message to each group independently for two reasons:

> 交叉发帖比将同一条消息独立发布到每个新闻组更高效，原因有二：

- Only one copy of the message will be stored on each Usenet server rather thantwo.

> 每台 Usenet 服务器上只会存储该消息的一个副本，而不是两个。

- Usenet participants who happen to read both groups won’t see the message twice.

> 恰好同时阅读这两个组的 Usenet 参与者不会看到同一条消息两次。

However, cross-posting to very large numbers of newsgroups is usually considered disruptive and a breach of Usenet etiquette.

> 然而，向非常大量的新闻组进行交叉发帖通常被认为具有破坏性，且违反了 Usenet 礼仪。

## Usenet Message Format and Special Headers / Usenet 消息格式与专用报头

Usenet is designed to permit users to exchange information in the form of messages that are sent from one computer to another. As is necessary with any message-based networking application, all Usenet client software and server software agree to use a common message format. This ensures that all devices and programs are able to interpret all Usenet articles in a consistent manner.

> Usenet 旨在允许用户以从一台计算机发送到另一台计算机的消息形式交换信息。正如任何基于消息的网络应用所必需的那样，所有 Usenet 客户端软件和服务器软件都约定使用通用的消息格式。这确保了所有设备和程序都能以一致的方式解释所有 Usenet 文章。

While Usenet was created as an alternative to email, and there are obviously differences in how each treats messages, there are also many similarities. Both are text-oriented messaging systems with similar needs for communicating content and control information. The creators of Usenet realized that there would be many advantages to basing the Usenet message format on the one used for email, rather than creating a new format from scratch. The email message format was already widely used, and adopting it for Usenet would save implementation time and effort. It would also enhance compatibility between email and Usenet messages, allowing software designed to process or display email to also work with Usenet articles. For this reason, the Usenet message format was defined based on the RFC 822 standard for email messages (introduced in Chapter 76).

> 虽然 Usenet 是作为电子邮件的替代品而创建的，而且两者在处理消息的方式上显然存在差异，但也存在许多相似之处。两者都是面向文本的消息系统，在传递内容和控制信息方面有着相似的需求。Usenet 的创建者意识到，基于电子邮件使用的格式来定义 Usenet 消息格式，而不是从头创建一个新格式，会有很多好处。电子邮件消息格式已经得到广泛使用，将其应用于 Usenet 可以节省实现时间和精力。它还可以增强电子邮件与 Usenet 消息之间的兼容性，使设计用于处理或显示电子邮件的软件也能够处理 Usenet 文章。因此，Usenet 消息格式是基于电子邮件消息的 RFC 822 标准（在第 76 章中介绍）来定义的。

RFC 822 messages begin with a set of headers that contain control and descriptive information about the message, followed by a blank line and then the message body, which contains the actual content.

> RFC 822 消息以一组包含有关消息的控制和描述信息的报头开始，后面跟一个空行，然后是包含实际内容的消息正文。

One important attribute of the RFC 822 standard is the ability to define custom headers that add to the regular set of headers defined in the standard itself. Usenet articles require some types of information not needed by email, and these can be included in specially defined headers while still adhering to the basic RFC 822 format. At the same time, headers specific to email that are not needed for Usenet can be omitted. Thus, there is no structural difference at all between a Usenet article and an email message. They differ only in the kinds of headers they contain and the values for those headers. For example, a Usenet message will always contain a header specifying the newsgroup(s) to which the article is being posted, but will not carry a “To:” line as an email message would.

> RFC 822 标准的一个重要特性是能够定义自定义报头，以补充标准本身定义的常规报头集。Usenet 文章需要一些电子邮件不需要的信息类型，这些信息可以包含在专门定义的报头中，同时仍然遵循基本的 RFC 822 格式。与此同时，Usenet 不需要的电子邮件专用报头可以被省略。因此，Usenet 文章与电子邮件消息在结构上完全没有区别。它们的区别仅在于所包含的报头种类以及这些报头的值。例如，Usenet 消息总是包含一个指明文章发布到哪些新闻组的报头，但不会像电子邮件消息那样带有“To:”行。

> **[Key Concept / 核心概念]** Usenet articles use the same RFC 822 message format as email messages. The only difference between a Usenet article and an email message is in the header types and values used in each.
>
> Usenet 文章使用与电子邮件消息相同的 RFC 822 消息格式。Usenet 文章与电子邮件消息之间的唯一区别在于各自使用的报头类型和值。

### Usenet Header Categories and Common Headers / Usenet 报头类别与常见报头

All Usenet headers are defined according to the standard header format specified in RFC 822: <header name>: <header value>. As with email messages, headers may extend onto multiple lines, following the indenting procedure described in the RFC 822 standard.

> 所有 Usenet 报头都按照 RFC 822 指定的标准报头格式定义：`<header name>: <header value>`。与电子邮件消息一样，报头可以遵循 RFC 822 标准中描述的缩进过程延伸到多行。

The current standard for Usenet messages, RFC 1036, describes the header types for Usenet messages. The headers are divided into two categories: mandatory headers (see Table 85-2) and optional headers (see Table 85-3). Some are the same as headers of the equivalent name used for email, some are similar to email headers but used in a slightly different way, and others are unique to Usenet.

> 当前的 Usenet 消息标准 RFC 1036 描述了 Usenet 消息的报头类型。报头分为两类：必需报头（见表 85-2）和可选报头（见表 85-3）。有些报头与电子邮件中同名的报头相同，有些与电子邮件报头相似但使用方式略有不同，还有一些则是 Usenet 独有的。

![Table 85-2: Usenet Mandatory Headers / 表 85-2：Usenet 必需报头](images/table_85_2.png)

![Table 85-3: Usenet Optional Headers / 表 85-3：Usenet 可选报头](images/table_85_3.png)

![Table 85-3: Usenet Optional Headers (continued) / 表 85-3：Usenet 可选报头（续）](images/table_85_3_cont.png)

### Additional Usenet Headers / 其他 Usenet 报头

Usenet messages may also contain additional headers, just as is the case with email messages. Some of these are custom headers included by individual users to provide extra information about an article. Others are used in many current Usenet articles and have become almost de facto standard headers through common use. Many of these custom headers are preceded by X-, indicating that they are experimental or extra headers.

> 正如电子邮件消息一样，Usenet 消息也可能包含其他报头。其中一些是由单个用户包含的自定义报头，用于提供关于文章的额外信息。另一些则在许多当前的 Usenet 文章中使用，通过普遍使用几乎已经成为事实上的标准报头。这些自定义报头中有许多以 `X-` 开头，表明它们是实验性的或额外的报头。

Some of the more frequently encountered additional Usenet headers are shown in Table 85-4.

> 表 85-4 显示了一些较常遇到的其他 Usenet 报头。

![Table 85-4: Common Additional Usenet Headers / 表 85-4：常见的其他 Usenet 报头](images/table_85_4.png)

### Usenet MIME Messages / Usenet MIME 消息

Since Usenet follows the RFC 822 standard, Multipurpose Internet Mail Extensions (MIME) can be used to format Usenet messages. When this is done, you will see the usual MIME headers (such as MIME-Version, Content-Type, and so forth) in the message.

> 由于 Usenet 遵循 RFC 822 标准，因此可以使用多用途互联网邮件扩展（MIME）来格式化 Usenet 消息。这样做时，你会在消息中看到常见的 MIME 报头（如 `MIME-Version`、`Content-Type` 等）。

Note that the use of MIME in Usenet messages is somewhat controversial. Some newsreaders are not MIME-compliant and make a mess when trying to display some of these messages, and many Usenet veterans object to the use of anything but plain text in Usenet messages. Despite this, MIME messages are becoming more common, for better or worse.

> 请注意，在 Usenet 消息中使用 MIME 存在一定争议。有些新闻阅读器不兼容 MIME，在尝试显示部分此类消息时会变得一团糟，而且许多 Usenet 老用户反对在 Usenet 消息中使用除纯文本以外的任何内容。尽管如此，无论好坏，MIME 消息正变得越来越普遍。

## NNTP Overview and General Operation / NNTP 概述与一般运作

As I explained earlier in this chapter, Usenet started out as an informal network of UNIX computers using dial-up UUCP connections to transmit messages between servers. This arrangement arose out of necessity, and it worked fairly well, though it had a number of problems. Once the Internet became widely used in the 1980s, it provided the ideal opportunity for a more efficient means of distributing Usenet articles. NNTP was developed as a special TCP/IP protocol for sending these messages. Now NNTP carries billions of copies of Usenet messages from computer to computer every day.

> 正如我在本章前面解释的那样，Usenet 最初是一个由 UNIX 计算机组成的非正式网络，使用拨号 UUCP 连接在服务器之间传输消息。这种安排是出于无奈，虽然存在不少问题，但运行得还算不错。一旦互联网在 20 世纪 80 年代得到广泛使用，它便为更高效地分发 Usenet 文章提供了理想的机会。NNTP 作为一种专门用于发送这些消息的 TCP/IP 协议被开发出来。如今，NNTP 每天在计算机之间传输数十亿份 Usenet 消息副本。

> **[Background Information / 背景信息]** NNTP is similar to the Simple Mail Transfer Protocol (SMTP) in many ways, including its basic operation and command set and reply format. You may find the information about NNTP easier to understand if you are familiar with SMTP, covered in Chapter 77.
>
> NNTP 在许多方面与简单邮件传输协议（SMTP）相似，包括其基本运作方式、命令集和回复格式。如果你熟悉第 77 章中介绍的 SMTP，可能会发现有关 NNTP 的信息更容易理解。

Usenet began as a logical internetwork of cooperating hosts that contacted each other directly. In the early Usenet, a user would post a message to her local server, where it would stay until that server either contacted or was contacted by another server. The message would then be transferred to the new server, where it would stay until the second server contacted a third one, and so on. This transport mechanism was functional, but seriously flawed in a number of ways.

> Usenet 最初是一个由相互直接联系的合作主机组成的逻辑互联网络。在早期的 Usenet 中，用户将消息发布到自己的本地服务器，消息会停留在那里，直到该服务器联系另一台服务器或被另一台服务器联系。然后，该消息将被传输到新服务器，并停留在那里，直到第二台服务器联系第三台服务器，依此类推。这种传输机制虽然能用，但在多个方面存在严重缺陷。

Servers were not continually connected to each other; they could communicate only by making a telephone call using an analog modem. Thus, messages would often sit for hours before they could be propagated. Modems in those days were also very slow by today’s standards—2400 bits per second or even less—so it took a long time to copy a message from one server to another. Worst of all, unless two sites were in the same city, these phone calls were long distance, making them quite expensive.

> 服务器之间并没有持续连接；它们只能通过使用模拟调制解调器拨打电话进行通信。因此，消息经常需要等待数小时才能传播出去。按今天的标准来看，当时的调制解调器也非常慢——每秒 2400 比特甚至更低——所以将一条消息从一台服务器复制到另一台服务器需要很长时间。最糟糕的是，除非两个站点位于同一城市，否则这些电话都是长途电话，费用相当昂贵。

Why was this system used despite all of these problems? The answer is simply because there was no alternative. In the late 1970s and early 1980s, there was no Internet as we know it, and no other physical infrastructure existed to link Usenet sites together. It was either use UUCP over telephone lines or nothing.

> 尽管存在所有这些问题，为什么还要使用这个系统呢？答案很简单，因为没有别的选择。在 20 世纪 70 年代末和 80 年代初，还没有我们今天所熟知的互联网，也没有其他物理基础设施可以将 Usenet 站点连接在一起。要么通过电话线使用 UUCP，要么什么都没有。

That all changed as the fledgling ARPAnet grew into the modern Internet. As the Internet expanded, more and more sites connected to it, including many sites that were participating in Usenet. Once both sites in an exchange were on the Internet, it was an easy decision to use the Internet to send Usenet articles, rather than relying on slow, expensive phone calls. Over time, more and more Usenet sites joined the Internet, and it became clear that just as email had moved from UUCP to the TCP/IP Internet, the future of Usenet was on the Internet as well.

> 随着羽翼未丰的 ARPAnet 成长为现代互联网，这一切都改变了。随着互联网的扩张，越来越多的站点连接到其中，包括许多参与 Usenet 的站点。一旦数据交换中的两个站点都接入了互联网，使用互联网来发送 Usenet 文章而不是依赖缓慢、昂贵的电话就成了一个顺理成章的决定。随着时间的推移，越来越多的 Usenet 站点加入了互联网，很明显，正如电子邮件已经从 UUCP 迁移到 TCP/IP 互联网一样，Usenet 的未来也在互联网上。

The shifting of Usenet from UUCP connections to TCP/IP internetworking meant that some rethinking was required as to how Usenet articles were moved from server to server. On the Internet, Usenet was just one of many applications, and the transfer of messages had to be structured using TCP or the User Datagram Protocol (UDP). Thus, like other applications, Usenet required an application-level protocol to describe how to carry Usenet traffic over TCP/IP. Just as Usenet had borrowed its message format from email’s RFC 822, it made sense to model its message delivery protocol on the one used by email: SMTP. The result was the creation of NNTP, published as RFC 977 in February 1986.

> Usenet 从 UUCP 连接向 TCP/IP 互联网络的转变，意味着需要重新思考如何将 Usenet 文章从一台服务器移动到另一台服务器。在互联网上，Usenet 只是众多应用之一，消息的传输必须使用 TCP 或用户数据报协议（UDP）来组织。因此，与其他应用一样，Usenet 需要一个应用层协议来描述如何在 TCP/IP 上承载 Usenet 流量。正如 Usenet 从电子邮件的 RFC 822 借用了消息格式一样，参照电子邮件所使用的消息投递协议 SMTP 来设计其消息投递协议也是顺理成章的。其结果便是 NNTP 的诞生，并于 1986 年 2 月作为 RFC 977 发布。

The general operation of NNTP is indeed very similar to that of SMTP. NNTP uses TCP, with servers listening on well-known TCP port 119 for incoming connections, either from client hosts or other NNTP servers. As in SMTP, when two servers communicate using NNTP, the one that initiates the connection plays the role of client for that exchange.

> NNTP 的一般运作方式确实与 SMTP 非常相似。NNTP 使用 TCP，服务器在知名 TCP 端口 119 上监听来自客户端主机或其他 NNTP 服务器的传入连接。与 SMTP 一样，当两台服务器使用 NNTP 进行通信时，发起连接的那一方在该次交互中扮演客户端的角色。

After a connection is established, communication takes the form of commands sent by the client to the server and replies returned from the server to the client device. NNTP commands are sent as plain ASCII text, just like those used by SMTP,the File Transfer Protocol (FTP), the Hypertext Transfer Protocol (HTTP), and other protocols. NNTP responses take the form of three-digit reply codes as well as descriptive text, again just like SMTP (which, in turn, borrowed this concept from FTP).

> 建立连接后，通信采用客户端向服务器发送命令、服务器向客户端设备返回回复的形式。NNTP 命令以纯 ASCII 文本形式发送，就像 SMTP、文件传输协议（FTP）、超文本传输协议（HTTP）和其他协议所使用的那样。NNTP 响应采用三位回复码加描述性文本的形式，这同样与 SMTP 类似（而 SMTP 又从 FTP 借用了这一概念）。

NNTP was designed to be a comprehensive vehicle for transporting Usenet messages. It is most often considered as a delivery protocol for moving Usenet articles from one server to another, but it is also used for connections from client hosts to Usenet servers for posting and reading messages. Thus, the NNTP command set is quite extensive and includes commands to handle communications between servers and between clients and servers. For message propagation, a set of commands allows a server to request new articles from another server or to send new articles to another server. For message posting and access, commands allow a client to request lists of new newsgroups and messages, and to retrieve messages for display to a user.

> NNTP 被设计为传输 Usenet 消息的综合载体。它最常被视为用于将 Usenet 文章从一台服务器移动到另一台服务器的投递协议，但同时也用于客户端主机连接到 Usenet 服务器以发布和阅读消息。因此，NNTP 命令集相当庞大，包含了处理服务器之间以及客户端与服务器之间通信的命令。在消息传播方面，有一组命令允许服务器向另一台服务器请求新文章或向另一台服务器发送新文章。在消息发布与访问方面，命令允许客户端请求新新闻组和新消息的列表，并检索消息以显示给用户。

The commands defined in RFC 977 were the only official ones for over a decade. However, even as early as the late 1980s, implementers of NNTP server and client software were adding new commands and features to make NNTP both more efficient and useful to users. These NNTP extensions were eventually documented in RFC 2980, published in 2000. I describe them in more detail later in this chapter, in the “NNTP Commands and Command Extensions” section.

> 在十多年的时间里，RFC 977 中定义的命令是唯一的官方命令。然而，早在 20 世纪 80 年代末，NNTP 服务器和客户端软件的实现者就已经在添加新命令和新特性，以使 NNTP 更高效、对用户更有用。这些 NNTP 扩展最终在 2000 年发布的 RFC 2980 中得到了记录。我将在本章后面的“NNTP Commands and Command Extensions”（NNTP 命令与命令扩展）一节中更详细地介绍它们。

> **[Key Concept / 核心概念]** The Network News Transfer Protocol (NNTP) is the protocol used to implement message communication in modern Usenet. It is used for two primary purposes: to propagate messages between NNTP servers and to permit NNTP clients to post and read articles. It is a stand-alone protocol, but shares many characteristics with email’s Simple Mail Transfer Protocol (SMTP).
>
> 网络新闻传输协议（NNTP）是在现代 Usenet 中用于实现消息通信的协议。它有两个主要用途：在 NNTP 服务器之间传播消息，以及允许 NNTP 客户端发布和阅读文章。它是一个独立的协议，但与电子邮件的简单邮件传输协议（SMTP）有许多共同特征。

NNTP is used for all of the transfer steps in the modern Usenet communication process. However, NNTP is most often associated with the process of Usenet article propagation. This is arguably the most important function of NNTP: providing an efficient means of moving large volumes of Usenet articles from one server to another. It is thus a sensible place to start looking at the protocol.

> NNTP 用于现代 Usenet 通信过程中的所有传输步骤。不过，NNTP 最常与 Usenet 文章传播过程联系在一起。这可以说是 NNTP 最重要的功能：提供一种将大量 Usenet 文章从一台服务器高效移动到另一台服务器的方法。因此，从这里开始了解该协议是很合理的。

## NNTP Interserver Communication Process: News Article Propagation / NNTP 服务器间通信过程：新闻文章传播

To understand how NNTP propagation works, we must begin with a look at the way that the modern Usenet network itself is organized. Usenet sites are now all on the Internet, and theoretically, any NNTP server can contact any other to send and receive Usenet articles. However, it would be ridiculous to have a new article submitted to a particular server need to be sent via separate NNTP connections to each and every other NNTP server. For this reason, the Usenet logical network continues to be very important, even in the Internet era.

> 要理解 NNTP 传播的工作原理，我们必须先了解现代 Usenet 网络本身的组织方式。如今所有 Usenet 站点都在互联网上，理论上，任何 NNTP 服务器都可以联系任何其他服务器来发送和接收 Usenet 文章。但是，如果提交到某台特定服务器的新文章需要通过单独的 NNTP 连接发送给其他每一台 NNTP 服务器，那将非常荒谬。因此，即使在互联网时代，Usenet 逻辑网络仍然非常重要。

### The Usenet Server Structure / Usenet 服务器结构

In theory, all that is required of the Usenet structure is that each site be connected to at least one other site in some form. The logical network could be amorphous and without any formal structure at all, as long as every site could form a path through some sequence of intermediate servers to each other one. However, the modern Usenet is very large, with thousands of servers and gigabytes of articles being posted every day. This calls for a more organized structure for distributing news.

> 从理论上讲，Usenet 结构唯一的要求是每个站点以某种形式至少连接到另一个站点。只要每个站点都能通过一系列中间服务器形成通往其他任何站点的路径，逻辑网络就可以是无定形的，完全没有任何正式结构。然而，现代 Usenet 非常庞大，拥有数千台服务器，每天发布的数据量高达数 GB。这就需要一种更有条理的结构来分发新闻。

For this reason, the modern Usenet logical network is structured loosely in a hierarchy. A few large Internet service providers (ISPs) and big companies with high-speed Internet connections and large servers are considered to be at the top of the hierarchy, in what is sometimes called the Usenet backbone. Smaller organizations connect to the servers run by these large organizations; these organizations are considered to be downstream from the backbone groups. In turn, still smaller organizations may connect further downstream from the ones connected to the large organizations.

> 为此，现代 Usenet 逻辑网络采用了一种松散的层次结构。少数拥有高速互联网连接和大型服务器的大型互联网服务提供商（ISP）及大公司被认为处于层次结构的顶端，这有时被称为 Usenet 骨干网（Usenet backbone）。较小的组织连接到这些大型组织运行的服务器；这些组织被认为处于骨干组群的下游。反过来，更小的组织可能会进一步连接到与大型组织相连的那些组织的下游。

This hierarchical structure means that most Usenet servers maintain a direct connection only to their upstream neighbor and to any downstream sites to which they provide service. A server is said to receive a news feed from its upstream connection, since that is the place from which it will receive most of its news articles. It then provides a news feed to all the servers downstream from it. I illustrated this structure earlier in Figure 85-1.

> 这种层次结构意味着，大多数 Usenet 服务器仅与其上游邻居以及它所服务的所有下游站点保持直接连接。如果一台服务器从其上游连接获取大部分新闻文章，就称它从上游连接接收新闻源（news feed）。然后，它向其下游的所有服务器提供新闻源。我在前面的图 85-1 中说明了这种结构。

As an example, suppose Company A runs a large Usenet server called Largenews that is connected to the backbone. Downstream from this server is the NNTP server Mediumnews. That server provides service to the server named Smallnews. If a user posts an article to Mediumnews, it will be placed on that server immediately. That server will send the article downstream, to Smallnews, so that it can be read by that server’s users. Mediumnews will also, at some point, send the article to Largenews. From Largenews, the message will be distributed to other backbone sites, which will pass the message down to their own downstream sites. In this way, all sites eventually get a copy of the message, even though Mediumnews needs to connect directly to only two other servers.

> 举例来说，假设 A 公司运行着一台名为 Largenews 的大型 Usenet 服务器，它连接到骨干网。该服务器的下游是 NNTP 服务器 Mediumnews。Mediumnews 为名为 Smallnews 的服务器提供服务。如果用户向 Mediumnews 发布一篇文章，该文章会立即存放在 Mediumnews 上。Mediumnews 会将文章向下游发送到 Smallnews，以便后者的用户可以阅读。同时，Mediumnews 也会在某个时刻将该文章发送到 Largenews。随后，Largenews 会将该消息分发给其他骨干站点，这些骨干站点再将消息传递给各自的下游站点。这样，尽管 Mediumnews 只需要直接连接另外两台服务器，所有站点最终都会收到该消息的副本。

The term used to describe how news is propagated with NNTP is flooding. This is because of the way that a message begins in one server and floods outward from it, eventually reaching the backbone sites, and then going down all the downstream “rivers” to reach every site on Usenet.

> 用来描述 NNTP 如何传播新闻的术语是“泛洪”（flooding）。这是因为消息从一台服务器开始，像洪水一样向外扩散，最终到达骨干站点，然后沿着所有下游“河流”流淌，到达 Usenet 上的每一个站点。

Even though I described the logical Usenet network as a hierarchy, it is not a strict hierarchy. For redundancy, many NNTP servers maintain connections to multiple other servers to ensure that news propagates quickly. The transmission of articles can be controlled by looking at message IDs to avoid duplication of messages that may be received simultaneously by one server from more than one neighbor.

> 尽管我将逻辑 Usenet 网络描述为一个层次结构，但它并不是一个严格的层次结构。为了实现冗余，许多 NNTP 服务器会与多台其他服务器保持连接，以确保新闻能够快速传播。通过检查消息 ID 可以控制文章的传输，从而避免某台服务器同时从多个邻居接收到重复消息。

### Basic NNTP Propagation Methods / 基本 NNTP 传播方法

Now let’s look at how messages are actually propagated between servers using NNTP. There are two techniques by which this can be done:

> 现在让我们看看消息实际上是如何通过 NNTP 在服务器之间传播的。实现这一目标有两种技术：

- In the push model, as soon as a server receives a new message, it immediately tells its upstream and downstream neighbors about the message and asks them if they want a copy of it.

> - 在推模式（push model）中，服务器一旦收到新消息，就会立即将此消息通知其上游和下游邻居，并询问它们是否需要该消息的副本。

- In the pull model, servers do not offer new articles to their neighbors. The neighboring servers must ask for a list of new messages if they want to see what has arrived since the last connection was established, and then request that the new messages be sent to them.

> - 在拉模式（pull model）中，服务器不会主动向其邻居提供新文章。相邻服务器如果想知道自上次建立连接以来到达了哪些新消息，就必须主动请求新消息列表，然后再请求将新消息发送给自己。

Both techniques have advantages and disadvantages, but pushing is the model most commonly used today.

> 这两种技术各有优缺点，但推模式是目前最常用的模型。

> **[Key Concept / 核心概念]** One important role that NNTP plays is its propagation of articles between Usenet servers, which is what makes the entire system possible. Two models are used for article propagation: the push model, in which a server that receives a new message offers it to connected servers immediately, and the pull model, where servers that receive new messages hold them until they are requested by other servers. The push model is usually preferred since it allows for quicker communication of messages around the system.
>
> NNTP 发挥的一个重要作用是在 Usenet 服务器之间传播文章，正是这一点使整个系统得以运行。文章传播使用两种模型：推模式（push model）和拉模式（pull model）。在推模式中，收到新消息的服务器会立即将其提供给相连的服务器；在拉模式中，收到新消息的服务器会保留这些消息，直到其他服务器请求时才发送。通常更倾向于使用推模式，因为它能让消息在整个系统中传播得更快。

### Article Propagation Using the Push Model / 使用推模式传播文章

Using the push model, when the administrators of an NNTP server establish a service relationship with an upstream Usenet service provider, they furnish the provider with a list of newsgroups that the downstream server wants to carry. Whenever a new article arrives at the upstream server within that list of groups, it is automatically sent to the downstream site. This saves the downstream server from constantly having to ask whether anything has arrived.

> 使用推模式时，当 NNTP 服务器的管理员与上游 Usenet 服务提供商建立服务关系时，他们会向提供商提供一份下游服务器希望承载的新闻组列表。每当上游服务器收到属于该列表中新闻组的新文章时，都会自动将其发送到下游站点。这样下游服务器就无需不断地询问是否有新文章到达。

In the classic NNTP protocol as defined in RFC 977, the exchange of articles is based on the push model and performed using the IHAVE command. Returning to the example in the previous section, suppose three new messages arrive at the Largenews server. It would establish an NNTP connection to the Mediumnews server and use IHAVE to provide the message IDs of each of the three new messages, one at a time. (NNTP commands are described later in this chapter.) The Mediumnews server would respond to each one, indicating whether or not it already had that message. If not, Largenews would send it the message. An example of an article transaction using the push model of propagation is illustrated in Figure 85-3.

> 在 RFC 977 定义的经典 NNTP 协议中，文章交换基于推模式，并使用 IHAVE 命令执行。回到上一节的例子，假设 Largenews 服务器收到了三条新消息。它会建立到 Mediumnews 服务器的 NNTP 连接，并使用 IHAVE 命令逐一提供这三条新消息的消息 ID（本章稍后将介绍 NNTP 命令）。Mediumnews 服务器会对每一条做出响应，指示自己是否已经拥有该消息。如果没有，Largenews 就会把该消息发送给它。图 85-3 展示了一个使用推模式传播的文章交互示例。

![Figure 85-3: NNTP article propagation using the push model / 图 85-3：使用推模式的 NNTP 文章传播](images/fig_85_3.png)

*Figure 85-3: NNTP article propagation using the push model This example shows how Usenet articles are moved between servers using the conventional push model of propagation. Here, the device acting as an NNTP client (which may, in fact, be an NNTP server) has two messages available to offer to the server. It sends the IHAVE command specifying the message ID of the first message, but the server already has that message, so it sends a 435 (Do Not Send) reply. The client then issues an IHAVE with the second message ID. The server wants this one, so it sends a 335 reply. The client sends the Usenet message, ending with a single period on a line by itself. The server indicates that it received the message, and the client, finished with its transactions, quits the session.*

> *图 85-3：使用推模式的 NNTP 文章传播 该示例展示了如何使用传统的推模式传播在服务器之间移动 Usenet 文章。在这里，充当 NNTP 客户端的设备（实际上它可能是一台 NNTP 服务器）有两条消息可以提供给服务器。它发送指定第一条消息 ID 的 IHAVE 命令，但服务器已经拥有该消息，因此发送 435（Do Not Send，不要发送）回复。客户端随后发送带有第二条消息 ID 的 IHAVE 命令。服务器需要这条消息，因此发送 335 回复。客户端发送这条 Usenet 消息，并以单独一行的单个句点结束。服务器表明已收到消息，客户端完成事务后退出会话。*

The main advantage of this technique is that it ensures that a server is not sent a duplicate copy of a message that it already has. The problem with it in modern Usenet is that it is slow, because the server must respond to the IHAVE command before the message or the next command can be sent by the client.

> 这种技术的主要优点是确保不会向服务器发送它已经拥有的消息的重复副本。但在现代 Usenet 中，它的问题在于速度慢，因为服务器必须先响应 IHAVE 命令，客户端才能发送消息或下一条命令。

### Improving Propagation Efficiency with Streaming Mode / 使用流模式提高传播效率

One of the more important NNTP extensions is streaming mode, which changes how news pushing is done. (NNTP command extensions are described later in this chapter.) When this mode is enabled, the client machine uses the CHECK command instead of IHAVE to ask the server if it wants a particular message. The server responds to indicate if it wants the message; if it does, the client sends the message with the TAKETHIS command.

> NNTP 较重要的扩展之一是流模式（streaming mode），它改变了新闻推送的方式（本章稍后将介绍 NNTP 命令扩展）。启用此模式后，客户端机器使用 CHECK 命令而不是 IHAVE 来询问服务器是否需要某条特定消息。服务器会回复是否需要该消息；如果需要，客户端就使用 TAKETHIS 命令发送消息。

The benefit of CHECK/TAKETHIS is that the client does not need to wait for a reply to CHECK before sending the next command. While the client is waiting for a reply to the first CHECK command, it can do something else, like sending the next CHECK command, allowing commands to be streamed for greater efficiency. So, the client could send a CHECK command for the first new message, then a CHECK for the second, while waiting for a reply from the server to the first one. Many CHECK commands could be sent in a stream, and then TAKETHIS commands sent for each reply received to CHECK commands sent earlier indicating that the message was wanted by the server.

> CHECK/TAKETHIS 的好处在于客户端在发送下一条命令之前无需等待 CHECK 的回复。在等待第一条 CHECK 命令的回复时，客户端可以执行其他操作，例如发送下一条 CHECK 命令，从而允许命令以流的形式传输以提高效率。因此，客户端可以在等待服务器对第一条消息的回复期间，先为第一条新消息发送 CHECK 命令，再为第二条发送 CHECK 命令。客户端可以以流的方式连续发送许多 CHECK 命令，然后针对之前发送的、且服务器回复表明需要该消息的每一条 CHECK 命令，再发送 TAKETHIS 命令。

### Article Propagation Using the Pull Model / 使用拉模式传播文章

The pull model is implemented using the NEWNEWS and ARTICLE commands. The client connects to the server and sends the NEWNEWS command with a date specifying the date and time that it last checked for new messages. The server responds with a set of message IDs for new articles that have arrived since that date. The client then requests each new message using the ARTICLE command.

> 拉模式使用 NEWNEWS 和 ARTICLE 命令实现。客户端连接到服务器并发送 NEWNEWS 命令，其中包含指定其上次检查新消息的日期和时间。服务器返回自该日期以来到达的新文章的消息 ID 集合。然后，客户端使用 ARTICLE 命令逐一请求每条新消息。

Note that the push and pull models can be combined in a single session. A client can connect to a server, use NEWNEWS to check for new messages on that server, and then IHAVE or CHECK inform the server about new messages the client wants to send. In practice, it is more common for only one or the other of the models to be used between a pair of servers for any given exchange.

> 请注意，推模式和拉模式可以在单个会话中结合使用。客户端可以连接到服务器，使用 NEWNEWS 检查该服务器上的新消息，然后使用 IHAVE 或 CHECK 将客户端想要发送的新消息通知服务器。实际上，对于一对服务器之间的任何给定交换，更常见的做法是仅使用其中一种模型。

In addition to propagating new messages, NNTP is also used to allow servers to communicate information about new newsgroups that have been created. This is done using the NEWGROUPS command, which is specified with a date and time like NEWNEWS. In response, the server sends to the client a list of new newsgroups that have been created since the specified date and time.

> 除了传播新消息之外，NNTP 还用于允许服务器之间传达有关新创建新闻组的信息。这是通过使用 NEWGROUPS 命令完成的，该命令像 NEWNEWS 一样指定日期和时间。作为响应，服务器会向客户端发送自指定日期和时间以来创建的新新闻组列表。

## NNTP Client-Server Communication Process: News Posting and Access / NNTP 客户端-服务器通信过程：新闻发布与访问

One critical area where NNTP differs from its progenitor, SMTP, is that NNTP is not just used for interserver communication. It is also used for the initial posting of Usenet messages, as well as reading the messages. In fact, the majority of NNTP commands deals with the interaction between user client machines and NNTP servers, not communication between servers.

> NNTP 与其前身 SMTP 的一个关键区别在于，NNTP 不仅用于服务器之间的通信，还用于 Usenet 消息的初始发布以及阅读。事实上，大多数 NNTP 命令处理的是用户客户端机器与 NNTP 服务器之间的交互，而不是服务器之间的通信。

An NNTP client is any software program that knows the NNTP protocol and is designed to provide user access to Usenet. NNTP clients are usually called newsreaders, and they provide two main capabilities to a user: posting and reading Usenet messages. Usenet newsreaders exist for virtually all hardware and software platforms, and they range greatly in terms of capabilities, user interface, and other characteristics. Most people today use a Usenet newsreader on a client computer that must make NNTP connections to a separate NNTP server to read and post news. These programs are analogous to email clients, and, in fact, many email clients also function as NNTP clients.

> NNTP 客户端是任何了解 NNTP 协议并旨在为用户提供 Usenet 访问的软件程序。NNTP 客户端通常被称为新闻阅读器（newsreader），它们为用户提供两项主要功能：发布和阅读 Usenet 消息。几乎所有硬件和软件平台都有 Usenet 新闻阅读器，它们在功能、用户界面和其他特性方面差异很大。如今，大多数人在客户端计算机上使用 Usenet 新闻阅读器，它必须与单独的 NNTP 服务器建立 NNTP 连接来阅读和发布新闻。这些程序类似于电子邮件客户端，事实上，许多电子邮件客户端也可以用作 NNTP 客户端。

### News Posting, Access, and Reading / 新闻发布、访问与阅读

Posting a Usenet message is the first step in the overall Usenet communication process (although many Usenet articles are actually replies to other articles, so it’s a bit of a chicken-and-egg situation). Article posting is quite straightforward with NNTP. The client establishes a connection to the server and issues the POST command. If the server is willing to accept new articles, it replies with a prompt for the client to send it the article. The article is then transmitted by the client to the server. Some newsreaders may batch new articles, so they can be sent in a single NNTP session, rather than submitting them one at a time.

> 发布 Usenet 消息是整个 Usenet 通信过程的第一步（尽管许多 Usenet 文章实际上是对其他文章的回复，所以这有点像先有鸡还是先有蛋的问题）。使用 NNTP 发布文章非常直接。客户端建立与服务器的连接并发出 POST 命令。如果服务器愿意接受新文章，它会回复一个提示，要求客户端发送文章。然后客户端将文章传输给服务器。某些新闻阅读器可能会批处理新文章，以便在单个 NNTP 会话中发送，而不是一次只提交一篇。

Newsreaders also establish an NNTP connection to a server to read Usenet articles. NNTP provides a large number of commands to support a variety of different article access and retrieval actions that may be taken by a user. The first step in reading is sometimes to examine the list of available newsgroups. Using the LIST command, the client requests from the server a list of the newsgroups available for reading and posting. RFC 977 defines the basic LIST command, which returns a list of all groups to the client. RFC 2980 defines numerous extensions to the command to allow a client to retrieve only certain types of information about groups on the server. Since the number of Usenet newsgroups is so large today, this listing of newsgroups is usually skipped unless the user specifically requests it.

> 新闻阅读器还会建立与服务器的 NNTP 连接来阅读 Usenet 文章。NNTP 提供了大量命令来支持用户可能执行各种不同的文章访问和检索操作。阅读的第一步有时是查看可用新闻组列表。客户端使用 LIST 命令向服务器请求可供阅读和发布的新闻组列表。RFC 977 定义了基本的 LIST 命令，该命令向客户端返回所有新闻组的列表。RFC 2980 为该命令定义了许多扩展，允许客户端仅检索服务器上有关新闻组的某些特定类型的信息。由于如今 Usenet 新闻组的数量极其庞大，除非用户特别要求，否则通常会跳过列出新闻组这一步。

The next step in Usenet message access is typically to select a newsgroup to read from the list of groups available. Again, since there are so many groups today, most newsreaders allow a user to search for a group name using a pattern or partial name string. The GROUP command is then sent to the server with the name of the selected group. The server returns the first and last current article numbers for the group to the client.

> 访问 Usenet 消息的下一步通常是从可用组列表中选择一个要阅读的新闻组。同样，由于如今新闻组数量众多，大多数新闻阅读器允许用户使用模式或部分名称字符串来搜索组名。然后，客户端向服务器发送带有选定组名的 GROUP 命令。服务器将当前该组的第一篇和最后一篇文章编号返回给客户端。

Messages are identified in two ways: one absolute and the other site-specific. The article’s message ID is a fixed identifier that can be used to uniquely represent it across Usenet; this is what is used in interserver communication to determine whether each site has a copy of a given message. In contrast, article numbers are server-specific; they represent the numbers assigned to those articles as they arrived at that server and are used as a shorthand to more easily refer to articles in a newsgroup. Thus, the same message will have a different article number on each NNTP server. Article numbers are used for convenience, since they are much shorter than message IDs. During a session, the NNTP server also maintains a current article pointer, which can be used for stepping sequentially through a newsgroup.

> 消息有两种标识方式：一种是绝对的，另一种是特定于站点的。文章的消息 ID（message ID）是一个固定标识符，可在整个 Usenet 上唯一地表示它；这就是服务器间通信中用来确定每个站点是否拥有给定消息副本的标识。相比之下，文章编号（article number）是特定于服务器的；它们表示文章到达该服务器时分配的编号，用作更方便地引用新闻组中文章的简写。因此，同一条消息在每台 NNTP 服务器上会有不同的文章编号。使用文章编号是为了方便，因为它们比消息 ID 短得多。在会话期间，NNTP 服务器还会维护一个当前文章指针（current article pointer），可用于按顺序遍历新闻组。

### News Access Methods / 新闻访问方法

There are several different ways that the newsreader can access messages in a group, depending on how it is programmed and what the user of the software wants. The news access methods include the following:

> 根据新闻阅读器的编程方式以及软件用户的需求，新闻阅读器有几种不同的方式来访问组中的消息。新闻访问方法包括以下几种：

**Full Newsgroup Retrieval** The brute-force technique is for the client to simply request that the server send it all the messages in the group. The client issues the ARTICLE command to select the first current message in the group, using the first article number returned by the GROUP command. This sets the server’s internal pointer for the session to point to the first article, so it can be retrieved. The NEXT command is then used to advance the pointer to the next message, and the ARTICLE command is used to retrieve it. This continues until the entire group has been read. Figure 85-4 illustrates the process. The retrieved messages are stored by the newsreader and available for instant access by the user. This method is most suitable for relatively small newsgroups and/or users with fast Internet connections.

> **完整新闻组检索（Full Newsgroup Retrieval）** 这种蛮力技术是让客户端直接请求服务器将组中的所有消息都发送给它。客户端使用 GROUP 命令返回的第一篇文章编号发出 ARTICLE 命令，以选择组中的第一条当前消息。这会将该会话的服务器内部指针设置为指向第一篇文章，从而可以将其检索出来。随后使用 NEXT 命令将指针推进到下一条消息，并使用 ARTICLE 命令检索它。这个过程一直持续到读取完整个组。图 85-4 说明了这一过程。检索到的消息由新闻阅读器存储，供用户即时访问。此方法最适合相对较小的新闻组和/或拥有快速互联网连接的用户。

**Newsgroup Header Retrieval** Since downloading an entire newsgroup is time-consuming, many newsreaders compromise by downloading the headers of all messages instead of the full message. The process is the same as for full newsgroup retrieval, but the HEAD command is used to retrieve just an article’s headers. This takes less time than retrieving each message in its entirety using the ARTICLE command. The XHDR command extension can also be used, if the server supports it, to more efficiently retrieve only a subset of the headers for the messages, such as the subject line and author.

> **新闻组报头检索（Newsgroup Header Retrieval）** 由于下载整个新闻组非常耗时，许多新闻阅读器采取折中方案，只下载所有消息的报头而不是完整消息。该过程与完整新闻组检索相同，但使用 HEAD 命令仅检索文章的报头。这比使用 ARTICLE 命令检索每条完整消息所花的时间更少。如果服务器支持，还可以使用 XHDR 命令扩展来更高效地仅检索消息报头的子集，例如主题行和作者。

**Individual Article Retrieval** It is also possible to retrieve a single message from a group, using the ARTICLE command and specifying the article’s message identifier.

> **单篇文章检索（Individual Article Retrieval）** 也可以使用 ARTICLE 命令并指定文章的消息标识符，从组中检索单条消息。

> **[Key Concept / 核心概念]** While NNTP is best known for its role in interserver propagation, it is also used by Usenet clients to write and read articles. Different commands provide flexibility in how articles can be read by a client device. A client can retrieve an entire newsgroup, only a set of newsgroup headers, or individual articles. Other commands also support various administrative functions.
>
> 虽然 NNTP 最广为人知的是它在服务器间传播中的作用，但它也被 Usenet 客户端用于编写和阅读文章。不同的命令为客户端设备阅读文章的方式提供了灵活性。客户端可以检索整个新闻组、仅检索一组新闻组报头，或者检索单篇文章。其他命令还支持各种管理功能。

### Other Client/Server Functions / 其他客户端/服务器功能

In addition to reading and posting, NNTP includes commands to support other miscellaneous tasks that a Usenet user may wish to perform. The client can ask the server for help information by using the HELP command or get a list of new newsgroups by using the NEWGROUPS command.

> 除了阅读和发布之外，NNTP 还包括支持 Usenet 用户可能希望执行的其他杂项任务的命令。客户端可以使用 HELP 命令向服务器请求帮助信息，或者使用 NEWGROUPS 命令获取新新闻组的列表。

Most modern newsreaders include capabilities that go far beyond the basic posting and reading functions previously described. Most maintain their own sets of configuration files that allow a user to maintain a set of favorite subscribed newsgroups, rather than needing to choose a group to read from the master list each time Usenet is accessed. Newsreaders also keep track of which articles have been read by a user in each subscribed newsgroup, so users do not need to wade through a whole newsgroup to see new messages that have been posted.

> 大多数现代新闻阅读器包含的功能远远超出了前面描述的基本发布和阅读功能。大多数阅读器都维护自己的一组配置文件，允许用户管理一组收藏的已订阅新闻组，而不必在每次访问 Usenet 时都从主列表中选择要阅读的组。新闻阅读器还会跟踪用户在每个已订阅的新闻组中已经阅读过哪些文章，这样用户就无需浏览整个新闻组就能看到新发布的消息。

![Figure 85-4: NNTP full newsgroup retrieval process / 图 85-4：NNTP 完整新闻组检索过程](images/fig_85_4.png)

*Figure 85-4: NNTP full newsgroup retrieval process There are many ways that an NNTP client can access and read Usenet messages on a server. One common method is to retrieve the entire contents of a newsgroup. In this example, the client uses the GROUP command to select the newsgroup comp.protocols.tcp-ip for reading; the server responds with a 211 (Group Selected) reply, which includes important statistics about the group. The client uses the ARTICLE command with the number of the first article in the group, 177, to read it from the server. The server then sends the message line by line, ending it with a single period on a line. The client uses the NEXT command to tell the server to advance its internal article pointer to the next message, which often will not be the next consecutive number after the one just read; here it is 179. The client can then read that message by sending the ARTICLE command by itself. Since no parameters are given, the server returns the current message (179).*

> *图 85-4：NNTP 完整新闻组检索过程 NNTP 客户端有多种方式访问和阅读服务器上的 Usenet 消息。一种常见的方法是检索新闻组的全部内容。在此示例中，客户端使用 GROUP 命令选择新闻组 comp.protocols.tcp-ip 进行阅读；服务器以 211（Group Selected，组已选定）回复作为响应，其中包含有关该组的重要统计信息。客户端使用带有组中第一篇文章编号 177 的 ARTICLE 命令，从服务器读取它。然后服务器逐行发送消息，并以单独一行的单个句点结束。客户端使用 NEXT 命令告诉服务器将其内部文章指针推进到下一条消息，这通常不是刚读完那篇的下一个连续编号；这里是 179。然后客户端可以通过单独发送 ARTICLE 命令来读取该消息。由于没有给出参数，服务器返回当前消息（179）。*

### Article Threading / 文章线索化

One particularly useful enhancement to basic Usenet article reading is threading. This feature allows a newsreader to display articles not strictly in either alphabetical or chronological order, but rather grouped into conversations using the information in the articles’ References headers. Threading is especially useful in busy newsgroups, as it allows users to see all the articles in a particular discussion at once, rather than trying to juggle messages from many conversations simultaneously.

> 对基本 Usenet 文章阅读的一项特别有用的增强功能是线索化（threading）。此功能允许新闻阅读器不严格按字母顺序或时间顺序显示文章，而是使用文章 References 报头中的信息将其分组为对话。线索化在繁忙的新闻组中尤其有用，因为它允许用户一次性查看某个特定讨论中的所有文章，而不必同时在许多对话的消息之间来回切换。

A problem with threading is that it takes a long time for a newsreader to sift through all those References lines and construct the article threads. To speed up this process, many servers now cache extra threading or overview information for newsgroups, which can be retrieved by the client to save time when a newsgroup is opened. This is done using the XTHREAD or XOVER NNTP command extensions.

> 线索化的一个问题是新闻阅读器需要很长时间来筛选所有这些 References 行并构建文章线索。为了加快此过程，许多服务器现在为新闻组缓存额外的线索或概览信息，客户端可以在打开新闻组时检索这些信息以节省时间。这是通过使用 XTHREAD 或 XOVER NNTP 命令扩展来完成的。

## NNTP Commands and Command Extensions / NNTP 命令与命令扩展

One of the great strengths of the open, cooperative process used to develop Internet standards is that new protocols are usually designed by building on older ones. This saves development time and effort, and promotes compatibility between technologies. As I explained earlier in the chapter, NNTP was based in many ways on principles from SMTP; SMTP, in turn, borrowed ideas from earlier protocols: Telnet and FTP. This legacy can be seen in the similarities between NNTP commands and those of these earlier protocols.

> 用于开发互联网标准的开放合作流程的一大优势在于，新协议通常是在旧协议的基础上设计的。这节省了开发时间和精力，并促进了技术之间的兼容性。正如我在本章前面解释的那样，NNTP 在许多方面都基于 SMTP 的原理；而 SMTP 又借鉴了更早的协议：Telnet 和 FTP。这种传承可以从 NNTP 命令与这些早期协议命令的相似性中看出来。

### Command Syntax / 命令语法

As in SMTP, all NNTP commands are ASCII text that are sent over the NNTP TCP connection to an NNTP server, from the device acting as the client (which may be a newsreader client or an NNTP server itself). These are standard text strings adhering to the Telnet Network Virtual Terminal (NVT) format, terminated by the two-character carriage return/line feed (CRLF) sequence. As is the case with SMTP and FTP, you can conduct an interactive session with an NNTP server by using Telnet to connect to it on port 119.

> 与 SMTP 中一样，所有 NNTP 命令都是 ASCII 文本，由充当客户端的设备（可能是新闻阅读器客户端或 NNTP 服务器本身）通过 NNTP TCP 连接发送到 NNTP 服务器。这些是遵循 Telnet 网络虚拟终端（NVT）格式的标准文本字符串，以双字符回车/换行（CRLF）序列结尾。与 SMTP 和 FTP 的情况一样，你可以使用 Telnet 连接到端口 119，与 NNTP 服务器进行交互式会话。

The basic syntax of an NNTP command is `<command-code> <parameters>`. Unlike SMTP, NNTP commands are not restricted to a length of four characters. The parameters that follow the command are separated by one or more space characters, and are used to provide necessary information to allow the server to execute the command. NNTP commands are not case-sensitive.

> NNTP 命令的基本语法是 `<command-code> <parameters>`。与 SMTP 不同，NNTP 命令不限于四个字符的长度。命令后面的参数由一个或多个空格字符分隔，用于提供使服务器能够执行命令的必要信息。NNTP 命令不区分大小写。

### Base Command Set / 基本命令集

The main NNTP specification, RFC 977, describes the base set of commands supported by NNTP clients and servers. They are not broken into categories, but rather listed alphabetically, as I have done in Table 85-5. (The details on how many of these commands are used for news article propagation and news posting/access were provided earlier in this chapter.)

> 主要的 NNTP 规范 RFC 977 描述了 NNTP 客户端和服务器支持的基本命令集。它们没有划分为类别，而是按字母顺序列出，正如我在表 85-5 中所做的那样。（关于这些命令中许多命令如何用于新闻文章传播和新闻发布/访问的详细信息已在本章前面提供。）

![Table 85-5: NNTP Base Commands / 表 85-5：NNTP 基本命令](images/table_85_5.png)

![Table 85-5: NNTP Base Commands (continued) / 表 85-5：NNTP 基本命令（续）](images/table_85_5_cont.png)

> **[Key Concept / 核心概念]** The main NNTP standard defines a number of base NNTP commands that are used by the device initiating an NNTP connection to accomplish article propagation, posting, and reading functions. NNTP commands consist of a command code and, optionally, parameters that specify how the command is to be carried out.
>
> 主要的 NNTP 标准定义了许多基本 NNTP 命令，发起 NNTP 连接的设备使用这些命令来完成文章传播、发布和阅读功能。NNTP 命令由命令代码和（可选的）指定如何执行命令的参数组成。

### NNTP Command Extensions / NNTP 命令扩展

The base command set described in RFC 977 was sufficient to enable client-server and interserver functionality, but in many ways, it was quite basic and limited in efficiency and usefulness. As Usenet grew larger and more popular in the late 1980s, NNTP needed changes to improve its usability. In 1991, work began on a formal revision to the NNTP standard, but was never completed. Despite this, many of the concepts from that effort were adopted informally in NNTP implementations in subsequent years. In addition, some Usenet software authors created their own nonstandard features to improve the protocol, and some of these features also became de facto standards through widespread adoption.

> RFC 977 中描述的基本命令集足以实现客户端-服务器和服务器间功能，但在许多方面它非常基础，在效率和实用性上存在局限。随着 20 世纪 80 年代末 Usenet 变得越来越大、越来越受欢迎，NNTP 需要进行更改以提高可用性。1991 年，对 NNTP 标准进行正式修订的工作开始启动，但从未完成。尽管如此，该工作中的许多概念在随后的几年中被非正式地采纳到了 NNTP 实现中。此外，一些 Usenet 软件作者创建了自己的非标准功能来改进协议，其中一些功能也因被广泛采用而成为事实上的标准。

As a result, by the late 1990s, most Usenet software actually implemented variations of NNTP with capabilities far exceeding what was documented in the standard. Naturally, not all NNTP software supported the same extra features, leading to potential compatibility difficulties between servers and clients. RFC 2980, “Common NNTP Extensions,” was published in October 2000 to formalize many of these extensions to the base NNTP standard as defined in RFC 977.

> 因此，到 20 世纪 90 年代末，大多数 Usenet 软件实际上实现的 NNTP 变体的功能远远超出了标准中记录的内容。自然地，并非所有 NNTP 软件都支持相同的附加功能，这导致服务器和客户端之间可能出现兼容性困难。2000 年 10 月发布的 RFC 2980《通用 NNTP 扩展》（Common NNTP Extensions）将 RFC 977 中定义的基本 NNTP 标准的许多此类扩展正式化。

The NNTP extensions primarily consist of new NNTP commands that are added to the basic NNTP command set, as well as some minor changes to how other commands and functions of NNTP work. The extensions generally fall into three categories:

> NNTP 扩展主要由添加到基本 NNTP 命令集中的新 NNTP 命令组成，还包括对 NNTP 其他命令和功能工作方式的一些小改动。这些扩展通常分为三类：

- Extensions that improve the efficiency of NNTP message transport between servers

> - 提高服务器间 NNTP 消息传输效率的扩展

- Extensions that make NNTP more effective for client message access

> - 使 NNTP 对客户端消息访问更有效的扩展

- Miscellaneous extensions, which don’t fall into either of the preceding groups

> - 不属于前两类的杂项扩展

### NNTP Transport Extensions / NNTP 传输扩展

The first group is called the NNTP transport extensions and consists of a small group of related commands that are designed to improve interserver message propagation. Most of these implement NNTP’s stream mode, which provides a more effective way of moving large numbers of articles from one server to another, as described in the discussion of interserver communication earlier in this chapter. Table 85-6 describes the new transport commands.

> 第一组称为 NNTP 传输扩展，由一小组旨在改进服务器间消息传播的相关命令组成。其中大多数实现了 NNTP 的流模式，如本章前面关于服务器间通信的讨论所述，这为将大量文章从一台服务器移动到另一台服务器提供了更有效的方法。表 85-6 描述了这些新的传输命令。

![Table 85-6: NNTP Transport Extensions / 表 85-6：NNTP 传输扩展](images/table_85_6.png)

### NNTP Newsreader Extensions / NNTP 新闻阅读器扩展

The second group of extensions defined by RFC 2980 consists of newsreader extensions, which focus primarily on commands used by newsreader clients in interactions with NNTP servers. These extensions consist of several new commands, as well as significant enhancements to one important command that was very limited in its functionality in RFC 977: LIST.

> RFC 2980 定义的第二组扩展是新闻阅读器扩展，主要关注新闻阅读器客户端在与 NNTP 服务器交互时使用的命令。这些扩展包括几个新命令，以及对 RFC 977 中功能非常有限的一个重要命令——LIST 的重大增强。

The original LIST command has no parameters and only allows a client to retrieve the entire list of newsgroups a server carries. This may have been sufficient when there were only a few hundred Usenet newsgroups, but there are now tens of thousands. RFC 2980 defines a number of new variations of the LIST command to allow the client much more flexibility in the types of information the server returns. Table 85-7 shows the new LIST command variations.

> 原始的 LIST 命令没有参数，只允许客户端检索服务器承载的新闻组的完整列表。当只有几百个 Usenet 新闻组时，这可能就足够了，但现在有数万个新闻组。RFC 2980 定义了 LIST 命令的许多新变体，使客户端在服务器返回的信息类型方面拥有更大的灵活性。表 85-7 显示了新的 LIST 命令变体。

![Table 85-7: NNTP LIST Command Extensions / 表 85-7：NNTP LIST 命令扩展](images/table_85_7.png)

![Table 85-7: NNTP LIST Command Extensions (continued) / 表 85-7：NNTP LIST 命令扩展（续）](images/table_85_7_cont.png)

In addition to these changes to the LIST command, many new newsreader-related command extensions are defined, which are described in Table 85-8.

> 除了对 LIST 命令的这些更改之外，还定义了许多与新闻阅读器相关的新命令扩展，表 85-8 对这些扩展进行了描述。

![Table 85-8: NNTP Newsreader Extensions / 表 85-8：NNTP 新闻阅读器扩展](images/table_85_8.png)

![Table 85-8: NNTP Newsreader Extensions (continued) / 表 85-8：NNTP 新闻阅读器扩展（续）](images/table_85_8_cont.png)

### Other NNTP Extensions / 其他 NNTP 扩展

The last extension group contains the miscellaneous extensions not strictly related to either interserver or client-server NNTP interaction. There are two commands in this group: AUTHINFO and DATE. The latter is a simple command that causes the server to tell the client its current date and time. AUTHINFO is more interesting. It is used by a client to provide authentication data to a server.

> 最后一组扩展包含与服务器间或客户端-服务器 NNTP 交互都不严格相关的杂项扩展。该组中有两个命令：AUTHINFO 和 DATE。后者是一个简单的命令，使服务器告诉客户端其当前日期和时间。AUTHINFO 更有趣，它被客户端用来向服务器提供身份验证数据。

You may have noticed that there are no commands related to security described in the RFC 977 protocol. That’s because the original NNTP had no security features whatsoever. Like many protocols written before the modern Internet era, security was not considered a big issue back in the early 1980s. Most news servers were used only by people within the organization owning the server, and simple security measures were used, such as restricting access to servers by IP address or through the use of access lists.

> 你可能已经注意到，RFC 977 协议中没有描述任何与安全相关的命令。这是因为原始的 NNTP 根本没有任何安全功能。就像许多在现代互联网时代之前编写的协议一样，在 20 世纪 80 年代初，安全性并不被认为是一个大问题。大多数新闻服务器只供拥有该服务器的组织内部人员使用，并且采用了简单的安全措施，例如通过 IP 地址或使用访问列表来限制对服务器的访问。

One of the more important changes made by many NNTP software implementations as soon as Usenet grew in size was to require authentication. Modern clients will usually issue AUTHINFO as one of their first commands on establishing a connection to a server, because the server will refuse to accept most other commands before this is done. A special reply code is also added to NNTP for a server to use if it rejects a command due to improper authentication.

> 随着 Usenet 规模扩大，许多 NNTP 软件实现做出的较重要更改之一就是要求进行身份验证。现代客户端通常会在建立与服务器的连接时，将 AUTHINFO 作为其首批命令之一发出，因为在完成身份验证之前，服务器会拒绝接受大多数其他命令。NNTP 中还添加了一个特殊的回复代码，供服务器在因身份验证不当而拒绝命令时使用。

The AUTHINFO command can be invoked in several different ways. The original version of the command required the client to issue an AUTHINFO USER command with a user name, followed by AUTHINFO PASS with a password. This is simple user/password login authentication. A variation of this is the AUTHINFO SIMPLE command, where the client needs to send just a password.

> AUTHINFO 命令可以通过几种不同的方式调用。该命令的原始版本要求客户端发出带有用户名的 AUTHINFO USER 命令，随后发出带有密码的 AUTHINFO PASS 命令。这是简单的用户名/密码登录身份验证。它的一个变体是 AUTHINFO SIMPLE 命令，其中客户端只需发送密码即可。

A client and server can also agree to use more sophisticated authentication methods by employing the AUTHINFO GENERIC command. The client provides to the server the name of the authentication method it wants to use, along with any arguments required for authentication. The client and server then exchange messages and authentication information as required by the particular authenticator they are using.

> 客户端和服务器还可以通过使用 AUTHINFO GENERIC 命令来协商使用更复杂的身份验证方法。客户端向服务器提供它想要使用的身份验证方法的名称，以及身份验证所需的任何参数。然后，客户端和服务器根据它们所使用的特定身份验证器的要求交换消息和身份验证信息。

> **[Key Concept / 核心概念]** A number of limitations in its base command set led to a proliferation of nonstandard enhancements to NNTP during the 1980s and 1990s. These were eventually documented in a set of NNTP command extensions that formally supplement the original RFC 977 commands. The extensions are conceptually divided into three groups: transport extensions that refine how NNTP propagates messages, newsreader extensions that improve client article access, and miscellaneous extensions. The most important miscellaneous extension is AUTHINFO, which adds security to NNTP.
>
> NNTP 基本命令集中的许多局限性导致在 20 世纪 80 年代和 90 年代出现了大量非标准增强功能。这些功能最终被记录在一组 NNTP 命令扩展中，正式补充了原始的 RFC 977 命令。这些扩展在概念上分为三组：改进 NNTP 传播消息方式的传输扩展、改进客户端文章访问的新闻阅读器扩展，以及杂项扩展。最重要的杂项扩展是 AUTHINFO，它为 NNTP 增加了安全性。

## NNTP Status Responses and Response Codes / NNTP 状态响应与响应代码

Each time the device acting as a client in an NNTP connection sends a command, the server sends back a response. The response serves to acknowledge receipt of the command, to inform the client of the results of processing the command, and possibly to prompt for additional information. Since NNTP commands are structured and formatted in a way very similar to that of SMTP commands, I’m sure it will come as no great surprise that NNTP responses are very similar to those of SMTP (described in Chapter 77). In turn, SMTP responses are based on the system designed for replies in FTP.

> 每当在 NNTP 连接中充当客户端的设备发送一条命令时，服务器都会发回一个响应。该响应用于确认收到命令、告知客户端处理命令的结果，并可能提示需要提供其他信息。由于 NNTP 命令的结构和格式与 SMTP 命令非常相似，我相信你不会对 NNTP 响应与 SMTP 响应（在第 77 章中描述）非常相似感到惊讶。而 SMTP 响应又基于为 FTP 回复设计的系统。

The first line of an NNTP response consists of a three-digit numerical response code, as well as a line of descriptive text that summarizes the response. These response codes are structured so that each digit has a particular significance, which allows the client to quickly determine the status of the command to which the reply was sent. After the initial response line, depending on the reply, a number of additional response lines may follow. For example, a successful LIST command results in a 215 response code, followed by a list of newsgroups.

> NNTP 响应的第一行由三位数字响应代码以及一行总结该响应的描述性文本组成。这些响应代码的结构使得每位数字都具有特定含义，从而允许客户端快速确定已发送回复的命令的状态。在初始响应行之后，根据回复的不同，可能会跟随许多附加响应行。例如，成功的 LIST 命令会产生 215 响应代码，后跟新闻组列表。

> **[Background Information / 背景信息]** The discussion of FTP reply codes in Chapter 72 explains the reasons why numeric reply codes are used in addition to descriptive text.
>
> 第 72 章中关于 FTP 回复代码的讨论解释了为什么除了描述性文本之外还使用数字回复代码的原因。

As with SMTP and FTP, NNTP reply codes can be considered to be of the form xyz, where x is the first digit, y the second, and z the third. The first reply code digit (x) indicates the success, failure, or progress of the command in general terms; whether a successful command is complete or incomplete; and the general reason why an unsuccessful command did not work. The values of this digit are defined slightly differently than they are in SMTP and FTP. In some cases, the terminology is just simplified; for example, the second category is Command OK, instead of the more cryptic Positive Completion Reply. Table 85-9 shows the specific meaning of the possible values of this digit.

> 与 SMTP 和 FTP 一样，NNTP 回复代码可以看作是 xyz 的形式，其中 x 是第一位数字，y 是第二位，z 是第三位。第一位回复代码数字（x）从总体上指示命令的成功、失败或进度；成功的命令是已完成还是未完成；以及失败的命令不起作用的一般原因。该数字的值的定义与 SMTP 和 FTP 中的略有不同。在某些情况下，术语只是得到了简化；例如，第二类是“Command OK”（命令正常），而不是更晦涩的“Positive Completion Reply”（肯定完成回复）。表 85-9 显示了该数字可能值的具体含义。

![Table 85-9: NNTP Reply Code Format: First Digit Interpretation / 表 85-9：NNTP 回复代码格式：第一位数字解释](images/table_85_9.png)

The second reply code digit (y) is used to categorize messages into functional groups. This digit is used in the same general way as in SMTP and FTP, but the functional groups are different, as described in Table 85-10.

> 第二位回复代码数字（y）用于将消息分类到功能组中。该数字的使用方式与 SMTP 和 FTP 大体相同，但功能组不同，如表 85-10 所述。

![Table 85-10: NNTP Reply Code Format: Second Digit Interpretation / 表 85-10：NNTP 回复代码格式：第二位数字解释](images/table_85_10.png)

The third reply code digit (z) indicates a specific type of message within each of the functional groups described by the second digit. The third digit allows each functional group to have ten different reply codes for each reply type given by the first code digit.

> 第三位回复代码数字（z）指示第二位数字所描述的每个功能组中的特定消息类型。第三位数字允许每个功能组对于第一位代码数字给出的每种回复类型拥有十个不同的回复代码。

As in FTP and SMTP, these x, y, and z digit meanings are combined to make specific reply codes. For example, the reply code 435 is sent by the server if a client issues the IHAVE command but the server doesn’t want the article being offered. The command was correct but the reply is negative, thus it starts with 4, and the message is related to message distribution, so the middle digit is 3.

> 与 FTP 和 SMTP 中一样，这些 x、y 和 z 数字的含义组合起来构成特定的回复代码。例如，如果客户端发出 IHAVE 命令，但服务器不需要提供的文章，服务器就会发送回复代码 435。命令本身是正确的，但回复是否定的，因此它以 4 开头；并且该消息与消息分发相关，因此中间的数字是 3。

Table 85-11 contains a list of some of the more common NNTP reply codes in numerical order, along with typical reply text from the standard and additional descriptive information.

> 表 85-11 按数字顺序包含了一些较常见的 NNTP 回复代码列表，以及来自标准的典型回复文本和附加描述性信息。

![Table 85-11: NNTP Reply Codes / 表 85-11：NNTP 回复代码](images/table_85_11.png)

![Table 85-11: NNTP Reply Codes (continued) / 表 85-11：NNTP 回复代码（续）](images/table_85_11_cont.png)

![Table 85-11: NNTP Reply Codes (continued) / 表 85-11：NNTP 回复代码（续）](images/table_85_11_cont2.png)

> **[Key Concept / 核心概念]** Each command sent by the device acting as the client in an NNTP connection results in the server returning a reply. NNTP replies consist of a three-digit reply code and a string of descriptive text. These codes are modeled after those of SMTP, and in turn, FTP.
>
> 在 NNTP 连接中充当客户端的设备发送的每条命令都会导致服务器返回一个回复。NNTP 回复由三位数字回复代码和一串描述性文本组成。这些代码仿照 SMTP 的回复代码，而 SMTP 又仿照了 FTP 的回复代码。

# Chapter 86: Gopher Protocol (Gopher) / 第 86 章：Gopher 协议（Gopher）

Let’s suppose that I told you I was going to describe a TCP/IP application layer protocol designed for the specific purpose of distributed document search and retrieval. This protocol uses a client/server model of operation, where servers provide links to related resources such as files or programs that users access with client software that displays options for the user to select. You might think that I was talking about the World Wide Web, and for good reason. However, in this case, I am actually talking about one of the Web’s predecessors: the Gopher Protocol.

> 假设我告诉你，我要描述一个专为分布式文档搜索和检索而设计的 TCP/IP 应用层协议。该协议使用客户端/服务器操作模型，服务器提供指向相关资源（如文件或程序）的链接，用户通过显示选项供用户选择的客户端软件来访问这些资源。你可能会认为我在谈论万维网（World Wide Web），这很有道理。然而，在这里，我实际上是在谈论万维网的前身之一：Gopher 协议。

In this chapter, I briefly describe Gopher’s history, operation, differences from the World Wide Web, and role in the modern Internet.

> 在本章中，我将简要介绍 Gopher 的历史、工作原理、与万维网的区别，以及它在现代互联网中的角色。

## Gopher Overview and General Operation / Gopher 概述与一般操作

A good place to start our discussion of this protocol is with its name, which is well chosen for a number of reasons. The Gopher Protocol was developed at the University of Minnesota, whose sports teams are called the Golden Gophers (Minnesota is known as the Gopher State). This is the direct origin of the name, but it is also appropriate because the rodent that shares it is known for burrowing, just as the protocol is designed to “burrow” through the Internet. And of course, the term gopher also applies to a person who performs errands, such as retrieving documents (they “go fer” this and “go fer” that).

> 讨论这个协议的一个很好的起点是它的名字，这个名字的选择有很多巧妙之处。Gopher 协议是在明尼苏达大学开发的，该校的运动队被称为“黄金囊鼠队”（Golden Gophers，明尼苏达州也被称为“囊鼠之州”）。这是该名称的直接来源，但它也非常贴切，因为同名的啮齿动物以打洞而闻名，正如该协议被设计用来在互联网中“钻洞探索”一样。当然，gopher 这个词也指专门跑腿办事的人，比如取回文档（他们“去取”这个、“去取”那个，即“go fer”）。

The Gopher Protocol was developed in the late 1980s to provide a mechanism for organizing documents for easy access by students and faculty at the university. The core principle that guided the development of the system was simplicity. Gopher is designed on the basis of a small number of core principles, and it uses a very straightforward mechanism for passing information between client and server devices. It is described in RFC 1436, published in March 1993.

> Gopher 协议开发于 20 世纪 80 年代末，旨在提供一种组织文档的机制，方便大学师生访问。指导该系统开发的核心原则是简单性。Gopher 是基于少数核心原则设计的，并使用非常直接的机制在客户端和服务器设备之间传递信息。它在 1993 年 3 月发布的 RFC 1436 中进行了描述。

### Information Storage on Gopher Servers / Gopher 服务器上的信息存储

Information accessible by Gopher is stored as files on Gopher servers. It is organized in a hierarchical manner similar to the file system tree of a computer such as a Windows PC or UNIX workstation.

> 可通过 Gopher 访问的信息作为文件存储在 Gopher 服务器上。它以类似于计算机（如 Windows PC 或 UNIX 工作站）文件系统树的层次结构进行组织。

Just as a file system consists of a top-level directory (or folder) that contains files and subdirectories (subfolders), Gopher servers present information as a top-level directory that contains resources such as files, and/or subdirectories containing additional resources. Resources on different servers can be linked together by having them mentioned in each others’ resource hierarchies. It is also possible for virtual resources to be created that act as if they were files, such as programs that allow Gopher servers to be searched.

> 正如文件系统由包含文件和子目录（子文件夹）的顶级目录（或文件夹）组成一样，Gopher 服务器将信息呈现为一个顶级目录，其中包含文件等资源，以及/或包含其他资源的子目录。不同服务器上的资源可以通过在彼此的资源层次结构中被提及而链接在一起。还可以创建表现得像文件一样的虚拟资源，例如允许搜索 Gopher 服务器的程序。

### Gopher Client/Server Operation / Gopher 客户端/服务器操作

Typical use of Gopher begins with a user on a client machine creating a TCP connection to a Gopher server using well-known TCP port number 70. After the connection is established, the server waits for the client to request a particular resource by sending the server a piece of text called a selector string. Often, when a user first accesses a server, he does not know what resource to request, so a null (empty) selector string is sent. This causes the server to send back to the client a list of the resources available at the top (root) directory of the server’s file system tree.

> Gopher 的典型使用始于客户端机器上的用户使用知名 TCP 端口号 70 与 Gopher 服务器建立 TCP 连接。连接建立后，服务器等待客户端通过发送一段称为选择符字符串（selector string）的文本来请求特定资源。通常，当用户首次访问服务器时，他不知道要请求什么资源，因此会发送一个空（null）选择符字符串。这会导致服务器向客户端发回服务器文件系统树顶部（根）目录中可用资源的列表。

A directory list sent by the server consists of a set of lines, each of which describes one available resource in that directory. Each line contains the following elements, each separated by a tab character:

> 服务器发送的目录列表由一组行组成，每行描述该目录中的一个可用资源。每行包含以下元素，每个元素之间用制表符（Tab）分隔：

**Type Character and Resource Name** The first character of the line tells the client software what sort of resource the line represents. The most common type characters are 0 (zero) for a file, 1 for a subdirectory, and 7 for a search service. The rest of the characters up to the first tab character contain the name of the resource to be presented to the user.

> **类型字符和资源名称（Type Character and Resource Name）** 该行的第一个字符告诉客户端软件该行代表什么类型的资源。最常见的类型字符是：0（零）表示文件，1 表示子目录，7 表示搜索服务。直到第一个制表符之前的其余字符包含要呈现给用户的资源名称。

**Selector String** The string of text to be sent to the server to retrieve this resource.

> **选择符字符串（Selector String）** 为检索此资源而要发送给服务器的文本字符串。

**Server Name** The name of the server where the resource is located.

> **服务器名称（Server Name）** 资源所在服务器的名称。

**Server Port Number** The port number to be used for accessing this resource’s server; normally 70.

> **服务器端口号（Server Port Number）** 用于访问此资源服务器的端口号；通常为 70。

Each line ends with a carriage return/line feed (CRLF) character sequence consistent with the Telnet Network Virtual Terminal (NVT) specification. Upon sending the directory listing (or any other response) the connection between the client and server is closed.

> 每行都以符合 Telnet 网络虚拟终端（NVT）规范的回车/换行（CRLF）字符序列结尾。在发送目录列表（或任何其他响应）后，客户端和服务器之间的连接即被关闭。

After receiving this sort of directory list, the Gopher client software will display a menu to the user containing all the resource names the server provided. The user then selects his desired item from the menu, and the client retrieves it by making a connection to the appropriate server and port number, and sending the selector string of that resource. If this itself represents a subdirectory, the server will send a new directory listing for that subdirectory; if it represents some other type of resource, it will be accessed according to the requirements of the resource type.

> 收到此类目录列表后，Gopher 客户端软件会向用户显示一个包含服务器提供的所有资源名称的菜单。然后用户从菜单中选择他想要的项目，客户端通过连接到相应的服务器和端口号并发送该资源的选择符字符串来检索它。如果这本身代表一个子目录，服务器将发送该子目录的新目录列表；如果它代表某种其他类型的资源，则会根据该资源类型的要求进行访问。

For example, suppose this line were sent from the server to the client:

> 例如，假设服务器向客户端发送了下面这一行：

```text
0Gopher Introduction<Tab>intro<Tab>gopher.someserver.org<Tab>70
```

This would be presented to the user as the file called Gopher Introduction in a menu containing other options. If the user chose it, the client would initiate a connection to the Gopher server gopher.someserver.org at port 70, and then send the selector string intro to that server to retrieve the document.

> 这将在包含其他选项的菜单中作为名为“Gopher Introduction”的文件呈现给用户。如果用户选择它，客户端将启动到 Gopher 服务器 gopher.someserver.org 的 70 端口的连接，然后向该服务器发送选择符字符串 intro 以检索该文档。

### Important Differences Between Gopher and the Web / Gopher 与 Web 之间的重要区别

As I hinted at the start of this discussion, both Gopher and the Web are intended for the same basic purpose: providing access to repositories of information, with links between related documents and resources. However, they take a very different approach to how that information is accessed, especially in two key areas: user interface and resource linking.

> 正如我在本次讨论开始时所暗示的那样，Gopher 和 Web 都旨在实现相同的基本目的：提供对信息存储库的访问，并在相关文档和资源之间建立链接。然而，它们在访问这些信息的方式上采取了非常不同的方法，尤其是在两个关键领域：用户界面和资源链接。

Gopher’s presentation to the user is entirely oriented around its hierarchical file system. As a result, Gopher is inherently menu-based, and the user interface is usually based on a simple text presentation of those menus. In contrast, information on web servers can be organized in any manner and presented to the user in whatever form or fashion the owner of the server desires. The Web is much more free-form, and there is no need to use a directory structure unless that is advantageous in some way.

> Gopher 面向用户的呈现方式完全围绕其层次文件系统展开。因此，Gopher 本质上是基于菜单的，用户界面通常基于这些菜单的简单文本呈现。相比之下，Web 服务器上的信息可以以任何方式组织，并以服务器所有者希望的任何形式或方式呈现给用户。Web 的形式自由得多，除非目录结构在某种方面具有优势，否则根本不需要使用目录结构。

Linking in the Web is done directly between documents, most often using Hypertext Markup Language (HTML) tags. When someone writing Document A mentions something relevant to Document B, she puts a link to Document B directly in Document A. Gopher, on the other hand, is not designed to use links in this way. Instead, linking is intended to be done using the directory tree I described earlier.

> Web 中的链接是直接在文档之间完成的，最常使用超文本标记语言（HTML）标签。当某人编写文档 A 时提及了与文档 B 相关的内容，她会直接在文档 A 中放入指向文档 B 的链接。另一方面，Gopher 并不是为了以这种方式使用链接而设计的。相反，它的链接旨在使用我前面描述的目录树来完成。

### Gopher’s Role in the Modern Internet / Gopher 在现代互联网中的角色

There are some people who believe that Gopher is technically superior to the Web in a number of respects. They consider it cleaner to have servers do the linking, rather than having links embedded in documents. An argument can also be made that the text orientation of Gopher is efficient, better able to ensure compatibility between platforms, and also more suited to special needs situations such as low-bandwidth links and access by those with visual impairments. Some Gopher enthusiasts thus consider it to be a purer hypertext system than the Web.

> 有些人认为 Gopher 在许多方面在技术上优于 Web。他们认为由服务器来做链接比在文档中嵌入链接更整洁。还有一种观点认为，Gopher 面向文本的特点非常高效，能够更好地确保跨平台兼容性，也更适合低带宽链路和视力障碍者访问等特殊需求场景。因此，一些 Gopher 爱好者认为它是比 Web 更纯粹的超文本系统。

However, history shows us that despite Gopher predating the Web, the Web overtook it in popularity in only a few short years. Today, the Web is the 900-pound gorilla of the Internet, while most people have never even heard of Gopher. What happened?

> 然而，历史告诉我们，尽管 Gopher 早于 Web 出现，但 Web 在短短几年内就在受欢迎程度上超越了它。如今，Web 是互联网上的庞然大物，而大多数人甚至从未听说过 Gopher。这到底是怎么回事呢？

I believe the main reason why Gopher lost out to the Web is that the Web is far more flexible. Gopher’s use of text hyperlinks and server directory structures may be efficient, but it is limiting. In contrast, the Web allows information to be presented in a wide variety of ways. The open, unstructured nature of the Web makes it an ideal vehicle for the creativity of information providers and application developers. In the mid-1990s, the Web was also perfectly poised to support the transition of computing from text to graphics, and Gopher was not.

> 我认为 Gopher 输给 Web 的主要原因是 Web 要灵活得多。Gopher 使用文本超链接和服务器目录结构可能很高效，但它很有局限性。相比之下，Web 允许以多种多样的形式呈现信息。Web 开放、非结构化的特性使其成为信息提供者和应用程序开发者发挥创造力的理想载体。在 20 世纪 90 年代中期，Web 也恰好处于支持计算从文本向图形过渡的绝佳位置，而 Gopher 却没有。

Simply put, you can do more with the Web than you can with Gopher, and most people care more about functionality and breadth of options than straight efficiency. Once the Web started to gain momentum, it very quickly snowballed. It took only a couple of years before Web use was well entrenched, and Gopher was unable to compete.

> 简而言之，用 Web 能做的事情比用 Gopher 多得多，而且大多数人更关心功能和选项的广度，而不是单纯的效率。一旦 Web 开始获得发展势头，它就迅速像滚雪球一样壮大。仅仅过了几年，Web 的使用就根深蒂固，Gopher 已经无法与之竞争。

For its part, the University of Minnesota likely hastened Gopher’s demise with its controversial decision to charge licensing fees to companies that wanted to use Gopher for commercial purposes. I do not believe there was anything nefarious about this. The university was on a limited budget and wanted companies that could afford it to pay a small fee to support development of Gopher software. However, computing history has shown time and time again that there is no faster way to kill a protocol or standard than to try to charge licensing or royalty fees for it, no matter what the reason.

> 就明尼苏达大学而言，它决定向希望将 Gopher 用于商业目的的公司收取许可费，这一极具争议的决定可能加速了 Gopher 的消亡。我不认为这其中有什么险恶的用心。该校预算有限，只是希望有能力负担的公司支付一小笔费用以支持 Gopher 软件的开发。然而，计算历史一次又一次地表明，无论出于什么原因，没有什么比试图对协议或标准收取许可费或版税更快地扼杀它的方法了。

By the late 1990s, Gopher was well on its way to obsolescence. As use of the protocol dwindled, many organizations could no longer justify the cost of continuing to run Gopher servers. Even the University of Minnesota itself eventually shut down its own Gopher servers due to low utilization. The final nail in the coffin for Gopher occurred in 2002, when a security vulnerability related to Gopher was discovered in Internet Explorer, and Microsoft chose to simply remove Gopher support from the product rather than fix the problem. Today, Gopher is still around, but it is a niche protocol used only by a relatively small group of enthusiasts and a handful of organizations that have a past history of using it.

> 到 20 世纪 90 年代末，Gopher 已濒临淘汰。随着该协议使用量的减少，许多组织无法再为继续运行 Gopher 服务器的成本找到合理理由。甚至明尼苏达大学自己最终也因利用率低而关闭了自己的 Gopher 服务器。压垮 Gopher 的最后一根稻草发生在 2002 年，当时在 Internet Explorer 中发现了一个与 Gopher 相关的安全漏洞，而微软选择直接从产品中移除对 Gopher 的支持，而不是修复该问题。如今，Gopher 依然存在，但它已经成为一个小众协议，仅被相对较小的一群爱好者和少数过去有使用历史的组织所使用。

> **[Key Concept / 核心概念]** The Gopher Protocol is a distributed document search and retrieval protocol that was developed at the University of Minnesota in the late 1980s. Resources are stored on Gopher servers, which organize information using a hierarchical directory structure. Gopher clients access servers to retrieve directory listings of available resources, which are presented to the user as a menu from which an item may be selected for retrieval. Gopher’s chief advantage is simplicity and ease of use, but it lacks flexibility in presentation and the ability to effectively present graphics and multimedia. For this reason, despite Gopher predating the World Wide Web, the Web has almost entirely replaced it, and Gopher is now a niche protocol.
>
> Gopher 协议是一种分布式文档搜索和检索协议，于 20 世纪 80 年代末在明尼苏达大学开发。资源存储在 Gopher 服务器上，服务器使用层次目录结构来组织信息。Gopher 客户端访问服务器以检索可用资源的目录列表，这些列表以菜单形式呈现给用户，用户可以从中选择项目进行检索。Gopher 的主要优点是简单易用，但它缺乏呈现的灵活性，也无法有效地呈现图形和多媒体。因此，尽管 Gopher 早于万维网出现，但万维网几乎完全取代了它，Gopher 现在已成为一种小众协议。
