# The TCP/IP Guide: A Comprehensive, Illustrated Internet Protocols Reference
## 第三卷 第二部分：网络文件与资源共享协议（NFS）

- **Author / 作者**: Charles M. Kozierok
- **Original Publisher / 原版出版社**: No Starch Press
- **Scope / 范围**: Section III, Part III-2: Network File & Resource Sharing (NFS) — Chapter 58 (pp. 1026–1045)

## Table of Contents / 目录

- [Part III-2: Network File and Resource Sharing Protocols / 第 III-2 部分：网络文件与资源共享协议](#part-iii-2-network-file-and-resource-sharing-protocols-第-iii-2-部分网络文件与资源共享协议)
- [Chapter 58: Network File and Resource Sharing and the TCP/IP Network File System (NFS) / 第 58 章：网络文件与资源共享及 TCP/IP 网络文件系统（NFS）](#chapter-58-network-file-and-resource-sharing-and-the-tcpip-network-file-system-nfs-第-58-章网络文件与资源共享及-tcpip-网络文件系统nfs)
  - [File and Resource Sharing Concepts and Components / 文件与资源共享概念与组件](#file-and-resource-sharing-concepts-and-components-文件与资源共享概念与组件)
    - [The Power of File and Resource Sharing Protocols / 文件与资源共享协议的威力](#the-power-of-file-and-resource-sharing-protocols-文件与资源共享协议的威力)
    - [Components of a File and Resource Sharing Protocol / 文件与资源共享协议的组件](#components-of-a-file-and-resource-sharing-protocol-文件与资源共享协议的组件)
  - [NFS Design Goals, Versions, and Standards / NFS 设计目标、版本与标准](#nfs-design-goals-versions-and-standards-nfs-设计目标版本与标准)
    - [NFS Design Goals / NFS 设计目标](#nfs-design-goals-nfs-设计目标)
    - [NFS Versions and Standards / NFS 版本与标准](#nfs-versions-and-standards-nfs-版本与标准)
  - [NFS Architecture and Components / NFS 架构与组件](#nfs-architecture-and-components-nfs-架构与组件)
    - [NFS Main Components / NFS 主要组件](#nfs-main-components-nfs-主要组件)
    - [Other Important NFS Functions / 其他重要的 NFS 功能](#other-important-nfs-functions-其他重要的-nfs-功能)
  - [NFS Data Definition with the External Data Representation (XDR) Standard / 使用外部数据表示（XDR）标准进行 NFS 数据定义](#nfs-data-definition-with-the-external-data-representation-xdr-standard-使用外部数据表示xdr标准进行-nfs-数据定义)
    - [A Method of Universal Data Exchange: XDR / 通用数据交换方法：XDR](#a-method-of-universal-data-exchange-xdr-通用数据交换方法xdr)
    - [XDR Data Types / XDR 数据类型](#xdr-data-types-xdr-数据类型)
  - [NFS Client/Server Operation Using Remote Procedure Calls (RPCs) / 使用远程过程调用（RPC）的 NFS 客户端/服务器操作](#nfs-clientserver-operation-using-remote-procedure-calls-rpcs-使用远程过程调用rpc的-nfs-客户端服务器操作)
    - [RPC Operation and Transport Protocol Usage / RPC 操作与传输协议使用](#rpc-operation-and-transport-protocol-usage-rpc-操作与传输协议使用)
    - [Client and Server Responsibilities in NFS / NFS 中的客户端与服务器职责](#client-and-server-responsibilities-in-nfs-nfs-中的客户端与服务器职责)
    - [Client and Server Caching / 客户端与服务器缓存](#client-and-server-caching-客户端与服务器缓存)
  - [NFS Server Procedures and Operations / NFS 服务器过程与操作](#nfs-server-procedures-and-operations-nfs-服务器过程与操作)
    - [NFS Version 2 and Version 3 Server Procedures / NFS 版本 2 和版本 3 服务器过程](#nfs-version-2-and-version-3-server-procedures-nfs-版本-2-和版本-3-服务器过程)
    - [NFS Version 4 Server Procedures and Operations / NFS 版本 4 服务器过程与操作](#nfs-version-4-server-procedures-and-operations-nfs-版本-4-服务器过程与操作)
  - [NFS File System Model and the Mount Protocol / NFS 文件系统模型与挂载协议](#nfs-file-system-model-and-the-mount-protocol-nfs-文件系统模型与挂载协议)
    - [The NFS File System Model / NFS 文件系统模型](#the-nfs-file-system-model-nfs-文件系统模型)
    - [The Mount Protocol / 挂载协议](#the-mount-protocol-挂载协议)

### List of Figures / 插图目录

- Figure 58-1: NFS architectural components / 图 58-1：NFS 架构组件

---
# Part III-2: Network File and Resource Sharing Protocols / 第 III-2 部分：网络文件与资源共享协议

To the typical end user, networks were created for one main reason: to permit the sharing of information. Most information on computers exists in the form of files that reside on storage devices such as hard disks; thus, one primary purpose of networks is to let users share files. File transfer and message transfer protocols allow users to manually move files from one place to the next, but a more automated method is preferable in many cases. Internetworking protocols provide such capabilities in the form of network file and resource sharing protocols.

> 对于典型的最终用户而言，网络被创建出来有一个主要原因：允许信息共享。计算机上的大多数信息都以文件的形式存储在硬盘等存储设备上；因此，网络的一个主要目的是让用户共享文件。文件传输和消息传输协议允许用户手动将文件从一个地方移动到另一个地方，但在许多情况下，更自动化的方法更为可取。互联网络协议以网络文件与资源共享协议的形式提供了此类功能。

In this brief part, I describe network file and resource sharing protocols from the standpoint of TCP/IP networks. The one chapter here provides an overview of the concepts and operation of this class of protocols, discussing some of the elements common to the different types. It then describes the most common one defined specifically for TCP/IP: the Network File System (NFS).

> 在这简短的一部分中，我将从 TCP/IP 网络的角度介绍网络文件与资源共享协议。本部分的唯一一章概述了此类协议的概念和运作方式，讨论了不同类型协议共有的一些要素，然后介绍了专门为 TCP/IP 定义的最常见协议：网络文件系统（NFS）。

Obviously, network file and resource sharing protocols and services are closely related to the file and message transfer protocols I mentioned earlier. For example, NFS can be used to accomplish tasks similar to those performed by TCP/IP file and message transfer applications such as the File Transfer Protocol (FTP) and the Hypertext Transfer Protocol (HTTP). I consider those protocols more like specific end-user applications unto themselves, and therefore describe them in later parts on application protocols (FTP in Part III-6 and HTTP in Part III-8). I realize that this distinction between manual and automatic file transfer is somewhat arbitrary, but then, so are a lot of other things in the great world of networking.

> 显然，网络文件与资源共享协议及服务与我前面提到的文件和消息传输协议密切相关。例如，NFS 可以用来完成与 TCP/IP 文件和消息传输应用程序（如文件传输协议 FTP 和超文本传输协议 HTTP）所执行的类似任务。我认为这些协议本身更像是特定的最终用户应用程序，因此将在后面关于应用协议的部分中介绍它们（FTP 在第 III-6 部分，HTTP 在第 III-8 部分）。我意识到这种手动与自动文件传输之间的区分有些武断，不过，在广阔的网络世界里，其他很多事情也是如此。

# Chapter 58: Network File and Resource Sharing and the TCP/IP Network File System (NFS) / 第 58 章：网络文件与资源共享及 TCP/IP 网络文件系统（NFS）

File and resource sharing protocols are important because they let users seamlessly share files over a network. Due to the dominance of Microsoft operating systems in the industry, many people are familiar with the way Microsoft networking can be used in this way. However, Microsoft is somewhat of a “Johnny come lately” to file sharing protocols. Long before Microsoft Windows even existed, the Network File System (NFS) was letting users share files over a network using the UNIX operating system.

> 文件与资源共享协议之所以重要，是因为它们让用户能够通过网络无缝地共享文件。由于微软操作系统在行业中的主导地位，许多人熟悉微软网络用于此目的的方式。然而，在文件共享协议方面，微软多少算是个“后来者”。早在 Microsoft Windows 问世之前，网络文件系统（NFS）就已经让使用 UNIX 操作系统的用户能够通过网络共享文件了。

In this chapter, I provide a brief look at network file and resource sharing in TCP/IP, with a focus on the operation of NFS. I begin with a general look at file and resource sharing protocol concepts. Then I provide an overview and history of NFS, and discuss its common versions and standards. I describe the architecture of NFS and the three components that compose it. I then describe the NFS file system model and how data is encoded using the External Data Representation (XDR) standard. I explain the client/server operation of NFS using Remote Procedure Calls (RPCs). I then list the procedures and operations used in NFS, and conclude with a description of the separate NFS Mount protocol, used to attach network resources to a device.

> 在本章中，我将简要介绍 TCP/IP 中的网络文件与资源共享，重点讲解 NFS 的运作方式。我首先从总体上介绍文件与资源共享协议的概念；然后提供 NFS 的概述与历史，并讨论其常见版本和标准。接着我描述 NFS 的架构及其三个组成部分，随后介绍 NFS 文件系统模型以及如何使用外部数据表示（XDR）标准对数据进行编码。我将解释 NFS 如何利用远程过程调用（RPC）进行客户端/服务器操作，然后列出 NFS 中使用的过程与操作，最后介绍用于将网络资源挂载到设备上的独立 NFS 挂载（Mount）协议。

## File and Resource Sharing Concepts and Components / 文件与资源共享概念与组件

A primary reason why networks and internetworks are created is to allow files and other resources to be shared among computers. Thus, in any internetworking protocol stack, we need some mechanism by which users can easily move files across a network in a simple way. Application layer file and message transfer protocols like the File Transfer Protocol (FTP) and Hypertext Transfer Protocol (HTTP) were created for just this purpose: to let users access resources across a network while hiding the details of how the network operates at the layers below them.

> 创建网络和互联网络的一个主要原因是允许计算机之间共享文件和其他资源。因此，在任何互联网络协议栈中，我们都需要某种机制，使用户能够以简单的方式轻松跨网络移动文件。诸如文件传输协议（FTP）和超文本传输协议（HTTP）之类的应用层文件和消息传输协议正是为此目的而创建的：它们让用户能够跨网络访问资源，同时隐藏底层网络的运作细节。

However, even though these protocols hide the lower layers, they are somewhat manual in nature. They require a user to invoke an application protocol and use specific commands that accomplish network-based resource access. In fact, the problem with such protocols isn’t so much that they require manual intervention, but that they make sharing more difficult because they don’t allow a file to be used directly on another resource.

> 然而，尽管这些协议隐藏了较低层次的细节，但它们在本质上仍有些偏向手动操作。它们要求用户调用某个应用协议，并使用特定命令来完成基于网络的资源访问。事实上，这类协议的问题与其说在于它们需要人工干预，不如说在于它们使共享变得更困难，因为它们不允许在另一台资源上直接使用文件。

Consider a protocol like FTP. It does lets you share files between machines, but it draws a clear distinction between a file that is yours and a file that is someone else’s. If you want to use a file on Joe’s machine, you must transfer it to your machine, use it, and then transfer it back. Also, if you don’t transfer the file back, Joe might never even see the updated version.

> 以 FTP 这样的协议为例。它的确能让你在机器之间共享文件，但它明确区分了属于你的文件和属于他人的文件。如果你想使用 Joe 机器上的某个文件，就必须先将其传输到你的机器上，使用后再传回去。而且，如果你没有把文件传回去，Joe 甚至可能永远看不到更新后的版本。

### The Power of File and Resource Sharing Protocols / 文件与资源共享协议的威力

The ultimate in file and resource sharing is achieved when we can hide even the details of where the files are located and the commands required to move them around. Such a system would use an automatic sharing protocol that lets files and resources be used over a network seamlessly. Once set up, a network resource in such a scheme can be used in much the same way that one on a local computer is. Such protocols are sometimes called network file and resource sharing protocols.

> 当我们甚至能够隐藏文件的存储位置以及移动文件所需的命令细节时，文件与资源共享便达到了极致。这样的系统会使用一种自动共享协议，让文件与资源能够通过网络无缝使用。一旦设置完成，这种方案中的网络资源就可以像本地计算机上的资源一样被使用。这类协议有时被称为网络文件与资源共享协议。

It is this blurring of the line between a local file and a remote one that makes file and resource sharing protocols so powerful. Once the system is set up, users can access resources on another host as readily as on their own host. This is an extremely useful capability, especially in the modern era of client/server computing. For example, it allows a company to store information that is used by many individuals in a common place, such as in a directory on a server, where each of those individuals can access it. In essence, there is a virtual file system that spans network devices, instead of being simply on one storage device on a single computer.

> 正是这种模糊本地文件与远程文件界限的特性，使得文件与资源共享协议如此强大。系统设置好后，用户访问另一台主机上的资源就像访问自己主机上的资源一样方便。这是一项极其有用的能力，在现代客户端/服务器计算时代尤为如此。例如，它允许公司将供多人使用的信息存储在一个公共位置（比如服务器上的某个目录中），让每个人都能访问。本质上，这就形成了一个跨越网络设备的虚拟文件系统，而不再仅仅局限于单台计算机上的某个存储设备。

### Components of a File and Resource Sharing Protocol / 文件与资源共享协议的组件

File and transfer protocols allow users to share files effortlessly, but that doesn’t mean no work is involved. The work is still there, but it’s shouldered by those who write the protocol and those who administer its operation. Generally speaking, these protocols require at least the following general components:

> 文件和传输协议让用户能够毫不费力地共享文件，但这并不意味着不需要任何工作。工作依然存在，只不过是由编写协议的人和管理协议运行的人承担了。一般而言，这类协议至少需要以下通用组件：

- **File System Model and Architecture** A mechanism for defining resources and files to be shared, and for describing how the virtual file system works.

> - **文件系统模型与架构（File System Model and Architecture）**：用于定义待共享的资源和文件，并描述虚拟文件系统如何运作的机制。

- **Resource Access Method** Procedures that describe how users can attach or detach a distant resource from their local host.

> - **资源访问方法（Resource Access Method）**：描述用户如何将远程资源连接到本地主机或从本地主机分离的过程。

- **Operation Set** A set of operations for accomplishing various tasks that the users need to perform on files on other hosts.

> - **操作集（Operation Set）**：用于完成用户需要在其他主机文件上执行的各种任务的一组操作。

- **Messaging Protocol** Message formats that carry operations to be performed, status information, and more, and a protocol for exchanging these messages between devices.

> - **消息协议（Messaging Protocol）**：承载待执行操作、状态信息等内容的报文格式，以及用于在设备之间交换这些消息的协议。

- **Administrative Tools** Miscellaneous functionality needed to support the operation of the protocol and tie the other elements together.

> - **管理工具（Administrative Tools）**：支持协议运行并将其他各要素衔接在一起所需的各种辅助功能。

## NFS Design Goals, Versions, and Standards / NFS 设计目标、版本与标准

The histories of TCP/IP and the Internet are inextricably linked, as I discussed in Chapter 8. However, there is a third partner that is less often mentioned but very much part of the development history of these technologies. That is the operating system that ran on the machines in the early Internet and is still used on a large percentage of Internet servers today: the UNIX operating system.

> 正如我在第 8 章中讨论的那样，TCP/IP 和互联网的历史密不可分。不过，还有第三个较少被提及但同样深深融入这些技术发展史的伙伴，那就是运行在早期互联网机器上、且至今仍在很大一部分互联网服务器上使用的操作系统：UNIX 操作系统。

Sun Microsystems was one of the early pioneers in the development of UNIX and in TCP/IP networking. Early in the evolution of TCP/IP, certain tools were created to allow a user to access another machine over the network—after all, this is arguably the entire point of networking. Remote-access protocols such as Telnet allowed a user to log in to another host computer and use resources there. FTP allowed people to copy a file from a distant machine to their own and edit it. However, neither of these solutions really fit the bill of allowing a user to access a file on a remote machine in a way similar to how a local file is used. To fill this need, Sun created the Network File System (NFS).

> Sun Microsystems 是 UNIX 开发和 TCP/IP 网络领域的早期先驱之一。在 TCP/IP 演进的早期，人们创建了一些工具，使用户能够通过网络访问另一台机器——毕竟，这可以说是联网的全部意义所在。Telnet 等远程访问协议允许用户登录到另一台主机并使用那里的资源；FTP 允许人们将远程机器上的文件复制到自己的机器上进行编辑。然而，这两种解决方案都无法真正满足“让用户像使用本地文件一样访问远程机器上的文件”的需求。为了填补这一空白，Sun 创建了网络文件系统（NFS）。

### NFS Design Goals / NFS 设计目标

NFS was specifically designed with the goal of eliminating the distinction between a local and a remote file. To a user, after the appropriate setup is performed, a file on a remote computer can be used as if it were on a hard disk on the user’s local machine. Sun also crafted NFS specifically to be vendor-independent, to ensure that both hardware made by Sun and that made by other companies could interoperate.

> NFS 的设计目标明确地指向消除本地文件与远程文件之间的区别。对于用户来说，在完成适当设置后，远程计算机上的文件可以像位于用户本地机器硬盘上一样使用。Sun 还特意将 NFS 设计为与厂商无关，以确保 Sun 制造的硬件和其他公司制造的硬件能够互操作。

One of the most important design goals of NFS was performance. Obviously, even if you set up a file on a distant machine as if it were local, the actual read and write operations must travel across a network. Usually, this takes more time than simply sending data within a computer, so the protocol itself needed to be as lean and mean as possible. This decision led to some interesting choices, such as the use of the unreliable User Datagram Protocol (UDP) for transport in TCP/IP, instead of the reliable Transmission Control Protocol (TCP), as with most file transfer protocols. This, in turn, has interesting implications on how the protocol works as a whole.

> NFS 最重要的设计目标之一是性能。显然，即使你把远程机器上的文件设置得仿佛在本地一样，实际的读写操作仍然必须通过网络传输。这通常比简单地在计算机内部发送数据花费更多时间，因此协议本身需要尽可能精简高效。这一决定带来了一些有趣的选择，例如在 TCP/IP 中使用不可靠的用户数据报协议（UDP）进行传输，而不是像大多数文件传输协议那样使用可靠的传输控制协议（TCP）。这反过来又对整个协议的运作方式产生了有趣的影响。

Another key design goal for NFS was simplicity (which of course is related to performance). NFS servers are said to be stateless, which means that the protocol is designed so that servers do not need to keep track of which files have been opened by which clients. This allows requests to be made independently of each other, and allows a server to gracefully deal with events such as crashes without the need for complex recovery procedures.

> NFS 的另一个关键设计目标是简洁性（当然这也与性能有关）。人们常说 NFS 服务器是无状态的（stateless），这意味着协议的设计使得服务器不需要跟踪哪些客户端打开了哪些文件。这允许各个请求彼此独立地发出，并使服务器能够优雅地处理崩溃等事件，而无需复杂的恢复过程。

The protocol is also designed so that if requests are lost or duplicated, file corruption will not occur.

> 该协议还经过专门设计，即使请求丢失或重复，也不会发生文件损坏。

> **[Key Concept / 核心概念]** The Network File System (NFS) was created to allow client hosts to access files on remote servers as if they were local. It was designed primarily with the goals of performance, simplicity, and cross-vendor compatibility.
>
> 网络文件系统（NFS）的创建是为了让客户端主机能够像访问本地文件一样访问远程服务器上的文件。它的主要设计目标是性能、简洁性和跨厂商兼容性。

### NFS Versions and Standards / NFS 版本与标准

Since it was initially designed and marketed by Sun, NFS began as a de facto standard. The first widespread version of NFS was version 2 (NFSv2), and this is still the most common version of the protocol. NFSv2 was eventually codified as an official TCP/IP standard when RFC 1094, “NFS: Network File System Protocol Specification,” was published in 1989.

> 由于最初由 Sun 设计和推广，NFS 一开始是作为一种事实标准出现的。NFS 的第一个广泛使用的版本是版本 2（NFSv2），这也是目前该协议最常见的版本。1989 年，RFC 1094《NFS: Network File System Protocol Specification》发布，NFSv2 最终被正式编纂为官方 TCP/IP 标准。

NFS version 3 (NFSv3) was subsequently developed, and it was published in 1995 as RFC 1813, “NFS Version 3 Protocol Specification.” It is similar to NFSv2, but makes a few changes and adds some new capabilities. These include support for larger files and file transfers, better support for setting file attributes, and several new file access and manipulation procedures.

> 随后开发了 NFS 版本 3（NFSv3），并于 1995 年作为 RFC 1813《NFS Version 3 Protocol Specification》发布。它与 NFSv2 相似，但做了一些更改并增加了若干新功能，包括支持更大的文件和文件传输、更好地支持设置文件属性，以及新增了几个文件访问和操作过程。

NFS version 4 (NFSv4) was published in 2000 as RFC 3010, “NFS Version 4 Protocol.” Where NFSv3 contained only relatively small changes to the previous version, NFSv4 is virtually a rewrite of NFS. It includes numerous changes, most notably the following:

> NFS 版本 4（NFSv4）于 2000 年作为 RFC 3010《NFS Version 4 Protocol》发布。相比于 NFSv3 对前一版本相对较小的改动，NFSv4 几乎是对 NFS 的一次重写。它包含了大量变更，最显著的有以下几点：

- Reflecting the needs of modern internetworking, NFSv4 puts greater emphasis on security.

> - 反映现代互联网络的需求，NFSv4 更加注重安全性。

- NFSv4 introduces the concept of a compound procedure, which allows several simpler procedures to be sent from a client to a server as a group.

> - NFSv4 引入了复合过程（compound procedure）的概念，允许客户端将多个较简单的过程作为一组发送到服务器。

- NFSv4 almost doubles the number of individual procedures that a client can use in accessing a file on an NFS server.

> - NFSv4 将客户端在访问 NFS 服务器上的文件时可使用的单个过程（操作）数量几乎翻了一倍。

- NFSv4 makes a significant change in messaging, with the specification of TCP as the transport protocol for NFS.

> - NFSv4 在消息传递方面做出了重大改变，指定 TCP 作为 NFS 的传输协议。

- NFSv4 integrates the functions of the Mount protocol into the basic NFS protocol, eliminating it as a separate protocol as it is in previous versions.

> - NFSv4 将挂载（Mount）协议的功能集成到了基本的 NFS 协议中，取消了其在先前版本中作为独立协议的存在。

The NFSv4 standard also has a lot more details about implementation and optional features than the earlier standards—it’s 275 pages long. So much for simplicity! RFC 3010 was later updated by RFC 3530, “Network File System (NFS) Version 4 Protocol,” in April 2003. This standard makes several further revisions and clarifications to the operation of NFSv4.

> NFSv4 标准在实现细节和可选功能方面也比早期标准详尽得多——它足足有 275 页长。简洁性也就到此为止了！RFC 3010 后来在 2003 年 4 月被 RFC 3530《Network File System (NFS) Version 4 Protocol》更新。该标准对 NFSv4 的运作方式进行了多项进一步的修订和澄清。

## NFS Architecture and Components / NFS 架构与组件

NFS follows the classic TCP/IP client/server model of operation. A hard disk or a directory on a storage device of a particular computer can be set up by an administrator as a shared resource. This resource can then be accessed by client computers, which mount the shared drive or directory, causing it to appear as if it were a local directory on the client machine. Some computers may act as only servers or only clients; others may be both, sharing some of their own resources and accessing resources provided by others.

> NFS 遵循经典的 TCP/IP 客户端/服务器运作模式。管理员可以将某台计算机存储设备上的硬盘或目录设置为共享资源。客户端计算机随后可以通过挂载该共享驱动器或目录来访问这一资源，使其看起来就像是客户端机器上的本地目录一样。有些计算机可能只充当服务器或只充当客户端；而另一些则可能两者兼而有之，既共享自己的一些资源，又访问其他计算机提供的资源。

Considered from the perspective of the TCP/IP protocol suite as a whole, NFS is a single protocol that resides at the application layer of the TCP/IP (DOD) model (described in Chapter 8). This TCP/IP layer encompasses the session, presentation, and application layers of the OSI Reference Model (described in Chapter 6). As I have said before in this book, I don’t see much value in trying to differentiate between layers 5 through 7 most of the time. In some situations, however, these layers can be helpful in understanding the architecture of a protocol, and that’s the case with NFS.

> 从整个 TCP/IP 协议族的角度来看，NFS 是位于 TCP/IP（DOD）模型（见第 8 章）应用层的单一协议。TCP/IP 的这一层涵盖了 OSI 参考模型（见第 6 章）的会话层、表示层和应用层。正如我在本书前面说过的，大多数时候我觉得尝试区分第 5 层到第 7 层并没有太大意义。但在某些情况下，这些层次有助于理解协议的架构，NFS 就是这种情况。

### NFS Main Components / NFS 主要组件

The operation of NFS is defined in the form of three main components that can be viewed as logically residing at each of the three OSI model layers corresponding to the TCP/IP application layer, as illustrated in Figure 58-1:

> NFS 的运作方式以三个主要组件的形式定义，在逻辑上它们可以被视为分别位于与 TCP/IP 应用层相对应的三个 OSI 模型层次上，如图 58-1 所示：

- **Remote Procedure Call (RPC)** RPC is a generic session layer service used to implement client/server internetworking functionality. It extends the notion of a program calling a local procedure on a particular host computer to the calling of a procedure on a remote device across a network.

> - **远程过程调用（RPC）**：RPC 是一种通用的会话层服务，用于实现客户端/服务器互联网络功能。它将程序在特定主机上调用本地过程的概念扩展到了跨网络调用远程设备上的过程。

- **External Data Representation (XDR)** XDR is a descriptive language that allows data types to be defined in a consistent manner. XDR conceptually resides at the presentation layer. Its universal representations allow data to be exchanged using NFS between computers that may use very different internal methods of storing data.

> - **外部数据表示（XDR）**：XDR 是一种描述性语言，允许以一致的方式定义数据类型。在概念上，XDR 位于表示层。其通用表示法允许内部数据存储方式可能大不相同的计算机之间通过 NFS 交换数据。

- **NFS Procedures and Operations** The actual functionality of NFS is implemented in the form of procedures and operations that conceptually function at layer 7 of the OSI model. These procedures specify particular tasks to be carried out on files over the network, using XDR to represent data and RPC to carry the commands across an internetwork.

> - **NFS 过程与操作（NFS Procedures and Operations）**：NFS 的实际功能以在概念上运行于 OSI 模型第 7 层的过程和操作的形式实现。这些过程指定了要在网络文件上执行的特定任务，使用 XDR 来表示数据，并使用 RPC 在互联网络上传输命令。

These three key “subprotocols,” if you will, compose the bulk of the NFS protocol. Each is described in more detail in a separate section in this chapter.

> 如果你愿意的话，可以把这三个关键的“子协议”看作构成了 NFS 协议的主体。本章后续将分别用独立的节对它们进行更详细的介绍。

![Figure 58-1: NFS architectural components / 图 58-1：NFS 架构组件](images/fig_58_1.png)

> **[Key Concept / 核心概念]** NFS resides architecturally at the TCP/IP application layer. Even though in the TCP/IP model no clear distinction is made generally between the functions of layers 5 through 7 of the OSI Reference Model, NFS’s three subprotocols correspond well to those three layers as shown. NFS resides architecturally at the application layer of the TCP/IP model. Its functions are implemented primarily through three distinct functional components that implement the functions of layers 5 through 7 of the OSI Reference Model: the Remote Procedure Call (RPC), which provide session-layer services; the External Data Representation (XDR) standard, which manages data representation and conversion; and NFS procedures and operations, which allow application layer tasks to be performed using the other two components.
>
> 在架构上，NFS 位于 TCP/IP 应用层。尽管在 TCP/IP 模型中通常并不对 OSI 参考模型第 5 层至第 7 层的功能做明确区分，但 NFS 的三个子协议与这三个层次对应得非常好，如图所示。NFS 在架构上位于 TCP/IP 模型的应用层，其功能主要通过三个独立的功能组件实现，分别对应 OSI 参考模型的第 5 至第 7 层：提供会话层服务的远程过程调用（RPC）；管理数据表示与转换的外部数据表示（XDR）标准；以及利用前两个组件来执行应用层任务的 NFS 过程与操作。

### Other Important NFS Functions / 其他重要的 NFS 功能

Aside from it three main components, the NFS protocol as a whole involves a number of other functions, most notably the following:

> 除了这三个主要组件之外，NFS 协议整体还涉及许多其他功能，其中最显著的有以下几项：

- **Mount Protocol** A specific decision was made by the creators of NFS to not have NFS deal with the particulars of file opening and closing. Instead, a separate protocol called the Mount protocol is used for this purpose. Accessing a file or other resource over the network involves first mounting it using this protocol. The Mount protocol is architecturally distinct, but obviously closely related to NFS, and is even defined in an appendix of the NFS standard. I describe it in the last section in this chapter. (Note that in NFSv4, the functions of the Mount protocol have been incorporated into NFS proper.)

> - **挂载协议（Mount Protocol）**：NFS 的创建者在设计时特意决定不让 NFS 处理文件打开和关闭的具体细节，而是为此使用一个独立的协议，称为挂载（Mount）协议。通过网络访问文件或其他资源时，需要先使用此协议将其挂载。挂载协议在架构上是独立的，但显然与 NFS 密切相关，甚至就定义在 NFS 标准的附录中。我将在本章最后一节介绍它。（请注意，在 NFSv4 中，挂载协议的功能已被纳入 NFS 本身。）

- **NFS File System Model** NFS uses a particular model to implement the directory and file structure of the systems that use it. This model is closely based on the file system model of UNIX, but is not specific to only that operating system. It is discussed in conjunction with the explanation of the Mount protocol at the end of this chapter.

> - **NFS 文件系统模型（NFS File System Model）**：NFS 使用特定的模型来实现使用它的系统的目录和文件结构。该模型紧密基于 UNIX 的文件系统模型，但并不仅限于该操作系统。它将在本章末尾结合挂载协议的说明一并讨论。

- **Security** Versions 2 and 3 of NFS include only limited security provisions. They use UNIX-style authentication to check permissions for various operations. NFSv4 greatly increases the security options available for NFS implementations. These include provisions for multiple authentication and encryption algorithms, and many changes to the protocol as a whole to make it more secure.

> - **安全性（Security）**：NFS 的版本 2 和版本 3 仅包含有限的安全规定，它们使用 UNIX 风格的身份验证来检查各种操作的权限。NFSv4 大大增加了 NFS 实现可用的安全选项，包括支持多种身份验证和加密算法，并对整个协议做了许多改进以提高安全性。

## NFS Data Definition with the External Data Representation (XDR) Standard / 使用外部数据表示（XDR）标准进行 NFS 数据定义

The overall idea behind NFS is to allow you to read from or write to a file on another computer as readily as you do on your local machine. Of course, the files on your local machine are all stored in the same file system, using the same file structure and the same means of representing different types of data. You can’t be sure that this will be the case when accessing a remote device, and this creates a bit of a Tower of Babel problem.

> NFS 背后的总体思想是让你能够像在本地机器上一样方便地读写另一台计算机上的文件。当然，你本地机器上的文件都存储在同一个文件系统中，使用相同的文件结构和相同的数据类型表示方法。但在访问远程设备时，你无法保证情况也是如此，这就产生了一点“巴别塔”问题。

One approach would be to simply restrict access only to remote files on machines that use the same operating system. However, this would remove much of the effectiveness of NFS. It would also be highly impractical to require every computer to understand the internal representation of every other one. A more general method is needed to allow even very dissimilar machines to share data. To this end, the creators of NFS defined NFS so that it deals with data using a universal data description language. This language is called the External Data Representation (XDR) standard and was originally described in RFC 1014. It was updated in RFC 1832, “XDR: External Data Representation Standard,” in 1995.

> 一种方法是干脆将访问限制在仅使用相同操作系统的机器上的远程文件，但这会大大削弱 NFS 的效用。要求每台计算机都理解其他所有计算机的内部表示法也极不现实。因此，需要一种更通用的方法，让哪怕差异极大的机器也能共享数据。为此，NFS 的创建者将其定义为使用一种通用的数据描述语言来处理数据。这种语言称为外部数据表示（XDR）标准，最初在 RFC 1014 中描述，并于 1995 年在 RFC 1832《XDR: External Data Representation Standard》中进行了更新。

### A Method of Universal Data Exchange: XDR / 通用数据交换方法：XDR

The idea behind XDR is simple, and it can be easily understood in the form of an analogy. If you had delegates speaking 50 different languages at a convention, they would have a hard time communicating. You could hire translators to facilitate, but you would never find translators to handle all the different possible combinations of languages. A more practical solution is to declare one language, such as English, to be a common language. You then need only 49 translators: one to translate from English to each of the non-English languages and back again. To translate from Swedish to Portuguese, you translate from Swedish to English and then from English to Portuguese. The common language could be French, Spanish, or something else, as long as a translator could be found from all the other languages.

> XDR 背后的思想非常简单，可以通过一个类比轻松理解。如果一场大会上有使用 50 种不同语言的代表，他们之间将很难交流。你可以聘请翻译来协助，但你永远找不到能够覆盖所有可能语言组合的翻译。更实用的解决方案是将一种语言（例如英语）指定为通用语言。这样你只需要 49 名翻译：每名翻译负责在英语和一种非英语语言之间双向互译。要将瑞典语翻译成葡萄牙语，只需先将瑞典语译成英语，再将英语译成葡萄牙语。通用语言也可以是法语、西班牙语或其他语言，只要能为其他所有语言找到与它互译的翻译即可。

XDR works in the same manner. When information about how to access a file is to be transferred from Device A to Device B, Device A first converts it from Device A’s internal representation to the XDR representation of those data types. The information is transmitted across the network using XDR encoding. Then Device B translates from XDR back to its own internal representation, so it can be presented to the user as if it were on the local file system. Each device needs to know only how to convert from its own language to XDR and back again; Device A doesn’t need to know Device B’s internal details and vice versa. This sort of translation is a classic job of the presentation layer, which is where XDR resides in the OSI Reference Model. XDR is itself based on an International Organization for Standardization (ISO) standard called “Abstract Syntax Notation.”

> XDR 的工作原理与此相同。当有关如何访问文件的信息需要从设备 A 传输到设备 B 时，设备 A 首先将其从自身的内部表示转换为这些数据类型的 XDR 表示，然后使用 XDR 编码通过网络传输。随后，设备 B 将 XDR 转换回它自己的内部表示，这样信息就可以像位于本地文件系统中一样呈现给用户。每台设备只需要知道如何在自己的“语言”和 XDR 之间来回转换；设备 A 不需要知道设备 B 的内部细节，反之亦然。这种转换是表示层的经典工作，这正是 XDR 在 OSI 参考模型中所处的位置。XDR 本身基于一项称为“抽象语法记法”（Abstract Syntax Notation）的国际标准化组织（ISO）标准。

> **[Note / 注意]** The idea behind XDR is also used in other protocols to allow the exchange of data independent of the nature of the underlying systems. For example, a similar idea is behind the way management information is exchanged using the Simple Network Management Protocol (SNMP), which is described in Chapter 66. The same basic idea underlies the important Network Virtual Terminal (NVT) paradigm used in the Telnet protocol, which is described in Chapter 87.
>
> XDR 背后的思想也被用于其他协议，以实现独立于底层系统特性的跨平台数据交换。例如，第 66 章介绍的简单网络管理协议（SNMP）在交换管理信息时就采用了类似的思路；第 87 章介绍的 Telnet 协议中所使用的重要网络虚拟终端（NVT）范式，其背后也是同样的基本思想。

> **[Key Concept / 核心概念]** The purpose of the External Data Representation (XDR) standard is to define a common method for representing common data types. Using this universal representation, data can be exchanged between devices, regardless of what internal file system each uses. This enables NFS to exchange file data between clients and servers that may be implemented using very different hardware and software platforms.
>
> 外部数据表示（XDR）标准的目的是定义一种表示常见数据类型的通用方法。借助这种通用表示法，无论每台设备各自使用何种内部文件系统，数据都可以在设备之间交换。这使得 NFS 能够在可能采用截然不同硬件和软件平台的客户端与服务器之间交换文件数据。

### XDR Data Types / XDR 数据类型

For XDR to be universal, it must allow the description of all the common types of data that are used in computers. For example, it must allow integers, floating-point numbers, strings, and other data constructs to be exchanged. The XDR standard describes the structure of many data types using a notation somewhat similar to the C programming language. As you may know, this is one of the most popular languages in computing history, and it is closely associated with UNIX (and thus, certain TCP/IP technologies as well).

> 为了实现通用性，XDR 必须允许描述计算机中使用的所有常见数据类型。例如，它必须支持整数、浮点数、字符串及其他数据结构之间的交换。XDR 标准使用一种与 C 编程语言有些相似的记法来描述许多数据类型的结构。你可能知道，C 语言是计算史上最流行的语言之一，它与 UNIX（以及因此某些 TCP/IP 技术）密切相关。

Table 58-1 shows the data types defined by XDR, which can be used by NFS in exchanging data between the client and server. For each, I have included the data type code, its size in bytes, and a brief description.

> 表 58-1 展示了 XDR 定义的数据类型，NFS 可以在客户端和服务器之间交换数据时使用它们。对于每种类型，我都列出了数据类型代码、字节大小以及简要说明。

![Table 58-1: NFS External Data Representation (XDR) Data Types / 表 58-1：NFS 外部数据表示（XDR）数据类型](images/table_58_1.png)

![Table 58-1: NFS External Data Representation (XDR) Data Types (continued) / 表 58-1：NFS 外部数据表示（XDR）数据类型（续）](images/table_58_1_cont.png)

As you can see, XDR provides considerable data description capabilities. If you know the C language, much of what is in Table 58-1 is probably familiar to you. Unfortunately, I can’t really describe many of the more complex data types without turning this into a guide to C programming.

> 正如你所看到的，XDR 提供了相当强大的数据描述能力。如果你了解 C 语言，表 58-1 中的大部分内容对你来说可能都很熟悉。遗憾的是，如果不把这里变成一本 C 语言编程指南，我实在无法详细介绍许多更复杂的数据类型。

XDR also provides a means of defining new data types and a method for specifying optional data. This offers even more flexibility beyond the large number of specific types already specifically described. Each version of NFS has a slightly different list of data types it supports.

> XDR 还提供了定义新数据类型的方法以及指定可选数据的方法。这在已经明确描述的大量具体类型之外提供了更大的灵活性。NFS 的每个版本所支持的数据类型列表略有不同。

## NFS Client/Server Operation Using Remote Procedure Calls (RPCs) / 使用远程过程调用（RPC）的 NFS 客户端/服务器操作

Almost all applications deal with files and other resources. When a software program on a particular computer wants to read a file, write a file, or perform related tasks, it needs to use the correct software instructions for this purpose. It would be inefficient to require each software program to contain a copy of these instructions, so instead, they are encoded as standardized software modules, sometimes called procedures. To perform an action, a piece of software calls the procedure. The procedure temporarily takes over for the main program and performs a task such as reading or writing data. The procedure then returns control of the program back to the software that called it, and optionally, returns data as well.

> 几乎所有应用程序都要处理文件和其他资源。当某台计算机上的软件程序想要读取文件、写入文件或执行相关任务时，它需要使用相应的正确软件指令。如果要求每个软件程序都包含这些指令的副本，效率会很低下；因此，这些指令被编码为标准化的软件模块，有时称为过程（procedure）。要执行某项操作时，软件就会调用该过程。过程会暂时接管主程序的控制权，执行诸如读取或写入数据之类的任务，然后将程序控制权交还给调用它的软件，并可根据需要返回数据。

Since the key concept of NFS was to make remote file access look like local file access, it was designed around the use of a network-based version of this procedure calling method. A software application that wants to do something with a file still makes a procedure call, but it makes the call to a procedure on a different computer instead of the local one. A special set of routines is used to handle the transmission of the call across the network, in a way largely invisible to software performing the call.

> 由于 NFS 的核心理念是让远程文件访问看起来像本地文件访问，因此它是围绕这种过程调用方法的网络化版本设计的。想要对文件进行操作的软件应用程序仍然发出过程调用，只不过它调用的是另一台计算机上的过程，而不是本地计算机上的过程。一组特殊的例程负责处理该调用在网络上的传输，而且这一过程对发出调用的软件而言基本上是不可见的。

This functionality could have been implemented directly in NFS, but instead Sun created a separate session-layer protocol component called the Remote Procedure Call (RPC) specification, which defines how this works. RPC was originally created as a subcomponent of NFS, but it is generic enough and useful enough that it has been used for other client/server applications in TCP/IP. For this reason, it is really considered in many respects a distinct protocol.

> 这一功能原本可以直接在 NFS 中实现，但 Sun 选择创建了一个独立的会话层协议组件，称为远程过程调用（RPC）规范，来定义它的工作原理。RPC 最初是作为 NFS 的子组件创建的，但它足够通用且实用，因此也被用于 TCP/IP 中的其他客户端/服务器应用程序。正因如此，它在许多方面实际上被视为一种独立的协议。

Because RPC is the actual process of communicating in NFS, NFS itself is different from many other TCP/IP protocols. Its operation can’t be described in terms of specific message exchanges and state diagrams the way a protocol like HTTP or the Dynamic Host Configuration Protocol (DHCP), or even TCP can, because RPC does all of that. NFS is defined in terms of a set of RPC server procedures and operations that an NFS server makes available to NFS clients. These procedures and operations each allow a particular type of action to be taken on a file, such as reading from it, writing to it, or deleting it.

> 由于 NFS 中的实际通信过程是由 RPC 完成的，因此 NFS 本身与许多其他 TCP/IP 协议不同。我们不能像描述 HTTP、动态主机配置协议（DHCP）甚至 TCP 那样，通过具体的报文交换和状态图来描述它的运作，因为这些工作全部由 RPC 承担。NFS 是通过一组由 NFS 服务器向 NFS 客户端提供的 RPC 服务器过程和操作来定义的。这些过程和操作各自允许对文件执行特定类型的动作，例如读取、写入或删除文件。

### RPC Operation and Transport Protocol Usage / RPC 操作与传输协议使用

When a client wants to perform some type of action on a file on a particular machine, it uses RPC to make a call to the NFS server on that machine. The server accepts the request and performs the action required, then returns a result code and possibly data back to the client, depending on the request. The result code indicates if the action was successful. If it was, the client can assume that whatever it asked to be done was completed. For example, in the case of writing data, the client can assume the data has been successfully written to long-term storage.

> 当客户端想要对某台特定机器上的文件执行某种操作时，它会使用 RPC 向该机器上的 NFS 服务器发出调用。服务器接受请求并执行所需操作，然后根据请求类型向客户端返回结果代码以及可能的数据。结果代码表明该操作是否成功。如果成功，客户端就可以认为它请求的操作已经完成。例如，在写入数据的情况下，客户端可以认为数据已成功写入持久存储设备。

> **[Key Concept / 核心概念]** NFS does not use a dedicated message format, like most other protocols do. Instead, clients and servers use the Remote Procedure Call (RPC) protocol to exchange file operation requests and data.
>
> 与大多数其他协议不同，NFS 不使用专用的报文格式。相反，客户端和服务器使用远程过程调用（RPC）协议来交换文件操作请求和数据。

NFS can operate over any transport mechanism that has a valid RPC implementation at the session layer. NFS has seen an evolution of sorts in its use of transport protocol. The NFSv2 standard says that it operates normally using UDP, and this is still a common way that NFS information is carried. NFSv3 says that either UDP or TCP may be used, but NFSv4 specifies TCP to carry data. The nominal registered port number for use by NFS is 2049, but other port numbers are sometimes used for NFS, through the use of RPC’s port mapper capability.

> 只要会话层有有效的 RPC 实现，NFS 就可以在任何传输机制上运行。NFS 在传输协议的使用上经历了一种演变：NFSv2 标准规定它通常使用 UDP 运行，这至今仍是承载 NFS 信息的常见方式；NFSv3 表示可以使用 UDP 或 TCP；而 NFSv4 则指定使用 TCP 来承载数据。NFS 的名义注册端口号是 2049，但有时也会借助 RPC 的端口映射器（port mapper）功能为 NFS 使用其他端口号。

### Client and Server Responsibilities in NFS / NFS 中的客户端与服务器职责

Since UDP is unreliable, the use of that protocol to transport important information may seem strange. For example, we obviously don’t want data that we are trying to write to a file to be lost in transit. Remember, however, that UDP doesn’t preclude the use of measures to ensure reliable communications; it simply doesn’t provide those capabilities itself. UDP can be used by NFS because the protocol itself is designed to tolerate loss of transmitted data and to recover from it.

> 由于 UDP 是不可靠的，使用该协议来传输重要信息似乎有些奇怪。例如，我们显然不希望尝试写入文件的数据在传输过程中丢失。但请记住，UDP 并不排除采取措施来确保可靠通信；它只是本身不提供这些能力。NFS 之所以能够使用 UDP，是因为协议本身就是按照容忍传输数据丢失并能从中恢复来设计的。

Consistent with this concept, the general design of NFS puts most of the responsibility for implementing the protocol on the client, not the server. As the NFSv3 standard says, “NFS servers are dumb, and NFS clients are smart.” What this means is that the servers focus only on responding to requests, while clients must take care of most of the nitty-gritty details of the protocol, including recovery from failed communications. This is a common requirement when UDP is used, because if a client request is lost in transit, the server has no way of knowing that it was ever sent.

> 与这一理念一致，NFS 的总体设计将实现协议的大部分责任放在了客户端而不是服务器上。正如 NFSv3 标准所说：“NFS 服务器是愚笨的，而 NFS 客户端是聪明的。”这意味着服务器只专注于响应请求，而客户端必须处理协议的大部分繁琐细节，包括从通信失败中恢复。这在使用 UDP 时是一个常见要求，因为如果客户端的请求在传输途中丢失，服务器根本无从得知该请求曾经被发送过。

As mentioned in the NFS overview earlier in this chapter, NFS servers are designed to be stateless. In simplified terms, this means that the NFS server does not keep track of the state of the clients using it from one request to another. Each request is independent of the previous one, and the server in essence has no memory of what it did before when it gets a new command from a client. This again requires more intelligence to be put into the clients, but has the important advantage of simplifying recovery in the case that the server crashes. Since there is nothing that the server was keeping track of for the client, there’s nothing that can be lost. This is an important part of ensuring that files are not damaged as a result of network problems or congestion.

> 正如本章前面的 NFS 概述中提到的，NFS 服务器被设计为无状态的。简单来说，这意味着 NFS 服务器不会在不同请求之间跟踪使用它的客户端的状态。每个请求都独立于前一个请求，当服务器收到客户端发来的新命令时，它本质上不记得自己之前做过什么。这同样要求把更多智能放到客户端中，但它有一个重要优势：在服务器崩溃时简化了恢复过程。由于服务器没有为客户端保留任何状态记录，因此也就没有什么状态会丢失。这是确保文件不会因网络问题或拥塞而损坏的重要一环。

### Client and Server Caching / 客户端与服务器缓存

Both NFS clients and servers can make use of caching to improve performance. Servers may use caching to store recently requested information in case it is needed again. They may also use predictive caching, sometimes called prefetching. In this technique, a server that receives a request to read a block of data from a file may load into memory the next block after it, on the theory that it will likely be requested next.

> NFS 客户端和服务器都可以利用缓存来提高性能。服务器可以使用缓存来存储最近被请求的信息，以备再次需要。它们还可以使用预测性缓存（有时称为预取，prefetching）。在这种技术中，当服务器收到从文件读取某个数据块的请求时，可能会把紧随其后的下一个数据块也加载到内存中，因为按理说它接下来很可能会被请求。

Client-side caching is used to satisfy repeat NFS requests from applications while avoiding additional RPC calls. Like almost everything else about NFS, caching is implemented much more thoroughly in NFSv4 than in the previous versions.

> 客户端缓存用于满足应用程序重复发起的 NFS 请求，同时避免额外的 RPC 调用。与 NFS 的几乎所有其他方面一样，NFSv4 中的缓存实现比以前的版本要彻底得多。

> **[Key Concept / 核心概念]** NFS is designed to be a stateless protocol, with intelligent clients and relatively dumb servers that respond to requests and do not maintain status information about what files are in use. NFS was originally designed to use UDP for transport, for efficiency purposes. This requires that NFS clients take care of detecting lost requests and retransmitting them. NFSv4 uses TCP to take advantage of TCP’s reliability and other features.
>
> NFS 被设计为一种无状态协议，具有智能的客户端和相对简单的服务器；服务器只负责响应请求，不维护有关哪些文件正在被使用的状态信息。出于效率考虑，NFS 最初被设计为使用 UDP 进行传输，这要求 NFS 客户端负责检测丢失的请求并重新传输。NFSv4 改用 TCP，以利用 TCP 的可靠性及其他特性。

## NFS Server Procedures and Operations / NFS 服务器过程与操作

The actual exchange of information between an NFS client and server is performed by the underlying RPC protocol. NFS functionality is therefore described not in terms of specific protocol operations, but by delineating the different actions that a client may take on files residing on a server. In the original version of NFS, NFSv2, these are called NFS server procedures.

> NFS 客户端与服务器之间的实际信息交换是由底层的 RPC 协议完成的。因此，NFS 的功能不是通过具体的协议报文操作来描述的，而是通过刻画客户端可以对服务器上的文件执行的不同动作来描述的。在 NFS 的最初版本 NFSv2 中，这些动作称为 NFS 服务器过程（NFS server procedures）。

Each procedure represents a particular action that a client may perform, such as reading from a file, writing to a file, or creating or removing a directory. The operations performed on the file require that the file be referenced using a data structure called a file handle. As the name suggests, the file handle, like the handle of a real object, lets the client and server “grasp” the file. The Mount protocol, described later in this chapter, is used to mount a file system, to enable a file handle to be accessed for use by NFS procedures.

> 每个过程代表客户端可以执行的一项特定动作，例如读取文件、写入文件、创建或删除目录。对文件执行的操作要求使用一种称为文件句柄（file handle）的数据结构来引用该文件。顾名思义，文件句柄就像现实物体的把手一样，让客户端和服务器能够“抓住”该文件。本章稍后介绍的挂载（Mount）协议用于挂载文件系统，从而使客户端能够获取文件句柄以供 NFS 过程使用。

NFSv3 uses the same basic model for server procedures, but makes certain changes. Two of the NFSv2 procedures were removed, and several new ones added to support new functionality. The numbers assigned to identify each procedure were also changed.

> NFSv3 对服务器过程沿用了相同的基本模型，但做了一些更改：移除了两个 NFSv2 过程，并新增了几个过程以支持新功能；用于标识每个过程的编号也有所调整。

### NFS Version 2 and Version 3 Server Procedures / NFS 版本 2 和版本 3 服务器过程

Table 58-2 shows the server procedures defined in versions 2 and 3 of NFS. The table shows the procedure numbers for both NFSv2 and NFSv3, as well as the name of each procedure and a description of what it does. I have kept the descriptions short so the table can serve as a useful summary of what NFS can do. They are listed in order of the procedure number used in NFSv2.

> 表 58-2 列出了 NFS 版本 2 和版本 3 中定义的服务器过程。该表显示了 NFSv2 和 NFSv3 的过程编号，以及每个过程的名称和功能说明。为了使该表能够成为 NFS 功能的实用摘要，我将说明写得比较简短。表中按 NFSv2 使用的过程编号顺序列出。

![Table 58-2: NFS Version 2 and Version 3 Server Procedures / 表 58-2：NFS 版本 2 和版本 3 服务器过程](images/table_58_2.png)

![Table 58-2: NFS Version 2 and Version 3 Server Procedures (continued) / 表 58-2：NFS 版本 2 和版本 3 服务器过程（续）](images/table_58_2_cont.png)

It is common that a client may want to perform multiple actions on a file, such as several consecutive reads. One of the problems with the server procedure system in NFSv2 and NFSv3 is that each client action required a separate procedure call. This was somewhat inefficient, especially when NFS was used over a high-latency link.

> 客户端经常需要对一个文件执行多个动作，例如连续进行多次读取。NFSv2 和 NFSv3 中服务器过程体系的一个问题是，客户端的每个动作都需要一次独立的过程调用。这在一定程度上效率不高，尤其是当 NFS 运行在高延迟链路上时。

### NFS Version 4 Server Procedures and Operations / NFS 版本 4 服务器过程与操作

To improve the efficiency of server procedures, NFSv4 makes a significant change to the way that server procedures are implemented. Instead of each client action being a separate procedure, a single procedure, called a compound procedure, is defined. Within this compound procedure, a large number of server operations are encapsulated. These are all sent as a single unit, and the server interprets and follows the instructions in each operation in sequence.

> 为了提高服务器过程的效率，NFSv4 对服务器过程的实现方式做出了重大改变。它不再让每个客户端动作对应一个独立的过程，而是定义了一个称为复合过程（compound procedure）的单一过程。在这个复合过程内部封装了大量的服务器操作。这些操作作为一个整体发送，服务器会按顺序解释并执行每项操作中的指令。

This change means there are actually only two RPC procedures in NFSv4, as shown in Table 58-3.

> 这一变化意味着 NFSv4 中实际上只有两个 RPC 过程，如表 58-3 所示。

![Table 58-3: NFS Version 4 Server Procedures / 表 58-3：NFS 版本 4 服务器过程](images/table_58_3.png)

All the real client actions are defined as operations within the compound procedure, as shown in Table 58-4. You’ll notice that the number of NFSv4 operations is much larger than the number of procedures in NFSv2 and NFSv3. This is due both to the added features in NFSv4 and the fact that it incorporates functions formerly performed by the separate Mount protocol.

> 所有实际的客户端动作都被定义为复合过程内部的操作，如表 58-4 所示。你会注意到，NFSv4 的操作数量远多于 NFSv2 和 NFSv3 的过程数量。这既归因于 NFSv4 新增的功能，也归因于它纳入了以前由独立的挂载协议执行的功能。

![Table 58-4: NFS Version 4 Server Operations / 表 58-4：NFS 版本 4 服务器操作](images/table_58_4.png)

![Table 58-4: NFS Version 4 Server Operations (continued) / 表 58-4：NFS 版本 4 服务器操作（续）](images/table_58_4_cont.png)

![Table 58-4: NFS Version 4 Server Operations (continued) / 表 58-4：NFS 版本 4 服务器操作（续 2）](images/table_58_4_cont2.png)

> **[Key Concept / 核心概念]** File operations in NFS are carried out using NFS server procedures. In versions 2 and 3 of NFS, each procedure performs one action, such as reading data from a file. In NFSv4, a special compound action is defined that allows many individual operations to be sent in a single request to a server.
>
> NFS 中的文件操作通过 NFS 服务器过程来执行。在 NFS 版本 2 和版本 3 中，每个过程执行一项动作，例如从文件读取数据。在 NFSv4 中，定义了一种特殊的复合操作，允许将许多单独的操作合并在一个请求中发送给服务器。

## NFS File System Model and the Mount Protocol / NFS 文件系统模型与挂载协议

Since NFS is used by a client to simulate access to remote directories of files as if they were local, the protocol must present the files from the remote system to the local user. Just as files on a local storage device are arranged using a particular file system, NFS uses a file system model to represent how files are shown to a user.

> 由于客户端使用 NFS 是为了模拟像访问本地文件一样访问远程文件目录，因此协议必须将远程系统中的文件呈现给本地用户。正如本地存储设备上的文件使用特定的文件系统进行组织一样，NFS 也使用一种文件系统模型来表示如何向用户展示文件。

### The NFS File System Model / NFS 文件系统模型

The file system model used by NFS is the same one that most of us are familiar with: a hierarchical arrangement of directories that contain files and subdirectories. The top of the hierarchy is the root, which contains any number of files and first-level directories. Each directory may contain more files or other directories, allowing an arbitrary tree structure to be created.

> NFS 使用的文件系统模型是我们大多数人所熟悉的：包含文件和子目录的层次化目录结构。层次结构的最顶层是根（root），其中包含任意数量的文件和一级目录。每个目录又可以包含更多的文件或其他目录，从而允许创建任意的树状结构。

A file can be uniquely specified by using its filename and a path name that shows the sequence of directories one must traverse from the root to find the file. Since NFS is associated with UNIX, files in NFS discussions are usually shown in UNIX notation; for example, `/etc/hosts`. The same basic tree idea can also be expressed using the method followed by Windows operating systems: `C:\WINDOWS\HOSTS`.

> 可以通过文件名和路径名来唯一指定一个文件，路径名显示了从根目录出发找到该文件所需遍历的目录序列。由于 NFS 与 UNIX 关系密切，在讨论 NFS 时文件通常采用 UNIX 表示法，例如 `/etc/hosts`。同样的基本树状结构理念也可以用 Windows 操作系统的方法来表示：`C:\WINDOWS\HOSTS`。

### The Mount Protocol / 挂载协议

Before NFS can be used to allow a client to access a file on a remote server, the client must be given a way of accessing the file. This means that a portion of the remote file system must be made available to the client, and the file opened for access. A specific decision was made when NFS was created to not put file access, opening, and closing functions into NFS proper. Instead, a separate protocol was created to work with NFS, so that if the method of providing file access needed to be changed later, it wouldn’t require changes to NFS itself. This separate mechanism is called the Mount protocol and is described in Appendix A of RFC 1094 (NFSv2). Note that while its functionally distinct, Mount is considered part of the overall NFS package.

> 在使用 NFS 让客户端访问远程服务器上的文件之前，必须先为客户端提供访问该文件的途径。这意味着必须将远程文件系统的一部分提供给客户端，并打开文件以供访问。创建 NFS 时特意决定不将文件访问、打开和关闭功能放进 NFS 本身，而是创建了一个与 NFS 配合工作的独立协议，这样如果日后需要更改提供文件访问的方式，就不必修改 NFS 本身。这种独立机制称为挂载（Mount）协议，在 RFC 1094（NFSv2）附录 A 中有描述。请注意，虽然挂载协议在功能上是独立的，但它被视为整个 NFS 套件的一部分。

When NFS was revised to version 3, the Mount protocol was similarly modified. The NFSv3 version of the Mount protocol is defined in Appendix I of RFC 1813 (NFSv3). It contains some changes to how the protocol works, but the overall operation of the two versions of Mount is pretty much the same.

> 当 NFS 修订为版本 3 时，挂载协议也做了相应的修改。NFSv3 版本的挂载协议定义在 RFC 1813（NFSv3）的附录 I 中。它对协议的工作方式做了一些更改，但两个版本的挂载协议在总体运作上基本相同。

The term mount is actually an analog to a hardware term that refers to making a physical storage volume available. In the past, storage devices were usually removable disk packs, and to use one, you mounted it onto a drive unit. In a similar manner, NFS resources are logically mounted using the Mount protocol, which makes the shared file system available to the client. A file can then be opened and a file handle returned to the NFS client, so it can reference the file for operations such as reading and writing.

> “挂载”（mount）一词实际上是类比一个硬件术语，指的是使物理存储卷变得可用。过去，存储设备通常是可移动的磁盘组，要使用它，就必须将其安装（挂载）到驱动器单元上。以类似的方式，NFS 资源通过挂载协议在逻辑上被挂载，从而使共享文件系统对客户端可用。随后即可打开文件并向 NFS 客户端返回文件句柄，以便客户端在读写等操作中引用该文件。

> **[Key Concept / 核心概念]** Versions 2 and 3 of NFS do not include procedures for opening or closing resources on a remote server. Before NFS tasks can be accomplished on these versions, the special Mount protocol must be employed to mount a file system and create a file handle to access a file on it. The protocol is also used to unmount the file system when no longer required. The Mount protocol is implemented in a manner similar to NFS itself, defining a sequence of procedures that use RPC and XDR. In NFSv4, the Mount protocol is no longer needed, because the tasks it performs have been implemented as NFSv4 operations.
>
> NFS 版本 2 和版本 3 不包含用于打开或关闭远程服务器上资源的过程。在这些版本上执行 NFS 任务之前，必须使用专门的挂载协议来挂载文件系统并创建用于访问其中文件的文件句柄。当不再需要时，该协议还用于卸载文件系统。挂载协议的实现方式与 NFS 本身相似，定义了一系列使用 RPC 和 XDR 的过程。在 NFSv4 中，不再需要挂载协议，因为它所执行的任务已经作为 NFSv4 的操作实现了。

The actual implementation of the Mount protocol is very similar to that of NFS itself. Like NFS, the Mount protocol uses XDR to define data types to be exchanged between the client and server and RPC to define a set of server procedures that clients may use to perform different operations. The main difference between Mount and NFS is simply that Mount defines procedures related to opening and closing file systems, rather than file access operations. Table 58-5 shows the server procedures used in the Mount protocol.

> 挂载协议的实际实现与 NFS 本身非常相似。与 NFS 一样，挂载协议使用 XDR 定义客户端与服务器之间要交换的数据类型，并使用 RPC 定义一组可供客户端用来执行不同操作的服务器过程。挂载协议与 NFS 之间的主要区别仅在于：挂载协议定义的是与打开和关闭文件系统相关的过程，而不是文件访问操作。表 58-5 展示了挂载协议中使用的服务器过程。

![Table 58-5: NFS Mount Protocol Server Procedures / 表 58-5：NFS 挂载协议服务器过程](images/table_58_5.png)

Again, NFSv4 does away with the notion of a separate Mount protocol, incorporating file mounting operations into NFS directly.

> 再强调一次，NFSv4 取消了独立挂载协议的概念，将文件挂载操作直接纳入了 NFS 中。
